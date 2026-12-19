---
status: Draft
owner: "Angelina"
updated_at: "2026-12-19"
depth: "medium"
---

# Idea brief — habit-tracker

## 1. Raw idea

> Я використовувала в Android додаток Simple Tracker. От такий і хочу зробити.

## 2. Problem

The goal is a learning project, not a fix for a gap in an existing product (owner-reported).
Desired outcome: a "maximally simple" habit tracker, buildable in about a couple of hours
(owner-reported), where the user can:

- track **quantitative** habits (a number per day) and **qualitative** habits (done / not done);
- see **how many days in a row** a habit was kept (current streak) and the **longest streak**
  (record); for a quantitative habit the daily target is optional — with a target, a day counts
  when the value reaches it; without one, any value above 0 counts (owner-decided);
- schedule a habit **every day or on chosen weekdays**; the streak counts only scheduled days,
  so an unscheduled day does not break it (owner-decided);
- mark or correct **any past day** from a history view; the streaks are recalculated
  (owner-decided);
- see the **simplest possible chart**: a strip of the last 30 days, one square per day, filled
  for kept days; for quantitative habits, brighter where the value is higher (owner-decided);
- give each habit a color and icon; use a dark theme alongside light (owner-decided);
- use a minimal, user-friendly interface.

The Android app "Simple Tracker" that the owner used is the reference for the feel, not a
product to copy one-to-one (owner-reported; the exact app was not inspected — see §6).

## 3. Users

The owner, as the person tracking their own habits and as the developer learning by building
it (owner-reported). No other user groups established.

## 4. Why now

No external trigger: it is a self-chosen training project (owner-reported).

## 5. Out of scope

Constraints (owner-decided):

- **Platform:** a web app in the browser, for now (2026-12-19; replaces the earlier choice of a
  cross-platform mobile app, which may return later). The specific framework is not chosen.
- **Data:** stored only on the user's device (in the browser), no server.
- **Time budget:** buildable in "a couple of hours" (owner-reported target).

Exclusions (owner-decided):

- No user accounts, no server, no cloud sync. Accepted consequence: data is lost if the browser
  data is cleared or the device is lost.
- **No reminders** in the web version: browser notifications are unreliable when the tab is
  closed. They come back with a future mobile version.
- No charts beyond the 30-day strip (no percentages, no line/bar charts).

## 6. Risks

1. **Time budget vs. remaining scope (weakest point; assumption).** "A couple of hours" was
   stated as a target, while weekday schedules, a separate history view for any past day, and
   colors/icons + dark theme stayed in. The owner was offered "daily habits only" and "one
   screen with a 7-day grid instead of a history view" and kept the fuller versions. Expect the
   first build to take longer than two hours, or to land in steps (see §7). Reversible.
2. **Data loss (accepted by owner).** Browser-only storage is lost if site data is cleared.
3. **Reference app not inspected.** "Simple Tracker" was not looked up; several Android apps
   have similar names. Nothing in this brief depends on its exact features.

Evidence ledger:

| Claim / question | Class | Source / origin | Finding / limit |
|---|---|---|---|
| Learning project, no external trigger | owner-reported | conversation, 2026-12-19 | — |
| Feature list, rules and exclusions in §2, §5 | owner-reported (decisions) | conversation, answers to questions 3–10 and the follow-up simplification choice | — |
| Browser notifications unreliable with the tab closed | assumption | interviewer's general knowledge, not verified against a source | moot now: reminders excluded |
| Reference app's features | unknown | — | not inspected; not needed for the decisions |
| Time-budget risk | assumption | interviewer's inline judgment | no independent critique run (low-stakes, reversible, personal project) |

## 7. Recommendation

Build a web habit tracker with browser-only storage, delivered in increments (owner-accepted,
2026-12-19; reaffirmed after the switch to web). Suggested order, to be settled in the roadmap:

1. Habits (quantitative/qualitative, optional target, schedule) + marking today + current streak.
2. History view with editing past days + record streak.
3. 30-day strip chart.
4. Colors/icons + dark theme.

Intended result: a usable tracker after step 1 — the part that fits the "couple of hours"
target — with each later step adding one visible capability.
Tradeoff: a little planning up front, but a working app in hand at every stage.
Rejected alternatives: one spec for everything (owner chose steps); a mobile app now (deferred
for the training version).

Outcome: ready-for-roadmap

Next action: break the idea into steps with `/sdd:roadmap`.

## 8. Open questions

| Question | Consequence | Blocking? | Verification action | Owner |
|---|---|---|---|---|
| When does a "day" end for the streak (midnight local time, time-zone changes)? | edge cases in streak counting | nonblocking | settle in specify | Angelina |
| Which earlier habit values does the 30-day strip's brightness scale against (target, or the habit's own maximum)? | how the chart looks for quantitative habits | nonblocking | settle in specify for the chart step | Angelina |
