[Home](../../README.md) / [Game files and data tables](README.md) / File size tables

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| File size tables: the per-language .fst that sizes every file by resource kind and id | format | Game files and data tables | Archives and file loading | The FileSizeTables/FileSizeTable_&lt;lang&gt;.fst files: a headerless table of 41 resource kinds by 5,000 ids giving each file's byte size or -1, how the game picks and reads one at boot, how request sizes come from it, why a -1 entry is never read, the 41 path arrays the ids index, which kinds are sized and what each holds, the kinds with paths but no sizes, and how the twelve language files differ. | 0x002DF9A0, 0x02EC3EE0, 0x002DF960, 0x0032E400, 0x0032EB40, 0x002DF780, 0x0215F000, 0x01E88B00, 0x00B56AC8, 0x0032FCA0, 0x0024AC30, 0x022C51F0, 0x0032EA90, 0x0046DE50, 0x0032EC20, 0x0046E050, 0x0046DE80, 0x0046DD50, 0x00536F30, 0x00536DD0 |

## What the player sees

Nothing directly. Every file the game loads by kind and number, from a map's script to a menu image, is looked up in
this table before it is read, and the table normally gives its size; a file the table marks absent is never read, and
a missing or short table stops the game at start-up.

## Where it comes from

Twelve files ship loose in the install's `FileSizeTables` folder, one per language:
`FileSizeTable_{JP,US,FR,DE,IT,ES,UK,KR,CH,ASIA,IN,CN}.fst`.

`ResourcePath_Init`¹, called
once at boot, builds the name with
 `sprintf("%sFileSizeTables/FileSizeTable_%s.fst", "../", name)`,
where `name` is the language's entry in the twelve-string table at `0x01E88B00`
(`JP US FR DE IT ES UK KR CH ASIA IN CN`, indexed by the locale id it receives), opens it with
`fopen(…, "rb")` and reads all 820,000 bytes into `0x02EC3EE0` with one `fread`. The working folder is
the executable's `x64`, so `../` is the install root.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF9A0` |

</details>

## Layouts

All multi-byte fields are little-endian.

```python
FileSizeTable  820,000 bytes, no header
+0x00000  u32[41 * 5000]  size[kind * 5000 + id] in bytes; 0xFFFFFFFF = no file for (kind, id)
```

The kind count and the id stride live only in the readers (`kind × 5000 + id`). The 41 kinds are the 41
path-array pointers at `0x0215F000 + kind × 8` that `0x002DF9A0` installs, and an id is the position in the
kind's path array, so `size[kind][id]` is the size of the file that array names at that position. Seven
kinds (1, 2, 5, 7, 8, 9, 12) take a per-language array. For KR, CH and CN, kinds 21, 26 and 37 (the
`.ard`, `.nmb` and event `.ebp` arrays) are replaced too¹; JP,
ASIA and IN keep the shared arrays.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01E0CFA0`, `0x01EAE0D0`, `0x01EA4D00` |

</details>

The table is used as loaded. `0x002DF9A0` reads the file into `0x02EC3EE0` as one item of `0xC8320` bytes¹; a count other than 1 takes its error path². Only two other instructions
name the array, and both read it: `0x002DF960` returns `size[kind × 5000 + id]`³, and `0x002DF780` tests an
entry for −1⁴. Nothing converts, relocates or writes it after the read.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E0432`-`0x002E0444` |
| ² | `0x002E044D` |
| ³ | `0x002DF977` |
| ⁴ | `0x002DF7B0` |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| files | 12, each exactly 820,000 bytes; 10 distinct contents (JP, ASIA and IN are identical) |
| first dword | 57: kind 0, id 0, `PS2Data\cdi\in\system.cnf` |
| US table | 31 of 41 kinds populated, 10,521 entries; no zero sizes |
| empty kinds | 3, 6, 17, 18, 27, 29, 31, 35, 36, 40 |
| ASIA against US | entries differ in kinds 1 (23), 2 (27), 5 (533), 7 (34), 8 (181), 9 (1) and 12 (130) |

Populated kinds in the US table, with the first sized path of each kind's array:

| Kind | Entries | Largest id | Sizes (bytes) | First sized path |
|---:|---:|---:|---|---|
| 0 | 1 | 0 | 57 | `PS2Data\cdi\in\system.cnf` |
| 1 | 24 | 132 | 2,370 – 57,864 | per-language mixed files (`sound\se\map\position_map\spp\env\env99.spp`, `image\ff12\us\bin\planmapname.bin`) |
| 2 | 81 | 82 | 27 – 281,128 | `image\FF12\test_battle\in\BinaryFile\WepJob_Matrix.bin` |
| 4 | 550 | 775 | 192 – 8,054,336 | `plan_master\map_ctrl\ous01\ous0100\bin\ous0100.mpk` |
| 5 | 896 | 3,933 | 1,216 – 985,088 | `plan_master\us\plan_map\ttl_a\ttl_a01\global\ttl_a01.ebp` |
| 7 | 536 | 1,178 | 16 – 11,544,192 | `image\FF12\myoshiok\in\Bin_Menu\fontcolor.bin` |
| 8 | 1,080 | 2,963 | 896 – 5,238,784 | `plan_master\us\event\nal_a\nal_a0100\nal_a0100.ebp` |
| 9 | 26 | 42 | 26 – 37,545 | `image\ff12\common\test_map_ref.bin` |
| 10 | 2 | 1 | 106,672 – 1,017,904 | `effect_finish\jp\common\c_all.efx` |
| 11 | 366 | 396 | 21,632 – 969,536 | `effect_finish\jp\magic\m0000.efx` |
| 12 | 532 | 883 | 3,520 – 25,310,800 | `effect_finish\jp\event\e0000.efx` |
| 13 | 103 | 206 | 8,192 – 425,984 | `obj_finish\in\gadget\g0001.cm` |
| 14 | 143 | 550 | 139,264 – 1,064,960 | `obj_finish\in\chara\c10\c1004\c1004.cm` |
| 15 | 47 | 47 | 32,768 – 229,376 | `obj_finish\in\high\c10\c1004\hc1004_01.cm` |
| 16 | 326 | 326 | 7,168 – 131,072 | `obj_finish\in\weapon\w2002.cm` |
| 19 | 691 | 4,350 | 4,096 – 1,900,544 | `obj_finish\in\npc\n10\n1059\n1059.cm` |
| 20 | 80 | 86 | 24,576 – 327,680 | `obj_finish\in\high\n10\n1018\hn1018_11.cm` |
| 21 | 166 | 640 | 224 – 35,632 | `plan_master\in\plan_map\nal_a\area\nal_a.ard` |
| 22 | 17 | 34 | 24,576 – 716,800 | `obj_finish\in\bg_obj\b00\b0001\b0001.cm` |
| 23 | 78 | 627 | 81,920 – 1,753,088 | `obj_finish\in\summon\s0002\s0002.cm` |
| 24 | 5 | 4 | 180,224 – 393,216 | `obj_finish\in\high\s00\s0003\hs0003_01.cm` |
| 25 | 17 | 16 | 34,816 – 57,344 | `obj_finish\in\treasure\t0004.cm` |
| 26 | 166 | 320 | 8 – 162 | `plan_master\in\plan_map\nal_a\area\nal_a.nmb` |
| 28 | 43 | 95 | 228 – 94,356 | `movie_finish\us\OPN.mh` |
| 30 | 1,969 | 2,315 | 1,408 – 130,208 | `obj_finish\in\chara\c10\c1004\c1004_10_3000.ca` |
| 32 | 248 | 317 | 708 – 24,968 | `sound\se\block\se000.seb` |
| 33 | 64 | 63 | 59,456 – 100,336 | `sound\shout\us\shout00\shout00.win.sab` |
| 34 | 754 | 2,785 | 4,096 – 2,752,512 | `obj_finish\in\monster\m10\m1002\m1002.cm` |
| 37 | 1,080 | 2,963 | 896 – 5,238,784 | `plan_master\in\event\nal_a\nal_a0100\nal_a0100.ebp` |
| 38 | 366 | 396 | 21,632 – 1,001,792 | `effect_finish\jp\magic\m0000.efx` |
| 39 | 64 | 63 | 56,384 – 85,312 | `sound\shout\jp\shout00\shout00.win.sab` |

All paths begin `PS2Data\`. Kind 5 holds each zone's script set, three files per field id `a`: id `3a` its
global `.ebp`, `3a + 1` its `.mot` and `3a + 2` its `.fpk`. The loader `0x0032FCA0` asks for kind
5, index `n × 3`, for manager slot 0 (and slots above 4), kind 8 with index `n × 4` for slots 1 to
3, and kind 1 with index `n + 0x6B` for slot 4, `n` being the slot's script number (the field id for slot 0).

Of the ten empty kinds, six (3, 17, 18, 29, 36, 40) point at runtime slots rather than path arrays.
Four have arrays the table never sizes: kind 6 (`image\FF12\isowaki\ousi00.bin` and `dummy.bin`
entries), 27 (`sound\wave\wave0000.wd` onward), 31 (`sound\music\data\music000.bgm` onward) and 35
(`c:\image\ff12\overlay\in\ff12menuoverlay_00_debug.bin` onward).

`0x0024AC30` sizes kind 35, index `n + 7`¹ and, when `0x0037B330()` is 0, requests it with the `−1` size
it reads². The read issuer refuses it, and the queue completes it with the previous read's status and
nothing read: as delivered when that status is 0 or more, as failed when it is negative. Its callback `0x0024ACF0`
runs either way, since the failure callback `0x0032E370` calls it for a byte count of −1. No call site of
`0x0032E620` passes kind 6, 27 or 31.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024AC4C` |
| ² | `0x0024AC9F` |

</details>

[`file-size-tables-fst-files-rows.tsv`](file-size-tables-fst-files-rows.tsv) gives each of the twelve files with its
locale id, SHA-256, sized entries and sized kinds.
[`file-size-tables-fst-entries-rows.tsv`](file-size-tables-fst-entries-rows.tsv) gives the 10,532 kind and id pairs
that any table sizes, with the size in each language, the path each language's array names, and the shipped file's
size where it differs.

- Sized entries: JP, ASIA and IN 10,505, US 10,521, FR 10,522, DE 10,517, IT 10,521, ES 10,522, UK 8,134, KR
  10,518, CH 10,502 and CN 10,524. Every table sizes the same 31 kinds except UK, which sizes nothing in kinds 5
  and 8, the area scripts and the event scripts.
- No locale id loads the JP, UK or ASIA table: Japanese loads IN, whose bytes equal JP and ASIA
  ([Languages](../Saving-Loading-And-Settings/languages.md#the-data-folder-and-the-file-size-table)). UK's missing script
  sizes therefore reach no player.
- Where a table sizes an entry and its language's array names a path, the archive holds the file: 123,620 such
  entries in the twelve tables. 121,892 equal the file's size. The other 1,728 are the same 144 model `.cm` entries
  in every table (kind 13: 9, kind 19: 27, kind 23: 26, kind 34: 82), each 1,844 to 110,036 bytes larger than the
  file.
- Kind 1 ids 1 and 2 and the 20 sized ids from 109 to 132 are sized only in US, FR, DE, IT, ES, UK, KR and CN, and
  their language's kind 1 array names no file for them: ids 1 and 2 are null entries, and 109 to 132 lie past the
  array's end. JP, CH, ASIA and IN leave all 22 at −1.
- `system.cnf` (kind 0, id 0) is 57 and `env99.spp` (kind 1, id 24) 3,392 in all twelve tables.

</details>

## Loader behaviour

- **Boot.** A failed `fopen` or a short `fread` prints through the CRT and then writes to address 0, a
  deliberate crash.
- **The size.** `0x002DF960(kind, id)` returns `size[kind][id]`. The request builder's size `0x0032E400`
  returns −1 for kind `0xFF`, consults a per-kind override pointer at `0x022C51F0` first (which only
  `0x0032EA90`'s zero-clear writes, so it is always null), and otherwise rounds a positive table size up
  to a multiple of 64.
- **The path.** `0x002DF980(kind, id)` returns the file's path, `[[0x0215F000 + kind × 8] + id × 8]`
 ¹; `0x001BB2B0` takes a character's asset-list name from the model path it returns
  ([prefetch manifests](prefetch-manifests.md)).
- **The staged head read.** `0x0032EB40(slot, kind, id)` takes the same size and, when it is above
  `0x800`, requests only the first 2 KB into `0x022C5C00 + slot × 0x800`.
- **The read.** The read issuer `0x002DF780(kind, id, dest, bytes, offset)` does nothing for an entry of −1 and leaves
  the read status `0x0215EFF4` as the previous read left it; otherwise it takes the path at the kind's array position
  and reads it through the file cache or the archive (`0x001D6D90` and `0x001D6FB0` set the status to −1 when they
  issue).
- When the cache holds the name but the open `0x001D6F20` fails, it reads nothing and leaves the status as it was too
 ².
- **A refused request.** The queue completes it with the
  previous read's status, normally as delivered, with the destination untouched.
- **No bounds checks.** Neither reader tests the kind or the id against 41 or 5,000.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF980`-`0x002DF995` |
| ² | `0x002DF7FE`-`0x002DF801` |

</details>

### Behind the staged head read

`0x0032EB40` sizes the file the way `0x0032E400` does (`0x0032EB60`-`0x0032EBA3`: −1 for kind `0xFF`, the override
pointer at `0x022C51F0`, else `0x002DF960` through the jump `0x0046DE70`, and a positive size becomes
`(size + 0x3F) & 0xFFFFFFC0`, rounded up to a multiple of 64 for a size up to `0x7FFFFFC0`, at `0x0032EB99`-`0x0032EBA3`).
It then clears read-layer slot `slot` (`0x0046DE50` at `0x0032EBA8`: its destination `+0x10`, for a slot below 2)
whatever the size, and files a request only when the size is above `0x800`¹. Both of its callers
give slot 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032EBAD` |
| ² | `0x0033048B`, `0x003EA85B` |

</details>

It gives its request the word `slot << 24 | kind << 16 | id`, file offset 0 and no cancel callback¹, and the delivery callback `0x0032EC20`, which unpacks that word into
`0x0046E050(slot, kind, id, dest)`². That fills one of two `0xA0`-byte slots at
`0x02CA6070`: the kind, the destination, and a sector that `0x0046DE80(kind, id)` computes from a sector directory at
`0x02EBA508`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032EBB5`-`0x0032EBE7` |
| ² | `0x0032EC20`-`0x0032EC32` |

</details>

`0x0046E050` returns at once for a slot of 2 or more¹. Otherwise it zero-fills the slot's `0xA0` bytes
(`memset` `0x00861EC0`, `0x0046E095`), then stores the sector at `+0x04`², the destination at `+0x10`³, 0 in the byte `+0x98`⁴ and the kind at `+0x00`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046E053` |
| ² | `0x0046E0A4` |
| ³ | `0x0046E0A9` |
| ⁴ | `0x0046E0AE` |
| ⁵ | `0x0046E0C1` |

</details>

Nothing writes `0x02EBA508`, which is 0 in the image, so the sector is always 0: `0x0046DE80` returns 0 for a null
directory¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046DE9C`-`0x0046DEA1` |

</details>

The read layer's tick `0x0046DD50` first calls `0x0016D6A0`, a bare `ret 0`¹, and acts only in its
states 1 to 4. Its state `0x02CA6068` is 0 in the image and written only by the tick itself: 0 at `0x0046DD8C`, 3 at
`0x0046DE1F`, 4 at `0x0046DDC1`, and at `0x0046DE40` 0 or the 1 it read. So the tick never leaves state 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046DD54` |

</details>

Out of state 0 the tick would not get far. States 1 to 3 first call `0x0053DD10`, which always returns 1 (`mov eax,
1`): state 1 then keeps 1¹, and states 2 and 3 return unchanged². Past that test, state 2 would hand `0x02EBA520` and a sector from `0x02EBB520`, `0x02EBB528` and
`0x02EBB52C` to `0x0016D6A0`, which does nothing, and set 3³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046DE33`-`0x0046DE40` |
| ² | `0x0046DDD7`, `0x0046DD9E` |
| ³ | `0x0046DDD9`-`0x0046DE1F` |

</details>

State 3 would, when `0x00368F30(0)` returns 0, call `0x00369050(0, 0x00536F30)` and set 4¹;
state 4 sets 0 when `0x00368F30(0)` returns 0². `0x00368F30(0)` is non-zero while the qword
`0x022D7F70` is set, and `0x00369050` stores its second argument there³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046DDA4`-`0x0046DDC1` |
| ² | `0x0046DD7B`-`0x0046DD8C` |
| ³ | `0x00369057` |

</details>

`0x00369050` does not use its first argument. After the store it jumps to `0x00863800` with the qword
`[0x022D7F68]`, which it loaded before the store, as the only argument¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00369050`-`0x0036905E` |

</details>

The expansion the tick would hand to `0x00369050` therefore never runs. `0x00536F30`'s only reference is that `lea`¹, and `0x00536DD0` and `0x00537030` are reached only by its tail jumps².
`0x00536F30` reads a header (12 bytes when byte 3 is `d`, else 16; the size in the low 25 bits of `+8`) and by
the low two bits of `+4` copies the data, expands it with `0x00536DD0`, or with `0x00537030`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046DDB3` |
| ² | `0x00536F85`, `0x00536F7F` |

</details>

The header is read from the buffer at `[0x02EBB538]`, and the output goes to the buffer at `[0x02EBB530]`. The two bits
pick: 0 the copy, 1 `0x00536DD0`¹, 2 `0x00537030`², and 3 a return that writes no output³; the size and position stores below come first, on every path⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00536F85` |
| ² | `0x00536F7F` |
| ³ | `0x00536F78` |
| ⁴ | `0x00536F55`, `0x00536F64` |

</details>

The copy ignores the size. With `[0x02EBB528]` non-zero it copies `[0x02EBB528]` less the header bytes from past the
header, then `[0x02EBB52C]` bytes from `0x02EBA520`¹. With `[0x02EBB528]` 0 it copies
`[0x02EBB52C]` less the header bytes from `0x02EBA520` past the header².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00536F8A`-`0x00536FEF` |
| ² | `0x00536FF3`-`0x00537022` |

</details>

In `0x00536DD0` an even control byte b copies `b >> 1` literal bytes, and an odd one with the next byte copies
`(next >> 4) + 3` bytes from `((word >> 1) & 0x7FF) + 1` bytes back. The word is `b | next << 8`¹;
the back copy goes byte by byte through the output, so it can repeat bytes it has just written, and a control byte
of 0 copies nothing. `0x00536DD0` returns its output count, or 0 without reading for a size of 0 or less².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00536E68` |
| ² | `0x00536DDB` |

</details>

Both expanders take the input byte at position p from `[0x02EBB538] + p` while p is below `[0x02EBB528]`, and from
`0x02EBA520 + (p − [0x02EBB528])` past it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00536E01`-`0x00536E1F`; `0x00537062`-`0x00537080` |

</details>

`0x00536F30` keeps the size in `0x02CA8A70`¹ and the read position, 12 or 16 past the header's start, in
`0x02CA8A74`². Each expander reads the size³ and the position⁴ once. It compares its output count with the size only after each whole token⁵, so it writes until that count reaches the size or the last token carries it past.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00536F55` |
| ² | `0x00536F64` |
| ³ | `0x00536DD2`, `0x00537036` |
| ⁴ | `0x00536DEA`, `0x00537050` |
| ⁵ | `0x00536F16`; `0x00537150` |

</details>

Each expander stores the position back after each control byte¹, after the second byte of
a back reference or of a repeat², and once after each run of literal bytes³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00536E2B`; `0x00537090` |
| ² | `0x00536E74`; `0x005370C3` |
| ³ | `0x00536F10`; `0x00537143` |

</details>

## Modding notes

- The path comes from the executable's static array for the kind, so only ids that already have a path
  can be sized; adding a file needs a new entry in that array as well. An id past the array's end is
  read past it, since nothing checks the bounds.
- A path whose size entry is −1 is never read. The queue completes its request with the previous read's
  status: as delivered when that is 0 or more, as failed when it is negative.
- The table must stay exactly 820,000 bytes; a shorter file stops the game at boot.
- JP, ASIA and IN share one table, so an edit for one of them belongs in all three.

## Related

- [File requests and the read queue](file-requests-and-the-read-queue.md): where the size becomes a request's byte count.
- [Bigfile archive](bigfile-archive.md): where the named files are read from.
- [Area .nmb index](ard-area-battle-data.md): the kind 26 files and the table of path arrays.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 2 calls with 2 other topics</summary>

**Menus and HUD** (explained on [map screens](../Menus-And-HUD/map-screens.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0053DD10`](../Scripts-And-Script-Commands/event-scenes.md) Input device: query availability state always1 (on event scenes) | is called by | [`0x003C80C0`](../Menus-And-HUD/map-screens.md) (on map screens) |

**Sound and music** (explained on [game application](../Engine-Core/game-application.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x001D6F20`](file-size-tables-fst.md) | is called by | [`0x00210760`](../Sound-And-Music/sound-engine-config.md) (on sound engine config) |

</details>
