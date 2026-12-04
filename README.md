# Rulewright website

The public site for **Rulewright**, a quiet puzzle game for Android by
Jetsetslow. It is a static site served by GitHub Pages at
<https://rulewright.jetsetslow.com>.

## What is here

- `index.html` — game overview, screenshots, and pricing
- `privacy/index.html` — the privacy policy used by Google Play
- `support/index.html` — purchase, restore, refund, and progress help
- `assets/` — icon, feature graphic, screenshots, and the self-hosted DM Sans font
- `style.css` — the shared design system
- `CNAME` — the custom domain used by GitHub Pages

The game's source code lives in a separate private repository. This repository
contains only the public website.

## Deploying

The site is static; there is no build step. Push to `main` and GitHub Pages
publishes the repository root. The `CNAME` file keeps the custom domain set.

## DNS

The site requires this DNS record at the domain's DNS provider (Cloudflare for
`jetsetslow.com`):

| Type | Name | Target | Proxy |
| --- | --- | --- | --- |
| CNAME | `rulewright` | `jetsetslow-dev.github.io` | DNS only |

Use **DNS only** (grey cloud) while GitHub issues the HTTPS certificate. Once
GitHub Pages reports the certificate as active, the proxy can be enabled if
desired. GitHub Pages also shows a `_github-pages-challenge-…` TXT record when it
needs an ownership check; add it exactly as shown in the repository's Pages
settings.

## Updating the listing

The Play Store listing and this site should stay in sync. When the Play
production listing goes live, replace the “In final testing” badge on the home
page with a Google Play link, and update the support page if the purchase flow
changes. The privacy policy must be updated whenever the app starts collecting
or sharing data (for example, if Play Games account sync is enabled).

## Local preview

Open `index.html` directly, or serve the directory:

```sh
python3 -m http.server 8080
```

Then visit <http://localhost:8080>.
