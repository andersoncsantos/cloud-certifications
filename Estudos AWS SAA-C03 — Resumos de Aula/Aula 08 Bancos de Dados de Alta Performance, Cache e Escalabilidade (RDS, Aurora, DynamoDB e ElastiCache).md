# Aula 08 AWS SAA-C03 — Bancos de Dados de Alta Performance, Cache e Escalabilidade (RDS, Aurora, DynamoDB e ElastiCache)

> **Foco:** Domínio 3 — Arquiteturas de Alta Performance (24% do exame) | **Semana 4 de 12** | **Preparação para Fev/Mar 2027**
>
> **Legenda de destaques:** 🟡 regras, conceitos críticos e armadilhas de prova | 🟢 boas práticas, soluções ideais e respostas corretas

---

# 1. Visão Arquitetural e Conceitos Fundamentais

A escolha correta do banco de dados na prova SAA-C03 depende de identificar o **padrão de acesso**, o **nível de consistência exigido**, a **necessidade de escala horizontal/vertical** e o **overhead operacional aceitável**.

## Amazon RDS vs. Amazon Aurora (Relacionais — OLTP)

* **Amazon RDS (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server):**
  * **Multi-AZ (Alta Disponibilidade):** Provisiona uma réplica *standby* síncrona em outra AZ. O *failover* é automático via DNS (tipicamente 60–120 segundos). ==Standby NÃO atende leitura.==
  * **Read Replicas (Escalabilidade de Leitura):** Replicação **assíncrona** (até ==15 réplicas== no RDS MySQL/PostgreSQL/MariaDB). Permite descarregar queries de leitura/relatórios e pode ser promovida a banco primário em um desastre (*cross-region*).
  * **RDS Proxy:** <mark style="background-color: #b7f7c4; color: #000000;">Pool de conexões gerenciado</mark> para aplicações *serverless* (AWS Lambda) que acelera o *failover* em até 66%.
* **Amazon Aurora (MySQL / PostgreSQL compatível):**
  * **Arquitetura de Armazenamento Desacoplada:** O storage é distribuído, autoescalável (até ==256 TiB==, dependendo da engine; antes 128 TiB) e mantém ==6 cópias em 3 AZs== (tolera perda de até 2 AZs na escrita e 3 AZs na leitura).
  * **Performance e Réplicas:** Até 5x mais rápido que MySQL padrão e 3x mais rápido que PostgreSQL. Suporta até ==15 Aurora Replicas== compartilhando o mesmo volume de storage (latência < 10 ms).
  * **Aurora Serverless v2:** <mark style="background-color: #b7f7c4; color: #000000;">Escala em ACUs instantaneamente</mark>, ideal para workloads intermitentes ou imprevisíveis.
  * **Aurora Global Database:** Replicação física *cross-region* (==RPO em segundos, RTO < 1 min==).

## Amazon DynamoDB (NoSQL — Chave-Valor / Documento)

* **Performance Previsível:** Latência de dígito único em milissegundos em qualquer escala. Armazenamento SSD replicado automaticamente em 3 AZs.
* **Modos de Capacidade:**
  * **On-Demand:** Sem planejamento de capacidade; paga por requisição (WRU/RRU). Ideal para tráfego imprevisível ou novos projetos.
  * **Provisioned:** Define RCU/WCU fixas (ou com Auto Scaling). Mais barato para cargas previsíveis e constantes.
* **Consistência de Leitura:**
  * **Eventually Consistent (padrão):** Consome ==0,5 RCU por 4 KB== (metade do custo). Pode retornar dados levemente defasados por frações de segundo após uma escrita.
  * **Strongly Consistent:** Consome ==1 RCU por 4 KB==. Garante o valor mais recente já confirmado.
* **DynamoDB Accelerator (DAX):** Cache em memória gerenciado que reduz a latência para <mark style="background-color: #b7f7c4; color: #000000;">microssegundos</mark> sem alterar a lógica da aplicação (compatível com a API do DynamoDB).
* **DynamoDB Global Tables:** Replicação <mark style="background-color: #b7f7c4; color: #000000;">multi-region, multi-active</mark> gerenciada para aplicações globais de baixa latência.

## Amazon ElastiCache (Cache em Memória — Sub-milissegundo)

| Característica | ElastiCache for Redis / Valkey | ElastiCache for Memcached |
| :--- | :--- | :--- |
| **Estruturas de Dados** | Ricas (Strings, Lists, Sets, Sorted Sets, Hashes, Pub/Sub) | Simples (apenas Chave-Valor / Objetos) |
| **Alta Disponibilidade** | <mark style="background-color: #b7f7c4; color: #000000;">Sim (Multi-AZ + auto-failover)</mark> | ==Não nativa== (nós independentes) |
| **Persistência / Backup** | **Sim** (Snapshots RDB e AOF) | ==Não (volátil)== |
| **Multi-threading** | Predominantemente single-thread (por core/shard) | **Sim** (arquitetura multi-threaded nativa) |
| **Caso de Uso Típico** | Sessões web, leaderboards (Sorted Sets), filas, Pub/Sub | Cache simples e massivo de objetos/HTML onde perda de nó é tolerável |

---

# 2. Diagrama de Arquitetura (Mermaid)

```mermaid
flowchart TB
    Users["🌐 Usuários Globais"]
    App["⚙️ Camada de Aplicação\n(EC2 / EKS / AWS Lambda)"]

    subgraph CacheLayer["Camada de Cache (Sub-ms / µs)"]
        Redis["Amazon ElastiCache\n(Redis/Valkey Multi-AZ)\nSessões & Queries Quentes"]
        DAX["DynamoDB Accelerator (DAX)\nMicrossegundos"]
    end

    subgraph DBLayer["Camada de Persistência"]
        Proxy["Amazon RDS Proxy\n(Connection Pooling)"]
        subgraph Aurora["Amazon Aurora Cluster (Multi-AZ)"]
            Writer["Writer Instance\n(AZ-a)"]
            Reader1["Aurora Replica\n(AZ-b)"]
            Reader2["Aurora Replica\n(AZ-c)"]
            Storage[("Distributed Storage\n6 cópias em 3 AZs\nAuto-scaling até 256 TiB")]
        end
        DDB[("Amazon DynamoDB\nGlobal Tables / On-Demand")]
    end

    Users --> App
    App -- "1. Cache Hit / Miss" --> Redis
    App -- "2. Queries SQL (Pooling)" --> Proxy
    Proxy --> Writer
    App -- "3. Leituras / Relatórios" --> Reader1
    App -- "3. Leituras / Relatórios" --> Reader2
    Writer --> Storage
    Reader1 -.-> Storage
    Reader2 -.-> Storage
    App -- "4. NoSQL Leitura Rápida" --> DAX --> DDB
```

---

# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| Cenário / Requisito no Exame | Solução Ideal | Distratores Comuns | Justificativa Técnica |
| :--- | :--- | :--- | :--- |
| **Aplicação em AWS Lambda abrindo milhares de conexões simultâneas e esgotando o RDS PostgreSQL.** | <mark style="background-color: #b7f7c4; color: #000000;">Amazon RDS Proxy</mark> | Aumentar classe da instância RDS; Adicionar mais Read Replicas | Funções Lambda abrem e fecham conexões efêmeras. O RDS Proxy mantém um pool persistente e reutiliza conexões. |
| **Banco relacional com picos sazonais imprevisíveis e necessidade de zero gerenciamento de capacidade.** | <mark style="background-color: #b7f7c4; color: #000000;">Amazon Aurora Serverless v2</mark> | RDS Multi-AZ com Scheduled Scaling; DynamoDB | Aurora Serverless v2 ajusta ACUs instantaneamente sem downtime e mantém compatibilidade SQL. |
| **Leaderboard de jogo em tempo real (ranking) e armazenamento de sessão com failover automático.** | <mark style="background-color: #b7f7c4; color: #000000;">ElastiCache (Redis/Valkey)</mark> | ElastiCache for Memcached; Amazon S3 | Redis suporta **Sorted Sets** para rankings nativos e oferece Multi-AZ com failover automático. |
| **Reduzir pela metade o custo de leitura no DynamoDB quando consistência imediata não é exigida.** | <mark style="background-color: #b7f7c4; color: #000000;">Eventually Consistent Reads</mark> | Provisioned Capacity; Habilitar DAX | Consome ==0,5 RCU== em vez de `1 RCU` por `4 KB`. |
| **Acelerar leituras repetitivas no DynamoDB de milissegundos para microssegundos sem reescrever queries.** | <mark style="background-color: #b7f7c4; color: #000000;">DynamoDB Accelerator (DAX)</mark> | Amazon CloudFront; S3 Transfer Acceleration | DAX atua como cache *write-through* compatível com as chamadas nativas da API do DynamoDB. |

---

# 4. Boas Práticas nos 4 Pilares do Exame

* **Segurança:** Criptografe dados em repouso com **AWS KMS** (RDS, Aurora, DynamoDB, ElastiCache). Nunca hardcode credenciais de banco no código: utilize **AWS Secrets Manager** com rotação automática nativa (suportada para RDS e Aurora) e autenticação via **IAM Database Authentication** sempre que aplicável.
* **Resiliência:** Para bancos relacionais em produção, habilite sempre **Multi-AZ** (ou cluster **Aurora** distribuído em 3 AZs). Para Disaster Recovery multirregional com RPO próximo de zero, utilize **Aurora Global Database** (SQL) ou **DynamoDB Global Tables** (NoSQL).
* **Performance:** Separe tráfego de leitura do tráfego de escrita usando **Read Replicas** e **Reader Endpoints** no Aurora. Para evitar gargalos em consultas frequentes que não mudam a todo segundo, adicione **ElastiCache (Lazy Loading / Write-Through)** à frente do banco.
* **Otimização de Custos:** No **DynamoDB**, use *On-Demand* para cargas novas/imprevisíveis e migre para *Provisioned + Auto Scaling* (ou Reserved Capacity) quando o tráfego estabilizar. Configure **TTL (Time To Live)** no DynamoDB para expirar e excluir itens antigos automaticamente sem consumir WCU. No **RDS**, utilize **Reserved Instances** para ambientes estáveis 24/7.

---

# 5. Questões Comentadas no Estilo SAA-C03

## Questão 1

Uma plataforma de e-commerce executa seu backend em funções **AWS Lambda** que se conectam a um banco de dados **Amazon RDS for PostgreSQL**. Durante eventos promocionais, o tráfego dispara rapidamente e o banco passa a recusar novas conexões com erros de *too many connections*, além de apresentar alta latência na inicialização das funções. Qual alteração arquitetural resolve o problema com o menor esforço operacional?

* **A)** Criar um **Amazon RDS Proxy** entre as funções AWS Lambda e a instância RDS for PostgreSQL.
* **B)** Migrar o banco de dados para o Amazon DynamoDB utilizando o modo On-Demand.
* **C)** Habilitar o Multi-AZ na instância RDS for PostgreSQL para dobrar o limite máximo de conexões simultâneas.
* **D)** Aumentar o tamanho da memória e o timeout das funções AWS Lambda para reutilizar conexões por mais tempo.

### Gabarito Comentado: A
* **Por que está correta:** O <mark style="background-color: #b7f7c4; color: #000000;">Amazon RDS Proxy</mark> atua como um pool de conexões gerenciado, absorvendo os picos de abertura/fechamento de conexões efêmeras geradas pelo AWS Lambda e protegendo o banco contra exaustão de memória e CPU.
* **Por que as outras falham:**
  * **B:** Exigiria refatoração completa da aplicação de SQL para NoSQL (alto esforço operacional).
  * **C:** O Multi-AZ adiciona uma réplica *standby* passiva apenas para failover; ela não recebe conexões nem aumenta o limite de conexões do nó primário.
  * **D:** Aumentar memória/timeout no Lambda apenas prolonga conexões presas e encarece a execução.

---

## Questão 2

Um aplicativo mobile utiliza o **Amazon DynamoDB** no modo Provisioned para armazenar perfis de usuários e configurações de exibição. Durante picos de acesso, a equipe observa consumo elevado de **RCUs (Read Capacity Units)**, elevando os custos mensais. A equipe de produto confirma que pequenas defasagens de frações de segundo após a atualização de um perfil são perfeitamente aceitáveis. Qual medida reduzirá o custo de leitura imediatamente?

* **A)** Ativar o **DynamoDB Accelerator (DAX)** à frente da tabela para reduzir as leituras em 50%.
* **B)** Configurar as operações de leitura da aplicação para utilizar **Eventually Consistent Reads** em vez de Strongly Consistent Reads.
* **C)** Converter a tabela para o modo **DynamoDB On-Demand** e desativar o Auto Scaling.
* **D)** Habilitar o **DynamoDB Streams** integrado a uma função AWS Lambda para cachear os dados no Amazon S3.

### Gabarito Comentado: B
* **Por que está correta:** No DynamoDB, leituras **Strongly Consistent** consomem ==1 RCU por 4 KB==, enquanto <mark style="background-color: #b7f7c4; color: #000000;">Eventually Consistent Reads</mark> (padrão) consomem apenas ==0,5 RCU por 4 KB== — reduzindo imediatamente o custo de leitura pela metade.
* **Por que as outras falham:**
  * **A:** O DAX adiciona o custo de um cluster de nós em memória (útil para microssegundos e redução de carga em tabelas já muito quentes, mas não é a mudança mais simples e gratuita quando a aplicação está pagando o dobro por consistência forte desnecessária).
  * **C:** O modo On-Demand costuma ser mais caro por requisição do que o modo Provisioned bem dimensionado para cargas constantes/previsíveis.
  * **D:** S3 não é camada de cache de baixa latência para perfis de usuários em aplicativo mobile.

---

# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS)

**Objetivo:** Provisionar uma tabela **Amazon DynamoDB** no modo sob demanda com **TTL (Time To Live)**, testar **Eventually Consistent vs. Strongly Consistent Reads** via AWS CLI (medindo o consumo de RCUs), validar a criação e leitura de um **Amazon RDS for PostgreSQL (Free Tier)** com **Secrets Manager** e executar o **Cleanup Checklist** completo para evitar custos.

## Pré-requisitos e Segurança de Conta
* **Conta AWS Pessoal:** Conta ativa com MFA habilitado no usuário root e perfil/role administrativo via IAM Identity Center.
* **AWS CLI v2:** Instalada e autenticada em ambiente local (ex.: Ubuntu Linux / Zsh) ou via **AWS CloudShell**.
* **Aviso de Custos (Free Tier):** DynamoDB (25 GB de armazenamento e 25 WCU/RCU gratuitas no Free Tier permanente) e RDS (`db.t3.micro` ou `db.t4g.micro` com 750 horas/mês gratuitas nos primeiros 12 meses). O **AWS Secrets Manager** e o **RDS Proxy** não são gratuitos — para manter custo zero, execute os testes de Secrets Manager apenas por poucos minutos e remova tudo ao final no **Passo 5 (Cleanup)**.

## Passo 1 — Criar Tabela Amazon DynamoDB e Testar Consistência de Leitura (RCUs)
1. **Criação da Tabela:** No AWS CloudShell ou terminal local, crie a tabela `SessoesUsuarios-Lab08` com chave de partição `UserId` (String) e modo **On-Demand** (`PAY_PER_REQUEST`):

```shell
aws dynamodb create-table \
  --table-name SessoesUsuarios-Lab08 \
  --attribute-definitions AttributeName=UserId,AttributeType=S \
  --key-schema AttributeName=UserId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

2. **Inserir Item de Teste:** Grave um item na tabela:

```shell
aws dynamodb put-item \
  --table-name SessoesUsuarios-Lab08 \
  --item '{"UserId": {"S": "usr-001"}, "Plano": {"S": "Cartoes-Prod"}, "ExpiraEm": {"N": "1893456000"}}' \
  --return-consumed-capacity TOTAL
```

3. **Comparar Consumo de RCU (Eventually vs. Strongly Consistent):**
   * **Leitura Eventually Consistent (padrão):**

```shell
aws dynamodb get-item \
  --table-name SessoesUsuarios-Lab08 \
  --key '{"UserId": {"S": "usr-001"}}' \
  --return-consumed-capacity TOTAL
```

   *(Observe que `ConsumedCapacity.CapacityUnits` retorna **0.5** RRU — ou RCU no modo Provisioned).*

   * **Leitura Strongly Consistent:**

```shell
aws dynamodb get-item \
  --table-name SessoesUsuarios-Lab08 \
  --key '{"UserId": {"S": "usr-001"}}' \
  --consistent-read \
  --return-consumed-capacity TOTAL
```

   *(Observe que `ConsumedCapacity.CapacityUnits` retorna **1.0** RRU — exatamente o dobro do custo).*

## Passo 2 — Habilitar TTL (Time To Live) no DynamoDB
1. Ative a expiração automática de itens usando o atributo `ExpiraEm` (sem consumir WCUs na exclusão):

```shell
aws dynamodb update-time-to-live \
  --table-name SessoesUsuarios-Lab08 \
  --time-to-live-specification "Enabled=true, AttributeName=ExpiraEm"
```

2. Valide o status do TTL no Console AWS > **DynamoDB** > **Tables** > `SessoesUsuarios-Lab08` > **Additional settings** > **Time to Live (TTL)**.

## Passo 3 — Provisionar Amazon RDS for PostgreSQL (Multi-AZ vs. Single-AZ)
1. Acesse o Console AWS > **RDS** > **Create database**.
2. Selecione **Standard create** > **PostgreSQL**.
3. Em **Templates**, escolha **Free tier** (isso mantém Single-AZ e `db.t3.micro`/`db.t4g.micro`).
4. Defina **DB instance identifier** como `rds-lab08-postgres`.
5. Em **Credentials management**, observe a opção **Managed in AWS Secrets Manager** (recomendada para rotação automática em produção).
6. Em **Storage**, confirme **Enable storage autoscaling** e verifique que **Public access** está configurado como **No** (boa prática de segurança).
7. Clique em **Create database** e acompanhe o status até ficar **Available**.

## Passo 4 — Inspecionar Arquitetura de Cache (ElastiCache / DAX — Estudo no Console)
1. Acesse o Console AWS > **ElastiCache** > **Create Redis OSS cache** (ou **Valkey**). Sem finalizar a criação (para evitar cobrança), observe as opções:
   * **Multi-AZ** e **Auto-failover** (exclusivos de Redis/Valkey, ausentes no Memcached).
   * **Encryption at rest** e **Encryption in transit** (TLS).
2. Acesse **DynamoDB** > **DAX** > **Clusters** e revise a opção de subnet group e IAM Role para cache em memória em microssegundos.

## Passo 5 — Limpeza (Cleanup Checklist)
* **Excluir Tabela DynamoDB:**

```shell
aws dynamodb delete-table --table-name SessoesUsuarios-Lab08
```

* **Excluir Instância RDS:** No Console AWS > **RDS** > **Databases**, selecione `rds-lab08-postgres` > **Actions** > **Delete**. Desmarque *Create final snapshot* e *Retain automated backups* (para não manter custos residuais de snapshot) e confirme a exclusão.
* **Secrets Manager (se habilitado):** Caso tenha selecionado o gerenciamento via Secrets Manager, agende a exclusão imediata do segredo criado para `rds-lab08-postgres`.

---

# 7. Referência para Estudo: Legenda dos Serviços AWS

| Serviço / Recurso AWS | Definição Rápida e Foco no Exame SAA-C03 |
| :--- | :--- |
| **Amazon RDS** | Banco relacional gerenciado (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB) com Multi-AZ e Read Replicas. |
| **Amazon Aurora** | Banco relacional nativo da nuvem com storage distribuído (6 cópias em 3 AZs, até 256 TiB dependendo da engine) e até 15 réplicas. |
| **Aurora Serverless v2** | Escala automática de capacidade em ACUs em frações de segundo para cargas intermitentes/imprevisíveis. |
| **Aurora Global Database** | Replicação física *cross-region* com RPO em segundos e RTO < 1 minuto. |
| **Amazon RDS Proxy** | Pool de conexões gerenciado para aplicações serverless (AWS Lambda) e failover mais rápido. |
| **Amazon DynamoDB** | Banco NoSQL chave-valor/documento com latência de milissegundos em qualquer escala. |
| **DynamoDB Accelerator (DAX)** | Cache em memória totalmente gerenciado para DynamoDB com latência em microssegundos. |
| **DynamoDB Global Tables** | Replicação *multi-region, multi-active* (ativo-ativo) para aplicações globais. |
| **Amazon ElastiCache (Redis/Valkey)** | Cache em memória com estruturas ricas (Sorted Sets, Pub/Sub), persistência e Multi-AZ com failover. |
| **Amazon ElastiCache (Memcached)** | Cache em memória simples (chave-valor), *multi-threaded* e sem persistência ou Multi-AZ nativo. |

---

# 8. Referências Oficiais da Documentação AWS (Estudo Aprofundado)

* [Amazon RDS User Guide — Multi-AZ e Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
* [Amazon Aurora User Guide — Arquitetura e Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
* [Amazon RDS Proxy — Pool de Conexões para Lambda](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html)
* [Amazon DynamoDB Developer Guide — Read Consistency e TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
* [DynamoDB Accelerator (DAX)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.html)
* [Amazon ElastiCache — Comparando Redis/Valkey e Memcached](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/SelectEngine.html)

---

# 9. Apêndice Conceitual

- [Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)](./Apendice%20Conceitual%20-%20Guia%20das%20Camadas%20de%20Rede%20%28Modelo%20OSI%20L1%20a%20L7%29.md)
