DAILY POUR — COFFEE STUDIO (ANDROID PWA)

This is an installable Progressive Web App (PWA).

IMPORTANT:
Android Chrome requires a secure HTTPS website (or localhost) to install a PWA.
Opening index.html directly from the ZIP/file manager will let you preview the app,
but will NOT enable the full Android install experience.

HOW TO INSTALL ON ANDROID:
1. Upload/extract the contents of this ZIP to an HTTPS static host.
   Keep index.html, manifest.webmanifest, service-worker.js, and the icons folder
   together in the same directory.
2. Open the HTTPS website in Google Chrome on your Android phone.
3. Wait for the page to finish loading once (this also caches the app for offline use).
4. Open Chrome's ⋮ menu and choose "Install app" or "Add to Home screen".
5. Confirm. Daily Pour will appear on your home screen and launch in standalone mode.

OFFLINE:
After the first successful visit while online, the service worker caches the app shell.
The recipe app can then reopen offline. Clear site data only if you want to reset its cache.

FILES:
- index.html: the coffee recipe app
- manifest.webmanifest: Android install metadata and app display settings
- service-worker.js: offline app-shell cache
- icons/: home-screen icons

No APK is required. This PWA installs from Chrome as a web app.
