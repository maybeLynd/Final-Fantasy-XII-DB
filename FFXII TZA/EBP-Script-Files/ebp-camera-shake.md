[Home](../../README.md) / [EBP script files](README.md) / EBP camera shake

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| EBP camera shake: the CML1 shake list and the SHK1 curves that make a scripted camera tremble | format | EBP script files | Script sections | Sections 10 and 11 of an .ebp script: the CML1 list whose rows the shake verbs name and the SHK1 bank of shakes and curves it indexes; how both are bound to an actor manager and what the load does to them, how a shake's 32 curve slots drive eight random sine oscillators and what each output moves on screen, the shipped banks in all nine language trees, and the rules an edit must follow. | 0x003316B0, 0x00331610, 0x0037DA90, 0x0037DA70, 0x003DD120, 0x003DD230, 0x003DCFB0, 0x0037D1F0, 0x0037D130, 0x0037DD50, 0x0037D4C0, 0x00382B70, 0x003820C0, 0x003CC5F0, 0x02ADD980, 0x022C6DD0, 0x022C6DF8 |

## What the player sees

When a summon lands, a blade rings off stone or the ground shudders in a cutscene, the camera jolts and trembles for a
set time and then settles. Each tremble that the scene's script starts, as opposed to one an effect makes, is an
authored shake in the scene's section 11, with working names such as `シェイク01`, `振動02` and `手ブレ01`;
section 10 is the list of rows the script's shake verbs pick from.

Of the 299 shakes, 187 have a random part within authored limits, so they do not move the view twice in exactly the
same way; 111 have none and follow the same motion each time, and one does not move the view.

## Where it comes from

Sections 10 and 11 are slots 10 and 11 of the `.ebp` directory
([EBP script container](ebp-script-container.md)). The directory walker `0x003304A0` dispatches
slot 11 first¹ and slot 10 after it²; each handler takes the manager index
from the low four bits of its argument.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003305C4` |
| ² | `0x003305DF` |

</details>

| Section | Handler | Steps | Pending bit |
|---|---|---|---|
| 11, SHK1 | `0x003316B0` | stores the section at `0x022C6DD0[manager]` and in manager record `+0xF8` (`0x0026D3C0`), clears the four shake entries (`0x0037DC30(manager, 0..3)`), runs the loader `0x0037DA90` | `0x400` (`0x00331715`) |
| 10, CML1 | `0x00331610` | stores the section at `0x022C6DF8[manager]` and in record `+0xF0` (`0x0026D3A0`), runs `0x003DD120` on the record | `0x800` (`0x00331662`) |

The teardown `0x0032ED80` runs `0x0037DA70`, which nulls `0x02ADD980 + manager * 0x3D0` for a manager
below 5, then clears both globals and both record fields¹; the free beside each clear is gated on `0x005C5230(5)`, which returns 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032F060`, `0x0032F06A`, `0x0032F0A8`, `0x0032F0B2` |

</details>

## Layouts

All multi-byte fields are little-endian.

Offsets are from the section start unless a record is named.

CML1 (section 10): the layout of section 8:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[4]` | magic | "CML1"; never compared |
| `+0x04` | `u32` | count | rows |
| `+0x08` | `u32[2]` | - | 0; not read |
| `+0x10` | `u8[count][16]` | rows | one 16-byte row per entry, as below; then the names, NUL-terminated, and zero fill to `0x40` |

Row (16 bytes):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | nameOffset | name, from the section start |
| `+0x04` | `i32` | shake | SHK1 record number; -1 when the row names no shake |
| `+0x08` | `u32` | - | zeroed at load |
| `+0x0C` | `u32` | - | low byte zeroed at load |

SHK1 (section 11):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[4]` | magic | "SHK1"; with anything else the loader `0x0037DA90` stores nothing |
| `+0x04` | `u16` | records | 0 = no curve table is built |
| `+0x06` | `u16` | curves |  |
| `+0x08` | `u16` | dataOffset | first curve, from the section start |
| `+0x0A` | `u16` | - | 0; not read |
| `+0x0C` | `u32` | - | 0; not read |
| `+0x10` | `...` |  | record[records], `0x60` bytes |
| `+0x00` | `char[24]` | name | read only by the name lookup, which never runs |
| `+0x18` | `u32` | duration | read as a u16 |
| `+0x1C` | `u32` | - | 0; not read |
| `+0x20` | `u16[32]` | curve | slot k: 0 = no curve, else curve number + 1 |

```
dataOffset: curve[curves], each starting with an i32 length
```

A curve has the ease-curve layout of the camera tables (`+0x00` length `0x18 + 0x24 * keys`,
`+0x04` keys, start time and value, end time and value, then keys of `a`, `b`, `c`, `d` and span
at `+0x10`-`+0x20`); [EBP camera tables](ebp-camera-tables.md) has it in full. `0x003CC5F0` skips
the first 16 bytes of each key.

Both sections are used in place inside the loaded `.ebp`, where the handlers store their addresses. At load
`0x003DD120` zeroes each CML1 row's `+0x08` and the low byte of its `+0x0C` in the section itself. `0x0037DA90` keeps
the SHK1 curve addresses in its own allocation at `0x02ADD988 + manager * 0x3D0`, and a started shake is kept in the
manager record (`0x003DD230` writes `+0x170 + 0x18 × k` to `+0x183 + 0x18 × k` for shake entry `k`, and the
reverse-lookup word `+0x1C + 2 × lookup`, `0x003DD28C`-`0x003DD2EC`).

## Shipped data

<details>
<summary>Show the shipped data</summary>

Every count is per language tree; section 11 is byte-identical in all nine trees.

| Fact | Value |
|---|---|
| files | 113: 109 event scripts and 4 field map scripts; every one also carries sections 8 and 9, and neither section appears without the other |
| shakes | 299; 1 to 13 per file |
| curves, keys | 1,839 curves of 1 to 85 keys, 5,103 keys; 2 to 127 curves per file |
| CML1 rows | 300; one row, `振動03` of `evt_t0083`, is -1 and names no shake; the others are a permutation of the file's records, each row's name equal to its record's |
| `dataOffset` | `0x10 + 0x60 * records` in every file, `0x70` to `0x4F0` |
| names | 4 to 20 bytes, NUL-padded to 24 |
| durations | 10 to 1,000; most often 150 (32 shakes), 120 (27), 30 (24), 300 (17), 180 (15), 60 and 1,000 (14 each) |
| curve slots | in every file the non-zero slots number the curves 1 to `curves` in order, once each; `振動01` of `mic_c0100` has no curve and shakes nothing |
| slot use, k = 0 to 31 | 74, 38, 76, 33, 138, 79, 139, 62, 37, 16, 37, 13, 106, 72, 105, 66, 160, 93, 157, 73, 46, 11, 46, 7, 31, 13, 31, 11, 23, 12, 23, 11 |
| curve checks | every length is `0x18 + 0x24 * keys`, every curve's spans sum to 1.0, each key starts at the previous key's end value (3,264 of 3,264 joints), and the chain ends on the zero padding |

### Every shake and call

The camera tables' catalogue covers these sections too: [`ebp-camera-shakes.tsv`](ebp-camera-shakes.tsv) has one row
per shake, 299, and [`ebp-camera-rows.tsv`](ebp-camera-rows.tsv) has the 300 rows of section 10 with `list` `shake`.
Section 11's curves are in [`ebp-camera-curves.tsv`](ebp-camera-curves.tsv) and
[`ebp-camera-curve-keys.tsv`](ebp-camera-curve-keys.tsv) with `section` 11, and
[`ebp-camera-calls.tsv`](ebp-camera-calls.tsv) has the 328 `camerashakestart_1a3` calls. The columns are on
[EBP camera tables](ebp-camera-tables.md).

</details>

## Loader behaviour

### SHK1 at load

`0x0037DA90(section, manager)`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Returns unless `+0x00` is `SHK1`. | `0x0037DA96` |
| 2 | Stores the section at `0x02ADD980 + manager * 0x3D0`. | `0x0037DAC0` |
| 3 | Returns when `records` is 0. | `0x0037DAC4` |
| 4 | Under arena 5 (`0x0036C1D0(5, 9)` at `0x0037DAD8`, `0x0036C140` at `0x0037DB27`), allocates `curves * 8` bytes for the curve table at `0x02ADD988 + manager * 0x3D0` and walks `curves` steps from `section + dataOffset`, storing each curve's address and adding its signed length. Nothing is compared with the section's length. | `0x0037DAE8`, `0x0037DAED`<br>`0x0037DB10`-`0x0037DB25` |
| 5 | With `curves` at 0 the table is still allocated and the walk is skipped. | `0x0037DB06` |

### CML1 at load

`0x003DD120(record)` sets record `+0x1C` and `+0x1E` to -1 and the four shake entries to idle: word
`+0x178 + 0x18 x k` to 0 and word `+0x17A + 0x18 x k` to -1¹. It takes section 10 from
record `+0xF0`² and stops when that is null³; for a `count` above 0⁴ it then
zeroes each row's `+0x08` and the low byte of `+0x0C`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003DD134`-`0x003DD177` |
| ² | `0x003DD12A` |
| ³ | `0x003DD181` |
| ⁴ | `0x003DD192` |
| ⁵ | `0x003DD1C2`, `0x003DD1C6` |

</details>

Its name lookup `0x0037DB80(manager, name)`, with the manager from record `+0x28`, and the store of its result in
row `+0x04`¹ run only when `0x0032F3D0(1)` returns non-zero², which it never
does (kind 1 ends in `0x005C5230(5)`): the authored `shake` column is used as shipped. `0x0032F3D0` reads only its
first argument, the kind³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003DD1B4`-`0x003DD1BF` |
| ² | `0x003DD1B2` |
| ³ | `0x0032F3D6` |

</details>

### Starting a shake

`camerashakestart_1a2`¹ and `camerashakestart_1a3`² reach `0x003DD230`, which
checks the row number against `count`, takes row `+0x04`³ and binds it to one of the
four shake entries with a rate ([actor managers](../Characters-And-Objects/actor-managers.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003492F0` |
| ² | `0x00349730` |
| ³ | `0x003DD29F` |

</details>

It does nothing for an entry above 3, a null table `[record + 0xF0]` or a negative row¹. The
bind stores the clock argument at `+0x17C`, the row number at `+0x17A`, the row's value at `+0x170`, the lookup at
`+0x174` (0 in place of a negative one, `0x003DD261`-`0x003DD26A`), 1 at `+0x178` and the rate 1.0 at `+0x180`², then runs `0x0037DCF0([record + 0x28], value, entry)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003DD26C`-`0x003DD282` |
| ² | `0x003DD293`-`0x003DD2C7` |
| ³ | `0x003DD2D5` |

</details>

### Each frame

`0x003DCFB0(record)` runs every bound entry of the manager:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | When the record's byte `+0x201` is set, `0x0037DD50(manager, shake, entry)` writes the shake's duration + 1 to the entry's `+0x08`, or state 2 to its `+0xE8` for a shake of -1. `0x0037D1F0` moves that value to `+0x10` and puts the record's clock at `+0x08` before its end test: the clock itself is unchanged. | `0x00267300`, `0x003DD04A`<br>`0x0037DDAC`<br>`0x0037DD76`<br>`0x0037D2C9`, `0x0037D2CE`<br>`0x0037D480` |
| 2 | `0x0037D1F0(manager, shake, clock, entry)` marks a shake of -1 finished at once. Otherwise `0x0037D130` evaluates every curve slot at the clock with `0x003CC5F0` (a slot of 0 gives 0): it reads the clock at entry `+0x08` and writes slot `k`'s value to entry `+0x14 + 4 * k`. | `0x0037D1A6`, `0x0037D1B1` |

   This comes before the entry's clock is set, so the curves are read at the clock of the step before, or at the
   duration + 1 after step 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037D27C`, `0x0037D2C9`-`0x0037D2CE` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 3 | Slot `k` is value `k mod 4` of oscillator `k div 4`: the speed, the speed's random range, the size and the size's random range. Each oscillator's phase grows by `(random × range + speed)` times the frame factor `0x01DFE0BC`, and its output is `sin(phase) × (random × range + size)`.<br>• Each random is a float from the gameplay Mersenne Twister, sixteen per step, the generator that also rolls hits and chests ([which roll uses which generator](../Random-Numbers/which-roll-uses-which-generator.md)). | `0x00379CE0` |
| 4 | The shake runs while `clock − 0.5 ≤ duration` (the margin is 0 when `0x001EDDA0` returns non-zero); then the entry is finished. |   |
| 5 | Unless step 4 finished the entry, the clock at record `+0x17C + 0x18 x k` grows by the entry's rate (record `+0x180 + 0x18 x k`) × `0x02B58190` × the frame factor. When `0x0037DCC0` returns 2, `0x003DCFB0` stores 2 in the record word `+0x178 + 0x18 x k` instead; a word of 2 keeps the clock still on later frames (`0x003DD085`, mask `0xFFFD`). | `0x003DD08B`-`0x003DD0A5`<br>`0x003DD07F` |

The entries are `0xF0` bytes, four to each `0x3D0`-byte manager from `0x02ADD990`¹,
after the manager's section and curve table at `0x02ADD980` and `0x02ADD988`; an entry's state is its dword `+0xE8`
(`0x02ADDA78` for entry 0 of manager 0). `0x003DCFB0` returns at once when the record has no section 10 (record
`+0xF0` null, `0x003DCFCE`), and it runs the steps only for an entry whose record word `+0x178 + 0x18 x k` is
non-zero².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037D212`, `0x0037DD64` |
| ² | `0x003DD048` |

</details>

A finished shake, word 2, therefore still runs `0x0037D1F0` in every step and still uses its sixteen random numbers,
until the word is set to 0. Only a shake of -1 uses none¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037D21F`-`0x0037D22E` |

</details>

`0x003DD320(record, entry)` stops a shake by setting that word to 0 and nothing else; the entry's own values stay¹. `0x0037DC30(manager, entry)` zeroes one entry and also drops the manager's section and frees its curve
table, which all four entries share².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003DD338` |
| ² | `0x0037DC6F`-`0x0037DC9C` |

</details>

Before the steps, `0x003DCFB0` takes the entries k that the record's two camera-shake reverse lookups `+0x1C` and
`+0x1E` name (`0x003DCFD9`, `0x003DCFF0`; a negative one is skipped) and, for each whose record word
`+0x178 + 0x18 x k` is non-zero¹, stores `0x003DA190` of the record's dword
`+0x174 + 0x18 x k`² in dword `+0xEC` of entry k through `0x0037DB40(manager, entry, value)`³. After step 2 it reads the entry's state dword `+0xE8` through
`0x0037DCC0(manager, entry)`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003DCFFC`-`0x003DD010` |
| ² | `0x003DD012` |
| ³ | `0x003DD026`, `0x0037DB5E` |
| ⁴ | `0x003DD075`, `0x0037DCDE` |

</details>

The outputs are a three-part offset from oscillators 0-2, a second from oscillators 3-5 added to
the first, and single values from oscillators 6 and 7. `0x0037D4C0` gathers the outputs of every
shake bound to the current camera frame:

- it walks the 20 entries of the five managers, manager 4's four from `0x02ADE8D0` first and manager 0's last,
  ending at `0x02ADD990`¹, and takes an entry whose `+0xEC` equals
  `0x00358320()` when that is 0 or 1; another value takes none²;
- it adds the third and fourth values (entry `+0xC0`, `+0xC4`) to the roll and field-of-view values from
  `0x002563F0`³;
- it loads the two offsets (`+0xA0`-`+0xA8`, `+0xB0`-`+0xB8`) without adding⁴, so the
  last entry taken in that order sets them alone;
- while `0x02EBF3C0` is set it adds row `0x00358320()` of `0x02EBF380` to both offsets and the roll
 ⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037D54B`, `0x0037D74D`-`0x0037D756` |
| ² | `0x0037D548`-`0x0037D567` |
| ³ | `0x0037D4EC`, `0x0037D569`-`0x0037D56E` |
| ⁴ | `0x0037D573`-`0x0037D58B` |
| ⁵ | `0x0037D75C`-`0x0037D7B7` |

</details>

It hands them through `0x00382B70` to `0x003820C0`, which:

- adds the first offset to the camera's position and the second to the point it looks at, both
  turned into the camera's frame by the matrix `0x02AED5C0`;
- adds the third value to the view angle `+0xC4` that `0x003CBD60` turns the view about its
  forward axis by;
- adds the fourth to the field-of-view angle¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02AED568` |

</details>

So slots 0-11 shake the camera's position, 12-23 add a further shake to its aim, 24-27 roll it and
28-31 zoom it.

## Modding notes

- The `shake` column of section 10 decides which shake plays; renaming a shake changes nothing.
- Keep `records` above 0; with 0 the section is stored but no curve table is built.
- `dataOffset` is 16 bits, so the records may not push the curves past 64 KiB: at most 682 records.
- Nothing compares a slot's curve number with `curves`¹; keep slots within the file's curves.
- `duration` is read as 16 bits; values above 65,535 lose their high half.
- Leave a random-range slot at 0 for a regular motion; the shipped shakes fill the speed and size
  slots about twice as often as the ranges.
- Curve lengths are signed and unchecked; a wrong one misplaces every later curve.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037D130` |

</details>

## Related

- [EBP script container](ebp-script-container.md): the directory and the walker that dispatches these sections.
- [EBP camera tables](ebp-camera-tables.md): the camera shots a shake moves, and the curve layout.
- [Actor managers](../Characters-And-Objects/actor-managers.md): the record fields and the shake entry binds.
- [Verb table](../Scripts-And-Script-Commands/verb-table.md): the shake verbs.
