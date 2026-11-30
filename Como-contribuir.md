# Como contribuir

1. Cada tarefa tem uma **issue** no [quadro do projeto](https://github.com/users/dannnpereira/projects/1).
2. Crie uma branch a partir da `main` atualizada:

   | Prefixo | Uso |
   |---|---|
   | `feature/...` | Funcionalidade nova |
   | `fix/...` | Correção |
   | `docs/...` | Documentação |
   | `ci/...` | GitHub Actions e deploy |
   | `chore/...` | Limpeza e manutenção |

3. Commits no padrão `tipo(área): descrição`, por exemplo `feat(erp): aprovação em lote` ou `fix(site): CEP sem número`. Áreas usadas: `site`, `erp`, `api`, `deploy`.
4. Rode os testes antes de abrir o PR (ver [[Rodar localmente]]).
5. Abra o pull request para a `main` com `Closes #número` na descrição, para a issue fechar sozinha no merge.
6. Espere os três checks da Action **Testes** ficarem verdes (ver [[CI CD]]).
7. Se o PR ficar com conflito (normalmente no `README.md`), atualize a branch com a `main` e resolva antes do merge.

## Boas práticas do projeto

- Rotas novas do ERP ficam debaixo de `/api/erp/` para já nascerem protegidas.
- Mudanças no banco vão no `schema.sql` de forma que rode de novo sem apagar dados (`CREATE TABLE IF NOT EXISTS`, `ALTER ... IF NOT EXISTS`).
- Nada de segredos no git: `.env` e `local.properties` ficam fora.
- Ao mudar uma tela, atualize o print correspondente em `docs/prints/`.
