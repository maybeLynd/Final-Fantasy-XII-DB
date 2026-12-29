[Home](../../README.md) / [Graphics](README.md) / Lens flares

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Lens flares: the eight flare slots, the occlusion queries that measure them and the scene dimming they drive | system | Graphics | Screen effects and movies | How a lens-flare effect element (type 0xA1, VLENSFLARE) takes one of eight flare slots, how the field frame fades each slot by its distance from the screen centre, how a GPU occlusion query measures how much of a small square at the light is visible, and how that visibility scales the flare's parts, dims the scene colour and lights the characters. | 0x02ADBB40, 0x02ADBB30, 0x02ADBB34, 0x00376350, 0x00376990, 0x00376470, 0x00376AC0, 0x00376D80, 0x00376A80, 0x00377010, 0x00377100, 0x00377130, 0x00377160, 0x003770D0, 0x00377090, 0x003769F0, 0x00376A20, 0x00376A50, 0x01F811F0, 0x001B29F0, 0x001B2630, 0x001B2680, 0x001849E0, 0x001B26F0, 0x001B2A30, 0x001B27E0, 0x00184AA0, 0x00184A70, 0x001B26D0, 0x001F3A00, 0x0017ED50, 0x0017E7E0, 0x00461090, 0x00461270, 0x00461250 |

## What the player sees

A bright light in a scene, such as the sun, can carry a flare: glow and ghost shapes that brighten as
the light nears the centre of the screen. When a wall, a character or the edge of the screen hides the
light, the flare fades out over a few frames instead of popping, and a flare that is set to dazzle also
darkens the rest of the picture and lights the characters from the light's direction while it shows.

A flare is one piece of an effect, of the lens-flare type. When it appears it takes one of eight flare slots and can
add a light that every character takes. Each frame the game asks the graphics card how much of a small square at the
light is visible; that amount sets the flare's brightness, how far the rest of the picture dims and the strength of
that light.

## How it works

### The flare slots

The game keeps eight flare slots of `0x90` bytes at `0x02ADBB40`. `0x00376350(rect, depth, with light)`
takes the first slot whose handle `+0x00` is 0: it raises the slot count `0x02ADBB30` and the serial
`0x02ADBB34` (wrapping from `0xFFFFFF` to 1), makes the handle `serial << 8 | slot`, stores the depth (0 from its
only caller, `0x004610EE`) at `+0x04`, zeroes the fades and the light handle, sets bit `0x4` and clears bit `0x8` of
the flags `+0x54`, and
copies the 16-byte rectangle to `+0x70`. With the third argument set it also creates a light¹ and keeps its handle at `+0x50`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AB960` |

</details>

It also zeroes the visibility `+0x08`¹. The four kept copies `+0x0C`, `+0x14`, `+0x1C` and `+0x24`
are left as they were². The slot count is a byte³. `0x00376350` returns the
handle⁴, or 0 with nothing changed when all eight slots are taken⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003763D2` |
| ² | `0x003763CB`-`0x003763F2` |
| ³ | `0x00376391` |
| ⁴ | `0x00376450` |
| ⁵ | `0x0037638A` |

</details>

The light request is type 1, priority 0, subtype 2, scope 1, sub-kind 9 and class 16 (`+7` = `0x40`):
a directional light that every character takes and that is re-aimed from the camera
([how a character is lit](character-lighting-and-shadows.md)). Its byte `+6` is 1, and the rest of the
`0x50`-byte request is zero (`memset` at `0x00376406`, `0x0037640B`-`0x0037643F`).

`0x00376990(handle)` frees a slot whose handle still matches: it lowers `0x02ADBB30`, clears the handle and
releases the light¹ when `+0x50` is non-zero, then zeroes `+0x50`²; a handle
of 0 returns at once³. `0x00376A80` empties all eight slots and both counters: it stores 0 in the byte
`0x02ADBB30`, the serial `0x02ADBB34` and the eight handles and nothing else, so it releases no light and leaves each
`+0x50` as it was⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003ABCA0` |
| ² | `0x003769B2`-`0x003769CA` |
| ³ | `0x00376992` |
| ⁴ | `0x00376A82`-`0x00376AB9` |

</details>

Every accessor checks that `slot[handle & 0xFF]` still holds the handle and does nothing, or returns 0, otherwise
(each of the nine also refuses a handle of 0, `0x00377026`, `0x003770A6`, `0x003770E2`, `0x00377112`, `0x00377142`, `0x00377172`,
`0x00376A01`, `0x00376A31`, `0x00376A61`):

| Function | Does |
|---|---|
| `0x00377010(handle, settings)` | copies flag bits `0x1` and `0x2`, the three fade radii `+0x34` to `+0x3C`, the dimming strength `+0x40` and the light colour `+0x44` to `+0x4C`: flag bit `0x1` from bit `0x1` of the settings word `+0x00`, flag bit `0x2` from bit `0x1` of the word `+0x04`, the radii from `+0x08` to `+0x10`, the strength from `+0x14` and the colour from `+0x18` to `+0x20` (`0x0037702F`-`0x00377082`) |
| `0x00377100(handle, rect)` | the test square in GS pixels, `+0x70` |
| `0x00377130(handle, rect)` | the same square as floats, `+0x80` |
| `0x003770D0(handle, depth)` | the 24-bit depth `+0x04` |
| `0x00377160(handle, vector)` | the light direction `+0x60` |
| `0x00377090(handle, on)` | flag bit `0x4` |
| `0x003769F0(handle)` | the visibility `+0x08` |
| `0x00376A50(handle)`, `0x00376A20(handle)` | the fades `+0x28` and `+0x2C` |

### The flare element

Effect element type `0xA1`, named `TsElementType_VLENSFLARE` by `0x002FBA60`, owns a slot when its definition's byte `+0x1B4` has bit `0x4` set. Its birth
`0x00461090` takes a slot (`0x00376350`, with the light when bit `0x20` of the definition word `+0x1CE` is
set) and keeps the handle at element `+0x294`. With bit `0x20` it also calls `0x001827B0(1)`, which sets byte
`+0xED` of the render-parameter block¹. It then fills the settings from the definition
with `0x00377010`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018D640` |

</details>

- flag bit `0x1` from bit `0x20` of `+0x1CE` and flag bit `0x2` from bit `0x10`;
- radii from `+0x1F0`, `+0x1F4` and `+0x1F8`;
- the dimming strength from `+0x1DC` and the light colour from `+0x1E0` to `+0x1E8`.

Then it projects the element's position `+0x230` through `0x02AEECB0`¹ and
stores the test square, the GS screen position `x / 16 − 0x700` and `y / 16 − 0x720` plus and minus
the half size `+0x1B6`², and the depth³. The release `0x00461250` frees the slot.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0039B550`, `0x00399600` |
| ² | `0x00377100` |
| ³ | `0x003770D0` |

</details>

The birth reads the definition at element `+0x20`¹ and hands `0x00376350` the square {0, 8, 8, 0}². It stores the square and the depth without testing what `0x00399600` returns³; the depth is the projected dword after the two screen words, masked to 24 bits⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004610C5` |
| ² | `0x004610D6`-`0x004610E6` |
| ³ | `0x00461191` |
| ⁴ | `0x00461208` |

</details>

`0x00461090(element)` returns 0 when `0x002F2D60` fails¹. Without bit `0x4` of `+0x1B4` it takes no slot and
leaves `+0x294` as it was². On both paths it then runs `0x00462160(element)`, which works out the position
`+0x230`³, so the projection before it reads the value `+0x230` held before the birth; it stores
`0x0044B960()` at element `+0x290` and returns 1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004610B7` |
| ² | `0x004610D0` |
| ³ | `0x00462236` |
| ⁴ | `0x00461213`-`0x0046122E` |

</details>

`0x0044B960` steps the state `0x01EF93E8` five times, stores it and returns its 32 bits through `0x022D92F0`¹. While the dword `0x022D9138` is 0 it leaves the state alone and returns the bits of 1.0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0044B96D`-`0x0044BA16` |
| ² | `0x0044B960`-`0x0044B967`, `0x0044BA1D`-`0x0044BA2D` |

</details>

Each draw `0x00461270` repeats the projection, stores the square again in both forms¹ and the depth, and for a bit `0x20` flare sets the light direction from `0x02AEEAD0` with w 1.0² and clears flag bit `0x4`. When the projection fails, a bit `0x20` flare sets flag bit `0x4` instead.
A bit `0x20` flare also passes its screen position, `(x − 1792) / 512` and `(y − 1824) / 448`, to
`0x00182830`, which stores it at render-parameter block `+0x36C` and `+0x370`³;
`0x0018EEE0` copies the pair into the post-process command at `+0x44` and `+0x48`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00377130`, `0x00377100` |
| ² | `0x00377160` |
| ³ | `0x00194470` |
| ⁴ | `0x0018F3F5` |

</details>

### How the parts use the slot

`0x00461270` takes the slot's visibility¹ as the element's intensity `0x02AEA3D8` (1.0 for an
element without a slot), scaled by the alpha byte of the element's colour over 128 unless that byte is
`0x80`, and reads the two fades². The parts it draws come from the model at definition `+0x208`: the count
`+0x1B2` of parts at the light, then up to `+0x1B3` further parts, each with an offset from the table
at `+0x170`. With bit `0x8` of `+0x1B4` each part also carries the angle of the light about the screen
centre, `atan2(y − 2048, x − 2048)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003769F0` |
| ² | `0x00376A50`, `0x00376A20` |

</details>

With bit `0x10` of `+0x1CE` set each part gets a scale from the fades, chosen by the part's bits in
`+0x1CE` (the parts at the light) or in `+0x1CC` and `+0x1CA` (the others):

- `fade A × +0x1D0 + 1` when its first bit is clear;
- `fade A × +0x1D4` when its second bit is clear;
- `fade B × +0x1D8` otherwise.

Without bit `0x10` every part has scale 1.

### The flare packet

The draw hands its parts to the lens-flare microprogram `0x004C0EA0` in a boot template, as the draws in
[effect element types](effect-element-types.md) do. `0x004C2040`, which `0x0037E0F0` calls at start-up¹,
builds the `0xC20`-byte template `0x02AEA3A0`. Its VIF codes unpack `0xBC` cells to VU cells 0 to `0xBB` (`+0x1C` =
`0x6CBC0000`, `0x004C206D`), so the word at `0x02AEA3C0 + 16 × cell + 4 × lane` lands in that cell and lane. Each draw
writes its values into the template and passes `0x02AEA3B8`, `0xC08` bytes, with the program to `0x003A34D0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037E0FB` |
| ² | `0x004620CF`-`0x004620FC` |

</details>

| Cell | What the draw or the builder puts there |
|---|---|
| 0 | x and y: the light's GS screen position; z and w: the vector track at definition `+0x110` at the element's frame |
| 1 | z: the intensity `0x02AEA3D8` |
| 2 | x: the number of further parts; y: the number of parts at the light; w: `0x8000` (`0x004C20A5`) |
| 3 to `0x32` | the further parts, three cells each, from `0x02AEA3F0` |
| `0x33` on | the parts at the light, three cells each, from `0x02AEA6F0` |
| `0x39` to `0xB8` | four cells for each of the flare model's first 32 rows (`0x00461720`-`0x00461A88`) |
| `0xB9` | a GIF tag for one `A+D` register (`0x004C20AC`, `0x004C20B7`, `0x004C20C1`) |
| `0xBA` | the `TEX0_1` value: x and y its two words, z the register number 6 (`0x004C20CB`) |
| `0xBB` | the GIF tag of the parts (`0x004C20D5`-`0x004C20F3`), whose count the program fills in |

At boot `0x004C2040` also puts 2000.0 in cell 0 x and y, 2048.0 in its z and w, 4090.0 in cell 1 x and y and 1.0 in cell
1 z¹. After the cells it writes a `DIRECT` of 2 at `+0xBEC` with the tag words `0x8001` and
`0x10000000`, the qword `0xE`, and the pair 0 and 8 at `+0xC00` and `+0xC08`, then `0x15000000` at `+0xC10` and
`0x13000000` at `+0xC14` with zeros after it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004C2074`-`0x004C209E` |
| ² | `0x004C20FD`-`0x004C2148` |

</details>

The program starts its first pass with the count in cell 2 lane y¹ and its second with lane x². For the second pass it subtracts cell 0's z and w from its x and y³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004C1006` |
| ² | `0x004C17A0` |
| ³ | `0x004C176E`-`0x004C177F` |

</details>

The draw skips the hand-over when a part's row and count reach 32 (`0x00461B3A`, `0x00461C84`, both to `0x00462101`).

### The per-frame pass

The field frame runs `0x00376470` between its two draws ([the frame](../PhyreEngine/the-frame.md)).
It reads back last frame's query results¹, resets the light scale², clears the
query list³, and for each slot with a handle and flag bit `0x8` clear:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184AA0` |
| ² | `0x003AC870` |
| ³ | `0x00184A70` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | When flag bit `0x2` or `0x1` is set it measures `d`, the distance of the test square's centre from the centre of the 512 by 448 GS screen. | `0x022D8EAC`, `0x022D8EB4` |
| 2 | For each fade it computes `t = 1 − d / radius`, passes a positive `t` through the easing curve `0x0046FAE0(t, 1, 2)` (0 otherwise), takes `min(1.5 × value, 1)` as the target and moves the fade 40% of the way to it. Flag bit `0x2` runs fade A (`+0x10`, radius `+0x34`, copied to `+0x28`) and fade B (`+0x18`, radius `+0x38`, copied to `+0x2C`); flag bit `0x1` runs fade C (`+0x20`, radius `+0x3C`, copied to `+0x30`). |   |
| 3 | The visibility target is 0 when the test square leaves the GS screen: `y0` beyond the height, `y1` below 1, `x0` beyond the width or `x1` below 1. Otherwise it is the query result whose handle matches the slot's, or the result at the slot's own position when no handle does. The visibility `+0x08` moves 40% of the way to the target. | `0x003766BB`-`0x003766D1` |
| 4 | Flag bit `0x1` runs the dimming `0x00376AC0` (below). |   |
| 5 | The four corners of the float square, at the slot's depth, are transformed by the matrix `0x02AEEB20` and then by the render manager's matrix `+0x6C8` (`0x0017ED50`, which applies it with the row transform `0x0017E7E0` and keeps the product at `0x01F7F550`), each divided by its w. The first and last corners, the depth and the current visibility go into the query list. | `0x001849E0` |

A slot without a handle still adds an empty entry. The pass ends with `0x00182530`, which does nothing when `0x0018CA40`
returns no command list and otherwise jumps to `0x0018C040` with that list¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00182534`-`0x0018254A` |

</details>

`0x0018C040` allocates a `0x18`-byte `ZBufferObj`, built by `0x001F1F30`, and adds it at the list's end and, with
`0x0018AFF0`, at the end of the ordered list that `0x0018B4E0()` answers¹. The two screen-capture
states run `0x00376D80` instead, which sets flag bit `0x8` on every live slot, freezing its fades, and copies `+0x08`,
`+0x10`, `+0x18` and `+0x20` into the word after each.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018C057`-`0x0018C0CB` |

</details>

### Ending the freeze

`0x00376BE0` undoes the freeze when play returns to the field. The full menu frame `0x0022B8C0` runs it after
`CLOSE FULLMENU`¹, and the capture-backed frame `0x0022BC20` after it goes back to state 2². For each slot with a handle³ it:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022BBDE` |
| ² | `0x0022BDCC` |
| ³ | `0x00376C30` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | clears flag bit `0x8`; | `0x00376C3D` |
| 2 | copies the four kept words back: `+0x0C` to `+0x08`, `+0x14` to `+0x10`, `+0x1C` to `+0x18` and `+0x24` to `+0x20`; | `0x00376C3A`-`0x00376C57` |
| 3 | when flag bit `0x1` is set, dims the scene colour and the light scale and rewrites the flare light's request as `0x00376AC0` does. | `0x00376C40`<br>`0x00376C62`-`0x00376D43` |

### Dimming and the flare light

`0x00376AC0(slot)` computes `f = 1 − strength +0x40 × fade C +0x30 × visibility +0x08`. It multiplies the
scene colour `0x020926C0` to `0x020926C8` by `f` and the light scale `0x02B3F51C` by `f` (`0x003AC900`, which
also sets `0x02B3F503`).

When the slot has a light, it writes into the light's request¹: the direction `+0x60` to `+0x68` at request `+0x20`, the words `0x01F004E0` and `0x01F084E0` at `+0x40` and
`+0x44`, and with `s = min(1.5 × visibility, 1) × fade C` the colour `s × +0x44`, `s × +0x48`,
`s × +0x4C` with alpha 1.0. When `s` is 0.0001 or less it sets the skip bit `0x2` of request byte `+7`
instead, and clears it otherwise.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003ABD00` |

</details>

`0x00376AC0` calls `0x003ABD00` only when `+0x50` is non-zero¹ and writes through its
result without a test². `0x003ABD00` returns 0 when entry `handle & 0xFF` holds another handle³, and no route reaches the call that way. The one caller of `0x00376AC0` is the per-frame
pass⁴, on a slot with a handle⁵; `0x00376BE0` makes the same unchecked writes after its
own `+0x50` test⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00376B30`-`0x00376B35` |
| ² | `0x00376B43` |
| ³ | `0x003ABD0E`-`0x003ABD17` |
| ⁴ | `0x0037672B` |
| ⁵ | `0x00376544` |
| ⁶ | `0x00376CBB`-`0x00376CD1` |

</details>

A slot's `+0x50` is written by `0x00376350`, which zeroes it¹ and, only with its third argument set², stores what `0x003AB960` returns, 0 when the pool is full³, and by `0x00376990`, which releases
that light when `+0x50` is not 0⁴ and zeroes `+0x50`⁵ in the call that frees the
slot.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003763EA` |
| ² | `0x003763F6` |
| ³ | `0x0037644D` |
| ⁴ | `0x003769C1`-`0x003769C5` |
| ⁵ | `0x003769CA` |

</details>

`0x00376350` returns the slot's handle¹, so the light's handle is kept nowhere else. `0x00376A80` clears the
slot handles, the slot count and the serial and leaves each `+0x50` as it was², and the pass
and `0x00376BE0` skip a slot without one.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00376450` |
| ² | `0x00376A82`-`0x00376AB9` |

</details>

A light entry's handle `+0x00` changes in three places. `0x003AB960` fills only an entry whose handle is 0¹; `0x003ABCA0(handle)` zeroes only the listed entry whose handle equals its argument²; the pool clear `0x003ABB60` zeroes all 128³ and files one⁴. The clear runs
only through the tail jump of the set-up `0x003AC890`⁵, which only `0x00259180` calls⁶, at
start-up⁷; `0x00259180` then empties the flare slots⁸.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AB970` |
| ² | `0x003ABCB0`, `0x003ABCCC` |
| ³ | `0x003ABB83` |
| ⁴ | `0x003ABC1E` |
| ⁵ | `0x003AC8E6` |
| ⁶ | `0x00259196` |
| ⁷ | `0x0022A406` |
| ⁸ | `0x00376A80`, `0x002591A0` |

</details>

Another owner's handle, live or already released, names the flare's entry with a different counter value:
each new handle takes the next value of the 24-bit counter `0x02B3F504`¹, so a value
comes back only after `0xFFFFFF` creations. The pool block `[0x02B3F528]` is stored once, while it is null². So `0x003ABD00` matches for every slot that `0x00376AC0` and `0x00376BE0` reach.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AB994`-`0x003AB9A5` |
| ² | `0x003AC894`, `0x003AC8B4` |

</details>

### The occlusion query manager

`0x001B29F0` builds the query manager `[0x01F811F0]`, `0x240` bytes, only while `[0x01F811F0]` is 0¹, and
stores what `0x00210EC0` returns there, a null block included². `0x001B2630` sets up the lock at `+0x218`³, zeroes the count `+0x00`, the two lists `+0x04` to `+0x1C3` (one `memset` of `0x1C0`
bytes, `0x001B2655`) and the pointer `+0x1C8`, and returns the manager⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B29FD` |
| ² | `0x001B2A24` |
| ³ | `0x005CC8A0`, `0x005CD0A0` |
| ⁴ | `0x001B263D`-`0x001B2676` |

</details>

`0x001B2630` leaves the query pointers `+0x1D0` and the pending bytes `+0x210` as the allocation returned them.
`0x001B2A30` zeroes the pending bytes and creates the queries on its first run, while `+0x1C8` is 0¹. `0x001B31D0` returns the manager.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B2BB4`-`0x001B2BCF` |

</details>

`0x001B2680` appends one entry, seven words, to the list
at `+0x04` and raises the count `+0x00`, without testing the count against 8¹;
`0x001B26D0` clears the list: it zeroes the count and, through `memset`, the `0xE0` bytes from `+0x04`, eight
`0x1C`-byte entries².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B2680`-`0x001B26CD` |
| ² | `0x001B26D0`-`0x001B26E2` |

</details>

`0x001849E0` hands its seven values to `0x001B2680` and adds nothing while `0x001B31D0()`
returns 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184A07`-`0x00184A0A` |

</details>

`ZBufferObj`, the render command with vtable `0x00903290`, runs `0x001F3A00` as its execute slot: after
its scene-begin calls it runs `0x001B26F0`, which, when any of the eight entries has a handle, queues
`0x001B2A30` on the render context¹ with a copy of the `0xE0`-byte list.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005FEB30` |

</details>

`0x001F3A00(command, context)` runs `0x00188730` on the render manager¹ and `0x005FEFD0(context, 0)`, then
`0x001B26F0` only while `0x001B31D0()` returns a manager, and ends with a tail jump to `0x00600A60(context, 3)`². `0x001B26F0` reads the eight handles from `+0x04` and returns without queuing when all
are 0³; the context it gives `0x005FEB30` is `[0x00189120() + 0x08]`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00189120` |
| ² | `0x001F3A09`-`0x001F3A44` |
| ³ | `0x001B2710`-`0x001B2729` |
| ⁴ | `0x001B2703` |

</details>

`0x001B26F0` copies the list into the block that `0x005FEB30` returns¹ without a test,
and that block is never null. `0x005FEB30(context, function, size, &block)` returns 1 at once for a null function²; `0x001B26F0` gives it `0x001B2A30`³. Otherwise it sets the block to 0⁴ and
takes `size` + 15, rounded up to 16 (`0xF0` here), `n = (size + (size != 0 ? 15 : 0) + 15) & ~0xF`⁵, from the context's parameter ring; a size of 0 takes no bytes⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B274F`-`0x001B27C8` |
| ² | `0x005FEB4D` |
| ³ | `0x001B2743` |
| ⁴ | `0x005FEB76` |
| ⁵ | `0x005FEB61`-`0x005FEB85` |
| ⁶ | `0x005FEB9C` |

</details>

The block is the cursor `+0x38`, or the start `+0x28` when the cursor would pass the end `+0x30`,
`[context + 0x38] + n > [context + 0x30]`, and the cursor moves on by `n` from the block¹.
When the start has no room either, it leaves the block 0, sets the cursor to the start and returns `0xD`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005FEBA0`-`0x005FEBCB` |
| ² | `0x005FEBB9`-`0x005FEBD1` |

</details>

It then takes the 0x80-byte command record from a second ring the same way (cursor `+0x60`, end `+0x58`, start
`+0x50`) and returns `0xD` with the block already set when that ring has no room¹. It
rounds a block it takes up to 16 bytes, `block = block + (-block & 0xF)`², and returns 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005FEBD3`-`0x005FEC04` |
| ² | `0x005FEC25`-`0x005FEC32` |
| ³ | `0x005FEC46` |

</details>

The ring is 64 MiB. The run setup `0x0079F150`
allocates `0x6000000` bytes for the render context at application `+0xE8` and ends the start-up when that
fails¹. `0x00607E20`, called only at `0x0079F5F7`, passes them to `0x00607F00` (its one call
is `0x00607ED1`), which sets the start and the cursor to the block and the end `0x4000000` bytes on².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F5C1`-`0x0079F5DC` |
| ² | `0x00607F32`-`0x00607F59` |

</details>

Before that call `0x00607E20(context, block, size, size2)` runs `0x00615BC0`, takes an object from `0x00624670`, sets it up
with `0x00624960(object, context + 0x14, context + 0x18, local)` and registers it with `0x00607FA0(0x02CBBE00, object)`,
then calls `0x00616700`¹. It creates the semaphore at `+0x130` with
`0x005CD160(+0x130, 0x100, 0x100)`, sets the byte `+0x138` and keeps the semaphore's address at `+0x78`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00607E4D`-`0x00607E8A` |
| ² | `0x00607E92`-`0x00607EB1` |

</details>

A non-zero answer of `0x005CD160` or of `0x00607F00` is returned as it is; after two zero answers the byte `+0x224` is set
to 1¹. `0x00607F00` is given the block, `size & ~0xF`, the address that many bytes after the
block as its third argument, `size2` and `0x100`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00607EAD`-`0x00607EDA` |
| ² | `0x00607E8F`, `0x00607EB5`-`0x00607ED1` |

</details>

`0x00607F00(context, block, second, size, size2, n)` keeps the address `0x02CB7FD0` at `+0x98`, zeroes `+0x40` and
`+0x68`, and stores `(size & ~0xF) / n` at `+0x48`. The second region starts at `second`, kept at `+0x50` and `+0x60`,
and ends at `+0x58`, `second + ((size2 >> 7) << 7)`; `+0x70` is `((size2 >> 7) / n) << 7`. It then calls
`0x0060FA10(context)` and answers 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00607F12`-`0x00607F8D` |

</details>

The render manager's constructor `0x00184F20` stores that context at `+0x08`¹, from `0x00189000` at
`0x0017D06F`, which passes application `+0xE8`. So `0xF0` bytes always fit at the start of the ring, and
`0x001B26F0` never writes through a null block.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184F4C` |

</details>

`0x001B2A30` runs on the render side with the primitive renderer of the context¹. On first
use it creates eight occlusion queries and keeps them at `+0x1D0` (`+0x1C8` points there). For each
entry:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00624660` |

</details>

- with no handle it clears the slot's pending byte `+0x210 + i`;
- it asks the slot's query for its 64-bit sample count. When the count is ready, the visibility is the
  count divided by the rectangle's area in back-buffer pixels (width `0x00182EB0`, height `0x00182E80`),
  0 when the area is 10 pixels or less, clamped to 0 to 1. A rectangle outside the screen or a depth
  outside 0 to 1 gives 0 and no new query.
  - The width is the dword `+0x10` and the height the dword `+0x14` of the object `0x001DDAB0` returns¹; with no object they are 1920 and 1080²;
- when the count is not ready it keeps last frame's value and issues a new query only if no query is
  pending;
- to issue, it begins the query, draws the rectangle as a six-vertex quad at depth `z × 0.5 + 0.5`,
  ends the query and sets the pending byte.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00225680`, `0x002256A0` |
| ² | `0x00182EB4`-`0x00182ECF`, `0x00182E84`-`0x00182E9F` |

</details>

Last it copies the eight entries, with their visibility, to `+0xE4` under the lock. `0x001B27E0`, through
`0x00184AA0`, copies them out under the lock and clamps each visibility again.

`0x001B27E0(manager, out)` copies the `0xE0` bytes from `+0xE4` between `0x005CD4F0` and `0x005CD820` on the lock¹ and stops there while the queries do not exist yet (`+0x1C8` 0, `0x001B28C4`). Otherwise
it skips entries without a handle and, for the others, works out the area again as
`abs(x1 − x0) × 0x00186AA0() / 2 × abs(y1 − y0) × 0x00186A90() / 2` from the render manager². An area of 10 or less sets the
visibility to 0; a larger one keeps `area × v / area`, clamped to 0 to 1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B282A`-`0x001B28BE` |
| ² | `0x001B290E`-`0x001B2978` |
| ³ | `0x001B297C`-`0x001B29A5` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

`FlareSlot` (`0x90` bytes, offsets from the start of the 0x02ADBB40+0x90*slot):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | handle | serial << 8 \| slot; 0 = free |
| `+0x04` | `u32` | depth | 24-bit screen depth (`0x003770D0`) |
| `+0x08` | `f32` | visibility | 0 to 1, eased toward the query result |
| `+0x0C` | `f32` | visibilityFrozen | copy of `+0x08` (`0x00376D80`) |
| `+0x10` | `f32` | fadeA | eased, radius `+0x34` |
| `+0x14` | `f32` | fadeAFrozen | copy (`0x00376D80`) |
| `+0x18` | `f32` | fadeB | eased, radius `+0x38` |
| `+0x1C` | `f32` | fadeBFrozen | copy (`0x00376D80`) |
| `+0x20` | `f32` | fadeC | eased, radius `+0x3C` |
| `+0x24` | `f32` | fadeCFrozen | copy (`0x00376D80`) |
| `+0x28` | `f32` | fadeAOut | read by `0x00376A50` |
| `+0x2C` | `f32` | fadeBOut | read by `0x00376A20` |
| `+0x30` | `f32` | fadeCOut | read by `0x00376AC0` |
| `+0x34` | `f32` | radiusA | definition `+0x1F0` |
| `+0x38` | `f32` | radiusB | definition `+0x1F4` |
| `+0x3C` | `f32` | radiusC | definition `+0x1F8` |
| `+0x40` | `f32` | dimStrength | definition `+0x1DC` |
| `+0x44` | `f32[3]` | lightColour | definition `+0x1E0` to `+0x1E8` |
| `+0x50` | `u32` | light | light handle, 0 = no light |
| `+0x54` | `u16` | flags | bit `0x1` dimming and light, bit `0x2` fades A and B, bit `0x4` set at creation and while unprojected, bit `0x8` frozen |
| `+0x60` | `f32[4]` | lightDirection | request `+0x20` (`0x00377160`) |
| `+0x70` | `i32[4]` | testSquare | y0, y1, x1, x0 in GS pixels (`0x00377100`) |
| `+0x80` | `f32[4]` | floatSquare | x0, x1, y0, y1 in GS coordinates; the query corners (`0x00377130`) |

`OcclusionEntry` (`0x1C` bytes, offsets from the start of the 0x01F811F0+0x04+0x1C*i):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | handle | flare slot handle; 0 = unused |
| `+0x04` | `f32` | y0 | first corner, normalised device coordinates |
| `+0x08` | `f32` | x0 |  |
| `+0x0C` | `f32` | x1 | opposite corner |
| `+0x10` | `f32` | y1 |  |
| `+0x14` | `f32` | depth | accepted from 0 to 1 |
| `+0x18` | `f32` | visibility | in: the slot's current value; out: the measured fraction |

`OcclusionManager` (`0x240` bytes, offsets from the start of the 0x01F811F0):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u32` | count | entries appended this frame |
| `+0x004` | `u8[224]` | pending | eight OcclusionEntry, filled by `0x001B2680` |
| `+0x0E4` | `u8[224]` | results | eight OcclusionEntry, written by `0x001B2A30` under the lock |
| `+0x1C8` | `u64` | queries | pointer to `+0x1D0` once the queries exist |
| `+0x1D0` | `u64[8]` | query | pointers, one occlusion query per entry |
| `+0x210` | `u8[8]` | issued | a query is in flight |
| `+0x218` | `u8[40]` | lock | initialised by `0x005CC8A0` |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

| Address | What |
|---|---|
| `0x02ADBB30` | live flare slots |
| `0x02ADBB34` | handle serial, 1 to `0xFFFFFF` |
| `0x02ADBB40` | the eight flare slots |
| `0x01F811F0` | the occlusion query manager |
| `0x01F7F550` | the product matrix `0x0017ED50` returns |
| `0x020926C0` | the scene colour the dimming scales |

### The flare packet's words

These words of the template `0x02AEA3A0` are written by the draw `0x00461270`. The command reads each one from the
template when it runs: `0x0022BFF0` copies it into its VU cell at the lane site given.

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02AEA3C0` | `f32` | 0 (zero-filled tail of `.data`) | cell 0 lane x: the light's x on the GS screen, the projected x / 16 (2048 is the centre); 2000.0 after boot | `0x004C2040` (`memset` at `0x004C2051`, `0x004C207B`); `0x00461270` (`0x00461502`) | `0x00461270` (`0x0046162D`, the part angle); `0x0022BFF0` (`0x0022C650`) |
| `0x02AEA3C4` | `f32` | 0 (zero-filled tail of `.data`) | cell 0 lane y: the light's y on the GS screen, the projected y / 16; 2000.0 after boot | `0x004C2040` (`memset` at `0x004C2051`, `0x004C2074`); `0x00461270` (`0x0046150A`) | `0x00461270` (`0x00461625`, the part angle); `0x0022BFF0` (`0x0022C658`) |
| `0x02AEA3C8` | `f32` | 0 (zero-filled tail of `.data`) | cell 0 lane z: x of the vector track at definition `+0x110` at the element's frame (`0x00430B90`, `0x00461562`); 2048.0 after boot | `0x004C2040` (`memset` at `0x004C2051`, `0x004C2089`); `0x00461270` (`0x0046156A`) | `0x0022BFF0` (`0x0022C65E`) |
| `0x02AEA3CC` | `f32` | 0 (zero-filled tail of `.data`) | cell 0 lane w: y of the same track (`0x00461572`); 2048.0 after boot | `0x004C2040` (`memset` at `0x004C2051`, `0x004C2082`); `0x00461270` (`0x00461576`) | `0x0022BFF0` (`0x0022C666`) |
| `0x02AEA3E0` | `u32` | 0 (zero-filled tail of `.data`) | cell 2 lane x: the number of further parts. It is `+0x1B3` (`0x00461C2C`), or with a part list at definition `+0x20C` the list's count `+0x10` less the parts at the light, at most `+0x1B3` (`0x00461F3E`); each part the draw skips lowers it by one | `0x004C2040` (`memset` at `0x004C2051`); `0x00461270` (`0x00461C2C`, `0x00461C74`, `0x00461F3E`, `0x00461F75`, `0x00461FA6`) | `0x00461270` (`0x00461C74`, `0x00461F75`, `0x00461FA6`); `0x0022BFF0` (`0x0022C650`) |
| `0x02AEA3E4` | `u32` | 0 (zero-filled tail of `.data`) | cell 2 lane y: the number of parts at the light: `+0x1B2` (`0x00461D9F`) or the parts the draw placed (`0x00461C1E`, `0x00461F27`); the draw numbers the further parts after them | `0x004C2040` (`memset` at `0x004C2051`); `0x00461270` (`0x00461C1E`, `0x00461D9F`, `0x00461F27`) | `0x00461270` (`0x00461D89`, `0x00461F16`); `0x0022BFF0` (`0x0022C658`) |
| `0x02AEAF60` | `u32` | 0 (zero-filled tail of `.data`) | cell `0xBA` lane x: the low word of `TEX0_1`, the first word of the texture register pair `0x005030F0` copies for the flare model's row (`0x00461AA1`) | `0x004C2040` (`memset` at `0x004C2051`); `0x00461270` (`0x00461ABF`) | `0x0022BFF0` (`0x0022C650`) |
| `0x02AEAF64` | `u32` | 0 (zero-filled tail of `.data`) | cell `0xBA` lane y: the high word of `TEX0_1`. When the palette operation at definition `+0x150` has a kind, its high 27 bits come from the high word of the result of `0x00431B10` (`0x004616A8`, `0x00461AB2`-`0x00461AB9`) | `0x004C2040` (`memset` at `0x004C2051`); `0x00461270` (`0x00461AC5`) | `0x0022BFF0` (`0x0022C666`) |

### The product matrix's cells

`0x0017ED50` stores the matrix row by row and returns `0x01F7F550`¹. The per-frame pass
`0x00376470` calls it² and passes that pointer³ to `0x00202D70`, which jumps to the multiply `0x00217150`. The multiply
reads the cells through its second argument at the sites below.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017EE3A` |
| ² | `0x0037683E` |
| ³ | `0x00376848` |

</details>

`0x0017ED50(A)` copies its matrix argument to the stack, takes `M` at `0x00189120() + 0x6C8` and forms rows 3, 2, 1
and 0 of the product as that row of `A` times `M` with `0x0017E7E0(M, out, row)`¹.
`0x0017E7E0` stores `out[j] = row[0] × M[j] + row[1] × M[4 + j] + row[2] × M[8 + j] + row[3] × M[12 + j]` and
returns `out`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017EDCB`-`0x0017EE20` |
| ² | `0x0017E7E4`-`0x0017E8D5` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F7F550` | `f32` | 0 (zero-filled tail of `.data`) | row 0, column 0 | `0x0017ED50` (`0x0017EEB9`) | `0x00217150` (`0x002171DE`, `0x002173B8`) |
| `0x01F7F554` | `f32` | 0 (zero-filled tail of `.data`) | row 0, column 1 | `0x0017ED50` (`0x0017EE6A`) | `0x00217150` (`0x002171A5`, `0x002173D5`) |
| `0x01F7F558` | `f32` | 0 (zero-filled tail of `.data`) | row 0, column 2 | `0x0017ED50` (`0x0017EE5F`) | `0x00217150` (`0x00217187`) |
| `0x01F7F55C` | `f32` | 0 (zero-filled tail of `.data`) | row 0, column 3 | `0x0017ED50` (`0x0017EEE1`) | `0x00217150` (`0x00217257`) |
| `0x01F7F560` | `f32` | 0 (zero-filled tail of `.data`) | row 1, column 0 | `0x0017ED50` (`0x0017EE41`) | `0x00217150` (`0x0021716D`, `0x002172A1`, `0x00217312`, `0x002173DE`) |
| `0x01F7F564` | `f32` | 0 (zero-filled tail of `.data`) | row 1, column 1 | `0x0017ED50` (`0x0017EE88`) | `0x00217150` (`0x002171C6`, `0x002173FD`) |
| `0x01F7F568` | `f32` | 0 (zero-filled tail of `.data`) | row 1, column 2 | `0x0017ED50` (`0x0017EE7D`) | `0x00217150` (`0x002171B0`, `0x00217417`) |
| `0x01F7F56C` | `f32` | 0 (zero-filled tail of `.data`) | row 1, column 3 | `0x0017ED50` (`0x0017EEE9`) | `0x00217150` (`0x00217190`) |
| `0x01F7F570` | `f32` | 0 (zero-filled tail of `.data`) | row 2, column 0 | `0x0017ED50` (`0x0017EE4C`) | `0x00217150` (`0x00217182`, `0x0021728F`, `0x00217329`, `0x002173E6`) |
| `0x01F7F574` | `f32` | 0 (zero-filled tail of `.data`) | row 2, column 1 | `0x0017ED50` (`0x0017EEA6`) | `0x00217150` (`0x002171E3`, `0x0021737B`, `0x0021740A`) |
| `0x01F7F578` | `f32` | 0 (zero-filled tail of `.data`) | row 2, column 2 | `0x0017ED50` (`0x0017EE9B`) | `0x00217150` (`0x002171BB`, `0x00217428`) |
| `0x01F7F57C` | `f32` | 0 (zero-filled tail of `.data`) | row 2, column 3 | `0x0017ED50` (`0x0017EEF1`) | `0x00217150` (`0x0021719A`, `0x00217432`) |
| `0x01F7F580` | `f32` | 0 (zero-filled tail of `.data`) | row 3, column 0 | `0x0017ED50` (`0x0017EEC1`) | `0x00217150` (`0x0021744C`) |
| `0x01F7F584` | `f32` | 0 (zero-filled tail of `.data`) | row 3, column 1 | `0x0017ED50` (`0x0017EEF9`) | `0x00217150` (`0x00217454`) |
| `0x01F7F588` | `f32` | 0 (zero-filled tail of `.data`) | row 3, column 2 | `0x0017ED50` (`0x0017EF01`) | `0x00217150` (`0x00217459`) |
| `0x01F7F58C` | `f32` | 0 (zero-filled tail of `.data`) | row 3, column 3 | `0x0017ED50` (`0x0017EED9`) | `0x00217150` (`0x0021745E`) |

### The scene colour's green channel

The scene colour is four floats, red, green, blue and alpha. `0x003769E0`, from the draw `0x0022B0B0`¹,
copies it to `0x0209A380`, the scene colour of the map ambient
([how a character is lit](character-lighting-and-shadows.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B278` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x020926C4` | `f32` | 0 (zero-filled tail of `.data`) | green: 1.0 from each frame's draw set-up, then scaled by type `0xD0` elements and by the flare dimming | `0x0024D540` (`0x0024D721`) and `0x0024DA40` (`0x0024DA52`), which it calls: 1.0 with the whole colour; `0x00465690` (`0x0046578F`): the whole colour scaled; `0x00376AC0` (`0x00376B1B`) and `0x00376BE0` (`0x00376CA6`): times `f` | `0x003769E0` (`0x003769E0`), with the whole colour; `0x00465690` (`0x00465784`); `0x00376AC0` (`0x00376ADB`); `0x00376BE0` (`0x00376C6F`) |

### The slots' fields

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| each row of [lens-flares-state.tsv](lens-flares-state.tsv): the handle of slots 1 to 7, and the four frozen copies and the flags of all eight slots | the row's `type` | 0 (zero-filled tail of `.data`) | the row's `meaning`, for the slot and field it names | the row's `set_by`: `0x00376350`, `0x00376990` and `0x00376A80` for a handle, `0x00376D80` for a frozen copy | the row's `read_by`: the handle checks of every accessor, and `0x00376BE0` for a frozen copy |

</details>

## Modding notes

- Only eight flares can hold a slot at once; a ninth element of type `0xA1` with bit `0x4` of `+0x1B4` gets handle 0,
  so its visibility and fades read 0 and it draws with intensity 0.
- The test square's half size is definition `+0x1B6` in GS pixels; a rectangle that covers 10
  back-buffer pixels or less always reads as hidden.
- Visibility and the fades move 40% of the way a frame, so a hidden light's flare keeps 60% of its brightness
  each frame and drops below 1% of it after ten frames (0.6 to the ninth power is 1.008%, to the tenth 0.605%).
- The dimming strength `+0x1DC` of 0 keeps the scene colour unchanged while the flare light still
  shines.

## Related

- [How a character is lit](character-lighting-and-shadows.md): the light pool and the light scale.
- [Post-processing](post-processing.md): the render-parameter block and the post-process command.
- [The frame](../PhyreEngine/the-frame.md): where the field frame runs the per-frame pass.
- [Position to scalar](position-to-scalar.md): the projection matrix `0x02AEECB0`.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 42 calls with 7 other topics</summary>

**Characters and objects** (explained on [event scenes](../Scripts-And-Script-Commands/event-scenes.md), [debug menu](../Engine-Core/debug-menu.md), [frame update order](../Engine-Core/frame-update-order.md), [identifier spaces](../Engine-Core/identifier-spaces.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0024DA40`](lens-flares.md) | calls | [`0x00263C30`](effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x00263FF0`](effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x00358940`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor manager: get record by ordinal (on party during scenes)<br>[`0x003589B0`](effect-anchors-and-targets.md) Actor handle: encode registry entry (on effect anchors and targets) |
| [`0x00465690`](lens-flares.md) | calls | [`0x00263C30`](effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x00263FF0`](effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x00358940`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor manager: get record by ordinal (on party during scenes)<br>[`0x003589B0`](effect-anchors-and-targets.md) Actor handle: encode registry entry (on effect anchors and targets) |

**Controls and input** (explained on [frame update order](../Engine-Core/frame-update-order.md), [screen mode and aspect](screen-mode-and-aspect.md), [phyre application](../PhyreEngine/phyre-application.md), [controllers](../Controls-And-Input/controllers.md), [sound engine config](../Sound-And-Music/sound-engine-config.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake) | calls | [`0x0017DE60`](../Controls-And-Input/on-screen-keyboard.md) (on on screen keyboard)<br>[`0x00182D40`](../Saving-Loading-And-Settings/saving-and-loading-autosave.md) (on saving and loading autosave)<br>[`0x002498B0`](../Controls-And-Input/controls.md) (on controls)<br>[`0x0035AE30`](../Controls-And-Input/vibration.md) (on vibration)<br>[`0x0035AF10`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x0035AF20`](../Controls-And-Input/vibration.md) (on vibration)<br>[`0x0035E9A0`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x0035FF90`](../Controls-And-Input/controls.md) (on controls)<br>[`0x0036FDF0`](../Controls-And-Input/controls.md) (on controls) |
| [`0x0022BC20`](graphics-thread-handshake.md) (on graphics thread handshake) | calls | [`0x0017DE60`](../Controls-And-Input/on-screen-keyboard.md) (on on screen keyboard)<br>[`0x002498B0`](../Controls-And-Input/controls.md) (on controls)<br>[`0x0035AE30`](../Controls-And-Input/vibration.md) (on vibration)<br>[`0x0035AF10`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x0035AF20`](../Controls-And-Input/vibration.md) (on vibration)<br>[`0x0035E9A0`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x0035FF90`](../Controls-And-Input/controls.md) (on controls)<br>[`0x0036FDF0`](../Controls-And-Input/controls.md) (on controls) |
| [`0x005CD4F0`](../Engine-Core/call-signatures.md) (on call signatures) | is called by | [`0x0079C140`](../PhyreEngine/phyre-application.md) (on phyre application)<br>[`0x007A0340`](../PhyreEngine/phyre-application.md) (on phyre application) |
| [`0x005CD820`](../PhyreEngine/phyre-asset-files.md) (on phyre asset files) | is called by | [`0x0079C140`](../PhyreEngine/phyre-application.md) (on phyre application)<br>[`0x007A0340`](../PhyreEngine/phyre-application.md) (on phyre application) |
| [`0x0079F150`](../PhyreEngine/phyre-application.md) (on phyre application) | calls | [`0x00797910`](../Controls-And-Input/controllers.md) (on controllers)<br>[`0x0079D920`](../PhyreEngine/phyre-modules.md) (on phyre modules)<br>[`0x0079E3D0`](../Controls-And-Input/controllers.md) (on controllers) |
| [`0x0079F150`](../PhyreEngine/phyre-application.md) (on phyre application) | is called by | [`0x0079E520`](../PhyreEngine/phyre-application.md) (on phyre application) |

**Movement and pathfinding** (explained on [the frame](../PhyreEngine/the-frame.md), [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0022B0B0`](effect-drawing.md) (on effect drawing) | calls | [`0x00357780`](../Menus-And-HUD/hud.md) (on hud) |
| [`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake) | calls | [`0x00263560`](../Engine-Core/time-stop-and-freeze.md) (on time stop and freeze)<br>[`0x0037CF00`](../Battle-Actions/weapon-motion-list.md) (on weapon motion list) |
| [`0x0022BC20`](graphics-thread-handshake.md) (on graphics thread handshake) | calls | [`0x00263560`](../Engine-Core/time-stop-and-freeze.md) (on time stop and freeze) |

**Party** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake) | calls | [`0x00358BB0`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x0022BC20`](graphics-thread-handshake.md) (on graphics thread handshake) | calls | [`0x00358BB0`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x00465690`](lens-flares.md) | calls | [`0x003590D0`](effect-anchors-and-targets.md) (on effect anchors and targets) |

**Menus and HUD** (explained on [graphics settings](../Engine-Core/graphics-settings.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x005FEFD0`](../PhyreEngine/phyre-bitmap-font-text.md) (on phyre bitmap font text) | is called by | [`0x0018EEE0`](post-processing.md) (on post processing) |
| [`0x00600A60`](../PhyreEngine/phyre-bitmap-font-text.md) (on phyre bitmap font text) | is called by | [`0x0018EEE0`](post-processing.md) (on post processing) |

</details>
