[Home](../../README.md) / [Menus and HUD](README.md) / HUD

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| HUD: the interface manager and its pool, the target lines, the target ring and the selection marker, and the calls other systems make into it | system | Menus and HUD | Battle HUD | The battle HUD's owner object at [0x0209BE80]: how it is built and torn down, the part each offset holds, the 32 KB pool its target objects come from and the first-fit search over it, the target lines between a unit and its target with their states and the Target Lines setting, the target ring under the targeted unit with its colour by kind, the selection marker, the other line marks, the keyframe tracks HUD animations read, and the small entry points other systems call. | 0x0028F8B0, 0x00291750, 0x0028F2F0, 0x00273A30, 0x00273B40, 0x00291320, 0x002917E0, 0x0028EAB0, 0x00290370, 0x0028CA40, 0x00271AB0 |

## What the player sees

- In battle a line joins each character to the target it is acting on; the Target Lines option in Config turns these
  lines off.
- The unit the battle menu or the party list points at stands on a spinning ring whose colour depends on what it is.
- A different, rotating marker sits under the unit picked with the field's target cursor.
- The party's HP and MP list, the battle menu, the help line and the gauges over units' heads all hang off the same
  HUD object; the boss gauge is separate.

## How it works

### The manager object

The HUD is one `0x10FD0`-byte object whose pointer is at `0x0209BE80`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x0028F8B0` first tears down any old one with `0x0028F2F0` and zeroes the word `0x0209E5E8`, then allocates the object through `0x00271420(0x10FD0)` when the pointer is empty and initialises it with `0x00291750`. | `0x002B9FD0`, `0x0028F8B9`<br>`0x0028F8CF`, `0x0028F8DE` |
| 2 | `0x00291750` clears all `0x10FD0` bytes, allocates the `0x8030`-byte pool into `+0x10FC0` and prepares it, builds the part at `+0x5380`, the selection marker `+0x7EA0`, the help block `+0x8FA0` and the world-object part `+0x57E0`, and sets `+0x10F90` to -1 and byte `+0x10FA2` to 1.<br>• `0x002BE450` builds the help block in place as a `0x1110`-byte widget with the procedure `0x002BE490`, opens it with `0x00246AC0` and jumps to `0x00247870(block, 0)`.<br>• `0x003FA760(part)` is the header set-up `0x00275550(part, 0x26C0)` and the word -1 at the part's `+0x249A`. | `0x00272470`<br>`0x0028A080`<br>`0x0028CA30`<br>`0x002BE450`, `0x002BE0A0`<br>`0x003FA760`<br>`0x00245000`<br>`0x002BE456`-`0x002BE47F`<br>`0x003FA766`-`0x003FA776` |
| 3 | `0x0028F8B0` then clears the two rolling-counter tables, resets the counter list `+0x80`, writes 1 to `+0xAA44` and sets flag bit `0x20`. It would close a widget kept at `+0x10F88` with `0x00244F00`, but only when that field is not 0, and `0x00291750` has just cleared it. | `0x00296260`, `0x00296240`<br>`0x004FE3C0`<br>`0x0028F8E3`-`0x0028F922`<br>`0x0028F94D`-`0x0028F952` |
| 4 | The flags are the dword `+0x10F68`; it also sets `+0x10F90` to -1 again and zeroes `+0x10F88`. Its tests of `0x0209BE80` before these stores follow `0x00291750`, which has just cleared the object through that pointer. | `0x0028F922`-`0x0028F95E`<br>`0x0028F8F7`, `0x0028F90F`, `0x0028F930` |

In order `0x0035C560` clears the `0x23C8` bytes at `0x022C8060`, sets bit `0x20` of the dword `0x022C83E8`, which lies in
that block, runs `0x0028F8B0` and `0x00253480`, calls `0x00290430(1)` and stores the answer of `0x003C5E40()` at the qword
`0x022C83B8`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035C564`-`0x0035C598` |

</details>

`0x0028F8B0` runs from `0x0035C560`¹. `0x0028F2F0` releases every list in the pool, the two `+0x10F74` and
`+0x10F78` widgets through `0x00274840` (`0x002446E0`, `0x002473B0`, `0x002482E0`: focus, message 18 and release), the
level-up blink part², the pool and the object itself³. It does nothing while
`0x0209BE80` is null⁴, and otherwise works in this order:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035C57F` |
| ² | `0x00296670` |
| ³ | `0x0028F2F0`-`0x0028F564` |
| ⁴ | `0x0028F2FE` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x003F8A90` and `0x004FE3C0` on the counter list `+0x80`, the two rolling-counter tables, `+0x10F90` = -1, the widget kept at `+0x10F88` closed with `0x00244F00` when that field is not 0, and the field zeroed; | `0x00296260`, `0x00296240`<br>`0x0028F304`-`0x0028F368` |
| 2 | `0x003CA2B0()`, then `0x003F30A0([+0x10F40], 0x00290DF0)` and `+0x10F40` = 0; | `0x0028F374`-`0x0028F39A` |
| 3 | the pool blocks of the four lists `+0x10F00`, `+0x10F10`, `+0x10F20` and `+0x10F30`, followed through their next pointers `+0xD70`, `+0x868`, `+0x9B0` and `+0x300`, each freed with `0x00273B40`; | `0x0028F3A1`-`0x0028F470` |
| 4 | the widgets through `0x00274840`: `+0x10F74`, read as a dword and passed zero-extended, and `+0x10F78`; then `+0x10F80` through `0x003697F0`; each is zeroed after; | `0x0028F472`-`0x0028F4E0` |
| 5 | the blink part `+0x7FB0` with `0x00296670(+0x7FB0, 6)`, `0x00245020([+0x10FC8])` when it is set, the pool `+0x10FC0` and the object through `0x003697F0`, leaving `0x0209BE80` = 0. | `0x0028F4EE`-`0x0028F554` |

`0x00296670(records, n)` goes through n records of `0x110` bytes. It closes the record's widget through
`0x00245020` when `0x00273A20(record)` answers non-zero, and zeroes the dword `+0xF0`, the qword `+0xF8` and
the dword `+0x100`¹; an n of 0 or less does nothing.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00296690`-`0x002966C2` |

</details>

### Its parts

The interface pump `0x0028E290` updates the parts in a fixed order ([Subsystem update flags](../Engine-Core/subsystem-update-flags.md)).
What each offset holds:

| Offset | Part |
|---|---|
| `+0x00000` | four `0x20`-byte member cells of the party list, `0x0028F830(i)` = object + `i` x `0x20` ([Party list](party-list.md)) |
| `+0x00080` | the rolling-counter list the party list registers in; `0x0028F590` returns its address, or 0 with no HUD; the field set-up's `0x0028FAF0` resets it with `0x004FE3C0` while `[0x0209BE80]` is not 0 (`0x0028FAFE`, `0x0028FB27`, `0x0028FB31`) |
| `+0x000A0` | the line sprites and name labels along the zone script's lists 0 and 1; the pump updates it (`0x003F8EC0`) while bit `0x100` of `+0x10F68` is set, from the field set-up `0x003C5F00` (`0x0028FAF0`) to its teardown `0x003C5E50` (`0x0028FA70`); `0x0028FAF0` also runs it once itself (`0x0028FB18`) (The set-up and update, The labels and The sprites of the part at +0xA0, below) |
| `+0x05380` | the part EXP, LP and combo numbers go to ([Combos](../Battle-Actions/combos.md)) |
| `+0x057E0` | the world-object manager ([Loot pickups](../Rewards-EXP-Gil-And-Loot/loot-pickups.md)) |
| `+0x07EA0` | the selection marker, below |
| `+0x07FB0` | the level-up blink `0x00296860`; each blink widget `0x00299D10` follows its unit's screen position (`0x00299FC0`, `0x002E9A90`), fades in or out by `0x01DFE0BC` / 6 a frame and closes itself when its count `+0xC0` runs out |
| `+0x08FA0` | the help block ([Battle menu](battle-menu.md)) |
| `+0xAA60`, `+0xAB30` | the battle menu's cursor block and the battle menu |
| `+0x10EF0`, `+0x10F00` | the current target ring and the ring list |
| `+0x10F10` | the target lines |
| `+0x10F20`, `+0x10F30`, `+0x10F40` | three lists of line marks, below |
| `+0x10F50` | the `targetline_p` picture, loaded on first use by `0x0024A5A0` |
| `+0x10F78` | the party list widget ([Party list](party-list.md)) |
| `+0x10FC0` | the pool |

The `+0x5380` part holds three pools, which `0x0028A080` clears (`0x440` bytes). Its update `0x00289970` ends each
pool's entries in turn¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00289979`, `0x00289981`, `0x0028998E` |

</details>

- twelve `0x30`-byte EXP and LP numbers at `+0x000`, listed from `+0x420`, claimed by `0x00289BD0` and timed out by
  `0x0028A550`. The number pop-up `0x0028FB80` calls `0x00289D00` twice¹, and `0x00289D00` claims
  through `0x00289BD0`². EXP asks first, so with one free place left the EXP number shows and the LP number
  does not; the reward itself is not changed;
- six `0x28`-byte combo counts at `+0x240`, listed from `+0x428`, claimed by `0x00289D70` and ended by `0x0028A350`.
  The combo count arrives from `0x00307300` through `0x0028E920`³, which jumps to `0x00289D70`⁴;
- six `0x28`-byte pictures at `+0x330`, listed from `+0x430`, claimed by `0x00289F50` and ended by `0x0028A620`. The
  action timeout `0x0030AF30` adds one through `0x00290540`⁵, which jumps to `0x00289F50`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028FBAA`, `0x0028FBC8` |
| ² | `0x00289D4C` |
| ³ | `0x00307676` |
| ⁴ | `0x0028E935` |
| ⁵ | `0x0030B03D` |
| ⁶ | `0x00290585` |

</details>

An EXP or LP number does not show at once. `0x00289BD0` puts a wait of 60 updates in its word `+0x2A`, times the frame
base `0x01DFE0B4` (1 or 2), plus 2 for EXP or 8 for LP¹. `0x0028A550` counts the wait down, but not
while `0x0036D830()` answers non-zero, and `0x00289A10` draws the number only once the wait is 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00289C8B`-`0x00289CA4` |
| ² | `0x00289A90` |

</details>

From then on its word `+0x0C` grows by 6 divided by the frame base each update, and the number is freed above `0x100`¹. It is drawn twice: once in its colours, and once in black at half the strength, 2 to the
right and 3 down, as its shadow².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028A59B`-`0x0028A5F6` |
| ² | `0x00289ABA`-`0x00289B2D` |

</details>

The part's draw `0x00289A10` draws the lists through `0x0028B140`¹ and `0x0028AAA0`², and the pictures through `0x0028A790(entry, list, buffer, alpha)`³, unless
the entry's `+0x14` is set: a sprite at the entry's position with w = -1, the picture of `0x0035D3D0` at its cell,
and a size and alpha from the 5-key track `0x00915F68` at the entry's time `+0x10`; the alpha is scaled by
`0x00272DE0()` x `alpha` while `+0x0C` is set and is 0 otherwise.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00289AE7`, `0x00289B2D` |
| ² | `0x00289B7C` |
| ³ | `0x00289BAC` |

</details>

`0x0028B140(entry, context, list, scale, digit sheet, label sheet, time, alpha, dx, dy)` takes a draw
record from `0x003F0040(list)` and returns when the answer is null¹. The entry's byte
`+0x0E` picks the label: with 0 it is cell `n + 0xF` of the label sheet, the colour `0x002DD7E0(0xBC)`,
the row base `[0x0209BA6C]` and the dword `0x0209BA70`; otherwise cell `n + 0x10`, `0x002DD7E0(0xBB)`,
`[0x0209BA6C] + [0x01E0C450]` and `0x0209BA74`². The dword picked is stored in
`0x0209BA78`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028B186`-`0x0028B191` |
| ² | `0x0028B197`-`0x0028B236` |
| ³ | `0x0028B24A` |

</details>

A sheet's data is `[sheet + 0x20] + 0x30`. Its 8-byte cells start at the data's word `+0x10`, and its
index words are at `+0x16 + 2 × word +0x14` of the data. The label's n is the first index word and the
digits' n the second¹. A cell's width and height are the
low 12 bits and the next 12 bits of its dword `+0x04`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028B1B7`-`0x0028B1E2`, `0x0028B41D`-`0x0028B435` |
| ² | `0x0028B3A2`-`0x0028B3BA` |

</details>

The label's record takes the entry's dwords `+0x00` to `+0x08`, -1.0 at `+0x0C`, 6 at qword `+0x28`,
the label sheet at `+0xE0`, 0 at word `+0xE8` and dword `+0xF0`, and the four floats that
`0x00271140(out, cell, texture)` gives: the third and fourth at `+0x30` and `+0x34`, the first and second
at `+0x38` and `+0x3C`¹. The texture is the sheet's qword `+0x30` under the mask
`0x1FFFFFFFFFFFFFFF`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028B25F`-`0x0028B35B` |

</details>

Qword `+0x20` of the record is the texture with the palette number in its top byte, and dword `+0xEC`
holds the palette number too. The palette number is `p + (b & 0xF)`, b being the cell's byte `+0x07`
and p the byte at `data + word +0x12 + (b >> 4)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028B2AE`-`0x0028B332` |

</details>

The 4-key track `0x00915E98` is read with `0x00271AB0(values, track, 4, time)` and gives four words¹. The dwords `+0x40`, `+0x44` and `+0x48` are `(fourth word × alpha) >> 7`,
signed, and `+0x4C` is `trunc(third word × scale)`². The left edge `+0x50` is
`first word + word 0x01E0C444`, as a signed word, `+ dx`; the top `+0x54` is
`row base + 3 + second word + word 0x0209BA60`, as a signed word, `+ dy`; `+0x58` and `+0x5C` are those
`+ width` and `+ height`³. `0x003F1290(context, record)` ends the label⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028B23C`-`0x0028B25A` |
| ² | `0x0028B360`-`0x0028B387` |
| ³ | `0x0028B38A`-`0x0028B404` |
| ⁴ | `0x0028B409` |

</details>

The digits follow, one for each of the entry's word `+0x28` characters at `+0x10`; a digit is left out
while the time is negative¹. The pen starts at
`(4 - w) × (count + 1)`, w being the width of the digit sheet's cell n². Each
digit reads the 7-key track `0x00915ED0` and takes a record from `0x003F0040(list)`, the body returning
when the answer is null. The record is filled as the label's is, from the digit sheet and its cell
`n + character - 0x30`, with 0 at `+0xEC` and with `+0xF0` not written³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028B40E`-`0x0028B458`, `0x0028B6AB`-`0x0028B6B5` |
| ² | `0x0028B414`-`0x0028B444` |
| ³ | `0x0028B45E`-`0x0028B576` |

</details>

A digit's dwords `+0x40`, `+0x44` and `+0x48` are `(((c × a) >> 7) × alpha) >> 7`, c being byte 0, 1
and 2 of the colour and a the track's fourth word; `+0x4C` is `trunc(third word × scale)`¹. Its left edge is `pen + first word + word 0x0209BA78 + word 0x01E0C444`, as a
signed word, `+ dx`; its top is `row base + second word + word 0x01E0C454 + word 0x0209BA60`, as a signed
word, `+ dy`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028B57C`-`0x0028B5D6` |
| ² | `0x0028B5DA`-`0x0028B67A` |

</details>

A digit's width and height are the cell's, each `× 110 / 100`, unsigned; they give `+0x58` and `+0x5C`,
and the pen moves on by `width - 4`¹.
`0x003F1290(context, record)` ends each digit².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028B61B`-`0x0028B64D`, `0x0028B67E`-`0x0028B69E` |
| ² | `0x0028B6A4` |

</details>

### The flag word

Bits of `+0x10F68` that change what the HUD does:

| Bit value | Set by | Effect |
|---:|---|---|
| `0x1` | `0x00290350(v)`, which sets the bit for a v of 0 and clears it for any other (`0x00290357`-`0x00290363`); its one caller is the handler `0x0050D1A0` of the debug verb `debug_settargetlinedispstatus` (`0x207F`), which pops one value and jumps to `0x00290350` with 1 for a non-zero value and 0 for 0 (`0x0050D1A7`-`0x0050D1B7`), so a display status of 0 hides and any other shows | hides the lines and the `+0x10F20` and `+0x10F40` marks (`0x0028ECA5`) |
| `0x2` | the pump, from `0x0030C300` | group 7 of the pump |
| `0x8` | `0x00290370` | a target ring is waiting to be built (`0x0028E2EE`) |
| `0x10`, `0x400` | `0x0028E940(id)`, with the id at `+0x10F60` | the battle menu is built on the next pump (`0x00290CF0`) |
| `0x100` | `0x0028FAF0`, which does nothing while `[0x0209BE80]` is 0 (`0x0028FAFE`), sets the bit (`0x0028FB00`), runs `0x003F8EC0(+0xA0)` once itself (`0x0028FB18`) and, when `[0x0209BE80]` read again is still not 0 (`0x0028FB27`), resets the counter list `+0x80` through `0x004FE3C0`, which zeroes its qwords `+0x80`, `+0x88` and `+0x90` without walking the list (`0x0028FB31`, `0x004FE3C2`-`0x004FE3C9`); cleared by `0x0028FA70` | group 12 runs (`0x003F8EC0(+0xA0)`) |
| `0x800` | `0x00290960(1)`, the last step of the field set-up `0x003C5F00` (`0x003C5FA5`), run by `0x00253A30`; cleared by `0x002908C0`, which also closes each `+0x10F30` mark through `0x003F6FD0` and moves a mark left in state 3 to state 4 (`0x002908D0`-`0x00290924`), from the matching teardown `0x003C5E50` (`0x003C5EF2`) | the `+0x10F30` marks are built only while it is set (`0x00291027`) |
| `0x2000` | `0x002906D0`; cleared by `0x00290610` | `0x00290CF0` and `0x0028F970` do nothing |

The field set-up `0x003C5F00` sets bit `0x1` of `0x02B45A00`, zero-fills the `0x1430` bytes at `0x02B46280` and the `0x120`
bytes at `0x02B45850`, and fills the 19 dwords from `0x02B45A04` with 1, entries 14 to 18 with 0¹.
It stores the current field² at `0x02B476B8`, loads its explored mask³, clears the qword
`0x02B45970`, and runs `0x0028FAF0`, `0x0028FF00` and `0x00290960(1)`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C5F04`-`0x003C5F6D` |
| ² | `0x003148F0` |
| ³ | `0x003C5410` |
| ⁴ | `0x003C5F72`-`0x003C5FA5` |

</details>

`0x0028FF00` starts the overhead display `+0x10F80` of the object `[0x0209BE80]` afresh through `0x002C63D0`¹, which clears it, links its entries again and puts its two fade distances back to 5.0 and 17.0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028FF00`-`0x0028FF16` |
| ² | `0x002C63D6`-`0x002C6439` |

</details>

The teardown `0x003C5E50` first runs the menu reset `0x0028F970`. While bit `0x1` of `0x02B45A00` is set it copies the 32
bytes at `0x02B45978` back into the Map record of the field `0x02B476B8`, when `0x003779F0` answers non-zero for the field
and `0x002551B0(0, field)` gives a record; the bit is then cleared¹. It runs `0x0035BB70`,
zero-fills `0x02B46280`, runs `0x0028FA70`, zero-fills `0x02B45850` and `0x02B46280` again, runs `0x0028FF20` and `0x002908C0`,
and jumps to `0x00290BE0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C5E59`-`0x003C5EA0` |
| ² | `0x003C5EA7`-`0x003C5EFB` |

</details>

### The pool

The pool is a first-fit allocator over the `0x8030` bytes at `+0x10FC0`, and every target object below comes from it.
`0x00272470(pool, size)` writes the `0x30`-byte header, PoolHeader, at the start of the pool:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `PoolBlock*` | head | first block |
| `+0x10` | `PoolBlock*` | cursor | the last block allocated |
| `+0x18` | `u8*` | end | pool address + size, kept to 32 bits |
| `+0x20` | `u8*` | start | pool address + `0x30`, rounded up to 16 |

Each allocation is a `0x20`-byte block header, PoolBlock, followed by the data:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | data | the header's address + `0x20`, the address returned |
| `+0x08` | `u32` | size | the data size, a multiple of 16 |
| `+0x10` | `PoolBlock*` | next | the next block in address order |
| `+0x18` | `PoolBlock*` | prev | the previous block |

### Allocating and freeing

`0x00273A30(mode, pool, size)` rounds the size up to 16 and returns 0 for size 0:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | In an empty pool the block goes at `start` when it fits before `end`. The fit test and the data address it returns both take the low 32 bits of `start`, and the block gets no next or previous and becomes the head and the cursor; a block that does not fit returns 0. | `0x00273A74`-`0x00273AA9`<br>`0x00273A81` |
| 2 | With mode 0 it tries the gaps after each block from the cursor forwards, then from the cursor's previous block backwards, then the gap before the head. With no cursor it starts from the head. | `0x00276000`<br>`0x002760A0`<br>`0x00276120`<br>`0x00273A6C` |
| 3 | With another mode it tries the gap before the head first, then forwards from the head. |   |
| 4 | A found block is linked in and becomes the cursor; when no gap fits it returns 0. |   |

The gap tests compare the low 32 bits of the addresses¹. Every caller passes mode 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00276000`, `0x00276120` |
| ² | `0x002910AD`, `0x00291234`, `0x002913B9`, `0x00291624`, `0x00291997` |

</details>

`0x00273B40(pool, data)` unlinks a block: the head moves to the next block when the freed one had no previous, and a
freed cursor moves to its next block, or to its previous one at the end. It finds the header at the low 32 bits of
`data` less `0x20`¹, joins the block's neighbours to each other and zeroes its next and
previous².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00273B40`-`0x00273B43` |
| ² | `0x00273B6C`-`0x00273B94` |

</details>

### Target lines

`0x00290320(from, to, kind, flag)` asks for a line from one unit to another through `0x00291320`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It refuses kind 0, a unit that `0x00273780` does not resolve, and a line from a unit to itself. | `0x0029134E`, `0x00291359` |
| 2 | A line with the same ends and kind is returned as it is. | `0x00291366`-`0x00291392` |
| 3 | Otherwise it takes `0x890` bytes from the pool: state `+0x850` = 1, the ends at `+0x810` and `+0x814`, the kind at `+0x840`, and the picture `+0x10F50` with its two texture rectangles; `flag` sets `+0x842` bit `0x1` and a hold of 20 x `0x01DFE0B8` at `+0x844`. Through `0x003F5370`, `0x003F5290` fills `+0x120` to `+0x12F` and `+0x180` to `+0x1BF`, taking its four floats from `+0x7F0`. | `0x00271140`, `0x002711E0`<br>`0x002913B9`-`0x0029153F`<br>`0x00291547` |
| 4 | The line is appended to the list at `+0x10F10` (`+0x868` next, `+0x860` previous). |   |

Two callers ask for lines:

- `0x00328530(unit, target)`, for each target of a unit¹, when `0x003126E0` passes the target and
  `0x0031AA30` gives a kind²;
- the battle menu's list `0x0027DE30(unit, row)`, for the target `0x00272E10` gives the row, with the kind from
  `0x00321060`³, handed to `0x00290320`⁴; a row with no target closes the unit's
  lines⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00306010` |
| ² | `0x00328555`-`0x003285A0` |
| ³ | `0x0027DE82` |
| ⁴ | `0x0027DE99` |
| ⁵ | `0x00290B90`, `0x0027DE6F` |

</details>

`0x00328530` answers the byte -1 (`0xFF` in `al`) when the unit or the target is null, when `0x003126E0` refuses the
target or when `0x0031AA30(unit, 0, word +0x714, out)` answers below 0¹. Otherwise it
answers the byte 0²: with a kind (the dword at `out`) of 0³, with no line from
`0x00290320`⁴, and after a line. A line goes to the empty stub `0x0016D6A0` with the dword
`0x0031AA30` wrote at `out+4`, unless that dword is -1⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00328540`-`0x0032857B`, `0x0032862D` |
| ² | `0x00328620` |
| ³ | `0x00328581`-`0x00328589` |
| ⁴ | `0x003285A5`-`0x003285A9` |
| ⁵ | `0x003285AB`-`0x003285B6` |

</details>

After a line, when the unit's stats record `+0x698` exists with byte `+0x05` 0¹, the target's
id `+8` differs from the unit's dword `+0x74C`², `0x0030BCB0(unit, target, 0)` is 0 (the
relationship class from `0x0030AB40` is above 1) and `0x0030BCD0(unit)` is not (for such a unit, bit `0x4` of the stats
record's first dword)³, the target's id is stored in `+0x74C`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003285BB`-`0x003285CD` |
| ² | `0x003285CF`-`0x003285D8` |
| ³ | `0x003285DA`-`0x003285F6` |
| ⁴ | `0x00328612`-`0x00328615` |

</details>

On that path the line goes to `0x0016D6A0` again, or for the first time when the `out+4` dword was -1, unless the unit's
qword `+0x708` is non-null with a negative word `+4`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003285F8`-`0x0032860D` |

</details>

### Line states

| State | Meaning |
|---:|---|
| `1`, `2` | shown; `0x0028F9E0` answers 1 for these two |
| `3` | closing; `0x00290B70` turns 2 into 3, and `0x00290B90(unit)` does so for every line from the unit |
| `5` | dead; `0x00290BE0` gives every line of the `+0x10F10` chain state 5 at `+0x850`, clears its `+0x842` bit `0x2` and sets its `+0x83C` to 0 (`0x003F5030`, entered at `0x00290BF6` when the chain is not empty; next line `+0x868`) |

Group 6 of the pump frees the dead lines (`0x00291B90`, through `0x00273B40`) and steps the rest (`0x003F6100`, which runs
`0x003F5CB0` per line).

The functions that keep and draw the lines:

| Function | Does |
|---|---|
| `0x003F5070(list)` | run by `0x00290C00`: gives state 5 to every line whose either end no longer resolves (`0x003588B0`), clearing `+0x842` bit `0x2` and `+0x83C` |
| `0x00270F50(out, points, n)` | the curve through a line's points, for the line set-up `0x003F6370`, which passes three points (the two ends and one raised between them) and stores the count, 33, at `+0x7E0`. It runs `0x00270F60` with s = 16, which clears the work block `0x0209A770` and keeps s at `0x0209A76C`; `0x00275CA0` stores the points relative to the first and adds a mirrored point (2a - b) beyond each end; `0x00275570` samples a uniform cubic B-spline (weights / 6), s points a segment, ends pinned, and returns (n - 1) x s + 1 |
| `0x003F62D0(line)` | run by the line step `0x003F5CB0`: rebuilds the packet header for the `+0x7E0` points (`0x003F65C0`) and the points' brightness and alpha (`0x003F6A10`), from the fractions `+0x824` and `+0x828` and the hold `+0x846` against 15 x `0x01DFE0B4` |
| `0x003F5100(list, arg)` | draws the lines with `+0x842` bit `0x2`, sorted by the distance from the camera `0x02AED5F0` to their midpoint (`+0x888`; tree links `+0x870`, `+0x878`, `+0x880`), walking the tree with `0x003F6960` |
| `0x003F5430(line)` | draws one line: a ribbon of quads through its points, 0.15 to each side (`0x003F6130`, `0x003F6200`), with the `targetline_p` cell its kind `+0x840` gives (`0x002713B0`); while `+0x824` is below 1 it adds the six-vertex end piece from `0x01EFF3E0` (`0x003F6690`, `0x003F6850`) |
| `0x003F5390`, `0x003F67C0` | write the GS state records of the line pass (the template at `0x02064AB0`, then TEST_1 `0x53001` and ALPHA_1) through `0x002712E0` |

`0x002713B0(kind)` turns a line or mark kind into its palette cell: 1 gives 1, 2 gives 5, 4 gives 3 and any
other 0.

### What is drawn

The frame's UI step `0x00252A70` is one scope named "display UI" (`0x001EB150` opens, `0x001EB110` closes)
around the scene bracket `0x001FBD80(1)` to `0x001FBE50`. Inside it runs `0x0017FC50`, adds 2 over the frame-rate
value `0x01DFE0B4`, as an unsigned whole number, to the counter `0x0208F574`, and then runs four inner scopes¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00252A74`-`0x00252B35` |

</details>

- "display UI : data transfer": `0x0039BDA0`, `0x00365990` and `0x0024A710(1)`;
- "display UI : battle": the HUD draw `0x0028EAB0` with the word `0x01E0C2AC`;
- "display UI : menu": the widget pass `0x002450B0` on `[0x0208EA28]` and, while `0x00357780` answers 0, on
  `[0x0208EA40]`;
- "display UI : effects": `0x003BBB60`.

The HUD draw `0x0028EAB0`, run from the frame's UI step `0x00252A70` with the word `0x01E0C2AC`, draws the target rings
whenever the ring list `+0x10F00` is not empty¹; with an empty list it clears the current ring
`+0x10EF0`². The lines and the `+0x10F20` and `+0x10F40` marks are drawn only when all of
these hold³:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028C590`, `0x0028EBA5` |
| ² | `0x0028EB9C` |
| ³ | `0x0028EC7A`-`0x0028ED3B` |

</details>

- the options record exists¹ and Target Lines is on (`0x002DDE00`, dword 1 bit `0x400000`,
  [Game settings](../Saving-Loading-And-Settings/game-settings.md));
- the word has bit `0x1`;
- flag bit `0x1` is clear.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DE040` |

</details>

The selection marker is drawn after them¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028C970`, `0x0028EDC9` |

</details>

### The draw pass

`0x0028EAB0` runs in this order:

| Step | What happens | Where in the code |
|---|---|---|
| 0 | It asks `0x00254560(4)` and then `0x002E1030`. When both answer non-zero it draws nothing: it only runs the seven calls that close the pass (`0x001FBE50`, `0x001EB110`, the marker "Gaussian Filter", `0x0017FD70`, `0x001EB110`, the marker "display UI 2" and `0x001FBD80(1)`) and returns. | `0x0028EADE`-`0x0028EB2B` |
| 1 | `0x003F1220` points a packet record at a 32 KB stack buffer, and `0x003F12D0` empties two depth lists that collect sprites placed in the world; the second gets bit `0x1` of its `+0x18`. `0x003F1520` empties the screen-space list, and two short packets go out first: `0x00271450` and `0x00271010(1)`, then `0x00271450`, `0x00271720` and `0x00271010(1)`. | `0x0028EB44`-`0x0028EB84` |
| 2 | It draws the rings, the part `0x003F8C70(+0xA0)` unless `0x00236760` answers non-zero, the world-object part when `+0x7C70` is set, and the `+0x10F30` marks when the word has bit `0x8`. Before `0x003FA600` it loads the ring picture into `+0x10F50` when that is still empty.<br>• `0x003FA570(a, owner, c, part)` walks the part's list at `+0x2490` by each element's `+0x278` and calls `0x003FB3E0(a, c, part, element)` for each; when the part's word `+0x2498` is not 0 it then hands the label `+0x24B0` to `0x003F14D0(owner, label)`. | `0x0028C590`<br>`0x003FA570`, `0x003FA600`<br>`0x003F7200`<br>`0x0024A5A0`, `0x0028EC15`-`0x0028EC32`<br>`0x003FA58A`-`0x003FA5BD`<br>`0x003FA5BF`-`0x003FA5D3` |
| 3 | With the conditions above it draws the lines, the `+0x10F20` marks and the `+0x10F40` marks. Before the lines it sends `0x00271450`, `0x003F5390` and `0x00270FF0` on its packet record, and the same three on a second record at the start of the line draw; the lines are drawn only when `+0x10F10` is set and the `+0x10F20` marks only when that pointer is set. | `0x003F5100`<br>`0x003F2CF0`<br>`0x003F3260`<br>`0x0028ECB2`-`0x0028ED3B` |
| 4 | After the "Gaussian Filter" and "display UI 2" markers it draws the part at `+0x10F80` (`0x002C62B0`, the overhead gauges on [Battle menu](battle-menu.md)) when the word has bit `0x4`, and the selection marker. |   |
| 5 | Last, `0x003F0170` draws both depth lists and `0x003F1530` the screen-space list, with `0x0016D6A0(0)` between them. | `0x0028EDCE`-`0x0028EDEB` |

| Function | Does |
|---|---|
| `0x003F0170(list)` | projects each sprite (`0x002720F0`, the view `0x02AEDDB0`) to its depth `+0xC8`, keeps those in front with screen x and y inside (0, 4096), storing the depth negated at `+0xC8` for the sort (`0x003F01E3`-`0x003F0219`), sorts them by depth (`0x003F19D0`; links `+0xB0`, `+0xB8`, `+0xC0`) and draws them in order through `0x003F1A60`; the next sprite is at `+0xD0`. A list with bit `0x1` of its `+0x18` set draws without the depth test (TEST_1 `0x1001`), any other with it (`0x53001`) (`0x003F0290`-`0x003F02AF`); the first list uses the test, the second, which has the bit, does not |
| `0x003F1A60(sprite, batch)` | draws one sprite at alpha `0x80`; with `+0xEA` bit `0x1` it first takes the sprite's position less the point `0x02AED5F0` and the direction `0x003CBFA0` gives for `0x02AED560`, and draws nothing when their dot product is 0 or less (`0x003F1A9F`-`0x003F1ADB`). With that bit the alpha also drops when the camera looks at the sprite from behind the focus unit (`0x003590D0`, a dot product below -0.9, eased over distances 1 to 20): the alpha is 128 x the larger of `(1 + dot) / 0.1` and `(d - 1) / 19`, the second held to 0..1, where d is the length `0x002703F0` gives for that direction and the dot product is taken between the two normalised vectors, the first one now from the focus unit's position (`0x002E9D10`) (`0x003F1AF3`-`0x003F1BC3`). It closes the open batch when it holds 24 sprites or the sprite's picture `+0xE0` or palette word `+0xE8` differs from the batch's (`0x003F1BD4`-`0x003F1C6A`), and opens one when none is open: for a picture whose format field `+0x38 & 0x3F00` is `0x1400` it first sends the picture's TEX0 t as `((t & ~0x2C00000) \| 0x1300000) + ((w * 4) << 37)`, w being the palette word (`0x003F1C90`-`0x003F1D6C`). It copies the sprite's `0xB0` bytes into the batch (`0x00271290`), sets the copy's alpha `+0x4C` to `(a * alpha) >> 7`, runs `0x003F0610` on it and counts it (`0x003F1E21`-`0x003F1E60`) |
| `0x003F0610(batch, sprite)` | computes the four corners and the texture rectangle; the kind `+0xF0` picks the picture: -1 `chain_item` (1024 x 1024), -2 `targetline_p`, -3 `chainflash` (1024 x 512), any other the picture at `+0xE0` |
| `0x003F1530(list)` | the screen-space list: projects each entry (from the list's `+0x40`, next at `+0xF8`) unless `+0xEC` bit `0x1` is set, drops it when its projected depth is below 0 (`0x003F1707`-`0x003F171A`) or its rectangle misses the test box (`0x00249EE0`), sorts by depth `+0x120` (`0x003F1940`; links `+0x108`, `+0x110`, `+0x118`) and draws each with `0x002B0280`; `0x003BBB60` also calls it |
| `0x003F0040(list)` | gives the next sprite of a list, or 0 when the count `+0xC` has reached the capacity `+8`. The sprite is the `0x100`-byte record at base `+0` + `0x100` x count, and the count is raised. It starts with `+0x0C` = 1.0, a zero-angle rotation at `+0x60` to `+0x6C` (cos, sin, -sin, cos), `+0x80` = 0, the 16 bytes of `0x01EF93F0` at `+0x10` and at `+0x70`, `+0xEC` = -1 and the kind `+0xF0` = 0 (`0x003F0044`-`0x003F00D4`) |
| `0x003FAB60(..., list, picture, a, b, c, d, ..., type)` | makes one such sprite (`0x003F0040(list)`; no sprite gives 0): `a` at `+0x00`, `c` at `+0x10` and `d` at `+0x40`. For a `type` below 4 the kind `+0xF0` is -1 and `+0x30` takes 16-byte entry `type` of `0x00D11EE0`; for 4 and 5 the kind is -3 with entry `type - 4` of `0x00D11F20`; otherwise the kind is 0 with `b` at `+0x30`. It writes the picture's TEX0 `+0x30` with a palette offset at `+0x20` and register 6 at `+0x28`, sets `+0xEA` bit `0x1`, keeps the picture at `+0xE0` and links the sprite (`0x003F1290`). It also runs `0x003F1230(sprite, turn)` with its tenth argument and then stores its eighth, a float, at `+0x0C` (`0x003FAC4B`-`0x003FAC62`), after `a` has filled `+0x00` to `+0x0F` (`0x003FAB9D`); stores its ninth, a float f, as -f, f, f, -f at `+0x50` to `+0x5C` (`0x003FAC69`-`0x003FACB5`); stores its thirteenth, a word, at `+0xE8` (`0x003FACC1`); and sets `+0xEC` to the sum of its eleventh and twelfth arguments m and n for kind 0 and to 0 for the other two kinds (`0x003FAC01`-`0x003FAC04`, `0x003FAC2E`). The palette offset in `+0x20` is `((n + 2 * m) * 2) << 37`, added to the picture's TEX0 (`0x003FAC5F`-`0x003FAC8F`). `0x003FB3E0` (`0x003FB648`), from `0x003FA570`, calls it |
| `0x003F12E0(sprite, picture, code, frame)` | binds a sprite to a picture cell found through the picture header's tables (`+0x40`, `+0x42`, `+0x44`): the picture at `+0xE0`, the texture rectangle (`0x00271140`) at `+0x30`-`+0x3C`. `0x003F1430` adds a frame offset; the selection marker's `0x0028D260` and `0x0028D460` use it |

`0x00271140(out, cell, texture word)` gives a cell's texture rectangle as four floats. The width tw is 2 to
the power of bits 26-29 of the texture word and the height th 2 to the power of bits 30-33¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027114F`-`0x00271164` |

</details>

| Float | Value |
|---|---|
| `out + 0x0` | the low 12 bits of the cell's dword `+4`, over tw |
| `out + 0x4` | bits 12-23 of that dword, over th |
| `out + 0x8` | the cell's word `+0`, over tw |
| `out + 0xC` | the cell's word `+2`, over th |

`0x002711E0` takes a fourth argument n and insets the rectangle. Before the four floats are formed, the two
12-bit fields each lose n and the two words each gain the signed n shifted right by one bit¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002711F8`-`0x00271283` |

</details>

`0x003F1530`¹ and the widget draw `0x00247AE0`² take their projection from
`0x008626C0(m, f, sx, sy, ox, oy, z0, z1, n, far)`. It multiplies³ a perspective matrix of focal length `f`
(`m00 = m11 = f`, `m23 = 1`, `m33 = 0`) by a screen matrix with the scales `sx`, `sy`, the offsets `ox`, `oy` and the
depth terms below, then transposes the product:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F15B4` |
| ² | `0x00247B84`, `0x00247C32` |
| ³ | `0x00217150` |

</details>

```python
k = (z1 - z0) / (far - n)
m22 = n x far x k
m23 = (z0 x far - z1 x n) / (far - n)
```

### The target ring

`0x00290370(unit, other, style)` asks for the ring¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00290370`-`0x002903C8` |

</details>

- with `other` set it moves the selection marker to the unit instead¹;
- otherwise it stores the unit at `+0x10F6C`, 0 at `+0x10F70` and the style at `+0x10F72`, and sets flag bit `0x8`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028CA40` |

</details>

Its caller `0x002BF0E0` (thunk `0x002BE080`) picks the style from what the unit is:

| Unit | Style | Colour index (`0x00916010`) |
|---|---:|---:|
| kind 2: a unit that `0x00273710` passes | `3` | `0` |
| one of the four party members (`0x00273880`) | `1` | `0` |
| actor class 1, 2 or 7 (`0x00263C20`); for kind 6 class 1 or 2 only | `2` | `1` |
| actor class 3 | `0` | `4` |
| anything else | `1` | `0` |

`0x002BF0E0(kind, unit)` ends every arm by storing the unit through `0x0035C070`. Kind 1 closes the rings first:
`0x00290990`, `0x0035C070(0)` and `0x003C53E0(0)`¹. Kind 2 does the same when `0x00273710` refuses the
unit, and otherwise asks for style 3². Any other kind but 6 closes the rings the same way when
`0x00273710` refuses, and otherwise takes the style of the table³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF201`-`0x002BF220` |
| ² | `0x002BF19B`-`0x002BF1D1` |
| ³ | `0x002BF106`-`0x002BF157` |

</details>

Kind 6 makes neither the `0x00273710` test nor the party test. It takes the style from the actor class alone, 2 for
class 1 or 2, 0 for class 3 and 1 for any other, class 7 among them, and gives 1 where the other kinds give 0 as the
second argument of `0x00290370(unit, flag, style)`, which is what sends the unit to the selection marker¹. After `0x00290370` every style arm calls `0x003C5400(0, unit)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF15F`-`0x002BF199` |
| ² | `0x002BF1D5`-`0x002BF1EB` |

</details>

### Building and closing rings

Group 3 of the pump calls `0x002917E0(manager, unit, 0, style)` while bit `0x8` is set:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It clears bit `0x8`. A current ring below state 3 is kept for the same unit, or turned to the new unit with state 1, the new colour and a faster spin, `+0xD44` + 0.314 x `0x01DFE0BC`, capped at 0.419 x `0x01DFE0BC`.<br>• The turn zeroes the 16 bytes from `+0xD54` before it sets the state, keeps only bit `0x40` of `+0xD4C`, rebuilds the colour block `+0xBB0` with the style's colour index, the byte `0x00916010[style]` (4, 0, 1 for styles 0, 1, 2), keeps that index at `+0xD7C` and clears `+0xD78`.<br>• When the ring held another unit it also copies `+0xD1C` to `+0xD18`, takes `+0xD14` from `0x00272F30(unit)`, sets bit `0x2` of `+0xD4C`, clears `+0xD38` and `+0xD24`, and copies the vector `+0xC70` to `+0xC80` and `+0xC90` to `+0xCA0`. | `0x0029188E`-`0x002918DD`<br>`0x00271650`<br>`0x0029183A`-`0x002918A1`<br>`0x002918E5`-`0x0029193E` |
| 2 | Otherwise the old rings fade when there is at most one; with more, bit `0x8` is set again for the next frame. | `0x00291954`-`0x00291975` |
| 3 | It takes `0xD80` bytes from the pool, or sets bit `0x8` again when the pool is full. | `0x00291B5F` |
| 4 | It zeroes the block, keeps it as the manager's current ring `+0x10EF0`, sets state 1 and the unit, and takes the ring picture: the manager's `+0x10F50`, loaded once from the name at `0x01E0C1E0`, kept at the ring's `+0xD00` and, when `0x00181540` answers 0 for it, bound through `0x00181250` and `0x00181000`.<br>• It converts the picture's sprite into texture coordinates. A third argument of 1 sets `+0xD48` to `0x6040003` and of 2 to `0x6040004`, both with bit `0x40` of `+0xD4C` and `+0xD50` = 1; any other leaves `+0xD50` at 0. | `0x0024A5A0`<br>`0x002919A8`-`0x00291A5E`<br>`0x00291A8F`<br>`0x00291A94`-`0x00291AC7` |
| 5 | It writes the draw packets with the style's colour index, sets `+0xD14` to `0x00272F30(unit)`, `+0xD18` to a tenth of that and the spin `+0xD44` to 0.419 x `0x01DFE0BC`, and appends the ring (`+0xD70` next, `+0xD68` previous); the first ring becomes the list head `+0x10F00`. | `0x0028C620`, `0x00291ADB`<br>`0x00291AE0`-`0x00291B0F`<br>`0x00291B17`-`0x00291B56` |

Each pump `0x0028C4C0` steps every ring¹ and `0x0028D1C0` frees the rings in state 5².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028BB50` |
| ² | `0x0028FA50` |

</details>

`0x003F0170` sends nothing when no sprite of the list is kept¹. Otherwise, after the registers, it sends one
`0xA0`-byte block for the sprites that follow: the view `0x02AEDDB0`², the matrix `0x02AEDE70` at `+0x40`³, four floats 2047.0 at `+0x80` and four 1.0 at `+0x90`⁴. The first of those 1.0 is
replaced by the answer of `0x00254A00` when `0x002DDC50` answers non-zero and `0x00180150` answers 0⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F024E` |
| ² | `0x00202C70` |
| ³ | `0x00202D50` |
| ⁴ | `0x003F03A6`-`0x003F045E` |
| ⁵ | `0x003F03F1`-`0x003F042D` |

</details>

From the same block it fills three globals: `0x02B5F1D0` and `0x02B5F1E0` through `0x00202B70` with the block and its
`+0x40` and `+0x50`, and the float `0x02B5F1F0` = the answer of `0x00229DE0` x the block's `+0x90`¹. It then walks the sorted tree in order - the link `+0xB0` first, the sprite itself, then
`+0xB8`, going back up through `+0xC0` - handing each sprite to `0x003F1A60`, and closes the batch left open at the end².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F0468`-`0x003F0499` |
| ² | `0x003F0520`-`0x003F05E6` |

</details>

`0x0028C4F0(list)` closes rings: those in states 0, 1 and 5 become 5, those in state 4 are left, and the others start
the fade, state 3. `0x0028C560` puts every ring in state 5 and `0x0028C850` counts them.

| Closer | Also |
|---|---|
| `0x00290990` | fades every ring, clears the current one and fades the selection marker (`0x0028C940`) |
| `0x002909F0` | the same, then kills and frees every ring (`0x0028C560`, `0x0028D1C0`) |
| `0x00290B10` | fades every ring and marks a fading current ring with `+0xD4C` bit `0x8` |

`0x0028C590(ring)` walks the ring list by `+0xD70`¹. For each ring with `+0xD4C` bit `0x1` it
sets up a local `0x40`-byte draw state with `0x00271450` and `0x002714A0`, hands it the ring's block `+0xBA0` with
`0x00272390(state, block, 4)` and runs `0x00271080` and `0x00270FF0` on it² before the draw below.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028C600`-`0x0028C60A` |
| ² | `0x0028C5A0`-`0x0028C5E3` |

</details>

A ring is two halves of six segments. `0x0028C590` draws each ring with `+0xD4C` bit `0x1`:

| Function | Does |
|---|---|
| `0x0028D030(ring)` | for a ring with `+0xD50` = 1: copies the six 13-record segments of each half (`+0x000`, `+0x5D0`) through the VIF writer, after `0x003F3010` puts the view `0x02AEDDB0` and the camera `0x02AED5F0` into each half's matrix block (`+0x4E0`, `+0xAB0`) |
| `0x0028D980(ring)` | for other rings: the same with 10-record segments, through the sprite batcher too, binding `targetline_p` at the cell `+0xD7C` + 2 x `+0xD78`; `0x0028DC00` draws each segment |
| `0x0028C620(ring, rect, colour)` | builds the ring's packets. For a ring with `+0xD50` = 1 the half blocks are `+0x4E0` and `+0xAB0` and the six segments come from `0x003F26F0(ring, ring + 0x5D0, 6, ...)` with the word `+0xD48` and the bytes `+0xD4A` and `+0xD4B`; for any other ring the blocks are `+0x3C0` and `+0x990` and the segments come from `0x003F2A70(ring, ring + 0x5D0, 6, 0x20)` (`0x0028C640`-`0x0028C6B0`). Both blocks are filled by `0x003F2F20` with the rectangle; the second then gets `+0xB4` = 0.21 and `+0xBC` = 0.2 (and again the 127.0, 127.0, 127.0 and 0 of `+0xC0` to `+0xCC`), and the first `+0xCC` = 0 (`0x0028C6B5`-`0x0028C70B`). The ring keeps the rectangle's r0 at `+0xC40` and r2 at `+0xC48`, with `+0xC44` = `r1 / 2 - r1 / 10` and `+0xC4C` = `r1 / 2 + r3 + r1 / 10`, and copies the four floats `+0xB0` to `+0xBC` of the first block to `+0xC50` and of the second to `+0xC60` (`0x0028C715`-`0x0028C7D5`). It hands `0x00271650(ring + 0xBB0, +0xD00, 0, colour, 1)` to `0x002716C0(ring + 0xBA0)`, sets `+0xD78` = 0 and `+0xD7C` = the colour, and hands `0x00271530(ring + 0xBF0, 1, 0)` to `0x002716C0(ring + 0xBE0)` (`0x0028C7DB`-`0x0028C83E`) |
| `0x003F2F20(block, rect)` | fills one half's matrix block from a texture rectangle (r0, r1, r2, r3). It writes the VIF words `+0x00` = `0x13000000`, `+0x04` and `+0x08` = `0x10000000`, `+0x0C` = `0x6C0D8000`, `+0xE0` and `+0xE8` = `0x13000000`, `+0xEC` = `0x17000000` and `+0xE4` = `(0x02EBB7A0 \| 0xA0000007) >> 3`, the address `0x02EBB7A0` (`0x003F2F20`-`0x003F2F90`). The four floats from `+0xA0` are 2047.5 and the three from `+0xC0` 127.0, with `+0xCC` = 0. The rectangle gives `+0xB0` = `r0 / 2`, `+0xB4` = `r1 / 5`, `+0xB8` = `r2 + r0 / 2` and `+0xBC` = `r1 / 2 + r3 - r1 / 5` (`0x003F2F96`-`0x003F3005`) |
| `0x003F26F0(segments, out, n, ...)`, `0x003F2A70(segments, out, n, ...)` | build `n` segments round the circle, 360 / `n` degrees each, as 13-record (`0xD0`) or 10-record (`0xA0`) packets, and copy them out (`0x00271290`); `0x0028C620` uses both |
| `0x003F5260(block)` | the same matrix copy for `0x003FBA80`'s block (`0x003FBDC2`): the 64-byte view `0x02AEDDB0` to `+0x10` (`0x00202C70`) and the 16-byte camera `0x02AED5F0` to `+0x50` (`0x00202C90`); `0x003F3010` writes them to `+0x50` and `+0x90` |
| `0x003F5BE0(block)` | writes the VU1 chunk around `0x003FBA80`'s block (`0x003FBD52`) for the record count `n` in `+0x5C`: three `0x10000000` and an UNPACK header for `n + 5` records, a GIF tag with A+D and two PRIM records (`0x5B`, `0x5C`), a GIF tag with end-of-packet, NLOOP `4n + 2` and the registers ST, RGBAQ, XYZF2 (`0x412`), and after the `n` records FLUSHA and MSCNT (`0x17000000`); it returns the chunk's length |
| `0x0028CF80(ring, v)` | the pulse `0x0028BB50` runs: for `+0xD50` = 1 it writes sin(2 pi / (2 x `+0xD48`)) x v into `+0xA0` of each `0xD0` segment (`0x003F3050`), otherwise v into `+0x80` of each `0xA0` segment (`0x003F25D0`) |

A pickup element's trail is four records of `0x90` bytes from the element's `+0x00`: the position at `+0x00`, a
quaternion at `+0x10`, the trail points from `+0x20`, 16 bytes each, and their count at `+0x80`.

`0x003FBE90(element, position)` starts the four records¹. For each one:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003FBEF0`-`0x003FC127` |

</details>

- it clears the point count `+0x80`¹;
- it draws three angles, each `rand()` mod 360 degrees, and builds a rotation from them with `0x00203170`,
  `0x00202E90`, `0x00202F00` and `0x00202F70`²;
- it turns the vector (x, y, 0.5), with x and y the floats at `0x01EF93F0` and `0x01EF93F4` (both 0.0 in the file;
  `0x003FBFDA`-`0x003FC00D`), by that rotation³ and stores the argument position plus the turned
  vector at the record's `+0x00`⁴;
- it draws three more angles the same way and stores the quaternion of that second rotation at the record's
  `+0x10`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003FBEF0` |
| ² | `0x003FBEF4`-`0x003FBFD5` |
| ³ | `0x00202B70` |
| ⁴ | `0x00202B10`, `0x003FC00D`-`0x003FC024` |
| ⁵ | `0x00270B40`, `0x003FC029`-`0x003FC116` |

</details>

So each record starts half a unit from the position in a random direction, with a random orientation, and one
call makes 24 draws.

`0x003FBA80(record, picture, owner, list, fade, level)` draws one trail record. It takes a sprite from the list¹; with no sprite it draws nothing². On the sprite:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F0040` |
| ² | `0x003FBAB5`-`0x003FBAC0` |

</details>

- the position is the record's `+0x00`, the kind `+0xF0` is -2, the size floats at `+0x50` are -0.5, 0.5, 0.5
  and -0.5, and the picture goes to `+0xE0`¹;
- the texture rectangle at `+0x30` to `+0x3C` is a cell of the picture, inset by 4²;
- the level picks the colour and the palette number p: level 1 colour `0x91`, 2 `0x92`, 3 `0x93`, any other
  `0x90`³, with p = 1 for levels 2 and 3 and 0 otherwise⁴;
- red, green and blue go to `+0x40`, `+0x44` and `+0x48` and alpha x `fade` to `+0x4C`⁵;
- the TEX0 value at `+0x20` is the picture's `+0x30` plus (2p + 12) shifted left by 37, and `+0xEC` is p + 3
 ⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003FBAE6`-`0x003FBB88`, `0x003FBC50` |
| ² | `0x002711E0`, `0x003FBB01`-`0x003FBB59` |
| ³ | `0x002DD7E0` |
| ⁴ | `0x003FBB94`-`0x003FBBDA` |
| ⁵ | `0x003FBBEF`-`0x003FBC28` |
| ⁶ | `0x003FBBE7`, `0x003FBC19`-`0x003FBC4A` |

</details>

It links the sprite to the owner with `0x003F1290`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003FBC5A` |

</details>

When the record's point count `+0x80` is not 0, `0x003FBA80` also draws the trail as one strip:

- its local block holds the colour as three floats, the count + 1, the record's position with alpha x `fade`,
  and the points from the record's `+0x20`¹;
- the first point's alpha is alpha x 127 / 128 less one step, the step being that value over the count, and each
  later point is one step lower, down to 0 at the last; `fade` is then applied to each²;
- `0x003F5BE0` wraps the block in its VU1 chunk³;
- `0x003F5290` writes the matrix block from the four floats `0x00271140` gives for a second cell of the picture,
  f0 to f3⁴: `+0x60` and `+0x68` get f0 x 0.5 + f2, `+0x64` gets f1 x 0.5 + f3 and
  `+0x6C` gets f3⁵;
- the same call sets `+0x70`, `+0x74` and `+0x78` of the block to 0.15, `+0x7C` to 1.0, `+0x80` to `+0x8C` to
  2047.5, and fixed dwords at `+0x00` to `+0x0C` and `+0x90` to `+0x9C`⁶; of these the dword at `+0x94` is not an immediate but the low 32 bits of the address
  `0x02EBB798` with bits `0xA0000007` set, shifted right by 3⁷;
- it binds the picture with unit 3 and the palette p⁸, fills the matrix block⁹, and
  sends the 10-record matrix block and then the chunk through the draw state¹⁰.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003FBC5F`-`0x003FBD2E` |
| ² | `0x003FBCC7`-`0x003FBD4B` |
| ³ | `0x003FBD4D`-`0x003FBD52` |
| ⁴ | `0x003FBD57`-`0x003FBD8F` |
| ⁵ | `0x003F52DC`-`0x003F5316` |
| ⁶ | `0x003F5298`-`0x003F52D2`, `0x003F5319`-`0x003F535D` |
| ⁷ | `0x003F5319`-`0x003F532E` |
| ⁸ | `0x002715A0` |
| ⁹ | `0x003F5260` |
| ¹⁰ | `0x00271450`, `0x003F5CA0`, `0x002714A0`, `0x00271290`, `0x00271080`, `0x00270FF0`; `0x003FBD94`-`0x003FBE32` |

</details>

### The selection marker

The `0x80`-byte marker at `+0x7EA0` keeps two slots. `0x0028CA40(marker, unit)` starts it on a unit's position¹, or on a new unit fades the old slot out and starts the other. Group 16 of the
pump runs `0x0028C870` on it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E7F70` |

</details>

The pump¹ moves the fade word `+0x76` by 32 / `0x01DFE0B4` a frame: down to 0 while bit `0x1` of `+0x74` is
set, up to `0x80` otherwise². It turns the angle `+0x70` by 10 x `0x01DFE0BC` degrees a frame and
keeps it in 0 to 2 pi, adding 2 pi below 0 and taking 2 pi off at 2 pi or above³. It then runs
`0x0028CD80` on the marker and `0x0028CE90` on each of the two slots at `+0x30` and `+0x50`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028C870` |
| ² | `0x0028C87A`-`0x0028C8AD` |
| ³ | `0x0028C8B1`-`0x0028C902` |
| ⁴ | `0x0028C907`-`0x0028C928` |

</details>

`0x0028CD80` does nothing while bit `0x1` of the marker's word `+0x28` is clear¹. Otherwise, while bit `0x2`
is clear, it sets that bit when the unit `+0x24` no longer resolves²; when it does, it sets bit `0x4` when
the unit's actor class, the low four bits of its byte `+0x0E`³, is 1 or 2 and clears it otherwise⁴, and takes its position again into `+0x10`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028CD8D` |
| ² | `0x00273780` |
| ³ | `0x00263C20` |
| ⁴ | `0x00273750` |
| ⁵ | `0x0028CD95`-`0x0028CDEF` |

</details>

It then moves the fade byte `+0x2A` by 32 / `0x01DFE0B4`: up to `0x80`, or with bit `0x2` set down, and below 0 it
clears bit `0x1` and stops there¹. It adds `0.125 * [0x01DFE0BC]` to the float `+0x20` up to 1.0
and `0x10` to the dword `+0x2C` up to `0x100`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028CDFA`-`0x0028CE3B` |
| ² | `0x0028CE3E`-`0x0028CE86` |

</details>

The first call of `0x0028CA40`, while bit `0x1` of the marker's `+0x28` is clear, zeroes its first `0x30` bytes, keeps
the unit at `+0x24`, takes the position from `0x002E7F70`, copies it to `+0x10`¹, and sets bit `0x1`,
`+0x20` = 1.0 and `+0x2B` = `0x80`². A request for the unit at `+0x24` only clears bit `0x2` of
`+0x28` and of the open slot marking that unit, so a fade out stops³. Another unit first runs
`0x0028DFD0`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00202C90` |
| ² | `0x0028CA57`-`0x0028CAA2` |
| ³ | `0x0028CAA8`-`0x0028CAEA` |
| ⁴ | `0x0028CAEB` |

</details>

Both the first call and another unit then start a new slot¹; only the same-unit request
returns without one.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028CAA6`, `0x0028CAF0` |

</details>

A new slot sets bit `0x2` on every open slot not yet fading¹. The slot is picked by bit `0x2`
of the word `+0x74`, which is flipped each time, so the slots at `+0x30` and `+0x50` take turns². Its `0x20` bytes are zeroed and it starts with flag bit `0x1`, the unit at `+0x18` and the
byte `+0x12` = `0x80`³. A unit that `0x003588B0` does not
resolve keeps the zeroed position⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028CAF5`-`0x0028CB1D` |
| ² | `0x0028CB1F`-`0x0028CB42` |
| ³ | `0x0028CB4A`-`0x0028CB62` |
| ⁴ | `0x0028CA7D`, `0x0028CB6E` |

</details>

`0x002E7F70(unit, out)` returns 0 for a null unit, a null context `+0xC0` or a context whose first dword is -1.
Otherwise it returns 1, and writes the position through `0x003E5510(record, out)` only when the context's first word is
not `0xFFFF` and the record's dword `+0x284` is not 0; in those two cases it returns 1 with `out` untouched¹, so the marker keeps the zeroed position there too.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E7F74`-`0x002E7FBF` |

</details>

`0x002E9A90(handle, out)` zeroes x, y and z when the handle does not resolve¹, the unit has no context
`+0xC0` or the context's first dword is -1; it leaves them as they were when the context's first word is `0xFFFF` or
the record's dword `+0x284` is 0; otherwise `0x003E4E90(record, out)`, a jump to `0x003E5810`, writes them. w is 1.0 on
every path².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003588B0` |
| ² | `0x002E9A99`-`0x002E9AF7` |

</details>

`0x003E5510(record, out)` copies the three floats at `+0x120` of the section the model block `+0x400` names in its word
`+2`, sets w to 1.0, and turns the result by the frame `0x003E5FA0(record, 0)` gives, through `0x0046D0C0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E552B`-`0x003E558C` |

</details>

`0x0028D460(slot, marker, list, sprites, scale, fade, turn)` draws one slot's three sprites, and nothing when bit `0x1`
of the slot's `+0x14` is clear. Its alpha is A = the marker's word `+0x76` x the slot's byte `+0x13` / 128 x `fade` /
256; an A of 0 draws nothing¹. Its brightness is B = 128 + (`0x0028CD10`(the marker's angle
`+0x70`) x the slot's word `+0x10` >> 8)².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028D475`-`0x0028D4A7` |
| ² | `0x0028D59F`-`0x0028D5E3` |

</details>

When the slot's words `+0x10` and `+0x16` are equal it draws once, at the marker's angle with the track read at time
`+0x10`. When they differ it draws three times with `A / 2`: draw j reads the track at `+0x10 - 16 + 8 * j` and uses
the angle `a - 2 * d + j * d`, a being the marker's angle and d half of 10 x `0x01DFE0BC` degrees, in radians¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028D513`-`0x0028D59B`, `0x0028D7E3`-`0x0028D808` |

</details>

Each draw reads the track¹, giving a value v and the two words at `+0x04` and `+0x06` of its output. The
three sprites (`0x003F0040`; the function stops when the list is used up) take the slot's position², `+0x0C`
= -1.0, the word at `+0x06` x B / 128 on all three colour channels and the word at `+0x04` x A / 128 x B / 128 as
alpha, each held to 255³. They are bound with `0x003F1430` to the cell `0x0035D480` answers, code
`0x600`, with bit `0x8` of the slot's `+0x14` as the last argument.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028CB90` |
| ² | `0x00202C90` |
| ³ | `0x0028D610`-`0x0028D6C3` |

</details>

The sprite's rectangle `+0x50` starts as the cell's size (the two 12-bit fields of the cell's dword `+0x04`) with its
corner at (-`0x01E0C458`, -`0x01E0C45C`). It is moved by (k, -k) with `k = (v - 256) * 362 / 65536 * 24`¹ and
scaled by `scale`²³. Sprite i is turned to `a + i * 2.094`, a being the draw's
angle or, when `turn` is below 0, its opposite, brought into -pi to pi⁴, and linked into the list⁵⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00270230` |
| ² | `0x00270880` |
| ³ | `0x0028D6F5`-`0x0028D77D` |
| ⁴ | `0x003F1230` |
| ⁵ | `0x003F1290` |
| ⁶ | `0x0028D782`-`0x0028D7CB` |

</details>

`0x0028C970` draws it with `0x0028D260` and, per slot, `0x0028D8A0`, whose `0x0028D460` draws three sprites 2.094 radians
apart, as above. Both read a colour track at `0x00915FB0` (four keys, `0x0028CB90`) and scale it by `0x0028CD10(angle)`:

```python
0x0028CD10(a) = 0                                            a >= pi = 128 x sin((a / 0.785398) x pi/2)              a <= pi/4 = 128 x sin(pi/2 - ((a - pi/4) / 2.356194) x pi/2)   otherwise
```

`0x0028D8A0` skips a slot without bit `0x1` of its `+0x14`¹. It draws once at scale 1.0 with
alpha `0x100`², and a second time only while the marker angle `+0x70` is below pi: with
`s = sin(angle / pi * pi / 2)`, at scale `1 + s` and alpha `(int)((1 - s) * 256 * w) >> 8`, w being the slot's word
`+0x10`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028D8B4`-`0x0028D8C4` |
| ² | `0x0028D8CA`-`0x0028D8E9` |
| ³ | `0x0028D8EE`-`0x0028D958` |

</details>

### Line marks

| List offset | Size | Built by | From |
|---|---|---|---|
| `+0x10F20` | 2512 | `0x002915C0`, one per unit handle `+0x980` or position `+0x960` | `0x0028E9F0`, called by the line step `0x003F5CB0` (`0x003F5F7D`) |
| `+0x10F40` | 128 | `0x002911D0`, found by unit through `0x003F3580` | `0x0028EA20`, called by the battle menu's `0x0027DC10` |
| `+0x10F30` | 832 | `0x00291010`, only while flag bit `0x800` is set | `0x00290300`, called by `0x0035DAF0` |

`0x0027DC10(actor, unit, action, keep)` asks for a `+0x10F40` mark when `0x0031AB80` reports kind 1, `keep` is 0 and
`0x00273710` passes the unit. It first calls `0x00290CD0(unit)`, which walks the `+0x10F40` marks¹:
every mark whose `+0x6C` is not the unit loses bit `0x1` of `+0x50` and has `+0x6C` set to 0²; a mark that already names the unit is left as it is.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F35A0` |
| ² | `0x003F35A7`-`0x003F35B0` |

</details>

`0x00273710(handle)` passes at once, returning 1, when `0x0031FD20(handle)` answers 0. Otherwise it passes only
when `0x00320CA0(handle, &word)` answers 1 and the status word it fills has no bit of `0x80000003` (KO, Stone
and bit `0x80000000`); else it returns 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00273718`-`0x00273747` |

</details>

`0x002713E0(out, handle)` resolves the handle with `0x003588B0`. For no unit it returns 0 with `out` untouched¹; else it fills `out` with `0x00264510(unit, out)` and returns 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002713EB`-`0x002713F5` |
| ² | `0x00271401`-`0x00271406` |

</details>

`0x00264510` stores 1.0 at `out` `+0xC`¹ and picks the first three floats by the unit's kind, byte
`+3` shifted right by 5. Kind 3 with a `+0xC0` pointer that is not null and whose first dword is not -1 leaves
through `0x002E9CA0(unit, out)`². Any other kind 3 copies `+0x00`, `+0x04` and `+0x08` of
the movement context `+0xB8`³. Kind 1 copies `+0x20`, `+0x24` and `+0x28` of that context⁴. Any other kind gets three zeros⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026451A` |
| ² | `0x00264527`-`0x00264555` |
| ³ | `0x00264570`-`0x00264584` |
| ⁴ | `0x00264592`-`0x002645A7` |
| ⁵ | `0x002645B5`-`0x002645BA` |

</details>

A null unit would get three zeros too, but `0x002713E0` returns 0 before the call for one¹. After the call it returns 1 on every one of these paths, the exit through
`0x002E9CA0` included².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002713F0`-`0x002713F5` |
| ² | `0x00271406` |

</details>

`0x002E9CA0` takes the word at the start of the unit's `+0xC0` block and the record at `[0x022C6F28]` plus `0x740`
for each unit of that word¹. When the word is not `0xFFFF`, the record address is not 0
and the record's dword `+0x284` is not 0, `0x003E5700` copies the 16 bytes at the record's `+0x670` to `out`², and `0x002E9CA0` stores 1.0 at `out` `+0xC` again³. Otherwise it stores only that 1.0
and the first three floats of `out` are not written on those arms⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E9CBE`-`0x002E9CD2` |
| ² | `0x002E9CE4` |
| ³ | `0x002E9CE9` |
| ⁴ | `0x002E9CC5`, `0x002E9CD9`, `0x002E9CE2` |

</details>

The two other arms of `0x002E9CA0` are not reached on this route, because `0x00264510` has excluded them: a null
unit returns with nothing written¹, and a null `+0xC0` pointer or a first dword of -1 stores 1.0
and three zeros².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E9CA3` |
| ² | `0x002E9CF6`-`0x002E9D02` |

</details>

The `+0x10F20` and `+0x10F40` marks:

| Function | Does |
|---|---|
| `0x003F2580(list, mark)` | appends a `+0x10F20` mark (next `+0x9B0`, previous `+0x9B8`); `0x002915C0` uses it and `0x003F2600` |
| `0x003F2600(mark, rect)` | sets a new `+0x10F20` mark: six 10-record segments (`0x003F2A70`), the scale `+0x998` = 1.0, two sprite blocks (`0x003F2F20`) and two label heights, y / 2 - y / 10 and y / 2 + h + y / 10, from the rectangle |
| `0x003F2CF0(list)` | draws each `+0x10F20` mark with `+0x991` bit `0x1`: twelve segments with the picture `+0x988` at the cell its kind `+0x990` gives, the alpha scaled by `+0x998`. It walks the marks by `+0x9B0` (`0x003F2D10`, `0x003F2EF6`); for a drawn mark it starts a draw state (`0x00271450`), passes it the picture with the cell `0x002713B0` gives for the kind (`0x002715A0`), stores the same cell in `0x02B5F1F4`, and copies the view `0x02AEDDB0` to `+0x7D0` and `+0x8C0` (`0x00202C70`) and the camera data `0x02AED5F0` to `+0x810` and `+0x900` (`0x00202C90`) (`0x003F2D27`-`0x003F2DA3`). It then runs twelve segments in two runs of six (`0x003F2DB0`-`0x003F2E42`, `0x003F2E50`-`0x003F2EE6`); segment i is the ten 16-byte records at `+0xA0` x i. For each it runs `0x003F5390` and `0x002714A0`, hands the ten records over with `0x00272390` and runs `0x00271080`; then `0x002714A0` again, copies the fifteen records of `+0x780` to the state's write position (`0x00271290`), multiplies the float `+0xCC` of that copy by `+0x998`, moves the position on by `0xF0` and runs `0x00271080` again. After the twelfth it runs `0x00270FF0` (`0x003F2EF1`) |
| `0x003F3080(mark, on)` | sets or clears `+0x991` bit `0x8`; `0x002907F0` calls it |
| `0x003F1E90(mark)` | the step of one `+0x10F20` mark, which `0x003F24A0(list)` runs down the `+0x9B0` chain. With `+0x991` bit `0x2` it asks `0x002713E0(+0x960, +0x980)`: on 0 it clears `+0x980` and moves state `+0x9C0` 0 to 5 and 1 or 2 to 3, otherwise `+0x964` grows by `(1 - +0x9AC) x 0.5 x 0x00271380(+0x980)` (doubled in state 2). With bit `0x8`, `+0x998` falls by a third per step and at 0 the state becomes 5. State 1 sets bit `0x1` and becomes 2; states 2 and 3 raise `+0x994` by `max(0.002, (1 - +0x994) / 6)` toward 1.0, set `+0x93C` to 100 x and `+0x84C` to 255 x `+0x994`, and raise `+0x9AC` by the same step; with bit `0x4` the pairs `+0x834`/`+0x83C` and `+0x924`/`+0x92C` ease toward `+0x974`/`+0x97C` by a twelfth, otherwise `+0x9AC x +0x9A8` goes to `+0x80` of the twelve `0xA0`-byte segments; when `+0x994` and `+0x9AC` both reach 1.0 the state becomes 4. State 4 eases the same pairs, lowers `+0x994` by `max(0.002, (1 - +0x994) / 5)` to 0, `+0x84C` by 25.4 and `+0x93C` by 25.4 / 1.5 (never above `+0x84C`), and raises `+0x9AC` to at most 2.0 (`0x003F3D80` below once it is there); at `+0x994` = 0 it clears bit `0x1` and sets state 5. It ends by rebuilding `+0x790` from `+0x960` and `+0x880` (`0x00203170`, `0x002030E0`, `0x00202C70`) |
| `0x003F3D80(block, n, s, t)` | builds a scale matrix in a local: the identity (`0x00203170`) with t, s and t put on its diagonal (`0x003F3DB9`-`0x003F3DCA`); it then transforms the vectors `+0x60` and `+0x70` of each of `n` `0xA0`-byte segments from `block`, each in place, with that matrix (`0x00202B70`, `0x003F3DE0`-`0x003F3E0C`); the state-4 step calls it with (mark, 6, 1.0, 1.25) and (mark + 0x3C0, 6, 1.0, 1.25) (`0x003F21CC`, `0x003F21E8`) |
| `0x003F34D0(list, mark)` | appends a `+0x10F40` mark (next `+0x70`, previous `+0x78`); `0x002911D0` uses it and `0x003F3510` |
| `0x003F3510(mark, picture, ...)` | sets a new `+0x10F40` mark: the header `0x00275550(mark, 0x80)`, `+0x60` from `0x00272F30`, then `0x003F3660` binds the picture cell, sets the shown bit `0x1` of `+0x50`, the colour (255, 255, 255, 127) and the scale 0.25 |
| `0x003F30D0(mark)` | the step `0x003F31B0` runs per `+0x10F40` mark: it clears the shown bit when the unit no longer passes `0x002713E0`, fades `+0x4C` in or out by 0.5 x `0x01DFE0BC`, advances the pulse `+0x68` (reset at 0.99) and sets bit `0x2` once faded out |
| `0x003F3260(list)` | draws each `+0x10F40` mark as two sprites 90 degrees apart (`0x003F3710`) at an angle made from the value `0x003F35C0` gives (`0x003F337B`-`0x003F3396`), first a pulsing copy and then the mark |
| `0x003F35C0(mark)` | gives a float, not an angle: it forms the vector from the mark to the camera data `0x02AED5F0` with `0x00203080`, sets its w to 0, normalises it (`0x00202DE0`) and returns its dot product (`0x00202D20`) with the up vector (0, 1, 0) (`0x003F35D3`-`0x003F363A`) |
| `0x003F30A0(list, fn)` | walks a list linked at `+0x70` and calls `fn` for each entry; the teardown `0x0028F2F0` uses it |

The `+0x10F30` marks join two units, a at `+0x2D0` and b at `+0x2D4`:

| Function | Does |
|---|---|
| `0x003F73F0(mark, a, b, rect, picture)` | sets a new mark: the header `0x00275550(mark, 0x340)`, `+0x2EC` bits `0x2` and `0x4` with the units' positions (`0x002713E0` into `+0x280` and `+0x290`), the sprite blocks (`0x003F7CC0`) and state 1 at `+0x2F0` |
| `0x003F7380(list, mark)`, `0x003F73D0(list, a)` | append a mark (next `+0x300`, previous `+0x308`), and find the mark whose unit a is `a` |
| `0x003F7490(list)` | run by `0x00290C00`: state 4 for every mark whose unit a or b no longer resolves (`0x003588B0`) |
| `0x003F6FD0(mark)` | closes a mark for `0x002908C0` and `0x00291010`: state 1 becomes 4, other states except 0 and 4 become 3 |
| `0x00290940(handle)` | drops a unit's marks: with the list present it enters `0x003F7000(list, handle)` (`0x00290953`), which closes every mark whose unit (`+0x2D0`) is the handle: state 1 becomes 4, any state other than 0 and 4 becomes 3 (`0x003F7015`-`0x003F703A`); marks in state 0 or 4 are left; the target-line watcher `0x0035DAF0` calls it (`0x0035DB70`, `0x0035DBEC`) |
| `0x003F77F0(mark)` | when both units are set, a has a party record (`0x002732E0`) whose `+0x5C` is not -1 and `0x002739D0` passes, binds the `targetline_p` cell 4 when `0x0030BEF0` answers above 0 and 1 otherwise (`0x00271650`); otherwise it closes the mark like `0x003F6FD0` |
| `0x003F7BC0(mark)` | eases `+0x2E0` by 0.35 a step toward the gap between the two units, less both radii (`0x002645D0`, plus 1 for b), clamped to 10 and divided by 10: `g = length(+0x290 - +0x280) - (ra + rb + 1)`, `+0x2E0 += (min(max(g, 0), 10) / 10 - +0x2E0) x 0.35` (`0x003F7C52`-`0x003F7C8B`) |
| `0x003F7760(mark)` | turns the orientation `+0x2A0` by 0.35 toward the direction from a to b (`0x00270A10`, `0x00270CF0`) |
| `0x003F7610(mark)`, `0x003F74F0(...)` | build the two halves' matrices from the orientation (`0x00270720`), scaled by `+0x2E0` and raised by a's radius x 1.3, or x 1.2 for the second half, at a's position |
| `0x003F7200(list)` | draws the marks with `+0x2EC` bit `0x1`, farthest from the camera first (distance `+0x328`; links `+0x310`, `+0x318`, `+0x320`), each with `0x003F70F0`, which binds `targetline_p` at the cell `+0x330` + 2 x `+0x32C` and draws both halves as the 35 sprites of the table `0x01EFF4E0` (`0x003F7930`) |

`0x003F7BC0`, `0x003F7760`, `0x003F7610` and `0x003F77F0` are run by group 4's step `0x003F6BB0`.

### The overhead display

The part at `+0x10F80`, `0x1D90` bytes, draws marks over units: a status mark for each unit it lists, a box at
`+0x1B80` and two name boxes. `0x002C63D0`, run by `0x0028FF00`, `0x0028FF80` and `0x00290060`, clears it, links its 96
`0x40`-byte unit entries, headed by the one at `+0`, into the free list `+0x1D60` and sets the fade distances
`+0x1D7C` = 5.0 and `+0x1D80` = 17.0. After it, `0x00290060` sets the part's word `+0x1D78` to `0x80` and bit `0x4` of
its word `+0x1D7A` when `0x002544B0` answers 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00290083`-`0x002900A7` |

</details>

Group 15 of the pump, `0x002C6180`, steps it:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It clears every entry's shown bit (`+0x17` bit `0x1`) and sets the closing bit `0x2` of both name boxes (`+0x19B4`). |   |
| 2 | With `+0x1D7A` bit `0x200` it runs `0x002C8D60`, which calls `0x002C6F70` for each unit of the list `0x0035D500` (`0x0035D510` units), stopping when one returns 0. |   |
| 3 | It steps the box at `+0x1B80` and the name boxes, and fades the whole part `+0x1D78` toward `0x80`, or toward 0 while `+0x1D7A` bit `0x8` is set, by 32 / `[0x01DFE0B4]` a frame. | `0x002C6BE0`<br>`0x002C6B50` |
| 4 | It keeps `0x0028F5B0()` at `+0x1D88`, frees the entries left unshown and copies `0x02092730` to `+0x1D84`. It also clears bit `0x4` and sets bit `0x200` of `+0x1D7A`, so step 2 runs from the next frame on. | `0x002C8DF0`<br>`0x002C6272`-`0x002C6289` |

| Function | Does |
|---|---|
| `0x002C8A20(list, entry)`, `0x002C7620(list, entry)` | append an entry to the list `+0x1D70` (next `+0x18`, previous `+0x20`), and unlink one |
| `0x002C8DF0(part)` | returns every entry whose shown bit is clear to the free list, and clears the `+0x1B80` box's entry `+0x1D30` when it was one of them |
| `0x002C8A60(part, entry)` | gives an entry a name box: the box already showing its unit, else a free one, else the box after the last one used (`+0x1D7A` bit `0x80` flips). A new box is cleared (`0x1C0` bytes, `0x002C8B4D`) and filled by `0x002C8BC0`; a free box that is the one bit `0x80` names also flips the bit (`0x002C8AFD`-`0x002C8B3A`). The box already showing the unit is filled again by `0x002C8BC0` unless `+0x1D84` equals `0x02092730` and bit `0x80` of the entry's byte `+0x17` is clear (`0x002C8B57`-`0x002C8B89`). `0x002C8BC0` writes into the box's text `+0x130` the menu text `0x46D8` (`0x002C8C07`), a `0F <` baseline shift ([Text codes](text-codes.md)) whose two parameter bytes come from the screen-layout value NAOverHeadTextOffsetY v (`0x002C8C22`-`0x002C8C43`): `0x81` with the bit `0x40` of v >> 1, and the low byte of v with bit `0x80` set; and then the display name from `0x00272CE0` (`0x002C8C02`) when bits `0x10` and `0x20` of the entry's byte `+0x17` are both set (`0x002C8BEC`-`0x002C8BF7`), and the name alone otherwise (`0x002C8CB5`). It measures the text (`0x0029CD00`), keeps the width and height at `+0xF4` and `+0xF6` and minus half of each at `+0xF0` and `+0xF2`, and makes `+0x130` the text of the box's context with `0x002B3400(box, text, sheet)`, the sheet being `+0xB0` of the current actor manager slot `0x002640C0()`, or 0 when there is no slot (`0x002C8CBA`-`0x002C8D32`). The unit's id, the entry's `+0x10`, goes to `+0x1B0` with bit `0x1` set and bit `0x2` clear in `+0x1B4` (`0x002C8B93`-`0x002C8BAB`), and `0x002C8A60` returns the box |
| `0x002C6B50(part)` | fades each open name box in, or out while its bit `0x2` is set, by 32 / `[0x01DFE0B4]` a frame up to `0x80`; a box loses bit `0x1` only when a step would take its alpha below 0 (`0x002C6B9E`-`0x002C6BA6`), and one at exactly 0, where the steps 32 and 16 end, is passed over and keeps the bit (`0x002C6B85`-`0x002C6B89`) |
| `0x002C6BE0(part, box)` | the same for the box at `+0x1B80`, also moving its ramps `+0x1BC`, `+0x1BE` and `+0x1D0`; a box faded out drops its entry |
| `0x002C62B0(part, ...)` | the draw: each entry through `0x002C7660`, with bit `0x400` of the script hold mask (`0x002E0FA0`) and the focus unit, then the `+0x1B80` box (`0x002C7F90`) and each open name box at the part's alpha times the box's (`0x003F14D0`) |
| `0x002C7B10(entry, ...)` | the status mark over a unit: the cell `0x300` sprite of the status `+0x16` (`0x003F12E0`) at the alpha `+0x15`. Statuses 4, 9 and 24 pulse in size along the track `0x00916E90`, status 12 turns along `0x00916ED0`; with `+0x17` bit `0x4` it adds the status numbers (`0x002C84E0`) |
| `0x002C84E0(entry, unit, alpha, list, list2, sprites, dx, dy, v, pick, at)` | draws the number beside a status mark, and nothing at alpha 0. The entry's byte `+0x29` gives one digit (its low four bits) when its high four bits are 0, else two: the high four bits and then a 0 (`0x002C854C`-`0x002C8571`). Each digit is a sprite from `sprites` (`0x003F0040`) at the entry's position moved by `v` x 0.02 (`0x002708B0`, `0x00202B10`), with `at` copied to its `+0x10`, linked into `list2` when `pick` is 1 and into `list` otherwise (`0x003F1290`). A digit is the cell (the first cell of the picture's current set + the digit) of the picture `0x0035D460` returns, bound as `0x003F12E0` binds a cell: the picture at `+0xE0`, the palette from the cell's byte `+0x07` at `+0xEC`, the TEX0 with it at `+0x20` and the texture rectangle (`0x00271140`) at `+0x30` to `+0x3C` (`0x002C8634`-`0x002C8725`). Its colour is `0x80` on the three channels and its alpha is `alpha` x the track's word `+0x02` / 128. The track (`0x002C6DC0`, seven keys, read at the entry's time word `+0x2A`) is `0x00916DA0` for the first digit and `0x00916DD8` for the second (`0x002C85DB`-`0x002C85FF`, `0x002C872A`-`0x002C8742`). Digit i of n starts at x = `i * c - (n * c) / 2 + [0x0209E618] + dx` with c the dword `0x01E0CF3C`, and y = the track's byte `+0x01` + `0x01E0CF40` + `dy`, and is as large as the cell (`0x002C8745`-`0x002C87C0`) |
| `0x002C8920(unit, alpha, list, ...)` | queues the cell `0xE00` sprite of the picture `0x0035D460` returns over a unit; `0x002C7660` asks for it for the unit `0x0035BAD0` names when `0x003135C0` and `0x00273460` answer non-zero |
| `0x002C69A0(pos, sprite, cell, alpha, rgba, picture)` | fills a sprite from a picture cell: the position with w = -1, the texture rectangle, the colour bytes with alpha x `rgba.a` / 128, and half the cell's size to each side; `0x002C7F90`, `0x002C8310` and `0x002C8820` use it |
| `0x002C6450(part)` | answers whether the focus unit's entry is drawn at full alpha (entry `+0x14` x `+0x1D78` at least `0x4000`), or, with no entry, whether the part is at `0x80`. `0x0028FA00` jumps to it with the part `[0x0209BE80] + 0x10F80` when that part exists and bit `0x8` of its `+0x1D7A` is clear, and answers 0 otherwise (`0x0028FA00`-`0x0028FA25`); `0x00253C70` (`0x00254120`) and `0x002736B0` (`0x002736CC`) call `0x0028FA00` |

### Keyframe tracks

HUD animations read short tracks of keys. `0x00271AB0(out, keys, count, t)` uses 12-byte keys:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i16` | x | interpolated |
| `+0x02` | `i16` | y | interpolated |
| `+0x04` | `u16` | time | the key's time |
| `+0x06` | `u8` | a | interpolated |
| `+0x07` | `u8` | b | interpolated |
| `+0x08` | `u16` | curve | how the segment that ends at this key moves |
| `+0x0A` | `i16` | w | interpolated into a 32-bit result at `out + 8` |

It finds the segment whose times hold `t`, the last one past the end, and blends by `p`, the fraction of the
segment: curve 1 gives `sin(p x pi/2)`, curve 2 `1 - sin((1 - p) x pi/2)`, any other `p`. Past the last key it keeps
blending along the last segment. A `t` before the first key also takes the last segment, as no segment holds it¹. The segment's curve is that of its end key².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271AD6`-`0x00271B05` |
| ² | `0x00271B24` |

</details>

The search runs i from 1 to count - 1 and takes keys i - 1 and i for the first i with `time[i - 1] <= t < time[i]`¹; with no such i it takes keys count - 2 and count - 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271AE0`-`0x00271AF1`, `0x00271B43` |
| ² | `0x00271B01`-`0x00271B13` |

</details>

The blend works in 256ths: `(int)(sin(p x pi/2) x 256)` for curve 1, `256 - (int)(sin((1 - p) x pi/2) x 256)` for
curve 2 and `((t - t0) << 8) / (t1 - t0)` for any other, then divided by 256¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271B35`-`0x00271BAA`, `0x00271BFE`-`0x00271C0B` |

</details>

x, y, a and b go to `out + 0`, `+2`, `+4` and `+6` as 16-bit values, and w to `out + 8`,
each truncated toward zero, `v = (int)(v0 + (v1 - v0) * f)` with `f = (blend << 4) * (1 / 4096.0)`
(`0x00908E14`; `cvttps2dq` at `0x00271C20` and `0x00271C99`, `0x00271BFE`-`0x00271C9D`).
`0x0028CB90` does the same over 8-byte keys `{i16 value, u8, u8, i16 curve, u16 time}` and blends through `0x002752E0`.
`0x002C6DC0(out, keys, n, t)` does it for the overhead display¹ over 8-byte keys
`{i8, i8, u8 curve, u8, i16 time, i16}`, blending through `0x002752E0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C7F90`, `0x002C84E0` |

</details>

`0x002752E0(out, a, b, r)` does four 32-bit integers at once: out = (int)(a + (b - a) x r / 256), each lane
truncated toward zero¹. The factor is (r << 4) x (1 / 4096.0) from `0x00908E14`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002752E0`-`0x00275314` |

</details>

`0x003FB8F0(out, keys, n, t)`, called twice by `0x003FAF10`¹, does it over 12-byte keys
`{i16, i16 time, i16, i16, i32 curve}`: the first pair of keys with start time <= `t` < end time, else the last
pair; the later key's curve picks the same blends as a 0-256 ratio, and `0x002752E0` blends the three `i16`
values into a word and two bytes at `out`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003FAFE6`, `0x003FB004` |

</details>

### The picture popup and selection marker keys

`0x0028A790` reads the five keys at `0x00915F68` with `0x00271AB0(out, keys, 5, t)`¹, in the 12-byte
layout above, at the entry's time `+0x10`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028A81C`, `0x0028A827` |

</details>

| Key | Time | x | y | a | b | Curve | w |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 8 | 0 | 128 | 0 | 256 |
| 1 | 32 | 0 | -8 | 128 | 128 | 1 | 256 |
| 2 | 128 | 0 | -16 | 128 | 128 | 0 | 256 |
| 3 | 196 | 0 | -24 | 255 | 255 | 0 | 256 |
| 4 | 256 | 0 | -32 | 0 | 128 | 2 | 256 |

`b` goes to the sprite's three colour channels¹. `a` times the alpha factor becomes its alpha². `x` and `y` less half the picture's cell, times `w / 256`, give one corner,
and the same with the whole cell added gives the opposite corner³. `w` is 256 on every key, so
the picture keeps its cell's size.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028A93D`-`0x0028A94D` |
| ² | `0x0028A950`-`0x0028A964` |
| ³ | `0x0028A9B5`-`0x0028AA5A` |

</details>

`0x0028CB90` reads the four 8-byte keys at `0x00915FB0`, for the selection marker:

| Key | Time | Value | First byte | Second byte | Curve |
|---|---|---|---|---|---|
| 0 | 0 | 512 | 128 | 0 | 0 |
| 1 | 64 | 384 | 255 | 128 | 2 |
| 2 | 128 | 256 | 128 | 128 | 1 |
| 3 | 256 | 256 | 128 | 128 | 0 |

### Vector helpers

The HUD parts and the screens around them share a few small vector helpers:

| Function | Does |
|---|---|
| `0x00270550(v)` | the length of the x, y, z lanes; the ring step `0x0028BB50`, the overhead gauges (`0x002C6F70`), the world objects (`0x003F8FE0`) and `0x003F7BC0` among its ten callers |
| `0x00270880(out, v, s)`, `0x002708B0(out, v, s)` | scale all four lanes, or x, y and z keeping w |
| `0x00202DE0(out, v)`, `0x00202C50(out, m, p)` | normalise x, y, z through `0x00216660` and store 0 in w afterwards (`0x00202DF4`), giving all four lanes 0 when the squared length is NaN, infinite or at most 1.1754944e-38; and transform a point through `0x00216FC0`, x · row 0 + y · row 1 + z · row 2 + row 3, with w = 0 |
| `0x00270230(out, rect, dx, dy)` | moves both corners of a rectangle by (dx, dy); the marker sprite `0x0028D460` uses it |
| `0x00270720(out, q)` | the rotation matrix of the quaternion (x, y, z, w) |
| `0x00270B40(out, m)` | the quaternion of a rotation matrix. With a trace of 0 or more, `s = sqrt(trace + 1)`, `w = s * 0.5` and x, y, z are the three differences of opposite elements times `0.5 / s`, so nothing divides by 0 there (`0x00270B71`-`0x00270BCE`). With a negative trace it takes the largest diagonal element i, `s = sqrt(m[i][i] - m[j][j] - m[k][k] + 1)` with j and k the next two axes (`0x009159D8`), and stores `s / 2` in lane i; an s of exactly 0 is not divided by and leaves the other three lanes 0 (`0x00270BE3`-`0x00270CD9`) |
| `0x00270A10(out, dir)` | the orientation facing a direction: pitch -atan2(y, max(abs x, abs z)) and yaw atan2(x, z), each kept in (-pi, pi]; it starts from the identity matrix (`0x00203170`), turns it by the pitch (`0x00202E90`) and then by the yaw (`0x00202F00`), and makes the quaternion of that matrix with `0x00270B40` (`0x00270ACF`-`0x00270B06`) |
| `0x00270CF0(out, a, b, t)` | spherical interpolation from a (t = 0) to b (t of 1 or more), the short way round |
| `0x00270590(out, p, a, b)` | the point nearest `b` on the line through `p` and `a`: it takes the plane of `p`, `a`, `b` (normal `(a - p) x (b - p)`), a second plane through `p` and `a` at right angles to it, and moves `b` along the second plane's normal onto it (`0x002708E0`, a line and plane intersection); `out` is `b` with w = 1 when that line is parallel to the plane. The world objects call it (`0x003F9078`), and `0x003F9720` (`0x003F9C0F`) |
| `0x00270420(out, points, n)`, `0x00270500(lengths, n, d)` | the n - 1 segment lengths of a chain of points; and the fractional segment index at which their running sum reaches d, or -1.0 past the end. `0x005621A0`, which draws the `w_line01` path, uses both |
| `0x002754E0(out, a, b, t)` | `a + (b - a) x t` on four floats; the ring pulse `0x0028BB50` (`0x0028BE05`, `0x0028BE21`, `0x0028C1A5`, `0x0028C2D2`, `0x0028C31B`, `0x0028C356`), group 4's step `0x003F6BB0` (`0x003F6D4B`, `0x003F6EA4`) and the `w_line01` path `0x005621A0` (`0x005624B9`) use it |

### The active log

The active log, procedure `0x002BE4F0` built by `0x002BDCE0` under the field HUD root, shows one battle-log line at a time.
The root `0x00253780` reaches that builder through `0x0035C630`¹, which runs `0x002BDCE0` (through `0x0028E220`),
`0x0028FF80`, the chocobo menu task builder `0x003CA280`, the HUD widget builder `0x003C98E0` and then `0x00290450(1)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002537E6` |

</details>

The root handles messages 1, 12 and 16 and hands any other to `0x005C5230`¹. On message 16 it
runs `0x00280980`, `0x002C8EE0`, `0x0017F770`, `0x0029CF10` and `0x0035C630`, sets the dword `0x020927E8` to 1 and creates its
`0x290`-byte child `0x00252030`². Message 12 acts only when the message's qword `+8` is `0xF`: it
calls `0x0028FB40()` and releases the root³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00253799`-`0x002537B5` |
| ² | `0x002537BF`-`0x00253810` |
| ³ | `0x00245020`, `0x0025381A`-`0x0025382D` |

</details>

The log is built once and lasts the whole run. `0x002BDCE0` does nothing once the help block's `+0x1058` holds the
log¹, and it builds the pane `+0x1080` (`0xF8` bytes, `0x002C0BE0`) and the log, a `0x40C8`-byte heap
block², as the pane's child³. The manager itself is built once, from the start-up
`0x00253970`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BDD20` |
| ² | `0x002BDE78`-`0x002BDE90` |
| ³ | `0x002BDFC8` |
| ⁴ | `0x0022A415` |

</details>

`0x002BDCE0` runs `0x002BE0A0` and then returns 1 at once when the help block's `+0x1058` holds the log¹. Otherwise it builds three widgets with `0x00244F50`. The pane `+0x1080` (`0xF8` bytes,
`0x002C0BE0`) gets `0x00247930(pane, 0xBE)` and bit `0x4` of its `+0xEC`. A second `0xE8`-byte widget `+0x1078`, with
procedure `0x002C0B40`, gets `0x002BEFB0(widget, 8)`, the descriptor `0x002735E0(1)`² and
`0x00247930(widget, 0xBD)`; without it the builder returns 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BDD16`-`0x002BDD2C` |
| ² | `0x00247570` |
| ³ | `0x002BDD31`-`0x002BDE05` |

</details>

The pane's y `+0x9A` is the word `+0x06` of that widget's `[+0x58]` plus the word `0x01E0CE88`. The dword `0x01E0CE90` is
added when `0x004051D0` answers 1 with a 0 in its output, and the dword `0x01E0CE98` when `0x02092730` is not 2 and the
block's `+0x1048` or `+0x10D0` is set or bit `0x8` of its byte `+0x10FA`¹. The log (`0x40C8`
bytes, `0x002BE4F0`) goes to `+0x1058`; without it the builder returns 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BDE0A`-`0x002BDE7F` |

</details>

The log's word `+0x40B0` is 0 and `+0x40B2` is the `+0x1078` widget's y less the pane's. The pane's two heights
`+0xE0` and `+0xE4` are 3 x the dword `0x01E0CDC4`. The y is worked out again the same way, the pane's height `+0x9E`
becomes `+0xE4`, and the log takes the pane's width `+0x9C` and that height¹. The log is linked
under the pane², bit `0x800` of its `+0x40` is cleared when `0x00254A10` answers 0, and the builder returns
1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BDEA0`-`0x002BDFB3` |
| ² | `0x00244960` |
| ³ | `0x002BDFC8`-`0x002BDFE4` |

</details>

The pane's procedure `0x002C0BE0` switches on messages 1 to 22 through the table at `0x002C0ED0`. The construct message 1
runs the pane set-up `0x002BEF70` and `0x002BEFB0(pane, 0)`, takes its rectangle from the words `+0x14` to `+0x1A` of the
message's record when the record's dword `+0x10` is 0, and copies the width to `+0xD8` and `+0xDC` and the height to
`+0xE0` and `+0xE4`. It installs the descriptor `0x002735E0(1)`¹, clears bit `0x4` of `+0xEC` and bit `0x80`
of `+0x40`, and runs `0x00247930(pane, 0xB4)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00247570` |
| ² | `0x002C0C28`-`0x002C0CCB` |

</details>

Message 2 copies the width `+0x9C` and height `+0x9E` to the words `+0x10` and `+0x12` of the sprite at `[[+0x60]]`.
When the size `+0xDC`, `+0xE4` differs from the one kept at `+0xD8`, `+0xE0`, it keeps the new one and starts
`0x00247260(pane, width, height, 0, 4, 100)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0CD7`-`0x002C0D47` |

</details>

Message 3 draws the box. With bit `0x2` of `+0xEC` the alpha `+0x58` of the draw record `[+0x38]` becomes
`(alpha * w) >> 7` with w the word `+0xEA`, and with bit `0x1` the word `+0x5A` becomes `(v * w) >> 7` with w the word
`+0xE8`¹. It then calls `0x00392A00` with the pane's width and height, a second rectangle and
four colours from `0x002DD7E0`: with bit `0x4` the rectangle (0, `0xD6`, 2, `0x18`) and colours `0x58` to `0x5B`;
without it (0, the width but at most `0xD6`, 2, `0x22`) and colours `0x4C` to `0x4F`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0D53`-`0x002C0D8F` |
| ² | `0x002C0D93`-`0x002C0E5E` |

</details>

Message 21 sends message `0x15` with the pane's width and height, sign-extended to two qwords, to the parent `+0x18`
through `0x002753F0`; messages 17 and 22 are passed to the parent unchanged¹. Message 4 returns
0, and every other message goes to the default `0x005C5230`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0E67`-`0x002C0E9E` |
| ² | `0x002C0EA3`-`0x002C0EAD` |

</details>

`0x002BDB60` hides the pane and the log's second pane `+0x1078` with closing runs that do not release them. It does
nothing when `+0x1080` holds no pane¹; otherwise:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BDB66`-`0x002BDB71` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It sets the `+0x40` bit `0x10000` of the pane and of the second pane, each when present, to whether `0x002544B0()` answers 1. | `0x002BDB77`-`0x002BDBC1` |
| 2 | It stops the log's steps itself, setting bit `0x1` of the log's `+0x40B6` when `+0x1058` holds the log. | `0x002BDBC8`-`0x002BDBD4` |
| 3 | It calls `0x00244DD0` on the pane and then on the second pane, a tail jump; `0x00244DD0` returns at once for a null widget. | `0x002BDBE3`<br>`0x002BDBE8`-`0x002BDBF4`<br>`0x00244DD3` |

It sets no `+0x40` bit `0x40` on either, the bit with which the tick walker `0x00244980` tears an active widget down
once its closing run has ended¹. `0x00244F00` sets that bit², as do `0x00241940`, when
the widget's `+0x3C4` bit `0x2` is set³, and `0x002419B0` for the slot-1 confirm window of
[Dialogs](dialogs.md) when `0x0208EA68` holds one and its `+0x7C` bit `0x20` is clear⁴. The
walker's exits are listed in [Widgets](widgets.md). `0x002BDC00` opens the pane again under the main root⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024498C`-`0x002449CB` |
| ² | `0x00244F0A` |
| ³ | `0x00241952`-`0x0024195B` |
| ⁴ | `0x002419C0`-`0x002419E1` |
| ⁵ | `0x002BDC94` |

</details>

`0x0028E110` posts a line through `0x002BDB00` ([Battle log](../Battle-Actions/battle-log.md)), and `0x002BE8D0` files it
as a `0x198`-byte record: the text, `0x180` bytes copied by `0x00254F30`, its colour at `+0x180`, the hold time at
`+0x184`, an in-use bit at `+0x186` and half its height at `+0x187`¹. Records move
between three lists linked through `+0x188` and `+0x190`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029CD00`; `0x002BE995`-`0x002BE9B4` |

</details>

| List | Offset | Holds |
|---|---|---|
| queued | `+0x4098` | posted lines; `0x002BF480` takes the first |
| shown | `+0x40A0` | the line on screen and the one sliding in |
| free | `+0x40A8` | spent records; a new line takes the first, or the oldest queued line's record when the list is empty |

Each tick `0x002BEAC0` steps the log, with the frame base `0x01DFE0B4` as the unit:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | With nothing shown, it shows the first queued line and fades the log in by 16 a tick up to `0x80` (`+0x40B4`). |   |
| 2 | A line slides in by `32 / [0x01DFE0B4]` a tick over `0x100` (`+0x40B8`); when it is in, `0x002BF010` retires the line it replaced. |   |
| 3 | Once the log is fully faded in and no time stop restricts anything, the timer `+0x40BA` counts up to 150 x `[0x01DFE0B4]`. A queued line replaces the shown one when the timer reaches the shown line's hold time. | `0x00226BA0` |
| 4 | With nothing queued, the log fades out once the timer is full, and `0x002BEE00` retires every shown line when the fade reaches 0. |   |

With no spent and no queued record a post is dropped¹. `0x002BF230` draws the log. It reads the
three keys at `0x00916C30` ([Keyframe tracks](#keyframe-tracks)), with t half of `+0x40B8` for the newest line and 128
more for the line it replaces²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BE94D`-`0x002BE966` |
| ² | `0x002BF285`-`0x002BF2FF` |

</details>

| x | y | time | a | b | curve |
|---:|---:|---:|---:|---:|---:|
| -20 | 0 | 0 | 0 | 128 | 0 |
| 0 | 0 | 128 | 128 | 128 | 1 |
| 0 | 20 | 256 | 0 | 128 | 0 |

So a new line comes in from 20 units to the left while it fades in, and the old one drops 20 units while it fades out.
The value a scales the line's `+0x58` and b its `+0x5A`¹, and y gets 2 more².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF304`-`0x002BF366` |
| ² | `0x002BF31E` |

</details>

Message 15 stops the steps (bit `0x1` of `+0x40B6`), and the pane set-up `0x002BEF70` installs the layout record and the
descriptor `0x002735E0(1)` for the log and its pane `0x002C0BE0`.

### The HUD switch

`0x00251F40(n)` shows the HUD for `n` above 0 and hides it otherwise, and does nothing while bits `0x40` and `0x80` of `0x01E0C320`
are both set¹. Among the parts it switches are the minimap², the map overlay page
(`0x002B61B0`, `0x002B6140`; [Map screens](map-screens.md)) and the message windows (`0x0035D1B0`, `0x0035D0E0`;
[Message windows](message-windows.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00251F51` |
| ² | `0x003C5E00`, `0x003C58B0` |

</details>

The show arm runs, in order: `0x0035DAD0`, `0x00290C00`, `0x00290060`, `0x003C5E00`, `0x003CB440`, `0x002B61B0`, `0x0035D1B0` with
the dword `0x020927EC`, `0x00290190(0)`, `0x0035D5B0`, the HP gauge choice (`0x0035D560` or `0x0035D550`), `0x00290030` with the
float 5.0, `0x00290280(1, 1)`, `0x003C9F80` and `0x003BBFA0(2)`¹. The hide arm runs `0x003C8990`,
`0x0035DAC0`, `0x0028FF20`, `0x003C58B0`, `0x002B6140`, `0x0035D5A0`, `0x0035D0E0` with the dword `0x020927EC`, `0x003C9900` and
`0x003BBFA0(0)`². Both arms end by clearing bit `0x80` of `0x020927EC`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00251F5F`-`0x00251FD4` |
| ² | `0x00251FE8`-`0x00252018` |
| ³ | `0x00251FD9`, `0x0025201D` |

</details>

`0x00290030` stores its float at `+0x1D7C`, a fade distance of the overhead display the object `[0x0209BE80]` keeps at
`+0x10F80`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00290030`-`0x00290048` |

</details>

The switch¹, `0x00255330`² and `0x00254AC0`³ also close the widget at `[0x02B47740]`
with `0x003C9900`: when it exists, its `+0x40` bit `0x10000` is set to whether `0x002544B0()` answers 1, then `0x00244DD0` runs.
The switch opens it with `0x003C9F80`⁴: with the widget present it sets `+0x40` bit `0x8000` to whether
`0x002544B0()` (`[0x020927EC]`) answers 1 and runs `0x00246AC0`; without it, `0x003C99D0` creates it (`0x00244F50(0xD8,
0x003C9A30, 0)`) and does the same.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00252011` |
| ² | `0x00255371` |
| ³ | `0x00254B05` |
| ⁴ | `0x00251FCD` |

</details>

That widget's procedure `0x003C9A30` stores the widget at `0x02B47740` when it is created¹ and closes its
child `+0xC8` with `0x003C98A0`²: the child's `+0x7C` becomes `(v & 0x3FF7FF) | 0x4B000800`,
`0x00244DD0` closes it, and bit `0x2` of the widget's `+0xC4` is cleared³; with no child it does nothing⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C9AE3` |
| ² | `0x003C9BA8`, `0x003C9D37` |
| ³ | `0x003C98D1` |
| ⁴ | `0x003C98B0`-`0x003C98B3` |

</details>

`0x003C98E0` builds the widget only while `0x02B47740` is null and returns at once otherwise¹.
The same procedure places that child with
`0x003C9840`²: it copies the words `+0x0C` and `+0x0E` of layout entry 2 (1 when `0x003C5FB0()`
answers 0) of the widget³ to the child's `+0x98` and `+0x9A`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C98E0`-`0x003C98FE` |
| ² | `0x003C9B6D`, `0x003C9CB8` |
| ³ | `0x00394690` |

</details>

On show it also sets bit `0x1` of the word `+0x1D7A` of the part at `+0x10F80`
through `0x00290280(0, v)`: `0x0035D560` gives v = 1 when bit `0x200000` of the options word is set¹ and bit `0x400` of
the script hold mask is clear², and `0x0035D550` gives 0 otherwise. For any
other first argument `0x00290280` stores the low bit of v in bit `0x2` of that word³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DDDC0` |
| ² | `0x002E0FA0` |
| ³ | `0x00290293`-`0x002902C1` |

</details>

Scripts reach it through a word of hide bits, one per verb family:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `maskopen`, `maskclose`, `sethpmenu` and their fast and `mesv` forms set or clear their bit of `0x0215F1AC` with `0x002E1C40` ([verb table](../Scripts-And-Script-Commands/verb-table.md)):<br>• `0x002E1C40` also clears that bit of `0x0215F1B4`.<br>• The fast forms then set the same bit of `0x0215F1B4` with `0x002E1C70(1, bit)`.<br>• `maskopen`, `maskclose`, `sethpmenu`, `sethpmenu_436` and `mesvmaskopen` set it the same way while the skip byte `+0x201` of the script's manager slot is set, which `0x00267310` returns; with that byte clear they end in `0x002E1C40` and the bit of `0x0215F1B4` stays clear. | `0x002E1C5A`-`0x002E1C64`<br>`0x003531CE`, `0x00353A8F`, `0x0035609E`, `0x00355DC9`, `0x00353620`<br>`0x00353DD1`, `0x00354842`, `0x003569C1`, `0x00356416`, `0x00354343` |
| 2 | Each tick `0x002E0940` compares the word with the last one seen. On a change it stores `word != 0` in the byte `0x0215F1A2`, calls `0x00254440(word != 0, b)`, with b = 1 when any bit of `0x0215F1B4` is set, and clears `0x0215F1B4`. It then keeps the word in `0x0215F1B0`. | `0x0215F1B0`<br>`0x002E096D`<br>`0x002E098E` |
| 3 | `0x00254440(a, b)` sets the dword `0x01E0C320`, keeps a at `0x02092744` and b at `0x020927EC`, and jumps to `0x00255330(a)`, which hides the HUD for 1 and otherwise runs the switch with the saved value `[0x020927E8]`. |   |

`0x00254440` sets bit `0x40` of `0x01E0C320` when the low byte of b has bit `0x80` clear. With that bit set it
replaces the whole dword: `0x80` for an a other than 0, 0 for an a of 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00254440`-`0x0025445B` |

</details>

For 1, `0x00255330` hides the HUD unless bits `0x40` and `0x80` of `0x01E0C320` are both set: it runs the hide
calls `0x003C8990`, `0x0035DAC0`, `0x0028FF20`, `0x003C58B0`, `0x002B6140`, `0x0035D5A0`, `0x0035D0E0` with `[0x020927EC]`,
`0x003C9900` and `0x003BBFA0(0)`, and clears bit `0x80` of `0x020927EC`¹. In both cases
`0x00255330` then clears bits `0xC` of the HUD draw word `0x01E0C2AC` and jumps to `0x0017E7D0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00255339`-`0x0025537D` |
| ² | `0x00255387`-`0x00255397` |

</details>

Of the hide calls, `0x0028FF20` does nothing while the qword `[[0x0209BE80]+0x10F80]` is 0¹; else it sets bit `0x8` of word `+0x1D7A` of the part that qword points to², first storing 0 in the part's word `+0x1D78` when `0x002544B0` returns 1³;
the same body is called at `0x00251FF2`, `0x00254AE6` and `0x003C5EED` as well.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028FF2B`-`0x0028FF33` |
| ² | `0x0028FF64` |
| ³ | `0x0028FF35`-`0x0028FF4F` |

</details>

For any other value it runs the switch `0x00251F40` with the saved value `[0x020927E8]` and sets bits `0xC` of
that word¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0025539C`-`0x002553A7` |

</details>

`0x00254480(a, b)`, run by the menu handler `0x00280140`¹, stores the same two words directly: a at
`0x02092744` and b without bit `0x80` at `0x020927EC`, clearing `0x01E0C320` when b has bit `0x80`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002801D5` |

</details>

### Entry points

| Function | Does |
|---|---|
| `0x00254E70` | runs the HUD switch `0x00251F40` with the saved value `[0x020927E8]` |
| `0x00290EB0(hud)` | while `+0x10F90` holds a caption index (not -1): when the `0xE8`-byte widget at `+0x10D20` or `+0x10E08` (chosen by `+0x10F68` bit `0x80`) still exists (`0x00273A20`) it only calls `0x00245020`; otherwise it builds it in place through `0x00245000` (`0x00290F16`, size `0xE8` at `0x00290F11`) with the procedure `0x00290FF0` (`0x00290F0A`), which on message 4 writes 4 to `[+0x38] + 0x5C` and tail-jumps to `0x003F7F50` (`0x00290FFD`), keeps it at `+0x10F88` (`0x00290F1E`), places it at `+0x10F94`/`+0x10F96`, sets its text with `0x003F8030`, sets `+0x10F90` back to -1 and flips bit `0x80` |
| `0x003F8030(widget, n)` | the text `0x002F9860([0x00D11E30 + 16n])` at `+0xC0`; the box is the measured text (`0x0029CD90`) plus 4 |
| `0x003F8250` | the procedure of that list widget. The construct message 1 keeps the bound object of the message at `+0xE0`, runs `0x00247930(widget, 0x65)` and `0x00247570` with entry 6 of `0x002735E0`, clears bit `0x80` of `+0x40` and runs `0x003F8790(widget, 0)` (`0x003F83BA`-`0x003F83F3`). It keeps the count n that answers at `+0x104` and sets the rectangle `+0xE8` to x 0, y `(4 - n) * 18`, width `0xB4`, height `0x50`, copies it to `+0xF0` and `+0xF8`, sets the float `+0x100` to 1.0, and places the widget at x 0, y `[0x01E0C1DC] - 0x5C` with the same width and height (`0x003F83F8`-`0x003F8463`). Message 2 does nothing without a bound object. It runs `0x003F8790(widget, 1)`; when the count changed it sets `+0x100` to 0, copies the rectangle `+0xE8` to `+0xF8` and sets the word `+0xF2` to `(4 - n) * 18`; it keeps the count and then runs `0x003F8140` (`0x003F8351`-`0x003F83B0`). Message 4 copies the bound object's dword `+0x754` to `+0x108` when there is an object, hands the rectangle `+0xE8` to `0x002DD2F0` on the draw record `[+0x38]`, calls `0x002DC290` with the widget's width and height and the pair `0x80000000`, `0x80000000`, and sets the record's float `+0x60` to 0.75 and its word `+0x5A` to `0x80` when `+0x108` is not 0 and to `0x30` when it is (`0x003F82B5`-`0x003F8343`). Messages 14 and 15 return 0 untouched; every other message goes to the default `0x005C5230` (`0x003F8288`-`0x003F829D`) |
| `0x003F8790(widget, mode)` | run by `0x003F8250` (`0x003F8362`, `0x003F83F3`): matches the four children at `+0xC0`-`+0xD8` against the four ids at `[+0xE0] + 0x740`. A child whose id `+0xE0` is still listed moves to that id's slot, sliding to y = (3 - slot) x 0x12 (`0x002468A0`) when the slot changed; any other child is closed (`0x00244F00`); a listed id with no child gets one from `0x003F8640(widget, id, slot)`, opened with `0x00244960` for mode 0 or `0x00246AD0` otherwise. Every child then takes the widest `+0xD0`, and it returns the number of listed ids |
| `0x003F8490(widget)` | finds a free slot among the eight `0xE8`-byte child slots from `+0x000`: it steps the index `+0x750`, wrapping from 7 to 0, and returns the first slot for which `0x00273A20` answers 0, or 0 after eight; `0x003F8640` takes its slot this way (`0x003F8688`) |
| `0x003F8140(widget)` | run by `0x003F8250` on each message 2 (`0x003F83B0`): while `+0x100` is below 1.0 it adds 1/6 (to at most 1.0) and moves the four `i16` at `+0xE8`-`+0xEE` from `+0xF8`-`+0xFE` towards `+0xF0`-`+0xF6` by that fraction |
| `0x002509A0` | `0x0035C880(0xC, 1)`, which clears bits `0x4` and `0x8` of the battle mode register `0x022C83EC` and sets bit `0x1` (`0x002509B6`), then `0x0028E5F0`; run by `0x002678C0` and `0x0026E0D0` while `0x02099DA7` is 0, which then set it to 1 |
| `0x0028E5F0` | sets the battle mode register's bit `0x2` when Escape Mode is armed or is counting up to it (`0x003669D0` answers 2 or 1), and clears it otherwise (`0x0028E5F4`-`0x0028E618`), so a count that was not finished comes back armed; it stops the arming sound (`0x00366990`: only while bit `0x10` of the word `0x022CBE1A` is set; it stops the handle `0x022CBE1C` with `0x002DF0F0(handle, 0)` when `0x002DEE80(handle)` answers non-zero, and clears the bit, `0x00366994`-`0x003669BE`) and closes the widget at `[0x0209C300]` (`0x002970C0`) |
| `0x0028E110(text, kind, colour, arg)` | posts a help message: colour `0x80808080` when no colour is given, two times from `0x002BDB20` (kinds 1-5 from the bytes at `0x0209E610`, else 30 x `0x01DFE0B4`; and 150 x `0x01DFE0B4`), through `0x002BDB00`; called by `0x0035B990` |
| `0x0028E580` | run by `0x00250960(a, b)`, which first calls `0x0035C880(1, 0)` and, when the battle mode register has bit `0x2`, `0x0035C880(0, 4)`, and then jumps here with its two arguments (`0x0025096E`-`0x0025099B`): builds the status display orders once (`0x0035D5C0`, which runs `0x00273BA0` and sets bit `0x200` of `0x022C83E8`), arms Escape Mode at once when the battle mode register (`0x0035C6F0`) has bit `0x2` and bit `0x400` of the script hold mask (`0x002E0FA0`) is clear (`0x00366960`), runs `0x00366950`, and resets the four member cells: `0x00296540(cell, i)` clears `0x20` bytes and sets byte 0 to i, byte 1 and `+0x13` to `0xFF` and the word `+0x04` to `0xFFFF` |
| `0x0028E900` | resets the help block (`0x002BE050`: `0x002BEED0`, then `0x00290990`, `0x0035C070(0)`, `0x003C53E0(0)` and a jump to `0x0028E240`) |
| `0x002BEED0(block)` | the help block's reset: clears bits `0x3` of the word `+0x103E` and the qword `+0x1030`, closes the rings (`0x00290990`), stores no unit (`0x0035C070(0)`) and calls `0x003C53E0(0)` (`0x002BEEDF`-`0x002BEF0A`); then runs `0x002BEA40` on the part `+0xAC0`, closes the widgets at `+0x1070` and `+0x1068` with `0x00244F00` when they exist and clears both pointers, and clears the qword `+0x1050` (`0x002BEF0F`-`0x002BEF50`) |
| `0x002BDB00(block, a, b, c, d)` | passes its call on to `0x002BE8D0` with the object at the block's `+0x1058` in place of the block, a 0 put in as the fourth argument and its own fourth and fifth moved to fifth and sixth (`0x002BDB00`-`0x002BDB17`) |
| `0x0028FEA0(kind, value)` | closes the help window (`0x002BE020`), then through `0x002BE1A0` and `0x002BE300` opens the target information window for `value` at the block's `+0x1030` (`0x002C0F30`, procedure `0x002C0870`), keeping the one held when its `+0x280` bit `0x1` is clear and its `+0x288` already equals `value` (`0x002BE37D`, `0x002BE3A3`); called only by `0x0027B880`, with kind 4 (`0x0027BA8B`) |
| `0x00290C60`, `0x00290C80` | write the target information window held at the block's `+0x1030`: its dword `+0x298` (`0x002BE27C`), or its word `+0x294` with its `+0x280` bit `0x20` (`0x002BE23C`-`0x002BE24B`); with no window held they store the value at the block's `+0x1040`, or at `+0x103C` with `+0x103E` bit `0x2` (`0x002BE283`, `0x002BE253`-`0x002BE25B`); called by `0x0027B880`, and `0x00290C80` also by `0x002778C0` (`0x00278AA4`) |
| `0x002E1BB0(v)` | the verb `setgaugehidestatus` (`0x3D4`): `0x004087E0` sets bit `0x100000` of `+0x40` of the gauge window `[0x02B62D80] + 0xC0` for v = 2 and clears it for 0 and 1, unless bit `0x2` of the gauge's `+0xC8` is set; it is the bit `setmeswinhidestatus` sets on a message window |
| `0x00473B30(actor)` | `0x00290840` of the actor's handle (`0x003589B0`): with the manager present and `+0x10F68` bit `0x20` clear, copies bit `0x100` of `+0x842` of the line that starts at the handle into bit `0x20`, and returns bit `0x20` (1 without a manager); the poll `0x00352350` of `tutorial_sync_targetinfolinearrive` (`0x3A3`, `0x3A4`) is true while it returns 0 |
| `0x00290190` | forwards to the return stub `0x0016D6A0` and does nothing; the HUD switch calls it with 0 (`0x00251F8A`) |

`0x0028E240` does nothing without the object `[0x0209BE80]` or while bit `0x40` of its byte `+0x10F68` is set. Otherwise
it ends in `0x002BDC00` on the object's `+0x8FA0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028E244`-`0x0028E279` |

</details>

`0x002BDC00(block)` shows the battle log's two panes again, the block's qwords `+0x1080` and `+0x1078`, and does nothing
while `+0x1080` is null. It gives them the draw priorities `0xBE` and `0xBD`, sets bit `0x8000` of each pane's `+0x40`
when `0x002544B0()` answers 1, clears bit `0x1` of the log's `+0x40B6` so that its steps run again, and opens both panes
with `0x00246AC0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BDC09`-`0x002BDC94` |

</details>

The Escape Mode register and arming are on [Escape](../Controls-And-Input/escape.md).

## Layouts

<details>
<summary>Show the memory layouts</summary>

### The field marker

The field marker is the `0xF8`-byte widget kept at `0x022C83E0` with procedure `0x0035C160` (State below); every field
past the header but `+0xF0` is set only by its construct message, so it draws nothing.

The construct message 1 also places the widget: `+0x98` = 0 for x and y, the width `+0x9C` from `0x01E0C1D8` and the
height `+0x9E` from `0x01E0C1DC`; it clears the byte `+0xC8` and the dword `+0xEC` and runs `0x00247930(widget, 0xDC)` and
`0x00247950(widget, 1)`¹. Message 12 clears the qword `+0xF0` and message 18 does nothing, both
returning 0; any message but 1, 4, 12 and 18 goes to the default `0x005C5230`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035C370`-`0x0035C3C5` |
| ² | `0x0035C186`-`0x0035C1B8` |

</details>

`FieldMarker` (`0xF8` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x0035C160` |
| `+0xC0` | `i16` | state | the marker's draw state: the draw message 4 runs only for states 2-5 (`0x0035C1BD`-`0x0035C1CA`); states 2, 4 and 5 set the colour bytes `+0x90`-`+0x92` of the draw record [`+0x38`] to the pulse 96 + 32 x sin(frame x pi / 30) (`0x0035C1D0`-`0x0035C22D`), state 3 holds `+0x90` at `0x80` and sets `+0x91` and `+0x92` to the pulse (`0x0035C364`, `0x0035C227`-`0x0035C22D`). The construct message 1 sets it to 0 (`0x0035C3AB`); no other instruction writes it |
| `+0xC2` | `u8[2]` | pad0C2 | read and written by no function; nothing fixes its width |
| `+0xC4` | `u32` | helpOpen | set while the marker holds the help block's rings open: `0x0035C080` closes them with `0x00290990` only when it is non-zero and then clears it (`0x0035C090`, `0x0035C0A5`); `0x0035C100` fades them with `0x00290B10` and clears it (`0x0035C11E`). The construct message 1 sets it to 0 (`0x0035C3B2`); no instruction sets it non-zero. With a widget `0x0035C080` then calls `0x003C53E0`(0); with or without one it runs `0x0028E900` and jumps to `0x0028E8B0` (`0x0035C0AF`-`0x0035C0BF`). `0x0035C100`(v) does nothing without a widget; it fades and clears without testing `+0xC4`, and calls `0x003C53E0`(0) when v is not 0 (`0x0035C106`-`0x0035C133`) |
| `+0xC8` | `char[32]` | label | the label text the marker draws: the draw message passes its address to `0x002B3400` as the text of the draw context (`0x0035C2C4`) and `0x002D8650` draws it (`0x0035C34D`); the construct message 1 stores 0 in its first byte (`0x0035C397`), an empty label. The next field bounds it at 32 bytes |
| `+0xE8` | `i16` | labelWidth | the label's width: the draw message scales it by the depth factor 0.5 + 0.5 x (depth - `0x100000`) / 3145728 (depth clamped to `0x100000`-`0x400000`) and draws the label at x - width / 2 (`0x0035C2DC`-`0x0035C341`) |
| `+0xEA` | `i16` | labelHeight | the label's height: scaled by the same depth factor; the label is drawn at y - height, above the projected point (`0x0035C2F2`-`0x0035C330`) |
| `+0xEC` | `u32` | unit | the handle of the unit the label follows: the draw message skips when `0x002EA230`(handle) answers non-zero (`0x0035C233`), otherwise takes the unit's position (`0x002E9A90`, `0x0035C246`) and projects it through the view `0x02AEDDB0` (`0x00249110`, `0x0035C270`), and draws nothing when the projected depth is `0x1000000` or more (`0x0035C28C`). The construct message 1 sets it to 0 (`0x0035C3A5`) |
| `+0xF0` | `u64` | cleared0F0 | set to 0 by the command message 12 (`0x0035C1B1`); read by no instruction |

### The field-effect icon

The field-effect icon is the `0xD8`-byte widget kept at `0x02B47740` with procedure `0x003C9A30` that the HUD switch
opens; it shows the icon of the first field effect in force.

`FieldEffectIcon` (`0xD8` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x003C9A30` |
| `+0xC0` | `u8` | effect | the field effect in force: each tick (message 2) takes the first of bits `0x1`-`0x40` of the field-effect flags `0x022C314C` (`0x0031A8E0`) in the table `0x00D11710` as 0-6, or 7 for no effect, and stores it here (`0x003C9BD8`-`0x003C9C02`); the construct message sets it and `+0xC1` to 7 with one word store of `0x707` (`0x003C9AF1`). Read by no instruction: the tick uses the value it has just computed |
| `+0xC1` | `u8` | iconEffect | the field effect whose icon is loaded or being loaded: the tick stores the current effect here when it differs from the icon child's `+0xC0` and is not 7, and the child is idle (its `+0xC1` is 0) or in state 3-4 (`0x003C9D28`, `0x003C9D46`); `0x003C9950` requests the picture kind 7, id `0x0E` + this value (`0x003C997B`); once the picture has loaded the tick gives it to the child's `+0xC0` (`0x003C9C33`, `0x003C9C43`) |
| `+0xC2` | `u8[2]` | pad0C2 | read and written by no function; nothing fixes its width |
| `+0xC4` | `u32` | flags | bit `0x1`: the widget is open, set by message 19 (forward run finished, `0x003C9BBF`), cleared by message 15 (closing begins, `0x003C9D75`); bit `0x2`: the icon child is open, set by the tick (`0x003C9CAE`), cleared by `0x003C98A0` when it closes the child (`0x003C98D1`); bit `0x4`: a new icon is wanted, set by the tick (`0x003C9D25`, `0x003C9D43`), cleared once the child is opened with it (`0x003C9CBD`); bit `0x8`: the picture request is in flight, set by `0x003C9950` (`0x003C99AF`), cleared by message 16 (a resource batch has loaded, `0x003C9B2A`). The construct message sets it to 0 (`0x003C9AFF`) |
| `+0xC8` | `void*` | iconChild | the icon widget, `0xC8` bytes with procedure `0x003C95C0`, built by the construct message (`0x00244F50` at `0x003C9B0C`, stored at `0x003C9B11`); placed by `0x003C9840` (`0x003C9846`, `0x003C986E`), closed by `0x003C98A0` (`0x003C98A9`, `0x003C98C5`), opened by the tick (`0x00246AD0`, `0x003C9CA2`) and released by message 18 unless it is open (`0x003C9D8E`-`0x003C9DAA`); its own bytes follow the struct |
| `+0xD0` | `void*` | pictureBuffer | the loaded icon picture: `0x003C9950` frees the previous buffer (`0x003697F0`, `0x003C9967`) and keeps the new request's `+0x08` (`0x003C99C0`); `0x003C9E50` copies 2h rows of w bytes from it into the battle_4_c image and frees it (`0x003C9E58`, `0x003C9F52`, `0x003C9F6D`); message 18 frees it (`0x003C9DB1`, `0x003C9DC2`); the construct message sets it to 0 (`0x003C9B05`) |

The icon child's procedure `0x003C95C0` keeps three bytes: the picture frame `+0xC0`, the state `+0xC1` and a tick count
`+0xC2`. The construct message 1 takes its rectangle from layout entry 4 of the resource at `[0x0209AC30] + 0x10`¹, runs `0x00247930(widget, 0x64)` and `0x00394700(widget, 3)`, and starts with frame 7, state 0 and count 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002432B0` |
| ² | `0x003C97B4`-`0x003C9827` |

</details>

Message 14 sets state 2 with a count of 10¹; message 15 sets frame 7 and state 5 with a count of 3². Every other message but 1, 2 and 3 goes to the default `0x005C5230`³;
message 3 sets the alpha words `+0x58` and `+0x5A` of its draw record `[+0x38]` from the state and the count⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C9611` |
| ² | `0x003C95F9`-`0x003C9604` |
| ³ | `0x003C95EC`-`0x003C95F4` |
| ⁴ | `0x003C9622`-`0x003C96F4` |

</details>

Message 2 counts down, and only while `0x001EDEC0` answers non-zero for the dword `+0xB4` and the count is not 0. When
the count reaches 0 the state and the count are replaced from two byte tables indexed by the old state, `0x00D11720` and
`0x00D11728`: 1 goes to 2 for 10 ticks, 2 to 3 for 12, 3 to 4 for 12, 4 back to 3 for 12, 5 to 6 for 5, and 6 to 0¹. So states 3 and 4 take turns until another message arrives.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C9701`-`0x003C9755` |

</details>

On entering state 3 the byte `+0xC3` is 1 and on entering state 4 it is 0. The child's sprite then shows the frame
`+0xC0` plus 7 for 1 and the frame `+0xC0` for 0: the frame goes to the word `+0x0A` of the sprite at `[[+0x60]]` and
byte 7 of that frame's 8-byte entry in the sprite's table `+0x20` goes to its byte `+0x39`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C975B`-`0x003C97A9` |

</details>

### The manager part at +0xA0

These bytes sit in the part at `+0xA0` of the manager `[0x0209BE80]` (The manager object above); the offset is from the start of the part.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x52A8` | `u8[8]` | pad52A8 | between the pointer +0x52A0 and the pointer +0x52B0 (manager +0x5348-+0x534F); read and written by no function; nothing fixes its width |

### The manager part at +0x57E0

These bytes sit in the pickup part at `+0x57E0` of the manager; the offsets are from the start of the part.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x24A4` | `u8[12]` | pad24A4 | after the counter words +0x24A0/+0x24A2 and before the screen-label node at +0x24B0 (manager +0x7C84-+0x7C8F); read and written by no function; nothing fixes its width |
| `+0x26A0` | `u8[7]` | pad26A0 | after the two image handles +0x2690/+0x2698 and before the six low-nibble bytes +0x26A7 (manager +0x7E80-+0x7E86); read and written by no function; nothing fixes its width |

### The manager part at +0x8FA0

This field sits in the help-message part at `+0x8FA0` of the manager; the offset is from the start of the part.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0xBC` | `u8[4]` | headerBC | the last four bytes of the help-message screen's widget header (manager +0x905C-+0x905F), past the header's rate +0xB8; read and written by no function; nothing fixes its width |

### The manager part at +0xA0D0

This field sits in the part at `+0xA0D0` of the manager, whose two `0x110`-byte elements start at its `+0x000`; the offset is from the start of the part.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x220` | `u8[8]` | boundBase | the start of the block the two 0x110 elements are bound to: 0x003F7E80 passes this + 0x220 as the second qword of each element's construct message (0x003F7EAA, 0x003F7EB1), the element keeps it as its bound object (0x003F83C6) and reads it at +0x740, which is this + 0x960 (0x003F8820), and +0x754, which is this + 0x974 (0x003F82BF). These eight bytes themselves are read and written by no function; nothing fixes their width |

### The selection marker's slots

The selection marker keeps two `0x20`-byte slots at its `+0x30` (The selection marker above). A new unit starts the slot that bit `0x2` of the marker's `+0x74` names and flips that bit, so the next unit takes the other slot¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028CB1F`-`0x0028CB66` |

</details>

`SelectionMarkerSlot` (`0x20` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `f32[4]` | position | the unit's position in the world, x, y, z and 1.0: `0x002E7F70` writes it from the unit's model (`0x003E5510`) when the slot starts (`0x0028CB70`-`0x0028CB77`) and on every update while the unit's handle still resolves and the slot is not fading out (`0x0028CEE3`-`0x0028CEFE`); each of the slot's three sprites copies it as its own position (`0x0028D665`-`0x0028D66B`) |
| `+0x10` | `i16` | growth | the slot's growth in 256ths: 0 when the slot starts (`0x0028CB52`), 16 more on every update up to 256 (`0x0028CF4D`-`0x0028CF67`). The draw reads it as the time into the colour track `0x00915FB0` and scales the sprites' brightness by it (`0x0028D4AD`, `0x0028D5D3`-`0x0028D610`), and scales the alpha of the second, widening pass by it (`0x0028D911`-`0x0028D94B`) |
| `+0x12` | `u8` | unobservedByte012 | set to `0x80` when the slot starts (`0x0028CB62`), as the marker's own byte `+0x2B` is when the marker starts (`0x0028CAA2`); read by no function |
| `+0x13` | `u8` | alpha | the slot's alpha, 0 to 128: 0 when the slot starts (`0x0028CB52`); each update adds 32 / [`0x01DFE0B4`] up to 128 while flag bit `0x2` is clear, and takes the same away while it is set, freeing the slot (flag bit `0x1` cleared) when it would fall below 0 (`0x0028CF03`-`0x0028CF4A`). The draw multiplies the marker's fade `+0x76` by it over 128 (`0x0028D488`-`0x0028D497`) |
| `+0x14` | `u16` | flags0014 | bit `0x1`: the slot is in use (set at `0x0028CB5A`, cleared when the alpha runs out at `0x0028CF29`); bit `0x2`: the slot fades out, set when the unit's handle no longer resolves (`0x00273780` at `0x0028CEAC`-`0x0028CEC4`) or when the marker as a whole fades out (`0x0028C940`, from `0x00290990` and `0x002909F0`) or moves to another unit (`0x0028CB00`-`0x0028CB11`); bit `0x8`: `0x00273750` answers that the unit's class nibble is 1 or 2 (`0x0028CECE`-`0x0028CEEA`), passed to the sprite binder `0x003F1430` (`0x0028D6CA`-`0x0028D6F0`) |
| `+0x16` | `i16` | lastGrowth | the growth `+0x10` before the last update (`0x0028CF56`). While it differs from `+0x10` the slot is still widening and the draw draws three rings of the three sprites at half alpha; once they are equal it draws one (`0x0028D513`-`0x0028D59B`) |
| `+0x18` | `u32` | unit | the handle of the unit the slot marks, from `0x0028CA40`'s second argument (`0x0028CB5F`); the update resolves it (`0x0028CEA9`, `0x0028CECE`, `0x0028CEE3`) and `0x0028CA40` compares it with a new request (`0x0028CAC9`) |
| `+0x1C` | `u8[4]` | pad01C | zeroed when the slot starts by the qword store `0x0028CB56`, which also covers `+0x18`; read and written by no other function; nothing fixes its width |

### The level-up popups

The part at `+0x7FB0` holds six `0x110`-byte records, one per unit whose level went up (`0x002905D0`, Its parts above). The first `0xF0` bytes of a record become the popup widget the pump `0x00296860` builds in place.

`0x00296860(records, n)` does nothing for an n of 0 or less. For a record whose claim dword `+0xF0` is set it builds a
widget only when `0x00273A20(record)` answers 0, that is while the record has no live widget¹:
`0x00245000(record, 0xF0, 0x00299D10, block)` with the queue entry at the cursor and the dword `+0xF4` in the block,
opened at once with `0x00246AC0`². The entry is then cleared and the cursor word `+0x104` moves
on, wrapping at 3; `+0xF0` is cleared when the entry under the new cursor is 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00296897`-`0x002968AA` |
| ² | `0x002968AC`-`0x002968E6` |
| ³ | `0x002968EB`-`0x00296909` |

</details>

The claim and the widget are separate. `0x002966E0(records, n, unit handle, value)` first looks for a record of the
unit, a live widget over it or a claim for it¹, and adds the value to its queue unless one of the three
cells holds it already². It does not set the claim again. A value added after the pump has
dropped the claim therefore waits until the record is claimed anew.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00299A30` |
| ² | `0x00296712`-`0x00296765` |

</details>

For a unit without a record it claims the first unclaimed one with no live widget, else the first unclaimed one, and
with all six claimed it does nothing¹. Every level-up queues the same value, 1, so a second
level-up while one is waiting adds nothing.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029676A`-`0x00296839` |

</details>

`LevelUpBlink` (`0x110` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header) when the pump `0x00296860` builds the record's `0xF0`-byte widget in place with procedure `0x00299D10` (`0x002968B5`-`0x002968DE`) |
| `+0x0C0` | `i32` | life | the frames the popup stays: 30 x [`0x01DFE0B4`] when built (`0x00299F3E`-`0x00299F52`); each update while the widget's state nibble `+0x7C` is 3 and flag bit `0x2` is clear takes one away, and at 0 or below sets flag bit `0x2` and asks for the close `0x00244F00` (`0x0029A063`-`0x0029A092`) |
| `+0x0C4` | `u32` | liveKey00C4 | the handle of the unit the popup is over: the construct message's second argument (`0x00299F35`-`0x00299F38`), which the pump passes from the record's key `+0xF4` (`0x002968CA`-`0x002968D9`); each update resolves it (`0x00299FC9`-`0x00299FCF`) and `0x00299A30` matches a live record by it (`0x00299A71`) |
| `+0x0C8` | `u32` | queuedValue | the construct message's first argument (`0x00299F2C`-`0x00299F2F`), the value the pump takes from the queue (`0x002968C5`); `0x002905D0` only ever queues 1 (`0x002905F6`); read by no function |
| `+0x0CC` | `f32` | fade | the popup's opacity, 0 to 1: 1.0 when built (`0x00299F22`); each update adds [`0x01DFE0BC`] / 6 up to 1.0 while flag bit `0x1` is set and takes it away down to 0 while it is clear (`0x0029A003`-`0x0029A059`); the draw scales the alpha `+0x58` of the widget's draw record `+0x38` by it (`0x00299D72`, `0x00299E65`, `0x00299ECE`-`0x00299EDD`) |
| `+0x0D0` | `f32[4]` | position | the unit's position, x, y, z and 1.0, which `0x002E9A90` writes from the unit's model (`0x003E5810`, 1.0 at `0x002E9AE2`) on each update while the handle resolves (`0x00299FE2`-`0x00299FEF`); the draw projects it through the view `0x02AEDDB0` (`0x00249080` at `0x00299D91`-`0x00299DBA`) and centres the popup on the screen point (`0x00299E35`-`0x00299E5D`). The draw shows the popup only while that point is on screen: depth `0xFFFFFF` or less, x from -s to [`0x01E0C1D8`] / `0x00183280`() + s and y from -s to [`0x01E0C1DC`] + s, with s the larger of the layout's width and height (`0x00299DA5`-`0x00299E2F`); otherwise it sets the alpha `+0x58` to 0 and leaves bit `0x8` as it is (`0x00299EED`) |
| `+0x0E0` | `void*` | layout | the popup's layout, record 0 of MRP unit 4 at [`0x0209AC30`] + `0x20` (`0x0035D3F0`) built by `0x002432B0` with the widget as parent (`0x00299F58`-`0x00299F6F`); its width `+0x08` and height `+0x0A` go to the header's `+0x9C` and `+0x9E` (`0x00299F76`-`0x00299F88`) and centre the drawn popup (`0x00299D8A`-`0x00299DB2`, `0x00299E35`-`0x00299E4B`) |
| `+0x0E8` | `u32` | flags | bit `0x1`: the unit is present, set when built (`0x00299F1B`) and cleared when the handle no longer resolves (`0x00299FD9`), which turns the fade `+0xCC` downward; bit `0x2`: finished, set by the close message 15 (`0x00299D5F`) or when `+0xC0` runs out (`0x0029A081`), and stops the count; bit `0x4`: running, set when built, needed for the fade and the count (`0x00299FF4`-`0x00299FFD`) and for any draw (`0x00299D6B`-`0x00299D85`), and a draw with the bit clear sets the alpha `+0x58` to 0 and clears bit `0x8`, so the next draw with it set is a first draw again (`0x00299D78`-`0x00299D7E`); bit `0x8`: drawn once, set by the first draw on screen, which draws nothing (`0x00299E56`-`0x00299E78`), after which each draw pulses the brightness `+0x5A` as 128 + 64 sin(pi (frame mod [`0x01E0C550`]) / [`0x01E0C550`]) (`0x00299E7D`-`0x00299ECA`) |
| `+0x0EC` | `u8[4]` | unobservedSpan00EC | read and written by no function; nothing fixes its width |
| `+0x0F0` | `u32` | claimed00F0 | the record's claim flag, 0 when free: the producer `0x002966E0` sets it to 1 when it claims a free record (`0x002967D3`, `0x0029680F`) and the pump `0x00296860` clears it once the record's queue is empty (`0x00296903`-`0x00296909`); the pump builds the popup only while it is set (`0x00296897`) |
| `+0x0F4` | `u32` | key00F4 | the unit's handle, written when the record is claimed from the producer's argument (`0x002967DD`, `0x00296819`): `0x002905D0`'s caller passes the levelled unit's handle [unit + 8] (`0x0030C811` in `0x0030C650`); `0x00299A30` matches a claimed record by it (`0x00299A7B`) |
| `+0x0F8` | `u32[3]` | queue00F8 | three queued values, each 1 from `0x002905D0` (`0x002905F6`): the producer appends a value it does not already hold at `+0x106` (`0x00296712`-`0x0029675D`, `0x002967E4`); the pump builds one popup for the value at `+0x104` and clears that slot (`0x002968AC`-`0x002968EF`) |
| `+0x104` | `i16` | consumeCursor0104 | the pump's index into `+0xF8`, wrapping at 3 (`0x002968AC`, `0x002968F3`-`0x002968FC`) |
| `+0x106` | `i16` | produceCursor0106 | the producer's index into `+0xF8`, wrapping at 3 (`0x00296736`-`0x0029675D`, `0x002967CB`-`0x002967FD`, `0x00296807`-`0x00296839`) |
| `+0x108` | `u8[8]` | unobservedSpan0108 | read and written by no function; nothing fixes its width |

Flag bit `0x1` is never set again. When the handle fails to resolve once and later resolves, the popup follows the
unit again but goes on fading out¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00299FCF`-`0x0029A059` |

</details>

### The set-up and update of the part at +0xA0

`0x003F8D20`, reached through `0x0028FB40` (from `0x00253825`), sets the part up once, while bit `0x1` of `+0x52C6` is clear¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F8D35`-`0x003F8D3F` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It looks up the `partytop_8_c` picture by name and keeps it in `+0x52B8`. With no such picture it leaves 0 there and returns with bit `0x1` of `+0x52C6` clear, so the next call tries again. | `0x0024A5A0`<br>`0x003F8D51`<br>`0x003F8D58`-`0x003F8D5B` |
| 2 | It registers the picture's pixels and its palette under the name only when `0x00181540` does not find the name already registered. | `0x00181250`<br>`0x00181000`<br>`0x003F8D6D`-`0x003F8D74` |
| 3 | It keeps the marker cell's rectangle, inset by 6, at `+0x00`-`+0x0C`: `0x002711E0` runs with n = 6. The four floats are the cell's word `+0` plus 3 over tw, its word `+2` plus 3 over th, the low 12 bits of its dword `+4` less 6 over tw and bits 12-23 of it less 6 over th, with tw and th the sizes in the picture's TEX0 `+0x30`. | `0x003F8DDB`-`0x003F8E09`<br>`0x003F8E51`-`0x003F8E73`<br>`0x003F8DE5` |
| 4 | Between those stores it sets bit `0x1` of `+0x52C6`, which the draw `0x003F8C70` tests first. Last it keeps the cell's palette number, formed from its byte `+0x07` as for the label records above, at `+0x52C4`. | `0x003F8E5B`<br>`0x003F8E0E`-`0x003F8E4D`<br>`0x003F8E78` |

`0x00275490(out, a, b, t)` writes a + (b - a) x t for x, y and z and 1.0 in w¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00275490`-`0x002754D9` |

</details>

Each frame `0x003F8EC0` keeps a point at `+0x10` that follows the controlled character. It copies the position on the
first frame (`0x003F8F1E`, bit `0x2` of `+0x52C6`) and then moves halfway to it (`0x00275490` at `0x003F8F3D`). With no
controlled character it clears bit `0x2`¹ and returns². Otherwise it sets the sprite count
`+0x52C0` to 0 and the label search start `+0x52B0` to the list head³. `0x003F9720` measures the
lines from the point⁴ and moves `+0x52B0` past each label it finds⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F8EF2` |
| ² | `0x003F8F0B` |
| ³ | `0x003F8F86`, `0x003F8F7F` |
| ⁴ | `0x003F903B`, `0x003F9AA1` |
| ⁵ | `0x003F99C0` |

</details>

`0x003F9720(part, list)` reads the list's records in order (count `0x00264AC0`, record `0x002649B0`) and joins them into
lines. A record starts a line; the next record joins it while it has the same non-zero group byte `+0x1D`, up to 15
records¹. A record is passed over when `0x002648F0` answers non-zero for it with a 0 in the
second byte of its output².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F9872`-`0x003F988E` |
| ² | `0x003F9BB5`-`0x003F9BC9` |

</details>

Each record is a segment from the point at its `+0x00` to the point at `+0x10`. The function keeps both points raised
by 1.0 in y, the segment's length, and the point of the segment's line nearest the part's point `+0x10`¹². The segment is marked near unless that nearest point is 12 or more
from both ends, or 12 or more from the part's point. Its alpha is `0x80` when the nearest point is within 3 of the
part's point and falls to 0 at 12: `(1 - (d - 3) / 9) * 128`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00270590` |
| ² | `0x003F9BDE`-`0x003F9C8A`, `0x003F9D16`-`0x003F9D70` |
| ³ | `0x003F9C80`-`0x003F9D0B`, `0x003F9D88`-`0x003F9DC6` |

</details>

A finished line gets sprites only when one of its segments had an alpha above 0 and its length L is above 0. The
sprite count c is `(int)(2 * L)`, at least 2, plus 1 when L is above `c / 2`, and `0x003F9390` places them `L / c` apart¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F9894`-`0x003F98E8` |

</details>

The label follows only in the pass over list 1, and only when `0x00264920` answers non-zero for the line's group byte¹. The label is the listed one with `+0x23A` = 1 and `+0x238` = the index of the record after
the line, searched from `+0x52B0` through the list and on from its head²; a label found there
is filled again only when the text pointer it would get now is not its `+0x230`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F98ED`-`0x003F9905` |
| ² | `0x003F990B`-`0x003F995C` |
| ³ | `0x003F99B4`-`0x003F9A09` |

</details>

The text is the area name `0x00377870` of the word `+0x04` of `0x00264920`'s output when that word is 0 or more and either
`0x00377A40(0x003148F0())` answers non-zero or the output's byte `+0x03` is not 0; otherwise it is text `0x3EC`.

The label's position `+0xD0` comes from `0x003F8FE0`. With d its distance from the part's point, the alpha `+0x33` rises
by `0x10` a frame to `0x80` while d is 10 or less and falls by `0x10` a frame beyond that; the scale `+0x34` is 1.0
below 2, 0.5 from 10 and `(1 - (d - 2) / 8) * 0.5 + 0.5` between¹. When the scale changed, or
the text is new, the label's box is measured again²: width `+0xF4`, height `+0xF6`, x `+0xF0` =
`-(width / 2)` and y `+0xF2` = `-16 - height / 2`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F9A80`-`0x003F9B2C` |
| ² | `0x0029CD90` |
| ³ | `0x003F9B31`-`0x003F9B8B` |

</details>

### The labels of the part at +0xA0

Next to its markers the part at `+0xA0` writes a name: an area's name, or text `0x3EC`. It keeps eight
`0x250`-byte screen labels at its `+0x4020`, listed from `+0x52A0` (links `+0x240` and `+0x248`).

- `0x003F8EA0`, run by `0x0028FA70`¹, clears the list head and all eight labels, `0x1280` bytes from
  `+0x4020`².
- Before its two passes `0x003F8EC0` clears bit `0x2` of `+0x23C` on every listed label³. The passes are
  `0x003F9720(part, 0)`⁴ and `0x003F9720(part, 1)`⁵, over the zone script's lists 0 and 1.
- For each line of list 1 whose style id names a record⁶, `0x003F9720` takes a label whose
  `+0x23C` bit `0x1` is clear⁷; `0x003F9270` tests the eight labels in order and answers null
  when all eight have the bit set⁸. It sets
  `+0x238` and `+0x23A`⁹ and appends the label to the list¹⁰.
- It copies the text into `+0x130` through `0x003F92B0`¹¹, which takes the area name from `0x00377870`
 ¹² or text `0x3EC` from `0x002F9860`¹³. It lays the text out with `0x002B3400`¹⁴ and
  sets `+0x23C` bits `0x1` and `0x2`¹⁵.
- After the passes `0x003F8EC0` sets the alpha `+0x33` to 0 on each label that no marker claimed again, the ones without
  bit `0x2`¹⁶. `0x003F8C70` hands to `0x003F14D0` each listed label whose `+0x23C` has bits `0x1` and `0x2`
  both set¹⁷, and no label while bit `0x1` of `+0x52C6` is clear or the sprite count `+0x52C0`
  is 0 or less¹⁸.
- `0x003F14D0(owner, label)` clears the label's links `+0xF8` and `+0x100` and appends it at the tail of the list whose
  head is the owner's `+0x40`: next is `+0xF8`, previous `+0x100`¹⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028FA87` |
| ² | `0x003F8EBA` |
| ³ | `0x003F8F60` |
| ⁴ | `0x003F8F90` |
| ⁵ | `0x003F8F9D` |
| ⁶ | `0x003F98F3`-`0x003F9905` |
| ⁷ | `0x003F9270`, `0x003F9961` |
| ⁸ | `0x003F9273`-`0x003F92A9` |
| ⁹ | `0x003F9972`, `0x003F997F` |
| ¹⁰ | `0x003F99A8`, `0x003F9A2F`, `0x003F9A36` |
| ¹¹ | `0x003F9A4E` |
| ¹² | `0x003F9314` |
| ¹³ | `0x003F935C` |
| ¹⁴ | `0x003F9A67` |
| ¹⁵ | `0x003F9A78` |
| ¹⁶ | `0x003F8FB9` |
| ¹⁷ | `0x003F8CE0`-`0x003F8CF3` |
| ¹⁸ | `0x003F8C8F`, `0x003F8C99` |
| ¹⁹ | `0x003F14D0`-`0x003F151D` |

</details>

### The sprites of the part at +0xA0

The part at `+0xA0` keeps 64 sprites of `0x100` bytes at its `+0x20`. `0x003F9390` places them along the lines of the
zone script's lists 0 and 1¹. On each draw `0x003F8C70` hands the first `+0x52C0` of them to the first depth
list through `0x003F1290`, reading the count again after each one², and none while bit `0x1` of
`+0x52C6` is clear or `+0x52C0` is 0 or less³. So they have the layout every function in the
table of the draw pass above reads.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F9720` |
| ² | `0x003F8CB0`-`0x003F8CCE` |
| ³ | `0x003F8C7F`-`0x003F8C99` |

</details>

`0x003F9720` reads each entry through `0x002649B0` and its style through `0x002648F0`¹, as the
[minimap](map-screens.md#the-minimap) does. Consecutive entries with the same non-zero style id, byte `+0x1D`, make
one line (an entry with style id 0 is a line of its own, `0x003F987A`), which ends when that byte changes, at the end of
the list or after 15 entries². An entry is left out when it is null³ or
when `0x002648F0` answers non-zero and the style's byte 1, the gate of its word 1, is 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F9858`, `0x003F9BBC` |
| ² | `0x003F986E`-`0x003F988E`, `0x003F9D5F` |
| ³ | `0x003F9BAF` |
| ⁴ | `0x003F9BBC`-`0x003F9BC9` |

</details>

`HudLineSprite` (`0x100` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `f32[4]` | position | x, y, z: the sprite's place on the line, which `0x00270260` sets at parameter t along the line's points (`0x003F954F`-`0x003F956E`); the fourth float is the size the draw multiplies the corner offsets by (`0x003F0903`-`0x003F0A15`), which the part sets to 0.5 after placing the sprite (`0x003F95B1`). The depth pass projects x, y, z through the view `0x02AEDDB0` (`0x002720F0` at `0x003F01DE`) |
| `+0x10` | `f32[4]` | offset | added to `+0x00` before the corners are projected (`0x00202B10` at `0x003F068F`-`0x003F069A`); (0, 0, 0, 1.0) from the reset `0x003F00F0` (`0x003F014B`-`0x003F0162`, the constant `0x01EF93F0`) |
| `+0x20` | `u64` | tex0 | the picture's TEX0 [picture + `0x30`] with the palette block (2 x [`+0x52C4`] + the point's style byte) added at bit `0x4000000000` (`0x003F95BC`-`0x003F95E9`); part of the `0xB0` bytes the draw copies into the packet (`0x003F1E24`-`0x003F1E31`) |
| `+0x28` | `u64` | tex0Register | 6, the register number of the TEX0 value before it (`0x003F95F0`), copied into the packet with it |
| `+0x30` | `f32[4]` | texRect | the texture rectangle, u, v, width and height as fractions of the picture's size: the part's cell rectangle `+0x00` copied by `0x00202C90` (`0x003F95E1`, `0x003F961E`), which `0x003F8D20` takes from the picture's cell (`0x002711E0` at `0x003F8E09`); the draw scales it by the picture's width and height (`0x003F111C`-`0x003F117F`) |
| `+0x40` | `i32` | red | 255 (`0x003F9629`); the corners' red, 0 to 255 (`0x003F0E8F`-`0x003F0EBE`) |
| `+0x44` | `i32` | green | 255 (`0x003F9630`); the corners' green (`0x003F0E98`-`0x003F0EC4`) |
| `+0x48` | `i32` | blue | 255 (`0x003F9637`); the corners' blue (`0x003F0EA1`-`0x003F0ECA`) |
| `+0x4C` | `i32` | alpha | 128 x min(1, sin((6 - d) / 6 x pi/2)) x the point's alpha / 128, d being the sprite's distance from the line point the segment starts at; no sprite is placed farther than 6 (`0x003F957B`-`0x003F9623`); the draw scales it by its camera fade (`0x003F1E36`-`0x003F1E49`) |
| `+0x50` | `f32[4]` | corners | the corner offsets x0, y0, x1, y1: (-0.25, -0.25, 0.25, 0.25) (`0x003F963E`-`0x003F9653`), turned by `+0x60` and scaled by the size `+0x0C` (`0x003F0903`-`0x003F0A15`) |
| `+0x60` | `f32[4]` | cosSin060 | (cos a, sin a, -sin a, cos a) of the sprite's turn a: 0 from the reset `0x003F00F0` (`0x003F0101`-`0x003F012E`), then (frame mod 160) x 360 / 160 degrees, one turn every 160 frames (`0x003F93F4`-`0x003F9462`, `0x003F1230` at `0x003F954A`); the draw turns the corners `+0x50` by it (`0x003F0915`-`0x003F09C7`) |
| `+0x70` | `f32[4]` | screenShift | `+0x70` and `+0x74` are added to all four projected corners, divided by the frame scales `0x0024ABC0` and `0x0024ABA0` (`0x003F0C81`-`0x003F0D75`); (0, 0, 0, 1.0) from the reset (`0x003F0140`-`0x003F0147`), so the part's sprites stay in place; the draw reads neither `+0x78` nor `+0x7C` |
| `+0x80` | `u32` | twoColour | 0 from the reset (`0x003F013A`); when it is not 0 the draw gives two of the four corners the colour `+0x90`-`+0x9C` instead of `+0x40`-`+0x4C` (`0x003F0E04`-`0x003F0EAF`) |
| `+0x84` | `u8[12]` | pad084 | copied into the packet with the first `0xB0` bytes (`0x00271290` from `0x003F1E31`); read by no other instruction; nothing fixes its width |
| `+0x90` | `i32[4]` | colour2 | the second colour, red, green, blue and alpha, that the draw reads only while `+0x80` is not 0 (`0x003F0E57`-`0x003F0E89`); the part never sets `+0x80` or these words |
| `+0xA0` | `u8[16]` | pad0A0 | copied into the packet with the first `0xB0` bytes (`0x003F1E31`); read by no other instruction; nothing fixes its width |
| `+0xB0` | `void*` | sortLow | the depth tree's lower link: `0x003F19D0` clears it when it inserts the sprite and hangs a sprite of lower depth from it (`0x003F19D5`, `0x003F1A1E`-`0x003F1A41`); the draw walk follows it (`0x003F0532`) |
| `+0xB8` | `void*` | sortHigh | the depth tree's higher link (`0x003F19DC`, `0x003F1A0D`-`0x003F1A2F`); the draw walk follows it (`0x003F0543`-`0x003F0564`) |
| `+0xC0` | `void*` | sortParent | the depth tree's parent link (`0x003F19E3`, `0x003F1A36`, `0x003F1A48`); the draw walk climbs it (`0x003F0523`, `0x003F056E`) |
| `+0xC8` | `f32` | depth | 1 / w from the projection `0x002720F0`, stored for every sprite of the list (`0x003F01E6`) and, for a sprite in front with x and y inside 0 to 4096, stored negated (`0x003F020E`-`0x003F0219`); `0x003F19D0` sorts on it (`0x003F19F3`, `0x003F1A00`) |
| `+0xCC` | `u8[4]` | pad0CC | read and written by no function; nothing fixes its width |
| `+0xD0` | `void*` | listNext | the next sprite of the depth list: `0x003F1290` clears it when it appends the sprite (`0x003F1292`) and sets it on the old tail (`0x003F12B1`); `0x003F0170` walks it (`0x003F0229`) |
| `+0xD8` | `void*` | listPrev | the previous sprite of the depth list: cleared on append (`0x003F1299`), set to the old tail (`0x003F12BC`) |
| `+0xE0` | `void*` | picture | the part's picture partytop_8_c, [`+0x52B8`] (`0x003F965A`-`0x003F9661`), which `0x003F8D20` fetches by name with `0x0024A5A0` (`0x003F8D45`-`0x003F8D51`); the draw reads its size from the header `+0x20` (`0x003F0F02`-`0x003F0F44`) and hands it to the batcher (`0x003F11D1`-`0x003F11E8`) |
| `+0xE8` | `i16` | paletteOffset | 0 (`0x003F9668`); for a 4-bit picture the draw adds 4 x it at bit `0x2000000000` of the bound TEX0 (`0x003F1CC3`-`0x003F1CFC`) and starts a new batch when it differs from the batch's (`0x003F1BF4`-`0x003F1BFE`) |
| `+0xEA` | `u16` | drawFlags | bit `0x1` dims the sprite while the camera looks at it from behind the focus unit (`0x003F1A87`-`0x003F1BC3`); `0x003FAB60` sets it on the world-object sprites (`0x003FAC9E`); nothing sets it on the part's sprites, so it stays 0 from the manager's clear |
| `+0xEC` | `i32` | palette | the palette the batcher binds with the picture (`0x003F1192`-`0x003F11E8`): -1 from the reset (`0x003F0152`), then [`+0x52C4`] plus the point's style byte (`0x003F95F8`-`0x003F9610`) |
| `+0xF0` | `i32` | kind | the picture kind the draw switches on: -1 chain_item, -2 targetline_p, -3 chainflash, any other the picture `+0xE0` (`0x003F0F55`-`0x003F111C`); 0 from the reset and the part (`0x003F015C`, `0x003F9606`) |
| `+0xF4` | `u8[12]` | unobservedTail0F4 | read and written by no function; nothing fixes its width |

### The target-line watcher

The target-line watcher is the `0xD0`-byte widget kept at `0x022C83A8` with procedure `0x0035DAF0`. `0x0035DC60`, run by the
field set-up `0x00253A10`¹, builds it while the cell is 0²; message 18 clears the
cell³. Each tick it keeps one `+0x10F30` mark (Line marks above) from the controlled character to that
character's target.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00253A1E` |
| ² | `0x0035DC64`-`0x0035DC82` |
| ³ | `0x0035DB30` |

</details>

The field set-up `0x00253A10` is four calls in a row: `0x0035C0D0`, `0x003CA2F0`, `0x0035DC60` and a jump to
`0x003C8A20`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00253A14`-`0x00253A27` |

</details>

`TargetLineWatcher` (`0xD0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x0035DAF0` |
| `+0xC0` | `u32` | dword0C0 | the low half of the qword message 1 stores as 0 (`0x0035DC36`), the store that also clears `+0xC4`; no instruction reads it |
| `+0xC4` | `u32` | shownCharacter | the controlled character's handle `0x022C806C` as the watcher last saw it: each tick (message 2), while a current party record exists (`0x022C8078`), it compares `0x022C806C` with this (`0x0035DB49`-`0x0035DB6A`); on a change it drops the old handle's mark when there was one (`0x00290940`, `0x0035DB70`) and stores the new handle (`0x0035DB75`) with its target. 0 on message 1 (`0x0035DC36`) |
| `+0xC8` | `u32` | shownTarget | the current party record's target, its `+0x08` (`0x0035DB65`), as last seen: stored with a new character (`0x0035DB7B`) or when only the target changed (`0x0035DB9F`-`0x0035DBAB`); 0 on message 1 (`0x0035DC3D`). For a target that is set, is not the character, and for which `0x00320CA0` answers 1 with the bits under mask `0x3` of its word clear, it asks for a `+0x10F30` mark from the character to the target (`0x00290300`, which runs `0x00291010`; `0x0035DBB9`-`0x0035DBD5`); otherwise it drops the character's mark (`0x00290940`, `0x0035DBEC`) |
| `+0xCC` | `u8[4]` | pad0CC | accessed by no instruction of the procedure or of the cell's creator; nothing fixes its width |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02B5F1F0` | `f32` | 0 | the horizontal scale of the depth-list sprites: the screen's aspect factor `0x00183280()` (height x 16/9, or `0x001DD110()`, over width) times 1.0, or 0.75 when `0x002DDC50()` answers non-zero and `0x00180150()` answers 0 (`0x00254A00`; `0x003F03C9`-`0x003F048D`). `0x003F0610` multiplies one offset of each of the four corners by it and divides it by the frame width over 512 (`0x0024ABC0`) | `0x003F0170` (`0x003F0499`) | `0x003F0610` (`0x003F0772`, `0x003F07AB`, `0x003F07E4`, `0x003F081D`) |
| `0x02B5F1F4` | `u32` | 0 | the palette of a `+0x10F40` mark's sprites: `0x003F3260` stores the mark's `+0x48` here before drawing it, and `0x003F3710` hands it to the sprite batcher's state as its palette `+0x3A38` (`0x00181930`, `0x001B2410`). `0x003F2CF0` also stores the cell of a `+0x10F20` mark's kind here (`0x002713B0(+0x990)`), which `0x003F3260` replaces before any read | `0x003F2CF0` (`0x003F2D5D`); `0x003F3260` (`0x003F3327`) | `0x003F3710` (`0x003F3851`), from `0x003F3260` (`0x003F339D`, `0x003F33CF`, `0x003F3420`, `0x003F3452`) |
| `0x022C8380` | `u32` | 0 (`.bss`) | the unit last given to the target-ring chooser `0x002BF0E0`, or 0 once the rings close: `0x0035C070` is the one store of a unit (`mov [0x022C8380], ecx`); `0x0035D8D0` and `0x0035DA80` store 0 (`0x0035D8ED`, `0x0035DA99`). The chooser's three arms end by jumping to it with their unit (`0x002BF1CA`, `0x002BF1FC`, `0x002BF220`); its two ring-closing arms call it with 0 after `0x00290990` (`0x002BF1AD`, `0x002BF208`), as do five other ring-closing sites (`0x002BE060`, `0x002BE1E7`, `0x002BE342`, `0x002BE3C6`, `0x002BEEFE`) | `0x0035C070`; 0 by `0x0035D8D0` and `0x0035DA80` after `0x00290450(1)` (`0x0035D8ED`, `0x0035DA99`), and with the block by `0x0035BB70` (`0x022C8060`-`0x022C83A7`, `0x0035BB85`, run by `0x00253A30` and `0x003C5E50`) and `0x0035C560` (`0x022C8060`-`0x022CA427`, `0x0035C573`, run from `0x002539C5`) | no instruction: the only instructions that name the cell are the stores `0x0035C070`, `0x0035D8ED` and `0x0035DA99`, and no address formed in `0x022C7800`-`0x022C83FF` reaches it: the record walks stop below it (four `0xC0` records end at `0x022C837F`), the indexed accessors' callers pass small indices (`0x022C7F90` + i×4 with i the draw index or a constant; `0x022C8084` + i×`0xC0` never lands on it), and no pointer to the window is stored in data |
| `0x022C83E0` | `void*` | 0 | the field marker widget: `0xF8` bytes with procedure `0x0035C160`, which on each draw (message 4) projects the unit of handle `+0xEC` through the view `0x02AEDDB0` (`0x00249110`) and draws a picture there whose brightness swings with the frame counter `0x0208F570` (`0x0035C1D0`-`0x0035C34D`); built once, nothing clears it | `0x0035C0D0` (`0x0035C0F2`), run by the field set-up `0x00253A10` (`0x00253A14`) | `0x0035C0D0`, which builds it only while it is 0 (`0x0035C0D4`); `0x0035C080` (`0x0035C084`, `0x0035C09E`), which closes the help block's rings (`0x00290990`) when the widget's `+0xC4` is set (`0x0035C090`) and clears it, and `0x0035C100` (`0x0035C106`, `0x0035C117`), which tests only that the widget exists (`0x0035C106`-`0x0035C110`), then fades the rings (`0x00290B10`, `0x0035C112`) and clears `+0xC4` (`0x0035C11E`); `0x0035C080` has 20 call sites in 12 functions and `0x0035C100` three in two, among them the leader choice (`0x0029C01B`, `0x0029C02C`) |
| `0x0209E610` | `u8` | 0 (zero-filled tail of `.data`) | the first of the two times `0x002BDB20` returns for help-message kind 1, in frames: 12 times the frame-rate multiplier `0x01DFE0B4` (1 at 30 fps; 2 at 60 fps, which `0x001EDDC0` stores at `0x001EDDF2` before it enters `0x002BDA90`) | `0x002BDA90` (`0x002BDAA4`), entered by the tail jump at `0x001EDE60` in `0x001EDDC0` | `0x002BDB20` (`0x002BDB42`, from the base `0x0209E610` it loads at `0x002BDB3B`, index kind - 1), called by `0x0028E110` (`0x0028E136`) |
| `0x0209E611` | `u8` | 0 (zero-filled tail of `.data`) | the first of the two times `0x002BDB20` returns for help-message kind 2, in frames: 15 times the frame-rate multiplier `0x01DFE0B4` (1 at 30 fps; 2 at 60 fps, which `0x001EDDC0` stores at `0x001EDDF2` before it enters `0x002BDA90`) | `0x002BDA90` (`0x002BDAB3`), entered by the tail jump at `0x001EDE60` in `0x001EDDC0` | `0x002BDB20` (`0x002BDB42`, from the base `0x0209E610` it loads at `0x002BDB3B`, index kind - 1), called by `0x0028E110` (`0x0028E136`) |
| `0x0209E612` | `u8` | 0 (zero-filled tail of `.data`) | the first of the two times `0x002BDB20` returns for help-message kind 3, in frames: 20 times the frame-rate multiplier `0x01DFE0B4` (1 at 30 fps; 2 at 60 fps, which `0x001EDDC0` stores at `0x001EDDF2` before it enters `0x002BDA90`) | `0x002BDA90` (`0x002BDAC2`), entered by the tail jump at `0x001EDE60` in `0x001EDDC0` | `0x002BDB20` (`0x002BDB42`, from the base `0x0209E610` it loads at `0x002BDB3B`, index kind - 1), called by `0x0028E110` (`0x0028E136`) |
| `0x0209E613` | `u8` | 0 (zero-filled tail of `.data`) | the first of the two times `0x002BDB20` returns for help-message kind 4, in frames: 25 times the frame-rate multiplier `0x01DFE0B4` (1 at 30 fps; 2 at 60 fps, which `0x001EDDC0` stores at `0x001EDDF2` before it enters `0x002BDA90`) | `0x002BDA90` (`0x002BDACE`), entered by the tail jump at `0x001EDE60` in `0x001EDDC0` | `0x002BDB20` (`0x002BDB42`, from the base `0x0209E610` it loads at `0x002BDB3B`, index kind - 1), called by `0x0028E110` (`0x0028E136`) |
| `0x0209E614` | `u8` | 0 (zero-filled tail of `.data`) | the first of the two times `0x002BDB20` returns for help-message kind 5, in frames: 30 times the frame-rate multiplier `0x01DFE0B4` (1 at 30 fps; 2 at 60 fps, which `0x001EDDC0` stores at `0x001EDDF2` before it enters `0x002BDA90`) | `0x002BDA90` (`0x002BDAD7`), entered by the tail jump at `0x001EDE60` in `0x001EDDC0` | `0x002BDB20` (`0x002BDB42`, from the base `0x0209E610` it loads at `0x002BDB3B`, index kind - 1), called by `0x0028E110` (`0x0028E136`) |

No other instruction reaches these four.

</details>

## Modding notes

- Every target line, ring and mark shares one `0x8030`-byte pool; when it is full a ring request waits a frame and a
  line is not made.
- Target Lines hides only the lines and the `+0x10F20` and `+0x10F40` marks; the target ring, the selection marker
  and the `+0x10F30` marks stay.
- A ring's colour is a palette index from the four bytes at `0x00916010`.

## Related

- [Battle menu](battle-menu.md) - the menu, help line and gauges the HUD holds.
- [Party list](party-list.md) - the member rows the HUD holds.
- [Subsystem update flags](../Engine-Core/subsystem-update-flags.md) - the pump that steps each part.
- [Menu sprites](menu-sprites.md) - the `targetline_p` picture.
- [Widgets](widgets.md) - the widget model the parts use.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 7 calls with 6 other topics</summary>

**Enemy AI and gambits** (explained on [action definition row](../Battle-Actions/action-definition-row.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00307300`](../Battle-Actions/area-of-effect.md) Battle: process action target (on area of effect) | calls | [`0x003216E0`](../Enemy-AI-And-Gambits/enmity.md) Battle enmity: apply action parameters (on enmity) |

**Rewards: EXP, LP, gil and loot** (explained on [reward verbs](../Scripts-And-Script-Commands/reward-verbs.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003F8C60`](hud.md) | is called by | [`0x00290130`](../Rewards-EXP-Gil-And-Loot/gil.md) (on gil) |

**Status effects and KO** (explained on [battle verbs](../Scripts-And-Script-Commands/battle-verbs.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0030C650`](hud.md) Battle stats: advance level to target and recompute growth | calls | [`0x0030FED0`](../Items-Equipment-Shops-And-Licenses/equipping-an-item.md) Battle stats: recompute derived state and auto statuses (on equipping an item) |

**Story, events and hunts** (explained on [identifier spaces](../Engine-Core/identifier-spaces.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00253C70`](map-screens.md) (on map screens) | calls | [`0x0032A8A0`](../World-Areas-And-Travel/zone-asset-list.md) Persistent flag: query primary or authored threshold gate (on zone asset list) |

**Steam and achievements** (explained on [handbook files](../Game-Files-And-Data-Tables/handbook-files.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003148F0`](../World-Areas-And-Travel/treasure-chests.md) World transition: get active or pending field id (on treasure chests) | is called by | [`0x003160C0`](../Steam-And-Achievements/achievements.md) (on achievements) |
| [`0x003779F0`](../World-Areas-And-Travel/area-flags-navimapdata.md) (on area flags navimapdata) | is called by | [`0x003160C0`](../Steam-And-Achievements/achievements.md) (on achievements) |

**Enemy spawning** (explained on [enemy respawning](../Enemy-Spawning/enemy-respawning.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003148F0`](../World-Areas-And-Travel/treasure-chests.md) World transition: get active or pending field id (on treasure chests) | is called by | [`0x00233780`](../Enemy-Spawning/enemy-respawning.md) Spawn: swap or push banks (on enemy respawning) |

</details>
