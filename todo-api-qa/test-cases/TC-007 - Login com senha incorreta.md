# TC-007 - Login com senha incorreta

Objetivo:

A autenticação deve ser recusada quando um usuário cadastrado informa uma senha incorreta.

Pré-condições:

- API em execução.
- Usuário cadastrado.
- E-mail e senha correta do usuário conhecidos.

Passos:

    1. Acessar a documentação Swagger em `/docs`.
    2. Localizar `POST /auth/login`.
    3. Enviar uma requisição com o e-mail cadastrado no campo `username` e uma senha diferente da cadastrada no campo `password`.

Resultado esperado:

A API deve retornar HTTP 401 (Unauthorized), com a mensagem "Invalid credentials" e sem fornecer um token de autenticação (`access_token`).