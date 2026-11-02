# Performance

SSI measured against YSI, PawnPlus and Pawn.CMD, with and without a JIT, from everyday sizes up to extreme ones. Every number is the time of one operation, so lower is better, and the best of each row is in bold.

## Highlights

* **Groups.** Joining and leaving a group takes 0.7 µs with the JIT and 6.6 µs without it. y_groups takes about 800 µs, about 120 times longer even without the JIT.
* **Full pools.** Taking an id from a pool with 99000 of 100000 ids in use takes 31 ns with the JIT and 0.3 µs without it. `Iter_Alloc` of y_iterate looks for a free slot from the start, so it takes 733 µs with the JIT and 4.65 ms without it.
* **Hooks.** A callback with 100 hooks costs 8 ns more per hook with the JIT and 28 ns without it. y_hooks costs 36 ns, and a PawnPlus callback handler about 1.9 µs.
* **Dictionaries.** With the JIT, SSI reads a number key about 5 to 7 times faster than a PawnPlus map, and a text key about 3 times faster.
* **Inline functions.** Capturing an inline and calling it takes 0.34 µs with the JIT and 2 µs without it, against 2.5 µs for y_inline. A kept inline is called again in 60 ns.
* **Commands.** A command typed by a player, among 1000 commands, takes 2.6 µs with the JIT and 4.2 µs without it, from the moment the server calls the script. Pawn.CMD takes 11 µs for the same command, and y_commands 4.1 µs. Called from the script, an SSI command takes 0.3 to 0.4 µs with the JIT.

SSI does not win everywhere. Counting bits is up to 19% slower than y_bit, and without the JIT a group member is checked about 5% slower than in y_groups. Without the JIT, the natives of PawnPlus also take and give back pool ids, add and remove values and answer `pool_has` faster than SSI collections, and the PawnPlus map inserts, removes and reads text keys faster than the SSI dictionary. With the JIT, SSI is faster in every one of those PawnPlus cases. The tables below show every case.

## How it was measured

* Every operation runs in a loop until 250 ms pass, and the cost of an empty loop is taken away. Each script runs once without counting, so code that a library rewrites at run time is in place, then five more times, each in its own callback. The whole suite ran three times, and each number is the median of those 15 rounds.
* Each benchmark checks that the work was done: that every hook ran, that every command and inline was called and that every key went in. A library that skips work fails the check instead of looking fast.
* Measured on one computer, on open.mp 1.6.7, with scripts compiled by the community compiler 3.10.11 with `-d0 -;+ -(+`. Versions: YSI 5.10.0006, PawnPlus 1.5.2.
* Rows that run the same code on every side, as `format` called directly, show how much a measure moves between runs: up to about 10%.
* Every run loads the same plugins: PawnPlus, streamer and chrono. Loading PawnPlus makes every callback started by the server slower, so the cost of a callback in the hooks table includes it for all three.
* **JIT** is [PawnJIT](https://github.com/1therealcloud/PawnJIT) 0.54.3.0 with changes of our own, made so it runs SSI and code that rewrites itself. The changes were not sent to the project as a pull request. **VM** is the interpreter of open.mp, with the same server and scripts.
* `*` marks YSI code that ran in the interpreter while the JIT was on. YSI rewrites its code as it starts and as it runs, and this build of the JIT hands a script back to the interpreter when that happens. Those numbers are close to the ones of the VM column.
* `failed` marks a case where the library did not do the work: y_inline called about 1 in 20 of the inlines that capture 32 locals, without an error.

The scripts are in the [benchmarks](https://github.com/imshooter/SSI/tree/main/benchmarks) folder of the repository, so every number here can be checked.

## Hooks

A public `OnBench` called with `CallLocalFunction`, with 10 or 100 hooks. The PawnPlus side registers a handler with `pawn_register_callback` for each hook, which is the way PawnPlus hooks a callback.

| Operation | SSI JIT | YSI JIT | PawnPlus JIT | SSI VM | YSI VM | PawnPlus VM |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Callback with 10 hooks | **2.1 µs** | 2.4 µs * | 22 µs | 2.3 µs | **2.3 µs** | 22 µs |
| Callback with 100 hooks | **2.8 µs** | 5.5 µs * | 194 µs | **4.9 µs** | 5.4 µs | 191 µs |
| Each hook, with 100 hooks | **7.6 ns** | 35.8 ns * | 1.9 µs | **28.3 ns** | 36.2 ns | 1.9 µs |

## Collections

`Collection:` of SSI, `Iterator:` of y_iterate and `Pool:` of PawnPlus, at 4096 ids with half in use and at 100000 ids with 99000 in use. Taking an id is `Collection_Alloc`, `Iter_Alloc` and `pool_add`, and the values of the last test are added and removed in a second collection of each.

| Operation | SSI JIT | YSI JIT | PawnPlus JIT | SSI VM | YSI VM | PawnPlus VM |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Take and give back an id, 99000 of 100000 used | **30.7 ns** | 733 µs | 104 ns | 289 ns | 4.65 ms | **113 ns** |
| Contains, 100000 ids | **4.7 ns** | 5.5 ns | 36.0 ns | 58.4 ns | 78.8 ns | **53.3 ns** |
| Remove and add a value, 100000 values | **35.4 ns** | 105 µs | 114 ns | 361 ns | 767 µs | **123 ns** |
| Walk, per id, 99000 ids | **3.4 ns** | 3.6 ns | 382 ns | **24.1 ns** | 28.1 ns | 394 ns |
| Take and give back an id, 2048 of 4096 used | **30.5 ns** | 15 µs | 102 ns | 293 ns | 97 µs | **109 ns** |
| Contains, 4096 ids | **4.7 ns** | 5.7 ns | 33.7 ns | 57.0 ns | 74.7 ns | **50.6 ns** |
| Remove and add a value, 4096 values | **34.7 ns** | 155 ns | 106 ns | 365 ns | 879 ns | **128 ns** |
| Walk, per id, 2048 ids | **3.5 ns** | 3.7 ns | 370 ns | **24.9 ns** | 28.5 ns | 389 ns |

## Dictionaries

`Dictionary:` of SSI against a PawnPlus `Map:`, with number keys and with text keys of 31 characters. YSI has no dictionary to compare with: y_hashmap keeps its entries in arrays the script declares and fills.

| Operation | SSI JIT | PawnPlus JIT | SSI VM | PawnPlus VM |
| --- | ---: | ---: | ---: | ---: |
| Insert, 100000 number keys | **64.3 ns** | 331 ns | 344 ns | **315 ns** |
| Remove, 100000 number keys | **93.7 ns** | 321 ns | 445 ns | **317 ns** |
| Get, 100000 number keys | **51.6 ns** | 243 ns | **182 ns** | 267 ns |
| Missing key, 100000 number keys | **64.2 ns** | 201 ns | 240 ns | **212 ns** |
| Set a key that is there, 100000 number keys | **70.1 ns** | 395 ns | **194 ns** | 398 ns |
| Insert, 4096 number keys | **26.6 ns** | 177 ns | 260 ns | **188 ns** |
| Remove, 4096 number keys | **41.0 ns** | 180 ns | 338 ns | **199 ns** |
| Get, 4096 number keys | **17.3 ns** | 115 ns | **107 ns** | 144 ns |
| Missing key, 4096 number keys | **24.2 ns** | 97.3 ns | 140 ns | **111 ns** |
| Set a key that is there, 4096 number keys | **19.5 ns** | 246 ns | **120 ns** | 258 ns |
| Insert, 20000 text keys | **284 ns** | 648 ns | 1.1 µs | **671 ns** |
| Remove, 20000 text keys | **252 ns** | 1.0 µs | 1.4 µs | **1.1 µs** |
| Get, 20000 text keys | **215 ns** | 712 ns | 1.1 µs | **784 ns** |
| Missing key, 20000 text keys | **194 ns** | 596 ns | 771 ns | **630 ns** |
| Set a key that is there, 20000 text keys | **238 ns** | 817 ns | 1.2 µs | **897 ns** |
| Insert, 4096 text keys | **258 ns** | 560 ns | 967 ns | **597 ns** |
| Remove, 4096 text keys | **217 ns** | 962 ns | 1.2 µs | **980 ns** |
| Get, 4096 text keys | **198 ns** | 654 ns | 991 ns | **661 ns** |
| Missing key, 4096 text keys | **179 ns** | 538 ns | 714 ns | **563 ns** |
| Set a key that is there, 4096 text keys | **209 ns** | 733 ns | 1.1 µs | **765 ns** |

## Bits

`Bits:` of SSI against `BitArray:` of y_bit, from 1024 bits up to a set of 1048576 bits.

| Operation | SSI JIT | YSI JIT | SSI VM | YSI VM |
| --- | ---: | ---: | ---: | ---: |
| Test a bit | 1.8 ns | **1.6 ns** | **53.1 ns** | 53.3 ns |
| Turn a bit on and off | **6.9 ns** | 7.1 ns | 118 ns | **118 ns** |
| Count, 1024 bits | 406 ns | **382 ns** | 3.7 µs | **3.1 µs** |
| Walk 64 bits on of 1024 | **1.3 µs** | 1.4 µs | 11 µs | **10 µs** |
| Walk, per bit, 512 of 1024 on | **18.9 ns** | 20.2 ns | 150 ns | **148 ns** |
| Count, 1048576 bits | 321 µs | **304 µs** | 3.57 ms | **2.94 ms** |
| Walk 64 bits on of 1048576 | 75 µs | **73 µs** | 912 µs | **847 µs** |

## Variable arguments

`format` called directly, and through a wrapper that passes its arguments on with `___`, from SSI and from y_va.

| Operation | SSI JIT | YSI JIT | SSI VM | YSI VM |
| --- | ---: | ---: | ---: | ---: |
| Format, 3 values, called directly | **128 ns** | 129 ns | 154 ns | **150 ns** |
| Format, 3 values, through a wrapper | **176 ns** | 204 ns | **273 ns** | 331 ns |
| Format, 16 values, called directly | **499 ns** | 501 ns | 619 ns | **557 ns** |
| Format, 16 values, through a wrapper | 560 ns | **554 ns** | **728 ns** | 778 ns |

## Inline functions

An inline that reads a local of the function around it, captured and called at once, kept and called later, and called again. Each capture is made in a function that returns, as in a real script.

| Operation | SSI JIT | YSI JIT | SSI VM | YSI VM |
| --- | ---: | ---: | ---: | ---: |
| Capture and call at once | **343 ns** | 2.5 µs * | **2.0 µs** | 2.5 µs |
| Capture, keep, call later and free | **341 ns** | 5.1 µs * | **1.9 µs** | 5.2 µs |
| Call a kept inline again | **60.3 ns** | 344 ns * | **313 ns** | 342 ns |
| Capture 32 locals and call at once | **406 ns** | failed | **2.6 µs** | failed |

## Commands

1000 commands, the first 30 restricted to a chain of three groups, run with `Command_Run` of SSI, `Command_ReProcess` of y_commands and `PC_EmulateCommand` of Pawn.CMD. Pawn.CMD has no groups, so its restricted commands keep a rank in their flags, which `OnPlayerCommandReceived` compares with the rank of the player, the way it is usually done.

`PC_EmulateCommand` goes the whole way a typed command goes, while `Command_Run` and `Command_ReProcess` are called from the script. The row "typed by a player" sends the same command through `OnPlayerCommandText` for SSI and y_commands, so all three start where the server starts. Pawn.CMD calls into the script for each command, and PawnPlus makes each of those calls slower. Without PawnPlus loaded, Pawn.CMD still takes about 9 µs for a command and 7 µs for an unknown one.

| Operation | SSI JIT | YSI JIT | Pawn.CMD JIT | SSI VM | YSI VM | Pawn.CMD VM |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Allowed through 2 parent groups, 1000 commands | **317 ns** | 1.4 µs * | 11 µs | **1.3 µs** | 1.4 µs | 11 µs |
| Free, the last of 1000 commands | **372 ns** | 1.7 µs * | 11 µs | 1.7 µs | **1.7 µs** | 11 µs |
| Typed by a player, the last of 1000 commands | **2.6 µs** | 4.1 µs * | 11 µs | 4.2 µs | **4.1 µs** | 11 µs |
| Denied, 1000 commands | **306 ns** | 1.3 µs * | 4.3 µs | 1.3 µs | **1.3 µs** | 4.2 µs |
| Unknown, 1000 commands | **263 ns** | 1.6 µs * | 8.6 µs | **1.2 µs** | 1.6 µs | 8.3 µs |

## Groups

Three groups where each counts as a member of the one above it, and a chain of 16 groups.

| Operation | SSI JIT | YSI JIT | SSI VM | YSI VM |
| --- | ---: | ---: | ---: | ---: |
| Join and leave a group | **614 ns** | 692 µs * | **5.9 µs** | 694 µs |
| Join and leave the end of a chain of 16 groups | **1.2 µs** | 692 µs * | **13 µs** | 691 µs |
| Member through 2 parent groups | **38.4 ns** | 133 ns * | 135 ns | **134 ns** |
| Member through 15 parent groups | **38.6 ns** | 138 ns * | 140 ns | **138 ns** |
