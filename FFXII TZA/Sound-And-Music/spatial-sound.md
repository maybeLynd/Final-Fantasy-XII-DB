[Home](../../README.md) / [Sound and music](README.md) / Spatial sound

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Spatial sound: the listener, the shapes a sound source can take, and how distance and shape set its volume and direction | system | Sound and music | Sound effects and voices | How a placed sound is heard: the five sound-source classes and the three the game builds, where the listener stands and faces, how each shape finds its nearest point and whether it is in range, the shared distance-to-volume and direction formula with the shipped linear curve, the distance values a sound can read, how map, character and moving sounds become sources, and the 32-millisecond pass that updates them. | 0x007BBFB0, 0x02EADE08, 0x007EF630, 0x00362850, 0x007F0320, 0x007F25E0, 0x002DE800, 0x007A5E50 |

## What the player sees

- A waterfall or machine gets louder as the party approaches and sounds from its side of the screen.
- Ambient loops play the same everywhere in an area.
- Sounds are heard from a point near the party leader, pulled a little toward the camera, facing where the camera
  looks, unless a script moves the microphone to a set point or to the camera.

## How it works

### The source classes

Every placed sound is a source object of the driver's `SQEX::Sd::Lay` layer. The factory `0x007BBFB0` builds one by the
record's type dword `+0x00`:

| Type | Class | Built by the game |
|---:|---|---|
| 1 | `DynamicSound` | yes: a moving source |
| 2 | `AmbientSound` | yes: no position |
| 3 | `DirectionSound` | no |
| 4 | `PointSound` | no |
| 5 | `PolygonSound` | yes: an outline of points |

The only record builder `0x00221940` handles types 1, 2, 4 and 5¹, and the only writer of the type,
`0x002DE800`, never stores 3 or 4, so `PointSound` and `DirectionSound` are never built. Each class overrides two
computations of the base `SoundSourceObject`: slot 34 finds where the source is and whether it is in range, and slot 35
works out how it sounds from the listener.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002219BF`-`0x002219E0` |

</details>

`0x007BBFB0(out, record, a, b)` first clears the handle at `out`. Under the lock `0x02EADEB0` it takes a block from the
pool with `0x007DF750(0x02EADE30)`; with no block it writes the text "[sead][!!error!!]sound heap empty. could not create
sound object" to the debugger (`OutputDebugStringA`) and to `0x007A5570(2, text)` and answers -1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BBFD5`-`0x007BC06F` |

</details>

Under the lock again it takes a list node with `0x007B5580(0x02EADE80, index, 0)`. A negative answer writes
"[sead][!!error!!]using list full. could not create sound object" the same way, gives the block back with
`0x007DF8D0(0x02EADE30, block)` and answers -1¹. Otherwise it raises the serial `0x02EADE24` and
fills the handle: 7 in the byte `+0`, the node's index in the word `+2` and the serial in the dword `+4`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BC074`-`0x007BC119` |
| ² | `0x007BC11E`-`0x007BC150` |

</details>

It builds the object in the block by the type: 1 `0x007F0FD0`, 4 `0x007F1760`, 2 `0x007F1C50`, 3 `0x007F1D40` and 5 `0x007F1FB0`¹. It then calls the object's slot 7 with (object, a copy of the handle, record, a, b)². When that answers 0 or more it stores the object at the node's `+0x20`, under the lock, when
the index is 0 or more and below the capacity `0x02EADE88` and bit `0x1` of the node's byte `+0x1C` is set; the nodes
are `0x28` bytes each. It answers 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BC15B`-`0x007BC1A2` |
| ² | `0x007BC1AF`-`0x007BC1CD` |
| ³ | `0x007BC1D4`-`0x007BC211` |

</details>

Any other type, a builder that answers 0 and a negative answer from slot 7 all end the same way: under the lock it
gives the node back with `0x007B2880(0x02EADE80, index)` and the block with `0x007DF8D0(0x02EADE30, block)`, clears the handle
at `out` and answers -1. No destructor is called on an object already built¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BC215`-`0x007BC24F` |

</details>

### The listener

The listener is one `0xA0`-byte object whose pointer is at `0x02EADE08`¹, built once by `0x007BB620`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BB610` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x00362850` places it each update. In the default microphone mode 0 it stands at the party's focus character, moved 0.3 of the way toward the camera in the horizontal plane only; the factor is `0x022CBB28`, set by `0x00362F70` from `0x0215EFD0` = 0.3 clamped to 0-1. Mode 1 puts it at a position a script stored, and mode 2 at the camera (The listener's place, below). | `0x002DE360` |
| 2 | Its front is the camera's target minus its eye, and its up is fixed at (0, 1, 0). | `0x003CBFA0`<br>`0x00211340` |
| 3 | Lay action 2, `0x007EF630`, stores them and builds the world-to-listener matrix with `0x007EF3B0`, the right-handed builder the game selects. | `0x002108CA` |

`0x007EF630` keeps the position with w = 1.0 at `+0x30` and the front and the up at `+0x40` and `+0x50`, each
normalised, `v / |v|`, with a refined `rsqrtps`¹; the matrix goes to `+0x60`. When the mode
`0x007A5AF0` reads from `0x02EACFF8` is 2 it builds with `0x007EF1E0` instead²; the start block
gives 1³, which `0x007A5B50` copies there⁴. It returns 0⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007EF68D`-`0x007EF741` |
| ² | `0x007EF746`-`0x007EF767` |
| ³ | `0x002108CA` |
| ⁴ | `0x007A5BAE` |
| ⁵ | `0x007EF771` |

</details>

`0x007EF100` builds the listener with identity axes. Lay action 1 sets it from a position and two direction vectors,
which `0x007EF790` normalises; actions 3 and 4 set it from a 4 x 4 matrix, inverted first by `0x007A5780` when the
action's byte `+0x08` is 0, and `0x007EF580` stores it. Each pass, `0x007EF8F0` (from `0x007BB670`) stores the listener's
movement since the last pass and keeps the new position.

`0x007BB620` takes the listener's `0xA0` bytes from `0x007AD460(0x10, 0xA0, 3)`, builds it with `0x007EF100` and keeps what
that answers at `0x02EADE08`; when the block cannot be taken it stores 0 there. It answers 0 either way¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BB624`-`0x007BB664` |

</details>

### Range and nearest point

| Class | Slot 34 |
|---|---|
| `AmbientSound` | always in range, at the listener (`0x007F1D10`) |
| `DynamicSound` | out of range and stopped when its range is 0 or less (`0x007F144E`-`0x007F1457`); otherwise in range while its distance is below the range |
| `PolygonSound` | finds the nearest point of its outline, below; out when the range is 0 or less or there are no points (`0x007F260E`, `0x007F261C`) |

`0x007F1D10(source)` stores 1.0 in the float `+0xDC`, 0 in the qword `+0xD0` and the dword `+0xD8`, and 1 in the byte
`+0xE0`, and answers 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F1D12`-`0x007F1D29` |

</details>

`DynamicSound` reads its range and settings once from the sound's bank record: range `+0x1C`, 30.0 in every shipped
sound¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F13EC` |

</details>

A source finds its bank when it is made¹. It takes the bank handle it was given, or else looks the bank up
by the sound id². It answers -1 when the id is -1, when no bank is found, or when the bank is marked for
release³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F0210` |
| ² | `0x007A4BB0` |
| ³ | `0x007F0244`-`0x007F02C7` |

</details>

A `PolygonSound` outline is drawn by its mode byte `+0x104`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F25E0` |

</details>

| Mode | Shape |
|---:|---|
| `0` | the nearest point |
| `1` | line segments |
| `2` | a triangle strip |
| `3` | a triangle fan |
| `4` | a triangle list |

For a triangle it drops the listener onto the triangle's plane; when that point is inside, the plane distance counts,
and otherwise the three edges are tried¹. Distances are full 3-D, through the lane mask
`(1, 1, 1, 0)` at `0x00D11570`. When the listener stands inside the nearest triangle, the sound has no direction².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F7440`, `0x007F7570` |
| ² | `0x007F20E0` |

</details>

`0x007F7440(a, b, p, out)` takes the edge `e = b - a` and `t = dot(p - a, e) / dot(e, e)`, both dot products through the
lane mask. It stores a when `dot(e, e)` is 0 or t is below 0, b when t is above 1.0, and `a + t * e` otherwise¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F7444`-`0x007F74D0` |

</details>

### Volume and direction

`0x007F0320(rel, range, inner, k, curve)` turns the source's position in listener space into a gain and a pan:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | With `d` the distance, the gain is 1 inside `inner`, and otherwise `(range - d) / (range - inner)`, floored at 0. A range of 0 or less gives gain 0 and skips step 2. An `inner` of 0 or less has no inner zone: the gain is then always `(range - d) / (range - inner)`. | `0x007F03AA`-`0x007F03E8`<br>`0x007F03AA`-`0x007F03AE`<br>`0x007F03B3`-`0x007F03C9` |
| 2 | The gain then goes through curve `curve` of the configuration file's `curv` chunk. The curve number is byte `+0x21` of the sound's bank record. When the lookup leaves the second qword of its result 0, the gain stays as it is. | `0x007ADC40`, `0x007AE260`<br>`0x007F043F`-`0x007F0444` |
| 3 | The pan is `atan2(x, -z) / pi`: 0 straight ahead, +0.5 to the right. That is mode 1 of `0x02EACFF8`, the game's; any other mode gives `atan2(x, z) / pi`. When `x` and `z` are both 0, the pan, the directionality and the vertical pan stay 0 and it returns.<br>• The arc tangent is the import `atan2f`, and `1 / pi` the float at `0x01CB51B4`. | `0x007F0482`-`0x007F0487`<br>`0x007A5AF0`<br>`0x007F0473`-`0x007F0493`<br>`0x007F045A`-`0x007F046D`<br>`0x007F048E`-`0x007F0493` |
| 4 | The directionality is `1 - (1 - t) * k`, with `t` the horizontal distance past `inner` as a share of the rest of the range, capped at the horizontal distance `h` as `h / c`, `c` being the float at `0x02EAD3F0`, only while `h` is not above `c`, and then held to 0-1. `c` is 1.0: the start block's `+0x24`, copied at `0x007A5BA2`. The vertical pan is always 0. | `0x007F0514`-`0x007F052A`<br>`0x007F052E`-`0x007F0544`<br>`0x0021089A`-`0x002108A7` |

`0x007F0320` writes the gain, the pan, the directionality and the vertical pan through its first four arguments; the
inputs above follow on the stack¹. In step 4, `t` is 0 when the horizontal distance
`h = sqrt(x^2 + z^2)` is not past `inner` or the range is not above `inner`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F0354`-`0x007F036F` |
| ² | `0x007F04CD`-`0x007F04EE` |

</details>

Step 2 runs for a gain of 1 as well. It builds a local from the handle at `0x02EAD3E0`¹, takes the object
`0x007ADCA0` answers for it and calls `0x007ADC40(object, result, curve)`, then releases the local with `0x001243B0`; when
the result's second qword is not 0 the gain becomes what `0x007AE260(result, gain)` answers².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A46E0` |
| ² | `0x007F03EA`-`0x007F0455` |

</details>

`AmbientSound` gets gain 1 and no direction¹. Each pass the tick `0x007F0820` sends the sound its own volume
ramp times the gain² and the pan and directionality³. It also sends three distance
values the sound's parameters can read: the distance, `distance / range` and the share past `inner`
(`zeroone_distance` and `zeroone_distance_rate` read the first two, `0x007E7090`). With directionality 0 every speaker
gets the same level, and with 1 the sound is fully directional ([Sound effects](sound-effects.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F1CE0` |
| ² | `0x007F0C49`-`0x007F0CA5` |
| ³ | `0x007F0D4E` |

</details>

`0x007E7090(object, out, name)` compares the name with four texts in turn (`strcmp`). `zeroone_slot0` gives the object's
dword `+0x60` and `zeroone_slot1` its dword `+0x64`. `zeroone_distance` gives the float that slot `+0xF8` of the sound
of the handle `+0x10`¹ answers, and `zeroone_distance_rate` the float of its slot `+0x100`. Each of the
four answers 0; any other name goes on to `0x007B0E90(out, name)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B44C0` |
| ² | `0x007E70A5`-`0x007E71A1` |

</details>

### From a request to a source

`0x002DE800(position, source record)` fills the descriptor block at `0x0215E710` from the record's shape byte `+9`:

| Shape | Source | Outline |
|---:|---|---|
| `0` | `PolygonSound` | an ellipse of 13 triangles with half-sizes `+0x30`, `+0x34`, turned by `+0x50`; a half-size of 0 or less counts as 0.1 here (`0x002DEAB0`-`0x002DEACA`) |
| `1` | `PolygonSound` | a rectangle of half-sizes `+0x30`, `+0x34` |
| `2` | `PolygonSound` | a line through the start of each of the record's segments and the end of the last (`0x002DE940`-`0x002DEA57`) |
| `3` | `AmbientSound` | no outline |
| `4` | `DynamicSound` | no outline; its range comes from the bank |

`0x002DE420` writes the outline for shapes 0 and 2, the ellipse, and 1, the rectangle; it writes nothing for any other
shape. The ellipse is the centre and 14 points round it, 15 in all, and the rectangle the centre and its four corners
with the first repeated, 6 in all¹. It takes the height, not the range, from record `+0x38`, or
200.0 with the outline lowered by 100 when that is 0 or less².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEA9A`-`0x002DEB00` |
| ² | `0x0215EF40` |

</details>

The starting volume is byte `+0x19` over 127 times the weather slot's percentage over 100¹.
`0x00221940` gives it to `0x007A81F0(slot + 8, volume, 0, -1)` for every block type, with no test of the slot². The sources come from three places:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00221C11`-`0x00221C42` |
| ² | `0x00221C11`-`0x00221C46` |

</details>

- **Map emitters** (`0x003638B0`, [Map sounds](map-sounds.md)): the 456 map packs' emitters use shape 0 1,364 times,
  1 108 times, 2 400 times and 3 454 times, and shape 4 never.
- **Character sounds** (`0x0046C8F0`, `0x0046CC70`, [Animation sounds](animation-sounds.md)): an ellipse of half-size 0.1
  from the template at `0x022CBAB0`¹, in effect a point.
- **Moving sounds**: `0x00332C40` and `0x003B99D0` force shape 4², keeping
  bit `0x80` of the request's byte `+9`: the byte becomes 4, or `0x84` when that bit was set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00362F70` |
| ² | `0x00332E30`-`0x00332E38`, `0x003B9B6C`-`0x003B9B74` |

</details>

The template copy `0x003617B0` fills a request from the character template at `0x022CBAB0` for `0x00332C40`, `0x003B99D0`
and `0x0046C8F0`, with the map's sound volume `0x022CBA94` as byte `+0x19`; `0x003B99D0`, and `0x00332C40` for a sound it
starts with bit `0x20` of the element's byte `+9`, hold their volumes to 0-127 with `0x0046C8D0`¹. Without that bit `0x00332C40` starts its sound with the volume as it is².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00332EAA`-`0x00332EC3` |
| ² | `0x00332F16`-`0x00332F2F` |

</details>

`0x00361BF0` and `0x00361CF0` work out a pan byte and a volume for a point seen from the listener at `0x022CBB00`¹, and scale the volume by `0x022CBA94 / 127`. `0x00332FA0` stops every sound of an effect element's list that
still plays, through a 16-frame delayed stop², and empties the list: each handle and the count become 0,
also when the delayed-stop queue is full.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361810` |
| ² | `0x003B3EA0` |

</details>

`0x00361750` is the same template copy except for two floats: `0x003617B0` stores its fifth argument at
`+0x10` and its sixth at `+0x1C`, while `0x00361750` stores the float `0x022CBB24` at `+0x10` and its
reciprocal at `+0x1C`. The character sounds call it, `0x0046C8F0` at `0x0046CA4F` and `0x0046CC70` at
`0x0046CF71`; `0x0046C8F0` also calls `0x003617B0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046CB1D` |

</details>

`0x00332C40(element)` first decides whether the element may sound. With bit `0x4` of its byte `+9` set it takes the
`0x740`-byte entry of the word `+4` in the table at `[0x022C6F28]`: the answer is bit `0x10` of the entry's dword
`+0x284`, and 0 when the word is `0xFFFF`, when that dword is 0 or when `0x00237420(entry)` answers other than 0¹. With bit `0x8` set, an answer other than 0 from `0x003E7DE0()` also forbids it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00332C6D`-`0x00332CBC` |
| ² | `0x00332CBE`-`0x00332CCB` |

</details>

A forbidden element with bit `0x10` clear answers 1. With the bit set it calls `0x002DF0F0(handle, 0)` on the handle at
`+0x00`, clears the bit and answers bit `0x2` of the byte as 0 or 1¹. An allowed element gets
bit `0x10` set². With bit `0x20` it stores `0x003A1070(word +0x18)` at `+0x10`; for an answer of
-1 a handle that is not 0 is stopped with `0x003B3EA0(handle, 0x10)` and cleared with the counter `+0x16`, and for any
other answer a handle of 0 sets the counter to the period `+0x14`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00332F74`-`0x00332F94` |
| ² | `0x00332CD9`-`0x00332CE3` |
| ³ | `0x00332CE6`-`0x00332D1D` |

</details>

When `0x002DEE80(handle)` answers 0, an element without bit `0x2` answers 0. With the bit it raises the counter and
answers 1 while the counter is below the period; at the period it starts a new sound¹. Either
way on, the counter is cleared².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00332D21`-`0x00332D44` |
| ² | `0x00332D4C` |

</details>

The kind byte `+8` gives the position kept at `+0x20`. Kind 3 copies 16 bytes from `+0x30` of what
`0x003A8240(dword +0x0C, word +0x0A)` answers¹. Kinds 1 and 2 skip the copy when the dword
`+0x1C` is not -1 and `0x002E9B80` answers -1 for it; otherwise they take `0x003326C0(word +4)` and copy 16 bytes from
`+0x30` of what `0x00421E20(that, 0x100, 0, out)` fills². A null answer leaves the old position.
Any other kind has no position: when a sound starts it gets volume `0x7F` and pan `0x40`, and otherwise the call ends
with 1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00332D64`-`0x00332D79` |
| ² | `0x00332D86`-`0x00332DBE` |
| ³ | `0x00332E8B`-`0x00332E9D` |

</details>

For kinds 1 to 3, an answer other than 0 from `0x00181DD0()` takes a pan and a volume from `0x00361CF0`; an answer of 0
fills a request with `0x003617B0` and makes its byte `+9` 4, keeping only its bit `0x80`¹. While
bit `0x4` of the byte `+0x368` of the object at `0x02F97348` is set, the volume becomes `(int)(volume * [0x020926E8])`,
and the request's byte `+0x19` the same when there is a request².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00332DC3`-`0x00332E38` |
| ² | `0x00332E3B`-`0x00332E80` |

</details>

A new sound's handle comes from `0x003A0E50(dword +0x10, position, request)` or `0x003A0E20(dword +0x10, pan, volume)`
with bit `0x20`, both after `0x0046C8D0` on the volume, and from `0x002DEFA0` or `0x002DEF40` with the same arguments
without the bit¹. A sound that still plays gets `0x002DF120(handle, position)` and
`0x002DF150(handle, request byte +0x19)` when there is a request; without one it gets nothing unless `0x00181DD0()` now
answers 0, and then `0x002DEF20(handle, pan)` and `0x002DF150(handle, volume)`². Each of these ways
answers 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00332EAA`-`0x00332F2F` |
| ² | `0x00332F36`-`0x00332F6A` |

</details>

### The layer's pools

`0x007A5B50` starts the layer from the block `0x00210760` fills¹: one page, 128 sources and 512
actions.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002108AD`-`0x002108BD` |

</details>

| Pool | Built by | Holds |
|---|---|---|
| actions | `0x007BAC80` | 512 `0x50`-byte `Lay` actions at `0x02EADE00`, in two queues (`0x007BAB30`) |
| pages | `0x007BB6B0` | one `0x60`-byte `Lay::Page` (`0x007BB7E0`; `0x007BB830` destroys it) with a 128-handle list (`0x007BBD40`, `0x007BBC30`) |
| sources | `0x007BC400` | 128 blocks of `0x230` bytes, their list (`0x007BC2F0`) and two per-pass arrays at `0x02EADED8` and `0x02EADEE0` |

`0x007BC400(setup)` keeps the setup's qword `+0x08`, the layer's callback, at `0x02EADE28` and its dword `+0x00` at
`0x02EADE20`, and answers -1 for a count of 0 or less¹. It builds the blocks with
`0x007DF790(0x02EADE30, 0x230, count, 3, 0x10)` and the list with `0x007BC2F0(0x02EADE80, count)`, and answers the first
negative answer of the two². The arrays are `0x007AD550(8 * count, 3)` at `0x02EADED8` and
`0x007AD550(32 * count, 3)` at `0x02EADEE0`; it zeroes every entry of both, with no test of either pointer, and answers 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BC404`-`0x007BC41E` |
| ² | `0x007BC426`-`0x007BC461` |
| ³ | `0x007BC467`-`0x007BC4E6` |

</details>

The two action queues are `SQEX::Sd::FixedQueue<3, SQEX::Sd::Lay::ACTION*>` objects of `0x30` bytes at `0x02EADD70`
and `0x02EADDA0`. Their start-up initialisers `0x0016A180` and `0x0016A110` store the vtable `0x01CB5790` and clear the
rest. The vtable's one slot is the destructor `0x007BA990(queue, flags)`:

- it frees the entry array at `+0x08` when there is one: an array with a count before it (`[array - 8]` not 0)
  through the array's own slot 0 with argument 3¹, any other through `0x00210EB0` on
  `array - 8`²;
- it clears the qwords `+0x08`, `+0x10`, `+0x18`, `+0x20` and the dword `+0x2C`³ and stores
  the base vtable `0x01CB57A0` of `SQEX::Sd::SeadObject<3, 8>`⁴;
- with bit `0x1` of the flags set it frees the object through the driver's free⁵, unless
  bit `0x4` is set as well: then it calls `0x0016D6A0` with the size `0x30` instead, which does nothing
 ⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BA9B2`-`0x007BA9C1` |
| ² | `0x007BA9C5`-`0x007BA9C9` |
| ³ | `0x007BA9CE`-`0x007BA9E0` |
| ⁴ | `0x007BA9E3`-`0x007BA9EA` |
| ⁵ | `0x007AD450`, `0x007BA9FC` |
| ⁶ | `0x007BA9F6`-`0x007BAA14` |

</details>

The destructor follows the last function of libogg's `framing.c` in the image, `0x007BA970`, which ends at
`0x007BA98A`.

`0x007A5A00(page, out, ...)`, from the game's `0x00221940`, takes the page¹ and calls `0x007BBAB0`, which builds a
source through the factory `0x007BBFB0` and appends its handle to the page²; when the page is full it stops
the new sound over 0.1 s³. Lay action 0 runs slot 11 with 0 on every source of a page⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BB690` |
| ² | `0x007BB9A0` |
| ³ | `0x007BBB45` |
| ⁴ | `0x007BBB70` |

</details>

`0x00221940(object, slot, block, d)` first fills the object's qword `+0x20` when it is 0, with what
`0x00220CE0(0x00221710())` answers¹. The first argument it gives `0x007A5A00` is the address `0x34`
past what `0x00210B30()` answers². The others are the slot's `+8`, or 0 for a null slot, the
creation record, the slot and d³. A block type, the dword `+0x18`, other than 1, 2, 4 and 5
builds no source and goes straight to the volume call of the last step⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00221965`-`0x0022199B` |
| ² | `0x0022199F`-`0x002219A7` |
| ³ | `0x00221AA6`-`0x00221AC1` |
| ⁴ | `0x002219BF`-`0x002219E0` |

</details>

Every creation record holds the type in the dword `+0x00`, the qword `+8` of the object's `+0x20` at `+0x08`, what
`0x002256A0(slot)` answers in the dword `+0x10` and -1 in the dword `+0x14`. Type 2 stores nothing more¹. Type 1 adds 0 in the dword `+0x18` and, after `0x007A5A00`, calls `0x007A8060(slot + 8, x, y, z)`
with the block's floats `+0x00`, `+0x04` and `+0x08`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00221B69`-`0x00221BA9` |
| ² | `0x00221BB0`-`0x00221C0C` |

</details>

Type 4 stores the block's floats `+0x10` and `+0x14` at `+0x18` and `+0x1C` and its position `+0x00`, `+0x04`, `+0x08`
at `+0x24`, `+0x28`, `+0x2C`, and clears the dword `+0x20`, the bytes `+0x30` and `+0x38` and the dword `+0x34`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00221ACB`-`0x00221B5F` |

</details>

Type 5 stores the block's floats `+0x10` and `+0x14` at `+0x18` and `+0x1C`, its byte `+0x1C` at the byte `+0x24`, its
dword `+0x20`, the number of points, at `+0x28` and its float `+0x830` at `+0xF0`; the dword `+0x20` and the bytes
`+0xEC` and `+0xF4` are 0¹. It zeroes 48 dwords from `+0x2C`, room for 16 points of three
floats, and copies the first three floats of each `0x10`-byte block entry from `+0x24` into them. The number of points
is not tested against 16².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002219E6`-`0x00221A70` |
| ² | `0x00221A20`-`0x00221AA4` |

</details>

The source classes are built over the shared base `0x007EF910` (`0x007EFA30` destroys it), which sits on the
`Lay::SoundObject` base `0x007F7360`¹: `DynamicSound` `0x007F0FD0`, `PointSound` `0x007F1760`, `AmbientSound`
`0x007F1C50` and `DirectionSound` `0x007F1D40`. `0x007EFEF0` gives a source's ramped volume times its `+0x78`, which
`0x007F0610` sets. `0x007F0610(source, v)` stores v in the float `+0x78` and 1 in the byte `+0xB0`, and answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F7380` |
| ² | `0x007F0610`-`0x007F061E` |

</details>

### The update pass

The `Lay` thread `0x007A5E50` runs a pass, sleeps 32 milliseconds (`Sleep(0x20)`, `0x007A5EEA`) and loops while the stop
flag `0x02EACFE9` is 0; it makes no pass when the flag is set on entry¹.
Each pass gives every step the time since the last pass in seconds, `(count - [0x02EACFF0]) / rate`, from `0x007AD630`
and `0x007AD670`, and keeps the new count at `0x02EACFF0`²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A5E54`-`0x007A5E5D`, `0x007A5EF0`-`0x007A5EF9` |
| ² | `0x007A5E80`-`0x007A5EC1` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It applies the queued actions and the listener's movement, at `0x007A5EC8` and `0x007A5ED0`. | `0x007BAEC0`<br>`0x007BB670` |
| 2 | It runs `0x007BB780` on the pages. | `0x007A5ED8` |
| 3 | It runs every source's slot 34; a source out of range for good is stopped. | `0x007EFB60` |
| 4 | It runs every source's tick, which starts, stops and updates its sound. | `0x007F0820` |

Steps 3 and 4 are the source pass `0x007BC4F0`¹. Between them it collects every source whose slot 6
answers true, whose `+0xE0` is set and `+0xE1` clear and that is not in state 2 or 3, into a 32-byte record each²; it hands
them to the layer's callback (`0x02EADE28`, a `SoundObjectManagerCallback` that `0x007A5AA0` forwards to the object at
`0x02EACFA0`) and stores each answer back in its source (`0x007EFB20`, `+0xD0`-`+0xF8`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A5EE0` |
| ² | `0x02EADEE0` |

</details>

`0x007EFB60(source, fade)` stores 3 in the source's state `+0x20`¹, builds a local with
`0x007A46E0(local, handle +0x30)` and calls `0x007A84A0(local, fade, -1)`². It then calls
`0x007AD440(source, fade)`, releases the local with `0x001243B0` and answers what `0x007AD440` answered³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007EFB81` |
| ² | `0x007EFB95`-`0x007EFBA1` |
| ³ | `0x007EFBA6`-`0x007EFBBD` |

</details>

`0x007EFB20(source, record)` copies six dwords of the record into the source: `+0x0C` to `+0xF0`, `+0x18` to `+0xF4`,
`+0x1C` to `+0xF8`, `+0x00` to `+0xD0`, `+0x04` to `+0xD4` and `+0x08` to `+0xD8`. It answers 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007EFB20`-`0x007EFB57` |

</details>

After the ticks it frees the sources in state 5. `0x007BB780`, step 2, runs `0x007BBD60` on every page, which drops the
handles of sources that have ended; it runs before the source pass¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A5ED8`, `0x007A5EE0` |

</details>

Only `DynamicSound` moves: action 8 from `0x00332C40` sets its new position¹ on each call that finds its
sound playing, when the element's kind byte `+8` is 1, 2 or 3 and `0x00181DD0()` answered 0².
Its Doppler step (speed of sound 340.29, `0x01CB9B30`) needs bank record `+0x48`, which is 0 in every shipped sound, and its
low-pass stays at 1.0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F1310` |
| ² | `0x00332F36`-`0x00332F40` |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| | |
|---|---|
| distance curve | `sead.win.config` holds one curve, linear from (0, 0) to (1, 1); every sound's curve number is 0 |
| so the distance gain | `(range - d) / (range - inner)` |
| `DynamicSound` | range 30.0, inner 0, directionality factor 0, no Doppler, in all 13,150 sound records |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

### The request block

`0x002DE800` builds every placed-sound request in the block at `0x0215E710`, which `0x002DE360` (from `0x003692D0`) resets.
`0x002DEFA0`¹ and `0x002DF460`² pass the block's address on, through `0x001DBE00` and `0x001DC190`,
to the record builder `0x00221940`, its only reader. Every field is 0 in the file (the zero-filled tail of `.data`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEFDF` |
| ² | `0x002DF49F` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x0215E714`, `0x0215E718` | `f32`, `f32` | 0 | `+0x04`, `+0x08`: the position's y and z | `0x002DE360`, 0 (`0x002DE3A2`, `0x002DE3AC`); `0x002DE800`, the caller's position (`0x002DE872`, `0x002DE87F`) | `0x00221940` (`0x00221B45`, `0x00221B37`, `0x00221C03`, `0x00221BFA`) |
| `0x0215E720` | `f32` | 0 | `+0x10`: the range | `0x002DE360`, 20.0 (`0x002DE376`); `0x002DE800`, record `+0x10` (`0x002DE88C`) | `0x00221940` (`0x00221A3F`, `0x00221B0A`) |
| `0x0215E724` | `f32` | 0 | `+0x14`: the value passed beside the range into the source's creation record (`0x00221A68`, `0x00221B3F`) | `0x002DE360`, 0 (`0x002DE38C`); `0x002DE800`, 0 (`0x002DE894`), or for shape 2 the first float of record `+0x30` (`0x002DE90C`) | `0x00221940` (`0x00221A4A`, `0x00221B13`) |
| `0x0215E728` | `i32` | 0 | `+0x18`: the source type (see The source classes): 5 for shapes 0-2, 2 for shape 3, 1 for shape 4, and the shape byte itself for any other shape | `0x002DE800` (`0x002DE85B`, `0x002DE8C7`, `0x002DE8D2`, `0x002DEB14`) | `0x00221940` (`0x002219BF`) |
| `0x0215E72C` | `i32` | 0 | `+0x1C`: the outline mode a `PolygonSound` keeps at `+0x104`: 1, line segments, for shape 2; 3, a triangle fan, for shapes 0 and 1 | `0x002DE360`, 0 (`0x002DE3B3`); `0x002DE800` (`0x002DEA4D`, `0x002DEB0A`) | `0x00221940`, as a byte (`0x00221A5F`) |
| `0x0215E730` | `i32` | 0 | `+0x20`: the outline's point count: 15 for the ellipse, 6 for the rectangle, the record's points plus one for a line | `0x002DE800` (`0x002DEB00`, `0x002DEA9F`, `0x002DEA57`) | `0x00221940` (`0x00221A47`) |
| `0x0215E734`, `0x0215E744`, `0x0215E754`, `0x0215E764`, `0x0215E774`, `0x0215E784` | `f32[4]` each | 0 | `+0x24` on: the outline's points, 16 bytes each (x, y, z, 1.0); these six are the rectangle's | `0x002DE420`: the rectangle (`0x002DE56B`-`0x002DE61B`) and the ellipse, through the address `0x0215E734` (`0x002DE733`); `0x002DE800`: a line's points (`0x002DE940`-`0x002DE9E6`, `0x002DEA18`-`0x002DEA44`) | `0x00221940`, x, y and z of each point (`0x00221A80`-`0x00221A99`) |
| `0x0215EF38` | `i32` | 0 | `+0x828`: the record's percentage byte for the current weather slot, record `+0x0C` plus the slot from `0x00265920` minus 1: `[0x0215EF38] = (u8)[record + 0x0C + 0x00265920() - 1]` (`0x002DE831`-`0x002DE843`) | `0x002DE800` (`0x002DE843`) | `0x00221940`, the starting volume (`0x00221C1D`) |
| `0x0215EF3C` | `i32` | 0 | `+0x82C`: the record's volume byte `+0x19` | `0x002DE800` (`0x002DE84E`) | `0x00221940`, the starting volume (`0x00221C11`) |
| `0x0215EF4C` | `u8` | 0 | `+0x83C`: a byte the reset clears; nothing reads it | `0x002DE360`, 0 (`0x002DE3BF`) | no instruction |

Besides the fields above, `0x002DE360` clears the qword `0x0215E710`, the dwords `0x0215EFD8` and `0x0215EF48` and the byte
`0x0215EF4D`, stores -1 in the dword `0x0215EF44` and 1 in the byte `0x0215EF4E`, and calls `0x001DC040(4, 0xF, 0, 0)` and
`0x003E9B10()`¹. It also resets the 16 eight-byte entries from `0x0215EF50`: the word `+0` to 0,
the byte `+2` to the entry's index, the word `+4` to `0xFFFF` and the word `+6` to 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DE3A2`-`0x002DE40F` |
| ² | `0x002DE3D0`-`0x002DE3F7` |

</details>

### The character-sound template

`0x00362F70` fills the request template at `0x022CBAB0` and the listener-side constants once; the template copies
`0x00361750`¹, `0x003617B0`², `0x00361BF0`³ and
`0x00361CF0`⁴ read the whole template, `+0x00`-`+0x3F`, in four 16-byte loads, and nothing else
reads it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361750`-`0x00361782` |
| ² | `0x003617B0`-`0x003617DA` |
| ³ | `0x00361C0B`-`0x00361C5B` |
| ⁴ | `0x00361D0B`-`0x00361D3C` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x022CBAB8` | `u8[8]` | 0 | template `+0x08`-`+0x0F`, zeroed (`0x00363078`) and then overwritten by the stores below | `0x00362F70` | the four template copies |
| `0x022CBAB9` | `u8` | 0 | template `+0x09`, the shape: bit `0x80` cleared, so shape 0, the ellipse | `0x00362F70` (`0x0036307F`) | `0x00362F70` (the same `and`); the four template copies |
| `0x022CBABA` | `u32` | 0 | template `+0x0A`-`+0x0D`: `0x7F`, 0, 100, 100 | `0x00362F70` (`0x003630DD`) | the four template copies |
| `0x022CBABE` | `u8` | 0 | template `+0x0E`: 100 | `0x00362F70` (`0x003630C1`) | the four template copies |
| `0x022CBAC0` | `f32` | 0 | template `+0x10`: the range, 20.0 | `0x00362F70` (`0x0036308D`, `0x003630EE`) | the four template copies |
| `0x022CBAC8` | `u8[8]` | 0 | template `+0x18`-`+0x1F`: zeroed, then `+0x1B` and `+0x1C` stored below | `0x00362F70` (`0x00363086`) | the four template copies |
| `0x022CBACB` | `u8` | 0 | template `+0x1B`: 100, the pan width `0x00361810` scales (`0x00361891`) | `0x00362F70` (`0x003630E7`) | the four template copies |
| `0x022CBACC` | `f32` | 0 | template `+0x1C`: 0.05 | `0x00362F70` (`0x003630C7`) | the four template copies |
| `0x022CBAD0`, `0x022CBAD8`, `0x022CBAE0`, `0x022CBAE8` | `u8[8]` each | 0 | template `+0x20`-`+0x3F`: 0, so the half-sizes `+0x30` and `+0x34` are 0 and `0x002DE800` raises them to 0.1 (`0x002DEAB8`-`0x002DEACA`) | `0x00362F70` (`0x0036309B`, `0x003630A2`, `0x003630A9`, `0x003630B0`) | the four template copies |
| `0x022CBAA4` | `u8` | 0 | 6: the step by which `0x00361810` moves a request's behind-the-listener amount `+0x2C` toward 64 (behind) or 0, in the range 0-64 (`0x00361B45`-`0x00361B78`) | `0x00362F70` (`0x0036315B`) | `0x00361810` (`0x00361B45`) |
| `0x022CBAA8` | `i32` | 0 | 44: the volume factor at full behind, `(4096 + (44 - 64) x amount) / 4096`, so 2816/4096 at 64 (`0x00361B6F`-`0x00361B90`) | `0x00362F70` (`0x00363165`) | `0x00361810` (`0x00361B6F`) |
| `0x022CBB2C` | `u8` | 0 | 150: the percentage applied to a request's pan width `+0x1B` (`0x003618D4`-`0x003618EB`) | `0x00362F70` (`0x00363102`) | `0x00361810` (`0x00361868`) |

While `0x002DEBF0` answers 2 (the dword `0x0215EF48`), `0x00361810` uses 100 instead of `0x022CBB2C` and skips the
behind-the-listener amount `+0x2C`, and that is the only case in which it reverses the pan of a sound behind
(`0x00361858`-`0x00361866`, `0x00361B1E`-`0x00361B43`; [Map sounds](map-sounds.md)).

### The listener's place

`0x00362850` keeps the game-side listener at `0x022CBB00` as four floats, x, y, z and 1.0, and its facing at `0x022CBA8C`.
The microphone mode `0x022CBA9A` (`set_microphone_pos`, `0x00363B00`) picks where they come from¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003629DF`-`0x00362A9A` |

</details>

| Mode | Place | Facing |
|---|---|---|
| 0 | the party's focus character (`0x003588B0`, `0x00265020`), moved toward the camera in the horizontal plane as The listener describes (`0x003628B2`-`0x003629D7`) | `atan2` of the character's offset from the camera, x over z (`0x00362918`-`0x00362925`); kept when the two are at one point |
| 1 | the position `set_microphone_pos` stored at `0x022CBB10`, copied whole (`0x00362A83`-`0x00362A9A`) | its value `0x022CBAAC` (`0x00362A8A`-`0x00362A92`) |
| 2 | the camera's position, the fourth row of the camera matrix `0x02AEDEF0` (`0x00202C70`, `0x00362A00`-`0x00362A4A`) | from the third float of the matrix's first and third rows, `+0x08` and `+0x28`: both negated, through `0x00861F74`, the answer negated and wrapped (`0x00362A22`-`0x00362A79`) |

In mode 0 the character is the object `0x003588B0(0x003590D0())` gives; without one the place is not written¹. `0x00203080` gives the vector between the two positions and its y is set to 0. The byte
`0x022CBA9B` picks the offset: 0 gives `x * [0x022CBB28]` and `z * [0x022CBB28]`; 1 runs `0x00202DE0` on the vector first and
then does the same; any other value uses the vector as it is². After the place, `0x00362850` runs
`0x00362C60` and `0x00362D20`, then `0x002DF560(0x022CBB00, facing)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00362886`-`0x00362895` |
| ² | `0x0036292D`-`0x003629A2` |
| ³ | `0x00362AA2`-`0x00362ABB` |

</details>

The emitter walk and the reverb step need the bound list `0x022CBAF8`, the block `0x022CBAF0` and the byte `0x022CBA90` all
set; without one of them the update ends there¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00362AC0`-`0x00362AE5` |

</details>

In mode 1 and mode 2 the mode 0 result is overwritten. `0x00362F70` starts both at (0, 0, 0, 1.0) and 0. The place is
read through its address by `0x003631B0`, which runs the map's emitters from it ([Map sounds](map-sounds.md)), by the
pan and volume step `0x00361810`, and by the two calls that hand it to the driver: `0x002DF560` each update and
`0x002DF2C0` when the map sound starts, through `0x001DC390` and `0x00211340`, and `0x001DC000` and `0x00210F60`.

`0x002DF2C0(place, facing)` and `0x002DF560(place, facing)` do nothing while `0x003603C0()` answers other than 0¹. Otherwise each takes the front from `0x003CBFA0(0x02AED560, out)`, adds a
fourth float of 1.0 and calls `0x001DC000(place, front, facing)` or `0x001DC390(place, front, facing)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF2E0`-`0x002DF2E7`, `0x002DF580`-`0x002DF587` |
| ² | `0x002DF2E9`-`0x002DF337`, `0x002DF589`-`0x002DF5D7` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x022CBB04` | `f32` | 0 | the listener's y: the focus character's own y in mode 0, with no offset | `0x00362850`: mode 0 (`0x003629BF`), mode 2 (`0x00362A1A`), mode 1 with the 16-byte copy (`0x00362A9A`); `0x00362F70`, 0 with the 16-byte store (`0x00362FCC`) | through the address `0x022CBB00`: `0x00361810` (`0x00361883`), from `0x00361BF0` (`0x00361CA6`), `0x00361CF0` (`0x00361DA3`) and `0x003631B0` (`0x00363320`); `0x003631B0` (`0x0036327D`, 16 bytes) and its shape tests `0x00362230` (`0x00362390`; `0x00363FD0` at `0x00363FE4`), `0x003623C0` (`0x00362414`, `0x003626B6`) and `0x00361DE0` (`0x00361E1B`, `0x00362138`), each 16 bytes, from `0x00362850` (`0x00362B76`, `0x00362BB7`); `0x00211340` (`0x002113A7`), from `0x00362850` through `0x002DF560` (`0x00362ABB`); `0x00210F60` (`0x00210FC7`), from `0x00362F70` through `0x002DF2C0` (`0x0036314C`) |
| `0x022CBB08` | `f32` | 0 | the listener's z | `0x00362850`: mode 0 (`0x003629D7`), mode 2 (`0x00362A3B`), mode 1 with the 16-byte copy (`0x00362A9A`); `0x00362F70`, 0 with the 16-byte store (`0x00362FCC`) | `0x00362850`, which hands x and z to the emitter lookup `0x00362E50` (`0x00362B4E`); through the address `0x022CBB00`: `0x00361810` (`0x003618BB`), from `0x00361BF0` (`0x00361CA6`), `0x00361CF0` (`0x00361DA3`) and `0x003631B0` (`0x00363320`); `0x003631B0` (`0x0036327D`, 16 bytes) and its shape tests `0x00362230` (`0x00362390`; `0x00363FD0` at `0x00363FE4`), `0x003623C0` (`0x00362414`, `0x003626B6`) and `0x00361DE0` (`0x00361E1B`, `0x00362138`), each 16 bytes, from `0x00362850` (`0x00362B76`, `0x00362BB7`); `0x00211340` (`0x002113A2`), from `0x00362850` through `0x002DF560` (`0x00362ABB`); `0x00210F60` (`0x00210FC2`), from `0x00362F70` through `0x002DF2C0` (`0x0036314C`) |
| `0x022CBB0C` | `f32` | 0 | the listener's fourth float: 1.0, or in mode 1 the fourth float of the stored position | `0x00362850`, 1.0: mode 0 (`0x003629B5`), mode 2 (`0x00362A4A`); mode 1 with the 16-byte copy (`0x00362A9A`); `0x00362F70`, 1.0 with the 16-byte store (`0x00362FCC`) | through the address `0x022CBB00`, only as part of 16-byte loads: `0x003631B0` (`0x0036327D`), `0x00362230` (`0x00362390`), `0x00363FD0` (`0x00363FE4`), `0x003623C0` (`0x00362414`, `0x003626B6`), `0x00361DE0` (`0x00361E1B`, `0x00362138`) |
| `0x022CBA8C` | `f32` | 0 | the listener's facing, in radians: `0x00361810` subtracts it from the direction of a sound to get the sound's pan (`0x003619C6`-`0x00361A25`) | `0x00362850`: mode 0 (`0x00362925`), mode 2 (`0x00362A79`), mode 1 (`0x00362A92`); `0x00362F70`, 0 (`0x00362FC6`) | `0x00361BF0` (`0x00361C76`), `0x00361CF0` (`0x00361D7E`) and `0x003631B0` (`0x003632EB`), which pass it to `0x00361810` (`0x003619D0`); `0x00362850` (`0x00362AAC`) and `0x00362F70` (`0x0036310E`), which pass it to `0x002DF560` and `0x002DF2C0`, where `0x00211340` and `0x00210F60` overwrite that argument unread (`0x002113A2`, `0x00210FC2`) |

No other instruction reaches these four. The music track slots `0x022CB9F0`-`0x022CBA63` ([music](music.md)) and the
cutscene skip masks `0x022CB9C0` and `0x022CB9D8`, `u32[5]` each, `0x18` bytes apart¹, are the indexed tables below them.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003604D0`, `0x003605A0`, `0x00360710`, `0x00360980`, `0x00360A50` |

</details>

### The layer's pools

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EADDF8` | `i32` | 0 | the `Lay` action count, 512 | `0x007BAC80` (`0x007BAC94`) | no instruction |
| `0x02EADE10` | `i32` | 0 | the page count, 1 | `0x007BB6B0` (`0x007BB6BC`) | `0x007BB690`, which bounds a page number (`0x007BB694`); `0x007BB6B0` (`0x007BB6F5`, `0x007BB760`); `0x007BB780` (`0x007BB78D`, `0x007BB7B9`) |
| `0x02EADE18` | `void*` | 0 | the table of page pointers | `0x007BB6B0` (`0x007BB6EE`) | `0x007BB690` (`0x007BB69C`); `0x007BB6B0` (`0x007BB746`); `0x007BB780` (`0x007BB7A0`) |
| `0x02EADE20` | `i32` | 0 | the source count, 128 | `0x007BC400` (`0x007BC412`) | `0x007BC400` (`0x007BC44D`, `0x007BC467`, `0x007BC47C`, `0x007BC4A2`, `0x007BC4DE`) |
| `0x02EADE24` | `i32` | 0 | the last serial given to a source; each new source's handle takes the next | `0x007BBFB0` (`0x007BC135`) | `0x007BBFB0` (`0x007BC11E`) |

The `Lay` free-action queue `0x02EADD70` and the source list `0x02EADE80` have the layouts `DriverQueue` and
`ObjectList` of [Sound driver objects](sound-driver-objects.md); "through the address" names the helpers a function
hands the object to. `0x007BAC80` puts the 512 actions on the free-action queue, `0x007BAD60` takes one, and the `Lay`
runner `0x007BAEC0` gives each back after running it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BB4FD`-`0x007BB53F` |

</details>

`0x007BAB30(queue, n)` first frees the old cells as the queue's destructor does and clears `+0x08`, `+0x10`, `+0x18`,
`+0x20` and `+0x2C`¹. For an n of 0 it answers `0xF0000000` and stops².
Otherwise it stores n at `+0x28` and takes `0x18 * n + 8` bytes from `0x007AD460(8, size, 3)`: n in the first qword,
then the cells, each with the vtable `0x01CB57D8` and two zeroed qwords³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BAB45`-`0x007BAB7C` |
| ² | `0x007BAB7F`-`0x007BAB83` |
| ³ | `0x007BABA0`-`0x007BAC13` |

</details>

The cells' address goes to `+0x08` and `+0x10`, each cell's `+0x10` is pointed at the next cell, the last keeping 0,
and `+0x18`, `+0x20` and `+0x2C` are cleared again; it answers 0¹. When the block cannot be
taken the two pointers are 0 and the chaining loop still runs, with no test.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BAC1F`-`0x007BAC6B` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EADD78` | `void*` | 0 | Lay free-action queue `+0x08`, the cells, 512 of them | `0x0016A180` (`0x0016A1A4`); `0x008B8F40`, 0 after freeing them (`0x008B8F91`); through the address: `0x007BAB30` (`0x007BAB6C`, `0x007BAC22`), from `0x007BAC80` (`0x007BACC7`) | `0x008B8F40`, which frees them at exit (`0x008B8F44`); through the address: `0x007BAB30`, which frees the old cells and chains the new ones (`0x007BAB45`, `0x007BAC40`) |
| `0x02EADD98` | `i32` | 0 | Lay free-action queue `+0x28`, capacity: 512 cells | `0x0016A180`, 0 with `+0x2C` (`0x0016A19D`); through the address: `0x007BAB30` (`0x007BABA0`), from `0x007BAC80` (`0x007BACC7`) | no instruction |
| `0x02EADD80` | `void*` | 0 | Lay free-action queue `+0x10`, first free cell | `0x0016A180` (`0x0016A1A4`); `0x007BAC80` (`0x007BACFB`); `0x007BAD60` (`0x007BAE28`); `0x007BAEC0` (`0x007BB50D`); `0x008B8F40` (`0x008B8F91`); through the address: `0x007BAB30` (from `0x007BAC80`) | `0x007BAC80` (`0x007BACE8`, `0x007BAD34`); `0x007BAD60` (`0x007BAE15`); `0x007BAEC0` (`0x007BB4FD`) |
| `0x02EADD88` | `void*` | 0 | Lay free-action queue `+0x18`, first queued cell | `0x0016A180` (`0x0016A1AC`); `0x007BAC80` (`0x007BAD13`); `0x007BAD60` (`0x007BAE0E`); `0x007BAEC0` (`0x007BB525`); `0x008B8F40` (`0x008B8FA0`); through the address: `0x007BAB30` (from `0x007BAC80`) | `0x007BAC80` (`0x007BAD0A`); `0x007BAD60` (`0x007BAD8B`); `0x007BAEC0` (`0x007BB51C`) |
| `0x02EADD90` | `void*` | 0 | Lay free-action queue `+0x20`, last queued cell | `0x0016A180` (`0x0016A1AC`); `0x007BAC80` (`0x007BAD2D`); `0x007BAEC0` (`0x007BB53F`); `0x008B8F40` (`0x008B8FA0`); through the address: `0x007BAB30` (from `0x007BAC80`) | `0x007BAC80` (`0x007BAD1C`); `0x007BAEC0` (`0x007BB52E`) |
| `0x02EADD9C` | `i32` | 0 | Lay free-action queue `+0x2C`, cells queued | `0x0016A180` (`0x0016A19D`); `0x007BAC80` (`0x007BAD27`); `0x007BAD60` (`0x007BAE20`); `0x007BAEC0` (`0x007BB539`); `0x008B8F40` (`0x008B8F7D`); through the address: `0x007BAB30` (from `0x007BAC80`) | `0x007BAC80` (`0x007BAD27`); `0x007BAD60` (`0x007BAE20`); `0x007BAEC0` (`0x007BB539`) |
| `0x02EADE88` | `i32` | 0 | source list `+0x08`, capacity: the nodes the list holds | `0x0016A230` (`0x0016A24D`); through the address: `0x007BC2F0` with `0x007B6AA0` (from `0x007BC400`) | `0x007BBFB0` (`0x007BC1E5`); `0x007BC2B0` (`0x007BC2C1`); `0x007BC4F0` (`0x007BC777`); through the address: `0x007BC2F0` with `0x007B6AA0` (from `0x007BC400`); `0x007B2880` (from `0x007BBFB0` at `0x007BC22B`) |
| `0x02EADE8C` | `i32` | 0 | source list `+0x0C`, nodes in use | `0x0016A230` (`0x0016A24D`); `0x007BC4F0` (`0x007BC802`); `0x008B8FD0` (`0x008B900D`); through the address: `0x007B5580` (from `0x007BBFB0`); `0x007B2880` (from `0x007BBFB0`); `0x007BC2F0` with `0x007B6AA0` (from `0x007BC400`) | `0x007BC4F0` (`0x007BC802`); through the address: `0x007B5580` (from `0x007BBFB0`); `0x007B2880` (from `0x007BBFB0`) |
| `0x02EADE90` | `void*` | 0 | source list `+0x10`, the `DriverListNode` array | `0x0016A230` (`0x0016A254`); `0x008B8FD0` (`0x008B9021`); through the address: `0x007BC2F0` with `0x007B6AA0` (from `0x007BC400`) | `0x007BBFB0` (`0x007BC1ED`); `0x007BC2B0` (`0x007BC2CD`); `0x007BC4F0` (`0x007BC787`); `0x008B8FD0` (`0x008B8FD4`); through the address: `0x007B2880` (from `0x007BBFB0`); `0x007BC2F0` with `0x007B6AA0` (from `0x007BC400`) |
| `0x02EADE98` | `void*` | 0 | source list `+0x18`, first free node | `0x0016A230` (`0x0016A254`); `0x007BC4F0` (`0x007BC80B`); `0x008B8FD0` (`0x008B9021`); through the address: `0x007B5580` (from `0x007BBFB0`); `0x007B2880` (from `0x007BBFB0`); `0x007BC2F0` with `0x007B6AA0` (from `0x007BC400`) | `0x007BC4F0` (`0x007BC7E7`, `0x007BC7F2`); through the address: `0x007B5580` (from `0x007BBFB0`); `0x007B2880` (from `0x007BBFB0`) |
| `0x02EADEA0` | `void*` | 0 | source list `+0x20`, first node in use | `0x0016A230` (`0x0016A25C`); `0x007BC4F0` (`0x007BC7A6`); `0x008B8FD0` (`0x008B9030`); through the address: `0x007B5580` (from `0x007BBFB0`); `0x007B2880` (from `0x007BBFB0`); `0x007BC2F0` with `0x007B6AA0` (from `0x007BC400`) | `0x007BC4F0` (`0x007BC523`, `0x007BC6F8`); through the address: `0x007B5580` (from `0x007BBFB0`) |
| `0x02EADEA8` | `void*` | 0 | source list `+0x28`, last node in use | `0x0016A230` (`0x0016A25C`); `0x007BC4F0` (`0x007BC7C9`); `0x008B8FD0` (`0x008B9030`); through the address: `0x007B5580` (from `0x007BBFB0`); `0x007B2880` (from `0x007BBFB0`); `0x007BC2F0` with `0x007B6AA0` (from `0x007BC400`) | through the address: `0x007B5580` (from `0x007BBFB0`) |

No other instruction reaches these globals.

`0x008B8F40` stores the vtable `0x01CB5790` at `0x02EADD70` and frees the cells at `0x02EADD78`: when the qword before them is
not 0 it calls the first cell's slot 0 with 3, otherwise `0x00210EB0` on the address 8 below the cells. It then clears
`0x02EADD9C`, `0x02EADD78` and `0x02EADD80`, stores the base vtable `0x01CB57A0` at `0x02EADD70` and clears `0x02EADD88` and
`0x02EADD90`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008B8F44`-`0x008B8FA0` |

</details>

`0x008B8FD0` does the same for the source list: the vtable `0x01CB5818` at `0x02EADE80`, the array at `0x02EADE90` freed the
same way, `0x02EADE8C`, `0x02EADE90` and `0x02EADE98` cleared, the base vtable `0x01CB57A0` at `0x02EADE80`, and `0x02EADEA0` and
`0x02EADEA8` cleared¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008B8FD4`-`0x008B9030` |

</details>

</details>

## Modding notes

- A map emitter's range and shape decide where its sound is heard; a range of 0 or less is never heard.
- `0x002DE800` remaps only shapes 0-4; a shape byte of 5 or more reaches the factory as that type number.
- A non-linear distance curve needs a new `curv` element and a curve number in the sound's bank record.
- The listener's pull toward the camera is the float at `0x0215EFD0`.

## Related

- [Sound effects](sound-effects.md) - the play call and the pan mapping.
- [Map sounds](map-sounds.md) - the map emitters.
- [Animation sounds](animation-sounds.md) - character sounds.
- [Sound engine configuration](sound-engine-config.md) - the `curv` chunk.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 62 calls with 17 other topics</summary>

**Battle actions** (explained on [traps](../World-Areas-And-Travel/traps.md), [battle unit fields](../Characters-And-Objects/battle-unit-fields.md), [animation driven movement](../Movement-And-Pathfinding/animation-driven-movement.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x002F8060`](../World-Areas-And-Travel/traps.md) Battle unit: try trigger nearby authored field action (on traps)<br>[`0x00307300`](../Battle-Actions/area-of-effect.md) Battle: process action target (on area of effect)<br>[`0x00320E10`](../Battle-Actions/action-range.md) (on action range) |

**Damage and battle formulas** (explained on [spawn record fields](../Enemy-Spawning/spawn-record-fields.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x00384F40`](../Damage-And-Battle-Formulas/damage-formula.md) (on damage formula) |

**Gameplay** (explained on [bestiary](../Enemy-Spawning/bestiary.md), [battle locomotion](../Movement-And-Pathfinding/battle-locomotion.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x0031ADB0`](../Movement-And-Pathfinding/animation-driven-movement.md) (on animation driven movement)<br>[`0x00339630`](../Battle-Actions/action-phases.md) (on action phases) |

**Controls and input** (explained on [startup constants](../Engine-Core/startup-constants.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003692D0`](../Engine-Core/startup-constants.md) (on startup constants) | calls | [`0x0035F260`](../Controls-And-Input/controls.md) (on controls) |

**Movement and pathfinding** (explained on [mpk map pack](../World-Areas-And-Travel/mpk-map-pack.md), [bestiary](../Enemy-Spawning/bestiary.md), [heading speed to position delta](../Movement-And-Pathfinding/heading-speed-to-position-delta.md), [facing and steering](../Movement-And-Pathfinding/facing-and-steering.md), [world lock](../Scripts-And-Script-Commands/world-lock.md), [battle units](../Characters-And-Objects/battle-units.md), [navigation mesh and pathfinding](../Movement-And-Pathfinding/navigation-mesh-and-pathfinding.md), [party control modes](../Engine-Core/party-control-modes.md), [enemy spawning](../Enemy-Spawning/enemy-spawning.md), [party data](../Party/party-data.md), [force fight mode](../Engine-Core/force-fight-mode.md), [chocobos and airships](../World-Areas-And-Travel/chocobos-and-airships.md), [subsystem update flags](../Engine-Core/subsystem-update-flags.md), [party during scenes](../Scripts-And-Script-Commands/party-during-scenes.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00202C70`](../Graphics/skeleton-entries-and-bones.md) (on skeleton entries and bones) | is called by | [`0x00230790`](../Movement-And-Pathfinding/collision-mesh-movement.md) (on collision mesh movement)<br>[`0x00338490`](../Party/party-leader.md) Party follow: solve formation (on party leader) |
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x0024B6F0`](../Graphics/effect-file-loading.md) (on effect file loading)<br>[`0x002E45E0`](../Movement-And-Pathfinding/facing-and-steering.md) Movement: update steering toward target (on facing and steering)<br>[`0x002EBFA0`](../Scripts-And-Script-Commands/world-lock.md) (on world lock)<br>[`0x002EC2C0`](../Scripts-And-Script-Commands/world-lock.md) (on world lock)<br>[`0x00300310`](../Enemy-Spawning/spawn-record-fields.md) Battle unit: publish locomotion position (on spawn record fields)<br>[`0x00310920`](../Party/party-slots.md) (on party slots)<br>[`0x00311E20`](../Engine-Core/party-control-modes.md) (on party control modes)<br>[`0x00311F70`](../Enemy-Spawning/spawn-record-fields.md) (on spawn record fields)<br>[`0x00326BB0`](../Party/party-data.md) (on party data)<br>[`0x00336710`](../Movement-And-Pathfinding/battle-locomotion.md) Battle locomotion: build solver context (on battle locomotion)<br>[`0x00337C10`](../Movement-And-Pathfinding/battle-locomotion.md) (on battle locomotion)<br>[`0x00337D90`](../Random-Numbers/which-roll-uses-which-generator.md) (on which roll uses which generator) |
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is also called by | [`0x0033CA00`](../Status-Effects-And-KO/ko-and-game-over.md) (on ko and game over)<br>[`0x003B7E20`](../Scripts-And-Script-Commands/party-during-scenes.md) (on party during scenes)<br>[`0x003B7F40`](../Scripts-And-Script-Commands/party-during-scenes.md) (on party during scenes)<br>[`0x00505240`](../Scripts-And-Script-Commands/party-during-scenes.md) (on party during scenes) |

**Rewards: EXP, LP, gil and loot** (explained on [loot drops](../Rewards-EXP-Gil-And-Loot/loot-drops.md), [area flags navimapdata](../World-Areas-And-Travel/area-flags-navimapdata.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x002FB150`](../Rewards-EXP-Gil-And-Loot/loot-pickups.md) Loot: find overlapping pickup index (on loot pickups)<br>[`0x00312280`](../Rewards-EXP-Gil-And-Loot/exp-lp-and-level-ups.md) Battle unit: process defeat rewards and loot (on exp lp and level ups) |

**Saving, loading and settings** (explained on [script name bindings](../Scripts-And-Script-Commands/script-name-bindings.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265920`](../World-Areas-And-Travel/weather.md) (on weather) | calls | [`0x002EF2B0`](../Saving-Loading-And-Settings/save-data-fields.md) (on save data fields) |

**Scripts and script commands** (explained on [party verbs](../Scripts-And-Script-Commands/party-verbs.md), [facing and steering](../Movement-And-Pathfinding/facing-and-steering.md), [weather](../World-Areas-And-Travel/weather.md), [time stop and freeze](../Engine-Core/time-stop-and-freeze.md), [event scenes](../Scripts-And-Script-Commands/event-scenes.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x0033FD60`](../Scripts-And-Script-Commands/party-verbs.md) (on party verbs)<br>[`0x00344AF0`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00345180`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00345830`](../Battle-Actions/action-range.md) (on action range)<br>[`0x003461B0`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00346710`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00346D40`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00347170`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00347580`](../Battle-Actions/action-range.md) (on action range)<br>[`0x003478A0`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00347AB0`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00347FF0`](../Battle-Actions/action-range.md) (on action range) |
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is also called by | [`0x0034BE50`](../Battle-Actions/action-range.md) (on action range)<br>[`0x0034CC00`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00350DD0`](../Graphics/effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x003516E0`](../Graphics/effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x003562B0`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00357DE0`](../Battle-Actions/action-range.md) (on action range)<br>[`0x0050E060`](../Graphics/effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x0050F6E0`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00510040`](../Battle-Actions/action-range.md) (on action range)<br>[`0x00510080`](../Battle-Actions/action-range.md) (on action range)<br>[`0x005100C0`](../Battle-Actions/action-range.md) (on action range) |
| [`0x00265920`](../World-Areas-And-Travel/weather.md) (on weather) | is called by | [`0x00356250`](spatial-sound.md)<br>[`0x0050D360`](spatial-sound.md) |
| [`0x002DEBF0`](map-sounds.md) (on map sounds) | is called by | [`0x0050DA90`](spatial-sound.md) |
| [`0x00360710`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes) | is called by | [`0x0034ECF0`](../Scripts-And-Script-Commands/native-commands.md) (on native commands) |
| [`0x00360980`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes) | is called by | [`0x0034D3A0`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes) |
| [`0x00363B00`](../Scripts-And-Script-Commands/verb-table.md) (on verb table) | is called by | [`0x00340EF0`](spatial-sound.md) |

**Enemy spawning** (explained on [enemy spawning](../Enemy-Spawning/enemy-spawning.md), [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x00234AF0`](../Enemy-Spawning/enemy-spawning.md) (on enemy spawning)<br>[`0x00234DA0`](../Party/party-slots.md) Spawn: validate candidate distance to players (on party slots)<br>[`0x002350C0`](../Enemy-Spawning/enemy-spawning.md) Spawn lifecycle: check and retire by native range (on enemy spawning) |

**Enemy AI and gambits** (explained on [force fight mode](../Engine-Core/force-fight-mode.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003E7DE0`](../Enemy-AI-And-Gambits/enemy-ai.md) (on enemy ai) | is called by | [`0x00308610`](../Movement-And-Pathfinding/heading-speed-to-position-delta.md) Battle unit: update combat frame (on heading speed to position delta) |

**Sead** (explained on [sound driver objects](sound-driver-objects.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x007AD550`](sound-engine-config.md) (on sound engine config) | is called by | [`0x007A52E0`](sound-driver-objects.md) (on sound driver objects) |

</details>
