# CFSI E-Diary PWA - Deployment & APK Build Guide

## Overview
This is a Progressive Web App (PWA) version of the CFSI E-Diary system that works on all devices and can be installed as a native app on Android and iOS.

---

## Option 1: Deploy as Progressive Web App (Recommended)

### Step 1: Deploy to Vercel (Easiest)

1. Click **"Publish"** button in v0
2. Select or create a GitHub repository
3. Vercel will automatically deploy your PWA
4. Your app will be live at `https://your-domain.vercel.app`

### Step 2: Install on Mobile (PWA)

**On Android:**
- Open the app in Chrome
- Tap the menu (⋮) → "Install app"
- App will appear on home screen

**On iPhone (iOS):**
- Open the app in Safari
- Tap Share icon → "Add to Home Screen"
- App will appear on home screen

---

## Option 2: Build as Native Android APK

### Prerequisites
- Windows/Mac/Linux
- Node.js installed
- Android Studio (optional, for emulator testing)

### Method A: Using Capacitor (Easiest)

**Step 1: Install Capacitor**
```bash
npm install -g @capacitor/cli
npm install @capacitor/core @capacitor/android
```

**Step 2: Initialize Capacitor Project**
```bash
cd /path/to/your/project
npx cap init
```

When prompted:
- App Name: CFSI E-Diary
- App ID: com.cfsi.ediary
- Web dir: public

**Step 3: Add Android Platform**
```bash
npx cap add android
```

**Step 4: Build APK**
```bash
npx cap build android
```

This will open Android Studio. To build APK:
1. In Android Studio → Build → Build Bundle(s) / APK(s) → Build APK(s)
2. APK will be generated in: `android/app/release/app-release.apk`

---

### Method B: Using Apache Cordova

**Step 1: Install Cordova**
```bash
npm install -g cordova
```

**Step 2: Create Cordova Project**
```bash
cordova create cfsi-ediary com.cfsi.ediary "CFSI E-Diary"
cd cfsi-ediary
```

**Step 3: Add Android Platform**
```bash
cordova platform add android
```

**Step 4: Copy Web Files**
```bash
cp -r /path/to/your/public/* www/
```

**Step 5: Build APK**
```bash
cordova build android --release
```

APK location: `platforms/android/app/build/outputs/apk/release/`

---

### Method C: Using Flutter (Advanced)

For maximum performance, you can wrap the web app in Flutter:

1. Install Flutter SDK
2. Create Flutter web project
3. Load the PWA inside WebView
4. Build: `flutter build apk`

---

## File Structure

```
/public
├── index.html          # Main app (mobile-optimized)
├── style.css          # Mobile-first responsive styling
├── script.js          # App logic
├── manifest.json      # PWA manifest (enables installation)
├── app-icon.jpg       # App icon (192x192, 512x512)
├── sw.js              # Service worker (offline support)
└── original-*         # Backup files from original system
```

---

## Key Features

✅ **Mobile-First Design** - Optimized for phones and tablets
✅ **Offline Support** - Service worker caches app for offline access
✅ **Touch-Friendly** - Large buttons, easy navigation
✅ **Installable** - Acts like a native app
✅ **Safe Area Support** - Works with notches and home indicators
✅ **PWA Manifest** - App shortcuts and splash screens
✅ **Responsive** - Works from 320px to 2560px screens

---

## Testing

### Test PWA Locally
```bash
# Run a local HTTP server (required for SW)
python3 -m http.server 8000

# Open http://localhost:8000 in browser
```

### Test on Android Device
1. Enable USB Debugging on Android
2. Connect device via USB
3. Use `adb`:
```bash
adb install app-release.apk
```

---

## Play Store Submission

To publish on Google Play Store:

1. Generate signing key:
```bash
keytool -genkey -v -keystore cfsi.keystore -keyalg RSA -keysize 2048 -validity 10000
```

2. Sign APK:
```bash
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 \
  -keystore cfsi.keystore app-release-unsigned.apk alias_name
```

3. Create Play Store account at https://play.google.com/console
4. Upload signed APK
5. Fill app details and submit for review

---

## Troubleshooting

**Service Worker not working?**
- Ensure HTTPS is enabled (required for PWA)
- Check browser console for SW errors
- Try: Settings → Application → Service Workers

**APK won't install?**
- Enable "Unknown sources" on Android
- Check Android version compatibility (min 5.0)
- Verify APK is properly signed

**App crashes on startup?**
- Check browser console (F12)
- Verify all assets are loading
- Test in Chrome DevTools mobile emulation first

---

## Mobile Optimization Tips

1. **Images**: Use WebP format for smaller file sizes
2. **Storage**: Increase cache size in sw.js for more offline functionality
3. **Performance**: Minify CSS/JS for production
4. **Testing**: Use Chrome DevTools → Device Emulation for testing

---

## Next Steps

1. Deploy to Vercel using the "Publish" button
2. Test PWA on mobile (Chrome on Android, Safari on iOS)
3. For APK: Follow Method A (Capacitor) for easiest setup
4. Consider publishing to Play Store for wider distribution

---

## Support

For issues or questions:
- Check browser console (F12)
- Verify manifest.json is valid at: https://www.pwabuilder.com/
- Test offline functionality by going to DevTools → Network → "Offline"

---

## License
This system is for internal school use only.
