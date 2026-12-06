# AGENTS.md

Guidelines for AI coding agents working in this repository.
Humans: see [README.md](README.md).

## Project context

Anonymous, no-login scratchpad: visit any URL and start typing. No accounts, no ownership.

| Path                | What                             | Stack                           |
| ------------------- | -------------------------------- | ------------------------------- |
| `src/routes`        | Pages (file-based routing)       | TanStack Router and Start       |
| `src/features`      | Server-side feature logic        | TanStack Start server functions |
| `src/db`, `drizzle` | Schema, D1 client and migrations | Drizzle ORM, Cloudflare D1      |
| `src/utils`         | Shared helpers                   | TypeScript                      |
| `wrangler.jsonc`    | Worker and D1 binding config     | Cloudflare Workers              |
| `docs/adr`          | Decision records                 | Markdown                        |

## Before you start

1. Read the README.
2. Read `docs/architecture/overview.md` for the domain model and request flow.
3. Check `docs/adr` for decisions related to your change.

## Ground rules

- **Language:** all code, comments, docs, commit messages and PR descriptions in English.
- **Generated files:** do not hand-edit `src/routeTree.gen.ts` (regenerate with `pnpm generate-routes`), `worker-configuration.d.ts` (regenerate with `wrangler types`) or the favicon files in `public` (regenerate with RealFaviconGenerator from a single source image).
- **Features:** server-side logic lives in `src/features/<name>/{schemas,server,functions}.ts`.
- **Secrets:** never commit secrets, tokens or `.env` files.
- **Dependencies:** do not add new packages without a clear reason stated in the PR.
- **Decisions:** add an ADR for a new pattern.

## Do not

- Push directly to `main`, force-push, or rewrite history.
- Edit workflows in `.github/workflows` unless the task is about CI/CD.
- Edit accepted ADRs. Supersede them with a new ADR instead.

## Verifying changes

Run the checks in the README.

## Conventions

- Commits: [Conventional Commits](https://www.conventionalcommits.org), e.g. `feat: add page history`.
- Branches: `<type>/<short-description>`, e.g. `docs/update-readme`.
- Docs: update the README when behavior, commands or configuration change.

## TanStack

Before editing files for a substantial task:

1. Run `pnpm dlx @tanstack/intent@latest list` from the repo root to see the available local skills.
2. If a listed skill matches the task, run `pnpm dlx @tanstack/intent@latest load <package>#<skill>` before changing files, and follow its `SKILL.md`.
3. With several matches, prefer the most specific skill for the package you are changing; load more only when the task spans several packages.

The enabled skill scope is `@tanstack/*` only (see `intent.skills` in `package.json`).
