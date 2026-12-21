# ADR-002 — REST sobre HTTPS e JSON como estilo das APIs externas

## Contexto

No back end o monólito modular é consumido pelo site, pelo aplicativo, pelo marketplace parceiro, pela operação logística e pelos coletores do centro de distribuição. A Aurora também consome o provedor de pagamento, a transportadora e o emissor de nota fiscal. Este ADR decide o estilo das APIs externas.

## Forças

- **Q3 - Contrato:** a API de Pedidos evolui sem quebrar o aplicativo antigo nem o parceiro, com 6 meses de descontinuação.
- **Q1 - Pico:** 95% das consultas de produto em até 500ms.
- **Incidente 2:** o clique duplo não pode gerar dois pedidos.
- **Equipe pequena:** 15 pessoas, sem time de infraestrutura.
- **Consumidores:** o parceiro e os aparelhos dos coletores têm ciclos próprios, e a Aurora não controla a atualização deles.

## Alternativas

**A - REST com JSON.** O recurso /pedidos e os códigos HTTP dão semântica conhecida por todos os consumidores. O contrato é o openapi.yaml, verificável na esteira. A repetição segura vem da Idempotency-Key. Funciona em navegador, aplicativo e coletor sem proxy. Em contrapartida, uma tela pode precisar de mais de uma chamada.

**B - gRPC.** A mensagem binária é menor e o contrato .proto é rígido. Mas o navegador exige gRPC-Web e um proxy, a mensagem binária é mais difícil de inspecionar nos registros e o parceiro teria de adotar a tecnologia. A vantagem de desempenho pouco pesa quando o pico é de 3 pedidos por segundo.

**C - GraphQL.** Cada tela pede só os campos de que precisa. Mas exige autorização por campo, limite de profundidade e tratamento do problema N+1, e o cache HTTP por endereço deixa de funcionar. Site e aplicativo têm necessidades parecidas, então o ganho não compensa o custo.

**D - WebSocket.** Serve para avisos em tempo real. A Aurora não tem requisito disso, e cada conexão aberta consome recursos e não guarda mensagens de quem está desconectado.

## Decisão

A alternativa adotada foi a A: REST sobre HTTPS com JSON para todos os consumidores externos, com contrato em OpenAPI, versão no caminho (/v1) e Idempotency-Key na criação de pedido. Os coletores usam o mesmo REST, em lote.

O caso API do Twitter ajuda a sustentar a decisão. Em 2012, a versão 1.1 deu 6 meses para a migração. Em 2018, a troca das conexões contínuas por chamadas da plataforma ao consumidor obrigou cada aplicativo a ter endereço público, certificado e disponibilidade permanente, e alguns produtos encerraram. Em 2023, o acesso gratuito acabou com 7 dias de prazo. A lição é que a API pública é uma fronteira que o consumidor não controla. Por isso a Aurora:

- Mantém o estilo de requisição e resposta, que é o mais estável para o parceiro, e não muda o estilo de interação depois;
- Se compromete com 6 meses de descontinuação e avisa no cabeçalho Sunset;
- Isola os fornecedores atrás de adaptadores, porque a Aurora também depende de contratos alheios e deve poder sair deles.

No entanto, vale citar que o Twitter tinha milhares de consumidores desconhecidos, e a Aurora tem poucos e conhecidos. Por isso o ADR aproveita o método e não a escala.

## Consequências

- **Positivas:** uma tecnologia que todos os consumidores já usam, contrato verificável na esteira, repetição segura de pedidos e adaptadores que protegem a Aurora de mudanças dos fornecedores.
- **Negativas:** telas que precisem de vários recursos farão várias chamadas, e o REST puro não avisa mudanças em tempo real.
- **Risco:** sem a verificação automática, o contrato se desgasta. A esteira precisa bloquear mudanças incompatíveis na v1.

## Evidências

- openapi.yaml, validado como OpenAPI 3.0.3.
- POC 1: a API cumpre o contrato, devolve o mesmo pedido para a mesma Idempotency-Key, responde 401, 403, 429 e 200, e registra a correlação.
- Comparação do contrato na esteira, que bloqueia mudança incompatível na v1.
- [Caso Twitter](https://marco-mendes.github.io/arquitetura-software/modulo-2-apis/casos-reais/).

## Revisão

Reavaliar se ocorrer um destes gatilhos:

1. Um módulo for extraído como serviço (ver ADR-001): avaliar gRPC entre serviços internos.
2. Duas ou mais telas do aplicativo precisarem de 3 ou mais chamadas em sequência para abrir: avaliar um backend for frontend ou GraphQL.
3. Surgir o requisito de acompanhar a entrega em tempo real: avaliar WebSocket ou notificação.
