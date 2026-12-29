[Home](../../README.md) / [Menus and HUD](README.md) / Gambits screen

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Gambits screen: the three gambit sets, switching lines on and off, moving them, choosing conditions and actions, and the save to the character | system | Menus and HUD | Menu screens | How the Gambits screen opens from the menu or a script, its three editor panes and the rows they show, changing set and character, the ON/OFF switch, picking a line up to move it, clearing a line, the condition and action lists with their pages and refusals, the save that copies every edit into the character's selected set and rebuilds its gambit orders at once, and the script restore and tutorial steering. | 0x00568B30, 0x005691E0, 0x00567D80, 0x00567F90, 0x0056B4D0, 0x0056AC50, 0x00569F90, 0x003282D0 |

## What the player sees

- Gambits shows one character's gambit set: a header row that turns the character's gambits on or off, and one row per
  gambit slot with an ON/OFF switch, a condition and an action.
- The set and the character can be changed without leaving the screen; the sets slide in from the side.
- Choosing a condition or action opens a paged list; locked entries show as a placeholder, and a choice that does not
  fit is refused with a message such as "You do not have the license for this action."
- Every change is kept at once; there is no confirm on leaving. Only a scripted lesson can bring back the set from
  before it when the screen closes.

Every change is copied straight into the character's selected gambit set in the party data, and the game then rebuilds
that character's gambit orders from the lines that are on and filled. The condition and action lists come from the
game's condition and action tables. An action that has a license needs it before it can be chosen; items need none.

## How it works

### Opening

The main menu's Gambits entry (`menu_command.bin` `0x4B9`, `0x0028224D`-`0x00282264`) and the script menu request `0x40`
([Menus](menus.md), host `0x002D70F0`, `0x002D726B`) both call `0x00568B30`. It creates three editors `0x005691E0`¹, one for each pane: the centre pane and the two off-screen panes that slide in when the set changes. Each
pane shows the member's selected set (`0x00327C40`, set index at `[0x02EBF190] + 0x7370 + member x 4`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00568B80` |

</details>

`0x00568B30(a, b)` creates nothing while `[0x0209AC30] + 0x160` is non-zero¹; otherwise each
editor is a `0x368`-byte widget from `0x00244F50` whose create record holds 0, a and b².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00568B4A`-`0x00568B52` |
| ² | `0x00568B54`-`0x00568B90` |

</details>

### Rows

`0x00567B60` fills the rows:

| Row | Shows |
|---|---|
| `0` | the character's name; its switch is bit `0x4` of the party record (`0x00309B40`) |
| 1 to the slot count | one gambit line: condition and action names, "-" (`0x3EB`) when empty, and ON or OFF from the set's mask |

`0x00311AF0(index, on)` and `0x00309B40(index)` take a party record index, not a unit: both resolve it with `0x00320A40`,
which compares the index's low byte unsigned and answers the record at `[0x02EBF190] + 8 + index * 0x1C8` for 0 to
`0x27` and null for `0x28` to `0xFF`¹. `0x00311AF0` sets bit `0x4` of the record's first dword
when `on` is non-zero and clears it when `on` is 0, and writes nothing else; for a null record it does nothing². `0x00309B40` answers that bit, or 0 for a null record³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00320A40`-`0x00320A60` |
| ² | `0x00311B00`-`0x00311B0F` |
| ³ | `0x00309B4C`-`0x00309B58` |

</details>

The slot count is the set's byte `+0x32` ([Gambits](../Enemy-AI-And-Gambits/gambits.md)); the script verb
`setgambit_slotmax` adds to it for all three sets, between 0 and 12¹. A line is coloured one way for a Foe
condition and another for Ally or Self², or greyed when it is off or has no condition or no
action³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00327930` |
| ² | `0x0031D0D2`, `0x01EED270` |
| ³ | `0x00567CA3`-`0x00567CAE`, `0x00568BB0` |

</details>

### Columns and help

Left and right move between the switch, the condition and the action on a line row¹. The help
line follows the column²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00569C4B`-`0x00569C96` |
| ² | `0x00569E6D` |

</details>

| Where | Help (`help_menu.bin`) |
|---|---|
| header row | "Toggle gambits ON/OFF." (`0xCF2`) |
| switch | "Toggle slot ON/OFF. (Can be cleared using ...)" (`0xCF1`) |
| condition | "Change the conditions under which an action is performed. ..." (`0xCEE`) |
| action | "Change which action is performed. ..." (`0xCEF`) |

`0x005678C0(column)` gives the help kind of a column from `0x00D234F8`: no kind, 4 and 5 for columns 0 to 2, and 8 or 9 for
column 3, by the language test `0x00254A10`¹. `0x00568AA0` paints a line's number in
two digits², nudging the second label for numbers below 10 unless `0x00254A10` is true.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00569CB8`, `0x00569D87`, `0x00569DA8` |
| ² | `0x0029F6E0` |

</details>

### Changing set and character

Bit `0x200` of the pressed or repeat word (`0x02F97392`, `0x02F97394`; R2 in the [Controls](../Controls-And-Input/controls.md) order) moves to the next of the
three sets and bit `0x100` (L2) to the previous one¹. The three panes slide by `0x780`²,
the pane pointers rotate and the new centre reloads³, with sound `0x51`. Held R1 and L1 step to the next or
previous party member⁴. Each member's cursor row and column are kept⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00569AF1`, `0x005699F0` |
| ² | `0x002468A0` |
| ³ | `0x0056A010` |
| ⁴ | `0x00568280`, `0x00567990` |
| ⁵ | `0x00569938`-`0x00569953` |

</details>

### Confirming a row

The line list posts confirm (`0x8001`), cancel (`0x8002`), clear (`0x8003`) and end-of-move (`0x8004`) to the editor,
in the convention of [Dialogs](dialogs.md). Confirm runs `0x00567D80`, which sets the list's sound byte `+0xFC` to 0xFF
and stops when `0x00368240()` is 1, and otherwise:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | On the header row it flips the character's gambits on or off, sound `0x12` or `0x13`. | `0x00311AF0`, `0x00567DDD` |
| 2 | On a condition or action it sets `[0x02CA9700] + 0x360` to 1 and, when `0x00264150()` is 0, opens the condition or action list. | `0x0056B350` |
| 3 | On a switch it picks the line up for moving when no line is held: bit `0x1` of `+0x340` of the editor that `0x02CA96E0` holds for `+0x35C` is clear. | `0x005687F0`<br>`0x00567E7F`-`0x00567E98`, `0x00567F68` |
| 4 | On the same switch again it turns the line on or off and saves; a line that lacks its condition or its action cannot be turned on (sound 5, `0x00567ECC`-`0x00567EDB`, `0x00567F2E`). |   |
| 5 | On another row's switch it moves the line there and saves, with sound `0x37`. | `0x00567F90`<br>`0x00567F4A` |

A move is an insertion: the lines between the old and new row shift one place, and the moved line takes the new row.
While a line is held, `0x00568FE0` slides each line between the two rows by 4 a frame, and the editor's tick `0x005678F0`
eases the scroll `+0x343`¹ and pulses the held line through `0x005682C0`: its level `+0x350` swings between
`0x80` and `0xFF` by `0x20` a frame, and fades by 16 a frame once nothing is held.
Cancel while a line is picked up returns it; cancel otherwise saves and closes all three editors².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00248F40` |
| ² | `0x005679D0` |

</details>

At confirm's step 4 a line turned on plays `0x29` and one turned off `0x5E`; either way it sets or clears bit value
`1 << (row - 1)` of the mask `+0x124`, saves through `0x00569F90` and keeps the frame counter at `+0x344`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00567EE1`-`0x00567F25` |

</details>

Before any of its steps, while `0x00368240()`, the hand cursor's byte `0x022CBE62`, answers 1, confirm sets the list's
sound `+0xFC` to `0xFF` and returns¹. The header row also clears `+0x353`². Every
other row first sets the sound `+0xFC` to 0³ before the column is read.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00567DA5`-`0x00567DBE` |
| ² | `0x00567DC7` |
| ³ | `0x00567E07` |

</details>

On a condition or action, confirm then sets `[0x02CA9700] + 0x360` to 1 and opens no list while `0x00264150` answers
non-zero (the byte `0x0209A2A9`); another column stores nothing further¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00567E0E`-`0x00567E78` |

</details>

After step 4, the refused turn-on and step 5, `0x00567F90` runs and `0x005680E0` ends the hold, clearing bit `0x1`
of `+0x340` and setting `+0x341` to `0xFF`¹. `0x00567F90` takes the
held row `+0x341` as the old row and the list's cursor, `(+0xF2 + +0xF4) x +0xEC + +0xEE + +0xED`, as the new one². It moves the 32-byte rows from `+0x160`, then copies every line into the set and saves
through `0x003282C0` as `0x00569F90` does³; with the two rows equal it moves nothing.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00567F51`-`0x00567F5C`, `0x005681C4`-`0x005681CD` |
| ² | `0x00567FA0`-`0x00567FD5` |
| ³ | `0x00567FEB`-`0x005680D7` |

</details>

### Clearing a line

Clear (`0x8003`, `0x00569E06`) runs `0x0056A1D0(editor, -1, row)`: it empties both the condition and the action, turns the
line off and saves, with sound `0x19`. The header row cannot be cleared.

### The condition and action lists

`0x0056B350` opens the list `0x0056B4D0` and slides the editor aside by `GambitTargetListMoveX` or `GambitActionListMoveX`¹. The help line shows the highlighted entry's own help text (the list's `0x8000` arm,
`0x00291D80`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F2CB10`, `0x01F2CB14` |

</details>

| List | Built from | Pages |
|---|---|---|
| conditions | `0x0031EB20` kind `0x23`, grid from condition row `+0x16`/`+0x17` (`0x00238880`) | 15 of up to 17 |
| actions | `0x0031EB20` kind `0x22`, grid from action row `+0x38`/`+0x39` (`0x00237FC0`) | 11 of up to 17; page 0 holds only Attack |

L1 and R1, or left and right, turn the page¹, and the tabs are coloured by target or command
class². An entry not yet owned is listed as the placeholder `0x4C7`, with "Select conditions for an
action." (`0xCD8`) or "Select action to be performed." (`0xCD7`) as its help, and cannot be picked³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056AAC0`, `0x0056AD50` |
| ² | `0x0056ADA0` |
| ³ | `0x0056BC70`, `0x0056A890` |

</details>

The pages are built by `0x0056B100` (conditions, the page count from `0x00327BD0`) and `0x0056AE80` (actions, `0x00327BB0`),
eight bytes a page from `+0x300`, from the run state of `0x0056A3D0` and the tab colouring of `0x0056ADA0`:

- each page's entries come from `0x0031EB20`; a page with no entries, or whose entries all have state `0x0F`, gets colour
  `0x87` and is disabled (state 2 for conditions, 3 for actions);
- a condition page is coloured by the target class `+0x38` of its entries' class `0xB` record: 1 `0x85`, 2 `0x86`,
  3 `0x84`; an action page by the class 1 record its item names (`0x0035D330(0x14)` `+0x2C`): 5 `0x8B`, 8 `0x89`,
  9 `0x8A`, else `0x88`;
- the page and row of the line's current entry go to `+0x595` and `+0x599`/`+0x59A` (page 0, row 0 when absent), and an
  entry equal to the argument with state 0 returns 1 and stores its page and row at the editor's `+0x334`/`+0x335`.
- `0x0056B4D0` keeps the shown row at `+0x599` and the row it was asked for at `+0x59A`, both signed bytes. With bit `0x1` of
  `+0x5A0` set it writes the new row to both and clears the bit¹; otherwise it copies `+0x59A`
  back to `+0x599`².
- A row past the page's last, its row count `+2` less 1 compared as signed numbers, sets `+0x599` to that last row while `+0x59A` keeps the row asked for³, so the cursor returns to it on a longer page.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056B921`-`0x0056B93A` |
| ² | `0x0056B94F`-`0x0056B95E` |
| ³ | `0x0056B940`-`0x0056B94D`, `0x0056B964`-`0x0056B981` |

</details>

Each page has an eight-byte record from `+0x300`: the colour word `+0`, the entry count `+2` that `0x0031EB20` answers,
the state word `+4`, the byte `+6` = `0xFF` and the page number `+7`. The condition builder starts a record at colour
0 and state 0, the action builder at colour `0x88` and state 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056B1B0`-`0x0056B1F9`, `0x0056AF40`-`0x0056AF8C` |

</details>

Each builder first sets the row bytes `+0x599` and `+0x59A` to -1 and `+0x595` to 0, takes the page count `+0x596`
from `0x00327BD0` or `0x00327BB0`, and stores the byte `0x0208D311`¹ or `0x0208D301`² in `+0x597`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00327BC0` |
| ² | `0x00327BA0` |
| ³ | `0x0056B15D`-`0x0056B180`, `0x0056AED3`-`0x0056AEF6` |

</details>

The rows use painters at `+0x120`: `0x0056BBD0` for a condition (the name, in colour 2 when its state byte is not 0)
and `0x0056A780` for an action, which adds the icon frame and, when its byte `+0x11` is set, the number `+0x0C` with text
`0x465F`¹; the frame is hidden for an empty entry, id `0x96`, or state `0x0F`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029FF60` |

</details>

### The row cache

The list¹ is a `0x5A8`-byte widget that `0x0056B350` builds². It keeps the shown
page's rows in a cache of 17 rows of `0x20` bytes, rows 0 to 16, at `+0xE0`-`+0x2FF`; the page records follow at
`+0x300`. A page is loaded by `0x0056BC70(list, page)` for conditions and `0x0056A890(list, page)` for actions:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056B4D0` |
| ² | `0x0056B3B4`-`0x0056B3C5` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | They zero the 17 rows (`0x220` bytes) and set each row's id to `0xFFFF`. | `0x0056BCA4`-`0x0056BCFB`, `0x0056A8C4`-`0x0056A91C` |
| 2 | They ask `0x0031EB20` for the page's entries into a 512-entry buffer on the stack. The enumerator stops at 512 entries and at the first id the validator refuses. | `0x0056BD28`, `0x0056A949`<br>`0x0031F9E0`, `0x0031FAD0` |
| 3 | They write one row per entry, for every entry returned, with no bound at 17. | `0x0056BD50`-`0x0056BDBE`, `0x0056A970`-`0x0056AA25` |
| 4 | They give the list widget the count, 1 for a count of 0, so it scrolls over every row; a negative answer of `0x0031EB20` (−1 for a page at or past the page count, −2 for a unit byte above `0x27`) is passed on as it is. | `0x002D48C0`; `0x0056BDC8`-`0x0056BDDE`, `0x0056AA2B`-`0x0056AA49` |
| 5 | When the shown row `+0x599` is not `0xFF`, they put the list's cursor on that row with `0x002D4650(widget, row)`. | `0x0056BDE3`-`0x0056BE21`, `0x0056AA4E`-`0x0056AA94` |

`GambitListRow` (`0x20` bytes, offsets from the start of the [list+0xE0]+i*0x20):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | name | the entry's name (`0x002B58B0`), or text `0x4C7` for an entry not yet owned |
| `+0x08` | `u16` | id | the condition or action id; `0xFFFF` for an empty row |
| `+0x0A` | `u8` | icon | the condition row's `+0x2C`; for an action, `+0x2C` of the item record its `+0x2C` names, 0 when that is `0xFFFF` |
| `+0x0B` | `u8` | pad0B | 0; the fillers do not write it |
| `+0x0C` | `u16` | number | the count shown with text `0x465F`, for an action whose item record (its own record when it names no item) has kind 5 at `+0x00` (that record's `+0x24`) or 8 (the action's `+0x24`) (`0x0056A9AA`-`0x0056AA17`) |
| `+0x0E` | `u8[2]` | pad0E | 0; the fillers do not write them |
| `+0x10` | `u8` | state | the enumerator's state for the entry; `0x0F` for one not yet owned |
| `+0x11` | `u8` | hasNumber | 1 when `+0x0C` is shown |
| `+0x12` | `u8` | flag12 | written 0 by both fillers; read by the list at `0x0056BB46` |
| `+0x13` | `u8[5]` | pad13 | 0; the fillers do not write them |
| `+0x18` | `void*` | help | the entry's help text, or `0xCD8` or `0xCD7` for one not yet owned |

Four functions read the rows, each at `(row + 7) x 0x20` from the list, which is `+0xE0` for row 0: the
condition painter `0x0056BBD0`¹, the action painter `0x0056A780`², the list's own messages
`0x0056B4D0` for the cursor's row (`0x0056BA4A`; confirm hands it to `0x0056AC50`), and `0x00568460`³, which
measures a row's name for the lesson steering of `0x0056BE40` and `0x00510B80`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056BBE9` |
| ² | `0x0056A799` |
| ³ | `0x005684C7` |

</details>

A page of more than 17 entries is written past the cache: row 17 lands on the page records at `+0x300`-`+0x31F`, and
each further row 32 bytes on, through the list's own fields up to `+0x59F` (row 37). Row 38 and later run past the
`0x5A8`-byte widget. The number of entries on a page is the grid's rows per page, `[0x0208D311]` for conditions and
`[0x0208D301]` for actions: one more than the highest page position in the table, condition row `+0x17`¹ or action
row `+0x39`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00238903`-`0x0023892D` |
| ² | `0x00238043`-`0x0023806D` |

</details>

`0x005678A0` re-attaches the member-scoped pane `[0x02CA96D8]`¹ to the root `[0x0208EA28]`² for the
two openers³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005677A0` |
| ² | `0x00246AD0` |
| ³ | `0x00282286`, `0x002D7270` |

</details>

### Refusals

Confirming an entry runs `0x0056AC50`. An entry whose state is not 0 is refused, and its message shows for 180 frames:

| State | List | Message (`help_menu.bin`) |
|---|---|---|
| `0x10` | actions | "You do not have the license for this action." (`0xCF0`, licence test `0x00323EC0`) |
| `0x21`-`0x23` | actions | "This action cannot be performed on a foe." / "...on an ally." / "...on the user." (`0xC75`-`0xC77`) |
| `0x1D`-`0x1F` | conditions | "The selected action cannot target a foe." / "...an ally." / "...the user." (`0xC78`-`0xC7A`) |

The target states come from `0x00327A10(action, condition)`: the condition's target, Foe, Ally or Self, must be allowed
by the action row's `+0x0C` (`8` for Foe, `4` for Ally, `1` or `4` for Self). An accepted entry is written into the
line¹ and saved, and the list closes after 32 frames.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056A1D0` |

</details>

With bit `0x4` of the list's `+0x5A0` set, `0x0056AC50` takes only the entry whose id equals `+0x59C`; any other
entry, and every entry while `+0x59C` is `0xFFFF`, answers 0 with no message¹. The list
kind `+0x588` is 1 for conditions².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056AC5A`-`0x0056AC7E` |
| ² | `0x0056AC80` |

</details>

A state not in the table answers 0 with no message¹. `0x002F9860` returns a missing text as the empty
string `0x01CEB638`², so the null test at `0x0056ACB4` does not stop the calls below and the empty text is
shown. The message is timed by `+0x580` = 180 and shown through
`0x00291D80` and `0x00291D70(1)`³. An entry with state 0 goes to `0x0056A1D0` with the list's
`+0xC8` and `+0xD0`, the kind, -1 and the entry's id, and its answer is returned⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056ACD7` |
| ² | `0x002F987E` |
| ³ | `0x0056ACBB`-`0x0056ACD2` |
| ⁴ | `0x0056AD1A`-`0x0056AD3A` |

</details>

### The save

Every edit saves at once. `0x00569F90` copies the rows into the editor's copy of the set and jumps to `0x003282C0`; a move
ends in the same jump¹. For each of the set's slot count `+0x126` lines it copies row i + 1's
condition `+0x190 + 0x20 x i` and action `+0x192 + 0x20 x i` into the copy at `+0xF4` and sets bit value `1 << i`
of the mask `+0x124` when the row's switch `+0x194 + 0x20 x i` is non-zero, else clears it; the member is the byte
`+0xF0`². `0x003282C0` jumps to `0x003282D0(member, set)`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005680D7` |
| ² | `0x00569F90`-`0x0056A002` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | picks the member's selected set at `[0x02EBF190] + 0x5B10 + (member x 3 + selected) x 0x34`; for a member above `0x27` the set address and the record are 0; | `0x0032830A`-`0x00328324`<br>`0x003282E4`-`0x003282E9`, `0x00328300`-`0x00328304` |
| 2 | copies the 0x34-byte set into it; | `0x00328327`-`0x00328347` |
| 3 | calls `0x00328140` with the member's record `[0x02EBF190] + 8 + member x 0x1C8`, which rebuilds the member's gambit orders at `0x02089378`, one 24-byte order per line that is on and filled ([Gambits](../Enemy-AI-And-Gambits/gambits.md)), and returns 1. | `0x003282EE`-`0x003282FD`, `0x0032834A`<br>`0x0032834F` |

These are the only calls to `0x003282C0`, `0x003282D0` and `0x00328140` in the image.

### Script restore and steering

When the editor finishes loading it keeps a copy of the set¹. On close it writes that copy back only when
`[0x0209AC30] + 0xDEB` is set², which the script verb `fsmenu_registrestore` sets³ and `0x002D6F90` clears. So a scripted lesson can put the set back as it was, while ordinary use keeps every
edit.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056955F` |
| ² | `0x00569242`-`0x00569259` |
| ³ | `0x00511AA0`, `0x002D7D40` |

</details>

The verbs `fsmenu_changechip`, `fsmenu_movechip`, `fsmenu_movelist` and `fsmenu_registopenchip` steer the cursor for a
lesson: the editor's state machine `0x0056A3D0` and the list's `0x0056BE40` allow only the input that moves toward the
target row, page and entry, then only confirm¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002D66A0` |

</details>

Their step delay is the byte `fsmenu_setrepeat` sets. `fsmenu_changechip`¹ calls `0x00567AE0`²,
which stores `0x002D6680`'s answer at the editor's `+0x33A`³. The state machine loads it into the countdown
`+0x333`⁴ and counts it down⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00511B70` |
| ² | `0x00511BAF` |
| ³ | `0x00567B4C` |
| ⁴ | `0x0056A61A`-`0x0056A621`, `0x0056A63F`-`0x0056A646` |
| ⁵ | `0x0056A576` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

### The member pane

The member-scoped pane is the `0xD0`-byte widget kept at `0x02CA96D8` with procedure `0x005677A0`.

`GambitMemberPane` (`0xD0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x005677A0` |
| `+0xC0` | `u32` | recordWord60 | the word at `+0x60` of the record `0x00282DF0` returns for the id at `[[0x0209AC30]+0xDE0]`, sign-extended, stored by `0x0056C3A0` (`0x0056C3C1`); the pane procedure calls `0x0056C3A0` at `0x005677E3` and, while `0x02CA9700` is not null, at `0x005677FE` |
| `+0xC4` | `u32` | tableDword7370 | the dword at `[0x02EBF190]` plus `0x7370` plus 4 for each unit of `recordWord60`, stored by `0x0056C3A0` (`0x0056C3D9`). `0x0056C3A0` then sets bit `0x1`, the shown bit, of layout items 0, 2 and 4 and clears it on items 1, 3 and 5 (`0x0056C3DF`-`0x0056C41E`), reads the dword back (`0x0056C422`) and, for 0, sets the bit on item 1 and clears it on item 0 (`0x0056C472`-`0x0056C485`); for 1, sets it on item 3 and clears it on item 2 (`0x0056C454`-`0x0056C468`); for 2, sets it on item 5 and clears it on item 4 (`0x0056C436`-`0x0056C44A`); any other value changes nothing more (`0x0056C434`) |
| `+0xC8` | `u32` | items67Shown | bit `0x1` is copied into bit `0x1`, the shown bit, of layout items 6 and 7 of the pane each tick while the gambit screen exists (`0x00567817`, `0x0056782E`); the construct message sets 1 (`0x0056785F`); the gambit screen's `0x0056B4D0` sets it to 1 in one arm (`0x0056B557`) and to 0 in another (`0x0056B58D`) |
| `+0xCC` | `u8[4]` | pad0CC | read and written by no function; nothing fixes its width |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| | |
|---|---|
| condition list | 15 pages of up to 17, 255 conditions placed |
| action list | 11 pages: 1, 17, 17, 17, 17, 13, 17, 17, 17, 17 and 7 actions |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

### The pane pointers

The three editors keep themselves in `0x02CA96E0` + 8 × slot, slot 0-2 at `+0x35C`¹, and the
three pane roles in `0x02CA96F8` (left, the previous set), `0x02CA9700` (centre) and `0x02CA9708` (right, the next set):

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005692CD`-`0x005692EB` |

</details>

- On message 1 the editor whose slot is the member's selected set takes the centre with layout record 6¹,
  slot = set + 1 modulo 3 the right with record 8 (`slot == (set + 4) % 3`, `lea ecx, [r9 + 4]` at `0x00569324`),
  and slot = set + 2 modulo 3 the left with record 7 (`slot == (set + 2) % 3` at `0x00569366`; `0x005692EF`-`0x005693A6`).
- On L2 the centre and left panes slide right by `0x780` and the right pane jumps left by `0xF00`; on R2 the mirror.
  The roles then rotate².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005692F6` |
| ² | `0x005699F0`-`0x00569BED` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02CA9708` | `void*` | 0 | the right pane's editor, the one showing the next set, which R2 brings in | `0x005691E0`: message 1 (`0x0056934E`); L2, the old centre (`0x00569AD9`); R2, the old left pane (`0x00569BD9`); message 18, 0 when the closing editor's slot is 2, through `0x02CA96F8` + 8 × slot (`0x00569293`) | `0x005691E0`: `0x005698C8` (kept in `r13` for the slides at `0x00569A88` and `0x00569B5B`), `0x00569AA1`, `0x00569ACB`, `0x00569B7A`, `0x00569BBF` |

### The silhouette

The character silhouette `0x002CF440`, built by `0x002CF3E0` under the editor, draws the picture loader's two pictures at
its `+0xF0` and `+0xF8` (`[0x0209AC30] + 0x308`), one above the other:

- On message 1 it scales its four sizes by the whole-number quotient of `SilhouetteWidth`, `[0x01E0CF54] / [0x01E0CF58]`
  (`0x01E0CF54`, 640 in `UISize.json`, over the upper width, a signed 32-bit divide: `idiv ecx`, `0x002CF660`-`0x002CF66F`),
  and stores the factor as a float¹; each size becomes `(int)(size × factor)` (`mulss`, `cvttss2si`,
  `0x002CF671`-`0x002CF6D2`).
- The first open gives 640 / 256 = 2, so the sizes become 512; every later open gives 640 / 512 = 1 and keeps them.
- On message 4 it draws the upper picture at `SilhouettePosX`² and the widget's `+0xC0` plus
  `SilhouettePosY`³, and the lower one below it⁴; each size is read as its low 16
  bits.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002CF68A` |
| ² | `0x0209E628` |
| ³ | `0x01E0CF6C` |
| ⁴ | `0x002CF4FA`-`0x002CF5C6` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01E0CF58` | `i32` | 256 | the upper picture's width, and the divisor of the scale | `0x002CF440` (`0x002CF69E`) | `0x002CF440` (`0x002CF65A`; `0x002CF519`) |
| `0x01E0CF5C` | `i32` | 256 | the upper picture's height, and the lower picture's offset below it | `0x002CF440` (`0x002CF6B0`) | `0x002CF440` (`0x002CF666`; `0x002CF525`, `0x002CF59A`) |
| `0x01E0CF60` | `i32` | 256 | the lower picture's width | `0x002CF440` (`0x002CF6C8`) | `0x002CF440` (`0x002CF696`; `0x002CF5A6`) |
| `0x01E0CF64` | `i32` | 256 | the lower picture's height | `0x002CF440` (`0x002CF6D2`) | `0x002CF440` (`0x002CF6A8`; `0x002CF5B2`) |
| `0x01E0CF68` | `f32` | 2.5 | the scale of the last open: 2.0 at the first, 1.0 after | `0x002CF440` (`0x002CF68A`) | no instruction names it |

No other instruction names `0x02CA9708` or `0x01E0CF58`-`0x01E0CF6B`. The table `0x02CA96E0` is also indexed by `0x005679D0`,
`0x00567AE0`, `0x00567B60`, `0x00567D80`, `0x00568230`, `0x005683F0`, `0x00568460`, `0x005685B0`, `0x005688D0`, `0x00568940`,
`0x00568990`, `0x00568A30`, `0x00568BB0`, `0x00568FE0` and `0x0056A140`, each with a set number or a slot, so within
`0x02CA96E0`-`0x02CA96F7`.

</details>

## Modding notes

- A condition's or action's place in the lists is its grid column and row in the condition or action table.
- Which targets an action accepts is its row's byte `+0x0C`; widening it lets more conditions pair with it.
- `setgambit_slotmax` adds its argument to the slot count of all three sets, clamped to 0-12.
- A page holds at most 17 entries (positions 0 to 16): the list's row cache has 17 rows, and an eighteenth entry is
  written over the page records at `+0x300` (above).

## Related

- [Gambits](../Enemy-AI-And-Gambits/gambits.md) - the sets, presets and how the orders are walked in battle.
- [Gambit conditions](../Enemy-AI-And-Gambits/gambit-conditions.md) - the condition table.
- [Menus](menus.md) - the menu entry and the script request.
- [Dialogs](dialogs.md) - the list widget's sub-commands.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 1 call with 1 other topic</summary>

**Rewards: EXP, LP, gil and loot** (explained on [battle unit construction](../Characters-And-Objects/battle-unit-construction.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00264150`](status-and-equip-screen.md) (on status and equip screen) | is called by | [`0x002F90C0`](../Rewards-EXP-Gil-And-Loot/exp-lp-and-level-ups.md) Reward: compute license points for recipient (on exp lp and level ups) |

</details>
