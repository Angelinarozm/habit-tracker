---
status: current
mode: greenfield-bootstrap   # current (brownfield scan) | greenfield-bootstrap (target foundation)
updated_at: "2026-12-19"
reflects_commit: "6d4b9e8"
# machine-readable keys — filled by survey from the explorer's findings; "" = unknown, NEVER guessed.
# implement's command-detection cascade reads test_cmd/lint_cmd right after the settings override.
language: "typescript (node 26 LTS toolchain)"
build_cmd: "npm run build"
test_cmd: "npm test"
lint_cmd: "npm run lint"
migration_tool: "in-app versioned localStorage migrations (src/lib/storage/migrations.ts)"
frontend: "svelte + vite (PWA), plain scoped CSS + CSS variables"
---

# Architecture map — habit-tracker

> **Greenfield foundation (target baseline).** The repo has no code yet; this map fixes the
> foundation chosen in the `survey` foundation session (2026-12-19) and describes what `scaffold`
> is about to materialize. Paths below marked *(target)* do not exist until the scaffold runs.
> After scaffold, re-run `survey` to turn this into a map of what exists.

## Stack

- Language / runtime: TypeScript in the browser; Node.js 26 LTS is the build toolchain only — no server *(target: `package.json`)* → [ADR-0001](adr/0001-build-the-app-with-svelte-typescript-vite.md)
- Frameworks: Svelte (UI, single page, no SvelteKit), Vite (dev server + build), `vite-plugin-pwa` (installable + offline on iOS/Android) → [ADR-0004](adr/0004-reach-phones-as-an-installable-pwa.md)
- Build / test / lint: `npm run build` (vite build) · `npm test` (vitest run) · `npm run lint` (eslint + svelte-check) · Prettier for formatting

## C4 — system as it is

Target baseline (nothing is built yet):

```mermaid
C4Container
    title Target containers — habit-tracker
    Person(owner, "Owner", "Tracks own habits on desktop or phone")
    System_Boundary(browser, "Browser / installed PWA") {
        Container(ui, "UI", "Svelte screens + components", "Habit list, history, habit form, 30-day strip")
        Container(domain, "Domain", "TypeScript, no framework", "Habits, schedules, day marks, streak math")
        Container(storage, "Storage adapter", "TypeScript", "Versioned JSON load/save + schema migrations")
        Container(sw, "Service worker", "vite-plugin-pwa / Workbox", "Caches the app shell for offline use")
        ContainerDb(ls, "localStorage", "Web Storage", "One versioned JSON document with habits and marks")
    }
    Rel(owner, ui, "Uses", "touch / mouse")
    Rel(ui, domain, "Calls")
    Rel(ui, storage, "Loads / saves state via")
    Rel(storage, ls, "Reads / writes JSON")
    Rel(sw, ui, "Serves cached shell")
```

## Module inventory

| Module | Path | Layers | Wired at | Responsibility |
|---|---|---|---|---|
| domain | `src/lib/domain/` *(target)* | pure TS (no Svelte, no browser APIs) | imported by screens + storage | habit types, schedule rules, day marks, streak / record calculation |
| storage | `src/lib/storage/` *(target)* | adapter | `src/main.ts` *(target)* — loads state on boot | serialize state to one localStorage key, `schemaVersion` + migrations |
| components | `src/lib/components/` *(target)* | ui primitives | imported by screens | reusable UI pieces (buttons, day cell, habit row…) |
| screens | `src/screens/` *(target)* | ui | `src/App.svelte` *(target)* — simple screen switch | one Svelte component per screen |
| app shell | `src/App.svelte`, `src/main.ts`, `src/app.css` *(target)* | entry | `index.html` *(target)* | mounts the app, holds the current screen, global CSS variables |

## Conventions (cited — the rules a new feature must match)

All citations are *(target)* — created by the scaffold tasks in `docs/features/_scaffold/tasks.json`.

- **Module wiring / registration:** no router library; `App.svelte` switches between screen components on a `screen` state value — `src/App.svelte` *(target, S1)*
- **Error handling:** domain functions are pure and return values; invalid input throws a typed `DomainError`; storage never throws to the UI — corrupt/unknown data falls back to an empty state and keeps the raw value under a backup key — `src/lib/storage/` *(target, S3)*
- **IDs:** `crypto.randomUUID()` for habit ids — `src/lib/domain/` *(target)*
- **Dates:** a calendar day is a local `YYYY-MM-DD` string, never a `Date` stored in data (day-boundary rules: roadmap D2, settled in specify)
- **Persistence / DB access:** only `src/lib/storage/` touches `localStorage`; everything else gets plain objects → [ADR-0003](adr/0003-store-data-in-localstorage-with-versioned-migrations.md)
- **Migrations:** the stored document carries `schemaVersion`; each model change adds a numbered pure function `migrateN(data) → data` in `src/lib/storage/migrations.ts` *(target, S3)*, run in order on load, each with a unit test
- **Tests:** Vitest; unit tests sit next to code as `*.test.ts`; component tests with `@testing-library/svelte` + jsdom; domain logic is covered first — `src/lib/domain/*.test.ts` *(target, S2)*
- **Inter-module communication:** direct imports only; direction `screens → components / domain / storage`, `storage → domain`; `domain` imports nothing
- **UI / styling:** scoped `<style>` in each `.svelte` file; colors, spacing and radii only through CSS variables declared in `src/app.css` *(target, S1)*, so the dark theme is a second set of values

## Datastores

| Store | Engine | Accessed via | Notes |
|---|---|---|---|
| app state | `localStorage` (one key, JSON) | `src/lib/storage/` only | ~5 MB limit — ample; cleared with site data (accepted, idea-brief §5) |

## Frontend / UI foundation

- **Component library / design system:** in-repo, `src/lib/components/` *(target)*; no third-party kit
- **Design tokens:** CSS custom properties in `src/app.css` *(target)* — color, spacing, radius, font; light values on `:root`, dark values under a theme attribute
- **Styling approach:** plain CSS scoped by Svelte; no Tailwind / CSS-in-JS → [ADR-0002](adr/0002-organize-code-as-domain-storage-components-screens.md)
- **Shared primitives:** none yet — the first feature creates them in `src/lib/components/`
- **State / data-fetching:** Svelte state in `App.svelte`, persisted through the storage adapter; no server, no fetch layer
- **Closest UI precedent:** none yet — the first screen of roadmap step 2 becomes it

## Where things live / closest precedents

- New business rule (schedule, streak, target) → `src/lib/domain/`, pure function + `*.test.ts` next to it.
- New stored field → domain type + a new `migrateN` in `src/lib/storage/migrations.ts`.
- A new screen / UI component → `src/screens/` or `src/lib/components/`, composed from existing components and CSS variables.

## Constraints & known tech-debt

- No server, no accounts: all data stays in the browser (idea-brief §5).
- Must work as an installed PWA on iOS Safari and Android Chrome; iOS installs manually via Share → Add to Home Screen.
- A PWA must be served over HTTPS to install on a phone — needs hosting (GitHub Pages planned, see scaffold S4).
- Native store apps are out for now; the web code stays wrappable with Capacitor later ([ADR-0004](adr/0004-reach-phones-as-an-installable-pwa.md)).

## Reconciliation with the authored architecture doc

No authored architecture doc; this map is the current reference.
