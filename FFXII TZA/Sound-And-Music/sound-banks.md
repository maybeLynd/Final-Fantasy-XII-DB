[Home](../../README.md) / [Sound and music](README.md) / Sound banks

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Sound banks: the bank files that hold every sound effect, battle voice and music track, how each is named and found, and how a sound id names a bank and a slot | format | Sound and music | The sound engine | The bank container shared by sound effects, battle voices and music: its header and chunk directory and the checks the reader makes, the four bank families with their folders, name patterns and loaders, the SE block index that lists a block's sounds, the block-id rule, the 64-entry block registry, how a sound id splits into a registry slot and a sound slot, the effect-file records that open the six-digit banks, the audio manager's five controllers, and the files the PC build never opens. | 0x007CFF90, 0x007CF6B0, 0x00223AD0, 0x00222DC0, 0x00222740, 0x0036ED50, 0x002E60F0, 0x003A1650, 0x003A1180, 0x002105E0 |

## What the player sees

- Every sword hit, menu blip, spell and footstep plays from a sound bank; the game ships no loose sound files.
- Battle voices come from 46 banks per language: the party members, guests and summons the model sound tables name,
  and the Imperial soldiers, judges and other enemies whose battle records name one. Nine English summon banks hold an
  eleventh line. Every bank holds these ten: three for attacking, three for taking damage, two for a critical and two
  for being knocked out.
- Each language ships 66 voice banks: the game's path lists reach only the first 64, `shout00`-`shout63`, and 18 of
  those are named by no model or battle record (see Files nothing loads).
- Music plays from much larger bank files, one per track.

## Where it comes from

### The families

All banks are under `ps2data/sound`. The audio manager built by `0x002105E0` holds one controller per family, and
each controller's bank class names the family in its run-time type name.

| Family | Files | Name | Opened by | Manager |
|---|---:|---|---|---|
| block banks, `SebAudioBank` | 248 | `se/sead_data_win/se<n>/se<n>.win.sab`, three digits | `0x00223AD0`, format `"%s/se%03d/se%03d%s"` (`0x00908A38`) | `+0x08` |
| six-digit banks, `SepAudioBank` | 4,097 | `se/sead_data_win/se<id/1000>/se<id>.win.sab`, six digits | `0x00222DC0`, format `"%s/se%03d/se%06d%s"` (`0x009089A8`) | `+0x10` |
| battle voices, `ShoutAudioBank` | 66 per language | `shout/<us or jp>/shoutNN/shoutNN.win.sab` | `0x0036ED50`, by index from the path arrays of kinds 33 and 39 | `+0x20` |
| music, `MusicAudioBank` | 116 | `music/magi_data/win/musicNNN.win.mab` | `0x00222740`, format `"%s%03d%s"` from `PS2Data/sound/music/magi_data/win/music` (`0x009088E0`) | `+0x00` |
| block indexes | 248 | `se/block/se<n>.seb` | `0x002E60F0`, kind 32 | - |

The manager's fifth controller, at `+0x18`, is `StreamAudioController`. The two SE folders' root is
`PS2Data/sound/se/sead_data_win`¹, and `.win.sab` comes from `0x00908998`. Music ids run 7, 15-92,
94-116 and 200-213.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00908950` |

</details>

Every shipped bank and index is listed, with its header, contents, loader and what names it, in
[`sound-music-bank-files.tsv`](sound-music-bank-files.tsv), [`sound-se-bank-files.tsv`](sound-se-bank-files.tsv),
[`sound-block-index-files.tsv`](sound-block-index-files.tsv) and [`sound-voice-bank-files.tsv`](sound-voice-bank-files.tsv).
The columns are under Shipped data.

A character's sound record names up to three sound blocks. For each one the game loads the block's index file
(`.seb`), files it in a list of at most 64 loaded blocks and opens the matching `.win.sab` bank; a sound id then names
a block by its place in that list and a sound by its slot in the block.

### Block banks and the block index

An actor's sound-effect record names up to three SE blocks as `u16` ids, bit `0x8000` meaning no block. `0x002E60F0`
turns each id into an index into the kind-32 path array of 608 `.seb` paths at `0x01E7FCF0`¹. The
array holds `se000`, `se007`, `se001`-`se006`, then `se200`-`se499` from index 8 and `se700`-`se999` from index 308:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E6157`-`0x002E618E` |

</details>

| Block id | Index |
|---|---|
| 0, 1, 2 | 0, 1, 3, which are `se000`, `se007` and `se002` |
| 3-499 | id - 192 |
| 500 and up | id - 392 |

So ids 200-499 and 700 and up name the file with the same number, and ids 192-199 name the first eight entries,
`se000`, `se007` and `se001`-`se006`. 247 of the 248 shipped `.seb` files are reached by
their own number, and `se007` by id 1. The index file is read into a block¹ and registered by
`0x003A1650`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E6277` |

</details>

### The block registry

`0x003A0C90(block)` keeps 64 records of `0x18` bytes at `0x02AEEDC0`, sorted by block number at `+0x04`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | A block already registered adds one to the use count at `+0x0E`, and the new copy of the file is freed. |   |
| 2 | A new block takes a free record, clears the record's bit in the bitmap at `0x02AEF3F0` (`0x003A0DD3`-`0x003A0DE8`; `0x003A1650` sets it once the bank is built), and is passed to `0x002DEF00(slot & 0x3F, file)`, which builds a `SebAudioBank` through `0x001DBD20`, `0x00210B60` and `0x0021B430`. | `0x003A1650` |
| 3 | `0x00223AD0` reads the index, stores the block registry slot at bank `+0x3C` and the block number at `+0x38`, and opens the block's `.win.sab`. | `0x00223CB1`-`0x00223D05` |

`0x003A0C90` walks the block list while the record's block `+0x04` is not above the new block, a signed compare, and
keeps the last record it passed¹. When that record holds the same block it raises `+0x0E` by
one and answers the handle with bit `0x80000000` clear². Otherwise the new record is linked
after it, or after the list's head when no record was passed.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A0CC0`-`0x003A0CE0` |
| ² | `0x003A0D05`-`0x003A0D19` |

</details>

The new record is unlinked from the free list with `0x003A1750`. It gets the block at `+0x04` and the qword `0x10000` at
`+0x0C`: state 0, permanent 0, use count 1 and `+0x10` = 0¹. The answer is the handle with bit
`0x80000000` set².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A0DBB`, `0x003A0DCA` |
| ² | `0x003A0DEA` |

</details>

`0x00223AD0(bank, slot, block, load id, index)` first calls `0x00223A20(bank)`. For each present slot it takes a 10-byte
node from `0x00220CD0(0x00221710())` and files it in the bank's map at `+0x58` under the slot's number: it looks the
number up from the root `+0x70`, adds a map entry with `0x001FB470` when there is not one, and stores the node at the
entry's `+0x28`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00223B9D`-`0x00223C50` |

</details>

After the slots it stores the first 16 bytes of the index at bank `+0x40`, the load id at `+0x28` and state 1 at
`+0x30`¹. The file request comes from `0x002120E0(0x002125E0())`: dword `+0x00` = 1, the callback
`0x00222200` at `+0x08`, the bank at `+0x10`, byte `+0x18` = 1, the name copied to `+0x20` and the address of bank
`+0x50` at `+0x120`². It is queued with `0x002121C0(manager, request, flag)`. The flag is 1 when
`0x0017D930()` and `0x001D6B40(name)` both answer non-zero, else 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00223C76`-`0x00223CA0` |
| ² | `0x00223CDA`-`0x00223D1B` |
| ³ | `0x00223D22`-`0x00223D7D` |

</details>

`0x003A1650(file)` answers -1 when the file handle gives no data¹. When `0x003A0C90` answers -1
or a handle with bit `0x80000000` clear, a block already registered, it frees the file² and answers
that value³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036B130`, `0x003A1667` |
| ² | `0x00369800` |
| ³ | `0x003A1683`-`0x003A168E`, `0x003A1729`-`0x003A1730` |

</details>

Any other answer is a new block. `0x003A1650` clears bit `0x80000000` and passes `0x002DEF00` the record's index, or -1
when the record's generation and index no longer equal the handle¹. It stores the result at
record `+0x10`, the file handle at `+0x14` and state 1 at `+0x0C`, sets the record's bit in `0x02AEF3F0`, calls
`0x0036A0B0(file)` and answers the handle².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A169F`-`0x003A16D4` |
| ² | `0x003A16D9`-`0x003A1712` |

</details>

`0x002DEC10` reads an index's block number, the `i16` at `+0x08`, for `0x003A1650`. A record's handle is its generation
`+0x0A` over its index `+0x08`, and every user compares the whole handle before it trusts a record:

- `0x003A0F80(handle)` counts a use down. At 0, unless the record is permanent (`+0x0D`), it frees the slot's bank
  (`0x002DEEF0`, which hands `0x0021B430` no file), adds one to the generation, unlinks the record¹ and puts
  it at the head of the free list `0x02AEF3D8`.
- `0x003A1750` takes a record out of its list through the links `+0x00` (next) and `+0x02` (previous) and sets both to
  `0xFFFF`.
- `0x003A0EA0`, run by `0x0036D890`, walks the records marked in the bitmap `0x02AEF3F0`. A record whose `+0x10` is set
  and for which `0x002DEE90` answers 0 gets state 2 at `+0x0C`, `+0x10` = 0 and its bitmap bit (by `+0x08`)
  cleared, and its file handle `+0x14` is released² and freed³. `0x0036D890` calls `0x00360B50`
  before `0x003A0EA0` and ends in a jump to the empty `0x0016D6A0`⁴.
- `0x003A1290(handle)` answers the record's byte `+0x0C` for `0x002E60F0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A1750` |
| ² | `0x0036D200` |
| ³ | `0x00369800` |
| ⁴ | `0x0036D894`-`0x0036D8A2` |

</details>

`0x003A13F0` loads three blocks once at start-up: blocks 0, 1 and 2, which `0x002ED8C0` maps to `se000`, `se007` and
`se002`. Their callbacks `0x003A1390`, `0x003A1330` and `0x003A12D0` register each one¹, keep its handle at
`0x02AEF3FC`, `0x02AEF400` or `0x02AEF404`, and mark the record permanent.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A1650` |

</details>

The table holds 66 entries of the record layout, `0x02AEEDC0`-`0x02AEF3EF`: the 64 records, then two list heads.

- The start-up loop sets entry *r* to next *r* + 1¹, previous *r* - 1², block -1
 ³, index *r*⁴ and generation and use count 0⁵, while *r* is below
  `0x42`, a signed 32-bit compare⁶.
- Entry 64 heads the list of registered records, sorted by block. `0x003A0C90` starts its walk at its `+0x00`
 ⁷ and, for a block lower than every registered one, links the new record after it, taking its index
  `+0x08`, 64, as the new record's previous link⁸.
- Entry 65 heads the free list. Its `+0x00` is `0x02AEF3D8`, and `0x003A0F80` gives a freed record its index `+0x08`,
  65, as the previous link⁹.
- The start-up stores below close both lists, so records 0-63 form the free list and the block list is empty.
- A new block takes the free list's first record. With the free list empty `0x003A0C90` answers -1
 ¹⁰, so at most 64 blocks are registered at once.
- Every link is an `i16` read sign-extended, and a negative link ends a walk.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A1447` |
| ² | `0x003A144E` |
| ³ | `0x003A1454` |
| ⁴ | `0x003A1443` |
| ⁵ | `0x003A145B`, `0x003A1457` |
| ⁶ | `0x003A1463` |
| ⁷ | `0x003A0CA0` |
| ⁸ | `0x003A0CB1`, `0x003A0CFF`, `0x003A0D66` |
| ⁹ | `0x003A101B`, `0x003A1039` |
| ¹⁰ | `0x003A0D2C`-`0x003A0D35` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02AEEDC2` | `i16` | 0 | record 0's previous link: 65 at start-up, the free-list head | `0x003A13F0`: -1 (`0x003A144E`), then `0x41` (`0x003A1497`); the link updates, when record 0 is the record or a neighbour: `0x003A0C90` (`0x003A0D96`, `0x003A0DA3`), `0x003A0F80` (`0x003A1039`, `0x003A1047`), `0x003A1750` (`0x003A17AE`, `0x003A17B9`) | `0x003A1750` (`0x003A175C`), when record 0 is unlinked |
| `0x02AEF3A8` | `i16` | 0 | record 63's next link: -1 at start-up, the end of the free list | `0x003A13F0`: 64 (`0x003A1447`), then -1 (`0x003A1468`); the link updates: `0x003A0C90` (`0x003A0D9B`, `0x003A0DA8`), `0x003A0F80` (`0x003A103E`), `0x003A1750` (`0x003A17A5`, `0x003A17B6`) | `0x003A0C90` (`0x003A0CD4`, `0x003A0D63`); `0x003A1750` (`0x003A1764`) |
| `0x02AEF3C0` | `i16` | 0 | the block list's first record, entry 64's next link; -1 while no block is registered | `0x003A13F0`: 65 (`0x003A1447`), then -1 (`0x003A1481`); `0x003A0C90`, a new first record (`0x003A0DA8`); `0x003A1750`, when the first record is unlinked (`0x003A17A5`) | `0x003A0C90` (`0x003A0CA0`, which stops on a negative value at `0x003A0CBA`; `0x003A0D63`) |
| `0x02AEF3C2` | `i16` | 0 | entry 64's previous link: -1 at start-up | `0x003A13F0`: 63 (`0x003A144E`), then -1 (`0x003A1474`) | no instruction names it; `0x003A1750` reads the previous link only of the record it unlinks, the free list's first record (`0x003A0D5E`) or a record named by a handle (`0x003A100E`) |
| `0x02AEF3DA` | `i16` | 0 | entry 65's previous link: -1 at start-up | `0x003A13F0`: 64 (`0x003A144E`), then -1 (`0x003A148B`) | no instruction names it; as for `0x02AEF3C2` |

`0x003A13F0` is called once, by the boot `0x00266D10`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00266DF0` |

</details>

### Sound ids

A sound id is `block registry slot << 9 + sound slot`. `0x003A1180(slot)` builds it from the current block handle at
`0x02AEF3FC`. It answers -1 when `0x00267330(0)` is non-zero¹, or when that handle is -1 or its
record does not match².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A1180`-`0x003A118F` |
| ² | `0x003A11AB`-`0x003A11D1` |

</details>

The record is entry `handle & 0xFFFF` of `0x02AEEDC0` (24 bytes each), and it matches when its word `+0x0A` shifted
left by 16 and ORed with its word `+0x08` equals the handle with bit `0x80000000` cleared¹. The id is
that word `+0x08` shifted left by 9 plus the slot, with no bound on the slot².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A11AF` |
| ² | `0x003A11D7`-`0x003A11DA` |

</details>

`0x003A11F0(slot)` builds the same id without the `0x00267330` test, for `0x00249CA0`. `0x003A1100` and `0x003A1070` build ids
from the blocks at `0x02AEF400` and `0x02AEF404`. Both answer -1 while `0x02AEF400` is -1¹, which
happens when block 1's callback `0x003A1330` stores a failed registration there².
`0x003A1070` also answers -1 when `0x00267330(0)` is not 0³ and when the handle `0x02AEF404` is -1 or
its record does not match⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A1106`, `0x003A1076` |
| ² | `0x003A1344`, `0x003A134A` |
| ³ | `0x003A108A`-`0x003A1093` |
| ⁴ | `0x003A1095`-`0x003A10C8`, `0x003A10DB` |

</details>

Until that callback runs the word is 0: it is in the zero-filled tail of `.data`, and `0x003A13F0` stores -1 only to
`0x02AEF3FC` and `0x02AEF404`¹. 0 is the handle of record 0 while its generation is 0, as the
start-up loop leaves it², so in that window `0x003A1100` answers the slot itself, an id in
block registry slot 0³, unless `0x00267330(0)` is non-zero, and `0x003A1070` passes its test and builds from
`0x02AEF404` once block 2 is loaded.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A14BE`, `0x003A153D`, `0x003A15BC` |
| ² | `0x003A1443`, `0x003A145B` |
| ³ | `0x003A115E` |

</details>

`0x0021B5B0(id)` finds the bank whose `+0x3C` equals `id / 512`¹. An index file has 128 slots,
so slots 128-511 of each id range name nothing.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0021B5DF`-`0x0021B5FA` |

</details>

### Six-digit banks

Effect and sound files carry `SeSep` records that name six-digit banks; 4,318 files hold them (2,304 `.snd`, 1,461
`.efx`, 545 `.mpk`, 7 `.cm`, 1 `.spp`). `0x002DF070` walks the records while each starts with `SeSep` and fits, and
calls `0x001DBE60(id, record + 0x10)` for each. `0x0021A040` skips an id already loaded, and `0x00222DC0` stores the id and
`id / 1000` and copies the record's `u32` and `u8` twice into the bank (`+0x40`/`+0x44`, `+0x45`/`+0x49`).

`0x00222DC0(bank, id, load id, record)` also stores the load id at `+0x28` and state 1 at `+0x30`, and queues the same
kind of request as the block bank's: callback `0x00222200`, the bank, byte `+0x18` = 1, the name and the address of bank
`+0x50`, through `0x002121C0(manager, request, 0)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222E1E`, `0x00222E61`, `0x00222E9C`-`0x00222EEE` |

</details>

The sound records of effect files open their banks through the table of 32 entries of `0x84` bytes at `0x02EBBA00`.
The effect loader `0x00504060` adds an entry for a kind-1 record and opens its banks, or adds a reference to it¹; an entry holds the kind, a reference count `+0x02`, the bank id `+0x04` and up to 30 play handles:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003D7CE0` |

</details>

- `0x003D7C50(kind, id, handle)` keeps a handle in the entry's first empty cell.
- `0x003D7E90(entry)` counts the handles that still play¹ and clears the rest.
- `0x003D7DC0`, run from `0x00258D70` and `0x00258E40`, empties every kind-1 entry with no reference and no playing handle
  and releases its bank²; it leaves kind-3 entries alone.
- `0x003D7F30(kind, id)` lowers the use count of the first entry of that kind and id by 1. It answers -1 when there is
  none or when references are left. At 0 or below, a kind-1 entry with a playing handle stays and the answer is -1;
  otherwise its bank is released, its kind becomes 0 and the answer is 0. A kind-3 entry is emptied through
  `0x002DEB40(id)` and the answer is its index³.
- While `0x00181DD0()` answers non-zero, an entry whose dword `+0x80` is 0 is protected: `0x003D7DC0` passes it over
 ⁴ and `0x003D7E90` answers -1 for it⁵, so `0x003D7F30` does not release it
  either.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEE80` |
| ² | `0x002DF050` |
| ³ | `0x003D7F50`-`0x003D7FEC` |
| ⁴ | `0x003D7E02`-`0x003D7E12` |
| ⁵ | `0x003D7EA6`-`0x003D7EB7` |

</details>

`0x003D7CE0(kind, id)` answers -1 for an entry it already holds, after raising its count by one, and -1 when all 32
entries are taken. Otherwise it fills the first entry whose kind word is 0: kind, count 1, id, the 30 handles zeroed
and `0x00181DD0()` stored at `+0x80`, and answers the entry's index¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003D7D00`-`0x003D7DA2` |

</details>

`0x00504060(node, payload)` first frees the node's old block `+0x28`¹ and, when the old id `+0x14` is not 0
and the kind byte `+0x18` is 1 or 3, calls `0x003D7F30(kind, id)`². It copies the payload's size
`+0x00` to node `+0x10`, the id `+0x04` to `+0x14` and the kind byte `+0x08` to `+0x18`, allocates the size³, keeps the block at `+0x28` and copies the bytes from payload `+0x10`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003697F0` |
| ² | `0x00504075`-`0x005040B6` |
| ³ | `0x0036A100` |
| ⁴ | `0x005040BB`-`0x005040FE` |

</details>

Kind 3 calls `0x003D7CE0(3, id)`. Kind 1 calls `0x003D7CE0(1, id)`; unless the answer is -1 it runs
`0x002DF070(block, size - 4)`, keeps the result at node `+0x2C` and calls `0x002DEE90(-1)`¹. The
function answers `payload + 0x10 + 2 * size`: the size is added at `0x0050410A` and again at `0x00504161`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00504117`-`0x00504154` |

</details>

### Battle voices

`0x0036ED50` loads both languages of one voice bank. The index is the record's `i16` at `+0x14`. For each language
it asks the size table for file `index` of kind 33 (`us`, `0x0036ED7C`) or kind 39 (`jp`, `0x0036EE0D`). A size of 0
or less requests nothing and sets the record's `+0x04` (`us`) or `+0x08` (`jp`) to `0xFFFF`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036EDFE`, `0x0036EE85` |

</details>

Otherwise it allocates the size in arena 6 (`0x0036C1D0(6, 5)`, `0x0036B160`, `0x0036C140`), keeps the buffer handle at
`+0x0C` (`us`) or `+0x10` (`jp`), sets the state byte `+0x00` to 1 and byte `+0x03` to 0, and requests the file
through `0x0032E620`¹. Both requests carry the handle
`(s8 +0x02 << 4) | s8 +0x01`², by which the finished load finds the record.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036EDA0`-`0x0036EDF7`, `0x0036EE28`-`0x0036EE7E` |
| ² | `0x0036ED81`-`0x0036ED92` |

</details>

- The kind-33 array at `0x01E127D0` holds the 64 `us` paths and ends there: the cell at `0x01E129D0` is 0.
- The kind-39 array at `0x01ECB7E0` starts with the 64 `jp` paths and goes on to other files: the cell at `0x01ECBBE0` is
  a live pointer.
- Each finished load finds its record by the handle, in `0x022D9AB0` when `handle & 0xF0` is 0 and otherwise in
  `0x022D9AE0`, at `handle & 0xF` times `0x18`. It registers the bank through `0x001DC130` with 1 for `us`¹
  and 0 for `jp`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036EAB0` |
| ² | `0x0036E9F0` |

</details>

The state 3 that lets a voice play is set when both languages have answered, or as soon as one of them fails: a load
whose registration returns 0 frees its own buffer and sets 3 without waiting for the other¹. So state 3 says that the pool is done with the bank, not that both languages are there.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036EA74`-`0x0036EA96`, `0x0036EB34`-`0x0036EB56` |

</details>

The two completions are the same code. Each locks the language's buffer with `0x0036A0B0`, sizes it with `0x0036C100` and
calls `0x002DF450(slot, bank, data, size, language)`: the slot is the record's signed byte `+0x01`, raised by 2 when
byte `+0x02` is not 0, and the bank is the `i16` at `+0x14`¹. The answer
goes to `+0x08` for `jp` and `+0x04` for `us`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036EA36`-`0x0036EA6F`, `0x0036EAF6`-`0x0036EB2F` |

</details>

An answer of 0 frees the buffer¹, zeroes its handle and sets the state byte to 3. Any other answer sets
state 3 only when the other language's field is not 0². A handle of -1
is read as a null record. `0x001DC130` passes its five arguments on to the method `0x002111F0` of the manager `0x00210B30()`
gives³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00369800` |
| ² | `0x0036EA74`-`0x0036EA96`, `0x0036EB34`-`0x0036EB56` |
| ³ | `0x001DC14E`-`0x001DC16A` |

</details>

`0x0036F000` answers 1 only when no record of either table is in state 1 or 2, so every voice load has finished.

### What names each bank

A music track number reaches the bank loader `0x00222740` only through the four track slots. `0x00361630` is called by
`musicread`¹, the start of `musicplay`², `0x0035CC57` and `0x0035CC82` with the area's track
from `0x0026DE00`, the two change tasks³ and the game-over task, which asks for track 7⁴. The change tasks are scheduled by `0x003614E0`, which `0x003614C0` calls for the area's
track⁵ and for `musiccrossplay_22f`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0034174B` |
| ² | `0x003427D6` |
| ³ | `0x00360F3C`, `0x003613DF` |
| ⁴ | `0x003EF3D0`, `0x003EF42C` |
| ⁵ | `0x002620A8` |
| ⁶ | `0x00347367` |

</details>

The area's track is the music table's¹, the saved override set by `setnowmapmusicno`, or `0x5A` in
chocobo mode and `0x5B` in summon mode ([Music](music.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EAA70` |

</details>

`0x00222740(bank, track, load id)` takes a reader from `0x00220C70(0x00221710())` into bank `+0x48`, stores the load id at
`+0x28`, the track at `+0x50` and state 1 at `+0x30`, builds the name with `%s%03d%s` and `.win.mab`¹ and gives it to the reader with `0x00225C40`². It takes the sound object from
`0x00221D10(bank)` and calls `0x007A4B30(sound + 8, [reader + 0x08], 0x100000, reader, 8, sound)`, then
`0x00225590(sound, track)`, `0x002255A0(sound, 1)` and `0x00225580(sound, 1)`. It ends with state 2 and `0x00212A70(load id)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00908940`, `0x00908930` |
| ² | `0x00222771`-`0x002227EF` |
| ³ | `0x002227F4`-`0x0022286B` |

</details>

A block is registered through `0x003A0C90` from two places: `0x003A1650`, for the start-up blocks 0, 1 and 2¹ and for the block ids of a model's `charseinfo` row², and the developer verb
`debug_registcharsep` `0x206F`³, which no shipped script calls.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A13F0` |
| ² | `0x002E60F0` |
| ³ | `0x0050CAB2` |

</details>

A six-digit bank is opened only by `0x00222DC0`, reached from `0x002DF070` alone (`0x0021A0CB` <- `0x00210C40` <-
`0x001DBE60` <- `0x002DF0B8`). `0x002DF070` walks `SeSep` records for the map binder `0x003635E0` (`0x0036362D`, slot 0 of
the block pack), the event sound slots¹ and the effect loader `0x00504060`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003DEC14`, `0x003DF3B7` |
| ² | `0x00504149` |

</details>

A voice bank is loaded by `0x0036ED50` from the voice pool `0x0036F0F0`¹, which the model rebuild calls² with the bank `0x002ED910` gives: an enemy's battle record word `+0x26` (`0x003212E0`, kind byte 1 at
`0x003212FF`), or else the model's `charseinfo` row
([Character sound tables](../Game-Files-And-Data-Tables/character-se-tables-chse.md)). The verb
`actoriopvoiceread` `0x0341`³ also feeds the pool, and no shipped script calls it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036F224` |
| ² | `0x0037B896` |
| ³ | `0x003466CB` |

</details>

## Layouts

All multi-byte fields are little-endian.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[4]` | magic | "sabf" in a .sab, "mabf" in a .mab |
| `+0x04` | `u8` | version | 2; below 2 the directory is at +dirDelta |
| `+0x05` | `u8` | flags | bit `0x1`: the bank's sound check `0x007A8CF0` takes sound 0 whatever number it is asked for (`0x007A8D94`-`0x007A8DA5`), and a music bank of version 2 or later answers that any number is present (`0x007A8E28`-`0x007A8E34`); set in every six-digit bank and every `.mab`, clear in the others |
| `+0x06` | `u16` | dirDelta | `0x10` |
| `+0x08` | `u8` | chunkCount | 4 in a .sab, 3 in a .mab |
| `+0x09` | `u8` | nameLength | length of the bank name at `+0x10` |
| `+0x0A` | `u16` | param | 1 makes the voice mixer drop the front-back pan |
| `+0x0C` | `u32` | fileSize | the file's length |

The bank name follows at `+0x10`, `nameLength` bytes and a zero. The chunk directory starts at
`((0x10 + nameLength) & 0xF0) + dirDelta`, which is `0x20` in every shipped file.

In a six-digit bank the name at `+0x10` is the folder, `se<id/1000>`, and the bank's one sound carries the file's
own name, `se<id>`. Block and voice banks carry the file's name, and every music bank carries `music`.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[4]` | tag | "snd " "seq " "trk " "mtrl" in a .sab; "musc" "inst" "mtrl" in a .mab |
| `+0x04` | `u32` | flags | `0x00100000` |
| `+0x08` | `u32` | offset | from the start of the file |
| `+0x0C` | `u8[4]` | pad | 0; read by no function: `0x007CF6B0` and `0x007D0580` read the tag and the offset, and the five functions that call `0x007CF6B0` (`0x007D0210`, `0x007D0580`, `0x007E3450`, `0x007E3CF0`, `0x007E48D0`) read the offset `+0x08` of the entry it returns and not its `+0x0C`; nothing fixes its width |

The records the game reads in a sound bank's `snd ` chunk:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x02` | `u16` | nameOffset | the sound's name, from the record's start |
| `+0x04` | `u8` | playable | 0 makes `0x007A8CF0` refuse the sound (`0x007A8DE3`); 1 in every playable shipped sound |
| `+0x08` | `u16` | number | the number `0x007A8F40` matches when an id carries bit `0x40000000` (`0x007A8F94`-`0x007A8F9D`); equal to the record's position in every block and voice bank |

`0x007A8CF0(handle, number)` runs inside the critical section `0x007B24F0()` gives. It answers 0 when `0x007B2470` finds no
bank for the handle or the bank's method `+0x20` answers 0¹. A bank whose dword `+0x48` is 1 is
a sound bank: its method `+0x28` gives the file and `0x007CFB30` the `snd ` chunk. With the file's flag bit `0x1` the
answer is whether entry 0's `playable` byte is not 0, whatever the number².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A8D1A`-`0x007A8D52` |
| ² | `0x007A8D94`-`0x007A8DB2` |

</details>

Without it a negative number, or one at or above the chunk's count `u16 +0x04`, answers 0, and any other the number's
`playable` byte¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A8DB8`-`0x007A8DEB` |

</details>

Any other bank is read as music through its method `+0x30` and `0x007D0580`. From version 2 with flag bit `0x1` every
number is present; otherwise a number is present when it is 0 or more and below the chunk's count `u16 +0x04`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A8E28`-`0x007A8E49` |

</details>

The music header fields that name its sections (the readers are on [Interactive music](interactive-music.md)):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x02` | `u16` | nameOffset | the music's name, `music<NNN>` in every shipped bank |
| `+0x04` | `u8` | sectionCount | 3 in every shipped bank; section *n* is music version *n* |
| `+0x48` | `u8` | nameLength | the offset table follows the name, at `nameOffset + ((nameLength + 0x10) & 0xF0)` |

A section header gives its name offset at `u16 +0x02` and its name length at byte `+0x04`.

A material record holds its header size at `u16 +0x02`, the channels at byte `+0x04`, the codec at `+0x05`, the rate
at `u32 +0x08` and the loop region at `+0x0C`-`+0x10` (`0x007EBAD0`, [Sound engine](sound-engine.md)). The codec
header's size follows at `u32 +0x14` and the sample data's size at `+0x18`; in a `.sab` bank the header, the codec
header and the data end exactly at the next material or at the file's end.

In a music bank that end is rounded up to 16 bytes: of the 348 music materials 49 need no padding and 299 have 2 to 14
zero bytes, 2,490 in all. So find a material through the offsets of the `mtrl` chunk, not by adding up the sizes.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[8]` | magic | "SeBlock " |
| `+0x08` | `i16` | block | the number in the file name |
| `+0x0A` | `i16` | slotCount | 128 |
| `+0x0C` | `u32` | fileSize | the file's length |
| `+0x10` | `i32[128]` | slotOffset | each slot's offset, counted from `+0x10 + 4 * slotCount`, the end of this table, `+0x210` for 128 slots (`0x00223BBA`-`0x00223BC5`); -1 for an empty slot |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | word | copied as a dword twice into the slot's node by `0x00223AD0`, read by no bank method |
| `+0x04` | `u8` | flags | the slot's start flags, read when the sound starts (`0x00224570`) |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[5]` | magic | "SeSep" |
| `+0x08` | `i32` | id | the six-digit bank id |
| `+0x0C` | `u32` | size | record length in the bits `0x7FFFFFFF` |
| `+0x10` | `u32` | word | copied to bank `+0x40` and `+0x45` |
| `+0x14` | `u8` | flags | copied to bank `+0x44` and `+0x49` |

## Shipped data

<details>
<summary>Show the shipped data</summary>

Every value below holds in all 4,609 `.sab`, 116 `.mab` and 248 `.seb` files:

| Field | `.sab` | `.mab` |
|---|---|---|
| magic, version, `dirDelta` | `sabf`, 2, `0x10` | `mabf`, 2, `0x10` |
| chunks | `snd `, `seq `, `trk `, `mtrl` | `musc`, `inst`, `mtrl` |
| name length | 5 for `se` banks, 7 for `shout` banks | 5 |
| `+0x05` | 1 in the 4,097 six-digit banks, 0 in the 248 block banks and 264 voice banks | 1 |
| `+0x0A` | 350 values; 1 in 157 banks, starting `se001001` | 10,000 |
| `fileSize` equals the length; chunk offsets rising, the first at the directory's end | yes | yes |

The `.seb` files are `se000`, `se002`, `se007`, `se200`-`se434` and `se700`-`se709`, 708 to 24,968 bytes, with
4,404 slots present. The slot flag byte takes the values 0 (2,647 slots), 128 (1,574), 1 (133), 4 (33), 5 (11), 17
(5) and 8 (1).

### The music banks

Each of the 116 `.mab` banks holds one music of three sections, two-channel HCA at 48,000 Hz. Section 0 is named
for its recording, for example `31_FinalFantasyXII-GameOver` in `music007`; section 1 is `bgm_<NNN>` in most
banks; section 2 `bgm_<NNN>s` in most. The game starts every music in the section of the music version option
([Music](music.md)), which the settings reset sets to 1 (`0x002DF530(1, 1)`,
[Game settings](../Saving-Loading-And-Settings/game-settings.md)). Banks 208, 209, 210 and 212 name their sections `E2NN` and track 211
`bgm_211`.

| Track | Section 0 |
|---|---|
| 7 | the game-over music, `31_FinalFantasyXII-GameOver` |
| 90 | the chocobo music, `59_FinalFantasyXII-Chocobo(FFXIIVersion)` |
| 91 | the summon music, `74_FinalFantasyXII-Esper` |

The other 113 are in [`sound-music-bank-files.tsv`](sound-music-bank-files.tsv). Tracks 102, 106 and 114 carry the
same three section names as 61, 95 and 72.

Each section has one layer, and the layer names the material it plays: `0x007C3570` takes layer *k* from the
section's offset table¹ for every *k* below the section's byte `+0x05`² and requests the
material `u16 +0x04` of that layer³. The `inst` chunk is empty in every bank. Section *n*
plays material *n* in 320 of the 348 sections.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007D03B0` |
| ² | `0x007C3682` |
| ³ | `0x007C3616`, `0x007C364F` |

</details>

In 94 banks the three versions play three materials with different sample data. In 15 banks Original and OST both
play material 2 (tracks 17, 26, 44, 61, 84, 85, 87, 99, 102, 110, 111, 112, 116, 204 and 207), in six all three
versions play material 2 (43, 208, 209, 210, 211 and 212), and in track 104 Reorchestrated and OST play material 2.
These 22 banks hold 28 materials that no version plays.

[`music-versions.tsv`](music-versions.tsv) gives each bank's three section names, the material and seconds of each
version, the versions that play one sample data, the materials no version plays and the other banks that hold the
same sample data.

### Columns of music-versions.tsv

One row per music bank, 116 rows, by `track`. A version is the section of the same number: Original is section 0,
Reorchestrated section 1 and OST section 2.

| Column | Holds |
|---|---|
| `section_0_original`, `section_1_reorchestrated`, `section_2_ost` | the name each section header gives (name offset `u16 +0x02`, length byte `+0x04`); the same as `section0` to `section2` of sound-music-bank-files.tsv on all 116 rows |
| `material_per_version` | the material each version plays, the material `u16 +0x04` of its section's one layer, written `Original 0, Reorchestrated 1, OST 2`; that form on 94 rows, `Original 2, Reorchestrated 1, OST 2` on 15, `Original 2, Reorchestrated 2, OST 2` on 6 and `Original 0, Reorchestrated 2, OST 2` on 1 |
| `seconds_per_version` | the length of all coded frames of each version's material in seconds, in the same form; on all 116 rows the three add up to `material_seconds` of the bank in sound-music-bank-files.tsv |
| `versions_with_one_sample_data` | the versions that play the same material: `Original and OST` on 15 rows, `Original and Reorchestrated and OST` on 6, `Reorchestrated and OST` on 1; `-` on the 94 rows where the three versions play three materials |
| `material_no_version_plays` | the material numbers that no version's layer names: `0` on 15 rows, `0, 1` on 6, `1` on 1, 28 materials in all; `-` on 94 rows |
| `same_sample_data_in_other_banks` | for each version whose material holds the same sample data as a material of another bank, `Version (material m) = track T material n`, entries separated by `; `; filled on 20 rows, `-` on 96 |

### The block banks

The 248 block banks hold 6,395 sound records. 4,410 have byte `+0x04` set and can play; 1,985 are empty. The
`.seb` slots name 4,376 of the playable sounds, one slot names an empty sound (`se301` slot 21), and 27 slots lie
past their bank's last sound:

| Block | Slots | Bank sounds | What does not match |
|---|---:|---:|---|
| `se007` (block 1) | 1-4 | 0-3 | slot 4 is past the bank; sound 0 has no slot |
| `se228`, `se241` | 0-18, 32-43 | 0-30 | slots 32-43 are past the bank; sounds 19-30 have no slot |
| `se301` | 0-12, 21, 22 | 0-22 | slot 21 names an empty sound; playable sound 13 has no slot |
| `se330`, `se331` | 0-9, 21, 22 | 0-22 | playable sounds 10-12 have no slot |
| `se353` | 0-12, 21-24 | 0-22 | slots 23 and 24 are past the bank; playable sounds 15 and 16 have no slot |

A slot past the bank or naming an empty sound plays nothing (Loader behaviour), and a sound with no slot cannot be
reached by id. In the 241 other blocks every slot names a playable sound and every playable sound has a slot.

### The six-digit banks

Each six-digit bank holds one sound, named as its file, and one HCA material: 3,251 stereo and 846 mono, 4,080 at
48,000 Hz and 17 at 44,100 Hz, 0.11 to 153.81 seconds long. The folder says what plays them:

| Folders | Banks | Named by |
|---|---:|---|
| `se001` | 157 | map sound lists; ids 1,001-1,999 are the ambiences ([Map sounds](map-sounds.md)) |
| `se010`, `se050` | 502 | map sound lists |
| `se100`, `se101`, `se150`, `se151` | 601 | effect files' sound records |
| `se600`-`se610` | 2,829 | cutscene sound lists in `.snd` packs |
| `se650` | 8 | nothing |

### Battle voice lines

Each language's 66 voice banks hold ten lines per character, named `ve` (English) or `vj` (Japanese), a character
code, a number and an event: 198 `at` (attack), 198 `dm` (damage), 130 `crt` (critical) plus 2 spelt `ctr`, and
132 `dead`. Nine `us` banks, all summons, hold an eleventh line named `vefah_01` and a code.

In five of them, `shout18` (Famfrit), `shout22` (Zodiark), `shout24` (Hashmal), `shout25` (Zalera) and `shout28`
(Mateus), that line is sound 0 and the ten battle lines are sounds 1-10; in the other four and in every `jp` bank
the battle lines are sounds 0-9.

In 18 of the 66 banks the ten battle lines are the same recordings in both languages, byte for byte: `shout09`,
`shout18`-`shout30`, `shout47`, `shout48`, `shout61` and `shout62`. In the other 48 no recording is shared.

A voice id carries the animation variant, 0-9, as its sound number¹. So in English those five summons say the `vefah_01` line where the Japanese voice says the first
attack line, each later variant plays the line before its Japanese counterpart, and no animation sound reaches
`ve<code>_10dead`: the route stops at variant 9².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E9F9E`, `0x003A0E30`-`0x003A0E3F`, `0x00224F5B` |
| ² | `0x002E9F79` |

</details>

`0x00224F10(controller, a2, variant, pan, volume, language)` loads the language with `0x00224C40`, calls `0x00222050` and
takes a sound object from `0x00221D60`. It gives it `0x00225580(sound, a2)`, the variant with `0x002257D0`,
`0x00225590(sound, 1)`, `0x002256E0(sound, 8)`, `0x00221C70(controller, sound, 0)`, `0x002256F0(sound, pan, 0)` and
`0x002257E0(sound, volume, 0)`. A non-zero answer of the play `0x007A78B0(sound + 8, 0.0, 0.0, -1)` sets
`0x00225590(sound, 2)`. It ends in a jump to the controller's method `+0x50` with the sound¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00224F39`-`0x00224FF0` |

</details>

### Files nothing loads

The `.orb.sab` banks and `shout64` and `shout65` are Unused, because a limit in the code stops them. The other
groups except the last are Reserve: a shipped record could name them and none does.

- 132 `.orb.sab` voice banks, 66 per language, each beside a `.win.sab` of the same name; the executable holds no
  `.orb` string.
- `shout64` and `shout65` in both languages: the kind-33 and kind-39 arrays name only `shout00`-`shout63`.
- 18 more voice banks in each language, `shout35`-`shout39`, `shout41`-`shout45`, `shout48`-`shout50`, `shout54`,
  `shout55`, `shout58`, `shout61` and `shout62`: no `charseinfo` row and no battle unit names them.
- Music tracks 24 (`A Small Bargain`), 25 (`A Small Happiness`), 43 (`Battle Drum (Incomplete)`), 106 and 112
  (`Sky Fortress Bahamut (Partial Loop)`): no music-table run, override, mode track, game-over call or script
  argument names them.
- 28 blocks, `.seb` and `.win.sab` both: 206, 216, 220, 228, 330, 375-389, 395, 399-401, 407 and 413-415. No
  `charseinfo` row names them and they are not start-up blocks.
- 59 six-digit banks that no `SeSep` record in any shipped file names, among them all 8 of `se650`; the list is in
  the `used` column of [`sound-se-bank-files.tsv`](sound-se-bank-files.tsv).
- 2 more six-digit banks named only where the game never opens the record: 600173 and 600181, in slot 1 of the
  `sum_a0000` and `sum_c0000` cutscene packs, which their scripts never read.

One record names a bank that does not ship: `600070`, in slot 7 of `sum_a0001.snd`. The scene's script reads slots
0-6 only, in all nine languages, so the record is never opened.

### Columns of the four bank tables

The columns below are those of [`sound-music-bank-files.tsv`](sound-music-bank-files.tsv),
[`sound-se-bank-files.tsv`](sound-se-bank-files.tsv), [`sound-block-index-files.tsv`](sound-block-index-files.tsv) and
[`sound-voice-bank-files.tsv`](sound-voice-bank-files.tsv); the others are the header fields and chunk counts in the
tables of Layouts and Shipped data.

| Column | Holds |
|---|---|
| `file_size_matches` | in all four tables, 1 when the header's `fileSize` equals the file's length; 1 on every row (116, 4,345, 248 and 264 rows) |
| `music_name` | in sound-music-bank-files.tsv, the name at the header's `nameOffset`: `music` and the track in three digits (`music007`) on all 116 rows |
| `section0`, `section1`, `section2` | in sound-music-bank-files.tsv, the names of sections 0, 1 and 2, the same as the three section columns of music-versions.tsv |
| `sound_name` | in sound-se-bank-files.tsv, the name of the six-digit bank's one sound, the same as its file name without `.win.sab` (`se001001`) on all 4,097 six-digit banks; empty on the 248 block banks |
| `material_seconds` | in the music, SE and voice tables, the length of all coded frames of the bank's HCA materials added together, in seconds to two decimals; one material's length is the frame count of its `fmt` chunk times 1,024, divided by its rate, with the samples the decoder drops at the start and the end still in it ([Sound engine](sound-engine.md)). Music banks 24.02 to 1,342.91, block banks 3.20 to 511.04, six-digit banks 0.11 to 153.81, `.win.sab` voice banks 4.31 to 7.94; empty on the 132 `.orb.sab` voice banks, whose materials use codec 4 |
| `referenced_by` | in the music table, each source that names the track, separated by `; `: `music table N runs` and `music table N rungs` (the music table's runs and ladder rungs), `<verb> N calls in N scripts` for each loading verb (`musicread`, `musicplay`, `setnowmapmusicno`, `musicphraseplay`, `musicreplay`, `musicplaysync`, `musiccrossplay`, `musiccrossplay_22f`), `game-over task (0x003EF3D0, 0x003EF42C)` on track 7, `chocobo mode 0x5A` on track 90 and `summon mode 0x5B` on track 91 with the code that sets them, and `event <script> (local variable set to <track>)` on tracks 104, 109, 115 and 208; empty on tracks 24, 25, 43, 106 and 112 |
| `referenced_by` | in the block table, `charseinfo blockN: N rows (...)`, the `charseinfo` field (`block0`, `block1` or `block2`) that names the block, with the first codes of those rows, on 217 rows; `start-up block N (...)` with the addresses of the code on `se000`, `se002` and `se007`; empty on the 28 blocks of Files nothing loads |
| `referenced_by` | in the voice table, `charseinfo voiceBank: N rows (...)` with the first codes of those rows, or `bestiary voice_bank: N rows`, both on 4 rows, separated by `; `; empty on 80 rows |
| `slot_flags` | in the block table, each present slot as `slot:flags`, separated by spaces: the slot number (0 to 126 in the shipped files) and the slot's flag byte `+0x04`, read when the sound starts (`0x00224570`); as many pairs as `slots_present` on all 248 rows |
| `bank_sounds_without_slot` | the bank's sounds, empty ones included, that no present slot names (slot n names sound n), 0 to 21. It equals `bank_sounds` less `slots_present` except where slots run past the bank: 1 on `se007` (sound 0), 12 on `se228` and `se241` (sounds 19 to 30) and 8 on `se353` (sounds 13 to 20), as in the table of The block banks |
| `slots_past_bank` | the slots whose number is the bank's sound count or above: 1 on `se007`, 12 on `se228` and `se241`, 2 on `se353`, 0 on the other 244 rows |

### Every sound in every bank

Three tables cover all 4,609 `.sab` banks and all 248 `.seb` indexes:

| Table | Rows | One row per |
|---|---:|---|
| [`sound-sounds.tsv`](sound-sounds.tsv) | 13,177 | sound of a bank, 13,150, or index slot past the end of its bank, 27 |
| [`sound-block-users.tsv`](sound-block-users.tsv) | 943 | block id in a `charseinfo` row |
| [`sound-selections.tsv`](sound-selections.tsv) | 7,049 | script call of `sebsoundplay`, 6,821, or native call that builds a sound id, 228 |

| `family` | Banks | Sounds | Playable | Empty |
|---|---:|---:|---:|---:|
| `block` | 248 | 6,395 | 4,410 | 1,985 |
| `six_digit` | 4,097 | 4,097 | 4,097 | 0 |
| `voice` | 264 | 2,658 | 2,658 | 0 |

An empty sound has a `snd ` record of 112 bytes with no name and `playable` 0, and `0x007A8CF0` refuses it¹.
It has no sequence, track or material, so those columns hold `-`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A8DE3` |

</details>

Three questions stay in separate columns. The row says the sound is in the bank. `index_state` says whether the
block's index reaches it. The selection columns say what names it: `charseinfo_rows`, `footstep_surfaces`,
`animation_types`, `script_calls` and `native_literals`. A sound can hold a slot and be named by none of them.

| `index_state` | Rows | Meaning |
|---|---:|---|
| `slot` | 4,377 | the block's index has this slot; 4,376 are playable, and one is empty, `se301` sound 21 |
| `no_slot` | 2,018 | the index has no such slot; 1,984 are empty and 34 playable |
| `past_bank` | 27 | the index has this slot and the bank ends before it, so the sound columns hold `-` |
| `-` | 6,755 | a six-digit or voice bank, which has no index |

Below the `snd ` record the links are the ones every shipped bank holds, and the generator stops if one fails. The
first playable sound has the first `seq ` and `trk ` records, the second the second, and so on. A sequence's `u16`
`+0x04` equals its track's `u16` `+0x08`. In a block or voice bank a track's `u16` `+0x0A` is the position of its
material. A six-digit bank has one material and that word holds other values.

A track's own number, `u16` `+0x04`, equals its position except in five tracks: position 5 of `se000` holds 124, and
positions 13 to 16 of `se353` hold 15, 16, 13 and 14. Two materials of `se000`, positions 5 and 123, belong to no
track. They are the two codec-0 materials.

The game goes by position, not by these numbers: a sound's candidate names a sequence position, the sequence's start
instruction a track position, and the track a material position ([Sound
variations](sound-variations.md#playing-a-sequence)).

What names a sound:

- `charseinfo_rows` counts the rows that name the bank in each block field, as `group0=` and so on, or `voice=` for
  the battle-voice field of a voice bank. The block ids go to banks by the table under "Block banks and the block
  index". All 252 group 0 rows are in the weapon table `w`.
- `footstep_surfaces` lists, for a bank named in group 1, each ground type whose entry in `soundfoottable.bin` is
  this sound: `3:a` is surface 3 in set A, and `3:b` in set B, read when the weather flag `0x02099DBC` is 1¹.
- `animation_types` lists the types of [Animation sounds](animation-sounds.md) whose variants are this sound, for
  a bank named in that type's group. The variant is the sound's number². Types 8, 9 and
  10 list two sounds each, and the second is played when the weather flag is 1³.
- In a `.win.sab` voice bank `animation_types` lists the group 2 types whose variant is below 10, which take the
  sound straight from the actor's loaded voice bank⁴.
- `script_calls` counts the `sebsoundplay` calls with this block and sound, and `native_literals` the native call
  sites with a constant number. Neither counts a number the code computes.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E9F29`, `0x002E9F0A` |
| ² | `0x002E9FB2`, `0x003A1240` |
| ³ | `0x002E9FA7` |
| ⁴ | `0x002E9F73`-`0x002E9F9E` |

</details>

`sebsoundplay` takes the block's selector and the sound¹. A selector of 1 is `se007`, 2 is
`se002`, and any other is `se000`². In the `us` scripts all 6,821 calls give constants, 6,729
for `se000` and 92 for `se007`, and each names a playable sound that has a slot. No `us` script calls
`sebsoundplay_2c1`. The script rows come from the instruction stream, with the listing's argument text and blocks.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035708C`, `0x00357080` |
| ² | `0x00357093`-`0x003570AB` |

</details>

The 228 native rows are the call and jump sites of `0x003A1180`, `0x003A11F0`, `0x003A1100`, `0x003A1070`, `0x00249C60` and
`0x00249CA0`. Of those, 167 load a constant into `ecx` on the one path to the call; all are `se000` and each names a
playable sound that has a slot. The other 61 compute the number, or reach the call by another path, and have `-` in
`sound`. One of the 61 is a jump in code with no unwind record, `0x002D2D9C`.

A six-digit bank has no index and no sound number to choose: `bank_named_by` gives what opens it, one `SeSep` record
or more, and `bank_used` the state from the bank tables.

| column | what it holds |
|---|---|
| sounds: `family`, `bank`, `file_kind`, `language`, `path` | the bank's family, its file stem, `win` or `orb`, `us` or `jp` for a voice bank, and the path |
| sounds: `sound`, `name`, `number`, `playable` | the record's position, its name, `u16` `+0x08`, and byte `+0x04` |
| sounds: `index_state`, `slot_flags` | as above, and the slot's flag byte `+0x04` in the `.seb` |
| sounds: `sequence`, `sequence_number` | the position of the `seq ` record and its `u16` `+0x04` |
| sounds: `track_number`, `trk_06`, `trk_08`, `trk_0a` | the `trk ` record's `u16` at `+0x04`, `+0x06` in hexadecimal, `+0x08` and `+0x0A` |
| sounds: `material`, `channels`, `codec`, `rate` | the material's position and its values: codec 7 is HCA and 4 is the `.orb` codec |
| sounds: `loop_a`, `loop_b` | the loop region, `+0x0C` and `+0x10` of the material, in hexadecimal |
| sounds: `codec_header_size`, `data_size` | `+0x14` and `+0x18` of the material, in bytes |
| sounds: `samples`, `seconds` | the HCA header's frame count times 1,024, dropped samples included, and that over the rate to three decimal places; `-` for codec 4 |
| sounds: `snd_05` to `snd_51` | the `snd ` record's other fields that vary, as stored, the name giving the offset; `snd_0a` is a `u16`, `snd_0c` and `snd_24` `u32` in hexadecimal, the rest bytes |
| sounds: `seq_28`, `seq_2a`, `seq_2c` | the `seq ` record's fields, as stored: two `u16`, and a `u32` in hexadecimal |
| sounds: `bank_named_by`, `bank_used` | the `named_by` or `referenced_by` cell and the `used` cell of the bank's row in [sound-se-bank-files.tsv](sound-se-bank-files.tsv) or [sound-voice-bank-files.tsv](sound-voice-bank-files.tsv) |
| block-users: `bank`, `block_id`, `group` | the `.seb` the id reaches, the stored id, and the field: 0, 1 or 2 |
| block-users: `letter`, `number` | the `charseinfo` table and the row, which is the model of that letter and number |
| selections: `source`, `offset` | `script` with the offset in the code section, or `native` with the call's address |
| selections: `script`, `actor`, `function` | where a script call is, under `plan_master/us` |
| selections: `called`, `arguments` | the verb and its argument text, or the native function called |
| selections: `bank`, `sound` | the block named and the sound number, `-` when the code computes it |
| selections: `conditions` | the enclosing blocks, outermost first. A function runs when a request is filed for it ([script requests](../Scripts-And-Script-Commands/script-requests.md)): by a REQ-family verb in another function, by the engine through `0x003DBB60`, or from the start list (`0x00266C50`). |

</details>

## Loader behaviour

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x007CFF90` accepts a bank only when its first four bytes equal `sabf`, the constant at `0x00D115B4`, and refuses a null pointer. `0x007D07A0` is the same test for `mabf`. | `0x007CFF93`-`0x007CFFA0`<br>`0x01CB6FB8` |
| 2 | `0x007CF6B0` finds a chunk by tag: with version 2 or more it starts the directory after the name, rounded down to 16, plus `dirDelta`, and walks `chunkCount` records of 16 bytes. A tag that is not there gives a null chunk. | `0x007CF6B7`-`0x007CF6D4`<br>`0x007CF6DC`-`0x007CF704`<br>`0x007CF710` |
| 3 | A chunk's offset is added to the file's base. Nothing compares an offset or `chunkCount` with `fileSize`. | `0x007D05A9` |
| 4 | The voice path `0x007EDE90` reads `+0x0A` and, when it is 1, passes zero as the front-back pan. | `0x007EE01D`<br>`0x007EE02B`-`0x007EE031` |
| 5 | `0x00223AD0` checks the index's block number against the one asked for only through a call of the empty `0x0016D6A0`, which does not branch. | `0x00223B53`-`0x00223B5F` |
| 6 | It walks `slotCount` slots, skips an offset of -1, and copies each slot's `u32` and `u8` into a 10-byte node at `+0x00`/`+0x04` and again at `+0x05`/`+0x09`. It reads nothing past the slot's fifth byte. The `SeBlock` string does not occur in the executable, so no code compares the magic. | `0x00223B72` |
| 7 | The driver reads every record through small wrapper classes, named by their run-time types. A chunk wrapper skips the chunk's name padding (`(byte +0x09 + 0x10) & 0xF0` from version 2) and indexes its offset table at `u16` `+0x02`; the record accessors that check the index refuse one at or past the count `u16` `+0x04`: |   |

The readers of the sequence, track and material chunks look for the chunk's tag and do not test that it is there.
Without the chunk they read address 8 and the game crashes¹. A bank therefore needs all the
chunks its sounds use, even when one would be empty.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CFA95`-`0x007CFA97` |

</details>

| Class | Accessor |
|---|---|
| `SoundChunk`, `Sound` | `0x007CFB30`, `0x007CFB00` |
| `SequenceChunk`, `Sequence` | `0x007CFA30`, `0x007CF9E0` |
| `TrackChunk`, `Track` | `0x007CFC70`, `0x007CFC20` |
| `MaterialChunk`, `Material` | `0x007CF8B0`, `0x007CF860`; `0x007CF940` reads a material's offset and `0x007CF960` the offset table's size rounded up to 16 |
| `SoundEffect`, `SoundEffectFlangerParam` | `0x007CF780`, `0x007CF810` |
| `ZeroOne`, `SoundZeroOneParam` | `0x007CFE60`, `0x007CFF40` (from sound version 12, `0x20`-byte records at `u16` `+0x4C`) |

`0x007CF540` and `0x007CF560` build the `AudioBinaryFile` and `SabFile` wrappers, `0x007CF580` drops one, `0x007CF740` gives
the address a version-dependent `u16` of a record points to (`+0x02`, `+0x0E`, `+0x16` or `+0x06` for versions 0, 1, 2
and later), `0x007CF980` a record's zero-one count (2 below version 3, byte `+0x08` after) and `0x007CFD00` a zero-one
curve's value at a point: the input scaled into 0-1 by the curve's range, then a binary search over its 16-byte
points.

In `0x007CFD00`, with the curve header's count `u16 +0x04` (0 gives 0), range `+0x08`..`+0x0C` and points at `u16 +0x02`
past the header, moved on by `(byte +0x01 + 0x10) & 0xF0` when byte `+0x00` is above 3 (`x +0x00`, `y +0x04`, ease
byte `+0x08`): `x = clamp((input - min) / (max - min), 0, 1)` when the header's first byte is non-zero (`max <= min`
returns 0.0, `0x007CFD36`) and the input itself held to 0-1 when that byte is 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CFD21`, `0x007CFD46`-`0x007CFD53` |

</details>

The search finds the last point `k` with `x[k] <= x`, or point 0 when there is none¹, and the value is
`y[k] + 0x007A9E50((x - x[k]) / (x[k + 1] - x[k]), ease[k]) x (y[k + 1] - y[k])`, or `y[k]` at the last point².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CFDCD` |
| ² | `0x007CFD00`-`0x007CFE5B` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 8 | A six-digit or block bank whose file cannot be read stops the game. The load thread leaves the bank's data pointer at 0 when the file gives no length, and the completion stores to address 0: `0x00222F9E` for a six-digit bank, `0x00223E1E` for a block bank. | `0x00212293`-`0x0021229E` |

   With data, each completion takes the bank's sound object from `0x00221D10(bank)` and calls
   `0x007A48C0(sound + 8, data, sound, owner)`, with the bank as the owner for a six-digit bank and 0 for a block bank.
   It then calls `0x00225590(sound, [bank + 0x38])`, `0x002255A0(sound, 1)` and `0x00225580(sound, 4)` for a six-digit bank
   or `0x00225580(sound, 2)` for a block bank¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222F3A`-`0x00222F90`, `0x00223DBA`-`0x00223E10` |

</details>

   On both paths the completion then stores state 2 at `+0x30` and calls `0x00212A70([bank + 0x28])`. When the bank
   holds a listener, at `+0x60` in a six-digit bank and `+0x98` in a block bank, it ends in a jump to the listener's
   method `+0x18` with the bank¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222FA5`-`0x00222FCD`, `0x00223E25`-`0x00223E50` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 9 | The six-digit pool holds 256 banks. When every bank is taken and the sweep frees no bank, the take answers 0 and `0x0021A0BF` stores through it at address `0x60`. | `0x00212860`<br>`0x00219A4F` |
| 10 | A block sound plays only when its slot is in the index, `id & 0x1FF`, the slot is below the bank's sound count and the sound's byte `+0x04` is set; otherwise nothing plays. | `0x002245D3`, `0x0022462A`<br>`0x007A8DB8`-`0x007A8DC6`<br>`0x007A8DE3`<br>`0x00224651` |
| 11 | `0x00223AD0` reads the slot count as a signed word, so a negative count registers no slots. | `0x00223B72`, `0x00223BBA` |
| 12 | Each track number keeps a resume point in two 256-entry tables of the object manager, `+0x3D8` (`f32`) and `+0x7D8` (`u8`). Their bound checks only call the empty `0x0016D6A0`, so a track of 256 or more writes its position over the flag bytes and its flag past the `0x8D8`-byte object. | `0x00221737`, `0x00221112`, `0x00220DB2`<br>`0x00221748`, `0x00221756` |
| 13 | The animation-sound route sends a variant to the voice bank only below 10; a higher variant plays from the block instead. | `0x002E9F79` |

## Modding notes

- A block bank is found by its number: `se<n>/se<n>.win.sab`, where `n` is the index file's block number; a
  six-digit bank by `se<id/1000>/se<id>.win.sab`.
- A longer bank name moves the chunk directory: with `dirDelta` `0x10`, a name of 16 to 31 characters puts it at
  `0x30` instead of `0x20`. `dirDelta` is added on top, so raising it moves the directory further.
- An index with more than 128 slots walks past its offset table; sound slots 128 and up are not reachable by id.
- Block ids 3-191 give a negative index, 192-199 read the array's first eight entries, and 500-699 land on another
  block's file (500 reads `se300`).
- Editing an `.orb.sab` file changes nothing on PC.
- A replacement `.sab` needs the magic `sabf`, version 2, the chunk directory where the name length puts it, and
  the four chunks; their order and `fileSize` are free. A material may use codec 1 (PCM), 2 (MS ADPCM), 3 (Vorbis)
  or 7 (HCA); codec 4, the `.orb` format, is refused ([Sound engine](sound-engine.md)).
- In a block bank, slot *n* of the `.seb` plays sound *n*, which must have byte `+0x04` set. Keep the index's
  block number equal to the file's number: the registry and the `.win.sab` path both use it.
- A six-digit bank plays its sound 0. Every id a loaded map, cutscene or effect record names must have its file,
  or the load stops the game¹.
- A voice bank's sound *n* is variant *n*: three attack lines, three damage lines, two critical lines, two
  knock-out lines, in that order.
- A replacement `.mab` needs the magic `mabf` and three sections; a track number must stay below 256.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222F9E` |

</details>

## Related

- [Escape Mode](../Controls-And-Input/escape.md) - plays block slot `0x52` and `0x2A` through `0x003A1180`.
- [Sound engine configuration](sound-engine-config.md) - the configuration file beside the banks.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 12 calls with 4 other topics</summary>

**Characters and objects** (explained on [actor record](../Characters-And-Objects/actor-record.md), [script name bindings](../Scripts-And-Script-Commands/script-name-bindings.md), [frame update order](../Engine-Core/frame-update-order.md), [zone changes and mapjump](../World-Areas-And-Travel/zone-changes-and-mapjump.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00266D10`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x003B6ED0`](../Movement-And-Pathfinding/heading-speed-to-position-delta.md) (on heading speed to position delta) |
| [`0x002ED910`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) (on character se tables chse) | is called by | [`0x0037B4D0`](../Engine-Core/identifier-spaces.md) (on identifier spaces) |
| [`0x003212E0`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) (on character se tables chse) | calls | [`0x00263E30`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) Actor work: get battle unit raw (on character se tables chse) |
| [`0x0032E620`](../Graphics/effect-file-list.md) (on effect file list) | is called by | [`0x0032FCA0`](../EBP-Script-Files/ebp-script-container.md) Actor resource: begin manager resource set load (on ebp script container)<br>[`0x00330310`](../EBP-Script-Files/ebp-script-container.md) Actor resource: begin primary payload load (on ebp script container) |
| [`0x0036F0F0`](../Characters-And-Objects/actor-model-rebuild.md) (on actor model rebuild) | is called by | [`0x0037B4D0`](../Engine-Core/identifier-spaces.md) (on identifier spaces) |
| [`0x003EAA70`](sound-banks.md) | is called by | [`0x0025D9E0`](../Story-Events-And-Hunts/opening-setup-scripts.md) Actor manager: run field runtime pass (on opening setup scripts) |

**Movement and pathfinding** (explained on [frame update order](../Engine-Core/frame-update-order.md), [facing and steering](../Movement-And-Pathfinding/facing-and-steering.md), [movement bodies and separation](../Movement-And-Pathfinding/movement-bodies-and-separation.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00266D10`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x00263560`](../Engine-Core/time-stop-and-freeze.md) (on time stop and freeze)<br>[`0x002EBE40`](../Movement-And-Pathfinding/facing-and-steering.md) (on facing and steering)<br>[`0x003DAE30`](../Movement-And-Pathfinding/movement-bodies-and-separation.md) (on movement bodies and separation) |

**Saving, loading and settings** (explained on [frame update order](../Engine-Core/frame-update-order.md), [file requests and the read queue](../Game-Files-And-Data-Tables/file-requests-and-the-read-queue.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00266D10`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x002EF2D0`](../Story-Events-And-Hunts/story-flags.md) (on story flags) |
| [`0x0032E620`](../Graphics/effect-file-list.md) (on effect file list) | is called by | [`0x002EF300`](../Saving-Loading-And-Settings/save-file-format.md) (on save file format) |

</details>
