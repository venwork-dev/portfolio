# Venkatesh Bommadevara Portfolio

An intentionally small, responsive static portfolio built to learn Cloudflare Pages and Workers Static Assets.

## Local development

```sh
bun install
bun run dev
```

The local site is served from `src/`, so there is no build step.

## Deploy

```sh
bun run deploy
```

This deploys the static site to Cloudflare Pages. The equivalent Workers Static Assets commands are `npm run workers:dev` and `npm run workers:deploy`.

The first version is static by design. A Worker endpoint, analytics, and a custom domain can be added as separate learning steps.

The site is deployment-ready as-is: `src/` is the Pages output directory, `src/favicon.svg` provides the browser icon, and `src/robots.txt` is included for crawlers.
