# Aula 03 AWS SAA-C03 — Criptografia, Gestão de Segredos e Detecção Contínua de Ameaças na AWS

> **Foco:** Domínio 1 — Arquiteturas Seguras (30% do exame) | **Semana 2 de 12** | **Preparação para Fev/Mar 2027**
>
> **Legenda de destaques:** 🟡 regras, conceitos críticos e armadilhas de prova | 🟢 boas práticas, soluções ideais e respostas corretas

---

# 1. Visão Arquitetural e Conceitos Fundamentais

## Proteção de Dados em Repouso e em Trânsito

- **AWS Key Management Service (KMS):** Serviço gerenciado para criação e controle operacional de chaves criptográficas (KMS Keys), respaldado por Hardware Security Modules (HSMs) validados pelo padrão FIPS 140-3.

- **Envelope Encryption (Criptografia de Envelope):** Como o KMS possui um ==limite de 4 KB== para cifrar ou decifrar dados diretamente via API (`kms:Encrypt`), serviços de armazenamento como Amazon S3, EBS e RDS adotam a criptografia de envelope. Nesse modelo, o KMS gera uma Data Key única por objeto ou volume. Os dados são cifrados localmente pelo próprio serviço cliente utilizando a chave de dados em texto claro (Plaintext Data Key). A Plaintext Data Key é descartada da memória imediatamente após a operação, e a Encrypted Data Key (cifrada pela KMS Key) é persistida junto aos metadados do recurso.

- **AWS Owned Keys:** Chaves mantidas internamente pela infraestrutura da AWS e utilizadas como padrão (ex.: SSE-S3 padrão). Não existem dentro da conta do cliente, ==não acarretam custo adicional== e ==não emitem eventos no CloudTrail==.

- **AWS Managed Keys (`aws/s3`, `aws/ebs`, `aws/rds`):** Criadas automaticamente pela AWS na conta do cliente na primeira utilização de um serviço com KMS. Incluem ==rotação automática anual== gerenciada pela AWS. Os clientes ==não podem modificar a Key Policy== nem excluí-las.

- **Customer Managed Keys (CMKs):** Criadas, parametrizadas e administradas diretamente pelo cliente (`$1,00/mês` por chave + chamadas de API). Oferecem controle granular sobre a <mark style="background-color: #b7f7c4; color: #000000;">Key Policy</mark> (obrigatória para delegação de acesso), suportam <mark style="background-color: #b7f7c4; color: #000000;">compartilhamento cross-account</mark>, agendamento de exclusão (==7 a 30 dias==) e opção de rotação automática de material de chave.

- **KMS Multi-Region Keys:** Chaves criptográficas primárias e réplicas distribuídas geograficamente que compartilham o mesmo Key ID e material criptográfico. Permitem <mark style="background-color: #b7f7c4; color: #000000;">decifrar na região secundária</mark> backups, réplicas do S3 (CRR) ou tabelas globais do DynamoDB ==sem re-criptografia==.

- **AWS CloudHSM:** Dispositivo de hardware de segurança ==single-tenant e dedicado==, provisionado na VPC do cliente. Indicado quando legislações ou normas regulatórias exigem controle físico e contratual exclusivo do hardware criptográfico (FIPS 140-3 Level 3) ou quando se empregam cadeias de PKI customizadas incompatíveis com as APIs do KMS.

- **AWS Certificate Manager (ACM):** Provisiona, valida e renova automaticamente <mark style="background-color: #b7f7c4; color: #000000;">certificados SSL/TLS públicos gratuitos</mark> para pontos de terminação integrados (ALB, CloudFront e API Gateway). Certificados públicos do ACM ==não permitem exportar chaves privadas== para instalação manual em EC2.

## Gestão de Segredos e Parâmetros

| **Critério de Comparação** | **AWS Secrets Manager** | **AWS Systems Manager Parameter Store** |
| --- | --- | --- |
| Finalidade Principal | Credenciais dinâmicas e de alto impacto (senhas de banco de dados, chaves de API, credenciais OAuth). | Parâmetros de configuração de aplicações, strings de conexão e segredos operacionais (SecureString). |
| Rotação Automática Nativa | <mark style="background-color: #b7f7c4; color: #000000;">Nativa via Lambda gerenciada</mark> (RDS, Aurora, Redshift e DocumentDB). | ==Não nativa.== Exige Lambda customizada manual. |
| Replicação Multi-Região | <mark style="background-color: #b7f7c4; color: #000000;">Suporte nativo</mark> entre regiões AWS. | ==Não nativa.== Exige automações externas. |
| Modelo de Custos | `$0,40`/segredo/mês + `$0,05`/10.000 chamadas de API. | ==Tier Standard: Gratuito== (até 10.000, 4 KB). Advanced: `$0,05`/mês (8 KB). |

## Segurança de Perímetro e Detecção Contínua de Ameaças

- **AWS WAF (Web Application Firewall):** Filtragem de tráfego na ==Camada 7 (HTTP/HTTPS)== em CloudFront, ALB, API Gateway e AppSync. Protege contra <mark style="background-color: #b7f7c4; color: #000000;">SQLi, XSS e rate-based rules</mark>.

- **AWS Shield:** Mitigação distribuída contra DDoS. O **Shield Standard** é ==gratuito e automático== para L3 e L4. O **Shield Advanced** (`$3.000/mês`) cobre ==L3, L4 e L7==, oferece suporte 24/7 do <mark style="background-color: #b7f7c4; color: #000000;">AWS Shield Response Team (SRT)</mark> e **Cost Protection**.

- **Amazon GuardDuty:** Inteligência de ameaças com ML consumindo CloudTrail, VPC Flow Logs, DNS Query Logs, EKS Audit Logs e S3 Data Events ==sem agentes==.

- **Amazon Inspector:** Varredura contínua de vulnerabilidades (**CVEs**) em <mark style="background-color: #b7f7c4; color: #000000;">EC2, ECR e Lambda</mark>.

- **Amazon Macie:** Machine Learning e regex para classificar <mark style="background-color: #b7f7c4; color: #000000;">dados sensíveis (PII) no S3</mark>.

---

# 2. Fluxos Arquiteturais e Camadas de Proteção

## Fluxo 1 — Criptografia de Envelope (Envelope Encryption) e S3 Bucket Keys

```mermaid
sequenceDiagram
    participant App as Aplicação/Serviço
    participant KMS as AWS KMS
    participant Store as S3/EBS/RDS

    App->>KMS: Solicita Data Key
    KMS-->>App: Plaintext Data Key + Encrypted Data Key
    App->>Store: Criptografa dados com Plaintext Data Key
    App->>Store: Persiste Encrypted Data Key com os dados
    App-->>App: Descarta Plaintext Data Key da memória

    App->>KMS: Solicita descriptografia da Encrypted Data Key
    KMS-->>App: Plaintext Data Key
    App->>Store: Descriptografa os dados
```

- **Requisição de Chave de Dados:** O Amazon S3 recebe uma solicitação de escrita (PUT Object) configurada para SSE-KMS e efetua uma chamada de API kms:GenerateDataKey direcionada à Customer Managed Key (CMK) designada.

- **Resposta Criptográfica do KMS:** O KMS gera um par de chaves: a Plaintext Data Key (chave simétrica de 256 bits descriptografada) e a Encrypted Data Key (cifrada internamente pela CMK). Ambos os valores retornam ao S3 via canal seguro.

- **Cifragem Local e Descarte em Memória:** O motor de armazenamento do S3 criptografa o payload do objeto utilizando a Plaintext Data Key em memória volátil. Imediatamente após a conclusão do bloco de escrita, a chave em texto claro é purgada da memória.

- **Persistência de Metadados:** O objeto criptografado é gravado em disco no storage node junto com a Encrypted Data Key anexada aos seus metadados de sistema.

- **Otimização com S3 Bucket Keys:** Sem Bucket Keys, cada PUT/GET invoca o endpoint do KMS, podendo acarretar custos elevados e gargalos de cota de API. Com a <mark style="background-color: #b7f7c4; color: #000000;">S3 Bucket Key</mark> ativada, o S3 negocia uma chave temporária no nível do bucket e deriva Data Keys locais, ==reduzindo chamadas ao KMS em até 99%==.

## Fluxo 2 — Arquitetura de Defesa em Profundidade (Perímetro L7 + Detecção Passiva)

```mermaid
flowchart TB
    subgraph Borda["1. Borda & Perímetro (L7)"]
        direction LR
        I["🌐 Internet"] --> WAF["AWS WAF<br/>(Regras anti-SQLi / XSS)"]
        WAF --> CF["Amazon CloudFront / ALB<br/>(Terminação TLS ACM)"]
    end

    subgraph Aplicacao["2. Computação & Gestão de Credenciais"]
        direction LR
        APP["Aplicação Backend<br/>(EC2 / ECS em Subnets Privadas)"]
        SM["AWS Secrets Manager<br/>(Rotação Automática 30d)"]
        KMS["AWS KMS<br/>(Customer Managed Keys)"]
        APP --> SM
        APP --> KMS
    end

    subgraph Auditoria["3. Telemetria & Detecção Contínua (Sem Agentes)"]
        direction LR
        CW["Logs Centralizados<br/>(CloudTrail / VPC Flow / DNS)"]
        GD["Amazon GuardDuty<br/>(Threat Intelligence ML)"]
        MACIE["Amazon Macie<br/>(Dados Sensíveis / PII no S3)"]
        INSP["Amazon Inspector<br/>(CVEs em EC2/ECR/Lambda)"]
        CW --> GD
    end

    subgraph Notificacao["4. Alertas & Resposta a Incidentes"]
        direction LR
        EB["Amazon EventBridge / SNS"]
        SH["AWS Security Hub"]
        EB --> SH
    end

    CF --> APP
    APP -. "Logs / Metadados" .-> CW
    GD --> EB
    MACIE --> EB
    INSP --> EB
```

- **Camada de Borda e Perímetro (L7):** O tráfego de entrada da internet atinge o Amazon CloudFront ou o Application Load Balancer (ALB). O endpoint expõe um certificado TLS provisionado e renovado pelo AWS Certificate Manager (ACM). O AWS Shield Advanced protege o ponto de terminação contra cheias volumétricas e ataques distribuídos, enquanto o AWS WAF valida regras anti-SQLi, XSS e limita taxas de requisição por IP de origem.

- **Camada de Aplicação e Isolamento de Credenciais:** As requisições aprovadas pelo WAF são roteadas para instâncias EC2 ou contêineres ECS residentes em sub-redes privadas sem IP público. Para conectar ao banco Amazon RDS, a aplicação solicita a senha atualizada ao AWS Secrets Manager via AWS PrivateLink (Interface VPC Endpoint), beneficiando-se da rotação automática de 30 dias sem interrupção de conectividade.

- **Detecção Contínua e Agregação de Segurança:** Em segundo plano, e sem interceptar o caminho crítico de execução:

- O Amazon GuardDuty analisa registros de DNS, VPC Flow Logs e CloudTrail para identificar comunicações anômalas ou tentativas de exfiltração;

- O Amazon Inspector avalia pacotes instalados e bibliotecas em instâncias e repositórios ECR em busca de CVEs publicadas;

- O Amazon Macie varre periodicamente buckets de armazenamento para identificar vazamentos acidentais de PII;

- Todos os incidentes, scores e achados convergem de maneira normalizada para o AWS Security Hub.

## Fluxo 3 — Guia de Decisão: Segredos e Chaves Criptográficas

```mermaid
flowchart TD
    A[Qual necessidade?] --> B{Configuração simples}
    B -- Sim --> PS[SSM Parameter Store]
    A --> C{Rotação automática de segredo}
    C -- Sim --> SM[Secrets Manager]
    A --> D{Controle de chave criptográfica}
    D -- KMS --> K[AWS KMS]
    D -- HSM dedicado --> H[AWS CloudHSM]
```

---

# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| **Cenário / Requisito** | **Solução Ideal Arquitetada** | **Distratores Descartados** | **Justificativa Técnica do Trade-off** |
| --- | --- | --- | --- |
| Rotacionar automaticamente a senha do RDS a cada 30 dias sem indisponibilidade | <mark style="background-color: #b7f7c4; color: #000000;">AWS Secrets Manager</mark> | SSM Parameter Store ou scripts cron em EC2 | Integração nativa com RDS e Lambdas gerenciadas para troca em duas etapas, sem interromper sessões. |
| Armazenar 5.000 variáveis de configuração com segurança criptografada e menor custo | <mark style="background-color: #b7f7c4; color: #000000;">SSM Parameter Store (Standard Tier)</mark> | AWS Secrets Manager | ==Standard não cobra armazenamento== nem leituras padrão. Secrets Manager custaria `$2.000/mês`. |
| Auditar individualmente o uso de chaves do S3 no CloudTrail e permitir cross-account | <mark style="background-color: #b7f7c4; color: #000000;">KMS Customer Managed Key (CMK)</mark> | AWS Managed Key (`aws/s3`) ou SSE-S3 | ==AWS Managed Keys não permitem editar Key Policy== nem acesso cross-account. SSE-S3 não loga decifragem no CloudTrail. |
| Identificar automaticamente arquivos com números de cartão de crédito e PII no S3 | <mark style="background-color: #b7f7c4; color: #000000;">Amazon Macie</mark> | Amazon GuardDuty ou Amazon Inspector | Macie inspeciona o conteúdo de objetos no S3. GuardDuty lê telemetria; Inspector escaneia SO/contêineres. |
| Bloquear ataques de SQL Injection e limitar taxa a 100 req/min por IP em ALB | <mark style="background-color: #b7f7c4; color: #000000;">AWS WAF associado ao ALB</mark> | Security Groups ou Network ACLs | ==SGs e NACLs atuam em L3/L4== (IP/porta), sem inspecionar HTTP ou SQL. |
| Detectar mineração de criptomoedas ou credenciais comprometidas sem agentes | <mark style="background-color: #b7f7c4; color: #000000;">Amazon GuardDuty</mark> | Amazon Inspector ou agentes de terceiros | Processa telemetria no plano de controle (CloudTrail, VPC Flow Logs, DNS) ==sem agentes==. |

---

# 4. Boas Práticas nos 4 Pilares do Exame

## Segurança

- **Obrigatoriedade de Criptografia em Trânsito (TLS 1.2+):** Implementar Bucket Policies no Amazon S3 com efeito `Deny` e condição ==`"aws:SecureTransport": "false"`==. Essa regra bloqueia qualquer tráfego HTTP em texto claro.

- **Isolamento de Políticas em Customer Managed Keys:** A concessão de acesso via IAM a recursos criptografados com CMK exige que a ==Key Policy permita expressamente== a conta ou a entidade IAM envolvida. Sem essa delegação na raiz da chave, permissões anexadas apenas ao usuário IAM são inoperantes.

- **Centralização de Eventos no Security Hub:** Em ecossistemas AWS Organizations, designar uma conta de auditoria dedicada como administradora de segurança, consolidando eventos do GuardDuty, Inspector e Macie via Security Hub para resposta unificada a incidentes.

## Resiliência

- **Continuidade de Negócios com KMS Multi-Region Keys:** Utilizar chaves multi-regionais em bases com replicação geográfica (DynamoDB Global Tables, Aurora Global Databases ou S3 CRR). Isso elimina a dependência de chamadas criptográficas transcontinentais e assegura decifragem local imediata em caso de failover.

- **Replicação Automatizada de Segredos:** Configurar o AWS Secrets Manager para manter réplicas sincronizadas de credenciais na região secundária de Disaster Recovery, garantindo que aplicações promovidas iniciem conexão de banco sem intervenção humana.

## Performance

- **Mitigação de Throttling com S3 Bucket Keys:** Ativar Bucket Keys em buckets submetidos a tráfego massivo. Isso delega ao S3 a criação de chaves locais temporárias e preserva as quotas por segundo da API do KMS (kms:GenerateDataKey e kms:Decrypt).

- **Cache de Segredos no AWS Lambda:** Inicializar clientes de leitura de segredos (Secrets Manager ou Parameter Store) no escopo de inicialização estático (fora da função handler). O valor recuperado permanece no cache da memória da execução aquecida (warm environment), poupando latência e chamadas remotas de rede.

## Otimização de Custos

- **Economia Escalar com Bucket Keys:** A redução de até 99% no volume de requisições enviadas ao KMS ao utilizar S3 Bucket Keys impacta diretamente na fatura mensal de processamento criptográfico de workloads intensivos em S3.

- **Estratégia de Tiering de Credenciais:** Reservar o AWS Secrets Manager exclusivamente para parâmetros que necessitem de automação de ciclo de vida e rotação gerenciada de credenciais. Credenciais estáticas e configurações operacionais devem residir no SSM Parameter Store Standard para custo zero de armazenamento.

- **Delimitação de Escopo no Amazon Macie:** Restringir tarefas programadas e escaneamento contínuo do Macie a buckets estruturados que recebem uploads externos ou dados de clientes, excluindo buckets de logs técnicos ou ativos estáticos para evitar tarifas por gigabyte processado.

---

# 5. Questões Comentadas no Estilo SAA-C03

## Questão 1

Uma empresa de saúde armazena exames médicos em um bucket Amazon S3 e precisa garantir que todos os arquivos sejam criptografados em repouso. A equipe de auditoria exige que todas as operações de leitura da chave criptográfica sejam registradas no AWS CloudTrail e que o acesso à chave possa ser revogado imediatamente pelos administradores de segurança sem alterar as permissões do bucket S3. Além disso, o bucket recebe cerca de 8.000 requisições por segundo, e a solução deve minimizar custos e evitar limites de taxa (throttling). Qual configuração atende a esses requisitos?

- **A)** Configurar criptografia padrão do S3 com SSE-S3 e habilitar o S3 Versioning.
- **B)** Configurar SSE-KMS utilizando uma Customer Managed Key (CMK) e habilitar S3 Bucket Keys no bucket.
- **C)** Configurar SSE-KMS utilizando uma AWS Managed Key (aws/s3) e solicitar aumento de cota do KMS.
- **D)** Utilizar SSE-C (Server-Side Encryption with Customer-Provided Keys) para que a AWS gerencie a rotação e auditoria da chave.

### Gabarito Comentado: B

- **Por que a Alternativa B está correta?** A <mark style="background-color: #b7f7c4; color: #000000;">Customer Managed Key (CMK)</mark> permite edição autônoma da Key Policy, possibilitando revogar o acesso imediatamente em caso de auditoria. Cada chamada `kms:Decrypt` ou `kms:GenerateDataKey` é logada individualmente no CloudTrail. O uso de <mark style="background-color: #b7f7c4; color: #000000;">S3 Bucket Keys</mark> reduz o volume de requisições ao KMS em ==até 99%==, acomodando 8.000 requisições por segundo sem throttling de cota e com custos de API minimizados.

- **Por que a Alternativa A está incorreta?** Chaves gerenciadas internamente pela AWS (SSE-S3 / AWS Owned Keys) não geram trilhas auditáveis de decifragem no CloudTrail nem suportam edição direta de políticas para revogação granular.

- **Por que a Alternativa C está incorreta?** Chaves gerenciadas pela AWS (aws/s3) não permitem alteração manual de sua Key Policy nem exclusão/revogação pontual pela equipe de segurança.

- **Por que a Alternativa D está incorreta?** No SSE-C, a responsabilidade de manter, catalogar, rotacionar e fornecer as chaves a cada requisição cabe integralmente ao cliente; a AWS não gerencia ou audita o ciclo de vida dessas chaves.

---

## Questão 2

Uma plataforma financeira hospeda sua API pública em um Application Load Balancer (ALB) na frente de um cluster Amazon ECS. Nas últimas semanas, a aplicação sofreu tentativas automatizadas de SQL Injection e picos súbitos de requisições provenientes de botnets que tentam derrubar o endpoint de login. A equipe de arquitetura precisa mitigar tanto os ataques na camada de aplicação quanto ataques volumétricos de DDoS, contando com suporte especializado 24/7 da AWS caso ocorra um ataque DDoS de grande escala. Qual combinação de serviços atende a esses requisitos?

- **A)** Associar o AWS WAF ao ALB (com regras gerenciadas de SQLi e rate-based rules) e assinar o AWS Shield Advanced.
- **B)** Configurar Network ACLs nas sub-redes públicas do ALB para bloquear payloads de SQL Injection e ativar o Amazon GuardDuty.
- **C)** Ativar o AWS Shield Standard no ALB e implantar o Amazon Inspector nas tarefas do Amazon ECS.
- **D)** Configurar Security Groups restritivos no ALB e habilitar o Amazon Macie para monitorar o tráfego de login.

### Gabarito Comentado: A

- **Por que a Alternativa A está correta?** O <mark style="background-color: #b7f7c4; color: #000000;">AWS WAF</mark> inspeciona tráfego na Camada 7, bloqueando padrões maliciosos de SQL Injection através de Managed Rule Groups e aplicando ==rate-based rules== para limitar requisições em rotas críticas como `/login`. O <mark style="background-color: #b7f7c4; color: #000000;">AWS Shield Advanced</mark> oferece cobertura contra DDoS nas camadas 3, 4 e 7, garantindo engajamento 24/7 com o **AWS Shield Response Team (SRT)**.

- **Por que a Alternativa B está incorreta?** Network ACLs operam na Camada 4 e filtram tráfego exclusivamente por endereço IP, porta e protocolo; não conseguem examinar strings ou payloads HTTP. Além disso, o GuardDuty monitora logs de forma passiva e não bloqueia tráfego inline.

- **Por que a Alternativa C está incorreta?** O Shield Standard cobre apenas ataques em L3/L4 e não dá acesso ao time de resposta SRT. O Inspector analisa pacotes instalados e vulnerabilidades em repositórios/código, sem atuar na filtragem de rede.

- **Por que a Alternativa D está incorreta?** Security Groups não inspecionam requisições HTTP na Camada 7. O Amazon Macie destina-se a analisar dados sensíveis em repouso no S3, não monitorando fluxos de autenticação HTTP.

---

# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero)

## Objetivo

Configurar parâmetros seguros no AWS Systems Manager Parameter Store (Standard Tier), validar a obrigatoriedade de transporte criptografado e o uso de S3 Bucket Keys no Amazon S3, e examinar a inteligência de ameaças no Amazon GuardDuty via geração de incidentes simulados, sem incorrer em custos na conta.

## Aviso de Custo Zero (Free Tier / Sem Cobrança)

- **Recursos Gratuitos Utilizados:** SSM Parameter Store (Standard Tier gratuito), Amazon S3 (coberto pelo Free Tier para operações mínimas), S3 Bucket Policies e o recurso nativo de geração de amostras (Sample findings) do GuardDuty durante o período de testes (30 dias).

- **Atenção:** Não provisione chaves gerenciadas pelo cliente (Customer Managed Keys no KMS) nem crie instâncias no AWS Secrets Manager neste laboratório caso queira assegurar custo estritamente nulo. Utilizaremos as chaves gerenciadas da AWS (alias/aws/ssm e alias/aws/s3).

## Passo 1 — Armazenar e Recuperar Segredos com SSM Parameter Store (Standard Tier Gratuito)

- No Console AWS, selecione a região us-east-1 (N. Virginia) e navegue até Systems Manager > Parameter Store > Create parameter.

- Defina os campos da seguinte maneira:

- **Name:** /estudo-saa/prod/db-password

- **Tier:** Selecione explicitamente a opção Standard.

- **Type:** Marque SecureString.

- **KMS key source:** Mantenha My current account e utilize a chave gerenciada gratuita alias/aws/ssm.

- **Value:** Insira SenhaSuperSecreta2027!

- Confirme em Create parameter.

- Inicie uma sessão no AWS CloudShell e valide o comportamento criptográfico por meio dos comandos CLI:

- **Leitura do valor cifrado:** aws ssm get-parameter --name "/estudo-saa/prod/db-password"

- **Leitura com decifragem automática:** aws ssm get-parameter --name "/estudo-saa/prod/db-password" --with-decryption

## Passo 2 — Configurar Criptografia com S3 Bucket Key e Bloqueio de Tráfego HTTP (Sem TLS)

- Navegue até Amazon S3 > Create bucket. Escolha um nome globalmente único (ex.: lab-saa-seguranca-2027-sandbox) na região us-east-1 mantendo o Block Public Access totalmente ativado.

- Na configuração de Default encryption, selecione Server-side encryption with AWS Key Management Service keys (SSE-KMS), aponte para aws/s3 e garanta que o recurso Bucket Key esteja marcado como Enable. Clique em Create bucket.

- Abra o bucket criado, entre na guia Permissions, role até Bucket policy, clique em Edit e cole a política que impõe a rejeição de conexões não cifradas:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::lab-saa-seguranca-2027-sandbox",
        "arn:aws:s3:::lab-saa-seguranca-2027-sandbox/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

- Salve as alterações para garantir que chamadas HTTP convencionais sem envelope TLS sejam sumariamente rejeitadas.

## Passo 3 — Simular Detecção de Ameaças no Amazon GuardDuty (Sample Findings)

- Acesse o serviço Amazon GuardDuty no console AWS em us-east-1. Caso não esteja ativo, clique em Get Started > Enable GuardDuty.

- Acesse a barra de navegação esquerda, clique em Settings, role até a seção Sample findings e acione o botão Generate sample findings.

- No menu lateral, acesse Findings e configure o filtro para severidade High.

- Observe a geração de eventos analíticos correlacionados, como CryptoCurrency:EC2/BitcoinTool.B!DNS e UnauthorizedAccess:IAMUser/MaliciousIPCaller.Custom, notando que a detecção ocorreu puramente pela análise de logs da infraestrutura, sem a instalação de daemons ou agentes na carga de trabalho.

## Passo 4 — Checklist de Limpeza (Cleanup)

- No Amazon GuardDuty, acione Settings > General, role até o final da página e selecione Disable GuardDuty (ou mantenha suspenso).

- No Amazon S3, esvazie eventuais arquivos do bucket de teste, selecione o bucket criado e clique em Delete.

- No Systems Manager > Parameter Store, localize o parâmetro /estudo-saa/prod/db-password, selecione-o e clique em Delete.

---

# 7. Referência para Estudo: Legenda Simplificada dos Serviços e Recursos AWS

| **Serviço / Recurso AWS** | **Definição Direta para o Exame SAA-C03** |
| --- | --- |
| **AWS KMS** | Serviço gerenciado de chaves criptográficas em HSMs FIPS 140-3, com suporte à criptografia de envelope. |
| **Envelope Encryption** | Técnica em que uma Data Key cifra os dados localmente e é armazenada criptografada pela KMS Key. |
| **S3 Bucket Keys** | Chave temporária criada no nível do bucket S3 que reduz em até 99% as chamadas de API e os custos do KMS. |
| **AWS CloudHSM** | Módulo de segurança em hardware dedicado (single-tenant) sob controle do cliente para conformidade estrita. |
| **AWS Secrets Manager** | Cofre seguro de credenciais com rotação programada nativa para RDS, Aurora, Redshift e DocumentDB. |
| **SSM Parameter Store** | Gerenciador hierárquico de configurações e credenciais (SecureString), gratuito no tier Standard. |
| **AWS Certificate Manager (ACM)** | Gerencia e renova automaticamente certificados SSL/TLS públicos gratuitos para ALB, CloudFront e API Gateway. |
| **AWS WAF** | Firewall de aplicação (Camada 7) que bloqueia SQLi, XSS e ataques por repetição via rate-limiting por IP. |
| **AWS Shield (Standard / Advanced)** | Mitigação contra ataques DDoS (L3/L4/L7); versão Advanced oferece apoio 24/7 do time especializado SRT. |
| **Amazon GuardDuty** | Monitoramento de ameaças baseado em ML analisando CloudTrail, VPC Flow Logs e DNS Logs sem agentes. |
| **Amazon Inspector** | Avaliação contínua de vulnerabilidades de software (CVEs) em instâncias EC2, contêineres ECR e funções Lambda. |
| **Amazon Macie** | Classificador automatizado que usa Machine Learning para localizar dados sensíveis (PII) gravados no Amazon S3. |
| **AWS Security Hub** | Hub central que consolida, normaliza e avalia achados de segurança de múltiplos serviços e contas AWS. |

---

# 8. Referências Oficiais da Documentação AWS

- [Guia do Exame AWS Certified Solutions Architect - Associate (SAA-C03)](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [AWS KMS Developer Guide — Conceitos e Envelope Encryption](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)
- [Reduzindo Custos do KMS com Amazon S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html)
- [AWS Secrets Manager — Rotação de Segredos](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)
- [AWS Shield Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)
- [Amazon GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [Amazon Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html)
- [Amazon Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html)
- [AWS Well-Architected Framework — Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)

---

# 9. Apêndice Conceitual

- [Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)](./Apendice%20Conceitual%20-%20Guia%20das%20Camadas%20de%20Rede%20%28Modelo%20OSI%20L1%20a%20L7%29.md)
