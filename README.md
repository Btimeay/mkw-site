# Wansan shop site (formerly MKW)

Static files only: `index.html`, `img/`, `fonts/`. No build step, no server code, no tracking, no cookies.

Before going live:
- Change shop links in two places in `index.html`: the `LINKS` block near the top, and the matching button `href` (search for `data-link`).
- Fill in the contact email (search for `TODO MK: contact email`).
- Change the `og:image` meta to the full URL of `img/countdown-fullscreen.png` on your site (link previews need a full URL).

To try it locally: double-click `index.html`.

## GitHub Pages
1. Create a new public repository on GitHub (e.g. `mkw-site`).
2. Upload everything in this folder (`index.html`, `img/`, `fonts/`) to the root of the repository.
3. Go to Settings > Pages. Under "Build and deployment", pick "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute the site is at `https://<your-username>.github.io/mkw-site/`.

## Netlify Drop
1. Go to https://app.netlify.com/drop.
2. Drag this whole folder onto the page.
3. Netlify gives you a URL straight away. Sign in (free) to keep the site and give it a nicer name.

## Any web server
Copy the whole folder (keep `img/` and `fonts/` next to `index.html`) into the server's web root, e.g. `public_html/` or `/var/www/html/`. Nothing else to set up.
