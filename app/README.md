# Iron Threads — Mobile App

The official **Iron Threads Wrestling** mobile app for iOS and Android.

The app is a native wrapper around [ironthreadswrestling.com](https://ironthreadswrestling.com), built with [Capacitor](https://capacitorjs.com). It shows your live Shopify store inside a real app, which means:

- **Always up to date** — products, prices, collections, and checkout are your live site. Update Shopify, and the app updates instantly. No app releases needed for content changes.
- **Real checkout** — Shopify's checkout (including Shop Pay, Google Pay, Apple Pay on the web) works inside the app.
- **Branded** — the real Iron Threads anvil logo as app icon and splash screen, offline screen, native status bar.

```
app/
├── capacitor.config.json   ← app ID, name, website URL, splash/status bar config
├── package.json
├── assets/                 ← source icon + splash art (replace with your real logo!)
├── www/                    ← offline fallback pages shown when there's no internet
├── android/                ← ready-to-open Android Studio project
└── ios/                    ← ready-to-open Xcode project (requires a Mac)
```

---

## Build the Android app

**You need:** [Android Studio](https://developer.android.com/studio) (free, Windows/Mac/Linux) and [Node.js](https://nodejs.org).

```bash
cd app
npm install
npx cap sync
npx cap open android
```

Android Studio opens the project. Then:

- **Test on your phone:** enable Developer Mode + USB debugging on your Android phone, plug it in, press the green ▶ Run button.
- **Build for the Play Store:** menu **Build → Generate Signed App Bundle** → follow the wizard to create a signing key → you get an `.aab` file to upload to the [Google Play Console](https://play.google.com/console) ($25 one-time developer fee).

## Build the iOS app

**You need:** a Mac with [Xcode](https://apps.apple.com/app/xcode/id497799835), Node.js, and an [Apple Developer account](https://developer.apple.com/programs/) ($99/year) to put it on the App Store.

```bash
cd app
npm install
npx cap sync
npx cap open ios
```

Xcode opens the project. Select your team under **Signing & Capabilities**, pick your iPhone or a simulator, and press ▶. For the App Store: **Product → Archive** → **Distribute App**.

> ⚠️ **App Store review note:** Apple sometimes rejects apps that are "just a website" (guideline 4.2). To improve approval odds, consider adding push notifications for drops/restocks (e.g. via OneSignal) — happy to add that if you want. Google Play is generally fine with store apps like this.

---

## Customize

### Update the logo art

The icon and splash screens are built from the official Iron Threads anvil logo (`assets/logo.png`). If the logo ever changes:

1. Replace the files in `assets/`:
   - `icon.png` — 1024×1024, your logo on a solid background
   - `icon-foreground.png` / `icon-background.png` — Android adaptive icon layers (logo on transparent / plain background)
   - `splash.png` and `splash-dark.png` — 2732×2732, logo centered, kept within the middle ~1100px so it never gets cropped
2. Regenerate all sizes: `npm run assets` (needs internet), then `npx cap sync`.

### Change colors / app name / website URL

Everything lives in `capacitor.config.json`. After editing, run `npx cap sync`.

---

## How this app relates to the rest of this repo

The repository root contains a separate project: a Shopify MCP server that lets Claude manage the store. The two don't depend on each other — this `app/` folder is self-contained.
