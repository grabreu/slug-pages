# slug-pages

[![app](https://github.com/grabreu/slug-pages/actions/workflows/app.yml/badge.svg?branch=main)](https://github.com/grabreu/slug-pages/actions/workflows/app.yml)
[![License](https://img.shields.io/github/license/grabreu/slug-pages)](LICENSE)

Anonymous, no-login scratchpad: visit any URL and start typing.

Site: <https://slug-pages.grabreu.dev>

## Architecture

```mermaid
flowchart LR
  visitor((Visitor)) --> app[App<br/>TanStack Start<br/>Cloudflare Workers]
  app --> db[(D1)]
  ci[GitHub Actions] -->|wrangler deploy| app
```

| Component | Stack                      | Path                                     |
| --------- | -------------------------- | ---------------------------------------- |
| App       | TanStack Start, React      | [`src`](src)                             |
| Database  | Cloudflare D1, Drizzle ORM | [`src/db`](src/db), [`drizzle`](drizzle) |
| Worker    | Cloudflare Workers         | [`wrangler.jsonc`](wrangler.jsonc)       |

Domain model and request flow are in [`docs/architecture/overview.md`](docs/architecture/overview.md). Decisions are recorded in [`docs/adr`](docs/adr).

## Run

Requires [pnpm](https://pnpm.io).

```bash
pnpm install
pnpm db:migrate:local
pnpm dev
```

Local site: <http://localhost:3000>.

## Checks

```bash
pnpm check
pnpm typecheck
pnpm build
pnpm test
```

## Deploy

A merge to `main` builds the app, applies the D1 migrations and deploys it to Cloudflare Workers, authenticated by the `CLOUDFLARE_API_TOKEN` secret.

## License

Licensed under the [MIT License](LICENSE).
