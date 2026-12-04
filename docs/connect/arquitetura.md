# Arquitetura - SINQ Connect

## Objetivo

SINQ Connect fornece a camada de conectividade entre o computador e os dispositivos do ecossistema SINQ.

O SINQ Core continua sendo o cérebro e a autoridade da plataforma.

## Serviços

SINQ Core:

http://127.0.0.1:5070

SINQ Connect:

http://127.0.0.1:5071

## Estrutura

A solução utiliza .NET 10 e está dividida em:

- SINQ.Connect.Domain
- SINQ.Connect.Contracts
- SINQ.Connect.Application
- SINQ.Connect.Infrastructure
- SINQ.Connect.Transports
- SINQ.Connect.Api
- SINQ.Connect.UnitTests
- SINQ.Connect.IntegrationTests

## Fluxo lógico

Dispositivo

-> Transport

-> SINQ Connect

-> ConnectionManager

-> CoreClient

-> SINQ Core

Na v0.3.0 o dispositivo e o transporte físico ainda não estão implementados.

A camada de gerenciamento já está preparada para recebê-los.

## ConnectionManager

O ConnectionManager é responsável por:

- registrar conexões
- consultar conexões
- controlar estados
- atualizar latência
- remover conexões
- calcular métricas

O registro atual é mantido em memória.

## Estados

Estados suportados:

- Disconnected
- Connecting
- Connected
- Reconnecting
- Faulted

Fluxo principal:

Disconnected -> Connecting -> Connected

Uma conexão Connected pode retornar para Disconnected, entrar em Reconnecting ou Faulted.

Uma conexão Reconnecting pode voltar para Connected, Disconnected ou Faulted.

Uma conexão Faulted pode retornar para Disconnected ou Reconnecting.

As transições são validadas pela camada Application.

Disconnected -> Connected diretamente não é permitido.

## CoreClient

O CoreClient permanece responsável pela integração com o SINQ Core.

Ele permite:

- health check
- version discovery
- configuração do endpoint
- timeout
- Bearer token opcional
- isolamento de falhas

A indisponibilidade temporária do Core não encerra o SINQ Connect.

## Transportes

Tipos reconhecidos pelo domínio:

- Unknown
- Usb
- Wifi
- WebSocket

Na v0.3.0 são metadados de conexão.

A implementação física começa na v0.4.0 com USB e ADB.

## Segurança

SINQ Core permanece responsável por:

- identidade
- confiança
- autenticação
- permissões

SINQ Connect não deve criar uma autoridade paralela.

Até a v0.3.0 ambos os serviços permanecem restritos a localhost.

## Evolução

v0.1 - Foundation

v0.2 - Core Integration

v0.3 - Connection Management

v0.4 - USB / ADB

v0.5 - Discovery

v0.6 - Secure Wi-Fi

v0.7 - Reconnection

v0.8 - Sessions

v0.9 - Stability

v1.0 - Stable
## Arquitetura v0.4.0 - USB & ADB

A v0.4.0 adiciona o primeiro transporte fisico do SINQ Connect.

Fluxo principal:

Android -> USB/ADB -> SINQ Connect -> SINQ Core

O Core continua sendo a autoridade do sistema.
O Connect gerencia comunicacao, transporte e conexoes.
O acesso Android nesta fase utiliza ADB Reverse.

Proxima evolucao: v0.5.0 - Device Discovery.

## Arquitetura v0.5.0 - Device Discovery

A v0.5.0 adiciona a camada de descoberta normalizada de dispositivos ao SINQ Connect.

Fluxo de descoberta:

Android
-> USB/ADB
-> AdbService
-> DeviceDiscoveryService
-> API REST

Endpoint:

- GET /api/v1/discovery/devices

O DeviceDiscoveryService transforma dispositivos visiveis pelo ADB em uma representacao normalizada contendo:

- DeviceId;
- Name;
- Model;
- Product;
- Transport;
- Available;
- Authorized;
- ConnectionId;
- LastSeenAt.

Nesta fase, o serial ADB funciona como identidade estavel do dispositivo.

Quando existe uma conexao USB cujo DeviceId corresponde ao serial ADB, o Device Discovery associa o ConnectionId existente ao dispositivo descoberto.

A descoberta permanece observacional.

Ela nao registra conexoes, nao altera estados do ConnectionManager e nao substitui o UsbDeviceSyncService.

O SINQ Core continua sendo a autoridade para identidade, confianca, autenticacao e permissoes.

Na v0.5.0, Core e Connect continuam restritos a localhost.

Fluxo completo atual:

Android
-> USB/ADB
-> SINQ Connect
-> ConnectionManager / DeviceDiscoveryService
-> CoreClient
-> SINQ Core

A identidade estavel fornecida pelo Device Discovery prepara a integracao com consumidores como o SINQ Deck.

Proxima evolucao do Connect: v0.6.0 - Secure Wi-Fi.
