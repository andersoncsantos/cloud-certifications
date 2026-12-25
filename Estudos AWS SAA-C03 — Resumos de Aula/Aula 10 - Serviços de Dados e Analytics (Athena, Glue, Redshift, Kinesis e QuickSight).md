# Aula 10 AWS SAA-C03 — Serviços de Dados e Analytics (Athena, Glue, Redshift, Kinesis e QuickSight)

> **Foco:** Domínio 3 — Arquiteturas de Alta Performance (24% do exame) | **Semana 5 de 12** | **Preparação para Fev/Mar 2027**
>
> **Legenda de destaques:** 🟡 regras, conceitos críticos e armadilhas de prova | 🟢 boas práticas, soluções ideais e respostas corretas

---

# 1. Visão Arquitetural e Conceitos Fundamentais

Na prova **SAA-C03**, questões de dados e analytics exigem escolher a **ferramenta serverless ou gerenciada correta** para cada etapa do pipeline: **ingestão em tempo real (Kinesis / Firehose)**, **catálogo e ETL (AWS Glue)**, **consultas ad-hoc no S3 (Athena)**, **data warehouse relacional OLAP (Redshift)** e **visualização de BI (QuickSight)**.

## Amazon Kinesis (Ingestão de Streaming)

- **Kinesis Data Streams (KDS):** Ingestão de dados em ==tempo real (sub-segundo)==. Escala por **Shards** (ou modo *On-Demand*). Retenção padrão de ==24h (até 365 dias)==. Permite múltiplos consumidores independentes com replay de dados.
- **Amazon Data Firehose (ex-Kinesis Data Firehose):** Totalmente gerenciado e <mark style="background-color: #b7f7c4; color: #000000;">serverless</mark> para entrega em **near real-time** (buffer de ==0s a 900s== ou ==1 a 128 MiB==; anteriormente o mínimo era 60s) diretamente para **S3, Redshift, OpenSearch, Splunk** ou endpoints HTTP. Suporta transformação em voo via **Lambda** e conversão de formato (JSON → **Parquet/ORC**).

## AWS Glue (Catálogo e ETL Serverless)

- **Glue Data Catalog:** Metastore central compatível com Apache Hive; armazena schemas e definições de tabelas para Athena, Redshift Spectrum e EMR.
- **Glue Crawlers:** Vasculham o S3, RDS ou JDBC automaticamente para inferir schemas e popular o Data Catalog.
- **Glue ETL:** Jobs **serverless** baseados em **Apache Spark / Python** para limpeza, transformação e particionamento de dados (ex.: CSV/JSON → **Parquet**).

## Amazon Athena (Consultas Ad-hoc Serverless)

- **Arquitetura:** Engine **SQL serverless** (baseada em Trino/Presto) que consulta dados diretamente no **Amazon S3** usando o **Glue Data Catalog**.
- **Custo:** Cobrado por ==TB escaneado==.
- **Otimização Crítica de Prova:** Sempre converta dados para <mark style="background-color: #b7f7c4; color: #000000;">Apache Parquet ou ORC</mark> comprimidos e use <mark style="background-color: #b7f7c4; color: #000000;">particionamento</mark> (ex.: `year=2026/month=12/`) para reduzir drasticamente o volume escaneado e o custo.

## Amazon Redshift (Data Warehouse OLAP)

- **Arquitetura:** Banco colunar MPP (*Massively Parallel Processing*) voltado para **analytics complexo e agregações em grande escala (OLAP)**.
- **Redshift Serverless:** Escala automaticamente sem necessidade de gerenciar clusters.
- **Redshift Spectrum:** Permite <mark style="background-color: #b7f7c4; color: #000000;">consultar S3 diretamente</mark> (sem carregar para o cluster) unindo tabelas locais com o *Data Lake*.
- **Resiliência:** Snapshots automáticos/manuais para S3 com suporte a cópia cross-region.

## Amazon QuickSight (Business Intelligence)

- **Arquitetura:** Serviço de **BI serverless** com dashboards interativos e precificação por sessão/usuário (*pay-per-session*).
- **SPICE:** Engine em memória (*Super-fast, Parallel, In-memory Calculation Engine*) que <mark style="background-color: #b7f7c4; color: #000000;">acelera dashboards</mark> e evita sobrecarga nos bancos de dados de origem.
- **Segurança:** Suporta <mark style="background-color: #b7f7c4; color: #000000;">Row-Level Security (RLS)</mark> e **Column-Level Security (CLS)** para multi-tenancy.

---

# 2. Diagramas de Arquitetura (Mermaid)

### 1. Pipeline Completo de Dados Moderno (Streaming + Data Lake + BI)

```mermaid
flowchart TB
    subgraph Ingestao["1. Ingestão & Streaming (Near Real-Time)"]
        direction LR
        Prod["📱 Produtores<br/>(App / IoT / Logs)"] --> Firehose["Amazon Data Firehose<br/>(Serverless | Conversão Parquet)"]
    end

    subgraph Storage["2. Armazenamento Central (Data Lake)"]
        S3Raw[("Amazon S3 Data Lake<br/>(Particionado: year/month/day)")]
    end

    subgraph Catalogo["3. Metadados & Catálogo"]
        direction LR
        Crawler["AWS Glue Crawler"] --> Catalog["AWS Glue Data Catalog<br/>(Metastore Central Hive)"]
    end

    subgraph Analytics["4. Processamento Analítico & OLAP"]
        direction LR
        Athena["Amazon Athena<br/>(SQL Serverless Ad-hoc)"]
        Redshift["Amazon Redshift<br/>(Data Warehouse / Spectrum)"]
    end

    subgraph BI["5. Visualização & Business Intelligence"]
        QS["Amazon QuickSight<br/>(Dashboards / Engine SPICE + RLS)"]
    end

    Firehose -- "JSON → Parquet" --> S3Raw
    S3Raw --> Crawler
    S3Raw --> Athena
    S3Raw --> Redshift
    Catalog -. "Schema" .-> Athena
    Catalog -. "Schema Externo" .-> Redshift
    Athena --> QS
    Redshift --> QS
```

```mermaid
flowchart TB
    Source["Eventos em Tempo Real"]
    Source --> Decision{"Precisa de latência<br/>< 1s ou replay?"}
    Decision -- "Sim" --> KDS["Kinesis Data Streams<br/>(Shards / On-Demand | 1–365d retenção)"]
    Decision -- "Não (near real-time)" --> KDF["Amazon Data Firehose<br/>(Zero Admin | Entrega S3/Redshift)"]
    KDS --> Cons["Múltiplos Consumidores<br/>(Lambda, Flink, EC2)"]
```

---

# 3. Matriz Comparativa e Trade-offs Arquiteturais

| **Serviço AWS** | **Tipo / Paradigma** | **Latência** | **Modelo de Custo** | **Caso de Uso Típico na Prova** |
| --- | --- | --- | --- | --- |
| **Kinesis Data Streams** | Streaming em tempo real | Sub-segundo | Por shard/hora ou *On-Demand* | Processamento imediato, fraude, replay |
| **Amazon Data Firehose** | Entrega de streaming gerenciada | Near real-time (0s–900s) | Por GB ingerido | Gravar logs/eventos no S3/Redshift em Parquet |
| **AWS Glue** | Catálogo + ETL (Spark/Python) | Batch / Micro-batch | Por DPU/hora (serverless) | Descobrir schemas e converter CSV → Parquet |
| **Amazon Athena** | SQL ad-hoc no S3 | Segundos | Por TB escaneado | Consultas esporádicas em logs/data lake sem servidor |
| **Amazon Redshift** | Data Warehouse (OLAP) | Sub-segundo a segundos | Por nó/hora ou RPU (*Serverless*) | Dashboards executivos, JOINs complexos, BI pesado |
| **Amazon QuickSight** | Business Intelligence | Interativo (SPICE) | Por usuário/sessão | Dashboards multi-tenant com zero infraestrutura |

---

# 4. Boas Práticas nos 4 Pilares do Exame

- **Segurança:** Criptografe dados em trânsito (TLS) e em repouso (**SSE-KMS**) no S3, Firehose, Glue e Redshift. No QuickSight, aplique **Row-Level Security (RLS)** para garantir que cada equipe/cliente veja apenas seus próprios registros. Use **VPC Endpoints** para acesso privado ao S3 e Glue.
- **Resiliência:** Configure *Cross-Region Snapshot Copy* no Redshift. No Firehose, defina um bucket S3 de **backup para registros com falha** (*S3 backup for failed records*).
- **Performance:** No **Athena**, sempre use **Parquet/ORC + compressão (Snappy/ZSTD) + particionamento** (ou *Partition Projection*). No **QuickSight**, mantenha datasets no **SPICE** para evitar queries repetidas no Redshift/Athena.
- **Otimização de Custos:** Prefira **Data Firehose** em vez de gerenciar consumidores EC2 para Kinesis quando *near real-time* for aceitável. Use **Athena** para consultas esporádicas (em vez de manter um cluster Redshift ligado 24/7) e **Redshift Serverless** para cargas intermitentes.

---

# 5. Questões Comentadas no Estilo SAA-C03

## Questão 1

Uma equipe de engenharia armazena 50 TB de logs em formato **JSON** no **Amazon S3** e executa consultas semanais com o **Amazon Athena**. Os custos estão altos e as consultas são lentas. O arquiteto precisa reduzir significativamente o custo e melhorar a performance **sem gerenciar servidores ou clusters**. Qual solução é a mais recomendada?

- **A)** Provisionar um cluster Amazon EMR permanente para ler os arquivos JSON em memória.
- **B)** Utilizar um job do **AWS Glue ETL** para converter os logs JSON para **Apache Parquet particionado** por data no S3 e consultá-los com Athena.
- **C)** Mover todos os 50 TB de logs para uma instância Amazon RDS PostgreSQL Multi-AZ.
- **D)** Ativar o S3 Versioning no bucket para acelerar as leituras do Athena.

### Gabarito Comentado: B

- **Por que está correta:** O **Athena** cobra por ==volume de dados escaneados==. Converter JSON para <mark style="background-color: #b7f7c4; color: #000000;">Parquet particionado</mark> reduz drasticamente tempo e custo, de forma 100% serverless com **AWS Glue**.
- **Por que as outras falham:**
  - **A:** EMR permanente adiciona custo operacional e de servidores 24/7 desnecessários para consultas semanais.
  - **C:** RDS é OLTP (transacional) e seria extremamente caro e inadequado para 50 TB de logs analíticos.
  - **D:** S3 Versioning apenas mantém histórico de objetos e não otimiza performance de leitura analítica.

---

## Questão 2

Uma empresa precisa capturar eventos de clique de um aplicativo móvel com **zero gerenciamento de infraestrutura**, converter os dados de JSON para **Parquet** durante a ingestão e gravá-los no **Amazon S3** em intervalos de poucos minutos para análise posterior no Athena. Qual serviço atende melhor a esse requisito?

- **A)** Amazon Kinesis Data Streams com instâncias EC2 consumindo os dados.
- **B) Amazon Data Firehose** configurado com conversão de formato para **Apache Parquet** e destino S3.
- **C)** AWS Direct Connect com AWS Snowball Edge.
- **D)** Amazon SQS Standard Queue enviando arquivos diretamente para o S3.

### Gabarito Comentado: B

- **Por que está correta:** O <mark style="background-color: #b7f7c4; color: #000000;">Amazon Data Firehose</mark> é totalmente **serverless**, entrega em *near real-time*, converte nativamente <mark style="background-color: #b7f7c4; color: #000000;">JSON para Parquet</mark> (via Glue Data Catalog) e grava diretamente no **Amazon S3**.
- **Por que as outras falham:**
  - **A:** Exige gerenciamento de Shards e de instâncias EC2 consumidoras.
  - **C:** Soluções de rede dedicada/transferência física offline, sem relação com streaming de eventos móveis.
  - **D:** SQS não converte JSON para Parquet nem grava nativamente no S3.

---

# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero / Baixo)

**Objetivo:** Catalogar um arquivo CSV no S3 com **AWS Glue Data Catalog**, consultá-lo via **Amazon Athena** e converter para **Parquet** via query CTAS (`CREATE TABLE AS`).

## Passo 1 — Criar Bucket e Dados de Exemplo

1. No **S3**, crie `lab10-athena-glue-<SEU-NOME>` e uma pasta `raw/`.
2. Faça upload de um pequeno arquivo `vendas.csv`:

```
id,categoria,valor,data
1,eletronicos,1500.00,2026-12-20
2,livros,85.50,2026-12-21
```

3. Crie também uma pasta `athena-results/` para os resultados das consultas.

## Passo 2 — Criar Tabela no Glue/Athena

1. Acesse o **Amazon Athena** > **Settings** > configure o *Query result location* para `s3://lab10-athena-glue-<SEU-NOME>/athena-results/`.
2. Crie a tabela externa apontando para `raw/` ou execute um **AWS Glue Crawler** apontando para a pasta `raw/`.

## Passo 3 — Converter para Parquet com CTAS

No editor do Athena, execute:

```sql
CREATE TABLE vendas_parquet
WITH (format = 'PARQUET', parquet_compression = 'SNAPPY',
      external_location = 's3://lab10-athena-glue-<SEU-NOME>/parquet/')
AS SELECT * FROM vendas;
```

Compare a quantidade de dados escaneados (*Data scanned*) entre `SELECT * FROM vendas` e `SELECT valor FROM vendas_parquet`.

## Passo 4 — Limpeza (Cleanup Checklist)

- Exclua as tabelas no **AWS Glue Data Catalog** (`vendas`, `vendas_parquet`).
- Esvazie e exclua o bucket **Amazon S3**.

---

# 7. Referência para Estudo: Legenda dos Serviços AWS

| **Serviço / Recurso AWS** | **Definição Rápida e Foco no Exame SAA-C03** |
| --- | --- |
| **Kinesis Data Streams** | Streaming em tempo real (< 1s), shards/On-Demand, múltiplos consumidores e replay. |
| **Amazon Data Firehose** | Ingestão *near real-time* serverless para S3/Redshift/OpenSearch com conversão Parquet. |
| **AWS Glue** | Data Catalog (metastore Hive), Crawlers e ETL serverless (Spark/Python). |
| **Amazon Athena** | SQL serverless no S3; otimize com Parquet/ORC + particionamento. |
| **Amazon Redshift** | Data Warehouse OLAP MPP; use *Spectrum* para consultar S3 sem carregar dados. |
| **Amazon QuickSight** | BI serverless com engine em memória **SPICE** e **Row-Level Security (RLS)**. |

---

# 8. Referências Oficiais da Documentação AWS

- [Amazon Athena Best Practices](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html)
- [AWS Glue Developer Guide](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html)
- [Amazon Data Firehose Developer Guide](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)
- [Amazon Redshift Getting Started](https://docs.aws.amazon.com/redshift/latest/dg/welcome.html)
- [Amazon QuickSight User Guide](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html)

---

# 9. Apêndice Conceitual

- [Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)](./Apendice%20Conceitual%20-%20Guia%20das%20Camadas%20de%20Rede%20%28Modelo%20OSI%20L1%20a%20L7%29.md)
