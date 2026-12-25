# Solutions Architect Associate (SAA-C03) - 6 - Resultados

> **Resumo:** Tentativa 1 Todos os domínios Todos os domínios · 65 todos · 2 correto · 2 incorreto · 61 ignorado

## Pergunta 1

Um Arquiteto de Soluções precisa desacoplar o processo de pagamento de um e-commerce para garantir que os serviços possam ser executados de forma independente e escalável. Como a ordem exata das mensagens não é crucial para o funcionamento do sistema, a solução deve ser eficiente e otimizada para entrega confiável de mensagens.

Como ele deve implementar essa solução?

**Resposta correta:** Configurar o Amazon SQS Standard Queue para processar mensagens de pagamento de forma assíncrona, garantindo alta escalabilidade e entrega confiável sem ordem exata.

**Explicação:** O Amazon SQS Standard Queue é projetado para desacoplar serviços com entrega confiável e escalabilidade, sendo ideal para sistemas em que a ordem exata das mensagens não é necessária.

**Explicação geral:** Amazon SQS Standard Queue permite desacoplar processos com alta escalabilidade, processamento assíncrono e entrega confiável de mensagens, mesmo sem ordem garantida. Essa solução é eficiente para e-commerces que precisam gerenciar mensagens de pagamento de forma independente, garantindo resiliência e otimizando custos operacionais. Amazon SQS

---

## Pergunta 2

Um Arquiteto de Soluções está projetando a infraestrutura de um jogo multiplayer em tempo real que exige alta performance e baixa latência, mesmo que a resiliência seja sacrificada. A aplicação requer comunicação constante e rápida entre servidores próximos para sincronização dos dados.

Qual estratégia de posicionamento de instâncias EC2 deve ser implementada para atender a esses requisitos?

**Resposta correta:** Implementar posicionamento em Cluster

**Explicação:** A estratégia de Cluster posiciona as instâncias EC2 fisicamente próximas dentro de uma única zona de disponibilidade. Isso permite aproveitar conexões de rede otimizadas para alta largura de banda e baixa latência, atendendo aos requisitos do jogo em tempo real. Contudo, essa configuração sacrifica a resiliência, pois uma falha na zona de disponibilidade pode impactar todas as instâncias.

**Explicação geral:** A melhor estratégia para priorizar alta performance e baixa latência é o posicionamento em Cluster, que agrupa instâncias EC2 na mesma zona de disponibilidade, permitindo comunicação de alta velocidade e largura de banda. Embora essa configuração comprometa a resiliência devido à dependência de uma única zona, ela é ideal para jogos em tempo real. Outras opções, como Partition e Spread, priorizam resiliência em detrimento de performance, enquanto Shard não é uma estratégia de posicionamento.

AWS EC2 - Posicionamentos

---

## Pergunta 3

O arquiteto de soluções de uma empresa determinou que todas as aplicações devem se comunicar de maneira assíncrona para aumentar a tolerância a falhas. Como parte da solução, foi decidido utilizar o Amazon SQS para implementar o sistema de mensageria.

Quais alternativas indicam os principais tipos de filas de origem disponíveis no SQS? (Selecione 2 opções)

**Respostas corretas:**
- **FIFO (Primeira que entra, primeira que sai)**
  - *Explicação:* As filas FIFO são projetadas para garantir a entrega ordenada das mensagens, garantindo que cada mensagem seja processada uma única vez.
- **Standard (Padrão)**
  - *Explicação:* As filas padrão oferecem alta escalabilidade e baixa latência, permitindo que as mensagens sejam entregues pelo menos uma vez, mas sem garantia de ordem.

**Explicação geral:** O Amazon SQS oferece dois principais tipos de filas de origem para atender diferentes casos de uso:

Standard (Padrão): projetada para cargas de trabalho que exigem alta taxa de transferência e baixa latência, permitindo entregas fora de ordem.

FIFO (First-In-First-Out): ideal para cenários em que a ordem e o processamento único são críticos, como transações financeiras ou ordens de compra.

Outras opções, como dead-letter queues e delay queues, são funcionalidades que complementam as filas, mas não são tipos principais. A escolha entre filas padrão e FIFO depende da necessidade de escalabilidade e requisitos de ordem no sistema.

Amazon SQS - Filas FIFO

Amazon SQS - Filas Padrão

Dead-letter queues no Amazon SQS

Configuração de delay em filas do SQS

---

## Pergunta 4

Uma empresa utiliza o Security Group para controlar o tráfego de entrada e saída de suas instâncias EC2, adicionando uma camada de proteção à rede.

O que um Arquiteto de Soluções deve realizar para modificar o comportamento padrão desse serviço?

**Resposta correta:** Deve configurar o Security Group para permitir o tráfego de dados, adicionando regras explícitas para portas e protocolos necessários.

**Explicação:** O comportamento padrão dos Security Groups é negar todo o tráfego até que regras explícitas sejam configuradas para permitir conexões específicas. Eles funcionam como firewalls virtuais para instâncias.

**Explicação geral:** Os Security Groups atuam como firewalls virtuais associados a instâncias EC2, permitindo apenas o tráfego explicitamente autorizado. Por padrão, todo o tráfego de entrada é bloqueado e o tráfego de saída é permitido. Para modificar esse comportamento, o arquiteto deve criar regras de permissão específicas para portas, protocolos e IPs. Diferente das Network ACLs, que oferecem maior granularidade e permitem "bloquear" tráfego, os Security Groups funcionam apenas com regras de "permitir", sendo ideais para proteger instâncias individualmente.

Security Groups no Amazon EC2

Network ACLs vs Security Groups

---

## Pergunta 5

Uma empresa está desenvolvendo uma aplicação que utiliza Amazon SQS para gerenciar a troca de mensagens entre seus microsserviços. O sistema possui dois tipos de processamento de mensagens:

Processamento assíncrono: mensagens que não exigem processamento em ordem específica e podem ser consumidas em paralelo por várias instâncias.

Processamento ordenado: mensagens que precisam ser processadas estritamente na ordem em que foram enviadas para garantir a consistência do sistema.

O Arquiteto de Soluções precisa implementar uma arquitetura que atenda aos dois tipos de processamento utilizando Amazon SQS.

Como ele deve configurar as filas para atender a esses requisitos?

**Resposta correta:** Configurar uma fila padrão para o processamento assíncrono e uma fila FIFO para o processamento ordenado.

**Explicação:** A fila padrão é ideal para processamento assíncrono, permitindo alta taxa de transferência e paralelismo, enquanto a fila FIFO é essencial para mensagens que exigem processamento em ordem, garantindo consistência no sistema.

**Explicação geral:** A configuração ideal para este cenário envolve o uso de uma fila padrão e uma fila FIFO. A fila padrão é projetada para casos em que mensagens não precisam ser processadas em ordem, permitindo alta taxa de transferência e paralelismo. Já a fila FIFO garante que mensagens sejam processadas exatamente na ordem em que foram enviadas, essencial para cenários onde a consistência e o sequenciamento são críticos. Essa abordagem permite atender aos dois requisitos de forma eficiente e escalável. Amazon SQS - Standard and FIFO Queues

---

## Pergunta 6

Uma empresa utiliza o serviço DynamoDB para um sistema crítico e precisa implementar um processo de auditoria que envie notificações por e-mail à equipe de Conformidade sempre que ocorrer qualquer alteração em uma tabela de parâmetros.

Quais funcionalidades do serviço devem ser ativadas e implementadas para atender a essa exigência? (Selecione 2 opções)

**Respostas corretas:**
- **Configurar Triggers para invocar uma função AWS Lambda que processe os eventos do DynamoDB Streams e envie notificações.**
  - *Explicação:* Os Triggers permitem integrar uma função AWS Lambda ao DynamoDB Streams. Essa função pode processar os eventos capturados e enviar notificações por e-mail usando serviços como Amazon SES ou Amazon SNS.
- **Habilitar DynamoDB Streams para capturar todas as alterações realizadas na tabela e gerar eventos para processar essas alterações.**
  - *Explicação:* O DynamoDB Streams captura eventos de inserção, atualização ou exclusão na tabela e fornece esses eventos para processamento em tempo real, o que é essencial para monitorar alterações.

**Explicação geral:** Para implementar um processo de auditoria no DynamoDB, o uso de DynamoDB Streams e Triggers é a abordagem mais eficiente. O Streams captura eventos de alteração na tabela, como inserções, atualizações ou exclusões. Esses eventos podem acionar uma função AWS Lambda configurada como Trigger, que processa os eventos e envia notificações para a equipe de Conformidade. Alternativas como Query e Scan são ineficientes e inadequadas para auditoria em tempo real, enquanto o DAX não é relevante para monitoramento de alterações.

Amazon DynamoDB Streams

---

## Pergunta 7

Uma empresa possui um sistema que coleta arquivos de vídeo gerados localmente e faz upload para um bucket do Amazon S3. Os arquivos de vídeo variam entre 50 GB e 100 GB de tamanho, e a conexão de rede frequentemente apresenta interrupções e baixa largura de banda, causando falhas nos uploads. Um arquiteto de soluções foi consultado para projetar uma solução que otimize o envio e minimize as falhas sem sobrecarregar o sistema local.

Qual solução atenderá a esses requisitos?

**Resposta correta:** Implementar o Multipart Upload diretamente no Amazon S3 para fazer o upload em partes menores, retomando os uploads em caso de falha.

**Explicação:** Essa é a solução correta. O Multipart Upload divide os arquivos em partes menores e permite retomar o upload em caso de falhas, reduzindo o impacto de interrupções na conexão de rede. Além disso, é nativo do S3, otimizando o processo sem custos adicionais significativos.

**Explicação geral:** O Multipart Upload do Amazon S3 é a solução ideal para cenários de uploads de arquivos grandes com conexões instáveis. Ele divide os arquivos em partes menores, permitindo retomar o upload em caso de falhas sem reiniciar o processo. Outras soluções, como Transfer Acceleration, são úteis em contextos específicos, mas não atendem ao problema de falhas de conexão ou resiliência de upload.

Amazon S3 - Multpart upload

---

## Pergunta 8

Uma aplicação que utiliza o Amazon Kinesis tem apresentado problemas de performance devido ao alto volume de dados e limitações na configuração atual do serviço.

Qual abordagem um Arquiteto de Soluções pode adotar para resolver esse problema?

**Resposta correta:** Acessar o CloudWatch para monitorar métricas e identificar a necessidade de mais shards; dividir shards manualmente pelo console ou CLI para ajustar o throughput.

**Explicação:** O CloudWatch monitora métricas como WriteProvisionedThroughputExceeded e ReadProvisionedThroughputExceeded, indicando quando há gargalos no throughput. Ao identificar a necessidade de mais shards, o arquiteto pode dividir shards existentes manualmente via console ou CLI para aumentar a capacidade de leitura e gravação. Essa abordagem é direta e eficiente para resolver problemas de performance.

**Explicação geral:** Para resolver problemas de performance no Amazon Kinesis, é essencial monitorar métricas no CloudWatch para identificar gargalos, como limites de throughput de leitura ou gravação. Com base nessas métricas, o arquiteto pode dividir shards manualmente via console ou CLI para aumentar a capacidade de processamento. O Kinesis também suporta Auto Scaling, que ajusta automaticamente o número de shards com base na demanda, reduzindo a necessidade de ajustes manuais. Essas ações, combinadas com práticas como o balanceamento das Partition Keys, ajudam a evitar "hot shards" e garantem a escalabilidade da solução.

Amazon Kinesis Data Streams

Gerenciando Shards no Kinesis

---

## Pergunta 9

Um e-commerce opera em um data center alugado cujo contrato está prestes a vencer nas próximas semanas. Ao longo de 10 anos, aproximadamente 180 PetaBytes de dados foram acumulados e precisam ser preservados para garantir a continuidade do negócio. Com o objetivo de não depender mais dessa infraestrutura física, um Arquiteto de Soluções decidiu realizar a migração para a AWS.

Qual é a abordagem mais eficiente para executar o processo de migração, considerando a necessidade de atender aos requisitos de volumetria e prazo estabelecido?

**Resposta correta:** Utilizar dois caminhões Snowmobile para carregar os dados do data center para a AWS.

**Explicação:** O AWS Snowmobile é projetado para migrar volumes extremamente grandes de dados, com capacidade de até 100 PetaBytes por unidade. Usar dois caminhões Snowmobile seria a abordagem mais eficiente para migrar 180 PetaBytes, atendendo ao prazo e aos requisitos de volume.

**Explicação geral:** O AWS Snowmobile é a solução ideal para migrar volumes de dados extremamente grandes, como os 180 PetaBytes do cenário. Cada caminhão Snowmobile suporta até 100 PetaBytes, permitindo a transferência em larga escala de forma eficiente e segura. Essa abordagem foi projetada para migrações de data centers, oferecendo conectividade direta com a AWS em um prazo compatível com os requisitos de tempo e volumetria.

AWS Snowmobile

---

## Pergunta 10

Com o objetivo de monitorar a integridade e o desempenho do website da corporação, um Arquiteto de Soluções optou por utilizar o Route 53 para gerenciar as URLs registradas. Ele deseja configurar notificações automáticas, publicadas em um tópico do SNS, para alertar os interessados em caso de problemas detectados.

Quais opções podem ser configuradas para alcançar esse propósito?

**Resposta correta:** Configurar verificações de integridade (health checks) no Route 53 para monitorar o website e associar as notificações a um tópico do SNS.

**Explicação:** As verificações de integridade do Route 53 monitoram endpoints e, em caso de falhas, podem acionar notificações publicadas em um tópico do SNS, permitindo o envio de alertas automáticos aos interessados.

**Explicação geral:** O Route 53 Health Checks é a funcionalidade ideal para monitorar a integridade de websites. Ele verifica a disponibilidade e o desempenho de endpoints configurados e, em caso de falhas, pode acionar notificações automaticamente para um tópico do SNS. Essa integração permite o envio de alertas em tempo real para administradores ou equipes interessadas, garantindo uma resposta rápida a problemas detectados no website. Amazon Route 53 Health Checks

---

## Pergunta 11

Uma startup executa uma aplicação web em 3 camadas, as instâncias EC2 da camada de aplicação rodam numa sub-rede privada e necessitam fazer download de patches para atualização de softwares, entretanto, as instâncias não podem ser expostas diretamente para acesso público pela internet.

Quais ações devem ser aplicadas para que as instâncias tenham os softwares atualizados sem o risco de exposição? (Selecione 2 alternativas)

**Respostas corretas:**
- **Definir uma tabela de rotas customizadas com a rota para o Gateway NAT para tráfego de internet e associar com a sub-rede privada para a camada de aplicação**
  - *Explicação:* Essa configuração permite que as instâncias na sub-rede privada acessem a internet de forma segura por meio de um Gateway NAT, sem serem diretamente expostas ao tráfego público.
- **Configurar o Gateway NAT Público na sub-rede pública**
  - *Explicação:* O Gateway NAT Público é necessário para permitir que as instâncias na sub-rede privada iniciem conexões com a internet (como downloads de patches), garantindo que essas instâncias permaneçam inacessíveis ao tráfego externo.

**Explicação geral:** Para atender ao requisito de atualizar softwares sem expor as instâncias EC2, é necessário usar um Gateway NAT Público em uma sub-rede pública, permitindo que as instâncias privadas iniciem conexões de saída. A tabela de rotas deve ser configurada para direcionar o tráfego de internet da sub-rede privada para o NAT. Isso garante segurança e acesso controlado à internet, enquanto mantém as instâncias protegidas contra acessos externos diretos.

VPC NAT

---

## Pergunta 12

Um Arquiteto de Soluções precisa configurar as instâncias de uma aplicação em uma VPC privada para realizar atualizações do sistema operacional por meio de downloads na internet. O tráfego de saída da VPC deve ser permitido para acessar repositórios de software, enquanto o tráfego de entrada externo deve ser bloqueado por questões de segurança. A aplicação utiliza IPv6 para comunicação.

Quais serviços devem ser configurados para atender a esse requisito?

**Resposta correta:** Configurar um Egress-Only Internet Gateway e um Nat Gateway.

**Explicação:** O Egress-Only Internet Gateway permite tráfego de saída para a internet em IPv6, bloqueando conexões de entrada. O Nat Gateway gerencia o tráfego de saída para instâncias em sub-redes privadas. Essa combinação atende ao requisito.

**Explicação geral:** A combinação de Egress-Only Internet Gateway e Nat Gateway é ideal para este cenário. O Egress-Only Internet Gateway permite tráfego de saída seguro em IPv6, bloqueando o tráfego de entrada, enquanto o Nat Gateway gerencia o tráfego de saída de instâncias localizadas em sub-redes privadas, usando IPv4 ou IPv6 para acessar a internet. Essa configuração garante segurança e funcionalidade ao permitir downloads de software sem expor as instâncias a conexões externas indesejadas. Egress-Only Internet Gateway

---

## Pergunta 13

Um Arquiteto de Soluções da AWS decidiu usar o Amazon S3 Glacier para armazenar arquivos de contratos antigos da empresa. Embora raramente acessados, é necessário que esses arquivos sejam disponibilizados em até 5 minutos quando solicitados.

Qual opção de recuperação no Amazon S3 Glacier atende a essa exigência?

**Resposta correta:** Configurar a recuperação na classe Expedited

**Explicação:** A opção Expedited é projetada para recuperar dados arquivados no Amazon S3 Glacier em até 5 minutos. É a escolha ideal para dados raramente acessados que, quando necessários, exigem uma recuperação quase instantânea.

**Explicação geral:** A opção Expedited no Amazon S3 Glacier é ideal para dados raramente acessados que precisam ser recuperados rapidamente, como no caso dos contratos mencionados. Ela garante tempos de recuperação de até 5 minutos. No entanto, por ser uma opção otimizada para acesso imediato, pode ter um custo mais elevado em comparação com as classes Standard e Bulk, que priorizam economia em detrimento da velocidade de recuperação. Esse equilíbrio entre tempo de recuperação e custo faz do Expedited a solução perfeita para necessidades de acesso urgente.

Amazon S3 Glacier – Recuperação de Dados

---

## Pergunta 14

Uma Arquiteta de Soluções tem como objetivo implementar o monitoramento do EC2 através da criação de verificações de status do sistema e das instâncias.

Neste cenário, quais falhas de sistema podem ser monitoradas e detectadas por essas verificações?

(selecione 3 alternativas)

**Respostas corretas:**
- **Problemas de software no host físico**
  - *Explicação:* Essas verificações monitoram o funcionamento do host físico subjacente à instância EC2, identificando falhas de software que possam impactar a execução da instância.
- **Perda de conectividade de rede**
  - *Explicação:* As verificações de status do sistema detectam falhas de rede que impedem a conectividade entre a instância e os serviços externos. Isso pode incluir problemas com o roteamento ou com a infraestrutura de rede da AWS.
- **Perda de energia do sistema**
  - *Explicação:* As verificações de status detectam falhas relacionadas à infraestrutura subjacente, como falta de energia no hardware que suporta a instância EC2, resultando na indisponibilidade da instância.

**Explicação geral:** As verificações de status do EC2 são projetadas para monitorar e detectar problemas relacionados à infraestrutura subjacente e ao ambiente da instância. A verificação de status do sistema monitora a integridade da infraestrutura da AWS, como conectividade de rede, perda de energia e problemas no host físico. Esses problemas são fora do controle do usuário e precisam ser corrigidos pela AWS. Já a verificação de status da instância foca na operação interna da instância, como falhas no sistema operacional ou problemas de configuração que podem ser resolvidos pelo administrador.

Essas verificações são fundamentais para garantir alta disponibilidade e desempenho das instâncias EC2, alertando sobre falhas e possibilitando a adoção de medidas corretivas, como reinicialização ou recuperação automática da instância.

Verificações de Status do Amazon EC2

---

## Pergunta 15

Um e-commerce utiliza o Amazon Redshift para analisar dados e gerar insights diários para suas campanhas de vendas. A empresa deseja implementar uma estratégia de recuperação de desastres (DR) para proteger os dados armazenados no cluster.

Qual abordagem deve ser adotada para realizar backups e implementar uma estratégia eficiente de DR?

**Resposta correta:** Configurar e habilitar a cópia de snapshots para outra região diretamente no console do Redshift, ajustando as permissões para permitir a replicação entre regiões.

**Explicação:** No console do Redshift, é possível habilitar a funcionalidade de cópia de snapshots para outra região, garantindo que os backups sejam replicados de forma automática. É necessário configurar permissões IAM adequadas para permitir a replicação.

**Explicação geral:** O Amazon Redshift utiliza snapshots para criar backups incrementais e permitir a recuperação de dados. Para implementar uma estratégia de recuperação de desastres (DR), é necessário configurar a cópia de snapshots para outra região, uma funcionalidade nativa do Redshift. Essa configuração envolve habilitar a cópia no console, ajustar permissões de IAM para replicação e definir a região de destino. Outras ações, como Multi-AZ e Read Replicas, não são suportadas pelo Redshift. A replicação entre zonas de disponibilidade também não é viável para esse serviço, e o uso do AWS Backup é redundante nesse caso.

Snapshots e Backups no Redshift

---

## Pergunta 16

O AWS CloudFormation oferece diversas funcionalidades internas que facilitam a criação de modelos e a gestão de pilhas (pilhas).

Quais elementos são considerados funções neste serviço? (selecione 3 alternativas)

**Respostas corretas:**
- **Fn::If**
  - *Explicação:* A função Fn::If é usada para definir condições em um modelo do CloudFormation, permitindo executar ações diferentes com base em variáveis lógicas.
- **Fn::Select**
  - *Explicação:* A função Fn::Select permite retornar um valor específico de uma lista de valores com base em um índice fornecido.
- **Fn::GetAZs**
  - *Explicação:* A função Fn::GetAZs retorna uma lista de zonas de disponibilidade (AZs) para uma região específica, facilitando a distribuição de recursos em diferentes data centers.

**Explicação geral:** O AWS CloudFormation oferece uma série de funções intrínsecas que ajudam a criar modelos dinâmicos e reutilizáveis. As funções permitem manipular strings, listas, condições lógicas e obter informações de infraestrutura, como zonas de disponibilidade (AZs). As funções corretas, como Fn::If, Fn::Select, e Fn::GetAZs, são amplamente usadas para tornar os modelos mais flexíveis e adaptáveis.

Funções Intrínsecas no AWS CloudFormation

---

## Pergunta 17

Com o objetivo de diminuir os gastos com armazenamento, um Arquiteto de Soluções está examinando a viabilidade de empregar a classe Glacier do S3 para armazenar logs de um sistema dos últimos 5 anos, os quais são raramente acessados. Apesar da utilização esporádica, é crucial avaliar se os tempos de recuperação associados a cada modalidade de implementação desse serviço atendem aos requisitos empresariais.

Quais classes e períodos de recuperação devem ser levados em consideração nesta avaliação? (selecione 3 alternativas)

**Respostas corretas:**
- **Flexible Retrieval (configuráveis de minutos a horas)**
  - *Explicação:* Esta modalidade, pertencente à classe S3 Glacier Flexible Retrieval, oferece opções configuráveis de tempos de recuperação que variam de minutos a horas, sendo adequada para dados menos urgentes e redução de custos.
- **Instant Retrieval (milissegundos)**
  - *Explicação:* Esta opção está disponível na classe S3 Glacier Instant Retrieval, que permite acessar os dados armazenados em milissegundos, ideal para dados raramente acessados, mas que exigem baixa latência na recuperação.
- **Deep Archive - (até 12 horas)**
  - *Explicação:* A classe S3 Glacier Deep Archive é a opção de armazenamento mais econômica para dados acessados com pouca frequência. No entanto, o tempo de recuperação pode levar até 12 horas, sendo adequado apenas para casos que toleram latência elevada.

**Explicação geral:** O Amazon S3 Glacier oferece diferentes classes e opções de recuperação para atender a diversos requisitos de custo e tempo. A classe S3 Glacier Instant Retrieval é adequada para dados raramente acessados que precisam de baixa latência, proporcionando tempos de recuperação em milissegundos. Já a S3 Glacier Flexible Retrieval é uma solução intermediária que permite configurar os tempos de recuperação entre minutos e horas, garantindo flexibilidade para requisitos moderados de acesso. Por outro lado, a S3 Glacier Deep Archive é a classe mais econômica, projetada para dados raramente acessados e que podem tolerar tempos de recuperação mais longos, de até 12 horas. Essas opções permitem balancear custo e desempenho conforme as necessidades específicas do negócio.

Amazon S3 Glacier Storage Classes

---

## Pergunta 18

Ao avaliar os métodos de criptografia aplicáveis aos objetos armazenados em buckets do S3, qual sequência corretamente relaciona o método de criptografia com a entidade responsável pelo gerenciamento da chave utilizada?

**Resposta correta:** SSE-C = Cliente; SSE-S3 = S3; SSE-KMS = KMS

**Explicação:** SSE-C (Server-Side Encryption with Customer-Provided Keys): O cliente fornece e gerencia as chaves. O S3 usa essas chaves para criptografia/descriptografia, mas não as armazena. SSE-S3 (Server-Side Encryption with S3 Managed Keys): O S3 gerencia automaticamente as chaves de criptografia para o cliente, simplificando a segurança. SSE-KMS (Server-Side Encryption with AWS KMS): O AWS Key Management Service (KMS) gerencia as chaves, permitindo maior controle, incluindo rotação de chaves e auditoria.

**Explicação geral:** A criptografia de objetos no S3 pode ser configurada com diferentes métodos, dependendo do controle e gerenciamento desejados para as chaves:

SSE-C (Server-Side Encryption with Customer-Provided Keys): O cliente fornece as chaves, gerencia sua segurança e as reutiliza para descriptografar os dados quando necessário.

SSE-S3: O S3 gerencia as chaves automaticamente, oferecendo uma solução simples para proteger objetos sem intervenção do cliente.

SSE-KMS: Integra o AWS KMS para gerenciar as chaves, oferecendo maior controle, como políticas de acesso e rotação de chaves, com monitoramento e auditoria.

Cada método é projetado para atender a diferentes cenários de segurança e conformidade, com o SSE-KMS sendo ideal para organizações que precisam de maior controle e auditoria sobre as chaves.

Amazon S3 - Criptografia

---

## Pergunta 19

Por meio do Cost Explorer, o gestor financeiro de uma empresa analisou os custos relacionados à infraestrutura da AWS e solicitou informações detalhadas sobre o emprego do serviço Amazon S3, com foco na categoria Intelligent-Tiering. No que se refere à aplicação dessa classe de armazenamento, todas as alegações estão corretas, com exceção de qual delas?

**Resposta correta:** Não há cobrança mensal de monitoramento e níveis automáticos para qualquer tamanho de objeto.

**Explicação:** Esta alegação está incorreta, pois a S3 Intelligent-Tiering aplica uma cobrança mensal pelo monitoramento e pela movimentação automática de objetos entre os níveis de armazenamento, independentemente do tamanho dos objetos.

**Explicação geral:** A alegação de que "não há cobrança mensal de monitoramento e níveis automáticos para qualquer tamanho de objeto" está incorreta. A S3 Intelligent-Tiering cobra uma taxa mensal pelo monitoramento dos padrões de acesso e pela movimentação automática de objetos entre os níveis de armazenamento. Esse serviço é projetado para otimizar custos com base nos padrões de acesso, mas pequenos objetos, menores que 128 KB, não são elegíveis ao monitoramento automático. Amazon S3 Intelligent-Tiering

---

## Pergunta 20

Uma empresa está configurando seu ambiente na AWS e precisa gerenciar o acesso de seus desenvolvedores, administradores e aplicações aos recursos da nuvem. O Arquiteto de Soluções foi encarregado de criar permissões específicas para cada funcionário, configurar permissões compartilhadas por equipes e atribuir permissões temporárias para aplicações acessarem serviços da AWS.

Quais são os três principais tipos de identidades que o Arquiteto de Soluções deve configurar para atender a esses requisitos?

**Resposta correta:** Usuários, Grupos, Funções/Perfil (Roles)

**Explicação:** Esses são os três tipos de identidades gerenciadas pelo IAM. Eles permitem controlar acessos individuais, em grupo e temporários, garantindo flexibilidade e segurança no gerenciamento de identidades.

**Explicação geral:** No AWS IAM, os três tipos principais de identidades são: Usuários, que representam indivíduos com permissões específicas; Grupos, que agrupam usuários para simplificar a atribuição de permissões; e Funções (Roles), que fornecem permissões temporárias para serviços ou aplicações acessarem recursos AWS. As políticas são usadas para definir permissões, mas são documentos JSON anexados às identidades, e não identidades por si mesmas. Essa abordagem garante flexibilidade e segurança no gerenciamento de acessos em ambientes de nuvem. AWS IAM - Identidades e Acessos

---

## Pergunta 21

Uma aplicação necessita de, no mínimo, quatro instâncias para atender à demanda total de tráfego e carga de dados. Além disso, a estratégia deve garantir operação mesmo que duas zonas de disponibilidade (AZs) fiquem indisponíveis.

Qual é a estratégia mais econômica para garantir essa operação?

**Resposta correta:** 1 na AZ1; 1 na AZ2; 1 na AZ3; 1 na AZ4; 1 na AZ5; 1 na AZ6

**Explicação:** Essa estratégia distribui as instâncias uniformemente em seis AZs. Mesmo com a indisponibilidade de duas AZs, as quatro instâncias restantes são suficientes para atender à carga mínima, otimizando custos e garantindo resiliência.

**Explicação geral:** A distribuição de instâncias em zonas de disponibilidade (AZs) é essencial para alcançar resiliência e alta disponibilidade em aplicações na AWS. As AZs são data centers fisicamente separados dentro de uma região, garantindo isolamento contra falhas locais. Ao distribuir instâncias uniformemente entre várias AZs, a aplicação pode continuar operando mesmo que uma ou duas zonas fiquem indisponíveis. Essa abordagem minimiza interrupções causadas por falhas de hardware, desastres naturais ou problemas de conectividade. Além disso, o uso de balanceadores de carga assegura que o tráfego seja redirecionado para instâncias ativas, mantendo a performance e a disponibilidade. A estratégia também deve considerar o custo, evitando alocar recursos desnecessários.

Amazon EC2 e alta disponibilidade

---

## Pergunta 22

Uma organização planeja migrar diversos bancos de dados relacionais com esquema OLTP para o Amazon Aurora. O processo de migração exige a conversão das estruturas dos bancos existentes para garantir compatibilidade com o novo ambiente, bem como a migração dos dados de forma eficiente e segura.

Qual seria a abordagem recomendada para realizar essa migração?

**Resposta correta:** Utilizar o AWS Schema Conversion Tool (SCT) para avaliar a compatibilidade do esquema dos bancos de dados existentes. Em seguida, configurar o AWS Database Migration Service (DMS) para migrar os dados para o Amazon Aurora.

**Explicação:** O AWS Schema Conversion Tool (SCT) é ideal para avaliar e converter esquemas de bancos de dados que precisam ser ajustados para o Amazon Aurora. Após a conversão, o AWS DMS pode ser usado para migrar os dados de forma eficiente e contínua.

**Explicação geral:** O AWS Schema Conversion Tool (SCT) é a ferramenta recomendada para avaliar e converter esquemas de bancos de dados existentes que precisam ser ajustados para o Amazon Aurora. Ele identifica diferenças entre os bancos de dados de origem e destino, oferecendo sugestões automáticas para conversão. Após a conversão do esquema, o AWS Database Migration Service (DMS) pode ser usado para migrar os dados de forma contínua e eficiente, garantindo a integridade e a compatibilidade dos dados no ambiente Aurora. AWS Schema Conversion Tool (SCT)

---

## Pergunta 23

Uma empresa está migrando seu banco de dados MySQL, atualmente hospedado em servidores locais, para o Amazon RDS. A empresa identificou o tipo de instância ideal para atender aos requisitos de CPU e memória. O banco de dados deve oferecer pelo menos 60 GiB de capacidade de armazenamento e atingir 1.500 IOPS para suportar as operações críticas.

Qual configuração de armazenamento para a instância do Amazon RDS para MySQL é a mais econômica?

**Resposta correta:** Provisionar 60 GiB de armazenamento SSD de uso geral (gp3) para a instância do RDS, com 1.500 IOPS configurados.

**Explicação:** O gp3 é a opção mais econômica, pois permite provisionar separadamente capacidade de armazenamento e IOPS, atendendo aos requisitos com menor custo.

**Explicação geral:** O Amazon RDS oferece diferentes tipos de armazenamento para atender a necessidades de custo e desempenho:

Armazenamento Magnético: Mais barato, mas com desempenho limitado e sem suporte para IOPS provisionados. Ideal para ambientes de desenvolvimento ou workloads de baixa frequência.

SSD de Uso Geral (gp2): Oferece IOPS que escalam com o tamanho do disco (3 IOPS por GiB). Adequado para bancos de dados de desempenho moderado, mas pode ser caro para alcançar IOPS altos.

SSD de Uso Geral (gp3): Permite provisionar capacidade e IOPS separadamente, com até 16.000 IOPS, sendo mais econômico e eficiente para workloads de alta performance.

SSD com IOPS Provisionados (io1/io2): Ideal para workloads críticas que exigem desempenho extremamente consistente, mas com custo elevado.

Recomendações:

Use gp3 para alta performance com melhor custo-benefício.

Para workloads não críticas, o armazenamento magnético pode ser suficiente.

Utilize io1/io2 somente em sistemas de missão crítica que necessitam de performance previsível e elevada.

Tipos de Armazenamento no Amazon RDS

---

## Pergunta 24

Uma empresa está configurando uma arquitetura segura para gerenciar e monitorar instâncias Linux no Amazon EC2. As instâncias de produção estão localizadas em uma sub-rede privada dentro de uma VPC, enquanto um host bastião foi configurado em uma sub-rede pública para servir como ponto central de acesso. O Arquiteto de Soluções precisa garantir que os administradores possam acessar as instâncias de produção com segurança, respeitando as políticas de segurança da empresa. Quais etapas devem ser seguidas para configurar adequadamente os grupos de segurança e atender a esses requisitos? (

Escolha 2 alternativas.)

**Respostas corretas:**
- **Configurar o grupo de segurança das instâncias de produção para permitir apenas acesso SSH de entrada do endereço IP privado do host bastião.**
  - *Explicação:* Limitar o acesso SSH às instâncias de produção ao endereço IP privado do host bastião garante que as conexões de gerenciamento sejam feitas exclusivamente por meio do bastião, protegendo as instâncias de acessos não autorizados diretos.
- **Configurar o grupo de segurança do host bastião para permitir apenas acesso SSH de entrada do intervalo de IP interno da empresa.**
  - *Explicação:* Limitar o acesso ao host bastião ao intervalo de IP interno da empresa reduz a exposição ao público, garantindo que apenas dispositivos autorizados possam se conectar ao bastião.

**Explicação geral:** Para garantir uma configuração segura:

O grupo de segurança do host bastião deve ser configurado para permitir apenas acesso SSH a partir do intervalo de IP interno da empresa. Isso protege o bastião contra acessos não autorizados de fora da rede corporativa.

O grupo de segurança das instâncias de produção deve ser configurado para permitir apenas conexões SSH provenientes do endereço IP privado do bastião. Isso garante que todo o tráfego para as instâncias passe pelo bastião, aumentando a segurança e o controle.

Essas etapas criam um ambiente seguro e gerenciável, alinhado às melhores práticas da AWS. Amazon VPC Security Groups

---

## Pergunta 25

Uma empresa configurou 4 VPCs para operar aplicativos de maneira isolada. Recentemente, surgiu a necessidade de interconectar todas as VPCs para facilitar o compartilhamento de serviços entre elas. Como o Arquiteto de Soluções deve configurar as conexões de emparelhamento (peering) para atender a esse requisito?

**Resposta correta:** Criar seis conexões de emparelhamento, conectando cada VPC diretamente a todas as outras.

**Explicação:** Para conectar 4 VPCs totalmente, são necessárias 6 conexões de emparelhamento, garantindo que cada VPC esteja diretamente conectada às demais.

**Explicação geral:** Para interconectar completamente 4 VPCs no Amazon VPC Peering, o Arquiteto de Soluções deve criar 6 conexões de emparelhamento. Essa abordagem garante que cada VPC tenha comunicação direta com as outras 3, atendendo ao requisito de interligação completa. O número de conexões é calculado pela fórmula n(n−1)/2n(n-1)/2n(n−1)/2, onde nnn é o número de VPCs.

Uma conexão de emparelhamento da VPC é uma conexão de redes entre somente duas VPCs, que permite rotear o tráfego entre elas de forma privada.

Desta maneira, sendo as VPCS A, B, C D, teremos as seguintes ligações:

A - B ;

B - C ;

C - D ;

D - A

Até aqui ok, mas note que é necessário as ligações abaixo também para que todas as conexões sejam realizadas:

A - C,

B - D

Amazon VPC Peering

---

## Pergunta 26

Uma organização opera sistemas de arquivos de aplicações Windows em seu ambiente local (on-premises) e o CTO busca reduzir custos de hardware movendo os dados para o sistema de arquivos da AWS.

Quais configurações um Arquiteto de Soluções deve implementar para atender a esses requisitos?

**Resposta correta:** Implementar Agente DataSync no ambiente on-premises, Endpoint DataSync na AWS, configurar conectividade via VPN ou Direct Connect, e criar o FSx for Windows File Server integrado ao Active Directory.

**Explicação:** Esta é a solução completa e correta, pois usa o AWS DataSync para transferir os dados de forma automatizada e eficiente, enquanto a conectividade via VPN ou Direct Connect garante segurança e desempenho. O FSx for Windows File Server, integrado ao Active Directory, assegura compatibilidade com SMB e permissões NTFS, atendendo às necessidades de sistemas de arquivos Windows.

**Explicação geral:** A solução ideal combina o AWS DataSync para migração eficiente dos dados, VPN ou Direct Connect para conectividade segura, e o Amazon FSx for Windows File Server para compatibilidade com SMB e permissões NTFS. A integração com o Active Directory garante o gerenciamento adequado de autenticação e permissões. Opções como S3 ou EC2 são inadequadas, pois não atendem aos requisitos técnicos de sistemas de arquivos Windows, nem oferecem a automação e a segurança esperadas.

Amazon DataSync

---

## Pergunta 27

Uma empresa utiliza uma rede global de borda para armazenar em cache conteúdos frequentemente acessados por seus usuários. Essa abordagem visa reduzir a latência e melhorar a experiência do usuário ao entregar conteúdos armazenados em locais mais próximos. No entanto, é necessário avaliar algumas características sobre o funcionamento dessa rede.

Qual das afirmações a seguir está incorreta?

**Resposta correta:** É composta apenas por pontos de presença individuais

**Explicação:** As redes de borda, como o Amazon CloudFront, incluem tanto pontos de presença individuais quanto regionais. Esses elementos regionais, chamados de caches regionais, ajudam a otimizar a entrega de conteúdos e gerenciam o tráfego entre os pontos de presença e o servidor de origem.

**Explicação geral:** As redes globais de borda, como o Amazon CloudFront, são compostas por uma combinação de pontos de presença individuais e caches regionais. Os caches regionais atuam como intermediários para otimizar a entrega de conteúdos entre os pontos de presença individuais e o servidor de origem. Isso reduz a latência, melhora a escalabilidade e diminui a carga nos servidores de origem. Portanto, afirmar que essas redes são compostas apenas por pontos de presença individuais está incorreto. Amazon CloudFront

---

## Pergunta 28

Uma empresa está projetando uma solução de Big Data para processar grandes volumes de dados sequenciais com alta taxa de transferência, ao menor custo possível. O objetivo é reduzir a complexidade operacional e utilizar opções gerenciadas da AWS sempre que possível.

Qual abordagem é mais adequada para atender a esses requisitos?

**Resposta correta:** Criar um cluster do Amazon EMR com instâncias EC2 usando volumes HDD Throughput Optimized (ST1)

**Explicação:** O Amazon EMR é uma solução gerenciada para processamento de Big Data que suporta frameworks como Hadoop e Spark. Usar volumes ST1 em instâncias EC2 dentro do EMR oferece alta taxa de transferência para cargas sequenciais, equilibrando custo e desempenho.

**Explicação geral:** Para soluções de Big Data, a escolha do armazenamento é crítica para equilibrar custo e desempenho. A AWS oferece dois tipos principais de volumes EBS: SSD (Solid State Drive) e HDD (Hard Disk Drive). Cada tipo é projetado para workloads específicas:

Volumes SSD:

GP3 (General Purpose SSD): Ideal para aplicações com transações moderadas que precisam de flexibilidade no provisionamento de IOPS e throughput. É econômico para bancos de dados de médio porte, mas não é otimizado para cargas sequenciais de grande volume.

IO1/IO2 (Provisioned IOPS SSD): Projetado para aplicações críticas com alta necessidade de IOPS consistentes, como bancos de dados OLTP. Esses volumes têm custo elevado e são mais adequados para pequenos volumes de dados com alta intensidade de leitura/escrita.

Volumes HDD:

ST1 (Throughput Optimized HDD): Perfeito para cargas de trabalho sequenciais de alto volume, como Big Data, data lakes e logs. Oferece alta taxa de transferência a um custo menor, sendo ideal para grandes volumes de dados processados sequencialmente.

SC1 (Cold HDD): Projetado para armazenamento de baixo custo de dados raramente acessados, como backups. É ineficaz para cargas de trabalho que exigem alta taxa de transferência ou acesso frequente.

No cenário apresentado, o Amazon EMR com volumes ST1 é excelente para processamentos gerenciados com frameworks como Hadoop ou Spark, equilibrando custo e desempenho. Por outro lado, o Amazon S3 com Athena é uma solução totalmente gerenciada que elimina a necessidade de configurar volumes EBS, permitindo consultas diretas no S3. Ambos são ideais para workloads de Big Data, enquanto opções como GP3 ou IO2 são mais adequadas para bancos de dados e não para grandes cargas sequenciais.

Tipos de Volume EBS

---

## Pergunta 29

Uma corretora precisa criar uma aplicação com um banco de dados relacional que seja resistente e capaz de expandir automaticamente em resposta à demanda. A solução deve assegurar resiliência em três zonas de disponibilidade (AZ) e capacidade de escalabilidade para armazenar até 128 tebibytes (TiB).

Como um Arquiteto pode implementar essa solução, atendendo a esses requisitos específicos?

**Resposta correta:** Acesse o Console; Crie um cluster do Amazon Aurora; Crie uma instância do banco de dados no Cluster;

**Explicação geral:** Correta

O Amazon Aurora (Aurora) é um mecanismo de banco de dados relacional gerenciado. O Aurora inclui um subsistema de armazenamento de alto desempenho. O armazenamento subjacente aumenta automaticamente, conforme necessário. Um volume de cluster do Aurora pode aumentar até o tamanho máximo de 128 tebibytes (TiB). O Aurora também automatiza e padroniza a clusterização e a replicação de bancos de dados que, normalmente, são os aspectos mais desafiantes da configuração e da administração de bancos de dados.

Cada cluster Aurora de banco de dados hospeda cópias de seu armazenamento em três AZs separadas. Cada instância de banco de dados no cluster deve estar em uma dessas três AZs

https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html

Incorretas

DynamoDB é um banco de dados não relacional e no modelo chave/valor. Não é para soluções estruturadas.

O MySql e Oracle são mecanismos de bancos de dados que podem ser utilizados juntos com o RDS. Não é resiliente por padrão e nem pode escalar até o volume mencionado.

---

## Pergunta 30

Uma agência meteorológica utiliza duas instâncias EC2 com IPs estáticos para suportar a infraestrutura de backend de uma aplicação que exige alto desempenho. O Arquiteto de Soluções precisa configurar o balanceador de carga e o protocolo apropriado para distribuir eficientemente o tráfego entre as instâncias. Como o balanceador de carga e o protocolo devem ser configurados para atender a esse requisito?

**Resposta correta:** O Arquiteto de Soluções deve configurar a opção NLB (Network Load Balancer) do ELB com o protocolo TCP/UDP

**Explicação:** O Network Load Balancer (NLB) é otimizado para baixa latência e alta performance. Ele utiliza os protocolos TCP/UDP para distribuir tráfego de forma eficiente, sendo ideal para aplicações que exigem comunicação em tempo real, como serviços meteorológicos.

**Explicação geral:** O Network Load Balancer (NLB) do Elastic Load Balancing (ELB) deve ser configurado com o protocolo TCP/UDP para garantir alta performance e baixa latência. O NLB é projetado para lidar com grandes volumes de tráfego em tempo real, distribuindo conexões de forma eficiente entre instâncias EC2 com IPs estáticos. Essa configuração é ideal para aplicações críticas, como serviços meteorológicos, onde a comunicação em tempo real e o desempenho consistente são fundamentais.

Amazon Network Load Balancer (NLB)

---

## Pergunta 31

O Departamento financeiro de uma empresa solicitou a um Arquiteto de Soluções que avaliasse a possibilidade de otimizar os custos de uma aplicação hospedada em EC2 e Fargate, visando economizar com infraestrutura nos próximos 3 anos.

Qual modelo de precificação pode ser considerado para atender a essa solicitação?

**Resposta correta:** Compute Savings Plans

**Explicação:** O Compute Savings Plans oferece maior flexibilidade, permitindo economias significativas em instâncias EC2, Fargate e Lambda, independentemente da região, família ou tipo de instância, desde que respeite o compromisso de uso.

**Explicação geral:** Compute Savings Plans é o modelo de precificação mais flexível e econômico para workloads distribuídos entre EC2 e Fargate. Ele permite economias significativas em custos de computação, oferecendo até 66% de desconto em relação ao preço sob demanda, sem comprometer a flexibilidade operacional. O Compute Savings Plans abrange diferentes tipos de instâncias, regiões e até mesmo outros serviços, como Lambda, garantindo maior eficiência em um compromisso de longo prazo.

AWS Compute Savings Plans

---

## Pergunta 32

Uma empresa desenvolveu funções AWS Lambda para enviar mensagens assíncronas em formatos padronizados, permitindo comunicação via e-mail, SMS, WhatsApp e Telegram. O objetivo é disponibilizar essas funções para que as equipes de desenvolvimento possam utilizá-las em suas aplicações.

Quais passos o Arquiteto de Soluções deve seguir para disponibilizar essa funcionalidade de forma organizada, segura e escalável para a empresa?

**Resposta correta:** Configurar uma API Gateway para expor endpoints, integrá-la às funções Lambda e definir autenticação com tokens para segurança.

**Explicação:** O API Gateway oferece endpoints públicos que permitem aos clientes acessar os serviços de envio de mensagens, integrando-se diretamente com Lambda. Além disso, suporta autenticação e escalabilidade automática para gerenciar diferentes canais, como e-mail, SMS, WhatsApp e Telegram.

**Explicação geral:** O API Gateway é a solução mais robusta para expor funções Lambda, pois permite criar endpoints HTTP seguros, integrar-se com os canais de mensagens e implementar autenticação para segurança. As demais opções não atendem aos requisitos, seja por falta de integração direta com Lambda (CloudFront), configurações inadequadas (VPC e Elastic IP) ou por não suportarem funcionalidades dinâmicas (S3). Uma arquitetura bem planejada deve priorizar escalabilidade, segurança e simplicidade operacional, características oferecidas pelo API Gateway em conjunto com Lambda.

Amazon API Gateway

---

## Pergunta 33

A camada de backend de uma aplicação está atualmente hospedada em servidores EC2 em um Auto Scaling Group (ASG), com uma configuração manual estabelecendo uma quantidade mínima de 3 e máxima de 10 servidores. Uma Arquiteta de Soluções percebeu uma anomalia no processo, onde o número de instâncias escala de 3 para 5 e, posteriormente, retorna para 4.

Quais procedimentos podem ser adotados para corrigir esse problema?

**Resposta correta:** Revisar as métricas e ajustar as políticas de escalonamento; configurar cooldown para evitar flutuações rápidas.

**Explicação:** Essa ação corrige flutuações ao alinhar as métricas de escalonamento com o comportamento esperado da aplicação, eliminando ajustes desnecessários. O cooldown reduz escalonamentos excessivamente rápidos, estabilizando o número de instâncias antes de novas decisões. Ambas as medidas são recomendadas para garantir eficiência e consistência no ASG.

**Explicação geral:** A anomalia no Auto Scaling Group ocorre devido a métricas de escalonamento ou thresholds configurados de forma inadequada, causando flutuações desnecessárias. Revisar e ajustar as políticas garante que os thresholds estejam alinhados com a demanda da aplicação, enquanto configurar o cooldown evita escalonamentos rápidos e instáveis. Soluções como aumentar valores mínimos de instâncias ou ajustar health checks não resolvem a causa principal e podem gerar custos desnecessários ou comprometer a eficiência. A abordagem correta combina ajustes de métricas e cooldown para otimizar o comportamento do ASG.

ASG

---

## Pergunta 34

O setor de marketing de uma empresa requisitou a criação de uma aplicação para capturar, processar e armazenar, quase em tempo real, todos os cliques de um site de e-commerce. Durante a transferência dos dados, a aplicação também deve permitir o uso de funções sem servidor para realizar transformações ou validações.

Que implementação um Arquiteto de Soluções deveria sugerir para ser utilizado nessa aplicação?

**Resposta correta:** Utilizar o Kinesis Data Firehose para capturar os cliques, aplicar transformações com funções Lambda e armazenar os dados diretamente em destinos como S3, Redshift ou Elasticsearch.

**Explicação:** O Kinesis Data Firehose é ideal para ingestão e armazenamento quase em tempo real. Ele permite processar os dados durante a transferência com AWS Lambda e envia automaticamente os resultados para destinos configurados, reduzindo a complexidade operacional.

**Explicação geral:** O Kinesis Data Firehose é a solução mais adequada para capturar, processar e armazenar dados quase em tempo real com simplicidade. Ele suporta ingestão de dados contínua, permite transformações on-the-fly usando AWS Lambda e armazena os resultados diretamente em serviços como S3, Amazon Redshift ou Elasticsearch. O Firehose automatiza etapas como particionamento e buffer, reduzindo a necessidade de gerenciar pipelines complexos, o que o torna ideal para casos de uso como captura de cliques de sites de e-commerce. Outras soluções, como SQS ou SNS, oferecem funcionalidades específicas, mas não são projetadas para a ingestão e processamento contínuo de dados em tempo real.

Amazon Kinesis Data Firehose

AWS Lambda com Kinesis Firehose

---

## Pergunta 35

Um Arquiteto de Soluções foi designado para implementar uma aplicação web de três camadas dentro de uma VPC na AWS. A solução deve incluir servidores de banco de dados, servidores de backend e servidores de frontend, garantindo o máximo de segurança e acesso adequado para cada camada.

Qual arquitetura oferece o ambiente mais seguro para a aplicação desejada?

**Resposta correta:** Manter os servidores de banco de dados e backend em subredes privadas, enquanto os servidores de frontend permanecem em subrede pública.

**Explicação:** Essa configuração segue as boas práticas de segurança. O frontend, que precisa estar acessível pela internet, é colocado na subrede pública, enquanto o backend e o banco de dados, que não precisam de acesso direto, permanecem na subrede privada.

**Explicação geral:** Nesta arquitetura, o ideal é criar três sub-redes distintas, uma para cada camada da aplicação. A camada de banco de dados e a camada de backend devem ser configuradas em sub-redes privadas, enquanto a camada de front-end deve ser configurada em uma sub-rede pública.

Sub-redes privadas:

Banco de dados: A sub-rede onde os servidores de banco de dados residem deve ser privada para proteger os dados sensíveis de acessos não autorizados. Somente os servidores de backend devem ter acesso a esta sub-rede.

Backend: A sub-rede para os servidores de backend também deve ser privada, limitando o acesso apenas aos componentes necessários, como o front-end e os bancos de dados, evitando exposição direta à internet.

Sub-rede pública:

Front-end: A sub-rede onde os servidores de front-end residem deve ser pública, pois esses servidores precisam ser acessíveis externamente através do Internet Gateway. Isso permite que os usuários possam acessar a aplicação pela internet.

Conceitos de VPC na AWS

Configuração de subredes na AWS

---

## Pergunta 36

Uma equipe de front-end pretende compartilhar um protótipo de um site estático por meio de uma URL para avaliação por parte de um cliente. A solução deve ser simples e de baixo custo.

Quais medidas podem ser adotadas para atender a essa necessidade? (Selecione 3 opções)

**Respostas corretas:**
- **Alterar as permissões do Bucket para torná-lo público, permitindo acesso anônimo à URL do site.**
  - *Explicação:* Para que o cliente possa acessar o site, é necessário tornar o Bucket público, permitindo que a URL gerada pelo S3 seja acessível anonimamente.
- **Fazer o upload dos arquivos do site (HTML, CSS, JS) para o Bucket usando o console ou CLI da AWS.**
  - *Explicação:* Os arquivos do site devem ser enviados para o Bucket para que possam ser acessados pelos usuários. Isso pode ser feito diretamente pelo console ou usando a CLI da AWS.
- **Criar um Bucket no S3 e habilitá-lo para hospedagem de site estático, configurando um documento index.html como página inicial.**
  - *Explicação:* O Amazon S3 permite hospedar sites estáticos de forma econômica. A habilitação para hospedagem de site estático gera uma URL pública que pode ser compartilhada.

**Explicação geral:** A hospedagem de sites estáticos no Amazon S3 é uma solução simples e de baixo custo. O processo envolve criar um Bucket no S3, fazer upload dos arquivos do site e tornar o Bucket público para que ele seja acessível por meio de uma URL gerada automaticamente. Opções como o CloudFront e o Route 53 podem ser úteis em cenários mais complexos, mas não são necessárias para protótipos ou compartilhamento rápido. Essa abordagem reduz custos e atende perfeitamente à necessidade apresentada.

Amazon S3

---

## Pergunta 37

Uma das aplicações de uma empresa está enfrentando problemas de desempenho, há suspeitas de que a infraestrutura provisionada não atende aos requisitos mínimos de processamento para sua execução adequada.

Como um Arquiteto de Soluções pode implementar recursos da AWS para auxiliar no monitoramento e na resolução desses problemas?

**Resposta correta:** Configurando o monitoramento no CloudWatch. Definindo métricas relevantes para a aplicação. Estabelecendo alarmes para alertas automáticos em caso de desvios de desempenho.

**Explicação:** O Amazon CloudWatch é o serviço ideal para monitorar recursos e aplicações na AWS. Ele permite coletar métricas detalhadas, configurar alarmes automáticos e até mesmo acionar respostas automáticas para melhorar o desempenho.

**Explicação geral:** O Amazon CloudWatch é a ferramenta recomendada para monitorar o desempenho de aplicações na AWS. Ele coleta métricas detalhadas, como utilização de CPU, memória, IOPS e latência de recursos. Com o CloudWatch, é possível configurar alarmes automáticos para notificar a equipe em caso de desvios de desempenho, além de criar dashboards personalizados para visualizar a saúde da infraestrutura em tempo real. Essa abordagem ajuda o Arquiteto de Soluções a identificar e resolver rapidamente gargalos de desempenho.

Amazon CloudWatch

---

## Pergunta 38

Uma fintech precisa implementar um processo de análise de risco para um marketplace de empréstimos. Esse processo exige alta performance computacional (HPC) para executar simulações complexas e análises em paralelo, fornecendo insights rapidamente para o mercado.

Qual estratégia de grupos de posicionamento de instâncias seria mais adequada para atender a essa necessidade?

**Resposta correta:** Criar um Placement Group com a estratégia Cluster

**Explicação:** A estratégia Cluster agrupa instâncias próximas fisicamente na mesma Zona de Disponibilidade, permitindo comunicação de baixa latência e alto throughput. Essa configuração é ideal para cargas de trabalho de HPC, como simulações complexas e análises paralelas, que exigem performance otimizada para troca rápida de dados entre instâncias.

**Explicação geral:** Para cargas de trabalho que exigem alta performance computacional (HPC), como simulações complexas e análises em tempo real, a estratégia Cluster de Placement Group é a mais recomendada. Ela garante que as instâncias sejam alocadas próximas fisicamente dentro da mesma Zona de Disponibilidade, maximizando o throughput e minimizando a latência na comunicação entre elas. Essa configuração é ideal para aplicações que exigem troca intensiva de dados, como modelagens financeiras, análises de risco e cálculos científicos.

Placement Groups no Amazon EC2

---

## Pergunta 39

Ao analisar a infraestrutura de uma aplicação, um Arquiteto de Soluções identificou que três instâncias EC2 estão alocadas exclusivamente em uma única Zona de Disponibilidade na região sa-east-1 (São Paulo). Essa configuração compromete a resiliência do ambiente.

Qual ação o arquiteto deve tomar para aumentar a resiliência sem adicionar novas instâncias?

**Resposta correta:** Distribuir as instâncias EC2 existentes entre as 3 Zonas de Disponibilidade disponíveis na região.

**Explicação:** Distribuir as instâncias EC2 entre diferentes Zonas de Disponibilidade aumenta a resiliência, pois cada Zona é isolada de falhas físicas e lógicas. Isso garante que a aplicação continue funcionando mesmo que uma das Zonas sofra interrupções.

**Explicação geral:** Distribuir instâncias EC2 entre diferentes Zonas de Disponibilidade (AZs) dentro de uma mesma região é uma prática recomendada para melhorar a resiliência e disponibilidade. Cada AZ é projetada para ser isolada de falhas nas demais, garantindo que, se uma Zona falhar, as instâncias nas outras Zonas continuarão operando. Essa redistribuição não requer novos recursos, apenas ajustes na configuração.

Além disso, combinar essa abordagem com um Load Balancer pode ajudar a distribuir o tráfego entre as instâncias ativas, maximizando a eficiência e minimizando o impacto de falhas individuais.

Amazon EC2

Zonas de Disponibilidade e Regiões da AWS

---

## Pergunta 40

Um Arquiteto de Soluções deve configurar Grupos de Posicionamento para distribuir instâncias EC2 entre diferentes hardwares subjacentes a fim de minimizar falhas.

Quais elementos devem ser considerados ao utilizar esses grupos?

(Selecione 3 alternativas)

**Respostas corretas:**
- **No modo Cluster deve ser utilizado apenas uma Zona de Disponibilidade**
  - *Explicação:* O modo Cluster agrupa instâncias em um único hardware dentro de uma Zona de Disponibilidade para maximizar a performance, especialmente em workloads que exigem baixa latência e alta largura de banda.
- **No modo Spread deve ser utilizado no máximo 7 instâncias por Zona de Disponibilidade**
  - *Explicação:* O modo Spread distribui instâncias em diferentes hardwares subjacentes e há um limite de 7 instâncias por Zona de Disponibilidade para minimizar falhas e maximizar a resiliência.
- **Não há custo para a criação de um grupos de posicionamento.**
  - *Explicação:* A criação de Placement Groups não gera custos adicionais, mas o custo das instâncias EC2 e outros recursos associados permanece aplicável.

**Explicação geral:** Os Grupos de Posicionamento (Placement Groups) são configurados para otimizar a distribuição ou agrupamento de instâncias EC2 com base no objetivo da aplicação. O modo Cluster é ideal para workloads que exigem alta largura de banda e baixa latência, agrupando instâncias em uma única Zona de Disponibilidade. Já o modo Spread distribui instâncias em diferentes hardwares subjacentes para aumentar a resiliência, com limite de 7 instâncias por Zona de Disponibilidade. A criação de grupos de posicionamento é gratuita, mas os custos das instâncias EC2 são aplicáveis. Amazon EC2 Placement Groups

---

## Pergunta 41

Uma Arquiteta de Soluções foi designada para supervisionar o ambiente de homologação de uma empresa e realizar backups trimestrais para fins de verificação de conformidade. O banco de dados da empresa está hospedado no Amazon RDS, e o objetivo é criar backups periódicos manuais que possam ser retidos e acessados conforme necessário.

Qual é o procedimento recomendado a ser seguido?

**Resposta correta:** Criar uma snapshot manualmente no Amazon RDS a cada três meses, garantindo backups consistentes para fins de conformidade.

**Explicação:** Criar snapshots manuais no RDS é o procedimento ideal para backups trimestrais, pois permite o controle sobre a criação, retenção e restauração de dados conforme necessário para conformidade.

**Explicação geral:** Criar snapshots manuais no Amazon RDS é o procedimento recomendado para backups trimestrais, pois permite capturar o estado atual do banco de dados em um ponto no tempo. Os snapshots manuais podem ser retidos indefinidamente, garantindo que os dados estejam disponíveis para auditorias e verificações de conformidade. Eles também podem ser restaurados para criar uma nova instância RDS se necessário, garantindo segurança e flexibilidade. Amazon RDS Backups

---

## Pergunta 42

Uma empresa de médio porte deseja reduzir os custos associados à infraestrutura AWS. Seu workload tem mantido um volume e tráfego de dados estáveis por mais de dois anos e é esperado que essa situação continue durante o próximo ano.

Diante disso, qual alternativa poderia proporcionar a maior economia no uso do RDS que é utilizado para a persistência dos dados da empresa?

**Resposta correta:** Utilizar Instâncias reservadas com pagamento adiantado integral

**Explicação:** O pagamento adiantado integral em instâncias reservadas proporciona os maiores descontos disponíveis para o RDS, sendo ideal para workloads previsíveis e estáveis como o descrito.

**Explicação geral:** Instâncias reservadas com pagamento adiantado integral

O Amazon Relational Database Service (Amazon RDS) é um serviço de banco de dados totalmente gerenciado, seguro e altamente disponível que facilita a configuração, operação e escala de bancos de dados na nuvem. O Amazon RDS é gratuito para teste, e você paga apenas pelo que usar, sem tarifas mínimas. Você pode pagar pelo Amazon RDS usando instâncias reservadas ou sob demanda.

As instâncias reservadas do Amazon RDS permitem que você reserve uma instância de banco de dados por um período de vigência de um ou três anos e, em troca, receba um desconto considerável em comparação à definição de preço de instâncias sob demanda para a instância de banco de dados.

Você pode escolher entre três opções de pagamento ao comprar uma instância reservada. Com a opção de pagamento adiantado integral, você paga por toda a instância reservada em um único pagamento adiantado. Essa opção proporciona o maior desconto em comparação com a definição de preço das instâncias sob demanda. Com a opção de pagamento adiantado parcial, você faz um pequeno pagamento adiantado e é cobrada uma taxa por hora com desconto durante o período de vigência da instância reservada. A opção sem pagamento adiantado não exige nenhum pagamento adiantado e oferece uma taxa por hora com desconto durante o período de vigência.

Instâncias reservadas sem pagamento adiantado – essas instâncias oferecem um desconto considerável (normalmente, cerca de 30%) em comparação aos preços sob demanda. Você não paga nada antecipadamente, mas se compromete a pagar pela instância reservada durante o período da instância reservada. Essa opção só é oferecida para o período de um ano.

Instâncias reservadas com pagamento adiantado parcial – essas instâncias oferecem um desconto maior que as sem pagamento adiantado (normalmente, cerca de 60% para um período de 3 anos). Você paga parte da instância reservada adiantado e paga o resto no decorrer do período de um ou três anos. Essa opção equilibra os pagamentos das instâncias reservadas entre pagamentos antecipados e por hora.

Instâncias reservadas com pagamento adiantado integral – essas instâncias oferecem o maior desconto de todas as três opções de pagamento de instâncias reservadas (normalmente, cerca de 63% para um período de três anos). Você paga por todo o período da instância reservada (um ou três anos) com um único pagamento adiantado e recebe o melhor preço horário efetivo em comparação à execução da mesma instância de banco de dados usada sob demanda.

Amazon RDS Reserved Instances Pricing

---

## Pergunta 43

Uma empresa de comércio eletrônico utiliza um sistema de arquivos para armazenar dados de uma aplicação hospedada em instâncias EC2 Linux, que está atualmente em fase de teste piloto. No próximo mês, a aplicação será lançada para os clientes finais e precisará escalar dinamicamente em resposta à demanda.

Como o Arquiteto de Soluções deverá implementar o serviço adequado para atender a esse cenário de expansão do sistema de arquivos?

**Resposta correta:** Criar um sistema de arquivos EFS; Configurar o acesso à VPC; Montar o sistema de arquivos nas instâncias Linux;

**Explicação:** O Amazon EFS (Elastic File System) é a solução ideal, pois é altamente escalável, permitindo que várias instâncias Linux acessem o sistema de arquivos simultaneamente. Ele ajusta sua capacidade automaticamente com base na demanda.

**Explicação geral:** O Amazon EFS é a escolha ideal para cenários onde várias instâncias Linux precisam acessar um sistema de arquivos simultaneamente, como neste caso de aplicação escalável. Ele é projetado para ser altamente escalável, ajustando automaticamente sua capacidade de armazenamento com base no crescimento da aplicação. O EFS é fácil de configurar e oferece suporte a uma ampla gama de workloads, tornando-o ideal para aplicações que demandam alta disponibilidade e acessos simultâneos.

Amazon Elastic File System (EFS)

---

## Pergunta 44

Uma empresa está planejando migrar vários bancos de dados para o RDS MySQL. Um Arquiteto de Soluções precisa calcular os custos para toda a infraestrutura envolvida nessa migração.

Na estimativa, alguns processos não precisam ser incluídos no cálculo pois são sempre gratuitos, EXCETO?

**Resposta correta:** Transferência de dados para fora: do Amazon RDS para a Internet

**Explicação:** A transferência de dados para fora do Amazon RDS para a Internet não é gratuita e deve ser incluída no cálculo de custos. Essa cobrança varia com base na quantidade de dados transferidos e é uma despesa comum em arquiteturas que envolvem clientes externos acessando dados na nuvem.

**Explicação geral:** A transferência de dados para fora, do Amazon RDS para a Internet, é um custo que precisa ser incluído no cálculo. Este é um item cobrado separadamente e é comum em aplicações onde os dados precisam ser acessados por usuários finais ou sistemas externos localizados fora da infraestrutura da AWS. Os custos variam com base no volume de dados transferidos. As transferências dentro da mesma zona de disponibilidade ou entre zonas de disponibilidade para replicação Multi-AZ são gratuitas, enquanto a transferência de entrada da Internet também é isenta de custos.

Amazon RDS Pricing

---

## Pergunta 45

Uma organização utiliza o Amazon S3 para armazenar arquivos em vários buckets, todos situados na mesma região e dentro de uma única conta AWS.

Neste cenário, qual é a quantidade máxima de buckets que podem ser criados por padrão e qual é o limite máximo que pode ser solicitado à AWS?

**Resposta correta:** 100 por padrão e 1.000 mediante solicitação.

**Explicação:** Por padrão, cada conta AWS pode criar até 100 buckets do S3. Esse limite pode ser expandido para um máximo de 1.000 buckets mediante solicitação ao suporte da AWS.

**Explicação geral:** O Amazon S3 permite, por padrão, que cada conta AWS crie até 100 buckets. Esse limite é suficiente para a maioria das aplicações. Caso a organização precise de mais buckets, é possível solicitar um aumento no limite até 1.000 buckets por conta, preenchendo uma solicitação ao suporte da AWS. É importante planejar o uso dos buckets para otimizar recursos, pois cada bucket pode conter uma quantidade ilimitada de objetos, e muitas vezes não é necessário criar múltiplos buckets para armazenar grandes volumes de dados.

Amazon S3 - Limites de Serviço

---

## Pergunta 46

Uma empresa planeja migrar uma aplicação interna de sua infraestrutura on-premises para a AWS. A aplicação armazena dados em um servidor de pequeno porte, com baixa latência e boa performance, exigindo até 16.000 IOPS e throughput de 1.000 MiB/s.

Qual categoria de disco o Arquiteto de Soluções deve recomendar para equilibrar custo e desempenho?

**Resposta correta:** SSD-GP3

**Explicação:** O SSD-GP3 é uma excelente escolha, pois oferece até 16.000 IOPS e throughput de até 1.000 MiB/s, atendendo aos requisitos da aplicação. Além disso, é mais econômico que o SSD-IO1, oferecendo um ótimo custo-benefício para cargas de trabalho de alta performance.

**Explicação geral:** O SSD-GP3 é a escolha ideal para aplicações que exigem alta performance e baixo custo. Ele oferece até 16.000 IOPS e 1.000 MiB/s de throughput, sendo perfeitamente adequado aos requisitos descritos. O GP3 permite escalar IOPS e throughput de forma independente do tamanho do volume, proporcionando flexibilidade e eficiência para diferentes cargas de trabalho. Ele é projetado para atender cenários de uso intensivo, como bancos de dados transacionais e sistemas de armazenamento de alto desempenho. Além disso, o GP3 é mais econômico que volumes premium como IO1 e IO2, tornando-o a opção mais vantajosa em termos de custo-benefício. Sua arquitetura moderna garante baixa latência e estabilidade em operações críticas, sem comprometer o orçamento.

Amazon EBS – Tipos de Volumes

---

## Pergunta 47

Um Arquiteto de Soluções está implementando uma Network ACL (NACL) para adicionar uma camada de segurança à sua VPC. A NACL deve atuar como um firewall para gerenciar o fluxo de dados entre as sub-redes. Um conjunto de regras foi configurado com base na sequência numérica, sendo que as regras de menor número têm prioridade. Com base nas regras configuradas, o Arquiteto de Soluções deseja entender o comportamento esperado.

Regras configuradas:

Tráfego de Entrada:

Regra número 100 : Autoriza o tráfego de dados para toda a rede.

Regra número 101: Nega o tráfego de dados para toda a rede.

Tráfego de Saída:

Regra número 100 : Nega o tráfego de dados para toda a rede.

Regra número 101: Autoriza o tráfego de dados para toda a rede.

Qual comportamento deve ser esperado?

**Resposta correta:** Tráfego de entrada permitido, tráfego de saída negado

**Explicação:** A Regra número 100 autoriza o tráfego de entrada para toda a rede, enquanto a Regra número 100 do tráfego de saída nega o fluxo de dados. As regras subsequentes (número 101) não têm efeito, pois as de menor número são executadas primeiro.

**Explicação geral:** As Network ACLs (NACLs) na AWS aplicam regras em sequência com base na prioridade numérica, onde números menores têm maior prioridade. Neste cenário:

Para o tráfego de entrada, a Regra número 100 autoriza todo o tráfego antes que a Regra número 101 possa negá-lo.

Para o tráfego de saída, a Regra número 100 nega todo o tráfego antes que a Regra número 101 possa autorizá-lo.

Portanto, o comportamento esperado é: tráfego de entrada permitido e tráfego de saída negado. Network ACLs - AWS Documentation

---

## Pergunta 48

A fim de assegurar a integridade e segurança dos bancos de dados, um Arquiteto de Soluções sugeriu que os DBAs de sua empresa efetuem backups do RDS.

Quais são os elementos fundamentais desse procedimento?

(selecione 3 alternativas)

**Respostas corretas:**
- **A Retenção de uma backup pode ser configurada entre 0 e 35 dias**
  - *Explicação:* Os backups automáticos do RDS permitem configurar a retenção dos dados dentro desse intervalo, garantindo flexibilidade para atender aos requisitos de conformidade e retenção.
- **A primeira snapshot no S3 é completa, as demais são incrementais**
  - *Explicação:* O AWS RDS realiza a primeira snapshot de forma completa, armazenando todos os dados no S3. As subsequentes capturam apenas as alterações desde o último backup, otimizando o armazenamento e os custos.
- **Por padrão a janela de bakcup automáticos é de 30 minutos**
  - *Explicação:* O AWS RDS define uma janela de 30 minutos para realizar backups automáticos diariamente, durante o período especificado, minimizando impacto no desempenho da aplicação.

**Explicação geral:** O Amazon RDS oferece duas opções principais de backup para bancos de dados: backups automáticos e snapshots manuais. Os backups automáticos são habilitados por padrão e permitem a recuperação pontual dentro de um período de retenção configurável, de 0 a 35 dias. A primeira cópia de segurança no S3 é completa, enquanto os backups subsequentes são incrementais, reduzindo espaço e custos. Além disso, snapshots manuais podem ser criados a qualquer momento e são armazenados indefinidamente até serem excluídos. A janela de backup automático é configurada para um período de 30 minutos, minimizando impacto no desempenho do banco. Esses backups são fundamentais para recuperação em casos de falhas, corrupção ou exclusão acidental. O RDS também facilita a restauração, criando uma nova instância a partir dos backups, com alta confiabilidade.

Amazon RDS - Backup

---

## Pergunta 49

Uma empresa global busca implementar uma plataforma de rede social interna para seus mais de 500 mil funcionários espalhados pelo mundo. A estrutura do banco de dados para essa solução será orientada por grafos e implementada através do modelo IaaS.

Como um Arquiteto de Soluções deve proceder para selecionar o recurso mais apropriado para armazenar os dados para essa solução?

**Resposta correta:** Acessar o Console da AWS; Selecionar o serviço EC2; Escolher a instância EC2 otimizada para memória; Configurar os detalhes da instância; Instalar o banco de dados em grafo;

**Explicação:** Instâncias EC2 otimizadas para memória são ideais para bancos de dados em grafo, pois oferecem a capacidade de gerenciar eficientemente grandes volumes de dados armazenados na memória, garantindo alta performance na navegação entre nós e relações.

**Explicação geral:** Para implementar um banco de dados em grafo no modelo IaaS, o Amazon EC2 é a escolha apropriada, oferecendo controle total sobre o ambiente. Instâncias otimizadas para memória são ideais, já que bancos de dados em grafo exigem alto desempenho na navegação e manipulação de dados armazenados na memória. Esse modelo garante flexibilidade e desempenho, atendendo às demandas de uma rede social interna com grande volume de dados.

Amazon EC2 Instance Types

---

## Pergunta 50

Uma agência de turismo deseja lançar um site acessível por meio de um domínio específico. O site será hospedado no WordPress em uma instância Amazon EC2, e o domínio será registrado e configurado no Amazon Route 53.

Que tipo de registro alias (record alias) o Arquiteto de Soluções deve configurar no Route 53 para essa integração?

**Resposta correta:** Criar um registro A no Route 53, apontando para o endereço IP público ou DNS da instância EC2.

**Explicação:** O registro A é usado para mapear um domínio para um endereço IPv4. Nesse caso, o registro será configurado para apontar para o IP público ou o DNS da instância EC2 onde o WordPress está hospedado, tornando o site acessível pelo domínio configurado no Route 53.

**Explicação geral:** Para tornar um site hospedado em uma instância EC2 acessível por meio de um domínio registrado no Amazon Route 53, o registro A é o mais apropriado. Ele associa o domínio ao endereço IPv4 público ou ao DNS da instância EC2. Essa configuração é comum em implementações simples, mas pode ser complementada com o uso de um Elastic Load Balancer (ELB) para maior resiliência e escalabilidade. Configurações adicionais, como habilitação de HTTPS com certificados SSL/TLS, devem ser realizadas separadamente, utilizando serviços como o AWS Certificate Manager (ACM).

Amazon Route 53 – Tipos de Registros

---

## Pergunta 51

Uma organização busca simplificar o acesso ao console da AWS por meio de um processo de logon único (SSO - Single Sign-On). Os usuários poderão autenticar-se em um portal da empresa, hospedado por um provedor de identidade (IdP), escolher uma opção para acessar a AWS e serem automaticamente redirecionados para o console, sem a necessidade de inserir informações adicionais de login.

O que um Arquiteto de Soluções deve realizar para atender a essa necessidade?

**Resposta correta:** Configurar autenticação federada com SAML 2.0 para permitir que os usuários autentiquem-se no IdP e acessem automaticamente o console da AWS.

**Explicação:** O padrão SAML 2.0 é suportado pela AWS e é amplamente utilizado para autenticação federada e SSO, permitindo que os usuários sejam redirecionados automaticamente ao console da AWS após autenticação no IdP.

**Explicação geral:** O padrão SAML 2.0 (Security Assertion Markup Language 2.0) é suportado pela AWS para autenticação federada e SSO. Ele permite que os usuários autentiquem-se em um portal corporativo gerenciado por um provedor de identidade (IdP), como o Active Directory, e sejam automaticamente redirecionados para o console da AWS sem necessidade de fornecer credenciais adicionais. O SAML 2.0 garante segurança, escalabilidade e conformidade em ambientes corporativos.

SAML Authentication with AWS

---

## Pergunta 52

Uma fintech precisa configurar uma rede personalizada para atender a requisitos específicos, como controle de sub-redes, roteamento e segurança. Sobre redes personalizadas e suas implementações, quais afirmações são verdadeiras? (Selecione 3 alternativas)

**Respostas corretas:**
- **Configurar VPCs personalizadas para ajustar roteamento, sub-redes e gateways de forma flexível, adaptando-se às necessidades específicas da aplicação.**
  - *Explicação:* VPCs personalizadas permitem configurar sub-redes, tabelas de roteamento, gateways NAT e outros recursos, proporcionando flexibilidade total no design da rede.
- **Configurar VPCs personalizadas com a opção de adicionar gateways VPN para conectar redes locais à nuvem AWS.**
  - *Explicação:* VPCs personalizadas permitem configurar gateways VPN para conectar redes locais (on-premise) à infraestrutura da AWS, possibilitando uma arquitetura híbrida segura e eficiente.
- **Configurar várias VPCs personalizadas em uma única Região para atender a diferentes necessidades de aplicação.**
  - *Explicação:* É possível criar muitas VPCs personalizadas em uma única Região, permitindo a separação lógica de aplicações ou ambientes, como produção, desenvolvimento e teste.

**Explicação geral:** AWS VPC é um serviço que permite criar redes virtuais privadas na nuvem da AWS. Uma Região pode conter várias VPCs personalizadas, o que permite arquitetos configurarem redes específicas para diferentes aplicações ou ambientes. As VPCs personalizadas oferecem total flexibilidade para ajustar sub-redes, tabelas de roteamento, gateways NAT e VPN, possibilitando um design de rede adaptado às necessidades da aplicação. Isso as torna ideais para arquiteturas que exigem conectividade híbrida, segurança e controle detalhado. Amazon VPC

---

## Pergunta 53

Uma organização deseja garantir que seu website principal, replicado em seis Regiões da AWS, ofereça alto desempenho e a melhor experiência possível aos usuários. O objetivo é reduzir os tempos de resposta às requisições, direcionando os usuários para a Região mais próxima ou com menor latência.

Como o Route 53 pode ser configurado para atender a esse requisito?

**Resposta correta:** Implementar a política de roteamento Latency; Configurar registros DNS para todas as seis Regiões, permitindo que o Route 53 direcione os usuários para a Região com menor latência.

**Explicação:** A política Latency Routing Policy é ideal para distribuir tráfego com base na latência entre usuários e Regiões AWS. Isso garante tempos de resposta mínimos e melhora a experiência do usuário. Implementar a política de roteamento Simple; Configurar um único registro DNS que aponta para um endereço IP em uma das Regiões.

**Explicação geral:** Latency Routing Policy no Amazon Route 53 é a configuração ideal para direcionar usuários à Região da AWS que oferece a menor latência com base na localização deles. Essa política melhora significativamente a experiência do usuário, garantindo tempos de resposta mínimos. Quando os usuários fazem uma solicitação, o Route 53 determina a Região com menor latência e direciona o tráfego para ela, otimizando o desempenho do website replicado em várias Regiões. Amazon Route 53 Latency-Based Routing

---

## Pergunta 54

Uma plataforma de e-commerce pretende adotar o AWS Auto Scaling para monitorar seus servidores e ajustar automaticamente a capacidade de processamento de acordo com a demanda, garantindo desempenho consistente e custos reduzidos. O Arquiteto de Soluções precisa configurar corretamente os componentes necessários para que as instâncias sejam inicializadas com configurações de segurança, grupos de acesso e parâmetros definidos.

Quais componentes devem ser incluídos para garantir eficiência e segurança?

**Resposta correta:** Launch Template para armazenar a AMI, os Security Groups e as chaves de acesso necessários para configurar as instâncias durante o Auto Scaling.

**Explicação:** O Launch Template é essencial para configurar o AWS Auto Scaling, pois ele permite armazenar configurações detalhadas, como AMI, Security Groups e chaves de acesso, garantindo escalabilidade eficiente e flexível.

**Explicação geral:** Launch Template é o componente ideal para configurar o AWS Auto Scaling. Ele armazena informações essenciais, como AMI, tipos de instância, Security Groups e configurações de chaves de acesso, permitindo que as instâncias sejam inicializadas corretamente durante o processo de escalabilidade. Além disso, o Launch Template oferece suporte a instâncias spot e maior flexibilidade em comparação ao Launch Configuration, garantindo eficiência e segurança operacional. Launch Template – AWS

---

## Pergunta 55

Uma startup deseja lançar rapidamente uma aplicação móvel para dispositivos iOS e Android, incluindo funcionalidades de cadastro, login e controle de acesso. A solução precisa ser escalável, oferecer suporte a autenticação com provedores sociais e empresariais, e possibilitar futuras extensões de segurança, como MFA.

O que um arquiteto de soluções deve recomendar para implementar essa solução de forma eficiente?

**Resposta correta:** Configurar o Amazon Cognito para gerenciar autenticação e controle de acesso, integrando provedores sociais (Apple, Google, Facebook) e empresariais via SAML 2.0 ou OpenID Connect. Adicionar pools de usuários e integração com AWS Lambda para customizar fluxos de autenticação.

**Explicação:** O Amazon Cognito é ideal para gerenciamento de identidade, oferecendo suporte nativo a autenticação social e empresarial. Ele permite criar pools de usuários para gerenciar contas e fluxos de autenticação customizáveis com AWS Lambda, garantindo flexibilidade para atender a requisitos futuros. A integração com SAML 2.0 e OpenID Connect assegura compatibilidade com ambientes empresariais.

**Explicação geral:** O Amazon Cognito é a escolha mais eficiente e escalável para gerenciar autenticação e controle de acesso em aplicativos móveis. Ele oferece integração nativa com provedores sociais (como Apple e Google) e empresariais (via SAML 2.0 e OpenID Connect), além de suporte a extensões de segurança como MFA. Outras opções, como API Gateway ou IAM Identity Center, adicionam complexidade desnecessária e não atendem plenamente às necessidades da aplicação. Soluções manuais, como bancos de dados para autenticação, são mais propensas a falhas e demandam maior esforço de desenvolvimento, tornando-as inadequadas para startups que buscam agilidade.

Amazon Cognito

---

## Pergunta 56

Uma aplicação baseada em eventos e microsserviços troca milhares de mensagens diariamente para disparar processos críticos e auxiliares. Enquanto os processos críticos exigem alta disponibilidade, os processos auxiliares podem ser executados em qualquer momento do dia, sem impacto na operação. Para otimizar os custos relacionados às instâncias EC2 onde esses serviços auxiliares são executados, o Arquiteto de Soluções deve selecionar o modelo de pagamento mais apropriado.

Qual abordagem relacionada a modelo de pagamento seria mais adequada para essa implementação?

**Resposta correta:** Configurar instâncias Spot para os serviços auxiliares, permitindo que sejam executados em horários de baixa demanda de recursos, otimizando os custos da aplicação.

**Explicação:** Instâncias Spot são ideais para serviços auxiliares que podem ser interrompidos e reprogramados, já que oferecem descontos significativos em comparação às instâncias sob demanda e reservadas.

**Explicação geral:** Instâncias Spot são a escolha ideal para processos auxiliares que podem ser adiados ou reexecutados em horários alternativos, pois oferecem até 90% de desconto em comparação às instâncias sob demanda. Elas aproveitam capacidade ociosa na AWS, reduzindo custos significativamente. Essa flexibilidade é perfeita para serviços auxiliares que não exigem alta disponibilidade contínua, ajudando a equilibrar eficiência econômica com funcionalidade. Amazon EC2 Spot Instances

---

## Pergunta 57

Uma aplicação web está configurada com um Auto Scaling Group que pode expandir de 1 a 10 instâncias EC2 conforme a demanda. O Arquiteto de Soluções precisa configurar os parâmetros do Auto Scaling Group manualmente para garantir o funcionamento adequado e eficiente da aplicação.

O que ele deve configurar nesta solução? (Selecione 3 alternativas)

**Respostas corretas:**
- **Configurar o tamanho mínimo (min size) para garantir que sempre haja pelo menos 1 instância em execução, mesmo com baixa demanda.**
  - *Explicação:* O parâmetro "tamanho mínimo" define o número mínimo de instâncias que o Auto Scaling Group deve manter em execução, garantindo a disponibilidade mínima do serviço.
- **Definir a capacidade desejada (desired capacity) para especificar o número exato de instâncias que o Auto Scaling Group deve manter em operação.**
  - *Explicação:* A "capacidade desejada" permite que você defina manualmente o número ideal de instâncias que o Auto Scaling Group deve manter em funcionamento em condições normais.
- **Ajustar o tamanho máximo (max size) para limitar o número máximo de instâncias a 10, evitando custos excessivos durante picos de demanda.**
  - *Explicação:* Correta. O parâmetro "tamanho máximo" define o limite superior de instâncias que podem ser criadas pelo Auto Scaling Group, controlando custos e recursos.

**Explicação geral:** A configuração manual de um Auto Scaling Group (ASG) permite criar e gerenciar um grupo de instâncias que se ajusta automaticamente à demanda. Primeiro, você define uma launch configuration ou um launch template com as especificações da instância (tipo, AMI, etc.). Em seguida, configura parâmetros como o número mínimo, desejado e máximo de instâncias. Você também pode associar métricas (CPU, tráfego de rede) e regras de escalabilidade para ajustar o número de instâncias automaticamente. Entre os benefícios, destacam-se a alta disponibilidade, escalabilidade automatizada, redução de custos ao ajustar recursos sob demanda, facilidade de recuperação de falhas, balanceamento de carga eficiente e desempenho otimizado em momentos de pico. É ideal para ambientes dinâmicos com demandas variáveis.

Auto Scaling Groups na AWS

---

## Pergunta 58

Uma empresa utiliza o API Gateway para disponibilizar diversos serviços para consumidores internos e terceiros. Agora, está avaliando maneiras de reduzir custos associados à operação desses serviços.

Quais ações um Arquiteto de Soluções pode implementar para otimizar os custos, garantindo eficiência, segurança e funcionalidade para consumidores internos e terceiros?

**Resposta correta:** Substituir conexões WebSocket de longa duração por REST APIs com requisições assíncronas e configurar throttling para controlar o tráfego.

**Explicação:** WebSocket mantém conexões abertas, o que pode gerar custos mais altos em cenários de baixa atividade. APIs REST com mensagens assíncronas reduzem custos ao usar chamadas eventuais, enquanto o throttling evita consumo excessivo e custos inesperados.

**Explicação geral:** O API Gateway é um serviço escalável e gerenciado, mas pode ter custos significativos se não for configurado corretamente. A substituição de WebSockets por APIs REST assíncronas reduz custos em cenários de baixa atividade, enquanto o caching diminui chamadas redundantes ao backend, economizando recursos. Aumentar throughput ou substituir o API Gateway por EC2 não contribui para a redução de custos, mas aumenta complexidade e gastos desnecessários. A combinação de estratégias como caching e requisições otimizadas mantém eficiência, segurança e economia.

API websocket

---

## Pergunta 59

Uma equipe de desenvolvimento está criando uma aplicação que exige que todos os dados sejam criptografados antes de serem armazenados em bases de dados. Para atender a essa necessidade, a equipe decidiu utilizar as SDKs da AWS para integrar operações de criptografia diretamente na aplicação. Quais são os passos recomendados para implementar essa solução?

**Resposta correta:** Autenticar-se nas credenciais da AWS na SDK e utilizar o método da SDK  encrypt para integrar operações de criptografia usando a API do AWS Key Management Service (KMS); Configurar as permissões adequadas

**Explicação:** O AWS KMS é o serviço recomendado para realizar operações de criptografia. Usar o método encrypt na SDK permite integrar a criptografia diretamente na aplicação, utilizando chaves gerenciadas pelo KMS. Configurar permissões no IAM é essencial para garantir o acesso seguro ao KMS.

**Explicação geral:** Para criptografar dados antes de armazená-los, o AWS Key Management Service (KMS) é a solução ideal. Ele permite gerenciar chaves de criptografia de forma segura e executar operações de criptografia e descriptografia diretamente na aplicação por meio das SDKs da AWS. O método encrypt da SDK é utilizado para criptografar dados, garantindo que os dados sejam protegidos antes de serem armazenados. Além disso, é essencial configurar permissões no IAM para conceder acesso seguro ao KMS.

AWS KMS - Developer Guide

---

## Pergunta 60

Um Arquiteto de Soluções está desenvolvendo uma arquitetura de VPC que consiste em seis sub-redes distribuídas em duas zonas de disponibilidade. A arquitetura hospedará aplicações que utilizam instâncias do Amazon EC2 e bancos de dados no Amazon RDS. Cada zona de disponibilidade inclui:

Uma sub-rede pública para balanceadores de carga ou outros serviços acessíveis externamente.

Uma sub-rede privada para instâncias de aplicação.

Uma sub-rede dedicada para bancos de dados.

O requisito principal é garantir que apenas as instâncias do EC2 nas sub-redes privadas possam acessar os bancos de dados no RDS. Qual solução atenderá a esses requisitos?

**Resposta correta:** Criar um grupo de segurança que permita o tráfego de entrada do grupo de segurança atribuído às instâncias nas sub-redes privadas. Anexar o grupo de segurança às instâncias de banco de dados.

**Explicação:** Essa configuração garante que apenas as instâncias nas sub-redes privadas tenham acesso aos bancos de dados no RDS. O uso de grupos de segurança é uma abordagem eficaz para gerenciar o tráfego entre diferentes sub-redes e recursos na AWS.

**Explicação geral:** Na AWS, os grupos de segurança são usados para controlar o tráfego de entrada e saída de recursos. Ao configurar um grupo de segurança para permitir o tráfego de entrada proveniente apenas do grupo de segurança atribuído às instâncias nas sub-redes privadas, o Arquiteto de Soluções garante que somente essas instâncias possam acessar os bancos de dados no RDS. Essa configuração é simples, eficaz e segue as melhores práticas de segurança na AWS. AWS Security Groups

---

## Pergunta 61

Uma aplicação utiliza o DynamoDB para armazenar dados com um tamanho médio de aproximadamente 4KB. Atualmente as operações de leitura desses dados são transacionais, embora isso não seja necessário para os processos de negócios que os utilizam.

Qual seria a estimativa de economia se as operações de leitura fossem modificadas para serem fortemente consistentes e eventualmente consistentes , respectivamente?

**Resposta correta:** fortemente consistente 50%; eventualmente consistente 75%

**Explicação:** Operações de leitura transacionais consomem o dobro da capacidade de leitura de operações fortemente consistentes e o quádruplo da capacidade de operações eventualmente consistentes. Assim, mudar de transacional para fortemente consistente reduz os custos em 50%, e para eventualmente consistente reduz em 75%.

**Explicação geral:** No Amazon DynamoDB, operações de leitura transacionais consomem o dobro de capacidade de leitura de uma operação fortemente consistente e quatro vezes mais do que uma operação eventualmente consistente. Portanto:

Alterar de transacional para fortemente consistente reduz o custo em 50%.

Alterar de transacional para eventualmente consistente reduz o custo em 75%.

Essa redução ocorre porque operações eventualmente consistentes são mais leves em termos de uso de capacidade de leitura, tornando-as mais econômicas para workloads que podem tolerar atrasos ou dados inconsistentes temporariamente.

Unidade de solicitação de leitura: as chamadas de API para ler dados de tabelas são cobradas em unidades de solicitação de leitura. As unidades de leitura do DynamoDB podem ser fortemente consistentes, eventualmente consistentes ou transacionais.

Para itens com tamanho de até 4 KB:

- uma  solicitação transacional exige 2 unidades de solicitação de leitura.

- uma solicitação fortemente consistente de até 4 KB exige 1 unidade de solicitação de leitura

- uma solicitação eventualmente consistente exige 1/2 unidade de solicitação de leitura e

Amazon DynamoDB Pricing

Nota

Além das escritas e leituras, o DynamoDb também é cobrado pelo armazenamento em GB por mês.

---

## Pergunta 62

Um banco busca implementar um microsserviço de verificação de autorizações para determinar se um usuário específico tem permissão para aprovar processos de crédito. A solução exige a persistência de dados em formato JSON para associar usuários, processos e informações de maneira não estruturada.

Como seria possível persistir esses dados de forma mais apropriada?

**Resposta correta:** Configurar tabelas no DynamoDB, permitindo armazenamento e consulta flexível de dados em formato JSON com alta disponibilidade.

**Explicação:** O DynamoDB é um banco de dados NoSQL gerenciado que suporta armazenamento de documentos JSON. Ele permite consultas rápidas e escaláveis em dados não estruturados ou semiestruturados, como associações de usuários e processos, garantindo alta disponibilidade e baixa latência, ideal para microsserviços.

**Explicação geral:** O Amazon DynamoDB é a melhor escolha para persistir dados em formato JSON devido à sua arquitetura NoSQL flexível, suporte nativo a documentos JSON e capacidade de lidar com alta carga transacional. Ele é otimizado para microsserviços que requerem baixa latência e alta escalabilidade. Com o DynamoDB, os dados podem ser armazenados de forma não estruturada, permitindo consultas rápidas e dinâmicas, essenciais para sistemas de verificação de autorizações. Além disso, ele é totalmente gerenciado, reduzindo a necessidade de administração manual.

Amazon DynamoD

---

## Pergunta 63

Uma empresa implementou um site em três versões distintas, cada uma adaptada ao idioma e às nuances culturais de usuários em diferentes países. Cada versão do site está hospedada em uma região específica da AWS, levando em conta as particularidades culturais e regionais de cada localidade. O Arquiteto de Soluções precisa configurar o Route 53 para direcionar os usuários automaticamente à versão do site mais adequada à sua localização.

Que política de roteamento pode ser empregada para atender a esse requisito?

**Resposta correta:** Configurar a Geolocation routing policy (Política de roteamento de localização geográfica); Direcionar os usuários com base em sua localização geográfica para a versão do site mais apropriada.

**Explicação:** A Geolocation routing policy permite direcionar os usuários com base no país ou região de origem, facilitando a entrega da versão do site adaptada às nuances culturais e idiomas locais.

**Explicação geral:** Geolocation Routing Policy no Amazon Route 53 permite direcionar usuários com base na localização geográfica de origem. Isso é ideal para situações em que é necessário oferecer conteúdo adaptado a culturas ou idiomas específicos, como versões de sites regionais. Com essa política, o Route 53 utiliza o endereço IP do usuário para determinar sua localização e direcioná-lo automaticamente à versão apropriada do site, garantindo uma experiência personalizada e relevante. Amazon Route 53 Geolocation Routing Policy

---

## Pergunta 64

O site de vendas de um clube de vinhos tem enfrentado períodos de indisponibilidade total para alguns clientes. Como contingência, decidiu-se hospedar um site estático em um bucket do S3 com informações básicas, que será exibido sempre que o sistema principal estiver indisponível.

Qual procedimento deve ser implementado no Amazon Route 53 para gerenciar o tráfego nessa solução?

**Resposta correta:** Criar uma política de roteamento de failover no Route 53, configurar os registros DNS primário e secundário e integrar o bucket S3 como destino para situações de falha.

**Explicação:** A Failover Routing Policy é projetada para cenários de alta disponibilidade. Com ela, é possível configurar um destino primário (sistema principal) e um secundário (bucket S3). Quando o health check detectar falhas no sistema principal, o Route 53 redirecionará automaticamente o tráfego para o bucket S3, mantendo o site acessível.

**Explicação geral:** A Failover Routing Policy no Route 53 é a solução ideal para implementar um mecanismo de contingência, redirecionando o tráfego automaticamente para o bucket S3 quando o sistema principal estiver fora do ar. Ela utiliza health checks para monitorar o endpoint primário (sistema principal) e ativa o secundário (bucket S3) em caso de falha. Esse método garante alta disponibilidade e mantém a experiência dos clientes mesmo em situações de interrupção no site principal.

Amazon Route 53 – Failover Routing Policy

---

## Pergunta 65

Uma empresa planeja desenvolver uma aplicação para consulta de especificações e preços de produtos. O Arquiteto de Soluções decidiu instâncias EC2 para a camada web em uma sub-rede pública, bancos de dados em uma sub-rede privada, e implementar balanceamento de carga com acesso à internet.

Qual configuração tornaria essa arquitetura resiliente usando o menor número de serviços?

**Resposta correta:** Configurar 1 Gateway de internet, 1 ELB, 4 subredes, 4 instâncias EC2

**Explicação:** Um único Gateway de Internet (IGW) é suficiente para a VPC, pois ele atende a todas as sub-redes públicas. Um ELB (Elastic Load Balancer) pode balancear o tráfego entre as 4 instâncias EC2, distribuídas em 4 sub-redes (preferencialmente em diferentes zonas de disponibilidade). Essa configuração é resiliente, econômica e segue as melhores práticas.

**Explicação geral:** A configuração mais eficiente e alinhada às boas práticas da AWS é 1 Gateway de Internet, 1 ELB, 4 sub-redes e 4 instâncias EC2. O Gateway de Internet é suficiente para fornecer conectividade pública à VPC, enquanto um único ELB gerencia o balanceamento de tráfego entre as 4 instâncias EC2, preferencialmente distribuídas em sub-redes associadas a diferentes zonas de disponibilidade.

Gateway de Internet (IGW): O IGW é altamente resiliente, gerenciado pela AWS e projetado para ser altamente disponível em toda a região, sem ponto único de falha. Ele fornece conectividade para todas as sub-redes públicas da VPC.

Elastic Load Balancer (ELB): O ELB distribui tráfego entre instâncias EC2 em várias zonas de disponibilidade, garantindo que, em caso de falha de uma instância ou zona, o tráfego seja redirecionado para instâncias saudáveis.

Sub-redes: A resiliência é alcançada ao distribuir sub-redes em diferentes zonas de disponibilidade, protegendo contra falhas regionais e permitindo failover automático.

Instâncias EC2: Resiliência é melhorada ao usar instâncias em múltiplas zonas, combinadas com Auto Scaling Groups para substituição automática de instâncias com falha.

Juntos, esses componentes garantem alta disponibilidade e recuperação rápida de falhas

Resiliência na AWS

---
