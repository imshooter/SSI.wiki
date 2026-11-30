# SSI_Visual\bar

```pawn
#include <SSI_Visual\bar>
```

## Requirements

- `SSI\collection`
- `SSI_Visual\screen-aspect`
- `SSI\hooks`

## Quick Start

Bars of a player that fill from one side as a value goes from its minimum
to its maximum, as the health and armour of the game do.

```pawn
new const
    Bar:barid = CreatePlayerBar(playerid, 548.0, 58.0, 60.0, 9.0)
;

SetPlayerBarValue(playerid, barid, 75.0);
ShowPlayerBar(playerid, barid);
```

- A bar is a border, a background inside it and a fill over the background,
  three sprites, or two for a border of `0.0`. The border and the padding
  between the background and the fill are given in canvas rows and drawn as
  long across, so they look the same on every side on any screen. Once the
  resolution of the player is known, the bar is laid out in whole pixels and
  the border and the padding take the same number of pixels on every side.
- `BAR_ANCHOR_NONE` stretches with the canvas, as any textdraw. The other
  anchors keep the shape the bar has on a 16:9 screen and its distance to
  the left edge, the centre or the right edge in the same proportion, as the
  Widescreen Fix holds the HUD of the game.
- A hidden bar sends nothing until it is shown. A shown bar is drawn again
  when it changes, and when its player's game answers whether it runs the
  Widescreen Fix. A new value sends only the fill, nothing when it fills the
  same, and draws the whole bar again first when the screen of the player
  changed shape.

![Horizontal bars filling to the right and to the left](https://raw.githubusercontent.com/imshooter/SSI/main/demo/SSI_Visual-bar-1-horizontal.gif) ![Vertical bars filling up and down](https://raw.githubusercontent.com/imshooter/SSI/main/demo/SSI_Visual-bar-2-vertical.gif) ![Four bars growing out from the centre, one in each direction](https://raw.githubusercontent.com/imshooter/SSI/main/demo/SSI_Visual-bar-3-cross.gif)

## API

### `CreatePlayerBar`

```pawn
forward Bar:CreatePlayerBar(playerid, Float:x, Float:y, Float:width, Float:height, Float:border = BAR_DEFAULT_BORDER, borderColour = BAR_DEFAULT_BORDER_COLOUR, backgroundColour = BAR_DEFAULT_BACKGROUND_COLOUR, fillColour = BAR_DEFAULT_FILL_COLOUR, BAR_DIRECTION:direction = BAR_DIRECTION_RIGHT, BAR_ANCHOR:anchor = BAR_ANCHOR_NONE);
```

Create a bar for a player, hidden, empty, from `0` to `100`.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `x` | The left edge, in canvas columns. |
| `y` | The top edge, in canvas rows. |
| `width` | The width, in canvas columns. |
| `height` | The height, in canvas rows. |
| `border` | How thick the border is, in canvas rows, `0.0` for none, which takes no textdraw. |
| `borderColour` | The border, as RGBA. |
| `backgroundColour` | The empty part, as RGBA. |
| `fillColour` | The fill, as RGBA. |
| `direction` | Where the fill grows to. |
| `anchor` | What the bar holds to on screens other than 16:9. |

**Returns**

- the bar
- `INVALID_BAR_ID` when:
    + the player is not connected
    + `border` is negative
    + they have `MAX_PLAYER_BARS` bars already
    + they have no player textdraws left

### `DestroyPlayerBar`

```pawn
forward bool:DestroyPlayerBar(playerid, Bar:barid);
```

Destroy a bar of a player.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

**Returns**

- `true` it was destroyed
- `false` it does not exist

### `IsValidPlayerBar`

```pawn
forward bool:IsValidPlayerBar(playerid, Bar:barid);
```

Whether a bar of a player exists.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

### `ShowPlayerBar`

```pawn
forward bool:ShowPlayerBar(playerid, Bar:barid);
```

Show a bar to its player.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

**Returns**

- `true` it is shown
- `false` it does not exist

### `HidePlayerBar`

```pawn
forward bool:HidePlayerBar(playerid, Bar:barid);
```

Hide a bar from its player.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

**Returns**

- `true` it is hidden
- `false` it does not exist

### `IsPlayerBarShown`

```pawn
forward bool:IsPlayerBarShown(playerid, Bar:barid);
```

Whether a bar is shown to its player.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

### `SetPlayerBarValue`

```pawn
forward bool:SetPlayerBarValue(playerid, Bar:barid, Float:value);
```

Set the value of a bar, kept within its range.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `value` | The value. |

**Returns**

- `true` it was set
- `false` the bar does not exist

### `GetPlayerBarValue`

```pawn
forward Float:GetPlayerBarValue(playerid, Bar:barid);
```

The value of a bar.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

**Returns**

- the value
- `0.0` the bar does not exist

### `SetPlayerBarRange`

```pawn
forward bool:SetPlayerBarRange(playerid, Bar:barid, Float:minimum, Float:maximum);
```

Set the values at which a bar is empty and full. Its value is kept within them.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `minimum` | The value of an empty bar. |
| `maximum` | The value of a full bar. |

**Returns**

- `true` it was set
- `false` the bar does not exist, or `maximum` is not above
  `minimum`

### `GetPlayerBarRange`

```pawn
forward bool:GetPlayerBarRange(playerid, Bar:barid, &Float:minimum, &Float:maximum);
```

The values at which a bar is empty and full.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `minimum` | The value of an empty bar. |
| `maximum` | The value of a full bar. |

**Returns**

- `true` they were read
- `false` the bar does not exist

### `SetPlayerBarColours`

```pawn
forward bool:SetPlayerBarColours(playerid, Bar:barid, border, background, fill);
```

Paint a bar, as RGBA.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `border` | The border. |
| `background` | The empty part. |
| `fill` | The fill. |

**Returns**

- `true` it was painted
- `false` the bar does not exist

### `GetPlayerBarColours`

```pawn
forward bool:GetPlayerBarColours(playerid, Bar:barid, &border, &background, &fill);
```

The colours of a bar, as RGBA.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `border` | The border. |
| `background` | The empty part. |
| `fill` | The fill. |

**Returns**

- `true` they were read
- `false` the bar does not exist

### `SetPlayerBarPosition`

```pawn
forward bool:SetPlayerBarPosition(playerid, Bar:barid, Float:x, Float:y);
```

Move a bar.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `x` | The left edge, in canvas columns. |
| `y` | The top edge, in canvas rows. |

**Returns**

- `true` it was moved
- `false` the bar does not exist

### `GetPlayerBarPosition`

```pawn
forward bool:GetPlayerBarPosition(playerid, Bar:barid, &Float:x, &Float:y);
```

Where a bar was put, as it is drawn on a 16:9 screen.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `x` | The left edge, in canvas columns. |
| `y` | The top edge, in canvas rows. |

**Returns**

- `true` it was read
- `false` the bar does not exist

### `SetPlayerBarSize`

```pawn
forward bool:SetPlayerBarSize(playerid, Bar:barid, Float:width, Float:height);
```

Resize a bar.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `width` | The width, in canvas columns. |
| `height` | The height, in canvas rows. |

**Returns**

- `true` it was resized
- `false` the bar does not exist

### `GetPlayerBarSize`

```pawn
forward bool:GetPlayerBarSize(playerid, Bar:barid, &Float:width, &Float:height);
```

The size given to a bar, as it is drawn on a 16:9 screen.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `width` | The width, in canvas columns. |
| `height` | The height, in canvas rows. |

**Returns**

- `true` it was read
- `false` the bar does not exist

### `SetPlayerBarBorder`

```pawn
forward bool:SetPlayerBarBorder(playerid, Bar:barid, Float:thickness);
```

Set how thick the border of a bar is, `0.0` for none, which takes no textdraw. A border given to a bar without one makes its boxes again, so that the border is drawn under them.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `thickness` | The thickness, in canvas rows. |

**Returns**

- `true` it was set
- `false` when:
    + the bar does not exist
    + `thickness` is negative
    + a new border found no player textdraws left

### `GetPlayerBarBorder`

```pawn
forward Float:GetPlayerBarBorder(playerid, Bar:barid);
```

How thick the border of a bar is, in canvas rows.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

**Returns**

- the thickness
- `0.0` the bar does not exist

### `SetPlayerBarPadding`

```pawn
forward bool:SetPlayerBarPadding(playerid, Bar:barid, Float:padding);
```

Set the gap between the background of a bar and its fill.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `padding` | The gap, in canvas rows. |

**Returns**

- `true` it was set
- `false` the bar does not exist, or `padding` is negative

### `GetPlayerBarPadding`

```pawn
forward Float:GetPlayerBarPadding(playerid, Bar:barid);
```

The gap between the background of a bar and its fill, in canvas rows.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

**Returns**

- the gap
- `0.0` the bar does not exist

### `SetPlayerBarDirection`

```pawn
forward bool:SetPlayerBarDirection(playerid, Bar:barid, BAR_DIRECTION:direction);
```

Set where the fill of a bar grows to.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `direction` | The direction. |

**Returns**

- `true` it was set
- `false` the bar does not exist

### `GetPlayerBarDirection`

```pawn
forward BAR_DIRECTION:GetPlayerBarDirection(playerid, Bar:barid);
```

Where the fill of a bar grows to.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

**Returns**

- the direction
- `BAR_DIRECTION_RIGHT` the bar does not exist

### `SetPlayerBarAnchor`

```pawn
forward bool:SetPlayerBarAnchor(playerid, Bar:barid, BAR_ANCHOR:anchor);
```

Set what a bar holds to on screens other than 16:9.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |
| `anchor` | The anchor. |

**Returns**

- `true` it was set
- `false` the bar does not exist

### `GetPlayerBarAnchor`

```pawn
forward BAR_ANCHOR:GetPlayerBarAnchor(playerid, Bar:barid);
```

What a bar holds to on screens other than 16:9.

| Parameter | Description |
| --- | --- |
| `playerid` | The player. |
| `barid` | The bar. |

**Returns**

- the anchor
- `BAR_ANCHOR_NONE` the bar does not exist
