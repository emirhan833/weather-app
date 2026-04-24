# Android Weather

Bu proje Kotlin tabanlı Android uygulamasıdır ve `hava-durumu.html` dosyasını `WebView` içinde açar.

## 1) Uygulama ikonunu ekle (gönderdiğin görsel)

1. Gönderdiğin ikonu `app_icon.png` adıyla kaydet.
2. Dosyayı şu klasöre koy:

```bash
android-weather/app/src/main/res/drawable/app_icon.png
```

Not: Manifest hazırlandı ve ikonu buradan okuyor:
- `android:icon="@drawable/app_icon"`
- `android:roundIcon="@drawable/app_icon"`

## 2) GitHub'a push et

`/Users/emir/Desktop/web` içindeyken:

```bash
cd /Users/emir/Desktop/web
git init
git add .
git commit -m "Android weather app initial version"
git branch -M main
git remote add origin https://github.com/KULLANICI_ADIN/REPO_ADI.git
git push -u origin main
```

Eğer repo zaten varsa sadece:

```bash
cd /Users/emir/Desktop/web
git add .
git commit -m "Update android app"
git push
```

## 3) Codespaces ile online build al

1. GitHub'da repo sayfasına git.
2. `Code` > `Codespaces` > `Create codespace on main`.
3. Codespace terminalinde:

```bash
sudo apt-get update
sudo apt-get install -y openjdk-17-jdk gradle
cd android-weather
gradle assembleDebug
```

## 4) APK nerede oluşur?

Build başarılı olunca APK:

```bash
android-weather/app/build/outputs/apk/debug/app-debug.apk
```

Codespaces dosya panelinden indirip Android cihazına kurabilirsin.

## 5) Hızlı sorun giderme

- `app_icon` hatası alırsan: `app/src/main/res/drawable/app_icon.png` dosyası eksiktir.
- Gradle bellek hatası olursa tekrar çalıştır:

```bash
gradle --no-daemon assembleDebug
```

- Konum çalışmazsa uygulama izinlerinden konumu etkinleştir.
