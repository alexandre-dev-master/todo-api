# TC-010 - Listar tarefas

Objetivo

A listagem deve retornar as tarefas do usuário autenticado, sem incluir registros de outros usuários.

Pré-condições

- API em execução.
- Usuário cadastrado.
- Token de autenticação válido.
- Pelo menos uma tarefa cadastrada para o usuário.

Passos

1. Acessar a documentação Swagger em `/docs`.
2. Autorizar as requisições com o token do usuário.
3. Localizar `GET /tasks/`.
4. Executar o endpoint mantendo os parâmetros nos valores padrão.

Resultado esperado

A API deve retornar HTTP 200 (OK), com `success: true` e uma lista de tarefas em `data`. Cada registro deve conter `id`, `title`, `description`, `completed` e `owner_id`, incluindo a tarefa criada no TC-009.