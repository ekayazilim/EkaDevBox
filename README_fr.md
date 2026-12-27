<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Environnement de développement web local pour Windows

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox installe et exécute sous Windows 10 et 11 tout ce dont un projet web a besoin : Apache, Nginx, Caddy, PHP 5.6 à 8.6, MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Node.js, Python et d'autres. Chaque site reçoit son propre domaine et un certificat HTTPS. C'est une alternative à XAMPP, WampServer, Laragon et ServBay.

**[Site web](https://ekadevbox.ekasunucu.net.tr/en) | [Télécharger](https://ekadevbox.ekasunucu.net.tr/en/download) | [Documentation](https://ekadevbox.ekasunucu.net.tr/en/docs) | [Notes de version](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [État du système](https://ekadevbox.ekasunucu.net.tr/en/status)**

EkaDevBox est développé par [Eka Sunucu](https://www.ekasunucu.com/en), une entreprise turque d'hébergement, de serveurs et de logiciels.

![EkaDevBox: Environnement de développement web local pour Windows](images/overview.jpg)

## Fonctionnalités

### Un domaine pour chaque site

Ajoutez un site et ouvrez-le à une adresse comme `https://shop.test`. La version de PHP, la racine et les réglages php.ini se choisissent site par site. Un site peut aussi exécuter une application Node.js, Python ou Go sur le port de votre choix.

![EkaDevBox - Un domaine pour chaque site](images/sites.jpg)

### Serveurs web, bases de données et caches

Installez Apache, Nginx, Caddy, MySQL, MariaDB, PostgreSQL 16 à 18, MongoDB, Redis, Memcached, Meilisearch et RustFS, compatible S3, depuis une seule liste. Le logiciel fait la configuration initiale et fournit les lignes de votre fichier `.env`.

![EkaDevBox - Serveurs web, bases de données et caches](images/services.jpg)

### Plusieurs versions de chaque langage

Gardez côte à côte plusieurs versions de Node.js, Python, Go, Java, .NET, Ruby, Bun, Deno et Rust. Fixez une version pour un projet et le terminal l'utilise dans ce dossier.

![EkaDevBox - Plusieurs versions de chaque langage](images/languages.jpg)

### PHP 5.6 à 8.6 et extensions

Exécutez plusieurs versions de PHP en parallèle. Installez 23 extensions supplémentaires, dont Redis, Imagick, MongoDB et SQL Server, ainsi que Xdebug et ionCube Loader.

![EkaDevBox - PHP 5.6 à 8.6 et extensions](images/php-extensions.jpg)

### HTTPS sans configuration

Chaque nouveau site s'ouvre en HTTPS avec un certificat local renouvelé automatiquement. Si votre domaine est chez Cloudflare, le logiciel peut aussi obtenir un certificat Let's Encrypt.

![EkaDevBox - HTTPS sans configuration](images/ssl.jpg)

### Partager un site local

Publiez un site sur votre propre domaine avec Cloudflare Tunnel ou créez un lien temporaire pour un client. Aucun port à ouvrir sur votre box.

![EkaDevBox - Partager un site local](images/tunnel.jpg)

### Publier sur votre serveur

Comparez votre dossier avec votre hébergement en SFTP, FTPS ou FTP. N'envoyez que les fichiers choisis, soyez averti si un fichier a changé sur le serveur et annulez une publication.

![EkaDevBox - Publier sur votre serveur](images/publish.jpg)

### Git

Consultez les modifications ligne par ligne, validez, récupérez, envoyez et gérez les branches. Le logiciel peut installer Git s'il est absent.

![EkaDevBox - Git](images/git.jpg)

### Récepteur de webhooks

Recevez les événements Stripe et GitHub sur votre site local. Vérifiez les signatures, examinez chaque requête et renvoyez-la.

![EkaDevBox - Récepteur de webhooks](images/webhook.jpg)

### Serveur MCP pour assistants IA

Claude Code, Cursor, VS Code et Codex peuvent travailler avec vos sites, bases de données et journaux. Vous approuvez les modifications, et chaque suppression est confirmée.

![EkaDevBox - Serveur MCP pour assistants IA](images/mcp.jpg)

### Également inclus

- Éditeur SQL, recherche des requêtes lentes et sauvegarde de tables
- Suivi des erreurs PHP en direct
- Tâches planifiées
- Mailpit pour tester les e-mails
- Clonage d'un site avec sa base de données
- Contrôles de projet, par exemple secrets exposés et différences de `.env`

![EkaDevBox - Éditeur SQL, recherche des requêtes lentes et sauvegarde de tables](images/databases.jpg)

## Configuration requise

- Windows 10 ou 11, 64 bits
- 4 Go de mémoire, 8 Go recommandés
- 2 Go d'espace libre, plus la place de vos projets

## Premiers pas

1. Téléchargez le programme d'installation depuis la page de téléchargement et lancez-le.
2. Installez un serveur web, PHP et une base de données depuis le gestionnaire de paquets.
3. Ajoutez votre premier site et choisissez son domaine.
4. Ouvrez le site dans votre navigateur.

![EkaDevBox - Installez un serveur web, PHP et une base de données depuis le gestionnaire de paquets.](images/packages.jpg)

[Télécharger](https://ekadevbox.ekasunucu.net.tr/en/download)

### Vérifier le programme d'installation

Le programme d'installation n'a pas encore de certificat de signature, Windows peut donc afficher un avertissement SmartScreen. Avant de le lancer, comparez la valeur SHA-256 de la page de téléchargement avec votre fichier :

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## Prix

L'essai comprend toutes les fonctionnalités pendant 7 jours, sans carte bancaire. Les licences payantes sont annuelles. Détails : [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## Confidentialité

Vos sites et bases de données restent sur votre ordinateur. Le logiciel contacte notre serveur pour vérifier la licence et les mises à jour. Les rapports d'erreur ne partent qu'avec votre accord, et vous voyez d'abord le texte complet.

## Assistance

Un bug ou une idée ? Ouvrez un ticket ici. Pour les questions de compte et de paiement, utilisez la page de contact. Ne publiez ni clé de licence, ni mot de passe, ni données de clients.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [Site web](https://ekadevbox.ekasunucu.net.tr/en/contact)

## Licence

EkaDevBox est un logiciel commercial. Ce dépôt contient des informations sur le produit, des captures d'écran et le suivi des tickets, mais pas le code source. L'interface du logiciel est en turc ; le site et la documentation sont en turc et en anglais. [LICENSE](LICENSE)
