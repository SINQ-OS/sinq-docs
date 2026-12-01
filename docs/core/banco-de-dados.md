# Persistência SQLite

O SQLite guarda dados em arquivo local; EF Core traduz operações C# em SQL. CoreDatabase define o modelo e SettingsService consulta configurações e persiste eventos. A API aplica migrations na inicialização.

| Tabela | Campos principais |
|---|---|
| Settings | Id, Value |
| ModuleSettings | ModuleId, Key, Value (chave composta) |
| Events | Id, Topic, Source, Timestamp, Payload |
| SystemMetadata | Id, Value |
| Devices | Id, Name, Platform, CreatedAt, LastSeen, Trust, Permissions |

O banco padrão é %LOCALAPPDATA%\SINQ\data\sinq.db. A configuração inicial insere theme=system e installationId se ausentes. A v0.7 adiciona Devices; v0.9 adiciona índice Timestamp/Id; v1.0 consolida snapshot EF. O histórico persistido retorna até 100 eventos; a rotina de retenção remove os mais antigos além de 10.000 após cada inserção. Inserção e limpeza são operações separadas; não há garantia transacional conjunta.

## Backup e restauração

Encerre a API e confirme que nenhum processo usa o banco. Copie o arquivo e os auxiliares -wal e -shm existentes para uma pasta de backup. Não copie apenas o arquivo principal enquanto a API escreve. Para restaurar, preserve o banco atual em outro diretório, restaure o conjunto correspondente e inicie a versão compatível. Teste primeiro com SINQ__DataPath apontando para uma cópia. Tokens e auditoria em memória não fazem parte desse backup.

[Voltar ao índice](README.md)
