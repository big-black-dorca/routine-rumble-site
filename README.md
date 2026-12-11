# Routine Rumble site

Static marketing site for Routine Rumble, served at **https://routine-rumble.bigblackdorca.dev** by
[Cloudflare Workers static assets](https://developers.cloudflare.com/workers/static-assets/).

## Layout

| Path | Owner | What |
| --- | --- | --- |
| `public/` | site content | Everything that is served. `public/index.html` is the page; `public/assets/` holds self-hosted fonts and images; `public/printables/` holds the free print-and-play PDF. |
| `public/_headers` | shared | Response headers (security baseline, cache rules). |
| `wrangler.jsonc` | deploy | Worker name, assets directory, SPA fallback, custom domain. |

There is no build step: the files in `public/` are uploaded as they are.

## Deploys

- The repo is connected to the Worker `routine-rumble-site` with **Workers Builds** (Cloudflare's Git integration).
- **Push or merge to `main`** → production deploy to `routine-rumble.bigblackdorca.dev`.
- **Push to any other branch / open a PR** → a preview version with its own URL
  (`<branch>-routine-rumble-site.bigblackdorca.workers.dev`), posted as a check on the PR. Production is not touched.
- Deploy command used by the build: `npx wrangler deploy` (previews: `npx wrangler versions upload`).

## Local preview

```bash
npx wrangler dev          # http://localhost:8787, same headers and fallback as production
```

Or open `public/index.html` directly in a browser.

## Rollback

Cloudflare dashboard → Workers & Pages → `routine-rumble-site` → Deployments → pick an older version → *Rollback*,
or `npx wrangler rollback`.
