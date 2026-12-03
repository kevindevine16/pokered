---

description: "Task list for Surfboard Glide Appearance"
---

# Tasks: Surfboard Glide Appearance

**Input**: Design documents from `/specs/001-surfboard-glide/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, quickstart.md

**Tests**: The project has no automated test harness, and the spec asks for no automated tests.
Verification is the build gate plus the manual emulator checks in quickstart.md.

**Organization**: Tasks are grouped by user story so each story can be implemented and
verified on its own.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1–US4 from spec.md)
- Paths are relative to the repository root (pret disassembly layout, see plan.md)

## Conventions for every code task

- Follow the surrounding pret style: tab indentation, `;` comments, local `.label`s.
- Compare surf state with `cp 2`, as the existing code does (there is no named constant).
- Read the flag with `ld a, [wStatusFlags1]` / `bit BIT_SURFBOARD_SURFING, a`. Set or clear it
  with `ld hl, wStatusFlags1` / `set|res BIT_SURFBOARD_SURFING, [hl]`.

---

## Phase 1: Setup

**Purpose**: Record a baseline so later bank-space and behaviour checks have a reference.

- [X] T001 Run `make red blue blue_debug` and record the `TOTAL EMPTY` values for ROM0 and ROMX banks $01, $03 and $29 from `pokered.map` in the Notes section of specs/001-surfboard-glide/tasks.md

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The surf method flag that every user story reads (data-model.md "Surf method flag", field `BIT_SURFBOARD_SURFING`).

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [X] T002 In constants/ram_constants.asm, under `; wStatusFlags1`, replace `const_skip                          ; 2 ; unused` with `const BIT_SURFBOARD_SURFING            ; 2`, keeping the column alignment (data-model.md, Surf method flag `BIT_SURFBOARD_SURFING`; research.md R2)
- [X] T003 In engine/items/item_effects.asm `ItemUseSurfboard`, start-surfing path: right after `call .makePlayerMoveForward` and before `ld hl, wStatusFlags5`, clear `BIT_SURFBOARD_SURFING`. Then set it only if `[wPseudoItemID]` is zero (bag use), using a new local label `.gotSurfMethod` (data-model.md state transitions "SURFBOARD used from bag" and "Surf field move used"; research.md R1)
- [X] T004 In engine/items/item_effects.asm `ItemUseSurfboard` `.stopSurfing`: clear `BIT_SURFBOARD_SURFING` before `jp LoadWalkingPlayerSpriteGraphics`. Do not disturb the `xor a` / `dec a` / `ld [wJoyIgnore], a` sequence: use `ld hl, wStatusFlags1` / `res` after `ld [wJoyIgnore], a` (data-model.md transition "Getting off")
- [X] T005 Run `make blue_debug` and confirm it assembles (Principle I)

**Checkpoint**: The flag is defined and set correctly; nothing reads it yet, so the game behaves as before.

---

## Phase 3: User Story 1 - Glide on the SURFBOARD (Priority: P1) 🎯 MVP

**Goal**: The bag SURFBOARD shows the player sprite on water, facing all four directions with the legs frozen.

**Independent Test**: quickstart.md section 2, steps 1–4 (ignore the message text).

### Implementation for User Story 1

- [X] T006 [P] [US1] In home/overworld.asm `LoadSurfingPlayerSpriteGraphics::`, add at the top: `ld a, [wStatusFlags1]` / `bit BIT_SURFBOARD_SURFING, a` / `jr nz, LoadWalkingPlayerSpriteGraphics`, before `ld de, SeelSprite`, with a comment that the board uses the walking sprite (research.md R4; data-model.md "Derived appearance")
- [X] T007 [P] [US1] In engine/overworld/movement.asm `UpdatePlayerSprite`, at the start of `.moving`: if `[wWalkBikeSurfState]` is 2 and `BIT_SURFBOARD_SURFING` is set, `jr .notMoving`; otherwise fall through to a new local label `.animate` before the existing `ld a, [wMovementFlags]`. Comment: "gliding on the SURFBOARD: hold the standing frame" (research.md R5; spec FR-002, FR-003)
- [X] T008 [US1] Run `make blue_debug`, then quickstart.md section 2 steps 1–4 in pokeblue_debug.gbc: player sprite on water, faces each direction, legs never move, normal walking after getting off

**Checkpoint**: The MVP glide works from the bag.

---

## Phase 4: User Story 2 - Distinct "got on" message (Priority: P2)

**Goal**: Using the bag SURFBOARD prints "<PLAYER> got on / the SURFBOARD!"; the field move keeps its original message.

**Independent Test**: quickstart.md section 2 step 2 (message) and section 3 step 1 (field move message).

### Implementation for User Story 2

- [X] T009 [P] [US2] In data/text/text_6.asm, directly after `_SurfingGotOnText::`, add `_SurfingGotOnSurfboardText::` with `text "<PLAYER> got on"`, `line "the @"`, `text_ram wNameBuffer`, `text "!"`, `prompt` (research.md R6)
- [X] T010 [US2] In engine/items/item_effects.asm, directly after the `SurfingGotOnText:` stub, add `SurfingGotOnSurfboardText:` with `text_far _SurfingGotOnSurfboardText` / `text_end` (depends on T009)
- [X] T011 [US2] In engine/items/item_effects.asm `ItemUseSurfboard`, start-surfing path: replace `ld hl, SurfingGotOnText` / `jp PrintText` with code that loads `SurfingGotOnText` into `hl`, and if `BIT_SURFBOARD_SURFING` is set loads `SurfingGotOnSurfboardText` instead (new local label `.printGotOnText`), then `jp PrintText` (data-model.md "Derived appearance" message column; depends on T003, T010)
- [X] T012 [US2] Run `make blue_debug`, then verify the message in pokeblue_debug.gbc: bag use shows "<PLAYER> got on / the SURFBOARD!" on two lines without truncation (SC-004); Surf from the party menu shows "<PLAYER> got on <POKéMON>!"

**Checkpoint**: US1 and US2 both work.

---

## Phase 5: User Story 3 - Original Surf keeps its Seel appearance (Priority: P2)

**Goal**: The field move and the Seafoam currents always use the Seel, with no carry-over from a board session.

**Independent Test**: quickstart.md section 3.

### Implementation for User Story 3

- [X] T013 [P] [US3] In engine/overworld/player_state.asm `CheckForceBikeOrSurf` `.forceSurfing`: clear `BIT_SURFBOARD_SURFING` (`ld hl, wStatusFlags1` / `res BIT_SURFBOARD_SURFING, [hl]`) before `ld a, $2`, since `a` is reloaded right after (data-model.md transition "Seafoam current forces surfing"; spec FR-006)
- [X] T014 [US3] Run `make blue_debug`, then quickstart.md section 3 steps 1–4: field move shows Seel and the original animation; bag → field move → bag alternates appearance correctly; Seafoam B3F/B4F currents after a board session show Seel

**Checkpoint**: US1–US3 work; original Surf behaviour is intact.

---

## Phase 6: User Story 4 - Board appearance survives sprite reloads (Priority: P3)

**Goal**: Every event that reloads the player sprite keeps the board look (spec FR-008).

**Independent Test**: quickstart.md section 4.

### Implementation for User Story 4

- [X] T015 [US4] Audit: search the `*.asm` sources for `SeelSprite` and `LoadSurfingPlayerSpriteGraphics`, and confirm the only player use of `SeelSprite` is in `LoadSurfingPlayerSpriteGraphics` in home/overworld.asm, reached only via `LoadPlayerSpriteGraphics`. If any other path loads it for the player, add the same flag check there (research.md R4)
- [X] T016 [US4] Run every reload trigger in quickstart.md section 4 in pokeblue_debug.gbc: start menu, sign or NPC, Town Map, fishing with a bite and battle, wild battle on water, crossing a water map connection, save → reset → Continue. Confirm the board look and frozen legs after each (SC-003)

**Checkpoint**: All user stories are complete.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [X] T017 Run `make clean` then `make red blue blue_debug`. Confirm no errors or new warnings, and compare `TOTAL EMPTY` for ROM0 and banks $01, $03 and $29 in `pokered.map` against T001; growth must stay well within each bank's free space (corrected from "under 40 bytes", see Notes) (Principles I and IV, SC-005)
- [X] T018 [P] quickstart.md section 5: repeat sections 2 and 3 briefly in pokered.gbc and pokeblue.gbc (FR-011)
- [X] T019 [P] quickstart.md section 6: load a save made before this change while surfing; it must load and show the Seel (FR-010)
- [X] T020 Review the diff for stale comments and style (Principle III), then commit the feature. The commit message must describe the divergence from vanilla, state that the save layout is unchanged (bit 2 of `wStatusFlags1` reused), and record the branch exception: developed on `testing-minor-changes` by owner decision (plan.md Complexity Tracking). Commit the `specs/001-surfboard-glide/` documents separately from the code

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: none.
- **Foundational (Phase 2)**: after Setup; blocks all stories, because every story reads the flag.
- **US1 (Phase 3)**: after Phase 2.
- **US2 (Phase 4)**: after Phase 2. T011 edits the same routine as T003 but does not depend on US1.
- **US3 (Phase 5)**: after Phase 2. Independent of US1 and US2, but its verification (T014) is only meaningful once US1 shows a visible difference.
- **US4 (Phase 6)**: after US1 (it verifies US1's sprite hook under reloads).
- **Polish (Phase 7)**: after all stories.

### Within Each Story

- Text data (T009) before the text stub (T010) before the call site (T011).
- Build before emulator verification in every story.

### Parallel Opportunities

- T006 and T007 (different files: home/overworld.asm and engine/overworld/movement.asm).
- T009 and T013 (data/text/text_6.asm and engine/overworld/player_state.asm) can run alongside US1.
- T018 and T019 (independent emulator checks).
- Not parallel: T003, T004, T010 and T011 all edit engine/items/item_effects.asm; do them in order.

---

## Parallel Example: User Story 1

```text
Task: "T006 Flag check in LoadSurfingPlayerSpriteGraphics in home/overworld.asm"
Task: "T007 Freeze leg animation in UpdatePlayerSprite in engine/overworld/movement.asm"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 (baseline) → Phase 2 (flag) → Phase 3 (glide).
2. **Stop and validate** with quickstart.md section 2.

### Incremental Delivery

1. MVP (US1) → add the message (US2) → protect original Surf (US3) → verify reloads (US4) → polish.
2. Each phase ends with a build and an emulator check, so a regression is caught in the phase that caused it.

---

## Notes

- Baseline bank space (T001), free bytes before → after (T017), identical in red and blue:

  | Bank | Before | After | Used |
  |---|---|---|---|
  | ROM0 | $009c (156) | $0095 (149) | 7 |
  | $01 | $03b3 (947) | $03a5 (933) | 14 |
  | $03 | $03b6 (950) | $0390 (912) | 38 |
  | $29 (text) | $146c (5228) | $1457 (5207) | 21 |

  The debug build has less free space in ROM0 and $01 but grows by the same amounts. The plan's
  original "$1D" text bank was a hex/decimal misreading (sym files print `29` in hex), and its
  "under 40 bytes" estimate was low; the real total is 80 bytes, well within every bank.
- T005, T008, T012, T014 build steps passed (clean `make red blue blue_debug`, 0 errors, 0 warnings).
- T015 audit: `SeelSprite` is otherwise used only for party menu icons (data/icon_pointers.asm)
  and as an NPC sprite (data/sprites/sprites.asm). The only player load is in
  `LoadSurfingPlayerSpriteGraphics`, reached only from `LoadPlayerSpriteGraphics`.
- Emulator verification (T008, T012, T014, T016, T018, T019) was done by hand by the owner on
  2026-12-03; all quickstart.md sections 2–6 behaved as expected.
- The flag is only meaningful while `wWalkBikeSurfState == 2`; do not add resets to blackout, Fly or other walk-state sites (research.md R3).
