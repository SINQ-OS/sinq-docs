# Referência REST v1

Base: http://127.0.0.1:5070. As rotas abaixo usam JSON, exceto /health (texto). Para as rotas protegidas, envie Authorization: Bearer <token>. A coluna de acesso indica a permissão mínima ou administrador.

| Método e caminho | Acesso | Resultado |
|---|---|---|
| GET / | Público | Nome, versão e estado |
| GET /health | Público | Healthy |
| GET /api/v1/version | Público | Versão e runtime |
| GET /api/v1/system/info | system.read | SO, arquitetura, máquina, CPUs |
| GET /api/v1/system/status | system.read | Estado e uptime |
| GET /api/v1/system/diagnostics | system.read | CPU acumulada, memória, threads |
| GET /api/v1/system/health | system.read | Banco e métricas; 200/503 |
| GET /api/v1/database/health | core.read | Banco acessível; 200/503 |
| GET /api/v1/protocol | core.read | Protocolo 1 e /ws |
| GET /api/v1/modules | modules.read | Lista e quantidade |
| GET /api/v1/modules/{id} | modules.read | Manifesto/estado ou 404 |
| GET /api/v1/modules/{id}/settings | settings.read | Configurações do módulo |
| GET /api/v1/settings | settings.read | Lista de configurações |
| PUT /api/v1/settings/theme | settings.write | 204 ou 400 |
| GET /api/v1/events | events.read | Histórico em memória |
| GET /api/v1/events/persisted | events.read | Últimos 100 registros |
| GET /api/v1/events/metrics | events.read | Published, delivered, failed |
| GET /api/v1/connections/metrics | connections.read | Active, accepted, received, sent, dropped |
| POST /api/v1/security/tokens | Administrador | Token temporário, ID e validade |
| DELETE /api/v1/security/tokens/{id} | Administrador | 204 ou 404 |
| GET /api/v1/security/audit | Administrador | Auditoria em memória |
| GET /api/v1/devices | devices.read | Lista de dispositivos |
| GET /api/v1/devices/{id} | devices.read | Dispositivo ou 404 |
| POST /api/v1/devices | Administrador | 201 ou 400 |
| POST /api/v1/devices/{id}/approve | Administrador | 204, 400, 404 ou 409 |
| POST /api/v1/devices/{id}/heartbeat | Administrador | 204 ou 409 |
| POST /api/v1/devices/{id}/revoke | Administrador | 204 ou 404 |
| POST /api/v1/connect/pair/{id} | Administrador | Código e validade ou 409/429 |
| POST /api/v1/connect/exchange | Código de pareamento | Token ou 400/401/429 |
| POST /api/v1/connect/heartbeat | Token do dispositivo | 204, 403 ou 409 |

## Exemplos PowerShell

```powershell
$base = 'http://127.0.0.1:5070'
$h = @{ Authorization = "Bearer $env:SINQ__AdminToken" }
Invoke-RestMethod "$base/health"
Invoke-RestMethod "$base/api/v1/system/info" -Headers $h
Invoke-RestMethod "$base/api/v1/settings/theme" -Method Put `
  -Headers $h -ContentType 'application/json' -Body '{"value":"dark"}'
```

Corpos JSON: token e aprovação usam {"permissions":["core.read"]}; registro usa {"name":"Tablet","platform":"android"}; troca usa {"code":"CODIGO_RECEBIDO"}. Plataformas aceitas: android, windows, ios, web, linux, macos. Nome não vazio, até 100 caracteres. IDs de dispositivos e tokens são GUIDs. 401 indica credencial ausente/inválida; 403, acesso negado; 409, estado incompatível; 429, limite atingido. A rota /ws é descrita no guia WebSocket.

[Voltar ao índice](README.md)
