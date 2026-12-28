# Contexto para o Claude (continuar em qualquer computador)

> **Claude:** leia este arquivo inteiro antes de qualquer trabalho na T3 OOH / T3 LED e
> **atualize-o ao fim de cada tarefa** (seção "Em andamento" e "Histórico recente"), com
> commit e PR neste repositório. É assim que o trabalho continua do PC para o notebook e vice-versa.
> A memória do Claude fica só no computador onde ele roda; o que importa para continuar está aqui.

Atualizado em: 2026-12-28 (PC do Felipe).

## Em andamento

**Tag do Google Ads no site (2026-12-28).** O Google Ads dizia "tag não detectada" (AW-10979251055). Decisão do
usuário: fazer funcionar para a agência. Frontend #92 mesclado (f961254): `lib/tags.ts` carrega a tag do Google Ads
nas páginas públicas em modo restrito (Consent Mode negado, sem cookies) até a escolha; "Aceitar todos" libera; recusar
recarrega sem a tag. GTM continua só com o aceite e é onde ficam as conversões (generate_lead e whatsapp_click).
`allow_enhanced_conversions: false` de propósito: a conta está com coleta automática de e-mail ligada. Aviso de cookies
e Política de Privacidade atualizados (base: legítimo interesse; a T3 deve validar).
Publicado na VPS em 2026-12-28 e conferido no ar. Falta o usuário repetir o teste no Google Ads.

**Domínio t3led.com (2026-12-15).** Comprado pelo usuário na Hostinger. DNS: A @ → 200.141.21.97 (VPS), www é
CNAME para t3led.com. No Caddy da VPS (`/opt/fbrdev/edge/sites/t3led.caddy`, backup em
/root/t3led.caddy.bak-20261215) t3led.com e www.t3led.com fazem 301 para https://t3led.com.br{uri}. Mudança no
branch infra/t3led-site-na-vps (FBR.Dev/Backend PR #1, ainda aberto), commit 0cdd337.
**t3solution.com.br (2026-12-19).** Mesmo esquema: A @ → 200.141.21.97 na Hostinger; no Caddy a raiz vai para
https://t3led.com.br/solution e os outros caminhos para t3led.com.br{uri} (commit 71103a7, backup
/root/t3led.caddy.bak-20261219). Domínio registrado no dia: esperando o Registro.br publicar na zona .br;
depois disso o Caddy emite o HTTPS sozinho. Conferir com `curl -sI https://t3solution.com.br`.
(Publicado e com HTTPS no mesmo dia.)
**Google Workspace no t3led.com (2026-12-19).** E-mail joao@t3led.com. DNS na Hostinger: TXT de verificação do
Google, MX 1 smtp.google.com, SPF `v=spf1 include:_spf.google.com ~all`, DMARC `p=none` (saíram os bloqueios de
e-mail da Hostinger). Falta: DKIM (a chave sai no Admin do Google, em Gmail → Autenticar e-mail).
Mesmo MX, SPF e DMARC `p=none` também em **t3led.com.br** e **t3solution.com.br** (nenhum recebia e-mail; o
Resend do site usa o subdomínio send.t3led.com.br e não foi tocado). Falta: os códigos de verificação do Google
para t3led.com.br e t3solution.com.br (adicionar como domínios no Admin) e o DKIM de cada domínio.

**Ajustes da T3 na página T3 Solution (2026-12-10).** PDF "Alterações site T3 LED Solution" (11 pedidos),
Frontend #88 mesclado (commit 4e3d6b7), publicado na VPS em 2026-12-10 (deploy-web.sh site).
Feito: logo reabre a escolha OOH x Solution; menu próprio na /solution; balão e botões
da Solution abrem o WhatsApp do comercial (IA só na OOH); textos novos das aplicações (Renda extra); seções
Solução completa, Tecnologia e Dúvidas (FAQ); "Quero um projeto como este" nas fotos do portfólio; ícone do
WhatsApp no rodapé; chamada "Quer um painel de LED?"; formulário de orçamento removido da página.
Falta da T3: fotos de cada aplicação (preencher `SPACES[].image` em pages/Solution.tsx, arquivos em
public/solution/aplicacoes/) e o datasheet dos painéis para a seção Tecnologia. Fotos de projetos entram
pela Gestão (portfólio da Solution); hoje só 1 foto cadastrada.

**Página Leads em planilha (2026-12-09).** `/dashboard/leads` (Gestão) e `/marketing/leads` (agência): toda
interação do site — com contato (formulário, IA T3 = kind CHAT, orçamentos, pedidos, cadastros) e cliques anônimos
no WhatsApp, telefone e e-mail (`analytics_events` phone_click/email_click novos) — com busca, filtros e CSV (Excel).
Rota `GET /analytics/leads` (ADMIN/MANAGER/MARKETING). **Mudança de regra**: por decisão do usuário em 2026-12-09 o
cargo MARKETING vê a planilha COM dados de contato (antes não via dado pessoal). Pendente com o usuário: contrato de
operador (LGPD) com a agência e citar a agência na Política de Privacidade. Backend #66/#67, BackendJS #36/#37,
Frontend #86/#87, ApiDocs #19/#20; API na VPS no commit 0621283, site e docs publicados com `deploy-web.sh`. GTM da agência (GTM-KF4626NZ) gravado e testado: generate_lead e whatsapp_click chegam ao dataLayer.
Lead de teste "TESTE GTM (apagar)" ficou no banco. O formulário de contato não vira negócio no CRM nem avisa
ninguém (só abre o WhatsApp do atendente) — melhoria possível.

Entrega anterior: **Site fora do ar → servido pela VPS (2026-12-07).** A Hostinger cancelou o plano de hospedagem (t3led.com.br,
docs, fbrdev.com.br) por um pedido de reembolso da fatura H_56381430. Site e docs agora rodam na VPS 200.141.21.97:
contêiner estático `t3led-web` (caddy, 127.0.0.1:8012, `/opt/t3led/web`, regras do antigo .htaccess no Caddyfile)
atrás do Caddy de borda (`/opt/fbrdev/edge/sites/t3led.caddy`). Publicar: `sh deploy-web.sh site|docs <pasta>`
(FBR-Dev-Technology/Backend `infra/t3led/web`, PR #1 aberto, não mesclado). DNS no hPanel: A `@` e A `docs` →
200.141.21.97, AAAA da Hostinger removido; e-mail/TXT intactos. **Falta**: deploy automático pelo GitHub Actions
(Frontend e ApiDocs → SSH na VPS; os espelhos GitLab para Hostinger perderam sentido) e decidir fbrdev.com.br.

Entrega anterior: **Agência de tráfego: cargo MARKETING + tracking do site (2026-12-03).** Tudo em produção: Frontend #83, Backend #62
(API na VPS no commit e1b8024, `/analytics/tags` responde `{"gtmId":null}`), BackendJS #34, docs no ApiDocs #16.
Migração `MARKETING` aplicada no T3Led à mão (o `_prisma_migrations` não registra as migrações desde 06/11, igual às
anteriores). **Falta só o usuário**: criar o contêiner do GTM na conta da T3 e colar o ID em Gestão › Marketing e tags
(GTM); até lá o site não carrega GTM nenhum. Detalhes em "Histórico recente".

Entrega anterior (2026-12-03): docs.t3led.com.br funcionando de verdade. Botão Testar em cada
rota (chama a API de produção), exemplos em cURL/JS/Python/PHP/C#/Java/Go/Ruby/JSON e exportação (OpenAPI 3.1,
Postman, JSON, Markdown em `/exports/`). ApiDocs #16, Backend #60 + BackendJS #32 (CORS aceita docs.t3led.com.br),
API na VPS no commit f1d9341. Deploy automático ligado: espelho no GitLab `fbr-dev-group/ApiDocs` (ApiDocs #18),
como o Frontend; cada merge na main publica sozinho.

## Pendências e perguntas abertas

- **Deploy do Frontend pela Hostinger**: a conexão com o GitHub é uma só para a conta inteira. O app da Hostinger
  precisa ter acesso à organização T3OOH (github.com/settings/installations > Hostinger). Nunca usar "Trocar GitHub
  conta" no hPanel: substitui a conexão e para as implantações dos outros sites.
- **Desligar Render e Supabase cloud**: o serviço `t3-led-ooh-plataforma` está **suspenso** (não apagado) e o projeto
  Supabase `obpzodeqatopkhatqwmk` está intacto, para rollback. Só apagar com OK do usuário, depois de alguns dias estável.

- **IA T3 sem a chave**: o balão está no ar só com respostas prontas e encaminhamento. Para a IA responder perguntas
  livres, o usuário cria uma chave em console.anthropic.com e põe `ANTHROPIC_API_KEY` em `/opt/t3led/api.env` na VPS.
  `SUPORTE_TECNICO_EMAIL` (mesmo arquivo) define para onde vão os pedidos técnicos (hoje vão para os ADMIN).
  A chamada real ao Claude ainda não foi testada (nenhuma chave disponível no PC).
- **Custos** (`CUSTOS.md`): ~R$ 170-200/mês hoje. Falta confirmar o plano da Hostinger, o nº de caixas de e-mail
  e o plano do Resend. Hospedagem vence 2026-12-05 e o teste do e-mail acaba ~04/12. Render e Supabase saem da conta
  depois de desligados (API, banco e Storage agora na VPS).
- **Webmail com a identidade T3 LED**: a Hostinger não deixa personalizar. Opções oferecidas ao usuário:
  (a) webmail próprio em webmail.t3led.com.br (Roundcube/SnappyMail) ou (b) aba de e-mails no T3 Gestor. Sem resposta.
- `RESEND_FROM` não está definido em produção: vale o remetente padrão "T3 LED".
- **Agência de tráfego (cargo MARKETING)**: contas da agência = cadastro normal no site + gestão muda o cargo para
  Marketing em Usuários (migração já aplicada). Contêiner do Google Tag Manager deve ser da conta da T3 (agência com
  acesso de Publicação). O T3 Gestor não conhece o cargo: não deixa entrar (certo), mas a lista de usuários do app
  mostra "MARKETING" sem rótulo (`RolePolicy.java`), ajustar na próxima versão do app.
- T3 Gestor (AppT3): tela Indicadores e SLA e menu em grupos estão na `main`, mas só chegam aos usuários
  numa nova versão do app (última publicada: v1.3.0). A tela nova ainda não passou pela auditoria visual.
- Frontend: o `main` foi reescrito em 2026-11-06 (mesmo conteúdo, outros SHAs). Sempre criar branch do
  `origin/main` recém-buscado; em conflito estranho, compare os tips e use cherry-pick numa branch nova.

## Repositórios (organização github.com/T3OOH)

| Pasta local (`t3ooh/…`) | Repositório | O que é | Produção |
| --- | --- | --- | --- |
| `backend` | Backend | API em TypeScript + Express + Prisma | VPS (T3Led) → **api.t3led.com.br** |
| `backend-js` | BackendJS | Mesma API em NestJS (JS) + Rust; espelho do Backend | ainda não publicado |
| `frontend` | Frontend | Site React + Vite (site, Gestão, CRM) | Hostinger → **t3led.com.br** |
| `desktop` | AppT3 | T3 Gestor (JavaFX) + T3 Launcher + `relatorios` (Python) | GitHub Releases (.msi) |
| `api-docs` | ApiDocs | Documentação da API (estático) | Hostinger → docs.t3led.com.br |
| `ambiente` | Ambiente | Docker do ambiente local (`scripts/preparar.ps1`) | — |
| `.github` | .github | MAPA.md, este CONTEXTO.md, workflow reutilizável | — |

Produção (desde 2026-11-19): VPS 200.141.21.97, projeto **T3Led** em `/opt/t3led` (Postgres + Storage do Supabase
self-hosted + a API), versionado em FBR-Dev-Technology/Backend `infra/t3led` (roteiro em `infra/t3led/migracao/README.md`).
`api.t3led.com.br` serve a API e o Storage (`/storage/v1`); segredos da API em `/opt/t3led/api.env`.
Banco pelo painel painel.fbrdev.com.br (Banco de dados > T3Led). Local: Docker em 127.0.0.1:5433 (t3/t3dev, banco t3ooh).
Mapa completo do que existe: [MAPA.md](MAPA.md).

## Regras combinadas com o usuário (valem sempre)

- Responder sempre em **português do Brasil**.
- **Merge automático autorizado**: PRs que o Claude abrir na T3OOH podem ser mesclados (squash) com CI verde,
  apagando a branch. Merge na `main` do Frontend/ApiDocs **publica em produção** (Hostinger; workflow `Produção` confere).
  **Backend não publica sozinho desde a migração**: depois do merge, rodar `sh infra/t3led/deploy-api.sh <clone do Backend>`
  (repo FBR-Dev-Technology/Backend); o workflow `Produção` do Backend confere o commit em `/health`.
- **Nunca force push.** Nunca contornar bloqueio do modo automático: explicar e pedir.
- Nunca digitar senhas, criar contas ou resolver CAPTCHA pelo usuário; nunca registrar tokens/senhas
  (`HOSTINGER_API_TOKEN` e demais só em `/opt/t3led/api.env` na VPS).
- `backend/.env` e `backend-js/.env` do PC ainda apontam para o Supabase cloud (antigo, sem uso em produção desde
  2026-11-19): não criar dados com eles. Testar no banco local (Docker) ou no `demo/AuditoriaTelas` do AppT3.
- **Migração do Prisma**: o deploy não roda migração. Aplicar no T3Led (Postgres sem porta pública: pelo container
  `t3led-api` na VPS ou pelo SQL do painel) **antes** de publicar o código que usa a coluna nova.- Rota nova na API: mudar **Backend e BackendJS** (código igual) e `api-docs/assets/endpoints.js`.
- Rota nova no React: incluir em `frontend/public/.htaccess`, senão vira 404 em produção.
- Telas do T3 Gestor: **sem texto cortado e sem barra de rolagem** (listas em páginas, telas longas em abas).
- Velocidade: home 100 no Lighthouse de celular. Não puxar libs pesadas para a home (TensorFlow só por import dinâmico).
- Cidade/UF sempre pela lista do IBGE (`CidadeInput` no site, `CampoCidade` no app, `padronizarLocal` na API).
- Schema de **edição** nunca herda `.default()` do cadastro (o `images: .default([])` já apagou as fotos dos 12
  painéis; restaurado do `https://t3led.com.br/panels.json`, que é a cópia de segurança dos painéis).
- Commits e PRs em português. Commit termina com `Co-Authored-By: Claude …`; PR termina com
  "🤖 Generated with [Claude Code](https://claude.com/claude-code)".

## Ferramentas e particularidades do PC

- Antivírus inspeciona HTTPS: `git -c http.sslBackend=schannel …`, `curl --ssl-no-revoke`,
  `NODE_EXTRA_CA_CERTS=<ambiente>/certificados/ca-extra.pem` para o npm.
- Node 24 no PC; repositórios pedem Node 22. Rust em `D:\Rust`; Maven offline em `D:\Tools\m2repo`; JDK 26.
- Merge via `gh api -X PUT repos/T3OOH/<repo>/pulls/<n>/merge -f merge_method=squash`.

## Histórico recente (mais novo primeiro)

- 2026-12-09: GTM-KF4626NZ da agência ativo; página Leads (planilha + CSV) e rota GET /analytics/leads publicadas (API 8d77fcf).
- 2026-12-09: mapa sem tiles (403 do OpenStreetMap) por Referrer-Policy no-referrer no proxy; corrigido para strict-origin-when-cross-origin no t3led.caddy.
- 2026-12-07: hospedagem Hostinger cancelada (reembolso); site e docs migrados para a VPS (contêiner t3led-web + Caddy de borda), DNS apontado para 200.141.21.97. Infra em FBR-Dev-Technology/Backend PR #1.

- 2026-12-04 — **Teste de ponta a ponta do painel de Marketing**:
  - Ambiente: API descartável na VPS (mesma imagem e1b8024, Postgres vazio `t3teste-*`, já removido), com túnel
    para o site local.
  - Confirmado:
    - o ID salvo na tela Tags vai para a API e o site carrega `gtm.js?id=` com ele;
    - a equipe logada não carrega o GTM;
    - `generate_lead` chega sem dados pessoais;
    - o lead aparece para a gestão completo e para o MARKETING sem nome, e-mail ou empresa;
    - o MARKETING é barrado em /dashboard, /crm, /users e PUT tags;
    - IDs inválidos ou scripts são recusados;
    - o link UTM `ig` é atribuído a instagram.
  - Em produção, sem login: aviso novo, consent, eventos do funil e cliques de WhatsApp e e-mail.
  - Bug achado e corrigido (Frontend #84): as estatísticas próprias contavam a equipe logada e as páginas
    /marketing; agora ignoram ADMIN/MANAGER/COMERCIAL/MARKETING e /marketing e /reuniao.
  - Para repetir: gerar o SQL com `prisma migrate diff --from-empty --to-schema`, criar usuários e sessão com
    `startSession` dentro do contêiner (sem reCAPTCHA) e fazer o túnel `-L 3333:127.0.0.1:<porta>`.
- 2026-12-03 — **Deploy automático do docs.t3led.com.br**: a conexão GitHub da Hostinger é de outra organização,
  então o ApiDocs ganhou o mesmo espelho do Frontend. Projeto privado `fbr-dev-group/ApiDocs` criado no GitLab, chave
  de deploy com escrita lá e privada no environment `espelho-gitlab` do ApiDocs (só main), workflow Espelho GitLab
  (#18) e `hosting_deploy` com auto-deploy no espelho. Testado: o merge do #18 chegou ao servidor sozinho.
- 2026-12-03 — **Agência de tráfego pago: cargo MARKETING e tracking do site inteiro** (Frontend #83, Backend #62,
  BackendJS #34; docs no ApiDocs #16). Escolha do usuário: agência **sem código** (GTM + painel), IDs ainda não existem.
  - Site (`frontend/src/lib/tags.ts`): GTM só com "Aceitar todos" (Consent Mode v2), só em páginas públicas, em
    `requestIdleCallback`, nunca para equipe logada; ID vem de `GET /analytics/tags` (troca sem deploy). Login, cadastro,
    senhas, perfil, /dashboard, /crm, /marketing, /reuniao e /assinatura nunca rodam terceiros (recarrega sem o GTM;
    eventos ficam numa fila da aba). Eventos GA4 sem dados pessoais: virtual_page_view, generate_lead (lead_type,
    lead_id, value), sign_up, whatsapp/phone/email_click, view_item, add/remove_from_cart, begin_checkout, cta_click
    (`data-track`), outbound_click, file_download. Catálogo em `MARKETING_EVENTS`.
  - Aviso de cookies: essencial / Personalizar / Aceitar todos; valores `essential`, `stats`, `all` (`acknowledged` =
    "Entendi" antigo, vê o aviso novo uma vez). Revogar apaga `_ga`/`_fbp` e recarrega. Política de privacidade atualizada.
  - Painel `/marketing` (casca da Gestão): Tráfego e leads sem nome/e-mail/empresa (API zera para MARKETING), Links
    de campanha (UTM + modelos Meta/Google/TikTok/LinkedIn; `fb/ig/an/msg` normalizados), Tags e eventos (gestão
    salva o ID; agência só vê), Guia da agência. MARKETING não entra em /dashboard nem /crm.
  - API: enum `Role` + MARKETING, `MARKETING_ROLES`, `GET/PUT /analytics/tags` (`system_settings` chave `marketing.tags`).
  - Uma sessão paralela (ApiDocs #16) levou junto as mudanças de docs não commitadas desta tarefa: já estão no main.
- 2026-12-03 — **READMEs da organização com a arquitetura atual** (VPS T3Led no lugar de Render + Supabase cloud):
  perfil da organização, README e MAPA.md do `.github`, Backend (variáveis, rotas por área, banco, publicação pelo
  `deploy-api.sh`), BackendJS (paridade e destino na VPS) e Frontend (rotas, variáveis, espelho GitLab → Hostinger).
  ApiDocs ficou com o PR #16 (Testar/exportar), que já atualiza o README. AppT3 e Ambiente já estavam certos.
- 2026-12-03 — **docs.t3led.com.br**: estava no ar mas desatualizado (sem deploy desde 6/11) e só com exemplos
  estáticos. ApiDocs #16: botão Testar (token só na aba, confirmação antes de escrever), exemplos em 8 linguagens +
  JSON (`assets/snippets.js`), exportações geradas por `scripts/exportar.mjs` em `exports/` (CI confere), página
  "Testar, exemplos e exportar", textos Render → VPS. Backend #60 e BackendJS #32: CORS aceita
  `https://docs.t3led.com.br` (outras origens seguem bloqueadas); API publicada na VPS (f1d9341). Testado no ar:
  `/health` e `/localidades/municipios` pelo Testar (200). Exemplos de Java, C# e JS rodaram contra a API real;
  Go, PHP e Ruby não foram compilados (sem toolchain no PC). Rota nova: rodar `node scripts/exportar.mjs`.
- 2026-11-25 — **Erros do registro da Gestão** analisados em [ERROS-GESTOR.md](ERROS-GESTOR.md) (155 erros e
  157 avisos, 35 tipos). A maioria (pooler do Supabase, tabela `meetings`, avisos "Supavisor" que eram da API) acabou
  com a VPS. Corrigidos: Frontend #81 (ignora ruído do Instagram/`window.ethereum`; recarrega sozinho após deploy,
  uma vez por minuto e furando o cache) e Backend #59 (JSON inválido → 400, não 500). Lido pela tela Registros
  (`GET /audit`) com o login do usuário. API publicada pelo `deploy-api.sh` (commit 93cf320; JSON inválido em
  produção já responde 400).
- 2026-11-25 — **Revisão de segurança + LGPD** (sem achado crítico/alto). Backend #58: chat do CRM restrito à carteira
  do COMERCIAL (antes via clientes de outros vendedores), socket recusa sessão encerrada, `mediaUrl` só https, logout
  confere assinatura, login sem enumeração por tempo, `GET /profile/export` e `DELETE /profile` (anonimiza; usa
  `prismaSemAuditoria` para não guardar o "antes"), retenção diária (`services/retencao.service.ts`: eventos de
  segurança 1 ano, analytics sem IP e até 25 meses, IP de contatos 6 meses). Frontend #79: estatística só após
  "Entendi", "Preferências de cookies" no rodapé, `AvisoPrivacidade` nos formulários, aviso de IA no chat, política com
  CNPJ, terceiros, transferência internacional e prazos (revisão jurídica recomendada). Frontend #80 (publicado):
  painel sem foto ou com link quebrado mostra a logo da T3 em fundo preto ("Imagem ainda não adicionada").
  Ficaram de fora: refresh token em localStorage (ideal: cookie HttpOnly), CSP de scripts e HSTS no `.htaccess`,
  `/crm/site-clients` entrega CPF/CNPJ de todos os clientes ao COMERCIAL (regra de negócio), máscara de CPF/telefone
  no `audit_logs`, ROPA/RIPD/DPAs (jurídico). RLS conferido só no Supabase antigo; o Postgres da VPS não foi revisado.

- 2026-11-19 — **Migração Supabase cloud + Render → VPS (T3Led)**. Cópia conferida linha a linha (contagem + md5
  por tabela, estrutura, 72 objetos / 24,3 MB do Storage), recarga final na janela com o Render suspenso, 16 URLs de
  foto reescritas de `*.supabase.co` para `api.t3led.com.br/storage/v1`, DNS `api` trocado de CNAME (Render) para
  A 200.141.21.97. Miniaturas (`/render/image`) por imgproxy, iguais às do cloud. Frontend #76: `thumb()` aceita
  `api.t3led.com.br`. O deploy da Hostinger estava sem GitHub desde 2026-11-06; o usuário deu ao app da Hostinger
  acesso à T3OOH, o site foi reconectado a T3OOH/Frontend e republicado (miniaturas conferidas no /mapa).

- 2026-11-17 — **Levantamento de custos mensais** em `CUSTOS.md` (Supabase Pro verificado; Render, Vercel e GitHub
  grátis; Hostinger estimada). `/graphify` ficou incompleto: AST pronto em `graphify-out/`, faltam os 2 lotes de docs.

- 2026-11-06 — **Chat IA T3 corrigido** (Frontend #73): o "Fechar" não funcionava (atributo `hidden` perdia para a
  classe `flex`); o balão foi para dentro do `MainLayout` (abaixo do cabeçalho z 500, por causa do `isolate`), o
  Leaflet ganhou `z-0`, posição calculada em `posicaoBalao` (no /mapa acima do zoom e da faixa de cards) e o chat
  aberto não cobre cabeçalho nem "Tela cheia". Merge do main na branch `fix/login-cadastro-sem-rolagem` (PR #54, verde).
- 2026-11-06 — **IA T3** (balão de dúvidas no site todo, menos Gestão/CRM/login): 6 caixas de assunto (com "Outro"),
  respostas prontas com dados do banco, pergunta livre no Claude `claude-opus-5-5` (esforço baixo, JSON, cache do
  contexto, `fallbacks: "default"`), encaminhamento: comercial = lead sem dono na fila do CRM; gestão = contato +
  e-mail ADMIN/MANAGER; técnico = contato + e-mail `SUPORTE_TECNICO_EMAIL`. Rotas `/assistente` (Backend #56,
  BackendJS #26, Frontend #72, ApiDocs #14). Código igual em `backend/src/lib/assistente.ts` e `backend-js/src/lib/assistente.js`.
- 2026-11-06 — **Enquadrar capa**: na foto de capa (cadastro e edição) o usuário arrasta um retângulo; os cards com
  moldura mostram o recorte (`imageFocus[url].corte`, `estiloFoco(..., 'recorte')` com CSS `scale`/`translate`).
  **Correção**: `thumb()` usa `resize=contain` (o Supabase cortava as laterais: 1080x1280 virava tira 480x1280).
  Botão "Refazer foco automático" na lista de Painéis; rodado em produção: 11 automáticos recalculados, 27 manuais
  do usuário intactos, 38 fotos iguais (Backend #55, BackendJS #25, Frontend #71, ApiDocs #13).
- 2026-11-06 — **Caixa de contexto** (este arquivo) + `CLAUDE.md` na raiz instalado pelo `ambiente/scripts/preparar`.
- 2026-11-06 — **Link do Google Maps** no cadastro de painéis: `GET /localidades/google-maps` (gestão) segue o link
  curto do Compartilhar só em domínios do Google e prefere o marcador `!3d!4d` (Backend #54, BackendJS #24, Frontend #70).
- 2026-11-06 — **Pino do telão** na edição: `imageFocus[url].pino`, a IA procura o telão em volta (Frontend #69, Backend #53).
- 2026-11-06 — **Incidente**: "Focar fotos" apagou as fotos (edição parcial com `.default([])`); corrigido (Backend #52,
  BackendJS #22) e restaurado. Backup em `ambiente/restauracao-fotos` (só no PC).
- 2026-11-06 — **Indicadores e SLA** (KPIs, SLA de 7 processos, lead time, tempo por comercial; `crm_deal_events` por
  gatilho no banco), menu em grupos no site e no T3 Gestor, **foco automático das fotos** (TF.js COCO-SSD + detector
  de telão) e botão "Focar fotos" (Backend #51, BackendJS #21, Frontend #67, ApiDocs #10, AppT3 #26).
- 2026-11-06 — Cards do /mapa voltaram ao formato anterior (Frontend #65, #66).
- 2026-11-05/06 — Velocidade no celular (home 100, mapa ~91–98), SEO "t3led", Search Console/Bing, MCP público,
  vulnerabilidades da Hostinger, cidade/UF pelo IBGE, e-mails com a identidade T3 LED.
