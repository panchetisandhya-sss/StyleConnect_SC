# Building StyleConnect as an Android APK

The project is configured for Capacitor Android using the exact branding assets:

- **App Icon (SC Shopping Bag):** `public/assets/aistudio/Elegant_Blush_SC_Shopping_Bag_Icon_b8e36933.png`
- **Splash Screen Logo (SC Woman Emblem):** `public/assets/aistudio/StyleConnect_Fashion_Emblem_cb3514e8.png`

---

## Option 1: Fastest APK (Wraps this exact UI with Capacitor)

Keeps every screen, image, animation, and styling detail from the live preview.

1. Export or clone this repository locally.
2. Install dependencies and build the web bundle:
   ```bash
   npm install
   npm run build
   ```
3. Set the hosted API URL before building (native apps cannot use the local Express server):
   ```bash
   VITE_API_BASE_URL=https://your-backend.example npm run build
   ```
   The server must allow Capacitor origins and be configured with live mail settings if verification email is enabled.
4. Regenerate native Android icon & splash drawables and sync:
   ```bash
   npx capacitor-assets generate --android --ios --iconBackgroundColor '#FAF4EC' --splashBackgroundColor '#FAF4EC'
   npx cap sync android
   ```
5. Build the APK:
   ```bash
   cd android && ./gradlew assembleDebug
   ```
   The installable file is `android/app/build/outputs/apk/debug/app-debug.apk`.

The native app opens directly on the branded splash screen and maps Android Back to the previous in-app screen/tab. iOS builds require macOS and Xcode; generate the iOS platform with Capacitor before opening it in Xcode.

---

## Option 2: Native Expo / React Native APK

Use `expo/app.json` and `expo/eas.json` when porting the screens into a React Native Expo project, then run:

```bash
npm install -g eas-cli
eas login
eas build -p android --profile preview
```

EAS Build compiles a downloadable `.apk` in the cloud with your SC shopping bag icon and SC woman emblem splash screen.
