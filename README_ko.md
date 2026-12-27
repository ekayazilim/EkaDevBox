<p align="center"><a href="https://ekadevbox.ekasunucu.net.tr/en"><img src="images/logo.svg" alt="EkaDevBox" width="96"></a></p>

# EkaDevBox: Windows용 로컬 웹 개발 환경

[English](README.md) | [Türkçe](README_tr.md) | [Deutsch](README_de.md) | [Français](README_fr.md) | [Español](README_es.md) | [Português](README_pt-BR.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [简体中文](README_zh-CN.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [العربية](README_ar.md)

EkaDevBox는 웹 프로젝트에 필요한 모든 것을 Windows 10과 11에 설치하고 실행합니다. Apache, Nginx, Caddy, PHP 5.6~8.6, MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Node.js, Python 등을 지원합니다. 사이트마다 고유한 도메인과 HTTPS 인증서가 제공됩니다. XAMPP, WampServer, Laragon, ServBay를 대신할 수 있습니다.

**[웹사이트](https://ekadevbox.ekasunucu.net.tr/en) | [다운로드](https://ekadevbox.ekasunucu.net.tr/en/download) | [문서](https://ekadevbox.ekasunucu.net.tr/en/docs) | [릴리스 노트](https://ekadevbox.ekasunucu.net.tr/en/changelog) | [시스템 상태](https://ekadevbox.ekasunucu.net.tr/en/status)**

EkaDevBox는 호스팅, 서버, 소프트웨어를 제공하는 튀르키예 기업 [Eka Sunucu](https://www.ekasunucu.com/en)가 개발합니다.

![EkaDevBox: Windows용 로컬 웹 개발 환경](images/overview.jpg)

## 기능

### 사이트마다 고유한 도메인

사이트를 추가하고 `https://shop.test` 같은 주소로 여세요. PHP 버전, 문서 루트, php.ini 설정을 사이트별로 고를 수 있습니다. 원하는 포트에서 Node.js, Python, Go 앱을 실행할 수도 있습니다.

![EkaDevBox - 사이트마다 고유한 도메인](images/sites.jpg)

### 웹 서버, 데이터베이스, 캐시

Apache, Nginx, Caddy, MySQL, MariaDB, PostgreSQL 16~18, MongoDB, Redis, Memcached, Meilisearch, S3 호환 RustFS를 한 목록에서 설치합니다. 첫 설정은 프로그램이 처리하고 `.env` 파일에 넣을 줄을 제공합니다.

![EkaDevBox - 웹 서버, 데이터베이스, 캐시](images/services.jpg)

### 언어별 여러 버전

Node.js, Python, Go, Java, .NET, Ruby, Bun, Deno, Rust의 여러 버전을 함께 둘 수 있습니다. 프로젝트에 버전을 고정하면 해당 폴더의 터미널이 그 버전을 사용합니다.

![EkaDevBox - 언어별 여러 버전](images/languages.jpg)

### PHP 5.6~8.6과 확장

여러 PHP 버전을 나란히 실행합니다. Redis, Imagick, MongoDB, SQL Server 등 추가 확장 23개와 Xdebug, ionCube Loader를 설치할 수 있습니다.

![EkaDevBox - PHP 5.6~8.6과 확장](images/php-extensions.jpg)

### 설정이 필요 없는 HTTPS

새 사이트는 자동으로 갱신되는 로컬 인증서를 사용해 HTTPS로 열립니다. 도메인이 Cloudflare에 있으면 Let's Encrypt 인증서도 받을 수 있습니다.

![EkaDevBox - 설정이 필요 없는 HTTPS](images/ssl.jpg)

### 로컬 사이트 공유

Cloudflare Tunnel로 자신의 도메인에 사이트를 게시하거나 고객용 임시 링크를 만드세요. 공유기에서 포트를 열 필요가 없습니다.

![EkaDevBox - 로컬 사이트 공유](images/tunnel.jpg)

### 서버에 게시

SFTP, FTPS, FTP로 폴더와 호스팅 계정을 비교합니다. 선택한 파일만 업로드하고, 서버에서 바뀐 파일은 경고를 받으며, 게시를 되돌릴 수 있습니다.

![EkaDevBox - 서버에 게시](images/publish.jpg)

### Git

변경 내용을 줄 단위로 보고 커밋, 풀, 푸시, 브랜치 관리를 할 수 있습니다. Git이 없으면 프로그램이 설치해 줍니다.

![EkaDevBox - Git](images/git.jpg)

### 웹훅 수신기

Stripe와 GitHub 이벤트를 로컬 사이트에서 받습니다. 서명을 확인하고 요청을 살펴본 뒤 다시 보낼 수 있습니다.

![EkaDevBox - 웹훅 수신기](images/webhook.jpg)

### AI 어시스턴트용 MCP 서버

Claude Code, Cursor, VS Code, Codex가 사이트, 데이터베이스, 로그를 다룰 수 있습니다. 변경은 직접 승인하고 삭제는 매번 확인합니다.

![EkaDevBox - AI 어시스턴트용 MCP 서버](images/mcp.jpg)

### 그 밖의 도구

- SQL 편집기, 느린 쿼리 찾기, 테이블 백업
- 실시간 PHP 오류 보기
- 예약 작업
- 이메일 테스트용 Mailpit
- 데이터베이스를 포함한 사이트 복제
- 노출된 키와 `.env` 차이 등을 찾는 프로젝트 검사

![EkaDevBox - SQL 편집기, 느린 쿼리 찾기, 테이블 백업](images/databases.jpg)

## 요구 사항

- Windows 10 또는 11, 64비트
- 메모리 4GB, 권장 8GB
- 여유 디스크 공간 2GB와 프로젝트용 공간

## 시작하기

1. 다운로드 페이지에서 설치 파일을 받아 실행합니다.
2. 패키지 관리자에서 웹 서버, PHP, 데이터베이스를 설치합니다.
3. 첫 사이트를 추가하고 도메인을 고릅니다.
4. 브라우저에서 사이트를 엽니다.

![EkaDevBox - 패키지 관리자에서 웹 서버, PHP, 데이터베이스를 설치합니다.](images/packages.jpg)

[다운로드](https://ekadevbox.ekasunucu.net.tr/en/download)

### 설치 파일 확인

설치 파일에는 아직 코드 서명 인증서가 없어 Windows가 SmartScreen 경고를 표시할 수 있습니다. 실행하기 전에 다운로드 페이지의 SHA-256 값을 받은 파일과 비교하세요.

```powershell
Get-FileHash .\EkaDevBox-*-Setup.exe -Algorithm SHA256
```

## 가격

체험판은 7일 동안 모든 기능을 제공하며 신용카드가 필요 없습니다. 유료 라이선스는 1년 단위입니다. 자세히 보기: [ekadevbox.ekasunucu.net.tr/en/pricing](https://ekadevbox.ekasunucu.net.tr/en/pricing)

## 개인정보 보호

사이트와 데이터베이스는 사용자의 컴퓨터에 남습니다. 프로그램은 라이선스와 업데이트 확인을 위해 당사 서버에 연결합니다. 오류 보고서는 허용한 경우에만 전송되며 먼저 전체 내용을 볼 수 있습니다.

## 지원

버그를 찾았거나 제안이 있나요? 여기에 이슈를 등록하세요. 계정과 결제 문의는 연락처 페이지를 이용하세요. 라이선스 키, 비밀번호, 고객 데이터는 올리지 마세요.

- [Issues](https://github.com/ekayazilim/EkaDevBox/issues)
- [웹사이트](https://ekadevbox.ekasunucu.net.tr/en/contact)

## 라이선스

EkaDevBox는 상용 소프트웨어입니다. 이 저장소에는 제품 정보, 스크린샷, 이슈가 있으며 소스 코드는 없습니다. 프로그램 화면은 튀르키예어이고, 웹사이트와 문서는 튀르키예어와 영어로 제공됩니다. [LICENSE](LICENSE)
