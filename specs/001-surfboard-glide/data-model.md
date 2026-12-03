# Data Model: Surfboard Glide Appearance

## Surf method flag

| Field | Location | Values |
|---|---|---|
| `BIT_SURFBOARD_SURFING` | bit 2 of `wStatusFlags1` (saved main data) | 1 = surfing on the bag SURFBOARD; 0 = Seel (field move or forced) |

The flag only means something while `wWalkBikeSurfState == 2` (surfing). Readers MUST check
both values.

## State transitions

| Event | `wWalkBikeSurfState` | Flag |
|---|---|---|
| SURFBOARD used from bag, surf starts | 0 → 2 | set |
| Surf field move used, surf starts | 0 → 2 | cleared |
| Seafoam current forces surfing | → 2 | cleared |
| Getting off via bag SURFBOARD or Surf field move | 2 → 0 | cleared |
| Blackout, Fly, Dig, Escape Rope, Teleport, map scripts | → 0 | unchanged (ignored while not surfing; overwritten at next surf start) |
| Fishing animation (temporary) | 2 → 0 → 2 | unchanged |
| Save, then continue | preserved | preserved |

## Derived appearance

| Surf state | Flag | Sprite graphics | Leg animation | "got on" message |
|---|---|---|---|---|
| 2 | 1 | player (`RedSprite`) | frozen on standing frame | "<PLAYER> got on the SURFBOARD!" |
| 2 | 0 | Seel | original | "<PLAYER> got on <POKéMON>!" |
| 0 or 1 | any | walking or bike (original) | original | n/a |
