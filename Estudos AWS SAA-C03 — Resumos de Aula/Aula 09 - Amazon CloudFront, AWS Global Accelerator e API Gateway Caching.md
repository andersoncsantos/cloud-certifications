# Aula 09 AWS SAA-C03 — Amazon CloudFront, AWS Global Accelerator e API Gateway Caching

> **Foco:** Domínio 3 — Arquiteturas de Alta Performance (24% do exame) | **Semana 5 de 12** | **Preparação para Fev/Mar 2027**
>
> **Legenda de destaques:** 🟡 regras, conceitos críticos e armadilhas de prova | 🟢 boas práticas, soluções ideais e respostas corretas

---

# 1. Visão Arquitetural e Conceitos Fundamentais

Na prova **SAA-C03**, é fundamental distinguir **quando acelerar conteúdo via cache na borda (CloudFront)**, **quando otimizar o roteamento de rede sem cache usando IPs estáticos Anycast (Global Accelerator)** e **quando aplicar cache diretamente na camada de API (API Gateway Caching)**.

## Amazon CloudFront (CDN — Camada 7)

- **Arquitetura:** Rede global de **Edge Locations** e **Regional Edge Caches** que armazena em cache conteúdo estático e dinâmico próximo ao usuário final.
- **Origens Suportadas:** Amazon S3, ALB/EC2, API Gateway, MediaPackage, servidores HTTP/HTTPS externos.
- **Segurança de Origem (S3):**
  - **OAC (Origin Access Control):** <mark style="background-color: #b7f7c4; color: #000000;">Padrão recomendado</mark> (substitui o OAI legado). Suporta ==criptografia SSE-KMS== no S3, todos os métodos HTTP e buckets em qualquer região.
- **Controle de Acesso ao Conteúdo:**
  - **Signed URLs:** Acesso temporário a ==um único arquivo/objeto== (ex.: vídeo, PDF).
  - **Signed Cookies:** Acesso temporário a <mark style="background-color: #b7f7c4; color: #000000;">múltiplos arquivos</mark> (ex.: cursos, área de assinantes).
- **Funções na Borda (Edge Compute):**
  - **CloudFront Functions:** JavaScript leve, ==sub-milissegundo==, apenas em *Viewer Request/Response* (ex.: reescrita de URL, cabeçalhos, redirecionamento). Menor custo.
  - **Lambda@Edge:** Node.js/Python completo, acesso à rede/arquivos, executa também em *Origin Request/Response* (ex.: A/B testing complexo, autenticação pesada).
- **Geo Restriction (Geo-blocking):** Whitelist ou blacklist de países no nível da distribuição.
- **Invalidação vs. Versionamento:** Invalidação força remoção do cache antes do TTL (custa após as primeiras 1.000 paths/mês). Versionamento no nome do arquivo (`app-v2.js`) é gratuito e imediato.

## AWS Global Accelerator (Rede Anycast — Camada 4)

- **Arquitetura:** Utiliza ==2 IPs estáticos Anycast== que anunciam a partir das Edge Locations da AWS e roteiam o tráfego TCP/UDP pelo **backbone privado da AWS** até o endpoint regional saudável mais próximo.
- **Sem Cache:** Diferente do CloudFront, ==não faz cache de conteúdo==; otimiza a rota de rede e reduz jitter/latência.
- **Failover Ultrarrápido:** Health checks contínuos redirecionam o tráfego em ==< 30 segundos== (sem depender de propagação/TTL de DNS como no Route 53).
- **Endpoints Suportados:** ALB, NLB, EC2 e Elastic IPs (suporta preservação do IP de origem e *client affinity*).

## Amazon API Gateway Caching

- **Finalidade:** Cache gerenciado no nível de **stage** (ou por método) para reduzir chamadas repetitivas ao backend (**Lambda, EC2, DynamoDB**).
- **Capacidade e TTL:** Tamanho de ==0,5 GB a 237 GB==; TTL padrão de ==300 segundos== (`0` a `3.600s`).
- **Invalidação:** Clientes podem enviar `Cache-Control: max-age=0` (com permissão IAM adequada) para forçar atualização.

---

# 2. Diagramas de Arquitetura (Mermaid)

### 1. Comparativo de Fluxo: CloudFront vs. Global Accelerator

```mermaid
flowchart TB
    Users["🌐 Usuários Globais"]

    subgraph CF_Flow["Amazon CloudFront (CDN — L7 | Com Cache)"]
        EdgeCF["Edge Locations + Regional Edge Cache"]
        OAC["OAC (Origin Access Control)"]
        S3["Amazon S3 (Privado + SSE-KMS)"]
        EdgeCF -- "Cache Miss" --> OAC --> S3
    end

    subgraph GA_Flow["AWS Global Accelerator (Anycast — L4 | Sem Cache)"]
        Anycast["2 IPs Estáticos Anycast<br/>(Backbone Privado AWS)"]
        ALB1["ALB Região Primária<br/>(sa-east-1)"]
        ALB2["ALB Região Secundária<br/>(us-east-1)"]
        Anycast -- "Rota Ótima / Failover < 30s" --> ALB1
        Anycast -. "Health Check Fail" .-> ALB2
    end

    Users -- "HTTP/HTTPS (Estático/Dinâmico)" --> EdgeCF
    Users -- "TCP/UDP (IPs Fixos / Jogos / IoT)" --> Anycast
```

```mermaid
flowchart LR
    Client["Cliente HTTPS"] --> CF["Amazon CloudFront<br/>(+ AWS WAF)"]
    CF -- "Conteúdo Estático" --> S3["Amazon S3 (OAC)"]
    CF -- "Rotas /api/*" --> APIGW["Amazon API Gateway"]
    APIGW -- "Cache Hit (TTL 300s)" --> Client
    APIGW -- "Cache Miss" --> Lambda["AWS Lambda / Backend"]
```

---

# 3. Matriz Comparativa e Trade-offs Arquiteturais

| **Dimensão** | **Amazon CloudFront** | **AWS Global Accelerator** | **API Gateway Caching** |
| --- | --- | --- | --- |
| **Camada / Protocolo** | L7 (HTTP/HTTPS/WebSocket) | L4 (TCP/UDP) | L7 (REST/HTTP APIs) |
| **Cache de Conteúdo** | **Sim** (Edge Locations) | **Não** (apenas roteamento ótimo) | **Sim** (por stage/método) |
| **IPs Estáticos** | Não (domínio DNS dinâmico) | **Sim** (2 IPs Anycast fixos) | Não |
| **Failover** | Origin Failover (HTTP 5xx/4xx) | Automático em **< 30s** | N/A |
| **Caso de Uso Típico** | Vídeos, imagens, SPAs, APIs HTTP | Jogos online UDP, IoT, allowlist de IP, VoIP | Evitar excesso de invocações no Lambda |

---

# 4. Boas Práticas nos 4 Pilares do Exame

- **Segurança:** Utilize **OAC** para bloquear acesso direto ao bucket S3. Associe **AWS WAF** e **AWS Shield** diretamente ao CloudFront na borda. Use **Signed URLs/Cookies** para conteúdo pago e **Field-Level Encryption** para dados sensíveis (ex.: cartão de crédito).
- **Resiliência:** Configure **Origin Groups** no CloudFront para failover automático entre dois buckets S3 ou dois ALBs. Para aplicações globais TCP/UDP com failover < 30s sem dependência de DNS cache, use **Global Accelerator**.
- **Performance:** Maximize o *Cache Hit Ratio* ajustando TTLs e encaminhando apenas headers/cookies/query strings estritamente necessários na **Cache Policy**. Utilize **CloudFront Functions** para manipulações simples em sub-milissegundo.
- **Otimização de Custos:** Use **Price Classes** no CloudFront (ex.: Price Class 100/200) se seus usuários estiverem restritos a regiões específicas. Prefira versionamento de objetos em vez de invalidações em massa.

---

# 5. Questões Comentadas no Estilo SAA-C03

## Questão 1

Uma empresa hospeda um aplicativo de jogos multiplayer global baseado em **UDP** em instâncias EC2 atrás de **Network Load Balancers (NLBs)** em três regiões AWS. Clientes corporativos e firewalls exigem uma **allowlist com apenas 2 endereços IP estáticos**, e o failover regional deve ocorrer em **menos de 30 segundos** sem depender de propagação de DNS. Qual solução atende a esses requisitos?

- **A)** Criar uma distribuição Amazon CloudFront apontando para os NLBs com TTL de 0 segundos.
- **B)** Configurar o **AWS Global Accelerator** com os NLBs regionais como endpoints.
- **C)** Configurar o Amazon Route 53 com Latency-Based Routing e Health Checks.
- **D)** Criar um Application Load Balancer (ALB) global com Elastic IPs associados.

### Gabarito Comentado: B

- **Por que está correta:** O <mark style="background-color: #b7f7c4; color: #000000;">AWS Global Accelerator</mark> fornece exatamente ==2 IPs estáticos Anycast==, suporta nativamente **TCP e UDP**, utiliza o backbone privado da AWS e faz failover em ==< 30 segundos== sem depender de TTL de DNS.
- **Por que as outras falham:**
  - **A:** CloudFront opera apenas em HTTP/HTTPS (L7), não suporta UDP e não fornece 2 IPs estáticos.
  - **C:** Route 53 depende de TTL de DNS nos clientes/resolvers, o que pode ultrapassar 30 segundos no failover e não oferece 2 IPs fixos.
  - **D:** ALBs são regionais, operam em HTTP/HTTPS e não aceitam Elastic IPs fixos diretamente.

---

## Questão 2

Uma plataforma de cursos online armazena videoaulas em um bucket privado do **Amazon S3** criptografado com **SSE-KMS**. A equipe precisa entregar os vídeos globalmente com baixa latência, impedir acesso direto ao S3 e permitir que usuários autenticados acessem **todos os vídeos de um módulo** após o login, sem gerar uma URL diferente para cada arquivo. Qual combinação atende aos requisitos?

- **A)** CloudFront com OAI (Origin Access Identity) e Signed URLs.
- **B)** CloudFront com **OAC (Origin Access Control)** e **Signed Cookies**.
- **C)** S3 Static Website Hosting com Bucket Policy pública e CORS.
- **D)** Global Accelerator com bucket S3 como endpoint direto.

### Gabarito Comentado: B

- **Por que está correta:** O <mark style="background-color: #b7f7c4; color: #000000;">OAC (Origin Access Control)</mark> é obrigatório quando o bucket S3 usa ==SSE-KMS== (o OAI legado não suporta KMS). Além disso, <mark style="background-color: #b7f7c4; color: #000000;">Signed Cookies</mark> permitem conceder acesso a **múltiplos arquivos** simultaneamente após a autenticação.
- **Por que as outras falham:**
  - **A:** OAI não suporta criptografia SSE-KMS e Signed URLs servem para um único arquivo por vez.
  - **C:** Expõe o conteúdo publicamente.
  - **D:** Global Accelerator não suporta S3 como endpoint direto e não faz cache de vídeo.

---

# 6. Laboratório Prático Mão-na-Massa (Hands-On AWS — Custo Zero)

**Objetivo:** Publicar um bucket **Amazon S3 privado** protegido por **CloudFront + OAC (Origin Access Control)**, validar o bloqueio de acesso direto ao S3 e testar o comportamento de cache e invalidação.

## Passo 1 — Criar Bucket S3 Privado

1. No Console AWS > **S3** > **Create bucket**, crie `lab09-cloudfront-oac-<SEU-NOME>`.
2. Mantenha **Block all public access** ativado e criptografia **SSE-S3** (ou **SSE-KMS** para testar o diferencial do OAC).
3. Faça upload de um arquivo `index.html` simples.

## Passo 2 — Criar Distribuição CloudFront com OAC

1. Acesse **CloudFront** > **Create distribution**.
2. Em **Origin domain**, selecione o bucket S3 criado.
3. Em **Origin access**, selecione **Origin access control settings (recommended)** > **Create new OAC**.
4. Defina **Default root object** como `index.html`.
5. Clique em **Create distribution** e, ao aparecer o aviso amarelo, clique em **Copy policy** e cole na **Bucket Policy** do S3.

## Passo 3 — Validar Cache e Bloqueio Direto

1. Acesse a URL direta do objeto no S3 → deve retornar **HTTP 403 AccessDenied**.
2. Acesse o domínio `*.cloudfront.net` → deve carregar o `index.html` com **HTTP 200**.
3. Via CLI/DevTools, observe o header `X-Cache: Miss from cloudfront` na primeira chamada e **`Hit from cloudfront`** nas chamadas seguintes.

## Passo 4 — Limpeza (Cleanup Checklist)

- Desabilite e exclua a distribuição **CloudFront**.
- Exclua o **OAC** criado.
- Esvazie e exclua o bucket **Amazon S3**.

---

# 7. Referência para Estudo: Legenda dos Serviços AWS

| **Serviço / Recurso AWS** | **Definição Rápida e Foco no Exame SAA-C03** |
| --- | --- |
| **Amazon CloudFront** | CDN global (L7) para cache de conteúdo estático e dinâmico com Edge Locations. |
| **Origin Access Control (OAC)** | Padrão seguro para restringir acesso a buckets S3 privados (suporta SSE-KMS). |
| **Signed URLs / Signed Cookies** | Controle de acesso temporário a 1 arquivo (URL) ou múltiplos arquivos (Cookies). |
| **CloudFront Functions** | JS ultraleve (sub-ms) em *Viewer Request/Response* para reescritas e headers. |
| **Lambda@Edge** | Funções Node.js/Python completas na borda (incluindo *Origin Request/Response*). |
| **AWS Global Accelerator** | Roteamento Anycast (L4, TCP/UDP) com 2 IPs estáticos e failover < 30s. |
| **API Gateway Caching** | Cache gerenciado por stage/método (0,5 a 237 GB) para reduzir carga no backend. |

---

# 8. Referências Oficiais da Documentação AWS

- [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Restricting Access to S3 using OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [AWS Global Accelerator Developer Guide](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)
- [Amazon API Gateway Caching](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html)

---

# 9. Apêndice Conceitual

- [Apêndice Conceitual — Guia das Camadas de Rede (Modelo OSI: L1 a L7)](./Apendice%20Conceitual%20-%20Guia%20das%20Camadas%20de%20Rede%20%28Modelo%20OSI%20L1%20a%20L7%29.md)
