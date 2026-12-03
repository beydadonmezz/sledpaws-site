# sledpaws-site

Public website for **Sledpaws** (the game; its App Store and Google Play name is **"Sledpaws: Slide &amp; Race"**): home page, Privacy Policy, Terms of Use and Support, in English and Turkish. Plain static HTML plus one CSS file. No build step, no JavaScript, no cookies, no trackers, no external requests; each page sets a strict Content-Security-Policy. Same setup as `beydadonmezz/fishburg-site`.

Live URL: `https://beydadonmezz.github.io/sledpaws-site/`

| Page | English | Turkish |
|---|---|---|
| Home | `/` | `/tr/` |
| Privacy Policy | `/privacy/` | `/tr/privacy/` |
| Terms of Use | `/terms/` | `/tr/terms/` |
| Support | `/support/` | `/tr/support/` |

Developer name: seller name exactly as App Store Connect shows it, **BEYDANUR DONMEZ**; the first mention on each page adds "BEYDANUR DONMEZ (Beydanur Dönmez)".

Effective date of privacy and terms: **30 November 2026** (v2: our own server in Germany for online races, leaderboards and friends, all of it only after the in-game Join; one Join screen for every age; Settings → Delete my data; no Firebase, no Sentry). The full text and its sources are in the game repo, `docs/privacy/POLICY_V2.md`. **The mediated ad networks are listed in privacy `#ad-networks`: add a list item there (en + tr) and change the date before a new network goes live.** Any other change to ads, analytics, purchases or data handling: update privacy, terms and support first, change the date, and deploy before the build ships.

## Source and publishing

The source lives in the game repo at `site/`; the published copy is the `beydadonmezz/sledpaws-site` repo (GitHub Pages, branch `main`, root).

```sh
git clone https://github.com/beydadonmezz/sledpaws-site.git /Applications/Apps/sledpaws-site-publish   # once
rsync -a --delete --exclude '.git' --exclude '.DS_Store' /Applications/Apps/sledpaws/site/ /Applications/Apps/sledpaws-site-publish/
git -C /Applications/Apps/sledpaws-site-publish status --short
git -C /Applications/Apps/sledpaws-site-publish add -A && git -C /Applications/Apps/sledpaws-site-publish commit -m "site: <what changed>"
git -C /Applications/Apps/sledpaws-site-publish push origin main
```
