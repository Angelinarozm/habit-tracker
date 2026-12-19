---
status: Accepted
owner: "Architect (project owner)"
reviewers: []
updated_at: "2026-12-19"
feature_size: "n/a (foundation)"
ticket: "survey greenfield foundation"
---

# 0001 — Build the app with Svelte, TypeScript and Vite

- **Status:** Accepted
- **Date:** 2026-12-19
- **Deciders:** project owner + Claude (survey foundation session)

## Context

The project is a browser-only habit tracker and a learning exercise for the owner (idea-brief §1–§5). It needs a UI layer, a language and a build tool before anything can be scaffolded. The owner chose to walk each choice with explanations.

## Decision drivers

- Learning project, "maximally simple", small scope (idea-brief §2, §5)
- No server — a static single-page app is enough (idea-brief §5)
- Must become an installable PWA (ADR-0004), so the build tool needs a mature PWA plugin
- Catch type mistakes early (number vs. string values in quantitative habits)

## Considered options

1. **React + Vite** — most popular, largest learning ecosystem, a bit more code per component.
2. **Svelte + Vite** — least code, components read like HTML, smaller community.
3. **No framework (vanilla)** — nothing extra to learn, but manual DOM updates grow messy.
4. **SvelteKit instead of plain Svelte** — routing and SSR concepts this serverless app does not need.
5. **JavaScript instead of TypeScript** — simpler start, errors surface only at runtime.

## Decision outcome

**Chosen:** Svelte (plain, no SvelteKit) + TypeScript + Vite. Svelte keeps the learning curve and code volume lowest for a 2–3 screen app; TypeScript catches data-shape mistakes before runtime; Vite has `vite-plugin-pwa` for ADR-0004.

## Consequences

**Positive**
- Small, readable components; fast dev server and build.
- Types document the habit / mark data model.

**Negative**
- Smaller ecosystem and fewer tutorials than React.
- Node.js becomes a required dev tool on the owner's machine.

**Neutral**
- Moving to SvelteKit later is possible (same components) if routing needs grow.

## Links

- Brief: [[../idea-brief.md]]
- Architecture map: [[../architecture-map.md]]
