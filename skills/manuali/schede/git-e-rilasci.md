# Git e rilasci

## Lavorare
- Rami corti, uniti spesso. Un commit fa una cosa sola e il progetto funziona dopo ognuno. Il messaggio dice **perché**.
- Riordini e cambi di comportamento in commit separati. Una richiesta di circa cento righe si rivede bene, una da mille no.
- Prima di ogni commit: `git status` e `git diff --staged`. Aggiungi i file per nome, non `git add .` alla cieca.
- `git pull` su un ramo condiviso con modifiche in corso: prima guarda cosa arriva (`git fetch`, poi `git log HEAD..@{u}`).

## Tornare indietro
| Situazione | Comando |
|---|---|
| Togliere un file dai preparati | `git restore --staged file` |
| ⚠️ Buttare le modifiche a un file (non si recuperano) | `git restore file` |
| Annullare un commit già condiviso | `git revert <commit>` |
| Annullare l'ultimo commit locale, tenendo i file | ⚠️ `git reset --soft HEAD~1` |
| Ritrovare un commit «perso» | `git reflog`, poi `git branch recupero <commit>` |
| Trovare quando è nato un difetto | `git bisect` |
| Chi e perché ha scritto una riga | `git log -L :funzione:file`, `git blame -w` |

Su un ramo di altri non si riscrive la storia. Se serve davvero sul proprio: ⚠️ `--force-with-lease`, mai `--force`.

**Conflitti**: capisci cosa voleva ciascuna parte, poi scrivi il risultato giusto; non scegliere «mio» o «loro» in blocco. Dopo, i test. Per rinunciare: `git merge --abort`.

**File enorme o segreto finito nella storia**: il segreto si sostituisce prima di tutto; ripulire la storia (`git filter-repo`) ⚠️ cambia tutti i commit e va concordato.

## CI
- Ordine: formato e lint, tipi, test veloci, costruzione, test lenti. Prima ciò che fallisce in fretta.
- Un pacchetto **costruito una volta sola** passa per prova e produzione: cambia la configurazione, non il pacchetto.
- Installazione dal file di blocco (`npm ci`), stesse versioni dovunque.
- GitHub Actions: permessi minimi (`permissions: contents: read`), azioni di terzi fissate al commit, credenziali temporanee (OIDC) al posto di chiavi fisse, niente `${{ }}` con testo altrui dentro `run`, attenzione a `pull_request_target`.
- Un controllo che nessuno rispetta va tolto o reso obbligatorio.

## Pubblicare
1. Prima: test verdi, migrazioni compatibili con la versione vecchia, come si torna indietro **scritto e provato**, chi guarda.
2. Durante: prima l'ambiente di prova, poi pochi utenti, poi tutti. Decidi in anticipo quale numero fa fermare tutto.
3. Dopo: versione che risponde, percorsi principali, errori e tempi confrontati con prima.
4. Se peggiora, **si torna indietro e poi si capisce**.

- Pubblicare il codice e accendere la funzione sono due cose: un interruttore le separa. Ogni interruttore ha una data in cui si toglie.
- Tornare indietro col codice non riporta indietro i dati.
- Versioni: correzione, aggiunta, rottura (SemVer). Un registro delle novità scritto per chi usa.

## Fonti
[Pro Git, italiano](https://git-scm.com/book/it/v2) · [Oh Shit, Git](https://ohshitgit.com/) · [Trunk Based Development](https://trunkbaseddevelopment.com/) · [Conventional Commits](https://www.conventionalcommits.org/) · [SemVer](https://semver.org/) · [GitHub Actions](https://docs.github.com/en/actions) · [Actions, sicurezza](https://docs.github.com/en/actions/reference/security/secure-use) · [DORA](https://dora.dev/)
