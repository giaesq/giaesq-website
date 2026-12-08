# Law Office of Gia Karpouzis — giaesq.com

Static export of the firm's website, ready to push as-is to GitHub Pages.

## Deploy

1. Push the contents of this folder (including the hidden `.nojekyll` file) to the root of the GitHub Pages repository.
2. In the repo: Settings → Pages → serve from the default branch, root folder. The `CNAME` file in this folder sets the custom domain to `giaesq.com`.
3. At GoDaddy, point the domain's DNS at GitHub Pages (apex `A`/`AAAA` records, or the setup GitHub shows under Settings → Pages). Leave every Google Workspace `MX` record — and the SPF/DMARC TXT records — exactly as they are; this change affects web hosting only, not email.
4. After DNS propagates, enable "Enforce HTTPS" in Settings → Pages.

## Structure

- `index.html` — the whole site (home, About, Privacy, Terms, thank-you, and 404 views switch inside it via `?page=`)
- `404.html` — same page; served by GitHub Pages for unknown addresses and shows the site's 404 view
- `assets/` — hero photo, OG image, favicons, web manifest, plus `robots.txt` / `sitemap.xml` copies
- `robots.txt`, `sitemap.xml` — root-level copies (crawlers only read them at the domain root)
- `favicon.ico` — root favicon fallback (the page also declares PNG favicons in `assets/`)
- `CNAME` — custom domain: giaesq.com
- `.nojekyll` — serves the files exactly as-is

All canonical and Open Graph URLs are `https://giaesq.com`.
