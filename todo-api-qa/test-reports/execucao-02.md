# Relatório de Execução - Notes API (Rodada 02)

- Data: 20/11/2026
- Ambiente: Local (`/docs` via Swagger UI)
- Escopo: Cadastro e autenticação de usuários (`POST /register` e `POST /login`)

## Resumo das execuções

Esta rodada valida o fluxo básico de cadastro e login, cobrindo cenários positivos e tentativas com e-mail duplicado ou credenciais inválidas.

| ID     | Caso de teste                | Esperado           | Obtido             | Status   |
| :----- | :--------------------------- | :----------------- | :----------------- | :------- |
| EX-005 | TC-001 (Cadastro válido)     | `200 OK`           | `200 OK`           | Aprovado |
| EX-006 | TC-002 (Login válido)        | `200 OK`           | `200 OK`           | Aprovado |
| EX-007 | TC-006 (E-mail duplicado)    | `400 Bad Request`  | `400 Bad Request`  | Aprovado |
| EX-008 | TC-007 (Senha incorreta)     | `401 Unauthorized` | `401 Unauthorized` | Aprovado |
| EX-009 | TC-008 (Usuário inexistente) | `401 Unauthorized` | `401 Unauthorized` | Aprovado |

Balanço: 5 aprovados, 0 reprovados e 0 bloqueados (100% de aprovação).

## Detalhes das execuções

### EX-005 - TC-001: Cadastro de usuário
- Retorno: `User registered successfully.` (ID gerado no banco: `7`)
- Evidência: `EX-005-TC-001-cadastro-usuario.png`

### EX-006 - TC-002: Login de usuário
- Retorno: Payload contendo `access_token` e `token_type` igual a `bearer`
- Evidência: `EX-006-TC-002-login-usuario.png`

### EX-007 - TC-006: Cadastro com e-mail duplicado
- Retorno: `Email already registered.`
- Evidência: `EX-007-TC-006-cadastro-email-duplicado.png`
- Observação: A validação considerou apenas a resposta HTTP da API, sem conferência direta no banco de dados.

### EX-008 - TC-007: Login com senha incorreta
- Retorno: `Invalid credentials.`
- Evidência: `EX-008-TC-007-login-senha-incorreta.png`

### EX-009 - TC-008: Login com usuário inexistente
- Retorno: `Invalid credentials.` (mesma mensagem do EX-008, sem expor se o e-mail existe na base)
- Evidência: `EX-009-TC-008-login-usuario-inexistente.png`

## Observações gerais

- As respostas de erro `400` e `401` funcionaram conforme esperado em tempo de execução, mas aparecem como `Undocumented` no Swagger UI, indicando oportunidade de melhoria na documentação OpenAPI dos endpoints.

