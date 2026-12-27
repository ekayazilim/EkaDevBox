<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Локальная среда веб-разработки для Windows

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox устанавливает и запускает в Windows 10 и 11 всё, что нужно веб-проекту: Apache, Nginx, Caddy, PHP от 5.6 до 8.6, MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Node.js, Python и другое. У каждого сайта свой домен и сертификат HTTPS. Это альтернатива XAMPP, WampServer, Laragon и ServBay.

**[Сайт](https://ekadevbox.ekasunucu.net.tr/en) | [Скачать](https://ekadevbox.ekasunucu.net.tr/en/download) | [Документация](https://ekadevbox.ekasunucu.net.tr/en/docs) | [История версий](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [Состояние системы](https://ekadevbox.ekasunucu.net.tr/en/status)**

EkaDevBox разрабатывает [Eka Sunucu](https://www.ekasunucu.com/en), турецкая компания, которая занимается хостингом, серверами и программным обеспечением.

![EkaDevBox: Локальная среда веб-разработки для Windows](images/overview.jpg)

## Возможности

### Свой домен для каждого сайта

Добавьте сайт и откройте его по адресу вида `https://shop.test`. Версия PHP, корневая папка и настройки php.ini задаются для каждого сайта. Сайт может также запускать приложение на Node.js, Python или Go на выбранном порту.

![EkaDevBox - Свой домен для каждого сайта](images/sites.jpg)

### Веб-серверы, базы данных и кэш

Устанавливайте Apache, Nginx, Caddy, MySQL, MariaDB, PostgreSQL 16-18, MongoDB, Redis, Memcached, Meilisearch и S3-совместимое хранилище RustFS из одного списка. Программа выполняет первую настройку и даёт готовые строки для файла `.env`.

![EkaDevBox - Веб-серверы, базы данных и кэш](images/services.jpg)

### Несколько версий каждого языка

Держите рядом несколько версий Node.js, Python, Go, Java, .NET, Ruby, Bun, Deno и Rust. Закрепите версию за проектом, и терминал будет использовать её в этой папке.

![EkaDevBox - Несколько версий каждого языка](images/languages.jpg)

### PHP от 5.6 до 8.6 и расширения

Запускайте версии PHP параллельно. Доступны 23 дополнительных расширения, включая Redis, Imagick, MongoDB и SQL Server, а также Xdebug и ionCube Loader.

![EkaDevBox - PHP от 5.6 до 8.6 и расширения](images/php-extensions.jpg)

### HTTPS без настройки

Каждый новый сайт открывается по HTTPS с локальным сертификатом, который продлевается сам. Если домен в Cloudflare, программа может получить и сертификат Let's Encrypt.

![EkaDevBox - HTTPS без настройки](images/ssl.jpg)

### Доступ к локальному сайту

Опубликуйте сайт на своём домене через Cloudflare Tunnel или создайте временную ссылку для клиента. Открывать порты на роутере не нужно.

![EkaDevBox - Доступ к локальному сайту](images/tunnel.jpg)

### Публикация на сервер

Сравните папку с хостингом по SFTP, FTPS или FTP. Загружайте только выбранные файлы, получайте предупреждение, если файл изменился на сервере, и отменяйте публикацию.

![EkaDevBox - Публикация на сервер](images/publish.jpg)

### Git

Просматривайте изменения построчно, делайте commit, pull и push, управляйте ветками. Если Git не установлен, программа может его поставить.

![EkaDevBox - Git](images/git.jpg)

### Приём вебхуков

Получайте события Stripe и GitHub на локальный сайт. Проверяйте подписи, изучайте запросы и отправляйте их повторно.

![EkaDevBox - Приём вебхуков](images/webhook.jpg)

### MCP-сервер для ИИ-ассистентов

Claude Code, Cursor, VS Code и Codex могут работать с вашими сайтами, базами данных и журналами. Изменения одобряете вы, а удаление подтверждается каждый раз.

![EkaDevBox - MCP-сервер для ИИ-ассистентов](images/mcp.jpg)

### Также есть

- SQL-редактор, поиск медленных запросов и резервные копии таблиц
- Ошибки PHP в реальном времени
- Задачи по расписанию
- Mailpit для проверки писем
- Копирование сайта вместе с базой данных
- Проверки проекта, например поиск раскрытых ключей и различий в `.env`

![EkaDevBox - SQL-редактор, поиск медленных запросов и резервные копии таблиц](images/databases.jpg)

## Требования

- Windows 10 или 11, 64 бита
- 4 ГБ памяти, рекомендуется 8 ГБ
- 2 ГБ свободного места и место для ваших проектов

## Начало работы

1. Скачайте установщик со страницы загрузки и запустите его.
2. В менеджере пакетов установите веб-сервер, PHP и базу данных.
3. Добавьте первый сайт и выберите домен.
4. Откройте сайт в браузере.

![EkaDevBox - В менеджере пакетов установите веб-сервер, PHP и базу данных.](images/packages.jpg)

[Скачать](https://ekadevbox.ekasunucu.net.tr/en/download)

### Проверка установщика

У установщика пока нет сертификата подписи кода, поэтому Windows может показать предупреждение SmartScreen. Перед запуском сравните значение SHA-256 на странице загрузки со своим файлом:

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## Цена

Пробная версия содержит все функции в течение 7 дней и не требует карты. Платные лицензии действуют год. Подробнее: [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## Конфиденциальность

Ваши сайты и базы данных остаются на компьютере. Программа обращается к нашему серверу для проверки лицензии и обновлений. Отчёты об ошибках отправляются только с вашего разрешения, и сначала вы видите полный текст.

## Поддержка

Нашли ошибку или есть идея? Создайте issue здесь. По вопросам аккаунта и оплаты используйте страницу контактов. Не публикуйте лицензионные ключи, пароли и данные клиентов.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [Сайт](https://ekadevbox.ekasunucu.net.tr/en/contact)

## Лицензия

EkaDevBox - коммерческая программа. В этом репозитории находятся описание продукта, снимки экрана и issues, исходного кода здесь нет. Интерфейс программы на турецком языке; сайт и документация на турецком и английском. [LICENSE](LICENSE)
