# Aula 06 AWS SAA-C03 — Backup, Replicação e Estratégias de Disaster Recovery (RPO, RTO, AWS Backup e S3 Object Lock)

Foco: Domínio 2 — Arquiteturas Resilientes (26% do exame) | Semana 3 de 12 (Cronograma para Feb/Mar 2027)


# 1. Visão Arquitetural e Conceitos Fundamentais


## Métricas de Resiliência: RPO e RTO

- RPO (Recovery Point Objective): Volume máximo aceitável de perda de dados medido em tempo transcorrido desde o último ponto de restauração até o desastre. Governa diretamente os mecanismos de cópia e a frequência com que snapshots, backups contínuos ou streams de replicação síncrona/assíncrona ocorrem.

- RTO (Recovery Time Objective): Janela temporal máxima tolerada pela organização para restabelecer a disponibilidade funcional da carga de trabalho após a falha. Dita o nível de automação dos runbooks e a quantidade de infraestrutura computacional pré-alocada em modo standby.


## As 4 Estratégias Canônicas de Disaster Recovery (DR) na AWS

- Backup & Restore: Os dados da aplicação são salvos em snapshots ou exportados continuamente para storage de baixo custo na região secundária (ex.: Amazon S3 via CRR, AWS Backup cross-region). Os recursos de computação e redes permanecem ausentes ou provisionados unicamente após o desastre via IaC (CloudFormation/Terraform). RPO em horas; RTO em horas. Estratégia de custo mínimo.

- Pilot Light: Os componentes de dados centrais (bancos de dados RDS/Aurora, volumes EBS) mantêm-se continuamente sincronizados e online em escala mínima na região secundária. Os servidores de aplicação e balanceadores permanecem desligados, existindo apenas na forma de AMIs parametrizadas e templates de inicialização prontos para escalonamento horizontal. RPO em minutos; RTO de dezenas de minutos.

- Warm Standby: Uma versão completa da arquitetura roda continuamente na região de contingência com pegada computacional reduzida (mínimo funcional). Em caso de indisponibilidade primária, o tráfego é direcionado via Route 53 e as instâncias secundárias sofrem scale-out dinâmico para atingir 100% da vazão nominal. RPO em segundos a minutos; RTO em minutos.

- Multi-Site Active/Active: Ambiente integralmente provisionado com 100% da capacidade distribuído entre duas ou mais regiões AWS, atendendo simultaneamente a solicitações de usuários por meio de roteamento geográfico, latência ou Anycast. Requer stores multirregionais com consistência resolvida (ex.: DynamoDB Global Tables, Aurora Global Database). RPO próximo de zero; RTO virtualmente instantâneo. Custo elevado.


## Serviços-Chave de Proteção, Governança e Replicação

- AWS Backup: Solução centralizada e serverless para governar políticas de retenção, planos de backup periódicos e auditoria de conformidade. Suporta EBS, RDS, Aurora, DynamoDB, EFS, FSx, EC2 e Amazon S3. Permite transições automáticas de ciclo de vida (Cold Storage) e cópia cruzada entre regiões (Cross-Region) e entre contas da organização (Cross-Account). Com o AWS Backup Vault Lock, ativa proteção WORM (Write Once, Read Many), impossibilitando exclusão de backups antecipadamente até por administradores ou conta root.

- Amazon S3 Replication (SRR vs. CRR): A Replicação entre Mesma Região (SRR) e Replicação Cross-Region (CRR) exige a habilitação prévia do S3 Versioning tanto no bucket de origem quanto no de destino. Por padrão, regras de replicação são assíncronas e atuam unicamente em novos objetos gravados após a regra. Para replicar objetos preexistentes ou retroativos, é mandatório executar um job via S3 Batch Replication.

- S3 Object Lock (WORM): Garante imutabilidade de nível corporativo e regulatório. Disponível em dois modos operacionais:

- Governance Mode: Protege os dados contra exclusões acidentais da equipe de operações, mas permite que credenciais IAM privilegiadas com a permissão explícita s3:BypassGovernanceRetention sobrescrevam ou revoguem prazos.

- Compliance Mode: Bloqueio intransponível. Absolutamente nenhuma entidade — incluindo o usuário root da conta AWS — possui autorização para excluir objetos ou reduzir o período de retenção configurado até o término do prazo.


# 2. Diagramas de Arquitetura


## Diagrama 1 — Linha do Tempo de RPO e RTO

```mermaid
flowchart LR
    L[Último ponto recuperável] -->|RPO| D[Desastre]
    D -->|RTO| R[Serviço restaurado]
```


## Diagrama 2 — Relação RPO/RTO vs. Custo das Estratégias de DR

```mermaid
quadrantChart
    title RPO/RTO vs. Custo
    x-axis RTO menor --> maior
    y-axis Custo menor --> maior
    Backup and Restore: [0.80, 0.15]
    Pilot Light: [0.60, 0.35]
    Warm Standby: [0.35, 0.65]
    Active Active: [0.10, 0.95]
```


## Diagrama 3 — As 4 Estratégias de Disaster Recovery (DR) na AWS

```mermaid
flowchart TD
    A[Desastre] --> B[Backup & Restore]
    A --> C[Pilot Light]
    A --> D[Warm Standby]
    A --> E[Multi-Site Active/Active]

    B --> B1[Dados em região secundária / infra criada depois]
    C --> C1[Banco de dados mínimo ativo / app escalado depois]
    D --> D1[Arquitetura completa reduzida sempre ativa]
    E --> E1[Capacidade ativa em duas ou mais regiões]
```


## Diagrama 4 — Backup Cross-Region e Imutabilidade WORM

```mermaid
flowchart LR
    APP[Aplicação] --> BK[AWS Backup]
    BK --> R1[(Vault Região Primária)]
    R1 -->|Cross-Region Copy| R2[(Vault Região Secundária)]
    R2 --> LOCK[Object Lock / Vault Lock]
    LOCK --> WORM[Armazenamento WORM]
```


# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| Cenário de Negócio / Requisito do Exame | Padrão Arquitetural Recomendado | RPO / RTO Estimado | Principais Trade-offs e Impacto em Custos |
| --- | --- | --- | --- |
| Aplicação de processamento interno em lote tolera até 8h fora do ar; exigência de custo mínimo absoluto. | Backup & Restore com AWS Backup e scripts Infrastructure as Code (IaC). | RPO: Horas / RTO: Horas | Custo basal desprezível. Risco de falha de provisionamento em massa durante crises regionais generalizadas. |
| Sistema corporativo de missão intermediária: RTO < 15 min e RPO < 1 min, sem incorrer no custo de duplicar 100% da frota. | Warm Standby (ou Pilot Light avançado) com instâncias mínimas ligadas e auto scaling rápido. | RPO: Segundos a minutos / RTO: 10 a 15 minutos | Equilíbrio entre custo operacional e agilidade. Exige monitoramento do scaling e rotinas de warmup de dados. |
| Compliance regulatório estrito: nenhum agente (incluindo conta root) pode deletar registros de auditoria por 7 anos. | S3 Object Lock no modo Compliance em bucket versionado com bloqueio ativado na criação. | N/A (Governança e Imutabilidade) | Impossibilita purga de dados sob qualquer circunstância antes do fim do prazo; risco de custos crescentes de armazenamento. |
| Governança centralizada de snapshots protegidos contra ransomware para um parque com mais de 20 contas AWS. | AWS Backup centralizado via AWS Organizations + AWS Backup Vault Lock. | RPO/RTO dependente dos planos definidos | Cópia Cross-Account com chaves KMS dedicadas. Requer gerenciamento refinado de Service Control Policies (SCPs). |
| Ativação de CRR em bucket corporativo em produção que já contém 5 milhões de objetos legados não sincronizados. | S3 Batch Replication disparado via console ou API sobre os prefixos desejados. | Sob demanda conforme throughput de processamento | Custo por milhão de objetos processados mais custos de transferência de dados e storage de destino. |


# 4. Boas Práticas nos 4 Pilares do Exame


## Segurança

- Isolar o cofre de destino de backups em uma conta dedicada de segurança (Log/Backup Archive Account), configurando réplica Cross-Account via AWS Backup para impedir que a invasão de uma conta de produção comprometa os backups.

- Proteger buckets versionados que hospedam dados críticos ativando o MFA Delete, exigindo autenticação multifator via API para exclusão permanente de versões ou alteração do status de versionamento.

- Aplicar chaves KMS gerenciadas pelo cliente (Customer Managed Keys - CMK) com rotação anual e políticas de chave segregadas para cada região de DR.


## Resiliência

- Instituir práticas contínuas de Game Days (simulações de injeção de falhas com AWS Fault Injection Service) para validar se o RTO teórico se sustenta na prática.

- Empregar o S3 Replication Time Control (S3 RTC) quando houver SLA estrito de replicação regulatória: garante a replicação de 99,99% dos objetos em até 15 minutos após o upload, monitorado por métricas do CloudWatch.

- Desacoplar camadas com filas SQS e buffers Kinesis para reter dados caso a aplicação secundária enfrente gargalo de warmup durante um chaveamento de emergência.


## Performance

- Utilizar o Amazon Aurora Global Database para clusters relacionais com atuação multirregional: utiliza replicação assíncrona baseada em storage físico na camada de armazenamento dedicada com latência de replicação típica menor que 1 segundo, propiciando failover com RTO inferior a 1 minuto sem impacto de I/O na instância primária.

- Para tráfego global voltado a usuários, empregar AWS Global Accelerator em vez de simples balanceamento DNS, viabilizando failovers de tráfego entre regiões em menos de 30 segundos por meio de IPs Anycast estáticos.


## Otimização de Custos

- Configurar o gerenciamento de ciclo de vida do AWS Backup para transicionar recovery points antigos para a camada Cold Storage, reduzindo os custos de repouso em até 80%.

- Implementar regras de S3 Lifecycle no bucket de destino da replicação cross-region para migrar automaticamente objetos para as classes S3 Glacier Flexible Retrieval ou S3 Glacier Deep Archive após 30 a 90 dias do fato gerador.


# 5. Questões Comentadas no Estilo SAA-C03


## Questão 1

Uma instituição financeira multinacional utiliza o Amazon S3 para armazenar relatórios anuais de auditoria e registros de transações por um período regulatório obrigatório de 5 anos. Uma nova diretriz de segurança corporativa estabeleceu que nenhum usuário ou identidade federada, incluindo administradores de sistemas e a credencial do usuário root da conta AWS, poderá excluir, purgar ou sobrescrever esses documentos durante a vigência dos 5 anos. Adicionalmente, caso ocorra uma alteração de dados, uma nova versão do documento deve ser gerada sem perder a integridade da versão anterior.

Qual solução arquitetural atende a esses requisitos com o menor esforço operacional?

- A) Criar um bucket S3 com criptografia SSE-KMS e aplicar uma política de bucket (Bucket Policy) com a ação Deny explícita para as chamadas s3:DeleteObject e s3:PutObject, restringindo a condição a todos os ARNs (*).

- B) Criar um bucket S3 com Versioning ativado, habilitar o S3 Object Lock no modo Compliance com período de retenção configurado para 5 anos e aplicar as cargas de trabalho diretamente no bucket.

- C) Criar um bucket S3 com Versioning ativado, habilitar o S3 Object Lock no modo Governance com período de retenção de 5 anos e configurar uma Service Control Policy (SCP) na AWS Organization impedindo o bypass.

- D) Configurar o AWS Backup para realizar snapshots diários dos objetos do S3 para um Backup Vault com o AWS Backup Vault Lock ativado em modo Compliance, deletando os arquivos originais do bucket a cada ciclo de 24 horas.

Gabarito: B

Justificativa Detalhada:

- Alternativa A (Incorreta): Uma política de bucket (Bucket Policy) com Deny explícito para * pode ser alterada, afrouxada ou excluída pelo usuário root da conta AWS ou por identidades com a permissão s3:PutBucketPolicy. Isso viola frontalmente o requisito de blindagem até mesmo contra o usuário root.

- Alternativa B (Correta): O S3 Object Lock no modo Compliance é expressamente desenhado para atender requisitos regulatórios rígidos (ex.: SEC Rule 17a-4). Uma vez ativado em conjunto com o S3 Versioning, nenhuma credencial, nem mesmo o usuário root, pode deletar uma versão protegida ou diminuir o período de retenção estipulado.

- Alternativa C (Incorreta): O modo Governance permite que identidades com a permissão s3:BypassGovernanceRetention excluam arquivos ou desativem o bloqueio. Embora SCPs bloqueiem contas-membro, o usuário root da conta de gerenciamento (Management Account) ainda teria poder de intervenção, tornando-o frágil perante auditorias de modo Compliance.

- Alternativa D (Incorreta): Deletar os arquivos originais do S3 diariamente quebra o acesso operacional de leitura aos dados e adiciona uma sobrecarga de pipeline de restauração ineficiente, além de fugir do modelo nativo de custódia de dados no próprio S3.


## Questão 2

Uma plataforma de comércio eletrônico hospeda sua camada de aplicação em instâncias Amazon EC2 e seu banco de dados no Amazon Aurora PostgreSQL. A equipe de arquitetura precisa desenhar um plano de Disaster Recovery (DR) inter-regional com destino a uma região AWS secundária. O modelo de negócios da empresa estipula que, no evento de uma falha completa da região primária, o RTO máximo não pode exceder 15 minutos e o RPO deve ser estritamente inferior a 5 minutos. No entanto, por restrições orçamentárias corporativas, a diretoria proibiu a manutenção de uma réplica com 100% da infraestrutura de EC2 ligada continuamente na região secundária.

Qual desenho arquitetural atende a todas as restrições com a melhor relação custo-benefício?

- A) Implementar uma estratégia de Backup & Restore, orquestrando snapshots automatizados do Aurora a cada 4 horas com o AWS Backup e copiando-os para a região secundária; restaurar o cluster e provisionar EC2 via CloudFormation após a detecção do incidente.

- B) Implementar uma estratégia de Warm Standby utilizando o Amazon Aurora Global Database com replicação assíncrona cross-region e manter uma frota mínima funcional de instâncias EC2 ativas na região secundária por trás de um Auto Scaling Group pronto para escalar sob demanda.

- C) Implementar uma arquitetura Multi-Site Active/Active baseada em Route 53 com política de Weighted Routing, executando 100% da capacidade de instâncias EC2 em ambas as regiões e banco com replicação multi-master.

- D) Implementar uma estratégia Pilot Light, mantendo o Aurora réplica desligado via rotinas de AWS Lambda e disparando a inicialização do cluster e da frota EC2 exclusivamente após acionamento do alarme de DR.

Gabarito: B

Justificativa Detalhada:

- Alternativa A (Incorreta): Snapshots efetuados em intervalos de 4 horas geram um RPO de até 4 horas, o que infringe categoricamente o limite estipulado de RPO < 5 minutos. Adicionalmente, restaurar um cluster Aurora volumoso a partir de um snapshot consome mais de 15 minutos, estourando também o RTO.

- Alternativa B (Correta): O Aurora Global Database fornece RPO tipicamente inferior a 1 segundo graças à replicação nativa dedicada no storage layer. A estratégia Warm Standby mantém uma fração mínima de EC2s rodando para absorver testes e tráfego embrionário, permitindo que políticas de Auto Scaling elevem a capacidade em poucos minutos durante a promoção do cluster, atendendo perfeitamente ao RTO de 15 minutos sem incorrer no custo de duplicar 100% da infraestrutura.

- Alternativa C (Incorreta): A alternativa viola o requisito orçamentário explícito da diretoria, que baniu a duplicidade de 100% da frota EC2 na região secundária de forma simultânea e permanente.

- Alternativa D (Incorreta): Clusters de banco Aurora não suportam o conceito de nós passivos "desligados" que recebam replicação contínua sem custos de computação agregados. Reerguer um cluster de banco a frio e toda a camada de aplicação no modo Pilot Light convencional frequentemente extrapola o RTO agressivo de 15 minutos.


# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero / Free Tier)

- Passo 1 — Provisionamento do Bucket com Proteção Imutável:
Acesse o console do Amazon S3 e selecione Create bucket. Insira um nome globalmente exclusivo (ex.: lab-dr-s3lock-seunome). Mantenha a região padrão. Na seção Bucket Versioning, certifique-se de selecionar Enable. Em Advanced settings, ative o Object Lock (marque a caixa de confirmação de termos regulatórios). Clique em Create bucket.

- Passo 2 — Upload de Objeto e Configuração de Retenção WORM:
Crie um arquivo local simples nomeado contrato-teste.txt contendo qualquer texto. No console do S3, acesse o bucket recém-criado e faça o upload deste arquivo. Selecione o arquivo enviado, navegue até a aba Properties, role até a seção Object Lock retention e clique em Edit. Marque Enable, selecione o modo Governance e defina o período de retenção para 1 Days. Clique em Save changes.

- Passo 3 — Teste de Exclusão e Validação de Bloqueio Operacional:
Na listagem de objetos do bucket, selecione contrato-teste.txt e clique no botão Delete. Digite permanently delete na confirmação e execute. Observe a mensagem explícita de erro informando que o objeto está protegido por Object Lock. Em seguida, execute o comando via AWS CLI utilizando credencial de administrador que contenha o flag de liberação:

```bash
aws s3api delete-object --bucket lab-dr-s3lock-seunome --key contrato-teste.txt --bypass-governance-retention
```

Constatará que a versão pôde ser eliminada unicamente em razão do uso da permissão de bypass.

- Passo 4 — Inspecionando Cofres Imutáveis no AWS Backup:
Acesse o painel do AWS Backup. No menu lateral esquerdo, clique em Backup vaults e selecione Create backup vault. Nomeie-o como Vault-Auditoria-Laboratorio. Na seção Vault Lock, observe a existência de duas opções cruciais: Governance Mode (administradores podem cancelar períodos de guarda) e Compliance Mode (possui um período de carência após o qual nem o suporte AWS ou root pode excluir snapshots). Crie o cofre em modo Governance sem custo.

- Passo 5 — Limpeza Rigorosa dos Recursos (Cleanup — Evite Cobranças):

- Caso reste alguma versão de objeto no bucket S3, vá na lista, ative a opção Show versions, marque todas as versões/delete markers e exclua-os (utilizando o flag de bypass se a retenção ainda estiver ativa).

- Exclua o bucket S3 de testes.

- No painel do AWS Backup, acerte a exclusão do cofre de backup criado em Backup vaults selecionando Vault-Auditoria-Laboratorio e clicando em Delete.


# 7. Legenda Simplificada dos Serviços AWS

| Termo / Recurso AWS | Definição Arquitetural Direta em Uma Frase |
| --- | --- |
| RPO (Recovery Point Objective) | Volume aceitável de perda de dados aferido em tempo transcorrido entre a última cópia e o momento exato do desastre. |
| RTO (Recovery Time Objective) | Intervalo cronológico máximo tolerado para recuperar, reconfigurar e restabelecer o ambiente para os clientes finais. |
| Backup & Restore | Estratégia de DR mais barata e lenta, mantendo apenas dados em repouso e erguendo infraestrutura via código após o evento. |
| Pilot Light | Estratégia de DR que preserva a camada de dados continuamente espelhada, mantendo os servidores de computação desligados. |
| Warm Standby | Estratégia de DR com versão reduzida e 100% funcional do ambiente rodando continuamente, escalonando sob desastre. |
| Multi-Site Active/Active | Estratégia de máxima resiliência com 100% da frota ativa atendendo requisições simultâneas em múltiplos locais físicos. |
| AWS Backup | Painel serverless que centraliza e automatiza políticas de backup, retenção e restauração cross-account/region. |
| AWS Backup Vault Lock | Recurso de segurança WORM que impede a exclusão antecipada ou redução do prazo de snapshots em cofres de backup. |
| S3 CRR (Cross-Region Replication) | Replicação assíncrona automática de novos objetos gravados entre buckets situados em diferentes regiões AWS. |
| S3 SRR (Same-Region Replication) | Replicação de objetos entre buckets pertencentes à mesma região para agregação de logs ou isolamento de contas. |
| S3 Batch Replication | Processamento em lote executado sob demanda para replicar objetos legados existentes antes da criação de regras de CRR/SRR. |
| S3 Replication Time Control (RTC) | SLA comercial da AWS que garante a replicação de 99,99% dos objetos no bucket em até 15 minutos com telemetria via CloudWatch. |
| S3 Object Lock (Governance) | Bloqueio WORM em objetos S3 que impede exclusões operacionais, mas aceita bypass via permissões IAM específicas. |
| S3 Object Lock (Compliance) | Bloqueio WORM intransponível no qual nenhuma identidade, incluindo a conta root, tem poder de alterar ou excluir objetos antes do prazo. |
| MFA Delete | Funcionalidade do S3 Versioning que exige código token MFA para confirmar a exclusão permanente de uma versão de objeto. |


# 8. Referências Oficiais da Documentação AWS

- Guia do Exame AWS SAA-C03

- AWS Backup Developer Guide

- Amazon S3 Object Lock

- Amazon S3 Replication

- Disaster Recovery of Workloads on AWS (Whitepaper)


# 9. Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)

| Camada OSI | O que Enxerga / Manipula | Protocolos e Padrões Comuns | Serviços AWS Correspondentes no Exame |
| --- | --- | --- | --- |
| L7 — Aplicação | Conteúdo das mensagens, cabeçalhos de aplicação, URLs, cookies, sessões web e payloads JSON/XML. | HTTP, HTTPS, gRPC, WebSocket, DNS, SMTP, FTP | Application Load Balancer (ALB), AWS WAF, Amazon CloudFront, AWS App Runner. |
| L6 — Apresentação | Formatação, serialização de estruturas, compressão de payloads e criptografia/descriptografia de dados. | TLS/SSL, ASCII, UTF-8, JPEG, gzip | AWS Certificate Manager (ACM), CloudFront TLS Termination, API Gateway. |
| L5 — Sessão | Abertura, sincronização de diálogos, manutenção de canais lógicos e terminação de conexões entre processos. | RPC, NetBIOS, PPTP, sessões gerenciadas por sockets | AWS Systems Manager Session Manager, AWS Client VPN, Direct Connect Virtual Interfaces. |
| L4 — Transporte | Portas lógicas de origem/destino, integridade de pacotes, multiplexação e controle de fluxo ponta a ponta. | TCP, UDP | Network Load Balancer (NLB), AWS Global Accelerator, Security Groups (regras por porta L4). |
| L3 — Rede | Roteamento geográfico/lógico de pacotes e endereçamento entre redes lógicas distintas. | IPv4, IPv6, ICMP, IPsec, BGP | AWS Transit Gateway, VPC Route Tables, Internet Gateway, NAT Gateway, Virtual Private Gateway. |
| L2 — Enlace de Dados | Endereços físicos de interface local (MAC), encapsulamento de frames e detecção básica de erros de meio. | Ethernet (802.3), IEEE 802.1Q (VLANs), ARP, PPP | Interfaces de Rede Elásticas (ENI), VLANs 802.1Q em conexões dedicadas do AWS Direct Connect. |
| L1 — Física | Sinais elétricos, pulsos luminosos sobre fibra óptica, frequências de rádio e especificações mecânicas. | Cabos de par trançado Cat6a, Fibra Monomodo (1000BASE-LX, 10GBASE-LR) | Pontos de Demarcação do AWS Direct Connect (Cross-Connect físico nos Data Centers de Co-location). |
