# TC-016 - Excluir tarefa de outro usuário

Objetivo

A API deve impedir que um usuário comum exclua tarefas pertencentes a outra conta.

Pré-condições

- API em execução.
- Dois usuários comuns cadastrados.
- Existirde uma tarefa pertencente ao primeiro usuário.
- Token JWT válido do segundo usuário.

Passos

1. Acessar a documentação Swagger em `/docs`.
2. Autorizar as requisições com o token do usuário que não é proprietário da tarefa.
3. Enviar uma requisição `DELETE /tasks/{task_id}` utilizando o ID da tarefa pertencente ao outro usuário.

Resultado esperado

A API deve negar a exclusão, retornando HTTP 403 (Forbidden). A tarefa deve permanecer disponível no banco de dados.