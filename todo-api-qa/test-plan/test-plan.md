# PLANO DE TESTES — NOTES API

Versão: 1.0  
Data: 19/11/2026  
Projeto: Notes API  
Tipo de teste: Testes funcionais manuais de API

## Objetivo

Validar os principais fluxos da Notes API, verificando autenticação, autorização, operações sobre tarefas, validação de dados e isolamento entre usuários.

## Escopo

Incluído:
- Cadastro e autenticação de usuários.
- Controle de acesso a endpoints protegidos.
- Controle de permissões por função de usuário.
- Criação, consulta, atualização e exclusão de tarefas.
- Isolamento de tarefas por usuário.
- Validação de parâmetros, campos obrigatórios e entradas inválidas.
- Paginação, pesquisa, filtros e ordenação.

Fora do escopo:
- Testes de interface gráfica.
- Testes de carga e desempenho.
- Testes de compatibilidade entre navegadores.
- Testes de integração com serviços externos.

## Estratégia de Testes

A execução será realizada manualmente por meio de requisições HTTP no Postman.

Os cenários cobrem fluxos positivos e negativos, incluindo autenticação, permissões, validação de entradas e integridade dos dados.

A validação considera:
- Código HTTP retornado.
- Estrutura e conteúdo da resposta JSON.
- Mensagens de erro.
- Persistência e alteração dos dados.
- Restrições de acesso entre usuários.

## Ambiente de Testes

| Componente | Configuração |
|:--|:--|
| API | Notes API |
| Banco de dados | SQLite |
| Cliente HTTP | Postman |
| Autenticação | JWT Bearer Token |
| Documentação | Swagger / OpenAPI |
| Ambiente | Local |

## Ferramentas

| Ferramenta | Finalidade |
|:--|:--|
| Postman | Envio e validação de requisições HTTP |
| Swagger | Consulta da documentação da API |
| SQLite | Verificação dos dados persistidos |
| Editor de código | Inspeção da implementação, quando necessário |

## Dados de Teste

Serão utilizados usuários com diferentes permissões, tokens JWT válidos e inválidos, tarefas próprias e pertencentes a outros usuários.

Os dados serão preparados conforme cada Test Case, evitando dependência de registros cuja existência não esteja garantida pelo cenário.

## Pré-requisitos

- API em execução e acessível.
- Banco de dados disponível.
- Endpoints implementados.
- Postman configurado.
- Usuários e tokens necessários para os cenários.
- Dados de teste preparados conforme os casos de teste.

## Critérios de Entrada e Saída

Critérios de entrada:
- API disponível para execução.
- Ambiente configurado.
- Test Cases revisados.
- Dados necessários disponíveis.

Critérios de saída:
- Casos planejados executados ou registrados como bloqueados.
- Resultados documentados nos Test Reports.
- Evidências associadas às execuções correspondentes.
- Falhas e bloqueios identificados e registrados.

## Resultados e Classificação

| Resultado | Critério |
|:--|:--|
| Aprovado | Resultado obtido corresponde ao esperado |
| Reprovado | Resultado obtido diverge do esperado |
| Bloqueado | Execução impedida por