# zanzonez-claude

Source for the Zanzonez review site (Claude build line), deployed to the Cloudflare Worker `zanzonez-claude`.

- `public/` is everything the site serves. Nothing outside it is published.
- `wrangler.jsonc` tells Cloudflare to serve `public/` as static assets. There is no Worker script.
- Each push to `main` builds and deploys through Cloudflare Workers Builds (deploy command `npx wrangler deploy`).

Current version: **V17 (2026-12-05)**. Contact address: contacto@zanzonez.com (Cloudflare Email Routing), visible in the page source as `<meta name="zanzonez-build">`.

Rollback: Cloudflare → Workers & Pages → `zanzonez-claude` → Deployments → choose the previous version → Rollback. Do not change DNS or zanzonez.com from here.
