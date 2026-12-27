<div dir="rtl">

<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: بيئة تطوير ويب محلية لنظام Windows

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

يثبّت EkaDevBox كل ما يحتاجه مشروع الويب ويشغّله على Windows 10 و11: ‏Apache وNginx وCaddy وPHP من 5.6 إلى 8.6 وMySQL وMariaDB وPostgreSQL وMongoDB وRedis وNode.js وPython وغيرها. لكل موقع نطاقه الخاص وشهادة HTTPS. وهو بديل عن XAMPP وWampServer وLaragon وServBay.

**[الموقع](https://ekadevbox.ekasunucu.net.tr/en) | [تنزيل](https://ekadevbox.ekasunucu.net.tr/en/download) | [الوثائق](https://ekadevbox.ekasunucu.net.tr/en/docs) | [ملاحظات الإصدار](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [حالة النظام](https://ekadevbox.ekasunucu.net.tr/en/status)**

تطوّر EkaDevBox شركة [Eka Sunucu](https://www.ekasunucu.com/en) التركية المتخصصة في الاستضافة والخوادم والبرمجيات.

![EkaDevBox: بيئة تطوير ويب محلية لنظام Windows](images/overview.jpg)

## الميزات

### نطاق خاص لكل موقع

أضف موقعًا وافتحه على عنوان مثل `https://shop.test`. اختر إصدار PHP والمجلد الجذر وإعدادات php.ini لكل موقع. ويمكن للموقع أيضًا تشغيل تطبيق Node.js أو Python أو Go على المنفذ الذي تحدده.

![EkaDevBox - نطاق خاص لكل موقع](images/sites.jpg)

### خوادم الويب وقواعد البيانات والتخزين المؤقت

ثبّت Apache وNginx وCaddy وMySQL وMariaDB وPostgreSQL من 16 إلى 18 وMongoDB وRedis وMemcached وMeilisearch وRustFS المتوافق مع S3 من قائمة واحدة. يتولى البرنامج الإعداد الأول ويعطيك الأسطر اللازمة لملف `.env`.

![EkaDevBox - خوادم الويب وقواعد البيانات والتخزين المؤقت](images/services.jpg)

### عدة إصدارات من كل لغة

احتفظ بعدة إصدارات من Node.js وPython وGo وJava و.NET وRuby وBun وDeno وRust معًا. ثبّت إصدارًا لمشروع فتستخدمه الطرفية في ذلك المجلد.

![EkaDevBox - عدة إصدارات من كل لغة](images/languages.jpg)

### PHP من 5.6 إلى 8.6 والإضافات

شغّل إصدارات PHP جنبًا إلى جنب. ثبّت 23 إضافة أخرى مثل Redis وImagick وMongoDB وSQL Server، إضافةً إلى Xdebug وionCube Loader.

![EkaDevBox - PHP من 5.6 إلى 8.6 والإضافات](images/php-extensions.jpg)

### HTTPS دون إعداد

يُفتح كل موقع جديد عبر HTTPS بشهادة محلية تتجدد تلقائيًا. وإذا كان نطاقك على Cloudflare فيمكن للبرنامج الحصول على شهادة Let's Encrypt أيضًا.

![EkaDevBox - HTTPS دون إعداد](images/ssl.jpg)

### مشاركة موقع محلي

انشر الموقع على نطاقك عبر Cloudflare Tunnel أو أنشئ رابطًا مؤقتًا لعميلك. لا حاجة إلى فتح منافذ في جهاز التوجيه.

![EkaDevBox - مشاركة موقع محلي](images/tunnel.jpg)

### النشر على الخادم

قارن مجلدك بحساب الاستضافة عبر SFTP أو FTPS أو FTP. ارفع الملفات التي تختارها فقط، واحصل على تنبيه إذا تغيّر ملف على الخادم، وتراجع عن النشر عند الحاجة.

![EkaDevBox - النشر على الخادم](images/publish.jpg)

### Git

اعرض التغييرات سطرًا بسطر، ونفّذ commit وpull وpush، وأدر الفروع. يمكن للبرنامج تثبيت Git إن لم يكن موجودًا.

![EkaDevBox - Git](images/git.jpg)

### مستقبِل Webhook

استقبل أحداث Stripe وGitHub على موقعك المحلي. تحقق من التوقيع وافحص كل طلب وأعد إرساله.

![EkaDevBox - مستقبِل Webhook](images/webhook.jpg)

### خادم MCP لمساعدي الذكاء الاصطناعي

يمكن لـ Claude Code وCursor وVS Code وCodex العمل مع مواقعك وقواعد بياناتك وسجلاتك. أنت توافق على التغييرات، ويُطلب تأكيد الحذف في كل مرة.

![EkaDevBox - خادم MCP لمساعدي الذكاء الاصطناعي](images/mcp.jpg)

### أدوات أخرى

- محرر SQL والبحث عن الاستعلامات البطيئة ونسخ احتياطي للجداول
- عرض أخطاء PHP مباشرة
- مهام مجدولة
- Mailpit لاختبار البريد
- استنساخ الموقع مع قاعدة بياناته
- فحوص للمشروع، مثل المفاتيح المكشوفة واختلافات `.env`

![EkaDevBox - محرر SQL والبحث عن الاستعلامات البطيئة ونسخ احتياطي للجداول](images/databases.jpg)

## المتطلبات

- Windows 10 أو 11، إصدار 64 بت
- ذاكرة 4 غيغابايت، ويُنصح بـ 8
- مساحة حرة 2 غيغابايت، إضافةً إلى مساحة مشاريعك

## البدء

1. نزّل برنامج التثبيت من صفحة التنزيل وشغّله.
2. ثبّت خادم ويب وPHP وقاعدة بيانات من مدير الحزم.
3. أضف موقعك الأول واختر نطاقه.
4. افتح الموقع في المتصفح.

![EkaDevBox - ثبّت خادم ويب وPHP وقاعدة بيانات من مدير الحزم.](images/packages.jpg)

[تنزيل](https://ekadevbox.ekasunucu.net.tr/en/download)

### التحقق من ملف التثبيت

لا يملك برنامج التثبيت شهادة توقيع حتى الآن، لذلك قد يعرض Windows تحذير SmartScreen. قبل تشغيله قارن قيمة SHA-256 في صفحة التنزيل بملفك:

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## السعر

تتضمن النسخة التجريبية كل الميزات لمدة 7 أيام دون بطاقة ائتمان. التراخيص المدفوعة سنوية. التفاصيل: [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## الخصوصية

تبقى مواقعك وقواعد بياناتك على جهازك. يتصل البرنامج بخادمنا للتحقق من الترخيص والتحديثات. لا تُرسل تقارير الأخطاء إلا بإذنك، وترى النص كاملًا قبل ذلك.

## الدعم

وجدت خطأ أو لديك فكرة؟ افتح issue هنا. لأسئلة الحساب والدفع استخدم صفحة الاتصال. لا تنشر مفاتيح الترخيص أو كلمات المرور أو بيانات العملاء.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [الموقع](https://ekadevbox.ekasunucu.net.tr/en/contact)

## الترخيص

EkaDevBox برنامج تجاري. يحتوي هذا المستودع على معلومات المنتج ولقطات الشاشة والـ issues، ولا يحتوي على الشيفرة المصدرية. واجهة البرنامج باللغة التركية؛ والموقع والوثائق بالتركية والإنجليزية. [LICENSE](LICENSE)

</div>
