
# Tipping Point — Open Questions

This document tracks unresolved design and technical questions that may affect development.

Items listed here are not commitments to implement a feature. Some questions are intentionally deferred until the game can be evaluated through playtesting.

## Current Alpha Development

### HUD and Capacity Display

- [x] Complete live capacity tracking as blocks are added.
- [x] Verify that the displayed capacity multiplier and the scoring multiplier remain consistent.
- [x] Verify that the capacity display resumes tracking actual occupancy after a chain reaction ends.

### Scoreboard

- [x] Determine the basic scoreboard presentation.
- [x] Determine what information needs to be recorded beyond the player's score, if anything.
- [x] Determine whether scores need to persist between sessions.

### Menu

- [x] Determine the basic menu layout and navigation.
- [ ] Identify which game settings should be available to players and testers.

### Alpha Testing Settings

- [ ] Identify which additional gameplay variables should be configurable.
- [ ] Determine appropriate default values for exposed settings.
- [ ] Evaluate gameplay with stack freezing enabled and disabled.

---

## Gameplay and Balancing

These questions are deferred until the basic gameplay loop is ready for broader testing.

- [ ] Are additional scoring mechanics needed?
- [ ] Does the current scoring system produce the intended gameplay incentives?

---

## Physics and Player Experience

- [ ] Determine whether the current physics behavior produces a satisfying and predictable stacking experience.
- [ ] Identify any physics adjustments needed after testing on target platforms.

---

## Platform and Release

- [ ] Verify the packaged game on Windows/Linux desktop.
- [ ] Verify gamepad input, including the Steam Deck.
- [ ] Verify touchscreen input on Android.
- [ ] Identify any platform-specific usability or performance issues.

---

## Managing Open Questions

- Add questions when an unresolved issue needs to be tracked.
- Remove questions when they are answered.
- Record significant decisions in `Decision_Log.md`.
- Update the Game Design Bible or Technical Standards when an answer changes the established design or implementation conventions.
- Defer questions that are not relevant to the current development phase.

The goal is to keep unresolved issues visible without allowing them to distract from current priorities.
