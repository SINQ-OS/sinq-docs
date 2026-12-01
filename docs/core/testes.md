# Testes e integração contínua

```powershell
cd D:\dev\SINQ\sinq-core
dotnet restore SINQ.Core.sln
dotnet build SINQ.Core.sln -c Release --no-restore
dotnet test SINQ.Core.sln -c Release --no-build
gh run list --branch main --limit 3
```

Testes unitários verificam componentes isolados; integração exercita API, banco e WebSocket. O ambiente de teste usa banco separado e segredo temporário. A v1.0 adiciona testes de snapshot EF, retenção acima de 10.000 registros e publicação concorrente de 500 eventos. A concorrência do Event Bus não equivale a teste de carga integral.

| Versão | Testes aprovados registrados |
|---|---|
| v0.6.0 | 29 |
| v0.7.0 | 31 |
| v0.8.0 | 32 |
| v0.9.0 | 36 |
| v1.0.0 | 39 |

Resultado final: 39 aprovados, zero falhas, zero ignorados. CI da main aprovado em 1m01s. Treze endpoints REST consultados pelo executável, acesso anônimo protegido retornou 401, WebSocket ping/pong aprovado. Não há validação prolongada, em outro computador ou de produção em rede.

[Voltar ao índice](README.md)
