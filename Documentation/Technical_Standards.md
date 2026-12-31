# Tipping Point — Technical Standards

## 1. Purpose

This document defines the technical standards and development practices for **Tipping Point**.

Its purpose is to promote consistency, maintainability, and reliable behavior across the project's supported platforms. It should provide enough guidance to keep development organized without imposing unnecessary architecture or restricting future design decisions.

This document describes how the project is built and maintained. Intended gameplay behavior belongs in the [Game Design Bible](Game_Design_Bible.md), while current tasks and development priorities belong in the [Development Roadmap](Development_Roadmap.md).

### 1.1 Status of Standards

Technical guidance should be understood in one of three ways:

- **Established:** A decision or convention that has been explicitly adopted.
- **Current implementation:** An accurate description of how the project presently works, but not necessarily a permanent requirement.
- **Proposed:** A recommendation for future consistency that has not yet been formally adopted.

A proposed convention does not become an established standard without approval.

---

## 2. Development Environment

### 2.1 Engine and Language

- **Game engine:** Godot 4.6
- **Scripting language:** GDScript
- **Version control:** Git

The project should use Godot features and GDScript syntax compatible with its established engine version.

### 2.2 Target Platforms

The intended platforms are:

- Windows desktop
- Linux desktop
- Android
- Steam Deck

Development decisions should account for these platforms where practical.

Features should not be assumed to work identically across all platforms. Platform-specific behavior, limitations, and input differences should be tested rather than assumed.

### 2.3 Platform Compatibility

- Prefer Godot's built-in cross-platform functionality over platform-specific implementations when practical.
- Avoid unnecessary dependencies on operating-system-specific behavior.
- Identify platform-specific code or configuration when it is required.
- Test packaged builds on target platforms; successful operation in the editor does not establish compatibility.

---

## 3. Coding Conventions

### 3.1 Indentation and Formatting

**Established standard:**

- Use tabs for indentation, not spaces.

Maintain consistent formatting within existing files. Avoid unrelated formatting changes when modifying code.

### 3.2 Naming Conventions

Use consistent, descriptive names for scripts, scenes, nodes, variables, functions, and signals.

Avoid abbreviations unless they are widely understood or already established in the project.

Specific naming conventions should be standardized as the project develops. Existing project conventions should be reviewed before introducing a new one.

### 3.3 Code Organization

- Keep scripts focused on clearly defined responsibilities.
- Avoid duplicating logic when a shared implementation is practical.
- Prefer straightforward solutions over unnecessary abstraction.
- Keep gameplay logic separate from presentation and interface behavior where practical.
- Avoid introducing additional systems or dependencies without a clear need.

### 3.4 Comments and Documentation

Comments should explain intent, non-obvious behavior, or important implementation details.

Avoid comments that simply restate what the code already makes obvious.

Document unusual behavior, workarounds, and important dependencies where future maintenance would otherwise be difficult.

---

## 4. Project Architecture

### 4.1 General Principles

The project should favor a modular structure that allows individual systems to be developed, tested, and maintained without creating unnecessary dependencies between them.

Architecture should follow actual project requirements rather than introducing patterns simply because they are available.

### 4.2 Scenes and Scripts

Scenes and scripts should have clear responsibilities.

When adding or modifying a system:

- Inspect the existing scene and script structure first.
- Follow established patterns where they remain appropriate.
- Avoid duplicating functionality already provided by another system.
- Avoid creating unnecessary global state or tightly coupled dependencies.
- Keep scene and script responsibilities understandable.

The specific scene hierarchy, script organization, and division of responsibilities should be documented as the architecture develops.

### 4.3 Communication Between Systems

Use Godot's available communication mechanisms, such as signals, where appropriate.

Systems should avoid depending directly on unrelated implementation details when a simpler, less coupled interaction is possible.

The appropriate balance between direct references, signals, and shared state should be determined by actual project needs.

### 4.4 Global State and Autoloads

Global state and autoloads should be used deliberately.

Do not make a variable or system global merely for convenience. Prefer keeping ownership of data with the system responsible for it unless multiple systems genuinely need shared access.

Any significant global systems should be documented as they are introduced.

---

## 5. Physics and Gameplay Implementation

### 5.1 Physics-Based Gameplay

Physics is a central component of Tipping Point.

Physics-related code must account for Godot's physics processing and collision systems. Changes to physics behavior should use appropriate physics APIs and processing methods rather than relying on potentially unsafe direct manipulation during physics calculations.

### 5.2 Gameplay Logic and Physics

Keep gameplay rules distinct from the underlying physics simulation where practical.

For example, gameplay systems may determine whether blocks match, when blocks should be removed, and when a chain reaction has finished. The physics system is responsible for the resulting physical movement and collision behavior.

The distinction should remain clear enough that changes to gameplay rules do not unnecessarily destabilize the physics implementation.

### 5.3 Physics Testing

Changes to physics behavior should be tested under more than one arrangement or operating condition.

Testing should account for:

- Block contact and collision.
- Rotated blocks.
- Stacking and settling.
- Multiple blocks interacting.
- Match removal and subsequent movement.
- Repeated interactions and chain reactions.
- Cumulative alignment error when building multiple columns.

Cumulative alignment errors are a desired outcome of the game. The desire is that imprecise placement in one block will affect additional stacks.

### 5.4 Physics Regression

The existing matching and chain-reaction system has been implemented and verified.

It includes:

- Block contact detection, including rotated blocks.
- Connected same-color group detection.
- Match removal.
- Full-stack collapse after matches.
- Global settling and refreezing.
- Repeated match scans and chain-reaction resolution.
- Delayed release of the next block until the chain-reaction cycle completes.

Changes to these systems should be made in response to specific bugs, regressions, or approved design changes. Avoid rewriting functioning systems without a demonstrated reason.

---

## 6. Input Handling

### 6.1 Input System

**Established standard:**

Use Godot's Input Map and named input actions for cross-platform controls.

The intended control methods are:

- Keyboard
- Gamepad
- Touchscreen

Gameplay code should respond to input actions rather than relying unnecessarily on specific physical keys or buttons.

### 6.2 Platform-Specific Input

Input behavior should be appropriate to the device.

- Keyboard controls should work on desktop platforms.
- Gamepad controls should be supported where applicable, including Steam Deck.
- Touch controls should be supported on Android.

Do not assume that a control scheme that works on one platform will automatically provide a usable experience on another.

### 6.3 Input and Gameplay Separation

Input handling should translate player actions into gameplay commands.

Where practical, gameplay systems should not need to know whether a command originated from a keyboard, gamepad, or touchscreen.

---

## 7. User Interface and Presentation

### 7.1 UI Organization

Interface elements should be organized so that presentation can be maintained independently of core gameplay logic where practical.

The HUD is currently implemented as a separate scene.

New interface elements should follow the existing organization unless there is a clear reason to change it.

### 7.2 Display and Gameplay State

The interface should reflect authoritative gameplay state rather than independently calculating or maintaining competing versions of gameplay values.

Where timing or transitional behavior affects what is displayed, that behavior should be explicitly defined and tested.

---

## 8. Testing and Debugging

### 8.1 General Testing

Changes should be tested in the Godot editor during development.

Testing should confirm that:
- The intended behavior works.
- Related functionality continues to work.
- No relevant errors or warnings have been introduced.

Testing should be proportional to the scope and potential impact of the change.

### 8.2 Focused Testing

When modifying an existing system:
1. Identify the behavior being changed.
2. Consider other systems that depend on it.
3. Test the intended change.
4. Check for obvious regressions in related functionality.

Testing should focus on realistic use and known problem areas rather than attempting to anticipate every possible condition.

### 8.3 Debugging

Use Godot's debugging and diagnostic tools to identify the source of problems.

Prefer correcting the underlying cause rather than adding workarounds that conceal symptoms.

Temporary debugging code should be removed or clearly identified when the work is complete.

### 8.4 Completion Criteria

A feature can be considered complete when:
- The intended functionality has been implemented.
- It works under normal operating conditions.
- Relevant errors have been resolved.
- Obvious problems with related functionality have been addressed.
- Necessary documentation has been updated.

Completion does not require exhaustive testing or proof that every possible edge case has been handled. Additional issues can be identified and addressed through Alpha testing.

### 8.5 Alpha Testing Philosophy

The immediate goal is to produce a functional Alpha build that can be played and evaluated by testers.

Development testing should establish that features work as intended under normal conditions and that major known problems have been addressed. It is not intended to establish that the game is fully tested, balanced, or ready for final release.

Avoid spending disproportionate time testing for hypothetical problems or attempting to eliminate every possible edge case before releasing the Alpha.

Where appropriate, allow testers to explore gameplay, identify unexpected behavior, and report problems. Their feedback should help guide subsequent development and testing priorities.

The objective is to build a playable game and improve it through practical use, not to delay testing until the game is theoretically problem-free.

---

## 9. Git and Project Maintenance

### 9.1 Version Control

Git is the project's version-control system.

Changes should be managed in a way that preserves the ability to identify, review, and revert modifications when necessary.

### 9.2 Scope of Changes

Keep changes focused on the task being addressed.

Avoid combining unrelated modifications in a single change unless there is a practical reason to do so.

Do not overwrite or restructure existing work without first understanding its purpose and dependencies.

### 9.3 Project Files

Keep source files, scenes, assets, and documentation organized within the project.

Generated files, temporary files, and editor-specific data should be handled consistently with the project's Git configuration.

The exact inclusion and exclusion rules should be established in the repository's `.gitignore` file.

### 9.4 Documentation Maintenance

Documentation should be updated when an approved change affects:

- Intended gameplay behavior.
- Technical architecture.
- Development priorities or status.
- Established project decisions.
- Known unresolved questions.

Keep the documentation files focused on their respective purposes rather than duplicating the same information in multiple places.

---

## 10. Open Technical Decisions

The following items remain to be established or documented as the project develops:

- Detailed naming conventions.
- Final scene and script organization.
- Responsibilities and communication patterns between major systems.
- Use of autoloads and global state, if needed.
- Detailed testing and regression procedures.
- Git branching and commit conventions.
- Export and packaging procedures for each target platform.

These are not blockers for ongoing development unless a particular task depends on one of them.

They should be resolved when there is enough practical experience or a specific implementation need to make an informed decision.

---

## 11. Maintaining This Document

This document should evolve alongside the project.

When a technical decision becomes established, update the relevant section and remove obsolete uncertainty.

When a proposed convention is rejected or superseded, do not leave it presented as an active standard.

The goal is an accurate description of how Tipping Point is developed and maintained—not an exhaustive set of rules for situations the project may never encounter.
