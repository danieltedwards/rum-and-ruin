# Rum & Ruin

A pirate idle game for the browser. Claim islands across a sea of fifty, row their goods home to Port Ruin, build up the harbour, trade with merchant ships or plunder them, and stay one step ahead of the navy.

**Play:** https://danieltedwards.github.io/rum-and-ruin/

## Install it like an app

- **iPhone / iPad:** open the link in Safari, tap **Share**, then **Add to Home Screen**.
- **Android:** open the link in Chrome and tap **Install** on the map, or **⋮ → Install app**.
- **Desktop Chrome / Edge:** click the install icon in the address bar.

Once installed it opens full screen and works offline. Progress is saved on the device.

## Files

| File | What it is |
|---|---|
| `game.html` | The game source. Edit this one. |
| `build_web.py` | Wraps `game.html` into `index.html` with the app manifest, icons and offline support. |
| `index.html` | The built page that GitHub Pages serves. |
| `manifest.webmanifest` | App name, colours and icons for home-screen installs. |
| `sw.js` | Service worker that caches the game for offline play. |
| `icons/` | Home-screen and browser icons. |

## Updating

1. Edit `game.html`.
2. Run `python3 build_web.py`.
3. Commit and push to `main`. GitHub Pages redeploys in a minute or two, and installed copies pick up the new version the next time they open online.

All art is drawn in code and all music and sound is synthesised in the browser; there are no external assets besides two Google Fonts.
