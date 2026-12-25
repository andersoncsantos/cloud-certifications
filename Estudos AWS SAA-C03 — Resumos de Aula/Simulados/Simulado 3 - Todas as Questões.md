# Solutions Architect Associate (SAA-C03) - 3 - Resultados

> **Resumo:** Tentativa 1 Todos os domínios Todos os domínios · 65 todos · 0 correto · 1 incorreto · 64 ignorado

## Pergunta 1

Uma organização emprega o CloudFormation para reproduzir infraestruturas em diversas Regiões globais para vários clientes.

Qual procedimento deve ser realizado para personalizar o nome da Região e outros parâmetros de configuração em cada implementação?

**Resposta correta:** Edite o arquivo de Modelo (Template). Declare os parâmetros na seção "Parameters". Faça referência a eles nos recursos.

**Explicação geral:** Corretas

Tais informações e recursos devem ser definidos nos Templates. Através do CloudFormation é possível definir e utilizar templates, que constroem pilhas, que provisionam os recursos físicos. Para personalizar o nome da Região e outros parâmetros no CloudFormation, edite o arquivo de modelo declarativo, declare os parâmetros na seção "Parameters" e faça referência a eles nos recursos. Durante a implantação, forneça valores específicos para esses parâmetros, permitindo flexibilidade e reuso em diferentes ambientes e Regiões.

https://docs.aws.amazon.com/pt_br/AWSCloudFormation/latest/UserGuide/cfn-whatis-concepts.html

Incorretas

As pilhas representam os agrupamentos de serviços alocados a partir do template.

As tabelas de rotas são utilizadas para controlar o fluxo de dados entre os recursos de uma VCP.

Os Modelos de execução são utilizados para definir as configurações de instâncias EC2 nos processos de lançamento e escalonamento.

---

## Pergunta 2

O comércio eletrônico de uma grande varejista tem enfrentado uma significativa perda de vendas recentemente devido à indisponibilidade de produtos. A logística de compra, venda e estoque não tem utilizado dados históricos para prevenir essa situação.

De que forma um Arquiteto de Soluções pode oferecer suporte nessa situação?

**Resposta correta:** Com o uso das previsões feitas com base em séries temporais pelo Amazon Forecast

**Explicação geral:** Correta

O Amazon Forecast é um serviço de previsão de série temporal baseado em machine learning (ML) e desenvolvido para análise de métricas de negócios, prevê necessidades de inventário em lojas individuais combinando vendas históricas e dados de demanda com tráfego na Web, preços, categoria de produto, clima e informações de feriados associados.

https://aws.amazon.com/pt/forecast/

Incorretas

O Rekognition usa aprendizado de máquina (machine learning) para detectar imagens, face, conteúdos inapropriados em imagens ou vídeos.

O Kendra usa aprendizado de máquina (machine learning) para permitir que usuários façam consultas utilizando linguagem natural, de forma centralizada, consumindo dados de fontes estruturadas e não estruturadas.

O Comprehend usa aprendizado de máquina (machine learning) para extrair sentimentos de textos.

---

## Pergunta 3

Uma arquiteta de soluções precisa estimar o custo do uso do S3 em uma aplicação de gerenciamento de fotografias. Quais métodos são faturados ao realizar requisições neste serviço? (selecione 3 alternativas)

DELETE

**Respostas corretas:**
- **GET**
- **PUT**
- **COPY**

**Explicação geral:** Correta

Existem seis componentes de custo do Amazon S3 a serem considerados ao armazenar e gerenciar seus dados: preços de armazenamento, preços de solicitação e recuperação de dados, preços de transferência de dados e aceleração de transferência, preços de análises e gerenciamento de dados, preço de replicação, bem como o preço para processar seus dados com o S3 Object Lambda. Quase todos os processos de solicitação, chamadas de API, são cobrados. PUT, COPY, POST, LIST, GET são cobradas.

https://aws.amazon.com/pt/s3/pricing/?nc=sn&loc=4

Incorretas

As solicitações DELETE e CANCEL são gratuitas.

---

## Pergunta 4

Visando simplificar a localização de informações cruciais em grandes volumes de conteúdo distribuído dentro de uma empresa, um Arquiteto de Soluções sugere integrar recursos de pesquisa diretamente nas aplicações desenvolvidas para os usuários finais.

Qual procedimento deve ser adotado para essa proposta ser efetivamente implementada?

**Resposta correta:** Configurar um índice no Console AWS, especificando opções de pesquisa. Utilizar o AWS SDK ou a API do Kendra na aplicação para enviar consultas e incorporar resultados na interface do usuário.

**Explicação geral:** Correto

O Amazon Kendra é um serviço de pesquisa empresarial altamente preciso e fácil de usar baseado em machine learning (ML). Ele permite que os desenvolvedores adicionem recursos de pesquisa a suas aplicações, para que seus usuários finais possam descobrir informações armazenadas na grande quantidade de conteúdo distribuída pela empresa. Isso inclui dados de manuais, relatórios de pesquisa, perguntas frequentes, documentação de recursos humanos (RH) e guias de atendimento ao cliente, que podem ser encontrados em vários sistemas, como Amazon Simple Storage Service (S3), Microsoft SharePoint, Salesforce, ServiceNow, bancos de dados do RDS ou Microsoft OneDrive. Quando você digita uma pergunta, o serviço usa algoritmos de ML para entender o contexto e retornar os resultados mais relevantes, quer isso signifique uma resposta precisa ou um documento inteiro.

https://aws.amazon.com/pt/kendra/faqs/

Incorretas

O Amazon Polly é um serviço de nuvem que converte texto em fala realista. Você pode usar o Amazon Polly para desenvolver aplicações que aumentam o envolvimento e a acessibilidade.

https://docs.aws.amazon.com/pt_br/polly/latest/dg/what-is.html

O Amazon Lex é um serviço da AWS para a criação de interfaces de conversa para qualquer aplicativo que usa voz e texto. Com o Amazon Lex, o mesmo mecanismo de conversa da plataforma do Amazon Alexa agora está disponível para todos os desenvolvedores, permitindo que você crie chatbots sofisticados em linguagem natural em aplicativos novos e existentes, fornece a funcionalidade e a flexibilidade avançadas de compreensão de linguagem natural (NLU) e o reconhecimento automático de fala (ASR) para permitir a criação de experiências de usuário altamente envolventes com interações realistas por conversa e a criação de novas categorias de produtos.

https://docs.aws.amazon.com/pt_br/lex/latest/dg/what-is.html

O Amazon Comprehend é um serviço de processamento de linguagem natural (NLP) que usa machine learning para descobrir insights e relações nos textos

https://aws.amazon.com/pt/comprehend/

---

## Pergunta 5

Um arquiteto de soluções precisa assegurar a proteção do principal website de sua empresa contra ataques DDoS, a fim de evitar indisponibilidades.

Como ele pode implementar o serviço adequado para atender a essa necessidade?

**Resposta correta:** O arquiteto de soluções pode implementar o AWS Shield, acessando o Console de Gerenciamento da AWS, selecionando o serviço e configurando políticas de proteção para mitigar ataques DDoS e garantir a disponibilidade do website principal da empresa.

**Explicação geral:** Correta

O AWS Shield oferece proteção contra ataques DDoS nas camadas 3 e 4, proporcionando uma defesa robusta para os recursos hospedados na AWS. Especificamente, o AWS Shield Standard, uma camada de proteção gratuita, está disponível automaticamente para serviços como o Route 53 e o CloudFront. Essa proteção padrão inclui detecção e mitigação automáticas de ataques DDoS com o objetivo de manter a disponibilidade e a integridade dos recursos online. Vale destacar que o AWS Shield Advanced oferece uma camada mais avançada de proteção, incluindo mitigação de ataques na camada 7 e serviços adicionais como análises de tráfego e suporte especializado. A combinação desses recursos permite que os usuários personalizem suas defesas contra ameaças DDoS, garantindo a segurança e o desempenho contínuos de suas aplicações na nuvem da AWS.

https://docs.aws.amazon.com/pt_br/waf/latest/developerguide/shield-chapter.html

Incorretas

O AWS Macie identifica questões de direitos autorais em documentos dentro do S3.

O Certificate Manager criptografa as requisições e respostas entre usuários e servidores.

O Cognito autentica e autoriza usuários em aplicações web e mobile.

---

## Pergunta 6

Um Arquiteto de Soluções precisa realizar uma prova de conceito do Amazon Fraud Detector para uso em detecção de fraudes.

Quais tipos de modelos de machine learning estão acessíveis para produzir previsões nesse serviço?(selecione 3 alternativas)

Insights de fraudes por bots

**Respostas corretas:**
- **Insights ( Transaction)**
- **Insights de aquisição de conta**
- **Insights de fraudes online**

**Explicação geral:** Correta

Os três tipos de modelo existentes para esse serviço são:

Insights de fraudes online é otimizado para detectar fraudes quando poucos dados históricos estão disponíveis sobre a entidade que está sendo avaliada, por exemplo, um novo cliente se registrando on-line para uma nova conta.

Insights é mais adequado para detectar casos de uso de fraude em que a entidade que está sendo avaliada pode ter um histórico de interações que o modelo pode analisar para melhorar a precisão da previsão (por exemplo, um cliente existente com histórico de compras passadas).

Insights de aquisição de conta detecta se uma conta foi comprometida por phishing ou outro tipo de ataque. Os dados de login de uma conta comprometida, como o navegador e o dispositivo usados no login, são diferentes dos dados de login históricos associados à conta.

https://docs.aws.amazon.com/frauddetector/latest/ug/choosing-model-type.html

Incorretas

Insights de fraudes por digital e Insights de fraudes por bots não são modelos existentes.

---

## Pergunta 7

A AWS tem auxiliado clientes que necessitam implantar aplicações com requisitos de baixa latência ou que demandam processamento de dados em data centers locais.

Qual serviço disponibiliza racks de computação e armazenamento para que os clientes possam executar tarefas de computação e armazenamento on-premises?

**Resposta correta:** AWS Outposts

**Explicação geral:** Correta

O AWS Outposts são racks de computação e armazenamento totalmente gerenciados e configuráveis, criados com hardware desenvolvido pela AWS para que os clientes possam executar tarefas de computação e armazenamento on-premises, mas também se conectar com facilidade à grande variedade de serviços da AWS na nuvem, foi desenvolvido para cargas de trabalho que precisam permanecer on-premises devido a requisitos de latência, onde os clientes desejam que essa carga de trabalho seja executada sem problemas com o restante de suas outras cargas de trabalho.

https://docs.aws.amazon.com/pt_br/outposts/latest/userguide/what-is-outposts.html

Incorretas

O AWS Local Zones é uma espécie de implantação de infraestrutura que posiciona a computação, armazenamento, banco de dados e outros produtos seletos da AWS perto do público em geral e dos centros industriais.

https://aws.amazon.com/pt/about-aws/global-infrastructure/localzones/

O AWS Direct Connect é o caminho mais curto para seus recursos na AWS. Seu tráfego de rede permanece todo o tempo na rede global da AWS e nunca entra na Internet pública. Isso reduz as probabilidades de gargalos ou aumentos inesperados de latência.

https://aws.amazon.com/pt/directconnect/

Spot é um modelo de uso de instâncias EC2 que permite aproveitar a capacidade não utilizada do EC2 na Nuvem AWS, ferecem descontos de até 90% comparadas a outros modelos.

https://aws.amazon.com/pt/ec2/spot/

---

## Pergunta 8

Uma empresa necessita de um serviço de ETL (extração, transformação e carregamento) para categorizar, limpar e aprimorar dados, movendo-os de forma confiável entre diferentes serviços de armazenamentos e fluxos de dados.

Qual serviço sem servidor e totalmente gerenciado um Arquiteto de Soluções deveria sugerir?

**Resposta correta:** AWS Glue

**Explicação geral:** Correta

O AWS Glue é um serviço de ETL (extração, transformação e carregamento) totalmente gerenciado que torna mais fácil e econômico o processo de categorizar dados, limpá-los, aprimorá-los e movê-los de modo confiável entre vários armazenamentos e streams de dados.

https://docs.aws.amazon.com/pt_br/glue/latest/dg/what-is-glue.html

Incorretas

O Athena é um serviço serverless utilizado para fazer consultas com linguagem SQL no S3.

O Lambda é um serviço para executar funções sem servidor.

O Fargate é um serviço que permite o uso de conteiners sem servidor.

---

## Pergunta 9

Um arquiteto de soluções foi chamado para configurar as Políticas de Controle de Serviços (SCPs - Service Control Policies) na infraestrutura da AWS da empresa.

Quais benefícios podem ser alcançados por meio desse serviço?

**Resposta correta:** Gerenciamento de permissões organizacionais máximas para todas as contas da sua empresa

**Explicação geral:** Correta

As Políticas de Controle de Serviço (SCPs) são políticas organizacionais que possibilitam o gerenciamento de permissões em uma organização na AWS. Elas proporcionam controle centralizado sobre as permissões máximas disponíveis para todas as contas da organização, garantindo conformidade com as diretrizes de controle de acesso. Ao utilizar SCPs, é possível assegurar que as contas permaneçam alinhadas às políticas de segurança e restrições definidas pela organização, contribuindo para a manutenção de um ambiente controlado e seguro na infraestrutura da AWS.

https://docs.aws.amazon.com/pt_br/organizations/latest/userguide/orgs_manage_policies_scps.html

Incorretas

Logs de apis de serviços são gerenciadas pelo CloudTrail

Permissões entre aplicações e serviços são gerenciadas pelo IAM - Funções (Roles)

Acessos federados são gerenciados pelo Cognito.

---

## Pergunta 10

Uma empresa pretende utilizar o Amazon Fraud Detector com Machine Learning para analisar seus dados históricos e calcular uma pontuação, possibilitando a implementação de ações antifraude em seus aplicativos.

Como um Arquiteto de Soluções deve interpretar os resultados fornecidos por este serviço?

**Resposta correta:** 0 representa baixo risco de fraude, enquanto 1000 representa o maior risco de fraude

**Explicação geral:** Correta

A pontuação do modelo é o resultado da avaliação dos dados históricos de fraude da sua empresa. Durante o processo de treinamento do modelo, o Amazon Fraud Detector avalia o conjunto de dados para atividades fraudulentas e gera uma pontuação entre 0 e 1000. Para essa pontuação, 0 representa baixo risco de fraude, enquanto 1000 representa o maior risco de fraude. A pontuação em si está diretamente relacionada à taxa de falsos positivos (FPR).

https://docs.aws.amazon.com/pt_br/frauddetector/latest/ug/frauddetector-ml-concepts.html

Incorretas

As demais combinações de pontuações não são possíveis

---

## Pergunta 11

Uma aplicação necessita de chaves de criptografia para armazenar contratos no S3, visando maximizar a confidencialidade para o cliente.

Qual seria a chave de criptografia MENOS recomendada para essa finalidade?

**Resposta correta:** SSE-S3

**Explicação geral:** Correta

A chave SSE-S3, utilizada pelo Amazon S3, é empregada para criptografar objetos enquanto estão em repouso no serviço. Quando um objeto é requisitado, o próprio S3 utiliza a mesma chave para descriptografá-lo e entregá-lo ao solicitante, que pode ser qualquer pessoa com acesso ao S3 . Essa abordagem garante que os dados permaneçam protegidos enquanto armazenados no S3 e são automaticamente descriptografados quando necessário, simplificando o processo de acesso aos objetos criptografados.

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/UsingKMSEncryption.html

Incorretas

A SSE-CE é informada pelo próprio cliente e só ele consegue descriptografar o objeto.

A SSE-KMS é gerenciada pelo KMS o que traz uma proteção adicional, uma vez que o KMS também possui um sistema de permissão.

A SSE-OPEN não existe.

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html

---

## Pergunta 12

Um arquiteto de soluções realizará uma POC (Prova de Conceito) para validar a viabilidade de uma solução. Como parte desse processo, deseja monitorar os detalhes dos custos de cada serviço e configurar um alerta para ser enviado por e-mail quando o consumo atingir 80% do orçamento autorizado.

Quais serviços devem ser empregados nesse acompanhamento de custos?

**Resposta correta:** AWS Cost Explore e AWS Budget

**Explicação geral:** Correta

Através do Cost Explorer é possível acompanhar detalhes diários do consumo de cada serviço da sua conta.

Através do Budget é possível criar orçamentos e programar o envio de alerta por e-mail, sms, sns quando o valor estiver próximo de ser atingido.

Incorretas

O AWS QuickSight é uma ferramenta de BI, que apresenta Dashboards que facilitam a visualização de insights relacionados a dados.

O AWS Organizations é um serviço que permite agrupar várias contas de uma única empresa com o íntuito de integrar recursos e gerenciar custos consolidados.

---

## Pergunta 13

Cada serviço da AWS possui um tipo de resiliência padrão: AZ resiliente, Regionalmente resiliente, Globalmente resiliente. Na construção de uma nova infraestrutura, quantos Nat Gateways você precisa incluir numa VPC com três AZs?

**Resposta correta:** 3

**Explicação geral:** Correta

3, 1 por AZ.

Para responder esse tipo de questão é importante saber o tipo de resiliência de cada serviço para calcular a quantidade de componentes que precisa implementar: AZ resilientes , Regionalmente resiliente, Globalmente resilientes.

Serviços regionalmente e globalmente resilientes não precisam ser replicados em mais de uma zona de disponibilidade ou região, pois já são resilientes por padrão.

O Nat Gateway é AZ resiliente, ou seja, só são resilientes numa única AZ, se a AZ cair, eles caem juntos, desta forma para aumentar a resiliência é necessário, no mínimo, 3, em 1 em cada AZ. Se uma AZ cair, os componentes da outra se encarregam da carga e disponibilidade.

---

## Pergunta 14

Uma empresa global distribui sua infraestrutura em várias Regiões da AWS, visando atender aos requisitos de conformidade com leis locais que exigem que o processamento e armazenamento de dados ocorram dentro das Regiões da AWS dos respectivos países dos usuários.

Qual política do Route 53 seria mais apropriada para essa implementação?

**Resposta correta:** Geolocation routing policy (Política de roteamento de localização geográfica)

**Explicação geral:** Correta

Quando criar um registro no Route53 é possível escolher uma política de roteamento, o que determina como o Amazon Route 53 responderá a requisições.

Geolocation routing policy (Política de roteamento de localização geográfica): use quando quiser encaminhar o tráfego com base na localização dos usuários.

https://aws.amazon.com/pt/route53/

Incorretas

Simple routing policy (Política de roteamento simples): use para um único recurso que executa uma determinada função para seu domínio, por exemplo, um servidor Web que oferece conteúdo para o site example.com.

Failover routing policy (Política de roteamento de failover): use quando quiser configurar o failover ativo-passivo.

Geoproximity routing policy (Política de roteamento de proximidade geográfica): use quando quiser encaminhar o tráfego com base no local de seus recursos e, opcionalmente, alternar o tráfego de recursos em um local para recursos em outro local.

Latency routing policy (Política de roteamento de latência): use quando você tiver recursos em várias regiões da AWS e quiser encaminhar o tráfego para a região que fornece o menor tempo de ida e volta.

Multivalue answer routing policy (Política de roteamento de resposta com vários valores): use quando quiser que o Route 53 responda a consultas de DNS com até oito registros íntegros selecionados aleatoriamente.

Weighted routing policy (Política de roteamento ponderado): use para encaminhar o tráfego para vários recursos nas proporções que você especificar.

https://docs.aws.amazon.com/pt_br/Route53/latest/DeveloperGuide/routing-policy.html

---

## Pergunta 15

Uma companhia aérea exige que os passageiros apresentem seus comprovantes de vacinação para determinados destinos de viagem. Para automatizar a verificação de tais comprovantes, deseja permitir que os passageiros façam upload no formato .pdf ou .jpg diretamente no app da cia, acelerando o processo de check-in dos passageiros.

Qual recomendação um Arquiteto de Soluções deve dar para o time de desenvolvimento validar os dados dos comprovantes?

**Resposta correta:** Extrair os dados através da API  do Amazon Textract

**Explicação geral:** Correta

O Amazon Textract utiliza aprendizado de máquina (machine learning) para analisas os documentos, detectar e extrair texto impresso e manuscrito, dados estruturados (como campos e valores de interesse) e tabelas de imagens e digitalizações de documentos. Ao extrair as informações de documentos, o serviço retorna uma pontuação de confiança para cada elemento que ele identificar, o que permite tomar decisões conscientes sobre como usar os resultados. Num aplicativo de validação de documentos, é possível incluir regras de acordo com cada pontuação evoluindo o processo ou retornando para uma fase inicial, etc.. https://aws.amazon.com/pt/textract/

Incorretas

O Transcribe utiliza aprendizado de máquina (machine learning) para extrair textos de áudios e vídeos.

O Polly utiliza aprendizado de máquina (machine learning) para converter textos em fala realista.

O Transform não é um serviço presente na plataforma de ML da AWS.

---

## Pergunta 16

Uma startup de Analytics contratou um Arquiteto de Soluções para aprimorar custos e desempenho em uma infraestrutura que suporta diversas cargas de trabalho (workloads) fundamentadas em Big Data e Data Warehouse.

Dentro dos serviços EBS empregados nessa infraestrutura, onde podem ser identificadas oportunidades de aprimoramento?

**Resposta correta:** Na substituição de SSD de IOPS provisionadas por HDD otimizado para rendimento

**Explicação geral:** Correta

HDD otimizado para rendimento (st1) é orientado para alta taxa de transferência, recomendado para Big data, Data warehouses e Processamento de logs. Isso é viável devido à alta taxa de transferência, sendo recomendados para Big Data, Data Warehouses e Processamento de logs. Esses volumes oferecem eficiência em termos de custo por gigabyte, tornando-se uma opção econômica para armazenar grandes volumes de dados. Sua capacidade de leitura e gravação sequencial é particularmente adequada para cargas de trabalho específicas, como aquelas que envolvem grandes conjuntos de dados. É importante avaliar continuamente as necessidades da carga de trabalho e considerar ajustes no tamanho dos volumes para otimizar custos. Em resumo, os volumes st1 proporcionam uma solução eficaz e econômica para ambientes que exigem alta taxa de transferência em operações com grandes volumes de dados.

Incorretas

O SSD de IOPS provisionadas é uma opção de armazenamento de EBS de alto desempenho projetada para cargas de trabalho de banco de dados e aplicativos essenciais e com alto consumo de E/S. São mais caros.

HDD a frio (sc1) é orientado para taxa de transferência para dados acessados raramente em cenários nos quais o menor custo de armazenamento é importante.

https://aws.amazon.com/pt/ebs/volume-types/

---

## Pergunta 17

Uma empresa deseja implementar um sistema para ler normas internas de textos e reproduzi-las através de vozes humanas. A solução deve apresentar uma aparência de voz natural para auxiliar pessoas com baixa ou nenhuma condição de leitura.

O que um Arquiteto de Soluções deve recomendar para uso neste sistema?

**Resposta correta:** Uso de Machine Learning do serviço Amazon Polly

**Explicação geral:** Correta

O Amazon Polly é um serviço que transforma texto em falas realistas, permitindo que você crie aplicativos que falam e desenvolva categorias totalmente inéditas de produtos compatíveis com fala. O serviço de conversão de texto em fala (TTS) do Polly usa tecnologias avançadas de aprendizagem profunda para sintetizar falas humanas com aparência natural. Com dezenas de vozes realistas em vários idiomas, você pode criar aplicativos com recursos integrados de fala que funcionam em vários países diferentes.

https://docs.aws.amazon.com/pt_br/polly/latest/dg/what-is.html

Incorretas

O Amazon Lex é um serviço da AWS para a criação de interfaces de conversa para qualquer aplicativo que usa voz e texto. Com o Amazon Lex, o mesmo mecanismo de conversa da plataforma do Amazon Alexa agora está disponível para todos os desenvolvedores, permitindo que você crie chatbots sofisticados em linguagem natural em aplicativos novos e existentes.

https://docs.aws.amazon.com/pt_br/lex/latest/dg/what-is.html

O Amazon Translate é um serviço de tradução automática neural que fornece traduções de idiomas com rapidez, alta qualidade, acessíveis e personalizáveis. A tradução automática neural é um tipo de automação de tradução de idiomas que usa modelos de aprendizado profundo para entregar traduções que soam mais precisas e naturais do que as oferecidas por algoritmos de tradução tradicionais estatísticos e baseados em regras.

https://aws.amazon.com/pt/translate/

O Amazon Transcribe é um serviço da AWS que permite aos clientes converter facilmente discurso em texto. Usando a tecnologia Automatic Speech Recognition (ASR – Reconhecimento automático de fala), os clientes podem optar por usar o Amazon Transcribe em uma variedade de aplicativos de negócios, incluindo a transcrição de chamadas de voz do atendimento ao cliente, a geração de legendas em conteúdo de áudio/vídeo e a realização de análise de conteúdo (baseada em texto) de áudio/vídeo.

https://aws.amazon.com/pt/transcribe/faqs/?nc=sn&loc=5

---

## Pergunta 18

Uma plataforma de streaming de vídeos deseja implementar um processo para gerar legendas automáticas em todos os vídeos que estão disponíveis em seu acervo.

O que um Arquiteto de Soluções pode recomendar para essa implementação?

**Resposta correta:** Amazon Transcribe

**Explicação geral:** Correta

O Amazon Transcribe é um serviço da AWS que permite aos clientes converter facilmente discurso em texto. Usando a tecnologia Automatic Speech Recognition (ASR – Reconhecimento automático de fala), os clientes podem optar por usar o Amazon Transcribe em uma variedade de aplicativos de negócios, incluindo a transcrição de chamadas de voz do atendimento ao cliente, a geração de legendas em conteúdo de áudio/vídeo e a realização de análise de conteúdo (baseada em texto) de áudio/vídeo.

https://aws.amazon.com/pt/transcribe/

Incorretas

O Amazon Translate é um serviço de tradução automática neural que fornece traduções de idiomas com rapidez, alta qualidade, acessíveis e personalizáveis. A tradução automática neural é um tipo de automação de tradução de idiomas que usa modelos de aprendizado profundo para entregar traduções que soam mais precisas e naturais do que as oferecidas por algoritmos de tradução tradicionais estatísticos e baseados em regras

https://aws.amazon.com/pt/translate/

O Amazon Polly é um serviço de nuvem que converte texto em fala realista. Você pode usar o Amazon Polly para desenvolver aplicações que aumentam o envolvimento e a acessibilidade

https://docs.aws.amazon.com/pt_br/polly/latest/dg/what-is.html

O Amazon Lex é um serviço da AWS para a criação de interfaces de conversa para qualquer aplicativo que usa voz e texto. Com o Amazon Lex, o mesmo mecanismo de conversa da plataforma do Amazon Alexa agora está disponível para todos os desenvolvedores, permitindo que você crie chatbots sofisticados em linguagem natural em aplicativos novos e existentes.

https://docs.aws.amazon.com/pt_br/lex/latest/dg/what-is.html

---

## Pergunta 19

Uma empresa global, com clientes espalhados geograficamente, está adotando o API Gateway para gerenciamento de APIs.

Qual seria a opção mais eficaz de endpoint que um Arquiteto de Soluções deveria escolher para otimizar o desempenho das APIs em tal cenário?

**Resposta correta:** Endpoint de API Otimizado para Fronteira

**Explicação geral:** Correta

Existem três tipos de hosts para expor uma API através do API Gateway, cada um otimizado para cenários específicos. O "Endpoint de API Otimizado para Fronteira" é particularmente adequado para clientes distribuídos geograficamente. Nesse caso, as solicitações de API são direcionadas para o ponto de presença (POP) mais próximo do serviço CloudFront da AWS. Essa configuração é a padrão para APIs REST do API Gateway, proporcionando uma distribuição eficiente e otimizada para melhorar o desempenho em diferentes regiões geográficas.

https://docs.aws.amazon.com/pt_br/apigateway/latest/developerguide/api-gateway-api-endpoint-types.html

Incorretas

Endpoint de API regional, para uso dentro de uma Região

Endpoint privado de API, para uso dentro de uma VPC

Endpoint de Interface, para conectar a VPC com serviços da AWS

---

## Pergunta 20

Uma organização necessita implementar um aplicativo de atendimento online capaz de reconhecer os sentimentos presentes nos textos digitados durante as interações entre clientes e atendentes de uma instituição.

O que um Arquiteto de Soluções deve fazer para integrar um serviço baseado em Machine Learning nesse processo?

**Resposta correta:** Criar uma nova tarefa de análise de sentimentos no Comprehend. Obter as credenciais de acesso. Implementar chamadas de API para enviar textos digitados e receber as análises de sentimentos correspondentes.

**Explicação geral:** Correta

O Amazon Comprehend usa machine learnig e processamento de linguagem natural (NLP) para  identificar o idioma do texto, extrair as frases principais, lugares, pessoas, marcas ou eventos, entender o sentimento em relação a produtos ou serviços e identificar os tópicos principais a partir de uma biblioteca de documentos.

Para integrar o Amazon Comprehend em um aplicativo, configure-o no Console da AWS, criando uma tarefa de análise de sentimentos e obtendo as credenciais de acesso. Em seguida, integre o Comprehend ao aplicativo utilizando o SDK ou API da AWS, enviando textos para análise e incorporando as respostas no fluxo do aplicativo. Certifique-se de implementar práticas seguras e de tratamento de erros para uma integração eficaz.

https://aws.amazon.com/pt/comprehend/

https://aws.amazon.com/pt/comprehend/faqs/

Incorretas

O Amazon Polly é um serviço de nuvem que converte texto em fala realista indicado para desenvolver aplicações que aumentam o envolvimento e a acessibilidade.

https://docs.aws.amazon.com/pt_br/polly/latest/dg/what-is.html

O Amazon Kendra é um serviço de pesquisa altamente preciso e inteligente que habilita seus usuários a pesquisarem dados não estruturados e estruturados usando processamento de linguagem natural e algoritmos de pesquisa avançados. Ele retorna respostas específicas para perguntas, proporcionando aos usuários uma experiência próxima à interação com um especialista humano, pode se conectar a repositórios de dados de terceiros ou fontes de dados, como a Microsoft SharePoint. Você pode facilmente indexar e pesquisar seus documentos usando sua fonte de dados.

https://docs.aws.amazon.com/pt_br/kendra/latest/dg/what-is-kendra.html

O Amazon Translate é um serviço de tradução automática neural que fornece traduções de idiomas com rapidez, alta qualidade, acessíveis e personalizáveis.

https://aws.amazon.com/pt/translate/

---

## Pergunta 21

Um Arquiteto de Soluções necessita definir as estratégias de conexões da sua rede (VPC) com os serviços da AWS sem exposição à rede pública da Internet.

Quais serviços devem ser empregados para atender a essa exigência? (selecione 2 alternativas)

nat gateway

**Respostas corretas:**
- **endpoint de gateway**
- **endpoint de interface**

**Explicação geral:** Correta

Um endpoint da VPC permite conexões privadas entre uma virtual private cloud (VPC – Nuvem Privada Virtual) e os serviços compatíveis, sem exigir um gateway da Internet, um dispositivo NAT, uma conexão VPN ou uma conexão do AWS Direct Connect. Portanto, sua VPC não é exposta à internet pública.

Um endpoint da VPC de interface (endpoint de interface) permite que você se conecte a serviços desenvolvidos pelo AWS PrivateLink. Qualquer coisa que não seja o DynamoDB. Até o S3 já é atendido hoje por esse recurso.

Um endpoint da VPC de gateway é dentificado por uma lista de prefixos gerenciados pela AWS: o nome e o ID de um serviço para uma região. Use o nome de uma lista de prefixos da AWS para criar um endpoint. S3 e DynamoDB.

https://docs.aws.amazon.com/pt_br/vpc/latest/privatelink/vpce-gateway.html

Incorretas

Internet Gateway é utilizado para permitir o tráfego da internet para a VPC.

O Nat Gateway é utilizado para permitir que serviços dentro de uma sub-rede acessem serviços na internet impedindo o tráfego de fora pra dentro.

O Api Gateway é utilizado para criar e gerenciar APIs

---

## Pergunta 22

Com o objetivo de melhorar o atendimento ao cliente, uma organização pretende analisar os sentimentos expressos em conversas entre clientes e chatbots em chats de plataformas de mídia social.

Quais serviços são os mais adequados para compor uma solução de arquitetura para atender essa necessidade?

**Resposta correta:** S3,  Comprehend e Redshift

**Explicação geral:** Correta

S3,  Comprehend e Redshift. S3 para repositório dos arquivos das conversas. Comprehend para descobrir insights e relações nos textos das conversas e Redshift para armazenar os dados para usos de BI. O Amazon Comprehend usa machine learnig e processamento de linguagem natural (NLP) para  identificar o idioma do texto, extrair as frases principais, lugares, pessoas, marcas ou eventos, entender o sentimento em relação a produtos ou serviços e identificar os tópicos principais a partir de uma biblioteca de documentos.

https://aws.amazon.com/pt/comprehend/

https://aws.amazon.com/pt/comprehend/faqs/

Incorretas

O Amazon Polly é um serviço de nuvem que converte texto em fala realista indicado para desenvolver aplicações que aumentam o envolvimento e a acessibilidade.

https://docs.aws.amazon.com/pt_br/polly/latest/dg/what-is.html

O Amazon Kendra é um serviço de pesquisa altamente preciso e inteligente que habilita seus usuários a pesquisarem dados não estruturados e estruturados usando processamento de linguagem natural e algoritmos de pesquisa avançados. Ele retorna respostas específicas para perguntas, proporcionando aos usuários uma experiência próxima à interação com um especialista humano, pode se conectar a repositórios de dados de terceiros ou fontes de dados, como a Microsoft SharePoint. Você pode facilmente indexar e pesquisar seus documentos usando sua fonte de dados.

https://docs.aws.amazon.com/pt_br/kendra/latest/dg/what-is-kendra.html

O AWS Glue é um serviço de integração de dados sem servidor que facilita descobrir, preparar e combinar dados para análise, machine learning e desenvolvimento de aplicações, oferece todos os recursos necessários para a integração dos dados, e assim é possível começar a analisar seus dados e usá-los em minutos

---

## Pergunta 23

Um desenvolvedor de um site necessita da orientação de um Arquiteto de Soluções para a personalização de uma distribuição no CloudFront com programação na borda.

Quais são os recursos arquiteturais desenvolvidos pela AWS para essa abordagem?

(selecione 2 alternativas)

**Respostas corretas:**
- **Lambda@Edge**
- **CloudFront Functions**

**Explicação geral:** Correta

Com o Amazon CloudFront, você pode escrever seu próprio código para personalizar como suas distribuições do CloudFront processam solicitações e respostas HTTP.

CloudFront Functions: você pode escrever funções leves em JavaScript para personalizações de CDN de alta escala e sensíveis à latência.

Lambda@Edge: é uma extensão do Lambda que oferece computação poderosa e flexível para funções complexas e lógica completa de aplicações mais perto de seus visualizadores, além de ser altamente seguro.

https://docs.aws.amazon.com/pt_br/AmazonCloudFront/latest/DeveloperGuide/edge-functions.html

Incorretas

O Lambda é para criar funções sem servidor em aplicações.

O API é responsável pela criação e manutenção de APIs.

---

## Pergunta 24

Uma empresa de call center deseja capturar sentimentos a partir das ligações gravadas entre seus colaboradores e clientes para implementar um processo automatizado de monitoramento e melhoria de qualidade no atendimento.

Como um Arquiteto de Soluções pode desenhar um processo para atender esse requisito?

**Resposta correta:** Sugerindo o uso das APIs do Amazon Transcribe e Amazon Comprehend

**Explicação geral:** Correta

Sugerindo o uso das APIs do Amazon Transcribe e Amazon Comprehend.

O primeiro serviço vai extrair o texto do áudio e o segundo serviço vai checar as emoções do texto.

Através de aprendizado de máquina (machine learning), o Transcribe permite aos clientes converter facilmente discurso em texto utilizando a tecnologia Automatic Speech Recognition (ASR – Reconhecimento automático de fala), o Comprehend identifica o idioma do texto, extrai as frases principais, lugares, pessoas, marcas ou eventos, entende o sentimento em relação a produtos ou serviços e identifica os tópicos principais a partir de uma biblioteca de documentos

https://aws.amazon.com/pt/transcribe/faqs/?nc=sn&loc=5

https://aws.amazon.com/pt/comprehend/faqs/

Incorretas

O Transcribe utiliza aprendizado de máquina (machine learning) para extrair textos de áudios e vídeos.

O Translate utiliza aprendizado de máquina (machine learning)  para fazer traduções em diversos idiomas.

O Kendra utiliza aprendizado de máquina (machine learning) para permitir que usuário façam perguntas com linguagem natural, de forma centralizando e se integrando com diversas fontes de informação, estruturadas e não estruturadas.

---

## Pergunta 25

Uma equipe desenvolveu um site estático utilizando o S3 e o CloudFront para disponibilizá-lo na internet. Para a implementação, é crucial que os arquivos no S3 sejam configurados como privados e apenas acessíveis pelo CloudFront.

Qual é a abordagem mais eficaz para gerenciar essas permissões? (selecione 2 alternativas)

Através de ACM - Amazon Certificate Manager

**Respostas corretas:**
- **Através de OAC - Controle de Acesso à Origem**
- **Através de OAI - Identidade do Acesso à Origem**

**Explicação geral:** Correta

O CloudFront fornece duas maneiras para enviar solicitações autenticadas a uma origem do Amazon S3: controle de acesso à origem (OAC) e identidade do acesso de origem (OAI).

Apesar disso, a recomendada pela AWS é a OAC devido a compatibilidade com:

- Todos os buckets do Amazon S3 em todas as Regiões da AWS; por exemplo, regiões opcionais lançadas após dezembro de 2022.

- Criptografia do lado do servidor com o AWS KMS (SSE-KMS) do Amazon S3.

- Solicitações dinâmicas (PUT e DELETE) para o Amazon S3.

https://docs.aws.amazon.com/pt_br/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html

Incorretas

Através de ACM - Amazon Certificate Manager é possível criptografar os dados entre as aplicações e os usuário a habilitar o uso do protocolo https.

Através do IAM - Roles - Funções de Acesso é possível criar políticas de acesso para as aplicações acessarem recursos da AWS.

---

## Pergunta 26

Um arquiteto de soluções está encarregado de desenvolver um projeto de migração do ambiente local para a AWS. A plataforma existente possui 30 sistemas desacoplados que se comunicam por meio de filas.

Qual serviço de mensageria da AWS poderá ser empregado para facilitar a convivência e integração entre as duas infraestruturas?

**Resposta correta:** Amazon MQ

**Explicação geral:** Correta

O Amazon MQ é um serviço gerenciado de agente de mensagens para o Apache ActiveMG e RabbitMQ que facilita a configuração e a operação de agentes de mensagens na nuvem. Você pode migrar facilmente de qualquer agente de mensagens que use esses padrões para o Amazon MQ, pois não é necessário regravar qualquer código de sistema de mensagens nas suas aplicações, é adequado para empresas que gerenciam um agente de mensagens, no local ou na nuvem, e querem migrar para um serviço de nuvem gerenciado sem alterar o código de sistema de mensagens nos aplicativos.

https://aws.amazon.com/pt/amazon-mq/?amazon-mq.sort-by=item.additionalFields.postDateTime&amazon-mq.sort-order=desc

Incorretas

O SNS e SQS não são serviços indicados neste contexto pois as aplicações já utilizam o serviço de mensageria no ambiente on premises e exigiriam ajustes, além disso, esses serviços estão na zona pública da AWS o que exigiria configurações adicionais na infraestrutura.

O  AppFlow é um serviço de integração totalmente gerenciado que permite transferir dados com segurança entre aplicações de Software como Serviço (SaaS), como Salesforce, SAP, Zendesk, Slack e ServiceNow, e produtos da AWS, como o Amazon S3 e Amazon Redshift, com apenas alguns cliques.

---

## Pergunta 27

Uma empresa utiliza duas aplicações SaaS e busca integrá-las para facilitar a troca de informações.

Qual serviço pode ser incorporado a essa solução para viabilizar tal integração e transformar os dados transmitidos entre essas aplicações?

**Resposta correta:** Amazon AppFlow

**Explicação geral:** Correta

O Amazon AppFlow é um serviço de integração totalmente gerenciado que permite transferir dados com segurança entre aplicações de Software como Serviço (SaaS), como Salesforce, SAP, Zendesk, Slack e ServiceNow, e produtos da AWS, como o Amazon S3 e Amazon Redshift, Com esse serviço também é possível configurar recursos de transformação de dados, como filtragem e validação, para gerar dados elaborados e prontos para uso como parte do seu próprio fluxo, sem etapas adicionais.

https://aws.amazon.com/pt/appflow/

Incorretas

O AWS Glue é um serviço sem servidor para ETL , Extração , Transformação e Carga de Dados.

O ETL é um processo Extração , Transformação e Carga de Dados.

O Step Functions é um serviço para criar regras, worklows de serviços para atender uma determinada necessidade de negócio.

---

## Pergunta 28

Por meio do API Gateway, uma Arquiteta de Soluções optou por empregar protocolos sem estado (stateless).

Quais recursos possibilitam essa abordagem?

(selecione 2 alternativas)

**Respostas corretas:**
- **API HTTP**
- **API Rest**

**Explicação geral:** Correta

Os protocolos REST (Representational State Transfer) e HTTP (Hypertext Transfer Protocol) são considerados stateless, o que significa que cada solicitação feita pelo cliente e cada resposta enviada pelo servidor não possuem conhecimento do estado anterior da aplicação. Em outras palavras, não há armazenamento de informações de estado entre as requisições e respostas. Isso implica que o servidor não mantém informações sobre as sessões dos clientes entre as solicitações. Cada requisição é tratada de forma independente, e o servidor não tem conhecimento se é a primeira vez que o cliente faz uma solicitação ou se é parte de uma série de solicitações. Essa abordagem simplifica a implementação do protocolo e favorece a escalabilidade, pois não requer armazenamento de estado no servidor. No entanto, se for necessário manter o estado entre as requisições, é necessário implementar mecanismos de gerenciamento de estado no nível da aplicação, como cookies, tokens ou sessões.

Incorretas

O Cache do Gateway é um recurso para evitar que o backend seja chamado para buscar dados repetidos.

Em uma API WebSocket, o cliente e o servidor podem trocar mensagens entre si a qualquer momento. Os servidores de backend podem enviar dados para usuários e dispositivos conectados com facilidade, o que evita a necessidade de implementar mecanismos complexos de sondagem

https://docs.aws.amazon.com/pt_br/apigateway/latest/developerguide/api-gateway-overview-developer-experience.html

---

## Pergunta 29

Uma arquiteta de soluções busca integrar uma VPC a serviços do PrivateLink.

Qual é a abordagem adequada para realizar essa integração?

**Resposta correta:** criar um endpoint de interface na VPC desejada, selecionar o serviço alvo, configurar políticas de rota na VPC e, por fim, testar a conectividade para garantir uma comunicação segura e privada

**Explicação geral:** Correta

O endpoint de interface é um ponto de entrada crucial para o tráfego direcionado a um serviço, seja ele da AWS, de um cliente ou parceiro da AWS, especificamente para estabelecer conexões por meio do AWS PrivateLink. Este mecanismo permite a integração segura e privada de uma Virtual Private Cloud (VPC) com serviços hospedados na AWS ou de terceiros. Ao utilizar endpoints de interface, a comunicação entre a VPC e esses serviços ocorre diretamente na rede da AWS, eliminando a necessidade de expor dados pela internet pública. Essa abordagem oferece uma camada adicional de segurança e controle sobre o tráfego, sendo especialmente útil para ambientes em que a confidencialidade e a privacidade dos dados são prioridades.

https://docs.aws.amazon.com/pt_br/vpc/latest/privatelink/create-interface-endpoint.html

Incorretas

gateway da internet é um gateway que permite o tráfego da internet para a VPC.

endpoint de gateway é um gateway de destino para uma rota especificada na tabela de rotas que é usado para tráfego destinado ao Amazon S3 ou ao DynamoDB

gateway nat é um gateway que permite que sub-redes privadas acessem a internet, mas não permite que a sub-rede seja acessada da internet.

---

## Pergunta 30

Uma empresa utiliza diversos portais para publicar regras de processos, serviços e produtos. Além disso, também utiliza plataformas como Confluence, Jira, GitHub para armazenar documentações de sistemas. Esse excesso de fontes de informações tem causado um grande desperdício de tempo dos colaboradores quando precisam buscar informações para desenvolverem as suas atividades.

De que maneira uma Arquiteta de Soluções pode simplificar esse processo?

**Resposta correta:** Desenhando um portal único que se integre ao Kendra que indexa todos os conteúdos pra serem pesquisados através de linguagem natural

**Explicação geral:** Correto

O Amazon Kendra é um serviço de pesquisa empresarial altamente preciso e fácil de usar baseado em machine learning (ML). Ele permite que os desenvolvedores adicionem recursos de pesquisa a suas aplicações, para que seus usuários finais possam descobrir informações armazenadas na grande quantidade de conteúdo distribuída pela empresa. Isso inclui dados de manuais, relatórios de pesquisa, perguntas frequentes, documentação de recursos humanos (RH) e guias de atendimento ao cliente, que podem ser encontrados em vários sistemas, como Amazon Simple Storage Service (S3), Microsoft SharePoint, Salesforce, ServiceNow, bancos de dados do RDS ou Microsoft OneDrive. Quando você digita uma pergunta, o serviço usa algoritmos de ML para entender o contexto e retornar os resultados mais relevantes, quer isso signifique uma resposta precisa ou um documento inteiro.

https://aws.amazon.com/pt/kendra/faqs/

Incorretas

O Amazon Polly é um serviço de nuvem que converte texto em fala realista. Você pode usar o Amazon Polly para desenvolver aplicações que aumentam o envolvimento e a acessibilidade.

https://docs.aws.amazon.com/pt_br/polly/latest/dg/what-is.html

O Amazon Lex é um serviço da AWS para a criação de interfaces de conversa para qualquer aplicativo que usa voz e texto. Com o Amazon Lex, o mesmo mecanismo de conversa da plataforma do Amazon Alexa agora está disponível para todos os desenvolvedores, permitindo que você crie chatbots sofisticados em linguagem natural em aplicativos novos e existentes, fornece a funcionalidade e a flexibilidade avançadas de compreensão de linguagem natural (NLU) e o reconhecimento automático de fala (ASR) para permitir a criação de experiências de usuário altamente envolventes com interações realistas por conversa e a criação de novas categorias de produtos.

https://docs.aws.amazon.com/pt_br/lex/latest/dg/what-is.html

O Amazon Comprehend é um serviço de processamento de linguagem natural (NLP) que usa machine learning para descobrir insights e relações nos textos

https://aws.amazon.com/pt/comprehend/

---

## Pergunta 31

Uma aplicação da sua empresa faz uso de um grupo de posicionamento do tipo Cluster. O que pode-se afirmar sobre a estratégia no uso desse tipo de grupo?

**Resposta correta:** Essa estratégia permite que cargas de trabalho atinjam alta performance e baixa latência para a comunicação ao agrupar instâncias EC2.

**Explicação geral:** Correta

Essa estratégia permite que cargas de trabalho atinjam alta performance e baixa latência para a comunicação ao agrupar instâncias EC2.

Incorretas

A estratégia que distribui instâncias EC2 em grupo de posicionamento é a do tipo Spread, com o íntuito de aumentar a tolerância a falhas. Esse tipos de agrupamentos são válidos apenas para EC2.

---

## Pergunta 32

Uma aplicação em 3 camadas será implementada nos serviços da AWS, com o front-end no S3 e o back-end e banco de dados em instâncias EC2 separadas.

Qual seria o número mínimo de instâncias necessárias para garantir a resiliência dessa aplicação ao ser alocada em 4 zonas de disponibilidade?

**Resposta correta:** 8

**Explicação geral:** Correta

O S3 é totalmente gerenciado pela AWS, globalmente resiliente e não faz uso do EC2, não precisa entrar nesta conta.

Desta maneira, a resposta correta deve considerar apenas instância para o back-end e banco de dados no modelo IaaS. 1 EC2 para o back-end e 1 EC2 para dados, replicadas em 4 zonas de disponibilidade.

2 (back-end, dados) x 4 AZs = 8

---

## Pergunta 33

Uma empresa almeja implementar um extenso ecossistema de microsserviços em contêineres.

Qual serviço um Arquiteto de Soluções deve recomendar para realizar a orquestração desses contêineres?

**Resposta correta:** Amazon EKS

**Explicação geral:** Correta

O Kubernetes é um sistema de orquestração de contêineres de código aberto que permite implantar e gerenciar aplicações em contêineres em grande escala. O Kubernetes organiza os contêineres em agrupamentos lógicos para fins de gerenciamento e descoberta. Em seguida, inicia esses agrupamentos em clusters de instâncias do Amazon Elastic Compute Cloud (Amazon EC2). Com o Kubernetes, você pode executar aplicações conteinerizadas, incluindo microsserviços, operadores de processamento de lotes e plataformas como serviço (PaaS) usando o mesmo conjunto de ferramentas on-premises e na nuvem.

https://aws.amazon.com/pt/eks/

Incorretas

O Step Functions é um serviço que permite a criação de processo e workflow para atender diversas necessidades de negócio.

O Outposts são racks com hardware e serviços da AWS que você pode alocar nos seus data centers próprios, on premises para diminuir a latência de algumas aplicações.

O ASG é utilizado para provisionar e desprovisionar intâncias EC2 de acordo com a demanda da sua aplicação.

---

## Pergunta 34

Um Arquiteto de Soluções deseja utilizar o Amazon Translate para realizar traduções de textos em aplicativos.

Quais são as maneiras de começar a utilizar esse serviço? (selecione 3 alternativas)

**Respostas corretas:**
- **Através da CLI**
- **Através das SDKs**
- **Através do Console**

**Explicação geral:** Correta

O Amazon Translate é um serviço que utiliza aprendizado de máquina para tradução de textos entre diversos idiomas suportados, uma API do serviço permite a tradução de texto do idioma de origem para o idioma de destino em tempo real ou em lote. A maneira mais fácil de utilizar o serviço é através do console,  da chamada do serviço diretamente da Interface da Linha de Comando da AWS ou  através de uma das SDKs para integrar o serviço aos aplicativos.

https://aws.amazon.com/pt/translate/

Incorretas

O MFA (Multi Factor Authentication) é um serviço utilizado para adicionar uma etapa a mais no processo de autenticação no acesso a conta e aplicativos com o Cognito, também é utilizado para incluir proteção adicional na deleção de Buckets do S3.

O IAM é o serviço gerenciador de acessos de usuários e recursos das contas da AWS.

---

## Pergunta 35

Um cientista de dados precisa projetar um processo para transformar e disponibilizar dados em sua organização por meio do AWS Glue.

Quais são os principais elementos desse serviço? (selecione 3 alternativas)

Lake Formation

**Respostas corretas:**
- **Crawlers**
- **Data Catalog**
- **Jobs system**

**Explicação geral:** Correta

O AWS Glue usa o AWS Glue Data Catalog para armazenar metadados relacionado às fontes de dados, transformações e destinos. O Data Catalog é uma substituição inicial do Apache Hive Metastore.

O AWS Glue Jobs system fornece uma infraestrutura gerenciada para definir, programar e executar operações de ETL nos seus dados. Para obter mais informações sobre o recurso de API do AWS Glue.

Com o AWS Glue, você também pode configurar os crawlers capazes de verificar dados em todos os tipos de repositórios, classificá-los, extrair informações de esquema deles e armazenar os metadados automaticamente no AWS Glue Data Catalog

https://docs.aws.amazon.com/pt_br/glue/latest/dg/components-overview.html

Incorretas

O AWS Lake Formation é um serviço totalmente gerenciado que facilita a criação, a proteção e o gerenciamento de data lakes. O Lake Formation simplifica e automatiza muitas das etapas manuais complexas que geralmente são necessárias para criar data lakes. Essas etapas incluem coletar, limpar, mover e catalogar dados e disponibilizar com segurança esses dados para análise e aprendizado de máquina.

https://docs.aws.amazon.com/pt_br/lake-formation/latest/dg/what-is-lake-formation.html

---

## Pergunta 36

Uma aplicação baseada em microsserviços no ECS e mensageria no SQS vem apresentando problemas de processamento de forma recorrente. Algumas mensagens estão sendo processadas diversas vezes por instâncias distintas de um microsserviço.

De que maneira um Arquiteto de Soluções pode  ajustar o SQS para resolver esse problema?

**Resposta correta:** Aumentando o tempo limite de visibilidade.

**Explicação geral:** Correta

Ao aumentar o tempo limite de visibilidade no SQS, proporcionamos ao microsserviço um intervalo maior para concluir o processamento e retirar a mensagem da fila antes que seja iniciado um novo processamento. Esse ajuste evita a duplicação de processamento, permitindo que o microsserviço conclua suas tarefas antes que a mensagem seja novamente disponibilizada. Essa abordagem é particularmente útil em situações em que o processamento de mensagens demanda mais tempo do que o inicialmente previsto, garantindo uma execução mais eficiente e evitando potenciais problemas de duplicação de trabalho na aplicação baseada em microsserviços no ECS e SQS.

https://docs.aws.amazon.com/pt_br/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html

Incorretas

Diminuindo ou zerar o tempo vai aumentar a probabilidade da mensagem ficar na fila enquanto algum microsserviço ainda estiver processando-a, o que irá gerar mais processamentos sem necessidades.

Filas FIFO trazem as mensagens na ordem, o que não é suficiente para resolver esse tipo de problema.

---

## Pergunta 37

Uma empresa implementará o AWS Backup, um serviço totalmente gerenciado que possibilita a centralização e automação da proteção de dados em serviços on-premises e na AWS.

Qual recurso pode assegurar que nenhum usuário, inclusive administradores ou aqueles com intenções maliciosas, seja capaz de excluir backups ou modificar configurações de ciclo de vida, como períodos de retenção e transição para armazenamento a frio?

**Resposta correta:** AWS Backup Vault Lock

**Explicação geral:** Correta

O AWS Backup Vault Lock é um recurso que permite evitar alterações no ciclo de vida do backup, bem como evitar a exclusão manual de backups, implementa proteções que garantem que você armazene seus backups usando um modelo escrever uma vez, ler muitos - Write-Once-Read-Many (WORM).

https://docs.aws.amazon.com/pt_br/aws-backup/latest/devguide/vault-lock.html

Incorreta

Amazon S3 Glacier Vault Lock utiliza os mesmos mecanismos de proteção, voltados para o armazenamento, que pode contemplar backups manuais.

Os demais opções estão com nomes incompletos.

---

## Pergunta 38

Um arquiteto de soluções precisa analisar o custo total do uso de diversas instâncias EC2 em sua empresa. Considerando que, nos fins de semana, as instâncias entram em hibernação e menos componentes são utilizados, qual deles permanece em operação sem apresentar uma redução de custos significativa neste período?

**Resposta correta:** Disco

**Explicação geral:** Correta

O Disco

Uma instância EC2 consiste em processador, memória, armazenamento e recursos de rede, e o custo do serviço é calculado com base na utilização desses quatro componentes. Embora aos fins de semana as instâncias possam ficar inativas, com baixa ou nenhuma atividade de processamento e memória, o armazenamento permanece ativo para manter os dados persistidos do serviço. Isso significa que, mesmo quando a instância não está em uso, o custo pode ser incorrido devido à manutenção dos dados no disco, a menos que medidas sejam tomadas para interromper ou reduzir os recursos de armazenamento.

https://aws.amazon.com/pt/ec2/instance-types/

---

## Pergunta 39

Uma aplicação requer volumes otimizados para atender a uma grande carga de trabalho de transmissão, onde o atributo de performance dominante é o throughput.

Quais volumes são recomendados?

(selecione 2 alternativas)

**Respostas corretas:**
- **HDD SC1**
- **HDD ST1**

**Explicação geral:** Correta

Os volumes baseados em HDD são otimizados para grandes workloads de streaming em que o atributo de performance dominante é o throughput. Os tipos de volume de HDD ST1 incluem HDD SC1 com throughput otimizado e HDD frio.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/ebs-volume-types.html

Incorretas

Os volumes baseados em SSD são otimizados para workloads de transação envolvendo operações de leitura/gravação frequentes com o tamanho pequeno de E/S, em que o atributo dominante de performance é IOPS.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/ebs-volume-types.html

---

## Pergunta 40

Uma empresa optou por utilizar o Amazon ECS para executar os microsserviços de suas aplicações.

Por meio de qual recurso do serviço ECS as imagens Docker que serão utilizadas em cada contêiner devem ser especificadas?

**Resposta correta:** Por meio da  definição de container (container definition)

**Explicação geral:** Correta

Definições de Contêiner (Container Definitions) são especificações que descrevem como os contêineres devem ser configurados e executados dentro de um serviço de contêiner. Isso inclui informações como a imagem de contêiner a ser usada, portas expostas, variáveis de ambiente, recursos de CPU e memória, entre outros detalhes.

https://docs.aws.amazon.com/pt_br/AmazonECS/latest/developerguide/Welcome.html

Incorretas

Serviços de Contêiner (ECS - Elastic Container Service ou EKS - Elastic Kubernetes Service) são serviços gerenciados pela AWS que facilitam a execução e o escalonamento de contêineres. Eles orquestram a implantação de contêineres em um cluster de servidores EC2 ou em infraestrutura gerenciada pela AWS. Existem dois principais serviços de contêiner na AWS:

Tarefas de Contêiner (Container Tasks)  são unidades de trabalho definidas em um serviço de contêiner que especificam quais contêineres (a partir das definições de contêiner) devem ser executados em um cluster. Uma tarefa pode ser considerada uma instância única de execução de um ou mais contêineres, geralmente agrupados para trabalhar juntos como parte de um serviço.

Você define a configuração de seus contêineres em definições de contêiner. Em seguida, você cria tarefas de contêiner que utilizam essas definições para especificar quais contêineres precisam ser executados juntos. Por fim, essas tarefas de contêiner são implantadas e gerenciadas em serviços de contêiner, que cuidam da alocação de recursos, escalonamento e monitoramento dos contêineres em execução em um cluster.

---

## Pergunta 41

Uma arquiteta de soluções de um e-commerce precisa implementar escalabilidade automática em instâncias de servidores cuja a carga é distribuída por um ELB. Como isso pode ser feito?

Agrupando as instâncias com o Auto Scalling Group e anexando-as ao Route 53

**Resposta correta:** Agrupando as instâncias com o Auto Scalling Group e anexando-as ao ELB

**Explicação geral:** Correta

Quando você usa o Elastic Load Balancing com seu grupo do Auto Scaling, não é necessário registrar suas instâncias do EC2 no balanceador de carga. As instâncias iniciadas pelo grupo do Auto Scaling serão automaticamente registradas no balanceador de carga. Da mesma forma, as instâncias que são terminadas pelo grupo do Auto Scaling terão o registro cancelado automaticamente no balanceador de carga.

Depois de anexar um load balancer ao grupo do Auto Scaling, você poderá configurar o grupo do Auto Scaling para usar métricas do Elastic Load Balancing (como a contagem de solicitações do balanceador de carga da aplicação por destino) para dimensionar o número de instâncias no grupo conforme a demanda flutua.

https://docs.aws.amazon.com/pt_br/autoscaling/ec2/userguide/autoscaling-load-balancer.html

Incorretas

O Security Group é para controlar a entrar e saída de tráfego dentro de sub-redes de uma VPC.

O Route 53 é o DNS global da AWS, utilizado para direcionar o usuário para as diversas regiões, redes e recursos, como um ELB.

---

## Pergunta 42

Uma aplicação em três camadas precisa ser hospedada em uma infraestrutura que inclui uma VPC e sub-redes.

Considerando a segurança e a resiliência dos bancos de dados, qual cenário seria ideal para um Arquiteto de Soluções implementar a camada de dados?

**Resposta correta:** A camada de dados deve ficar em 3 sub-redes privadas.

**Explicação geral:** Correta

Geralmente, as aplicações em 3 camadas são divididas em 3 sub-redes, (front, back e dados).

Para aumentar a segurança, os bancos de dados devem ficam em sub-redes privadas.

Para serem resilientes devem ficar em mais de 1 AZ. Desta maneira, a resposta correta é:

A camada de dados deve ficar em 3 sub-redes privadas.

Incorretas

Sub-redes públicas não são recomendadas para bancos de dados

1 única sub-rede não garante a resiliência da aplicação

---

## Pergunta 43

Uma empresa deseja implementar um chatbot de forma ágil para integrá-lo ao Facebook Messenger. A solução deve utilizar linguagem natural e inteligência artificial.

Como Arquiteto(a) de Soluções, qual serviço você recomendaria?

**Resposta correta:** Amazon Lex

**Explicação geral:** Correta

Amazon Lex V2 é um serviço da AWS para a criação de interfaces de conversa para aplicativos que usam voz e texto. O Amazon Lex V2 fornece a funcionalidade e a flexibilidade avançadas de compreensão de linguagem natural (NLU) e o reconhecimento automático de fala (ASR) para permitir a criação de experiências do usuário altamente envolventes com interações por conversa realistas e a criação de novas categorias de produtos.

https://docs.aws.amazon.com/pt_br/lexv2/latest/dg/what-is.html

Incorretas

O Amazon Polly é um serviço de nuvem que converte texto em fala realista. Você pode usar o Amazon Polly para desenvolver aplicações que aumentam o envolvimento e a acessibilidade. O Amazon Polly oferece suporte a vários idiomas e inclui diversas de vozes realistas, para que você possa criar aplicações compatíveis com fala que funcionam em vários locais e use a voz ideal para os seus clientes.

https://docs.aws.amazon.com/pt_br/polly/latest/dg/what-is.html

O Amazon Kendra é um serviço de pesquisa altamente preciso e inteligente que habilita seus usuários a pesquisarem dados não estruturados e estruturados usando processamento de linguagem natural e algoritmos de pesquisa avançados. Ele retorna respostas específicas para perguntas, proporcionando aos usuários uma experiência próxima à interação com um especialista humano.

https://docs.aws.amazon.com/pt_br/kendra/latest/dg/what-is-kendra.html

O Amazon Comprehend é um serviço de Natural Language Processing (NLP – Processamento de linguagem natural) que usa Machine Learning para obter significados e insights em documentos em texto. Ele identifica o idioma do texto, extrai as frases principais, lugares, pessoas, marcas ou eventos, entende o sentimento em relação a produtos ou serviços e identifica os tópicos principais a partir de uma biblioteca de documentos. A origem desse texto pode ser páginas da Web, feeds de mídia social, e-mails ou artigos.

https://aws.amazon.com/pt/comprehend/faqs/

---

## Pergunta 44

Um arquiteto de soluções precisa definir os tipos de EBS que serão anexados a instâncias EC2 de uma aplicação, provisionadas na mesma AZ.

Qual é o tipo que permite que mais de uma instância trabalhe com o mesmo disco?

**Resposta correta:** SSD IOPS

**Explicação geral:** Correta

Os volumes SSD provisionados com IOPS (Input/Output Operations Per Second) na AWS podem ser compartilhados entre várias instâncias na mesma Zona de Disponibilidade (AZ). Isso significa que você pode anexar um volume SSD provisionado a mais de uma instância na mesma AZ, permitindo que múltiplas instâncias acessem e utilizem o mesmo volume para armazenamento de dados. Isso é útil em cenários onde você precisa compartilhar dados entre instâncias ou quando deseja aumentar a capacidade de E/S disponível para suas instâncias sem a necessidade de provisionar um volume separado para cada uma delas. No entanto, é importante considerar as limitações de desempenho e a possibilidade de conflitos de acesso aos dados ao compartilhar um volume entre várias instâncias.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/ebs-volume-types.html

Incorretas

Volumes de propósito geral SSD GP2 e GP3 e HDD  só podem ser anexados a uma única instância.

https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/ebs-volume-types.html

---

## Pergunta 45

O Amazon Lex permite a criação de interfaces para chatbots para interação através de áudio ou texto para atender diversas demandas de negócio.

No que diz respeito à ideia de intenção , quais são os seus principais atributos? (selecione 3 alternativas)

Alias

**Respostas corretas:**
- **Nome da intenção**
- **Como cumprir a ação**
- **Enunciados de amostra**

**Explicação geral:** Correta

O Amazon Lex é um serviço da AWS para a criação de interfaces de conversa para qualquer aplicativo que usa voz e texto. Com o Amazon Lex, o mesmo mecanismo de conversa da plataforma do Amazon Alexa agora está disponível para todos os desenvolvedores, permitindo que você crie chatbots sofisticados em linguagem natural em aplicativos novos e existentes

Principais terminologias:

Bot executa tarefas automatizadas, como pedir uma pizza, reservar um hotel, encomendar flores e assim por diante. Um bot do Amazon Lex V2 possui recursos de reconhecimento automático de voz (ASR) e compreensão de linguagem natural (NLU). Os bots do Amazon Lex V2 podem compreender entrada do usuário fornecidas por texto ou fala e conversar com linguagem natural.

Idioma — Um bot pode conversar em um ou mais idiomas. Cada idioma é independente dos outros

Intenção — Uma intenção representa uma ação que o usuário deseja executar.  Para cada intenção, forneça as seguintes informações obrigatórias:

-Nome da intenção — Um nome descritivo para a intenção

-Enunciados de amostra — Como um usuário pode transmitir a intenção

-Como cumprir a intenção — Como você deseja cumprir a intenção depois que o usuário fornecer as informações necessárias.

Slot — Uma intenção pode exigir zero ou mais slots ou parâmetros. Você adiciona slots como parte da configuração de intenção. Em tempo de execução, o Amazon Lex V2 solicita ao usuário valores de slot específicos.

Incorretas

Idioma, Slot, Tipo de Slot, Versão e Alias são características dos Bots não ações de intenção.

Slots são parâmetros utilizado para delimitar o que é pedido.

Versão é uma snapshot para manter configurações diferentes do bot no ciclo de desenvolvimento.

Alias é um ponteiro para uma versão que pode ser divulgada para um cliente ou processo, permitindo um melhor controle sobre as evoluções.

https://docs.aws.amazon.com/pt_br/lexv2/latest/dg/how-it-works.html

---

## Pergunta 46

Como um Arquiteto de Soluções pode de forma segura configurar uma instância EC2 em uma sub-rede privada para realizar o download automático de atualizações de software da Internet?

**Resposta correta:** Utilizando um gateway NAT

**Explicação geral:** Correta

O gateway NAT desempenha um papel fundamental em ambientes de rede ao permitir que instâncias localizadas em sub-redes privadas estabeleçam conexões com serviços externos, como a internet, sem permitir que esses serviços iniciem conexões de volta para as instâncias. Isso é alcançado ao associar o endereço IP público do NAT às instâncias da sub-rede privada, ocultando efetivamente os endereços privados dessas instâncias. O NAT age como intermediário, traduzindo os endereços internos para o endereço público do NAT durante a comunicação externa. Essa abordagem oferece uma camada adicional de segurança, limitando a capacidade de iniciativa externa em relação às instâncias da sub-rede privada, proporcionando assim um ambiente mais controlado e seguro.

https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/vpc-nat-gateway.html

Incorretas

O Gateway de Internet é para permitir o acesso da Internet para a VPC.

O endpoint de interface serve como um ponto de entrada para o tráfego destinado a um serviço pertencente à AWS ou pertencente a um cliente ou parceiro da AWS, serviços que se integram ao AWS PrivateLink.

O endpoint de gateway é serve como um ponto de entrada para o tráfego destinado para uma rota especificada na tabela de rotas que é usado para tráfego destinado ao Amazon S3 ou ao DynamoDB.

---

## Pergunta 47

O Amazon Kendra é um serviço que indexa dados de diversas origens e permite que os seus usuários busquem tais informações através de linguagem natural.

Quais tipos de arquivos não estruturados podem ser utilizados por este serviço?

(Selecione 3 alternativas)

**Respostas corretas:**
- **Microsoft PowerPoint apresentações**
- **Arquivos HTML**
- **Documentos do Microsoft Word**

**Explicação geral:** Correta

O Amazon Kendra é um serviço de pesquisa altamente preciso e inteligente que habilita seus usuários a pesquisarem dados não estruturados e estruturados usando processamento de linguagem natural e algoritmos de pesquisa avançado em diversas fontes de dados, oferece suporte para dados não estruturados e parcialmente estruturados nos formatos .html, MS Office (.doc, .ppt), PDF e texto.

Um índice pode incluir texto estruturado e não estruturado:

Texto estruturado

Perguntas frequentes e respostas

Texto não estruturado

Arquivos HTML

Microsoft PowerPoint apresentações

Documentos do Microsoft Word

Documentos de texto sem formatação

PDFs

https://aws.amazon.com/pt/kendra/faqs/

Incorretas

O serviço para extrair informações de imagens é o Amazon Rekognition.

Caso seja necessário é possível combinar os dois serviços em alguma solução.

https://aws.amazon.com/pt/rekognition/

---

## Pergunta 48

Ao implementar um microsserviço do ECS em produção, uma equipe de desenvolvimento identificou um problema de falta de permissão entre os serviços, resultando na inoperância do acesso ao DynamoDB.

Como essa questão pode ser resolvida?

**Resposta correta:** Com a liberação dos acessos nas Tarefas (Task Roles)

**Explicação geral:** Correta

Permissões são atribuídas pelas TasK Roles.

Serviços (services) são utilizadas para gerenciar as permissões de serviços aos containeres.

Um serviço do Amazon ECS permite executar e manter simultaneamente um número especificado de instâncias de uma definição de tarefa em um cluster do Amazon ECS. Se qualquer uma das tarefas apresentar falha ou for interrompida por qualquer motivo, o programador de serviço do Amazon ECS iniciará outra instância da sua definição de tarefa para substitui-la a fim de manter o número desejado de tarefas no serviço.

https://docs.aws.amazon.com/pt_br/AmazonECS/latest/developerguide/Welcome.html

Incorretas

Definições de Tarefas são agrupamentos de mais de um contêineres, é onde se define a quantidade de contêineres que deverá ser mantido para um microsserviço.

Roles são utilizadas para a liberação entre serviços, entretanto, para o ECS é necessário o uso das Task Roles para as permissões serem replicadas para todos os contêineres.

---

## Pergunta 49

Uma rede social precisa incluir um mecanismo que impeça os usuários de publicarem imagens com conteúdo inapropriado na plataforma.

Qual serviço pode ser utilizado na solução?

**Resposta correta:** Amazon Rekognition

**Explicação geral:** Correta

O Amazon Rekognition é um serviço que facilita a adição de análises visuais avançadas aos aplicativos.

Para imagem é um serviço de reconhecimento que detecta objetos, cenas e faces, extrai texto, reconhece celebridades e identifica conteúdo impróprio em imagens. Ele permite pesquisar e comparar faces, usa modelos de redes neurais profundas para detectar e rotular milhares de objetos e cenas em imagens.

https://aws.amazon.com/pt/rekognition/

Incorretas

O Amazon Polly é um serviço de nuvem que converte texto em fala realista. Você pode usar o Amazon Polly para desenvolver aplicações que aumentam o envolvimento e a acessibilidade. O Amazon Polly oferece suporte a vários idiomas e inclui diversas de vozes realistas, para que você possa criar aplicações compatíveis com fala que funcionam em vários locais e use a voz ideal para os seus clientes

https://docs.aws.amazon.com/pt_br/polly/latest/dg/what-is.html

Amazon SageMaker é um serviço de Machine Learning totalmente gerenciado. Com o SageMaker, cientistas de dados e desenvolvedores podem criar e treinar modelos de Machine Learning com rapidez e facilidade e, depois, implantá-los diretamente em um ambiente hospedado pronto para produção

https://docs.aws.amazon.com/pt_br/sagemaker/latest/dg/whatis.html

Amazon Images não é um serviço válido, o serviço mais próximo é o Amazon Machine Image (AMI) que não tem relação alguma a processamento de arquivos de imagens.  Uma Imagem de máquina da Amazon (AMI) é uma imagem suportada e mantida pela AWS que fornece as informações necessárias para iniciar uma instância de EC2.

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html

---

## Pergunta 50

Um arquiteto de soluções necessita filtrar os dados transmitidos pelo Kinesis para segmentar um público-alvo em tempo real para uma campanha de vendas.

Qual é o procedimento para realizar essa tarefa?

**Resposta correta:** Configurar um pipeline no Kinesis Data Analytics, criar uma aplicação SQL para processamento e definir destinos para os dados resultantes.

**Explicação geral:** Correta

Para filtrar e segmentar dados do Kinesis em tempo real para uma campanha de vendas, o arquiteto de soluções deve configurar um pipeline no Kinesis Data Analytics, criar uma aplicação SQL para processamento e definir destinos para os dados resultantes. Essa abordagem permite uma análise eficiente e contínua dos dados em streaming.

https://aws.amazon.com/pt/kinesis/data-analytics/getting-started/?nc=sn&loc=4

Incorretas

O Athena faz query em arquivos já armazenados no S3.

o AWS Kinesis não é uma ferramenta nativamente compatível com GraphQL. O Amazon Kinesis é um serviço da AWS que facilita a coleta, processamento e análise de dados em tempo real, geralmente usado para ingestão de dados de streaming. O GraphQL, por outro lado, é uma linguagem de consulta para APIs e não é diretamente relacionado ao Kinesis.

---

## Pergunta 51

Uma empresa pretende formar uma equipe de MLOps (Machine Learning Operations) para instruir cientistas de dados e desenvolvedores nas melhores práticas e ferramentas da área.

Qual serviço proporciona ferramentas para criar, treinar e implantar modelos de machine learning e pode ser utilizado por essa equipe?

**Resposta correta:** Amazon SageMaker

**Explicação geral:** Correta

O Amazon SageMaker é um serviço de Machine Learning totalmente gerenciado, onde cientistas de dados e desenvolvedores podem criar e treinar modelos de Machine Learning com rapidez e facilidade e, depois, implantá-los diretamente em um ambiente hospedado pronto para produção. O serviço oferece opções flexíveis de treinamento distribuído que se ajustam a fluxos de trabalho específicos. Implante um modelo em um ambiente seguro e escalável, inicie-o com alguns cliques no SageMaker Studio ou no console do SageMaker.

https://docs.aws.amazon.com/pt_br/sagemaker/latest/dg/whatis.html

Incorretas

Kubernetes é um serviço utilizado para orquestração de contêineres.

Kendra é um serviço que utiliza aprendizado de máquina para permitir que usuário realizem buscas através de linguagem natural em diversas fontes de informação de uma organização.

Polly é um serviço que utiliza aprendizado de máquina para transformar textos em fala realistas.

---

## Pergunta 52

Uma arquiteta de soluções deve projetar uma infraestrutura resiliente para facilitar o acesso de usuários a um website de três camadas (front-end, back-end e dados) em uma VPC com três Zonas de Disponibilidade (AZs).

O que deve ser ponderado ao incluir o Internet Gateway nesta arquitetura?

**Resposta correta:** O Internet Gateway é regionalmente resiliente, desta forma, só será necessário a inclusão de 1 serviço deste no desenho.

**Explicação geral:** Correta

Considerando a qualidade resiliência, cada serviço da AWS possui um tipo: AZ resilientes, Regionalmente resiliente, Globalmente resilientes. o Internet Gateway se enquadra na resiliência regional, é necessário apenas 1 para a VPC toda, para atender as 3 AZs.

---

## Pergunta 53

Com o objetivo de aprimorar a performance e segurança de uma aplicação acessada globalmente, um Arquiteto de Soluções optou por replicar os objetos de um bucket para buckets em diferentes regiões.

Como é possível realizar a cópia e a sincronização automática de buckets distribuídos globalmente?

**Resposta correta:** Ativando o Amazon S3 Cross-Region Replication (CRR) no bucket de origem e configurando as regras de replicação para os buckets de destino em diferentes regiões.

**Explicação geral:** Correta

O Amazon S3 Cross-Region Replication (CRR) é uma funcionalidade que permite replicar automaticamente objetos entre buckets do Amazon S3 localizados em diferentes regiões geográficas. Ao ativar o CRR para um bucket de origem, você pode configurar regras de replicação para determinar quais objetos devem ser copiados e para quais buckets de destino em outras regiões eles devem ser replicados. Essa ferramenta é essencial para garantir a redundância e a disponibilidade dos dados, pois mantém cópias dos objetos em várias localidades, facilitando a recuperação de dados em caso de falha em uma região específica.

https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/replication.html

Incorretas

Você pode usar o recurso Notificações de eventos do S3 para receber notificações quando determinados eventos acontecerem no bucket do S3.

SRR é a replicação para a mesma região, usada para copiar objetos entre buckets do Amazon S3 na mesma Região.

A AWS Transfer Family escala com segurança as transferências recorrentes de arquivos business-to-business para os serviços de armazenamento da AWS usando os protocolos SFTP, FTPS, FTP e AS2.

---

## Pergunta 54

Uma empresa escolheu o AWS Transfer Family para gerenciar, automatizar e monitorar trocas de arquivos com um parceiro de negócio.

Quais protocolos podem ser utilizados com este serviço? (selecione 3 alternativas)

**Respostas corretas:**
- **FTPS**
- **SFTP**
- **FTP**

**Explicação geral:** Correta

O AWS Transfer Family oferece suporte gerenciado à transferência de arquivos usando SFTP, AS2, FTPS e FTP diretamente de/para o Amazon S3 ou o Amazon EFS. Você pode migrar, automatizar e monitorar fluxos de trabalho de transferência de arquivos de forma transparente, mantendo as configurações atuais do lado do cliente para autenticação, acesso e firewalls. Ou seja, nada muda para seus clientes, parceiros e equipes internas ou suas aplicações.

https://docs.aws.amazon.com/pt_br/transfer/?id=docs_gateway

Incorretas

TLS e SSL são protocolos de segurança.

---

## Pergunta 55

Para atender requisitos de resiliência e performance, um arquiteto de soluções precisa buscar maneiras de organizar instâncias EC2 das cargas de trabalho da sua empresa. Sobre os grupos de posicionamento de instâncias, quais são os tipos existentes? (selecione 3 alternativas)

**Respostas corretas:**
- **Partition**
- **Cluster**
- **Spread**

**Explicação geral:** Correta

Cluster – agrupa instâncias em uma zona de disponibilidade a fim de otimizar a performance.

Disseminar (Spread) – posiciona estritamente um pequeno grupo de instâncias por hardware subjacente distinto a fim de reduzir falhas correlacionadas.

Partição – distribui instâncias entre partições lógicas, de tal modo que instâncias em uma partição não compartilhem o hardware subjacente com grupos de instâncias em diferentes partições. Essa estratégia é normalmente usada por grandes workloads distribuídas e replicadas, como Hadoop, Cassandra e Kafka.

Incorretas

Shard e Stream estão relacionados ao Kinesis.

Shard é uma sequência de registros de dados identificada de forma exclusiva em um streaming. Um stream é composto de um ou mais shards, sendo que cada um deles fornece uma unidade fixa de capacidade.

---

## Pergunta 56

Uma startup de cartões de crédito tem sido frequentemente alvo de fraudes online. Não há profissionais em sua equipe com experiência em processos antifraude.

O que pode ser implementado para prevenir essa situação, mesmo na ausência do conhecimento antifraude necessário?

**Resposta correta:** A criação, implantação e gerenciamento de modelos de detecção de fraude com o Amazon Fraud Detector

**Explicação geral:** Correta

O Amazon Fraud Detector é um serviço gerenciado que facilita a identificação de atividades online potencialmente fraudulentas, como a fraude de pagamento online e a criação de contas falsas, com ele é possível criar, implantar e gerenciar modelos de detecção de fraude sem experiência anterior em machine learning (ML). https://aws.amazon.com/pt/fraud-detector/faqs/

Incorretas

O Sage Maker é uma plataforma completa para a implementação de aprendizagem de máquina, com ele é possível criar, implantar e gerenciar modelos para diversas necessidades de negócio, entretanto, como a pergunta apresentou um cenário onde não há experiência com ML, a recomendação é que se utiliza o Fraud Detector que já tem modelos consistente e validados pela AWS.

O  Macie é um serviço de segurança e privacidade de dados totalmente gerenciado que usa machine learning e correspondência de padrões para descobrir e proteger seus dados confidenciais na AWS.

O  Inspector é um serviço automatizado de gerenciamento de vulnerabilidade que verifica continuamente as workloads da AWS em busca de vulnerabilidades de software e exposição não intencional à rede.

---

## Pergunta 57

Um(a) arquiteto(a) de soluções deve desenvolver um plano de backup para uma organização. Planos de backup consistem em uma ou mais regras de backup.

Quais características devem compor cada uma dessas regras? (selecione 4 alternativas)

**Respostas corretas:**
- **O cofre de backups onde serão colocados os pontos de recuperação criados**
- **A frequência de backup (RPO, ou objetivo de ponto de recuperação) e a janela de backup**
- **O ciclo de vida que especifica quando fazer a transição do backup de um nível de armazenamento para outro e quando expirar o ponto de recuperação**
- **As etiquetas a serem adicionadas aos backups no momento da criação**

**Explicação geral:** Correta

Um plano de backup é uma expressão de política que define quando e como você quer fazer backup de recursos da AWS, como tabelas do DynamoDB ou sistemas de arquivos do EFS. Você atribui recursos a planos de backup, e o AWS Backup fará e reterá backups automaticamente para esses recursos de acordo com o plano de backup.

Os planos de backup são compostos de uma ou mais regras de backup. Cada regra de backup é composta de

1) uma programação de backup, que inclui a frequência de backup (RPO, ou objetivo de ponto de recuperação) e a janela de backup;

2) uma regra de ciclo de vida que especifica quando fazer a transição do backup de um nível de armazenamento para outro e quando expirar o ponto de recuperação;

3) o cofre de backups onde serão colocados os pontos de recuperação criados; e

4) as etiquetas a serem adicionadas aos backups no momento da criação.

Por exemplo, um plano de backup pode conter uma “regra de backup diário” e uma “regra de backup mensal”. A regra diária faz backup dos recursos todos os dias à meia-noite e mantém os backups por um mês. A regra mensal faz backup uma vez por mês no início de cada mês e retém os backups por um ano.

https://aws.amazon.com/pt/backup/faqs/?nc=sn&loc=6

Incorretas

O serviço de criptografia que será utilizado para os dados em trânsito e

O serviço de criptografia que será utilizado para os dados em repouso

Não compõe as regras.

---

## Pergunta 58

Um arquiteto de soluções precisa calcular quantas unidades de capacidade de leitura fortemente consistente serão necessárias para persistir um item de 20KB por segundo no DynamoDB.

Qual é a quantidade de RCUs correta?

**Resposta correta:** 20 RCU

**Explicação geral:** Correta

Cada RCU é capaz de ler fortemente consistente 1 KB, desta forma, para a leitura de 20KB por segundo serão necessárias 20 RCU.

Essas unidades são utilizadas no faturamento do serviço e devem ser calculadas no desenho das tabelas e das aplicações, pois são consideradas na soma dos bytes das chaves dos itens.

https://docs.aws.amazon.com/pt_br/amazondynamodb/latest/developerguide/HowItWorks.ReadWriteCapacityMode.html

Incorretas

As demais opções apresentam valores que não correspondem ao 1 RCU para 1 KB consumidas nas leituras fortemente consistentes.

Nota:

O DynamoDB trabalha com

três tipos de leitura: eventualmente consistente, fortemente consistente e transacional.

O tipo padrão é o eventualmente consistente onde 1 RCU pode processar até 4KB.

Para a leitura fortemente consistente 1 RCU pode processar até 1KB.

Para a leitura transacional 1 RCU pode processar até 500MB.

dois tipos de gravação:

Para gravação 1 WCU pode processar até 1 KB

Para gravação transacional 1 WCU pode processar até 500MB.

---

## Pergunta 59

Com relação a resiliência, quais serviços sāo considerados globalmente resilientes? (selecione 3 alternativas)

Internet Gateway

Nat Gateway

**Respostas corretas:**
- **DynamoDB**
- **S3**
- **Route53**

**Explicação geral:** Correta

Esses três serviços ficam na zona pública da AWS e podem ser considerados globalmente resilientes e o gerenciamento é feito totalmente pela AWS.

Incorretas

O Internet Gateway é regionalmente resiliente.

O Nat Gateway é AZ resiliente.

---

## Pergunta 60

Um arquiteto de soluções configurou uma VPC com 12 sub-redes para hospedar uma aplicação em 3 camadas distintas: front-end, back-end e banco de dados.

Como é possível definir as regras para direcionamento de tráfego de dados dentro dessa rede?

**Resposta correta:** Acesse o Console da AWS, navegue até o serviço VPC, selecione a sub-rede desejada e configure as Tabelas de Rotas (Route Tables) de rotas associada.

**Explicação geral:** Correta

Uma tabela de rotas é um componente essencial na configuração de uma rede na AWS, pois contém um conjunto de regras, chamadas de rotas, que determinam para onde o tráfego de rede é direcionado. Ela atua como um mecanismo de decisão, decidindo como os pacotes de dados devem ser encaminhados dentro da infraestrutura da VPC. Essas rotas podem direcionar o tráfego para sub-redes específicas dentro da VPC, para o gateway da internet, para uma conexão VPN ou Direct Connect, ou até mesmo para um serviço AWS, como um Elastic Load Balancer. Em resumo, a tabela de rotas é fundamental para controlar e direcionar o tráfego de rede dentro da VPC, garantindo conectividade eficiente e segura entre os recursos da AWS e a internet ou outros serviços externos.

https://docs.aws.amazon.com/pt_br/vpc/latest/userguide/VPC_Route_Tables.html

Incorretas

Um gateway da Internet é um componente da VPC horizontalmente dimensionado, redundante e altamente disponível que permite a comunicação entre a VPC e a Internet.

Uma lista de controle de acesso à rede (NACL) é uma camada opcional de segurança para a suas subredes.

---

## Pergunta 61

Um arquiteto de soluções precisa implementar uma infraestrutura econômica e resiliente em 5 AZs. Num cenário onde duas AZs fiquem indisponíveis, qual quantidade de instâncias por AZ é a mais adequada para que a aplicação continue operando com o mínimo de 10 instâncias?

10; 10; 10; 10; 10

**Resposta correta:** 4; 4; 4; 4; 4

**Explicação geral:** Correta

4;4;4;4;4 = 20

20 -4 - 4 = 12 - Essa é opção que mantem no mínimo 10, da forma mais econômica.

Incorretas

3;3;3;3;3 = 15

15 - 3- 3 = 9 - Não atinge o requisito mínimo de 10

5;5;5;5;5 = 25

25 - 5 - 5 = 15 - Atende, mas ultrapassa o necessário e aumenta o custo

10;10;10;10;10 = 50

50 - 10 - 10 = 30 - Atende, mas ultrapassa, e muito,  o necessário e aumenta o custo

---

## Pergunta 62

Uma empresa necessita estabelecer um repositório centralizado e seguro para armazenar todos os seus dados, os quais serão acessados por meio de um catálogo de dados, serviços analíticos e machine learning.

Com qual serviço esse repositório pode ser implementado?

**Resposta correta:** AWS Lake Formation

**Explicação geral:** Correta

O AWS Lake Formation é um serviço que facilita a configuração de um data lake seguro em dias. Um data lake é um repositório centralizado, administrado e seguro que armazena todos os seus dados, tanto em sua forma original quanto preparados para análise. Depois que os dados são carregados no data lake, você precisa conceder acesso refinado aos conjuntos de dados e auditar o acesso ao longo do tempo em uma ampla gama de ferramentas e serviços de análise e machine learning (ML).

https://aws.amazon.com/pt/lake-formation/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc

Incorretas

O SageMaker é um serviço utilizado para criar, treinar, implantar e gerenciar modelos de machine learning.

O RDS é um serviço para implementar mecanismos de bancos de dados relacionais.

O Glue é um serviço para ETL, Extração, Transformação e Carga de Dados.

---

## Pergunta 63

Uma aplicação utiliza o Amazon Kinesis para coletar dados de um website e gerar insights de campanha de vendas em tempo real.

Em um pico de acessos ao website com uma taxa de transferência de 100 MB por segundo, quantos shards um Arquiteto de Soluções deve criar?

**Resposta correta:** 50

**Explicação geral:** Correta

A capacidade de um shard no Amazon Kinesis é medida em termos de throughput, expresso em unidades de shard. Cada shard em um stream do Amazon Kinesis tem uma capacidade máxima de 1.000 registros por segundo para gravação ou até 2 MB por segundo. Essa capacidade é compartilhada entre todas as operações de gravação e leitura no shard.

Em resumo, a capacidade de um shard do Kinesis é dimensionada para suportar um número máximo de registros e uma quantidade máxima de dados por segundo. Se você precisar de mais capacidade, pode adicionar mais shards ao seu stream, já que a capacidade é distribuída entre os shards do stream.

https://docs.aws.amazon.com/pt_br/kinesisvideostreams/latest/dg/what-is-kinesis-video.html

---

## Pergunta 64

Alguns aplicativos de uma organização têm enfrentado problemas de lentidão devido à elevada latência entre os usuários finais e os serviços de computação e armazenamento alocados em zonas de disponibilidade remotas.

Que medida um Arquiteto de Soluções deveria sugerir para aprimorar o desempenho desses aplicativos?

**Resposta correta:** migrar os serviços de computação e armazenamento para a AWS Local Zones

**Explicação geral:** Correta

As Zonas locais (local zones) da AWS permitem que você utilize alguns serviços, como os de computação e armazenamento, em data centers mais perto dos usuários. Assim, eles têm acesso de baixíssima latência aos aplicativos executados no local. As Zonas também são conectadas à região principal por meio de uma rede privada de banda larga muito alta e redundante da Amazon, permitindo que os aplicativos que são executados nas Zonas locais tenham acesso rápido, seguro e fácil aos demais serviços da AWS.

https://aws.amazon.com/pt/about-aws/global-infrastructure/localzones/

Incorretas

O CloudFront melhora a latência e performance na entrega de conteúdo fazendo cache de arquivos e dados em data centers em data centers próximos aos usuários.

Migrar para On premise seria possível através do uso do Outpost, que permitiria a implementação de serviços no seu próprio data center. Neste plano, seus usuários só teriam o benefício se estivesse próximos ao seu data center próprio e implementação seria complexa. Como a questão informa que você não tem data center próprio, essa opção é incorreta.

O Saving Plans é um modelo de pagamento de uso de instâncias

---

## Pergunta 65

Um arquiteto de soluções precisa definir o serviço onde será processada uma carga de trabalho de classificação de clientes (AAA, BBB, CCC) para concessão de crédito.

Sabendo que a estimativa de tempo de processamento esteja entre 20 e 60 minutos, todos os serviços podem ser utilizados, EXCETO?

**Resposta correta:** Lambda

**Explicação geral:** Correta

O tempo limite de execução padrão para uma função do AWS Lambda é de 15 minutos, o que pode limitar sua viabilidade em soluções que requerem tempos de execução mais longos. Isso ocorre porque o Lambda é mais adequado para tarefas de curta duração e respostas rápidas. Quando uma função excede o tempo limite de 15 minutos, ela é encerrada automaticamente pelo serviço. Portanto, em casos onde são necessários tempos de execução mais longos, outras soluções devem ser consideradas, como serviços EC2 ou contêineres gerenciados, que permitem tempos de execução mais flexíveis e prolongados.

https://docs.aws.amazon.com/pt_br/lambda/latest/dg/lambda-runtimes.html

Incorretas

Os demais serviços não possuem restrições em relação ao tempo, como o Lambda.

---
