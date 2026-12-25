# Solutions Architect Associate (SAA-C03) - 5 - Resultados

> **Resumo:** Tentativa 1 Todos os domínios Todos os domínios · 65 todos · 36 correto · 29 incorreto · 0 ignorado

## Pergunta 1

Uma organização opera diversos aplicativos web essenciais na AWS e busca obter visibilidade sobre possíveis ameaças, visando proteger-se contra ataques DDoS complexos e avançados.

O que um Arquiteto de Soluções deve fazer para incorporar à estrutura desses aplicativos, um serviço para garantir o cumprimento desses requisitos de segurança?

**Resposta correta:** Acessar o console do AWS Shield, navegar para "Shield Advanced", selecionar o recurso desejado e clicar em "Activate Shield Advanced".

**Explicação:** O AWS Shield Advanced oferece proteção avançada contra ataques DDoS, incluindo monitoramento detalhado, resposta automatizada a ameaças e suporte de especialistas da AWS. É necessário ativá-lo no console e associá-lo aos recursos que precisam de proteção.

**Explicação geral:** O AWS Shield Advanced oferece proteção contra ataques DDoS complexos e avançados, pois utiliza tecnologia avançada de mitigação em tempo real para identificar e neutralizar ameaças. Ele fornece visibilidade detalhada e relatórios sobre ataques, permitindo uma resposta rápida e eficiente. Além disso, o Shield Advanced integra-se com o AWS WAF, oferecendo camadas adicionais de defesa. Os clientes têm acesso a um time de resposta a incidentes (DRT) da AWS, que oferece suporte especializado durante ataques. Por fim, ele inclui proteção financeira contra custos de escalonamento decorrentes de ataques, garantindo segurança econômica além da tecnológica.

Para ativá-lo é necessário acessar o console do AWS Shield, navegar para "Shield Advanced", selecionar o recurso desejado e clicar em "Activate Shield Advanced".

AWS Shield

---

## Pergunta 2

Uma fintech de dados deseja integrar sua plataforma de dados na AWS com a plataforma de dados de terceiros para melhorar análises e relatórios.

Quais passos um Arquiteto de Soluções deve tomar para viabilizar essa integração?

**Resposta correta:** Acessar o Console da AWS, ir até o AWS Data Exchange; Escolher "Assinar Datasets";  Selecionar fornecedores e datasets desejados; Configurar a integração com o Amazon S3, incluindo a configuração do Parquet (Apache Parquet); Aceitar os termos e iniciar a assinatura.

**Explicação:** O Parquet é um formato amplamente utilizado por provedores de dados, e a integração com o S3 facilita o uso em análises.

**Explicação geral:** O AWS Data Exchange é um serviço que facilita a descoberta, assinatura e integração de datasets de terceiros diretamente no ecossistema AWS. Ele é ideal para empresas que desejam enriquecer suas análises ou desenvolver soluções baseadas em dados sem a necessidade de criar datasets internamente. O processo envolve acessar o console, explorar datasets disponíveis, assinar os desejados e configurar a integração com Amazon S3, onde os dados ficam disponíveis para consumo.

O formato Apache Parquet, frequentemente utilizado por provedores, é otimizado para análises em larga escala. Ele organiza os dados de forma colunar, o que reduz o armazenamento necessário e melhora o desempenho das consultas, especialmente em ferramentas como Amazon Athena, Redshift Spectrum e EMR. Essa eficiência faz do Parquet uma escolha ideal para grandes volumes de dados, permitindo processamento rápido e menor custo em análises complexas. Assim, o AWS Data Exchange oferece uma solução robusta para acesso a dados de terceiros com formatos ideais para análise.

AWS Data Exchange

---

## Pergunta 3

Um Arquiteto de Soluções foi designado para implementar uma solução de segurança que realize a filtragem e inspeção do tráfego de rede utilizando o AWS Network Firewall.

Como esse serviço pode ser configurado para aprimorar a detecção de ameaças?

**Resposta correta:** Configurando o AWS Network Firewall e integrando fontes externas de inteligência de ameaças, além de habilitar logs detalhados para análise.

**Explicação:** Essa configuração combina integração com inteligência de ameaças e monitoramento avançado, aproveitando as funcionalidades mais robustas do AWS Network Firewall para detectar e mitigar ataques.

**Explicação geral:** O AWS Network Firewall é um serviço gerenciado que fornece proteção avançada para redes em Amazon VPCs, permitindo inspeções detalhadas de tráfego, aplicação de políticas de segurança e integração com fontes externas de inteligência de ameaças. Ele suporta regras stateful (com estado) para monitorar conexões ativas e regras stateless (sem estado) para ações rápidas em pacotes específicos. O serviço é altamente personalizável, permitindo configurar listas de IPs bloqueados ou permitidos, filtrar tráfego com base em protocolos e portas, e criar regras detalhadas para atender a requisitos específicos de segurança.

AWS Network Firewall

---

## Pergunta 4

Um Arquiteto de Soluções optou pelo uso do AWS Transfer Family para realizar transferências seguras de arquivos entre os sistemas de armazenamento da AWS.

Quais protocolos são suportados por esse serviço?

(escolha 3 alternativas)

**Respostas corretas:**
- **FTP (File Transfer Protocol):**
  - *Explicação:* Embora o FTP não seja seguro por padrão, o AWS Transfer Family também suporta este protocolo, dependendo das necessidades do cliente.
- **SFTP (Secure File Transfer Protocol):**
  - *Explicação:* O SFTP é um protocolo seguro para transferência de arquivos baseado no SSH. O AWS Transfer Family suporta SFTP para oferecer alta segurança durante as transferências.
- **FTPS (File Transfer Protocol Secure):**
  - *Explicação:* O FTPS é uma extensão do FTP que adiciona segurança através do protocolo SSL/TLS. O AWS Transfer Family suporta FTPS para garantir proteção adicional.

**Explicação geral:** O AWS Transfer Family é um serviço gerenciado que facilita a transferência de arquivos para e da AWS usando protocolos tradicionais de transferência, como SFTP, FTPS, e FTP. Ele permite integração com serviços de armazenamento como Amazon S3 ou Amazon EFS, simplificando a configuração e garantindo escalabilidade. Protocolo como SMTP e IMAP são específicos para e-mails e não são compatíveis com o AWS Transfer Family.

AWS Transfer Family

---

## Pergunta 5

Uma empresa deseja migrar seus recursos computacionais para a AWS Cloud e precisa mapear sua infraestrutura existente, incluindo servidores e dependências entre aplicativos, para planejar melhor a migração.

Quais ações podem ser realizadas para atender a essa necessidade?

**Resposta correta:** Configurar o AWS Application Discovery Service para coletar dados sobre os servidores existentes e mapear as dependências entre os aplicativos.

**Explicação:** O AWS Application Discovery Service é projetado para coletar informações detalhadas sobre infraestrutura existente, como servidores, redes e dependências entre aplicativos, ajudando a planejar a migração para a AWS.

**Explicação geral:** O AWS Application Discovery Service é a ferramenta ideal para descobrir e avaliar dependências entre aplicativos e servidores antes de uma migração. Ele coleta informações detalhadas sobre a infraestrutura existente, como configurações de rede, desempenho e interconexões críticas. Essas informações ajudam a planejar a migração com precisão, reduzindo riscos e garantindo uma transição eficiente para a AWS. Embora serviços como o AWS Migration Hub e o CloudEndure Migration sejam úteis para monitoramento e execução da migração, eles não fornecem funcionalidades de descoberta e mapeamento automático de dependências.

AWS Application Discovery Service

---

## Pergunta 6

Uma empresa está configurando pipelines de dados automatizados na AWS para transferir e transformar grandes volumes de dados entre diferentes serviços. O time técnico está estudando o AWS Data Pipeline e deseja entender quais são os elementos fundamentais que compõem sua estrutura para implementar a solução de forma eficiente. Quais são os elementos fundamentais que compõem a estrutura do AWS Data Pipeline?

**Respostas corretas:**
- **Atividades**
  - *Explicação:* As Atividades são componentes fundamentais do AWS Data Pipeline, responsáveis por especificar o trabalho que deve ser realizado, como executar um script ou mover dados.
- **Dutos**
  - *Explicação:* Os Dutos representam a lógica de orquestração no AWS Data Pipeline, conectando diferentes componentes e garantindo que as atividades sejam executadas na ordem correta.
- **Recursos de Dados**
  - *Explicação:* Recursos de Dados são usados para identificar de onde os dados serão extraídos ou para onde serão transferidos, como Amazon S3, DynamoDB ou bancos de dados externos.

**Explicação geral:** O AWS Data Pipeline é composto por elementos fundamentais que trabalham juntos para orquestrar a movimentação e transformação de dados.

Atividades: Representam as ações específicas que o pipeline deve realizar, como mover, copiar ou processar dados.

Dutos: Orquestram a execução de atividades, garantindo que elas sejam realizadas na sequência correta e de acordo com as dependências definidas.

Recursos de Dados: Definem as origens e destinos para as operações realizadas pelo pipeline, permitindo a integração com serviços da AWS e fontes externas.

Esses elementos são a base do AWS Data Pipeline, garantindo flexibilidade e escalabilidade na execução de fluxos de dados automatizados. AWS Data Pipeline

---

## Pergunta 7

O portal de vendas de uma companhia aérea enfrenta interrupções recorrentes devido à elevada quantidade de solicitações não autorizadas de páginas feitas por bots.

Qual abordagem é viável para assegurar a proteção desse site contra esse tipo de ataque?

**Resposta correta:** Configurar o AWS WAF para bloquear tráfego malicioso, criando regras explícitas para limitar o número de requisições e bloquear bots conhecidos com listas gerenciadas.

**Explicação:** O AWS WAF permite criar regras detalhadas para bloquear padrões de tráfego malicioso, como altas taxas de requisições e bots conhecidos. Ele oferece integração com listas de IPs e bots para proteção avançada.

**Explicação geral:** A solução mais eficaz para proteger o site contra bots maliciosos é o AWS WAF, que permite criar regras explícitas para gerenciar tráfego web. Ele suporta controle de taxas de requisições, bloqueio baseado em listas de bots gerenciadas e detecção de padrões de ataque como SQL Injection ou XSS. Embora o AWS Shield complemente essa proteção em nível de infraestrutura, ele não atende à necessidade específica de proteção granular no tráfego HTTP. Outros serviços, como o Macie e o Inspector, têm funcionalidades diferentes e não são projetados para lidar com tráfego web diretamente.

AWS WAF

---

## Pergunta 8

Uma empresa precisa atender a requisitos de conformidade estabelecidos em contratos com clientes, garantindo que dados e aplicativos sejam criptografados com chaves armazenadas em um dispositivo de hardware seguro.

Qual abordagem seria a mais eficaz para atender a esse requisito?

**Resposta correta:** Configurar o AWS CloudHSM para armazenar e gerenciar chaves de criptografia em hardware seguro e utilizá-lo para proteger dados e aplicativos.

**Explicação:** O AWS CloudHSM oferece dispositivos de hardware dedicados para gerenciar e armazenar chaves de criptografia, atendendo a requisitos rigorosos de conformidade. Ele é ideal para cenários que exigem alto controle sobre o gerenciamento de chaves, garantindo que sejam armazenadas em dispositivos de hardware seguros.

**Explicação geral:** O AWS CloudHSM é a solução ideal para atender requisitos de conformidade que exigem armazenamento de chaves de criptografia em dispositivos de hardware dedicados. Ele fornece um ambiente seguro e controlado para gerenciamento de chaves, permitindo que as organizações tenham total controle sobre suas operações de criptografia. O CloudHSM é compatível com padrões de segurança como FIPS 140-2 Nível 3, garantindo que os dados sejam protegidos conforme exigências contratuais e regulamentares. Essa abordagem é amplamente utilizada em setores como financeiro, saúde e governamental.

AWS CloudHSM

---

## Pergunta 9

Uma empresa mantém um repositório central de dados em um data lake no Amazon S3, governado pelo AWS Lake Formation. Agora, a empresa precisa cruzar esses dados com informações operacionais armazenadas em um banco de dados Amazon Aurora MySQL para análise no Amazon QuickSight.

Além disso, é necessário controlar o acesso a nível de coluna, garantindo que a equipe de marketing possa visualizar apenas um subconjunto específico de colunas do banco de dados. A empresa busca uma solução com a menor sobrecarga operacional possível.

Qual abordagem atenderá melhor a esses requisitos?

**Resposta correta:** Utilizar um blueprint do AWS Lake Formation para ingerir os dados do banco de dados para o data lake no S3; Configurar regras de acesso no Lake Formation para restringir o acesso a nível de coluna no QuickSight; Usar o Amazon Athena como fonte de dados no QuickSight.

**Explicação:** O AWS Lake Formation é projetado para governança centralizada de dados e permite definir políticas de acesso a nível de coluna. O Amazon Athena consulta os dados diretamente do S3 sem a necessidade de movimentação adicional, reduzindo a sobrecarga operacional.

**Explicação geral:** A melhor solução para garantir controle de acesso a nível de coluna com a menor sobrecarga operacional envolve o AWS Lake Formation e Amazon Athena, pois:

AWS Lake Formation:

Gerencia permissões detalhadas dentro do data lake, incluindo controle de acesso a nível de coluna.

Reduz a necessidade de pipelines manuais para filtragem de dados.

Centraliza a governança, garantindo que cada equipe acesse somente os dados permitidos.

Amazon Athena:

Permite consultas diretas ao Amazon S3 sem necessidade de movimentação de dados.

Compatível com o QuickSight, otimizando a experiência analítica sem a necessidade de ETL adicional.

Amazon QuickSight:

Acessa os dados filtrados via Athena, respeitando as permissões definidas no Lake Formation.

Garante que a equipe de marketing veja apenas as colunas autorizadas, sem necessidade de intervenção manual contínua.

Essa abordagem reduz custos e complexidade, eliminando a necessidade de pipelines extras e processamento redundante. AWS Lake Formation

---

## Pergunta 10

Uma equipe de operações está procurando uma ferramenta para monitorar e visualizar métricas operacionais de várias fontes de dados, incluindo logs, métricas e dados de desempenho de sistemas. A equipe precisa de uma solução que permita criar dashboards interativos e visualizações avançadas para entender o comportamento da infraestrutura e aplicativos em tempo real.

Como o Arquiteto de Soluções deve proceder para implementar essa solução e resolver esse problema?

**Resposta correta:** Configurar o Amazon Managed Grafana para visualização e monitoramento de métricas operacionais; Conectar fontes de dados como Amazon CloudWatch, Prometheus ou Elasticsearch para criar dashboards interativos.

**Explicação:** O Amazon Managed Grafana é uma ferramenta de visualização e monitoramento projetada para criar dashboards interativos a partir de várias fontes de dados, incluindo logs e métricas operacionais, ajudando na análise de sistemas em tempo real.

**Explicação geral:** O Amazon Managed Grafana é uma solução gerenciada que permite a criação de dashboards interativos para visualizar e monitorar métricas e dados operacionais de várias fontes. Ele se integra facilmente a serviços como Amazon CloudWatch, Prometheus e Elasticsearch, permitindo que as equipes acompanhem o desempenho e detectem anomalias em tempo real. Essa solução é ideal para melhorar a observabilidade de sistemas e infraestrutura. Amazon Managed Grafana

---

## Pergunta 11

O Chief Data Officer (CDO) de um Banco de Investimentos deseja implementar um data lake para consolidar dados de diversas fontes e democratizá-los de forma ágil, promovendo acesso eficiente, controle de segurança robusto e limpeza de dados automatizada. A solução deve simplificar a ingestão, catalogação e gerenciamento de permissões, permitindo que equipes de diferentes departamentos acessem os dados conforme suas necessidades específicas. Qual solução atenderá a esses requisitos?

**Resposta correta:** Configure o AWS Lake Formation; Crie um data lake centralizado, automatize a ingestão de dados, organize informações em um catálogo e gerencie permissões de acesso refinadas.

**Explicação:** O AWS Lake Formation é a solução ideal para criar e gerenciar data lakes. Ele permite consolidar dados de diversas fontes, automatizar sua movimentação e organização, catalogá-los para facilitar buscas e consultas, além de implementar controles de acesso refinados. Sua integração com outras ferramentas da AWS, como Amazon S3 e AWS Glue, promove escalabilidade e segurança, tornando-o uma solução robusta e eficiente para democratização de dados.

**Explicação geral:** AWS Lake Formation é uma solução gerenciada que facilita a criação e o gerenciamento de data lakes. Ele automatiza a ingestão e organização de dados provenientes de diversas fontes, como Amazon S3 e bancos de dados relacionais, e fornece um catálogo centralizado que permite buscas eficientes. Além disso, o Lake Formation oferece controles de acesso refinados baseados em funções e permissões, garantindo conformidade com políticas de segurança. O serviço também é integrado com ferramentas como Amazon Athena e Amazon QuickSight, possibilitando consultas e visualizações rápidas de dados, promovendo eficiência e agilidade para equipes de análise. AWS Lake Formation

---

## Pergunta 12

Uma empresa precisa criar uma rede virtual na AWS para hospedar suas aplicações e conectá-la a uma rede local (on-premises) de forma segura e eficiente.

Quais ações o Arquiteto de Soluções deve realizar para implementar essa solução?

**Resposta correta:** Criar uma Amazon VPC, configurar um AWS Site-to-Site VPN para estabelecer a conexão com a rede local e ajustar tabelas de rotas para integrar as sub-redes.

**Explicação:** O AWS Site-to-Site VPN é a solução mais comum e eficiente para conectar uma rede local a uma Amazon VPC. A configuração da VPN garante comunicação segura, enquanto as tabelas de rotas integram as sub-redes da VPC com a rede local.

**Explicação geral:** Para conectar uma Amazon VPC a uma rede local, o AWS Site-to-Site VPN é uma solução gerenciada que oferece segurança e confiabilidade. O processo envolve a configuração de um Customer Gateway na rede local e um Virtual Private Gateway na AWS. Após a configuração da VPN, as tabelas de rotas devem ser ajustadas para direcionar o tráfego entre as sub-redes da VPC e a rede on-premises. Essa abordagem é ideal para cenários em que a conexão direta via AWS Direct Connect não é necessária ou viável, garantindo integração eficiente e segura.

AWS Site-to-Site VPN

---

## Pergunta 13

Uma plataforma de streaming de esportes precisa oferecer acesso estável e escalável para milhões de usuários simultâneos, garantindo baixa latência e alta disponibilidade.

Qual é a melhor solução para suportar essa demanda com eficiência?

**Resposta correta:** Implantar o serviço em contêineres com Amazon EKS; Usar o Amazon ElastiCache para armazenamento em cache; Usar o Amazon Aurora para banco de dados escalável.

**Explicação:** O Amazon EKS permite a execução de contêineres Kubernetes de forma gerenciada, facilitando a escalabilidade automática e otimizando o uso de recursos computacionais para grandes volumes de usuários simultâneos. O Amazon ElastiCache reduz o tempo de resposta armazenando dados frequentemente acessados, minimizando consultas ao banco de dados. O Amazon Aurora fornece um banco de dados relacional altamente escalável e otimizado para grandes cargas de leitura e escrita, garantindo alta disponibilidade e desempenho para o serviço.

**Explicação geral:** A melhor solução combina Amazon EKS, Amazon ElastiCache e Amazon Aurora, garantindo baixa latência, escalabilidade e confiabilidade para um serviço de streaming em tempo real:

Amazon EKS → Gerencia contêineres Kubernetes de forma eficiente, garantindo alta disponibilidade e escalabilidade automática.

Amazon ElastiCache → Reduz latência e melhora a performance armazenando dados frequentemente acessados em cache, minimizando consultas ao banco de dados.

Amazon Aurora → Oferece replicação automática e escalabilidade, garantindo resistência a falhas e suporte a grandes volumes de dados.

Essa arquitetura garante que a plataforma suporte milhões de usuários simultâneos sem comprometer a qualidade do serviço, otimizando custos e reduzindo a necessidade de gerenciamento manual da infraestrutura.

---

## Pergunta 14

Uma empresa que utiliza aplicativos sem servidor e baseados em contêineres enfrenta desafios para garantir consistência e conformidade nas implantações. Cada equipe de desenvolvimento adota suas próprias configurações e padrões, o que dificulta a manutenção e aumenta os riscos de erros em ambientes de produção. O Arquiteto de Soluções foi encarregado de resolver esse problema, garantindo que todos os aplicativos sigam padrões definidos pela empresa.

Como ele deve proceder para configurar uma solução que padronize as implantações?

**Resposta correta:** Configurar o AWS Proton com modelos padrão de infraestrutura e aplicação; Definir pipelines automatizados de CI/CD para integração e entrega contínuas; Monitorar implantações para garantir conformidade contínua.

**Explicação:** O AWS Proton permite padronizar e automatizar a configuração, implantação e monitoramento de aplicativos sem servidor e baseados em contêineres, garantindo consistência e conformidade em todos os ambientes.

**Explicação geral:** O AWS Proton é a solução ideal para padronizar e gerenciar implantações de aplicativos sem servidor e baseados em contêineres. Ele permite criar modelos padronizados de infraestrutura e aplicação que todas as equipes devem seguir. Além disso, o Proton integra pipelines de CI/CD para automatizar a entrega e monitorar as implantações, garantindo conformidade e consistência em toda a organização.

Como configurar o AWS Proton para resolver o problema?

Criar modelos de infraestrutura e aplicação no AWS Proton: Configure modelos que definam padrões de infraestrutura e requisitos específicos de conformidade para todos os aplicativos.

Definir pipelines de integração e entrega contínuas (CI/CD): Integre o Proton com serviços como AWS CodePipeline e CodeBuild para automatizar implantações com base nos modelos definidos.

Monitorar e atualizar implantações existentes: Use o AWS Proton para monitorar aplicativos em execução e aplicar atualizações automáticas de conformidade e patches sempre que necessário.

AWS Proton

---

## Pergunta 15

Uma empresa enfrenta dificuldades para migrar sua infraestrutura local para a AWS Cloud devido à complexidade de seu ambiente de TI. Os aplicativos da empresa possuem dependências intricadas entre si, e é essencial garantir que a migração ocorra de forma ordenada, sem interrupções ou impactos negativos nos serviços críticos.

Como o Arquiteto de Soluções deve proceder para identificar e avaliar as dependências dos aplicativos antes da migração?

**Resposta correta:** Utilizar o AWS Application Discovery Service para mapear as dependências entre servidores e aplicativos e criar um plano de migração detalhado.

**Explicação:** O AWS Application Discovery Service é projetado para descobrir e avaliar automaticamente dependências em ambientes locais, permitindo o planejamento estruturado da migração para a nuvem.

**Explicação geral:** O AWS Application Discovery Service é a solução ideal para ajudar a empresa a entender as dependências entre aplicativos, servidores e bancos de dados antes da migração para a AWS. Ele coleta dados detalhados sobre o ambiente local e identifica fluxos de dados e interdependências, permitindo que o Arquiteto de Soluções planeje uma migração eficiente, reduzindo o risco de falhas ou interrupções durante o processo. AWS Application Discovery Service

---

## Pergunta 16

Uma aplicação web necessita incorporar um requisito de autenticação do usuário. Após o login, o sistema deve enviar um código por SMS para o número de telefone do usuário, a ser utilizado como dupla autenticação.

Qual é a abordagem mais eficiente para realizar essa implementação de forma ágil?

**Resposta correta:** Ativar o SMS como fator de MFA do Amazon Cognito

**Explicação:** O Amazon Cognito é o serviço ideal para gerenciar autenticação de usuários e permitir a configuração de Multi-Factor Authentication (MFA). A ativação do SMS como fator de MFA no Cognito é o método mais eficiente para atender ao requisito de enviar códigos por SMS para autenticação em duas etapas.

**Explicação geral:** O Amazon Cognito é um serviço completo para gerenciamento de usuários e autenticação em aplicações web e móveis. Ele oferece recursos como autenticação Multi-Fator (MFA), integração com provedores de identidade de terceiros (como Google e Facebook), gerenciamento de grupos de usuários, e conformidade com padrões de segurança. Para configurar MFA via SMS, o Cognito utiliza o Amazon SNS (Simple Notification Service) para enviar os códigos de autenticação. Com sua capacidade de escalar automaticamente e gerenciar milhares de usuários, o Cognito é ideal para aplicações modernas que precisam de segurança robusta e experiência de usuário integrada. Além disso, ele pode ser facilmente integrado com outros serviços da AWS, como API Gateway, Lambda e DynamoDB, para construir aplicações seguras e escaláveis. Documentação do Amazon Cognito

---

## Pergunta 17

Uma empresa situada em uma região com baixa conectividade com a internet deseja processar e transferir grandes volumes de dados de suas cargas de trabalho para a AWS de maneira eficiente e segura. O Arquiteto de Soluções foi encarregado de configurar e implementar uma solução que atenda a essas necessidades.

Qual é o procedimento que o Arquiteto de Soluções deve seguir para configurar e utilizar o serviço mais adequado da AWS?

**Resposta correta:** Utilizar o AWS Snowball Edge, solicitando o dispositivo via AWS Management Console, conectando-o à rede local, transferindo os dados utilizando a AWS CLI ou SDK, e devolvendo o dispositivo para que os dados sejam carregados na AWS.

**Explicação:** O Snowball edge é um dispositivo físico da família Snow utilizado para processar e migrar dados na escala de terabytes para a AWS, quando produzidos em localidades com baixa ou nenhuma conectividade com a Internet.

**Explicação geral:** O AWS Snowball Edge é a solução ideal para empresas em regiões com baixa conectividade. Ele permite transferir grandes volumes de dados de maneira eficiente e segura, além de suportar processamento local para cargas de trabalho híbridas. O processo envolve solicitar o dispositivo pelo AWS Management Console, conectá-lo à rede local, transferir os dados utilizando a AWS CLI ou SDK, e devolver o dispositivo para que os dados sejam carregados automaticamente no S3. Com sua capacidade de operar em ambientes com conectividade limitada, o Snowball Edge garante flexibilidade e confiabilidade no gerenciamento de dados. O Snowball edge é um dispositivo físico da família Snow utilizado para processar e migrar dados na escala de terabytes para a AWS, quando produzidos em localidades com baixa ou nenhuma conectividade com a Internet.  Pode ser encontrado em dois modelos: otimizado para armazenamento ou para computação. Apresenta dimensões de 548 mm x 320 mm x 501 mm, transportado por veículos.

O Snowmobile é um dispositivo físico da família Snow utilizado para migrar dados na escala de petabytes para a AWS. Apresenta dimensões de Contêiner de transporte de 45 pés, transportado por caminhão.

O Snowcone é o dispositivo mais compacto e portátil utilizado para migrar dados na escala de petabytes para a AWS. Apresenta dimensões de 227 mm x 148.6 mm x 82.65 mm. Documentação do AWS Snowball Edge

---

## Pergunta 18

Uma empresa utiliza instâncias EC2 para rodar suas aplicações, mas está enfrentando custos elevados e desempenho inconsistente em algumas cargas de trabalho. O objetivo é identificar como ajustar o tipo de instância e a configuração das máquinas para melhorar a eficiência de custo e o desempenho.

Quais informações o Arquiteto de Soluções deve considerar para obter recomendações de otimização utilizando o AWS Compute Optimizer?

**Resposta correta:** Configurações de instâncias EC2 e métricas de desempenho; Usar esses dados para identificar o tipo e a configuração de instância mais adequados.

**Explicação:** O AWS Compute Optimizer analisa configurações de instâncias EC2 e métricas como uso de CPU, memória e throughput para fornecer recomendações de otimização.

**Explicação geral:** O AWS Compute Optimizer fornece recomendações baseadas em métricas de desempenho coletadas do Amazon CloudWatch, como uso de CPU, memória, disco e throughput de rede, além das configurações atuais das instâncias EC2. Com base nesses dados, ele sugere alterações para reduzir custos e melhorar o desempenho. Essa análise ajuda a identificar tipos de instância sobredimensionados ou subdimensionados, permitindo à empresa tomar decisões informadas sobre a infraestrutura. AWS Compute Optimizer

---

## Pergunta 19

Uma empresa de mídia precisa transferir terabytes de arquivos de vídeo armazenados em seus data centers locais para a AWS, mas também deseja implementar uma solução para transferências contínuas de arquivos menores entre seus sistemas internos e o Amazon S3 usando protocolos padrão como SFTP.

Quais soluções da AWS são adequadas para atender a essas duas necessidades distintas?

**Resposta correta:** Utilizar o AWS Snowball Family para transferir grandes volumes de arquivos de vídeo fisicamente e o AWS Transfer Family para transferências contínuas de arquivos menores via SFTP.

**Explicação:** O AWS Snowball Family permite transferir grandes volumes de dados fisicamente usando dispositivos robustos e seguros, ideal para arquivos de vídeo massivos. Já o AWS Transfer Family suporta protocolos como SFTP, FTPS e FTP para transferências contínuas de arquivos menores diretamente para o Amazon S3.

**Explicação geral:** O AWS Snowball Family e o AWS Transfer Family atendem a necessidades distintas. O Snowball Family é ideal para transferir grandes volumes de dados fisicamente, reduzindo o tempo e custo de transferências em redes de baixa largura de banda. Ele é amplamente utilizado para migrações massivas ou arquivamento de dados. O Transfer Family, por outro lado, suporta protocolos padrão (SFTP, FTPS e FTP), permitindo transferências contínuas e integradas diretamente com o Amazon S3. Essas soluções combinadas oferecem flexibilidade e eficiência para diferentes cenários de transferência de dados.

AWS Snowball Family

AWS Transfer Family

---

## Pergunta 20

Um arquiteto de soluções e um engenheiro de dados estão encarregados de implementar um data lake em um sistema que centralize dados de várias fontes e permita acesso seguro e eficiente. Eles precisam seguir etapas claras para configurar a ingestão, organização, transformação e controle de acesso. Qual solução atenderá a esses requisitos e quais são os principais passos envolvidos na implementação usando o AWS Lake Formation?

**Resposta correta:** Criar um data lake, configurar conectores para fontes de dados, executar tarefas ETL (Extração, Transformação e Carga) e configurar as permissões de acesso.

**Explicação:** Esses são os passos principais no AWS Lake Formation: criar o data lake no Amazon S3, configurar conectores para ingestão de dados de fontes externas, realizar tarefas ETL para transformar e organizar os dados e configurar permissões refinadas para controlar o acesso.

**Explicação geral:** AWS Lake Formation é um serviço que simplifica a criação de data lakes na AWS. O processo envolve configurar o repositório de dados no Amazon S3, conectar fontes externas para ingestão, executar tarefas ETL com o AWS Glue para transformar os dados e aplicar permissões refinadas baseadas em funções. Esses passos garantem que os dados sejam acessíveis de forma segura e organizada, promovendo análise eficiente e escalabilidade. AWS Lake Formation

---

## Pergunta 21

Uma organização tem a necessidade de estabelecer processos de governança para os serviços de TI que foram validados e autorizados para utilização na AWS.

Qual seria a abordagem mais eficaz para um Arquiteto de Soluções criar um portfólio que habilite esses produtos?

**Resposta correta:** Acessar o Console da AWS; ir até o AWS Service Catalog; Criar um portfólio para agrupar os produtos relacionados; Criar um produto dentro do portfólio, que representa o recurso ou serviço que os usuários podem provisionar.

**Explicação:** O AWS Service Catalog é a solução ideal para criar e gerenciar portfólios que agrupam recursos ou serviços validados para uso. Ele ajuda a garantir a governança e o controle sobre os recursos provisionados.

**Explicação geral:** O AWS Service Catalog permite gerenciar centralmente serviços de TI, aplicações, recursos e metadados implantados para obter uma governança consistente de seus modelos de infraestrutura como código (IaC). Com o AWS Service Catalog, você pode atender aos seus requisitos de conformidade e garantir que seus clientes possam implantar rapidamente os serviços de TI aprovados de que precisam.

AWS Service Catalog

---

## Pergunta 22

Uma empresa de e-commerce precisa processar e analisar grandes volumes de transações em tempo real para detectar fraudes e personalizar recomendações para clientes. Para isso, o Arquiteto de Soluções escolheu o Amazon Keyspaces como banco de dados escalável e de baixa latência, mas precisa integrá-lo a outro serviço para processar os dados em tempo real e gerar insights acionáveis.

Qual procedimento deve ser implementado para atender a essa necessidade?

**Resposta correta:** Configurar o Amazon Keyspaces para armazenar as transações; Integrar o Keyspaces com o Amazon Kinesis Data Analytics para processar os eventos em tempo real; Criar um fluxo de dados para detectar padrões suspeitos e alertar o sistema antifraude.

**Explicação:** O Amazon Keyspaces armazena grandes volumes de dados, enquanto o Amazon Kinesis Data Analytics processa os eventos em tempo real, permitindo a detecção rápida de fraudes e insights para personalização.

**Explicação geral:** O Amazon Keyspaces é um banco de dados altamente escalável e compatível com Apache Cassandra, ideal para armazenar grandes volumes de transações sem necessidade de gerenciar servidores. Para processar essas transações em tempo real, o Amazon Kinesis Data Analytics permite executar consultas SQL diretamente sobre os dados, detectando padrões de fraude e gerando alertas automaticamente. Essa abordagem elimina a necessidade de servidores adicionais, garantindo baixo custo, alta escalabilidade e uma solução sem gerenciamento manual de infraestrutura.

Amazon Keyspaces | Amazon Kinesis Data Analytics

---

## Pergunta 23

Uma empresa administra um ecossistema composto por mais de 30 contas, cada uma gerenciando diversos produtos de maneira independente.

Como é possível agrupar essas contas para realizar o gerenciamento consolidado de custos?

**Resposta correta:** Acessando o AWS Organization, criando uma organização, organizando contas em Unidades Organizacionais (OUs) e aplicando políticas de gerenciamento.

**Explicação:** O AWS Organizations é a ferramenta central para criar uma estrutura hierárquica de contas, organizá-las em Unidades Organizacionais (OUs), consolidar faturas e aplicar Service Control Policies (SCPs) para governança centralizada.

**Explicação geral:** O AWS Organizations é a ferramenta ideal para consolidar contas AWS, pois permite agrupar várias contas em uma hierarquia estruturada de Unidades Organizacionais (OUs). Além disso, ele facilita a governança centralizada aplicando Service Control Policies (SCPs) para limitar permissões de forma global. O recurso de consolidação de custos fornece uma visão única das faturas, simplificando a gestão financeira da empresa. Com o AWS Organizations, a empresa pode gerenciar custos e políticas de forma integrada, garantindo maior controle sobre o ecossistema.

AWS Organizations

---

## Pergunta 24

Uma empresa deseja utilizar o Cassandra para gerenciar grandes volumes de dados, garantindo alta disponibilidade, tolerância a falhas e escalabilidade linear. No entanto, a equipe de TI enfrenta desafios na manutenção e operação do banco de dados, como gerenciamento de infraestrutura, aplicação de patches e backup automatizado. A empresa busca uma solução que ofereça a flexibilidade do Cassandra sem a complexidade operacional de gerenciá-lo manualmente.

Como o Arquiteto de Soluções deve proceder para atender a essa necessidade?

**Resposta correta:** Implementar o Amazon Keyspaces para gerenciar automaticamente tarefas operacionais como backups, patches e dimensionamento; Reduzir a complexidade operacional e aumentar a escalabilidade.

**Explicação:** O Amazon Keyspaces é um serviço gerenciado compatível com o Cassandra, que elimina a necessidade de gerenciar infraestrutura, garantindo escalabilidade, segurança e automação de operações essenciais.

**Explicação geral:** O Amazon Keyspaces é um serviço totalmente gerenciado compatível com o Apache Cassandra, permitindo que as empresas utilizem a sintaxe CQL e os drivers do Cassandra sem precisar gerenciar infraestrutura. Ele automatiza tarefas operacionais essenciais, como backup, dimensionamento automático, aplicação de patches e alta disponibilidade, garantindo uma solução escalável e resiliente sem a necessidade de administração manual do banco de dados. Além disso, o Amazon Keyspaces elimina a necessidade de gerenciar servidores, permitindo que a equipe foque no desenvolvimento de aplicações em vez de lidar com a complexidade operacional. Amazon Keyspaces

---

## Pergunta 25

Uma empresa precisa processar e integrar grandes volumes de dados provenientes de diversas fontes, como bancos de dados relacionais, sistemas de armazenamento e fluxos de dados em tempo real. O objetivo é automatizar a movimentação e transformação desses dados entre diferentes serviços da AWS, garantindo escalabilidade, alta disponibilidade e mínimo esforço operacional.

Qual solução atenderá a esses requisitos?

**Resposta correta:** Configure o AWS Data Pipeline para transferir dados entre o Amazon S3, Amazon RDS e fontes externas, definindo regras e monitoramento automatizados.

**Explicação:** O AWS Data Pipeline é a solução ideal para automatizar a transferência, movimentação e transformação de dados entre diferentes serviços na AWS e fontes externas. Ele suporta escalabilidade, monitora pipelines em tempo real e simplifica a execução de fluxos de dados complexos.

**Explicação geral:** AWS Data Pipeline é uma solução gerenciada que permite criar, configurar e monitorar pipelines de dados entre diferentes serviços na AWS, como Amazon S3, Amazon RDS e DynamoDB, ou fontes externas. Ele oferece agendamento flexível, permitindo que tarefas sejam executadas em intervalos definidos, e é altamente tolerante a falhas, garantindo a continuidade da execução mesmo em caso de problemas com os recursos subjacentes. Além disso, o serviço facilita o monitoramento e a notificação de eventos relacionados à execução dos pipelines, o que o torna ideal para gerenciar fluxos de dados em arquiteturas de larga escala. AWS Data Pipeline

---

## Pergunta 26

Uma empresa deseja monitorar migrações em seus ambientes locais e na nuvem. O objetivo é centralizar o acompanhamento das migrações realizadas por ferramentas compatíveis.

Quais ações devem ser realizadas para essa finalidade?

**Resposta correta:** Ativar o AWS Migration Hub no console, configurar a região de controle e conectar ferramentas compatíveis com a migração.

**Explicação:** Para habilitar o AWS Migration Hub, é necessário ativá-lo no console, selecionar a região de controle, que centralizará o monitoramento, e integrar ferramentas compatíveis, como o AWS Application Migration Service ou o AWS DMS.

**Explicação geral:** O AWS Migration Hub centraliza o monitoramento e gerenciamento de migrações realizadas por ferramentas compatíveis, como o AWS Application Migration Service e o AWS Database Migration Service (DMS). Para habilitar o Migration Hub, o usuário deve ativá-lo no console da AWS e selecionar uma região de controle que será usada para coletar os dados de progresso das migrações. Após isso, as ferramentas de migração precisam ser conectadas para que seus status e métricas sejam exibidos no painel central do Migration Hub. Essa integração simplifica o acompanhamento das tarefas e melhora a visibilidade sobre as migrações em andamento.

AWS Migration Hub

---

## Pergunta 27

Uma empresa multinacional fornece uma plataforma de e-commerce hospedada em instâncias Amazon EC2 atrás de um Application Load Balancer (ALB). O site também utiliza arquivos estáticos, como imagens e vídeos, que estão armazenados em um bucket do Amazon S3. A empresa deseja melhorar o desempenho global e reduzir a latência para os usuários finais, garantindo que tanto os dados estáticos quanto os dinâmicos sejam servidos com alta disponibilidade e baixa latência. Além disso, a empresa utiliza um domínio personalizado registrado no Route 53.

O que o arquiteto de soluções deve fazer para atender a esses requisitos?

**Resposta correta:** Crie uma distribuição do Amazon CloudFront que tenha o bucket do S3 e o ALB como origens. Configure o Route 53 para rotear o tráfego para a distribuição do CloudFront.v

**Explicação:** Essa é a abordagem ideal, pois o CloudFront funciona como uma CDN para entregar dados estáticos (bucket S3) e dinâmicos (via ALB). Ao configurar o Route 53 para apontar para a distribuição do CloudFront, a empresa garante alta performance e baixa latência globalmente, unificando os pontos de acesso em uma solução simplificada.

**Explicação geral:** O Amazon CloudFront é uma CDN global que acelera a entrega de conteúdo dinâmico e estático, como páginas da web, imagens e vídeos. Ele pode integrar tanto buckets do Amazon S3 quanto Application Load Balancers (ALBs) como origens. Ao usar o Route 53 para rotear o tráfego para a distribuição do CloudFront, é possível oferecer uma experiência de baixa latência para usuários globais, simplificando a arquitetura.

O uso do AWS Global Accelerator pode ser válido em cenários que exigem maior controle de tráfego entre diferentes regiões ou conexões entre data centers locais e AWS. No entanto, para este caso, onde o objetivo é reduzir a latência e melhorar o desempenho para conteúdo dinâmico e estático, o CloudFront é suficiente para atender às necessidades.

Amazon CloudFront

AWS Global Accelerator

Amazon Route 53

---

## Pergunta 28

Uma empresa deseja ativar o AWS Single Sign-On (SSO) para gerenciar acessos centralizados às suas plataformas e aplicativos.

Como esse serviço pode ser ativado e configurado para atender a essa necessidade?

**Resposta correta:** Habilitando o AWS Single Sign-On no console, configurando permissões de acesso e conectando a um provedor de identidade.

**Explicação:** Essa é a abordagem correta para ativar o AWS SSO. Primeiro, o serviço é habilitado no console. Em seguida, as permissões são configuradas para gerenciar contas e aplicativos, enquanto a conexão com um provedor de identidade (como Microsoft Active Directory ou Azure AD) facilita o login centralizado.

**Explicação geral:** O AWS Single Sign-On (SSO) é um serviço gerenciado que facilita o gerenciamento centralizado de acesso a contas AWS e aplicativos externos compatíveis. Para ativá-lo, é necessário habilitar o serviço no console, configurar permissões de acesso para contas e aplicativos, e conectar um provedor de identidade como Microsoft Active Directory ou Azure AD. Isso permite que os usuários utilizem um único login para acessar múltiplas plataformas, reduzindo a sobrecarga de gerenciamento de credenciais. Funcionalidades adicionais incluem integração com aplicativos SAML 2.0 e gestão de grupos e usuários diretamente no SSO.

AWS Single Sign-On

---

## Pergunta 29

Uma equipe de operações precisa melhorar o monitoramento de sistemas distribuídos que produzem grandes volumes de dados operacionais. O desafio é realizar análises detalhadas desses dados para detectar padrões e anomalias que impactam o desempenho, além de criar visualizações personalizadas que facilitem a identificação de problemas.

Qual abordagem ou ferramenta pode ajudar a resolver esse problema?

**Resposta correta:** Configurar o PromQL para realizar cálculos detalhados sobre dados operacionais, agregando informações de diferentes fontes para identificar tendências e criar dashboards personalizados.

**Explicação:** O PromQL é projetado para realizar cálculos avançados em séries temporais, oferecendo a flexibilidade necessária para agregar, filtrar e analisar métricas operacionais de sistemas distribuídos.

**Explicação geral:** O PromQL é uma linguagem de consulta poderosa usada para analisar e processar métricas de séries temporais no Prometheus ou em serviços gerenciados como o Amazon Managed Service for Prometheus (AMP). Ele permite realizar cálculos detalhados, identificar tendências e padrões, e criar dashboards personalizados. Essa funcionalidade ajuda as equipes a melhorar a observabilidade de sistemas e detectar problemas críticos antes que eles causem impactos significativos.

PromQL

---

## Pergunta 30

Um grupo de desenvolvedores está planejando criar APIs GraphQL para uma nova aplicação. Eles precisam de uma solução que simplifique o desenvolvimento, automatize a gestão da infraestrutura e ofereça alta performance com suporte a múltiplos métodos de autenticação e integração com outras fontes de dados na nuvem. Qual solução atenderá a esses requisitos?

**Resposta correta:** Configure o AWS AppSync para criar APIs GraphQL; Gerencie automaticamente a infraestrutura, integre fontes de dados como DynamoDB e Aurora e habilite cache para melhorar o desempenho.

**Explicação:** O AWS AppSync é a solução ideal para criar APIs GraphQL com facilidade. Ele gerencia automaticamente a infraestrutura, oferece integração nativa com fontes de dados, suporta múltiplos métodos de autenticação e inclui cache para consultas frequentes, otimizando o desempenho.

**Explicação geral:** AWS AppSync é um serviço gerenciado que simplifica a criação de APIs GraphQL. Ele elimina a necessidade de configurar servidores ou cache manualmente, gerencia automaticamente a infraestrutura e permite integrar nativamente com serviços como DynamoDB, Lambda e S3. O AppSync também oferece suporte a múltiplos métodos de autenticação, incluindo Amazon Cognito e chaves de API, garantindo segurança e escalabilidade. Seu sistema de cache integrado melhora o desempenho de consultas frequentes, tornando-o uma solução eficiente e moderna para equipes de desenvolvimento. AWS AppSync

---

## Pergunta 31

Uma fintech precisa armazenar dados de transações financeiras de seus clientes de forma segura e eficiente, com acessos frequentes e a necessidade de recuperação rápida. Esses dados precisam ser armazenados por até 6 meses, após o que serão excluídos.

Qual abordagem um Arquiteto de Soluções deve implementar para essa finalidade?

**Resposta correta:** Armazenar os dados no Amazon S3, configurar o ciclo de vida com uma política de expiração após 6 meses e utilizar criptografia.

**Explicação:** O Amazon S3 é altamente escalável e projetado para armazenamento de dados com diferentes durações e acessos variados. Configurar uma política de ciclo de vida para expirar os dados após 6 meses garante que os dados sejam removidos automaticamente, sem a necessidade de intervenções manuais. Além disso, a criptografia oferece segurança adicional para os dados se

**Explicação geral:** A escolha do Amazon S3 como solução de armazenamento para a fintech é a mais adequada devido à sua escalabilidade, baixo custo e a capacidade de configurar políticas de ciclo de vida para expiração automática dos dados. O S3 também oferece uma solução de armazenamento econômica e segura, com opções de criptografia, tanto em repouso quanto em trânsito, o que é essencial para o armazenamento de dados financeiros. Além disso, ao configurar uma política de ciclo de vida, a empresa pode automatizar a exclusão dos dados após 6 meses, o que simplifica a gestão do armazenamento e reduz custos com armazenamento desnecessário. O uso do S3 é amplamente recomendado para cenários em que há a necessidade de manipulação de grandes volumes de dados com diferentes requisitos de retenção.

Link de referência: AWS S3 - Armazenamento de Objetos

---

## Pergunta 32

Uma empresa organizadora de eventos ao vivo deseja transmitir apresentações para um público global, com a necessidade de armazenar os fluxos de vídeo para análises posteriores. Eles também querem entregar os vídeos com baixa latência para os espectadores, realizar análises em tempo real e garantir que os dados sejam processados e armazenados de forma eficiente.

Qual serviço ou combinação de serviços é mais adequado para implementar essa solução?

**Resposta correta:** Configurar o AWS Kinesis Video Streams para capturar e armazenar fluxos de vídeo ao vivo; Integrar o Kinesis Video Streams com o Amazon S3 para armazenamento de longo prazo.

**Explicação:** O Kinesis Video Streams é projetado para capturar e armazenar fluxos de vídeo em tempo real. Ele também pode ser integrado ao Amazon S3 para armazenamento durável e ao Amazon Rekognition para análises de vídeo avançadas.

**Explicação geral:** O AWS Kinesis Video Streams é a melhor solução para eventos de transmissão ao vivo, pois foi projetado para capturar, processar e armazenar fluxos de vídeo em tempo real. Ele pode ser integrado com o Amazon CloudFront para entregar os vídeos com baixa latência e com o Amazon S3 para armazenamento durável. Além disso, os fluxos podem ser analisados posteriormente usando serviços como o Amazon Rekognition ou Kinesis Data Analytics. Essa combinação garante uma solução escalável, confiável e eficiente para atender aos requisitos do evento. AWS Kinesis Video Streams

---

## Pergunta 33

Uma empresa deseja melhorar o desempenho e a capacidade de sua infraestrutura local, que atualmente utiliza VMware. Para isso, optou por migrar seus workloads para uma solução de nuvem que permita manter a compatibilidade com suas máquinas virtuais existentes, minimizando interrupções e esforço de reconfiguração.

Qual solução atenderá a esses requisitos?

**Resposta correta:** Configure o VMware Cloud na AWS; Migre workloads baseados em VMware para a infraestrutura escalável e de alta disponibilidade da AWS.

**Explicação:** O VMware Cloud na AWS é projetado para permitir que empresas executem workloads baseados em VMware na infraestrutura da AWS. Ele oferece escalabilidade, resiliência e integração nativa com serviços da AWS, facilitando a migração de workloads de data centers locais.

**Explicação geral:** VMware Cloud na AWS é uma solução que permite executar workloads baseados em VMware na infraestrutura da AWS. Ele oferece compatibilidade total com as tecnologias VMware, como vSphere, vSAN e NSX, facilitando a migração de data centers locais para a nuvem com mínima interrupção. Além disso, permite integração com serviços nativos da AWS, como S3 e RDS, para expandir as capacidades do ambiente híbrido. A escalabilidade e resiliência da infraestrutura da AWS tornam essa solução ideal para empresas que precisam modernizar suas operações mantendo compatibilidade com sistemas existentes.

VMware Cloud na AWS

---

## Pergunta 34

Uma empresa que utiliza vários serviços da AWS precisa garantir que sua infraestrutura opere de maneira confiável, identificando rapidamente possíveis interrupções ou problemas que possam impactar suas aplicações. A equipe técnica busca uma solução que forneça notificações personalizadas e insights sobre a integridade dos serviços da AWS usados pela empresa.

Como o Arquiteto de Soluções deve proceder para implementar uma solução que atenda a essa necessidade?

**Resposta correta:** Configurar o AWS Personal Health Dashboard para monitorar a disponibilidade e a integridade dos serviços da AWS utilizados pela empresa; Receber notificações personalizadas sobre possíveis interrupções.

**Explicação:** O AWS Personal Health Dashboard fornece insights detalhados sobre o status dos serviços da AWS que afetam diretamente os recursos da empresa, permitindo uma resposta proativa a possíveis problemas.

**Explicação geral:** O AWS Personal Health Dashboard é a solução ideal para monitorar a integridade e a disponibilidade dos serviços da AWS utilizados por uma empresa. Ele fornece notificações personalizadas sobre interrupções ou problemas que possam afetar os recursos da organização, ajudando a equipe técnica a agir rapidamente para mitigar impactos. Essa abordagem oferece insights específicos, permitindo uma gestão proativa da infraestrutura. AWS Personal Health Dashboard

---

## Pergunta 35

Um arquiteto de soluções foi designado para escolher entre usar o Amazon MSK ou implementar manualmente um cluster Apache Kafka em uma plataforma. É necessário considerar características como escalabilidade, gerenciamento, segurança e manutenção na decisão.

Qual solução atenderá a esses requisitos?

**Resposta correta:** Configure o Amazon MSK; Aproveite a escalabilidade sob demanda, implantação em várias zonas de disponibilidade e gerenciamento automatizado de patches.

**Explicação:** O Amazon MSK é um serviço gerenciado que oferece escalabilidade sob demanda, alta disponibilidade com suporte a várias zonas de disponibilidade e gerenciamento automatizado de patches, eliminando a necessidade de manutenção manual dos clusters.

**Explicação geral:** Amazon MSK é um serviço gerenciado que simplifica a operação de clusters do Apache Kafka. Ele oferece escalabilidade sob demanda, suporte à implantação em várias zonas de disponibilidade para alta resiliência e automação de tarefas operacionais, como aplicação de patches e atualizações. Além disso, o MSK integra-se nativamente com outros serviços da AWS, como Lambda e Redshift, para processamento e análise de dados. Isso o torna ideal para empresas que desejam uma solução eficiente e de baixo esforço operacional para streaming de dados. Amazon MSK

---

## Pergunta 36

Uma empresa de e-commerce deseja aumentar a taxa de engajamento dos seus clientes, enviando mensagens promocionais personalizadas e notificações transacionais, como confirmações de pedidos e alertas de entrega. O Arquiteto de Soluções precisa escolher um serviço que permita a comunicação com os clientes em múltiplos canais, garantindo automação, personalização e análise de métricas de engajamento. Como ele deve configurar essa solução?

**Resposta correta:** Configurar o Amazon Pinpoint para enviar e-mails, SMS e notificações push, garantindo que a empresa alcance os clientes pelo canal mais apropriado.

**Explicação:** O Amazon Pinpoint permite enviar e-mails, SMS e notificações push, possibilitando uma estratégia multicanal eficiente, personalizada e com métricas detalhadas de engajamento.

**Explicação geral:** O Amazon Pinpoint é um serviço multicanal que permite empresas automatizarem e personalizarem campanhas de engajamento por meio de:

E-mails – Para comunicações promocionais e transacionais, como ofertas personalizadas e confirmações de pedidos.

SMS – Para alertas urgentes, como atualizações de entrega e notificações de segurança.

Notificações Push – Para engajamento direto em aplicativos móveis, enviando mensagens promocionais e lembretes.

Além disso, o Amazon Pinpoint fornece análises detalhadas sobre o desempenho das campanhas, permitindo otimizações baseadas no comportamento do usuário. Link de referência: Amazon Pinpoint

---

## Pergunta 37

Uma empresa quer executar clusters Kubernetes em seus ambientes locais, garantindo a flexibilidade para personalizar as configurações e possibilitar a execução dos componentes do cluster em máquinas virtuais. A solução também deve permitir o gerenciamento consistente desses clusters, facilitando operações em ambientes multicloud.

Como o Arquiteto de Soluções deve proceder para implementar essa solução?

**Resposta correta:** Criar um contêiner usando o Amazon EKS Anywhere; Habilitar o Cluster API Provider para gerenciar o cluster; Configurar a execução dos componentes do cluster em máquinas virtuais.

**Explicação:** O Amazon EKS Anywhere, em conjunto com o Cluster API Provider, oferece a capacidade de criar clusters Kubernetes personalizáveis, suportando a execução em máquinas virtuais com configurações adaptadas às necessidades do ambiente.

**Explicação geral:** O Amazon EKS Anywhere é uma solução que permite implantar e gerenciar clusters Kubernetes em ambientes locais, oferecendo consistência operacional com os clusters EKS gerenciados na AWS. Ele inclui ferramentas para criar, operar e monitorar clusters Kubernetes sem depender exclusivamente da nuvem, permitindo flexibilidade para atender a requisitos de ambientes híbridos e multicloud. O EKS Anywhere utiliza a Cluster API (CAPI) para facilitar o gerenciamento de clusters, incluindo suporte a configurações personalizadas e execução em máquinas virtuais. Essa solução elimina a complexidade operacional, padroniza processos e reduz custos, integrando-se a outras ferramentas da AWS para visibilidade e controle. É ideal para empresas que desejam controle sobre a infraestrutura local sem abrir mão da consistência da nuvem.

Amazon EKS Anywhere

---

## Pergunta 38

Uma empresa de tecnologia está desenvolvendo um novo aplicativo móvel que será lançado para Android e iOS. A equipe precisa garantir que o aplicativo funcione corretamente em diversos dispositivos e versões de sistema operacional, detectando possíveis falhas antes do lançamento. Além disso, a empresa deseja realizar testes automatizados de desempenho e compatibilidade sem precisar adquirir e manter um grande número de dispositivos físicos.

Como o Arquiteto de Soluções pode implementar essa solução?

**Resposta correta:** Utilizar o AWS Device Farm para testar a compatibilidade e o desempenho do aplicativo em vários dispositivos e ambientes simulados, identificando falhas antes do lançamento.

**Explicação:** O AWS Device Farm permite rodar testes automatizados e interativos em uma ampla variedade de dispositivos reais e simulados, identificando falhas de compatibilidade e problemas de desempenho antes do lançamento do aplicativo.

**Explicação geral:** O AWS Device Farm é um serviço que permite testar aplicativos móveis e web em dispositivos reais e simulados, garantindo compatibilidade, desempenho e experiência do usuário antes do lançamento. Para implementar essa solução, o Arquiteto de Soluções deve:

Carregar o aplicativo no AWS Device Farm e escolher os dispositivos-alvo para testes.

Executar testes automatizados e interativos para identificar falhas de compatibilidade, UI e desempenho.

Analisar os relatórios detalhados, que incluem logs, capturas de tela e gravações de vídeo, permitindo a correção de falhas antes da publicação do aplicativo.

Essa abordagem reduz custos, acelera o ciclo de desenvolvimento e garante que o aplicativo funcione corretamente em diferentes marcas, modelos e versões de sistemas operacionais móveis. AWS Device Farm

---

## Pergunta 39

Uma empresa de grande porte possui várias aplicações integradas que precisam trocar dados continuamente em tempo real para suportar suas operações. O objetivo é implementar um serviço que permita transmitir grandes volumes de dados de forma escalável, com baixa latência e alta disponibilidade. Qual solução atenderá a esses requisitos?

**Resposta correta:** Configure o Amazon MSK; Use um cluster gerenciado para streaming de dados em tempo real com suporte à escalabilidade automática.

**Explicação:** O Amazon MSK é um serviço gerenciado que facilita a implantação de clusters do Apache Kafka, permitindo o processamento e a transmissão de dados em tempo real. Ele oferece alta disponibilidade, resiliência e escalabilidade automática, atendendo perfeitamente aos requisitos do cenário.

**Explicação geral:** Amazon MSK é um serviço gerenciado que elimina a complexidade de configurar e operar clusters do Apache Kafka. Ele permite transmitir grandes volumes de dados em tempo real com baixa latência, oferecendo segurança integrada, incluindo criptografia de dados em trânsito e em repouso. Com escalabilidade automática e alta disponibilidade, o Amazon MSK é ideal para aplicações que exigem processamento de eventos ou arquiteturas baseadas em streaming de dados. Além disso, ele se integra facilmente a outros serviços da AWS, como Lambda e Redshift, para análise e processamento. Amazon MSK

---

## Pergunta 40

Uma empresa está enfrentando dificuldades para monitorar a performance de suas aplicações distribuídas, que operam em um ambiente híbrido com clusters Kubernetes no local e na AWS. O objetivo é consolidar métricas operacionais e detectar problemas de desempenho em tempo real, garantindo alta disponibilidade e eficiência.

Como o Arquiteto de Soluções deve proceder para implementar uma solução que resolva esse problema?

**Resposta correta:** Configurar o Amazon Managed Service for Prometheus (AMP) para coletar métricas de clusters Kubernetes; Integrar o AMP com o Amazon CloudWatch para visualização centralizada de métricas; Configurar alarmes no CloudWatch para detectar anomalias de desempenho.

**Explicação:** O AMP é ideal para coletar métricas de sistemas Kubernetes em ambientes híbridos, enquanto o CloudWatch fornece uma plataforma centralizada para visualização e monitoramento, incluindo alarmes para alertar sobre problemas em tempo real.

**Explicação geral:** A configuração ideal envolve o uso do Amazon Managed Service for Prometheus (AMP) para coletar métricas de clusters Kubernetes, combinado com o Amazon CloudWatch para fornecer visualizações centralizadas e monitoramento em tempo real. Essa solução permite criar alarmes para detectar anomalias de desempenho e oferece insights detalhados para gerenciar aplicações distribuídas em ambientes híbridos. Amazon Managed Service for Prometheus | Amazon CloudWatch

---

## Pergunta 41

Uma empresa está expandindo suas operações na AWS e criando várias contas para diferentes equipes e projetos. O desafio atual é gerenciar a governança, garantir a conformidade com políticas corporativas e implementar práticas de segurança consistentes em todas as contas da AWS.

Como o Arquiteto de Soluções deve proceder para implementar o AWS Control Tower e resolver esse problema?

**Resposta correta:** Configurar o AWS Control Tower para implementar governança, conformidade e práticas de segurança em várias contas da AWS; Configurar guardrails para aplicar políticas corporativas de segurança e conformidade automaticamente.

**Explicação:** O AWS Control Tower é projetado especificamente para gerenciar governança, conformidade e segurança em ambientes de várias contas na AWS. Ele utiliza guardrails para implementar políticas automaticamente e fornece uma experiência unificada para gerenciar todas as contas de forma consistente.

**Explicação geral:** O AWS Control Tower é uma solução ideal para empresas que gerenciam várias contas na AWS e desejam garantir governança, conformidade e segurança consistentes. Ele permite configurar automaticamente políticas corporativas (guardrails), fornecer conformidade com boas práticas e simplificar o gerenciamento de contas. Essa abordagem ajuda a resolver problemas de controle e monitoramento centralizado, permitindo que a empresa cresça de maneira segura e escalável. AWS Control Tower

---

## Pergunta 42

Uma empresa deseja utilizar o Amazon Timestream para analisar trilhões de eventos diariamente, utilizando tecnologia sem servidor.

Quais são os principais recursos oferecidos por esse serviço?

(selecione 3 alternativas)

**Respostas corretas:**
- **Integração com o AWS IoT.**
  - *Explicação:* O Amazon Timestream se integra diretamente com o AWS IoT para coletar e processar grandes volumes de dados de dispositivos conectados, facilitando análises em tempo real.
- **Escrita e leitura rápidas de dados de séries temporais.**
  - *Explicação:* O Amazon Timestream é otimizado para armazenar e consultar dados de séries temporais de forma eficiente, oferecendo alta taxa de escrita e leitura para grandes volumes de dados.
- **Armazenamento otimizado para tempo.**
  - *Explicação:* O Timestream usa armazenamento hierárquico baseado no tempo, mantendo dados recentes em memória e movendo automaticamente dados mais antigos para camadas de armazenamento mais baratas e otimizadas.

**Explicação geral:** O Amazon Timestream é um serviço de banco de dados de séries temporais rápido, escalável e sem servidor, projetado para aplicações como IoT e monitoramento operacional. Ele facilita o armazenamento e a análise de trilhões de pontos de dados de séries temporais diariamente, gerenciando automaticamente o ciclo de vida dos dados ao manter informações recentes na memória e transferir dados históricos para camadas de armazenamento otimizadas conforme políticas definidas pelo usuário. Com funções analíticas integradas, o Timestream permite identificar tendências e padrões quase em tempo real. Sua arquitetura sem servidor ajusta automaticamente a capacidade e o desempenho conforme as necessidades da aplicação. Além disso, o Timestream integra-se com serviços como AWS IoT Core, Amazon Kinesis e Amazon QuickSight, facilitando a coleta, visualização e análise de dados.

Amazon Timestream

---

## Pergunta 43

Como os eventos de saúde ("health events") são categorizados no AWS Personal Health Dashboard?

(selecione 3 alternativas)

**Respostas corretas:**
- **Informações**
  - *Explicação:* Os eventos classificados como "Informações" fornecem detalhes sobre atualizações ou notificações que não requerem ação imediata do usuário.
- **Críticos**
  - *Explicação:* Os eventos classificados como "Críticos" indicam problemas graves ou interrupções que estão impactando diretamente os serviços e requerem ação imediata.
- **Alertas**
  - *Explicação:* Os eventos classificados como "Alertas" sinalizam potenciais problemas que podem afetar recursos e que precisam de atenção para prevenir impacto.

**Explicação geral:** Os eventos de saúde ( health events ) no AWS Personal Health Dashboard são usados para notificar os clientes sobre problemas relacionados aos seus serviços na AWS. Eles são classificados em três categorias principais: Informações, que fornecem atualizações gerais e não requerem ação imediata; Alertas, que indicam potenciais problemas que podem afetar os recursos e precisam de atenção; e Críticos, que apontam interrupções graves ou problemas que já estão impactando diretamente os serviços e exigem ação imediata. Esses eventos ajudam a manter a visibilidade sobre a integridade dos recursos e serviços. Além disso, o painel fornece informações detalhadas, como causa raiz, ações recomendadas e status de resolução. Isso permite que os clientes tomem decisões rápidas e informadas para minimizar impactos nos negócios.

AWS Personal Helth Dashboard

---

## Pergunta 44

Uma empresa deseja migrar servidores críticos para a AWS com tempo de inatividade mínimo e replicação contínua dos dados durante o processo.

Quais ações o Arquiteto de Soluções deve realizar para implementar essa migração de forma eficiente?

**Resposta correta:** Configurar um projeto no CloudEndure Migration, instalar agentes nos servidores de origem e definir as instâncias de destino na AWS.

**Explicação:** O CloudEndure Migration oferece replicação contínua com tempo de inatividade mínimo. Configurar o projeto no console, instalar agentes e definir as instâncias de destino são ações essenciais para a migração bem-sucedida.

**Explicação geral:** O CloudEndure Migration é uma ferramenta avançada para migração de servidores físicos, virtuais ou baseados em outras nuvens para a AWS, garantindo replicação contínua de dados e tempo de inatividade mínimo. Ele cria um ambiente replicado na AWS em tempo real, permitindo que as operações no ambiente de origem continuem enquanto os dados são sincronizados. Os agentes instalados nos servidores de origem garantem que qualquer alteração feita durante a replicação seja imediatamente refletida no destino. O serviço também automatiza a conversão das instâncias replicadas para o ambiente AWS, otimizando o processo de migração e minimizando riscos. Por ser uma solução gerenciada, elimina a necessidade de esforços manuais complexos, tornando-se ideal para projetos que exigem alta confiabilidade e eficiência.

CloudEndure Migration

---

## Pergunta 45

Uma organização utiliza o Parameter Store para armazenar senhas, strings de banco de dados, IDs de Amazon Machine Images (AMIs) e códigos de licença como valores de parâmetro. As senhas devem passar por renovações a cada seis meses.

Qual procedimento um Arquiteto de Soluções deve realizar para que essas renovações sejam automáticas?

**Resposta correta:** Acessar o console do AWS Systems Manager, navegar para Parameter Store, criar um novo parâmetro seguro e configurar a integração com AWS Secrets Manager para gerenciar e renovar automaticamente as senhas.

**Explicação:** O AWS Secrets Manager oferece funcionalidade nativa para renovação automática de senhas, integrando-se ao Parameter Store para gerenciar credenciais de forma segura. Isso permite que as senhas sejam atualizadas periodicamente sem intervenção manual, atendendo às políticas de segurança.

**Explicação geral:** A integração do AWS Secrets Manager com o Parameter Store permite gerenciar senhas de forma segura e automatizar sua renovação em intervalos predefinidos, como a cada seis meses. Essa funcionalidade é essencial para atender às políticas de segurança sem aumentar a carga operacional. O Secrets Manager oferece suporte para gerar, armazenar e rotacionar automaticamente credenciais para bancos de dados e outros serviços, garantindo que as senhas estejam sempre atualizadas e seguras. Essa abordagem reduz a necessidade de intervenção manual e elimina o risco de uso de credenciais expiradas.

AWS Secrets Manager

AWS Systems Manager Parameter Store

---

## Pergunta 46

Uma empresa busca melhorar a segurança e governança de seus recursos em um ambiente com várias contas AWS, desejando implementar uma solução que centralize o gerenciamento e assegure conformidade com as melhores práticas.

Quais ações devem ser realizadas para implementar essa solução de forma eficiente?

**Resposta correta:** Acessar o console do AWS Control Tower, configurar uma Landing Zone, habilitar guardrails de governança e criar contas a partir da Landing Zone.

**Explicação:** O AWS Control Tower oferece uma solução centralizada para gerenciar ambientes multi-conta. Configurar uma Landing Zone cria uma estrutura inicial padronizada para governança, enquanto os guardrails asseguram conformidade contínua. Novas contas criadas a partir da Landing Zone seguem automaticamente os padrões definidos.

**Explicação geral:** O AWS Control Tower é projetado para gerenciar ambientes multi-conta de forma centralizada, garantindo conformidade com padrões de governança e segurança. Ele cria uma Landing Zone, que fornece uma estrutura inicial padronizada para gerenciar contas e aplicar boas práticas. Os guardrails monitoram e restringem atividades que possam violar políticas organizacionais, como controle de acesso e segurança. A criação de novas contas diretamente na Landing Zone assegura que todas sigam os mesmos padrões, reduzindo riscos e esforço operacional. Essa solução é ideal para organizações que buscam eficiência e segurança em ambientes complexos.

AWS Control Tower

Criando uma Landing Zone

---

## Pergunta 47

Uma empresa precisa implementar um data lake que seja seguro e escalável para consolidar grandes volumes de dados provenientes de diferentes fontes. É essencial que a solução ofereça recursos robustos de segurança, como controle de acesso, criptografia e conformidade com padrões de segurança. Qual solução atenderá a esses requisitos e quais são os principais recursos de segurança oferecidos?

**Resposta correta:** Criptografia de dados em trânsito e em repouso, controle de acesso baseado em funções e linhas de base de segurança automatizadas.

**Explicação:** O AWS Lake Formation fornece criptografia de dados tanto em trânsito quanto em repouso, controle de acesso refinado baseado em funções e usuários, e automação de linhas de base de segurança, o que garante que os dados sejam protegidos contra acessos não autorizados e estejam em conformidade com padrões de segurança.

**Explicação geral:** AWS Lake Formation é projetado para gerenciar data lakes com segurança e eficiência. Ele oferece criptografia integrada para proteger os dados em trânsito (usando HTTPS e TLS) e em repouso (usando AWS Key Management Service - KMS). Além disso, o controle de acesso refinado é baseado em funções e políticas que determinam quais usuários ou grupos têm acesso a quais partes do data lake. O serviço também automatiza linhas de base de segurança, como permissões padrão para novas tabelas e dados ingeridos, garantindo conformidade com padrões corporativos e regulatórios. Essas funcionalidades tornam o AWS Lake Formation uma solução robusta para implementar data lakes seguros e escaláveis. AWS Lake Formation

---

## Pergunta 48

Qual é a arquitetura subjacente do Amazon Managed Service for Prometheus (AMP) que contribui para sua escalabilidade e desempenho otimizado?

**Resposta correta:** Utilização de contêineres isolados para coleta e consulta de métricas.

**Explicação:** O AMP utiliza contêineres isolados em uma arquitetura escalável, distribuída e multi-tenant, baseada no Prometheus, para processar a coleta e consulta de métricas de forma eficiente. Isso garante alta performance e elasticidade.

**Explicação geral:** O Amazon Managed Service for Prometheus (AMP) utiliza uma arquitetura distribuída baseada em contêineres isolados para garantir escalabilidade, alta disponibilidade e desempenho otimizado. Esse serviço é projetado para gerenciar e processar grandes volumes de métricas em tempo real, utilizando o Prometheus como base. A arquitetura multi-tenant permite que diferentes clientes ou projetos compartilhem o ambiente sem comprometer a segurança ou a privacidade. O armazenamento e a consulta de métricas são otimizados por meio de uma infraestrutura altamente paralela e eficiente. Além disso, o AMP elimina a necessidade de gerenciar a infraestrutura do Prometheus, reduzindo a sobrecarga operacional. Essa abordagem garante uma solução confiável e escalável para monitoramento de sistemas distribuídos e aplicativos modernos.

Prometheus

---

## Pergunta 49

Como o AWS Elastic Transcoder pode beneficiar uma empresa que deseja entregar vídeos em diversos dispositivos?

Fornecendo serviços de streaming de música.

Realizando análises detalhadas sobre o conteúdo dos vídeos.

**Resposta correta:** Transformando automaticamente os vídeos em formatos suportados por todos os dispositivos.

**Explicação geral:** Correta

Transformando automaticamente os vídeos em formatos suportados por todos os dispositivos. O AWS Elastic Transcoder é capaz de transcodificar vídeos para diferentes formatos e resoluções, permitindo a entrega eficaz em uma variedade de dispositivos e tamanhos de tela.

https://aws.amazon.com/pt/elastictranscoder/

Incorretas

O AWS Elastic Transcoder não se relaciona com armazenamento em nuvem ilimitado, mas sim com transcodificação de vídeos.

O AWS Elastic Transcoder não está relacionado a serviços de streaming de música. Sua função é transformar vídeos.

O AWS Elastic Transcoder não realiza análises detalhadas sobre o conteúdo dos vídeos. Ele é focado na transcodificação para entrega eficaz.

---

## Pergunta 50

Um arquiteto de soluções pretende utilizar o AWS Serverless Application Repository para acelerar o desenvolvimento e a implantação de soluções serverless na empresa. Ele busca aplicativos prontos que possam ser facilmente integrados aos serviços da AWS e adaptados às necessidades específicas de sua organização. Qual solução atenderá a esses requisitos?

**Resposta correta:** Configure o AWS Serverless Application Repository; Implante aplicativos prontos para arquiteturas serverless, criados pela comunidade e otimizados para integração com serviços AWS.

**Explicação:** O repositório oferece aplicativos prontos para uso, desenvolvidos tanto pela comunidade quanto pela AWS, com foco em arquiteturas serverless e integração fácil com serviços AWS, simplificando o desenvolvimento.

**Explicação geral:** AWS Serverless Application Repository é um repositório que disponibiliza aplicativos serverless prontos para uso, criados tanto pela AWS quanto pela comunidade. Ele permite a integração direta com serviços como Lambda, DynamoDB e API Gateway, otimizando casos de uso como automação, processamento de dados e análise. Esses aplicativos podem ser implantados e personalizados rapidamente, acelerando o desenvolvimento de soluções serverless com segurança e escalabilidade. AWS Serverless Application Repository

---

## Pergunta 51

Uma startup deseja aumentar a produtividade de sua equipe de desenvolvimento de frontend mobile e web para lançar aplicações seguras e escaláveis com mais rapidez. Além disso, a startup busca soluções com fácil integração a serviços de backend, autenticação, armazenamento de dados, APIs, deploy contínuo e operáveis via linha de comando.

Como um Arquiteto de Soluções pode contribuir para a implementação de um serviço da AWS que atenda a essas necessidades?

**Resposta correta:** Instalando o AWS Amplify CLI, inicializando o projeto com `amplify init`, adicionando os serviços desejados com `amplify add` e implementando a aplicação com `amplify push`.

**Explicação:** O AWS Amplify é uma plataforma completa que simplifica o desenvolvimento frontend e backend, com suporte para autenticação, armazenamento de dados, APIs, e deploy contínuo. A CLI permite gerenciar todos esses serviços de forma integrada e direta.

**Explicação geral:** O Amplify é um conjunto de ferramentas e recursos que permite que desenvolvedores frontend desenvolvam para plataformas móveis e web criem aplicações completas de forma rápida e fácil na AWS. Eles podem contar com a flexibilidade do uso de todos os serviços da AWS para se adaptar à evolução dos casos de uso. Com o Amplify, você pode configurar o backend de uma aplicação web ou móvel e conectá-la em minutos, criar visualmente o frontend de uma IU para a web e gerenciar facilmente o conteúdo da aplicação fora do Console AWS. O Amplify pode ser utilizado tanto via linha de comando (CLI), proporcionando automação e controle avançado, quanto através do console AWS, oferecendo uma interface visual intuitiva para configuração e gerenciamento. Como a pergunta cita "linha de comando" a opção correta é (CLI).

AWS Amplify

---

## Pergunta 52

Uma empresa precisa melhorar a visualização e o monitoramento de métricas operacionais em suas aplicações na nuvem. A solução buscada deve simplificar a criação de dashboards interativos, integrar várias fontes de dados como logs, métricas e sistemas de terceiros, e eliminar a necessidade de gerenciar servidores manualmente.

Como o Arquiteto de Soluções deve proceder para implementar essa solução?

**Resposta correta:** Configurar um workspace no Amazon Managed Grafana; Integrar fontes de dados como Amazon CloudWatch e Prometheus; Criar dashboards personalizados para monitoramento.

**Explicação:** O Amazon Managed Grafana é uma solução gerenciada que permite criar dashboards avançados sem necessidade de gerenciar servidores. Ele oferece integração nativa com várias fontes de dados, simplificando o monitoramento de métricas.

**Explicação geral:** O Amazon Managed Grafana é uma solução gerenciada que simplifica a criação de dashboards para monitoramento. Ele permite integrar fontes de dados como Amazon CloudWatch, Prometheus e Elasticsearch, oferecendo visualizações interativas e personalizáveis. O primeiro passo é provisionar um workspace, configurar as permissões e integrar as fontes de dados necessárias, eliminando a necessidade de gerenciar infraestrutura manualmente. Amazon Managed Grafana

---

## Pergunta 53

Uma startup está desenvolvendo jogos e serviços de realidade aumentada/virtual (AR/VR) e precisa garantir baixa latência e alto desempenho para oferecer a melhor experiência aos usuários. Para isso, deseja aproveitar os recursos do AWS Wavelength.

Qual solução atenderá a esses requisitos?

**Resposta correta:** Configure o AWS Wavelength para provisionar recursos na borda 5G. Integre-o com serviços da AWS, como Amazon EC2 e Lambda, para executar aplicativos móveis e dispositivos IoT com baixa latência e alto desempenho.

**Explicação:** O AWS Wavelength permite que aplicativos sejam executados na borda 5G com baixa latência. Ele se integra com outros serviços da AWS para fornecer desempenho otimizado e escalabilidade, ideal para jogos e serviços AR/VR.

**Explicação geral:** AWS Wavelength é projetado para oferecer baixa latência ao integrar recursos computacionais da AWS diretamente às redes 5G. Ele permite que aplicativos sensíveis ao tempo, como jogos e AR/VR, sejam executados próximos aos usuários, reduzindo significativamente o tempo de resposta. A solução suporta integração com outros serviços da AWS, como EC2 e Lambda, para melhorar ainda mais a experiência do usuário e garantir alta performance. AWS Wavelength

---

## Pergunta 54

A equipe de operações de uma empresa mantém cargas de trabalho em um ambiente híbrido, abrangendo AWS, Azure e on-premises, e busca centralizar e automatizar as atividades relacionadas ao gerenciamento de operações, aplicações, alterações e nós desse ambiente.

Como esse objetivo pode ser alcançado?

**Resposta correta:** Através do Hub de Operações do Systems Manager

**Explicação:** O AWS Systems Manager permite centralizar o gerenciamento de operações em ambientes híbridos, incluindo AWS, Azure e on-premises. Com seu Hub de Operações, é possível gerenciar aplicações, alterações, automações e nós de maneira integrada.

**Explicação geral:** O AWS Systems Manager é uma ferramenta robusta para gerenciar e automatizar operações em ambientes híbridos. Ele oferece o Hub de Operações, que centraliza a visão e o controle sobre recursos, simplificando o gerenciamento de atividades operacionais. O Systems Manager permite:

Gerenciar nós híbridos, conectando instâncias AWS, Azure ou on-premises ao Systems Manager, centralizando sua visibilidade e controle.

Automatizar operações e atividades de manutenção, como aplicação de patches, gerenciamento de configurações e monitoramento de alterações.

Essa abordagem não apenas reduz a complexidade do gerenciamento de ambientes híbridos, mas também melhora a eficiência e a conformidade com políticas organizacionais. Além disso, o Systems Manager se integra com outros serviços da AWS, como CloudWatch e Config, para oferecer uma solução operacional abrangente. Documentação do AWS Systems Manager

---

## Pergunta 55

Uma Arquiteta de Soluções deseja implementar o Amazon QuickSight para acelerar a cultura orientada por dados (data-driven) em sua empresa.

Quais são os procedimentos para configurar e utilizar o Amazon QuickSight?

**Resposta correta:** Configurar as fontes de dados, como S3, Redshift ou RDS; Criar análises e dashboards utilizando o editor visual do QuickSight; Habilitar o acesso para usuários finais compartilharem e visualizarem dashboards.

**Explicação:** Estes são os passos básicos para implementar o Amazon QuickSight. Primeiro, conectam-se as fontes de dados; em seguida, criam-se dashboards e análises. Por fim, compartilham-se os resultados com os usuários finais.

**Explicação geral:** O Amazon QuickSight é um serviço de business intelligence (BI) gerenciado pela AWS que permite criar análises interativas e dashboards a partir de diversas fontes de dados. Ele suporta integrações com serviços como Amazon S3, Redshift, RDS, entre outros, além de conexões com bancos de dados externos. Com recursos como machine learning embutido e visualizações avançadas, o QuickSight facilita a análise de dados em tempo real. É escalável, projetado para lidar com grandes volumes de dados e acessível em dispositivos móveis. O serviço promove decisões orientadas por dados, ideal para empresas que desejam fortalecer sua estratégia data-driven.

Para implementar o Amazon QuickSight, os passos principais incluem conectar fontes de dados suportadas (como S3, Redshift ou RDS), criar análises e dashboards no editor visual, e configurar permissões para que os usuários finais possam acessar e interagir com as visualizações. Esse fluxo simples e eficiente facilita a adoção do QuickSight em empresas que buscam acelerar sua cultura data-driven. Amazon QuickSight

---

## Pergunta 56

De tempos em tempos, a equipe de desenvolvimento de um banco replica arquivos e dados do ambiente de produção em buckets do S3 para realizar testes nas aplicações no ambiente de desenvolvimento.

De que maneira a empresa pode realizar o monitoramento de dados sensíveis, evitando sua exposição em diversos contextos, incluindo este?

**Resposta correta:** Acessando o console do AWS Macie, navegando para "Settings", clicando em "Enable Macie" e configurando as permissões necessárias.

**Explicação:** O AWS Macie é um serviço gerenciado que utiliza machine learning para identificar e proteger dados sensíveis, como informações de identificação pessoal (PII) ou dados financeiros, armazenados em buckets do S3. Ele ajuda a monitorar e alertar sobre possíveis exposições desses dados.

**Explicação geral:** Para evitar a exposição de dados sensíveis durante a replicação ou uso em ambientes de teste, o AWS Macie é a solução ideal. Ele fornece visibilidade e monitoramento contínuos dos buckets do S3, identificando informações confidenciais com base em regras predefinidas ou personalizadas. Isso permite que a organização tome medidas para proteger esses dados e garantir conformidade com regulamentações. Outros serviços, como o Amazon Inspector, AWS Shield e AWS WAF, atendem a diferentes propósitos de segurança, mas não são projetados para monitorar dados sensíveis em buckets do S3.

AWS Macie

Configuração do AWS Macie

---

## Pergunta 57

Uma empresa está desenvolvendo uma nova aplicação baseada em contêineres e precisa de um serviço para orquestração de Kubernetes. A equipe de TI deseja flexibilidade para gerenciar clusters Kubernetes localmente ou na nuvem, dependendo dos requisitos do ambiente. A Arquiteta de Soluções foi encarregada de selecionar a abordagem mais apropriada.

Qual diferença essencial entre o AWS EKS Distro e o Amazon EKS deve ser considerada na escolha?

**Resposta correta:** O AWS EKS Distro é uma distribuição de código aberto do Kubernetes que os clientes podem implementar e gerenciar, enquanto o Amazon EKS é um serviço gerenciado da AWS para Kubernetes.

**Explicação:** O AWS EKS Distro permite que os clientes implementem e gerenciem Kubernetes manualmente, fornecendo flexibilidade para rodar clusters em qualquer ambiente. Já o Amazon EKS simplifica a orquestração ao gerenciar os clusters Kubernetes para o cliente na AWS.

**Explicação geral:** A principal distinção entre o AWS EKS Distro e o Amazon EKS está na abordagem de gerenciamento e na flexibilidade oferecida:

AWS EKS Distro: É uma distribuição gratuita e de código aberto do Kubernetes usada para criar clusters gerenciados pelo cliente em qualquer ambiente, seja local, híbrido ou em outra nuvem. Ele fornece as mesmas versões e patches de Kubernetes utilizados no Amazon EKS, garantindo consistência, mas exige que o cliente gerencie os clusters manualmente.

Amazon EKS: É um serviço gerenciado que elimina a necessidade de configurar e manter a infraestrutura Kubernetes. Ele é projetado para facilitar a execução de aplicativos Kubernetes na nuvem AWS, com alta disponibilidade, escalabilidade automática e integração com outros serviços da AWS.

AWS EKS Distro | Amazon EKS

---

## Pergunta 58

Uma empresa de e-commerce percebeu que seus custos na AWS aumentaram consideravelmente, e auditorias internas identificaram recursos subutilizados, configurações inseguras e gargalos de desempenho. Além disso, os tempos de resposta do sistema começaram a degradar, afetando a experiência do cliente.

Quais ações realizadas com o AWS Trusted Advisor podem ajudar a resolver esses problemas? (Selecione 3 alternativas)

**Respostas corretas:**
- **Identificar recursos subutilizados, como instâncias EC2 ociosas ou volumes EBS não conectados, e recomendar ações para reduzir custos.**
  - *Explicação:* O AWS Trusted Advisor ajuda a identificar recursos que estão sendo cobrados sem uso eficiente, recomendando estratégias para reduzir custos operacionais.
- **Detectar gargalos de desempenho em instâncias ou balanceadores de carga e recomendar ajustes para melhorar a resposta do sistema.**
  - *Explicação:* Ele identifica problemas como instâncias subdimensionadas ou balanceadores de carga sobrecarregados e sugere melhorias de configuração.
- **Verificar vulnerabilidades de segurança, como buckets S3 públicos ou permissões excessivas em grupos de segurança, e sugerir correções.**
  - *Explicação:* O Trusted Advisor avalia configurações de segurança e fornece orientações para proteger dados sensíveis, como fechar acessos públicos desnecessários.

**Explicação geral:** O AWS Trusted Advisor é uma ferramenta poderosa para gerenciar e otimizar recursos na AWS. Ele fornece recomendações em áreas como custos, segurança e desempenho, ajudando empresas a identificar e corrigir problemas rapidamente. Para a empresa de e-commerce, as ações recomendadas incluem reduzir custos com recursos subutilizados, proteger a infraestrutura corrigindo vulnerabilidades e melhorar a performance ajustando gargalos. Aspectos relacionados ao hardware físico e energia dos data centers estão fora do escopo do Trusted Advisor.

AWS Trusted Advisor

---

## Pergunta 59

O time de desenvolvimento de uma empresa implementou uma aplicação piloto. Para realizar o rollout, a CTO pediu que o Arquiteto de Soluções apresente os gastos com infraestrutura AWS durante o período piloto, a fim de analisar a viabilidade e aprovar a expansão.

Qual é o passo a passo que o Arquiteto de Soluções deve seguir para obter os dados para essa apresentação?

**Resposta correta:** Acessar o AWS CostExplorer, selecionar o período desejado, gerar um relatório detalhado dos custos e exportar os dados para apresentação.

**Explicação:** O AWS Cost Explorer é a ferramenta ideal para analisar e visualizar os custos e o uso da AWS. Ele permite criar relatórios detalhados e personalizáveis para diferentes períodos, filtrar dados por serviço ou região, e exportar as informações de forma clara para apresentações.

**Explicação geral:** O AWS Cost Explorer é uma ferramenta essencial para monitorar e analisar os custos da AWS. Ele permite explorar dados detalhados sobre uso e gastos, identificar tendências e prever custos futuros com base em padrões históricos. Para este caso, o Arquiteto de Soluções deve acessar o Cost Explorer, selecionar o período correspondente ao piloto, aplicar filtros como região ou tipo de serviço, e gerar relatórios detalhados. Esses relatórios podem ser facilmente exportados, auxiliando a CTO na avaliação financeira e no planejamento do rollout. Além disso, o Cost Explorer é integrado a outros serviços da AWS, oferecendo uma visão completa da utilização da infraestrutura. AWS Cost Explorer

---

## Pergunta 60

Uma empresa deseja utilizar o ECS Anywhere para executar tarefas e serviços de contêineres em seu ambiente local (on-premise). O Arquiteto de Soluções precisa estabelecer uma comunicação segura e eficaz entre os agentes locais e a AWS.

O que ele deve configurar?

**Resposta correta:** Configurar o AWS Local Gateway para gerenciar a conectividade com a AWS e implementar o agente ECS Anywhere nos servidores locais para registrar os hosts no cluster ECS.

**Explicação:** O AWS Local Gateway pode ser utilizado para gerenciar a conectividade com a AWS. O agente ECS Anywhere, ao ser configurado nos servidores locais, registra os hosts no cluster ECS, permitindo a execução e o gerenciamento de contêineres de forma segura.

**Explicação geral:** ECS Anywhere permite executar e gerenciar tarefas de contêineres em ambientes locais e na nuvem. Para estabelecer uma comunicação segura e eficaz, o agente ECS Anywhere deve ser configurado nos servidores locais, registrando-os no cluster ECS. O AWS Local Gateway pode ser utilizado para gerenciar a conectividade entre o ambiente on-premise e a AWS, garantindo integração e segurança para workloads híbridos. Amazon ECS Anywhere

---

## Pergunta 61

Um banco de investimentos precisa garantir a rastreabilidade e imutabilidade de todas as transações contábeis em seu sistema financeiro. O sistema segue uma arquitetura web de três camadas, composta por:

Camada de Apresentação (Frontend Web) para acesso dos usuários.

Camada de Aplicação (Backend API) responsável pelo processamento de transações.

Camada de Banco de Dados que deve armazenar as informações contábeis de forma imutável e auditável.

Para atender a requisitos regulatórios e evitar fraudes, a empresa precisa garantir que nenhuma transação possa ser alterada ou excluída sem registro.

Como o Arquiteto de Soluções deve proceder para implementar essa solução?

**Resposta correta:** Configurar o Amazon QLDB para armazenar transações de forma imutável; Criar uma API no Amazon API Gateway para intermediar requisições ao banco de dados; Hospedar o frontend no Amazon S3 e distribuir via Amazon CloudFront para otimizar a entrega.

**Explicação:** O Amazon QLDB garante que todas as transações sejam armazenadas de forma imutável e rastreável. O Amazon API Gateway fornece uma camada de comunicação segura entre o frontend e o banco de dados. O frontend da aplicação é hospedado no Amazon S3, garantindo alta disponibilidade, e o CloudFront melhora a distribuição global, reduzindo latência e custos.

**Explicação geral:** A melhor solução combina Amazon QLDB, Amazon API Gateway, Amazon S3 e Amazon CloudFront, garantindo segurança, escalabilidade e imutabilidade para o sistema contábil:

Amazon QLDB (Banco de Dados - Backend)

Armazena todas as transações de maneira imutável e auditável.

Permite rastrear cada modificação de dados, garantindo transparência regulatória.

Usa PartiQL para consultas avançadas sobre o histórico de transações.

Amazon API Gateway (Camada de Aplicação - Backend)

Intermedia todas as requisições ao banco de dados de forma segura e escalável.

Controla o acesso por meio de autenticação e autorização, garantindo que apenas usuários autorizados possam registrar e consultar transações.

Amazon S3 + Amazon CloudFront (Camada de Apresentação - Frontend)

O frontend da aplicação web é armazenado no Amazon S3, garantindo alta disponibilidade.

O Amazon CloudFront reduz latência e melhora a distribuição da aplicação para usuários internos e auditores.

Integra-se com AWS IAM e Cognito para autenticação segura dos usuários.

Essa arquitetura reduz a complexidade operacional, garante rastreabilidade completa, melhora tempo de resposta e permite que o banco de investimentos esteja em conformidade com auditorias e regulamentações financeiras. Amazon QLDB

---

## Pergunta 62

Uma empresa está enfrentando dificuldades para acessar e integrar conjuntos de dados externos de alta qualidade, essenciais para melhorar suas análises de mercado e treinar modelos de machine learning. O Arquiteto de Soluções foi solicitado a encontrar uma solução que facilite o acesso a esses dados de forma segura e otimizada.

Qual ação ele deve realizar para implementar essa solução utilizando serviços da AWS?

**Resposta correta:** Habilitar o AWS Data Exchange, acessar o catálogo de conjuntos de dados disponíveis e assinar provedores confiáveis de dados relevantes para a análise.

**Explicação:** Permite acessar dados de terceiros com segurança e qualidade garantida.

**Explicação geral:** O AWS Data Exchange é projetado para fornecer acesso seguro e eficiente a conjuntos de dados externos. Ele permite que empresas assinem provedores confiáveis e integrem os dados automaticamente com serviços como Amazon S3. Essa integração é essencial para usar os dados em análises posteriores ou treinar modelos de machine learning. Serviços como AWS Glue e Amazon QuickSight são complementares, mas dependem de dados previamente armazenados no S3. O Data Exchange é a ferramenta exclusiva para acessar e gerenciar o catálogo de dados externos.

AWS Data Exchange

---

## Pergunta 63

Uma empresa possui uma aplicação baseada em microsserviços e contêineres que opera em um ambiente híbrido. A equipe de TI enfrenta desafios para gerenciar clusters Kubernetes de maneira consistente entre a infraestrutura local e a nuvem AWS, resultando em maior complexidade operacional e dificuldade em atender às demandas de escalabilidade e resiliência.

Como o Arquiteto de Soluções deve proceder para implementar o Amazon EKS Anywhere e resolver esses problemas?

**Resposta correta:** Configurar o ambiente local com hardware compatível para clusters Kubernetes; Instalar o EKS Anywhere na infraestrutura local; Usar ferramentas de gerenciamento EKS para configurar e implantar os clusters Kubernetes.

**Explicação:** Seguir essas etapas permitirá gerenciar clusters Kubernetes de forma consistente em ambientes híbridos, eliminando a complexidade operacional e fornecendo escalabilidade e resiliência.

**Explicação geral:** Para resolver o problema de inconsistência no gerenciamento de clusters Kubernetes em um ambiente híbrido, o Arquiteto de Soluções deve:

Configurar o ambiente local com hardware compatível para clusters Kubernetes: Garantir que a infraestrutura local atenda aos requisitos para rodar Kubernetes de forma eficiente.

Instalar o EKS Anywhere na infraestrutura local: Configurar o EKS Anywhere para gerenciar clusters Kubernetes de forma local, utilizando as ferramentas específicas do serviço.

Usar ferramentas de gerenciamento EKS para configurar e implantar os clusters Kubernetes: Implantar e gerenciar os clusters de Kubernetes de forma integrada, garantindo consistência entre o ambiente local e a nuvem AWS.

Essa solução elimina a complexidade operacional, aumenta a resiliência da infraestrutura e permite a escalabilidade para atender às necessidades da aplicação. Amazon EKS Anywhere

---

## Pergunta 64

Uma arquiteta de soluções planeja adotar o Amazon ECS Anywhere para executar e gerenciar workloads de diversas aplicações que precisam rodar tanto em ambientes locais quanto na nuvem. A solução deve garantir facilidade no gerenciamento de contêineres, mantendo a consistência operacional em diferentes ambientes. Qual solução atenderá a esses requisitos?

**Resposta correta:** Implante o Amazon ECS Anywhere para gerenciar contêineres em servidores locais e instâncias EC2. Utilize o Amazon CloudWatch para monitorar os logs de desempenho das aplicações.

**Explicação:** O ECS Anywhere permite gerenciar contêineres em ambientes híbridos, como servidores locais e EC2, oferecendo consistência operacional e integração com ferramentas da AWS, como o CloudWatch, para monitoramento de desempenho.

**Explicação geral:** Amazon ECS Anywhere é uma extensão do Amazon Elastic Container Service (ECS) que permite executar e gerenciar workloads em contêineres tanto em ambientes locais quanto na nuvem. Ele oferece consistência operacional e integra-se com serviços da AWS, como CloudWatch e Systems Manager, para monitoramento e gerenciamento centralizado. Essa flexibilidade é ideal para empresas que operam em ambientes híbridos e desejam manter controle unificado sobre suas aplicações em contêineres. Amazon ECS Anywhere

---

## Pergunta 65

Uma empresa implementou recentemente uma solução de microserviços na AWS para atender a demandas de alta escalabilidade e quer garantir que o tráfego entre suas instâncias e serviços em diferentes VPCs seja inspecionado e filtrado adequadamente. No passado, a empresa utilizava soluções de inspeção e filtragem de tráfego em seu data center para garantir segurança e conformidade. Agora, deseja replicar essas funcionalidades na AWS.

Qual solução atenderá a esses requisitos?

**Resposta correta:** Use o Amazon GuardDuty para inspeção de tráfego e filtragem de tráfego entre as VPCs.

**Explicação:** O Amazon GuardDuty é um serviço de detecção de ameaças que analisa logs e tráfego suspeito, mas não realiza filtragem de tráfego diretamente entre VPCs.

**Explicação geral:** Para proteger o tráfego entre serviços e instâncias em diferentes VPCs, o AWS Network Firewall é a solução ideal. Ele permite criar regras personalizadas para inspeção e filtragem de tráfego, protegendo a comunicação entre VPCs de forma eficiente. O Network Firewall oferece suporte a detecção de intrusões, prevenção de ataques e filtragem de URLs, garantindo segurança em arquiteturas distribuídas. A configuração envolve a criação de políticas de firewall, associação das políticas às VPCs relevantes e a implementação de regras específicas de filtragem e inspeção de tráfego. AWS Network Firewall

---
