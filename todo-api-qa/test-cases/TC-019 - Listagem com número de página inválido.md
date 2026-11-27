# TC-019 - Listagem com número de página inválido

Objetivo

A API deve rejeitar consultas com número de página menor que 1.

Pré-condições

- API em execução.
- Usuário cadastrado.
- Token JWT válido.

Passos

1. Abrir o terminal.
2. Obter um token JWT válido para autenticação.
3. Executar uma requisição `GET /tasks/` utilizando `curl`, com o parâmetro `page=0` e o token no header `Authorization`.

    Comando:

    read -rsp "Cole o access_token: " TOKEN
    echo

    curl -i -G "http://127.0.0.1:8000/tasks/" \
    -H "Authorization: Bearer $TOKEN" \
    --data-urlencode "page=0"

    unset TOKEN


Resultado esperado

A API deve retornar HTTP 422 (Unprocessable Entity), indicando erro de validação no parâmetro `page`, cujo valor mínimo permitido é 1.