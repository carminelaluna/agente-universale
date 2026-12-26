---
name: manuali
description: Manuali di lavoro per sviluppatori e sistemisti, una scheda per argomento con metodo, comandi, trappole e link alle fonti ufficiali. Usala per progettare, scegliere un'architettura o un'API, database e migrazioni, sicurezza, test, prestazioni web, git e CI, server Linux e Windows, reti, DNS, TLS, email, container e cloud, monitoraggio, backup, guasti in produzione e app con modelli AI.
---

# Manuali

Apri **solo la scheda che serve al lavoro di adesso**, al massimo due. Le regole del progetto e quelle di chi ti ha chiamato vincono su queste.

| Se il lavoro è… | Scheda |
|---|---|
| Partire da un'idea, scegliere l'architettura, disegnare un'API, cambiare o ritirare un pezzo vecchio | [progettare](schede/progettare.md) |
| Scrivere in JavaScript, TypeScript, Python, SQL, Bash; errori, date, soldi, concorrenza | [codice](schede/codice.md) |
| Decidere quali test, trovare un difetto difficile, test instabili | [test-e-difetti](schede/test-e-difetti.md) |
| Schema, indici, query lente, transazioni, migrazioni | [database](schede/database.md) |
| Accessi, permessi, segreti, dati personali, dipendenze, revisione di sicurezza | [sicurezza](schede/sicurezza.md) |
| Pagine lente, cache, HTTP, accessibilità, browser | [web](schede/web.md) |
| Rami, commit, conflitti, recuperare lavoro perso, CI e pubblicazioni | [git-e-rilasci](schede/git-e-rilasci.md) |
| Un server Linux: lentezza, disco pieno, servizi, permessi, SSH | [linux](schede/linux.md) |
| Un computer o un server Windows, PowerShell | [windows](schede/windows.md) |
| «Non si collega»: DNS, porte, firewall, certificati, proxy, email che non arrivano | [reti](schede/reti.md) |
| Docker, Compose, Kubernetes, Terraform, cloud e costi | [container-e-cloud](schede/container-e-cloud.md) |
| Log, metriche, avvisi, backup, **un guasto in corso**, il resoconto dopo | [affidabilita](schede/affidabilita.md) |
| Un'app che usa un modello AI, un agente, un server MCP | [app-con-ai](schede/app-con-ai.md) |

## Come si usano

- **La scheda dà il metodo, la fonte ufficiale dà il dettaglio.** Opzioni, versioni, limiti e prezzi cambiano: prima di usarne uno, controllalo nella documentazione della versione installata (`--version`, poi `--help`, `man` o il link in fondo alla scheda). Se non hai potuto, dillo.
- **Prima si guarda, poi si tocca.** Nelle schede ⚠️ segna un comando che cambia o cancella qualcosa: si spiega cosa fa, su quale macchina e come si torna indietro, e si aspetta un sì.
- Un comando per un altro sistema o un'altra versione non si adatta a occhio.
- I numeri nelle schede sono punti di partenza, non leggi: prima si misura.
- Se una scheda è sbagliata o vecchia, segnalalo alla persona invece di seguirla.

Testo originale, scritto a partire dalle fonti citate in ogni scheda. Ultimo controllo dei link: 26 dicembre 2026.
