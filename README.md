# LIFE OPS v32 — Android install (GitHub Pages PWA)

Files in this repo (upload ALL of them to the repo root):

| File | Purpose |
|---|---|
| `index.html` | The entire app (self-contained: fonts, styles, logic embedded) |
| `manifest.webmanifest` | PWA identity (name, icon, standalone display) |
| `sw.js` | Service worker: caches the app for offline use |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Home-screen / splash icons |

## Upload to GitHub (web UI, no git needed)
1. github.com → **New repository** → name e.g. `life-ops` → visibility **Public** (required for free GitHub Pages) → Create.
2. On the empty repo page: *uploading an existing file* link (or **Adding files → Upload files**).
3. Drag **all files from this folder** into the uploader → **Commit changes**.
4. Repo **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
5. Wait ~1 minute; site goes live at `https://<your-username>.github.io/<repo-name>/`.

## Install on the Android phone
1. Open the Pages URL in **Chrome** on the phone.
2. Chrome menu (⋮) → **Install app** (or **Add to home screen**). Accept the prompt.
3. Launch from the home-screen icon: standalone window, no browser chrome.
4. First open must be online (service worker caches the app). After that it works offline.
5. Haptics: vibration requires HTTPS (satisfied here) + system vibration enabled + a direct tap (the app taps from click handlers). Test: Themes page → TEST HAPTICS.

## Moving your data between installs
Storage is per-origin, so a new URL = fresh app. Old device/install: **MENU → Export JSON** → transfer the file → new install: **MENU → Merge Import JSON**. (Art photos live in IndexedDB and are not in the JSON.)

## Updating later
Replace `index.html` in the repo (file → upload new version, or edit in browser). The service worker is network-first, so phones pick up the new build on the next online open.

## Privacy note
Only this code is published. Personal cards, logs, dossiers, and photos stay in the browser's storage on your devices and are never uploaded. Seed defaults in this code have been scrubbed of names/identifiers.