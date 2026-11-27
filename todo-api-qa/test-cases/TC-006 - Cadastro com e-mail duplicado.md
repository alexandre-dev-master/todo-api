# TC-006 - Cadastro com e-mail duplicado

Objetivo

Verificar se a API impede o cadastro de um usuário utilizando um e-mail já registrado.

Pré-condições

- API em execução.
- E-mail utilizado no teste já cadastrado.

Passos

    1. Acessar a documentação Swagger em `/docs`.
    2. Localizar o endpoint `POST /auth/register`.
    3. Enviar uma requisição com o e-mail já cadastrado e uma senha válida.

Resultado esperado

- Retorno HTTP 400 (Bad Request).
- A resposta deve conter a mensagem `Email already registered`.