# Relatório de Execução - Notes API (Rodada 04)

- Data: 22/11/2026
- Ambiente: Local (`/docs` via Swagger UI e terminal)
- Ferramentas: Swagger UI, curl e SQLite
- Escopo: Validação de entradas e tratamento de erros.

## Resumo das execuções

| ID     | Caso de teste                         | Esperado                          | Obtido                            | Status   |
|--------|---------------------------------------|-----------------------------------|-----------------------------------|----------|
| EX-019 | TC-017 (E-mail inválido)              | HTTP 422 (Unprocessable Entity)   | HTTP 422 (Unprocessable Entity)   | Aprovado |
| EX-020 | TC-018 (Criar tarefa sem título)      | HTTP 422 (Unprocessable Entity)   | HTTP 422 (Unprocessable Entity)   | Aprovado |
| EX-021 | TC-019 (Página inválida)              | HTTP 422 (Unprocessable Entity)   | HTTP 422 (Unprocessable Entity)   | Aprovado |
| EX-022 | TC-020 (Limite excedido)              | HTTP 422 (Unprocessable Entity)   | HTTP 422 (Unprocessable Entity)   | Aprovado |
| EX-023 | TC-021 (Ordenação inválida)           | HTTP 422 (Unprocessable Entity)   | HTTP 422 (Unprocessable Entity)   | Aprovado |
| EX-024 | TC-022 (Atualizar tarefa inexistente) | HTTP 404 (Not Found)              | HTTP 404 (Not Found)              | Aprovado |

**Balanço:** 6 aprovados, 0 reprovados e 0 bloqueados. Taxa de aprovação: 100%.

## Detalhes das execuções

### EX-019 - TC-017: Cadastro com e-mail inválido

- Retorno: HTTP 422 (Unprocessable Entity).
- Campo identificado: `email`.
- Mensagem: `An email address must have an @-sign.`
- Valor utilizado: `testeemail.com`.
- Verificação complementar no SQLite: nenhum usuário encontrado com o e-mail informado.

**Status: Aprovado.**

Evidência:
- `EX-019-TC-017-cadastro-email-invalido.png`

### EX-020 - TC-018: Criar tarefa sem título

- Retorno: HTTP 422 (Unprocessable Entity).
- Campo identificado: `title`.
- Tipo do erro: `missing`.
- Mensagem: `Field required`.
- Verificação complementar no SQLite: nenhuma tarefa encontrada com a descrição utilizada no teste.

**Status: Aprovado.**

Evidência:
- `EX-020-TC-018-criar-tarefa-sem-titulo.png`

### EX-021 - TC-019: Listagem com número de página inválido

- Retorno: HTTP 422 (Unprocessable Entity).
- Parâmetro: `page`.
- Valor enviado: `0`.
- Regra identificada: valor mínimo igual a `1`.
- Tipo do erro: `greater_than_equal`.

O Swagger bloqueou o envio antes da requisição. A execução foi realizada diretamente na API utilizando `curl`.

**Status: Aprovado.**

Evidência:
- `EX-021-TC-019-listagem-pagina-invalida.png`

### EX-022 - TC-020: Listagem com limite acima do permitido

- Retorno: HTTP 422 (Unprocessable Entity).
- Parâmetro: `limit`.
- Valor enviado: `101`.
- Limite máximo: `100`.
- Tipo do erro: `less_than_equal`.

A requisição foi executada pelo terminal utilizando `curl`.

**Status: Aprovado.**

Evidência:
- `EX-022-TC-020-listagem-limite-excedido.png`

### EX-023 - TC-021: Listagem com ordenação inválida

- Retorno: HTTP 422 (Unprocessable Entity).
- Parâmetro: `order`.
- Valor enviado: `invalid`.
- Valores permitidos: `asc` e `desc`.
- Tipo do erro: `string_pattern_mismatch`.

A requisição foi executada pelo terminal utilizando `curl`.

**Status: Aprovado.**

Evidência:
- `EX-023-TC-021-listagem-ordenacao-invalida.png`

### EX-024 - TC-022: Atualizar tarefa inexistente

- Retorno: HTTP 404 (Not Found).
- ID utilizado: `999999`.
- Mensagem: `Task not found.`
- Verificação complementar no SQLite: nenhuma tarefa encontrada com o ID utilizado.

O Swagger apresentou a resposta como `404 - Undocumented`, indicando que esse código não está declarado entre as respostas documentadas no OpenAPI.

**Status: Aprovado.**

Evidência:
- `EX-024-TC-022-atualizar-tarefa-inexistente.png`

## Conclusão

Os seis cenários executados apresentaram os resultados esperados. Foram avaliadas validações de campos obrigatórios, formato de e-mail, parâmetros de paginação e ordenação, além do tratamento de tentativas de atualização de registros inexistentes.

As respostas HTTP e os detalhes dos erros permitiram identificar os campos e parâmetros rejeitados pela API. Verificações complementares no SQLite confirmaram que os registros inválidos não foram cadastrados.

Durante as execuções, também foi necessário utilizar `curl` para contornar validações realizadas pelo próprio Swagger antes do envio das requisições.

