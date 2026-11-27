# Relatório de Execução - Notes API (Rodada 03)

- Período: 20 a 22/11/2026
- Ambiente: Local (`/docs` via Swagger UI)
- Verificação complementar: SQLite via terminal
- Escopo: Gerenciamento de tarefas e controle de acesso.

## Resumo das execuções

| ID     | Caso de teste                       | Esperado                                  | Obtido                                      | Status    |
|--------|-------------------------------------|-------------------------------------------|---------------------------------------------|-----------|
| EX-010 | TC-009 (Criar tarefa)               | HTTP 201 (Created)                        | HTTP 201 (Created)                          | Aprovado  |
| EX-011 | TC-010 (Listar tarefas)             | HTTP 200 (OK)                             | HTTP 200 (OK)                               | Aprovado  |
| EX-012 | TC-011 (Atualizar tarefa)           | HTTP 200 (OK)                             | HTTP 200 (OK)                               | Aprovado  |
| EX-013 | TC-012 (Excluir tarefa)             | HTTP 200 (OK)                             | HTTP 200 (OK)                               | Aprovado  |
| EX-014 | TC-013 (Listagem sem autenticação)  | HTTP 401 (Unauthorized)                   | HTTP 401 (Unauthorized)                     | Aprovado  |
| EX-015 | TC-014 (Listagem entre usuários)    | Não avaliado (pré-condição não atendida)  | HTTP 200 (OK), lista vazia                  | Bloqueado |
| EX-016 | TC-014 (Reexecução)                 | HTTP 200 (OK), somente tarefa própria     | HTTP 200 (OK), somente tarefa própria       | Aprovado  |
| EX-017 | TC-015 (Atualização entre usuários) | HTTP 403 (Forbidden)                      | HTTP 403 (Forbidden)                        | Aprovado  |
| EX-018 | TC-016 (Exclusão entre usuários)    | HTTP 403 (Forbidden)                      | HTTP 403 (Forbidden)                        | Aprovado  |

**Balanço:** 8 aprovados, 0 reprovados e 1 bloqueado. Taxa de aprovação: 100% das execuções concluídas (8 de 8).

## Detalhes das execuções

### EX-010 - TC-009: Criar tarefa com dados válidos

- Retorno: `Task created successfully` (HTTP 201).
- ID da tarefa: `3`.
- Título: `Testar criação de tarefa`.
- Descrição: `Tarefa criada durante os testes de QA`.
- `completed: false`.
- `owner_id: 6`.

**Verificação complementar:** consulta ao SQLite confirmou que o ID 6 pertence ao usuário `qa.tc001.20261120@example.com`.

Evidências:
- `EX-010-TC-009-criar-tarefa.png`
- `EX-010-TC-009-validacao-owner-id.png`

### EX-011 - TC-010: Listar tarefas

- Retorno: `Task list retrieved successfully` (HTTP 200).
- A tarefa de ID 3 apareceu na listagem.
- `owner_id: 6`.
- `completed: false`.

Evidência:
- `EX-011-TC-010-listar-tarefas.png`

### EX-012 - TC-011: Atualizar tarefa

- Retorno: `Task updated successfully` (HTTP 200).
- Título: `Tarefa atualizada durante os testes de QA`.
- Descrição: `Descrição atualizada durante os testes de QA`.
- `completed: true`.
- `owner_id: 6`.

Evidência:
- `EX-012-TC-011-atualizar-tarefa.png`

### EX-013 - TC-012: Excluir tarefa

- Retorno: `Task deleted successfully` (HTTP 200).
- Tarefa excluída: ID 4.
- Campo `data`: `null`.
- Consulta posterior à listagem confirmou que a tarefa não estava mais disponível.

Evidências:
- `EX-013-TC-012-excluir-tarefa.png`
- `EX-013-TC-012-validacao-listagem.png`

### EX-014 - TC-013: Acesso à listagem sem autenticação

- Retorno: HTTP 401 (Unauthorized).
- Mensagem: `Not authenticated`.
- Corpo: `{"detail": "Not authenticated"}`.
- O Swagger apresentou a resposta como `401 - Undocumented`, indicando que esse código não está declarado entre as respostas documentadas no OpenAPI.

Evidência:
- `EX-014-TC-013-acesso-sem-autenticacao.png`

### EX-015 - TC-014: Primeira tentativa de listagem entre usuários

- Usuário autenticado: ID 7.
- Retorno: HTTP 200.
- Resposta: `data: []`.
- Motivo: o usuário autenticado ainda não possuía tarefas cadastradas no momento da execução.

**Status: Bloqueado.**

A ausência de uma tarefa própria impediu a validação do isolamento entre usuários. O cenário foi preparado para uma nova execução, após o cadastro de uma tarefa para o usuário autenticado.

### EX-016 - TC-014: Reexecução da listagem entre usuários

- Usuário autenticado: ID 7 (`qa.tc0010@example.com`).
- Retorno: HTTP 200.
- Tarefa de ID 4: retornada na listagem.
- `owner_id: 7`.
- Tarefa de ID 3, pertencente ao usuário ID 6: não retornada.

**Verificação complementar no SQLite:**

| ID | Título                                     | Proprietário |
|----|--------------------------------------------|--------------|
| 3  | Tarefa atualizada durante os testes de QA  | 6            |
| 4  | Tarefa do usuário 7 - TC-014               | 7            |

A consulta confirmou que as tarefas pertencem a usuários diferentes. A resposta da API apresentou somente a tarefa do usuário autenticado.

**Status: Aprovado.**

Evidências:
- `EX-016-TC-014-listagem-usuario-7.png`
- `EX-016-TC-014-validacao-proprietarios.png`

### EX-017 - TC-015: Atualizar tarefa de outro usuário

- Usuário autenticado: ID 7.
- Tarefa alvo: ID 3.
- Proprietário da tarefa: ID 6.
- Retorno: HTTP 403 (Forbidden).
- Mensagem: `You do not have permission to update this task.`

**Verificação complementar no SQLite:** após a tentativa, uma nova consulta confirmou que o título, a descrição, o status de conclusão e o proprietário da tarefa permaneceram inalterados.

**Status: Aprovado.**

Evidências:
- `EX-017-TC-015-atualizacao-negada.png`
- `EX-017-TC-015-validacao-integridade.png`

### EX-018 - TC-016: Excluir tarefa de outro usuário

- Usuário autenticado: ID 7.
- Tarefa alvo: ID 3.
- Proprietário da tarefa: ID 6.
- Retorno: HTTP 403 (Forbidden).
- Mensagem: `You do not have permission to delete this task.`

**Verificação complementar no SQLite:** após a tentativa, a consulta confirmou que a tarefa de ID 3 continuava cadastrada e associada ao usuário ID 6.

O bloqueio ocorreu conforme esperado, sem remover o registro.

**Status: Aprovado.**

Evidências:
- `EX-018-TC-016-exclusao-negada.png`
- `EX-018-TC-016-validacao-integridade.png`

## Conclusão

Os oito casos de teste previstos para esta rodada tiveram execução aprovada. A primeira tentativa do TC-014 ficou bloqueada por ausência de uma tarefa própria para o usuário autenticado. Após a preparação dos dados necessários, a reexecução confirmou o isolamento entre usuários.

Os demais cenários confirmaram o funcionamento das operações de gerenciamento de tarefas e dos controles de acesso. Nas tentativas de atualização e exclusão de tarefas pertencentes a outras contas, a API retornou HTTP 403 e os registros permaneceram inalterados no banco de dados.

