# TC-014 - Listar tarefas de outro usuário

Objetivo

A listagem deve retornar apenas as tarefas pertencentes ao usuário autenticado, impedindo o acesso aos registros de outras contas.

Pré-condições

- API em execução.
- Dois usuários comuns cadastrados.
- Cada usuário possui pelo menos uma tarefa cadastrada.
- Token JWT válido do segundo usuário.

Passos

1. Acessar a documentação Swagger em `/docs`.
2. Autorizar as requisições com o token do segundo usuário.
3. Executar `GET /tasks/`.
4. Conferir se a resposta contém apenas as tarefas pertencentes ao usuário autenticado.

Resultado esperado

A API deve retornar HTTP 200 (OK), contendo as tarefas do usuário autenticado, sem disponibilizar registros pertencentes ao outro usuário.