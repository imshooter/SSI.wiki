# SSI_Visual\screen-aspect

```pawn
#include <SSI_Visual\screen-aspect>
```

## Requirements

- `SSI\hooks`

## Quick Start

The shape and size of the screen of a player, for textdraws that keep their
own shape on any screen.

The game stretches the 640x448 canvas of textdraws over the whole screen, so
one canvas unit is taller than it is wide by a different amount on 4:3, 16:10
and 16:9. A square needs fewer columns than rows on a wide screen:

```pawn
new const
    Float:height = 20.0,
    Float:width = GetPlayerColumnsForRows(playerid, height)
;
```

- The official client is asked for its resolution when it connects, through
  client checks, which give back four bits of each byte read. Its width and
  height are read as integers, its width as a float and its height over 448,
  which the Widescreen Fix multiplies by its HudHeightScale. The sizes those
  bits allow are narrowed by the aspect with the fix, or else by the usual
  resolutions, and a width tied with the next goes to the even one. A size
  found that way, or given with `SetPlayerScreenSize`, makes the aspect exact
  and lets a script lay textdraws out in whole pixels.
- Without a size, the aspect comes from `GetPlayerCameraAspectRatio`, which is
  the real screen only with the Widescreen Fix. Without it the game reports
  1.3333 or 1.7764, its own widescreen option, whatever the screen is. The
  client is asked whether it runs the fix. Until it answers, and for other
  clients, those two values are taken as the option. A screen that is not
  known gives `SCREEN_ASPECT_DEFAULT`.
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

- the aspect, exact when the size is known
- `SCREEN_ASPECT_DEFAULT` when it is not known

### `IsPlayerScreenAspectKnown`

```pawn
forward bool:IsPlayerScreenAspectKnown(playerid);
```

Whether the shape of the screen of a player is known, from its size or from the Widescreen Fix.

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

### `GetPlayerScreenSize`

```pawn
forward bool:GetPlayerScreenSize(playerid, &width = 0, &height = 0);
```

The resolution of the game of a player, in pixels.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `width` | The width. |
| `height` | The height. |

**Returns**

- `true` it is known
- `false` when:
    + the player is not connected
    + the client did not answer, or is not the official one
    + more than one size fits its answers

### `SetPlayerScreenSize`

```pawn
forward bool:SetPlayerScreenSize(playerid, width, height);
```

Tell the resolution of the game of a player, as a script asks them when `GetPlayerScreenSize` does not know it.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `width` | The width, in pixels. |
| `height` | The height, in pixels. |

**Returns**

- `true` it was set
- `false` when:
    + the player is not connected
    + the size is out of range
    + the client answered, and its answers rule the size out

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

### `OnPlayerScreenSizeFound`

```pawn
event OnPlayerScreenSizeFound(playerid, width, height);
```

The resolution of the game of a player became known, found from its answers or set.

The return value is not used.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `width` | The width, in pixels. |
| `height` | The height, in pixels. |
