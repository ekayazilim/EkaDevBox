<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Ambiente di sviluppo web locale per Windows

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox installa ed esegue su Windows 10 e 11 tutto ciò che serve a un progetto web: Apache, Nginx, Caddy, PHP da 5.6 a 8.6, MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Node.js, Python e altro. Ogni sito ha il proprio dominio e un certificato HTTPS. È un'alternativa a XAMPP, WampServer, Laragon e ServBay.

**[Sito web](https://ekadevbox.ekasunucu.net.tr/en) | [Scarica](https://ekadevbox.ekasunucu.net.tr/en/download) | [Documentazione](https://ekadevbox.ekasunucu.net.tr/en/docs) | [Note di versione](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [Stato del sistema](https://ekadevbox.ekasunucu.net.tr/en/status)**

EkaDevBox è sviluppato da [Eka Sunucu](https://www.ekasunucu.com/en), un'azienda turca di hosting, server e software.

![EkaDevBox: Ambiente di sviluppo web locale per Windows](images/overview.jpg)

## Funzionalità

### Un dominio per ogni sito

Aggiungi un sito e aprilo a un indirizzo come `https://shop.test`. Versione di PHP, cartella principale e impostazioni php.ini si scelgono per ogni sito. Un sito può anche eseguire un'app Node.js, Python o Go sulla porta che preferisci.

![EkaDevBox - Un dominio per ogni sito](images/sites.jpg)

### Server web, database e cache

Installa Apache, Nginx, Caddy, MySQL, MariaDB, PostgreSQL da 16 a 18, MongoDB, Redis, Memcached, Meilisearch e RustFS, compatibile con S3, da un unico elenco. Il programma esegue la prima configurazione e fornisce le righe per il file `.env`.

![EkaDevBox - Server web, database e cache](images/services.jpg)

### Più versioni di ogni linguaggio

Tieni affiancate più versioni di Node.js, Python, Go, Java, .NET, Ruby, Bun, Deno e Rust. Fissa una versione per un progetto e il terminale la usa in quella cartella.

![EkaDevBox - Più versioni di ogni linguaggio](images/languages.jpg)

### PHP da 5.6 a 8.6 ed estensioni

Esegui più versioni di PHP in parallelo. Installa 23 estensioni aggiuntive, tra cui Redis, Imagick, MongoDB e SQL Server, oltre a Xdebug e ionCube Loader.

![EkaDevBox - PHP da 5.6 a 8.6 ed estensioni](images/php-extensions.jpg)

### HTTPS senza configurazione

Ogni nuovo sito si apre in HTTPS con un certificato locale che si rinnova da solo. Se il dominio è su Cloudflare, il programma può ottenere anche un certificato Let's Encrypt.

![EkaDevBox - HTTPS senza configurazione](images/ssl.jpg)

### Condividere un sito locale

Pubblica un sito sul tuo dominio con Cloudflare Tunnel o crea un link temporaneo per un cliente. Non serve aprire porte sul router.

![EkaDevBox - Condividere un sito locale](images/tunnel.jpg)

### Pubblicare sul server

Confronta la tua cartella con l'hosting tramite SFTP, FTPS o FTP. Carica solo i file scelti, ricevi un avviso se un file è cambiato sul server e annulla una pubblicazione.

![EkaDevBox - Pubblicare sul server](images/publish.jpg)

### Git

Vedi le modifiche riga per riga, esegui commit, pull e push e gestisci i branch. Se Git manca, il programma può installarlo.

![EkaDevBox - Git](images/git.jpg)

### Ricevitore di webhook

Ricevi gli eventi di Stripe e GitHub sul sito locale. Verifica le firme, esamina ogni richiesta e inviala di nuovo.

![EkaDevBox - Ricevitore di webhook](images/webhook.jpg)

### Server MCP per assistenti IA

Claude Code, Cursor, VS Code e Codex possono lavorare con siti, database e log. Le modifiche le approvi tu, e ogni eliminazione va confermata.

![EkaDevBox - Server MCP per assistenti IA](images/mcp.jpg)

### Inoltre

- Editor SQL, ricerca delle query lente e backup delle tabelle
- Errori PHP in tempo reale
- Attività pianificate
- Mailpit per provare le e-mail
- Clonazione dei siti con il database
- Controlli del progetto, ad esempio chiavi esposte e differenze nei file `.env`

![EkaDevBox - Editor SQL, ricerca delle query lente e backup delle tabelle](images/databases.jpg)

## Requisiti

- Windows 10 o 11 a 64 bit
- 4 GB di memoria, 8 GB consigliati
- 2 GB di spazio libero, più lo spazio per i progetti

## Per iniziare

1. Scarica il programma di installazione dalla pagina di download ed eseguilo.
2. Installa un server web, PHP e un database dal gestore dei pacchetti.
3. Aggiungi il primo sito e scegli il dominio.
4. Apri il sito nel browser.

![EkaDevBox - Installa un server web, PHP e un database dal gestore dei pacchetti.](images/packages.jpg)

[Scarica](https://ekadevbox.ekasunucu.net.tr/en/download)

### Verificare il file di installazione

Il programma di installazione non ha ancora un certificato di firma del codice, quindi Windows può mostrare un avviso SmartScreen. Prima di eseguirlo confronta il valore SHA-256 della pagina di download con il tuo file:

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## Prezzo

La prova include tutte le funzionalità per 7 giorni e non richiede carta di credito. Le licenze a pagamento sono annuali. Dettagli: [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## Privacy

Siti e database restano sul tuo computer. Il programma contatta il nostro server per verificare licenza e aggiornamenti. Le segnalazioni di errore partono solo con il tuo consenso, e prima vedi il testo completo.

## Assistenza

Hai trovato un bug o hai un'idea? Apri una issue qui. Per domande su account e pagamenti usa la pagina dei contatti. Non pubblicare chiavi di licenza, password o dati dei clienti.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [Sito web](https://ekadevbox.ekasunucu.net.tr/en/contact)

## Licenza

EkaDevBox è un software commerciale. Questo repository contiene informazioni sul prodotto, schermate e segnalazioni, non il codice sorgente. L'interfaccia del programma è in turco; sito e documentazione sono in turco e inglese. [LICENSE](LICENSE)
