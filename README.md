# T3OOH/.github

Arquivos padrão da organização **T3 OOH**. O GitHub os aplica automaticamente a todos os repositórios que não tiverem uma versão própria.

| Arquivo | Função |
| --- | --- |
| [`profile/README.md`](profile/README.md) | Página da organização em github.com/T3OOH |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Fluxo de branches, commits e Pull Requests |
| [`SECURITY.md`](SECURITY.md) | Como reportar vulnerabilidades |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | Modelo de descrição de PR |
| [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE) | Formulários de bug e melhoria |
| [`.github/workflows/verificar-producao.yml`](.github/workflows/verificar-producao.yml) | Workflow reutilizável que confere a produção depois do merge |

Documentos da organização (não são aplicados aos repositórios):

| Arquivo | Função |
| --- | --- |
| [`MAPA.md`](MAPA.md) | Arquitetura, repositórios, onde cada parte roda, pipeline e o que falta |
| [`CONTEXTO.md`](CONTEXTO.md) | Trabalho em andamento, pendências e regras para continuar em qualquer computador |
| [`CUSTOS.md`](CUSTOS.md) | Custos mensais da infraestrutura |
| [`ERROS-GESTOR.md`](ERROS-GESTOR.md) | Análise dos erros do registro da Gestão |

Arquitetura em uma linha: site React na Hostinger (`t3led.com.br`), API Express + Prisma com Postgres 17 e
Storage numa VPS própria (`api.t3led.com.br`), app desktop T3 Gestor pelas releases do AppT3 e documentação da
API em `docs.t3led.com.br`. Detalhes no [MAPA.md](MAPA.md).
