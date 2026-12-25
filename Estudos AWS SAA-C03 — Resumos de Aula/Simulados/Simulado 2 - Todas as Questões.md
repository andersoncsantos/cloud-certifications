# Solutions Architect Associate (SAA-C03) - 2 - Resultados

> **Resumo:** Tentativa 6 Todos os domínios Todos os domínios · 65 todos · 40 correto · 25 incorreto · 0 ignorado

## Pergunta 1

Uma organização armazena snapshots de backups de bancos de dados em buckets do S3. Em conformidade com as diretrizes da área de segurança, foi iniciado um processo de criptografia no lado do servidor em repouso para reforçar a proteção dos dados.

Qual método permite que cada objeto seja criptografado com uma chave exclusiva e gerenciada pelo próprio S3?

**Resposta correta:** SSE-S3

**Explicação geral:** Correta

SSE- S3 , o  S3 criptografa cada objeto com uma chave exclusiva gerenciada pelo S3. O cliente só envia o arquivo, e o S3 se encarrega das chaves e da criptografia

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/UsingServerSideEncryption.html

Incorretas

SSE- C , o cliente envia a chave e o arquivo para criptografia

SSE- KMS, o cliente envia o arquivo e a chave é gerada pelo Key Management Service

AES-256 é um algorítimos de criptografia, é a abreviação de Advanced Encryption Standard(Padrão Avançado de Criptografia). É usada pelo governo americano para criptografar dados confidenciais. O AES também é usado por indivíduos e empresas para bloquear informações classificadas ou valiosas.

https://docs.aws.amazon.com/pt_br/crypto/latest/userguide/concepts-algorithms.html

---

## Pergunta 2

Com o intuito de permitir o acesso ao website para as contas de um banco digital na internet, uma Arquiteta de Soluções precisa instalar mecanismos para proteger os dados em trânsito dos clientes. Será essencial habilitar a criptografia SSL/TLS e o protocolo HTTPS durante a integração com o CloudFront.

Quais etapas devem ser seguidas para implementar esse tipo de mecanismo de segurança entre o cliente e o CloudFront?

**Resposta correta:** Acessar o Console da AWS; Solicitar ou importar um certificado no serviço ACM; Copiar o ARN do certificado após a aprovação; Ir ao Console do CloudFront; Selecionar a distribuição desejada; Configurar SSL; Escolher o certificado ACM utilizando o ARN copiado;

**Explicação geral:** Correta

O AWS Certificate Manager é um serviço que permite provisionar, gerenciar e implantar facilmente certificados Secure Sockets Layer (SSL)/Transport Layer Security (TLS) para uso com os serviços da AWS e os recursos internos conectados. Os certificados SSL/TLS são usados para proteger comunicações de rede e estabelecer a identidade de sites na Internet e de recursos em redes privadas. O AWS Certificate Manager elimina processos manuais demorados como compra, upload e renovação de certificados SSL/TLS. Com o AWS Certificate Manager, você pode solicitar rapidamente um certificado, implantá-lo nos recursos da AWS, como Elastic Load Balancers, distribuições do Amazon CloudFront e APIs no Amazon API Gateway, e deixar que o AWS Certificate Manager administre as renovações de certificados. O serviço também permite criar certificados privados para recursos internos e centralizar o gerenciamento do ciclo de vida dos certificados.

https://aws.amazon.com/pt/certificate-manager/faqs/

Incorretas

O AWS Key Management Service (KMS) é um serviço que permite criar e gerenciar chaves de criptografia para proteger dados na AWS. Embora seja ideal para gerenciar chaves usadas em serviços AWS, o KMS não é apropriado para criptografar dados diretamente entre clientes e o CloudFront. Isso ocorre porque o KMS é destinado principalmente para uso interno na AWS, e sua aplicação direta em comunicações entre clientes e o CloudFront seria impraticável e ineficiente. Em vez disso, para criptografar dados em trânsito entre clientes e o CloudFront, é recomendável utilizar certificados SSL/TLS, normalmente gerenciados pelo AWS Certificate Manager (ACM), proporcionando uma solução mais adequada e segura.

---

## Pergunta 3

O produto central de uma empresa consiste em um sistema de armazenamento de contratos digitais. A principal prioridade é assegurar a segurança desses contratos no S3.

Sobre os tipos de criptografia existentes neste serviço, qual é a opção que contem, respectivamente, as finalidades para: gerenciar a chaves, receber a chave mas não gerenciar, impedir que o administrador do S3 descriptografe os dados?

**Resposta correta:** SSE-S3, SSE-C, SSE KMS

**Explicação geral:** Correta:

SSE-S3

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/specifying-s3-encryption.html

SSE-C

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/specifying-s3-encryption.html

SSE KMS

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/specifying-kms-encryption.html

---

## Pergunta 4

Uma fintech possui uma aplicação com serviços implantados em instâncias de uma rede virtual privada e que precisam enviar dados para um orgão regulador do governo através de IPV4.

Para atender esse requisito, quais serviços devem ser implementados na VPC?

**Resposta correta:** Gateway NAT

**Explicação geral:** Correta

Gateway NAT

Um gateway NAT é um serviço de Network Address Translation (NAT – Conversão de endereços de rede). Você pode usar um gateway NAT para que as instâncias em uma sub-rede privada possam se conectar a serviços fora da VPC, mas os serviços externos não podem iniciar uma conexão com essas instâncias. É uma solução plausível e segura para o cenário apresentado.

O gateway NAT substitui o endereço IP de origem das instâncias pelo endereço IP do gateway NAT. Para um gateway NAT público, esse é o endereço IP elástico do seu gateway NAT. Para um gateway NAT privado, esse é o endereço IP privado do gateway NAT. Ao enviar tráfego de resposta para as instâncias, o dispositivo de NAT converte os endereços de volta para o endereço IP de origem inicial

https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/vpc-nat-gateway.html

Incorretas

NACL é a lista que pode servir de camada adicional de segurança para controlar o tráfego de dados das suas subredes.

DataSync é o serviço utilizado para sincronizar os dados entre a sua infra on premisse e a sua infra virtual da AWS.

Snow Ball é o serviço utilizado para migração dos seus dados em meio físico da sua infra on premisse para usa infra da AWS.

---

## Pergunta 5

Uma empresa que opera apenas em horário comercial precisa revisar os custos de seus servidores durante os fins de semana, quando o uso é menor e os custos são reduzidos.

Levando em conta o ciclo de vida das instâncias EC2, quais estados devem ser levados em consideração para calcular os custos?

(Selecione 2 alternativas)

**Respostas corretas:**
- **Stopping (preparing to stop-hibernate)**
- **Running**

**Explicação geral:** Correta

Os estados que geram cobrança no EC2 são "Running" e "Stopping (to Stop Hibernate)", pois nestes casos as instâncias estão ativas ou em transição para hibernação, consumindo recursos.

Incorretas

Por outro lado, os estados "Pending", "Stopping (to Stopped)", "Stopped", "Shutting-down" e "Terminated" não resultam em custos, já que as instâncias estão inativas ou sendo encerradas.

Nota

Cada um desses estados reflete a condição operacional do servidor e é importante compreendê-los, não apenas do ponto de vista de custo, mas também para entender o comportamento da instância em diferentes cenários. No link fornecido, há uma tabela detalhada com as comparações entre os estados e seus impactos.

EC2 - Alterações no estado da instância

---

## Pergunta 6

Uma startup planeja implementar novos aplicativos em uma infraestrutura totalmente baseada na AWS. O primeiro passo será configurar uma rede isolada para que a equipe de desenvolvimento possa fazer o deploy das aplicações.

Quais declarações são corretas em relação ao processo de criação de redes na AWS?

(selecione 3 alternativas)

**Respostas corretas:**
- **Toda conta criada após 04.12.2013 tem uma default VPC .**
- **Toda default VPC tem uma Subnet default em cada zona de disponibilidade.**
- **Qualquer VPC criada pelo cliente é considerada uma nondefault VPC**

**Explicação geral:** Correta

Ao criar uma nova conta AWS, uma VPC padrão (default) e suas sub-redes são automaticamente geradas, facilitando a implantação de recursos sem que o cliente precise ter um conhecimento profundo de redes ou infraestrutura. Essas redes são automaticamente sugeridas quando o cliente lança uma instância EC2, proporcionando uma opção pronta para uso.

O cliente, no entanto, tem a flexibilidade de utilizar essa VPC padrão ou optar por criar suas próprias VPCs personalizadas, adequadas às suas necessidades específicas. Além disso, é possível deletar a VPC padrão e recriá-la se necessário.

Qualquer VPC que o cliente crie manualmente será considerada uma VPC não padrão (non-default), oferecendo maior controle e customização sobre a configuração da rede e sub-redes, como políticas de segurança, roteamento e conectividade.

VPCs Padrão

Incorretas

Como a VPC padrão e suas subnets são automaticamente criadas quando uma nova conta AWS é configurada, as opções que sugerem que o cliente deve criar uma VPC ou subnets desde o início para lançar recursos não são corretas. Essas redes padrão já estão disponíveis e prontas para uso, permitindo que o cliente lance serviços, como instâncias EC2, sem necessidade de configuração de rede adicional. No entanto, o cliente ainda tem a opção de personalizar a infraestrutura criando novas VPCs e subnets, mas isso não é um requisito para começar a usar a AWS.

---

## Pergunta 7

Uma empresa necessita integrar sua rede privada on-premises com a rede virtual da AWS, priorizando baixa latência, maior largura de banda e criptografia no tráfego de dados.

Qual alternativa oferece a solução ideal para esses requisitos?

**Resposta correta:** Direct Connect(DX) + VPN IPSec

**Explicação geral:** Correta

A combinação do Direct Connect com a VPN traz os benefícios dos dois tipos de conexão. Enquanto o Direct Connect cria uma conexão física e dedicada para os dados trafegarem pela infraestrutura da AWS. O VPN implementa a criptografia de dados.

https://docs.aws.amazon.com/pt_br/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-vpn.html

Incorretas

O Direct Connect não faz a criptografia dos dados.

A VPN não apresenta baixa latência uma vez que, sozinha, usa a internet pública

VPC Peering é utilizada para conectar duas VPCs.

---

## Pergunta 8

Uma startup especializada em podcasts de tecnologia utiliza o CloudFront para melhorar a performance e reduzir o tempo de resposta em suas transmissões. No entanto, após atualizar um dos episódios no S3 de origem, foi percebido que alguns usuários ainda estavam ouvindo a versão antiga do podcast, pois a atualização não foi devidamente refletida no CloudFront.

Qual ação um Arquiteto de Soluções deve tomar para resolver essa questão?

**Resposta correta:** Criar um registro para invalidar o arquivo na Distribuição do CloudFront.

**Explicação geral:** Correta

O Amazon CloudFront e o Amazon S3 trabalham juntos para otimizar a entrega de conteúdo na web. O S3 armazena os arquivos, como imagens, vídeos ou podcasts, enquanto o CloudFront os distribui através de uma rede global de servidores em Edge Locations. Isso reduz a latência e melhora o desempenho ao entregar os dados do ponto mais próximo ao usuário. Além disso, o CloudFront pode armazenar em cache os arquivos do S3, aumentando a eficiência e escalabilidade da entrega de conteúdo.

O tempo de cache padrão dos arquivos no CloudFront é de 24 horas, o que pode gerar a impressão de que uma atualização não foi aplicada, já que os usuários continuam acessando a versão anterior. No entanto, é possível ajustar esse tempo de cache para mais ou menos, dependendo das necessidades. Além disso, existe a opção de invalidar o cache de forma imediata, inserindo o arquivo na lista de invalidação. Quando um arquivo é adicionado a essa lista, ele é removido de todas as Edge Locations (pontos de presença), forçando a substituição pela versão atualizada na próxima requisição dos usuários.

https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html (inglês)

Incorretas

Criar uma nova distribuição para resolver isso duplicaria o que está implementado e não é viável.

Mesmo se o S3 fosse a origem do CloudFront associado, mexer no versionamento não resolveria o problema.

Não existe configuração de versionamento na distribuição do CloudFront

---

## Pergunta 9

Uma empresa gera uma quantidade considerável de arquivos de dados em seu ambiente local e deseja transferi-los para a AWS para utilizar em seus modelos de aprendizado de máquina (machine learning). O DataSync é um serviço de transferência de dados online que simplifica, automatiza e acelera o movimento de dados entre sistemas de armazenamento locais e serviços de armazenamento na AWS.

Quais serviços estão habilitados como destinos para esse processo?

(selecione 3 alternativas)

**Respostas corretas:**
- **FSx**
- **EFS**
- **S3**

**Explicação geral:** Correta

O DataSync pode copiar dados entre:

Servidores de arquivos Network File System (NFS)

Servidores de arquivos do Server Message Block (SMB)

Hadoop Distributed File System (HDFS)

Armazenamento de objetos no local (autogerenciado)

Dispositivos da família Snow

Amazon Simple Storage Service S3

Sistemas de arquivos do EFS

Servidor de arquivos do Amazon FSx para Windows

Sistemas de arquivos do

Sistemas de arquivos do FSx for Lustre

https://docs.aws.amazon.com/pt_br/datasync/latest/userguide/what-is-datasync.html#use-cases

Incorretas

O AWS Database Migration Service (AWS DMS) ajuda você a migrar bancos de dados para a AWS de modo rápido e seguro. O DataSync migra arquivos de dados.

O EBS é um serviço de volumes para guardar dados, mas não está habilitado para este processo.

---

## Pergunta 10

Um Arquiteto de Soluções precisa implementar uma solução que poderá escalar entre 2 e 10 instâncias EC2. As instâncias deverão ter as mesmas configurações, estarem associadas aos mesmos pares de chaves (keys pars) e serem inseridas no mesmo grupo de segurança (Security Groups).

Qual item pode ser utilizado para criar e versionar modelos de inicialização para atender essas necessidades para esse e outros casos de usos?

**Resposta correta:** Launch Template - Modelo de Execução

**Explicação geral:** Correta

Com o Launch Template (Modelo de Execução )você pode criar e versionar um modelo de execução que contenha informações de configuração para executar uma instância. Você pode usar os modelos de inicialização para armazenar parâmetros de inicialização de modo que não precise especificá-los toda vez que iniciar uma instância. Por exemplo, um modelo de execução pode conter o ID da AMI, o tipo de instância e as configurações de rede que você geralmente usa para executar instâncias. Com o versionamento é possível você lançar a partir de vários modelos incrementados.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/ec2-launch-templates.html

Incorretas

Com o Launch Configured (Configurações de Execução) você pode criar um modelo de execução que contenha informações de configuração para executar uma instância. Você pode usar os modelos de inicialização para armazenar parâmetros de inicialização de modo que não precise especificá-los toda vez que iniciar uma instância. Por exemplo, um modelo de execução pode conter o ID da AMI, o tipo de instância e as configurações de rede que você geralmente usa para executar instâncias. É igual ao LT, porém não pode ser versionado.

https://docs.aws.amazon.com/pt_br/autoscaling/ec2/userguide/create-launch-config.html

Uma Imagem de máquina da Amazon (AMI) fornece as informações necessárias para iniciar uma instância. O AMI faz parte do processo mas não contempla todas as configurações, principalmente as externas a máquina, como Security Groups e chaves.

Uma lista de controle de acesso (ACL) à rede é uma camada de segurança opcional para sua VPC que funciona como firewall para controlar o tráfego de entrada e saída de uma ou mais sub-redes. Você pode configurar Network ACLs com regras semelhantes às dos grupos de segurança a fim de adicionar uma camada extra de segurança à sua VPC

---

## Pergunta 11

Uma falha recorrente foi identificada em um sistema durante o horário de pico de login, às 10h da manhã. Embora uma estratégia de Auto Scaling resolva automaticamente o problema provisionando mais recursos alguns minutos após o início da falha, ela não elimina a ocorrência nos primeiros momentos das requisições.

Quais procedimentos um Arquiteto de Soluções poderia efetuar, de maneira ágil e econômica para eliminar esse tipo de problema?

**Resposta correta:** Acessar o Console do Auto Scaling. Criar uma política de escalabilidade programada definindo horários e ações desejadas, e, em seguida, aplicar a política ao seu Auto Scaling Group.

**Explicação geral:** Correta

A escalabilidade programada, ou Auto Scaling programado, proporciona a capacidade de agendar a modificação do número de instâncias em um Auto Scaling Group em momentos específicos. Por exemplo, você pode programar o aumento ou a diminuição do número de máquinas momentos antes de um pico de carga previsto, como às 9h50.

Ao utilizar essa funcionalidade, você configura políticas de escalabilidade programada que definem a quantidade de instâncias desejada e os horários específicos em que essas alterações devem ocorrer. Isso permite ajustar dinamicamente a capacidade de sua infraestrutura de acordo com padrões de demanda previsíveis, otimizando a utilização de recursos e garantindo uma performance eficiente em períodos de maior atividade. Essa abordagem é valiosa para otimizar custos e garantir a disponibilidade adequada durante horários críticos.

https://docs.aws.amazon.com/pt_br/autoscaling/ec2/userguide/ec2-auto-scaling-scheduled-scaling.html

Incorretas

A escalabilidade dinâmica no Auto Scaling Group (ASG) refere-se à capacidade automática de ajustar o número de instâncias em resposta às mudanças na carga de trabalho. O ASG monitora métricas, como uso da CPU, e toma ações automáticas, adicionando instâncias em picos de demanda e removendo em períodos de menor atividade. Essa abordagem assegura uma adaptação ágil e eficiente da infraestrutura às variações na demanda, proporcionando uma performance consistente e otimizando o uso de recursos, recomendada para horários de pico que variam.

O Application Load Balancer (ALB) é frequentemente utilizado em conjunto com o Auto Scaling Group (ASG) para distribuir o tráfego entre as instâncias escaláveis. No entanto, o ALB em si não é responsável pela funcionalidade de escalabilidade automática; essa tarefa é realizada pelo ASG.

---

## Pergunta 12

O EC2 oferece uma ampla seleção de tipos de instâncias otimizadas para atender a diferentes casos de uso. Os tipos consistem em várias combinações de CPU, memória, armazenamento e capacidade de rede e oferecem flexibilidade de escolha da composição adequada de recursos para os seus aplicativos.

Quais são as categorias existentes neste serviço?

(selecione 3 alternativas)

**Respostas corretas:**
- **Computação Acelerada**
- **Otimizada para computação**
- **Otimizada para memória**

**Explicação geral:** Correta

As categorias existentes são: Uso geral, Otimizada para computação, Otimizada para memória, Otimizada para o armazenamento, Computação acelerada.

Existe uma quantidade grande de tipos de instância. O nome dos tipos é divido em duas partes

Ex. rd5.large. A primeira parte indica a família e as capacidades e a segunda indica o tamanho.

Incorretas

As demais categorias são utilizadas para classificar os discos EBS que podem estar anexados.

IOPS Provisionado e HDD otimizado para taxa de transferência

---

## Pergunta 13

Uma empresa deu início ao processo de migração para a AWS e requer treinamento para todos os seus colaboradores.

De que maneira um Arquiteto de Soluções pode colaborar na definição e explicação do conceito de conta?

**Resposta correta:** Uma conta é um container de usuários e recursos de infraestrutura

**Explicação geral:** Correta

Uma conta da AWS é um container de usuários e recursos de infraestrura.

Para abrir uma conta é necessário um e-mail e um cartão de crédito para cobrança.

Toda conta possui um usuário principal chamado usuário raiz (Accout Root Users), que é recomendado apenas para os primeiros usos e configurações, uma vez que possui acesso irrestrito a todos os serviços.

Para a inclusão de novos usuário deve-se utilizar o AWS IAM que disponibiliza várias ferramentas para gerenciamento de usuários, grupos e roles (permissões associadas a recursos).

Para uma implementação segura e resiliente recomenda-se a criação de uma conta por ambiente. (desenvolvimento, teste, produção).

https://aws.amazon.com/pt/account/

Incorretas

O detalhamento dos custos da infraestrutura consumida é feito pelo AWS Cost Explorer, um serviço de custo que está presente em todas as contas.

As demais opções estão incompletas, pois uma conta abrange usuários e recursos de infraestrutura.

---

## Pergunta 14

O CEO de uma startup requisitou a incorporação do AWS Config em sua conta para fins de auditoria. Esse serviço impede que alterações não planejadas na infraestrutura representem um risco para o negócio.

Quais características são encontradas neste serviço? (selecione 3 alternativas)

Gera log de chamadas de APIs de todos os serviços

**Respostas corretas:**
- **Audita mudança de acordo com padrões de conformidade**
- **Registra todas as mudanças que ocorrem em recursos monitorados**
- **Geram notificações para o SNS quando mudanças ocorrem (se desejado)**

**Explicação geral:** Corretas

O AWS Config fornece uma visão detalhada da configuração dos recursos da AWS em sua conta da AWS. Isso inclui como os recursos estão relacionados um com o outro e como eles foram configurados no passado, de modo que você possa ver como os relacionamentos e as configurações foram alterados ao longo do tempo.

Com o serviço é possível:

Avaliar as configurações de recursos da AWS para as configurações desejadas.

Obter um snapshot das configurações atuais dos recursos com suporte, associados à sua conta da AWS.

Recuperar configurações de um ou mais recursos existentes em sua conta.

Recuperar históricos de configuração de um ou mais recursos.

Receber uma notificação sempre que um recurso é criado, modificado ou excluído.

Exibir relacionamentos entre recursos. Por exemplo, você pode querer encontrar todos os recursos que usam um determinado grupo de

segurança.

AWS Config

Incorretas

O AWS Config não impede que alterações sejam feitas, apenas monitora, registra a log e notifica.

AWS CloudTrail é um serviço AWS que lhe permite administrar, manter-se compatível e realizar auditorias operacionais e de risco na sua conta AWS. As ações realizadas por um usuário, uma função ou um serviço da AWS são registradas como eventos no CloudTrail. É usado para auditoria na interação dos usuários, não das configurações.

---

## Pergunta 15

Um sistema de workflow de aprovação de contratos requer o envio de e-mails aos requisitantes apenas em caso de cancelamento durante o processo.

Para uma implementação orientada a eventos, filtro de mensagens e envio de e-mails aos administradores do sistema, qual sequência de serviços é mais adequada?

**Resposta correta:** SNS, SQS, Lambda, SES

**Explicação geral:** Correta

SNS - Para publicar o evento num tópico.

SQS - Para assinar o tópico e filtrar as mensagens de cancelamento.

Lambda - Para receber a mensagem e montar as informações do e-mail.

SES - Para enviar o e-mail.

O processo poderia ser mais simples somente utilizando o sqs ou sns para receber a mensagem de erro, entretanto, o sns e o sqs tem funções diferentes aqui. Todos os eventos que acontecerem no sistema serão publicados no tópico, o sqs irá filtrar somente os que estão relacionados ao erro no workflow e alimentará uma lambda para montar o e-mail e postar no SES para envio.

Incorreta

As outras opções não apresentam uma arquitetura que atenda os requisitos e funções.

---

## Pergunta 16

Uma empresa tem o objetivo de transferir alguns aplicativos administrativos para a AWS.

Considerando a busca por um equilíbrio entre preço e desempenho, qual volume EBS é aconselhável para essa migração?

**Resposta correta:** SSD

**Explicação geral:** Correta

Finalidade geral (SSD) — fornece um equilíbrio entre preço e performance. Recomendamos esses volumes para a maioria das workloads

Incorretas

Provisioned IOPS SSD fornece alta performance para workloads de missão crítica, de baixa latência ou de alta taxa de transferência.

HDD otimizado para taxa de transferência: um HDD de baixo custo criado para workloads acessadas com frequência e com altas taxas de transferência.

IO2 EBS Block Express é a próxima geração de arquitetura de servidor de armazenamento do Amazon EBS. Ele foi construído com o objetivo de atender aos requisitos de performance das aplicações com uso intensivo de E/S mais exigentes que são executados em instâncias do Amazon EC2 baseadas em Nitro

---

## Pergunta 17

O AWS Storage Gateway conecta um dispositivo de software local a um armazenamento em nuvem para oferecer uma integração perfeita e segura entre um ambiente de TI local e a Infraestrutura de armazenamento da AWS.

Onde um Arquiteto de Soluções pode arquivar os dados de backup no GLACIER ou no DEEP_ARCHIVE de forma econômica e durável?

**Resposta correta:** Tape Gateway

**Explicação geral:** Correta

Um gateway de fita (Tape Gateway) fornece armazenamento em fita virtual com suporte da nuvem. O gateway de fita é implantado no seu ambiente no local como uma VM em execução no hipervisor VMware ESXi, KVM ou Microsoft Hyper-V.

Com um gateway de fita, você pode arquivar de forma econômica e durável os dados de backup no GLACIER ou no DEEP_ARCHIVE

https://docs.aws.amazon.com/pt_br/filegateway/latest/files3/GettingStartedSelectGatewayType-file.html

Incorretas

O File Gateway oferece suporte a uma interface de arquivo no Amazon Simple Storage Service (Amazon S3) e combina um serviço e um dispositivo de software virtual. Ao usar essa combinação, você pode armazenar e recuperar objetos no Amazon S3 por meio de protocolos de arquivo padrão do setor, como o Network File System (NFS) e Server Message Block (SMB).

O FSx File Gateway (FSx File) é um novo tipo de gateway de arquivos que fornece baixa latência e acesso eficiente aos compartilhamentos de arquivos do Amazon FSx for Windows File Server na nuvem a partir de sua instalação local.

O gateway de volume fornece volumes de armazenamento de backup em nuvem que você pode montar como dispositivos Internet Small Computer System Interface (iSCSI) em seus servidores de aplicativos locais

---

## Pergunta 18

A legislação à qual uma empresa está sujeita impõe requisitos de conformidade e continuidade, os quais determinam que todos os arquivos de clientes devem ser armazenados em buckets do S3 em mais de uma região. A replicação entre regiões (Cross Region Replication) é utilizada para copiar objetos entre buckets do Amazon S3 em diferentes regiões.

Qual característica do serviço deve ser ativada para permitir essa replicação?

**Resposta correta:** Versionamento

**Explicação geral:** Correta

Para realizar a replicação entre regiões (Cross-Region Replication) no Amazon S3, é necessário que tanto o bucket de origem quanto o de destino tenham o versionamento habilitado. Além disso, o proprietário do bucket de origem deve ter as Regiões da AWS de origem e de destino habilitadas em sua conta. Da mesma forma, o proprietário do bucket de destino deve ter a região de destino habilitada para a conta. Essas configurações são cruciais para garantir a consistência e a replicação eficaz de objetos entre diferentes regiões no Amazon S3.

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/replication.html

Incorretas

Inteligente Tiering é uma classe de uso do S3

Multi-part upload é o processo que particiona os arquivos para fazer o envio para o S3.

Events são ações disparadas após a finalização de algum processo no S3: criação, atualização, deleção.

---

## Pergunta 19

Uma empresa necessita ter um controle mais rigoroso sobre as chaves de criptografia utilizadas nos serviços dentro de sua VPC.

Qual serviço permite gerar e usar chaves de criptografia em um hardware validado pelo FIPS 140-2 nível 3 dentro de sua própria VPC?

**Resposta correta:** CloudHSM

**Explicação geral:** Correta

O AWS CloudHSM é um Hardware Security Module (HSM – Módulo de segurança de hardware) baseado na nuvem que permite gerar e usar facilmente suas próprias chaves de criptografia na Nuvem AWS. Com o CloudHSM, você pode gerenciar suas próprias chaves de criptografia usando HSMs validados pelo FIPS 140-2 nível 3. O CloudHSM oferece a flexibilidade de integrar-se aos seus aplicativos usando APIs padrão do setor, como bibliotecas Microsoft CryptoNG (CNG), PKCS#11 e Java Cryptography Extensions (JCE)

https://aws.amazon.com/pt/cloudhsm/

Incorretas

O AWS Certificate Manager é um serviço que permite provisionar, gerenciar e implantar facilmente certificados Secure Sockets Layer (SSL)/Transport Layer Security (TLS).

Usar a criptografia de servidor com chaves de criptografia fornecidas pelo cliente (SSE-C) permite definir suas próprias chaves de criptografia. A solução aqui está virtualizada, não em hardware, que é o caso do CloudHSM.

O AWS Key Management Service (AWS KMS) é um serviço que combina hardware e software seguros e altamente disponíveis para fornecer um sistema de gerenciamento de chaves dimensionado para a nuvem, é totalmente gerenciado pela AWS.

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/UsingKMSEncryption.html

---

## Pergunta 20

Um Arquiteto de Soluções hospedou diversas instâncias EC2 numa rede privada para suportar a carga de um sistema de missão crítica de sua empresa. A fim de manter um alto nível de disponibilidade desta infraestrutura, precisa ser tempestivo para detectar problemas que podem ser resolvidos exclusivamente por ele ou por sua equipe.

Qual procedimento pode ser utilizada neste processo?

**Resposta correta:** Implementar verificação do status da instância, habilitar o cloudWatch para monitorar esse status e enviar um email via SES.

**Explicação geral:** Correta

A AWS fornece várias ferramentas que você pode usar para monitorar o Amazon EC2. É possível configurar algumas dessas ferramentas. As verificações de status ( status checks ) podem ser configuradas pra isso.

A verificação do status da instância detecta problemas que exigem seu envolvimento para correção. Quando ocorre uma falha em uma verificação de status da instância, normalmente, você precisará resolver o problema por conta própria (por exemplo, reinicializando a instância ou fazendo modificações no sistema operacional). A essa verificação você poderá associar o CloudWatch para monitorá-la e enviar o e-mail através do SES quando acontecer uma falhar.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/monitoring_automated_manual.html

Incorretas

A verificação do status do sistema monitora as instâncias a fim de garantir que elas estejam funcionando corretamente. Essas verificações detectam problemas com sua instância que exigem a participação da AWS para corrigi-los. Quando ocorre uma falha em uma verificação de status do sistema, você pode optar por esperar a AWS corrigir o problema ou resolvê-lo por conta própria (por exemplo, interrompendo e reiniciando ou encerrando e substituindo uma instância).

O SNS é utilizado para enviar notificações, útil para integrar com sistemas de comunicação como Slack e outros.

---

## Pergunta 21

Uma empresa utiliza o Amazon Redshift para atividades de Business Intelligence (BI) voltadas para a área de vendas. O data warehouse do Amazon Redshift é composto por um conjunto de recursos computacionais chamados de nós, que são organizados em um grupo chamado de cluster.

Quais são as principais características desse serviço?

(selecione 3 alternativas)

**Respostas corretas:**
- **OLAP (baseado em coluna)**
- **Pago pelo uso**
- **interface SQL-like e conexão JDBC/ODBC**

**Explicação geral:** Correta

Amazon Redshift é um serviço de data warehouse totalmente gerenciado pela AWS, projetado para operar em escala de petabytes, permitindo que as empresas armazenem e analisem grandes volumes de dados com alta performance. Ele é otimizado para cargas de trabalho OLAP (Processamento Analítico Online), tornando-o ideal para processos de Business Intelligence (BI) e análise de dados complexos.

Entre suas características, o Redshift armazena os dados em um formato orientado a colunas, o que acelera as consultas analíticas, especialmente em grandes datasets. O serviço também oferece uma interface SQL-like, permitindo que os usuários interajam com ele de maneira familiar, e suporta conexões por meio de JDBC/ODBC, o que facilita a integração com diversas ferramentas de BI e ETL.

O Redshift possui uma estrutura de pagamento baseada no uso, o que significa que você paga apenas pelos recursos que consome, seja em termos de armazenamento ou processamento.

Além disso, o Redshift Spectrum permite executar consultas diretamente sobre dados armazenados no Amazon S3, sem a necessidade de movê-los para o cluster Redshift, possibilitando análises de dados estruturados e não estruturados. O Redshift também oferece suporte a Federated Query, permitindo realizar consultas em bancos de dados externos, como RDS e Aurora, ampliando a flexibilidade e integração de dados em diferentes fontes.

Amazon RedShift

Incorretas

O Amazon Redshift é uma solução de data warehouse baseada em servidor, e esses servidores são alocados dentro de uma VPC (Virtual Private Cloud), garantindo segurança e isolamento na rede. Ele utiliza uma arquitetura orientada a colunas, o que o torna otimizado para consultas analíticas em grandes volumes de dados (OLAP), diferente dos bancos de dados transacionais (OLTP), que são baseados em linhas e projetados para transações rápidas. Essa estrutura de colunas permite uma leitura mais eficiente, ideal para análises de Business Intelligence (BI) e relatórios complexos. Ao contrário de bancos OLTP, ele é projetado para processar consultas em datasets massivos de forma escalável e rápida.

---

## Pergunta 22

Um Arquiteto de Soluções identificou uma oportunidade para a utilização do DynamoDB em alguns processos de uma aplicação da empresa onde trabalha.

Uma vez que ainda não se conheça a previsão da volumetria necessária, qual modo de capacidade do serviço poderá apresentar o melhor custo?

**Resposta correta:** Modo de capacidade sob demanda pelo número de gravações e leituras.

**Explicação geral:** Correta

O modo de capacidade sob demanda no DynamoDB cobra por leituras (RCUs) e gravações (WCUs) executadas em suas tabelas, sendo ideal em cenários onde a carga de trabalho é desconhecida, o tráfego do aplicativo é imprevisível e para aqueles que preferem pagar apenas pelo uso efetivo.

Essa opção é especialmente adequada ao criar novas tabelas sem estimativas precisas da carga, permitindo adaptação automática às necessidades variáveis. Quando o tráfego do aplicativo varia ao longo do tempo, o modo sob demanda oferece flexibilidade, ajustando-se dinamicamente às flutuações no volume de operações sem necessidade de ajustes manuais. A simplicidade desse modo elimina a complexidade das previsões e possibilita uma abordagem eficiente em termos de custos, permitindo pagar apenas pelo que é utilizado, tornando-o uma escolha valiosa para cenários dinâmicos e com demanda variável.

https://aws.amazon.com/pt/dynamodb/pricing/

Incorretas

Com o modo de capacidade provisionada, você especifica o número de leituras e gravações por segundo que você espera que seu aplicativo necessite.

O modo de capacidade provisionada poder ser a melhor opção se você:

-Tem tráfego de aplicativos previsível.

-Executa aplicativos com tráfego consistente e que aumenta gradualmente.

-Pode prever os requisitos de capacidade para controlar os custos.

Em qualquer modo de capacidade, a cobrança do Dynamo sempre será feita com base nas gravações e leituras considerando as unidades de capacidade WCU para gravação e RCU para leitura.

Nota

Além das escritas e leituras, o DynamoDb também é cobrado pelo armazenamento em GB por mês.

---

## Pergunta 23

Uma empresa necessita armazenar e recuperar logs de todas as transações realizadas nas aplicações ao longo de um período de três meses. Após esse prazo, as logs podem ser excluídos.

Qual é a solução mais apropriada para tal finalidade?

**Resposta correta:** Armazenar as logs no S3 e criar uma Lifecycle policy (ciclo de vida) para expirá-los após 3 meses

**Explicação geral:** Correta

Armazenar as logs no S3 criar uma Lifecycle policy para expirá-los após 3 meses.

Para gerenciar seus objetos de maneira que sejam armazenados de maneira econômica durante todo o ciclo de vida, configure o Amazon S3 Lifecycle . Uma configuração do Amazon S3 Lifecycle é um conjunto de regras que define as ações aplicadas pelo Amazon S3 a um grupo de objetos.

Existem dois tipos de ações:

Ações de transição: definem quando os objetos fazem a transição para outra uso, Standar pra Glacier.

Ações de expiração: definem quando os objetos expiram. O Amazon S3 exclui os objetos expirados em seu nome.

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/object-lifecycle-mgmt.html

Incorretas

Daria para manter a log no EBS mas não é o recomendado e não tem features para deleção.

Daria para manter a log no EFS mas não é o recomendado e não tem features para deleção.

É possível criar um processo de monitoração com o CloudWatch para iniciar essa deleção, mas não é a forma mais inteligente, uma vez que o S3 já possui funcionalidade de ciclo de vida.

---

## Pergunta 24

Uma corretora de investimentos está enfrentando problemas de desempenho ao consultar uma lista de produtos e preços. Após uma análise detalhada, foi identificado que o gargalo está relacionado ao elevado volume de consultas ao banco de dados RDS, sendo que muitas dessas consultas retornam os mesmos dados repetidamente.

Como um Arquiteto de Soluções pode otimizar a arquitetura dessa aplicação?

**Resposta correta:** Implementando o ElastiCache para armazenar o resultado da consulta e diminuir as leituras ao banco de dados.

**Explicação geral:** Correta

O Amazon ElastiCache permite a implementação de um cache de memória totalmente gerenciado, que melhora o desempenho e escalabilidade da aplicação. Ele pode ser posicionado entre a API e o banco de dados, armazenando temporariamente as consultas mais frequentes ou os dados repetidos. Isso reduz significativamente a latência das respostas, pois as informações são recuperadas diretamente do cache, em vez de consultar o banco de dados toda vez. Além disso, diminui o número de chamadas ao banco de dados RDS, resultando em uma redução de custos operacionais e melhorando a eficiência da aplicação. ElastiCache suporta Redis e Memcached como motores de cache.

https://aws.amazon.com/pt/elasticache/?nc2=type_a

Incorretas

O Amazon CloudFront é ideal para armazenar em cache conteúdos próximos aos usuários finais, melhorando o tempo de resposta ao distribuir o conteúdo por meio de uma rede global de servidores (Edge Locations). Ele é especialmente eficiente para entregar arquivos estáticos, como imagens, vídeos e páginas HTML, que não mudam com frequência.

Embora o DynamoDB possa ser usado para melhorar a performance ao armazenar dados com acessos rápidos, ele é, na essência, um banco de dados NoSQL. Sua função principal é fornecer armazenamento e recuperação de dados escalável, mas não é tipicamente utilizado como cache.

Substituir o banco de dados por arquivos JSON tornaria a solução mais estática, mas exigiria a atualização manual frequente, com novos deploys sempre que os dados mudassem, o que pode ser inviável em cenários onde as informações precisam ser atualizadas várias vezes ao dia.

---

## Pergunta 25

Um Arquiteto de Soluções precisa baixar patches de programas da internet para garantir a segurança das aplicações instaladas em sua rede. Para isso necessita criar uma conexão segura entre a VPC e a Internet que só permita conexões de dentro para fora da rede.

Qual procedimento ele deve seguir para implementar um recurso que permita essa conexão?

**Resposta correta:** Selecionar o serviço VPC, Criar um Nat Gateway associado a uma sub-rede pública e atualizar as tabelas de roteamento para direcionar o tráfego de saída através dele.

**Explicação geral:** Correta

Um gateway NAT é um serviço de Network Address Translation (NAT – Conversão de endereços de rede). Você pode usar um gateway NAT para que as instâncias em uma sub-rede privada possam se conectar a serviços fora da VPC, mas os serviços externos não podem iniciar uma conexão com essas instâncias. https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/vpc-nat-gateway.html

Incorretas

Com a instância NAT, você pode criar sua própria AMI para fornecer conversão de endereços de rede e usar essa AMI para iniciar uma instância do EC2 como uma instância NAT. Você pode usar uma instância de NAT em uma sub-rede pública para permitir que as instâncias na sub-rede privada iniciem tráfego IPv4 de saída para a Internet ou outros serviços da AWS, mas impedir que elas recebam tráfego de saída iniciado na Internet. É gerenciada pelo cliente e requer mais mão de obra.

Um gateway da Internet é um componente da VPC horizontalmente dimensionado, redundante e altamente disponível que permite a comunicação entre a VPC e a Internet.

https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/VPC_Internet_Gateway.html

Um endpoint da VPC permite conexões privadas entre uma virtual private cloud (VPC – Nuvem Privada Virtual) para evitar exposições na rede pública.

https://docs.aws.amazon.com/pt_br/vpc/latest/privatelink/vpc-endpoints.html

---

## Pergunta 26

Quando se implementa bancos de dados é necessário atentar-se aos princípios de funcionamento ACID e BASE. Eles indicam características presentes nos bancos e são fundamentos para a escolha para o seu desenho de arquitetura.

Qual opção indica um serviço da AWS que segue os princípios ACID?

**Resposta correta:** RDS

**Explicação geral:** Correta

Esses princípios são muito importantes para a escolha do banco de dados adequado para cada necessidade. Em aplicações modernas busca-se a priorização o uso de bancos de dados noSQL devido a alta disponibilidade e escalabilidade, entretanto, talvez o requisito de negócio não seja atendido porque esse bancos tem algumas questões relacionadas a consistência eventual dos dados. É necessário fazer o tradeoff ACID x Base.

Bancos de dados relacionais seguem o princípio ACID:

A tomic - garante que uma transação seja tratada como algo indivisível.

C onsistent - os dados devem ser consistentes após todas as instruções.

I solated - uma não transação não pode interferir no resultado da a outra, mesmo quando executadas em paralelo ou sequencialmente.

D urable - assim que uma transação é encerrada (commit), o seu efeito não seja perdido, mesmo em casos de falha de software ou de hardware.

Incorretas

Os demais bancos seguem os princípios BASE:

B asically A vailable - tem a ver com a durabilidade e disponibilidade de uma alteração, todos os nós são considerados disponíveis e é possível que duas aplicações alterem uma determinada informação, simultaneamente, cada uma em um nó diferente.

S oft state - uma transação distribuída só pode ser considerada “concluída” quando de fato a alteração foi replicada para todos os nós.

E ventual consistency - a consistência eventual acontece pois as atualizações são feitas em apenas um nó incialmente e depois são replicados para outros, entre a sincronização entre os nós, o dados pode ficar diferente.

https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html

https://blog.compass.uol/tech/principios-de-funcionamento-acid-vs-base-nos-bancos-de-dados/

---

## Pergunta 27

Um Arquiteto de Soluções foi chamado para revisar a resiliência de uma infraestrutura e observou que todas as instâncias EC2 e volumes EBS estão implantados exclusivamente em uma única zona de disponibilidade.

Quais ações devem ser realizadas para replicar essa infraestrutura em outra zona e reforçar a resiliência deste ambiente? (selecione 3 alternativas)

**Respostas corretas:**
- **criar novos EBS a partir das snapshots em outra AZ da mesma região.**
- **Lançar clone das instâncias EC2 em outra  AZ da mesma região e anexá-las aos novos discos.**
- **criar snaphost dos volumes no S3**

**Explicação geral:** Correta

Para fortalecer a resiliência, disponibilidade e tolerância a falhas de uma infraestrutura na AWS, é recomendável distribuir recursos em zonas de disponibilidade (AZs) diferentes dentro da mesma região. Isso proporciona uma camada adicional de segurança, uma vez que as AZs são independentes, reduzindo o impacto de eventos adversos em uma única zona.

O procedimento adequado para alcançar isso envolve a criação de snapshots no Amazon S3 para copiar volumes entre as AZs. Ao utilizar snapshots, é possível capturar o estado de um volume em determinado momento e, posteriormente, criar um novo volume em outra AZ a partir desses dados. Isso contribui para replicar dados e garantir a consistência da infraestrutura em diferentes zonas.

Adicionalmente, para criar uma estratégia eficaz de recuperação de desastres (DR), é possível copiar esses snapshots para outra região AWS. Isso estabelece um ambiente de DR em uma região distinta, permitindo a rápida recuperação em caso de falhas catastróficas ou interrupções significativas. A capacidade de copiar snapshots entre regiões fornece uma abordagem abrangente para a continuidade operacional e a proteção contra eventos imprevistos.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/ebs-copy-snapshot.html

Incorretas

Multi-AZ e disco em stand by são características e conceitos do RDS.

---

## Pergunta 28

Um aplicativo requer um sistema de arquivos que possa expandir conforme a demanda, e o Amazon Elastic File System (EFS) oferece uma solução elástica, fácil de usar e sem a necessidade de gerenciamento de servidores.

Quais características específicas definem esse serviço?

(selecione 2 alternativas)

**Respostas corretas:**
- **Compatível com o protocolo Network File System versão 4 (NFSv4.1 e NFSv4.0)**
- **Montado somente em Linux**

**Explicação geral:** Correta

O Elastic File System  fornece um sistema de arquivos elástico simples, sem servidor e definido. Ele foi desenvolvido para escalar sob demanda até petabytes sem interromper os aplicativos, aumentando e diminuindo automaticamente à medida que você adiciona e remove arquivos, eliminando a necessidade de provisionar e gerenciar a capacidade para atender o crescimento. Disponível para Linux.

O Amazon EFS é compatível com o protocolo Network File System versão 4 (NFSv4.1 e NFSv4.0), de forma que os aplicativos e ferramentas usados atualmente funcionam perfeitamente com o Amazon EFS.

Incorretas

O EFS pode ser anexado a várias instâncias EC2 a medida que escalam.

Pode ser acessada por Direct Connect (DX) e VPN na AWS ou do ambiente on premises.

---

## Pergunta 29

Uma aplicação requer um tempo de processamento que pode variar entre 5 e 60 minutos.

Por qual motivo um Arquiteto de Soluções não deve adotar o uso do Lambda para executar essa aplicação?

**Resposta correta:** Time out 15 minutos

**Explicação geral:** Correta

Agora, você pode configurar funções do AWS Lambda para execução por até 15 minutos de cada vez. Antes, o tempo máximo de execução (tempo limite) de uma função Lambda era 5 minutos. Agora, ficou muito fácil executar análises de big data, transformações de dados em massa, processamento de eventos em lotes e cálculos estatísticos usando funções com execução mais demorada.

Você pode definir o valor de tempo limite de uma função como qualquer valor até 15 minutos. Quando o tempo limite especificado é atingido, o AWS Lambda encerra a execução da função do Lambda. Como melhor prática, você deve definir o valor do tempo limite de acordo com o tempo de execução esperado para evitar que a função execute por mais tempo que o desejado

https://aws.amazon.com/pt/about-aws/whats-new/2018/10/aws-lambda-supports-functions-that-can-run-up-to-15-minutes/

---

## Pergunta 30

Uma empresa iniciou o processo de migração para a AWS e optou por adotar o modelo Lift-and-Shift, que consiste em transferir alguns aplicativos do ambiente existente para a nuvem sem realizar alterações na lógica ou no funcionamento dos aplicativos. Todas as aplicações são baseadas no sistema operacional Windows e desempenham um papel crucial nos negócios, incluindo ERP, CRM e aplicações personalizadas. Além disso, necessitam de armazenamento de arquivos compartilhado baseado no sistema de arquivos NTFS, utilizam o protocolo SMB e estão integradas ao Active Directory (AD).

Para viabilizar essa solução na Virtual Private Cloud (VPC), qual serviço pode ser implementado?

**Resposta correta:** FSx

**Explicação geral:** Correta

O Amazon FSx for Windows File Server fornece armazenamento de arquivos altamente confiável, escalável e totalmente gerenciado, acessível pelo protocolo SMB (Service Message Block) padrão do setor. Ele é baseado no Windows Server, oferecendo uma ampla gama de recursos administrativos, como cotas de usuários, restauração de arquivos de usuário final e integração com o Microsoft Active Directory (AD). Ele oferece opções de implantação Multi-AZ e single-AZ, backups totalmente gerenciados e criptografia de dados em repouso e em trânsito. Pode ser utilizado para migração de muitas aplicações monolíticas legadas, sem alterações.

Incorretas

O Amazon Elastic File System (Amazon EFS) fornece um sistema de arquivos elástico simples, sem servidor. O Amazon EFS é compatível com o protocolo Network File System versão 4 (NFSv4.1 e NFSv4.0), não é habilitado para o SMB e é totalmente gerenciado pela AWS.

O S3 é um storage padrão de arquivos em forma de objetos gerenciado pela AWS, não é um sistema de arquivo tradicional. O EBS é o sistema padrão para armazenamento em blocos.

---

## Pergunta 31

Uma empresa pretende comercializar soluções de produtividade empresarial online em escala global. As aplicações são predominantemente desenvolvidas em Java e .NET, e os dados são persistidos em bancos de dados DynamoDB.

Considerando que os potenciais clientes estão distribuídos em quatro regiões diferentes e que é fundamental alcançar uma latência de milissegundos para as aplicações, qual seria a estratégia mais eficaz que um Arquiteto de Soluções deve adotar na implementação e expansão do uso do DynamoDB?

**Resposta correta:** Criar uma tabela global com 4 réplicas nas regiões específicas

**Explicação geral:** Correta

Criar uma tabela global com 4 réplicas nas regiões específicas.

Através do Console ou da CLI você deverá criar uma única tabela e na aba de tabelas globais criar as réplicas necessárias na região que desejar.

As tabelas globais aproveitam a presença global do Amazon DynamoDB para oferecer a você um banco de dados totalmente gerenciado, com várias regiões e multiativo, que oferecem desempenho de leitura e de gravação rápido e local para aplicativos globais em dimensionamento massivo. As tabelas globais replicam automaticamente as tabelas do DynamoDB nas regiões da AWS à sua escolha.

Elas eliminam a tarefa difícil de replicar dados entre Regiões e resolver conflitos de atualização, permitindo que você se concentre na lógica de negócios de seu aplicativo. Além disso, as tabelas globais possibilitam que os aplicativos permaneçam altamente disponíveis, mesmo no evento improvável de isolamento ou extinção de uma região inteira.

https://aws.amazon.com/pt/dynamodb/global-tables/

Incorretas

Não é necessário implementar quatro tabelas globais, cria-se uma e replica-se nas regiões necessárias.

Apesar de conceitualmente as tabelas ficarem distribuídas em Multi-Região, não existe recursos no DynamoDB com esse nome para serem habilitados, isso á comum em implementações e questões relacionadas ao RDS.

---

## Pergunta 32

Uma organização está planejando configurar uma VPC na AWS e precisa determinar quais serviços EC2 e EBS são mais adequados.

Com relação a algumas restrições na integração desses serviços, qual é o limite de instâncias que podem ser anexadas a um Volume EBS GP2 simultaneamente?

**Resposta correta:** 1

**Explicação geral:** Correta

Os EBS de Propósito geral (tanto gp2 como o gp3) só podem ser anexados a uma única instância.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/ebs-volume-types.html

Incorreta

Outas opções como o SSD IOPS podem permitir mais 1.

---

## Pergunta 33

Um sistema utiliza o DynamoDB para armazenamento de dados. Ao investigar incidentes de desempenho, foi identificado que algumas consultas estão percorrendo toda a tabela, baseadas em um atributo que não é uma chave primária de nenhuma das tabelas.

O que um Arquiteto de Soluções pode implementar para otimizar tanto a performance quanto os custos desse sistema?

**Resposta correta:** GSI

**Explicação geral:** Correta

Todas as respostas mencionam propriedades importantes a serem consideradas no design das tabelas, mas a única que pode ser aplicada sem alterar a tabela existente é o uso de um Índice Secundário Global (GSI).

O GSI permite criar uma nova chave de indexação em atributos que não são a chave primária, facilitando consultas mais eficientes sem a necessidade de percorrer toda a tabela.

Cada tabela do DynamoDB pode ter até 20 GSIs, o que oferece flexibilidade para criar índices adicionais conforme necessário.

Implementar um GSI melhora significativamente a performance ao otimizar as consultas e também ajuda a reduzir custos ao diminuir o tempo de processamento.

DynamoDB - Índices

Incorretas

As chaves e índices mencionados a seguir devem ser definidos no momento da criação da tabela e não podem ser adicionados ou modificados após a tabela estar em uso.

O Índice Secundário Local (LSI) permite criar até 5 índices por tabela, vinculados à chave primária, mas com diferentes chaves de classificação. Ele oferece flexibilidade para executar consultas com base em diferentes atributos, mas deve ser definido durante a criação da tabela.

A Chave Primária (PK) é essencial para identificar de forma única os itens em uma tabela, sendo limitada a uma por tabela.

A Chave Secundária (SK) , ou chave de classificação, também é única por tabela e funciona em conjunto com a chave primária, permitindo consultas mais complexas, como buscas baseadas em intervalos de valores ou ordenação dos dados.

Essas chaves e índices estruturam a forma como os dados são acessados, otimizando consultas, mas precisam ser planejados antecipadamente, pois não podem ser alterados posteriormente.

---

## Pergunta 34

NALC e Grupos de Segurança ( Security Groups ) são recursos utilizados para controlar a entrada e a saída do tráfego de dados de uma sub-rede e instâncias EC2. Sobre esses recursos, quais afirmações são verdadeiras? (selecione 2 alternativas)

**Respostas corretas:**
- **Grupos de Segurança negam o tráfego de dados**
- **NACL padrão permitem o tráfego de dados**

**Explicação geral:** Correta

Para os dois serviços existem três cenários possíveis de uso:

-Grupos de segurança negam implicitamente todo o tráfego de dados, é preciso configurar as entradas e saídas necessárias para o funcionamento dos serviços.

-NACL associado a uma subrede por padrão autoriza todo o tráfego de dados sem necessidade de configuração.

-NACL criado pelo cliente nega todo o tráfego de dados e precisa ser configurado para permitir o tráfego de dados.

Incorretas

NACL criadas autorizam o tráfego de dados  (negam)

Grupos de Segurança autorizam o tráfego de dados  (negam)

NACL padrão negam o tráfego de dados  (permitem)

---

## Pergunta 35

Uma empresa global de streaming de música busca aprimorar a latência para seus usuários ao distribuir conteúdo e, para isso, pretende implementar o CloudFront. Como a utilização desse serviço não apenas melhora o desempenho na distribuição, mas também contribui para a eficiência na gestão de custos em sua infraestrutura AWS?

Com o uso do IP dedicado SSL personalizado sem custo.

Com o uso da VPN IPsec sem custo entre a origem e o usuário.

**Resposta correta:** Com a transferência sem custo entre a origem e os pontos de presença.

**Explicação geral:** Correta

Quando se utiliza um serviço da AWS como a origem de conteúdo para o Amazon CloudFront, a transferência de dados da origem para os pontos de presença (também conhecidos como buscas de origem) no CloudFront é isenta de custos. Isso significa que não há encargos associados à transferência de dados de qualquer região da AWS para todos os pontos de presença globais do CloudFront. Em resumo, essa política de gratuidade se estende a todas as regiões AWS, contribuindo para uma economia significativa nos custos de transferência de dados ao utilizar o serviço CloudFront em conjunto com recursos AWS como origem.

https://aws.amazon.com/pt/cloudfront/pricing/#:~:text=Pre%C3%A7os%20de%20recursos&text=Voc%C3%AA%20%C3%A9%20cobrado%20pelo%20n%C3%BAmero,0%2C0000001%20por%20invoca%C3%A7%C3%A3o).

Incorretas

Você paga 600 USD por mês para cada certificado SLL personalizado associado com uma ou mais distribuições CloudFront usando a versão com IP dedicado do suporte de certificado SLL personalizado.

A transferência de dados do Amazon CloudFront para o seu servidor de origem, como para solicitações POST e PUT ou tráfego do WebSocket fluindo do cliente para o servidos do WebSocket, será cobrada de acordo com as taxas de "Transferência de dados regional para a origem" listadas na tabela Transferência de dados regional para a origem (por GB).

O VPN IPsec não é utilizado em implementações de distribuições do CloudFront.

---

## Pergunta 36

Uma emissora de televisão planeja lançar um site exclusivo para um reality show com duração de três meses. O site requer alta disponibilidade e desempenho e será mantido por apenas cinco meses, abrangendo o período desde a divulgação até o encerramento do programa.

Qual seria a opção mais apropriada para a compra de instâncias nesse cenário?

**Resposta correta:** Instâncias sob demanda ( on demand )

**Explicação geral:** Correta

Instâncias sob demanda ( on demand ). Como a necessidade é  de apenas 5 meses, essa opção é a mais adequada, pois não exige termos longos, apresenta alta disponibilidade e performance. O Faturamento é feito por segundo de utilização e não apresenta descontos.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/instance-purchasing-options.html

Incorretas

Reserved Instances (Instâncias reservadas): reduza os custos do EC2 se comprometendo com uma configuração consistente de instância, incluindo o tipo de instância e a região, por um período de vigência de um ou de três anos.

Spot Instances (Instâncias spot): solicite instâncias do EC2 não utilizadas, o que pode reduzir os custos do Amazon EC2 significativamente. O Spot não garante alta disponibilidade, o recurso é liberado para o processo quando estiver disponível no Host.

Savings Plans: reduza os custos do Amazon EC2 se comprometendo com uma quantidade consistente de uso, em USD por hora, por um período de vigência de um ou de três anos

---

## Pergunta 37

Uma plataforma de e-commerce utiliza microsserviços que se comunicam via SQS. O microsserviço de "pagamento" processa mensagens enviadas pelo "carrinho" após a compra para solicitar a aprovação do pedido pela operadora de cartões. Devido a atualizações na API da operadora, o tempo de processamento de pagamentos aumentou de 30 para 45 segundos.

Qual configuração um Arquiteto de Soluções deve ajustar para evitar que o microsserviço de pagamento leia novamente a mesma mensagem antes de receber a resposta da operadora?

**Resposta correta:** Visibility Timeout

**Explicação geral:** Correta

As mensagens processadas no SQS são ocultadas temporariamente por um período chamado VisibilityTimeout, que define quanto tempo a mensagem ficará invisível para outros consumidores até ser processada e removida da fila. O valor padrão desse timeout é de 30 segundos, mas ele pode ser ajustado conforme necessário. No cenário descrito, o tempo deve ser aumentado para 45 segundos, de modo que a mensagem não seja reprocessada antes de o pagamento ser concluído.

O SQS (Simple Queue Service) é um serviço de mensageria gerenciado pela AWS, utilizado para desacoplar microsserviços, permitindo a comunicação assíncrona entre eles. Ele pode receber mensagens de até 256KB e está disponível em dois modos: Standard, que oferece alta taxa de transferência, e FIFO, que garante a ordem e a entrega única das mensagens. As configurações do SQS são flexíveis, permitindo sua adaptação a diferentes tipos de arquiteturas de sistemas.

SQS - Características

Incorretas

Os message timers definem um período em que a mensagem permanece invisível na fila após ser enviada, podendo ser configurado entre 0 segundos e 15 minutos.

A fila do tipo Standard no SQS permite alta taxa de transferência, mas pode ocasionalmente gerar mensagens duplicadas ou entregá-las fora de ordem.

Já a fila do tipo FIFO (First-In-First-Out) garante que não haverá mensagens duplicadas e que as mensagens serão entregues na mesma ordem em que foram enviadas, garantindo maior consistência na sequência de processamento.

---

## Pergunta 38

Uma empresa está configurando uma infraestrutura resiliente usando o CloudFormation. A solução incluirá 1 VPC, 3 sub-redes e 30 instâncias EC2 distribuídas entre essas sub-redes.

Qual atributo do CloudFormation deve ser utilizado para garantir que esses recursos estejam corretamente vinculados e organizados?

**Resposta correta:** DependsOn

**Explicação geral:** Correta

No cenário descrito, alguns recursos precisam ser criados antes de outros. O atributo DependsOn no CloudFormation permite definir dependências entre os recursos, garantindo que um recurso só seja criado após outro específico estar completamente provisionado. Isso é útil quando a criação de um recurso depende da conclusão de outro, como no caso de uma instância EC2 que depende da criação de uma VPC ou sub-rede. Ao usar DependsOn, você assegura que os recursos sejam criados na ordem correta, evitando falhas ou problemas de dependência.

CloudFormation - DependOn

Incorretas

O atributo CreationPolicy pode ser associado a um recurso para garantir que sua criação não seja considerada completa até que o AWS CloudFormation receba um número específico de sinais de sucesso, ou até que o tempo limite definido seja atingido. Isso é útil, por exemplo, para garantir que as instâncias EC2 ou Auto Scaling Groups estejam prontos antes de prosseguir.

O atributo Metadata permite anexar dados estruturados a um recurso, permitindo que informações adicionais em formato JSON ou YAML sejam associadas à declaração do recurso. Isso pode incluir dados de configuração ou informações personalizadas.

Já o Mapping é uma função interna que cria uma tabela de mapeamento chave-valor. Essa tabela interna pode ser utilizada para armazenar valores específicos que podem ser referenciados em várias partes do template, como configurar diferentes parâmetros com base em regiões ou tipos de instância, otimizando a gestão de recursos.

---

## Pergunta 39

Um Arquiteto de Soluções precisa configurar o backend, utilizando o SNS para publicar mensagens em um tópico, assegurando que a VPC que hospeda a aplicação não esteja acessível pela internet pública. Quais são os passos necessários para estabelecer essa conexão?

É necessário criar uma função (role) que permita a aplicação acessar o SNS e criar um endpoint de gateway

**Resposta correta:** É necessário criar uma função (role) que permita a aplicação acessar o SNS e criar um Endpoint de interface

**Explicação geral:** Correta

Um endpoint da VPC permite conexões privadas entre uma virtual private cloud (VPC – Nuvem Privada Virtual) e os serviços compatíveis, sem exigir um gateway da Internet, um dispositivo NAT, uma conexão VPN ou uma conexão do AWS Direct Connect. Portanto, sua VPC não é exposta à internet pública.

Um endpoint da VPC de interface (endpoint de interface) permite que você se conecte a serviços desenvolvidos pelo AWS PrivateLink. Esses serviços incluem alguns serviços da AWS, serviços hospedados por outros clientes e parceiros da AWS em suas próprias VPCs (chamados de serviços de endpoint ) e serviços compatíveis de parceiros do AWS Marketplace. O proprietário do serviço é o provedor do serviço e você, como entidade principal que cria o endpoint de interface, é o consumidor do serviço .

https://docs.aws.amazon.com/pt_br/vpc/latest/privatelink/vpc-endpoints.html

Incorretas

Um endpoint do Gateway Load Balancer permite interceptar o tráfego e roteá-lo para um serviço que você configurou usando os Gateway Load Balancer, por exemplo, para inspeção de segurança. O proprietário do serviço é o provedor do serviço e você, como entidade principal que cria o endpoint do Gateway Load Balancer, é o consumidor do serviço .

Endpoint de interface. xxx

---

## Pergunta 40

Um aplicativo emprega funções Lambda para armazenar arquivos em formato JSON com dados de clientes no DynamoDB. Conforme o número de clientes cresce, observa-se um aumento nos custos devido à elevada frequência de execução das funções Lambda.

Quais são os fatores que possivelmente contribuíram para esse aumento de custos?

**Resposta correta:** Número de solicitações para as funções e a duração necessária para a execução do código.

**Explicação geral:** Correta

O AWS Lambda é um serviço computacional sem servidor que permite que você execute o código sem provisionar ou gerenciar servidores. Crie lógica de dimensionamento de cluster com reconhecimento de workload, mantenha integrações de eventos e gerencie tempos de execução com facilidade. Com o Lambda, você pode executar código para praticamente qualquer tipo de aplicação ou serviço de backend, tudo sem administração e pagar apenas pelo que usar. Você é cobrado com base no número de solicitações para suas funções e a duração necessária para a execução do código

https://aws.amazon.com/pt/lambda/pricing/

Incorretas

A linguagem de programação e o manipulador de função não interferem no faturamento do Lambda.

---

## Pergunta 41

Uma startup pretende empregar o S3 para armazenar seus arquivos, buscando ampliar a escalabilidade, segurança, resiliência e desempenho no gerenciamento dos mesmos. Embora o serviço apresente todas essas características, elas podem variar em determinadas classes.

Qual classe poderia impactar o requisito de resiliência caso fosse utilizada nesta implementação?

**Resposta correta:** S3 One Zone-IA

**Explicação geral:** Correta

A classe S3 One Zone-IA é indicada para clientes buscando uma opção mais econômica para dados acessados com baixa frequência, sem a necessidade da disponibilidade e resiliência oferecidas pelas classes S3 Standard ou S3 Standard-IA. Esta opção armazena os dados em apenas uma zona de disponibilidade, proporcionando economia para casos em que a duplicação geográfica não é essencial.

Incorretas

As demais opções são 3+ AZs (estão em 3 ou mais zonas de disponibilidade e resilientes).

https://aws.amazon.com/pt/s3/storage-classes/?nc=sn&loc=3

---

## Pergunta 42

Uma empresa utiliza Hosts Dedicados no modelo Sob Demanda há cerca de dois anos. Durante a revisão do orçamento para os próximos três anos, o CTO solicitou que os custos de infraestrutura sejam analisados e reduzidos.

Quais alternativas um Arquiteto de Soluções deve avaliar para identificar oportunidades de economia?

**Resposta correta:** Reserva e Saving Plans

**Explicação geral:** Correta

Existem três maneiras principais de pagar por Hosts Dedicados na AWS: Sob Demanda, Reservas e Saving Plans.

Sob Demanda: É o modelo padrão, onde você paga apenas pelo tempo em que a máquina está em execução. Esse modelo é ideal quando você precisa de flexibilidade e ainda não tem previsibilidade de uso.

Reserva: Esse modelo oferece até 70% de economia se houver previsão de uso contínuo por um ou três anos. É ideal para quando há um compromisso de longo prazo, garantindo custos reduzidos.

Saving Plans: Proporciona até 72% de economia, semelhante às reservas, mas com maior flexibilidade, permitindo otimização com base no uso geral da infraestrutura, desde que haja comprometimento por um ou três anos. Saving Plans também se aplica a instâncias em regiões específicas, otimizando custos ainda mais.

No cenário descrito, onde a empresa atualmente utiliza o modelo Sob Demanda, a migração para Reservas ou Saving Plans pode gerar considerável economia nos custos futuros de infraestrutura, especialmente se houver previsibilidade de uso contínuo.

Hosts Dedicados

Incorretas

O Spot não é um modelo disponível para Dedicated Hosts, é usado no EC2 virtual.

---

## Pergunta 43

Um Arquiteto de Soluções deve escolher um gateway de armazenamento que utilize o S3 Glacier e S3 Glacier Deep Archive para armazenar, de maneira econômica e duradoura, os dados de backup do ambiente on-premises que estão atualmente em fita.

Qual tipo de gateway pode atender a essa necessidade?

**Resposta correta:** Gateway de Fita (VT - Virtual Tape Gateway)

**Explicação geral:** Correta

Gateway de fita— Um gateway de fita fornece armazenamento em fita virtual com suporte da nuvem. Com um gateway de fita, você pode arquivar de forma econômica e durável os dados de backup no GLACIER ou no DEEP_ARCHIVE. O gateway de fita oferece uma infraestrutura de fita virtual que se ajusta perfeitamente de acordo com as necessidades de sua empresa e elimina o encargo operacional de provisionamento, escalabilidade e manutenção de uma infraestrutura de fita física.

https://docs.aws.amazon.com/pt_br/storagegateway/latest/userguide/WhatIsStorageGateway.html#tape-gateway

Incorretas

Gateway de arquivo oferece suporte a uma interface de arquivo no Amazon Simple Storage Service (Amazon S3) e combina um serviço e um dispositivo de software virtual. Ao usar essa combinação, você pode armazenar e recuperar objetos no Amazon S3 por meio de protocolos de arquivo padrão do setor, como o Network File System (NFS) e Server Message Block (SMB).

Gateway de volume— O gateway de volume fornece volumes de armazenamento de backup em nuvem que você pode montar como dispositivos Internet Small Computer System Interface (iSCSI) em seus servidores de aplicativos locais.

- Volumes armazenados em cache— Você armazena seus no Amazon Simple Storage Service (Amazon S3) e mantém no local uma cópia dos subconjuntos de dados acessados com frequência. Os volumes armazenados em cache oferecem uma economia considerável em armazenamento principal e minimizam a necessidade de dimensionar seu armazenamento local. Além disso, você pode manter o acesso de baixa latência aos dados acessados com frequência.

- Volumes armazenados— Se você precisa acessar todo o seu conjunto de dados com baixa latência, configure seu gateway no local para armazenar todos os seus dados localmente. Em seguida, faça backup assíncrono de snapshots pontuais desses dados no Amazon S3. Essa configuração oferece backups externos duradouros e de baixo custo que podem ser recuperados em seu datacenter local ou no Amazon Elastic Compute Cloud (Amazon EC2). Por exemplo, se você precisar de capacidade de substituição para finalidades de recuperação de desastres, poderá recuperar os backups no Amazon EC2.

https://docs.aws.amazon.com/pt_br/storagegateway/latest/userguide/WhatIsStorageGateway.html#tape-gateway

---

## Pergunta 44

Um Arquiteto de Soluções precisa direcionar os engenheiros de front-end de sua empresa a construirem aplicações seguras, utilizando os melhores serviços de proteção disponíveis na AWS.

Qual é o serviço que atua na camada 7 (http/https) protegendo os websites de ataques SQL Injections, Cross Site Scripting e Geo Blocks?

**Resposta correta:** WAF

**Explicação geral:** Correta

AWS WAF é um firewall de aplicação Web que permite monitorar as solicitações HTTP (S) encaminhadas para uma distribuição do Amazon CloudFront, para uma API REST do Amazon API Gateway, para um Application Load Balancer ou para umAWS AppSyncAPI GraphQL.

O AWS WAF também permite que você controle o acesso ao seu conteúdo. Com base nas condições que você especificar, como de quais endereços IP se originam as solicitações ou os valores das strings de consulta, o serviço associado ao recurso protegido responderá às solicitações com o conteúdo solicitado ou com um código de status HTTP 403 (proibido). Você também pode configurar o CloudFront para retornar uma página de erro personalizada quando uma solicitação é bloqueada.

https://docs.aws.amazon.com/pt_br/waf/latest/developerguide/waf-chapter.html

Incorretas

O Shield protege na camada 4 de ataques DDoS no Route 53, ELB, EC2, Global Accelerator e Cloud Front.

O Macie é um serviço de segurança e privacidade de dados totalmente gerenciado que usa machine learning e correspondência de padrões para descobrir e proteger seus dados confidenciais na AWS.

O Inspector é um serviço automatizado de gerenciamento de vulnerabilidade que verifica continuamente as workloads da AWS em busca de vulnerabilidades de software e exposição não intencional à rede

---

## Pergunta 45

Uma empresa deseja migrar diversos servidores de banco de dados Microsoft SQL Server para o AWS RDS Aurora.

Qual estratégia o Arquiteto de Soluções deve recomendar para garantir que as operações da empresa não sejam impactadas durante a migração?

**Resposta correta:** Realizar a migração com o AWS DMS

**Explicação geral:** Correta

O AWS Data Migration Service (DMS) oferece uma ampla gama de funcionalidades para facilitar a migração de bancos de dados. Ele permite migrar dados de ambientes on-premises (locais) para a AWS, ou entre diferentes regiões da AWS, de forma simples e segura.

Uma das principais vantagens do AWS DMS é sua capacidade de realizar migrações heterogêneas, ou seja, migrar entre diferentes tipos de bancos de dados. Por exemplo, você pode migrar de um banco de dados Oracle para um banco de dados MySQL. Durante o processo, o DMS identifica automaticamente as diferenças entre os esquemas de origem e destino, oferecendo relatórios detalhados sobre as divergências encontradas. Isso facilita a correção e ajuste antes de prosseguir com a migração, garantindo maior compatibilidade e eficiência.

Além disso, o DMS tem um custo extremamente acessível, cobrando cerca de $3 por terabyte (TB) de dados migrados, o que o torna uma solução econômica, especialmente quando comparada a outras opções de migração. Isso faz com que o AWS DMS seja uma ferramenta ideal tanto para pequenas quanto grandes empresas que buscam migrar seus bancos de dados com eficiência e baixo custo, seja para ambientes na nuvem, seja para uma arquitetura híbrida.

Amazon DMS

Incorretas

O AWS Glue é utilizado para processos de ETL (Extract, Transform, Load), permitindo a extração de dados de diversas fontes, a transformação desses dados e seu carregamento em outros sistemas. Ele é especialmente eficiente para trabalhar com arquivos armazenados no S3, automatizando a criação de pipelines de dados e a geração de catálogos de dados.

O AWS EMR (Elastic MapReduce) é uma plataforma robusta para processar grandes volumes de dados, ou Big Data, utilizando frameworks como Apache Hadoop, Spark, e Hive. Ele é ideal para análises complexas de dados e processamento em larga escala, permitindo escalabilidade e flexibilidade no gerenciamento de clusters.

O AWS Athena é um serviço serverless que permite a realização de consultas SQL diretamente em dados armazenados no S3. Sem a necessidade de configurar infraestrutura ou servidores, o Athena oferece uma forma fácil e rápida de analisar grandes volumes de dados, cobrando apenas pelas consultas executadas, o que o torna uma solução eficiente para análises pontuais ou recorrentes de dados no S3.

---

## Pergunta 46

O DynamoDB e o S3 são serviços completamente gerenciados pela AWS, situados na zona pública da AWS e alocados fora de sua rede privada.

Qual dispositivo virtual deve ser criado para que o back-end acesse esses serviços de dentro da sua VPC sem trafegar os dados pela rede pública?

**Resposta correta:** endpoint de gateway (gateway endpoint)

**Explicação geral:** Correta

Um endpoint de Gateway (Gateway Endpoint) é um gateway de destino para uma rota especificada na tabela de rotas que é usado para tráfego destinado ao Amazon S3 ou ao DynamoDB

O S3 também pode ser acessando com o endpoint de interface (Interface Endpoint) que permite que você se conecte a serviços desenvolvidos pelo AWS PrivateLink. Esses serviços incluem alguns serviços da AWS, serviços hospedados por outros clientes e parceiros da AWS em suas próprias VPCs (chamados de serviços de endpoint ) e serviços compatíveis de parceiros do AWS Marketplacehttps://docs.aws.amazon.com/pt_br/vpc/latest/privatelink/vpce-gateway.html

Incorretas

Um endpoint do Gateway Load Balancer permite interceptar o tráfego e roteá-lo para um serviço que você configurou usando os balanceadores por exemplo, para inspeção de segurança.

Um gateway da Internet é um componente da VPC horizontalmente dimensionado, redundante e altamente disponível que permite a comunicação entre a VPC e a Internet. Tem duas finalidades: fornecer um destino nas tabelas de rotas da VPC para o tráfego roteável na Internet e executar a network address translation (NAT - tradução de endereços de rede) para instâncias designadas com endereços IPv4 públicos.

Os hosts bastion oferecem acesso seguro a instâncias do Linux localizadas em sub-redes privadas e públicas de uma Virtual Private Cloud (VPC). São utilizados para acessar e buscar atualizacões de software na internet.

---

## Pergunta 47

Um grupo de desenvolvimento tem como objetivo lançar uma aplicação web dinâmica que seja autoescalável, eficiente em desempenho e economicamente viável.

Quais serviços e recursos seriam apropriados para implementar essa infraestrutura utilizando o EC2 como recurso computacional?

(selecione 2 alternativas)

**Respostas corretas:**
- **Configuração de Execução ( LC- Launch Configuration )**
- **Grupos do Auto Scalling**

**Explicação geral:** Correta

O Auto Scaling Group (ASG) é utilizado para ajustar dinamicamente o número de instâncias para otimizar o desempenho da aplicação, adicionando ou removendo conforme necessário. Ele responde às variações na carga de trabalho.

Por outro lado, a Configuração de Execução define o modelo de configuração aplicado a cada nova instância provisionada pelo ASG, garantindo consistência na infraestrutura. Essa configuração abrange aspectos como sistema operacional, aplicativos e configurações de rede.

Juntos, o ASG e a Configuração de Execução formam uma abordagem eficiente para a gestão automática e escalável da infraestrutura, garantindo que a aplicação seja resiliente às flutuações na demanda, ao mesmo tempo em que mantém a consistência na configuração das instâncias.

https://docs.aws.amazon.com/pt_br/autoscaling/ec2/userguide/LaunchConfiguration.html

Incorretas

Lambda é utilizada para a implementação de funções sem servidor, tem um uso específico diferente do proposta na questão.

S3 é um serviço escalável, entretanto recomendado para sites estáticos.

---

## Pergunta 48

Um time de infraestrutura instalou um sistema operacional com todos os softwares necessários para hospedar uma aplicação em instâncias EC2.

Quais procedimentos devem ser seguidos quando o time precisar implantar uma cópia da solução para Recuperação de Desastres (DR)?

**Resposta correta:** Criar uma Snaphot com o Volume da instâncias, copiar o Snaphot para outra região e criar o AMI para implementação na outra região

**Explicação geral:** Correta

Para realizar a replicação de instâncias EC2 entre regiões na AWS, é fundamental criar um snapshot (instantâneo) do volume da instância na região de origem. Esse snapshot é uma cópia de backup dos dados armazenados no volume e é usado para criar uma cópia exata do volume em outra região. Uma vez que o snapshot tenha sido criado, é possível copiá-lo para a região de destino.

Após o snapshot ter sido copiado com sucesso para a região de destino, é possível utilizá-lo para criar uma nova imagem de máquina (AMI) naquela região. Uma AMI é uma imagem pronta para uso que contém todos os dados do sistema operacional, softwares instalados e configurações da instância original. Com a AMI disponível na região de destino, é possível iniciar novas instâncias EC2 com as mesmas configurações da instância original.

Essa abordagem de replicação utilizando snapshots e AMIs permite criar réplicas exatas das instâncias EC2 em diferentes regiões da AWS, garantindo a disponibilidade e a resiliência do sistema em caso de falhas ou desastres em uma região específica.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/CopyingAMIs.html

Incorretas

O CloudFormation pode ser utilizado para implementar a infraestrutura através do código, entretanto, as configurações que foram feitas na instâncias após a instalação serão refletidas se a instalação utilizar a imagem, que depende do processo com a snapshot entre as regiões.

Multi-Region de EC2 é um recurso que não existe no serviço.

---

## Pergunta 49

A equipe de segurança de uma empresa requisitou a monitoração de todo o tráfego direcionado às suas instâncias. Há a necessidade de identificar os IPs solicitantes para avaliar os riscos de invasões e vazamentos de informações.

Qual recurso pode auxiliar um Arquiteto de Soluções a implementar esse requisito?

**Resposta correta:** VPC Flow Logs

**Explicação geral:** Correta

O VPC Flow Logs é um recurso que possibilita que você capture informações sobre o tráfego de IP para e proveniente de interfaces de rede da VPC. Os dados do log de fluxo são coletados fora do caminho do tráfego de rede e, portanto, não afetam a taxa de transferência nem a latência da rede. É possível criar ou excluir logs de fluxo sem qualquer risco de impacto na performance da rede. Os dados do log de fluxo são coletados fora do caminho do tráfego de rede e, portanto, não afetam a taxa de transferência nem a latência da rede. É possível criar ou excluir logs de fluxo sem qualquer risco de impacto na performance da rede. Os logs de fluxo podem ajudar em diversas tarefas, como: Diagnosticar regras de grupo de segurança excessivamente restritivas; Monitorar o tráfego que chega à sua instância; Determinar a direção de entrada e saída do tráfego das interfaces de rede

https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/flow-logs.html

Incorretas

Security Group - Um grupo de segurança atua como um firewall virtual para suas instâncias do EC2, com a finalidade de controlar o tráfego de entrada e saída. Quando você inicia uma instância do EC2 na VPC, é possível atribuir até cinco grupos de segurança à instância. Os grupos de segurança atuam no nível da instância e não no nível da sub-rede. Portanto, cada instância em uma sub-rede em sua VPC pode ser atribuída a um conjunto diferente de grupos de segurança.

NACL - Uma lista de controle de acesso à rede (NACL) é uma camada opcional de segurança.

Subrede - Uma sub-rede é uma gama de endereços IP na VPC. Você pode iniciar recursos da AWS, como instâncias do EC2, em uma sub-rede específica

---

## Pergunta 50

Uma seguradora de saúde com presença global precisa configurar as instâncias de bancos de dados em uma sub-rede privada.

Qual recurso um Arquiteto de Soluções deve empregar para realizar esse procedimento, evitando exposições desnecessárias de dados?

**Resposta correta:** Bastion Hosts

**Explicação geral:** Correta

Um host Bastion é um servidor de propósito especial ou uma instância usada para configurar para trabalhar contra ataques ou ameaças. Também é conhecido como 'jump box', que atua como um servidor proxy e permite que as máquinas clientes se conectem ao servidor remoto. Ele permite que o usuário conecte uma rede privada de uma rede externa e atue como proxy para outras instâncias.

https://aws.amazon.com/pt/quickstart/architecture/linux-bastion/

https://acervolima.com/o-que-e-aws-bastion-host/

Incorretas

Um gateway da Internet é um componente da VPC horizontalmente dimensionado, redundante e altamente disponível que permite a comunicação entre a VPC e a Internet, geralmente associado a camada pública e para realização de tráfego da aplicação para o usuário final.

Um gateway NAT é um serviço de Network Address Translation (NAT – Conversão de endereços de rede). Você pode usar um gateway NAT para que as instâncias em uma sub-rede privada possam se conectar a serviços fora da VPC, mas os serviços externos não podem iniciar uma conexão com essas instâncias.

Site-to-Site  é um tipo de conexão lógica entre a rede on premises e uma VPC, que é executa na internet pública

---

## Pergunta 51

Para gerenciar o tráfego de dados entre os recursos da sua sub-rede (subnet) e redes externas, como a internet ou outras sub-redes, é necessário configurar uma tabela de rotas (Route Table) e associá-la à sub-rede apropriada. A tabela de rotas define como e para onde o tráfego será direcionado.

Quais declarações podem ser feitas a respeito dessa configuração?

**Resposta correta:** Uma subnet deve estar associada a apenas uma RouteTable. Uma RouteTable pode estar associada a múltiplas subnets.

**Explicação geral:** Correta

Para garantir que o tráfego entre os recursos da sua infraestrutura flua corretamente, é fundamental configurar a Route Table (tabela de rotas) com as rotas apropriadas, que incluem os endereços de origem e destino. Essas rotas definirão como o tráfego será encaminhado dentro da sua VPC (Virtual Private Cloud) e para redes externas, como a internet ou redes corporativas. Além disso, cada Route Table precisa ser associada às sub-redes (subnets) da VPC para que as regras de roteamento sejam aplicadas corretamente.

De acordo com a documentação da AWS, cada sub-rede deve estar associada a uma Route Table específica para que o tráfego de rede seja direcionado corretamente. Embora uma Route Table possa ser compartilhada entre várias sub-redes, cada sub-rede pode ter apenas uma Route Table ativa de cada vez. Isso significa que, ao associar uma tabela de rotas a uma sub-rede, todas as instâncias e outros recursos nessa sub-rede seguirão as regras definidas naquela tabela. Se você precisar de diferentes políticas de roteamento, será necessário criar tabelas de rotas distintas para cada grupo de sub-redes que tenham requisitos diferentes.

VPC - Configurar tabelas de rotas

Incorretas

Uma subnet NÃO pode estar associada a múltiplas RouteTables.

Uma RouteTable NÃO deve necessariamente estar associada a apenas uma subnet.

Uma RouteTable NÃO deve necessariamente estar associada a múltiplas subnets.

---

## Pergunta 52

Uma empresa está formulando uma estratégia de recuperação de desastres e atribuiu ao Arquiteto de Soluções a tarefa de encontrar a solução adequada para os bancos de dados no Amazon RDS. Considerando que a aplicação exige um RTO (Recovery Time Objective) baixo, ou seja, um tempo mínimo aceitável para restaurar o serviço após uma interrupção, qual abordagem de implementação é a mais recomendada?

**Resposta correta:** Cópias de leituras ( read replicas ) em outra região

**Explicação geral:** Correta

Com a cópias de leituras ( read replicas ) em outra região, o fluxo poderá ser rapidamente direcionado para a cópia que será promovida a instância primária do RDS, o RTO será mínimo.

https://aws.amazon.com/pt/blogs/aws-brasil/validar-e-melhorar-o-rto-e-o-rpo-usando-o-aws-resilience-hub/

Incorretas

Nos modelos Multi-AZ, todas as instâncias estarão na mesma região e esse modelo não atende estratégia de DR.

Snapshot permitirá a recuperação do banco, entretanto gastará muito tempo deixando um RTO alto.

---

## Pergunta 53

Um Arquiteto de Soluções necessita unir novas redes de filiais europeias e americanas a uma VPC e uma rede local em São Paulo.

Como ele pode implantar um serviço que seja de alto desempenho, criptografado e que simplifique o gerenciamento e roteamento não apenas dessas integrações atuais, mas também de futuras?

**Resposta correta:** Criando um Transit Gateway na AWS e anexando as VPCs desejadas. Configurando uma conexão VPN ou Direct Connect no local e criando uma anexação correspondente no Transit Gateway. Ajustando as tabelas de roteamento para permitir o tráfego entre as VPCs e a rede local, garantindo conectividade eficiente e segura.

**Explicação geral:** Correta

O AWS Transit Gateway conecta VPCs e suas redes locais por meio de um hub central. Isso simplifica a rede e elimina os complexos relacionamentos de emparelhamento. Ele atua como um roteador de nuvem e cada nova conexão só é feita uma vez.

À medida que você se expande globalmente, o emparelhamento entre regiões conecta os AWS Transit Gateways usando a rede global da AWS. Seus dados são automaticamente criptografados e nunca trafegam pela Internet pública.

https://aws.amazon.com/pt/transit-gateway/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc

Incorretas

VPC Peering faz o emparelhamento somente entre duas redes.

Um gateway da Internet é um componente da VPC horizontalmente dimensionado, redundante e altamente disponível que permite a comunicação entre a VPC e a Internet

https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/VPC_Internet_Gateway.html

O Direct Connect fornece uma integração utilizando a infra da AWS mas os dados não são crpitografados.

---

## Pergunta 54

Uma empresa do setor financeiro prioriza a segurança dos dados dos seus clientes. Todos os colaboradores seguem as melhores práticas de criptografia, tanto para dados em repouso em servidores quanto para dados em trânsito entre redes e serviços.

Em relação aos dados em trânsito, é possível observar criptografia em todos os serviços por padrão, EXCETO em qual caso?

**Resposta correta:** Direct Connect

**Explicação geral:** Correta

O AWS Direct Connect oferece uma conexão direta entre sua infraestrutura local e os recursos da AWS, fornecendo uma conexão dedicada e de baixa latência. No entanto, por padrão, o tráfego que passa pelo AWS Direct Connect não é criptografado.

Para garantir a segurança dos dados em trânsito, é necessário habilitar opções de criptografia específicas para o AWS Direct Connect. Isso implica a implementação de protocolos de criptografia, como VPN (Virtual Private Network), para proteger as informações durante a transferência entre a infraestrutura local e os serviços da AWS. Ao usar uma VPN, os dados são criptografados antes de serem transmitidos pelo Direct Connect, proporcionando uma camada adicional de segurança.

Uma prática comum é combinar uma ou mais conexões de rede dedicadas do AWS Direct Connect com uma VPN associada à Amazon Virtual Private Cloud (VPC). Dessa forma, é possível criar uma solução abrangente que oferece conectividade segura e eficiente, atendendo às necessidades específicas de criptografia para garantir a proteção dos dados em trânsito entre ambientes locais e na nuvem da AWS.

Incorretas

Todas as demais conexões são feitas de forma criptografada.

---

## Pergunta 55

Durante uma avaliação arquitetural, um time de Arquitetos de Soluções decidiu utilizar o AWS Aurora como banco de dados relacional para uma aplicação. A resiliência integrada, o modelo de faturamento baseado no uso e o desempenho foram fatores decisivos nessa escolha.

Qual é o tipo de volume subjacente a esse serviço e que proporciona o melhor desempenho?

**Resposta correta:** SSD IOPS

**Explicação geral:** Correta

O Amazon Aurora utiliza SSD IOPS (operações de entrada e saída por segundo) em todas as suas implementações, tornando-se o volume mais indicado para cenários de alta atividade de leitura e escrita no disco. Essa escolha visa otimizar o desempenho, garantindo rápida execução de transações em bancos de dados, sendo particularmente eficiente em ambientes com elevada carga de operações de leitura e escrita. Essa característica faz do Aurora uma solução robusta para aplicativos que demandam alta performance em manipulação de dados.

https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/CHAP_Storage.html

https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/AuroraUserGuide/Concepts.DBInstanceClass.html

Incorretas

SSD GP2 é um volume para propósitos gerais, pode ser utilizado por bancos de dados com baixa volumetria, ambiente de desenvolvimento, testes, etc.

HDD SC1, HDD ST1 são volumes mais recomendados para alta transferência de dados.

---

## Pergunta 56

Uma organização busca estabelecer um plano de Recuperação de Desastres (DR) para seus servidores locais e optou por utilizar a AWS para essa finalidade.

Quais são as etapas necessárias para criar snapshots dos volumes das instâncias locais, a fim de possibilitar o início de uma infraestrutura de DR na AWS?

**Resposta correta:** Implemente e configure o AWS Storage Gateway nas instâncias locais. Utilize o Storage Gateway para criar Volume Gateway e criar as  snapshots dos dados locais. Transfira os snapshots gerados para a AWS, armazenando-os em serviços como o Amazon S3, para permitir a recuperação de desastres na nuvem quando necessário.

**Explicação geral:** Correta

Com uma configuração do Volume Gateway no AWS Storage Gateway, é possível capturar snapshots dos volumes locais e armazenar essas imagens instantâneas no Amazon EBS (Elastic Block Store). Esses snapshots podem servir como ponto inicial para a criação de um novo volume do Amazon EBS, que posteriormente pode ser anexado a uma instância do Amazon EC2.

Em caso de um desastre local, como uma falha no datacenter, você pode configurar suas aplicações na nuvem, ou em um datacenter diferente, e restaurar o snapshot armazenado no Amazon EBS. Isso permite restabelecer rapidamente a disponibilidade e operação do sistema a partir da versão consistente dos dados capturada no momento do snapshot.

Além disso, para a armazenagem eficiente e duradoura dos snapshots, é comum transferi-los para o Amazon S3, um serviço de armazenamento altamente escalável da AWS. Essa prática não só proporciona uma camada adicional de segurança e redundância, mas também facilita a recuperação de desastres ao integrar o armazenamento no S3 com outros serviços e recursos da AWS.

https://aws.amazon.com/pt/storagegateway/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc

Incorretas

O Tape Gateway permite substituir o uso de fitas físicas on-premises por fitas virtuais na AWS sem alterar os fluxos de trabalho de backup existentes.

O Amazon S3 File Gateway oferece uma maneira de se conectar à nuvem para armazenar arquivos de dados de aplicativos e imagens de backup como objetos duráveis ​​no armazenamento em nuvem do Amazon S3. O Amazon S3 File Gateway oferece acesso baseado em SMB ou NFS a dados no Amazon S3 com armazenamento em cache local. Ele pode ser usado para aplicativos baseados no Amazon EC2 com uso intensivo de dados no local que precisam de acesso de protocolo de arquivo ao armazenamento de objetos do S3.

O Amazon FSx File Gateway otimiza o acesso local a compartilhamentos de arquivos totalmente gerenciados e altamente confiáveis ​​no Amazon FSx for Windows File Server.

---

## Pergunta 57

Uma empresa está avaliando as possibilidades de uso do serviço de streaming para gerar insights a partir de dados produzidos por sistemas de IOTs (Internet das Coisas).

Quais alternativas podem ser consideradas? (selecione 3 alternativas)

**Respostas corretas:**
- **Kinesis Firehose**
- **Kinesis Data Analytics**
- **Kinesis**

**Explicação geral:** Correta

Existem três opções de serviços disponíveis.

As principais diferenças de uso são:

Kinesis - só trafega os dados do produtor para o consumidor

Kinesis Firehose - trafega os dados, pode tratar com lambda e armazenar no S3, Splunk, entre outros.

Kinesis Data Analytics - trafega os dados, permite um tratamento com SQL e armazena os dados.

Incorretas

Kinesis IOT e Full não existem

---

## Pergunta 58

Uma empresa transmite vídeos por streaming em 5 formatos e qualidades diferentes, adaptados aos dispositivos dos usuários. O vídeo original é carregado via upload em uma instância EC2, que envia uma mensagem para um tópico SNS. Utilizando a estratégia de fan-out, 5 processos paralelos e assíncronos são acionados para criar os novos formatos, que depois são armazenados na plataforma.

Quais serviços são mais adequados para essa arquitetura?

(selecione 2 alternativas)

**Respostas corretas:**
- **SQS**
- **S3**

**Explicação geral:** Correta

O Amazon Simple Queue Service (SQS) é um serviço gerenciado que permite a criação de filas de mensagens, facilitando o desacoplamento entre microsserviços, promovendo escalabilidade e maior tolerância a falhas. No cenário descrito, o SQS será utilizado para gerenciar a execução paralela dos 5 microsserviços responsáveis pelo processamento dos vídeos. Cada microsserviço receberá uma mensagem de uma fila SQS, permitindo que os vídeos sejam processados de forma independente e assíncrona, sem sobrecarregar o sistema.

O Amazon Simple Storage Service (S3) é uma solução de armazenamento de objetos que oferece alta escalabilidade, segurança e desempenho. No cenário apresentado, o S3 será utilizado para armazenar os 5 vídeos gerados após o processamento em diferentes formatos e qualidades. Ele garante que esses arquivos fiquem disponíveis para acesso e distribuição eficiente aos usuários finais, além de oferecer opções de versionamento e políticas de acesso para controle sobre o armazenamento dos arquivos processados.

Incorretas

O Amazon SES (Simple Email Service) é utilizado para o envio de e-mails em massa ou transacionais de forma escalável e segura.

O Amazon RDS (Relational Database Service) é um serviço gerenciado de banco de dados relacional que suporta diversos motores, como MySQL, PostgreSQL, MariaDB, Oracle, e SQL Server.

O AWS KMS (Key Management Service) é um serviço utilizado para gerenciar chaves de criptografia e proteger dados, oferecendo integração com outros serviços da AWS para facilitar a criptografia de informações sensíveis.

---

## Pergunta 59

Os metadados são dados que podem ser empregados durante o processo de inicialização e operação de uma instância. Através deles, é viável definir parâmetros de configuração ou incorporar um script simples para execução após a instalação de uma imagem no servidor virtual.

Quais afirmativas sobre esses recursos são verdadeiras? (selecione 3 alternativas)

**Respostas corretas:**
- **Não é criptogrado**
- **É acessado via curl http://169.254.169.254**
- **Está acessível a todas as instâncias**

**Explicação geral:** Correta

Os metadados são informações acessíveis a várias instâncias por meio do EC2 Service. Esses dados são disponibilizados para diversas instâncias e podem ser acessados por meio da linha de comando utilizando o comando curl http://169.254.169.254.

É importante destacar que os metadados constituem um arquivo que não exige autenticação e não está criptografado, permitindo o acesso direto às informações por parte das instâncias.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/ec2-instance-metadata.html

Incorretas

É um arquivo que não requer autenticação e nem está criptografado.

Fornece dados para mais de uma instância.

---

## Pergunta 60

A equipe de desenvolvimento de uma fintech está planejando criar um aplicativo com uma arquitetura sem servidor (serverless).

Qual banco de dados relacional um Arquiteto de Soluções deve sugerir para armazenar os dados desse aplicativo, garantindo que a solução seja completamente sem servidor?

**Resposta correta:** Aurora Serverless

**Explicação geral:** Correta

O Amazon Aurora Serverless é uma configuração de escalabilidade automática sob demanda para o banco de dados Amazon Aurora. Ele inicia, encerra e ajusta a capacidade automaticamente com base nas necessidades do seu aplicativo, garantindo que os recursos sejam alocados de forma eficiente e conforme a demanda. Com o Aurora Serverless, você pode operar um banco de dados na nuvem sem a necessidade de gerenciar manualmente a capacidade de infraestrutura, proporcionando uma solução ideal para cargas de trabalho imprevisíveis ou que variam ao longo do tempo, pagando apenas pelos recursos utilizados quando o banco de dados está ativo.

Aurora Serverless

Incorretas

O Amazon Aurora em sua configuração padrão não oferece uma arquitetura serverless, exigindo a provisão e o gerenciamento de instâncias para operar, assim como outros bancos de dados relacionais do RDS (Amazon Relational Database Service), como MySQL, PostgreSQL, MariaDB, Oracle, e SQL Server, que também requerem o provisionamento de capacidade e não seguem o modelo serverless.

No entanto, a versão Amazon Aurora Serverless é uma exceção. Essa versão permite que o banco de dados escale automaticamente, sem a necessidade de gerenciar instâncias, ajustando sua capacidade com base na demanda do aplicativo. Isso faz com que o Amazon Aurora Serverless seja uma recomendação ideal para uma arquitetura totalmente sem servidor, pois oferece alta disponibilidade, escalabilidade automática e só cobra pelos recursos efetivamente utilizados, sem a necessidade de provisionar ou gerenciar servidores manualmente.

---

## Pergunta 61

Um Arquiteto de Soluções busca estabelecer de forma rápida uma conexão entre sua rede privada na AWS e a rede local em seu ambiente on-premises.

Quais procedimentos e protocolo seriam apropriados para realizar com sucesso essa tarefa?

**Resposta correta:** Habilitar o acesso à sua rede remota da VPC por meio do AWS Site-to-Site VPN e protocolo IPSec; Configurar o roteamento para encaminhar o tráfego de dados entre elas

**Explicação geral:** Correta

Por padrão, as instâncias em execução na Amazon VPC não têm comunicação direta com suas próprias redes remotas. No entanto, é possível possibilitar esse acesso ao configurar uma conexão AWS Site-to-Site VPN. Para efetivar a comunicação entre a VPC e a rede remota, é necessário configurar o roteamento para direcionar o tráfego através dessa conexão.

A VPN de local para local, neste contexto, oferece suporte para conexões VPN utilizando o protocolo de segurança da Internet (IPsec), garantindo uma camada adicional de proteção durante a transmissão de dados entre a VPC e a rede remota. Isso cria um túnel seguro que facilita a comunicação segura entre ambientes locais e na nuvem, permitindo a troca de informações de maneira confiável e protegida.https://docs.aws.amazon.com/pt_br/vpn/latest/s2svpn/VPC_VPN.html

Incorreta

As outras opções não são suportadas por serviços nativos da AWS.

---

## Pergunta 62

Um Arquiteto de Soluções foi convocado para ajudar em uma questão relacionada ao desempenho de uploads de arquivos no S3. Alguns usuários da rede interna, que contam com uma conexão de banda larga estável, observam que arquivos volumosos de 500 MB estão demorando consideravelmente para serem armazenados nos buckets.

Como é viável configurar o S3 para melhorar a taxa de transferência nesse cenário?

**Resposta correta:** Acesse o Console AWS; Selecione o bucket desejado; Vá para "Propriedades"; Escolha "Configurações de multipart upload" e Ative a opção "Ativar multipart upload"

**Explicação geral:** Correta

O multipart upload permite que você faça upload de um único objeto como um conjunto de partes. Cada parte é uma parte contígua de dados do objeto. O upload dessas partes de objetos pode ser feito de maneira independente e em qualquer ordem. Se a transmissão de alguma parte falhar, você poderá retransmitir essa parte sem afetar outras partes. Depois que todas as partes do objeto forem carregadas, o Amazon S3 montará essas partes e criará o objeto. Geralmente, quando seu objeto alcança 100 MB de tamanho, você deve considerar o uso de multipart uploads em vez de fazer upload do objeto em uma única operação.

Se você estiver fazendo upload de objetos grandes em uma rede de banda larga estável, use o multipart upload para maximizar o uso da banda larga disponível, fazendo upload de partes do objeto em paralelo para performance com vários thread.

Outro uso:

Se você estiver fazendo upload em uma rede lenta, use o multipart upload para aumentar a resiliência dos erros de rede, evitando reinícios de upload. Ao usar o multipart upload, tente fazer upload novamente apenas das partes que foram interrompidas durante o upload. Você não precisa reiniciar o upload do seu objeto do começo

O arquivo poderá ser dividido em até 10.000 partes e poderá ter no máximo de 5 GB.

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/mpuoverview.html

Incorretas

Single Put Upload é o processo padrão, onde o arquivo é enviado em um único stream de dados.

Global Accelerator criar uma conexão através da infraestrutura privada e o usuário final através da rede da AWS. Com o usuário está numa rede interna, não se aplica ao cenário.

Versionamento é o processo que permite que os arquivos sejam versionados quando enviados para o bucket do S3.

---

## Pergunta 63

Um Arquiteto de Soluções necessita projetar uma infraestrutura utilizando Docker para executar um aplicativo baseado em microsserviços.

Quais serviços e modos podem ser ativados para essa solução? (selecione 4 alternativas)

**Respostas corretas:**
- **ECS - modo Fargate**
- **ECS - modo EC2**
- **Lambda**
- **EC2**

**Explicação geral:** Correta

O Docker é versátil nas soluções de infraestrutura AWS, podendo ser usado no modelo IaaS no EC2, no ECS com tipo EC2 e Fargate. Além disso, recentemente, tornou-se viável utilizá-lo em funções Lambda, uma prática anteriormente desencorajada(anti-padrão), mas agora suportada pelas SDKs da AWS.

https://docs.aws.amazon.com/pt_br/AmazonECS/latest/developerguide/AWS_Fargate.html

Incorretas

O DynamoDB é um serviço de banco de dados NoSQL totalmente gerenciado pela AWS, proporcionando alta escalabilidade e desempenho. Não é possível executar o DynamoDB em contêineres Docker, pois é um serviço nativo da AWS, e a AWS não oferece suporte a execução do DynamoDB localmente em ambientes Docker.

---

## Pergunta 64

Uma empresa necessita migrar um banco de dados relacional do ambiente local (on-premises) para a AWS. Um dos requisitos é manter os dois bancos de dados sincronizados por aproximadamente 6 meses, seguindo uma estratégia de convivência até que todos os aplicativos conectados ao banco de dados legado também sejam migrados.

Como um Arquiteto de Soluções deve utilizar o DMS para atender a essa necessidade?

**Resposta correta:** Deve criar uma tarefa de migração e configurá-la para realizar uma "Carga total mais CDC"

**Explicação geral:** Correta

Com o Change Data Capture (CDC) no AWS Database Migration Service (DMS), é possível criar tarefas que capturam alterações em andamento no armazenamento de dados de origem durante a migração, ou após a conclusão da migração inicial (carga total). A opção "Carga total mais CDC" realiza a migração dos dados existentes e, em seguida, atualiza o banco de dados de destino com base nas alterações da origem. Por outro lado, a opção "Somente CDC" migra apenas as alterações contínuas após o carregamento completo dos dados no banco de dados de destino. Essas abordagens permitem manter a consistência entre os bancos de dados durante e após o processo de migração.

https://docs.aws.amazon.com/pt_br/dms/latest/userguide/CHAP_Task.CDC.html

Incorretas

CDC, os dados já gravados não seriam migrados.

CDC mais carga total, a ordem das tarefas não está correta.

Carga total, os dados seriam migrados, mas alterações não seriam sincronizadas.

---

## Pergunta 65

Uma plataforma de cursos, cujo backend está hospedado em instâncias EC2, utiliza um Auto Scaling Group para escalar seus recursos. Após alguns meses de operação, foi observado que a demanda ao longo da semana segue um padrão previsível, com aumento nas segundas-feiras, redução significativa nas sextas-feiras e manutenção de uma carga baixa durante os fins de semana.

Como um Arquiteto de Soluções deve configurar as políticas de escalabilidade do ALB para otimizar este processo?

**Resposta correta:** Configurar ações agendadas no Auto Scalling Group especificando os tempos de inicio e de fim com as capacidades necessárias.

**Explicação geral:** Correta

Existem diferentes formas de configurar o Auto Scaling Group:

- Manter uma quantidade fixa de instâncias rodando constantemente.

- Ajustar manualmente, definindo limites mínimos e máximos de capacidade de processamento.

- Usar uma configuração agendada, onde se define datas e horários para ajustes.

- Escalar sob demanda, respondendo automaticamente à carga de uso.

- Utilizar escalabilidade preditiva, que se ajusta de acordo com padrões de uso e requisitos do negócio.

No caso em questão, a melhor opção seria a escalabilidade agendada, já que o comportamento da carga ao longo da semana é previsível, permitindo ajustes automáticos de acordo com os horários de pico e de baixa demanda. Isso também ajuda a manter a aplicação disponível antes mesmo de uma requisição ser feita por algum usuário.

https://docs.aws.amazon.com/autoscaling/ec2/userguide/scaling_plan.html#scaling_typesof (inglês)

Incorretas

O CloudWatch não deve ser utilizado como uma alternativa ao Auto Scaling, pois suas funções são complementares, mas distintas. O CloudWatch é ideal para monitorar métricas e eventos, enquanto o Auto Scaling é responsável por ajustar automaticamente a capacidade das instâncias EC2 com base em políticas configuradas.

Políticas que dependem de porcentagem de uso de CPU ou outras métricas de desempenho não são adequadas para este cenário, onde o escalonamento deve ocorrer em horários específicos e previsíveis, conforme apresentado no contexto.

O CloudFormation, por sua vez, é uma ferramenta utilizada para automatizar a criação e gerenciamento de infraestrutura através de templates. Embora seja fundamental para definir e provisionar recursos de forma padronizada, ele não é projetado para realizar o escalonamento automático de instâncias EC2, tarefa que cabe ao Auto Scaling Group.

---
