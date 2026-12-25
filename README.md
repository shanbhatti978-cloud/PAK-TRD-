# Pakistan Trader Corporation

Offline instalment aur inventory app (Capacitor, Android). App ID: `com.pakistantrader.app`

## Zaroori baat
Yeh **original source code nahi** hai. `web/` mein APK se nikala hua compiled (minified) web app hai.

## Folder
- `web/` — app ka web code (`webDir`)
- `web/premium/` — premium design (`premium.css`), Online Settings aur setup fix (`premium.js`)
- `web/assets/index-7iiTWYz-.js` — side menu navigation fix is file mein hai
- `capacitor.config.json`, `package.json`
- `android-res/` — app icon aur splash
- `.github/workflows/build-apk.yml` — push par APK banata hai

## APK build
Repository Secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`. APK Actions tab ke Artifacts mein milti hai.

## Online
Online Settings sirf phone mein save hoti hain. Sync/server code abhi nahi bana.

Signing key aur password kabhi is repository mein na daalein.
