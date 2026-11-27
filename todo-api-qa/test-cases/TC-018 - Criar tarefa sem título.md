# TC-018 - Criar tarefa sem título

Objetivo

A criação de tarefas deve ser rejeitada quando o campo obrigatório `title` não for informado.

Pré-condições

- API em execução.
- Usuário cadastrado.
- Token JWT válido.
- Usuário autenticado no Swagger.

Passos

1. Acessar a documentação Swagger em `/docs`.
2. Autorizar as requisições com o token do usuário.
3. Localizar `POST /tasks/`.
4. Enviar uma requisição sem o campo `title`, informando:
   - `description`: "Tarefa criada sem título durante os testes de QA".
   - `completed`: `false`.

Resultado esperado

A API deve retornar HTTP 422 (Unprocessable Entity), indicando que o campo obrigatório `title` não foi informado. A tarefa não deve ser criada.