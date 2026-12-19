# Aula 05 AWS SAA-C03 — Desacoplamento, Mensageria e Arquiteturas Orientadas a Eventos (SQS, SNS, EventBridge e Step Functions)

Foco: Domínio 2 — Arquiteturas Resilientes (26% do exame) | Semana 3 de 12 (Cronograma para Feb/Mar 2027)


# 1. Visão Arquitetural e Conceitos Fundamentais


## Amazon SQS (Modelo Pull / Filas de Mensagens)

O Amazon Simple Queue Service (SQS) provê filas distribuídas e totalmente gerenciadas para desacoplamento de componentes assíncronos.

- Standard Queue: Oferece vazão tecnicamente ilimitada de transações por segundo (TPS). A entrega é classificada como at-least-once (pelo menos uma vez), o que implica eventual duplicação de mensagens. A ordenação é no padrão best-effort (não há garantia estrita de ordem sequencial).

- FIFO Queue (.fifo): Garante entrega exactly-once e ordenação rigorosa no modelo first-in, first-out. A taxa base suporta 300 msg/s (ou 3.000 msg/s com batching de 10 mensagens), expansível por meio do modo High Throughput. O agrupamento estrito e a ordenação são mantidos por partição usando o MessageGroupId. Mensagens com o mesmo MessageDeduplicationId dentro da janela de deduplicação de 5 minutos são automaticamente descartadas se enviadas repetidamente.

- Visibility Timeout: Janela de tempo (padrão de 30 segundos, ajustável de 0 segundos a 12 horas) em que uma mensagem lida por um consumidor permanece invisível para outros workers para prevenir processamento concorrente. Caso o consumidor falhe ou não apague a mensagem antes do fim do timeout, ela se torna visível novamente na fila.

- Dead-Letter Queue (DLQ): Fila de destino de isolamento para mensagens que excedem o parâmetro maxReceiveCount sem confirmação de processamento bem-sucedido (DeleteMessage), viabilizando análise de erros e depuração de payloads anômalos.

- Long Polling (ReceiveMessageWaitTimeSeconds): Permite que a chamada de API do consumidor aguarde até 20 segundos pela chegada de uma mensagem quando a fila está vazia. Reduz drasticamente custos de API e elimina respostas vazias desnecessárias.


## Amazon SNS (Modelo Push / Pub-Sub)

O Amazon Simple Notification Service (SNS) é um serviço de publicação/assinatura (Pub-Sub) gerenciado com entrega orientada a push em larga escala.

- Distribuição Paralela: Os produtores emitem mensagens para tópicos lógicos, que por sua vez replicam e enviam o payload em paralelo a múltiplos assinantes heterogêneos: Amazon SQS, AWS Lambda, endpoints HTTP/HTTPS, e-mail e SMS.

- Padrão Fan-Out: Arquitetura canônica que conecta um único tópico SNS a múltiplas filas SQS dedicadas. Isso viabiliza o processamento paralelo, isolado e assíncrono de um mesmo evento central por múltiplos subsistemas independentes.

- Message Filtering: Filtros configurados via políticas declarativas em JSON na própria assinatura do tópico. A validação avalia os atributos da mensagem no SNS, roteando apenas eventos relevantes para o assinante e evitando invocações de computação supérfluas.


## Amazon EventBridge (Barramento de Eventos Corporativo)

O Amazon EventBridge é um barramento de eventos sem servidor que roteia dados contextuais em tempo real a partir de origens AWS, microsserviços customizados e aplicações SaaS integradas.

- Roteamento Baseado em Conteúdo: Avalia o payload JSON do evento contra regras declarativas (Event Patterns), roteando mensagens para mais de 20 alvos nativos na AWS.

- Event Archive & Replay: Permite persistir fluxos integrais de eventos em arquivos imutáveis com retenção parametrizada e reproduzi-los sob demanda para homologação, recuperação de desastres ou testes de regressão.

- Schema Registry: Descoberta automática e versionamento de contratos de esquemas de dados (OpenAPI/JSONSchema), permitindo gerar tipagem de código em linguagens como Java, Python e TypeScript.

- EventBridge Scheduler: Mecanismo centralizado de agendamento de tarefas com suporte a expressões cron, taxas periódicas (rate) e disparos únicos pontuais (one-time schedules), com capacidade nativa de retentativa e janelas flexíveis de tempo.


## AWS Step Functions (Orquestração de Workflows Distribuídos)

O Step Functions fornece orquestração visual de fluxos de trabalho baseados em máquinas de estado dirigidas por eventos.

- Elementos de Controle: Suporte nativo a branches condicionais (Choice), execução paralela (Parallel), iteração distribuída (Map), controle temporal (Wait), e tratamento de erros declarativo com blocos de retentativa (Retry) e desvio de exceção (Catch).

- Standard Workflows: Execuções de longa duração (até 1 ano), garantia de execução estrita exactly-once, histórico visual detalhado e auditoria granular. Ideal para aprovações manuais, pipelines corporativos e coordenação de transações distribuídas (Saga Pattern).

- Express Workflows: Projetado para ingestão de eventos e processamento intensivo de alta vazão (>100.000 eventos/s) com duração máxima de 5 minutos e modelo de execução at-least-once, entregando menor custo por transação.


# 2. Diagramas de Arquitetura


## Diagrama 1 — Padrão Fan-Out (SNS + SQS)

```mermaid
flowchart LR
    P[Produtor] --> SNS[Amazon SNS]
    SNS --> Q1[Fila SQS A]
    SNS --> Q2[Fila SQS B]
    SNS --> FN[Lambda]
    Q1 --> C1[Consumidor A]
    Q2 --> C2[Consumidor B]
```


## Diagrama 2 — Guia de Escolha: SQS, SNS, EventBridge e Step Functions

```mermaid
flowchart TD
    A[Qual padrão?] --> B{Fila para processamento assíncrono}
    B -- Sim --> SQS[Amazon SQS]
    A --> C{Publicar para muitos assinantes}
    C -- Sim --> SNS[Amazon SNS]
    A --> D{Roteamento por regras/eventos}
    D -- Sim --> EB[Amazon EventBridge]
    A --> E{Orquestrar workflow com estado}
    E -- Sim --> SF[AWS Step Functions]
```


## Diagrama 3 — Ciclo de Vida de Mensagem no Amazon SQS (Visibility Timeout e DLQ)

```mermaid
sequenceDiagram
    participant P as Produtor
    participant Q as SQS
    participant C as Consumidor

    P->>Q: Envia mensagem
    C->>Q: ReceiveMessage
    Q-->>C: Mensagem + Visibility Timeout
    alt Processamento concluído
        C->>Q: DeleteMessage
    else Timeout ou falha
        Q-->>C: Mensagem fica disponível novamente
    end
    Note over Q,C: Se exceder maxReceiveCount, envia à DLQ
```


## Diagrama 4 — Orquestração com EventBridge e Step Functions

```mermaid
flowchart LR
    E[EventBridge] --> SF[State Machine]
    SF --> T1[Task 1]
    T1 --> C{Sucesso?}
    C -- Sim --> T2[Task 2]
    C -- Não --> R[Retry / Catch]
    R --> DLQ[Fallback / Notificação]
    T2 --> D[Resultado]
```


# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| Cenário / Requisito | Solução Ideal | Por que não as alternativas? |
| --- | --- | --- |
| Absorver picos súbitos de tráfego protegendo um backend lento | Amazon SQS | Chamadas síncronas derrubam o backend com sobrecarga de conexões. O SNS não retém mensagens se o consumidor estiver offline. |
| Garantir ordem estrita de execução e ausência de duplicidade em transações financeiras | Amazon SQS FIFO | O SQS Standard opera com entrega at-least-once e ordenação best-effort, permitindo duplicações e mensagens fora de ordem sob alta concorrência. |
| Notificar simultaneamente múltiplos microsserviços independentes a partir de um único evento | Padrão Fan-Out (SNS + múltiplas filas SQS) | Conectar múltiplos consumidores a uma única fila SQS gera concorrência: o primeiro worker a processar remove a mensagem, impedindo que os demais subsistemas a recebam. |
| Roteamento sofisticado de eventos com integração a parceiros SaaS e necessidade de reprocessamento histórico | Amazon EventBridge | O SNS não suporta nativamente ingestão direta de SaaS via Webhooks gerenciados e não possui funcionalidades de Event Archive & Replay. |
| Orquestração de pipeline de pedidos com etapas assíncronas, compensação de falhas e espera de até 48 horas | AWS Step Functions (Standard) | O AWS Lambda possui tempo máximo de execução de 15 minutos (900 segundos). Scripts cron em EC2 exigem gerência de infraestrutura e persistência de estado customizada. |


# 4. Boas Práticas nos 4 Pilares do Exame


## Segurança

- Criptografia em Trânsito e Repouso: Utilize SSE-SQS ou chaves gerenciadas no AWS KMS (SSE-KMS) para filas SQS e tópicos SNS. Habilite TLS para proteção em trânsito.

- Resource-Based Policies: Configure políticas explícitas em tópicos SNS e barramentos EventBridge restringindo o acesso unicamente a instâncias autorizadas ou contas específicas na organização AWS.

- Isolamento de Rede: Use VPC Endpoints de interface (AWS PrivateLink) para SQS, SNS e EventBridge, mantendo o tráfego restrito ao backbone seguro da AWS sem transitar pela Internet pública.


## Resiliência

- Gestão de DLQ e Alarmes: Associe sempre uma Dead-Letter Queue com alarme no Amazon CloudWatch disparando se ApproximateNumberOfMessagesVisible > 0, viabilizando atuação imediata antes de descartes definitivos.

- Dimensionamento do Visibility Timeout: Defina o Visibility Timeout do SQS como no mínimo 6 vezes a duração média de processamento da tarefa, mitigando reprocessamento duplicado indevido.

- Backoff Exponencial com Jitter: Implemente retentativas com temporização progressiva e ruído aleatório em chamadas de consumidores SQS e integrações de tópicos SNS.


## Performance

- Adoção Universal de Long Polling: Ajuste ReceiveMessageWaitTimeSeconds = 20 nas propriedades da fila para reduzir o consumo de chamadas de pooling ociosas e minimizar latência de entrega.

- High Throughput FIFO: Habilite o particionamento expandido no SQS FIFO para escalar mensagens por segundo proporcionalmente à dispersão de MessageGroupId.

- Processamento em Lote (Batching): Utilize requisições de leitura e gravação em lote (SendMessageBatch, DeleteMessageBatch) para agregar até 10 mensagens (ou 256 KB) por transação.


## Otimização de Custos

- Eliminação de Short Polling: O Long Polling reduz em até 95% o volume de requisições de API ReceiveMessage vazias, impactando diretamente a fatura de SQS.

- Workflows Adequados: Empregue Express Workflows no Step Functions para fluxos de processamento rápido (< 5 minutos) com alta volumetria, evitando os custos de transição de estado dos Standard Workflows.

- Message Filtering no SNS: Aplique regras de filtragem na assinatura para evitar chamadas de rede e invocações de funções Lambda que apenas descartariam o evento localmente.


# 5. Questões Comentadas no Estilo SAA-C03


## Questão 1

Uma aplicação corporativa de faturamento processa notas fiscais assincronamente a partir de uma fila Standard do Amazon SQS. Em média, os workers executam validações tributárias e cálculos contábeis que levam 45 segundos por mensagem. Recentemente, a equipe de auditoria identificou que aproximadamente 15% das notas fiscais foram geradas em duplicidade no banco de dados relacional. A fila SQS foi criada com configurações padrão. Qual arquitetura e ajuste de configuração resolverá a causa raiz deste problema com o menor esforço operacional?

- A) Migrar imediatamente a fila para o formato SQS FIFO e definir a deduplicação automática baseada em hash SHA-256.

- B) Aumentar o Visibility Timeout da fila SQS para no mínimo 90 segundos ou estender dinamicamente o tempo de visibilidade através do método ChangeMessageVisibility durante o processamento.

- C) Configurar uma Dead-Letter Queue (DLQ) com maxReceiveCount = 1 para mover as mensagens concorrentes antes de serem processadas novamente.

- D) Reduzir o parâmetro ReceiveMessageWaitTimeSeconds da fila para 0 segundos, forçando a leitura síncrona imediata via Short Polling.

Gabarito: B

Justificativa detalhada:

- Alternativa A está incorreta: Embora SQS FIFO elimine duplicidades inerentes do transporte, ela impõe limites de throughput e exige refatoração de código com parâmetros específicos de grupo (MessageGroupId). No cenário descrito, a causa raiz da duplicação não é o transporte da fila Standard, mas o estouro do Visibility Timeout.

- Alternativa B está correta: O Visibility Timeout padrão de uma fila SQS é de 30 segundos. Como a rotina de trabalho leva 45 segundos, a mensagem voltava a ficar visível para outros workers antes que o primeiro concluísse sua execução e a deletasse. Estender o timeout para 90 segundos (ou utilizar heartbeats com ChangeMessageVisibility) dá tempo hábil para a conclusão sem que outros nós enxerguem a mesma mensagem.

- Alternativa C está incorreta: Definir maxReceiveCount = 1 enviará notas fiscais legítimas para a DLQ no exato momento em que o timeout expirar na primeira tentativa, provocando perda de processamento e inconsistência operacional grave.

- Alternativa D está incorreta: O Short Polling apenas altera o comportamento de retorno imediato do pooling vazio na API; não tem nenhuma relação com o controle de concorrência ou visibilidade de mensagens já lidas.


## Questão 2

Um e-commerce precisa construir um fluxo transacional para processar pagamentos de alto valor. O processo envolve verificar inventário, autorizar pagamento, acionar uma análise antifraude externa especializada que pode demorar até 20 minutos para responder via webhook e, caso o risco seja reprovado, emitir estornos coordenados em diferentes microsserviços legados. A conformidade do negócio exige que cada transação seja executada rigorosamente uma única vez e audite o histórico do fluxo. Qual arquitetura atende a todos os requisitos técnicos e operacionais?

- A) Implementar uma função AWS Lambda monolítica configurada com timeout estendido de 30 minutos e acoplada a um Amazon SNS.

- B) Orquestrar o fluxo utilizando um AWS Step Functions Standard Workflow, utilizando tarefas baseadas em Task Token para aguardar o webhook externo e blocos de Retry/Catch para executar transações compensatórias.

- C) Desenvolver a orquestração via Step Functions Express Workflow configurado para alta vazão com endpoints assíncronos.

- D) Configurar uma fila Amazon SQS Standard com Visibility Timeout de 25 minutos direcionando eventos para contêineres no Amazon ECS.

Gabarito: B

Justificativa detalhada:

- Alternativa A está incorreta: O tempo máximo absoluto de execução de uma função AWS Lambda é de 15 minutos (900 segundos). Não é possível configurar timeouts superiores a essa restrição.

- Alternativa B está correta: O Step Functions Standard Workflow suporta durações de até 1 ano, garante semântica de execução exactly-once, mantém trilha de auditoria visual de estados e viabiliza a implementação de transações compensatórias (Saga Pattern) usando blocos Catch. A integração com Task Tokens (.waitForTaskToken) pausa a execução com custo de processamento zero até o recebimento do callback do sistema antifraude.

- Alternativa C está incorreta: Express Workflows têm limite rígido de 5 minutos de duração e operam com garantia at-least-once, não sendo adequados para processos com espera externa de 20 minutos nem para fluxos financeiros que exigem auditoria rigorosa de execução única.

- Alternativa D está incorreta: O SQS não provê coordenação nativa de estados nem orquestração de rollbacks transacionais (Sagas); implementar compensações lógicas entre serviços legados dentro de instâncias ECS elevaria a complexidade operacional e os riscos de inconsistência.


# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero / Free Tier)

- Passo 1 — Provisionamento das Filas SQS:
No console do Amazon SQS, clique em Criar fila. Selecione o tipo Standard e defina o nome como dlq-pedidos. Mantenha os parâmetros padrão e conclua a criação. Em seguida, crie uma segunda fila Standard denominada fila-pedidos. Na seção de configuração, altere o tempo de espera de recebimento (ReceiveMessageWaitTimeSeconds) para 20 segundos (Long Polling). Na seção Dead-letter queue, habilite a opção, aponte para dlq-pedidos e estipule o Maximum receives (maxReceiveCount) como 3.

- Passo 2 — Criação do Tópico SNS e Subscrição:
Acesse o console do Amazon SNS e crie um tópico padrão chamado topico-pedidos. Após a criação, vá até a aba Assinaturas e clique em Criar assinatura. Escolha o protocolo Amazon SQS e selecione o ARN correspondente à fila fila-pedidos. Salve a assinatura e observe que o SNS atualiza automaticamente a política de acesso (Access Policy) da fila para autorizar o disparo de mensagens.

- Passo 3 — Teste de Roteamento e Publicação:
No tópico SNS, selecione Publicar mensagem. No corpo da mensagem, insira o JSON {"pedidoId": "BR-1029", "valor": 450.00}. Em Atributos da mensagem, crie um atributo do tipo String com nome tipo e valor pedido. Publique a mensagem. No console do SQS, abra a fila-pedidos, clique em Enviar e receber mensagens, inicie o Poll for messages e verifique a mensagem recebida encapsulada no envelope JSON do SNS.

- Passo 4 (Opcional) — Barramento com EventBridge:
Navegue até o Amazon EventBridge, selecione Regras no barramento default e crie uma regra de teste com um padrão de eventos simples direcionado para disparar uma notificação ou log no CloudWatch. Simule o envio manual de um evento formatado em JSON pelo console para constatar o roteamento.

- Passo 5 — Limpeza de Recursos (Cleanup):
Para evitar cobranças residuais ou ocupação desnecessária no ambiente: exclua a assinatura e o tópico topico-pedidos no SNS; delete as filas fila-pedidos e dlq-pedidos no SQS; remova a regra de teste criada no EventBridge.


# 7. Legenda Simplificada dos Serviços AWS

| Serviço / Conceito | Definição Rápida para o Exame SAA-C03 |
| --- | --- |
| Amazon SQS Standard | Fila distribuída de alta vazão com ordenação best-effort e entrega at-least-once. |
| Amazon SQS FIFO | Fila sequencial estrita (first-in, first-out) com entrega exactly-once e deduplicação automática de 5 min. |
| Visibility Timeout | Janela temporal na qual uma mensagem consumida permanece oculta para evitar duplicidade de processamento. |
| Long Polling | Espera ativa de até 20s na leitura do SQS que reduz custos de chamadas de API vazias. |
| Dead-Letter Queue (DLQ) | Fila de contenção para isolar mensagens que excedem o limite de tentativas de falha (maxReceiveCount). |
| Amazon SNS | Barramento Pub-Sub push para disseminação de mensagens em larga escala para múltiplos assinantes. |
| Padrão Fan-Out | Topologia onde um tópico SNS distribui mensagens simultaneamente para várias filas SQS dedicadas. |
| SNS Message Filtering | Expressões JSON na assinatura que desviam para o consumidor apenas as mensagens pertinentes. |
| Amazon EventBridge | Barramento de eventos serverless com roteamento por conteúdo de serviços AWS, SaaS e código próprio. |
| Archive & Replay | Armazenamento de eventos históricos no EventBridge para reprocessamento e testes sob demanda. |
| Step Functions Standard | Orquestração de workflows de longa duração (até 1 ano) com execução exactly-once e auditoria. |
| Step Functions Express | Orquestração de workflows rápidos (< 5 min) e econômicos para cargas intensivas de alta vazão. |
| Saga Pattern | Padrão arquitetural que coordena transações distribuídas por meio de passos sequenciais e compensatórios. |


# 8. Referências Oficiais da Documentação AWS

- Guia do Exame AWS SAA-C03

- Amazon SQS Developer Guide

- Amazon SNS Developer Guide

- Amazon EventBridge User Guide

- AWS Step Functions Developer Guide


# 9. Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)

| Camada | Nome | Unidade de Dados | O que enxerga / Função Principal | Protocolos Típicos | Serviços AWS Relacionados |
| --- | --- | --- | --- | --- | --- |
| L7 | Aplicação | Dados / Payload | Dados semânticos, cabeçalhos HTTP, rotas REST, cookies e contexto de aplicação. | HTTP, HTTPS, gRPC, DNS, SMTP, FTP | Application Load Balancer (ALB), AWS WAF, Amazon CloudFront, API Gateway |
| L6 | Apresentação | Dados | Tradução, serialização de formatos e criptografia/descriptografia de dados. | TLS/SSL, JSON, XML, JPEG, Base64 | AWS Certificate Manager (ACM), KMS |
| L5 | Sessão | Dados | Inicialização, manutenção, sincronização e encerramento de conexões lógicas. | Sockets, RPC, NetBIOS, PPTP | Amazon API Gateway (WebSockets) |
| L4 | Transporte | Segmento (TCP) / Datagrama (UDP) | Portas de origem e destino, controle de fluxo e integridade ponta a ponta. | TCP, UDP | Network Load Balancer (NLB), AWS Global Accelerator |
| L3 | Rede | Pacote | Endereçamento IP de origem e destino, comutação de pacotes e tabelas de rotas. | IPv4, IPv6, ICMP, IPsec, BGP | VPC, Route Tables, NAT Gateway, Transit Gateway, Direct Connect |
| L2 | Enlace | Quadro (Frame) | Endereçamento físico (MAC Address) e controle de acesso ao meio local. | Ethernet (802.3), Wi-Fi (802.11), VLAN (802.1Q), ARP | VPC Subnets, Interfaces de Rede Elásticas (ENI) |
| L1 | Física | Bit | Transmissão de sinais elétricos, pulsos ópticos ou frequências de rádio. | Cabos de cobre, Fibra óptica, Transceivers 100G | Conexões físicas do AWS Direct Connect, Racks do AWS Outposts |
