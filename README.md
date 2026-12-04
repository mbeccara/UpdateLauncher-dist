# UpdateLauncher

Esteira de manutencao para estacoes Windows. Roda como Administrador (ou SYSTEM, por
ferramenta de acesso remoto) e executa, em 6 etapas:

1. Servicos do Windows Update (e limpeza do cache, se necessario)
2. Atualizacao de aplicativos via winget
3. Windows Update (API nativa)
4. Fallback via Chocolatey para o que o winget nao conseguiu
5. Dell Command | Update (so em maquinas Dell)
6. Checagem de reinicio pendente

O script **nao reinicia a maquina**: so informa se ha reinicio pendente.

## Conteudo

| Arquivo | O que e |
|---|---|
| `UpdateLauncher-oneliner.ps1` | uma linha de PowerShell: grava o script (gzip + base64) em `C:\ProgramData\UpdateLauncher\UpdateLauncher.ps1` e o executa |

O arquivo e gerado por build; nao edite na mao. O `.gitattributes` desliga a conversao de
quebras de linha para que os bytes (e o hash) nunca mudem.

## Execucao (fixada em hash)

Em um PowerShell **como Administrador**, cole a linha abaixo. Ela baixa o one-liner, calcula
o SHA-256 dos bytes UTF-8 do texto e so executa se o hash bater:

```powershell
[Net.ServicePointManager]::SecurityProtocol=[Net.ServicePointManager]::SecurityProtocol -bor 3072;$u='https://raw.githubusercontent.com/mbeccara/UpdateLauncher-dist/v3.7.18/UpdateLauncher-oneliner.ps1';$h='ff2a8bf94e1633362471002d5efa43f5cfc87963eb066899098f351d8e902995';$w=New-Object Net.WebClient;$w.Encoding=[Text.Encoding]::UTF8;$t=$w.DownloadString($u);$c=-join([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes($t))|%{$_.ToString('x2')});if($c -ne $h){throw "SHA-256 nao confere: $c"};iex $t
```

Se o arquivo mudar, o hash muda e o comando aborta sem executar nada. A cada nova versao,
atualize o hash acima.

Para conferir o hash de uma copia local:

```powershell
(Get-FileHash .\UpdateLauncher-oneliner.ps1 -Algorithm SHA256).Hash
```

## Parametros

O one-liner roda o script sem parametros. Depois da primeira execucao, o script fica em
`C:\ProgramData\UpdateLauncher\UpdateLauncher.ps1` e pode ser chamado direto:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File C:\ProgramData\UpdateLauncher\UpdateLauncher.ps1 -AutoClean -NoClear
```

| Parametro | Efeito |
|---|---|
| `-ResetWU` | apaga o cache do Windows Update (`SoftwareDistribution`) na etapa 1 |
| `-NoReinstall` | desliga a desinstalacao/reinstalacao automatica de apps que o winget acusa como instalados por outra tecnologia |
| `-Force` | ignora as pre-checagens (espaco, bateria) e a trava de instancia unica |
| `-AllowServer` | permite rodar em Windows Server |
| `-AutoClean` | com pouco espaco em disco, tenta liberar antes de bloquear |
| `-NoClear` | nao limpa a tela no inicio |
| `-Ascii` | forca barras e caixas em ASCII puro (tem prioridade sobre `-Blocks`) |
| `-Blocks` | forca barras com blocos Unicode mesmo em terminais nao detectados |
| `-MinFreeGB N` | espaco livre minimo no disco do sistema (padrao 10) |
| `-MinBatteryPct N` | carga minima de bateria em notebook fora da tomada (padrao 30) |
| `-LogRetentionDays N` | dias de retencao dos logs (padrao 30; 0 = nao apaga) |

## Saidas

Tudo fica em `C:\ProgramData\UpdateLauncher\Logs` (se nao der para criar, em
`%TEMP%\UpdateLauncher\Logs`):

| Arquivo | Conteudo |
|---|---|
| `update_AAAAMMDD_HHMMSS.log` | log completo da execucao |
| `dcu_AAAAMMDD_HHMMSS.log` | log do Dell Command \| Update |
| `last_run.json` | resumo da ultima execucao (data, host, versao, codigo, status, duracao, resultado de cada etapa, BitLocker, espaco livre, caminho do log) |
| `historico.csv` | uma linha por execucao, separado por `;` (mantem as ultimas ~300) |
| `wu_state.txt` | KBs que pediram reinicio, para nao repetir a instalacao antes do reboot |
| `launcher.lock` | trava de instancia unica (expira em 6 h) |

No fim, o script imprime (e grava no log) uma linha para coleta automatica:

```
UL_RESULT|<computador>|codigo=<n>|<status>|<min>min|winget=...|wu=...|dell=...|reboot=...|bitlocker=...
```

## Codigos de saida

| Codigo | Significado |
|---|---|
| 0 | OK |
| 1 | sem privilegio de Administrador |
| 2 | concluido, com reinicio pendente |
| 3 | bloqueado pelas pre-checagens (pouco espaco, bateria baixa) |
| 4 | concluido com falhas em alguma etapa |
| 5 | ja existe outra instancia em execucao |
| 6 | Windows Server (use `-AllowServer`) |

Apos o one-liner, o codigo fica em `$LASTEXITCODE`.
