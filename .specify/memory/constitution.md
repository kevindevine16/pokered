# pokered Mod Fork Constitution

## Project Aims

This repository is a ROM hack of Pokémon Red/Blue, built on the pret/pokered
disassembly. Its aim is an improved version of the original game: the same adventure,
with its known flaws fixed and its systems rebalanced and extended. The main
inspiration is *Pokémon Yellow Legacy* by SmithPlays and collaborators; this project
MAY take ideas from it and from similar hacks over time.

### Aim areas

1. **Bug fixes**: remove known bugs and glitches from the original game.
2. **Move and type balance**: rebalance moves, the type chart, and related mechanics.
3. **New trainer battles**: add trainers and rematches, and revise existing teams.
4. **New features and items**: add new mechanics, quality-of-life features, and items.
5. **Platform expansion**: treat the game as a Game Boy Color-class title, so that it
   is not bound by the original cartridge's ROM, RAM, or save limits (see Principle IV).
6. **Colour**: over time, bring in fuller GBC colour, with palettes and techniques
   drawn from the pret pokegold and pokecrystal disassemblies (cloned locally
   alongside pokeyellow next to this repository).

### Spec-driven development

This project is also an exercise in spec-driven development with Spec Kit. The
process is a deliverable in its own right, not overhead:

- Features MUST go through the Spec Kit workflow (`/speckit-specify` → `/speckit-plan`
  → `/speckit-tasks` → `/speckit-implement`) unless they are trivial edits under
  Principle II.
- `specs/` artifacts MUST be kept in the repository as the record of each feature's
  intent, design, and verification.

### Decision guidance

When choices compete, these aims guide the decision:

- Each spec SHOULD state which aim area(s) it serves. Work outside the listed areas
  is allowed, but its spec MUST say why it belongs in the project.
- Being free of the original hardware limits is a resource to plan with, not a reason
  to drop discipline. Platform changes follow Principle IV.
- Matching vanilla behaviour, or staying easy to merge with upstream, is a preference.
  It MUST NOT block an aim, but the cost of diverging MUST be recorded in the plan.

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

This repository is a ROM hack built on the pret/pokered disassembly.
Byte-identical output (`make compare` / `roms.sha1`) is NOT required, but every
behavioral or content deviation from vanilla MUST be intentional and traceable.

- Each divergence MUST be described in its commit message (what changed and why).
- Gameplay-affecting changes MUST be scoped by a spec under `specs/` when they span
  more than a single trivial edit.
- Non-functional changes (renames, labeling, comments, refactors) SHOULD remain
  byte-neutral and MUST be kept in commits separate from behavioral changes.
- Diffs against upstream SHOULD be localized where practical, so that upstream pret
  fixes can still be merged. Larger structural divergence is acceptable when a
  Project Aim requires it, and the plan MUST note it.
- Code or data ported from another disassembly (e.g. pokegold, pokecrystal,
  pokeyellow) MUST name its source file(s) in the commit message or the plan.
  Ideas taken from other hacks MUST be credited in the spec. Code or assets from
  other hacks MUST NOT be copied unless their authors permit it.

Rationale: without byte-identity as a safety net, the commit history and specs are
the only record of what differs from the original game and where it came from.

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
- Code ported from pokegold/pokecrystal/pokeyellow MUST be adapted to this
  codebase's names and layout rather than pasted with foreign conventions intact.

Rationale: consistency keeps the code navigable and keeps upstream merges and
community tutorials applicable.

### IV. Platform & Memory Discipline

The target platform is a Game Boy Color-class cartridge, not the limits of the
original Red/Blue cartridge. The project MAY expand ROM size, add SRAM banks, change
the cartridge header or MBC, and use CGB features (WRAM banks, VRAM bank 1, colour
palettes, double-speed mode). That freedom comes with these rules:

- Changes to the platform (ROM or SRAM size, MBC type, cartridge header, CGB-only
  mode, dropping DMG/SGB compatibility) MUST be made through their own spec, which
  records what the change gains and costs.
- ROM bank capacity MUST be checked via the generated `.map` file when adding
  code or data. Overflow MUST be solved by relocating content or adding banks, not
  by removing unrelated functionality.
- New WRAM/HRAM/SRAM variables MUST be declared in `ram/` with labels; unused
  space MUST NOT be assumed free without verification.
- Any change to save-data layout (SRAM) MUST be called out in the commit message
  as save-incompatible.
- `layout.link` changes MUST be justified in the commit message.

Rationale: more memory is still finite, and the hardware gives no runtime errors for
overflow or memory collisions; bugs surface as silent corruption far from their cause.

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
- Cartridge type, ROM/RAM size, and CGB flags are set by `RGBFIXFLAGS` in the
  `Makefile` (currently `MBC3+RAM+BATTERY`). Changes to them fall under Principle IV.
- Build outputs (`*.gbc`, `*.o`, `*.sym`, `*.map`, `*.sav`, `*.patch`) MUST NOT be
  committed.
- Built ROMs, original ROM dumps, and other copyrighted binaries MUST NOT be
  committed to or distributed from this repository.
- Graphics and palettes MUST be committed as source files (PNGs, palette `.pal` or
  `.asm` data) processed by the build, not as pre-converted binaries, unless the
  upstream project already does so.

## Development Workflow & Quality Gates

- Work happens on feature branches off `master`; `master` MUST always satisfy
  Principle I.
- Before merging, a change MUST pass these gates:
  1. Clean build of all targets (`make clean && make`, plus `make blue_debug` when
     debug content is touched).
  2. In-emulator verification of the affected feature (start a game or load a
     save and exercise the changed behavior). Once CGB features are in use, test
     in an emulator running in GBC mode.
  3. For changes claimed to be byte-neutral: the ROM hashes before and after the
     change MUST match.
- Spec Kit artifacts (`spec.md`, `plan.md`, `tasks.md`) for a feature MUST reference
  the principles they touch and the Project Aim(s) they serve; plans MUST note any
  bank, RAM, save-format, or platform impact.

## Governance

This constitution supersedes informal practice for this repository. All reviews,
plans, and specs MUST check compliance with the Core Principles and alignment with
the Project Aims; any deviation MUST be justified in writing in the relevant plan or
commit message.

- Amendments are made by editing this file via `/speckit-constitution`, with the
  change described in the commit message.
- Versioning follows semantic versioning: MAJOR for removing or redefining a
  principle, MINOR for adding a principle or section or materially expanding
  guidance, PATCH for clarifications and wording.
- Compliance is reviewed at each `/speckit-plan` (Constitution Check) and before
  merging any feature branch.

**Version**: 1.1.0 | **Ratified**: 2026-12-03 | **Last Amended**: 2026-12-04
