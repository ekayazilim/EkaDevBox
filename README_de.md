<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Lokale Webentwicklungsumgebung für Windows

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox installiert und startet unter Windows 10 und 11 alles, was ein Webprojekt braucht: Apache, Nginx, Caddy, PHP 5.6 bis 8.6, MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Node.js, Python und mehr. Jede Website bekommt eine eigene Domain und ein HTTPS-Zertifikat. EkaDevBox ist eine Alternative zu XAMPP, WampServer, Laragon und ServBay.

**[Website](https://ekadevbox.ekasunucu.net.tr/en) | [Download](https://ekadevbox.ekasunucu.net.tr/en/download) | [Dokumentation](https://ekadevbox.ekasunucu.net.tr/en/docs) | [Versionshinweise](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [Systemstatus](https://ekadevbox.ekasunucu.net.tr/en/status)**

EkaDevBox wird von [Eka Sunucu](https://www.ekasunucu.com/de) entwickelt, einem Anbieter für Hosting, Server und Software aus der Türkei.

![EkaDevBox: Lokale Webentwicklungsumgebung für Windows](images/overview.jpg)

## Funktionen

### Eigene Domain für jede Website

Legen Sie eine Website an und öffnen Sie sie unter einer Adresse wie `https://shop.test`. PHP-Version, Stammverzeichnis und php.ini-Werte gelten pro Website. Auch Node.js-, Python- oder Go-Anwendungen laufen auf einem Port Ihrer Wahl.

![EkaDevBox - Eigene Domain für jede Website](images/sites.jpg)

### Webserver, Datenbanken und Caches

Installieren Sie Apache, Nginx, Caddy, MySQL, MariaDB, PostgreSQL 16 bis 18, MongoDB, Redis, Memcached, Meilisearch und das S3-kompatible RustFS aus einer Liste. Die Ersteinrichtung übernimmt das Programm, die Zeilen für Ihre `.env`-Datei liefert es mit.

![EkaDevBox - Webserver, Datenbanken und Caches](images/services.jpg)

### Mehrere Versionen jeder Sprache

Node.js, Python, Go, Java, .NET, Ruby, Bun, Deno und Rust lassen sich in mehreren Versionen nebeneinander installieren. Legen Sie die Version pro Projekt fest, das Terminal verwendet sie in diesem Ordner.

![EkaDevBox - Mehrere Versionen jeder Sprache](images/languages.jpg)

### PHP 5.6 bis 8.6 und Erweiterungen

Betreiben Sie PHP-Versionen parallel. 23 zusätzliche Erweiterungen wie Redis, Imagick, MongoDB und SQL Server sowie Xdebug und ionCube Loader sind verfügbar.

![EkaDevBox - PHP 5.6 bis 8.6 und Erweiterungen](images/php-extensions.jpg)

### HTTPS ohne Einrichtung

Jede neue Website öffnet sich über HTTPS mit einem lokalen Zertifikat, das sich selbst erneuert. Liegt Ihre Domain bei Cloudflare, holt das Programm auch ein Let's-Encrypt-Zertifikat.

![EkaDevBox - HTTPS ohne Einrichtung](images/ssl.jpg)

### Lokale Website teilen

Veröffentlichen Sie eine Website über Cloudflare Tunnel auf Ihrer eigenen Domain oder erstellen Sie einen temporären Link für Kunden. Am Router müssen keine Ports geöffnet werden.

![EkaDevBox - Lokale Website teilen](images/tunnel.jpg)

### Auf den Server veröffentlichen

Vergleichen Sie Ihren Ordner per SFTP, FTPS oder FTP mit Ihrem Webspace. Laden Sie nur ausgewählte Dateien hoch, lassen Sie sich bei Änderungen auf dem Server warnen und machen Sie eine Veröffentlichung rückgängig.

![EkaDevBox - Auf den Server veröffentlichen](images/publish.jpg)

### Git

Änderungen zeilenweise ansehen, committen, pullen, pushen und Branches verwalten. Fehlt Git, installiert das Programm es.

![EkaDevBox - Git](images/git.jpg)

### Webhook-Empfänger

Empfangen Sie Ereignisse von Stripe und GitHub auf Ihrer lokalen Website. Prüfen Sie Signaturen, sehen Sie sich Anfragen an und senden Sie sie erneut.

![EkaDevBox - Webhook-Empfänger](images/webhook.jpg)

### MCP-Server für KI-Assistenten

Claude Code, Cursor, VS Code und Codex können mit Ihren Websites, Datenbanken und Protokollen arbeiten. Änderungen genehmigen Sie selbst, Löschvorgänge werden jedes Mal bestätigt.

![EkaDevBox - MCP-Server für KI-Assistenten](images/mcp.jpg)

### Außerdem enthalten

- SQL-Editor, Suche nach langsamen Abfragen und Tabellensicherungen
- Live-Anzeige von PHP-Fehlern
- Geplante Aufgaben
- Mailpit zum Testen von E-Mails
- Websites samt Datenbank klonen
- Projektprüfungen, etwa auf offene Zugangsdaten und `.env`-Unterschiede

![EkaDevBox - SQL-Editor, Suche nach langsamen Abfragen und Tabellensicherungen](images/databases.jpg)

## Voraussetzungen

- Windows 10 oder 11, 64 Bit
- 4 GB Arbeitsspeicher, 8 GB empfohlen
- 2 GB freier Speicherplatz, zusätzlich Platz für Ihre Projekte

## Erste Schritte

1. Laden Sie das Installationsprogramm von der Download-Seite und starten Sie es.
2. Installieren Sie im Paketmanager einen Webserver, PHP und eine Datenbank.
3. Legen Sie Ihre erste Website an und wählen Sie die Domain.
4. Öffnen Sie die Website im Browser.

![EkaDevBox - Installieren Sie im Paketmanager einen Webserver, PHP und eine Datenbank.](images/packages.jpg)

[Download](https://ekadevbox.ekasunucu.net.tr/en/download)

### Installationsdatei prüfen

Das Installationsprogramm hat noch kein Code-Signing-Zertifikat, daher kann Windows eine SmartScreen-Warnung anzeigen. Vergleichen Sie vor dem Start den SHA-256-Wert der Download-Seite mit Ihrer Datei:

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## Preis

Die Testversion enthält 7 Tage lang alle Funktionen, ohne Kreditkarte. Bezahlte Lizenzen gelten ein Jahr. Details: [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## Datenschutz

Ihre Websites und Datenbanken bleiben auf Ihrem Computer. Das Programm verbindet sich für Lizenz- und Update-Prüfungen mit unserem Server. Fehlerberichte werden nur mit Ihrer Erlaubnis gesendet, den vollständigen Text sehen Sie vorher.

## Support

Fehler gefunden oder eine Idee? Erstellen Sie hier ein Issue. Bei Fragen zu Konto und Zahlung nutzen Sie die Kontaktseite. Veröffentlichen Sie keine Lizenzschlüssel, Passwörter oder Kundendaten.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [Website](https://ekadevbox.ekasunucu.net.tr/en/contact)

## Lizenz

EkaDevBox ist kommerzielle Software. Dieses Repository enthält Produktinformationen, Screenshots und Issues, aber keinen Quellcode. Die Programmoberfläche ist türkisch; Website und Dokumentation gibt es auf Türkisch und Englisch. [LICENSE](LICENSE)
