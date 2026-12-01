# Instalação e configuração no Windows

[Voltar](README.md)

## Requisitos

Git, GitHub CLI (opcional), PowerShell, SDK .NET 10.0.404 (base registrada), Windows x64. Node e pnpm são destinados a interfaces futuras, não são necessários para compilar o Core. SQLite é fornecido pelas dependências NuGet.

## Preparar o código

```powershell
cd D:\dev
New-Item -ItemType Directory -Force SINQ
cd SINQ
git clone https://github.com/SINQ-OS/sinq-core.git
cd sinq-core
dotnet --info
dotnet restore SINQ.Core.sln
dotnet build SINQ.Core.sln -c Release
dotnet test SINQ.Core.sln -c Release
```

## Executar (v0.6 em diante)

```powershell
$bytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try { $rng.GetBytes($bytes) } finally { $rng.Dispose() }
$env:SINQ__AdminToken = [Convert]::ToBase64String($bytes)
dotnet run --project src/SINQ.Core.Api --no-launch-profile -c Release
```

Em outro terminal, `Invoke-RestMethod http://127.0.0.1:5070/health` verifica a disponibilidade. Endpoints protegidos exigem Authorization: Bearer com o segredo administrativo ou token autorizado. Não registre nem compartilhe segredos. Encerre com Ctrl+C. O banco padrão é `%LOCALAPPDATA%\SINQ\data\sinq.db`; SINQ__DataPath permite sobrescrever a localização. Faça backup com a API encerrada, incluindo arquivos auxiliares SQLite existentes. Não exponha a porta à rede.

## Atualizações

Faça git pull, backup, branch de trabalho, aplique o patch, compile, teste e revise git diff antes do commit. Publique a tag somente após CI e validação manual. A v1.0.0 foi validada e publicada. Consulte a [release oficial](https://github.com/SINQ-OS/sinq-core/releases/tag/v1.0.0).
