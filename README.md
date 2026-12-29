# animaignea.com

Anima Ignea Ltd website. Plain static HTML and CSS for GitHub Pages: no build
step, no JavaScript, no cookies, no analytics, no external requests.

**Status:** live at https://www.animaignea.com, served by GitHub Pages from
`main` (root). The custom domain is set in the repository's Pages settings and
HTTPS is enforced. DNS is managed at IONOS: four `A` records for the apex
(185.199.108.153 to 185.199.111.153), `CNAME www` to `drexcoding.github.io`, and
the GitHub domain-verification TXT record. The mail records (MX, SPF, DKIM,
DMARC) must not be touched while email is still hosted at IONOS.

## Structure

The URLs match the old IONOS site, so existing links keep working:

| URL | File |
|---|---|
| `/` | `index.html` |
| `/about/` | `about/index.html` |
| `/dog-go/` | `dog-go/index.html` |
| `/contact/` | `contact/index.html` |
| `/legal-notice/` | `legal-notice/index.html` |
| `/privacy-policy/` | `privacy-policy/index.html` |
| `/cookie-policy/` | `cookie-policy/index.html` |
| `/terms-of-use/` | `terms-of-use/index.html` |
| any other URL | `404.html` (GitHub Pages serves it automatically) |

- `assets/css/site.css`: the one shared stylesheet.
- `assets/fonts/`: Syne and Figtree, self-hosted (SIL Open Font License, see the `*-OFL.txt` files).
- `assets/img/`: the new Anima Ignea logo (flame in a circle, horizontal and vertical versions) and the Open Graph image.
- `favicon.svg`, `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `robots.txt`, `sitemap.xml`.
- `docs/original-content/`: a copy of every page of the old site (text and simplified
  markup) plus an audit (`README.md`) listing the old images, colours and fonts.

The header and footer are repeated in every HTML file. If you change them, change
all nine files.

## Rules for the content

- The four legal pages are copied word for word from the old site. Only a lawyer
  should change their wording.
- No owner's personal name anywhere; the company is Anima Ignea Ltd.
- DogGo is "coming soon" to the App Store until it is actually published.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. (The local server shows its own 404 page;
GitHub Pages will use `404.html`.)
