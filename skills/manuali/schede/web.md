# Web

## Prestazioni: prima si misura
Obiettivi di Google, sul 75° percentile delle visite vere, telefoni e computer separati: **LCP** entro 2,5 s, **INP** entro 200 ms, **CLS** entro 0,1. Lighthouse è una prova di laboratorio: per decidere servono i dati di chi visita.

| Problema | Dove guardare |
|---|---|
| Lento a comparire (LCP) | Risposta del server, immagine principale pesante o caricata tardi, stili e caratteri che bloccano. L'immagine principale **non** va in `loading="lazy"` |
| Lento a reagire (INP) | JavaScript lungo sul thread principale, troppi elementi, script di terzi |
| Salta (CLS) | Immagini e riquadri senza misure, caratteri che cambiano larghezza, avvisi inseriti sopra il contenuto |

Ordine che rende di più: server e cache, immagini (AVIF o WebP, misura giusta con `srcset`), meno JavaScript, caratteri, script di terzi. Una modifica alla volta, misurando prima e dopo.

## Cache HTTP
- File con l'impronta nel nome: `Cache-Control: public, max-age=31536000, immutable`.
- Pagine HTML: `no-cache` (si conserva ma si richiede conferma) con `ETag`.
- Risposte personali: `private` o `no-store`. **Una CDN che conserva una pagina personale la mostra a un altro.**
- `Vary` per ciò che cambia la risposta. Decidi come si svuota prima di accendere.

## HTTP, in breve
`GET` non cambia niente. `PUT` e `DELETE` ripetuti danno lo stesso risultato, `POST` no. 301 e 308 sono definitivi e restano nella memoria del browser: finché non sei sicuro, 302 o 307. CORS protegge chi naviga, **non** l'API: chi chiama senza browser lo ignora.

## Accessibilità (WCAG 2.2 AA)
- Elementi veri prima di ARIA: `button`, `a`, `label`, titoli in ordine, `main` e `nav`.
- Tutto da tastiera, nell'ordine giusto, col fuoco visibile e non coperto. Una finestra prende il fuoco, lo trattiene, lo restituisce e si chiude con Esc.
- Contrasto 4,5:1, 3:1 per testo grande e parti dei comandi. Mai solo il colore per dire una cosa. Bersagli di almeno 24×24 px, meglio 44.
- Errori scritti vicino al campo e collegati a esso. Rispetta `prefers-reduced-motion`.
- Gli strumenti automatici (axe, Lighthouse) trovano solo una parte: poi tastiera, zoom al 200% e un lettore di schermo.

## Guardare nel browser
Console (errori), Rete (stato, peso, tempi, cosa blocca), Prestazioni (compiti lunghi), Applicazione (cookie, memoria, service worker). Se vedi una versione vecchia: cache del browser, service worker, CDN, in quest'ordine.

## Farsi trovare
Titolo e descrizione propri per pagina, un indirizzo canonico, mappa del sito, `robots.txt` che non blocca ciò che deve comparire (per escludere una pagina serve `noindex`, che va potuto leggere), dati strutturati uguali a ciò che si vede, contenuto presente nell'HTML e non solo dopo JavaScript.

## Fonti
[MDN](https://developer.mozilla.org/en-US/) · [Web Vitals](https://web.dev/articles/vitals) · [WCAG 2.2](https://www.w3.org/WAI/WCAG22/quickref/) · [ARIA APG](https://www.w3.org/WAI/ARIA/apg/) · [RFC 9110](https://www.rfc-editor.org/info/rfc9110/)
