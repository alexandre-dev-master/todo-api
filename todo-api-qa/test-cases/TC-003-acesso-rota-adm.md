# TC-003 - Acesso à rota administrativa por usuário comum

Objetivo

Verificar se um usuário comum consegue acessar uma rota restrita a administradores.

Pré-condições

- API em execução.
- Usuário comum cadastrado.
- Token JWT válido para o usuário.

Passos

    1. Realizar login com uma conta de usuário comum.
    2. Utilizar o token JWT para autorizar as requisições no Swagger.
    3. Enviar uma requisição `GET` para `/auth/admin-only`.

Resultado esperado

A API deve negar o acesso e retornar HTTP 403 (Forbidden).  