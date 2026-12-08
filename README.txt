LULLU DIARY — Apple Safari / iPhone PWA package

FILES
- index.html: existing app with Apple Safari/PWA metadata and iOS voice-order adjustments
- manifest.webmanifest: home-screen app name, display mode and icons
- sw.js: offline app-shell cache
- icons/: app icons generated from the logo already embedded in the supplied HTML

DEPLOYMENT
1. Upload the contents of this folder to the ROOT of a stable HTTPS website (for example, the existing GitHub Pages repository). Keep the file names and folders unchanged.
2. Open the HTTPS website in Safari on the iPhone.
3. Tap Share -> Add to Home Screen -> Add.
4. Open LULLU DIARY from its new Home Screen icon once while online so the offline cache can be installed.

IMPORTANT
- This package is for Apple Safari/PWA only. It does not rebuild or modify your existing Android APK.
- Voice Order uses browser speech recognition when available. On iPhone, availability depends on iOS/Safari, Siri and the selected Dictation language; if speech recognition is unavailable, tap the text box and use the iPhone keyboard microphone (Dictation).
- Voice recognition may need an internet connection and is not guaranteed offline. The rest of the app shell can be cached for offline use.
- Customer records use browser local storage. iPhone Home Screen app storage is separate from the Android APK and may also be separate from a Safari browser tab. Use the app's Backup/Restore feature regularly; transfer data with a backup file if needed.
- HTTPS is required for service workers and microphone access. Hosting, domain and account availability are outside this ZIP; no website can be guaranteed never to expire or be suspended.
