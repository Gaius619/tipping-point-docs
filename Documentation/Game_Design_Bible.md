
# Game Design Bible
The Game Design Bible is not a developmental roadmap, it describes the goals for the game in it's completed state. It is not a living document, and should not be changed unless the vision for the game changes.

## Overview

**Title:** Tipping Point  
**Genre:** Physics-Based Block Matching / Push Your Luck  
**Target Platforms:** Windows, Linux, Android, Steam Deck

**Concept:** Tipping Point is a physics-based block-stacking and matching game. Players build increasingly tall stacks of blocks, balancing the risk of creating matches against the rewards of clearing large portions of the playing field. The further players push their stacks, the greater the potential score—and the greater the challenge when the stacks collapse.

**Intended Player Experience:** For centuries, and across cultures, children have enjoyed stacking evenly shaped blocks as high as possible, then knocking them down. There is an innate pleasure in seeing how far a structure can be pushed before it becomes unstable, followed by the excitement of watching it come crashing down. Tipping Point captures that experience through a game of careful placement, calculated risk, and chaotic physical interactions.

## Design Goals and Principles

Tipping Point is a block-stacking and matching game built around physics rather than a traditional grid. Blocks are placed freely, and imperfect placement has consequences. Small alignment errors accumulate as stacks grow, making precision and planning important.

Building tall towers is only part of the challenge. Players must also create matches that clear blocks from the playing field. Removing blocks causes the remaining structures to collapse, potentially creating additional matches and chain reactions. Successful play involves balancing the desire to build large stacks against the difficulty of managing the resulting collapse.

Gameplay emphasizes skill and strategy over randomness. Random block selection introduces uncertainty, but player decisions about placement, timing, and risk determine the outcome.

Tipping Point is not a traditional grid-based falling-block puzzle. Its identity comes from free placement, physical interaction, cumulative alignment errors, and the unpredictable results of collapsing structures.

## Core Gameplay

The spawning pool drafts a specified number of sets of blocks. The spawner selects one block at random from the available pool and releases it into the playing field.

The player controls the active block as it falls, moving it horizontally to position it over the existing stack. The player can also use a soft drop to increase its falling speed.

When the block comes to rest, it joins the settled stack. The game evaluates the stack for matches. A match consists of a qualifying group of same-color blocks in contact with one another.

All qualifying matches are removed together. The remaining blocks are released and allowed to collapse under physics. Once the stack settles, the game evaluates it again for additional matches.

This process repeats until no further matches are found. The next block is then selected from the spawning pool and released.

A game ends when a block comes to rest outside the playable area.

## Playing Field and Physics

The playing field is a rectangular area containing the block stack. Blocks are 24 × 24 pixels.

Blocks are physical bodies that interact through collisions and gravity. They are not placed on a grid and do not snap into predetermined positions. Blocks can settle slightly off-center, allowing placement errors to accumulate and affect the alignment of neighboring stacks.

The player controls the active block's horizontal movement while it falls. Once the player stops applying directional input, the block stops moving horizontally. Soft drop increases its falling speed.

Blocks are frictionless while under player control. Their movement and settling behavior are governed by the physics simulation.

When a block settles, it becomes part of the stack. The game evaluates the stack for matches and removes all matches simultaneously. This prevents the removal of one match from disturbing other matches that were formed at the same time.

After all qualifying matches are removed, the remaining stack collapses. Once it settles again, the game repeats the matching evaluation.

This cycle continues until no matches remain.

## Block Types and Matching Rules

Blocks have distinct colors. A qualifying group consists of a specified number of blocks of the same color touching, or nearly touching, along a horizontal or vertical face.

Blocks of different colors do not form matches with one another.

All qualifying groups are removed simultaneously. Blocks that are not part of a qualifying group remain in the playing field and are allowed to tumble, fall, and settle as the stack collapses.

The number of available block colors increases as gameplay progresses through higher levels.

## Scoring

The scoring formula is:

**Match Score = Blocks Removed × Capacity Multiplier × Chain Multiplier**

**Blocks Removed** is the number of blocks removed in an individual match. A qualifying match contains at least four blocks, with no upper limit.

**Capacity Multiplier** rewards players for building large stacks before creating a match. It is based on the percentage of the playing field occupied by blocks when the first match in a chain begins. The multiplier remains fixed throughout that chain.

**Chain Multiplier** rewards matches created by the collapse of previous matches. The first match in a chain receives a multiplier of ×1, the second receives ×2, the third receives ×3, and so on.

Each match is scored independently. The total score earned from a chain is the sum of its individual match scores.

The scoring system rewards players for taking risks by building large stacks and creating opportunities for multiple matches.

## Progression

Players advance through levels by activating blocks into play.

Each level represents a number of activated blocks. Progress is cumulative and is based on the number of blocks activated, not the number of blocks remaining in the playing field.

Removing blocks does not reverse progress. When a level is completed, the per-level progress counter resets and the next level begins.

Higher levels increase the difficulty of the game. Difficulty increases through changes such as:

- Increasing the terminal velocity of falling blocks.
- Introducing additional block colors.
- Increasing the number of block sets drafted into the spawning pool.

Level advancement does not end the game. A run continues until a block cannot come to rest inside the playing field.

## Game Modes and Game States

Tipping Point features a single primary game mode focused on stacking, matching, and managing collapsing structures.

A player can start a new game, pause an active game, resume play, or return to the main menu.

Pausing suspends gameplay and obscures the playing field so that the player cannot study the board while the game is paused.

A game ends when a block comes to rest outside the playing area. The Game Over screen displays the final score and the high-score list.

The game maintains a local top-ten high-score table. Each entry records the player's initials, score, and date. Players enter their initials only when their score qualifies for the table.

## User Interface and Player Feedback

During gameplay, the interface displays:

- Current score.
- Current level.
- Progress toward the next level.
- Playing-field capacity multiplier.
- Chain multiplier while matches are being resolved.

The main menu provides access to:

- Start Game.
- Settings.
- Debug Menu.
- Quit.

The pause menu provides access to resume gameplay, settings, and returning to the main menu.

The Game Over screen displays the final score and the high-score table. When a score qualifies for the table, the player is prompted to enter three initials.

The interface communicates important gameplay information without obscuring the playing field during active play.

## Controls and Input

Tipping Point supports keyboard, gamepad, and touchscreen input.

The player moves the active block horizontally and controls its falling speed. Input is handled through the game's action system so that the same gameplay actions are available across supported control methods.

The Escape key pauses active gameplay and opens the pause menu. It also returns from the Settings and Debug screens to the preceding menu. The Resume control returns to active gameplay.

## Settings and Customization

Player-facing settings provide controls for audio levels and display options, including fullscreen and windowed modes.

The Debug Menu provides access to gameplay variables used to tune and evaluate the physics and matching systems.

Debug settings include:

- The allowable gap between blocks for matching purposes.
- The maximum angular difference between neighboring blocks for matching purposes.
- Whether settled stacks freeze during match evaluation.
- The strength of attraction between blocks, including the additional attraction between blocks of the same color.
- Other adjustable physics and gameplay parameters used for testing and balancing.

The Debug Menu is a development and testing utility rather than a primary game mode.

## Design Boundaries

Tipping Point's defining characteristics are free block placement, physics-driven stacking, matching based on physical contact, and chain reactions caused by collapsing structures.

Future additions will preserve those characteristics. New mechanics will complement the existing gameplay rather than turn the game into a conventional grid-based puzzle.
