# Ammo Power Tool — Website

Single-file website for Ammo Power Tool (2088 No 5 Rd, Richmond, BC · 604-270-2666).
Layout modeled on milwaukeetool.ca in a white/red brand system. Zero build step,
zero external images (all artwork is embedded SVG), zero dependencies beyond Google Fonts.

## Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "Ammo Power Tool website"
git branch -M main
git remote add origin git@github.com:arjuncad02/ammo-power-tool.git
git push -u origin main
```

Then: repo **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
Live at `https://arjuncad02.github.io/ammo-power-tool/` in ~1 minute.

## Custom domain later

Add a `CNAME` file containing the domain (e.g. `ammopowertool.ca`), point the domain's
DNS `A` records to GitHub Pages IPs (185.199.108–111.153), enable HTTPS in Pages settings.
Update the URLs in `robots.txt` and `sitemap.xml` to match.

## Wiring the contact form (Web3Forms)

In `index.html`, inside the `contactForm` submit handler, replace the success-only logic
with a fetch to `https://api.web3forms.com/submit` using your access key — same pattern
as the other Vector Studio builds.

## Pages

Hash-routed in one file: `#/` home · `#/shop` · `#/brands` · `#/services` · `#/about` · `#/contact`
