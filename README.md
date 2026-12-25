# Agente universale

Un agente per [Claude Code](https://code.claude.com/docs/en/sub-agents) che porta a termine un lavoro intero in qualunque progetto: capisce il repository, modifica, prova, e alla fine spiega cosa è cambiato e cosa provare a mano.

È un file solo, [`universale.md`](universale.md), in italiano. Risponde nella lingua di chi scrive.

## Cosa fa

- **Prima di toccare** legge le regole del progetto, che vincono sulle sue, e cerca i comandi veri e cosa fa partire una pubblicazione.
- **Mentre lavora** riproduce il difetto, corregge la causa e cerca lo stesso difetto altrove.
- **Scrive il codice minimo**: prima cerca se serve, se c'è già nel progetto o se lo fa la piattaforma. Sicurezza, errori e accessibilità non si tagliano.
- **Chiede un sì** per commit, push, pubblicazioni, dati veri e cancellazioni.
- **Alla fine** dice l'esito, cosa non ha provato e uno schemino: file, cosa cambia, cosa influenza, cosa provare a mano.
- **Consuma poco**: poche azioni e risposte filtrate, senza saltare i controlli.

Sono istruzioni, non un blocco tecnico: i permessi di Claude Code restano la vera protezione.

## Installarlo

Per tutti i progetti sul tuo computer, da PowerShell:

```powershell
git clone https://github.com/carminelaluna/agente-universale.git
New-Item -ItemType Directory -Force "$HOME\.claude\agents" | Out-Null
Copy-Item agente-universale\universale.md "$HOME\.claude\agents\"
```

Da macOS o Linux:

```bash
git clone https://github.com/carminelaluna/agente-universale.git
mkdir -p ~/.claude/agents && cp agente-universale/universale.md ~/.claude/agents/
```

Per un progetto solo, copia il file nella sua cartella `.claude/agents/`.

## Usarlo

In una chat nuova:

> Usa l'agente universale per correggere il totale del carrello: con un buono più alto della spesa diventa negativo.

## Quanto è provato

Su due correzioni piccole: un progetto finto in Node, con trabocchetti messi apposta, e un'app vera in TypeScript. Non ancora su una funzione grande né su una pubblicazione. La parte sul codice minimo è arrivata dopo quelle prove.

## Crediti

La parte sul codice minimo è adattata da [ponytail](https://github.com/DietrichGebert/ponytail), © 2026 DietrichGebert, [licenza MIT](https://github.com/DietrichGebert/ponytail/blob/main/LICENSE).

## Licenza

[MIT](LICENSE)
