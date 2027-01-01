SUBSPACE PWA - iPhone + Laptop
================================

IMPORTANT: Do not open index.html from iPhone Files. Host these files on HTTPS.

Deploy using GitHub Pages:
1. Create a PUBLIC GitHub repository named subspace-app (do not upload personal subscription backups).
2. Upload the contents of this folder (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png).
3. In repository Settings > Pages, select Deploy from a branch, main, /(root), Save.
4. Open the HTTPS GitHub Pages URL shown in Settings > Pages in iPhone Safari.
5. In Safari tap Share > Add to Home Screen > Open as Web App > Add.
6. Use the same HTTPS URL on laptop.

Add/Edit/Delete should now work in Safari, rather than the Files preview.
This version stores subscriptions locally on EACH device. It DOES NOT automatically sync data.
Use Export JSON on one device and Import JSON on another to transfer data.
Imported JSON replaces the list. Avoid storing personal backup data in public repositories.
After installing, the service worker can cache the app for offline use.
