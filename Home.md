# SSI

> [!NOTE]
> Experimental version, already running in production. Made with Claude Opus 5.5.

SSI is a set of Pawn libraries for open.mp, built the way YSI is. The libraries live in the `SSI` folder, the inline versions of plugin functions in `SSI_Extra`, the player libraries in `SSI_Player`, the vehicle libraries in `SSI_Vehicle`, the textdraw libraries in `SSI_Visual`, and the libraries of the map in `SSI_World`. Each one is included by its folder and name:

```pawn
#include <SSI\collection>
#include <SSI\command>
#include <SSI\hooks>
```

## Guides

* [Installation](Installation) lists what each library needs and the order of the includes.
* [Conventions](Conventions) explains the names, tags, events and macros every library shares.
* [Troubleshooting](Troubleshooting) covers the errors seen most often and how to solve them.
* [Performance](Performance) compares SSI with YSI and PawnPlus, with and without a JIT.

## Libraries

### SSI

| Library | Description |
| --- | --- |
| [amx](SSI-amx) | Access to the memory of the script beyond its data, for the libraries that read or write code at run time: the code as the server relocated it, and the header with its table of publics. |
| [bits](SSI-bits) | Sets of bits, as y_bit keeps them: one bit for each id up to a size, 32 to a cell. |
| [collection](SSI-collection) | Collections: the structures of these libraries under one name, as y_iterate keeps every iterator under `Iterator:`. |
| [command](SSI-command) | Commands, as Pawn.CMD and y_commands keep them: a function for each command, found by its name when a player types it. |
| [dictionary](SSI-dictionary) | Dictionaries hold a value for each key. |
| [extra](SSI-extra) | Extra data: values kept on the ids of something else, with a row of cells for each id and a column for each name. |
| [group](SSI-group) | Groups of players, as y_groups keeps them: a name, its members and what they may do. |
| [hooks](SSI-hooks) | Hooks, as in y_hooks: any number of functions for one callback, and hooks that replace a native or a function. |
| [inline](SSI-inline) | Inline functions: a function written inside another, that reads and changes the arguments of the outer function and the locals it had where the inline is written, and can be called after the outer function returned, as by a timer. |
| [iterator](SSI-iterator) | The ids the server hands out, in collections this script walks with `foreach`, as y_foreach keeps its iterators. |
| [queue](SSI-queue) | Queues hand out the rows of an array and take them back first in, first out. |
| [schedule](SSI-schedule) | Schedules hold a time for each id. |
| [string](SSI-string) | Strings changed in place and compared, beyond the natives of open.mp. |
| [task](SSI-task) | Functions that run on their own every so many milliseconds, as the tasks of y_timers. |
| [test](SSI-test) | Tests, as in y_testing: functions declared with `test` that the script runs one after another when it starts, with checks that print what failed and where. |
| [unique](SSI-unique) | Unique names: every `#include <SSI\unique>` moves on to a new suffix of two characters, and `SSI_UNIQUE<prefix...suffix>` writes the current one where the `...` is. |
| [va](SSI-va) | Variable arguments: `___(n)` passes on the arguments a function got, from its `n`th on, anywhere among the arguments of a call, as y_va's `___`. |
| [version](SSI-version) | The version shared by the SSI libraries and their startup banner. |

### SSI_Extra

| Library | Description |
| --- | --- |
| [inline-argon2](SSI_Extra-inline-argon2) | Hashing and checking passwords with Argon2id through the async_crypto plugin, answered by an inline. |
| [inline-bcrypt](SSI_Extra-inline-bcrypt) | Hashing and checking passwords with bcrypt, answered by an inline. |
| [inline-dialog](SSI_Extra-inline-dialog) | Dialogs answered by an inline. |
| [inline-mysql](SSI_Extra-inline-mysql) | Queries of the mysql plugin answered by an inline. |
| [inline-object](SSI_Extra-inline-object) | Dynamic objects that call an inline when they finish moving, while a player edits them, or when a player selects one. |
| [inline-pg](SSI_Extra-inline-pg) | Queries of the omp-postgresql component answered by an inline, with every value sent apart from the query, so nothing is ever escaped. |
| [inline-timers](SSI_Extra-inline-timers) | Timers that call an inline. |

### SSI_Player

| Library | Description |
| --- | --- |
| [animation-preload](SSI_Player-animation-preload) | Animation libraries loaded ahead. |
| [fps](SSI_Player-fps) | Frames per second of each player's game. |

### SSI_Vehicle

| Library | Description |
| --- | --- |
| [colour](SSI_Vehicle-colour) | The 128 paint colours of the game, from `carcols.dat`, as RGBA for drawing a swatch of them. |
| [components](SSI_Vehicle-components) | The tuning parts of the game: their type, name, price, shop and pair, and which vehicle models take each one. |
| [forklift](SSI_Vehicle-forklift) | Crates a forklift lifts, carries and stacks. |
| [freight](SSI_Vehicle-freight) | Freight that rides in the back of a vehicle, each piece in a slot of a grid set for that vehicle. |
| [math](SSI_Vehicle-math) | The geometry of a vehicle in the world: its speed, whether it lies on its roof, and where a point of its body, its bonnet, boot or a wheel is as it leans and turns. |
| [model](SSI_Vehicle-model) | Name, category and flags of every vehicle model, read by model id. |
| [neon](SSI_Vehicle-neon) | Neon under a vehicle: two tubes of a colour along its sides, or one down the middle of a model narrower than `VEHICLE_NEON_NARROW`, such as a motorbike. |
| [objective](SSI_Vehicle-objective) | Marks the vehicle a player was sent to with the yellow arrow and a radar blip. |
| [parts](SSI_Vehicle-parts) | The parts of a vehicle one at a time: some parameters, a door, window, tyre, lamp or panel is set while the others keep what the game has. |
| [speed-camera](SSI_Vehicle-speed-camera) | Speed cameras: a pole by the road and a sphere of streamer area around it. |

### SSI_Visual

| Library | Description |
| --- | --- |
| [bar](SSI_Visual-bar) | Bars of a player that fill from one side as a value goes from its minimum to its maximum, as the health and armour of the game do. |
| [screen-aspect](SSI_Visual-screen-aspect) | The shape and size of the screen of a player, for textdraws that keep their own shape on any screen. |

### SSI_World

| Library | Description |
| --- | --- |
| [map-file](SSI_World-map-file) | Loads a map file kept in scriptfiles, so a map is changed without touching the gamemode. |
| [zone](SSI_World-zone) | The named zones of the map of San Andreas, the ones the story mode writes at the corner of the screen. |
