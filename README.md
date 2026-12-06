# binaademocracy-website

Website of Binaa for Democracy and Development (BDDO) — https://binaademocracy.org

## Files
- `index.html` — the whole site (Arabic/English), including the activities data (`const ACTS=`).
- `logo.png`, `mark.png` — logo files.
- `img/` — activity photos.
- `.cpanel.yml` — tells cPanel which files to copy into `public_html` on **Deploy**.

## Updating the live site
1. Commit changes to `main`.
2. In cPanel → **Git Version Control** → this repository → **Pull or Deploy** → **Update from Remote**, then **Deploy HEAD Commit**.
