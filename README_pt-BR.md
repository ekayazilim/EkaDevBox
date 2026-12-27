<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Ambiente de desenvolvimento web local para Windows

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

O EkaDevBox instala e executa no Windows 10 e 11 tudo o que um projeto web precisa: Apache, Nginx, Caddy, PHP 5.6 a 8.6, MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Node.js, Python e mais. Cada site tem seu próprio domínio e certificado HTTPS. É uma alternativa ao XAMPP, WampServer, Laragon e ServBay.

**[Site](https://ekadevbox.ekasunucu.net.tr/en) | [Baixar](https://ekadevbox.ekasunucu.net.tr/en/download) | [Documentação](https://ekadevbox.ekasunucu.net.tr/en/docs) | [Notas da versão](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [Status do sistema](https://ekadevbox.ekasunucu.net.tr/en/status)**

O EkaDevBox é desenvolvido pela [Eka Sunucu](https://www.ekasunucu.com/en), uma empresa turca de hospedagem, servidores e software.

![EkaDevBox: Ambiente de desenvolvimento web local para Windows](images/overview.jpg)

## Recursos

### Um domínio para cada site

Adicione um site e abra em um endereço como `https://shop.test`. Escolha a versão do PHP, a pasta raiz e as configurações do php.ini de cada site. Um site também pode executar um aplicativo Node.js, Python ou Go na porta que você definir.

![EkaDevBox - Um domínio para cada site](images/sites.jpg)

### Servidores web, bancos de dados e caches

Instale Apache, Nginx, Caddy, MySQL, MariaDB, PostgreSQL 16 a 18, MongoDB, Redis, Memcached, Meilisearch e RustFS, compatível com S3, a partir de uma única lista. O programa faz a configuração inicial e entrega as linhas do seu arquivo `.env`.

![EkaDevBox - Servidores web, bancos de dados e caches](images/services.jpg)

### Várias versões de cada linguagem

Mantenha várias versões de Node.js, Python, Go, Java, .NET, Ruby, Bun, Deno e Rust lado a lado. Fixe uma versão em um projeto e o terminal a usa naquela pasta.

![EkaDevBox - Várias versões de cada linguagem](images/languages.jpg)

### PHP 5.6 a 8.6 e extensões

Execute versões do PHP em paralelo. Instale 23 extensões extras, como Redis, Imagick, MongoDB e SQL Server, além de Xdebug e ionCube Loader.

![EkaDevBox - PHP 5.6 a 8.6 e extensões](images/php-extensions.jpg)

### HTTPS sem configuração

Cada novo site abre por HTTPS com um certificado local que se renova sozinho. Se o seu domínio está na Cloudflare, o programa também pode obter um certificado Let's Encrypt.

![EkaDevBox - HTTPS sem configuração](images/ssl.jpg)

### Compartilhar um site local

Publique um site no seu próprio domínio com o Cloudflare Tunnel ou crie um link temporário para um cliente. Não é preciso abrir portas no roteador.

![EkaDevBox - Compartilhar um site local](images/tunnel.jpg)

### Publicar no seu servidor

Compare sua pasta com a hospedagem por SFTP, FTPS ou FTP. Envie apenas os arquivos escolhidos, receba um aviso se algum mudou no servidor e desfaça uma publicação.

![EkaDevBox - Publicar no seu servidor](images/publish.jpg)

### Git

Veja as alterações linha por linha, faça commit, pull e push e gerencie branches. O programa pode instalar o Git se você não o tiver.

![EkaDevBox - Git](images/git.jpg)

### Receptor de webhooks

Receba eventos do Stripe e do GitHub no seu site local. Verifique assinaturas, examine cada requisição e envie-a de novo.

![EkaDevBox - Receptor de webhooks](images/webhook.jpg)

### Servidor MCP para assistentes de IA

Claude Code, Cursor, VS Code e Codex podem trabalhar com seus sites, bancos de dados e logs. Você aprova as alterações, e cada exclusão é confirmada.

![EkaDevBox - Servidor MCP para assistentes de IA](images/mcp.jpg)

### Também inclui

- Editor SQL, localizador de consultas lentas e backup de tabelas
- Erros de PHP em tempo real
- Tarefas agendadas
- Mailpit para testar e-mails
- Clonagem de sites com o banco de dados
- Verificações de projeto, como chaves expostas e diferenças de `.env`

![EkaDevBox - Editor SQL, localizador de consultas lentas e backup de tabelas](images/databases.jpg)

## Requisitos

- Windows 10 ou 11 de 64 bits
- 4 GB de memória, 8 GB recomendados
- 2 GB de espaço livre, além do espaço dos seus projetos

## Primeiros passos

1. Baixe o instalador na página de download e execute-o.
2. Instale um servidor web, o PHP e um banco de dados pelo gerenciador de pacotes.
3. Adicione seu primeiro site e escolha o domínio.
4. Abra o site no navegador.

![EkaDevBox - Instale um servidor web, o PHP e um banco de dados pelo gerenciador de pacotes.](images/packages.jpg)

[Baixar](https://ekadevbox.ekasunucu.net.tr/en/download)

### Verificar o instalador

O instalador ainda não tem certificado de assinatura de código, então o Windows pode mostrar um aviso do SmartScreen. Antes de executar, compare o valor SHA-256 da página de download com o seu arquivo:

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## Preço

O teste tem todos os recursos por 7 dias e não pede cartão. As licenças pagas são anuais. Detalhes: [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## Privacidade

Seus sites e bancos de dados ficam no seu computador. O programa acessa nosso servidor para verificar licença e atualizações. Relatórios de erro só são enviados com sua permissão, e você vê o texto completo antes.

## Suporte

Encontrou um erro ou tem uma ideia? Abra uma issue aqui. Para dúvidas de conta e pagamento, use a página de contato. Não publique chaves de licença, senhas ou dados de clientes.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [Site](https://ekadevbox.ekasunucu.net.tr/en/contact)

## Licença

O EkaDevBox é um software comercial. Este repositório contém informações do produto, capturas de tela e as issues, mas não o código-fonte. A interface do programa está em turco; o site e a documentação estão em turco e inglês. [LICENSE](LICENSE)
