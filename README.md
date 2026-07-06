# Daily Habits Tracker — Install Guide

This is a small installable app (a "PWA") that tracks your Fajr wake-up and exercise streaks. It works offline and saves your data on your own device.

**Important:** browsers only allow "installing" an app when it's served over `https://` (or `localhost`) — not when you just double-click the HTML file. So you need to put these files somewhere they're served from a URL. The easiest free option is GitHub Pages. Takes about 5 minutes, one time only.

## Fastest option: GitHub Pages (free, permanent link)

1. Go to github.com and create a free account if you don't have one.
2. Create a new repository (e.g. named `habits`), set it to **Public**.
3. Upload all the files in this folder (`index.html`, `manifest.json`, `service-worker.js`, and the `icons` folder) — use "Add file → Upload files" on the repo page.
4. Go to the repo's **Settings → Pages**, and under "Branch" select `main` and save.
5. GitHub gives you a link like `https://yourusername.github.io/habits/` — open that link.

## Installing it once it's hosted

**On your phone (Android, Chrome):**
Open the link → tap the **⋮** menu → **Add to Home screen** / **Install app**.

**On iPhone (Safari):**
Open the link → tap the **Share** icon → **Add to Home Screen**.

**On PC/Mac (Chrome or Edge):**
Open the link → click the **install icon** (a small monitor with a down arrow) in the address bar → **Install**.

Once installed, it opens in its own window/icon like a normal app, works offline, and keeps your data saved locally.

## Testing it locally first (optional)

If you have Python installed on your PC, you can preview it before hosting:

```
cd path/to/this/folder
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser. The install button will work here too, since `localhost` counts as secure. This won't work on your phone unless it's on the same network — for phone access, use GitHub Pages instead.

## A note on your data

Your habit history is saved in the browser's local storage on each device. It does **not** sync between your phone and PC automatically — they'll keep separate logs unless you manually export/import (not built in yet, but ask if you'd like that added).
