# TC-011 - Atualizar tarefa

Objetivo

A atualização deve permitir modificar os dados de uma tarefa pertencente ao usuário autenticado.

Pré-condições

- API em execução.
- Usuário cadastrado.
- Token JWT válido.
- Existência de uma tarefa pertencente ao usuário autenticado.

Passos

1. Acessar a documentação Swagger em `/docs`.
2. Autorizar as requisições com o token do usuário.
3. Localizar `PUT /tasks/{task_id}`.
4. Informar o ID de uma tarefa pertencente ao usuário autenticado.
5. Enviar uma requisição com novos valores para `title`, `description` e `completed`.

Resultado esperado

A API deve retornar HTTP 200 (OK), com `success: true` e uma mensagem de confirmação. Os dados retornados devem refletir os novos valores enviados, mantendo o identificador da tarefa e sua associação ao usuário autenticado.