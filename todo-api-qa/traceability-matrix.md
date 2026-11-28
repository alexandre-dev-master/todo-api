## Rastreabilidade de QA — NQA Sprint 1 (`Notes API`)

- **Sprint:** `NQA Sprint 1` (18 Story Points totais em 7 User Stories)
- **Período de execução:** 20/11/2026 a 22/11/2026
- **Ambiente e ferramentas:** API local (`/docs` via Swagger UI), terminal (`curl`) e banco SQLite
- **Escopo:** `NQA-3` a `NQA-9` (`US-01` a `US-07`), `TC-001` a `TC-022` e execuções `EX-001` a `EX-024`

### Matriz de rastreabilidade

| User Story (Jira / US) | SP | Casos de teste (`TC`) | Execuções (`EX`) e status | Evidências (`.png`) e observações técnicas | Status |
| :--- | :---: | :--- | :--- | :--- | :---: |
| **`NQA-3` (`US-01`)** Cadastro de usuário | `2` | `TC-001`, `TC-006`, `TC-017` | `EX-005` (Aprovado), `EX-007` (Aprovado), `EX-019` (Aprovado) | `EX-005-TC-001-cadastro-usuario.png` (ID `7`, `200 OK`); `EX-007-TC-006-cadastro-email-duplicado.png` (`400 Bad Request`, `Undocumented` no Swagger); `EX-019-TC-017-cadastro-email-invalido.png` (`422` em `testeemail.com`, sem registro no SQLite) | Concluído |
| **`NQA-4` (`US-02`)** Login de usuário | `2` | `TC-002`, `TC-007`, `TC-008` | `EX-006` (Aprovado), `EX-008` (Aprovado), `EX-009` (Aprovado) | `EX-006-TC-002-login-usuario.png` (`200 OK` com `access_token` e `bearer`); `EX-008-TC-007-login-senha-incorreta.png` (`401`); `EX-009-TC-008-login-usuario-inexistente.png` (`401`, sem expor existência de conta; `401` `Undocumented` no Swagger) | Concluído |
| **`NQA-5` (`US-03`)** Acesso à rota administrativa (RBAC) | `3` | `TC-003`, `TC-004`, `TC-005` | `EX-001` (Aprovado), `EX-002` (Aprovado), `EX-003` (Bloqueado), `EX-004` (Aprovado) | `EX-001` (`403` usuário comum), `EX-002` (`401` sem token), `EX-003` bloqueado por ausência de admin e `EX-004` aprovado (`200 OK` em `GET /auth/admin-only`) após promover usuário a admin no SQLite | Concluído |
| **`NQA-6` (`US-04`)** Criar tarefa | `2` | `TC-009`, `TC-018` | `EX-010` (Aprovado), `EX-020` (Aprovado) | `EX-010-TC-009-criar-tarefa.png` e `EX-010-TC-009-validacao-owner-id.png` (`201`, tarefa ID `3`, `owner_id: 6` validado no SQLite); `EX-020-TC-018-criar-tarefa-sem-titulo.png` (`422` `missing` em `title`, sem registro no SQLite) | Concluído |
| **`NQA-7` (`US-05`)** Listar tarefas | `5` | `TC-010`, `TC-013`, `TC-014`, `TC-019`, `TC-020`, `TC-021` | `EX-011` (Aprovado), `EX-014` (Aprovado), `EX-015` (Bloqueado), `EX-016` (Aprovado), `EX-021` (Aprovado), `EX-022` (Aprovado), `EX-023` (Aprovado) | `EX-011-TC-010-listar-tarefas.png` (`200`); `EX-014-TC-013-acesso-sem-autenticacao.png` (`401` `Undocumented`); `EX-015` bloqueado sem tarefa do usuário `7` e `EX-016` (`EX-016-TC-014-listagem-usuario-7.png` e `EX-016-TC-014-validacao-proprietarios.png`) aprovado; `EX-021`, `EX-022` e `EX-023` (`EX-021-TC-019-listagem-pagina-invalida.png`, `EX-022-TC-020-listagem-limite-excedido.png`, `EX-023-TC-021-listagem-ordenacao-invalida.png`) executados via `curl` (`422` em `page=0`, `limit=101` e `order=invalid`) | Concluído |
| **`NQA-8` (`US-06`)** Atualizar tarefa | `3` | `TC-011`, `TC-015`, `TC-022` | `EX-012` (Aprovado), `EX-017` (Aprovado), `EX-024` (Aprovado) | `EX-012-TC-011-atualizar-tarefa.png` (`200`, tarefa ID `3`); `EX-017-TC-015-atualizacao-negada.png` e `EX-017-TC-015-validacao-integridade.png` (`403` usuário `7` sobre tarefa `3`, registro intacto no SQLite); `EX-024-TC-022-atualizar-tarefa-inexistente.png` (`404` `Undocumented` para ID `999999`, ausente no SQLite) | Concluído |
| **`NQA-9` (`US-07`)** Excluir tarefa | `1` | `TC-012`, `TC-016` | `EX-013` (Aprovado), `EX-018` (Aprovado) | `EX-013-TC-012-excluir-tarefa.png` e `EX-013-TC-012-validacao-listagem.png` (`200`, tarefa ID `4` removida); `EX-018-TC-016-exclusao-negada.png` e `EX-018-TC-016-validacao-integridade.png` (`403` usuário `7` sobre tarefa `3`, registro intacto no SQLite) | Concluído |

### Pontos de atenção identificados na execução

- **Documentação OpenAPI / Swagger UI:** Respostas de erro como `400`, `401` e `404` apareceram como `Undocumented` na interface do Swagger em cenários específicos, apontando oportunidade de explicitar melhor os códigos de erro no schema da API.
- **Validações prévias no Swagger UI:** Em parâmetros de consulta (`page`, `limit`, `order`), o próprio Swagger bloqueou envios inválidos antes da requisição, exigindo execução direta via `curl` para validar o retorno `422` da API.
- **Preparação de massa e dados:** Os bloqueios iniciais (`EX-003` por falta de perfil `admin` e `EX-015` por ausência de tarefa própria do usuário `7`) foram contornados com preparação de dados/SQLite e reexecuções aprovadas (`EX-004` e `EX-016`).[cite: 3, 4, 5, 6]