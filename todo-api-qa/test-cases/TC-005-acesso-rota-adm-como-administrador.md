# TC-005 - Acesso à rota administrativa como administrador

Objetivo

Verificar se um usuário com perfil administrativo consegue acessar a rota restrita a administradores.

Pré-condições

- API em execução.
- Usuário com perfil `admin` cadastrado.
- Token de autenticação válido do usuário.

Passos

    1. Realizar login com as credenciais do usuário administrador.
    2. Autorizar as requisições no Swagger utilizando o token recebido.
    3. Enviar uma requisição `GET` para `/auth/admin-only`.

Resultado esperado

A API deve permitir o acesso e retornar HTTP 200 (OK), com uma mensagem confirmando o acesso administrativo.