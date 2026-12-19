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
Desired outcome: a "maximally simple" habit tracker (owner-reported) where the user can:

- track **quantitative** habits (a number per day) and **qualitative** habits (done / not done);
- see a summary of **how many days in a row** a habit was kept (a streak); for a quantitative
  habit the daily target is optional — with a target, a day counts when the value reaches it;
  without one, any value above 0 counts (owner-decided);
- schedule a habit **every day or on chosen weekdays**; the streak counts only scheduled days,
  so an unscheduled day does not break it (owner-decided);
- set **reminders**: at most one reminder time per habit, firing only on its scheduled days
  (owner-decided);
- mark or correct **any past day** from a history view; the streak is recalculated
  (owner-decided);
- use a minimal, user-friendly interface.

Also in the first version (owner-decided, chosen from a list of four extras — all four picked):
longest streak (record) next to the current streak; charts and statistics; a color and icon per
habit; dark theme alongside light.

The Android app "Simple Tracker" that the owner used is the reference for the feel, not a
product to copy one-to-one (owner-reported; the exact app was not inspected — see §6).

## 3. Users

The owner, as the person tracking their own habits and as the developer learning by building
it (owner-reported). No other user groups established.

## 4. Why now

No external trigger: it is a self-chosen training project (owner-reported).

## 5. Out of scope

Constraints (owner-decided):

- **Platform:** a cross-platform mobile app (one codebase for Android and iPhone). The specific
  framework is not chosen — that belongs to design.
- **Data:** stored only on the phone (owner-decided).

Exclusions (owner-decided):

- No user accounts, no server, no cloud sync — keeps the project "maximally simple". Accepted
  consequence: data is lost if the phone is lost or the app is removed.

## 6. Risks

1. **Scope vs. "maximally simple" (weakest point; assumption).** The first version now has
   two habit types, optional targets, weekday schedules, per-habit reminders, editable history,
   current + record streaks, charts/statistics, colors/icons and a dark theme. For a solo
   learning project the main risk is not finishing. Charts/statistics is the largest single
   extra. Reversible: it can be built as a later step without changing the core.
2. **Reminders on both platforms (unknown).** Scheduled local notifications behave differently
   on Android and iPhone (permissions, OS limits on how many can be pending). Not verified;
   affects design, not the decision to build. Check during design.
3. **Data loss (accepted by owner).** Phone-only storage means losing the phone loses the history.
4. **Reference app not inspected.** "Simple Tracker" was not looked up; several Android apps
   have similar names. Nothing in this brief depends on its exact features.

Evidence ledger:

| Claim / question | Class | Source / origin | Finding / limit |
|---|---|---|---|
| Learning project, no external trigger | owner-reported | conversation, 2026-12-19 | — |
| Feature list and rules in §2, §5 | owner-reported (decisions) | conversation, answers to questions 3–9 | — |
| Reference app's features | unknown | — | not inspected; not needed for the decisions |
| Notification limits per platform | unknown | — | to verify in design |
| Scope risk | assumption | interviewer's inline judgment | no independent critique run (low-stakes, reversible, personal project) |

## 7. Recommendation

Build a cross-platform mobile habit tracker with phone-only storage, delivered in increments
rather than as one big feature (owner-accepted, 2026-12-19). Suggested order, to be settled in
the roadmap:

1. Habits (quantitative/qualitative, optional target, schedule) + marking today + current streak.
2. History view with editing past days + record streak.
3. Per-habit reminders.
4. Colors/icons + dark theme.
5. Charts and statistics.

Intended result: a usable tracker after step 1, each later step adding one visible capability.
Tradeoff: a roadmap step costs a little planning up front but keeps a finished app in hand at
every stage. Rejected alternative: one spec for everything — large for a solo learning project,
and nothing usable until it is all done.

Outcome: ready-for-roadmap

Next action: break the idea into steps with `/sdd:roadmap`.

## 8. Open questions

| Question | Consequence | Blocking? | Verification action | Owner |
|---|---|---|---|---|
| Which statistics/charts exactly? | sizes the charts step | nonblocking | decide in specify for that step | Angelina |
| When does a "day" end for the streak (midnight local time, time-zone changes)? | edge cases in streak counting | nonblocking | settle in specify | Angelina |
| Notification behavior/limits on Android vs iPhone | reminder design | nonblocking | check platform docs in design | unassigned |
