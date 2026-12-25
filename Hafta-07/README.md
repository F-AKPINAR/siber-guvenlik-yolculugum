# Hafta 7 — Sunucu Taraflı Web Açıkları

Bu hafta saldırıları sunucunun içine taşıdık: komut çalıştırma, dosya okuma/dahil etme, zararlı dosya yükleme ve şablon enjeksiyonu. Dört eğitim vardı ve hepsinde **uzaktan kod çalıştırma (RCE)** ortak hedefti. Filtre atlatma (bypass) tekniklerini bolca uyguladım.

## Öğrendiğim Konular

### 1. Command Injection
- **Komut enjeksiyonu:** Uygulamanın kullanıcı girdisini bir işletim sistemi komutuna doğrulamadan eklemesi → saldırgan kendi shell komutunu çalıştırır (hedef: **işletim sistemi**).
- **İki tür:** **Result-based** (çıktı sayfada görünür) ve **Blind** (çıktı görünmez; `sleep` ile yanıt süresi uzatılarak doğrulanır).
- **Zincirleme operatörleri:** `;` (sıralı), `&&` (ilki başarılıysa), `||` (ilki başarısızsa), `|` (çıktıyı girdi yapar — pipe), `%0a` (yeni satır).
- **Shell türleri:** **Bind Shell** (hedefte port açılır, saldırgan bağlanır) vs **Reverse Shell** (hedef saldırgana geri bağlanır — güvenlik duvarlarında daha etkili).
- **Komutlar:** Linux `whoami` (kullanıcı), Windows `systeminfo` (sistem bilgisi).
- **Filtre atlatma (bypass):**
  - Boşluk engelliyse → **`${IFS}`** (Internal Field Separator).
  - Kelime engelliyse → tırnak/ters bölü/değişkenle bölme: `c"a"t`, `ca\t`, `a=c;b=at;$a$b`.
- **Korunma:** girdi doğrulama (whitelist), komut çağırmaktan kaçınma, **`escapeshellarg()`** / `escapeshellcmd()` ile güvenli argüman.
- **Araç:** Commix (otomatik command injection).

### 2. File Inclusion (LFI / RFI)
- **File Inclusion:** Uygulamanın hangi dosyayı dahil edeceğini (`include()`) kullanıcı girdisinden alması.
- **LFI (Local File Inclusion):** sunucudaki **yerel** dosyaları dahil etme — `../../../../etc/passwd` gibi **path traversal** (dizin geçişi) ile.
- **RFI (Remote File Inclusion):** **uzak** (URL üzerinden erişilen) dosyaları dahil etme; `allow_url_include` açık olmalı (varsayılan kapalı).
- **Kaynak kodu okuma:** `php://filter/convert.base64-encode/resource=DOSYA` → PHP dosyasını **çalıştırmadan** base64 olarak okur (config dosyalarındaki bilgileri görmek için kritik).
- **Log Poisoning:** Log dosyasına (örn. `/var/log/apache2/access.log`) PHP kodu yazıp LFI ile dahil ederek RCE.
- **Bypass'lar:** `../` siliniyorsa `....//`, URL kodlama `%2e%2e%2f`, çift kodlama `%252e`, (eski PHP'de) null byte `%00`.
- **Korunma:** whitelist, `basename()`, sabit yol kullanımı, `allow_url_include`/`allow_url_fopen` kapatma.

### 3. Unrestricted File Upload
- **Açık:** Yükleme işlevinin dosya türünü/uzantısını/içeriğini doğrulamaması → **web shell** yüklenip RCE.
- **Web shell:** sunucuda komut çalıştıran küçük betik (PHP/ASP vb.).
- **Filtreler ve atlatma:**
  - **Uzantı (blacklist):** sadece `.php` engelliyse → `.phtml`, `.php5`, `.pht`, `.phar` gibi alternatif çalıştırılabilir uzantılar.
  - **MIME / Content-Type (yalnız başlığa bakıyorsa):** istek başlığını `image/png` yapmak (başlık istemciden gelir, değiştirilebilir).
  - **Dosya imzası (magic byte):** dosyanın başına **`GIF89a`** ekleyerek resim gibi gösterme.
  - **`.htaccess` tekniği:** `AddHandler` ile belirli uzantıyı PHP olarak çalıştırtma (Apache'de).
- **Güvenli kod işaretleri:** **`mime_content_type()`** (içeriğe bakar, başlıkla aşılamaz), **`pathinfo()`** (uzantı alma), whitelist (tür + uzantı), `basename()` (dizin geçişini engeller).
- **Önemli:** Birden fazla filtre varsa hepsini aynı anda aşmak gerekebilir (uzantı + Content-Type + imza birlikte).

### 4. Server-Side Template Injection (SSTI)
- **SSTI:** Kullanıcı girdisinin bir **şablon motoruna** (template engine) doğrudan verilmesi → motorun ifadeleri çalıştırması, uçta RCE.
- **Tespit:** `{{7*7}}` → `49` dönerse şablon enjeksiyonu var. `{{7*'7'}}` ile motor ayrımı (Jinja2 → `7777777`, Twig → `49`).
- **Motorlar (dile göre):** Jinja2/Mako → Python, Twig/Smarty → PHP, Freemarker/Velocity → Java, Razor → .NET.
- **Sömürü:** motorun iç nesnelerine erişip (ör. Python'da `__globals__` zinciri) işletim sistemi komutlarına veya dosya okumaya ulaşma.
- **Korunma:** veriyi şablondan ayırma (girdiyi şablon değil **veri** olarak verme), **sandbox** kullanımı, **logic-less** (mantıksız) şablonlar.
- **Araç:** Tplmap / SSTImap.

## Önemli Çıkarımlar
- Dört açığın da ortak kök sebebi aynı: **güvenilmeyen girdinin** komuta, dosya yoluna, dosya sistemine veya şablona doğrulanmadan karışması.
- **Filtre ≠ güvenlik:** blacklist'ler neredeyse her zaman aşılabilir (`${IFS}`, uzantı/imza/başlık oyunları, tırnakla kelime bölme). Doğru çözüm **pozitif doğrulama (whitelist)** ve **veriyi koddan ayırmaktır**.
- PHP dosyalarının kaynağını `php://filter` ile okumak çok güçlü bir keşif tekniği.
- Bir açığı bulmak kadar, çıktının nerede/nasıl göründüğünü (result-based mi, blind mi) anlamak da önemli.

> *Not: Sınav cevapları, parolalar ve flag'ler gizlilik için burada paylaşılmaz — yalnızca kavramlar ve yöntemler anlatılır.*

## Durum
Hafta 7 tamamlandı — 4 eğitimin hepsi (Command Injection, File Inclusion, Unrestricted File Upload, SSTI) bitti.
