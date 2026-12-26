# Affidabilità

## C'è un guasto adesso
**Prima si ferma il danno, poi si cerca la causa.**
1. **Cosa vedono gli utenti**, da quando, quanti? Si perdono dati o soldi? Annota l'ora: comincia il diario.
2. **Cosa è cambiato** poco prima: rilascio, configurazione, migrazione, certificato, fornitore (guarda la sua pagina di stato), traffico.
3. **Rimedio più rapido e reversibile**: tornare alla versione di prima, spegnere la funzione, togliere dal giro la macchina malata, aggiungere capacità. ⚠️ Ognuno vuole un sì, con una frase su cosa fa e cosa si rischia.
4. Prima di riavviare, se bastano pochi secondi, salva log e stato: il riavvio cancella le prove.
5. Una modifica alla volta, scritta nel diario con l'ora e l'effetto.
6. Un messaggio breve per gli utenti: cosa non va, cosa funziona, quando il prossimo aggiornamento. Lo manda la persona.
7. È finito quando i numeri sono tornati normali e ci restano, non quando la correzione è partita.

Se si stanno rovinando dati: **ferma le scritture** prima di tutto. Se sembra un attacco: isola, non cancellare le prove, passa a [sicurezza](sicurezza.md).

**Il resoconto, entro pochi giorni, senza colpevoli**: cosa è successo e per quanto, cronologia, cause (di solito più di una), cosa ha funzionato, cosa l'avrebbe fatto scoprire prima, azioni con un nome e una data. «Stare più attenti» non è un'azione.

## Sapere come sta
Prima di aggiungere strumenti scrivi le 3 o 4 domande che ti farai durante un guasto.
- **Metriche** dicono che qualcosa non va, **tracce** dicono dove, **log** dicono perché.
- Quattro segnali per ogni servizio: tempi (mediana e 95° o 99° percentile, mai solo la media), traffico, errori, quanto è pieno.
- Log strutturati: nome fisso dell'evento, campi, un identificativo che segue la richiesta. Mai password, token, dati personali.
- Un controllo **da fuori** che la pagina principale risponda col contenuto giusto, non solo 200.
- `/health` leggero per dire «sono vivo»; un altro per «sono pronto».

## Avvisi
Si avvisa su ciò che **sente l'utente**, non su ogni processore al 90%. Ogni avviso ha qualcosa da fare e una pagina che lo spiega. Se si ignora, si toglie o si corregge. Provane uno davvero, fino al telefono di chi lo riceve. Controlla anche ciò che **non** succede: la copia notturna che non è partita.

Obiettivo (SLO): scegli una misura che conta, un valore onesto e un periodo. 99,9% in 30 giorni lascia circa 43 minuti. Il margine finito vuol dire: meno novità, più stabilità.

## Copie di sicurezza
- **3-2-1**: tre copie, due supporti, una altrove. Almeno una che chi entra nel server non possa cancellare.
- Due domande per la persona: quanti dati puoi perdere (RPO)? Quanto puoi stare fermo (RTO)? Da lì la frequenza.
- **Una copia mai ripristinata non è una copia.** Prova periodica, su una macchina separata, misurando il tempo e controllando i dati.
- Cifrate, con la chiave conservata altrove. Comprendono anche configurazioni, file caricati e segreti.
- Replica e RAID non sono copie: ripetono anche la cancellazione.

## Una pagina per ogni operazione ricorrente
Quando serve, prima di iniziare, passi con comandi completi e risultato atteso, come si torna indietro, chi chiamare. La prova è che la esegua qualcun altro.

## Fonti
[Google SRE](https://sre.google/sre-book/table-of-contents/) · [SRE Workbook](https://sre.google/workbook/table-of-contents/) · [Monitorare](https://sre.google/sre-book/monitoring-distributed-systems/) · [Avvisi sugli SLO](https://sre.google/workbook/alerting-on-slos/) · [Resoconti](https://sre.google/sre-book/postmortem-culture/) · [NIST 800-61](https://csrc.nist.gov/pubs/sp/800/61/r3/final) · [OpenTelemetry](https://opentelemetry.io/docs/) · [Prometheus](https://prometheus.io/docs/practices/alerting/) · [restic](https://restic.readthedocs.io/en/stable/) · [Backup di PostgreSQL](https://www.postgresql.org/docs/current/backup.html)
