# TC-021 - Listagem com ordenação inválida

Objetivo

A API deve rejeitar consultas que utilizem um valor de ordenação diferente dos formatos permitidos.

Pré-condições

- API em execução.
- Usuário cadastrado.
- Token JWT válido.

Passos

1. Abrir o terminal.
2. Obter um token JWT válido para autenticação.
3. Executar uma requisição `GET /tasks/` utilizando `curl`, com o parâmetro `order=invalid` e o token no header `Authorization`.

Comando:

    read -rsp "Cole o access_token: " TOKEN
    echo

    curl -i -G "http://127.0.0.1:8000/tasks/" \
    -H "Authorization: Bearer $TOKEN" \
    --data-urlencode "order=invalid"

    unset TOKEN


Resultado esperado

A API deve retornar HTTP 422 (Unprocessable Entity), indicando erro de validação no parâmetro `order`, que aceita somente os valores `asc` e `desc`.