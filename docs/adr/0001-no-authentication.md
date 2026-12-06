# 0001. No authentication or ownership

- **Status:** accepted
- **Date:** 2026-09-09

## Context

`slug-pages` is a zero-friction scratchpad: anyone with a slug's link can read and write it, immediately, with no account. Adding authentication or per-page ownership would remove the "type a URL, start typing" experience that is the whole point of the product.

## Decision

No authentication and no ownership. Anyone with the URL can read, edit and clear the page.

## Consequences

- Anyone who guesses or obtains a slug can read, overwrite, or clear its content; there is no privacy, ownership, or recovery.
- This is deliberate, not a gap. Do not add auth or access control without superseding this ADR first.
