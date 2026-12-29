# Hafta 5 — Web Uygulama Güvenliğine Giriş

Web dünyasına geçiş: web'in nasıl çalıştığı, en yaygın açıklar (OWASP Top 10), bilgi toplama ve ilk web pentest araçları. (Gerçek hedef/flag yerine `HEDEF`.)

## 1. Modern Web Nasıl Çalışır?
- İstemci–sunucu modeli; WWW ≠ İnternet.
- **DNS:** alan adını IP'ye çevirir. Kayıtlar: A/AAAA, CNAME, MX, NS, PTR, TXT. Zincir: Recursive Resolver → Root → TLD → Authoritative.
- **HTTP/HTTPS:** metotlar (GET/POST/PUT/PATCH/DELETE), durum kodları (1xx–5xx), TLS el sıkışması.
- **Frontend** (HTML/CSS/JS, React/Vue) · **Backend** (Node/Python/PHP/Go, Django/Flask/Laravel).
- **API:** REST, SOAP, GraphQL, WebSocket.
- **Veritabanı portları:** MySQL 3306, PostgreSQL 5432, MSSQL 1433, Redis 6379, MongoDB 27017.
- **Web sunucuları:** Apache, Nginx, IIS, Tomcat. **Katmanlar:** WAF, Load Balancer, CDN, Cache.
- **Bulut:** IaaS/PaaS/SaaS, Docker/Kubernetes, mikroservis, CI/CD.

## 2. OWASP Top 10 (2025)
- **A01 Broken Access Control** — yetki hataları (IDOR, SSRF) → *Hafta 8*
- **A02 Security Misconfiguration**
- **A03 Software Supply Chain Failures** (SBOM)
- **A04 Cryptographic Failures** (MD5/SHA1 yerine Argon2/bcrypt)
- **A05 Injection** (parametreli sorgu, çıktı kodlama) → *Hafta 6-7*
- **A06 Insecure Design** (tasarım hatası ≠ kod hatası)
- **A07 Authentication Failures** (credential stuffing, session fixation) → *Hafta 8*
- **A08 Software/Data Integrity Failures** (güvensiz deserialization, SRI/CSP)
- **A09 Logging/Alerting Failures**
- **A10 Mishandling of Exceptional Conditions** (fail open vs fail closed)

İlkeler: güven sınırı (trust boundary), **sunucu tarafında zorlama**, **fail closed**, pozitif doğrulama (whitelist).

## 3. Bilgi Toplama — komutlar
**Aktif** (hedefe dokunur) vs **Pasif** (dışarıdan) keşif.
```bash
curl -I https://HEDEF          # HTTP başlıkları: Server, X-Powered-By, Set-Cookie
whatweb HEDEF                  # teknoloji parmak izi
whois HEDEF                    # alan adı kaydı (RDAP)
host HEDEF; dig HEDEF; dig -x 1.2.3.4; nslookup HEDEF   # DNS
theHarvester -d HEDEF -b all   # e-posta / alt alan adı
# Meta dosyalar:
curl https://HEDEF/robots.txt
curl https://HEDEF/sitemap.xml
```
Google Dork: `site:HEDEF filetype:pdf`, `inurl:admin`, `intitle:"index of"`. Wayback Machine ile geçmiş sayfalar.

## 4. Dizin Tarama (Fuzzing)
**Wordlist** (SecLists) ile var olan yolları keşfetme.
```bash
gobuster dir -u https://HEDEF -w /usr/share/wordlists/dirb/common.txt
gobuster dns -d HEDEF -w subdomains.txt         # alt alan adı
feroxbuster -u https://HEDEF -w wordlist.txt    # varsayılan özyinelemeli
dirb https://HEDEF
ffuf -u https://HEDEF/FUZZ -w wordlist.txt -mc 200,301,403
# POST/form fuzzing -> Content-Type'ı ELLE ekle:
ffuf -u https://HEDEF/login -X POST \
     -d "username=FUZZ&password=test" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -w users.txt -fc 401
```
Ffuf filtreleri: `-fs` boyut · `-fc` eleme kodu · `-mc` eşleşen kod · `-ac` otomatik kalibrasyon.
Durum kodları: 200 var · 301 yönlendirme · 403 yasak · 404 yok.
> 🎯 Ffuf ile `-d` (POST) kullanıyorsan `-H "Content-Type: ..."` **şart**; yoksa tüm yanıtlar aynı görünür.

## 5. Burp Suite
Proxy tabanlı web test aracı (PortSwigger, Java). Sürümler: Community (ücretsiz) / Professional / Enterprise.
- Tarayıcı trafiğini `127.0.0.1:8080` üzerinden Burp'e yönlendir, CA sertifikasını kur.
- **Proxy** (istek yakala/durdur) · **Repeater** (elle düzenle-tekrar gönder) · **Intruder** (fuzz/brute — Community'de yavaş; Sniper/Battering Ram/Pitchfork/Cluster Bomb) · **Decoder** · **Comparer** · **Sequencer** (token rastgeleliği).

## Önemli Çıkarımlar
- Web'i güvenli yapmadan önce **nasıl çalıştığını** (DNS, HTTP, katmanlar) anlamak şart.
- OWASP Top 10 = bir web uygulamasında **ilk bakılacak açık listesi**.
- Bir saldırının en uzun kısmı çoğu zaman **bilgi toplama**; iyi keşif, işin yarısı.
- Küçük bir detay (eksik başlık, yanlış filtre) koca denemeyi boşa çıkarır.

## Durum
Hafta 5 tamamlandı — Modern Web, OWASP Top 10, Bilgi Toplama, Fuzzing, Burp Suite.
