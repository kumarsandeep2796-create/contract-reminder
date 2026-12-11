CONTRACT REMINDER - ANDROID STARTER

Contents:
- index.html: working local-first starter app
- manifest.webmanifest: installable PWA metadata
- sw.js: offline cache service worker

IMPORTANT LIMITATIONS
1. This is a starter app, not the complete AI contract-reading system.
2. It stores project records and uploaded PDFs in browser IndexedDB on the device.
3. Obligations are currently entered manually. AI extraction, PDF text parsing and OCR still need to be implemented and tested.
4. Notifications are checked when the app is open. This PWA does not guarantee 10/5/1-day notifications while closed.
5. Back up regularly using the Backup screen. Clearing browser site data can erase the local database.

INSTALLATION FROM ANDROID ONLY
A PWA needs an HTTPS website to be installed reliably. You can publish these files using a free static hosting service such as GitHub Pages, using the GitHub mobile website/app. Then open the HTTPS address in Chrome and choose Add to Home screen / Install app.

For dependable scheduled background notifications, a native Android APK (with Android AlarmManager/WorkManager) is the next development stage. Building/signing that APK generally requires an Android build environment; this starter is not an APK.
