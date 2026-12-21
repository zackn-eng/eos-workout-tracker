# EOS Workout Tracker (PWA)

Installable offline 12-week beginner workout tracker. All CSS and JS are inline and cached locally by `sw.js`, with zero external network requests.

## Files
- `index.html` — the tracker app (localStorage key `eos-tracker-v1`, JSON export/import format `{start, logs}`).
- `manifest.webmanifest` — web app manifest (relative `./` paths work at a domain root or a subpath like GitHub Pages).
- `sw.js` — offline service worker (caches all app files on install and refreshes in the background when online).
- `icons/` — app icons (`192×192`, `512×512`, maskable `512×512`, iOS `180×180` Apple touch icon, and SVG favicon).

## Deploying so your phone can install it
Service workers and Home Screen installs require **HTTPS** (opening a local `file://` copy will not install).

1. **GitHub Pages (free):** push this folder to a GitHub repo, then go to **Settings → Pages → Build and deployment → Deploy from a branch** (`main` / root).
2. **Netlify Drop / Cloudflare Pages (free):** upload this folder directly to get an `https://` URL.

## Installing on your phone
- **iPhone (Safari):** open the `https://` URL → tap **Share** → **Add to Home Screen**.
- **Android (Chrome):** open the `https://` URL → tap the **Install** button in the header (or menu **⋮ → Add to Home screen / Install app**).

Once opened online once, it launches and logs workouts completely offline.

> **Moving existing logs:** browser storage is separate per website URL. Use **Export** in any previous copy, then **Import** after installing from the new URL.
