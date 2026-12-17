# Publishing the HERM AI privacy policy

Two files: `index.html` (the page, both languages, no external assets) and
`.nojekyll` (tells GitHub Pages to serve the files as they are instead of running
them through Jekyll). Nothing else is needed: no build step, no dependencies, no
scripts, no cookies.

## Why it cannot live in the app repo

The app repository is private, and GitHub Pages on the free plan only publishes
from **public** repositories:

> "GitHub Pages is available in public repositories with GitHub Free … and in
> public and private repositories with GitHub Pro, GitHub Team, GitHub Enterprise
> Cloud, and GitHub Enterprise Server."
> — https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages

So the policy goes in its own small public repository. The app source stays
private, and the policy still has a stable public address, which is what the
Store requires.

## Steps

1. GitHub → **New repository**. Name it `herm-privacy`, set it **Public**, do not
   add a README. Create it.
2. **Add file → Upload files**, drag in `index.html` and `.nojekyll` (the dot file
   is hidden on macOS: press Cmd+Shift+. to see it), then **Commit changes**.
3. Repository **Settings → Pages**. Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**
4. Wait about a minute, then reload the Pages settings page. It shows the address:
   `https://<your-account>.github.io/herm-privacy/`

   The account is `AshrafSharif953`, so the address is
   `https://ashrafsharif953.github.io/herm-privacy/` (GitHub lowercases it).
   Open it once to confirm the page renders before you paste it into the Store.
5. Partner Center → your HERM AI submission → **Properties** → **Privacy policy
   URL** → paste that address. The field needs the site to be live first, so do
   this after step 4.

## If he would rather use a different host

Any static host works, because the page is a single file with no dependencies:
Cloudflare Pages, Netlify, or the existing server behind his domain. The only
requirement is a public URL that stays the same.

## Updating it

Edit `index.html` in the repo and change the "last updated" date in both language
sections. That is the whole process. The policy itself says the new version is
published at the same address, so the URL must not change.

## What is on the page

- Arabic section first (the product's interface and primary listing are Arabic),
  then English, with anchor links at the top.
- Real content only: no placeholder URLs, no `example.com`, one `mailto:` link to
  the support address.
- Self-contained: inline CSS, a data-URI favicon, no web fonts, no JavaScript, no
  analytics. It renders with the network switched off.
- Light and dark support via `prefers-color-scheme`, and a print stylesheet.
