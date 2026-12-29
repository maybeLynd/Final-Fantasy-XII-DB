[Home](../../README.md) / [Game files and data tables](README.md) / Small .bin tables

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Small .bin tables: footstep sounds, controller vibration, battle window sizes, the button legend, quest window texts and summon colours | format | Game files and data tables | Data tables and configs | Six small PS2-era tables the game reads whole and uses in place: soundfoottable.bin (FOOT), eventvib.bin (VIB0), menubtlwndinfo.bin (bwind), key_signal_data.bin (signe), questbase.bin (QST1) and summoneffectdata.bin. For each, its kind and id, its requester, the byte layout as the reader takes it, what the reader does with each field, the shipped values and what an edit must keep. | 0x00378540, 0x002E9D90, 0x00379E90, 0x0035B3E0, 0x0035B650, 0x0035B2F0, 0x0035AF20, 0x0035AE30, 0x0034AC30, 0x0035C5B0, 0x0035C3F0, 0x0027BDE0, 0x0027DED0, 0x0029DC90, 0x0029DA70, 0x0029DBE0, 0x0029E330, 0x00473D20, 0x00473B90, 0x00473C90, 0x003B53C0, 0x003B5340, 0x0036FBB0, 0x0036F9F0, 0x02ADD0C0, 0x02EC0B68, 0x022CA460, 0x0209C4A0, 0x02CA6C60, 0x02AD9B60 |

## What the player sees

- The footstep sound for each kind of ground, and a second set of footstep sounds on twelve surfaces in
  the weather states that switch it on.
- Controller rumble when an event script asks for it.
- The width and number of visible rows of the battle command lists.
- The strip of button prompts at the bottom of menus, pairing each button with what it does there.
- The message in the quest result window that scripts open.
- The colour shift and full-screen tint while a summon's effect is active.

A footstep plays the sound this table gives for the ground under the character: set A normally, set B while the
weather has switched on the second set. That number picks the sound inside the model's footstep block, which the
character sound table names.

## Where it comes from

All six are files under `ps2data/image/ff12/` in the archive, reached by resource kind and id through the
path arrays and sized by the [file size tables](file-size-tables-fst.md). Each is requested once and kept.

| File | Kind / id | Copy read | Requester |
|---|---|---|---|
| `common/soundfoottable.bin` | 9 / 9 | the one file | `0x00378540` |
| `common/eventvib.bin` | 9 / 7 | the one file | `0x00379E90` |
| `myoshiok/<lang>/bin_menu/menubtlwndinfo.bin` | 7 / 0x25 | the language's own | `0x0035C5B0` |
| `myoshiok/<lang>/bin_menu/key_signal_data.bin` | 7 / 0x24 | the language's own | `0x0029DC90` |
| `<in or ch>/bin/questbase.bin` | 9 / 0x21 | `in`, or `ch` for Korean and the two Chinese languages | `0x00473D20` |
| `common/summoneffectdata.bin` | 9 / 0x2A | the one file | `0x003B53C0` |

"The language's own" means the `us`, `fr`, `de`, `it`, `es`, `kr`, `ch` or `cn` copy, and the `in` copy
for Japanese, UK, ASIA and IN.

- `0x00378540` requests the footstep table with the completion `0x00378F80`, which stores the buffer at
  `0x02ADD0C0`; `0x00377C10` returns that pointer.
- `0x0035C5B0` requests the `bwind` file through the menu-set wrapper `0x00249180` and stores the buffer at
  `0x022CA460`.
- `0x0029DC90` requests the `signe` file through the menu-set wrapper `0x00249180` (kind 7, id `0x24`,
  `0x0029DCBF`) only while `0x0209C4A0` is null¹; its completion `0x0029DCD0` stores the buffer there.
  The call hands on the function's own first argument and then 7, `0x24`, 3, 0 and the completion
 ².
- `0x00473D20` passes kind 9, id 0x21 to `0x0051ED10` and stores the result at `0x02CA6C60`.
- `0x00379E90` asks the size of kind 9, id 7³ and requests nothing when it is 0 or less
 ⁴. Otherwise it allocates that size in arena 5 (`0x0036C1D0(5, 5)`, `0x0036A190`, `0x0036C140`) and
  files `0x0032E620(9, 7, buffer, size, record)` with the completion `0x00379F30` and the buffer's low 32 bits
  as its argument⁵.
- `0x00379F30` zero-extends that argument and jumps to `0x0035B3E0`, which takes it as the `VIB0` buffer and
  publishes it at `0x02EC0B68`.
- `0x003B53C0` first clears bits `0x1` and `0x2` of `0x02B40518` and both summon state entries
 ⁶. It then reads `summoneffectdata.bin` straight into the 672-byte `.data` buffer
  `0x02AD9B60` with no completion callback: `0x0032E620(9, 0x2A, 0x02AD9B60, size, 0)`, with the size
  `0x0032E400(9, 0x2A)` gives and no test of that size against 672⁷.
- `0x003B53C0` ends by draining the read queue, `0x0032E520(0)`⁸, so the table is in place when it
  returns.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029DC94` |
| ² | `0x0029DC9E`-`0x0029DCBB` |
| ³ | `0x0032E400` |
| ⁴ | `0x00379EA7` |
| ⁵ | `0x00379EFE` |
| ⁶ | `0x003B53C4`-`0x003B5400` |
| ⁷ | `0x003B5407`-`0x003B5427` |
| ⁸ | `0x003B5432` |

</details>

## Layouts

### The button legend host's fields

The button legend host is the `0x3F8`-byte widget kept at `0x0209C498` with procedure `0x0029E110` (Button legend below).

`ButtonLegendHost` (`0x3F8` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x0029E110` |
| `+0x0C0` | `i16` | offsetX | added to the legend pane's x: the word `0x0209C494` on construction (`0x0029E251`-`0x0029E261`), then `0x0029E770`'s first argument (`0x0029E77C`); `0x0029DCE0` places the pane at `+0xC4` + this less the widest-entry difference (`0x0029DD69`-`0x0029DD7E`) |
| `+0x0C2` | `i16` | offsetY | added to the pane's y: the screen height `0x01E0C1DC` less `0x01E0C584` (8) on construction (`0x0029E268`-`0x0029E27E`), then `0x0029E770`'s second argument (`0x0029E783`); `0x0029DCE0` places the pane at `+0xC6` + this less the pane's height (`0x0029DD77`-`0x0029DD89`) |
| `+0x0C4` | `i16` | anchorX | the pane's anchor x: `0x0029E730`'s first argument, which then re-places the pane (`0x0029E73C`, `0x0029E74A`); 0 on construction by a qword store with `+0xC6` and `+0xC8` (`0x0029E28C`) and when `0x0029E330` shows a new legend, by a dword store with `+0xC6` (`0x0029E381`); read by `0x0029DCE0` (`0x0029DD69`) |
| `+0x0C6` | `i16` | anchorY | the pane's anchor y: `0x0029E730`'s second argument (`0x0029E743`); cleared with `+0xC4`; read by `0x0029DCE0` (`0x0029DD77`) |
| `+0x0C8` | `u32` | flags | bit `0x1`: the pane draws no entries while it is set (`0x0029D7E8`); set by `0x0029E0C0` (`0x0029E0CC`), cleared by `0x0029E7B0` (`0x0029E7BC`) |
| `+0x0CC` | `u16` | openMs | the pane's opening time in milliseconds, 200 on construction (`0x0029E293`, a dword store with `+0xCE`), set by `0x0029E750` (`0x0029E75C`); `0x0029E3B0` writes it into the new pane's run length (`0x0029E43D`-`0x0029E453`) and the pane turns it into frames, ms x 60 / 1000 (`0x0029D634`-`0x0029D648`) |
| `+0x0CE` | `u16` | closeMs | the pane's closing time in milliseconds, 200 on construction (`0x0029E293`), set by `0x0029E6B0` (`0x0029E6BC`); `0x0029DF20` writes it into the closing pane's run (`0x0029DF3C`-`0x0029DF55`) and the pane turns it into frames (`0x0029D6B6`-`0x0029D6CA`) |
| `+0x0D0` | `u16` | showDelay | frames before the procedure's tick shows the legend of scene `+0xD2` through `0x0029E330` (`0x0029E217`-`0x0029E23F`); 0 on construction (`0x0029E29D`) and set by no function, so the countdown never runs |
| `+0x0D2` | `u16` | showScene | the scene the delayed show passes to `0x0029E330` (`0x0029E238`); zeroed with the rest of the `0x3F8` bytes by the constructor `0x002465F0` (memset at `0x00246626`); written by no other function |
| `+0x0D4` | `u16` | paneCloseDelay | frames before the tick closes the open pane with `0x0029DF20` (`0x0029E1F9`-`0x0029E212`); 0 on construction with `+0xD6` (`0x0029E2A4`) and set by no function |
| `+0x0D6` | `u16` | closeDelay | frames before the tick closes the whole host (`0x0029E1BE`-`0x0029E1E7`); 0 on construction (`0x0029E2A4`) and set by no function |
| `+0x0D8` | `u8[128]` | paneText | the text a legend pane draws: zeroed with the rest of the `0x3F8` bytes by the constructor `0x002465F0` (memset at `0x00246626`); the pane draw formats into it through `0x002B4090` with the size `0x80`, from the text `0x002F9860` returns for `0x467C` and two values of the entry (`0x0029D8BC`-`0x0029D8E9`), and passes it to `0x002D8910` as the text to draw (`0x0029D8EE`-`0x0029D90C`) |
| `+0x158` | `void*` | openPane | the pane showing the legend, one of the two at `+0x160` and `+0x2A8`: `0x0029E3B0` picks `+0x160` + `0x148` x `+0x3F0` (`0x0029E414`-`0x0029E434`); `0x0029DCE0` places it (`0x0029DCFC`); `0x0029DDF0` compares the new legend with its `+0xD0` (`0x0029DE09`, `0x0029DE47`); `0x0029DF20` closes it and clears this (`0x0029DF30`-`0x0029DF6C`); `0x0029DFB0` and `0x0029E6D0` read it (`0x0029DFCE`, `0x0029E6DF`); 0 on construction and when the host closes (`0x0029E2AA`, `0x0029E197`) |
| `+0x160` | `u8[328]` | pane0 | the first legend pane, a `0x148`-byte widget with procedure `0x0029D550` that `0x0029D4D0` builds in place through `0x00245000`; asked to close when the host closes (message 15, `0x0029E16F`-`0x0029E176`) |
| `+0x2A8` | `u8[328]` | pane1 | the second legend pane, built and closed as `+0x160` (`0x0029E17B`-`0x0029E189`) |
| `+0x3F0` | `u8` | nextPane | which pane opens next, 0 or 1: 0 on construction (`0x0029E2B6`); `0x0029DF20` flips it when it closes a pane (`0x0029DF77`-`0x0029DF81`); `0x0029E3B0` reads it (`0x0029E41B`) |
| `+0x3F1` | `u8[7]` | tail3F1 | zeroed with the rest of the `0x3F8` bytes by the constructor `0x002465F0` (memset at `0x00246626`); read by no function; nothing fixes its width |

`0x0029E0C0`, `0x0029E7B0`, `0x0029E750` and `0x0029E6B0` do nothing while `0x0209C498` is null¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029E0CA`, `0x0029E7BA`, `0x0029E75A`, `0x0029E6BA` |

</details>

The procedure `0x0029E110(host, message)` answers four messages and hands every other one to `0x005C5230`¹. Message 18 zeroes `0x0209C498`². Message 15, while the host cell is non-null, runs
`0x00244F00` on both panes and clears `+0x158`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029E11D`-`0x0029E144` |
| ² | `0x0029E14B` |
| ³ | `0x0029E15F`-`0x0029E197` |

</details>

Message 2, the tick, returns unless `0x001EDEC0([host + 0xB4])` is non-zero¹. It then counts
`+0xD6` down and, at 0, closes the host with `0x00244F00([0x0209C498])` and returns²; counts
`+0xD4` down and at 0 runs `0x0029DF20`³; and counts `+0xD0` down and at 0 runs `0x0029E330(+0xD2)`⁴. A counter already at 0 is left alone.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029E1AB`-`0x0029E1B8` |
| ² | `0x0029E1BE`-`0x0029E1E7` |
| ³ | `0x0029E1F9`-`0x0029E212` |
| ⁴ | `0x0029E217`-`0x0029E23F` |

</details>

Message 1 builds the host. Beyond the stores the struct lists it clears the `0x290` bytes of the two panes¹, sets the widget's dword `+0x98` to 0, its width `+0x9C` to the word `0x01E0C1D8`
and its height `+0x9E` to the word `0x01E0C1DC`², runs `0x00394720(host, 0, 0x50)`, clears bits
`0x880` of `+0x40`, runs `0x00247930(host, 0x55)`, sets bit `0x10000000` of `+0x40`³, opens the
host under `[0x0208EA28]` with `0x00246AD0` and runs `0x0029D4D0`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00861EC0`, `0x0029E278`-`0x0029E2B1` |
| ² | `0x0029E2C1`-`0x0029E2DF` |
| ³ | `0x0029E2E6`-`0x0029E2FD` |
| ⁴ | `0x0029E304`-`0x0029E313` |

</details>

### The small tables

The small tables are laid out as follows.

All multi-byte fields are little-endian.

### FOOT: soundfoottable.bin

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[8]` |  | value "FOOT01\0\0": tag, compared by no reader |
| `+0x08` | `u16` |  | value 32: count: the offset of set B within the byte table |
| `+0x0C` | `u32` |  | value 0 |
| `+0x10` | `i8[32]` | set A | sound for surface 0..31 |
| `+0x30` | `i8[32]` | set B | sound for surface 0..31 with the weather variant flag set |

### VIB0: eventvib.bin

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[4]` |  | value "VIB0": tag, compared by no reader |
| `+0x04` | `u32` | count | patterns |
| `+0x08` | `u32[count]` |  | offset of each pattern from the file start; rewritten to addresses at load |

Pattern:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u16` | track 2 start | pair index where the second track begins |
| `+0x02` | `u16` |  | not read |
| `+0x04` | `{u8 duration, u8 level}[]` |  | track 1 begins at pair 0; a duration of 0 ends a track |

A pair's level ramps to the next pair's level over its duration, so the level byte at `+5 + 2k` is the
start of pair k and the byte at `+7 + 2k` its end.

### bwind: menubtlwndinfo.bin

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[8]` |  | value "bwind\0\0\0": tag, compared by no reader |
| `+0x08` | `u32` | count | 15 |
| `+0x0C` | `...` |  | {u16 width, u16 rows}[count] |

### signe: key_signal_data.bin

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[8]` |  | value "signe\0\0\0": tag, compared by no reader |
| `+0x08` | `u16` |  | offset of section 0 (buttons) |
| `+0x0A` | `u16` |  | offset of section 1 (signals) |
| `+0x0C` | `u16` |  | offset of section 2 (scenes) |
| `+0x0E` | `u16` |  | not read |

```
section 0      u32 count, then {u32 name text id, u32 button mask}[count]
section 1      u32 count, then u32[count]: mask 0xFFFFFF label text id, mask 0xFF000000 button (section 0 index)
section 2      u32 count, then u16 offset[count] from the section start to each scene
scene          u8 scene id, u8 a, u8 b, u8 n, then {u8 signal (section 1 index), u8 flag}[n]
```

### QST1: questbase.bin

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[4]` |  | value "QST1": tag, compared by no reader |
| `+0x04` | `i32` | count |  |
| `+0x08` | `u32[count]` |  | mask `0x1FFF` value A, mask `0x3FFE000` text index, bit `0x4000000` flag, mask `0xF8000000` zero |

### summoneffectdata.bin

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `record[64]` |  | 10 bytes each, indexed by the active summon effect minus 1 |
| `+0x000` | `u8[3]` |  | scale A, red, green, blue, in hundredths |
| `+0x003` | `u8[3]` |  | scale B, in hundredths |
| `+0x006` | `u8[4]` |  | colour of the full-screen tint |
| `+0x280` | `f32` |  | copied to `0x02AE9660` |
| `+0x284` | `f32` |  | copied to `0x02AE9664` |
| `+0x288` | `f32` |  | tint size factor (`0x02AE9650` and scaled copies) |
| `+0x28C` | `f32` |  | copied to `0x02AE9668` |
| `+0x290` | `u32` |  | two words whose difference is split in thirds for the tint's layers; with `+0x294` |
| `+0x294` | `u32` |  | two words whose difference is split in thirds for the tint's layers; with `+0x290` |
| `+0x298` | `u8[8]` | zero |  |

The file has no tag: its first four bytes `64 50 3C 64` are record 0's scale bytes.

## Shipped data

<details>
<summary>Show the shipped data</summary>

Measured over every copy in the archive.

| Fact | Value |
|---|---|
| `soundfoottable.bin` | 80 bytes, one copy; set A is 0 to 31 in order; set B gives 32 to 41 for surfaces 0 to 9, 42 and 43 for surfaces 13 and 14, and repeats set A elsewhere |
| `eventvib.bin` | 176 bytes, one copy; 11 patterns of 10 bytes from `0x34`, then 14 bytes no offset reaches: `00 AE 00 00` and a copy of pattern 10 |
| `eventvib.bin` patterns | each is one ramp on track 1: duration 15 (patterns 0-2, 6), 35 (3-5, 7) or 5 (8-10), level 120 to 255, flat except pattern 1 (155 to 160); track 2 starts at pair 2, whose duration is 0, in all eleven |
| `menubtlwndinfo.bin` | 72 bytes, nine identical copies; entry 4 is width 150, rows 8; the other 14 are width 10, rows 8 |
| `key_signal_data.bin` | 532 bytes, nine identical copies; sections at `0x10`, `0xEC` and `0x150` with 27, 24 and 19 records; the word at `+0x0E` is `0xCCCC` |
| `key_signal_data.bin` sections | button text ids `0x2BF4D` onward with masks of one or two bits (five masks 0); scene ids 1 to 19, 14 scenes with one signal and 5 with two; `a` is 2 on scenes 6 to 9 and 0 elsewhere, `b` is 0 on all; the last two bytes, after scene 19, are `CD CD` |
| `questbase.bin` | 700 bytes, nine identical copies; 173 entries; value A is 718 in every entry; the text index is non-zero on 52 entries (1-6, 9 and 128-172), each equal to its entry number; bit `0x4000000` is set on entries 0 to 49 |
| `summoneffectdata.bin` | 672 bytes, one copy; records 0 to 27 differ, records 28 to 63 are all scales 100 and colour `80 80 80 20` |
| `summoneffectdata.bin` tail | 1.01, 1.01, 1.4, 0.4, 65,300 and 65,200 |

Every record of the six files, decoded with the layouts above:

| table | rows | one row per |
|---|---:|---|
| [`small-bin-tables-footsteps.tsv`](small-bin-tables-footsteps.tsv) | 32 | surface: its set A and set B sound |
| [`small-bin-tables-vibration.tsv`](small-bin-tables-vibration.tsv) | 11 | pattern: its file offset, track 2 start, the unread word, every duration:level pair and the pairs of each track up to its ending pair |
| [`small-bin-tables-battle-windows.tsv`](small-bin-tables-battle-windows.tsv) | 15 | battle window: width and rows |
| [`small-bin-tables-legend-buttons.tsv`](small-bin-tables-legend-buttons.tsv) | 27 | section 0 button: name text id and button mask |
| [`small-bin-tables-legend-signals.tsv`](small-bin-tables-legend-signals.tsv) | 24 | section 1 signal: the word, its label text id and its button |
| [`small-bin-tables-legend-scenes.tsv`](small-bin-tables-legend-scenes.tsv) | 19 | section 2 scene: offset, scene id, `a`, `b`, and its signal/flag pairs |
| [`small-bin-tables-legend-prompts.tsv`](small-bin-tables-legend-prompts.tsv) | 24 | button prompt: its scene and entry, the label's text id and `us` text, the button's name text id and mask, the button that answers it, and the call sites that ask for the scene |
| [`small-bin-tables-quest-window.tsv`](small-bin-tables-quest-window.tsv) | 173 | `questbase.bin` entry: the word, value A, the text index and the flag bit `0x4000000` |
| [`small-bin-tables-summon-colours.tsv`](small-bin-tables-summon-colours.tsv) | 64 | summon colour record: the six scale bytes and the four tint bytes |

</details>

## Loader behaviour

### Footsteps

`0x002E9D90(actor, kind, sound, useVariant)` picks an actor's sound in slot `kind` (0 to 2); another kind gives
-1¹, and so do the gates on [Character SE tables](character-se-tables-chse.md). With a negative
`useVariant`, kind 1 keeps `sound` as given and treats `useVariant` as 0². For kind 1,
the footstep, with a non-negative `useVariant`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E9E72` |
| ² | `0x002E9E99` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The surface is the signed word `+0x8A` of the record at `[[actor′ + 0xC0] + 0x138]`, where `actor′` is the actor the sound resolves to. A null `+0xC0` or `+0x138` gives surface 0. | `0x00263F40`<br>`0x002E9EDA`, `0x002E9EE9`, `0x002E9F1B`, `0x002E9F27` |
| 2 | When `useVariant` is non-zero and the weather variant flag `0x02099DBC` (0 or 1, set from `map_ref.bin` for the current weather slot; see [weather](../World-Areas-And-Travel/weather.md)) is non-zero, the table index is the count word `+0x08` plus the surface and the sound starts at −1; otherwise the index is the surface and the sound starts at 0. |   |
| 3 | The signed byte at `+0x10 + index` is added. With `useVariant` set, the flag is added again, so with the flag at 1 the sound is set B's entry and with the flag at 0 set A's. |   |
| 4 | `0x003A1240(bank, sound)` checks the actor's bank handle for the slot against its record at `0x02AEEDC8` and returns `bank slot × 512 + sound`, or −1 for a stale handle. |   |

When the table is not loaded, the sound is the surface plus 32 − flag, plus the flag again: surface + 32
with the flag set, the surface itself without it. Nothing bounds the surface against 32.

### Vibration patterns

- **Binding.** `0x0035B3E0` replaces each offset with an address handle (`0x0020E600` / `0x0020E620` over the
  buffer's low 32 bits) and stores the buffer at `0x02EC0B68`.
- **Starting.** The script verb `vibplay` (`0x23D`, native `0x0034AC30`) pops its argument¹ and passes it to `0x0035B650(pattern, 2)` through `0x00379F20`² when `0x00267310`
  returns 0 for the calling actor's byte `+0x15`; otherwise it starts nothing³.
- **Start checks.** `0x0035B650` returns unless the pattern is below the count, the table at `0x02EC0B68` is
  loaded and one of the eight entries at `0x022C8030` is empty⁴.
- **The slot.** `0x0035B2F0` takes a free 32-byte slot from the list at `0x02EC0B60`: state 1, record at
  `+8`, scale 1.0 at `+0x10`, track 1 at pair 0, track 2 at the record's `u16 +0`, pad 0. `0x0035B650`
  records the handle in the first empty one of eight entries at `0x022C8030` and arms the slot when its
  generation matches the handle and its state is 1: the mask at `+0x1C`, state 2, or 4 when the
  mask `0x02EC0B40` blocks it⁵.
- **No slot.** `0x0035B2F0` takes no slot and returns 0 when the free list is empty (`0x02EC0B60` is `0xFF`) or its
  head slot's state is not 0⁶. Otherwise it moves the slot to the front of the playing list
  `0x02EC0B61`, stores the channel at `+0x1A` and returns the handle⁷.
- **Stepping.** `0x0035AF20` adds 10,000 × the time base `0x01DFE0BC` (1.0 at 30 fps, 0.5 at 60 fps) to the
  accumulator `0x022C8050` and runs one step per 10,000, keeping the remainder, `acc = acc % 10000`
 ⁸. With less than 10,000 accumulated it returns at once and the output words keep their
  last values⁹.
- **Stepping in bytes.** `acc = [0x022C8050] + (int)(10000.0 × [0x01DFE0BC])`, stored at once (`cvttss2si`,
  `0x0035AF2D`-`0x0035AF4C`). While `acc >= 10000` (unsigned, `0x0035AF53`, `0x0035B15F`): `n = acc / 10000` (`mul` by
  `0xD1B71759`, `shr ebp, 0xd`, `0x0035AFA0`-`0x0035AFB5`), each slot runs `n` steps, and `acc = acc - 10000 × n`
  (`imul eax, ebp, 0xffffd8f0`, `0x0035B156`-`0x0035B15C`); then `[0x022C8050] = acc`¹⁰.
- **Clearing.** Otherwise it clears the four output words `0x02EC0B50`-`0x02EC0B5F` once, before any step
 ¹¹, and then runs all the whole steps of each slot on the playing list `0x02EC0B61` in turn. A slot
  whose mask `+0x1C` shares a bit with `0x02EC0B40` is skipped¹², and a step changes only a slot in
  state 2¹³.
- **Levels.** In a step, each track of a playing slot whose pair has a non-zero duration writes
  `(start + (end − start) × elapsed / duration) × scale` when larger than the value already there
  (track 1 to `0x02EC0B50`, track 2 to `0x02EC0B54`, each plus 8 × the slot's channel `+0x1A`, `0x0035B066`,
  `0x0035B0F4`) and advances; a slot whose two tracks have both reached a zero duration goes to state 4
 ¹⁴.
- **Level in bytes.** The product of the integer level and the slot's `f32` strength `+0x10` is converted to an
  integer toward zero (`cvttss2si`, `0x0035B062`, `0x0035B0F0`) before the signed compare with the output word and the
  store¹⁵. `0x0035AF20` never reads its argument: `ecx` is first used after
  the load from `0x02EC0B61`¹⁶.
- **Output.** `0x0035AE30` sends the two values of each of the channels 0 and 1 through `0x0035FED0` (track 1 to
  actuator 1, track 2 to actuator 0; channel 1's pair is `0x02EC0B58` and `0x02EC0B5C`) when the vibration
  switch `0x02EC0B3C` is on, and zeros to both channels otherwise¹⁷.
- **Freeing.** It then frees with `0x0035B1A0` every non-zero handle listed at `0x022C8030` whose slot is in
  state 4 and still carries the handle's generation (word `+2` equal to `handle >> 8`), and clears that entry
 ¹⁸.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00267E10`, `0x0034AC40` |
| ² | `0x0034AC56` |
| ³ | `0x0034AC4B`-`0x0034AC52` |
| ⁴ | `0x0035B663`-`0x0035B6B1` |
| ⁵ | `0x0035B6C5`-`0x0035B707` |
| ⁶ | `0x0035B30C`-`0x0035B31D` |
| ⁷ | `0x0035B31F`-`0x0035B376` |
| ⁸ | `0x0035B156`-`0x0035B18E` |
| ⁹ | `0x0035AF53`-`0x0035AF5A` |
| ¹⁰ | `0x0035B18E` |
| ¹¹ | `0x0035AFAB` |
| ¹² | `0x0035AFD8` |
| ¹³ | `0x0035AFF0` |
| ¹⁴ | `0x0035B130` |
| ¹⁵ | `0x0035B066`-`0x0035B070`, `0x0035B0F4`-`0x0035B0FE` |
| ¹⁶ | `0x0035AF3D` |
| ¹⁷ | `0x0035AE41`-`0x0035AE95` |
| ¹⁸ | `0x0035AEB4`-`0x0035AEE2` |

</details>

### Battle window sizes

`0x0035C3F0(out, entry)` returns the entry's width, raised to the measured text width `0x022CA408[entry]`
when that is larger, and its row count. `0x0027BDE0(kind, out)` maps the battle window kind to the
entry: kinds 2 to 7 to entries 1 to 6, kinds 9 to 15 to entries 7 to 13, kinds 16 to 19 to entry 14,
anything else to entry 0, kind 8 among them (the table at `0x0027BE88`). Nothing bounds the entry against
the file's count. `0x0027BDE0` stores the width in `out` zero-extended to 32 bits¹ and returns
the row count².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027BE7A` |
| ² | `0x0027BE7C` |

</details>

`0x0027DED0(menu, kind)` sizes the open list, the object at the menu's `+0x1510`, and returns the visible rows:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It stores the menu at the list's `+0xD8` and takes the width and rows from `0x0027BDE0`. | `0x0027DEF4` |
| 2 | The width goes to the list object's word `+0xEA`, widened by `0x01E0C364 − 0x01E0C354` for kinds 10 to 14 in mode 4, when the menu's dword `+0x50C` is 4. | `0x0027DF59`<br>`0x0027DF1F`-`0x0027DF41` |
| 3 | The visible rows are the table's rows clamped to the list length `+0x500` and to at least 1, `v <= 0 ? 1 : v` with `v = min(rows, [+0x500])` (`cmovl`, `cmovle`, `0x0027DF0B`-`0x0027DF17`), stored in byte `+0x1528`. `0x002D48C0` and then `0x002D4930` get the list length, raised to 1 when it is 0 or less, `len <= 0 ? 1 : len`. | `0x0027DF52`<br>`0x0027DF1A`-`0x0027DF1C`, `0x0027DF67`, `0x0027DFD8` |
| 4 | Between those two calls it writes the list's words `+0x98` = `0x01E0C360`, `+0x9A` = `0x0209ABFC` plus `0x01E0C374` (plus 0 instead for kinds 0 and 1, `0x0027DF86`), `+0x9C` = the word `+0x9C` of the list's `+0xC0` object, and the height `+0x9E` = rows × the row height word `+0x100`. Its null test of the list comes after reads through it. | `0x0027DF75`-`0x0027DFC8`<br>`0x0027DFA5`<br>`0x0027DF89`, `0x0027DF93` |
| 5 | The menu's word `+0x9C` becomes the list's `+0x9C` plus `0x01E0C360`, and its `+0x9E` the list's `+0x9E` plus the same `0x01E0C374` term. | `0x0027DFF3`, `0x0027E005` |
| 6 | For kind `0x11`, or with bit `0x8000` of the dword `+0x1528` set, the menu's `+0x9E` becomes `0x01E0C374` and `0x00247870(list, 0)` runs. | `0x0027E00C`-`0x0027E031` |

`0x002D4930(list, count)` stores the count in word `+0xE8` and the rows, `(count + columns - 1) / columns` with the
columns byte `+0xEC`, in word `+0xF0`¹. The pad is the dword `0x01E0CDC4` (`0x17` in the image)
less the row height, word `+0x100`, held at 0 or above². When the content widget `+0xC0` exists
its height `+0x9E` becomes `rowHeight * rows + pad`, 0 rows counting as 1, and its width `+0x9C` the signed word
`+0xEA` `* columns`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002D4930`-`0x002D4959` |
| ² | `0x002D4961`-`0x002D496B` |
| ³ | `0x002D496F`-`0x002D49A3` |

</details>

The pad is added to the list's own `+0x9E` and kept in dword `+0x13C`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002D49AB`-`0x002D49B3` |

</details>

Entry 4, the only wide one, is window kind 5: `0x0027E050` opens kind 5 as the command-list
window with sub-selector 7, beside kinds 4, 6 and 7 with sub-selectors 3, 5 and 6.

### Button legend

- **Masks.** `0x0029DBE0(key)` returns section 0's button mask for a key below the button count, and for
  `0x100 + n` the mask of the button signal n names. A key of `0x16` or `0x1A`, or a signal naming
  button `0x16` or `0x1A`, returns the word `0x01E0C2A0`; `0x17`, as a key or as a signal's button, returns
  `0x01E0C2A4`; a key at or past the button count returns 0, tested before those three¹.
- **Mask range.** `0x100 + n` for `n` at or past the signal count goes on to the button test as a key
 ², so it also returns 0 while the button count is at most `0x100`; only a valid signal's
  out-of-range button clamps to the last button.
- **Scenes.** `0x0029DA70(out, scene)` finds the scene whose first byte matches, copies `a`, `b` and `n`
  to `out[0..2]`, and fills one 0x18-byte slot per pair from `out + 8`: the button's name and the
  signal's label as strings from the text resolver `0x002F9920`, the word `(~(flag << 2)) & 4` and the
  signal index. A scene id with no scene reads from address 1 and faults.
- **Scene limits.** A signal index at or past the signal count reads the last signal for the label and the
  button³, and the slot keeps the index as read⁴. A button at or past the
  button count passes the button number itself to `0x002F9920` as the name's text id⁵. With `n` at 0 no slot is filled⁶.
- **Addresses.** `0x0029DA70` and `0x0029DBE0` add the section and scene offsets to the buffer's low 32 bits and
  read through the 32-bit sums⁷, so they reach
  the file only while its buffer lies below 4 GB.
- **Showing.** `0x0029E330(scene)` returns at once while the host `0x0209C498` or the file `0x0209C4A0` is null
 ⁸. Otherwise it builds the legend on its stack⁹ and hands it to `0x0029DDF0`,
  which closes the open pane¹⁰ when the legend has no entries.
- **Same legend.** When `a`, `b`, the entry count, each entry's name and bit `0x4` of its flags equal those of the
  legend at `+0xD0` of the open pane `[0x0209C498] + 0x158`, `0x0029DDF0` only copies each entry's label, flags and
  byte `+0x13` into it¹¹. Any other legend, and any legend while no pane is open, goes to
  `0x0029E3B0`, which opens the other pane.
- **Placing.** `0x0029E330` then clears the host's `+0xC4` and `+0xC6` with one dword store and places the
  pane with `0x0029DCE0`¹². Its callers are menu screens¹³.
- **Prompts.** A scene is a legend of one or two prompts, each a button picture and a label
  ([`small-bin-tables-legend-prompts.tsv`](small-bin-tables-legend-prompts.tsv)). The button names are inline icons
  (`0F 40`-`0F 6B`, [text codes](../Menus-And-HUD/text-codes.md)) from text group 18, and the labels are text group 5,
  `key_signal`.
- **Answers.** Buttons `0x16` and `0x1A` answer to the confirm word `0x01E0C2A0` and `0x17` to the cancel word
  `0x01E0C2A4`¹⁴, Circle and Cross ([controls](../Controls-And-Input/controls.md)).
- **Scenes shown.** Scene 5 is "Sort" on the inventory¹⁵. Scenes 6 to 8 pair "Log" or "Previous" with
  "Next", "Close" or "Confirm" on the message window's signal¹⁶. Scene 11 is "View Hunt Map" on
  the Hunts detail pane¹⁷, and scene 12 is "Sprint" and "Dismount" on the chocobo control window
 ¹⁸, also built by the pause task¹⁹ and the pause overlay²⁰.
- **Scenes shown, continued.** Scene 13 is "Toggle Zoom" on the map pages²¹ and the License
  Board²². Scene 14 is "Shuffle" on the special-attack window²³. Scenes 15 to 18 are "Skip",
  "Exit to Title Menu", "Quit Game" and "Back" from the pause task, and scene 19 is "Toggle Board" on the License
  Board grid view²⁴.
- **Scenes no caller asks for.** The 20 branches to `0x0029DA70`, `0x0029E330` and `0x00295D20` are all calls, and no call
  passes scenes 1 to 4, 9 or 10. Their labels are "Sort" (4), "Log" and "Next" (9), "Exit to Title Menu" (10), and
  for scenes 1 to 3 the labels `0xC5A8`, `0xC5A9` and `0xC54A`, which are empty in `us` and `it`, `DUMMY` in `es` and
  `/` in `fr`.
- **Panes.** `0x0029E3B0(legend)`, run by `0x0029DDF0`, closes the old pane²⁵ and opens the next of the
  object's panes, `[0x0209C498] + 0x160 + 0x148 x [+0x3F0]`, under it²⁶. It copies up to four entries,
  their two strings, flags `& 0x3FFF` and byte `+0x13`, and measures the names²⁷ for the widest,
  `+0xC1`, while the pane's `+0xC0` is 0.
- **Repeats.** `0x0029E3B0` walks the new legend and the old pane's legend from their last entries in step,
  skipping entries whose flags have bit `0x4`; when the two entries of a step have equal strings, the new one gets
  bit `0x8000` and the old one bit `0x4000`²⁸, before `0x0029DCE0` runs.
- **Widths.** `0x0029DFB0()`, from `0x0029DCE0`, returns the smallest difference between the first entry's width,
  with the argument of a leading `0F 5` code²⁹, and each entry's width.
- **Placing in bytes.** `0x0029DCE0` does nothing while the host is null, no pane is open or the open pane's entry
  count, byte `+0xD2`, is 0³⁰.
  - The pane height is `2 * [0x01E0C568]` (8 in the image) with the dword `0x01E0C580` (`0x14`) added for each entry whose
    flags lack bit `0x4`, the entries being `0x18` bytes from the pane's `+0xE8`³¹. x is the
    host's `+0xC4` plus `+0xC0` less the `0x0029DFB0()` answer and y its `+0xC6` plus `+0xC2` less the height
   ³².
- While the pane's `+0x7C` has a bit under mask `0x30` the two go straight into its words `+0x98` and `+0x9A`
 ³³; otherwise `0x002468A0(pane, x, y, 1, 0x64)` gets them³⁴. The pane's
  size words become `+0x9C` = `0xB4` and `+0x9E` = the height³⁵.
- **Closing.** `0x0029DF20` does nothing while the host or its open pane `+0x158` is null³⁶. It
  writes the pane's dword `+0x7C` as `(old & 0x3FF7FF) | (closeMs << 22) | 0x800`³⁷, closes the
  pane with `0x00244DD0`³⁸, clears `+0x158` and flips `+0x3F0`³⁹.
- **Colours.** `0x0029D9D0(pane, entry, node)`, from the pane's `0x0029D550`, colours a node by the entry's flags:
  bit `0x1` colour 3, bit `0x2` colour 7, bit `0x8` colour `0x106`, else 0⁴⁰; unless bit `0x8000` is set
  it scales the alpha by the pane's `+0x140` / 128, `a = (a * [pane + 0x140]) >> 7`⁴¹.
- `0x0029E770(a, b)` writes the two words at `[0x0209C498] + 0xC0` and `+0xC2`; the location map `0x002BA700`, the
  special-attack window `0x002D5EB0`, the Hunts detail pane `0x005789D0` and `0x0055E9E0` call it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029DC64` |
| ² | `0x0029DC02` |
| ³ | `0x0029DB0D`-`0x0029DB14` |
| ⁴ | `0x0029DBA5` |
| ⁵ | `0x0029DB30`-`0x0029DB35`, `0x0029DB76` |
| ⁶ | `0x0029DAD8` |
| ⁷ | `0x0029DA8D`, `0x0029DAA4`, `0x0029DB08`, `0x0029DBF6`, `0x0029DC5E` |
| ⁸ | `0x0029E349`-`0x0029E35B` |
| ⁹ | `0x0029DA70` |
| ¹⁰ | `0x0029DF20` |
| ¹¹ | `0x0029DE62`-`0x0029DEE5` |
| ¹² | `0x0029E381`, `0x0029E387` |
| ¹³ | `0x00295D20`, `0x0029E110`, `0x002B7B80`, `0x002BAF80`, `0x002D5EB0`, `0x005789D0` |
| ¹⁴ | `0x0029DBE0` |
| ¹⁵ | `0x00565E00` |
| ¹⁶ | `0x002A8550`, `0x002A86A0` |
| ¹⁷ | `0x005789D0` |
| ¹⁸ | `0x003CAB00` |
| ¹⁹ | `0x00228C70` |
| ²⁰ | `0x00229590` |
| ²¹ | `0x002B7B80`, `0x002BAF80` |
| ²² | `0x0055E9E0` |
| ²³ | `0x002D5EB0` |
| ²⁴ | `0x005595E0` |
| ²⁵ | `0x0029DF20` |
| ²⁶ | `0x00246AD0` |
| ²⁷ | `0x0029CD90` |
| ²⁸ | `0x0029E5CD`-`0x0029E67F` |
| ²⁹ | `0x003FFAB0` |
| ³⁰ | `0x0029DCEA`-`0x0029DD1A` |
| ³¹ | `0x0029DD2A`-`0x0029DD60` |
| ³² | `0x0029DD62`-`0x0029DD89` |
| ³³ | `0x0029DD8C`-`0x0029DD99` |
| ³⁴ | `0x0029DDA2`-`0x0029DDBA` |
| ³⁵ | `0x0029DDBF`-`0x0029DDD0` |
| ³⁶ | `0x0029DF2E`, `0x0029DF3A` |
| ³⁷ | `0x0029DF3C`-`0x0029DF55` |
| ³⁸ | `0x0029DF60` |
| ³⁹ | `0x0029DF6C`-`0x0029DF81` |
| ⁴⁰ | `0x002DD7E0` |
| ⁴¹ | `0x0029DA44`-`0x0029DA56` |

</details>

`0x0029E6D0(n)` changes bit `0x8` in the flags of every entry of the open pane's legend: 0 sets it, any other n clears
it. With no host or no open pane it does nothing¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029E6D0`-`0x0029E724` |

</details>

### Quest window texts

`0x00473C90(n)` returns `0xA000 +` entry n's text index, and `0x00473B90(n)` entry n's value A; both return −1 when n is
not below the count, with a signed compare. The begin native of the script verb `questresultwindow` (`0x37C`,
`0x00344C60`) falls back to entry 0 on −1 and opens the window with that text id through `0x00290130`. Value A is read
by `queststartwindow`'s begin `0x003456E0` and by the Hunts detail pane's `0x0037E8D0`, which stores it at `+0x02` of the
pane's record.

`0x003456E0` pops n, reads value A with `0x00473B90(n)`, runs `0x002E1CD0(0, 3)`, reads entry 0's value A instead when the
first was negative¹, runs `0x003601B0(0xD)` and ends in a jump to `0x0017E7D0(n, value A)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0034570D` |
| ² | `0x003456EA`-`0x0034572E` |

</details>

### Summon colours

`0x003B5340` returns the active summon effect (1-based) from the two 8-byte state entries at `0x02B40508`
and `0x02B40510` (`+0` effect, `+1` priority, `+2` state, 1 = active, `+4` actor, −1 no actor): the active
entry with the higher priority byte, the first on a tie, or 0 when no entry is active or bit `0x1` or `0x2` of
`0x02B40518` is set; `0x003B53C0` clears both entries before the read.

Entry 1 is compared with entry 0 when entry 0 is active and with a priority of 0 otherwise, and wins only
with a higher priority¹. The winner's actor word is tested last, and −1 there gives
0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B538C`-`0x003B5392` |
| ² | `0x003B539F`-`0x003B53A6` |

</details>

`0x003B4B60(actor, id)` fills entry 0 when `id` is the first id of the table `0x01EEBAA0` (`0x002EA030(0)`), and entry 1
when it is the second. The entry gets the actor, the effect from byte `+0xCD` (entry 0) or `+0xCE` (entry 1) of the
actor's `0x003E56C0` record, the id as its priority byte and state 1, but only when the actor is not −1, its record
is live and that byte is non-zero¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B4BF4`-`0x003B4C31`, `0x003B4CCA`-`0x003B4CFD` |

</details>

Before entry 1 takes a new actor, the old actor's effect ends (`0x003E6AA0(record, 2)`) and the state becomes 2.
Each routine compares the winning entry before and after it runs, reading each entry as one qword with
`cmove`/`cmovb`, and calls `0x003B4FD0` when the winner changed.

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02B40509` | `u8` | 0 (zero-filled tail of `.data`) | entry 0's priority: the id `0x003B4B60` was given | `0x003B4B60` (`0x003B4C4A`); with the word at `0x02B40508`: `0x003B53C0`, 0 (`0x003B53DA`), `0x003B4DA0` (`0x003B4DEF`), `0x003B5180` (`0x003B5222`) | only as part of the qword at `0x02B40508` (`0x003B4B8A`, `0x003B4D3F`, `0x003B4E7D`, `0x003B4F7B`, `0x003B51A7`, `0x003B52BA`, `0x003B536F`, `0x003B55FC`) |
| `0x02B4050A` | `u8` | 0 (zero-filled tail of `.data`) | entry 0's state: 0 clear, 1 active, 2 ended | `0x003B53C0`, 0 (`0x003B53E3`); `0x003B4B60`, 1 (`0x003B4C51`); `0x003B54C0`, 2 (`0x003B54FE`, `0x003B5508`), through the entry address `0x003B4B60` passes it (`0x003B4BE8`); `0x003B4DA0` (`0x003B4DF6`); `0x003B4E50` (`0x003B4F01`); `0x003B4FD0`, 2 (`0x003B5047`); `0x003B5180` (`0x003B5229`); `0x003B5520`, 2 (`0x003B557D`) | `0x003B4B60` (`0x003B4B6A`, `0x003B4BD6`, `0x003B4D24`); `0x003B4E50` (`0x003B4E56`, `0x003B4F55`); `0x003B4FD0` (`0x003B4FF2`); `0x003B5180` (`0x003B518A`, `0x003B52A1`); `0x003B5340` (`0x003B5354`); `0x003B5470` (`0x003B549A`); `0x003B5520` (`0x003B5528`, `0x003B55E4`); and as part of the qword at `0x02B40508` (`0x003B4B8A`, `0x003B4D3F`, `0x003B4E7D`, `0x003B4F7B`, `0x003B51A7`, `0x003B52BA`, `0x003B536F`, `0x003B55FC`) |
| `0x02B4050C` | `i32` | 0 (zero-filled tail of `.data`) | entry 0's actor, −1 no actor | `0x003B53C0`, −1 (`0x003B53D0`); `0x003B4B60`, the actor (`0x003B4C37`); `0x003B4DA0`, −1 (`0x003B4DE5`); `0x003B5180`, −1 (`0x003B5218`) | `0x003B4B60`, the whole word (`0x003B4BCC`); its low 16 bits as the actor index: `0x003B4DA0` (`0x003B4DA6`), `0x003B54C0` (`0x003B54C6`, through the entry address `0x003B4B60` passes it at `0x003B4BE8`), `0x003B4E50` (`0x003B4EAF`), `0x003B4FD0` (`0x003B4FFB`), `0x003B5180` (`0x003B51E2`), `0x003B5520` (`0x003B5531`); and as part of the qword at `0x02B40508`, as for `0x02B40509` |
| `0x02B40511` | `u8` | 0 (zero-filled tail of `.data`) | entry 1's priority: the id `0x003B4B60` was given | `0x003B4B60` (`0x003B4D16`); with the word at `0x02B40510`: `0x003B53C0`, 0 (`0x003B53F7`), `0x003B4DA0` (`0x003B4E37`), `0x003B5180` (`0x003B5284`) | `0x003B4B60` (`0x003B4BA0`, `0x003B4D55`); `0x003B4E50` (`0x003B4E8F`, `0x003B4F8D`); `0x003B5180` (`0x003B51BD`, `0x003B529A`); `0x003B5340` (`0x003B538C`); `0x003B5520` (`0x003B5610`); and as part of the qword at `0x02B40510` (`0x003B4BAB`, `0x003B4D60`, `0x003B4E9A`, `0x003B4F98`, `0x003B51C8`, `0x003B52D0`, `0x003B5392`, `0x003B5616`) |
| `0x02B40512` | `u8` | 0 (zero-filled tail of `.data`) | entry 1's state: 0 clear, 1 active, 2 ended | `0x003B53C0`, 0 (`0x003B5400`); `0x003B4B60`, 2 (`0x003B4CC3`) and 1 (`0x003B4D1D`); `0x003B4DA0` (`0x003B4E3E`); `0x003B4E50` (`0x003B4F5F`); `0x003B4FD0`, 2 (`0x003B509F`); `0x003B5180` (`0x003B528B`); `0x003B5520` (`0x003B55DE`) | `0x003B4B60` (`0x003B4B92`, `0x003B4C79`, `0x003B4D47`); `0x003B4E50` (`0x003B4E5E`, `0x003B4EF7`); `0x003B4FD0` (`0x003B504E`); `0x003B5180` (`0x003B51AF`, `0x003B5293`); `0x003B5340` (`0x003B5377`); `0x003B5470` (`0x003B547A`); `0x003B5520` (`0x003B5584`, `0x003B5684`); and as part of the qword at `0x02B40510`, as for `0x02B40511` |
| `0x02B40514` | `i32` | 0 (zero-filled tail of `.data`) | entry 1's actor, −1 no actor | `0x003B53C0`, −1 (`0x003B53ED`); `0x003B4B60`, the actor (`0x003B4D03`); `0x003B4DA0`, −1 (`0x003B4E2D`); `0x003B5180`, −1 (`0x003B5278`) | `0x003B4B60`, the whole word (`0x003B4C6F`) and its low 16 bits (`0x003B4C8D`); its low 16 bits as the actor index: `0x003B4DA0` (`0x003B4DDE`), `0x003B4E50` (`0x003B4F0D`), `0x003B4FD0` (`0x003B5057`), `0x003B5180` (`0x003B523E`), `0x003B5520` (`0x003B5590`); and as part of the qword at `0x02B40510`, as for `0x02B40511` |

`0x003B4DA0` clears both entries. For each one whose actor word is not -1 and whose render record is live
(`[0x022C6F28] + 0x740 * actor`, `+0x284` non-zero) it first ends the effect with `0x003E6AA0(record, 2)`; then the actor
becomes -1 and the effect, priority and state 0¹. It compares no winner and does not call
`0x003B4FD0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B4DA6`-`0x003B4E3E` |

</details>

`0x003B4FD0` jumps to `0x003B5520` while neither bit `0x1` nor bit `0x2` of `0x02B40518` is set¹. Otherwise, for each entry in state 1: a live actor has its effect ended with `0x003E6AA0(record, 2)` and
the state stays 1²; an actor of -1, or one whose record is
not live, moves the entry to state 2³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B4FD4`-`0x003B4FE5`, `0x003B50D9` |
| ² | `0x003B502A`, `0x003B50B0`, `0x003B5086`, `0x003B50BF`-`0x003B50D0` |
| ³ | `0x003B5047`, `0x003B509F` |

</details>

`0x003B5180(id)` ends the effect the same way before each of its two clears, when the entry's actor is not -1 and its
record is live¹. The two id tests are separate, so an id that is both
the first and the second id of the table clears both entries². The winner counts as changed
when its actor dword or its effect byte differs³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B51E2`-`0x003B5213`, `0x003B523E`-`0x003B5271` |
| ² | `0x003B51DE`, `0x003B523A` |
| ³ | `0x003B52DD`-`0x003B52F2` |

</details>

- `0x0036FBB0` first runs `0x003B4E50`, which ends any active summon entry whose actor is -1 or no longer live (record
  `+0x284` = 0; state 2, `0x003B4EFE`, `0x003B4F5D`) and calls `0x003B4FD0` when the winner changes¹.
  - It then
    turns record `effect − 1`'s scale A into the floats `0x0209A3C0`, `0x0209A3C4`, `0x0209A3C8` and scale B into `0x0209A3D0`, `0x0209A3D4`, `0x0209A3D8`
  (each byte × 0.01) and sets bit `0x8` of the light mask `0x02B3F520`², or sets all six to 1.0
  and clears that bit³ when no effect is active
  ([Character lighting](../Graphics/character-lighting-and-shadows.md)).
- `0x0036F9F0` returns at once when no summon effect is active (`0x003B5340` gives 0, `0x0036F9FB`). Otherwise it
  copies record `effect − 1`'s colour into the tint packet at `0x02AE9690` and its copies
 ⁴, with the tail floats at `+0x280` and `+0x284`⁵, sets a
  256 × 224 rectangle⁶ and submits the packet through `0x003A35E0`.
- It zeroes `0x02AE9650`-`0x02AE9657` and stores 1.0 at `0x02AE9668`, `0x02AE9670` and `0x02AE9674` (`0x0036FA60`,
  `0x0036FAA9`-`0x0036FABE`; the store at `0x0036FAA9` is a qword, so it also writes 0 at `0x02AE966C`), and it clears the first word of the template's quad blocks 1 to 3⁷. `0x0036F550` builds the layered form from the tail fields at `+0x288` to `+0x294`.
- Its other stores are 512.0 at `0x02AE9628` and `0x02AE962C`, 1 at `0x02AE9640` and `0x02AE9644`, `0x0FFFFFF0` at
  `0x02AE9648`, the floats 0.0, 0.0, 1.0 and 0.875 from `0x00D10FC0` at `0x02AE9680`-`0x02AE968F`⁸, the qwords 5, `[0x02AEECF0]`, `0x44` and `0x1001` at `0x02AE96E0`,
  `0x02AE96F0`, `0x02AE9700` and `0x02AE9710`, and the dword `0x5D` at `0x02AE9720`⁹.
- It then calls `0x0039D3F0`¹⁰ and submits `0x438` bytes from `0x02AE9618` through `0x003A35E0` with
  the template `0x02AE9600`'s words `+0x08` and `+0x0C` and the microprogram `0x004758E0`¹¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B4FBF` |
| ² | `0x003ACA60`, `0x0036FCB7` |
| ³ | `0x003ACA70`, `0x0036FC05` |
| ⁴ | `0x0036FAC8`-`0x0036FB36` |
| ⁵ | `0x02AE9660`, `0x02AE9664` |
| ⁶ | `0x02AE9658`, `0x02AE965C` |
| ⁷ | `0x02AE9730`, `0x02AE9820`, `0x02AE9910` |
| ⁸ | `0x0036FA22`, `0x0036FA29` |
| ⁹ | `0x0036FA77`-`0x0036FB6B` |
| ¹⁰ | `0x0036FB75` |
| ¹¹ | `0x0036FB7A`-`0x0036FB9C` |

</details>

Nothing bounds the effect against 64.

The effect a model gives comes from its `.cm` file. `0x002EDC3C`-`0x002EDC59` keep the model's `@FCP` payload (the
chunk plus `0x30`), and `0x003E56C0` reads the section at the payload's word `+0x12`, whose byte `+0xCD` is entry 0's
effect and byte `+0xCE` entry 1's. Over the 1,066 shipped `.cm` files:

| Models | `+0xCD` | `+0xCE` |
|---|---|---|
| the 26 Esper models: the 13 party summons (the shipped files `s0002` to `s0015`) and the 13 bosses (`s0019` to `s0031`), k in the party table's Esper order, Belias 1 to Zodiark 13 | k | 13 + k |
| The Undying (`m1208`) | 27 | 27 |
| Omega Mark XII (`m1279`) | 28 | 28 |
| 695 other models | 0 | 0 |
| 343 models whose word `+0x12` is 0, so `0x003E56C0` returns 0 | - | - |

The other writers of the effect byte store 0 (`0x003B53C0`, `0x003B4DA0` at `0x003B4DEF`, `0x003B5180` at `0x003B5222`).
So records 0 to 27 are the ones a model reaches. Records 28 to 63 all hold scale 100 for all six bytes and the tint
`80 80 80 20`, and no shipped model names them.

## Modding notes

- No reader checks a tag, so the first bytes can be anything; `summoneffectdata.bin` has no tag.
- `soundfoottable.bin`: keep the count word at 32 unless set B moves; a surface above 31 reads past the
  set it indexes.
- `eventvib.bin`: end each track with a zero-duration pair; levels are bytes, durations count steps of the
  accumulator. A pattern number at or past the count is ignored.
- `menubtlwndinfo.bin`: keep at least 15 entries; the window-kind map reaches entry 14.
- `key_signal_data.bin`: every scene id a menu asks for must exist, or the game faults; keep the three
  section offsets in the header in step with the sections.
- `questbase.bin`: the window text id is `0xA000 +` the text index, at most `0x1FFF`.
- `summoneffectdata.bin`: the file must be exactly 672 bytes, the size of its fixed buffer; scales are
  hundredths.

## Related

- [File size tables](file-size-tables-fst.md): the kind and id sizes these requests use.
- [File requests and the read queue](file-requests-and-the-read-queue.md): the request path.
- [Battle and menu text tables](battle-text-tables.md): the text ids the legend and quest windows resolve.
- [Weather](../World-Areas-And-Travel/weather.md): the variant flag that selects footstep set B.
- [The .bin families under ps2data](ps2data-bin-families.md): every other `.bin` family.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 3 calls with 1 other topic</summary>

**World, areas and travel** (explained on [ps2data bin families](ps2data-bin-families.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0032E400`](../Graphics/effect-file-list.md) (on effect file list) | is called by | [`0x00378540`](../World-Areas-And-Travel/area-flags-navimapdata.md) (on area flags navimapdata) |
| [`0x0032E620`](../Graphics/effect-file-list.md) (on effect file list) | is called by | [`0x00378540`](../World-Areas-And-Travel/area-flags-navimapdata.md) (on area flags navimapdata) |
| [`0x0036A190`](resource-lifecycle.md) (on resource lifecycle) | is called by | [`0x00378540`](../World-Areas-And-Travel/area-flags-navimapdata.md) (on area flags navimapdata) |

</details>
