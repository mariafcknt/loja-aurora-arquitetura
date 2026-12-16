# 1 - Contexto e qualidade

## Diagrama de contexto

```mermaid
flowchart LR
    CLI["Cliente e atendimento"] -->|"catálogo, carrinho, pedido"| AUR
    LOG["Operação logística"] -->|"estoque e expedição"| AUR
    MKT["Marketplace parceiro"] -->|"catálogo e pedidos"| AUR
    AUR["<b>Backend da Loja Aurora</b>"]
    AUR -->|"autorização e estorno"| PAG["Provedor de pagamento"]
    AUR -->|"entrega e rastreio"| TRA["Transportadora"]
    AUR -->|"emissão da nota"| NF["Emissor de nota fiscal"]
```

## Cenários de qualidade

### Q1 - Pico

| Elemento     | Descrição                                                                                                                        |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| **Fonte**    | Clientes do site, do aplicativo e do marketplace parceiro                                                                        |
| **Estímulo** | 120 pedidos por minuto, com navegação intensa no catálogo                                                                        |
| **Ambiente** | Black Friday, operação normal                                                                                                    |
| **Artefato** | Consulta de catálogo, carrinho e criação de pedido                                                                               |
| **Resposta** | Cada capacidade atende sem competir por recursos com as outras                                                                   |
| **Medida**   | 95% de consulta de produto ≤ 500ms, 95% de criação de pedido ≤ 2s, sucesso ≥ 99,9%, capacidade testada de 180 pedidos por minuto |

### Q2 - Estoque

| Elemento     | Descrição                                                                                           |
| ------------ | --------------------------------------------------------------------------------------------------- |
| **Fonte**    | Dois clientes em canais diferentes                                                                  |
| **Estímulo** | Finalização simultânea da compra do último item em estoque                                          |
| **Ambiente** | Black Friday, operação normal                                                                       |
| **Artefato** | Reserva de estoque e confirmação do pedido                                                          |
| **Resposta** | Só uma reserva de item é aceita, e o outro cliente recebe aviso de "indisponível" antes da cobrança |
| **Medida**   | 0 pedidos confirmados acima do saldo, saldo exibido com atraso ≤ 5s                                 |

### Q3 - Contrato

| Elemento     | Descrição                                                                                                   |
| ------------ | ----------------------------------------------------------------------------------------------------------- |
| **Fonte**    | Time de backend                                                                                             |
| **Estímulo** | Publicar nova versão da API de Pedidos que altera um campo                                                  |
| **Ambiente** | Produção, com versões antigas do aplicativo instaladas                                                      |
| **Artefato** | Contrato da API de Pedidos                                                                                  |
| **Resposta** | A mudança é compatível e a versão anterior continua funcionando                                             |
| **Medida**   | 0 falhas na versão anterior, descontinuação mínima de 6 meses, mudanças incompatíveis bloqueadas na esteira |

### Q4 - Modificabilidade

| Elemento     | Descrição                                                                                           |
| ------------ | --------------------------------------------------------------------------------------------------- |
| **Fonte**    | Área de logística                                                                                   |
| **Estímulo** | Trocar ou acrescentar uma transportadora                                                            |
| **Ambiente** | Desenvolvimento normal do time                                                                      |
| **Artefato** | Integração de entrega                                                                               |
| **Resposta** | A mudança fica restrita a um adaptador de transportadora                                            |
| **Medida**   | 1 módulo alterado e 0 nos módulos de domínio, até 5 dias úteis de esforço, implantação em até 1 dia |
