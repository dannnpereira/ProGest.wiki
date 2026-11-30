# API

API REST em Java 21 + Spring Boot, na porta **8081** (local). Em produção fica atrás do Nginx, em `/api`.

Coleção do Postman: pasta [`postman/`](https://github.com/dannnpereira/ProGest/tree/main/postman).

## Autenticação

Duas sessões separadas, ambas por token no cabeçalho `Authorization`:

| Quem | Login | Rotas protegidas | Interceptador |
|---|---|---|---|
| Cliente do site | `POST /api/auth/login` | `/api/conta/**` | `ClienteAuthInterceptor` |
| Equipe da fábrica | `POST /api/auth/erp/login` | `/api/erp/**` (e as rotas antigas) | `ErpAuthInterceptor` |

Sem token válido a resposta é `401` com `{"message":"Sessão expirada. Entre novamente."}`. Toda rota nova criada debaixo de `/api/erp/` já nasce protegida.

**Perfis do ERP:** `ADMIN` (tudo) e `FUNCIONARIO` (só Produção e Entregas). O administrador é criado ou atualizado a cada início a partir de `ADMIN_EMAIL` / `ADMIN_SENHA` (ou `progest.admin.*` no `local.properties`).

Senhas são guardadas com **BCrypt**.

## Rotas públicas

| Método | Rota | Uso |
|---|---|---|
| GET | `/api/saude` | Verificação de saúde (usada no deploy) |
| GET | `/api/catalogo` | Produtos ativos para o configurador |
| GET | `/api/catalogo/combinacoes` | Combinações arame × malha × tratamento com preço |
| POST | `/api/orcamento` | Calcula o orçamento (matéria-prima, acessórios, frete, desconto, parcelas) |
| POST | `/api/auth/cadastro` | Cadastro do cliente por CPF |
| POST | `/api/auth/disponibilidade` | Confere se CPF / e-mail já estão em uso |
| POST | `/api/auth/login` | Login do cliente |
| POST | `/api/auth/sair` | Encerra a sessão do cliente |
| POST | `/api/auth/esqueci-senha` | Envia o link de nova senha por e-mail |
| POST | `/api/auth/redefinir-senha/validar` | Confere se o link ainda vale |
| POST | `/api/auth/redefinir-senha` | Grava a senha nova (link de uso único) |

## Área do cliente (`/api/conta`)

| Método | Rota | Uso |
|---|---|---|
| GET | `/api/conta` | Perfil do cliente logado |
| GET | `/api/conta/pedidos` | Pedidos do cliente e etapas |
| POST | `/api/conta/pedidos` | Faz um pedido |

## ERP (`/api/erp`)

| Método | Rota | Uso |
|---|---|---|
| POST | `/api/auth/erp/login` | Login da equipe |
| GET / DELETE | `/api/erp/sessao` | Sessão atual / sair |
| GET | `/api/erp/pedidos` | Pedidos para aprovação |
| POST | `/api/erp/pedidos/aprovar` | Aprova em lote |
| POST | `/api/erp/pedidos/{id}/recusar` | Recusa com motivo |
| POST | `/api/erp/pedidos/{id}/voltar-para-fila` | Desfaz aprovação ou recusa |
| GET | `/api/erp/producao/pedidos` | Quadro de produção |
| POST | `/api/erp/producao/pedidos/{id}/avancar` | Próxima etapa |
| POST | `/api/erp/producao/pedidos/{id}/voltar` | Etapa anterior |
| POST / DELETE | `/api/erp/pedidos/{id}/pagamento` | Registra / desfaz o pagamento |
| POST | `/api/erp/clientes/busca` | Busca cliente por CPF |
| POST | `/api/erp/clientes` | Cadastra cliente pelo ERP |
| POST | `/api/erp/clientes/{id}/link-senha` | Gera link de nova senha para o cliente |
| GET / POST | `/api/erp/produtos` | Lista / cria produto |
| PUT / DELETE | `/api/erp/produtos/{id}` | Edita / exclui (lógica) |
| GET / POST | `/api/erp/precos` | Tabela de preços por combinação |
| PUT / DELETE | `/api/erp/precos/{id}` | Edita / exclui preço |
| GET / PUT | `/api/erp/regras-orcamento` | Desconto à vista e parcelas máximas |
| GET / POST | `/api/erp/financeiro/lancamentos` | Compras, saídas e entradas |
| PUT / DELETE | `/api/erp/financeiro/lancamentos/{id}` | Edita / exclui lançamento |

## Rotas antigas

`/api/clientes`, `/api/pedidos`, `/api/financeiro/*` e `/api/workflow/*` são anteriores ao ERP atual. Nenhuma tela as usa; continuam no código, mas só respondem ao administrador logado no ERP.
