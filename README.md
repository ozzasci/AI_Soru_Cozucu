# AI Soru Çözücü

Öğrencilere yönelik **PWA (Web)** ve **Android APK** olarak çalışan yapay zeka destekli soru çözme, optik form okuma, test/net hesaplama ve hata defteri uygulaması.

[![Toplam ndirme](https://img.shields.io/github/downloads/ozzasci/AI_Soru_Cozucu/total?label=Toplam%20%C4%B0ndirme&color=4834d4&style=for-the-badge)](https://github.com/ozzasci/AI_Soru_Cozucu/releases/latest)
[![Son Sürüm](https://img.shields.io/github/v/release/ozzasci/AI_Soru_Cozucu?label=Son%20S%C3%BCr%C3%BCm&color=059669&style=for-the-badge)](https://github.com/ozzasci/AI_Soru_Cozucu/releases/latest)

<p>
  <a href="https://github.com/ozzasci/AI_Soru_Cozucu/releases/latest">
    <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Android%20APK%20%C4%B0ndir-v1.0.5%2B-25D366?style=for-the-badge" alt="Android APK ndir" />
  </a>
  <a href="https://ozzasci.github.io/AI_Soru_Cozucu/">
    <img src="https://img.shields.io/badge/%F0%9F%8C%90%20Web%20%2F%20PWA%20A%C3%A7-Taray%C4%B1c%C4%B1-4834d4?style=for-the-badge" alt="Web PWA Aç" />
  </a>
</p>

## Öne Çıkan Özellikler
- **Fotoğraf Kırpma & Döndürme + Gemini Çözüm:** Sayfadaki tek soruyu kırpıp LaTeX destekli adım adım çözüm alma.
- **Kademeli pucu & Benzer Soru Üretimi:** Önce kilit ipucu, ardından pekiştirme sorusu ve sesli okuma/mikrofonla takip sorusu.
- **Test, Net & Optik Form Okuma:** Cevap anahtarı ve optik formu fotoğraf/PDF'ten okuyup ders bazlı net tablosu çıkarma.
- **Hata Defteri, XP, Pomodoro & PDF Çıktı:** Yıldızlı soruları filtreleme, meydan okuma linki ve yazdırma/PDF desteği.
- **Otomatik Sürüm Bildirimi:** GitHub Releases üzerinde daha yeni bir APK çıktığında uygulama açılışında uyarı banner'ı.

## Kurulum (Android APK)
1. Yukarıdaki **Android APK ndir** butonuna dokun ve `AI-Soru-Cozucu.apk` dosyasını indir.
2. Android cihazında ilk kurulumda **Bilinmeyen kaynaklardan yükleme** iznine onay ver.
3. Uygulamayı açıp **⚙️ Ayarlar** bölümünden kendi **Gemini API anahtarını** kaydet.

## Otomatik Derleme (GitHub Actions)
`.github/workflows/build-apk.yml` iş akışı, `main` dalına yapılan her gönderimde Capacitor ile Android projesini derler, özel ikonu gömer ve yeni sürümü **GitHub Releases** altına yükler.

© 2026 Oğuz Bulut