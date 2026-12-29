# Hafta 4 — Ağ Servisi Keşfi ve Yanlış Yapılandırma

En uygulamalı haftaydı: altı farklı ağ servisi, her biri **yanlış yapılandırılmış** (anonim erişim, parolasız ya da zayıf/varsayılan parola). Gerçek saldırganlar da tam böyle içeri giriyor. (Gerçek hedef/flag yerine `HEDEF`.)

## Ortak İş Akışı
Her lab aynı ritmi izledi:
1. **Tara** (Nmap) → açık port + servis sürümü
2. **Bağlan** (servise özel istemci)
3. **Keşfet (enumerate)** → servis neyi açığa çıkarıyor
4. **Oku** → korumasız veri
```bash
nmap -sV -p- HEDEF     # HER ZAMAN tüm portları tara
```
> 🎯 Bazı servisler standart dışı yüksek portlarda çalışır (VNC 5901, Redis 6379). Top-1000 taraması bunları kaçırır; `-p-` bulur.

## Altı Servis

### 1. FTP (21) — şifresiz dosya aktarımı
Genelde **anonim** (parolasız) girişe açık.
```bash
ftp HEDEF
# kullanıcı: anonymous   parola: (boş / herhangi e-posta)
ls          # listele
get dosya.txt   # indir
mget *      # hepsini indir
```

### 2. Redis (6379) — bellek içi anahtar-değer deposu
Kimlik doğrulama yoksa ağdaki herkes okur.
```bash
redis-cli -h HEDEF
ping            # -> PONG
info            # sunucu bilgisi
keys *          # tüm anahtarlar
dbsize
get <anahtar>
```

### 3. SSH (22) — Telnet'in şifreli yerine geçeni
```bash
ssh kullanici@HEDEF
# içeri girince yetki yükseltme (privilege escalation):
su root         # zayıf/bilinen parola ile root'a geç
ls -la          # gizli dosyaları (.) gör
```

### 4. MySQL (3306) — ilişkisel veritabanı
Parolasız `root` hesabı = tüm veri açıkta.
```bash
mysql -h HEDEF -u root          # parola istemezse yanlış yapılandırma
SHOW DATABASES;
USE veritabani;
SHOW TABLES;
DESCRIBE kullanicilar;
SELECT * FROM kullanicilar;
SELECT * FROM kullanicilar WHERE rol='admin';
```
Her ifade `;` ile biter.

### 5. VNC (5901) — grafik uzak masaüstü (RFB)
**Parolasız** masaüstüne bağlanma (Remmina istemcisi ile `HEDEF:5901`).
```bash
whoami; uname -r            # sistem bilgisi
ps aux | grep vnc           # çalışan vnc süreçleri
# log incelemesi ile geçmiş bir bağlantının IP'sini bulma
```

### 6. NFS (2049) — ağ dosya paylaşımı
Yanlış yapılandırılmış paylaşımı yerel olarak bağlayıp okuma.
```bash
showmount -e HEDEF                      # paylaşımları listele
mkdir -p /mnt/nfs                       # SADECE bağlama noktası oluşturur
mount -t nfs HEDEF:/paylasim /mnt/nfs   # asıl bağlama
ls -la /mnt/nfs
```

## Önemli Çıkarımlar
- Bu haftanın açığı süslü bir exploit değil, **yanlış yapılandırma**: boş/varsayılan parola, anonim erişim.
- Standart dışı porttaki servisler hızlı taramadan saklanır → `-p-`.
- Komutları **doğru makinede** çalıştır (saldıran makine ≠ hedef; kernel sürümleri farklı olabilir).
- Savunma: her zaman kimlik doğrulama iste, güçlü parola kullan, hassas dizin/admin hesabını ağa açma.

## Durum
Hafta 4 tamamlandı — FTP, Redis, SSH, MySQL, VNC, NFS.
