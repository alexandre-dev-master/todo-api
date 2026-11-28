# Resumo da NQA Sprint 1 — Jira (`Notes API`)

Visão consolidada dos itens exportados do Jira referentes à **NQA Sprint 1** no projeto **Notes API** (`todo-api`), reunindo comprovação do trabalho realizado no board/lista, métricas de escopo e mapeamento entre Histórias e Casos de Teste.

## Evidência Visual do Jira

* **Captura da sprint / lista no Jira:** ![Print da NQA Sprint 1 no Jira]((./Jira%20Print.png))

## Métricas Gerais do Export

| Métrica | Valor | Detalhes |
| :--- | :--- | :--- |
| **Total de itens exportados** | **29** | 7 Histórias (`NQA-3` a `NQA-9`) e 22 Test Cases (`NQA-10` a `NQA-31`) |
| **Status** | **100% Feito** | Todos os 29 itens constam como `Feito` no export |
| **Prioridade padrão** | `Medium` | Aplicada aos 29 itens |
| **Relator** | `Alexandre Cardoso Silva` | Campo `Responsável` não preenchido no CSV exportado |
| **Janela de criação / atualização** | `27/nov/26` | Criação entre `15:35` e `19:04`; atualizações entre `20:51` e `21:06` |

## Rastreabilidade: Histórias → Casos de Teste

* **`NQA-3` — `[US-01]` Cadastro de usuário** → `TC-001` (`NQA-10`), `TC-006` (`NQA-15`), `TC-017` (`NQA-26`)
* **`NQA-4` — `[US-02]` Login de usuário** → `TC-002` (`NQA-11`), `TC-007` (`NQA-16`), `TC-008` (`NQA-17`)
* **`NQA-5` — `[US-03]` Acesso à rota administrativa (RBAC)** → `TC-003` (`NQA-12`), `TC-004` (`NQA-13`), `TC-005` (`NQA-14`)
* **`NQA-6` — `[US-04]` Criar tarefa** → `TC-009` (`NQA-18`), `TC-018` (`NQA-27`)
* **`NQA-7` — `[US-05]` Listar tarefas** → `TC-010` (`NQA-19`), `TC-013` (`NQA-22`), `TC-014` (`NQA-23`), `TC-019` (`NQA-28`), `TC-020` (`NQA-29`), `TC-021` (`NQA-30`)
* **`NQA-8` — `[US-06]` Atualizar tarefa** → `TC-011` (`NQA-20`), `TC-015` (`NQA-24`), `TC-022` (`NQA-31`)
* **`NQA-9` — `[US-07]` Excluir tarefa** → `TC-012` (`NQA-21`), `TC-016` (`NQA-25`)

## Síntese para Portfólio

Gestão e rastreabilidade de testes de API REST (`Notes API`) no Jira Scrum (**NQA Sprint 1**), cobrindo autenticação, controle de acesso (RBAC), operações CRUD de tarefas, isolamento entre usuários e validações de entrada, com todos os 29 itens (`NQA-3` a `NQA-31`) concluídos (`Feito`) e vinculados à matriz de rastreabilidade no repositório.
