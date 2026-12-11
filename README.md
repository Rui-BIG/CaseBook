# Casebook: logic mysteries you can play offline

Murdoku-style puzzles across 18 worlds. Once installed on your phone, the game runs with no internet and no sign-in, so it works on a plane.

## 1. Put it on GitHub Pages (once, about 5 minutes)

1. Sign in at github.com and create a **new repository** (for example `casebook`). Make it **Public**, because free GitHub accounts only publish Pages from public repositories.
2. In the new repository, click **Add file → Upload files** and drag in **all six files** from this folder:
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
   (this README is optional). Click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, then **Save**.
4. Wait a minute or two. Your game is at `https://YOUR-USERNAME.github.io/casebook/`.

## 2. Install it on your phone (while you still have internet)

Open the address above on your phone **once while online** and let it load fully. Then:

- **iPhone (Safari):** tap **Share → Add to Home Screen**.
- **Android (Chrome):** tap **⋮ → Install app** (or **Add to Home screen**).

Open it from the new home-screen icon once, still online. That's it: from now on it opens and makes new cases with no connection.

**Before a flight:** open the app once while you still have Wi-Fi, to be safe.

## Good to know

- Progress, solved cases and best times are saved on that phone only. On iPhone, the home-screen app keeps its own progress, separate from Safari.
- Offline, the game uses your phone's own font instead of the game's font. Everything else is the same.
- **Updating the game later:** upload the new `index.html`, and in `sw.js` change `casebook-v1` to `casebook-v2` (and so on). Phones pick up the update the next time the app is opened online, and use it from the launch after that.
