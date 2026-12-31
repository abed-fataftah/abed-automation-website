# Abed Automation: Business Website

**The site for [abedautomation.com](https://abedautomation.com/): a fast, accessible, privacy-first single-page site for my web development and AI automation business.**

[![Live site](https://img.shields.io/badge/Live-abedautomation.com-FF6B57?style=flat-square&logo=googlechrome&logoColor=white)](https://abedautomation.com/)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white)

![abedautomation.com homepage with the dotted portrait hero](docs/images/homepage.jpg)

## Highlights

| | |
|---|---|
| ⚡ **Lighthouse (mobile)** | 99 Performance · 100 Accessibility · 100 Best Practices · 100 SEO (measured Nov 2026) |
| 🎨 **Interactive hero** | A dotted portrait drawn on canvas whose eyes follow the pointer, a tap, or the focused button. It loads only after the page is idle, and never with reduced motion or on slow and data-saving connections |
| ♿ **Accessible by default** | Works with JavaScript off, full keyboard support with a skip link, 44px touch targets, checked at 320, 390, 768 and 1280px |
| 🔒 **Strict security headers** | Content Security Policy with no inline scripts, plus four more security headers |
| 🍪 **Privacy-first analytics** | Cookieless Umami, production builds only; no cookies or local storage at all |
| 🖼️ **Generated images** | Social card, favicons and icons rendered at build time with Satori and Sharp |
| 🤖 **Automated quality gates** | One `pnpm verify` runs type checks, ESLint (with jsx-a11y), Prettier, custom design, copy, SEO and bundle-size checks, and the build, on every pull request |
| 🛰️ **Daily live-site check** | A scheduled GitHub Action compares the live site with a fresh build and fails if the host injects any script, frame or cookie |

## Tech stack

- **Framework:** Astro (static output), TypeScript
- **Styling and motion:** Tailwind CSS 4, GSAP, canvas
- **Build-time images:** Satori, Sharp; sitemap via `@astrojs/sitemap`
- **Hosting:** Cloudflare Pages, with a preview deployment for every pull request
- **Quality:** ESLint (incl. jsx-a11y), Prettier, git hooks, custom check scripts in [`scripts/`](scripts)
- **Process:** 14 written specs in [`docs/specs`](docs/specs) covering every decision, from hosting to motion

---

## Developer guide

- Every line of copy and the booking URL live in `src/content/site.ts`.
- Architecture decisions: `docs/specs/0001-astro-static-site-netlify/`.
- Feature plan: `docs/scope/scope.md`.

## Setup

You need Node 24 (see `.nvmrc`) and pnpm 12 (pinned by `packageManager` in `package.json`, so Corepack picks the right version).

```bash
corepack enable
pnpm install
```

`pnpm install` also sets up a git hook that runs ESLint and Prettier on the files you commit.

## Local development

```bash
pnpm dev
```

The site runs at `localhost:4321` and reloads as you edit. Copy changes go in `src/content/site.ts`; the look is governed by `design.md` and the tokens in `src/styles/global.css`.

The Umami analytics script is left out of every build except the production deploy, so local visits are never counted.

## Commands

| Command | What it does |
|---|---|
| `pnpm install` | Install dependencies |
| `pnpm dev` | Start the local dev server at `localhost:4321` |
| `pnpm check` | Type check the project |
| `pnpm build` | Build the static site into `dist/` |
| `pnpm preview` | Serve the built site locally |
| `pnpm lint` | Run ESLint (warnings fail; `pnpm lint:fix` fixes what it can) |
| `pnpm format` | Format with Prettier (`pnpm format:check` only checks) |
| `pnpm verify` | The full gate CI runs: type check, lint, format, design and copy checks, build, bundle budget |

| `pnpm check:live` | Compare the live site's scripts and frames with a fresh build (needs the network; not part of `verify`) |

A change is ready when `pnpm verify` exits clean.

## How deploys work

The site moved from Netlify to Cloudflare Pages (spec 0013), because Netlify Free now adds a "Powered by Netlify" badge to every page and only a paid plan removes it. Since 2026-11-03 Cloudflare serves abedautomation.com (and the same build at `abedautomation.pages.dev`). Netlify was removed on 2026-11-04. No secrets are needed.

- A push to `main` deploys production.
- Every pull request gets a preview. Previews send `X-Robots-Tag: noindex` (Cloudflare adds it on its own), so search engines skip them.
- GitHub Actions runs `pnpm verify` on every pull request and on `main`.

The usual flow: work on a branch, open a pull request, check the preview, then merge. To roll back, open the project's **Deployments** list in Cloudflare and choose *Rollback to this deployment* on an earlier one.

Security headers, including the Content Security Policy, live in `public/_headers`, with the strict policy (no inline scripts). If you ever add a script, font, or image from another host, add that host to the policy there, or the browser will block it.

The Umami tag is only built into production: a Cloudflare build of `main` (`CF_PAGES=1` and `CF_PAGES_BRANCH=main`, both set by Cloudflare).

## Going live on Cloudflare Pages (one time setup)

These steps happen in your Cloudflare and Namecheap accounts, so only you can do them. Take them in order; each phase leaves a working live site.

### Before you start

1. **Check the terms.** Read Cloudflare's Self Serve Subscription Agreement and the Pages terms it links, and confirm a commercial business site may run on the Free plan. If it may not, stop here and run `/architect` again (the next option is Firebase Hosting).

   **Result (checked 2026-10-31): allowed.** No Cloudflare term limits the Free plan to personal or non commercial use, so this business site may run on it.
   - [Self Serve Subscription Agreement](https://www.cloudflare.com/terms/) (last updated 2025-09-12): nothing restricts Free to non commercial use. Section 2.6 (Free and Trial Services) only says Cloudflare carries no liability for harm from Free Services, and section 11 provides every service "as is" and "as available".
   - [Service Specific Terms, Developer Platform](https://www.cloudflare.com/service-specific-terms-developer-platform/) (last updated 2026-09-28), which covers Pages: it says the platform "can be used to host content" and does not address commercial websites. Cloudflare may temporarily limit storage or requests, may change `pages.dev` subdomain names (usually with a week's notice), and may remove illegal or harmful content.
   - [Pages limits](https://developers.cloudflare.com/pages/platform/limits/) (last updated 2026-09-05): on Free, 500 builds a month, 1 build at a time, 20,000 files per site, 25 MiB per file, 100 custom domains per project. No bandwidth cap and no commercial use rule.
   - Positioning, not a rule: third party summaries quote Cloudflare describing Free as suited to projects that "aren't business critical", with no uptime guarantee (that starts on Business). The current [plans page](https://www.cloudflare.com/plans/) does not use that wording. This site accepts that tradeoff (spec 0013, *Consequences*).

   Check again if Cloudflare's terms change, or before you depend on the site for anything that needs an uptime guarantee.
2. **Check that Pages is still offered.** The dashboard must still let you create a Pages project connected to GitHub, with preview deployments. If new static sites are only offered as Workers, stop and run `/architect` again; the build variables and preview behaviour would change.

   **Result (checked 2026-10-31): offered.** The `abedautomation` Pages project was created, connected to GitHub, and deployed `main` to `abedautomation.pages.dev`.
3. **Set up the account.** Sign up with an email address that is not on abedautomation.com, so you can still sign in if domain email ever breaks. Turn on two factor sign in on Cloudflare and on Namecheap.

### Side by side (Netlify keeps serving the domain)

4. **Create the Pages project** with these settings:

   | Setting | Value |
   |---|---|
   | Project name | `abedautomation` (public as `abedautomation.pages.dev`) |
   | Source | GitHub `abed-fataftah/abed-automation-website`, this repository only; production branch `main`; previews for all pull requests |
   | Framework preset | None |
   | Root directory | blank |
   | Build command | `pnpm build` |
   | Output directory | `dist` |
   | Environment variables (production and preview) | `NODE_VERSION=24`, `SKIP_INSTALL_SIMPLE_GIT_HOOKS=1` |

5. **Read the first build log.** Check it shows Node 24 and pnpm 12, and that `sharp` installs. If pnpm is the wrong version or `sharp` fails, change the build command to `corepack enable && pnpm install --frozen-lockfile && pnpm build`.
6. **Check a pull request preview.** Both preview addresses (the deploy hash one and the branch one) should answer with `X-Robots-Tag: noindex` (`curl -sI <url>`), and the page should have no Umami tag.
7. **Check `abedautomation.pages.dev`.** The five security headers are there, with no `'unsafe-inline'` in `script-src`; `/_astro/` files carry `Cache-Control: public, max-age=31536000, immutable`; `/nope` and `/nope/` show the 404 page with status 404. Then run the live check against it:

   ```bash
   CF_PAGES=1 CF_PAGES_BRANCH=main pnpm build
   LIVE_URL=https://abedautomation.pages.dev pnpm check:live
   ```

   **Result (checked 2026-11-02): steps 6 and 7 pass.** The branch preview answers with `X-Robots-Tag: noindex` and has no Umami script. `abedautomation.pages.dev` sends the five security headers with no `'unsafe-inline'` in `script-src`, `/_astro/` files are cached for a year, `/nope` and `/nope/` return 404, and `check:live` matches a fresh production build. The step 5 build log was not read here; the deploys succeed.

### Switch the domain (one sitting)

8. **A day ahead,** lower the TTL of every record at Namecheap to the minimum and confirm DNSSEC is off.
9. **Add `abedautomation.com` to Cloudflare** (Free plan) and let it import the records. Then fix the zone:
   - Delete the imported Netlify records (apex `A` or `ALIAS`, `www` `CNAME` to `*.netlify.app`) and any Namecheap parking or URL redirect records.
   - Add `www` as `AAAA 100::`, proxied (only the redirect rule below answers it).
   - Keep every mail and verification record (MX, SPF, Google site verification, DMARC, DKIM, CAA, any others) with the same values, set to **DNS only**, not proxied.
10. **Compare every record twice.** First ask Namecheap's own nameservers, then the two nameservers Cloudflare assigned you, and check each answer matches:

    ```bash
    dig MX abedautomation.com @dns1.registrar-servers.com
    dig TXT abedautomation.com @dns1.registrar-servers.com
    dig TXT _dmarc.abedautomation.com @dns1.registrar-servers.com
    dig TXT google._domainkey.abedautomation.com @dns1.registrar-servers.com
    dig CAA abedautomation.com @dns1.registrar-servers.com
    ```

    Repeat each with `@<your Cloudflare nameserver>`. Do not go on until every mail record matches.
11. **Set the zone settings.**

    | Setting | State |
    |---|---|
    | Email Address Obfuscation, Rocket Loader, Web Analytics automatic setup, Zaraz, Always Online, Speed Brain, Cloudflare Fonts, Hotlink Protection, Bot Fight Mode | Off |
    | SSL/TLS mode | Full (strict) |
    | Always Use HTTPS | On |
    | Redirect Rule `www to apex` | `http.host eq "www.abedautomation.com"` → 301 to `concat("https://abedautomation.com", http.request.uri.path)`, query kept |
    | HSTS | Off for now |

    Each of the features turned off would add code, cookies, or rewrites to the page.
12. **Approve the privacy wording** in spec 0013 (*Privacy wording*) and confirm the link to Cloudflare's privacy policy, so the change is ready on a branch.
13. **Change the nameservers** at Namecheap to the two Cloudflare assigned. When the zone shows *Active*, add `abedautomation.com` as a custom domain on the Pages project (never `www`).
14. **Within the hour** of the domain resolving to Cloudflare, merge the privacy change.
15. **Send a test email** to and from `abed@abedautomation.com`, then run the launch checks below.

### Remove Netlify

Done on 2026-11-04, a few days early by choice, so there is no Netlify fallback to roll back to any more. `netlify.toml`, `config/preview-headers`, and the `CONTEXT` production check are gone from the repo. Then delete the Netlify project and uninstall Netlify's GitHub app.

## Live check

Once a day (06:17 UTC), GitHub Actions builds `main` the way Cloudflare does and runs `pnpm check:live` against `https://abedautomation.com` (`.github/workflows/live-check.yml`, spec 0012). It compares the scripts and frames on the live home page and 404 page with the build, and also fails on a `/cdn-cgi/` rewrite or a cookie. You can run it any time from the **Actions** tab with *Run workflow*.

When a run fails, GitHub emails you. Open the run and read the output:

- **`injected by host`**: the host added something the build did not make. Find the zone setting or host feature behind it and turn it off. Never work around it in the page, and never loosen the security policy for it (spec 0012). A known case: `static.cloudflareinsights.com/beacon.min.js` is Cloudflare Web Analytics; turn it off for the site in the Cloudflare dashboard (*Analytics & Logs*, *Web Analytics*).
- **`live differs from main`**: the live site is behind `main`, often because a deploy was still publishing. Check the latest Cloudflare deploy, then rerun the workflow.
- **`could not reach`**: the site did not answer twice in a row. Open it in a browser and check Cloudflare's status page.

GitHub pauses scheduled workflows in a public repository after 60 days without a commit. It emails you first; turn the workflow back on from the **Actions** tab.

## Launch checks

Run these on `https://abedautomation.com` after the first production deploy. The design checks come from the acceptance checklist in `docs/design/handoff.md` (section 11).

**Hosting**

- [x] `https://abedautomation.com` loads with a valid certificate.
- [x] `http://abedautomation.com` and `https://www.abedautomation.com` both redirect to `https://abedautomation.com`.
- [x] A made up path such as `/nope` shows the 404 page with HTTP status 404.
- [x] The response headers include `Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`, and `Permissions-Policy`, and not `X-Robots-Tag`.
- [x] The DevTools console shows no Content Security Policy errors, and the 3D scene and motion still run on desktop.
- [x] `CF_PAGES=1 CF_PAGES_BRANCH=main pnpm build && pnpm check:live` passes: no script, frame, `/cdn-cgi/` rewrite, or cookie the build did not make.

**Result (checked 2026-11-04, after Netlify was removed): every check passes.** HTTPS loads with a valid certificate; `http://abedautomation.com/a?b=1` and `https://www.abedautomation.com/x?y=1` answer 301 to the same path and query on `https://abedautomation.com`; `/nope` and `/nope/` return 404; `/` sends the five security headers with no `'unsafe-inline'` in `script-src`, no `X-Robots-Tag`, and no cookie; `check:live` matches a fresh production build. In headless Chrome the console has no errors, the 3D scene and motion load at 1280px, and the page checks below pass at 320, 390, 768, and 1280px, with JavaScript off, and with reduced motion on. Both booking buttons send a `book-call` event (`hero`, `final`) and open Cal.com in the same tab. Lighthouse (mobile) and the Umami dashboard were checked by Abed the same day (noted on each line).

**Page** (from `docs/design/handoff.md`)

- [x] At 320px and 390px there is no sideways scroll; at 390px the header sits on two rows and both buttons are full width and 48px tall.
- [x] At 768px, About is in 2 columns and services in 2 columns; at 1280px, content is at most 1120px wide, About is in 3 columns, services in 2.
- [x] The first Tab press shows "Skip to content", and Enter moves focus to `<main>`; tab order matches `design.md` section 9 and every focus ring is visible.
- [x] Every link and button is at least 44px tall; one `<h1>` per page; landmarks present.
- [x] Both "Book a Free Call" buttons open the Cal.com intro call in the same tab.
- [x] With JavaScript off, all text is visible and the booking buttons work.
- [x] With reduced motion on, smooth scrolling is off and no motion code loads.
- [x] No placeholder text in square brackets anywhere.
- [x] Lighthouse (mobile) shows no accessibility, best practices, or SEO failures. Reported by Abed on 2026-11-04: Performance 99, Accessibility 100, Best Practices 100, SEO 100.

**Analytics and privacy** (spec 0010)

- [x] No cookies and no local or session storage after a visit and a booking click.
- [x] Every request on first load goes to `abedautomation.com` or a host under `umami.is`.
- [x] The Umami dashboard shows the page view, and a `book-call` event with the right `location` for each booking button. Reported by Abed on 2026-11-04: one `book-call` for `hero` and one for `final`.

The automated items (contrast tokens, raw colors, banned components, the booking URL living in one file, the bundle budget) already run in `pnpm verify`.
