# TC-017 - Cadastro com e-mail inválido

Objetivo

O cadastro deve ser rejeitado quando o e-mail informado não apresentar um formato válido.

Pré-condições

- API em execução.

Passos

1. Acessar a documentação Swagger em `/docs`.
2. Localizar `POST /auth/register`.
3. Enviar uma requisição com os seguintes dados:
   - `email`: "email-invalido" (sem o caractere `@`).
   - `password`: "teste123".

Resultado esperado

A API deve retornar HTTP 422 (Unprocessable Entity), indicando erro de validação no campo `email`, sem realizar o cadastro.