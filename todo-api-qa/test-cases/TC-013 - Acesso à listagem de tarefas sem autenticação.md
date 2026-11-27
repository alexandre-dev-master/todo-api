# TC-013 - Acesso à listagem sem autenticação

 Objetivo

Verificar se a API bloqueia o acesso à listagem de tarefas quando a requisição é feita sem um token JWT válido.

Pré-condições

- API rodando localmente.
- Banco de dados com tarefas cadastradas.
- Swagger sem token Bearer autorizado.

Passos

1. Acessar `http://127.0.0.1:8000/docs`.
2. Garantir que não existe token autorizado no Swagger.
3. Executar o endpoint `GET /tasks/` sem autenticação.

Resultado esperado

- A API deve retornar HTTP 401 (Unauthorized).
- Nenhum dado de tarefa deve ser disponibilizado.