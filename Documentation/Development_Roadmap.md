# Tipping Point — Development Roadmap
The Development Roadmap is a living document, describing the current state of Tipping Point. It is not a game design bible, rather it is a reference showing what has been implemented, is currently being implemented, and is being worked on next. Just because a feature is added in the developmental roadmap, it does not mean it will remain in the final game. It should be updated regularly to accurately describe the current state of development. Any lists should be unordered, so items can be freely moved between the different status headings.

## Current Status

**Current phase:** Alpha development

The core gameplay loop is implemented. Current development is focused on completing the HUD, adding basic game management features, and preparing an Alpha build for testing.

*Status below reflects the project update of December 28, 2026, and should be revised as work progresses.*

---

## Alpha Objectives

Deliver a playable build with:

- [x] The complete matching and chain-reaction gameplay loop.
- [x] Functional scoring and level progression.
- [x] A working HUD.
- [x] Basic menu and scoreboard.
- [ ] A small set of configurable gameplay settings.
- [ ] A packaged build that can be tested outside the editor.

The goal is to have a functional game that can be played and evaluated, not a finished or fully balanced release.

---

## Completed

### Control
- Horizontal control of dropping blocks
- Soft Drop implemented

### Block Matching and Chain Reactions

- Block contact detection, including rotated blocks.
- Connected same-color group detection.
- Match removal.
- Full-stack collapse after matches.
- Global settling and refreezing.
- Repeated match scans and chain-reaction resolution.
- Next-block release only after the chain-reaction cycle completes.

### Scoring

Scoring uses three factors:

- Number of blocks removed.
- Capacity multiplier.
- Chain multiplier.

**Formula:**

`Match Score = Blocks Removed × Capacity Multiplier × Chain Multiplier`

The capacity multiplier is based on playing-field occupancy, rounded to the nearest whole percentage. It is captured for a chain and retained throughout that chain.

The chain multiplier starts at ×1 and increases by one for each subsequent match. Each match is scored separately, and the chain score is the sum of its matches.

### Level Progression

- Each level represents 100 blocks activated into play.
- Progress counts cumulative blocks activated, not current field occupancy.
- Clearing blocks does not reverse progress.
- Advancing a level resets the per-level counter while preserving the cumulative total.
- Level advancement does not currently trigger automatic difficulty changes.

### HUD — Initial Implementation

The HUD is a separate scene and includes:

- Score.
- Level.
- Per-level block progress.
- Chain multiplier.
- Vertical capacity bar.

### HUD and Capacity Display

The capacity display has been completed and behaves as follows:

1. Fills as blocks are added to the playing field.
2. During a chain reaction, never decreases the displayed capacity multiplier.
3. After the stack settles and the chain ends, resumes tracking actual occupancy, including decreases.

### Basic Menu

- Provide a starting point for the game.
- Include the necessary entry points for starting and configuring a game.
- Update the game to load menu.tscn first, and have main.tscn called from the menu.
- Basic Menu Navigation: settings and debug screens work with back navigation
- Pause Menu: Escape pauses the game and displays the menu
- Resume: Resume button and escape both returen to gameplay
- Display settings: Fullscreen and Windowed controls are implemented

### Basic Scoreboard

- Record player scores.
  - logs top 10 scores, sorted highest to lowest
- Display recorded scores.
  - shows score, player initials and date.
- Keep the initial implementation simple.

---

## Current Work

### Debug Menu and options
- Expose the adjustable variables to controls on the debug menu
- Allow stack freezing to be turned on/off via control in debug.
- Fix the Pause menu so that it obscures the playing field.

---

## Next Priorities

### Block Behavior
- Add a slight attraction between blocks so they tend to stay together during collapses. The attraction should be slightly greater among blocks of the same color.
- Block friction should not apply during player control, only during the stack collapse. Blocks that are being controlled by the player should be frictionless and not subject to the block attraction.
- Allow blocks to explode on removal by an adjustable variable.

### Spawn Pool Behavior
- The pool visualizer should display colors in a set order, not the order in which the blocks will be selected.

### Alpha Build

- Package the game.
- Test the packaged build rather than relying exclusively on editor runs.
- Check desktop and handheld/mobile input paths.
- Identify gameplay and usability problems.

---

## Deferred

The following work is outside the immediate Alpha priorities:

- Automatic difficulty progression.
- Additional scoring mechanics.
- Advanced scoreboard features.
- Performance optimization beyond issues identified during testing.

These can be reconsidered after the basic Alpha experience is playable and testable.

---
