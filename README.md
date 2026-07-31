# beans.rootsandacre.com

The Roots & Acre link-in-bio page — one screen, four destinations. This is the
URL in the Instagram bio.

## Everything here is generated

**Do not hand-edit `index.html`, `robots.txt`, or `sitemap.xml`.** They are
built by `scripts/build-beans.js` in the **rootsandacre.github.io** repo, which
also owns the business facts (`scripts/site-facts.js`) and the design tokens
(`css/styles.css`). Editing here would be overwritten on the next build, and
would let the WhatsApp number or store URLs drift from the main site.

To change anything:

```bash
# in the rootsandacre.github.io repo
node scripts/build-beans.js
```

Then commit and push the regenerated files **here**.

## Hosting

GitHub Pages project site on the same account as the main repo. `CNAME` claims
`beans.rootsandacre.com`; DNS needs one record:

```
CNAME   beans   rootsandacre.github.io
```

Settings → Pages → Source: `main` / root, custom domain `beans.rootsandacre.com`,
Enforce HTTPS on.
