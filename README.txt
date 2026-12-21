NIKAH CERTIFICATE MAKER — FIRST COMPLETE OFFLINE-READY BUILD

Files:
- index.html: app
- manifest.webmanifest: install metadata
- sw.js: offline cache (works when hosted over HTTPS, e.g. GitHub Pages)

Use:
1. For local testing, open index.html in a modern browser. Some browsers may show file source instead of rendering; use Chrome > Downloads > Open with Chrome.
2. For PWA/offline installation, publish all three files at the root of a GitHub Pages site and open the HTTPS URL once.
3. Set Mosque Name and Address in Mosque Settings.
4. Fill a certificate and Save Record. Records and uploaded signature/thumb images are stored in this browser on this device using IndexedDB.
5. Use Backup regularly. Backup JSON includes records and images; keep it in a safe place.
6. PDF: choose Color or Black & White, then PDF/Print and select Save as PDF in the print dialog. Choose A4, portrait, and enable background graphics for the color version.
7. PNG: use PNG Image. ForeignObject support varies by browser; if it fails, use PDF/Print.

Important:
- No central server/database is used. Each device has its own separate records.
- Clearing browser data, uninstalling the browser, or device failure can remove local records. Keep backups.
- This is a customizable certificate layout prototype, not a legally validated government form. Have all Urdu wording, required legal fields, and local registration requirements checked before official use.
- The supplied green sample's full exact content and Nastaliq calligraphy require final human proofreading/typesetting. The app provides editable fields and a similar green layout, not a pixel-perfect scan reproduction.
