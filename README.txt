CLASS ATTENDANCE MANAGER PRO — PWA FILES

Files:
- index.html: app
- manifest.webmanifest: installable-app details
- sw.js: offline caching
- icon-192.png and icon-512.png: app icons

IMPORTANT:
A PWA must be served from HTTPS (or localhost) to install and use its service worker.
Do not open index.html directly from the phone's file manager and expect installation/offline caching to work.

FREE PUBLISHING OPTION — GITHUB PAGES:
1. Create/sign in to a GitHub account.
2. Create a new PUBLIC repository, e.g. attendance-manager.
3. Upload all five files from this folder to the repository root.
4. Open repository Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Choose branch main and folder /(root), then Save.
7. Wait for the published HTTPS address shown in Pages.
8. Open that address in Chrome on Android.
9. Tap Chrome menu (three dots) > Install app / Add to Home screen.

The app stores attendance in browser local storage on that device. Export JSON backups regularly.
The PWA cache makes the app shell available offline after it has loaded online once.
