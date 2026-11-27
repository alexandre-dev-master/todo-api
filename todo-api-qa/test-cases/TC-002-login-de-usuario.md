# TC-002 - Login de usuário

Objetivo

Verificar se é possível autenticar utilizando credenciais válidas.

Pré-condições

- API em execução.
- Usuário previamente cadastrado.

Passos

    1. Acessar a documentação Swagger em `/docs`.
    2. Localizar o endpoint `POST /auth/login`.
    3. Informar o e-mail no campo `username` e a senha correspondente.
    4. Executar a requisição.

Resultado esperado

- Retorno HTTP 200 (OK).
- A resposta deve conter o token de autenticação (`access_token`).