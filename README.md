# jht3.com

Personal landing page for Jim Thomas: <https://jht3.com/>

It is plain, hand-written static HTML and CSS. There is no framework, no Hugo,
no webpack, no `package.json`, and no build step — `public/` is the deployable
artifact and editing a file is the whole workflow.

## Deploy

Cloudflare Pages builds nothing: it serves the committed `public/` directory
from the production branch (`master`). A push is live in about 20 seconds.
There is no CI config and no build command to maintain.

## Preview locally

```sh
python3 -m http.server -d public 8000
```

Then open <http://localhost:8000/>. `python3 -m http.server -d public 8080`
works the same way on another port; the 404 page can be previewed directly at
<http://localhost:8000/404.html>.

## Layout

```
public/
  index.html          landing page
  styles.css          all styles (~3.5 KB)
  img/headshot.jpg    real photo, once it exists (index.html uses a monogram until then)
  404.html            not-found page
  robots.txt, sitemap.xml
  manifest.json, browserconfig.xml, favicons
LICENSES.md           MIT notice for the ported hugo-goa CSS and theme assets
```

## DNS and Jellyfin

The domain lives in Cloudflare; `videos.jht3.com` is the optional Jellyfin
endpoint behind a Cloudflare Tunnel. The authoritative plan — DNS cutover
steps, tunnel config, and hardening — is `jht3-rebuild-plan.md`, kept with the
project artifacts rather than in this repo.
