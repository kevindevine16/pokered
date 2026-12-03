# pokered Mod Fork Constitution

## Core Principles

### I. Always Buildable

Every commit on a shared branch MUST build all ROM targets (`make red`, `make blue`,
`make blue_debug`) with zero assembler or linker errors using the pinned toolchain
(RGBDS ≥ 1.0.0; CI pins the exact version).

- A change that breaks any target MUST NOT be merged, even if the target is not the
  one being modified.
- Build warnings introduced by a change MUST be resolved or explicitly justified in
  the commit message.

Rationale: an assembly project has no partial success; a broken build blocks all
testing and makes bisecting regressions impossible.

### II. Deliberate, Traceable Divergence

This repository is a personal modification of the pret/pokered disassembly.
Byte-identical output (`make compare` / `roms.sha1`) is NOT required, but every
behavioral or content deviation from vanilla MUST be intentional and traceable.

- Each divergence MUST be described in its commit message (what changed and why).
- Gameplay-affecting changes MUST be scoped by a spec under `specs/` when they span
  more than a single trivial edit.
- Non-functional changes (renames, labeling, comments, refactors) SHOULD remain
  byte-neutral and MUST be kept in commits separate from behavioral changes.
- Diffs against upstream SHOULD be minimal and localized so that upstream pret
  changes can still be merged with low conflict.

Rationale: without byte-identity as a safety net, the commit history is the only
record of what differs from the original game.

### III. Disassembly Conventions First

New and modified code MUST follow the existing pret conventions of this codebase.

- Use named constants, macros, and labels from `constants/`, `macros/`, and
  `ram/` instead of magic numbers or raw addresses.
- Place code and data in the existing directory structure (`engine/`, `data/`,
  `scripts/`, `maps/`, `text/`, `gfx/`, `audio/`) matching the kind of content.
- Match surrounding formatting (tab indentation, label casing, `::` for exported
  labels, comments for non-obvious behavior).
- Comments that annotate a vanilla value (e.g. `; SURFBOARD`) MUST stay accurate
  after a change; update or remove stale comments in the same edit.

Rationale: consistency keeps the code navigable and keeps upstream merges and
community tutorials applicable.

### IV. Hardware & Memory Discipline

Changes MUST respect Game Boy hardware limits and the established memory layout.

- ROM bank capacity MUST be checked via the generated `.map` file when adding
  code or data; overflow MUST be solved by relocating content, not by
  removing unrelated functionality.
- New WRAM/HRAM/SRAM variables MUST be declared in `ram/` with labels; unused
  space MUST NOT be assumed free without verification.
- Any change to save-data layout (SRAM) MUST be called out in the commit message
  as save-incompatible.
- `layout.link` changes MUST be justified in the commit message.

Rationale: the hardware gives no runtime errors for overflow or memory
collisions; bugs surface as silent corruption far from their cause.

### V. Version Parity & Debug Isolation

Changes apply to both Red and Blue unless intentionally version-specific.

- Version-specific behavior MUST use the existing `_RED` / `_BLUE` conditionals.
- Debug-only content (e.g. `engine/debug/`, debug item lists) MUST stay behind
  `_DEBUG` and MUST NOT alter release-build behavior.
- A change intended for one version MUST be verified not to break the other.

Rationale: the build produces multiple ROMs from one source; unscoped changes
silently leak between them.

## Technical Constraints

- Toolchain: RGBDS (`rgbasm`, `rgblink`, `rgbfix`, `rgbgfx`) at the version required
  by `rgbdscheck.asm` and pinned in CI, plus the C helpers in `tools/`.
- Build entry point is the `Makefile`; new build steps MUST be added there rather
  than in ad-hoc scripts.
- Build outputs (`*.gbc`, `*.o`, `*.sym`, `*.map`, `*.sav`, `*.patch`) MUST NOT be
  committed.
- Built ROMs, original ROM dumps, and other copyrighted binaries MUST NOT be
  committed to or distributed from this repository.
- Graphics MUST be committed as source PNGs processed by the build, not as
  pre-converted binaries, unless the upstream project already does so.

## Development Workflow & Quality Gates

- Work happens on feature branches off `master`; `master` MUST always satisfy
  Principle I.
- Before merging, a change MUST pass these gates:
  1. Clean build of all targets (`make clean && make`, plus `make blue_debug` when
     debug content is touched).
  2. In-emulator verification of the affected feature (start a game or load a
     save and exercise the changed behavior).
  3. For changes claimed to be byte-neutral: the ROM hashes before and after the
     change MUST match.
- Spec Kit artifacts (`spec.md`, `plan.md`, `tasks.md`) for a feature MUST reference
  the principles they touch; plans MUST note any bank, RAM, or save-format impact.

## Governance

This constitution supersedes informal practice for this repository. All reviews,
plans, and specs MUST check compliance with the Core Principles; any deviation
MUST be justified in writing in the relevant plan or commit message.

- Amendments are made by editing this file via `/speckit-constitution`, with the
  change described in the commit message.
- Versioning follows semantic versioning: MAJOR for removing or redefining a
  principle, MINOR for adding a principle or section or materially expanding
  guidance, PATCH for clarifications and wording.
- Compliance is reviewed at each `/speckit-plan` (Constitution Check) and before
  merging any feature branch.

**Version**: 1.0.0 | **Ratified**: 2026-12-03 | **Last Amended**: 2026-12-03
