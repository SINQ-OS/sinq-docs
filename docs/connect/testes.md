# Testes — SINQ Connect

## Estratégia

O SINQ Connect utiliza testes unitários e testes de integração.

A suíte é executada em .NET 10 e também faz parte do fluxo de CI do repositório.

## v0.1.0 — Foundation

Resultado:

- Testes unitários: 2
- Testes de integração: 4
- Total: 6
- Aprovados: 6
- Falhas: 0

A Foundation validou o ConnectionManager inicial e os endpoints básicos da API.

## v0.2.0 — Core Integration

A suíte foi expandida para validar a integração com o SINQ Core.

### Testes unitários

Projeto:

`SINQ.Connect.UnitTests`

Além dos testes existentes, foram adicionados testes para `CoreClient`.

Cenários validados:

- Core saudável
- resposta HTTP de indisponibilidade
- falha de conexão
- leitura válida da versão do Core
- falha ao consultar a versão

Resultado da suíte unitária:

- Total: 7
- Aprovados: 7
- Falhas: 0

### Testes de integração

Projeto:

`SINQ.Connect.IntegrationTests`

Endpoints básicos:

- `/health`
- `/api/v1/version`
- `/api/v1/status`
- `/api/v1/connections`

Integração com Core:

- `/api/v1/core/health`
- `/api/v1/core/version`
- `/api/v1/core`

Os testes da API utilizam um `FakeCoreClient` para validar o comportamento da integração de forma isolada e determinística.

Resultado da suíte de integração:

- Total: 7
- Aprovados: 7
- Falhas: 0

## Resultado da v0.2.0

- Total: 14
- Aprovados: 14
- Falhas: 0
- Ignorados: 0

## Validação manual

A integração também foi validada com o SINQ Core v1.0.0 real.

Cenários:

1. Core online → detectado pelo Connect.
2. Core offline → Connect continua operacional.
3. Core reiniciado → detectado novamente por uma nova consulta sem reiniciar o Connect.

## CI

O repositório utiliza GitHub Actions para:

1. checkout
2. configuração do .NET 10
3. restore
4. build Release
5. execução dos testes
