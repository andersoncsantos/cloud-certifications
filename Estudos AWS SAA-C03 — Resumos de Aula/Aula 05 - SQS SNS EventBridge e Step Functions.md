# Aula 05 AWS SAA-C03 — Desacoplamento, Mensageria e Arquiteturas Orientadas a Eventos (SQS, SNS, EventBridge e Step Functions)

> **Foco:** Domínio 2 — Arquiteturas Resilientes (26% do exame) | **Semana 3 de 12** | **Preparação para Fev/Mar 2027**
>
> **Legenda de destaques:** 🟡 regras, conceitos críticos e armadilhas de prova | 🟢 boas práticas, soluções ideais e respostas corretas

---

# 1. Visão Arquitetural e Conceitos Fundamentais

## Amazon SQS (Modelo Pull / Filas de Mensagens)

O Amazon Simple Queue Service (SQS) provê filas distribuídas e totalmente gerenciadas para desacoplamento de componentes assíncronos.

- **Standard Queue:** Oferece vazão tecnicamente ilimitada (TPS). Entrega ==at-least-once== (pode duplicar mensagens) e ordenação ==best-effort== (sem ordem estrita).

- **FIFO Queue (`.fifo`):** Garante entrega <mark style="background-color: #b7f7c4; color: #000000;">exactly-once e ordenação estrita</mark>. Taxa base de ==300 msg/s== (`3.000 msg/s` com batching de 10), expansível via High Throughput. Agrupamento via `MessageGroupId` e deduplicação automática de ==5 minutos== (`MessageDeduplicationId`).

- **Visibility Timeout:** Janela (padrão ==30s==; ajustável de `0s` a ==12 horas==) em que a mensagem lida fica oculta para outros workers. Se o consumidor falhar, ela volta a ficar visível.

- **Dead-Letter Queue (DLQ):** Fila de isolamento para mensagens que excedem `maxReceiveCount` sem `DeleteMessage`, viabilizando análise e depuração.

- **Long Polling (`ReceiveMessageWaitTimeSeconds`):** Aguarda até ==20 segundos== pela chegada de mensagens quando a fila está vazia, <mark style="background-color: #b7f7c4; color: #000000;">reduzindo custos de API</mark>.

## Amazon SNS (Modelo Push / Pub-Sub)

O Amazon Simple Notification Service (SNS) é um serviço de publicação/assinatura (Pub-Sub) gerenciado com entrega orientada a push em larga escala.

- **Distribuição Paralela:** Os produtores emitem mensagens para tópicos lógicos, que por sua vez replicam e enviam o payload em paralelo a múltiplos assinantes heterogêneos: Amazon SQS, AWS Lambda, endpoints HTTP/HTTPS, e-mail e SMS.

- **Padrão Fan-Out:** Conecta um único tópico SNS a <mark style="background-color: #b7f7c4; color: #000000;">múltiplas filas SQS dedicadas</mark>, viabilizando processamento paralelo, isolado e assíncrono do mesmo evento.

- **Message Filtering:** Filtros JSON na assinatura do tópico avaliam atributos da mensagem, <mark style="background-color: #b7f7c4; color: #000000;">evitando invocações supérfluas</mark>.

## Amazon EventBridge (Barramento de Eventos Corporativo)

O Amazon EventBridge é um barramento de eventos sem servidor que roteia dados contextuais em tempo real a partir de origens AWS, microsserviços customizados e aplicações SaaS integradas.

- **Roteamento Baseado em Conteúdo:** Avalia o payload JSON do evento contra regras declarativas (Event Patterns), roteando mensagens para mais de 20 alvos nativos na AWS.

- **Event Archive & Replay:** Permite persistir fluxos integrais de eventos em arquivos imutáveis com retenção parametrizada e reproduzi-los sob demanda para homologação, recuperação de desastres ou testes de regressão.

- **Schema Registry:** Descoberta automática e versionamento de contratos de esquemas de dados (OpenAPI/JSONSchema), permitindo gerar tipagem de código em linguagens como Java, Python e TypeScript.

- **EventBridge Scheduler:** Mecanismo centralizado de agendamento de tarefas com suporte a expressões cron, taxas periódicas (rate) e disparos únicos pontuais (one-time schedules), com capacidade nativa de retentativa e janelas flexíveis de tempo.

## AWS Step Functions (Orquestração de Workflows Distribuídos)

O Step Functions fornece orquestração visual de fluxos de trabalho baseados em máquinas de estado dirigidas por eventos.

- **Elementos de Controle:** Suporte nativo a branches condicionais (Choice), execução paralela (Parallel), iteração distribuída (Map), controle temporal (Wait), e tratamento de erros declarativo com blocos de retentativa (Retry) e desvio de exceção (Catch).

- **Standard Workflows:** Duração de ==até 1 ano==, execução ==exactly-once==, histórico visual e auditoria granular. Ideal para aprovações manuais e **Saga Pattern**.

- **Express Workflows:** Alta vazão (`>100.000 eventos/s`), duração máxima de ==5 minutos== e execução ==at-least-once== (assíncrono) / ==at-most-once== (síncrono), com menor custo por transação.

---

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
flowchart TB
    EB["Amazon EventBridge<br/>(Regra / Padrão de Evento)"] --> SF["AWS Step Functions<br/>(State Machine)"]

    subgraph Execucao["Fluxo de Estados (Standard Workflow)"]
        direction TB
        T1["Task 1: Validar Payload"] --> C{"Validação OK?"}
        C -- Sim --> T2["Task 2: Processar Pedido"]
        C -- Não / Erro --> RC["Retry & Catch<br/>(Exponential Backoff)"]
        RC --> Fallback["DLQ / Alerta de Erro<br/>(SNS / SQS)"]
        T2 --> D["Sucesso: Pedido Concluído"]
    end

    SF --> T1
```

---

# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| **Cenário / Requisito** | **Solução Ideal** | **Por que não as alternativas?** |
| --- | --- | --- |
| Absorver picos súbitos de tráfego protegendo um backend lento | <mark style="background-color: #b7f7c4; color: #000000;">Amazon SQS</mark> | Chamadas síncronas derrubam o backend. ==SNS não retém mensagens== se o consumidor estiver offline. |
| Garantir ordem estrita de execução e ausência de duplicidade em transações financeiras | <mark style="background-color: #b7f7c4; color: #000000;">Amazon SQS FIFO</mark> | SQS Standard opera com ==at-least-once e best-effort==, permitindo duplicações e fora de ordem. |
| Notificar simultaneamente múltiplos microsserviços independentes a partir de um único evento | <mark style="background-color: #b7f7c4; color: #000000;">Fan-Out (SNS + SQS)</mark> | Múltiplos consumidores numa única SQS disputam a mesma mensagem. |
| Roteamento sofisticado de eventos com integração a parceiros SaaS e necessidade de reprocessamento histórico | <mark style="background-color: #b7f7c4; color: #000000;">Amazon EventBridge</mark> | SNS não ingere SaaS nativamente e ==não tem Archive & Replay==. |
| Orquestração de pipeline de pedidos com etapas assíncronas, compensação de falhas e espera de até 48 horas | <mark style="background-color: #b7f7c4; color: #000000;">Step Functions (Standard)</mark> | ==AWS Lambda limita-se a 15 minutos== (900s). Scripts cron em EC2 exigem gestão manual. |

---

# 4. Boas Práticas nos 4 Pilares do Exame

## Segurança

- **Criptografia em Trânsito e Repouso:** Utilize SSE-SQS ou chaves gerenciadas no AWS KMS (SSE-KMS) para filas SQS e tópicos SNS. Habilite TLS para proteção em trânsito.

- **Resource-Based Policies:** Configure políticas explícitas em tópicos SNS e barramentos EventBridge restringindo o acesso unicamente a instâncias autorizadas ou contas específicas na organização AWS.

- **Isolamento de Rede:** Use VPC Endpoints de interface (AWS PrivateLink) para SQS, SNS e EventBridge, mantendo o tráfego restrito ao backbone seguro da AWS sem transitar pela Internet pública.

## Resiliência

- **Gestão de DLQ e Alarmes:** Associe sempre uma Dead-Letter Queue com alarme no Amazon CloudWatch disparando se ApproximateNumberOfMessagesVisible > 0, viabilizando atuação imediata antes de descartes definitivos.

- **Dimensionamento do Visibility Timeout:** Defina o Visibility Timeout do SQS como no mínimo 6 vezes a duração média de processamento da tarefa, mitigando reprocessamento duplicado indevido.

- **Backoff Exponencial com Jitter:** Implemente retentativas com temporização progressiva e ruído aleatório em chamadas de consumidores SQS e integrações de tópicos SNS.

## Performance

- **Adoção Universal de Long Polling:** Ajuste `ReceiveMessageWaitTimeSeconds = 20` para <mark style="background-color: #b7f7c4; color: #000000;">reduzir chamadas vazias</mark> e minimizar latência de entrega.

- **High Throughput FIFO:** Habilite o particionamento expandido no SQS FIFO para escalar mensagens por segundo proporcionalmente à dispersão de `MessageGroupId`.

- **Processamento em Lote (Batching):** Utilize `SendMessageBatch` / `DeleteMessageBatch` para agregar até ==10 mensagens== (ou ==1 MiB== / 1.048.576 bytes) por transação.

## Otimização de Custos

- **Eliminação de Short Polling:** O Long Polling reduz em até 95% o volume de requisições de API ReceiveMessage vazias, impactando diretamente a fatura de SQS.

- **Workflows Adequados:** Empregue Express Workflows no Step Functions para fluxos de processamento rápido (< 5 minutos) com alta volumetria, evitando os custos de transição de estado dos Standard Workflows.

- **Message Filtering no SNS:** Aplique regras de filtragem na assinatura para evitar chamadas de rede e invocações de funções Lambda que apenas descartariam o evento localmente.

---

# 5. Questões Comentadas no Estilo SAA-C03

## Questão 1

Uma aplicação corporativa de faturamento processa notas fiscais assincronamente a partir de uma fila Standard do Amazon SQS. Em média, os workers executam validações tributárias e cálculos contábeis que levam 45 segundos por mensagem. Recentemente, a equipe de auditoria identificou que aproximadamente 15% das notas fiscais foram geradas em duplicidade no banco de dados relacional. A fila SQS foi criada com configurações padrão. Qual arquitetura e ajuste de configuração resolverá a causa raiz deste problema com o menor esforço operacional?

- **A)** Migrar imediatamente a fila para o formato SQS FIFO e definir a deduplicação automática baseada em hash SHA-256.
- **B)** Aumentar o Visibility Timeout da fila SQS para no mínimo 90 segundos ou estender dinamicamente o tempo de visibilidade através do método ChangeMessageVisibility durante o processamento.
- **C)** Configurar uma Dead-Letter Queue (DLQ) com maxReceiveCount = 1 para mover as mensagens concorrentes antes de serem processadas novamente.
- **D)** Reduzir o parâmetro ReceiveMessageWaitTimeSeconds da fila para 0 segundos, forçando a leitura síncrona imediata via Short Polling.

### Gabarito Comentado: B

- **Alternativa A está incorreta:** Embora SQS FIFO elimine duplicidades inerentes do transporte, ela impõe limites de throughput e exige refatoração de código com parâmetros específicos de grupo (MessageGroupId). No cenário descrito, a causa raiz da duplicação não é o transporte da fila Standard, mas o estouro do Visibility Timeout.

- **Alternativa B está correta:** O ==Visibility Timeout padrão é 30s==. Como a rotina leva 45 segundos, a mensagem voltava a ficar visível antes do término. Estender para <mark style="background-color: #b7f7c4; color: #000000;">90 segundos</mark> (ou usar <mark style="background-color: #b7f7c4; color: #000000;">`ChangeMessageVisibility`</mark>) evita reprocessamento concorrente.

- **Alternativa C está incorreta:** Definir maxReceiveCount = 1 enviará notas fiscais legítimas para a DLQ no exato momento em que o timeout expirar na primeira tentativa, provocando perda de processamento e inconsistência operacional grave.

- **Alternativa D está incorreta:** O Short Polling apenas altera o comportamento de retorno imediato do pooling vazio na API; não tem nenhuma relação com o controle de concorrência ou visibilidade de mensagens já lidas.

---

## Questão 2

Um e-commerce precisa construir um fluxo transacional para processar pagamentos de alto valor. O processo envolve verificar inventário, autorizar pagamento, acionar uma análise antifraude externa especializada que pode demorar até 20 minutos para responder via webhook e, caso o risco seja reprovado, emitir estornos coordenados em diferentes microsserviços legados. A conformidade do negócio exige que cada transação seja executada rigorosamente uma única vez e audite o histórico do fluxo. Qual arquitetura atende a todos os requisitos técnicos e operacionais?

- **A)** Implementar uma função AWS Lambda monolítica configurada com timeout estendido de 30 minutos e acoplada a um Amazon SNS.
- **B)** Orquestrar o fluxo utilizando um AWS Step Functions Standard Workflow, utilizando tarefas baseadas em Task Token para aguardar o webhook externo e blocos de Retry/Catch para executar transações compensatórias.
- **C)** Desenvolver a orquestração via Step Functions Express Workflow configurado para alta vazão com endpoints assíncronos.
- **D)** Configurar uma fila Amazon SQS Standard com Visibility Timeout de 25 minutos direcionando eventos para contêineres no Amazon ECS.

### Gabarito Comentado: B

- **Alternativa A está incorreta:** O tempo máximo absoluto de execução de uma função AWS Lambda é de 15 minutos (900 segundos). Não é possível configurar timeouts superiores a essa restrição.

- **Alternativa B está correta:** O Step Functions Standard Workflow suporta durações de até 1 ano, garante semântica de execução exactly-once, mantém trilha de auditoria visual de estados e viabiliza a implementação de transações compensatórias (Saga Pattern) usando blocos Catch. A integração com Task Tokens (.waitForTaskToken) pausa a execução com custo de processamento zero até o recebimento do callback do sistema antifraude.

- **Alternativa C está incorreta:** Express Workflows têm limite rígido de 5 minutos de duração e operam com garantia at-least-once, não sendo adequados para processos com espera externa de 20 minutos nem para fluxos financeiros que exigem auditoria rigorosa de execução única.

- **Alternativa D está incorreta:** O SQS não provê coordenação nativa de estados nem orquestração de rollbacks transacionais (Sagas); implementar compensações lógicas entre serviços legados dentro de instâncias ECS elevaria a complexidade operacional e os riscos de inconsistência.

---

# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero / Free Tier)

- Passo 1 — Provisionamento das Filas SQS:
No console do Amazon SQS, clique em Criar fila. Selecione o tipo Standard e defina o nome como dlq-pedidos. Mantenha os parâmetros padrão e conclua a criação. Em seguida, crie uma segunda fila Standard denominada fila-pedidos. Na seção de configuração, altere o tempo de espera de recebimento (ReceiveMessageWaitTimeSeconds) para 20 segundos (Long Polling). Na seção Dead-letter queue, habilite a opção, aponte para dlq-pedidos e estipule o Maximum receives (maxReceiveCount) como 3.

- Passo 2 — Criação do Tópico SNS e Subscrição:
Acesse o console do Amazon SNS e crie um tópico padrão chamado topico-pedidos. Para que a política de acesso (Access Policy) da fila seja atualizada automaticamente, abra a fila `fila-pedidos` no console do Amazon SQS, clique em **Subscribe to Amazon SNS topic** e selecione `topico-pedidos`. (Se criar a assinatura diretamente pelo console do SNS, é necessário atualizar manualmente a Access Policy da fila SQS autorizando `sqs:SendMessage` com condição `aws:SourceArn` do tópico).

- Passo 3 — Teste de Roteamento e Publicação:
No tópico SNS, selecione Publicar mensagem. No corpo da mensagem, insira o JSON {"pedidoId": "BR-1029", "valor": 450.00}. Em Atributos da mensagem, crie um atributo do tipo String com nome tipo e valor pedido. Publique a mensagem. No console do SQS, abra a fila-pedidos, clique em Enviar e receber mensagens, inicie o Poll for messages e verifique a mensagem recebida encapsulada no envelope JSON do SNS.

- Passo 4 (Opcional) — Barramento com EventBridge:
Navegue até o Amazon EventBridge, selecione Regras no barramento default e crie uma regra de teste com um padrão de eventos simples direcionado para disparar uma notificação ou log no CloudWatch. Simule o envio manual de um evento formatado em JSON pelo console para constatar o roteamento.

- Passo 5 — Limpeza de Recursos (Cleanup):
Para evitar cobranças residuais ou ocupação desnecessária no ambiente: exclua a assinatura e o tópico topico-pedidos no SNS; delete as filas fila-pedidos e dlq-pedidos no SQS; remova a regra de teste criada no EventBridge.

---

# 7. Legenda Simplificada dos Serviços AWS

| **Serviço / Conceito** | **Definição Rápida para o Exame SAA-C03** |
| --- | --- |
| **Amazon SQS Standard** | Fila distribuída de alta vazão com ordenação best-effort e entrega at-least-once. |
| **Amazon SQS FIFO** | Fila sequencial estrita (first-in, first-out) com entrega exactly-once e deduplicação automática de 5 min. |
| **Visibility Timeout** | Janela temporal na qual uma mensagem consumida permanece oculta para evitar duplicidade de processamento. |
| **Long Polling** | Espera ativa de até 20s na leitura do SQS que reduz custos de chamadas de API vazias. |
| **Dead-Letter Queue (DLQ)** | Fila de contenção para isolar mensagens que excedem o limite de tentativas de falha (maxReceiveCount). |
| **Amazon SNS** | Barramento Pub-Sub push para disseminação de mensagens em larga escala para múltiplos assinantes. |
| **Padrão Fan-Out** | Topologia onde um tópico SNS distribui mensagens simultaneamente para várias filas SQS dedicadas. |
| **SNS Message Filtering** | Expressões JSON na assinatura que desviam para o consumidor apenas as mensagens pertinentes. |
| **Amazon EventBridge** | Barramento de eventos serverless com roteamento por conteúdo de serviços AWS, SaaS e código próprio. |
| **Archive & Replay** | Armazenamento de eventos históricos no EventBridge para reprocessamento e testes sob demanda. |
| **Step Functions Standard** | Orquestração de workflows de longa duração (até 1 ano) com execução exactly-once e auditoria. |
| **Step Functions Express** | Orquestração de workflows rápidos (< 5 min) e econômicos para cargas intensivas de alta vazão. |
| **Saga Pattern** | Padrão arquitetural que coordena transações distribuídas por meio de passos sequenciais e compensatórios. |

---

# 8. Referências Oficiais da Documentação AWS

- [Guia do Exame AWS Certified Solutions Architect - Associate (SAA-C03)](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/sns-common-scenarios.html)
- [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)

---

# 9. Apêndice Conceitual

- [Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)](./Apendice%20Conceitual%20-%20Guia%20das%20Camadas%20de%20Rede%20%28Modelo%20OSI%20L1%20a%20L7%29.md)
