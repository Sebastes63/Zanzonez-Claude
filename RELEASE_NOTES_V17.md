# Zanzonez V17 — release notes (Claude build line)

**Prepared:** December 5, 2026 · **Status:** deployed to preview at https://zanzonez-claude.zanzonez.workers.dev (Dec 5, 2026). Not on zanzonez.com, by Carlos's decision.
**Built from:** V16 (Claude). Nothing from the Chat V15.1 builds is included.

## Files
| File | SHA-256 |
|---|---|
| `Zanzonez_Cloudflare_Upload_V17.zip`: the site files only (1.8 MB) | `fec4004a58b7d50c1ffb655932e2668a94bc63f238d553c01b53aa84d9cf03e3` |
| `zanzonez-claude_repo_V17.zip`: GitHub-ready project (`public/`, `wrangler.jsonc`, README) | `fd2a134abf56fbd892acaf18dc8b7fbbc8fe994a7121e8ef9f5b518626a00c9d` |
| `Zanzonez_Responsive_Offline_V17.html`: single-file offline review copy (3.1 MB) | `80f6e4e70702f1a728151fa2a9da435354660df9eca00649b3c781d6454392b7` |

Page source marker: `<meta name="zanzonez-build" content="V17 2026-12-05">`.

## What changed from V16
- **Music as sample products:**
  - All three songs are labeled "Song sample" / "Canción de muestra": El Colimense; Tu Amor Nos Hizo Fuertes; Ramis Birthday Song · Hombre · Regional.
  - New "Request a song" / "Solicitar una canción" button opens the contact form with Waypoint Music already selected.
  - The section text, portfolio card and stats bar now describe the songs as samples, in EN and ES.
- **Contact:** the email draft is addressed to contacto@zanzonez.com (Carlos, Dec 5). The address appears in the contact hint and after copying, in EN and ES. Recommended later: an Email Routing alias such as contacto@zanzonez.com forwarding to Gmail, so the personal address is not published; that is a one-line change (`CONTACT_EMAIL`).
- **Name:** "Waypoint Mapping" confirmed as the division name throughout, per Carlos (Dec 5).
- **Worker project:** `wrangler.jsonc` serves `public/` as static assets under the Worker name `zanzonez-claude`. Checked with Wrangler 4.171 dry run: 33 files read, no bindings.

## Checks completed (headless Chrome, 1440 px and 390 px, EN and ES)
- Every V16 check still passes: 6-link menu with phone menu, book filter 8/4/4, music titles, no review wording, images, fonts, map demo, no sideways scroll, axe-core with no serious issues, no JavaScript errors.
- "Request a song" selects Waypoint Music in the contact form; the song labels and section text switch language.
- Offline file: all 26 embedded images and fonts load.

## Deployment record (Dec 5, 2026)
| Item | Value |
|---|---|
| Worker | `zanzonez-claude` (account "Default account", workers.dev subdomain `zanzonez`) |
| Preview address | https://zanzonez-claude.zanzonez.workers.dev, with search indexing off (`noindex`) |
| Source | GitHub `Sebastes63/Zanzonez-Claude`, branch `main`; site files in `public/` |
| Auto-deploy | Cloudflare Workers Builds: no build command; deploy command `npx wrangler deploy`; API token "zanzonez-chat build token" (shared with zanzonez-chat) |
| Active version | `7b4b4571` from commit `f5f2dc0`, index.html SHA-256 `44174bd8…71130dbe4` |
| Previous versions | `2b8057b5` (commit `2a95663`, V17 before the demo-label fix); `d495c7f8` (starter Worker) |
| Push-to-live time | about 1.5 minutes |
| Custom domain | none; zanzonez.com stays unattached until Carlos approves |
| Contact | `contacto@zanzonez.com` → contacto@zanzonez.com (Email Routing rule, Active) |

Live checks (Dec 5):
- All 27 served files match the repository by SHA-256. README, release notes, `wrangler.jsonc` and `_headers` return 404.
- Security headers and one-day asset caching are on.
- Map demo: real OpenStreetMap tiles (12/12 loaded), 4 landmark stops on land, flag 12 × 8 px, Leaflet served from the site.
- Phone (375 px): menu works, no sideways scroll, Request a song selects Waypoint Music, contact hint shows contacto@zanzonez.com, Spanish works.

Rollback: Workers & Pages → `zanzonez-claude` → Deployments → choose the earlier version → Rollback. Or revert the commit on GitHub, which redeploys automatically.

## Open items
- Repository is **public**; switch it to private in GitHub Settings → General → Danger Zone → Change visibility, if the source should stay private until launch.
- The preview address works for anyone with the link. Cloudflare Access can restrict it to approved emails if needed.
- The build token is shared with `zanzonez-chat`; deleting it stops both auto-deploys.
- Phase 2 material: earthquake map, Puerto Vallarta exports, book synopses, About text, Creative Studio samples, and a GetCitizenReady image without "Enterprise".

## Previous plan (kept for history)
## Waiting on Carlos
1. **GitHub:** create an empty private repository `zanzonez-claude` and give the Claude GitHub App access to it. Claude's GitHub link currently sees no repositories.
2. **Cloudflare:** sign in to the dashboard in the browser pane. The Cloudflare connector can only list Workers; it cannot create one or attach a domain.
3. **Addresses (approved Dec 5):** workers.dev subdomain `zanzonez` already exists (`zanzonez-chat.zanzonez.workers.dev` resolves), so the new Worker gets `zanzonez-claude.zanzonez.workers.dev`. Custom domain: zanzonez.com, which currently has no web record. www.zanzonez.com does not exist; add it only if Carlos asks.

## Deploy plan (approved by Carlos Dec 5: new Worker `zanzonez-claude`, auto-deploy from GitHub)
1. Create a private GitHub repo `zanzonez-claude` and push this project.
2. Cloudflare → Workers & Pages → Create → Import a repository → `zanzonez-claude`.
   - Worker name: `zanzonez-claude`.
   - Build command: none. Deploy command: `npx wrangler deploy`.
3. Verify the deployed address: V17 marker, menu, EN/ES, book filters, Tourist demo with the four landmark stops on land, both app pages, Request a song.
4. Worker → Settings → Domains & Routes → Add → Custom domain → `zanzonez.com`. Search indexing stays off (`noindex`).
5. Leave `zanzonez-chat` and the Email Routing records untouched.
