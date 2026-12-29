[Home](../../README.md) / [Game files and data tables](README.md) / ExFont sheets (.btm)

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| ExFont sheets (.btm): the 4-bit glyph cells of the six staff-roll faces, how they are loaded and how a glyph finds its cell | format | Game files and data tables | Image files | The six headerless ExFont/font_stf_*.btm sheets: 4-bit glyph cells packed back to back and located only by the glyph tables in fontpack_fs.bin, the loader that binds them to sheet slots 7 to 12 and sets their ready bits, the glyph lookup that rounds each cell to a power of two, the staff-roll task that requests and waits for them, the twelve shipped copies, and the rules a replacement sheet must follow. | 0x00365810, 0x00D10C98, 0x022CBE00, 0x022CBBB0, 0x00364950, 0x003658F0, 0x003643A0, 0x00366080, 0x00364380, 0x003657E0, 0x00364210, 0x003649A0, 0x00474650, 0x003A1F20, 0x0053EB90, 0x0053E0B0, 0x002DF9A0, 0x0017FC00, 0x001E7F90 |

## What the player sees

The staff roll's text lines are set in six faces, three typefaces each with a drop-shadow companion, but the game
never runs the function that adds those lines, so they do not appear. The `.btm` sheets are the PS2-era pixel cells of
those faces. A line with a shadow is drawn twice, the shadow face first and the face over it; the quad the remaster
puts on screen takes its pixels from the matching `font_stf` font of the [font list](../Menus-And-HUD/fonts.md), and the sheet
cell goes into the GS packet path beside it.

## Where it comes from

The sheets are kind-7 resources `0xDA` to `0xDF` in the archive folder `ps2data/image/ff12/myoshiok/<lang>/exfont/`.
`0x00365810` maps a sheet slot to its resource id through the twelve-entry table `0x00D10C98`:

| Slot | Id | File |
|---:|---|---|
| 1-6 | `0x82`-`0x87` | no file: the path arrays hold null and every size table holds -1 |
| 7 | `0xDA` | `font_stf_a_normal.btm` |
| 8 | `0xDB` | `font_stf_a_shadow.btm` |
| 9 | `0xDC` | `font_stf_b_normal.btm` |
| 10 | `0xDD` | `font_stf_b_shadow.btm` |
| 11 | `0xDE` | `font_stfc_normal.btm` (`font_stf_c_normal.btm` in the `kr` and `cn` arrays) |
| 12 | `0xDF` | `font_stf_c_shadow.btm` |

The kind-7 path array is chosen per locale id by `0x002DF9A0`. Locale ids 1-6 and the default array name the
`in` sheets, id 8 the `ch` sheets, ids 7 and 11 `kr` and `cn` sheets. The glyph tables that locate the cells come
from `packfiles/fontpack_fs.bin` (kind 7, `0xD2`): the `us` copy for ids 1-6, `kr`, `ch` and `cn` for 7, 8 and 11,
and `in` for the default.

A sheet is only a run of letter pictures with no index of its own. The game finds a letter by looking its code up in
that face's glyph table in `fontpack_fs.bin`, which gives the letter's size and where its picture starts in the sheet.

## Layouts

All multi-byte fields are little-endian.

A sheet has no header, magic or count. It is a run of glyph cells, each `roundW x roundH` texels at 4 bits per
texel, rows of `roundW / 2` bytes, where `roundW` and `roundH` are the glyph record's width and height rounded
up to 8, 16, 32, 64 or 128. A cell starts at its glyph record's sheet offset.

The glyph tables, as `0x003643A0`, `0x00366080` and `0x00364210` read them:

Fontpack_fs.bin (offsets from the file start; `0x003643A0` binds them into the font state):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | fontBlock | offset of the font block, `0x40`; to state `+0x008` |
| `+0x04` | `u32` | palettes | offset of the palette block; to state `+0x190` |
| `+0x08` | `u32` | sheet0 | offset of face 0's sheet; to state `+0x110` when that slot is empty |
| `+0x0C` | `u32` | sheet0Copy | the same value as `+0x08` in all six files; read by no function |
| `+0x10` | `u32` | sheet2 | offset of face 2's sheet; to state `+0x120` when empty |
| `+0x14` | `u32` | sheet3 | offset of face 3's sheet; to state `+0x128` when empty |
| `+0x18` | `u32` | sheet4 | offset of face 4's sheet; to state `+0x130` when empty |
| `+0x1C` | `u32` | end | `0xFFFFFFFF` in all six files; read by no function |
| `+0x20` | `u8[32]` |  | `0xFF` in all six files; read by no function |

Palette block (640 bytes, from `+0x04` to `+0x08`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32[160]` | colours | R, G, B, A bytes, alpha on the PS2 scale (at most `0x80`), ten rows of 16 |

Font block:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i16` | tableCount | number of glyph tables walked by `0x00366080` |
| `+0x02` | `i16` | value | rounded up to even and doubled into state `+0x244` |
| `+0x04` | `...` | table 0 | first glyph table |

Glyph table:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i32` | next | offset of the next table from this one |
| `+0x04` | `i32` | glyphCount | number of 12-byte records |
| `+0x08` | `u8[8]` |  | read by no function: the tables are reached through the state's table pointers (`+0x10` + 8 x face, set by `0x00366080`), and their readers `0x00366080` (`+0x00`, `+0x04`), `0x00364210`, `0x00364530`, `0x003647E0` and `0x003655F0` (`+0x04`, then the records from `+0x10`) read nothing from `+0x08` to `+0x0F`; nothing fixes its width |
| `+0x10` | `...` | records | glyphCount records |

Glyph record (12 bytes):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u16` | code | character code matched by `0x00364210` |
| `+0x02` | `u8` | cellW | glyph width in texels |
| `+0x03` | `u8` | cellH | glyph height in texels |
| `+0x04` | `u8[4]` |  | skipped by `0x00364210` |
| `+0x08` | `u32` | sheetOffset | byte offset of the cell in the sheet of the same face |

The font state is a `0x250`-byte block at `0x022CBBB0`; `0x00364950` zeroes it and stores its address in `0x022CBE00`.

Font state (pointer at `0x022CBE00`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `void*` | fontpack | the loaded fontpack_fs.bin |
| `+0x008` | `void*` | fontBlock | fontpack + u32[0] |
| `+0x010` | `void*` | tables[16] | glyph table of face n at `+0x10` + 8n |
| `+0x090` | `void*` | tableEnds[16] | end of face n's records |
| `+0x110` | `void*` | sheets[16] | .btm buffer of face n at `+0x110` + 8n |
| `+0x228` | `void*` | cacheTail | least recently used glyph cache entry |
| `+0x230` | `void*` | cacheHead | most recently used glyph cache entry |
| `+0x240` | `u32` | ready | bit n set when face n's sheet has arrived |

`0x003643A0` also sets bits `0x1`, `0x4`, `0x8`, `0x10`, `0x40000000` and `0x80000000` of `+0x240`, so faces 0, 2, 3 and 4 count as ready once the
fontpack arrives.

Both files are used as loaded. `0x003643A0` and `0x00366080` keep the addresses the
fontpack's offsets lead to in the font state, not in the file. A sheet stays in its buffer: each glyph cache
entry points into it (`sheet + sheetOffset`), and `0x003649A0` sends a cell's texels from there.

`0x00365990` sends the palette block from state `+0x190` to GS address `0x3500` as a 32-bit-colour rectangle 16
colours wide and `[+0x244]` rows high¹. The shipped font block's `value` is 9, so that is
20 rows and 1,280 bytes: the 640-byte palette block and the first 640 bytes of face 0's sheet, which follows it
in every file.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00474600`, `0x003A22A0` |

</details>

Sheet slot `s` is face `s - 1`, so the six staff-roll faces are faces 6 to 11 and their sheets sit at state
`+0x140` to `+0x168`.

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| files | 12: the six names in `in/exfont` and `ch/exfont`; no `.btm` ships in any other folder |
| distinct contents | 6; each `ch` sheet is byte-identical to its `in` sheet |
| sizes | `font_stf_a_*` 42,240; `font_stfc_normal` and `font_stf_c_shadow` 32,256; `font_stf_b_*` 29,184 |
| first four bytes | `00 00 00 00` in all 12; the first non-zero byte is at file offset `0x15` to `0x64` |
| texel values | all 16 nibble values occur in every sheet |
| size tables | 42,240 / 29,184 / 32,256 for ids `0xDA`-`0xDF` in every table except `KR` and `CN`, which hold -1 |
| `fontpack_fs.bin` tables | 12 in every copy; faces 6 to 11 are the staff-roll faces |
| glyphs per face (`in`, `ch`, `kr`, `cn`) | 78: `A`-`Z`, `a`-`z`, `,.!?`, `1`-`0`, `&*-_\|:'"()/` and `・` (U+30FB) |
| glyphs per face (`us`, `it`) | 78 in faces 6 and 7; 127 in faces 8 to 11, the 78 followed by 49 accented Latin letters (`À` to `ß`) |
| cell packing (`in` tables against the `in` sheets) | cells in table order, back to back, no gaps or overlaps, ending exactly at the end of each sheet |
| rounded cell sizes | 16 x 32, 32 x 32, 32 x 64 and 64 x 32 in faces 6 and 7; 16 x 32 and 32 x 32 in faces 8 to 11 |
| `us` faces 8 to 11 | the first 78 records equal the `in` records; the 49 extra cells lie wholly past the end of the 29,184- and 32,256-byte sheets |

[`btm-exfont-bitmaps-btm-rows.tsv`](btm-exfont-bitmaps-btm-rows.tsv) lists the 12 sheets, with size,
SHA-256, face, slot, kind-7 id and the locale ids that load each with their size-table entries, then the
1,132 cells the glyph tables place in them: the tables that place the cell, its code and character, cell and
rounded size, sheet offset and length, whether it lies inside the sheet, its SHA-256 and non-zero texels,
and how often each language's staff-roll text asks for its code.

- Each cell is the PS2-era pixel pattern of one staff-roll letter. The `in` sheets, read by locale ids 0
  to 6, 9 and 10, are asked for 38 of the 78 cells of font A (faces 6 and 7), 63 of font B (faces 8 and 9)
  and 66 of font C (faces 10 and 11); the `ch` sheets, read by id 8, for 35, 63 and 63.
- Each of the others is fetched by no line: no staff-roll line set in its font, in any language that loads
  the sheet, holds its code once `0x003647E0` has taken out the codes `0x01`-`0x03`, `0x20` and `0x3000` and
  the `0x7B` escapes (no shown line holds a code from `0x04` to `0x1F`). The TSV names those languages per
  cell.
- The 49 cells that only the `us` tables place in faces 8 to 11 start 512 to 20,992 bytes past the end of
  their sheet; the TSV marks them out of range. No staff-roll line of locale ids 1 to 6, the ids that use
  the `us` tables, asks for them, so they are never fetched.
- Inside each sheet the 78 cells of a table cover every byte exactly once, and every code a staff-roll line
  asks for has a record in its font's table, for every locale id.
- Faces 0 to 5 hold 36, 1, 10, 31, 12 and 1 records in the `ch`, `cn` and `kr` tables, the same with 45 in face 3 in
  `in`, and 92, 0, 10, 150, 12 and 0 in `us` and `it`, whose two copies are identical.

Every glyph record of the 12 tables in the five distinct `fontpack_fs.bin` contents, with the folders that hold each:

| table | rows | one row per |
|---|---:|---|
| [`btm-exfont-bitmaps-fontpack-glyphs-rows.tsv`](btm-exfont-bitmaps-fontpack-glyphs-rows.tsv) | 3,178 | glyph record: face, the table's offset, count and bytes `+0x08` to `+0x0F`, index, code and character, cell and rounded size, bytes `+0x04` to `+0x07`, sheet offset and cell length |

</details>

## Loader behaviour

### Requesting a sheet

`0x00365810(slot, mode)` does nothing while `0x022CBE00` is null. When face `slot - 1` has no sheet yet, it takes the
size from the size table (`0x0032E400(7, id)`, `0x00365882`), allocates it (`0x002497E0` when `mode` is 0,
`0x00249810` otherwise), stores the buffer at state `+0x110 + 8 x (slot - 1)` and files a kind-7 request¹ whose completion is `0x00364380` with `slot - 1` as its value. It never checks the size.
In both cases it then passes `slot + 10`, the `font_stf` font ids 17 to 22, to `0x0017FC00`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032E620`, `0x003658C7` |

</details>

`0x0017FC00(id)` registers the font with the text renderer at `[0x01F811F8]`: `0x001E7F90` takes a 16-byte
record from the renderer's list at `+0xE70`, fills it with `{id, 0x20 * n + id, 0, 2}` (`n` the
first dword of the object at `[0x01F81200]`) and files it under the key `(2 << 32) | id` in the tree at
`+0xF30`, adding the key when it is missing¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E78D0` |

</details>

`0x0017FC00` reads `n` with no null test of `[0x01F81200]`¹. `0x001E7F90` does not test the
record it takes: `0x001BA860` returns null when the list's count `+0x48` is 0², and the first store
at `0x001E7FD2` then faults. A key already in the tree keeps its node, whose record pointer `+0x28` is replaced
by the new record³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B5FC5`, `0x001FDF70` |
| ² | `0x001BA887` |
| ³ | `0x001E805E` |

</details>

`0x00364380` ORs `1 << (slot - 1)` into the ready word¹ and returns at once when the state pointer is
null. `0x003657E0(slot)` reads that bit. `0x00365810` does not request a face whose buffer is already set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00364393` |

</details>

`0x00365570(slot)`, run by `0x0053EEA0`, gives a face back: it frees the sheet¹, clears its ready bit
and unregisters the font id `slot + 10`². `0x00365990()`, run by `0x00252840`, `0x002528A0`,
`0x00252990`, `0x00252A20` and the frame's UI step `0x00252A70`, acts only while bit `0x40000000` of the ready word is set:
it calls `0x0039BD50(0x34E0)` and uploads the buffer at state `+0x190` with `0x00474600(buffer, 0x3500, 0, 0x10,
[+0x244])`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003697F0` |
| ² | `0x0017FC70` |

</details>

`0x00474600` passes `0x003A22A0` its own second to fourth arguments unchanged, the rows and the buffer on the stack, and a
local of 16 zero bytes followed by the address of the `0x18`-byte entry `0x02EBEFC0 + 0x18 * [0x02EBEFF0]`; it then calls
`0x003A1DB0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00474604`-`0x00474641` |

</details>

### The glyph tables

`0x00365DD0()`, run by `0x00364950`, allocates the glyph cache: `0xA00` bytes, 64 entries of `0x28` bytes linked both
ways, each with `0xFF0000` at `+0x10`, kept at `+0x220`, with the first entry at `+0x228` and the last at `+0x230`;
`0x003644B0` links the same entries in this order again, the one before at `+0x00` and the next at `+0x08`, and empties
them: the key `+0x10` becomes `0xFF0000`, and the texel pointer `+0x18` and the record pointer `+0x20` become 0.

`0x003644B0` does nothing without the state block `[0x022CBE00]` or without the cache¹; the area
controller runs it, through `0x00365980`, when it closes².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003644B0`-`0x00364521` |
| ² | `0x002801AF` |

</details>

`0x00364950` points `0x022CBE00` at the state block and calls `0x003658F0`, which requests `fontpack_fs.bin` with the
completion `0x003643A0`. That completion stores the font block pointer and calls `0x00366080`, which stores each
table's address at `+0x10 + 8n` and the end of its records at `+0x90 + 8n`, stepping by each table's `next`
offset.

`0x003658F0` does nothing while `0x022CBE00` is null or the fontpack pointer `+0x000` is already set¹. Otherwise it takes the size from the size table (`0x0032E400(7, 0xD2)`), allocates it²,
stores the buffer at `+0x000` and files the kind-7 request³ with no check of the size.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036591E`, `0x00365924` |
| ² | `0x004745D0` |
| ³ | `0x0032E620`, `0x00365967` |

</details>

`0x004745D0(size)` calls `0x0036C1D0(3, 0x10)`, allocates the size with `0x0036A100` and calls `0x0036C140` before it returns
the buffer¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004745D6`-`0x004745F4` |

</details>

`0x003643A0` returns at once while `0x022CBE00` is null¹ and reads the fontpack pointer `+0x000` with no
null test². Beside the font block pointer it stores the palette block pointer at `+0x190`, calls
`0x00366080`, sets bits `0x40000000` and `0x80000000` of `+0x240`³ and binds faces 0, 2, 3 and 4. For
each it fills the sheet slot only while that is null, and sets the face's ready bit and registers its font id
(`0xB`, `0xD`, `0xE`, `0xF`, through `0x0017FC00`) either way⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003643AE` |
| ² | `0x003643B7` |
| ³ | `0x003643D2` |
| ⁴ | `0x003643E5`-`0x0036449E` |

</details>

`0x00366080` also stores the font block's `value`, rounded up to even and doubled, `(value + (value & 1)) * 2`, at
`+0x244`¹. It stores table 0 whatever `tableCount` holds and checks no count: with more
than 16 tables the table pointers run on into the ends at `+0x90`, and the ends into the sheets at `+0x110`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036608E`-`0x0036609F` |

</details>

### The staff-roll task

`0x0053EB90` requests slots 7 to 12 with mode 1¹ and the logo picture `sf_logo_c.tm2` (kind 7,
`0x47`). On later updates it returns until `0x003657E0` reports all six slots ready². `0x0053ED10`
starts it (through `0x00511540`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0053EC9A` |
| ² | `0x0053EBF3` |

</details>

On its message 1 `0x0053EB90` also stores itself in the task pointer `0x02CA8A78`¹, calls `0x0016D6A0`, a
bare `ret 0` that does no work², and requests text groups 25 and 26 through `0x002FA560` when they are
not resident³. It requests the logo only while `0x02CA8A88` is 0: through `0x002493D0` on a
request group from `0x00249580`, storing the picture in `0x02CA8A88` and closing the group⁴.
It ends with `0x00247950(task, 0)`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0053EC58` |
| ² | `0x0053EC5F` |
| ³ | `0x0053EC64`-`0x0053EC8B` |
| ⁴ | `0x0053ECA6`-`0x0053ECEE` |
| ⁵ | `0x0053ECF3`-`0x0053ECF8` |

</details>

`0x00249580` returns 0 when its twelve records at `0x02090790` are all taken¹, and `0x0053EB90` passes that to
`0x002493D0` and `0x00249410` without a test; for 0 the first of them faults at address `0x18` when it counts the file on
the group². Only for a file with no size, which is not counted, does the fault come in `0x00249410`, which
sets bit `0x2` of the dword at the group's address³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002495A0` |
| ² | `0x002492F8` |
| ³ | `0x00249425` |

</details>

A later update also returns until text groups 25 and 26 are resident¹ and until message 16
has set its `+0xC0` to 1². Then it clears `0x02CA8A78` and releases itself³. Other messages go to `0x005C5230`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0053EC07`-`0x0053EC25` |
| ² | `0x0053EBCF`, `0x0053EC2B` |
| ³ | `0x0053EC3A`, `0x0053EC41` |
| ⁴ | `0x0053EBCA` |

</details>

The drawing task `0x0053E0B0` passes each line to `0x003649A0`: when the line asks
for a shadow, first with its face index plus 1 (the shadow face) at an offset, then with the face index.

### Finding and drawing a cell

`0x003649A0` draws nothing for a face whose ready bit is clear. For each character it takes a cached entry¹ or calls `0x00364210(code, face)`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00365FD0` |

</details>

- `0x00364210` first recycles the least recently used cache entry: it moves the head of the list at
  `[0x022CBE00] + 0x228` to the tail `+0x230` and, when the entry held texels, clears it (key `0xFF0000`, texel and
  record pointers null)¹.
- It then scans face `n`'s table for the code and returns null when it is absent², so that character
  is skipped and the recycled entry stays as the first step left it: empty when it held texels, while an entry
  whose texel pointer was already null keeps its key and record³. The table pointer
  `[+0x10 + 8n]` is read with no null test⁴, so a face with no table faults there.
- It rounds `cellW` and `cellH` each with `r = v <= 8 ? 8 : v <= 16 ? 16 : v <= 32 ? 32 : v <= 64 ? 64 : 128`
 ⁵.
- The entry gets the record, the rounded size and `sheet + sheetOffset`, or a null texel pointer when face
  `n` has no sheet. No offset is checked against the sheet's size. It also gets the code at `+0x10`, the face
  at `+0x12` and 1 at `+0x13`⁶, and `0x00364210` returns the entry⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036422B`-`0x00364272` |
| ² | `0x003642A1` |
| ³ | `0x00364260` |
| ⁴ | `0x00364280` |
| ⁵ | `0x003642D0`-`0x00364342` |
| ⁶ | `0x003642AF`-`0x003642CB` |
| ⁷ | `0x0036435D`, `0x00364371` |

</details>

For a cell with texels, `0x003649A0` builds a GS upload of `roundW x roundH` texels in pixel format `0x14`
(4 bits per texel, `0x00474650` at `0x00364BFF`); `0x003A1F20` sizes such a transfer as `width x height / 8` words,
half a byte per texel. The pen advance and the screen quad come from the `font_stf` font with id `face + 11`¹: the quad drawn through `0x0017F7C0` uses that font's glyph record for its atlas
rectangle, and only when the colour's alpha byte is non-zero.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017FD00`, `0x0017F8C0` |

</details>

In order, `0x003649A0(state)` does this, the offsets being of its one argument unless a name is given:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It selects the font: `0x0017FA10(0x3001, 0x44, flag)`, `0x0017FD00(face + 11)` and `0x0017FB00([+0x20])`, the face being the byte `+0x60` and the flag 1 for faces 0, 3 and 4 and 0 for the others. | `0x00364A20`-`0x00364A61` |
| 2 | When `0x002DDC50()` answers non-zero and the face is 6 to 11, the float `+0x04` becomes `+0x04 × 0x00254A00()`. | `0x00364A66`-`0x00364A85` |
| 3 | The word `+0x56` becomes 0 when the floats `+0x00`, `+0x04` and `+0x08` are all 1.0 and 1 otherwise; it later chooses the value sent to GS register `0x14`: `0x20` for 1, 0 for 0. | `0x00364A8B`-`0x00364AD5`<br>`0x00365069`-`0x00365087` |
| 4 | It copies the colour `+0x30` to `+0x34` and starts reading the line 4 bytes into the text at `+0x28`. | `0x00364ADA`-`0x00364AEA` |
| 5 | A character with no cache entry from `0x00365FD0` or `0x00364210`, or with no glyph record from `0x0017F8C0(code)`, is skipped. | `0x00364BAE`-`0x00364BC5` |
| 6 | The byte `+0x61` picks the palette block of the two texture words: below `0x20` the block is `0x34E0 + 4 × (byte >> 4)`, from `0x20` it is `0x3500 + 4 × ((byte - 0x20) >> 4)`, and the low four bits go in the second word; each word also holds an answer of `0x003A1FE0`, called twice on either way. | `0x00364C31`-`0x00364D81` |
| 7 | The quad: `+0x40` and `+0x44` take the glyph record's dwords `+0x10` and `+0x14` as floats, and the pen x `+0x38` first gains the record's dword `+0x20`. The corner is x `+0x38`, y `+0x3C` plus the integer `+0x50`; the width is the integer `+0x48` when it is not 0 and `+0x40` otherwise, the height `+0x4C` or `+0x44` in the same way. | `0x0017F9C0`<br>`0x0017F8E0`<br>`0x00364DA5`-`0x00364E3F` |
| 8 | Each of the four values becomes `value × +0x00`; then the width becomes `width × +0x04` and the height `height × +0x08`. Only when the float `+0x0C` is not 0 the four corners go through `0x00202B90` with the matrix at `[0x022CBE00] + 0x1E0`. | `0x00364E45`-`0x00364EE9`<br>`0x00364EC3`-`0x00364F59` |

   The four corners, the pointer `+0x20` and an out buffer then go to `0x0016D6A0`, the bare `ret 0` stub, which does
   nothing with them¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00364F5E`-`0x00364F78` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 9 | The packet sends 0 to register `0x3F`, `0x44` to `0x42`, `0x3001` to `0x47`, 5 to register 8, the two texture words to register 6, the value of step 3 to `0x14` and `0x154` to register 0. | `0x00364FAD`-`0x003650AB` |
| 10 | When the colour `+0x30` differs from the one last sent, it sends the four colour bytes with 1.0 to register 1, calls `0x0017F850` and repeats the three calls of step 1. | `0x003650AF`-`0x00365141` |
| 11 | Four vertices follow, each a word for register 3 and one for register 5. |   |

    The texture corners run from `(0.5 × 16, 0.5 × 16)` to `((b2 + 0.5) × 16, (b3 + 0.5) × 16)`,
    `b2` and `b3` being bytes `+2` and `+3` of the cell record, the cache entry's `+0x20`
   ¹; the other word puts the word `+0x54` as depth over two dwords of that out buffer, which nothing in
    the body writes, so the corners never reach it². `0x003A2020` closes the packet³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00364DA9` |
| ² | `0x00365146`-`0x00365301` |
| ³ | `0x00365309` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 12 | The pen x `+0x38` gains `advance × +0x04`, the advance being the glyph record's dword `+0x1C`; the cell record goes to `[0x022CBE00] + 0x238` and `0x0017FAE0` takes the glyph record. | `0x0017F9C0`, `0x00365364`-`0x00365382`<br>`0x00365388` |
| 13 | A packet of `0x180` entries or more is sent with `0x003A1DB0` and a new one started. | `0x00365394`-`0x003653C8` |
| 14 | The `0x0017F7C0` quad of the page's sentence takes its atlas rectangle from the glyph record's dwords `+0x08`, `+0x0C`, `+0x08 + +0x10` and `+0x0C + +0x14`, the four colour bytes, the word `+0x54` and a mode value. | `0x003653D7`-`0x003654DF` |
| 15 | The mode value is `0x1B` for face 0 with a byte `+0x61` below `0x20`, and `0x1A` or `0x1B` for face 0 above it (`0x1A` only for `0x21`); for another face it is the byte (less `0x20` from `0x20`) when the flag of step 1 is 1 and -1 when it is 0. | `0x00364CCC`-`0x00364CEA`, `0x00364D84`-`0x00364DA1`, `0x003654A9` |
| 16 | At the end of the line it calls `0x0017F850`, and `0x003A1DB0` when a character was added since the last send of step 13. | `0x00365399`, `0x003653CD`, `0x00365539`-`0x0036554B` |

### Control codes and measuring

`0x003649A0` reads the line as 16-bit codes and hands each to `0x003647E0` first¹, which
consumes the codes `0x01`-`0x03`, `0x20` and `0x3000` and the escape `0x7B`, returns `0x0000` at the end of
the line, and returns any other code, `0x04`-`0x1F` among them, for drawing. `0x00364530`
walks the same codes without drawing to measure the line; `0x003656A0` calls it², and the
staff roll's line layout `0x0053DD20` measures through `0x003656A0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00364B58` |
| ² | `0x00365778` |

</details>

| Code | `0x003647E0` (drawing) | `0x00364530` (measuring) |
|---|---|---|
| `0x0000` | ends the line | ends the line |
| `0x0001` | advances the pen `+0x38` by the width of the face's `0x30` cell: the font's advance `+0x1C` through `0x0017F9C0`, times the scale `+0x04` | the same |
| `0x0002` | sets the byte `+0x33` to a fifth of `+0x37`, unless `+0x63` bit `0x1` is set | skipped |
| `0x0003` | sets `+0x33` to `+0x37`, unless `+0x63` bit `0x1` is set | skipped |
| `0x0020` | advances by the renderer's space width `0x0017F920(1)` times the scale | the same |
| `0x3000` | advances by `0x0017F920(0)` times the scale | the same |
| `0x007B` | `0x00366110` reads the escape up to its `0x7D`, with its last argument 1 | the same, with 0 |

For any other code `0x00364530` finds the face's record (the 12-byte entries at `+0x10` of the face table)
and the `font_stf` glyph (`0x0017FD00(face + 11)`, `0x0017F8C0(code)`), advances by the glyph's `+0x20`¹ plus its `+0x1C`² times the scale `+0x04`, keeps the cell size `+0x10`, `+0x14` in
`+0x40`, `+0x44` and the record at `[0x022CBE00] + 0x238`, and returns the largest `(+0x4C, or +0x44 when
that is 0) + +0x50`, times `+0x08`, it saw. At the end, with `+0x62` set, it adds the last record's byte
`+0x02` less its byte `+0x04`, times the scale, when that is positive.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017F8E0` |
| ² | `0x0017F9C0` |

</details>

The two spaces take the width of the renderer's current font, which `0x00364530` changes only at a drawn code and at
code `0x0001`¹. A space before the first of these is measured with the font set
last before the call.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017FD00`, `0x00364699`, `0x003645E0` |

</details>

A code without a record or a glyph adds no width but still counts for the height, with the cell size of the glyph
before it¹. The height's first part is cut to a whole number of 16 bits before
`+0x50` is added².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003646A3`, `0x003646B3`, `0x003646FF` |
| ² | `0x00364714`-`0x0036471E` |

</details>

`0x00366110(code, &text, state, flag)` returns at once when its first argument is `0x7D`¹. Each
pass steps the text pointer by 2, takes one letter byte and steps by 1 more, and the passes end when the 16-bit value
at the pointer is `0x7D`². An escape whose next 16-bit value is `0x7D`
has no argument. The jump table at `0x00366638` has 22 entries, for `a` to `v`; the letters other than `a`, `c`, `f`,
`h`, `i`, `k`, `n`, `p`, `r`, `s` and `v` go straight to the end test `0x003665F3`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00366110`-`0x00366114` |
| ² | `0x00366160`-`0x00366171`, `0x003665F3`-`0x00366608` |

</details>

Four letters depend on the flag. With the flag 0, `c`, `p` and `r` only step over their arguments, 4, 1 and 2 bytes¹; with the flag non-zero, `a` only steps over its
1 byte². So drawing applies the colour, palette and rotation and skips the alignment, and
measuring does the reverse.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00366383`-`0x00366396`, `0x00366407`-`0x00366416`, `0x003664E6`-`0x003664F9` |
| ² | `0x00366585`-`0x00366590` |

</details>

`s` reads two 16-bit values and stores each, as `value / 100.0`, at `+0x04` and `+0x08`; a value of 0, or no argument,
stores 1.0¹. When `0x002DDC50` answers non-zero and the face byte `+0x60` is 6 to `0x0B`, `+0x04`
then becomes `0x00254A00() * [+0x04]`². While the float `+0x00` is 1.0, the word `+0x56` becomes
0 when the floats `+0x04` and `+0x08` are both 1.0 and 1 otherwise³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003662A6`-`0x00366310` |
| ² | `0x00366317`-`0x00366334` |
| ³ | `0x00366339`-`0x0036636C` |

</details>

`c` stores its four bytes at `+0x33`, `+0x32`, `+0x31` and `+0x30`, in that order, and leaves `+0x33` alone when the
first byte is 0; with no argument it copies `+0x34` to `+0x37` over `+0x30` to `+0x33`¹. `k`
stores its byte at `+0x60` only when it is at or below the word at `+0x00` of the block at `[0x022CBE00] + 0x08`, and 0
there with no argument²; `p` stores `byte + 0x20` at `+0x61` only when the byte is at or below
the word `+0x02` of that block, and `0x20` there with no argument³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036639E`-`0x003663EB` |
| ² | `0x003661CB`-`0x003661EC` |
| ³ | `0x00366424`-`0x0036644A` |

</details>

`h` adds its signed 16-bit value to the pen x `+0x38`¹, and `v` stores its value as the pen y
`+0x3C`, or 0 with no argument². `n` sets `+0x38` to `word +0x58 + first` and `+0x3C` to
`word +0x5A + second`, or to those two words alone with no argument³. `f` stores the byte at
its offset 0 at `+0x48` and the byte at its offset 2 at `+0x4C`, or zeroes both⁴. `i` only
steps over 3 bytes⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036620D`-`0x00366221` |
| ² | `0x0036623E`-`0x00366256` |
| ³ | `0x0036646B`-`0x003664CE` |
| ⁴ | `0x00366273`-`0x00366289` |
| ⁵ | `0x0036618D`-`0x003661A9` |

</details>

`r` stores its signed 16-bit angle as a float at `+0x0C`, or 0 with no argument. For an angle other than 0 it sets the
matrix at `[0x022CBE00] + 0x1E0` with `0x00203170` and passes it to `0x00202F70` with the answer of `0x00366690(angle)`¹. `a` measures the rest of the text from `+0x28` with `0x003656A0` and sets `+0x38` to
`word +0x5C - width` for the byte 1 and to `(word +0x5C - width) / 2` for the byte 2².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00366507`-`0x0036656A` |
| ² | `0x0036659B`-`0x003665EB` |

</details>

## Modding notes

- A replacement sheet must hold every cell its face's glyph table places in it, `roundW x roundH / 2` bytes
  at each record's `sheetOffset`, and its size must match the size table entry the loader allocates from.
- Edit `fontpack_fs.bin` to add, move or resize a sheet cell; the sheet itself carries no index. The character also
  needs a glyph record in the face's `font_stf` font, which sets its drawn size; without one it is skipped.
- With the `us` glyph tables (locale ids 1-6), faces 8 to 11 list 49 accented letters whose cells lie past
  the end of the shipped `in` sheets, so drawing one reads beyond the allocation. Extend the sheet and its size
  table entry before using them.
- The `KR` and `CN` size tables list all six sheets as -1 and no `kr` or `cn` sheet ships. `0x00365810`
  files the requests without checking the size, and a −1 request completes as delivered
  ([file requests](file-requests-and-the-read-queue.md)), so those faces are marked ready without sheets.
- The shapes the remaster draws come from the `font_stf` atlases ([fonts](../Menus-And-HUD/fonts.md)); changing a
  sheet does not change them.

## Related

- [Fonts](../Menus-And-HUD/fonts.md): the `font_stf` fonts 17 to 22 whose glyph records place the drawn quads.
- [TIM2 images](tim2-images.md): the 4-bit glyph sheets of the font pack and menus.
- [File size tables](file-size-tables-fst.md): the per-language sizes the loader allocates.
- [File requests and the read queue](file-requests-and-the-read-queue.md): the kind-7 request and its completion.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 5 calls with 3 other topics</summary>

**Sound and music** (explained on [audio manager](../Sound-And-Music/audio-manager.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x001BA860`](../Menus-And-HUD/fonts-expansion-lists.md) (on fonts expansion lists) | is called by | [`0x002120E0`](../Sound-And-Music/audio-manager.md) (on audio manager) |

**Saving, loading and settings** (explained on [resource arena and relocation](resource-arena-and-relocation.md), [mrp menu resource packages](mrp-menu-resource-packages.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00247950`](as7-menu-graphics.md) (on as7 menu graphics) | is called by | [`0x00280140`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar) |
| [`0x00249410`](mrp-menu-resource-packages.md) (on mrp menu resource packages) | is called by | [`0x00582790`](../Saving-Loading-And-Settings/saving-and-loading-autosave.md) (on saving and loading autosave) |
| [`0x00249580`](mrp-menu-resource-packages.md) (on mrp menu resource packages) | is called by | [`0x00582790`](../Saving-Loading-And-Settings/saving-and-loading-autosave.md) (on saving and loading autosave) |

**Gameplay** (explained on [battle locomotion](../Movement-And-Pathfinding/battle-locomotion.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00203170`](../Graphics/legacy-ps2-gs-layer.md) (on legacy ps2 gs layer) | is called by | [`0x00339630`](../Battle-Actions/action-phases.md) (on action phases) |

</details>
