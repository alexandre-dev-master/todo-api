# Relatório de Execução - Notes API

- Data: 20/11/2026
- Ambiente: Local (`/docs` via Swagger UI)
- Escopo: Controle de acesso na rota `GET /auth/admin-only`

## Resumo das execuções

Testamos o comportamento da rota administrativa em três cenários: sem token, com usuário comum e com administrador.

| ID     | Caso de teste             | Tentativa | Esperado | Obtido         | Status    |
|--------|---------------------------|-----------|----------|----------------|-----------|
| EX-001 | TC-003 (Usuário comum)    | 1ª        | `403`    | `403`          | Aprovado  |
| EX-002 | TC-004 (Sem autenticação) | 1ª        | `401`    | `401`          | Aprovado  |
| EX-003 | TC-005 (Administrador)    | 1ª        | `200`    | Não executado  | Bloqueado |
| EX-004 | TC-005 (Administrador)    | 2ª        | `200`    | `200`          | Aprovado  |

Balanço: 3 aprovados, 0 reprovados e 1 bloqueado (100% de aprovação sobre os testes efetivamente rodados).

## Detalhes e observações

- EX-001 / EX-002: A API bloqueou o acesso corretamente nos dois cenários negativos (`403` para usuário comum e `401` sem header de autorização).
- EX-003 (Bloqueio) -> EX-004 (Aprovado): Na primeira tentativa do TC-005, não havia nenhum usuário admin cadastrado no ambiente local. Para destravar o teste, criei uma conta comum e alterei o perfil dela para admin direto no banco SQLite. Na segunda tentativa, o endpoint retornou `200 OK` normalmente.
