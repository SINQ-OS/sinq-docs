# Testes - SINQ Connect

## Estratégia

O SINQ Connect possui:

- testes unitários
- testes de integração
- validações manuais

## v0.1.0

A fundação validou:

- estrutura inicial
- ConnectionManager inicial
- endpoints básicos

Total:

6 testes automatizados.

## v0.2.0

A integração com SINQ Core adicionou testes para:

- Core saudável
- Core indisponível
- falha HTTP
- version discovery
- endpoints Core

Total:

14 testes automatizados.

Também foram validados manualmente:

- Core ON
- Core OFF
- recuperação do Core sem reiniciar Connect

## v0.3.0

A camada Connection Management expandiu a suíte.

Resultado final:

- total: 32
- aprovados: 32
- falhas: 0
- ignorados: 0

## Unit Tests

ConnectionManager valida:

- coleção vazia
- registro
- lifecycle válido
- transição inválida
- estado Faulted
- remoção desconectada
- bloqueio de remoção ativa
- atualização de latência
- métricas

Os testes do CoreClient da v0.2.0 permanecem ativos.

## Integration Tests

A API valida:

- criação
- consulta
- conexão inexistente
- transporte inválido
- lifecycle
- conflito de estado
- atualização de latência
- latência negativa
- remoção ativa
- remoção desconectada
- métricas

Os endpoints existentes de health, version, status e Core continuam cobertos.

## Testes manuais v0.3.0

Foram validados:

1. criação de Android Test
2. consulta pelo ID
3. Disconnected -> Connecting
4. Connecting -> Connected
5. atualização de latência para 11.8 ms
6. métricas
7. bloqueio de DELETE enquanto conectado
8. Connected -> Disconnected
9. remoção
10. transporte inválido retornando HTTP 400
11. ID inexistente retornando HTTP 404
12. transição inválida retornando HTTP 409

Após a limpeza:

- conexões: 0
- métricas: 0

## Próxima etapa

Na v0.4.0 os testes passam a incluir:

- ADB disponível
- Android detectado
- USB connect
- USB disconnect
- remoção física do dispositivo
- falha ADB
- primeiro APK Android
- comunicação PC <-> Android
## v0.4.0 - USB & ADB

A suite da v0.4.0 foi expandida para validar USB e ADB.

- Testes unitarios: 38
- Testes de integracao: 27
- Total: 65
- Falhas: 0

Tambem foram realizados testes com Android fisico.
Foram validados USB, ADB, desconexao, reconexao e ADB Reverse.
O SINQ Mobile confirmou a comunicacao com SINQ Connect e SINQ Core.

## v0.5.0 - Device Discovery

A suite da v0.5.0 foi expandida para validar a descoberta normalizada de dispositivos.

Foram adicionados testes unitarios para:

- dispositivo ADB autorizado;
- dispositivo ADB nao autorizado;
- correlacao com conexao USB pelo serial;
- bloqueio de correlacao com transporte nao USB;
- fallback de nome para Device;
- fallback final de nome para serial.

Foram adicionados testes de integracao para:

- GET /api/v1/discovery/devices com dispositivo autorizado;
- GET /api/v1/discovery/devices sem dispositivos disponiveis.

Resultado final:

- total: 73;
- aprovados: 73;
- falhas: 0;
- ignorados: 0.

## Validacao fisica v0.5.0

O Device Discovery foi validado com um dispositivo Android fisico conectado por USB.

Foram confirmados:

- DeviceId baseado no serial ADB;
- Name e Model;
- Product;
- Transport = Usb;
- Available = true;
- Authorized = true;
- descoberta antes da sincronizacao USB;
- correlacao com ConnectionId apos a sincronizacao USB;
- preservacao do comportamento observacional da descoberta.

A validacao fisica foi aprovada.

A CI da feature e a CI da branch `main` tambem foram aprovadas.
