# Aula 02 — Arquitetura de Redes na AWS: VPC, Roteamento, Controle de Tráfego e Conectividade Híbrida

Domínio 1: Arquiteturas Seguras (30%) & Domínio 2: Arquiteturas Resilientes (26%) | Semana 1 de 12 | Preparação para Fev/Mar 2027


# 1. Visão Arquitetural e Conceitos Fundamentais de VPC


## Design de CIDR e Sub-redes

- Blocos CIDR IPv4: Uma Amazon Virtual Private Cloud (VPC) opera em um bloco CIDR IPv4 primário variando de /16 (65.536 endereços) a /28 (16 endereços). Após a criação, é possível anexar até 4 blocos CIDR secundários.

- Reserva Obrigatória de IPs pela AWS: Em toda sub-rede provisionada, a AWS reserva compulsoriamente os primeiros 4 endereços e o último endereço de rede (total de 5 IPs indisponíveis para instâncias):

- .0: Network Address (endereço de identificação da rede).

- .1: Reservado para o VPC Router interno.

- .2: Reservado para o serviço interno de DNS da AWS (Amazon Route 53 Resolver).

- .3: Reservado para uso futuro pela AWS.

- .255: Network Broadcast Address (a AWS não suporta broadcast físico, mas reserva o endereço).

- Cálculo de Capacidade: Uma sub-rede /24 possui 256 IPs teóricos, disponibilizando exatamente 251 IPs utilizáveis para workloads.


## Sub-rede Pública vs. Sub-rede Privada

- Definição por Roteamento: A classificação de uma sub-rede decorre exclusivamente de sua Route Table associada e da atribuição de endereços IP roteáveis.

- Sub-rede Pública: A tabela de rotas contém explicitamente 0.0.0.0/0 apontando para o Internet Gateway (IGW) anexado à VPC. As instâncias devem possuir Public IPv4 ou Elastic IP (EIP).

- Sub-rede Privada: Não possui rota direta para o IGW. Para comunicação unidirecional de saída à internet (ex.: patches de segurança), a rota padrão 0.0.0.0/0 aponta para um NAT Gateway situado em uma sub-rede pública. Se a sub-rede for estritamente isolada, ela não contém nenhuma rota externa padrão.

- Egress-Only Internet Gateway (IPv6): Como todo endereço IPv6 é público e globalmente roteável, o Egress-Only IGW permite tráfego de saída com preservação de estado (stateful egress) para instâncias IPv6 privadas, bloqueando integralmente qualquer conexão iniciada de fora para dentro.


## Camadas de Defesa: Security Groups vs. Network Access Control Lists (NACLs)

| Dimensão Técnica | Security Group (SG) | Network ACL (NACL) |
| --- | --- | --- |
| Escopo de Atuação | Elastic Network Interface (ENI) da instância | Limite de fronteira da Sub-rede |
| Modelo de Estado | Stateful (retorno é aceito automaticamente) | Stateless (ida e volta exigem regras explícitas) |
| Portas Efêmeras | Gerenciadas automaticamente pelo tracking interno | Exige regra explícita de retorno para portas 1024–65535 |
| Tipos de Regras | Apenas regras de Permissão (Allow) | Regras de Permissão (Allow) e Negação (Deny) |
| Ordem de Avaliação | Todas as regras são processadas em conjunto | Avaliação sequencial estrita por ordem numérica crescente |
| Casos Críticos de Exame | Filtragem granular por SG-ID entre camadas lógicas | Bloqueio imediato de IPs/CIDRs maliciosos via Deny |

```mermaid
flowchart LR
    T[Tráfego] --> NACL[Network ACL<br/>stateless]
    NACL --> SG[Security Group<br/>stateful]
    SG --> R[Recurso]
```


## Conectividade Privada com Serviços AWS: VPC Endpoints

- Gateway VPC Endpoint: Recurso gratuito, sem impacto de taxa de transferência horária. Integra-se diretamente à Route Table da sub-rede injetando um Prefix List (pl-xxxxxxx). Suporta estritamente dois serviços: Amazon S3 e Amazon DynamoDB. Não é acessível via conexões de fora da VPC (Direct Connect, VPN ou Peering).

- Interface VPC Endpoint (AWS PrivateLink): Cria uma interface de rede elástica dedicada (ENI) com endereço IP privado dentro da sub-rede. Suporta dezenas de serviços AWS (CloudWatch, Secrets Manager, SQS, SNS, Kinesis, etc.) e serviços hospedados em contas de terceiros. Tráfego cobrado por hora de endpoint e por gigabyte processado. Permite resolução e acesso a partir de redes on-premises via Direct Connect/VPN.


## Conectividade Inter-VPC e Híbrida

- VPC Peering: Conexão de roteamento ponto a ponto (1-para-1). O tráfego trafega pela espinha dorsal da AWS com criptografia física. Não é transitivo (se VPC A conecta com B, e B conecta com C, A não se comunica com C). Requer que não haja sobreposição de blocos CIDR. Complexidade de gestão escala quadraticamente em malha completa: N(N - 1) / 2.

- AWS Transit Gateway (TGW): Roteador regional gerenciado (hub-and-spoke) altamente escalável. Suporta transitividade nativa, segmentação avançada por múltiplas Route Tables de trânsito, agregação de dezenas/centenas de VPCs, AWS Direct Connect Gateway e conexões AWS Site-to-Site VPN com terminação centralizada e balanceamento ECMP.


# 2. Fluxos de Tráfego e Topologias de Rede (Diagramas Estruturados)


## Topologia Multi-AZ de VPC com Segmentação Pública/Privada e Endpoints

Arquitetura de referência com sub-redes públicas (ALB + NAT Gateway zonal por Availability Zone) e sub-redes privadas (instâncias EC2 conectando-se privadamente ao Amazon S3 via Gateway VPC Endpoint sem custo e ao CloudWatch Logs / Secrets Manager via Interface VPC Endpoint / AWS PrivateLink).

```mermaid
flowchart TD
    U[Usuários] --> IGW[Internet Gateway]
    IGW --> ALB[Application Load Balancer]

    subgraph VPC
        ALB --> A1[Sub-rede pública AZ-A]
        ALB --> A2[Sub-rede pública AZ-B]
        A1 --> EC1[EC2 privada AZ-A]
        A2 --> EC2[EC2 privada AZ-B]
        EC1 --> RDS[(Banco de dados)]
        EC2 --> RDS
        EC1 --> VPCE[VPC Endpoint]
        EC2 --> VPCE
    end

    VPCE --> S3[Amazon S3]
```


## Topologia Hub-and-Spoke com AWS Transit Gateway e Conectividade Híbrida

Arquitetura centralizada e transitiva conectando VPCs de Produção (10.10.0.0/16) e Desenvolvimento (10.20.0.0/16) ao AWS Transit Gateway, integrado ao Data Center On-Premises (192.168.0.0/16) via AWS Direct Connect (link primário dedicado com BGP) e AWS Site-to-Site VPN (link secundário criptografado de failover).

```mermaid
flowchart LR
    DC[Data Center] -->|VPN / Direct Connect| TGW[AWS Transit Gateway]
    TGW --> PROD[Spoke: VPC Produção]
    TGW --> DEV[Spoke: VPC Desenvolvimento]
    TGW --> SEC[Spoke: VPC Segurança]
    TGW --> SH[Spoke: Shared Services]
```


# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| Cenário / Requisito | Solução Ideal Arquitetada | Distratores Descartados | Justificativa Técnica do Trade-off |
| --- | --- | --- | --- |
| Acesso de saída à internet para instâncias privadas | NAT Gateway Gerenciado | NAT Instance em instância EC2 autogerenciada | NAT Gateway é totalmente gerenciado pela AWS, escala nativamente até 45 Gbps, possui alta disponibilidade zonal integrada e dispensa scripts de failover, gestão de patch do SO ou desativação de Source/Destination Check. |
| Acesso privado e de menor custo a S3 e DynamoDB | Gateway VPC Endpoint | NAT Gateway ou Interface VPC Endpoint | Gateway VPC Endpoint não gera custos por hora nem cobrança por gigabyte trafegado, roteando o tráfego de S3/DynamoDB diretamente na tabela de rotas sem consumir largura de banda do NAT Gateway. |
| Compartilhar aplicação SaaS entre VPCs sem expor IPs | AWS PrivateLink (Endpoint Service) | VPC Peering ou Transit Gateway com roteamento total | O PrivateLink expõe exclusivamente a porta e o serviço de rede através de uma ENI privada, eliminando riscos de sobreposição de CIDR (endereçamento IP duplicado) e impedindo o acesso irrestrito de rede entre contas. |
| Bloqueio emergencial de IP atacante ou CIDR malicioso | Network ACL (Regra de Deny explícita) | Regras no Security Group ou filtragem por firewall de SO | Security Groups não suportam regras de rejeição (Deny), avaliando apenas permissões (Allow). A NACL intercepta pacotes maliciosos na borda da sub-rede antes do processamento pela ENI da instância. |
| Conexão de malha ampla entre 50+ VPCs e Data Center | AWS Transit Gateway (TGW) | Malha de VPC Peering Full-Mesh [N(N-1)/2] | Para 50 VPCs, o VPC Peering exigiria configurar e gerenciar 1.225 conexões ponto a ponto não transitivas. O Transit Gateway centraliza o roteamento com apenas 50 attachments, simplificando tabelas de rotas e segurança. |


# 4. Boas Práticas nos 4 Pilares do Exame


## Segurança

- Princípio do Menor Privilégio na Rede: Construa Security Groups com regras de entrada autorizando exclusivamente o identificador de segurança (sg-xxxxxxx) do recurso de origem (ex.: o SG das instâncias de backend libera tráfego na porta 8080 apenas com origem no SG do ALB, rejeitando faixas de CIDR abertas).

- VPC Flow Logs: Habilite a captura de metadados IP no nível de VPC, Sub-rede ou ENI para inspecionar chamadas autorizadas (ACCEPT) e bloqueios (REJECT). Os registros devem ser exportados para o Amazon S3 para conformidade e auditoria, ou para o CloudWatch Logs para acionamento de alarmes e análises forenses via CloudWatch Contributor Insights.

- Isolamento de Egress IPv6: Adote Egress-Only Internet Gateways para sub-redes IPv6 privadas em substituição ao IGW comum, assegurando comunicação de saída sem permitir inbound (scanning externo).


## Resiliência

- Eliminação de Single Point of Failure (SPOF) no NAT: Como o NAT Gateway é um recurso estritamente zonal, posicione um NAT Gateway independente por Zona de Disponibilidade. Configure a tabela de rotas de cada sub-rede privada para apontar exclusivamente para o NAT Gateway alocado na sua própria AZ física, prevenindo que uma eventual indisponibilidade zonal paralise os servidores das demais zonas.

- Failover Dinâmico Híbrido: Conecte o Data Center on-premises com AWS Direct Connect para tráfego nominal de alta performance e provisione uma conexão AWS Site-to-Site VPN de contingência, integrando ambos via protocolo BGP (Border Gateway Protocol) com ASN dinâmico para failover automático e sem intervenção humana.


## Performance

- Minimização de Gargalos por VPC Endpoints: O tráfego de leitura/gravação em massa para buckets Amazon S3 e tabelas DynamoDB deve ser descarregado nos Gateway Endpoints, liberando a capacidade nominal dos NAT Gateways para APIs e serviços públicos externos.

- Cluster Placement Groups para Cargas Computacionais: Para processamento analítico, treinos de Machine Learning ou bancos de dados distribuídos que exigem altíssima taxa de transferência inter-instância, implemente instâncias EC2 sob um Cluster Placement Group em uma única AZ, habilitando vazão de rede de até 100 Gbps com latências inferiores a um milissegundo.


## Otimização de Custos

- Substituição de Tráfego Carregado em NAT: O NAT Gateway impõe taxa de cobrança horária associada a custo por gigabyte processado. O direcionamento de tráfego volumoso de dados para S3 e DynamoDB através de Gateway VPC Endpoints gera economia orçamentária expressiva ao transacionar volume a custo zero de transferência de dados.

- Consolidação em Ambientes de Baixa Criticidade: Enquanto o ambiente de Produção exige arquitetura resiliente com 1 NAT Gateway por AZ, ambientes não produtivos (Dev, Homologação e Testes) podem concentrar sub-redes privadas de diferentes AZs em uma única tabela de rotas com 1 único NAT Gateway centralizado, economizando aproximadamente US$ 32,00 por mês por cada gateway desnecessário suprimido.


# 5. Questões Comentadas no Estilo SAA-C03


## Questão 1

Uma empresa possui uma frota de instâncias Amazon EC2 hospedadas em sub-redes privadas distribuídas em três Zonas de Disponibilidade de uma VPC. As aplicações processam transações de alta frequência e precisam consultar dados no Amazon DynamoDB, além de enviar métricas customizadas de auditoria para o Amazon CloudWatch Logs. De acordo com a política corporativa de segurança da informação, nenhum dado transacionado pelas instâncias pode trafegar pela internet pública. A empresa exige uma solução arquitetural que atenda a essas exigências operacionais e de segurança, minimizando integralmente os custos operacionais de conectividade.

Qual estratégia arquitetural atende a todos os requisitos de forma mais econômica?

- A) Provisionar um NAT Gateway em cada uma das três sub-redes públicas e configurar as tabelas de rotas privadas com rota 0.0.0.0/0 apontando para o gateway local correspondente.

- B) Configurar um Gateway VPC Endpoint para o Amazon DynamoDB e um Gateway VPC Endpoint para o Amazon CloudWatch Logs vinculados às tabelas de rotas das sub-redes privadas.

- C) Configurar um Gateway VPC Endpoint para o Amazon DynamoDB e um Interface VPC Endpoint (AWS PrivateLink) para o Amazon CloudWatch Logs nas sub-redes privadas.

- D) Criar conexões de VPC Peering entre a VPC da aplicação e as VPCs públicas de serviços gerenciados do Amazon DynamoDB e Amazon CloudWatch.

Gabarito Oficial: C

Análise Detalhada dos Distratores:

- Por que a Alternativa C está correta? O DynamoDB suporta Gateway VPC Endpoints, que mantêm a rota 100% privada e sem cobrança por tráfego ou hora. O CloudWatch Logs não possui suporte ao tipo Gateway, exigindo a criação de um Interface VPC Endpoint (PrivateLink), o qual injeta uma ENI privada com endereço IP interno dentro da sub-rede. A combinação satisfaz integralmente o isolamento sem saída à internet pública e representa a solução de menor custo viável.

- Por que a Alternativa A está incorreta? O NAT Gateway roteia tráfego através da internet pública (via Internet Gateway) e impõe cobrança fixa horária por gateway provisionado além de taxa por gigabyte transferido, violando o requisito de custo mínimo e de tráfego restrito de rede.

- Por que a Alternativa B está incorreta? O serviço Amazon CloudWatch Logs não oferece suporte a Gateway VPC Endpoints (disponíveis exclusivamente para Amazon S3 e Amazon DynamoDB). A tentativa de criação falhará no console/API.

- Por que a Alternativa D está incorreta? Não é possível estabelecer conexões de VPC Peering diretamente contra serviços gerenciados da AWS; o Peering opera exclusivamente entre pares de VPCs de clientes.


## Questão 2

Um arquiteto de soluções implantou um cluster de microsserviços em instâncias Amazon EC2 situadas em uma sub-rede privada (10.0.2.0/24). Um Application Load Balancer (ALB) público foi posicionado em sub-redes públicas (10.0.1.0/24) para receber o tráfego web na porta 443 e balancear as requisições para a porta 8080 dos servidores de backend na sub-rede privada. Os Security Groups do ALB e das instâncias foram devidamente configurados. Contudo, o status dos nós do target group no console do ALB permanece continuamente como Unhealthy, e testes operacionais confirmam que a aplicação não recebe os pacotes de health check. Durante a auditoria de infraestrutura, constatou-se que uma Network ACL personalizada (nacl-app) foi associada à sub-rede privada, contendo apenas uma regra de entrada autorizando a porta TCP 8080 a partir da sub-rede pública e uma regra padrão de saída negando todo o tráfego (* DENY ALL).

Qual é a causa técnica do problema e qual alteração restaura imediatamente os health checks do balanceador?

- A) As instâncias EC2 não possuem Elastic IPs associados para responder às requisições públicas do ALB; deve-se anexar um EIP a cada servidor privado.

- B) A Network ACL é stateless; a regra padrão de saída bloqueou os pacotes de resposta, sendo indispensável criar uma regra de saída na NACL liberando as portas efêmeras (TCP 1024–65535) para a sub-rede do ALB.

- C) O Security Group associado ao ALB está operando em modelo stateless; é necessário criar uma regra explícita de saída liberando a porta 8080 para a sub-rede privada.

- D) O Internet Gateway da VPC requer uma rota estática direta na tabela de rotas privada apontando para o CIDR do Application Load Balancer.

Gabarito Oficial: B

Análise Detalhada dos Distratores:

- Por que a Alternativa B está correta? Ao contrário dos Security Groups, as Network ACLs operam sob o modelo stateless. Quando o ALB estabelece conexão na porta de destino 8080, o sistema operacional da EC2 de destino responde enviando pacotes de volta utilizando uma porta de origem alocada da sua faixa efêmera (1024 a 65535). Como a saída da NACL continha unicamente a regra * Deny All, as respostas de health check foram sumariamente descartadas na borda da sub-rede.

- Por que a Alternativa A está incorreta? Instâncias em sub-redes privadas não necessitam nem devem receber endereços IP públicos ou EIPs para receber tráfego originado internamente por nós de balanceamento de carga do ALB.

- Por que a Alternativa C está incorreta? Security Groups são inerentemente stateful. Se o tráfego de saída for autorizado ou a conexão for estabelecida pelo ALB, a resposta é permitida sem necessidade de alteração de estado no grupo de segurança.

- Por que a Alternativa D está incorreta? A comunicação entre o Application Load Balancer e suas instâncias de backend é estritamente privada via endereçamento IPv4 local da VPC (10.0.0.0/16), não envolvendo tabelas de rotas de IGW.


# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS)


## Objetivo

Construir uma arquitetura de rede Multi-AZ do zero contendo sub-redes públicas e privadas, configurar Internet Gateway e Route Tables, comprovar o comportamento de bloqueio Stateless em Network ACLs corrigindo a faixa de portas efêmeras, provisionar um Gateway VPC Endpoint gratuito para o Amazon S3 e executar o descarte estruturado dos recursos.


## Pré-requisitos e Aviso de Custo Zero

- Todos os recursos utilizados neste laboratório (VPC, Sub-redes, Route Tables, Internet Gateway, Network ACLs, Security Groups e Gateway VPC Endpoints) são 100% isentos de cobrança.

- Atenção: Não crie NAT Gateways nem Interface VPC Endpoints neste exercício prático, garantindo fatura nula ao término da execução.


## Passo 1 — Criar VPC Customizada e Sub-redes Multi-AZ

- Acesse o console da AWS na região us-east-1 (N. Virginia) e navegue para VPC > Your VPCs > Create VPC.

- Selecione a opção VPC only, configure o nome como vpc-estudo-saa e defina o IPv4 CIDR block manual como 10.10.0.0/16. Conclua em Create VPC.

- Navegue até Subnets > Create subnet e providencie o provisionamento de quatro sub-redes associadas à vpc-estudo-saa:

- snet-publica-1a: AZ us-east-1a, CIDR 10.10.1.0/24. Após a criação, selecione a sub-rede, clique em Actions > Edit subnet settings e marque a caixa Enable auto-assign public IPv4 address.

- snet-publica-1b: AZ us-east-1b, CIDR 10.10.2.0/24. Marque também a autoatribuição de IPv4 público.

- snet-privada-1a: AZ us-east-1a, CIDR 10.10.11.0/24.

- snet-privada-1b: AZ us-east-1b, CIDR 10.10.12.0/24.

- Observe na listagem de sub-redes o indicador de Available IPv4 addresses: exatamente 251 endereços disponíveis em cada sub-rede /24, confirmando o isolamento dos 5 IPs reservados pelo sistema operacional de rede da AWS.


## Passo 2 — Configurar Internet Gateway e Route Tables

- No menu lateral, acesse Internet Gateways > Create internet gateway. Nomeie como igw-estudo-saa e confirme.

- Selecione o IGW criado, acesse Actions > Attach to VPC, selecione a vpc-estudo-saa e confirme a associação.

- Navegue até Route Tables > Create route table. Crie a tabela rtb-publica vinculada à vpc-estudo-saa.

- Selecione a rtb-publica, entre na aba Routes > Edit routes, clique em Add route e insira:

- Destination: 0.0.0.0/0 | Target: selecione Internet Gateway e aponte para igw-estudo-saa. Salve as alterações.

- Acesse a aba Subnet associations > Edit subnet associations, marque as duas sub-redes públicas (snet-publica-1a e snet-publica-1b) e clique em Save associations.

- Crie outra tabela de rotas com o nome rtb-privada vinculada à vpc-estudo-saa.

- Na aba Subnet associations, associe rtb-privada às sub-redes privadas (snet-privada-1a e snet-privada-1b). Verifique na aba Routes que ela contém exclusivamente a rota local 10.10.0.0/16 -> local, garantindo isolamento total.


## Passo 3 — Validar Gateway VPC Endpoint Gratuito para Amazon S3

- No painel de VPC, clique em Endpoints > Create endpoint.

- Configure o nome como vpce-s3-privado, marque a categoria AWS services e, na caixa de busca de serviços, digite s3.

- Selecione o serviço com nome de serviço exato com.amazonaws.us-east-1.s3 cujo tipo seja expressamente identificado como Gateway.

- No campo VPC, aponte para a vpc-estudo-saa.

- Na seção Route tables, marque o checkbox correspondente à tabela rtb-privada.

- Mantenha a política de acesso padrão como Full access e finalize clicando em Create endpoint.

- Retorne ao menu Route Tables, selecione a rtb-privada e consulte a aba Routes. Observe a inserção automática de uma rota contendo o Target vpce-xxxxxxx com Destination para a lista de prefixos pública (pl-63a5400a) do Amazon S3, sem rotacionar tráfego para fora da VPC.


## Passo 4 — Simular Bloqueio Stateless na Network ACL (Portas Efêmeras)

- No menu lateral esquerdo, vá em Network ACLs > Create network ACL. Nomeie como nacl-teste-privada e anexe-a à vpc-estudo-saa.

- Selecione a nacl-teste-privada, abra a aba Subnet associations > Edit subnet associations e associe-a à sub-rede snet-privada-1a.

- Acesse a aba Inbound rules > Edit inbound rules, clique em Add new rule:

- Rule number: 100 | Type: Custom TCP | Port range: 8080 | Source: 10.10.1.0/24 | Allow/Deny: Allow. Salve as regras.

- Acesse a aba Outbound rules. Observe que a tabela contém exclusivamente a regra padrão * ALL Traffic DENY.

- Análise Forense de Falha: Em um cenário real com instâncias ativas, a ferramenta VPC Reachability Analyzer acusaria falha de comunicação de retorno. Como a NACL é stateless, o pacote entra pela regra 100, mas a resposta de handshake TCP gerada pela máquina servidora (originada de uma porta dinâmica no intervalo 1024 a 65535) é rejeitada pela regra de saída.

- Clique em Edit outbound rules > Add new rule para aplicar o reparo técnico:

- Rule number: 100 | Type: Custom TCP | Port range: 1024 - 65535 | Destination: 10.10.1.0/24 | Allow/Deny: Allow.

- Salve as alterações. Com o canal de portas efêmeras aberto para a sub-rede cliente, o fluxo bidirecional é plenamente restabelecido.


## Passo 5 — Checklist de Limpeza (Cleanup)

- Acesse Endpoints, selecione vpce-s3-privado, clique em Actions > Delete VPC endpoints e confirme.

- Acesse Network ACLs, selecione a NACL padrão da VPC e reatribua a sub-rede snet-privada-1a para a NACL default. Em seguida, selecione nacl-teste-privada, clique em Actions > Delete network ACL e confirme.

- Acesse Internet Gateways, selecione igw-estudo-saa, clique em Actions > Detach from VPC e confirme o desanexo. Em seguida, clique em Actions > Delete internet gateway.

- Acesse Route Tables e exclua a tabela customizada rtb-publica e rtb-privada.

- Acesse Your VPCs, selecione vpc-estudo-saa, clique em Actions > Delete VPC, digite delete no campo de validação e confirme. A AWS removerá simultaneamente a VPC, todas as 4 sub-redes e os Security Groups filhos.


# 7. Referência para Estudo: Legenda Simplificada dos Serviços e Recursos AWS

| Serviço / Recurso | Definição Direta para o Exame SAA-C03 |
| --- | --- |
| Amazon VPC | Rede virtual logicamente isolada na nuvem AWS, onde recursos de computação são provisionados com controle de CIDR. |
| Sub-rede Pública vs. Privada | A pública contém rota direta para a internet via Internet Gateway (IGW); a privada não possui rota externa direta. |
| Internet Gateway (IGW) | Componente gerenciado, redundante e altamente disponível anexado à VPC para permitir conectividade bidirecional à internet. |
| Egress-Only IGW | Roteador de saída com preservação de estado para instâncias privadas IPv6, bloqueando conexões externas iniciadas na internet. |
| NAT Gateway | Serviço zonal gerenciado que viabiliza saída unidirecional à internet para sub-redes privadas sem expor seus IPs internos. |
| Security Groups (SG) | Firewall virtual no nível de interface de rede (ENI), operando sob modelo stateful e apenas com regras de permissão. |
| Network ACLs (NACL) | Firewall de borda no nível de sub-rede, operando sob modelo stateless com suporte a regras de permissão e negação ordenada. |
| Gateway VPC Endpoint | Roteador gratuito na tabela de rotas fornecendo conectividade privada exclusivamente ao Amazon S3 e ao DynamoDB. |
| Interface VPC Endpoint | Interface de rede privada (ENI) viabilizada via AWS PrivateLink para conexão a dezenas de serviços gerenciados e SaaS. |
| VPC Peering | Conexão de rede privada 1-para-1 direta e não transitiva entre duas VPCs que não possuem blocos CIDR sobrepostos. |
| AWS Transit Gateway | Hub de rede regional gerenciado e transitivo que interconecta centralizadamente dezenas/centenas de VPCs e redes locais. |
| AWS Direct Connect | Conexão física de rede privada e dedicada entre o data center corporativo e a AWS com latência ultraestável. |
| AWS Site-to-Site VPN | Conexão criptografada por túnel IPsec entre a rede on-premises e a AWS através da espinha dorsal da internet. |
| VPC Flow Logs | Registro de auditoria contendo metadados de tráfego IP de entrada e saída capturados em VPCs, sub-redes ou ENIs. |
| Cluster Placement Group | Agrupamento lógico de instâncias EC2 em uma única AZ para garantir até 100 Gbps e latência inter-nó inferior a 1 ms. |
| ALB vs. NLB | Application Load Balancer atua na Camada 7 (HTTP/HTTPS com regras de path/host); Network Load Balancer atua na Camada 4 (TCP/UDP ultra-rápido). |


# 8. Referências Oficiais da Documentação AWS (Estudo Aprofundado)

- Guia do Exame AWS Certified Solutions Architect - Associate (SAA-C03)

- Documentação da Amazon VPC (User Guide)

- Security Groups vs. Network ACLs — Comparativo Oficial

- NAT Gateways e Egress-Only Internet Gateways

- VPC Endpoints (Gateway vs. Interface / AWS PrivateLink)

- VPC Peering Guide — Limitações e Transitividade

- Documentação do AWS Transit Gateway

- AWS Well-Architected Framework — Reliability & Security Pillars


# 9. Apêndice Conceitual: Guia das Camadas de Rede (Modelo OSI e Arquitetura AWS)

O Modelo OSI (Open Systems Interconnection) estrutura a comunicação de rede em 7 camadas hierárquicas, da transmissão física (Camada 1 / L1) até a lógica de aplicação (Camada 7 / L7). Cada camada encapsula os dados da camada superior e adiciona suas próprias informações de controle (cabeçalhos). Na prova AWS SAA-C03, identificar rapidamente em qual camada um serviço opera determina quais dados ele enxerga (bits, MAC, IP, porta TCP/UDP ou URL/HTTP) e qual problema arquitetural ele resolve.

| Camada | Nome | O que enxerga / Unidade (PDU) | Protocolos e Padrões | Serviços AWS Correspondentes |
| --- | --- | --- | --- | --- |
| Camada 7 (L7) | Aplicação (Application) | Requisições HTTP/HTTPS, rotas de URL (/api), cabeçalhos, cookies, métodos (GET/POST) e payloads (Dados). | HTTP, HTTPS, DNS, SMTP, FTP, gRPC | Application Load Balancer (ALB), Amazon API Gateway, AWS WAF, Amazon CloudFront, Amazon Route 53. |
| Camada 6 (L6) | Apresentação (Presentation) | Formatação, codificação, compressão e criptografia/descriptografia de dados (Dados). | TLS/SSL, JSON, XML, MIME, Base64 | AWS Certificate Manager (ACM), terminação TLS no ALB/CloudFront/API Gateway. |
| Camada 5 (L5) | Sessão (Session) | Abertura, sincronização, manutenção e encerramento de diálogos/sessões entre aplicações (Dados). | Sockets, RPC, NetBIOS | Gerenciamento de sessões e sticky sessions no ALB. |
| Camada 4 (L4) | Transporte (Transport) | Comunicação ponta a ponta entre processos via números de porta, controle de fluxo e confiabilidade (Segmentos TCP / Datagramas UDP). | TCP, UDP | Network Load Balancer (NLB), Security Groups (regras por porta TCP/UDP), Network ACLs (regras por porta e faixa efêmera 1024–65535), AWS Global Accelerator. |
| Camada 3 (L3) | Rede (Network) | Endereçamento lógico (IP) e roteamento de pacotes entre diferentes sub-redes e redes (Pacotes). | IPv4, IPv6, ICMP, BGP, IPsec | Amazon VPC, Route Tables, AWS Transit Gateway, VPC Peering, NAT Gateway, Internet Gateway, AWS Direct Connect, Site-to-Site VPN. |
| Camada 2 (L2) | Enlace de Dados (Data Link) | Entrega local quadro a quadro entre nós adjacentes usando endereços físicos MAC e segmentação lógica (Quadros / Frames). | Ethernet, ARP, IEEE 802.1Q (VLAN) | Elastic Network Interface (ENI), interfaces virtuais (VIFs) e tags VLAN 802.1Q no AWS Direct Connect. |
| Camada 1 (L1) | Física (Physical) | Transmissão bruta de sinais elétricos, ópticos ou eletromagnéticos pelo meio físico (Bits). | Fibra óptica, cabos Ethernet, transceptores ópticos | Infraestrutura física dos Data Centers/AZs, Edge Locations e conexões físicas dedicadas (1/10/100 Gbps) do AWS Direct Connect. |


## Como Interpretar as Camadas no Estudo e na Prova SAA-C03 (Visão Prática por Grupo)

- Camadas Físicas e de Enlace (L1 e L2 — Conectividade de Base): Aparecem quando o cenário trata de links físicos dedicados e segmentação local. Exemplo: o AWS Direct Connect estabelece uma conexão física (L1) com o roteador do cliente e usa VLANs 802.1Q (L2) para separar tráfego público e privado através de Virtual Interfaces (VIFs).

- Camada de Rede (L3 — Roteamento e Endereçamento IP): Sempre que o problema envolver blocos CIDR, tabelas de rotas (Route Tables), interconexão entre VPCs ou redes on-premises, estamos na L3. Serviços como AWS Transit Gateway, VPC Peering e NAT Gateway tomam decisões olhando apenas para os endereços IP de origem e destino, sem saber qual aplicação está rodando.

- Camada de Transporte (L4 — Portas, Conexões e Alta Vazão): Envolve protocolos TCP/UDP e números de porta (ex.: porta 443, 8080, portas efêmeras 1024–65535). O Network Load Balancer (NLB) atua na L4 para entregar milhões de requisições por segundo com latência ultrabaixa e preservação do IP de origem, enquanto Security Groups e NACLs filtram o tráfego com base em IP (L3) e porta/protocolo (L4).

- Camadas Superiores (L5, L6 e L7 — Sessão, Criptografia e Lógica da Aplicação): Na prática moderna (modelo TCP/IP), L5, L6 e L7 trabalham em conjunto no plano da aplicação. O Application Load Balancer (ALB), o Amazon API Gateway e o AWS WAF operam até a L7: eles encerram a criptografia TLS (L6), mantêm sessões (L5) e inspecionam o conteúdo HTTP (L7) para rotear por caminho (/api/v1), validar tokens JWT ou bloquear ataques como SQL Injection e XSS.
