Purpose: Preserve why important decisions were made.  
  
## Contents  
- Significant design and technical decisions  
- Alternatives considered  
- Reasoning
- Consequences  
- Superseded or reversed decisions
- This is historical documentation, not a list of binding requirements.

This document is intended to be a record of historical decisions: What I decided at a particular point in time.  It is not a list of current requirements: What I currently intend the project to be. That is found in the Game Design Bible. This describes current and past decisions and why they were tried, the Game Design Bible describes the desired final product.
## Status Definitions

- **Current:** Decision is currently in effect. Does not mean that it has actually been implemented. Implementation may still be pending, but it is the current direction the project is heading.
- **Superseded:** Replaced by a later decision.
- **Reversed:** Decision was explicitly abandoned.

---

### DEC-001: Target Platforms

**Status:** Current

The intended platforms are:

- Windows/Linux desktop
- Android
- Steam Deck

### DEC-002: Chain-Reaction Resolution
**Status:** Current

After a match is removed:
1. The remaining stack collapses.
2. The stack settles and freezes.
3. The game checks for additional matches.
4. Any resulting chain reactions are resolved before the next block is released.

### DEC-003: Scoring Formula
**Status:** Current

Individual match scores use the following formula:

`Match Score = Blocks Removed × Capacity Multiplier × Chain Multiplier`

The total score for a chain is the sum of its individual match scores.

### DEC-004: Capacity Multiplier
**Status:** Current

The capacity multiplier is based on playing-field occupancy, expressed as a percentage and rounded to the nearest whole percentage.

The multiplier is captured when a chain begins and retained throughout that chain.

### DEC-005: Chain Multiplier
**Status:** Current

The chain multiplier begins at ×1 and increases by one for each subsequent match in the same chain.

### DEC-006: Level Progression
**Status:** Current

Each level represents a certain number of blocks activated into play. Levels will progress, but the number of blocks needed to progress has not been determined. Currently testing 100 blocks.

Progress is cumulative:
- Removing blocks does not reverse progress.
- Advancing a level resets the per-level counter.
- The cumulative block count is preserved.
- Level advancement does not end the game.

### DEC-007: Difficulty Progression
**Status:** Current

Advancing levels automatically changes gameplay difficulty.

Proposed changes are:
- block terminal velocity
- number of block colors
- number of sets drafted by the spawning pool
- how much blocks explode on set removal

### DEC-008: Cumulative Alignment Errors
**Status:** Current

Small placement errors may become increasingly significant when building multiple columns side by side. 

### DEC-009: Stack Freezing as a Configurable Test Setting

**Status:** Current

The Alpha testing settings will expose whether stack freezing is enabled. This will allow testing with and without the existing freeze behavior.

---

## Updating This Log

Add entries when a significant decision is made.

Do not add every implementation task or minor adjustment. Update an existing entry when a decision changes, and mark the previous entry as superseded when appropriate.

.gitignore test