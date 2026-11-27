# TC-009 - Criar tarefa com dados válidos

Objetivo

O cadastro de uma nova tarefa deve ser concluído quando o usuário está autenticado e envia dados válidos.

Pré-condições

- API em execução.
- Usuário cadastrado.
- Token JWT válido.
- Usuário autenticado no Swagger.

Passos

1. Acessar a documentação Swagger em `/docs`.
2. Autorizar as requisições com o token JWT do usuário.
3. Localizar `POST /tasks`.
4. Enviar uma requisição com os seguintes dados:
   - `title`: "Testar criação de tarefa"
   - `description`: "Tarefa criada durante os testes de QA"
   - `completed`: `false`

Resultado esperado

A API deve retornar HTTP 201 (Created), indicando sucesso (`success: true`) e os dados da tarefa criada. O identificador deve ser gerado pela API, os campos enviados devem ser preservados e `owner_id` deve corresponder ao usuário autenticado.