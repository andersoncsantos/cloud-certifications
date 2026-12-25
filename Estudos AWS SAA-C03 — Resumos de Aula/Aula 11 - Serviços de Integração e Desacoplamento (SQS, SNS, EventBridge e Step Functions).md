# Aula 11 AWS SAA-C03 — Serviços de Integração e Desacoplamento (SQS, SNS, EventBridge e Step Functions)

> **Foco:** Domínio 2 — Arquiteturas Resilientes (26% do exame) & Domínio 3 — Alta Performance (24%) | **Semana 6 de 12** | **Preparação para Fev/Mar 2027**
>
> **Legenda de destaques:** 🟡 regras, conceitos críticos e armadilhas de prova | 🟢 boas práticas, soluções ideais e respostas corretas

---

# 1. Visão Arquitetural e Conceitos Fundamentais

Na prova **SAA-C03**, o desacoplamento de aplicações é um dos padrões mais cobrados para garantir **alta disponibilidade, resiliência a falhas e escalabilidade independente** entre microsserviços. É essencial saber diferenciar **filas (SQS)**, **tópicos Pub/Sub (SNS)**, **barramento de eventos (EventBridge)** e **orquestração de workflows (Step Functions)**.

## Amazon SQS (Simple Queue Service — Mensageria Ponto a Ponto / Pull)

- **Modelo:** Consumidores fazem *pull* (polling) das mensagens. Desacopla produtor e consumidor.
- **Tipos de Fila:**
  - **Standard Queue:** Throughput praticamente ilimitado, entrega ==at-least-once== e ordenação ==best-effort== (pode haver duplicatas e fora de ordem).
  - **FIFO Queue (`.fifo`):** Ordenação estrita e processamento <mark style="background-color: #b7f7c4; color: #000000;">exactly-once</mark>. Throughput padrão de ==300 msg/s== (`3.000 msg/s` com batching; maior com *High Throughput Mode*).
- **Conceitos-Chave de Prova:**
  - **Visibility Timeout:** Tempo em que a mensagem fica oculta após leitura (padrão ==30s; máx. 12h==). Se o consumidor falhar, ela volta para a fila.
  - **Dead-Letter Queue (DLQ):** Fila auxiliar para onde mensagens que falham após `maxReceiveCount` tentativas são enviadas para análise posterior.
  - **Long Polling (`WaitTimeSeconds` 1–20s):** Reduz chamadas vazias e <mark style="background-color: #b7f7c4; color: #000000;">diminui custos e latência</mark>.
  - **Message Retention:** Padrão de 4 dias (configurável de 1 minuto a ==14 dias==).
  - **Tamanho Máximo:** ==1 MiB (1.048.576 bytes)== *(anteriormente 256 KB; para payloads maiores, use o SQS Extended Client Library com Amazon S3)*.

## Amazon SNS (Simple Notification Service — Pub/Sub / Push)

- **Modelo:** *Push* (um produtor publica em um tópico e **múltiplos assinantes** recebem simultaneamente).
- **Assinantes Suportados:** SQS, Lambda, HTTP/HTTPS, Email, SMS, Kinesis Data Firehose, Mobile Push.
- **Padrão Fan-out:** Publicar uma única mensagem em um tópico **SNS** que envia cópias para <mark style="background-color: #b7f7c4; color: #000000;">múltiplas filas SQS</mark> independentes (ex.: processamento de pedido + faturamento + estoque + e-mail).
- **Message Filtering:** Permite filtrar mensagens por atributos usando *Subscription Filter Policies* (evita que consumidores recebam eventos irrelevantes).
- **SNS FIFO:** Garante ordenação e entrega *exactly-once*, porém ==apenas assinantes SQS FIFO== são suportados.

## Amazon EventBridge (Barramento de Eventos Serverless)

- **Evolução do CloudWatch Events:** Ideal para arquiteturas *event-driven* complexas.
- **Fontes de Eventos:** +200 serviços AWS, **aplicações SaaS de terceiros** (ex.: Datadog, Zendesk, Shopify, Stripe) e aplicações customizadas.
- **Regras e Roteamento Inteligente:** Filtra eventos com base no **conteúdo JSON do evento** (*Content-based filtering*) e roteia para até 5 destinos por regra (Lambda, Step Functions, SQS, SNS, API Destinations, ECS, etc.).
- **Diferenciais de Prova:**
  - **Schema Registry:** Descobre e versiona schemas de eventos automaticamente.
  - **Event Archive & Replay:** Arquiva eventos e permite reprocessá-los posteriormente.
  - **EventBridge Scheduler / Pipes:** Agendamentos em larga escala e integrações ponto a ponto com enriquecimento.

## AWS Step Functions (Orquestração de Workflows)

- **Função:** Coordena múltiplos serviços AWS (Lambda, ECS, SQS, DynamoDB, Glue, Batch) em uma **máquina de estados visual** (*Amazon States Language — ASL* em JSON).
- **Tipos de Workflow:**
  - **Standard:** Duração de ==até 1 ano==, execução ==exactly-once==, histórico completo de auditoria. Cobrado por **transição de estado**.
  - **Express:** Duração máxima de ==5 minutos==, execução ==at-least-once== (ou *at-most-once*), altíssimo throughput (100k+ execuções/s). Cobrado por número de execuções e duração.
- **Vantagens:** Tratamento nativo de erros (*Retry* e *Catch*), execução paralela, espera por aprovação humana (*Callback Pattern / Wait for Task Token*).

---

# 2. Diagramas de Arquitetura (Mermaid)

### 1. Padrão Fan-out: SNS + SQS + DLQ

```mermaid
flowchart LR
    OrderSvc["Serviço de Pedidos"] --> SNS["Amazon SNS<br/>(Tópico: PedidosCriados)"]
    
    SNS -- "Filter: pagamento" --> SQS_Pay["SQS Pagamento"]
    SNS -- "Filter: estoque" --> SQS_Inv["SQS Estoque"]
    SNS -- "Filter: email" --> SQS_Email["SQS Notificações"]
    
    SQS_Pay --> LambdaPay["Lambda Pagamento"]
    LambdaPay -. "Falhas > 3x" .-> DLQ["SQS Dead-Letter Queue<br/>(Análise / Reprocessamento)"]
```

```mermaid
flowchart TB
    SaaS["Parceiro SaaS / App"] --> EB["Amazon EventBridge<br/>(Event Bus + Archive/Replay)"]
    EB -- "Regra JSON (Content Filter)" --> SF["AWS Step Functions<br/>(Standard Workflow)"]
    
    subgraph Workflow["Orquestração de Estados"]
        T1["1. Validar Pedido<br/>(Lambda)"] --> T2["2. Cobrar Cartão<br/>(API / Retry + Catch)"]
        T2 --> T3["3. Atualizar Estoque<br/>(DynamoDB)"]
        T2 -. "Erro" .-> Comp["Estornar / Notificar<br/>(Compensação Saga)"]
    end
    
    SF --> T1
```

---

# 3. Matriz Comparativa e Trade-offs Arquiteturais

| **Dimensão** | **Amazon SQS** | **Amazon SNS** | **Amazon EventBridge** | **AWS Step Functions** |
| --- | --- | --- | --- | --- |
| **Padrão Principal** | Fila ponto a ponto (*Pull*) | Pub/Sub *Fan-out* (*Push*) | Barramento de eventos (*Event Bus*) | Orquestração (*State Machine*) |
| **Consumidores** | 1 consumidor por mensagem | Múltiplos assinantes | Múltiplos alvos com filtro JSON | Serviços coordenados em sequência/paralelo |
| **Persistência / Replay** | Até 14 dias (sem replay nativo) | Não armazena (apenas entrega) | **Sim** (Archive & Replay) | Histórico de execução (Standard: 90d) |
| **Integração SaaS** | Não nativo | Não nativo | **Sim** (parceiros SaaS nativos) | Via API Destinations / Lambda |
| **Caso de Uso Típico** | Absorver picos de carga / batch | Notificar vários sistemas ao mesmo tempo | Reagir a eventos AWS/SaaS com filtros | Fluxos longos, *Saga*, retry/catch visual |

---

# 4. Boas Práticas nos 4 Pilares do Exame

- **Segurança:** Use **SSE-SQS** ou **SSE-KMS** para criptografar mensagens em repouso. Restrinja quem pode publicar/consumir via **SQS/SNS Resource Policies** e **IAM Roles** com menor privilégio. Utilize **VPC Interface Endpoints** para acesso privado ao SQS/SNS/EventBridge sem sair da rede AWS.
- **Resiliência:** Sempre associe uma **DLQ (Dead-Letter Queue)** às filas SQS e configure alarmes no **CloudWatch** para mensagens acumuladas (`ApproximateNumberOfMessagesVisible`). Em **Step Functions**, use blocos `Retry` (com *exponential backoff*) e `Catch` para implementar compensações (*Saga Pattern*).
- **Performance:** Ative **Long Polling** (`WaitTimeSeconds = 20`) no SQS para reduzir latência de recebimento e requisições vazias. Use **Batching** (`SendMessageBatch` / `DeleteMessageBatch`) para até 10 mensagens por chamada.
- **Otimização de Custos:** Para workflows de altíssimo volume e curta duração (< 5 min), escolha **Step Functions Express** (muito mais barato que Standard em alta escala). Use **SNS Filter Policies** para evitar invocações desnecessárias de Lambda.

---

# 5. Questões Comentadas no Estilo SAA-C03

## Questão 1

Um sistema de e-commerce processa pedidos por meio de uma aplicação web que envia mensagens para uma fila única. Quando há um pico de acessos, três microsserviços independentes (**Faturamento**, **Estoque** e **Envio de E-mail**) precisam receber **cada pedido** e processá-lo de forma assíncrona no seu próprio ritmo. Caso o serviço de Faturamento caia temporariamente, **nenhum pedido deve ser perdido**. Qual arquitetura atende melhor a esses requisitos?

- **A)** Criar uma única fila Amazon SQS Standard compartilhada pelos três microsserviços.
- **B)** Publicar os pedidos em um tópico **Amazon SNS** com **Fan-out** para **três filas Amazon SQS** separadas (uma para cada microsserviço).
- **C)** Chamar os três microsserviços de forma síncrona via Amazon API Gateway.
- **D)** Usar o Amazon Route 53 com Weighted Routing para distribuir as requisições entre os três serviços.

### Gabarito Comentado: B

- **Por que está correta:** O padrão <mark style="background-color: #b7f7c4; color: #000000;">SNS + SQS (Fan-out)</mark> entrega uma cópia para **todos os microsserviços** ao mesmo tempo, enquanto as <mark style="background-color: #b7f7c4; color: #000000;">filas SQS individuais</mark> garantem persistência (até 14 dias) e processamento independente.
- **Por que as outras falham:**
  - **A:** Em uma única fila SQS, cada mensagem é consumida por **apenas um** microsserviço (competindo entre si).
  - **C:** Chamadas síncronas acoplam os serviços e podem perder pedidos se um microsserviço cair.
  - **D:** Route 53 divide o tráfego entre endpoints; não entrega a mesma mensagem para todos.

---

## Questão 2

Uma empresa financeira precisa integrar eventos provenientes de um **software SaaS de terceiros** (ex.: Zendesk) com sua infraestrutura AWS. Os eventos precisam ser roteados para diferentes funções Lambda com base em **campos específicos dentro do payload JSON**, além de permitir **arquivar e reprocessar (replay)** eventos dos últimos 30 dias em caso de erro de código. Qual serviço AWS deve ser utilizado?

- **A)** Amazon SQS FIFO Queue.
- **B)** Amazon SNS com tópico Standard.
- **C) Amazon EventBridge**.
- **D)** AWS Step Functions Express Workflow.

### Gabarito Comentado: C

- **Por que está correta:** O <mark style="background-color: #b7f7c4; color: #000000;">Amazon EventBridge</mark> possui integração nativa com **SaaS de terceiros**, oferece **filtragem JSON** (*content-based filtering*) e suporta nativamente <mark style="background-color: #b7f7c4; color: #000000;">Archive & Replay</mark>.
- **Por que as outras falham:**
  - **A:** SQS não possui integração nativa com SaaS nem recurso nativo de Archive & Replay por 30 dias.
  - **B:** SNS não arquiva eventos para replay e não tem integração SaaS nativa.
  - **D:** Step Functions é voltado para orquestração de workflows, não como barramento de eventos SaaS com Archive & Replay.

---

# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero)

**Objetivo:** Criar um padrão **Fan-out** completo com **1 tópico Amazon SNS** publicando para **2 filas Amazon SQS** independentes e validar o recebimento simultâneo.

## Passo 1 — Criar as 2 Filas SQS

1. No Console AWS > **SQS** > **Create queue**.
2. Crie duas filas *Standard*: `lab11-fila-faturamento` e `lab11-fila-estoque`.
3. (Opcional) Defina **Receive message wait time** = `20 seconds` (*Long Polling*).

## Passo 2 — Criar Tópico SNS e Assinaturas

1. Acesse **SNS** > **Topics** > **Create topic** (*Standard*), nome: `lab11-pedidos-topic`.
2. Em **Subscriptions**, crie duas assinaturas:
  - Protocolo: **Amazon SQS** → Endpoint: `lab11-fila-faturamento`.
  - Protocolo: **Amazon SQS** → Endpoint: `lab11-fila-estoque`.
3. *(Dica)*: No Console do **SQS**, clique em cada fila > **SNS subscriptions** > **Subscribe to Amazon SNS topic** para que a *Access Policy* da fila seja atualizada automaticamente.

## Passo 3 — Testar o Fan-out

1. No tópico SNS `lab11-pedidos-topic`, clique em **Publish message** e envie um JSON simples: `{"pedidoId": 101, "valor": 250.00}`.
2. Abra as duas filas no SQS e clique em **Send and receive messages** > **Poll for messages**.
3. Confirme que **ambas as filas** receberam a mesma mensagem de forma independente.

## Passo 4 — Limpeza (Cleanup Checklist)

- Exclua as duas assinaturas e o tópico no **Amazon SNS**.
- Exclua as filas `lab11-fila-faturamento` e `lab11-fila-estoque` no **Amazon SQS**.

---

# 7. Referência para Estudo: Legenda dos Serviços AWS

| **Serviço / Recurso AWS** | **Definição Rápida e Foco no Exame SAA-C03** |
| --- | --- |
| **Amazon SQS** | Fila gerenciada (*Pull*); Standard (*at-least-once*) ou FIFO (*exactly-once*, ordenada). |
| **SQS DLQ / Visibility Timeout** | DLQ isola mensagens com falha; Visibility Timeout evita leitura duplicada em processamento. |
| **Amazon SNS** | Tópico Pub/Sub (*Push*) para padrão *Fan-out* e *Subscription Filter Policies*. |
| **Amazon EventBridge** | Barramento *event-driven* com filtros JSON, integração SaaS e *Archive & Replay*. |
| **AWS Step Functions** | Máquina de estados serverless para orquestração (Standard até 1 ano; Express até 5 min). |

---

# 8. Referências Oficiais da Documentação AWS

- [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Amazon SNS Developer Guide (Fanout)](https://docs.aws.amazon.com/sns/latest/dg/sns-common-scenarios.html)
- [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)

---

# 9. Apêndice Conceitual

- [Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)](./Apendice%20Conceitual%20-%20Guia%20das%20Camadas%20de%20Rede%20%28Modelo%20OSI%20L1%20a%20L7%29.md)
