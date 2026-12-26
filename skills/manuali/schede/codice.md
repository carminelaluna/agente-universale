# Codice: trappole che tornano sempre

## In ogni linguaggio
- **Soldi**: interi in centesimi o decimali esatti, mai numeri con la virgola mobile. L'arrotondamento in un punto solo.
- **Date**: si salvano in UTC, si mostrano nel fuso di chi guarda. Una data senza ora (compleanno, scadenza) non è un istante: non convertirla. Un giorno non dura sempre 24 ore.
- **Testo**: UTF-8 ovunque. Lunghezza in byte, in codici e in caratteri visibili sono tre numeri diversi. I nomi di persona non seguono regole.
- **Errori**: si gestiscono dove si sa cosa fare, altrimenti si lasciano salire aggiungendo il contesto. Mai un `catch` vuoto.
- **Concorrenza**: «leggo, controllo, scrivo» si rompe con due richieste insieme. Serve un vincolo del database, una scrittura atomica o un blocco.
- **Risorse**: file, connessioni e timer si chiudono anche quando qualcosa va storto (`with`, `finally`, `using`).
- **Input**: si convalida al confine, una volta, e dentro si usano tipi già sicuri.

## JavaScript e TypeScript
- `strict` acceso. `unknown` al posto di `any` per ciò che arriva da fuori: i tipi non esistono quando il programma gira, quindi serve una convalida vera.
- Una promessa senza `await` perde l'errore. `forEach` non aspetta le funzioni `async`: `for…of` in fila, `Promise.all` insieme, con un limite se sono tante.
- `sort()` senza confronto ordina i numeri come testo. `||` sostituisce anche `0` e `""`: spesso serve `??`.
- `fetch` non fallisce per un 404 o un 500: si controlla `response.ok`. E non ha un tempo massimo: `AbortSignal.timeout()`.
- React: non copiare nello stato ciò che si calcola; un effetto serve a parlare con l'esterno e si ripulisce; la chiave di un elenco è un id stabile, non la posizione.

## Python
- Un ambiente virtuale per progetto e versioni bloccate. Mai `pip` nel Python di sistema.
- Un valore predefinito modificabile (`def f(x=[])`) è condiviso fra le chiamate.
- `except Exception: pass` nasconde i guasti. Si prende l'eccezione precisa.
- `datetime.now(timezone.utc)`, non `datetime.utcnow()`, che non porta il fuso.
- `subprocess.run([...], check=True)` con una lista, senza `shell=True`.
- In `asyncio` una chiamata lenta normale ferma tutto: va in un thread.

## SQL
Parametri, mai testo incollato. `NULL` non è uguale a niente, nemmeno a sé stesso: `NOT IN` con un `NULL` dentro non restituisce righe. Il resto in [database](database.md).

## Bash
- `set -euo pipefail` in testa, sapendo che `-e` non scatta dentro un `if` o prima di `&&`.
- **Virgolette attorno a ogni variabile**: `"$file"`. `--` prima dei nomi che arrivano da fuori.
- ⚠️ `rm -rf "$DIR/"` con `DIR` vuota punta alla radice: `"${DIR:?}"` si ferma prima.
- File temporanei con `mktemp`, puliti con `trap … EXIT`. Passa ogni script da ShellCheck.
- Oltre un centinaio di righe, o con strutture dati, conviene un altro linguaggio.

## Rendere il codice leggibile
Un nome dice lo scopo, non il tipo. Una funzione fa una cosa allo stesso livello di dettaglio. Prima i casi che escono, poi il percorso normale. Due copie si sopportano, alla terza si unisce, se cambiano per lo stesso motivo.

## Fonti
[MDN](https://developer.mozilla.org/en-US/) · [TypeScript](https://www.typescriptlang.org/docs/) · [Node.js](https://nodejs.org/learn) · [React](https://react.dev/) · [Python](https://docs.python.org/3/) · [Go](https://go.dev/doc/effective_go) · [Rust](https://doc.rust-lang.org/book/) · [Bash Pitfalls](https://mywiki.wooledge.org/BashPitfalls) · [ShellCheck](https://www.shellcheck.net/) · [Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
