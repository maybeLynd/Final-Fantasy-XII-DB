[Home](../../README.md) / [Graphics](README.md) / How a character is lit

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| How a character is lit: the light inputs, the shadow casters and the shadow pool | system | Graphics | Character models / Character Rendering | Character lighting: the 128-entry light pool and its five directional kinds, how each character's lights are chosen by scope, class and priority, the ambient contest and the per-character ambient mode and light scale, the six-light block and how the render object applies the map's character-light settings, the Phyre shadow caster defaults, and the two shadow pools a render record holds an entry in. | 0x02B3F528, 0x02B3F508, 0x003AB960, 0x003ABD00, 0x003ABD50, 0x003ACC10, 0x003ACAA0, 0x003AD540, 0x003AE0E0, 0x003AD830, 0x003AE4C0, 0x003ADC40, 0x003AED20, 0x002E8610, 0x02CA8110, 0x004FD4B0, 0x001F9B20, 0x006C0EB0, 0x006C15D0, 0x01F2EDC8, 0x02B40528, 0x003B6890, 0x003B56D0, 0x003B6000, 0x003B6900, 0x003B6B80, 0x003B5980, 0x02B3F570, 0x003AF340, 0x003AFBE0, 0x003AFD00, 0x003E73B0, 0x00426340, 0x002E8950, 0x002E89B0, 0x002E88A0, 0x002E8900 |

## What the player sees

Every character is lit on its own. A light can be meant for one character only (a status tint), for
everyone but one character, for a group of characters, or anchored to the camera so it always falls
from the viewer's side. Ambient light is a contest: the highest-priority ambient wins, unless the
winner is of the additive sort, in which case the character gets the sum of the additive ambients. The
shader receives at most six directional lights. Each character also has a shadow whose strength fades
with the distance from the camera, and scripts can fix that strength or the shadow's alpha.

Every character's lights come from one shared list of up to 128 lights and from the light sets of the map and of the
running scenes. When the character is drawn, the game picks its lights, keeps at most six and scales the ambient by
the character's fade and script colour. The character's draw object then gives every part of the model an ambient and
six lights, adjusted by the map's character-light settings.

## How it works

### The light pool

Lights live in a pool of 128 entries of `0x70` bytes at `[0x02B3F528]`. `0x003AB960(request)` takes the
first free entry (handle `+0x00` is 0), makes its handle `counter << 8 | index` (the counter `0x02B3F504` wraps after
`0xFFFFFF` to 1, `0x003AB99C`), copies the `0x50`-byte request to entry `+0x20`, and appends the entry to the list whose
head is `0x02B3F508` and tail `0x02B3F510` (previous at `+0x08`, next at `+0x10`). It returns the handle; with all
128 entries in use it returns 0 and changes nothing¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AB985` |

</details>

`0x003ABD00(handle)` returns the request block when the handle still matches, and 0 otherwise¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003ABD0E`-`0x003ABD19` |

</details>

The byte `0x02B3F500` counts the entries in use: `0x003AB960` adds 1¹ and `0x003ABCA0` takes 1 off when it
releases one². The pool clear `0x003ABB60` frees all 128 entries and empties the list, sets the count to 0³, then files one entry at once and sets it to 1⁴. The set-up `0x003AC890` allocates the
pool (`0x3800` bytes) when it has no pool, and one 8-byte store at `0x003AC8D0` zeroes `0x02B3F500`, `0x02B3F501`,
`0x02B3F503` and the counter `0x02B3F504` and sets `0x02B3F502` to 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AB988` |
| ² | `0x003ABCBE` |
| ³ | `0x003ABB91` |
| ⁴ | `0x003ABBFC` |

</details>

For the falloff kinds the create routine stores `1 / range²` from the range at request `+0x0C`: at
request `+0x30` for kinds 2 and 5, `+0x40` for kind 3, `+0x48` for kind 4. Kind 4 also gets
`1 / (+0x40 − +0x44)` at `+0x4C`, and kind 5 three values from its two vectors, a at request `+0x20` and b at
request `+0x40`, x, y and z only: `a . a` at `+0x38`, `a . b` at `+0x3C` and `1 / (b . b + a . a - (a . b + a . b))`,
the reciprocal of the squared distance between them, at `+0x34`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003ABA1F`-`0x003ABAA5` |

</details>

No divisor is tested: a range of 0, equal kind-4 values or equal kind-5 vectors give `x / 0` (the range at `0x003ABA16`,
`0x003ABAC0`, `0x003ABAEF` and `0x003ABB0B`; `0x003ABAD3`; `0x003ABAA1`). A kind outside 2 to 5 gets no stored value¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AB9DA`-`0x003AB9FC` |

</details>

`0x003ABD20` returns the request block of the first light on the list whose scope byte (request
`+0x03`) is 5, or null; `0x002F4520` uses it. The mask `0x02B3F520` that the light walk tests is set and
cleared bit by bit through `0x003ACA60` and `0x003ACA70`: `0x0036FBB0` sets bit `0x8` when it loads the
six multipliers at `0x0209A3C0`–`0x0209A3D8` from the 10-byte rows at `0x02AD9B60`, and clears it when it
resets them to 1.0.

### Choosing a character's lights

`0x003ACC10(list, out, colour scale, out ambient, record, id, placement)` walks the list. It skips a light
when `(request +7 >> 2) & (0x02B3F501 | 0x02B3F520)` is non-zero or bit `0x2` of `+7` is set¹.
Then the scope:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003ACD20`-`0x003ACD36` |

</details>

| Scope `+3` | Sub `+4` | The light is taken when |
|---:|---:|---|
| 1 | 2 | there is a record and the target is this character's id |
| 1 | 8 | there is a record and the target is not this id |
| 1 | 9 | there is a record; the light is re-aimed from the camera first |
| 1 | other | always |
| 2 | 3, 4, 5 | there is a record and `0x0024E2F0` (3), `0x0024E6D0` (4) or either (5) accepts the target |
| 2 | other | never (`0x003ACD90`-`0x003ACD93`) |
| 4 | | there is no record and the target is the id |
| 5 | | never |
| 0, 3, 6 and up | | always |

The camera-anchored light (scope 1, sub 9) gets its float at entry `+0x3C` from byte `+0x112` of the
character's object (`0x003E56C0`: 1 gives 0, 2 gives 0.25, 3 gives 0.5, anything else 1.0), and its
direction from the camera position `0x02AEDF20` to the character, normalised and turned by the pair at
request `+0x40` / `+0x44`.

By type (request `+0`):

- 6, ambient: subtype 5 makes it the multiplier for the final ambient; otherwise `0x003ACAA0` evaluates
  it, scaled by `0x02B3F51C` while `0x02B3F503` is set, then the character's ambient mode applies, an
  additive light (bit `0x1` of `+7` clear) joins the running sum, and a higher priority (`+1`), or equal
  priority and greater strength, makes it the winner.
- 7: the lights of the map and event light sets, which `0x0037AD40`, called with record `+0x108`, lists. Its entries use
  scope 1 sub 2 (id match) and scope 3 with the character's group bits (`0x003AED20`: record `+0x28C`; sub 7 needs a
  shared bit, sub 6 needs no bit).
- Ambients are handled as above with the light scale off; the rest are taken. `0x003AED20(index)` answers 0 for an index
  of −1 and for a record whose dword `+0x284` is 0¹.
- anything else is a directional kind and goes to the output list.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AED20`-`0x003AED44` |

</details>

At the end the base ambient is the winner's colour, or the additive sum when the winner was additive;
it is multiplied by the multiplier and its alpha set to 1.0.

### The character's own adjustments

- Ambient mode, record byte `+0x5E0`: 1 blends each ambient toward the record's colour `+0x5D0` by
  `+0x5DC` (for additive ones, once on their sum at the end); 2 multiplies by `+0x5DC`. A light with
  request `+5` bit `0x10` is exempt.
- Light scale: the gather copies record `+0x5EC` to `0x02B3F518`; while `0x02B3F502` is set it multiplies the
  red, green, blue and strength of every light whose `+5` is below `0x80` by the scale and sets the light's alpha
  to the scale itself: in `0x003ACAA0`¹ and in each light body².
- Group bits: `0x002E8610(actor, group, on)` sets (`on` non-zero) or clears bit value `1 << (group & 31)` of the
  record's `+0x28C`³.
  The verbs `setlightgroup` (`0x224`, `0x003404F0`) and `clearlightgroup` (`0x225`) reach it
  ([verb table](../Scripts-And-Script-Commands/verb-table.md)).
- `0x002E8610` does nothing without an actor or its `+0xC0` context, with record index -1, or when the record's
  `+0x284` is 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003ACB7A`-`0x003ACC00` |
| ² | `0x003AD7DB`-`0x003AD823`, `0x003ADBE8`-`0x003ADC2C`, `0x003AE074`-`0x003AE0B4`, `0x003AE46D`-`0x003AE4B1`, `0x003AE93F`-`0x003AE981` |
| ³ | `0x002E866D`-`0x002E86A4` |
| ⁴ | `0x002E8616`-`0x002E8632`, `0x002E8684`-`0x002E86A2` |

</details>

### Evaluating a light

`0x003ACAA0` forms an ambient colour by subtype, with `c` the light's colour and `s` the caller's scale:
0 or above 4 gives `c`; 1 gives `s`; 2 gives `c × s.w`; 3 gives `s × s.w`; 4 gives `c × s` per channel.
Subtypes 2 to 4 form red, green and blue only and keep the alpha of `c`¹.
The strength is `0.299|r| + 0.587|g| + 0.114|b|` of `c`, summed in double precision and returned²; the light scale then applies to the colour and the strength as described above.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003ACAFE`, `0x003ACB38` |
| ² | `0x003ACB72`-`0x003ACBCC` |

</details>

| Kind | Body | Shape |
|---:|---|---|
| 1 | `0x003AD540` | directional; the direction at request `+0x30`, as given or through the installed matrix |
| 2 | `0x003AE0E0` | point: colour × `1 − d² × k`, zero at or past the range |
| 3 | `0x003AD830` | point cut by a plane: zero when the light-to-character vector has a non-positive dot with the axis at `+0x30` |
| 4 | `0x003AE4C0` | spot: falloff × `min(1, (cos − [+0x44]) × [+0x4C])` |
| 5 | `0x003ADC40` | segment: the closest point on the segment, clamped to its ends, then a point light |

The spot body `0x003AE4C0(request, out, s)` first forms the colour at `0x02B3F4F0` by the subtype byte `+0x02`, with the
same five cases as `0x003ACAA0`¹. The byte `+0x06` then picks the vector it stores at
`out + 0x10`: 1 stores the request's `+0x20` triple negated²; 2 stores that triple turned by
the three rows at `0x02B3F4B0`, `0x02B3F4C0` and `0x02B3F4D0` and negated³; any other value stores
the point at `0x02B3F4E0` less the triple⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AE4E8`-`0x003AE618` |
| ² | `0x003AE729`-`0x003AE756` |
| ³ | `0x003AE674`-`0x003AE722` |
| ⁴ | `0x003AE63A`-`0x003AE66A` |

</details>

Both that vector and the axis at request `+0x30` go through `0x00202DE0`, and `cos` is the dot product of the two
results¹. The cone factor is `min(1, (cos - [+0x44]) * [+0x4C])`. The distance factor is
`1 - d² * [+0x48]`, with `d²` the squared length of the stored vector². With bit `0x1` of the
request's byte `+0x05` set there is no distance factor: the colour becomes `colour * cone` alone³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AE847`-`0x003AE887` |
| ² | `0x003AE80B`-`0x003AE83D` |
| ³ | `0x003AE75B`-`0x003AE802` |

</details>

A distance factor or a cone factor of 0 or less stores 0 as the strength at `out + 0x1C` and returns without writing
the colour¹. Otherwise the red, green and blue go
to `out + 0x00`, the alpha `0x02B3F4FC` to `out + 0x0C` as it is, and the strength `0.299|r| + 0.587|g| + 0.114|b|`,
summed in double precision, to `out + 0x1C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AE841`-`0x003AE845`, `0x003AE899`-`0x003AE89D`, `0x003AE7C9`-`0x003AE7D4` |
| ² | `0x003AE8A3`-`0x003AE93A` |

</details>

### The six-light block

`0x003ABD50(record, block, matrix 1, matrix 2, colour scale, use scale)` clears a `0xE0`-byte block,
sets `+0xD0` to -1, copies the record's light scale and calls the selector with the ambient written to
`+0xC0`. It sorts the chosen lights¹, evaluates each with the first matrix when the bits under
mask `0xE` of its `+5` are clear and the second otherwise², and at the end of each run of equal
priority, highest first, sorts the run's lit lights by strength³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AEBC0` |
| ² | `0x003ABE80` |
| ³ | `0x003AE9C0` |

</details>

It writes up to six: directions negated and normalised, stored by component (x of lights 0-2 at `+0x00`, y at
`+0x10`, z at `+0x20`; lights 3-5 at `+0x30`..`+0x50`), colours at `+0x60 + 16i`, and the index of a
camera-anchored light at `+0xD0`. A direction too short after normalising becomes (0, -1, 0).

The model instance's draw setup `0x004FD4B0` calls it with the instance's record (`+0xF8`), matrices
(`+0xE8`, `+0xF0`) and colour (`+0x90`) into the global block `0x02CA8110`, then scales the ambient: rgb
by instance `+0xA0`..`+0xA8`, alpha by `+0xAC × (+0xB0 / 4096)` and, with `+0x244` bit `0x1`, by `+0x248`.
That is how a character's fade and script colour reach its lighting ([character fades](character-fades.md)).

The ambient is the block's `+0xC0`-`+0xCC`: `0x004FD4B0` reads red, green and blue¹ and stores each back multiplied, `[0x02CA81D0] = [0x02CA81D0] × [instance + 0xA0]`, green by
`+0xA4` and blue by `+0xA8`², and writes the alpha `0x02CA81DC`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02CA81D0`, `0x02CA81D4`, `0x02CA81D8` |
| ² | `0x004FD5CC`-`0x004FD618` |

</details>

Before the light call `0x004FD4B0` copies the record's matrix `+0x180`-`+0x1BF` into
`0x02CA8000`-`0x02CA803F`¹. Later it keeps the translation of its second argument
(`+0x30`-`+0x38`, copied to `+0x160` of the block it sends, `0x004FDA73`-`0x004FDA87`) at `0x02EBA4A0` (x and y, one store,
`0x004FDA95`) and `0x02EBA4A8` (z, `0x004FDAA3`), which the render update `0x0053AB50` reads².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FD505`-`0x004FD52F` |
| ² | `0x0053C8C3`, `0x0053C8E1`, `0x0053C8F0` |

</details>

The four rows of the copied matrix are `0x02CA8000`, `0x02CA8010`, `0x02CA8020` and `0x02CA8030`, one 16-byte store each from
the record's `+0x180`, `+0x190`, `+0x1A0` and `+0x1B0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FD505`, `0x004FD513`, `0x004FD521`, `0x004FD52F` |

</details>

The light call is made only when the instance's word `+0xE0` is not `0xFFFF` and its `+0xE8` is not null¹. Its last argument is the answer of `0x003E56E0(record)` with bit `0x1` flipped². Before it, `0x00202C70` is called on `0x02CA8040` with `0x02CA7F80`, and on `0x02CA8080` with the
instance's `+0x50`³. The alpha terms are applied in double precision, whether or not the light
call was made⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FD552`-`0x004FD560` |
| ² | `0x004FD562`-`0x004FD599` |
| ³ | `0x004FD4ED`-`0x004FD546` |
| ⁴ | `0x004FD59E`-`0x004FD5E0`, `0x004FD620`-`0x004FD631` |

</details>

`0x004FD4B0` then writes into the draw buffer `0x005044B0` returns, asking `0x00504450` and `0x005044B0` for the next one
whenever the space left is short¹. After two groups of fixed words
(headers `0x10000003` and `0x10000004`) and the colour `0x00862910` gives for the instance's `+0xD0` as four integers,
the low byte of the fourth at the top of a qword and the low bytes of the first three packed in the next², it sends a header `0x1000001A` and a block of `0x1A0` bytes³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FD639`-`0x004FD75F`, `0x004FD874`-`0x004FD8A6` |
| ² | `0x004FD763`-`0x004FD86F` |
| ³ | `0x004FD8AF`-`0x004FD96E` |

</details>

The block starts as a copy of the `0x150` bytes at `0x02EBA3FC`¹. Over it go: at `+0x10` the 64
bytes at `0x02CA8040`; at `+0x50` the `0xE0` bytes of the light block `0x02CA8110`; at `+0x120` the 64 bytes at
`0x02CA8080`, which replace the last 16 of the light block²; and at `+0x160` the translation³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FD8DF`-`0x004FD95B` |
| ² | `0x004FD979`-`0x004FDA68` |
| ³ | `0x004FDA6F`-`0x004FDA87` |

</details>

The qword at `+0x170` comes from the 16-byte entries at `0x02AEECF0`, picked by bits `0xE` of the instance's `+0x244`
read as a signed 3-bit number, with bit `0x400000000` cleared¹. `+0x178` is `0x37C003FC00A`
when those bits are `0x4` and `0x6FC007FC00A` otherwise; `+0x180` is `0x8000000044` and `+0x188` is `0x51002`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FDAA9`-`0x004FDACC` |
| ² | `0x004FDAD3`-`0x004FDB12` |

</details>

`+0x190` is the instance's dword `+0x250`¹. The float `+0x19C` is `w * (i16)n / 4096`, with `w`
the instance's `+0x24C`, or `+0x24C + 2.0` when it is below 0, and `n` the answer of `0x003E48E0(record, 4)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FDB1C`-`0x004FDB22` |
| ² | `0x004FDB28`-`0x004FDB64` |

</details>

A group headed `0x10000001` carries the vector 4090.0, 4090.0, the depth scale and 255.0¹; the
depth scale is 2147483648.0 with bit `0x2` of the instance's byte `+0x08` and 16777000.0 without². A group headed `0x10000002` follows: with bit `0x8` of that byte clear its two words are
`0x303E4000` and `0x313E4000`, and with it set `0x31024000` and `0x30024000`³. The buffer is
then handed to `0x00504450`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FDBB4`-`0x004FDC23` |
| ² | `0x004FDB6C`-`0x004FDB7C` |
| ³ | `0x004FDC4E`-`0x004FDD45` |
| ⁴ | `0x004FDD49`-`0x004FDD56` |

</details>

### The installed light matrix

Before it evaluates each light, `0x003ABD50` copies its first matrix (light `+5` & `0xE` zero) or its second into the
64 bytes `0x02B3F4B0`-`0x02B3F4EF`¹; `0x003AC110` copies its matrix the same way².
The light bodies read it element by element: the directional body `0x003AD540` turns the direction by rows 0 to 2,
and the point, plane, segment and spot bodies also take row 3.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003ABE86`-`0x003ABEDD` |
| ² | `0x003AC470`-`0x003AC49C` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02B3F4B0` | `f32[4]` | 0 (zero-filled tail of `.data`) | row 0 of the light matrix | `0x003ABD50` (`0x003ABE91`, `0x003ABEB9`); `0x003AC110` (`0x003AC47B`) | `0x003AD540` (`0x003AD722`, `0x003AD770`, `0x003AD797`); `0x003AD830` (`0x003AD9C8`, `0x003ADA06`, `0x003ADA41`); `0x003ADC40` (`0x003ADECA`, `0x003ADF05`, `0x003ADF3D`); `0x003AE0E0` (`0x003AE274`, `0x003AE2B2`, `0x003AE2ED`); `0x003AE4C0` (`0x003AE674`, `0x003AE6B3`, `0x003AE6EF`) |
| `0x02B3F4C0` | `f32[4]` | 0 (zero-filled tail of `.data`) | row 1 of the light matrix | `0x003ABD50` (`0x003ABE9C`, `0x003ABEC5`); `0x003AC110` (`0x003AC486`) | `0x003AD540` (`0x003AD72F`, `0x003AD756`, `0x003AD78A`); `0x003AD830` (`0x003AD9D8`, `0x003ADA13`, `0x003ADA4E`); `0x003ADC40` (`0x003ADED5`, `0x003ADF0D`, `0x003ADF45`); `0x003AE0E0` (`0x003AE284`, `0x003AE2BF`, `0x003AE2FA`); `0x003AE4C0` (`0x003AE685`, `0x003AE6C0`, `0x003AE6FC`) |
| `0x02B3F4D0` | `f32[4]` | 0 (zero-filled tail of `.data`) | row 2 of the light matrix | `0x003ABD50` (`0x003ABEA7`, `0x003ABED1`); `0x003AC110` (`0x003AC491`) | `0x003AD540` (`0x003AD73C`, `0x003AD763`, `0x003AD7A4`); `0x003AD830` (`0x003AD9E9`, `0x003ADA24`, `0x003ADA5F`); `0x003ADC40` (`0x003ADEE9`, `0x003ADF21`, `0x003ADF59`); `0x003AE0E0` (`0x003AE295`, `0x003AE2D0`, `0x003AE30B`); `0x003AE4C0` (`0x003AE696`, `0x003AE6D1`, `0x003AE70D`) |
| `0x02B3F4E0` | `f32[4]` | 0 (zero-filled tail of `.data`) | row 3 of the light matrix | `0x003ABD50` (`0x003ABEDD`); `0x003AC110` (`0x003AC49C`) | `0x003AD830` (`0x003AD98D`, `0x003AD99F`, `0x003AD9B1`); `0x003ADC40` (`0x003ADD9F`, `0x003ADDAC`, `0x003ADDBA`, `0x003ADDF7`, `0x003ADE07`, `0x003ADEA3`, `0x003ADEB4`); `0x003AE0E0` (`0x003AE239`, `0x003AE24B`, `0x003AE25D`); `0x003AE4C0` (`0x003AE63A`, `0x003AE64B`, `0x003AE65D`) |

Each light body forms the light's colour by subtype, as `0x003ACAA0` does, in the 16 bytes from `0x02B3F4F0` and
reads it back into its result, scaled by the shape's falloff where it has one. The directional body `0x003AD540`
copies all 16 bytes¹, then keeps `0.299|r|`, `0.587|g|` and `0.114|b|` in the first three and adds
them for the strength at result `+0x1C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AD68D` |
| ² | `0x003AD6A3`-`0x003AD7D6` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02B3F4F0` | `f32` | 0 (zero-filled tail of `.data`) | the red of the light being evaluated | `0x003AD540` (`0x003AD57A`, `0x003AD5AB`, `0x003AD5F6`, `0x003AD62B`, `0x003AD65B`; `0x003AD6DE`, the absolute red times 0.299); `0x003AD830` (`0x003AD862`, `0x003AD893`, `0x003AD8DE`, `0x003AD913`, `0x003AD943`); `0x003ADC40` (`0x003ADC84`, `0x003ADCB5`, `0x003ADD00`, `0x003ADD35`, `0x003ADD65`); `0x003AE0E0` (`0x003AE10E`, `0x003AE13F`, `0x003AE18A`, `0x003AE1BF`, `0x003AE1EF`); `0x003AE4C0` (`0x003AE50D`, `0x003AE53E`, `0x003AE589`, `0x003AE5BE`, `0x003AE5EE`) | `0x003AD540` (`0x003AD68D`, all 16 bytes; `0x003AD6A3`; `0x003AD7C6`); `0x003AD830` (`0x003ADAF9`, `0x003ADB58`); `0x003ADC40` (`0x003ADF9A`, `0x003ADFE4`); `0x003AE0E0` (`0x003AE35C`, `0x003AE3D9`); `0x003AE4C0` (`0x003AE7D9`, `0x003AE8A3`) |
| `0x02B3F4F4` | `f32` | 0 (zero-filled tail of `.data`) | the green of the light being evaluated | `0x003AD540` (`0x003AD587`, `0x003AD5BE`, `0x003AD60A`, `0x003AD63E`, `0x003AD669`; `0x003AD6F5`, the absolute green times 0.587); `0x003AD830` (`0x003AD86F`, `0x003AD8A6`, `0x003AD8F2`, `0x003AD926`, `0x003AD951`); `0x003ADC40` (`0x003ADC91`, `0x003ADCC8`, `0x003ADD14`, `0x003ADD48`, `0x003ADD73`); `0x003AE0E0` (`0x003AE11B`, `0x003AE152`, `0x003AE19E`, `0x003AE1D2`, `0x003AE1FD`); `0x003AE4C0` (`0x003AE51A`, `0x003AE551`, `0x003AE59D`, `0x003AE5D1`, `0x003AE5FC`) | `0x003AD540` (`0x003AD68D`; `0x003AD6D3`; `0x003AD7BE`); `0x003AD830` (`0x003ADB05`, `0x003ADB68`); `0x003ADC40` (`0x003ADFF4`); `0x003AE0E0` (`0x003AE368`, `0x003AE3E9`); `0x003AE4C0` (`0x003AE7E9`, `0x003AE8B7`) |
| `0x02B3F4F8` | `f32` | 0 (zero-filled tail of `.data`) | the blue of the light being evaluated | `0x003AD540` (`0x003AD594`, `0x003AD5D1`, `0x003AD677`; `0x003AD701`, the absolute blue times 0.114); `0x003AD830` (`0x003AD87C`, `0x003AD8B9`, `0x003AD95F`); `0x003ADC40` (`0x003ADC9E`, `0x003ADCDB`, `0x003ADD81`); `0x003AE0E0` (`0x003AE128`, `0x003AE165`, `0x003AE20B`); `0x003AE4C0` (`0x003AE527`, `0x003AE564`, `0x003AE60A`) | `0x003AD540` (`0x003AD68D`; `0x003AD6AB`; `0x003AD7CE`); `0x003AD830` (`0x003ADB12`, `0x003ADB79`); `0x003ADC40` (`0x003AE005`); `0x003AE0E0` (`0x003AE375`, `0x003AE3FA`); `0x003AE4C0` (`0x003AE7FA`, `0x003AE8CC`) |
| `0x02B3F4FC` | `f32` | 0 (zero-filled tail of `.data`) | the alpha of the light being evaluated | `0x003AD540` (`0x003AD5DE`, `0x003AD685`); `0x003AD830` (`0x003AD8C6`, `0x003AD96D`); `0x003ADC40` (`0x003ADCE8`, `0x003ADD8F`); `0x003AE0E0` (`0x003AE172`, `0x003AE219`); `0x003AE4C0` (`0x003AE571`, `0x003AE618`) | `0x003AD540` (`0x003AD68D`); `0x003AD830` (`0x003ADB1F`, `0x003ADB8A`); `0x003ADC40` (`0x003AE016`); `0x003AE0E0` (`0x003AE382`, `0x003AE40B`); `0x003AE4C0` (`0x003AE8F2`) |

### The map's character-light settings

Render-object slot 8, `0x001F9B20(object, block, f)`, writes the block to every part record's `lichtAmbient`,
`lichtDir1`-`6`, `lichtColor1`-`6` and `sunIndex` (the `+0xD0` index when it is -1 to 5). Light k (0 to 5) takes its
direction from the block's dwords n, n + 4 and n + 8, with n = k + 9 × (k / 3) in whole numbers, the first two negated
and w = 1, and its colour from `+0x60 + 16k`. Unless the settings flag at `0x001EBA40()` `+0x118` is set:

- the ambient becomes `rgb × mMapChrAmbientIntensity + mMapChrAmbientOffset`¹;
- each light's colour is multiplied by `mMapChrDirLightColorIntensity`²;
- when `0x001EC560()` is 0, a light within the upward threshold of straight up (`0x01DFE198` degrees; the
  test is skipped above 89) is also multiplied by `0x01DFE19C`; both are the `mMapChrUpwardDirLight*`
  settings.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F82ED8`, `0x01F82EE8` |
| ² | `0x01F82EF8` |

</details>

The settings are listed on [graphics settings](../Engine-Core/graphics-settings.md).

### Event lights

An event script can hold up to 16 lights of its own in entries of `0x70` bytes at `0x02B58C50`. Each
entry keeps a copy of its light request; the light itself lives in the pool. Every verb takes the
entry index first.

`EventLight` (`0x70` bytes, offsets from the start of the 0x02B58C50+0x70*n):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | handle | the pool handle, 0 for no light |
| `+0x04` | `u8` | manager | the manager byte of the bindl issuer |
| `+0x05` | `u8` | focus | 1 follows the party focus |
| `+0x08` | `void*` | binder | the actor that ran bindl |
| `+0x10` | `void*` | followed | the actor of seteventlightactor |
| `+0x20` | `u8[80]` | request | copy of the light request |

The defaults of the copy are type 2, priority `0xC0`, scope 1 sub-kind 1, bit `0x1` of `+0x05` set,
range 10.0, colour (1, 1, 1, 0), position w 1.0 and direction (1, 1, 1, 1).

- `bindl(n, kind)` (`0x0136`, `0x003DE4C0`) unbinds whatever the calling actor held¹,
  releases the entry's old light², and files a new one³ from the entry's
  request with type 2 for `kind` 1, 4 for `kind` 2 and 1 otherwise. It keeps the handle, the issuer's
  manager byte and the actor, marks the actor bound (its `+0x04` = 2, `+0x05` = `n`) and then resets
  the entry's copy to the defaults.
- `seteventlighttype(n, type)` (`0x0138`, `0x003DE7E0`) resets the copy to the defaults with that type
  byte; type 4 also gets the cone cosines `cos(π/8)` and `cos(π/4)` at request `+0x40` and `+0x44`.
- `seteventlightall(n)` (`0x0139`, `0x003DE970`) sets scope sub-kind 1 at entry `+0x24` of the `0x70`-byte entry `n` of
  `0x02B58C50`, drops the followed actor `+0x10` and stores 0 in the focus byte `+0x05`⁴; `n` is
  not tested; `seteventlightactor(n, id)` (`0x0137`, `0x003DEA20`) sets sub-kind 2 and follows the actor `id`
  names⁵, or the party focus for a negative `id`.
- `seteventlightcolor(n, r, g, b)` (`0x013A`, `0x003DE9B0`) stores the colour with alpha 0;
  `seteventlightdir(n, a, b)` (`0x013C`, `0x003DEA70`) turns the unit z vector by the two angles,
  normalises it⁶ and stores it at request `+0x30`.
- `seteventlightrange(n, r)` (`0x013B`, `0x003DEAC0`), only for an entry with a type, stores `r` at
  request `+0x0C` and clears bit `0x1` of `+0x05`; a negative `r` sets the bit and stores 1.0 instead.
- `seteventlightcorn(n, inner, outer)` (`0x0144`, `0x003DE8A0`) stores `cos(inner)` and `cos(outer)` at
  request `+0x40` and `+0x44`, with `inner` at least 0 and `outer` at least `inner`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0025AB30` |
| ² | `0x003ABCA0` |
| ³ | `0x003AB960` |
| ⁴ | `0x003DE970`-`0x003DE98C` |
| ⁵ | `0x003587C0` |
| ⁶ | `0x003A1890` |

</details>

The colour, direction, range and cone setters also write the live request when the entry has a
light and a bound actor, the last two through `0x003AC920`. Each frame `0x003DE640` (from `0x00314020`)
sets every live light's target `+0x08` to the record index of the followed actor¹ and,
when the binding actor's class bits (`+0x03 & 0xE0`) are `0x60`, its position `+0x20` from that actor², with w = 1.0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E97B0` |
| ² | `0x00265020` |

</details>

`0x0025AB30` undoes a binding by the actor's kind byte `+0x04`: kind 2 runs `0x003DE5F0`, which, for the entry named by
the actor's `+0x05` when that byte is not negative¹, releases the light when the handle is not
0² and clears the entry's handle `+0x00`, its actors `+0x08` and `+0x10` and its focus byte
`+0x05`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003DE5F4`-`0x003DE5FA` |
| ² | `0x003DE613`-`0x003DE619` |
| ³ | `0x003DE61E`-`0x003DE62A` |

</details>

Kinds 1 and 3 run `0x002E3AF0` and `0x002E3D00`, and any other kind runs nothing. Every path then stores the word `0xFF00`
at the actor's `+0x04`, so `+0x04` = 0 and `+0x05` = `0xFF`¹. The start-up
initialiser `0x00266D10` resets all 16 entries through `0x003DE710`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0025AB59`, `0x0025AB71`, `0x0025AB89` |

</details>

### Script ambient colours

The map draw `0x002F4520` takes its ambient from `0x0209A3B0`¹, which `0x0026E1A0` rebuilds once
a frame (from `0x0036F410`) as the product, component by component, of four colours: the map's
ambient `0x0209A370`, the scene colour `0x0209A380` (copied from `0x020926C0` by `0x003769E0`), the script
colour `0x0209A390` and the summon-colour multiplier `0x0209A3C0`. `0x0026E1D0` resets the scene colour,
the script colour and the product to 1.0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F4688` |

</details>

The script colour's four floats are `0x0209A390`, `0x0209A394`, `0x0209A398` and `0x0209A39C`, the setters' first to fourth
arguments: `0x00379080` stores them at `0x003790AA`, `0x003790A2`, `0x003790B3` and `0x003790BB`, and `0x00379110` at `0x0037911B`,
`0x00379123`, `0x0037912B` and `0x00379133`. `0x0026E1D0`¹ and the teardown `0x00378230`² set all four
with one 16-byte store, and `0x0026E1A0` multiplies by all four at once³: `0x0209A3B0` = `0x0209A380` ×
`0x0209A370` × `0x0209A390` × `0x0209A3C0`, component by component (`mulps`, `0x0026E1A0`-`0x0026E1BC`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026E238` |
| ² | `0x00378354` |
| ³ | `0x0026E1AE` |

</details>

- `setmapambient(r, g, b, a)` (`0x0104`, `0x00379080`) stores the script colour and also writes
  `r, g, b` into the ambient of all five light groups (`0x02EBF460 + 0x50 × g`, `0x002ECE40`);
  `setmapambient_maponly` (`0x050A`, `0x00379110`) stores only the script colour.
- Their three-argument forms (`0x0105`, `0x050B`) push 1.0 as `a`; `resetmapambient` (`0x0106`,
  `0x00346D20`) stores 1.0 four times through `0x00379080`. The map teardown `0x00378230` resets it too.
- Unless `0x02ADD0E9` is set, both setters then refresh light group 0 with its current state:
  `0x003DE920(0, 0x003DE700(0), 0)`, where `0x003DE700(g)` reads bit `g` of the group mask `0x02B59350`.

### The shadow caster

`PShadowCaster` is a reflected Phyre class (`0x006C15D0` registers `m_light` at `+0x00`,
`m_shadowCasterType` at `+0x08`, `m_splits` at `+0x10`, `m_zbias` at `+0x50`). Its constructor
`0x006C0EB0` sets `m_light` to null¹, `m_shadowCasterType` to the first value record of
`PShadowCasterType` at `0x01F2EDC8`,
named `NoShadow` (the next are `PCFShadowMap` and `CascadedShadowMap`), `m_splits` empty (`+0x10` and `+0x18` zero),
`m_zbias` 1.0e-5, and initialises the state block at `+0x58` (`0x005DC400`, then bytes 1, 1, 2, 2 and `+0x74` bit
`0x40`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006C0ECD` |

</details>

The block set-up is `0x00615CD0`¹: `0x005DC400` stores bytes 5, 1, 1, 1 at `+0x58`, 1 at `+0x5C`, 1.0 at
`+0x64`, `0x400` at `+0x70` and zero at `+0x60`, `+0x68`, `+0x6C` and `+0x74`, and `0x00615CD0` zeroes `+0x78`. The
constructor then writes the bytes 1, 1, 2, 2 to `+0x58`-`+0x5B` and sets `+0x74` bit `0x40`, each only while `+0x74`
bit `0x80` is clear, which holds because `+0x74` was just zeroed²; it returns the object.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006C0EF5` |
| ² | `0x006C0EFA`-`0x006C0F40` |

</details>

`0x006C15D0` registers each member once, under its own guard: `m_splits` first, through the array form `0x00632A10`
(which calls `0x00632960`), whose record `0x02E59F90` then gets `0x00D83C00` as its first word¹;
then `m_shadowCasterType`, `m_zbias` and `m_light` through `0x00632960`², each
given `0x02E59DC0` as its second argument. It starts with `0x006388C0(0x02E59DC0)` and `0x006C1920([0x01F2EE48])`³, sets bit `0x10` of `0x02E59FB8` on every call⁴ and ends with a tail jump to
`0x00639450(0x02E59DC0)`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006C1673`-`0x006C167F` |
| ² | `0x006C16FB`, `0x006C176E`, `0x006C17DC` |
| ³ | `0x006C15EB`, `0x006C15F7` |
| ⁴ | `0x006C169F` |
| ⁵ | `0x006C180B` |

</details>

The class itself is registered by `0x006C0D50(descriptor)`, which the static initialiser `0x00167560` calls on `0x02E59DC0`¹. It passes `0x00632D80` the answers of `0x006373D0` and `0x006372A0`, the name at `0x00D837B0`, the size `0x80`
and the value 8², stores the vtable `0x00D832C8`, sets bit `0x2` of the dword `+0xFC` and calls
`0x0063DC80`, `0x0063DF90` and `0x0063DFA0` with `0x02E59770`, `0x02E597F0` and `0x02E59870`³. `0x00167560`
then clears that bit and stores the vtable `0x00D83350`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016756B` |
| ² | `0x006C0D6B`-`0x006C0DA0` |
| ³ | `0x006C0DA6`-`0x006C0DDF` |
| ⁴ | `0x00167570`-`0x00167585` |

</details>

The member types come from `0x006C1920(0)` for `m_splits` (record `0x02E59F90`), `0x006C0C90` for `m_shadowCasterType`¹ and `0x006301F0` for `m_zbias`²; `m_light`³ takes the type record `0x02E58DB0`⁴. Their guards are `0x02E59FF0`, `0x02E5A058`, `0x02E5A0B8` and `0x02E5A118`, and each registration
ends by giving `0x00808B90` a clean-up function: `0x008B6900`, `0x008B68F0`, `0x008B6910` and `0x008B68E0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02E5A000` |
| ² | `0x02E5A060` |
| ³ | `0x02E5A0C0` |
| ⁴ | `0x006C1638`-`0x006C17DC` |

</details>

`0x006C0C90` returns the type record `0x02E59EC0`, named `PShadowCasterType`. It builds the record on the first call,
under the guard `0x02E59F20`, with `0x006B6820`, as a [named semantic
descriptor](../PhyreEngine/phyre-reflection.md) with the size `0x20` and the alignment 8. It then stores
the vtable `0x00D83B88` over the one of `0x006B6820` and files the clean-up `0x008B68A0`, which takes the record out of the
list of named semantic descriptors at exit¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006C0C9F`-`0x006C0D3B`, `0x006B68A0`-`0x006B68CD` |

</details>

The record holds two functions: `0x006C2410` finds a caster type by its name in the list at `0x02E59BB8` and answers 0, or
`0x13` with a null pointer when the name is null or no entry has it¹, and `0x00876870` gives the
name of a caster type and its size with the closing 0 byte².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006C2417`-`0x006C246E` |
| ² | `0x00876870`-`0x00876891` |

</details>

### The two shadow pools

A render record holds up to two shadow entries, chosen by its shadow kind (record `+0xC0` bits under mask `0x18`).
`0x00427DE0` sets the kind from `(+0x304 >> 12) & 3` through `0x003E73B0` when `+0x290` bit `0x400000` is set;
kind 1 takes a second-pool entry and kind 0 frees it, and the handle is copied to the presentation
entry's `+0x360`.

`0x003E73B0(record, kind)` returns at once when the kind equals the one in `+0xC0`¹. Kind 0
frees the entry `+0x118` with `0x003AFBE0` and zeroes `+0x118` when it is non-zero; kind 1 calls `0x003AF340` with the
record's word `+0x00` only while `+0x118` is 0, so a 0 answer stays in `+0x118`; kinds 2 and 3 touch neither². The copy to `+0x360` happens only when `0x00422D50` finds the presentation entry³; then the kind's low two bits go into `+0xC0` bits `0x18`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E73BA`-`0x003E73CE` |
| ² | `0x003E73DD`-`0x003E740E` |
| ³ | `0x003E7414`-`0x003E741F` |
| ⁴ | `0x003E7425`-`0x003E7439` |

</details>

| | First pool | Second pool |
|---|---|---|
| Storage | 160 entries of `0xE0` at `[0x02B40528]` (`0x003B6890`) | 32 entries of `0x70` at `0x02B3F570` (`0x003AFCD0`) |
| Taken by | `0x003B56D0(record id)` at promotion, into `+0x114`; 0 when all 160 entries are in use (`0x003B5707`) | `0x003AF340(record id)`, into `+0x118`; needs the model's `@FCP` shadow block (`0x003E6E40`: `[record +0x400]` plus its word `+0x14`, 0 when either is 0); 0 when all 32 entries are in use, the id is -1, the record's `+0x284` is 0 or the block is missing (`0x003AF372`) |
| Handle | counter `0x02B40520` << 8 \| slot, checked at entry `+0x10` | counter `0x02B3F550` << 8 \| slot, checked at entry `+0x04` |
| Freed by | `0x003B6000` | `0x003AFBE0` |
| Mode | byte `+0x41`, `0x003B6900(handle, v)` = `(v >> 2 & old) \| (v & 3)` | low nibble of `+0x20`, `0x003AFD00` |
| Stored value | - | 16 bytes at `0x02B3F560`, copied in by `0x003AFD40` (called from `0x00378120` with the direction `+0x10` of the map pack's tag-11 chunk, or (0, 100.0, 0) when its `+0x1C` is 0, and from `0x00379610` with the vector of the verb `setsunpos`); no code reads it back |

A first-pool entry keeps the owner's index at `+0x04`, its strength at `+0x14` (1.0) and two bones,
`+0x3C` and `+0x3E`, from the model's special bones `0x104` and `0x106`¹. For those two numbers
`0x003E5AD0` returns the words `+0x3A` and `+0x3E` of the model header `[record +0x400]`, and `0xFFFF` when the
record has no header².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E5AD0` |
| ² | `0x003E5AF8`-`0x003E5B27` |

</details>

`0x003B56D0` takes the first entry whose `+0x40` bit `0x1` is clear¹ and returns its handle. It sets that
bit, keeping bits `0x81` of the old byte, stores the handle at `+0x10` (the counter `0x02B40520` wraps after
`0xFFFFFF` to 1) and sets the anchor `+0x38` to the bone `+0x3C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B56F0` |
| ² | `0x003B5841` |

</details>

It writes 1.0 at `+0x08`, `+0x0C`,
`+0x14`, `+0x2C`, `+0x44`, `+0x58`, `+0x5C`, `+0x78`, `+0x88`, `+0x8C`, `+0x94`, `+0xC8`, `+0xCC` and `+0xD4`, and
zeroes `+0x00`, `+0x18`-`+0x2B`, `+0x30`-`+0x37`, the bytes `+0x41`-`+0x43`, `+0x48`-`+0x57`, `+0x60`-`+0x77`,
`+0x7C`-`+0x87`, `+0x90`, `+0x98`-`+0x9F`, `+0xBC`-`+0xC7` and `+0xD0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B5719`-`0x003B5877` |

</details>

`0x003AF340` takes the first second-pool entry whose handle `+0x04` is 0¹. It stores the id at `+0x00`,
the handle at `+0x04` (the counter `0x02B3F550` wraps after `0xFFFFFF` to 1), mode 1 in the low nibble of `+0x20`², 1.0 at `+0x08`, `+0x10`, `+0x14`, `+0x24`, `+0x28`, `+0x34` and `+0x38`, and `0x11` in the
byte `+0x1F` with the counters `+0x1C`-`+0x1E` 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AF362` |
| ² | `0x003AF3E9`-`0x003AF3ED` |
| ³ | `0x003AF3FB` |

</details>

It zeroes `+0x2C`-`+0x33`, `+0x3C`-`+0x4F` and the
counters `+0x54`, `+0x55`, clears bits `0x3` of `+0x58`, and sets `[+0x18] = [block + 0x08] / [block + 0x10]`,
block `+0x08` divided by the block's byte `+0x10` made a float (`cvtdq2ps xmm0, xmm0`, `divss xmm1, xmm0`,
`0x003AF436`-`0x003AF44A`).

The anchor in use is the word `+0x38`. `0x003B5CE0(handle, b, x, y)` keeps the previous base offset
`+0x48`, `+0x4C` at `+0x30`, `+0x34` and the previous anchor at `+0x3A`, stores the new base offset
and sets the anchor to `+0x3C` for `b` = 0 or `+0x3E` otherwise. `0x003B6BD0(handle, v)` stores the
offset multiplier `+0x44` and `0x003B6BB0(handle, v)` the float `+0x2C`; `0x0042D050` calls both.

`0x003B67F0(handle)`, from `0x003723B0`, puts the four ramp channels back to neutral (offset 0, extent
scales 1, rotation 0, strength 1) and clears their steps and counters, the cross-fade and the values
last built.

When the authored motion command `0x09`¹ starts a motion whose header carries a character block of kind 1,
it passes the block to `0x003B5E20(handle, block)` and its anchor choice and base offset (`+0xA8`, `+0xA0`, `+0xA4` of
the header) to `0x003B5CE0`. `0x003B5E20` keeps a motion's shadow overrides in its slot, `[0x02B40528]` + `0xE0` × the
handle's low byte, flagged in byte `+0x40`; it returns at once when the slot's dword `+0x10` is not the handle²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00417F40` |
| ² | `0x003B5E20`-`0x003B5E39` |

</details>

- first, for each override flagged by the previous motion, it writes the kept value into the channel
  and its cross-fade copy and clears a counter: bit `0x2` the offset (`+0xA0`, `+0xA4`; counter `+0x00`),
  bit `0x4` the rotation (`+0xB0`; counter `+0x03`, the strength's), bit `0x8` the extent scales (`+0xA8`,
  `+0xAC`; counter `+0x02`), and bit `0x10` the base offset (`+0xB4`, `+0xB8` into `+0x48`, `+0x4C`);
- then, when the block's word `+0x32` is non-zero, it keeps the new values (block `+0x4C`, `+0x50`; `+0x10`, `+0x54`;
  `+0x58`, `+0x5C`; the rotation as `(word >> 6)` degrees, stored times π/180; `0x003B5EF4`-`0x003B5F51`);
- whatever the word holds, it copies the word's bits `0x1`, `0x2`, `0x8`, `0x4`, `0x10` and `0x20` into the flag bits
  `0x2`, `0x4`, `0x8`, `0x10`, `0x20` and `0x40`¹, so a zero word clears those six flags; it
  ends by clearing the four counters.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B5F58`-`0x003B5FF4` |

</details>

### Each frame

`0x00426420` runs `0x00426340` on every active record while tail `+0x42` is 1 and `+0x43` is 0:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | it puts both entries in their off state (`0x003B6900(h, 6)`, `0x003AFD00(h, 0)`), each only when its handle (`+0x114`, `+0x118`) is non-zero; | `0x0042634F`, `0x00426363` |
| 2 | it stops unless `+0x284` bits `0x4`, `0x40`, `0x80` and `0x1000` are set, the record has no parent and `+0x2AE` bit `0x2` is clear; |   |
| 3 | kind 0 with a first-pool entry: `0x003B6900(h, 4)`, then the strength is record `+0x27C` when `+0xC0` bit `0x2` is set, otherwise `0x003B5980(h)`; | `0x003B6B80` |
| 4 | kind 1 with a second-pool entry: `0x003AFD00(h, 1)`. |   |

`0x003B5980` measures the distance `d` from the entry's bone¹ to the camera position
`0x02AEDF20` and returns `clamp(1 − (clamp(d, near, far) − near) × k, 0, 1)`, with `near`, `far` and `k`
at `+0x20`, `+0x24` and `+0x2C` of the part of the model's `@FCP` block that the block's word `+0x02` points to². The 1 and the zero bias inside the inner clamp are the cells `0x01EF93FC` (1.0) and
`0x01EF93F0` (0.0), which `0x0036D990` sets at boot.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00421FF0` |
| ² | `0x003E6F70`, `0x003E56A0` |

</details>

`0x003B5980` itself stores (0, 0, 0, 1.0) into `0x01EF93F0`-`0x01EF93FF` through `0x0036DD80` just before it reads them¹, and `0x01EF93FC` also weights each squared component of the distance².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B5AD9` |
| ² | `0x003B5ADE`-`0x003B5B33` |

</details>

It returns 1.0 without measuring when the handle no longer matches entry `+0x10`, the owner `+0x04` is -1, the
owner's record has `+0x284` 0, `0x00421FF0` finds no bone or `0x003E6F70` finds no block¹. The bone is `+0x3C`, not the anchor in use `+0x38`², and its point is the 16 bytes at
`+0x30` of what `0x00421FF0` returns³; `d` is `sqrtf` of the absolute sum⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B5999`-`0x003B5A2E`, `0x003B5BE2` |
| ² | `0x003B59D9` |
| ³ | `0x003B5A68` |
| ⁴ | `0x003B5B47`-`0x003B5B55` |

</details>

The body works in `0x022D91B0`-`0x022D91DF`, stores `d` at `0x022D9198`, the weighted sum of the x and y squares at
`0x022D91AC`¹ and the sum of `0x01EF93FC` and `0x01EF93F0` at `0x022D91F0`², and copies the 16 bytes
from `0x022D91C0`, which start
with the result, to `0x022D8FB0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B5B37` |
| ² | `0x003B5B85` |
| ³ | `0x003B5B7D`, `0x003B5BBA`-`0x003B5BC9` |

</details>

`0x003AF460`, from the character pass `0x00426090`, advances the second pool's ramps: for each of the 32
entries with a handle it counts down five counters (`+0x1C`, `+0x1D`, `+0x1E`, `+0x54`, `+0x55`) and,
while one is non-zero, adds its step to its value (`+0x24` by `+0x2C`, `+0x28` by `+0x30`, `+0x34` by
`+0x38`, `+0x3C` by `+0x48`, `+0x44` by `+0x4C`).

### The shadow verbs

- `setshadowlod` (`0x286`, `0x00342CF0`): `0x002E8950(actor, 1)` sets `+0xC0` bit `0x2` and `0x002E89B0` stores
  the value, clamped to 0..1, at `+0x27C`. `clearshadowlod` (`0x287`) clears the bit.
- `setshadowalpha` (`0x284`, `0x00342410`): `0x002E88A0(actor, 1)` sets `+0xC0` bit `0x4` and `0x002E8900` stores
  the value at `+0x274`. `clearshadowalpha` (`0x285`) clears the bit.

The four setters `0x002E88A0`, `0x002E8900`, `0x002E8950` and `0x002E89B0` take the record `[0x022C6F28] + 0x740 × index`.
Each does nothing without an actor or its `+0xC0` context, with index -1, or when the record's `+0x284` is 0¹. `0x002E88A0` and
`0x002E8950` store bit `0x4` and bit `0x2` as `on != 0`². `0x002E8900`
stores the value as given³; `0x002E89B0` stores 0 for a value below 0 and `min(1.0, v)` otherwise⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E88A3`-`0x002E88E3`, `0x002E8903`-`0x002E893A`, `0x002E8953`-`0x002E8993`, `0x002E89B3`-`0x002E89FE` |
| ² | `0x002E88E5`-`0x002E88F4`, `0x002E8995`-`0x002E89A3` |
| ³ | `0x002E893C` |
| ⁴ | `0x002E89C6`-`0x002E89D6`, `0x002E8A00` |

</details>

Each finds the record through the actor's `+0xC0` context, whose first word is the record index. Every
access to the two structures found is in [the shadow caster](character-lighting-and-shadows-pshadow-caster-accesses.tsv)
and [second pool](character-lighting-and-shadows-shadow-pool-v2-slot-accesses.tsv) tables.

## Layouts

<details>
<summary>Show the memory layouts</summary>

### Reflected members

The members below are the ones the code of this page's classes uses or the reflection registers; each registered member is named by its registration (the registering function, through 0x00632960), and each class fence covers only those members.

`PShadowCaster` (`0x80` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x20` | `u8[48]` | bytes20 | `+0x20` to `+0x4F`; no registered member covers it (`0x006C0D50` registers the `0x80`-byte class at `0x006C0DA0`) |

### Light requests and shadow records

The structures below are the ones the mechanisms above use.

A light request (entry `+0x20`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8` |  | type: 1-5 directional kinds, 6 ambient, 7 the character's own list |
| `+0x01` | `u8` | priority |  |
| `+0x02` | `u8` |  | subtype (ambient colour form; 5 = multiplier) |
| `+0x03` | `u8` | scope |  |
| `+0x04` | `u8` |  | scope sub-kind |
| `+0x05` | `u8` |  | bit `0x10` no ambient mode; mask `0xE` matrix; `0x80` and up no light scale |
| `+0x07` | `u8` |  | bit `0x1` exclusive (not additive); bit `0x2` skip; mask `0xFC` class |
| `+0x08` | `u32` |  | target: id, handle or group mask |
| `+0x0C` | `f32` | range |  |
| `+0x10` | `f32[4]` | colour |  |
| `+0x20` | `...` |  | kind data (position, axis, cone, segment end) |

</details>

## Modding notes

- The cap is six directional lights per character after priority; a seventh never reaches the shader.
- An exclusive ambient silences every other ambient on that character only when it is the winner, the ambient with the
  highest priority and, at equal priority, the greatest strength¹. A subtype 5 ambient still
  multiplies the result².
- Group numbers wrap at 32: group 32 is bit `0x1` again.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003AD175`-`0x003AD1C6` |
| ² | `0x003AD4EF`-`0x003AD51F` |

</details>

## Related

- [CharacterRenderObject](character-render-object.md): slot 8 and the part records.
- [Character shader](../PhyreEngine/character-shader.md): what the pixel program does with the six
  lights.
- [Character render records](character-render-records.md): the record fields and promotion.
- [Character fades](character-fades.md): the instance fields that scale the ambient.
- [Character status visuals](character-status-visuals.md): the status lights.
- [Graphics settings](../Engine-Core/graphics-settings.md): `mMapChr*` and the shadow object.
- [Verb table](../Scripts-And-Script-Commands/verb-table.md): the light-group and shadow verbs.
