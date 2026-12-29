[Home](../../README.md) / [Menus and HUD](README.md) / Party list

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Party list: the member rows on the HUD, the rolling HP and MP numbers, the action bar, the status mark, choosing a new leader and picking a member as a target | system | Menus and HUD | Battle HUD | How the party list at the side of the screen is built and kept: the list widget and its four row widgets, what each row shows and how it changes (the member's name, the HP digits that roll to a new value, the MP frame by bar count, the cycling status mark and name, the summon gauge, the flashes when a number pops up), the action bar beside each row with the action's name and charge, the two modes that turn the list into a cursor (choosing a new party leader and picking a party member as a battle target), the buttons each mode answers and the sounds it plays. | 0x0029BE50, 0x0029A0A0, 0x00299090, 0x002986E0, 0x00297C10, 0x002973E0, 0x00271960, 0x00272F80, 0x00296BE0, 0x00297170, 0x0029B870, 0x00297640 |

## What the player sees

- The party list shows one row per party member, guest and Esper: the name, HP, and MP for members and guests.
- When HP or MP changes the number rolls to the new value instead of jumping, and the row flashes when a damage or
  healing number pops up.
- A status mark and its name cycle through the member's statuses one at a time.
- Beside each row a bar fills while the member charges an action, with the action's name, and flashes when it is full.
- Pressing Up or Down in the field opens "Select a new party leader." and moves a cursor over the rows; in battle the
  same rows serve as the cursor when a command targets a party member.

## How it works

### The list and its rows

`0x0029BE50` is the list widget, `0xB68` bytes, built by `0x002964D0` when the party has a member¹ and kept at
`[0x0209BE80] + 0x10F78` ([HUD](hud.md)). `0x0028FD70` builds it, and the widget `0x0029BC80` at `+0x10FC8` beside it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BB60` |
| ² | `0x00296AA0` |

</details>

`0x002964D0` first runs `0x002962D0` and `0x0035BC40`¹; with no member it answers 0 and builds
nothing². It builds the widget with `0x00244F50(0xB68, 0x0029BE50, 0)`³, sets bit `0x8000` of its
`+0x40` when `0x002544B0` answers 1⁴, the counterpart of the close's bit `0x10000`, opens it with
`0x00246AC0`⁵ and answers it⁶; its test for a widget of 0⁷ never holds, as the
factory does not answer 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002964D4`, `0x002964D9` |
| ² | `0x002964E5` |
| ³ | `0x00296502` |
| ⁴ | `0x0029650F`-`0x00296519` |
| ⁵ | `0x00296523` |
| ⁶ | `0x00296528` |
| ⁷ | `0x0029650A` |

</details>

On a chocobo ride¹ it closes both and the widget `0x0029C530` at `[0x0209C300]`². Off
the ride, while action availability bit `0x400` is set, it closes both and shows the widget at `[0x0209C300]` instead³; with the bit clear it closes `[0x0209C300]`⁴. `0x00290E10` closes the list and,
through `0x00296A70`, the widget beside it; `0x002970C0` closes `[0x0209C300]`. Each close first sets bit `0x10000` of the
widget's `+0x40` when `0x002544B0` answers 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00303EC0` |
| ² | `0x0028FD8F`, `0x0028FD94` |
| ³ | `0x0028FDB8`, `0x00297100` |
| ⁴ | `0x0028FDCC` |

</details>

Each build ends the same way. `0x00296AA0` creates the `0xC0`-byte widget through `0x00244F50(0xC0, 0x0029BC80, 0)`¹, and `0x00297100` the `0xF0`-byte widget `0x0029C530` only while `[0x0209C300]` is null, otherwise
clearing bits `0x3` of its word `+0xE6`². Both then set bit `0x8000` of the widget's `+0x40`
when `0x002544B0` answers 1 and open it with `0x00246AC0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00296AA6`-`0x00296AB5` |
| ² | `0x00297106`-`0x00297137` |
| ³ | `0x00296ABD`-`0x00296AD6`, `0x0029713E`-`0x0029715C` |

</details>

On the ride `0x0028FD70` also calls `0x003CA1E0`¹, which, when the object at `[0x02B47758]` exists, clears bit
`0x2` and sets bit `0x1` of its `+0xA90`. Off the ride it calls `0x003CA1C0`², which clears bit `0x1` and
sets bit `0x2` there.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028FD99` |
| ² | `0x0028FDA8` |

</details>

On message 1 the list reads its layout, layout record `0x15`, takes the member count from `0x022C8064`, the leader's
index from `0x022C8074`¹, and builds the header `0x0029B700` at `+0xB38`².
`0x00296450(list)` gives the y position of the first row: the header layout's word `+0x06`, less
`(count - 1) * dword +0x0C` with the count the byte `+0xB42` and the dword the layout's, plus the list's word `+0x9A`;
-1 for a null list³. The layout is the qword `+0x58` of the header at `+0xB38`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BAE0` |
| ² | `0x0029BEAB`-`0x0029BF2A` |
| ³ | `0x00296453`-`0x00296485` |

</details>

The header's procedure `0x0029B700` acts on message 1 only: it decodes record `0x31` of the layout file at
`[0x0209AC30] + 8` into its `+0x50`¹ and copies the record's words `+0x04`, `+0x06`, `+0x08` and `+0x0A` to
its box `+0x98` to `+0x9E`², calls `0x00247570` with what `0x002735E0(0)` answers and `0x00247930`
with `0xA`, and answers 0³. Every other message goes to `0x005C5230`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002432B0` |
| ² | `0x0029B718`-`0x0029B761` |
| ³ | `0x0029B768`-`0x0029B787` |
| ⁴ | `0x0029B706`-`0x0029B713` |

</details>

The list's procedure `0x0029BE50` handles messages 1, 2, 4, 6, 10, 15 and 30 and sends every other one to `0x005C5230`
(`0x0029BE66`-`0x0029BE91`, `0x0029C4B3`; the byte table at `0x0029C4F0`). Message 4 answers 0 and does nothing. Message 6
runs `0x0029BB40` and, when that answers non-zero, runs it again¹. Message 30 calls the draw hook
`+0xB28` with the context `+0xB30` and the message's dword `+0x08` and qword `+0x10`, and returns its answer; with no
hook it answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029BF88`-`0x0029BF9B` |
| ² | `0x0029C490`-`0x0029C4B1` |

</details>

Message 1 copies the layout record's words `+0x04` to `+0x0A` to the list's box `+0x98` to `+0x9E`¹, gives the list the frame `0x002735E0(5)` through `0x00247570`², keeps the
leader's index in the word `+0xB40`³ and sets the header's y `+0x9A` to its layout's word
`+0x06` less `(count - leader - 1) * word +0x0C`⁴. It then attaches the header⁵,
calls `0x00247930` with `0xA0` and `0x001E0F20()`, and answers 0⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029BEB0`-`0x0029BEDC` |
| ² | `0x0029BEE3`-`0x0029BEF3` |
| ³ | `0x0029BF1E`-`0x0029BF23` |
| ⁴ | `0x0029BF2A`-`0x0029BF5B` |
| ⁵ | `0x00244960` |
| ⁶ | `0x0029BF63`-`0x0029BF83` |

</details>

Message 15 runs `0x00290630`, `0x003C93E0(0)` and `0x0035C080`, sends message `0x1D` with zeroed arguments down through
`0x002753F0(list, message)` and sets bit `0x20` of `+0xB4A`¹. Message `0x1D` is the one that sets
bit `0x8`, the closing bit, of a row's flags².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029C455`-`0x0029C484` |
| ² | `0x0029A0EE`-`0x0029A100` |

</details>

### Building the rows

Each frame (message 2) the list checks the member count. When it changed it releases its rows and bars, clears the
four member cells¹, and sets bit `0x40` of `+0xB4A`; once they are gone it rebuilds through `0x0029BB40`²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028F830` |
| ² | `0x0029C124`, `0x0029C134` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | A member record with a type and a handle gets a row kind in `+0xB44 + i`: 2 for flag bit `0x2` (types 7-25), 3 for flag bit `0x4` (types 27-39), 1 otherwise. |   |
| 2 | A waiting kind builds the `0x160`-byte row `0x0029A0A0` at `+0x240 + i x 0x160`, with the list at its `+0x120`. | `0x0029BBD3` |
| 3 | Once the list has finished opening, it builds one `0xD8`-byte action bar `0x00299090` per member at `+0x7C0 + i x 0xD8` and sets `+0xB4A` bit `0x10`. | `0x0029C374`-`0x0029C38C` |

The tick's other steps, in order:

- With bit `0x80` of `+0xB4A` set, the bit set on entering the leader choice, it clears the bit when bit `0x20` is
  set; otherwise, once `0x002906D0` answers non-zero, it shows the member of the row `+0xB48` through `0x0029B440` with
  that record's handle and clears the bit¹.
- While bit `0x40` is set it waits until `0x00273A20` finds no row and no bar left among the four of each, then keeps
  the new count at `+0xB42` and rebuilds through `0x0029BB40`; only when that answers non-zero does it run `0x0029BB40`
  again and clear bits `0x40` and `0x10`².
- On a changed count each of the four cells is zeroed and then given its index in byte `+0x00`, `0xFF` in bytes
  `+0x01` and `+0x13` and `0xFFFF` in the word `+0x04`³, and the header's y is set again from
  the new count and the kept leader index `+0xB40`⁴. Bit `0x40` is then set and the frame ends
 ⁵.
- With the count unchanged, a set bit `0x20` ends the frame⁶. With it clear, a leader index
  that differs from `+0xB40` is stored there and the header slides to its new y through
  `0x002468A0(header, x, y, 1, 200)`, only while bit `0x1` of the header's `+0x80` is clear⁷.
- The steps below run only once the low four bits of the list's `+0x7C` are 3⁸. The bars are
  built while bit `0x10` of `+0xB4A` and bit `0x200` of `+0x40` are both clear; each bar's creation message carries
  its index and its row's box y `+0x9A`, and the bar is hidden (`0x00247870` with 0), attached, and loses bits `0x3` of
  the word `+0x02` of its `+0xC0`⁹.
- Then one of three: with bit `0x4` set, `0x0029C850`, whose non-zero answer clears bit `0x4` and sets bit `0x8`; else
  with bit `0x1` set, `0x0029C9D0`, whose non-zero answer clears bit `0x1`; else with bit `0x100` set, `0x0029C770`, whose
  non-zero answer clears bit `0x100`. Every one of these paths ends in `0x002962D0`¹⁰.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029C064`-`0x0029C0B0` |
| ² | `0x0029C0B7`-`0x0029C146` |
| ³ | `0x0029C1D2`-`0x0029C1FA` |
| ⁴ | `0x0029C209`-`0x0029C23E` |
| ⁵ | `0x0029C246` |
| ⁶ | `0x0029C26A`-`0x0029C271` |
| ⁷ | `0x0029C273`-`0x0029C2D9` |
| ⁸ | `0x0029C2DE`-`0x0029C2EF` |
| ⁹ | `0x0029C2F5`-`0x0029C3B1` |
| ¹⁰ | `0x0029C3CE`-`0x0029C450` |

</details>

The member records are the `0xC0`-byte records at `0x022C8080 + i x 0xC0`¹, described on
[Party member status record](../Characters-And-Objects/party-member-status-record.md).
`0x0035BB00(i)` returns record i's actor handle, the dword at `0x022C8084 + i x 0xC0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BB20` |

</details>

`0x0035BB70`, run by the field set-up `0x00253A30`¹ and the teardown `0x003C5E50`², does these in
order:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00253A3E` |
| ² | `0x003C5EA7` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It clears the whole `0x348`-byte block from `0x022C8060` and keeps only the bits `0xFFFC02EC` of the mode word `0x022C83E8`. | `0x00861EC0`, `0x0035BB85`<br>`0x0035BB8A` |
| 2 | It runs `0x002419B0()`, which closes the slot-1 confirm window ([Dialogs](dialogs.md)). | `0x0035BB99` |
| 3 | It closes the leader-choice window in `0x022CA428` when it is there and its `+0x7C` lacks bit `0x20`: it sets the window's `+0xC4` bit `0x2`, in its `+0x7C` sets bit `0x800` and puts 1 in bits 22-31, keeping the other bits, hands it to `0x00244F00` and clears `0x022CA428`. | `0x0035BBA5`-`0x0035BBAF`<br>`0x0035BBB1`<br>`0x0035BBB8`-`0x0035BBC2`<br>`0x0035BBC5`<br>`0x0035BBCA` |
| 4 | It closes the window `0x0035E070` keeps in `0x022CA430` under the same two tests: it first hands that window's `+0xC0` widget to `0x002A27F0`, then makes the same `+0x7C` change, hands the window to `0x00244F00` and clears `0x022CA430`. | `0x0035BBD5`-`0x0035BBE5`<br>`0x0035BBE7`-`0x0035BBEE`<br>`0x0035BBF8`-`0x0035BC05`<br>`0x0035BC0B`<br>`0x0035BC10` |
| 5 | It ends in `0x002A1E90`, which closes the widget in `[0x0209C4C8]` only when that is not 0 and its `+0x7C` bit `0x20` is clear: it sets the widget's `+0x40` bit `0x10000` and hands it to `0x00244F00`. `0x002A1E90` does not clear `0x0209C4C8` itself; the window's message 18 does when `0x00245020` releases it. | `0x0035BC20`<br>`0x002A1E97`-`0x002A1EA0`<br>`0x002A1EA2`<br>`0x002A1EA9`<br>`0x002A2000`-`0x002A2002` |

The `+0x7C` change in steps 3 and 4 makes a closing run that `0x00244DD0` starts from state 0 or 3 last 1 ms, 0 frames¹. `0x002A27F0` acts only on a widget that is not 0 and that passes the registry's low-32-bit
test: the dword at `0x0209C4D0` + 8 x its signed byte `+0x3B8` must equal the low 32 bits of its address². It then makes the same `+0x7C` change³ and hands the widget to
`0x00244F00`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244EB0`-`0x00244ED4` |
| ² | `0x002A27F0`-`0x002A280F` |
| ³ | `0x002A2811`-`0x002A281E` |
| ⁴ | `0x002A2821` |

</details>

With the bit `0x10000` of step 5, a run that `0x00244DD0` starts from state 0 or 3 takes the default close descriptor
`0x009151AC`¹, and a run from state 2 gets its length `+0x70` set to 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244E53`-`0x00244E59` |
| ² | `0x00244E62`-`0x00244E6A` |

</details>

`0x0035D570(unit)` returns 1 when the unit's handle is one of the `[0x022C83F0]` words at `0x022C83F8`; the overhead
gauge `0x002C6F70` gives a unit an entry when `0x00273320(unit)` is not negative or `0x0035D570(unit)` is 1.

### What a row shows

A row draws the parts in [Battle menu](battle-menu.md) (name, HP, HP gauge, maximum HP, MP and MP bars) and also:

- the name from `0x00296600(type)` when the type has one, else the record's name¹: types 0-6 are
  "Vaan", "Ashe", "Fran", "Balthier", "Basch", "Penelo" and "Reks"², 7-16 the guests from "Amalia" to
  "Reddas"³, 27-39 the Espers from "Belias" to "Zodiark"⁴.
  - `0x00297F60` does nothing when the type equals the row's cached `+0xEC`⁵; otherwise it stores
    the text pointer at `+0x18` and `0x0020E620(0)` at `+0x20` of the name node (entry 0 of the node table of the part
    at `+0xE0` of the row's `+0x60`), then the type at `+0xEC`⁶; with the part's qword `+0x18`
    null the stores go through a null pointer⁷;
- one of three HP frames by digit count: `0x00297710` takes the larger of HP and the cap `+0x28`, below 100, below
  1000 or 1000 and above, as class 1, 2 or 3⁸.
  - A class equal to the row's byte `+0xDC` answers 0⁹; otherwise the class is stored there,
    `0x00247870` shows the frame of the class and hides the other two (the nodes at `+0xA0`, `+0xA8` and `+0xB0` of the
    row's `+0x60`, in class order), the shown frame is kept at `+0xC0`, and the answer is 1¹⁰;
- one of three MP frames by the bar count `+0x87`, 1 to 3, or no frame for 0¹¹; rows of kind 3 draw no MP;
- the status mark and name¹², and the summon gauge on the summoner's row¹³, below.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00297F60` |
| ² | `0x009161F0` |
| ³ | `0x00916200` |
| ⁴ | `0x00916218` |
| ⁵ | `0x00297F77`-`0x00297F7D` |
| ⁶ | `0x00297F7F`-`0x00297FBD` |
| ⁷ | `0x00297F9F`-`0x00297FB1` |
| ⁸ | `0x00297716`-`0x0029773B` |
| ⁹ | `0x0029773E`-`0x00297750` |
| ¹⁰ | `0x00297751`-`0x00297878` |
| ¹¹ | `0x00297880` |
| ¹² | `0x00297FE0` |
| ¹³ | `0x0029B1C0` |

</details>

The row's tick (message 2) runs only while `0x001EDEC0` answers non-zero for the dword `+0xB4` and bit `0x8` of the
flags is clear¹. A row whose index `+0xDF` is at or past the member count sets bit `0x8` and
closes²; a row whose record has a negative type or a negative handle closes without setting the bit; and
nothing more happens while bit `0x2` of the widget's `+0x40` is clear³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A302`-`0x0029A31C` |
| ² | `0x00245020` |
| ³ | `0x0029A322`-`0x0029A375` |

</details>

It takes the member's counter pair from `0x00297C10` and the status to show from `0x00273380(mask, 0)`, kept at `+0x108`;
when that status goes away the three HP caches are set to -1¹. The HP shown is the HP counter's
`+0x50` while the pair exists and bit `0x1` of its flags `+0x26` is clear, else the record's `+0x20`; the MP shown is
the MP counter's `+0x50` under the same test on its flags, else the record's `+0x2C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A40C`-`0x0029A448` |
| ² | `0x0029A4C9`-`0x0029A4DA`, `0x0029A5F8`-`0x0029A60C` |

</details>

The caches hold what was last drawn: `+0xE0` the HP, `+0xE4` the maximum and `+0xE8` the cap `+0x28`, each stored only
when its draw¹ answers 1²; a changed HP frame sets all
three to -1 and a changed MP frame sets `+0x138` to `+0x144` to -1³. While the status mask
`+0x44` has bit `0x10000`, the maximum drawn is the larger of the maximum `+0x24` and the HP shown⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00297D10`, `0x00297E70`, `0x00297E10` |
| ² | `0x0029A54E`-`0x0029A5B8` |
| ³ | `0x0029A4EB`-`0x0029A52F` |
| ⁴ | `0x0029A571`-`0x0029A57D` |

</details>

The MP part runs for rows of kind 1 and 2 only¹. After the bars are drawn the row plays sound
`0x49` when the charges `+0x86` are below the cached word `+0x140` and `0x48` when they are above it, unless the cache
is negative², and then stores the bar count at `+0x142`, the MP shown at `+0x138`, the capacity
`+0x30` at `+0x13C`, the charges at `+0x140` and the record's `+0x38` at `+0x144`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A5E6`-`0x0029A5F2` |
| ² | `0x0029A641`-`0x0029A660` |
| ³ | `0x0029A665`-`0x0029A689` |

</details>

`0x0029A930(row, amount, capacity, charges, bars)` fills the bars from the record's `+0x38` against the capacity
`+0x30`: bar by bar, a bar is set to 100 through `0x00225580` while the amount left is at least the capacity, which is
then taken off; the next bar gets `amount * 100 / capacity` and the amount left becomes 0¹. The
fill is skipped while the bar count, the charges, the amount and the capacity all equal the caches `+0x142`, `+0x140`,
`+0x144` and `+0x13C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029AC03`-`0x0029AC57` |
| ² | `0x0029ABDA`-`0x0029AC01` |

</details>

`0x0029A930` does nothing without the MP frame `+0xC8`, or for a bar count below 0 or above 3¹. A bar count of 0 or 1 fills one bar².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A9AA`-`0x0029A9B1`, `0x0029AB48`-`0x0029AB61` |
| ² | `0x0029AB51`-`0x0029AB89` |

</details>

A lit bar's colour is a blend, channel by channel, of the bar's own three-key track at its level and a two-key track
of colours `0x102` and `0x103` taken at `128 + 128 * sin(frame * pi / 30)`, clamped to 0 to `0x100`:
`(pulse * w + own * (0x80 - w)) >> 7`, clamped to 0 to 255, with `w` the dword `+0x08` of the own track's result¹; `0x0029F480(node, colour, 1)` applies it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029AC59`-`0x0029ACB3`, `0x0029AD21`-`0x0029ADE2` |
| ² | `0x0029ADE6`-`0x0029ADF4` |

</details>

The own track's three colours are `0xD4`, `0xD3` and `0xD5`, with `0xD6` in place of `0xD4` for a bar count of 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DD7E0`, `0x0029AA58`-`0x0029AA70`, `0x0029AA90`-`0x0029AAC8` |

</details>

### Row effects

A row's flag word `+0xD8` (`+0x318 + i x 0x160` in the list) drives its effects:

| Bit | Effect |
|---:|---|
| `0x1` | the row takes part in a pick mode; the list's draw hook `+0xB28` is then called, and when it answers non-zero the hand cursor is drawn on the row (`0x0029A19C`-`0x0029A1AF`, `0x002426F0`) |
| `0x2` | the row is refused in a pick mode; its widget's brightness `+0x5A` becomes `+0x5A >> 1` (`0x0029A247`-`0x0029A24B`) |
| `0x4` | the cursor is on the row; its brightness `+0x5A` pulses, `0x00296FB0(32, 128, 0)` (`0x0029A25C`-`0x0029A264`), and a pointer is drawn (`0x0029A1EA`) |
| `0x8` | the row is closing |
| `0x10` | the row pulse that `0x00296E90` starts, whose one caller is the HP damage flash (Flashes, below; `0x0028FC59`): brightness `+0x5A` and alpha `+0x58` follow the track `0x009162B0` over `+0x110` (`0x0029A223`-`0x0029A23D`), 16 a frame (`0x00299890`) |
| `0x20`, `0x40` | an HP or MP flash, below |
| `0x80` | nodes 0-2 fade out over 8 frames, and back in once it clears (`0x00298130`) |

`0x00296FB0(amplitude, base, phase)` is `base + amplitude x sin((frame x rate - phase) x pi / 15)`, with the rate 1, or
one over the speed steps while the game runs at speed¹. A row whose shown status has flag
bit `0x2` at `+0x25` is also drawn at half brightness (`+0x5A`, `0x0029A267`-`0x0029A282`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00229DF0`, `0x00229E70` |

</details>

The row's procedure `0x0029A0A0` handles messages 1 to 4 and `0x1D` and sends the others to `0x005C5230`¹. Message 3 is the brightness pass of the table above; it also copies the low bytes of the
widget's `+0x58` and `+0x5A` to the bytes `+0xA0` and `+0xA1` of the kept HP frame `+0xC0` and MP frame `+0xC8`, and
runs the two flash draws and `0x002D8BB0(widget, 1)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A0CC`-`0x0029A0FB` |
| ² | `0x0029A284`-`0x0029A2F8` |

</details>

Message 4, for a row with bit `0x1`, asks the list at `+0x120` by sending it message 30 with the member's handle and
the widget `+0x38`¹. When the list answers non-zero the hand cursor goes to x + 4, y + 7.
Either way the widget's `+0x58` and `+0x5A` are then put back as they were before the call²,
and with flag bit `0x4` the pointer `0x00368360` goes to x, y. Here x is the left edge plus half the width of the box
`0x00243260` gives for node `0x17`, and y half the row's height `+0x9E` less 3³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A10D`-`0x0029A19C` |
| ² | `0x0029A1B4`-`0x0029A1B9` |
| ³ | `0x0029A13B`-`0x0029A1EA` |

</details>

Message 1 takes the member index from the creation message's byte `+0x08` into `+0xDF` and the kind from its byte
`+0x10` into `+0xDE`, sets the caches `+0xE0` to `+0xEC` and `+0x138` to `+0x144` to -1 and `+0xDD` to `0x80`¹, and calls `0x00247930` with 6 when the record's flags have a bit of mask `0x402`, else with 2². It decodes layout record `0x28` into `+0x50`; the box is the record's x, width and height,
and y its word `+0x06` less `(count - index - 1) * dword +0x0C`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A695`-`0x0029A6E5` |
| ² | `0x0029A6EF`-`0x0029A71A` |
| ³ | `0x0029A71F`-`0x0029A783` |

</details>

It then hides nodes `0x13`, `0x18` and `0x19`¹, shows or hides the summon node as the tick
does, calls `0x00247930` with `0x62` on the child of node `0x1C` and with `0x63` on the child of node `0x1D`², and sets the four corner colours of node `0x17` to `0x80808080` with the alpha byte from
`+0xDA`: `0x80` and flag bit `0x100` when the record's flag bit `0x80` is set, else 0 with flag bits `0x300` cleared³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A78F`-`0x0029A7B6` |
| ² | `0x0029A7FA`-`0x0029A827` |
| ³ | `0x0029A82C`-`0x0029A8A2` |

</details>

### Flashes

`0x0028FBE0(popup)`, run for every battle number the popup queue `0x003BBD00` adds¹, flashes the member's row
when the popup is a number (kind byte `+0x0C` 0, `0x0028FBE6`) with a non-zero amount², by the number's
colour slot, byte `+0x0D` (`0x0028FC2B`; [Battle numbers](battle-numbers.md)):

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003BBE6C` |
| ² | `0x0028FBF3` |

</details>

| Colour slot | Number | Flash |
|---|---|---|
| `1`, `5` | HP recovery | HP: bit `0x20`, `0x00297040(list, handle, 0)` |
| `3`, `7` | MP recovery | MP: bit `0x40`, `0x00297040(list, handle, 1)`, not on a row of kind 3 |
| `2`, `6` | HP damage | the row pulse: bit `0x10`, `0x00296E90` |

`0x002994E0` draws the HP flash as a highlight sprite round the union of the HP digit nodes¹, as wide as
the digit frame plus 24 for each node past the first². For the draw it sets the widget's
`+0x58 = (+0x58 x a) >> 7` and `+0x5A = (+0x5A x b) >> 7`, `a` and `b` the bytes `+6` and `+7` of the three-key track
`0x009162D8` at time `+0x114`, and restores both afterwards³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271DB0` |
| ² | `0x002998D0` |
| ³ | `0x0029957C`-`0x002995BF` |

</details>

`0x002996E0` does the same round the MP frame with the time `+0x116`. Each time steps `t += 8` a frame; above 255 it
goes back to 0 and the flash bit clears¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A467`-`0x0029A4AD` |

</details>

`0x00271AB0(out, keys, n, t)` evaluates a track of `n` 12-byte keys (`s16` `+0`, `s16` `+2`, `u16` time `+4`, bytes
`+6`, `+7`, `s16` ease `+8`, `s16` `+10`). It takes the first pair with `time[k] <= t < time[k+1]`, else the last
pair, and with `d = t - time[k]` and `span = time[k+1] - time[k]` sets `f = d x 256 / span`, or
`int(256 sin(pi/2 x d / span))` for ease 1 in key `k+1`, or `256 - int(256 sin(pi/2 x (span - d) / span))` for ease 2.
Each field is `v[k] + (v[k+1] - v[k]) x f / 256`, truncated¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271AB0`-`0x00271CA9` |

</details>

### Rolling numbers

HP and MP roll through counters, `0x58`-byte records, two per member at `0x0209BF40 + i x 0xC0` and two for the target
window at `0x0209C240`. `0x00297C10(record)` finds the pair holding the record's handle or takes a free one, sets it up
with `0x003F89C0` and the callbacks `0x0029B7D0` (HP) and `0x0029B810` (MP), and registers both in the HUD's counter list
`+0x80`¹. `0x002962D0` unregisters pairs whose handle no longer resolves², and
`0x00296360(record, handle)` does the same for the target window's pair (from `0x002C0870`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F8A50` |
| ² | `0x002732E0`, `0x003F8A30` |

</details>

`0x003F89C0(node, value, word, context, callback)` zeroes the `0x58` bytes, sets bit `0x1` of the flags `+0x26`, stores
the callback at `+0x38`, the third argument at `+0x40` and the context at `+0x48`, and calls a non-null callback with
(node, 0, value)¹. `0x003F8A50(list, node)` makes the node the head of an empty list, or walks
the `+0x28` links to the tail, links the node after it and stores the old tail at the node's `+0x30`; either way it
sets bit `0x2` of `+0x26`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F89E5`-`0x003F8A0C` |
| ² | `0x003F8A50`-`0x003F8A89` |

</details>

`0x003F8980(node, argument)` calls the callback with (node, 1, argument) and clears bit `0x1` of `+0x26` when there is
no callback or it answers 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F8986`-`0x003F89B4` |

</details>

`0x00297C10` scans the four member pairs from `0x0209BF40`, `0xC0` bytes apart, and not the target window's pair at
`0x0209C240`; a pair is in use while either counter's flags `+0x26` have bit `0x2`¹. An
in-use pair whose `+0xB0` is the record's handle `+0x04` is kept as it is; otherwise the first pair with both
bits clear is set up².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00297C1A`-`0x00297C54` |
| ² | `0x00297C56`-`0x00297CD8` |

</details>

Either way the record goes to both counters' `+0x48` (pair `+0x48` and `+0xA0`) and the handle to `+0xB0`, and the
pair is returned¹; with all four in use it returns 0 and sets nothing².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00297CE2`-`0x00297CF8` |
| ² | `0x00297C71` |

</details>

`0x003F8A30(list, node)` first moves the list head on to the node's next (`+0x28`) when the node is the head, then
runs `0x003F8BF0(node)`¹: it calls the node's callback `+0x38` with 5, links its previous `+0x30` and next
`+0x28` neighbours to each other, clears both links and the word `+0x26`, and calls the callback again with 6.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F8A42` |

</details>

`0x0028F1F0(handle, old, new, mp)`, called by the HP write `0x00300530` (`0x003006E7`, [HP and
KO](../Damage-And-Battle-Formulas/hp-and-ko.md)) and the MP write `0x00300CE0` (`0x00300DD3`,
[MP](../Status-Effects-And-KO/mp.md)), starts a roll: it finds the member's pair (`0x00296280`: the first of the
four `0xC0`-byte pairs from `0x0209BF40` in which bit `0x2` of the byte `+0x26` of either record is set and the handle
`+0xB0` matches, or 0, `0x00296280`-`0x002962B2`), or, when no member matches, the target window's pair when its handle
matches, and sends the HP or MP counter message 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F8980` |

</details>

The HP callback passes the maximum `+0x24`, the MP callback the capacity `+0x30` times the bar count `+0x87`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029B7D0`, `0x0029B810` |

</details>

In `0x0029B810` a bar count of 0 leaves the capacity unmultiplied¹, and message 1 answers -1 when
the start `0x002973E0` answers 0². On message 2 it writes the record's `+0x2C` times 16 to the
counter's `+0x04`³; every other case answers 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029B836`-`0x0029B846` |
| ² | `0x0029B851`-`0x0029B85D` |
| ³ | `0x0029B820`-`0x0029B82C` |
| ⁴ | `0x0029B82F` |

</details>

### How a roll moves

`0x002973E0(counter, from, max, to)` starts it:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | A counter at rest starts from the old value; a running one starts from the value it shows.<br>• At rest is `+0x26` bit `0x1`: `0x002726C0(counter, from, to, 0x94, 0xD4, 0xF3)`. A running counter gets `0x00272730(counter, to, 0x94, 0xD4, 0xF3)`, which reads the shown value through `0x00271960` itself; the answer of the call at `0x00297414` is not used.<br>• Equal from and to, or a maximum of 0, leave the counter as it is and answer 0: `from == to \|\| max == 0`. | `0x002726C0`<br>`0x00271960`, `0x00272730`<br>`0x0029740A`<br>`0x00272754`<br>`0x002973F8`-`0x00297404` |
| 2 | The path keeps from and to in 1/16 units and three points between, at `0x94`, `0xD4` and `0xF3` of 256 of the way. `0x002726C0` stores `from16 = from << 4` at `+0x00` and `to16 = to << 4` at `+0x04`; each point is `from16 + (((to16 - from16) * k) >> 8)`, an arithmetic shift, so it rounds down, at `+0x08`, `+0x0C` and `+0x10`.<br>• It ends by storing the dword `0x400` at `+0x14`, the finished step, with the word `+0x16` zero. | `0x002726C0`-`0x00272707` |
| 3 | Its length is the change times 100 over the maximum, between 10 and 50 frames (`0x002727C0`, step `0x400` / frames); a change of 1 or less puts the counter at rest at once.<br>• The change is measured from the path's start `+0x00 >> 4` to `to`. At rest it sets `+0x26` bit `0x1` and answers 0; otherwise it sets the step speed, the step `+0x14` to 0 and the shown value `+0x50` to the start, and answers 1. | `0x00297455`-`0x00297466`<br>`0x002974C0`<br>`0x00297493`-`0x002974AB` |

Each HUD frame group 2 steps every registered counter that is not at rest¹:
`0x00272710` advances the step and `0x00271960` gives the shown value. The five points are from, the three between, and
to, one quarter apart:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003F8B40`, `0x003F8B75`-`0x003F8B79` |

</details>

- with the step below `0x400`, `u = step / 256`, `i = int(u)`, `t = u - i` and the points `P0`-`P4` in that order,
  over the first three quarters the value follows a spline through them¹. Segment 0 is
  `0.5 x ((P0 - 2 P1 + P2) t^2 + (4 P1 - 3 P0 - P2) t + 2 P0)`, `P0` at `t = 0` and `P1` at `t = 1`;
  - the basis is at `0x009157B0`; its constant row, 0, 2, 0, 0, multiplies `P0`: the point matrix's rows are
    a zero row, written at `0x0027033B`-`0x0027034F`, then `P0`, `P1` and `P2`²;
- segments 1 and 2 are the Catmull-Rom `0.5 x ((3 P[i] - P[i-1] - 3 P[i+1] + P[i+2]) t^3 + (2 P[i-1] - 5 P[i] +
  4 P[i+1] - P[i+2]) t^2 + (P[i+1] - P[i-1]) t + 2 P[i])` (the basis at `0x009157F0`, points from `0x00276220`), the
  0.5 being the vector at `0x00915870`;
- over the last quarter it moves in a straight line, `P3 + (P4 - P3) x (u - 3)`, from the third point between to the
  target. The shown value is `int(x) >> 4`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271960`, `0x00270260` |
| ² | `0x00270355`-`0x00270371` |
| ³ | `0x00271960` |

</details>

`0x00271960(counter, step)` answers the from value `+0x00 >> 4` for a step of 0 or less and the target `+0x04 >> 4` for
a step of `0x400` or more¹. The five points are the record's `+0x00`, `+0x08`,
`+0x0C`, `+0x10` and `+0x04`, each with a second coordinate of 0, 100, 200, 300 and 400²;
`u` is `step x 16 / 4096`³, and the spline `0x00270260` runs while `u` is below 3.0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271979`-`0x0027198F`, `0x00271A8D` |
| ² | `0x00271994`-`0x00271A51` |
| ³ | `0x0027199B`, `0x00271A1D` |
| ⁴ | `0x00271A3C`-`0x00271A6C` |

</details>

`0x00270260(out, points, count, u)` has three more cases, which the counter with its five points and u below 3.0 does
not reach. With 2 points or fewer it is the straight line `P0 + (P1 - P0) * u` with a fourth float 1.0¹. With `int(u)` at or past `count - 1` it copies the last point². With
`int(u)` at or past `count - 2` the point matrix comes from `0x002762A0`, which takes the last three points, clears the
fourth row and answers the basis at `0x00915830`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00270285`-`0x002702D2` |
| ² | `0x002702DC`-`0x00270300` |
| ³ | `0x0027037F`-`0x00270397`, `0x002762B2`-`0x0027630E` |

</details>

The row shows the counter's value at `+0x50` while it runs, and the record's value at rest¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A4CE`, `0x0029A5FD` |

</details>

### The status mark

`0x00297FE0(row, record)` copies the status presence word `+0x44` into the row's status record at `+0xF0` and steps it
with `0x00272F60(+0xF0, 30, 0)`, which passes a further 0 to `0x00272F80`. With n statuses to show, each shows for
`max(36 - 6n, 12)` frames in display order, after a blank of `ceil(30 / that)` periods¹. The mark
shows the status's sprite and its name, text `0x46B7` plus the status, such as "KO" (`0x46B7`) or "Stone"
(`0x46B8`), in colour 5 when the status has flag bit `0x1` at `+0x25` and 4 otherwise.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00272F80` |

</details>

The display orders are four tables of pointers to copies of the 32 status rows, class `0x1A`, that `0x00273BA0` builds
at `0x022C8B08 + 0x1500`, `+0x1600`, `+0x1700` and `+0x1800`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035D490` |

</details>

- `0x00273410(order)` returns a table, `+0x1700` for order 1, `+0x1600` for order 2, `+0x1800` for order 3 and `+0x1500`
  for any other order¹, and `0x00273380(mask, order)` the first status of the mask in it;
- a status counts in order 0, 1, 2 or 3 only when its byte `+0x21`, `+0x23`, `+0x22` or `+0x24` is not -1
 ², and in order 2 also when `0x003178C0` passes it for the unit;
- `0x00273160(out, flags, unit)` returns the first status of a unit in order 1 and its flag bits, for the overhead
  gauge `0x002C6F70`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027341D`-`0x00273450` |
| ² | `0x00275E40` |

</details>

`0x0035D490` runs the build `0x00273BA0(0x022C8B08)` once: bit `0x200` of `0x022C83E8` guards it and is set after it, and
every call returns `0x022C8B08`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035D496`-`0x0035D4C4` |

</details>

`0x00273BA0` builds each order as a list of 4-byte entries¹, and the Party Menu's member rows² and the Status pane³ make the same list for one unit's statuses:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00273C63`-`0x00273DB8` |
| ² | `0x00284030` |
| ³ | `0x002C573E` |

</details>

1. The member rows and the Status pane first fill n entries with `0xFEFE` (`0x002D0280(list, n)`).
2. `0x002D02C0(list, n, mask, order)` writes, for each status of the mask below n, its number, its byte for the order
   (`+0x20`-`+0x24` of its class `0x1A` record) and bit `0x1` of its `+0x25`, and answers how many have a byte other than
   `0xFF`.
3. `0x002D03B0(list, n)` sorts them by that byte, highest first (`0x00249CE0` with the comparator `0x002D0270`).

`0x002D02A0(entry, mask)` answers whether an entry is a real status with a byte and set in a mask. The member row shows
at most 11 entries and skips status `0x1D`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00284058`-`0x00284070` |

</details>

The Status pane `0x002C59D0` keeps 32 such entries at `+0xC8` and its mask at `+0x148`:

- `0x002C5810(pane, dir)` moves the pane's cursor `+0x14D` to the next entry that passes `0x002D02A0`: dir 0 and 1 step
  back and forward, 2 and 3 by the list's column count (`+0xEC`), wrapping round the 32 entries. It answers 1 when the
  cursor moved.
- `0x002C5EC0(pane, dir)` answers whether such a move finds an entry. Dir 0 and 1 answer 0 at either end of the 32
  entries; dir 3 answers 0 when entry + columns is 35; dir 2 steps by 4 and answers 0 when entry - 4 is -columns; both
  otherwise wrap by 31.
- `0x002C5900(pane, row, ..., i)` is the row painter the pane installs¹. For an empty entry it hides
  both of the row's elements; otherwise it gives the first the status's sprite cell and the second the text at
  `+0x18` of the status's class `0x1A` record², in colour 4 when the entry's third byte is set and
  5 otherwise³.
- `0x002C5660()` returns the widest text at `+0x10` of those records⁴ among the statuses that the
  nine party records hold (`0x00282DF0`: `+0x60` not negative, the mask `+0x44`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C5A7F` |
| ² | `0x002B58B0` |
| ³ | `0x002DD7E0` |
| ⁴ | `0x002B3050` |

</details>

The HP number's colour comes from the statuses present, in order 0¹: colour `0xB5` when one
has bit `0x10` at `+0x25` and `0xB6` for bit `0x8`, pulsing by `128 + 32 x sin(frame x pi / 30)`²; a status with
bit `0x2` at `+0x25` halves each channel, `c x 0x40 >> 7` in place of `c x 0x80 >> 7`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271FB0`, `0x00297D62` |
| ² | `0x00271EF0` |
| ³ | `0x00297D67`-`0x00297DAE` |

</details>

`0x00297D10(row, value, statuses)` answers 0 without drawing when the value equals the row's `+0xE0` and the row's
`+0x108` is null¹. With `+0x108` null the colour is the plain `0x80808080`²; otherwise it is the status colour above. The digit node is entry 0 of the node table `+0x60`
of the frame kept at `+0xC0`, the word table at `0x00916300` holding 0 for classes 1 to 3³, and
`0x0029F6E0` draws the value in class + 1 digits; the answer is then 1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00297D2C`-`0x00297D48` |
| ² | `0x00297D49`-`0x00297D56` |
| ³ | `0x00297DB7`-`0x00297DDA` |
| ⁴ | `0x00297DDE`-`0x00297DFB` |

</details>

### The summon gauge

While an Esper is out (`0x0037C8F0`, a jump to `0x003135C0`), the row of the member whose type equals the summon block's
`+0x2C` (`0x003200A0`, `[0x02EBF190] + 0x5AD4`) shows the summon node and `0x0029B1C0(row, left, total)` draws it as five
segments from the summon timer `+0x5AD8` and its length `+0x5ADC`¹. Lit segments pulse with
`sin(frame x pi / 60)`; the segment being used up fades by the time left in it, the first never below `0x20`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A39D`-`0x0029A407` |

</details>

`0x0029B490(row, on)` steps a six-frame mark through the frames `4`, `0x16`, `0x17`, `0x18`, `0x19` and `5` while the
record's flag bit `0x20000` is set and back while it is clear¹. `0x0029AFE0` pulses node `0xB8`'s
brightness between `0x80` and `0xFF` while flag bit `0x80` is set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029A5D9` |

</details>

### The action bar

The bar `0x00299090` keeps its state in the member's `0x20`-byte cell¹, cleared when the member's type
changes. It shows while the record's flag bit `0x200` is set or its action id `+0x5C` or issued command `+0x5E` is below
`0x4000`, and flag bit `0x40` is clear; otherwise it closes once its count `+0xCA` passes 3. Each frame
`0x002986E0(bar, record)`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028F830` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | shows the action's name (class `0x14`, `0x0029FB50`) once flag bit `0x2000` is set and the id changed; |   |
| 2 | fills to `pct = +0x3C x 100 / +0x40` percent, a maximum of 0 counting as 100, or 100 with flag bit `0x1000`; | `0x00298BD0`-`0x00298BD5` |
| 3 | on reaching 100 flashes for 8 frames with `sin(t x pi / 15)` (state 1), then fades out by 16 a frame (state 2); |   |
| 4 | blends two colour pairs from `0x002DD7E0`, each channel `c0 + (c1 - c0) x f / 256`, and cycles a four-key colour track while `0x00226BA0` answers 0:<br>• filling (state 0): `f = pct x 256 / 100`, colour `0x7A` to `0x7B` and `0x7E` to `0x7F`;<br>• flashing (state 1): `f = 128 + int(128 sin((frame - start) x pi / 15))`, `start` the frame stored at cell `+0x0C`, `0x7B` to `0x7C` and `0x7F` to `0x80`;<br>• fading (state 2): `f` the fade count, which steps by 16 to 256, `0x7C` to `0x7D` and `0x80` to `0x7E`. | `0x002752E0`<br>`0x00274870`, `0x00271E50`<br>`0x00298F9B`, `0x00298FB0`<br>`0x00298E0A`, `0x00298E23`<br>`0x00298C4C`-`0x00298CC1` |

`0x00297290` fades the bar's frame in and out by 16 a step (tracks on the stack, `0x00271AB0`).

### Choosing a new leader

Request 3 ([Menus](menus.md)) reaches `0x00290500(1)`, which runs `0x00296BE0(list, 1)`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | A list already in pick mode 2 refuses; otherwise the mode `+0xB49` becomes 1 with the handler `0x00297640`.<br>• A null list or mode 2 answers 0; a list already in mode 1 answers 1 and changes nothing. Otherwise it stores the leader index `0x0035BAE0()` at `+0xB48`, the list itself as the context `+0xB30` and the handler at `+0xB20`, and clears `+0xB4A` bit `0x2`. | `0x00296BE9`, `0x00296CAE`-`0x00296CBF`<br>`0x00296CC5`-`0x00296CF4` |
| 2 | `0x00299BD0` visits rows 0 to `n - 1`, `n` the row count byte `+0xB42`, and gives each one bit `0x1`. A row whose member has a handle, is not KO (flag bit `0x1`), has flag bit `0x40` clear and passes `0x002739D0` (`0x00320CA0(handle, &word)` answers 1 and the word has no bit of `0x80000003`, `0x002739D4`-`0x002739F2`) is offered; the others are refused: they lose bit `0x4` and get bits `0x1` and `0x2`.<br>• Each row widget, the list's `+0x240 + 0x160 x i`, then gets `0x00247930` with 2 and bit `0x80` of its flags when its kind byte `+0xDE` is 1, and `0x00247930` with 6 otherwise.<br>• The answer is a member: the one `0x003590D0()` gives when a row holds it (`0x0035BB00` of the row's byte `+0xDF`) and no refused row holds it, else the member of the first offered row, 0 when no row is offered. | `0x00299C5F`<br>`0x00299C76`-`0x00299C82`<br>`0x00299C91`-`0x00299CC0`<br>`0x00299BEC`, `0x00299C23`-`0x00299C37`, `0x00299C63`-`0x00299C8D`, `0x00299CF6`-`0x00299D01` |
| 3 | The cursor goes to the leader's row.<br>• Every row below `n` has bit `0x1`, offered or refused, so a leader index from 0 to `n - 1` always keeps the cursor (`ax & 1`, `0x00296D32`), even when the leader's own row is refused.<br>• Only a leader index outside the rows can fail that test: -1, or `n` or more. The rebuild `0x0035BC50` leaves such an index when no listed member is the leader: it keeps the old index, -1 at first, unless that is above the new member count.<br>• When the word tested for such an index has bit `0x1` clear, the search `i = i + 1 < n ? i + 1 : 0` stops at row 0 on its first step; with `n` = 0 it does not run and the cursor index stays the leader index.<br>• The row gets bit `0x4`; `0x0035BB00` is called for the leader's index, and after the search also for the cursor's, and its answer is not used.<br>• The header `+0xB38` closes with `0x00244DD0`. It clears `+0xB4A` bit `0x1` and sets it again when `0x0029C9D0` answers 0.<br>• It then runs `0x003678F0`, which writes `0x8000`, no position, to the hand cursor's words at `0x022CBE38`, `0x022CBE3A` and `0x022CBE4C`-`0x022CBE52` and its trail words `0x022CBE76`, `0x022CBE7A`, `0x022CBE7E` and `0x022CBE82`, and 0 to the word `0x022CBE3E` and the byte `0x022CBE70`. After the focus it sets `+0xB4A` bit `0x80` and answers 1. | `0x00296CD1`, `0x00296D32`-`0x00296D42`<br>`0x0035BD66`, `0x0035BE72`-`0x0035BE90`<br>`0x00296D47`-`0x00296D91`<br>`0x00296D0C`-`0x00296DB7`<br>`0x00296D07`<br>`0x003678F0`-`0x0036793E`<br>`0x00296DBC`-`0x00296DF5` |
`0x00296BE0(list, 0)` undoes it: the header reopens, the focus is given up, the overlay closes and every row loses
bits `0x1`, `0x2`, `0x4` and `0x80`.

It does so only in mode 1; in another mode it answers 1 and changes nothing¹. In mode 1 it
reopens the header through `0x00246AC0`, clears `+0xB4A` bit `0x80`, runs `0x00290630`, sets the mode to 0, gives up the
focus², closes the overlay at `+0xC0` only when one is there³, clears
`+0xB4A` bit `0x1` and the rows' bits, sets the handler `+0xB20` to 0 and answers 1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00296BFE`-`0x00296C05` |
| ² | `0x002470C0` |
| ³ | `0x00273A20`, `0x00244F00` |
| ⁴ | `0x00296C0B`-`0x00296CA3` |

</details>

### The buttons

In either mode the list's input turn runs `0x0029B870` and keeps the answer at `+0xB43`¹. The first turn
only plays sound 4² and sets bit `0x2` of `+0xB4A`³. The turn is the list's message
10; past the first turn it dispatches on the answer only in mode 1 (`+0xB49`): answer 2 runs the confirm sequence,
answers 3, 4, 5, 6 and 8 share the cancel sequence, and 7 and every other answer do nothing (`0x0029BFC9`-`0x0029BFF2`,
the table at `0x0029C510`). Each press is offered to the handler `+0xB20`, which may refuse it⁴:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00296570` |
| ² | `0x0029BFB5` |
| ³ | `0x0029BFA7`-`0x0029BFBA` |
| ⁴ | `0x0029B790` |

</details>

| Press | Answer |
|---|---|
| cancel (`0x01E0C2A4`) | `3` |
| Square | `8` |
| Left or Right | `6` |
| confirm (`0x01E0C2A0`) | `2` |
| L1, R1 | `4`, `5` |
| Up, Down, a wheel notch | moves to the next offered row, 1; at an end, 7 |

Up and Down wrap on a new press and stop at the ends on a repeat¹; the wheel counts as a repeat².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002975B0` |
| ² | `0x001E0A10`, `0x001E0E30` |

</details>

### The leader handler

`0x00297640(list, answer, member, row)` decides for mode 1:

| Answer | Result |
|---|---|
| 1, moved | the target window shows the member (`0x0029B440`) and sound 1 plays |
| 2, confirm | sound `0x15` on an offered row; sound 5 and a refusal on a refused one |
| 3, cancel | allowed with sound 3 when the current leader can still lead (`0x00299B90`, `0x0035BC30`); else sound 5. The test is `0x00299B90` on the leader index `[0x022C8060 + 0x14]`: the record has a handle, flag bits `0x1` and `0x40` clear, and `0x002739D0` passes it (`0x002976BC`-`0x002976CC`, `0x00299B94`-`0x00299BC4`); the call to `0x0035BC30` after it only reads bit `0x4` of `0x022C8060`, and its answer is not used (`0x002976CE`) |
| `6` | sound 5, refused |
| `0` | allowed, with no sound (`0x002976B2`) |
| `4`, `5`, `7`, `8` | refused |

An allowed confirm makes the row's member the leader (`0x0035BAA0` with its type), then `0x0035C100(1)`, `0x0035DA80`,
`0x003C93E0(0)`, `0x0035C080` and `0x0035C050(0)`¹; an allowed cancel closes the mode through
`0x0035D8D0`, then `0x003C93E0(0)` and `0x0035C080`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029C008`-`0x0029C033` |
| ² | `0x0029C03F`-`0x0029C058` |

</details>

`0x0035D8D0` does nothing unless `0x002904B0()` answers 1, the qword `+0x10F78` of the object `[0x0209BE80]` being set. It
then runs `0x00290450(1)`, stores 0 in `0x022C8380`, runs `0x00290500(0)`, clears bit `0x4` of `0x022C8060` and runs
`0x00252D90` and `0x00254980(0)`¹. Last it goes through what the status word `0x022C83E8` shows: bit
`0x10` calls `0x002548F0(1)`; bit `0x1` calls `0x00254940(1)`, after which bit `0x10` is cleared; bit `0x2` calls
`0x00254850(1)`, after which bits `0x1` and `0x10` are cleared².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035D8D4`-`0x0035D90A` |
| ² | `0x0035D90F`-`0x0035D96F` |

</details>

Before it stores the type, `0x0035BAA0`¹ runs `0x003C8950`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029C011` |
| ² | `0x0035BAB0` |

</details>

Moving the cursor in this mode shows the member in a member window. `0x0029B440(member)` rings the member
(`0x002BE080(2, member)`, `0x0029B448`-`0x0029B44F`), calls `0x00290CA0(0)`, `0x0035C150(4, member)` and `0x003C93E0(member)`¹, builds the window when it is not there² and, when that answers
non-zero, hands it the member's handle³, which `0x00296960` shows while the window's `+0x710` is
still 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029B454`-`0x0029B469` |
| ² | `0x002906D0`, `0x0029B46E` |
| ³ | `0x00290680`, `0x0029B47E` |
| ⁴ | `0x0029696A`-`0x00296976` |

</details>

While `+0x710` is 0, `0x00296960` runs `0x0029B550` on the window's `+0x648`, gives what `0x005C5230(handle)` answers to the
node `+0x180` through `0x002475D0`, and writes the byte 9 to `+0x414` and `+0x5F4`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00296978`-`0x002969BF` |

</details>

`0x0029B550(row, handle)` picks what the row shows by the type t that `0x00272EE0(handle)` answers: the word `+0x60` of
the one among the first four party entries¹ whose dword `+0x04` is the handle, or 6 when none has it². It works on four nodes of the panel `[[[row + 0x60] + 0x28] + 0x18]`, A to D, the qwords
`+0x00`, `+0x08`, `+0x10` and `+0x18` of the panel's `[+0x60]`, by bit `0x1` of each node's dword `+0x08`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BB20` |
| ² | `0x00272EEA`-`0x00272F18` |
| ³ | `0x0029B56C`-`0x0029B5A7` |

</details>

- `0x00254560(3)` non-zero, t = 6 or t of `0x1A` or more: the bit is cleared in all four¹.
- t from 7 to `0x19`: it is set in A, B and D and cleared in C².
- Any other t: it is set in A, B and C and cleared in D, and C gets sprite t of its table `[+0x20]`: the number at
  `+0x0A`, the sprite's byte `+0x07` at `+0x39`, the sprite's width w and height h at `+0x10` and `+0x12`, and
  `[+0xC0] + [+0xC4] - w` and `[+0xC2] + [+0xC6] - h` of the row at `+0x0C` and `+0x0E`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029B6AD`-`0x0029B6D7` |
| ² | `0x0029B5CB`-`0x0029B5FE` |
| ³ | `0x0029B607`-`0x0029B6A7` |

</details>

`0x002906D0` builds the window in place at `[0x0209BE80]` + `0xAB30`, a `0x720`-byte widget with procedure `0x002985D0`¹, only while bit `0x2000` of `[0x0209BE80]` + `0x10F68` is clear, and then sets that bit². It answers 0 without the manager `[0x0209BE80]`, and when the window exists³ with
its `+0x710`, the manager's `+0xB240`, equal to 1; otherwise it answers 1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00296940` |
| ² | `0x00290707`-`0x00290726` |
| ³ | `0x00273A20` |
| ⁴ | `0x002906DB`-`0x00290730` |

</details>

`0x00290680` does nothing without the manager, with bit `0x2000` clear or with no window¹; its
hand-over is the jump to `0x00296960`². `0x00290630` has the same three gates³ and its
close is the jump to `0x00296490`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029068F`-`0x002906AE` |
| ² | `0x002906C5` |
| ³ | `0x0029063B`-`0x0029065B` |
| ⁴ | `0x0029066F` |

</details>

On message 1 the window builds its `0x650`-byte panel in place at `+0xC0` (procedure `0x00298250`,
`0x0029867A`-`0x00298686`), stores the release hook `0x00290610` at `+0x08`¹, attaches the panel² and first shows the controlled character³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00298690`-`0x00298697` |
| ² | `0x002986A5` |
| ³ | `0x0035BAD0`, `0x002986AA` |

</details>

Message 1 starts by writing the window's size words `+0x9C` and `+0x9E` from the dwords at `0x01E0C1D8` and `0x01E0C1DC`,
with the dword `+0x98` zeroed¹, and ends by opening the panel and then the window with
`0x00246AC0`². Message 18 closes the panel through `0x00245020` when it exists³. Messages 1, 2 and 18 answer 0; every other message goes to the default handler `0x005C5230`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00298644`-`0x00298669` |
| ² | `0x002986B9`-`0x002986C8` |
| ³ | `0x002985F7`-`0x00298613` |
| ⁴ | `0x002985EA`-`0x002985F2` |

</details>

The panel's procedure `0x00298250` answers 0 to messages 2 and 15 and does nothing for them, hands any
message other than 1, 2 and 15 to `0x005C5230`, and builds on message 1¹. It first makes a `0xC0`-byte part in place at the panel's `+0x588` with procedure
`0x0017CDE0`², gives it the answer of `0x002735E0(3)` through `0x00247570`,
and asks `0x002432B0(part + 0x50, [[0x0209AC30] + 8], 0xE, part)` for a record³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00298259`-`0x0029827A`, `0x002985B8` |
| ² | `0x00245000`, `0x00298284`-`0x002982AE` |
| ³ | `0x002982B3`-`0x002982E3` |

</details>

The panel's dword `+0x98` becomes 0 and its words `+0x9C` and `+0x9E` the low words of `0x01E0C1D8` and
`0x01E0C1DC`; the part's words `+0x98` to `+0x9E` take the record's words `+0x04` to `+0x0A`¹. From the first node of the part's list `+0x60` the panel keeps the words
`+0x0C` and `+0x0E` at its `+0x580` and `+0x582`²; from the second node it
keeps the same two words, less those two, at `+0x584` and `+0x586`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002982E8`-`0x00298353` |
| ² | `0x0029835A`-`0x00298369` |
| ³ | `0x0029842D`-`0x00298464` |

</details>

The sixth node's pointer `+0x18` leads to an object with a list `+0x60` of its own; the words `+0x0C`
to `+0x12` of that list's third node go to the panel's `+0x648` to `+0x64E`¹.
`0x0035C430` is called with the answer of `0x0035BB50`². The third node's pointer
`+0x18` names an object whose word `+0x9A` gets 4 added; bit `0x1` of the dword `+0x08` of the second
node of that object's list is cleared, and the list's first node gets the answer of
`0x002F9860(0x4A49)` at `+0x18` and the answer of `0x0020E620(0)` at its dword `+0x20`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00298370`-`0x002983BD` |
| ² | `0x002983C4`-`0x002983CB` |
| ³ | `0x002983D0`-`0x0029842A` |

</details>

Then `0x00247930(part, 0x5A)`, `0x00244960(panel, part)` and `0x00247930(panel, 0x64)` run¹. A second part, `0x4C0` bytes with procedure `0x002985C0`, is made in place at
the panel's `+0xC0`². `0x003EE8C0(panel + 0xC0, 0x002F9860(0x4C6), 0, 0)` and
`0x0029CD00(0x002F9860(0x4C6), 0, 0.88, a, b)` follow, 0.88 being the float `0x01E0CF94` and a and b the
addresses of two stack dwords³. The dword `0x01E0C34C` is added to the first of
them when `0x00254A10` answers non-zero, and `0x01E0C350` otherwise⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00298443`-`0x00298483` |
| ² | `0x00298488`-`0x0029849E` |
| ³ | `0x002984A3`-`0x002984EB` |
| ⁴ | `0x002984F0`-`0x0029850C` |

</details>

`0x0035BAD0` is called and its answer handed to `0x005C5230`, whose 0 goes to `0x002475D0` with the second
part¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00298510`-`0x00298521` |

</details>

The second part's words are then set: `+0x98` to the record's word
`+0x04` plus the panel's `+0x580`, `+0x9A` to the record's word `+0x06` plus the panel's `+0x582`,
`+0x9C` to the larger, compared signed, of the first stack dword after that add and the word `+0x10` of
the first part's first node, and
`+0x9E` to the low word of `0x01E0C554`¹. `0x00244960(panel, second part)` and
`0x00247930(second part, 0x64)` end the build, which answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00298526`-`0x0029858E` |
| ² | `0x00298596`-`0x002985BF` |

</details>

The fourth argument of both `0x00245000` calls is 0¹. A null first part is
tested before each use of its list, and the node pointer is then taken as 0 with no further test².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029829C`, `0x00298488` |
| ² | `0x00298312`-`0x0029831A`, `0x00298370`-`0x00298378`, `0x002983D0`-`0x002983D8`, `0x0029842D`-`0x00298435`, `0x0029852B`-`0x00298537` |

</details>

A null `+0x18` in the sixth node leaves the node pointer 0, which is then read¹. A null `+0x18` in the third node skips the 4 and the list read, and the node
pointers that follow are 0². The panel's three stores, the first part's four and
the second part's four are skipped for a null pointer³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00298386`-`0x0029838E` |
| ² | `0x002983E6`-`0x0029840C` |
| ³ | `0x002982F9`-`0x002982FC`, `0x00298332`-`0x00298335`, `0x00298565`-`0x00298568` |

</details>

Ending the leader choice runs `0x00290630` (`0x00296C28` in `0x00296BE0`, and `0x0029C455`), which closes the panel¹ and sets `+0x710` to 1². On its next message 2 the window finds the panel gone and tears
itself down³. The release gives the storage back by clearing `+0xA2` and runs the hook⁴, which clears bit `0x2000`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002964B5` |
| ² | `0x002964BA` |
| ³ | `0x00298620`-`0x00298637` |
| ⁴ | `0x002483E5`-`0x00248405` |
| ⁵ | `0x00290617` |

</details>

### Picking a party member as a target

The battle menu turns the list into its cursor for a target list of party members through `0x002904D0(page, start)`,
which runs `0x00297170`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | In mode 1 it refuses. Otherwise `+0xB50` points at the target page, `0x0029AEF0` offers the rows whose member is on the page and refuses the others and those whose entry has flag bit `0x2`, the greyed bit, and `0x0029AE50` puts the cursor on entry `start`.<br>• A null list or mode 1 answers 0. It first sets `+0xB4A` bit `0x2`.<br>• `0x0029AEF0(list, page)` first gives every row below `0x0035BB60()` bits `0x80` and `0x2` and clears its bits `0x1` and `0x4`. A row whose member is one of the page's `+0x40` entries, 8 bytes each from `+0x50`, gets bit `0x1` and loses bit `0x2` unless the entry's flags `+0x04` have bit `0x2`.<br>• The answer is the last row whose entry has flag bit `0x1`, or -1. | `0x00297180`, `0x00297233`-`0x0029723A`<br>`0x00297240`<br>`0x0029AF47`-`0x0029AF5B`<br>`0x0035BB00`<br>`0x0029AF62`-`0x0029AF98`<br>`0x0029AF02`, `0x0029AF9F`-`0x0029AFA3`, `0x0029AFC7` |
| 2 | The list takes the focus with mode 2.<br>• A list already in mode 2 is only refreshed; otherwise it takes the focus, sets mode 2 and clears the answer `+0xB43`, and either way answers 1. | `0x002470D0`<br>`0x0029725E`-`0x0029727D` |
| 3 | `0x002904D0(0, 0)` ends it: the frame at `+0x180` closes, the focus is given up and the marks are cleared.<br>• The frame closes only when one is there, and then `+0xB4A` bit `0x100` is cleared. The rest happens only in mode 2: the focus is given up, the mode becomes 0, every row loses bits `0x1`, `0x2`, `0x4` and `0x80`, and `+0xB50` is cleared. It answers 1. | `0x0029719B`-`0x002971BC`<br>`0x002470C0`<br>`0x002971C3`-`0x00297218` |

The menu works the list through small calls:

| Call | Does |
|---|---|
| `0x00290590(page)` | refreshes the offered rows (`0x00296A10`); nothing when there is no list (`0x002905A1`-`0x002905AA`) |
| `0x00290490` | the page entry under the cursor, or -1 (`0x00296580`) |
| `0x00290520`, `0x002905B0` | read and set the last answer `+0xB43` (`0x00296570`) |
| `0x00290470` | 3 when the list pointer `[0x0209BE80]` + `0x10F78` is null, else 0 (`0x00290477`-`0x00290485`) |
| `0x002969F0(list, handler, context)`, `0x002969E0(list, hook)` | set the handler `+0xB20` with its context `+0xB30`, and the draw hook `+0xB28` |
| `0x00296ED0(list, on)` | sets bit `0x100` of `+0xB4A`, which opens the frame `0x0029C770` round the rows; off clears the row marks |
| `0x00296E00(list, handle)` | for the first member `i` below the row count `+0xB42` whose handle, the dword at `0x022C8084 + i x 0xC0` (`0x0035D320()` gives `0x022C8060`), is `handle`, writes the word 3 at `+0x1A` of the cell pointer `+0x880 + i x 0xD8`; it writes nothing for a null list, a count of 0 or no match, or when the pointer `+0x880` (row 0's, not row `i`'s) is null (`0x00296E00`-`0x00296E6E`) |

The frame and the leader-mode overlay `0x0029C9D0` take their box from `0x002974E0`: the first row of kind 1, stretched
over the height of all rows.

`0x002974E0(list, box)` walks the rows below the count `0x0035BB60()` for the first whose kind byte `+0xDE` is 1 and
writes four words from that row's node, the qword `+0xD0` of its `+0x60`¹: x, the node's
`+0x0C`; y, the header layout's word `+0x06` less `(+0xB42 - 1) * word +0x0C`, plus the node's `+0x0E`; the width, the
node's `+0x10`; the height, `+0xB42 * word +0x0C` of the row's `+0x58`, less the node's `+0x12`². With no row of kind 1 or an empty party it writes nothing.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002974F8`-`0x0029752E` |
| ² | `0x00297532`-`0x00297595` |

</details>

`0x0029C9D0(list)` answers 0 when the overlay at the list's `+0xC0` already exists¹. Otherwise it
builds a `0xC0`-byte widget there with procedure `0x005C5230`², fills its box `+0x98`, the list's
`+0x158`, from `0x002974E0`, calls `0x002475D0` with 0, `0x00247930` with 9 and `0x00247570` with what `0x002735E0(0)` answers,
attaches it³ and opens it⁴⁵. It then calls `0x00247930` with `0xB` on
each row part at `+0x7C0 + 0xD8 x i`, `i` below `+0xB42`, and answers 1⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029C9E7`-`0x0029C9F0` |
| ² | `0x0029C9FD`-`0x0029CA0F` |
| ³ | `0x00244960` |
| ⁴ | `0x00246AC0` |
| ⁵ | `0x0029CA14`-`0x0029CA5A` |
| ⁶ | `0x0029CA61`-`0x0029CA9B` |

</details>

`0x0029B120(list, row)` raises one row and its bar above the others (priorities 2 and 3 against 4 and 5), for the
moving pointer `0x0029C850`.

## Layouts

<details>
<summary>Show the memory layouts</summary>

The counter record, `0x58` bytes, two per member at `0x0209BF40`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i32` | from | start value x 16 |
| `+0x04` | `i32` | to | target value x 16 |
| `+0x08` | `i32[3]` | points | the three points between |
| `+0x14` | `i16` | t | progress, 0 to `0x400` |
| `+0x16` | `i16` | step | `0x400` / length in frames |
| `+0x26` | `u16` | flags | bit `0x1` at rest, bit `0x2` registered |
| `+0x28` | `CounterRecord*` | next | in the HUD's list |
| `+0x30` | `CounterRecord*` | prev | |
| `+0x38` | `fn*` | callback | messages 0 to 6 |
| `+0x48` | `PartyMemberStatusRecord*` | record | the member |
| `+0x50` | `i32` | shown | the value drawn |

The list widget `0x0029BE50`, `0xB68` bytes:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0xB20` | `fn*` | pressHandler | the handler each press is offered to (The buttons): `0x0029B790` and `0x0029B870` call it with the context `+0xB30`, the answer and the byte `+0xB48` (`0x0029B7AA`-`0x0029B7B9`, `0x0029B899`-`0x0029B8BC`), and a return of 0 refuses the press; with no handler every press is taken (`0x0029B79E`-`0x0029B7A0`). `0x002969F0` sets it with its context (`0x002969F5`, `0x002969FC`): the battle menu installs `0x0027E3E0` (`0x00279C12`-`0x00279C1C`) and clears it with 0 (`0x00276E9E`, `0x00278F52`, `0x00279C3C`, `0x0027A88C`) |

The row widget `0x0029A0A0`, `0x160` bytes, four at the list's `+0x240`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0DC` | `u8` | hpFrame | the HP frame in use (What a row shows): 1 for values below 100, 2 below 1000, 3 for 1000 and above, of the larger of HP and the cap `+0x28`; `0x00297710` stores it (`0x00297751`) and swaps the frame's nodes only when it changes (`0x0029773E`-`0x00297747`). The HP digit draws `0x00297D10` and `0x00297E70` take their digit node from the tables `0x00916300` and `0x00916308` by it and draw frame + 1 digits (`0x00297DC3`-`0x00297DE8`, `0x00297E89`-`0x00297E9F`, `0x00297F1D`), and the HP flash `0x002994E0` picks its nodes by it (`0x00299522`) |
| `+0x0F0` | `u8[24]` | statusCycle | the status cycle record, below; `0x00297FE0` passes `+0xF0` to `0x00272F80` (`0x00298014`, `0x00298036`) |
| `+0x112` | `i16` | dimFade | the fade of nodes 0-2 for flag bit `0x80` (Row effects): `0x00298130` adds `0x20` a frame up to `0x100` while the bit is set and takes `0x20` off down to 0 once it is clear (`0x00298145`-`0x0029817A`), then gives the alpha of each of the four corner colours of nodes 0-2 the value `a x (0x100 - t) / 256` (`0x00298182`-`0x00298241`) |
| `+0x118` | `i16` | noStatusNode | 4: the node of the child layout at node `+0xE0` that is drawn (its `+0x08` bit `0x1`) only while no status is shown, `+0x100` = 0 (`0x0029A982`-`0x0029A9A7`, `0x0029ABAE`-`0x0029ABD7`); `0x00297880`, choosing the MP frame, writes it with `+0x11A` as the dword `0x10004` (`0x00297A6A`, `0x00297B5A`) |
| `+0x11A` | `i16` | mpDigitNode | 1: the node of the same child layout that `0x0029A8E0` draws the MP number into as three digits when it differs from `+0x138` (`0x0029A904`-`0x0029A925`), and the first of the nodes n, n + 1 and n + 2 round which `0x002996E0` draws the MP flash (`0x0029972B`-`0x0029975E`, `0x002997A9`) |
| `+0x128` | `i32` | markStep | the step of the six-frame mark of `0x0029B490` (The summon gauge): 1 more each call up to 11 while the record's flag bit `0x20000` is set, 1 less down to 0 while it is clear (`0x0029B4F1`-`0x0029B51D`); the frame shown is entry step / 2 of the six, written to node 0 of the child layout at node `+0xE0` (`0x0029B523`-`0x0029B535`) |
| `+0x148` | `u32[3]` | mpBarLevel | one level per MP bar, 0 to `0x100`: each draw `0x0029A930` adds 16 to bar i's while i is below the charges `+0x86` and takes 16 off otherwise (`0x0029ACD0`-`0x0029ACEC`), and colours the bar from its three-key track at that level (`0x00271AB0` at `0x0029AD1C`, `0x0029AD21`-`0x0029ADF4`); the loop runs over the bar count `+0x87`, 1 to 3 (`0x0029AB51`-`0x0029AB8F`, `0x0029ADF9`-`0x0029AE09`) |

The status cycle record at the row's `+0xF0`, stepped by `0x00272F80(record, 30, 0, 0, 0)`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00272F60` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | mask | statuses to show: the member's status presence word `+0x44`, copied in each frame by `0x00297FE0` (`0x0029802A`) |
| `+0x04` | `u32` | counted | the mask at the last count: when the mask differs from it and either nothing was counted or the period has moved on, `0x00272F80` stores the mask here, counts again and sets `+0x08` to -1 (`0x0027302D`-`0x0027305C`) |
| `+0x08` | `i16` | shown | the period being shown, from the frame counter `0x0208F570` (`0x00273012`-`0x0027302A`, stored at `0x00273099`); -1 after a count (`0x00273058`), 0 when nothing counts (`0x00273067`). With `n` counted, `p = max(d - 6n + 6, 12)` frames for the second argument `d` (30 here) and `b = ceil(d / p)` blank periods, at least 1, the period is `((0x0208F570 - start) mod ((n + b) x p)) / p`, unsigned, `start` being the fourth argument, taken as 0 after a count (`0x00272FC0`-`0x0027302A`, `0x00273055`) |
| `+0x0A` | `i16` | count | statuses counted (`0x00275E40`, stored at `0x00273051`); it sets each status's period, `max(36 - 6n, 12)` frames (`0x00272FC0`-`0x00273000`), and 0 shows nothing (`0x00273061`) |
| `+0x10` | `void*` | status | the status row shown, or 0: in period k at or past `b`, counted status k - `b` of the mask in the order, from 0 (`0x002730A3`-`0x0027314B`), and 0 in the blank periods (`0x002730A1`) and when nothing counts (`0x0027306B`); `0x00297FE0` shows its text `0x46B7` plus `+0x98` and its colour from `+0x25` bit `0x1` (`0x0029803B`-`0x002980B8`), and answers 1 when a mark appeared or went (`0x00298020`, `0x0029804C`). While something counts it is written only when the period changes (`0x0027308C`-`0x00273093`); while nothing counts it is written 0 on every call (`0x00273061`-`0x0027306B`). The walk takes the 32 rows of the order `0x00273410(order)`, a row counting when its id `+0x98` has its bit in `+0x04` and it passes the order's test; when the walk ends before that one, the first counted row is shown (`0x002730C0`-`0x00273146`) |

### The gil window

The gil window is the `0xF8`-byte widget kept at `0x0209C4C8` with procedure `0x002A1FB0`; the script verb
`fs_foodwinopen` opens it through `0x002A1D40`, and `gillwinstart` and the shop's trade¹ start its count
through `0x002A1DC0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0056D4D9` |

</details>

`GilWindow` (`0xF8` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x002A1FB0` |
| `+0xC0` | `u32` | countFlags | bit `0x1` (with bit `0x2` tested as the pair 3): a gil count is running, set by `0x002A1DC0` (`0x002A1E47`-`0x002A1E60`), which also clears bits `0x3E` and so picks curve 0 in the bits under mask `0x3C`; the tick clears bits `0x3` when the count ends (`0x002A238A`) and passes bits `0x3C` to `0x00248F40` as the curve (`0x002A231F`-`0x002A2344`). `0x002A1DC0` refuses a new count (`0x002A1DE6`) and the idle test `0x002A2620` answers 0 (`0x002A262C`) while bits `0x3` are set |
| `+0xC4` | `i32` | countFrom | the gil shown when the count started: `0x002A1DC0` copies the shown amount `+0xEC` (`0x002A1E41`); the tick shows countFrom + countBy x t (`0x002A2352`-`0x002A2380`) and countFrom + countBy at the end (`0x002A2391`) |
| `+0xC8` | `i32` | countBy | the gil change being counted: `0x002A1DC0` stores the change `0x002524C0` allows, the request, or the shown gil itself when the total would fall below 0, cut to 99,999,999 less the shown gil when the sum would pass 99,999,999 (`0x002524DC`-`0x002524F8`) (`0x002A1E5A`); read by the tick (`0x002A2349`) |
| `+0xCC` | `u32` | countFrames | the count's length in frames: `0x002A1DC0` sets `0x15`, 21 frames (`0x002A1E72`); the tick passes it to `0x00248F40` (`0x002A2338`) |
| `+0xD0` | `u32` | countStart | the frame counter `0x0208F570` when the count started, stored by `0x002A1DC0` (`0x002A1E6C`); the tick passes the frames since then to `0x00248F40` (`0x002A2331`) |
| `+0xD4` | `u8[4]` | pad0D4 | read and written by no function; nothing fixes its width |
| `+0xD8` | `void*` | limitDialog | the message window state 3 opens with message `0x856` through `0x00241C90` (`0x002A2234`-`0x002A2296`); state 4 waits until it is 0 (`0x002A220E`). The command message 12 sets it to 0 (`0x002A21AB`) and state 4 clears it again (`0x002A2228`) |
| `+0xE0` | `void*` | layoutBlock | the layout block the window places itself from: the creation record's first qword (`0x002A257F`), or the menu layout block [`0x0209AC30`] + `0x90` when that is 0 (`0x002A25B3`-`0x002A25C1`); the opening and the tick resolve its `+0x20` (`0x0020E600`) and read entry `+0xE8`'s x, y, width and height (`0x002A207B`-`0x002A20CC`, `0x002A24FD`-`0x002A2527`) |
| `+0xE8` | `i16` | layoutEntry | the 20-byte entry of the layout block the window uses: from the creation record's `+0x08` (`0x002A258A`), 0 with the default block (`0x002A25CA`); read at `0x002A208A` and `0x002A2504` |
| `+0xEA` | `u16` | mode | from the creation record's `+0x0A` (`0x002A2575`; 3 from fs_foodwinopen's creator `0x002A1D40`). Mode 1 makes the tick show the party's gil, GameState_GetGil `0x00253690`, every tick (`0x002A21CA`-`0x002A21D9`); mode 3 picks the frame `0x00916408` over `0x00916430` (`0x002A20FB`); any other mode hides layout items 0 and 3 by clearing bit `0x1` of their `+0x08` (`0x002A211D`-`0x002A213A`) |
| `+0xEC` | `i32` | shown | the gil amount drawn: from the creation record's `+0x0C` (`0x002A256B`), the opening value `0x002A1D40` passes; mode 1 refreshes it each tick (`0x002A21D9`); a count moves it (`0x002A2380`, `0x002A2394`). The tick draws it as 8 digits in layout item 6 (`0x0029F6E0`, `0x002A23B7`, `0x002A23DC`); `0x002A1DC0` tests it plus the change against 99,999,999 and starts the count from it (`0x002A1DF3`, `0x002A1E3B`) |
| `+0xF0` | `i16` | pauseFrames | frames left after a count: state 2 sets 24 (`0x002A22B5`); state 1 plays sound `0x1A` (`0x00249C60`) and `0x0024A1A0`([`0x01E0CDCC`]) at 20 (`0x002A22C1`) and counts it down (`0x002A22E0`, `0x002A22E7`); state 4 sets it to 0 with the state and overflow bytes in one dword store of `0xFF0000` (`0x002A221E`) |
| `+0xF2` | `i8` | state | the count's state: 0 counting (set by `0x002A1DC0`, `0x002A1E50`), 2 count done (`0x002A1E2E` when the allowed change is 0, `0x002A239A` at the end), 1 pausing (`0x002A22AE`), 3 the limit message is due (`0x002A2313`), 4 waiting for it (`0x002A229D`; the command message 12 also sets 4, `0x002A21A4`), -1 idle (`0x002A2300`, `0x002A221E`, and the construct message's word store `0xFF`, `0x002A25A5`). The tick dispatches on it (`0x002A21DF`); the idle test `0x002A2620` answers 1 only for -1 (`0x002A2638`) |
| `+0xF3` | `u8` | overLimit | 1 when the shown gil plus the requested change passes 99,999,999, else 0: `0x002A1DC0` (`0x002A1DFF`-`0x002A1E1A`); after the pause the tick goes to state 3, the limit message, when it is set, and to idle otherwise (`0x002A22F5`). Set to 0 by the construct message (`0x002A25A5`) and by state 4 (`0x002A221E`) |
| `+0xF4` | `u8` | caption | from the creation record's `+0x10` (`0x002A2595`; 2 from `0x002A1D40`): non-zero hides layout item 14 and puts message `0x4B55` (for 1) or `0x4B56` (otherwise) in item 5 (`0x002A213E`-`0x002A217E`), and lets the tick slide the window back to its layout y (`0x002A24D4`); `0x002A1DC0` refuses a count while it is non-zero (`0x002A1DD9`) |
| `+0xF5` | `u8` | placedUnderMask | 1 once the window has been put under the conversation window's mask widget [`0x0209C610`]: set when the window opens with that widget present (`0x002A206F`) and by the tick's first placement under it (`0x002A243E`, `0x002A2457`); while it is 1 the tick slides the window to the mask's y less the window's height (`0x002A246A`-`0x002A24AB`) |
| `+0xF6` | `u8` | maskHold | set to 1 every tick the mask widget [`0x0209C610`] exists (`0x002A24B0`); once the mask is gone the tick counts it down (`0x002A24BC`-`0x002A24C9`) and slides the window back to its layout y only after it is 0 |
| `+0xF7` | `u8` | bottomAnchor | from the creation record's `+0x11` (`0x002A259F`; 0 from `0x002A1D40`): non-zero places the window at the screen height [`0x01E0C1DC`], 1080, less its height less `0x002C9430`(`0x81`) plus 12 when it opens (`0x002A209F`-`0x002A20F4`), and with `0x002C9430`(1) each tick while it is not running (`0x002A23EB`-`0x002A2426`) |

`0x002A1D40` creates the window through `0x00244F50(0xF8, 0x002A1FB0, record)` only while `[0x0209C4C8]` is null and otherwise
does nothing¹. `0x002A1DC0` does nothing when `[0x0209C4C8]` is null². The
idle test `0x002A2620` answers 1 when there is no window, and its state test is signed: 1 for a state of -1 or below³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A1D53`-`0x002A1D9B` |
| ² | `0x002A1DC6`-`0x002A1DD3` |
| ³ | `0x002A2620`-`0x002A2641` |

</details>

The procedure `0x002A1FB0` handles five messages, 1, 2, `0xC`, `0x10` and `0x12`, and answers 0 for each; any other
message goes to `0x005C5230`, whose answer it returns¹. Message 1, the construct, stores the
window at `0x0209C4C8`², fills the fields above, clears bit `0x800` of `+0x40` and sends the window message
`0x10` through the pointer at its `+0x00` when that is set³. Message `0xC` sets the state to 4
and the dialog pointer `+0xD8` to 0⁴. Message `0x12` writes 0 to `0x0209C4C8`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A1FCC`-`0x002A1FFB` |
| ² | `0x002A2561` |
| ³ | `0x002A25D1`-`0x002A25F9` |
| ⁴ | `0x002A21A2`-`0x002A21AB` |
| ⁵ | `0x002A2000`-`0x002A2002` |

</details>

Message `0x10`, the opening, decodes record 0 of the layout block `[0x0209AC30] + 0x90` into the window's `+0x50`¹, places the box, and ends with `0x00247930` called with `0x65` and
`0x00246AD0([0x0208EA28], window)`². Message 2, the tick, does nothing unless `0x001EDEC0` answers
non-zero for the dword `+0xB4`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A200E`-`0x002A2026` |
| ² | `0x002A2181`-`0x002A2198` |
| ³ | `0x002A21B7`-`0x002A21C4` |

</details>

Both slides are `0x002468A0(window, x, y, 1, 100)` with x the box word `+0x98`, and each runs only while bit `0x1` of
`+0x80` is clear and the box y `+0x9A` differs from the target¹. The
slide back to the layout y also needs bits `0x10` and `0x20` of `+0x7C` clear², the same test
the bottom anchor's tick placement makes³. The limit dialog's record holds the text of message
`0x856`, the parent `[0x0208EA28]`, the window as owner, the byte 2 and the dword `0x51B`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A246A`-`0x002A24AB`, `0x002A2514`-`0x002A2553` |
| ² | `0x002A24E1`-`0x002A24F7` |
| ³ | `0x002A23F4`-`0x002A2406` |
| ⁴ | `0x002A2234`-`0x002A2291` |

</details>

### The location panel

The location panel is the `0xF0`-byte widget kept at `0x0209C300` with procedure `0x0029C530` that `0x00297100` shows
instead
of the list (The list and its rows above). On message 1 it decodes record `0x14` of the layout file at
`[0x0209AC30] + 8` into its `+0x50`¹ and fills three nodes:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002432B0`, `0x0029C589`-`0x0029C5B5` |

</details>

- node 3, the name of the field's region¹: of the transition field when gate `0x5E` answers non-zero,
  of the current field otherwise²;
- node 4, the area name of the current field³;
- node 5, the frame `0x002543D0` gives for the field's group⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003778B0` |
| ² | `0x0029C602`-`0x0029C64A` |
| ³ | `0x00377B60`, `0x0029C65A`-`0x0029C679` |
| ⁴ | `0x0029C699`-`0x0029C6A6` |

</details>

It keeps a copy of the two text nodes' colour and rectangle, which nothing reads back.

Message 1 also copies the decoded record's words `+0x04`, `+0x06`, `+0x08` and `+0x0A` to the panel's box `+0x98` to
`+0x9E`¹, stores `0x0020E620(0)` at `+0x20` of each text node beside the text pointer at `+0x18`², writes the frame to the word `+0x0A` of node 5³, and ends
with `0x00247930` called with `0xA0` and `0x00247570` with what `0x002735E0(3)` answers⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029C5BA`-`0x0029C5E6` |
| ² | `0x0029C64A`-`0x0029C657`, `0x0029C679`-`0x0029C684` |
| ³ | `0x0029C6A6` |
| ⁴ | `0x0029C6C4`, `0x0029C73B`-`0x0029C750` |

</details>

Messages 2 and 3 answer 0 and do nothing¹; a message other than 1, 2, 3, 14 and 15
goes to `0x005C5230`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029C540`-`0x0029C54C`, `0x0029C761` |
| ² | `0x0029C55C`-`0x0029C564` |

</details>

`LocationPanel` (`0xF0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x0029C530` |
| `+0xC0` | `u32` | regionTextColour | the colour (`+0x24`) of node 3, the text node that gets the region name, copied on message 1 (`0x0029C6C1`-`0x0029C6C9`); no instruction reads it back |
| `+0xC4` | `i16` | regionTextX | node 3's x (`+0x0C`), copied on message 1 (`0x0029C6CF`-`0x0029C6D3`); no instruction reads it back |
| `+0xC6` | `i16` | regionTextY | node 3's y (`+0x0E`), copied on message 1 (`0x0029C6DA`-`0x0029C6DE`); no instruction reads it back |
| `+0xC8` | `u16` | regionTextWidth | node 3's width (`+0x10`), copied on message 1 (`0x0029C6E5`-`0x0029C6E9`); no instruction reads it back |
| `+0xCA` | `u16` | regionTextHeight | node 3's height (`+0x12`), copied on message 1 (`0x0029C6F0`-`0x0029C6F4`); no instruction reads it back |
| `+0xCC` | `u8[4]` | pad0CC | accessed by no instruction of the procedure or of the cell's two readers; nothing fixes its width |
| `+0xD0` | `u32` | areaTextColour | the colour (`+0x24`) of node 4, the text node that gets the area name, copied on message 1 (`0x0029C6FB`-`0x0029C706`); no instruction reads it back |
| `+0xD4` | `i16` | areaTextX | node 4's x (`+0x0C`), copied on message 1 (`0x0029C70C`-`0x0029C710`); no instruction reads it back |
| `+0xD6` | `i16` | areaTextY | node 4's y (`+0x0E`), copied on message 1 (`0x0029C717`-`0x0029C71B`); no instruction reads it back |
| `+0xD8` | `u16` | areaTextWidth | node 4's width (`+0x10`), copied on message 1 (`0x0029C722`-`0x0029C726`); no instruction reads it back |
| `+0xDA` | `u16` | areaTextHeight | node 4's height (`+0x12`), copied on message 1 (`0x0029C72D`-`0x0029C734`); no instruction reads it back |
| `+0xDC` | `u8[4]` | pad0DC | accessed by no instruction of the procedure or of the cell's two readers; nothing fixes its width |
| `+0xE0` | `u16` | word0E0 | set to 0 at the end of message 1 (`0x0029C755`); no instruction reads it |
| `+0xE2` | `u8[4]` | pad0E2 | accessed by no instruction of the procedure or of the cell's two readers; nothing fixes its width |
| `+0xE6` | `u16` | runBits | bit `0x8` is set when the opening run starts (message 14, `0x0029C579`) and bit `0x4` when closing begins (message 15, `0x0029C569`); `0x00297100` clears mask `0x3` when it finds the panel already built (`0x00297132`-`0x00297137`). No instruction tests the word |
| `+0xE8` | `u8[8]` | pad0E8 | accessed by no instruction of the procedure or of the cell's two readers; nothing fixes its width |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

The target window's pair of counters is the two `0x58`-byte records `0x0209C240` (HP) and `0x0209C298` (MP). The
handle that matches a unit to it sits where a member's pair keeps its handle, at `+0xB0` from the pair
(`0x002962C0` returns `0x0209C240`).

`0x00296360(record, handle)`, from `0x002C0870`, first unregisters both records when a
handle is held¹; with a non-zero handle and a record whose `+0x04` is not 0 it stores the
handle and sets both records up again². `0x00296260`, from `0x0028F327` and `0x0028F8E3`, zeroes
the `0xC0` bytes from `0x0209C240`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029636A`-`0x002963A0` |
| ² | `0x002963AA`-`0x00296436` |
| ³ | `0x0029626F` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x0209C288` | `void*` | 0 | the HP counter's context `+0x48`: the record `0x00296360` was given | `0x003F89C0`, which zeroes the record and stores its fourth argument (`0x003F89E5`, `0x003F89FB`), from `0x00296360` (`0x002963E2`); `0x00296360` (`0x0029642F`); `0x00296260`, 0 (`0x0029626F`) | `0x0029B7D0`, the HP callback, through the counter it is called with (`0x0029B7D7`) |
| `0x0209C2E0` | `void*` | 0 | the MP counter's context `+0x48`, the same record | `0x003F89C0` as above, from `0x00296360` (`0x00296402`); `0x00296360` (`0x00296436`); `0x00296260`, 0 (`0x0029626F`) | `0x0029B810`, the MP callback, the same way (`0x0029B814`) |
| `0x0209C2F0` | `u32` | 0 | the handle of the unit whose HP and MP the target window rolls, 0 for no unit | `0x00296360`: 0 (`0x002963A0`), the handle (`0x002963C8`); `0x00296260`, 0 (`0x0029626F`) | `0x00296360` (`0x0029636A`); through the address `0x002962C0` returns: `0x0028F1F0` (`0x0028F21D`), which starts the window's roll when the changed unit's handle matches, and `0x002C0400` (`0x002C0449`) |

No other instruction reaches these three. The two records' addresses are taken by `0x00296260`, `0x00296360` and
`0x002962C0` only.

### The rebuild's counts and lists

`0x0035BC50(arg)` rebuilds the party block `0x022C8060` from the four party members¹.
It first clears the member count `0x022C8064` and the next six bytes with one 8-byte store². A member is
listed when its type `+0x60` is not negative and its handle `+0x04` is not 0. The block is also cleared whole by
`0x0035BB70` (`0x348` bytes, `0x0035BB85`) and `0x0035C560` (`0x23C8` bytes, `0x0035C573`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00320040`, `0x0035BDB0`-`0x0035BE69` |
| ² | `0x0035BD6D` |

</details>

It writes nothing and returns at once when `0x003C5FF0()` answers 0, when bit `0x1` of `0x022C83EC` or bit `0x100` of
`0x022C83E8` is set, or when `0x02092730` is `0xB` or `0x18`¹. Past those gates it builds list
`0x1A` first and passes `0x022C83F0` to `0x00272B40`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BC7C`-`0x0035BCB8` |
| ² | `0x0035BCBE`-`0x0035BD19` |

</details>

After building list `0x1A` it stops when `0x003272E0()`, the controlled character `0x022C7FE0`, is 0¹. It copies the controlled character into `0x022C806C`². A request through
`0x003594B0` reaches `0x022C7FE0` only at the once-a-frame commit `0x00358BC0` ([Party
leader](../Party/party-leader.md)), so a rebuild run between them copies the old character.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BD1E`-`0x0035BD25` |
| ² | `0x0035BD82`-`0x0035BD95` |

</details>

`0x0035BC40` is `0x0035BC50(1)`. Its callers are the UI tick `0x002507C0`¹, the Party Menu's member list
`0x00285290`² and the party-list builder `0x002964D0`³. `0x0035BC50(0)` comes from the leader change
`0x0035BAA0`⁴, the leader-choice widget `0x0035D6B0`⁵ and the request-3 handler `0x0035D980`⁶. The argument is read once⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00250818` |
| ² | `0x00285590` |
| ³ | `0x002964D9` |
| ⁴ | `0x0035BAC4` |
| ⁵ | `0x0035D771` |
| ⁶ | `0x0035D999`, `0x0035DA1B` |
| ⁷ | `0x0035BEC1` |

</details>

The rebuild also builds two lists with the list builder `0x0031EB20`
([Target selection](../Battle-Actions/target-selection.md)): code `0x1A` into `0x022C83F0` (count) and `0x022C83F8`
(entries), and code `0x14`, the living party-side units, into `0x022C8478` and `0x022C8480`, keeping only the units
`0x00273800` passes¹. It copies each list header's default entry `+0x44` into the word after
the count. `0x0031EB20` sets that entry to -1 on entry² and changes it only in its unit-slot walk for codes
`0xC`-`0x10`³, so for these two codes it stays -1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BFC0`-`0x0035BFFE` |
| ² | `0x0031EB46` |
| ³ | `0x0031F402` |

</details>

With `arg` not 0, the rebuild opens the leader choice (request 3) by itself when all of these hold¹: `0x022C8068`, the count of listed members without flag bit `0x40`², is not 0;
the leader's record has flag bit `0x40`³; some listed member has flag bits `0x40`, `0x2` and
`0x4` clear⁴; block bit `0x4` is clear; a listed member has flag bit `0x1`; and `0x02092730` is

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BEC1`-`0x0035BF2F` |
| ² | `0x0035BDEF` |
| ³ | `0x0035BDE2`, `0x0035BE30` |
| ⁴ | `0x0035BDF8`-`0x0035BDFD` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 0 | The request sets block bit `0x4`, calls `0x0028F970`, sets bit `0x40` of `0x022C83E8` and calls `0x00254B40(3)`, whose 0 answer is the refusal. A refused request clears the two bits it set. None of this runs when bit `0x8` of `0x022C83E8` is set and `0x00303EC0()` | `0x0035BF17`-`0x0035BF36`<br>`0x0035BF38`, `0x0035BF3F` |
answers non-zero; the rebuild then calls `0x002547D0(1)` instead¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BE98`-`0x0035BEBC` |

</details>

In that case it also leaves list `0x14` as it was, whatever `arg` is: the branch comes before the argument's test and
jumps past the list¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035BEBC` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x022C8066` | `u16` | 0 | the number of listed members whose flag bit `0x2` is clear (not types 7-25); a member with bit `0x2` instead puts its type in `0x022C8076` | `0x0035BC50`: 0 in the 8-byte store (`0x0035BD6D`), the count (`0x0035BE42`); `0x0035BB70`, `0x0035C560`, the block cleared | `0x0035BC50`, its own increment (`0x0035BE42`) |
| `0x022C8068` | `u32` | 0 | the number of listed members whose flag bit `0x40` is clear, bit `0x40` clear being one of the leader choice's tests for a row (`0x00299BD0`) | `0x0035BC50`: 0 in the 8-byte store (`0x0035BD6D`), the count (`0x0035BDEF`); `0x0035BB70`, `0x0035C560` | `0x0035BC50` (`0x0035BDEF`; `0x0035BEC7`, where 0 skips the leader choice) |
| `0x022C8070` | `u32` | 0 | the party leader's type, the byte at battle block `+0x5AA4` (`0x003271D0`), copied at each rebuild | `0x0035BC50` (`0x0035BD7C`); `0x0035BB70`, `0x0035C560` | `0x0035BC50` (`0x0035BE2A`, which finds the leader's record); `0x0035BAA0(type)` (`0x0035BAA6`), which does nothing for the type already stored and otherwise writes the new type to `+0x5AA4` (`0x00327850`) and rebuilds with `0x0035BC50(0)` |
| `0x022C8388` | `ptr[4]` | 0 | the actor record of each party slot, in slot order: `0x003588B0` of the member's handle when its type `+0x60` is not negative and its handle `+0x04` is not 0, otherwise 0 | `0x0035BC50`: 0 (`0x0035BDC3`), the record (`0x0035BDDF`); `0x0035BB70`, `0x0035C560`, the block cleared | no instruction reads it |
| `0x022C83F4` | `i32` | 0 | list `0x1A`'s default entry, -1 after every rebuild | `0x0035BC50` (`0x0035BCDB`); `0x0035C560` | no instruction reads it |
| `0x022C847C` | `i32` | 0 | list `0x14`'s default entry, -1 after every rebuild | `0x0035BC50` (`0x0035BF6E`); `0x0035C560` | no instruction reads it |

No other instruction names these six. The block's address is also returned by `0x0035D320` (21 call sites) and
passed to `0x0035E5F0` by `0x0035D070`; the code at each call reads the block's `+0x0C`, `+0x14` and `+0x18` and the
member records, and `0x0035E5F0` writes from `+0x4A0` on.

</details>

## Modding notes

- A roll always takes 10 to 50 frames however large the change, in proportion to the change over the maximum.
- More statuses show faster: one shows for 30 frames, two for 24, three for 18, and four or more for 12 each.
- The leader can be changed only to a member who has a handle, is not KO and passes the status check of `0x002739D0`.
- Kind 3 rows (types 27-39, the Espers) have no MP display.

## Related

- [Battle menu](battle-menu.md) - the row parts and the target lists that drive pick mode.
- [HUD](hud.md) - the object that holds the list and steps the counters.
- [Party member status record](../Characters-And-Objects/party-member-status-record.md) - every field a row reads.
- [Menus](menus.md) - request 3, choosing the leader.
- [Controls](../Controls-And-Input/controls.md) - the button words.
- [Widgets](widgets.md) - focus, priorities and the input turn.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 9 calls with 5 other topics</summary>

**Enemy AI and gambits** (explained on [gambit screen](gambit-screen.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0031EB20`](battle-menu.md) Battle menu: build command entry list (on battle menu) | calls | [`0x00327A10`](widgets.md) Gambit config: classify action target pair compatibility (on widgets) |

**Items, equipment, shops and licenses** (explained on [item and ability ids](../Engine-Core/item-and-ability-ids.md), [bazaar](../Items-Equipment-Shops-And-Licenses/bazaar.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00253690`](party-list.md) Game state: get gil | is called by | [`0x002FD530`](../Items-Equipment-Shops-And-Licenses/inventory.md) Inventory bundle class09: apply gil and nested items (on inventory)<br>[`0x002FD880`](../Engine-Core/item-and-ability-ids.md) (on item and ability ids)<br>[`0x002FEEB0`](../Rewards-EXP-Gil-And-Loot/gil.md) (on gil)<br>[`0x00310870`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar) |

**Scripts and script commands**

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002A1D40`](party-list.md) | is called by | [`0x00511280`](party-list.md) |

**Saving, loading and settings** (explained on [resource arena and relocation](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00245020`](widgets.md) (on widgets) | is called by | [`0x00280140`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar) |

**World, areas and travel** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003590D0`](../Graphics/effect-anchors-and-targets.md) (on effect anchors and targets) | is called by | [`0x0025E400`](../Characters-And-Objects/actor-record-fields.md) (on actor record fields)<br>[`0x002623A0`](../Engine-Core/frame-update-order.md) (on frame update order) |

</details>
