[Home](../../README.md) / [Sound and music](README.md) / Music

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Music: which track plays in an area, the chocobo and summon tracks, the crossfade when the area changes, and the saved track override | system | Sound and music | Music | How the area's music is chosen and changed: the once-per-zone step and its done bit, the four sources in order (the saved override, the field-to-track table with its story ladder, then the summon and chocobo tracks unless the track is boss music), the crossfade's one length and one volume, what happens when no track is chosen, the script verbs that set, read and test the area music, and the script music stream no shipped script uses. | 0x00261F90, 0x003EAA70, 0x00361010, 0x0030D9A0, 0x003614E0, 0x002DEE50, 0x0026A720, 0x0026DE20 |

## What the player sees

- Entering an area crossfades to its music, or keeps the music when the track is the same.
- Riding a chocobo or calling a summon plays their own track, except over boss music.
- Some story scenes pin a track that stays through area changes until a later scene releases it, and the pin is kept
  in the save.

## How it works

### When the area's music is chosen

The zone setup `0x0025D9E0` calls `0x00261F90`¹ for the zone being entered:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0025DB8E` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It returns when the zone's `+0x28` is not 0 or its done bit, `+0x10` bit `0x40`, is set. | `0x00261F96`-`0x00261FA7` |
| 2 | It runs `0x0037B4A0`. With `+0x17` bit `0x4` clear it sets `+0x10` bit `0x20` and calls `0x0037C910(1)`; with the bit set it runs `0x0035A490`, then `0x002E4000(0, 1)` and `0x002E3E20(0, 1)` while byte `0x02099DA0` is 0, then `0x0035AD40`. Its test of `+0x28` against 4 there never holds, because `+0x28` is 0 on this path. | `0x00261FB2`<br>`0x00261FB7`-`0x00261FC6`<br>`0x00261FD5`-`0x00261FFB`<br>`0x00261FD0` |
| 3 | It chooses music only when `+0x17` bit `0x80` is set. | `0x00262000` |
| 4 | It always sets the done bit on the way out, so the music is chosen once per zone. | `0x002620D5` |

### Which track

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The field id is payload `+0x1044`. | `0x0026200F`, `0x003148F0` |
| 2 | When payload `+0x1063` bit `0x40` is set, the track is the saved override at payload `+0x1534`; otherwise it is the field's track from the music table, `0x003EAA70`. | `0x0026201B`-`0x00262034` |
| 3 | Unless that track is boss music, the party control mode decides: summon mode makes it `0x5B`, chocobo mode `0x5A`. Summon mode is `0x0030D9A0` answering 1 and chocobo mode answering 2. | `0x00361010`, `0x00262041`<br>`0x0026204A`-`0x00262063`<br>`0x003135C0`, `0x00303EC0` |

The table, its story ladder and the boss-music bit are on [Music table](music-table.md).

### Starting the track

`0x003614C0(track, 0x78, 1)` starts the track at full volume through `0x003614E0`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002620A8` |

</details>

| Case | What happens |
|---|---|
| a music change is already pending, `0x022CBA58` | nothing; answers 0 |
| the track is already playing, `0x0215EF44` (`0x002DEC00`) | answers 2, and `0x002DEE50(current, 0x78, 0x7F)` fades it back to full volume (`0x002620BB`) |
| otherwise | schedules the change as a task with the track, the length and the volume, marks busy bit `0x40` (`0x003601B0(6)`) and answers 1; when `0x002F16B0` gives no task it leaves `0x022CBA58` 0 and answers 0 (`0x003615DB`-`0x003615FD`) |

`0x002DEE50(track, length, volume)` stores the volume at `0x0215EF4D` and passes the fade to the music controller through
`0x001DBCA0`; a negative track with nothing playing does nothing.

A negative track stands for the current track `0x0215EF44` in `0x002DEE50`, and when that is negative too the call ends
without the store¹. `0x001DBCA0(track, length, volume)` ends in
`0x00210A50(manager, track, length, volume)` with the manager `0x00210B30()` answers².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEE50`-`0x002DEE5C`, `0x002DEE6A` |
| ² | `0x002DEE5E`-`0x002DEE65`, `0x001DBCB6`-`0x001DBCD5` |

</details>

### No track

When no track is chosen and one is playing, `0x002DEE50(current, 0x78)` and `0x00361170(current, 0x78, 1)` fade it out¹. When nothing is playing, `+0x17` bit `0x80` is cleared². With bit `0x80` clear,
`0x00360D30` clears `0x022CBA60` and calls `0x002DE050` when it was set³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00262080`, `0x00262090` |
| ² | `0x00262097` |
| ³ | `0x002620C5`-`0x002620D0` |

</details>

### The change task

`0x003614E0` hands the change to one of two tasks, and `0x00361460` ends either one by clearing busy bit `0x40`:

- With `0x022CBA60` clear, `0x00360EE0` loads the track into a slot¹ and waits for it to be ready. With a
  track playing it crossfades to the new one²; with no track playing, it sets the volume³ and
  starts the track. When the task's release flag is set it then schedules the old track's end⁴.
- With `0x022CBA60` set, `0x00361340` fades the current track out⁵, waits until no track is
  current, then loads, sets the volume and starts the new one the same way. When no track is current,
  `0x003614E0` first runs `0x00360D70`, which empties every ready slot and marks the others for release, and gives the
  task a length of 0⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361630` |
| ² | `0x002DEC30` |
| ³ | `0x002DEE30` |
| ⁴ | `0x00361170` |
| ⁵ | `0x002DEE50`, `0x00361170` |
| ⁶ | `0x00361530`-`0x00361539` |

</details>

Both tasks call the load `0x00361630` once and go on to the wait whatever it answers¹. When both loadable slots hold other tracks, the load is refused and the task waits for a slot
that nobody fills: the change stays pending until something else loads that track.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00360F3A`-`0x00360F41`, `0x003613D9`-`0x003613DF` |

</details>

The start is fresh¹ when the top byte of the task word is 0, and from the track's resume point² otherwise; `0x003614C0` passes 0, so area music always starts fresh.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DED30` |
| ² | `0x002DEDB0` |

</details>

`0x003614E0(track, length, a3, a4, a5)` builds the task word `+0x28` as
`(a5 << 24) | ((a4 & 0xFF) << 16) | (track & 0xFFFF)`¹: the track in the low 16 bits, the
low byte of `a4` under mask `0xFF0000` and the low byte of `a5` in the top byte.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361599`-`0x003615C5` |

</details>

It keeps `length` at `+0x30` and `a3` at `+0x38`,
zeroes `+0x00` and the word `+0x1C`, and stores the end routine `0x00361460` at `+0x08`, the step routine at `+0x10`
and the task length at `+0x04`: 8 for `0x00361340`, 5 for `0x00360EE0`¹. `0x003614C0` passes its
own third argument as `a3`, `0x7F` as `a4` and 0 as `a5`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036154C`-`0x003615D7` |
| ² | `0x003614C4`-`0x003614CA` |

</details>

`0x00361170(track, length, release)` marks the track's slot as fading and schedules `0x00361080` after `length / [0x01F3DA18] + 1` passes¹, that is after `length`
sixtieths of a second.
`0x00361200(length, release, fade)` does the same for every slot whose state is not 0, taking 120 frames for a negative
length². When `0x00361080` runs it calls the stop `0x002DEDE0` with the slot's own
index, byte `+0x03`, which names no shipped track.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361186`-`0x00361194` |
| ² | `0x0036121E`-`0x0036122B`, `0x00361246` |

</details>

With the release flag and the fading bit it then stops and frees the slot's track¹, or marks a
slot still loading for release.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEDE0`, `0x002DEC20` |

</details>

For each such slot `0x00361200` first calls `0x002DEE50(track, 0x78, 0)` when its third argument is not 0¹. It then takes a task from `0x002F16B0` and skips the slot when it gets no task. The task gets
the routine `0x00361080` at `+0x08`, 0 at `+0x00` and `+0x10`, the dword `0x10001` at `+0x1C`, the passes
`length / 0x00184950() + 1` at `+0x04`, the track at `+0x28` and the release flag at `+0x30`². It
sets bit `0x2` of the flags of the first slot in use that holds that track³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361250`-`0x0036125E` |
| ² | `0x00361263`-`0x003612AD` |
| ³ | `0x003612B0`-`0x003612FB` |

</details>

### Track slots

The script music verbs load tracks into four slots at `0x022CB9F0` (layout below):

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x00361630(track)`, from `musicread` `0x229` and the begin of `musicplay` `0x22B`, keeps a slot already holding the track and clears its two flag bits. A new track takes the first free slot only when that is slot 0 or 1, asks the music controller for a load id and sets state 4. | `0x00341710`<br>`0x00342770`<br>`0x0036169A`<br>`0x001DBB80` |
| 2 | The pump `0x00360B50` sets state 5 once the load id is done, and empties a ready slot whose bit `0x1` is set: it stops the track and frees its bank. States 1 and 2 step to a load. | `0x002DEE90`<br>`0x002DEDE0`<br>`0x002DEC20`, `0x00210960` |
| 3 | `0x00360DD0` marks every slot except the current track's for release, emptying ready ones at once. |   |

Both verbs load nothing while the caller's manager is skipped¹, and both call `0x00314D40(1)` before
`0x00361630(track)` when `0x00360C20(track)` answers below 0, that is when no slot holds the track². `0x00342770` then keeps the track in the scratch word `+0x00` and the slot index
`0x00361480(track)` answers in the dword `+0x04`, clears the low four bits of the byte `+0x02`, bit `0x40` of the byte
`+0x03` and the dword `+0x0C`, and ends in `0x0025D5D0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00267310` |
| ² | `0x0034172B`-`0x0034174B`, `0x003427B6`-`0x003427D6` |
| ³ | `0x003427E9`-`0x00342828` |

</details>

`0x00360C20`, `0x00361480` and `0x00361030` find a track's slot by number and answer its state, its index or its address;
`0x00360C00` answers a slot's state by index. `musicreadsync` `0x22A` waits while its slot's state is neither 0 nor 5¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00341F90` |

</details>

The slots open one block, `0x022CB9F0`-`0x022CBA63`, which `0x00360C70` sets up at boot (called from `0x00266D10` at
`0x00266DD3`). It gives each slot its index and state 0¹, then clears the rest of the block²: the pointer to the track flag file at `0x022CBA50`, two bytes per track with bit `0x1` the boss-music
bit, read by `0x00361010` and stored by the file's load completion `0x00360B40` (`0x00360B42`;
[Music table](music-table.md)); the pending music change `0x022CBA58`; and the fade-out flag `0x022CBA60`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00360C90`-`0x00360C9F` |
| ² | `0x00360CAE`-`0x00360CBE` |

</details>

### Fresh starts and resume points

The music controller keeps one resume point per track number in the object manager: the position at `+0x3D8` and a
set flag at `+0x7D8`, 256 each ([Audio manager](audio-manager.md)). `0x00222A40` stores the driver's position¹ through `0x00221720`; `0x002228A0` starts from a stored point, read by `0x00221100` and `0x00220DA0`, and clears it². The calls in front of it:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A91D0` |
| ² | `0x00221280` |

</details>

| Call | Does |
|---|---|
| `0x002DEC30(track, length)` | clears the track's point and crossfades to it over `length` (`0x00218AE0`); the other tracks fade out |
| `0x002DEC80(track, section)` | full volume, clears the point and starts from section `section` (`0x00218C10`) |
| `0x002DED30(track)` | clears the point and starts at once (`0x00218C40`) |
| `0x002DECE0(track)` | full volume, clears the point and starts at once; `musicplay`'s result `0x00342F80` uses it for a play with no section and no flags in `+0x02` & `0xF` (`0x00342FAF`-`0x00342FC1`) |
| `0x002DED70(track)` | full volume and starts at once, from the point when one is stored |
| `0x002DEDB0(track)` | starts at once, from the point when one is stored |
| `0x002DEDD0()` | stores the current track's point (`0x00218D00`) |
| `0x002DEDE0(track)` | stores the point when the track is current, then stops it (`0x00218D70`) |
| `0x002DEE30(track, volume)` | sets the volume at once (`0x00222B20`) |
| `0x002DEC20(track)` | frees the track's banks (`0x00218A30`) |

`0x002228A0(bank, a, section, length)` takes the state of the bank's sound `+0x38` from `0x007A7010`. State 2 does
nothing. State 3 calls `0x007A7A20(sound, 0.0, -1)` and nothing more. State 0 first calls
`0x007A86E0(x + 8, sound, 0, 0, 0, 0)`, x being what `0x00221D10(bank)` answers; it and every other state go on to the
start¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002228D1`-`0x0022294B` |

</details>

The start asks `0x00221100` whether a point is stored for the track at the bank's dword `+0x50`. A section above 0 calls
`0x007A92C0(sound, pair, 1.0, version, 0)`, the pair being the words `section - 1` and 0; the stored point is then
neither used nor cleared¹. Otherwise it calls `0x007A93A0(sound, version, 0, fade, position)`
with a fade of `(float)length / 60.0` seconds. The position is what `0x00220DA0` answers, cleared afterwards with
`0x00221280`, when a point is stored, and 0.0 when not².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222950`-`0x00222998` |
| ² | `0x0022299F`-`0x00222A00` |

</details>

`0x007A91D0(handle)` answers 0.0 for a handle whose qword is 0. Otherwise, inside the critical section at `0x02EADC40`,
which `0x007B7950` answers, it looks the sound up with `0x007A9160` and `0x007B77E0` and answers what `0x007C6490(sound)`
answers, or 0.0 when there is no sound¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A91D6`-`0x007A9240` |

</details>

Each starting call makes the track current at `0x0215EF44`. A stop with `0x002DEDE0` therefore leaves a point that a
later `0x002DED70` or `0x002DEDB0` continues from.

`0x002DEC30(track, length)` calls `0x001DBC10(track)` for any track, and `0x001DBB50(track, length)` only for a track of 0
or more; it then stores the track at `0x0215EF44`, a negative one too¹.
`0x002DEC80(track, section)` does the same with `0x001DBBA0(track, section)`², and
`0x002DED70(track)` calls `0x001DBBD0(track)` only for a track of 0 or more and stores the track³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEC3E`-`0x002DEC50` |
| ² | `0x002DECAD`-`0x002DECC1` |
| ³ | `0x002DED97`-`0x002DEDA2` |

</details>

The full volume of `0x002DEC80` and `0x002DED70` is the byte `0x7F` at `0x0215EF4D` and `0x001DBC70(track, 0x7F)`. For a
negative track both take the current track instead, and skip the two when that is negative as well¹. `0x002DEE30(track, volume)` picks the track the same way, stores the
volume byte at `0x0215EF4D` and ends in `0x001DBC70`². `0x002DEBE0(track)` answers the track itself
when it is 0 or more and the current track otherwise³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEC8E`-`0x002DECA8`, `0x002DED78`-`0x002DED92` |
| ² | `0x002DEE30`-`0x002DEE44` |
| ³ | `0x002DEBE0`-`0x002DEBE9` |

</details>

### Skipped scenes

While an event manager's skip mask is set¹, the music verbs play nothing:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00267310` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | They record the track they would leave playing, a second value and the resume flag at `0x022CB9B0`-`0x022CB9B8`; `musicstop` records no track. | `0x00360960`<br>`0x00345010` |
| 2 | `skipexec` stores the current track's point and records it with the resume flag set. `0x00360880` runs `0x00360710` for the first armed skip of each of managers 1-3. | `0x00360710`<br>`0x002DEDD0`<br>`0x022CB9C4` |
| 3 | The skip-end stage `0x003608D0` starts the recorded track through `0x003614E0` with a 16-frame change, or only sets its volume when it already plays. |   |
| 4 | `getnowmusicno` `0x0363` answers the recorded track `0x022CB9B0` while the skip mask is set, and otherwise the current track `0x0215EF44` (`0x002DEBE0(-1)`, `0x003549FA`-`0x003549FD`). | `0x003549D0`<br>`0x003604C0` |

The record is three dwords that `0x00360960(track, section, resume)` stores¹; it ends in
`0x002DE7F0(0x7F)`². The skip-end stage
reads the track and the resume flag³; no instruction reads the second
word:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00360960`-`0x00360971` |
| ² | `0x00360966`, `0x00360978` |
| ³ | `0x003608D4`, `0x003608E7`, `0x003608F9`, `0x0036090F` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x022CB9B4` | `i32` | 0 (zero-filled tail of `.data`) | the recorded section. While a skip runs, `musicplay`'s result `0x00342F80` records its argument `+0x0C`, the section an unskipped play hands to `0x002DEC80` (`0x00342FB5`, `0x00342FE6`); the other verbs and `skipexec` record 0 | `0x00360960` (`0x0036096B`), from `0x00342F80`, `0x00343C60`, `0x00345010`, `0x00345B60`, `0x00346C00` and `0x00350EC0`; `0x00360710`, 0 (`0x00360785`, `ebp` 0 from `0x00360720`) | no other RIP-relative, image-base-relative or address-forming reference names it |

### The music version

The Config option for the music version ([Game settings](../Saving-Loading-And-Settings/game-settings.md)) reaches the
manager through `0x002DF530(version, live)`, which clamps it to 0-2. `0x002109F0` keeps it at manager `+0x30`; when it
changes while a track is current and `live` is set, `0x00218DC0` sends each of that track's banks action `0x26` with the
new version and 4.0¹. `0x002228A0` passes manager `+0x30` to the driver's play calls², so every start uses the chosen version.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222AD0` |
| ² | `0x007A93A0`, `0x007A92C0` |

</details>

### The saved override

| Verb | Id | Body | Does |
|---|---|---|---|
| `setnowmapmusicno` | `0x471` | `0x00345E70` -> `0x0026A720` | a track sets payload `+0x1063` bit `0x40` and `+0x1534`; a negative value clears both |
| `getnowmapmusicno` | `0x470` | `0x00345760` -> `0x0026DE00` | the area's track as chosen above, with the summon and chocobo tracks |
| `getnowmapmusicno_47a` | `0x47A` | `0x00345400` -> `0x0026DE00` | the same; a non-zero argument leaves out the summon and chocobo tracks (`0x0026DE20`) |
| `isbossmusic` | `0x47B` | `0x00349E10` -> `0x00361010` | the track's boss-music bit |

`0x0026DE00(v)` is `0x0026DE20(v, field id)`, the field id being what `0x003148F0()` answers¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026DE08`-`0x0026DE16` |

</details>

The shipping scripts call `setnowmapmusicno` 1,393 times, 229 of them with -1, `getnowmapmusicno` 1,346 times,
`getnowmapmusicno_47a` 1,925 times and `isbossmusic` 591 times.

### The script music stream

The verbs `bgmstreamread` `0x448` to `getbgmstreamstatus` `0x44F` drive a separate streamed-music player. No story
script calls any of the eight; the developer menu `bin/ctrl` calls all eight (lines 443-456 and
811-814), and the developer verb `debug_bgmstream` `0x201E`¹ is the only other entry.
`usebgmstream` `0x44D`² sizes its buffer: `0x003EACA0` rounds the request up to 64 KiB, with at least
`0x30000` bytes, allocates it under the name `BGMSTR`, and `0x003EB180` keeps the buffer and the size at `0x02B5E0E8`
and `0x02B5E0F0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0050C7F0` |
| ² | `0x003557C0` |

</details>

`bgmstreamplay` `0x44A` is a jump¹ to `0x003EB150`: while
the stream is armed (byte `0x02B5E111` non-zero) and its state byte `0x02B5E110` is 5, it sets the state to 6; in any
other state it changes nothing.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00354D60` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

A track slot, `0x18` bytes, four at `0x022CB9F0` (`0x00360C70` sets them up):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8` | state | 0 free, 3 load asked, 4 loading, 5 ready (`0x00360B50`) |
| `+0x01` | `u8` | track | the track number |
| `+0x02` | `u8` | flags | bit `0x1` empty the slot when ready, bit `0x2` fading out (`0x00361170`) |
| `+0x03` | `u8` | index | the slot's own index, returned by `0x00361630` |
| `+0x08` | `void*` | handle | 0 when a load is issued (`0x00360BCA`, `0x003616B9`); when the load reports done (`0x002DEE90` answers 0) the slot becomes ready and a handle here goes to `0x003697F0` (`0x00360BA3`-`0x00360BBC`) |
| `+0x10` | `u32` | issueClear | set to 0 with `+0x08` each time a load is issued, before `+0x14` takes the new load id: by the per-frame step `0x00360B50` for a slot in state 2 (`0x00360BCE`, base `0x022CB9F1`, so `[rbx + 0xF]` is slot `+0x10`) and by `0x00361630` when it takes a free slot (`0x003616BD`) |
| `+0x14` | `u32` | loadId | the music controller's load id (`0x00361630`) |

The script music stream's reader, one record at `0x02B5E0E0` in the zero-filled tail of `.data`. `0x003EB050` resets it¹, `0x003EB100` arms it² and `0x003EADE0` steps it through states 1 to 8
(jump table `0x003EAFEC`); `0x003EAD10` releases it (jump table `0x003EAD98`). Each field is a global of its own, at
`0x02B5E0E0` plus its offset; the lines below name the address of each field from `+0x14` to `+0x2C` and of `+0x33`,
and the paragraphs above name `0x02B5E0E8`, `0x02B5E0F0`, `0x02B5E110` and `0x02B5E111`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EB052`-`0x003EB096` |
| ² | `0x003EB10C`-`0x003EB139` |

</details>

`0x003EADE0(record)` answers 1 when the call issued a file read and 0 otherwise. It answers 0 at once when the stream is
not armed or the state is outside 1 to 8; state 5 does nothing¹. State 1 takes the
file's size, lowers `ringBytes` to it, issues the first read of `ringBytes` bytes into the ring and sets state 2; its
cursor is `ringBytes % ringBytes`, so 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EADF4`-`0x003EAE20`, `0x003EAFD8` |
| ² | `0x003EAE22`-`0x003EAE69` |

</details>

State 2 waits for the read; when it is done it opens the stream in the same call,
`0x002DF660(record + 0x18, ring, ringBytes)`, and sets state 4, so state 3 is stored only for the length of that call¹. State 4 sets state 5 once the open is done². State 6 calls
`0x002DF680(stream, pan, volume)`, clears `openLoadId` and sets state 7³. State 8
sets state 7 once the refill's read is done⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EAE7C`-`0x003EAEA5` |
| ² | `0x003EAEB9`-`0x003EAEC9` |
| ³ | `0x003EAEDF`-`0x003EAEF3`, `0x003EAFD4` |
| ⁴ | `0x003EAFC9`-`0x003EAFD4` |

</details>

In state 7, once `bytesRead` has reached `fileBytes`, the record waits until `0x002DF630(stream)` answers 0 and then
clears `armed`, with the state left at 7¹. Before that it asks `0x002DF600(ring, ringBytes)` how
many bytes are free. Fewer than `0x10000` refills nothing. Otherwise the refill's length is the free bytes, cut at the
end of the ring, `ringBytes - ringCursor`, and then at the end of the file, `fileBytes - bytesRead`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EAEF8`-`0x003EAF10` |
| ² | `0x003EAF26`-`0x003EAF5B` |

</details>

A length of 0 ends the call. Otherwise it issues the read
`0x0032E780(kind, fileIndex, ring + ringCursor, length, options)`, the options being `0x28` zeroed bytes with
`bytesRead`, the file offset, in the first dword. It then raises `bytesRead` by the length, sets state 8 and stores
`bytesRead % ringBytes` as the new cursor¹. The first read of state 1 passes 0 in place of the
options².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EAF5D`-`0x003EAFB6` |
| ² | `0x003EAE47` |

</details>

`0x003EAD10(record)` does nothing but clear `+0x31` when the stream is not armed or its state is outside 1 to 8¹. States 1 and 2 call `0x0032E520(0)` and clear `+0x31`².
States 3 to 5 wait for the open: while `0x002DEE90(openLoadId)` answers other than 0 they call `0x0035EA30(0)`³. State 8 calls `0x0032E520(0)`⁴. States 3 to 8 then stop the stream with
`0x002DF690(stream)` when `+0x18` is not 0, and clear `+0x31`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EAD16`-`0x003EAD28`, `0x003EAD8D` |
| ² | `0x003EAD3F`-`0x003EAD46` |
| ³ | `0x003EAD50`-`0x003EAD76` |
| ⁴ | `0x003EAD7A` |
| ⁵ | `0x003EAD81`-`0x003EAD8D` |

</details>

`0x003EB0A0()` answers 1 while the stream is armed, `0x02B5E111`, and its state `0x02B5E110` is neither 0 nor 5, and 0
otherwise¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EB0A0`-`0x003EB0C1` |

</details>

`BgmStream` (`0x38` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i32` | readId | the file request id from `0x0032E780` (`0x003EAE59`, `0x003EAFA7`), waited on with `0x0032E4D0` in states 2 and 8 (`0x003EAE7C`, `0x003EAFC9`); -1 when idle (`0x003EB060`, `0x003EB12F`) |
| `+0x04` | `u8[4]` | pad04 | written only by the reset's qword store `0x003EB059`; read by no instruction; nothing fixes its width |
| `+0x08` | `void*` | ring | the ring buffer usebgmstream allocates (`0x003EB180`); read by every read and by the stream open (`0x003EAE3D`, `0x003EAE97`, `0x003EAF29`, `0x003EAF67`); freed by `0x003EB010` (`0x003EB02A`) |
| `+0x10` | `i32` | ringBytes | the ring's size (`0x003EB187`); state 1 lowers it to the file size (`0x003EAE36`) |
| `+0x14` | `i32` | openLoadId | global `0x02B5E0F4`: the load id of the stream open: state 3 stores the return of `0x002DF660` (`0x003EAEA0`); state 4 waits until `0x002DEE90` reports it done (`0x003EAEB9`), and so does the release in states 3-5 (`0x003EAD50`, `0x003EAD6C`); 0 once play starts (`0x003EAEF0`); zeroed by `0x003EB050`'s qword store at `+0x10` (`0x003EB081`) and `0x003EB100`'s qword store (`0x003EB122`) |
| `+0x18` | `u32` | stream | global `0x02B5E0F8`: the spoken-line stream's handle, written by `0x0021D770` (`0x0021D7C0`) through the address state 3 passes to `0x002DF660` (`0x003EAE93`); read by play `0x002DF680` (`0x003EAEE8`), the still-playing query `0x002DF630` in state 7 (`0x003EAF00`) and the release's stop `0x002DF690` when not 0 (`0x003EAD81`); zeroed by `0x003EB050` (`0x003EB088`) and by `0x003EB100`'s qword store at `+0x14` (`0x003EB122`) |
| `+0x1C` | `i32` | kind | global `0x02B5E0FC`: `0x24`, the file kind (`0x003EB10C`); zeroed by `0x003EB050`'s qword store at `+0x18` (`0x003EB088`); read for the size query and every read (`0x003EAE26`, `0x003EAE44`, `0x003EAF8C`) |
| `+0x20` | `i32` | fileIndex | global `0x02B5E100`: the kind-`0x24` file's index, `0x003EB100`'s argument (`0x003EB129`) from bgmstreamread (`0x0035469E`); read for the size query `0x0032E400` (`0x003EAE22`) and every read `0x0032E780` (`0x003EAE41`, `0x003EAF6E`); zeroed by `0x003EB050` (`0x003EB08F`) |
| `+0x24` | `i32` | fileBytes | global `0x02B5E104`: the file's size from `0x0032E400` (`0x003EAE2E`); 0 when armed (`0x003EB11C`); zeroed by `0x003EB050`'s qword store at `+0x20` (`0x003EB08F`); read by state 7 (`0x003EAEF8`) and to cut a refill at the end of the file (`0x003EAF4F`) |
| `+0x28` | `i32` | bytesRead | global `0x02B5E108`: bytes read so far: state 1 sets it to ringBytes, the length of the first read (`0x003EAE5E`), and each refill adds its length (`0x003EAF9F`); zeroed by `0x003EB050` (`0x003EB096`); state 7 ends the stream once it reaches fileBytes (`0x003EAEFB`); read for the refill's length and file offset (`0x003EAF4C`) and the new cursor (`0x003EAFA9`) |
| `+0x2C` | `i32` | ringCursor | global `0x02B5E10C`: bytesRead modulo ringBytes, where the next read lands (`0x003EAE69`, `0x003EAFB6`); 0 when armed (`0x003EB116`); zeroed by `0x003EB050`'s qword store at `+0x28` (`0x003EB096`); read for the refill's length (`0x003EAF39`) and its place in the ring (`0x003EAF61`) |
| `+0x30` | `u8` | state | 1 size and first read, 2 wait, 3 open, 4 wait for the open, 5 ready, 6 play (set by bgmstreamplay `0x003EB150`), 7 refill, 8 wait for the refill |
| `+0x31` | `u8` | armed | 1 while the stream is in use: set with the state by the word store `0x101` (`0x003EB139`); cleared by the reset (`0x003EB06A`), the release (`0x003EAD46`, `0x003EAD8D`) and by state 7 when the whole file is read and the stream has stopped (`0x003EAF10`); read by `0x003EAD10` (`0x003EAD16`), `0x003EADE0` (`0x003EADF4`), `0x003EB0A0`, `0x003EB0D0` (`0x003EB0E0`) and `0x003EB150` |
| `+0x32` | `u8` | pan | `0x40` (`0x003EB06A`), passed to `0x002DF680` at play (`0x003EAEE4`) |
| `+0x33` | `u8` | volume | global `0x02B5E113`: `0x7F` (`0x003EB073`), stored after the reset's qword store at `+0x30` zeroes it (`0x003EB052`); passed to `0x002DF680` at play (`0x003EAEDF`) |
| `+0x34` | `u8[4]` | pad34 | written only by the reset's qword store `0x003EB052`; read by no instruction; nothing fixes its width |

</details>

## Modding notes

- The crossfade length `0x78` and the volume `0x7F` are immediate operands at `0x0026207C`, `0x00262085`, `0x0026209D` and
  in `0x003614C0`.
- Clearing a zone's done bit, `+0x10` bit `0x40`, makes the next call choose the music again.
- The saved override survives saving and loading, because it is payload bytes `+0x1063` and `+0x1534`.

## Related

- [Music table](music-table.md) - the field-to-track table and the boss-music bit.
- [Audio manager](audio-manager.md) - the music controller and its resume table.
- [Sound banks](sound-banks.md) - the `.mab` track files.
- [Zone changes](../World-Areas-And-Travel/zone-changes-and-mapjump.md) - the field id and the zone setup.
- [Chocobos and airships](../World-Areas-And-Travel/chocobos-and-airships.md) - chocobo mode.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 2 calls with 2 other topics</summary>

**Engine core** (explained on [game application](../Engine-Core/game-application.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00266D10`](../Engine-Core/frame-update-order.md) (on frame update order) | is called by | [`0x0022A0B0`](../Saving-Loading-And-Settings/languages.md) (on languages) |

**Saving, loading and settings** (explained on [resource arena and relocation](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0032E4D0`](../Graphics/effect-file-loading.md) (on effect file loading) | is called by | [`0x00280140`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar) |

</details>
