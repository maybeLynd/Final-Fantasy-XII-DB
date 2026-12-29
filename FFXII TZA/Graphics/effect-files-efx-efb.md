[Home](../../README.md) / [Graphics](README.md) / Effect files (.efx, .efb)

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Effect files (.efx, .efb): the effect containers, their chunk streams, the record kinds and the map effect bank | format | Graphics | Visual effects / Effect Files | The .efx effect stream and the .efb map effect bank: the 16-byte stream header and the three accepted versions, the chunk grammar and its seven shipped chunk types, how the loader collects runs of chunks, copies or borrows them, rewrites older 0x600 records and rebases 0x700 records, the 0xB00 record store and its ten record kinds, the EFB blob and row table, the fixed block the map's bank is read into, and counts over the shipped files. | 0x003EDAD0, 0x01EFF3B0, 0x003EE2D0, 0x003ED8A0, 0x003A79C0, 0x00333C80, 0x003A7E80, 0x004FF270, 0x003A9730, 0x003A9A70, 0x003A9EF0, 0x003AA470, 0x00500980, 0x0026FB90, 0x02F8F29D, 0x0026F470, 0x0026FAD0, 0x00377DC0, 0x003788F0, 0x00378230, 0x02ADD088, 0x002FC4A0, 0x003B38B0, 0x003B29B0, 0x003B0660, 0x003B2220, 0x02EBB738 |

## What the player sees

Every spell, summon, Quickening, hit flash, event effect and map effect (falling leaves, weather
particles, glowing water) is built from the data in these files. An `.efx` file is one effect
stream; an `.efb` file is a map's effect bank, an effect stream plus a table saying which of its
effects to start. A file the loader refuses is skipped without a message: the effect never appears.

## Where it comes from

- `.efx`: 3,288 files under `ps2data/effect_finish/<locale>/`. The file kinds that name them (the
  common and menu banks, the magic and event effects) are on the
  [size-table page](../Game-Files-And-Data-Tables/file-size-tables-fst.md).
- `.efb`: 410 files under `ps2data/efb/`. The field loader asks for one per map through `0x00377DC0`
  ([map packs](../World-Areas-And-Travel/mpk-map-pack.md)); see "The map's effect bank" below.
- Streams embedded in other files: 144 `.cm` model files carry one in their `@FEF` section
  ([resource ownership](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md)), and
  387 `.mpk` map packs carry one each. The 531 paths are listed in
  `effect-files-efx-efb-efx-embedded-stream-files.txt`.

Every stream is parsed by `0x003EDAD0(stream, size)`. Six builders call it, each after making an
effect context from a `0x890`-byte template whose byte `+0` is the context type (the context
itself is on the [resource ownership](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md)
page). Five pass the stream's own `+0x0C` as the size; the EFB loader passes the blob size.

| Type | Builder | Call | Template flags `+2` |
|---:|---|---|---|
| 1 | `0x002FC4A0` | `0x002FC5D2` | 0 |
| 2 | `0x0026FB90` (the EFB loader) | `0x0026FCEE` | `0x0C` |
| 3 | `0x003B38B0` (the `@FEF` ticket) | `0x003B39B3` | `0x0C` |
| 4 | `0x003B29B0` | `0x003B2A75` | 0 |
| 5 | `0x003B0660` | `0x003B0745` | 0 |
| 7 | `0x003B2220` | `0x003B226D` | 0 |

## Layouts

All multi-byte fields are little-endian.

EFX stream (offsets from the magic):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[8]` | magic | "EFX0010", "EFX0009" or "EFX0008", NUL-terminated, compared as 8 bytes |
| `+0x08` | `f32` |  | 1.0 in every shipped stream; unused by the loader |
| `+0x0C` | `u32` |  | stream size, header included; the chunk walk ends here |

```
+0x10  chunks
```

Chunk:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | length | header included; the walk adds it to the cursor |
| `+0x04` | `u16` | flag | `0x100` selects the run paths; `0x101`, `0x102` and `0x103` select other routes |
| `+0x06` | `u16` | type |  |
| `+0x08` | `i32` | bias | stored at `0x02EBB738` before each record handler runs |
| `+0x0C` | `...` |  | record header, read by the record handler |
| `+0x10` | `...` |  | record payload |

| Type | Record header at `+0x0C` | Payload at `+0x10` | Handler |
|---|---|---|---|
| `0x600`, `0x610`, `0x620` | `+0x0D` u8 index (`0x600`) | `0x600`: an `0xA0`-byte record | `0x003A79C0` (`0x600`) |
| `0x700` | `+0x0C` u8 index, `+0x0E` u8 subtype | a fixed record of `0x160`, `0x200`, `0x280` or `0x300` bytes by subtype, then variable data | `0x003A7E80` |
| `0x800` | `+0x0C` u16 id, `+0x0E` u8 subtype (0 to 8) | an emitter record; id and subtype copied to `+0x280` / `+0x282` | `0x003A9730` |
| `0xA00` | `+0x0C` u16 id, `+0x0E` u8 element type | an element definition; id and type copied to `+0x42` / `+0x44` | `0x003A9A70` |
| `0xB00` | `+0x0C` u16 key, `+0x0E` u8 kind (`0x50`–`0x59`), `+0x0F` u8 slot | the record of that kind | `0x003A9EF0` |

`0x600` record (payload, `0xA0` bytes, after `0x00333C80`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8` |  | index, written by the handler from the header byte |
| `+0x0A` | `u8[11]` |  | eleven bytes |
| `+0x16` | `u8` |  | high nibble: index of the last non-zero byte of the eleven (0 when all are 0), recomputed at load |
| `+0x2C` | `u32[29]` |  | slots, reset to the encoded null at load |

EFB file:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[8]` | magic | "EFB0001" or "EFB0002" |
| `+0x08` | `u16` |  | blob count |
| `+0x0A` | `u16` |  | row count |
| `+0x0C` | `u32` |  | 0 in every shipped file |
| `+0x10` | `blobs` |  | { u32 size; 12 bytes; EFX stream[size] } x blob count |

```
then   rows     row count rows
```

EFB row (type 3, `0xA0` bytes):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8` |  | row type: 3 instantiates; 1 is a `0x60`-byte row that is stepped over |
| `+0x01` | `u8` |  | must be 1, or the walk stops |
| `+0x04` | `u8` | channel |  |
| `+0x05` | `u8` |  | definition id; in an EFB0002 bank the lookup uses 0 and the instance's `+0x373` gets this + 1 |

```
+0x07+s u8  enable byte for weather slot s (1 to 3)
```

The `0xB00` kinds, each built by the record store as `alloc(size)`, then `ctor`, then `loader`:

| Kind | Object | Ctor | Loader |
|---:|---:|---|---|
| `0x50` | `0x48` | `0x005019D0` | `0x00502CB0` |
| `0x51` | `0x1C` | `0x00503790` | `0x00503880` |
| `0x52` | `0x1D0` | `0x00500B70` | `0x00500C00` |
| `0x53` | `0xC0` | `0x005014B0` | `0x00501520` |
| `0x54` | `0x190` | `0x004354E0` | `0x00436D00` |
| `0x55` | `0x20` | `0x00503C50` | `0x00503CD0` |
| `0x56` | `0x20` | `0x00503D50` | `0x00503E30` |
| `0x57` | `0x30` | `0x00503F50` | `0x00504060` |
| `0x58` | `0x20` | `0x00504170` | `0x00504230` |
| `0x59` | `0x30` | `0x005042C0` | `0x00504350` |

`0x00500B70(node, data)` stores two answers of `0x0020E620(0)` at `+0x00` and `+0x04`, 0 at `+0x08`, the data's first word
at `+0x0C` and its bytes `+0x02` and `+0x03` at `+0x0E` and `+0x0F`¹. It clears bit `0x1` of
the byte `+0xA3`, stores 0 in the qwords `+0xB0` and `+0xC0`, the byte `+0xA2`, the `0x80` bytes from `+0x148` and the
qword `+0x10`, and ends in a jump to `0x00500AA0(node)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00500B80`-`0x00500BB1` |
| ² | `0x00500BB6`-`0x00500BEA` |

</details>

The kind-`0x54` mesh record's layout is on [effect element types](effect-element-types.md). The
case-by-case load and destroy arms are in [`effect-element-runtime-switch-family-record-store-5x.tsv`](effect-element-runtime-switch-family-record-store-5x.tsv).

### Columns of effect-element-runtime-switch-family-record-store-5x.tsv

One row per `0xB00` kind, 10 rows, `0x50` to `0x59`.

| Column | Holds |
|---|---|
| `case_value` | the kind byte, `0x50` to `0x59` |
| `selector_byte` | the record byte the three dispatchers switch on: `+0xE`, the kind byte, on all 10 rows |
| `load_handler` | the loader for the kind, the arm `0x00500980` jumps to for case kind minus `0x50`; the same as the Loader column above |
| `destroy_handler` | the function the destroy dispatcher `0x00500850` reaches for the kind; `(via thunk ...)` when its arm jumps to a one-jump thunk first (kinds `0x50` and `0x52` to `0x54`) |
| `load_role` | what the loader reads from the stream and where it stores it in the node, with the functions it calls and their addresses |
| `destroy_role` | what the destroy body frees or clears, field by field, and for kinds `0x50` and `0x52` to `0x54` that the loader runs it first as a reset |
| `evidence` | the instruction addresses and ranges read for the load and destroy bodies, with a destroy body's size in bytes (`B`) |
| `node_size` | the bytes the arm of `0x003A9EF0` allocates for a new node (`mov ecx, size` before `call 0x0036A100`), the Object column above |
| `find_or_create_arm` | the address of that arm in `0x003A9EF0`'s jump table (kind minus `0x50`); each allocates `node_size` bytes, calls `ctor` and then the loader |

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| `.efx` files | 3,288, 4,579,689,088 bytes, 1,840 to 25,310,800 bytes each, all under `ps2data/effect_finish` |
| `.efb` files | 410, 226,292,720 bytes, 7,584 to 4,444,528 bytes each, all under `ps2data/efb` |
| banks a zone can load | 388: `0x00377DC0` is called with kind 4 (`0x00378B1A`) and keeps the zone pack's file name without its extension (`0x00377E64`-`0x00377E83`), so of the 550 zone packs 388 name a shipped bank and 162 name no shipped bank (that read fails and frees its block). The other 22 banks match no zone pack: `alc0201`, `alc0202`, `alc0204`, `bds0102`, `bds0105`, `bds0106`, `bds0108`, `bul0103`, `rbl0102`, `rbl0114`, `rbl0118`, `rbl0120`, `rbl0123`, `rbn0105`, `rbn0106`, `rdl0105`, `rdl0110`, `rwf0102`, `rwf0104`, `rwf0108`, `vic0103` and `vic0104`. No other path requests a bank: the folder string `PS2Data\efb\` (`0x00D11110`) is read only by `0x00377DC0` (`0x00377E8A`-`0x00377EA3`), whose one caller is `0x00378A60` (`0x00378B2B`), so those 22 are never loaded |
| embedded streams | 144 `.cm` and 387 `.mpk` files, one stream each |
| streams | 4,229; every chunk walk ends exactly at `+0x0C`; `+0x08` is 1.0 in all |
| `.efx` magics | `EFX0010` 3,284, `EFX0008` 4 (`l0000.efx` in four locales) |
| stream magics | `EFX0010` 4,221, `EFX0008` 7, `EFX0009` 1 |
| `.efb` | all `EFB0002`; one blob each, its size equal to the stream's `+0x0C`, its 12 header bytes zero; `+0x0C` zero |
| `.efb` rows | 2,615, all type 3 with byte `+1` = 1; channels 0 to 63; row count equal to the header word in all 410 |
| every `.efb` | one row each in [`effect-banks-efb-files-rows.tsv`](effect-banks-efb-files-rows.tsv), 410 rows: size, SHA-256 prefix, magic, blob and row counts, the stream's magic and size, its chunks by type, that the rows end at the file end (all 410), the zone pack whose name it shares, and the fields that load it |
| which fields load a bank | `0x00331990(field)` requests the field's block pack (mode 0, `0x003319A4`) and its own pack (mode 1, `0x003319BF`), and each request asks for the bank of that pack's name (`0x00378B2B`), so a bank is the effects of the fields whose `map_ref.bin` row names its pack. The table gives those fields under `fields_own` and `fields_block`: all 388 banks with a zone pack are loaded by at least one field |
| every bank row | one row each in [`effect-banks-efb-rows.tsv`](effect-banks-efb-rows.tsv), 2,615 rows: bank, index, type, byte `+1`, channel, definition id, the three weather enable bytes and the row's 160 bytes in hex |
| chunks | 242,875, all flag `0x100` |
| chunk types | `0x620` 62,605; `0x800` 53,351; `0xA00` 48,868; `0xB00` 40,750; `0x610` 14,937; `0x700` 13,928; `0x600` 8,436 |
| `0x600` | bias `0xA0` in all |
| `0x700` subtypes | 0: 13,224; 1: 520; 2: 120; 3: 64; the bias equals the subtype's fixed size in all |
| `0x800` subtypes | 0: 2,153; 1: 41,058; 2: 1,237; 3: 2,502; 4: 620; 5: 2,810; 6: 26; 7: 2,203; 8: 742 |
| `0xA00` | 55 distinct element types; payload byte `+0` is 0 in all |
| `0xB00` kinds | `0x52` 16,862; `0x56` 6,746; `0x50` 5,810; `0x51` 5,352; `0x54` 2,733; `0x57` 1,843; `0x58` 746; `0x53` 374; `0x59` 284; `0x55` 0 |
| `0xB00` keys | key 0 in all; slot byte never 0; no kind and slot pair repeats within a stream |

Every shipped `.efx` file and every chunk of its stream, then every chunk of the 410 `.efb` streams and of the 531
embedded streams, read with the layouts above. Each `.efx` file is one stream with no second `EFX` magic inside it,
its size equals its `+0x0C`, and its walk ends there. Each `.efb`, `.cm` and `.mpk` file holds exactly one `EFX`
magic and so one stream: in a `.efb` file it is at file offset `0x20`, inside the file's one blob.

The 242,875 chunks are 157,819 in the `.efx` files, 40,574 in the `.efb` streams and 44,482 in the embedded streams
(5,756 in the 144 `.cm` files and 38,726 in the 387 `.mpk` files). For the 1,396 entries of
[`effect-file-list.tsv`](effect-file-list.tsv) whose file ships, the `chunks`, `elements` and `textures` cells match
the `.efx` rows.

| table | rows | one row per |
|---|---:|---|
| [`effect-files-efx-files.tsv`](effect-files-efx-files.tsv) | 3,288 | `.efx` file |
| [`effect-files-efx-chunks-ch.tsv`](effect-files-efx-chunks-ch.tsv) | 8,603 | chunk of a file in the `ch` folder |
| [`effect-files-efx-chunks-cn.tsv`](effect-files-efx-chunks-cn.tsv) | 8,603 | chunk of a file in the `cn` folder |
| [`effect-files-efx-chunks-de.tsv`](effect-files-efx-chunks-de.tsv) | 6,900 | chunk of a file in the `de` folder |
| [`effect-files-efx-chunks-es.tsv`](effect-files-efx-chunks-es.tsv) | 6,899 | chunk of a file in the `es` folder |
| [`effect-files-efx-chunks-fr.tsv`](effect-files-efx-chunks-fr.tsv) | 6,822 | chunk of a file in the `fr` folder |
| [`effect-files-efx-chunks-in.tsv`](effect-files-efx-chunks-in.tsv) | 1,511 | chunk of a file in the `in` folder |
| [`effect-files-efx-chunks-it.tsv`](effect-files-efx-chunks-it.tsv) | 6,818 | chunk of a file in the `it` folder |
| [`effect-files-efx-chunks-jp.tsv`](effect-files-efx-chunks-jp.tsv) | 81,506 | chunk of a file in the `jp` folder |
| [`effect-files-efx-chunks-kr.tsv`](effect-files-efx-chunks-kr.tsv) | 8,603 | chunk of a file in the `kr` folder |
| [`effect-files-efx-chunks-uk.tsv`](effect-files-efx-chunks-uk.tsv) | 2,554 | chunk of a file in the `uk` folder |
| [`effect-files-efx-chunks-us.tsv`](effect-files-efx-chunks-us.tsv) | 19,000 | chunk of a file in the `us` folder |
| [`effect-files-efb-chunks.tsv`](effect-files-efb-chunks.tsv) | 40,574 | chunk of the stream of a `.efb` file |
| [`effect-files-embedded-chunks.tsv`](effect-files-embedded-chunks.tsv) | 44,482 | chunk of the stream embedded in a `.cm` or `.mpk` file |

The file table's columns:

| Column | Meaning |
|---|---|
| `path`, `folder`, `group` | the path, its language folder and its sub-folder (`chara`, `common`, `event`, `magic`, `menu`) |
| `bytes`, `sha256` | the file size and its SHA-256 |
| `magic`, `version` | the magic and the version `0x003EDAD0` sets for it: 10 for `EFX0010`, 8 for `EFX0008` |
| `float_0x08`, `stream_size` | the header's `+0x08` as an `f32`, and its `+0x0C` |
| `walk_ends_at_stream_size`, `trailing_bytes` | `yes` when the chunk walk ends exactly at `+0x0C` (all 3,288), and the bytes after `+0x0C` (0 in all) |
| `chunks`, `chunks_0x600`, `chunks_0x610`, `chunks_0x620`, `chunks_0x700`, `chunks_0x800`, `chunks_0xA00`, `chunks_0xB00` | the chunk count, then the count of each of the seven chunk types, by the type word `+0x06` of each chunk in the walk |
| `kinds_0xB00` | the `0xB00` records by kind byte `+0x0E` |
| `embedded_streams` | the offset of each further `EFX` magic inside the file; 0 in all |
| `named_by` | each resource kind and id whose path array, in any of the twelve languages, names the file, or `chara` and the lowest slot of the character table; `-` for the 43 files no entry names |

The columns of all thirteen chunk tables, the eleven `.efx` tables, the `.efb` table and the embedded table (a column
that does not apply to the chunk's type is empty):

| Column | Meaning |
|---|---|
| `path`, `chunk`, `offset` | the file that holds the stream, the chunk's position in the walk from 0, and its offset from the stream's magic, which is at file offset 0 in a `.efx` file and `0x20` in a `.efb` file, and is the file's one `EFX` magic in a `.cm` or `.mpk` file |
| `length`, `flag`, `type`, `bias` | the chunk header's `+0x00`, `+0x04`, `+0x06` and `+0x08` |
| `header_0x0C` | the four record-header bytes `+0x0C` to `+0x0F` in file order |
| `index` | `0x600`: byte `+0x0D`; `0x700`: byte `+0x0C` |
| `id` | `0x800` and `0xA00`: the `u16` at `+0x0C` |
| `key`, `kind`, `slot` | `0xB00`: the `u16` at `+0x0C`, byte `+0x0E` and byte `+0x0F` |
| `subtype` | `0x700` and `0x800`: byte `+0x0E` |
| `element_type` | `0xA00`: byte `+0x0E` |
| `entries_0x13` | `0x610`: byte `+0x13`, the `n` of its `0x30 + 4n`-byte slot (0 counts as `0x40`) |
| `record_0x00` | `0x600` and `0xA00`: payload byte `+0` |
| `record_0x0A`, `record_0x16` | `0x600`: the eleven payload bytes at `+0x0A`, and payload byte `+0x16` as the file holds it (the loader recomputes its high nibble) |
| `tex_format`, `tex_bit_0x40`, `tex_bit_0x80` | kind-`0x52` `0xB00`: the low six bits of payload byte `+0`, and 1 when its bit `0x40` or bit `0x80` is set |
| `tex_palettes`, `tex_reference`, `tex_size` | kind-`0x52` `0xB00`: the palette count byte `+2`, the reference size words `+4` and `+6`, and the width and height words `+8` and `+0x0A` |

### What each effect stream holds

These tables decode the 4,229 streams of the `.efx`, `.efb`, `.cm` and `.mpk` files, 3,087 of them different. A stream
is named by the first 12 hex digits of the SHA-1 of its bytes, and `chunk` is a chunk's offset inside it, so every row
points back at its source bytes. A stream shared by several files is written once.

| Table | Rows | One row per |
|---|---:|---|
| [`effect-streams.tsv`](effect-streams.tsv) | 3,087 | different stream |
| [`effect-stream-files.tsv`](effect-stream-files.tsv) | 4,664 | place a stream is stored, with each effect list entry that names that file |
| [`effect-timeline-records.tsv`](effect-timeline-records.tsv) | 5,303 | `0x600` record |
| [`effect-timeline-entries.tsv`](effect-timeline-entries.tsv) | 10,088 | `0x610` chunk |
| [`effect-timeline-events.tsv`](effect-timeline-events.tsv) | 50,518 | `0x620` chunk, one timeline event |
| [`effect-program-commands.tsv`](effect-program-commands.tsv) | 11,506 | command of a subtype 2 event |
| [`effect-program-opcodes.tsv`](effect-program-opcodes.tsv) | 49 | command number the shipped files use |
| [`effect-sound-commands.tsv`](effect-sound-commands.tsv) | 292 | sound bank a command `0x1F` can choose |
| [`effect-emitters.tsv`](effect-emitters.tsv) | 45,475 | `0x800` record |
| [`effect-emitter-spawns.tsv`](effect-emitter-spawns.tsv) | 5,299 | used spawn slot of an emitter |
| [`effect-definitions.tsv`](effect-definitions.tsv) | 40,861 | `0xA00` record |
| [`effect-references.tsv`](effect-references.tsv) | 74,479 | texture, mesh or other `0xB00` record an emitter or definition names |
| [`effect-resources.tsv`](effect-resources.tsv) | 33,024 | `0xB00` record |
| [`effect-sprite-records.tsv`](effect-sprite-records.tsv) | 4,321 | kind-`0x50` record: its counts and slot numbers |
| [`effect-sprite-rows.tsv`](effect-sprite-rows.tsv) | 6,998 | sprite row of a distinct record: its selectors |
| [`effect-sprite-row-values.tsv`](effect-sprite-row-values.tsv) | 6,998 | the same rows: corners, texture coordinates, colour and blend word |
| [`effect-frame-sequences.tsv`](effect-frame-sequences.tsv) | 3,622 | kind-`0x51` record: its entry counts and total ticks |
| [`effect-frame-entries.tsv`](effect-frame-entries.tsv) | 941 | entry of a distinct sequence |
| [`effect-expressions-700.tsv`](effect-expressions-700.tsv) | 47,823 | expression with an operand, in a `0x700` record |
| [`effect-expressions-800.tsv`](effect-expressions-800.tsv) | 571,893 | the same in a `0x800` record |
| [`effect-expressions-a00-part1.tsv`](effect-expressions-a00-part1.tsv) | 442,442 | the same in a `0xA00` record, first part |
| [`effect-expressions-a00-part2.tsv`](effect-expressions-a00-part2.tsv) | 441,803 | the same, second part |
| [`effect-expression-readers.tsv`](effect-expression-readers.tsv) | 974 | direct call of an expression evaluator |
| [`effect-expression-field-forms.tsv`](effect-expression-field-forms.tsv) | 767 | expression field, with the evaluators that read it |

#### From a use to its parts

[The effect file list](effect-file-list.md) gives the actions, models and script verbs
that request each kind and id. `list_kind` and `list_id` of `effect-stream-files.tsv` are those keys. A language copy
takes the row of its file name, and `language_folder` says which copy it is. Rows with `-` there are the map banks,
whose rows are in `effect-banks-efb-rows.tsv`, the models, the zone packs and `h0000.efx`.

From `stream`, a timeline event names an emitter and a definition by their `id` in the same stream. A definition or
emitter names its textures and meshes through `effect-references.tsv`, and its `chunk` is the `0xB00` record in
`effect-resources.tsv`. All 74,479 references find their record in their own stream. An emitter starts others through
`effect-emitter-spawns.tsv`.

#### Timelines

`start_entries` and `signal_entries` of a record are the bytes `+1` to `+7` and `+0x0A` to `+0x14`.
An event's `start` and `end` are frames (`+8`, `+0x0C`), and `bytes` is its whole body. Subtype 1 starts an emitter:
`emitter` is `+0x10`, `definition` is `+0x12` and `flag_14` is `+0x14`. Subtype 3 is 912 rows of controller vibration.
Subtype 2 is a command list for `0x003B8670`: `+0x10` is the command count, and each command at `+0x14` is 16 bytes,
`u8` number, a byte the code does not read, `u16` frame and 12 bytes of `operands`.

`0x003B8670(event, key, last frame, time)` answers 1 at once for a count of 0¹. It walks the
commands in order and stops, answering 1, at the first whose frame is above the whole time², or
at the end of the list³. When the whole time is not 0 it passes over a command whose frame is
at or below the third argument, the frame the list was last run at⁴. A number of 0 or above
`0x80` is passed over too⁵. An arm that has to wait ends the walk with an answer of 0⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B8692`-`0x003B86B8` |
| ² | `0x003B875D`-`0x003B8763` |
| ³ | `0x003B88F8`-`0x003B890B` |
| ⁴ | `0x003B8769`-`0x003B8771` |
| ⁵ | `0x003B8777`-`0x003B877F` |
| ⁶ | `0x003B97EA` |

</details>

#### Commands

`effect-program-opcodes.tsv` gives each number's handler, the operands its code reads (also through a function it
hands the command pointer to, such as `0x003B99D0`), the functions it calls (also on code it shares with another number)
and what it does. The player is `[0x02EC0F88]`, the current track `[0x02EBA4F0]` and the track's key its word `+8`, which
`0x0046F0A6` passes as the second argument of `0x003B8670`. `0x003326F0`, `0x003333B0`, `0x00333430`, `0x00333520`, `0x003335A0`,
`0x00333620`, `0x00333640`, `0x003339C0` and `0x00333A40` return at once when a pointer they are given is null.

Sounds come two ways. Command `0x1F` picks a bank slot, operand `+4`, or operand `+8` when that is non-zero and
`0x003A6E60(2)` returns 1. It finds the kind-`0x59` record of that slot through `0x003AA280` and loads its `sabf` data
through `0x002DF660`. All 292 slots are in their own stream. Commands `0x05` and `0x27` play a sound by id through
`0x003B99D0`, and operand `+8` chooses the position it plays from ([the choices](effect-anchors-and-targets.md)).

The handler has arms for 13 more numbers, through the index bytes `0x003B994C` and the offsets `0x003B9854`¹. Numbers `0x04`, `0x17` and `0x40` to `0x7F` share the arm that does nothing². Six
arms work on a loaded effect file kept in a slot of the current instance `[0x02F97348]`, the dword `+0x110 + 4 x`
operand `+4`; the five that read the slot do nothing when it is empty:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B8787`-`0x003B879B` |
| ² | `0x003B88F4` |

</details>

- `0x0E`¹ stores `0x002FCBF0(operand +8)` in the slot.
- `0x0F`² waits, answering 0, until `0x002FCA00(slot)` is 2.
- `0x10`³ waits the same way, then plays the slot with `0x002FCCC0`: on the instance's owner dword `+8` and
  its targets `+0x10`, or on `0x02096A20` and the list `0x02096A24` when bit `0x200` of word `+0x378` is set, with the
  instance's count byte `+0x372` in both cases⁴.
- `0x11`⁵ waits until `0x002FCA00(slot)` is 3, then calls `0x002FD0C0(slot, operand +8)`.
- `0x12`⁶ waits until `0x002FCA00(slot)` is 0 or 5.
- `0x13`⁷ releases the slot with `0x002FC340` and stores 0 in it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B8B55` |
| ² | `0x003B8B7D` |
| ³ | `0x003B8BF1` |
| ⁴ | `0x003B8C18`-`0x003B8C63` |
| ⁵ | `0x003B8C77` |
| ⁶ | `0x003B8CC6` |
| ⁷ | `0x003B8BB3` |

</details>

`0x14`¹ takes one off the instance's word `+0x3AA` per run and goes on to the next command. When the word
is 0 it first loads it with `((word +0x378 >> 4) & 0xF) * [0x01DFE0B4]`, the word `0x01DFE0B4` taken as 1 when
`0x001EDDA0()` is non-zero. If the word is still 0 it sets the instance's byte `+0x370` to 5, adds 2.0 to the current
track's time `+0x0C` and answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B8D04` |
| ² | `0x003B8D0B`-`0x003B8D7B`, `0x003B97C3`-`0x003B97EA` |

</details>

Four arms use the owner's record, `0x003326C0` of the low word of `0x003A3FD0(-1)`, and do nothing when either lookup
fails:

- `0x15`¹, with operand `+4` at 0, waits until `0x004231E0(record)` is non-zero: bit `0x80` of the dword
  `+0x0C` of the entry the record's dword `+0xC4` names, 0 when that is -1 or finds no entry².
- `0x16`³, with operand `+4` at 0, waits the same way and then calls `0x00424040(record)` unless
  `0x00423190(record)` is non-zero. `0x00423190` reads bit `0x40` of the same dword, 0 with no entry. `0x00424040` sets that
  bit and does nothing with no entry⁴.
- `0x20`⁵ calls `0x0046CC20(record, operand +4)`: operand 1 to 3 plays the actor's group 2 voice variant 0
  to 2, 4 and 5 variant 6 and 7, any other value nothing. The voice plays centred at full volume through
  `0x003A0E20(id, 0x40, 0x7F)`, past the actor's sound emitter⁶.
- `0x28`⁷ calls `0x003B3C00(dword +0x288 of the record, operand +4)` unless that dword is -1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B8D80` |
| ² | `0x004231E6`-`0x00423220` |
| ³ | `0x003B8DCB` |
| ⁴ | `0x00423196`-`0x004231D0`, `0x00424046`-`0x00424071` |
| ⁵ | `0x003B9172` |
| ⁶ | `0x0046CC24`-`0x0046CC62` |
| ⁷ | `0x003B936B` |

</details>

`0x2E`¹ clears bit `0x2` of the instance's word `+0x36A`, and `0x30`² sets bit `0x4` of that
word and calls `0x003BA150` with the float operand `+4`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B9516` |
| ² | `0x003B952E` |

</details>

#### Expressions

Each row is one
[authored expression](../Game-Files-And-Data-Tables/authored-expressions.md), 1,503,961 in all. Another 1,720,531
fields have no operand and are left out. `field` is the offset in the record's payload.

| `form` | Rows | Meaning |
|---|---:|---|
| `E` | 330,566 | a single expression |
| `G0` to `G2` | 526,523 | r, g, b of a float RGB group (`0x00430B90`) |
| `C0` to `C3` | 645,087 | r, g, b, a of an integer colour (`0x0042FDB0`) |
| `P` | 1,785 | the expression at `+0x90` or `+0xE0` of a [draw-source block](effect-element-types.md#draw-source-blocks), rebased by `0x00431770` |

| Column | Meaning |
|---|---|
| `a_kind`, `b_kind` | operand kinds, bytes `+0x0C` and `+0x0D`: 0 absent, 1 a reference, 2 or more the number of curve points |
| `a_address`, `b_address` | where the operand's data is in the stream: payload offset + stored dword + chunk bias |
| `a_data`, `b_data` | the reference's dword in hex, or the curve's `x:y` points in order, `x` in decimal and `y` in hex |
| `a_period`, `b_period`, `a_mode`, `b_mode`, `operator` | the words `+8` and `+0x0A`, and `+0x0E` split into 2, 2 and 4 bits |
| `group_modes_or_scale` | the mode bytes `+0x30` to `+0x32` of a group or `+0x40` of a colour, which set the shared-draw rules |

The values are the stored bits, because the same field layout holds integers and floats. The reader decides which:
`effect-expression-readers.tsv` lists each call of the integer `0x004314E0`, float `0x004309C0`, RGBA `0x0042FDB0` and RGB
`0x00430B90` evaluators with the field it passes, where that was resolved (858 of the 974 calls; `register` and
`field` are `-` on the other 116, 37 of them RGB). For the RGB form they follow its second argument, the source
record, because its first is the output buffer.

`effect-expression-field-forms.tsv` totals
them by definition type or emitter. A field with two forms was reached by more than one reader within two calls of
that type's methods, and the reader table has each site.

A field the load function reaches only under a condition is read only when the record's own bytes meet it. Type 2's
colour at `+0x190` needs byte `+0x4E` to be 1¹. Before it, `0x00538AB0(record, base)` runs `0x00500470`, then
`0x0042FCF0` on `+0x80`, `0x00430AF0` on `+0xD0` and `+0x110` and `0x004304F0` on `+0x150` and `+0x170`, each with `base`². The dwords `+0x188` and `+0x18C` take `0x0020E620` of the answers of
`0x003AA280(0, 0x50, byte +0x184)` and `0x003AA280(0, 0x51, byte +0x185)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00538B48` |
| ² | `0x00538ABF`-`0x00538B05` |
| ³ | `0x00538B0A`-`0x00538B4C` |

</details>

It answers the address `record + 0x1D0`¹. One record is long enough to hold that colour and has
another byte there, so its four fields are left out.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00538B62` |

</details>

### Columns of effect-banks-efb-files-rows.tsv and effect-banks-efb-rows.tsv

Every value below matches the 410 shipped `.efb` files; each holds one blob.

| Column | Holds |
|---|---|
| `sha256_16` | in the file table, the first 16 hex digits of the file's SHA-256 |
| `stream_magic` | the first seven bytes of the blob's `EFX` stream: `EFX0010` in 408 files, `EFX0008` in 2 |
| `stream_bytes` | the stream's size, its `+0x0C`, equal to the blob's size word in all 410 |
| `rows_end_at_file_end` | `yes` when the rows, read from the end of the last blob at `0xA0` bytes per type-3 row and `0x60` per type-1 row, end exactly at the file's end; `yes` in all 410 |
| `weather_1`, `weather_2`, `weather_3` | in the row table, the row's enable bytes for weather slots 1 to 3, row bytes `+0x08`, `+0x09` and `+0x0A`: 1 runs the row in that slot, 0 skips it (slot 1: 2,374 rows 1, 241 rows 0; slot 2: 2,268 and 347; slot 3: 2,171 and 444) |
| `row_hex` | the row's `0xA0` (160) bytes in file order as 320 hex digits |

### Columns of effect-sprite-records.tsv and effect-frame-sequences.tsv

`stream` and `chunk` join to `effect-resources.tsv`; `key` and `slot` repeat it. `content` joins to the row or entry
table.

| Column | Holds |
|---|---|
| `rows`, `textures`, `palettes` | the counts at `+0`, `+2` and `+3` |
| `selectable_rows` | the `u32` at `+4` |
| `texture_slots`, `palette_slots` | the slot numbers of the kind-`0x52` and kind-`0x53` records; `-` when there are none |
| `entries`, `shown`, `jumps` | the entry count, and how many show and jump |
| `ticks` | the ticks of the show entries added up |
| `bytes` | the record's size, as in `effect-resources.tsv` |

### Columns of effect-sprite-rows.tsv

| Column | Holds |
|---|---|
| `content`, `row` | the record's content and the row number from 0 |
| `flags` | the byte at file `+0x6C`, in hex |
| `selectable`, `ends_walk` | its bits `0x1` and `0x2` |
| `texture_index` | byte `+0x6D`; `texture_slot` is the slot number it picks |
| `palette_source` | `palette` when byte `+0x6E` has bit `0x80`, else `texture` |
| `palette_index`, `palette_resource_slot` | that byte's low 7 bits and the slot number they pick; `-` for `texture` |
| `palette_slot` | byte `+0x6F` |

### Columns of effect-sprite-row-values.tsv

File offsets of each row, from its first byte.

| Column | Holds |
|---|---|
| `content`, `row` | as in `effect-sprite-rows.tsv` |
| `corner0_x` to `corner3_w` | the four corners at `+0x00` to `+0x3F`, floats |
| `u0`, `v0` to `u3`, `v3` | the four texture coordinate pairs at `+0x40` to `+0x5F`, floats |
| `colour` | the word at `+0x60`, in hex |
| `blend_word` | the eight bytes at `+0x64`, as a little-endian word in hex |

### Columns of effect-frame-entries.tsv

| Column | Holds |
|---|---|
| `content`, `entry` | the sequence's content and the entry number from 0 |
| `action` | `show` or `jump`; the shipped entries use no other |
| `ticks`, `sprite_row` | bytes `+9` and word `+0xA` of a `show`; `-` otherwise |
| `jump_to` | word `+0xC` of a `jump`; `-` otherwise |

</details>

## Loader behaviour

### The version ladder

`0x003EDAD0` returns at once for a size of 0¹. It compares the first eight bytes with
`EFX0010`, `EFX0009` and `EFX0008`² and sets the version
global `0x01EFF3B0` to 10, 9 or 8. No match jumps to `0x003EE24D`, which stores 10 and returns without
reading a chunk. The successful path ends at the same store, so `0x01EFF3B0` is 10 whenever the
loader is not running; only the `0x600` record handler reads it, during the parse.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EDAD2` |
| ² | `0x003EDAE4`, `0x003EDB13`, `0x003EDB43` |

</details>

### The chunk walk

The walk runs from `+0x10` to `stream + size`¹. At entry the loader clears
bit `0x1` of the current context's byte `+3` and sets it again when the context type is 0, 2, 3, 4,
5, 6, 8 or 9 (mask `0x37D`, `0x003EDBA2`–`0x003EDBB3`). A chunk takes a run path only when its flag
is `0x100` and that bit is set². Anything else goes, one chunk at a time,
to `0x003EE2D0(chunk + 4, length − 4)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EDB7B`, `0x003EE221` |
| ² | `0x003EDC0C`, `0x003EDC1D` |

</details>

Each run path collects the consecutive chunks of its family, takes one block for them in arena 8
and copies them (`0x0036C1D0(8, 10)`, `0x0036A100`, `0x00861EBA`), then hands each record to its handler
with the chunk's bias in `0x02EBB738`. The copies truncate lengths to a multiple of 16.

| Family | Block at context | Handler per record |
|---|---|---|
| `0x600`, `0x610`, `0x620` | `+0x888` | `0x003A79C0`, `0x003A7B50`, `0x003A77F0` |
| `0x700` | `+0x880` | `0x003A7E80` |
| `0x800` | `+0x870`, or borrowed | `0x003A9730` |
| `0xA00` | `+0x878`, or borrowed | `0x003A9A70` |

For `0x800` and `0xA00` the loader tests the context's flag byte `+2` bit `0x4` first¹; when it is set it stores the input pointer instead of copying².
What borrowing implies for the source's lifetime is on the
[resource ownership](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md) page, and
the repair after a moved source is on the
[arena page](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EE117`, `0x003EE018` |
| ² | `0x003EE171`, `0x003EE078` |

</details>

### The 0x600 family

The sizing pass gives a `0x600` chunk an `0xB0`-byte slot, a `0x610` chunk `0x30 + 4n` bytes with
`n` the byte at chunk `+0x13` (0 counts as `0x40`), and a `0x620` chunk its own length¹. A `0x600` copy is zero-filled to its slot². Only
the first run in a stream is parsed: the run flag starts at 1³, a later chunk of the
family is stepped over while it is 0⁴, and the first run clears it⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EDC8D`-`0x003EDCB1` |
| ² | `0x003EDD62`-`0x003EDD79` |
| ³ | `0x003EDAE1` |
| ⁴ | `0x003EDC4D` |
| ⁵ | `0x003EDED5` |

</details>

`0x003A79C0(header)` writes the index byte to the record's `+0`, resets the 29 slots at `+0x2C` to
the encoded null, registers the record in the table at `[0x02EBEFA8]` (count at `+0`, entries from
`+8`) and calls `0x00333C80(record)`, which returns `record + 0xA0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A79D4`-`0x003A7A21` |

</details>

The index is the header's byte `+1` and the record starts at header `+4`¹; the entry at `+8`
plus 8 times the index is overwritten and the count goes up by one on every call, also for an index already registered². `0x003A79C0` returns `record + 0xA0` itself³, and the run loop drops it and steps
`0xB0` bytes⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A79D4`, `0x003A79DC` |
| ² | `0x003A7A10`, `0x003A7A1F` |
| ³ | `0x003A7A2B` |
| ⁴ | `0x003EDE41` |

</details>

`0x00333C80` rewrites an `EFX0009` or `EFX0008` record into the `EFX0010` layout when `0x01EFF3B0` is
9 or 8¹. In every version it clears bit `0x2` of `+0x16` when that byte's
high nibble is `0xF`, then sets the high nibble to the index of the last non-zero byte among the
eleven at `+0x0A`². The nibble in the file is therefore not the one used.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00333CA1`, `0x00333DFE` |
| ² | `0x00333F97`-`0x00333FD9` |

</details>

### The 0x700 records

`0x003A7E80(header, length)` stores the index byte as a word at record `+0xC0` and the subtype at
`+0xC2`, registers the record in the table `[[0x02EBEFA0]]` at the index, and calls
`0x004FF270(record, low32(record) + bias)`¹. Any index byte is stored: `0x003A7E80` makes no
comparison with the table's 128 slots². `0x003A7E80` returns `record + length`, the chunk's end, since the
run loop passes the chunk's length less `0x10`³; the loop drops it and steps by the
chunk's length⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A7E8A`-`0x003A7EC3` |
| ² | `0x003A7EB7` |
| ³ | `0x003EDF90`, `0x003A7EC8`-`0x003A7ECC` |
| ⁴ | `0x003EDF9C` |

</details>

`0x004FF270` sends subtypes 0 to 3 to `0x00537C80`, `0x00537FA0`, `0x00538350` and `0x005387B0` and returns the record unchanged
for any other¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FF270`-`0x004FF2A2` |

</details>

Each subtype body rebases a fixed list of stored offsets and returns `record + 0x160`, `0x200`,
`0x280` or `0x300`¹. A rebase decodes each dword
with `0x0020E600`, adds the delta and encodes it again with `0x0020E620`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00537CA7`, `0x00537FE3`, `0x005383A1`, `0x0053880F` |
| ² | `0x004304F0`, `0x00430AF0` |

</details>

### The 0x800 and 0xA00 records

`0x003A9730` copies the header's id and subtype to payload `+0x280` / `+0x282`, publishes the payload
at `[[0x02EBEF90]] + id × 8` and calls `0x00442460(payload, low32(payload) + bias)`, which dispatches
on the subtype¹. `0x003A9A70` copies the id and the element type to
`+0x42` / `+0x44`, publishes the payload at `[[0x02EBEF78]] + id × 8` and calls the setup dispatcher
`0x005004C0(payload, low32(payload) + bias)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A973A`-`0x003A9773`, `0x00442460` |
| ² | `0x003A9A7A`-`0x003A9AAD` |

</details>

Both return the payload plus their second argument, which the run loop sets to the chunk's length less
`0x10`¹, so the result is the chunk's end²; the loop
drops it and steps by the chunk's length itself³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EE0B0`, `0x003EE1B0` |
| ² | `0x003A9778`, `0x003A9AB2` |
| ³ | `0x003EE0BC`, `0x003EE1BC` |

</details>

Neither checks the id against the table size; the tables
themselves are on the [resource ownership](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md)
page, and what the records do is on [effect element runtime](effect-element-runtime.md).

### Single chunks and the flag routes

`0x003EE2D0` stores the chunk's bias in `0x02EBB738` and switches on the flag¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EE2DA`-`0x003EE30B` |

</details>

- `0x100`: clears `0x02096B40` and `0x02096BA4` and calls `0x003ED8A0`, which dispatches on the type.
  It sends `0xB00` to the record store `0x003A9EF0` and `0xA00` to `0x003A99F0`¹,
  and has arms for types that no shipped stream carries.
- `0x101` and `0x102`: make a fixed instance current (`0x0024ED80`: `[0x02096B98]` for `0x101`, `[0x02096C70]` for `0x102`),
  clear `0x02096BA4` or `0x02096B40` respectively² and go to `0x003EE3B0` or
  `0x003EE260`.
  - For a `0xB00` chunk these write the key word 1 or 2 (`0x101` also adds 1 to the slot
  byte) and call the second record store `0x003AA470`³.
  - Both read the chunk type from the word `+0x02` and take the body at `+0x08`. For type `0x540` they copy the body's
    first dword, replace its low word with 1 or 2 and pass the copy to `0x003A9E00`⁴.
  - `0x003EE3B0` passes the body of a type `0x2000` chunk to `0x0016D680`, and `0x003EE260` that of a type `0x3000` chunk
   ⁵. Every other type does nothing.
- `0x103`: clears both `0x02096B40` and `0x02096BA4`⁶; only type `0x4000` is passed on, its body
  at `+8` going to `0x0016D680`⁷.
- Any other flag: the chunk is dropped.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EDA78`-`0x003EDAAD` |
| ² | `0x003EE378`, `0x003EE350` |
| ³ | `0x003EE3E1`-`0x003EE3EF`, `0x003EE291`-`0x003EE29C` |
| ⁴ | `0x003EE3F9`-`0x003EE40E`, `0x003EE2A6`-`0x003EE2BB` |
| ⁵ | `0x003EE3CC`-`0x003EE3D7`, `0x003EE27C`-`0x003EE287` |
| ⁶ | `0x003EE313`, `0x003EE319` |
| ⁷ | `0x003EE324`-`0x003EE338` |

</details>

Type-1 and type-7 contexts never set the run bit, so every chunk of their streams takes this
route.

### The single-chunk arms

`0x003ED8A0(chunk, length)` switches on the chunk's type word `+2` and hands the body at `+8` to one
arm.

A record arm takes an index (0 means the first free slot), frees whatever already holds that
slot, takes a block for the copy, and copies and rebases the body as the run paths do. The context
tables it fills are allocated with the context by `0x0024B3A0`: `0x003A7D00` (`0x400` bytes, 128 `0x700`
slots), `0x003A9560` (`0xA00` bytes, 320 `0x800` slots) and `0x003A9920` (`0x1800` bytes, 768 `0xA00`
slots), each zeroed; `0x003A76F0` empties the `0x600` table `[0x02EBEFA8]` (256 pointers from `+8`) and its count.

| Type | Arm | What it does |
|---|---|---|
| `0x401` | inline | the effect camera: the 64-byte matrix at `+8` goes to `0x02AEE9E0` through `0x0039D430`, which then calls `0x0039AFA0` and copies the workbench matrix to `0x02AEECB0` (`0x003970A0`); `0x003CC0F0` resets the camera record `0x02096D30` and copies the matrix to its `+0x60`, the dwords `+0x48`–`+0x54` are stored at its `+0x00`, `+0x04`, `+0x08` and `+0x10` (`0x02096D30`, `0x02096D34`, `0x02096D38`, `0x02096D40`; `0x003ED96F`-`0x003ED98A`), and the record is submitted with priority `0x64` (`0x003829D0`) while `0x02096887` is set |
| `0x500` | `0x003A75B0` | frees every `0x600` record of `[0x02EBEFA8]` and zeroes the table; when the context's byte `+3` bit `0x1` is set (the records sit in the run block) it frees only their 29 slot targets whose byte `+1` is 0, then the context's `+0x888` block |
| `0x510` | `0x003A7CB0` | frees all 128 `0x700` records |
| `0x520` | `0x003A9510` | frees the `0x800` records |
| `0x530` | `0x003A98D0` | frees the `0xA00` definitions |
| `0x540` | `0x003A9E00` | unlinks the record-store node whose key, kind and slot match the body and frees it (`0x00500850`) |
| `0x600` | `0x003A7A50` | gets or creates the `0x600` record for byte `+1` (`0x003A78A0`, which allocates `0xA0` bytes and registers it with `0x00333BB0` / `0x00333AC0`), copies the `0x2C`-byte header into it and calls `0x00333C80` |
| `0x601` | `0x003A7950` | frees the `0x600` record of byte `+1` |
| `0x610` | `0x003A7AE0` | gets or creates the `0x600` record of byte `+0`, finds its sub-entry byte `+1` (`0x00334000`) and copies a dword and the entry's own byte count of data into it |
| `0x611` | `0x003A7AA0` | passes byte `+2` to `0x003340C0` for the `0x600` record of byte `+1` |
| `0x620` | `0x003A7730` | as `0x610`, but takes a new block for the sub-entry (`0x0046F380`), copies the body from `+0x10` and rebases it (`0x004FF320`) |
| `0x700` | `0x003A7DC0` | the record through `0x003A7BE0` and `0x004FF270`; when it replaced a record, every `0x700` object of the instance that pointed at the old one (`+0xE0`) is pointed at the new one |
| `0x800` | `0x003A96A0` | the record through `0x003A9790` and `0x00442460`; a replaced record is swapped in every emitter (`+0x100`), every definition link (`+0x108`) and every element link (`+0x18`, `+0x20`) of the current instance (`0x003A9590`) |
| `0x900` | `0x003A92B0` | releases every emitter of the current instance (`0x003A9160`) |
| `0xA00` | `0x003A99F0` | the definition through `0x003A9AD0` and `0x005004C0` |
| `0xB00` | `0x003A9EF0` | the record store |
| `0x1000` | `0x0016D680` | returns its argument and does nothing else |

The `0x600` arm resets the 29 slots at `+0x2C` only for a new record¹; an existing
record keeps its slots, where the run-path handler `0x003A79C0` resets them every time.
`0x00333BB0` also stores 0 in the bytes `+0x00` to `+0x09`, the qwords `+0x18` and `+0x20` and the dword `+0x28`, clears
bits `0x3` of the byte `+0x16` and stores 1 in the byte `+0x15`²; each of the 29 slots from
`+0x2C` takes the answer of `0x0020E620(0)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00333BB0` |
| ² | `0x00333BC0`-`0x00333BD9` |
| ³ | `0x00333BE0`-`0x00333BF1` |

</details>

Outside the run block, the `0x500` arm and the `0x601` arm empty a record before freeing it through
`0x00333C00`, which releases each of the 29 slots¹ and stores the encoded
null `0x0020E620(0)` in it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046F370`, `0x003697F0` |

</details>

### The record store

`0x003A9EF0(header)` looks for a node whose word `+0xC`, byte `+0xE` and byte `+0xF` equal the key,
kind and slot, walking the list at `[0x02EBEF70]` (the context's `+0x18`) through `0x0020E600`¹. A match is reloaded in place by `0x00500980(node, payload)`², which calls the loader of the node's kind byte `+0xE` from the table above and returns its result; a
kind byte below `0x50` or above `0x59` returns the payload unchanged³. Otherwise the kind
minus `0x50`, bounded at 9, selects an arm of the table above⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A9EF6`-`0x003A9F3D` |
| ² | `0x003A9F42` |
| ³ | `0x0050098E`, `0x00500A28` |
| ⁴ | `0x003A9F4D`-`0x003A9F76` |

</details>

`0x003AA470` is the same search with a six-arm table for kinds `0x50` to `0x55`¹. It is reached only from the `0x101` and `0x102` routes,
which no shipped chunk takes.
A kind outside `0x50` to `0x55` returns 0 without a node².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AA47C`, `0x003AA4C2`, `0x003AA4DA` |
| ² | `0x003AA4DA`, `0x003AA685` |

</details>

Its arms build each kind with the same constructor as the first store but a loader of its own¹;
for kinds `0x54` and `0x55` the loader is the first store's, reached through the one-jump thunks `0x0043D8E0` and
`0x00503D40`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AA4FD`-`0x003AA5E1` |

</details>

A new node is appended to the list: the old last node's encoded link `+0` names it, its own `+4` names the old last
node (both 0 for a first node), the list's `+8` points at it (for a first node the list's head `+0` as well,
`0x003AA5F6`, where the search starts, `0x003AA487`) and the count word `+0x18` goes up by one¹. The store returns the loader's result.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AA5E9`-`0x003AA678` |

</details>

A match is reloaded through `0x00500A60`, which dispatches on the kind byte to the same loaders for kinds `0x50` to
`0x53` and `0x55`; for any other kind, `0x54` included, it returns the payload and the node is not reloaded¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00500A7D`-`0x00500A8A` |

</details>

| Kind | Second loader | What it reads |
|---:|---|---|
| `0x50` | `0x005032D0` | a row count, texture and palette counts, then `0x48`-byte rows |
| `0x51` | `0x00503BA0` | a `u16` count, then that many 16-byte entries, copied to a new block |
| `0x52` | `0x005C5230` | nothing: it returns 0 |
| `0x53` | `0x00501750` | a mode byte (`0xFF` empty), a count and a slot byte, then 64-byte (mode 0) or 1,024-byte (mode 1) palettes |
| `0x54` | `0x00436D00` | as the first store |
| `0x55` | `0x00503CD0` | as the first store |

- `0x005032D0` numbers the texture and palette slots 1 to n and expands each `0x48`-byte row into a
  `0x90`-byte sprite row: the four corners `(±0.5 x abs(w) x sx, ±0.5 x abs(h) x sy)` of its rectangle (row
  `+0x08`, `+0x0C` the size `w`, `h`; `+0x18`, `+0x1C` the scales), rotated about z by the row's angle
  `+0x20 x 2π / 360` and offset by `+0x10`, `+0x14`; the last row gets bit `0x2` of `+0x70`
 ¹.
- `0x00503180(record)` then resolves the kind-`0x50` record's slot bytes into handles with `0x003AA280(key, 0x52, slot)`
  and `0x003AA280(key, 0x53, slot)`, and, for each row whose texture handle is not 0², turns the row's pixel
  rectangle into texture coordinates by dividing by the texture's width `+0xA4` and height `+0xA6`.
- `0x00501750` ends by running `0x00503180` again over every kind-`0x50` record of key 1³, so palettes loaded later still reach the sprites.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005032D0`-`0x0050378D` |
| ² | `0x0050323B` |
| ³ | `0x003AA1F0`, `0x003AA240` |

</details>

### The kind-0x52 texture loader

`0x00500C00(record, data)` reads a texture record. A first byte of `0xFF` is an empty record. Otherwise
it keeps the byte's low six bits as the format `+0xA0`, bit `0x40` as the word `+0x1C8` and bit `0x80` as
`+0x1CA`, the palette count from byte `+2` at `+0xA2`, a reference size from words `+4` and `+6` at
`+0x1CC` and `+0x1CE`, and the width and height from words `+8` and `+0x0A` at both `+0xA4`/`+0xA6` and
`+0xA8`/`+0xAA`. The palettes start at `+0x10`.

Each palette gets two handles: format 0 has 16-colour palettes of `0x40` bytes and format 1 256-colour
palettes of `0x400` bytes¹; a record with palettes in any other format
makes the loader return null. The palette data is copied to a new block at
`+0xB0`², or used in place when bit `0x8` of byte `+2` of `[0x02F97340]` is set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001837A0` and `0x00183760` |
| ² | `0x0036A100` |

</details>

The texture's allocated size is the width and height rounded up to a power of two¹. With
`+0x1C8` set it is instead scaled to the reference size: each side is `side / reference ×
pow2(reference)`, and an image whose size and reference size are both 1920 × 1080 keeps that size. The
format picks the builder, and its handle goes to `+0xC0` with a code at `+0xB8`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017FEA0` |

</details>

| Format | Builder | Pixel bytes | `+0xB8` |
|---:|---|---|---:|
| 0 | `0x00183EE0`, 4-bit indices | `w × h / 2` | `0x14` |
| 1 | `0x00184140`, 8-bit indices | `w × h` | `0x13` |
| 2 | `0x00183A00` | `w × h × 2` | 2 |
| 3 | `0x00183C60` | `w × h × 3` | 1 |
| 4 | `0x00183EB0`, 32-bit pixels (`0x0017E8E0`) | `w × h × 4` | 0 |
| `0x80` | `0x00184130`, as format 0 | `w × h × 4` | `0x14` |
| `0x81` | `0x00184370`, as format 1 at twice the width and height | `w × h × 4` | `0x13` |

Format bytes `0x80` and `0x81` cannot occur after the six-bit mask; any other format leaves the record
without a texture.

`0x00183A00` and `0x00183C60` create an `RGBA8` texture (format object `0x02CF7480`) of the allocated size,
or of the image size when the allocation is only one larger. They map it¹, clear it when
the sizes differ, and write one byte per texel, the first of each four: `0x00183A00` the low four bits
of the first byte of each two-byte source pixel, `0x00183C60` the first byte of each three-byte pixel.
Then they commit it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017EBD0` |
| ² | `0x0062C360` |

</details>

### Uploading textures and palettes

The group draw `0x0024D370` calls `0x003AA2E0(0)` for an instance whose flag byte `+0x36A` has bit `0x1`¹. Once per record table (the latch word `+0x1A` of `[0x02EBEF70]`) it uploads every record of that key:
`0x005011B0` for a kind-`0x52` texture and `0x00501610` for a kind-`0x53` palette; it then frees the
blocks listed at the table's `+0x10`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024D448` |

</details>

- `0x005011B0` fails on a record without image data `+0xC0`. Each palette of the record (count byte
  `+0xA2`) goes up through `0x002D81D0`, with 256 entries for format byte `+0xA0` 1 and 16 for the
  others; the image goes up through `0x002D83B0` with the width `+0xA4` and height `+0xA6`.
- Its branches for format bytes `0x80` and `0x81`, which rebuild the size fields of the register
  word `+0x10` with `0x002D8150`, are never taken for a record from `0x00500C00`, which keeps only the
  low six bits of the format.
- `0x00500C00` also keeps the header byte's bits `0x40` and `0x80` as the words `+0x1C8` and `+0x1CA`, which
  `0x00501190` and `0x005011A0` return to the draws of types `0xA2`, `0xA5`, `0xA6`, `0xA8` and `0xAB`.

### The EFB loader

`0x0026FB90(file)` selects arena 8¹. When a bank is already parsed it first frees
every type-2 context through `0x0024C550(2)`, which walks `0x020910A0[2]` with `0x0024F410`², and then, through its tail jump to `0x0024C460(2)`³, every
type-2 instance. In that case it also clears the four bytes at `0x02F8F238` and the row pointer `0x02F8F228` and sets the
version to 1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FBA6` |
| ² | `0x0026FBAE`-`0x0026FBCE`, `0x0024C599`-`0x0024C5B4` |
| ³ | `0x0024C5D5` |
| ⁴ | `0x0026FBC0`-`0x0026FBCE` |

</details>

It sets the EFB version `0x02F8F29D` to 1 or 2 from the magic¹; no match pops the arena
selection and returns 0². A refused file that follows a loaded bank therefore leaves no bank loaded:
`0x02F8F238` stays 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FC13`, `0x0026FC47` |
| ² | `0x0026FD75` |

</details>

For each blob it fills a zeroed template with type 2, flags `|= 0x0C` (so the `0x800` and `0xA00` runs are borrowed
from the file's block) and the blob's index in the word `+0x04`¹, builds the context with `0x0024B3A0`,
makes it current with its record tables, and parses the stream at blob `+0x10` with the blob's `+0` as its size². The next blob starts `0x10` plus that size further on³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FC85` |
| ² | `0x0026FC4E`-`0x0026FCEE` |
| ³ | `0x0026FD2D` |

</details>

A null context returns 0 with the arena selection popped¹; `0x0024B3A0` answers null only for a null
template², and this template is the loader's own stack copy. After the parse it copies the high nibble of
the lowest-indexed `0x600` record's `+0x16` into the high nibble of the context's byte `+2`, keeping its low nibble³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FC95` |
| ² | `0x0024B3A9` |
| ³ | `0x0026FD00`-`0x0026FD26` |

</details>

It then publishes the rows: `0x02F8F228` points past the last blob, `0x02F8F23A` holds the row count and `0x02F8F238` is set¹. Last it runs `0x0024F790`², which picks the map's entries of the table at
`0x02F93340` by the map-art name ([effect drawing](effect-drawing.md)), pops the arena selection and returns 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FD3A`-`0x0026FD56` |
| ² | `0x0026FD64` |

</details>

The loader also copies the low byte of the file's `u16` blob count `+0x08` into `0x02F8F239`¹
and stores 0 in `0x02F8F220`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FD3A`-`0x0026FD3E` |
| ² | `0x0026FD5D` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02F8F220` | `u32` | 0 (zero-filled tail of `.data`) | a word of the bank's state that every store sets to 0 | the bank reset `0x0026F9F0` (`0x0026F9F9`); `0x0026FB90` (`0x0026FD5D`, from `r15d`, zeroed at `0x0026FBAB` and not written after) | no read: the bases that `0x0026FFA0` (`0x0026FFA8`) and `0x002700F0` (`0x002700F8`) form at this address reach only the channel bytes from `+0x1C`, `0x02F8F23C` (`0x0026FFE0`, `0x00270102`), and no other RIP-relative, image-base-relative or address-forming reference names it |
| `0x02F8F239` | `u8` | 0 (zero-filled tail of `.data`) | the low byte of the loaded file's blob count | `0x0026FB90` (`0x0026FD3E`); cleared by the 4-byte stores at `0x02F8F238`: `0x0026F9F0` (`0x0026FA02`), `0x0026FB90` before a reload (`0x0026FBC0`) and the bank disposal `0x0026FF50` (`0x0026FF69`) | no read: every RIP-relative read of `0x02F8F238` is a 1-byte compare, the word read of `0x02F8F23A` (`0x0026FB27`) starts after it, and no other RIP-relative, image-base-relative or address-forming reference names it; the compares are (`0x0026F9D0`, `0x0026FA99`, `0x0026FAED`, `0x0026FBAE`, `0x0026FE6B`, `0x0026FF54`, `0x0027016B`) |

### The rows

`0x0026FAD0(channel, slot, …)` does nothing until a bank is loaded, or when an instance for the
channel already exists (`0x0024F680`, which compares only the channel word `+0x04` of the kind-2 instances, not the
manager word `+0x06`; it answers 0 for a null key and for a channel with no instance, otherwise the first instance of
`0x020910F0[key byte +0x00]`, walked through `+0x348`, whose word `+0x04` equals the key's, `0x0024F683`-`0x0024F6B4`).

Otherwise, with arena 8 selected (`0x0026FB22`, popped at `0x0026FB4B`), it walks the rows with
`0x0026F470(rows [0x02F8F228], count [0x02F8F23A], type 2, channel, slot, manager)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FAED`-`0x0026FB46` |

</details>

Whether or not a row matched, it then sets bit `0x8` of the channel byte `0x02F8F23C[channel]` and, when that byte's bit
`0x1` is clear, bit `0x4`¹. The channel index is not compared with 64 before that store².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FB50`-`0x0026FB69` |
| ² | `0x0026FAF9`, `0x0026FB5A` |

</details>

`0x0026FE50(channel)` stops a channel: while a bank is loaded¹ it passes the request
`{kind 2, id channel}` to `0x0024DB80`, which unlinks and destroys every kind-2 instance in `0x020910F0[2]`
whose `u16 +0x04` equals the id, and it clears bits `0x4` and `0x8` of the channel's byte
`0x02F8F23C[channel]`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02F8F238` |

</details>

`0x0024DB80(request)` returns at once for a null request¹. For each matching instance it joins the
neighbours through `+0x348` and `+0x350`, the list head `0x020910F0[kind]` taking the next when there is no previous². It then stores the instance at `0x02F97348` and the addresses of its `+0x120`, `+0x130` and
`+0x1B8` at `0x02EBEF98`, `0x02EBEFB0` and `0x02EBEF88`, with `0x003A81E0`, `0x003A72E0` and `0x003A8D70` called after each of the
three³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024DB83` |
| ² | `0x0024DBE5`-`0x0024DC12` |
| ³ | `0x0024DC19`-`0x0024DC54` |

</details>

A pointer at the instance's `+0x380` that is not null is kept in the table `0x02091950` at the index in the word
`0x0209216A`, which then becomes `index + 1`; with the word at `0x100` or above the pointer goes to `0x00182CA0`¹. The instance is freed with `0x003697F0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024DC59`-`0x0024DC84` |
| ² | `0x0024DC8B`-`0x0024DC8E` |

</details>

The channel bytes are 64 flag bytes at `0x02F8F23C`, one per channel (an instance's word `+0x04`), followed by 32 at
`0x02F8F27C`, one per issuing manager (the instance's word `+0x06`). The bank reset `0x0026F9F0` (called from `0x00259180`
at `0x002591E1`) sets all 96 to 3 with twelve 8-byte stores, from `0x02F8F23C` to `0x02F8F294`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FA12`-`0x0026FA5F` |

</details>

The twelve stores are seven bytes apart, from `0x0026FA12`. `0x02F8F23C`, `0x02F8F244`, `0x02F8F24C`, `0x02F8F254`,
`0x02F8F25C`, `0x02F8F264`, `0x02F8F26C` and `0x02F8F274` take the channel bytes 0-63 eight at a time; `0x02F8F27C`,
`0x02F8F284`, `0x02F8F28C` and `0x02F8F294` take the manager bytes 0-31.

The update pass holds a bank instance (state 1 then runs only `0x003A7EE0` and `0x003A93F0`) when its channel byte or
its manager byte has neither bit `0x1` nor bit `0x4`¹, and the draw gate `0x0024D770` refuses one
unless both bytes have bit `0x2`²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024BB2B`-`0x0024BB51` |
| ² | `0x0024D7CD`-`0x0024D7E9` |

</details>

| Bit | Meaning | Written by | Read by |
|---|---|---|---|
| `0x1` | the channel runs | `0x002700F0(channel, on)` (`0x0027011D` sets it, `0x0027010C` clears it); `0x0026FFA0(on)` for all 64 (`0x00270092`-`0x002700A6` set, `0x0026FFE0`-`0x00270046` clear); the update pass's rewrite below | `0x0024B9B0` (`0x0024BB36` channel, `0x0024BB49` manager); `0x0026FAD0` (`0x0026FB63`) |
| `0x2` | the channel is drawn | `0x00270130(channel, on)` (`0x00270144`, `0x00270148`); `0x002700C0(on)` for all 64 (`0x002700D0`-`0x002700DD`) | `0x0024D770` (`0x0024D7D1` channel, `0x0024D7E0` manager) |
| `0x4` | run one more step | `0x0026FAD0` (`0x0026FB69`, when bit `0x1` is clear); `0x002700F0(channel, 0)` and `0x0026FFA0(0)`, when bit `0x8` is set (`0x00270115`; `0x0026FFE0`-`0x00270046`); cleared by `0x0026FE50` (`0x0026FE92`), by `0x002700F0(channel, 1)` (`0x00270119`-`0x0027011D`), by `0x0026FFA0(1)` and by the rewrite | `0x0024B9B0` (`0x0024BB36`, `0x0024BB49`, and in the rewrite `0x0024BEBA`, `0x0024BF13`) |
| `0x8` | started since the last update pass | `0x0026FAD0` (`0x0026FB5D`); cleared by `0x0026FE50` (`0x0026FE92`), by the map teardown's `0x0026F420` (`0x0026F440`-`0x0026F459`) and by the rewrite | `0x002700F0` (`0x0027010F`); `0x0026FFA0` (`0x0026FFF2`, `0x0027002A`) |

After the kind-2 update pass has walked a non-empty list, `0x0024B9B0` rewrites the 64 channel bytes¹: every byte loses bit `0x8`, and a byte that had bit `0x4` also loses bits `0x4` and `0x1`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024BE75`-`0x0024BF5A` |

</details>

`0x0026FFA0` and
`0x002700C0` are called with 1 from `0x0026C8C0`¹. `0x002700F0` is called by `0x003E8440`², `0x003E85B0`³, `0x003E8690`⁴ and `0x003E8C50`⁵, and `0x00270130` by
`0x003E8690`⁶ and `0x003E8C50`⁷ ([MPK map pack](../World-Areas-And-Travel/mpk-map-pack.md)). The
reset stores the 32 manager bytes, and `0x0024BB49` and `0x0024D7E0` read them.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026CA61`, `0x0026CA6B` |
| ² | `0x003E855B` |
| ³ | `0x003E8656` |
| ⁴ | `0x003E87B3` |
| ⁵ | `0x003E8D0F` |
| ⁶ | `0x003E87C0` |
| ⁷ | `0x003E8D18` |

</details>

The third argument of `0x0026FAD0`, the issuing script's manager when `bgeffectplay`¹
starts a channel, goes through `0x0026F470` into the instance's word `+0x06`, beside the channel at
`+0x04`. `0x0026FA80(manager)` passes `{kind 2, +0x06 manager}`
to `0x0024E7D0`, the twin of `0x0024DB80` keyed on `+0x06`, which unlinks and destroys every bank
instance that manager started. The skip paths `0x00360710` and `0x00360A50` call it, and so do
`bgeffectsync`² and `animesync`³ while their manager is skipping⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00342880` |
| ² | `0x003436B0` |
| ³ | `0x00355300` |
| ⁴ | `0x00267310` |

</details>

`0x0024F650(instance)` returns the next instance of the same list with the same channel word
`+0x04`, or 0. Two readers walk a channel with it:

- `0x0026FDB0(channel)` answers 0 for a channel of `0x40` or more, 4 with no instance, 2 as soon as
  one instance's state `+0x370` is neither 0 nor 3, else 3 when one is in state 0 and 4 when all
  are in state 3. `0x00473620` turns that into 1 for 2 and 0 otherwise, for `bgeffectstatus`
 ¹ and `bgeffectsync`.
- `bgeffecttrigger`² calls `0x00270150(channel, n)` through the one-jump stub `0x00473610`, which for `n` of
  1 to 10 signals
  every instance of the channel (`0x0024FE70`, with arena 8 selected) and puts `n` in the low nibble
  of the word `+0x378` of each one the signal reached.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00343050` |
| ² | `0x003438A0` |

</details>

`0x0026F470` stops at a row whose byte `+1` is not 1, passes over a type-0 row without moving the row pointer, steps
over type-1 rows by `0x60`, and for a type-3 row of the requested channel (or any channel when the filter is −1) whose
slot enable byte is set, looks up the definition¹ and creates an effect instance of kind 2²³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024F610` |
| ² | `0x0024B270` |
| ³ | `0x0026F4E3`-`0x0026F5BE` |

</details>

Any other type takes a second path¹ that creates the same instance
from a `0xA0`-byte row, with the `0x0026EE00` table at `+0x50` instead of `+0x60` and the three vectors from `+0x60`
instead of `+0x70`, and copies none of `+0x0E`, `+0x0F`, `+0x10` or bits `0x8`, `0x10` and `0x20` of `+0x0D`. Every
shipped row is type 3. Which channels the weather code starts is on the [weather](../World-Areas-And-Travel/weather.md)
page.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026F77F`-`0x0026F946` |

</details>

The definition byte `+5` is used in both bank versions. `0x0026FAD0` passes type 2¹, and
the row builders compare it with the bank version `0x02F8F29D`, which `0x0026FC47` sets to 2 for
`EFB0002` and `0x0026FBCE`, `0x0026FC13` and `0x0026FF7A` set to 1:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026FB38` |

</details>

- when the type and the version are both 2, the `0x0024F610` lookup uses key 0 instead of byte `+5`
 ¹, and the instance's `+0x373` is byte `+5` plus 1
 ²;
- otherwise the lookup uses byte `+5` and `+0x373` is 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026F546`-`0x0026F55B`, `0x0026F7A8`-`0x0026F7BD` |
| ² | `0x0026F731`-`0x0026F748`, `0x0026F904`-`0x0026F91B` |

</details>

Scripts drive the channels through `0x00473640(channel, on, manager)`: with `on` set it runs
`0x0026FAD0(channel, 0x00265920(), manager)` for the current weather slot, and otherwise
`0x0026FE50(channel)`. `bgeffectplay(channel)` (`0x00C3`, `0x00342880`) calls it with 0 and then 1, so
a play restarts the channel; `bgeffectstop(channel)` (`0x00C2`, `0x00342CB0`) calls it with 0. Both pass
the issuing script's manager byte `+0x15`.

### The map's effect bank

`0x00377DC0(mode, …, index, kind)` gets the map's pack name from `0x002DF880(kind, index, buffer, 0x103)`¹ and
builds `PS2Data\efb\<name>.efb` from the text after its last `\` or `/`, less a four-character extension². It takes a fixed block of `0x43D170` bytes tagged `EffMapNo`, with arena 6 selected, and
queues the read³. The block is the size of the largest shipped `.efb`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00377E09` |
| ² | `0x00377E64`-`0x00377EEE` |
| ³ | `0x00377ED0`-`0x00377FF3` |

</details>

With no `\` or `/` in the pack name the read is queued with an empty name¹, and
with exactly four characters after the last one the name is empty too². With fewer than four the closing
zero is stored before the name buffer, so the read is queued with the pack's own path³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00377E58`, `0x00377E7C`, `0x00377F12` |
| ² | `0x00377E88` |
| ³ | `0x00377E20`-`0x00377E2E`, `0x00377F12` |

</details>

The first argument picks the completion and the global that holds the block ([map
packs](../World-Areas-And-Travel/mpk-map-pack.md)): mode 1 uses `0x003788F0` and `0x02ADD050` and sets bit `0x20` of the
pending word `0x02ADD0EC` and the bind word `0x02ADD0F0`¹; mode 0 uses `0x003789A0`, `0x02ADD098` and
bit `0x40`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00377F26`-`0x00377F8E` |
| ² | `0x00377F97`-`0x00377FFF` |

</details>

`0x003788F0(…, ok)` sets bit `0x20` of both words again while `0x02ADD050` holds a block¹. After a
good read it parses the block through `0x0026FF90` → `0x0026FB90` with arena 8 selected, clears bit `0x20` of `0x02ADD0F0`
and publishes the block at `0x02ADD088`². It does not test the parse result, so a bank whose
magic is refused is published too.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00378901`-`0x00378910` |
| ² | `0x00378920`-`0x0037895B` |

</details>

A failed read frees the block¹, clears that bit and zeroes `0x02ADD050`²; a good read
with no block only clears the bit³. The other completion, `0x003789A0`, hands the block to `0x0053DD10`, which
returns 1 without reading it, and publishes it at `0x02ADD088` too⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00378975` |
| ² | `0x0037897A`-`0x00378981` |
| ³ | `0x00378967` |
| ⁴ | `0x003789EE`, `0x00378A0B` |

</details>

Only the map teardown `0x00378230` frees `0x02ADD088`, and it does so after `0x0026FF50` has disposed of
the type-2 contexts and `0x0026F420` has run¹. A borrowed bank context never
outlives the block it reads from.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003783E0`-`0x003783FF` |

</details>

`0x0026F420` first calls `0x0024C460(2)`¹ and then clears bit `0x8` of the 64 channel bytes from
`0x02F8F23C` with the mask `0xF7`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026F424`-`0x0026F429` |
| ² | `0x0026F42E`-`0x0026F466` |

</details>

## Modding notes

- The magic must be exactly `EFX0010`, `EFX0009` or `EFX0008` with its NUL; anything else is skipped without a
  message. Write `+0x0C` as the stream size and make the chunk lengths add up to it exactly: the walk ends only when
  its cursor equals that end¹. In a `.efb` file the blob's size dword sets the end instead².
- Keep every chunk length a multiple of 16, and keep a stream's `0x600`, `0x610` and `0x620` chunks in one consecutive
  run: a second run is ignored, except in type 1 contexts (the magic effects) and type 7 contexts, which take each
  chunk by itself³.
- The high nibble of a `0x600` record's `+0x16` is recomputed at load from the eleven bytes at
  `+0x0A`; edit those bytes, not the nibble.
- A `0x700` record's offsets are relative to the record plus the chunk's bias; set the bias to the
  subtype's fixed size, as every shipped chunk does.
- Record ids index fixed tables without a bound check; keep `0x800` ids below 320 and `0xA00` ids
  below 768, the table sizes on the resource ownership page.
- In an `EFB0002` bank, the row's definition byte `+5` does not choose the lookup key, which is 0,
  but it still sets the instance's `+0x373` to byte `+5` plus 1; every shipped bank is `EFB0002`.
- A `.efb` larger than `0x43D170` bytes overruns its block.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EE221` |
| ² | `0x0026FCEE` |
| ³ | `0x003EE2D0` |

</details>

## Related

- [Effect element runtime](effect-element-runtime.md): what the emitter and definition records do
  each frame.
- [Effect element types](effect-element-types.md): the element types and the kind-`0x54` mesh
  record.
- [Resource ownership and disposal](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md):
  effect tickets, contexts, borrowing and teardown.
- [Resource arenas and relocation](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md):
  the repair of borrowed data after its source moves.
- [Authored expressions](../Game-Files-And-Data-Tables/authored-expressions.md): the value
  records the effect data is made of.
- [Map packs](../World-Areas-And-Travel/mpk-map-pack.md) and [weather](../World-Areas-And-Travel/weather.md):
  who loads a map's bank and which rows start.
- [File size tables](../Game-Files-And-Data-Tables/file-size-tables-fst.md): the file kinds of
  the `.efx` files.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 3 calls with 2 other topics</summary>

**Party** (explained on [frame update order](../Engine-Core/frame-update-order.md), [actor managers](../Characters-And-Objects/actor-managers.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0026C8C0`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) Actor manager: bind loaded definition payload (on character se tables chse) | calls | [`0x003590D0`](effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x00359200`](../Party/party-leader.md) (on party leader) |

**Story, events and hunts** (explained on [actor managers](../Characters-And-Objects/actor-managers.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0026C8C0`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) Actor manager: bind loaded definition payload (on character se tables chse) | calls | [`0x00377440`](../Engine-Core/startup-constants.md) (on startup constants) |

</details>
