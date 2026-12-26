# Progettare

## Dall'idea alla prima versione
1. **Chi, perché, come si vede che ha funzionato, cosa la limita** (tempo, soldi, competenze, leggi). Se ne manca uno, chiedi: una domanda alla volta, ognuna con la risposta che ti aspetti, così è facile correggerti.
2. Scrivi cosa **non** farà. È la parte che risparmia più lavoro.
3. Trova la parte più incerta e provala per prima, con codice da buttare.
4. Dividi in **fette sottili complete** (dati, logica, schermata): ogni fetta funziona e si può provare. Non prima tutto il database e poi tutte le schermate.
5. Ogni fetta ha una condizione di arrivo verificabile: «salvo una nota e la ritrovo dopo aver ricaricato», non «gestione note».

## Scegliere l'architettura
- Parti da **un'applicazione sola e un database solo**, divisa bene dentro. I microservizi risolvono problemi di squadre e di scala: con poche persone aggiungono rete, versioni e guasti parziali.
- Tecnologia noiosa e conosciuta, salvo un motivo scritto. Ogni pezzo nuovo va aggiornato, controllato e salvato per anni.
- Domande da fare a ogni scelta: cosa succede se questo pezzo è spento? Se arriva due volte lo stesso messaggio? Se i dati sono cento volte tanti? Quanto costa tornare indietro?
- Le scelte **difficili da annullare** (database, identità degli utenti, formato pubblico, fornitore) meritano un confronto scritto. Le altre si prendono in fretta.
- Una pagina per decisione (ADR): contesto, scelta, alternative scartate, conseguenze. Non si riscrive: se cambia, se ne aggiunge una nuova.

## Fra un servizio e l'altro
- Ogni chiamata in rete ha un **tempo massimo**. Si riprova solo ciò che si può ripetere senza danni, poche volte, con attese crescenti e un po' casuali.
- Le operazioni con effetti (pagamenti, ordini, email) portano una **chiave di idempotenza**.
- Lavori lunghi in una coda, con numero massimo di tentativi e un posto dove finiscono quelli falliti, che qualcuno guarda.
- Non si scrive su database e coda sperando che riescano entrambi: si salva l'evento nella stessa transazione e lo si spedisce dopo (outbox).

## Un'API
- Prima il contratto (OpenAPI o tipi condivisi), poi il codice.
- Nomi delle risorse al plurale, stessi nomi ovunque, date ISO 8601 in UTC, soldi in centesimi con la valuta.
- Codici HTTP giusti: 400 richiesta malfatta, 401 non sei entrato, 403 non puoi, 404 non c'è, 409 conflitto, 422 dati non validi, 429 troppe richieste, 5xx colpa nostra. Un formato di errore solo (RFC 9457).
- Elenchi sempre a pagine, con un massimo. Con dati che cambiano, meglio un cursore del numero di pagina.
- **Tutto ciò che si vede diventa un contratto**, anche ciò che non hai documentato. Si aggiungono campi facoltativi; togliere o cambiare significato vuole una versione nuova.

## Codice vecchio e pezzi da ritirare
- Prima di togliere qualcosa che sembra inutile, scopri **perché** c'è: storia di git, test, chi lo chiama.
- Senza test, fissa prima il comportamento di oggi con qualche test, anche se è strano. Poi cambia.
- Si sostituisce un pezzo alla volta dietro la stessa interfaccia, non si riscrive tutto.
- Per ritirare: misura chi lo usa, offri il sostituto, avvisa con una data, controlla che l'uso sia zero, poi togli.

## Fonti
[Twelve-Factor App](https://12factor.net/) · [ADR](https://adr.github.io/) · [C4 model](https://c4model.com/) · [Google AIP](https://google.aip.dev/) · [OpenAPI](https://spec.openapis.org/oas/latest.html) · [RFC 9110 HTTP](https://www.rfc-editor.org/info/rfc9110/) · [RFC 9457 errori](https://www.rfc-editor.org/info/rfc9457/) · [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) · [Refactoring Guru](https://refactoring.guru/)
