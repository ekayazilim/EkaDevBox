<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Entorno de desarrollo web local para Windows

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox instala y ejecuta en Windows 10 y 11 todo lo que necesita un proyecto web: Apache, Nginx, Caddy, PHP 5.6 a 8.6, MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Node.js, Python y más. Cada sitio tiene su propio dominio y certificado HTTPS. Es una alternativa a XAMPP, WampServer, Laragon y ServBay.

**[Sitio web](https://ekadevbox.ekasunucu.net.tr/en) | [Descargar](https://ekadevbox.ekasunucu.net.tr/en/download) | [Documentación](https://ekadevbox.ekasunucu.net.tr/en/docs) | [Notas de versión](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [Estado del sistema](https://ekadevbox.ekasunucu.net.tr/en/status)**

EkaDevBox está desarrollado por [Eka Sunucu](https://www.ekasunucu.com/en), una empresa turca de hosting, servidores y software.

![EkaDevBox: Entorno de desarrollo web local para Windows](images/overview.jpg)

## Funciones

### Un dominio para cada sitio

Añade un sitio y ábrelo en una dirección como `https://shop.test`. Elige la versión de PHP, la carpeta raíz y los ajustes de php.ini de cada sitio. Un sitio también puede ejecutar una aplicación Node.js, Python o Go en el puerto que elijas.

![EkaDevBox - Un dominio para cada sitio](images/sites.jpg)

### Servidores web, bases de datos y cachés

Instala Apache, Nginx, Caddy, MySQL, MariaDB, PostgreSQL 16 a 18, MongoDB, Redis, Memcached, Meilisearch y RustFS, compatible con S3, desde una sola lista. El programa hace la configuración inicial y te da las líneas para tu archivo `.env`.

![EkaDevBox - Servidores web, bases de datos y cachés](images/services.jpg)

### Varias versiones de cada lenguaje

Mantén varias versiones de Node.js, Python, Go, Java, .NET, Ruby, Bun, Deno y Rust a la vez. Fija una versión en un proyecto y la terminal la usará en esa carpeta.

![EkaDevBox - Varias versiones de cada lenguaje](images/languages.jpg)

### PHP 5.6 a 8.6 y extensiones

Ejecuta varias versiones de PHP en paralelo. Instala 23 extensiones adicionales, como Redis, Imagick, MongoDB y SQL Server, además de Xdebug e ionCube Loader.

![EkaDevBox - PHP 5.6 a 8.6 y extensiones](images/php-extensions.jpg)

### HTTPS sin configuración

Cada sitio nuevo se abre por HTTPS con un certificado local que se renueva solo. Si tu dominio está en Cloudflare, el programa también puede obtener un certificado de Let's Encrypt.

![EkaDevBox - HTTPS sin configuración](images/ssl.jpg)

### Compartir un sitio local

Publica un sitio en tu propio dominio con Cloudflare Tunnel o crea un enlace temporal para un cliente. No hace falta abrir puertos en el router.

![EkaDevBox - Compartir un sitio local](images/tunnel.jpg)

### Publicar en tu servidor

Compara tu carpeta con tu alojamiento por SFTP, FTPS o FTP. Sube solo los archivos que elijas, recibe un aviso si un archivo cambió en el servidor y deshaz una publicación.

![EkaDevBox - Publicar en tu servidor](images/publish.jpg)

### Git

Consulta los cambios línea por línea, confirma, descarga, envía y gestiona ramas. El programa puede instalar Git si no lo tienes.

![EkaDevBox - Git](images/git.jpg)

### Receptor de webhooks

Recibe eventos de Stripe y GitHub en tu sitio local. Comprueba las firmas, revisa cada petición y vuelve a enviarla.

![EkaDevBox - Receptor de webhooks](images/webhook.jpg)

### Servidor MCP para asistentes de IA

Claude Code, Cursor, VS Code y Codex pueden trabajar con tus sitios, bases de datos y registros. Tú apruebas los cambios y cada borrado se confirma.

![EkaDevBox - Servidor MCP para asistentes de IA](images/mcp.jpg)

### También incluye

- Editor SQL, buscador de consultas lentas y copias de tablas
- Errores de PHP en directo
- Tareas programadas
- Mailpit para probar correos
- Clonación de sitios con su base de datos
- Comprobaciones de proyecto, como claves expuestas y diferencias de `.env`

![EkaDevBox - Editor SQL, buscador de consultas lentas y copias de tablas](images/databases.jpg)

## Requisitos

- Windows 10 u 11 de 64 bits
- 4 GB de memoria, 8 GB recomendados
- 2 GB de disco libre, más el espacio de tus proyectos

## Primeros pasos

1. Descarga el instalador desde la página de descarga y ejecútalo.
2. Instala un servidor web, PHP y una base de datos desde el gestor de paquetes.
3. Añade tu primer sitio y elige su dominio.
4. Abre el sitio en el navegador.

![EkaDevBox - Instala un servidor web, PHP y una base de datos desde el gestor de paquetes.](images/packages.jpg)

[Descargar](https://ekadevbox.ekasunucu.net.tr/en/download)

### Comprobar el instalador

El instalador todavía no tiene certificado de firma de código, por lo que Windows puede mostrar un aviso de SmartScreen. Antes de ejecutarlo, compara el valor SHA-256 de la página de descarga con tu archivo:

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## Precio

La prueba incluye todas las funciones durante 7 días y no pide tarjeta. Las licencias de pago son anuales. Detalles: [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## Privacidad

Tus sitios y bases de datos se quedan en tu ordenador. El programa contacta con nuestro servidor para comprobar la licencia y las actualizaciones. Los informes de error solo se envían si lo permites, y antes ves el texto completo.

## Soporte

¿Has encontrado un error o tienes una idea? Abre una incidencia aquí. Para dudas de cuenta y pago, usa la página de contacto. No publiques claves de licencia, contraseñas ni datos de clientes.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [Sitio web](https://ekadevbox.ekasunucu.net.tr/en/contact)

## Licencia

EkaDevBox es software comercial. Este repositorio contiene información del producto, capturas y las incidencias, pero no el código fuente. La interfaz del programa está en turco; el sitio y la documentación, en turco e inglés. [LICENSE](LICENSE)
