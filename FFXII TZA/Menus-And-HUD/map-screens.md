[Home](../../README.md) / [Menus and HUD](README.md) / Map screens

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Map screens: the World Map, the location map, the map overlay and the minimap, and the map data and story flags they read | system | Menus and HUD | Menu screens | The game's maps: the World Map menu entry and its host, the location map opened with Display Map, the map overlay toggled with Map Transparency, their shared two-page container and its open request, the map-data widget and the menumap files it loads, what a page draws, which story flags, visits and owned maps decide what is shown, the minimap drawn during play from the zone's own picture, and when each object lives. | 0x00253C70, 0x002B6350, 0x002B9D30, 0x003BC450, 0x003BC2D0, 0x003C18A0, 0x003C5910, 0x003C4070 |

## What the player sees

- The main menu's "World Map" shows Ivalice: "Select a location map to examine from the map of Ivalice."
- Display Map opens the location map of the current area.
- Map Transparency lays the area map over the field and takes it away again.
- A small map in the corner of the field shows the surroundings, the party and nearby markers.
- Places not yet visited or mapped are hidden, and unrevealed names show "???".

The map screens draw from the `menumap` files: `menumap_world.bin` for the World Map, `menumap_location.bin` for the
location maps and `menumap_common.bin` for both. Whether a place, link or name shows is decided by story flags, the
visit record kept for each area, and whether the party owns that area's map.

## How it works

### Names

| Map | Shipped text | Code |
|---|---|---|
| World Map | `menu_command.bin` `0x4B7`, help `0xCCA` | main-menu entry `0x00281C36` |
| location map | the phrase in `0xCCA`; opened by the control "Display Map" (`0x589`) | menu request 2 with parameter `0x21` ([Menus](menus.md)) |
| map overlay | toggled by the control "Map Transparency" (`0x586`); its layout keys are `TrackMap*` | `0x002B6220` |
| minimap | shown by the script verbs `shownavimap` (`0x00352390`) and `shownavimapfast` (`0x00352AD0`), hidden by `hidenavimap` (`0x003527D0`) and `hidenavimapfast` (`0x00352E20`); `setnavimapindex` (`0x00356BF0`) picks its picture | widget `0x003C5910` |

The two controls are rows 28 and 25 of the Controls screen (`0x002414B0`; [Control remapping](../Controls-And-Input/control-remapping.md)).

### Opening from the field

The input arbiter `0x00253C70` keeps the map state in `0x02092750`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Map Transparency toggles the state between 0 and 3 and remembers it in `0x0209E5B0`. Each toggle also sets `0x0209E5B4` to 1. On a later frame, when `0x001EDE70` answers non-zero, the arbiter clears it and skips the Map Transparency and Display Map press tests for that frame (`0x00253D82`-`0x00253D98`, past `0x00253DEC`-`0x00253E9A`); while `0x001EDE70` answers 0 it stays set and the tests run. | `0x00253E2F`-`0x00253E63`<br>`0x00253E45`, `0x00253E5D` |
| 2 | State 3 opens the map overlay with `0x002B6220(1)` when the field-time container is ready, `0x02092754` is 0, the field has a map record and the story counter is at least 16. | `0x00253DE2`<br>`0x003CB3E0`<br>`0x003BFDF0`<br>`0x00253DD1`-`0x00253DDA` |
| 3 | A Display Map press sets the state to 1 when it is 0 or 3, and to 0 when it is 1 or 2. On every frame in state 1 the arbiter closes the overlay and tries to open the location map: it needs `0x003CB3E0` to answer non-zero, `0x002B9FC0` and `0x002B66D0` to answer 0 and a map record (`0x003BFDF0` not negative).<br>• Then, with bit `0x800` of the availability mask set, the state goes back to 0; with `0x00236760` answering non-zero the frame ends and the state stays 1; otherwise it posts menu request 2 with parameter `0x21`, the location map (`0x002E1B10` at `0x00253EE6`), and the state becomes 2 when the post answers 1 and 0 when it does not.<br>• Leaving the location map restores the overlay as it was. The arbiter's other post of request 2 also sends `0x21` until story flag `0x5E` is set; then it sends `0x00264640(2)`, or 1 when that is 0 ([Menus](menus.md)). | `0x00253E87`-`0x00253E94`, `0x00253EFA`<br>`0x002B6260`, `0x00253EA4`<br>`0x00253E9C`-`0x00253ECB`<br>`0x002E0FA0`<br>`0x00253ECD`-`0x00253EFA`<br>`0x002BBA2F`-`0x002BBA3C`<br>`0x00253F01`-`0x00253F58`<br>`0x00253F21` |
| 4 | While the state is not 3, the overlay is closed every frame. | `0x002B6260`, `0x00253C92` |
| 5 | The arbiter answers 0 on every path but three: the answer of `0x003C87B0(5)`, and the answers of `0x00254B50(3, 0, 0)` and `0x00254B50(1, 0, 0)`. The `0x003C87B0` path itself answers 0 without the call when the dword `0x02092734` is 1 or the arm mask built from `0x01E0C2C0` has bit `0x20`. | `0x0025425D`<br>`0x0025403F`-`0x0025404B`<br>`0x002540C3`-`0x002540D7`<br>`0x002541B9`-`0x002541CC`<br>`0x00253FE3`-`0x0025402E` |

`0x002B6220` does nothing while the overlay `0x0209E5C0` exists¹. Otherwise it creates the container with
`0x002B6350(argument, 5)`, sets bits `0x500` of its word `+0x179D2` when the creation left a container, and jumps to
`0x002B6570`, also when it left none². `0x002B6260` answers 0 with no container.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B622C` |
| ² | `0x002B622E`-`0x002B6254` |

</details>

Otherwise the current page is the one at container `+0x1B0`, or at `+0x1B0 + 0xBC10` when bit `0x4` of the word
`+0x179D2` is set; it closes that page through `0x00244F00` when `0x00273A20` finds it live, sets bit `0x8` of the word,
calls `0x0029DF20` and answers the address of the page current after that call¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B6264`-`0x002B6304` |

</details>

The readiness test `0x003CB3E0` answers 1 only when the container pointer `0x02B47760` is not null and bits `0x80`, `0x2`
and `0x1` of the container's byte `+0x179D2` are all set¹. The map record test `0x003BFDF0` asks
`0x003C0380` about the field `0x00264790()` when that answer is above 0, and about the current area `0x003148F0()` otherwise².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CB3E0`-`0x003CB3F7` |
| ² | `0x003BFDF4`-`0x003BFE08` |

</details>

The location map also opens from `0x0028E630`, `0x0028E660` and `0x0028E690`, and the World Map host `0x00550400` from
`0x0028E690` and `0x0028E790` ([Menus](menus.md)). `0x0028E660` calls `0x002B9D30(argument, 5)`, then `0x002BA020` and
`0x002BA000`, and jumps to `0x002BA040`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028E664`-`0x0028E67C` |

</details>

`0x0028E790` runs `0x003CB410` first. Unless the HUD byte `+0x10FA2` is 3 it zeroes the word `+0x10FA6`; it then calls
`0x00550400(byte +0x10FA2, word +0x10FA6)`, `0x00550510` with bit `0x1000` of the dword `+0x10F68` as 0 or 1, `0x00550540`
with a 16-byte local that is zero but for the dword `+0x10FA8` at its `+0x08`, and `0x00550610`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028E7A3`-`0x0028E81A` |

</details>

### The two-page container

The overlay and the location map each have a container of 0x179E0 bytes, at `0x0209E5C0` (`0x002B6350`, procedure
`0x002B7590`) and `0x0209E5F0` (`0x002B9D30`, procedure `0x002BA700`). Each holds two 0xBC08-byte pages in place, at `+0x1B0`
and `+0xBDC0`, and flips between them:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The first call creates the container with no page. `0x002B6350(a, b)` keeps a at `+0x179DA` and returns the address of the page slot that bit `0x4` does not name. | `0x002B638F`-`0x002B63D7`<br>`0x002B63AF`-`0x002B63D7` |
| 2 | A container message `0x20` sets its open request, bit `0x80` of `+0x179D2`. |   |
| 3 | The next frame's step builds a page in the other slot, flips bit `0x4`, attaches the page and sends it `0x21`. | `0x00245000`, `0x002B6474`<br>`0x002B6526`-`0x002B6541` |
| 4 | That build is `0x002B6350` again, which the step calls with the container's word `+0x179D0` and byte `+0x179D8` while bit `0x200` is clear, clearing the request on a non-null answer. It answers 0 while the other slot still holds a page. | `0x002B77DB`-`0x002B77FD`<br>`0x00273A20`, `0x002B640E`-`0x002B6415` |
| 5 | The page has the procedure `0x002B7B80` and a create record of 0, a and the low 32 bits of the container + `0x190`, sign-extended. Its `+0xBBF0` is the container, which then gets message `0x29`. | `0x002B63DC`-`0x002B63F1`, `0x002B6427`<br>`0x002B6483`-`0x002B64B0` |
| 6 | The page's `+0xBBEE` takes `[0x01E0C1DC]` (1080 from start-up), `+0xBBE0` takes b and `+0xBBE2` the container's old `+0x179DA`, which then takes a. `0x00244960` attaches the page, and the call returns it. | `0x002B64B9`-`0x002B6513`<br>`0x002B651B` |

The location map's builder `0x002B9D30` does the same with four differences: the page procedure is `0x002BAF80`¹; `+0xBBEE` takes `[0x01E0C1DC]` less `0x002C9430(0x81)` when `0x002C9430(0x80)` plus the container's
answer to message `0x29` (0 when the container or its procedure is null) is not 0²;
`+0x48` takes the `0x28`-byte descriptor at `0x00916A70` + 40 x `+0x179D9` (entry 8 for `0xFF`, `0x002B9ED4`-
`0x002B9EFA`); and `+0xBBE0` takes 5 instead of b while the dword `0x02B457D8` is not 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B9E0C` |
| ² | `0x002B9E80`-`0x002B9EC6` |
| ³ | `0x002B9F1B`-`0x002B9F33` |

</details>

The overlay container's procedure `0x002B7590` handles twelve messages¹; every other goes to
`0x005C5230`. Flags below are the word `+0x179D2` and the kind the byte `+0x179D8`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B75AB`-`0x002B75D8` |

</details>

| Message | Arm | What it does |
|---|---|---|
| 1 | `0x002B75DA` | construction, below |
| 2 | `0x002B776A` | the frame step, below |
| `0x10` | `0x002B7648` | the load marks, below |
| `0x12` | `0x002B79DD` | fills the record `0x0209E5D0`, below |
| `0x18` | `0x002B7AC6` | `0x00290230(kind)` |
| `0x1E` | `0x002B7AD6` | bits `0x30` of flags take the low two bits of the message's word `+0x08` |
| `0x1F` | `0x002B7AA8` | bit `0x40` of flags takes bit `0x1` of the message's word `+0x08` |
| `0x20` | `0x002B7725` | the open request, below |
| `0x22` | `0x002B76F4` | creates and attaches the `0xC0`-byte child with procedure `0x002BA240` (`0x00244960`) |
| `0x23` | `0x002B76BD` | sends itself message `0x22` through its qword `+0x00` |
| `0x29` | `0x002B7A88` | with bit `0x800` of flags set, answers 1 when `0x003BD890()` is not null; else 0 |
| `0x2B` | `0x002B7A61` | calls `0x003C1DF0()` when the kind is not 6 and bit `0x2000` is clear; sets bit `0x2000` |

`0x002BA240` is the procedure of the child that message `0x22` makes. The child waits for the colour table and then
opens the container. On message `0xE` it takes a request group¹, runs `0x003C2100` on it and closes the
group²³. With a map widget at `[0x02B457E0]` `0x003C2100` fills that widget's colour
table pointer `+0x110` when it is null and sends the child message `0x10`; without one it does nothing⁴. `0x00249410` sends the child the same message when the child's qword `+0x00` is not null⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00249580` |
| ² | `0x00249410` |
| ³ | `0x002BA2D1`-`0x002BA2EE` |
| ⁴ | `0x003C2119`-`0x003C2169` |
| ⁵ | `0x0024942B`-`0x0024947D` |

</details>

The message `0x10` that comes back makes the child close itself with `0x00245020`¹. That close sends it
message `0x12`, on which it sends message `0x20`, the open request, to every ancestor through `0x00275440`². It answers 0 to message 1, and every message but these four goes to `0x005C5230`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BA2B8` |
| ² | `0x002BA289`-`0x002BA29F` |
| ³ | `0x002BA253`-`0x002BA272` |

</details>

The container's message 1 stores `0x002B7540` at `+0x08`, the message's word `+0x08` at `+0x179D0`, `0xFFFF` at
`+0x179DA`, the message's byte `+0x10` as the kind and `0xFF` at `+0x179D9`, sets the rectangle (0 at `+0x98`, the
dwords `0x01E0C1D8` and `0x01E0C1DC` as the words `+0x9C` and `+0x9E`) and calls `0x00247930(self, 0xD4)`¹. Message `0x10` sets bit `0x1` of flags for a message qword `+0x08` of `0x100`, nothing for
`0x101` and `0x102`, and bit `0x2` for any other value.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B75DA`-`0x002B763C` |

</details>

With both bits set and the kind 6 it calls `0x003BC9F0(dword +0x179D4, 0x002747B0(0, 0x23, 0x101, self))`¹. Message `0x20` calls `0x00246AC0(self)`, stores `0x003BC160()` in the word `+0x179D0` when the
kind is 6, or `0x003BFDF0()` when it is not 6 and bit `0x100` of flags is set, and sets bit `0x80`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B7648`-`0x002B76B1` |
| ² | `0x002B7725`-`0x002B775C` |

</details>

Message `0x12` zeroes the record at `0x0209E5D0` and writes: word `+0x00` = 2 when bit `0x40` of flags is set, else 0,
and 3 when bit `0x400` is set; word `+0x02` = `0x8000`; word `+0x04` = the word `+0x179D0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B79DD`-`0x002B7A53` |

</details>

The frame step, message 2, in order¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B776A`-`0x002B79D6` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | With bits `0x808` of flags both clear and bit `0x2000` set, it looks at the page slot bit `0x4` names (`+0x1B0` or `+0xBDC0`). When that page is live, bit `0x200` of the page's dword `+0x40` is clear and the kind is not 6, it calls `0x003C0CC0()`. | `0x00273A20` |
| 2 | With bit `0x80` set and bit `0x200` clear, the page build; when it answers non-null, bit `0x80` is cleared. With both set, once neither page slot answers 1 to `0x00273A20`, it calls `0x003C21B0()` and clears bit `0x200`. | `0x002B6350`<br>`0x002B77F8`-`0x002B784E`<br>`0x002B7804`-`0x002B784E` |
| 3 | With bit `0x8` set, the release: while the child at `+0xC0` answers 1 to `0x00273A20` it closes the child unless bit `0x1` of the child's byte `+0xC0` (the container's `+0x180`) is set; otherwise, once neither page slot answers 1, it closes itself. The step ends here. | `0x00244F00`<br>`0x00245020` |
| 4 | With bits `0x30` both set, they become `0x20` when the child is live and `0x10` when it is not. |   |
| 5 | With bits `0x30` equal to `0x10`: when the child is not live it is created in place, `0x00245000(self + 0xC0, 0xD0, 0x002B6CE0, record)`, the record holding 0, the dword `+0x1A8` and 0, and `0x00246AC0` runs on it; the two bits are then cleared, except while a live child has bit `0x1` of its byte `+0xC0` set. |   |
| 6 | With bits `0x30` equal to `0x20`: a live child without that bit `0x1` is closed, and the two bits are cleared. | `0x00244F00` |

A page posts messages to every ancestor up to the root through `0x00275440`, which follows the parent link `+0x10`
that `0x00244960` sets; its container acts on `0x2B` when it has opened and `0x1F` when it is cancelled. The page procedures `0x002B7B80` and `0x002BAF80` answer
the same 17 messages through their tables at `0x198EB0` and `0x19C28C` from the image base.

The overlay page procedure `0x002B7B80` picks its arm from the message number less 1 through the bytes at `0x002B8EB0` and
the sixteen targets at `0x002B8E70`; a number above `0x2A` and every unlisted one go to `0x002B6DB0`¹. The arms that call out:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B7BDF`-`0x002B7C0A`, `0x002B8E21` |

</details>

| Message | Arm | Call |
|---|---|---|
| 4 | `0x002B841B` | `0x003C8060()` twice (`0x002B85A9`, `0x002B85BF`), below |
| 8, 9 | `0x002B8B35` | `0x0027FB30(1)` for 8, `0x0027FB30(0)` for 9 |
| `0xE` | `0x002B7D7E` | `0x00271CB0(page + 0xBBD8, record)` (`0x002B7E84`), below |
| `0x13`, `0x14` | `0x002B8B24` | `0x002D7580(0, 1)` |
| `0x2A` | `0x002B8DAC` | `0x0029E330(0xD)` then `0x0029E790(0x5D)`, below |

`0x0027FB30(n)` stores n in the dword `+0xE0` of the widget `+0x100` of the object `[0x0209AC30]`¹.
`0x002D7580(a, b)` sends message `0x120` with the values a and b to that object's menu `+0xD8`, or with no menu to its
widget `+0x100`. It sends nothing when neither is there or when the receiver's procedure, its qword `+0x00`, is null².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027FB30`-`0x0027FB43` |
| ² | `0x002D7593`-`0x002D75D7` |

</details>

When the menu is the script menu host `0x002D70F0`, this ends a script's wait: if a equals its dword `+0xC8` and b its
dword `+0xCC`, it zeroes `+0xCC` and clears the bit `1 << b` of `+0xC4`¹. `0x0029E790(n)` is
`0x00247930([0x0209C498], n)` and does nothing with no widget there².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002D749D`-`0x002D74CD` |
| ² | `0x0029E790`-`0x0029E79C` |

</details>

In the draw arm the matrix for `0x003977B0` starts as the identity¹ and takes its floats `+0x30` and `+0x38`
from the record `0x003C8060()` answers: minus its float `+0x10` and minus its float `+0x14`².
Message `0xE` first copies the qword `+0x190` of `[page + 0xBBF0]` to `+0xC0`. When the map word `+0x138` is not
`0xFFFF`, it sets bit `0x8` of the word `+0x13A` to bit `0x8000` of the dword `+0x10` of the record
`0x003C02B0(map, record)` fills, and then runs the default `0x002B6DB0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00203170` |
| ² | `0x002B85A0`-`0x002B85DD` |
| ³ | `0x002B7D7E`-`0x002B7DDD` |

</details>

When `0x003BED70` answers 0 it sends itself message `0x2B` through `0x00275440` instead¹. Otherwise the record is the one `0x003BED70(record, map word +0x138, mode word +0xBBE0)` filled².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B7DFD`, `0x002B82B5`-`0x002B82CB` |
| ² | `0x002B7DE2`-`0x002B7DF6` |

</details>

Its first qword is stored at the page's `+0x128`. `0x00271CB0(page + 0xBBD8, record, 1)`, which joins boxes and for a
count of 1 copies the one box, stores the same qword at `+0xBBD8`¹.
Before that call the words `+0x128` and `+0x12A` are rewritten from the words `+0x12C` and `+0x12E` it brought, with W
and H the dwords `0x01E0C1D8` and `0x01E0C1DC`: `((word +0x12C + W / 2) >> 1) - (word +0x12C >> 1)` and
`((word +0x12E + H / 2) >> 1) - (word +0x12E >> 1)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B7E14`, `0x002B7E47`, `0x002B7E75`-`0x002B7E84` |
| ² | `0x002B7E0D`-`0x002B7E7C` |

</details>

After the call of `0x00271CB0` `+0xBBD8` becomes `word +0x128 + (word +0x12C >> 1) - (word +0xBBDC >> 1)` and `+0xBBDA`
becomes `word +0x12A + (word +0x12E >> 1) - (word +0xBBDE >> 1)`¹. Message `0x2A` answers 1
after its two calls.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B7E89`-`0x002B7EE6` |

</details>

It answers 0 without them when the map word `+0x138` is `0xFFFF` or bit `0x8000` is set in the dword `+0x10` of the
record `0x003C02B0(map, record)` fills¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B8DAC`-`0x002B8DEB`, `0x002B82D0` |

</details>

The location map page procedure `0x002BAF80` dispatches the same way, with the same bytes at `0x002BC28C` and its own
targets at `0x002BC24C`; its default is `0x002BC20D`¹. The arms that call out:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BAFC2`-`0x002BAFEE` |

</details>

| Message | Arm | Call |
|---|---|---|
| 2 | `0x002BBCD0` | `0x003C5120()`, a jump to `0x003C5130(1)`, before `0x00403330(page + 0x108)`, when `0x001EDEC0(dword +0xB4)` is not 0 |
| 8, 9 | `0x002BBF15` | `0x0027FB30(1)` for 8, `0x0027FB30(0)` for 9 |
| `0xA` | `0x002BB751` | `0x002CC9C0(0x002CC9B0())` (`0x002BB7AF`), below |
| `0xE` | `0x002BB186` | `0x002CC960(0x002CC9B0())` first (`0x002BB19B`); `0x00271CB0(page + 0xBBD8, record, 1)` (`0x002BB2C7`), which copies the record's box, with the same four words rewritten as on the overlay page (`0x002BB24C`-`0x002BB329`) |
| `0xF` | `0x002BBEEE` | sets bit `0x4` of the word `+0x13A`, then `0x002470C0(page)` |
| `0x13`, `0x14` | `0x002BBF04` | `0x002D7580(0, 1)` |
| `0x2A` | `0x002BC192` | `0x0029E330(0xD)` then `0x0029E790(0x5D)`, answering as the overlay page does |

Its message `0xE` copies `+0x190` to `+0xC0`, sets bit `0x8` of `+0x13A`¹ and rewrites the
words `+0x128` and `+0x12A` as the overlay page's does². In message `0xA`, past the tests on
bit `0x1` of the byte `+0xE0` and on the byte `+0x13A`, the call is made when `0x00254560(1)` answers 0 in its low byte,
the mode word `+0xBBE0` is not 6, bit `0x800` of the container's flags is set and bit `0x8000` of the word `0x02F97392`
is set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BB186`-`0x002BB1F0` |
| ² | `0x002BB253`-`0x002BB2B8` |

</details>

The page then gets message `0x1F` with the qwords 1 and 0 through `0x00275440`, `0x002B9B30()` runs and the arm ends¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BB76D`-`0x002BB7DC` |

</details>

`0x002B6220` also copies the field-time container's resources into the overlay's `+0x190` and sends it `0x10` and
`0x20`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B6570` |

</details>

### The field-time container

`0x02B47760` (`0x003CB440`, procedure `0x003CB650`) draws nothing. It holds the map resources, the map-data widget and a
preload child `0x003CB4F0` that fills the map cache. When the child is destroyed it posts message `0x2C`¹, on which the container sets its bit `0x80`, the mark of a finished preload², which the overlay waits for. It is created from `0x00253A30` and the HUD-on step `0x00251F40`,
and destroyed by `0x003CB410`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CB551`-`0x003CB55F` |
| ² | `0x003CB868`-`0x003CB86D` |

</details>

`0x00253A30` runs, in order, `0x00365980`, `0x003BBCD0`, `0x0035BB70`, `0x003C5F00`, `0x003CB410`, `0x003CB440`, `0x00366940` and
`0x00366740`, zeroes the dwords `0x020927C8` and `0x020927CC` and ends by a jump to `0x0028F2A0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00253A34`-`0x00253A6E` |

</details>

The preload child `0x003CB4F0` keeps the sub-location being loaded in the dword `0x02B47768` and answers 0 to every
message it handles¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CB505`-`0x003CB634` |

</details>

| Message | What it does |
|---|---|
| 1 | nothing |
| 14 | stores the message's dword `+0x08` in `0x02B47768` and asks `0x003C0CF0` about it; see below |
| 16 | runs `0x003C2200` on `0x02B47768` and closes itself (`0x00245020`) |
| 18 | zeroes `0x02B47768` and posts message `0x2C` through `0x00275440` |
| any other | `0x005C5230` |

On message 14 an answer of 2 from `0x003C0CF0` zeroes `0x02B47768` and closes the child, and an answer of 1 does nothing
more. Any other answer loads the panes: between `0x00249580(self)` and `0x00249410` on what that returned, it calls the
loader `0x003C2190` with the descriptor (2, 0, 2) and the sub-location; when the loader answers 0 it frees the other
slot¹ and tries again, and when that answers 0 too it frees both² and tries a third time,
whose answer it does not test³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C21C0` |
| ² | `0x003C21B0` |
| ³ | `0x003CB581`-`0x003CB62F` |

</details>

### Map resources

`0x00404060` loads the 32-byte record every page reads at `+0x130`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | back | LocaBack_c.tm2 (kind 7 `0xBA`) |
| `+0x08` | `void*` | atlas | Loca_8_c.tm2 (`0xB9`) |
| `+0x10` | `void*` | line | w_line01.tm2 (`0xB0`), the texture of the page's line quad |
| `+0x18` | `void*` | mrp | Loca.mrp (`0xBF`) |

### The map-data widget

`0x003BC450(world, location, owner)` creates the widget `0x02B457E0` once¹ and answers 1; when a widget
already exists it creates no second one and answers 0². On creation `0x003BC2D0` loads:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003BC463` |
| ² | `0x003BC4C5` |

</details>

| File (kind 7) | When |
|---|---|
| `menumap_world.bin` (`0xA2`) | `world` is set: only the World Map (`0x003BC440`, `0x005505E4`) |
| `menumap_location.bin` (`0xA3`) | `location` is set: all three creators |
| `menumap_common.bin` (`0xA4`) | always |

`0x003BC2D0` files the three in heap 2 in one request set (`0x00249580`, closed by a tail jump to `0x00249410` at
`0x003BC3D1`). In the same set it asks for text groups 6 (`menu_mapname`) and `0x17` (`menu01`) when
`0x002F8040` finds them missing¹, setting bits `0x1` and `0x2` of the widget's `+0xD0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002491B0` |
| ² | `0x003BC37A`-`0x003BC3B3` |

</details>

The location container¹ and the field-time container² pass `(0, 1)`. `0x003C1DF0` then picks the
last entry of the guide table in `menumap_common.bin` whose story counter and story gate pass³ and loads
`menumap_guideNN.bin` (kind 7 `0x496` + the entry's byte `+4`). `menumap_area.bin` (`0xA5`) is loaded separately into
`0x020927D0`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BA15C` |
| ² | `0x003CB4CC` |
| ³ | `0x003BD950` |
| ⁴ | `0x00253780` |

</details>

### What a page draws

Each frame, a page rebuilds its element list¹ and draws²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00402A40` |
| ² | `0x002B8A19`-`0x002B8B11` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | one quad textured with `w_line01.tm2`; | `0x00404230` |
| 2 | the line elements, pulsing the marked ones; | `0x004043B0` |
| 3 | one marker per point, each a small map view through `0x003C4070` in mode 2; | `0x00404120`, `0x002B96E7` |
| 4 | the labels. | `0x004044D0` |

The label pass `0x004044D0(context, x offset, y offset, first element, zoom)` fills a text block with
`0x002B3400(block, 0, 0)` and walks the elements by their link `+0x60`; with no first element it only builds the block¹. It draws only an element whose kind byte `+2` is 1 and whose word `+0x4C` is not 0². For such an element it keeps the context's word `+0x58`, byte `+0x5C`
and dword `+0x90` and puts them back after the draw³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00404510` |
| ² | `0x00404570`-`0x00404591`, `0x004046CA`-`0x004046D1` |
| ³ | `0x0040457E`-`0x00404588`, `0x004046BB`-`0x004046C4` |

</details>

In between the byte `+0x5C` is 0 and the word `+0x58` is `(word +0x4C * kept word +0x58) >> 7`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004045AE`, `0x004045CD`-`0x004045DF` |

</details>

The place is `x = word +0x18 * zoom + x offset` and `y = word +0x1A * zoom + y offset`, both cut to whole numbers; y
then gains `(h >> 1) - h * scale * 0.5`, where h is the measured height word `+0x4A` and scale the float `+0x38`, and
is cut again¹. The scale also goes to the block's float `+0x34`, which is set back to its first
value after the draw². With bit `0x8` of the word `+0x4E` clear and bit `0x1` of the byte
`+0x1C` clear the context's dword `+0x90` is `0x80404040` for this draw³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00404597`-`0x00404638` |
| ² | `0x0040461E`, `0x004046B5` |
| ³ | `0x00404624`-`0x00404645` |

</details>

The name pointer `+0x10` goes to the block's qword `+0x28`¹. When `0x00254A10()` answers 0 and
the low 32 bits of that pointer equal what `0x002F9860(0x3EC)` returns, the "???" text, the block's name is made null². The draw is `0x002D8670(context, x, y, block)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004045E3`-`0x004045E7` |
| ² | `0x00404676`-`0x00404699` |
| ³ | `0x0040469E`-`0x004046AB` |

</details>

A marker's small map view `0x00404120(a, x, y, b, c, zoom, mode)` builds a `0x24`-byte block and calls
`0x003C4070(a, block, b, c)`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00404133`-`0x004041AC` |

</details>

| Offset | Value |
|---|---|
| `+0x00` | the mode |
| `+0x04`, `+0x08` | 320.0 |
| `+0x0C`, `+0x10` | `160.0 / zoom` |
| `+0x14`, `+0x18` | x and y as floats |
| `+0x1C` | 0.0 |
| `+0x20` | the zoom |

### Zoom and panning

A page keeps its zoom in percent at `+0xD4` and its scroll at `+0xC8`/`+0xCC`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The overlay page starts at `TrackMapScale` (200, `0x002B806C`) through `0x002B7210` and `0x002B6AE0`. |   |
| 2 | `0x002B6AE0(page, zoom)` changes the zoom and keeps the view centre still. With `c = [+0x9C] >> 1`, `0x002B69B0` takes `v = (c - [+0xC8]) * 100 / [+0xD4] * zoom / 10`, adds 10 when `v % 10 >= 5`, and sets the scroll to `c - v / 10`, all integer divides; y is the same with `+0x9E` and `+0xCC`. | `0x002B69BF`-`0x002B6AD4` |
| 3 | Each frame `0x002B66E0` keeps the tracked point at `+0xBBD8`, placed at the current zoom, inside a box of 32 units either side of the view centre. It moves the scroll a sixth of the way per call, at least 1 unit, within the bounds `+0xF8`-`+0x104`, and centres an axis whose bounds cross.<br>• The box is built as `(x - 32, x + 32, y - 32, y + 32)` and passed through `0x00274790`, which swaps the two dwords of each pair when the first is above the second. `0x00403550(rect, x, y, source, zoom)` first calls `0x00401FD0(rect, source)`.<br>• It then sets each size word to `(int)(word * zoom) - 0x18` (`+0x04`, `+0x06`), the word `+0x00` to `(int)(word * zoom) + x + 0xC` and the word `+0x02` to `(int)(word * zoom) + y + 0xC`. | `0x00403550`<br>`0x002B6865`-`0x002B6923`<br>`0x002B67D2`-`0x002B67F3`<br>`0x0040356A`-`0x004035E6` |

   In steps, with z the zoom dword `+0xD4` (100 for full size):

   - The point is `x = word +0xBBD8 * z / 100 + scroll x +0xC8` and `y = word +0xBBDA * z / 100 + scroll y +0xCC`,
     integer divides cut to 16 bits. `0x00403550(rect, x, y, +0x108, z / 100.0)` runs with the dword `+0x118` set to
     `0x100` for the call and put back after it¹.
   - The point compared is the middle of that rectangle, and the box is half the words `+0xBBEC` and `+0xBBEE`, less
     and plus `0x20`².
   - On each axis the move wanted is the distance from the middle to the nearer edge of the box when the middle lies
     outside it, and 0 inside³. The wanted scroll is the scroll plus that move, held to `+0xF8`
     and `+0x100` for x and `+0xFC` and `+0x104` for y; when it had to be held at both ends of an axis it is the
     middle of the two bounds⁴.
   - The scroll then moves by `(wanted - scroll) / 6`, an integer divide, or by 1 towards the wanted value when that
     gives 0; with no difference it is not written⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B6707`-`0x002B67B6` |
| ² | `0x002B679E`-`0x002B67F3` |
| ³ | `0x002B67F8`-`0x002B6852` |
| ⁴ | `0x002B6855`-`0x002B68D4` |
| ⁵ | `0x002B68D7`-`0x002B6923` |

</details>

`0x002B6950(out, w, h, mw, mh)` gives a page's margins: 24 units, or the half difference when the map is smaller than
the view. It writes `+0x00` = `w - mw - 24`, `+0x04` = `h - mh - 24` and 24 at `+0x08` and `+0x0C`; when `+0x00` comes
out above 24 both `+0x00` and `+0x08` become `(w >> 1) - (mw >> 1)`, and the same for `+0x04` and `+0x0C` with the
heights¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B6959`-`0x002B69A5` |

</details>

`0x002B6B50` gives the icon scale from the 16:9 factor A (`0x0017FFD0`, 1.0 up to 16:9 and 16/9 divided by the display
aspect on a wider screen) and the floats S = `0x01E0CE50`, W = `0x01E0CE58` and T = `0x01E0CE5C` / 16, 1.5 for a factor
below one third¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B6B5A`-`0x002B6C61` |

</details>

| 16:9 factor A | Scale |
|---|---|
| A at or above 1.0 | S |
| A at or above T | `S / A * W` |
| A at or above 1 / 3 | the line in 1 / A from `S * W / T` at 1 / A = 1 / T to 1.5 at 1 / A = 3 |
| below 1 / 3 | 1.5 |

### Points, lists and the legend

`0x002B7460(page)` lists the page's points: `0x003BE3A0` fills up to `0x480` bytes of rows for the map `+0x138` in the
mode `+0xBBE0`, each marked with bit `0x8000` when the page's `+0x13A` bit `0x8` is set, and `0x00402D20` turns them into the
element list `+0xBBC0`; mode 6 also runs `0x00402BF0`. `0x002B9A20` draws each element of a list through `0x002B8EE0`,
passing the highlight to the selected one.

`0x002B8EE0(x, y, record, marker, res, zoom, t, mode, p9, p10, p11, p12)` paints one element. For a kind other than 1 it
needs the picture of its map point at the marker's qword `+0x40`, or it paints nothing more. With bit `0x20` of the
marker's dword `+0x28` set and the mode 6, the pulse amount v is `0x100`¹. With bit `0x8000`
clear the record's word `+0x5A` becomes `128 + sinf(f * pi / 30) * ((v * 16) >> 8)`, f being the frame counter
`0x0208F570`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B91B3`-`0x002B91D4` |
| ² | `0x002B91EB`-`0x002B923B` |

</details>

With bit `0x2000` set the picture and the second pass are skipped and only the labels follow¹. Otherwise
the point's picture is painted at a quarter of its size times the zoom, with the record's byte `+0x5C` at 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B9243` |
| ² | `0x002B9251`-`0x002B92B6` |

</details>

In a mode other than 6 with bits `0x8202` all clear the picture goes through
`0x00404730(record, marker, 0x003BEC50(word +0x1C, word +0x1E), x, y, zoom)`¹². Otherwise it is one sprite of the whole picture, `0x002D8C80`, drawn with the record's words
`+0x58` and `+0x5A` both at the whole part of the floats `0x01E0CE78` and `0x01E0CE7C` (127.0 each)³. The sprite of a marker with bit `0x8000` set is in the colour `0x80808080` with the byte
`+0x5C` at 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DBDD0`, `0x00249FD0`, `0x002D8530` |
| ² | `0x002B92D2`-`0x002B9429` |
| ³ | `0x002B9547`-`0x002B9571` |
| ⁴ | `0x002B9445`-`0x002B9465` |

</details>

Every other picture is in the three colour bytes `0x01E0CE60`, `0x01E0CE64` and `0x01E0CE68` with the alpha
`0x01E0CE6C * word +0x58 / 128`¹. The record's fields `+0x5C`, `+0x58`,
`+0x90` and `+0x5A` are then put back².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B93B6`-`0x002B93F4`, `0x002B9502`-`0x002B9540` |
| ² | `0x002B9576`-`0x002B958C` |

</details>

With bit `0x8000` clear a second pass follows, in the blend¹ of `0x6D` (`0x6F` after the `0x00404730` branch
above) and `0x70` by v. With bit `0x1` set and bit `0x100` clear it is the small map view
`0x00404120(record, x, y, picture, atlas, zoom, 2)`; in every other case it is `0x00404730` again².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002752E0` |
| ² | `0x002B9591`-`0x002B9820` |

</details>

Last come the labels, with the record's word `+0x58` at `0x50` for the call:
`0x00403970(record, x, y, lx, ly, marker, zoom, t, res, p9, p10, p11, p12)`, with
`lx = (int)(0x002B6B50() * w + 2048 - w / 2)` and `ly = (int)(h * [0x01E0CE54] + 2048 - h / 2)`, w and h being the dwords
`0x01E0C1D8` and `0x01E0C1DC`¹. `0x002D8530(record)` follows and the word `+0x58` is put back².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B9825`-`0x002B98F8` |
| ² | `0x002B98FD`-`0x002B9916` |

</details>

With bit `0x40` set and `0x003BC160()` not negative, each of the `0x003BDCD0(q, marker byte +1)` entries that `0x003BDB30`
accepts is painted by `0x00403BC0` with the answers of `0x003BE2D0`, `0x003BECA0` and `0x003BEC50` on the marker's word
`+0x1C`, `0x003BEC50` also taking the word `+0x1E`. The record's dword `+0x90` is put back last¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B991B`-`0x002B99E1` |

</details>

Against `0x002BCB00` below, `0x002B8EE0` takes one more float t, makes no `0x00249EE0` box test, places a kind-1 marker by
the dwords `0x0209E5A8` and `0x0209E5AC` at the frame's own size, with no zoom and no s¹, uses no
`0x002DD2F0` clip, draws the sprite at 127, passes 2 where the other passes 1 to `0x00404120`, and gives `0x00403970` lx, ly
and t where the other gives 0, 0 and 1.0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B8FE4`-`0x002B90A9` |

</details>

The location map's markers go through `0x002BCB00(x, y, record, marker, res, zoom, mode, p8, p9, p10, p11)`, one marker
a call. It keeps the record's word `+0x5A`, byte `+0x5C` and dword `+0x90` and takes the pulse amount v from the
marker's dword `+0x50`¹. The marker's rectangle is²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BCB2F`-`0x002BCB67` |
| ² | `0x002BCB6A`-`0x002BCD08` |

</details>

| Kind byte `+2` | x, y | width, height |
|---|---|---|
| not 1 | words `+0x04`, `+0x06` times the zoom, plus x, y | words `+0x24`, `+0x26` times the zoom |
| 1 | the same plus the dwords `0x0209E5D8`, `0x0209E5DC` | the atlas frame's size times the zoom over s |

For kind 1 the frame is the marker's byte `+0x20` in the atlas group whose index is the word `+0x14` of the atlas
data, its size the two 12-bit fields of the frame's dword `+0x04`, and s the whole-number quotient `[0x01E0CE80] / 100`¹; a byte `+0x20` of `0xFF` ends the painter at once². Nothing is painted
when `0x00249EE0` finds the rectangle outside the box from (-128, -128) with the size of the record's words `+0x4C` and
`+0x4E` plus 256 each³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BCC07`-`0x002BCC2A` |
| ² | `0x002BCBF0`-`0x002BCCEB` |
| ³ | `0x002BCCF3`-`0x002BCD30` |

</details>

A second rectangle, 128 wider on every side, is the clip handed to `0x002DD2F0` below¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BCD36`-`0x002BCD71` |

</details>

A kind-1 marker is one sprite: `0x002D8C80(record, atlas, frame rectangle, rectangle)`, with the record's byte `+0x5C`
taken from the frame's byte 7 through the atlas table at its word `+0x12`. When v is not 0 the record's word `+0x5A`
is, for the draw, `a + sinf(f * pi / 30) * (((a >> 1) * v) >> 8)`, a being its own value and f the frame counter
`0x0208F570`. Both fields are put back and the painter ends¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BCD7B`-`0x002BCE74` |

</details>

Any other kind needs the picture of its map point at the marker's qword `+0x40`, or nothing more is painted. With bit
`0x20` of the marker's dword `+0x28` set and the mode 6, v is `0x100`. With bit `0x8000` clear the record's word
`+0x5A` becomes `128 + sinf(f * pi / 30) * ((v * 16) >> 8)`¹. Unless bit `0x2000` is set, the
point's picture is painted at a quarter of its size times the zoom, with the record's byte `+0x5C` at 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BCE79`-`0x002BCEEB` |
| ² | `0x002BCEF3`-`0x002BCF64` |

</details>

In a mode other than 6 with bits `0x8202` all clear it goes through
`0x00404730(record, marker, 0x003BEC50(word +0x1C, word +0x1E), x, y, zoom)` inside the clip¹, in the colour `0x002752E0` blends from the colours `0x6E` and `0x6B` of `0x002DD7E0` by v². Otherwise it is one sprite of the whole picture³: in the colour `0x80808080` with
the byte `+0x5C` at 0 when bit `0x8000` is set, else in the blend of `0x6C` and `0x6B` by v⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DBDD0`, `0x002DD2F0`, `0x002D8530` |
| ² | `0x002BCF71`-`0x002BD09E` |
| ³ | `0x002D8C80` |
| ⁴ | `0x002BD0A3`-`0x002BD170` |

</details>

The record's four fields are then put back¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BD175`-`0x002BD18B` |

</details>

With bit `0x8000` clear a second pass follows inside the clip, in the blend of `0x6D` (`0x6F` after the `0x00404730`
branch above) and `0x70` by v: with bit `0x1` set and bit `0x100` clear it is the small map view
`0x00404120(record, x, y, picture, atlas, zoom, 1)`; in every other case it is `0x00404730` again¹.
Last come the labels, `0x00403970(record, x, y, 0, 0, marker, zoom, 1.0, res, p8, p9, p10, p11)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BD190`-`0x002BD426` |
| ² | `0x002BD42B`-`0x002BD48B` |

</details>

With bit `0x40` set and `0x003BC160()` not negative, each of the `0x003BDCD0(q, marker byte +1)` entries that `0x003BDB30`
accepts is painted by `0x00403BC0` with the answers of `0x003BE2D0`, `0x003BECA0` and `0x003BEC50` on the marker's word
`+0x1C`, `0x003BEC50` also taking the word `+0x1E`¹. The record's dword `+0x90` is put back².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BD490`-`0x002BD557` |
| ² | `0x002BD560` |

</details>

A point's name comes from `0x002B9C70` by its kind byte `+0x0D`:

| Kind | Name |
|---:|---|
| `1` | the area name `0x00377B60` ([area flags](../World-Areas-And-Travel/area-flags-navimapdata.md)) |
| `2` | an NPC name, `0x0026DEA0` with the Bank2048 bit (`0x0032A930`) ([NPC names](../Characters-And-Objects/npc-names.md)) |
| `3` | a shop's name, through the shop's name id `0x002FAE40` |
| `4` | the text id itself |
| other | the legend label of its icon `+0x08` |

The legend is the 14 pairs of icon frame and text id `0x187F`-`0x188C` at `0x00916A10`. The location map's legend
pane `0x002BC310` paints each row with `0x002BA650`, and the point list pane `0x002BA310` sizes itself to the widest name
(`0x002BA530`, measured with `0x0029CD00`) and paints each row with `0x002BD8C0`: the name and an icon, from the shared atlas¹ for icons below `0x13` and from the page's own atlas for the rest. `0x002B6310(location)` returns the area
of a sub-location's persistence group (`0x003C02B0`, `0x003BF6C0`;
[menu map files](../Game-Files-And-Data-Tables/menu-map-files.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035D460` |

</details>

`0x003C02B0(index, out)` reads row index of the directory list, 8 bytes a row after a count dword, and writes the index
as a word at `out + 0x00`, the row's group byte as a word at `+0x02`, the name text `0x002F9920(row dword +4)` at
`+0x08`, or a null pointer for a name id of -1, and `0x003C05F0(index)` at `+0x10`. It answers 1¹. The list is the low 32 bits of the qword `+0xE8` of `[0x02B457E0]` plus its word `+0x08`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C02F7`-`0x003C0326` |

</details>

With that sum 0, or an index not below the count dword (an unsigned compare), the row pointer is null and the reads at
`0x003C02FA` and `0x003C0302` go through it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C02DB`-`0x003C02EA` |

</details>

The point list pane takes its rows from the sub-location icons of the page's sloc block (`0x003BE2D0` of the page's
`+0x1C`), through `0x00402000(rows, page)`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BA347`, `0x002BA3A2` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | it walks kinds 3 to 8 with `0x003DFBB0` and `0x003DFB50`, keeping the entries `0x003FFF40` accepts; |   |
| 2 | unless the page's `+0x28` bit `0x200` is set, it skips an icon other than `0x14`, `0x17` and `0x18` whose 16-unit cell is not visited, on the visit mask that `0x00403F90` copies from `0x002551B0` (all `0xFF` when there is no visit mask or `+0x28` bit `0x8000` is set; the buffer of `0x003C4AE0` when bit `0x1` is set); | `0x00255150` |
| 3 | an icon `0x0E` adds no row: its entry number goes to `+0xC` of the row before it; |   |
| 4 | each other entry adds a 0x18-byte row {entry, kind `+8`, entry number `+0xA`, `0xFFFF` at `+0xC`}, and the count is returned (a null `rows` only counts). |   |

`0x004022F0(sloc, icon)` returns 1 when any icon of kinds 3 to 8 equals `icon`, treating `0x14`, `0x17` and `0x18` as one
icon¹. `0x00402250(x, y, page, kind, i)` returns the `at` position (`+4`, `+6`) of one sloc entry.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003BCBA0`, `0x003BCC46` |

</details>

Both legend procedures, `0x002B6CE0` of the overlay and `0x002BC310` of the location map, handle two messages. On message
1 they lay the pane out with `0x002432B0(pane + 0x50, the message's qword +8, 3, pane)`, copy the answer's words
`+0x04`, `+0x06`, `+0x08` and `+0x0A` to the pane's rectangle `+0x98` to `+0x9E`, store the painter (`0x002B6C80` or
`0x002BA650`) at `+0x120` of the draw record and the pane at its `+0xC8` and `+0xD8`, apply the descriptor (`0x00916850`
or `0x00916A48`) through `0x00247570` and call `0x00247930(pane, 0x62)`.

On message 15 they set bit `0x1` of `+0xC0`. Any other message goes to `0x005C5230`¹. The draw record is the qword `+0x18` of the qword `+0x10` of the pane's qword `+0x60`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B6CE9`-`0x002B6D9D`, `0x002BC320`-`0x002BC3CD` |

</details>

The painters `0x002B6C80` and `0x002BA650` differ only in their table, `0x00916818` for the overlay and `0x00916A10` for the
location map. For row i each puts the icon frame of pair i on node 2 and the pair's text¹ on node 0, and
answers 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F9860` |
| ² | `0x002B6C86`-`0x002B6CD3`, `0x002BA656`-`0x002BA6A3` |

</details>

`0x002BA310(owner, page, res)` answers the pane, or 0 when `0x00264150()` is not 0 or `0x00402000(0, page)` finds no row¹. It creates the `0x3E0`-byte pane with procedure `0x002BD680`², stores res at
`+0x3D0`, the owner at `+0x3C0` and the page at `+0x3C8`, calls `0x003678F0()`, and fills the rows at `+0xC0` with
`0x00402000`, keeping their count in the word `+0x3D8`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BA332`-`0x002BA34E` |
| ² | `0x00244F50` |
| ³ | `0x002BA358`-`0x002BA3B1` |

</details>

The width is the widest name¹ plus `0x0024ABC0() * 48.0`, cut to a whole number and at least `0x90`; it is
sent to the owner as message `0x28` through the owner's qword `+0x00`, when both are not null².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BA530` |
| ² | `0x002BA3B8`-`0x002BA413` |

</details>

The pane's own rectangle `+0x98` to `+0x9E` comes from layout record 3 of res's qword `+0x18`¹. The list
is the qword `+0x18` of the pane's node 2: its byte `+0xFC` becomes `0xFF` and `0x002D4930(list, count)` sets its length². The row shown first is 0 unless bit `0x100` of the page's dword `+0x28` is set; then it is
the first row whose word at `+0x0C` equals `0x00264770()`, or the count when no row does, and `0x002D46F0(list, row)` sets
it³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002432B0` |
| ² | `0x002BA415`-`0x002BA477` |
| ³ | `0x002BA47C`-`0x002BA4C4` |

</details>

Last, the list gets bit `0x10000` in its dword `+0xE0`, bit `0x8000` in its dword `+0xE4`, the row painter `0x002BD8C0`
at `+0x120` and the pane at `+0xC8` and `+0xD8`, and `0x00246AC0(pane)` runs¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BA4C9`-`0x002BA4FE` |

</details>

The procedure `0x002BD680` goes by the message (jump table `0x002BD878`, `0x002BD69B`-`0x002BD6BD`). The answer is 0 for all
of the messages below; any other message goes to `0x005C5230` and its answer is returned¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BD858`-`0x002BD85E` |

</details>

- 1: applies the descriptor `0x00916BD8`¹, calls `0x00247930(pane, 0x62)` and sets bit `0x8` of every button
  legend entry with `0x0029E6D0(0)`².
- 2: sends the owner message `0x27` while the word `+0x3DA` is 0³.
- 8 and 9: store 1 for 8 and 0 for 9 in the dword `+0xE4` of the menu dispatcher `[0x0209AC30] + 0x100`, when there is
  one⁴.
- `0x0A`: runs the list's input `0x002D3900`⁵.
- `0x0C`, with `0x8000` in the message's qword `+0x08`: sends the owner message `0x25` with the kind and the entry
  number of the row that the qword `+0x10` counts. With `0x8002` it closes the pane⁶, and with any other
  value it does nothing⁷.
- `0x0E`: gives the pane the focus with `0x002470D0`⁸.
- `0x0F`: sets the word `+0x3DA` to 1, clears bit `0x8` of the legend entries with `0x0029E6D0(1)` and sends the owner
  message `0x26`⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00247570` |
| ² | `0x002BD6BF`-`0x002BD6E2` |
| ³ | `0x002BD75F`-`0x002BD7A1` |
| ⁴ | `0x002BD834`-`0x002BD843`, `0x0027FB50`-`0x0027FB69` |
| ⁵ | `0x002BD714`-`0x002BD74A` |
| ⁶ | `0x00244F00` |
| ⁷ | `0x002BD7B6`-`0x002BD811` |
| ⁸ | `0x002BD6F7`-`0x002BD6FF` |
| ⁹ | `0x002BD816`-`0x002BD82F` |

</details>

The messages `0x25`, `0x26` and `0x27` go through the qword `+0x00` of the owner `+0x3C0`, when both are not null;
`0x26` and `0x27` carry two zeros¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BD775`-`0x002BD79F` |

</details>

### Page element helpers

The element list of a map page is linked through `+0x60`. The two page procedures¹ share these
helpers:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B7B80`, `0x002BAF80` |

</details>

- `0x004026B0(list, id)` finds the element whose byte `+1` is `id`; `0x00402200` the first with `+0x28` bit `0x20`;
  `0x00402230` the first with bit `0x1`, or the head.
- `0x003C4AB0()`¹ passes the block at `0x02EBA488` to `0x002DD550(block, -4)`, which writes it
  into the GS command buffer being filled (`0x02EBEFC8 + 0x18 x [0x02EBEFF0]`) and flips the buffer²
  ([Render command list](../Graphics/render-command-list.md)).
- `0x00402DB0(element, buttons)` moves the cursor³: bits `0x10`, `0x40`, `0x80` and `0x20` take the
  element named by bytes `+8`, `+9`, `+0xA` and `+0xB`, and the element stays put when that id is `-1` or absent.
- `0x004023D0(lines, line)` returns 1 when the line list (linked through `+0x98`) already holds a line with the same
  two ids (`+0x80`, `+0x82`) and the same two end points (`+0x84`/`+0x86`, `+0x8C`/`+0x8E`), each pair in either
  order; the element-list rebuild `0x00402A40` asks it before adding a line⁴.
- `0x00402C30(element, row)` copies the `0x30`-byte row to the element, measures the name `+0x10` with `0x0029CD00` at
  scale 1.0 into the words `+0x48` and `+0x4A` when the name is not null, clears the links `+0x60` and `+0x68` and
  stores the picture `0x003BF520(row word +0x1C, row word +0x1E)` at `+0x40`.
  - The rectangle `+0x30` to `+0x36` and the scale `+0x38` depend on the row's kind byte `+2`: for kind 1 the position
    words `+0x18` and `+0x1A`, the measured size and 0.75, with bits `0x6` of `+0x4E` set; otherwise the row words
    `+0x20` to `+0x26` and 1.0⁵.
- `0x00403130(list, zoom)` sets the size `+0x34`/`+0x36` of every element of type 1 (byte `+2`) to its base
  `+0x48`/`+0x4A` divided by the zoom.
- `0x00403180(list, selected)` animates each element per frame: `+0x4C` steps by 16 up to `0x80` (`0x40` with `+0x4E`
  bit `0x2`) while `+0x4E` bit `0x1` is set, and otherwise down to 0 (`0x40` with bit `0x2`). The highlight `+0x50`
  rises by 16 to 256 on the selected element and falls by 16 to 0 on the others.
- The same pass grows each element's scale `+0x38` by 0.05625 (0.046875 when the language test `0x00254A10` is true) to
  1.0, or shrinks it to 0.9 (0.75) with `+0x4E` bit `0x4`.
- While `0x00264790()` is below 1, `0x00402F00(list, w, h)` copies the first bit `0x1` element's rectangle
  `+0x20`-`+0x26` to `+0x30`-`+0x36`, projects the party leader⁶ through the
  minimap view⁷ and shifts the element by how far the leader falls outside a `w` by `h` box.
- `0x00402610(item, src)` stores `0x00275320` of the item's current values at `+0`, copies `src`'s rectangle
  `+0x30`-`+0x36` to `+8` and clears `+0x10`; `0x004026D0(out, src)` copies the same rectangle twice; `0x004022D0` sets
  a rectangle: the words {0, 0, 8, 8} at `+0x00` and again at `+0x08`, and `0x100` at `+0x10`⁸.
- `0x00403330(fade)` raises `+0x10` by a sixth of its distance to 256, at least 6, and returns true at 256.
- `0x00403600(out, sprite)` and `0x00403F00` (pane `0x002BC9C0`) size and draw a sprite 1.75 times its height
 ⁹.
- `0x004041D0(slots)` releases three child widgets (`0x0024A680(w, 1)`) and the buffer in the fourth slot¹⁰, for
  the location container¹¹ and the field-time container¹².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B8435`, `0x002BBD60` |
| ² | `0x003A1DB0` |
| ³ | `0x002BBBD4` |
| ⁴ | `0x00402B25` |
| ⁵ | `0x00402C3A`-`0x00402D09` |
| ⁶ | `0x0035D320`, `0x003588B0`, `0x00265020` |
| ⁷ | `0x003C3F90`, `0x00202B70` |
| ⁸ | `0x004022D2`, `0x004022DA`, `0x004022DC`, `0x004022E3` |
| ⁹ | `0x002D8C80` |
| ¹⁰ | `0x003697F0` |
| ¹¹ | `0x002BADD9` |
| ¹² | `0x003CB931` |

</details>

The location map's caption pane `[0x02B62D78]` (created by `0x00402680`, procedure `0x00403380`) carries an icon and three
labels. `0x00402490(texts)` sets the labels from the text ids at `+8`, `+0x10` and `+0x18` of its argument (`-1` keeps a
label; `-1` at `+0x10` also clears bit `0x1` of node 3, which sits between the first two labels, and any other value
sets it), measures the first with `0x0029CD00` to place the rest, and a non-negative `+0` picks the row of node 1 of the
widget at `+0x18` of node 4. `0x00402730(atlas, group, frame)` sets the icon and moves the second label past its width.

`0x00402730` works on the pane `[0x02B62D78]` and does nothing when that is null. The atlas goes to the pane's qword
`+0xC0`, the group to its word `+0xC8` and the frame to its word `+0xCA`, before the atlas and frame tests¹. The x word `+0x0C` of the pane's second node (qword `+0x08` of the list at `+0x60`) becomes
the pane's word `+0xCC` plus the frame's width, or the word `+0xCC` alone with a null atlas or a negative frame².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00402730`-`0x00402756` |
| ² | `0x0040275E`-`0x004027C1` |

</details>

The width is found in the atlas data `D = [atlas + 0x20] + 0x30`:
`g = word [D + 0x14 + 2 * (group >> 8)] + (group & 0xFF)`, `f = word [D + 0x14 + 2 * g] + frame`, and the width is the
low 12 bits of the word `+0x04` of the 8-byte record f in the table at `D + word [D + 0x10]`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0040276D`-`0x004027A8` |

</details>

`0x002BA1B0(v)` gives the location container a y from the menu bars: the screen height `0x01E0C1DC`, less
`0x002C9430(0x81)` when `0x002C9430(0x80) + v` is not 0.

`0x002C9430(a)` takes the bar widget `[0x0209AC30] + 0x2B8` when the low seven bits of a are 0 and `[0x0209AC30] + 0x2C8`
otherwise. With bit `0x80` of a and bit `0x1` of the widget's `+0xD0` both set it answers the sum of the signed words
`+0xDA` and `+0xD6`, and for the second widget the screen height `0x01E0C1DC` less that sum; in every other case it
answers the signed word `+0xCE`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002C9437`-`0x002C9486` |

</details>

`0x002BA1F0` is the location sprite pane's continuation, which the pane's procedure `0x002BC9C0` installs at its
`+0x08` on message 1¹: it clears the pane's cell `0x0209E5F8`², and when the
location container `0x0209E5F0` is gone and `0x00402220` answers 0, it returns to the menu with `0x002814E0(0x417)`. `0x002BC2C0`, the exit callback `0x002BAF80` installs³, does the same when neither `0x0209E5F0` nor `0x0209E5F8` is set, after `0x00285F00(0x0209E608)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BCA18`, `0x002BCA1F` |
| ² | `0x002BA1FC` |
| ³ | `0x002BB202` |

</details>

### What is shown

The story gate `0x0032A8A0` ([Story flags](../Story-Events-And-Hunts/story-flags.md)) and the encoded-id query
`0x00309EC0` decide every map element:

| Element | Shown when |
|---|---|
| area point (`0x003C18A0`) | its gate (word `+0xE`) passes and the area is current, visited or its map is owned, or one of two more bits of its state is set (`0x003BCBA0`). The gate passes when it is `0xFFFF`; with no bit of `0xFC0` in the point's dword `+0x10` it is the story gate `0x0032A8A0`, otherwise the encoded-id query `0x00309EC0(gate, 0)`, and a failed query still passes when the area is current or visited, state bits `0x401` (`0x003C18BF`-`0x003C1915`). The point then shows when `0x003BCBA0`'s state is non-zero (`0x003C195F`-`0x003C1965`): bit `0x1` the current area, `0x400` visited, `0x2` the encoded-id query passing for a point gated by it and the map owned (`0x002543F0`) for any other, `0x8000` bit `0x800` of the map-data widget's `+0xD0`, and `0x1000` an icon `0x14` (with `0x17` and `0x18`) in the area's sloc block, which also makes an empty state `0x2800` unless that `+0xD0` bit is set or the widget's `+0xCA` is 6 (`0x003BCBC3`-`0x003BCC77`). While `0x02B457D8` is set the gate is skipped, and a point whose area `+0xC` equals `0x0037ED70()` shows (`0x003C1918`-`0x003C193E`); with the widget's `+0xCA` at 6, a `0x0037ED80()` of 1 shows it (`0x003C1945`-`0x003C195D`) |
| link point (`0x003C0F70`) | its gate `+0x16` passes; in mode 6 that is enough. Otherwise the point its byte `+0x14` names, unless that is `0xFF`, must pass its own gate and not have flag `0x800` (`0x003C0FBC`-`0x003C0FF7`), and the map must be owned or gate `+0x12` be `0xFFFF` or set |
| label (`0x003C2320`) | revealed; otherwise "???" (`0x3EC`, `0x003C25B1`) |
| location (`0x003C12B0`) | its kind's gate passes and its map is owned, or one of its points can be drawn |
| World Map destination (`0x003C08B0`) | its area entry's region byte `+0xA` is non-zero and the story counter (`0x00265270`) is below its word `+8`, where `0xFFFF` never hides (`0x003C08DD`-`0x003C0930`); then it shows when it is the current area, when the screen mode's own test passes (mode 0 every area, 2 the area gate `+0x14` through `0x003C0B70`, 3 the area's bit at `+0x270`, 4 its map owned through `0x003C0BE0`, 6 `0x003C0A00`), or when one of its persistence groups passes `0x003C0D70(g, 1)` (`0x003C0936`-`0x003C09E4`) |
| icon of a sub-location (`0x003DFB50`, `0x003FFF40`, `0x00400CF0`) | its word `+0xA` is 0, or its gate passes; 1 never shows, nor an entry whose word `+0x8` is 0; any other value goes to the gate `0x0032A8A0` sign extended (`0x003FFF40`-`0x003FFF62`) |

`0x003BCBA0` builds the state an area point reads: bit `0x1` for the current area¹, bit `0x400` when any of
the 32 saved bytes at `[0x020927C0] + 0x224 + 32 x entry` is non-zero², and bit `0x2` when the map is held:
the item in word `+0x0E` of the point when that word is not `0xFFFF` and any of bits `0xFC0` of its `+0x10` is set³, otherwise the area's map as a key item of class `0x8000` (`0x002543F0`; the map list is `menumap_area.bin`
`+0xC`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C1070` |
| ² | `0x00255200` |
| ³ | `0x003C06E0` |

</details>

`0x003C06E0(entry)` answers by the word `+0x0E` and bits `0xFC0` of the dword `+0x10`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C06EB`-`0x003C0738` |

</details>

| Case | Answer |
|---|---|
| the word is `0xFFFF` | 1 |
| bits `0xFC0` clear, the gate `0x0032A8A0(word)` passes | 3 |
| bits `0xFC0` clear, the gate does not pass | 6 |
| bits `0xFC0` set, `0x00309EC0(word, 0)` is not 0 | 9 |
| bits `0xFC0` set, `0x00309EC0(word, 0)` is 0 | `0x18` |

### The minimap

The minimap is the widget `0x003C5910`, at `0x02B476B0`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C80C0` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x003C5E00` shows it and `0x003C58B0` hides it (see [Who shows and hides the minimap](#who-shows-and-hides-the-minimap)). |   |
| 2 | Every world tick, `0x003C6000` keeps it in step while the save-RAM status allows it and copies the party position to `0x02B45810`. The tick calls `0x0035D070` first and does nothing more without bit `0x1` of `0x02B45A00`.<br>• With bit `0x4` it opens or closes the widget: when `0x00254A50()` answers 0 and `0x00377750()` answers non-zero it calls `0x003C80C0` and sets bit `0x2`, unless bit `0x2` is set already; otherwise, with bit `0x2` set, it calls `0x003C8070` and clears the bit.<br>• The position copy, `0x003C5500` and `0x003C5060` run only when `0x00359150` answers non-zero. Last it zeroes each of the two handle dwords `0x02B45970` and `0x02B45974` that is not 0 and that `0x003588B0` no longer finds.<br>• `0x00359150(out)` writes the position only when the handle dword `0x022C7FE0` is not 0, `0x003588B0` resolves it, `0x00267330` of the unit's byte `+0x15` answers 0 and `0x002EA6A0` and `0x002E9FE0` both answer non-zero: then `0x00265020(unit, out, out + 4, out + 8)`, 1.0 at `out + 0x0C`, answer 1.<br>• In every other case, a null out among them, it writes (0, 0, 0, 1.0) through out and answers 0. | `0x00377750`<br>`0x00359150`<br>`0x003C6042`-`0x003C6049`<br>`0x003C6018`-`0x003C6070`<br>`0x003C6077`-`0x003C609B`<br>`0x003C60A0`-`0x003C60C9`<br>`0x0035915D`-`0x003591E9`, `0x003591C8`-`0x003591D8` |
| 3 | Its draw callback `0x003C32B0` calls `0x003C4070` in mode 0, which draws, in this order:<br>• the zone's own map picture `[0x02B457F0]` at 4 pixels per world unit;<br>• the party trail while `0x02B45A38` and the trail's point count `0x02B45962` are not 0, at 70/128 of the draw's alpha `+0x58`;<br>• a 12-spoke ring: the lines of the zone's entries, each drawn at 12 places 30 degrees apart on a circle of radius 0.5, at a quarter of the alpha;<br>• the blinking party marker while `0x02B45A28` is not 0;<br>• up to 64 icons;<br>• a mark at the controlled character's position (`0x003C29A0`, which finds the character with `0x003588B0` and reads its position with `0x00265020`) while that character's handle `0x022C806C` is not 0 and `0x00264790` returns 0 or less; `0x003C29A0` itself draws nothing when no actor has the handle, when `0x00272DE0` answers 0.0 for it or when `0x0035D3D0` answers null;<br>• the mark is a sprite of that sheet, `R` being the sheet's `+0x20` and its frame table, 8-byte entries `x`, `y` and `size`, starting at `R + word [R + 0x40] + 0x30`.<br>• View mode 0, the record's dword `+0x00`, takes the entry `word [R + 0x44 + 2 * word [R + 0x4C]]`, and the draw's palette byte `+0x5C` becomes `byte [R + word [R + 0x42] + 0x30 + (b >> 4)] + (b & 0xF)` for the entry's byte `+0x07` `b`.<br>• The character's position (x, y, z) from `0x00265020` goes through the caller's matrix `0x02B476F0` as `(x, 0, z, 1)` with `0x00202B70`.<br>• With `w = size & 0xFFF` and `h = (size >> 12) & 0xFFF`, the pivot is `((w >> 1) - 7, (h >> 1) - 1)` and the angle is `a = -(0x00265200(character) - pi / 2)`, with `a += 2 * pi` when `a <= -pi` and then `a -= 2 * pi` when `a > pi`.<br>• The point comes back from `0x00862930` in sixteenths of a pixel, each coordinate `c` giving `(c + 0x10) >> 4` when `c & 0xF` is 8 or more and `c >> 4` otherwise; the box is that point less the pivot, `w` wide and `h` high.<br>• It draws `0x002D8D10(draw, sheet, (x, y, w, h), box, record, 1.0)`, the record being flags 4, `a`, no corner colours and the pivot, and puts the palette byte back.<br>• In the other view modes there is no `0x00272DE0` test and the sheet is the caller's fourth argument.<br>• The entry is `word [R + 0x48 + 2 * word [R + 0x44]]` with the same palette byte, which stays set; the point is the same matrix product kept as floats and the box corner is `(int(X - (w >> 1) + 7), int(Y - (h >> 1) + 1))`.<br>• It saves the draw's `+0x80`, `+0x5A` and `+0x90`, sets `+0x80` to `0x1001`, `+0x90` to `0x80808080` and the brightness `+0x5A` to `int(50.0 * sinf(t * pi / 30.0) + 170.0)`, `t` being the UI tick counter `0x0208F570`, draws with the caller's fifth argument as the scale and puts the three back;<br>• and `0x003C37B0`, which returns at once unless `0x02B45970` or the current party record's `+0x08` (`[0x022C8078]`) is not 0, and for `0x02B45970` reads the position of the actor `0x003588B0` finds for it. | `0x004001D0`<br>`0x003C4B20`<br>`0x003C42F8`-`0x003C432D`<br>`0x003C34E0`<br>`0x003C43E0`-`0x003C4451`<br>`0x003C2E60`<br>`0x003C447C`<br>`0x003C3340`, `0x00400CF0`<br>`0x003C4616`-`0x003C4640`<br>`0x003C29F7`, `0x003C2A05`, `0x003C2A26`<br>`0x003C2A2C`-`0x003C2A88`<br>`0x003C2A8B`-`0x003C2AB1`<br>`0x003C2AE9`-`0x003C2BC1`<br>`0x003C2ABE`-`0x003C2B79`<br>`0x003C2BC6`-`0x003C2BF0`<br>`0x003C2CC4`-`0x003C2D13`<br>`0x003C2C4B`-`0x003C2D9C`<br>`0x00861F0E`<br>`0x003C2C1A`-`0x003C2C34`, `0x003C2DBE`-`0x003C2E33`<br>`0x003C4658`<br>`0x003C37DA`-`0x003C3807`<br>`0x003C3887`-`0x003C389B` |
| 4 | While the map is jammed (`0x00377780`, verb `setnavimapjamming`), `0x004001D0` draws its jamming passes over the picture and `0x003C4070` draws nothing after the picture: no trail, ring, party marker, icons or marks (`0x003C42B3`-`0x003C42C3`, which jumps to `0x003C4670`). | `0x00401620`, `0x004014E0`, `0x004010A0` |

The parts of that draw:

- `0x003C6140(writer, record)` (`0x003C3595`, from the ring) scales the eight constant bytes `0x01EFE370`-`0x01EFE377` by the
  record's words `+0x5A` (bytes 0-2 and 4-6) and `+0x58` (bytes 3 and 7), each `(byte x word) >> 7`, opens a packet
  (`0x00248EB0(writer)`), moves the writer's cursor `+0x10` on by `0x30` and writes the two colours as four dwords each,
  moving the cursor by `0x10` after each.
- `0x003C7EA0(record, m, r, n, first)` (`0x003C326D`, from the party marker) emits a fan of `n` vertices through
  `0x00181350(v, 1)`: the point (0, 0, 0, 1) through the matrix `m`¹ with the record's colour
  bytes `+0x94`-`+0x97`, then n - 1 points in the colour `0x00D116A0` (0, 0, 0, 0x80): the first is `first`, each next
  is the previous through the matrix `r`, and all go through `m`.
- `0x003C2E60(record, m, span, radius)` draws the marker as a fan over the angle `span`, centred on the angle `-pi / 2`.
  The number of steps k is `span * 6 / pi` cut to a whole number, at least 1; each step is `span / k`, the fan has
  `n = k + 2` vertices and starts at the angle `s = -pi / 2 - span / 2`².
  - `0x003C4070` calls it with a span of `pi / 2` and a radius of 80.0, or 40.0 in mode 2³, which
    makes 3 steps and 5 vertices; the marker's heading is in the matrix the caller turns just before
   ⁴.
- Its colour is the record's bytes `+0x90` to `+0x93`, the first three scaled `(byte * word) >> 7` by the word `+0x5A`
  and the fourth by the word `+0x58`, stored as the dword `+0x94`⁵.
- It fills a packet through a writer⁶: n, a copy of m, an identity matrix turned by one step⁷, the four colour bytes as dwords, (0, 0, 0, `0x80`), the point at the angle s and the radius, and the
  registers that close it, among them the record's qwords `+0x80` and `+0x78`⁸.
  - The copy of m and the turned matrix both pass through the 64 bytes at `0x022D8F30`, which keep the turned matrix
   ⁹.
- It then sets the draw state (`0x00181560`, `0x00181910(record +0x80)`, `0x001816B0(record +0x78)`, `0x00181870`,
  `0x00181930`), makes the fan's matrix with `0x00202D70(local, record, m)` and calls
  `0x003C7EA0(record, local, turn, n, first)` with `first` the point `(cos s * radius, sin s * radius, 0, 1.0)`, and
  ends the draw with `0x00181330`¹⁰.
- `0x004006A0(table)` (from `0x004001D0`) draws every triangle of an index table (count the `i16` at `+0x04`, 12-byte
  entries from the pointer at `+0x18`) in packets of at most 24. Each entry's three index pairs become a `0x20`-byte
  row. A packet is drawn when it holds 24 rows¹¹ or the entries run out¹², and a new packet is
  opened¹³ while entries remain¹⁴, so no entry is dropped.
- The packet header is the packet's row count ORed with `0x3025C00000008000` when `0x00377780()` reports the map
  jammed, or `0x302DC00000008000` otherwise, with `0x412` as its second qword¹⁵.
- `0x004001D0(a, view)` takes the picture from the first qword of what `0x003C8060()` answers, reads its size from the
  words `+0x14` (W) and `+0x16` (H) of the header at its qword `+0x20`, and calls `0x00400E80(picture)`
 ¹⁶.
  - It then builds two matrices from the identity¹⁷, with `k = 0.075 / 128` and w and h the view's floats
    `+0x04` and `+0x08`¹⁸: the first gets `+0x00 = w * k`, `+0x14 = h * k`, `+0x30 = w * 0.5`
    and `+0x34 = h * 0.5`; the second `+0x00 = w * k / s` and `+0x14 = h * k / s`, then `0x00398C50(second, r)`, then
    `+0x30 = x - ox` and `+0x34 = y - oy`.
- Here s is the view's float `+0x20`, r its float `+0x1C`, x and y its floats `+0x0C` and `+0x10`, and ox and oy the
  floats `+0x10` and `+0x14` of what `0x003C8060()` answers.
  - Both matrices go with `4.0 / W` and `4.0 / H` to `0x004017D0(a, first, second, 4.0 / W, 4.0 / H, 0x01E0C590)` and to
    `0x00401D40`, which gets the picture as a seventh argument; then `0x004006A0(0x01E0C590)` draws¹⁹.
  - When `0x00377780()` is not 0 the jamming passes follow: `0x00401620(picture)`,
    `0x004014E0(a, first, second, 4.0 / W, 4.0 / H)` and `0x004010A0` with the same five and the picture
   ²⁰.
- `0x004001D0` passes the table `0x01E0C590`²¹, whose count is 136 in the executable. No instruction writes
  that count: `0x004006A0` reads it at `0x004006AC`, `0x0040070A` and `0x004007BB`, and `0x004017D0` and `0x00401D40`, which also
  receive the table, read only its `+0x00`, `+0x02`, `+0x08` and `+0x10`. Its triangles are drawn as five packets of 24 and
  one of 16.
- `0x00400870(rows, n)`²² builds each triangle's three vertices from the row's index pairs: x and y from the
  float pairs at `0x02B5F2D0`, four ints from the floats at `0x02B5F2A0` and the pair at `0x02B5F820`; it submits them three
  at a time²³.
- `0x004010A0` (the jamming pass) takes two phases from the frame counter `f` at `0x0208F570`, `sinf((f % 60) × π / 60)`
  and `sinf((f % 30) × π / 30)`, modulo 60 and modulo 30 as angles through `0x00861F0E` (`sinf`; `0x00401139`-`0x004011A9`),
  beside a third angle `f × π / 15` of the whole counter²⁴. It then fills the vertex scratch
  `0x02B5FD70` with `0x004019F0`²⁵ and submits it with `0x004009C0`²⁶.
- What the pass does with those angles²⁷: the sine of the third, `sinf(f * pi / 15)`, is the
  first row's wave angle a. The two phases set the strength
  `S = g1 * 50 * sinf((f % 60) * pi / 60) + g2 * 50 * sinf((f % 30) * pi / 30)`, where g1 and g2 are two values of
  `0x004005E0()`.
- A generator value g, here and below, is 1.0 while the dword `0x022D9138` is 0; otherwise it is the next step of the
  generator at `0x01EF93E8` read as a float, done inline²⁸.
- It makes 128 rows, y from -640.0 to 630.0 in steps of 10.0, its counter running from -64 up to 64
 ²⁹.
  - For each row `dx = sinf(a) * S * (g - 1.0) * 10.0` and `dy = ((g - 1.0) * 10.0 - 5.0) * 10.0` with a second g, and
    after the row a grows by `(g - 1.0) * pi / 8` with a third g³⁰. The
    second g is also stored at the dword `0x022D92E0`, and the 16 bytes at `0x022D92E0` are copied to `0x022D8F90`
   ³¹.
  - With the generator off every g is 1.0, so dx is 0, dy is -50.0 and a does not move.
- A row is a `0x30`-byte point: dx at `+0x00` and `+0x10`, `y + dy` at `+0x04` and `+0x14`, 0 at `+0x20` and y at
  `+0x24`³².
- The rows go out 32 at a time, so in four packets. A packet is opened with `0x00271450`, `0x002714A0` and `0x002714E0` on a
  local render state and the rows are written from `+0x10` of its cursor³³. When it holds 32
  rows, or the rows have run out, its header becomes the row count ORed with `0x5028C00000008000` and the qword
  `0x42412`, and `0x004019F0` runs on it with this pass's own six arguments³⁴.
- The packet is then closed: `0x00271100`, four dwords after the rows (`0x10000000`, `0x13000000`, the address
  `0x02EBB788` ORed with `0xA0000007` and shifted right 3, `0x10000000`), `0x00271080` and `0x00270FF0`
 ³⁵. After the last packet come `0x004009C0()` and `0x00181330()`³⁶.
- `0x004019F0(points, n, m, q, ..., scaleX, scaleY, picture)` sets a block up from `m` and `q`³⁷ and writes
  two scratch vertices per `0x30`-byte point at `0x02B5FD70 + 0x30 x [0x02B62D70]`, counting it up: x - 640 and x + 640
 ³⁸ with the point's `+0x24`, transformed by the block³⁹.
- Each of those vertices carries the colour bytes `0x80`, `0x80`, `0x80` with the alpha from argument 7's `+0x58`, and
  texture coordinates from the picture's words `+0x14`, `+0x16` times `scaleX`, `scaleY`.
- `0x004009C0()` hands the 256 scratch vertices to the batcher as a strip (`0x00181460(0x02B5FD70, 256)`), then for every
  six vertices up to 250 appends vertices 0 and 1, then 4, 1, 4 and 5 one at a time⁴⁰, and resets
  `0x02B62D70` to 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00202B70`, `0x00202CA0` |
| ² | `0x003C2EA5`-`0x003C2F47` |
| ³ | `0x003C45A2`-`0x003C45C4` |
| ⁴ | `0x003C4575`-`0x003C4582` |
| ⁵ | `0x003C2E9E`-`0x003C2F1B` |
| ⁶ | `0x00248EB0` |
| ⁷ | `0x00203170`, `0x00398C50` |
| ⁸ | `0x003C2F4B`-`0x003C31BD` |
| ⁹ | `0x003C2F8F`-`0x003C2FB0`, `0x003C300C`-`0x003C302E` |
| ¹⁰ | `0x003C31C2`-`0x003C3272` |
| ¹¹ | `0x00400705` |
| ¹² | `0x0040070F` |
| ¹³ | `0x004007C7` |
| ¹⁴ | `0x004007C3` |
| ¹⁵ | `0x00400721`-`0x0040073B` |
| ¹⁶ | `0x0040020D`-`0x00400236` |
| ¹⁷ | `0x00203170` |
| ¹⁸ | `0x0040023B`-`0x00400353` |
| ¹⁹ | `0x00400359`-`0x00400389` |
| ²⁰ | `0x0040038E`-`0x004003DB` |
| ²¹ | `0x0040032C` |
| ²² | `0x004007B6` |
| ²³ | `0x00181350` |
| ²⁴ | `0x004010C3`-`0x00401130` |
| ²⁵ | `0x00401353` |
| ²⁶ | `0x00401478` |
| ²⁷ | `0x00401130`-`0x00401206` |
| ²⁸ | `0x0040121C`-`0x00401248` |
| ²⁹ | `0x004011BE`-`0x004011E5`, `0x004012D4`, `0x004013B7`, `0x004013EA`-`0x004013F9` |
| ³⁰ | `0x00401210`-`0x004012CA`, `0x0040141A`-`0x0040146E` |
| ³¹ | `0x00401299`-`0x004012B9` |
| ³² | `0x004013EA`-`0x00401416` |
| ³³ | `0x004013C1`-`0x004013E6` |
| ³⁴ | `0x004012CF`-`0x00401353` |
| ³⁵ | `0x00401358`-`0x004013B2` |
| ³⁶ | `0x00401478`-`0x0040147D` |
| ³⁷ | `0x00202D70` |
| ³⁸ | `0x008C5A98` |
| ³⁹ | `0x00202B70`, `0x00202CA0` |
| ⁴⁰ | `0x00181350` |

</details>

The ring takes its entry count from `0x00264AC0(list)`¹, the first dword of that per-class table of the zone
script's image (header `+0x70`, `0x00264AE0`), and gets a 6-byte style for each entry from `0x002648F0(entry, out)`²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C350B` |
| ² | `0x003C35D5`, `0x003C36BA` |

</details>

- the defaults are bytes 1, 1, 1, 1 and the word `0xFFFF`;
- for an entry, `0x00264920` refills them from record `+0x1D` of the image's table at header `+0x8C`¹:
  the story-flag gate `0x0032A8A0` of its words 0, 1, a mode word (4 on a chocobo, `0x00303EC0`; 3 while `0x003135C0`
  answers; else 2) and 6, then its word 5.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00264870` |

</details>

The ring draws the lines of its entries with `0x003C7B30`, twice: with the colour pair at `0x01EFE370` for the entries
whose byte 2 is 1¹, and with the pair at `0x00D11640` for those whose byte 2 is 0². Each call `0x003C7B30(record, m, n, t, class, pair, k)` goes through entries 0 to `n - 1` of
the class³ and draws an entry only when all of these hold⁴: the entry is not null;
its float `+0x0C` is not 0; `0x002648F0` answers non-zero or k is not 0; style byte 0 is set; and style byte 2, read as
a signed byte, equals k.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C3642`-`0x003C3668` |
| ² | `0x003C372B`-`0x003C374E` |
| ³ | `0x002649B0` |
| ⁴ | `0x003C7CF4`-`0x003C7D40` |

</details>

Around those calls `0x003C34E0(record, m, class)` does this. `0x00202D70(local, record, m)` makes the matrix both
`0x003C7B30` calls receive¹, and `0x003C6140` opens the writer. Before each call it walks the
entries with `0x002649B0(class, i)` and writes two points through the writer's cursor for every entry it keeps, moving
the cursor by `0x10` after each: (float `+0x00`, 0, float `+0x08`, 1.0) and (float `+0x10`, 0, float `+0x18`, 1.0)².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C357D`-`0x003C3588` |
| ² | `0x003C35B0`-`0x003C363C`, `0x003C3695`-`0x003C3725` |

</details>

An entry is kept when it is not null, its float `+0x0C` is not 0 and its style byte 0 is not 0. The first walk also
wants style byte 2 equal to 1; the second wants it 0 and wants `0x002648F0` to answer non-zero¹, which the
first walk does not test.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C36BF` |

</details>

After the first `0x003C7B30` it calls `0x003C2870(writer, record, t)` and `0x003C6270(writer, record)`; after the second,
`0x00181330()` and `0x003C2870(writer, record, t)` again¹. With an entry
count of 0 from `0x00264AC0` the function does nothing².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C366D`-`0x003C3685`, `0x003C3753`-`0x003C3763` |
| ² | `0x003C3514` |

</details>

`0x003C7B30` takes a pair's first colour `a` from bytes 0-3 and its second `b` from bytes 4-7, each byte scaled
`(byte x word) >> 7` by the record's word `+0x5A` (bytes 0-2 and 4-6) or `+0x58` (bytes 3 and 7)¹, and gives both vertices of a line the colour `(a + (b - a) x t) x 0.5`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C7B7E`-`0x003C7BF4` |
| ² | `0x003C7C22`-`0x003C7CB6`, `0x003C7E00`-`0x003C7E0C` |

</details>

`t` is `(f % 60) / 30` of the frame counter `0x0208F570`, folded to `2 - t` above 1.0¹, and both
calls take it². So the lines pulse between the two colours of their pair every 60 frames: the
ring colours at `0x01EFE370` and `0x01EFE374`, or the fixed bytes `ff 20 00 80` and `ff c0 40 80` at `0x00D11640`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C351A`-`0x003C357A` |
| ² | `0x003C365B`, `0x003C3741` |

</details>

A drawn entry is one line of two vertices. Its ends (float `+0x00`, 0, float `+0x08`, 1.0) and (float `+0x10`, 0,
float `+0x18`, 1.0) each go through the matrix m¹ and then through `0x00202CF0(p, p, w)` with w the point's
own fourth float². Each `0x30`-byte vertex gets the point's first two floats, 0 and 1.0 at
`+0x00` to `+0x0C` and the four colour values as dwords at `+0x10` to `+0x1C`, and the pair is handed over with
`0x00181350(vertices, 2)`³. With n of 0 or less nothing is drawn⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00202B70` |
| ² | `0x003C7D46`-`0x003C7DDB` |
| ³ | `0x003C7DE0`-`0x003C7E25` |
| ⁴ | `0x003C7CC0`-`0x003C7CC2` |

</details>

The minimap's other small state:

- `0x003C5060`, from the tick¹, keeps a trail of party positions while `0x0035D600()` answers 1 (bit `0x20` of
  `0x022C83E8`, which `0x0035D610(v)` sets to v): when the party is more than 3.0 from the last point `0x02B45850`/`0x02B45858`
  in x and z, it writes the position to `0x02B45860 + 16 x [0x02B45960]`, makes it the last point, counts `0x02B45962` up
  to 16 and moves the index on modulo 16.
- `0x003C5030` clears that block (`0x120` bytes from `0x02B45850`) and the live marker list (`0x1430` bytes from
  `0x02B46280`). The script verb `clearnavimapfootmark` (`0x415`) runs it, through the forwarders `0x00343330`,
  `0x003EB980` and `0x0035D5F0`, each a single `jmp`.
- `0x003C5400(i, v)` and `0x003C53E0(i)` set and clear the dword `0x02B45970 + 4i`; `0x003FFF70` sets slot 1 to the
  controlled character's record `+8`² when that is non-zero, and clears it otherwise.
- `0x003C5720(box, item, angle, &x, &y)`, from the widget's draw³, returns the item's position,
  turned by `angle` about the centre of the box `+0x0C`-`+0x12` when the angle is not 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C609B` |
| ² | `0x00272E10` |
| ³ | `0x003C5CE7`, `0x003C5D21` |

</details>

The tick also uncovers the map around the party: `0x003C6000` calls `0x003C5500`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C6096` |

</details>

1. It works only while `0x0035D630()` answers 1, bit `0x80` of `0x022C83E8` clear (`0x0035D640(v)` sets the bit for v = 0 and
   clears it otherwise, through the thunk `0x002E23D0`).
2. It works only when the party position `0x02B45810`/`0x02B45818` or the angle `0x02AEDF94` has changed since its last run.
3. It turns a 6 by 6 grid of points, -24 to 16 in steps of 8 around the party, by the angle.
4. For each point inside the map (width `0x02B45A58`, height `0x02B45A5A`) it sets the bit of the point's 16-unit cell in
   the explored mask `0x02B45A50` (row stride `0x02B45A60` bytes), the mask the map pictures are drawn through
   ([Menu map files](../Game-Files-And-Data-Tables/menu-map-files.md)).

`0x003C5410(area)` loads the explored mask. It takes the picture's width and height from `0x02B457F8` and `0x02B457FC`, or
`0x100` for each when there is no picture at `0x02B457F0`, and stores¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C541A`-`0x003C54ED` |

</details>

| Global | Value |
|---|---|
| word `0x02B45A58` | the width |
| word `0x02B45A5A` | the height |
| word `0x02B45A5C` | the width / 64 |
| word `0x02B45A5E` | the height / 64 |
| word `0x02B45A60` | the width / 64, shifted right by 3 |
| qword `0x02B45A50` | the address of the mask, `0x02B45978` |
| floats `0x02B45A64`, `0x02B45A68` | -128.0 |
| float `0x02B45A6C` | -100.0, from `0x00915778` |

It zeroes `0x02B45A60 * height / 64` bytes of the mask and loads the area's 32 bytes with `0x002551B0(mask, area)`; when
that answers 0 it fills `0x80` bytes from the mask's start with `0xFF`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C5482`-`0x003C54C2` |

</details>

The picture comes from the zone's map pack: `0x003C63A0` registers it and `0x00379870` places it, chosen by
`setnavimapindex`¹ ([MPK map pack](../World-Areas-And-Travel/mpk-map-pack.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00377400` |

</details>

### Who shows and hides the minimap

`0x003C5E00` has three callers and `0x003C58B0` six; the creator `0x003C80C0` is reached only from `0x003C5E00` and the
world tick `0x003C6000`, and `0x003C8070`, which also closes it, only from that tick¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C606B` |

</details>

`0x003C80C0` opens only when `0x0053DD10(0x003148F0())` answers non-zero and `0x00264790()` is 0 or less¹. It then creates the widget when there is none, `0x00244F50(0xC8, 0x003C5910, 0)` stored at
`0x02B476B0`, clears bit `0x8000` of its `+0x40`, sets it again when `0x002544B0()` answers 1 or the dword `0x02B476E0` is
not 0, zeroing that dword, and ends in `0x00246AC0(widget)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C80CD`-`0x003C80E4` |
| ² | `0x003C80E6`-`0x003C8146` |

</details>

Otherwise it clears bits `0x2` and `0x4` of `0x02B45A00`, stores 1 at `0x02B476E4` and, when the widget exists, closes it
as `0x003C8070` does: bit `0x10000` of `+0x40` set, the dword zeroed, `0x00244F00(widget)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C814B`-`0x003C819B` |

</details>

`0x003C8070` does nothing with no widget at `0x02B476B0`. Otherwise it clears bit `0x10000` of the widget's `+0x40`, sets
it again when `0x002544B0()` answers 1 or the dword `0x02B476E4` is not 0, zeroing that dword, and ends in
`0x00244F00(widget)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C8082`-`0x003C80B5` |

</details>

| Step | Shows it (`0x003C5E00`) | Hides it (`0x003C58B0`) |
|---|---|---|
| verb `shownavimap`, body `0x00352390` | `0x0035239F` | - |
| verb `shownavimapfast`, body `0x00352AD0` | `0x00352AE2` | - |
| verb `hidenavimap`, body `0x003527D0` | - | `0x003527DF` |
| verb `hidenavimapfast`, body `0x00352E20` | - | `0x00352E32` |
| HUD switch `0x00251F40(on)`: shows for `on` above 0, hides otherwise | `0x00251F6E` | `0x00251FF7` |
| HUD-off step `0x00254AC0`, called by the field change `0x00314440` (`0x003144F6`); it returns at once while the dword `0x02092744` is not 0, and otherwise runs the same body as the mode-1 arm of `0x00255330` (`0x00254AC4`-`0x00254B2B`) | - | `0x00254AEB` |
| `0x00255330(mode)`, reached from `0x00254440` (`0x0025446E`): mode 1 hides, any other mode applies the HUD switch (`0x002553A2`); mode 1 also clears bits `0xC` of the HUD draw word `0x01E0C2AC` and ends by a jump to `0x0017E7D0`, also when bits `0x40` and `0x80` of `0x01E0C320` skip the hide calls, and the other arm sets bits `0xC` of `0x01E0C2AC` after the switch (`0x00255387`-`0x002553A7`) | - | `0x00255357` |
| `0x0035CA70`, called from `0x0035C960` (`0x0035C9CE`) | - | `0x0035CB4B` |

No other script verb's body calls or jumps to either function. Any other verb that changes the minimap does so
through the HUD switch, the two HUD-off steps or `0x0035CA70`: `debug_switchstatusdisplay`¹ flips the HUD
switch through `0x00255020`, and `setnavimapindex`² only passes its argument to `0x00377400`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0050DA20` |
| ² | `0x00356BF0` |

</details>

### Minimap markers

The actors come from a list the minimap tick rebuilds first: `0x003C6000` calls `0x0035D070`¹, which runs
`0x0035E5F0(0x022C8060)`. That builds the lists of actor managers 0 to 2 (`0x0046B560(2)`) and copies them in order, at most
128: handles to `0x022C8500`², actors to `0x022C8700`³, the total at `0x022C8B00`⁴,
and each manager's start at `0x022C8B02 + i` and its whole count, before the cut to 128, at `0x022C8B04 + i`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C6013` |
| ² | `0x0035D500` |
| ³ | `0x0035D4F0` |
| ⁴ | `0x0035D510` |
| ⁵ | `0x0035E654`, `0x0035E657` |

</details>

The two runs overlap: manager 2's start, written last, lands on manager 0's count, so after the build `0x022C8B04` holds
manager 2's start and only managers 1 and 2 keep their counts¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x022C8B05`, `0x022C8B06` |

</details>

Before it builds a list, `0x0046B560` clears bit `0x2` of byte `+0x09` in every record of each manager 0 to 3 whose
slot byte `+0x10` has bit `0x1` set, the slot being `0x00263FF0(m)`: the records from the word `+0x1DE` for the
count in the word `+0x1D6`, each through `0x00358940(manager, index)`, whose answer it uses without a null test¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046B590`-`0x0046B5DA` |

</details>

After that clearing `0x0046B560(mode, handle, count, list)` goes by its mode¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046B5DC`-`0x0046B5F4` |

</details>

- mode 0 sets bit `0x2` of byte `+0x09` in the record `0x003588B0(handle)` answers and in the record of each of
  the `count` dword handles of `list`, a null answer being skipped and a count of 0 or less walking nothing,
  and then calls `0x0046BE80(m)` for managers 0 to 3¹;
- modes 1, 3 and 4 call `0x0046BAC0(m, mode)` for managers 0 to 2²;
- mode 2 calls `0x0046BD60(m)` for managers 0 to 2³;
- any other mode builds nothing⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046B620`-`0x0046B66C` |
| ² | `0x0046B5F6`-`0x0046B605` |
| ³ | `0x0046B610`-`0x0046B61C` |
| ⁴ | `0x0046B5ED`-`0x0046B5F4` |

</details>

`0x0046BD60(m)`, which `0x0046B560` calls for a manager number¹, fills the list of the manager that
`0x00263FF0(m)` returns. For a manager whose byte `+0x10` has bit `0x1` clear it only stores 0 as the dword
count `+0x1F8`². Otherwise it walks the records from the word `+0x1DE` for
the count in the word `+0x1D6`, each through `0x00358940`, whose answer it uses without a null test³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046B612` |
| ² | `0x0046BD6C`-`0x0046BD7A`, `0x0046BE6D` |
| ³ | `0x0046BD85`-`0x0046BDC3` |

</details>

A record is left out when its byte `+0x18` is 1, when `0x00263C20` gives 6, when bit `0x20` of its byte `+0x0E`
is clear, when `0x002E9FE0` or `0x002EA6A0` answers 0, or when `0x00263BE0` gives 1 while `0x002647B0` and `0x002675C0`
both answer 0¹. Each listed record adds one dword to the list the qword `+0x1F0`
points to²: `((w & 0x7FF) << 4 | (m & 0xF)) << 16 | index`, with `w` the record's word
`+0x16` and `index` its 16-bit record index. The number listed goes to the dword `+0x1F8`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046BDC3`-`0x0046BE17` |
| ² | `0x0046BDA1`, `0x0046BE36` |
| ³ | `0x0046BE19`-`0x0046BE5E` |

</details>

`0x003C5130` rebuilds the minimap's marker list: one 32-byte entry per actor at `0x02B45A80` (count `0x02B45A70`), then the
navigation icons¹, then `0x004000E0` merges them into the live list at `0x02B46280`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00400550` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | every live node gets `+0x20` bit `0x2` (stale); |   |
| 2 | `0x00400AC0(entry, list, i)` handles entry `i`. Unless the entry's bit `0x40000` is set, the actor `0x003588B0(+4)` must exist, and its state `0x00234D40` of 2 hides a node it already has (`+0x20` bit `0x4`). |   |
| 3 | A node with the same id is moved to position `i` (`0x00400650` unlinks it); a new id takes the next free node of 64 (0x50 bytes each from `+0x10`, ring index `+0x1411`, count `+0x1412`), zeroed, with `+0x22` = `0x80` and the scale `+0x24` = 1.0 only before the list's first fill.<br>• `0x00400650(head, node)` gives the node's qword `+0x28` to the `+0x28` of the node at its `+0x30` and its qword `+0x30` to the `+0x30` of the node at its `+0x28`, each only when that neighbour is not null. It then clears bit `0x1` of the node's word `+0x20` and both links, and answers the head, or the node's old `+0x28` when the node was the head. | `0x00400650`-`0x00400694` |
| 4 | The 32 bytes are copied in and the stale bit cleared. After the pass every node still stale and not hidden loses its live bit `0x1`, and `+0x1410` bit `0x1` records the first fill. |   |

The actor entries come from the count word `0x022C8B00`, the ids at `0x022C8500` and the actors at `0x022C8700`¹. A null actor is passed over, and so is one for which `0x0031FE10`
answers 1: a battle unit whose spawn record has bit `0x40`, or whose status words `+0x3C` and `+0x64` hold bit
`0x1000000`². That answer is 0, before those tests, when bit `0x10` of
the first byte of the unit³ is clear, or its stats record `+0x698` has byte `+5` at 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035D510`, `0x0035D500`, `0x0035D4F0`; `0x003C515F`-`0x003C51AA` |
| ² | `0x003C51AE`-`0x003C51C1`, `0x0031FE10`-`0x0031FE62` |
| ³ | `0x00263E30` |
| ⁴ | `0x0031FE23`-`0x0031FE3A` |

</details>

An entry starts as the 16 bytes at `0x02064AB0` with bit `0x10000` set; `+0x04` is the id, `+0x08` and `+0x0C` the
actor's x and z plus the offsets of `0x00263AA0` and `0x00263AB0`, and `+0x10` its facing¹². The kind byte `+0x00` follows the value of `0x00263AC0`, the actor's `+0x0F` with 1 for the
party focus:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00265200` |
| ² | `0x003C51C7`-`0x003C5231` |

</details>

- with bit `0x40` set: bit `0x40000` is set, the byte `+1` takes the value without bit `0x40`, and the kind is 6 for
  1, 7 for 2 and 5 for any other value¹;
- otherwise the actor is left out when the build's argument is 1²; bit `0x40000` is cleared;
- 1, the party focus, is left out;
- 2 is left out during a chocobo ride³, and is kind 1 unless the actor's class nibble⁴ is 8,
  which follows the class rule⁵;
- 3 follows the class rule. Bit `0x80000` is cleared, class 3 is kind 3, classes 4 to 6 and any class outside 1-8 are
  kind 2. Classes 1, 2, 7 and 8 are left out when `0x00320C60(actor, flags)` answers 1 with bit `0x1000000` in `flags`,
  and are otherwise kind 1 for class 8 and kind 4 for the others; 7 and 8 also set bit `0x80000`
  (`0x003C529B`-`0x003C5327`, the jump table `0x003C53B4`);
- any other value keeps the template's kind and sets bit `0x20000`; every other listed entry has that bit clear
 ⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C523D`-`0x003C526F` |
| ² | `0x003C5274` |
| ³ | `0x0037C860` |
| ⁴ | `0x00263C20` |
| ⁵ | `0x003C52CE`-`0x003C52E9` |
| ⁶ | `0x003C5292`, `0x003C532A`-`0x003C5333` |

</details>

Each listed actor adds 1 to `0x02B45A70`¹. The build then passes its argument on to `0x00400550`²
and ends with `0x004000E0(0x02B46280, 0x02B45A70)` and `0x003FFFF0(0x02B46280)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C5339` |
| ² | `0x003C5374` |
| ³ | `0x003C5387`, `0x003C5393` |

</details>

`0x00320C60` stores in `flags` the dwords `+0x64` and `+0x3C` of the stats record of the actor's unit joined by OR and
answers 1; with no actor, unit or stats record it answers 0 and stores nothing¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00320C69`-`0x00320C97` |

</details>

The draw `0x003C6B70` scales each marker's colour by `+0x22` (`0x80` is full) and its size by `+0x24`. It finds the
sprite with `0x00400420(out, entry)`: kinds 5 to 7 use the entry's byte `+1`; other kinds look up the byte table
`0x00D120E0` by kind, plus 6 when bit `0x80000` is set, in the shared atlas `0x0035D460`.

The routines below these draws, the trail, ring and marker quads, the picture binds and colour records written
into the VIF packets, the explored-mask set-up and the page helpers, are listed with their callers in
[map-screens-subroutines.tsv](map-screens-subroutines.tsv).

### The World Map host

The World Map host `[0x02CA8F38]`¹ keeps its state in the word `+0x170`. `0x00550510(v)` stores `v` in bit `0x8`². `0x00550610()` re-attaches the host to the root `[0x0208EA20]` and its screen `+0x160` to
`[0x0208EA28]`³ when bits `0x1` and `0x4` are both set, clearing bit `0x2`; otherwise it sets bit `0x2`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00550400` |
| ² | `0x0028E72A`, `0x0028E7EE` |
| ³ | `0x00246AD0` |
| ⁴ | `0x0028E770`, `0x0028E81A` |

</details>

`0x00550400(a, b)` does nothing while the host pointer `0x02CA8F38` is set. Otherwise it calls `0x002901D0(0)` and
`0x0035C080`, and creates the host as a `0x188`-byte task with the procedure `0x00552250`¹, its creation block
holding 0, a and the word b, and keeps it at `0x02CA8F38`². `0x00550470` answers 0 with no host.
Otherwise it calls `0x002470C0` on the screen at host `+0x160`, when there is one, and on the host, sends the host's
procedure (its qword `+0x00`, when set) message 15, sets bit `0x80` of the host's word `+0x170` and answers the host³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244F50` |
| ² | `0x0055041D`-`0x00550455` |
| ³ | `0x00550485`-`0x005504F3` |

</details>

The host's frame `+0x168` has the procedure `0x00555330`, which handles three messages. On message 1 it lays the frame
out with `0x002432B0(frame + 0x50, list, 6, frame)`, the list being the qword `+0x18` of the message's qword `+0x08`,
copies the answer's words `+0x04` to `+0x0A` to the frame's rectangle `+0x98` to `+0x9E`, applies the descriptor
`0x00D22F48`¹, calls `0x0029FB50` on the frame's first node and `0x00247930(frame, 0x5D)`. On message `0x18` it
zeroes host `+0x168`. Message 4 answers 0 and does nothing. Any other message goes to `0x005C5230`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00247570` |
| ² | `0x00555339`-`0x005553F1` |

</details>

The host's own procedure `0x00552250` answers 0 to each message it handles; any other goes to `0x005C5230`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0055226C`-`0x00552294` |

</details>

| Message | Arm | What it does |
|---|---|---|
| 1 | `0x00552296` | construction, below |
| 2 | `0x0055251B` | the late close, below |
| 4 | `0x0055276D` | the draw, below |
| 10 | `0x00552651` | the scroll input, below |
| 15 | `0x0055255F` | `0x00244F00` on `+0x168` and on `+0x160`, each when not null; `0x0035C080()` |
| 16 | `0x0055233F` | the load marks, below |
| 18 | `0x0055258D` | the release, below |
| 24 | `0x005525E1` | the record for `0x00285F00`, below |
| 35 | `0x005527FA` | writes the word `+0x172` as a dword through the message's qword `+0x08` |
| 39 | `0x00552625` | stores the two values message 24 uses, below |
| 40 | `0x0055280B` | sets bit `0x40` of `+0x170` and sends itself message `0x29` through its qword `+0x00` |
| 41 | `0x005523BF` | the opening, below |

Message 2 acts only with bit `0x80` of the word `+0x170` set and both `+0x160` and `+0x168` null: it calls
`0x00244F00(self)` and clears the bit¹. Message 39 gives bit `0x10` of `+0x170` the bit `0x1` of
the message's word `+0x08` and the word `+0x176` the message's word `+0x10`². Message 24, with
bit `0x8` of `+0x170` clear, calls `0x00285F00` on the three words (that bit `0x10` as 0 or 1, the word `+0x176`, 0)³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0055251B`-`0x00552551` |
| ² | `0x00552625`-`0x00552643` |
| ³ | `0x005525E1`-`0x00552619` |

</details>

Message 1 stores `0x00552230` at `+0x08`, the message's words `+0x08` and `+0x10` at `+0x172` and `+0x174`, and the
rectangle: 0 at `+0x98`, the dwords `0x01E0C1D8` and `0x01E0C1DC` as the words `+0x9C` and `+0x9E`. It calls
`0x00247930(self, 0x64)` and `0x003678F0()`, creates the `0xA020`-byte child with procedure `0x005528C0`¹ at
`+0x160` from a creation block holding 0, the low 32 bits of self + `0xC0` and self's low 32 bits as a signed dword², stores itself in the child's qword `+0x110`, and calls `0x00247570(self, 0x00D22F70)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244F50` |
| ² | `0x005522EE`-`0x005522F4` |
| ³ | `0x00552296`-`0x00552333` |

</details>

Message 16 sets bit `0x4` of `+0x170` when bit `0x100` of the message's dword `+0x08` is set; otherwise it sets bit
`0x1` and calls `0x00563110(self + 0xC0)`. Once bits `0x1`, `0x2` and `0x4` are all set it either calls
`0x003BC9F0(word +0x17A, 0x002747B0(0, 0x28, 0x101, self))`, when the word `+0x172` is 6, or sends itself message `0x29`
as message 40 does but without setting bit `0x40`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0055233F`-`0x005523B3`, `0x00552813`-`0x00552834` |

</details>

Message 41 calls `0x003BCAF0(word +0x174)`, `0x00550A00(self)` and `0x00550820(self)` and clears bit `0x2` of `+0x170`. For
the word `+0x172` of 2, 3 or 5 it hands the text `0xC03`, `0xC04` or `0xBFA`¹ to `0x0035C140(text, 0)`. It
creates the `0xC0`-byte child with procedure `0x00555330` at `+0x168` from a creation block holding 0, the low 32 bits
of self + `0xC0` and 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F9860` |
| ² | `0x005523BF`-`0x00552455` |

</details>

It then copies to the first child: bit `0x20` of `+0x170` as bit `0x8` of the child's word `+0x150`, the word `+0x178`
to its `+0x14C`, bit `0x100` of `+0x170` as bit `0x40` of `+0x150`, and the word `+0x180` to its `+0x14A`. It links
itself under `[0x0208EA20]` and both children under `[0x0208EA28]`¹, and calls `0x002470D0(first child)` and
`0x00249C60(0x4C)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00246AD0` |
| ² | `0x0055245C`-`0x0055250F` |

</details>

Message 10 moves the first child's scroll words `+0x100` (x) and `+0x102` (y). The step is the signed bytes `0x02F97370`
and `0x02F97371`, each shifted right 4, plus one unit from the pad word `0x02F97368`: bit `0x80` x - 1, bit `0x20` x + 1,
bit `0x10` y - 1, bit `0x40` y + 1¹. The scroll is then held: x to the range 0 to
`[0x01F2CAA4] - [0x01E0C1D8]`, y to the range `-0x002C9430(0)` to `[0x01F2CAA8] - [0x01E0C1DC] + 0x002C9430(1)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00552674`-`0x005526C7` |
| ² | `0x00552651`-`0x0055267B`, `0x005526CE`-`0x00552745` |

</details>

Last, when the word `0x02F9736A` has a bit of the word `0x01E0C2A4`, it calls `0x00550470()`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0055274D`-`0x00552761` |

</details>

Message 4 calls `0x005632B0()` and draws with `0x00562F30(self + 0xC0, x, y, item)`, the item being its qword `+0x38`.
With the first child present x and y are the child's scroll words and the item's word `+0x58` takes the child's word
`+0x14E`; without it x and y are the words `+0x17C` and `+0x17E` and the item's word `+0x58` is 0. Either way x and y
are stored back at `+0x17C` and `+0x17E`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0055276D`-`0x005527E8` |

</details>

Message 18 closes the second child¹, zeroes the first child's qword `+0x108` and closes it, and calls
`0x00563080(self + 0xC0)`, `0x003BBFB0()` and `0x00247780(1)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00245020` |
| ² | `0x0055258D`-`0x005525D5` |

</details>

### World Map places

The view `0x005528C0` keeps its places in a list linked through `+0x140`; each place has its screen position at
`+0x3C`/`+0x3E` and its flags at `+0x130` and `+0x54`.

- `0x00554BD0` sorts the places into a tree through `+0x150`-`+0x160` by a key at `+0x168` (0 or 1.0, from the byte
  `+0x3B` and the word `+0x3E`), paints each in order with `0x00550BD0`, then re-sorts them by `+0x130` bit `0x2`.
- `0x00550BD0(place, ctx)` sets the place's marker pieces from its flags: a place with `+0x130` bit `0x4` or `+0x54` bit `0x10000`
  pulses `64 x sin(frame x pi / 30) + 128`¹, bit `0x8` dims it to `0x40`, and `+0x54` bits `0x1`, `0x4`, `0x10`, `0x20` and `0x20000`
  pick the frames shown; it places them with `0x00562190` (`0x00562850`, through the map view `+0x80`).
- `0x00554A60(list)` eases each place's two scales `+0x138` and `+0x13A` by `0x400` a frame. A place with `+0x130` bit
  `0x1` eases toward `0x4000`, or, with bit `0x2` as well, toward `0x2666`/`0x3666` (`0x3CCC`/`0x2CCC` when the
  language test `0x00254A10` is true). A place without bit `0x1` shrinks, `+0x138` to 0 and `+0x13A` to `0x3666`
  (`0x2CCC` when the language test is true). A place with `+0x54` bit `0x10000` is held at `0x4000`.
- `0x00554EA0` draws the place names in the same order², re-measuring a name³ when its scale
  changes and anchoring it by `0x002718C0`. `0x002D8650(record, x, y)` only converts its integer x and y to floats and
  jumps to the drawer `0x002D8690`⁴.
- `0x00551130(x, y, list, find, id)` returns the place whose `+0x39` is `id` when `find` is non-zero. With `find` 0 or
  no such place it returns the first with `+0x54` bit `0x1`, or else the list's first place, and 0 for an empty list.
  It gives that place's position less half the screen⁵, passed through `0x005552A0`.
- `0x005552A0(x, y)` limits the two dwords in place, x to the range 0 to `[0x01F2CAA4] - [0x01E0C1D8]` (the screen width)
  and y to the range `-0x002C9430(0)` to `0x002C9430(1) + [0x01F2CAA8] - [0x01E0C1DC]` (the screen height)
 ⁶. The lower limit of x is applied before the upper one, so for a map narrower than the screen
  x ends at the upper limit.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0208F570` |
| ² | `0x002D8650` |
| ³ | `0x0029CD00` |
| ⁴ | `0x002D8650`-`0x002D865F` |
| ⁵ | `0x01E0C1D8`, `0x01E0C1DC` |
| ⁶ | `0x005552AA`-`0x00555319` |

</details>

### World Map routes and panes

- `0x005551F0` draws the routes: `0x005520F0` sets the line state¹ and `0x00562A30` draws each route of the list
  linked through `+0x1A8` as a ribbon of `w_line01` (`0x00563360` sets the blend state). `0x005621A0` draws a moving dashed
  stretch along a curve², its colour pulsing by `sin`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00562E30` |
| ² | `0x00270420`, `0x00270260` |

</details>

  `0x00562A30(points, colour, n)` draws one route of n points, 8 bytes each (x and y floats). It calls
  `0x00563360(points)`, opens a local render state¹, keeps `0x10` bytes of its
  cursor for a header, and sets the draw up: `0x00181560()`, `0x00181910(0x3001)`, `0x001816B0(0x44)`, `0x00181870(4)`,
  `0x00181890(1, 1, 0, 0, 0, 0)` and `0x001819A0(W, H, "w_line01", 0, 0)` with W and H the picture size `0x01F2CAF8` and
  `0x01F2CAFC`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271450`, `0x002714A0`, `0x002714E0` |
| ² | `0x00562A62`-`0x00562AF2` |

</details>

  The texture column starts at `u = W * [0x02CA96C0]`, and the two texture rows are `v0 = H * [0x02CA96C4]` and
  `v1 = v0 + H * [0x02CA96CC]`, all cut to whole numbers¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00562AF7`-`0x00562B7B` |

</details>

  For each point i¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00562B80`-`0x00562D68` |

</details>

  - a `0x20`-byte row goes to the packet: the 16 bytes of the colour argument, then (x, y, 0, 1.0);
  - the point is taken through the matrix `0x02CA9680`¹; call it P, with A the point before it (P itself for
    the first point) and B the next point through the same matrix (the last point again for the last one);
  - `d = 0x00203080(B, A)` is brought to the length `[0x02CA96D0]` by `0x00202FE0`;
  - two vertices go to `0x00181350(vertices, 2)`: `(P.x + d.y, P.y - d.x)` with the texture point (u, v1) and
    `(P.x - d.y, P.y + d.x)` with (u, v0), each with P's third and fourth floats and the four colour floats cut to
    ints;
  - u goes up by 1, whatever the distance between the points.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00202B70` |

</details>

  After the points the header becomes the row count ORed with `0x3000000000008000` and the qword `0x412`; `0x00271100`,
  the four dwords `0x10000000`, `0x13000000`, `0x17000000`, `0x10000000`, `0x00271080` and `0x00270FF0` close the state,
  and `0x00181330()` ends the draw¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00562D8F`-`0x00562E08` |

</details>
- `0x00553DD0` builds the four corner arrows at `+0x9F58` (0x30 bytes each) from the atlas `+0x108` `+0x48`, and
  `0x00553BB0` draws them at the screen edges below the menu bars (`0x002C9430(0x80)`) through `0x00561F90`, which blends
  each arrow's two colours by its level `+0x24`; `0x00561F60` steps the level by `+0x26` toward 256 or 0.
  - `0x00562080` resets one arrow: it zeroes the dword `+0x28`, sets the word `+0x26` to `0x10` and the colours `+0x1C`
    and `+0x20` to `0x808080` and `0x80808080`¹.
- `0x00562120`, `0x005620A0` and `0x00550FB0` move the view: they lerp the centre `+0x10` toward a target (`0x00275490`, which
  sets x, y and z of its output to `a + (b - a) * t` in single precision and the fourth float to 1.0,
  `0x00275490`-`0x002754D9`), and `0x00550FB0` precomputes 16 points of a three-point path (`0x00275490`, or the curve
  `0x00270260` when the path bends).
- `0x00270260(out, points, n, t)` gives the point at parameter t of a curve through n 16-byte points. With n of 2 or
  less it is the straight blend of the first two points, `a + (b - a) * t`, with 1.0 as the fourth float
 ². Otherwise i is the whole part of t and f the rest³.
  - With i at or above `n - 1` the answer is a copy of the last point⁴. Otherwise four rows R
    and a 4 x 4 basis B are picked for the segment, and the answer is `0.5 * (R * (B * v))` with
    `v = (f * f * f, f * f, f, 1)`⁵.
- The rows and basis are, by segment: for i below 1, a zero row and points 0, 1 and 2 with the basis at `0x009157B0`;
  for i at or above `n - 2`, the last three points and a zero row with the basis at `0x00915830`, from `0x002762A0`
 ⁶; in between, the points i - 1, i, i + 1 and i + 2 with the basis at `0x009157F0`, from
  `0x00276220`⁷.
- The two matrix steps are `0x00202B70`, and `0x00202D80` takes the four floats 0.5 at `0x00915870`.
- `0x00562920` hides the nine pieces of the map view `+0x80`, and `0x00563080` frees the view's resources⁸.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00562080`-`0x00562097` |
| ² | `0x00270285`-`0x002702D2` |
| ³ | `0x002702DC`-`0x002702ED` |
| ⁴ | `0x002702F6`-`0x00270300` |
| ⁵ | `0x0027030A`-`0x002703CD` |
| ⁶ | `0x002762B2`-`0x0027630E` |
| ⁷ | `0x00276238`-`0x0027628E` |
| ⁸ | `0x003697F0`, `0x0024A680` |

</details>

The location list pane `0x005542D0` uses row painters installed at `+0x120` of its list:

- `0x005516A0` (installed by `0x00551D80` with row type 3) picks by the type at `+0x10` between `0x00551610` (type 0), its
  own code (type 1) and `0x00552050` (type 3); each sets the row's icon frame, label and arrow, and hides the row when
  its alpha is 0. `0x005511F0` hides an empty row's three nodes.
- `0x005511F0(row, list)` picks three nodes from the table at `+0x10` of its second argument, by the row's signed bytes
  `+0x17` and `+0x16` and its signed word `+0x18`, clears bit `0x1` of each node's dword `+0x08` and answers 1
 ¹.
- `0x00551D80(row, source)` sets bit `0x1` of the row's word `+0x1A`, copies `0x18` bytes of the source to `+0x28` and
  stores the row type 3 at the word `+0x10`. On the node at qword `+0x18` of the row's object it clears bit `0x10000`
  of the dword `+0xE0`, stores `0x005516A0` at `+0x120` and calls `0x002D48C0(node, 1)` and `0x002D47C0(node, 0, 0, 1, 1)`
 ².
- `0x00551C20` copies the chosen row out, and `0x00551CD0(rect, mode)` gives the pane's rectangle for mode 0 or 1.
- `0x0057E030` appends a node to a list³; `0x0057E070` and `0x0057E2F0` clear 0x28- and 0x38-byte records.
- `0x0057E190` moves a cursor between nodes by the direction bits `0x80`, `0x20`, `0x10` and `0x40`; `0x0057E090` gives the
  scroll that keeps the cursor 8 units inside a box, an eighth of the distance per frame; `0x0057E210` draws the cursor
 ⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005511F0`-`0x00551221` |
| ² | `0x00551D86`-`0x00551DE7` |
| ³ | `0x00550954` |
| ⁴ | `0x00368360` |

</details>

### Lifetimes

| Object | Created | Released |
|---|---|---|
| overlay container `0x0209E5C0` | `0x002B6350` from the arbiter | `0x002B6260` sets bit `0x8`; the container releases itself once both pages are gone (`0x002B7590`, continuation `0x002B7540`) |
| overlay page while the HUD is off | the HUD switch `0x00251F40` hides the current page (`0x002B6140`: bit `0x2` off through `0x00247870`, then `0x002B6260`) | `0x002B61B0` sets bit `0x2` again |
| location container `0x0209E5F0` | `0x002B9D30` | `0x002B9B30`; continuation `0x002BA6B0` |
| field-time container `0x02B47760` | `0x003CB440` | `0x003CB410`, from `0x00253A30`, `0x00282122`, `0x0028E7A3` and `0x002BA080` |
| World Map host `0x02CA8F38` | `0x00550400` | continuation `0x00552230`, which returns to the menu (`0x002814E0(0x418)`) |
| map-data widget `0x02B457E0` | the first of its three creators | the field-time container (`0x003CB91C`), the World Map host (`0x005525CB`) or the location container (`0x002BADCD`) |
| minimap `0x02B476B0` | `0x003C80C0` | `0x003C58B0`, `0x003C8070` |

## Layouts

<details>
<summary>Show the memory layouts</summary>

The container's own fields, the same for the three containers `0x0209E5C0`, `0x0209E5F0` and `0x02B47760`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00180` | `u8` | legendClosing | bit `0x1` of the dword `+0xC0` of the 0xD0-byte child at `+0xC0` (`0x002B6CE0` for the overlay, the legend pane `0x002BC310` for the location map): the child sets it on message 15 (`0x002B6D02`, `0x002BC332`); the container asks a live child to close (`0x00244F00`) only while it is clear (`0x002B7899`, `0x002B7938`, `0x002BAC3D`, `0x002BACDC`), and while it is set it keeps a pending open request (`+0x179D2` bits `0x30` = 1) for a live child instead of clearing it (`0x002B7970`, `0x002BAD14`); the field-time container builds no child, so its test `0x003CB8D2` is not reached |
| `+0x00190` | `void*` | backImage | `LocaBack_c.tm2` (kind 7 `0xBA`), `+0x00` of the resources record `+0x190`-`+0x1AF` that `0x00404060` loads (`0x004040CC`); the overlay and the location map copy the field-time container's record (`0x002B6570`, `0x002BA040`); given to the location map's background widget (`0x002B9C46`) and freed by `0x004041D0` (`0x004041D9`) |
| `+0x001A0` | `void*` | lineImage | `w_line01.tm2` (`0xB0`), the texture of a page's line quad (`0x004040FA`); read through the page's `+0x130` by `0x002B7B80` (`0x002B8A8C`), `0x002BAF80` (`0x002BBE93`) and `0x00403640` (`0x004036B0`); freed by `0x004041D0` (`0x004041F9`) |
| `+0x179D0` | `u16` | mapRecord | the map record shown: creation word `+8` (`0x002B75F0`, `0x002BA76D`, `0x003CB6A8`; 0 for the field-time container); after a load, `0x003BC160`'s answer in mode 6 or the field's own record `0x003BFDF0` (`0x002B7750`, `0x002BA8F1`, `0x003CB7F8`), which the overlay and the location map take only while bit `0x100` of `+0x179D2` is set, keeping the record otherwise (`0x002B7742`, `0x002BA8E3`); handed to the next page's builder (`0x002B77EC`, `0x002BAB8F`); a followed map link stores its target (`0x002BB964`) |
| `+0x179D4` | `u32` | requestedMap | the id mode 6 hands to the map-data request `0x003BC9F0` (`0x002B76A8`, `0x002BA816`, `0x003CB74B`); set only on the location container, by `0x002B9FE0` (`0x002B9FEC`) from `0x0028E630`, which does nothing while the pointer `0x0209E5F0` is null (`0x002B9FEA`) |
| `+0x179D8` | `u8` | openMode | creation byte `+0x10` (`0x002B760C`, `0x002BA77B`, `0x003CB6B6`): 5 from `0x002B6220`, `0x0028E660`, `0x0028E690` and the field-time container, 6 from `0x0028E630`; compared with 6 at 12 sites in the three procedures |
| `+0x179D9` | `u8` | linkTransition | the next location-map page's opening animation, an index into the `0x28`-byte descriptors at `0x00916A70` (`0xFF`: entry 8): `0xFF` from message 1, byte `+0x20` of a followed map link (`0x002BB909`); read by `0x002B9D30` (`0x002B9ED4`) |
| `+0x179DA` | `u16` | shownMapRecord | the map record of the page last built; the builders hand the old value to the new page's `+0xBBE2` (`0x002B64FF`, `0x002B9F51`) and store the new one (`0x002B6513`, `0x002B9F63`) |
| `+0x179DC` | `u16` | linkMarker | the marker the next location-map page selects: word `+0x22` of a followed map link (`0x002BB921`), looked up with `0x004026B0` (`0x002BB397`) |
| `+0x179DE` | `u16` | linkMarkerSet | 1 when `+0x179DC` is to be used (`0x002BB928`), tested by `0x002BB389`; the overlay page makes the same tests on its own container (`0x002B7F31`; `0x002B7F3F` reads its `+0x179DC`), where nothing sets them |

A marker, `0x70` bytes, 24 in a page's list at `+0xB140`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x40` | `void*` | mapPointPicture | the registered picture of its map point, the handle `0x003BF520(record +0x1C, record +0x1E)` returns, 0 when it finds none (`0x00402CA8`); read by the marker painters `0x002B8EE0` (`0x002B91CF`, `0x002B925C`, `0x002B956D`, `0x002B96CF`) and `0x002BCB00` (`0x002BCE90`, `0x002BCF0C`, `0x002BD160`, `0x002BD2D2`) and by `0x00403970` (`0x00403A3A`), `0x00403F90` (`0x00403FF7`, `0x00404007`) and `0x00404730` (`0x0040476D`, `0x00404840`) |
| `+0x4E` | `u16` | markerFlags | bit `0x1` the page's selected marker (`0x002B7F57`, `0x002B80D1`, `0x002BB3B3`, `0x002BB52A`, `0x002BBC1C`), which loses bits `0x6`; bits `0x6` set on a kind-1 marker (`0x00402CBE`, `0x002BBC04`); `0x00402BF0` clears bits `0x6` and sets bits `0x1` and `0x8` on every kind-1 marker (`0x00402C06`-`0x00402C0A`), and gives each the scale `+0x38` 1.0 and the word `+0x4C` `0x80` (`0x00402C0F`-`0x00402C16`); read by `0x00403180` (`0x00403200`-`0x00403211`: bit `0x2` picks colour `0x40`, and `0x80` without it) and the labels `0x004044D0` (`0x00404624`, bit `0x8`) |

### The location sprite pane

The pane is the `0xC8`-byte widget kept at `0x0209E5F8` with procedure `0x002BC9C0`.

`LocationSpritePane` (`0xC8` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x002BC9C0` |
| `+0xC0` | `void*` | sprite | the sprite the pane draws: on the draw message 4, when it is not 0, `0x00403F00` sizes and draws it 1.75 times its height in the pane's rectangle `+0x98` (`0x002BC9E7`-`0x002BCA06`). `0x002B9BE0` stores the location container's background image `+0x190` there when it builds the pane (`0x002B9C46`, `0x002B9C4D`), and `0x002BA700` stores 0 after releasing the location container (`0x002BADEA`) |

### The location caption pane

The caption pane is the `0xD0`-byte widget kept at `0x02B62D78` with procedure `0x00403380` (above).

`LocationCaptionPane` (`0xD0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x00403380` |
| `+0xC0` | `void*` | iconAtlas | the atlas of the caption's icon, `0x00402730`'s first argument (`0x00402747`); the draw draws the icon from it with `0x002D8C80` (`0x004033C7`, `0x004034B1`) only while it and `+0xCA` are not 0; 0 at construction (`0x0040352C`) |
| `+0xC8` | `i16` | iconGroup | the icon's group in the atlas, `0x00402730`'s second argument (`0x00402756`): its high byte picks the group and its low byte the entry, which the draw resolves to the icon's frame record (`0x004033ED`-`0x00403402`) |
| `+0xCA` | `i16` | iconFrame | the icon's frame, `0x00402730`'s third argument (`0x0040274E`); the draw draws no icon while it is 0 (`0x004033D7`); -1 at construction (`0x0040353A`); `0x00402730` moves the second label past the frame's width only when it is not negative (`0x0040276B`) |
| `+0xCC` | `u16` | iconX | the x where the icon goes, the first label's x plus its measured width, set by `0x00402490` (`0x00402542`); `0x00402730` places the second label at it plus the icon's width (`0x004027AB`), or at it with no icon (`0x004027B9`); the draw draws the icon there (`0x0040348B`) |
| `+0xCE` | `u16` | iconY | the second label's y, `+0x0E` of its layout item, stored by `0x00402490` (`0x0040255E`); the draw draws the icon at it plus 4 (`0x0040349C`-`0x004034A3`) |

### The minimap widget's fields

The minimap is the `0xC8`-byte widget kept at `0x02B476B0` with procedure `0x003C5910` (The minimap above).

`MinimapWidget` (`0xC8` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x003C5910` |
| `+0xC0` | `void*` | overlayList | the child list widget of the minimap's layout node 2, the node's `+0x18` (a type-1 node), stored on construction (`0x003C59EC`-`0x003C59F8`). Construction clears its flags bit `0x800` (`0x003C59FF`) and bit `0x1` of its nodes 0 and 1 (`0x003C5A06`-`0x003C5A3A`) and turns its activation off with `0x00247870`(child, 0) (`0x003C5A40`-`0x003C5A47`), so the tree does not draw it; on message 4 the minimap draws the child's nodes 0 and 1 itself at the child's position `+0x98`, through `0x003C5720` and `0x0029F5D0` (`0x003C5C94`-`0x003C5D3C`) |

### The World Map host's fields

The World Map host is the `0x188`-byte widget kept at `0x02CA8F38` with procedure `0x00552250`; its `+0xC0`-`+0x15B` is
the mesh object of [World Map mesh](../Game-Files-And-Data-Tables/world-map-mesh-mg.md).

`WorldMapHost` (`0x188` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x00552250` |
| `+0x0C0` | `void*` | subMesh0 | the World Map mesh object starts here (meshdata.mg, World Map mesh): sub-mesh 0, the map tiles, set by the binder `0x00563110` from the file (`0x00563133`-`0x00563141`); the binder resolves its slots' images (`0x00563154`-`0x005631CD`), and the draw (message 4) passes it to `0x005556A0` through `0x00562F30` (`0x005527C3`-`0x005527D2`) |
| `+0x0C8` | `void*` | subMesh1 | sub-mesh 1, the strip mesh, set by the binder (`0x00563138`-`0x00563149`), which resolves its slots (`0x005631D7`-`0x0056324D`); the World Map view `0x005528C0` draws it through `0x00562F40` (`0x00562F70`) |
| `+0x0D0` | `void*` | meshFile | the buffer of meshdata.mg, kind-7 resource `0xA8`, requested by `0x00562F90` when `0x00550540` sets the World Map up (`0x00562FB6`-`0x00562FDA`, `0x005505D0`); the binder reads both sub-meshes from it (`0x0056312F`, `0x00563138`); freed by `0x00563080` on destroy (`0x00563099`-`0x005630A7`, `0x005525C6`) |
| `+0x0D8` | `void*` | menuList | w_menu.mrp, kind-7 resource `0xA6`, requested by `0x00562F90` (`0x0056303B`-`0x00563061`); the `0xC0`-byte frame `0x00555330` builds itself from its list record 6 (`0x00555384`-`0x00555388`); freed by `0x00563080` (`0x005630E0`-`0x005630ED`) |
| `+0x0E0` | `void*` | shadeImage | the image w_shade_p, kind-7 resource `0xAA`, registered by `0x00562F90` (`0x0056301F`-`0x00563024`, entry 0 of `0x00D231C0`); `0x00562F40` passes it to the strip-mesh draw `0x00555400` (`0x00562F74`); released by `0x00563080` (`0x005630B6`-`0x005630C8`) |
| `+0x0E8` | `void*` | main0Image | the image w_main0, resource `0xAB`, registered by `0x00562F90` (`0x00563024`, entry 1); released by `0x00563080` (`0x005630B6`-`0x005630C8`) |
| `+0x0F0` | `void*` | main1Image | the image w_main1, resource `0xAC` (`0x00563024`, entry 2); released by `0x00563080` |
| `+0x0F8` | `void*` | main2Image | the image w_main2, resource `0xAD` (`0x00563024`, entry 3); released by `0x00563080` |
| `+0x100` | `void*` | main3Image | the image w_main3, resource `0xAE` (`0x00563024`, entry 4); released by `0x00563080` |
| `+0x108` | `void*` | iconImage | the image w_icon_p, resource `0xAF` (`0x00563024`, entry 5); released by `0x00563080` |
| `+0x110` | `void*` | line1Image | the image w_line01, resource `0xB0` (`0x00563024`, entry 6); released by `0x00563080` |
| `+0x118` | `void*` | line2Image | the image w_line02, resource `0xB1` (`0x00563024`, entry 7); released by `0x00563080` |
| `+0x120` | `void*` | winImage | entry 8, w_win_c: `0x00562F90` skips it (`0x00562FE0`-`0x00562FE8`), so it keeps the constructor's 0; `0x00563080` clears it |
| `+0x128` | `void*` | mapPicture | entry 9, the map picture: `0x005632C0` loads picture `+0x148` through `0x003C1D70` under the image name map_gra_c, releasing the one before (`0x005632FB`-`0x0056333F`); `0x00562F90` skips it; `0x00563080` releases it (`0x005630B6`-`0x005630C8`) |
| `+0x130` | `void*` | cursorImage | entry 10, the registered image cursol_4_p looked up by `0x0024A5A0` (`0x00562FEF`-`0x00563024`); `0x00563080` clears it without releasing it (`0x005630B1`-`0x005630C8`) |
| `+0x138` | `void*` | lineImage | the image w_line01 the binder looks up by name after binding the sub-meshes (`0x00563258`-`0x00563273`) |
| `+0x140` | `void*` | mapScreen | the World Map screen, which stores itself here through its `+0x108` (`0x00553EF9`-`0x00553F00`); that `+0x108` holds the low 32 bits of this object's address + `0xC0`, formed in a 32-bit register at `0x005522EE` and zero-extended, handed over when the screen is built (`0x005522EE`-`0x00552316`, `0x005529BD`-`0x005529C1`). `0x00562920` reads it nine times (`0x00562920`-`0x00562A21`) and clears bit `0x1` of the dword `+0x08` of each of the nine pieces listed at `+0x60` of the screen |
| `+0x148` | `i32` | mapPictureId | the id of the map picture at `+0x128`: -1 from `0x00562F90` (`0x00563065`); `0x005632C0` loads nothing when asked for the same id and stores a new one (`0x005632DB`-`0x005632F5`); the picture pane `0x00553F40` zero-extends it to 64 bits and compares it with the whole 64-bit id it is asked for (`0x00553FAA`-`0x00553FB0`), so a stored -1 equals a request of `0xFFFFFFFF` and not a 64-bit -1; on a mismatch it passes `0x005632C0` only the request's low 16 bits (`0x00553FF1`) |
| `+0x14C` | `f32` | bind8C | 1.0, stored by the binder `0x00563110` (`0x00563282`); no function reads it |
| `+0x150` | `f32` | bind90 | 1.0, stored by the binder (`0x0056328C`); no function reads it |
| `+0x154` | `u64` | bind94 | 0, stored by the binder as one qword (`0x00563277`); no function reads it. The mesh object ends here |
| `+0x15C` | `u8[4]` | gap15C | read and written by no function; nothing fixes its width |
| `+0x160` | `void*` | screen | the `0xA020`-byte World Map screen with procedure `0x005528C0`, built on construction with the mesh object's address (`0x005522EE`-`0x0055231B`) and given the host at its `+0x110` (`0x0055232C`); it clears this when it goes (`0x00553A23`-`0x00553A2C`). The host passes it its flags and words (`0x0055244B`-`0x005524C0`), opens it (`0x005524D3`, `0x00550643`-`0x00550664`), scrolls its `+0x100`/`+0x102` on input (`0x005526B2`-`0x00552745`), draws the tiles at its scroll (`0x00552786`-`0x005527A8`) and closes or destroys it (`0x00552570`, `0x0055259E`-`0x005525BA`) |
| `+0x168` | `void*` | frame | the `0xC0`-byte frame with procedure `0x00555330`, built from list record 6 of w_menu.mrp when the World Map opens (`0x00552435`-`0x00552455`) and opened under the main root (`0x005524E6`-`0x005524F9`); it clears this when released (`0x0055535B`-`0x00555364`); closed on closing and destroyed on destroy (`0x0055255F`-`0x0055256B`, `0x0055258D`-`0x00552599`) |
| `+0x170` | `u16` | state | bit `0x1`: the mesh's batch has loaded and is bound (`0x00552353`-`0x00552362`). Bit `0x2`: `0x00550610` asked for the host before it was ready (`0x00550675`); cleared when the World Map opens or is re-attached (`0x005523FD`, `0x00550636`). Bit `0x4`: the map data has loaded (message 16 with bit `0x100`, `0x00552349`). The World Map opens when bits `0x1`, `0x2` and `0x4` are set (`0x00552367`-`0x00552380`). Bit `0x8`: `0x00550510`'s value (`0x00550510`-`0x0055052B`); release then skips `0x00285F00` (`0x005525E1`-`0x005525EA`). Bit `0x10`: message 39's first argument (`0x00552625`-`0x00552638`), passed to `0x00285F00` on release (`0x005525F2`). Bit `0x20`: the set-up record's `+0x04` bit `0x1` (`0x0055056C`-`0x00550580`), copied to the screen's `+0x150` bit `0x8` (`0x0055245C`-`0x00552472`). Bit `0x40`: set by message 40, which then asks for the World Map to open (`0x0055280B`). Bit `0x80`: closing asked by `0x00550470` on cancel (`0x005504EC`); the tick closes the host once the screen and the frame are gone (`0x0055251B`-`0x00552551`). Bit `0x100`: the set-up record's `+0x04` bit `0x2` (`0x00550591`-`0x005505A5`), copied to the screen's `+0x150` bit `0x40` (`0x00552495`-`0x005524AB`) |
| `+0x172` | `u16` | openMode | the creation's first argument (`0x005522A6`-`0x005522AC`): 6 asks for the map data `0x003BC9F0` with `+0x17A` before opening (`0x00552386`-`0x005523B3`); 2, 3 and 4 show the captions `0xC03`, `0xC04` and `0xBFA` through `0x0028FCB0` (`0x005523F1`-`0x00552430`); message 35 answers it (`0x005527FE`); `0x00550690`, `0x00550820` and `0x00550A00` read it (`0x005506FD`, `0x00550860`, `0x00550A1D`) |
| `+0x174` | `u16` | mapType | the creation's second argument (`0x005522B3`-`0x005522B7`), passed to `0x003BCAF0` when the World Map opens (`0x005523CC`-`0x005523DC`) |
| `+0x176` | `u16` | releaseArg | message 39's second argument (`0x0055263F`-`0x00552643`), passed to `0x00285F00` with bit `0x10` on release (`0x00552603`-`0x00552619`) |
| `+0x178` | `u16` | setupWord0 | the set-up record's word `+0x00` (`0x00550587`-`0x0055058A`), copied to the screen's `+0x14C` (`0x00552479`-`0x00552487`) |
| `+0x17A` | `u16` | mapDataId | the set-up record's word `+0x08` (`0x00550557`-`0x00550561`), the id mode 6 hands to the map-data request `0x003BC9F0` (`0x005523A9`-`0x005523B3`) |
| `+0x17C` | `i16` | lastScrollX | the screen's scroll x `+0x100` at the last draw (`0x00552792`, `0x005527D7`); the draw uses it when the screen is gone (`0x005527AE`) |
| `+0x17E` | `i16` | lastScrollY | the screen's scroll y `+0x102` at the last draw (`0x00552799`, `0x005527E8`); the draw uses it when the screen is gone (`0x005527B7`) |
| `+0x180` | `u16` | setupWordC | the set-up record's word `+0x0C` (`0x005505AC`-`0x005505B0`), copied to the screen's `+0x14A` (`0x005524B2`-`0x005524C0`) |
| `+0x182` | `u8[6]` | tail182 | read and written by no function; nothing fixes its width |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| | |
|---|---|
| guide table in `menumap_common.bin` (`us`) | 77 entries, story counter thresholds 0 to 6,150; every entry selects `menumap_guide00.bin` |
| "???" sites | 6 places in the code load `0x3EC` |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x0209E5B4` | `i32` | 0 (zero-filled tail) | 1 after a Map Transparency toggle: the next frame on which `0x001EDE70` answers non-zero skips the map press tests once. `0x001EDE70` returns the frame-rate mode flag `0x01F82E38`, which `0x001EDDC0` sets to 1 for a frame limit of 1 ([Startup constants](../Engine-Core/startup-constants.md)) | `0x00253C70`: 1 on each toggle (`0x00253E45`, `0x00253E5D`), 0 when it skips (`0x00253D98`) | `0x00253C70` (`0x00253D82`) |
| `0x022C83B8` | `void*` | 0 (zero-filled tail) | the address of the minimap's map record `0x02B45A00`, which `0x003C5E40` returns | `0x0035C560`, from the interface start-up `0x00253970`: 0 with the `0x23C8` bytes from `0x022C8060` (`0x0035C573`), then the address (`0x0035C598`) | no instruction |
| `0x02B476B8` | `i32` | 0 (zero-filled tail) | the area (`0x003148F0`) whose explored mask the minimap's field set-up loaded into `0x02B45978` (`0x003C5410`); on leaving, the 32 bytes at `0x02B45978` go back into that area's Map record (`0x002551B0`) when `0x003779F0` gives an entry from 1 to `0x180`: the teardown and `0x003C8670` skip entry 0 (`0x003C5E76`, `0x003C8685`), though `0x003C5410` loads that record, and `0x002551B0` gives no record for -1 (`0x002551C5`); the teardown does it only while bit `0x1` of `0x02B45A00` is set (`0x003C5E59`), which the set-up sets (`0x003C5F04`) and the teardown clears (`0x003C5EA0`) | `0x003C5F00`, the field set-up (`0x003C5F77`) | `0x003C5E50`, the teardown (`0x003C5E67`); `0x003C8670`, from the jump staging `0x003145E0` (`0x003C8676`) |

These are all the accesses to `0x0209E5B4`.

No other instruction reaches `0x022C83B8` or `0x02B476B8`. The one address taken nearby, `0x022C8388` by `0x0035BC50`, reaches
`0x022C8388`-`0x022C83A7` only.

### The minimap's box and view

The minimap procedure `0x003C5910` answers 0 to every message it handles (`0x003C5918`-`0x003C5941`, table `0x003C5D98`):

| Message | What it does |
|---|---|
| 1 | construction, below |
| 2 | `0x003FFF70()` and the list rebuild `0x003C5130(0)` |
| 3 | the box and view for this draw, and the pulse of node 1, below |
| 4 | places nodes 0 and 1 of the child at `+0xC0`, below |
| 6 | `0x00400510(0x02B46280)` |
| 18 | zeroes the instance pointer `0x02B476B0` |
| any other | `0x005C5230` |

`0x00400510(object)` empties the list of live map markers: it zeroes the qwords `+0x00` and `+0x08`, the 64 nodes of
`0x50` bytes from `+0x10` and the bytes `+0x1411` to `+0x1413`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0040051F`-`0x0040053E` |

</details>

On message 1 `0x003C5910` takes layout record 0 of `[0x0209AC30] + 0x10`¹, copies the record's words `+0x04`
to `+0x0A` to its rectangle `+0x98` to `+0x9E`, and calls `0x001817D0(record dword +0xC / 100.0)`,
`0x00247930(self, 0xD2)` and `0x00247570(self, 0x00D11648)`². It clears bit `0x800` of its dword
`+0x40` and gives node 1 the bit `0x1` of the dword `0x02092738` in its dword `+0x08`³. The child
is the qword `+0x18` of node 2 and is kept at `+0xC0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002432B0` |
| ² | `0x003C5944`-`0x003C59C7` |
| ³ | `0x003C59CC`-`0x003C59E9` |

</details>

Bit `0x800` of the child's dword `+0x40` and bit `0x1` of the dword `+0x08` of the child's nodes 0 and 1 are cleared,
`0x00247870(child, 0)` runs, and bit `0x1` of the dword `+0x08` of its own node 3 (`[[self + 0x60] + 0x18]`,
`0x003C5A4C`-`0x003C5A54`) is cleared¹. After the box globals below it makes `0x003C32B0` the draw
callback of node 0 (qword `+0x18`), fills the view record `0x02B45820`, and stores `0x002DD7E0(0xFF)` in `0x01EFE370` and
`0x002DD7E0(0xFE)` in `0x01EFE374`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C59EC`-`0x003C5A54` |
| ² | `0x003C5AC3`-`0x003C5B39` |

</details>

On message 3, after the box and the view centre, it calls `0x002E0FA0()`, stores what `0x001814D0()` answers as the view's
scale and 0 as its turn, and pulses node 1: `v = 128 + 32 * sin(f * pi / 30)`, cut to a whole number, with f the frame
counter `0x0208F570`. The colour bytes (v, v, v, `0x80`) go to node 1's four dwords `+0x28` to `+0x34`¹. On message 4 it takes the item from its qword `+0x38` and the position from the child's qword
`+0x98`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C5C02`-`0x003C5C82` |

</details>

For the child's node 0 and then its node 1 it calls `0x003C5720(node, position, 0.0, x, y)` and
`0x0029F5D0(node, item, x, y, 0.0)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C5C94`-`0x003C5D3C` |

</details>

The minimap procedure `0x003C5910` keeps its layout box in globals. On construction (message 1) it copies the box of its
first layout node (`[+0x60]`, `+0x0C`-`+0x12`) and three quarters of its size¹; on each draw
before its content (message 3) it gives the node the smaller box, centred in the full one².
All of these are 0 in the file (the zero-filled tail).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C5A5C`-`0x003C5ABD` |
| ² | `0x003C5B69`-`0x003C5BDD` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02B476C0` | `i32` | 0 | the box's x | `0x003C5910` (`0x003C5A7A`) | `0x003C5910` (`0x003C5B9D`) |
| `0x02B476C4` | `i32` | 0 | the box's y | `0x003C5910` (`0x003C5A6E`) | `0x003C5910` (`0x003C5BC5`) |
| `0x02B476C8` | `i32` | 0 | a second copy of the x; nothing reads it | `0x003C5910` (`0x003C5A80`) | no instruction |
| `0x02B476CC` | `i32` | 0 | a second copy of the y; nothing reads it | `0x003C5910` (`0x003C5A74`) | no instruction |
| `0x02B476D0` | `i32` | 0 | three quarters of the width, `w x 96 / 128` | `0x003C5910` (`0x003C5AA8`) | `0x003C5910` (`0x003C5B89`, `0x003C5BBE`) |
| `0x02B476D4` | `i32` | 0 | three quarters of the height | `0x003C5910` (`0x003C5ABD`) | `0x003C5910` (`0x003C5BB0`, `0x003C5BD1`) |
| `0x02B476D8` | `i32` | 0 | the width | `0x003C5910` (`0x003C5A9C`) | `0x003C5910` (`0x003C5B7C`) |
| `0x02B476DC` | `i32` | 0 | the height | `0x003C5910` (`0x003C5A93`) | `0x003C5910` (`0x003C5B97`) |
| `0x01EFE374` | `u32` | `0x8040C0FF` | the ring colour: `0x002DD7E0(0xFE)` on construction (`0x003C5B34`); `0x003C6140` scales its four bytes with the other ring bytes from `0x01EFE370` | `0x003C5910` (`0x003C5B39`) | `0x003C6140`, byte by byte (`0x003C6174`, `0x003C617B`, `0x003C6182`, `0x003C6189`) |

Before the map view the draw callback `0x003C32B0(node, record)` copies the node's four words `+0x0C` to `+0x12` into a
local rectangle, sets the record's colour `+0x90` to 0 and gives the rectangle to `0x002DBDD0` and then to `0x002DD2F0`;
it sets the colour to `0x80808080` for the map view and leaves it so, and after the view it calls `0x002D8530` on the
record¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C32B6`-`0x003C3331` |

</details>

The icon pass `0x003C3340(context, matrix, list, view, f)` walks the icons from the list's first qword by their link
`+0x28`¹; with an empty list it does nothing². An icon is
marked with bit `0x10000` of its dword `+0x00` when the low byte b of that dword is below 5 and the dword
`0x02B45A3C + 4 * b` is not 0³. An icon that fails either test is left as it is.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C3362`, `0x003C3449`-`0x003C3450` |
| ² | `0x003C3371`-`0x003C3374` |
| ³ | `0x003C33A0`-`0x003C33C0` |

</details>

With the view's dword `+0x00` equal to 0 a marked icon's point (float `+0x08`, 0, float `+0x0C`, w) goes through the
matrix¹, and the mark is taken back when the first result is below 0 or above the view's float `+0x04`, or
the second is below 0 or above the view's float `+0x08`². The point is set to (0, 0, 0, 1.0)
from `0x008C5FD0` once before the walk³ and `0x00202B70` writes its result back into it, so w is
1.0 for the first icon tested and the previous result's fourth float after that.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00202B70` |
| ² | `0x003C33C2`-`0x003C342E` |
| ³ | `0x003C337A`-`0x003C3394` |

</details>

A marked icon that stays marked and has a non-zero dword `+0x04` calls `0x0031FF70(0, that dword, local)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C3436`-`0x003C3444` |

</details>

After the walk the pass sets the context's dword `+0x90` to `0x80808080` and calls
`0x003C6B70(context, matrix, list, p, a, b)`: p 0 and a and b 1.0 when the view's dword `+0x00` is 0; otherwise p the
list's qword `+0x1418`, a the list's float `+0x1420` and b the argument f¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C3456`-`0x003C34BB` |

</details>

`0x003C4070(record, view, a, b)` answers the address of the view matrix `0x02B476F0`. In order, with the mode being the
view's dword `+0x00`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The matrix: the identity with the view's floats `+0x14` and `+0x18` in its translation row, times a second matrix that is the view's scale `+0x20` on its three diagonal floats, through `0x003985B0(-pi / 2)` and `0x00398C50(-turn)`, with half the view's width and height in its translation row.<br>• The last factor is an identity whose translation row holds minus the float `+0x0C` in its x slot and minus the float `+0x10` in its z slot `+0x38`. | `0x003977B0`<br>`0x003C40A2`-`0x003C4184`, `0x003C4178`-`0x003C417E` |
| 2 | With a not null: in mode 0 the map picture `0x004001D0(record, view)` when `0x002DD4B0()` is not 0. In modes 1 and 2 `0x003C6420(matrix, local, record, view, 0x02B457F0, block, a)` and `0x00397910(record, matrix, local)`, after which the matrix is moved by minus the picture's place.<br>• The block is `0x02B45A50`, or, when `0x00264790()` is above 0, a copy of its 32 bytes whose first qword is `0x002551B0(0, that count)` when that is not null. Then, with the map jammed, `0x0016D6A0(record, view)`. | `0x02B45800`, `0x02B45804`<br>`0x00377780`<br>`0x003C4189`-`0x003C42AE` |
| 3 | With the map jammed in a mode other than 1 and 2 the rest is left out down to the last store of step 10: the dword `+0x90` still becomes `0x80808080`, but the qwords `+0x78` and `+0x80` keep their values. | `0x003C42B3`-`0x003C42C3`, `0x003C4670` |
| 4 | The record's qword `+0x80` becomes `0x3001`, and `0x003C4980(record, matrix)` and `0x002DD550` run. | `0x003C42C9`-`0x003C42F3` |
| 5 | In mode 0, with the dword `0x02B45A38` and the word `0x02B45962` both not 0: `0x003C4B20(record, matrix)` with the record's alpha word `+0x58` at 70 / 128 of itself for the call. | `0x003C42F8`-`0x003C432D` |
| 6 | In mode 0 with the map not jammed, the ring: for each of 12 (x, z) offsets a copy of the matrix is moved by that offset, handed to `0x003C4980`, and the lines are drawn with `0x003C34E0(record, copy, 0)` and `0x003C34E0(record, copy, 1)`. The offsets are the 12 points 30 degrees apart on a circle of radius 0.5.<br>• For the loop the alpha word `+0x58` is a quarter of itself and the qword `+0x78` is `0x54`; both are put back, and `0x003C4980(record, matrix)` runs again. | `0x00202C70`<br>`0x003977B0`<br>`0x003C4341`-`0x003C4466` |
| 7 | In a mode other than 1, with the dword `0x02B45A28` not 0, the party marker. Its colour bytes `+0x90` to `+0x93` come from `0x002752E0(out, c1, c2, t)` with c1 = (`0x20`, `0x40`, `0x20`, `0x40`), c2 = (`0x40`, `0x80`, `0x40`, `0x80`) and `t = 0x80 - (int)(-128.0 * sinf(f * pi / 30))`, f the frame counter `0x0208F570`: this is the blink.<br>• The party position (`0x02B45810`, 0, `0x02B45818`, 1.0) goes through the matrix and its first two floats are the translation of an identity turned by the float `0x02AEDF94`; `0x003C2E60` draws the fan. The qword `+0x78` is `0x48` for the draw; `+0x78`, `+0x80` and the dword `+0x90` are put back. | `0x00202B70`<br>`0x00398C50`<br>`0x003C4473`-`0x003C45D4` |
| 8 | In a mode other than 2: b is stored in `0x02B47698` and the icons are drawn, `0x003C3340(record, matrix, 0x02B46280, view, 1.0)`. | `0x003C45DB`-`0x003C4611` |
| 9 | With the dword `+0x0C` of `0x0035D320()` not 0 and `0x00264790()` not above 0: `0x003C29A0(record, view, matrix, b, 1.0)`. In a mode other than 1 and 2: `0x003C37B0(record, matrix)`. | `0x003C4616`-`0x003C4658` |
| 10 | The record's qword `+0x78` becomes `0x44`, its qword `+0x80` `0x1001` and its dword `+0x90` `0x80808080`. | `0x003C465D`-`0x003C4670` |

The minimap's draw callback `0x003C32B0` hands the view record `0x02B45820` to the map view `0x003C4070` in mode 0¹. `0x003C4070` builds the view matrix `0x02B476F0` from it (identity `0x003C40AF`, then the scale and turn) and
passes the record on to `0x004001D0`², `0x003C3340` (`0x003C4611`, outside mode 2) and `0x003C29A0`³:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C3315` |
| ² | `0x003C41AB` |
| ³ | `0x003C4640` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02B45820` | `i32` | 0 | `+0x00`, the view mode, 0 for the minimap | `0x003C5910`, 0 (`0x003C5ACE`) | `0x003C4070` (`0x003C4192`, `0x003C42BC`, `0x003C42F8`, `0x003C4356`, `0x003C4473`, `0x003C4587`, `0x003C45DB`, `0x003C4645`); `0x003C3340` (`0x003C33C2`, `0x003C347A`), from `0x003C4611`; `0x003C29A0` (`0x003C29C5`) |
| `0x02B45824` | `f32` | 0 | `+0x04`, the view's width, the node's width | `0x003C5910` (`0x003C5AE6`) | `0x003C4070` (`0x003C411B`); `0x003C3340` (`0x003C3414`); `0x004001D0` (`0x0040024D`, `0x004002C0`) |
| `0x02B45828` | `f32` | 0 | `+0x08`, the view's height | `0x003C5910` (`0x003C5B08`) | `0x003C4070` (`0x003C413A`); `0x003C3340` (`0x003C3428`); `0x004001D0` (`0x00400252`, `0x004002B6`) |
| `0x02B4582C` | `f32` | 0 | `+0x0C`, the centre's x: the party position `0x02B45810`, copied on each draw | `0x003C5910` (`0x003C5BF2`) | `0x003C4070` (`0x003C415C`); `0x004001D0` (`0x004002FA`) |
| `0x02B45830` | `f32` | 0 | `+0x10`, the centre's z, from `0x02B45818` | `0x003C5910` (`0x003C5BFA`) | `0x003C4070` (`0x003C4166`); `0x004001D0` (`0x0040031C`) |
| `0x02B45834` | `f32[2]` | 0 | `+0x14`, `+0x18`: the offset `0x003C4070` puts in the view matrix's translation row `0x02B47720` | `0x003C5910`, 0 (`0x003C5AFA`) | `0x003C4070` (`0x003C40B4`, `0x003C40C6`) |
| `0x02B4583C` | `f32` | 0 | `+0x1C`, the turn, 0 on each draw | `0x003C5910` (`0x003C5C1D`) | `0x003C4070` (`0x003C4101`); `0x004001D0` (`0x004002E5`) |
| `0x02B45840` | `f32` | 0 | `+0x20`, the scale: the layout record's `+0x0C` over 100 on construction, then `0x001814D0()` on each draw | `0x003C5910` (`0x003C5B1C`, `0x003C5C12`) | `0x003C4070` (`0x003C40D8`); `0x004001D0` (`0x004002D5`, `0x004002DA`) |
| `0x02B47720` | `f32` | 0 | x of the translation row of the view matrix `0x02B476F0`, the record's `+0x14` | `0x003C4070` (`0x003C40BE`) | through the matrix's address, which `0x003C4070` hands to the matrix helpers and draw routines (`0x003C412D`, `0x003C416B`, `0x003C4230`, `0x003C4256`, `0x003C4281`, `0x003C42C9`, `0x003C4314`, `0x003C43E0`, `0x003C4453`, `0x003C4514`, `0x003C4607`, `0x003C4633`, `0x003C464E`) |
| `0x02B47724` | `f32` | 0 | y of that row, the record's `+0x18` | `0x003C4070` (`0x003C40CB`) | the same |
| `0x02B47698` | `void*` | 0 | `0x003C4070`'s fourth argument, stored in modes other than 2 before `0x003C3340` runs (`0x003C45DB`-`0x003C4611`); nothing reads it | `0x003C4070` (`0x003C4600`) | no instruction |
| `0x02B45800` | `f32` | 0 | the world x of the zone's map picture, NPS2 placement `+0x10` ([MPK map pack](../World-Areas-And-Travel/mpk-map-pack.md)), or 0 without one | `0x003C6360` (`0x003C6360`), from `0x00379870` (`0x003798D5`) | `0x003C4070` (`0x003C426C`); the uncovering step `0x003C5500` (`0x003C55CE`) |
| `0x02B45804` | `f32` | 0 | the picture's second coordinate, placement `+0x14` | `0x003C6360` (`0x003C6368`) | `0x003C4070` (`0x003C4279`); `0x003C5500` (`0x003C55D6`) |

### The location map and the overlay

Both containers hand a 6-byte return record to `0x00285F00` when they are gone, which copies it into the menu block
`[0x0209AC30] + 0x3E0` before the return to the menu¹: the overlay's from `0x002B7540`², the
location map's from `0x002BA6B0`³, `0x002BA1F0`⁴ and `0x002BC2C0`⁵. The container
procedure fills it on its message `0x12`, when it is destroyed⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002814E0` |
| ² | `0x002B7563` |
| ³ | `0x002BA6D3` |
| ⁴ | `0x002BA213` |
| ⁵ | `0x002BC2E2` |
| ⁶ | `0x002B79DD`-`0x002B7A53`, `0x002BADF1`-`0x002BAE5C` |

</details>

Each continuation first zeroes its container cell (`0x0209E5C0` for the overlay, `0x0209E5F0` for the location map). It
does the rest only while its second cell¹ is 0 and `0x00402220()` answers 0: it hands its return
record² to `0x00285F00` and jumps to `0x002814E0` with the menu id `0x4EA` for the overlay and
`0x417` for the location map³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0209E5C8`, `0x0209E5F8` |
| ² | `0x0209E5D0`, `0x0209E608` |
| ³ | `0x002B7544`-`0x002B7578`, `0x002BA6B4`-`0x002BA6E8` |

</details>

The location map's pane `0x002BCA70` takes the whole frame on message 1: 0 at the dword `+0x98`, the word `0x01E0C1D8` at
`+0x9C` and the word `0x01E0C1DC` at `+0x9E`¹. On message 4 it draws that rectangle with
`0x002DBDD0(draw record, pane + 0x98)`, the draw record being the pane's qword `+0x38`, with the record's colour dword
`+0x90` set to `0x80000000` for the call and put back after it². Any other message goes to
`0x005C5230`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002BCAD0`-`0x002BCAF2` |
| ² | `0x002BCA91`-`0x002BCAB9` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x0209E5D0` | `u16` | 0 | the overlay's record `+0`: 3 with container bit `0x400` of `+0x179D2`, otherwise 2 with bit `0x40` and 0 without | `0x002B7590` (`0x002B79E4`, `0x002B7A19`, `0x002B7A41`) | `0x00285F00` (`0x00285F00`, 4 bytes), from `0x002B7540` |
| `0x0209E5D2` | `u16` | 0 | `+2`: `0x8000`, bit `0x8000` kept and set with an empty low byte (`0x002B79FB`-`0x002B7A53`) | `0x002B7590` (`0x002B79E4`, `0x002B7A0F`, `0x002B7A53`) | `0x002B7590` (`0x002B79EA`); `0x00285F00` (`0x00285F00`) |
| `0x0209E5D4` | `u16` | 0 | `+4`: the container's `+0x179D0` | `0x002B7590` (`0x002B79F1`, `0x002B7A27`) | `0x00285F00` (`0x00285F0F`) |
| `0x0209E608` | `u16` | 0 | the location map's record `+0`, set the same way | `0x002BA700` (`0x002BADF8`, `0x002BAE28`, `0x002BAE4B`) | `0x00285F00` (`0x00285F00`), from `0x002BA6B0`, `0x002BA1F0` and `0x002BC2C0` |
| `0x0209E60A` | `u16` | 0 | `+2`: bit `0x8000` set, and byte `+1` of the row `0x003BF6C0` fills at `[rbp - 0x28]` for the group `0x003BF8E0` gives for `+0x179D0`: the group's area from `0x00254380` (`0x002BAD8A`-`0x002BAD9D`, `0x003BF6FB`, `0x002BAE52`); for a group of `0x3B` or more `0x003BF6C0` writes nothing (`0x003BF6C9`-`0x003BF6D6`) | `0x002BA700` (`0x002BADF8`, `0x002BAE1E`, `0x002BAE5C`) | `0x002BA700` (`0x002BADFE`); `0x00285F00` (`0x00285F00`) |
| `0x0209E60C` | `u16` | 0 | `+4`, as for the overlay | `0x002BA700` (`0x002BAE05`, `0x002BAE36`) | `0x00285F00` (`0x00285F0F`) |
| `0x0209E600` | `void*` | 0 | the location map's pane `0x002BCA70`, `0xC0` bytes, built under the root `[0x0208EA20]` | `0x002B9BE0` (`0x002B9C0C`), from `0x002BA700` (`0x002BA8BA`); `0x002B9B30`, 0 after closing it (`0x002B9B8E`) | `0x002B9BE0`, which builds it only while it is 0 (`0x002B9BE4`); `0x002B9B30` (`0x002B9B75`) |
| `0x02B457D8` | `i32` | 0 | 1 when `0x003BC160` finds the map's quest step at an index other than 0, 0 when at index 0 (`0x003BC23D`-`0x003BC247`); `0x002BA700` clears it | `0x003BC160` (`0x003BC247`); `0x002BA700`, 0 (`0x002BAD7F`) | `0x002B9D30` (`0x002B9F1B`); the location page `0x002BAF80` (`0x002BB23B`, `0x002BB36E`, `0x002BB609`, `0x002BB99A`, `0x002BBB79`, `0x002BBC5D`); the zone gate `0x003C18A0` (`0x003C191D`, `0x003C1929`) |
| `0x02B47768` | `i32` | 0 | the area whose map resources the preload child `0x003CB4F0` loads: its argument on the opening run (message 14); 0 when `0x003C0CF0` answers 2 and the child destroys itself, and when it is destroyed (message 18) | `0x003CB4F0` (`0x003CB584`; 0 at `0x003CB597`, `0x003CB542`) | `0x003CB4F0`: the requests `0x003C2190` (`0x003CB5BC`, `0x003CB5FB`, `0x003CB618`), `0x003C21C0` (`0x003CB5F0`), and `0x003C2200` when the batch has loaded (message 16, `0x003CB569`) |

`0x005520F0` first sets up a local render state¹ and writes four
register pairs through the state's cursor: (the qword `+0x30` of the object at `+0x78` of its second argument, 6),
(`0x60`, `0x14`), (5, 8) and (`0x3001`, `0x47`). It closes the state with `0x002710C0(state, 1)`, `0x00271050`, `0x00271080`
and `0x00270FF0` and then calls `0x00562E30`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00271450`, `0x002714A0`, `0x00271480`, `0x002714C0` |
| ² | `0x00552115`-`0x00552215` |

</details>

`0x00562E30` brackets its own work the same way: `0x00271450`, `0x002714A0` and `0x002714E0` before the call of `0x00563430`,
and, with the bracket's cursor moved to `0x80` bytes past where it stood for `0x00563430`¹,
`0x00271100`, a packet of four dwords, `0x00271080` and `0x00270FF0` after it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00562EAD`-`0x00562EB4` |
| ² | `0x00562E5A`-`0x00562F0E` |

</details>

The World Map's route draw keeps the route picture's size, which `0x005520F0` reads from the picture header
(`+0x14`, `+0x16`) and hands to `0x00562E30`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00552215` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F2CAF8` | `i32` | 16 | the route picture's width, which the two route draws give the sprite batcher as its width (`0x001819A0`) | `0x00562E30` (`0x00562E9A`) | `0x005621A0` (`0x0056234E`, `0x005623B9`); `0x00562A30` (`0x00562AE5`, `0x00562AF7`) |
| `0x01F2CAFC` | `i32` | 16 | its height | `0x00562E30` (`0x00562EA7`) | `0x005621A0` (`0x00562341`, `0x005623C1`); `0x00562A30` (`0x00562AD8`, `0x00562B02`) |

No other instruction reaches these globals. The one indexed table near `0x01F2CAF8`, `[0x01F2CA10 + 8i]` in `0x0053AB50`¹, takes an index of at most 23², so it ends at `0x01F2CACF`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0053C807` |
| ² | `0x0053C7AB`-`0x0053C7F9` |

</details>

The same line-state call also fills a `0x54`-byte block at `0x02CA9680` for the two route draws: `0x00562E30` passes its
own arguments to `0x00563430`¹, whose fifth argument is the four floats at `+0x8C` of `0x005520F0`'s second
argument².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00562E89` |
| ² | `0x005521F2` |

</details>

- `0x02CA9680`-`0x02CA96BF` is a 4 x 4 matrix. `0x00563430` makes it the identity¹, after making its
  own first argument, the caller's matrix, the identity as well²; it stores 1.0 at
  `0x02CA9680` and `0x02CA9694`³, and stores the translation 2048 less half the screen
 ⁴ less its third and fourth arguments at `0x02CA96B0` and `0x02CA96B4`⁵.
- The draws pass every route point through the matrix (`0x00202B70`; `0x005621A0` at `0x00562501` and `0x00562568`,
  `0x00562A30` at `0x00562BC4` and `0x00562BF5`).
- Float `+0x00` of the rectangle goes to `0x02CA96C8`⁶.
- The ribbon's texture comes from the route picture: the first segment takes the column `0x02CA96C0` x width and each
  further segment the next column⁷, between the rows `0x02CA96C4` x height and that row plus `0x02CA96CC` x
  height⁸.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00203170`, `0x00563445` |
| ² | `0x00563440` |
| ³ | `0x00563474`, `0x0056347E` |
| ⁴ | `0x01E0C1D8`, `0x01E0C1DC` |
| ⁵ | `0x005634C6`, `0x005634BE` |
| ⁶ | `0x005634F7` |
| ⁷ | `0x00562D3B` |
| ⁸ | `0x00562B0A`-`0x00562B7B` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02CA96C0` | `f32` | 0 | the ribbon's first texture column as a fraction of the route picture's width (`0x01F2CAF8`): float `+0x08` of the rectangle | `0x00563430` (`0x005634D8`) | `0x005621A0` (`0x005623FB`); `0x00562A30` (`0x00562B1B`) |
| `0x02CA96C4` | `f32` | 0 | the ribbon's first texture row as a fraction of the picture's height (`0x01F2CAFC`): float `+0x0C` of the rectangle | `0x00563430` (`0x005634E4`) | `0x005621A0` (`0x00562403`); `0x00562A30` (`0x00562B23`) |
| `0x02CA96C8` | `f32` | 0 | float `+0x00` of the rectangle, stored beside the other three; no route draw reads it | `0x00563430` (`0x005634F7`) | no reader |
| `0x02CA96CC` | `f32` | 0 | the ribbon's height in the picture as a fraction of its height: float `+0x04` of the rectangle; the second row is the first plus this times the height | `0x00563430` (`0x005634FF`) | `0x005621A0` (`0x005623F3`); `0x00562A30` (`0x00562B13`) |
| `0x02CA96D0` | `i32` | 0 | a copy of the World Map line scale `0x01F2CAF4` (16 in the file, `WorldMapLineScale` in [screen layouts](screen-layouts.tsv)): each draw scales a segment's direction to this length (`0x00202FE0`) | `0x00563430` (`0x00563507`) | `0x005621A0` (`0x005625C9`); `0x00562A30` (`0x00562C54`) |

Nothing reaches these five globals beyond the listed instructions.

</details>

## Modding notes

- An area's map item is listed in `menumap_area.bin`; owning it reveals the area's points without visiting them.
- A World Map destination disappears once the story counter reaches its word `+8`; `0xFFFF` keeps it forever.
- The overlay cannot open before story counter 16¹.
- The minimap's picture is the zone pack's own image, not a menu file.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00253DDA` |

</details>

## Related

- [Menus](menus.md) - the requests that open the maps.
- [Story flags](../Story-Events-And-Hunts/story-flags.md) - the gates the map elements read.
- [Story progress](../Story-Events-And-Hunts/story-progress.md) - the story counter.
- [MPK map pack](../World-Areas-And-Travel/mpk-map-pack.md) - the zone pictures and placements.
- [Controls](../Controls-And-Input/controls.md) - the input words.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 7 calls with 4 other topics</summary>

**Saving, loading and settings** (explained on [mrp menu resource packages](../Game-Files-And-Data-Tables/mrp-menu-resource-packages.md), [resource arena and relocation](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md), [changing areas](../World-Areas-And-Travel/changing-areas.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00249410`](../Game-Files-And-Data-Tables/mrp-menu-resource-packages.md) (on mrp menu resource packages) | is called by | [`0x00582790`](../Saving-Loading-And-Settings/saving-and-loading-autosave.md) (on saving and loading autosave) |
| [`0x00249580`](../Game-Files-And-Data-Tables/mrp-menu-resource-packages.md) (on mrp menu resource packages) | is called by | [`0x00582790`](../Saving-Loading-And-Settings/saving-and-loading-autosave.md) (on saving and loading autosave) |
| [`0x00254440`](hud.md) (on hud) | is called by | [`0x00280140`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar) |
| [`0x00314440`](../World-Areas-And-Travel/changing-areas.md) (on changing areas) | is called by | [`0x00280140`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar) |
| [`0x003145E0`](../World-Areas-And-Travel/zone-changes-and-mapjump.md) World transition: stage field transition (on zone changes and mapjump) | calls | [`0x0020E500`](../Saving-Loading-And-Settings/saving-and-loading-autosave.md) (on saving and loading autosave) |

**Combat** (explained on [battle units](../Characters-And-Objects/battle-units.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00263E30`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) Actor work: get battle unit raw (on character se tables chse) | is called by | [`0x003206E0`](../Characters-And-Objects/battle-units.md) (on battle units) |

**Status effects and KO** (explained on [status timers](../Status-Effects-And-KO/status-timers.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00263E30`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) Actor work: get battle unit raw (on character se tables chse) | is called by | [`0x00386860`](../Status-Effects-And-KO/statuses.md) Battle formula: build runtime counter periodic hp credit (on statuses) |

</details>
