# Arquitetura — SINQ Connect

## Objetivo

O SINQ Connect fornece a infraestrutura de comunicação e conectividade entre o ecossistema SINQ e dispositivos externos.

O Connect não substitui o SINQ Core.

O Core permanece responsável por identidade, confiança, autenticação, permissões e decisões centrais.

## Estrutura da solução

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

O projeto utiliza o formato moderno de solução do .NET:

`SINQ.Connect.slnx`

## Serviços locais

SINQ Core:

`http://127.0.0.1:5070`

SINQ Connect:

`http://127.0.0.1:5071`

Ambos permanecem restritos ao localhost.

## API do Connect

Endpoints básicos:

- `GET /health`
- `GET /api/v1/version`
- `GET /api/v1/status`
- `GET /api/v1/connections`

Endpoints de integração com o Core introduzidos na v0.2.0:

- `GET /api/v1/core`
- `GET /api/v1/core/health`
- `GET /api/v1/core/version`

## Connection Manager

A abstração `IConnectionManager` representa o gerenciamento de conexões.

A implementação inicial `ConnectionManager` fornece consulta das conexões conhecidas e contagem das conexões ativas.

O gerenciamento completo do ciclo de vida das conexões será desenvolvido na v0.3.0.

## Integração com SINQ Core

A integração efetiva com o SINQ Core foi introduzida na v0.2.0.

A camada Application define:

- `ICoreClient`
- `CoreHealthSnapshot`
- `CoreVersionSnapshot`

A camada Infrastructure implementa:

- `CoreClient`
- `CoreClientOptions`

A camada Contracts expõe:

- `CoreHealthResponse`
- `CoreVersionResponse`

Fluxo:

`SINQ.Connect.Api`

→ `ICoreClient`

→ `CoreClient`

→ `SINQ Core REST API`

## Isolamento de falhas

SINQ Core e SINQ Connect são processos independentes.

Uma indisponibilidade temporária do Core não deve encerrar o Connect.

O Connect informa o estado do Core e continua disponibilizando sua própria API.

Quando o Core volta a ficar disponível, novas consultas conseguem detectar sua recuperação sem reiniciar o Connect.

## Transportes

A interface `IConnectionTransport` estabelece a abstração para transportes.

Transportes concretos planejados:

- USB / ADB
- Wi-Fi
- WebSocket

A primeira implementação física está planejada para a v0.4.0 com USB / ADB.

## Segurança

SINQ Core continua sendo a autoridade central de segurança.

O Connect não cria um sistema independente de identidade ou autorização.

O Core não deve ser exposto diretamente à LAN.

As futuras conexões de rede deverão utilizar confiança de dispositivo, autenticação, autorização e criptografia antes da exposição à rede local.
