[Home](../../README.md) / [Menus and HUD](README.md) / Battle menu

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Battle menu: the command lists, the party HP and MP list, the help line, the boss and overhead gauges, and how a chosen command is issued | system | Menus and HUD | Battle HUD | How the battle screen's menu is built and driven: the manager, panel, list widget and pages, the top command list and its sub-lists with their shipped names and help, the input, how a row becomes the next list, a menu target list or an issued action, the Dismiss confirmation, the refusal texts on the help line, the party list's HP and MP, the boss gauge and the overhead HP gauges, and the layout keys each part reads. | 0x00279E20, 0x00276D30, 0x002778C0, 0x0027E050, 0x0027C3D0, 0x00311B20, 0x0029BE50, 0x002C8310 |

## What the player sees

- The battle menu lists Attack, Magicks & Technicks, Mist (or Dismiss while an Esper is out), Gambits and Items.
- Choosing a list opens the next one, such as the five magick schools, and choosing an action asks for a target.
- Greyed commands explain themselves on the help line, for example "Silenced: Cannot use magicks."
- The party list shows each member's name, HP and MP; a boss shows a gauge at the top, and units carry HP gauges
  above their heads.

Each command's name and help line come from the battle command table, which points at the battle word banks for the
name and at `help_menu.bin` for the help line. Choosing a row opens the next list, opens a target list, or hands the
action and its target to the battle's action phases.

## How it works

### The widgets

| Object | Size | Procedure | Built by |
|---|---|---|---|
| manager | `0x61F0` | `0x00279E20` | `0x00276650` (`0x002766D1`), from `0x00290CF0` into `[0x0209BE80] + 0xAB30` |
| panel, two slots | `0x3010` | `0x00276D30` | manager message 2 (`0x0027A402`) |
| list widget | `0x2DC0` | `0x002778C0` | panel message 1 (`0x00276DD3`) |
| list page, two | `0x1620` | `0x0027AD70` | list widget message 1 (`0x002779DB`, `0x00277A08`) |
| target category tabs | `0xD0` | `0x0027C870` | manager message 2 (`0x0027A12F`) |
| Dismiss confirmation | `0x4A0` | `0x0027AA70` | manager message 2 (`0x0027A369`) |

The menu is requested through router ids 1 and 4 ([Menus](menus.md)): `0x0035D660` calls `0x0028FD50`, and the HUD frame
`0x0028E290` builds the manager through `0x00290CF0`¹. The manager starts with list kind 1, the top commands,
and keeps a stack of the lists opened in the cursor block at `[0x0209BE80] + 0xAA60`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028E480` |
| ² | `0x00290D88` |

</details>

`0x0035D660(id)` answers 0 without the call when bit `0x400` of `0x002E0FA0()` is set, when `0x003669D0()` is not 0, or, for
id 1, when bit `0x1` of `0x022C8060` is clear and the dword `0x022C806C` is 0¹. Otherwise it calls
`0x0028FD50(id)` and answers 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035D668`-`0x0035D697` |
| ² | `0x0035D699`-`0x0035D6A0` |

</details>

Each widget dispatches through its own tables: the manager answers 21 messages¹, the panel 10² and the list widget 14³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027AA38`, `0x0027A9E0` |
| ² | `0x00277880`, `0x00277854` |
| ³ | `0x00279D98`, `0x00279D60` |

</details>

`0x00290CF0` builds the manager only when the request bit `0x10` of `[0x0209BE80] + 0x10F68` is set, bit `0x2000` is
clear, `0x02092730` is 0 and the slot `+0xAB30` holds no manager¹, and, unless bit `0x400` is also set,
router id 1 is not refused (`0x00254500`, `0x00254550(set, 1)`, a bit test)²; the HUD itself
is on [HUD](hud.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00273A20` |
| ² | `0x00290CFF`-`0x00290D7F` |

</details>

A refused id 1 or a non-zero `0x02092730` clears bit `0x10`¹. With Cursor Position set to
Default (`0x002DDD40` answers 0) it then clears the `0x68` bytes of the cursor block², before the slot
test, so also when a manager is already there³; in that case it returns with bit `0x10`
still set⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00290D24`, `0x00290D48` |
| ² | `0x00276640` |
| ³ | `0x00290D5C`-`0x00290D6C` |
| ⁴ | `0x00290D7F` |

</details>

With no manager there it calls the builder `0x00276650`¹, which builds nothing while `0x00253BA0`
answers 0 ([Force fight mode](../Engine-Core/force-fight-mode.md), `0x0027668C`-`0x00276693`), and then
clears bits `0x10` and `0x400` and the word `+0x10FA0`². The call is
`0x00276650(slot, cursor block, word +0x10F60 | ((request & 0x4) << 5), (request >> 10) & 1, word +0x10FA0)`, the
request being the dword `+0x10F68`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00290DC0` |
| ² | `0x00290DC7`-`0x00290DD1` |
| ³ | `0x00290D81`-`0x00290DC0` |

</details>

The list widget keeps a chain of callback records `{fn*, argument, previous, next}`: `0x00274BA0` appends one¹, and `0x00274BD0(head, first, n)` runs up to `n` of them and unlinks each that answers 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002779C8` |
| ² | `0x00278390`, `0x00278592`, `0x00278A7A`, `0x00278A91` |

</details>

### Lists

`0x0027E050` turns a menu kind into a list code for the list builder `0x0031EB20` and installs the row painter, and
`0x0027D480` writes the title:

| Kind | List | Title |
|---:|---|---|
| `1` | top commands, list 6 | no title |
| `2` | Magicks & Technicks, list 8 | "Magicks & Technicks" |
| `3` | Mist, list 9 | "Mist" |
| `4` | items, list `0xB` | "Items" |
| `5` | Foecraft actions (action kind 7), list `0xB` (`0x0027E217`-`0x0027E23A`); the list is always empty, since every kind 7 row of the shipped action table has an id from `0x116` to `0x216` and the builder stops after id `0x115` (`0x0031EF63`) | "Foecraft" |
| `6`, `7` | Summon and Quickening actions, list `0xB` | "Summon", "Quickening" |
| `8` | the actions of kind `0xD`, list `0xB` (`0x0027E29E`-`0x0027E2C1`): in the shipped action table the three Reserve rows `0x9B`-`0x9D`, whose `0x9B` row opens kind 9 | "Gambits", the name of battle command `0xD` |
| `9` | list `0x18`, the list action `0x9B` opens (`0x0027E2CA`-`0x0027E2E9`; see the list table below) | "Gambits" |
| `10`-`14` | the magicks of one school, list `0xB` | "White Magicks" to "Arcane Magicks" |
| `15` | technicks, list `0xB` | "Technicks" |
| `16`-`19` | a menu target list ([Target selection](../Battle-Actions/target-selection.md)), codes `0x10`, `0xD`, `0xF`, `0x1C` (`0x01E0C398`) | the action's name |
| `20` | the actions of kind `0x14`, list `0xB` (`0x0027E1E8`-`0x0027E20B`); the list is always empty, since no row of the shipped action table has kind `0x14` | "NOT USED order", the shipped name of battle command `0x14` ([Category names](../Battle-Actions/category-names.md)) |

`0x0027D480(part, kind, id, flag)` picks the title's row through the jump table `0x0027D570` for kinds 2
to 20. In class `0x15` kinds 2 to 7 take rows `0x12`, `0x13`, 3, 7, 5 and 6, kinds 8 and 9 row `0xD`,
kind 15 row 2 and kind 20 row `0x14`. Kinds 10 to 14 take row `kind - 10` of class `0x18`, and kinds 16
to 19 take the row the low word of `id` names in class `0x14`¹. Any other kind
gets the empty string at `0x01CEB638`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027D48A`-`0x0027D51D` |
| ² | `0x0027D496`, `0x0027D51F` |

</details>

The row comes from `0x0035D330(class, row)`, whose answer is read with no null test, and `0x002B58B0` is
handed the pointer at the record's `+0x18` and 0¹. `0x003EE8C0(part, text, 0, 0)`
then sets the text. After it, with the word `+0x4B0` as the index, the dword at
`part + 0x1E0 × index + 0x290` takes 1.0 and the byte at `part + 0x1E0 × index + 0x294` the low byte
of `flag`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027D4BD`-`0x0027D4C8` |
| ² | `0x0027D52F`-`0x0027D55B` |

</details>

The command lists are `{flag, id}` pairs; each list's row count is an immediate¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031EBA2`, `0x0031EBBF`, `0x0031EBEC`; `0x0031EB83`-`0x0031EBEC` |

</details>

| List | Table | Rows |
|---:|---|---|
| `6` | `0x00D10650`, or `0x00D10660` while bit `0x800` of `[0x02EBF190] + 4` is set (`0x0031EBCC`-`0x0031EBE8`); the two hold the same six pairs | Attack, Magicks & Technicks, Mist, Dismiss, Gambits, Items |
| `7` | `0x00D10670` | command 14 (shipped name "NOT USED cancellation"), Attack, command 4 ("NOT USED concentration"), Magicks & Technicks, Mist, Dismiss, Gambits, Items |
| `8` | `0x00D10680` | White, Black, Time, Green and Arcane Magicks, Technicks |
| `9` | `0x00D1065C` | Summon, Quickening |

`0x00311B20` sets bit `0x800` of `[0x02EBF190] + 4` when it issues Attack (`0x96`) to every living member in party
slots 0-3, its fifth argument not 0¹, and clears it when it issues Attack to one target²; for any other action it leaves the bit as it is³. A living member here is a party-slot
unit with a stats record and without the statuses `0x80000003` (KO, Stone, X-Zone) outside a town⁴. A call that returns -1 at its start (below) leaves the bit as it is.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00311BC8`-`0x00311BD7` |
| ² | `0x00311C8C` |
| ³ | `0x00311BC6` |
| ⁴ | `0x00311BF5`-`0x00311C3C` |

</details>

Mist is listed only while `0x003135C0` is 0, and Dismiss only while it is 1 ([Command availability](../Battle-Actions/command-availability.md)),
so the top list shows one of the two. Each row is checked with `0x00318CD0`, which leaves it out, greys it with a reason,
or lists it¹. An action list keeps the actions of the list's kind byte `+0x1E` (and school
`+0x2C & 7`) that the member owns and has left², with their MP, Mist charge or item count.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031ECA3`-`0x0031ED3D` |
| ² | `0x00317BC0` |

</details>

`0x00317BC0(action, unit, out)` answers 0, 1 or 3 and, when `out` is not 0, stores a reason there¹. A code other than 0 from `0x00306480(action, the unit's stats +0x698, 0)` answers 0 with that
code². An action whose item `0x003093D0` gives is not `0xFFFF` and whose count
`0x00309EC0(item, 0)` is 0 or less answers 0 with reason `0x12`³. Next, a value other than 0 from
`0x0030E9C0(stats, 0x8800203B)` answers 1 with that value as the reason⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00317C5A`-`0x00317C5F` |
| ² | `0x00317BEC`-`0x00317BF6` |
| ³ | `0x00317BF8`-`0x00317C1C` |
| ⁴ | `0x00317C20`-`0x00317C3D` |

</details>

Last, the code of `0x002FFCF0(action, unit)` is the reason, and the answer is 1 when it is not 0 and 3 when it is 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00317C3F`-`0x00317C58` |

</details>

`0x00318CD0(unit, mode, row, out)` answers 0 to leave the row out, 1 or 2 to grey it and 3 to list it, and stores the
reason at `out` when that is not 0; the reason starts at `0x2C`¹. The
gates below are bits of the dword `+0x04` of `[0x02EBF190]`, and a row whose gate bit is clear is left out. Mode 0 goes
by the row, 0 to `0x13`, through the table `0x00319038`²; rows with no rule answer 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00318CE7`-`0x00318CEF`, `0x00318DB0`-`0x00318DB7` |
| ² | `0x00318D6C`-`0x00318D82` |

</details>

- Row 0: the answer and reason of `0x00317BC0(0x96, unit, reason)`¹.
- Row 1, gate `0x1`: greyed with reason `0x17` while bit `0x8` of `0x022C314C` is set; greyed with the value of
  `0x0030E9C0(stats, 0x8800223B)` when that is not 0; listed when `0x00317C80(unit, 0, 1)` is not 0, else greyed with
  reason `0x27`².
- Row 2: listed at once for a unit with bit `0x10` of its first byte whose stats have byte `+0x05` at 0 and byte
  `+0x04` from `0x1B` to `0x27`³. Otherwise gate `0x40`: greyed with `0x18` while bit `0x10` of
  `0x022C314C` is set, with the value of `0x0030E9C0(stats, 0x8800203B)`, or with `0x28` when `0x00317C80(unit, 0, 2)` is 0;
  else listed⁴.
- Row 3: greyed with `0x19` while bit `0x20` of `0x022C314C` is set, or with the value of `0x0030E9C0(stats, 0x8800203B)`;
  else listed⁵.
- Row 5, gate `0x100`, and row 6, gate `0x80`: answer 2 for a unit with no stats, with stats byte `+0x05` not 0 or
  with byte `+0x04` above 6; else greyed with the value of `0x0030E9C0(stats, 0x8800203B)`, or with `0x29` (row 5) or
  `0x2A` (row 6) when `0x00317C80(unit, 0, 5 or 6)` is 0; else listed⁶.
- Row `0xB`: listed, unless `0x003272A0()` gives a unit with bit `0x10` of its first byte whose stats make
  `0x0030E9C0(stats, 0x8800203B)` answer a value, which greys the row with that value⁷.
- Row `0xD`: by the byte `0x00254560(5)` answers: 1 lists the row, 2 greys it, any other value leaves it out
 ⁸.
- Row `0x12` is listed when a bit of `0x41` is set in the gate dword, row `0x13` when a bit of `0x180` is
 ⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00318D84`-`0x00318D9A` |
| ² | `0x00318DCD`-`0x00318E0E`, `0x00318D5B`-`0x00318D67` |
| ³ | `0x00318E13`-`0x00318E39` |
| ⁴ | `0x00318E3F`-`0x00318EA0` |
| ⁵ | `0x00318EA8`-`0x00318EE0` |
| ⁶ | `0x00318EFA`-`0x00318F63`, `0x00318F6D`-`0x00318FCE` |
| ⁷ | `0x00318FD3`-`0x00319005` |
| ⁸ | `0x0031900F`-`0x0031902E` |
| ⁹ | `0x00318D9E`-`0x00318DAB`, `0x00318EE7`-`0x00318EF5` |

</details>

Mode 1 serves rows 0 to 4 with the gate words 2, 4, 8, `0x10` and `0x20` at `0x01EED2B8`: greyed with `0x17` while bit
`0x8` of `0x022C314C` is set, with the value of `0x0030E9C0(stats, 0x8800223B)`, or with `0x27` when
`0x00317C80(unit, 1, row)` is 0; else listed¹. Any other mode, and a mode 1 row above 4, answers
0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00318CFA`-`0x00318D6A` |

</details>

### The list codes

`0x0031EB20` reads the list code at the block's `+0x00`. Codes 1 to 35 go through the 35 index bytes at `0x0031FBA4` to
one of eleven arms at `0x0031FB78`¹; code 0 and codes above 35 return -1². Every
code starts from an empty list: count `+0x40` = 0 and default entry `+0x44` = -1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031EB43`-`0x0031EB6F` |
| ² | `0x0031EB4C` |
| ³ | `0x0031EB40`, `0x0031EB46` |

</details>

The builder answers the row count `+0x40`, or a negative code:

- -1 for a code with no arm and for an id `0x00322C50` refuses at the start of an arm¹;
- -2 when the acting handle `+0x08` gives no unit through `0x0031B7E0`, the unit has no stats, or its statuses `+0x3C`
  and `+0x64` hold a bit of `0x80000003` and `0x00313F60` answers 0²;
- -4 when `0x002FFCF0(action +0x1C, unit)` is not 0³;
- -8 for a member byte `+0x2C` above `0x27` under code `0x1D`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031FB63` |
| ² | `0x0031EC0D` |
| ³ | `0x0031F283`-`0x0031F293` |
| ⁴ | `0x0031F878` |

</details>

Bit `0x1` of the block's `+0x48` asks for a list without a member: codes 6 to 9, `0xB` and `0x19` then skip the unit
and every check that needs one¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031EB71`-`0x0031EB7C`, `0x0031EBF7`, `0x0031ED58`-`0x0031ED87`, `0x0031F8A7`-`0x0031F8B5` |

</details>

| Code | List | Rows from | Stops at |
|---:|---|---|---|
| `1` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `2` | no call in the exe passes this code | no rows: `0x0031FB63` returns -1, as for a code above 35 | - |
| `3` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `4` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `5` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `6` | the top commands, menu kind 1 (`0x0027E0A6`), and the label widths `0x00273E30` (`0x002742AC`) | `0x00D10650`, or `0x00D10660` while bit `0x800` of `[0x02EBF190] + 4` is set (`0x0031EBCC`-`0x0031EBE8`) | 6 rows (`0x0031EBEC`) |
| `7` | eight commands: command 14 (shipped name "NOT USED cancellation"), Attack, command 4 ("NOT USED concentration"), Magicks & Technicks, Mist, Dismiss, Gambits, Items; no call in the exe passes this code | `0x00D10670` (`0x0031EBB8`) | 8 rows (`0x0031EBBF`) |
| `8` | Magicks & Technicks, menu kind 2 (`0x0027E0EE`), and `0x00273E30` (`0x0027438C`) | `0x00D10680` (`0x0031EBAF`) | 6 rows (`0x0031EBEC`) |
| `9` | Mist, menu kind 3 (`0x0027E0CA`), and `0x00273E30` (`0x002742AC`) | `0x00D1065C` (`0x0031EB9B`) | 2 rows (`0x0031EBA2`) |
| `0xA` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `0xB` | an action list: menu kinds 4-8, 10-15 and 20, and `0x00273E30` (`0x002744F3`) | the actions whose kind byte `+0x1E` is the block's `+0x14` and, for magicks, whose school `+0x2C & 7` is `+0x18` (`0x0031EF77`-`0x0031EF8D`), ids 0 to `0x115` (`0x0031EF63`); for items, technicks and magicks `0x00250270` then puts the rows in the order of inventory list 0, 8 or 9 ([Inventory](../Items-Equipment-Shops-And-Licenses/inventory.md); `0x0025029D`-`0x002502C2`), but only when every row is found in that list; else the rows stay in id order (`0x002502D9`-`0x002502E1`, `0x0025048B`-`0x0025048F`) | 512 (`0x0031EE94`) |
| `0xC` | a target list of allies and foes ([Target selection](../Battle-Actions/target-selection.md)); no call in the exe passes this code | the battle unit slots through `0x00322A80` | 512 (`0x0031F370`) |
| `0xD` | the ally target list, menu kind 17, and the tab check at `0x0027C811` | the battle unit slots through `0x00322A80` | 512 (`0x0031F370`) |
| `0xE` | the allies on screen; no call in the exe passes this code | the battle unit slots through `0x00322A80` | 512 (`0x0031F370`) |
| `0xF` | the members at member-map positions 4-8, menu kind 18, and the tab checks `0x0027B090` (`0x0027B0C6`) and `0x0027B6C0` (`0x0027B6FE`) | the bytes at `[0x02EBF190] + 0x5A7E` (`0x0031F473`) | positions 4-8 (`0x0031F435`, `0x0031F522`); 512 (`0x0031F441`) |
| `0x10` | the foe target list, menu kind 16 | the battle unit slots through `0x00322A80` | 512 (`0x0031F370`) |
| `0x11` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `0x12` | the living enemy-side units (stats `+0x05` not 0), which `0x0031E880` asks for `0x003B8260` (`0x003B82B6`, `0x003B82D7`), the handler of action timeline opcodes 50 and 51 (`0x003B9559`, `0x003B956F`) | the battle unit slots (`0x0031F714`) | 512 (`0x0031F747`) |
| `0x13` | the living enemy-side units on screen (`0x0031F7BB`); no call in the exe passes this code | the battle unit slots | 512 (`0x0031F747`) |
| `0x14` | the living party-side units (stats `+0x05` = 0), for the party list (`0x0035BF4B`, [Party list](party-list.md)) | the battle unit slots | 512 (`0x0031F747`) |
| `0x15` | the living party-side units on screen (`0x0031F7BB`); no call in the exe passes this code | the battle unit slots | 512 (`0x0031F747`) |
| `0x16` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `0x17` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `0x18` | the list that action `0x9B` opens, menu kind 9 (`0x0027E2D8`): the builder flags the `0x9B` row with `0x20` (`0x0031F17F`-`0x0031F187`), and the classifier answers 9 for such a row (`0x0027C5AA`); a confirmed row issues action `0x9C`, or `0x9D` for the member's current entry and for Remove (`0x0027C613`-`0x0027C665`) | no rows in the shipped executable: the builder's arm returns the empty list, no instruction stores to the page's row cells or count but the builder's, and the action that opens the list, `0x9B` (with `0x9C` and `0x9D` it issues), is a Reserve row of the action table ([Action list](../Battle-Actions/action-list.md)) | - |
| `0x19` | the actions of one kind that a member owns: the Party Menu's list panel, magicks (`0x002C3960`), and its four-pane panel, technicks, Quickenings and summons (`0x002C47FF`, `0x002C4972`, `0x002C4E79`) | the id list at `0x0208CD20` for the block's `+0x14`, or at `0x0208CE70` for school `+0x18` ([Action definition row](../Battle-Actions/action-definition-row.md); `0x0031F8ED`-`0x0031F920`) | the list's own count (`0x0031F976`); this arm has no 512 test |
| `0x1A` | the actors that `0x0046B4C0` lists, for the party list (`0x0035BCC3`) | actor managers 0-2 (`0x0031F5CB`, `0x0031F6FE`) | 512 (`0x0031F620`) |
| `0x1B` | a unit's list of the other side: the builder runs it in place of `0xC` and `0x10` for a party-side unit and in place of `0xC` to `0xF` for a unit with stats byte `+0x05` at 1 (`0x0031F2E0`-`0x0031F317`) | `0x0046B870`, actor managers 0-2 | 512 (`0x0031F620`) |
| `0x1C` | the target list of menu kind 19, and the tab checks at `0x002769F6`, `0x0027C7D8` and `0x0027C9CE` | `0x0046B690`, actor managers 0-2 | 512 (`0x0031F620`) |
| `0x1D` | the licenses a member owns, for the Party Menu's four-pane panel (`0x002C4B3B`) | bit *n* of the member record's `+0x194` for license node *n* ([Licenses](../Items-Equipment-Shops-And-Licenses/licenses.md); `0x0031F850`-`0x0031F862`) | the node count `[0x02EBF038] + 4` (`0x0031F81F`); 512 (`0x0031F82D`) |
| `0x1E` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `0x1F` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `0x20` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `0x21` | no call in the exe passes this code | no rows: `0x0031F70C` returns the empty list | - |
| `0x22` | a page of the gambit actions ([Gambits screen](gambit-screen.md); `0x0056A930`, `0x0056AF65`) | the grid at `0x0208D308`, page `+0x3C` below `[0x0208D300]` (`0x0031F9AF`-`0x0031F9BF`) | the page width `[0x0208D301]` (`0x0031F9C5`); 512 (`0x0031F9E0`); the first id that `0x00322C50(0x14)` refuses (`0x0031FA10`) |
| `0x23` | a page of the gambit conditions (`0x0056B1D4`, `0x0056BD0F`) | the grid at `0x0208D318`, page `+0x3C` below `[0x0208D310]` (`0x0031FAA6`-`0x0031FAB2`) | the page width `[0x0208D311]` (`0x0031FAB8`); 512 (`0x0031FAD0`); the first id that `0x00322C50(0xB)` refuses (`0x0031FB00`) |

`0x0031E880(out, max, index)` builds the list of the code `0x00D107D8[index]` with `0x0031EB20` in a local block and copies
up to `max` of its row ids to `out`, answering how many it copied¹. For
index 2 it copies a row only when bit `0x10` of `0x02089340` is set and the row's unit, through `0x003588B0` and
`0x00263E30`, has stats byte `+0x05` equal to 1 and bits `0xE` of byte `+0x18` of its record `+0xE68` equal to 4².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031E8AA`-`0x0031E8C4`, `0x0031E946`-`0x0031E965` |
| ² | `0x0031E8F6`-`0x0031E944` |

</details>

#### Command rows

For codes 6 to 9, a command table holds two bytes a row, a class byte and the command id; an id of `0xFF` is skipped¹. `0x00D10650` and `0x00D10660` hold the same six rows (0, `0x12`, `0x13`, `0xB`, `0xD`, 3);
`0x00D1065C` holds 5 and 6; `0x00D10680` holds the class-1 rows 0 to 4 and the class-0 row 2. For class 0, id `0x13` is
skipped while `0x003135C0` is not 0 and id `0xB` while it is 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031EC50`-`0x0031EC6A` |
| ² | `0x0031EC70`-`0x0031EC96` |

</details>

Each row starts with its bytes `+0x03` and `+0x04` at 0¹. With a member,
`0x00318CD0(unit, class, id, reason)` decides: 0 drops the row, 1 sets bit `0x2` and the reason byte `+0x04`, 2 sets
bits `0x8` and `0x2` with the reason, 3 changes nothing². For a party-side unit (stats byte
`+0x05` at 0) a 0 from `0x0032A320(block +0x04, stats byte +0x04, class, id)` then sets bit `0x2` with reason `0x2B`³. A class-1 row gets bit `0x4`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031EC5E` |
| ² | `0x0031ECAD`-`0x0031ECE6` |
| ³ | `0x0031ECEA`-`0x0031ED1E` |
| ⁴ | `0x0031ED23`-`0x0031ED29` |

</details>

#### Target rows

The target arm answers -1 when `0x00322C50(0x14, action, 1)` refuses the action `+0x1C`¹. For the
`0x1B` swap it stores `0x1B` as the code, calls itself and puts the code back². Each candidate
goes through `0x00322A80(unit, candidate stats, action, a, b, c)`, a being 1 for code `0xE`, b 1 for every code but
`0x10` and c 1 for codes `0xC` and `0x10`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F225`-`0x0031F239` |
| ² | `0x0031F305`-`0x0031F317` |
| ³ | `0x0031F29D`-`0x0031F2D9`, `0x0031F395`-`0x0031F3C4` |

</details>

A negative answer drops the candidate. Otherwise the row's dword `+0x04` starts at 0; an answer of 0 sets its bit
`0x2`; 2 marks the row as the pick; 3 marks it when no row is marked yet; 4 stores the row index as the default entry
`+0x44`¹. The row's dword `+0x00` is the unit's handle `+0x08`, or for code `0xF` byte `+0x04`
of the member record². At the end a marked row gets bit `0x1` and the
default entry becomes -2³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F3CD`-`0x0031F402` |
| ² | `0x0031F405`-`0x0031F410`, `0x0031F503`-`0x0031F50F` |
| ³ | `0x0031F52B`-`0x0031F53D` |

</details>

Code `0xF` takes positions 4 to 8 that `0x00322C50(0x17, position, 0)` accepts and whose byte at
`[0x02EBF190] + 0x5A7E + position x 2` is `0x27` or less; the candidate is the member record
`[0x02EBF190] + 8 + byte x 0x1C8`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F435`-`0x0031F495` |

</details>

#### Actor rows

Codes `0x1B` and `0x1C` need the action and the unit as the target arm does; code `0x1A` takes neither¹. After the lister, each handle of `0x0046BA50(m)`, `0x0046BA90(m)` of them, is kept when there is
no unit or `0x003230E0(unit, stats, action, 1, 1)` is not 0; the stats are those of `0x00263E30(0x003588B0(handle))` while
bit `0x10` of `0x02089340` is set and 0 otherwise². The row is the handle with a dword `+0x04` of
0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F552`-`0x0031F5B9` |
| ² | `0x0031F5F7`-`0x0031F687` |
| ³ | `0x0031F689`-`0x0031F69B` |

</details>

The default entry `+0x44` is the row with the smallest value of `0x0031E630`, from 0 up to but not including
100,000,000.0¹, among the handles for which bit `0x1` of `0x002647E0(handle)` is clear².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D10824` |
| ² | `0x0031F54A`, `0x0031F69E`-`0x0031F6D8` |

</details>

#### Other list codes

Codes `0x12` to `0x15` take a slot's unit when bit `0x10` of its first byte is set, it has stats and its statuses pass
the test of the acting unit above¹; the on-screen codes `0x13` and `0x15` also need
`0x00322360(unit)` to answer other than 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F750`-`0x0031F785` |
| ² | `0x0031F714`-`0x0031F726`, `0x0031F7AE`-`0x0031F7C2` |

</details>

Code `0x19` answers an empty list for a member byte `+0x2C` above `0x27`, for a member record with byte `+0x05` not 0
and for one with byte `+0x04` above `0x19`¹. The school list is used only for kind 1 with a
school `+0x18` other than `0xFF`². With a member asked for, an id is kept only when
`0x00306480(id, record, 0)` answers 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F882`-`0x0031F8E7` |
| ² | `0x0031F902`-`0x0031F920` |
| ³ | `0x0031F930`-`0x0031F95A` |

</details>

Codes `0x22` and `0x23` answer -2 for a member byte above `0x27` and -1 for a page at or past the page count¹. Each row's byte `+0x02` starts at 0. Under `0x22` it takes a value
other than 0 from `0x00306480(id, record, 1)`, or else from `0x00327A10(id, the block's word +0x38, 1)`². Under `0x23` it is `0xF` when `0x0030B0E0(id)` answers 0, or else a value other than 0 from
`0x00327A10(the block's word +0x34, id, 0)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F982`-`0x0031F9BF`, `0x0031FA7C`-`0x0031FAB2` |
| ² | `0x0031FA16`-`0x0031FA4C` |
| ³ | `0x0031FB06`-`0x0031FB3D` |

</details>

### Row painters

`0x0027E050` installs one painter per list¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027E2F0` |

</details>

| Painter | Lists | Draws |
|---|---|---|
| `0x00276BE0` | top commands, Mist | the command labels |
| `0x0027D240` | the magick schools, kind 2 | the label word of the school row (class `0x18`) when flag bit `0x4` is set, of the command row (class `0x15`) otherwise |
| `0x0027CE70` | the action lists, kinds 4-8, 10-15 and 20 | the action rows |
| `0x0027BC10` | kind 9, list `0x18` | the name of a class 1 row, or Remove (`menu_command.bin` `0x404`) for the id -1, with byte `+0x15EF` set to 6 for the row equal to `+0x1538` |
| `0x0027D5C0` | target list `0xF` | the name of the row's id through `0x0031C5D0` |
| `0x0027E530` | the other target lists | nothing while the page's `+0x1528` bit `0x8000` is set (`0x0027E54B`); otherwise the unit's name (`0x00272CB0`) and, when `0x00272C80` gives an ordinal above 0, that ordinal's letter after it, the letter `0x0024ABE0` writes, as over the unit's head (`0x0027E657`-`0x0027E686`, [Enemy names on screen](enemy-names-on-screen.md)). With the language test `0x00254A10` false the letter text starts past its blank `0x06` and stands at the name's width plus half of `0x0039C100()` less `0x0039C120(ordinal)`, plus 4 (`0x0027E693`-`0x0027E6F0`); with it true the letter ends 11 short of the width `+0x9C` of the widget `[page + 0x1510]` (`0x0027E6FA`-`0x0027E750`). Both draw through `0x002D8690` (`0x0027E765`) |

A row whose greyed flag is set is drawn at half brightness: its colour scale `+0x5A` becomes `0x40`¹, and `0x0027E530` restores it after the row².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027E60C`-`0x0027E61B`, `0x0027D2BA`-`0x0027D2D3` |
| ² | `0x0027E782` |

</details>

The three painters `0x00276BE0`, `0x0027D240` and `0x0027BC10` share one shape. With a row count `+0x500` of 0 or less they
draw the empty row¹. Otherwise they set the
colour scale `+0x5A`, put the row's text in the page's `+0x1578` and draw with `0x002D8650(widget, 0, 0, page + 0x1550)`²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00276BEA`-`0x00276C71`, `0x0027D24A`-`0x0027D2B8`, `0x0027BC1A`-`0x0027BCA1` |
| ² | `0x00276CCB`, `0x0027D323`, `0x0027BD49` |

</details>

- `0x00276BE0`: scale `0x40` for a row whose byte 3 has bit `0x2`, else `0x80`; the text is
  `0x002B58B0(qword +0x18 of 0x0035D330(0x15, row id), 0)`¹.
  - On the row with id `0xD` it then draws the ON/OFF mark with `0x00242600`: x is the word `+0x9C` of the widget
    `[page + 0x1510]` plus `0x01E0C36C`, y is `0x01E0C370`, and the last argument is bit `0x80` of the first dword of the
    record `0x002732E0(page dword +0x4C8)` gives, 0 with no record².
- `0x0027D240`: the same scale and text, with class `0x18` in place of `0x15` when the row's byte 3 has bit `0x4`
 ³.
- `0x0027BC10`: scale `0x40` for a row whose byte 2 has bit `0x1`, else `0x80`; the text is `menu_command.bin` `0x404`
  for the id `0xFFFF`, else `0x002B58B0(qword +0x18 of 0x0035D380(1, id), 0)`⁴. After the draw it
  puts back the scale `+0x5A` and the byte `+0x15EF` it found⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00276C76`-`0x00276CBC` |
| ² | `0x00276CD0`-`0x00276D1F` |
| ³ | `0x0027D2BA`-`0x0027D303` |
| ⁴ | `0x0027BCAB`-`0x0027BD1B` |
| ⁵ | `0x0027BD53`-`0x0027BD64` |

</details>

`0x0027CE70(page, draw, row)` draws one action line. For an empty list (`+0x500` of 0 or less) it shows text `0x3EA`
when the page's `+0x4D4` is 3 and `0x7D2` otherwise, kept at `+0x1578`, with the colour bytes `+0x91` and `+0x92` at
`0x30`, `+0x93` at `0x80` and a pulsing byte `+0x90`, `(int)(32 * 0x00861F0E(0x0208F570 * pi / 30) + 96)` of the frame
counter `0x0208F570`¹. Otherwise:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027CE89`-`0x0027CF18` |

</details>

- A row is 8 bytes at `+0x510`: the id, the cost at `+0x02` and the flags at `+0x04`. The draw record's word `+0x5A`
  is `0x40` for a row with flags bit `0x1` and `0x80` for any other¹.
- A row with flags bit `0x20` takes its name from `0x0035D380(1, id)`, the id being `0x00273270` of the page's `+0x4C8`,
  when that is not `0xFFFF`²; every other row takes the name of `0x0035D330(0x14, row id)`
 ³. `0x002B58B0` gives the text kept at `+0x1578`⁴.
- When the page's `+0x50C` is 2 the cost is drawn first as that many Mist marks with `0x002D8CB0`; a row named through
  `0x0035D380` draws none⁵.
  - Mark i is at the widget's width, less the offset for the cost (`0x0209AC00`, `0x01E0C384`, `0x01E0C388`, `0x01E0C38C` for
    costs 0 to 3), less `0x01E0C37C`, plus `i x 0x01E0C390`, at the height `0x01E0C380`, 2 more when `0x00254A10()` answers 0
   ⁶.
  - Before the marks the picture is looked up in the atlas `[page + 0x1530]`, and the draw record's byte `+0x5C` is
    set from the entry's byte `+0x0F`: the byte its high nibble picks from the table at the atlas's word `+0x12`, plus
    its low nibble⁷.
- For ids `0x9C` and `0x9D`, when `0x00273270` of `+0x4C8` is not `0xFFFF`, the word `+0x5A` is reversed: `0x80` with
  flags bit `0x1` and `0x40` without, and bit `0x1` also sets the page's byte `+0x15EF` to 6 for this line
 ⁸. The name is drawn with `0x002D8650`⁹.
- When `+0x50C` has a bit other than `0x2` the cost follows as a number, `0x0029CB80(0x4694, cost)`, measured with
  `0x0029CD00` and drawn at the widget's width less the number's width less `0x01E0C378`¹⁰. The byte `+0x15EF` is put back at the end¹¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027CF64`-`0x0027CF7D` |
| ² | `0x0027CF81`-`0x0027CFBD` |
| ³ | `0x0027D10D`-`0x0027D11A` |
| ⁴ | `0x0027D11F`-`0x0027D12A` |
| ⁵ | `0x0027CFC2` |
| ⁶ | `0x0027CFC7`-`0x0027D0FC` |
| ⁷ | `0x0027CFDA`-`0x0027D07F` |
| ⁸ | `0x0027D131`-`0x0027D17F` |
| ⁹ | `0x0027D184`-`0x0027D193` |
| ¹⁰ | `0x0027CF92`-`0x0027CF9C`, `0x0027D19D`-`0x0027D205` |
| ¹¹ | `0x0027CF43`, `0x0027D21C` |

</details>

An empty list draws one row whose colour byte `+0x90` is `96 + 32 x sin(t x pi / 30)`, with `+0x91` and `+0x92` at
`0x30` and the alpha `+0x93` at `0x80`, t being the frame counter `0x0208F570`, and the text "No Available Targets"
(`menu_message.bin` `0x7D1`) for a target list, and `0x7D2`, empty in the
shipped text, for the others (`0x0027D24A`-`0x0027D25E`, `0x0027BC1A`-`0x0027BC29`; the colour at `0x0027E566`-`0x0027E5DD`,
`0x0027D263`-`0x0027D2B2`, `0x0027BC33`-`0x0027BC91`).

### Names and help

The labels and help come from the battle command table, class `0x15` (21 rows), and the magick schools, class `0x18`
(5 rows): word `+2` is the label and word `+0` the help line¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031DC54`-`0x0031DCEC` |

</details>

| Command | Help (`help_menu.bin`) |
|---|---|
| Attack | "Attack with weapon in hand." (`0xBB8`) |
| Technicks | "Special actions that cost no MP." (`0xBBA`) |
| Items | "Use items from your inventory." (`0xBBB`) |
| Summon | "Summon an Esper to fight at your side." (`0xBBD`) |
| Quickening | "Perform powerful attacks." (`0xBBE`) |
| Gambits | "Toggle character gambits ON/OFF." (`0xBBF`) |
| Dismiss | "Release a summoned Esper." (`0xBC1`) |
| Magicks & Technicks | "Use magicks and technicks." (`0xBC4`) |
| Mist | "Perform an action expending Mist Charges." (`0xBC5`) |
| the five schools | `0xBC7`-`0xBCB`, for example "Offensive magicks for dealing damage." |

### Input

The list widget reads the pressed word ([Controls](../Controls-And-Input/controls.md), `0x00277ACD`):

- Square closes the menu whenever the panel's `+0x2FF0` bit `0x100` is clear¹.
- Outside a target list, left and right step to the previous or next party member, under the conditions below
 ². `0x0027C280(handle, step)` keeps those units of list `0x14`³ that have a
  position in the party and whose record has its flag bits `0x1` and `0x8` clear⁴, then puts
  them in party order (`0x00273600`, an insertion sort of `{key, value}` pairs) and steps round them.
- In a target list, L1 and R1 step the target category⁵ among the tabs the manager allows.
- The row cursor, confirm and cancel come from the page's list, which posts `0x8000`, `0x8001` and `0x8002` to the list
  widget in the convention of [Dialogs](dialogs.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00277AB1`, `0x00277ADE`-`0x00277B15` |
| ² | `0x00277BFF`, `0x0027C280` |
| ³ | `0x0035D4E0` |
| ⁴ | `0x0027C2A2`-`0x0027C325` |
| ⁵ | `0x0027B430`, `0x0027C730` |

</details>

A left or right step waits in the list widget's `i16` `+0x2DB6`. Each input turn (messages 10 and 11) first clears the
panel's `+0x2FF0` bit `0x10000` unless the current page's `+0x40` bit `0x200` is set¹; while
that bit, or bit `0x800` or `0x2000`, is set, the turn skips the list's step `0x002D3900`². While the panel's bit `0x100` is set it then answers 0³, and a Square press ends the turn
before the word is read⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00277A64`-`0x00277A9B` |
| ² | `0x00277F30`-`0x00277F3B`, `0x00277F75` |
| ³ | `0x00277AB1` |
| ⁴ | `0x00277B1A` |

</details>

The word is cleared in a target list, whose panel has bit `0x400` from its build¹, and in a
list of kind 5-7 or 10-19, or when list `0x14` of the party block `0x022C8060` ([Party
list](party-list.md#the-rebuilds-counts-and-lists)) holds one unit or none². Otherwise bit
`0x20` of the pressed word gives +1 and bit `0x80` gives -1³; a step that is not 0 is stored⁴, and a turn without one leaves the word as it was.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027A49C`, `0x00277C29` |
| ² | `0x00277B34`-`0x00277B75` |
| ³ | `0x00277B56`-`0x00277B66` |
| ⁴ | `0x00277B6C` |

</details>

On message 10, when the word is not 0, more than one unit is in list `0x14` and neither of the widget's two pages has
bit `0x200` in its `+0x40`¹, the widget passes message 35 `{a = the step, b = 0}` to its own
procedure when its pointer `+0x00` is not 0², and clears the word either way and answers 0³. Message 11, and a message 10 that stops at a page's bit `0x200`, keep it for a later message
10⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00277B7D`-`0x00277BEA` |
| ² | `0x00277BF0`-`0x00277C16` |
| ³ | `0x00277C18`, `0x00277C20` |
| ⁴ | `0x00277B82`, `0x00277BC6`, `0x00277BEA` |

</details>

Message 35¹ moves the menu to the member the step reaches; messages 31 and 30 go to the
widget's own procedure only when its pointer `+0x00` is not 0²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002780E8`-`0x002782FD` |
| ² | `0x00278220`, `0x00278245` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `new = 0x0027C280(member, a)`, the member being the current page's `+0x4C8`; a member not among those kept counts as one past the last, and with none kept new is the member itself. The low three bits of the widget's `+0xDE` become 5, or 6 for a step below 0; | `0x002780FC`<br>`0x0027C363`-`0x0027C382`, `0x0027C2B0`, `0x0027C344`<br>`0x00278108`-`0x0027812E` |
| 2 | the panel's `+0x2FE0` becomes new, and the [party list](#the-party-list) highlights its slot (`0x00296AF0`, `0x00278146`; a member not in the list clears it instead); | `0x00278135` |
| 3 | the cursor of the current page's list `[page + 0x1510]` is kept in the cursor block `[panel + 0x2FE8]` at `+0x14 + 4 * kind` and `+0x16 + 4 * kind`, as `0x0027D330` keeps it ([Widgets](widgets.md)); | `0x0027814B`-`0x002781F5` |
| 4 | message 36 `{new, 0}` goes to the widget's ancestors; the menu keeps it as its member `+0x61BC` ([Widgets](widgets.md)); | `0x00275440`, `0x002781FE` |
| 5 | message 31 `{list kind, new}` goes to the widget; it clears `+0x2DB6`, makes the other page current and calls `0x0027E050` with that page, the kind, the widget's word `+0xDC` and new; | `0x00278229`<br>`0x00279192`<br>`0x0027921C`<br>`0x002793E8`-`0x002793FA` |
| 6 | message 30 `{2, 0}`, the 16 bytes at `0x00915BC0`, goes to the widget; | `0x0027822E`-`0x0027824E` |
| 7 | message 38 `{new, 1}` goes to the ancestors, then message 48 `{1, 0}` when more than one unit is in list `0x14` and the kind is not 5-7 or 10-19, and `{0, 0}` otherwise; | `0x0027826B`<br>`0x00278277`-`0x002782B0` |
| 8 | `0x0028EA90(1)` clears bit `0x200` of `[0x0209BE80] + 0x10F68`; it is `0x0028EA90(0)`, which sets the bit, in a list of kind 1, when `0x002732E0(new)` answers a record whose word `+0x5C` is `0xFFFF`; | `0x002782B5`-`0x002782E1` |
| 9 | the panel's `+0x2FF0` bit `0x10000` is set, and sound `0xA` plays. | `0x002782E6`<br>`0x00249C60`, `0x002782F6` |

### Target tabs

The tab strip `0x0027C870` shows one tab per target list the action allows.
`0x00276960(tabs, actor, action, kind, show, mask, ...)` sets it up from the mask:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Mask bits `0x1`, `0x2`, `0x8` and `0x4` enable tabs 0 to 3, the strip's child nodes 2 to 5 (tables `0x00915BE0` and `0x00915BF0`, `0x00276A19`-`0x00276A60`). |   |
| 2 | Bit `0x8` is dropped when target list `0xF` has no row, and bit `0x4` when list `0x1C` has no row left after filtering. | `0x0027B090`<br>`0x0027AF80` |
| 3 | A disabled tab's four corner alphas are set to 0; an enabled tab takes its layout alphas at once (`0x00276A90`-`0x00276AA0`; the add of `0x18` after it is capped at the same bytes, `0x00276AC0`-`0x00276ADC`) and is placed at `0x0027B290(tabs, mask, i)`. |   |
| 4 | The strip is centred from its total width `0x0027B120`, and its side nodes 6 and 7 are hidden when the mask is 1, 2, 4 or 8 and shown for every other mask, 0 included. | `0x00276B4E`-`0x00276B7A` |

The filter skips, for filter 1, rows with flag bit `0x2` and units whose status words hold KO, Stone or bit
`0x80000000` (`0x00273710`, mask `0x80000003`), and for every filter units whose byte `+0x0A`¹ has bit `0x4`
(filter 0) or bit `0x1` (otherwise). `0x002647E0(handle)` reads the byte from the unit `0x003588B0` gives for the handle;
a handle that gives no unit answers -1, in which every tested bit is set².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002647E0` |
| ² | `0x002647E4`-`0x002647F7` |

</details>

`0x0027B5A0` makes the same two checks from a saved request when L1 or R1 is pressed¹, and `0x0027B6C0` only
answers whether target list `0xF` has a row². `0x0027BB70` applies the checks to a page's rows in place,
keeping the count at `+0x40` and leaving the default row `+0x44` as it was, so after a cut it can name another unit's
row or none; its callers `0x0027D740` and `0x0027E050` take the filter from page bit `0x8000` and the mask from page bit
`0x1000`, which picks bit `0x1` over bit `0x4`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027C730` |
| ² | `0x0031EB20` |

</details>

`0x0027DCA0` moves the strip half way towards its centred position, snapping when it is within 1. `0x00276830(tabs,
kind)` marks the tab of list kind `0x10`-`0x13`: the other tabs draw one palette further on.

### The first target row

`0x0027BED0(page, handles)` picks the row a target list opens on¹, the first rule that finds one:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002798E8` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | a row not greyed (flag bit `0x2`) that holds the first of the four handles given to have one: the handles are tried in order, and an earlier handle wins over an earlier row; | `0x0027BF14`-`0x0027BF4E` |
| 2 | the first row with flag bit `0x1`, greyed or not; |   |
| 3 | the row of the acting unit, page `+0x08`, greyed or not; |   |
| 4 | the nearest row that is not greyed and not the actor and whose unit is on screen, else the nearest such row; |   |
| 5 | the saved row `+0x44` when it is not negative, with no test against the count or the grey flag; else the first row not greyed, or row 0. | `0x0027C0D8`-`0x0027C103` |

Distances are from the actor's position¹. A unit is on screen when its position
projects in front of the camera `0x02AEDDB0`² inside the picture, whose width and height are `0x01E0C1D8` and
`0x01E0C1DC`³. `0x00272180(out, matrix, point)` projects a point and divides by its depth; `0x00272250` turns
the result into frame coordinates, `(x - 0x8000) / 16 + 0x01E0C1D8 / 2` and the same for y, and `0x002722A0` does the same
with the width divided by `0x00183280()`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E9D10`, `0x00203080`, `0x002703F0` |
| ² | `0x00272250` |
| ³ | `0x00273850` |

</details>

`0x002E9D10(id, out)` writes the position of the unit `0x003588B0` gives for the id, and writes nothing when there is no
such unit¹. With no slot record at the unit's `+0xC0`, or one whose first dword is -1, it
writes 0, 0, 0 and 1.0². Otherwise the slot's word picks a `0x740`-byte record of the table at
`0x022C6F28`, and when that record's dword `+0x284` is not 0, `0x003E5700(record, out)` writes the position; the fourth
float is then set to 1.0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E9D19`-`0x002E9D21` |
| ² | `0x002E9D23`-`0x002E9D77` |
| ³ | `0x002E9D34`-`0x002E9D62` |

</details>

A slot word of -1 or a zero `+0x284` leaves the first three floats and writes only the 1.0¹. `0x002703F0(v)` returns `x * x + y * y + z * z` of the vector, the squared length².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E9D3B`, `0x002E9D58`, `0x002E9D77` |
| ² | `0x002703F0`-`0x0027040E` |

</details>

### Refreshing an open list

`0x0027D740(page)` rebuilds an open page while its `+0x1528` bit `0x400` is set. On entry it sets the cursor `+0x153C`
from the list's cursor `[page + 0x1510]`: (the signed words `+0xF2` + `+0xF4`) times byte `+0xEC`, plus the signed
bytes `+0xEE` and `+0xED`¹. It notes the saved row `+0x504`, the list's `+0x44`, when the list
has rows and that row is below the count, else -1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027D773`-`0x0027D80D` |
| ² | `0x0027D7E9`-`0x0027D809` |

</details>

It also stores the tutorial group word `+0x153A`, sign-extended, at `+0x4C4`, the list's `+0x04`, and at `+0x1538` the
stashed slot-0 item id of the unit `+0x1518`, as the [party member status
record](../Characters-And-Objects/party-member-status-record.md) gives it¹. Then:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027D819`-`0x0027D836` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | A command or action list is rebuilt with `0x0031EB20`; an action list (page kind 11) keeps the cursor on the row with the same id, and the cursor is clamped to the last row. A negative answer from `0x0031EB20` sets the row count `+0x500` to 0, and `0x00250270` then runs on the list. | `0x0027D86C`-`0x0027D877`, `0x0027D898`-`0x0027D8A3` |

   Such a list also counts as changed for step 4 when the value `0x0027C220` gives for the row under the cursor differs
   from the one before the rebuild¹: for page kinds 6 to 11, a marked row's byte
   (`+0x54`, or `+0x56` for kind 11) through `0x0027C150` and `0x002F9860`, else 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027D84E`, `0x0027D939`-`0x0027D94C` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 2 | A target list (bit `0x2000`) is rebuilt from a copy of the page (`0x00272400`, which copies dwords `+0x00`, `+0x40` and `+0x44`, bytes `+0x08`-`+0x3F` and the eight-byte rows, leaving `+0x04` and `+0x48`-`+0x4F` as they were). With bit `0x40000` set the rebuilt rows are stored as they are. | `0x0027D9FE` |
| 3 | Otherwise the rows are filtered and ordered. Once bit `0x4000` is set the list keeps its old order (`0x002727F0`: rows still present first, in their old order, then the new ones). The first rebuild sets bit `0x4000`, after sorting the rows by where their units stand across the picture, left to right, when bit `0x1000` is set. | `0x0027BB70`<br>`0x002729A0` |
| 4 | The cursor stays on the same unit, or is clamped to the last row; bits `0x80800` are set when the row count or the cursor changed, or on a command or action list when the value of step 1 changed. | `0x0027DBC9`-`0x0027DBD6` |
| 5 | With bit `0x8000` set, when the cursor had to move and the list is empty, or, on any rebuild but the first ordering (rows kept in their old order, or stored as they are under bit `0x40000`: `0x0027DA9F`), the row now under the cursor is another unit, the saved copy of the list and the cursor are put back and bit `0x100000` is set. | `0x0027DB06`-`0x0027DB55` |
| 6 | On a target list whose noted row is 0 or more and holds a unit (a non-zero row dword), every rebuilt row holding that unit stores its index in `+0x504`, so the last one wins; with no such row `+0x504` keeps what the last copy of the list into the page left there, the copy of steps 2 and 3 or the saved copy of step 5. | `0x0027DB5F`-`0x0027DB93` |

On the kept-order path (bit `0x4000` set, `0x0027DA3A`) that copy carries no rebuilt `+0x44`: `0x002727F0` copies the new
list's header into a stack copy at `[rsp + 0x1080]` (dword `+0x00`, bytes `+0x08`-`+0x3F`, dword `+0x40`;
`0x0027281A`-`0x00272854`) and never writes its `+0x44`, and `0x00272400` then copies that copy's `+0x44` into the page¹. No store of `0x0027D740` sets that stack dword, so with no row of step 6
`+0x504` takes whatever it held.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027DA7A`-`0x0027DA9F`, `0x00272433`-`0x00272438` |

</details>

The key of each row in `0x002729A0` is the horizontal frame coordinate `0x00249110` gives for the unit's position
under the camera matrix `0x02AEDDB0`¹; no distance is computed. `0x0035BC50` sorts its list
`0x1A` at `0x022C83F0` by the same coordinate (`0x00272B40`, key at `0x00272BBB`-`0x00272BDC`; called at `0x0035BD19`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00272A73`-`0x00272AA0` |

</details>

`0x002729A0(list)` does nothing for a row count `+0x40` of 0 or less¹. It copies the rows aside
and remembers the id of the selected row `+0x44`, or the id `0x0035BAD0()` gives when `+0x44` is negative². After `0x002748E0` the rows are stored in key order, and `+0x44` becomes the new index of the
row whose id is the remembered one³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002729C4`-`0x002729C9` |
| ² | `0x00272A2A`-`0x00272A44` |
| ³ | `0x00272AD7`-`0x00272B10` |

</details>

`0x00249110(out, matrix, points, n)` runs `0x0024AD00`, which stores, for each point p with `q = matrix * p`, four
integers, `(int)(16.0 * (q * (1.0 / q.w)))`, the fourth of which is 16, or 15 when `q.w * (1.0 / q.w)` rounds below
1.0¹. It then turns the first two dwords of each of the `n` results into frame coordinates,
`((v - 0x8000) >> 4) + (0x01E0C1D8 >> 1)` for the first and the same with `0x01E0C1DC` for the second².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024AD61`-`0x0024AEF5` |
| ² | `0x00249123`-`0x00249169` |

</details>

Both sorts end in `0x002748E0(n, rows, ascending)` (`0x00272AC5`, `0x00272C0F`, each passing 1). It orders `n`
eight-byte rows by their signed dword `+0`: a quicksort with its own stack of ranges leaves ranges of 11
rows or fewer, and one insertion pass over the whole array finishes; a zero third argument sorts in
descending order.

### The target cursor

`0x0027CD00(cursor, widget)` draws the hand over the target unit¹: it projects the unit's position², hides the hand while the unit is behind the camera³, and otherwise slides it
from its last place towards the unit by the blend at `+0x0A`⁴, jumping straight there after it was
hidden; `0x00368360` draws it, and `0x00368940` also runs once the blend is full.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002780DC` |
| ² | `0x002713E0`, `0x002722A0` |
| ³ | `0x003678F0` |
| ⁴ | `0x002752E0` |

</details>

The list's row hook `0x0027E4E0(page, widget, unit)`¹ pulses a row while `0x0027B770` finds its unit within
the radius `+0x1540` of the cursor's unit², neither row greyed: `0x0027AF00` sets the draw's `+0x58` to half
of the page's `+0xA0` and swings its `+0x5A` by `sin(frame x pi / 7)` times half its value. `0x0027BD80(actor, action)` returns the value `0x0031AB80`
reports for a kind 1 answer, or 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00279C26` |
| ² | `0x0027B3B0` |
| ³ | `0x00279ABF` |

</details>

The grid list draw `0x00367AA0` pulses its cells the same way through a hook. `0x00368A50(widget, hook)`
keeps the two at `0x022CBE90` and `0x022CBE98`; for each visible cell the draw calls
`hook(widget +0xD8, sprite, cell, first)` and draws the sprite over the cell when it answers non-zero¹. The list widget `0x002778C0` installs one of two hooks, both ending in the `0x0027B770` test
for the cell's row id `+0x510 + 8 x cell`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00367DC5` |

</details>

- `0x0027D700` (`0x002794DF`, while `+0x1528` bit `0x200000` is set) first runs `0x0027B200` for cell 0;
- `0x0027E7B0`¹ answers 0 while `+0x1528` bit `0x8000` is set and runs `0x0027B200` on a draw's
  first call. `0x0027B200(page, sprite)` passes the sprite's `+0x3C` x 4 to `0x002030E0` and calls
  `0x0027AF00`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00279AEC` |

</details>

The target lines and marks the list asks for while it is open¹ are on [HUD](hud.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027DE30`, `0x0027DC10` |

</details>

### From a row to an action

Confirm (`0x8001`) runs the classifier `0x0027C3D0`¹, which answers with what comes next:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027841E` |

</details>

| Row | Next |
|---|---|
| Attack | the foe list for action `0x96` (`0x0027C469`) |
| Items, Summon, Quickening, Magicks & Technicks, Mist, a school | that list |
| Gambits | switches the member's gambits on or off at once (`0x00311AF0`, `0x0027C512`); the menu stays open on the same list (below) |
| Dismiss | the Dismiss confirmation |
| an action | its target list, or the action at once when it needs no target choice |
| a greyed row | refused with sound 5 |

The Gambits row is command 13 of list 6; the classifier's command arm, which serves list codes 6 and 9, picks it (`0x0027C457`, table `0x0027C6D0`). The classifier reads the member's
switch¹, writes the opposite with `0x00311AF0`, and answers `0x17` when it turned the gambits on and `0x19`
when it turned them off². The list widget then³:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00309B40` |
| ² | `0x0027C4F3`-`0x0027C529` |
| ³ | `0x00278559`-`0x002785AC` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | sets the list's confirm sound `+0xFC` to `0x12` for on or `0x13` for off, which the list's step plays once the widget answers the confirm with 0; | `0x00278569`, `0x00278577`<br>`0x002D4114`-`0x002D4154` |
| 2 | runs its page tasks through `0x00274BD0(head, first, 0xFF)`, the rebuild `0x0027D740` of each open page whose `+0x1528` bit `0x400` is set (Refreshing an open list, above); | `0x00278592` |
| 3 | sets the countdown `+0x2DB4` to 6 and answers 0; this path does not call the close request `0x00244F00`, which the answer `0x1B` does. | `0x002785A3`<br>`0x002785AA`<br>`0x00278632` |

The countdown drops by one on each update (messages 10 and 11) that reaches `0x00277F7A`, and stops at 0¹. While it is not 0 and the page's `+0x1528` bit `0x20000` is set, the list's `+0xE4` bit `0x20` is set², and the list's step then does not pass a confirm press on³. The page build
(message 31) sets bit `0x20000` for menu kind 9, list `0x18`, and clears it for every other kind⁴, so on the top list the countdown runs without blocking a press.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00277F82`-`0x00277F88` |
| ² | `0x00277F3D`-`0x00277F68` |
| ³ | `0x002D40AE` |
| ⁴ | `0x00279527`-`0x00279541`, `0x0027E2D8` |

</details>

The answer `0x17` also follows the actions `0x9C` and `0x9D` that the classifier issues at once¹, and they take the same path.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027C5FE`, `0x0027C642`, `0x0027C665` |

</details>

`0x0027C3D0(out, list, row)` answers `0x16`, the refusal, for a list with a count `+0x40` of 0 or less and `0x1A` for a
row at or past the count¹. The row is the 8 bytes at `list + 0x50 + row x 8`, and the member is
the list's dword `+0x08`. The list code at `+0x00` picks the arm through the byte table `0x0027C6B8`²; a code below 6 or above `0x1C`, and every code with no arm, answers 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027C3D6`-`0x0027C3F8` |
| ² | `0x0027C40A`-`0x0027C435` |

</details>

- Codes 6 and 9 store `0xFFFF` at `out`, refuse a row whose byte `+0x03` has bit `0x2`, and go by the row id, 0 to
  `0x14` (`0x0027C437`-`0x0027C462`, table `0x0027C6D0`).
  - Ids 0 and 4 store action `0x96` at `out` and answer `0x10`¹; id 3 answers 4, id 5 answers
    6, id 6 answers 7, id 7 answers 5, id `0x12` answers 2, id `0x13` answers 3 and id `0x14` answers `0x14`
   ². Id `0xB` answers `0x16` when `0x00241A50(1)` is not 0 and `0x1B`
    otherwise³.
  - Id `0xD` is the Gambits row above. Every other id answers 0.
- Code 8, the schools: bit `0x2` of byte `+0x03` refuses; with bit `0x4` clear the answer is `0xF`, with it set the
  row id plus `0xA`⁴.
- Code `0xB`, an action list: bit `0x1` of the row's flags `+0x04` refuses⁵. Ids `0x9C` and
  `0x9D` are issued at once on the member, `0x00311CD0(member, member, id, 0)`, and answer `0x17`
 ⁶.
  - Any other id answers 9 when flags bit `0x20` is set⁷; otherwise the id goes to `out` and
    the answer is 0 when the flags hold all of `0x3C0`, else `0x10` plus bit `0x10` of the flags moved down to bit
    `0x1`⁸.
- Codes `0xC` to `0x10` and `0x1A` to `0x1C` refuse a row with bit `0x2` of its flags `+0x04` and answer 0 for any
  other⁹.
- Code `0x18` refuses a row with bit `0x1` of byte `+0x02`; otherwise it issues `0x9D` on the member when the row id
  is `0xFFFF` or equals `0x00273270(member)`, and `0x9C` when it is another id, and answers `0x17`
 ¹⁰.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027C464`-`0x0027C472` |
| ² | `0x0027C47D`-`0x0027C4BD`, `0x0027C532`, `0x0027C542` |
| ³ | `0x0027C4CD`-`0x0027C4EB` |
| ⁴ | `0x0027C552`-`0x0027C57B` |
| ⁵ | `0x0027C584`-`0x0027C58B` |
| ⁶ | `0x0027C5F2`-`0x0027C608` |
| ⁷ | `0x0027C5AA`-`0x0027C5AF` |
| ⁸ | `0x0027C5BF`-`0x0027C5E9` |
| ⁹ | `0x0027C67A`-`0x0027C690` |
| ¹⁰ | `0x0027C613`-`0x0027C66F` |

</details>

A new list of the same panel is rebuilt in place and pushed on the stack; a target list opens in a new panel. Cancel
pops the stack and closes the menu when it is empty¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002787AF` |

</details>

The action is issued through `0x00311CD0(actor, target, action, 0)`¹, or `0x00311B20` for a party-position
target², which both reach `0x00311CF0` once ([Action phases](../Battle-Actions/action-phases.md)).
`0x00311B20` returns -1 without reaching it when the acting handle resolves to no unit, or when a non-zero target
handle resolves to no unit for an action other than `0x414E`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00278766` |
| ² | `0x0027869B` |
| ³ | `0x0031B7E0`, `0x00311B3E`-`0x00311B74` |

</details>

The menu never asks for the whole party (fan-out 0 at all six call sites). Dismiss asks "Dismiss {name}?"
(`menu_message.bin` `0x7D0`, `0x0027AA70`) and on Yes issues action `0x113` on the Esper¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027AB01` |

</details>

The confirmation `0x0027AA70` handles messages 1, 2, 12, 24 and 53 and passes every other one to `0x005C5230`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027AAA1`-`0x0027AACF` |

</details>

- Message 1 sets its rectangle from `0x01E0C1D8` and `0x01E0C1DC`, keeps the unit handle, dword `+0x08` of the message, at
  `+0x494`, and builds the text in a `0x200`-byte buffer with `0x002B4090` from the text `0x002F9860(0x7D0)` and the name
  `0x00272CB0(handle)`. It then clears bit `0x80` of its `+0x40`, builds the Yes/No child at `+0xC0` with
  `0x00241BF0(child, record, 0x410)`, attaches it¹ and calls `0x00254740(4)`².
- Message 2, each frame: once the child is no longer running (`0x00273A20` answers 0) the confirmation releases itself
 ³.
  - While bit `0x2` of `+0x490` is clear it asks the menu manager for itself with message `0x28`⁴ and
    cancels when `0x00265680()` answers 0, when `0x00254550(0x00254500(), the manager's word +0x61C0)` is not 0, or when a
    pad bit of `0x01E0C2A4` is set in `0x02F9736A`⁵.
  - The cancel clears bit `0x1` and sets bit `0x2` of `+0x490`, posts message `0x21` with the values 1 and 0, plays
    sound 3 when only the pad asked for it, and closes the child with `0x00244F00`⁶.
- Message 12, the child's answer: a value of `0x8100` at `+0x08` sets bit `0x1` of `+0x490` and calls
  `0x00296B80(0x0028F800())`; any other value clears bit `0x1` and posts message `0x21` with 1 and 0. Both set bit `0x2`
  and close the child⁷. Message 53 only closes the child⁸.
- Message 24 calls `0x002544C0(4)` and ends there while bit `0x1` of `+0x490` is clear. With the bit set it issues the
  action, `0x00311CD0(handle, handle, 0x113, 0)`, plays sound 5 when the answer is negative, asks for the manager with
  message `0x28` and sets bit `0x40` of the manager's `+0x61CC`⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244960` |
| ² | `0x0027AC8F`-`0x0027AD3F` |
| ³ | `0x00245020`, `0x0027ABAD`-`0x0027ABC0` |
| ⁴ | `0x00275440` |
| ⁵ | `0x0027ABCA`-`0x0027AC3B` |
| ⁶ | `0x0027AC41`-`0x0027AC85` |
| ⁷ | `0x0027AB4B`-`0x0027ABA3` |
| ⁸ | `0x0027AB9C` |
| ⁹ | `0x0027AAD9`-`0x0027AB3F` |

</details>

### The help line

The help block is `[0x0209BE80] + 0x8FA0`, drawn in two alternating windows `0x002BF690`. `0x0027B880` fills it on each
cursor move:

- a command row shows its help;
- an action row shows the action's description;
- a greyed row shows its refusal first, through `0x0027C150`;
- a target row opens the target information window¹ instead of text;
- a row of list `0x18` shows the `+0x08` text of the class 1 row for its id (`0x0035D380(1, id)`), or `help_menu.bin`
  row 14 (`0xBC6`) for the id `0xFFFF`, the Remove row²; that row is empty in the `us` tree, so
  Remove shows an empty help line;
- a null text closes the window the help block holds instead³;
- a page with rows first sets the block's word `+0x10F8` to 0, and to 1 just before a refusal's text⁴; when the block builds a window from pending text, that word becomes the window's
  picture cell `+0x4E9`⁵;
- a page of list `0xE`, `0x11`, `0x16`, `0x17` or `0x19`, or of a list below 6 or above `0x1C`, writes no text and
  does not reset the block (`0x0027B938`-`0x0027B940`, table `0x0027BB08`);
- a page with no rows (count `+0x40` = 0), and a target row whose value is 0 (below 0 for list `0xF`), fills
  nothing: the help block is reset instead (`0x0035C080`, which runs `0x0028E900`), with `0x00290CD0(0)`, `0x003C94F0`
  and `0x002907F0(0)`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0870` |
| ² | `0x0027BABB`-`0x0027BAE3` |
| ³ | `0x0035C140`, `0x0028FCD4`-`0x0028FCDE` |
| ⁴ | `0x0028E840`, `0x0027B8BF`, `0x0027B915`-`0x0027B91A` |
| ⁵ | `0x002BE4B7`-`0x002BE4C1`, `0x002BF587`, `0x002BF626` |
| ⁶ | `0x0027B896`-`0x0027B8B3`, `0x0027BAA1`-`0x0027BAB4` |

</details>

The calls that open and write the target information window¹ are listed
on [HUD](hud.md). That window `0x002BFD20` builds its weakness line with `0x00295D90(size, out, mask)`²: "Weak: " (`listhelp_common.bin` `0x2331`), an optional part from `0x002AC290`, then one element
icon, text `0x4B27` plus the element, for each set bit of the mask.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028FEA0`, `0x00290C60`, `0x00290C80` |
| ² | `0x002C02B2` |

</details>

Observed in the game, Reks targeting a Cactite: without Libra on Reks the window shows "Lv. ??" and "HP ????/????".
With Libra on Reks it shows "Lv. 2 Cactite A", "HP 84/84" and a blue Libra mark at its top right; with augment 41
(Anti-Libra, the status record's `+0x51` bit `0x2`) on the Cactite it shows "Lv. ??" and "HP ????/????" again and
the mark is crossed by a red X.

`0x0027C220(page, row)` picks the refusal: in a command list (page kind 6 to 10) a row with flag bit `0x2` gives its reason
byte `+4`, in an action list (kind 11) a row with flag bit `0x1` gives its byte `+6`; a positive reason with a row in
`0x0027C150` becomes that text¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027C220`-`0x0027C27E` |

</details>

| Refusal | Text (`help_menu.bin`) |
|---:|---|
| `0x7` | "Stopped: Cannot take commands." (`0xC92`) |
| `0x8` | "Sleeping: Cannot take commands." (`0xC94`) |
| `0x9` | "Confused: Cannot take commands." (`0xC95`) |
| `0xA` | "Silenced: Cannot use magicks." (`0xC96`) |
| `0xB` | "Disabled: Cannot take commands." (`0xC93`) |
| `0xC` | "Berserk: Cannot take commands." (`0xC91`) |
| `0xE` | "Magicks forbidden: Cannot use magicks." (`0xC90`) |
| `0x16` | "You cannot attack here." (`0xC8A`) |
| `0x17` | "You cannot use magicks here." (`0xC8B`) |
| `0x18` | "You cannot use technicks here." (`0xC8D`) |
| `0x19` | "You cannot use items here." (`0xC8F`) |
| `0x1A`, `0x1B` | "You cannot summon here." (`0xC98`, `0xC99`) |

The window rises by `HelpMessageMoveY`¹ while the boss gauge is out of its compact state.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF77A` |

</details>

Each window is a `0x500`-byte widget at the help block's `+0xC0` or `+0x5C0`, the two used in turn by the byte
`+0x10C8`¹. `0x002BF4F0`, run by the block's procedure `0x002BE490`², builds a window,
or, while one is up, a new line in it (`0x002BFB40` at `0x002BF577`). A line is a `0x100`-byte widget `0x002BF8C0` in the
next of four slots at the window's `+0xD8`, chosen by the cursor `+0x4E8`³; the new line waits
at `+0x4D8` and becomes the active line `+0x4E0` once that is empty⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF5C1`-`0x002BF644` |
| ² | `0x002BE4C1` |
| ³ | `0x002BFB9A`-`0x002BFBF6` |
| ⁴ | `0x002BFB58`-`0x002BFB93` |

</details>

The host `0x002BE490` handles only message 2 and hands every other one to `0x005C5230`¹. On message
2, when `0x001EDEC0(dword +0xB4)` is not 0, it calls `0x002BF4F0(block, word +0x10F8)` and clears that word on an answer
of 1; it then runs `0x002BE290` on `+0xAC0` and answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BE496`-`0x002BE4A3` |
| ² | `0x002BE4A8`-`0x002BE4E0` |

</details>

`0x002BF4F0(block, cell)` answers 0 when the text `+0x10D0` is 0¹. Its creation record is the
block followed, from `+0x10`, by the `0x28` bytes at the block's `+0x10D0`². With a window up
at `+0x1048` it asks `0x002BFB40` for a new line and answers 0 when that does; otherwise it sets the cell `+0x4E9` and
bit `0x1` of `+0x4EA`, runs `0x00246AC0` on the waiting line `+0x4D8`, clears `+0x10D0` and answers 1³. With no window it takes the slot of the byte `+0x10C8`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF52B`-`0x002BF534` |
| ² | `0x002BF53B`-`0x002BF568` |
| ³ | `0x002BF56D`-`0x002BF5B5` |

</details>

A slot `0x00273A20` finds busy is closed with `0x00245020` and the answer is 0¹. Otherwise
`0x00245000(slot, 0x500, 0x002BF690, record)` builds the window, kept at `+0x1048`; the byte `+0x10C8` steps to the other
slot, `+0x10D0` is cleared, `0x00246AC0` runs on the window and the answer is 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF5C1`-`0x002BF5F6` |
| ² | `0x002BF5FA`-`0x002BF65D` |

</details>

The window `0x002BF690` answers messages 1, 2, 12 and 15 itself and hands the others to `0x005C5230`¹. Message 15 does nothing. Its construct message sets the layouts `0x002735E0(1)` and then
`0x002735E0(0)` with `0x00247570`, runs `0x002BEFB0(window, 7)` between them, gives a creation record whose `+0x2C` is 0 the
word `+0x10` of the window's second node, builds the first line with `0x002BFB40` and ends with `0x00247930(window, 0x50)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF6A5`-`0x002BF6D5` |
| ² | `0x002BF7D1`-`0x002BF8A0` |

</details>

The construct message also clears bit `0x80` of the window's `+0x40` on entry and again at its end¹. The tick moves the window with `0x002468A0(window, x +0x98, y, 1, 0x96)`. It does not move it while
`0x02092730` is 2 or `0x16`, or while bit `0x1` of the window's `+0x80` is set².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF7D8`, `0x002BF8A0` |
| ² | `0x002BF753`-`0x002BF7BA` |

</details>

`0x002BFB40(window, record)` answers 0 while both a waiting and an active line exist¹, and closes
a busy slot with `0x00245020`, answering 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BFB58`-`0x002BFB85` |
| ² | `0x002BFBB8`-`0x002BFBCC` |

</details>

It measures the text¹ with the scale float `+0x28` of the window's second node and fills the record:
`+0x20` the scale, `+0x24` and `+0x26` the node's words `+0x0C` and `+0x0E` plus the block's words `+0x10FC` and
`+0x10FE`, which it then clears, `+0x28` the width and `+0x2A` the height²; a second measure is
added to `+0x28`³. It builds the line with `0x00245000(slot, 0x100, 0x002BF8C0, record)`, keeps it
at `+0x4D8`, attaches it with `0x00244960(window, line)` and answers 1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029CD90` |
| ² | `0x002BFBFC`-`0x002BFC83` |
| ³ | `0x002BFCA8`-`0x002BFCB7` |
| ⁴ | `0x002BFCB2`-`0x002BFCF4` |

</details>

A line whose text is
wider than its box scrolls: after a hold of 60 frames it moves left by one each frame and wraps, the text drawn
twice, the second copy one text width plus the width of the gap text `0x00916C28` after the first¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BF8C0` |

</details>

The help window, `0x500` bytes:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0C0` | `void*` | block | the help block that built the window: the construct message stores the creation record's first qword (`0x002BF7D1`-`0x002BF7DF`), which `0x002BF4F0` sets to the block (`0x002BF542`) |
| `+0x4EA` | `u16` | flags | bit `0x1`: the picture cell `+0x4E9` is still to be shown. The builder sets it with `+0x4E9` (`0x002BF587`-`0x002BF595`, `0x002BF617`-`0x002BF626`); the next tick (message 2) clears it and gives the window's first node that cell at its `+0x0A` and the cell's byte 7 at its `+0x39` (`0x002BF718`-`0x002BF74E`) |
| `+0x4F0` | `void*` | text | the help text shown, the creation record's `+0x10`, which `0x002BF4F0` copies from the block's `+0x10D0` (`0x002BF53B`): stored by the construct message (`0x002BF880`-`0x002BF887`) and by each new line (`0x002BFCE1`-`0x002BFCED`) |
| `+0x4F8` | `i16` | baseY | the window's y from its layout, kept by the construct message (`0x002BF808`-`0x002BF80F`), which then puts the window at this plus the rise or plus 0 (`0x004051D0`, `0x002BF826`-`0x002BF84E`); each tick moves the window to this plus `0x002BED00(HelpMessageMoveY)` when its y `+0x9A` differs (`0x002BF77A`-`0x002BF7BA`) |

A help line, `0x100` bytes, four at the window's `+0xD8`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0xC0` | `void*` | block | the help block, the creation record's first qword, stored by the construct message (`0x002BFA53`-`0x002BFA61`) |
| `+0xD8` | `void*` | text | the line's text, the creation record's `+0x10` (`0x002BFAC3`-`0x002BFAC7`), drawn by `0x002D8910` (`0x002BF93C`, `0x002BF969`, `0x002BF989`) |
| `+0xE0` | `void*` | font | the font the line is measured and drawn with, the creation record's `+0x18` (`0x002BFACE`-`0x002BFAD2`; measured by `0x0029CD90` at `0x002BFC25`); the fifth argument of each draw (`0x002BF933`, `0x002BF959`, `0x002BF97F`) |
| `+0xE8` | `i32` | loopWidth | the scroll's cycle: the text's width plus the width of the gap text `0x00916C28`, both from `0x0029CD90` (`0x002BFC6D`, `0x002BFCB7`), through the creation record's `+0x28` (`0x002BFAF8`-`0x002BFB04`); the offset wraps at it (`0x002BF9E2`) and the second copy is drawn at it less the offset (`0x002BF950`-`0x002BF975`) |
| `+0xEC` | `u32` | holdStart | the frame counter `0x0208F570` when the line was built (`0x002BFAEC`-`0x002BFAF2`): while it is not 0 the line is drawn once at x 0 (`0x002BF921`, `0x002BF97F`-`0x002BF99A`), and the tick sets it to 0 once more than 60 frames have passed (`0x002BFA08`-`0x002BFA15`) |
| `+0xF0` | `i32` | scroll | the scroll offset: 0 when built (`0x002BFB0A`); each tick of a scrolling line adds the frames since `+0xF8`, modulo `+0xE8` (`0x002BF9D8`-`0x002BF9E8`); the draw puts the text at x = -offset and again at `+0xE8` - offset (`0x002BF92A`-`0x002BF975`) |
| `+0xF4` | `u32` | flags | bit `0x1`: the text is wider than its box, the creation record's `+0x30` (`0x002BFC34`-`0x002BFC3D`, copied at `0x002BFAD9`-`0x002BFAE6`), so the line scrolls; bit `0x2`: set once the line has posted message 12 up the chain (`0x00275440`) on its first tick (`0x002BFA1F`-`0x002BFA47`); the window answers message 12 by closing its active line `+0x4E0` (`0x002BF6DA`-`0x002BF6FF`) |
| `+0xF8` | `u32` | lastStep | the frame counter at the last scroll step (`0x002BF9EE`-`0x002BF9F4`), and at every tick of the hold (`0x002BF9FC`-`0x002BFA02`); a counter below it counts as one frame (`0x002BF9C5`-`0x002BF9D6`) |

The host `0x002BE490` keeps the two windows `0x2B8` bytes apart. On its message 2, `0x002BE290` builds the target
information window¹ when bit `0x1` of `+0x57E` asks for it, in the free window that `0x002BEA40` returns:
`0x002BEA40` clears `+0x570`, starts closing each busy window whose `+0x280` bit `0x1` is clear, and returns a window with no
procedure. `0x002BE290` then closes the window at `+0x570` once its `+0x280` has bit `0x4` set and bit `0x1` clear, and clears
`+0x570` and bit `0x2` of `+0x57E`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0F30` |

</details>

`0x002C0F30(host, slot)` builds the `0x2B8`-byte window with the procedure `0x002C0870` through `0x00245000`, its creation
record holding the dword `+0x578` and bit `0x4` of `+0x57E`, runs `0x00246AC0` on it and keeps it at `+0x570`¹. With bit `0x2` of `+0x57E` set it sets bit `0x20` of the window's word `+0x280` and copies
the dword `+0x580` to the window's `+0x298` and the word `+0x57C` to its `+0x294`². It ends by
clearing bits `0x1` and `0x2` of `+0x57E`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0F49`-`0x002C0F9E` |
| ² | `0x002C0F97`-`0x002C0FD0` |
| ³ | `0x002C0FD7`-`0x002C0FDC` |

</details>

While `0x002BFD20` lays the target window out, `0x002C0760` hides six of its child widgets
and seven of its parts and sets its height from part 5, and `0x002C03A0` hides the child of part 12.

The window shows its key `+0x288`: a unit handle, or a party member type when `+0x280` bit `0x2` is set¹. Message 1 measures the box `+0x28C`-`+0x292` (x, y, width, height) from a scratch layout², and message 3 draws it as a soft-edged box³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BFF3D`-`0x002BFF8F` |
| ² | `0x002C0AD4`-`0x002C0B12` |
| ³ | `0x00392A00`, `0x002C08DA`-`0x002C0967` |

</details>

The window handles messages 1, 2, 3, 6 and 15 and passes every other one to `0x005C5230`¹.
Message 15 sets bit `0x1` of the word `+0x280`². Message 1 sets bit `0x2` of `+0x280` when the qword
`+0x10` of the message is not 0 and clears it otherwise, keeps the dword `+0x08` as the key `+0x288`, and lays itself
out with `0x002BEFB0(window, 0x16)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0889`-`0x002C08AF` |
| ² | `0x002C08B9` |
| ³ | `0x002C09F3`-`0x002C0A2E` |

</details>

Its y `+0x9A` becomes word `+0x06` of its record `+0x58` plus a rise: the value `0x01E0CE94` when `0x004051D0` answers 1
with a 0 in its output, and 0 otherwise¹. It then takes the layout `0x00916C58`²,
calls `0x00247930(window, 0xAA)` and `0x002BFD20(window, 1)`³. With bit `0x2` clear,
`0x00296280(key)` at 0 and `0x00273A00(key)` at 0, it calls `0x00296360(window + 0xC0, key)`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0A46`-`0x002C0A71` |
| ² | `0x00247570` |
| ³ | `0x002C0A63`-`0x002C0A95` |
| ⁴ | `0x002C0A9A`-`0x002C0ACF` |

</details>

The scratch layout is a `0xC0`-byte widget made with `0x00244F50(0xC0, 0x005C5230, 0)`, laid out with
`0x002BEFB0(widget, 0)` and released with `0x00245020`. The box is the qword at its `+0x98`, less the window's x `+0x98`
and y `+0x9A` as read before the rise is added¹. Message 3 draws it with
the four colours `0x002DD7E0(0x4C)` to `0x002DD7E0(0x4F)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0A33`-`0x002C0A3F`, `0x002C0AD4`-`0x002C0B12` |
| ² | `0x002C090C`-`0x002C095B` |

</details>

Message 2, each frame, calls `0x002BFD20(window, 0)` and works the same rise out. When the window's y differs from the
record's y plus the rise, and bit `0x1` of `+0x80` and bit `0x200` of `+0x40` are both clear, it moves there with
`0x002468A0(window, x, y, 1, 0x96)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C0971`-`0x002C09E9` |

</details>

The statuses take turns through the status cycle record at `+0x2A0` ([Party list](party-list.md)), stepped by
`0x00272F80(record, 30, 2, +0x29C, key)` on every layout pass¹; `+0x29C` is the frame counter
`0x0208F570` less 30, stored on activation, message 6², and the layout shows the status row at
`+0x2B0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C019D`-`0x002C01D6` |
| ² | `0x002C08C6`-`0x002C08CF` |
| ³ | `0x002C01DF`-`0x002C023B` |

</details>

The action id and focus handle the help block posts¹ land at `+0x294` and `+0x298` and set
`+0x280` bit `0x20`; nothing reads them, and every layout pass sets `+0x294` to `0xFFFF`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00290C80`, `0x00290C60` |
| ² | `0x002C01B1` |

</details>

### The party list

The party list `0x0029BE50` (`0xB68` bytes, at `[0x0209BE80] + 0x10F78`) draws one slot `0x0029A0A0` per member from the
0xC0-byte party status records ([Party member status record](../Characters-And-Objects/party-member-status-record.md)):

| Element | Drawn by | From |
|---|---|---|
| name | `0x00297F60` | `+0x10` |
| HP | `0x00297D10` | `+0x20` |
| HP gauge | `0x00297E10` | HP against the larger of HP and `+0x28` |
| max HP | `0x00297E70` | `+0x24` |
| MP | `0x0029A8E0` | `+0x2C` |
| MP bars | `0x0029A930` | `+0x38` over `+0x87` bars; the first `+0x86` bars pulse, with sound `0x48` or `0x49` when that count changes |

`0x00297E10(slot, HP, other)` answers 0 without touching the gauge when HP equals the slot's `+0xE0` and the other value
equals its `+0xE8`¹. Otherwise it takes the gauge node, qword `+0x30` of the slot's `+0x60`,
calls `0x0029F4B0(node, the larger of the two)` and `0x00225580(node, HP)`, and answers 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00297E18`-`0x00297E29` |
| ² | `0x00297E31`-`0x00297E5D` |

</details>

The battle menu highlights the acting member's slot¹ and clears it². `0x00296AF0` goes to the
clear itself for a member not in the party list³, and writes nothing when bit `0x8` of `+0xB4A`
is set and the member's row position equals `+0x15A`⁴; otherwise it stores the member's index
at `+0xB58` and sets bit `0x4` of `+0xB4A`⁵. How the rows are built
and animated, the rolling numbers, and the modes in which the rows become the target cursor are on
[Party list](party-list.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00296AF0` |
| ² | `0x00296B80` |
| ³ | `0x00296B09`-`0x00296B13` |
| ⁴ | `0x00296B20`-`0x00296B58` |
| ⁵ | `0x00296B5A`-`0x00296B66` |

</details>

The menu finds members through the party status records at `0x0035BB20(i)`, `0x0C0` bytes each, with the handle at
`+0x04`:

- `0x00273320(handle)` returns the member's position, or -1, and `0x002737B0(handle)` whether it is in the party.
- `0x00272EE0(handle)` returns the record's type `+0x60`, or 6 when no record of the first four has the handle.
- `0x00273460()` returns the handle of the first record with flag bit `0x4`, and `0x002734B0()` that record.
- `0x00273800(handle)` returns 1 when the member's record has flag bit `0x8` clear, that is, when it is in range.
- `0x0035BB20(i)` answers 0 for an index at or above the signed member count word `0x022C8064`, and `0x022C8080 + i x 0xC0`
  otherwise¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BB20`-`0x0035BB41` |

</details>

### The boss gauge

The boss gauge `0x00405310` (manager `0x00406A60`, `0x02B62D88`) draws up to two bars from the table at `0x02EC1380`, which
`0x0031B690` fills every frame with HP and MP. Only `0x00328FF0` registers a unit there, always as entry 0¹, with the class from the spawn row ([Battle unit construction](../Characters-And-Objects/battle-unit-construction.md)).
The style is one bar for class 1 or 2 and style 2 for class 3². `0x00405100` answers `0xFF` when `0x0031B690`
answers 0, and style 1 when it answers anything but 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0023AA04` |
| ² | `0x00405100` |

</details>

With an answer of 1 it reads the class of entry 0: 1 or 2 gives style 0, 3 gives style 2 and any other class `0xFF`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00405104`-`0x00405142` |

</details>

### Boss gauge bars

Each bar is a child `0x004061F0` of the gauge's window `[0x02B62D88] + 0xC0`, at `+0xC8` and `+0xD0`
(`0x00404D40(i)` returns bar `i`, 0 or 1). A bar carries the counter of the
[script gauges](script-gauges.md) (`+0xC0` mode, `+0xE0` maximum, `+0xE4` value, `0x00408140`, `0x00407240`).

- `0x00405770(gauge, style)` sets both bars up for a style from the pairs at `0x00D12190`: style 0 uses layout child 0
  and hides bar 1, styles 1 and 2 use children 2 and 3, style 3 children 1 and 2. It reads each value with
  `0x00404F50` (1000 when missing), sets the maximum¹ and redraws.
  - A child number of -1 in the pair leaves the bar without a child: its `+0xD0` is 0 and bit `0x10` of its `+0x130`
    is cleared². With a child³ the bit is set, bit `0x1` of the child's `+0x08` is
    cleared and its words `+0x4A` and `+0x48` go to the bar's `+0x16E` and `+0x170`⁴.
  - The style goes to the bar's byte `+0x134` and, at the end, to the gauge's byte `+0xC0`⁵.
  - With a child the value goes to `+0x174` and `+0xE4`, and `+0x118` is zeroed⁶. The redraw
    depends on the bar's mode `+0xC0`: `0x00407450` for 0, `0x00407720` for 1, and for 3 `0x00225580(child, v)`, v being the
    value less the maximum `+0xE0` when it is above it⁷. Without a child neither step runs
   ⁸.
- `0x00404F50(i, style, cells)` returns entry `i` of the value table `[0x02B62D88] + 0xE8` (count `+0xE3`, 0x18 bytes
  each). For style 2 it cuts entry 0 into 50 cells: `cells = current x 51 / max`, 51 counted as 50. Bar 0 then
  gets the part inside the current cell, bar 1 the cell count as a width `cells x 6 - 2` of 298.
  - For every other style it stores 0 at `cells` when that is not 0, and answers 0 with no manager or for an index at
    or above the count⁹. For style 2 it answers 0 with no manager, no entry or no
    table¹⁰. The division is done in floats, `(int)(current / max * 51.0)`, with a maximum of 0
    or less taken as 1 and a negative result as 0¹¹.
- `0x004060B0(bar, open, b)` does nothing while the bar's `+0x130` bit `0x1` is set. Otherwise it shows the bar
 ¹². With `open` it sets that bit, starts the 25-frame count `+0x17A`, keeps `b` at `+0x13A` and zeroes the
  50 cells `+0x13C`; a segmented bar (`+0x130` bit `0x100`) also plans a ramp of 50 cells over 25 frames. Without
  `open` it marks all 50 cells lit (9).
- `0x004058E0(bar, start)` runs the opening or closing each frame: the value widget grows by the square of the eased
  step¹³, or a segmented bar widens cell by cell¹⁴. When a closing run ends the bar is
  released¹⁵.
- `0x004068B0(bar, value)` takes a new value, ends a running ramp at it and sets the flash timer `+0x178`:
  - with `+0x130` bit `0x40` the timer is 40 when `+0x136` is 0, else 8 with cell `+0x137` of `+0x13C` set to 10;
  - with bit `0x80` it is 1 when `+0x136` is 0, else 8 with the cell before `+0x137` set to 1; bit `0x20` is set in
    both cases;
  - any other bar gets 1 frame for a rise; 40 for a drop, or 1 once the drops' total `+0x17C` passes 3,999 (each adds
    40 divided by its size, at least 1).
- `0x00406770(bar, on)` re-reads the value when shown, and `0x00406DD0(gauge, on)` records the state in `+0xC8` bit `0x20`
  and passes it to every shown bar (`+0x130` bit `0x10`).
  - `0x00406770` does nothing for a bar of 0. With `on` not 0 and the opening count `+0x17A` running it calls
    `0x004058E0(bar, 1)`¹⁶. With `on` at 0 it goes straight to the last step below¹⁷.
  - With `on` not 0 and the count at 0 it zeroes the flash timer `+0x178`, ends a ramp (`+0x118` not 0: `+0x114` takes
    it, `+0x124` takes `+0x120` plus `+0x11C`, `+0x128` becomes 1.0), clears bits `0xE0` of `+0x130`, and passes the
    value from `0x00404F50`, 0 when missing, to `+0x174` and `0x00408140`¹⁸.
  - For style 2 with `+0x136` equal to 1 it then sets each of the 50 cells `+0x13C` to 9 below the cell count `+0x137`
    and to 0 from it on¹⁹. In every case bit `0x20` of the bar's `+0xD8` is set to the low bit
    of `on`²⁰.
- `0x00405C20` draws a bar: the number²¹ and, for a segmented bar, up to 49 cell frames in batches of 16
 ²². A lit cell's state counts 1 to 8 while the first sprite fades out, then 9 to 17 while
  the second fades in, wrapping to 9²³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004073B0` |
| ² | `0x004057B0`-`0x004057D8` |
| ³ | `0x00394690` |
| ⁴ | `0x004057BA`-`0x0040580F` |
| ⁵ | `0x004057DF`, `0x004058BB` |
| ⁶ | `0x00405820`-`0x00405859` |
| ⁷ | `0x0040585F`-`0x00405894` |
| ⁸ | `0x004057E6`-`0x004057E9` |
| ⁹ | `0x00404F58`-`0x00404F7B`, `0x004050AF` |
| ¹⁰ | `0x00404F91`-`0x00404FB8` |
| ¹¹ | `0x00404FBE`-`0x00404FFC` |
| ¹² | `0x00246AD0` |
| ¹³ | `0x00248F40` |
| ¹⁴ | `0x004076B0` |
| ¹⁵ | `0x00245020` |
| ¹⁶ | `0x00406790`-`0x0040679F` |
| ¹⁷ | `0x0040678A` |
| ¹⁸ | `0x004067A9`-`0x00406831` |
| ¹⁹ | `0x00406836`-`0x0040687D` |
| ²⁰ | `0x00406889`-`0x00406896` |
| ²¹ | `0x0029E840` |
| ²² | `0x002D9DB0`, `0x002DAC70` |
| ²³ | `0x002D8D10` |

</details>

While the manager's `+0xC8` has bit `0x40` or `0x80` set (the manager `[0x02B62D88]` is loaded at `0x0040631A`, its
`+0xC8` read at `0x0040639D`), a bar skips the rest of its frame from `0x004063B8` on, unless it is closing: its
`+0x130` bit `0x8`, set only by `bossgaugeclose`¹, is tested at `0x004063AB`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00404EE2` |

</details>

The pause test comes after these steps, in order¹, so they run during a pause:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004062A0`-`0x00406397` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | the frame ends when `0x001EDEC0` returns 0 for the bar's `+0xB4` or the bar's `+0xD8` bit `0x20` is set; | `0x004062A0`-`0x004062BA` |
| 2 | for style 2 with `+0x136` clear, the style-2 maximum refresh: `0x004073B0` takes `+0x0C` of what `0x00404F50` returns for style 2 (below), and is skipped when that is null; | `0x004062C0`-`0x004062E9` |
| 3 | with a manager, the `0x00247870` call, told whether the manager's value count `+0xE3` is non-zero; the frame ends when it is zero; | `0x004062EE`-`0x00406314` |
| 4 | while the delay `+0x13A` is non-zero, it is counted down by one and the frame ends; | `0x00406321`-`0x00406340` |
| 5 | the frame ends when there is no manager or the manager has no window at `+0xC0`; | `0x00406341`-`0x00406354` |
| 6 | while bit `0x1` of the window's `+0x40` is clear: a non-zero 25-frame count `+0x17A` is copied into the flash timer `+0x178`, but the frame ends instead when the bar's `+0x130` bit `0x1` is set; a zero count ends the frame unless the bar is closing; | `0x0040637B`<br>`0x00406375`<br>`0x00406384`-`0x0040638B` |
| 7 | the frame ends when bit `0x1` of the bar's own `+0x40` is clear. | `0x00406391`-`0x00406397` |

The verbs reach the gauge through one-jump stubs:

| Verb or caller | Function | Effect |
|---|---|---|
| `bossgaugeopen` (`0x00349B60` → `0x003EC7F0`) | `0x00405270` | sets `+0xC8` bit `0x1`, unless bit `0x2` or `0x20` is set |
| `bossgaugeclose` (`0x00349F80` → `0x003EC7C0`) | `0x00404E10` | once (`+0xC2` bit `0x1`): turns the bars off (`0x00406DD0`), closes the window (`0x00244F00`) when a value is still above 0, or else releases each bar or marks it closing |
| HUD hide (`0x0035D0E0`) | `0x00405150` | closes the window (`0x00244DD0`) unless its `+0x40` bit `0x100000` is set, and sets `+0xC8` bit `0x4`; with no window, only when bit `0x1` is set |
| HUD show (`0x0035D1B0`) | `0x004052D0` | reopens it (`0x00246AD0`) when bit `0x4` is set |
| pause mask `0x0215F1B3` | `0x00404D70`, `0x00404DC0` | sets or clears `+0xC8` bit `0x80` ([Script gauges](script-gauges.md)) |

`0x00405270` and `0x00405150` do nothing while `0x02B62D88` is 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00405277`, `0x0040515B` |

</details>

### Overhead HP gauges

`0x002C7660` gives each unit a gauge kind, 0 for a party member, 1 or 2 for other units, and `0x002C8310` draws it when
the unit's byte `+0x17` bit `0x2` and the HUD's bit are set. The step is `min(HP, max) x 100 / max >> 2`, 0 to 25¹; it picks the frame `0x00916F08[step]` and a colour between the kind's `Min` and `Max` keys².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C8398`-`0x002C83A1` |
| ² | `0x002C5F90` |

</details>

`0x002C5F90(kind, step)` takes `t = (step + 1) / 26.0` and, for each of four channels, `min + (int)((max - min) * t)`.
The four minima are consecutive dwords, at `0x01E0CEF8` for kind 0, `0x01E0CED8` for kind 1 and `0x01E0CF18` for kind 2, and
the four maxima follow them at `+0x10`. The answer packs the channels with the first in the low byte and the fourth in
the high byte; any kind other than 0, 1 and 2, a negative one too, answers 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C5F90`-`0x002C6170`, `0x002C5FA6` |

</details>

`0x002C8310` itself, from its one call¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C7892` |

</details>

- draws nothing when its third argument is 0 or when `0x003F0040` gives it no sprite¹;
- takes the step as 0 when the maximum is 0 and counts an HP below 0 as 0²;
- reads frame `0x00916F08[step]` past the base frame of the sheet `0x0035D3D0` returns³ and hands
  the sprite, that frame, the third argument and the step's colour `0x002C5F90(kind, step)` to `0x002C69A0`
 ⁴;
- stores the four bytes of `0x002C5F90(kind, 0)` at the sprite's `+0x90`, `+0x94` and `+0x98`, and the fourth times
  the third argument, shifted right 7, at `+0x9C`, with 1 at `+0x80`⁵;
- submits the sprite with `0x003F1290`: to its fifth argument when the eighth is 1, otherwise to its fourth after
  `0x00202B10` moves the position at `+0x10` by the ninth and sets `+0x1C` to 1.0⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C8310`-`0x002C8314`, `0x002C833F`-`0x002C834A` |
| ² | `0x002C838C`-`0x002C8394` |
| ³ | `0x002C83A8`-`0x002C83D8` |
| ⁴ | `0x002C83E1`-`0x002C8422` |
| ⁵ | `0x002C8427`-`0x002C8488` |
| ⁶ | `0x002C8480`-`0x002C84BD` |

</details>

| Kind | Layout keys |
|---:|---|
| 0, party | `HpGaugeSide{Min,Max}_{R,G,B,A}` (`0x01E0CEF8`-`0x01E0CF14`) |
| `1` | `HpGaugeEnmey{Min,Max}_{R,G,B,A}` (`0x01E0CED8`-`0x01E0CEF4`) |
| `2` | `HpGaugeOther{Min,Max}_{R,G,B,A}` (`0x01E0CF18`-`0x01E0CF34`) |

### Layout keys

| Part | Keys |
|---|---|
| panel | `BattleMenuLRCursorMoveX` (`0x002776CB`) |
| list size | `BattleCommandGillTagOffset`, `BattleCommandNumTagWidth`, `BattleCommandScrollTableOffsetX`, `mBtlCommandScrollTableOffsetY`, `mCommandTitleFontHeight` (`0x0027DED0`) |
| list page | `mScrollListHeight` (`0x0027AE79`) |
| command rows | `mGambitPositionOffsetX/Y`, the ON/OFF mark on the Gambits row (`0x00276BE0`) |
| action rows | `BattleCommandNumPosX`, `BattleCommandMistPosX/Y`, `BattleMistCount0Offset`-`BattleMistCount3Offset`, `BattleMistIconWidth` (`0x0027CE70`) |
| help line | `HelpMessageMoveY`, `mHelpMessageFontCount` |
| boss gauge | `BossGaugeExColorR/G/B/A` (`0x0029EA58`-`0x0029EA6F`) |

The label widths come from a pre-pass, `0x00273E30`, which scene and action code runs¹ and which writes `0x022CA408`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00306760`, `0x00313550`, `0x00313840`, `0x00254A90` |

</details>

`0x00273E30` first zeroes its 16 words, one for each menu kind¹. It measures every label a menu
can hold with `0x0029CD00` and keeps the widest: a word is raised to a label's width plus the margin `0x01E0C360`, and in
the action menus plus `0x01E0C35C` and the number's or the Mist icon's room, `0x01E0C354` or `0x01E0C358`². For row `0xD` of the top menus the width of the wider of two sprites of `battle_4_c`, which
`0x00244170` answers, is added to the label's width before that³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00273E9E`-`0x00273EB5` |
| ² | `0x00274548`-`0x00274582` |
| ³ | `0x00244179`-`0x002441BD`, `0x00274305`-`0x00274315` |

</details>

An entry with flag bit `0x4` in the last pass also stores a word for its own menu kind, without a comparison and
without `0x01E0C360`: its width, plus `0x10`, plus the widest of the four labels `0x4A38`-`0x4A3B`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002743B0`-`0x0027440A` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u16` | id | class `0x15` row, or class `0x18` school when flags bit `0x4` is set |
| `+0x03` | `u8` | flags | bit `0x2` greyed, bit `0x4` school row, bit `0x8` greyed by `0x00318CD0` answer 2 |
| `+0x04` | `u8` | reason | refusal shown through `0x0027C150` |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u16` | id | action id (class `0x14`) |
| `+0x02` | `u16` | cost | MP, Mist charges or item count |
| `+0x04` | `u16` | flags | bit `0x1` greyed, bit `0x20` the `0x9B` row, mask `0x3C0` the targets; other bits below |
| `+0x06` | `u8` | reason | the reason `0x00317BC0` gives, or `0x2B` from the `0x0032A230` test |

The action arm answers -1 when `0x00322C50(0x15, kind, 0)` refuses the block's kind `+0x14`¹ and,
with a member, zeroes the block's `+0x4C`². An action of kind 9 is listed only in a kind 2
list, and with a member only when its id is one of the two the table `0x01EED160` gives for the unit's type, stats byte
`+0x04` from `0x1B` to `0x27`: 13 six-byte entries, type `0x1B` with `0xB6` and `0xB7` up to type `0x27` with `0xCE`
and `0xCF`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031ED58`-`0x0031ED7A` |
| ² | `0x0031ED87`, `0x0031EDD5` |
| ³ | `0x0031EDEF`-`0x0031EE47`, `0x0031EF0D`-`0x0031EF46` |

</details>

With a member, `0x00317BC0(id, unit, reason)` drops the row on 0 and, on 1 or 2, sets flags bit `0x1` and the reason
byte `+0x06`; ids `0x9B` and `0x113` skip that check¹. The rest comes from the action's dword
`+0x0C`²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031EFAF`-`0x0031EFF0` |
| ² | `0x0031EFF4`-`0x0031F0AF` |

</details>

- bits `0x60` set flags bit `0x10`;
- bit `0x20000000`: flags bit `0x8` when `0x002F9820(unit)` is not 0 and bit `0x2` otherwise; the cost `+0x02` is
  `0x002F95D0(unit, id)`; the block's `+0x4C` is 1, 4 or 2 for an answer of 0, 1 or 2 from `0x002FA140(unit, id)` and 0
  for any other;
- bit `0x80000000`: flags bit `0x4`, `+0x4C` = 3, and the cost is `0x00309EC0(0x003093B0(action), 0)`;
- bit `0x10`: flags bit `0x400`;
- bit `0x10000000` while `0x003135C0` answers 0: flags bit `0x800`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F157`-`0x0031F173` |

</details>

Every row gets all of `0x3C0`¹ and then loses bits by the same dword. For a party-side unit:
bit `0x4` clears `0x140` and, with bit `0x10000000`, `0x200` as well; bit `0x8` clears `0x80`; bits `0x3` clear `0x40`². For a unit with stats byte `+0x05` at 1: bits `0x7` clear `0x80` and bit `0x8` clears `0x140`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F0B9`-`0x0031F0BE` |
| ² | `0x0031F0DC`-`0x0031F120` |
| ³ | `0x0031F125`-`0x0031F152` |

</details>

Last, for a party-side unit, `0x0032A230(block +0x04, stats byte +0x04, out)` gives a record with up to seven action
words from `+0x02`, ended by `0xFFFF`, and a mask at `+0x10`. A 0 answer, or an id that is not among the words whose
mask bit is clear, greys the row: flags bit `0x1` with reason `0x2B`¹. A record pointer of 0
leaves the row as it is².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031F18D`-`0x0031F1FF` |
| ² | `0x0031F1B6`-`0x0031F1BE` |

</details>

### The list widget's page tasks

The list widget (`0x2DC0` bytes, procedure `0x002778C0`) keeps four `0x20`-byte page-task records at `+0x2D30`, each `{function, argument, previous, next}`, linked from `+0xE0`; the stepper `0x00274BD0` calls each record's function in turn and unlinks a record whose function answers 1.

The panel builds the list widget at its `+0x220`¹. `+0xE8`, set with `+0xE0` to record 0 (the
`+0x2D40` row below), is where the stepper resumes. Each message 2 runs the stepper once from `+0xE8` and keeps its
answer there²: for one record, or with `0xFF` while the current page's `+0x1528` has bit
`0x2000`. The stepper stops when it comes back to the first record it kept³, so with records
that answer 0 such a run calls each once.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00276DC0`-`0x00276DE6` |
| ² | `0x00278A4A`-`0x00278A9D` |
| ³ | `0x00274C10`-`0x00274C13` |

</details>

The stepper takes each next record from `+0x18`, or the head argument when that link is null¹,
and passes over a record whose function is null². The first record it kept is the first whose
function answers other than 1, or, when a record answering 1 is unlinked before that, the record that followed it³. It answers the record where it stopped⁴, or `first` when `n` is 0 or less⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00274C15`-`0x00274C1F` |
| ² | `0x00274C23`-`0x00274C26` |
| ³ | `0x00274C2D`-`0x00274C69` |
| ⁴ | `0x00274C7C` |
| ⁵ | `0x00274C99` |

</details>

On message 12, a Confirm (`0x8001`) runs it with `0xFF`¹ unless the panel's `+0x2FF0` bit `0x100` is set², and again after the classifier's `0x17` or `0x19` ([from a row to an action](#from-a-row-to-an-action));
both keep the answer in `+0xE8`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00278390` |
| ² | `0x0027830E` |
| ³ | `0x00278395`, `0x00278597` |

</details>

The four records' functions always answer 0¹, so the stepper unlinks none of them. Records 0
and 2 carry the low 32 bits of their page's address and records 1 and 3 carry 0²; the stepper
passes the dword³, and `0x0027D740` zero-extends it and uses it as the page⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027DBE8`, `0x005C5230` |
| ² | `0x0027797D`, `0x00277992` |
| ³ | `0x00274C28` |
| ⁴ | `0x0027D761` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x2D40` | `void*` | headPrev | the previous link of record 0 of the list widget's four 0x20-byte page-task records at +0x2D30 ({function, argument, previous, next}). Record 0 is the list head (+0xE0 and +0xE8 are set to +0x2D30 at 0x00277999, 0x002779A0), so nothing links before it: 0x00274BA0 sets the previous link of records 1-3 only (0x00274BC8, called for records 1, 2 and 3 at 0x002779C8). The stepper 0x00274BD0 reads it when record 0's function answers 1 and the record is unlinked (0x00274C3C) and sets it to 0 (0x00274C61); it stays 0 |
| `+0x2D48` | `void*` | headNext | the next link of record 0: 0x00274BA0 reads it to find the tail (0x00274BA0) and sets it to record 1 when it appends record 1 (0x00274BC4); the stepper 0x00274BD0 follows it (0x00274C15), relinks it past record 1 when record 1 is unlinked (0x00274C49) and sets it to 0 when record 0 is unlinked (0x00274C65). Record 0's function is the page rebuild 0x0027D740 for the child page at +0xF0 (0x0027795C, argument +0x2D38 at 0x0027795F); record 2's is the same for the page at +0x1710 (0x00277984, 0x00277977); records 1 and 3 hold the stub 0x005C5230 (0x0027796A, 0x0027798B) |

### The boss gauge manager

The manager is the `0xF0`-byte widget kept at `0x02B62D88` with procedure `0x00406A60` (The boss gauge above).

`BossGaugeManager` (`0xF0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x00406A60` |
| `+0xC0` | `void*` | window | the boss gauge window, the `0xD8`-byte widget with procedure `0x00405310` that the tick builds (`0x00244F50` at `0x00406C36`) and that stores itself here (`0x00405384`); the tick attaches it hidden (`0x00244960`) while the HUD is hidden and opens it otherwise (`0x00406C3B`-`0x00406C63`); `0x00404D40` returns its bars (`0x00404D4C`), and bossgaugeclose `0x00404E10`, the HUD hide `0x00405150`, the HUD show `0x004052D0`, `0x004060B0`, the bar `0x004061F0` and `0x00406DD0` reach the window through it; 0 at construction (`0x00406C8D`) |
| `+0xC8` | `u32` | flags | bit `0x1`: bossgaugeopen asked for the gauge (`0x00405270`), and the tick builds the window while it is set (`0x00406B52`); bit `0x2`: the window is open, set by the tick with bit `0x1` cleared (`0x00406C68`-`0x00406C74`), after which the tick only refreshes the value table (`0x004050C0`, `0x00406B44`); bit `0x4`: the HUD hid the window (`0x00405150`), taken back by the HUD show (`0x004052EC`, `0x00405301`); bits `0x2` and `0x4` are cleared when the window goes (`0x004056F2`). Bit `0x8`: skip the full-values test once (`0x00406BC2`-`0x00406BCA`). Bit `0x10`: 1 at construction (`0x10`, `0x00406CA5`); passed to the new window as its creation argument (`0x00406B85`-`0x00406B9D`) unless an entry's value is below its maximum (`0x00406BD2`-`0x00406C0E`). Bit `0x20`: the bars' state from `0x00406DD0` (`0x00406DE0`, `0x00406E0D`). Bit `0x80`: the script pause mask, set and cleared by `0x00404D70` and `0x00404DC0` (`0x00404D9C`-`0x00404DAB`, `0x00404DEC`-`0x00404DFB`); while bit `0x40` or `0x80` is set, a bar that is not closing skips its frame from `0x004063B8` on (`0x0040639D`-`0x004063B2`) |
| `+0xCC` | `u8[4]` | pad0CC | read and written by no function; nothing fixes its width |
| `+0xD0` | `void*` | layoutRecord | the gauge's layout record, `0x0051EDC0`(3) (`0x00406CAF`-`0x00406CB4`): its byte `+0x24` is the picture count and its `+0x28` the picture list the construct message loads (`0x00406CC9`-`0x00406CDF`) |
| `+0xD8` | `void*` | pictures | the array of `+0xE0` picture handles the construct message allocates (`0x00393590`, `0x00406CFA`) and fills, one load (`0x0024A440`) for each list entry of type 1 and 0 for the others (`0x00406D17`-`0x00406D54`); message 18 releases each (`0x0024A680`) and frees the array (`0x00406AA6`-`0x00406B04`) |
| `+0xE0` | `u8` | pictureCount | the number of pictures, byte `+0x24` of the layout record (`0x00406CDF`); bounds the load and release loops (`0x00406D01`, `0x00406D58`, `0x00406AB8`, `0x00406AE7`) |
| `+0xE1` | `u8` | style | the bar style `0x00405100` picks from the boss's class, `0xFF` for no gauge (`0x00406BBC`; The boss gauge above); the tick passes it to the window and builds no window for `0xFF` (`0x00406B70`, `0x00406C13`); 0 at construction (`0x00406CC2`) |
| `+0xE2` | `u8` | pad0E2 | read and written by no function; nothing fixes its width |
| `+0xE3` | `u8` | entryCount | the entries in the value table `+0xE8`, the count `0x0031B690` returns on each draw (`0x00406B27`-`0x00406B33`) and on `0x004050C0`'s refresh (`0x004050EA`); 0 at construction (`0x00406C9E`); bossgaugeclose `0x00404E10` (`0x00404E69`), `0x00404F50` (`0x00404F71`, `0x00404FA1`), the window `0x00405310` (`0x004055F3`), the bar `0x004061F0` (`0x004062FC`) and `0x00407D10` (`0x00407D75`) read it |
| `+0xE4` | `u8[4]` | pad0E4 | read and written by no function; nothing fixes its width |
| `+0xE8` | `void*` | valueTable | the boss value table, `0x18` bytes an entry ({..., value `+0x08`, maximum `+0x0C`, ...}), whose address `0x0031B690` stores here through its argument (`0x0031B6B5`, `0x0031B72D`); `0x00404F50` returns its entries (`0x00404F81`, `0x00404FAE`), the tick tests each value against its maximum (`0x00406BE1`), bossgaugeclose (`0x00404E76`) and `0x00407D10` (`0x00407D7D`) read it; 0 at construction (`0x00406C94`) |

`0x00393590(size)` allocates `size` bytes with `0x0036A100` between `0x0036C1D0(3, 0x12)` and `0x0036C140()` and returns the
block¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00393596`-`0x003935B4` |

</details>

The procedure `0x00406A60` handles messages 1, 2, 4 and 18 and passes every other one to `0x005C5230`¹. After the fields above, message 1 sets the manager's rectangle, dword `+0x98` to 0 and the
words `+0x9C` and `+0x9E` from `0x01E0C1D8` and `0x01E0C1DC`, and attaches the manager to the widget kept at `0x0208EA28`
with `0x00244960`². The picture list is read through `0x0020E600` of the layout record's dword
`+0x28` as `0x0C`-byte entries, the type at `+0x00` and the picture's id at `+0x08`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00406A7B`-`0x00406A9C` |
| ² | `0x00406D75`-`0x00406D9F` |
| ³ | `0x00406CC9`-`0x00406CD8`, `0x00406D17`-`0x00406D36` |

</details>

Message 2 builds the window with `0x00244F50(0xD8, 0x00405310, record)`. The record points to the manager, the layout
record `0x0051EDC0(3)` and the style, and carries the bit `0x10` value¹.
It builds no window while `0x02B62D88` is 0². Message 18 does nothing when the picture array
`+0xD8` is 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00406B5A`-`0x00406B9D`, `0x00406C1D`-`0x00406C36` |
| ² | `0x00406B96`-`0x00406BA2` |
| ³ | `0x00406AA6` |

</details>

</details>

## State

<details>
<summary>Show the state it keeps</summary>

For style 2 `0x00404F50` does not return a table entry: it copies value entry 0, the 24 bytes at `[[0x02B62D88] + 0xE8]`,
to `0x02B62D90`¹, rewrites its value and maximum for the bar asked, and returns `0x02B62D90`². The callers read `+0x08`, `+0x0C` and `+0x10` of the entry they get.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00405007`-`0x00405016` |
| ² | `0x004050A7` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02B62D90` | `u8[8]` | 0 | bytes `+0x00`-`+0x07` of that copy; no caller reads them | `0x00404F50` (`0x0040500A`) | no instruction |
| `0x02B62D98` | `i32` | 0 | `+0x08`, the value: for bar 0 the part inside the current cell, `(current x 51 - cells x max) / 51` rounded up (`0x00405023`-`0x00405054`); for bar 1 the width `cells x 6 - 2` (`0x0040508D`-`0x004050A1`) | `0x00404F50` (`0x0040500A`, `0x00405047`, `0x00405054`, `0x004050A1`) | through the returned address: `0x00405770` (`0x00405820`), `0x004061F0` (`0x00406479`, `0x004064A9`, `0x004064D9`), `0x00406770` (`0x00406817`), `0x00407D10` (`0x00407D98`) |
| `0x02B62D9C` | `i32` | 0 | `+0x0C`, the maximum: for bar 0 the maximum over 51 rounded up (`0x0040505A`-`0x00405086`), for bar 1 298 (`0x00405090`) | `0x00404F50` (`0x0040500A`, `0x00405072`, `0x00405086`, `0x00405090`) | through the returned address: `0x00405770` (`0x00405829`), `0x004061F0` (`0x004062E3`, `0x00406476`), `0x00407D10` (`0x00407D9C`) |
| `0x02B62DA0` | `u8[8]` | 0 | bytes `+0x10`-`+0x17` of the copy; the dword `+0x10` is read | `0x00404F50` (`0x00405016`) | through the returned address: `0x004061F0` (`0x004064A4`) |

The callers reach these cells only through the address `0x00404F50` returns, from its calls at `0x00405816`, `0x004062D9`,
`0x004063FA`, `0x004067C8` and `0x00407D8E`. No other instruction reaches them. `0x02B62D90` is taken only by `0x00404F50`, at
`0x0040507F` and `0x004050A7`.

The boss value table `0x02EC1380` holds two entries of `0x18` bytes: `+0x00` the unit's slot (`i32`), `+0x04` its
class (`u32`), then HP `+0x08`, max HP `+0x0C`, MP `+0x10` and max MP `+0x14`, each `i32` (`0x0031B690` sign-extends
MP and max MP from the stats record's `i16` words `+0x4C` and `+0x28`, `0x0031B6FD`-`0x0031B70F`).

The area-change step
`0x002342F0` resets both entries through `0x003221B0`¹: slot -1, every other word 0. `0x0031B690` walks the two
entries² and skips one whose class is 0. The one call of `0x00328FF0`, at `0x0023AA04`, registers
entry 0, and nothing else forms the table's address but the walker `0x0031B690` and the reset, so entry 1 keeps slot -1
and class 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00234428` |
| ² | `0x0031B6C0`-`0x0031B720` |

</details>

`0x0031B690(out)` first stores 0 at `out`¹. A unit `0x00236820` cannot find, or one with no stats `+0x698`,
sets its entry's class to 0². The answer is the index of the last entry it filled
plus 1, or 0, and only an answer other than 0 stores the table's address at `out`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031B6B5` |
| ² | `0x0031B6C0`-`0x0031B6DF`, `0x0031B714` |
| ³ | `0x0031B6E4`, `0x0031B722`-`0x0031B735` |

</details>

A class of 0 does not take an entry away: `0x00328FF0` stores nothing for class 0 with a slot of 0 or more¹. The entry goes when its unit's slot is empty, when a later boss takes its place, or at the
area change. The entry holds the slot number only, so a new unit in the same slot would be shown in the gauge.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00328FFE`-`0x00329005` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EC1388` | `i32` | 0 (zero-filled tail of `.data`) | entry 0's HP; the reset's 8-byte store also zeroes max HP `0x02EC138C` | `0x003221B0` (`0x003221E0`); `0x0031B690` (`0x0031B6E7`) on its first pass, past the class test | `0x004061F0` (`0x00406479`, `0x004064A9`) through the entry address `0x00404F50` returns |
| `0x02EC1390` | `i32` | 0 (zero-filled tail of `.data`) | entry 0's MP; the reset's 8-byte store also zeroes max MP `0x02EC1394` | `0x003221B0` (`0x003221E7`); `0x0031B690` (`0x0031B701`) on its first pass, past the class test | `0x004061F0` (`0x004064A4`, when the bar's flag `+0x130` bit `0x4` is set) through the entry address `0x00404F50` returns |
| `0x02EC1398` | `i32` | 0 (zero-filled tail of `.data`) | entry 1's unit slot; -1 after each reset | `0x003221B0` (`0x003221B9`, the 8-byte 0 over `0x02EC1398`-`0x02EC139F`; `0x003221D6`, -1) | `0x0031B690` (`0x0031B6C5`) on its second pass, only when entry 1's class `0x02EC139C` is not 0; it passes the slot to `0x00236820` |
| `0x02EC13A0` | `i32` | 0 (zero-filled tail of `.data`) | entry 1's HP; the reset's 8-byte store also zeroes max HP `0x02EC13A4` | `0x003221B0` (`0x003221EE`); `0x0031B690` (`0x0031B6E7`) on its second pass, past the class test | `0x004061F0` (`0x00406479`, `0x004064A9`) through the entry address `0x00404F50` returns |
| `0x02EC13A8` | `i32` | 0 (zero-filled tail of `.data`) | entry 1's MP; the reset's 8-byte store also zeroes max MP `0x02EC13AC` | `0x003221B0` (`0x003221F5`); `0x0031B690` (`0x0031B701`) on its second pass, past the same class test | `0x004061F0` (`0x004064A4`) through the entry address `0x00404F50` returns (`0x00404F88`-`0x00404F8C`), when the bar's flag `+0x130` bit `0x4` is set |

</details>

## Modding notes

- The top command list is the six pairs at `0x00D10650`, or at `0x00D10660` while bit `0x800` of `[0x02EBF190] + 4` is
  set; reordering a table reorders the menu, and the two tables hold the same pairs.
- A command's label and help are words `+2` and `+0` of its battle command row.
- A new refusal reason needs a row in `0x0027C150` to show text.

## Related

- [Command availability](../Battle-Actions/command-availability.md) - which commands and actions are offered.
- [Target selection](../Battle-Actions/target-selection.md) - the menu's target lists and their builder.
- [Action phases](../Battle-Actions/action-phases.md) - what happens after an action is issued.
- [Menus](menus.md) - the router ids that open the menu.
- [Gambits screen](gambit-screen.md) - the same on/off switch for a member's gambits.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 27 calls with 10 other topics</summary>

**Items, equipment, shops and licenses** (explained on [reward verbs](../Scripts-And-Script-Commands/reward-verbs.md), [stats](../Damage-And-Battle-Formulas/stats.md), [bazaar](../Items-Equipment-Shops-And-Licenses/bazaar.md), [item and ability ids](../Engine-Core/item-and-ability-ids.md), [party data](../Party/party-data.md), [party table](../Party/party-table.md), [battle verbs](../Scripts-And-Script-Commands/battle-verbs.md), [quickening and esper list](../Battle-Actions/quickening-and-esper-list.md), [command availability](../Battle-Actions/command-availability.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00236820`](../Items-Equipment-Shops-And-Licenses/equipping-an-item.md) (on equipping an item) | is called by | [`0x0031A300`](status-and-equip-screen.md) Battle stats: clear all equipment slots by mapped id (on status and equip screen) |
| [`0x00322C50`](../Engine-Core/item-and-ability-ids.md) Battle encoded id: is valid for class (on item and ability ids) | is called by | [`0x003096F0`](../Damage-And-Battle-Formulas/stats.md) Equipment: check matching secondary partner selected or owned (on stats)<br>[`0x0030B180`](../Items-Equipment-Shops-And-Licenses/bazaar.md) Battle id class d: reset purchased entry and nested prerequisite state (on bazaar)<br>[`0x0030B4B0`](../Engine-Core/item-and-ability-ids.md) (on item and ability ids)<br>[`0x0030B510`](../Battle-Actions/action-list.md) (on action list)<br>[`0x0030B570`](../Items-Equipment-Shops-And-Licenses/bazaar.md) Battle id class d: set runtime flag bit1 if supported (on bazaar)<br>[`0x0030B630`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar)<br>[`0x00317930`](../Items-Equipment-Shops-And-Licenses/equipping-an-item.md) Equipment: check item eligible for slot (on equipping an item)<br>[`0x0031A510`](../Items-Equipment-Shops-And-Licenses/equipment.md) Battle stats: set equipment slot by mapped id (on equipment)<br>[`0x00323910`](../Items-Equipment-Shops-And-Licenses/buying-a-license.md) Battle stats: set license node state and apply side effects (on buying a license)<br>[`0x00323C60`](../Items-Equipment-Shops-And-Licenses/equipping-an-item.md) Battle stats: has required license for equipment (on equipping an item)<br>[`0x00323D10`](../Items-Equipment-Shops-And-Licenses/licenses.md) Battle stats: check license node acquire reason (on licenses)<br>[`0x00323EC0`](../Battle-Actions/command-availability.md) Battle stats: has required license for action (on command availability) |
| [`0x00322C50`](../Engine-Core/item-and-ability-ids.md) Battle encoded id: is valid for class (on item and ability ids) | is also called by | [`0x00325F40`](../Items-Equipment-Shops-And-Licenses/inventory.md) Inventory derived index: update on presence transition (on inventory) |

**Random numbers** (explained on [loot drops](../Rewards-EXP-Gil-And-Loot/loot-drops.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002342F0`](../Enemy-Spawning/enemy-respawning.md) (on enemy respawning) | calls | [`0x00328D80`](../Random-Numbers/random-number-generators.md) (on random number generators) |

**Enemy spawning** (explained on [enemy respawning](../Enemy-Spawning/enemy-respawning.md), [battle units](../Characters-And-Objects/battle-units.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002342F0`](../Enemy-Spawning/enemy-respawning.md) (on enemy respawning) | calls | [`0x00233780`](../Enemy-Spawning/enemy-respawning.md) Spawn: swap or push banks (on enemy respawning)<br>[`0x00307090`](../Enemy-Spawning/enemy-respawning.md) Spawn group: reset lifecycle ledger (on enemy respawning) |
| [`0x00236820`](../Items-Equipment-Shops-And-Licenses/equipping-an-item.md) (on equipping an item) | is called by | [`0x00308D90`](../Enemy-Spawning/enemy-spawning.md) Spawn: count active cap tracked actors (on enemy spawning) |

**Status effects and KO** (explained on [battle units](../Characters-And-Objects/battle-units.md), [battle verbs](../Scripts-And-Script-Commands/battle-verbs.md), [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002342F0`](../Enemy-Spawning/enemy-respawning.md) (on enemy respawning) | calls | [`0x0030E990`](../Status-Effects-And-KO/status-changes.md) (on status changes) |
| [`0x00322C50`](../Engine-Core/item-and-ability-ids.md) Battle encoded id: is valid for class (on item and ability ids) | is called by | [`0x0030E130`](../Status-Effects-And-KO/battle-buffs.md) Battle stats: modify status layer state and process side effects (on battle buffs)<br>[`0x0030FED0`](../Items-Equipment-Shops-And-Licenses/equipping-an-item.md) Battle stats: recompute derived state and auto statuses (on equipping an item)<br>[`0x00310DB0`](../Battle-Actions/action-results.md) Battle unit: run periodic combat maintenance (on action results) |

**World, areas and travel** (explained on [force fight mode](../Engine-Core/force-fight-mode.md), [mpk map pack](../World-Areas-And-Travel/mpk-map-pack.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002342F0`](../Enemy-Spawning/enemy-respawning.md) (on enemy respawning) | is called by | [`0x00266D10`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x0024A680`](../Game-Files-And-Data-Tables/handbook-files.md) (on handbook files) | is called by | [`0x003C63A0`](../World-Areas-And-Travel/mpk-map-pack.md) (on mpk map pack) |

**Combat** (explained on [battle units](../Characters-And-Objects/battle-units.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00263E30`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) Actor work: get battle unit raw (on character se tables chse) | is called by | [`0x003206E0`](../Characters-And-Objects/battle-units.md) (on battle units) |

**Steam and achievements** (explained on [gil](../Rewards-EXP-Gil-And-Loot/gil.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00309EC0`](map-screens.md) (on map screens) | is called by | [`0x00315E90`](../Steam-And-Achievements/achievements.md) (on achievements) |

**Story, events and hunts** (explained on [identifier spaces](../Engine-Core/identifier-spaces.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00254560`](widgets.md) (on widgets) | calls | [`0x0032A8A0`](../World-Areas-And-Travel/zone-asset-list.md) Persistent flag: query primary or authored threshold gate (on zone asset list) |

</details>
