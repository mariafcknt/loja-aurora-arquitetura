# 3 - APIs e integrações

## Tipo de API por consumidor

A API pública da Aurora é REST sobre HTTPS com JSON. O estilo foi escolhido no ADR-002. Entre os módulos do monólito não há API de rede, pois um módulo chama o outro pela interface pública, dentro do processo.

| Consumidor                                              | Tipo de API        | Estilo e formato                                   | Motivo                                                                                                                 |
| ------------------------------------------------------- | ------------------ | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Site                                                    | Web                | REST, JSON                                         | Telas montadas a partir de recursos de catálogo, carrinho e pedido                                                     |
| Aplicativo                                              | Móvel              | REST, JSON                                         | Mesmo contrato do site. Versões antigas ficam instaladas (Q3)                                                          |
| Marketplace parceiro                                    | Integração         | REST, JSON, versionado                             | Consumidor externo que não controlamos. Exige contrato estável (Q3)                                                    |
| Operação logística                                      | Web                | REST, JSON                                         | Painel de estoque e expedição                                                                                          |
| Coletores do centro de distribuição                     | IoT                | REST, JSON, leituras em lote com Idempotency-Key | Aparelhos simples e com conexão instável. MQTT exigiria um broker próprio (e a equipe não tem time de infraestrutura) |
| Provedor de pagamento, transportadora e emissor de nota | Integração (saída) | Definido pelo fornecedor, isolado por adaptador    | A Aurora é consumidora e não controla o contrato                                                                       |

## API de Pedidos

O contrato no openapi.yaml vai ter três operações: POST /pedidos, GET /pedidos e GET /pedidos/{pedidoId}.

- **Efeito único (incidente 2):** POST /pedidos exige o cabeçalho Idempotency-Key. A mesma chave com o mesmo corpo devolve o pedido já criado (200) e nao cria outro. A chave é guardada por 24 horas (premissa).
- **Estoque (Q2):** a reserva acontece na criação do pedido. Sem saldo, a resposta é 409, antes de qualquer cobrança.
- **Pagamento:** o corpo leva só o token_pagamento emitido pelo provedor. Nenhum dado de cartão passa pela API.
- **Rastreabilidade (incidente 6):** o cabeçalho X-Correlacao-Id entra em todos os registros da chamada. Se faltar, a API gera um.
- **Valores:** preços e totais em centavos.

## Mapa de erros

Todo erro usa o mesmo corpo ErroAPI: codigo (para a automação), mensagem e detalhes (para pessoas).

| Situação                                    | HTTP  | `codigo`                 | O consumidor deve                            |
| ------------------------------------------- | ----- | ------------------------ | -------------------------------------------- |
| Corpo fora do contrato                      | 422 | dados_invalidos       | Corrigir a requisição                        |
| Token ausente ou inválido                   | 401 | nao_autenticado        | Autenticar de novo                           |
| Credencial sem permissão                    | 403 | sem_permissao         | Não repetir                                  |
| Pedido inexistente ou de outro cliente      | 404 | pedido_nao_encontrado  | Não repetir                                  |
| Item sem estoque                            | 409 | estoque_indisponivel   | Avisar o cliente                             |
| Chave de idempotência usada com outro corpo | 409 | idempotencia_conflito  | Gerar nova chave                             |
| Limite de tráfego excedido                  | 429 | limite_excedido        | Esperar o tempo de Retry-After             |
| Provedor de pagamento indisponível          | 503 | pagamento_indisponivel | Repetir com a mesma chave após Retry-After |

A recusa do pagamento não é erro da requisição, ela aparece na situacao do pedido (recusado).

## Evolução do contrato (Q3)

| Mudança                                                                | Classificação | O que acontece                                             |
| ---------------------------------------------------------------------- | ------------- | ---------------------------------------------------------- |
| Acrescentar campo opcional ou operação                                 | Compatível    | Fica na v1. Os consumidores ignoram campos desconhecidos |
| Renomear, remover ou mudar o tipo de um campo, ou torná-lo obrigatório | Incompatível  | Vira a /v2. A v1 continua por no mínimo 6 meses        |

- A v1 descontinuada responde com os cabeçalhos Deprecation e Sunset, e o marketplace parceiro é avisado por escrito na data do anúncio.
- A esteira compara o openapi.yaml novo com o publicado e bloqueia o merge de qualquer mudança incompatível na v1.

## Adaptadores de pagamento e transportadora (Q4)

```mermaid
flowchart LR
    PED["Módulo Pedidos"] -->|"API pública"| PAG["Módulo Pagamentos"]
    PED -->|"API pública"| ENT["Módulo Entrega"]
    PAG --> AP["Adaptador do provedor de pagamento"]
    ENT --> AT["Adaptador da transportadora"]
    AP --> PROV["Provedor de pagamento"]
    AT --> TRA["Transportadora"]
```

| Módulo     | Contrato da Aurora                                                          | O adaptador traduz                                                                                                                                         |
| ---------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pagamentos | autorizar(pedido, valor_centavos, token, chave) e estornar(autorizacao) | Vocabulário e códigos do provedor. Repassa a chave de idempotência, para que repetir a chamada não cobre duas vezes. Timeout vira pagamento_indisponivel |
| Entrega    | solicitar_entrega(pedido, endereco, itens e consultar_rastreio(codigo) | API, prazos e estados da transportadora para os estados da Aurora                                                                                          |

Trocar ou acrescentar uma transportadora cria um adaptador novo no módulo Entrega e não altera Pedidos, Estoque nem Pagamentos, como pede a medida de Q4.

## Plataforma de APIs

| Parte           | O que a Aurora usa                                                                                                                            |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Desenvolvimento | openapi.yaml como fonte do contrato, editado no Swagger Editor ou no VS Code e testado no Postman, com servidor simulado para o marketplace |
| Execução        | Gateway de borda com autenticação e limite de tráfego                                |
| Engajamento     | Documentação gerada do openapi.yaml e publicada em portal simples, com ambiente de teste para o marketplace parceiro                        |
