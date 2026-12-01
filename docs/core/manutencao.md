# Manutenção e publicação

Antes de atualizar, encerre a API, faça backup do banco e confira git status. Use branch de trabalho, revise alterações, compile e teste. Após merge e CI, crie tag e release. Não inclua artifacts, banco ou segredos no Git.

```powershell
cd D:\dev\SINQ\sinq-core
& .\scripts\publish-windows.ps1
$zip = "$env:USERPROFILE\Downloads\SINQ-Core-v1.0.0-win-x64.zip"
Compress-Archive -Path .\artifacts\win-x64\* -DestinationPath $zip -Force
$hash = (Get-FileHash $zip -Algorithm SHA256).Hash.ToLower()
"$hash  $(Split-Path $zip -Leaf)" | Set-Content "$zip.sha256" -Encoding ASCII
```

A publicação self-contained inclui o runtime; não é um instalador. Preserve todos os arquivos juntos. O pacote oficial tem 357 entradas e 49,24 MiB. Um rebuild pode produzir hash diferente; compare o download oficial com seu checksum publicado.

| Sintoma | Ação |
|---|---|
| MSB3026/3027/3021 | Encerre o processo Core que bloqueia DLLs; republique. |
| CS0029 no teste WebSocket | Na v0.6, converta AuthenticationHeaderValue em string com ToString(). |
| 401/403 | Confira validade e permissões do token; não imprima o segredo. |
| 429 | Aguarde a janela de limitação; não repita em loop. |
| Conexão recusada | Confira processo, porta 5070 e inicialização. |
| BOM em README | Leia Base64 da API e grave UTF-8 sem BOM. |
| Aviso LF/CRLF | Normalização de quebras de linha; revise diff. |

Para diagnóstico, consulte /health, /api/v1/system/health e /api/v1/system/diagnostics. CPU é tempo acumulado, não porcentagem instantânea. Não apague o banco para resolver um problema sem backup.

[Voltar ao índice](README.md)
