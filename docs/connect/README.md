# SINQ Connect

O SINQ Connect é a camada de comunicação e conectividade de dispositivos do ecossistema SINQ.

## Responsabilidades

- gerenciamento de conexões
- comunicação com dispositivos
- transportes
- descoberta
- sessões
- heartbeat
- reconexão
- integração com SINQ Core

## Serviços

SINQ Core:

http://127.0.0.1:5070

SINQ Connect:

http://127.0.0.1:5071

O SINQ Core continua sendo a autoridade central para identidade, confiança, autenticação e permissões.

## Versões

### v0.1.0 - Foundation

Status: Concluída.

Principais entregas:

- estrutura .NET 10
- Domain
- Contracts
- Application
- Infrastructure
- Transports
- API
- testes
- CI
- manifest

Documento:

v0.1.0.md

### v0.2.0 - Core Integration

Status: Concluída.

Principais entregas:

- ICoreClient
- integração REST com SINQ Core
- health monitoring
- version discovery
- tolerância à indisponibilidade do Core
- testes automatizados

Documento:

v0.2.0.md

### v0.3.0 - Connection Management

Status: Concluída e publicada.

Principais entregas:

- ConnectionManager
- registro de conexões
- máquina de estados
- validação de transições
- latência
- métricas
- API REST
- regras de remoção
- 32 testes automatizados aprovados

Documento:

v0.3.0.md

### v0.4.0 - USB & ADB

Status: Concluida e publicada.

Principais entregas:

- integracao ADB
- deteccao de dispositivos Android
- sincronizacao USB
- UsbTransport
- diagnostico USB
- ADB Reverse Tunnel
- validacao fisica com SINQ Mobile
- 65 testes automatizados aprovados

Documento:

v0.4.0.md

### v0.5.0 - Device Discovery

Status: Concluida e publicada.

Principais entregas:

- DeviceDiscoveryService
- descoberta Android via ADB
- identidade estavel pelo serial
- modelo normalizado de dispositivos
- disponibilidade e autorizacao
- correlacao com conexoes USB
- API REST de descoberta
- validacao com Android fisico
- 73 testes automatizados aprovados

Documento:

v0.5.0.md

## Documentos

- arquitetura.md
- testes.md
- v0.1.0.md
- v0.2.0.md
- v0.3.0.md
- v0.4.0.md
- v0.5.0.md
