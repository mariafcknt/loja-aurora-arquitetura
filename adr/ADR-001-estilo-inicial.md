# ADR-001 — Começar como monólito modular

## Contexto

A Loja Aurora vai substituir a aplicação única que atende o site, o aplicativo e o marketplace parceiro. São oito capacidades (catálogo, carrinho, pedidos, pagamentos, estoque, entrega, nota fiscal e notificações) e três times de cinco pessoas, sem time de infraestrutura.

## Forças

- **Q1 - Pico:** 180 pedidos por minuto testados, com 95% de consulta ≤ 500ms e de pedido ≤ 2s.
- **Q2 - Estoque:** nenhum pedido confirmado acima do saldo.
- **Q3 e Q4:** contrato que evolui sem quebrar e troca de transportadora em um módulo só.
- **Equipe pequena:** 15 pessoas precisam operar o que construírem.
- **Incidente 1:** busca, carrinho e pedido disputam o mesmo banco. O problema é a mistura de dados e responsabilidades, e não a implantação única.

## Alternativas

**A. Monólito em camadas.** Simples e barato, mas separa por responsabilidade técnica e não por capacidade. Nada impede que Carrinho e Pedidos usem as mesmas tabelas, que é o acoplamento do incidente 1.

**B. Microkernel.** Serve a um núcleo estável com variações em plugins. A Aurora tem oito capacidades com regras próprias, e não um fluxo único com variantes. Só pagamento e transportadora se parecem com plugins.

**C. Monólito modular.** Uma implantação, um módulo por capacidade, com API pública e dados próprios. Mantém o custo de operar um processo e a transação local, e permite extrair um módulo depois. Escala só pela réplica do processo inteiro.

## Decisão

A alternativa adota foi a C, com camadas dentro de cada módulo e a importação do catálogo como pipes and filters.

- Os módulos separados e com um único escritor por dado corrigem o acoplamento do incidente 1.
- Reserva de estoque e pedido ficam no mesmo processo, com transação local (Q2).
- Uma só implantação é operável por 15 pessoas, mesmo sem um time de infraestrutura.

O caso Prime Video sustenta o método. Uma equipe da Amazon passou um serviço distribuído para um processo único e cortou o custo de infraestrutura em mais de 90% porque o custo vinha de coordenar etapas e mover dados entre fronteiras. O artigo é concluído dizendo que a escolha entre microsserviços e monólito deve ser feita caso a caso, e a equipe teve de voltar a distribuir o serviço depois, quando uma instância não bastou. Por isso a Aurora fixa primeiro as fronteiras lógicas e só distribui com medição.

## Consequências

- **Positivas:** uma implantação a operar, consistência local no estoque e fronteiras prontas para extração.
- **Negativas:** a escala é pelo processo inteiro, uma falha derruba todas as capacidades e todos os times implantam o mesmo artefato.
- **Risco:** sem verificação automática, os módulos viram só pastas. A esteira deve reprovar o acesso a classe interna de outro módulo.

## Evidências

- Diagrama de módulos presente no documento "2-estilo-e-estrutura".
- POC 1, com o módulo Pedidos em camadas e a verificação de fronteira no arquivo "evidencia.md".
- Teste de carga a 180 pedidos por minuto.
- M. Kolny, _Scaling up the Prime Video audio/video monitoring service and reducing costs by 90%_, 2023 ([link do PDF do artigo](https://www.wudsn.com/productions/www/site/news/2023/2023-05-08-microservices-01.pdf)).

## Revisão

Reavaliar se caso ocorra um destes gatilhos:

1. O teste a 180 pedidos por minuto não atinge Q1 mesmo com réplicas, e um módulo domina os recursos.
2. Dois incidentes em um trimestre em que a falha de um módulo afeta outros.
3. Em mais da metade das implantações de um trimestre, a mudança de um módulo exige coordenar outro time.
