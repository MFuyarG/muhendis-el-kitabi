# İnteraktif Mühendis El Kitabı · V1
### ISO 286-1 / ISO 286-2 Limitler ve Alıştırmalar

ISO 286 tablolarında satır satır sapma aramadan, geçme türünü saniyeler içinde bulmak için hazırlanmış, ücretsiz, Türkçe ve internetsiz çalışan bir mühendislik aracı.

**Hazırlayan:** Mücahit Furkan UYAR · [LinkedIn](https://www.linkedin.com/in/mfuyar/)

![Ekran görüntüsü](ekran_goruntusu.jpg)

---

## 🚀 Hemen dene (kurulum yok)
Tarayıcıda aç: **https://KULLANICI_ADI.github.io/muhendis-el-kitabi/**

## ⬇️ Windows uygulamasını indir
[**Releases**](../../releases/latest) sayfasından `Muhendis-Interaktif-El-Kitabi-v1.exe` dosyasını indirip çift tıklayın. Kurulum gerekmez.

---

## Özellikler
- 0–500 mm anma ölçüsü, IT5–IT13 tolerans kaliteleri, C–U delik ve c–u mil sapmaları
- Boşluklu / ara / sıkı geçme tespiti (Smax, Smin, Tf)
- Ölçekli tolerans bölgesi diyagramı
- ISO 286-2 sapma tablosu ve tercih edilen alıştırmalar rehberi
- Adım adım hesap izi: her değerin hangi tablo ve kuraldan geldiği
- Tek tıkla A4 hesap föyü: yazdır, PDF kaydet, kopyala

Hesaplamalar ISO 286-2 tablo değerleriyle otomatik testlerden geçirilmiştir (uygulama içinde "Öz-test" ile kendiniz de doğrulayabilirsiniz).

---

## Sistem gereksinimleri (.exe)
| | |
|---|---|
| İşletim sistemi | Windows 10 veya Windows 11, 64-bit |
| Ek yazılım | **Microsoft Edge WebView2 Runtime**: Windows 11'de ve güncel Windows 10'da zaten yüklüdür. Yoksa uygulama otomatik olarak varsayılan tarayıcınızda açılır. İsterseniz buradan kurabilirsiniz: https://developer.microsoft.com/microsoft-edge/webview2/ |
| Python vb. | **Gerekmez** (her şey .exe'nin içinde) |
| İnternet | Gerekmez (yalnızca ziyaretçi sayacı ve LinkedIn bağlantısı için kullanılır) |
| Boyut | ~12,8 MB |

### İlk açılışta
- **"Windows kişisel bilgisayarınızı korudu"** (SmartScreen) uyarısı çıkabilir. Uygulama dijital olarak imzalı olmadığı için bu normaldir: **Ek bilgi → Yine de çalıştır**.
- Tek dosyalık paket olduğu için ilk açılış 3–5 saniye sürebilir.
- Bazı antivirüs programları PyInstaller ile paketlenmiş uygulamaları yanlışlıkla işaretleyebilir. Şüphe duyarsanız tarayıcı sürümünü kullanabilirsiniz.

**Dosya doğrulama (SHA-256):**
`33f9fbfc8b2e5968df053d236a2be156bbc66a0ffcef89a3f280943a4b192c89`
PowerShell: `Get-FileHash .\Muhendis-Interaktif-El-Kitabi-v1.exe`

## macOS / Linux / telefon
`.exe` yalnızca Windows'ta çalışır. Diğer cihazlarda yukarıdaki tarayıcı bağlantısını kullanın ya da `index.html` dosyasını indirip Chrome / Edge / Firefox ile açın.

## Kaynak kod
Uygulamanın tamamı tek dosya halinde `index.html` içindedir; HTML, CSS ve JavaScript kodu okunabilir durumdadır.

---

## Yol haritası
- **V2:** Cıvatalı Bağlantı Tasarım Asistanı
- **V3:** Dört Çubuk Mekanizması

Geri bildirim ve öneriler için Issues sekmesini ya da LinkedIn'i kullanabilirsiniz.

> ⚠️ Bu araç tasarım sürecini hızlandırmak içindir; kritik uygulamalarda sonuçları güncel standart metniyle doğrulayınız.

*"Tüketen Türkiye değil, üreten Türkiye için."*
