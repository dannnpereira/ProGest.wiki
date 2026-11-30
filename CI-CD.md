# CI/CD (GitHub Actions)

Workflows em [`.github/workflows/`](https://github.com/dannnpereira/ProGest/tree/main/.github/workflows). Acompanhe em [Actions](https://github.com/dannnpereira/ProGest/actions).

## Testes (`testes.yml`)

Roda em **cada pull request**, em **cada push na `main`** e manualmente (*Run workflow*).

| Job | Pasta | O que faz |
|---|---|---|
| API (Spring Boot) | `backend/Backend_api` | Java 21 (Temurin) com cache do Maven, `./mvnw -B test` |
| Site do cliente | `progest` | Node 24, `npm ci`, `ng test --watch=false` e `ng build` |
| Painel ProGest (ERP) | `erp` | Node 24, `npm ci`, `ng test --watch=false` e `ng build` |

- Os testes do front rodam no Node com **jsdom** (sem navegador).
- `concurrency` por branch com `cancel-in-progress`: um push novo cancela a execução anterior da mesma branch. Por isso aparecem execuções **canceladas** na `main` quando dois merges acontecem em sequência; isso é esperado, a execução mais nova é a que vale.
- A `main` não tem proteção de branch: os checks não bloqueiam o merge. Combine na equipe só fazer merge com os três verdes (ou ative em *Settings › Branches* uma regra exigindo os três jobs).

## Publicar imagens no Docker Hub (`publish-dockerhub.yml`)

Roda a cada **push na `main`** e manualmente. Gera e publica as imagens que a EC2 baixa:

| Imagem | Conteúdo |
|---|---|
| `<conta>/progest-frontend` | Nginx com o site (`/`), o ERP (`/erp/`) e o proxy da API ([`deploy/web.Dockerfile`](https://github.com/dannnpereira/ProGest/blob/main/deploy/web.Dockerfile)) |
| `<conta>/progest-api` | API Spring Boot ([`backend/Backend_api/Dockerfile`](https://github.com/dannnpereira/ProGest/blob/main/backend/Backend_api/Dockerfile)) |

Tags: `latest`, `v<número da execução>` (para voltar atrás com `VERSAO` no `.env`) e o SHA do commit.

### Secrets necessários

Em *Settings › Secrets and variables › Actions*:

| Secret | Valor |
|---|---|
| `DOCKERHUB_USERNAME` | Conta do Docker Hub do ProGest |
| `DOCKERHUB_TOKEN` | Access Token com permissão Read & Write (nunca a senha da conta) |

**Sem os secrets**, a execução do merge fica verde, mas **pula a publicação** com um aviso (`::warning::`). No *Run workflow* manual ela falha, porque quem clicou queria publicar. Enquanto os secrets não existirem, a EC2 precisa usar `DOCKERHUB_USUARIO=local` e gerar as imagens localmente.
