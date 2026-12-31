
# Tipping Point — Decision Log

This document records significant design and technical decisions made during development.

The log is intended to preserve decisions and their rationale, not document every discussion or implementation detail.

It is also meant to be a place for LLM Assistants to check for established decisions, to prevent repeated suggestions for items that have already been established.

## Status Definitions

- **Accepted:** A decision has been made and should be treated as established.
- **Provisional:** A direction has been selected but may change as development or testing provides more information.
- **Superseded:** A previous decision has been replaced.
- **Rejected:** A suggestion or decision has been considered and decided against.

---

### DEC-001: Chain-Reaction Resolution
**Status:** Accepted

After a match is removed:
1. The remaining stack collapses.
2. The stack settles.
3. The game checks for additional matches.
4. Any resulting chain reactions are resolved before the next block is released.

### DEC-002: Scoring Formula
**Status:** Provisional

Individual match scores use the following formula:

`Match Score = Blocks Removed × Capacity Multiplier × Chain Multiplier`

The total score for a chain is the sum of its individual match scores.

### DEC-003: Capacity Multiplier
**Status:** Accepted

The capacity multiplier is based on playing-field occupancy, expressed as a percentage and rounded to the nearest whole percentage.

The multiplier is captured when a chain begins and retained throughout that chain.

### DEC-004: Chain Multiplier
**Status:** Accepted

The chain multiplier begins at ×1 and increases by one for each subsequent match in the same chain.

### DEC-005: Level Progression
**Status:** Accepted

Each level represents a certain number of blocks activated into play. Levels will progress, but the number of blocks needed to progress has not been determined. Currently testing 100 blocks.

100 blocks is NOT an established milestone, it is a benchmark being tested. Be sure that all suggestions and decsions refer to it as provisional, NOT established. STOP trying to push that it is established.

Progress is cumulative:
- Removing blocks does not reverse progress.
- Advancing a level resets the per-level counter.
- The cumulative block count is preserved.
- Level advancement does not end the game.

### DEC-006: Difficulty Progression
**Status:** Accepted

Advancing levels automatically changes gameplay difficulty.

Proposed changes are:
- block terminal velocity
- number of block colors
- number of sets drafted by the spawning pool
- how much blocks explode on set removal

### DEC-007: Cumulative Alignment Errors
**Status:** Accepted

Small placement errors may become increasingly significant when building multiple columns side by side. 

---

## Updating This Log

Add entries when a significant decision is made.

Do not add every implementation task or minor adjustment. Update an existing entry when a decision changes, and mark the previous entry as superseded when appropriate.
