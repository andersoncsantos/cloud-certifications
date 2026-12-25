# Aula 12 AWS SAA-C03 — AWS Lambda, Containers (ECS/Fargate vs. EKS) e Arquiteturas Serverless

> **Foco:** Domínio 3 — Arquiteturas de Alta Performance (24% do exame) & Domínio 4 — Arquiteturas Otimizadas em Custo (20%) | **Semana 6 de 12** | **Preparação para Fev/Mar 2027**
>
> **Legenda de destaques:** 🟡 regras, conceitos críticos e armadilhas de prova | 🟢 boas práticas, soluções ideais e respostas corretas

---

# 1. Visão Arquitetural e Conceitos Fundamentais

Na prova **SAA-C03**, escolher entre **EC2**, **Containers (ECS/EKS com EC2 ou Fargate)** e **AWS Lambda (Serverless)** depende diretamente de **tempo de execução, controle do sistema operacional, previsibilidade de carga e esforço operacional**.

## AWS Lambda (Computação Serverless Orientada a Eventos)

- **Arquitetura:** Executa código sob demanda em microVMs isoladas (**Firecracker**) sem provisionar ou gerenciar servidores. Escala automaticamente por concorrência.
- **Limites Críticos de Prova:**
  - **Tempo máximo de execução (Timeout):** ==15 minutos (900s)==. Cargas mais longas exigem Fargate, ECS, EC2 ou AWS Batch.
  - **Memória:** ==128 MB a 10 GB== (vCPU escala proporcionalmente à memória).
  - **Armazenamento efêmero (`/tmp`):** ==512 MB a 10 GB==.
  - **Tamanho do pacote:** `50 MB` (zip) / `250 MB` (deszipado) ou ==10 GB via Container Image (ECR)==.
- **Cold Start vs. Provisioned Concurrency:**
  - **Cold Start:** Latência inicial ao subir um novo ambiente de execução (comum em runtimes JVM/Java/Kotlin ou dentro de VPCs no passado).
  - **Provisioned Concurrency:** Mantém ambientes pré-aquecidos para <mark style="background-color: #b7f7c4; color: #000000;">eliminar cold starts</mark> em APIs sensíveis a latência (custo adicional contínuo).
  - **SnapStart (Java/.NET/Python):** <mark style="background-color: #b7f7c4; color: #000000;">Snapshot da microVM inicializada</mark> para acelerar cold starts sem custo de concorrência provisionada.
- **Lambda na VPC:** Conectada via Hyperplane ENIs para acessar recursos privados (**RDS, ElastiCache**). Requer **NAT Gateway** (ou **VPC Endpoints**) para acessar a internet ou outros serviços AWS.

## Amazon ECS vs. Amazon EKS (Orquestração de Containers)

- **Amazon ECR (Elastic Container Registry):** Registro gerenciado e seguro para armazenar imagens Docker/OCI (suporta *image scanning* e *lifecycle policies*).
- **Amazon ECS (Elastic Container Service):** Orquestrador proprietário da AWS. <mark style="background-color: #b7f7c4; color: #000000;">Menor esforço operacional</mark>, integração nativa com ALB, IAM, CloudWatch e VPC.
- **Amazon EKS (Elastic Kubernetes Service):** Kubernetes gerenciado. Ideal para <mark style="background-color: #b7f7c4; color: #000000;">portabilidade multi-cloud</mark>, Kubernetes on-premises ou ecossistema CNCF (Helm, Istio, Operators).

## Modelos de Execução (Launch Types): EC2 vs. AWS Fargate

- **EC2 Launch Type:** Você gerencia instâncias EC2 (AMIs, patches, scaling do cluster, *bin packing*). Maior controle de SO/GPU e menor custo em cargas constantes com Reserved Instances/Savings Plans.
- **AWS Fargate (Serverless Containers):** Define apenas **CPU e memória por Task/Pod**. <mark style="background-color: #b7f7c4; color: #000000;">Zero gerenciamento de EC2</mark>, sem limite de 15 minutos. Suporta <mark style="background-color: #b7f7c4; color: #000000;">Fargate Spot</mark> (==até 70% de desconto== para tarefas tolerantes a interrupção).

---

# 2. Diagramas de Arquitetura (Mermaid)

### 1. Árvore de Decisão: Lambda vs. Fargate vs. ECS/EKS (EC2)

```mermaid
flowchart TB
    Start["Workload / Microsserviço"] --> Q1{"Duração < 15 min e<br/>orientado a eventos?"}
    Q1 -- "Sim" --> Lambda["AWS Lambda<br/>(Serverless | Paga por ms)"]
    Q1 -- "Não (Container / Longo)" --> Q2{"Exige portabilidade K8s<br/>ou já usa Kubernetes?"}
    Q2 -- "Sim" --> EKS["Amazon EKS<br/>(Kubernetes Gerenciado)"]
    Q2 -- "Não (Foco AWS)" --> ECS["Amazon ECS<br/>(Mais simples / Nativo)"]
    
    EKS --> Q3{"Quer gerenciar<br/>servidores EC2/GPU?"}
    ECS --> Q3
    Q3 -- "Não (Zero Ops)" --> Fargate["AWS Fargate<br/>(Serverless Containers)"]
    Q3 -- "Sim (Controle/GPU)" --> EC2Node["EC2 Launch Type<br/>(Instâncias + Auto Scaling)"]
```

```mermaid
flowchart LR
    Client["Cliente HTTPS"] --> APIGW["Amazon API Gateway"]
    APIGW --> Lambda["AWS Lambda<br/>(Subnet Privada)"]
    Lambda --> RDS["Amazon RDS<br/>(Multi-AZ)"]
    Lambda -- "Job > 15 min" --> SQS["Amazon SQS"]
    SQS --> Fargate["ECS + AWS Fargate<br/>(Processamento Pesado)"]
    Fargate --> S3["Amazon S3"]
```

---

# 3. Matriz Comparativa e Trade-offs Arquiteturais

| **Dimensão** | **AWS Lambda** | **ECS + AWS Fargate** | **ECS + EC2** | **Amazon EKS** |
| --- | --- | --- | --- | --- |
| **Modelo Operacional** | 100% Serverless (Funções) | Serverless (Containers) | Gerenciamento de nós EC2 | Control Plane gerenciado (K8s) |
| **Tempo Máximo** | **15 minutos** | Ilimitado | Ilimitado | Ilimitado |
| **Escala / Custo** | Por requisição + ms (escala a zero) | Por vCPU/RAM da Task (s) | Por instância EC2 (hora/s) | Control Plane ($/h) + Nós/Fargate |
| **Controle de SO / GPU** | Não | Não (sem GPU nativa no Fargate) | **Sim** (total + GPU) | **Sim** (com EC2 Worker Nodes) |
| **Caso de Uso Típico** | APIs esporádicas, eventos S3/SQS | Microsserviços e batches > 15 min | Cargas constantes, GPU, alto controle | Migração K8s, multi-cloud |

---

# 4. Boas Práticas nos 4 Pilares do Exame

- **Segurança:** Atribua uma **IAM Execution Role** dedicada e de menor privilégio para cada função Lambda e uma **Task Role** (separada da *Task Execution Role*) para cada Task no ECS/Fargate. Armazene senhas/tokens no **AWS Secrets Manager** ou **SSM Parameter Store** (nunca *hardcoded* em variáveis de ambiente em texto plano).
- **Resiliência:** Em invocações assíncronas do Lambda, configure **Dead-Letter Queue (DLQ)** ou **Lambda Destinations** (para SQS/SNS/EventBridge). No ECS/Fargate, distribua Tasks em **múltiplas AZs** atrás de um ALB com *Health Checks* e use **ECS Circuit Breaker** para rollback automático de deploys falhos.
- **Performance:** Dimensione a memória do Lambda com ferramentas como *AWS Lambda Power Tuning* (mais memória = mais vCPU). Use **SnapStart** (Java/Python/.NET) ou **Provisioned Concurrency** para evitar cold starts. Reutilize conexões de banco fora do *handler* (ou use **RDS Proxy** para evitar exaustão de conexões no RDS).
- **Otimização de Custos:** Prefira **Lambda** para tráfego intermitente ou picos esporádicos (escala a zero). Utilize **Fargate Spot** para processamentos assíncronos tolerantes a falhas. Considere arquitetura **AWS Graviton (ARM64)** tanto no Lambda quanto no Fargate/EC2 para até **20–40% melhor custo-benefício**.

---

# 5. Questões Comentadas no Estilo SAA-C03

## Questão 1

Uma equipe está migrando uma aplicação de processamento de vídeo em contêiner Docker que leva entre **40 e 90 minutos** por execução e roda de forma intermitente após o upload de arquivos no Amazon S3. A equipe deseja **menor esforço operacional possível**, sem gerenciar instâncias EC2, e precisa otimizar custos. Qual solução atende melhor aos requisitos?

- **A)** Executar o código em uma função AWS Lambda disparada pelo evento do S3.
- **B)** Utilizar **Amazon ECS com AWS Fargate** (preferencialmente **Fargate Spot** se tolerante a interrupção) disparado via EventBridge/SQS.
- **C)** Provisionar um cluster Amazon EKS com nós EC2 em execução 24/7.
- **D)** Executar o contêiner em uma instância EC2 `m5.xlarge` On-Demand ligada continuamente.

### Gabarito Comentado: B

- **Por que está correta:** O processamento dura `40–90 minutos`, ultrapassando o limite de ==15 minutos do AWS Lambda==. O <mark style="background-color: #b7f7c4; color: #000000;">ECS com AWS Fargate</mark> executa contêineres sem gerenciar EC2, e <mark style="background-color: #b7f7c4; color: #000000;">Fargate Spot</mark> reduz custos em ==até 70%==.
- **Por que as outras falham:**
  - **A:** AWS Lambda possui timeout máximo rígido de **15 minutos**.
  - **C:** EKS + nós EC2 24/7 traz alto custo e complexidade operacional desnecessária.
  - **D:** Instância EC2 ligada continuamente desperdiça dinheiro em uma carga intermitente e exige gestão de SO.

---

## Questão 2

Uma empresa opera uma API crítica baseada em **AWS Lambda** que se conecta a um banco **Amazon RDS PostgreSQL**. Durante picos de tráfego, o número de execuções simultâneas do Lambda dispara e o banco começa a retornar erros de **"too many connections"**, além de degradação de latência. Qual serviço AWS resolve esse problema de forma gerenciada e sem reescrever toda a arquitetura?

- **A)** Aumentar a memória das funções Lambda para 10 GB.
- **B)** Adicionar o **Amazon RDS Proxy** entre as funções Lambda e o RDS PostgreSQL.
- **C)** Ativar o Amazon ElastiCache for Memcached para substituir o RDS.
- **D)** Mover o banco RDS para uma sub-rede pública com Internet Gateway.

### Gabarito Comentado: B

- **Por que está correta:** Funções Lambda abrem muitas conexões efêmeras em paralelo. O <mark style="background-color: #b7f7c4; color: #000000;">Amazon RDS Proxy</mark> atua como pool de conexões gerenciado, evitando o esgotamento (`too many connections`).
- **Por que as outras falham:**
  - **A:** Mais memória aumenta vCPU/RAM da Lambda, agravando ainda mais o paralelismo e o número de conexões no banco.
  - **C:** Memcached é um cache volátil e não substitui um banco relacional transacional (RDS).
  - **D:** Expor o banco na internet é uma falha grave de segurança e não resolve o limite de conexões.

---

# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero)

**Objetivo:** Criar uma função **AWS Lambda** acionada por um upload no **Amazon S3**, registrar os metadados do arquivo no **Amazon CloudWatch Logs** e validar o comportamento serverless.

## Passo 1 — Criar Bucket S3

1. No Console AWS > **S3** > **Create bucket**, crie `lab12-lambda-s3-<SEU-NOME>`.

## Passo 2 — Criar Função AWS Lambda

1. Acesse **AWS Lambda** > **Create function** > **Author from scratch**.
2. Nome: `lab12-processa-upload`, Runtime: **Python 3.12** (ou **Node.js 22.x**), Architecture: **arm64** (Graviton — melhor custo-benefício).
3. Use o código básico abaixo para logar o nome do arquivo recebido:

```
import json

def lambda_handler(event, context):
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']
    print(f"Novo arquivo detectado: s3://{bucket}/{key}")
    return {'statusCode': 200, 'body': json.dumps('OK')}
```

4. Clique em **Deploy**.

## Passo 3 — Configurar Gatilho (S3 Trigger) e Testar

1. Na aba **Configuration** > **Triggers** (ou botão **Add trigger**), escolha **S3**.
2. Selecione o bucket `lab12-lambda-s3-<SEU-NOME>` e evento **All object create events**.
3. Faça upload de qualquer arquivo de texto pequeno no bucket S3.
4. No Lambda, vá em **Monitor** > **View CloudWatch logs** e confirme a mensagem `Novo arquivo detectado: ...`.

## Passo 4 — Limpeza (Cleanup Checklist)

- Exclua a função **AWS Lambda** `lab12-processa-upload`.
- Exclua o grupo de logs correspondente no **CloudWatch Logs**.
- Esvazie e exclua o bucket **Amazon S3**.

---

# 7. Referência para Estudo: Legenda dos Serviços AWS

| **Serviço / Recurso AWS** | **Definição Rápida e Foco no Exame SAA-C03** |
| --- | --- |
| **AWS Lambda** | Computação serverless orientada a eventos; limite rígido de **15 minutos**. |
| **Lambda SnapStart / Provisioned Concurrency** | Estratégias para eliminar/reduzir *cold starts* em APIs críticas. |
| **Amazon RDS Proxy** | Pool de conexões gerenciado para evitar esgotamento de conexões vindo do Lambda. |
| **Amazon ECS** | Orquestrador de contêineres nativo da AWS (menor esforço operacional). |
| **Amazon EKS** | Kubernetes gerenciado (foco em portabilidade e ecossistema CNCF). |
| **AWS Fargate** | Execução serverless de contêineres (ECS/EKS) sem gerenciar instâncias EC2. |
| **Amazon ECR** | Repositório gerenciado de imagens de contêiner (Docker/OCI). |

---

# 8. Referências Oficiais da Documentação AWS

- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html)
- [Amazon ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [AWS Fargate User Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)

---

# 9. Apêndice Conceitual

- [Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)](./Apendice%20Conceitual%20-%20Guia%20das%20Camadas%20de%20Rede%20%28Modelo%20OSI%20L1%20a%20L7%29.md)
