# Hafta 5 — Web Uygulama Güvenliğine Giriş

Bu hafta web dünyasına geçtik: web'in nasıl çalıştığından başlayıp, en yaygın açıklar, bilgi toplama ve ilk web pentest araçlarıyla tanıştım. Beş eğitim vardı (lab yerine teori + sınav).

## 📖 Öğrendiğim Konular

### 1. Modern Web Nasıl Çalışır?
- **İstemci–sunucu modeli**, WWW ve İnternet farkı.
- **DNS:** alan adını IP'ye çeviren sistem; kayıt tipleri (A/AAAA, CNAME, MX, NS, PTR, TXT) ve çözümleme zinciri (Recursive Resolver → Root → TLD → Authoritative).
- **HTTP/HTTPS:** metotlar (GET, POST, PUT, PATCH, DELETE), durum kodları (1xx–5xx), TLS/SSL el sıkışması.
- **Frontend** (HTML/CSS/JS, React/Angular/Vue) ve **Backend** (Go/Node/Python/PHP, Django/Flask/Laravel).
- **API** türleri: REST, SOAP, GraphQL, WebSocket.
- **Veritabanı sunucuları** ve varsayılan portları: MySQL 3306, PostgreSQL 5432, MSSQL 1433, Redis 6379, MongoDB 27017. SQL vs NoSQL.
- **Web sunucuları:** Apache, Nginx, IIS, Tomcat.
- **Güvenlik/performans katmanları:** WAF, Load Balancer, CDN, Caching.
- **Bulut mimarisi:** IaaS/PaaS/SaaS, Docker/Kubernetes, mikroservisler, CI/CD.

### 2. OWASP Top 10 (2025)
En kritik web uygulama risklerinin listesi:
- **A01 Broken Access Control** — yetki denetimi hataları (IDOR, SSRF).
- **A02 Security Misconfiguration** — yanlış yapılandırma.
- **A03 Software Supply Chain Failures** — yazılım tedarik zinciri (SBOM).
- **A04 Cryptographic Failures** — zayıf kriptografi (MD5/SHA1 yerine Argon2/bcrypt).
- **A05 Injection** — enjeksiyon (parametreli sorgular, çıktı kodlama).
- **A06 Insecure Design** — güvensiz tasarım (tasarım hatası ≠ uygulama/kod hatası).
- **A07 Authentication Failures** — kimlik doğrulama (credential stuffing, session fixation).
- **A08 Software/Data Integrity Failures** — bütünlük (güvensiz deserialization, SRI/CSP).
- **A09 Logging/Alerting Failures** — loglama/uyarı eksikliği.
- **A10 Mishandling of Exceptional Conditions** — istisnai durumların kötü yönetimi (fail open vs fail closed).
- Temel ilkeler: **güven sınırı (trust boundary)**, **sunucu tarafında zorlama**, **fail closed**, **pozitif doğrulama**.

### 3. Web Uygulamalarında Bilgi Toplama
- **Aktif vs Pasif keşif** farkı.
- **WHOIS/RDAP** ile alan adı kaydı sorgulama.
- HTTP başlıklarını inceleme (`curl -I`): `Server`, `X-Powered-By`, `Set-Cookie`.
- **WhatWeb**, **Wayback Machine** (geçmiş sayfalar), **Google Dork**'ları (`site:`, `filetype:`, `inurl:`, `intitle:`).
- Meta dosyalar: `robots.txt`, `sitemap.xml`, `security.txt`, `humans.txt`.
- DNS keşfi: `host`, `dig`, `dig -x` (ters sorgu), `nslookup`.
- **theHarvester** (e-posta/alt alan adı), **Gobuster** (dns/vhost/dir modları).

### 4. Dizin Tarama (Fuzzing)
- **Fuzzing** mantığı ve **wordlist** (kelime listesi) kullanımı — SecLists deposu.
- Dört araç ve farkları:
  - **Gobuster** (Go, hızlı, özyineleme yok)
  - **Feroxbuster** (Rust, varsayılan özyinelemeli)
  - **Dirb** (C, dahili wordlist)
  - **Ffuf** (Go, `FUZZ` anahtar kelimesi, güçlü filtreler)
- Ffuf filtreleri: `-fs` (boyut), `-fc` (durum kodu), `-mc` (eşleşen kod), `-ac` (otomatik kalibrasyon).
- Önemli durum kodları: 200 (var), 301 (yönlendirme), 403 (yasak), 404 (yok).
- 🎯 **Önemli ders:** Ffuf ile POST (form) gönderirken `-d` kullanıyorsan, `-H "Content-Type: application/x-www-form-urlencoded"` başlığını **elle eklemelisin**. Yoksa sunucu form verisini okumaz ve tüm yanıtlar aynı görünür.

### 5. Burp Suite Kullanımı
- **Burp Suite:** web uygulama güvenlik testi için proxy tabanlı araç (PortSwigger, Java).
- Sürümler: **Community** (ücretsiz, otomatik tarama yok), **Professional**, **Enterprise**.
- Proxy mantığı: tarayıcı trafiğini `127.0.0.1:8080` üzerinden Burp'e yönlendirme, CA sertifikası kurma.
- Ana araçlar:
  - **Proxy** — istekleri gerçek zamanlı yakalama/durdurma
  - **Repeater** — isteği elle düzenleyip tekrar gönderme
  - **Intruder** — fuzzing/brute-force (Community'de yavaş); saldırı tipleri: Sniper, Battering Ram, Pitchfork, Cluster Bomb
  - **Decoder** — kodlanmış veriyi çözme/kodlama
  - **Comparer** — iki veriyi karşılaştırma
  - **Sequencer** — token rastgeleliğini test etme

## 💡 Önemli Çıkarımlar
- Web'i güvenli hale getirmeden önce **nasıl çalıştığını** (DNS, HTTP, katmanlar) anlamak şart.
- OWASP Top 10, bir web uygulamasında **ilk bakılacak açık listesi** gibidir.
- Bir saldırının çoğu zaman en uzun kısmı **bilgi toplamadır**; iyi keşif, iyi saldırının yarısıdır.
- Küçük bir detay (eksik bir HTTP başlığı, yanlış bir filtre) koca bir denemeyi boşa çıkarabilir — ayrıntı önemli.

> *Not: Sınav cevapları, parolalar ve flag'ler gizlilik için burada paylaşılmaz — yalnızca kavramlar ve yöntemler anlatılır.*

## ✅ Durum
Hafta 5 tamamlandı — 5 eğitimin hepsi bitti. Programın beş haftası tamam. 🎉
