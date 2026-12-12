# ♞ Satranç – PC ve Android uygulaması

Bu klasör, oyunu **Android (APK)** ve **PC (Windows .exe / Mac / Linux)** uygulamasına çeviren eksiksiz projedir.
Oyun dosyası `www/index.html` içindedir (internet gerektirmez, çevrimdışı çalışır).

## 1) En hızlısı: Web uygulaması olarak kur (5 dk, bilgisayar gerekmez)

1. GitHub'da ücretsiz bir hesap aç, yeni bir depo (repository) oluştur ve bu klasörün içindekileri yükle.
2. Depoda **Settings → Pages → Source: GitHub Actions** seç. `pages.yml` otomatik çalışır.
3. Birkaç dakika sonra sana bir adres verir (`https://kullaniciadin.github.io/depoadi/`).
4. Bu adresi **Android'de Chrome** ile aç → ⋮ menü → **Ana ekrana ekle / Uygulamayı yükle**.
   **PC'de Chrome/Edge** ile aç → adres çubuğundaki **Yükle** simgesi.
   Uygulama kendi penceresinde, çevrimdışı çalışır.

## 2) Gerçek APK ve EXE dosyaları (bulutta, kurulum yok)

1. Yukarıdaki gibi dosyaları GitHub deposuna yükle.
2. **Actions → "Uygulamaları derle" → Run workflow** (ya da her yüklemede kendiliğinden çalışır).
3. İş bitince sayfanın altındaki **Artifacts** bölümünden indir:
   - `satranc-android-apk` → **app-debug.apk** (telefona atıp aç; "bilinmeyen kaynaklara izin ver" gerekir)
   - `satranc-windows-latest` → **Satranç Setup .exe** ve taşınabilir .exe
   - `satranc-ubuntu-latest` → **.AppImage** (Linux)
   - `satranc-macos-latest` → **.dmg** (Mac)

> Google Play'e yüklemek için imzalı "release" sürümü gerekir (Android Studio → Build → Generate Signed Bundle).

## 3) Kendi bilgisayarında derlemek istersen

Gerekenler: Node.js 20+ (APK için ayrıca Android Studio ve Java 17).

```bash
npm install

# PC uygulamasını denemek
npm start

# Windows kurulum dosyası (dist/ klasörüne çıkar)
npm run dist:win        # Mac: dist:mac   Linux: dist:linux

# Android
npx cap add android
npx capacitor-assets generate --android   # simgeler (assets/ klasöründen)
npx cap sync android
npx cap open android                      # Android Studio açılır → Run ▶ / Build APK
```

## Dosyalar

| Yol | Ne işe yarar |
| --- | --- |
| `www/` | Oyunun kendisi (+ web uygulaması dosyaları: manifest, çevrimdışı önbellek, simgeler) |
| `electron/main.js` | PC penceresi (F11 = tam ekran) |
| `capacitor.config.json` | Android ayarları (uygulama adı, paket adı) |
| `.github/workflows/` | Bulutta APK/EXE derleme ve web yayını |
| `resources/`, `assets/` | Uygulama simgeleri |

Uygulama adını/paket adını değiştirmek için `package.json` ve `capacitor.config.json` içindeki `Satranç` ve `com.satranc.app` değerlerini düzenle.
