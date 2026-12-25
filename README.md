# WanderLog PWA Package (v5.7.2)

This package wraps `WanderLog-Motion-First-Travel-Explorer-v5_7_2.html` into an installable Progressive Web App (PWA).

## Contents
- `index.html` — Main WanderLog application wired to the external manifest, icons, and service worker
- `manifest.json` — Web app manifest (`standalone` mode, theme colors, 192×192 & 512×512 icons)
- `sw.js` — Service worker for offline app-shell caching
- `icon-192.png` / `icon-512.png` — Home-screen app icons

## Deploy to GitHub Pages
1. Upload all files in this folder to the root of a GitHub repository (or a subfolder).
2. In **Settings → Pages**, set the source to deploy from your branch root.
3. Open the published HTTPS URL in Chrome on Android, tap the menu (`⋮`), and select **Install app** or **Add to Home screen**.
