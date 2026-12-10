# Hafta 3 — Linux, Ağ Trafiği Analizi, Nmap ve Metasploit

En çok pratik yaptığım ve en çok keyif aldığım haftaydı. Bir sızma testinin adımlarını gerçek araçlarla deneyimledim.

## 📖 Öğrendiğim Konular

### Linux Temelleri
- Dosya sistemi hiyerarşisi (`/`, `/home`, `/etc`, `/root`), yollar (mutlak/göreli).
- Temel komutlar: `ls`, `cd`, `pwd`, `cat`, `grep`, `find`, `chmod`, `whoami`, `hostname`, `id`.
- Dosya izinleri (okuma/yazma/çalıştırma, `rwx`), gizli dosyalar (`.` ile başlar, `ls -la` ile görünür).
- Kali Linux: sızma testçileri için araçları hazır gelen, Debian tabanlı bir dağıtım.

### Ağ Trafiği Analizi (Wireshark / tcpdump)
- Paket yakalama ve inceleme; **Follow TCP Stream**, **Export Objects**.
- Şifresiz protokollerin (FTP, Telnet, HTTP, SMTP) kullanıcı adı/parolayı **açık metin** taşıdığını görmek.
- Filtreleme: `http`, `tcp.port == 80`, `ip.addr == ...`, `contains`.
- `tshark` / `tcpdump` ile komut satırından analiz.

### Nmap — Ağ Tarama
- Host keşfi ve port tarama mantığı.
- Önemli parametreler:
  - `-sV` → servis/sürüm tespiti
  - `-p-` → tüm portları tara (1–65535)
  - `-T4` → zamanlama/hız şablonu
  - `--top-ports` → en yaygın portları tara
- Açık portlardan çalışan servisleri ve sürümleri tespit etme.

### Metasploit Framework
- Modül tipleri: **Exploit** (açığı istismar eder), **Payload** (sonrasında çalışan kod), **Auxiliary** (tarama/destek), **Meterpreter** (gelişmiş, bellekte çalışan payload).
- **Bind shell** (hedef port açar) ile **Reverse shell** (hedef saldırgana geri bağlanır) farkı.
- Temel akış: `search` → `use` → `set RHOSTS/LHOST` → `check` → `exploit`.
- Önemli ayarlar: **RHOSTS** = hedef IP, **LHOST** = kendi IP'n (geri bağlantı için), **LPORT**.
- Meterpreter komutları: `getuid`, `sysinfo`, `shell`, `download/upload`.
- `msfvenom` ile payload üretme.

## 🧪 Uygulama — Alıştırmalar
- **Wireshark lab'leri:** çeşitli protokollerde trafik analizi, şifresiz verinin riskleri.
- **Nmap taraması:** gerçek bir hedefi tarayıp servislerini/sürümlerini çıkarma.
- **Metasploit:** bilinen bir web servisi açığını (RCE) istismar edip oturum (session) alma.
- **Arrow (Telnet istismarı):** açık bir Telnet servisi bulma → varsayılan/zayıf kimlik bilgileriyle giriş → temel keşif.

> *Not: Lab cevapları/flag'leri gizlilik için burada paylaşılmaz — yalnızca adımlar ve öğrenilen kavramlar anlatılır.*

## 💡 Önemli Çıkarımlar
- **Reverse shell** fikri: hedefin güvenlik duvarı gelen bağlantıları engellese bile, hedef *bize* bağlandığı için çalışır — bu yüzden `LHOST` = **kendi IP'n**.
- Varsayılan parolalar (`root:root`, `admin:admin`) hâlâ en büyük açıklardan biri.
- `nmap -sV` küçük harf — büyük harf `-Sv` hata verir (detaylar önemli!).
- Telnet şifresiz olduğu için modern sistemler onu SSH ile değiştirmeli.

## ✅ Durum
Hafta 3 görevleri tamamlandı. İlk üç haftanın tüm görevleri bitti. 🎉
