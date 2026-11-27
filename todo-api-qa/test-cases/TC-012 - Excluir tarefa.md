# TC-012 - Excluir tarefa

Objetivo

A exclusão deve remover uma tarefa pertencente ao usuário autenticado.

Pré-condições

- API em execução.
- Usuário cadastrado.
- Token JWT válido.
- Existência de uma tarefa criada exclusivamente para este teste e pertencente ao usuário autenticado.
- ID da tarefa disponível.

Passos

1. Acessar a documentação Swagger em `/docs`.
2. Autorizar as requisições com o token do usuário.
3. Localizar `DELETE /tasks/{task_id}`.
4. Informar o ID da tarefa preparada para o teste e executar a requisição.
5. Consultar `GET /tasks/` para confirmar que a tarefa excluída não aparece mais na listagem.

Resultado esperado

A API deve retornar HTTP 200 (OK), com `success: true` e `data: null`. A tarefa excluída não deve aparecer na listagem após a operação.