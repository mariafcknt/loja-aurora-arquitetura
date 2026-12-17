# 2 · Estilo e estrutura

## Estilo inicial

O backend da Loja Aurora começa como um monólito modular: uma única implantação, com um módulo para cada capacidade do escopo. Cada módulo tem API pública, regras e dados próprios, e é organizado internamente em camadas.

| Estilo           | Compatibilidade com a Aurora                                                                                                                                                                  | Limite para a Aurora                                                                                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Camadas          | Simples e barato. Isola a regra de negócio da infraestrutura.                                                                                                                                 | Separa por responsabilidade técnica e não por capacidade. A aplicação atual já é um bloco único, e busca, carrinho e pedido disputam o mesmo banco (incidente 1).    |
| Microkernel      | Bom quando há um núcleo estável e variações que entram e saem.                                                                                                                                | A Aurora tem oito capacidades com regras próprias, e não um fluxo único com variantes. Só os pontos de variação (pagamento e transportadora) se parecem com plugins. |
| Monólito modular | Fronteiras por capacidade, dado com um único escritor e uma implantação só, operável por 15 pessoas sem time de infraestrutura. A reserva de estoque continua sendo uma transação local (Q2). | Escala pela réplica do processo inteiro. A extração de um módulo só acontece com evidência medida.                                                                   |

Camadas dentro de cada módulo: API pública, aplicação, domínio e infraestrutura. A regra de pedido, por exemplo, fica na camada de domínio do módulo Pedidos.

## Diagrama de módulos

```mermaid
flowchart LR
    CAN["Canais<br/>site, aplicativo, marketplace"]
    LOG["Operação logística"]
    FOR["Fornecedor de catálogo"]

    subgraph APP["Backend da Loja Aurora (uma implantação)"]
        CAT["Catálogo"]
        CAR["Carrinho"]
        PED["Pedidos"]
        EST["Estoque"]
        PAG["Pagamentos"]
        ENT["Entrega"]
        NF["Nota fiscal"]
        NOT["Notificações"]
    end

    PROV["Provedor de pagamento"]
    TRA["Transportadora"]
    EMI["Emissor de nota fiscal"]

    CAN --> CAT
    CAN --> CAR
    CAN --> PED
    LOG --> EST
    LOG --> ENT
    FOR -->|"arquivo de catálogo"| CAT

    CAR -->|"API pública"| CAT
    CAR -->|"API pública"| PED
    CAT -->|"API pública"| EST
    PED -->|"API pública"| EST
    PED -->|"API pública"| PAG
    PED -->|"API pública"| ENT
    PED -->|"API pública"| NF
    PED -->|"API pública"| NOT

    PAG --> PROV
    ENT --> TRA
    NF --> EMI
```

**Regras de fronteira:**

- Um módulo só chama outro pela API pública. Importar classe ou ler tabela de outro módulo é proibido.
- Cada dado tem um único escritor: o módulo dono. Os módulos podem dividir o mesmo banco físico, mas não dividem tabelas.
- A dependência segue o sentido das setas. Nenhum módulo chama Pedidos, exceto o Carrinho, e não há ciclos.
- A regra é verificada na esteira por ferramenta de análise de dependências da linguagem utilizada, e uma violação bloqueia o merge.

## Importação do catálogo do fornecedor

O fornecedor envia o catálogo em arquivo. A importação é um fluxo em lote, de etapas explícitas e sem interação com o cliente, e por isso usa o estilo pipes and filters. O pipeline fica dentro do módulo Catálogo.

```mermaid
flowchart LR
    ARQ["Arquivo do fornecedor"] --> L["LeitorDeCatalogo<br/>producer"]
    L -->|"linha bruta"| V["ValidadorDeItem<br/>tester"]
    V -->|"item válido"| N["NormalizadorDeItem<br/>transformer"]
    N -->|"item normalizado"| M["MapeadorDeCategoria<br/>transformer"]
    M -->|"item pronto"| G["GravadorNoCatalogo<br/>consumer"]
    G --> CAT[("Catálogo")]
    V -.->|"inválido"| R["Rejeições<br/>lote, etapa e causa"]
    M -.->|"categoria desconhecida"| R
```

| Filtro                | Tipo        | Faz                                                                           | Rejeita quando                           |
| --------------------- | ----------- | ----------------------------------------------------------------------------- | ---------------------------------------- |
| `LeitorDeCatalogo`    | producer    | Lê o arquivo e gera um item bruto por linha                                   | Linha ilegível                           |
| `ValidadorDeItem`     | tester      | Confere SKU, nome e preço                                                     | SKU ausente, preço menor ou igual a zero |
| `NormalizadorDeItem`  | transformer | Padroniza SKU, unidades e preço em centavos                                   | Nunca rejeita                            |
| `MapeadorDeCategoria` | transformer | Converte a categoria do fornecedor para a do catálogo                         | Categoria sem correspondência            |
| `GravadorNoCatalogo`  | consumer    | Grava ou atualiza o item pela API do módulo Catálogo, usando o SKU como chave | Nunca rejeita                            |

**Contrato do pipeline:**

- Nenhum filtro guarda estado. A saída depende só da entrada.
- A rejeição é explícita e permite reprocessar o lote depois de corrigido o arquivo ou o mapeamento.
- O gravador é idempotente por SKU, então repetir um lote não duplica itens.
- Itens de SKUs diferentes são independentes e podem ser processados em paralelo. Para o mesmo SKU repetido no arquivo, vale a ordem do arquivo.
