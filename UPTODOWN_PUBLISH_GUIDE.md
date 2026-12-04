# GitHub, Monetization & Uptodown Publishing Guide

## Step 1: GitHub par Push aur APK Download karein
1. GitHub par ek naya repository banayein (e.g. `carrom-strike`).
2. ZIP ko extract karein aur saari files repository me upload/push karein.
3. GitHub par **Actions** tab kholein — `Test & Build Android APK` workflow automatically chalega:
   - Pehle sabhi 11 physics & rules tests pass karega (`npm test`).
   - Phir `app-debug.apk` aur `app-release-unsigned.apk` build karega.
4. Workflow finish hone par niche **Artifacts** se `carrom-strike-debug-apk` download karke apne phone par install karein aur khud test karke khelein!

---

## Step 2: Paise Kamane ke liye Live Ads Setup (Uptodown Best Practices)
Kyunki Uptodown par Play Store ke bina bhi log APK install karte hain (kuch phones me Google Play Services nahi hoti), **Start.io** ya **Unity Ads** sabse reliable hain:

### Recommended: Start.io (Bina Play Store ke smoothly chalta hai)
1. [portal.start.io](https://portal.start.io) par free publisher account banayein aur apna Android app add karke **App ID** copy karein.
2. `app/build.gradle.kts` me Start.io dependency uncomment karein:
   `implementation("com.startapp:inapp-sdk:5.1.0")`
3. `app/src/main/java/com/indieforge/carromstrike/AdConfig.java` me:
   - `ACTIVE_PROVIDER = Provider.START_IO;`
   - `START_IO_APP_ID = "AAPKI_REAL_APP_ID";`
   - `TEST_MODE = false;`
4. `AdManager.java` me commented StartApp SDK calls enable karein.

*(Unity Ads aur Google AdMob ke bhi exact hooks `AdConfig.java`, `AdManager.java`, aur `app/build.gradle.kts` me ready hain.)*

---

## Step 3: Release Keystore se APK Sign karein (Uptodown ke liye Zaroori)
Uptodown par publish karne ke liye APK debug-signed nahi, **release-signed** hona chahiye:
```bash
keytool -genkey -v -keystore carrom-release.keystore -alias carromkey -keyalg RSA -keysize 2048 -validity 10000
```
GitHub Repo **Settings -> Secrets and variables -> Actions** me ye 4 secrets add karein:
- `ANDROID_KEYSTORE_BASE64`: `base64 -w 0 carrom-release.keystore` ka output
- `ANDROID_KEYSTORE_PASSWORD`: keystore password
- `ANDROID_KEY_ALIAS`: `carromkey`
- `ANDROID_KEY_PASSWORD`: key password

Ab dobara push karte hi GitHub Actions **signed Release APK** bana dega!

---

## Step 4: Uptodown Developers Console par Upload karein
1. [developers.uptodown.com](https://developers.uptodown.com) par free account banayein.
2. **Add new app** par click karein:
   - **APK:** Apna signed `app-release.apk` upload karein.
   - **Icon:** `store-assets/icon_512.png` upload karein.
   - **Feature Graphic / Screenshots:** `store-assets/feature_banner_1024x500.png` aur apne phone se gameplay ke 3–4 real screenshots add karein.
   - **Description:** Classic, Freestyle Blitz aur 2P Pass & Play features highlight karein.
3. Submit karein — Uptodown editorial team check karne ke baad free me publish kar degi.
