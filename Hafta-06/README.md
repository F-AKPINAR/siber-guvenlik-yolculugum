# Hafta 6 — Web Uygulama Açıkları: XSS & SQL Injection

Bu hafta ilk ciddi web saldırılarına girdik: tarayıcıda kod çalıştıran **XSS** ve veritabanını hedef alan **SQL Injection**. Dört eğitim vardı (iki teori + iki uygulama/araç) ve ilk defa gerçek lab makineleriyle pratik yaptım.

## Öğrendiğim Konular

### 1. Cross-site Scripting (XSS)
- **XSS nedir:** Uygulamanın kullanıcı girdisini doğrulamadan sayfaya basması → saldırganın **JavaScript** kodunu kurbanın tarayıcısında çalıştırması.
- **3 ana tür:**
  - **Reflected XSS** — payload istekle gider, yanıtta anında geri yansır (link ile tetiklenir).
  - **Stored XSS** — payload sunucuda saklanır (yorum, profil), sayfayı açan herkeste çalışır (en tehlikeli).
  - **DOM-based XSS** — açık tamamen istemci tarafı JavaScript'te; girdi DOM'a güvensiz yazılır.
- **Blind XSS:** Çıktının nerede çalıştığını görmeyiz (örn. admin paneli, log); dışarıya çağrı yapan payload'la tespit edilir.
- **HTML Injection:** JavaScript olmadan sadece HTML enjekte etme — XSS'in daha hafif akrabası.
- **Etkiler:** oturum/çerez çalma, sayfa içeriğini değiştirme, keylogger, phishing, kurban adına işlem.
- **Oturum ele geçirme (Session Hijacking):** XSS ile **Session ID / token** çalınıp saldırganın kurban gibi giriş yapması.
- **`HttpOnly` bayrağı:** JavaScript'in çereze erişmesini engeller → çerez çalmayı zorlaştırır (önemli bir savunma).
- **Korunma:** çıktı kodlama (output encoding), girdi doğrulama, `Content-Security-Policy`, `HttpOnly`/`Secure` çerez bayrakları.
- **Araçlar:** XSStrike, Dalfox gibi XSS tarayıcıları.

### 2. SQL Injection (SQLi)
- **SQLi nedir:** Kullanıcı girdisinin SQL sorgusuna doğrulanmadan eklenmesi → saldırganın sorguyu değiştirmesi (veri okuma, kimlik doğrulamayı atlama).
- **Sınıflandırma:**
  - **In-band** — sonuç aynı kanaldan görünür: **UNION based** ve **Error based**.
  - **Blind (Inferential)** — sonuç doğrudan görünmez: **Boolean based** ve **Time based** (`SLEEP()` ile gecikme).
  - **Out-of-band / Stacked / Second-order** — ileri teknikler.
- **SQL temelleri:** CRUD (SELECT/INSERT/UPDATE/DELETE), **UNION** operatörü (SQLi'nin omurgası), mantıksal operatörler.
- **Yorum satırları (DB'ye göre):** `-- ` (boşlukla), `#`, `/* */` — sorgunun kalanını iptal etmek için.
- **MySQL sistem veritabanı:** `information_schema` — tablo/sütun isimlerini buradan çekeriz.
- **Login Bypass mantığı:** `' OR '1'='1' -- ` gibi her zaman doğru koşullarla giriş denetimini atlatma.
- **UNION based adımlar:** sütun sayısını bul (`ORDER BY` / `UNION SELECT NULL,...`) → görünen sütunu tespit et → `information_schema`'dan veri çek.
- **Korunma (en kritik):** **Prepared Statements (parametreli sorgular)**, girdi doğrulama, stored procedure, en az yetki ilkesi.

### 3. Basic SQL Injection (Lab)
- Teoride öğrenilen **login bypass** ve **UNION based** tekniklerini gerçek bir savunmasız uygulamada uygulama.
- Zafiyetli parametreyi bulma, sütun sayısını tespit etme ve veritabanından bilgi çekme pratiği.

### 4. SQLMap Kullanımı
- **SQLMap:** SQL Injection tespitini ve sömürüsünü otomatikleştiren açık kaynak araç.
- **Zafiyet tespiti mantığı:** `AND 1=1` (doğru → normal) vs `AND 1=2` (yanlış → farklı yanıt) karşılaştırması.
- **Temel kullanım:**
  - GET: `sqlmap -u "http://site/?id=1"`
  - POST: `--data "param=deger"`
  - Hedefleme harfleri: `--dbs` (veritabanları), `-D db --tables`, `-T tablo --columns`, `-C sutun --dump`.
  - Yararlı bayraklar: `--batch` (otomatik onay), `--current-user`, `--current-db`, `--level`/`--risk`.
- **Önemli:** SQLMap güçlüdür ama **neyi neden yaptığını** anlamak için önce manuel SQLi öğrenmek şart.

## Önemli Çıkarımlar
- XSS **istemciyi** (tarayıcı/kullanıcı), SQLi **sunucuyu** (veritabanı) hedefler — ikisi de aynı kök sebepten doğar: **güvenilmeyen girdinin doğrulanmadan kullanılması**.
- Neredeyse tüm enjeksiyon açıklarının çözümü aynı: **veriyi koddan ayır** (output encoding, prepared statements).
- Otomatik araçlar (SQLMap) harika, ama manuel temeli olmadan ne bulduğunu yorumlayamazsın.
- İnternete kapalı lab hedeflerinde XSS payload'ları farklı kurgulanır — ortamı tanımak önemli.

> *Not: Sınav cevapları, parolalar ve flag'ler gizlilik için burada paylaşılmaz — yalnızca kavramlar ve yöntemler anlatılır.*

## Durum
Hafta 6 tamamlandı — 4 eğitimin hepsi (XSS, SQL Injection, Basic SQL Injection lab, SQLMap) bitti.
