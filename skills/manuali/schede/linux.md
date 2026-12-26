# Server Linux

Prima: **su quale macchina sei** (`hostname`, `whoami`, `cat /etc/os-release`), è produzione, c'è una copia recente? I comandi qui sotto leggono soltanto, salvo ⚠️.

## È lento: i primi due minuti
| Comando | Cosa dice |
|---|---|
| `uptime` | Carico, da confrontare col numero di processori (`nproc`) |
| `dmesg -T \| tail -30` | Memoria finita, dischi rotti |
| `free -h` | Conta `available`, non `free` |
| `vmstat 1 5` | `r` alto: processore; `si`/`so` diversi da zero: usa lo scambio; `wa`: aspetta il disco |
| `top` o `htop` | Chi consuma |
| `iostat -xz 1 3` | Dischi occupati (pacchetto `sysstat`) |
| `ss -s` | Quante connessioni |

Per ogni risorsa (processore, memoria, disco, rete): quanto è usata, c'è coda, ci sono errori?

## Un servizio non parte
`systemctl status nome` → `journalctl -u nome -b --no-pager | tail -50` → prova la configurazione (`nginx -t`, `sshd -t`) → porta già presa (`ss -ltnp`) → permessi e utente → disco pieno → variabili d'ambiente, diverse da quelle della tua shell.
Servizi propri: unità systemd con `Restart=on-failure`, un utente dedicato, non `root`. Modifiche con `systemctl edit nome`, poi ⚠️ `systemctl daemon-reload` e riavvio.

## Disco pieno
`df -h`, poi `df -i` (possono finire gli inode), poi `du -xh / --max-depth=1 2>/dev/null | sort -h`.
- Spazio che non torna: file cancellato ma ancora aperto, `lsof +L1`. Si libera riavviando quel processo.
- Soliti colpevoli: log, immagini Docker, vecchie copie. ⚠️ `journalctl --vacuum-size=500M`; per i log `logrotate`.
- ⚠️ Mai cancellare a mano dentro la cartella dei dati di un database.

## Permessi
`namei -l /percorso/file` mostra dove si ferma. File 644, cartelle 755, chiavi 600. **`chmod 777` non è mai la soluzione.** Se i permessi sembrano giusti: SELinux (`ausearch -m avc -ts recent`) o AppArmor.

## SSH e protezione di base
- Chiavi al posto delle password, niente accesso diretto di `root`, solo le porte che servono, aggiornamenti di sicurezza automatici.
- ⚠️ Prima di toccare SSH, rete o firewall: **tieni aperta la sessione, prova da una seconda**, e abbi una via alternativa (console del fornitore). Con il firewall, consenti SSH prima di accenderlo.
- Accessi strani: `last`, `lastb`, `journalctl -u ssh` (o `sshd`), `ss -tnp`, processi e lavori pianificati che non riconosci. Se il server è compromesso non si pulisce: si isola, si salvano le prove, si ricrea da zero e si cambiano le chiavi.

## Aggiornamenti e lavori pianificati
- Prima leggi cosa cambia (`apt list --upgradable`), poi ⚠️ aggiorna, meglio con un'istantanea pronta. Verifica se serve un riavvio.
- `cron` ha un ambiente minimo: percorsi completi, uscita salvata, un blocco contro le doppie esecuzioni (`flock`). I timer di systemd danno log e stato.

## Mettere ordine
Ciò che si fa a mano su un server si perde. Annota ogni modifica; alla seconda macchina uguale, Ansible o simile. Un file di configurazione si copia prima di cambiarlo.

## Fonti
[Pagine man](https://man7.org/linux/man-pages/) · [ArchWiki](https://wiki.archlinux.org/title/Main_page) · [systemd](https://www.freedesktop.org/software/systemd/man/latest/) · [Ubuntu Server](https://ubuntu.com/server/docs/) · [Debian Handbook](https://www.debian.org/doc/manuals/debian-handbook/) · [Red Hat](https://docs.redhat.com/) · [Linux Performance](https://www.brendangregg.com/linuxperf.html) · [Metodo USE](https://www.brendangregg.com/usemethod.html) · [Ansible](https://docs.ansible.com/)
