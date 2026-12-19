---
status: living
updated_at: "2026-12-19"
---

# Roadmap — habit-tracker

> **A decomposition, not a promise.** The overall idea broken into incremental steps: what each
> step is, where it comes from, how big it is — or that nobody has looked at it yet — and in which
> order, and parallel lanes, we walk them. **No dates** (except shipped history), **no scores** —
> order is the prioritization. The *solution* for any step lives in its `docs/features/<slug>/`
> spec, not here.

## Destination

A browser-only habit tracker where the owner logs quantitative and yes/no habits on their own schedule, sees current and record streaks, corrects any past day, reads a 30-day strip per habit, and personalizes habits with colors, icons and a dark theme — all stored on their own device.

## Steps

| # | Step | Source | Size | Status |
|---|---|---|:---:|---|
| 1 | Project skeleton — an empty web app that builds, runs in the browser and has a green smoke test | `docs/idea-brief.md` §5 Out of scope (Platform: web app) | S | idea |
| 2 | Habits + mark today + current streak — create quantitative (optional target) and yes/no habits, scheduled daily or on chosen weekdays, mark today, see the current streak | `docs/idea-brief.md` §2 Problem; §7 Recommendation (step 1) | S | idea |
| 3 | History + record streak — open any past day, mark or correct it, streaks recalculate, longest streak shown | `docs/idea-brief.md` §2 Problem; §7 Recommendation (step 2) | S | idea |
| 4 | 30-day strip — one square per day, filled for kept days, brighter for higher quantitative values | `docs/idea-brief.md` §2 Problem; §7 Recommendation (step 3) | XS | idea |
| 5 | Colors, icons + dark theme — pick a color and icon per habit, switch light/dark | `docs/idea-brief.md` §2 Problem; §7 Recommendation (step 4) | S | idea |

## Not yet specified

Nothing yet — every step above could be stated precisely in this pass.

| Area | What we'd have to learn | Blocks | How it gets sharpened |
|---|---|:---:|---|
| — | — | — | — |

## Out of scope

- User accounts, server, cloud sync — data stays in the browser by choice; loss on clearing site data is accepted.
- Reminders / notifications — unreliable in a browser with the tab closed; they return with a future mobile version.
- Charts beyond the 30-day strip (percentages, line/bar charts) — kept "maximally simple".
- A mobile app — deferred for this training version; may return later.

## Open decisions

| # | Question | Type | Owner | Blocks |
|---|---|:---:|:---:|:---:|
| D1 | Which web framework / stack does the skeleton use? | grilling | human | 1 |
| D2 | When does a "day" end for streak counting — local midnight, and what happens on a time-zone change? | grilling | human | 2 |
| D3 | What does the 30-day strip's brightness scale against for quantitative habits — the target, or the habit's own maximum? | grilling | human | 4 |

## Decisions so far

- Web app in the browser, browser-only storage, no accounts → [`docs/idea-brief.md` §5](idea-brief.md#5-out-of-scope)
- Deliver in increments, a usable tracker after the first feature step → [`docs/idea-brief.md` §7](idea-brief.md#7-recommendation)
- Streak counts only scheduled days; quantitative day counts at target, or any value > 0 without one → [`docs/idea-brief.md` §2](idea-brief.md#2-problem)
- Step list and wave order confirmed by the owner in the roadmap review → this file

## Dependency graph

```mermaid
flowchart LR
  s1["1 · Project skeleton"] -->|nothing to build into without a skeleton| s2["2 · Habits + today + streak"]
  s2 -->|edits the daily entries and streak logic step 2 creates| s3["3 · History + record"]
  s2 -->|reads the daily entries data model| s4["4 · 30-day strip"]
  s2 -->|color/icon are new fields on the habit model and form| s5["5 · Colors, icons + theme"]
```

## Execution path

| Wave | Steps | Zone per step (why parallel-safe) | Unlocks |
|:---:|---|---|---|
| 1 | 1 | project root, build + test harness (new) | 2 |
| 2 | 2 | habit model + storage + today list (new) | 3, 4, 5 |
| 3 | 3 ∥ 4 | 3: history screen (new) · 4: strip component in the habit list (new) — disjoint UI zones, both only read the step-2 model | 5 |
| 4 | 5 | habit form + model fields + global theme styles (new) — touches every screen, so it runs alone after 3 and 4 | — |

## Shipped

| Step | Shipped | Link |
|---|---|---|
| — | — | — |
