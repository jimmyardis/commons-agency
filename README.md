# commonsagency.co

Marketing site for The Commons Agency — HUD environmental review and compliance
data consulting.

Static HTML/CSS. No build step, no framework, no dependencies. Edit a file, push,
and GitHub Pages serves it.

## Layout

```
index.html            Home — hero, software suite, services, work, background, philosophy, contact
tools.html            Compliance software (the differentiator)
environmental.html    Part 50/58 environmental review + pricing
data.html             Consolidated Plan / AFH data packages + pricing
about.html            The practice
assets/css/site.css   Entire design system — colours, type, components
assets/img/           Logo variants + photography
CASE-STUDIES-TODO.md  What still needs real content before the site is "done"
```

## Design system

All colour and type decisions live in the `:root` block at the top of
`assets/css/site.css`. The palette intentionally matches the CDBG-DR Navigator
tool (`--ink: #14314e`, `--accent: #9c5f2d`) so the software and the firm read as
one system.

Type is Source Serif 4 for headings, Inter for body, both from Google Fonts.

The audience — city managers, state HUD staff, CPD field office reviewers —
reads visual flash as risk. Keep it restrained.

## Photography

Five images in `assets/img/`, all from Unsplash under the Unsplash License
(free for commercial use, no attribution required). They're committed to the
repo rather than hotlinked so nothing breaks if a URL changes.

Two rules when swapping images: no identifiable people (it implies staff or
clients that don't exist), and no recognizable out-of-region landmarks.

## Local preview

```bash
cd commons-agency
python3 -m http.server 8899
# open http://localhost:8899
```

## Deployment

GitHub Pages serves `main` from the repository root. Push to `main` and it
redeploys — usually under a minute.

### Custom domain

The site is currently served at the `github.io` URL. `commonsagency.co` still
points at the old Namecheap shared hosting.

To cut over, at Namecheap → Domain List → Manage → Advanced DNS:

1. Replace the existing A record(s) for `@` with GitHub Pages' four addresses:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
2. Set a CNAME record for `www` → `jimmyardis.github.io`
3. **Leave the MX records alone.** They point at Namecheap's mail hosting
   (`jellyfish.systems`) and are what make `hello@commonsagency.co` deliverable.
   Changing the A records does not affect mail; deleting the MX records would
   break it.
4. Add a file named `CNAME` to this repo containing `commonsagency.co`
5. In the repo's Settings → Pages, set the custom domain and enable
   "Enforce HTTPS" once the certificate provisions (can take up to an hour)

DNS propagation typically takes 30 minutes or so. Until step 4 is done, the
`github.io` URL works normally — adding the `CNAME` file early will redirect
that URL to a domain that isn't pointing here yet.

### Note on the old host

The previous site lives in Namecheap cPanel under `public_html`. Nothing has
been deleted there. Once the DNS cutover is verified, that content can be
archived and removed.
