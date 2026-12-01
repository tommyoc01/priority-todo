# Priority To-Do

To-do list sorted by urgent / important, with automatic due dates. It's a static site with no build step and no server code.
Your tasks are **not** stored on the website: they stay in your browser and in the backup file you choose in the app.

```
index.html             the whole app (HTML, CSS, JS)
manifest.webmanifest   lets browsers install it as an app
sw.js                  offline cache
icons/                 app icons
```

## Run locally

```bash
python3 -m http.server 8918 --directory ~/TodoApp
```

Then open http://localhost:8918.

## Install it as an app
- **Chrome / Edge:** open the site, then click the install icon in the address bar (or ⋮ → Cast, save, and share → Install page as app).
  Use Chrome or Edge: automatic backup to a file only works there.

## Updating
Edit `index.html`, commit and push. The installed app picks up the new version the next time it opens while online.
