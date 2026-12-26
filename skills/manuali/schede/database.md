# Database

Scelta di partenza: PostgreSQL. SQLite va benissimo per un'app su una macchina sola. Un secondo tipo di database si aggiunge quando il primo ha un limite misurato.

## Schema
- Le regole che non devono rompersi mai stanno **nel database**: `NOT NULL`, `UNIQUE`, chiavi esterne, `CHECK`. Il codice ha più di una porta d'ingresso, il database una sola.
- PostgreSQL: `timestamptz` per gli istanti, `numeric` o interi per i soldi, `text` invece di `varchar(n)` messo per abitudine, colonne `identity` al posto di `serial`.
- In PostgreSQL una chiave esterna **non** crea l'indice sulla colonna che punta: quasi sempre serve.
- JSON per dati davvero variabili, non per evitare di progettare.
- Una riga «cancellata» con un segno va esclusa in ogni query e nei vincoli di unicità.

## Query lente
1. Trova quale: `pg_stat_statements`, log delle query lente. Conta il tempo totale, non solo la singola.
2. `EXPLAIN (ANALYZE, BUFFERS)` — ⚠️ `ANALYZE` **esegue davvero** la query: con una scrittura si mette in una transazione e si annulla.
3. Guarda: righe previste molto lontane da quelle vere (statistiche vecchie: `ANALYZE tabella`), lettura di tutta la tabella per poche righe, cicli ripetuti migliaia di volte.
4. Indici: prima le colonne con `=`, poi quelle con intervallo o ordinamento. Un indice su `(a, b)` serve per `a`, in genere non per `b` da sola. Una funzione sulla colonna (`lower(email)`) vuole un indice su quella funzione.
5. Ogni indice rallenta le scritture: si tolgono quelli che nessuno usa.

**N+1**: una query per l'elenco e una per ogni riga. Si vede contando le query di una pagina. Si risolve con un `JOIN` o un caricamento a gruppi.

`OFFSET` grande è lento: si riparte dall'ultimo valore visto (`WHERE (data, id) < (…) ORDER BY data DESC, id DESC`).

## Transazioni
- Corte, senza chiamate di rete dentro.
- Il livello predefinito non impedisce due letture-e-scritture incrociate: scrittura unica (`UPDATE … SET n = n - 1 WHERE id = … AND n > 0`), `SELECT … FOR UPDATE`, o livello `SERIALIZABLE` con nuovo tentativo.
- Blocchi incrociati: si prendono le righe sempre nello stesso ordine.
- Le connessioni sono poche: un pool, con un tempo massimo. Con le funzioni serverless serve un pooler.

## Migrazioni senza fermare il servizio
Durante la pubblicazione la versione vecchia e la nuova girano insieme. **Allarga, sposta, restringi**:
1. aggiungi la colonna, facoltativa; 2. il codice scrive in entrambe; 3. riempi il passato a piccoli gruppi; 4. il codice legge la nuova; 5. in un rilascio successivo togli la vecchia.

- PostgreSQL: `CREATE INDEX CONCURRENTLY` (fuori da una transazione); vincoli con `NOT VALID` e poi `VALIDATE CONSTRAINT`; `lock_timeout` breve, così una migrazione in attesa non mette tutti in coda.
- Una migrazione già andata in produzione non si modifica: se ne scrive un'altra.
- ⚠️ Prima di `UPDATE` o `DELETE` a mano: stessa condizione in un `SELECT count(*)`, poi `BEGIN`, comando, controllo del numero di righe, e solo allora `COMMIT`.
- ⚠️ `DROP`, `TRUNCATE`, cambio di tipo su una tabella grande: copia verificata e un sì esplicito.

## Copie di sicurezza
Vedi [affidabilita](affidabilita.md). Una copia logica (`pg_dump`) va bene per database piccoli; per tornare a un minuto preciso servono copia fisica e archivio dei WAL.

## Fonti
[PostgreSQL](https://www.postgresql.org/docs/current/) · [EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · [Don't Do This](https://wiki.postgresql.org/wiki/Don%27t_Do_This) · [Use The Index, Luke](https://use-the-index-luke.com/) · [SQLite](https://www.sqlite.org/docs.html) · [MySQL](https://dev.mysql.com/doc/refman/8.4/en/) · [Redis](https://redis.io/docs/latest/)
