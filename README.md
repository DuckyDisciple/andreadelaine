# andreadelaine.com

Personal site for **Andrea Delaine**, built with [Astro](https://astro.build/) and deployed to **GitHub Pages** at [https://andreadelaine.com](https://andreadelaine.com).

## Local development

```bash
npm install
npm run dev
```

Optional: copy `.env.example` to `.env` and set `PUBLIC_RECAPTCHA_SITE_KEY` (the build also falls back to a committed default for convenience).

```bash
npm run build
npm run preview
```

## GitHub Pages deployment

This repo uses **GitHub Actions** (`.github/workflows/deploy.yml`) to run `npm ci` and `npm run build`, then publishes the `dist` folder with `actions/deploy-pages`.

1. In the repository **Settings → Pages**, set **Source** to **GitHub Actions** (not “Deploy from a branch”).
2. On each push to `main`, the workflow builds and deploys.
3. **Optional:** In **Settings → Secrets and variables → Actions → Variables**, add `PUBLIC_RECAPTCHA_SITE_KEY` so CI uses your key without relying on the in-repo fallback.

Build-time environment variables:

| Variable | Purpose |
|----------|---------|
| `ASTRO_SITE` | Canonical site origin (default in workflow: `https://andreadelaine.com`) |
| `ASTRO_BASE` | Path prefix if hosted in a subpath (use `/` for apex custom domain) |
| `PUBLIC_RECAPTCHA_SITE_KEY` | reCAPTCHA v3 **site** key (public) |

The reCAPTCHA **secret** key must be configured only in **Formspree** for each form, not in this repository.

## Custom domain & DNS

`public/CNAME` contains `drewsartorius.com`. In your DNS provider:
`public/CNAME` contains `andreadelaine.com`. In your DNS provider:

- **Apex (root):** A records to GitHub Pages: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- **www:** CNAME to `<your-username>.github.io`

Then in the repo **Settings → Pages**, set the custom domain and wait for the DNS check. Enforce HTTPS once it is available.

Official reference: [Managing a custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## Forms & reCAPTCHA

- Main contact form posts to Formspree endpoint `xyklarlq`.
- reCAPTCHA v3: load the site key on the client, execute on submit, and send `g-recaptcha-response` with the POST (handled in `FormspreeForm.astro`). Formspree validates using the **secret** you saved in their dashboard. See [Formspree: Using reCAPTCHA v3](https://help.formspree.io/hc/en-us/articles/4411635023507-Using-reCAPTCHA-v3).

## Media placeholders

Replace gradient placeholders with real assets when ready:

- Hero: ~**2400×1350** (or 1920×1080) WebP
- Section: ~**1600×1000** WebP
- Optional muted hero video: **1920×1080**, short loop, compressed MP4/WebM
