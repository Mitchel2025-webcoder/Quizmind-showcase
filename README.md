# QuizMind (Progressive Web App)

Created by Mitchel Chris, 2026.

## Files

```
index.html          the page
style.css           all styles
app.js              all quiz logic, phone menu, install and offline code
sw.js               service worker (offline play and updates)
manifest.json       app name, icons, colours, home-screen shortcuts
favicon.ico         browser tab icon
icons/              app icons (favicon, Apple touch icon, Android and maskable icons)
fonts/              Inter and Plus Jakarta Sans, stored for offline use
screenshots/        shown in the install window on Android and desktop
```

Keep this folder structure exactly as it is when you upload it.

## Put it online (HTTPS is required to install)

GitHub Pages:
1. Create a new public repository and upload everything in this folder (not the folder itself).
2. Go to Settings > Pages, set Source to "Deploy from a branch", choose `main` and `/ (root)`, then Save.
3. After about a minute, open `https://YOUR-USERNAME.github.io/REPO-NAME/`.

Netlify: go to app.netlify.com/drop and drag this folder onto the page.

## Install it

- Android (Chrome): open the site, tap Install on the card or in the menu.
- iPhone/iPad (Safari): tap Share, then Add to Home Screen.
- Desktop (Chrome/Edge): click the install icon in the address bar or the download button in the top bar.

## Updating the app later

- Edits to index.html, style.css, app.js or manifest.json show up on the next visit while online.
- If you add, rename or remove a file, add it to the lists in sw.js and change `VERSION` in sw.js
  and `APP_VERSION` in app.js (for example to "2.1.1"). Users then see "A new version of QuizMind is ready".

## Testing on your computer

Opening index.html directly works for playing, but installing and offline mode need a server.
From this folder run `python -m http.server 8000` and open http://localhost:8000
