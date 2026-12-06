# Our Space — Command Cheat Sheet & Go-Live Guide

---

## Quick Push to Live (Copy-Paste Order)

### 1. On Windows (`D:\our_space`) — Check & Push Code
Make sure `ServerConfig.useProduction = true` in [`frontend/lib/services/server_config.dart`](frontend/lib/services/server_config.dart), then run:
```powershell
cd D:\our_space\frontend
flutter analyze
flutter test

cd D:\our_space
git add -A
git commit -m "Push to production"
git push origin main
```

### 2. SSH into Oracle Cloud (`129.159.229.68`)
```powershell
ssh -i "C:\Users\ARUN R\Downloads\ssh-key-2026-08-01.key" ubuntu@129.159.229.68
```

### 3. On Oracle Server — Deploy Backend & Check Services
```bash
cd /var/www/our_space/backend
sudo git pull origin main
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan optimize:clear
sudo supervisorctl restart laravel-worker reverb
sudo supervisorctl status
curl -i http://127.0.0.1/api/db-status
```

### 4. On Windows — Verify Live API & Build Release APK
```powershell
curl.exe -i http://129.159.229.68/api/db-status

cd D:\our_space\frontend
flutter build apk --release
```
APK output: `D:\our_space\frontend\build\app\outputs\flutter-apk\app-release.apk`

Install directly on connected phone (optional):
```powershell
flutter devices
flutter install --release -d <DEVICE_ID>
```

---

## Switch Between Local & Production Mode

Edit [`frontend/lib/services/server_config.dart`](frontend/lib/services/server_config.dart):

- **Production:**
  ```dart
  static const bool useProduction = true;
  static const bool productionUseHttps = false;
  static const String productionHost = '129.159.229.68';
  ```

- **Local Development:**
  ```dart
  static const bool useProduction = false;
  static const String localHostFallback = '<YOUR_PC_WIFI_IPV4>';
  ```
  Get your Windows Wi-Fi IPv4:
  ```powershell
  Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -notmatch 'Loopback' -and $_.IPAddress -notmatch '^169\.254\.' } | Select-Object InterfaceAlias, IPAddress
  ```

---

## Local Development Commands

### Start Backend (`D:\our_space\backend`, with MySQL running)
Terminal 1 — API:
```powershell
cd D:\our_space\backend
php artisan config:clear
php artisan migrate
php artisan serve --host=0.0.0.0 --port=8000
```
Terminal 2 — WebSockets:
```powershell
cd D:\our_space\backend
php artisan reverb:start
```
Terminal 3 — Queue *(optional)*:
```powershell
cd D:\our_space\backend
php artisan queue:listen
```

### Run Frontend (`D:\our_space\frontend`)
```powershell
cd D:\our_space\frontend
flutter devices
flutter run -d emulator-5554
```
For a physical phone over ADB if Wi-Fi firewall blocks ports `8000`/`8080`:
```powershell
adb -s <DEVICE_ID> reverse tcp:8000 tcp:8000
adb -s <DEVICE_ID> reverse tcp:8080 tcp:8080
```

---

## Troubleshooting Commands

- **Gradle `javaHome` error (`Android Studio\jbr\bin\java.exe`):**
  ```powershell
  cd D:\our_space\frontend\android
  .\gradlew.bat --stop
  ```
- **Server `.git/FETCH_HEAD: Permission denied` (run once on Oracle):**
  ```bash
  sudo chown -R ubuntu:www-data /var/www/our_space/.git
  ```
- **`flutter doctor` `Android license status unknown` (`cmdline-tools;24.0`):**
  Expected when `sdkmanager.bat` delegates to `android.exe`; licenses in `C:\Android\sdk\licenses\` already exist and builds still work.
- **`flutter upgrade` blocked by `D:\flutter\Main_Android\`:**
  Close Android Studio and move `D:\flutter\Main_Android` out of `D:\flutter` before running `flutter upgrade` (do not run `--force` while it is inside `D:\flutter`).

---

## Pre-Play Store Checklist (Future)
1. Domain + HTTPS/WSS with Certbot in Nginx, set `productionUseHttps = true` in [`frontend/lib/services/server_config.dart`](frontend/lib/services/server_config.dart), and remove `android:usesCleartextTraffic="true"` from [`frontend/android/app/src/main/AndroidManifest.xml`](frontend/android/app/src/main/AndroidManifest.xml).
2. Change `applicationId = "com.example.frontend"` in [`frontend/android/app/build.gradle.kts`](frontend/android/app/build.gradle.kts) and update Firebase `google-services.json`.
3. Add a real release keystore in [`frontend/android/app/build.gradle.kts`](frontend/android/app/build.gradle.kts) and run `flutter build appbundle --release`.
