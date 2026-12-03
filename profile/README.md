<div align="center">
  
  <img src="t3-marker.webp" alt="T3 LED Logo" width="120" />

  # T3 LED & T3 SOLUTION
  
  *Inovação em painéis de LED e mídia exterior em Goiânia e interior de Goiás.*

  [![Website](https://img.shields.io/badge/Site_Oficial-t3led.com.br-blue?style=for-the-badge&logo=google-chrome)](https://t3led.com.br)
  [![API](https://img.shields.io/badge/Docs_da_API-docs.t3led.com.br-blue?style=for-the-badge&logo=swagger)](https://docs.t3led.com.br)
  [![Frontend](https://img.shields.io/badge/Repositório-Frontend-black?style=for-the-badge&logo=github)](https://github.com/T3OOH/Frontend)
  [![Backend](https://img.shields.io/badge/Repositório-Backend-black?style=for-the-badge&logo=github)](https://github.com/T3OOH/Backend)

  ---
</div>

A **T3** opera em duas frentes de negócio, integradas numa plataforma única. Do primeiro clique no mapa ao pós-venda no CRM, a mesma base atende anunciantes, clientes e o nosso time.

> **T3 OOH:** Aluguel de espaço publicitário nos telões de LED da nossa rede. O anunciante navega, escolhe os pontos e recebe orçamentos automatizados.
> 
> **T3 Solution:** Venda, instalação e suporte de painéis de LED sob medida para casas, condomínios, empresas e empreendimentos.

---

## O que rola na plataforma?

<details>
<summary><b>Site Público (A vitrine)</b></summary>

- **Dual Experience:** Tela de entrada para escolher entre T3 OOH e T3 Solution, com vídeos para cada lado.
- **Mapa e Catálogo:** Filtros por estado e cidade (lista do IBGE), detalhes de cada telão com fotos enquadradas e "carrinho de orçamentos". Feito para o celular.
- **Motor de Preços:** Descontos progressivos calculados no servidor (15% em 3 meses, 20% em 6 e 30% a partir de 12).
- **IA T3:** Balão de dúvidas em todo o site, com respostas prontas a partir dos dados reais e encaminhamento para o comercial, a gestão ou o suporte técnico.
- **SEO e IAs:** Home com 100 no Lighthouse de celular, páginas pré-renderizadas no build, dados estruturados (schema.org), `sitemap.xml`, `llms.txt`, servidor MCP público e WebMCP.
- **LGPD:** Aviso de cookies com escolha, política de privacidade, exportar e excluir a própria conta.
</details>

<details>
<summary><b>Portal do Cliente e Equipe</b></summary>

- **Acesso:** Login por e-mail e senha (com reCAPTCHA) ou Google.
- **Segurança de Sessão:** Controle por aparelho. Alerta de "novo acesso" por e-mail com o botão "Não fui eu", que derruba as sessões e exige troca de senha.
- **Área do cliente:** Orçamentos, etapas da negociação, histórico e preferências de aparência.
- **Suporte 1-Click:** Botão "Acionar suporte" que abre o WhatsApp da equipe já com o contexto do erro e um código de rastreio.
</details>

<details>
<summary><b>CRM Comercial Integrado</b></summary>

- **Fila de leads:** Captação direto do site, com o lead assumido por um consultor de cada vez.
- **Funil visual:** Kanban por linha de negócio (OOH e Solution), do contato ao pós-venda.
- **Projetos Solution:** Aplicação, medidas, pixel pitch e serviços de cada projeto.
- **Ferramentas do Consultor:** Propostas em PDF, agenda, cupons de desconto, chat em tempo real e reuniões por vídeo.
</details>

<details>
<summary><b>Gestão (Admins)</b></summary>

- **Painéis:** Cadastro com fotos, foco automático da imagem (IA no navegador), recorte da capa, preço, tempo de reprodução e posição pelo link do Google Maps.
- **Indicadores e SLA:** KPIs, metas de SLA por processo, lead time e tempo por consultor.
- **Relatórios e tráfego:** Vendas, funil, previsão de receita, ocupação dos painéis, visitas e origem dos leads, com exportação.
- **Auditoria:** Registro de quem fez o que (antes/depois), cobrindo a interface e o banco.
- **Equipe:** Usuários, perfis e caixas `@t3led.com.br`.
- **Busca global:** `Ctrl+K` / `Cmd+K` em todo o painel.
</details>

<details>
<summary><b>App Desktop (T3 Gestor)</b></summary>

- **T3 Gestor:** Gestão e CRM numa janela própria (Windows), com o login do site, notificações, relatórios em Excel/PDF e atualização automática.
- **T3 Launcher:** Baixa, atualiza e abre o T3 Gestor, no estilo Steam/Riot.
</details>

---

## Nossos Repositórios

| Repositório | Propósito | Stack | Onde roda |
| :--- | :--- | :--- | :--- |
| **[Frontend](https://github.com/T3OOH/Frontend)** | Site público, mapa, portal, Gestão e CRM. | React 19, Vite, TypeScript, Tailwind | Hostinger (`t3led.com.br`) |
| **[Backend](https://github.com/T3OOH/Backend)** | API REST e WebSocket (produção). | Node.js 22, Express 5, Prisma 7, Socket.IO, Zod | VPS própria (`api.t3led.com.br`) |
| **[BackendJS](https://github.com/T3OOH/BackendJS)** | A mesma API reescrita + serviço de eventos. | NestJS (JavaScript), Prisma 7, Rust | *Ainda não publicado* |
| **[AppT3](https://github.com/T3OOH/AppT3)** | T3 Gestor, T3 Launcher e serviço de relatórios. | Java 25, JavaFX, Python (FastAPI) | GitHub Releases (`.msi`) |
| **[ApiDocs](https://github.com/T3OOH/ApiDocs)** | Documentação da API. | HTML, CSS e JS puros | Hostinger (`docs.t3led.com.br`) |
| **[Ambiente](https://github.com/T3OOH/Ambiente)** | Ambiente de desenvolvimento local. | Docker Compose | Computador do dev |

> **Infraestrutura:** API, **PostgreSQL 17** e **Storage** (Supabase *self-hosted*, com miniaturas pelo imgproxy) em Docker numa VPS própria, atrás de um proxy com HTTPS. E-mails transacionais via **Resend** (`nao-responda@t3led.com.br`); site e e-mails do domínio na **Hostinger**.
> *Repositórios, pipeline e o que falta: [MAPA.md](https://github.com/T3OOH/.github/blob/main/MAPA.md).*

---

## Fluxos e Arquitetura

### Ecossistema T3

```mermaid
flowchart LR
    V[Visitantes e clientes] --> FE
    E[Equipe T3] --> FE
    E --> APP[T3 Gestor<br/>app desktop]
    FE[Frontend<br/>t3led.com.br<br/>Hostinger] -- REST JWT + WebSocket --> BE
    APP -- REST + WebSocket --> BE
    APP --> REL[Relatórios<br/>Python local]
    subgraph VPS[VPS · api.t3led.com.br]
        BE[Backend<br/>API]
        DB[(PostgreSQL 17)]
        ST[(Storage<br/>fotos e anexos)]
        BE --> DB
        BE --> ST
    end
    FE -- fotos --> ST
    BE --> RS[Resend<br/>e-mails]
    BE --> GO[Google<br/>login e reCAPTCHA]
    BE --> HG[API da Hostinger<br/>caixas de e-mail]
    BE --> AI[Claude<br/>IA T3]
```

### A Jornada do Lead

```mermaid
flowchart LR
    S[Visita ao site<br/>origem rastreada] --> F{Lead}
    F -- Mapa/Catálogo --> Q[Fila CRM<br/>T3 OOH]
    F -- Orçamento Solution --> QS[Fila CRM<br/>T3 Solution]
    F -- IA T3 --> Q
    Q --> C[Consultor assume]
    QS --> C
    C --> P[Funil comercial:<br/>Contato ➔ Proposta ➔ Pós-venda]
    P --> G((Ganho / Perdido))
```
