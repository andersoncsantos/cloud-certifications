# Aula 07 AWS SAA-C03 — Armazenamento na AWS em Profundidade (EBS, EFS, FSx e S3 Performance)

Foco: Domínio 3 — Arquiteturas de Alta Performance (24% do exame) | Semana 4 de 12 (Cronograma para Feb/Mar 2027)


# 1. Visão Arquitetural e Conceitos Fundamentais


## Amazon EBS (Armazenamento em Bloco — Zonal)

O Amazon Elastic Block Store (EBS) disponibiliza volumes de armazenamento em nível de bloco persistentes e acoplados via rede a instâncias EC2 dentro da mesma Zona de Disponibilidade (AZ).

- gp3 (General Purpose SSD): Volume de uso padrão recomendado para ampla variedade de cargas de trabalho. Oferece uma base estável de 3.000 IOPS e 125 MB/s inclusos sem custo adicional, permitindo provisionar até 16.000 IOPS e 1.000 MB/s de Throughput independentemente da capacidade de armazenamento (ao contrário da geração gp2).

- io2 / io2 Block Express (Provisioned IOPS SSD): Projetado para bancos de dados relacionais e cargas I/O-bound de missão crítica. Entrega 99,999% de durabilidade e relação de 1.000 IOPS por GiB provisionado, atingindo até 256.000 IOPS e 4.000 MB/s nas instâncias compatíveis. Suporta EBS Multi-Attach, recurso que permite acoplar o mesmo volume simultaneamente em até 16 instâncias EC2 baseadas em Nitro na mesma AZ.

- st1 (Throughput Optimized HDD): Armazenamento magnético de baixo custo projetado para cargas de streaming sequencial contínuo, big data, data warehouses e processamento de logs (ex.: Apache Kafka, EMR). Não suporta inicialização de SO (não pode ser volume de boot).

- sc1 (Cold HDD): Destinado a dados acessados com menor frequência e cargas estritamente sequenciais de leitura/escrita em bloco com foco na máxima economia por GB. Não suporta inicialização de SO.


## Amazon EFS (Arquivos NFSv4 para Linux — Multi-AZ)

Sistema de arquivos gerenciado, sem servidor e altamente elástico, projetado para instâncias e containers baseados em Linux.

- Elasticidade e Compartilhamento: Expande e reduz sob demanda sem pré-alocação, fornecendo suporte para montagem simultânea em centenas ou milhares de nós EC2 e instâncias ECS/EKS distribuídas em múltiplas AZs via protocolo NFSv4.

- Modos de Performance:

- General Purpose: Ideal para servidores web, CMS e ambientes de desenvolvimento onde a latência de cada operação de arquivo é crítica.

- Max I/O: Projetado para big data, processamento analítico e computação massivamente paralela onde o agregado de IOPS e throughput supera a necessidade de baixa latência individual.

- Modos de Throughput: Elastic (escala throughput automaticamente de acordo com picos de atividade, recomendado para cargas imprevisíveis), Bursting (escala com base no tamanho armazenado) e Provisioned (throughput fixo pré-definido).

- Gestão de Ciclo de Vida: Migração automatizada por Lifecycle Management para camadas EFS Infrequent Access (IA) e EFS Archive reduzindo custos em até 90%.


## Família Amazon FSx

Sistemas de arquivos totalmente gerenciados com compatibilidade total para motores de arquivos específicos do mercado corporativo e científico.

- Amazon FSx for Windows File Server: Sistema nativo Windows baseado em SMBv2/v3 e sistemas NTFS, com suporte a cotas de disco, deduplicação de dados, DFS Namespaces e integração com Microsoft Active Directory (AWS Managed AD ou Self-Managed AD).

- Amazon FSx for Lustre: Sistema de arquivos POSIX de alta performance projetado para cargas de HPC (High Performance Computing), aprendizado de máquina, renderização de vídeo e modelagem financeira. Integra-se nativamente e de forma bidirecional ao Amazon S3, importando metadados do bucket e sincronizando arquivos de volta sob demanda.

- Amazon FSx for NetApp ONTAP: Entrega todas as funcionalidades e protocolos do NetApp (NFS, SMB, iSCSI), compressão inline e snapshots avançados multiplataforma.

- Amazon FSx for OpenZFS: Sistema baseado no mecanismo de armazenamento ZFS de baixa latência e alto throughput, facilitando a migração de aplicações ZFS locais para a nuvem.


## Recursos de Performance no Amazon S3

- Multipart Upload: Particionamento de objetos para envio concorrente. É mandatório para uploads acima de 5 GB e altamente recomendado para qualquer arquivo acima de 100 MB, garantindo resiliência de rede e paralelismo.

- Byte-Range Fetches: Permite requisições HTTP paralelas para intervalos de bytes específicos (Range: bytes=x-y) de um mesmo objeto, maximizando o throughput de leitura e possibilitando leitura parcial de grandes arquivos.

- S3 Transfer Acceleration: Otimiza o envio global de dados via endpoints dedicados distribuídos nas Edge Locations do Amazon CloudFront, roteando o tráfego da borda até o bucket S3 através do backbone privado da AWS.


# 2. Diagramas de Arquitetura


## Diagrama 1 — Comparativo de Armazenamento EBS, EFS e FSx

```mermaid
flowchart TD
    A[Qual modelo de armazenamento?] --> B{Volume de bloco}
    B -- Sim --> EBS[Amazon EBS - zonal]

    A --> C{Sistema de arquivos NFS Linux compartilhado}
    C -- Sim --> EFS[Amazon EFS - regional/Multi-AZ]

    A --> D{Sistema especializado}
    D -- Windows SMB --> FSW[FSx for Windows File Server]
    D -- Lustre HPC --> FSL[FSx for Lustre]
    D -- NetApp ONTAP --> ONTAP[FSx for NetApp ONTAP]
    D -- OpenZFS --> ZFS[Amazon FSx for OpenZFS]
```


## Diagrama 2 — Seleção de Tipos de Volume Amazon EBS

```mermaid
flowchart TD
    A[EBS] --> B{SSD}
    B -- Uso geral --> GP[gp3 / gp2]
    B -- IOPS críticos --> IO[io2 / io2 Block Express]
    A --> C{HDD sequencial}
    C -- Throughput alto --> ST[st1]
    C -- Dados frios --> SC[sc1]
```


## Diagrama 3 — Otimização de Performance no Amazon S3

```mermaid
flowchart LR
    C[Cliente] --> K{Acesso}
    K -->|Arquivo grande| PART[Multipart Upload]
    K -->|Leitura aleatória| RANGE[Byte-Range Fetches]
    K -->|Usuários globais| TA[Transfer Acceleration]
    K -->|Cache| CF[CloudFront]
    PART --> S3[Amazon S3]
    RANGE --> S3
    TA --> S3
    CF --> S3
```


# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| Cenário de Negócio / Carga de Trabalho | Solução Arquitetural Recomendada | Decisão Arquitetural e Trade-offs |
| --- | --- | --- |
| Banco de dados relacional em EC2 exigindo 12.000 IOPS em volume de apenas 200 GB | Amazon EBS gp3 (ou io2 se exigir SLA de durabilidade de 99,999%) | gp3 desacopla IOPS e throughput do tamanho em disco. O uso de gp2 limitaria a taxa a 600 IOPS (3 IOPS/GB), exigindo superprovisionamento de disco para atingir a meta. |
| Frota web Linux em Auto Scaling Multi-AZ compartilhando uploads e arquivos de sessão | Amazon EFS (Elastic Throughput com EFS IA) | EBS é restrito a uma única AZ e não pode ser montado entre AZs. O FSx for Windows é inadequado e oneroso para clientes nativos Linux. |
| Aplicação corporativa Windows legada exigindo SMB, ACLs NTFS e Active Directory | Amazon FSx for Windows File Server (Multi-AZ) | Amazon EFS suporta apenas NFSv4/Linux e não oferece suporte nativo a permissões NTFS ou AD corporativo. |
| Cargas de HPC e Machine Learning lendo dataset de 50 TB no S3 com latência sub-milissegundo | Amazon FSx for Lustre vinculado ao bucket S3 | EFS não entrega a taxa de transferência paralela nem o tempo de acesso sub-milissegundo necessários; FSx for Lustre conecta-se nativamente ao bucket S3. |
| Usuários dispersos globalmente fazendo upload diário de arquivos de mídia de 10 GB para o S3 | S3 Multipart Upload combinado com S3 Transfer Acceleration | Uploads diretos para endpoints de região sofrem com degradação por latência transcontinental e falhas de rede; aceleração via CloudFront Edge otimiza a rota de rede. |


# 4. Boas Práticas nos 4 Pilares do Exame


## Segurança

- Criptografia em Repouso: Aplique chaves gerenciadas ou gerenciadas pelo cliente via AWS KMS (aws/ebs, aws/elasticfilesystem) em todos os volumes EBS, instâncias EFS e sistemas FSx.

- EFS Access Points: Utilize Access Points para impor um diretório raiz específico e forçar identidades de usuário POSIX (UID/GID), bloqueando o acesso de usuários root de instâncias clientes ao sistema de arquivos.

- Políticas de Endpoint: Combine S3 Bucket Policies com regras de controle para assegurar tráfego exclusivo via TLS 1.2+ (aws:SecureTransport) e links VPC Endpoints.


## Resiliência

- Snapshots Automatizados: Implemente políticas corporativas de snapshot para volumes EBS via Amazon Data Lifecycle Manager (DLM) ou AWS Backup com cópia entre contas e entre regiões.

- Implantações Multi-AZ: Selecione opções Multi-AZ nativas para Amazon EFS e FSx for Windows File Server, assegurando failover síncrono transparente entre diferentes zonas de disponibilidade sem intervenção manual.

- Multi-Attach e Clustered Systems: Utilize io2 Multi-Attach apenas com sistemas de arquivos clusterizados (ex.: GFS2, Oracle RAC) para mitigar riscos de corrupção concorrente.


## Performance

- Modernização para gp3: Migre sistematicamente volumes de geração anterior gp2 para gp3 para obter ganhos de até 20% de economia e garantia de IOPS dedicado sem dependência do tamanho alocado.

- Maximização de Throughput no S3: Utilize conexões simultâneas com Byte-Range Fetches para leitura paralela de grandes objetos e adote Multipart Upload para transferências resilientes.

- Alinhamento de EFS Throughput: Para cargas com padrões sazonais e de picos, adote Elastic Throughput para evitar limitações de burst baseadas no saldo de crédito de volume.


## Otimização de Custos

- Lifecycle Management no EFS: Configure regras de transição automática de arquivos frios para EFS Infrequent Access (IA) ou EFS Archive após 7, 14 ou 30 dias de inatividade.

- EBS st1/sc1 para Volumes Secundários: Utilize volumes magnéticos st1 para logs ou sc1 para dados de arquivamento em instâncias EC2, reduzindo drasticamente o custo por gigabyte.

- S3 Lifecycle Rules: Estabeleça transições graduais de dados para S3 Standard-IA, Glacier Instant Retrieval ou Deep Archive, combinadas à exclusão de multipart uploads incompletos (AbortIncompleteMultipartUpload).


# 5. Questões Comentadas no Estilo SAA-C03


## Questão 1

Uma empresa de engenharia executa simulações computacionais de alta performance (HPC) que processam mais de 50 TB de dados brutos armazenados em um bucket Amazon S3. Centenas de instâncias Amazon EC2 baseadas em Linux executam em paralelo e exigem acesso compartilhado a esse repositório de dados com latência de leitura sub-milissegundo e throughput de centenas de gigabytes por segundo. Os resultados computados devem ser persistidos novamente no bucket Amazon S3.

Qual solução de armazenamento atende aos requisitos com a maior performance e menor esforço operacional?

- A) Montar o bucket S3 diretamente nas instâncias EC2 utilizando a ferramenta de código aberto s3fs-fuse.

- B) Criar um sistema de arquivos Amazon EFS no modo Max I/O e sincronizar os dados do S3 utilizando scripts AWS DataSync diários.

- C) Criar um sistema de arquivos Amazon FSx for Lustre integrado diretamente ao bucket Amazon S3 como repositório de dados persistente.

- D) Provisionar volumes Amazon EBS io2 Block Express com recurso Multi-Attach ativado e vinculá-los às centenas de instâncias EC2.

Gabarito: C

Justificativa Detalhada:

- Alternativa A está incorreta: A utilização de drivers de terceiros como s3fs-fuse adiciona overhead de tradução de chamadas POSIX para REST API, não entregando latência de sub-milissegundo nem o paralelismo massivo necessário para cargas HPC.

- Alternativa B está incorreta: Embora o EFS atenda a ambientes Linux Multi-AZ, ele não é projetado para latências sub-milissegundo de throughput de centenas de GB/s exigidas por HPC; ademais, o uso de DataSync cria atrito operacional e atrasos na sincronização dos resultados com o S3.

- Alternativa C está correta: O Amazon FSx for Lustre é especificamente projetado para computação de alta performance e aprendizado de máquina. Ele possui integração nativa bidirecional com o Amazon S3, carregando os metadados e objetos sob demanda e sincronizando os arquivos de volta ao bucket com latência sub-milissegundo.

- Alternativa D está incorreta: O EBS Multi-Attach possui um limite estrito de até 16 instâncias EC2 simultâneas na mesma AZ, o que inviabiliza o atendimento a "centenas de instâncias", além de exigir um sistema de arquivos de cluster gerenciado pelo cliente.


## Questão 2

Uma instituição bancária está migrando um aplicativo legado executado em Windows Server para a nuvem AWS. A aplicação requer acesso concorrente a um sistema de arquivos compartilhado por múltiplas instâncias Amazon EC2 Windows distribuídas em duas Zonas de Disponibilidade. O sistema precisa suportar nativamente o protocolo SMB, listas de controle de acesso (ACLs) do NTFS e integrar-se a um domínio Active Directory existente gerenciado pelo AWS Directory Service.

Qual estratégia de armazenamento atende plenamente a esses requisitos arquiteturais?

- A) Provisionar um sistema de arquivos Amazon EFS com montagem Multi-AZ e mapear as unidades de rede nas instâncias Windows usando o cliente Samba.

- B) Implantar um sistema de arquivos Amazon FSx for Windows File Server configurado com implantação Multi-AZ e integrado ao AWS Managed Microsoft AD.

- C) Criar um volume Amazon EBS gp3 de grande capacidade montado simultaneamente nas instâncias EC2 através de Multi-Attach.

- D) Implantar instâncias EC2 executando Linux com servidores Samba dedicados configurados em cluster de alta disponibilidade sobre volumes EBS st1.

Gabarito: B

Justificativa Detalhada:

- Alternativa A está incorreta: O Amazon EFS é um sistema nativo NFSv4 focado em ecossistemas Linux; o suporte a sistemas Windows é restrito e não fornece integração nativa com recursos corporativos NTFS e AD.

- Alternativa B está correta: O Amazon FSx for Windows File Server oferece suporte nativo a SMB (v2.0 a 3.1.1), sistema de arquivos NTFS, integração transparente com o Microsoft Active Directory e oferece opção de implantação Multi-AZ com failover síncrono totalmente gerenciado.

- Alternativa C está incorreta: Volumes gp3 não oferecem suporte ao EBS Multi-Attach (exclusivo para io1 e io2). Além disso, o EBS Multi-Attach não suporta múltiplas instâncias em Zonas de Disponibilidade distintas (recurso puramente zonal).

- Alternativa D está incorreta: Embora tecnicamente possível, construir um cluster Samba manual sobre instâncias EC2 acarreta alto esforço operacional de manutenção, failover e configuração de alta disponibilidade, violando as melhores práticas do pilar de Eficiência Operacional.


# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero / Free Tier)


## Passo 1: Provisionamento e Análise de Desacoplamento no EBS gp3

- Acesse o console do Amazon EC2, navegue em Elastic Block Store > Volumes e clique em Create Volume.

- Selecione o tipo de volume General Purpose SSD (gp3) e defina o tamanho como 10 GiB.

- Observe que a interface permite manter a linha de base de 3.000 IOPS e 125 MB/s de Throughput independentemente da capacidade de 10 GiB.

- Escolha a mesma Zona de Disponibilidade da sua instância EC2 de laboratório e conclua em Create Volume.


## Passo 2: Criação de Amazon EFS com Elastic Throughput e Lifecycle

- No console da AWS, acesse o serviço Amazon EFS e clique em Create file system.

- Defina um nome identificador e selecione a sua VPC padrão (com suporte Multi-AZ ativado).

- Selecione Customize para visualizar as configurações avançadas:

- Throughput mode: Selecione Elastic.

- Lifecycle management: Altere a transição para Infrequent Access para 30 days since last access.

- Mantenha os Security Groups das Mount Targets permitindo a porta TCP 2049 (NFS) da sua rede local e conclua a criação.


## Passo 3: S3 Transfer Acceleration e Teste de Requisição Byte-Range

- No console do Amazon S3, selecione ou crie um bucket de teste.

- Acesse a aba Properties, localize a seção Transfer Acceleration e clique em Edit > Enable.

- Via AWS CLI em seu terminal, envie um arquivo de teste utilizando o endpoint de aceleração:

```bash
aws s3 cp amostra.dat s3://seu-bucket-teste/amostra.dat --endpoint-url https://s3-accelerate.amazonaws.com
```

- Teste uma requisição paralela de leitura com Byte-Range Fetch usando o utilitário curl:

```bash
curl -r 0-1048575 https://seu-bucket-teste.s3.amazonaws.com/amostra.dat -o fragmento_1MB.part
```


## Passo 4: Limpeza de Recursos (Cleanup)

- Desanexe e exclua o volume EBS gp3 de 10 GiB criado no Passo 1.

- No console do Amazon EFS, delete o sistema de arquivos provisionado confirmando o File System ID.

- Esvazie e delete o bucket de testes no Amazon S3 para assegurar ausência de custos residuais.


# 7. Legenda Simplificada dos Serviços AWS

| Serviço / Recurso AWS | Definição Rápida e Objetiva |
| --- | --- |
| Amazon EBS gp3 | Volume em bloco SSD balanceado que separa o provisionamento de IOPS e throughput da capacidade em disco. |
| Amazon EBS io2 / Block Express | Volume em bloco de altíssimo desempenho com 99,999% de durabilidade para bancos relacionais críticos. |
| EBS Multi-Attach | Recurso dos volumes io1/io2 que viabiliza a montagem concorrente em até 16 instâncias EC2 na mesma AZ. |
| Amazon EBS st1 / sc1 | Volumes de armazenamento magnético (HDD) de baixo custo para cargas sequenciais; não suportam boot. |
| Amazon EFS | Sistema de arquivos NFS gerenciado e elástico, montável concorrentemente em milhares de nós Linux Multi-AZ. |
| EFS Access Points | Pontos de entrada no EFS que impõem um diretório raiz seguro e aplicam identidade POSIX forçada (UID/GID). |
| EFS Lifecycle Management | Regras automatizadas para migrar arquivos inativos para as classes de custo reduzido EFS IA e EFS Archive. |
| FSx for Windows File Server | Armazenamento de arquivos compartilhado totalmente gerenciado baseado em SMB/NTFS e Active Directory. |
| FSx for Lustre | Sistema de arquivos POSIX otimizado para HPC e ML com taxa massiva de dados e sincronização direta com S3. |
| FSx for NetApp ONTAP | Serviço gerenciado que entrega o conjunto de ferramentas e protocolos corporativos da NetApp na AWS. |
| FSx for OpenZFS | Sistema de arquivos ZFS escalável gerenciado pela AWS para aplicações Linux de baixa latência. |
| S3 Multipart Upload | Protocolo de transferência que divide arquivos em múltiplos blocos enviados em paralelo ao Amazon S3. |
| S3 Byte-Range Fetches | Mecanismo HTTP Range que faz o download paralelo de frações específicas de bytes de um objeto S3. |
| S3 Transfer Acceleration | Otimização de uploads e downloads para S3 roteando o tráfego pelas Edge Locations do CloudFront. |


# 8. Referências Oficiais da Documentação AWS

- Guia do Exame AWS SAA-C03 — Guia estrutural oficial com detalhes do Domínio 3 e objetivos de avaliação.

- Amazon EBS User Guide — Especificações de volumes gp3, io2 Block Express e restrições de Multi-Attach.

- Amazon EFS User Guide — Modos de Throughput, EFS Mount Targets e integração via Security Groups.

- Amazon FSx Documentation — Guias completos de implementação para Windows File Server, Lustre, ONTAP e OpenZFS.

- Optimizing Amazon S3 Performance — Diretrizes de Throughput, limites por prefixo, Multipart Upload e Transfer Acceleration.


# 9. Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)

| Camada OSI | O Que a Camada Enxerga | Protocolos e Padrões Principais | Serviços e Componentes AWS Relacionados |
| --- | --- | --- | --- |
| L7 - Aplicação | Dados da aplicação, chamadas de API, autenticação e URLs | HTTP, HTTPS, DNS, NFS, SMB, FTP, SSH | Application Load Balancer (ALB), Amazon API Gateway, AWS WAF, Amazon CloudFront, S3 API, Amazon EFS, FSx |
| L6 - Apresentação | Formatação, serialização e criptografia de dados | TLS, SSL, JSON, XML, JPEG, gzip | Gerenciamento de certificados no AWS Certificate Manager (ACM), criptografia SSL/TLS em ALBs e CloudFront |
| L5 - Sessão | Canais de comunicação contínuos e sessões ativas | RPC, NetBIOS, PPTP, SOCKS | Gerenciamento de conexões persistentes em Classic/Network Load Balancers, sessões NFS/SMB de EFS e FSx |
| L4 - Transporte | Portas lógicas de origem/destino e controle de fluxo | TCP, UDP | Network Load Balancer (NLB), Security Groups (regras por porta/protocolo), AWS Global Accelerator |
| L3 - Rede | Endereços IP lógicos e rotas lógicas entre redes | IPv4, IPv6, ICMP, IPsec, BGP | AWS VPC, Tabelas de Roteamento, Internet Gateway, NAT Gateway, Transit Gateway, AWS Direct Connect, Network ACLs |
| L2 - Enlace | Endereços físicos (MAC Addresses) e quadros de rede (Frames) | Ethernet (802.3), ARP, VLANs (802.1Q) | Interfaces de Rede Elásticas (ENI), sub-redes da VPC, agregação de links (LAG) no Direct Connect |
| L1 - Física | Sinais elétricos, pulsos ópticos, cabos e racks | Conectores ópticos, fibra monomodo/multimodo | Racks físicos dos AWS Data Centers, portas de conexão cross-connect dedicadas no AWS Direct Connect |
