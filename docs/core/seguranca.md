# Segurança local

LocalSecurity valida o segredo administrativo e tokens Bearer. Os hashes SHA-256 são comparados em tempo constante; o segredo original não é gravado pelo serviço. O administrador tem acesso amplo. Tokens comuns expiram em uma hora, são revogáveis e ficam apenas em memória. Reiniciar o processo invalida os tokens emitidos e códigos pendentes.

Permissões disponíveis: core.read, system.read, settings.read, settings.write, modules.read, events.read, events.subscribe, connections.read e devices.read. Aprovação de dispositivos permite apenas core.read, system.read, settings.read, events.subscribe e devices.read.

## Pareamento

1. Administrador registra dispositivo (pending).
2. Administrador aprova permissões (trusted).
3. Administrador cria código de uso único, 32 caracteres hexadecimais, válido por cinco minutos.
4. Cliente troca código por token vinculado ao dispositivo.
5. Cliente envia heartbeat próprio. O estado online depende de heartbeat nos últimos 90 segundos.
6. Administrador revoga dispositivo; permissões e último heartbeat são limpos, tokens e códigos associados são cancelados.

## Limites e auditoria

Até 128 grants e 128 códigos pendentes. Há limites globais independentes de 30 tentativas de autenticação inválida e 30 trocas por minuto. A auditoria mantém até 200 registros em memória. Requisições com Origin são rejeitadas, inclusive clientes de navegador.

Não há TLS, descoberta de rede, renovação persistente de credenciais, isolamento de eventos por dispositivo ou auditoria durável. O acesso a devices.read permite listar outros dispositivos. Não trate o bloqueio de Origin como proteção completa. Use somente localhost; não publique a porta nem compartilhe tokens.

[Voltar ao índice](README.md)
