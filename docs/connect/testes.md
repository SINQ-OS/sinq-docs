# Testes — SINQ Connect

## v0.1.0

A Foundation possui testes unitários e testes de integração.

## Testes unitários

Projeto:

`SINQ.Connect.UnitTests`

Cobertura inicial:

- inicialização do ConnectionManager
- coleção inicial de conexões
- contagem inicial de conexões ativas

Total: 2 testes.

## Testes de integração

Projeto:

`SINQ.Connect.IntegrationTests`

Endpoints validados:

- `/health`
- `/api/v1/version`
- `/api/v1/status`
- `/api/v1/connections`

Total: 4 testes.

## Resultado da v0.1.0

- Total: 6
- Aprovados: 6
- Falhas: 0
- Ignorados: 0

## CI

O repositório utiliza GitHub Actions para:

1. checkout
2. configuração do .NET 10
3. restore
4. build Release
5. execução dos testes
