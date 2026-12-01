# WebSocket e eventos

WebSocket mantém uma conexão bidirecional aberta, ao contrário de uma consulta HTTP isolada. O cliente nativo conecta a ws://127.0.0.1:5070/ws com Bearer administrativo ou events.subscribe. O protocolo é 1.

| Mensagem | Direção | Conteúdo |
|---|---|---|
| hello | Servidor → cliente | type, version, sessionId, deviceId (nulo para admin) |
| ping | Cliente → servidor | {"type":"ping","version":1} |
| pong | Servidor → cliente | {"type":"pong","version":1} |
| event | Servidor → cliente | type, version, data (envelope do evento) |
| error | Servidor → cliente | type, version, code (invalid_json ou invalid_message) |

O envelope contém id, topic, source, timestamp e payload. Exemplos: core.started, module.registered, settings.changed, device.registered, device.approved e device.revoked. O Event Bus interno mantém até 100 eventos e permite assinatura exata ou wildcard *. Falhas de assinantes são isoladas; publicações concorrentes podem intercalar.

SocketHub usa até 16 conexões, fila de 64 mensagens por sessão, mensagens de texto de até 16 KiB, timeout de leitura de 60 s, envio de 5 s e keepalive de 20 s. Envie ping de aplicação periodicamente (por exemplo, a cada 30 s). Heartbeat de dispositivo é separado do ping. Não há confirmação de entrega nem replay automático; dropped não conta toda mensagem perdida. Não há execução remota de comandos.

No teste final: hello v1, pong v1, accepted=1, received=1, sent=2, active=0, dropped=0. Isso valida a sessão administrativa local, não a rede externa.

[Voltar ao índice](README.md)
