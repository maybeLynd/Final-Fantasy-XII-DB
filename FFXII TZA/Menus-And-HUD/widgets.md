[Home](../../README.md) / [Menus and HUD](README.md) / Widgets

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Widgets: how every menu element is built, sized, attached, focused, animated and torn down | system | Menus and HUD | How menus work | The menu element object model: the one constructor and its three entry points, the 0x120-byte pool and the heap, what an object's size says about it, the 0xC0-byte header and its flag bits, parents that build children in their own memory, the tree links and posting up and down it, the per-tick update and input turn, the focus stack, opening and closing runs with the millisecond-to-frame conversion and the three tween channels, the half-rate phase counter, the widget that registers itself once, and the title asset and its consumer. | 0x002465F0, 0x00244F50, 0x00245000, 0x00248220, 0x00248030, 0x00244640, 0x00246AD0, 0x00245020 |

## What the player sees

- Every menu, window, list and gauge is a widget: many open and close with a short slide or fade, others appear and
  disappear at once, and a widget answers input while it has the focus.
- Animations take the same time at any frame rate setting, because their durations are given in milliseconds.

## How it works

### Construction

Every widget is built by `0x002465F0(object, size, procedure, record, borrowed)`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It clears the object. | `0x00246612`-`0x00246626` |
| 2 | It installs the procedure at `+0x00`, or `0x005C5230` (`xor eax, eax` / `ret`) when no procedure is given. | `0x0024662B`-`0x00246641` |
| 3 | It writes the header (below).<br>• The generation bit `0x20000` of `+0x40` takes the parity `0x0208ED5C`, or 0 while `0x0208F560` is set; `0x002481A0` sets `0x0208F560` with each parity flip and `0x00248190` clears it after the tick's drains.<br>• It clears bits `0x70000` of the dword `+0x44` and then reads them, so the draw box offsets `+0xAC` and `+0xAD` are always 6. The borrowed bit `0x4000` is bit `0x1` of the fifth argument. | `0x00246639`-`0x0024666D`<br>`0x00246670`-`0x002466CB`<br>`0x002466D1`-`0x002466F2` |
| 4 | It calls the procedure once with message 1 and the creator's two arguments, the record's `+0x08` and `+0x10`, or two zeros when no record is given. | `0x00246721`-`0x00246748`<br>`0x00246620`, `0x00246726`-`0x00246733` |

There are three ways in:

| Entry | Does |
|---|---|
| `0x00244F50(size, procedure, record)` | the factory: size 0 becomes `0xC0`; up to `0x120` bytes it takes a free slot of the 112-slot pool at `*0x0208EA58` (`0x00244F7F`-`0x00244FAE`), otherwise or when the pool is full it allocates from the heap (`0x002497B0`). The slots are `0x120` bytes apart, and the first one with `+0x40` bit `0x4000` clear and byte `+0xA2` 0 is free (`0x00244F90`-`0x00244FA0`); it writes the slot number plus 1 to `+0xA2` and builds with borrowed 1 (`0x00244FEA`-`0x00244FFD`), and `0x002465F0` then clears the object and stores `0xFF` at `+0xA2` with the word `0xFF80` at `+0xA1` (`0x00246626`, `0x002466E6`). A heap widget is built with borrowed 0, and the answer of `0x002497B0` is not tested: with no memory left `0x002465F0` clears through address 0 at `0x00246626` and the game faults (`0x00244FB0`-`0x00244FCD`). It returns the widget (`0x00244FD7`) |
| `0x00245000(object, size, procedure, record)` | builds in memory the caller provides, usually inside the parent |
| `0x002465F0` directly | 7 sites, in `0x00241BF0`, `0x00241C90` and `0x00247AE0` |

A pool or in-place widget is marked borrowed (`+0x40` bit `0x4000`): the release then frees only the pool slot¹, while a heap widget is freed².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002483E5`-`0x002483F0` |
| ² | `0x002483DE` |

</details>

### Sizes

Over the image there are 296 construction sites in 235 functions, building 267 procedures. 265 of them are always
built at one size, 82 sizes in all from `0xC0` to `0x179E0`, which several procedures share. The other two grow with
their content: `0x00571A50` is `0xF0` bytes plus two for each counted entry¹, and `0x00578450` is `0x100`
plus eight for each line `0x002B39A0` finds².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00570CA8` |
| ² | `0x005782CD` |

</details>

| Size | Procedure | Widget |
|---|---|---|
| `0x61F0` | `0x00279E20` | the battle menu ([Battle menu](battle-menu.md)) |
| `0x179E0` | `0x002B7590`, `0x002BA700`, `0x003CB650` | the map containers ([Map screens](map-screens.md)) |
| `0xBC08` | `0x002B7B80`, `0x002BAF80` | the map pages |
| `0x640` | `0x0057C480` | the confirmation window ([Dialogs](dialogs.md)) |

A parent can hold its children inside itself: the battle menu builds two `0x3010` panels at `+0xC0` and `+0x30D0`, the
Dismiss confirmation in a panel slot, and the `0xD0` target tabs at `+0x60E0`, all with `0x00245000`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027A12F`-`0x0027A42D` |

</details>

### The header

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32[2]` | proc | procedure(self, message); `0x005C5230` when no procedure is given |
| `+0x08` | `u32[2]` | cont | continuation the release jumps to after freeing (`0x00248405`) |
| `+0x10` | `u32[2]` | parent | set by the attach `0x00248220` (`0x00248267`) |
| `+0x18` | `u32[2]` | child | first child (`0x00248239`) |
| `+0x20` | `u32[2]` | next | next sibling (`0x0024825C`) |
| `+0x28` | `u32[2]` | prev | previous sibling (`0x00248260`) |
| `+0x30` | `u32` | nchild | number of children (`0x00248264`) |
| `+0x38` | `u32[2]` | draw | draw record while the draw pass is on this widget |
| `+0x40` | `u32` | flags | below; `0x80A` plus the generation and borrowed bits when built (`0x00246653`); the generation bit is the parity `0x0208ED5C`, or 0 while `0x0208F560` is set (`0x00246659`-`0x0024666D`) |
| `+0x44` | `u16` | w44 | 100 (`0x002466FA`) |
| `+0x48` | `u32[2]` | trans | animation descriptor, default `0x00915198` (`0x00246687`) |
| `+0x50` | `u32` | flags2 | bit `0x1` clip, bit `0x2` owns the array at `+0x60` |
| `+0x60` | `u32[2]` | arr | array freed by the release when bit `0x2` of `+0x50` is set (`0x00248337`, `0x0024838A`) |
| `+0x68` | `u32[2]` | half | the descriptor half of the current run |
| `+0x70` | `u32` | frames | run length in frames |
| `+0x74` | `u32` | start | frame the run started (`0x0208F570`) |
| `+0x78` | `u32` | t78 | 0 forward, 1.0 backward |
| `+0x7C` | `u32` | state | low nibble: run state 0-4; 0 when built (`0x00246626`, `0x002466D8`) |
| `+0x80` | `u32` | tween | bits `0xF`: the four animated values running (one bit each, below) |
| `+0x98` | `u16[2]` | pos | tween channel 0 output; 0 and 0 when built (`0x00246711`) |
| `+0x9C` | `u16[2]` | ext | tween channel 1 output; 128 and 128 when built (`0x00246717`) |
| `+0xA0` | `u8` | alpha | `0x80` when built |
| `+0xA1` | `u8` | rgb | `0x80` when built |
| `+0xA2` | `u8` | slot | pool slot marker; 0 frees it (`0x002483E9`); `0xFF` when built, with `+0xA1` in one word store (`0x002466E6`) |
| `+0xB4` | `u32` | phase | half-rate phase counter |
| `+0xB8` | `f32` | rate | 1.0, or 1 / steps at game speed (`0x00246B49`); 1.0 when built (`0x00246700`) |

| `+0x40` bit | Meaning |
|---|---|
| `0x1` | active (`0x002473F0`) |
| `0x2` | may be activated |
| `0x8` | can take the focus (`0x002481D8`) |
| `0x10` | has the focus (`0x00244865`) |
| `0x20` | passed to children on attach (`0x00248271`) |
| `0x40` | close requested (`0x00244F0A`) |
| `0x80` | the byte offsets at `+0xA4`-`+0xAD` move the draw box (`0x00246480`) |
| `0x200` | a run was started |
| `0x400` | release deferred to the next tick (`0x00245097`) |
| `0x2000` | has had a child attached, or a child's priority changed: the children are re-sorted (`0x00244990`) |
| `0x4000` | borrowed storage |
| `0x8000` | use the default animation descriptor |
| `0x10000` | the close takes the default closing half `0x009151AC` for a closing run (`0x00244E53`-`0x00244E59`) and sets `+0x70` to 0 before it turns an opening run back (`0x00244E62`-`0x00244E6A`) |
| `0x20000` | generation parity |
| `0x40000` | skip the per-tick update |
| `0x1000000` | drawn in the second draw pass (`0x00247730`) |
| `0x8000000` | `+0xAE`/`+0xAF` also widen the draw box |

### The tree

`0x00244960(parent, child)` attaches a child only when it has no parent yet, through `0x00248220`¹, which appends it to the parent's children, links the siblings, counts it and stores the
parent². The links are the old last child's next `+0x20` and the child's previous `+0x28`³; a first child goes to the parent's `+0x18` with neither written⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244960`-`0x00244965` |
| ² | `0x00248230`-`0x00248267` |
| ³ | `0x0024825C`, `0x00248260` |
| ⁴ | `0x00248239` |

</details>

A parent with bit `0x20` passes it to the child and to every descendant of the child through the pre-order walker
`0x002463F0(widget, callback, value)` with the bit setter `0x002418E0`¹. Only such a parent goes
on to activate the child: when the parent is active and the child has bit `0x2`, it calls `0x002473F0(child, 1)`,
which sends message 6². A parent without bit `0x20` skips both steps³. The
parent's bit `0x2000` is set in every case⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00248271`-`0x002482A0` |
| ² | `0x002482AE`-`0x002482C7` |
| ³ | `0x0024826F` |
| ⁴ | `0x002482CC` |

</details>

Two shortcuts use the main root `[0x0208EA28]`:

- `0x00246AC0(widget)` opens a widget under it¹.
- `0x00247950(widget, on)` attaches a widget that has no parent to it with bit `0x2` set to `on`. For a widget that has a
  parent it sets bit `0x2` to `on` through `0x00247870`, which also runs the activation `0x002473F0` when bit `0x20` is set
 ².
- `0x00247980(parent, widget, on)` does the same under a parent the caller gives; `0x00228130` calls it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00246AD0` |
| ² | `0x0024795C`-`0x0024797A` |

</details>

Messages travel along the tree:

- `0x00275440(widget, message)` delivers to every ancestor in turn, up to the root¹.
- `0x002753F0(widget, message)` delivers to the widget and then every descendant².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00275452`-`0x00275477` |
| ² | `0x002753FA`-`0x00275427` |

</details>

The message record and every id are in [Widget messages](widget-messages.md).

### Draw order and the two draw passes

`0x00247930(widget, priority)` stores a widget's draw priority at `+0x44` (100 when built) and sets bit `0x2000` on its
parent. When the walker `0x00244980` reaches an active widget (bit `0x1`) with bit `0x2000`, it re-sorts that widget's
children with `0x002479B0` and clears the bit when the sort answers other than 0¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024498C`-`0x0024499F` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Each child's priority, position in the list and pointer go into the scratch table `0x0208ED60`. | `0x00247A0A`-`0x00247A2D` |
| 2 | The sort `0x00249CE0(scratch, base, size, n, compare)` gets the child count as `n` and orders the entries with the comparator `0x00244610`: a larger priority first, equal priorities in their old order. | `0x00247A36` |
| 3 | It is a quicksort over index ranges whose bounds are both included: the first is 0 to n - 1. While a range's last index minus its first is above 10, so while it holds 12 or more entries, it takes the middle entry as the pivot and partitions the range. | `0x00249D12`<br>`0x00249D36`<br>`0x00249D60`-`0x00249D6D` |
| 4 | It keeps the larger part on a stack of ranges in its scratch, only when that part holds more than 10 entries, and goes on with the smaller. | `0x00249E54`, `0x00249E7F`<br>`0x00249E40`-`0x00249EA0` |
| 5 | It then finishes with `0x00249680(scratch, base, size, n, compare)` over the whole array, an insertion sort that takes each element in turn into `scratch` and moves larger ones up by `size` bytes. | `0x00249ED6` |
| 6 | The children are relinked in that order. | `0x00247A51`-`0x00247AB1` |

The root draw passes `0x002450B0` and `0x00245110` set `0x0208F564` to 0 and to 1 and walk the tree with `0x00245E60`. A
widget's own content is drawn only in the pass equal to its `+0x40` bit `0x1000000`, with bit `0x10000000` clear¹;
its box is drawn in that pass when `+0x40` bit `0x80` is also set².
`0x00247730(widget, pass)` sets that bit on a widget and every descendant.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024623A`-`0x0024624B` |
| ² | `0x002461BB`-`0x002461CE` |

</details>

`0x00245E60` takes each widget's box from `0x00246480(widget, box)`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00245F50` |

</details>

- the position and size from `+0x98`, an inner rectangle the size of the widget, scale 1.0 at box `+0x1C` and
  `+0x20`, and the alpha `+0xA0`;
- with bit `0x80`, the signed bytes `+0xAC`/`+0xAD` added to the position, the inner offset from `+0xA4`/`+0xA5`, and
  `+0xA6`/`+0xA7` added to the inner size, plus `+0xAE`/`+0xAF` with bit `0x8000000`;
- then the running opening or closing run, through `0x00244A20`.

It returns 1 when a float at box `+0x10`-`+0x18` is not 0 or the scale is not 1.0. `0x00246450` returns the position
alone, with the same bit `0x80` offset.

`0x00244A20(widget, box)` does nothing to the run while `+0x7C & 0x30` is 0. Otherwise, with `d` the run's descriptor
half `[+0x68]` and `p` the progress float `+0x78`, it takes the kind `(+0x7C >> 7) & 7` when `+0x7C & 0x40` is set,
else the byte `d[0]`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244A30`-`0x00244A61` |

</details>

- kind 1 slides the box: `+0x00 += int(d.i16[0x06] * (1 - p))` and `+0x02 += int(d.i16[0x08] * (1 - p))`
 ¹;
- kind 2 grows the rectangle `x`, `y`, `w`, `h` at `+0x08`-`+0x0E` by the anchor byte `d[0x0A]`: 1 sets
  `h = int(h * p)` and moves `y` on by `int(0.5 * h - 0.5 * h * p)`, keeping it centred; 2 does the same with `w` and
  `x`; 3 sets `h = int(h * p)` alone; 4 sets `w = int(w * p)` and `h = int(h * p)`; any other value does both centred
 ².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244C10`-`0x00244C40` |
| ² | `0x00244A80`-`0x00244C0E` |

</details>

Then, for every kind, a non-zero byte `d[4]` makes the alpha `+0x24` `int(alpha * p)`¹. Every
kind but 2 then changes `+0x1C` by the byte `d[0x0B]` and `+0x20` by `d[0x0C]`: with `s` the old value, 1 gives
`s * p`, 2 gives `s * (2 - p)`, 3 gives `s * (sinf(p * pi) + p)` and 4 gives `0.05 * p + 0.95`; any other value leaves
it². A non-zero float `d[0x10]` adds `2 * pi * d[0x10] * (1 - p)` to `+0x18`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244C44`-`0x00244C5A` |
| ² | `0x00244C66`-`0x00244D2D` |
| ³ | `0x00244D32`-`0x00244D60` |

</details>

Last, while the tween bit `0x8` of `+0x80` runs, the float `+0x84` goes to box `+0x10`, `+0x14` or `+0x18` for the
slot `(+0x80 >> 10) & 0xF` of 0, 1 or 2¹. The default descriptor `0x00915198` is kind 0 with
`d[4]` = 1 and no curves in its opening and its closing part, so only the alpha follows `p`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244D74`-`0x00244DC1` |

</details>

The box itself is a nine-piece panel. `0x00245E60` sets up a draw record¹ and calls `0x002455A0` when
`+0x40` bit `0x100` is set, otherwise `0x00245170`². `0x00245170(widget, record)` draws nothing while
`0x002DD4B0()` (the dword `0x0215E6D0`) is 0. Otherwise:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002D8530` |
| ² | `0x002461D9`-`0x002461F0` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It takes the atlas `0x0208EAA0` (`cm_win_c`), or `0x0208EAB0` with `+0x40` bit `0x400000`, and nine consecutive 8-byte pieces from the index its header gives at `+0x44`: `i16` x and y, then 12-bit width and height. |   |
| 2 | The middle column is the widget width `+0x9C` less the two corner widths plus `+0xA6`; the middle row the height `+0x9E` less the two corner heights plus `+0xA7`. The panel starts at `+0xA4`, `+0xA5`. |   |
| 3 | Its colour is `0x80808080` for a style byte `+0xA3`, read as signed, below 2, else colour-table entry `+0xA3 + 0x92`; its palette byte is the first piece's byte `+7` for a style below 10, else `0x002DD7B0(+0xA3 + 0x92)`. Bit `0x100000` of the record's `+0x5C` is set for the styles 1 and 10 and otherwise copies widget flag `0x800000`. | `0x002DD7E0`<br>`0x002452DF`-`0x00245315` |
| 4 | It draws the nine pieces row by row with `0x002DA7C0` between `0x002DAF30` and `0x002DAC70`, leaving out the middle row or column when its size is not above 0. |   |

The other panel, `0x002455A0`, takes the atlas `0x0208EA98` and draws up to three layers: a shadow, only with bit
`0x8000000` of `+0x40`, a coloured panel, and an uncoloured one over it. The coloured layer gives each corner of a
piece its own colour, entry `44 + 4 × style + n` of the colour table, with the style byte read as signed¹. The n of the four corners comes from one of two tables: `0x00915208`, by row, or, with bit
`0x4000000` of `+0x40`, `0x00915218`, by row and column:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00245872`-`0x002459BF` |

</details>

| Row | `0x00915208` | `0x00915218`, left column | Middle | Right |
|---|---|---|---|---|
| top | 0, 0, 0, 0 | 0, 0, 0, 0 | 0, 1, 0, 1 | 1, 1, 1, 1 |
| middle | 0, 0, 2, 2 | 0, 0, 2, 2 | 0, 1, 2, 3 | 1, 1, 3, 3 |
| bottom | 2, 2, 2, 2 | 2, 2, 2, 2 | 2, 3, 2, 3 | 3, 3, 3, 3 |

So a style is four colours: the first table shades the panel from top to bottom, and the second from corner to corner.

`0x00272310(widget, out)` gives a widget's place on screen: its own box position¹ plus that of every ancestor up the `+0x10` chain, for `0x003EE420`².
`0x003EE420` also steps four fades of its object with `0x003EEBD0(object, up)`³. Each moves by
`1 / ([0x01DFE0B4] x 9600 / 1000)` and is clamped to 0-1: `+0x1D0` up when `up` is non-zero, `+0x88` up with `+0x1D4`
bit `0x100`, and `+0x188` and `+0x1B8` up with `+0x1D4` bit `0x200`; each goes down otherwise.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00246480` |
| ² | `0x003EE511`, `0x003EE51F` |
| ³ | `0x003EE6A4` |

</details>

`0x003EEA80(block, kind, flag, element, fade)` draws the sprite records of the two `0x30`-byte blocks at `+0x170` and
`+0x1A0` of that object (`0x003EE612`, `0x003EE637`, with the fade `+0x1D0`), while the block's `+0x18` is positive:

- it scales the element's width word `+0x58` by `+0x18 x fade`: `+0x58 = (int)(+0x58 × fade × +0x18)`, cut toward
  zero¹, and puts the width and `+0x5C` back afterwards;
- for the one or (with `+0x1C` set) two 8-byte records at `+0x08` it takes x and y from words 0 and 1, u and v as the
  two 12-bit fields of dword `+0x04`, and byte `+0x07`: its high nibble picks a row of the picture's palette table
  (`[[block] + 0x20] + 0x30`, row `+0x12`) and its low nibble is added, giving element `+0x5C`;
- each record is drawn with `0x002D8CB0(element, [block], rect, kind, flag)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EEAC2`-`0x003EEAF5` |

</details>

`0x003EE8C0(object, text, a, b)` sets those fades up for a new text. The object holds two 0x1E0-byte
text entries at `+0xC0`, and the index `+0x4B0` toggles between them:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It clears bits `0x100` and `0x200` of the old entry's `+0x1D4`, moves the index and sets both bits on the new one. |   |
| 2 | It copies up to 0x80 bytes of `text` into the entry; a null or empty text leaves it empty. | `0x00254F30` |
| 3 | It clears bit `0x200` again when `a` and `b` are both 0, zeroes `+0x1D0`, `+0x88`, `+0x188` and `+0x1B8`, keeps `a` at `+0x18C` and `b` at `+0x1BC`, and runs `0x002B3400(entry + 0xA0, 0, 0)`. |   |

The battle menu's title writer `0x0027D480`¹ and `0x00298250` (`0x002984C0`, on its `+0xC0`) call it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027D52F` |

</details>

Two helpers set those offset bytes, and a third sets the per-tick skip:

- `0x002476E0(widget, d)` adds the low bytes of the four words at `d` to `+0xA4`-`+0xA7` when bit `0x80` is set and bit `0x100`
  clear; `0x002A70B0` calls it.
- `0x00247810(widget)` reads the three bits `0x70000` of `+0x44`. With bit `0x40000` clear it sets `+0xAD` to -7 when bit `0x20000` is
  set and to 6 otherwise, and `+0xAC` the same way from bit `0x10000`; with bit `0x40000` set it writes only the -7 values.
  `0x00227EE0`, `0x002A6A80` and the confirmation window `0x0057C480` call it.
- `0x002478D0(widget, on)` sets or clears bit `0x40000`, the per-tick skip, on a widget and every descendant (first child
  `+0x18`, next sibling `+0x20`); `0x00285290` calls it.

`0x00247780(on)` sets bit `0x1` of `0x0208ED58`. While it is set, both passes also call `0x00245510` for a root whose `+0xC0`
is 1, which hands the root's position and alpha to `0x00367940`¹; the
first pass does so only while `0x0208F568` is 0. The script verbs `fsmenu_showcursor` and `fsmenu_hidecursor` set and
clear the bit².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002450D7`-`0x002450F5`, `0x00245137`-`0x00245149` |
| ² | `0x00510964`, `0x005109A3` |

</details>

### The per-tick update and the input turn

Five UI tick functions¹ each flip the parity `0x0208ED5C`² and run the drain `0x00248030` over the root widgets. `0x002508E0` calls `0x002481A0` and then `0x00248030` on
the roots `0x0208EA38`, `0x0208EA40` and `0x0208EA48`, the first only when its qword `+0x18` is not null. `0x00248190` and
`0x002481C0` follow, then `0x00244970` on the same three roots under the same test, then `0x00250CA0`, and the body ends in
a jump to `0x003676B0(1)`³. The drain:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00250540`, `0x002506D0`, `0x00250730`, `0x002507C0`, `0x002508E0` |
| ² | `0x002481A0` |
| ³ | `0x002508E4`-`0x00250957` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The drain walks the root's tree in pre-order: a widget's first child, else its next sibling, else back up through the parents until it reaches the root. | `0x00248113`-`0x0024815F` |
| 2 | It acts only on widgets whose generation bit `0x20000` differs from the parity and steps only to such children and siblings. Each widget it steps to gets the half-rate phase update the root gets (below, `0x002480B7`-`0x002480C8`, `0x0024812C`-`0x0024813A`). | `0x00248073`-`0x00248080`, `0x0024811C`-`0x00248156` |
| 3 | A widget with bit `0x400` set is released, and the walk goes on at its next sibling, or at its parent when it has no next sibling or that sibling is already stamped. | `0x00248086`-`0x00248097`<br>`0x0024809C`-`0x002480D6` |
| 4 | Every other widget gets bit `0x4` set and message 2 unless bit `0x40000` is set or it has no procedure, and its generation bit is restamped from the parity. | `0x002480DB`<br>`0x002480E1`-`0x002480F9`<br>`0x00248101`-`0x00248110` |

`0x002284F0` also runs the drain¹. So a tick sends message 2 once to each widget in the trees of the roots
it drains, except those that steps 3 and 4 leave out. `0x002506D0` drains only `0x0208EA48`² and
`0x00250730` only `0x0208EA28`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022865C` |
| ² | `0x002506ED`-`0x002506F4` |
| ³ | `0x0025076E`-`0x00250775` |

</details>

The same ticks give the focus widget its input turn¹: message 10, or 11 when a widget up its parent
chain has bit `0x200` set². The walk starts at the focus widget `0x0208EBC0`; every widget it
passes, up to the first with bit `0x200` or to the root, must have bits `0x1` and `0x8`, or nothing is sent³. With no focus widget, or a focus widget without a procedure, nothing is sent either⁴; the message goes to the focus widget's procedure by a tail jump.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002481C0` |
| ² | `0x002481D0`-`0x0024820D` |
| ³ | `0x002481D3`-`0x002481DB` |
| ⁴ | `0x002481CD`, `0x002481EF`, `0x00248201` |

</details>

### The focus stack

| Cell | Holds |
|---|---|
| `0x0208EAC0` | 32 widget slots |
| `0x0208EBC8` | the count |
| `0x0208EBC0` | the widget with the focus |

- `0x002470D0(widget)` takes the focus. It does nothing for a null widget¹.
- While the inactive-window task exists² and the qword `[0x0209AC30] + 0x308` is 0, `0x002470D0` only hands
  the widget to `0x002286B0`, which keeps it for later (`0x002470DD`-`0x002470FF`, [Pause screen](pause-screen.md)).
- Otherwise `0x002470D0` pushes the widget³ and switches to it⁴, unless it has the focus already
 ⁵.
- A full stack drops its oldest entry⁶.
- `0x00244830(old, new, back)` clears the old widget's bit `0x10` and sends it message 9, then sets the new widget's
  bit `0x10` and sends it message 8, with `a` = 1 when `back` is non-zero and 0 otherwise⁷.
- In `0x00244830` a null widget is skipped, and a widget without a procedure gets its bit changed but no message. The
  new widget, null included, is stored in `0x0208EBC0`⁸. `0x002470D0` passes `back` = 0⁹ and
  `0x002448D0` passes 1¹⁰.
- `0x002448D0(widget)` gives the focus up. When the widget holds the focus (it is compared with `0x0208EBC0` only, not
  with the stack's top), the top entry is cleared and popped and the new top, if any, takes the focus
 ¹¹; otherwise its topmost copy is taken out of the stack (`0x00244700(widget, 0)`). It then does
  the same for each child¹².
- `0x00244700(widget, all)` takes a widget out of the stack wherever it sits, every copy when `all` is set and the
  topmost one otherwise, then drops entries equal to their neighbour. `0x002446E0(widget)` gives the focus up and
  removes every copy.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002470D0`-`0x002470D3` |
| ² | `0x00228480` |
| ³ | `0x00244640` |
| ⁴ | `0x00244830` |
| ⁵ | `0x00247104`-`0x00247122` |
| ⁶ | `0x00244650`-`0x002446C2` |
| ⁷ | `0x00244865`-`0x002448AD` |
| ⁸ | `0x002448AF` |
| ⁹ | `0x0024711C` |
| ¹⁰ | `0x00244920` |
| ¹¹ | `0x002448E6`-`0x00244929` |
| ¹² | `0x00244937`-`0x0024494F` |

</details>

### Opening and closing runs

`0x00246AD0(parent, widget)` opens a widget:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It attaches the widget under `parent` when it has no parent, and activates it.<br>• A null widget returns at once. It clears the widget's `+0x40` bit `0x40` and sets bit `0x2`. With no parent the attach `0x00248220` activates it under an active parent that has bit `0x20`; with a parent it calls `0x002473F0(widget, 1)` only when the widget's bit `0x20` is set, and otherwise only sets bit `0x2`. | `0x00246AF5`<br>`0x00246AD3`<br>`0x00246ADE`-`0x00246B18`<br>`0x00246AFC`-`0x00246B18` |
| 2 | It sets the rate: 1.0, or one over the game's speed steps in the field at game speed. | `0x00246B1B`-`0x00246B49` |
| 3 | From states 0 and 1 it starts a forward run: the descriptor's length in milliseconds becomes `ms x 60 / 1000` frames, started at the frame counter `0x0208F570`.<br>• It sets `+0x40` bit `0x200`, takes the default descriptor `0x00915198` when bit `0x8000` is set or `+0x48` otherwise, and stores it at `+0x68`, the start at `+0x74` and 0 at `+0x78`. The length is the descriptor's word `+0x02`, or, when `+0x7C` bit `0x400` is set, `(+0x7C >> 12) & 0x3FF`, and the bit is cleared; the frames go to `+0x70`. | `0x00246BDF`-`0x00246BEC`<br>`0x00246B95`-`0x00246BBD`<br>`0x00246BC4`-`0x00246BDA` |
| 4 | From state 4 it reverses a closing run in place.<br>• The start becomes `2 x 0x0208F570 - +0x70 - +0x74`, with `+0x70` set to 0 first when `+0x40` bit `0x8000` is set. | `0x00246B72`-`0x00246B90` |
| 5 | It sets state 2 and sends message 14.<br>• It keeps the bits of `+0x7C` outside `0x2D` and sets `0x12`, so the state nibble is 2, bit `0x10` is set and bit `0x20` is clear; message 14 goes to the procedure `+0x00` when it is not null.<br>• In states 2, 3 and 5-15 it stops after the rate: no run, no state change and no message 14. | `0x00246BFF`<br>`0x00246BEF`-`0x00246BF3`<br>`0x00246B5C`-`0x00246B6C` |

`0x00247570(widget, descriptor)` installs a widget's descriptor at `+0x48`, or the default `0x00915198` for 0. HUD and menu
code takes most of theirs from the table of `0x28`-byte descriptors at `0x009158C0`, entry `i` through `0x002735E0(i)`
(for example `0x0029BEE8`, `0x0028B92A`).

`0x00244DD0(widget)` closes a widget:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | A null widget returns at once. It sets the rate as the open does: 1.0, or one over the game's speed steps in the field at game speed. | `0x00244DD3`<br>`0x00244DE1`-`0x00244E0F` |
| 2 | An inactive widget (`+0x40` bit `0x1` clear) gets state 1 at once, with no run. | `0x00244E1A`-`0x00244E27` |
| 3 | From states 0 and 3 it starts a backward run at the frame counter `0x0208F570`.<br>• It sets `+0x40` bit `0x200`, takes the default descriptor's closing half `0x009151AC` when bit `0x10000` is set, or the closing half of its own descriptor, `+0x48` + `0x14`, otherwise, and stores it at `+0x68`, the start at `+0x74` and 1.0 at `+0x78`.<br>• The length is that half's word `+0x02`, the descriptor's word `+0x16`, in milliseconds, 0 when `0x00181C90` returns 1; when `+0x7C` bit `0x800` is set it is `+0x7C >> 22` instead, whatever `0x00181C90` answered, and the bit is cleared. `ms x 60 / 1000` frames go to `+0x70`. | `0x00244E47`-`0x00244E95`<br>`0x00244E9C`-`0x00244EBF`<br>`0x00244EC2`-`0x00244ED4` |
| 4 | From state 2 it reverses an opening run in place.<br>• The start becomes `2 x 0x0208F570 - +0x70 - +0x74`, with `+0x70` set to 0 first when `+0x40` bit `0x10000` is set. | `0x00244E62`-`0x00244E7B` |
| 5 | Both runs set state 4. After a run or the inactive path it sets `+0x7C` bits `0x30` and sends message 15 to the procedure `+0x00` when it is not null.<br>• In states 1 and 4-15 it stops after the rate: no run, no state change and no message 15. | `0x00244ED7`-`0x00244EDB`<br>`0x01E0C0F8`<br>`0x00244EDF`-`0x00244EF5`<br>`0x00244E3E`-`0x00244E41` |

Every tick the walker `0x00244970`, a jump to `0x00244980`, walks the widget tree:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | An inactive widget (`+0x40` bit `0x1` clear) is not stepped: the walker goes straight to its children. | `0x0024498C`-`0x0024498E` |
| 2 | An active widget first has its children re-sorted when it has bit `0x2000`, and is then stepped with `0x00246C20`, which sends message 25 first, steps one tween channel (messages 22 and 17, 21, 23), and ends a run with message 19 (forward) or 20 (backward). | `0x00244990`-`0x0024499F`<br>`0x002449A9`<br>`0x0024701E`-`0x0024706B` |
| 3 | Then it walks the widget's children in sibling order, from `+0x18` through each `+0x20`. | `0x002449F4`-`0x00244A0F` |

When `0x00246C20` answers non-zero and the state nibble of `+0x7C` is then 1¹, as it is when a
closing run has just ended², the walker skips step 3 for that widget in that tick and takes one
of three exits:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002449AE`-`0x002449BA` |
| ² | `0x0024704D`-`0x00247074` |

</details>

- With `+0x40` bit `0x40` set it tears the widget down through `0x00245020`¹.
- Otherwise, with bit `0x20` set, it runs `0x002473F0(widget, 0)` and clears bit `0x2`².
- With neither bit it only clears bit `0x2`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002449BC`-`0x002449CB` |
| ² | `0x002449D0`-`0x002449DE` |
| ³ | `0x002449E8`-`0x002449EB` |

</details>

`0x0208F570` advances in four of the five tick functions, all but `0x002508E0`. `0x00228700` saves it in `0x01FD46F4`¹, and `0x00228130` writes the saved value back².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00228738`-`0x0022874F` |
| ² | `0x0022818C`, `0x0022819C` |

</details>

### Tweens

Besides its opening and closing runs, a widget has four animated values, one per bit of `+0x80`. Each starter
refuses while any of the other three bits is set. The starters of bits `0x1`, `0x2` and `0x4` record the start
value, the change and the length `ms x 60 / 1000` frames, and store a curve in the bits `0x3C00`. The starter of
bit `0x8` records none of the three: it also refuses when the value equals the float `+0x84`¹, clears the bits `0x3C00`, puts its slot AND 3 into the bits `0xC00`² and stores the value at `+0x84`³:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002472B9`-`0x002472C6` |
| ² | `0x002472CF`-`0x002472E1` |
| ³ | `0x002472E8` |

</details>

| Bit | Starter | Animates | Message per step |
|---|---|---|---|
| `0x1` | `0x002468A0(widget, x, y, curve, ms)` | the position `+0x98`/`+0x9A` | 22, and 17 at the end |
| `0x2` | `0x00247130(widget, w, h, anchor, ms)`, curve 1 | the size `+0x9C`/`+0x9E`; anchor bit `0x1` or `0x2` keeps the right or bottom edge in place (`0x00246EAE`-`0x00246EDE`) | 21 |
| `0x4` | `0x00247300(widget, from, to, curve, ms)` | the float `+0x8C` | 23 |
| `0x8` | `0x002472A0(widget, value, slot)` | nothing: the float `+0x84` is copied into the draw box's float at `+0x10`, `+0x14` or `+0x18` for slot 0, 1 or 2 (`0x00244D74`-`0x00244DC1`) | no message |

`0x00247260` starts bit `0x2` like `0x00247130` and then replaces the curve with its sixth argument. `0x002468A0` sends 17
twice instead of starting when the widget is already at the target¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002468DE`-`0x00246922` |

</details>

Each tick `0x00246C20` steps the lowest running bit. The elapsed frames are multiplied by the rate `+0xB8` while the
game runs at speed¹; `0x002418F0` sets that rate the way the opening run does: 1.0, or one over
the speed steps² when `0x00229DF0` is set and `0x00229EA0` returns 2.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00246C58`-`0x00246C7D` |
| ² | `0x00229E70` |

</details>

The curve function `0x00248F40(curve, length, t)` returns 1.0 once `t` reaches `length`; before that, with
`p = t / length`:

| Curve | Value |
|---:|---|
| 0, 6-15 | `p` |
| 1 | `sin(p x pi / 2)` |
| 2 | `1 - sin((p / 2 + 0.5) x pi)` |
| 3 | `0.5 - 0.5 x sin((p + 0.5) x pi)` |
| 4 | `0.6 + 0.4 x sqrt(p)` (`0x003A1D30`) |
| 5 | `0.4 + 0.3 x sin(p x pi / 2) + 0.3 x p` |

Many menu rows fade their alpha `+0xA0` or colour byte `+0xA1` with a pair of helpers that keep their state in the row
widget's own `+0xC0`-`+0xD3`:

- `0x002D04F0(widget, to, which, curve, ms)` starts the fade: bit `0x1` of `+0xC0` running, the bits `0x3C` the curve, the bits `0xC0`
  `which` (above 0 for `+0xA1`), the start value at `+0xC4`, the change at `+0xC8`, the length `ms x 60 / 1000`
  frames at `+0xCC` and the start frame `0x0208F570` at `+0xD0`.
- `0x002D0410(widget)`, run each tick by the row, writes `start + change x 0x00248F40(curve, length, now - start)` to the
  byte and clears the running bits when the curve reaches 1.0.

The Party Menu's member rows, the Status and Equip rows and the license board use them¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00284D76`, `0x002C1D26`, `0x00557EA1`, `0x0028453E`, `0x0055A761` |

</details>

### Teardown

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x00244F00` asks for the close of a widget that is not 0 and first sets its `+0x40` bit `0x40`, close requested.<br>• With bits `0x1` and `0x20` of `+0x40` both set it hands the widget to the close `0x00244DD0`, which starts a closing run from state 0 or 3 and turns an opening run back from state 2.<br>• Otherwise it sends message 15 only when the widget's procedure `+0x00` is set and tears the widget down now through `0x00245020`. | `0x00244F00`-`0x00244F03`<br>`0x00244F0A`<br>`0x00244F11`-`0x00244F20`<br>`0x00244E2C`-`0x00244E41`<br>`0x00915058`<br>`0x00244F25`-`0x00244F34`<br>`0x00244F39` |
| 2 | `0x00245020` gives up the focus, sends message 18 to the widget and every descendant, and releases it. A widget with bit `0x20` is instead deactivated and marked for release on the next tick.<br>• A null widget is left alone. The focus is given up through `0x002448D0`, which does the same for every descendant, and then `0x00244700(widget, 1)` takes every copy of the widget off the focus stack; the release is a tail jump to `0x002482E0`.<br>• The deferred path is `0x002473F0(widget, 0)`, then bit `0x2` cleared and bit `0x400` set. | `0x002473B0`<br>`0x00245072`-`0x0024509B`<br>`0x00245023`<br>`0x00245032`-`0x0024503F`<br>`0x00245085`<br>`0x0024508A`-`0x0024509B` |
| 3 | The release `0x002482E0` releases the children, unlinks the widget, frees an owned array (`+0x50` bit `0x2`), with a procedure sends message 24, clears `+0x40` bit `0x400` and the low four bits of `+0x7C`, has `0x00228450` zero `[0x01FD4948]+0xC8` when that holds the widget, clears the procedure, frees the storage (a borrowed widget instead has bit `0x4000` and byte `+0xA2` cleared) and jumps to `+0x08` when set. | `0x00248308`-`0x00248405` |

### The half-rate phase counter

`+0xB4` lets a widget work on every other tick. The constructor sets it to 1 when `0x001EDDA0` returns 0 and
`0x00314960` is non-zero¹; the drain clears it when `0x001EDDA0` returns non-zero and counts it up
otherwise². `0x001EDEC0(phase)` answers 1 always when `0x01DFE0C0` is set or `0x01F82E38` is clear,
and the phase's low bit inverted otherwise. It has 43 callers in the executable, one per function, and each passes
its widget's `+0xB4` before doing its gated work:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024674A`-`0x0024675C` |
| ² | `0x00248044`-`0x00248059` |

</details>

| Function | Loads `+0xB4` | Calls `0x001EDEC0` |
|---|---|---|
| `0x0023E020` | `0x0023E25F` | `0x0023E265` |
| `0x0023E560` | `0x0023E60C` | `0x0023E612` |
| `0x00241D40` | `0x0024218B` | `0x00242191` |
| `0x00252030` | `0x002521DD` | `0x002521E3` |
| `0x00276D30` | `0x00276FA0` | `0x00276FA6` |
| `0x0027C870` | `0x0027C8C0` | `0x0027C8C6` |
| `0x00299090` | `0x00299374` | `0x0029937A` |
| `0x0029A0A0` | `0x0029A302` | `0x0029A308` |
| `0x0029E110` | `0x0029E1AB` | `0x0029E1B1` |
| `0x002A1FB0` | `0x002A21B7` | `0x002A21BD` |
| `0x002A6190` | `0x002A6459` | `0x002A645F` |
| `0x002B6DB0` | `0x002B70CA` | `0x002B70D0` |
| `0x002B7B80` | `0x002B8394` | `0x002B839B` |
| `0x002BAF80` | `0x002BBCD0` | `0x002BBCD7` |
| `0x002BC3E0` | `0x002BC86F` | `0x002BC875` |
| `0x002BE490` | `0x002BE4A8` | `0x002BE4AE` |
| `0x002D2DB0` | `0x002D37AE` | `0x002D37B4` |
| `0x002D5590` | `0x002D55B2` | `0x002D55B8` |
| `0x002D5690` | `0x002D5704` | `0x002D570A` |
| `0x002D5830` | `0x002D5889` | `0x002D588F` |
| `0x002D59E0` | `0x002D5A16` | `0x002D5A1C` |
| `0x002D5C80` | `0x002D5CD9` | `0x002D5CDF` |
| `0x002D5EB0` | `0x002D636C` | `0x002D6372` |
| `0x0035D6B0` | `0x0035D7BF` | `0x0035D7C5` |
| `0x00366B80` | `0x00366EFB` | `0x00366F01` |
| `0x00394130` | `0x00394184` | `0x0039418A` |
| `0x003C95C0` | `0x003C9701` | `0x003C9707` |
| `0x003EEEC0` | `0x003EEF27` | `0x003EEF2D` |
| `0x003EF050` | `0x003EF11C` | `0x003EF122` |
| `0x003EF2E0` | `0x003EF306` | `0x003EF30C` |
| `0x003EF4A0` | `0x003EF57B` | `0x003EF581` |
| `0x003EF830` | `0x003EF95B` | `0x003EF961` |
| `0x003F4060` | `0x003F40AF` | `0x003F40B5` |
| `0x004061F0` | `0x004062A0` | `0x004062A6` |
| `0x00407590` | `0x00407604` | `0x0040760A` |
| `0x0053E380` | `0x0053E479` | `0x0053E47F` |
| `0x005528C0` | `0x0055354A` | `0x00553550` |
| `0x005542D0` | `0x00554975` | `0x0055497B` |
| `0x0057C480` | `0x0057C8C0` | `0x0057C8C6` |
| `0x0057F7D0` | `0x0057F804` | `0x0057F80A` |
| `0x0057FE80` | `0x00580356` | `0x0058035C` |
| `0x00581490` | `0x00581516` | `0x0058151C` |
| `0x00582860` | `0x00582A31` | `0x00582A37` |

### The widget that registers itself once

`0x00565DD0` builds the `0x200`-byte widget `0x00565E00` only while `[0x0209AC30] + 0x168` is empty¹; its message 1
stores itself there and its message 18 clears it². So at most one exists at a time, always from
the heap.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00565DD7` |
| ² | `0x00565E50`, `0x0056622D` |

</details>

### The title asset and its consumer

| Widget | Factory | Size | Procedure | Kept at |
|---|---|---|---|---|
| title asset | `0x00394460` | `0xD8` | `0x00394070` | `0x02AEE4C0` |
| its consumer | `0x00394530` | `0x1D0` | `0x003939B0` | `0x02AEE4C8` |

The script verbs `fsttl_initialize`¹ and `fsttl_opencommand`² build them. The asset publishes
itself on message 1 and sets `+0xC0` bit `0x1` on message 16. The consumer refuses to be built before the asset exists³, and each tick it waits for that bit⁴ and passes the asset's `+0xD0` on to
`0x003946B0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00511EA0` |
| ² | `0x00511F90` |
| ³ | `0x00394543` |
| ⁴ | `0x00393A88`-`0x00393A9F` |

</details>

The verbs read and set the pair's bits: `fsttl_initialize` answers the asset's `+0xC0` bit `0x1`¹,
`fsttl_opencommandsync` waits through `0x003944D0`, which answers 0 while `0x01EFAC12` is 2 and the consumer's `+0xC4`
bit `0x2` is clear, and `fsttl_closecommand` sets the consumer's `+0xC4` bit `0x4`². The consumer opens its
confirm through `0x00394380` and paints its rows with `0x00393950`, which, when `0x00264150`
answers non-zero, recolours row 0 with colour 1 and the others with colour 0³, and sets each row's picture cell.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00394500` |
| ² | `0x00394350` |
| ³ | `0x00393240` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

### The target tab strip

The strip is `0xD0` bytes. `0x0027C870` is installed only by the battle menu¹, so every tab strip is the one inside the battle
menu, at `+0x60E0`. Its header fields mean what they mean for every widget; the ones below are those the strip's
own code uses.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027A12F` |

</details>

`TargetTabStrip` (`0xD0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | proc | `+0x00` of the target tab strip, the `0xD0`-byte widget the battle menu builds inside itself at `+0x60E0` (`0x00245000` at `0x0027A13E`, procedure lea `0x0027A12F`): its procedure `0x0027C870`, installed nowhere else, so every tab strip is this one. Stored by the constructor `0x002465F0` (`0x00246641`), set to 0 by the release `0x002482E0` (`0x002483CE`). Called with a message by the widget code that reaches the strip through the tree: the tick drain `0x00248030` (`0x002480E7`, message 2), the run step `0x00246C20` (`0x00246C42`, `0x00246D93`, `0x00246DAB`, `0x00246EE5`, `0x00246F8D`, `0x0024700E`), the draw walk `0x00245E60` (`0x002462B0`, `0x0024633A`, `0x002463AA`), the activation `0x002473F0` (`0x0024743E`) and `0x00247490` (`0x002474C5`), the open `0x00246AD0` (`0x00246BF7`), the closes `0x00244DD0` (`0x00244EE3`), `0x00244F00` (`0x00244F25`), `0x00245020` (`0x00245044`) and `0x002473B0` (`0x002473B6`), the release `0x002482E0` (`0x002483A0`) and the deliveries `0x002753F0` (`0x002753FA`) and `0x00275440` (`0x00275460`); the battle menu asks whether it is set through `0x00273A20` (`0x00273A22`). The focus code (`0x00244830`, `0x002481C0`) reads only the focused widget's, and the strip is never given the focus. |
| `+0x08` | `u8[80]` | header08 | the widget header from `+0x08` to `+0x57` (The header above) |
| `+0x58` | `void*` | layout | `+0x58` of the target tab strip: its layout record, record 30 of unit 1 of the menu layout block ([`0x0209AC30`] + 8), stored by the layout decoder `0x002432B0` (`0x00243305`) from the strip's message 1 (`0x0027CC83`). Read only by the strip's code, for the x (+4) and width (+8) that centre it (`0x00276B21` in `0x00276960`, `0x0027B147` in `0x0027B120`, `0x0027DCEC` in `0x0027DCA0`); no widget code reads it. |
| `+0x60` | `void*` | items | `+0x60` of the target tab strip: the array of its layout items, allocated and filled by `0x002432B0` (`0x002433AA`, read back at `0x002433E0`; 0 at `0x0024338C` when the record has no items) and freed by the release `0x002482E0` (`0x0024833E`, `0x00248360`, `0x0024838A`, `0x00248398`). Items 2-5 are the four tabs (tables `0x00915BE0`, `0x00915BF0`), 6 and 7 the side arrows. The draw walk `0x00245E60` paints them through `0x002435C0` (`0x002435D7`); the strip's code reads it in `0x00276830` (`0x0027689B`, `0x002768C8`, `0x002768F6`, `0x0027691F`), `0x00276960` (`0x00276A55`, `0x00276AFB`, `0x00276B1D`, `0x00276B84`), `0x0027B120` (`0x0027B139`, `0x0027B154`, `0x0027B178`, `0x0027B19E`, `0x0027B1C4`), `0x0027B290` (`0x0027B2A0`, `0x0027B300`, `0x0027B315`, `0x0027B33D`, `0x0027B352`, `0x0027B37A`, `0x0027B38A`), `0x0027C870` (`0x0027C8D3`, `0x0027C90F`, `0x0027C95E`, `0x0027CA75`, `0x0027CBB5`) and `0x0027DCA0` (`0x0027DCC6`, `0x0027DCE8`, `0x0027DD4A`, `0x0027DD73`). |
| `+0x68` | `u8[20]` | header68 | the widget header from `+0x68` to `+0x7B` (The header above) |
| `+0x7C` | `u32` | state | `+0x7C` of the target tab strip: its run state word (low nibble 0-4, 2 opening, 3 open). Written by the constructor `0x002465F0` (`0x002466D8`), the open `0x00246AD0` (`0x00246BD4`, `0x00246BEF`, `0x00246BF3`), the close `0x00244DD0` (`0x00244E1F`, `0x00244E23`, `0x00244EBC`, `0x00244ED7`, `0x00244EDB`, `0x00244EDF`), the run step `0x00246C20` (`0x00247029`, `0x00247047`, `0x0024705B`, `0x00247079`) and the release `0x002482E0` (`0x002483BE`). Read by the tick walker `0x00244980` (`0x002449B2`), the run box `0x00244A20` (`0x00244A30`), `0x00244DD0` (`0x00244E2C`, `0x00244EAA`), `0x00246AD0` (`0x00246B51`) and `0x00246C20` (`0x00246FB1`); the battle menu marks a tab only on a strip in state 2 or 3 (message 50; `0x0027A275`, `0x0027A28A` in `0x00279E20`). |
| `+0x80` | `u8[24]` | header80 | the widget header from `+0x80` to `+0x97` (The header above) |
| `+0x98` | `i16` | x | `+0x98` of the target tab strip: its x on screen, tween channel 0's first word. `0x002465F0` clears it with `+0x9A` (`0x00246711`); the strip's message 1 sets it from its layout record (`0x0027CC9E`); `0x00276960` (`0x00276B95`) and `0x0027DCA0` with an argument (`0x0027DD60`) place it at the centred x; otherwise `0x0027DCA0` moves it half way there each call and snaps within 1 (`0x0027DDA8`, `0x0027DDC8`, `0x0027DDD7`); a position tween's step `0x00246C20` writes it (`0x00246D2A`, `0x00246D69`, `0x00246EBF`). The draw walk reads it for the box (`0x00245EB9` in `0x00245E60`, `0x00246499` in `0x00246480`). |
| `+0x9A` | `u8[38]` | header9A | the widget header from `+0x9A` to `+0xBF` (The header above) |
| `+0xC0` | `u8` | padC0 | cleared with the object; read and written by no other instruction; nothing fixes its width |
| `+0xC1` | `u8` | filter | `+0xC1` of the target tab strip: the target filter, 1 or 0, from bit `0x4` of `+0x61CC`; written by `0x00276960` (`0x00276992`) and the battle menu's refresh (`0x0027A22C`), read by the strip's tick (`0x0027C9AB`) and passed to `0x0027AF80`, which for filter 1 skips rows with flag bit `0x2` and units with KO, Stone or bit `0x80000000`, and for every filter skips units whose byte `+0x0A` (`0x002647E0`) has bit `0x4` (filter 0) or bit `0x1` (filter 1). |
| `+0xC2` | `u16` | action | `+0xC2` of the target tab strip: the action id whose targets the tabs offer, copied from `+0x61BA` by `0x00276960` (`0x002769A4`) and the refresh (`0x0027A232`); read by the strip's tick (`0x0027C9B3`), which puts it at `+0x1C` of the target list requests of `0x0027AF80` and `0x0027B090` (the action id of the list builder `0x0031EB20`). |
| `+0xC4` | `u32` | member | `+0xC4` of the target tab strip: the handle of the acting party member, copied from `+0x61BC` by `0x00276960` (`0x0027699E`) and the refresh (`0x0027A226`); read by the strip's tick (`0x0027C9BA`) as the member of the target list requests (`+0x08` of `0x0031EB20`'s list block). |
| `+0xC8` | `i16` | markedList | `+0xC8` of the target tab strip: the target list kind 16-19 whose tab is marked; `0x00276830` stores it (`0x00276943`) after drawing the other tabs one palette further on. The strip's tick reads it (`0x0027CA02`, `0x0027CB38`) and always enables the marked kind's tab: kind 16 bit `0x1`, 17 bit `0x2`, 18 bit `0x8` and 19 bit `0x4` (`0x0027CA29`-`0x0027CA64`, `0x0027CB62`-`0x0027CB9D`). |
| `+0xCA` | `u8` | recheckTicks | `+0xCA` of the target tab strip: ticks since the enabled tabs were last re-checked. The strip's tick adds 1 (`0x0027C94B`) and, while it is 30 or less (`0x0027C951`), while the strip's and its first item's tween channel 0 are idle and no run was started on the strip (`0x0027C965`-`0x0027C995`), re-checks the tabs and sets it to 0 (`0x0027C9C1`); above 30 it lays the tabs out from `+0xCF` unchanged. `0x00276960` (`0x00276BA8`, `0x00276BB1`) and the refresh (`0x0027A240`) set it to 0. |
| `+0xCB` | `i8` | tutorialGroup | `+0xCB` of the target tab strip: the tutorial command group, the low byte of `+0x61C2`, stored by `0x00276960` (`0x002769AC`) and the refresh (`0x0027A239`); the strip's tick reads it (`0x0027C9A2`) for the word `+0x04` of the list-`0x1C` request of `0x0027AF80`, the group the tutorial limits ask `0x0032A320` about. |
| `+0xCC` | `u8` | arrow6Ticks | `+0xCC` of the target tab strip: ticks left of side arrow 6's nudge. The battle menu sets 4 when a negative tab step marks a tab (`0x0027A2C1`); while it is not 0 the strip's tick draws item 6 2 lower and takes 1 off (`0x0027C917`, `0x0027C928`). |
| `+0xCD` | `u8` | arrow7Ticks | `+0xCD` of the target tab strip: the same for side arrow 7, set to 4 for a positive tab step (`0x0027A2B5`); the strip's tick reads and lowers it (`0x0027C8DB`, `0x0027C8EC`). |
| `+0xCE` | `u8` | requestedMask | `+0xCE` of the target tab strip: the tab mask the menu asked for (bits `0x1`, `0x2`, `0x8` and `0x4` for tabs 0-3, table `0x00915BE0`), the `0x00276960` argument from `+0x61E4`, stored at `0x002769CA`; the strip's tick starts each re-check from it (`0x0027C99B`), dropping bit `0x4` when `0x0027AF80` finds no row of list `0x1C` and bit `0x8` when `0x0027B090` finds none of list `0xF` (`0x0027C9C8`-`0x0027C9FF`). |
| `+0xCF` | `u8` | enabledMask | `+0xCF` of the target tab strip: the tabs currently enabled. `0x00276960` stores the requested mask (`0x002769D0`), drops bits `0x8` and `0x4` (`0x002769EA`, `0x00276A12`), reads it (`0x00276A2F`, `0x00276AFF`, `0x00276B4E`) and stores the result (`0x00276AEF`); the strip's tick stores each re-check (`0x0027CB24`) and otherwise reads it (`0x0027CB4F`) and stores it back with the marked kind's bit (`0x0027CC62`); `0x0027DCA0` reads it to centre the strip (`0x0027DCCE`, `0x0027DD14`). The side arrows are hidden when exactly one tab is enabled (mask 1, 2, 4 or 8; `0x00276B55`-`0x00276B69`, `0x0027DD1B`-`0x0027DD2F`). |

### The battle menu

The battle menu widget (`0x61F0` bytes, procedure `0x00279E20`, built at `[0x0209BE80] + 0xAB30`;
[Battle menu](battle-menu.md)) keeps its two panels and the target tab strip inside itself, and its own state
after them. Its private messages 33-52 set or read the fields below ([Widget messages](widget-messages.md)).

`BattleMenu` (`0x61F0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0000` | `u8[192]` | header | the widget header (The header above) |
| `+0x00C0` | `u8[24608]` | panels | the two `0x3010`-byte panels, at `+0xC0` and `+0x30D0` |
| `+0x60E0` | `u8[208]` | tabs | the target tab strip, a TargetTabStrip built in place by `0x00245000` (`0x0027A13E`) with procedure `0x0027C870` (layout above) |
| `+0x61B0` | `void*` | cursorBlock | the cursor block at [`0x0209BE80`] + `0xAA60` that keeps the stack of opened lists: `0x00276650` stores its second argument (`0x002766F7`; `0x00290CF0` passes it at `0x00290D88`); read as each new panel's `+0x2FE8` (`0x0027A58D`). |
| `+0x61B8` | `i16` | nextListKind | the list kind to open next: 1, the top commands, when built (`0x0027670D`); message 33 sets it (`0x0027A793`); the tick builds a panel while it is not 0 (`0x0027A3E7`), reads it for the panel (`0x0027A48D`, `0x0027A4B9`, `0x0027A515`, `0x0027A543`, `0x0027A5B6`, `0x0027A67E`, `0x0027A6B3`) and sets it to 0 (`0x0027A6F0`); `0x002767C0` answers it when no child answers message 44 (`0x0027680A`). |
| `+0x61BA` | `u16` | targetAction | the action id of the target list being opened: message 34 stores it (`0x0027A7BC`), sent by the list widget `0x002778C0` at `0x00278660` with its word `+0xDC`; read for the tab strip's action (`0x0027A154`, `0x0027A213`) and as message 1's first argument of each new panel (`0x0027A3F4`). |
| `+0x61BC` | `u32` | member | the handle of the party member whose menu is open: the controlled character `0x0035BAD0` when built (`0x0027A01D`), then message 36 (`0x0027A768`), sent by `0x002778C0` at `0x0027815B` after a left or right step; read for the tab strip (`0x0027A15C`, `0x0027A21A`), for each new panel's `+0x2FE0` (`0x0027A59B`), and by the panel `0x00276D30`, which compares it with `0x0035BAD0` (`0x0027778A`). |
| `+0x61C0` | `u16` | requestId | the router id the menu was requested with, bits `0x7F` of message 1's first argument (`0x00279FD1`, `0x00279FD8`), which `0x00290CF0` takes from [`0x0209BE80`] + `0x10F60` (`0x00290D8F`); read for the refusal test `0x00254550`(`0x00254500`(), id) before the Dismiss confirmation (`0x0027A337`), as each new panel's byte `+0x2FF0` (`0x0027A480`), and by the confirmation `0x0027AA70` (`0x0027AC0B`). |
| `+0x61C2` | `u16` | tutorialGroup | the tutorial command group, message 1's second argument (`0x00279E86`, `0x00279E8B`), which `0x00290CF0` takes from [`0x0209BE80`] + `0x10FA0` (`0x00290D9D`); read for the tab strip's `+0xCB` (`0x0027A143`, `0x0027A20B`) and each new panel's `+0x2FF6` (`0x0027A432`), from which `0x002778C0` fills the word `+0x04` of its list requests. |
| `+0x61C4` | `i16` | panelX | the x at which panels are placed: item 0's x of the menu's layout record 14 plus the record's x (`0x00279EC0`-`0x00279ED2`); read to compute `+0x61C8` (`0x00279F28`) and as each new panel's `+0x98` (`0x0027A465`). |
| `+0x61C6` | `i16` | panelY | the y at which panels are placed: item 0's y plus its height minus 14 plus the record's y (`0x00279ED9`-`0x00279EEB`); read to compute `+0x61CA` (`0x00279F43`) and as each new panel's `+0x9A` (`0x0027A45E`). |
| `+0x61C8` | `i16` | item1OffsetX | item 1's x plus the record's x minus `+0x61C4`, written once when the menu is built (`0x00279F33`); read by no instruction. |
| `+0x61CA` | `i16` | item1OffsetY | item 1's y plus the record's y minus `+0x61C6`, written once when the menu is built (`0x00279F4E`); read by no instruction. |
| `+0x61CC` | `u32` | flags | state and request bits, in the table below |
| `+0x61D0` | `void*` | costIcons | the picture battle_4_c (label `0x009152B0` through `0x01E0C1E8`), fetched by `0x0024A5A0` when the menu is built (`0x00279E9E`); message 43 hands it out (`0x0027A970`), and `0x002778C0` asks for it into its page's `+0x1530` (`0x0027926A`), from which the action-row painter `0x0027CE70` draws the cost icons (`0x0027CFDA`, `0x0027D0BD`). |
| `+0x61D8` | `i16` | layout11X | x of item 0 of layout record 11 plus the record's x, read through a `0xC0`-byte widget built and released at once (`0x00279F55`-`0x00279FC4`); written once (`0x00279F95`); read by no instruction. |
| `+0x61DA` | `i16` | layout11Y | y of that item plus the record's y, written once (`0x00279FA4`); read by no instruction. |
| `+0x61DC` | `i16` | layout11W | width of that item, written once (`0x00279FAF`); read by no instruction. |
| `+0x61DE` | `i16` | layout11H | height of that item, written once (`0x00279FBD`); read by no instruction. |
| `+0x61E0` | `i16` | memberType | the type (`+0x60` of the party status record, 0-5) of the member message 38 names, from `0x00272EE0` (`0x0027A91A`); -1 when the message has no second argument (`0x0027A928`) or `0x00254560`(3) answers non-zero (`0x0027A8F3`). Senders: `0x002778C0` at `0x0027826B` and the menu itself after building a panel (`0x0027A66B`). The panel `0x00276D30` picks its picture cell by it (`0x0027735B`): 0 to 5 pick a cell, 7 to 25 take a second arm (`0x002774A9`-`0x002774B1`), and 6 and every other value draw no picture. |
| `+0x61E2` | `i8` | markListKind | the target list kind whose tab to mark, from message 50 with `+0x61CC` bit `0x1000` (`0x0027A80A`), sent by `0x002778C0` at `0x00279AAD` with its list kind; the next tick passes it to `0x00276830` when the tab strip is opening or open (`0x0027A29B`). |
| `+0x61E3` | `i8` | tabStep | the last tab step: message 51 stores it (`0x0027A81C`), sent by `0x002778C0` with the L1 or R1 step from `0x0027B430` (`0x00277F24`) and with -1 (`0x00278EB8`, constant `0x00915BD0`); the tick that marks a tab nudges arrow 7 for a positive step and arrow 6 for a negative one (`0x0027A2AA`, `0x0027A2B5`, `0x0027A2C1`) and sets it to 0 (`0x0027A2D2`); building the strip sets it to 0 (`0x0027A184`). |
| `+0x61E4` | `u32` | tabMask | the target tabs the chosen action allows (bits `0x1`, `0x2`, `0x8`, `0x4` for tabs 0-3): message 52 stores it (`0x0027A9A2`), sent by `0x002778C0` (`0x0027849A`-`0x002784F8`) with 7 for any list but kind 11 and otherwise a mask from the row's target bits; read for the tab strip's requested mask (`0x0027A166`) and each new panel's `+0x3000` (`0x0027A509`). |
| `+0x61E8` | `u8[8]` | tail | cleared with the object; read and written by no other instruction; nothing fixes its width |

| `+0x61CC` bit | Meaning |
|---|---|
| `0x2` | which panel slot the next panel goes in: flipped after a panel (`0x0027A6E6`-`0x0027A6FE`) or the Dismiss confirmation (`0x0027A397`-`0x0027A3AE`) is built; read as the slot (`0x0027A2D9`, `0x0027A37B`, `0x0027A3FF`) |
| `0x4` | the target filter: message 33's second argument (`0x0027A79A`-`0x0027A7AA`); read for the tab strip (`0x0027A14D`, `0x0027A205`) and each panel's `+0x2FF0` bit `0x800` (`0x0027A52B`); message 47 answers it (`0x0027A775`) |
| `0x8` | set when a panel is built (`0x0027A638`), cleared by message 37 (`0x0027A756`); while it is clear message 32 goes out with 1 (`0x0027A60E`) |
| `0x10` | message 48's argument bit `0x1` (`0x0027A958`-`0x0027A966`); at a panel build cleared for list kinds 16-19 (`0x0027A4A6`), otherwise set when the count `0x0035D4E0` returns is above 1 and the kind is not 5-7 or 10-19 (`0x0027A4AF`-`0x0027A4E2`); at the end of a tick, unless `0x00254560(3)` answers non-zero (`0x0027A709`-`0x0027A710`), bit `0x2000` is set when this bit is set and the count `0x0035D4E0` returns is above 1, and cleared otherwise (`0x0027A716`-`0x0027A749`) |
| `0x20` | Dismiss asked: set by message 41 (`0x0027A8D1`); the tick builds the confirmation `0x0027AA70` when `0x00265680`, `0x00254550` and `0x00241A50(1)` allow it, and clears it (`0x0027A309`-`0x0027A3C9`) |
| `0x40` | set by the panel `0x00276D30` (`0x00276F92`), the confirmation (`0x0027AB3F`) and `0x0028F970` (`0x0028F9D4`); the tick clears it and sends message 53 to both panels (`0x0027A052`-`0x0027A0C0`) |
| `0x80` | set by the tick that finds bit `0x40` set, after it sends message 53 (`0x0027A060`-`0x0027A0F8`); while it is set and bit `0x40` clear, a tick that finds no panel and no tab strip releases the menu (`0x0027A1A0`-`0x0027A1F9`) |
| `0x100` | the router request's bit `0x400` when built (`0x002766E5`-`0x00276704`); copied to each panel's `+0x2FF0` bit `0x20000` (`0x0027A4E8`-`0x0027A503`) |
| `0x200` | message 46's argument (`0x0027A982`-`0x0027A994`); copied to each panel's `+0x2FF0` bit `0x40000` (`0x0027A443`-`0x0027A458`) |
| `0x400` | set when built (`0x00276722`); the first tick plays sound 4 (`0x00249C60`) and clears it (`0x0027A032`-`0x0027A048`) |
| `0x800` | tab strip wanted: set by message 42 (`0x0027A8DF`); the tick builds or refreshes the strip and clears it (`0x0027A0FF`-`0x0027A247`); also cleared at `0x0027A0EE`, `0x0027A7CA` (message 49, which closes the strip) and `0x0027A85B` |
| `0x1000` | tab mark pending: set by message 50 (`0x0027A7FB`); the tick marks the tab and clears it (`0x0027A251`-`0x0027A2C8`) |
| `0x2000` | message 48's argument bit `0x1` (`0x0027A936`-`0x0027A952`) and the tick (`0x0027A716`-`0x0027A749`); read by the panel `0x00276D30` (`0x002775E7`) |

### The title command consumer

The consumer of [The title asset and its consumer](#the-title-asset-and-its-consumer), `0x1D0` bytes, kept at
`0x02AEE4C8`.

`TitleCommandConsumer` (`0x1D0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header (The header above) |
| `+0xC0` | `u8` | startRow | the row the title command list starts on: the argument of fsttl_opencommand (`0x00511F90` -> `0x00394530`), carried as byte +8 of message 1 (`0x003939F7`) and stored at `0x00393A18`; read once, when the list is set up, to move the list there with `0x002D4650` (`0x00393BC8`). |
| `+0xC1` | `u8[3]` | padC1 | cleared with the object (`0x00246626`); read and written by no other instruction; nothing fixes its width |
| `+0xC4` | `u32` | flags | cleared on message 1 (`0x003939FD`). Bit `0x1`: the command list is set up (`0x00393C1C`), tested each tick (`0x00393A7A`). Bit `0x2`: the opening transition has finished, set on message 19 (`0x00393A6C`); fsttl_opencommandsync waits through `0x003944D0` until it is set (`0x003944E0`). Bit `0x4`: close asked, set by fsttl_closecommand through `0x00394350` (`0x0039435C`, `0x0039436A`) and cleared when fsttl_opencommand finds the consumer with `+0x7C` bit `0x20` clear (`0x003945BB`; with the bit set it opens it again, `0x003945A4`); with bits `0x1`, `0x2` and `0x4` the tick closes the consumer (`0x00393C32`-`0x00393C45`), and on destruction bit `0x4` makes `0x01EFAC12` = 6 (`0x00393DF1`). |
| `+0xC8` | `void*` | commandList | the title command list widget: 0 on message 1 (`0x00393A03`), then the widget of layout item 0 once `0x003946B0` has built the layout (`0x00393AC2`-`0x00393ACD`). Read to enable it (`0x00393BA0`, `0x002D45C0`), set its bytes `+0xFC` and `+0xFE` to `0xFF` (`0x00393BAC`, `0x00393BBA`), move it to the start row (`0x00393BCF`), store the consumer as its owner and `0x00393950` as its row painter (`0x00393BDB`, `0x00393BF7`), run its cursor each input turn (`0x00393C51`, `0x002D3900`), and set its `+0xFC` to 2 on an answer (`0x00393D7B`). |
| `+0xD0` | `char[256]` | text | a 256-byte text buffer: `0x002B4090`(`0x100`, self + `0xD0`, source) fills it (`0x00393B60`-`0x00393B74`) and its address goes to layout item 2's `+0x18` (`0x00393B83`) |

### The message record

Every message a procedure receives ([Widget messages](widget-messages.md)):

`WidgetMessage` (`0x18` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | id | the message id; the constructor sends 1 (`0x0024660A`) |
| `+0x04` | `u8[4]` | pad04 | padding between the 32-bit id and argument a: read by no instruction; the constructor's own record leaves it unwritten (`0x0024660A` writes `+0x00`, `0x00246620` `+0x08` to `+0x17`); nothing fixes its width. |
| `+0x08` | `u32[2]` | a | the first argument |
| `+0x10` | `u32[2]` | b | the second argument |

### The battle-menu pages' target-list block

Each of the two `0x1620`-byte pages inside the list widget (`+0xF0` and `+0x1710`, procedure `0x0027AD70`) keeps the target-list block that `0x0031EB20` fills at its `+0x4C0` ([Target selection](../Battle-Actions/target-selection.md)); the offsets below are from the start of the page.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x4C4` | `i32` | tutorialGroup | the tutorial group, the target-list block's +0x04: 0x0027E050 (0x0027E2F7-0x0027E305) and 0x0027D740 (0x0027D82F-0x0027D836) store the sign-extended word +0x153A; 0x0031EB20 passes it as the group to 0x0032A320 for command rows (0x0031ED00) and to 0x0032A230 for action rows (0x0031F1AA) |
| `+0x4D8` | `u32` | listFilter | +0x18 of the target-list block: 0x0027E050 stores it together with the list mode +0x4D4 as one qword (0x0027E118, on the page at this + 0xF0 + i x 0x1620 from 0x002793FA); 0x0031EB20 compares it with a candidate action row's +0x2C & 7 (0x0031EF8A) and, when it is not 0xFF, indexes the table at 0x0208CE70 with it (0x0031F907) |
| `+0x4EC` | `u8` | listSlot | +0x2C of the target-list block: 0x0031EB20 reads it and goes on only for a value up to 0x27 before it looks in the stats records at [0x02EBF190] (0x0031F7E9-0x0031F7F5) |
| `+0x4F4` | `u16` | listActionA | +0x34 of the target-list block: 0x0031EB20 passes it as the first argument of GambitConfig_ClassifyActionTargetPairCompatibility 0x00327A10 (0x0031FB26-0x0031FB30) |
| `+0x4F8` | `u16` | listActionB | +0x38 of the target-list block: 0x0031EB20 passes it as the second argument of 0x00327A10 (0x0031FA34-0x0031FA3F) |
| `+0x4FC` | `u32` | listValue3C | +0x3C of the target-list block: 0x0031EB20 copies it to its frame (0x0031F9AC-0x0031F9B6) |
| `+0x508` | `u32` | listFlags | +0x48 of the target-list block: 0x0031EB20 takes bit `0x1` of it as a flag for three of its codes (0x0031EB71, 0x0031ED58, 0x0031F8A7) |

### The battle-menu panel's sprites

Each `0x3010`-byte panel of the battle menu (procedure `0x00276D30`) keeps four `0x40`-byte sprites at `+0xC0`,
`+0x100`, `+0x140` and `+0x180`. Each is a copy of a node of a child widget's layout list `+0x60`, the
child being one that a node of the battle-menu manager's layout holds at `+0x18`; the manager is the
object the panel keeps at `+0x2FF8`.

Sprite 0 is node 1 of the child of the manager's node 2¹; sprites 1, 2 and 3
are nodes 2, 0 and 1 of the child of the manager's node 5² ([UI typed lists](../Game-Files-And-Data-Tables/ui-typed-lists.md)). They
are drawn with `0x0029F5D0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002770E0`-`0x00277122` |
| ² | `0x00277196`-`0x00277251` |

</details>

`BattleMenuPanelSprite` (`0x40` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | item | the sprite node's pointer to its item in the layout file (written for every node by the list decoder at `0x002433EB`), copied with the template; the drawer `0x0029F5D0` does not read it |
| `+0x08` | `u16` | word08 | the node's flags, from the list decoder (`0x002433EE`-`0x00243428`): bit `0x1` shown, bits `0x3C` the node type; copied with the template; the panel's draws do not test it |
| `+0x0A` | `i16` | int0A | the frame: the drawer takes the source x, y, width and height from the sub-image record `+0x20` + frame x 8 (`0x0029F5DA`-`0x0029F622`); the node constructor `0x0029F4C0` sets it (`0x0029F520`) |
| `+0x0C` | `i16` | word0C | the x the sprite is drawn at, plus the drawer's x argument (`0x0029F63B`-`0x0029F64B`); the panel moves it with the panel (`0x002772DF`, `0x0027729D`, `0x002772B3`, `0x002772C9`) and sets sprite 1's (`0x00277421`, `0x0027754B`) |
| `+0x0E` | `i16` | word0E | the y the sprite is drawn at, plus the drawer's y argument (`0x0029F650`-`0x0029F663`); moved with the panel (`0x002772EA`, `0x002772A8`, `0x002772BE`, `0x002772D4`) and set for sprite 1 (`0x00277449`, `0x00277574`) |
| `+0x10` | `u16` | word10 | the width the sprite is drawn at (`0x0029F668`); the panel sets sprite 1's from a sub-image record's width (`0x00277457`-`0x00277461`, `0x0027758A`) |
| `+0x12` | `u16` | word12 | the height the sprite is drawn at (`0x0029F671`); the panel sets sprite 1's from that record's height (`0x00277468`-`0x0027747A`, `0x0027759E`) |
| `+0x14` | `u8[4]` | unobservedSpan14 | copied with the template; the list decoder's shared fields end at `+0x13` (`0x0024342F`) and nothing reads these bytes; nothing fixes their width |
| `+0x18` | `void*` | ptr18 | the atlas (`0x0029F4DF`): the drawer hands it to the emitter `0x002D8D10` and takes the palette table from its header `+0x20` (`0x0029F68A`-`0x0029F6C4`) |
| `+0x20` | `void*` | ptr20 | the atlas's sub-image records (`0x0029F518`), indexed by the frame `+0x0A` (`0x0029F5E2`-`0x0029F61F`) |
| `+0x28` | `u8[8]` | qword0028 | the first two of the four vertex colours `+0x28`-`+0x37` (`0x0029F543`-`0x0029F54C`), which the drawer passes to `0x002D8D10` by address (`0x0029F67A`) |
| `+0x30` | `u8[9]` | copied30 | `+0x30`-`+0x37` the third and fourth vertex colours (`0x0029F552`-`0x0029F558`), passed with the first two (`0x0029F67A`); `+0x38` is 0 from the node constructor (`0x0029F53F`) and read by nothing |
| `+0x39` | `u8` | byte39 | the palette selector (`0x0029F53C`): its high nibble indexes the atlas's palette byte table and its low nibble is added; the sum is the draw's palette `+0x5C` (`0x0029F65E`-`0x0029F6BC`) |
| `+0x3A` | `u8[6]` | unobservedSpan3A | `+0x3A` the first colour's fourth byte and `+0x3B` `0x80` from the node constructor (`0x0029F55B`-`0x0029F562`), `+0x3C`-`+0x3F` nothing; copied with the template; `+0x3A` is read from the first node by `0x0029F6E0`, which writes a number into a run of sprite nodes, when its mask has bit `0x10` or 8 (`0x0029F747`, `0x0029F768`); `+0x3B`-`+0x3F` are read by no function and nothing fixes their width |

### The battle-menu panel's fields

These fields sit in each `0x3010`-byte panel; the offsets are from the start of the panel.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x01C0` | `void*` | qword01C0 | the first 8 bytes of the panel's copy of a text node, +0x1C0-+0x1EF: node 0 of the child widget that node 2 of the layout +0x60 of the manager at +0x2FF8 holds, copied whole when the panel takes message 39 (0x0027713A-0x00277153). These 8 bytes are the node's pointer to its layout item (0x002433EB); the panel draws the copy with the text drawer 0x0029FBD0 unless +0x2FF0 bit `0x400` is set (0x002777DF-0x002777F5), and the drawer does not read them |
| `+0x01F0` | `u8[12]` | field01F0 | the first 12 bytes of a second text-node copy, +0x1F0-+0x21F: node 1 of the layout +0x60 of the manager at +0x2FF8, copied when the panel takes message 39 (0x0027716C-0x00277185): the item pointer and the node flags +0x1F8; no instruction of the menu code (0x00270000-0x002A0000) reads them |
| `+0x0200` | `u8[16]` | vector0200 | +0x200-+0x20F of the second text-node copy: width +0x200, height +0x202 and, at +0x208, the string, which the list widget 0x002778C0 sets for a panel with +0x2FF0 bit `0x400` (the list kinds 16 to 19) to PARTY, FOES, RESERVE or ALLIES (texts 0x4A49-0x4A4C of menu_expansion.bin; 0x0027930C-0x0027939B), reaching the panel through its +0xD0 (0x002778EF) |
| `+0x0210` | `u8[16]` | vector0210 | +0x210-+0x21F of the second text-node copy: +0x210 the node's encoded picture address, which the text drawer resolves with 0x0020E600 (0x0029FDE2-0x0029FDF8) and 0x002778C0 sets to 0x0020E620(0) with each of those strings (0x0027933A, 0x0027935E, 0x0027937F, 0x002793A0); +0x214 the colour, +0x218 the scale and +0x21C the mode bytes, copied from the layout (0x00277181-0x00277185) |
| `+0x2FE8` | `void*` | qword2FE8 | the cursor block that keeps the stack of opened lists, the battle menu's +0x61B0 copied when the panel is built (0x0027A58D-0x0027A594); the list widget 0x002778C0 reads it through its +0xD0 (0x0027819E, 0x002781EE, 0x00278522, 0x0027881F, 0x002794F7, 0x0027981E, 0x002798D7), and 0x0027D330, called with the panel at 0x00278A2F, stores the cursor positions through it (0x0027D391-0x0027D3DD) |
| `+0x2FF6` | `u16` | word2FF6 | the tutorial command group, the battle menu's +0x61C2 copied when the panel is built (0x0027A432-0x0027A43C); 0x002778C0 puts it in the word +0x153A of its list request (0x00279296-0x0027929E) |
| `+0x3000` | `u32` | dword3000 | the target tabs the chosen action allows, the battle menu's +0x61E4 copied when the panel is built (0x0027A509-0x0027A50F); 0x002778C0 puts its low word in its list request +0x153E (0x00279287-0x0027928F) and passes it as the fourth argument of 0x0027C730 (0x00279B01-0x00279B12) |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

Both blocks are 0 in the file. `0x00247AE0` zeroes the focus stack, its focus cell and its count together (`0x110`
bytes from `0x0208EAC0`, `0x00247CED`) and makes the matrix `0x0208ECD0` the identity¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00203170`, `0x00247CCD` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x0208EBB8` | `void*` | 0 | the last of the 32 focus-stack slots at `0x0208EAC0`. A push onto a full stack moves slots 1-31 down one, stores 0 here and then puts the new widget here (`0x00244650`-`0x002446CA`) | `0x00244640`, 0 (`0x002446BB`) and the widget (`0x002446CA`); `0x00244700`, as it closes the stack up (`0x00244767`, `0x0024477A`, `0x002447D7`, `0x002447EA`); `0x002448D0` (`0x002448FE`); `0x00247AE0` (`0x00247CED`) | `0x00244640`, as the source of the move (`0x002446AB`); `0x00244700` (`0x00244740`, `0x00244760`, `0x002447B0`, `0x002447B5`, `0x002447D0`); `0x002448D0` (`0x00244919`) |
| `0x0208EC40` | `f32[2]` | 0 | x and y of the translation row `+0x30` of the menu view matrix `0x0208EC10`. `0x00247AE0` makes the matrix the identity (`0x00203170`), stores 0 here and 4096.0 in z, and multiplies it by the projection `0x0208EBD0` in place (`0x00202D70`, `0x00247BBF`); the product's row replaces both | `0x00247AE0`, 0 (`0x00247B9C`); the product, through `0x00217150` (`0x002175FB`, 16 bytes) | the multiply `0x00217150` (`0x002173A8`, `0x002173AE`); the finished matrix through its address: `0x00245510` (`0x00245554`), `0x00245E60`, which copies it (`0x002460D3`, `0x00202C70`), and `0x002465D0`, which hands it to its callers `0x00559563`, `0x00561C03` and `0x0057A25B` while `[0x01E0280C]` is 0 (`0x002465E0`) |
| `0x0208EC48` | `f32` | 0 | z of that row, 4096.0 before the multiply | `0x00247AE0`, 4096.0 (`0x00247BAE`); the product, through `0x00217150` (`0x002175FB`) | `0x00217150` (`0x002173CB`); the finished matrix as above |
| `0x0208EC80` | `f32[2]` | 0 | x and y of the translation row of the second menu view matrix `0x0208EC50`, built the same way with a projection on the stack (`0x00247C32`-`0x00247C6E`) and then scaled by `0x0039ADE0` with (0.82, 0.82, 1.0, 1.0) from `0x00915290` (`0x00247C8B`) | `0x00247AE0`, 0 (`0x00247C4A`); the product, through `0x00217150` (`0x002175FB`); `0x0039ADE0` (`0x0039AE9B`, `0x0039AEAA`) | `0x00217150` (`0x002173A8`, `0x002173AE`); `0x0039ADE0` (`0x0039AE96`, `0x0039AEA5`); `0x002465D0`, which hands the matrix to its three callers while `[0x01E0280C]` is not 0 (`0x002465D7`) |
| `0x0208EC88` | `f32` | 0 | z of that row, 4096.0 before the multiply | `0x00247AE0`, 4096.0 (`0x00247C5D`); the product, through `0x00217150` (`0x002175FB`); `0x0039ADE0` (`0x0039AEB9`) | `0x00217150` (`0x002173CB`); `0x0039ADE0` (`0x0039AEB4`); `0x002465D0` as above |
| `0x0208ED00` | `f32` | 0 | x of the centre of the widget being drawn: its box x plus half its width. `0x00245E60` puts it in the translation row of the matrix `0x0208ECD0` and multiplies the matrix it was handed by that matrix (`0x00202D70`, `0x002460B4`), after a matrix that moves the box back by half its size (`0x00245FC6`-`0x00245FE3`) | `0x00245E60` (`0x002460A4`); `0x00247AE0` (`0x00247CCD`) | `0x00202D70`, through the matrix address `0x00245E60` passes (`0x00246078`, `0x002460B4`) |
| `0x0208ED04` | `f32` | 0 | y of that centre: the box y plus half its height | `0x00245E60` (`0x002460AC`); `0x00247AE0` (`0x00247CCD`) | `0x00202D70`, as above |

No other instruction reaches these cells. The focus stack's base `0x0208EAC0` is taken by `0x00244640`, `0x00244700`,
`0x002448D0` and `0x00247AE0` only, the matrix `0x0208ECD0` by `0x00245E60` and `0x00247AE0` only, the matrices `0x0208EC10` and
`0x0208EC50` by the functions in their rows.

The new-game widget `0x00394130` ([loading a save](../Saving-Loading-And-Settings/loading-a-save.md)) keeps itself in
`0x02AEE4D0`. The result callback of verb `0x705D`, `fsttl_newgamestart`, reaches it through `0x00394640` (a
jump at `0x00512130`), which builds the `0xF0`-byte widget with `0x00244F50(0xF0, 0x00394130, 0)` only while `0x02AEE4D0`
is 0, so a second call cannot make a second widget. On message `0x12` the widget closes the title asset kept at
`0x02AEE4C0`, when there is one¹, clears `0x02AEE4D0`² and passes the message on to `0x005C5230`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244F00` |
| ² | `0x00394155`-`0x00394168` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02AEE4D0` | `void*` | 0 (zero-filled tail of `.data`) | the new-game widget while it lives | `0x00394130`: itself on message 1 (`0x003942B2`), 0 on message `0x12` (`0x00394168`) | `0x00394640` (`0x00394640`), from the End handler of verb `0x705D` (`0x00512130`) |

</details>

## Modding notes

- A new widget needs a procedure that answers message 1 and returns 0 for the rest; `0x005C5230` is the shared default.
- Widgets of `0x120` bytes or less come from a 112-slot pool; more than 112 at once fall back to the heap.
- Animation lengths are milliseconds in the descriptor at `+0x48`; the run converts them to frames at 60 per second.

## Related

- [Widget messages](widget-messages.md) - every message id.
- [Menus](menus.md) - the router that opens screens.
- [Dialogs](dialogs.md) - the list and confirmation widgets.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 14 calls with 6 other topics</summary>

**Enemy AI and gambits** (explained on [gambit screen](gambit-screen.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0031EB20`](battle-menu.md) Battle menu: build command entry list (on battle menu) | calls | [`0x00327A10`](widgets.md) Gambit config: classify action target pair compatibility |

**Battle actions** (explained on [call signatures](../Engine-Core/call-signatures.md), [quickenings and summons](../Battle-Actions/quickenings-and-summons.md), [command availability](../Battle-Actions/command-availability.md), [action definition row](../Battle-Actions/action-definition-row.md), [force fight mode](../Engine-Core/force-fight-mode.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002778C0`](widgets.md) | calls | [`0x00311B20`](battle-menu.md) Battle unit: issue command by focus handles with optional party fanout (on battle menu)<br>[`0x00311CD0`](../Engine-Core/call-signatures.md) (on call signatures) |
| [`0x0027AA70`](widgets.md) | calls | [`0x00311CD0`](../Engine-Core/call-signatures.md) (on call signatures) |
| [`0x002D5EB0`](../Battle-Actions/concurrence-list.md) (on concurrence list) | calls | [`0x00309C00`](../Battle-Actions/quickenings-and-summons.md) (on quickenings and summons)<br>[`0x00309C40`](../Battle-Actions/quickenings-and-summons.md) (on quickenings and summons)<br>[`0x0030DB70`](menu-screens.md) (on menu screens) |
| [`0x0031EB20`](battle-menu.md) Battle menu: build command entry list (on battle menu) | calls | [`0x002F95D0`](../Status-Effects-And-KO/battle-buffs.md) Battle action: compute modified resource cost amount (on battle buffs)<br>[`0x002F9820`](../Rewards-EXP-Gil-And-Loot/gil.md) Battle unit: uses gil action cost channel (on gil)<br>[`0x002FFCF0`](../Engine-Core/force-fight-mode.md) Battle action: check action availability reason (on force fight mode)<br>[`0x00306480`](../Battle-Actions/command-availability.md) (on command availability)<br>[`0x00317BC0`](battle-menu.md) (on battle menu) |

**Status effects and KO** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265680`](../Story-Events-And-Hunts/script-censuses.md) (on script censuses) | is called by | [`0x00310DB0`](../Battle-Actions/action-results.md) Battle unit: run periodic combat maintenance (on action results) |

**Story, events and hunts** (explained on [identifier spaces](../Engine-Core/identifier-spaces.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00254560`](widgets.md) | calls | [`0x0032A8A0`](../World-Areas-And-Travel/zone-asset-list.md) Persistent flag: query primary or authored threshold gate (on zone asset list) |

</details>

---

[← Menus](menus.md) | [Widget messages →](widget-messages.md)
