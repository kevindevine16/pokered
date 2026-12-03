# Implementation Plan: Surfboard Glide Appearance

**Branch**: `testing-minor-changes` (owner exception, see Complexity Tracking) | **Date**: 2026-12-03 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-surfboard-glide/spec.md`

## Summary

Using the SURFBOARD from the bag makes the player surf as their own character, frozen on the
standing frame so they glide, with the message "<PLAYER> got on the SURFBOARD!". Party-menu
Surf and Seafoam forced surfing keep the Seel.

Approach: reuse the unused bit 2 of the saved `wStatusFlags1` byte as a "surf method" flag. It
is set or cleared each time surfing starts. Three existing chokepoints read it:

1. the routine that loads the surfing sprite: loads the player sprite instead of the Seel;
2. the player animation routine: skips leg animation;
3. the surf-start routine: chooses the message.

No new graphics, RAM or save data are needed.

## Technical Context

**Language/Version**: Game Boy (SM83) assembly, RGBDS ≥ 1.0.0 (CI pins v1.0.4)

**Primary Dependencies**: Existing pokered engine (`home/`, `engine/`), `Makefile` build

**Storage**: Save file (SRAM). Uses one existing, previously unused bit of `wStatusFlags1`,
which is already part of the saved main data block. No layout or size change.

**Testing**: Clean builds of `red`, `blue`, `blue_debug`, plus manual emulator testing per
[quickstart.md](quickstart.md). The project has no automated test harness.

**Target Platform**: Game Boy / Game Boy Color (DMG-compatible ROM)

**Project Type**: Disassembly-based ROM modification

**Performance Goals**: No visible frame drops. Added work per frame is a few instructions in
`UpdatePlayerSprite`.

**Constraints**: Fit in existing banks without relocation. Free space in the red build:
ROM0 156 B, bank $01 947 B, bank $03 950 B, text bank $29 5,228 B. Measured growth is
80 bytes in total (ROM0 7, $01 14, $03 38, $29 21).

**Scale/Scope**: 6 source files, roughly 30 lines changed

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|---|---|---|
| I. Always Buildable | PASS | All three targets built in the quickstart gate. |
| II. Deliberate, Traceable Divergence | PASS | Spec and plan exist; behavioural commits separate from tooling/docs commits. |
| III. Disassembly Conventions First | PASS | New named bit constant replaces `const_skip`; text added via `text_far` in the existing text file; no magic numbers. |
| IV. Hardware & Memory Discipline | PASS | No new RAM; bit 2 of `wStatusFlags1` verified never read or written by vanilla code; no SRAM layout change; bank space checked. |
| V. Version Parity & Debug Isolation | PASS | No `_RED`/`_BLUE`/`_DEBUG` conditionals involved; identical in all builds. |
| Workflow: feature branch off `master` | EXCEPTION | Owner decision; see Complexity Tracking. |

**Post-design re-check**: PASS. The design (see research.md R1–R6) adds no RAM, does not
change save layout or `layout.link`, and every change sits in a bank with ample space.

## Project Structure

### Documentation (this feature)

```text
specs/001-surfboard-glide/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── checklists/
│   └── requirements.md  # Spec quality checklist
└── tasks.md             # Phase 2 output (/speckit-tasks; not created here)
```

No `contracts/` directory: the feature exposes no interface to other systems. Its only "contract"
is in-game behaviour, which spec.md and quickstart.md already define.

### Source Code (repository root)

```text
constants/
└── ram_constants.asm           # wStatusFlags1 bit 2: const_skip → BIT_SURFBOARD_SURFING
engine/
├── items/
│   └── item_effects.asm        # ItemUseSurfboard: set/clear flag, choose "got on" text
├── overworld/
│   ├── movement.asm            # UpdatePlayerSprite: skip leg animation on board
│   └── player_state.asm        # .forceSurfing (Seafoam): clear flag
home/
└── overworld.asm               # LoadSurfingPlayerSpriteGraphics: player sprite on board
data/text/
└── text_6.asm                  # new _SurfingGotOnSurfboardText next to _SurfingGotOnText
```

**Structure Decision**: Edit the existing engine files in place, following the pret layout.
No new source files.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Feature developed on `testing-minor-changes`, not a branch off `master` | Owner decision: this is the first feature and the branch already holds the SURFBOARD groundwork it builds on | A new branch was declined by the owner; future features will use dedicated branches |
