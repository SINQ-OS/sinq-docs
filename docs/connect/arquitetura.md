# Arquitetura — SINQ Connect

## Objetivo

O SINQ Connect fornece a infraestrutura de comunicação e conectividade entre o ecossistema SINQ e dispositivos externos.

O Connect não substitui o SINQ Core.

O Core permanece responsável por identidade, confiança, autenticação, permissões e decisões centrais.

## Arquitetura v0.1.0

A solução utiliza .NET 10 e está organizada em oito projetos:

1. `SINQ.Connect.Domain`
2. `SINQ.Connect.Contracts`
3. `SINQ.Connect.Application`
4. `SINQ.Connect.Infrastructure`
5. `SINQ.Connect.Transports`
6. `SINQ.Connect.Api`
7. `SINQ.Connect.UnitTests`
8. `SINQ.Connect.IntegrationTests`

## Solution

O SDK .NET 10 utilizado pelo projeto gerou a solução no formato moderno:

`SINQ.Connect.slnx`

Portanto, a implementação real utiliza `.slnx` em vez do `.sln` previsto originalmente.

## API local

O serviço utiliza:

`http://127.0.0.1:5071`

Endpoints disponíveis na v0.1.0:

- `GET /health`
- `GET /api/v1/version`
- `GET /api/v1/status`
- `GET /api/v1/connections`

## Connection Manager

A abstração `IConnectionManager` representa o gerenciamento de conexões.

A implementação inicial `ConnectionManager` fornece consulta das conexões conhecidas e contagem das conexões ativas.

Na v0.1.0 nenhuma conexão física é estabelecida ainda.

## Transportes

A interface `IConnectionTransport` estabelece a abstração inicial para os transportes.

Transportes concretos serão implementados nas próximas versões.

Transportes planejados:

- USB / ADB
- Wi-Fi
- WebSocket

## Integração com SINQ Core

A integração efetiva com o SINQ Core será iniciada na v0.2.0.

Endereço local planejado do Core:

`http://127.0.0.1:5070`

O Core não deve ser exposto diretamente à LAN para permitir comunicação com dispositivos.

## Segurança

Na v0.1.0 o SINQ Connect permanece restrito ao localhost.

As futuras conexões de rede deverão utilizar autenticação, confiança de dispositivo, autorização e criptografia antes de qualquer exposição à rede local.
