[Home](../../README.md) / [Sound and music](README.md) / Map sounds

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Map sounds: the per-map sound list, the sounds its scripts and emitters play, and the weather ambience | format | Sound and music | Sound effects and voices | The SPP1 map sound list carried in each map pack and in each cutscene's .snd pack: its header, id list and weather table, how binding it opens every listed sound bank, the two script verbs that play an entry by number, the map's sound emitters, the ambience picked per weather slot with its fades, what unbinding keeps, and the shipped lists with their id ranges. | 0x003635E0, 0x00363750, 0x00363E40, 0x00346260, 0x00346990, 0x003638B0, 0x00363B40, 0x002DF070, 0x022CBAF8 |

## What the player sees

- Each area has its own set of sound effects: doors, machinery, water, wildlife.
- A looping ambience plays in many areas and changes when the weather changes.
- Leaving an area unloads its sounds, except an ambience that the next area's weather table also names at the same
  place.

## Where it comes from

Each map pack (`.mpk`) carries its list in slot 10 and its `SeSep` sound-bank records in slot 0
([Map pack](../World-Areas-And-Travel/mpk-map-pack.md)); 545 packs have one. The one loose list,
`ps2data/sound/se/map/position_map/spp/env/env99.spp`, carries its bank after the list.

Each map pack carries a list of sound ids and the records of the sound banks they come from. Binding the pack's sound
opens every listed bank; scripts then play an entry by its number in the list, the map's emitters play entries at
their own positions, and the weather picks up to three entries as the ambience.

### Binding

When the map pack binds its sound, `0x003635E0(list, bank, handle)`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | unbinds the previous list; | `0x00363750` |
| 2 | takes the pack's bank, or `list + [list + 0x0C]` when the pack gives no bank; |   |
| 3 | opens every `SeSep` record in `[list + 0x08]` bytes through `0x002DF070` ([Sound banks](sound-banks.md)) and calls `0x002DEE90(-1)`, which returns at once because the load query answers 0 for a negative id ([Audio manager](audio-manager.md)); `0x002DEE90(-1)` runs three times, twice before the walk with the return stub `0x005C5230` between them and once after it; | `0x00363612`-`0x00363635` |
| 4 | frees the pack's bank block, only when the pack gave a bank; | `0x003697F0`<br>`0x0036363A`-`0x00363642` |
| 5 | keeps the handle at `0x022CBA88` and the list at `0x022CBAF8`, and resets the ambience volume to `0x7F`: the volume `0x022CBA94` and the fade's start and end volumes `0x022CBA98` and `0x022CBA99` become `0x7F`, its step `0x022CBA9C` 0 and its progress `0x022CBAA0` 1.0. | `0x00363657`-`0x0036368C` |

### Playing an entry

| Verb | Id | Body | Plays |
|---|---|---|---|
| `mapsoundplay(i)` | `0x2BA` | `0x00346260` | entry `i` through `0x002DF010` at pan `0x40`, volume `0x7F`, unless `0x00267310` answers non-zero for the actor |
| `mapsoundplay_2bb(i, pan, volume)` | `0x2BB` | `0x00346990` | entry `i` through `0x002DEF40` with the given pan and volume |

Both play nothing when no list is bound or `i` is at or past the count, compared unsigned¹.
`mapsoundplay` reads the skip byte of the calling actor's manager, actor byte `+0x15`, through `0x00267310`². Each verb writes the play call's result as its value through `0x0026B4E0`, or 0 when it
plays nothing³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00346291`, `0x003469D5` |
| ² | `0x00346296`-`0x003462A5` |
| ³ | `0x0034628A`, `0x003469CE`, `0x003462C9`, `0x00346A01` |

</details>

`0x002DF010(id)` answers 0 while `0x003603C0()` is not 0¹. Otherwise it ends in a jump to
`0x001DBDB0(flag, id, 0x40, 0x7F)`: the id goes with bit `0x80000000` cleared, and the flag is 1 for an id with that bit
clear and 0 for one with it set².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF018`-`0x002DF021` |
| ² | `0x002DF029`-`0x002DF048` |

</details>

### Emitters

The pack's `SP1` block holds the map's sound emitters. For each one, `0x003638B0` reads its first word as a list index
and plays the id at the emitter's position, `+0x20`-`+0x28`, through `0x002DEFA0`¹ when:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036397F`-`0x00363996` |

</details>

- the emitter's signed byte `+0x1A` is negative and the second argument is above 0¹;
- its handle `+0x04` is 0, or `0x002DEE80(handle)` answers 0, which clears bit `0x1` and the handle first
 ²;
- a list is bound³, the index is in range and the id is not negative;
- `0x00229EA0` answers 2 and `0x022CBB2E` is set;
- the emitter's flag byte `+0x08` has bits `0x30` clear, and bit `0x4` clear or bit `0x8` set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003638DC`-`0x003638EA` |
| ² | `0x00363909`-`0x0036391E` |
| ³ | `0x00363982` |

</details>

`0x003638B0` first clears bit `0x40` of `+0x08`¹. It returns a `+0x1A` of 0 or more at once. With a
second argument of 0 or less it sets bit `0x40` again and returns its fourth argument²;
every other path also returns the fourth argument³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003638C7` |
| ² | `0x003638DC`-`0x003638F1` |
| ³ | `0x003639FF` |

</details>

While the handle still plays, with bits `0x30` clear and `0x022CBB2E` set, it sends a changed map sound volume
`0x022CBA94` to it¹ and keeps that volume at `+0x19`². A play passes the position
with w 1.0 and the emitter itself³, then stores the volume at `+0x19`, sets bit `0x1`, and
keeps the handle at `+0x04` and the third argument's low byte at `+0x18`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF150` |
| ² | `0x00363942`-`0x00363956` |
| ³ | `0x003639A2`-`0x003639E5` |
| ⁴ | `0x003639E2`-`0x003639F1` |

</details>

Each update `0x00362850` marks every emitter with bit `0x40`, runs the emitters it reaches through `0x003631B0`, and then
`0x00363F30(list, area)` stops the handle at `+0x04` of every emitter still marked or with bit `0x10` or `0x20` set (mask
`0x70`), or of all of them while `0x022CBB2E` is clear or when `area`, the `0x00362E50` result, is 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF0F0` |

</details>

It clears the bit `0x40` mark of every emitter, and `0x00362850` then clears bit `0x8` of every emitter. `0x00363180(i)` sets
bit `0x8` of emitter `i`¹, so a bit `0x4` emitter plays for that pass; the map pack's switch records call it
from `0x003E8440` and `0x003E8690`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00362DC0` |

</details>

### What an emitter is reached by

`0x00362850` walks two lists each update. The first is the list of the listener's cell in the grid at `SP1 +0x08`¹. The second, at `SP1 +0x10`, is walked on every pass when that offset is not 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00362B5E`-`0x00362B76` |
| ² | `0x00362B84`-`0x00362BB7` |

</details>

`0x00362E50` turns the listener's x and z into a column and a row, and returns no list when the point lies outside the
grid¹. The cell's word holds the list's offset in the section, and 0 means no list².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00362E8D`-`0x00362EE8` |
| ² | `0x00362F35`-`0x00362F3C` |

</details>

```python
column = (x - min_x) / cell_x, from 0 to columns - 1    0x00362EEA-0x00362F17
row = (z - min_z) / cell_z, from 0 to rows - 1          0x00362EEE-0x00362F27
cell = column + row * [+0x14]                           0x00362F2B-0x00362F2F
```

### Shape, distance and volume

`0x003631B0` moves the listener's position to the emitter's nearest point by shape, and `0x00361810` then measures from
that point. Each line below gives the step and its instructions, with `L` the listener and `P` the point:

```python
h = L.y - P.y  # 0x00361883, 0x003618C5
height below 0: h is left out  # 0x00361950-0x0036196E
h > 0 and below height: h = 0;  h > 0 and not below: h = h - height  # 0x00361970-0x0036197F
D = sqrt(dx^2 + dz^2 + h^2) - inset, at least 0  # 0x003619A4-0x003619B5
R = record +0x10, or 0.01 when that is 0 or less  # 0x00361A7A-0x00361A86
percent = byte +0x0C + weather slot - 1  # 0x00361A8F-0x00361A98
v = (near - far) * (R - D) / R + far  # 0x00361AA9-0x00361AD4
volume = v * percent / 100, from 0 to 127  # 0x00361AD6-0x00361AEA
p = 100 while 0x002DEBF0 answers 2, else byte [0x022CBB2C]  # 0x00361858-0x00361868
width = byte +0x1B * p / 100  # 0x003618D4-0x003618EB
a = -(bearing - facing), wrapped; offset 0 when D is 0  # 0x003619B9-0x003619ED
a above pi/2: a = pi - a, behind;  a below -pi/2: a = -pi - a, behind  # 0x003619ED-0x00361A1E
offset = a / (pi/2) * 64  # 0x00361A21-0x00361A2D
pan = offset * width / 100 + 64, from 0 to 127  # 0x00361A51-0x00361A77
volume = volume * [0x022CBA92] / 127  # 0x00361B00-0x00361B1C
```

The volume is 0 when the weather byte is 0 or `D` is above `R`¹. The arc comes first: while
`+0x58` is below pi, a bearing from the point to the listener that is `+0x58` or more away from `+0x54` gives
volume 0 and pan 64². `0x00361810` returns `D`, or 1.0 from the arc path³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361A9E`-`0x00361AA7` |
| ² | `0x0036189E`-`0x0036193F` |
| ³ | `0x00361B9A`, `0x0036192C` |

</details>

The 0.01 stands for the range in this test only. The sound driver gets record `+0x10` as it is, and a range of 0 or
less is never heard there for shapes 0 to 2 ([Spatial sound](spatial-sound.md)). In the shipped maps that is so for 69
listed ellipses.

The bearing for the pan is the wrapped `0x00861F02` angle of the same two differences as the distance, and the facing is
the one `0x00361810` is passed¹. While `0x002DEBF0` answers 2, a sound that is behind, on an
emitter whose shape byte is below `0x80`, has its pan replaced by `256 - pan`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003619BE`-`0x003619D9` |
| ² | `0x00361B1E`-`0x00361B39` |

</details>

For any other answer the record's byte `+0x2C` moves by the step `[0x022CBAA4]`, up for a sound that is behind and down
for one that is not, and is held from 0 to 64; the signed step is kept in the byte `+0x2E`¹.
The volume then becomes `volume * (0x1000 + ([0x022CBAA8] - 64) * amount) / 0x1000`². With either
answer a non-zero byte `0x022CB9BC`, read by `0x003606A0`, makes the volume 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361B45`-`0x00361B78` |
| ² | `0x00361B6F`-`0x00361B90` |
| ³ | `0x00361B93`-`0x00361B9D` |

</details>

| Shape | Point | `inset` | `height` | Arc |
|---|---|---|---|---|
| 0 ellipse | `0x00361DE0`, extents `+0x30`, `+0x34`, angle `+0x50` | 0 | `+0x38` | `+0x54`, `+0x58` |
| 1 rectangle | `0x003623C0`, the same fields | 0 | `+0x38` | `+0x54`, `+0x58` |
| 2 segments | `0x00362230`, nearest of the `+0x14` segments | `+0x30` | `+0x38` | none (4.1415930 passed) |
| other | the listener's own position (`0x0036327D`-`0x00363283`) | 0 | -1.0 | none (4.1415930 passed) |

Bit `0x80` of the shape byte is cleared for the dispatch. `0x00361B22` reads it: a byte of `0x80` or more skips the pan
reversal for a sound behind the listener, which runs only while `0x002DEBF0` answers 2¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361B1E`-`0x00361B30` |

</details>

An emitter whose `+0x1A` is not negative is a reverb level and starts no sound: `0x003638B0` returns the value without
reading the list¹. `0x003631B0` keeps a returned value only when `D` is exactly 0, so only inside
the shape². The second list runs after the first and starts from its result, so a level from
the second list replaces one from the cell's. With no level found, the update starts from the last one sent,
`0x022CBA80`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003638DC`-`0x003638E3` |
| ² | `0x00363349`-`0x00363350` |
| ³ | `0x00362870` |

</details>

### Reverb

`0x00362850` also sets the reverb level. It takes the value `0x003631B0` returns from the emitters, or the locked value
`0x022CBA84` while `0x022CBA91` is set, and when that differs from `0x022CBA80` it sends it through `0x002DF410(1, 0xB4,
level)`: driver action `0x2E` for parameter 7 at `level / 127` over 3 s ([Audio manager](audio-manager.md)).

| Verb | Id | Body | Does |
|---|---|---|---|
| `lockreverb` | `0x1D6` | `0x003417C0` | locks its one value as the level (`0x003631A0(1, level)`) and resets the frame count (`0x00363B20(-1)`) |
| `lockreverb_2a5` | `0x2A5` | `0x00341460` | pops the frame count first (`0x00363B20`) and the level second, which it locks with `0x003631A0(1, level)` (`0x00341470`-`0x00341499`) |
| `unlockreverb` | `0x1D7` | `0x00341D00` | unlocks (`0x003631A0(0, 0)`) and resets the frame count |

`0x00363B20` stores its count at `0x022CBB30`, 180 for 0 or less, and the event teardown `0x00262870` unlocks as well. No
instruction reads the count.

### Weather ambience

`0x00363B40` picks the ambience when the weather is set¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002620E0` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It reads up to three entries of the list's weather table, or of the `SP1` block's table at `+0x04` when the list has no weather table, into three selections at `0x022CBB58`. An index in range whose id is above 0 is kept, and each id is added once to a keep list at `0x022CBB64`. The list's table is a `u16` count and `i16` indices; the `SP1` table is an `i32` count and `i32` indices. | `0x00363BD0`-`0x00363BDE`<br>`0x00363C74`-`0x00363C79` |
| 2 | The weather slot is `0x00265920()` minus one; a slot at or past the table's count picks nothing. |   |
| 3 | A new ambience becomes `0x022CBA7C`. While `0x022CBB2D` is set it starts at once through `0x00363840`. Otherwise it waits in `0x022CBA7C` until `0x003633B0` or `0x00363410` sets `0x022CBB2D`, which starts it through `0x00363840`: a playing ambience fades out over 15 frames (`0x002DF190(current, 0xF)`), and with no ambience playing `0x003636A0` releases the previous map's kept ambiences (below). |   |

   With a waiting id above 0, `0x00363840` copies the playing handle `0x022CBA70` to `0x022CBA74`, stores `0xB4` in
   `0x022CBA78`, starts `0x002DEF40(id, 0x40, byte 0x022CBA92)` into `0x022CBA70` and copies `0x022CBA92` to `0x022CBA93`
  ¹. With an id of 0 or below it ends in a jump to `0x00363E40(0xB4)` when a handle is playing
   and does nothing when no handle is².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036384E`-`0x00363883` |
| ² | `0x0036388E`-`0x003638A5` |

</details>
4. With no ambience for the slot, the current one fades out over 180 frames (`0x002DF190(current, 0xB4)`).

The script verb `changeenvsoundweather(n)` (`0x3DD`) starts one of the three selections itself: `0x00363A20(n)` does
nothing for an n outside 1 to 3 or a negative selection, and otherwise plays it (`0x002DEF40(id, 0x40, byte 0x022CBA92)`)
and stores the handle, the volume and the id in `0x022CBA70`, `0x022CBA93` and `0x022CBA7C`¹. It
neither fades nor stops the ambience that was playing, and that one's handle is lost.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00363A24`-`0x00363A68` |

</details>

Every update `0x00362850` also runs the two ambience steps:

- `0x00362C60` releases the previous map's kept ambiences¹, resets the volume ramp and clears the fading
  handle `0x022CBA74` once the old one has stopped, or once the countdown `0x022CBA78`, run down by 2 per pass, goes
  below 0. It sends a changed ambience volume
  `0x022CBA92` to the playing handle `0x022CBA70`².
- `0x00362D20` moves the map sound volume `0x022CBA94` from `0x022CBA98` towards `0x022CBA99` by the step `0x022CBA9C` per
  pass. Character and effect sounds take their volume byte from `0x022CBA94` ([Spatial sound](spatial-sound.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003636A0` |
| ² | `0x002DF150` |

</details>

`0x00362C60` sends the ambience volume `0x022CBA92` to the playing handle `0x022CBA70` with `0x002DF150` only when it differs
from the volume last sent¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00362CE6`-`0x00362D0A` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x022CBA93` | `u8` | 0 (zero-filled tail) | the ambience volume last sent to the playing handle | `0x00362C60`, after sending (`0x00362D0A`); `0x00363840` (`0x00363883`) and `0x00363A20` (`0x00363A62`), the volume each starts the ambience with; `0x00362F70`, 0 (`0x00362FE5`) | `0x00362C60` (`0x00362CED`) |

No other instruction reaches it. The indexed tables below it are the music track slots `0x022CB9F0`-`0x022CBA63`
([music](music.md)), four of `0x18` bytes, and the cutscene skip masks `0x022CB9C0` and `0x022CB9D8`, `u32[5]` each,
`0x18` bytes apart¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003604D0`, `0x003605A0`, `0x00360710`, `0x00360980`, `0x00360A50` |

</details>

`0x00363E40(frames)` stops the ambience:

- with no playing handle (`0x022CBA70 == 0`) it runs `0x003636A0` and resets the ramp: `0x022CBA9C = 0`,
  `0x022CBAA0 = 1.0`, and `0x022CBA94`, `0x022CBA98` and `0x022CBA99` to `0x7F`;
- with `frames > 0` it fades `0x022CBA7C` out over that many frames (`0x002DF190(0x022CBA7C, frames)`), moves the handle
  from `0x022CBA70` to `0x022CBA74` and sets the countdown `0x022CBA78 = frames`;
- otherwise it stops `0x022CBA7C` at once (`0x002DF0F0(0, 0x022CBA7C)`), runs `0x003636A0`, makes the same resets, clears
  both handles and sets `0x022CBA78 = -1`.

`envsoundtrans` (`0x57E`, `0x00346060`) ramps the ambience bank's volume through `0x00361730`, which calls
`0x002DF1E0(0x022CBA7C, frames, volume)` while a handle is held at `0x022CBA70`.

### Unbinding

`0x00363750` first clears `0x022CBA90`¹. With no list bound at `0x022CBAF8` it only clears that pointer². Otherwise it releases every listed id through `0x002DF050`, except an id from 1,000 to
1,999 that is in the keep list³. It copies the three selections, the keep list and its count,
`0x022CBB58`-`0x022CBB77`, over `0x022CBB38`-`0x022CBB57`⁴ and releases the handle⁵
when `0x022CBA88` is not negative. It then sets `0x022CBA88` to -1 and clears `0x022CBAF8`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036375D` |
| ² | `0x00363764`, `0x0036382A` |
| ³ | `0x00363774`-`0x003637E4` |
| ⁴ | `0x003637F0`-`0x00363810` |
| ⁵ | `0x002DEB40` |
| ⁶ | `0x00363817`-`0x0036382A` |

</details>

`0x002DEB40(value)` looks for the first of the sixteen 8-byte entries `0x0215EF50`-`0x0215EFCF` whose word `+0x04` equals
the value, and does nothing when there is no such entry¹. It lowers the entry's word `+0x06` by
one. When that leaves it at 0 or below, an entry whose byte `+0x01` is 0 gets -1 in the word `+0x04`, and any other
entry gets its word `+0x06` set back to 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEB40`-`0x002DEB61` |
| ² | `0x002DEB62`-`0x002DEB80` |

</details>

### The previous map's keep list

The copy keeps the previous map's ambiences loaded until the next ambience is picked. `0x003636A0` then releases¹ each of the previous ids at `0x022CBB44` that is above 0, unless the current keep list `0x022CBB64` holds the
same id at the same place². It runs from the weather pick³, `0x00362C60`⁴, `0x00363E40`⁵, `0x002628B0`⁶, `0x003601D0`⁷ and `0x00363560`⁸.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF050` |
| ² | `0x003636A6`-`0x00363716` |
| ³ | `0x00363D47`, `0x00363DE1` |
| ⁴ | `0x00362C8C` |
| ⁵ | `0x00363E93`, `0x00363EE9` |
| ⁶ | `0x00262920` |
| ⁷ | `0x00360317` |
| ⁸ | `0x0036359B` |

</details>

The routine looks like a search of the whole keep list, but its inner loop raises only its counter and compares the
same cell every time¹. An id that both maps keep in different places is released. `0x00363750`
does search the whole list².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003636E1`-`0x003636F9` |
| ² | `0x00363774`-`0x003637E4` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x022CBB48` | `i32` | 0 (zero-filled tail) | the second id of the previous map's keep list `0x022CBB44` | the map-sound initialiser `0x00362F70`, -1 (`0x00363027`, in the loop over `0x022CBB44`-`0x022CBB4F`); `0x00363750`, the second keep-list id `0x022CBB68` with the 16-byte copy (`0x00363802`-`0x00363810`) | `0x003636A0`, by index while below the count `0x022CBB50` (`0x003636D0`) |
| `0x022CBB50` | `i32` | 0 (zero-filled tail) | the count of the previous map's keep list at `0x022CBB44` | the map-sound initialiser `0x00362F70`, 0 (`0x00363036`), after setting both lists to -1 (`0x00363020`-`0x00363064`); `0x00363750`, the copy of `0x022CBB70` (`0x00363810`) | `0x003636A0` (`0x003636A6`, `0x00363700`) |

These are all their accesses. The one indexed access near `0x022CBB48` is `0x003636A0`'s read above.

### The map sound volume fade

`0x003634B0(frames, volume)` fades the map sound volume `0x022CBA94` to `volume`: with
`n = (i32)(frames × 0x003691D0()) / 2 + 1`¹, `frames` scaled by `0x003691D0`, truncated, halved
toward zero and plus 1, a positive n starts the fade from the current volume with a step of `1.0 / n`²; otherwise it sets the volume at once³. Each update `0x00362D20` adds the
step to the progress, stops at 1.0, and sets the volume⁴:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003634BE`-`0x003634DE` |
| ² | `0x003634C3`-`0x0036350F` |
| ³ | `0x00363522`-`0x00363549` |
| ⁴ | `0x00362D20`-`0x00362D98` |

</details>

```python
volume = from x (1 - progress) + to x progress
```

`0x003634B0` is called from `0x00352A90`, `0x0035CA70`¹, `0x003775D0`, `0x003EF290`, `0x003EF2E0` and
`0x003EF680`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035CB55`, `0x0035CE8D` |
| ² | `0x003EF714` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x022CBA94` | `i32` | 0 (zero-filled tail) | the map sound volume, 0-127 | `0x00362D20` (`0x00362D98`); `0x003634B0` (`0x00363549`); `0x7F`: `0x00362C60` (`0x00362CBA`), `0x00362F70` (`0x00363007`), `0x003635E0` (`0x0036368C`), `0x00363B40` (`0x00363D75`, `0x00363E08`), `0x00363E40` (`0x00363ECF`, `0x00363F1F`) | `0x00361750` (`0x0036175F`), `0x003617B0` (`0x003617B7`), `0x00361BF0` (`0x00361CB2`), `0x00361CF0` (`0x00361DAF`), `0x003634B0` (`0x003634EF`), `0x003638B0` (`0x00363946`, `0x003639B4`) |
| `0x022CBA98` | `u8` | 0 (zero-filled tail) | the volume the fade starts from | `0x003634B0` (`0x003634FD`, `0x00363542`); `0x7F`: `0x00362C60` (`0x00362CB3`), `0x00362F70` (`0x00363000`), `0x003635E0` (`0x00363685`), `0x00363B40` (`0x00363D6E`, `0x00363E12`), `0x00363E40` (`0x00363EC8`, `0x00363F18`) | `0x00362D20` (`0x00362D68`) |
| `0x022CBA99` | `u8` | 0 (zero-filled tail) | the volume the fade ends at | `0x003634B0` (`0x003634CA`); `0x7F`: `0x00362C60` (`0x00362CAC`), `0x00362F70` (`0x00362FF9`), `0x003635E0` (`0x0036367E`), `0x00363B40` (`0x00363D67`, `0x00363E01`), `0x00363E40` (`0x00363EC1`, `0x00363F11`) | `0x00362D20` (`0x00362D77`) |
| `0x022CBA9C` | `f32` | 0 (zero-filled tail) | the fade's step per update; 0 when no fade runs | `0x003634B0` (`0x0036350F`, `0x00363532`); `0x00362D20`, 0 at the end (`0x00362D5E`); 0: `0x00362C60` (`0x00362C9C`), `0x00362F70` (`0x00362FDF`), `0x003635E0` (`0x0036366E`), `0x00363B40` (`0x00363D57`, `0x00363DF9`), `0x00363E40` (`0x00363EAD`, `0x00363EFB`) | `0x00362D20` (`0x00362D20`) |
| `0x022CBAA0` | `f32` | 0 (zero-filled tail) | the fade's progress, 0 to 1.0 | `0x003634B0` (`0x00363503`, `0x0036353A`); `0x00362D20` (`0x00362D49`, `0x00362D53`); 1.0: `0x00362C60` (`0x00362CA4`), `0x00362F70` (`0x00363011`), `0x003635E0` (`0x00363676`), `0x00363B40` (`0x00363D5F`, `0x00363DF1`), `0x00363E40` (`0x00363EA5`, `0x00363F03`) | `0x00362D20` (`0x00362D32`) |
| `0x022CBB20` | `f32` | 0 (zero-filled tail) | 30.0, the range of moving sounds: `0x003616F0` returns it to `0x00332C40` and `0x003B99D0`, which pass it and its reciprocal to `0x00361CF0` and `0x003617B0` | `0x00362F70` (`0x003630CF`) | `0x003616F0` (`0x003616F0`) |
| `0x022CBB24` | `f32` | 0 (zero-filled tail) | 20.0, the range of character sounds and of `0x00361BF0`'s point sounds | `0x00362F70` (`0x003630F8`) | `0x00361750` (`0x00361757`), `0x00361BF0` (`0x00361C17`) |
| `0x022CBB30` | `i32` | 0 (zero-filled tail) | the reverb lock's frame count: the argument of `0x00363B20`, 180 for 0 or less | `0x00363B20` (`0x00363B2A`), from `0x00341460`, `0x003417C0`, `0x00341D00` and `0x00262870`; `0x00362F70`, 180 (`0x00363128`) | no instruction |

`0x022CBAA4`, `0x022CBAA8` and `0x022CBB2C`, the behind-the-listener step, volume factor and pan-width percentage the reset
sets to 6, 44 and 150, are on [Spatial sound](spatial-sound.md).

### Event sound lists

A cutscene's sounds come from SPP1 lists in the event's `.snd`, a PKFL pack of 16 sub-files whose `0x88`-byte
directory the event loader reads into `0x022C6E98`¹. Each event manager has eight sound slots of `0x38`
bytes from `0x02B59360`, indexed `manager x 8 + slot`, and slot `k` reads sub-file `k`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032FE94` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `eventsoundread` `0x151` (`0x00344660` -> `0x003DF3E0`) empties the slot, asks for the sub-file and then sets the slot's bit in the manager's mask at `0x02B59C20`. The verb does nothing while the manager is skipping, and `0x003DF440` parks a slot in state 1 instead of reading during a skip.<br>• `0x00344660` passes `0x003DF3E0` the dword `+0x28` of the `0x002640C0` record, the answer of `0x0032F240` for that dword, and `k`; a negative answer or a skipping manager skips the call, and `0x00314D40(1)` runs before it. | `0x003DEC90`<br>`0x003DF440`, `0x0032F2F0`<br>`0x003DF42B`<br>`0x00267310`<br>`0x00344681`-`0x003446B2` |
| 2 | When the read is in, `0x003DF2C0` splits the sub-file into its two parts, the list and its `SeSep` records, and `0x003DF360` opens the banks, keeps the bank handle at slot `+0x00` and sets state 4. That handle is `0x002DF070`'s answer, the last `0x001DBE60` result, or 0 when it opens no bank.<br>• `0x003DF2C0(slot)` does nothing when `0x0036B970` answers 0. It keeps the two parts at the slot's `+0x18` and `+0x20`, calls `0x0032F3A0(byte +0x11, list word +0x12 % 10)` when the list is not null and its word `+0x10` is not 0, and `0x003DF360(byte +0x11, byte +0x12, list, records)`. It then stores 0 at `+0x18` and 4 in the state byte `+0x10` itself. | `0x0036B970`<br>`0x002DF070`<br>`0x002DF07D`, `0x002DF0DE`, `0x003DF3BF`<br>`0x003DF2DF`<br>`0x003DF2E1`-`0x003DF343`<br>`0x003DF348`-`0x003DF350` |
| 3 | `eventsoundreadsync` `0x152` waits on `0x00345250` while the slot is in state 2, 3 or 4. | `0x003DF0F0`, `0x003DF0A0` |

`eventsoundplay` `0x153` (`0x00345930` -> `0x003DF200`) plays list entry `word & 0xFFFFFF` of slot `(word >> 24) - 4`
centred¹; `eventsoundplay_16a` `0x16A` (`0x00350700` -> `0x003DF130`) gives a pan and volume².
Both need state 1 or 5 and an entry below the count, store the entry's `i16` from the table at list `+0x18` at
`0x022C2534`³, or -1 without one, and clear `0x022C2530`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF010` |
| ² | `0x002DEF40` |
| ³ | `0x00314D50` |
| ⁴ | `0x00314000` |

</details>

`eventsounddispose` `0x154` (`0x00347470` -> `0x003DEC90`) waits out a read or bank load and then releases the slot: in
state 5 it releases every listed id¹ and calls `0x002DEB40` for each of the list's `+0x10` words from
`+0x12`; in state 1 `0x003DEFC0` frees the blocks, sets the state to 0 and clears the mask bit, and releases no id. When
a list's `+0x10` is set, `0x003DF2C0` also passes the slot's byte `+0x11` and `mapNo % 10` to `0x0032F3A0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF050` |
| ² | `0x003DF30D`-`0x003DF32E` |

</details>

## Layouts

All multi-byte fields are little-endian.

Offsets in the header are from the start of the list, and so are the three offsets it holds: the `SeSep` records
at `+0x0C`¹, the weather table at `+0x1A`²
and, in event lists, the `i16` table at `+0x18`³. The id list starts at `+0x20`, right
after the header: entry *i* is at `+0x20 + 4 * i`⁴. Offsets in
the id entry and the weather table are from the start of the entry and of the table.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00363607`-`0x0036360A`, `0x003DF3A2`-`0x003DF3A6` |
| ² | `0x00363BA2`-`0x00363BB3` |
| ³ | `0x003DF277`-`0x003DF283` |
| ⁴ | `0x0034629A`, `0x003469DA`, `0x00363BE6`, `0x003DF269` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[4]` | magic | "SPP1" |
| `+0x04` | `u32` | count | ids in the list |
| `+0x08` | `u32` | bankLength | bytes of SeSep records to open |
| `+0x0C` | `u32` | bankOffset | the records' offset when the pack gives no bank |
| `+0x10` | `u16` | hasMapNo | 1 when `+0x12` is a map number |
| `+0x12` | `u16` | mapNo | the zone's map number, or `0xFFFF` |
| `+0x14` | `u32` | zero14 | 0 |
| `+0x18` | `u16` | padAt | the id list's end rounded up to 16 |
| `+0x1A` | `u16` | weatherAt | the weather table's offset, or 0 |
| `+0x1C` | `u32` | zero1C | 0 |

Each id entry, `Spp1Id`, 4 bytes:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | soundId | a six-digit bank id |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u16` | count | entries |
| `+0x02` | `i16[7]` | entry | a list index per weather slot; -1 for no entry |

The magic, `+0x10`-`+0x18` and `+0x1C` are read by none of the binder, the unbinder, the two verbs, the emitter
reader and the weather pick.

### The emitter record

A record is 64 bytes for shape 3, 96 for shapes 0 and 1, and `0x40 + count * 0x20` for shape 2.

| Offset | Type | Field | Read by |
|---|---|---|---|
| `+0x00` | `i32` | list index | `0x003638B0` (`0x0036397F`) |
| `+0x04` | `u32` | handle while it plays | `0x003638B0` (`0x003638F6`) |
| `+0x08` | `u8` | flag bits, set at run time | `0x003638B0` (`0x003638C7`) |
| `+0x09` | `u8` | shape, low 7 bits | `0x003631B0` (`0x0036326A`), `0x002DE800` (`0x002DE854`) |
| `0A`, `0B` | `u8` | volume at distance 0 and at the range | `0x00361810` (`0x00361AB1`, `0x00361AA9`) |
| `+0x0C` | `u8[3]` | one byte per weather slot, out of 100 | `0x00361810` (`0x00361A98`), `0x002DE800` (`0x002DE83D`) |
| `+0x10` | `f32` | range | `0x00361810` (`0x00361A7A`), `0x002DE800` (`0x002DE887`) |
| `+0x14` | `i32` | segment count | `0x00362230` (`0x00362264`), `0x002DE800` (`0x002DE8F7`) |
| `+0x18` | `u8` | third argument's low byte, stored at a play | `0x003638B0` (`0x003639E2`-`0x003639F1`) |
| `+0x19` | `u8` | volume last sent | `0x003638B0` (`0x00363942`-`0x00363956`) |
| `+0x1A` | `i8` | negative: a sound; otherwise a reverb level | `0x003638B0` (`0x003638D5`-`0x003638E0`) |
| `+0x1B` | `u8` | pan width, out of 100 | `0x00361810` (`0x00361891`) |
| `+0x20` | `f32[4]` | position or centre | `0x00361DE0`, `0x003623C0`, `0x003638B0` (`0x003639A2`) |
| `30`, `34` | `f32` | extents of shapes 0 and 1; `30` is the inset of shape 2 | `0x00361DE0`, `0x003623C0`, `0x00362230` |
| `+0x38` | `f32` | height allowance | `0x003631B0` (`0x003632DB`) |
| `+0x40` | `f32[8]` each` | shape 2: start and direction of each segment | `0x00362230` (`0x00362241`), `0x002DE800` (`0x002DE8F0`) |
| `+0x50` | `f32` | shapes 0 and 1: rotation | `0x00361DE0`, `0x003623C0`, `0x002DE800` (`0x002DEACD`) |
| `54`, `58` | `f32` | shapes 0 and 1: arc centre and half-width | `0x003631B0` (`0x003632D6`, `0x003632D1`) |

The listener grid at `SP1 +0x08`, read by `0x00362E50`:

| Offset | Type | Field |
|---|---|---|
| `00`, `04` | `f32` | cell size in x and z |
| `08`, `0C` | `f32` | smallest x and z |
| `10`, `14` | `i32` | columns and rows |
| `+0x20` | `u16[]` | one list offset per cell |

A list holds `u16` entries, each an index into the emitter index, with bit `0x8000` on the last¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00363244`-`0x0036335C` |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| | |
|---|---|
| lists | 546: slot 10 of 545 packs and `env99.spp` |
| ids per list | 1 to 48; 6,523 in all, 632 distinct |
| the `SeSep` walk | opens exactly the listed ids, in order, in all 546 |
| ids 1,001-1,185 | 1,015 uses of 144 ids |
| ids 10,002-10,313 | 3,398 uses of 257 ids |
| ids 50,001-50,268 | 2,110 uses of 231 ids |
| the most used id | 10,293, in 115 lists |
| `+0x10`, `+0x12` | `(1, map number)` in 386 lists, `(0, 0xFFFF)` in 160 |
| weather tables | 545, with 3 entries in 226, 1 in 189 and 2 in 130; 12 of the 1,127 entries are -1 |

Every id names a shipped bank, `se001/se001NNN`, `se010/se010NNN` or `se050/se050NNN`. Ids from 1,000 to 1,999 are
the ambiences that survive an unbind.

`env99.spp` (`ps2data/sound/se/map/position_map/spp/env/`, 3,392 bytes) is the one list outside a pack. It is kind 1,
id 24 of the path arrays, sized 3,392 in all twelve size tables, and its path string¹ is referenced only
by entry 24 of the ten kind 1 arrays. It lists the eleven ambience ids 1,001 to 1,011 with `hasMapNo` 0, `mapNo`
`0xFFFF` and no weather table (`weatherAt` 0).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00A2EBF8` |

</details>

- Its eleven `SeSep` records start at `+0x70` (`bankOffset`), fill `bankLength` 3,272 bytes and are the eleven ids
  in list order, 144 to 524 bytes each; eight zero bytes follow them.
- Every id's bank ships, `se001/se001001` to `se001/se001011`. The map lists of 11 `frs` zones name 1,004, of 14
  `mic`, `nal` and `slm` zones 1,005, and of 10 `sav` and `tri` zones 1,007; no zone's list names the other eight.
- [`map-sounds-env99-spp-rows.tsv`](map-sounds-env99-spp-rows.tsv) gives every field and record with its offset.

### Shipped emitters

[`map-sounds-emitters.tsv`](map-sounds-emitters.tsv) decodes all 2,326 emitters of the 456 `SP1` sections by shape.
[`map-sounds-emitter-segments.tsv`](map-sounds-emitter-segments.tsv) has the 621 segments of the 400 shape 2 emitters.
[`map-sounds-listener-grids.tsv`](map-sounds-listener-grids.tsv) has one grid per section, and
[`map-sounds-listener-cells.tsv`](map-sounds-listener-cells.tsv) the 77,656 cells that hold a list.

The emitters come from a field's own pack and the list from its block pack: mode 1 keeps slot 16, and only mode 0
keeps slot 10¹. Each of the 456 own packs has one block pack. At the 1,865 listed emitters the own
pack's slot 10 gives the same id, so the first word's meaning does not change between the two lists.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00378BC0` |

</details>

| | |
|---|---|
| shapes | 1,364 ellipses, 108 rectangles, 400 segment chains, 454 of shape 3 |
| sounds | 1,876: 1,865 name a list entry (318 distinct ids, each with a bank), 11 have index -1 |
| reverb levels | 450 in 449 packs: 447 of shape 3 in the second list and 3 in cell lists; 10 distinct values from 0 to 40 |
| shape 3 | 447 reverb levels and 7 sounds with index -1 |
| lists | 454 sections have a second list of one entry, a shape 3 emitter; `lus0115` and `ozm0106` have offset 0 |
| cell lists | 1,872 emitters are reached only through cells; 1,870 of them are listed in the cell holding their position |
| grids | 16 columns and 16 rows in all 456 |
| fields | `+0x04`, `+0x08`, `+0x18` and `+0x19` are 0 in every record |
| shapes 0 and 1 | rotation 0, arc centre 0 and arc half-width pi in all 1,472, so the arc test does not run |
| extents | a zero extent in 456 ellipses and 25 rectangles, so their point is the centre |
| bytes `+0x0C` to `+0x0E` | `100 100 100` in 2,315 records, `100 0 0` in 10 and `90 0 0` in one |
| shape byte | `0x82` in `bog0106` at `0x4E0`, the only one with bit `0x80` |

`mrm0102` holds a level in both lists, so the second list's level is the one sent.

An ellipse with a half-size of 0 is a point in this test, but the driver's outline uses 0.1 for that half-size¹. 348 ellipses have both at 0 and 108 one.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEAB0`-`0x002DEACA` |

</details>

| Column | Meaning |
|---|---|
| `own_pack`, `block_pack` | the pack holding the emitter and the pack giving the list |
| `record_offset`, `record_bytes` | the record's offset in the `SP1` section and its length |
| `index_entries` | the emitter index's entries that name the record |
| `walk`, `cells` | `grid` or `always` (the second list), and the cells whose list names it, each cell once even when its list holds the entry twice |
| `role` | `sound` or `reverb`, from `+0x1A` |
| `list_index`, `list_count` | the first word, and the entries of the block pack's list |
| `list_state` | `listed`, `negative`, or `not_read` for a reverb level |
| `sound_id`, `bank` | the list's id, and its bank under `sead_data_win`; `-` when no entry is read |
| `shape_byte`, `shape` | the byte as stored, and the name of its low 7 bits |
| `volume_near`, `volume_far` | `+0x0A` and `+0x0B` |
| `weather_percent` | the three bytes at `+0x0C` |
| `range`, `reverb_level`, `pan_width`, `float_1c` | `+0x10`, `+0x1A` for a reverb level, `+0x1B` and the float `+0x1C` |
| `x`, `y`, `z` | `+0x20` to `+0x28` |
| `extent_a`, `extent_b`, `rotation` | `+0x30`, `+0x34`, `+0x50`, for shapes 0 and 1 |
| `height` | `+0x38`, except for shape 3, which is passed -1.0 |
| `arc_centre`, `arc_half` | `+0x54` and `+0x58`, for shapes 0 and 1 |
| `radius`, `segments` | `+0x30` and `+0x14`, for shape 2 |
| `record_hex` | the whole record |
| segments: `segment`, `segment_offset` | the number, and the offset in the section |
| segments: `start_*`, `dir_*`, `end_*` | the start, the direction, and their sum |
| segments: `bits` | the 32 bytes as stored |
| grids: `grid_offset`, `cell_x`, `cell_z`, `min_x`, `min_z`, `columns`, `rows` | the fields above |
| grids: `word_18`, `word_1c` | the two words after the row count |
| grids: `cells_with_list`, `lists` | cells with a list, and distinct lists among them |
| grids: `always_offset`, `always_entries` | the second list's offset and its indices |
| cells: `column`, `row`, `cell`, `list_offset`, `entries` | the cell and its list's offset and indices |

### Event sound lists

| | |
|---|---|
| `.snd` packs | 256 per language folder, identical in all nine; 16 sub-files each |
| lists | 455, in sub-files 0-7: 242, 115, 34, 25, 17, 11, 7 and 4; every pack has 1 to 8 |
| ids per list | 1 to 46; 2,908 in all, 2,820 distinct, from 600,001 to 610,042 |
| the `SeSep` part | opens exactly the listed ids, in order, in 454 lists; slot 6 of `bhm_c0102` has no records part and a `bankOffset` of 0, so its three ids open no bank |
| `+0x10` | 1 in 319 lists, 0 in 136 |

All but one id name a shipped bank under `se600`-`se610`; `600070` has no bank.

</details>

## Loader behaviour

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x002DF070` rounds the length up to 16 and stops at a record that is not `SeSep` or is longer than what remains. It reads a record's length with bit `0x80000000` cleared and walks only while more than 16 bytes remain, so a length of 16 or less opens no bank. | `0x002DF0A9`<br>`0x002DF086`, `0x002DF0CE` |
| 2 | The verbs bound the index unsigned, the emitter and weather readers after a sign test. |   |
| 3 | The weather pick reads at most three entries, so a table's entries 4-7 change nothing. |   |
| 4 | Only `slot < count` is tested before the selection is read, so a count of 4 with weather slot 4 reads the keep list's first cell as a selection; shipped tables have at most 3. |   |
| 5 | The list is used in place: the map bind keeps its address at `0x022CBAF8`, an event slot at its `+0x08`, and every reader indexes it there. | `0x00363662`<br>`0x003DF399` |
| 6 | No loader checks the list itself. The map bind reads only its `+0x08` and `+0x0C`; the event bind reads those and `+0x10` and `+0x12`. No reader on this page tests the count, `+0x0C`, `+0x18` or `+0x1A` against the list's size, and no reader compares the magic: the bytes `SPP1` occur nowhere in the image. | `0x00363607`, `0x00363627`<br>`0x003DF3A2`, `0x003DF3B1`<br>`0x003DF301`, `0x003DF306` |

## Modding notes

- A script plays a map sound by its number in the list, so reordering a list changes which sound each script line
  plays.
- To keep an ambience across a map change, give it an id from 1,000 to 1,999 and list it in both maps' weather tables,
  at the same place in the keep list. That place is the id's order among the different ids of the table's three
  entries.
- A new id needs its bank record in the pack's slot 0 and its file under `sead_data_win`.

## Related

- [Sound banks](sound-banks.md) - the `SeSep` records and the six-digit banks.
- [Sound effects](sound-effects.md) - the play and stop calls.
- [Map pack](../World-Areas-And-Travel/mpk-map-pack.md) - slots 0, 10 and 16.
- [Weather](../World-Areas-And-Travel/weather.md) - the weather slot.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 2 calls with 2 other topics</summary>

**Characters and objects** (explained on [event scenes](../Scripts-And-Script-Commands/event-scenes.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003775D0`](../World-Areas-And-Travel/mpk-map-pack.md) (on mpk map pack) | calls | [`0x0037AA90`](../EBP-Script-Files/ebp-lighting-lgt2.md) (on ebp lighting lgt2) |

**Story, events and hunts** (explained on [chocobos and airships](../World-Areas-And-Travel/chocobos-and-airships.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0035CA70`](map-sounds.md) | calls | [`0x0032AB60`](../Story-Events-And-Hunts/story-flags.md) Persistent flag: set primary (on story flags) |

</details>
