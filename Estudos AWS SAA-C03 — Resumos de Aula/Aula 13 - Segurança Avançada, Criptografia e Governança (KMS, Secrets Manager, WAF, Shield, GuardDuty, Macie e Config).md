# Aula 13 AWS SAA-C03 — Segurança Avançada, Criptografia e Governança (KMS, Secrets Manager, WAF, Shield, GuardDuty, Macie e Config)

> **Foco:** Domínio 1 — Arquiteturas Seguras (30% do exame) | **Semana 7 de 12** | **Preparação para Fev/Mar 2027**
>
> **Legenda de destaques:** 🟡 regras, conceitos críticos e armadilhas de prova | 🟢 boas práticas, soluções ideais e respostas corretas

---

# 1. Visão Arquitetural e Conceitos Fundamentais

O **Domínio 1 (Design Secure Architectures)** representa **30% da prova SAA-C03** — o maior peso individual do exame. Nesta aula, consolidamos os serviços de **criptografia, gestão de segredos, proteção de borda/DDoS e detecção contínua de ameaças/conformidade**.

## AWS KMS (Key Management Service)

- **Função:** Criação, gerenciamento e auditoria de chaves de criptografia (**KMS Keys**, antigas CMKs) integradas nativamente com S3, EBS, RDS, SQS, Lambda, Secrets Manager e CloudTrail.
- **Tipos de Chaves:**
  - **AWS Owned Keys:** Gerenciadas pela AWS em múltiplas contas (gratuitas, ==sem auditoria/visibilidade==).
  - **AWS Managed Keys (`aws/s3`, `aws/ebs`):** Criadas na conta para um serviço específico; ==rotação anual== (==sem controle de Key Policy==).
  - **Customer Managed Keys (CMK):** Criadas e gerenciadas por você. Permitem <mark style="background-color: #b7f7c4; color: #000000;">Key Policies customizadas</mark>, <mark style="background-color: #b7f7c4; color: #000000;">compartilhamento cross-account</mark>, rotação automática (padrão anual, configurável de ==90 a 2.560 dias==) e agendamento de exclusão (==7 a 30 dias==).
- **Envelope Encryption:** Para arquivos maiores que ==4 KB==, o KMS gera uma *Data Key* que criptografa os dados localmente; a *Data Key* criptografada é armazenada junto ao dado.

## AWS Secrets Manager vs. SSM Parameter Store

- **AWS Secrets Manager:** Focado em **credenciais sensíveis** (RDS/Aurora/Redshift, chaves de API). Diferencial crítico: <mark style="background-color: #b7f7c4; color: #000000;">rotação automática nativa</mark> via Lambda e replicação **Multi-Region**. Custo por segredo/mês + chamadas de API.
- **Systems Manager (SSM) Parameter Store:** Armazenamento hierárquico (`String`, `StringList`, `SecureString` com KMS). ==Standard é gratuito==; ==não possui rotação nativa==.

## Proteção de Borda e Rede: AWS WAF vs. AWS Shield

- **AWS WAF (Web Application Firewall — Camada 7):** Protege **CloudFront, ALB, API Gateway e AppSync** contra <mark style="background-color: #b7f7c4; color: #000000;">SQLi, XSS e rate-limiting</mark> por IP e *geo-blocking*.
- **AWS Shield (Proteção DDoS — Camadas 3 e 4):**
  - **Shield Standard:** ==Gratuito e automático== para todos os clientes AWS (DDoS L3/L4).
  - **Shield Advanced:** Pago (`$3.000/mês`), cobre ==L3/L4/L7==, <mark style="background-color: #b7f7c4; color: #000000;">SRT 24x7</mark> (ex-DRT) e **proteção financeira** contra picos de escala DDoS.

## Detecção de Ameaças, Dados Sensíveis e Conformidade

- **Amazon GuardDuty:** Detecção inteligente de ameaças usando ML em **CloudTrail, VPC Flow Logs, DNS Logs e EKS Audit Logs** ==sem agentes==.
- **Amazon Macie:** Usa ML e *pattern matching* para descobrir <mark style="background-color: #b7f7c4; color: #000000;">dados sensíveis (PII) no S3</mark>.
- **AWS Config:** Audita configurações e detecta *configuration drift* com <mark style="background-color: #b7f7c4; color: #000000;">remediação automática</mark> via SSM Automation.
- **Amazon Inspector:** Varredura contínua de vulnerabilidades (**CVEs**) em <mark style="background-color: #b7f7c4; color: #000000;">EC2, ECR e Lambda</mark>.

---

# 2. Diagramas de Arquitetura (Mermaid)

### 1. Defesa em Profundidade (Borda → Aplicação → Dados)

```mermaid
flowchart LR
    Internet["🌐 Tráfego Internet"] --> Shield["AWS Shield<br/>(DDoS L3/L4)"]
    Shield --> WAF["AWS WAF<br/>(SQLi / XSS / Rate Limit)"]
    WAF --> CF["CloudFront / ALB"]
    CF --> App["EC2 / ECS / Lambda"]
    
    App --> SM["AWS Secrets Manager<br/>(Rotação Automática)"]
    App --> RDS["RDS / S3<br/>(KMS CMK - Envelope Enc.)"]
```

```mermaid
flowchart TB
    subgraph Fontes["Logs e Recursos AWS"]
        CT["CloudTrail / VPC Flow / DNS"]
        S3Data["Buckets Amazon S3"]
        Res["Configuração de Recursos"]
        Compute["EC2 / ECR / Lambda"]
    end

    CT --> GD["Amazon GuardDuty<br/>(Ameaças via ML)"]
    S3Data --> Macie["Amazon Macie<br/>(Descoberta de PII)"]
    Res --> Config["AWS Config<br/>(Drift + Remediação)"]
    Compute --> Insp["Amazon Inspector<br/>(Vulnerabilidades / CVEs)"]

    GD --> SH["AWS Security Hub<br/>(Painel Centralizado)"]
    Macie --> SH
    Config --> SH
    Insp --> SH
```

---

# 3. Matriz Comparativa e Trade-offs Arquiteturais

| **Serviço AWS** | **Escopo Principal** | **Instalação de Agente?** | **Caso de Uso Clássico na Prova SAA-C03** |
| --- | --- | --- | --- |
| **AWS KMS** | Criptografia em repouso (CMK) | Não | Criptografia com auditoria, *cross-account* e rotação |
| **Secrets Manager** | Segredos / Credenciais de BD | Não | **Rotação automática** de senhas RDS/Aurora |
| **SSM Parameter Store** | Configs e segredos simples | Não | Armazenamento barato/gratuito sem rotação nativa |
| **AWS WAF** | Firewall HTTP/HTTPS (L7) | Não | Bloquear **SQLi, XSS**, *rate limit* e bots |
| **AWS Shield** | Proteção DDoS (L3/L4) | Não | Standard (grátis); Advanced (24x7 SRT + proteção de custo) |
| **Amazon GuardDuty** | Detecção de ameaças (ML) | Não | Alertar comportamento anômalo em VPC/CloudTrail/DNS |
| **Amazon Macie** | Descoberta de PII no S3 | Não | Identificar **cartões/CPF/dados pessoais** em buckets S3 |
| **AWS Config** | Conformidade e histórico | Não | Auditar/remediar recursos fora do padrão (ex.: S3 público) |
| **Amazon Inspector** | Vulnerabilidades (CVEs) | EC2 (SSM) / ECR / Lambda | Scan de pacotes vulneráveis em EC2, ECR e Lambda |

---

# 4. Boas Práticas nos 4 Pilares do Exame

- **Segurança:** Use **KMS Customer Managed Keys (CMK)** quando precisar controlar quem pode descriptografar dados entre contas diferentes ou auditar o uso de chaves no CloudTrail. Prefira **Secrets Manager** para senhas de banco de dados (elimina credenciais estáticas no código).
- **Resiliência:** Habilite **AWS Shield Advanced** em workloads críticos sujeitos a ataques DDoS volumétricos. Use **Secrets Manager Multi-Region Replication** para arquiteturas *Disaster Recovery* em múltiplas regiões.
- **Performance:** Utilize **Envelope Encryption** via KMS para arquivos grandes (evita enviar o payload inteiro pela rede para o KMS). Aplique regras de *rate limiting* no **AWS WAF** na borda (CloudFront) para bloquear tráfego malicioso antes de atingir seus servidores.
- **Otimização de Custos:** Use **SSM Parameter Store (Standard)** para parâmetros de configuração e segredos que não exigem rotação automática (economia frente ao Secrets Manager). Mantenha **Shield Standard** quando não houver necessidade explícita de suporte SRT 24x7 ou proteção financeira contra DDoS.

---

# 5. Questões Comentadas no Estilo SAA-C03

## Questão 1

Uma empresa de saúde armazena milhões de documentos médicos em buckets do **Amazon S3**. A equipe de compliance precisa de uma solução totalmente gerenciada que **identifique automaticamente documentos contendo informações pessoalmente identificáveis (PII)**, como números de cartão de crédito e CPF, e gere alertas no **AWS Security Hub** — **sem desenvolver scripts customizados**. Qual serviço AWS atende a esse requisito?

- **A)** Amazon GuardDuty.
- **B)** Amazon Inspector.
- **C) Amazon Macie**.
- **D)** AWS Config.

### Gabarito Comentado: C

- **Por que está correta:** O <mark style="background-color: #b7f7c4; color: #000000;">Amazon Macie</mark> usa **ML e pattern matching** para classificar <mark style="background-color: #b7f7c4; color: #000000;">dados sensíveis (PII) no S3</mark>, integrando-se nativamente ao **AWS Security Hub**.
- **Por que as outras falham:**
  - **A:** GuardDuty detecta ameaças e atividades suspeitas em logs (CloudTrail, VPC Flow, DNS), não inspeciona conteúdo de arquivos para PII.
  - **B:** Inspector verifica vulnerabilidades de software (CVEs) em EC2, ECR e Lambda.
  - **D:** AWS Config audita a configuração de recursos (ex.: se o bucket está criptografado ou público), não o conteúdo interno dos objetos.

---

## Questão 2

Uma aplicação web crítica hospedada atrás de um **Application Load Balancer (ALB)** está sofrendo ataques de **SQL Injection** e tentativas de **força bruta** vindas de um conjunto dinâmico de IPs. A equipe precisa bloquear esses ataques de camada 7 (HTTP/HTTPS) e limitar a taxa de requisições por IP com **baixo esforço operacional**. Qual solução é a mais indicada?

- **A)** Configurar regras de Deny na Network ACL (NACL) da sub-rede pública.
- **B)** Associar uma **Web ACL do AWS WAF** ao ALB com regras gerenciadas para SQLi e uma regra baseada em taxa (*rate-based rule*).
- **C)** Ativar apenas o AWS Shield Standard no ALB.
- **D)** Alterar o Security Group do ALB para bloquear a porta 443.

### Gabarito Comentado: B

- **Por que está correta:** O <mark style="background-color: #b7f7c4; color: #000000;">AWS WAF</mark> atua na **Camada 7 (HTTP/HTTPS)**, protege contra **SQL Injection** (*AWS Managed Rules*) e oferece <mark style="background-color: #b7f7c4; color: #000000;">rate-based rules</mark> para bloquear automaticamente IPs abusivos.
- **Por que as outras falham:**
  - **A:** NACLs operam em L3/L4 (IP/porta), não inspecionam payload HTTP (SQLi) e não fazem *rate limiting*.
  - **C:** Shield Standard protege apenas contra DDoS volumétrico de camada 3 e 4, não contra SQL Injection ou força bruta L7.
  - **D:** Bloquear a porta 443 derrubaria o acesso de todos os usuários legítimos.

---

# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero / Baixo)

**Objetivo:** Criar uma **regra do AWS Config** (ou inspecionar o **KMS**) para detectar buckets S3 sem criptografia ou públicos e testar um segredo seguro no **SSM Parameter Store**.

## Passo 1 — Criar um Segredo Gratuito no SSM Parameter Store

1. No Console AWS > **Systems Manager** > **Parameter Store** > **Create parameter**.
2. Nome: `/lab13/app/db_password`, Tier: **Standard** (gratuito), Type: **SecureString** (usa KMS `aws/ssm`).
3. Valor: `SenhaForte@2026`. Clique em **Create parameter**.

## Passo 2 — Validar Acesso via AWS CLI (opcional)

```
# Retorna o valor criptografado (ciphertext)
aws ssm get-parameter --name "/lab13/app/db_password"

# Retorna o valor descriptografado (exige permissão kms:Decrypt)
aws ssm get-parameter --name "/lab13/app/db_password" --with-decryption
```

## Passo 3 — Inspecionar Opções no AWS KMS

- Acesse **AWS KMS** > **Customer managed keys** e revise as opções de **Key Policy** e **Automatic key rotation (1 year)** (não é necessário criar a chave se quiser evitar custo de $1/mês).

## Passo 4 — Limpeza (Cleanup Checklist)

- Exclua o parâmetro `/lab13/app/db_password` no **SSM Parameter Store**.

---

# 7. Referência para Estudo: Legenda dos Serviços AWS

| **Serviço / Recurso AWS** | **Definição Rápida e Foco no Exame SAA-C03** |
| --- | --- |
| **AWS KMS** | Gestão de chaves de criptografia (*Envelope Encryption*, CMKs, auditoria CloudTrail). |
| **AWS Secrets Manager** | Gestão de segredos com **rotação automática nativa** (RDS/Aurora) e replicação Multi-Region. |
| **SSM Parameter Store** | Configurações e `SecureString` gratuitos (Standard), sem rotação automática nativa. |
| **AWS WAF** | Firewall L7 contra SQLi, XSS, bots e *rate limiting* (CloudFront/ALB/API Gateway). |
| **AWS Shield** | Proteção DDoS L3/L4 (Standard grátis; Advanced com SRT 24x7 e proteção de custo). |
| **Amazon GuardDuty** | Detecção de ameaças via ML em logs (CloudTrail, VPC Flow, DNS, EKS). |
| **Amazon Macie** | Descoberta de dados sensíveis (**PII**) no **Amazon S3**. |
| **AWS Config** | Auditoria de configuração, *drift* e remediação automática. |
| **Amazon Inspector** | Varredura de vulnerabilidades (CVEs) em EC2, ECR e Lambda. |

---

# 8. Referências Oficiais da Documentação AWS

- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [AWS WAF, Shield, and Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [Amazon GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [Amazon Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html)
- [AWS Config Developer Guide](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)

---

# 9. Apêndice Conceitual

- [Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)](./Apendice%20Conceitual%20-%20Guia%20das%20Camadas%20de%20Rede%20%28Modelo%20OSI%20L1%20a%20L7%29.md)
