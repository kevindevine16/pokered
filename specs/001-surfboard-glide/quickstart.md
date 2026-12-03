# Quickstart: Validating Surfboard Glide Appearance

**Last run**: 2026-12-03, by the owner. Sections 1–6 passed (build: 0 errors, 0 warnings).

## Prerequisites

- RGBDS ≥ 1.0.0 on PATH, build environment per `INSTALL.md`
- A Game Boy emulator (e.g. BGB, SameBoy, mGBA)
- For testing: the debug build gives a new game the SURFBOARD (see `DebugNewGameItemsList`),
  so no setup is needed. A Pokémon with Surf is needed for the comparison steps.

## 1. Build gate (constitution Principle I)

```sh
make clean
make red blue blue_debug
```

**Expected**: all three ROMs build with no errors and no new warnings. Check that the
`TOTAL EMPTY` figure in `pokered.map` drops only slightly for ROM0 and banks $01, $03, $29.

## 2. Board appearance (spec User Story 1, 2)

1. Start `pokeblue_debug.gbc`, choose New Game, and walk to any shore.
2. Face the water, open the bag and use the SURFBOARD.
   - **Expected**: message "<PLAYER> got on" / "the SURFBOARD!", then the player character
     (not the Seel) on the water.
3. Move up, down, left and right; turn in place.
   - **Expected**: the sprite faces each direction; the legs never move.
4. Face land and use the SURFBOARD again.
   - **Expected**: step onto land with the normal walking animation.

## 3. Original Surf unchanged (spec User Story 3)

1. Use Surf from the party menu next to water.
   - **Expected**: "<PLAYER> got on <POKéMON>!", the Seel sprite and its original animation.
2. Get off, then use the SURFBOARD from the bag: **Expected**: board appearance.
3. Get off, use Surf from the party menu again: **Expected**: Seel (no carry-over).
4. Seafoam Islands B3F/B4F currents after a board session: **Expected**: Seel.

## 4. Reload triggers (spec User Story 4)

While on the board, do each of these and confirm the board appearance afterwards:

- Open and close the start menu; read a sign; talk to a swimmer.
- Open and close the Town Map.
- Fish with each rod, including a bite and battle.
- Win or run from a wild battle on water.
- Cross a map connection on water (e.g. Route 19 → Route 20).
- Save, reset, Continue.

## 5. Red/Blue parity (Principle V)

Repeat sections 2 and 3 briefly in `pokered.gbc` and `pokeblue.gbc` with a save that has the
SURFBOARD. **Expected**: identical behaviour.

## 6. Old save compatibility (FR-010)

Load a save made before this change while surfing. **Expected**: it loads and shows the Seel.
