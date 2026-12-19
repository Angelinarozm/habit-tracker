---
status: Accepted
owner: "Architect (project owner)"
reviewers: []
updated_at: "2026-12-19"
feature_size: "n/a (foundation)"
ticket: "survey greenfield foundation"
---

# 0002 — Organize code as domain, storage, components and screens

- **Status:** Accepted
- **Date:** 2026-12-19
- **Deciders:** project owner + Claude (survey foundation session)

## Context

The roadmap has five steps that all extend the same habit/mark model; streak rules are the core logic and must be testable without a browser. The structure is fixed now so every feature slots into the same places.

## Decision drivers

- Streak and schedule rules are the riskiest logic — keep them pure and unit-testable
- Storage may change later (e.g. IndexedDB, native wrapper) without touching the UI
- Keep it small enough for a learning project
- Dark theme (roadmap step 5) should be cheap — styling through tokens

## Considered options

1. **Layered folders** — `src/lib/domain` (pure TS), `src/lib/storage`, `src/lib/components`, `src/screens`; plain scoped CSS with CSS variables.
2. **Flat `src/`** — every file side by side; faster to start, tangled by step 3.
3. **Tailwind CSS for styling** — utility classes; one more tool to learn.

## Decision outcome

**Chosen:** Option 1, with plain Svelte-scoped CSS and design tokens as CSS variables. The domain stays framework-free and testable; storage is swappable; the theme is a second set of variable values.

## Consequences

**Positive**
- Domain logic is tested in isolation, fast.
- A new feature has an obvious home for each piece.

**Negative**
- A few more folders and imports than a flat layout.

**Neutral**
- Dependency direction (`screens → components/domain/storage`, `storage → domain`, `domain → nothing`) is a convention, not tool-enforced.

## Links

- Brief: [[../idea-brief.md]]
- Architecture map: [[../architecture-map.md]]
