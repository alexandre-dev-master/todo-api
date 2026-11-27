# TC-008 - Login com usuário inexistente

Objetivo:

O login deve ser recusado quando o e-mail informado não estiver cadastrado na base de dados.

Pré-condições:

- API em execução.
- E-mail utilizado no teste não cadastrado na base de dados.

Passos:

1. Acessar a documentação Swagger em `/docs`.
2. Localizar `POST /auth/login`.
3. Enviar uma requisição com um e-mail não cadastrado no campo `username` e uma senha qualquer no campo `password`.

Resultado esperado:

A API deve retornar HTTP 401 (Unauthorized), com a mensagem "Invalid credentials." e sem fornecer um token de autenticação (`access_token`).