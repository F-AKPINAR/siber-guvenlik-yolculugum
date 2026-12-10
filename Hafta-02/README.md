# Hafta 2 — Ağ, Web, LLM Güvenliği, OSINT ve Kriptoloji

## 📖 Öğrendiğim Konular

### Ağ Temelleri
- **OSI** ve **TCP/IP** katman modelleri; verinin katmanlar arasında nasıl dolaştığı.
- **IP adresi, port, protokol** kavramları; TCP ile UDP arasındaki fark.
- Temel protokoller: HTTP/HTTPS, DNS, FTP, SSH, Telnet.

### Web Temelleri
- İstemci–sunucu mimarisi, HTTP istek/yanıt döngüsü.
- HTTP metotları (GET, POST...), durum kodları (200, 404, 500...).
- Temel web açığı mantığına giriş (girdi doğrulamanın önemi).

### LLM Güvenliği
- Büyük Dil Modellerine (LLM) özgü riskler: **prompt injection**, veri sızıntısı, güvenilmeyen çıktı.
- Kullanıcı girdisinin asla doğrudan güvenilir bir komut gibi işlenmemesi gerektiği fikri.

### OSINT (Açık Kaynak İstihbaratı)
- Herkese açık kaynaklardan (web, sosyal medya, kayıtlar) bilgi toplama.
- Keşif aşamasında hedefin dijital ayak izinin çıkarılması.
- Etik sınır: yalnızca açık ve yetkili bilgi.

### Kriptoloji
- **Encoding vs Encryption vs Hashing** farkı:
  - *Encoding* (base64, base32): geri döndürülebilir, gizlilik sağlamaz.
  - *Encryption (Şifreleme)*: anahtarla kodlama, geri döndürülebilir.
  - *Hashing (Özetleme)* (MD5, SHA): tek yönlü, geri döndürülemez (parola saklama, bütünlük).
- Zayıf/eski algoritmaların (MD5, SHA1) neden riskli olduğu.

## 🧪 Uygulama — Laboratuvarlar
- **Kod çözme:** base64/base32/ikili (binary) metin çözme alıştırmaları.
- **Hash kırma:** zayıf hash'lerin sözlük/gökkuşağı tablolarıyla nasıl kırılabildiğini görmek (parolaların neden güçlü olması gerektiğini anlamak).

> *Not: Lab cevapları/flag'leri gizlilik için burada paylaşılmaz — yalnızca yöntem anlatılır.*

## 💡 Önemli Çıkarımlar
- "Encode edilmiş" bir şey **şifrelenmiş değildir** — base64 gizlilik sağlamaz!
- Zayıf parolalar saniyeler içinde kırılabilir; güçlü parola + güçlü hash şarttır.

## ✅ Durum
Hafta 2 görevleri tamamlandı.
