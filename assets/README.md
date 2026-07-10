# Site assets

Files here are referenced by relative paths from `../index.html` and `../privacy/index.html`:

- **logo_192.png / logo_512.png** — the real app icon (from `assets/icon/app_icon_square.png`), used for the header/footer logo, the favicon (`link rel="icon"`), the apple-touch-icon, and the Open Graph / Twitter `og:image`.
- **screenshot1.png** — hero phone-mockup screenshot (copied from `docs/store_assets/ios/01_home.png`, 1290×2796). If it is ever removed, the hero falls back to a styled gradient placeholder automatically.

After deploying to GitHub Pages, update the `og:image` / `og:url` meta tags in `index.html` to the **absolute** `https://…` URL of your site so link previews render correctly (crawlers require absolute image URLs).
