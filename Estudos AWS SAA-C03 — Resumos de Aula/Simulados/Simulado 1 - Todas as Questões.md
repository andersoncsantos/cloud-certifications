# Solutions Architect Associate (SAA-C03) - 1 - Resultados

> **Resumo:** Tentativa 10 Todos os domínios Todos os domínios · 65 todos · 2 correto · 1 incorreto · 62 ignorado

## Pergunta 1

Uma empresa de tecnologia implantou um site estático em um bucket do Amazon S3 e concluiu a fase de homologação. O Arquiteto de Soluções precisa agora publicá-lo na internet de forma segura, garantindo que esteja disponível globalmente com HTTPS e acessível pelo domínio https://udemyawssaa.com.

Para atender a esse requisito, ele deve configurar roteamento de domínio, distribuição de conteúdo, criptografia SSL e controle de acesso ao bucket.

Quais ações ele deve implementar para integrar essa solução de maneira eficiente e econômica?

**Resposta correta:** Configurar Route 53 para gerenciar o domínio, usar CloudFront para distribuição global, armazenar o site no S3, ativar SSL com o Certificate Manager e proteger o bucket com Origin Access Control (OAC).

**Explicação:** Essa abordagem otimiza custos e segurança, garantindo distribuição rápida, proteção contra acessos indevidos e entrega segura via HTTPS.

**Explicação geral:** Para hospedar e distribuir um site estático seguro e otimizado na AWS, o arquiteto deve:

Amazon S3: Armazena o site de forma escalável e econômica.

CloudFront: Atua como CDN, melhorando o desempenho e protegendo contra acessos diretos ao bucket.

Route 53: Gerencia o domínio e roteia tráfego para o CloudFront.

Certificate Manager (ACM): Habilita SSL/TLS para garantir acesso seguro via HTTPS.

Origin Access Control (OAC): Restringe o acesso ao S3, garantindo que apenas o CloudFront possa buscar os arquivos.

Hospedagem de sites estáticos com S3 e CloudFront

---

## Pergunta 2

Uma Arquiteta de Soluções está projetando uma arquitetura orientada a eventos (event-driven architecture) e sem servidor (serverless) para uma aplicação na AWS. O AWS Lambda foi escolhido como o serviço principal de processamento, permitindo execução sob demanda sem necessidade de provisionamento de servidores.

Para garantir uma implementação eficiente, a arquiteta precisa considerar restrições técnicas do serviço que podem impactar a implantação e o desempenho da aplicação.

Quais aspectos restritivos devem ser considerados nessa decisão? (selecione 3 alternativas)

**Respostas corretas:**
- **Os pacotes de deploy devem ter no máximo 50 MB compactados ou 250 MB descompactados.**
  - *Explicação:* O AWS Lambda impõe um limite no tamanho dos pacotes de implantação, exigindo otimizações para aplicações com múltiplas dependências.
- **O tempo máximo de execução de uma função é de 900 segundos (15 minutos).**
  - *Explicação:* Cada execução do Lambda tem um timeout máximo de 15 minutos, tornando-o inadequado para tarefas longas ou processos que exigem persistência.
- **O armazenamento disponível no diretório temporário ("/tmp") é de 512 MB.**
  - *Explicação:* O Lambda fornece apenas 512 MB de espaço temporário no "/tmp", limitando o armazenamento local durante a execução da função.

**Explicação geral:** Ao utilizar AWS Lambda, a arquiteta deve considerar algumas restrições técnicas que podem impactar a implementação e a eficiência do sistema:

Limite de tamanho do pacote de implantação: O código e as dependências devem ser compactados em até 50 MB ou armazenados descompactados em até 250 MB, exigindo estratégias como camadas (Lambda Layers) para otimizar o uso de bibliotecas.

Espaço temporário reduzido: O diretório "/tmp" tem apenas 512 MB, o que pode ser um fator crítico para processamento de arquivos temporários ou caching.

Timeout máximo de execução: Cada função pode rodar por no máximo 900 segundos (15 minutos), tornando processos longos inadequados para o Lambda, sendo preferível o uso de ECS Fargate ou Step Functions.

AWS Lambda – Restrições e Limitações

---

## Pergunta 3

Uma empresa de desenvolvimento de jogos online está lançando um novo título multiplayer que exige alta performance e baixa latência para garantir uma experiência fluida aos jogadores. O Arquiteto de Soluções precisa configurar a infraestrutura do Amazon EC2 para que as instâncias tenham conectividade de rede otimizada e menor tempo de resposta possível.

Quais ações ele deve implementar para atender a esse requisito?

**Resposta correta:** Criar um Placement Group do tipo Cluster, posicionando as instâncias EC2 próximas no mesmo rack de rede de alta velocidade.

**Explicação:** O Cluster Placement Group posiciona instâncias fisicamente próximas, otimizando a comunicação de rede entre elas com latência ultrabaixa e alta largura de banda.

**Explicação geral:** Para jogos online de alta performance, a infraestrutura precisa ser configurada para garantir latência mínima e comunicação eficiente entre as instâncias.

O Cluster Placement Group agrupa instâncias fisicamente próximas no mesmo rack, reduzindo tempo de comunicação e aumentando a largura de banda da rede.

Essa configuração é ideal para cargas de trabalho que exigem baixa latência, como jogos online, machine learning distribuído e processamento de dados em tempo real.

Para otimizar ainda mais a performance, é possível usar Enhanced Networking (Elastic Fabric Adapter - EFA), garantindo conectividade de alta velocidade.

Essa abordagem garante experiência de jogo estável, tempo de resposta rápido e escalabilidade para múltiplos jogadores simultâneos.

Amazon EC2 Placement Groups – Cluster, Partition e Spread

---

## Pergunta 4

Uma empresa utiliza Amazon DynamoDB para armazenar dados não estruturados em suas aplicações. Os engenheiros de dados e desenvolvedores precisam criar tabelas, definir índices secundários e habilitar o DAX (DynamoDB Accelerator) para otimizar a performance da aplicação. Para garantir segurança e controle de acesso, a empresa quer estabelecer um processo adequado para conceder permissões a esses colaboradores sem comprometer a segurança do ambiente.

Qual procedimento deve ser seguido para conceder os acessos necessários de forma segura e eficiente?

**Resposta correta:** O responsável pela IAM deve criar políticas específicas para autorizar um colaborador ou um grupo de colaboradores a administrarem o DynamoDB

**Explicação:** O controle de permissões no AWS DynamoDB é feito pelo IAM, onde um administrador pode definir políticas específicas para conceder acesso aos colaboradores. Essas políticas podem incluir permissões para criar tabelas, gerenciar índices e habilitar o DAX, garantindo que apenas usuários autorizados realizem essas ações. Além disso, as políticas podem ser vinculadas a grupos do IAM, facilitando a administração e escalabilidade do controle de acesso.

**Explicação geral:** Para conceder acesso seguro ao DynamoDB, o procedimento correto é criar políticas do IAM (Identity and Access Management) definindo exatamente quais ações os colaboradores podem realizar no serviço. Isso pode ser feito com os seguintes passos:

Criar uma política IAM personalizada com permissões específicas para criação de tabelas, gerenciamento de índices e ativação do DAX.

Associar essa política a um grupo IAM de engenheiros de dados e desenvolvedores, garantindo que qualquer novo colaborador adicionado ao grupo receba automaticamente as permissões necessárias.

Restringir permissões conforme a necessidade, aplicando o princípio do menor privilégio (least privilege) para evitar acessos desnecessários.

Opcionalmente, ativar MFA para aumentar a segurança em operações sensíveis, mas sem que isso substitua a configuração correta de permissões.

Essa abordagem garante um controle centralizado e seguro dos acessos ao DynamoDB, permitindo que apenas usuários autorizados realizem modificações no ambiente, reduzindo riscos operacionais.

Gerenciamento de permissões para DynamoDB com AWS IAM

---

## Pergunta 5

Um banco digital está projetando sua infraestrutura na AWS e busca uma solução serverless. A  arquitetura precisa suportar transações financeiras em tempo real, processar eventos de maneira eficiente e armazenar dados de forma segura e altamente disponível. Além disso, a solução deve ser capaz de escalar automaticamente conforme a demanda e minimizar os custos operacionais.

Quais passos um Arquiteto de Soluções deve seguir para implementar essa arquitetura serverless corretamente?

**Resposta correta:** Utilizar API Gateway para gerenciar requisições, Lambda para processamento de transações e DynamoDB para armazenar dados bancários.

**Explicação:** Essa abordagem é 100% serverless e altamente escalável. O API Gateway gerencia e autentica requisições, o AWS Lambda executa funções sob demanda para processar transações financeiras sem necessidade de servidores fixos, e o Amazon DynamoDB armazena os dados bancários de forma segura, oferecendo replicação multi-região e baixa latência.

**Explicação geral:** Para construir um banco digital totalmente serverless, a melhor estratégia é utilizar serviços gerenciados da AWS que escalem automaticamente, eliminem a necessidade de administração de servidores e garantam alta disponibilidade e segurança.

API Gateway atua como ponto de entrada seguro para as requisições dos clientes, gerenciando autenticação e controle de acesso.

AWS Lambda executa funções sob demanda para processar transações financeiras, validações e cálculos, garantindo baixa latência e escalabilidade automática.

DynamoDB é ideal para armazenar dados de clientes e transações bancárias, oferecendo baixa latência, replicação global e segurança aprimorada com criptografia e controle de acesso.

Step Functions podem ser adicionadas para orquestrar processos financeiros, garantindo consistência e rastreamento de eventos de pagamento.

Amazon S3 pode ser usado para armazenamento de documentos e extratos bancários, garantindo retenção de dados e integridade.

Cognito pode ser utilizado para gerenciamento seguro de autenticação e identidade, protegendo acessos ao sistema.

Essa solução garante alta disponibilidade, escalabilidade automática e redução de custos, pois cobra apenas pelo uso real dos recursos, sem necessidade de manter servidores ativos constantemente.

Construindo Aplicações Serverless na AWS

---

## Pergunta 6

Um Arquiteto de Soluções precisa migrar uma grande biblioteca de vídeos para o Amazon S3, contendo arquivos que variam de 500MB a 2TB. O objetivo é garantir que os uploads sejam rápidos, resilientes a falhas e otimizados para grandes volumes de dados, evitando interrupções ou falhas durante o envio dos arquivos.

Dado que o Amazon S3 possui um limite de 5TB por objeto, quais ações o arquiteto deve implementar para garantir o upload eficiente e confiável desses arquivos?

**Resposta correta:** Utilizar o Multipart Upload, dividir os arquivos grandes em partes menores e configurar a recuperação automática de falhas no upload.

**Explicação:** O Multipart Upload permite dividir arquivos grandes em partes menores, carregando-os de forma paralela e garantindo resiliência a falhas. Caso uma parte falhe, apenas ela precisa ser reenviada, tornando o processo mais rápido e confiável.

**Explicação geral:** O Multipart Upload é a solução ideal para lidar com arquivos grandes no Amazon S3, pois divide os arquivos em partes menores, permitindo que sejam carregados simultaneamente. Isso reduz o tempo total de upload, melhora a resiliência contra falhas e evita a necessidade de recomeçar o envio do zero caso ocorra uma interrupção.

Além da eficiência na transmissão, esse método otimiza a largura de banda, pois permite ajustes dinâmicos no tamanho dos fragmentos conforme a velocidade da rede e recursos disponíveis. Outra vantagem é que ele libera os recursos locais mais rapidamente, pois não exige que o arquivo completo seja carregado na memória antes do envio.

Dessa forma, arquitetos podem garantir transfers confiáveis e escaláveis, essenciais para aplicações que lidam com grandes volumes de dados, como plataformas de streaming, armazenamento de backup e análise de big data.

AWS S3 Multipart Upload – Guia Oficial

---

## Pergunta 7

Um Arquiteto de Soluções precisa definir o banco de dados ideal para armazenar documentos JSON não estruturados, considerando o Amazon DynamoDB como uma das opções. O banco de dados precisa garantir escalabilidade, baixa latência e alta disponibilidade, porém, algumas limitações e trade-offs devem ser analisados antes da decisão final.

Quais características do DynamoDB devem ser ponderadas nessa decisão? (selecione 3 alternativas)

**Respostas corretas:**
- **É acessado através de APIs ou da CLI.**
  - *Explicação:* O DynamoDB é um banco NoSQL gerenciado, acessível por APIs da AWS e AWS CLI, facilitando sua integração com aplicações distribuídas.
- **É faturado baseado em RCU, WCU e Storage**
  - *Explicação:* Os custos do DynamoDB são baseados no número de leituras (RCU), gravações (WCU) e armazenamento utilizado, exigindo planejamento adequado para otimizar custos.
- **Apresentam melhor desempenho em leituras eventualmente consistentes/coerentes**
  - *Explicação:* O DynamoDB permite leituras consistentes ou eventualmente consistentes, sendo que leituras eventualmente consistentes são mais rápidas e consomem menos RCU.

**Explicação geral:** O Amazon DynamoDB é um serviço de banco de dados NoSQL totalmente gerenciado que fornece uma performance rápida e previsível com escalabilidade integrada. O DynamoDB permite que você transfira os encargos administrativos de operação e escalabilidade de um banco de dados distribuído.

Pode ser acessado através de API, CLI com o respectivo endpoint.

O faturamento é feito pelas gravações, leituras e pelo armazenamento que são consumidos.

É um banco recomendado para aplicações que permitem consistências eventuais, pois consistências fortes, apensar de configuráveis, oneram a performance e o custo do mesmo.

Amazon DynamoDB – Modelos de Consistência e Cobrança

---

## Pergunta 8

Uma empresa do setor financeiro precisa implementar um banco de dados Microsoft SQL Server na AWS para suportar uma aplicação de missão crítica com alto volume de transações. O Arquiteto de Soluções deve garantir baixa latência, alta performance de IOPS e disponibilidade contínua, evitando gargalos no processamento de consultas e gravações.

Quais ações ele deve implementar para atender a esses requisitos?

**Resposta correta:** Criar um volume EBS SSD de IOPS provisionadas (io1), configurar o volume para alto desempenho e definir um limite de IOPS adequado

**Explicação:** O EBS io1 permite provisionamento de IOPS, garantindo baixa latência e alta performance para bancos de dados críticos.

**Explicação geral:** SSD de IOPS provisionadas (io1) é uma opção de armazenamento de EBS de alto desempenho projetada para cargas de trabalho de banco de dados e aplicativos essenciais e com alto consumo de E/S, como também cargas de trabalho de banco de dados e data warehouse com alto consumo da taxa de transferência, como HBase, Vertica e Cassandra. Esses volumes são ideais para cargas de trabalho com uso intenso de IOPS e de taxa de transferência, que exigem baixa latência e têm requisitos de durabilidade moderados ou incluem redundância integrada de aplicativos.

Para garantir alta performance e baixa latência em um banco de dados de missão crítica, o arquiteto deve:

Criar um volume EBS io1, que permite provisionamento de IOPS, garantindo desempenho consistente para workloads exigentes.

Definir um limite adequado de IOPS, ajustando conforme a demanda do banco de dados para evitar gargalos de leitura/escrita.

Garantir redundância e backup automático, configurando Multi-AZ no RDS ou snapshots do volume EBS para recuperação rápida em falhas.

Essa estratégia assegura confiabilidade, alta disponibilidade e eficiência operacional, garantindo desempenho otimizado para cargas críticas.

Amazon EBS – Tipos de Volume e Desempenho

---

## Pergunta 9

Um Arquiteto de Soluções precisa aumentar a resiliência da conexão VPN Site-to-Site entre uma rede on-premises e a AWS, garantindo alta disponibilidade e failover automático.

Qual configuração deve ser implementada para evitar um ponto único de falha?

**Resposta correta:** Configurar 2 Gateways do Cliente e 1 Gateway Privado Virtual.

**Explicação:** Permite failover automático, pois o segundo Gateway do Cliente assume caso o primeiro falhe.

**Explicação geral:** Um Virtual Private Gateway (VGW) na AWS é intrinsecamente projetado para ser altamente disponível e redundante. Ele é um componente gerenciado pela AWS que fornece múltiplas instâncias distribuídas geograficamente, garantindo a continuidade do serviço mesmo em caso de falhas individuais. Isso significa que, por si só, o VGW já possui mecanismos de failover e alta disponibilidade incorporados, eliminando a necessidade de redundância adicional do lado da AWS.

Por outro lado, um Customer Gateway (CGW) representa o dispositivo ou software na rede on-premises do cliente que se conecta ao VGW para estabelecer uma conexão VPN. Como o CGW é gerenciado pelo cliente, a sua resiliência depende da configuração e infraestrutura do cliente. Sem medidas de redundância no CGW, como múltiplos dispositivos de gateway, conexões VPN com diferentes ISPs e mecanismos de failover, a conexão pode se tornar um ponto único de falha.

Portanto, enquanto o VGW já é resiliente por design, o CGW precisa de redundância para garantir uma integração robusta e resiliente entre a rede on-premises do cliente e a AWS. Essa combinação assegura que a comunicação permaneça estável e disponível mesmo em caso de falhas em componentes específicos.

Configuração de VPN Site-to-Site na AWS

---

## Pergunta 10

Uma empresa de tecnologia está projetando sua infraestrutura na AWS e precisa entender quais serviços operam na zona pública da AWS, ou seja, aqueles que não estão restritos a uma VPC (Virtual Private Cloud) e podem ser acessados globalmente sem a necessidade de uma configuração de rede específica.

Para garantir disponibilidade, escalabilidade e menor dependência de infraestrutura privada, a equipe deseja selecionar apenas serviços nativamente públicos da AWS.

Qual das opções abaixo apresenta apenas serviços que operam na zona pública da AWS?

**Resposta correta:** Route53, S3, DynamoDB

**Explicação:** Os três serviços listados operam fora de uma VPC e são acessíveis globalmente sem a necessidade de configuração de rede privada. Route 53 é um serviço de DNS global, usado para rotear tráfego para aplicações em diferentes regiões e até fora da AWS. Amazon S3 é um serviço de armazenamento que pode ser acessado publicamente ou de forma privada, mas não está vinculado a uma VPC. DynamoDB é um banco de dados NoSQL gerenciado, acessível por API e que não precisa estar dentro de uma VPC.

**Explicação geral:** Os serviços da AWS podem ser acessados por meio de redes públicas ou privadas. Serviços como o Amazon S3 e o DynamoDB são geralmente acessados pela Internet pública, mas também podem ser configurados para acesso privado dentro de uma VPC usando o AWS PrivateLink. O Amazon Route 53 oferece zonas hospedadas públicas e privadas, permitindo o roteamento de tráfego tanto na Internet quanto dentro de VPCs.

Serviços públicos da AWS são projetados para alta resiliência, distribuídos por várias regiões, garantindo disponibilidade sem necessidade de configurações adicionais pelo cliente.

Private DNS Support for Amazon S3 with AWS PrivateLink

Amazon Route 53 - Working with Hosted Zones

---

## Pergunta 11

Uma organização está migrando seus servidores de aplicativos e bancos de dados para a AWS e deseja manter total controle sobre o gerenciamento e configuração da infraestrutura, incluindo sistemas operacionais, ajustes de performance e administração dos bancos de dados. A equipe de TI da empresa quer evitar serviços gerenciados que limitem customizações, mas ainda garantir escalabilidade e flexibilidade na nova arquitetura.

Qual procedimento deve ser seguido para realizar essa migração preservando a autonomia da equipe sobre a infraestrutura?

**Resposta correta:** Criar instâncias EC2 para hospedar tanto os servidores de aplicação quanto os bancos de dados.

**Explicação:** Para manter autonomia total, o ideal é migrar os servidores de aplicação para instâncias EC2, permitindo personalização do sistema operacional, configuração de middleware e gerenciamento completo da infraestrutura. O mesmo se aplica ao banco de dados, onde o uso de EC2 permite controle sobre a versão do banco, tuning de performance, estratégias de backup e failover personalizadas. Essa abordagem exige mais manutenção, mas garante flexibilidade total.

**Explicação geral:** Para garantir total autonomia no gerenciamento e configuração, a migração para AWS deve utilizar EC2 tanto para os servidores de aplicação quanto para os bancos de dados. Isso permite à equipe de TI:

Escolher e personalizar o sistema operacional e versões do software.

Configurar middleware e ajustes específicos de performance para os aplicativos.

Ter controle total sobre os bancos de dados, incluindo otimizações, estratégias personalizadas de backup e failover, e tuning avançado de queries.

Definir políticas de segurança granular, sem restrições impostas por serviços gerenciados como RDS.

Para otimizar essa migração, a AWS recomenda utilizar AWS Application Migration Service (MGN) para converter workloads existentes e AWS Database Migration Service (DMS) para replicação contínua dos bancos de dados. Também é essencial configurar Auto Scaling para os servidores de aplicação e implementar EBS Snapshots e Amazon S3 para backup de dados críticos.

Migrando workloads para Amazon EC2

---

## Pergunta 12

Um Arquiteto de Soluções identificou um risco na infraestrutura de uma aplicação, pois os dados do MySQL estão armazenados em dois volumes EBS dentro de uma única zona de disponibilidade (AZ), comprometendo a resiliência em caso de falha da zona.

O arquiteto precisa implementar uma estratégia que melhore a disponibilidade e garanta recuperação rápida dos dados em caso de falha na AZ atual.

Quais ações devem ser adotadas para aumentar a resiliência da solução?

**Resposta correta:** Replicar os volumes EBS em uma zona de disponibilidade adicional, criar uma snapshot no S3 e restaurar novos volumes a partir da snapshot.

**Explicação:** Criar snapshots do EBS no S3 e restaurá-los em outra AZ é a maneira recomendada de replicar volumes para aumentar a resiliência.

**Explicação geral:** Para melhorar a resiliência do armazenamento de dados do MySQL, o arquiteto deve:

Criar snapshots dos volumes EBS existentes e armazená-los no Amazon S3.

Restaurar os volumes em outra zona de disponibilidade (AZ), garantindo maior disponibilidade.

Criar uma nova instância do banco de dados na nova AZ e anexar os novos volumes EBS.

Implementar replicação MySQL Multi-AZ para garantir failover automático e evitar indisponibilidade em caso de falha.

Essa abordagem reduz o impacto de falhas e melhora a recuperação rápida dos dados, garantindo alta disponibilidade e continuidade do serviço.

Amazon EBS – Snapshots e Replicação

---

## Pergunta 13

Uma startup está iniciando um projeto baseado em microsserviços e decidiu utilizar o Amazon ECS (Elastic Container Service) para orquestrar e gerenciar seus contêineres. O Arquiteto de Soluções precisa garantir que a equipe compreenda corretamente os conceitos e recursos essenciais do ECS, como tarefas, definições de contêiner, permissões e serviços.

Qual das seguintes afirmações sobre o Amazon ECS é incorreta?

**Resposta correta:** Os serviços (services) são utilizados para gerenciar as permissões de serviços aos contêineres.

**Explicação:** Os ECS services não gerenciam permissões, mas sim mantêm a execução de tarefas, garantindo escalabilidade e disponibilidade dos contêineres.

**Explicação geral:** No Amazon ECS, um service garante que um número definido de tarefas do ECS esteja sempre em execução. Para gerenciar permissões, o correto é usar task roles (funções de tarefa), que permitem acesso a outros serviços como S3, DynamoDB e Secrets Manager sem necessidade de credenciais embutidas.

Para configurar corretamente um ambiente ECS, o arquiteto deve:

Criar task definitions definindo os contêineres e suas configurações.

Configurar IAM task roles para conceder permissões a serviços AWS.

Utilizar ECS services para manter a disponibilidade e escalabilidade dos contêineres em execução.

Essa estratégia melhora a segurança e a eficiência operacional, garantindo que os microsserviços escalem automaticamente sem a necessidade de reconfiguração manual.

Amazon ECS Services e Task Definitions

---

## Pergunta 14

Um grande laboratório de análises clínicas precisa implementar uma aplicação altamente resiliente e com baixa latência na comunicação entre os recursos computacionais que serão alocados na AWS. A solução deve garantir disponibilidade mesmo em caso de falha parcial da infraestrutura e permitir que os sistemas se comuniquem de forma eficiente, sem impactar o tempo de resposta dos serviços internos.

Qual recomendação um Arquiteto de Soluções deve dar para atender a esses requisitos?

**Resposta correta:** Alocar os recursos em mais de uma zona de disponibilidade de uma única região.

**Explicação:** Para garantir alta disponibilidade e baixa latência, a melhor abordagem é distribuir os recursos entre múltiplas Zonas de Disponibilidade (AZs) dentro da mesma região. Isso melhora a resiliência contra falhas localizadas sem aumentar a latência, pois as AZs dentro da mesma região são conectadas por redes de alta velocidade e baixa latência da AWS.

**Explicação geral:** Para atender aos requisitos do laboratório, a melhor abordagem é distribuir os recursos computacionais entre múltiplas Zonas de Disponibilidade dentro da mesma região. As AZs são data centers fisicamente isolados, mas conectados por links de alta velocidade e baixa latência, garantindo que, mesmo em caso de falha de uma zona, os serviços continuem operando sem impacto perceptível.

Diferente da replicação entre regiões, que introduz maior latência devido à distância física entre os data centers, a replicação entre AZs mantém a comunicação eficiente e reduz riscos de downtime. A AWS recomenda essa abordagem para aplicações críticas que precisam de alta disponibilidade e tempos de resposta rápidos, como sistemas médicos e laboratoriais.

Para reforçar a resiliência, pode-se utilizar Elastic Load Balancer (ELB) para distribuir requisições entre instâncias em diferentes AZs, Amazon RDS Multi-AZ para bancos de dados redundantes e Auto Scaling Groups para escalar os recursos automaticamente conforme a demanda.

Conceitos de Regiões e Zonas de Disponibilidade na AWS

---

## Pergunta 15

Uma empresa do setor financeiro precisa decidir entre hospedar um banco de dados em uma instância EC2 (IaaS) ou utilizar o Amazon RDS (PaaS). O Arquiteto de Soluções deve avaliar os trade-offs entre flexibilidade e gerenciamento, considerando produtividade, desempenho e carga administrativa. No modelo IaaS (EC2), a equipe terá mais controle sobre ajustes avançados, mas precisará gerenciar a infraestrutura manualmente.

Qual das características do banco de dados no EC2 NÃO representa uma desvantagem em comparação ao RDS?

**Resposta correta:** Possibilidade de gerenciar opções avançadas de tuning (DBROOT) para otimização de desempenho.

**Explicação:** O EC2 permite acesso total ao banco de dados, possibilitando ajustes detalhados e personalização avançada, algo limitado no RDS.

**Explicação geral:** A principal vantagem de hospedar um banco de dados no EC2 é o controle total sobre o ambiente, permitindo:

Ajustes avançados de tuning e otimização do banco que não são permitidos no RDS.

Acesso direto ao sistema operacional e configurações avançadas para personalização total.

Possibilidade de usar qualquer mecanismo de banco de dados, versão ou configuração específica, sem as restrições impostas pelo RDS.

No entanto, o EC2 exige maior sobrecarga operacional, já que o time precisa gerenciar backups, segurança, atualizações e recuperação de desastres manualmente, enquanto o RDS automatiza esses processos.

Essa escolha depende do trade-off entre controle e produtividade, sendo o EC2 indicado para ambientes altamente customizados e o RDS ideal para reduzir esforços operacionais.

Comparação entre Amazon RDS e Banco de Dados no EC2

---

## Pergunta 16

A disponibilidade é uma métrica amplamente reconhecida pelos arquitetos de solução, representando, em percentagem, a confiabilidade de um sistema. Essa métrica diminui sempre que o aplicativo não opera normalmente, seja devido a interrupções programadas ou não programadas.

Qual das opções indica uma interrupção com o maior tempo de duração?

**Resposta correta:** 99%

**Explicação:** Com 99% de disponibilidade, o sistema pode ficar fora do ar por até 3,65 dias por ano (87,6 horas), representando um tempo de inatividade significativo para aplicações críticas.

**Explicação geral:** Percentuais menores indicam maiores tempos de interrupção.

Nos desenhos de arquitetura, os percentuais de cada serviço relacionados devem ser calculados para definir a disponibilidade da sua infraestrutura.

Redundâncias, automações, soluções Mulit AZ ou Multi Região aumentam a confiabilidade , mas também aumentam o custo. Neste cenário é necessário fazer os devidos trade-offs na arquitetura.

AWS Well-Architected Framework – Disponibilidade e Resiliência

---

## Pergunta 17

Uma empresa de e-commerce está expandindo sua infraestrutura e deseja garantir escalabilidade automática para suas aplicações hospedadas na AWS. O objetivo é que novas instâncias sejam criadas automaticamente durante picos de acesso e desligadas quando a demanda diminuir, sem necessidade de intervenção manual.

Além disso, as novas instâncias devem ser lançadas com configurações padronizadas, contendo o sistema operacional, pacotes de software e configurações específicas da empresa.

Quais passos um Arquiteto de Soluções deve seguir para implementar essa solução?

**Resposta correta:** Criar uma AMI personalizada com as configurações desejadas e configurar um Auto Scaling Group vinculado a um Load Balancer.

**Explicação:** Criar uma Amazon Machine Image (AMI) personalizada permite que cada nova instância EC2 já venha pré-configurada, eliminando a necessidade de ajustes manuais. O Auto Scaling Group (ASG) garante que novas instâncias sejam criadas ou removidas conforme a demanda. Associar um Load Balancer distribui as requisições entre as instâncias ativas, melhorando a resiliência da aplicação.

**Explicação geral:** Criar uma AMI personalizada com as configurações desejadas e configurar um Auto Scaling Group vinculado a um Load Balancer.

Explicação Detalhada

Para garantir escalabilidade automática e manter instâncias EC2 padronizadas, o procedimento correto é:

Criar uma AMI personalizada com todas as configurações necessárias, incluindo sistema operacional, pacotes e ajustes da empresa.

Configurar um Auto Scaling Group para gerenciar automaticamente o número de instâncias, aumentando ou reduzindo conforme a demanda.

Vincular o Auto Scaling Group a um Load Balancer, garantindo que o tráfego seja distribuído entre todas as instâncias disponíveis, melhorando a disponibilidade e desempenho da aplicação.

Essa abordagem reduz o tempo de provisionamento, melhora a confiabilidade e garante que novas instâncias sejam lançadas de maneira rápida, automática e consistente.

Auto Scaling com AMI e Load Balancer

---

## Pergunta 18

Uma empresa global de tecnologia mantém uma infraestrutura diversificada na AWS, utilizando instâncias EC2, AWS Lambda e Amazon Fargate para diferentes cargas de trabalho. A equipe de TI deseja otimizar custos sem comprometer a flexibilidade, garantindo que aplicações essenciais tenham preços mais previsíveis e cargas variáveis possam continuar escalando conforme a demanda.

Considerando que a empresa manterá ou aumentará seu uso de infraestrutura pelos próximos três anos, qual modelo de preços trará maior economia sem perder a capacidade de escalabilidade?

**Resposta correta:** Utilizar Savings Plans para EC2, Lambda e Fargate e manter o restante dos serviços Sob Demanda.

**Explicação:** Os Savings Plans oferecem descontos significativos para EC2, Lambda e Fargate em troca de um compromisso de uso por 1 ou 3 anos, sem necessidade de vinculação a tipos específicos de instâncias. Para cargas de trabalho imprevisíveis ou sazonais, manter parte da infraestrutura no modelo Sob Demanda garante flexibilidade, evitando desperdício de recursos não utilizados. Essa abordagem equilibra economia e escalabilidade.

**Explicação geral:** Para obter máxima economia e flexibilidade, a melhor estratégia para essa empresa é:

Adotar Savings Plans para EC2, AWS Lambda e Amazon Fargate, garantindo até 72% de desconto em comparação ao modelo Sob Demanda.

Manter algumas cargas de trabalho no modelo Sob Demanda, especialmente aquelas que apresentam picos inesperados de tráfego, evitando compromissos financeiros desnecessários.

Escolher entre Compute Savings Plans ou EC2 Instance Savings Plans, dependendo do nível de flexibilidade necessário para as instâncias EC2.

Monitorar continuamente o uso da infraestrutura com AWS Cost Explorer para ajustar o nível de comprometimento dos Savings Plans e garantir o máximo de economia.

Essa abordagem equilibra economia e escalabilidade, garantindo custos reduzidos para cargas previsíveis e flexibilidade para workloads dinâmicos.

AWS Savings Plans – Guia Oficial

---

## Pergunta 19

Uma startup de tecnologia identificou problemas de desempenho em sua aplicação web recentemente implantada. A análise revelou tráfego excessivo de imagens e arquivos JSON repetidos, aumentando latência e consumo de largura de banda. O front-end está hospedado no S3, enquanto o backend é acessado via API Gateway. O Arquiteto de Soluções precisa otimizar a entrega de conteúdo e reduzir o impacto das requisições repetidas na infraestrutura.

Quais ações ele deve implementar para aprimorar o desempenho da aplicação?

**Resposta correta:** Criar uma distribuição do CloudFront e habilitar o Cache do API Gateway.

**Explicação:** O CloudFront acelera a entrega de imagens e arquivos JSON ao armazená-los em pontos de presença (PoPs), enquanto o cache do API Gateway reduz o número de chamadas ao backend, melhorando latência e eficiência.

**Explicação geral:** O CloudFront, como Content Delivery Network (CDN), armazena imagens globalmente em servidores distribuídos. Ele reduz a latência, proporcionando acesso rápido aos usuários por meio de seus pontos de presença. Paralelamente, o cache do API Gateway armazena temporariamente respostas do backend, otimizando o desempenho ao fornecer dados frequentemente solicitados diretamente da borda. Essa estratégia de cache aproveita as redes de borda para aprimorar a eficiência, acelerar o carregamento de páginas e oferecer uma experiência ágil aos usuários finais.

Para reduzir o tráfego repetitivo e melhorar o desempenho, o arquiteto deve:

Criar uma distribuição do Amazon CloudFront, que cacheia imagens e arquivos JSON no edge, reduzindo tempo de carregamento e consumo de largura de banda.

Habilitar o cache do API Gateway, diminuindo requisições desnecessárias ao backend e melhorando a eficiência da API.

Ajustar regras de cache-control no S3, permitindo que os objetos sejam armazenados por mais tempo nos caches distribuídos.

Otimização com Amazon CloudFront e API Gateway Cache

---

## Pergunta 20

Uma startup de comércio eletrônico adquiriu um domínio para sua loja online e replicou a infraestrutura em cinco regiões da AWS para garantir alta disponibilidade e escalabilidade global. O Arquiteto de Soluções precisa configurar o roteamento de tráfego para que todas as regiões recebam usuários de forma equilibrada, sem priorizar nenhuma localização específica.

Quais ações ele deve implementar para distribuir o tráfego de maneira uniforme entre as regiões?

**Resposta correta:** Configurar a política Weighted Routing Policy e atribuir pesos iguais para cada região, garantindo distribuição equilibrada do tráfego.

**Explicação:** A Weighted Routing Policy permite definir pesos iguais para todas as regiões, distribuindo o tráfego de forma balanceada entre todos os endpoints.

**Explicação geral:** Para garantir que o tráfego seja distribuído uniformemente entre as cinco regiões da AWS, o arquiteto deve:

Criar registros DNS no Route 53 para cada endpoint regional.

Aplicar a política Weighted Routing Policy e definir pesos iguais para todas as regiões.

Monitorar o tráfego e ajustar os pesos se necessário, caso alguma região precise de mais capacidade.

Essa configuração assegura uso eficiente dos recursos globais da startup, evitando sobrecarga em uma única região e garantindo alta disponibilidade para usuários em qualquer local do mundo.

Amazon Route 53 – Weighted Routing Policy

---

## Pergunta 21

Uma fintech está desenvolvendo uma aplicação para gerenciar transações bancárias e fornecer um sistema de recomendação em tempo real para seus clientes. O banco de dados precisa lidar com alta consistência e transações financeiras seguras, enquanto o mecanismo de recomendação deve ser altamente escalável e responder rapidamente a consultas complexas sem comprometer a performance do sistema principal.

A arquitetura deve garantir que cada tipo de dado seja armazenado no banco mais adequado para otimizar desempenho, escalabilidade e confiabilidade.

Quais passos um Arquiteto de Soluções deve seguir para estruturar essa solução corretamente?

**Resposta correta:** Utilizar Amazon RDS para armazenar transações financeiras e Amazon DynamoDB para armazenar recomendações personalizadas.

**Explicação:** O Amazon RDS é ideal para transações bancárias, pois suporta ACID (Atomicidade, Consistência, Isolamento e Durabilidade), garantindo que os dados financeiros sejam registrados de maneira confiável. O Amazon DynamoDB, sendo um banco NoSQL altamente escalável, é perfeito para armazenar e consultar dados não estruturados de recomendação rapidamente, sem comprometer a performance da aplicação principal.

**Explicação geral:** Para garantir segurança, escalabilidade e eficiência, a melhor abordagem para essa fintech é combinar bancos SQL e NoSQL, utilizando cada um para o cenário mais adequado:

Amazon RDS é a escolha certa para armazenar transações financeiras, pois bancos de dados relacionais como MySQL, PostgreSQL ou Aurora garantem transações ACID e suporte a queries SQL complexas.

Amazon DynamoDB é ideal para armazenar recomendações personalizadas, pois suporta escalabilidade automática, baixa latência e permite que a aplicação acesse rapidamente dados não estruturados sem comprometer a performance do banco de dados transacional.

O uso combinado dessas tecnologias garante que a aplicação tenha segurança e confiabilidade para operações críticas e, ao mesmo tempo, consiga processar recomendações de forma rápida e escalável.

Essa arquitetura aproveita o melhor dos dois mundos, garantindo um banco relacional confiável para transações e um banco NoSQL eficiente para consultas rápidas e escaláveis.

Escolhendo entre bancos de dados SQL e NoSQL na AWS

---

## Pergunta 22

Uma empresa global que utiliza múltiplas contas da AWS deseja centralizar o gerenciamento para otimizar segurança, conformidade e controle de custos. Para isso, o Arquiteto de Soluções precisa recomendar um serviço que permita gerenciar contas de forma hierárquica, aplicando políticas centralizadas de acesso e faturamento consolidado.

A solução deve garantir que as equipes de TI e Finanças possam monitorar e controlar o uso dos recursos de maneira eficiente, mantendo a governança sobre a infraestrutura distribuída.

Quais ações devem ser implementadas para atender a esses requisitos?

**Resposta correta:** Criar uma organização no AWS Organizations, definir unidades organizacionais (OUs) e aplicar Service Control Policies (SCPs) para gerenciar acessos.

**Explicação:** Essa é a melhor abordagem, pois o AWS Organizations permite agrupar contas hierarquicamente, aplicar políticas de segurança e conformidade (SCPs) e consolidar faturamento. Isso garante governança centralizada e facilita o gerenciamento de várias contas.

**Explicação geral:** Para gerenciar múltiplas contas de forma segura e eficiente, o Arquiteto de Soluções deve seguir este procedimento:

Criar uma organização no AWS Organizations para centralizar o gerenciamento de contas.

Definir Unidades Organizacionais (OUs) para segmentar contas com base em equipes, projetos ou requisitos regulatórios.

Aplicar Service Control Policies (SCPs) para restringir ações e definir permissões em nível organizacional.

Ativar o faturamento consolidado, garantindo que todas as contas sejam gerenciadas em um único painel financeiro.

Monitorar segurança e conformidade com AWS Security Hub e AWS Config, garantindo que as melhores práticas sejam aplicadas a todas as contas.

Essa abordagem melhora a governança, otimiza custos e reduz riscos operacionais, garantindo que a empresa tenha controle total sobre sua infraestrutura na AWS.

AWS Organizations – Gerenciamento de Contas e Governança

---

## Pergunta 23

Um ataque DDoS pode gerar grandes custos em soluções que escalam sob demanda, pois a infraestrutura seria automaticamente provisionada para lidar com o tráfego malicioso. Para mitigar esse risco, a AWS oferece o serviço Shield, que protege contra ataques DDoS.

Quais serviços possuem essa proteção gratuita por padrão? (selecione 2 alternativas)

**Respostas corretas:**
- **Route 53**
  - *Explicação:* O Route 53 é um serviço global e altamente resiliente, sendo automaticamente protegido pelo AWS Shield Standard contra ataques DDoS de DNS.
- **CloudFront**
  - *Explicação:* O CloudFront reduz o impacto de ataques DDoS ao distribuir tráfego em pontos de presença globais e incluir proteção integrada do AWS Shield Standard.

**Explicação geral:** O AWS Shield é um serviço gerenciado que protege recursos na AWS contra ataques DDoS (Distributed Denial of Service), focando principalmente nas camadas 3 (Rede) e 4 (Transporte) do modelo OSI. Ele detecta e mitiga automaticamente ataques comuns, como SYN floods e amplificação de DNS.

A versão Shield Standard é gratuita e está habilitada por padrão para todos os clientes da AWS em serviços como o Amazon Route 53 e Amazon CloudFront. Esses serviços foram projetados para oferecer resiliência contra DDoS, utilizando redes globais distribuídas e recursos como cache em bordas.

O Shield Standard trabalha integrado ao AWS WAF e ao CloudFront, aproveitando regras de firewall configuradas para filtrar tráfego indesejado. Além disso, ele monitora o tráfego em tempo real e aplica mecanismos de mitigação automáticos.

Para maior proteção, o Shield Advanced, uma versão paga, oferece suporte 24/7 e proteção adicional a outros serviços, como EC2, ELB e EKS.

AWS Shield – Proteção contra DDoS

---

## Pergunta 24

Ao utilizar o AWS Cost Explorer, um Arquiteto de Soluções identificou que instâncias EC2 paradas (stopped) estão gerando custos inesperados. Após uma análise detalhada, ele percebeu que, mesmo sem consumo ativo de CPU e memória, as instâncias ainda continuam gerando cobranças.

Qual explicação poderia justificar o custo associado a instâncias nesse status?

**Resposta correta:** No status "stopped", o disco permanece ativo mesmo que o processamento, a memória e a rede estejam desligados.

**Explicação:** Quando uma instância EC2 está no estado "stopped", o armazenamento em EBS (Elastic Block Store) continua sendo cobrado, pois o disco ainda está provisionado para a instância, mesmo que CPU, memória e rede tenham sido desligados. Essa cobrança ocorre porque os volumes EBS persistentes não são liberados automaticamente ao parar a instância, garantindo que os dados armazenados sejam preservados para a próxima inicialização.

**Explicação geral:** Na AWS, ao parar uma instância EC2, os seguintes comportamentos ocorrem:

CPU, memória e rede são desligados, eliminando cobranças desses componentes.

Os volumes EBS continuam alocados, garantindo que os dados não sejam perdidos, mas gerando custos de armazenamento.

Elastic IPs associados a instâncias paradas continuam gerando cobrança, pois não estão em uso ativo.

Se a instância foi adquirida como Reserved Instance ou Savings Plan, a cobrança ocorre independentemente do estado.

Para evitar cobranças desnecessárias, o arquiteto pode optar por desanexar ou excluir os volumes EBS quando a instância for parada, além de liberar Elastic IPs não utilizados.

Encerrando ou Parando Instâncias EC2 e Custos Associados

---

## Pergunta 25

Uma empresa de tecnologia está realizando uma auditoria em seus backups armazenados no Amazon S3 e percebeu que a recuperação dos arquivos está levando até 12 horas, impactando os prazos de análise dos dados. O Arquiteto de Soluções foi chamado para diagnosticar a causa da lentidão e sugerir uma solução para otimizar a recuperação dos arquivos.

O que ele deve fazer para identificar a causa do problema?

**Resposta correta:** Identificar se os arquivos estão armazenados na classe S3 Glacier Deep Archive.

**Explicação:** O S3 Glacier Deep Archive é a opção mais econômica, mas pode levar até 12 horas para restaurar os dados.

**Explicação geral:** O Amazon S3 Glacier Deep Archive é a opção mais econômica para arquivamento de longo prazo, mas tem o tempo de recuperação mais alto, podendo levar até 12 horas para restaurar arquivos.

Para resolver esse problema, o arquiteto deve:

Verificar a classe de armazenamento dos arquivos no S3 e identificar se estão no Glacier Deep Archive.

Reavaliar a necessidade da empresa e sugerir uma classe de armazenamento mais adequada, como o S3 Glacier Instant Retrieval ou o S3 Standard-IA, para acelerar a recuperação.

Configurar uma política de ciclo de vida no S3, garantindo que os backups críticos sejam armazenados em uma classe que permita recuperação mais rápida quando necessário.

Essa abordagem equilibra custo e eficiência, garantindo que a empresa tenha dados acessíveis dentro dos prazos operacionais.

Amazon S3 Glacier Deep Archive – Armazenamento de Baixo Custo

---

## Pergunta 26

Uma empresa de e-learning lançou um site estático hospedado no Amazon S3, distribuído pelo Amazon CloudFront para otimizar o carregamento global. Inicialmente, o conteúdo estava disponível apenas em português, mas a empresa agora deseja oferecer versões em inglês e espanhol, direcionando automaticamente os usuários para a versão correta com base nos cookies de idioma definidos no navegador.

Quais ações o Arquiteto de Soluções deve implementar para atender a esse requisito?

**Resposta correta:** Criar uma função Lambda@Edge, configurar a inspeção dos cookies no CloudFront e reescrever as URLs para a versão correta do site.

**Explicação:** O Lambda@Edge permite executar código na borda da AWS, inspecionando cookies e redirecionando usuários dinamicamente para a versão apropriada do site.

**Explicação geral:** O Lambda@Edge permite executar código próximo aos usuários, inspecionando cookies, cabeçalhos e parâmetros em requisições do CloudFront. No contexto do site multilíngue, ele pode analisar o cookie de idioma e reescrever a URL para direcionar usuários para a versão correta (/en, /es, /pt). Essa abordagem melhora a personalização e reduz a latência ao executar o código diretamente nos Pontos de Presença (PoPs) da AWS. Além disso, elimina a necessidade de configurações complexas no Route 53 ou backend, garantindo redirecionamento dinâmico e eficiente.

Para personalizar a experiência do usuário com base em cookies de idioma, o arquiteto deve:

Criar uma função Lambda@Edge associada ao CloudFront, que inspeciona cookies HTTP enviados pelos navegadores.

Configurar a função para reescrever a URL da requisição, direcionando os usuários para /en, /es ou /pt, conforme o idioma armazenado no cookie.

Associar o Lambda@Edge ao comportamento do CloudFront, garantindo execução na borda para decisões de roteamento de baixa latência.

Lambda@Edge para personalização no Amazon CloudFront

---

## Pergunta 27

Um Arquiteto de Soluções precisa projetar uma arquitetura altamente resiliente para um sistema web na AWS. A aplicação deve garantir alta disponibilidade, eliminando pontos únicos de falha e utilizando serviços totalmente gerenciados para reduzir a necessidade de manutenção manual.

Quais ações devem ser implementadas para criar a solução mais tolerante a falhas?

Opções

**Resposta correta:** Implementar o front-end no S3, configurar o API Gateway para gerenciar requisições e utilizar o AWS Lambda no back-end.

**Explicação:** Essa é a solução mais resiliente, pois o S3 garante disponibilidade para o front-end, o API Gateway distribui requisições e o AWS Lambda escala automaticamente, eliminando dependência de servidores e aumentando a tolerância a falhas.

**Explicação geral:** Para uma solução resiliente e tolerante a falhas, o Arquiteto de Soluções deve:

Implementar o front-end no S3, garantindo alta durabilidade e eliminação de servidores.

Configurar o API Gateway para gerenciar requisições e aplicar segurança e escalabilidade.

Utilizar AWS Lambda no back-end, garantindo execução sob demanda e alta disponibilidade.

Habilitar o Amazon CloudFront para distribuir o conteúdo globalmente e reduzir latência.

Configurar failover com Route 53 para aumentar a resiliência em caso de falhas regionais.

AWS Well-Architected Framework – Resiliência

---

## Pergunta 28

Uma empresa opera uma aplicação em três camadas distribuídas em duas Zonas de Disponibilidade (AZs) dentro de uma VPC. Os bancos de dados estão localizados em sub-redes privadas e precisam realizar o download de atualizações da internet sem que as instâncias sejam expostas a acessos externos.

A solução deve ser segura, resiliente e econômica, garantindo que, caso uma Zona de Disponibilidade falhe, os bancos de dados da outra continuem operando normalmente com acesso à internet para atualizações.

Quais recursos devem ser implementados para atender a esse requisito da melhor forma?

**Resposta correta:** Implementar dois Gateways NAT, um em cada Zona de Disponibilidade.

**Explicação:** Para garantir alta disponibilidade e resiliência, a solução correta é implantar um NAT Gateway em cada AZ, garantindo que caso uma zona falhe, a outra continue funcionando normalmente. Como um NAT Gateway é vinculado a uma única AZ, a melhor prática é implementar um para cada AZ e configurar as tabelas de roteamento de modo que as instâncias privadas usem o NAT Gateway correspondente à sua AZ. Isso evita que falhas afetem toda a infraestrutura.

**Explicação geral:** A melhor solução para permitir que instâncias privadas baixem atualizações da internet sem expô-las a tráfego externo e garantindo resiliência é:

Criar um NAT Gateway para cada AZ, permitindo que instâncias privadas saquem atualizações da internet sem receber conexões externas.

Associar cada NAT Gateway a uma sub-rede pública em sua respectiva AZ, garantindo que, se uma AZ falhar, os bancos de dados na outra AZ ainda possam acessar a internet.

Configurar as tabelas de roteamento das sub-redes privadas, direcionando o tráfego de saída para o NAT Gateway da mesma AZ, evitando dependências entre zonas e aumentando a resiliência da arquitetura.

Essa configuração garante maior disponibilidade e evita um único ponto de falha, pois se uma AZ falhar, as instâncias privadas da outra continuam operando normalmente. Além disso, é mais econômica do que utilizar soluções como NAT Instances, pois o NAT Gateway é um serviço gerenciado com melhor escalabilidade e menos sobrecarga operacional.

Amazon VPC NAT Gateway – Melhor Prática para Alta Disponibilidade

---

## Pergunta 29

Um Arquiteto de Soluções recebeu um relatório indicando que, em determinados momentos do dia, uma aplicação sofre lentidão devido ao elevado número de acessos simultâneos ao banco de dados, sendo que aproximadamente 70% das operações são de leitura.

Qual recurso do Amazon RDS pode ser configurado de forma ágil e econômica para mitigar esse problema, e quais são os passos para habilitá-lo?

**Resposta correta:** No RDS, crie a Read Replica em Actions > Create Read Replica e configure. Atualize a aplicação para usar o endpoint da réplica para leituras.

**Explicação:** Essa é a melhor abordagem, pois uma Read Replica no RDS permite distribuir a carga de leitura para instâncias secundárias, reduzindo a sobrecarga no banco de dados primário. Após criar a réplica, basta atualizar a aplicação para direcionar consultas de leitura ao novo endpoint, garantindo melhor desempenho sem impactar as operações de escrita.

**Explicação geral:** O RDS possui muitas propriedades que trazem escalabilidade, disponibilidade e performance para os bancos de dados relacionais. As réplicas de leitura ( read replicas ) facilitam a escalabilidade de maneira elástica além dos limites de capacidade de uma única instância de DB para cargas de trabalho de banco de dados com uso intenso de leitura. Você pode criar uma ou mais réplicas de uma determinada instância de banco de dados de origem e atender ao tráfego de leitura de aplicações de alto volume de várias cópias dos seus dados.

Usando Read Replicas no Amazon RDS

---

## Pergunta 30

Uma empresa do setor financeiro está implantando um novo aplicativo que exige altos padrões de segurança para armazenar e transmitir dados confidenciais de clientes. O Arquiteto de Soluções precisa garantir que todos os dados armazenados no Amazon RDS sejam criptografados, bem como as conexões entre a aplicação e o banco de dados para proteger contra acessos não autorizados.

Quais ações ele deve implementar para atender a esse requisito?

**Resposta correta:** Habilitar a criptografia do banco de dados com KMS e configurar conexões seguras usando SSL/TLS.

**Explicação:** O AWS KMS protege dados armazenados no RDS, e o SSL/TLS criptografa o tráfego em trânsito, garantindo segurança de ponta a ponta.

**Explicação geral:** Para garantir a segurança dos dados armazenados e transmitidos no Amazon RDS, o arquiteto deve implementar as seguintes ações:

Criptografar os dados armazenados no RDS usando AWS Key Management Service (KMS) para garantir proteção contra acessos não autorizados no banco de dados.

Configurar SSL/TLS nas conexões entre a aplicação e o banco de dados para proteger os dados em trânsito contra interceptação.

Ativar a criptografia automática de snapshots e backups do RDS para garantir que todos os dados armazenados sejam protegidos mesmo em caso de recuperação.

Essas medidas garantem conformidade com requisitos regulatórios, segurança robusta contra acessos não autorizados e proteção contra vazamento de dados.

Amazon RDS – Criptografia de Dados com KMS e SSL/TLS

---

## Pergunta 31

Uma empresa do setor financeiro está escolhendo um banco de dados relacional na AWS para hospedar suas aplicações críticas, garantindo alta resiliência e disponibilidade. O Arquiteto de Soluções precisa selecionar um serviço que automaticamente replique os dados em três zonas de disponibilidade (AZs), proporcionando failover rápido, recuperação automática e desempenho otimizado.

Quais ações ele deve implementar para atender a esses requisitos?

**Resposta correta:** Implementar o Amazon Aurora, que distribui automaticamente o armazenamento em três zonas de disponibilidade e oferece failover rápido

**Explicação:** O Amazon Aurora mantém seis cópias dos dados distribuídas automaticamente em três AZs, garantindo alta resiliência e recuperação automática.

**Explicação geral:** O Amazon Aurora é a melhor escolha para alta disponibilidade e resiliência, pois:

Distribui automaticamente os dados em seis cópias, espalhadas por três AZs, garantindo redundância contínua.

Oferece failover automático em menos de 30 segundos, sem necessidade de reconfiguração do aplicativo.

Possui replicação síncrona nativa, otimizando a recuperação de falhas e minimizando impacto na performance.

Escala automaticamente o armazenamento até 128 TB, eliminando a necessidade de provisionamento manual.

Suporta até 15 réplicas de leitura, permitindo balanceamento de carga e escalabilidade horizontal.

Essa arquitetura garante alta disponibilidade, baixa latência e proteção contra falhas regionais, tornando o Aurora a melhor opção para aplicações críticas que exigem resiliência máxima.

Amazon Aurora – Replicação e Alta Disponibilidade

---

## Pergunta 32

Uma startup de tecnologia que utiliza múltiplos serviços na AWS está enfrentando dificuldades para acompanhar e prever seus custos mensais. Durante auditorias internas, a equipe identificou que os gastos variam significativamente, tornando difícil manter um planejamento financeiro adequado e evitar gastos inesperados.

O Arquiteto de Soluções precisa implementar ferramentas que ajudem a monitorar, prever e alertar sobre custos, permitindo que a empresa mantenha controle financeiro e tome decisões estratégicas com base no uso dos recursos.

Quais serviços da AWS devem ser utilizados para atender a esses requisitos? (Selecione 2 alternativas)

**Respostas corretas:**
- **Utilizar o AWS Cost Explorer para visualizar e prever padrões de custos com relatórios detalhados.**
  - *Explicação:* O AWS Cost Explorer permite analisar tendências de gastos, prever custos futuros e gerar relatórios personalizados, ajudando na tomada de decisões financeiras.
- **Configurar o AWS Budgets para definir limites de gastos e alertar a equipe quando os custos excederem o orçamento.**
  - *Explicação:* O AWS Budgets permite definir limites de orçamento e gerar alertas automáticos, garantindo que a equipe seja notificada quando os gastos atingirem um valor crítico.

**Explicação geral:** O AWS Cost Explorer permite visualizar e analisar tendências de gastos, fornecendo gráficos detalhados e relatórios personalizáveis para entender o uso dos serviços ao longo do tempo. Com ele, é possível prever custos futuros com base em padrões históricos, facilitando a tomada de decisões estratégicas. Já o AWS Budgets ajuda a controlar e monitorar gastos, permitindo que a empresa defina limites financeiros e receba alertas automáticos quando os custos ultrapassam os valores planejados. A integração entre essas ferramentas garante transparência financeira, possibilitando ajustes proativos na alocação de recursos e evitando surpresas na fatura mensal. Dessa forma, a startup consegue administrar seus custos com precisão, otimizando investimentos em nuvem.

AWS Cost Explorer – Análise e Previsão de Custos AWS Budgets – Definição de Orçamentos e Alertas

---

## Pergunta 33

Uma empresa global de varejo online sofreu com lentidão no site durante sua última campanha promocional devido ao alto tráfego simultâneo de usuários, resultando em perdas financeiras. O Arquiteto de Soluções precisa implementar uma solução para reduzir a latência e otimizar o roteamento do tráfego durante picos de acesso.

Qual abordagem deve ser adotada para garantir a melhor performance nesses períodos?

**Resposta correta:** Configurar o AWS Global Accelerator para otimizar o roteamento do tráfego globalmente e reduzir a latência.

**Explicação:** O AWS Global Accelerator melhora a performance global, redirecionando os usuários para o endpoint mais próximo via a rede da AWS, reduzindo latência e melhorando a disponibilidade.

**Explicação geral:** Por padrão, a comunicação dos usuários com o seu website é feita através da rede pública pela internet. Isso faz com que seus dados sejam trafegados juntos com bilhões de dados de outros usuários ao redor do mundo e algumas vezes pode apresentar lentidão.

O Global Accelerator é um serviço, que quando ativado, estabelece uma conexão do seu usuário com a sua infraestrutura particular através da rede global da AWS. Esse processo permite que os dados trafeguem iniciando pelos pontos de presença, que são instalações da AWS próxima dos usuários e sigam o fluxo por todos os componentes de redes da plataforma diminuindo drasticamente a concorrência de banda.

AWS Global Accelerator – Guia Oficial

---

## Pergunta 34

Uma startup que vende ebooks e audiobooks precisa armazenar esses conteúdos na AWS, garantindo que os arquivos sejam organizados separadamente, possam escalar conforme a demanda, e que a solução seja econômica e resiliente. Além disso, o armazenamento deve permitir acesso eficiente aos clientes sem necessidade de grandes ajustes manuais na infraestrutura.

Qual procedimento um Arquiteto de Soluções deve seguir para estruturar essa solução de forma econômica, resiliente e escalável?

**Resposta correta:** Criar dois Buckets no S3 e armazenar os dados em contêineres de objetos diferentes.

**Explicação:** O Amazon S3 é a melhor escolha para armazenamento escalável e econômico de ebooks e audiobooks, pois permite armazenar grandes volumes de arquivos com alta durabilidade. Criar dois buckets separados permite organizar ebooks e audiobooks de forma distinta, facilitando permissões e gerenciamento de acesso. O S3 também oferece diferentes classes de armazenamento, reduzindo custos para conteúdos menos acessados.

**Explicação geral:** A abordagem mais eficiente e econômica para essa startup é utilizar Amazon S3, separando ebooks e audiobooks em buckets diferentes para facilitar o gerenciamento de acessos, políticas de retenção e organização dos arquivos.

Criar dois buckets no S3: um para ebooks e outro para audiobooks, garantindo separação lógica dos conteúdos.

Definir permissões e políticas de acesso para cada bucket, permitindo que apenas usuários ou serviços autorizados possam acessar ou modificar os arquivos.

Utilizar classes de armazenamento apropriadas para otimizar custos, armazenando arquivos mais acessados na classe S3 Standard e arquivos menos acessados em S3 Standard-IA ou Glacier.

Opcionalmente, integrar com CloudFront para melhorar a entrega de arquivos, reduzindo latência para usuários globais.

Essa solução é escalável, pois permite armazenar qualquer quantidade de arquivos sem se preocupar com alocação de espaço, é econômica, pois reduz custos de armazenamento em comparação ao EBS, e é resiliente, pois os dados no S3 são replicados automaticamente em múltiplos data centers da AWS.

Amazon S3 – Armazenamento de Objetos Escalável

---

## Pergunta 35

Uma empresa farmacêutica precisa desenvolver um aplicativo baseado em eventos para gerenciar o estoque de medicamentos de forma automatizada. Sempre que houver uma entrada ou saída no estoque, o sistema deve notificar os serviços de vendas, compras e contabilidade em tempo real. Além disso, é necessário manter logs detalhados das atividades, garantindo auditoria e rastreabilidade das notificações enviadas entre os sistemas.

Qual é a melhor abordagem para integrar esses sistemas e registrar logs do processo?

**Resposta correta:** Implementar o SNS e habilitar a integração com o CloudWatch Logs.

**Explicação:** O Amazon SNS é a melhor solução para notificações instantâneas, permitindo que múltiplos sistemas assinem um tópico e recebam eventos imediatamente. Para registrar logs detalhados das mensagens enviadas, recebidas e falhas de entrega, a melhor abordagem é habilitar a integração do SNS com Amazon CloudWatch Logs, que permite monitorar a entrega de mensagens, rastrear falhas e analisar padrões de tráfego no sistema de eventos.

**Explicação geral:** Para garantir notificações eficientes entre os sistemas e manter logs detalhados do processo de eventos, o melhor procedimento é:

Criar um tópico no Amazon SNS para enviar notificações sobre alterações no estoque.

Configurar assinaturas no SNS para que os serviços de vendas, compras e contabilidade recebam notificações em tempo real.

Ativar a integração do SNS com Amazon CloudWatch Logs, permitindo capturar logs detalhados sobre o status das mensagens publicadas e entregues, falhas e tempo de processamento.

Criar alarmes no CloudWatch para monitorar falhas na entrega de mensagens e disparar alertas em caso de problemas operacionais.

Essa abordagem oferece baixa latência, rastreabilidade detalhada e maior confiabilidade, garantindo que as atualizações no estoque sejam propagadas de maneira eficiente e segura para todos os sistemas envolvidos.

Monitorando a entrega de mensagens do SNS com CloudWatch Logs

---

## Pergunta 36

Uma plataforma global de streaming armazena seus filmes e séries em buckets do Amazon S3, sendo esses arquivos seus principais ativos. O Arquiteto de Soluções precisa implementar mecanismos que aumentem a segurança e evitem exclusões acidentais ou acessos não autorizados. Para isso, ele deve adicionar uma camada de proteção extra, garantindo que apenas usuários autenticados e autorizados possam excluir arquivos críticos.

Quais ações ele deve implementar para aumentar a segurança dos dados armazenados no S3?

**Resposta correta:** Habilitar MFA Delete no bucket do S3, exigindo autenticação multifator para exclusões.

**Explicação:** O MFA Delete adiciona uma camada extra de segurança, exigindo um token gerado em dispositivo externo para deletar objetos no S3.

**Explicação geral:** Para evitar exclusões acidentais ou mal-intencionadas, o arquiteto deve implementar MFA Delete, que adiciona um segundo fator de autenticação ao excluir objetos no S3. Essa funcionalidade:

Exige um token MFA para deletar arquivos ou desativar a proteção contra exclusão acidental, reduzindo riscos de perda de dados.

Complementa outras camadas de segurança, como versionamento de objetos e controle de permissões via IAM e S3 Bucket Policies.

Garante conformidade com padrões de segurança, protegendo ativos essenciais da empresa contra exclusões não intencionais.

Essa solução aumenta a segurança operacional, protegendo conteúdos críticos e garantindo controle total sobre as exclusões no S3.

MFA Delete no Amazon S3

---

## Pergunta 37

Uma empresa de serviços financeiros precisa garantir conformidade com a LGPD (Lei Geral de Proteção de Dados) ao armazenar dados sensíveis de clientes no Amazon S3. A legislação exige que CPFs e RGs só sejam mantidos caso haja consentimento explícito dos titulares, o que demanda um processo contínuo para identificar automaticamente esses dados nos arquivos armazenados.

O Arquiteto de Soluções deve implementar uma estratégia ágil e automatizada para detectar e monitorar informações sensíveis, garantindo auditoria e conformidade legal.

Quais ações ele deve realizar para atender a esse requisito?

**Resposta correta:** Acessar o Console AWS, ativar o Amazon Macie, configurar as opções, integrar com um bucket S3 específico e concluir a configuração para análise automatizada dos dados confidenciais.

**Explicação:** O Amazon Macie usa machine learning para detectar e classificar automaticamente dados sensíveis em buckets do S3, facilitando auditorias e conformidade com a LGPD e outras regulamentações.

**Explicação geral:** O Amazon Macie é a solução ideal para identificar dados pessoais e sensíveis armazenados no Amazon S3, garantindo conformidade com LGPD, GDPR e outras regulamentações.

Machine Learning para análise automatizada: O Macie inspeciona automaticamente arquivos no S3 e detecta informações como CPF, RG, cartões de crédito e endereços.

Alertas e relatórios de conformidade: Ele gera notificações e insights sobre a presença de dados confidenciais, permitindo respostas rápidas para ajustes em políticas de segurança.

Escalabilidade e integração com outros serviços AWS: A solução se integra ao AWS Security Hub e CloudTrail, permitindo um monitoramento centralizado e seguro.

Amazon Macie – Descoberta e Proteção de Dados Sensíveis

---

## Pergunta 38

Um Arquiteto de Soluções implementou um e-book digital e o armazenou em um bucket do Amazon S3, junto com outros produtos digitais da empresa. Como parte de uma estratégia de marketing, a empresa deseja distribuir o e-book gratuitamente para clientes selecionados, permitindo acesso exclusivo por um período de 30 dias, sem tornar o bucket público e sem criar uma interface de login.

Quais ações devem ser adotadas para atender a esse requisito?

**Resposta correta:** Acessar o bucket, selecionar o objeto e compartilhar uma URL pré-autenticada (pre-signed URL) com os clientes.

**Explicação:** A pre-signed URL permite compartilhar o objeto com acesso controlado e expiração automática, garantindo segurança e restrição de tempo sem expor o bucket.

**Explicação geral:** Para oferecer acesso temporário e seguro ao e-book sem expor o bucket, o arquiteto deve:

Gerar uma pre-signed URL usando a AWS CLI ou SDKs da AWS, definindo tempo de expiração de 30 dias.

Compartilhar a URL diretamente com os clientes, garantindo acesso apenas dentro do período especificado.

Evitar exposição do bucket, mantendo permissões privadas e sem necessidade de autenticação adicional.

Essa abordagem garante segurança, controle de tempo e facilidade de distribuição, sem necessidade de interfaces complexas.

Gerando Pre-Signed URLs no Amazon S3

---

## Pergunta 39

Uma seguradora lançou um site estático hospedado no Amazon S3, contendo uma seção de FAQ (Frequently Asked Questions) para ajudar os clientes com dúvidas frequentes sobre seus produtos e serviços. No cálculo do custo dessa solução, quais processos de solicitação de dados não serão faturados?

**Resposta correta:** Solicitações DELETE e CANCEL

**Explicação:** O Amazon S3 não cobra pelas solicitações DELETE e CANCEL, pois remover objetos não gera consumo de armazenamento ou tráfego de rede significativo. Isso significa que a seguradora pode excluir arquivos sem incorrer em custos adicionais.

**Explicação geral:** O S3 pode ser faturado variando por região. Você paga somente pelo que usar. Não há cobrança mínima. Existem seis componentes de custo do Amazon S3 a serem considerados ao armazenar e gerenciar seus dados: preços de armazenamento, preços de solicitação e recuperação de dados, preços de transferência de dados e aceleração de transferência, preços de análises e gerenciamento de dados, preço de replicação, bem como o preço para processar seus dados com o S3 Object Lambda. Quase todos os processos de solicitação, chamadas de API, são cobrados.

Preços do Amazon S3 – Tipos de Solicitação

---

## Pergunta 40

Um Arquiteto de Soluções precisa projetar a infraestrutura de rede para um sistema empresarial em três camadas (web, aplicação e banco de dados) na AWS, garantindo alta disponibilidade e resiliência. A arquitetura deve ser distribuída em todas as Zonas de Disponibilidade da região de São Paulo (sa-east-1a, sa-east-1b, sa-east-1c), evitando pontos únicos de falha.

A VPC deve isolar corretamente os componentes, garantindo segurança, escalabilidade e balanceamento de carga entre as camadas.

Qual procedimento garante a quantidade mínima de sub-redes (subnets) necessárias para atender a esses requisitos?

**Resposta correta:** Criar 9 sub-redes, distribuindo cada camada (web, aplicação e banco) entre as 3 Zonas de Disponibilidade.

**Explicação:** Cada camada precisa de uma sub-rede por Zona de Disponibilidade, totalizando 9 sub-redes (3 para web, 3 para aplicação e 3 para banco de dados). Essa configuração garante redundância, permitindo failover em caso de falhas.

**Explicação geral:** Para garantir alta disponibilidade e resiliência, a arquitetura deve seguir estes princípios:

Distribuir os recursos entre todas as Zonas de Disponibilidade – Se uma Zona falhar, o sistema continua operando nas demais.

Criar pelo menos 3 sub-redes para cada camada – Dessa forma, cada camada terá uma sub-rede por Zona, garantindo redundância.

Utilizar balanceadores de carga – Elastic Load Balancer (ELB) para a camada web e Auto Scaling para escalar instâncias de aplicação.

Configurar segurança com grupos de segurança e ACLs – Controlando acessos entre camadas e prevenindo falhas de segurança.

Essa arquitetura minimiza riscos e garante que o sistema continue operando mesmo em caso de falhas em uma Zona de Disponibilidade.

Planejamento de Redes na AWS – Subnets e Zonas de Disponibilidade

---

## Pergunta 41

Uma empresa de tecnologia opera um banco de dados RDS que começou a apresentar gargalos devido ao alto volume de consultas simultâneas. Como as consultas são críticas e exigem dados sempre atualizados, a solução precisa garantir alta disponibilidade, escalabilidade e consistência imediata. O Arquiteto de Soluções deve propor uma estratégia que elimine os gargalos de leitura sem comprometer a integridade dos dados.

Quais ações ele deve implementar para atender a esse requisito?

**Resposta correta:** Implementar um Cluster Multi-AZ, configurar réplicas para leitura e distribuir a carga entre instâncias secundárias

**Explicação:** O Cluster Multi-AZ permite escalabilidade horizontal para leituras, garantindo alta disponibilidade com replicação síncrona e dados sempre atualizados.

**Explicação geral:** O Cluster Multi-AZ no Amazon RDS utiliza replicação síncrona, garantindo que os dados estejam sempre atualizados em todas as instâncias. Diferente do Multi-AZ tradicional, que apenas melhora a alta disponibilidade, o Cluster Multi-AZ distribui automaticamente consultas de leitura para instâncias secundárias, reduzindo a carga na primária e eliminando gargalos. Essa abordagem mantém latência baixa, escalabilidade e failover automático, tornando-se ideal para workloads críticas que exigem consistência imediata dos dados. Além disso, permite balanceamento de carga dinâmico, otimizando o desempenho do banco sem comprometer a integridade das transações.

Para resolver gargalos de leitura sem comprometer a consistência dos dados, o arquiteto deve:

Habilitar um Cluster Multi-AZ, que usa replicação síncrona, garantindo alta disponibilidade e dados sempre atualizados.

Criar instâncias secundárias no cluster para leitura, distribuindo automaticamente a carga de consultas sem afetar a instância principal.

Configurar balanceamento de carga nas réplicas, otimizando a alocação de recursos para melhorar a escalabilidade e a eficiência operacional.

Essa abordagem garante resiliência, consistência de dados em tempo real e eliminação de gargalos, tornando a solução ideal para workloads críticas e de alto desempenho.

Amazon RDS Multi-AZ Cluster

---

## Pergunta 42

Uma empresa do setor financeiro está migrando seu banco de dados para o Amazon Aurora e precisa garantir alta disponibilidade e recuperação rápida. O Arquiteto de Soluções deve considerar replicação automática, failover e crescimento dinâmico do armazenamento para manter a resiliência e o desempenho.

Quantas cópias dos dados o Aurora mantém e como elas são distribuídas nas zonas de disponibilidade?

**Resposta correta:** O Aurora distribui automaticamente os dados em 6 nós de armazenamento espalhados por três zonas de disponibilidade.

**Explicação:** O Amazon Aurora mantém seis cópias dos dados (dois por AZ), garantindo resiliência e recuperação automática.

**Explicação geral:** O Amazon Aurora garante alta disponibilidade e tolerância a falhas armazenando seis cópias dos dados, distribuídas automaticamente entre três zonas de disponibilidade (AZs) dentro da mesma região, com dois nós de armazenamento por AZ. Essa arquitetura protege contra falhas em disco e evita perda de dados, pois o Aurora pode recuperar automaticamente um nó corrompido sem impacto na operação. Além disso, o armazenamento cresce dinamicamente até 128 TB conforme a necessidade, eliminando o gerenciamento manual de capacidade. O Aurora também permite até 15 réplicas de leitura, que podem ser promovidas automaticamente em caso de falha na instância primária, garantindo failover rápido e continuidade do serviço. Esse modelo de replicação síncrona assegura baixa latência e alta resiliência, tornando o Aurora ideal para aplicações críticas que exigem desempenho otimizado e disponibilidade contínua.

Amazon Aurora – Replicação e Alta Disponibilidade

---

## Pergunta 43

Uma empresa brasileira está expandindo suas operações globalmente e planeja reproduzir sua infraestrutura em 10 países ao longo dos próximos 2 anos. Para cada novo país, a empresa deseja implementar rapidamente sua arquitetura de TI na região da AWS mais próxima, garantindo desempenho otimizado, consistência na configuração dos ambientes e facilidade de gerenciamento.

Quais passos um Arquiteto de Soluções deve seguir para garantir essa implementação global de forma eficiente?

**Resposta correta:** Criar templates no AWS CloudFormation para definir a infraestrutura como código e utilizá-los para replicar a arquitetura em todas as regiões desejadas.

**Explicação:** O AWS CloudFormation permite criar templates de infraestrutura como código (IaC), garantindo que a empresa reproduza a mesma configuração em todas as regiões da AWS sem necessidade de recriação manual. Esse processo reduz tempo de provisionamento, erros de configuração e facilita a escalabilidade global.

**Explicação geral:** No processo de expansão da empresas, um único template, com todos os recursos necessários pode ser definido e utilizado para replicar a infraestrutura em quantas regiões que forem necessárias.

O AWS CloudFormation é um serviço que te ajuda a modelar e configurar seus recursos da AWS, para que você gaste menos tempo gerenciando esses recursos e mais tempo se concentrando nas aplicações executadas na AWS. Você cria um modelo que descreve todos os recursos da AWS que você deseja e o CloudFormation cuida do provisionamento e da configuração desses recursos para você.

Se o seu aplicativo requer mais disponibilidade, é possível replicá-lo em várias regiões, de forma que se uma região se tornar indisponível, os usuários ainda podem usar o aplicativo em outras regiões. O desafio da replicação de seu aplicativo é que ele também exige que você replique seus recursos

Com o modelo(template) adequado, você pode implantar de uma só vez todos os recursos da AWS necessários para um aplicativo. Um modelo(template) é um arquivo de texto JSON ou YAML que contém as informações da configuração dos recursos da AWS que você deseja criar na pilha (stack).

AWS CloudFormation – Infraestrutura como Código

---

## Pergunta 44

Com o CloudFormation é possível instalar IAC - infraestrutura como código através de templates com declarações de recursos, parâmetros e funções. Qual é o resultado esperado para o trecho do template abaixo executado na região South America(São Paulo) sa-east-1 ?

Instance:

Type: ÁWS::EC2::Instance'

Properties:

ImageId: ami-2f41fd540989933fb1

InstanceType: "t3.micro"

KeyName: "INSTANCIA1"

AvalilabilityZone: !Select [ 1, !GetAZs '']

**Resposta correta:** o lançamento de uma instância EC2 t3. micro na zona de disponibilidade sa-east-1b

**Explicação:** A função !GetAZs lista todas as Zonas de Disponibilidade da região em ordem alfabética, e o índice [1] seleciona a segunda AZ da lista.

**Explicação geral:** A função !GetAZs no AWS CloudFormation retorna uma lista ordenada de zonas de disponibilidade (AZs) da região especificada, enquanto !Select [1, !GetAZs ''] seleciona a segunda zona da lista. Na região sa-east-1 (São Paulo), essa zona geralmente é sa-east-1b, o que significa que a instância EC2 será criada lá. Esse método é útil para distribuir recursos automaticamente sem depender de nomes fixos de AZs, aumentando resiliência e balanceamento de carga. O template especifica a AMI, tipo de instância e chave SSH, garantindo que o recurso seja provisionado corretamente. Contudo, um erro no template (digitação incorreta de "AvalilabilityZone" em vez de "AvailabilityZone") pode impedir a implantação. O arquiteto deve revisar a sintaxe para garantir que a configuração seja aplicada corretamente e a instância seja lançada na zona de disponibilidade correta da região especificada.

AWS CloudFormation – Funções !Select e !GetAZs

---

## Pergunta 45

Uma empresa de e-commerce deseja processar eventos em tempo real gerados pelo site, como cliques, interações de usuários e atualizações de estoque. Para isso, o Arquiteto de Soluções escolheu o Amazon Kinesis, que permite ingestão, processamento e análise contínua dos dados.

Para garantir desempenho ideal, é necessário considerar os limites de tamanho dos fragmentos (shards) usados para ingestão e consumo de dados.

Quais são, respectivamente, os tamanhos máximos permitidos para ingestão e consumo de dados por shard no Kinesis Data Streams?

**Resposta correta:** 1 MB de ingestão e 2 MB de consumo.

**Explicação:** Cada shard do Kinesis pode ingerir até 1 MB por segundo ou 1.000 registros por segundo e permite consumo de até 2 MB por segundo por consumidor.

**Explicação geral:** O Amazon Kinesis Data Streams é uma solução escalável para processamento de dados em tempo real, onde os shards definem capacidade de ingestão e consumo:

Ingestão: Cada shard suporta até 1 MB/s ou 1.000 registros por segundo, limitando a entrada de dados.

Consumo: Cada shard permite que consumidores leiam até 2 MB/s, possibilitando múltiplos consumidores simultâneos.

Escalabilidade: Se o volume de dados exceder os limites, novos shards podem ser adicionados dinamicamente para aumentar a capacidade do stream.

Essa abordagem permite que a empresa capture eventos do site em tempo real, gere insights imediatos e reaja rapidamente a mudanças, garantindo eficiência no processamento de dados.

Amazon Kinesis Data Streams – Limites de Shards

---

## Pergunta 46

Uma empresa de varejo opera um site de vendas altamente disponível hospedado na região de São Paulo (sa-east-1) e precisa garantir que pelo menos 12 instâncias EC2 estejam sempre ativas, mesmo que uma Zona de Disponibilidade (AZ) falhe.

O Arquiteto de Soluções deve definir uma estratégia de distribuição de instâncias entre as Zonas de Disponibilidade para garantir redundância e continuidade operacional, minimizando o impacto de possíveis falhas.

Qual configuração arquitetônica atenderia a esse requisito?

**Resposta correta:** Distribuir 6 instâncias EC2 em cada uma das Zonas de Disponibilidade sa-east-1a, sa-east-1b e sa-east-1c.

**Explicação:** Com essa configuração, mesmo que uma AZ fique inoperante, as duas AZs restantes terão juntas 12 instâncias, garantindo alta disponibilidade.

**Explicação geral:** Para garantir alta disponibilidade e tolerância a falhas, a arquitetura deve distribuir as instâncias de forma equilibrada entre todas as AZs disponíveis na região:

Cada zona recebe 6 instâncias, totalizando 18 no ambiente ativo.

Se uma AZ falhar, as outras duas AZs mantêm juntas 12 instâncias, garantindo continuidade operacional.

A configuração permite Auto Scaling, ajustando a capacidade conforme a demanda.

Elastic Load Balancer (ELB) pode ser utilizado para distribuir o tráfego entre as AZs ativas.

Essa abordagem segue as melhores práticas da AWS para alta disponibilidade, garantindo resiliência e escalabilidade do site.

AWS Well-Architected Framework – Alta Disponibilidade e Resiliência

---

## Pergunta 47

Uma startup que realiza validação de identidade utiliza o Amazon Simple Queue Service (SQS) para desacoplar seus sistemas. Na operação, uma aplicação de cadastro de clientes envia mensagens para uma aplicação de detecção de fraudes, que avalia a autenticidade do cliente cadastrado. Após a leitura da mensagem na fila, o microsserviço de fraudes processa a solicitação em 5 minutos e retorna a resposta da avaliação para uma segunda fila. Um Arquiteto de Soluções identificou a presença de mensagens de avaliação duplicadas na segunda fila, provenientes de instâncias diferentes do microsserviço de fraudes.

Quais fatores poderiam estar contribuindo para essa redundância de mensagens?

**Resposta correta:** O SQS está configurado com o tempo limite de visibilidade padrão

**Explicação:** O tempo limite de visibilidade padrão do SQS é de 30 segundos, o que significa que, se uma mensagem não for processada dentro desse tempo, ela volta para a fila e pode ser lida novamente por outra instância. Como o processamento leva 300 segundos (5 minutos), a mensagem é reprocessada antes da conclusão, gerando duplicatas. Para evitar isso, o timeout de visibilidade deve ser aumentado para pelo menos 300 segundos.

**Explicação geral:** A visibilidade em 300 segundos evitaria que a mensagem fosse lida antes do microsserviço de fraudes ter o tempo de  processar retirar a mensagem da fila. Quando um consumidor recebe e processa uma mensagem de uma fila, ela permanece na fila. O Amazon SQS não exclui a mensagem automaticamente. Como o Amazon SQS é um sistema distribuído, não há garantia de que o consumidor realmente receba a mensagem (por exemplo, por causa de um problema de conectividade ou um problema na aplicação consumidora). Desse modo, o consumidor deve excluir a mensagem da fila após o recebimento e processamento.

Logo após uma mensagem ser recebida, ela permanece na fila. Para evitar que outros consumidores processem a mensagem novamente, o Amazon SQS define um tempo limite de visibilidade , um período durante o qual o Amazon SQS impede que outros consumidores recebam e processem a mensagem. O tempo limite de visibilidade padrão para uma mensagem é de 30 segundos. Como o serviço demora 5 minutos para processar a mensagem, quando ela fica visível outro microsserviço inicia o processo e as respostas são postadas mais de uma vez.

Amazon SQS

---

## Pergunta 48

Uma plataforma global de cursos online deseja personalizar a experiência dos alunos com base na localização e no idioma, garantindo que cada usuário seja direcionado para a infraestrutura mais próxima e adequada. Para isso, o Arquiteto de Soluções precisa configurar uma estratégia de roteamento eficiente no Amazon Route 53, garantindo baixa latência e melhor experiência do usuário.

Quais ações ele deve implementar para atender a esse requisito?

**Resposta correta:** Criar registros no Route 53 com a Geolocation Routing Policy, associando cada região estratégica.

**Explicação:** A Geolocation Routing Policy direciona os usuários com base no país ou continente, garantindo personalização de serviços e menor latência.

**Explicação geral:** Para garantir que os alunos acessem a infraestrutura mais próxima e personalizada, o Arquiteto de Soluções deve:

Criar registros DNS no Route 53 usando a Geolocation Routing Policy para direcionar tráfego com base na localização geográfica dos usuários.

Definir endpoints regionais para cada uma das 10 regiões estratégicas, garantindo menor latência e melhor desempenho.

Configurar regras de fallback para usuários que não tenham um endpoint correspondente, garantindo acesso alternativo à aplicação.

Essa abordagem otimiza a performance, melhora a experiência do usuário e reduz a carga em servidores centrais.

Amazon Route 53 – Geolocation Routing Policy

---

## Pergunta 49

Uma empresa multinacional utiliza AWS Organizations para gerenciar contas de desenvolvimento, teste e produção. A equipe de segurança determinou que nenhuma conta pode utilizar o MySQL no Amazon RDS. O Arquiteto de Soluções precisa aplicar essa restrição de forma centralizada e inalterável.

Quais ações ele deve adotar para garantir essa proibição?

**Resposta correta:** Criar uma política de controle de serviço (SCP) no AWS Organizations para negar explicitamente o uso do MySQL no RDS.

**Explicação:** As Service Control Policies (SCPs) bloqueiam serviços em todas as contas da organização, garantindo conformidade centralizada.

**Explicação geral:** Políticas de controle de serviço (Service Control Policies) do AWS Organizations.  Na questão está RDS MySql, mas poderia ser qualquer serviço que a empresa quisesse restringir de forma  em nível organizacional, em todas as contas.

As políticas de controle de serviço (SCPs) são um tipo de política organizacional que você pode usar para gerenciar permissões na sua organização. As SCPs oferecem controle central sobre as permissões máximas disponíveis para todas as contas da organização. As SCPs te ajudam a garantir que as suas contas permaneçam dentro das diretrizes de controle de acesso da sua organização

Service Control Policies (SCPs) – AWS Organizations

---

## Pergunta 50

O AWS Certificate Manager fornece criptografia para dados confidenciais em trânsito e autenticação por meio de certificados SSL/TLS, garantindo a identidade do site e protegendo conexões entre navegadores e aplicativos.

Sobre SSL/TLS, quais das seguintes afirmações é incorreta ?

**Resposta correta:** O SSL/TLS já está habilitado por padrão nas urls de objetos do S3

**Explicação:** No Amazon S3, as URLs padrão utilizam HTTP por padrão, sendo necessário especificar HTTPS manualmente ou configurar um CloudFront com SSL/TLS.

**Explicação geral:** O SSL/TLS não é ativado automaticamente para URLs padrão dos objetos armazenados no Amazon S3. Isso significa que, ao acessar essas URLs diretamente sem configurar SSL/TLS, os dados transmitidos entre o cliente e o S3 não estarão protegidos contra interceptações. Para garantir a criptografia em trânsito, é necessário acessar os objetos por meio de endpoints que suportam HTTPS. Configurar buckets S3 para obrigar conexões seguras (HTTPS) também é uma prática recomendada para proteger os dados.

Embora o Amazon S3 suporte conexões seguras via HTTPS, os objetos armazenados no serviço podem ser acessados via HTTP, dependendo das configurações do bucket. Para garantir segurança total, o arquiteto deve:

Configurar o acesso ao S3 via HTTPS, bloqueando conexões HTTP não seguras.

Habilitar um CloudFront com certificados ACM, assegurando criptografia e melhor desempenho global.

Aplicar políticas de segurança via IAM e S3 Bucket Policies para restringir acessos não seguros.

Essa abordagem garante proteção total dos dados em trânsito, impedindo vazamentos e ataques cibernéticos.

AWS Certificate Manager

---

## Pergunta 51

Um Arquiteto de Soluções está projetando uma infraestrutura de alto desempenho na AWS para suportar uma aplicação de aprendizado de máquina (machine learning) que requer baixa latência e alta largura de banda na comunicação entre instâncias EC2. O objetivo é garantir máximo desempenho para treinamento distribuído de modelos complexos.

Quais passos ele deve seguir para implementar essa solução?

**Resposta correta:** Implementar um grupo de posicionamento de cluster. Habilitar um dispositivo de rede EFA.

**Explicação:** Para maximizar a performance, a solução ideal é implementar um grupo de posicionamento de cluster, garantindo que todas as instâncias EC2 fiquem fisicamente próximas no mesmo data center, reduzindo a latência na comunicação. O Elastic Fabric Adapter (EFA) deve ser habilitado para oferecer suporte a baixa latência e alta largura de banda na comunicação entre instâncias, essencial para aplicações distribuídas de aprendizado de máquina.

**Explicação geral:** Para otimizar o desempenho de uma aplicação distribuída de machine learning na AWS, o melhor procedimento é:

Criar um grupo de posicionamento de cluster, garantindo que todas as instâncias EC2 estejam no mesmo rack físico dentro do data center. Isso reduz a latência e aumenta a largura de banda da comunicação entre elas.

Utilizar instâncias EC2 otimizadas para machine learning, como as da família P4, P3 ou Inf1, que oferecem GPUs de alto desempenho para acelerar treinamentos.

Habilitar o Elastic Fabric Adapter (EFA) para melhorar a comunicação entre instâncias, permitindo latência ultrabaixa e throughput superior, essencial para treinamentos distribuídos e computação de alto desempenho (HPC).

Escolher um tipo de instância EC2 compatível com EFA, garantindo que a rede seja otimizada para workloads de machine learning.

Essa abordagem garante máximo desempenho para treinamento de modelos distribuídos, reduzindo o tempo necessário para processar grandes volumes de dados e melhorando a eficiência da aplicação.

Elastic Fabric Adapter (EFA) – Comunicação de baixa latência para HPC e Machine Learning

---

## Pergunta 52

Uma empresa de tecnologia desenvolveu uma aplicação em três camadas distribuídas em 9 sub-redes dentro de uma VPC. Agora, para atender novas demandas do negócio, o Arquiteto de Soluções precisa garantir que parte dessa infraestrutura tenha acesso à internet, permitindo comunicação com usuários externos e serviços públicos da AWS.

Quais ações ele deve implementar para habilitar essa comunicação externa?

**Resposta correta:** Configurar um Internet Gateway (IGW) e associá-lo à VPC.

**Explicação:** O Internet Gateway é um serviço essencial para permitir tráfego de entrada e saída da VPC para a Internet.

**Explicação geral:** Um Internet Gateway (IGW)  é um componente da VPC horizontalmente dimensionado, redundante e altamente disponível que permite a comunicação entre a VPC e a Internet.

Um gateway da internet oferece suporte para tráfego IPv4 e IPv6. Não causa riscos de disponibilidade ou restrições de largura de banda no tráfego de rede. Não há custo adicional por ter um gateway da Internet na sua conta

Para permitir comunicação da VPC com a Internet, o arquiteto deve:

Criar e associar um Internet Gateway (IGW) à VPC, estabelecendo conectividade pública.

Modificar a tabela de rotas para permitir que sub-redes públicas direcionem o tráfego para o IGW.

Configurar regras apropriadas nos Security Groups e NACLs para permitir tráfego de entrada e saída de forma segura.

Essa abordagem garante que as instâncias nas sub-redes públicas possam acessar e serem acessadas pela Internet, atendendo às necessidades do negócio.

Internet Gateway no Amazon VPC

---

## Pergunta 53

Uma empresa de e-commerce foi alertada sobre a falta de resiliência em sua infraestrutura na AWS, colocando em risco a continuidade do serviço em caso de falhas. O Arquiteto de Soluções precisa redesenhar a arquitetura para garantir alta disponibilidade e redundância, utilizando a quantidade mínima de componentes necessários.

Quais ações ele deve implementar para criar uma arquitetura resiliente?

**Resposta correta:** Configurar 1 Internet Gateway, 2 NAT Gateways e 2 instâncias EC2.

**Explicação:** Essa configuração usa o mínimo de componentes necessários para garantir alta disponibilidade e failover automático em múltiplas zonas de disponibilidade.

**Explicação geral:** Para garantir resiliência e continuidade dos serviços, o arquiteto deve:

Manter um único Internet Gateway na VPC para permitir acesso externo às instâncias públicas.

Configurar dois NAT Gateways em duas zonas de disponibilidade (AZs) para evitar que uma falha de rede afete as instâncias privadas.

Distribuir as instâncias EC2 entre duas AZs, garantindo que o serviço continue operando mesmo em caso de falha parcial da infraestrutura.

Essa configuração garante alta disponibilidade e resiliência ao usar um Internet Gateway para permitir acesso externo, enquanto os dois NAT Gateways asseguram que as instâncias em sub-redes privadas mantenham conectividade com a internet mesmo em caso de falha de uma zona de disponibilidade (AZ). Distribuir duas instâncias EC2 em diferentes AZs evita downtime completo caso uma zona fique inativa. O NAT Gateway é zonal, ou seja, se houver apenas um e a AZ falhar, as instâncias privadas perderão conectividade. Ao usar dois NAT Gateways, um em cada AZ, a arquitetura garante failover automático e mantém a comunicação segura para downloads de atualizações, integrações de API e acesso a serviços externos sem expor as instâncias privadas diretamente à internet. Essa solução equilibra custos e resiliência, tornando-se a abordagem recomendada para aplicações críticas.

Alta Disponibilidade com NAT Gateway na AWS

---

## Pergunta 54

Um Arquiteto de Soluções precisa projetar uma arquitetura assíncrona e escalável para um sistema distribuído onde uma única mensagem deve ser replicada e enviada para múltiplos serviços ao mesmo tempo. O objetivo é garantir que diferentes microsserviços recebam notificações simultaneamente, permitindo a execução de múltiplos processos independentes sem que um serviço dependa do outro.

A solução deve ser resiliente e desacoplada, garantindo que, ao publicar uma mensagem, ela seja automaticamente distribuída para vários consumidores, como filas SQS, funções Lambda ou APIs HTTP, sem necessidade de interação direta entre os sistemas.

Quais ações devem ser implementadas para atender a esse requisito?

**Resposta correta:** Configurar um tópico SNS para publicar mensagens e distribuir para múltiplas filas SQS, Lambda Functions ou endpoints HTTP, implementando um padrão Fanout.

**Explicação:** Essa é a melhor abordagem, pois o Amazon SNS permite o fanout, onde uma única mensagem publicada em um tópico é automaticamente replicada para vários destinos simultaneamente, garantindo desacoplamento, escalabilidade e entrega eficiente para diferentes serviços.

**Explicação geral:** Funout é um cenário onde uma única mensagem é entregue para mais de um serviço. como fluxos de entrega do Kinesis Data Firehose, filas do Amazon SQS, endpoints HTTP (S) e funções do Lambda. Isso permite o processamento paralelo assíncrono e pode ser usado em vários contextos.

Um exemplo comum:

Um vídeo é postado para ser processado e gerar 5 novos vídeos de tamanhos diferentes. Após o upload do vídeo original é publicada uma mensagem no SNS, que é recebida por 5 SQS assinantes para disparar os microsserviços que vão fazer as 5 versões do vídeo e salvá-los no S3 de forma paralela e assíncrona.

Para implementar um padrão fanout escalável e resiliente, o Arquiteto de Soluções deve seguir este procedimento:

Criar um tópico no Amazon SNS, que será o canal central de distribuição das mensagens.

Configurar múltiplos assinantes, como filas SQS (Standard ou FIFO), funções Lambda ou endpoints HTTP, garantindo que cada um receba as mensagens publicadas no SNS.

Definir políticas de acesso no SNS e SQS, permitindo que apenas serviços autorizados possam publicar e consumir mensagens.

Habilitar Dead Letter Queues (DLQ) para filas SQS, garantindo resiliência e evitando perda de mensagens em caso de falha na entrega.

Monitorar a entrega de mensagens com Amazon CloudWatch e rastrear eventos com AWS X-Ray para otimização da arquitetura.

Essa solução garante que qualquer número de consumidores receba a mesma mensagem sem dependências diretas, melhorando desempenho, escalabilidade e resiliência da aplicação.

Publicação e Entrega de Mensagens com SNS e SQS (Fanout)

---

## Pergunta 55

Resiliência refere-se à habilidade de uma carga de trabalho se restabelecer após interrupções na infraestrutura. Ao empregar a AWS, torna-se viável classificar os serviços com base nessa capacidade, diferenciando entre aqueles com maior e menor resiliência.

Quais serviços possuem maior resiliência para compor uma solução de arquitetura?

**Resposta correta:** Route 53, IAM

**Explicação:** Resilientes globalmente quando, por padrão, estão hospedados em várias regiões da AWS e  disponíveis mesmo que algumas regiões caiam. - IAM e Route 53. São os mais resilientes, por padrão.

**Explicação geral:** Quanto a resiliência, os serviços podem ser classificado em:

Resilientes globalmente quando, por padrão, estão hospedados em várias regiões da AWS e  disponíveis mesmo que algumas regiões caiam. - IAM e Route 53. São os mais resilientes, por padrão.

Resilientes regionalmente quando, por padrão estão hospedados em mais de uma zona de disponibilidade de uma região, e disponíveis se uma delas cair. - Api Gateway, S3.

Resilientes na Zona de Disponibilidade quando, por padrão são hospedados em uma única zona de disponibilidade e para aumentar resiliência é necessário configurar - EBS, EC2 - RDS.

Quando se lança instâncias EC2 é importante se atentar como é feita a distribuição das mesmas espalhadas em mais de uma zona de disponibilidade.

Resiliência

---

## Pergunta 56

Uma empresa de tecnologia está se preparando para lançar um aplicativo com demanda computacional imprevisível, exigindo alta disponibilidade e sem interrupções. Como o tráfego pode variar inesperadamente, o Arquiteto de Soluções precisa escolher um modelo de precificação do Amazon EC2 que garanta escalabilidade e operação contínua, sem risco de desligamentos automáticos.

Quais opções ele deve utilizar para hospedar essa aplicação de forma segura e escalável?

(selecione 2 alternativas)

**Respostas corretas:**
- **Usar instâncias Sob Demanda pagas por hora para garantir disponibilidade sem risco de interrupções.**
  - *Explicação:* A cobrança por hora também se aplica a instâncias Sob Demanda, sendo ideal para cargas de trabalho imprevisíveis e contínuas.
- **Usar instâncias Sob Demanda pagas por segundo para flexibilidade e escalabilidade automática.**
  - *Explicação:* As instâncias Sob Demanda são cobradas por segundo, permitindo escalabilidade automática sem compromisso de longo prazo.

**Explicação geral:** Para aplicações imprevisíveis que não podem ser interrompidas, o modelo de instância Sob Demanda é a melhor escolha, pois:

Não exige compromisso de longo prazo, permitindo ajuste dinâmico de acordo com a necessidade.

Garante disponibilidade contínua, pois não é encerrado automaticamente, como acontece com instâncias Spot.

Oferece flexibilidade de pagamento, com cobrança por segundo (para Linux) ou por hora (para Windows e outras licenças específicas).

Ideal para novos aplicativos, onde a carga de trabalho ainda não é previsível o suficiente para Reserved Instances ou Savings Plans.

Amazon EC2 – Modelos de Preços

---

## Pergunta 57

Uma empresa de cartões de crédito está implementando um processo assíncrono para análise de fraudes. A solução envolve funções AWS Lambda que coletam dados do cliente em sistemas externos e um microsserviço no Fargate que processa esses dados em um motor de decisão.

O Arquiteto de Soluções precisa garantir que todas as etapas sejam executadas na sequência correta, com controle de fluxo e monitoramento adequado.

Quais ações devem ser implementadas para integrar os serviços de forma eficiente?

**Resposta correta:** Criar um workflow no Step Functions, adicionar estados para acionar as funções Lambda e chamar o microsserviço no Fargate.

**Explicação:** O Step Functions permite orquestrar a execução de diferentes serviços na ordem correta, garantindo rastreamento, controle de fluxo e reexecução em caso de falha.

**Explicação geral:** O AWS Step Functions é a melhor solução para integrar serviços distribuídos, garantindo execução ordenada e controle do fluxo. Ele permite criar um workflow visual onde cada etapa aciona uma função Lambda ou um microsserviço no Fargate, garantindo que sejam chamados na sequência correta. Além disso, oferece rastreamento detalhado da execução, permitindo monitorar estados, logs e tempos de resposta. Em caso de falha, o Step Functions tenta reexecutar automaticamente ou pode seguir fluxos alternativos, garantindo resiliência. Com suporte nativo a paralelismo, espera e decisões condicionais, ele evita a necessidade de gerenciar estados no código. Essa abordagem reduz complexidade, melhora a confiabilidade e facilita a manutenção da solução.

AWS Step Functions – Orquestração de Workflows Serverless

---

## Pergunta 58

Um grupo do IAM permite agrupar usuários e administrar permissões de forma conjunta, conforme um perfil de acesso específico.

Quais são as três principais características desse serviço que devem ser consideradas ao utilizá-lo?

**Respostas corretas:**
- **O número e o tamanho dos recursos do IAM em uma conta da AWS são limitados.**
  - *Explicação:* A AWS impõe limites no número de grupos do IAM, políticas associadas e usuários em uma conta. Atualmente, por padrão, é permitido um máximo de 300 grupos por conta e 10 políticas por grupo. Se a empresa precisar de mais grupos ou usuários, será necessário solicitar um aumento de cota à AWS.
- **Os grupos de usuários não podem ser aninhados; eles podem conter apenas usuários, não outros grupos de usuários**
  - *Explicação:* Os grupos do IAM não podem ser aninhados, ou seja, um grupo não pode conter outro grupo. Isso significa que todas as permissões devem ser atribuídas diretamente ao grupo e aplicadas aos usuários pertencentes a ele, evitando hierarquias complexas de acesso.
- **Não existe um grupo de usuários padrão que inclua automaticamente todos os usuários da conta da AWS. Se você deseja ter um grupo de usuários como este, deve criá-lo e atribuir cada novo usuário a ele**
  - *Explicação:* A AWS não cria automaticamente um grupo de IAM padrão para incluir todos os usuários. Se a empresa quiser um grupo que inclua todos os usuários automaticamente, precisará criá-lo manualmente e garantir que cada novo usuário seja adicionado a esse grupo conforme necessário.

**Explicação geral:** O AWS IAM (Identity and Access Management) permite gerenciar identidades e permissões de forma segura e centralizada na AWS. Os grupos no IAM não podem ser aninhados, o que obriga os administradores a definir permissões diretamente nos grupos e associar usuários conforme necessário. Um usuário pode pertencer a múltiplos grupos, acumulando permissões, pois o IAM segue um modelo cumulativo, onde todas as permissões atribuídas a um usuário são somadas. Políticas de negação explícita sempre têm precedência, mesmo que outras políticas concedam acesso. Há limites no número de grupos e políticas, sendo o padrão de 300 grupos e 10 políticas por grupo. Para gestão avançada, recomenda-se integrar o IAM com AWS Organizations e AWS SSO (Single Sign-On). Seguir boas práticas de IAM ajuda a garantir segurança e conformidade, evitando acessos indevidos e melhorando o controle organizacional.

AWS IAM – Guia Oficial

---

## Pergunta 59

No modelo de responsabilidade compartilhada, é comum encontrar as expressões "segurança da nuvem", atribuída à AWS, e "segurança na nuvem", atribuída ao cliente.

Selecione as opções relacionadas à expressão "segurança da nuvem".

(selecione 3 alternativas)

**Respostas corretas:**
- **Redes**
  - *Explicação:* A AWS gerencia a infraestrutura de rede global, incluindo roteadores, firewalls físicos, segmentação de tráfego e prevenção contra ataques DDoS, garantindo conectividade segura e confiável.
- **Hardware**
  - *Explicação:* A AWS é responsável pelo hardware físico, incluindo servidores, armazenamento e equipamentos de rede, garantindo sua integridade, manutenção e atualizações para evitar falhas e vulnerabilidades.
- **Instalações**
  - *Explicação:* A AWS é responsável pelos data centers físicos, incluindo controle de acesso, energia, refrigeração e segurança perimetral, garantindo que os clientes não precisem gerenciar essa infraestrutura.

**Explicação geral:** O modelo de responsabilidade compartilhada da AWS divide a segurança em duas partes:

Segurança da Nuvem (Responsabilidade da AWS): Inclui infraestrutura física, hardware, rede e data centers. A AWS protege e mantém esses recursos para garantir alta disponibilidade e segurança.

Segurança na Nuvem (Responsabilidade do Cliente): Inclui configuração de serviços, criptografia, controle de acessos e gestão de dados. O cliente deve proteger seus próprios aplicativos e informações armazenadas.

Essa separação garante alta segurança e flexibilidade, permitindo que os clientes configurem suas aplicações de acordo com suas necessidades sem se preocupar com a infraestrutura subjacente.

Modelo de Responsabilidade Compartilhada da AWS

---

## Pergunta 60

Uma empresa de e-commerce está expandindo sua infraestrutura na AWS e precisa criar uma VPC bem estruturada para hospedar sua aplicação, garantindo segurança, alta disponibilidade e escalabilidade. A arquitetura deve suportar um ambiente distribuído, onde a aplicação web, o banco de dados e os serviços de cache sejam isolados corretamente, minimizando riscos de exposição desnecessária à internet. Além disso, a solução deve ser capaz de resistir a falhas em zonas de disponibilidade e permitir um balanceamento eficiente de tráfego para os usuários.

Quais passos um Arquiteto de Soluções deve seguir para implementar essa VPC corretamente?

**Resposta correta:** Criar uma VPC com sub-redes públicas para a camada de aplicação e privadas para o banco de dados, configurar um NAT Gateway para que as instâncias privadas acessem a internet e utilizar um Load Balancer para distribuir o tráfego

**Explicação:** A abordagem correta envolve criar uma VPC com sub-redes separadas para garantir segurança e escalabilidade. A camada de aplicação deve ser hospedada em sub-redes públicas e protegida por um Elastic Load Balancer, enquanto o banco de dados deve estar em sub-redes privadas para evitar exposição direta à internet. Um NAT Gateway permite que as instâncias privadas façam downloads de atualizações sem abrir conexões externas.

**Explicação geral:** Para implementar corretamente uma VPC para um e-commerce, o Arquiteto de Soluções deve seguir as melhores práticas:

Criar uma VPC que englobe toda a infraestrutura da aplicação.

Configurar sub-redes públicas e privadas:

Sub-redes públicas para hospedar servidores web e Load Balancers.

Sub-redes privadas para bancos de dados e caches, protegendo-os de acessos diretos da internet.

Utilizar um Load Balancer para distribuir o tráfego de usuários entre instâncias da camada de aplicação.

Configurar um NAT Gateway para permitir que instâncias privadas acessem a internet para atualizações sem ficarem expostas.

Gerenciar permissões com Security Groups e Network ACLs para controlar quem pode acessar cada camada da infraestrutura.

Essa solução garante segurança, pois protege dados sensíveis, alta disponibilidade, pois usa múltiplas zonas de disponibilidade, e escalabilidade, pois permite o crescimento do e-commerce sem necessidade de mudanças estruturais.

Melhores práticas para configurar uma VPC segura e escalável

---

## Pergunta 61

Uma empresa de mídia digital está migrando seu acervo de vídeos, áudios e imagens para a AWS e precisa configurar um ambiente seguro e eficiente para armazenar, distribuir e proteger esses arquivos. Para isso, deseja utilizar um serviço de armazenamento escalável, garantir distribuição global com baixa latência e implementar um controle de acesso que restrinja quem pode visualizar e baixar os arquivos.

Quais passos devem ser seguidos para configurar essa solução na AWS?

**Resposta correta:** Criar um bucket no S3, configurar o CloudFront para distribuição global e usar políticas do IAM para controle de acesso.

**Explicação:** Criar um bucket no Amazon S3 permite armazenar arquivos de forma escalável. O Amazon CloudFront melhora a entrega dos arquivos ao distribuí-los por edge locations globais, reduzindo a latência. Para garantir segurança, o controle de acesso deve ser configurado via políticas do IAM, permitindo que apenas usuários autorizados tenham acesso aos arquivos.

**Explicação geral:** Para garantir armazenamento escalável, distribuição global e segurança, o procedimento correto é:

Criar um bucket no S3 para armazenar os arquivos de mídia com alta durabilidade e escalabilidade.

Configurar o Amazon CloudFront como uma CDN (Content Delivery Network) para reduzir a latência e melhorar a experiência do usuário ao distribuir os arquivos globalmente.

Definir políticas de acesso via IAM e Bucket Policies, garantindo que apenas usuários ou serviços autorizados possam acessar ou baixar os arquivos, protegendo os dados contra acessos não autorizados.

Essa abordagem oferece baixo custo, alta escalabilidade e segurança reforçada, garantindo que os arquivos sejam acessíveis globalmente sem comprometer a integridade e a proteção dos dados.

Armazenamento e Distribuição de Conteúdo com S3 e CloudFront

---

## Pergunta 62

Uma empresa do setor financeiro precisa realizar auditorias periódicas em grandes volumes de logs armazenados no Amazon S3, incluindo CloudTrail e VPC FlowLogs, para monitorar acessos e detectar possíveis incidentes de segurança. O Arquiteto de Soluções deve definir uma estratégia eficiente para consultar os dados de forma rápida e econômica, sem mover os arquivos para um banco de dados relacional.

Quais ações devem ser adotadas para atender a esse requisito?

**Resposta correta:** Utilizar o Amazon Athena para executar queries diretamente sobre os logs no S3, sem necessidade de infraestrutura dedicada.

**Explicação:** O Athena é serverless, permitindo consultas diretas em arquivos armazenados no S3 sem a necessidade de banco de dados ou provisionamento de servidores, tornando a análise mais escalável e econômica.

**Explicação geral:** O Athena é a solução ideal para auditorias e consultas em grandes volumes de logs no S3, pois:

Não exige provisionamento de infraestrutura, sendo totalmente gerenciado e cobrado pelo volume de dados analisado.

Suporta diversos formatos de logs, incluindo JSON, Parquet, ORC e CSV, facilitando a análise sem necessidade de pré-processamento.

Permite consultas SQL diretas no S3, reduzindo custos e melhorando a escalabilidade em comparação com bancos de dados tradicionais.

Oferece integração nativa com CloudTrail e AWS Glue, permitindo catalogação automática e consultas estruturadas.

Amazon Athena – Serviço de Consultas Serverless

---

## Pergunta 63

Uma fintech global precisa implementar um plano de Recuperação de Desastres (DR) para garantir continuidade dos serviços financeiros em caso de falhas críticas na infraestrutura. O objetivo é minimizar tempo de inatividade (RTO) e perda de dados (RPO), garantindo que os clientes possam continuar operando sem impacto significativo.

O Arquiteto de Soluções deve recomendar estratégias de recuperação que permitam a restauração rápida da infraestrutura e dados, otimizando a disponibilidade e a resiliência do sistema.

Quais abordagens garantem os menores tempos de recuperação e melhor atendimento às métricas RTO e RPO? (Selecione 2 alternativas)

**Respostas corretas:**
- **Configurar uma estratégia Ativo-Ativo (Active-Active), operando múltiplas regiões simultaneamente para recuperação instantânea.**
  - *Explicação:* O modelo Active-Active oferece os menores tempos de recuperação, pois não há necessidade de ativação, garantindo RTO e RPO próximos de zero.
- **Criar uma infraestrutura Quente em Espera (Warm Standby), mantendo uma versão reduzida do ambiente sempre disponível.**
  - *Explicação:* A abordagem Warm Standby reduz RTO, pois mantém uma infraestrutura ativa com capacidade reduzida, permitindo ativação imediata em caso de falha.

**Explicação geral:** Para garantir continuidade de serviços financeiros críticos, o arquiteto deve adotar estratégias de DR com baixa latência e alta disponibilidade:

Warm Standby mantém uma infraestrutura operacional mínima, reduzindo tempo de recuperação (RTO), pois os serviços podem ser escalados rapidamente para atender à demanda total.

Active-Active é a abordagem mais resiliente, pois múltiplas regiões operam simultaneamente, garantindo failover automático sem tempo de recuperação perceptível.

Pilot Light e Backup & Restore são opções mais lentas, pois exigem ativação e recuperação manual.

A escolha entre essas estratégias depende dos requisitos de custo e criticidade da aplicação.

Estratégias de Recuperação de Desastres na AWS

---

## Pergunta 64

Um Arquiteto de Soluções precisa atingir Eficiência de Performance ao projetar uma aplicação na AWS, garantindo baixa latência, escalabilidade eficiente e uso otimizado dos recursos computacionais. Seguindo as diretrizes do Well-Architected Framework, ele deve implementar práticas que reduzam o tempo de resposta e maximizem a capacidade de processamento sob demanda.

Quais ações podem ajudá-lo a atingir essa finalidade?

**Resposta correta:** Utilizar balanceamento de carga global no Route 53, configurar Auto Scaling e replicar dados entre múltiplas regiões

**Explicação:** Essa abordagem reduz latência e melhora escalabilidade, distribuindo tráfego de forma eficiente, ajustando automaticamente a capacidade dos recursos e garantindo replicação de dados para minimizar atrasos.

**Explicação geral:** O pilar de Eficiência de Performance do Well-Architected Framework orienta arquitetos a projetar sistemas que maximizam desempenho e minimizam desperdícios.

Balanceamento de carga global no Route 53 distribui tráfego entre regiões, reduzindo latência para usuários em diferentes locais.

Auto Scaling ajusta automaticamente a capacidade computacional, garantindo desempenho ideal sem desperdício de recursos.

Replicação de dados entre múltiplas regiões melhora tempos de resposta e permite recuperação rápida em caso de falha.

Essas práticas garantem baixo custo, escalabilidade sob demanda e alta performance para aplicações distribuídas.

AWS Well-Architected Framework – Eficiência de Performance

---

## Pergunta 65

ma empresa de tecnologia está revisando o controle de acesso de seus desenvolvedores aos recursos da AWS, como computação, banco de dados e filas de mensagens. O Arquiteto de Soluções precisa garantir que as permissões no IAM sejam aplicadas corretamente, respeitando as regras de segurança e conformidade da organização.

No AWS Identity and Access Management (IAM), as políticas são compostas por declarações em JSON, onde regras de permissão e negação são processadas para determinar o acesso final dos usuários.

Quais ações devem ser consideradas para garantir que as regras sejam aplicadas corretamente?

**Resposta correta:** Aplicar a regra de Explicit DENY (Negação Explícita), bloqueando a ação independentemente de outras permissões concedidas.

**Explicação:** A negação explícita (Explicit DENY) sempre tem prioridade sobre qualquer permissão concedida, garantindo que um usuário nunca possa acessar um recurso se houver uma política bloqueando essa ação.

**Explicação geral:** O modelo de permissões do AWS IAM segue uma hierarquia clara para determinar se um usuário pode acessar um recurso:

Negação Padrão (Default DENY): Todos os acessos são negados por padrão até que permissões explícitas sejam concedidas.

Permissão Explícita (Explicit ALLOW): Permissões são concedidas apenas quando especificadas em uma política.

Negação Explícita (Explicit DENY): Se uma regra de negação explícita for aplicada, ela sempre tem prioridade e bloqueia o acesso, mesmo que permissões explícitas existam.

Essa abordagem garante que regras críticas de segurança possam ser aplicadas sem risco de acessos indevidos, permitindo um controle granular sobre os recursos da AWS.

Controle de Acesso no AWS IAM – Avaliação de Políticas

---
