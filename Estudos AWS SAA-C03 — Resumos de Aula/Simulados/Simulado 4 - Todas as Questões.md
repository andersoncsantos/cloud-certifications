# Solutions Architect Associate (SAA-C03) - 4 - Resultados

> **Resumo:** Tentativa 2 Todos os domínios Todos os domínios · 65 todos · 30 correto · 35 incorreto · 0 ignorado

## Pergunta 1

Uma empresa deseja lançar uma versão piloto do seu website de comércio eletrônico em apenas uma de suas cinco regiões da AWS. Para avaliar o desempenho e a aceitação da nova versão, a empresa precisa redirecionar apenas 5% do tráfego dos usuários para essa nova implementação, mantendo os 95% restantes na versão atual do site.

Qual procedimento um Arquiteto de Soluções deve recomendar para distribuir esse tráfego de forma controlada?

**Resposta correta:** Aplicar a política de roteamento ponderado (Weighted Routing Policy) e definir as proporções de tráfego desejadas.

**Explicação:** A política de roteamento ponderado (Weighted Routing Policy) permite distribuir o tráfego entre diferentes destinos com base em pesos predefinidos. No cenário da empresa, é possível criar dois registros DNS no Route 53 apontando para as duas versões do site e atribuir um peso de 5 para a versão piloto e 95 para a versão atual, garantindo que apenas 5% do tráfego seja direcionado para a nova implementação. Essa abordagem é amplamente utilizada para testes A/B, lançamentos graduais e distribuição controlada de carga, oferecendo flexibilidade e segurança na implantação de novas versões sem impactar toda a base de usuários.

**Explicação geral:** O Amazon Route 53 oferece diferentes políticas de roteamento para atender a cenários específicos de distribuição de tráfego. Para testes A/B, lançamentos graduais e migração de serviços, a política de roteamento ponderado (Weighted Routing Policy) é a melhor escolha, pois permite definir percentuais exatos de tráfego para cada versão de um serviço.

Esse método é altamente flexível e pode ser ajustado dinamicamente, permitindo que a empresa aumente ou reduza o tráfego direcionado à versão piloto conforme os testes avançam. Além disso, ele pode ser integrado a ferramentas de monitoramento da AWS, como Amazon CloudWatch e AWS X-Ray, para avaliar o impacto da mudança antes de expandir a implementação para todos os usuários. Política de roteamento ponderado no Amazon Route 53

---

## Pergunta 2

Uma empresa utiliza volumes GP2 para sustentar uma aplicação interativa com baixa latência, garantindo um desempenho consistente. Com o crescimento da base de usuários, a equipe de engenharia precisa escalar a aplicação, aumentando a capacidade computacional sem comprometer a integridade dos dados armazenados.

Qual é a estratégia correta para escalar a aplicação e garantir que o armazenamento suporte esse crescimento?

**Resposta correta:** Migrar para volumes GP3, que oferecem melhor performance e custo-benefício, e utilizar Amazon EFS para compartilhamento de dados entre instâncias EC2.

**Explicação:** O GP3 permite um melhor controle sobre IOPS e throughput, melhorando o desempenho da aplicação sem a necessidade de aumentar o tamanho do volume. Além disso, o Amazon EFS permite compartilhamento entre instâncias, facilitando a escalabilidade horizontal.

**Explicação geral:** Os volumes GP2 do Amazon EBS podem ter limitações de escalabilidade devido ao acoplamento entre tamanho do volume e IOPS. Para uma aplicação interativa em crescimento, a melhor abordagem é migrar para GP3, que permite personalizar IOPS e throughput independentemente do tamanho. Além disso, utilizar Amazon EFS para compartilhamento de arquivos entre instâncias EC2 facilita a escalabilidade horizontal, evitando gargalos de armazenamento.

Comparação GP2 vs GP3 no Amazon EBS

---

## Pergunta 3

Um endpoint da VPC possibilita conexões privadas entre uma VPC e serviços compatíveis sem a necessidade de um gateway da Internet, dispositivo NAT, conexão VPN ou conexão AWS Direct Connect.

Neste contexto, quais serviços podem ser vinculados ao endpoint de gateway?

(selecione 2 alternativas)

**Respostas corretas:**
- **S3**
  - *Explicação:* O Amazon S3 também suporta endpoints de gateway, permitindo que instâncias dentro da VPC acessem buckets do S3 de forma privada, sem expor o tráfego à internet. Isso melhora a segurança e reduz custos de transferência de dados.
- **DynamoDB**
  - *Explicação:* O Amazon DynamoDB é um dos dois serviços compatíveis com endpoints de gateway na VPC. Ele permite acesso privado sem a necessidade de um gateway da internet ou NAT, reduzindo custos de saída de dados e melhorando a segurança da conexão.

**Explicação geral:** Os endpoints de gateway na AWS permitem acesso privado a serviços suportados sem depender da internet, melhorando a segurança e reduzindo custos. Atualmente, apenas dois serviços suportam endpoints de gateway: Amazon S3 e Amazon DynamoDB.

Outros serviços, como SQS, SNS e Kinesis, não podem ser vinculados a endpoints de gateway. No entanto, esses serviços podem ser acessados por meio de endpoints de interface (AWS PrivateLink), que criam um endpoint de rede privada dentro da VPC para comunicação segura.

Mais informações sobre AWS VPC Endpoints: Documentação oficial da AWS

---

## Pergunta 4

Uma empresa pretende integrar uma VPC da AWS ao seu ambiente on-premises e está avaliando a possibilidade de utilizar uma conexão Site-to-Site VPN para permitir a comunicação segura entre os dois ambientes.

Quais características devem ser consideradas para uma implementação bem-sucedida?

(selecione 3 alternativas)

**Respostas corretas:**
- **A conexão é criptografada e feita através de IPSec, rodando sobre a internet pública.**
  - *Explicação:* A Site-to-Site VPN utiliza o protocolo IPSec para fornecer uma conexão segura e criptografada entre a AWS e o ambiente on-premises, utilizando a internet pública como meio de transporte.
- **A conexão é feita entre o gateway virtual privado na AWS e o gateway do cliente no ambiente on-premises.**
  - *Explicação:* A conexão Site-to-Site VPN é estabelecida entre um AWS Virtual Private Gateway (VGW) e um Customer Gateway (CGW) localizado no ambiente on-premises, garantindo a comunicação entre a VPC e a rede local.
- **O gateway virtual privado pode ser substituído por um gateway de trânsito.**
  - *Explicação:* O AWS Transit Gateway pode substituir um Virtual Private Gateway (VGW) para permitir uma comunicação mais escalável entre múltiplas VPCs e redes on-premises. O TGW facilita a interconexão de várias conexões VPN de forma centralizada.

**Explicação geral:** Para integrar uma VPC da AWS ao ambiente on-premises utilizando uma Site-to-Site VPN, o arquiteto de soluções deve considerar que a conexão é estabelecida entre um AWS Virtual Private Gateway e um Customer Gateway no ambiente local. A comunicação ocorre via internet pública usando IPSec para garantir segurança. Alternativamente, o AWS Transit Gateway pode substituir o Virtual Private Gateway para interligar múltiplas redes de maneira mais eficiente.

Configuração de Site-to-Site VPN na AWS

---

## Pergunta 5

Uma empresa de e-commerce está migrando sua infraestrutura para a AWS e precisa garantir que sua aplicação suporte períodos de alto tráfego, como eventos de vendas sazonais e campanhas promocionais. O objetivo é escalar automaticamente os recursos para garantir performance sem desperdício de infraestrutura e custos desnecessários. A arquitetura deve permitir o ajuste automático da capacidade computacional, garantindo resposta rápida aos usuários mesmo sob alta demanda.

Qual a melhor abordagem para permitir a escalabilidade eficiente dessa aplicação na AWS utilizando uma solução sem servidor?

**Resposta correta:** Utilizar AWS Lambda para execução da lógica da aplicação, API Gateway para expor os endpoints e DynamoDB para armazenar os dados.

**Explicação:** Essa arquitetura sem servidor permite escalabilidade automática e reduz custos operacionais, já que os recursos são alocados sob demanda. O AWS Lambda lida com a execução do código, o API Gateway gerencia as requisições HTTP e o DynamoDB fornece armazenamento escalável e de baixa latência.

**Explicação geral:** Para garantir que uma aplicação de e-commerce suporte picos de tráfego sem a necessidade de gerenciamento de servidores, a melhor abordagem é utilizar AWS Lambda para a execução da lógica de negócio, API Gateway para expor os endpoints e Amazon DynamoDB como banco de dados escalável. O AWS Lambda permite executar código sob demanda sem necessidade de provisionar ou manter servidores, enquanto o API Gateway facilita a comunicação com a aplicação. O DynamoDB fornece armazenamento NoSQL altamente escalável, garantindo baixa latência mesmo durante picos de tráfego. Essa solução reduz custos, elimina a necessidade de manutenção de infraestrutura e permite que a aplicação cresça conforme a demanda, tornando-se uma escolha eficiente para aplicações baseadas em microsserviços sem servidor.

Arquitetura Serverless com AWS Lambda

---

## Pergunta 6

Uma empresa de tecnologia está desenvolvendo uma plataforma de colaboração corporativa que precisa permitir o acesso de usuários internos e externos. Os funcionários devem se autenticar utilizando o Active Directory da empresa, enquanto parceiros externos devem poder acessar a plataforma utilizando provedores de identidade de terceiros, como Google e Facebook. O Arquiteto de Soluções precisa configurar uma solução de federação para permitir que todos os usuários tenham acesso autenticado de forma segura e centralizada.

Como essa solução deve ser implementada?

**Resposta correta:** Configurar o Amazon Cognito com grupos de usuários para autenticação, definir grupos de identidades para mapear usuários autenticados e permitir a federação com provedores externos.

**Explicação:** O Cognito User Pool é utilizado para gerenciar usuários autenticados, enquanto o Identity Pool permite a federação de identidades de terceiros e o acesso a recursos da AWS. Essa abordagem garante um controle eficiente sobre autenticação e autorização.

**Explicação geral:** Explicação geral Para habilitar autenticação federada na aplicação, o Arquiteto de Soluções deve configurar Amazon Cognito com grupos de usuários (User Pools) para gerenciar a autenticação e grupos de identidades (Identity Pools) para permitir a federação de credenciais de provedores externos, como Google, Facebook e Active Directory via SAML. Essa abordagem permite um acesso seguro e centralizado, reduzindo a complexidade do gerenciamento de usuários.

Amazon Cognito - Documentação

---

## Pergunta 7

Uma aplicação que utiliza o AWS Lambda está enfrentando problemas de indisponibilidade. Após análises, constatou-se que a aplicação utiliza um banco de dados em uma sub-rede privada, compartilhada com contêineres ECS que estão operando, embora com alguma lentidão.

Como Arquiteto de Soluções, qual condição você identificaria como a provável causa da indisponibilidade da aplicação em Lambda?

**Resposta correta:** Timeout 900s (15m)

**Explicação:** O AWS Lambda tem um tempo máximo de execução de 900 segundos (15 minutos). Se a função estiver aguardando uma resposta do banco de dados e esse tempo for excedido, a execução será interrompida, resultando em falhas por timeout. Como a sub-rede privada também está sendo usada por contêineres ECS com lentidão, é possível que a aplicação esteja enfrentando congestionamento de rede ou alta latência no banco de dados, agravando os problemas de tempo de resposta.

**Explicação geral:** O AWS Lambda tem um tempo máximo de execução de 900 segundos (15 minutos). Quando há lentidão na rede ou no banco de dados, a função pode ultrapassar esse limite e ser interrompida, resultando em indisponibilidade. Como a sub-rede privada também hospeda contêineres ECS operando com lentidão, pode haver congestionamento de rede ou alto tempo de resposta do banco de dados, agravando o problema.

Soluções para mitigar essa questão incluem:

Melhorar a performance do banco de dados (otimização de queries e índices).

Aumentar a capacidade da sub-rede privada para reduzir a latência.

Usar caching para reduzir a carga no banco.

Avaliar alternativas escaláveis de banco de dados.

AWS Lambda Limits

---

## Pergunta 8

Uma organização precisa arquivar dados antigos do banco de dados on-premises para cumprir exigências legais de retenção por até 20 anos. O Arquiteto de Soluções deve integrar o sistema local à nuvem da AWS de forma eficiente, segura e econômica.

Qual solução deve ser implementada para conectar esse sistema ao armazenamento em nuvem?

**Resposta correta:** Configurar o AWS Storage Gateway para estabelecer a conexão entre o software de arquivamento e o armazenamento na AWS.

**Explicação:** O AWS Storage Gateway permite a integração direta entre o ambiente local e serviços de armazenamento na nuvem, como Amazon S3, S3 Glacier e EFS, garantindo sincronização eficiente de dados arquivados. Ele suporta acesso transparente a arquivos e backups, reduzindo custos e facilitando a recuperação de informações conforme necessário.

**Explicação geral:** O AWS Storage Gateway é a melhor solução para sincronizar e arquivar dados do ambiente on-premises na nuvem, permitindo que sistemas locais armazenem arquivos diretamente em Amazon S3 ou S3 Glacier sem necessidade de infraestrutura adicional. Ele oferece três modos de operação (File Gateway, Volume Gateway e Tape Gateway), cada um adequado para diferentes necessidades de backup, arquivamento e recuperação de dados.

AWS Storage Gateway

---

## Pergunta 9

Um aplicativo está hospedado em uma infraestrutura VPC organizada em duas camadas: uma para a camada web e outra para o backend. Ambas as partes da aplicação escalonam independentemente conforme a demanda e são protegidas por grupos de segurança. A camada web recebe tráfego diretamente da internet, enquanto a camada backend deve ser acessível apenas a partir da camada web.

Quais configurações devem ser aplicadas, respectivamente, para o tráfego da internet para a camada web e da camada web para a camada de backend?

**Resposta correta:** Permissão explícita para tráfego HTTP e HTTPS na camada web e permissão explícita com referência lógica no Security Group para comunicação entre a camada web e o backend.

**Explicação:** A camada web deve permitir tráfego HTTP e HTTPS a partir da internet. Para comunicação entre camadas, o grupo de segurança do backend deve permitir apenas tráfego proveniente do grupo de segurança da camada web, garantindo isolamento adequado.

**Explicação geral:** Para garantir segurança e escalabilidade, a camada web deve permitir tráfego HTTP e HTTPS da internet por meio do Security Group. Já a comunicação entre a camada web e a camada backend deve ser restrita via grupos de segurança, onde o backend aceita conexões apenas da camada web. Essa configuração reduz a superfície de ataque e melhora a segurança da aplicação.

Grupos de Segurança na AWS

---

## Pergunta 10

Um grupo de desenvolvedores de uma startup, composto por profissionais experientes em desenvolvimento, mas com pouca familiaridade em infraestrutura, planeja lançar um aplicativo baseado em microsserviços e contêineres sem servidor. Eles precisam concentrar seus esforços na construção do aplicativo, sem se preocuparem com a infraestrutura subjacente.

De que forma um Arquiteto de Soluções pode configurar a infraestrutura computacional para permitir que o grupo mantenha o foco no desenvolvimento?

**Resposta correta:** Criando um cluster ECS Fargate, definindo tarefas e serviços, configurando as definições de rede e implantando e monitorando o aplicativo.

**Explicação:** O Amazon ECS com Fargate elimina a necessidade de gerenciar servidores, permitindo que os desenvolvedores se concentrem apenas no desenvolvimento do aplicativo. O Fargate cuida do provisionamento e escalabilidade automática da infraestrutura.

**Explicação geral:** Para garantir que os desenvolvedores possam se concentrar no desenvolvimento sem se preocupar com infraestrutura, a melhor escolha é o Amazon ECS com Fargate. O Fargate permite a execução de contêineres sem a necessidade de gerenciar servidores, escalando automaticamente os recursos conforme a demanda. Diferente de soluções como EC2, que exigem provisionamento manual, ou Lambda, que não é adequado para aplicações persistentes baseadas em contêineres, o ECS com Fargate combina a flexibilidade dos contêineres com a praticidade do serverless. Além disso, integra-se com serviços como AWS App Runner, Amazon RDS e Amazon API Gateway para oferecer uma solução escalável e de alta disponibilidade.

AWS Fargate - Execução de Contêineres Serverless

---

## Pergunta 11

Uma empresa de produção audiovisual precisa armazenar grandes quantidades de arquivos de vídeo brutos, que são acessados esporadicamente após a finalização dos projetos. A empresa deseja garantir um nível de disponibilidade de 99,99% para esses dados, enquanto mantém a durabilidade e reduz custos sempre que possível.

Qual abordagem um Arquiteto de Soluções deve implementar para atender a esse requisito?

**Resposta correta:** Armazenar os arquivos no S3 Standard, pois essa classe de armazenamento garante 99,99% de disponibilidade sem necessidade de replicação entre regiões.

**Explicação:** O S3 Standard oferece 99,99% de disponibilidade por padrão, sem necessidade de configurar replicação entre buckets ou regiões. Essa classe é a mais indicada quando a empresa precisa de alta disponibilidade de acesso.

**Explicação geral:** Explicação geral Para garantir uma disponibilidade de 99,99%, a melhor abordagem é utilizar S3 Standard, que já oferece essa garantia sem necessidade de replicação entre regiões ou buckets adicionais. Estratégias como replicação entre regiões ou o uso de classes de menor custo podem melhorar a resiliência, mas não aumentam automaticamente a disponibilidade para 99,99%.

Classes de armazenamento do Amazon S3

---

## Pergunta 12

Uma startup de educação financeira oferece um aplicativo de cotações de ações atualizadas em tempo real. O aplicativo utiliza APIs gerenciadas pelo API Gateway, onde o servidor envia mensagens para o aplicativo do usuário assim que a cotação é atualizada no backend.

O que um Arquiteto de Soluções deve implementar para permitir esse tipo de comunicação?

**Resposta correta:** Deve implementar uma API WebSocket no console do API Gateway; Definir rotas e associá-las a métodos para processar as mensagens; Configurar integrações com o backend; Implantar a API e disponibilizar o endpoint WebSocket para o front-end do aplicativo.

**Explicação:** APIs WebSocket no API Gateway permitem comunicação bidirecional em tempo real entre o servidor e os clientes. O arquiteto deve definir rotas específicas para mensagens recebidas, configurar integrações com o backend e disponibilizar o endpoint WebSocket para o aplicativo consumir os eventos.

**Explicação geral:** Explicação geral Para suportar comunicação em tempo real onde o servidor pode enviar mensagens assim que novos dados estiverem disponíveis, a melhor abordagem é utilizar uma API WebSocket no API Gateway. Esse tipo de API mantém conexões abertas entre clientes e servidores, permitindo mensagens instantâneas sem a necessidade de polling. O arquiteto deve configurar rotas e integrações corretamente para gerenciar a comunicação entre o backend e os clientes.

Amazon API Gateway WebSocket APIs

---

## Pergunta 13

Uma plataforma de streaming de vídeos armazena seus arquivos em buckets do Amazon S3. Para melhorar o desempenho na distribuição de conteúdo, o Arquiteto de Soluções decidiu implementar replicação assíncrona entre regiões (Cross-Region Replication - CRR), garantindo redundância e menor latência para usuários em diferentes locais.

Quanto ao versionamento de buckets nesse processo, qual procedimento deve ser adotado?

**Resposta correta:** Versionar o bucket de origem e o bucket de destino.

**Explicação:** O Cross-Region Replication (CRR) do Amazon S3 exige que o versionamento esteja ativado em ambos os buckets. O bucket de origem precisa do versionamento para permitir que todas as versões dos objetos sejam replicadas corretamente, enquanto o bucket de destino também deve ser versionado para armazenar cada cópia do arquivo com seu histórico de alterações. Isso garante integridade, controle de versões e recuperação de dados caso seja necessário restaurar arquivos antigos ou corrigir alterações indesejadas.

**Explicação geral:** O Cross-Region Replication (CRR) do Amazon S3 é uma solução usada para replicação automática de objetos entre buckets em diferentes regiões, melhorando a resiliência, redundância e performance global. Para que o CRR funcione corretamente, tanto o bucket de origem quanto o bucket de destino devem estar com o versionamento ativado, garantindo que todas as versões dos arquivos sejam replicadas corretamente e permitindo restauração de versões antigas se necessário. Além disso, o CRR exige permissões adequadas no IAM e configuração correta da política de replicação. Cross-Region Replication no Amazon S3

---

## Pergunta 14

Uma fintech percebeu um aumento significativo de tentativas de acesso não autorizado à sua conta AWS e aos buckets do S3 onde são armazenados dados sensíveis dos clientes. Além disso, logs do CloudTrail revelaram múltiplas tentativas de login com credenciais inválidas e acessos suspeitos vindos de IPs desconhecidos. O time de segurança precisa implementar uma solução para mitigar riscos e fortalecer a proteção da conta e dos dados.

Quais ações um Arquiteto de Soluções deve implementar para aumentar a segurança da conta e do bucket S3?

**Resposta correta:** Habilitar MFA para usuários root e IAM, restringir o acesso ao bucket por políticas de IAM e ativar o AWS Config para monitoramento contínuo de alterações.

**Explicação:** O MFA adiciona uma camada extra de segurança para acessos privilegiados. Restringir o bucket com políticas de IAM evita acessos indevidos, e o AWS Config permite monitorar configurações da AWS em busca de alterações suspeitas.

**Explicação geral:** Para mitigar tentativas de invasão na conta e no bucket S3, um Arquiteto de Soluções deve habilitar MFA para usuários root e IAM, restringir o acesso ao bucket S3 com políticas de IAM, e ativar o AWS Config para monitorar atividades suspeitas. Essas ações garantem um aumento significativo na segurança, dificultando acessos indevidos e possibilitando auditoria contínua.

Melhores práticas de segurança na AWS

---

## Pergunta 15

Uma empresa do setor financeiro está migrando sua aplicação de processamento de transações para a AWS. A arquitetura precisa garantir alta disponibilidade, escalabilidade e resiliência para processar milhões de transações por segundo sem comprometer a integridade dos dados. Além disso, é essencial que os componentes da aplicação estejam desacoplados para evitar pontos únicos de falha e garantir que os serviços possam ser atualizados independentemente.

Qual a melhor solução de arquitetura para atender a esses requisitos?

**Resposta correta:** Utilizar Amazon SNS para enviar mensagens para múltiplos microsserviços e Amazon SQS para gerenciar filas assíncronas.

**Explicação:** O Amazon SNS permite a publicação de eventos para múltiplos assinantes simultaneamente, enquanto o Amazon SQS garante que cada serviço processe as mensagens de forma independente e confiável. Essa combinação assegura escalabilidade e resiliência na comunicação entre microsserviços.

**Explicação geral:** Para atender aos requisitos de alta disponibilidade, escalabilidade e resiliência na comunicação entre microsserviços, a melhor abordagem é a combinação do Amazon SNS e Amazon SQS. O SNS permite o envio de mensagens para múltiplos serviços simultaneamente, enquanto o SQS gerencia filas assíncronas, garantindo entrega confiável e desacoplamento dos componentes. Essa abordagem melhora a tolerância a falhas, possibilita escalabilidade horizontal e facilita a manutenção e atualização dos serviços sem impacto na operação. Além disso, ao combinar SNS e SQS, a arquitetura pode lidar melhor com picos de demanda e evitar sobrecarga nos serviços consumidores.

Arquitetura de Mensageria com SNS e SQS

---

## Pergunta 16

A equipe de Arquitetura de uma empresa está interessada em utilizar o Amazon SQS e o Amazon DynamoDB em conjunto com back-ends executados em instâncias dentro de uma VPC na AWS. A comunicação entre esses serviços deve ocorrer sem expor o tráfego à internet, garantindo segurança e desempenho.

Quais recursos fornecem, respectivamente, tecnologia altamente disponível e escalável para conectar a VPC de forma privada ao SQS e ao DynamoDB?

**Resposta correta:** Endpoint de interface para SQS e endpoint de gateway para DynamoDB.

**Explicação:** O Amazon SQS requer um endpoint de interface, pois é acessado via AWS PrivateLink. O Amazon DynamoDB utiliza um endpoint de gateway, permitindo comunicação privada sem necessidade de roteamento via internet.

**Explicação geral:** Para garantir uma comunicação segura e escalável entre back-ends dentro de uma VPC e os serviços Amazon SQS e Amazon DynamoDB, um endpoint de interface deve ser configurado para o SQS, enquanto um endpoint de gateway deve ser configurado para o DynamoDB. Essa abordagem evita que o tráfego passe pela internet pública, reduzindo latência e melhorando a segurança da aplicação.

Endpoints da VPC - AWS

---

## Pergunta 17

O sistema de comércio eletrônico de uma empresa necessita executar um processamento assíncrono e tem o Amazon Simple Queue Service (SQS) como parte de sua arquitetura. As leituras das filas devem ser otimizadas para que mensagens vazias e o consumo desnecessário com reprocessamentos sejam evitados.

Qual procedimento um Arquiteto de Soluções deve realizar para essa otimização?

**Resposta correta:** Implementar a sondagem longa (long polling) no SQS e configurar o parâmetro WaitTimeSeconds ao enviar uma solicitação de recebimento de mensagens para a fila SQS.

**Explicação:** A sondagem longa (long polling) reduz o número de chamadas à API ao aguardar até que uma mensagem esteja disponível antes de retornar a resposta. Isso minimiza o consumo de recursos e evita leituras desnecessárias.

**Explicação geral:** Para otimizar a leitura de mensagens no Amazon SQS e evitar consumo desnecessário de recursos, a melhor abordagem é utilizar a sondagem longa (long polling). Esse mecanismo permite que a solicitação de recebimento aguarde um tempo definido até que uma mensagem esteja disponível antes de retornar a resposta, reduzindo chamadas desnecessárias à API e melhorando a eficiência do processamento assíncrono. Configurar o parâmetro WaitTimeSeconds no ReceiveMessage permite ajustar esse comportamento de forma eficaz. Outras estratégias, como DLQs e filas de atraso, são úteis para diferentes propósitos, mas não resolvem diretamente a necessidade de otimização na leitura da fila principal.

Otimização de leituras no Amazon SQS

---

## Pergunta 18

Um site de previsões meteorológicas precisa atualizar suas informações a cada 30 minutos.

Quais configurações do CloudFront podem garantir que o cache seja automaticamente invalidado, permitindo que o conteúdo seja renovado por meio de uma nova solicitação ao arquivo na origem?

(selecione 3 alternativas)

**Respostas corretas:**
- **TTL padrão**
  - *Explicação:* O TTL padrão (Default TTL) é o tempo de cache utilizado caso a origem não forneça instruções específicas. Definir um Default TTL adequado permite um balanceamento entre performance e atualização dos dados.
- **TTL máximo**
  - *Explicação:* O TTL máximo (Maximum TTL) define o tempo máximo que um objeto pode permanecer em cache, garantindo que, mesmo que a origem não forneça diretrizes explícitas, o cache não será mantido por um período superior ao especificado.
- **TTL mínimo**
  - *Explicação:* O TTL mínimo (Minimum TTL) define o tempo mínimo pelo qual o CloudFront manterá um objeto em cache antes de verificar se há uma versão mais recente na origem. Configurar um valor de 30 minutos garante que os dados sejam atualizados conforme necessário.

**Explicação geral:** Para garantir que o cache do CloudFront seja atualizado automaticamente a cada 30 minutos, a melhor abordagem é configurar o TTL mínimo, máximo e padrão corretamente. O TTL mínimo força a verificação de atualizações na origem após o período especificado, o TTL máximo limita o tempo máximo de armazenamento do cache e o TTL padrão fornece um valor base caso a origem não defina um tempo específico. A combinação dessas configurações garante que os usuários recebam informações atualizadas sem necessidade de invalidações manuais constantes.

Configuração de TTL no CloudFront

---

## Pergunta 19

Um Arquiteto de Soluções planeja utilizar o Amazon RDS Multi-AZ para melhorar a disponibilidade e a tolerância a falhas de uma aplicação.

Todas as informações sobre esse serviço são verdadeiras, EXCETO?

**Resposta correta:** Podem estar distribuídas em mais de uma região.

**Explicação:** O Amazon RDS Multi-AZ replica os dados de forma síncrona apenas dentro da mesma região para garantir failover rápido. Para replicação entre regiões, deve-se utilizar o RDS Read Replicas ou o Aurora Global Database.

**Explicação geral:** O Amazon RDS Multi-AZ melhora a disponibilidade ao replicar dados para uma instância de espera em outra Zona de Disponibilidade dentro da mesma região. O tráfego é sempre direcionado pelo CNAME para a instância primária ativa, e backups automáticos são realizados na réplica para reduzir impacto operacional. No entanto, o Multi-AZ não replica dados entre regiões; para isso, é necessário utilizar Read Replicas ou outras soluções específicas. Isso diferencia o Multi-AZ de estratégias de disaster recovery global.

Amazon RDS Multi-AZ

---

## Pergunta 20

Uma loja virtual, hospedada em três servidores atrás de um ELB e do Route 53, está enfrentando desempenho inadequado durante os horários de pico. Um Arquiteto de Soluções identificou que uma das instâncias está desligada e que a infraestrutura ativa não é capaz de lidar com toda a carga durante o período reportado.

O que pode ser feito para que esse problema não ocorra?

**Resposta correta:** Anexe o ELB ao ASG  e adicione verificações de integridade do ELB ao ASG para que possa identificar e substituir instâncias não íntegras.

**Explicação:** O Auto Scaling Group (ASG) permite adicionar ou remover instâncias automaticamente de acordo com a demanda. Ao configurar as verificações de integridade do Elastic Load Balancer (ELB) dentro do ASG, instâncias que estiverem falhando podem ser detectadas e substituídas automaticamente, garantindo que sempre haja capacidade suficiente para lidar com a carga nos horários de pico.

**Explicação geral:** O Elastic Load Balancing distribui automaticamente o tráfego de entrada de aplicações entre todas as instâncias do EC2 em execução. O Elastic Load Balancing ajuda a gerenciar solicitações de entrada roteando o tráfego de forma otimizada para que nenhuma instância seja sobrecarregada.

Para usar o Elastic Load Balancing com seu grupo do Auto Scaling, anexe um ELB ao ASG. Isso registra o grupo com o balanceador de carga, o qual atua como um ponto único de contato para todo o tráfego da Web de entrada para seu grupo do Auto Scaling.

Quando você usa o Elastic Load Balancing com seu grupo do Auto Scaling, não é necessário registrar suas instâncias do EC2 no balanceador de carga. As instâncias iniciadas pelo grupo do Auto Scaling serão automaticamente registradas no balanceador de carga. Da mesma forma, as instâncias que são terminadas pelo grupo do Auto Scaling terão o registro cancelado automaticamente no balanceador de carga.

Depois de anexar um load balancer ao grupo do Auto Scaling, você poderá configurar o grupo do Auto Scaling para usar métricas do Elastic Load Balancing (como a contagem de solicitações do balanceador de carga da aplicação por destino) para dimensionar o número de instâncias no grupo conforme a demanda flutua.

Opcionalmente, você pode adicionar verificações de integridade do Elastic Load Balancing ao seu grupo do Auto Scaling para que o Amazon EC2 Auto Scaling possa identificar e substituir instâncias não íntegras com base nessas verificações de integridade adicionais. Caso contrário, você pode criar um alarme do CloudWatch para notificá-lo se a contagem de hosts íntegros do grupo de destino for menor do que o permitido

AWS Auto Scalling Group

---

## Pergunta 21

Uma Arquiteta de Soluções deseja implementar um processo de Fanout utilizando Amazon SNS e Amazon SQS para que, após uma compra, um microsserviço e uma função serverless possam processar separadamente a redução do estoque e o envio de um e-mail ao cliente.

Para garantir a segurança e o controle de acesso entre esses serviços, o que ela deve configurar nessa arquitetura?

**Resposta correta:** Criar funções (roles) no IAM para autorizar que o backend poste a mensagem no SNS, que o SQS leia o tópico do SNS e que o SQS se integre ao Lambda e SES.

**Explicação:** Para garantir segurança e controle de acesso em uma arquitetura de Fanout utilizando SNS e SQS, a melhor prática é definir permissões explícitas via IAM Roles. Essa abordagem segue o princípio de menor privilégio, garantindo que cada serviço só tenha acesso estritamente necessário para operar corretamente. IAM Role para o Backend: Permite que o serviço de backend publique mensagens no Amazon SNS, garantindo que apenas serviços autorizados possam postar eventos no tópico. IAM Role para SQS: Autoriza cada fila SQS a ler mensagens do SNS, garantindo que apenas filas específicas possam consumir eventos. IAM Role para Lambda e SES: Define permissões para que o Lambda processe eventos da fila SQS e para que o SES envie e-mails, garantindo que apenas serviços autorizados possam acessar esses recursos

**Explicação geral:** Em uma arquitetura de Fanout com Amazon SNS e Amazon SQS, o principal meio de garantir segurança e controle de acesso é configurar permissões IAM adequadas. Isso assegura que apenas serviços autorizados possam publicar, ler ou processar mensagens, evitando acessos não autorizados ou falhas na comunicação.

Essa abordagem segue as melhores práticas da AWS, garantindo que cada serviço tenha acesso mínimo necessário para operar e permitindo auditoria detalhada via AWS CloudTrail.

Controle de Acesso no Amazon SNS

---

## Pergunta 22

Uma empresa está desenvolvendo um portal corporativo para disponibilizar serviços personalizados aos seus clientes. A equipe de infraestrutura identificou a necessidade de um balanceador de carga seguro que permita o roteamento avançado de tráfego com base em host-header, http-header, http-request-method, path-pattern, query-string e source-ip.

Além disso, a empresa deseja garantir que apenas conexões seguras (HTTPS) sejam aceitas, além de aplicar regras de redirecionamento e autenticação para proteger os serviços expostos.

Qual solução o Arquiteto de Soluções deve implementar para atender a esse requisito?

**Resposta correta:** Configurar o Application Load Balancer (ALB), habilitar HTTPS com certificados gerenciados no ACM e implementar regras de roteamento avançadas para controle do tráfego.

**Explicação:** Configurar o Application Load Balancer (ALB) – O ALB opera na camada 7 do modelo OSI, permitindo a aplicação de filtros avançados, como host-header, path-pattern e query-string, garantindo um roteamento dinâmico do tráfego. Habilitar HTTPS com certificados gerenciados no ACM – O AWS Certificate Manager (ACM) pode ser integrado ao ALB para gerenciar automaticamente a renovação e segurança dos certificados SSL/TLS, garantindo que todas as conexões sejam criptografadas. Implementar regras de roteamento avançadas para controle do tráfego – O ALB permite configurar redirecionamentos, autenticação com o Cognito ou OpenID e ações baseadas em headers e métodos HTTP, aumentando a segurança e a personalização da aplicação. Essa abordagem garante um balanceador flexível, seguro e otimizado para aplicações web, atendendo aos requisitos de roteamento avançado e proteção do tráfego.

**Explicação geral:** O Application Load Balancer (ALB) é a melhor escolha para balanceamento de carga em aplicações web que exigem roteamento dinâmico e segurança avançada. Ele oferece recursos específicos que atendem diretamente aos requisitos do cenário proposto:

Roteamento avançado na camada 7

O ALB permite regras personalizadas para direcionar tráfego com base em host-header, query-string, path-pattern, http-request-method, http-header e source-ip.

Isso possibilita a entrega de conteúdo direcionado, como redirecionamento de usuários por idioma ou localização, além da separação de tráfego entre serviços internos e externos.

Segurança aprimorada com HTTPS e ACM

Suporte nativo ao AWS Certificate Manager (ACM) para gerenciamento automático de certificados SSL/TLS.

Configuração de regras de segurança para permitir apenas tráfego HTTPS, bloqueando conexões HTTP não seguras.

Integração com autenticação e controle de acesso

Suporte à autenticação direta via AWS Cognito ou OpenID Connect, eliminando a necessidade de gerenciar autenticação em cada aplicação.

Isso melhora a segurança ao centralizar o controle de acesso de usuários autenticados.

Escalabilidade e alta disponibilidade

Distribuição automática de tráfego entre instâncias em múltiplas zonas de disponibilidade (AZs).

Integração com Auto Scaling para garantir que a infraestrutura cresça ou reduza conforme a demanda.

Monitoramento e depuração

Logs detalhados no AWS CloudWatch e integração com o AWS X-Ray, permitindo a análise e otimização do desempenho da aplicação.

O Network Load Balancer (NLB) pode ser mais adequado para tráfego de baixa latência na camada 4, como conexões TCP/UDP, mas não atende às exigências de roteamento avançado. Já o Route 53 é um serviço de resolução de DNS e não substitui um balanceador de carga real.

Portanto, o ALB se destaca como a solução ideal para cenários que exigem controle granular sobre o tráfego, segurança aprimorada e escalabilidade automática.

AWS Elastic Load Balancing

---

## Pergunta 23

Uma empresa está migrando seus dados sensíveis para a AWS e deseja implementar criptografia de chave simétrica com 256 bits para proteger informações armazenadas em seus serviços, garantindo conformidade com padrões de segurança.

Quais ações a empresa deve adotar para configurar e aplicar a criptografia corretamente?

**Resposta correta:** Criar uma chave mestra no AWS KMS com o algoritmo AES-256, configurar permissões de acesso no IAM e ativar a criptografia nos serviços de armazenamento da AWS.

**Explicação:** Criar uma chave mestra no AWS KMS com o algoritmo AES-256 – Definir uma Customer Managed Key (CMK) com AES-256 para gerenciar a criptografia de dados. O AES-256 é um dos algoritmos mais seguros e amplamente adotados para criptografia simétrica. Configurar permissões de acesso no IAM – Criar políticas no AWS Identity and Access Management (IAM) para garantir que apenas usuários e serviços autorizados possam usar a chave KMS. Ativar a criptografia nos serviços de armazenamento da AWS – Habilitar a criptografia AES-256 nos serviços como Amazon S3, Amazon EBS, Amazon RDS e DynamoDB para proteger os dados automaticamente.

**Explicação geral:** O AWS Key Management Service (KMS) é a solução recomendada para criptografia gerenciada e escalável na AWS. Ele permite o uso de AES-256, um dos algoritmos mais seguros para proteção de dados.

Para implementar a criptografia corretamente, a empresa deve:

Criar uma chave KMS com AES-256 para gerenciar a criptografia.

Definir permissões no IAM para controlar o acesso às chaves.

Ativar a criptografia em serviços da AWS como S3, EBS, RDS e DynamoDB, garantindo que todos os dados armazenados sejam protegidos automaticamente.

Essa abordagem garante que a empresa esteja em conformidade com padrões de segurança e boas práticas recomendadas para proteção de dados na nuvem.

Para mais informações, consulte a documentação oficial da AWS: Visão Geral do AWS KMS

---

## Pergunta 24

Um time de desenvolvimento deu início a um projeto de backend que necessita acessar um banco de dados RDS protegido por um usuário e senha. Com o objetivo de reforçar a segurança da organização, há uma diretriz para que as credenciais dos bancos de dados não sejam incorporadas ao código, além de serem alteradas ou rotacionadas automaticamente a cada 3 meses.

Como é possível implementar essa solução sem violar a diretriz?

**Resposta correta:** com uma chamada de API para o Secrets Manager

**Explicação:** O AWS Secrets Manager é o serviço recomendado para armazenamento seguro e rotação automática de credenciais. Ele permite que a aplicação acesse as credenciais do RDS sem armazená-las no código, recuperando os segredos dinamicamente via API. Além disso, o Secrets Manager pode automatizar a rotação das credenciais conforme a diretriz da empresa, garantindo conformidade e segurança contínua.

**Explicação geral:** Para garantir que as credenciais do Amazon RDS sejam armazenadas com segurança e rotacionadas automaticamente a cada três meses, a melhor solução é utilizar o AWS Secrets Manager. Esse serviço permite que a aplicação recupere credenciais dinamicamente, sem precisar armazená-las no código, além de fornecer um mecanismo nativo para rotação automática de senhas.

Embora o AWS Systems Manager Parameter Store possa armazenar credenciais, ele não gerencia a rotação de maneira automática para bancos de dados, tornando o Secrets Manager a solução mais indicada.

AWS Secrets Manager – Gerenciamento de Segredos

---

## Pergunta 25

A aplicação principal de uma startup do setor médico consiste em um aplicativo de monitoramento que armazena dados de saúde dos pacientes por meio de streaming em tempo real.

Devido ao alto custo de armazenamento, há uma necessidade de incorporar uma consulta SQL para filtrar os dados mais relevantes durante a transmissão, antes de armazená-los.

Que solução o Arquiteto de Soluções deve implementar?

**Resposta correta:** Implementar o Amazon Managed Service for Apache Flink para processar e filtrar os dados em tempo real, aplicando consultas SQL, antes de armazená-los no Amazon S3.

**Explicação:** O Amazon Managed Service for Apache Flink, anteriormente, Kinesis Analytics, permite processar e analisar dados de streaming em tempo real usando SQL padrão. Com ele, é possível aplicar consultas SQL diretamente aos dados em trânsito, filtrando e transformando as informações antes de armazená-las no Amazon S3. Isso reduz o volume de dados armazenados, diminuindo os custos e garantindo que apenas os dados mais relevantes sejam mantidos. Para mais informações, consulte a documentação oficial da AWS:

**Explicação geral:** Para atender à necessidade de filtrar dados de saúde dos pacientes em tempo real, aplicando consultas SQL durante a transmissão e antes do armazenamento, a solução mais adequada é o Amazon Managed Service for Apache Flink. Este serviço permite processar e analisar fluxos de dados em tempo real, aplicando transformações e filtragens conforme necessário. Ao utilizar o Amazon Managed Service for Apache Flink, é possível reduzir significativamente o volume de dados armazenados no Amazon S3, garantindo que apenas as informações mais relevantes sejam mantidas, o que resulta em economia de custos e eficiência no armazenamento. Para mais detalhes, consulte a documentação oficial da AWS:

Amazon Managed Service Apache for Flink

Nota:

Descontinuação do Amazon Kinesis Analytics entre 15 de outubro de 2025 e 27 de janeiro de 2026.

Descontinuação do Kinesis Analytics

---

## Pergunta 26

Um time de infraestrutura de uma empresa precisa automatizar a implementação dos componentes de uma rede na AWS utilizando Infraestrutura como Código (IaC).

Além de garantir a orquestração e provisionamento automatizado, a equipe deseja aplicar boas práticas de segurança, escalabilidade e versionamento para manter um ambiente modular, repetível e auditável.

Qual procedimento deverá ser adotado nesta solução?

**Resposta correta:** Criar um template no AWS CloudFormation, implementar a pilha (Stack) e versionar a infraestrutura com repositório de código.

**Explicação:** Criar um template no AWS CloudFormation – Desenvolver um modelo em YAML ou JSON para definir os componentes da rede, como VPC, sub-redes, tabelas de rotas, gateways, grupos de segurança e NATs, garantindo uma estrutura padronizada e escalável. Implementar a pilha (Stack) com base no template – Implantar os recursos definidos no modelo através de uma Stack, que gerenciará o ciclo de vida da infraestrutura e permitirá futuras atualizações ou rollback automático. Versionar a infraestrutura com repositório de código – Armazenar o template no AWS CodeCommit, GitHub ou Bitbucket, permitindo rastreamento de alterações, controle de versão e auditoria para facilitar a manutenção e escalabilidade da rede. Essa abordagem assegura que a infraestrutura de rede seja implementada de forma padronizada, segura e auditável, além de permitir facilidade na escalabilidade da solução.

**Explicação geral:** A Infraestrutura como Código (IaC) é essencial para garantir automação, escalabilidade e segurança na AWS. O CloudFormation é a solução recomendada para provisionar componentes de rede de forma modular e gerenciável, permitindo versionamento e auditoria contínua.

Isso garante que a infraestrutura de rede seja segura, reprodutível e facilmente escalável, sem depender de configurações manuais propensas a erro.

Para mais informações, consulte: AWS CloudFormation – Automação de Infraestrutura

---

## Pergunta 27

Uma plataforma de vídeos em streaming tem enfrentado questões de qualidade de imagem e interrupções nas reproduções em alguns países distantes de sua infraestrutura de origem. Para corrigir esse problema, um Arquiteto de Soluções sugeriu a implementação de uma distribuição do CloudFront.

De que maneira esse serviço pode solucionar esse problema?

(selecione 2 alternativas)

**Respostas corretas:**
- **Fazendo cache de conteúdo dinâmico numa infraestrutura global.**
  - *Explicação:* O CloudFront pode otimizar a entrega de conteúdo dinâmico, como transmissões ao vivo e vídeos sob demanda, ao roteá-los pela rede da AWS com menor latência. Ele usa conexões otimizadas entre os pontos de presença (PoPs) e a origem, garantindo um carregamento mais rápido e menos interrupções.
- **Fazendo cache de conteúdo estático numa infraestrutura global.**
  - *Explicação:* O Amazon CloudFront armazena conteúdo estático (como imagens, vídeos, arquivos CSS e JavaScript) em Edge Locations ao redor do mundo. Isso reduz a necessidade de buscar o conteúdo na origem toda vez que um usuário acessa, melhorando a latência e diminuindo interrupções no streaming.

**Explicação geral:** O Amazon CloudFront melhora a experiência de streaming reduzindo a latência e aumentando a qualidade dos vídeos, independentemente da localização do usuário. Ele faz isso cacheando conteúdos estáticos e dinâmicos em Edge Locations distribuídas globalmente, minimizando a necessidade de acessar a origem sempre que um usuário solicita um vídeo.

Com essa estratégia, o CloudFront diminui a carga nos servidores de origem, melhora o desempenho do streaming e reduz problemas como interrupções e baixa qualidade de imagem, especialmente para usuários distantes da infraestrutura original.

Amazon CloudFront - Entrega de Conteúdo Global

---

## Pergunta 28

Uma grande empresa de publicidade está migrando seus sistemas para a AWS. Seus processos envolvem a produção e o processamento de milhares de vídeos e imagens diariamente, exigindo um sistema de arquivos distribuído de alta performance com baixa latência no acesso aos dados. Atualmente, esses processos são executados em servidores Linux no ambiente on-premises, e a empresa deseja replicar essa arquitetura na nuvem sem comprometer o desempenho.

Qual abordagem um Arquiteto de Soluções deve implementar para garantir compatibilidade com POSIX e atender aos requisitos de performance da aplicação?

**Resposta correta:** Configurar FSx for Lustre e EFS para disponibilizar um sistema de arquivos distribuído e escalável.

**Explicação:** O FSx for Lustre pode ser configurado diretamente a partir do console AWS ou via CLI, sendo montado nas instâncias EC2 com Linux utilizando o comando mount . O EFS deve ser configurado com permissões adequadas via Security Groups e montado utilizando o comando mount -t nfs4 . Ambos garantem compatibilidade POSIX e integração com instâncias Linux.

**Explicação geral:** Para migrar uma aplicação Linux de processamento de mídia para a AWS com suporte POSIX, a melhor abordagem é configurar FSx for Lustre e EFS. O FSx for Lustre pode ser montado via mount nas instâncias EC2, garantindo baixa latência. O EFS permite compartilhamento entre múltiplos servidores, sendo montado via NFS4. Configurar Security Groups e IAM corretamente é essencial para garantir acesso seguro aos sistemas de arquivos.

FSx for Lustre - Documentação

---

## Pergunta 29

A equipe de segurança da informação solicitou a um Arquiteto de Soluções que verificasse se o tráfego de dados entre algumas VPCs e os serviços públicos da AWS, como o DynamoDB, S3 e SNS, está sendo realizado de maneira segura, sem utilizar o fluxo público da internet.

Quais serviços da VPC devem estar implementados para garantir essa segurança?

(selecione 2 alternativas)

**Respostas corretas:**
- **Configurar um Endpoint de Interface para acessar serviços compatíveis via AWS PrivateLink.**
  - *Explicação:* O Endpoint de Interface permite acessar serviços públicos da AWS como SNS e S3 de forma segura, sem precisar da internet, utilizando a infraestrutura privada da AWS.
- **Configurar um Endpoint de Gateway para acessar serviços compatíveis como DynamoDB e S3.**
  - *Explicação:* O Endpoint de Gateway permite a comunicação privada entre a VPC e serviços como S3 e DynamoDB, sem a necessidade de tráfego pela internet.

**Explicação geral:** Para garantir a comunicação segura entre uma VPC e serviços públicos da AWS, sem utilizar a internet, devem ser utilizados Endpoints de Interface (para serviços compatíveis com AWS PrivateLink) e Endpoints de Gateway (para serviços como S3 e DynamoDB). Essas soluções permitem que o tráfego permaneça dentro da rede privada da AWS, melhorando a segurança e a eficiência da comunicação.

VPC endpoints

---

## Pergunta 30

Uma empresa global que possui infraestrutura na região Oeste dos EUA (Norte da Califórnia - us-west-1) oferece cursos de idiomas em diversos países.

Embora a performance de suas plataformas seja geralmente excelente, em momentos de tráfego intenso na internet, alguns alunos relatam lentidão no carregamento de dados dinâmicos no aplicativo.

Como um Arquiteto de Soluções pode implementar um serviço para melhorar essa situação?

**Resposta correta:** Criando um acelerador no console do AWS Global Accelerator, configurando os endpoints com os serviços de origem, definindo as políticas de roteamento para direcionar o tráfego, e ativando o acelerador para que melhore a performance e disponibilidade.

**Explicação:** O Amazon CloudFront melhora a entrega de conteúdo ao armazenar cópias de dados em edge locations, mas sua principal função é otimizar o carregamento de conteúdo estático, como imagens e vídeos. No caso de dados dinâmicos, ele não é a melhor solução para melhorar a latência da rede globalmente.

**Explicação geral:** O AWS Global Accelerator é a solução ideal para esse cenário, pois melhora a performance de dados dinâmicos direcionando o tráfego por meio da rede global da AWS, ao invés da internet pública. Ele reduz a latência ao encaminhar automaticamente os usuários para o endpoint mais próximo e saudável, garantindo melhor estabilidade e desempenho mesmo durante picos de tráfego.

O Amazon CloudFront é eficiente para melhorar a entrega de conteúdo estático , como imagens e vídeos, mas não é a melhor opção para otimizar tráfego dinâmico. Já o Amazon ElastiCache melhora a performance de bancos de dados ao armazenar dados frequentemente acessados na memória, mas não resolve problemas de latência global. AWS Global Accelerator – Melhorando a Performance Global

---

## Pergunta 31

Uma empresa opera uma aplicação que faz uso do Amazon RDS para armazenar os dados de transações de milhares de clientes. Para garantir a segurança e a recuperação dos dados, é necessário realizar backups diários sem gerar custos desnecessários.

Qual recurso do RDS permite esse procedimento de maneira mais econômica?

**Resposta correta:** Utilizar snapshots incrementais a cada cópia para reduzir o consumo de armazenamento.

**Explicação:** O Amazon RDS cria snapshots incrementais após o primeiro backup completo, armazenando apenas as diferenças entre backups sucessivos. Isso reduz o custo de armazenamento e otimiza o tempo de backup e recuperação.

**Explicação geral:** Para minimizar custos e garantir backups eficientes no Amazon RDS, a melhor abordagem é utilizar snapshots incrementais. O primeiro backup criado é integral, mas os subsequentes armazenam apenas as alterações, reduzindo a necessidade de espaço e otimizando o processo de restauração. Embora Read Replicas e Multi-AZ melhorem a disponibilidade e o desempenho, eles não substituem um mecanismo adequado de backup. Configurar a retenção automática de snapshots e a cópia para outras regiões também é uma boa prática para recuperação em desastres.

Backup e Restauração no Amazon RDS

---

## Pergunta 32

A equipe de arquitetura de uma empresa está projetando uma infraestrutura para uma aplicação resiliente. Para garantir alta disponibilidade e tolerância a falhas, é fundamental compreender a relação entre zonas de disponibilidade, VPCs e sub-redes na AWS.

Qual abordagem um Arquiteto de Soluções deve adotar para configurar corretamente esses recursos?

**Resposta correta:** Criar múltiplas sub-redes dentro de uma única zona de disponibilidade, garantindo que cada subrede esteja vinculada exclusivamente a uma zona.

**Explicação:** Uma zona de disponibilidade pode conter várias sub-redes, mas cada sub-rede deve estar contida em uma única zona de disponibilidade. Isso garante isolamento e redundância na infraestrutura da AWS.

**Explicação geral:** Para garantir alta disponibilidade e escalabilidade, um Arquiteto de Soluções deve criar múltiplas sub-redes dentro de cada zona de disponibilidade, garantindo que cada sub-rede esteja associada a apenas uma zona específica. Isso permite distribuir cargas de trabalho e implementar estratégias de failover eficientes. Configurar corretamente a relação entre VPCs, zonas de disponibilidade e sub-redes é essencial para construir uma infraestrutura robusta e resiliente.

Sub-redes e zonas de disponibilidade na AWS

---

## Pergunta 33

Uma empresa opera um blog de tecnologia em instâncias EC2 distribuídas em várias zonas de disponibilidade, gerenciadas por um Application Load Balancer (ALB).

Caso uma das instâncias falhe, qual será o impacto nessa solução?

**Resposta correta:** O Balanceador deixará de enviar requisições para a instância com falha.

**Explicação:** O Application Load Balancer (ALB) monitora o estado das instâncias EC2 associadas a ele através de health checks. Se uma instância falhar e não responder corretamente aos health checks, o ALB automaticamente a remove do grupo de destino, deixando de encaminhar requisições para ela. Isso garante que o tráfego seja direcionado apenas para instâncias saudáveis, mantendo a disponibilidade do serviço.

**Explicação geral:** O Application Load Balancer (ALB) garante alta disponibilidade e balanceamento de carga ao distribuir requisições entre instâncias EC2 ativas em diferentes Zonas de Disponibilidade. Quando uma instância falha, o ALB deixa de encaminhar tráfego para ela com base nos health checks, redirecionando as requisições para as instâncias saudáveis restantes. No entanto, ele não encerra, substitui ou recria instâncias automaticamente. Para garantir que novas instâncias sejam iniciadas quando necessário, deve-se utilizar um Auto Scaling Group (ASG).

Application Load Balancer – Documentação AWS

---

## Pergunta 34

Um arquiteto de soluções trabalha em uma empresa com presença global que possui um website acessível através de um domínio registrado pelo Route 53. Recentemente, com o intuito de otimizar o tráfego de requisições dos usuários, a política de roteamento desse recurso foi alterada. Após essa mudança, foi observado um aumento de 50% nos custos associados.

De acordo com esses dados, qual mudança de política justifica esse aumento?

**Resposta correta:** Alteração de Padrão para Baseado em Latência.

**Explicação:** A política baseada em latência direciona os usuários para a região mais rápida, o que pode aumentar o uso de endpoints mais caros em diferentes regiões, elevando os custos de tráfego de saída.

**Explicação geral:** A alteração da política de roteamento de padrão para baseado em latência justifica o aumento dos custos porque esse método direciona os usuários para a região com menor latência. Isso pode resultar no uso mais frequente de servidores em regiões com custos de tráfego de saída mais altos, especialmente se a infraestrutura da empresa estiver distribuída em múltiplas regiões da AWS. O roteamento baseado em latência pode aumentar o uso de servidores premium, aumentar a dependência de inter-region transfers e aumentar a carga em pontos de presença distribuídos globalmente. Para mitigar esse impacto financeiro, é recomendável avaliar os custos regionais e considerar alternativas como geoproximidade ou balanceamento ponderado.

Políticas de roteamento do Route 53

---

## Pergunta 35

Uma Arquiteta de Soluções necessita transferir alguns arquivos para uma instância Linux diretamente de sua estação de trabalho por meio de uma conexão SSH. A instância foi configurada na AWS e deve permitir acesso seguro via SCP ou SFTP.

Quais são os pré-requisitos necessários para realizar essa tarefa?

(selecione 3 alternativas)

**Respostas corretas:**
- **Permitir o tráfego pela porta 22 no Security Group.**
  - *Explicação:* Para que a conexão SSH seja estabelecida, a porta 22 precisa estar aberta no Security Group da instância EC2, permitindo acesso a partir do IP de origem autorizado.
- **Definir as permissões para a chave chmod 400 suachave.pem .**
  - *Explicação:* O SSH exige que a chave privada tenha permissões restritas para evitar falhas de segurança. O comando chmod 400 suachave.pem garante que apenas o proprietário possa ler a chave.
- **Baixar a chave privada .pem para a sua estação de trabalho.**
  - *Explicação:* A chave privada .pem é necessária para autenticar a conexão SSH com a instância EC2. Sem ela, a conexão será recusada.

**Explicação geral:** Explicação geral Para transferir arquivos via SSH para uma instância Linux na AWS, a arquiteta deve garantir que a chave privada .pem seja baixada e tenha permissões restritas ( chmod 400 ), e que a porta 22 esteja aberta no Security Group. O Network ACL pode ser ajustado para segurança adicional, mas não é um pré-requisito essencial se o Security Group já permite o tráfego SSH.

Conectar-se a instâncias Linux usando SSH

---

## Pergunta 36

Uma empresa está utilizando Auto Scaling para gerenciar a escalabilidade de sua aplicação, garantindo que novos servidores sejam provisionados automaticamente conforme a demanda aumenta. No entanto, sempre que uma nova instância Windows é iniciada, é necessário executar comandos para configurar serviços essenciais antes que a aplicação esteja operacional. A solução deve ser automatizada para evitar intervenção manual sempre que uma nova instância for criada.

Qual abordagem um Arquiteto de Soluções deve implementar para garantir essa configuração automática?

**Resposta correta:** Configurar o user-data da instância para executar scripts PowerShell automaticamente na inicialização.

**Explicação:** O user-data permite executar scripts automaticamente quando uma instância é provisionada. Em servidores Windows, pode-se inserir comandos PowerShell no user-data para iniciar serviços, instalar pacotes e configurar o ambiente de forma automatizada.

**Explicação geral:** Explicação geral Para garantir que novas instâncias Windows provisionadas pelo Auto Scaling sejam configuradas automaticamente, a melhor abordagem é utilizar user-data. Esse recurso permite incluir scripts PowerShell que são executados no primeiro boot da máquina, garantindo que os serviços sejam ativados corretamente. Essa solução reduz a necessidade de intervenção manual e melhora a eficiência da implantação.

Executando comandos de inicialização com user-data

---

## Pergunta 37

Uma empresa opera uma aplicação TCP em vários continentes e precisa garantir baixa latência e roteamento eficiente para seus usuários distribuídos globalmente. A solução deve otimizar a performance da aplicação e minimizar o tempo de resposta para clientes em diferentes localizações geográficas.

Como um Arquiteto de Soluções pode aprimorar a performance dessa aplicação para atender a todos os usuários de forma eficaz?

**Resposta correta:** Crie um Global Accelerator, configure listeners e endpoint groups em regiões geográficas distintas, e defina regras de roteamento para direcionar o tráfego dos clientes de forma eficiente.

**Explicação:** O AWS Global Accelerator melhora a performance de aplicações TCP distribuídas globalmente ao utilizar a rede backbone da AWS para reduzir a latência e otimizar o tráfego para os endpoints mais próximos.

**Explicação geral:** Para melhorar a performance de uma aplicação TCP distribuída globalmente, o AWS Global Accelerator é a solução mais eficaz. Ele roteia automaticamente os usuários para os endpoints mais próximos, reduzindo latência e aumentando a resiliência. Diferente do CloudFront, que é voltado para distribuição de conteúdo, o Global Accelerator funciona para tráfego de aplicações interativas, garantindo uma experiência mais rápida e estável para os usuários finais.

AWS Global Accelerator - Documentação

---

## Pergunta 38

Uma empresa de tecnologia financeira precisa armazenar dados sensíveis de clientes no Amazon S3, garantindo conformidade com regulamentações de segurança e proteção contra acessos não autorizados. O time de segurança exige que os dados sejam criptografados automaticamente no lado do servidor sem a necessidade de gerenciamento manual de chaves.

Como um Arquiteto de Soluções pode configurar a criptografia no Amazon S3 para atender a esses requisitos?

**Resposta correta:** Configurar a criptografia SSE-S3 no bucket do S3 para que os dados sejam protegidos com chaves gerenciadas automaticamente pelo serviço.

**Explicação:** O SSE-S3 utiliza chaves gerenciadas pelo próprio Amazon S3 para criptografar os dados em repouso com AES-256. Nenhuma configuração adicional de chaves é necessária, garantindo proteção automática dos arquivos armazenados.

**Explicação geral:** Explicação geral Para garantir a proteção dos dados sensíveis armazenados no Amazon S3 sem a necessidade de gerenciamento manual de chaves, a melhor opção é utilizar SSE-S3 . Esse método aplica criptografia automática com chaves gerenciadas pelo próprio serviço, garantindo segurança sem exigir configuração adicional. Alternativamente, o SSE-KMS oferece controle avançado sobre as chaves, mas exige gerenciamento adicional, tornando-o menos adequado para o requisito descrito.

Criptografia no Amazon S3

---

## Pergunta 39

Um Arquiteto de Soluções foi encarregado de projetar a infraestrutura de rede para uma aplicação de três camadas dentro de uma VPC na AWS. O objetivo é garantir que a camada web da aplicação possa se comunicar com usuários externos por meio da internet, permitindo tráfego de entrada e saída sem comprometer a segurança das demais camadas.

Qual procedimento deve ser adotado para permitir essa conexão com a rede global pública por meio do Internet Gateway?

**Resposta correta:** Configurar uma sub-rede pública para permitir que a camada web se conecte ao Internet Gateway.

**Explicação:** Uma sub-rede pública é essencial para hospedar servidores web ou balanceadores de carga, pois permite que instâncias dentro dessa sub-rede acessem a internet diretamente por meio de um Internet Gateway. Para que a comunicação externa funcione corretamente, as instâncias na sub-rede pública devem: Ter um endereço IP público ou um Elastic IP atribuído. Estar associadas a uma tabela de rotas que direcione o tráfego de saída para o Internet Gateway. Ter regras de segurança configuradas nos Security Groups e Network ACLs para permitir o tráfego de entrada e saída conforme necessário. Essa abordagem garante que a camada web da aplicação possa receber requisições de usuários externos e responder de maneira eficiente, sem expor diretamente os serviços internos, como a camada de aplicação e banco de dados.

**Explicação geral:** Para permitir que uma aplicação de três camadas tenha sua camada web acessível pela internet, é necessário configurar uma sub-rede pública dentro da VPC. Essa sub-rede deve estar associada a um Internet Gateway, permitindo que as instâncias nela possam se comunicar diretamente com a internet.

A melhor prática é colocar apenas a camada web na sub-rede pública, mantendo a camada de aplicação e o banco de dados em sub-redes privadas, garantindo maior segurança e isolamento dos dados críticos da aplicação.

Sub-redes públicas e privadas na Amazon VPC

---

## Pergunta 40

Uma empresa está implementando o Amazon API Gateway para gerenciar suas APIs de forma segura e eficiente. O serviço oferece diferentes tipos de endpoints para atender a diversas necessidades de negócio, infraestrutura e desempenho.

Com base nas opções disponíveis no API Gateway, quais dos seguintes tipos de endpoint estão corretamente associados aos seus respectivos casos de uso?

**Respostas corretas:**
- **Endpoint Edge-Optimized, projetado para fornecer baixa latência globalmente, redirecionando solicitações através da rede global da AWS.**
  - *Explicação:* O endpoint Edge-Optimized melhora a latência globalmente, redirecionando chamadas via Amazon CloudFront.
- **Endpoint Regional, adequado para uso dentro de uma única região da AWS, permitindo maior controle de latência e segurança.**
  - *Explicação:* O endpoint Regional é ideal para usuários que precisam operar APIs dentro de uma única região AWS, garantindo maior controle de segurança e desempenho.
- **Endpoint Private, utilizado exclusivamente dentro de uma Amazon VPC, sem acesso público à internet.**
  - *Explicação:* O endpoint Private permite acesso seguro a APIs dentro de uma VPC, sem exposição direta à internet.

**Explicação geral:** O Amazon API Gateway oferece três tipos de endpoints para atender a diferentes necessidades:

Endpoint otimizado para borda : Ideal para clientes distribuídos globalmente, este endpoint direciona as solicitações para o ponto de presença (POP) do CloudFront mais próximo, reduzindo a latência.

docs.aws.amazon.com

Endpoint regional : Destinado a clientes dentro da mesma região da AWS, é adequado para aplicações que requerem baixa latência e onde os clientes estão geograficamente próximos.

docs.aws.amazon.com

Endpoint privado : Permite o acesso às APIs exclusivamente dentro de uma Amazon Virtual Private Cloud (VPC) usando endpoints de interface, garantindo que o tráfego não passe pela internet pública.

docs.aws.amazon.com

---

## Pergunta 41

Uma empresa precisa implantar um site que utilize o banco de dados Aurora para melhorar a performance e garantir alta disponibilidade conforme necessário. No entanto, a equipe quer otimizar os custos no ambiente de teste, garantindo que os recursos sejam escalados dinamicamente com base na demanda.

Qual abordagem um Arquiteto de Soluções deve implementar para otimizar os custos dessa solução?

**Resposta correta:** Configurar o Aurora Serverless para permitir escalabilidade automática do banco de dados conforme a demanda varia.

**Explicação:** O Aurora Serverless permite que o banco de dados escale automaticamente com base na carga de trabalho, reduzindo custos ao eliminar a necessidade de instâncias provisionadas o tempo todo, sendo ideal para ambientes de teste.

**Explicação geral:** Para otimizar custos em um ambiente de teste utilizando o Amazon Aurora, a melhor abordagem é configurar o Aurora Serverless. Esse serviço permite escalabilidade automática do banco de dados, reduzindo custos ao alocar recursos apenas quando necessário. Soluções como Multi-AZ e Read Replicas são mais voltadas para produção, onde a alta disponibilidade e a distribuição de carga são prioridades. O uso de SSD GP2 pode ser útil para performance de armazenamento, mas não impacta diretamente a eficiência de custos do banco de dados como um todo.

Aurora Serverless - Documentação

---

## Pergunta 42

Um Arquiteto de Soluções está encarregado de integrar uma aplicação composta por microsserviços a um banco de dados não relacional.

Qual seria a abordagem mais adequada para conceder permissões aos microsserviços em contêineres no Amazon ECS para acessar os dados no Amazon DynamoDB?

**Resposta correta:** Crie uma função (task roles) do IAM com as permissões necessárias. Em seguida, associe essa função à definição de tarefa ECS

**Explicação:** O uso de task roles do IAM permite conceder permissões granulares para as tarefas ECS, garantindo que os contêineres possam acessar o DynamoDB sem expor credenciais estáticas. Associar a função à definição de tarefa é a abordagem recomendada para garantir segurança e controle de acesso.

**Explicação geral:** Para conceder permissões aos microsserviços em contêineres ECS para acessar o Amazon DynamoDB, a abordagem correta é criar uma função do IAM (IAM task role) com as permissões necessárias e associá-la à definição de tarefa no ECS. Essa configuração garante que cada tarefa herde permissões específicas, sem a necessidade de armazenar credenciais manualmente no código ou nas variáveis de ambiente. O uso de service roles do ECS não é adequado para controle de acesso direto aos recursos AWS pelos contêineres.

Definição de funções IAM no ECS

---

## Pergunta 43

Uma empresa solicitou a um arquiteto de soluções um desenho de arquitetura para hospedar uma aplicação resiliente, tolerante a falhas e econômica.

Quanto ao custo associado à VPC que será utilizada neste projeto, todas as afirmações são verdadeiras, exceto:

**Resposta correta:** Há cobrança pela criação de conexões emparelhadas de VPC.

**Explicação:** O emparelhamento de VPCs não gera cobrança pela criação da conexão em si. No entanto, há custos para a transferência de dados entre VPCs diferentes, especialmente quando estão em regiões distintas.

**Explicação geral:** Explicação geral A Amazon VPC é um serviço que permite isolar redes dentro da AWS sem custos diretos de provisionamento. No entanto, o uso de recursos dentro da VPC pode gerar cobranças adicionais. Serviços como NAT Gateway, VPNs e transferência de dados entre VPCs ou para a internet podem impactar os custos operacionais. O emparelhamento de VPCs, por sua vez, não gera custos para a criação da conexão, mas a movimentação de dados entre VPCs emparelhadas pode ser tarifada. É essencial considerar esses fatores ao planejar uma arquitetura otimizada e econômica.

Preços do Amazon VPC

---

## Pergunta 44

Uma startup de tecnologia está lançando um novo serviço SaaS que precisa escalar automaticamente de acordo com a demanda dos usuários. O serviço será executado em instâncias EC2 distribuídas em várias zonas de disponibilidade dentro de uma única região. Além disso, a empresa deseja fornecer um nome de domínio personalizado para o serviço e garantir alta disponibilidade.

Quai arquitetura de serviços deve ser configurada para garantir escalabilidade, balanceamento de carga e resolução de DNS para o domínio do serviço SaaS?

**Resposta correta:** Configurar um Route 53 para gerenciar o domínio, um ALB para distribuir o tráfego e um Auto Scaling Group para garantir a escalabilidade das instâncias EC2.

**Explicação:** Route 53 gerencia a resolução do domínio, o ALB distribui o tráfego entre instâncias em várias zonas de disponibilidade, e o Auto Scaling Group ajusta dinamicamente a quantidade de instâncias EC2 conforme a demanda.

**Explicação geral:** Para garantir escalabilidade, balanceamento de carga e resolução de DNS para um serviço SaaS rodando em EC2, a melhor abordagem é utilizar Route 53 para gerenciar o nome de domínio e a resolução DNS, um Application Load Balancer (ALB) para distribuir o tráfego entre as instâncias EC2 em múltiplas zonas de disponibilidade, e um Auto Scaling Group para ajustar dinamicamente a quantidade de instâncias conforme a demanda. Essa solução garante alta disponibilidade e resposta eficiente a variações no tráfego.

Rotear tráfego para um loadbalancear do ALB

---

## Pergunta 45

Um arquiteto de soluções foi contratado por uma agência de turismo que está desenvolvendo dois sites, um para publicidade e outro para vendas de pacotes de viagem. Enquanto o primeiro precisa ser estático contendo informações fixas sobre países, gastronomia e cultura, o segundo precisa ser dinâmico e feito em ASP.NET para consultar, reservar e vender pacotes de viagens.

Quais seriam as melhores decisões arquitetônicas ao escolher os serviços para hospedar os dois sites?

**Resposta correta:** Configurar um S3 para hospedar o site estático e um EC2 para hospedar o site dinâmico.

**Explicação:** O S3 é a melhor escolha para hospedar sites estáticos, pois é altamente escalável, econômico e integrado com o CloudFront para entrega global. O EC2 é adequado para hospedar aplicações ASP.NET, pois permite personalização do ambiente de execução e integração com bancos de dados e outros serviços da AWS.

**Explicação geral:** Para garantir eficiência e escalabilidade, a melhor abordagem para hospedar o site estático é utilizar o Amazon S3, que proporciona armazenamento durável, escalabilidade automática e integração com CloudFront para distribuição global. Já o site dinâmico em ASP.NET exige um ambiente configurável e personalizável, tornando o Amazon EC2 a melhor escolha. Com EC2, é possível instalar dependências específicas, configurar o ambiente Windows, integrar com bancos de dados como Amazon RDS e dimensionar os recursos conforme a demanda. Alternativas como Lambda e EC2 para ambos os sites aumentariam a complexidade e os custos sem benefícios adicionais. Assim, a arquitetura correta garante alta disponibilidade, segurança e otimização de custos.

Hospedagem de sites estáticos no S3

---

## Pergunta 46

Uma indústria farmacêutica está desenvolvendo uma aplicação baseada em aprendizado de máquina (machine learning) para acelerar a descoberta de novos medicamentos. A equipe de cientistas de dados precisa de uma infraestrutura computacional que possa lidar com grandes volumes de dados e executar treinamentos de modelos complexos de maneira eficiente. O Arquiteto de Soluções precisa escolher o tipo de instância EC2 mais adequado para essa necessidade.

Qual abordagem um Arquiteto de Soluções deve implementar para atender a esse requisito?

**Resposta correta:** Selecionar instâncias de computação acelerada (GPU) para acelerar o treinamento de modelos de machine learning, reduzindo o tempo necessário para processar grandes conjuntos de dados.

**Explicação:** Instâncias EC2 otimizadas para computação acelerada, como as da família P4, G5 ou Inf1, utilizam GPUs ou aceleradores de IA para processar cargas de trabalho de machine learning de maneira mais eficiente, reduzindo significativamente o tempo de treinamento dos modelos.

**Explicação geral:** Para garantir um treinamento eficiente de modelos de machine learning, um Arquiteto de Soluções deve selecionar instâncias EC2 de computação acelerada, como P4, G5 ou Inf1, que possuem GPUs ou aceleradores especializados para melhorar a performance de processamento paralelo. Esse tipo de instância reduz significativamente o tempo necessário para treinar modelos complexos, sendo a escolha ideal para cargas de trabalho de aprendizado profundo e descoberta de medicamentos.

Tipos de instâncias do Amazon EC2

---

## Pergunta 47

O DynamoDB é um serviço de banco de dados NoSQL que opera com unidades de capacidade de gravação (WCU) e unidades de capacidade de leitura (RCU) para calcular o seu consumo.

Quantas unidades de capacidade de gravação e leitura serão necessárias, respectivamente, para gravar e ler um item de 20KB em um sistema projetado por um Arquiteto de Soluções?

**Resposta correta:** 20 WCUs e 5 RCUs

**Explicação:** A gravação de 20 KB exige 20 WCUs, pois cada unidade de capacidade de gravação suporta 1 KB/s. A leitura de 20 KB com consistência eventual (4 KB por RCU) exige 5 RCUs (20 KB ÷ 4 KB = 5). Se a leitura fosse fortemente consistente, seriam necessários 10 RCUs.

**Explicação geral:** O Amazon DynamoDB é um serviço de banco de dados NoSQL gerenciado, projetado para oferecer alta disponibilidade e escalabilidade automática. Ele armazena dados em formato de chave-valor e documentos, sendo amplamente utilizado para aplicações de baixa latência. O desempenho do DynamoDB é baseado em Unidades de Capacidade de Leitura (RCU) e Unidades de Capacidade de Gravação (WCU), que determinam o custo operacional. Uma WCU permite gravar 1 KB por segundo de dados com forte consistência, enquanto uma RCU permite ler 4 KB por segundo com consistência eventual (ou 2 KB com forte consistência). O correto dimensionamento dessas unidades é essencial para um Arquiteto de Soluções, garantindo que a aplicação atenda às suas necessidades de desempenho e custo.

No DynamoDB, um item equivale a um registro em uma tabela e pode ter, no máximo, 400 KB.

O serviço suporta três tipos de leitura:

Eventualmente consistente (padrão) → Cada 1 RCU pode processar até 4 KB.

Fortemente consistente → Cada 1 RCU pode processar até 2 KB.

Transacional → Cada 1 RCU pode processar até 0,5 KB ( ou 512 bytes ).

ReadWriteCapacity

---

## Pergunta 48

Um Arquiteto de Soluções planeja utilizar grupos de posicionamento Spread para garantir a máxima resiliência das instâncias EC2 em uma aplicação P2P.

Considerando que a região em questão possui 3 Zonas de Disponibilidade (AZs), qual das opções abaixo representa corretamente o número máximo de instâncias que podem ser implementadas dentro deste grupo de posicionamento?

**Resposta correta:** 21 instâncias, garantindo que cada AZ receba exatamente 7 instâncias para obter a máxima resiliência.

**Explicação:** Os grupos de posicionamento Spread permitem até 7 instâncias EC2 por AZ para evitar que várias instâncias compartilhem o mesmo hardware físico. Como a região possui 3 AZs, o número máximo permitido para o grupo de posicionamento será 7 instâncias × 3 AZs = 21 instâncias. Essa distribuição balanceada reduz o risco de indisponibilidade total, garantindo que nenhuma falha de hardware afete mais do que 1/3 das instâncias.

**Explicação geral:** Os grupos de posicionamento Spread são projetados para garantir alta disponibilidade e resiliência ao distribuir instâncias em servidores físicos distintos. No entanto, há um limite de 7 instâncias por Zona de Disponibilidade para evitar a sobrecarga de infraestrutura.

Como a região possui 3 Zonas de Disponibilidade (AZs), a configuração ideal para maximizar a resiliência e distribuir uniformemente a carga é implementar 7 instâncias em cada AZ, totalizando 21 instâncias dentro do grupo de posicionamento.

Para arquiteturas que exigem mais de 21 instâncias, uma alternativa seria utilizar múltiplos grupos de posicionamento ou combinar grupos Spread e Cluster, dependendo do caso de uso.

Para mais informações, consulte a documentação oficial: Amazon EC2 Placement Groups

---

## Pergunta 49

Uma startup necessita realizar um backup do RDS com um período de retenção superior a 1 ano.

Qual é a orientação apropriada para esse tipo de backup?

**Resposta correta:** Realizar a cópia manual da snapshot de backup para mantê-la por mais de 1 ano.

**Explicação:** Os backups automáticos do Amazon RDS têm um período máximo de retenção de 35 dias. Para armazenar backups por mais tempo, a solução recomendada é criar uma snapshot manual e copiá-la. As snapshots manuais não expiram automaticamente e podem ser mantidas indefinidamente, garantindo retenção a longo prazo. Além disso, é possível copiar essas snapshots para o Amazon S3 Glacier para reduzir custos de armazenamento.

**Explicação geral:** Ao optar por snapshots manuais para retenção prolongada no Amazon RDS, a empresa garante maior controle sobre o ciclo de vida dos backups, permitindo armazená-los pelo tempo necessário. Esse método é amplamente utilizado para atender requisitos de conformidade regulatória, garantindo que os dados históricos possam ser acessados conforme necessário.

Outra vantagem das snapshots manuais é a possibilidade de compartilhamento entre contas da AWS e cópias para diferentes regiões, o que é útil para recuperação de desastres e redundância geográfica.

Para reduzir custos, essas snapshots podem ser movidas para o Amazon S3 Glacier, garantindo armazenamento de longo prazo a um preço reduzido, sem comprometer a disponibilidade para restauração quando necessário.

Essa estratégia é essencial para empresas que precisam manter backups por anos devido a exigências regulatórias ou políticas internas de retenção de dados. Amazon RDS Backup Retention

---

## Pergunta 50

Uma empresa de tecnologia está desenvolvendo um novo serviço de processamento de imagens em larga escala. A aplicação precisa ser altamente escalável, minimizar a sobrecarga operacional e permitir balanceamento eficiente de tráfego entre os contêineres. Além disso, a empresa quer evitar a necessidade de gerenciar servidores e clusters do Amazon EC2, priorizando uma abordagem serverless para contêineres.

Como um Arquiteto de Soluções pode configurar essa aplicação para atender a essas necessidades?

**Resposta correta:** Configurar um cluster Amazon ECS com Fargate, definir uma tarefa especificando CPU e memória, e integrar com um Application Load Balancer para gerenciar o tráfego.

**Explicação:** O AWS Fargate permite executar contêineres sem gerenciar servidores, enquanto o ECS gerencia a orquestração das tarefas. O Application Load Balancer direciona requisições HTTP/HTTPS para os contêineres de forma escalável e eficiente.

**Explicação geral:** Para implementar essa solução de maneira eficiente, um Arquiteto de Soluções deve configurar um cluster ECS com Fargate, definir tarefas especificando CPU e memória, e integrar um Application Load Balancer para rotear requisições HTTP/HTTPS. Essa abordagem elimina a necessidade de gerenciar servidores, melhora a escalabilidade e mantém a flexibilidade para processamentos intensivos em contêineres sem sobrecarga operacional.

AWS Fargate - Documentação

---

## Pergunta 51

Uma empresa implementou diversas soluções desacopladas na AWS. O time de continuidade de negócio procurou um arquiteto de soluções, pois está preocupado com falhas em serviços de negócio e peças da AWS que possam impactar a operação.

Qual é a melhor solução para monitorar de forma escalável esse tipo de cenário para auxiliar em automações de recuperação dos serviços ou na tomada de decisão?

**Resposta correta:** Implementar o CloudWatch para monitorar os serviços e o EventBridge para recepcionar e trafegar as mensagens de serviços com desvios no monitoramento.

**Explicação:** O CloudWatch permite a coleta e monitoramento de métricas e logs dos serviços AWS, enquanto o EventBridge possibilita a orquestração de eventos baseados em regras para automatizar respostas a falhas, como acionar lambdas ou notificações para equipes responsáveis.

**Explicação geral:** Para garantir uma abordagem escalável e eficiente de monitoramento e resposta a falhas, a melhor combinação é utilizar o Amazon CloudWatch para coletar métricas, logs e alarmes, e o Amazon EventBridge para rotear eventos e acionar automações. O CloudWatch permite a configuração de alarmes para identificar anomalias operacionais, enquanto o EventBridge pode receber esses eventos e, com base em regras predefinidas, acionar respostas como chamadas a funções Lambda, notificações via SNS ou até mesmo iniciar processos de recuperação automática. O uso do SQS é mais apropriado para filas assíncronas, enquanto o AWS Inspector tem um foco mais direcionado à segurança e conformidade, tornando-os menos eficientes nesse contexto específico.

Monitoramento com Amazon CloudWatch

---

## Pergunta 52

Uma empresa está projetando a infraestrutura de uma aplicação de alto desempenho que exige balanceamento de carga eficiente na camada de transporte (camada 4), operando com os protocolos TCP, UDP e TLS. O objetivo é garantir baixa latência, escalabilidade automática e suporte a milhões de conexões simultâneas.

Como um Arquiteto de Soluções pode implementar e habilitar um Network Load Balancer (NLB) na AWS?

**Resposta correta:** Criar um Network Load Balancer no console da AWS, definir listeners para TCP/UDP, configurar targets e associar a um VPC.

**Explicação:** O processo de configuração envolve acessar o console da AWS, criar um NLB, definir os listeners para os protocolos desejados (TCP, UDP, TLS), adicionar os target groups para distribuição de tráfego e associar o NLB à VPC correta.

**Explicação geral:** Para implementar e habilitar um Network Load Balancer (NLB) na AWS, o arquiteto deve acessar o console da AWS ou utilizar AWS CLI/IaC (CloudFormation/Terraform) para criar o balanceador. O processo inclui definir listeners para os protocolos necessários (TCP, UDP, TLS), associar a uma VPC e configurar grupos de destino (target groups) para distribuir o tráfego entre as instâncias ou serviços backend. O NLB é altamente escalável e projetado para lidar com tráfego massivo com baixa latência. Diferente do ALB, que opera na camada 7, o NLB não suporta regras avançadas de roteamento de aplicação.

Configuração do Network Load Balancer

---

## Pergunta 53

Um Arquiteto de Soluções está projetando a infraestrutura de rede de uma VPC para suportar aplicações distribuídas de alto desempenho. A arquitetura contará com instâncias EC2 para processamento de dados e um cluster de bancos de dados Amazon RDS Aurora para armazenamento.

A rede será composta por quinze sub-redes distribuídas em cinco Zonas de Disponibilidade (AZs), garantindo alta disponibilidade e resiliência. Cada AZ conterá uma sub-rede pública para serviços expostos à internet, uma sub-rede privada para aplicações internas e uma sub-rede dedicada para o cluster Aurora. Apenas as instâncias EC2 nas sub-redes privadas devem ter acesso ao banco de dados, enquanto as instâncias nas sub-redes públicas não podem se conectar diretamente ao RDS Aurora.

Qual abordagem deve ser adotada nesta solução?

**Resposta correta:** Criar um grupo de segurança que permita o tráfego de entrada do grupo de segurança que é atribuído a instâncias nas sub-redes privadas. Anexar o grupo de segurança às instâncias de banco de dados.

**Explicação:** O controle de tráfego dentro de uma VPC distribuída em múltiplas Zonas de Disponibilidade deve ser gerenciado corretamente para garantir segurança e desempenho. No AWS, a maneira mais eficaz de restringir acessos entre instâncias e bancos de dados é através da configuração de grupos de segurança. Os grupos de segurança funcionam como firewalls no nível da instância e controlam quais recursos podem se comunicar entre si, sem a necessidade de modificar tabelas de rotas ou criar conexões adicionais. Ao associar um grupo de segurança específico ao cluster Aurora, e configurá-lo para permitir conexões apenas das instâncias EC2 nas sub-redes privadas, é possível garantir que o banco de dados permaneça isolado das sub-redes públicas, impedindo acessos não autorizados e reduzindo a superfície de ataque.

**Explicação geral:** Ao associar um grupo de segurança ao cluster Aurora e configurá-lo para aceitar conexões apenas do grupo de segurança das instâncias EC2 nas sub-redes privadas, é possível garantir que:

O tráfego entre instâncias EC2 privadas e o banco de dados seja seguro e controlado.

Nenhuma instância pública possa acessar o banco diretamente, reduzindo riscos de exposição acidental.

A configuração seja dinâmica, permitindo que novas instâncias na sub-rede privada acessem o banco sem necessidade de reconfiguração manual.

A arquitetura seja escalável, pois conforme o banco cresce e novas réplicas Aurora são adicionadas, as regras do grupo de segurança permanecem aplicáveis automaticamente.

Além disso, essa abordagem não depende de tabelas de rotas ou emparelhamento de VPCs, simplificando a manutenção e reduzindo riscos operacionais.

Para garantir maior segurança, é recomendado ativar a criptografia do banco de dados via AWS Key Management Service (KMS) e configurar AWS Identity and Access Management (IAM) para restringir permissões administrativas no RDS Aurora.

Para mais informações, consulte a documentação oficial da AWS em português: Configuração de Grupos de Segurança no Amazon RDS Amazon Aurora - Práticas Recomendadas

---

## Pergunta 54

Uma empresa de e-commerce utiliza amplamente o Amazon DynamoDB para armazenar e gerenciar um grande volume de dados. O banco de dados recebe consultas frequentes que retornam resultados semelhantes, impactando desempenho e custo devido à repetição das mesmas operações de leitura.

Como um Arquiteto de Soluções pode otimizar a performance e reduzir custos nessas consultas?

**Resposta correta:** Habilitando o DynamoDB DAX e criando índices secundários globais (GSI).

**Explicação:** O Amazon DynamoDB Accelerator (DAX) melhora significativamente a performance ao fornecer um cache de leitura em memória, reduzindo a latência de milissegundos para microssegundos. Isso é especialmente útil para consultas frequentes e repetitivas, pois evita leituras diretas do banco de dados e reduz custos associados ao consumo de Read Capacity Units (RCUs). Além disso, a criação de Índices Secundários Globais (GSI - Global Secondary Indexes) permite otimizar consultas flexíveis sem a necessidade de escanear toda a tabela, melhorando a eficiência da leitura e reduzindo a carga no banco de dados principal.

**Explicação geral:** Para otimizar a performance e reduzir custos em consultas frequentes no DynamoDB, a melhor estratégia combina cache e indexação eficiente:

DynamoDB DAX: Fornece um cache em memória para acelerar leituras e reduzir custos com RCUs.

Índices Secundários Globais (GSI): Permitem consultas mais eficientes em diferentes atributos, sem a necessidade de escanear toda a tabela.

Essa abordagem melhora a experiência do usuário, reduz latência e otimiza custos, tornando-se ideal para plataformas de e-commerce, jogos online e aplicações de grande escala.

DynamoDB Accelerator (DAX) Índices Secundários Globais no DynamoDB

---

## Pergunta 55

Uma Fintech precisa realizar a migração de um grande volume de arquivos de dados do seu ambiente on-premises para a AWS. Para garantir uma transferência eficiente e segura, a empresa precisa configurar um agente local para se comunicar com a AWS e integrar o serviço ao seu ambiente de armazenamento.

Qual procedimento um Arquiteto de Soluções deve recomendar para essa implementação?

**Resposta correta:** Implantar um agente DataSync em uma VM no ambiente on-premises, configurar a origem como um servidor NFS ou SMB e definir o destino no AWS S3, EFS ou FSx.

**Explicação:** Para utilizar o AWS DataSync na migração de arquivos, primeiro é necessário implantar um agente DataSync em uma Máquina Virtual (VM) dentro do ambiente on-premises, permitindo que a comunicação com a AWS seja estabelecida. Em seguida, a configuração da origem deve ser realizada, garantindo que o agente acesse corretamente o servidor de arquivos NFS ou SMB. Por fim, a definição do destino dentro da AWS é essencial para armazenar os arquivos em Amazon S3, Amazon EFS ou Amazon FSx, dependendo da necessidade de armazenamento persistente ou compartilhado. Essa abordagem garante segurança, eficiência e escalabilidade na migração de dados, permitindo transferências automatizadas, agendadas e otimizadas para reduzir custos e tempo de inatividade.

**Explicação geral:** O AWS DataSync é um serviço gerenciado que simplifica e automatiza a movimentação de arquivos entre ambientes on-premises e a AWS. Ele suporta protocolos padrão de armazenamento como NFS e SMB, permitindo migração contínua e eficiente sem necessidade de reconfiguração manual. Além disso, o serviço oferece compressão e transferência paralela, otimizando o uso da largura de banda e reduzindo o tempo necessário para a migração. Com segurança integrada, todas as transferências são criptografadas, garantindo proteção dos dados durante o trajeto. O DataSync também se destaca por sua integração com Amazon S3, EFS e FSx, tornando-se a solução ideal para migrar grandes volumes de dados com baixo impacto operacional. AWS DataSync - O que é e como funciona

---

## Pergunta 56

Uma empresa de cosméticos com representantes de vendas globais enfrenta lentidão no carregamento de catálogos de produtos armazenados em buckets do Amazon S3 na região de São Paulo. As URLs diretas dos objetos estão apresentando alta latência em alguns países.

Qual abordagem de implementação um Arquiteto de Soluções pode adotar para otimizar o carregamento desses catálogos globalmente?

**Resposta correta:** Ativar o S3 Transfer Acceleration e redirecionar os uploads e downloads através dos endpoints acelerados.

**Explicação:** O S3 Transfer Acceleration melhora a velocidade de upload e download de objetos em um bucket S3 ao utilizar pontos de presença da AWS espalhados globalmente para otimizar o tráfego de rede e reduzir a latência.

**Explicação geral:** Para melhorar o desempenho global de carregamento de arquivos armazenados no Amazon S3, um Arquiteto de Soluções pode ativar o S3 Transfer Acceleration. Esse recurso utiliza a infraestrutura da AWS para otimizar a rota de tráfego entre os usuários finais e o bucket, reduzindo a latência. Se o objetivo for melhorar o tempo de carregamento ao reutilizar arquivos frequentemente acessados, o Amazon CloudFront pode ser utilizado para caching e distribuição geográfica eficiente. O uso do ACM e do Multi Part Upload pode ter benefícios em outros aspectos, mas não resolvem diretamente a questão da latência no acesso aos catálogos.

S3 Transfer Acceleration

---

## Pergunta 57

Uma empresa possui uma distribuição do CloudFront e o Arquiteto de Soluções reconheceu a necessidade de implementar funções sem servidor entre as solicitações dos usuários e o serviço, bem como entre o serviço e o S3, para lidar com cenários específicos da aplicação.

O que pode-se afirmar sobre o uso do Lambda@Edge indicado para uso neste processo?

(selecione 3 alternativas)

**Respostas corretas:**
- **Timeout 30 segundos entre Cloud Front e origem**
  - *Explicação:* Quando o Lambda@Edge é executado entre o CloudFront e a origem (como S3 ou um servidor backend), o tempo limite de execução é maior, chegando a 30 segundos, permitindo maior flexibilidade para manipulação de requisições.
- **Timeout 5 segundos entre usuário e Cloud Front**
  - *Explicação:* O Lambda@Edge tem um tempo limite de execução de 5 segundos quando a função é invocada entre o usuário e o CloudFront, garantindo uma resposta rápida para processar requisições na borda.
- **Menos opções de linguagens de programação em comparação ao Lambda normal**
  - *Explicação:* O Lambda@Edge possui suporte limitado a linguagens em comparação ao AWS Lambda normal. Atualmente, suporta Node.js e Python, enquanto o Lambda padrão oferece suporte adicional a Java, Go e outras linguagens.

**Explicação geral:** O Lambda@Edge é uma extensão do AWS Lambda que permite executar código em locais distribuídos da AWS, reduzindo a latência e permitindo a personalização de respostas no CloudFront. Ele possui restrições de tempo de execução diferentes dependendo da posição em que é invocado (5 segundos na borda e 30 segundos na origem) e oferece suporte a menos linguagens do que o AWS Lambda tradicional. Sua execução ocorre na infraestrutura do CloudFront, sem necessidade de configuração em uma VPC.

Lambda@Edge - Documentação

---

## Pergunta 58

Uma startup do setor jurídico, especializada no gerenciamento de contratos e minutas armazenados no Amazon S3, está passando por um crescimento acelerado. Com o aumento da base de clientes, a área de Compliance demonstrou preocupação com a segurança dos dados armazenados, temendo acessos indevidos por administradores de infraestrutura e desenvolvedores. O Arquiteto de Soluções precisa implementar uma solução para garantir que nem mesmo usuários privilegiados possam acessar ou visualizar os dados.

Qual mecanismo deve ser configurado para garantir essa proteção?

**Resposta correta:** Habilitar a criptografia do S3 com SSE-KMS para controlar e auditar acessos via AWS Key Management Service (KMS).

**Explicação:** A criptografia SSE-KMS (Server-Side Encryption com AWS KMS) permite criptografar objetos armazenados no S3 utilizando chaves gerenciadas pelo AWS Key Management Service (KMS). Esse método oferece controle granular de acesso, pois permite definir permissões no KMS para restringir quem pode descriptografar os dados. Dessa forma, mesmo que um administrador de infraestrutura ou desenvolvedor tenha permissão para listar os objetos no S3, ele não conseguirá visualizar os dados, pois a descriptografia exige permissões específicas no KMS, que podem ser controladas e auditadas por meio do AWS CloudTrail. Além disso, o SSE-KMS permite rotação automática de chaves, melhora a segurança e conformidade regulatória e facilita a implementação de regras de controle de acesso mais rigorosas em organizações sujeitas a políticas de proteção de dados sensíveis.

**Explicação geral:** A criptografia SSE-KMS no Amazon S3 é a melhor solução para proteger dados sensíveis armazenados na nuvem, garantindo controle de acesso restrito, auditoria detalhada e conformidade com regulamentações de segurança.

Os objetos são criptografados automaticamente ao serem armazenados no S3.

O AWS Key Management Service (KMS) controla quem pode descriptografar os dados, impedindo acessos indevidos.

As permissões são gerenciadas via IAM, permitindo criar regras personalizadas para diferentes perfis de usuários.

O AWS CloudTrail registra todas as operações de acesso e descriptografia, garantindo auditoria completa.

Essa abordagem é fundamental para empresas que lidam com informações sensíveis, como startups jurídicas, fintechs e organizações reguladas que precisam garantir a confidencialidade de documentos armazenados na AWS.

Cifragem do lado do servidor (SSE) no Amazon S3 Controle de Acesso e Auditoria com AWS KMS

---

## Pergunta 59

Um sistema enfrenta desafios relacionados a gargalos nos bancos de dados RDS devido a acúmulos significativos de registros em tabelas do MySQL.

Quais medidas podem ser adotadas para aprimorar a arquitetura dessa solução?

(selecione 3 alternativas)

**Respostas corretas:**
- **Utilizar o CloudWatch**
  - *Explicação:* O Amazon CloudWatch pode ser configurado para coletar e armazenar logs do sistema e da aplicação, além de fornecer métricas detalhadas sobre o desempenho do RDS, permitindo ajustes proativos na infraestrutura.
- **Utilizar o SQS para enfileirar as logs**
  - *Explicação:* O Amazon SQS (Simple Queue Service) permite desacoplar a gravação dos logs no banco de dados, armazenando-os temporariamente em filas e processando-os de maneira assíncrona. Isso evita sobrecarga instantânea no MySQL e melhora a escalabilidade da aplicação.
- **Gravar as logs no DynamoDB**
  - *Explicação:* O Amazon DynamoDB é uma excelente alternativa para armazenar logs que não exigem transações complexas ou relacionamentos estruturados. Como é um banco NoSQL altamente escalável, ele permite inserções rápidas e recuperação eficiente de dados, reduzindo a necessidade de manter logs volumosos no RDS.

**Explicação geral:** Para resolver gargalos no MySQL do RDS, é necessário reduzir a carga da base de dados e otimizar o armazenamento de logs. A melhor estratégia envolve desacoplar o processamento de logs, armazená-los em um banco NoSQL mais eficiente para esse fim e monitorar métricas para ajustes proativos.

DynamoDB é recomendado para armazenamento escalável de logs, reduzindo a carga no RDS.

SQS permite processamento assíncrono, evitando que muitas operações sejam gravadas diretamente no banco ao mesmo tempo.

CloudWatch fornece monitoramento detalhado do sistema, permitindo ajustes na arquitetura conforme necessário.

Essas soluções garantem melhor performance e escalabilidade, evitando gargalos no MySQL e mantendo a aplicação responsiva mesmo com alto volume de operações.

Melhores práticas para otimizar o Amazon RDS MySQL Introdução ao Amazon DynamoDB Uso do Amazon SQS para filas de mensagens

---

## Pergunta 60

Um arquiteto de soluções foi contatado para investigar por que os usuários de uma aplicação estão perdendo suas sessões e sendo obrigados a fazer login novamente após um período de inatividade e hibernação do sistema. A aplicação está configurada para armazenar as sessões em cache temporário.

Qual é uma explicação lógica para esse cenário?

**Resposta correta:** O cache de sessão está sendo armazenado no armazenamento de instâncias.

**Explicação:** O armazenamento de instâncias (Instance Store) da AWS é efêmero, ou seja, os dados armazenados nele são perdidos quando a instância é interrompida, hibernada ou encerrada. Se a sessão dos usuários estiver sendo armazenada nesse local, a perda das sessões é inevitável.

**Explicação geral:** Explicação geral Se uma aplicação armazena sessões temporárias no armazenamento de instâncias (Instance Store), as sessões dos usuários serão perdidas sempre que a instância for interrompida, hibernada ou reiniciada. Para evitar esse problema, o arquiteto de soluções pode migrar o armazenamento de sessões para um serviço persistente, como Amazon DynamoDB ou Amazon ElastiCache for Redis configurado corretamente para retenção de dados.

Armazenamento efêmero no Amazon EC2

---

## Pergunta 61

Uma consultoria de Tecnologia oferece serviços para várias empresas globalmente, implementando aplicativos de CRM em suas redes virtuais privadas.

O que deve ser feito para replicar e implantar infraestruturas de forma automatizada, incluindo a configuração de serviços como VPCs, ELBs, EC2s, RDSs, entre outros?

**Resposta correta:** Criar um arquivo de template YAML ou JSON, armazenar o template em um repositório versionado como AWS CodeCommit ou GitHub, acessar o console do AWS CloudFormation, importar o template do repositório e iniciar o stack para provisionar a infraestrutura definida.

**Explicação:** O AWS CloudFormation é a solução ideal para automação da infraestrutura, pois permite definir recursos da AWS em um template YAML ou JSON e provisioná-los de forma repetível e escalável.

**Explicação geral:** Para automatizar a replicação e implantação da infraestrutura, a melhor solução é o AWS CloudFormation, pois ele permite definir e gerenciar recursos da AWS como código. Isso possibilita que empresas repliquem sua arquitetura globalmente de forma segura, escalável e sem erros manuais.

O processo ideal envolve:

Criar um template YAML ou JSON definindo a infraestrutura desejada.

Armazenar o template em um repositório versionado como AWS CodeCommit ou GitHub.

Executar a stack no AWS CloudFormation para provisionar os recursos automaticamente.

Essa abordagem reduz custos operacionais, aumenta a eficiência e garante consistência na infraestrutura global.

AWS CloudFormation – Automação de Infraestrutura

---

## Pergunta 62

O CIO de uma empresa está buscando oportunidades de redução de custos na infraestrutura existente. O Arquiteto de Soluções realizou uma análise detalhada e identificou diferentes padrões de uso em três tipos de carga de trabalho:

Uma aplicação crítica com demanda estável e previsível para os próximos três anos, atualmente rodando sob demanda.

Um conjunto de workloads altamente voláteis, como processamento de Big Data e renderização de vídeos, onde a interrupção ocasional não é um problema.

Uma aplicação de missão crítica que exige isolamento e execução dedicada devido a requisitos de conformidade e segurança.

Qual estratégia de compra pode ser adotada para trazer economia e atender às diferentes necessidades identificadas?

**Resposta correta:** Utilizar uma abordagem híbrida com Instâncias Spot para workloads voláteis, Instâncias Reservadas para cargas previsíveis e Hosts Dedicados para aplicações que exigem conformidade.

**Explicação:** Essa abordagem distribui corretamente os custos e atende às diferentes necessidades. Instâncias Spot permitem economia significativa para workloads voláteis, Instâncias Reservadas garantem previsibilidade para cargas estáveis e Hosts Dedicados são necessários para atender requisitos de conformidade e segurança sem comprometer desempenho.

**Explicação geral:** Explicação geral A melhor abordagem para otimizar custos e atender a diferentes necessidades é a combinação estratégica de diferentes tipos de instâncias. Instâncias Spot são ideais para cargas de trabalho voláteis que toleram interrupções, reduzindo custos significativamente. Instâncias Reservadas garantem previsibilidade e economia para workloads estáveis e previsíveis ao longo de três anos. Hosts Dedicados são necessários para garantir conformidade e segurança em aplicações de missão crítica. Essa solução equilibra custo e desempenho sem comprometer a eficiência operacional.

Modelos de Compra de Instâncias EC2

---

## Pergunta 63

Uma startup pretende desenvolver um site altamente interativo, acessado por milhares de usuários, gerando um grande volume de eventos em tempo real a partir de suas interações.

Esses dados precisarão ser processados imediatamente, possibilitando a geração de insights acionáveis para personalização da experiência do usuário, detecção de padrões de comportamento e monitoramento contínuo.

Qual solução o Arquiteto de Soluções deve adotar para capturar, processar e armazenar esses dados de forma escalável e eficiente?

**Resposta correta:** Implementar o Kinesis Data Streams para ingestão, processar os dados com Lambda e armazená-los no DynamoDB, além de usar o Kinesis Data Firehose para persistência no S3.

**Explicação:** O Kinesis Data Streams (KDS) captura e transmite eventos em tempo real com baixa latência, permitindo que o AWS Lambda processe os dados assim que são recebidos, aplicando filtragem, agregação e enriquecimento antes de armazená-los no Amazon DynamoDB, garantindo consultas rápidas e escaláveis para personalização dinâmica da aplicação. O Kinesis Data Firehose complementa a solução enviando uma cópia dos dados para o Amazon S3, onde poderão ser analisados posteriormente com Amazon Athena e Amazon QuickSight para identificar tendências e gerar relatórios estratégicos.

**Explicação geral:** Para capturar, processar e armazenar eventos em tempo real, a melhor solução é o Kinesis Data Streams (KDS) integrado com AWS Lambda e DynamoDB. O KDS permite ingestão de milhões de eventos por segundo, garantindo baixa latência e escalabilidade automática. O Lambda processa os eventos imediatamente, aplicando transformações, filtragem e agregação, e os dados são armazenados no DynamoDB, possibilitando consultas rápidas e personalização dinâmica do site. O Kinesis Data Firehose complementa a arquitetura ao enviar os eventos para o Amazon S3, permitindo análises históricas e relatórios com Athena e QuickSight. Essa abordagem combina respostas instantâneas e armazenamento duradouro, garantindo flexibilidade e eficiência para a startup.

Amazon Kinesis Data Streams

---

## Pergunta 64

Uma empresa mantém arquivos de políticas armazenados em buckets do Amazon S3. Uma nova diretriz de governança exige que, sempre que uma nova política for adicionada ao bucket, um e-mail seja enviado automaticamente para todos os colaboradores da empresa.

Qual procedimento um Arquiteto de Soluções deve recomendar para atender a essa exigência?

**Resposta correta:** Ativar a notificação de eventos do S3, configurar as propriedades de eventos do bucket e definir regras de notificação para enviar eventos para serviços como SNS, SQS ou Lambda.

**Explicação:** O Amazon S3 suporta notificações de eventos, permitindo que ações automáticas sejam disparadas quando ocorrem eventos específicos, como a criação de novos arquivos no bucket. Para atender à exigência de envio de e-mails, é necessário configurar a notificação de eventos no bucket, direcionando os eventos para o Amazon SNS (Simple Notification Service), que pode então ser usado para enviar e-mails para os colaboradores. Alternativamente, o evento pode ser enviado para um AWS Lambda, que processaria a notificação e acionaria o Amazon SES (Simple Email Service) para envio do e-mail.

**Explicação geral:** O Amazon S3 Event Notifications permite que ações automáticas sejam executadas com base em eventos do bucket, como a inserção, modificação ou exclusão de arquivos. Para implementar o envio de e-mails sempre que uma nova política for adicionada ao bucket, o melhor fluxo é:

Ativar as notificações de eventos do S3 no bucket onde as políticas são armazenadas.

Definir um destino para os eventos, como Amazon SNS, SQS ou Lambda.

Configurar o Amazon SNS para enviar notificações por e-mail diretamente para os colaboradores, ou utilizar um AWS Lambda para processar o evento e chamar o Amazon SES, caso seja necessário um e-mail personalizado.

Essa abordagem garante automação, escalabilidade e eficiência no envio de notificações, sem necessidade de monitoramento manual.

Notificações de Eventos no Amazon S3

---

## Pergunta 65

O time de desenvolvimento de uma empresa precisa executar comandos e chamar APIs da AWS através da linha de comando (CLI). A autenticação deve garantir segurança e permitir automação eficiente dos processos sem comprometer credenciais sensíveis.

Qual a forma de autenticação mais adequada nesse cenário?

**Resposta correta:** Utilizar chaves de acesso (access keys) associadas a um usuário IAM para autenticação na AWS CLI.

**Explicação:** As chaves de acesso (access keys) permitem autenticação segura na AWS CLI e possibilitam integração com scripts e automação. No entanto, seu uso deve ser gerenciado com boas práticas, como a rotação periódica e o armazenamento seguro.

**Explicação geral:** Para autenticar de maneira eficiente na AWS CLI, a melhor opção é utilizar chaves de acesso (access keys) associadas a usuários IAM ou, preferencialmente, utilizar perfis IAM configurados com credenciais temporárias para maior segurança. O uso de IAM Roles com AWS STS também pode ser uma alternativa para minimizar riscos ao evitar credenciais longas. Boas práticas incluem armazenar as chaves de forma segura, utilizar MFA para acesso ao Console e monitorar o uso das credenciais para evitar acessos indevidos.

Autenticação na AWS CLI

---
