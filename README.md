# hearsay-site

Landing page for [Hearsay](https://github.com/hassanaziz0012/hearsay). A single static page: `index.html` plus `img/`, no build step.

The interface pictures are screenshots of the Hearsay window.

## Deploying

The site is hosted on Cloudflare as an assets-only Worker named `hearsay` (no server code), served at <https://hearsay.hassandev.me>. Pushing to `main` does not deploy; deploy manually:

```sh
set -a; . ./.env; set +a   # CLOUDFLARE_API_TOKEN and CLOUDFLARE_ACCOUNT_ID
npx wrangler deploy
```

`wrangler.jsonc` serves the repo root as static files. `.assetsignore` keeps everything except `index.html` and `img/` off the live site, so add any new public top-level file or folder there with care.

## Author

Built by [Hassan Aziz](https://hassandev.me).
