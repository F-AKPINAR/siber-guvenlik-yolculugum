# Hafta 2 — Ağ, Web, LLM Güvenliği, OSINT ve Kriptoloji

Bu hafta temelleri döşedim: ağın ve web'in nasıl çalıştığı, LLM'lere özgü riskler, açık kaynak istihbarat ve kriptolojinin üç temel kavramı. Sonunda kodlama/hash kırma laboratuvarları vardı. (Gerçek flag/parola paylaşılmaz; yalnızca yöntem ve komutlar.)

## Öğrendiğim Konular

### Ağ Temelleri
- **OSI (7 katman)** ve **TCP/IP (4 katman)** modelleri; verinin katmanlar arası dolaşımı.
- **IP · Port · Protokol**; **TCP** (güvenilir, el sıkışmalı) vs **UDP** (hızlı, bağlantısız).
- Temel protokoller ve portları: HTTP 80, HTTPS 443, DNS 53, FTP 21, SSH 22, Telnet 23.

### Web Temelleri
- İstemci–sunucu, HTTP istek/yanıt döngüsü.
- Metotlar: GET, POST, PUT, DELETE. Durum kodları: 200 (OK), 301/302 (yönlendirme), 403 (yasak), 404 (yok), 500 (sunucu hatası).
- Temel güvenlik fikri: **girdi doğrulama** olmadan hiçbir veri güvenli değil.

### LLM Güvenliği
- **Prompt injection:** kullanıcı girdisinin modele komut gibi işlenmesi.
- Veri sızıntısı, güvenilmeyen çıktı. Ana ilke: **kullanıcı girdisini asla güvenilir komut gibi çalıştırma.**

### OSINT (Açık Kaynak İstihbaratı)
- Herkese açık kaynaklardan (web, sosyal medya, kayıtlar) bilgi toplama — Kill Chain'in 1. aşaması.
- Hedefin dijital ayak izini çıkarma. **Etik sınır:** yalnız açık ve yetkili bilgi.

### Kriptoloji — üç kavram karıştırılmamalı
| Kavram | Geri döner mi? | Amaç |
|--------|----------------|------|
| **Encoding** (base64/base32) | Evet, anahtarsız | Taşıma/biçim — **gizlilik YOK** |
| **Encryption** (AES vb.) | Evet, **anahtarla** | Gizlilik |
| **Hashing** (MD5/SHA) | **Hayır**, tek yönlü | Parola saklama, bütünlük |

## Uygulama — komutlar

### Encoding / Decoding
```bash
echo -n 'merhaba' | base64        # kodla  -> bWVyaGFiYQ==
echo 'bWVyaGFiYQ==' | base64 -d   # çöz    -> merhaba
echo -n 'merhaba' | base32        # base32 kodla
# ikili (binary) metin de ASCII'ye çevrilerek çözülür (CyberChef pratik)
```

### Hash kırma (zayıf hash'ler)
```bash
hash-identifier            # ya da: hashid '<hash>'   -> hangi algoritma?
# John the Ripper
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
john --show hash.txt
# Hashcat (MD5 = mod 0, SHA1 = 100)
hashcat -a 0 -m 0 hash.txt /usr/share/wordlists/rockyou.txt
```
Zayıf hash'ler (MD5/SHA1) hazır **rainbow table** veya sözlükle saniyeler içinde kırılır.

## Önemli Çıkarımlar
- "Encode edilmiş" bir şey **şifrelenmiş değildir** — base64 gizlilik sağlamaz (bu hafta 8'de çerez/JWT'de tekrar karşıma çıktı).
- Zayıf parola + zayıf hash = saniyeler içinde kırılır. Çözüm: güçlü parola + **Argon2/bcrypt**.
- İyi bir saldırının temeli iyi **keşif (OSINT)**.

## Durum
Hafta 2 tamamlandı — Ağ, Web, LLM Güvenliği, OSINT, Kriptoloji.
