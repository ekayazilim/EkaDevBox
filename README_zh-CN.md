<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Windows 本地 Web 开发环境

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox 可在 Windows 10 和 11 上安装并运行 Web 项目所需的一切：Apache、Nginx、Caddy、PHP 5.6 至 8.6、MySQL、MariaDB、PostgreSQL、MongoDB、Redis、Node.js、Python 等。每个网站都有自己的域名和 HTTPS 证书。它可以替代 XAMPP、WampServer、Laragon 和 ServBay。

**[官网](https://ekadevbox.ekasunucu.net.tr/en) | [下载](https://ekadevbox.ekasunucu.net.tr/en/download) | [文档](https://ekadevbox.ekasunucu.net.tr/en/docs) | [更新日志](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [系统状态](https://ekadevbox.ekasunucu.net.tr/en/status)**

EkaDevBox 由土耳其的主机、服务器和软件公司 [Eka Sunucu](https://www.ekasunucu.com/en) 开发。

![EkaDevBox: Windows 本地 Web 开发环境](images/overview.jpg)

## 功能

### 每个网站使用独立域名

添加网站后，用 `https://shop.test` 这样的地址打开。PHP 版本、根目录和 php.ini 设置可按网站单独选择。网站也可以在您指定的端口上运行 Node.js、Python 或 Go 应用。

![EkaDevBox - 每个网站使用独立域名](images/sites.jpg)

### Web 服务器、数据库和缓存

在同一列表中安装 Apache、Nginx、Caddy、MySQL、MariaDB、PostgreSQL 16 至 18、MongoDB、Redis、Memcached、Meilisearch 和兼容 S3 的 RustFS。软件完成初始设置，并提供可直接粘贴到 `.env` 文件的内容。

![EkaDevBox - Web 服务器、数据库和缓存](images/services.jpg)

### 多种语言，多个版本

Node.js、Python、Go、Java、.NET、Ruby、Bun、Deno 和 Rust 的多个版本可以并存。为项目固定版本后，终端会在该文件夹中使用它。

![EkaDevBox - 多种语言，多个版本](images/languages.jpg)

### PHP 5.6 至 8.6 及扩展

多个 PHP 版本可同时运行。可安装 Redis、Imagick、MongoDB、SQL Server 等 23 个额外扩展，以及 Xdebug 和 ionCube Loader。

![EkaDevBox - PHP 5.6 至 8.6 及扩展](images/php-extensions.jpg)

### 无需配置的 HTTPS

每个新网站都使用自动续期的本地证书，通过 HTTPS 打开。如果域名托管在 Cloudflare，软件还可以获取 Let's Encrypt 证书。

![EkaDevBox - 无需配置的 HTTPS](images/ssl.jpg)

### 分享本地网站

通过 Cloudflare Tunnel 将网站发布到自己的域名，或为客户创建临时链接。无需在路由器上开放端口。

![EkaDevBox - 分享本地网站](images/tunnel.jpg)

### 发布到服务器

通过 SFTP、FTPS 或 FTP 将本地文件夹与主机空间进行比较。只上传选中的文件，服务器上的文件有改动时会收到提醒，并可撤销发布。

![EkaDevBox - 发布到服务器](images/publish.jpg)

### Git

逐行查看改动，提交、拉取、推送并管理分支。如果没有安装 Git，软件可以代为安装。

![EkaDevBox - Git](images/git.jpg)

### Webhook 接收器

在本地网站接收 Stripe 和 GitHub 事件。验证签名、查看请求并重新发送。

![EkaDevBox - Webhook 接收器](images/webhook.jpg)

### 面向 AI 助手的 MCP 服务器

Claude Code、Cursor、VS Code 和 Codex 可以操作您的网站、数据库和日志。更改由您批准，删除操作每次都需要确认。

![EkaDevBox - 面向 AI 助手的 MCP 服务器](images/mcp.jpg)

### 其他工具

- SQL 编辑器、慢查询查找和数据表备份
- 实时 PHP 错误监控
- 计划任务
- 用于测试邮件的 Mailpit
- 连同数据库一起克隆网站
- 项目检查，例如泄露的密钥和 `.env` 差异

![EkaDevBox - SQL 编辑器、慢查询查找和数据表备份](images/databases.jpg)

## 系统要求

- Windows 10 或 11，64 位
- 4 GB 内存，建议 8 GB
- 2 GB 可用磁盘空间，另加项目所需空间

## 快速开始

1. 从下载页面获取安装程序并运行。
2. 在软件包管理器中安装 Web 服务器、PHP 和数据库。
3. 添加第一个网站并选择域名。
4. 在浏览器中打开网站。

![EkaDevBox - 在软件包管理器中安装 Web 服务器、PHP 和数据库。](images/packages.jpg)

[下载](https://ekadevbox.ekasunucu.net.tr/en/download)

### 校验安装程序

安装程序目前还没有代码签名证书，因此 Windows 可能显示 SmartScreen 警告。运行前，请将下载页面上的 SHA-256 值与您的文件进行比较：

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## 价格

试用版在 7 天内提供全部功能，无需信用卡。付费许可证按年计算。详情： [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## 隐私

您的网站和数据库保留在自己的电脑上。软件会连接我们的服务器检查许可证和更新。错误报告仅在您允许时发送，发送前可以看到全文。

## 支持

发现错误或有建议？请在此提交 issue。账户和付款问题请使用联系页面。请勿在 issue 中发布许可证密钥、密码或客户数据。

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [官网](https://ekadevbox.ekasunucu.net.tr/en/contact)

## 许可

EkaDevBox 是商业软件。本仓库包含产品信息、截图和 issue，不包含源代码。软件界面为土耳其语；网站和文档提供土耳其语和英语。 [LICENSE](LICENSE)
