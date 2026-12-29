# Hafta 1 — Siber Güvenliğe Giriş

Programın ilk haftası teori ağırlıklıydı: siber güvenliğin temel ilkeleri, bir saldırının aşamaları ve bir olaya nasıl müdahale edildiği. Burada komut yok ama sonraki haftaların tamamı bu çerçevenin üstüne kuruluyor.

## Öğrendiğim Konular

### Siber Güvenlik Nedir?
Bilgiyi, sistemleri ve ağları yetkisiz erişime, saldırılara ve zarara karşı koruma disiplini.
- **CIA Üçlüsü:** **Confidentiality** (gizlilik), **Integrity** (bütünlük), **Availability** (erişilebilirlik) — güvenliğin üç temel ilkesi. Her açık bu üçünden en az birini bozar.
- **Red Team** (saldırı) vs **Blue Team** (savunma) vs **Purple Team** (ikisinin birlikte çalışması).
- Saldırgan tipleri: script kiddie, hacktivist, organize suç, APT (devlet destekli).

### Cyber Kill Chain (Lockheed Martin)
Bir saldırının adım adım aşamaları — her aşamaya karşı bir savunma düşünülür:

| # | Aşama | Ne olur | Savunma örneği |
|---|-------|---------|----------------|
| 1 | Reconnaissance (Keşif) | Hedef hakkında bilgi toplama (OSINT, tarama) | Dijital ayak izini azaltma |
| 2 | Weaponization (Silahlandırma) | Zararlı yük hazırlama (exploit+payload) | Tehdit istihbaratı |
| 3 | Delivery (İletim) | Yükü ulaştırma (phishing, USB, web) | E-posta filtresi, farkındalık |
| 4 | Exploitation (Sömürü) | Açığı tetikleme | Yama, sertleştirme |
| 5 | Installation (Yerleşme) | Kalıcılık (backdoor) | EDR, uygulama beyaz liste |
| 6 | Command & Control (C2) | Uzaktan yönetim | Çıkış trafiği izleme |
| 7 | Actions on Objectives | Asıl amaç (veri çalma/şifreleme) | DLP, segmentasyon |

> Ana fikir: zincirin **herhangi bir halkasını kırarsan** saldırı durur. Ne kadar erken kırarsan o kadar iyi.

### Olay Müdahale (Incident Response) Yaşam Döngüsü
NIST modeli:
**Hazırlık → Tespit ve Analiz → Sınırlama (Containment) → Yok Etme (Eradication) → Kurtarma (Recovery) → Çıkarılan Dersler (Lessons Learned)**
- Sınırlama = yayılmayı durdur (makineyi ağdan ayır). Yok etme = kök sebebi temizle. Kurtarma = sistemleri güvenle geri aç.

## Önemli Çıkarımlar
- Saldırılar rastgele değil, **aşamalı bir süreç** izler — bunu bilmek savunmayı planlamayı kolaylaştırır.
- Güvenlik yalnızca "hacklenmemek" değil; **gizlilik + bütünlük + erişilebilirliği** bir arada korumaktır.
- Olaya müdahale panikle değil, **belirli bir döngüyle** yapılır.

## Durum
Hafta 1 tamamlandı — Siber güvenliğe giriş, Cyber Kill Chain, Olay Müdahale.
