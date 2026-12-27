<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Windows için yerel web geliştirme ortamı

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox, bir web projesinin ihtiyaç duyduğu her şeyi Windows 10 ve 11'e kurar ve çalıştırır: Apache, Nginx, Caddy, PHP 5.6 - 8.6, MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Node.js, Python ve diğerleri. Her site kendi alan adıyla ve HTTPS sertifikasıyla açılır. XAMPP, WampServer, Laragon ve ServBay'e alternatiftir.

**[Web sitesi](https://ekadevbox.ekasunucu.net.tr) | [İndir](https://ekadevbox.ekasunucu.net.tr/download) | [Dokümanlar](https://ekadevbox.ekasunucu.net.tr/docs) | [Sürüm notları](https://ekadevbox.ekasunucu.net.tr/changelog) | [Sistem durumu](https://ekadevbox.ekasunucu.net.tr/status)**

EkaDevBox, hosting, sunucu ve yazılım hizmetleri veren [Eka Sunucu](https://www.ekasunucu.com/) tarafından geliştirildi.

![EkaDevBox: Windows için yerel web geliştirme ortamı](images/overview.jpg)

## Özellikler

### Her siteye kendi alan adı

Siteyi ekleyin, `https://magaza.test` gibi bir adresle açın. PHP sürümünü, belge kökünü ve php.ini ayarlarını site bazında seçin. Bir site, belirlediğiniz portta Node.js, Python veya Go uygulaması da çalıştırabilir.

![EkaDevBox - Her siteye kendi alan adı](images/sites.jpg)

### Web sunucusu, veritabanı ve önbellek

Apache, Nginx, Caddy, MySQL, MariaDB, PostgreSQL 16 - 18, MongoDB, Redis, Memcached, Meilisearch ve S3 uyumlu RustFS'i tek listeden kurun. İlk ayarı program yapar, `.env` dosyanızın satırlarını hazır verir.

![EkaDevBox - Web sunucusu, veritabanı ve önbellek](images/services.jpg)

### Her dilin birden fazla sürümü

Node.js, Python, Go, Java, .NET, Ruby, Bun, Deno ve Rust sürümlerini yan yana tutun. Sürümü projeye sabitleyin, terminal o klasörde onu kullansın.

![EkaDevBox - Her dilin birden fazla sürümü](images/languages.jpg)

### PHP 5.6 - 8.6 ve eklentiler

PHP sürümlerini yan yana çalıştırın. Redis, Imagick, MongoDB ve SQL Server gibi 23 ek eklentiyi, Xdebug'ı ve ionCube Loader'ı kurun.

![EkaDevBox - PHP 5.6 - 8.6 ve eklentiler](images/php-extensions.jpg)

### Ayar gerektirmeyen HTTPS

Eklediğiniz her site, kendini yenileyen yerel sertifikayla HTTPS üzerinden açılır. Alan adınız Cloudflare'deyse program Let's Encrypt sertifikası da alabilir.

![EkaDevBox - Ayar gerektirmeyen HTTPS](images/ssl.jpg)

### Yerel siteyi paylaşma

Siteyi Cloudflare Tunnel ile kendi alan adınızda yayınlayın veya müşteriniz için geçici bağlantı oluşturun. Modemde port açmazsınız.

![EkaDevBox - Yerel siteyi paylaşma](images/tunnel.jpg)

### Sunucuya yayınlama

Klasörünüzü SFTP, FTPS veya FTP ile barındırma hesabınızla karşılaştırın. Yalnızca seçtiğiniz dosyaları yükleyin, sunucuda değişen dosya için uyarı alın, yayını geri alın.

![EkaDevBox - Sunucuya yayınlama](images/publish.jpg)

### Git

Değişiklikleri satır satır görün, kaydedin, çekin, gönderin ve dalları yönetin. Git kurulu değilse program kurar.

![EkaDevBox - Git](images/git.jpg)

### Webhook alıcısı

Stripe ve GitHub olaylarını yerel sitenize alın. İmzayı denetleyin, isteği inceleyin ve yeniden gönderin.

![EkaDevBox - Webhook alıcısı](images/webhook.jpg)

### Yapay zekâ asistanları için MCP sunucusu

Claude Code, Cursor, VS Code ve Codex siteleriniz, veritabanlarınız ve günlüklerinizle çalışabilir. Değişiklikleri siz onaylarsınız, silme işlemi her seferinde sorulur.

![EkaDevBox - Yapay zekâ asistanları için MCP sunucusu](images/mcp.jpg)

### Diğer araçlar

- SQL ekranı, yavaş sorgu bulucu ve tablo yedekleri
- Canlı PHP hata izleme
- Zamanlanmış görevler
- E-posta denemek için Mailpit
- Siteyi veritabanıyla birlikte kopyalama
- Proje denetimleri, örneğin sızmış anahtar ve `.env` farkı

![EkaDevBox - SQL ekranı, yavaş sorgu bulucu ve tablo yedekleri](images/databases.jpg)

## Gereksinimler

- Windows 10 veya 11, 64 bit
- 4 GB bellek, önerilen 8 GB
- 2 GB boş disk alanı ve projeleriniz için yer

## Başlangıç

1. Kurulum dosyasını indirme sayfasından alıp çalıştırın.
2. Paket Yöneticisi'nden web sunucusu, PHP ve veritabanı kurun.
3. İlk sitenizi ekleyin ve alan adını seçin.
4. Siteyi tarayıcıda açın.

![EkaDevBox - Paket Yöneticisi'nden web sunucusu, PHP ve veritabanı kurun.](images/packages.jpg)

[İndir](https://ekadevbox.ekasunucu.net.tr/download)

### Kurulum dosyasını doğrulama

Kurulum dosyasının henüz kod imzalama sertifikası yok, bu yüzden Windows SmartScreen uyarısı gösterebilir. Çalıştırmadan önce indirme sayfasındaki SHA-256 değerini dosyanızla karşılaştırın:

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## Fiyat

Deneme sürümü 7 gün boyunca bütün özellikleri içerir, kredi kartı istemez. Ücretli lisanslar yıllıktır. Ayrıntılar: [ekadevbox.ekasunucu.net.tr/pricing](https://ekadevbox.ekasunucu.net.tr/pricing)

## Gizlilik

Siteleriniz ve veritabanlarınız bilgisayarınızda kalır. Program, lisans ve güncelleme denetimi için sunucumuza bağlanır. Hata raporu yalnızca izin verirseniz gider, metnin tamamını önce görürsünüz.

## Destek

Hata mı buldunuz, öneriniz mi var? Buradan kayıt açın. Hesap ve ödeme soruları için iletişim sayfasını kullanın. Kayda lisans anahtarı, parola veya müşteri verisi yazmayın.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [Web sitesi](https://ekadevbox.ekasunucu.net.tr/contact)

## Lisans

EkaDevBox ticari bir yazılımdır. Bu depoda ürün bilgisi, ekran görüntüleri ve hata kayıtları bulunur, kaynak kod bulunmaz. Program arayüzü Türkçedir; site ve dokümanlar Türkçe ve İngilizcedir. [LICENSE](LICENSE)
