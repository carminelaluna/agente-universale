# Reti: «non si collega»

Si va **dal basso verso l'alto** e ci si ferma al primo passo che fallisce. Prova da due posti: da dentro il server e da fuori.

| Passo | Linux | Windows |
|---|---|---|
| Il nome porta all'indirizzo giusto? | `dig +short nome` | `Resolve-DnsName nome` |
| La porta risponde? | `nc -vz host 443` | `Test-NetConnection host -Port 443` |
| Il programma ascolta, e dove? | `ss -ltnp` | `Get-NetTCPConnection -State Listen` |
| TLS è a posto? | `openssl s_client -connect host:443 -servername host` | `curl.exe -v https://host` |
| Cosa risponde? | `curl -sv https://host/` | uguale con `curl.exe` |

**Leggere l'errore**
- *Connection refused*: la macchina c'è, nessuno ascolta su quella porta, o un firewall rifiuta.
- *Timeout*: pacchetti persi: firewall, regole del cloud, indirizzo sbagliato, strada mancante.
- *Name not resolved*: DNS. *Certificate*: scaduto, nome diverso, catena incompleta, orologio sbagliato.
- 502: il proxy non raggiunge l'applicazione o ne riceve una risposta non valida. 503: nessuno pronto. 504: l'applicazione è lenta.
- Il ping che non risponde non prova niente: spesso è bloccato.

Ascolta su `127.0.0.1`? Allora si raggiunge solo da dentro. In un container serve `0.0.0.0`, ma sul server si pubblica solo ciò che deve stare in rete. Un database non si espone a Internet.

## DNS
- `A` e `AAAA` verso indirizzi, `CNAME` verso un nome (non sul dominio nudo), `MX` posta, `TXT` verifiche, `CAA` chi può emettere certificati.
- Prima di un trasloco abbassa il TTL, **almeno la durata del vecchio TTL prima**. Poi tieni acceso il vecchio finché il traffico finisce.
- Confronta il server autoritativo (`dig @ns nome`) con quello pubblico (`dig @1.1.1.1 nome`): se differiscono è memoria, se è sbagliato il primo è la configurazione.
- Un record `AAAA` vecchio manda fuori strada solo chi usa IPv6.

## TLS e proxy
- Certificati automatici (Let's Encrypt; Caddy lo fa da sé), con un **avviso prima della scadenza**: il rinnovo si rompe in silenzio. Prova: `certbot renew --dry-run`.
- Serve la catena completa: un browser può funzionare e un'app no.
- Dietro un proxy: `X-Forwarded-For` e `X-Forwarded-Proto`, creduti **solo** se arrivano dal proxy. Giri infiniti di rinvii: l'applicazione crede di essere in HTTP. WebSocket: le intestazioni `Upgrade`.
- Configurazione consigliata: generatore di Mozilla. ⚠️ HSTS con `preload` è difficile da annullare: si parte con durate brevi.

## Email che non arrivano
1. **SPF**: un solo record, elenca chi spedisce, massimo 10 ricerche DNS. 2. **DKIM**: firma del servizio che spedisce. 3. **DMARC**: parti da `p=none` con i resoconti, poi `quarantine`, poi `reject`. Il dominio nel «Da» deve corrispondere a uno dei due.
Spedisci da un servizio dedicato, separa le comunicazioni di servizio dalla pubblicità, gestisci indirizzi inesistenti e disiscrizioni. Per capire: le intestazioni `Authentication-Results` di un messaggio ricevuto.

## Guardare i pacchetti
Solo sulle proprie reti: `tcpdump -ni any port 443 -c 50`, poi Wireshark. Contengono dati personali: non si condividono.

## Fonti
[Cos'è il DNS](https://www.cloudflare.com/learning/dns/what-is-dns/) · [Mozilla SSL](https://ssl-config.mozilla.org/) · [Let's Encrypt](https://letsencrypt.org/docs/) · [nginx](https://nginx.org/en/docs/) · [Caddy](https://caddyserver.com/docs/) · [DKIM per Workspace](https://support.google.com/a/answer/174124) · [Wireshark](https://www.wireshark.org/docs/)
