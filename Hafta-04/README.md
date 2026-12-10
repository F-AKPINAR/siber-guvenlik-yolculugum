# Hafta 4 — Ağ Servisi Keşfi ve Yanlış Yapılandırma

Şimdiye kadarki en uygulamalı haftaydı: altı pratik lab, her biri farklı bir ağ servisini hedefliyordu. Her seferinde servis **yanlış yapılandırılmıştı** (anonim erişim, parolasız veya zayıf/varsayılan parola) — gerçek saldırganlar da tam olarak böyle içeri giriyor.

## 🎯 Ortak İş Akışı

Her lab aynı sızma testi ritmini izledi:
1. Hedefi Nmap ile **tara**, açık portu ve servis sürümünü bul.
2. Servise özel bir istemci ile **bağlan**.
3. **Keşfet (enumerate)** — servisin neyi açığa çıkardığını listele.
4. Korumasız bırakılmış **veriyi oku**.

> Önemli alışkanlık: her zaman **tüm portları tara** (`nmap -sV -p-`), çünkü bazı servisler varsayılan top-1000 taramasının kaçırdığı standart dışı yüksek portlarda (5901 veya 6379 gibi) çalışır.

## 📖 Öğrendiğim Altı Servis

### 1. FTP (port 21)
- **File Transfer Protocol** — dosya aktarımı için eski, şifresiz bir protokol.
- Genellikle **anonim** girişe (parolasız) açık bırakılır; herkes paylaşılan dosyaları listeleyip indirebilir.
- İstemci komutları: `ls`, `pwd`, `get` (indir), `mget`, `put`, `help`.

### 2. Redis (port 6379)
- Bellek içi **anahtar-değer (key-value)** veri deposu.
- Kimlik doğrulama olmadan ağdaki herkes her şeyi okuyabilir.
- İstemci (`redis-cli`): `ping` → `PONG`, `info`, `keys *`, `dbsize`, `get <key>`.

### 3. SSH (port 22)
- **Secure Shell** — Telnet'in şifreli, modern yerine geçeni.
- Normal kullanıcı olarak giriş yapıp, zayıf bir parolayla `su` (switch user) komutuyla root'a **yetki yükseltme (privilege escalation)**.
- `ls -a` ile **gizli dosyaları** (`.` ile başlayan) bulma.

### 4. MySQL (port 3306)
- **SQL** ile sorgulanan ilişkisel veritabanı.
- Parolasız bir `root` hesabı (ciddi bir yanlış yapılandırma) tüm veriyi açığa çıkardı.
- Öğrenilen SQL: `SHOW DATABASES;`, `USE <db>;`, `SHOW TABLES;`, `SELECT * FROM <tablo>;`, `DESCRIBE <tablo>;`, `WHERE` filtreleri. Her ifade `;` ile biter.

### 5. VNC (port 5901)
- **Virtual Network Computing** — grafiksel uzak masaüstü erişimi (RFB protokolü).
- Bir VNC istemcisiyle (Remmina) **parolasız** bir masaüstüne bağlanma.
- Uzak makinede sistem bilgisi toplama (`whoami`, `uname -r`, `ps aux | grep vnc`) ve geçmiş bir bağlantının IP'sini bulmak için hafif **log incelemesi**.

### 6. NFS (port 2049)
- **Network File Sharing** — dizinleri ağ üzerinden paylaşır.
- Yanlış yapılandırılmış bir paylaşım, hassas bir uzak dizini yerel olarak **bağlayıp (mount)** dosyalarını okumama izin verdi.
- Araçlar: `showmount -e <ip>` (paylaşımları listele), `mount -t nfs <ip>:/yol /mnt/nokta` (bağla). Not: `mkdir` sadece bağlama noktasını oluşturur; asıl bağlamayı `mount` yapar.

## 💡 Önemli Çıkarımlar
- Bu haftanın en büyük açığı süslü bir exploit değildi — **yanlış yapılandırmaydı**: varsayılan/boş parolalar ve anonim erişim.
- **Standart dışı portlardaki** servisler hızlı taramalardan saklanır; `-p-` onları bulur.
- Komutları **doğru makinede** çalıştır — bunu, saldıran makinemle hedef arasında çekirdek (kernel) sürümü farklı olduğunda öğrendim.
- Savunma dersi: her zaman kimlik doğrulama iste, güçlü parola kullan ve hassas dizinleri (`/root` gibi) veya admin hesaplarını asla ağa açma.

## ✅ Durum
Hafta 4 tamamlandı — 6 alıştırmanın hepsi bitti. Programın dört haftası tamam. 🎉
