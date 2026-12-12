# SmokeIt website

Marketing site for **SmokeIt**, the quit-smoking Android app with Tig the tiger.
Live at https://edwardsundarsingh12-maker.github.io/SmokeItWeb/

Static HTML/CSS/JS, no build step: `index.html`, `whats-new.html`, `privacy.html`, `terms.html`,
shared `styles.css` (palette tokens in `:root`: tiger orange `#ffb68c` + teal `#7dd8c8`) and `app.js`.

## Preview

    python -m http.server 8080

## Updating

- New release: copy an `<article class="release">` block to the top of the timeline in `whats-new.html`.
- Screenshots: replace `assets/app-1.jpg` / `assets/app-2.jpg` (591x1280 phone screenshots).
- Tig level art: `assets/tig-1..7.webp`, first frame of the app's idle animations.

## Deploy

GitHub Pages from the `main` branch root. Push to `main` and Pages republishes.
