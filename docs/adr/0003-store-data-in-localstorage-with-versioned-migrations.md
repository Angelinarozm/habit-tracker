---
status: Accepted
owner: "Architect (project owner)"
reviewers: []
updated_at: "2026-12-19"
feature_size: "n/a (foundation)"
ticket: "survey greenfield foundation"
---

# 0003 — Store data in localStorage with versioned migrations

- **Status:** Accepted
- **Date:** 2026-12-19
- **Deciders:** project owner + Claude (survey foundation session)

## Context

Data stays on the user's device, no server (idea-brief §5). Habits and daily marks are small: a few habits × a mark per day is kilobytes per year. The data model will grow across roadmap steps (records, colors, icons), so stored data must survive model changes.

## Decision drivers

- Browser-only storage, no server (idea-brief §5)
- Simplest code for a learning project
- Model changes across roadmap steps must not lose existing marks

## Considered options

1. **localStorage, one JSON document** — synchronous, ~5 MB, simplest API.
2. **IndexedDB via Dexie** — no 5 MB limit, indexes and queries, asynchronous and more complex; unneeded at this volume.

## Decision outcome

**Chosen:** localStorage, one key holding a JSON document with a `schemaVersion`; only `src/lib/storage/` touches it; numbered pure `migrateN` functions upgrade older documents on load. Volume is far below the limit and the API is the simplest possible.

## Consequences

**Positive**
- Trivial to read, write, inspect in dev tools and test.
- Migrations are plain unit-tested functions.

**Negative**
- Data is lost when site data is cleared (accepted, idea-brief §5); no export yet.
- Whole document is rewritten on every save (fine at this size).

**Neutral**
- Switching to IndexedDB later touches only `src/lib/storage/`.

## Links

- Brief: [[../idea-brief.md]]
- Architecture map: [[../architecture-map.md]]
