# Audit of the original site (IONOS MyWebsite Now)

Captured on 2026-12-11 from https://www.animaignea.com (rendered in headless Chrome
and fetched with curl). The site runs on IONOS MyWebsite Now (WordPress with the
IONOS "go-x" builder). It is still live; nothing there was changed.

Files in this folder, one pair per page:

- `<page>.txt` is all the text shown on the page (header, main content, footer and
  the IONOS cookie banner), plus its `<title>` and meta description.
- `<page>.main.html` is the simplified markup of the page's `<main>` element
  (only `href` attributes kept), so headings, bold text and links can be compared.

## Pages (from `wp-sitemap-posts-page-1.xml`; there are no blog posts)

| Page | URL | `<title>` | Meta description |
|---|---|---|---|
| Home | `/` | Anima Ignea Ltd - Mobile App Development | Anima Ignea Ltd is a UK company that designs and develops mobile apps, starting with DogGo, an app for dog owners. |
| About | `/about/` | About Anima Ignea Ltd - Mobile App Company | Learn about Anima Ignea Ltd, a UK company focused on mobile app development and upcoming products like DogGo. |
| DogGo | `/dog-go/` | DogGo - Mobile App for Dog Owners | Explore Anima Ignea Ltd’s mobile app development services and upcoming pet care app DogGo. |
| Contact | `/contact/` | Contact Anima Ignea Ltd for Mobile App Inquiries | Reach out to Anima Ignea Ltd for mobile app inquiries and information about DogGo. |
| Legal Notice | `/legal-notice/` | Legal Notice | Legal notice and business registration details for Anima Ignea Ltd UK. |
| Privacy Policy | `/privacy-policy/` | Privacy Policy | Privacy policy and data protection practices of Anima Ignea Ltd. |
| Cookie Policy | `/cookie-policy/` | Cookie Policy - Anima Ignea Ltd | Privacy policy and data protection practices of Anima Ignea Ltd. (copied from the Privacy Policy by mistake) |
| Terms of Use | `/terms-of-use/` | Terms of Use - Anima Ignea Ltd | How Anima Ignea Ltd uses cookies and similar technologies on animaignea.com, and how to manage your choices. (this is the Cookie Policy's description, swapped by mistake) |

No page has Open Graph tags. WordPress also exposes `/feed/`, `/comments/feed/`,
`/wp-json/` (disabled), `/xmlrpc.php` and `/wp-sitemap.xml`; these are platform
URLs, not content.

## Navigation and footer

- Header: text wordmark "Anima Ignea Ltd" (links to `/`), then Home, About, DogGo, Contact.
- Footer: Legal Notice | Privacy Policy | Cookie Policy | Terms of Use, then
  "©Copyright. All rights reserved."
- There is no "Privacy Settings" link in the footer, although the Cookie Policy
  refers to one (it may be injected by the IONOS banner script).
- About page: three social icons linking to the generic home pages
  `https://www.facebook.com/`, `https://www.instagram.com/` and `https://www.x.com/`
  (no real accounts). Not carried over.

## Things on the old site that the new site does not have

- IONOS contact form (Name, Message, consent checkbox, Send) on Home, About and Contact.
- IONOS cookie consent banner ("This site uses third-party website tracking
  technologies…", Configure / Accept / Reject). Its "Configure" panel links to
  IONOS's and Google's privacy pages.
- IONOS SiteAnalytics.
- No Google Maps embed and no iframes were found on any page (the builder ships
  a `#maps` consent category, but no map is displayed).
- About page contact block shows empty "Telephone:", "E-mail:" and "Address:" labels.

## Brand

- Logo: line drawing of a figure pulling open their shirt to reveal flames, with
  the wordmark "ANIMA-IGNEA" (`5361f063…/image.jpg`, 2000×2000 JPG on white).
  Shown on the Home page only; the header uses a plain text wordmark.
- Favicon: the generic IONOS default icon (grey waves), not a brand asset.
- Fonts: Syne (headings, weight 500) and Figtree (body, weight 300/400), both
  SIL Open Font License, served by the builder.
- Colours (computed from the page):
  - mint `#6FC49A` (header bar, buttons, logo shadow)
  - teal green `#319579`
  - navy `#1B365D`
  - blush `#FFB0B0`
  - soft green `#AAD3AB`
  - off-white `#FAFAFA` background, near-black `#121212` dark sections,
    text `#000000` / `#373737`

## Images used on the old site

All are hosted on IONOS under `/wp-content/uploads/go-x/u/<id>/image.jpg`.
Licence is unknown for everything except the logo, so only the logo was reused.

| Id (start) | Where | What it shows | Reused? |
|---|---|---|---|
| `5361f063` | Home, "Who We Are" | Anima Ignea logo (figure with flames + ANIMA-IGNEA) | Yes, as the brand logo (recoloured navy, transparent background) |
| `f056d3ad` | Home, "DogGo" | Black dachshund head in a green circle on cream | No: licence/ownership not confirmed. The new DogGo page uses the paw mark from the appdoggo.com redesign |
| `47af186c` | Home hero | Stock photo: person holding phone with floating app icons | No (stock) |
| `2c7a16ce` | Home and About | Stock photo: hands sketching app wireframes on paper | No (stock) |
| `21ad7bf5` | Home | Stock photo: corgi and terrier running on a path | No (stock) |
| `8cc2f877` | About hero | Stock render: white abstract curved architecture | No (stock) |
| `0741a525` | About | Stock photo: minimal grey living room | No (stock) |
| `8f0780a7` | DogGo | Stock photo: vet holding a Pomeranian | No (stock) |
| `552b5d87` | Contact | Stock photo: small white dog running on grass | No (stock) |
| `ebfb090f` | All four legal pages (header image) | Stock photo: West Highland terrier in a forest | No (stock) |
