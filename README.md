# MarginShift website

One-page website for MarginShift (Kenya): a single `index.html` with no build step.

## Before launch

Replace these placeholders in `index.html`:

- Partner names, bios and photos (About section)
- WhatsApp number and hello@ email (Contact section)
- Contact form handling: connect a form service (for example Formspree) or change the button to open WhatsApp

## Publish on GitHub Pages

1. Push this folder to the `main` branch of the `marginshift-website` repository.
2. In the repository: Settings > Pages > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`.
3. Custom domain: enter `marginshift.co.ke` and tick "Enforce HTTPS" once the certificate is ready.
4. At your domain registrar, add DNS records:
   - `A` records for `@` pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` record for `www` pointing to `<github-username>.github.io`
