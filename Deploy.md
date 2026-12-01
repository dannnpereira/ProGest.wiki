# Deploy

## AWS EC2

| | Endereço |
|---|---|
| Site | http://3.131.112.22/ |
| ERP | http://3.131.112.22/erp/ |

- **Docker Compose** com dois containers: `progest-frontend` (Nginx com site, ERP e proxy da API) e `progest-api` (Spring Boot), com o H2 em volume.
- O endereço é um **Elastic IP**: não muda quando a instância reinicia.
- HTTP apenas (sem domínio, não há HTTPS).

As imagens podem vir prontas do **Docker Hub** (publicadas pela Action a cada merge na `main`) ou ser geradas na própria EC2 com `DOCKERHUB_USUARIO=local`.

Passo a passo completo (criar a EC2, SSH no Windows, subir, atualizar, backup, problemas de conexão e AWS Academy): [deploy/README.md](https://github.com/dannnpereira/ProGest/blob/main/deploy/README.md).

### Atualizar depois de um merge

```bash
cd ProGest && git pull
docker compose pull && docker compose up -d        # com Docker Hub
# ou
docker compose up -d --build                       # com DOCKERHUB_USUARIO=local (5 a 15 min)
docker image prune -f
```

Para voltar a uma versão anterior, use `VERSAO=v<número da execução>` no `.env`.

> **Nunca** rode `docker compose down -v`: o `-v` apaga o volume do banco.

### Backup

[`deploy/backup.sh`](https://github.com/dannnpereira/ProGest/blob/main/deploy/backup.sh) para a API por alguns segundos, copia o volume do H2 para `./backups` e mantém os 7 mais recentes. Para agendar todo dia às 3h: `0 3 * * * cd ~/ProGest && bash deploy/backup.sh` no `crontab -e`.

## Vercel + Render

| | Endereço |
|---|---|
| Site da Amaral Alambrados | https://progest-beryl.vercel.app |
| Painel ProGest (ERP) | https://pro-gest-rho.vercel.app |
| API (Render) | https://progest-backend-n2g6.onrender.com |

O Render gratuito desliga a API depois de um tempo sem uso; o primeiro acesso leva cerca de 30 segundos. Para conferir: [`/api/saude`](https://progest-backend-n2g6.onrender.com/api/saude) responde `{"status":"ok"}`.

- API no **Render** (Blueprint em [`render.yaml`](https://github.com/dannnpereira/ProGest/blob/main/render.yaml)): [deploy/RENDER.md](https://github.com/dannnpereira/ProGest/blob/main/deploy/RENDER.md)
- Site e ERP na **Vercel**, apontando para a API
- Banco **PostgreSQL no Supabase**: [deploy/SUPABASE.md](https://github.com/dannnpereira/ProGest/blob/main/deploy/SUPABASE.md)

> O Render gratuito bloqueia as portas de SMTP (25, 465, 587). Por isso o e-mail de nova senha sai pela API HTTPS da Brevo (`BREVO_API_KEY` e `MAIL_FROM`).

## Variáveis de ambiente

| Variável | Uso |
|---|---|
| `ADMIN_EMAIL`, `ADMIN_NOME`, `ADMIN_SENHA` | Administrador do ERP, criado ou atualizado a cada início |
| `FUNCIONARIO_EMAIL`, `FUNCIONARIO_NOME`, `FUNCIONARIO_SENHA` | Funcionário do ERP (opcional) |
| `DEMO_DADOS`, `DEMO_SENHA` | Dados fictícios para a apresentação (uma vez por banco) |
| `CORS_ORIGENS` | Endereços dos sites que podem chamar a API |
| `SITE_URL` | Endereço público do site, usado no link de nova senha |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` | SMTP do e-mail de nova senha (opcional) |
| `DB_URL`, `DB_USER`, `DB_PASSWORD` | Banco. Sem `DB_URL`, H2 em arquivo; com `jdbc:postgresql://…`, Postgres |
| `DOCKERHUB_USUARIO`, `VERSAO` | Imagens do Docker na EC2 (`local` = gerar na própria EC2) |

Modelo: [`.env.example`](https://github.com/dannnpereira/ProGest/blob/main/.env.example). Nunca faça commit do `.env`.
