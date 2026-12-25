# Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)

> **Foco:** Base transversal para os Domínios 1, 2 e 3 do exame AWS SAA-C03 | **Referência compartilhada entre todas as aulas** | **Preparação para Fev/Mar 2027**

---

# 1. Visão Geral do Modelo OSI

O **Modelo OSI (Open Systems Interconnection)** estrutura a comunicação de rede em **7 camadas hierárquicas**, da transmissão física (**Camada 1 / L1**) até a lógica de aplicação (**Camada 7 / L7**). Cada camada encapsula os dados da camada superior e adiciona suas próprias informações de controle (cabeçalhos).

Na prova **AWS SAA-C03**, identificar rapidamente em qual camada um serviço opera determina quais dados ele enxerga (bits, MAC, IP, porta TCP/UDP ou URL/HTTP) e qual problema arquitetural ele resolve.

---

# 2. Tabela Completa das 7 Camadas (L1 a L7)

| **Camada** | **Nome** | **O que enxerga / Unidade (PDU)** | **Protocolos e Padrões** | **Serviços AWS Correspondentes** |
| --- | --- | --- | --- | --- |
| **Camada 7 (L7)** | Aplicação (*Application*) | Requisições HTTP/HTTPS, rotas de URL (`/api`), cabeçalhos, cookies, métodos (`GET`/`POST`) e payloads (**Dados**). | HTTP, HTTPS, gRPC, WebSocket, DNS, NFS, SMB, SMTP, FTP, SSH | Application Load Balancer (ALB), Amazon API Gateway, AWS WAF, Amazon CloudFront, Amazon Route 53, AWS AppSync, S3 API, Amazon EFS, Amazon FSx |
| **Camada 6 (L6)** | Apresentação (*Presentation*) | Formatação, serialização, compressão e criptografia/descriptografia (**Dados**). | TLS/SSL, JSON, XML, MIME, Base64, JPEG, gzip | AWS Certificate Manager (ACM), AWS KMS, terminação TLS no ALB/NLB/CloudFront/API Gateway |
| **Camada 5 (L5)** | Sessão (*Session*) | Abertura, sincronização, manutenção e encerramento de diálogos/sessões entre aplicações (**Dados**). | Sockets, RPC, NetBIOS, PPTP, SOCKS | Sticky Sessions no ALB, Amazon API Gateway (WebSockets), AWS Systems Manager Session Manager, AWS Client VPN |
| **Camada 4 (L4)** | Transporte (*Transport*) | Comunicação ponta a ponta entre processos via números de porta, controle de fluxo e confiabilidade (**Segmentos TCP / Datagramas UDP**). | TCP, UDP, TLS puro | Network Load Balancer (NLB), Security Groups (regras por porta TCP/UDP), Network ACLs (regras por porta e faixa efêmera 1024–65535), AWS Global Accelerator, AWS Shield Standard (L4) |
| **Camada 3 (L3)** | Rede (*Network*) | Endereçamento lógico (IP) e roteamento de pacotes entre diferentes sub-redes e redes (**Pacotes**). | IPv4, IPv6, ICMP, BGP, IPsec, GENEVE | Amazon VPC, Route Tables, AWS Transit Gateway, VPC Peering, NAT Gateway, Internet Gateway, Gateway Load Balancer (GWLB), AWS Direct Connect, Site-to-Site VPN, AWS Shield Standard (L3) |
| **Camada 2 (L2)** | Enlace de Dados (*Data Link*) | Entrega local quadro a quadro entre nós adjacentes usando endereços físicos MAC e segmentação lógica (**Quadros / Frames**). | Ethernet (802.3), ARP, IEEE 802.1Q (VLAN), PPP | Elastic Network Interface (ENI), sub-redes VPC (isolamento L2 subjacente), interfaces virtuais (VIFs) e tags VLAN 802.1Q no AWS Direct Connect |
| **Camada 1 (L1)** | Física (*Physical*) | Transmissão bruta de sinais elétricos, ópticos ou eletromagnéticos pelo meio físico (**Bits**). | Fibra óptica, cabos Ethernet (Cat6/Cat6a), transceptores ópticos | Infraestrutura física dos Data Centers/AZs, Edge Locations, conexões físicas dedicadas (1/10/100 Gbps) do AWS Direct Connect, racks do AWS Outposts |

---

# 3. Como Interpretar as Camadas na Prova SAA-C03

- **Camadas Físicas e de Enlace (L1 e L2 — Conectividade de Base):** Aparecem quando o cenário trata de links físicos dedicados e segmentação local. Exemplo: o **AWS Direct Connect** estabelece uma conexão física (L1) com o roteador do cliente e usa VLANs 802.1Q (L2) para separar tráfego público e privado através de Virtual Interfaces (VIFs).
- **Camada de Rede (L3 — Roteamento e Endereçamento IP):** Sempre que o problema envolver blocos CIDR, tabelas de rotas (*Route Tables*), interconexão entre VPCs ou redes *on-premises*, estamos na L3. Serviços como **AWS Transit Gateway**, **VPC Peering**, **NAT Gateway** e **Gateway Load Balancer (GENEVE)** tomam decisões olhando para endereços IP de origem e destino, sem inspecionar a aplicação.
- **Camada de Transporte (L4 — Portas, Conexões e Alta Vazão):** Envolve protocolos TCP/UDP e números de porta (ex.: 80, 443, 8080, portas efêmeras `1024–65535`). O **Network Load Balancer (NLB)** e o **AWS Global Accelerator** atuam na L4 para entregar altíssima vazão com latência ultrabaixa e preservação do IP de origem, enquanto **Security Groups** (*stateful*) e **Network ACLs** (*stateless*) filtram tráfego por IP (L3) e porta/protocolo (L4).
- **Camadas Superiores (L5, L6 e L7 — Sessão, Criptografia e Lógica da Aplicação):** Na prática moderna (modelo TCP/IP), L5, L6 e L7 trabalham em conjunto no plano da aplicação. O **Application Load Balancer (ALB)**, o **Amazon API Gateway** e o **AWS WAF** operam até a L7: encerram a criptografia TLS (L6), mantêm sessões (L5) e inspecionam conteúdo HTTP (L7) para rotear por caminho (`/api/v1`), validar tokens JWT ou bloquear ataques como SQL Injection e XSS.

---

# 4. Referências Oficiais da Documentação AWS

- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Elastic Load Balancing User Guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [AWS WAF, Shield, and Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [AWS Global Accelerator Developer Guide](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)
- [AWS Transit Gateway Documentation](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
