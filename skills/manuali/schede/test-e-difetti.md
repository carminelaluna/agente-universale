# Test e difetti

## Quali test
- **Molti piccoli e veloci** sulla logica, **alcuni** su pezzi veri insieme (database, API), **pochi** da un capo all'altro sui percorsi che fanno perdere soldi, dati o fiducia.
- Si prova **cosa fa**, non come è scritto dentro: se riordini il codice senza cambiare il comportamento, i test devono restare verdi.
- Un test si guarda fallire almeno una volta, altrimenti non sai se guarda qualcosa.
- Casi da non saltare: zero, uno, tanti; vuoto e lunghissimo; doppio clic; permesso mancante; rete che cade a metà; cambio dell'ora; due persone insieme.
- Il database finto mente: per le query si usa lo stesso motore della produzione, in un container.
- Per le funzioni con regole generali (andata e ritorno, somme che tornano, ordine che non conta) si provano proprietà su dati casuali, tenendo il seme per ripetere.
- La copertura dice cosa **non** è provato, non cosa è provato bene.
- Mai spegnere un test, allargare una tolleranza o zittire il lint per arrivare al verde. Se il test è sbagliato, si spiega perché e si corregge.

## Test instabili
Cause solite: attese a tempo fisso, ordine fra i test, dati condivisi, orologio, rete vera, numeri casuali. Si aspetta una **condizione**, non dei secondi. Un test instabile si isola con una data per sistemarlo, non si rilancia finché passa.

## Trovare un difetto
1. **Riproducilo** e scrivi i passi. Se capita ogni tanto, raccogli: ora, versione, utente, dispositivo, cosa hanno in comune i casi.
2. **Leggi tutto l'errore**, dalla prima causa. Spesso l'ultima riga è solo la conseguenza.
3. **Cosa è cambiato?** Codice, configurazione, dati, certificati, versioni, traffico. `git bisect` trova il commit in pochi passi se hai una prova sì/no.
4. **Dividi a metà**: controlla il valore nel punto di mezzo del percorso, poi nella metà sbagliata.
5. **Una modifica alla volta**, con una previsione prima di guardare. Quelle che non spiegano il difetto si tolgono.
6. Trovata la causa, scrivi il test che fallisce, correggi, e cerca lo stesso errore altrove.
7. Se sparisce da solo non è risolto.

Funziona da me e non là: confronta versioni, variabili d'ambiente, dati, fuso orario, maiuscole nei nomi dei file, permessi, architettura del processore, cache.

**Memoria che cresce**: due fotografie della memoria a distanza, e si guarda cosa è aumentato. **Processore alto**: un profilo, non un'ipotesi. **Tutto fermo**: lo stato dei thread, più volte.

## Fonti
[Piramide dei test](https://martinfowler.com/articles/practical-test-pyramid.html) · [Google Testing Blog](https://testing.googleblog.com/) · [Playwright, buone pratiche](https://playwright.dev/docs/best-practices) · [Revisioni a Google](https://google.github.io/eng-practices/) · [Julia Evans](https://jvns.ca/)
