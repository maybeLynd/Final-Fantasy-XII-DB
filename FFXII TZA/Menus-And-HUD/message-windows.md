[Home](../../README.md) / [Menus and HUD](README.md) / Message windows

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Message windows: the script's eight window slots, the text window and its choice lists, the message log, window pictures and the obtained-item notice | system | Menus and HUD | How menus work | How a script message window works: the eight script slots at 0x0215F200 and the verbs that fill them, how a window is opened, stepped each tick through its slot states and closed, the window object and its registry of eight, the typing, page-end cursor and choice list with its hidden options, start row and cancel row, the message log opened with Triangle, the more signals, the pictures a shape window shows and animates, the letterbox mask, hiding windows with the HUD, the message macros, and the obtained-item notice. | 0x0215F200, 0x002E16B0, 0x002E09A0, 0x002E08C0, 0x002A2C00, 0x002A6190, 0x0209C4D0, 0x0209C510 |

## What the player sees

- Conversations and system messages appear in text windows. Text types out, and a cursor at the end of a page waits
  for the confirm button; pressing confirm while the text types shows the rest of the page at once.
- A window can end in a list of choices. Up and Down move the cursor, Triangle with Up or Down jumps to the first or
  last choice, and cancel moves the cursor to the choice the script names as the cancel answer.
- In a conversation window, Triangle opens the message log: the window's earlier pages can be scrolled back through
  and cancel closes the log again.
- Small signals beside the window show which button continues, and some windows show small animated pictures.
- When something is obtained, a "You obtain ...!" window or a battle-log line names it.

## How it works

### The script's eight slots

A script owns eight message slots, records of `0x68` bytes at `0x0215F200` (layout below). Every setter turns a
negative slot number into 0, and all but eight turn one above 7 into 7 (`0x002E1D10`-`0x002E1D1F`, `0x002E1F80` and the
others below). `setaskselectignore`, `setmeswinactive` and `setmeswinhidestatus` do nothing for a slot of 8 or more¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E20D3`-`0x002E20D6`, `0x002E2160`-`0x002E2163`, `0x002E21E0`-`0x002E21E3` |

</details>

Five more setters start with the same test and do nothing for such a slot: `0x002E2010`, which keeps its argument
in bit `0x1` of the window's `+0x40`¹, and the four that store their argument in the slot, `0x002E2050`
at `+0x1C`², `0x002E21A0` at `+0x20`³, `0x002E2120` at `+0x58`⁴ and `0x002E2090` at
`+0x5C`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E2013` |
| ² | `0x002E2053` |
| ³ | `0x002E21A3` |
| ⁴ | `0x002E2123` |
| ⁵ | `0x002E2093` |

</details>

The verbs fill a slot's settings first and
then open its window with `0x002E16B0`; the settings apply to the next window opened in that slot.

| Verb | Id | Setter | What it sets |
|---|---|---|---|
| `mesopenspeed`, `mesopenspeed_1b` | `0x1A`, `0x1B` | `0x002E1D10` | the run lengths, each the value times 33 ms or a negative value kept: `mesopenspeed` (`0x00350B50`) sets the opening run `+0x30` and writes -1 to the closing run `+0x34`; `mesopenspeed_1b` (`0x003510D0`) sets both |
| `askpos`, `debug_mesask_43` | `0x13`, `0x2043` | `0x002E1D50` | the choice list's start row `+0x24`, cancel row `+0x28` and cancel switch `+0x39`, with the flag `+0x3B` |
| `setaskselectignore` | `0x475` | `0x002E20D0` | sets or clears bit value `1 << (n & 31)` of the hidden-choices mask `+0x18` (`0x002E20FE`-`0x002E2110`) |
| `setmeswinactive` | `0x476` | `0x002E2160` | bit `0x1` of `+0x44`: the next window opens without taking the focus |
| `setmeswinhidestatus` | `0x3D3` | `0x002E21E0` | on the open window: 2 sets bit `0x100000` of its `+0x40`, any other value clears it (`0x002A31F0`) |
| `setmesmacro` | `0x1A8` | `0x002E1B70` | entry n of the slot's 32 macros at `0x0215F540 + slot x 0x100`: a kind and a value |
| `updatemesmacro` | `0x1A9` | `0x002E22A0` | re-reads macro n into the open window (`0x002A30B0`) |
| `shapewin`, `debug_meswinrect`, `mes`, `aask_1ff` | `0x17C`, `0x2020`, `0x461`, `0x1FF` | `0x002E1F80` | the window rectangle `+0x10`-`+0x16`, with the flag `+0x3A` |
| `shapewin` | `0x17C` | `0x002E1FD0` | `+0x42`: the window gets picture parts |
| `mes`, `aask_1ff`, `shapewin`, `debug_mesask_43` | | `0x002E1EA0` | the window style `+0x3D` (0-4) |
| `mes`, `aask_1ff` | | `0x002E1F40` | the window kind `+0x3C` |

Verb names and ids are those of the [verb table](../Scripts-And-Script-Commands/verb-table.md). `messync` and
`messync2` (`0x11`, `0x129`) write two popped values to `+0x3E`: the first to bit `0x2` and the second to bit `0x1`
(`0x00357820`, through `0x002E1E70` and `0x002E1E40`).

`shapewin`¹ takes six values with `0x00267E10`, the sixth being the slot². Its calls run in this order: `0x002E1EA0(slot, first)`, `0x002E1D90(slot, 0, 0)`,
`0x002E1F80(slot, fifth, fourth, third, second)`, `0x002E1FD0(slot, 1)`, `0x002E1E40(slot, 0)` and
`0x002E1E70(slot, 0)`³. It ends in a jump to `0x002E16B0(0, slot, 0, 0)`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0033F950` |
| ² | `0x0033F968`-`0x0033F9AA` |
| ³ | `0x0033F9AD`-`0x0033F9F0` |
| ⁴ | `0x0033F9F5`-`0x0033FA18` |

</details>

### Opening a window

`0x002E16B0(actor, slot, text, font)` builds a creation request from the slot and the text, and creates the window¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E194A` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | With an actor, it sets the actor's name-id bit through `0x0032ABF0`. | `0x002E16EB` |
| 2 | The window kind `+0x3C` becomes the request's kind through `0x002E11B0`: 1-15 stay, -5, -4 and -3 become 14, 13 and 15, -1 becomes 16 (the conversation window), any other value 0. The old kind is kept at `+0x40` and `+0x3C` becomes 1. | `0x002E17AD`-`0x002E17B1` |
| 3 | A set rectangle (`+0x3A`) with a width and height of 1 or more is used as given; otherwise the request asks for an automatic size. | `0x002E17C2` |
| 4 | With `+0x30` 0 or above the opening run is `+0x30` and the closing run `+0x34`, or the opening run when `+0x34` is negative; with a negative `+0x30` both are 132 ms. So after `mesopenspeed` a window closes as fast as it opens. A window of kind 0 opens and closes at once. | `0x002E17CF`-`0x002E17F0`<br>`0x002E177E` |
| 5 | If the slot still holds a window, a kind -1 window takes the new text as a further page (`0x002A35B0`, which adds it through `0x002A3250`); any other window is closed and destroyed first. | `0x002E1846`-`0x002E18A5` |
| 6 | After creation: with `+0x42` set, `0x002A2AD0` gives the window `+0x56` picture parts (16 by default); with `+0x3B` set, `0x002A3210` applies `askpos`. | `0x002E1952`-`0x002E1987` |
| 7 | The slot is reset for the next use: state 1, the answers `+0x0C` and `+0x2C` -1, the flags, the mask, the run lengths and the 32 macros cleared. | `0x002E198C`-`0x002E1A25` |

`+0x3F` keeps the value `0x002640D0` reads from the current actor manager (`[0x02099D70]+0x28`).

When step 5 closes a window whose kind was not -1, the close writes `0xFE` to `+0x40` after the new kind was stored
there¹, so a window opened over such a window reports `0xFE` through `0x002E1170`, not its kind.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E17AD`, `0x002E1866` |

</details>

`0x002E04E0(slot, dx, dy)` moves a slot's rectangle and its open window (`+0x98`/`+0x9A`) by the offset once per
open: it does nothing while `+0x60` is set and sets it after the move¹. The open clears
`+0x60`². Its one caller is the gauge placement `0x00407B70`, for slot 6 ([Script gauges](script-gauges.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E0501`-`0x002E052A` |
| ² | `0x002E17A2` |

</details>

### What the open leaves as it was

`0x002E16B0` writes every field of the slot (layout below) except these, which keep their values into the next window:

- the rectangle `+0x10`-`+0x16`, read at `0x002E18C3`-`0x002E18E0`; only its flag `+0x3A` is cleared¹;
- the `askpos` rows `+0x24` and `+0x28` and the cancel switch `+0x39`, read at `0x002E1978`-`0x002E1981`; only their flag
  `+0x3B` is cleared, by the same word write as `+0x3A`²;
- the choice byte `+0x38`, which the drain's close path zeroes³, the style `+0x3D` (read at
  `0x002E174B`) and the `messync` bits `+0x3E`;
- mask `0xFE` of `+0x44`; the open clears bit `0x1` only⁴, and no setter writes the others (`0x002E2160`
  stores `value & 1`);
- the `setshapeanime` animation `+0x46`-`+0x4B` and `+0x50`-`+0x53`, which only `0x003E9440` writes
 ⁵ and only `0x003E9320` reads⁶;
- the bytes `+0x45`, `+0x4D`-`+0x4F` and `+0x64`-`+0x67`, which no instruction reads or writes.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E19A1` |
| ² | `0x002E19A1` |
| ³ | `0x002E0A71`, `0x002E0A9B` |
| ⁴ | `0x002E19AF` |
| ⁵ | `0x003E9451`-`0x003E9468` |
| ⁶ | `0x003E9380`-`0x003E9391` |

</details>

So a slot's style, choice flag and `messync` bits carry over until a verb sets them again, while a rectangle or
`askpos` setting applies to one window only.

The asset path lookups `0x002DF980`, `0x002DF880` and `0x002DF780` could reach the slots only for resource kind 18: that
kind has no path array, only the cell `0x0215F150` below the slots, which nothing writes, and a lookup reads
`[cell + n x 8]` without a bound¹, so a number of 22 or more would land in the slots.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF991` |

</details>

Kind 18 comes only
from a bound id of class `M` (`0x002ED812`; [Script name bindings](../Scripts-And-Script-Commands/script-name-bindings.md)),
and no shipped script names one: no integer literal in the 10,036 script listings lies in
`0x4D0000`-`0x4DFFFF`, and no entry of the 7,578 actor manifests (60,939 entries) has the letter `M`.
Every other caller of `0x002DF980` and `0x002DF880` passes a
fixed kind other than 18, and `0x002DF780` reads a path only for a file the size table sizes, which no kind-18 file
is in any language.

### Slot states

Each tick the request drain `0x002E09A0` ([frame update order](../Engine-Core/frame-update-order.md)) steps
every slot whose state is not 7. `0x002A2A60` reads the window's pager state, the low byte of the window's `+0x180`, and
answers 1 while text is still running (pager states 0, 3, 5 and 7), 3 while a choice list is open (2 and 4) and 2
once the page is done (1, 6 and any other); for pager states 2, 4 and 6 it also returns the cursor or the answer (window `+0x124`).

| State | Set by | Means |
|---:|---|---|
| `1` | `0x002E16B0`; the drain on answer 1 | the text is running |
| `2` | answer 2 with `+0x3E` bits `0x1` and `0x2` clear; with bit `0x1` set, the tick after state 3 | done, the window stays |
| `3` | answer 2 with bit `0x2` set; with bit `0x1` set, a confirm press (`0x002A29A0`, `0x002E0B35`-`0x002E0B4D`); a choice slot on answer 2 | done and acknowledged |
| `4` | answer 3 | a choice list is open |
| `6` | the close paths | closing |
| `7` | the close paths; `0x002E1130` answers 7 for an empty slot | no window |

A slot whose byte `+0x38` is set is a choice slot; `mes` and `aask_1ff` store it from the text section's flag
([EBP text sections](../EBP-Script-Files/ebp-text-sections.md)). While the list is open the drain copies the
cursor to `+0x2C`; on answer 2 it copies the answer to `+0x2C` and `+0x0C` once, guarded by `+0x41`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E0AE3`-`0x002E0B19` |

</details>

`0x002A2A60` returns only 1, 2 or 3, so the drain's arms for 0, 4 and other answers, which write states 0, 5 and 8,
are not taken¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E0AB1`-`0x002E0AD2` |

</details>

`0x002A29A0` reads the eight registry slots `0x0209C4D0`-`0x0209C508` in order, and the first that matches decides: a
window with bit `0x10` of byte `+0x40` set and log mode bits `0x700` of `+0x3E8` non-zero gives 0¹, and a skipping window (`+0x3C5` negative) gives the confirm button, `0x2000`, or `0x4000`
when `0x01FD4A64` is set². When no slot matches it returns the pad word
`0x02AD9E0C` (`0x0036FFD0`, tail jump at `0x002A29DC`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A29B8`-`0x002A29C8` |
| ² | `0x002A29CA`, `0x002A29E4`-`0x002A29F5` |

</details>

The getters the verbs read are `0x002E1130` (the state), `0x002E10F0` (`+0x0C`), `0x002E1080` (`+0x2C`, read by
`mesisselect`), `0x002E1170` (`+0x40`, read by the `aask_1ff` poll `0x0034BDC0`) and `0x002E10C0` (bit `0x1` of `+0x3E`).

### Waiting on a window

`messync`'s poll `0x00348920` calls `0x00357790`, which keeps the script waiting by answering 1
([native commands](../Scripts-And-Script-Commands/native-commands.md): a poll that returns odd keeps waiting):

- state 3 with `+0x3E` bit `0x1` clear: 0, the script goes on and the window stays;
- state 3 with bit `0x1` set: the window is closed with `0x002E08C0` and the wait goes on;
- state 6: it waits only when the call's own flag byte `+0xD` is set;
- state 7: 0;
- any other state: 1.

It also sets `0x022C7F88` to 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035780F` |

</details>

### Closing

`0x002E08C0(slot)` closes a slot's window: it hands the window to `0x002A2720`, below, sets state 6, calls
`0x002F1C50([0x0215F1B6])` when `+0x40` is -1, and writes `0xFE` to `+0x40`. Once `0x002A28B0` answers 0 for the window,
which it does when the window's `+0x40` bit `0x200` is clear or the window fails the registry test below¹, the drain sets state 7, hands the window to `0x002A2830`, clears the slot's window and writes 0
to its choice byte `+0x38`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A28C6`-`0x002A28DD` |
| ² | `0x002E0A2E`-`0x002E0A64`, `0x002E0A8C`-`0x002E0A9B` |

</details>

`0x002A2830` destroys a window that passes the registry test through `0x00245020` only while its `+0x40` bit `0x400` is
clear¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A2846`-`0x002A2858` |

</details>

`0x002E08C0` clamps the slot to 0-7 like the setters¹; the window is the slot's `+0x00`, the
state its `+0x08` and the byte `+0x40` the slot's own². With a window it answers 1³. A slot with no window keeps its state: `0x002E08C0` only writes `0xFE` to `+0x40` and answers 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E08C6`-`0x002E0927` |
| ² | `0x002E08D9`-`0x002E08F8` |
| ³ | `0x002E090D` |
| ⁴ | `0x002E08ED`, `0x002E0929`-`0x002E092B` |

</details>

`0x002E06F0` closes all eight slots the same way. The script unload `0x0032ED80(n)` calls `0x002E0780(n)`, which closes and
destroys at once every window whose `+0x3F` is n¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032EEBF` |

</details>

`0x002A2720(window)` returns at once for a null window¹ and otherwise acts only when its entry, the dword at
`0x0209C4D0` + 8 x its signed byte `+0x3B8`, equals the low 32 bits of the window's address, returning with nothing
written when it does not². It calls the close `0x00244DD0` unless bit `0x100000` of `+0x40` or
bit `0x20` of `+0x7C` is set³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A2723` |
| ² | `0x002A272E`-`0x002A274A` |
| ³ | `0x002A274C`-`0x002A275E` |

</details>

Whether or not it calls the close, it zeroes the window's count of log rows `+0x3C2`¹. Only for a window
that keeps a log, bit `0x10000` of `+0x3E8`, does it clear the `0x280` bytes of log rows at `0x0209C700`² and the published text `0x0209C980`/`0x0209C988`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A278D` |
| ² | `0x002A2763`-`0x002A277E` |
| ³ | `0x002A2783`-`0x002A27A1` |

</details>

`0x002A27C0` hands a window to `0x00244F00` only when it passes the same test¹: `0x00244F00` sets bit
`0x40` of `+0x40`², hands the window to the close `0x00244DD0` when bits `0x1` and `0x20` are both set³, and otherwise sends message 15 when its procedure `+0x00` is set and tears it down now⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A27D6`-`0x002A27DF` |
| ² | `0x00244F0A` |
| ³ | `0x00244F11`-`0x00244F20` |
| ⁴ | `0x00244F25`-`0x00244F39` |

</details>

`0x002A27F0` makes `0x002A2720`'s registry test¹, on a window that is not 0². A window that passes
it gets its `+0x7C` bit `0x800` set and 1 in bits 22-31³ and goes to `0x00244F00`⁴,
so a closing run that `0x00244DD0` starts from state 0 or 3 lasts 1 ms, which is 0 frames⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A2806` |
| ² | `0x002A27F3` |
| ³ | `0x002A2811`-`0x002A281E` |
| ⁴ | `0x002A2821` |
| ⁵ | `0x00244EB0`-`0x00244ED4` |

</details>

### The window object

`0x002A2C00(request)` builds the window as a `0x410`-byte widget with procedure `0x002A6190`¹. Message 1
registers it in the first free entry of the eight pointers at `0x0209C4D0` and keeps the index at `+0x3B8`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A2C10` |
| ² | `0x002A6202`-`0x002A623E` |

</details>

Every entry point, `0x002A2720`, `0x002A27C0`, `0x002A27F0`, `0x002A2830`, `0x002A28B0` and `0x002A2BB0`, returns for a null
window and otherwise checks that the low dword of the window's entry, the dword at `0x0209C4D0` + 8 x its signed byte
`+0x3B8`, equals the low 32 bits of the window's address¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A2723`, `0x002A27C3`, `0x002A27F3`, `0x002A2833`, `0x002A28B3`, `0x002A2BB3`, `0x002A2742`, `0x002A27D6`, `0x002A2806`, `0x002A2846`, `0x002A28C6`, `0x002A2BCA` |

</details>

Message 18 clears the entry only for an index of 6 or below¹, so a window registered in entry 7 stays
there after it is destroyed. The registry `0x0209C4D0`-`0x0209C50F` has two other writers: the register `0x002A6236` and
the reset `0x002A79E0`, which the startup
step `0x00253970` runs once and which also clears the eight picture slots at `0x0209C510`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A695B` |

</details>

`0x002A2BB0` answers 1 for a window that passes the registry test¹ whose procedure `+0x00` is set or whose
`+0x7C` state nibble is not 0, state 1 included², and 0 for any other. `0x002A3090` builds a
window for the obtained-item notice and the talking-message host³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A2BCA` |
| ² | `0x002A2BD5`-`0x002A2BDE` |
| ³ | `0x0035E4C5`, `0x00474271` |

</details>

### What the window procedure does

| Message | Arm |
|---:|---|
| `1` | register (above) |
| `2` | per tick: the mode step `0x002A7720`, the conversation window's signals, the log scroll `0x002A5930`, the parts `0x002A3F90` |
| `3` | when bit `0x400000` of `+0x3E8` is set (kind 14, `0x002A70B0`), a box through `0x00392A00` in colours `0x54`-`0x57` of the colour table `0x002DD7E0` |
| `4` | draws the text (`0x002A4430`, or `0x002A4830` in the log), then the parts (`0x002A4EE0`) and the caption (`0x002A4170`) |
| `10` | input: after `+0x3BC` ticks of delay, `0x002A5CC0` in mode 0, `0x002A5F40` in the log; a caption window with bit `0x40000` closes on confirm (`0x002A66D0`) |
| `12` | the choice list's cursor, confirm and cancel (below) |
| `15` | closing: the signals close (`0x002A8410`) and so does the mask |
| `18` | destroyed: parts freed (`0x002A2860`), signals destroyed (`0x002A84F0`), mask destroyed, entry cleared |
| `21` | the mask follows the window |

Message ids are those of [widget messages](widget-messages.md).

### Typing and the page end

The window's text runs in the text context at `+0xD0`, the same context the confirm window uses. Its kind byte
`+0xA3` picks three handlers from the table at `0x009164C0`: kinds 0 and 1 have the input `0x002A9980` and the pager
`0x002A8C50` ([text codes](text-codes.md)); kind 2, which `0x002B3400` sets for plain menu text, has no handlers. `0x002B3930`
jumps to the kind's input handler, and `0x002ABEC0` and `0x002ABF20` to its pager after copying the shown count `+0x8C` to
the painter's `+0x10D8`.

`0x002B1E20(text, speed)` sets the type-out: 0 sets the shown count `+0x8C` to the length `0x002B43C0` measures, so the
page shows at once; 1-30 is the rate `+0x9C` itself; a larger value is rate 30 with a step `+0xA0` of value / 30,
halved (at least 1) outside the field frame. In mode 0, confirm with no wait pending (`+0x54` of the text 0) calls
`0x002B1E20(text, 0)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A5EFB` |

</details>

The page-end cursor bobs by the offset `+0x3DA`, which `0x002A40B0` alternates¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A46D0` |

</details>

```python
phase 0: offset 0, lasts 40 / n + 2 ticks
phase 1: offset 4, lasts 8 / n + 2 ticks
n = 2 in the field frame (main state 2), 1 otherwise (0x00248F20)
```

`0x002B2D60` hands the drawer the cursor's box while the pager state is not 0.

### Choice lists

A string with a choice list (token `0x0E`) gets a list widget at `+0xC0`: `0x002A5590` parses the list and builds it with
`0x002D14E0`, with the row painter `0x002A1B00`¹. The painter finds the row's option text with
`0x002B2D90` and draws it from the scratch `0x0209CB90` through `0x002D89E0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A5836`-`0x002A5855` |

</details>

Options whose bit is set in the text's mask `+0x84` are left out. `0x002B2D20` counts the shown options and `0x002B2CE0`
turns a row into its option.

`0x002B2CA0(text, n, count)` passes over the hidden options in its loop¹ but returns its own
count of shown options, which equals n when it stops², so the result is n, held to the last row `count -
1`³; a negative n, or any n with a count above `0x20`, is returned unchanged⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B2CB5`-`0x002B2CB9` |
| ² | `0x002B2CBB` |
| ³ | `0x002B2CCA`-`0x002B2CCF` |
| ⁴ | `0x002B2CA2`-`0x002B2CA8` |

</details>

Its callers pass the shown count¹, so with option 1 of four hidden, option 2 gives row 2
although it is shown in row 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A984B`, `0x002A9D6B` |

</details>

The mask is the slot's `setaskselectignore` bits:
`0x002A6A80` passes the request's `+0x24` to the text set-up `0x002B32D0`, which stores it at `+0x84`¹. The confirm windows set up their text through `0x002B3280`, which passes its arguments on to `0x002B32D0` with the
last two set to 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A6AF7`, `0x002B3310` |
| ² | `0x002B3284`-`0x002B32B6` |

</details>

When the list starts¹, the start row is option `+0xA4` and the cancel row `+0xA5`, from the token, or from
`askpos` when bit `0x20000` of `+0xB0` is set; `0x002A3210` sets that bit and copies the cancel switch to bit `0x40000`. In the list:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A9066` |

</details>

- Up and Down move one row and wrap round only on a fresh press; with Triangle held they jump to the first or last
  row¹. A move plays sound 1, a jump `0x17`.
- Confirm plays sound 2, ends the list (pager state 6) and leaves the option at `+0x54`².
- Cancel with bit `0x40000` set plays 3 and moves the cursor to the cancel row without answering; with no
  cancel row it plays 5³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B3B20` |
| ² | `0x002A9D05`-`0x002A9D32` |
| ³ | `0x002A9D3A`-`0x002A9D9C` |

</details>

The window answers the list's messages¹: `0x8000` keeps the option under the cursor at
`+0x124`, `0x8001` sets pager state 6 with that option, and `0x8002` gives the list its cancel mode in `+0xFE` (`0xFF`
without bit `0x40000`, 3 with a cancel row, after moving the list there with `0x002D4840`, and 5 without one).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A66E7`-`0x002A6801` |

</details>

The three `askpos` values are kept as `i32` in the message record, but `0x002A3210` stores the two rows as signed bytes
and takes only the lowest bit of the switch¹. A cancel row whose low byte is `0x80` or above
counts as no cancel row².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A3210`-`0x002A323B` |
| ² | `0x002A6728` |

</details>

### The message log

A conversation window (kind 16, which the open marks with bit `0x1000` of `+0x3E8`, `0x002A721E`) keeps its pages as
rows of `0x28` bytes at `0x0209C700` unless bit `0x4000` is set; bit `0x10000` of `+0x3E8` records that it keeps them¹, and `0x002A2720` clears the rows of a window with bit `0x10000` set that passes the registry
test². Its mode is bits `0x700` of `+0x3E8`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A733A`-`0x002A735C` |
| ² | `0x002A2742`, `0x002A2763`, `0x002A277E` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | In mode 0, while the text is not typing, Triangle pressed without cancel opens the log when the window has earlier text: the cursor `+0x3C0` goes to the last of the `+0x3C1` rows, the scroll `+0x3BE` to that row, the mode to 1, and sound `0x4E` plays. | `0x002A5CC0`<br>`0x002A5020`<br>`0x002A5E7C` |
| 2 | Mode 1 waits until the window's position and size tweens end, sets mode 3 and fades the mask to colours `0x67`/`0x68` over 80 ms (`0x002A3DF0(1, 0x50)`, `0x002A7783`). |   |
| 3 | In mode 3, Up or Triangle moves to an earlier row and Down or confirm to a later one, each move a 12-frame scroll with curve 1 through `0x0209C618`-`0x0209C628` that `0x002A5930` steps. | `0x002A5F40` |
| 4 | Cancel, when no scroll runs, sets mode 2 and plays sound 3; mode 2 sets mode 0, fades the mask back to `0x69`/`0x6A` and restores `0x0209C980` from `0x0209C988`. | `0x002A77DE` |

`0x002A3DF0(open, ms)` tweens the mask's two colours from their current values over `ms x 60 / 1000` frames, and does
nothing when they already match. `0x002A69E0` resizes the window's height to its text, at least three lines, with a
150 ms tween that keeps the bottom edge¹; `0x002B27E0` and `0x002B28B0` measure the height of the text shown.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00247260` |

</details>

`0x002B27E0` cuts the text with `0x002B20B0(text, n)`¹. That walks the text a token at a time²,
adding each token's `0x002B41F0(token, 0)`. It returns the byte offset where the sum has reached n and the next byte
is `0x10` or above, or where the text ends. `0x002ABB20` also calls it³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B280B` |
| ² | `0x002B1FB0` |
| ³ | `0x002ABCEC` |

</details>

### Signals

A conversation window shows up to three small signal widgets, procedure `0x002A86A0`, kept at `0x0209CC18`, `0x0209CC20` and
`0x0209CC28`:

| Widget | Built by | Shown | Placed by |
|---|---|---|---|
| right signal `0x0209CC18` | `0x002A8220` | any kind but 0 | `MsgWinSignalRightOffset` |
| left signal `0x0209CC20` | `0x002A7F70` | kinds 4-6 | `MsgWinSignalLeftOffset` |
| log signal `0x0209CC28` | `0x002A8100` | while the log is open | `MsgWinLogSignalPosX`, `MsgWinLogSignalPosY` |

The kind comes from `0x002A7ED0`: 4 in the log, the text's own value `+0xAE` (escape `0F =`) when it is set, and
otherwise from the pager state and whether the window has a log. `0x002A8550(kind)` measures the signal's label, the
template text `0x467C` with a button from `0x0029DA70`. A signal is replaced when its kind changes and closed with
`0x002A84B0`; `0x002A8410` closes them and `0x002A84F0` destroys them with the window. Their layout keys are listed on
[screen layouts](screen-layouts.md).

### Window pictures

Scripts register a picture with `registshape` (`0x17A`): `0x002A7950` takes the first free of the eight `0x20`-byte
picture slots at `0x0209C510`, loads the picture as the image label `shape`¹ and returns the slot.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024A440` |

</details>

`0x002A7A40` frees a slot. A window with parts points at an array of `0x60`-byte parts from `+0x3F8`, keeps its count
at `+0x3F0` and points at a draw order from `+0x400`. `0x002A2AD0(window, n)` allocates both through `0x002497B0`, n ×
`0x60` bytes for the parts¹ and n bytes for the order², and stores
n at `+0x3F0`³; it starts each part hidden, with colour `0x80808080` and scale 1.0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A2AEB`-`0x002A2AF9` |
| ² | `0x002A2B03`-`0x002A2B0A` |
| ³ | `0x002A2B11` |

</details>

| Verb | Id | Function | Does to a part |
|---|---|---|---|
| `setshape` | `0x17E` | `0x003E9320` → `0x002A3650` | shows a picture's group and frame, then sets the position and centring (`0x003E9570`) |
| `setshapeanime` | `0x17D` | `0x003E9440`, `0x003E9320` → `0x002A3830` | stores the animation in the slot (`+0x46`-`+0x50`, `+0x4C` = 1), then runs frames from the first to the last with a delay and a loop count |
| `setshapecolor_18a` | `0x18A` | `0x003E94D0` → `0x002A2650` → `0x002A7C70` | sets the colour, or tweens it over n ticks with a curve |
| `setshapescale_187` | `0x187` | `0x003E9690` → `0x002A26A0` | sets the scale, or tweens it over n ticks with a curve |

`0x003E9320` uses `0x002A3830` when the slot's `+0x4C` is set¹ and clears `+0x4C` on every path², so the stored animation serves only the `setshapeanime` call that stored it³; a
later `setshape` takes `0x002A3650`. While a skip freezes the window's parts (bit `0x80` of `+0x3F3`), both store the
picture pointer and leave the part's group and frame as they are⁴;
`0x003E9320` still puts the part at 0, 0 and shows it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E9377` |
| ² | `0x003E9417`, `0x003E941D` |
| ³ | `0x0034016B`-`0x0034017F` |
| ⁴ | `0x002A367E`-`0x002A3681`, `0x002A386E`-`0x002A3871` |

</details>

`0x002A7A60` reads a frame's box and palette from the picture's tables. Each tick `0x002A3F90` steps every part with
`0x002A7AD0`: the frame timer, the colour tween and the scale tween, each through `0x00248F40` ([widgets](widgets.md)).
A loop count of 0 loops for ever. The parts do not step while a time stop restricts anything¹ and story
flag `0x6F` is clear ([time stop and freeze](../Engine-Core/time-stop-and-freeze.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00226BA0` |

</details>

`0x002A5BC0` sorts the draw order by each part's priority byte `+0x0E`, highest first, when `+0x3F2` is set, and
clears it¹. Only `0x003E95E0` sets it. It takes window i from the slot table (`0x002E1040`: entry i of the
`0x68`-byte slots at `0x0215F200`, i clamped to 0-7), writes part i's priority byte², sets `+0x3F2` to 1³ and ors `0x20` into `+0x3F3`⁴. So the parts are re-sorted after a script changes a
priority, and `0x002A4EE0` draws the shown parts in that order, centred when bit `0x2` is set. `0x002A2860` frees the arrays.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A5CB6` |
| ² | `0x003E9626` |
| ³ | `0x003E961E` |
| ⁴ | `0x003E962B` |

</details>

### Skipping

While any actor-manager slot has a skip pending (`0x00267310` for slots 0-4), the drain calls `0x002A38C0(1)`¹. For every window, `0x002A3730` marks the text window as skipping (`+0x3C5` = `0x80`) and steps its pager
until a page end, a choice list or an answer, and `0x002A36A0` finishes every part's animation and tweens at once² and freezes the parts (bit `0x80` of `+0x3F3`). `0x002A38C0(0)` clears the freeze and `+0x3C5`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E09DD` |
| ² | `0x002A7D30` |

</details>

`0x002A3730` also calls `0x002B3950(text)`¹. It moves the page counter `+0x8C` on by one, keeping the old
value at `+0x8E` and the new one at `+0x90`. It clears `+0x88`, the low byte of `+0xB0` and bit `0x80000` of `+0xB0`, and
sets `+0x9B` and `+0x9D` to 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A37C9` |

</details>

### Captions and sizes

Kinds 13 and 14 build caption windows (bit `0x2000` of `+0x3E8`) with `0x002A70B0`. A kind 14 window matches its width
to the other caption window `0x002A3F50` finds. `0x002A4030` widens a caption window's two frame parts, and its caller
sets the window's own width `+0x9C`. `0x002A5460` measures a caption's text plus 4, and `0x002A5520` gives the y of a
style-3 caption: `0x0028F810`, or the screen height `0x01E0C1DC` when that is negative, less 5 font sizes and 38 times
`0x0024ABA0`. `0x002A6F80` places the caption window of style 0 or 3.

`0x002B39A0(text, c)` returns the first byte c in a zero-terminated string, or null; the message windows¹ and the Clan Primer² use it. `0x002B39D0` and `0x002B3A80` find a string inside
the window's text, the second stopping at a given character³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A3250`, `0x002A5590`, `0x002A6C40`, `0x002A70B0` |
| ² | `0x00573BE0` |
| ³ | `0x002A2E52`, `0x002A3438` |

</details>

### The letterbox mask

The conversation window builds a mask widget, procedure `0x002A3960`, stored at `0x0209C610`¹. Message 21 keeps
it from `MessageWinMaskTop` above the window's top edge to the bottom of the screen², and the
window's messages 15 and 18 close and destroy it. Its layout keys are on [screen layouts](screen-layouts.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A70B0` |
| ² | `0x002A68AF`-`0x002A68FA` |

</details>

### Hiding windows with the HUD

The HUD switch `0x00251F40` ([HUD](hud.md)) hides and shows windows with the rest of the HUD:

- `0x0035D0E0` walks the widget tree from `0x0208EA28`¹ and hands to `0x002A2720` every
  window with parts (`+0x44` bits under mask `0x180000` equal to `0x100000`, set by `0x002A2AD0`) whose `+0x40` bit `0x100000` is clear
 ². With bit `0x80` of `[0x020927EC]` it takes every window with parts³ and then every text window
  (`0x180000`, `0x0035E580`). It then marks slot 6's window inactive (`0x002E2010(6, 0)`).
- `0x0035D1B0` reopens them the same way⁴ and marks slot 6's window active (`0x002E2010(6, 1)`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035D280` |
| ² | `0x0035E5C0` |
| ³ | `0x0035E5A0` |
| ⁴ | `0x0035D2D0`, `0x00246AC0` |

</details>

`0x002A2720` itself does not start the closing run of a window whose `+0x40` bit `0x100000` is set¹, so `setmeswinhidestatus(slot, 2)` keeps a window up while the HUD is off. Its other stores do
not depend on the bit, as Closing says.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A274C`-`0x002A2753` |

</details>

### Message macros

Each window holds 32 resolved macros at `+0x1B8`, `0x10` bytes each, made from the slot's macro table when it is built¹ and again by `updatemesmacro`. The text's `+0x70` points at them², and the escape `0F .`
reads its argument from there³. `0x002A30B0(window, n)` resolves entry n by its kind:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A2D95` |
| ² | `0x002A6AD4` |
| ³ | `0x002AD8F9` |

</details>

| Kind | Becomes |
|---:|---|
| `0` | the number |
| `1`, `2` | the name of `0x0035D330(1, value << 16)` |
| `3`, `4`, `6` | the name of `0x0035D330(0x14, value)`, `0x0035D330(2, value)`, `0x0035D330(0x19, value)` |
| `5` | the string `0x003153F0(value)` |
| `15` | the raw value |
| other | nothing |

The escape is listed on [text codes](text-codes.md).

### The obtained-item notice

`0x002A59C0(ids, gil, count, times, log, flag)` fills the one notice record at `0x022CA438`¹, which
`0x0035E560` clears first, with up to three lines through `0x0035E500`, and posts it with `0x0035DF40`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035E550` |

</details>

- with `gil` 1, one gil line;
- otherwise by the id's class (`0x00309440`, [item and ability ids](../Engine-Core/item-and-ability-ids.md)):
  classes 5-12 and 17 give one line with the count `times` for a single id and nothing for a list;
- key items (13) give one line, or a line per id with count 1 for a list, and are never written to the battle log
  (bit `0x1` of `+0x08`, `0x002A5B69`, `0x002A5B82`);
- reward packages (14) give their gil and up to two item lines from `0x0030AEA0`, each times `times`;
- any other class gives nothing.

`0x0035DF40` writes battle-log lines through `0x0046AA70` when `log` was set ([battle log](../Battle-Actions/battle-log.md))
and otherwise builds the "You obtain ...!" window `0x0035E070` when no such window is open¹. `0x002A3060(item,
count, log)` is the single-item entry the item verbs use ([reward
verbs](../Scripts-And-Script-Commands/reward-verbs.md)), and `0x002A5B90(ids, count)` the list entry².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x022CA430` |
| ² | `0x003F3F6B` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

`MessageSlot`, the script slot record, `0x68` bytes, eight of them at `0x0215F200`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | window | the open window widget, 0 for no window |
| `+0x08` | `i32` | state | slot state, above |
| `+0x0C` | `i32` | answer | the chosen option, -1 until chosen |
| `+0x10` | `i16[4]` | rect | x, y, width, height |
| `+0x18` | `u32` | hidden | hidden-choices mask |
| `+0x1C` | `i32` | req1C | set by `0x002E2050`; its low byte goes into the creation request; the reset writes -1 |
| `+0x20` | `i32` | req20 | set by `0x002E21A0`; its low byte goes into the creation request; the reset writes 0 |
| `+0x24` | `i32` | startRow | `askpos` start row |
| `+0x28` | `i32` | cancelRow | `askpos` cancel row |
| `+0x2C` | `i32` | cursor | the cursor or answer, -1 until set |
| `+0x30` | `i32[2]` | runMs | opening and closing run lengths, -1 for the default |
| `+0x38` | `u8` | choice | choice slot |
| `+0x39` | `u8` | cancelOn | `askpos` cancel switch |
| `+0x3A` | `u8` | rectSet | the rectangle is set |
| `+0x3B` | `u8` | askSet | `askpos` was used |
| `+0x3C` | `i8` | kind | window kind for the next window |
| `+0x3D` | `u8` | style | window style 0-4 |
| `+0x3E` | `u8` | sync | bit `0x1` and bit `0x2` from `messync` |
| `+0x3F` | `u8` | owner | the value `0x002640D0` read at the open |
| `+0x40` | `i8` | lastKind | the kind of the open window; `0xFE` after a close |
| `+0x41` | `u8` | answered | the answer was copied |
| `+0x42` | `u8` | hasParts | the window gets picture parts |
| `+0x43` | `u8` | flag43 | the reset writes 0 |
| `+0x44` | `u8` | noFocus | bit `0x1`: open without the focus; the bits under mask `0xFE` are never set |
| `+0x45` | `u8` | - | no instruction reads or writes it |
| `+0x46` | `u16` | animLast | `setshapeanime` last frame; `0x003E9320` passes it to the part's `+0x2F` |
| `+0x48` | `u16` | animFirst | first frame of the loop, to the part's `+0x30` |
| `+0x4A` | `u16` | animDelay | ticks per frame, to the part's `+0x2D` and `+0x2E` |
| `+0x4C` | `u8` | animSet | 1 once `0x003E9440` has stored an animation (`0x003E946B`); `0x003E9320` reads it and writes 0; the open and the reset write 0 |
| `+0x4D` | `u8[3]` | - | no instruction reads or writes them |
| `+0x50` | `u32` | animLoops | loop count; its low byte goes to the part's `+0x2C` |
| `+0x54` | `u16` | partsBuilt | the part count given to `0x002A2AD0`, 0 for a window without parts |
| `+0x56` | `u16` | partCount | parts for a shape window, 16 |
| `+0x58` | `u32` | req58 | set by `0x002E2120`; its low 16 bits are copied into the creation request (`0x002E17C5`); the open and the reset clear `+0x58`-`+0x5F` (`0x002E19DF`) |
| `+0x5C` | `u32` | req5C | set by `0x002E2090`; its low byte is copied into the creation request (`0x002E1772`); the reset clears `+0x58`-`+0x5F` |
| `+0x60` | `i32` | shifted | 1 once `0x002E04E0` has moved the slot's rectangle and window; the open and the slot reset `0x002E1450` write 0 |
| `+0x64` | `u8[4]` | - | no instruction reads or writes them |

`PicturePart`, `0x60` bytes, an element of the array that `+0x3F8` of a window with parts points at:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `PictureSlot*` | picture | an entry of `0x0209C510` |
| `+0x08` | `u32` | flags | bit `0x1` shown, `0x2` centred, `0x4` frames running, `0x8` colour tween, `0x10` scale tween; bit `0x20` is set on every part when it is built (`0x002A2AD0`) |
| `+0x0D` | `u8` | palette | from the frame when `0xFF` |
| `+0x0E` | `i8` | priority | draw order, highest first |
| `+0x10` | `i16[2]` | pos | x, y |
| `+0x14` | `i16` | group | picture group |
| `+0x16` | `i16` | frame | current frame |
| `+0x18` | `u16[4]` | box | the frame's atlas box |
| `+0x20` | `u8[4]` | colour | RGBA |
| `+0x24` | `f32[2]` | scale | x and y |
| `+0x2C` | `u8` | loops | loops left, 0 for ever |
| `+0x2D` | `u8` | timer | ticks to the next frame |
| `+0x2E` | `u8` | delay | ticks per frame |
| `+0x2F` | `u8` | last | last frame |
| `+0x30` | `u8` | first | first frame of the loop |
| `+0x34` | `u8[4]` | colourFrom | colour tween start |
| `+0x38` | `i16[4]` | colourBy | colour tween change |
| `+0x40` | `i16[3]` | colourTime | tick, length, curve |
| `+0x48` | `f32[4]` | scaleTween | x start, x change, y start, y change |
| `+0x58` | `i16[3]` | scaleTime | tick, length, curve |

The window, `0x410` bytes from `0x002A2C00`, holds these fields:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x1A0` | `void*` | speakerActor | the actor the window speaks for, the creation request's `+0x00` that `0x002E16B0` fills with its actor (`0x002A2D0F`); passed to the text set-up by `0x002A3250` (`0x002A3451`), `0x002A6A80` (`0x002A6ACD`) and `0x002A6C40` (`0x002A6D07`, `0x002A6DA6`); the caption build `0x002A70B0` asks `0x0028F750` whether it is the HUD's actor (`0x002A71D2`) and reads its byte `+0x107` (`0x002A71FD`) |
| `+0x3BD` | `u8` | unused3BD | read and written by no function; nothing fixes its width |
| `+0x3D0` | `u32` | heightOrTextSize | the window's text height: compared and stored by the resize `0x002A69E0` (`0x002A6A19`, `0x002A6A4C`), saved by `0x002A6C40` (`0x002A6E2B`), stored by the caption build `0x002A70B0` (`0x002A734C`); in a window with a choice list an `f32`, the text size `+0x34` of the text state as it stands at the list, the first of the four floats `+0x34`, `+0x38`, `+0x3C` and `+0x4C` that `0x002A5590` copies from it (`0x002A56EC`-`0x002A5726`), read by the row painter `0x002A1B00` (`0x002A1C29`, `0x002A1C5C`, `0x002A1C98`) |
| `+0x3EC` | `u8[4]` | unused3EC | read and written by no function; nothing fixes their width |
| `+0x3F2` | `u8` | partSortRequest | set to 1 by `0x003E95E0` (`0x003E961E`) when it changes a part's priority; tested and cleared by the part sort `0x002A5BC0` (`0x002A5BC2`, `0x002A5CB6`) |

`PictureSlot`, `0x20` bytes, eight at `0x0209C510`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | used | bit `0x1` |
| `+0x08` | `void*` | image | the image label `0x0024A440` made |
| `+0x10` | `u8*` | groups | the picture's group table |
| `+0x18` | `u8*` | frames | the picture's frame table |

A log row, `0x28` bytes at `0x0209C700 + i x 0x28` (The message log), written by `0x002A3250` from the window's text
element at `+0xD0`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x20` | `u8` | font | the element's font byte `+0xA6`, stored as a word (`0x002A32E0`-`0x002A32E7`); the log's redraw `0x002A4830` reads it as a byte back into the element's `+0xA6` (`0x002A49DC`-`0x002A49E5`) |
| `+0x21` | `u8` | fontHigh | the high byte of that word store: `0x002A3250` zero-extends the font byte, so each fill writes 0 here (`0x002A32E0`-`0x002A32E7`), after clearing `+0x20`-`+0x27` with a qword (`0x002A32CA`); the log clear (Closing) zeroes it with the `0x280` bytes of rows |

### The signal widget's fields

Each of the three signal widgets (`0x0209CC18`, `0x0209CC20`, `0x0209CC28`, Signals above) is a `0x150`-byte widget with procedure `0x002A86A0`.

`SignalWidget` (`0x150` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x002A86A0` |
| `+0x0C0` | `void*` | window | the conversation window the signal belongs to, the creation record's first qword (`0x002A8A6B`; `0x002A8220`, `0x002A7F70` and `0x002A8100` pass the window). On message 21 every signal but the log signal sets its own y to the window's y `+0x9A` less MsgWinSignal's `0x1B` at `0x01E0CDB8` (`0x002A8708`-`0x002A871D`); the draw reads the window's mode `+0x3E8` and its log cursor `+0x3C0` and row count `+0x3C1` (`0x002A8737`, `0x002A8794`-`0x002A87B4`) |
| `+0x0C8` | `char[128]` | label | the signal's label text, at most `0x80` bytes, written by the text formatter `0x002B4090` and its callees `0x002B3770` and `0x002B49F0`. Kinds 1-10: on construction, template text `0x467C` with the button glyph `0x0029DA70` picks for the kind (`0x002A8ABC`-`0x002A8B19`). The log signal, kind 11: cleared (`0x002A8B2F`), then template `0x4690` with the log cursor `+0x3C0` plus 1 and the row count `+0x3C1` (`0x002A8B34`-`0x002A8B6A`), rebuilt on every draw (`0x002A88C7`-`0x002A88F8`). The draw lays it out with `0x002B3400` (`0x002A875C`, `0x002A8882`, `0x002A8900`) |
| `+0x148` | `u32` | kind | the signal's kind, the creation record's `+0x10` (`0x002A8A5F`): 1-6 for the right signal `0x0209CC18` (built by `0x002A8220`), 9 or 10 for the left signal `0x0209CC20` (10 when the window's mode bits `+0x3E8` & `0x700` are `0x300`, `0x002A7FF5`-`0x002A8008`), 11 for the log signal `0x0209CC28` (`0x002A815A`). The draw dispatches on it (`0x002A872A`); kind 11 draws the log's up and down arrows (`0x002A89B7`) and keeps its own y (`0x002A86FA`). `0x002A8220` keeps the right signal when the new kind is the same or 3 apart (`0x002A82A9`-`0x002A8308`); `0x002A7F70` keeps the left one while its kind matches (`0x002A8010`) |
| `+0x14C` | `u32` | widthChanged | 1 on a new right signal whose label width differs from the one it replaced (`0x002A83B3`-`0x002A83B9`); `0x002A8220` clears it on the kept signal (`0x002A82A3`). `0x002A7F70` places the left signal from the right one's x and rebuilds it when the kind changed or this is set (`0x002A8018`) |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

### The window registry

Entry `i` of the eight pointers at `0x0209C4D0` holds the window registered with index `i` at `+0x3B8` (see The window
object). All are 0 in the file. These read the entries, by index or in turn:

- the register's scan of every entry¹;
- the entry points `0x002A2720`², `0x002A27C0`³, `0x002A27F0`⁴, `0x002A2830`
 ⁵, `0x002A28B0`⁶ and `0x002A2BB0`⁷;
- the loops `0x002A28E0`⁸, `0x002A2940`⁹, `0x002A29A0`¹⁰, `0x002A2A00`¹¹,
  `0x002A38C0`¹² and `0x002A3F50`¹³;
- the caption placement `0x002A6F80`¹⁴ and the caption build `0x002A70B0`¹⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A6205` |
| ² | `0x002A2742` |
| ³ | `0x002A27D6` |
| ⁴ | `0x002A2806` |
| ⁵ | `0x002A2846` |
| ⁶ | `0x002A28C6` |
| ⁷ | `0x002A2BCA` |
| ⁸ | `0x002A28F0` |
| ⁹ | `0x002A2950` |
| ¹⁰ | `0x002A29B0` |
| ¹¹ | `0x002A2A10` |
| ¹² | `0x002A38F5` |
| ¹³ | `0x002A3F60` |
| ¹⁴ | `0x002A7000` |
| ¹⁵ | `0x002A7673` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x0209C4D8`, `0x0209C4E0`, `0x0209C4E8`, `0x0209C4F0`, `0x0209C4F8`, `0x0209C500` | `void*` each | 0 | registry entries 1-6 | `0x002A6190`: the window on message 1 (`0x002A6236`), 0 on message 18 (`0x002A6965`); the reset `0x002A79E0`, 0 (`0x002A7A01`, `0x002A7A08`, `0x002A7A0F`, `0x002A7A16`, `0x002A7A1D`, `0x002A7A24`) | `0x002A6190` (`0x002A6205`) and the twelve readers above |
| `0x0209C508` | `void*` | 0 | registry entry 7, which message 18 leaves set (`0x002A695B`) | `0x002A6190`, the window on message 1 (`0x002A6236`); `0x002A79E0`, 0 (`0x002A7A2B`) | the same |

### The log scroll and the tick flags

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x0209C61C` | `i32` | 0 | the row the log's scroll starts from, the window's `+0x3BE` | `0x002A5F40` (`0x002A6132`) | `0x002A5930` (`0x002A5981`) |
| `0x0209C620` | `i32` | 0 | the rows the scroll moves: the new row minus the start | `0x002A5F40` (`0x002A614B`) | `0x002A5930`, which puts the window at start + rows x the curve value (`0x002A5979`-`0x002A5997`) |
| `0x0209C624` | `i32` | 0 | the scroll's length, 12 frames | `0x002A5F40` (`0x002A6141`) | `0x002A5930`, which hands it to the curve `0x00248F40` with the frames since the start `0x0209C628` (`0x002A5961`) |
| `0x0209C62C` | `i32` | 0 | 1 while a skip freezes the windows: `0x002A38C0(v)` stores `v` (see Skipping) | `0x002A38C0` (`0x002A38CF`) | `0x002A2C00`, which calls `0x002A3730(window, 1)` for a new window while it is set (`0x002A3039`-`0x002A304A`) |
| `0x01E0CDC8` | `i32` | 1 | whether the window steps on this tick: the window procedure stores `0x001EDEC0(+0xB4)` on message 2 and 1 again after the tick | `0x002A6190` (`0x002A6464`, `0x002A65D8`) | `0x002A6190` (`0x002A6531`); the mode step `0x002A7720` (`0x002A774B`, `0x002A779C`, `0x002A77F7`); `0x002A8C50` (`0x002A8D37`); `0x002ABEC0` (`0x002ABEC9`) |
| `0x01E0CDCC` | `i32` | -1 | the handle of the last sound the window procedure played (`0x00249C60`, `0x002A64AF`) | `0x002A6190` (`0x002A64B4`) | `0x002A1FB0`, which stops it (`0x0024A1A0`) before playing sound `0x1A` (`0x002A22CB`-`0x002A22DB`) |

No other instruction reaches these globals. The image-base-relative accesses of `0x002A6190` reach the registry only by
the index `+0x3B8`, which is below 8.

### The line copy

The draws copy the window's text record `+0xD0` whole into `0x0209C630`: `0x002A4430` with the address in `rdx`¹, and the log's redraw `0x002A4830` from the image base plus `0x1F7C630`².
`0x002A5F40` measures the copy through `0x002B2880`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A4464` |
| ² | `0x002A4A89`, `0x002A4D66` |
| ³ | `0x002A5F52`, `0x002A5F59` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x0209C634` | `f32` | 0 (zero-filled tail of `.data`) | `+0x04` of the line copy; after the copy the log's redraw stores there the font-1 height `0x0017F880` (23.0 when font 1 is not registered), cut to a whole number | `0x002A4430` (`0x002A446E`, 16 bytes); `0x002A4830` (`0x002A4A90`, `0x002A4D87`, 16 bytes; the height at `0x002A4B18`, `0x002A4E05`) | `0x002B2970` (`0x002B29A6`, 16 bytes), through `0x002B2880` from `0x002A5F40` |

</details>

## Modding notes

- `mesopenspeed` values are stored in 33 ms units, but the window keeps run lengths in ten bits of `+0x7C`:
  bits `0x3FF000` take `open & 0x3FF` and the bits under mask `0xFFC00000` `close << 22`¹, so values above 31
  (31 × 33 = 1,023 ms) wrap round.
- The eighth simultaneous window (registry entry 7) is not removed from the registry when it is destroyed; the entry
  keeps pointing at the destroyed widget, which the loops over `0x0209C4D0`² still read until the reset.
- Hidden choices keep their option numbers: the answer is converted from a row to an option number by `0x002B2CE0`,
  but the start option `+0xA4`, from the token or from `askpos`, goes through `0x002B2CA0`³, whose result is not moved up for hidden options: the row it stores at `+0x58`⁴
  is one row further down for each hidden option before the start option, held to the last row.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A2FAF`-`0x002A2FDF` |
| ² | `0x002A28E0`, `0x002A29A0`, `0x002A38C0`, `0x002A3F50` |
| ³ | `0x002A9078`, `0x002A986A`-`0x002A9880` |
| ⁴ | `0x002A9888` |

</details>

## Related

- [Text codes](text-codes.md) - the codes inside the window text, the choice list token and the pager escapes.
- [Widgets](widgets.md) - the widget object, runs, tweens and focus the window is built on.
- [Screen layouts](screen-layouts.md) - the MsgWin, MessageWin and Talking layout keys.
- [Dialogs](dialogs.md) - the confirm window, which uses the same text context.
- [Verb table](../Scripts-And-Script-Commands/verb-table.md) - the message verbs and their handlers.
- [EBP text sections](../EBP-Script-Files/ebp-text-sections.md) - where the window text comes from.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 5 calls with 3 other topics</summary>

**Sound and music** (explained on [force fight mode](../Engine-Core/force-fight-mode.md), [party list](party-list.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0024A1A0`](message-windows.md) | calls | [`0x002DEE80`](../Sound-And-Music/sound-effects.md) (on sound effects)<br>[`0x002DF0F0`](../Sound-And-Music/sound-effects.md) (on sound effects) |
| [`0x002A1FB0`](message-windows.md) | calls | [`0x0024A1A0`](message-windows.md) |

**Rewards: EXP, LP, gil and loot** (explained on [item and ability ids](../Engine-Core/item-and-ability-ids.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002A1FB0`](message-windows.md) | calls | [`0x00253690`](party-list.md) Game state: get gil (on party list) |

**World, areas and travel** (explained on [force fight mode](../Engine-Core/force-fight-mode.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002E1450`](message-windows.md) | is called by | [`0x00266D10`](../Engine-Core/frame-update-order.md) (on frame update order) |

</details>

---

[← Confirm windows](dialogs.md)
