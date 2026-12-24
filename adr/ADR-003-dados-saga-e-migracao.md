# ADR-003 — Dados por contexto, SAGA no Pedidos e migração gradual com estrangulador

## Contexto

A aplicação legada atende site, aplicativo e marketplace sobre um único banco, e a loja não pode parar para trocá-la. O novo backend é um monólito modular com API REST. Este ADR decide como separar os dados, como fechar um pedido com pagamento externo e como migrar.

## Forças

- **Q1 · Pico:** 95% das consultas de produto em até 500ms.
- **Q2 · Estoque:** nenhum pedido confirmado acima do saldo.
- **Incidentes 1 e 4:** banco compartilhado no pico e compra parada pela transportadora.
- **Equipe pequena:** 15 pessoas sem time de infraestrutura.
- **Risco:** a Black Friday concentra a receita do ano.

## Alternativas

**A. Virada única.** Simples de planejar, mas sem volta parcial e com toda a receita em risco no mesmo dia.

**B. Estrangulamento gradual, com um schema por contexto no mesmo servidor de banco.** Migra uma capacidade por vez, com volta ao legado. Reserva e pedido continuam numa transação local. O servidor de banco ainda é compartilhado.

**C. Serviços com banco próprio desde o início.** Isola o Catálogo no pico, mas a reserva de estoque passa a depender de uma SAGA entre processos. Também exige mais operação do que a equipe tem.

## Decisão

A alternativa adotada foi a B: um schema por módulo com usuário de banco próprio, SAGA orquestrada pelo módulo Pedidos, resiliência no chassi (prazo, nova tentativa e disjuntor) e migração em três ondas (Catálogo, periféricos e núcleo transacional), com tráfego em 5%, 25% e100 % e volta ao legado.

O caso Netflix apoia a decisão. A migração começou em agosto de 2008, quando uma corrupção de banco deixou a empresa 3 dias sem enviar DVDs, e a Netflix apontou como causa os bancos relacionais de escala vertical e ponto único de falha, parecidos com o incidente 1 da Aurora. Ela reconstruiu os sistemas em vez de só movê-los, levou 7 anos, e deixou faturamento e dados de funcionários por último. O curso apresenta o caso como aplicação do estrangulador. Daí vêm três escolhas: dados separados por contexto, sem virada única e núcleo financeiro por último.

## Consequências

- **Positivas:** cada dado tem dono verificável, reserva e pedido continuam consistentes, a falha de um fornecedor não para a compra e cada onda tem volta.
- **Negativas:** o servidor de banco compartilhado ainda é ponto único de falha, e a migração convive com dois sistemas e exige copiar dados sem escrita dupla.
- **Risco:** sem a verificação de permissões por schema, os módulos voltam a ler tabelas uns dos outros.

## Evidências

- Documento 4-servidos-e-dados: diagrama de contêineres e estados da SAGA.
- [_Completing the Netflix Cloud Migration_](https://about.netflix.com/news/completing-the-netflix-cloud-migration) e [InfoQ](https://www.infoq.com/news/2016/03/Netflix-Cloud-Migration).

## Revisão

Reavaliar se:

1. 95 das consultas de produto passam de 500ms no teste de carga mesmo com réplica e cache: extrair o Catálogo.
2. Duas viradas voltam ao legado no mesmo trimestre por sucesso abaixo de 99,9%: rever a ordem das ondas.
3. Um módulo da SAGA sai do processo: rever a consistência e a compensação em novo ADR.
