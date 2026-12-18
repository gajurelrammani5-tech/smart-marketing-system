SMART MARKETING MANAGEMENT - STARTER PWA

Files:
- index.html: app interface and local data management
- manifest.webmanifest: install metadata
- sw.js: offline cache service worker

IMPORTANT:
This is an installable PWA starter, not an APK. Chrome's Install app / Add to Home screen requires the files to be hosted on an HTTPS website. Opening index.html directly from a downloaded ZIP may let you use the app, but service-worker offline installation is not enabled for file:// URLs.

Data is stored locally in the browser on this device. It does not yet include secure admin authentication, multi-device cloud sync, Google Drive integration, or server backup. Do not store sensitive personal information in this prototype.

To install after hosting on HTTPS:
1. Open the website URL in Chrome on Android 12+.
2. Tap Chrome menu (three dots).
3. Choose Install app (or Add to Home screen).
4. Launch it from the home screen.
