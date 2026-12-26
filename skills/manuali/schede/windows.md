# Windows e PowerShell

Prima: `$PSVersionTable.PSVersion`. **Windows PowerShell 5.1** e **PowerShell 7** sono due programmi diversi: `&&`, `||`, `?:` e `??` esistono solo nel 7.

## Guardare
| Domanda | Comando |
|---|---|
| Chi ha consumato più processore da quando è partito | `Get-Process \| Sort-Object CPU -Descending \| Select-Object -First 10` |
| Chi usa la porta 3000 | `Get-NetTCPConnection -LocalPort 3000 \| Select-Object State,OwningProcess` |
| Servizi | `Get-Service nome`, e per l'avvio `Get-CimInstance Win32_Service -Filter "Name='nome'"` |
| Errori recenti | `Get-WinEvent -FilterHashtable @{LogName='System';Level=1,2;StartTime=(Get-Date).AddDays(-1)}` |
| Spazio | `Get-Volume` |
| Rete | `Test-NetConnection host -Port 443`, `Resolve-DnsName nome` |
| Accensioni e arresti | registro System, eventi 41, 1074, 6008 |

## Trappole
- `>` e `Out-File` in 5.1 scrivono UTF-16, `Set-Content` nella codifica del sistema: indica sempre `-Encoding`. Con `utf8`, la 5.1 aggiunge il BOM, che rompe alcuni programmi.
- Le cmdlet proseguono dopo un errore: `-ErrorAction Stop`, o `$ErrorActionPreference = 'Stop'` in testa allo script. Per i programmi esterni si guarda `$LASTEXITCODE`.
- Un filtro con un solo risultato non è una lista: `@( … )`.
- `$null` va a sinistra: `$null -eq $x`.
- Percorsi con parentesi quadre: `-LiteralPath`.
- Fine riga CRLF: rompe gli script Bash. Un `.gitattributes` con `*.sh text eol=lf`.
- Nomi dei file: maiuscole e minuscole uguali su Windows, diverse su Linux. Un'importazione che qui funziona può rompersi in CI.
- `npm` che non trova uno script `.ps1` o lo blocca: criteri di esecuzione. Guarda `Get-ExecutionPolicy -List`; non abbassarli per tutta la macchina, usa `npm.cmd` o un ambito limitato.

## Cambiare qualcosa
- ⚠️ `Remove-Item -Recurse`, `Stop-Process`, `Set-Service`: prima con `-WhatIf`.
- ⚠️ Registro di sistema: esporta la chiave prima (`reg export`).
- Solo i comandi che lo richiedono si eseguono da amministratore.
- Programmi con `winget`, così si aggiornano e si ritrovano. Niente script scaricati ed eseguiti senza leggerli.
- Lavori pianificati: percorsi completi, cartella di lavoro impostata, uscita su file, utente col minimo dei permessi.
- Defender e firewall non si spengono per far funzionare qualcosa: si aggiunge la regola precisa.

## Strumenti ed errori duri
Sysinternals: Process Explorer (chi tiene aperto un file), Process Monitor (cosa cerca e non trova), Autoruns (cosa parte da solo). File di sistema: ⚠️ `DISM /Online /Cleanup-Image /RestoreHealth`, poi `sfc /scannow`.

Per sviluppare con strumenti Linux: WSL 2, con i file **dentro** WSL (`~`), non in `/mnt/c`, dove tutto è molto più lento.

## Fonti
[PowerShell](https://learn.microsoft.com/en-us/powershell/) · [Windows Server](https://learn.microsoft.com/en-us/windows-server/) · [Sysinternals](https://learn.microsoft.com/en-us/sysinternals/)
