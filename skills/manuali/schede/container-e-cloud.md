# Container e cloud

Quanto serve davvero? In ordine: un servizio gestito, una macchina con Docker Compose, poi Kubernetes. Kubernetes con una squadra piccola costa più di quanto rende.

## Docker
- Immagine piccola e fissata a una versione (non `latest`), costruzione a più fasi, prima le dipendenze e poi il codice per sfruttare la memoria, `.dockerignore`.
- Utente non `root`, un processo principale, che riceva `SIGTERM` (`CMD ["node","server.js"]`, forma con le parentesi).
- **Mai segreti nell'immagine**: restano negli strati anche se cancellati, e `ARG` si vede nella storia. `--mount=type=secret` per la costruzione.
- Dati in volumi. Log sull'uscita normale, con una rotazione configurata: quella predefinita può riempire il disco.
- `docker compose`: `depends_on` da solo aspetta l'avvio, non che sia pronto: `healthcheck` e `condition: service_healthy`.
- Una porta pubblicata da Docker può scavalcare il firewall `ufw`: per uso interno `127.0.0.1:5432:5432`.

Non parte: `docker ps -a`, `docker logs --tail 50 nome`, `docker inspect nome`. Uscita 137: ucciso, spesso per memoria (`OOMKilled`). 127: comando non trovato. 126: non eseguibile.
⚠️ `docker compose down -v` cancella i volumi, cioè **i dati**. ⚠️ `docker system prune --volumes` cancella anche i volumi anonimi non usati.

## Kubernetes
`kubectl config current-context` **prima di ogni comando**. Poi `get pods -o wide`, `describe pod`, `logs --previous`, `get events --sort-by=.lastTimestamp`.
| Stato | Di solito |
|---|---|
| `ImagePullBackOff` | nome, versione o credenziali dell'immagine |
| `CrashLoopBackOff` | il programma esce: guarda `logs --previous` |
| `Pending` | risorse insufficienti, volume o regole di posizione |
| `OOMKilled` | limite di memoria basso o perdita |
| In esecuzione ma nessuna risposta | controllo di prontezza, etichette del Service |

Richieste di risorse sempre, limite di memoria sempre. Il controllo di vita (`liveness`) non deve dipendere dal database: un suo guasto riavvierebbe tutto. I `Secret` sono solo codificati in base64, non cifrati per il solo fatto di stare lì.

## Terraform e simili
- Lo stato sta in remoto, con blocco, e **contiene segreti**: accesso ristretto, mai in git.
- `plan` letto riga per riga: cerca `destroy` e `replace`. ⚠️ `apply` solo su quel piano salvato. `prevent_destroy` sui dati.
- Ciò che è gestito dal codice non si ritocca dalla console.

## Cloud
- Un account separato per la produzione, secondo fattore, credenziali temporanee, permessi minimi, niente uso dell'utente principale.
- Archivi privati se non c'è un motivo. Database in rete privata.
- **Costi**: avviso di spesa dal primo giorno, sapendo che di solito avvisa e **non blocca**. Sorprese tipiche: traffico in uscita, macchine e dischi dimenticati, log, funzioni che si richiamano da sole, chiavi rubate. Etichette su tutto, così si sa di chi è.
- Prima di scegliere un servizio: quanto costa a dieci volte l'uso, e come se ne esce.

## Fonti
[Docker, buone pratiche](https://docs.docker.com/build/building/best-practices/) · [Compose](https://docs.docker.com/compose/) · [Kubernetes](https://kubernetes.io/docs/home/) · [Terraform](https://developer.hashicorp.com/terraform/docs) · [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) · [Azure Well-Architected](https://learn.microsoft.com/en-us/azure/well-architected/)
