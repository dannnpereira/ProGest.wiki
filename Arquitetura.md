# Arquitetura

Três aplicações no mesmo repositório, todas falando com uma única API:

| Parte | Pasta | Tecnologia | Porta local |
|---|---|---|---|
| Site da Amaral (cliente) | [`progest/`](https://github.com/dannnpereira/ProGest/tree/main/progest) | Angular | 4200 |
| Painel ProGest (ERP) | [`erp/`](https://github.com/dannnpereira/ProGest/tree/main/erp) | Angular | 4201 |
| API | [`backend/Backend_api/`](https://github.com/dannnpereira/ProGest/tree/main/backend/Backend_api) | Java 21 + Spring Boot | 8081 |
| Banco | — | H2 em arquivo (local e EC2) ou PostgreSQL no Supabase | — |

Em desenvolvimento, o site e o ERP encaminham `/api` para `http://localhost:8081` pelo `proxy.conf.json`. Em produção (EC2), um **Nginx** serve o site em `/`, o ERP em `/erp/` e repassa `/api` para a API ([`deploy/nginx.conf`](https://github.com/dannnpereira/ProGest/blob/main/deploy/nginx.conf)).

```
                 ┌──────────── Nginx (porta 80) ────────────┐
Navegador ──────►│  /        → site (progest)               │
                 │  /erp/    → ERP (erp)                    │
                 │  /api/**  → API Spring Boot :8081 ───────┼──► H2 (volume) ou Postgres
                 └──────────────────────────────────────────┘
```

## API (Spring Boot)

Organização em camadas, em `com.progest.Backend_api`:

| Pacote | Papel |
|---|---|
| `controller` | Rotas REST (ver [[API]]) |
| `services` | Regras de negócio: orçamento, pedidos, workflow, financeiro, sessões, e-mail de nova senha |
| `repository` | Spring Data JPA |
| `model` | Entidades e enums (status do pedido, perfis, tipos de lançamento) |
| `dto` | Objetos de entrada e saída das rotas |
| `config` | CORS, interceptadores de autenticação, administrador inicial e dados de demonstração |

O schema vem de [`schema.sql`](https://github.com/dannnpereira/ProGest/blob/main/backend/Backend_api/src/main/resources/schema.sql), executado a cada início sem apagar dados (ver [[Banco de dados]]).

## Front-ends (Angular)

- **Site** (`progest/src/app`): `components/` (home com o configurador, login, cadastro, recuperar senha, rastreio do pedido, perfil) e `services/` (chamadas à API, ViaCEP, PDF).
- **ERP** (`erp/src/app`): `paginas/` (login, aprovação, produção, orçamento, produtos, financeiro, configurações), `layout/` (menu lateral) e `core/` (autenticação, guardas de rota por perfil, serviços).

## Documentos de apoio no repositório

- [Diagrama de casos de uso](https://github.com/dannnpereira/ProGest/blob/main/docs/diagrama-casos-de-uso.md)
- [Diagrama do banco de dados](https://github.com/dannnpereira/ProGest/blob/main/docs/diagrama-banco-de-dados.md)
- [Prototipação no Stitch](https://github.com/dannnpereira/ProGest/blob/main/docs/prototipacao-stitch.md)
- [Arquivos dos diagramas (PNG/SVG/Mermaid/PlantUML)](https://github.com/dannnpereira/ProGest/tree/main/docs/diagramas)
