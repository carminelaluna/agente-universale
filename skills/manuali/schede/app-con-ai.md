# App con un modello AI

Modelli, prezzi, limiti e nomi dei parametri **cambiano spesso**: si leggono nella documentazione del fornitore, mai a memoria.

## Prima
Serve un modello? Una regola, una ricerca o un modulo sono più prevedibili e costano meno. Se serve, parti da **una chiamata sola** con istruzioni chiare; poi passi fissi in fila; un agente che decide da solo solo se il percorso non si può scrivere prima.

## Istruzioni e risposte
- Compito, contesto, limiti, formato, qualche esempio vero, cosa fare quando non sa.
- Dati per una macchina: uscita strutturata con uno schema, e poi **convalidata** come ogni input esterno.
- Le istruzioni stanno in git, con una versione, e ogni risposta registra quale ha usato.

## Prove (evals)
1. Da 20 a 50 casi veri con cosa rende buona la risposta, compresi quelli difficili e quelli in cui deve rifiutare.
2. Controlli esatti dove si può; un modello come giudice dove serve, verificato a campione da una persona.
3. Si rifanno a ogni cambio di istruzioni, modello o dati. Ogni errore visto in produzione diventa un caso.

## Sicurezza
- **Tutto ciò che il modello legge può contenere ordini**: pagine, email, file, risultati di strumenti. Nessuna frase nelle istruzioni lo risolve del tutto.
- La difesa sta fuori dal modello: permessi minimi per ogni strumento, controlli nel codice con l'identità **dell'utente**, conferma umana per ciò che spende, invia, pubblica o cancella.
- Rischio massimo quando ci sono insieme dati privati, contenuti altrui e un modo per spedire fuori: togline almeno uno.
- Il testo del modello non va in HTML, SQL o shell senza le solite protezioni.
- La chiave sta sul server, mai nella pagina o nell'app. Niente segreti nelle istruzioni: possono uscire.

## Quando va male
- Tempo massimo, nuovi tentativi con attesa solo per errori passeggeri e limiti di frequenza, un messaggio onesto se non risponde, eventualmente un secondo modello **già provato con gli stessi casi**.
- Testo troppo lungo: conta prima, poi dividi, riassumi o scegli i pezzi. Controlla il motivo della fine: una risposta tagliata sembra completa.
- Cicli degli agenti: numero massimo di passi, di tempo e di spesa.

## Costi
Limite per utente e totale, avviso di spesa, parti fisse delle istruzioni all'inizio per sfruttare la cache, modello più piccolo se le prove restano buone, lavori non urgenti a lotti.

## Cercare nei documenti (RAG)
Se i documenti ci stanno, mettili interi. Altrimenti: pezzi con titolo e provenienza, ricerca per parole **e** per significato, risposta con le fonti. Misura separatamente se trova il pezzo giusto e se risponde bene. I permessi del documento valgono anche nella ricerca.

## Persone
Di' che è un'AI, permetti di correggere e di arrivare a una persona, spiega quali dati vanno al fornitore. Salute, lavoro, credito e simili possono avere obblighi di legge (in Europa anche l'AI Act): lo valuta chi se ne intende.

## Fonti
[OWASP per LLM](https://genai.owasp.org/llm-top-10/) · [Claude](https://platform.claude.com/docs/en/home) · [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
