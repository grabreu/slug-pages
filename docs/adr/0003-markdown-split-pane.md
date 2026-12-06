# 0003. Markdown preview is a split-pane

- **Status:** accepted
- **Date:** 2026-09-11

## Context

Rendering Markdown could mean two different things: a single editor where raw syntax turns into formatted text in place as you type (for example a CodeMirror 6 setup with a decoration plugin), or a plain textarea next to a separately rendered preview pane. The first is a much larger investment (custom decorations, incremental parsing tied to cursor position). This product is a quick-notes scratchpad where Markdown is an optional extra, not the headline feature.

## Decision

Use the split-pane: a plain textarea next to a preview rendered with `@tanstack/markdown/react`.

## Consequences

- `@tanstack/markdown` is alpha (v0.0.x) as of this decision, so its API may still change.
