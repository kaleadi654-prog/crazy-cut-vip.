CRAZY CUT VIP PWA package

Files:
- index.html: your original tracker with PWA metadata and service-worker registration
- manifest.webmanifest: app name, icon, display and launch settings
- sw.js: basic offline cache
- icons/: app icons

Phone-only publishing route:
1. Upload all files/folders to a public GitHub repository.
2. Enable GitHub Pages for the repository.
3. Open the HTTPS Pages URL and test the app.
4. Submit that URL to PWABuilder to generate an Android package.
5. Follow PWABuilder's Digital Asset Links instructions and upload the AAB to Play Console.

Important:
- The app currently stores customer records in browser localStorage on that device/browser. It does not sync or back up records to the cloud.
- Keep the PWABuilder signing key and passwords secure; you'll need them for future updates.
