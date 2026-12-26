# Sicurezza

Solo su sistemi della persona o per cui ha il permesso. Un punto debole trovato si riferisce in privato, senza sfruttarlo oltre il minimo per provarlo.

## Prima di scrivere: quattro domande
Cosa c'è da proteggere? Da chi? Da dove si entra (moduli, API, file caricati, webhook, dipendenze, persone)? Cosa succede se quel controllo cede?

## OWASP Top 10, edizione 2025, in pratica
| Rischio | Cosa controllare |
|---|---|
| Accessi non controllati | Ogni richiesta, **sul server**: chi sei, puoi farlo, è roba tua? Negato se non previsto. Cambia l'`id` nell'indirizzo con quello di un altro e prova |
| Configurazione sbagliata | Pagine di debug, password predefinite, archivi pubblici, CORS aperto con credenziali, intestazioni mancanti |
| Catena delle dipendenze | Versioni bloccate, controllo automatico, pochi pacchetti, nome scritto giusto, azioni della CI fissate a un commit |
| Cifratura | TLS ovunque, algoritmi standard di libreria, niente di inventato, chiavi fuori dal codice |
| Iniezione | Query con parametri, comandi con liste di argomenti, HTML codificato per il punto in cui finisce |
| Progetto insicuro | Limiti su tentativi, quantità e prezzi; passaggi che non si possono saltare |
| Identità | Sotto, «Accesso» |
| Integrità | Firme su aggiornamenti e webhook; niente oggetti deserializzati da fonti esterne |
| Registri e avvisi | Accessi falliti, cambi di permessi e azioni da amministratore registrati e guardati |
| Casi eccezionali | Se un controllo va in errore, **si nega**. All'utente un messaggio generico, il dettaglio nei log |

## Accesso
- Meglio una libreria o un servizio maturo che uno scritto da zero.
- Password: Argon2id, o bcrypt se non c'è; mai MD5 o SHA semplici. Il NIST chiede almeno 15 caratteri se la password è l'unica difesa, 8 se c'è un secondo fattore. Niente cambi periodici obbligati: si cambia se è trapelata.
- Passkey o secondo fattore, almeno per gli amministratori.
- Sessione in un cookie `HttpOnly`, `Secure`, `SameSite`; id nuovo dopo l'accesso; uscita che vale davvero sul server.
- Recupero password: collegamento monouso e a scadenza breve, stessa risposta se l'email esiste o no.
- Token firmati (JWT): algoritmo fissato, scadenza breve, destinatario controllato. Il contenuto si legge: niente segreti dentro.

## Altri punti di ingresso
- **File caricati**: limite di peso, tipo verificato dal contenuto, nome generato da te, salvati fuori dalla cartella servita.
- **Indirizzi scelti dall'utente** (SSRF): elenco di destinazioni ammesse, niente rete interna né indirizzi dei metadati del cloud, anche dopo un rinvio.
- **Percorsi**: si risolve il percorso finale e si controlla che resti nella cartella giusta.
- **Webhook**: firma verificata sul testo grezzo, e scarto di quelli vecchi o ripetuti.
- **CSRF**: `SameSite` più un token per le azioni che cambiano qualcosa con i cookie.
- Intestazioni: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`.

## Segreti
In un gestore di segreti o in variabili fuori dal repository, diversi per ambiente, con i permessi minimi. **Una chiave uscita si considera rubata**, nell'ordine: 1. creane una nuova; 2. sostituiscila dove serve; 3. revoca la vecchia, subito se è già sfruttata; 4. guarda nei registri se è stata usata; 5. poi pulisci la storia di git. Cancellarla dall'ultimo commit non basta.

## Dati personali
Raccogli il minimo, con uno scopo e una scadenza. Sapere dove stanno, anche in log, copie e fornitori. Accesso, esportazione e cancellazione devono funzionare. Se c'è una violazione, il GDPR prevede di norma la notifica al Garante entro 72 ore da quando se ne viene a conoscenza, salvo rischio improbabile: avvisa subito la persona e chi se ne intende di legge. Questa scheda non è un parere legale.

## Fonti
[OWASP Top 10](https://owasp.org/Top10/2025/) · [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/) · [OWASP ASVS](https://asvs.owasp.org/) · [NIST 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) · [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) · [SLSA](https://slsa.dev/) · [Garante privacy](https://www.garanteprivacy.it/)
