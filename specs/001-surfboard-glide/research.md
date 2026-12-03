# Research: Surfboard Glide Appearance

All facts below were checked against the source and the red build's `pokered.map` and
`pokered.sym` on 2026-12-03. There are no open NEEDS CLARIFICATION items.

## R1. Telling the bag SURFBOARD apart from the Surf field move

**Finding**: Both paths run `ItemUseSurfboard` (`engine/items/item_effects.asm`).
- Party-menu Surf sets `wPseudoItemID = SURFBOARD` (`engine/menus/start_sub_menus.asm`, `.surf`).
- Using the item from the bag sets `wPseudoItemID = 0` (`start_sub_menus.asm`, `.notBicycle`
  and `.useItem_closeMenu`).

**Decision**: In `ItemUseSurfboard`'s start-surfing path, treat `wPseudoItemID == 0` as the
board.

**Rationale**: The signal already exists at the one place both paths share.

**Alternatives considered**: Setting a flag in the start menu code. Rejected because it needs
edits in two menu paths instead of one.

## R2. Where to store the surf method

**Finding**: Bit 2 of `wStatusFlags1` is a `const_skip` in `constants/ram_constants.asm`. A
search of every write (`set`/`res`/`ld [wStatusFlags1], a`) shows vanilla code never touches
it. `wStatusFlags1` sits in the `Main Data` section, which is saved to SRAM, so the flag
persists across save and continue. Old saves hold 0 there, so they load with the Seel.

**Decision**: Rename the bit to `BIT_SURFBOARD_SURFING`. Set it when surfing starts from the bag
and clear it in every other surf start.

**Rationale**: It persists for free, adds no RAM, and keeps the save layout unchanged
(constitution Principle IV, spec FR-010).

**Alternatives considered**:
- A new value for `wWalkBikeSurfState` (3). Rejected: about 15 sites compare that variable
  with `cp 2` (music, collisions, fishing, map scripts), and each would need editing.
- A new WRAM byte. Rejected: it would have to fit inside the saved block, which changes the
  save layout.

## R3. Keeping the flag accurate across sessions

**Finding**: Surf state is set to 2 in only two places:
- `ItemUseSurfboard`, used by both the bag and the field move;
- `CheckForceBikeOrSurf` `.forceSurfing` (`engine/overworld/player_state.asm`), for the Seafoam
  Islands currents.

Surf state is cleared in many places: blackout, Fly or dungeon warps, getting off, Seafoam
scripts, and others.

**Decision**: Decide the flag where surfing starts (set for the bag, cleared for the field
move and forced surfing) and clear it on getting off. Every reader checks
`wWalkBikeSurfState == 2` together with the flag.

**Rationale**: A leftover flag is harmless while not surfing, and gets overwritten at the next
surf start. So the many reset sites need no edits (FR-007).

## R4. Sprite reloads

**Finding**: Every reload trigger goes through `LoadPlayerSpriteGraphics`
(`home/overworld.asm`): text scripts, the Town Map, the dust-smoke animation, player
animations, `ReloadMapSpriteTilePatterns` after battles, map entry, `ForceBikeOrSurf` and the
Vermilion Dock. For surf state 2 it jumps to `LoadSurfingPlayerSpriteGraphics`, which is the
only place `SeelSprite` is loaded for the player.

Fishing sets the state to 0 for its animation (which loads the walking sprite), then restores
it. On the board, walking graphics are the correct graphics, so fishing needs no change.

**Decision**: At the top of `LoadSurfingPlayerSpriteGraphics`, if the flag is set, jump to
`LoadWalkingPlayerSpriteGraphics`.

**Rationale**: One chokepoint covers every reload trigger in FR-008.

## R5. Freezing the leg animation

**Finding**: `UpdatePlayerSprite` (`engine/overworld/movement.asm`) sets the facing direction in
`.next`, then advances the frame counters in `.moving`. The image is facing plus frame. The
`.notMoving` label zeroes both counters and computes the image, which gives the standing frame.
Nothing else writes the player's frame counters.

**Decision**: At `.moving`, if surfing and the flag is set, jump to `.notMoving`.

**Rationale**: Facing still updates (FR-002), and the image index always lands on the standing
frame (FR-003). It reuses an existing path, adds no new state, and spinning-tile handling is
left alone.

## R6. The "got on" message

**Finding**: `_SurfingGotOnText` (`data/text/text_6.asm`, text bank $29, 5,228 B free) prints
`<PLAYER> got on` / `text_ram wNameBuffer` / `!`. The bag path fills `wNameBuffer` with the item
name before `UseItem` (`.useOrTossItem`: `GetItemName` + `CopyToStringBuffer`).

**Decision**: Add `_SurfingGotOnSurfboardText`: `<PLAYER> got on` / `the ` + `text_ram
wNameBuffer` + `!`. Add a matching `text_far` stub in `item_effects.asm`, chosen by the flag.

**Rationale**: The item name stays in one place (`data/items/names.asm`). "the SURFBOARD!" is
14 characters and fits the 18-character line (SC-004).

**Alternatives considered**: Hardcoding "the SURFBOARD!" in the text. Rejected because it
would silently go stale if the item is renamed.

## Bank space (red build, before change)

| Code | Bank | Free |
|---|---|---|
| `LoadSurfingPlayerSpriteGraphics` | ROM0 | 156 B |
| `UpdatePlayerSprite` | $01 | 947 B |
| `ItemUseSurfboard`, `CheckForceBikeOrSurf` | $03 | 950 B |
| `_SurfingGotOnText` | $29 | 5,228 B |
