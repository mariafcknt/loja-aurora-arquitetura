# 4 - Serviços e dados

## Contextos delimitados

Cada módulo é um contexto delimitado, com vocabulário próprio. "Item" é produto à venda no Catálogo e linha com preço congelado em Pedidos, por isso os módulos não compartilham classes. Os contextos são Catálogo (com a importação), Carrinho, Pedidos, Estoque, Pagamentos, Entrega, Nota fiscal e Notificações.

## Diagrama de contêineres

```mermaid
flowchart LR
    CAN["Canais, logística<br/>e coletores"] --> GW["Gateway de borda"]
    GW -->|"capacidades migradas"| APP["Backend da Aurora<br/>monólito modular"]
    GW -->|"capacidades não migradas"| LEG["Aplicação legada"]
    FOR["Fornecedor de catálogo"] -->|"arquivo"| APP
    APP --> DB[("Banco relacional<br/>um schema por módulo")]
    DB --> REP[("Réplica de leitura<br/>do Catálogo")]
    APP --> CCH[("Cache de catálogo")]
    APP --> EXT["Provedor de pagamento,<br/>transportadora e emissor de nota"]
```

## Dono de cada dado e persistência

Há um servidor de banco relacional com um schema por módulo. Cada módulo usa um usuário de banco com permissão só no seu schema, então ler a tabela de outro módulo falha. Assim a regra de um único escritor (Parte 2) é verificável.

| Dado                             | Dono                               | Observação                                                                    |
| -------------------------------- | ---------------------------------- | ----------------------------------------------------------------------------- |
| Produtos e preços                | Catálogo                           | Réplica de leitura e cache, porque a leitura domina o pico (Q1)               |
| Carrinhos                        | Carrinho                           | Pode ser recriado pelo cliente                                                |
| Pedidos e histórico de situações | Pedidos                            | Endereço e contato são dados pessoais (LGPD). O histórico só recebe inclusões |
| Saldo e reservas                 | Estoque                            | A reserva é transação local (Q2)                                              |
| Autorizações                     | Pagamentos                         | Só o token e o identificador do provedor, nunca dados de cartão               |
| Entregas, notas e avisos         | Entrega, Nota fiscal, Notificações | Um schema para cada módulo                                                    |

A persistência poliglota não é adotada agora: o Catálogo é o único candidato, e a réplica com cache já atende Q1.

## SAGA do fechamento de pedido

O módulo **Pedidos** orquestra. O pagamento é externo e não entra na transação do banco, então é preciso compensar.

| Passo | Ação                                                        | Se falhar                                                                                     | Compensação                  |
| ----- | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------- |
| 1     | Criar o pedido e reservar o estoque, em uma transação local | Sem saldo: `409`, nada é criado                                                               | Não precisa                  |
| 2     | Autorizar o pagamento, com a chave de idempotência          | Recusa: compensar. Sem resposta: aguardar. Provedor indisponível: compensar e responder `503` | Liberar a reserva            |
| 3     | Confirmar o pedido                                          | Falha após a autorização: compensar                                                           | Estornar e liberar a reserva |

Entrega, nota fiscal e notificações ficam **fora da SAGA** e reagem ao pedido confirmado (Parte 6). Por isso a falha da transportadora não desfaz a compra (incidente 4).

```mermaid
stateDiagram-v2
    [*] --> estoque_reservado: POST /pedidos
    estoque_reservado --> confirmado: pagamento autorizado
    estoque_reservado --> aguardando_pagamento: provedor sem resposta
    aguardando_pagamento --> confirmado: autorizado
    estoque_reservado --> compensando: pagamento recusado
    aguardando_pagamento --> compensando: recusado ou 15 min sem resposta
    compensando --> recusado: estoque liberado
    compensando --> requer_intervencao: liberação falhou
```

Na `situacao` do contrato da Parte 3, `confirmado` e `recusado` aparecem como são. Todos os outros estados aparecem como `recebido`, e `requer_intervencao` também alerta a operação.

## Prazo, nova tentativa e disjuntor

| Dependência                      | Prazo  | Nova tentativa                                | Disjuntor aberto                                                       |
| -------------------------------- | ------ | --------------------------------------------- | ---------------------------------------------------------------------- |
| Provedor de pagamento            | 800 ms | 1, só com a mesma chave de idempotência       | Resposta imediata `503 pagamento_indisponivel`, com o estoque liberado |
| Transportadora e emissor de nota | 5 s    | Até 5, com espera crescente, em segundo plano | Solicitações ficam pendentes e a compra não é afetada                  |

O disjuntor abre com 50 % de falhas em 20 s (mínimo de 20 chamadas) e testa de novo após 30 s. Duas tentativas de 800 ms mais a espera somam no máximo 1,8 s, dentro dos 2 s de Q1. Os valores são premissas, confirmadas no teste de carga.

## CAP, CQRS e event sourcing

| Padrão         | Decisão                                                                                                                                                                    |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CAP            | Reserva e pedido priorizam **consistência**: sob falha, recusam e não vendem sem saldo (Q2). Catálogo e saldo exibido priorizam **disponibilidade**, com atraso de até 5 s |
| CQRS           | Só no Catálogo: a escrita usa o schema e a leitura usa réplica e cache. Em Pedidos o ganho não paga a complexidade                                                         |
| Event sourcing | Não adotado. O histórico de situações de Pedidos cobre a auditoria. Reavaliar se for preciso reconstruir o estado em qualquer data                                         |

## Migração com estrangulador e chassi

O gateway roteia cada capacidade para o backend novo ou para o legado, e o legado é "estrangulado" onda a onda.

| Onda | Capacidades                             | Por que nessa ordem                                                                 |
| ---- | --------------------------------------- | ----------------------------------------------------------------------------------- |
| 1    | Catálogo e importação                   | Só leitura, alivia o pico (incidente 1) e não mexe em dinheiro                      |
| 2    | Entrega, nota fiscal e notificações     | Periféricas e assíncronas, e já exercitam os adaptadores (Q4)                       |
| 3    | Carrinho, Pedidos, Estoque e Pagamentos | Núcleo transacional. Migra junto porque a reserva e a SAGA dependem dos quatro (Q2) |

**Regras de cada virada:** o tráfego migra em 5 %, 25 % e 100 %, e volta ao legado por configuração se o sucesso cair abaixo de 99,9 %. Não há escrita dupla: os dados são copiados antes da virada e o legado deixa de escrever neles na virada. Não há virada nas 4 semanas anteriores à Black Friday (premissa).

**Chassi arquitetural:** biblioteca comum usada pelo backend agora e por qualquer serviço extraído depois. Entrega o `X-Correlacao-Id` em todos os registros (incidente 6), prazo, nova tentativa e disjuntor com os valores acima, verificações de prontidão e de vitalidade, configuração fora do código e métricas no mesmo formato.
