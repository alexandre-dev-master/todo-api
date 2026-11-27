# TC-022 - Atualizar tarefa inexistente

Objetivo

A API deve rejeitar tentativas de atualização de tarefas que não existem na base de dados.

Pré-condições

- API em execução.
- Usuário cadastrado.
- Token JWT válido.
- ID utilizado no teste não cadastrado na base de dados.

Passos

1. Acessar a documentação Swagger em `/docs`.
2. Autorizar as requisições com o token do usuário.
3. Localizar `PUT /tasks/{task_id}`.
4. Informar o ID de uma tarefa inexistente.
5. Enviar uma requisição com novos valores para `title`, `description` e `completed`.

Resultado esperado

A API deve retornar HTTP 404 (Not Found), com a mensagem "Task not found.".