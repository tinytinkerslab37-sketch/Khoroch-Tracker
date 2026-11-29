# SpendWise PWA

A local-first personal expense tracker PWA. No accounts, server, cloud database, analytics SDK, or financial API.

## Files
- `index.html` — interface
- `app.js` — IndexedDB data model and app behavior
- `manifest.json` — PWA metadata
- `sw.js` — offline application-shell cache
- `icons/` — install icons

## Publish free with GitHub Pages (phone-only)
1. Create/sign in to GitHub at https://github.com.
2. Tap + → New repository. Name it `spendwise`, set it **Public**, and create it.
3. In the repository, choose Add file → Upload files.
4. Upload the contents of this ZIP (not the ZIP itself): `index.html`, `app.js`, `manifest.json`, `sw.js`, and the `icons` folder with both PNG files.
5. Commit the files to the `main` branch.
6. Open repository Settings → Pages.
7. Under Build and deployment, choose **Deploy from a branch**; select `main` and `/(root)`, then Save.
8. Wait for GitHub Pages to publish. The URL will be `https://YOUR-USERNAME.github.io/spendwise/`.
9. Open that URL in Safari on iPhone, tap Share → Add to Home Screen → Add.
10. On Android, open the URL in Chrome → menu ⋮ → Install app / Add to Home screen.

GitHub Pages supports HTTPS. A PWA needs HTTPS and a manifest to install reliably.

## Important data notes
- Financial records are stored in IndexedDB in the browser's local site storage.
- Data is local to that browser/device and is not synchronized to another device.
- Browser cleanup, uninstalling, device loss, or storage eviction can remove data. Export JSON backups regularly and store them securely.
- The JSON backup is not encrypted. Do not share it or store it in a public repository.
- The app groups totals by currency. It does not fetch live exchange rates or combine currencies into a misleading single total.
- This starter is a functional first version, not a security-audited financial product. Test thoroughly before relying on it for important records.
