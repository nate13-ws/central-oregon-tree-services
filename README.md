# Central Oregon Tree Services

Lead generation website for tree services across Central Oregon (Bend, Redmond, Sisters, Sunriver, Tumalo, La Pine). Connects homeowners with licensed, insured local arborists.

**Live site:** https://centraloregontreeservices.net

## Stack

- Pure HTML / CSS / vanilla JS — no build step, no frameworks
- Hosted on GitHub Pages with custom domain via Namecheap
- Form submissions via Formspree (or similar endpoint)

## Design System

| Token | Value | Usage |
|-------|-------|-------|
| Primary | `#1F3D2C` (forest green) | Headings, links, CTAs |
| Background | `#FAF7F2` (warm cream) | Page background |
| Accent | `#C44510` (ember orange) | Buttons, highlights |
| Dark | `#1F2A1F` | Hero, footer backgrounds |
| Heading font | Roboto Slab | H1–H4 |
| Body font | Source Sans 3 | Paragraphs, UI |

Mobile-first responsive. "Honest local trade business" aesthetic.

## Directory Structure

```
/                        Homepage
/css/styles.css          Shared stylesheet
/templates/              Page templates
/tree-removal/           Service page
/tree-trimming-pruning/  Service page
/stump-grinding/         Service page
/fire-mitigation/        Service page
/defensible-space/       Service page
/emergency-tree-service/ Service page
/hazard-tree-assessment/ Service page
/locations/bend/         Location page
/locations/redmond/      Location page
/locations/sisters/      Location page
/locations/sunriver/     Location page
/locations/tumalo/       Location page
/locations/la-pine/      Location page
/about/                  About page
/contact/                Contact page
/privacy-policy/         Privacy policy
/terms-of-service/       Terms of service
```

## Deploy

1. Push to `main` branch on GitHub
2. GitHub Pages serves from root of `main`
3. CNAME file handles custom domain routing
4. DNS A records point to GitHub Pages IPs:
   - 185.199.108.153
   - 185.199.109.153
   - 185.199.110.153
   - 185.199.111.153
5. CNAME record: `www` → `<username>.github.io`

## Local Development

Open `index.html` in a browser. No build step required.

For live reload during development, use any static file server:
```bash
npx serve .
# or
python -m http.server 8000
```
