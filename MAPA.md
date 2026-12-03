# Mapa da T3 OOH

O que já existe, onde roda, o que falta e como o código chega à produção. Atualizado em 2026-12-03.
Trabalho em andamento, pendências e regras para o Claude continuar em qualquer computador: [CONTEXTO.md](CONTEXTO.md).

## Visão geral

```mermaid
flowchart LR
    subgraph Hostinger
        FE[Frontend<br/>t3led.com.br]
        DOCS[ApiDocs<br/>docs.t3led.com.br]
    end
    subgraph VPS[VPS FBR.Dev · projeto T3Led · /opt/t3led]
        PX[Proxy Caddy<br/>api.t3led.com.br]
        BE[t3led-api<br/>Backend TS]
        DB[(t3led-db<br/>Postgres 17)]
        ST[(t3led-storage<br/>+ imgproxy)]
        PX --> BE
        PX -- /storage/v1 --> ST
        BE --> DB
        BE --> ST
    end
    REL[GitHub Releases<br/>T3 Gestor .msi<br/>T3 Launcher .zip]
    subgraph Construcao[Em construção]
        BJ[BackendJS<br/>NestJS + Rust]
    end
    FE --> PX
    APP[T3 Gestor<br/>app desktop] --> PX
    APP -. atualização .-> REL
    BJ -. substituirá .-> BE
```

Desde 2026-11-19 a API, o banco e o Storage rodam na VPS (Docker Compose versionado em
`FBR-Dev-Technology/Backend` `infra/t3led`). O Render (`t3-led-ooh-plataforma`) está suspenso e o Supabase cloud
(`obpzodeqatopkhatqwmk`) intacto, só para rollback; nenhum dos dois atende produção.

## Repositórios

| Repositório | Estado | Commits | Publicação | CI |
| --- | --- | --- | --- | --- |
| [Frontend](https://github.com/T3OOH/Frontend) | Em produção | 90 desde 2026-07-13 | Hostinger: a `main` vai pelo workflow Espelho GitLab (`fbr-dev-group/T3Led`) e a Hostinger publica | lint, typecheck, build |
| [Backend](https://github.com/T3OOH/Backend) | Em produção | 58 desde 2026-07-13 | VPS (T3Led): `infra/t3led/deploy-api.sh` depois do merge | typecheck, build |
| [BackendJS](https://github.com/T3OOH/BackendJS) | Migração quase completa, não publicado | 30 desde 2026-10-31 | Ainda não publicado (o destino é a VPS; o `render.yaml` é da ideia antiga) | lint, 236 testes, e2e, build + Rust fmt/clippy/test |
| [AppT3](https://github.com/T3OOH/AppT3) | Em uso pela equipe (v1.3.0) | 40 desde 2026-11-03 | Releases no GitHub | `mvn verify`, ruff, pytest, pacote Windows |
| [ApiDocs](https://github.com/T3OOH/ApiDocs) | Em produção (público, `noindex`) | 16 desde 2026-11-04 | Hostinger: por zip (MCP da Hostinger) até o app da Hostinger ter acesso ao repositório; então, deploy da `main` | conferência das 89 rotas |
| [Ambiente](https://github.com/T3OOH/Ambiente) | Pronto | — | — | `docker compose config`, shellcheck |
| [.github](https://github.com/T3OOH/.github) | Padrões da organização | — | — | — |

## O que já foi feito

### Plataforma (Frontend + Backend)
- **Site público**: tela de escolha T3 OOH × T3 Solution, catálogo, mapa interativo (celular incluso), página da T3 Solution com vídeo, SEO para Google e IAs, cabeçalhos de segurança.
- **Contas**: login com e-mail (reCAPTCHA) e Google, sessões por aparelho, alerta de acesso novo, recuperação de senha, perfil com preferências visuais.
- **Pedidos**: orçamento do cliente em etapas, cupons, pedido da T3 Solution com protocolo e e-mail, tempo de reprodução dos painéis.
- **CRM**: fila de leads com claim atômico, funil (contato → negociação → proposta → pós-venda), linhas T3 OOH e T3 Solution, propostas em PDF, clientes do site no seletor.
- **Gestão**: relatórios (vendas, funil, previsão, ocupação), tráfego e origem dos leads, auditoria, busca rápida (Ctrl+K), usuários e caixas `@t3led.com.br` pela API da Hostinger.
- **Equipe**: reuniões com WebRTC e chat (tela estilo Discord), agenda, chat em tempo real.
- **Infra**: domínio `t3led.com.br`, API em `api.t3led.com.br`, e-mails de `nao-responda@t3led.com.br`, teste de carga com 1000 usuários, respostas de erro padronizadas em pt-BR. Desde 2026-11-19 API, Postgres 17 e Storage (Supabase *self-hosted* + imgproxy) numa VPS própria (projeto T3Led).

### App desktop (AppT3)
- **T3 Gestor** 1.1 → 1.3: login pelo site, sessão criptografada, CRM em quadro, catálogo, usuários, auditoria, chat, agenda, reuniões, relatórios em Excel/PDF (serviço Python embutido), bandeja do Windows, aba de e-mails.
- **T3 Launcher**: estilo Steam/Riot, atualização sozinho em segundo plano, download com senha pelo site.
- Auditoria de telas (sem texto cortado nem barra de rolagem em 1100×700, 1366×728 e 1920×1040).

### Backend novo (BackendJS)
- 74 rotas migradas para NestJS em JavaScript, serviço de eventos em Rust, 236 testes unitários + e2e.

## O que falta

| Prioridade | Item | Repositório |
| --- | --- | --- |
| Alta | Paridade com o Backend: **reuniões** (rotas e sinalização WebRTC) e **download do Launcher com senha / auto-atualização** ainda não existem no BackendJS | BackendJS |
| Alta | Publicar o BackendJS na VPS (containers no T3Led no lugar do `t3led-api`) e virar o site e o app para a API nova | BackendJS, Frontend, AppT3 |
| Média | Desligar de vez o Render (suspenso) e o Supabase cloud (intacto para rollback), só com OK do usuário | infra |
| Baixa | Remover o `keepalive.yml` (servia para o Render não dormir; a VPS não dorme) | Backend |
| Média | Testes automatizados no Backend TS e no Frontend (hoje o CI só faz typecheck, lint e build) | Backend, Frontend |
| Média | Release do app pelo CI (hoje o `.msi` é gerado no PC com WiX e publicado à mão) | AppT3 |
| Média | Mesclar os PRs do Dependabot pendentes (Backend 12, Frontend 8, BackendJS 3), incluindo `actions/checkout` e `setup-node` v7 | todos |
| Baixa | Proteger `docs.t3led.com.br` com senha (decisão pendente) e remover o `vercel.json` antigo | ApiDocs |
| Baixa | Desligar o `t3ooh.com` na Vercel depois da migração | Frontend |
| Baixa | Apagar branches antigas já mescladas (repositórios privados não apagavam a branch no merge) | todos |
| Baixa | Proteção da `main` nos privados exige GitHub Pro/Team (hoje só os públicos têm) | BackendJS, AppT3, ApiDocs, Ambiente |

## Pipeline

```mermaid
flowchart LR
    B[branch<br/>feat/ fix/ chore/] --> PR[Pull Request]
    PR --> CI{CI<br/>lint · testes · build}
    CI -- vermelho --> B
    CI -- verde --> M[Squash merge<br/>na main]
    M --> D[Deploy<br/>Frontend: Hostinger automático<br/>API: deploy-api.sh na VPS<br/>ApiDocs: zip]
    D --> P{Produção<br/>espera o deploy e<br/>confere as URLs}
    P -- falhou --> A[Aviso por e-mail<br/>do GitHub]
    M -. AppT3 .-> T[tag vX.Y.Z] --> R[Release .msi]
```

| Etapa | Onde | Quem faz |
| --- | --- | --- |
| CI | `.github/workflows/ci.yml` de cada repositório | GitHub Actions, em todo PR e push na `main` |
| Merge | GitHub, só *squash*, branch apagada | Responsável (ou automático com CI verde) |
| Deploy | Hostinger (Frontend pelo espelho GitLab, ApiDocs) · VPS T3Led (Backend) | Frontend automático ao mudar a `main`; ApiDocs por zip enquanto o deploy do GitHub não é ligado (ver README do ApiDocs); Backend à mão com `sh infra/t3led/deploy-api.sh <clone>` (migração do Prisma antes) |
| Produção | `.github/workflows/producao.yml` → [workflow reutilizável](.github/workflows/verificar-producao.yml) | GitHub Actions. No Backend espera o `/health` responder o commit novo (`RENDER_GIT_COMMIT`) |
| Keepalive | `Backend/.github/workflows/keepalive.yml` | A cada 10 min (herança do Render; dispensável na VPS) |
| Dependências | Dependabot (npm, Maven, pip, Docker, Actions) | Segunda-feira; Actions mensal |
| Issues | `atribuir-issues.yml` | Atribui ao responsável (`RESPONSAVEL_ISSUES`) |

## Padrão dos repositórios

| Item | Frontend | Backend | BackendJS | AppT3 | ApiDocs | Ambiente |
| --- | --- | --- | --- | --- | --- | --- |
| `.editorconfig` / `.gitattributes` comuns | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `CODEOWNERS` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Dependabot | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| CI com `concurrency` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Workflow `Produção` | ✓ | ✓ | — | — | ✓ | — |
| `atribuir-issues` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Só squash + apagar branch | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

Nomes de branch, commits e PRs: ver [CONTRIBUTING.md](CONTRIBUTING.md).
