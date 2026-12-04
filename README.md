# Carrom Strike (Android + Web)

**Carrom Strike** is a fast, lightweight, 100% offline-capable Carrom Pool–style Android & web game engineered with sub-stepped 2D rigid-disc physics, smart shot-simulating AI, procedural Web Audio sound effects, customizable boards/strikers, and an Uptodown-ready monetization layer.

![Feature Banner](store-assets/feature_banner_1024x500.png)

## Key Features
- **3 Game Modes:**
  - **Classic Carrom:** Traditional 9 White vs 9 Black coins + Red Queen cover rules.
  - **Freestyle Blitz:** High-speed point scoring (`White = 10`, `Black = 20`, `Covered Queen = 50`).
  - **2P Pass & Play:** Offline multiplayer on a single device.
- **3 AI Difficulty Tiers:** `Rookie`, `Club Pro`, and `Master` powered by ghost-ball trajectory search + physics shot simulation.
- **Precision Sub-stepped Physics:** 10 substeps per 60Hz frame prevent high-speed tunneling on break shots while maintaining cloth/powder friction and corner pocket funneling.
- **Luxury Procedural UI & Themes:** Offscreen-cached high-DPI wood textures, 4 unlockable Board Themes (`Royal Rosewood`, `Emerald Club`, `Midnight Neon`, `Champs Slate`), 4 Striker Skins, particle bursts, and animated pocket drops.
- **Zero External Asset Bloat:** Procedural Web Audio synthesis (wooden clacks, wall thuds, pocket drops, fanfare) + pure Android SDK WebView host (`< 2 MB` APK).
- **Automated Verification:** Includes full ES module test coverage (`npm test`) and GitHub Actions APK CI.

## Project Structure
```text
carrom-strike/
├── .github/workflows/build-apk.yml   # Runs unit tests + builds Debug & Release APKs
├── app/
│   ├── build.gradle.kts              # Android build config (minSdk 24, targetSdk 35)
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/indieforge/carromstrike/
│       │   ├── AdConfig.java         # Switch ad provider & publisher IDs here
│       │   ├── AdManager.java        # Non-blocking ad abstraction (Start.io/Unity/AdMob)
│       │   └── MainActivity.java     # Secure same-origin HTTPS WebView + haptics bridge
│       ├── res/                      # Adaptive + legacy PNG mipmap icons & styles
│       └── assets/www/               # Complete game engine & responsive UI
│           ├── index.html
│           ├── css/style.css
│           └── js/
│               ├── ai.js             # Smart AI shot selector
│               ├── audio.js          # Procedural Web Audio synthesizer
│               ├── constants.js      # Geometry, themes, skins, rack generator
│               ├── game.js           # UI & match state controller
│               ├── monetization.js   # AndroidBridge & cooldown-paced ad bridge
│               ├── physics.js        # Sub-stepped 2D physics & raycast preview
│               ├── renderer.js       # High-DPI 2D Canvas renderer
│               └── rules.js          # Pure Carrom Classic & Freestyle rule engine
├── store-assets/                     # 512x512 icon & 1024x500 feature banner
├── tests/carrom.test.mjs             # Automated Node.js test suite
├── PRIVACY_POLICY.md                 # Privacy policy template for Uptodown & ad networks
└── UPTODOWN_PUBLISH_GUIDE.md         # Step-by-step GitHub build, monetization & Uptodown guide
```

## Quick Start

### 1. Run Unit Tests Locally
Requires Node.js 20+:
```bash
npm test
```

### 2. Play Directly in Any Browser
Serve `app/src/main/assets/www` over any local HTTP server (required for ES modules):
```bash
python3 -m http.server 8080 --directory app/src/main/assets/www
```
Then open `http://localhost:8080`.

### 3. Build Android APK Automatically on GitHub
1. Push this repository to GitHub.
2. Open the **Actions** tab -> **Test & Build Android APK** runs automatically.
3. Download the compiled `carrom-strike-debug-apk` or `carrom-strike-release-apk` artifact directly!
4. To sign release builds automatically in CI, generate a keystore (`keytool`) and add GitHub repository secrets:
   - `ANDROID_KEYSTORE_BASE64`
   - `ANDROID_KEYSTORE_PASSWORD`
   - `ANDROID_KEY_ALIAS`
   - `ANDROID_KEY_PASSWORD`

### 4. Enable Real Ad Monetization (Start.io / Unity Ads / AdMob)
See [UPTODOWN_PUBLISH_GUIDE.md](UPTODOWN_PUBLISH_GUIDE.md) for configuring **Start.io** (recommended for Uptodown/non-Play Store APKs), **Unity Ads**, or **Google AdMob** in `AdConfig.java` and `app/build.gradle.kts`.
