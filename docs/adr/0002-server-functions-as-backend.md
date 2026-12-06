# 0002. Server functions are the entire backend

- **Status:** accepted
- **Date:** 2026-09-09

## Context

The usual split is a frontend plus a separate REST or GraphQL API. Here that would add a client/server contract to maintain independently, for an app that is meant to be a single deployable unit on Cloudflare Workers.

## Decision

There is no separate API layer. TanStack Start's server functions, called directly from route loaders and components, are the whole backend: reading and writing pages, and any future logic.

## Consequences

- Server functions are colocated with routes, not organized as a standalone service.
- If this app ever needs to expose the same logic to a different client (a CLI, a mobile app), a real API has to be carved out at that point, not before.
