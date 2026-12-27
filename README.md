<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Local web development environment for Windows

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox installs and runs everything a web project needs on Windows 10 and 11: Apache, Nginx, Caddy, PHP 5.6 to 8.6, MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Node.js, Python and more. Each site gets its own domain and HTTPS certificate. It is an alternative to XAMPP, WampServer, Laragon and ServBay.

**[Website](https://ekadevbox.ekasunucu.net.tr/en) | [Download](https://ekadevbox.ekasunucu.net.tr/en/download) | [Documentation](https://ekadevbox.ekasunucu.net.tr/en/docs) | [Release notes](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [System status](https://ekadevbox.ekasunucu.net.tr/en/status)**

EkaDevBox is developed by [Eka Sunucu](https://www.ekasunucu.com/en), a hosting, server and software company in Türkiye.

![EkaDevBox: Local web development environment for Windows](images/overview.jpg)

## Features

### Sites on their own domain

Add a site and open it at an address such as `https://shop.test`. Choose the PHP version, document root and php.ini settings for each site. A site can also run a Node.js, Python or Go app on a port you pick.

![EkaDevBox - Sites on their own domain](images/sites.jpg)

### Web servers, databases and caches

Install Apache, Nginx, Caddy, MySQL, MariaDB, PostgreSQL 16 to 18, MongoDB, Redis, Memcached, Meilisearch and S3-compatible RustFS from one list. The app does the first setup and gives you the lines for your `.env` file.

![EkaDevBox - Web servers, databases and caches](images/services.jpg)

### Several versions of each language

Keep several versions of Node.js, Python, Go, Java, .NET, Ruby, Bun, Deno and Rust side by side. Pin a version to a project and the terminal uses it in that folder.

![EkaDevBox - Several versions of each language](images/languages.jpg)

### PHP 5.6 to 8.6 and extensions

Run PHP versions next to each other. Install 23 extra extensions such as Redis, Imagick, MongoDB and SQL Server, plus Xdebug and ionCube Loader.

![EkaDevBox - PHP 5.6 to 8.6 and extensions](images/php-extensions.jpg)

### HTTPS without setup

Every new site opens over HTTPS with a local certificate that renews itself. If your domain is on Cloudflare, the app can also get a Let's Encrypt certificate.

![EkaDevBox - HTTPS without setup](images/ssl.jpg)

### Share a local site

Publish a site on your own domain with Cloudflare Tunnel or create a temporary link for a client. You do not open ports on your router.

![EkaDevBox - Share a local site](images/tunnel.jpg)

### Publish to your server

Compare your folder with your hosting account over SFTP, FTPS or FTP. Upload only the files you choose, get a warning if a file changed on the server, and undo a publish.

![EkaDevBox - Publish to your server](images/publish.jpg)

### Git

See changes line by line, commit, pull, push and manage branches. The app can install Git if you do not have it.

![EkaDevBox - Git](images/git.jpg)

### Webhook receiver

Receive Stripe and GitHub events on your local site. Check signatures, inspect each request and send it again.

![EkaDevBox - Webhook receiver](images/webhook.jpg)

### MCP server for AI assistants

Claude Code, Cursor, VS Code and Codex can work with your sites, databases and logs. You approve the changes, and deletions are confirmed every time.

![EkaDevBox - MCP server for AI assistants](images/mcp.jpg)

### Also included

- SQL editor, slow query finder and table backups
- Live PHP error monitor
- Scheduled tasks
- Mailpit for testing email
- Site cloning with its database
- Project checks, for example for leaked secrets and `.env` differences

![EkaDevBox - SQL editor, slow query finder and table backups](images/databases.jpg)

## Requirements

- Windows 10 or 11, 64-bit
- 4 GB of memory, 8 GB recommended
- 2 GB of free disk space, plus room for your projects

## Getting started

1. Download the installer from the download page and run it.
2. Open the package manager and install a web server, PHP and a database.
3. Add your first site and choose its domain.
4. Open the site in your browser.

![EkaDevBox - Open the package manager and install a web server, PHP and a database.](images/packages.jpg)

[Download](https://ekadevbox.ekasunucu.net.tr/en/download)

### Check the installer

The installer does not have a code signing certificate yet, so Windows may show a SmartScreen warning. Compare the SHA-256 value on the download page with your file before you run it:

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## Price

The trial has every feature for 7 days and needs no credit card. Paid licences are yearly. See the [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## Privacy

Your sites and databases stay on your computer. The app contacts our server for licence and update checks. Error reports are sent only if you allow it, and you see the full text first.

## Support

Found a bug or have an idea? Open an issue here. For account and payment questions use the contact page. Do not post licence keys, passwords or customer data in an issue.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [Website](https://ekadevbox.ekasunucu.net.tr/en/contact)

## Licence

EkaDevBox is commercial software. This repository holds product information, screenshots and the issue tracker. It does not contain the source code. The app interface is in Turkish; the website and documentation are in Turkish and English. [LICENSE](LICENSE)
