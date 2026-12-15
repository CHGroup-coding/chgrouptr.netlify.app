# CHGroupTR

CHGroupTR, geliştiriciler ve bilgisayar kullanıcıları için tasarlanmış bir
masaüstü, Android ve web çalışma alanıdır. Uygulama kod düzenleme, CSS
denemeleri, QR kod ve barkod üretimi, namaz vakti bilgisi, VSIX indirme ve
iletişim araçlarını tek arayüzde toplar.

## Özellikler

- Geliştirici çalışma alanı ve hızlı görevler
- HTML/CSS/JavaScript deney alanı
- QR kod oluşturma, ön izleme ve indirme
- Barkod oluşturma ve indirme
- VSIX dosyası indirme ve yönetimi
- Masaüstü, Android ve web kullanımı
- Açılışta 15 aşamalı yazılım mantık soruları
- Çıkış ve yeniden girişte mantık sorularını sıfırlama
- Konami kısayolu ile doğrudan 15. soruya geçme

## Giriş Mantık Soruları

Uygulama açıldığında 15 yazılım sorusu, kolaydan zora doğru gösterilir. Yanlış
cevap verildiğinde kullanıcı otomatik olarak 1. soruya döndürülür.

Dizinin tanımı `index.html` içindeki `const gizliParola` bölümündedir.

## Gereksinimler

- Node.js 22 veya üzeri
- npm
- Windows masaüstü derlemesi için Electron desteği
- Android derlemesi için JDK 17 ve Android SDK

## Kurulum

```powershell
npm install
```

## Masaüstü Uygulamasını Çalıştırma

```powershell
npm start
```

Geliştirme kısayolu olarak da kullanılabilir:

```powershell
npm run dev
```

## Web Paketini Hazırlama

Web çıktısını oluşturmak ve Android kaynaklarını hazırlamak için:

```powershell
npm run android:prepare
```

Hazırlanan web dosyaları `www` klasöründe bulunur.

## Masaüstü Derlemeleri

Windows taşınabilir sürüm:

```powershell
npm run build:win:portable
```

Windows kurulum sürümü:

```powershell
npm run build:win:installer
```

Windows taşınabilir ve kurulum sürümleri:

```powershell
npm run build:win
```

Linux, macOS ve diğer derleme komutları `package.json` içinde tanımlıdır.
Windows imzalama ayrıntıları için `WINDOWS_SIGNING.md` dosyasına bakın.

## Android Derlemesi

```powershell
npm run android:sync
npm run android:debug
```

Android kurulum ve dağıtım ayrıntıları için `ANDROID_BUILD.md` dosyasına bakın.

## Proje Yapısı

```text
index.html                 Ana web arayüzü
style.css                  Global stiller
script.js                  Ana istemci davranışları
main.js                    Electron ana süreci
preload.js                 Electron güvenli köprü katmanı
manifest.webmanifest       Web uygulaması bildirimi
sw.js                      Service worker
scripts/                   Derleme ve hazırlama betikleri
www/                       Hazırlanan web çıktısı
android/                   Android/Capacitor projesi
dist/                      Masaüstü derleme çıktıları
downloads/                 İndirilebilir uygulama dosyaları
```

## Geliştirme Notları

- `node_modules`, derleme çıktıları ve Android derleme klasörleri Git
  işlemlerine dahil edilmemelidir.
- Ana işlevler `index.html` ve `script.js` dosyalarında bulunur.
- Yeni bir web düzenlemesinden sonra Android paketi için
  `npm run android:prepare` komutunu çalıştırın.
- Yaptığınız değişiklikler için önce sözdizimi kontrollerini çalıştırın:

```powershell
npm run check
```

## Lisans

Bu proje `LICENSE-AND-PRIVACY.txt` dosyasında açıklanan lisans ve gizlilik
koşullarına tabidir.
