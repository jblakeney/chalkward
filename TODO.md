# TODO before Chalkward goes on the Play Store

Site: https://jblakeney.github.io/chalkward/

Unfinished values show on the live pages as orange dashed **TODO** tags, so nothing gets missed.

## 1. On this site

- [ ] **Support email.** Replace every `REPLACE_ME@example.com` (the `mailto:` links) and the "TODO: support email" tags
      in `privacy.html` (3), `terms.html`, `support.html` and `delete-data.html`. Consider a separate address for
      Bright Sigil Games rather than a personal one: it is public.
- [ ] **Effective date.** The "TODO: publish date" tag in `privacy.html` and `terms.html`: the day the policy goes live.
- [ ] **Governing law.** The "TODO: state or country" tag in `terms.html` §10, e.g. "the State of Ohio, United States".
- [ ] **Bug reports.** `privacy.html` says reports you send go to a Google Form. Either make the form (and fill in the game's
      `BugForm*` ids), or change that paragraph to say reports open your email app.
- [ ] **Google Play Games.** The policy mentions Play Games sign-in "if you use it". If the build ships without it, that
      sentence can stay, but remove it if Play Games is dropped for good.
- [ ] **Get it on Google Play button.** When the listing is live, swap the "COMING TO GOOGLE PLAY" span in `index.html` for
      the real link (the comment beside it has the URL).
- [ ] **Optional:** a custom domain (Settings → Pages → Custom domain). If you add one, change the `/chalkward/` paths in
      `404.html` to `/`.
- [ ] **Optional:** have someone qualified review `privacy.html` and `terms.html`. They are not legal advice.

## 2. In the game

- [ ] `Core/Shell/GameLinks.cs`: set `PrivacyPolicyUrl` to `https://jblakeney.github.io/chalkward/privacy.html` and
      `SupportEmail` to the support address. Release builds refuse to build until both are real.
- [ ] Store screenshots and the feature graphic in `Docs/Store/` still show the old idle game. Recapture them from the
      roguelike (the site's screenshots are a start).
- [ ] Store listing text: rewrite for the roguelike, starting with "Free to try. One purchase unlocks the full game. No
      ads, no other purchases."

## 3. In Play Console

- [ ] **App content → Privacy policy:** `https://jblakeney.github.io/chalkward/privacy.html`
- [ ] **App content → Data safety → Delete account URL:** `https://jblakeney.github.io/chalkward/delete-data.html`
- [ ] **App content → Data safety:** answer to match the policy: no ads, no advertising ID; collected: device or other
      IDs (Unity player and installation IDs), app interactions (gameplay statistics, optional), app info and
      performance (crash logs), purchase history, user-generated content (save data, bug reports you send); all
      encrypted in transit; users can request deletion.
- [ ] **App content → Ads:** "No, my app does not contain ads."
- [ ] **App content → Target audience:** 13–15, 16–17, 18+ (no under-13 groups).
- [ ] **App content → Content rating:** fill in the IARC questionnaire.
- [ ] **Store settings → Contact details:** the support email, and `https://jblakeney.github.io/chalkward/` as the website.
- [ ] **In-app products:** create `full_game` at $4.99 (one-time).
