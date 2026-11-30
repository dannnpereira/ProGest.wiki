# Banco de dados

O mesmo [`schema.sql`](https://github.com/dannnpereira/ProGest/blob/main/backend/Backend_api/src/main/resources/schema.sql) cria as tabelas no **H2** (local e EC2) e no **PostgreSQL/Supabase**, a cada início da API, sem apagar dados.

- Sem `DB_URL`: H2 em arquivo.
- Com `DB_URL=jdbc:postgresql://…`: PostgreSQL (ver [Banco no Supabase](https://github.com/dannnpereira/ProGest/blob/main/deploy/SUPABASE.md)).

![Diagrama do banco](https://raw.githubusercontent.com/dannnpereira/ProGest/main/docs/diagramas/banco-de-dados.png)

## Tabelas em uso

| Módulo | Tabelas | Para que serve |
|---|---|---|
| Clientes e acesso | `clientes`, `usuarios_erp` | Contas do site (por CPF) e usuários do painel (`ADMIN` / `FUNCIONARIO`) |
| Catálogo e preços | `produtos`, `precos_tela`, `regras_orcamento` | Opções do configurador, preço por combinação e regras de desconto/parcelas |
| Pedidos | `pedidos_cliente` | Valores, entrega, workflow (aprovação → produção → entrega) e pagamento |
| Financeiro | `lancamentos_financeiros` (+ pagamento em `pedidos_cliente`) | Compras de material, saídas e vendas diretas |
| Senha | `redefinicoes_senha` | Links de uso único do "Esqueceu a senha?" |
| Controle | `migracoes` | Marca cargas de dados que só podem rodar uma vez |

## Pontos importantes

- **Produtos por chave:** `precos_tela` e `pedidos_cliente` guardam a chave do produto (`FIO_12`, `MALHA_2`, `PVC`...). O pedido também guarda o **nome no momento do pedido** (`arame_nome`, `malha_nome`...), para não mudar se o produto for renomeado.
- **Exclusão lógica:** produtos e preços têm `excluido`; nada some do histórico.
- **Cliente sem conta:** `clientes.senha_hash` nulo = cliente cadastrado pelo ERP que ainda não criou senha no site.
- **`regras_orcamento`** tem sempre uma linha (`id = 1`).

DER completo com todas as colunas e as tabelas antigas: [docs/diagrama-banco-de-dados.md](https://github.com/dannnpereira/ProGest/blob/main/docs/diagrama-banco-de-dados.md).
