# Feature Specification: Surfboard Glide Appearance

**Feature Branch**: `testing-minor-changes` (no dedicated feature branch created)

**Created**: 2026-12-03

**Status**: Implemented and verified (2026-12-03)

**Input**: User description: "Give the SURFBOARD item its own on-water appearance. When the player starts surfing by using the SURFBOARD from the bag, the player's normal character sprite is shown instead of the Seel surfing sprite. While surfing on the board, the character turns to face up, down, left and right as they move, but their walking animation is frozen on the standing frame, so they appear to glide across the water. Surfing with the Surf field move from the party menu, and the forced surfing in the Seafoam Islands currents, must keep the original Seel sprite and animation. The board appearance must stay correct through everything that reloads the player sprite while surfing: closing text boxes and menus, opening the Town Map, fishing, saving and reloading the game, and moving between maps while on water. Getting off the water returns the player to normal walking, and the next surf session uses whichever appearance matches how it was started. The change must not alter the save file format, must not change Red/Blue behaviour differently, and must build all three ROMs (red, blue, blue_debug). I also want to add a custom text for when the player gets on the surfboard. Something like <PLAYER> got on the <SURFBOARD>!"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Glide on the SURFBOARD (Priority: P1)

The player stands facing water, opens the bag and uses the SURFBOARD. The player moves onto
the water and, instead of turning into the Seel sprite, stays as their own character. As they
move around the water they turn to face each direction they travel, but their legs do not
move: they hold the standing pose, so they appear to glide across the surface.

**Why this priority**: This is the core of the feature; without it the SURFBOARD looks
identical to the Surf field move and the item has no identity of its own.

**Independent Test**: With a SURFBOARD in the bag, stand next to water, use it from the bag,
then move up, down, left and right on the water. Confirm the player sprite is shown, faces
each direction of travel, and never shows a walking frame.

**Acceptance Scenarios**:

1. **Given** the player is on land facing water with a SURFBOARD in the bag, **When** they use
   the SURFBOARD from the bag, **Then** the player moves onto the water showing the player
   character sprite, not the Seel sprite.
2. **Given** the player is surfing on the SURFBOARD, **When** they move in any of the four
   directions, **Then** the sprite faces that direction and stays on its standing frame for
   the whole step.
3. **Given** the player is surfing on the SURFBOARD and stops moving, **When** they press a
   direction to turn without moving, **Then** the sprite turns to face that direction in its
   standing frame.
4. **Given** the player is surfing on the SURFBOARD next to walkable land, **When** they use
   the SURFBOARD again, **Then** they step onto land and walk with the normal walking
   animation.

---

### User Story 2 - Distinct "got on" message for the SURFBOARD (Priority: P2)

When the player starts surfing with the SURFBOARD from the bag, the message reads
"<PLAYER> got on the SURFBOARD!" (with the player's name), instead of naming a Pokémon.

**Why this priority**: The message completes the item's identity and replaces a message that
does not fit a board, but the visual change in Story 1 delivers value without it.

**Independent Test**: Use the SURFBOARD from the bag next to water and read the message box.

**Acceptance Scenarios**:

1. **Given** the player is facing water, **When** they use the SURFBOARD from the bag,
   **Then** the message box shows the player's name followed by "got on the SURFBOARD!".
2. **Given** the player is facing water with a Pokémon that knows Surf, **When** they use Surf
   from the party menu, **Then** the original "<PLAYER> got on <POKéMON>!" message is shown
   unchanged.

---

### User Story 3 - Original Surf keeps its Seel appearance (Priority: P2)

Surfing started by the Surf field move from the party menu, or forced by the Seafoam Islands
currents, looks and animates exactly as in the original game.

**Why this priority**: Protects existing behaviour; the board look must be specific to the item.

**Independent Test**: Use Surf from the party menu and move on water; separately, enter the
Seafoam Islands currents. Confirm the Seel sprite and its normal animation in both cases.

**Acceptance Scenarios**:

1. **Given** the player is facing water, **When** they use Surf from the party menu, **Then**
   the Seel sprite is shown and animates as in the original game.
2. **Given** the player enters a Seafoam Islands current that forces surfing, **When** the
   forced movement happens, **Then** the Seel sprite is shown, even if the player's previous
   surf session used the SURFBOARD.
3. **Given** the player surfed on the SURFBOARD and then got off, **When** they next surf
   using the Surf field move, **Then** the Seel sprite is shown; and vice versa.

---

### User Story 4 - Board appearance survives sprite reloads (Priority: P3)

While surfing on the SURFBOARD, anything that reloads the player's appearance restores the
board look, not the Seel.

**Why this priority**: Without this, the board look would flicker back to the Seel in common
situations, but the feature is still demonstrable without every case covered.

**Independent Test**: While on the SURFBOARD, perform each reload trigger and confirm the
board appearance (player sprite, frozen legs) afterwards.

**Acceptance Scenarios**:

1. **Given** the player is surfing on the SURFBOARD, **When** they open and close the start
   menu, read a sign or talk to an NPC, **Then** the board appearance is kept.
2. **Given** the player is surfing on the SURFBOARD, **When** they open and close the Town Map,
   **Then** the board appearance is kept.
3. **Given** the player is surfing on the SURFBOARD, **When** they fish with any rod (with or
   without a bite and battle), **Then** the board appearance is restored afterwards.
4. **Given** the player is surfing on the SURFBOARD, **When** they save, turn off the game and
   continue the save, **Then** they resume on the water with the board appearance.
5. **Given** the player is surfing on the SURFBOARD, **When** they cross a map connection while
   on water, **Then** the board appearance is kept on the new map.
6. **Given** the player is surfing on the SURFBOARD, **When** a wild battle on water ends,
   **Then** the board appearance is restored.

---

### Edge Cases

- The player has no Pokémon that knows Surf and uses the SURFBOARD from the bag: the board
  appearance and message are used (the item does not depend on a Pokémon).
- The player tries to use the SURFBOARD from the bag when not facing water or blocked by a
  collision: the existing failure behaviour and message are unchanged.
- The player is surfing on the SURFBOARD and uses Surf from the party menu: this acts as
  getting off the water, the same as the original game's behaviour for a second Surf use.
- The player is surfing on the SURFBOARD and cannot get off (no walkable tile ahead): the
  existing "no place to get off" message is shown and the board appearance remains.
- The player blacks out, uses Fly, Dig, Escape Rope or Teleport while on the SURFBOARD: they
  arrive walking normally, and the next surf session uses the appearance of whatever method
  starts it.
- A game saved before this feature existed while surfing: on continue, it uses the original
  Seel appearance.
- The debug build (blue_debug) behaves the same as the release builds.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Using the SURFBOARD item from the bag to start surfing MUST show the player
  character sprite instead of the Seel sprite.
- **FR-002**: While surfing on the SURFBOARD, the player sprite MUST face the direction of
  movement or turning (up, down, left, right).
- **FR-003**: While surfing on the SURFBOARD, the player sprite MUST show only the standing
  frame for its facing direction; walking frames MUST NOT be shown.
- **FR-004**: Starting to surf with the SURFBOARD from the bag MUST display the message
  "<PLAYER> got on the SURFBOARD!", with <PLAYER> replaced by the player's name.
- **FR-005**: Surfing started with the Surf field move from the party menu MUST keep the
  original Seel sprite, animation and "got on" message.
- **FR-006**: Forced surfing in the Seafoam Islands currents MUST use the original Seel sprite
  and animation, regardless of how the previous surf session was started.
- **FR-007**: Each new surf session MUST use the appearance matching how that session was
  started; no appearance MUST carry over from a previous session.
- **FR-008**: The board appearance MUST be kept or restored after every event that reloads the
  player sprite while surfing, including at least: closing text boxes and menus, the Town Map,
  fishing, wild battles, crossing map connections, and saving then continuing the game.
- **FR-009**: Getting off the water MUST return the player to normal walking with the normal
  walking animation.
- **FR-010**: The save file format and size MUST NOT change; saves from before and after the
  change MUST load.
- **FR-011**: The behaviour MUST be identical in Red and Blue, and in the debug build.
- **FR-012**: All three ROM targets (red, blue, blue_debug) MUST build without errors.
- **FR-013**: All other surfing behaviour (music, collisions, encounters, getting off,
  failure messages) MUST remain unchanged.

### Key Entities

- **Surf method**: Which way the current surf session was started: SURFBOARD from the bag, or
  the Surf field move / forced surfing. Determines appearance and message. It must persist
  across saves while surfing and be reset at the start of every surf session.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In 100% of steps taken on the SURFBOARD in all four directions, the player
  character sprite is shown facing the direction of travel and no walking frame appears.
- **SC-002**: In 100% of surf sessions started with the Surf field move or Seafoam currents,
  the Seel sprite and its original animation are shown.
- **SC-003**: All six sprite-reload triggers in User Story 4 leave the board appearance
  intact on every attempt.
- **SC-004**: The SURFBOARD "got on" message is shown on every successful use from the bag,
  and fits in the message box without truncation.
- **SC-005**: All three ROMs build on the first attempt from a clean checkout, and an existing
  save file continues to load in each.

## Assumptions

- "SURFBOARD" in the message is the item's name written in full; the user's "<SURFBOARD>" is
  read as the item name, not a separate placeholder.
- The message wraps over two lines in the style of the original: "<PLAYER> got on" then
  "the SURFBOARD!".
- No new graphics are needed: the board look reuses the player's existing standing frames.
- Using the SURFBOARD from the bag needs no badge or Pokémon that knows Surf, matching the
  current item behaviour.
- No message is added for getting off the SURFBOARD; the original game shows none.
- Forced surfing in Seafoam Islands always uses the Seel appearance, even if the player was
  last on the SURFBOARD.
- Byte-identical output with the original ROMs is not required (constitution Principle II).
