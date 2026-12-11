ARCANE VALOR — PHONE-READY V1 PACKAGE

WHAT THIS IS
A mobile-optimised web app/PWA package based on the latest V5 daily brief. It includes a standalone home-screen mode, mobile navigation refinements, app manifest, icons and a basic offline shell cache.

IMPORTANT LIMITATION
This package is not yet hosted on a public HTTPS address. Android Chrome requires the app to be served over HTTPS (or localhost) to install it as a proper PWA and run the service worker. Opening index.html directly from a downloaded file is useful for a preview, but does not enable full PWA installation/offline caching.

HOW TO PUT IT ON YOUR SAMSUNG PHONE
1. Upload the complete ZIP contents to a static HTTPS host (for example, a static site host) while keeping the folder structure.
2. Open the resulting HTTPS site in Chrome on your Samsung phone.
3. In Chrome, open the three-dot menu and choose Install app or Add to Home screen (wording varies).
4. Launch ARCANE VALOR from the new home-screen icon.

DATA & PRIVACY
This V1 stores app data in browser localStorage on the device/browser profile. It does not provide secure user accounts, encrypted cloud backup, or cross-device sync. Do not use it on a shared device if the information is private. Clearing Chrome site data can erase locally stored app data; export/backup features should be used where available.

INTEGRATIONS NOT INCLUDED YET
- Direct Samsung Calendar read/write (current calendar flow uses in-app events and .ics import/export).
- Built-in connected AI (the AI Professor prepares a prompt for ChatGPT).
- Reliable background alarms/notifications while the browser is closed.
- Account login and cross-device sync.

The service worker caches the app shell after the first successful HTTPS visit; external fonts and remote background images may still need internet access.
