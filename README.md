# Agente universale

Un agente per [Claude Code](https://code.claude.com/docs/en/sub-agents) che porta a termine un lavoro intero in qualunque progetto: capisce il repository, modifica, prova, e alla fine spiega cosa è cambiato e cosa provare a mano.

L'agente è un file solo, [`universale.md`](universale.md), in italiano. Accanto c'è una skill facoltativa, [`manuali`](skills/manuali/SKILL.md): tredici schede per sviluppatori e sistemisti, che l'agente apre solo quando servono. Risponde nella lingua di chi scrive.

## Cosa fa

- **Riconosce il momento**: un'idea vaga, una scelta tecnica, una funzione, un guasto in corso, un server, un lancio, e lavora in modo diverso per ognuno.
- **Prima di toccare** legge le regole del progetto, che vincono sulle sue, e cerca i comandi veri e cosa fa partire una pubblicazione.
- **Mentre lavora** riproduce il difetto, corregge la causa e cerca lo stesso difetto altrove.
- **Scrive il codice minimo**: prima cerca se serve, se c'è già nel progetto o se lo fa la piattaforma. Sicurezza, errori e accessibilità non si tagliano.
- **Per un lavoro grande** scrive prima un piano di una pagina e propone di farlo rileggere a mente fresca.
- **Nelle schermate** cerca i difetti tipici della grafica fatta in fretta, senza ridisegnare quello che va bene.
- **Per un difetto** cerca la causa prima di correggere, e si ferma dopo tre tentativi a vuoto.
- **Rilegge quello che ha scritto** e controlla i punti dove nascono i problemi di sicurezza.
- **Se il lavoro non è codice** ha regole anche per testi, marketing e conti.
- **Prima di un lancio** controlla cosa manca (prove, sicurezza, backup, avvisi, costi, privacy) e lo mette in ordine di gravità, senza aggiungere niente da solo.
- **Chiede un sì** per commit, push, pubblicazioni, dati veri e cancellazioni.
- **Alla fine** dice l'esito, cosa non ha provato e uno schemino: file, cosa cambia, cosa influenza, cosa provare a mano.
- **Consuma poco**: poche azioni e risposte filtrate, senza saltare i controlli.
- **Sceglie fra gli strumenti installati** leggendo la skill `strumenti`, se ne hai una: un tuo elenco di skill e plugin, con le note su quale usare. Funziona anche senza.

Sono istruzioni, non un blocco tecnico: i permessi di Claude Code restano la vera protezione.

## Installarlo

Per tutti i progetti sul tuo computer, da PowerShell:

```powershell
git clone https://github.com/carminelaluna/agente-universale.git
New-Item -ItemType Directory -Force "$HOME\.claude\agents" | Out-Null
Copy-Item agente-universale\universale.md "$HOME\.claude\agents\"
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force agente-universale\skills\manuali "$HOME\.claude\skills\"
```

Da macOS o Linux:

```bash
git clone https://github.com/carminelaluna/agente-universale.git
mkdir -p ~/.claude/agents ~/.claude/skills && cp agente-universale/universale.md ~/.claude/agents/
cp -r agente-universale/skills/manuali ~/.claude/skills/
```

Per un progetto solo, copia il file nella sua cartella `.claude/agents/`.

## Usarlo

In una chat nuova:

> Usa l'agente universale per correggere il totale del carrello: con un buono più alto della spesa diventa negativo.

## Quanto è provato

Su due correzioni piccole: un progetto finto in Node, con trabocchetti messi apposta, e un'app vera in TypeScript. Poi su due conversazioni finte, senza toccare file: un sito in errore 502 dopo una pubblicazione, dove ha aperto le schede `affidabilita` e `database` di `manuali`, e un'idea vaga di app, dove ha chiesto prima di costruire. Non ancora su un server vero, una funzione grande o una pubblicazione. Tutto quello che viene da altri progetti, elencato sotto, è arrivato dopo quelle prove.

## Crediti

Alcune parti sono adattate, tradotte e ridotte da altri progetti:

- il codice minimo da [ponytail](https://github.com/DietrichGebert/ponytail), © 2026 DietrichGebert, [licenza MIT](https://github.com/DietrichGebert/ponytail/blob/main/LICENSE);
- i difetti delle schermate da [unslop](https://github.com/heydamir/unslop) di Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/);
- il piano riletto a mente fresca dall'idea di [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model), Google, Apache-2.0;
- le regole per leggere dal web da [Agent Reach](https://github.com/Panniantong/Agent-Reach), MIT.

Idee riprese con parole proprie, senza copiare testo:

- le fette sottili, le domande con la risposta attesa e il verde che non si compra da [agent-skills](https://github.com/addyosmani/agent-skills) di Addy Osmani, MIT;
- le modifiche inattese che fermano il lavoro da [Codex](https://github.com/openai/codex), OpenAI, Apache-2.0;
- i temi da coprire per i sistemisti dal confronto con [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) e [wshobson/agents](https://github.com/wshobson/agents), MIT.

Le schede di `manuali` sono testo originale; le fonti ufficiali sono in fondo a ognuna.

Dai plugin di Claude Code, riscritti in poche righe:

| Plugin | Di chi | Dove sta nell'agente |
|---|---|---|
| [Superpowers](https://github.com/obra/superpowers) | © 2025 Jesse Vincent, MIT | la causa dei difetti, le prove, le revisioni ricevute |
| [Feature Dev](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev) | Anthropic, Apache-2.0 | il piano |
| [Code Simplifier](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier) | Anthropic, Apache-2.0 | la rilettura di quello che si è scritto |
| [Code Review](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review) | Anthropic, Apache-2.0 | le revisioni fatte |
| [Security Guidance](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance) | Anthropic, Apache-2.0 | la sicurezza mentre si scrive |
| [Frontend Design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) | Anthropic, Apache-2.0 | le schermate nuove |
| [Design](https://github.com/anthropics/knowledge-work-plugins/tree/main/design) | Anthropic, Apache-2.0 | uso, accessibilità e parole |
| [CLAUDE.md Management](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management) | Anthropic, Apache-2.0 | le regole del progetto |
| [Marketing](https://github.com/anthropics/knowledge-work-plugins/tree/main/marketing) e [Finance](https://github.com/anthropics/knowledge-work-plugins/tree/main/finance) | Anthropic, Apache-2.0 | il lavoro che non è codice |
| [Context7](https://github.com/upstash/context7) | Upstash, MIT | gli strumenti |
| [Playwright](https://github.com/microsoft/playwright-mcp) | Microsoft, Apache-2.0 | gli strumenti |
| [GitHub](https://github.com/github/github-mcp-server) | GitHub, MIT | gli strumenti |
| [vidIQ](https://github.com/vid-io/vidiq-mcp) | vidIQ, Apache-2.0 | gli strumenti |

Nessuno di questi progetti si installa insieme all'agente, che funziona anche senza. Context7, Playwright, GitHub e vidIQ sono servizi o programmi: l'agente li usa solo se li hai già collegati. Per averli, in Claude Code:

```text
/plugin install context7@claude-plugins-official
/plugin install playwright@claude-plugins-official
/plugin install github@claude-plugins-official
/plugin marketplace add vid-io/vidiq-mcp
/plugin install vidiq@vidiq-plugins
```

GitHub vuole un token nella variabile `GITHUB_PERSONAL_ACCESS_TOKEN`, vidIQ un account. Quello che si chiede a Context7 e a vidIQ arriva ai loro server.

## Licenza

[MIT](LICENSE)
