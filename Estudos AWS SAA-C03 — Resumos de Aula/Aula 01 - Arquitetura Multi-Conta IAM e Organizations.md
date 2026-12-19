# Aula 01 — Arquitetura Multi-Conta, IAM Avançado e Governança com AWS Organizations e SCPs

Domínio 1: Arquiteturas Seguras (30% do exame) | Semana 1 de 12 | Preparação para Fev/Mar 2027


# 1. Visão Arquitetural e Diagrama de Hierarquia Multi-Conta

A separação de cargas de trabalho em múltiplas contas AWS é a principal barreira de isolamento arquitetural para segurança, blast radius e conformidade recomendada no AWS Well-Architected Framework.


## Conceitos Fundamentais de Governança

- AWS Organizations: Serviço central que consolida múltiplas contas sob uma raiz comum (Root), permitindo agrupamento em Unidades Organizacionais (OUs) e faturamento consolidado (Consolidated Billing).

- Consolidated Billing: Consolidação contábil de encargos com agregação automática de faixas de desconto por volume e compartilhamento de compromissos de capacidade (Savings Plans e instâncias reservadas).

- Service Control Policies (SCPs): Guardrails organizacionais que atuam como filtros centrais de permissão máxima (guardrails).

- Regra de Interseção: As SCPs delimitam o escopo permissivo máximo para as contas abrangidas. Elas nunca concedem acesso por si sós; uma ação precisa de permissão explícita na política IAM local e não pode ser barrada pela SCP.

- Raiz de Contas-Membro vs. Management Account: A SCP sobrepõe inclusive o usuário root de contas-membro. Entretanto, a Management Account é totalmente isenta de SCPs e não pode ser restringida por elas.

- Service-Linked Roles (SLRs): Chamadas efetuadas internamente por SLRs para orquestração de serviços AWS são imunes a bloqueios acidentais de SCPs.

- AWS IAM Identity Center (sucessor do AWS SSO): Provedor de acesso federado que se integra a IdPs externos (ex.: Okta, Microsoft Entra ID) e utiliza Permission Sets provisionados dinamicamente via credenciais temporárias do AWS STS.

- IAM Permission Boundaries: Limites máximos de privilégio atribuídos a entidades IAM (usuários/roles) para permitir a delegação segura de administração sem permitir escalonamento de privilégios (privilege escalation).


## Árvore Estrutural do AWS Organizations

```mermaid
flowchart TD
    A[Management Account] -->|Organiza| R[Root]
    R --> O1[OU Produção]
    R --> O2[OU Desenvolvimento]
    R --> O3[OU Segurança]
    R --> O4[OU Infraestrutura]
    O1 --> C1[Contas de carga de trabalho]
    O2 --> C2[Contas de desenvolvimento]
    O3 --> C3[Log Archive]
    O3 --> C4[Security Tooling]
```


# 2. Fluxograma de Avaliação de Políticas IAM (Same-Account vs. Cross-Account)

A resolução de autorização em tempo de execução no AWS IAM segue um determinismo estrito baseado em barreiras de segurança sucessivas.


## Fluxo de Tomada de Decisão Passo a Passo

```mermaid
flowchart TD
    A[Solicitação de ação AWS] --> B{Identity Policy permite?}
    B -- Não --> D[Negado]
    B -- Sim --> C{SCP permite?}
    C -- Não --> D
    C -- Sim --> E{Resource/Permission Boundary permite?}
    E -- Não --> D
    E -- Sim --> F{Explicit Deny existe em alguma camada?}
    F -- Sim --> D
    F -- Não --> G[Acesso permitido]
```


## RBAC (Role-Based Access Control) vs. ABAC (Attribute-Based Access Control)

| Critério | RBAC (Role-Based Access Control) | ABAC (Attribute-Based Access Control) |
| --- | --- | --- |
| Definição | Permissões atreladas a papéis estáticos e grupos de trabalho. | Permissões calculadas em tempo de execução com base em tags/atributos. |
| Chaves de Condição | aws:PrincipalArn, iam:PassedToService | aws:PrincipalTag/${TagKey}, aws:ResourceTag/${TagKey} |
| Complexidade em Escala | Crescimento linear ou exponencial de IAM Roles e políticas à medida que novas equipes surgem. | Altamente escalável: uma única política cobre novos times via atribuição de tags. |
| Flexibilidade | Rígida; alterações exigem atualização de políticas IAM individuais. | Dinâmica; novos recursos etiquetados herdam permissões imediatamente. |
| Caso Típico no Exame | Ambientes corporativos tradicionais com responsabilidades estáticas. | Ambientes com desenvolvedores divididos por projetos, centros de custo ou ambientes (env=prod). |


# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| Cenário / Requisito | Solução Arquitetural Ideal | Distratores Comuns Descartados | Justificativa Técnica do Trade-off |
| --- | --- | --- | --- |
| Impedir globalmente que contas-membro desativem o AWS CloudTrail ou usem regiões não autorizadas. | Service Control Policy (SCP) anexada à Root ou OUs específicas. | IAM Policies locais; AWS Config com Auto-Remediation; Security Groups. | SCPs impedem a execução da chamada de API na origem, inclusive para usuários root. O Config apenas remedia após a ação já ter ocorrido. |
| Permitir que desenvolvedores seniores criem IAM Roles sem que consigam elevar privilégios de administrador. | IAM Permission Boundary exigido condicionalmente via iam:PermissionsBoundary. | Negar acesso total ao console IAM; SCP bloqueando o serviço IAM; Deny policies ad-hoc. | Permission Boundaries definem o teto operacional da role criada. Se a role tentar executar uma ação fora do boundary, a chamada é negada. |
| Login unificado com federação corporativa SAML 2.0 / OIDC para centenas de contas AWS. | AWS IAM Identity Center centralizado na Management/Delegated Account. | IAM Users individuais em cada conta; Criação de AssumeRole scripts manuais via CLI. | Identity Center abstrai Permission Sets e credenciais temporárias do STS, evitando o anti-pattern de credenciais de longa duração. |
| Compartilhamento de sub-redes VPC, Transit Gateways ou licenças de software entre contas sem duplicação. | AWS Resource Access Manager (RAM). | VPC Peering complexo ponto a ponto; Implantação de infraestrutura duplicada por conta. | AWS RAM permite que recursos sejam compartilhados nativamente entre contas da Organization sem custos operacionais de duplicação. |
| Implementação rápida de ambiente multi-conta em conformidade com baseline governado da AWS. | AWS Control Tower (orquestrando SCPs, AWS Organizations, Config e CloudTrail). | Scripting manual via CloudFormation/Terraform a partir do zero na Management Account. | Control Tower automatiza Account Factory e Guardrails preventivos e detectivos com manutenção contínua suportada pela AWS. |
| Roteamento de tráfego IP estrito entre centenas de VPCs e redes On-Premises em topologia Hub-and-Spoke. | AWS Transit Gateway compartilhado via AWS RAM com peering entre regiões. | Amazon API Gateway; Malha completa de VPC Peering; Bastion hosts EC2 manuais. | API Gateway lida exclusivamente com tráfego HTTP/REST na camada de aplicação (L7), não atendendo roteamento de pacotes na camada de rede (L3/L4). |


# 4. Boas Práticas nos 4 Pilares do Exame


## Segurança

- MFA Obrigatório no Root: Habilitar autenticação multifatorial baseada em hardware (FIDO2) na Management Account e guardar credenciais de emergência sob custódia física (break-glass).

- Eliminação de Credenciais de Longa Duração: Banir Access Keys para usuários humanos; adoção irrestrita de federação via IAM Identity Center e atribuição de IAM Roles para instâncias EC2 e AWS Lambda.

- IAM Access Analyzer: Configuração contínua na Organization para detectar compartilhamentos não intencionais de buckets S3, filas SQS e KMS Keys com identidades externas à organização.


## Resiliência

- Isolamento de Service Quotas: O uso de contas separadas por aplicação fragmenta os limites da API (ex.: chamadas EC2 DescribeInstances) e limites de recursos (ex.: 5 VPCs por região), impedindo que um ambiente de Sandbox esgote a cota de Produção.

- Log Archive Imutável: Direcionamento de logs de auditoria (CloudTrail, VPC Flow Logs) para uma conta dedicada de Log Archive com S3 Object Lock em modo Compliance e políticas restritivas impedindo a exclusão acidental ou intencional de registros.


## Performance

- ABAC para Escalabilidade: Uso extensivo de políticas de autorização baseadas em atributos (aws:PrincipalTag/Department = aws:ResourceTag/Department). Isso elimina o overhead de provisionamento frequente de novas roles e revisões complexas de permissões à medida que a infraestrutura se expande.


## Otimização de Custos

- Serviços de Governança Gratuitos: AWS Organizations, SCPs, IAM Identity Center e AWS RAM não cobram pelo plano de controle de governança. O custo incide apenas sobre os recursos compartilhados ou tráfego gerado (ex.: processamento de dados no Transit Gateway).

- Consolidated Billing e Agregação de Descontos: Agrupamento de consumo de dados sob a mesma fatura para alcançar patamares mais baratos de transferência de dados e armazenamento S3, além de unificar a cobertura de Savings Plans para todas as contas.


# 5. Questões Comentadas no Estilo SAA-C03


## Questão 1

Uma empresa de software em hipercrescimento precisa permitir que os engenheiros líderes de equipe criem e gerenciem novas IAM Roles para suas aplicações em execução no Amazon EKS e AWS Lambda. No entanto, a equipe de segurança da informação determinou estritamente que nenhuma role criada pelos engenheiros pode acessar serviços de auditoria e conformidade, especificamente o AWS CloudTrail e o Amazon S3, independentemente das políticas anexadas pelos engenheiros. Qual solução atende aos requisitos de segurança minimizando o overhead operacional?

- A) Anexar uma Service Control Policy (SCP) na OU de desenvolvimento com ação Deny explícita para as APIs do AWS CloudTrail e Amazon S3 para qualquer entidade IAM.

- B) Criar uma IAM Permission Boundary que permita as ações necessárias das aplicações, mas omita intencionalmente o CloudTrail e o S3. Anexar uma política aos engenheiros condicionando a chamada iam:CreateRole à presença obrigatória desse boundary anexado à nova role.

- C) Exigir que a equipe de segurança revise e aprove manualmente via ticket cada IAM Role antes que ela possa ser implantada no cluster de desenvolvimento.

- D) Criar uma IAM Managed Policy na conta e aplicar um Deny explícito para o usuário IAM do líder de engenharia com a condição aws:PrincipalTag/Role = Lead.


### Gabarito Comentado: B

- Por que a alternativa B está correta: O mecanismo de IAM Permission Boundary foi desenhado especificamente para delegação de administração de permissões. Exigindo a condição iam:PermissionsBoundary na política dos desenvolvedores ao executar iam:CreateRole, garante-se que qualquer role criada herdará esse teto máximo de permissão. Mesmo que o desenvolvedor anexe AdministratorAccess à role, ela não conseguirá acessar o S3 ou CloudTrail porque esses serviços não constam no Boundary associado.

- Por que os distratores falham:

- A falha: A SCP aplicada à OU bloquearia o S3 e o CloudTrail para a conta inteira (incluindo as próprias ferramentas de auditoria e pipelines legítimos), impedindo o funcionamento básico de gravação de logs da conta.

- C falha: Introduz overhead manual e fricção nos deploys, violando a exigência de "minimizar overhead operacional".

- D falha: Restringe o líder de engenharia, mas não impede que a role criada por ele venha a ter privilégios excessivos, mantendo o risco de elevação de privilégios (privilege escalation).


## Questão 2

Uma aplicação em execução em uma instância Amazon EC2 na Conta A (ID: 111122223333) precisa ler dados analíticos de um bucket Amazon S3 localizado na Conta B (ID: 444455556666). O engenheiro de infraestrutura anexou uma IAM Role à instância EC2 na Conta A com uma IAM Policy que concede permissão s3:GetObject no ARN do bucket da Conta B (arn:aws:s3:::empresa-analytics-prod/*). No entanto, a aplicação continua recebendo erro HTTP 403 AccessDenied ao tentar listar e baixar os arquivos. Nenhuma SCP bloqueia a chamada. Qual ação resolverá o problema?

- A) Desativar o recurso Block Public Access (BPA) no bucket Amazon S3 da Conta B para permitir a leitura entre contas.

- B) Configurar um VPC Peering entre a VPC da Conta A e a VPC da Conta B e rotear a chamada via S3 Gateway Endpoint.

- C) Adicionar uma Bucket Policy no bucket Amazon S3 da Conta B concedendo permissão explícita de s3:GetObject para a IAM Role da Conta A.

- D) Criar uma chave de acesso (Access Key) do usuário root da Conta B e incorporá-la nas variáveis de ambiente da aplicação EC2 na Conta A.


### Gabarito Comentado: C

- Por que a alternativa C está correta: No acesso entre contas diferentes (Cross-Account Access), a autorização exige autorização em ambas as pontas: uma política baseada em identidade (Identity Policy) na conta de origem autorizando a saída, e uma política baseada em recurso (Resource Policy / S3 Bucket Policy) ou Trust Policy na conta de destino autorizando a entrada da entidade externa. A falta da Bucket Policy na Conta B causa o bloqueio padrão por Implicit Deny.

- Por que os distratores falham:

- A falha: Desativar o Block Public Access exporia o bucket à internet pública, violando preceitos de segurança e sem resolver o trust direto da Role.

- B falha: Acesso ao Amazon S3 via API ocorre no plano de aplicação da AWS; VPC Peering não resolve permissões de IAM para APIs de armazenamento de objetos.

- D falha: Violação grave de segurança (anti-pattern absoluto no exame SAA-C03); nunca se utilizam chaves de acesso de conta root para comunicação entre aplicações.


# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS)

Objetivo: Configurar uma estrutura multi-conta básica, aplicar uma Service Control Policy (SCP) de governança regional, testar um IAM Permission Boundary de delegação segura e validar a avaliação de políticas via AWS CLI / Console — sem gerar custos.


## Pré-requisitos e Segurança de Conta

- Conta AWS Pessoal: Conta ativa com MFA habilitado no usuário root e um usuário/role administrativo provisionado via IAM Identity Center (evite executar rotinas de teste diretamente com o usuário root).

- AWS CLI v2: Instalada e autenticada em ambiente local ou CloudShell.

- Aviso de Custo Zero (Free Tier): Todos os recursos operados neste laboratório (AWS Organizations, SCPs, IAM, Permission Boundaries e IAM Policy Simulator) pertencem ao plano de controle gratuito da AWS.


## Passo 1 — Habilitar AWS Organizations e Criar Estrutura de OUs

- Criação da Organization: Acesse o Console AWS > AWS Organizations > Create an organization (caso ainda não esteja habilitada na conta).

- Criação de OUs: Na visualização em árvore sob a raiz (Root), crie duas Unidades Organizacionais: Workloads-Prod e Sandbox.

- Adicionar Conta-Membro (Opcional): Se você possuir um alias de e-mail secundário (ex.: usuario+aws-sandbox@gmail.com), clique em Add an AWS account > Create an AWS account, nomeie como Conta-Sandbox-Estudo e mova-a para a OU Sandbox. (Nota: Caso não deseje criar uma nova conta-membro, todos os efeitos da SCP e das políticas podem ser plenamente validados via IAM Policy Simulator).


## Passo 2 — Criar e Anexar uma Service Control Policy (SCP) de Restrição Regional

- Habilitação de SCPs: Em AWS Organizations > Policies > Service control policies, clique em Enable service control policies.

- Criação da Política: Crie uma nova SCP com o nome SCP-Restringir-Regioes-BR-US, inserindo a declaração JSON abaixo que bloqueia requisições fora de São Paulo e Virgínia, resguardando serviços globais:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAllOutsideApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "sts:*",
        "cloudfront:*",
        "route53:*",
        "support:*",
        "budgets:*",
        "ce:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "sa-east-1",
            "us-east-1"
          ]
        }
      }
    }
  ]
}
```

- Anexação e Teste Prático: Anexe a política à OU Sandbox. Ao acessar a conta-membro e trocar a região do console para eu-west-1 (Irlanda), qualquer tentativa de listar ou provisionar buckets S3 ou instâncias EC2 resultará em erro explícito de autorização pela SCP, mesmo sob perfil com AdministratorAccess. (Nota: A Management Account continua isenta de restrições de SCP).


## Passo 3 — Implementar Delegação Segura com IAM Permission Boundary

- Criação do Permission Boundary: No Console IAM da conta de testes, crie uma política gerenciada chamada Boundary-Dev-Sem-CloudTrail-S3 concedendo acesso a serviços operacionais de aplicação e omitindo/bloqueando serviços de auditoria e storage:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAppServices",
      "Effect": "Allow",
      "Action": [
        "ec2:*",
        "lambda:*",
        "dynamodb:*",
        "logs:*",
        "iam:Get*",
        "iam:List*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyAuditAndStorage",
      "Effect": "Deny",
      "Action": [
        "s3:*",
        "cloudtrail:*"
      ],
      "Resource": "*"
    }
  ]
}
```

- Política de Delegação para o Líder Técnico: Crie a política Policy-Lider-Criar-Roles que condiciona a criação de roles ao anexo obrigatório do boundary:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCreateRoleOnlyWithBoundary",
      "Effect": "Allow",
      "Action": [
        "iam:CreateRole",
        "iam:AttachRolePolicy",
        "iam:PutRolePermissionsBoundary"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "iam:PermissionsBoundary": "arn:aws:iam::<ID_DA_CONTA>:policy/Boundary-Dev-Sem-CloudTrail-S3"
        }
      }
    }
  ]
}
```

- Roteiro de Validação:

- 1. Bloqueio sem Boundary: Tente criar uma role Role-App-Teste via AWS CLI sem informar o parâmetro --permissions-boundary. A API retornará AccessDenied.

- 2. Sucesso com Boundary: Crie a role especificando --permissions-boundary arn:aws:iam::<ID_DA_CONTA>:policy/Boundary-Dev-Sem-CloudTrail-S3 e anexe a managed policy AdministratorAccess a ela.

- 3. Simulação no IAM Policy Simulator: No console do IAM Policy Simulator (policysim.aws.amazon.com), selecione Role-App-Teste: a simulação de dynamodb:CreateTable resultará em Allowed, enquanto chamadas como s3:ListAllMyBuckets ou cloudtrail:StopLogging serão expressamente barradas pelo Permission Boundary.


## Passo 4 — Testar Política ABAC (Attribute-Based Access Control) com Tags

- Criação da Política ABAC: Crie a política Policy-ABAC-Por-Projeto que autoriza ações do ciclo de vida de EC2 apenas quando a tag do usuário coincidir com a tag da instância:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowEC2ActionsMatchingProjectTag",
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Projeto": "${aws:PrincipalTag/Projeto}"
        }
      }
    }
  ]
}
```

- Validação no IAM Policy Simulator: Abra o simulador, acesse a aba Simulation Settings e configure PrincipalTag: Projeto = Cartoes. Teste contra recursos com ResourceTag: Projeto = Cartoes (resultado: Allowed) e com ResourceTag: Projeto = Pagamentos (resultado: Implicit Deny).


## Passo 5 — Limpeza (Cleanup Checklist)

- Desanexação e Exclusão de Políticas: Desanexe e delete a role Role-App-Teste, a role/usuário Lider-Dev e as políticas customizadas criadas (Policy-ABAC-Por-Projeto, Policy-Lider-Criar-Roles e Boundary-Dev-Sem-CloudTrail-S3).

- Remover SCP: Desanexe a SCP SCP-Restringir-Regioes-BR-US da OU Sandbox e exclua-a do Organizations para evitar restrições regionais indesejadas em práticas futuras.


# 7. Referência para Estudo: Legenda dos Serviços AWS

| Serviço / Recurso AWS | Definição Rápida e Foco no Exame SAA-C03 |
| --- | --- |
| AWS Organizations | Serviço de governança central para consolidação, faturamento unificado e controle multi-conta. |
| Service Control Policies (SCPs) | Políticas organizacionais que estabelecem o limite máximo de permissões para contas de uma OU. |
| AWS IAM | Gerenciador central de identidades, usuários, grupos, roles e políticas de acesso local à conta. |
| IAM Permission Boundaries | Recurso avançado que define o teto máximo de permissões que uma role delegada pode receber. |
| AWS IAM Identity Center | Solução de login corporativo unificado (SSO) com atribuição de permissões temporárias via STS. |
| AWS STS | Emissor de credenciais temporárias e de curta duração para assumir papéis e identidades federadas. |
| IAM Access Analyzer | Ferramenta analítica que identifica recursos compartilhados publicamente ou com contas externas. |
| AWS Control Tower | Orquestrador automatizado para provisionamento de ambientes multi-conta baseados em landing zones. |
| AWS RAM | Mecanismo de compartilhamento seguro de recursos de nuvem entre diferentes contas da organização. |
| AWS CloudTrail | Auditor que registra todas as chamadas de API executadas na conta para conformidade e análise. |
| AWS Config | Gravador de inventário e avaliador de regras de conformidade para configurações de recursos AWS. |
| Amazon S3 & S3 Object Lock | Storage de objetos escalável com recurso WORM (Write Once, Read Many) imutável para conformidade. |
| Amazon EC2 & AWS Lambda | Computação baseada em servidores virtuais dedicados (EC2) e computação serverless orientada a eventos (Lambda). |
| AWS Transit Gateway | Hub de interconexão de rede escalável para rotear tráfego entre milhares de VPCs e data centers locais. |
| Amazon API Gateway | Ponto de entrada totalmente gerenciado para publicação, proteção e monitoramento de APIs REST/WebSocket. |


# 8. Referências Oficiais da Documentação AWS (Estudo Aprofundado)

- Guia do Exame AWS Certified Solutions Architect - Associate (SAA-C03)

- Documentação do AWS Organizations (User Guide)

- Service Control Policies (SCPs) — Lógica de Avaliação e Exemplos

- Documentação do AWS IAM (Policy Evaluation Logic)

- IAM Permission Boundaries — Delegação Segura

- Documentação do AWS IAM Identity Center

- Documentação do AWS Control Tower

- AWS Well-Architected Framework — Security Pillar


# 9. Apêndice Conceitual: Guia das Camadas de Rede (Modelo OSI e Arquitetura AWS)

O Modelo OSI (Open Systems Interconnection) estrutura a comunicação de rede em 7 camadas hierárquicas, da transmissão física (Camada 1 / L1) até a lógica de aplicação (Camada 7 / L7). Cada camada encapsula os dados da camada superior e adiciona suas próprias informações de controle (cabeçalhos). Na prova AWS SAA-C03, identificar rapidamente em qual camada um serviço opera determina quais dados ele enxerga (bits, MAC, IP, porta TCP/UDP ou URL/HTTP) e qual problema arquitetural ele resolve.


## Tabela Completa das 7 Camadas (L1 a L7)

| Camada | Nome | O que enxerga / Unidade (PDU) | Protocolos e Padrões | Serviços AWS Correspondentes |
| --- | --- | --- | --- | --- |
| Camada 7 (L7) | Aplicação | Requisições HTTP/HTTPS, rotas de URL (/api), cabeçalhos, cookies, métodos (GET/POST) e payloads (Dados). | HTTP, HTTPS, DNS, SMTP, FTP, gRPC | Application Load Balancer (ALB), Amazon API Gateway, AWS WAF, Amazon CloudFront, Amazon Route 53. |
| Camada 6 (L6) | Apresentação | Formatação, codificação, compressão e criptografia/descriptografia de dados (Dados). | TLS/SSL, JSON, XML, MIME, Base64 | AWS Certificate Manager (ACM), terminação TLS no ALB/CloudFront/API Gateway. |
| Camada 5 (L5) | Sessão | Abertura, sincronização, manutenção e encerramento de diálogos/sessões entre aplicações (Dados). | Sockets, RPC, NetBIOS | Gerenciamento de sessões e sticky sessions no ALB. |
| Camada 4 (L4) | Transporte | Comunicação ponta a ponta entre processos via números de porta, controle de fluxo e confiabilidade (Segmentos TCP / Datagramas UDP). | TCP, UDP | Network Load Balancer (NLB), Security Groups (regras por porta TCP/UDP), Network ACLs (regras por porta e faixa efêmera 1024-65535), AWS Global Accelerator. |
| Camada 3 (L3) | Rede | Endereçamento lógico (IP) e roteamento de pacotes entre diferentes sub-redes e redes (Pacotes). | IPv4, IPv6, ICMP, BGP, IPsec | Amazon VPC, Route Tables, AWS Transit Gateway, VPC Peering, NAT Gateway, Internet Gateway, AWS Direct Connect, Site-to-Site VPN. |
| Camada 2 (L2) | Enlace de Dados | Entrega local quadro a quadro entre nós adjacentes usando endereços físicos MAC e segmentação lógica (Quadros / Frames). | Ethernet, ARP, IEEE 802.1Q (VLAN) | Elastic Network Interface (ENI), interfaces virtuais (VIFs) e tags VLAN 802.1Q no AWS Direct Connect. |
| Camada 1 (L1) | Física | Transmissão bruta de sinais elétricos, ópticos ou eletromagnéticos pelo meio físico (Bits). | Fibra óptica, cabos Ethernet, transceptores ópticos | Infraestrutura física dos Data Centers/AZs, Edge Locations e conexões físicas dedicadas (1/10/100 Gbps) do AWS Direct Connect. |


## Como Interpretar as Camadas no Estudo e na Prova SAA-C03 (Visão Prática por Grupo)

- Camadas Físicas e de Enlace (L1 e L2 — Conectividade de Base): Aparecem quando o cenário trata de links físicos dedicados e segmentação local. Exemplo: o AWS Direct Connect estabelece uma conexão física (L1) com o roteador do cliente e usa VLANs 802.1Q (L2) para separar tráfego público e privado através de Virtual Interfaces (VIFs).

- Camada de Rede (L3 — Roteamento e Endereçamento IP): Sempre que o problema envolver blocos CIDR, tabelas de rotas (Route Tables), interconexão entre VPCs ou redes on-premises, estamos na L3. Serviços como AWS Transit Gateway, VPC Peering e NAT Gateway tomam decisões olhando apenas para os endereços IP de origem e destino, sem saber qual aplicação está rodando.

- Camada de Transporte (L4 — Portas, Conexões e Alta Vazão): Envolve protocolos TCP/UDP e números de porta (ex.: porta 443, 8080, portas efêmeras 1024–65535). O Network Load Balancer (NLB) atua na L4 para entregar milhões de requisições por segundo com latência ultrabaixa e preservação do IP de origem, enquanto Security Groups e NACLs filtram o tráfego com base em IP (L3) e porta/protocolo (L4).

- Camadas Superiores (L5, L6 e L7 — Sessão, Criptografia e Lógica da Aplicação): Na prática moderna (modelo TCP/IP), L5, L6 e L7 trabalham em conjunto no plano da aplicação. O Application Load Balancer (ALB), o Amazon API Gateway e o AWS WAF operam até a L7: eles encerram a criptografia TLS (L6), mantêm sessões (L5) e inspecionam o conteúdo HTTP (L7) para rotear por caminho (/api/v1), validar tokens JWT ou bloquear ataques como SQL Injection e XSS.
