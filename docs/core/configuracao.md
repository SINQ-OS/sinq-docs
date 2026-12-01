# Configuração do Core

O Core é um processo local, não uma aplicação gráfica. O endereço padrão é http://127.0.0.1:5070. Não altere para uma interface de rede.

| Variável | Finalidade |
|---|---|
| SINQ__AdminToken | Segredo administrativo obrigatório desde v0.6.0; use 32 bytes aleatórios em Base64. |
| SINQ__DataPath | Caminho completo opcional do arquivo SQLite. |

## Iniciar pelo executável

```powershell
$bytes = New-Object byte[] 32
$rng = [Security.Cryptography.RandomNumberGenerator]::Create()
try { $rng.GetBytes($bytes) } finally { $rng.Dispose() }
$env:SINQ__AdminToken = [Convert]::ToBase64String($bytes)
cd D:\dev\SINQ\sinq-core\artifacts\win-x64
.\SINQ.Core.Api.exe
```

O segredo fica no ambiente do processo; não o coloque em Git, logs ou capturas. Para testar endpoints protegidos, use outro terminal com o mesmo segredo configurado de forma privada, ou inicie o processo filho a partir da sessão que contém o segredo. Encerre com Ctrl+C e remova a variável quando terminar.

## Configuração funcional

O tema aceita system, light e dark. O diretório modules, relativo à raiz de conteúdo, contém manifestos JSON; descobrir um manifesto não executa um plugin. O Core não oferece interface gráfica de configuração nesta versão.

[Voltar ao índice](README.md)
