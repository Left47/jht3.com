# jht3.com

Personal landing page for Jim Thomas: <https://jht3.com/>

It is plain, hand-written static HTML and CSS. There is no framework, no Hugo,
no webpack, no `package.json`, and no build step — `public/` is the deployable
artifact and editing a file is the whole workflow.

## Deploy

The site is a Cloudflare Worker (`jht3-com`) with static assets — not Pages.
Its config is `wrangler.jsonc`: assets only, no script entry, serving the
committed `public/` directory. Unknown paths return `public/404.html` with a
404 status (`not_found_handling: "404-page"`).

Workers Builds is connected to this repo, so a push to `master` deploys. There
is no build command and nothing to install. Keep `"name": "jht3-com"` in
`wrangler.jsonc` unchanged, or Workers Builds will create a second Worker.

## Preview locally

```sh
python3 -m http.server -d public 8000
```

Then open <http://localhost:8000/>; the 404 page can be previewed directly at
<http://localhost:8000/404.html>.

To check the Worker's routing (404 handling, trailing slashes) exactly as
deployed, run Wrangler without adding it to the repo:

```sh
npx wrangler@latest dev
```

## Layout

```
public/
  index.html          landing page
  styles.css          all styles (~3.7 KB)
  img/headshot-400.jpg, headshot-800.jpg   headshot served via srcset
  404.html            not-found page
  robots.txt, sitemap.xml
  manifest.json, browserconfig.xml, favicons
wrangler.jsonc        Cloudflare Worker static-assets config
LICENSES.md           MIT notice for the ported hugo-goa CSS and theme assets
```

## DNS and Jellyfin

The domain lives in Cloudflare; `videos.jht3.com` is the optional Jellyfin
endpoint behind a Cloudflare Tunnel. The authoritative plan — DNS cutover
steps, tunnel config, and hardening — is `jht3-rebuild-plan.md`, kept with the
project artifacts rather than in this repo.
