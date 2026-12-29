[Home](../../README.md) / [Characters and objects](README.md) / Party member status record

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Party member status record: the snapshot the menus and HUD read a party member through, field by field | system | Characters and objects | Battle units | The 192-byte record that the status screen, the party menu, the licence board, the save screen and the HUD read a party member from: who builds it, from which fields of the party stats record, its battle unit and its party row, every field it carries with its source, the flag word that says whether the member is KO'd, engaged, idle, selected or out of range, the experience curve behind the points to the next level, and which screen reads which field. | 0x00329220, 0x0031FE70, 0x00320040, 0x0031FEC0, 0x0031FF70, 0x0031B9F0, 0x0031FDA0, 0x003879C0, 0x0030C2C0, 0x003135E0, 0x00313800, 0x00303EE0, 0x00327200, 0x0030A310, 0x002F8F20, 0x00387090, 0x003A1960, 0x00324020, 0x00263C20, 0x00313F60 |

## What the player sees

The status screen, the party menu and the HUD name strip show a member's name, level, HP and its cap, MP and its bars,
experience and the points to the next level, LP, the equipment, the status icons, the counts of Petrify and Doom, and
whether the member is the leader, KO'd, engaged, out of range or in the middle of an action. For these values none of
those screens reads the party's stats directly: each asks for a fresh 192-byte snapshot of the member and reads that.

The snapshot is built each time from the member's stats record, which gives HP, MP, statuses, level, experience, LP
and equipment. While the member fights in a battle unit, that unit adds whether it is acting or idle and whether it
stands too far from the member in focus.

## How it works

### The builder and its callers

`0x00329220(stats, memberSlot, out, full)` fills the `0xC0`-byte record at `out` from the party stats
record `stats`, the battle unit that owns it and the party row, and returns `out`. `full` adds the
level, experience, LP, licence count and equipment. Four wrappers resolve the member first:

| Wrapper | Member argument | `full` | How the stats record is found |
|---|---|---|---|
| `0x0031FE70(table, index, out)` | an index 0-8 into one of the five slot maps (`0x0031B9F0`: map 0 is the nine words at block `+0x5A48`, 1 `+0x5A5A`, 2 `+0x5A6C`, 3 `+0x5A7E`, 4 `+0x5A90`; `0x00322C50(0x17, index)` admits the index) | 0 | the chosen word's low byte is the slot (`0x0031BA3D`); a slot above `0x27` (`0x0031FE88`), a rejected index or a table other than 0-4 (both give `0xFF`, `0x0031BA11`, `0x0031BA34`) gives a null record and the builder fills only the header; the index goes to the builder as `memberSlot` (`0x0031FEAE`) |
| `0x00320040(table, index, out)` | the same | 1 | the same; the record is `[0x02EBF190] + 8 + slot * 0x1C8` |
| `0x0031FEC0` | an actor, the second argument (`0x0031FED9`) | 1 | the actor's unit (`0x00263E30`), its stats `+0x698`; the member slot is the position of stats byte `+4` among the four party slot words at block `+0x5A5A` (each word's low byte, `0x0031FF10`), or -1; the slot is -1 also when the actor, its unit or its stats record is null or byte `+4` is `0xFF` (`0x0031FEDC`-`0x0031FF24`), and a null actor or unit gives a null record (`0x0031FF27`-`0x0031FF39`) |
| `0x0031FF70` | a packed actor handle, the second argument (`0x0031FF90`) | 1 | the same through `0x003588B0`, gated on `0x02089340` bit `0x10`: with that bit clear, or a handle that does not resolve, the slot is -1 and the record null (`0x0031FF89`-`0x0031FF9E`, `0x0031FFE7`-`0x0031FFFA`) |

`memberSlot` is therefore the position in the chosen table for the first two wrappers and the
position in the four-word party table for the other two, while flag bits `0x400` and `0x800` compare it with
positions in the nine-word table at `+0x5A48`.

The callers of the wrappers:

- `0x0031FE70` from `0x00273880`;
- `0x00320040` from the input arbiter `0x00253C70` and `0x00254560` (counting members whose type `+0x60`
  is not negative and flag bit `0x2` is clear), `0x00272E70`, `0x00283270` (table 3; keeps nine copies at
  `[0x0209AC30] + 0x408 + i * 0xC0`) and `0x0035BC50`;
- `0x0031FEC0` from `0x002BFD20` (copies it into its widget at `+0xC0`);
- `0x0031FF70` from `0x00272E10`, `0x00273270` and `0x003C3340`.

`0x00272E70(out, type)` fills `out` through `0x00320040(3, i, out)` for `i` from 8 down to 0 and answers 1 at the
first index whose record's type `+0x60`, read as a signed word, equals `type`, leaving that record in `out`;
it answers 0 when none does¹. It tests the pointer `0x00320040` answers for null², but that pointer is `out` on every path, so a record with only its header filled, type -1, is
compared as well.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00272E84`-`0x00272EC8` |
| ² | `0x00272E9F` |

</details>

`0x00273880(id)` answers 1 when one of the four party slots holds the handle `id` at `+0x04` of its status record, and 0
otherwise. For slot i it takes `0x0035BB20(i)`, or when that is null the record `0x0031FE70(0, i, out)` fills on its stack¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002738A3`-`0x002738D7` |

</details>

### In execution order

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The record is zeroed (`0x00861EC0(out, 0, 0xC0)`), `+0x88`, `+0x00` and `+0x10` are stored as 0 again and `+0x60` is set to `0xFFFF`; a null stats record returns here. Flag bit `0x8` stays 0 unless a focus unit exists. | `0x0032923A`-`0x00329268` |
| 2 | The owning unit is found by scanning the unit pool for the unit whose `+0x698` is this record: the count is `0x00236850()`, read again on every pass and compared signed, so a count of 0 or less gives no unit; a null answer of `0x00236820(i)` is passed over. Then the focus unit is looked up (below). | `0x0032927B`-`0x003292A7` |
| 3 | The flag bits written before the unit-side block are computed: `0x400`, `0x800`, `0x10`, `0x4000`, `0x10000` and `0x20000` (the table under The flag word); `0x10`, `0x4000` and `0x20000` read the unit found in step 2. |   |
| 4 | The stats fields are copied: HP and MP, charges and bars, the two status words, type and kind, the merged status layers, the five affinity bytes and the 32 countdown bytes taken from the `u32[32]` status durations at `+0xBC`. |   |
| 5 | For a kind-0 record (a party member) the name is resolved from the party row and the three row bytes are copied; flag bits `0x2` and `0x4` classify the type. |   |
| 6 | Flag bit `0x80` is copied from stats `+0x00` bit `0x4`; with `full`, level, experience, points to the next level, LP, licence count and the six equipment words follow. |   |
| 7 | `+0x04` becomes the actor handle `0x003589B0(member)` gives for the roster's member `0x00263750(memberSlot)`, or 0 when `0x00263750` answers null. | `0x00329746`-`0x00329760` |
| 8 | When a unit owns the record, the unit-side fields and flag bits `0x1`, `0x40`, `0x100`, `0x200`, `0x1000`, `0x2000`, `0x8000` and `0x8` are written, the name pointer is replaced by the empty string and `+0x04` by the unit's own handle; with no unit the builder goes straight to its end. It returns `out`. | `0x00329763`-`0x00329766`<br>`0x0032999D` |

The focus unit of step 2 is the current party focus: `0x003590D0()` is called first; then, when `0x02089340`
bit `0x10` is set, `0x003588B0(its answer)` and `0x00263E30(that actor)` give the unit, which counts only
with its flag bit `0x8` set. A null answer of either lookup gives no focus unit¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003292AF`-`0x003292DE` |

</details>

### The flag word

| Bit value | Set when |
|---|---|
| `0x1` | the member counts as KO'd: no stats record, or status bits `0x1`, `0x2` or `0x80000000` (KO, Stone, bit `0x80000000`) in `+0x3C` or `+0x64` while the current area's town flag (`0x00313F60()`, area word bit `0x8000`) is clear (`0x00329788`-`0x003297A8`) |
| `0x2` | the record is of kind 0 and its type `+0x60` is 7 to 25 (`0x00329660`-`0x00329677`) |
| `0x4` | the record is of kind 0 and its type is 27 to 39 (`0x0032967A`-`0x00329691`) |
| `0x8` | the squared XZ distance between the unit's and the focus unit's positions, `0x003A1960(unit + 0xE0, focus + 0xE0)`, is above `400.0` (`0x00915A08`): the member is out of range (`0x00329876`-`0x003298A3`) |
| `0x10` | `0x0031FDA0(unit)`: 1 when the unit is null, its flag bit `0x10` is clear or bit `0x80000000000` is set (`0x0031FDA3`-`0x0031FDBA`); for a kind-0 stats record (`+0x698`), 1 when the type is `0x1A` and 0 otherwise (`0x0031FDC8`-`0x0031FDE3`); else 1 when the spawn record `[unit + 0x6A0]` has flag bit `0x8` or `0x40` (`0x0031FDE4`-`0x0031FDF5`), otherwise status bit `0x1000000` of the stats words `+0x64` or `+0x3C` (`0x0031FDF7`-`0x0031FE00`), which for a unit with no stats record reads address `0x64` |
| `0x40` | unit flag bit `0x2` (`0x003297AB`-`0x003297B5`) |
| `0x80` | stats `+0x00` bit `0x4` (`0x00329694`-`0x003296A1`) |
| `0x100` | unit flag bit `0x1000000`, or an action id at most `0x21E` with phase `+0x6B4` at least 9 (`0x003297B8`-`0x003297E0`) |
| `0x200` | unit flag bit `0x800000` (`0x003297E6`-`0x003297F7`) |
| `0x400` | block `+0x5B04` bit `0x1` is set (`0x003135E0()`) and `0x00320890(block +0x5AD5)` equals `memberSlot` (`0x00313800()`) (`0x003292E1`-`0x003292FC`) |
| `0x800` | block `+0x5B04` bit `0x2` is set (`0x00303EE0()`) and the position of block byte `+0x5AA4` in the nine bytes at `+0x5A48` (stride 2, `0x00327200`) equals `memberSlot` (`0x00329302`-`0x0032931D`) |
| `0x1000` | action id `+0x714` at most `0x21E` and phase `+0x6B4` at least 9 (`0x003297FD`-`0x00329822`) |
| `0x2000` | action id `+0x714` at most `0x21E` and phase `+0x6B4` at least 3 (`0x00329828`-`0x0032984A`) |
| `0x4000` | the unit has flag bit `0x10`, its stats record is null or of a kind other than 0, and the spawn record has flag bit `0x40` or the status words carry bit `0x1000000` (`0x00329337`-`0x0032937B`) |
| `0x8000` | idle: no action context `+0x708`, action id `0xFFFF`, or phase `+0x6B4` 0 (`0x00329850`-`0x00329870`) |
| `0x10000` | `0x003879C0(stats)`: for a kind-1 owner, bit `0x80` of byte `+0x12` of the class row `[unit + 0xE68]` (`0x00387A21`-`0x00387A2C`); 0 for a null stats record, with no owning unit (`0x0031B860`, kept at `[0x02EBF188]`), when the owner's stats record `+0x698` is null or not of kind 1, or with a null class row (`0x003879C9`-`0x003879F9`, `0x00387A44`) |
| `0x20000` | `0x0030C2C0(unit)`: unit flag bit `0x10000000000000` (dword `+4` bit `0x100000`), after `0x002FEAD0` when `0x003278C0()` is 0 (bit `0x1` of the dword at `0x022C25A0` clear, `0x0030C2D6`-`0x0030C2E2`); 0 for a null unit (`0x0030C2CE`) |

Block offsets are offsets into the party block `[0x02EBF190]`
([its field map](../Party/party-data.md)); `+0x5AA4` is
the party leader byte and `+0x5AD5` the special-presentation actor there.

For bit `0x800` the builder takes the
position from `0x00304650()`, called only when `0x00303EE0()` answered non-zero¹. It stores
what `0x0031FDA0(unit)` answers in bit `0x10`², what `0x003879C0(stats)` answers in bit
`0x10000`³ and what `0x0030C2C0(unit)` answers in bit `0x20000`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00329302`-`0x0032931D` |
| ² | `0x00329323`-`0x00329334` |
| ³ | `0x0032937B`-`0x0032938F` |
| ⁴ | `0x00329395`-`0x003293A9` |

</details>

`0x0031FDA0` reads the spawn record pointer `[unit + 0x6A0]` with no null test¹, and a
unit with no stats record goes the same way as one of a kind other than 0². The
builder's own test for bit `0x4000` reads that pointer with no null test too³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031FDE4`-`0x0031FDEB` |
| ² | `0x0031FDBC`-`0x0031FDC6` |
| ³ | `0x00329355`-`0x0032935C` |

</details>

`0x003879C0` looks the owner up twice with `0x0031B860(stats)` and stores each answer at `[0x02EBF188]`¹. When the second answer is null, or its stats record `+0x698`
is null or not of kind 1, it reads the byte at address `0x12`². The second lookup
repeats the first with nothing written between them but `[0x02EBF188]`, so that happens only if the unit pool
changes between the two.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003879CE`-`0x003879D3`, `0x003879FB`-`0x00387A03` |
| ² | `0x00387A0A`-`0x00387A37` |

</details>

The rows of bits `0x1`, `0x4000` and `0x10000` give a null stats record as one of their cases because the code
tests for it¹. From this builder none of the three tests can be met: a
null stats record has already returned at `0x00329268`, and the unit of step 2 is the one whose `+0x698` is
that record.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00329788`, `0x00329348`, `0x003879E6` |

</details>

### HP, MP and the countdowns

- `+0x20` is HP (`+0x48`). `+0x24` is the effective maximum: `max(HP, 1)` while status bit `0x10000` is set
  in either status word, else `+0x24`. `+0x28` is the cap (all three `0x003293AF`-`0x00329400`): the same under
  status bit `0x10000`, else
  `+0x24` doubled when status bit `0x10000000` is set.
- `+0x2C` is MP (`i16 +0x4C`), `+0x30` the capacity (`i16 +0x28`), `+0x34` the capacity when bit `0x80` of
  both layer bytes `+0x6C` and `+0x7C` is clear and 0 otherwise, `+0x38` the `i16` at `+0x06`
 ¹.
- `+0x86` and `+0x87` are stats bytes `+0x4E` and `+0x37`; `+0x44` is the two status words `+0x64` and `+0x3C`
  or-ed and `+0x48` the word `+0x3C` alone; `+0x60` and `+0x62` are the type and kind bytes `+0x04` and
  `+0x05`; the sixteen bytes from `+0x4C` are stats `+0x68` to `+0x77` or-ed with `+0x78` to `+0x87`;
  `+0x89` to `+0x8D` are stats bytes `+0x40` to `+0x44`².
- `+0x66 + s` for `s` from 0 to 31 is the low byte of the duration dword `+0xBC + 4 * s` minus 1
  when status `s` is present and `s` is 2 or 6, and `0xFE` otherwise³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00329403`-`0x00329438` |
| ² | `0x00329441`-`0x003294ED` |
| ³ | `0x00329500`-`0x00329539` |

</details>

### The name and the party row

For a kind-0 record the party row is `[0x02EBF130]`'s section `+0x0C` at stride `+8` times the type;
its word `+0x30` is split into a bank index (high 5 bits) and an entry (low 11 bits) through the text
banks at `[0x02EBF170]`, and `0x002B58B0(block, 0)` gives the pointer stored at `+0x10`. `0x0030A310(row, i)`
returns row byte `+4 + i` for `i` below 3, which fill the words `+0xB4`, `+0xB6` and `+0xB8`. When a
unit owns the record the name pointer is replaced by the empty string at `0x01CEB638`.

Every reference on that way is an offset that `0x0020E600(offset)` turns into an address by adding a base: the
section (dword `+0x0C` of `[0x02EBF130]`, five calls), the bank (dword `+4 + 4 x bank index` of `[0x02EBF170]`)
and the text block (dword `+4 + 4 x entry` of the bank), whose pointer is used with no null test¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00329545`-`0x003295DA`, `0x003295F2`-`0x00329615` |

</details>

With the party table `[0x02EBF130]`, its section or the text banks `[0x02EBF170]` null, the name stored at
`+0x10` is `0x002B58B0(0, 0)`¹. With the table or its section null, or a row address of 0,
`0x0030A310(row, i)` is not called and the words `+0xB4`, `+0xB6` and `+0xB8` keep the 0 of the record's clear². A record of a kind other than 0 skips the whole block, which also leaves flag
bits `0x2` and `0x4` at 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00329545`-`0x003295EE` |
| ² | `0x003295F2`-`0x0032965C` |
| ³ | `0x0032953B`-`0x0032953F` |

</details>

### Experience, LP and equipment

With `full` set: `+0xBA` is the level (`+0x1C2`), `+0x90` the experience (`+0x18C`), `+0xB0` the LP
(`+0x190`), `+0xBB` the number of licence bits set among the bits under mask `0x3FFFF` of the licence bytes at `+0x194`
(`0x00324020(stats)`), and `+0x98`-`+0xAC` the six words `+0x50`-`+0x5A` each shifted left by 16¹. `+0x94` is the points to the next level, from `0x002F8F20(level)`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003296A3`-`0x00329740` |

</details>

```python
curve(level) = sum for k = 2 .. level + 1 of trunc(float(k * k * k) * 0.4 + float(12 * k * k))   (0x002F8F20; 0 for level 0, -1 for level 99 and above)
+0x94 = curve(level) - experience
```

At level 99 the difference is negative, -1 less the experience. The experience panel `0x002C1000` turns only -1 itself
into 0 and caps the rest as unsigned at 999,999, so it passes 999,999 on¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C10E5`-`0x002C1105` |

</details>

### The unit-side fields

While a unit owns the record:

- the name pointer `+0x10` becomes the empty string `0x01CEB638`; `+0x88` is the spawn record's `+0x12`
  (`[unit + 0x6A0]`), or 0 for a unit whose spawn record pointer is null; `+0x04` is the unit's handle
  (`+0x08`), `+0x18` and `+0x1C` the unit's `+0x64` and `+0x68`¹;
- `+0x64` is the word `+0x52` of the class row `[unit + 0xE68]` for a kind-1 record whose actor class
  nibble (`0x00263C20(the unit's actor +0x10)`, byte `+0x0E` of the actor) is not 3, else `0xFFFF`
 ²;
- while the unit is acting (context `+0x708` set, id at most `0x21E`, phase not 0): `+0x3C` and
  `+0x40` are the unit's `+0x768` and `+0x76C`, `+0x08` the focus `+0x710`, and `+0x5C` the action
  id, or `0x00387090(stats)` once the phase is 9 or more; otherwise they are 0, 0, 0 and `0xFFFF`
 ³;
- `0x00387090(stats)` returns the owning unit's action id `+0x714`, except that for action `0x9F` it returns word
  `+0x10` of the unit's 64-byte record⁴: `0x0208D480 + type * 0x40` for a kind-0 stats record,
  else `0x0208DE80 + unit[+0xEA9] * 0x40`, a record of 0 without a unit (`0x003870A3`-`0x003870E7`;
  [Status timers](../Status-Effects-And-KO/status-timers.md));
- `0x00387090` keeps the unit at `[0x02EBF188]` for a record of a kind other than 0⁵ and reads address
  `0x714` when no unit owns the record⁶;
- `+0x5E` is the unit's `+0xBA0` while unit flag bit `0x4000` is set, else `0xFFFF`⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003298A6`-`0x003298DB` |
| ² | `0x003298DE`-`0x0032990D` |
| ³ | `0x00329911`-`0x00329976` |
| ⁴ | `0x00387100`-`0x0038710E` |
| ⁵ | `0x003870C4` |
| ⁶ | `0x00387118` |
| ⁷ | `0x0032997A`-`0x0032998A` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

Struct PartyMemberStatusRecord size=`0xC0`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | flags | the flag word above |
| `+0x04` | `u32` | actorHandle | the roster member's handle, or the owning unit's `+0x08` |
| `+0x08` | `u32` | focusHandle | the unit's `+0x710` while acting |
| `+0x10` | `u8*` | name | the party row's name text; the empty string when a unit owns the record |
| `+0x18` | `u32` | unitField64 | unit `+0x64` |
| `+0x1C` | `u32` | unitField68 | unit `+0x68` |
| `+0x20` | `i32` | hp | stats `+0x48` |
| `+0x24` | `i32` | hpMaxEffective | stats `+0x24`, or max(hp, 1) under status bit `0x10000` |
| `+0x28` | `i32` | hpCap | hpMaxEffective doubled under status bit `0x10000000` |
| `+0x2C` | `i32` | mp | stats `+0x4C` |
| `+0x30` | `i32` | mpCapacity | stats `+0x28` |
| `+0x34` | `i32` | mpCapacityShown | mpCapacity, or 0 when layer bytes `+0x6C` or `+0x7C` carry bit `0x80` |
| `+0x38` | `i32` | secondary | stats `+0x06` |
| `+0x3C` | `u32` | actionField768 | unit `+0x768` while acting |
| `+0x40` | `u32` | actionField76C | unit `+0x76C` while acting |
| `+0x44` | `u32` | statusPresence | stats `+0x64` \| `+0x3C` |
| `+0x48` | `u32` | statusWord | stats `+0x3C` |
| `+0x4C` | `u8[16]` | mergedLayers | stats `+0x68` OR `+0x78`, byte-wise |
| `+0x5C` | `u16` | actionId | the unit's `+0x714`, or `0x00387090`(stats) from phase 9 |
| `+0x5E` | `u16` | issuedCommand | unit `+0xBA0` while unit flag bit `0x4000` |
| `+0x60` | `u16` | type | stats `+0x04` |
| `+0x62` | `u16` | kind | stats `+0x05` |
| `+0x64` | `u16` | classRowWord52 | [unit + `0xE68`] `+0x52` for a kind-1 record |
| `+0x66` | `u8[32]` | countdown | low byte of duration dword `+0xBC` + 4s, minus 1, for present statuses 2 and 6, else `0xFE` |
| `+0x86` | `u8` | charges | stats `+0x4E` |
| `+0x87` | `u8` | bars | stats `+0x37` |
| `+0x88` | `u8` | spawnCounter | spawn record `+0x12` |
| `+0x89` | `u8[5]` | affinity | stats `+0x40` .. `+0x44` |
| `+0x90` | `i32` | experience | stats `+0x18C` (full) |
| `+0x94` | `i32` | toNextLevel | curve(level) - experience (full) |
| `+0x98` | `u32[6]` | equipment | stats `+0x50` .. `+0x5A`, each << 16 (full) |
| `+0xB0` | `i32` | lp | stats `+0x190` (full) |
| `+0xB4` | `u16[3]` | partyRowBytes | party row +4 .. +6 |
| `+0xBA` | `u8` | level | stats `+0x1C2` (full) |
| `+0xBB` | `u8` | licenceCount | set bits among licence bits under mask `0x3FFFF` (full) |

The sixth equipment word at `+0xAC` is the stats record's `+0x5A`, not a sixth slot: see the
[equipment slots page](../Items-Equipment-Shops-And-Licenses/equipment.md).

</details>

## Operations

Which screen reads which field of its copy:

| Reader | Fields |
|---|---|
| the input arbiter `0x00253C70`, `0x00254560` | type `+0x60` and flag bit `0x2`, counting members |
| `0x00272E10`, `0x00273880` | the actor handle `+0x04` |
| `0x00272E70` | the type `+0x60` |
| `0x00283270` | the type `+0x60` (compared with 6) and flag bit `0x2` |
| `0x00273270` | `+0xAC` shifted right by 16, the stashed slot-0 item id, compared by `0x0027C3D0` with the selected entry |
| `0x0035BC50` | type, handle and flag bits `0x2`, `0x4` and `0x40`, written back into its own table |
| `0x002BFD20` | layer byte `+0x51` bit `0x2`, `+0x44`, affinity `+0x89`, level `+0xBA` and flag bit `0x10000` through its widget, which it also hands to `0x002C0400` |

## Modding notes

- The status screen, the party menu and the HUD name strip show the values of this record, so a displayed value
  changed without changing its source field is undone on the next build. The equipment lists and the licence board
  also read the stats record itself, among others its licence board bytes `+0x1C3`-`+0x1C5`¹.
- "Out of range" on the HUD is a circle of 20 units (`400.0` squared) around the focused character.
- The countdown bytes show only statuses 2 and 6; every other status displays as `0xFE`.
- A KO'd member is not reported as KO'd in a town: the town flag of the current area masks the
  terminal statuses in flag bit `0x1`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029379D`, `0x0055E674` |

</details>

## Related

- [The battle stats record field map](../Damage-And-Battle-Formulas/unit-stats-fields.md): the source record.
- [The battle unit field map](battle-unit-fields.md): the unit fields read.
- [The party block field map](../Party/party-data.md): the slot words and the leader byte.
- [Area flags and navimapdata](../World-Areas-And-Travel/area-flags-navimapdata.md): the town flag.
- [EXP, LP and level ups](../Rewards-EXP-Gil-And-Loot/exp-lp-and-level-ups.md): the experience curve.
