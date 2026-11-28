# TC-004 - Acesso à rota administrativa sem autenticação

Objetivo

Verificar se a API bloqueia o acesso à rota administrativa quando a requisição é feita sem autenticação.

Pré-condições

- API em execução.
- Nenhum token JWT autorizado no Swagger.

Passos

    1. Acessar a documentação Swagger em `/docs`, sem autenticação.
    2. Enviar uma requisição `GET` para `/auth/admin-only`.

Resultado esperado

A API deve retornar HTTP 401 (Unauthorized), impedindo o acesso à rota administrativa.