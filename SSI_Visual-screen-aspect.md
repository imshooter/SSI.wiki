# SSI_Visual\screen-aspect

```pawn
#include <SSI_Visual\screen-aspect>
```

## Requirements

- `SSI\hooks`

## Quick Start

The shape of the screen of a player, for textdraws that keep their own shape
on any screen.

The game stretches the 640x448 canvas of textdraws over the whole screen, so
one canvas unit is taller than it is wide by a different amount on 4:3, 16:10
and 16:9. A square needs fewer columns than rows on a wide screen:

```pawn
new const
    Float:height = 20.0,
    Float:width = GetPlayerColumnsForRows(playerid, height)
;
```

The resolution changes nothing: the canvas grows with the screen, so every
shape keeps its proportions in pixels at any size.

- The aspect comes from `GetPlayerCameraAspectRatio`, which is the real
  screen only with the Widescreen Fix. Without it the game reports 1.3333 or
  1.7764, its own widescreen option, whatever the screen is. The official
  client is asked whether it runs the fix when it connects. Until it answers,
  and for other clients, those two values are taken as the option. A screen
  that is not known gives `SCREEN_ASPECT_DEFAULT`.
- The client sends `(aspect - 1) * 255` in one byte, so a screen wider than
  2:1 comes back less 256/255. A value between 1.30 and 1.40 other than 4:3
  is taken as such a screen.

## API

### `GetPlayerScreenAspect`

```pawn
forward Float:GetPlayerScreenAspect(playerid);
```

The aspect of the screen of a player, as width over height.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |

**Returns**

- the aspect
- `SCREEN_ASPECT_DEFAULT` when it is not known

### `IsPlayerScreenAspectKnown`

```pawn
forward bool:IsPlayerScreenAspectKnown(playerid);
```

Whether the game of a player reports the real shape of its screen, which it does with the Widescreen Fix.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |

**Returns**

- `true` it is known
- `false` `GetPlayerScreenAspect` gives `SCREEN_ASPECT_DEFAULT`

### `GetPlayerColumnsForRows`

```pawn
forward Float:GetPlayerColumnsForRows(playerid, Float:rows);
```

How many canvas columns are as long on the screen of a player as a number of canvas rows.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `rows` | The length in rows. |

**Returns**

The length in columns.

### `GetColumnsForRows`

```pawn
forward Float:GetColumnsForRows(Float:rows, Float:aspect);
```

How many canvas columns are as long on a screen of an aspect as a number of canvas rows, for an aspect read once and used many times.

| Parameter | Description |
| --- | --- |
| `rows` | The length in rows. |
| `aspect` | The aspect, as width over height. |

**Returns**

The length in columns.

### `GetPlayerWidescreenFix`

```pawn
forward SCREEN_FIX:GetPlayerWidescreenFix(playerid);
```

Whether the game of a player runs the Widescreen Fix.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |

**Returns**

- `SCREEN_FIX_PRESENT` or `SCREEN_FIX_ABSENT`, as it answered
- `SCREEN_FIX_UNKNOWN` until it answers, and for clients that
  are not the official one

## Events

### `OnPlayerWidescreenFixChecked`

```pawn
event OnPlayerWidescreenFixChecked(playerid, SCREEN_FIX:fix);
```

The game of a player answered whether it runs the Widescreen Fix, so its screen may be known from now on.

The return value is not used.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `fix` | `SCREEN_FIX_PRESENT` or `SCREEN_FIX_ABSENT`. |
