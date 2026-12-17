# Chalkward website

Static site (plain HTML + CSS, no build step) for Chalkward by Bright Sigil Games: the game page plus the pages
Google Play asks for.

| Page | What it's for | Where it goes |
|---|---|---|
| `privacy.html` | Privacy policy (required) | Play Console → App content → Privacy policy; store listing; `GameLinks.PrivacyPolicyUrl` |
| `delete-data.html` | Account and data deletion (required: the game creates an account) | Play Console → App content → Data safety → "Delete account URL" |
| `support.html` | Support and FAQ | Play Console → Store settings → Website (optional) |
| `terms.html` | Terms of service | Optional for Play; covers the $4.99 purchase and refunds |
| `index.html` | The game's home page | Play listing "Website" |
| `credits.html`, `404.html` | Font licences, missing-page page | |

## Before publishing

Everything still to change before the Play Store is in [TODO.md](TODO.md). Unfinished values show on the pages as orange TODO tags.

## Hosting

Live on GitHub Pages at https://jblakeney.github.io/chalkward/ (repository `jblakeney/chalkward`, branch `main`, root folder). Push to `main` and the site updates within a minute or two.

### Setting it up again elsewhere

1. Create a **public** GitHub repository, e.g. `chalkward` (keep it separate from the private game repository).
2. Upload everything in this folder to the repository root.
3. Repository → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
4. After a minute the site is at `https://<your-username>.github.io/chalkward/`. The policy URL is then
   `https://<your-username>.github.io/chalkward/privacy.html`.
5. Optional: buy a domain (e.g. `brightsigilgames.com`) and set it under Settings → Pages → Custom domain.

Netlify or Cloudflare Pages work the same way: drag this folder in.

When you change `css/site.css`, bump the `?v=` number on its link in every page, or browsers keep the old copy for up to 10 minutes.

## Keep the policy true

The privacy policy describes the build as of 2026-12-17: Unity Authentication, Cloud Save, Analytics (consent rules
by region, never for under-13s), Remote Config and Cloud Diagnostics; Google Play billing, Play Games sign-in and
in-app review; the Google Form bug reports; local notifications; **no ads**. If you add an SDK, ads, accounts or new
analytics, update `privacy.html` and the Play Data safety form together.

This is not legal advice. Have someone qualified review it if you can.
