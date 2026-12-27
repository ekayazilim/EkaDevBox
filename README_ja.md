<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Windows 向けローカル Web 開発環境

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox は、Web プロジェクトに必要なものを Windows 10 と 11 にまとめてインストールして実行します。Apache、Nginx、Caddy、PHP 5.6 から 8.6、MySQL、MariaDB、PostgreSQL、MongoDB、Redis、Node.js、Python などに対応しています。サイトごとに専用のドメインと HTTPS 証明書が用意されます。XAMPP、WampServer、Laragon、ServBay の代わりに使えます。

**[Web サイト](https://ekadevbox.ekasunucu.net.tr/en) | [ダウンロード](https://ekadevbox.ekasunucu.net.tr/en/download) | [ドキュメント](https://ekadevbox.ekasunucu.net.tr/en/docs) | [リリースノート](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [システム状況](https://ekadevbox.ekasunucu.net.tr/en/status)**

EkaDevBox は、ホスティング、サーバー、ソフトウェアを提供するトルコの企業 [Eka Sunucu](https://www.ekasunucu.com/en) が開発しています。

![EkaDevBox: Windows 向けローカル Web 開発環境](images/overview.jpg)

## 機能

### サイトごとの専用ドメイン

サイトを追加すると `https://shop.test` のようなアドレスで開けます。PHP のバージョン、ドキュメントルート、php.ini の設定はサイトごとに選べます。指定したポートで Node.js、Python、Go のアプリを動かすこともできます。

![EkaDevBox - サイトごとの専用ドメイン](images/sites.jpg)

### Web サーバー、データベース、キャッシュ

Apache、Nginx、Caddy、MySQL、MariaDB、PostgreSQL 16 から 18、MongoDB、Redis、Memcached、Meilisearch、S3 互換の RustFS を一つの一覧からインストールできます。初期設定はアプリが行い、`.env` ファイル用の行も用意します。

![EkaDevBox - Web サーバー、データベース、キャッシュ](images/services.jpg)

### 各言語の複数バージョン

Node.js、Python、Go、Java、.NET、Ruby、Bun、Deno、Rust の複数バージョンを共存させられます。プロジェクトにバージョンを固定すると、そのフォルダーのターミナルで使われます。

![EkaDevBox - 各言語の複数バージョン](images/languages.jpg)

### PHP 5.6 から 8.6 と拡張機能

複数の PHP を並行して実行できます。Redis、Imagick、MongoDB、SQL Server など 23 の追加拡張、Xdebug、ionCube Loader をインストールできます。

![EkaDevBox - PHP 5.6 から 8.6 と拡張機能](images/php-extensions.jpg)

### 設定不要の HTTPS

新しいサイトは、自動更新されるローカル証明書を使って HTTPS で開きます。ドメインが Cloudflare にある場合は Let's Encrypt の証明書も取得できます。

![EkaDevBox - 設定不要の HTTPS](images/ssl.jpg)

### ローカルサイトの共有

Cloudflare Tunnel で自分のドメインに公開したり、顧客用の一時リンクを作成したりできます。ルーターのポート開放は不要です。

![EkaDevBox - ローカルサイトの共有](images/tunnel.jpg)

### サーバーへの公開

SFTP、FTPS、FTP でフォルダーとホスティング先を比較します。選んだファイルだけをアップロードし、サーバー側で変更されたファイルは警告で確認でき、公開を元に戻すこともできます。

![EkaDevBox - サーバーへの公開](images/publish.jpg)

### Git

変更を行単位で確認し、コミット、プル、プッシュ、ブランチ管理ができます。Git がない場合はアプリからインストールできます。

![EkaDevBox - Git](images/git.jpg)

### Webhook レシーバー

Stripe や GitHub のイベントをローカルサイトで受信できます。署名の検証、リクエストの確認、再送信に対応しています。

![EkaDevBox - Webhook レシーバー](images/webhook.jpg)

### AI アシスタント向け MCP サーバー

Claude Code、Cursor、VS Code、Codex がサイト、データベース、ログを扱えます。変更はあなたが承認し、削除は毎回確認されます。

![EkaDevBox - AI アシスタント向け MCP サーバー](images/mcp.jpg)

### その他のツール

- SQL エディター、低速クエリの検出、テーブルのバックアップ
- PHP エラーのリアルタイム表示
- スケジュールタスク
- メールのテスト用 Mailpit
- データベースを含むサイトの複製
- 漏えいした鍵や `.env` の差分などのプロジェクト検査

![EkaDevBox - SQL エディター、低速クエリの検出、テーブルのバックアップ](images/databases.jpg)

## 動作環境

- Windows 10 または 11（64 ビット）
- メモリ 4 GB、推奨 8 GB
- 空きディスク容量 2 GB とプロジェクト用の領域

## はじめに

1. ダウンロードページからインストーラーを入手して実行します。
2. パッケージマネージャーで Web サーバー、PHP、データベースをインストールします。
3. 最初のサイトを追加してドメインを選びます。
4. ブラウザーでサイトを開きます。

![EkaDevBox - パッケージマネージャーで Web サーバー、PHP、データベースをインストールします。](images/packages.jpg)

[ダウンロード](https://ekadevbox.ekasunucu.net.tr/en/download)

### インストーラーの確認

インストーラーにはまだコード署名証明書がないため、Windows が SmartScreen の警告を表示することがあります。実行する前に、ダウンロードページの SHA-256 値と手元のファイルを比較してください。

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## 価格

体験版は 7 日間すべての機能を利用でき、クレジットカードは不要です。有料ライセンスは 1 年単位です。詳細： [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## プライバシー

サイトとデータベースはお使いのパソコンに残ります。アプリはライセンスと更新の確認のために当社のサーバーに接続します。エラー報告は許可した場合にだけ送信され、送信前に全文を確認できます。

## サポート

不具合やご提案は、ここで issue を作成してください。アカウントや支払いについてはお問い合わせページをご利用ください。ライセンスキー、パスワード、顧客データは投稿しないでください。

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [Web サイト](https://ekadevbox.ekasunucu.net.tr/en/contact)

## ライセンス

EkaDevBox は商用ソフトウェアです。このリポジトリには製品情報、スクリーンショット、issue があり、ソースコードは含まれません。アプリの画面はトルコ語、Web サイトとドキュメントはトルコ語と英語です。 [LICENSE](LICENSE)
