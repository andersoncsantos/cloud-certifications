# Aula 04 AWS SAA-C03 — Balanceamento de Carga, Auto Scaling e Roteamento Global (ELB, ASG e Route 53)

Foco: Domínio 2 — Arquiteturas Resilientes (26% do exame) | Semana 2 de 12 (Cronograma para Feb/Mar 2027)


# 1. Visão Arquitetural e Conceitos Fundamentais


## Elastic Load Balancing (ELB)

- Application Load Balancer (ALB — Camada 7):

- Opera em HTTP, HTTPS, gRPC e WebSocket.

- Realiza roteamento avançado baseado em path (/api/v1), host (app.exemplo.com), cabeçalhos HTTP e query strings.

- Suporta autenticação nativa de usuários integrada ao Amazon Cognito ou Identity Providers externos compatíveis com OIDC (OpenID Connect).

- Oferece Sticky Sessions (afinidade de sessão) nativas baseadas em cookies gerados pelo ALB ou pela aplicação backend.

- Atenção para o exame: Não possui endereços IP estáticos. O ALB escala dinamicamente e é acessível via CNAME público. Caso IPs públicos estáticos sejam obrigatórios para allowlist de clientes, implante o AWS Global Accelerator à frente do ALB.

- Network Load Balancer (NLB — Camada 4):

- Opera em nível de transporte: TCP, UDP e TLS puro.

- Projetado para lidar com picos massivos e milhões de requisições por segundo com latência ultrabaixa (~100 ms em relação aos ~400 ms médios de processamento L7 do ALB).

- Fornece um endereço IP estático fixo por Availability Zone e suporta a associação direta de Elastic IPs próprios (EIP).

- Preserva de maneira nativa o endereço IP de origem do cliente até a instância final sem necessidade do cabeçalho X-Forwarded-For.

- Escolha mandatória para tráfego não-HTTP (jogos multijogador, pipelines IoT, brokers MQTT) ou clientes corporativos com regras estritas de firewall.

- Gateway Load Balancer (GWLB — Camada 3):

- Implanta, gerencia e escala frotas horizontais de appliances virtuais de rede terceirizados (Next-Gen Firewalls, sistemas IDS/IPS e inspetores de pacote).

- Opera na Camada de Rede (L3 Gateway) roteando todo o tráfego de forma transparente via protocolo GENEVE (porta 6081), preservando os cabeçalhos e payloads originais sem necessidade de reconfiguração de roteamento nos servidores da aplicação.


## Amazon EC2 Auto Scaling (ASG)

- Provisiona e encerra instâncias EC2 dinamicamente para atender à demanda de tráfego, garantindo distribuição equilibrada entre múltiplas Availability Zones (AZs).

- Políticas de Escala:

- Target Tracking Scaling: Mantém uma métrica agregada em um valor alvo predefinido (ex.: manter utilização média de CPU do grupo em 60% ou ALBRequestCountPerTarget em 1.000 requisições). A AWS ajusta a capacidade de forma contínua.

- Step / Simple Scaling: Dispara ações de aumento ou redução com base em alarmes granulares do Amazon CloudWatch, aplicando degraus de capacidade (ex.: se CPU > 70% adicione 1 instância; se CPU > 85% adicione 3 instâncias).

- Scheduled Scaling: Agenda alterações de capacidade mínima, desejada e máxima em datas e horários previsíveis (ex.: Black Friday, abertura de pregão às 09:00).

- Predictive Scaling: Algoritmo de Machine Learning que analisa os últimos 14 dias de padrões de tráfego para prever picos e iniciar as instâncias com antecedência suficiente para vencer o tempo de inicialização (boot).

- Health Checks e Lifecycle Hooks:

- Health Check Type (EC2 vs. ELB): O padrão do ASG é monitorar apenas o status do hipervisor e hardware (EC2). Se o servidor web (Nginx/Apache) ou o processo de aplicação travar emitindo HTTP 503, o ASG ignora a falha. Alterar o tipo de verificação explicitamente para ELB delega a validação aos testes de integridade do Target Group, substituindo instâncias degradadas.

- Lifecycle Hooks: Permite pausar transições de estado da instância nas fases Pending:Wait (permitindo scripts de aquecimento, download de assets pesados e checagens prévias) ou Terminating:Wait (permitindo drenagem de filas de processamento, cópia de logs para o Amazon S3 e encerramento seguro).


## Amazon Route 53 (DNS e Roteamento Global)

- Alias Records vs. CNAME:

- Alias Record: Funcionalidade proprietária da AWS. Aponta diretamente para recursos gerenciados na AWS (ALB, NLB, CloudFront Distribution, Elastic Beanstalk e S3 Website Endpoints). Pode ser configurado no domínio raiz (Zone Apex, ex.: minhaempresa.com.br) e as consultas DNS para registros Alias apontando para recursos AWS são gratuitas.

- CNAME: Aponta um nome canônico para outro nome de domínio (ex.: www.minhaempresa.com.br para app.elb.amazonaws.com). Não pode ser utilizado no Zone Apex devido às regras do protocolo RFC do DNS e incorre em cobrança regular por consulta DNS processada.

- Políticas de Roteamento:

- Simple: Resolução direta de um único recurso ou retorno randômico de múltiplos endereços IP sem avaliação de saúde ativa.

- Weighted: Distribuição percentual de tráfego entre múltiplos endpoints. Essencial para implantações Canary, testes A/B ou migrações graduais de infraestrutura legada para cloud.

- Latency: Encaminha a solicitação do usuário para a região AWS que oferece a menor latência de rede medida globalmente para aquele cliente.

- Failover: Arquitetura Ativo-Passivo. Direciona todo o tráfego para o endpoint primário e, caso o Health Check associado aponte falha contínua, comuta automaticamente para o endpoint secundário (disaster recovery).

- Geolocation: Roteia usuários com base em sua localização geográfica identificada por continente, país ou subdivisão estadual. Utilizado estritamente para localização de conteúdo e conformidade jurídica (ex.: retenção de dados da UE).

- Geoproximity: Roteia o tráfego com base na proximidade física real calculada entre o cliente e os recursos AWS (definidos por latitude/longitude ou regiões), permitindo ajustar a área de abrangência via valores de Bias (-99 a +99).

- Multi-Value Answer: Retorna até 8 registros DNS saudáveis aleatórios em resposta a uma única consulta, oferecendo balanceamento DNS básico com suporte a Route 53 Health Checks.


# 2. Diagramas de Arquitetura


## Diagrama 1 — Arquitetura Multi-AZ ELB e Auto Scaling

```mermaid
flowchart LR
    U[Usuários / DNS] --> R53[Route 53]
    R53 --> ELB[Elastic Load Balancing]

    subgraph AZ_A[Zona de Disponibilidade A]
        EC1[Instância EC2]
        EC2[Instância EC2]
    end

    subgraph AZ_B[Zona de Disponibilidade B]
        EC3[Instância EC2]
        EC4[Instância EC2]
    end

    ELB --> EC1
    ELB --> EC2
    ELB --> EC3
    ELB --> EC4

    ASG[EC2 Auto Scaling Group] -. Saúde e capacidade .-> EC1
    ASG -. Escala em ambas AZs .-> EC3
```


## Diagrama 2 — Escolha do Load Balancer (ALB, NLB e CLB)

```mermaid
flowchart TD
    A[Qual protocolo/caso?] --> B{HTTP/HTTPS/gRPC}
    B -- Sim --> ALB[ALB — Camada 7]
    A --> C{TCP/UDP/TLS puro / IP estático}
    C -- Sim --> NLB[NLB — Camada 4]
    A --> D{Aplicação clássica antiga}
    D -- Sim --> CLB[CLB — legado]
```


## Diagrama 3 — Políticas de Escala do Auto Scaling

```mermaid
flowchart TD
    M[CloudWatch Metrics] --> P{Tipo de política}
    P --> DP[Dinâmica]
    P --> PR[Preemptiva]
    P --> SC[Agendada]
    P --> ST[Step Scaling]
    DP --> ASG[Auto Scaling Group]
    PR --> ASG
    SC --> ASG
    ST --> ASG
```


## Diagrama 4 — Políticas de Roteamento do Amazon Route 53

```mermaid
flowchart LR
    DNS[Consulta DNS] --> P{Política}
    P --> SIMPLE[Simple]
    P --> WEIGHTED[Weighted]
    P --> LATENCY[Latency]
    P --> GEO[Geolocation]
    P --> FAILOVER[Failover]
    P --> MR[Multi-value]
```


# 3. Matriz de Casos de Uso e Trade-offs Arquiteturais

| Cenário / Requisito | Solução Ideal | Por que não as alternativas? |
| --- | --- | --- |
| Aplicação web HTTPS precisa rotear /checkout para ECS e /catalogo para EC2 exigindo IPs estáticos públicos para o firewall dos clientes. | AWS Global Accelerator + Application Load Balancer (ALB) | O ALB não disponibiliza endereços IP estáticos nativos (usa DNS com IPs voláteis). O NLB fornece IPs estáticos, mas opera na Camada 4 e é incapaz de analisar cabeçalhos HTTP ou rotas de URL (/checkout, /catalogo). |
| Aplicação de folha de pagamento legada leva 6 minutos para inicializar e sofre degradação severa todo dia útil pontualmente às 09:00. | Scheduled Scaling combinado com Predictive Scaling no EC2 ASG | Target Tracking e Step Scaling são mecanismos reativos: o alarme de CPU só dispara quando a carga já saturou as instâncias existentes, somando 6 minutos adicionais de inicialização para cada nova máquina. |
| Apontar o domínio raiz da empresa (minhaempresa.com.br) diretamente para um balanceador Application Load Balancer sem custo de DNS. | Registro Alias do Amazon Route 53 apontando para o ALB | Conforme o padrão DNS (RFC 1034/1035), registros CNAME não podem coexistir no Zone Apex (domínio raiz). Um registro do tipo A fixo quebra quando os nós do ALB escalam dinamicamente. |
| Exigência de conformidade regulatória (LGPD/GDPR) para garantir que usuários da União Europeia acessem exclusivamente o datacenter de Frankfurt. | Route 53 Geolocation Routing Policy | A política por Latency roteia pela velocidade de resposta técnica, o que pode direcionar um usuário da UE para Londres ou Virgínia caso haja oscilações de tráfego, violando a barreira legal de soberania de dados. |
| Aplicação web Java trava devido a Out Of Memory, respondendo HTTP 503 aos usuários, mas o sistema operacional Linux continua respondendo ping. O ASG não realiza substituições. | Alterar o Health Check Type do Auto Scaling Group de EC2 para ELB | O Health Check padrão EC2 avalia somente a resposta do hypervisor e placas de rede da VM. Como o Linux permanece ativo, a máquina é considerada saudável. O teste ELB valida o código HTTP da aplicação via Target Group. |


# 4. Boas Práticas nos 4 Pilares do Exame


## Pilar de Segurança

- Isolamento de Camadas via Security Groups: Configure as instâncias de backend em sub-redes privadas. Defina o Security Group das instâncias para aceitar tráfego de entrada na porta da aplicação única e exclusivamente a partir do Security Group ID associado ao Load Balancer (evite expor faixas de CIDR abertas).

- Terminação TLS Segura: Associe certificados digitais emitidos pelo AWS Certificate Manager (ACM) diretamente aos Listeners do ALB/NLB. Configure regras de redirecionamento automático de HTTP (porta 80) para HTTPS (porta 443) com status HTTP 301.

- Proteção de DNS Corporativo: Implemente o Route 53 Resolver DNS Firewall para mitigar exfiltração de dados via túneis DNS e bloquear consultas recursivas a domínios maliciosos conhecidos.


## Pilar de Resiliência

- Cross-Zone Load Balancing: No Application Load Balancer, o balanceamento entre zonas é habilitado por padrão e sem custos extras de tráfego inter-AZ. No Network Load Balancer, o recurso vem desabilitado por padrão e sua ativação acarreta cobranças de transferência de dados entre zonas de disponibilidade, exigindo avaliação prévia de custo-benefício.

- Deregistration Delay (Connection Draining): Ajuste o tempo de desregistro (padrão de 300 segundos) de acordo com o perfil das requisições. Garante que conexões em andamento sejam concluídas com sucesso antes que a instância seja terminada pelo Auto Scaling.

- Calculated Health Checks: Utilize checagens calculadas no Route 53 para combinar múltiplos alarmes do CloudWatch e monitores de integridade antes de autorizar um failover global automático, evitando flapping de rota.


## Pilar de Performance

- Protocolos e Latência Extrema: Adote o NLB quando o workload exigir resposta em sub-milissegundos e conexões TCP/UDP nativas sem processamento de cabeçalhos de camada 7.

- Golden AMIs Pré-aquecidas: Reduza drasticamente o tempo de inicialização de novas instâncias no Auto Scaling utilizando o EC2 Image Builder para criar AMIs que já contenham binários, bibliotecas e runtimes instalados, minimizando execuções lentas de scripts no User Data.


## Pilar de Otimização de Custos

- Consolidação de Balanceadores: Aproveite os recursos de Host-based e Path-based Routing do ALB para consolidar dezenas de microsserviços em um único balanceador, eliminando o custo base de provisionamento de múltiplos ELBs ociosos.

- Estratégia de Compra no ASG: Use Mixed Instances Policies no Auto Scaling Group para mesclar instâncias On-Demand (para a linha de base de capacidade crítica) com instâncias Spot (para picos de escala dinâmica), alcançando até 90% de economia financeira.


# 5. Questões Comentadas no Estilo SAA-C03


## Questão 1

Uma empresa de transmissão de eventos esportivos ao vivo está migrando sua plataforma para a AWS. A solução precisa ingerir fluxos de vídeo em tempo real utilizando pacotes UDP com latência ultrabaixa. Além disso, os parceiros de transmissão corporativa exigem que os pontos de terminação de rede da ingestão possuam endereços IP públicos estáticos para inclusão prévia em listas de permissão (allowlist) de firewalls corporativos. Durante partidas de finais de campeonato, o volume de conexões atinge picos repentinos de mais de 3 milhões de pacotes por segundo em intervalos de poucos minutos.

Qual arquitetura atende a esses requisitos com o menor impacto operacional e maior eficiência?

- A) Implementar um Application Load Balancer configurado com um Listener HTTP/2 apontando para um Auto Scaling Group de instâncias EC2 otimizadas para computação.

- B) Implementar um Network Load Balancer distribuído em múltiplas Availability Zones com um Elastic IP estático associado a cada sub-rede pública, roteando para as instâncias de backend.

- C) Configurar uma distribuição do Amazon CloudFront com registros CNAME apontando diretamente para as instâncias EC2 com IP público estático em cada AZ.

- D) Criar um Gateway Load Balancer associado a um grupo de instâncias EC2 executando firewalls de terceiros para converter o tráfego UDP em tráfego HTTPS.

Gabarito: B

- Justificativa detalhada:

- A está incorreta: O Application Load Balancer opera na Camada 7 e não oferece suporte nativo para tráfego UDP puro, além de não possuir endereços IP fixos dedicados por padrão.

- B está correta: O Network Load Balancer opera na Camada 4, suporta tráfego UDP em escala de milhões de requisições por segundo com latência de frações de milissegundo, e permite a alocação explícita de um Elastic IP estático para cada Availability Zone onde atua, atendendo perfeitamente ao requisito de allowlist de firewall.

- C está incorreta: O Amazon CloudFront é projetado primariamente para tráfego web baseado em HTTP/HTTPS e WebSockets; ele não faz terminação nem proxy reverso de streaming UDP bruto voltado a firewalls com IPs fixos de backend direto.

- D está incorreta: O Gateway Load Balancer tem como objetivo o roteamento transparente de tráfego para inspeção de pacotes via GENEVE e firewalls virtuais; ele não atua como endpoint de terminação direta de mídia pública com Elastic IPs para ingestão de parceiros.


## Questão 2

Uma plataforma de comércio eletrônico executa sua aplicação web em um grupo do Amazon EC2 Auto Scaling associado a um Application Load Balancer (ALB) distribuído em três Availability Zones. Devido a uma alteração recente no código, um vazamento gradual de memória faz com que o servidor web interno das instâncias trave após algumas horas de uso contínuo, retornando erros HTTP 503 Service Unavailable para os clientes finais. No entanto, o sistema operacional das instâncias continua em execução regular e respondendo comandos. A equipe de operações notou que o Auto Scaling Group não está substituindo as instâncias degradadas.

O que o Arquiteto de Soluções deve fazer para garantir que o Auto Scaling substitua automaticamente as instâncias que apresentarem essa falha?

- A) Criar um alarme do Amazon CloudWatch para monitorar a métrica NetworkIn da instância e disparar uma política de Step Scaling no ASG.

- B) Alterar o tipo de Health Check do Auto Scaling Group de EC2 para ELB e assegurar que o Target Group do ALB tenha validações de integridade HTTP configuradas.

- C) Habilitar o atributo Sticky Sessions baseado em cookies de aplicação no Application Load Balancer para redirecionar os usuários afetados.

- D) Adicionar um Lifecycle Hook do tipo Terminating:Wait para reiniciar automaticamente as instâncias travadas via AWS Systems Manager.

Gabarito: B

- Justificativa detalhada:

- A está incorreta: A métrica NetworkIn não avalia o comportamento de execução da aplicação web nem a emissão de códigos HTTP de erro, sendo ineficaz para capturar vazamentos de memória da camada de aplicação.

- B está correta: Por padrão, o Auto Scaling Group utiliza a checagem do tipo EC2, que valida apenas o estado de execução da máquina virtual (hardware e hipervisor). Como o sistema operacional continua rodando, a máquina parece saudável. Ao alterar o Health Check para ELB, o ASG passa a consultar os testes de integridade do Target Group; quando o ALB detecta que o serviço responde falhas sucessivas (como HTTP 503) e marca a instância como Unhealthy, o ASG é acionado para encerrá-la e provisionar uma nova máquina saudável.

- C está incorreta: Sticky Sessions apenas vincula clientes específicos a instâncias fixas; isso agravaria o problema ao manter os mesmos usuários conectados à instância defeituosa que retorna HTTP 503.

- D está incorreta: Lifecycle Hooks servem para interceptar estados transitórios do ciclo de vida (pausando o encerramento ou inicialização para rotinas externas); eles não identificam a falha de aplicação nem forçam a substituição automática das instâncias travadas.


# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero / Free Tier)

- Passo 1 — Criação do Launch Template:

- Acesse o console do EC2 e navegue até Launch Templates > Create Launch Template.

- Nomeie como LT-Lab-Aula04 e selecione a AMI Amazon Linux 2023 (elegível ao Free Tier).

- Escolha o tipo de instância t2.micro (ou t3.micro).

- No campo User Data (aba Advanced Details), insira o script bash para inicialização do serviço:

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl start httpd
systemctl enable httpd
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
INSTANCE_ID=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/meta-data/instance-id)
echo "<h1>Servidor Web Ativo - Instancia: $INSTANCE_ID</h1>" > /var/www/html/index.html
```

- Passo 2 — Criação do Target Group e Application Load Balancer:

- Em Target Groups, clique em Create target group, selecione o tipo Instances, nomeie como TG-Lab-Aula04, protocolo HTTP, porta 80. Defina o Health Check com path / e threshold de 2 requisições. Avance sem adicionar instâncias manuais.

- Em Load Balancers, clique em Create Application Load Balancer, nomeie como ALB-Lab-Aula04, esquema Internet-facing, selecione sua VPC padrão e marque pelo menos 2 Availability Zones com sub-redes públicas.

- No Security Group do ALB, libere a porta 80 (HTTP) para 0.0.0.0/0.

- No Listener, encaminhe o tráfego da porta 80 para o Target Group TG-Lab-Aula04.

- Passo 3 — Provisionamento do EC2 Auto Scaling Group:

- Vá em Auto Scaling Groups > Create Auto Scaling group. Nomeie como ASG-Lab-Aula04 e selecione o Launch Template LT-Lab-Aula04.

- Selecione as mesmas sub-redes do ALB.

- Na etapa de integração de rede e balanceamento, selecione Attach to an existing load balancer e escolha o Target Group TG-Lab-Aula04.

- Ponto Crítico: Na seção Health checks, marque a caixa de seleção Turn on Elastic Load Balancing health checks. Defina o período de carência (Health check grace period) para 300 segundos.

- Configure o Group Size: Capacidade Desejada = 2, Mínimo = 2, Máximo = 4.

- Em Automatic scaling, defina uma política de Target Tracking para manter a métrica Average CPU Utilization em 50%. Finalize a criação.

- Passo 4 — Validação e Teste Prático de Auto-Healing:

- Aguarde as 2 instâncias atingirem o status Healthy no Target Group. Cole o DNS público do ALB no navegador web e atualize várias vezes: você verá o identificador da instância alternando entre os dois servidores.

- Conecte-se a uma das instâncias via EC2 Instance Connect ou SSM Session Manager.

- Force manualmente uma interrupção crítica do serviço web para simular um travamento de aplicação:

```bash
sudo systemctl stop httpd
```

- Acompanhe o Target Group do ALB: em cerca de 30 a 60 segundos, a instância mudará seu status para Unhealthy.

- Como o ASG está com Health Check configurado para ELB, ele detectará a falha de integridade, iniciará o encerramento da máquina com problema e provisionará automaticamente uma nova instância em seu lugar, restabelecendo a capacidade desejada sem intervenção humana.

- Passo 5 — Desprovisionamento e Limpeza (Zero Custos):

- Para evitar custos residuais fora do escopo de testes:

- Exclua o Auto Scaling Group ASG-Lab-Aula04 (aguarde a terminação completa das instâncias).

- Exclua o Application Load Balancer ALB-Lab-Aula04.

- Exclua o Target Group TG-Lab-Aula04.

- Exclua o Launch Template LT-Lab-Aula04.


# 7. Legenda Simplificada dos Serviços AWS

| Serviço / Recurso | Explicação Simplificada (1 frase) |
| --- | --- |
| ALB (Application Load Balancer) | Balanceador Camada 7 para HTTP/HTTPS com roteamento avançado por URL, headers e suporte a containers. |
| NLB (Network Load Balancer) | Balanceador Camada 4 de altíssima performance para tráfego TCP/UDP com latência ultrabaixa e IPs fixos por AZ. |
| GWLB (Gateway Load Balancer) | Balanceador Camada 3 que inspeciona e escala frotas horizontais de appliances de segurança via GENEVE. |
| AWS Global Accelerator | Serviço de aceleração que usa a rede global da AWS fornecendo 2 Anycast IPs estáticos para rotear tráfego. |
| EC2 Auto Scaling | Gerenciador automático que adiciona ou remove servidores EC2 para manter a estabilidade e suprir a demanda. |
| Target Tracking Scaling | Política do ASG que ajusta automaticamente a capacidade para manter uma métrica fixa (ex.: CPU em 50%). |
| Predictive Scaling | Algoritmo baseado em Machine Learning que prevê tráfego futuro e pré-aquece instâncias antes de picos. |
| Lifecycle Hooks | Mecanismo que pausa a inicialização ou o encerramento de instâncias no ASG para executar tarefas personalizadas. |
| Connection Draining (Deregistration Delay) | Período de carência que aguarda requisições em trânsito encerrarem antes de remover uma instância do ELB. |
| Amazon Route 53 | Serviço de DNS altamente disponível e escalável da AWS com gerenciamento de domínios e health checks. |
| Alias Record | Registro DNS proprietário da AWS que aponta para recursos da nuvem sem custo e funciona no domínio raiz (Zone Apex). |
| Geolocation Routing | Política de DNS do Route 53 que direciona conexões com base na localização geográfica real (país/continente) do cliente. |
| Latency Routing | Política de DNS do Route 53 que envia o usuário para a região AWS com a menor latência de rede estimada. |
| Health Check (ELB) | Validação contínua da saúde do servidor web feita pelo Target Group para alertar o ASG sobre falhas na aplicação. |
| EC2 Image Builder | Pipeline automatizado para criar, testar e implantar AMIs pré-configuradas (Golden AMIs) e seguras na nuvem. |


# 8. Referências Oficiais da Documentação AWS

- Guia do Exame AWS SAA-C03

- Elastic Load Balancing (ELB) User Guide

- Amazon EC2 Auto Scaling User Guide

- Amazon Route 53 Developer Guide

- AWS Global Accelerator Documentation


# 9. Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)

| Camada OSI | O que enxerga / escopo | Protocolos Comuns | Serviços AWS Associados |
| --- | --- | --- | --- |
| L7 — Aplicação | Conteúdo das mensagens, requisições completas, URLs, Cookies, Headers, payloads JSON/XML | HTTP, HTTPS, gRPC, WebSocket, DNS, FTP, SMTP | ALB, Amazon Route 53, API Gateway, AWS WAF, CloudFront |
| L6 — Apresentação | Formatação de dados, criptografia, compressão e decodificação estrutural de sintaxe | TLS, SSL, SSH, ASCII, JPEG, MPEG | Recursos de terminação TLS nativa no ALB, NLB e CloudFront |
| L5 — Sessão | Controle de diálogo contínuo, estabelecimento e término de sessões entre sistemas | RPC, NetBIOS, PPTP, SOCKS | Gerenciamento de sessões mantidas por ALB (Sticky Sessions) |
| L4 — Transporte | Portas de origem e destino, fluxos lógicos de conexão de ponta a ponta sem ler o conteúdo | TCP, UDP, TLS puro | NLB, Security Groups (regras por porta/protocolo), NACLs |
| L3 — Rede | Roteamento de pacotes por endereçamento lógico de rede global (IP origem/destino) | IPv4, IPv6, ICMP, IPsec, GENEVE | GWLB, VPC Route Tables, Virtual Private Gateway, Transit Gateway |
| L2 — Enlace | Endereços físicos locais (MAC Address), frames na mesma rede local e controle de acesso ao meio | Ethernet, ARP, VLAN (802.1Q), PPP | Interfaces de Rede Elásticas (ENI), VPC Subnets, AWS Direct Connect |
| L1 — Física | Sinais elétricos, pulsos ópticos, frequências de rádio e cabos de transmissão de dados | Fibra Óptica, Cat6/RJ45, DWDM | Portas físicas de fibra do AWS Direct Connect, Racks do AWS Outposts |
