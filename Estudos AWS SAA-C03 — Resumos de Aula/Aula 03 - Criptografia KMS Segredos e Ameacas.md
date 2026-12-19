# Aula 03 — Criptografia, Gestão de Segredos e Detecção Contínua de Ameaças na AWS

Domínio 1: Arquiteturas Seguras (30% do exame) | Semana 2 de 12 | Preparação para Fev/Mar 2027


# 1. Visão Arquitetural e Conceitos Fundamentais


## Proteção de Dados em Repouso e em Trânsito

- AWS Key Management Service (KMS): Serviço gerenciado para criação e controle operacional de chaves criptográficas (KMS Keys), respaldado por Hardware Security Modules (HSMs) validados pelo padrão FIPS 140-3.

- Envelope Encryption (Criptografia de Envelope): Como o KMS possui um limite arquitetural de 4 KB para cifrar ou decifrar dados diretamente via API (kms:Encrypt), serviços de armazenamento como Amazon S3, EBS e RDS adotam a criptografia de envelope. Nesse modelo, o KMS gera uma Data Key única por objeto ou volume. Os dados são cifrados localmente pelo próprio serviço cliente utilizando a chave de dados em texto claro (Plaintext Data Key). A Plaintext Data Key é descartada da memória imediatamente após a operação, e a Encrypted Data Key (cifrada pela KMS Key) é persistida junto aos metadados do recurso.

- AWS Owned Keys: Chaves mantidas internamente pela infraestrutura da AWS e utilizadas como padrão (ex.: SSE-S3 padrão). Não existem dentro da conta do cliente, não acarretam custo adicional e não emitem eventos rastreáveis de chave no AWS CloudTrail.

- AWS Managed Keys (aws/s3, aws/ebs, aws/rds): Criadas automaticamente pela AWS na conta do cliente na primeira utilização de um serviço com KMS. Incluem rotação criptográfica automática anual gerenciada pela AWS. Os clientes não podem modificar a Key Policy nem excluí-las.

- Customer Managed Keys (CMKs): Criadas, parametrizadas e administradas diretamente pelo cliente ($1,00/mês por chave + chamadas de API). Oferecem controle granular sobre a Key Policy (obrigatória para delegação de acesso), suportam compartilhamento cross-account, agendamento de exclusão (7 a 30 dias) e opção de rotação automática de material de chave.

- KMS Multi-Region Keys: Chaves criptográficas primárias e réplicas distribuídas geograficamente que compartilham o mesmo Key ID e material criptográfico. Permitem decifrar backups, réplicas do S3 (CRR) ou tabelas globais do DynamoDB na região secundária sem necessidade de re-criptografia completa.

- AWS CloudHSM: Dispositivo de hardware de segurança single-tenant e dedicado, provisionado na VPC do cliente. Indicado quando legislações ou normas regulatórias exigem controle físico e contratual exclusivo do hardware criptográfico (FIPS 140-3 Level 3) ou quando se empregam cadeias de PKI customizadas incompatíveis com as APIs do KMS.

- AWS Certificate Manager (ACM): Provisiona, valida e renova automaticamente certificados SSL/TLS públicos gratuitos para pontos de terminação integrados (Application Load Balancer, Amazon CloudFront e Amazon API Gateway). Certificados públicos do ACM são vinculados à camada de infraestrutura e não permitem a exportação de chaves privadas para instalação manual em instâncias EC2.


## Gestão de Segredos e Parâmetros

| Critério de Comparação | AWS Secrets Manager | AWS Systems Manager Parameter Store |
| --- | --- | --- |
| Finalidade Principal | Credenciais dinâmicas e de alto impacto (senhas de banco de dados, chaves de API, credenciais OAuth). | Parâmetros de configuração de aplicações, strings de conexão e segredos operacionais (SecureString). |
| Rotação Automática Nativa | Nativa e automatizada via AWS Lambda gerenciada, com suporte nativo para RDS, Aurora, Redshift e DocumentDB. | Não nativa. Exige implementação, agendamento e manutenção manual de funções Lambda customizadas. |
| Replicação Multi-Região | Suporte nativo à replicação de segredos entre regiões da AWS com sincronização de chaves e versionamento. | Não nativa. Demanda pipelines ou automações externas (scripts/EventBridge) para manter réplicas. |
| Modelo de Custos | $0,40 por segredo/mês + $0,05 a cada 10.000 chamadas de API. | Tier Standard: Gratuito (até 10.000 parâmetros de 4 KB). Tier Advanced: $0,05 por parâmetro/mês (até 8 KB). |


## Segurança de Perímetro e Detecção Contínua de Ameaças

- AWS WAF (Web Application Firewall): Dispositivo de filtragem de tráfego que atua na Camada 7 (HTTP/HTTPS), inspecionando cabeçalhos, URIs, cookies e payloads em CloudFront, ALB, API Gateway e AppSync. Implementa proteção contra injeções SQL (SQLi), Cross-Site Scripting (XSS), regras geográficas e limitação de taxa por IP (rate-based rules).

- AWS Shield: Sistema de mitigação distribuída contra negação de serviço (DDoS). A versão Shield Standard é ativada nativamente sem custos em todas as bordas AWS para ataques de L3 e L4. A assinatura Shield Advanced ($3.000/mês) cobre ataques em L3, L4 e L7, oferece suporte 24/7 do AWS Shield Response Team (SRT) e fornece proteção contra custos de escalabilidade reativa (Cost Protection).

- Amazon GuardDuty: Motor de inteligência de ameaças com Machine Learning que consome diretamente fluxos de metadados da AWS (CloudTrail Events, VPC Flow Logs, DNS Query Logs, EKS Audit Logs e S3 Data Events) de modo passivo, operando sem a necessidade de agentes no sistema operacional.

- Amazon Inspector: Mecanismo contínuo e contextual de varredura de vulnerabilidades de software (Common Vulnerabilities and Exposures — CVEs) e exposição de rede, avaliando instâncias Amazon EC2, imagens no repositório Amazon ECR e código/dependências em funções AWS Lambda.

- Amazon Macie: Solução especializada que emprega algoritmos de aprendizado de máquina e correspondência de padrões regex para inventariar, classificar e sinalizar exposição indevida de dados sensíveis ou informações de identificação pessoal (PII) gravadas no Amazon S3.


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

- Requisição de Chave de Dados: O Amazon S3 recebe uma solicitação de escrita (PUT Object) configurada para SSE-KMS e efetua uma chamada de API kms:GenerateDataKey direcionada à Customer Managed Key (CMK) designada.

- Resposta Criptográfica do KMS: O KMS gera um par de chaves: a Plaintext Data Key (chave simétrica de 256 bits descriptografada) e a Encrypted Data Key (cifrada internamente pela CMK). Ambos os valores retornam ao S3 via canal seguro.

- Cifragem Local e Descarte em Memória: O motor de armazenamento do S3 criptografa o payload do objeto utilizando a Plaintext Data Key em memória volátil. Imediatamente após a conclusão do bloco de escrita, a chave em texto claro é purgada da memória.

- Persistência de Metadados: O objeto criptografado é gravado em disco no storage node junto com a Encrypted Data Key anexada aos seus metadados de sistema.

- Otimização com S3 Bucket Keys: Sem Bucket Keys, cada PUT/GET invoca o endpoint do KMS, podendo acarretar custos elevados e gargalos de cota de API. Com a S3 Bucket Key ativada, o S3 negocia uma chave temporária no nível do bucket (Bucket Key). A partir dela, deriva Data Keys locais para assinar as requisições de curto prazo, reduzindo o volume de chamadas à API do KMS em até 99%.


## Fluxo 2 — Arquitetura de Defesa em Profundidade (Perímetro L7 + Detecção Passiva)

```mermaid
flowchart LR
    I[Internet] --> WAF[AWS WAF]
    WAF --> CF[CloudFront / ALB]
    CF --> APP[Aplicação]
    APP --> KMS[AWS KMS]
    APP --> SM[Secrets Manager / Parameter Store]
    APP --> CW[CloudTrail / CloudWatch]
    CW --> GD[GuardDuty]
    GD --> E[EventBridge / SNS]
    GD --> MACIE[Macie - dados sensíveis no S3]
```

- Camada de Borda e Perímetro (L7): O tráfego de entrada da internet atinge o Amazon CloudFront ou o Application Load Balancer (ALB). O endpoint expõe um certificado TLS provisionado e renovado pelo AWS Certificate Manager (ACM). O AWS Shield Advanced protege o ponto de terminação contra cheias volumétricas e ataques distribuídos, enquanto o AWS WAF valida regras anti-SQLi, XSS e limita taxas de requisição por IP de origem.

- Camada de Aplicação e Isolamento de Credenciais: As requisições aprovadas pelo WAF são roteadas para instâncias EC2 ou contêineres ECS residentes em sub-redes privadas sem IP público. Para conectar ao banco Amazon RDS, a aplicação solicita a senha atualizada ao AWS Secrets Manager via AWS PrivateLink (Interface VPC Endpoint), beneficiando-se da rotação automática de 30 dias sem interrupção de conectividade.

- Detecção Contínua e Agregação de Segurança: Em segundo plano, e sem interceptar o caminho crítico de execução:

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


# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| Cenário / Requisito | Solução Ideal Arquitetada | Distratores Descartados | Justificativa Técnica do Trade-off |
| --- | --- | --- | --- |
| Rotacionar automaticamente a senha do RDS a cada 30 dias sem indisponibilidade | AWS Secrets Manager | SSM Parameter Store ou scripts cron em EC2 | Secrets Manager possui integração nativa com o Amazon RDS e orquestra Lambdas gerenciadas para trocar senhas e atualizar credenciais em duas etapas, eliminando sessões interrompidas. |
| Armazenar 5.000 variáveis de configuração com segurança criptografada e menor custo | SSM Parameter Store (Standard Tier) | AWS Secrets Manager | Parameter Store Standard não cobra pelo armazenamento de parâmetros nem por leituras de API padrão. O Secrets Manager geraria um custo fixo de $2.000/mês apenas pela retenção dos 5.000 segredos. |
| Auditar individualmente o uso de chaves do S3 no CloudTrail e permitir cross-account | KMS Customer Managed Key (CMK) | AWS Managed Key (aws/s3) ou SSE-S3 | AWS Managed Keys não suportam modificação de Key Policy nem acesso cross-account. O SSE-S3 não gera trilha de auditoria específica de decifragem de chave no CloudTrail. |
| Identificar automaticamente arquivos com números de cartão de crédito e PII no S3 | Amazon Macie | Amazon GuardDuty ou Amazon Inspector | O Macie analisa e classifica o conteúdo semântico dentro de objetos do S3. O GuardDuty inspeciona metadados de telemetria de rede/APIs, e o Inspector analisa sistemas operacionais e imagens de contêineres. |
| Bloquear ataques de SQL Injection e limitar taxa a 100 req/min por IP em ALB | AWS WAF associado ao ALB | Security Groups ou Network ACLs | Security Groups e NACLs inspecionam pacotes estritamente nas Camadas 3 e 4 (IP/porta), sendo incapazes de decodificar cabeçalhos HTTP ou interpretar strings de SQL em corpos de requisições. |
| Detectar mineração de criptomoedas ou credenciais comprometidas sem agentes | Amazon GuardDuty | Amazon Inspector ou agentes de terceiros | GuardDuty processa telemetria no plano de controle da AWS (CloudTrail, VPC Flow Logs, DNS), identificando padrões anômalos de chamada de API e conexões C2 sem consumo de recursos da máquina. |


# 4. Boas Práticas nos 4 Pilares do Exame


## Segurança

- Obrigatoriedade de Criptografia em Trânsito (TLS 1.2+): Implementar Bucket Policies no Amazon S3 que contenham uma instrução com efeito Deny vinculada à condição de contexto "aws:SecureTransport": "false". Essa regra bloqueia qualquer tráfego HTTP em texto claro.

- Isolamento de Políticas em Customer Managed Keys: A concessão de acesso via IAM a recursos criptografados com CMK exige que a Key Policy da própria chave permita expressamente a conta ou a entidade IAM envolvida. Sem essa delegação na raiz da chave, permissões anexadas apenas ao usuário IAM são inoperantes.

- Centralização de Eventos no Security Hub: Em ecossistemas AWS Organizations, designar uma conta de auditoria dedicada como administradora de segurança, consolidando eventos do GuardDuty, Inspector e Macie via Security Hub para resposta unificada a incidentes.


## Resiliência

- Continuidade de Negócios com KMS Multi-Region Keys: Utilizar chaves multi-regionais em bases com replicação geográfica (DynamoDB Global Tables, Aurora Global Databases ou S3 CRR). Isso elimina a dependência de chamadas criptográficas transcontinentais e assegura decifragem local imediata em caso de failover.

- Replicação Automatizada de Segredos: Configurar o AWS Secrets Manager para manter réplicas sincronizadas de credenciais na região secundária de Disaster Recovery, garantindo que aplicações promovidas iniciem conexão de banco sem intervenção humana.


## Performance

- Mitigação de Throttling com S3 Bucket Keys: Ativar Bucket Keys em buckets submetidos a tráfego massivo. Isso delega ao S3 a criação de chaves locais temporárias e preserva as quotas por segundo da API do KMS (kms:GenerateDataKey e kms:Decrypt).

- Cache de Segredos no AWS Lambda: Inicializar clientes de leitura de segredos (Secrets Manager ou Parameter Store) no escopo de inicialização estático (fora da função handler). O valor recuperado permanece no cache da memória da execução aquecida (warm environment), poupando latência e chamadas remotas de rede.


## Otimização de Custos

- Economia Escalar com Bucket Keys: A redução de até 99% no volume de requisições enviadas ao KMS ao utilizar S3 Bucket Keys impacta diretamente na fatura mensal de processamento criptográfico de workloads intensivos em S3.

- Estratégia de Tiering de Credenciais: Reservar o AWS Secrets Manager exclusivamente para parâmetros que necessitem de automação de ciclo de vida e rotação gerenciada de credenciais. Credenciais estáticas e configurações operacionais devem residir no SSM Parameter Store Standard para custo zero de armazenamento.

- Delimitação de Escopo no Amazon Macie: Restringir tarefas programadas e escaneamento contínuo do Macie a buckets estruturados que recebem uploads externos ou dados de clientes, excluindo buckets de logs técnicos ou ativos estáticos para evitar tarifas por gigabyte processado.


# 5. Questões Comentadas no Estilo SAA-C03


## Questão 1

Uma empresa de saúde armazena exames médicos em um bucket Amazon S3 e precisa garantir que todos os arquivos sejam criptografados em repouso. A equipe de auditoria exige que todas as operações de leitura da chave criptográfica sejam registradas no AWS CloudTrail e que o acesso à chave possa ser revogado imediatamente pelos administradores de segurança sem alterar as permissões do bucket S3. Além disso, o bucket recebe cerca de 8.000 requisições por segundo, e a solução deve minimizar custos e evitar limites de taxa (throttling). Qual configuração atende a esses requisitos?

- A) Configurar criptografia padrão do S3 com SSE-S3 e habilitar o S3 Versioning.

- B) Configurar SSE-KMS utilizando uma Customer Managed Key (CMK) e habilitar S3 Bucket Keys no bucket.

- C) Configurar SSE-KMS utilizando uma AWS Managed Key (aws/s3) e solicitar aumento de cota do KMS.

- D) Utilizar SSE-C (Server-Side Encryption with Customer-Provided Keys) para que a AWS gerencie a rotação e auditoria da chave.

Gabarito Oficial: B

Análise Detalhada dos Distratores:

- Por que a Alternativa B está correta? A Customer Managed Key (CMK) permite edição autônoma da Key Policy, possibilitando revogar o acesso imediatamente em caso de auditoria. Cada chamada kms:Decrypt ou kms:GenerateDataKey é logada individualmente no CloudTrail. O uso de S3 Bucket Keys reduz o volume de requisições direcionadas ao endpoint do KMS em até 99%, acomodando 8.000 requisições por segundo sem throttling de cota e com custos de API minimizados.

- Por que a Alternativa A está incorreta? Chaves gerenciadas internamente pela AWS (SSE-S3 / AWS Owned Keys) não geram trilhas auditáveis de decifragem no CloudTrail nem suportam edição direta de políticas para revogação granular.

- Por que a Alternativa C está incorreta? Chaves gerenciadas pela AWS (aws/s3) não permitem alteração manual de sua Key Policy nem exclusão/revogação pontual pela equipe de segurança.

- Por que a Alternativa D está incorreta? No SSE-C, a responsabilidade de manter, catalogar, rotacionar e fornecer as chaves a cada requisição cabe integralmente ao cliente; a AWS não gerencia ou audita o ciclo de vida dessas chaves.


## Questão 2

Uma plataforma financeira hospeda sua API pública em um Application Load Balancer (ALB) na frente de um cluster Amazon ECS. Nas últimas semanas, a aplicação sofreu tentativas automatizadas de SQL Injection e picos súbitos de requisições provenientes de botnets que tentam derrubar o endpoint de login. A equipe de arquitetura precisa mitigar tanto os ataques na camada de aplicação quanto ataques volumétricos de DDoS, contando com suporte especializado 24/7 da AWS caso ocorra um ataque DDoS de grande escala. Qual combinação de serviços atende a esses requisitos?

- A) Associar o AWS WAF ao ALB (com regras gerenciadas de SQLi e rate-based rules) e assinar o AWS Shield Advanced.

- B) Configurar Network ACLs nas sub-redes públicas do ALB para bloquear payloads de SQL Injection e ativar o Amazon GuardDuty.

- C) Ativar o AWS Shield Standard no ALB e implantar o Amazon Inspector nas tarefas do Amazon ECS.

- D) Configurar Security Groups restritivos no ALB e habilitar o Amazon Macie para monitorar o tráfego de login.

Gabarito Oficial: A

Análise Detalhada dos Distratores:

- Por que a Alternativa A está correta? O AWS WAF inspeciona tráfego na Camada 7, bloqueando padrões maliciosos de SQL Injection através de Managed Rule Groups e aplicando rate-based rules para limitar requisições em rotas críticas como /login. O AWS Shield Advanced oferece cobertura abrangente contra ataques DDoS nas camadas 3, 4 e 7, garantindo engajamento direto 24/7 com o AWS Shield Response Team (SRT).

- Por que a Alternativa B está incorreta? Network ACLs operam na Camada 4 e filtram tráfego exclusivamente por endereço IP, porta e protocolo; não conseguem examinar strings ou payloads HTTP. Além disso, o GuardDuty monitora logs de forma passiva e não bloqueia tráfego inline.

- Por que a Alternativa C está incorreta? O Shield Standard cobre apenas ataques em L3/L4 e não dá acesso ao time de resposta SRT. O Inspector analisa pacotes instalados e vulnerabilidades em repositórios/código, sem atuar na filtragem de rede.

- Por que a Alternativa D está incorreta? Security Groups não inspecionam requisições HTTP na Camada 7. O Amazon Macie destina-se a analisar dados sensíveis em repouso no S3, não monitorando fluxos de autenticação HTTP.


# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero)


## Objetivo

Configurar parâmetros seguros no AWS Systems Manager Parameter Store (Standard Tier), validar a obrigatoriedade de transporte criptografado e o uso de S3 Bucket Keys no Amazon S3, e examinar a inteligência de ameaças no Amazon GuardDuty via geração de incidentes simulados, sem incorrer em custos na conta.


## Aviso de Custo Zero (Free Tier / Sem Cobrança)

- Recursos Gratuitos Utilizados: SSM Parameter Store (Standard Tier gratuito), Amazon S3 (coberto pelo Free Tier para operações mínimas), S3 Bucket Policies e o recurso nativo de geração de amostras (Sample findings) do GuardDuty durante o período de testes (30 dias).

- Atenção: Não provisione chaves gerenciadas pelo cliente (Customer Managed Keys no KMS) nem crie instâncias no AWS Secrets Manager neste laboratório caso queira assegurar custo estritamente nulo. Utilizaremos as chaves gerenciadas da AWS (alias/aws/ssm e alias/aws/s3).


## Passo 1 — Armazenar e Recuperar Segredos com SSM Parameter Store (Standard Tier Gratuito)

- No Console AWS, selecione a região us-east-1 (N. Virginia) e navegue até Systems Manager > Parameter Store > Create parameter.

- Defina os campos da seguinte maneira:

- Name: /estudo-saa/prod/db-password

- Tier: Selecione explicitamente a opção Standard.

- Type: Marque SecureString.

- KMS key source: Mantenha My current account e utilize a chave gerenciada gratuita alias/aws/ssm.

- Value: Insira SenhaSuperSecreta2027!

- Confirme em Create parameter.

- Inicie uma sessão no AWS CloudShell e valide o comportamento criptográfico por meio dos comandos CLI:

- Leitura do valor cifrado: aws ssm get-parameter --name "/estudo-saa/prod/db-password"

- Leitura com decifragem automática: aws ssm get-parameter --name "/estudo-saa/prod/db-password" --with-decryption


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


# 7. Referência para Estudo: Legenda Simplificada dos Serviços e Recursos AWS

| Serviço / Recurso AWS | Definição Direta para o Exame SAA-C03 |
| --- | --- |
| AWS KMS | Serviço gerenciado de chaves criptográficas em HSMs FIPS 140-3, com suporte à criptografia de envelope. |
| Envelope Encryption | Técnica em que uma Data Key cifra os dados localmente e é armazenada criptografada pela KMS Key. |
| S3 Bucket Keys | Chave temporária criada no nível do bucket S3 que reduz em até 99% as chamadas de API e os custos do KMS. |
| AWS CloudHSM | Módulo de segurança em hardware dedicado (single-tenant) sob controle do cliente para conformidade estrita. |
| AWS Secrets Manager | Cofre seguro de credenciais com rotação programada nativa para RDS, Aurora, Redshift e DocumentDB. |
| SSM Parameter Store | Gerenciador hierárquico de configurações e credenciais (SecureString), gratuito no tier Standard. |
| AWS Certificate Manager (ACM) | Gerencia e renova automaticamente certificados SSL/TLS públicos gratuitos para ALB, CloudFront e API Gateway. |
| AWS WAF | Firewall de aplicação (Camada 7) que bloqueia SQLi, XSS e ataques por repetição via rate-limiting por IP. |
| AWS Shield (Standard / Advanced) | Mitigação contra ataques DDoS (L3/L4/L7); versão Advanced oferece apoio 24/7 do time especializado SRT. |
| Amazon GuardDuty | Monitoramento de ameaças baseado em ML analisando CloudTrail, VPC Flow Logs e DNS Logs sem agentes. |
| Amazon Inspector | Avaliação contínua de vulnerabilidades de software (CVEs) em instâncias EC2, contêineres ECR e funções Lambda. |
| Amazon Macie | Classificador automatizado que usa Machine Learning para localizar dados sensíveis (PII) gravados no Amazon S3. |
| AWS Security Hub | Hub central que consolida, normaliza e avalia achados de segurança de múltiplos serviços e contas AWS. |


# 8. Referências Oficiais da Documentação AWS (Estudo Aprofundado)

- Guia do Exame AWS Certified Solutions Architect - Associate (SAA-C03)

- Documentação do AWS Key Management Service (KMS) — Conceitos e Envelope Encryption

- Reduzindo Custos do KMS com Amazon S3 Bucket Keys

- Documentação do AWS Secrets Manager — Rotação de Segredos

- AWS Systems Manager Parameter Store — Comparativo e Hierarquia

- Documentação do AWS WAF e AWS Shield

- Documentação do Amazon GuardDuty, Amazon Inspector e Amazon Macie

- AWS Well-Architected Framework — Security Pillar (Data Protection & Detection)


# 9. Apêndice Conceitual: Guia das Camadas de Rede (Modelo OSI e Arquitetura AWS)

Compreender o Modelo de Interconexão de Sistemas Abertos (OSI) de sete camadas é indispensável para responder com precisão às questões de arquitetura de rede e segurança no exame SAA-C03. A prova frequentemente testa a capacidade do arquiteto de selecionar o serviço de filtragem ou balanceamento correto com base na camada em que o tráfego atua.

| Camada | Nome | O que enxerga / Unidade (PDU) | Protocolos e Padrões | Serviços AWS Correspondentes |
| --- | --- | --- | --- | --- |
| L7 | Aplicação | Dados da requisição, métodos HTTP, URIs, cabeçalhos, cookies e payloads (Dados). | HTTP, HTTPS, WebSockets, gRPC, DNS, SSH, FTP, SMTP. | Application Load Balancer (ALB), AWS WAF, Amazon CloudFront, AWS AppSync, API Gateway. |
| L6 | Apresentação | Formatação de dados, serialização, compressão e criptografia (Dados). | SSL/TLS, JSON, XML, JPEG, GZIP. | AWS Certificate Manager (ACM - terminação TLS), ALB, CloudFront. |
| L5 | Sessão | Abertura, sincronização e encerramento de conexões lógicas (Dados). | NetBIOS, RPC, controle de sessões TCP/TLS. | Gerenciamento de conexões gerenciado internamente pela AWS (ex.: ALB/API GW session handling). |
| L4 | Transporte | Portas lógicas de origem/destino e confiabilidade de transmissão (Segmentos / Datagramas). | TCP, UDP. | Network Load Balancer (NLB), Security Groups, Network ACLs, AWS Shield Standard (L4). |
| L3 | Rede | Roteamento de pacotes por endereçamento IP de origem e destino (Pacotes). | IPv4, IPv6, ICMP, IPsec, BGP. | VPC Route Tables, Internet Gateways, NAT Gateways, Transit Gateway, AWS Shield Standard (L3). |
| L2 | Enlace de Dados | Endereçamento físico (MAC) e segmentação local de enlaces de dados (Quadros / Frames). | Ethernet, ARP, VLANs (802.1Q). | Elastic Network Interface (ENI), sub-redes VPC (isolamento L2 subjacente), VLANs no AWS Direct Connect. |
| L1 | Física | Transmissão pura de bits elétricos, ópticos ou eletromagnéticos (Bits). | Cabos coaxiais, fibra óptica, conectores RJ-45. | Cross-connects físicos do AWS Direct Connect, hardware de datacenters e cabos submarinos da AWS. |


## Como Interpretar as Camadas no Estudo e na Prova SAA-C03 (Visão Prática por Grupo)

- Camadas L1 e L2 (Física e Enlace): Totalmente abstraídas na maior parte das arquiteturas de nuvem sob o Modelo de Responsabilidade Compartilhada. A única interação explícita do arquiteto no exame ocorre ao configurar conexões dedicadas do AWS Direct Connect, onde são especificados cross-connects de fibra monomodo de 1 Gbps/10 Gbps/100 Gbps (L1) e associação de Virtual Interfaces (VIFs) com tags VLAN 802.1Q (L2).

- Camada L3 (Rede): Trata exclusivamente do roteamento de pacotes IP. As VPC Route Tables, Transit Gateways e Virtual Private Gateways trabalham estritamente nessa camada, avaliando blocos CIDR de origem e destino sem considerar o protocolo ou porta em utilização. O AWS Shield Standard atua aqui mitigando reflexões volumétricas e cheias baseadas em ICMP.

- Camada L4 (Transporte): Avalia a camada de transporte com base em portas (ex.: 80, 443, 3306) e protocolos (TCP/UDP). O Network Load Balancer (NLB) atua nesta camada, roteando conexões TCP/UDP com latência na casa de microssegundos sem decifrar o tráfego. Regras de Security Groups (stateful) e Network ACLs (stateless) bloqueiam ou liberam portas específicas aqui, mas são incapazes de analisar conteúdos ou payloads da mensagem.

- Camadas L5, L6 e L7 (Sessão, Apresentação e Aplicação): Frequentemente tratadas de forma unificada no exame como a "Camada da Aplicação". Dispositivos como o Application Load Balancer (ALB) e o AWS WAF terminam conexões TLS (L6) e examinam cabeçalhos HTTP, parâmetros de consulta, injeções maliciosas e cookies de sessão (L7). Se a questão do exame exigir bloqueio de URLs suspeitas, filtragem por cabeçalhos ou mitigação de injeção SQL/XSS, a solução invariavelmente envolverá componentes L7 (WAF e ALB).
