# SINQ Connect

Documentação técnica oficial do módulo SINQ Connect.

## Visão geral

O SINQ Connect é a camada de comunicação e conectividade de dispositivos do ecossistema SINQ.

Sua responsabilidade é estabelecer e gerenciar comunicação entre o computador e dispositivos conectados, incluindo futuramente smartphones, tablets e outros clientes.

O SINQ Core continua sendo a autoridade central para identidade, confiança, autenticação, permissões e políticas do ecossistema.

## Repositório

`SINQ-OS/sinq-connect`

## Estado atual

- Versão estável: `v0.2.0`
- Fase concluída: Core Integration
- Próxima fase: Connection Management
- Plataforma inicial: Windows
- Runtime: .NET 10
- API SINQ Connect: `http://127.0.0.1:5071`
- API SINQ Core: `http://127.0.0.1:5070`
- SINQ Core mínimo: `v1.0.0`

## Implementado

### v0.1.0 — Foundation

- arquitetura inicial
- contratos
- abstrações de transporte
- ConnectionManager inicial
- API local
- testes
- CI

### v0.2.0 — Core Integration

- CoreClient
- ICoreClient
- Core health monitoring
- Core version discovery
- tratamento de indisponibilidade do Core
- configuração do endpoint do Core
- suporte opcional a access token
- endpoints locais de integração
- testes automatizados da integração

## Documentação

- [Arquitetura](arquitetura.md)
- [Testes](testes.md)
- [v0.1.0 — Foundation](v0.1.0.md)
- [v0.2.0 — Core Integration](v0.2.0.md)

## Roadmap

- v0.1.0 — Foundation — concluída
- v0.2.0 — Core Integration — concluída
- v0.3.0 — Connection Management
- v0.4.0 — USB & ADB
- v0.5.0 — Device Discovery
- v0.6.0 — Secure Wi-Fi
- v0.7.0 — Automatic Reconnection
- v0.8.0 — Session Management
- v0.9.0 — Performance & Stability
- v1.0.0 — Stable Release
