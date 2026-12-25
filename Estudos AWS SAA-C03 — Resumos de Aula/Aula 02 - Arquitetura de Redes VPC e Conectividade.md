# Aula 02 AWS SAA-C03 — Arquitetura de Redes na AWS: VPC, Roteamento, Controle de Tráfego e Conectividade Híbrida

> **Foco:** Domínio 1 — Arquiteturas Seguras (30% do exame) & Domínio 2 — Arquiteturas Resilientes (26%) | **Semana 1 de 12** | **Preparação para Fev/Mar 2027**
>
> **Legenda de destaques:** 🟡 regras, conceitos críticos e armadilhas de prova | 🟢 boas práticas, soluções ideais e respostas corretas

---

# 1. Visão Arquitetural e Conceitos Fundamentais de VPC

## Design de CIDR e Sub-redes

- **Blocos CIDR IPv4:** Uma Amazon Virtual Private Cloud (VPC) opera em um bloco CIDR IPv4 primário variando de ==`/16` (65.536 endereços) a `/28` (16 endereços)==. Após a criação, é possível anexar até 4 blocos CIDR secundários por padrão (cota default de ==5 CIDRs por VPC==, ajustável até 50).

- **Reserva Obrigatória de IPs pela AWS:** Em toda sub-rede provisionada, a AWS reserva compulsoriamente os primeiros 4 endereços e o último endereço de rede (total de ==5 IPs indisponíveis== para instâncias):

- **.0:** Network Address (endereço de identificação da rede).

- **.1:** Reservado para o VPC Router interno.

- **.2:** Reservado para o serviço interno de DNS da AWS (Amazon Route 53 Resolver).

- **.3:** Reservado para uso futuro pela AWS.

- **.255:** Network Broadcast Address (a AWS não suporta broadcast físico, mas reserva o endereço).

- **Cálculo de Capacidade:** Uma sub-rede `/24` possui 256 IPs teóricos, disponibilizando exatamente ==251 IPs utilizáveis== para workloads.

## Sub-rede Pública vs. Sub-rede Privada

- **Definição por Roteamento:** A classificação de uma sub-rede decorre exclusivamente de sua Route Table associada e da atribuição de endereços IP roteáveis.

- **Sub-rede Pública:** A tabela de rotas contém explicitamente ==`0.0.0.0/0` → Internet Gateway (IGW)== anexado à VPC. Para se comunicar diretamente com a internet, as instâncias devem possuir Public IPv4 ou Elastic IP (EIP) (ou IPv6).

- **Sub-rede Privada:** Não possui rota direta para o IGW. Para comunicação unidirecional de saída à internet (ex.: patches de segurança), a rota padrão `0.0.0.0/0` aponta para um <mark style="background-color: #b7f7c4; color: #000000;">NAT Gateway</mark> situado em uma sub-rede pública. Se a sub-rede for estritamente isolada, ela não contém nenhuma rota externa padrão.

- **Egress-Only Internet Gateway (IPv6):** Como todo endereço IPv6 é público e globalmente roteável, o <mark style="background-color: #b7f7c4; color: #000000;">Egress-Only IGW</mark> permite tráfego de saída com preservação de estado (stateful egress) para instâncias IPv6 privadas, ==bloqueando conexões de entrada==.

## Camadas de Defesa: Security Groups vs. Network Access Control Lists (NACLs)

| **Dimensão Técnica** | **Security Group (SG)** | **Network ACL (NACL)** |
| --- | --- | --- |
| Escopo de Atuação | Elastic Network Interface (ENI) da instância | Limite de fronteira da Sub-rede |
| Modelo de Estado | ==Stateful== (retorno é aceito automaticamente) | ==Stateless== (ida e volta exigem regras explícitas) |
| Portas Efêmeras | Gerenciadas automaticamente pelo tracking interno | Exige regra explícita para ==portas `1024–65535`== |
| Tipos de Regras | ==Apenas Allow== | ==Allow e Deny== |
| Ordem de Avaliação | Todas as regras são processadas em conjunto | Avaliação sequencial por ==ordem numérica crescente== |
| Casos Críticos de Exame | <mark style="background-color: #b7f7c4; color: #000000;">Filtragem por SG-ID</mark> entre camadas lógicas | <mark style="background-color: #b7f7c4; color: #000000;">Bloqueio de IPs/CIDRs via Deny</mark> |

```mermaid
flowchart LR
    T[Tráfego] --> NACL[Network ACL<br/>stateless]
    NACL --> SG[Security Group<br/>stateful]
    SG --> R[Recurso]
```

## Conectividade Privada com Serviços AWS: VPC Endpoints

- **Gateway VPC Endpoint:** ==Gratuito==, sem impacto de taxa de transferência horária. Integra-se diretamente à Route Table da sub-rede injetando um Prefix List (`pl-xxxxxxx`). Suporta estritamente ==Amazon S3 e Amazon DynamoDB==. ==Não é acessível de fora da VPC== (Direct Connect, VPN ou Peering).

- **Interface VPC Endpoint (AWS PrivateLink):** Cria uma interface de rede elástica dedicada (ENI) com endereço IP privado dentro da sub-rede. Suporta dezenas de serviços AWS (CloudWatch, Secrets Manager, SQS, SNS, Kinesis, etc.) e serviços hospedados em contas de terceiros. Tráfego cobrado por hora de endpoint e por gigabyte processado. <mark style="background-color: #b7f7c4; color: #000000;">Acessível on-premises via Direct Connect/VPN</mark>.

## Conectividade Inter-VPC e Híbrida

- **VPC Peering:** Conexão de roteamento ponto a ponto (1-para-1). O tráfego trafega pela espinha dorsal da AWS com criptografia física. ==Não é transitivo== (se VPC A conecta com B, e B conecta com C, A não se comunica com C). ==Sem sobreposição de CIDR==. Complexidade de gestão escala quadraticamente em malha completa: `N(N - 1) / 2`.

- **AWS Transit Gateway (TGW):** Roteador regional gerenciado (hub-and-spoke) altamente escalável. Suporta <mark style="background-color: #b7f7c4; color: #000000;">transitividade nativa</mark>, segmentação avançada por múltiplas Route Tables de trânsito, agregação de dezenas/centenas de VPCs, AWS Direct Connect Gateway e conexões AWS Site-to-Site VPN com terminação centralizada e balanceamento ECMP.

---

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

---

# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| **Cenário / Requisito** | **Solução Ideal Arquitetada** | **Distratores Descartados** | **Justificativa Técnica do Trade-off** |
| --- | --- | --- | --- |
| Acesso de saída à internet para instâncias privadas | <mark style="background-color: #b7f7c4; color: #000000;">NAT Gateway Gerenciado</mark> | NAT Instance em instância EC2 autogerenciada | NAT Gateway inicia em 5 Gbps e escala até ==100 Gbps==, com alta disponibilidade zonal e sem gestão de patch do SO ou Source/Destination Check. |
| Acesso privado e de menor custo a S3 e DynamoDB | <mark style="background-color: #b7f7c4; color: #000000;">Gateway VPC Endpoint</mark> | NAT Gateway ou Interface VPC Endpoint | Gateway VPC Endpoint ==não gera custos por hora nem por GB==, roteando S3/DynamoDB diretamente na tabela de rotas sem consumir o NAT Gateway. |
| Compartilhar aplicação SaaS entre VPCs sem expor IPs | <mark style="background-color: #b7f7c4; color: #000000;">AWS PrivateLink (Endpoint Service)</mark> | VPC Peering ou Transit Gateway com roteamento total | O PrivateLink expõe apenas a porta/serviço via ENI privada, ==eliminando sobreposição de CIDR== e impedindo acesso irrestrito entre contas. |
| Bloqueio emergencial de IP atacante ou CIDR malicioso | <mark style="background-color: #b7f7c4; color: #000000;">Network ACL (regra Deny)</mark> | Regras no Security Group ou filtragem por firewall de SO | ==Security Groups não suportam Deny==, avaliando apenas Allow. A NACL intercepta pacotes na borda da sub-rede antes da ENI. |
| Conexão de malha ampla entre 50+ VPCs e Data Center | <mark style="background-color: #b7f7c4; color: #000000;">AWS Transit Gateway (TGW)</mark> | Malha de VPC Peering Full-Mesh [N(N-1)/2] | Para 50 VPCs, o VPC Peering exigiria ==1.225 conexões== não transitivas. O TGW centraliza o roteamento com apenas 50 attachments. |

---

# 4. Boas Práticas nos 4 Pilares do Exame

## Segurança

- **Princípio do Menor Privilégio na Rede:** Construa Security Groups com regras de entrada autorizando exclusivamente o <mark style="background-color: #b7f7c4; color: #000000;">SG-ID do recurso de origem</mark> (`sg-xxxxxxx`) (ex.: o SG das instâncias de backend libera tráfego na porta 8080 apenas com origem no SG do ALB, rejeitando faixas de CIDR abertas).

- **VPC Flow Logs:** Habilite a captura de metadados IP no nível de VPC, Sub-rede ou ENI para inspecionar chamadas autorizadas (ACCEPT) e bloqueios (REJECT). Os registros devem ser exportados para o Amazon S3 para conformidade e auditoria, ou para o CloudWatch Logs para acionamento de alarmes e análises forenses via CloudWatch Contributor Insights.

- **Isolamento de Egress IPv6:** Adote Egress-Only Internet Gateways para sub-redes IPv6 privadas em substituição ao IGW comum, assegurando comunicação de saída sem permitir inbound (scanning externo).

## Resiliência

- **Eliminação de Single Point of Failure (SPOF) no NAT:** Como o NAT Gateway é um ==recurso estritamente zonal==, posicione <mark style="background-color: #b7f7c4; color: #000000;">1 NAT Gateway por AZ</mark>. Configure a tabela de rotas de cada sub-rede privada para apontar exclusivamente para o NAT Gateway alocado na sua própria AZ física, prevenindo que uma eventual indisponibilidade zonal paralise os servidores das demais zonas.

- **Failover Dinâmico Híbrido:** Conecte o Data Center on-premises com <mark style="background-color: #b7f7c4; color: #000000;">AWS Direct Connect</mark> para tráfego nominal de alta performance e provisione uma conexão <mark style="background-color: #b7f7c4; color: #000000;">AWS Site-to-Site VPN</mark> de contingência, integrando ambos via protocolo BGP (Border Gateway Protocol) com ASN dinâmico para failover automático e sem intervenção humana.

## Performance

- **Minimização de Gargalos por VPC Endpoints:** O tráfego de leitura/gravação em massa para buckets Amazon S3 e tabelas DynamoDB deve ser descarregado nos Gateway Endpoints, liberando a capacidade nominal dos NAT Gateways para APIs e serviços públicos externos.

- **Cluster Placement Groups para Cargas Computacionais:** Para processamento analítico, treinos de Machine Learning ou bancos de dados distribuídos que exigem altíssima taxa de transferência inter-instância, implemente instâncias EC2 sob um Cluster Placement Group em uma única AZ, habilitando vazão de rede de até 100 Gbps com latências inferiores a um milissegundo.

## Otimização de Custos

- **Substituição de Tráfego Carregado em NAT:** O NAT Gateway impõe taxa de cobrança horária associada a custo por gigabyte processado. O direcionamento de tráfego volumoso de dados para S3 e DynamoDB através de Gateway VPC Endpoints gera economia orçamentária expressiva ao transacionar volume a custo zero de transferência de dados.

- **Consolidação em Ambientes de Baixa Criticidade:** Enquanto o ambiente de Produção exige arquitetura resiliente com 1 NAT Gateway por AZ, ambientes não produtivos (Dev, Homologação e Testes) podem concentrar sub-redes privadas de diferentes AZs em uma única tabela de rotas com 1 único NAT Gateway centralizado, economizando aproximadamente US$ 32,00 por mês por cada gateway desnecessário suprimido.

---

# 5. Questões Comentadas no Estilo SAA-C03

## Questão 1

Uma empresa possui uma frota de instâncias Amazon EC2 hospedadas em sub-redes privadas distribuídas em três Zonas de Disponibilidade de uma VPC. As aplicações processam transações de alta frequência e precisam consultar dados no Amazon DynamoDB, além de enviar métricas customizadas de auditoria para o Amazon CloudWatch Logs. De acordo com a política corporativa de segurança da informação, nenhum dado transacionado pelas instâncias pode trafegar pela internet pública. A empresa exige uma solução arquitetural que atenda a essas exigências operacionais e de segurança, minimizando integralmente os custos operacionais de conectividade.

Qual estratégia arquitetural atende a todos os requisitos de forma mais econômica?

- **A)** Provisionar um NAT Gateway em cada uma das três sub-redes públicas e configurar as tabelas de rotas privadas com rota 0.0.0.0/0 apontando para o gateway local correspondente.
- **B)** Configurar um Gateway VPC Endpoint para o Amazon DynamoDB e um Gateway VPC Endpoint para o Amazon CloudWatch Logs vinculados às tabelas de rotas das sub-redes privadas.
- **C)** Configurar um Gateway VPC Endpoint para o Amazon DynamoDB e um Interface VPC Endpoint (AWS PrivateLink) para o Amazon CloudWatch Logs nas sub-redes privadas.
- **D)** Criar conexões de VPC Peering entre a VPC da aplicação e as VPCs públicas de serviços gerenciados do Amazon DynamoDB e Amazon CloudWatch.

### Gabarito Comentado: C

- **Por que a Alternativa C está correta?** O DynamoDB suporta <mark style="background-color: #b7f7c4; color: #000000;">Gateway VPC Endpoints</mark>, que mantêm a rota 100% privada e ==sem cobrança por tráfego ou hora==. O CloudWatch Logs não possui suporte ao tipo Gateway, exigindo a criação de um <mark style="background-color: #b7f7c4; color: #000000;">Interface VPC Endpoint (PrivateLink)</mark>, o qual injeta uma ENI privada com endereço IP interno dentro da sub-rede. A combinação satisfaz integralmente o isolamento sem saída à internet pública e representa a solução de menor custo viável.

- **Por que a Alternativa A está incorreta?** O NAT Gateway roteia tráfego através da internet pública (via Internet Gateway) e impõe cobrança fixa horária por gateway provisionado além de taxa por gigabyte transferido, violando o requisito de custo mínimo e de tráfego restrito de rede.

- **Por que a Alternativa B está incorreta?** O serviço Amazon CloudWatch Logs não oferece suporte a Gateway VPC Endpoints (disponíveis exclusivamente para Amazon S3 e Amazon DynamoDB). A tentativa de criação falhará no console/API.

- **Por que a Alternativa D está incorreta?** Não é possível estabelecer conexões de VPC Peering diretamente contra serviços gerenciados da AWS; o Peering opera exclusivamente entre pares de VPCs de clientes.

---

## Questão 2

Um arquiteto de soluções implantou um cluster de microsserviços em instâncias Amazon EC2 situadas em uma sub-rede privada (10.0.2.0/24). Um Application Load Balancer (ALB) público foi posicionado em sub-redes públicas (10.0.1.0/24) para receber o tráfego web na porta 443 e balancear as requisições para a porta 8080 dos servidores de backend na sub-rede privada. Os Security Groups do ALB e das instâncias foram devidamente configurados. Contudo, o status dos nós do target group no console do ALB permanece continuamente como Unhealthy, e testes operacionais confirmam que a aplicação não recebe os pacotes de health check. Durante a auditoria de infraestrutura, constatou-se que uma Network ACL personalizada (nacl-app) foi associada à sub-rede privada, contendo apenas uma regra de entrada autorizando a porta TCP 8080 a partir da sub-rede pública e uma regra padrão de saída negando todo o tráfego (* DENY ALL).

Qual é a causa técnica do problema e qual alteração restaura imediatamente os health checks do balanceador?

- **A)** As instâncias EC2 não possuem Elastic IPs associados para responder às requisições públicas do ALB; deve-se anexar um EIP a cada servidor privado.
- **B)** A Network ACL é stateless; a regra padrão de saída bloqueou os pacotes de resposta, sendo indispensável criar uma regra de saída na NACL liberando as portas efêmeras (TCP 1024–65535) para a sub-rede do ALB.
- **C)** O Security Group associado ao ALB está operando em modelo stateless; é necessário criar uma regra explícita de saída liberando a porta 8080 para a sub-rede privada.
- **D)** O Internet Gateway da VPC requer uma rota estática direta na tabela de rotas privada apontando para o CIDR do Application Load Balancer.

### Gabarito Comentado: B

- **Por que a Alternativa B está correta?** Ao contrário dos Security Groups, as Network ACLs operam sob o modelo ==stateless==. Quando o ALB inicia a conexão usando uma porta efêmera de origem (`1024–65535`) para a porta de destino `8080` da EC2, o sistema operacional da EC2 responde enviando pacotes com porta de origem `8080` e **porta de destino** na ==faixa efêmera (`1024–65535`)==. Como a saída da NACL continha unicamente a regra `* Deny All`, as respostas de health check foram sumariamente descartadas na borda da sub-rede.

- **Por que a Alternativa A está incorreta?** Instâncias em sub-redes privadas não necessitam nem devem receber endereços IP públicos ou EIPs para receber tráfego originado internamente por nós de balanceamento de carga do ALB.

- **Por que a Alternativa C está incorreta?** Security Groups são inerentemente stateful. Se o tráfego de saída for autorizado ou a conexão for estabelecida pelo ALB, a resposta é permitida sem necessidade de alteração de estado no grupo de segurança.

- **Por que a Alternativa D está incorreta?** A comunicação entre o Application Load Balancer e suas instâncias de backend é estritamente privada via endereçamento IPv4 local da VPC (10.0.0.0/16), não envolvendo tabelas de rotas de IGW.

---

# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS)

## Objetivo

Construir uma arquitetura de rede Multi-AZ do zero contendo sub-redes públicas e privadas, configurar Internet Gateway e Route Tables, comprovar o comportamento de bloqueio Stateless em Network ACLs corrigindo a faixa de portas efêmeras, provisionar um Gateway VPC Endpoint gratuito para o Amazon S3 e executar o descarte estruturado dos recursos.

## Pré-requisitos e Aviso de Custo Zero

- Todos os recursos utilizados neste laboratório (VPC, Sub-redes, Route Tables, Internet Gateway, Network ACLs, Security Groups e Gateway VPC Endpoints) são 100% isentos de cobrança.

- **Atenção:** Não crie NAT Gateways nem Interface VPC Endpoints neste exercício prático, garantindo fatura nula ao término da execução.

## Passo 1 — Criar VPC Customizada e Sub-redes Multi-AZ

- Acesse o console da AWS na região us-east-1 (N. Virginia) e navegue para VPC > Your VPCs > Create VPC.

- Selecione a opção VPC only, configure o nome como vpc-estudo-saa e defina o IPv4 CIDR block manual como 10.10.0.0/16. Conclua em Create VPC.

- Navegue até Subnets > Create subnet e providencie o provisionamento de quatro sub-redes associadas à vpc-estudo-saa:

- **snet-publica-1a:** AZ us-east-1a, CIDR 10.10.1.0/24. Após a criação, selecione a sub-rede, clique em Actions > Edit subnet settings e marque a caixa Enable auto-assign public IPv4 address.

- **snet-publica-1b:** AZ us-east-1b, CIDR 10.10.2.0/24. Marque também a autoatribuição de IPv4 público.

- **snet-privada-1a:** AZ us-east-1a, CIDR 10.10.11.0/24.

- **snet-privada-1b:** AZ us-east-1b, CIDR 10.10.12.0/24.

- Observe na listagem de sub-redes o indicador de Available IPv4 addresses: exatamente 251 endereços disponíveis em cada sub-rede /24, confirmando o isolamento dos 5 IPs reservados pelo sistema operacional de rede da AWS.

## Passo 2 — Configurar Internet Gateway e Route Tables

- No menu lateral, acesse Internet Gateways > Create internet gateway. Nomeie como igw-estudo-saa e confirme.

- Selecione o IGW criado, acesse Actions > Attach to VPC, selecione a vpc-estudo-saa e confirme a associação.

- Navegue até Route Tables > Create route table. Crie a tabela rtb-publica vinculada à vpc-estudo-saa.

- Selecione a rtb-publica, entre na aba Routes > Edit routes, clique em Add route e insira:

- **Destination:** 0.0.0.0/0 | Target: selecione Internet Gateway e aponte para igw-estudo-saa. Salve as alterações.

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

- **Rule number:** 100 | Type: Custom TCP | Port range: 8080 | Source: 10.10.1.0/24 | Allow/Deny: Allow. Salve as regras.

- Acesse a aba Outbound rules. Observe que a tabela contém exclusivamente a regra padrão * ALL Traffic DENY.

- **Análise Forense de Falha:** Em um cenário real com instâncias ativas, a ferramenta VPC Reachability Analyzer acusaria falha de comunicação de retorno. Como a NACL é stateless, o pacote entra pela regra 100, mas a resposta de handshake TCP gerada pela máquina servidora (enviada da porta 8080 para a **porta efêmera de destino** do cliente no intervalo 1024 a 65535) é rejeitada pela regra de saída.

- Clique em Edit outbound rules > Add new rule para aplicar o reparo técnico:

- **Rule number:** 100 | Type: Custom TCP | Port range: 1024 - 65535 | Destination: 10.10.1.0/24 | Allow/Deny: Allow.

- Salve as alterações. Com o canal de portas efêmeras aberto para a sub-rede cliente, o fluxo bidirecional é plenamente restabelecido.

## Passo 5 — Checklist de Limpeza (Cleanup)

- Acesse Endpoints, selecione vpce-s3-privado, clique em Actions > Delete VPC endpoints e confirme.

- Acesse Network ACLs, selecione a NACL padrão da VPC e reatribua a sub-rede snet-privada-1a para a NACL default. Em seguida, selecione nacl-teste-privada, clique em Actions > Delete network ACL e confirme.

- Acesse Internet Gateways, selecione igw-estudo-saa, clique em Actions > Detach from VPC e confirme o desanexo. Em seguida, clique em Actions > Delete internet gateway.

- Acesse Route Tables e exclua a tabela customizada rtb-publica e rtb-privada.

- Acesse Your VPCs, selecione vpc-estudo-saa, clique em Actions > Delete VPC, digite delete no campo de validação e confirme. A AWS removerá simultaneamente a VPC, todas as 4 sub-redes e os Security Groups filhos.

---

# 7. Referência para Estudo: Legenda Simplificada dos Serviços e Recursos AWS

| **Serviço / Recurso** | **Definição Direta para o Exame SAA-C03** |
| --- | --- |
| **Amazon VPC** | Rede virtual logicamente isolada na nuvem AWS, onde recursos de computação são provisionados com controle de CIDR. |
| **Sub-rede Pública vs. Privada** | A pública contém rota direta para a internet via Internet Gateway (IGW); a privada não possui rota externa direta. |
| **Internet Gateway (IGW)** | Componente gerenciado, redundante e altamente disponível anexado à VPC para permitir conectividade bidirecional à internet. |
| **Egress-Only IGW** | Roteador de saída com preservação de estado para instâncias privadas IPv6, bloqueando conexões externas iniciadas na internet. |
| **NAT Gateway** | Serviço zonal gerenciado que viabiliza saída unidirecional à internet para sub-redes privadas sem expor seus IPs internos. |
| **Security Groups (SG)** | Firewall virtual no nível de interface de rede (ENI), operando sob modelo stateful e apenas com regras de permissão. |
| **Network ACLs (NACL)** | Firewall de borda no nível de sub-rede, operando sob modelo stateless com suporte a regras de permissão e negação ordenada. |
| **Gateway VPC Endpoint** | Roteador gratuito na tabela de rotas fornecendo conectividade privada exclusivamente ao Amazon S3 e ao DynamoDB. |
| **Interface VPC Endpoint** | Interface de rede privada (ENI) viabilizada via AWS PrivateLink para conexão a dezenas de serviços gerenciados e SaaS. |
| **VPC Peering** | Conexão de rede privada 1-para-1 direta e não transitiva entre duas VPCs que não possuem blocos CIDR sobrepostos. |
| **AWS Transit Gateway** | Hub de rede regional gerenciado e transitivo que interconecta centralizadamente dezenas/centenas de VPCs e redes locais. |
| **AWS Direct Connect** | Conexão física de rede privada e dedicada entre o data center corporativo e a AWS com latência ultraestável. |
| **AWS Site-to-Site VPN** | Conexão criptografada por túnel IPsec entre a rede on-premises e a AWS através da espinha dorsal da internet. |
| **VPC Flow Logs** | Registro de auditoria contendo metadados de tráfego IP de entrada e saída capturados em VPCs, sub-redes ou ENIs. |
| **Cluster Placement Group** | Agrupamento lógico de instâncias EC2 em uma única AZ para garantir até 100 Gbps e latência inter-nó inferior a 1 ms. |
| **ALB vs. NLB** | Application Load Balancer atua na Camada 7 (HTTP/HTTPS com regras de path/host); Network Load Balancer atua na Camada 4 (TCP/UDP ultra-rápido). |

---

# 8. Referências Oficiais da Documentação AWS

- [Guia do Exame AWS Certified Solutions Architect - Associate (SAA-C03)](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Security Groups vs. Network ACLs — VPC Security](https://docs.aws.amazon.com/vpc/latest/userguide/security.html)
- [NAT Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [Egress-Only Internet Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html)
- [AWS PrivateLink e VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html)
- [VPC Peering Guide](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
- [AWS Transit Gateway Documentation](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [AWS Well-Architected Framework — Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [AWS Well-Architected Framework — Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)

---

# 9. Apêndice Conceitual

- [Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)](./Apendice%20Conceitual%20-%20Guia%20das%20Camadas%20de%20Rede%20%28Modelo%20OSI%20L1%20a%20L7%29.md)
