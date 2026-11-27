# TC-001 - Cadastro de usuário

Objetivo

Verificar se a API permite cadastrar um usuário com dados válidos.

Pré-condições

- API em execução.
- E-mail utilizado no teste ainda não cadastrado.

Passos

    1. Acessar a documentação Swagger em `/docs`.
    2. Localizar o endpoint `POST /auth/register`.
    3. Enviar uma requisição com um e-mail ainda não cadastrado e uma senha válida.

Resultado esperado

- Retorno HTTP 200 (OK).
- A resposta deve conter a mensagem `User registered successfully.` e o ID do usuário cadastrado.