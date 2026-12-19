---
status: Accepted
owner: "Architect (project owner)"
reviewers: []
updated_at: "2026-12-19"
feature_size: "n/a (foundation)"
ticket: "survey greenfield foundation"
---

# 0004 — Reach phones as an installable PWA

- **Status:** Accepted
- **Date:** 2026-12-19
- **Deciders:** project owner + Claude (survey foundation session)

## Context

The brief fixed a browser web app with mobile deferred (idea-brief §5). In the foundation session the owner asked to also cover iOS and Android, on a Windows machine with no Mac.

## Decision drivers

- Owner wants the tracker on iOS and Android phones
- Development machine is Windows — native iOS builds need a Mac with Xcode
- Keep the training project small; avoid a second codebase

## Considered options

1. **PWA** — the same web app, installable to the home screen, works offline; a manifest + service worker.
2. **Native wrapper (Capacitor)** — real iOS/Android apps from the same code; needs Android Studio, a Mac for iOS, store accounts.
3. **Separate mobile stack (React Native / Flutter)** — effectively a rewrite.
4. **Web only, as in the brief** — no phone install.

## Decision outcome

**Chosen:** PWA via `vite-plugin-pwa`, hosted on GitHub Pages over HTTPS. It covers both phones with almost no extra code and no Mac, and keeps Capacitor open for later.

## Consequences

**Positive**
- One codebase for desktop, Android and iOS; offline use.

**Negative**
- Not in the App Store / Google Play; iOS install is manual (Share → Add to Home Screen).
- Requires HTTPS hosting, so the repo must be public for free GitHub Pages.

**Neutral**
- Wrapping with Capacitor later reuses all web code.

## Links

- Brief: [[../idea-brief.md]]
- Architecture map: [[../architecture-map.md]]
