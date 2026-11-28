17 ♡ — Android install package

This package keeps the existing dashboard design. PWA support has been added so Chrome can offer installation when the site is hosted over HTTPS.

Files:
- index.html — the dashboard
- manifest.json — app name, display mode and icons
- sw.js — offline caching
- icon-192.png and icon-512.png — app icons

Privacy:
The dashboard's tracker/journal data is stored in the visitor's browser local storage. Do not upload personal JSON backup/export files. The website source itself will be public if you publish it using GitHub Pages on a free personal GitHub account.

GitHub Pages setup:
1. Create a new repository on GitHub. For GitHub Pages on a free personal account, make it Public.
2. Upload all five files from this folder to the repository's top level (root).
3. Open the repository's Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
5. Wait for the published URL to appear on the Pages settings screen.
6. Open that URL in Chrome on Android, tap ⋮, then Install app (or Add to Home screen).

Do not upload private diary exports or personal backup files.
