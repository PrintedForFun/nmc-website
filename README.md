# NeoMod Classic website

Static teaser page for the NMC34, hosted on GitHub Pages at https://neomod-classic.com. No build step and no external requests (fonts, scripts, trackers).

| File | Purpose |
| --- | --- |
| `index.html` | Teaser page |
| `impressum.html`, `privacy.html` | Legal notice (§ 5 DDG) and privacy policy (GDPR) |
| `404.html` | Not-found page |
| `assets/styles.css` | All styles |
| `assets/nmc34-veiled.webp` | Hero image (1600 px), plus 1000 px and 2560 px copies for small and large screens |
| `assets/og-image.jpg` | 1200×630 preview image for shared links |
| `assets/fonts/` | Marcellus, used for all text, with its licence (OFL) |

`_originals/` holds the source images, including the unveiled car, and is git-ignored.

Preview locally: `python3 -m http.server 8000`, then open http://localhost:8000.

## Deploy

1. Push to `main` on GitHub.
2. Repo → **Settings → Pages** → Source: *Deploy from a branch*, `main` / `/ (root)`.
3. In Cloudflare DNS, add `A` records for `neomod-classic.com` to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`, `AAAA` records to `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153` and `2606:50c0:8003::153`, and a `CNAME` record `www` → `printedforfun.github.io`. Keep them **DNS only** until GitHub has issued the certificate, then turn on **Enforce HTTPS**.
4. In Cloudflare, turn on **Email Routing** and forward `contact@neomod-classic.com` to a mailbox. Without it, registrations bounce.
5. Redirect `neomod-classic.de` to the main domain. GitHub Pages accepts only one custom domain, so this happens in Cloudflare:
   1. Add `neomod-classic.de` as a site in Cloudflare and replace the netcup nameservers with the two Cloudflare shows.
   2. Add proxied (orange cloud) `A` records for `@` and `www` pointing to `192.0.2.1`, a placeholder that is never contacted.
   3. Under **Rules → Redirect Rules**, redirect all requests to `concat("https://neomod-classic.com", http.request.uri.path)` with status 301, keeping the query string.

   If the redirect is set up at netcup instead, name netcup in section 4 of `privacy.html`.
