[Home](../../README.md) / [Sound and music](README.md) / Music table

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Music table: the file that names each area's music track, how the story changes it, and the boss-music flags | format | Sound and music | Music | The music control file musicctrl.bin and the track flag file musicinfo.bin: where each is loaded and kept, the page and run layout of the field-to-track table and its in-place rebase, the lookup with its story-counter ladder, the boss-music bit that keeps a track through chocobo and summon music, every run of the shipped table with its zones, track and ladder, and what an edit changes. | 0x00379D20, 0x003EAB60, 0x003EAB90, 0x003EAA70, 0x02B5E0D0, 0x00360C70, 0x022CBA50, 0x00361010 |

## What the player sees

- Each area has its own music, and areas next to each other often share a track.
- Some areas change their music as the story moves on, or fall silent for a stretch of it.
- Boss music keeps playing while riding a chocobo or with a summon out; other tracks give way to the chocobo or
  summon music.

## Where it comes from

### The music control file

`musicctrl.bin` is kind 9 file `0x20`, `PS2Data\image\ff12\in\common\musicctrl.bin` in the `in` path table¹; a `ch` copy holds the same bytes. The boot loader `0x00379D20` reaches `0x003EAB60` with a jump², and `0x003EAB60` requests the whole file and keeps the pointer at `0x02B5E0D0`. The completion
`0x003EAB90` adds the file's own address to every non-zero page offset³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01E12660` |
| ² | `0x00379D32` |
| ³ | `0x003EAB90`-`0x003EABD6` |

</details>

### The track flag file

`musicinfo.bin` is kind 9 file 6 (`PS2Data\image\ff12\in\common\musicinfo.bin`). `0x00360C70` requests it into heap 5¹, and its completion `0x00360B40` keeps the pointer at `0x022CBA50`. `0x00361010(track)` answers bit `0x1` of
the track's first byte, or 0 for a negative track or no file.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00360C70` |

</details>

`0x00360C70` first sets up the four track slots and clears `0x022CBA50` ([Music](music.md)), then asks the size table
for the file (`0x0032E400(9, 6)`, `0x00360CA9`). A negative size requests nothing and leaves the pointer 0¹; otherwise it allocates that size in heap 5 (`0x0036C1D0(5, 5)`, `0x0036A190`, `0x0036C140`) and requests
the file through `0x0032E620` with the completion `0x00360B40`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00360CC6` |
| ² | `0x00360CC8`-`0x00360D19` |

</details>

`musicctrl.bin` gives each field id a track, plus a ladder of story-counter values that switch it to another track, or
to silence, as the story moves on. `musicinfo.bin` holds one entry per track, and its boss-music flag keeps that track
playing when the chocobo or summon music would otherwise take over.

## Layouts

All multi-byte fields are little-endian. The two-byte fields of runs and rungs are read a byte at a time, byte
`+1` shifted above byte `+0`¹, so they need
no alignment.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EAAA5`-`0x003EAAB4`, `0x003EAAD6`-`0x003EAAE5`, `0x003EAB20`-`0x003EAB2A` |

</details>

Offsets in each table below are from the start of its own structure: the header, a run, a rung or a
`musicinfo.bin` entry. A page offset is from the start of `musicctrl.bin`: `0x003EAB90` adds the file's address to
each one that is not 0¹, and there are `(maxField + 127) / 128` of them². A page's first run is at its offset. A run's rungs follow its 4 bytes, 3 bytes each³, and the next run starts at the run plus `4 + 3 * rungs`⁴. Track
*t*'s entry in `musicinfo.bin` is at file offset `2 * t`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EABB6`-`0x003EABC1` |
| ² | `0x003EAB9A`-`0x003EABA7` |
| ³ | `0x003EAB07`, `0x003EAB39` |
| ⁴ | `0x003EAACB`-`0x003EAAD3` |
| ⁵ | `0x00361023` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `char[4]` | magic | "MUS0"; no code tests it: the bytes occur nowhere in the executable |
| `+0x04` | `i32` | maxField | 1311, the highest field id |
| `+0x08` | `u32[11]` | pageOffset | one page per 128 field ids; 0 for a page with no runs |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u16` | fields | mask `0x7FF` the first field id, mask `0xF800` how many more follow |
| `+0x02` | `u8` | rungs | ladder steps after the run |
| `+0x03` | `u8` | track | the track, 0 for no track |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u16` | above | a story counter value |
| `+0x02` | `u8` | track | the track once the counter is above it, 0 for no track |

`musicinfo.bin` is 256 entries of two bytes, one per track:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8` | flags | bit `0x1` boss music |
| `+0x01` | `u8` | b01 | read by no code: `0x00361010` is the only reader of the file's pointer |

### The lookup

`0x003EAA70(field)` gives the track for a field id:

1. A field above `maxField` gives -1 (no track).
2. The page is `field / 128`; a page offset of 0 gives -1.
3. It walks the page's runs while their first field is not above the id, skipping each run's rungs, and stops at the
   run that covers the id; no run gives -1.
4. It starts from the run's track and walks the rungs in order: while the story counter is above a rung's value, the
   rung's track replaces it.
5. Track 0 becomes -1.

The story counter is read through `FieldData_GetVariable0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EAA78` |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| | |
|---|---|
| runs | 291 in 11 pages; 122 cover more than one field, the largest 23 |
| field ids covered | 726 of 0-1,311; 19 of them have no zone, and two zones have no run, field 0 `tst_a01` and 869 `alc_z04` |
| runs with a ladder | 48, with 133 rungs, at most 6 on one run |
| ladders ending in `above 11000: no track` | 41 |
| distinct tracks | 69, every one a shipped `musicNNN.win.mab` |
| runs with no track | 41 |
| boss-music tracks in `musicinfo.bin` | 18: 10, 11, 33, 36, 51, 69, 70, 71, 95, 96, 97, 101, 102, 113, 205, 206, 207, 213 |

One shipped ladder does not rise: field 866, `alc_z01`, has `above 1950: no track; above 1658: 75; above 1973: 22`, so its
1,658 rung acts only once the counter is past 1,950.

[`music-table.tsv`](music-table.tsv) lists every run. One example, `bul_b02` (field 742), plays track 75, then no
track above story counter 1,976, 39 above 1,982, no track above 2,200, 31 above 2,250, 59 above 2,350 and no track
above 11,000.

The `track_titles` and `zone_names` columns name each run's tracks and maps: the example run's tracks are 75 (52_FinalFantasyXII-SeekingPower), 39 (62_FinalFantasyXII-AbandoningPower), 31 (04_FinalFantasyXII-AuditoryHallucination), 59 (65_FinalFantasyXII-TheWhiteRoom).

### Columns of music-table.tsv

| Column | Meaning |
|---|---|
| `first_field`, `last_field` | the field ids the run covers |
| `zones` | one zone name per field id, in order, from the `us` zone path table at `0x01EE23A0`; `-` for an id with no zone |
| `track` | the run's track, or `no track` |
| `ladder` | the rungs as `above <counter>: <track>`, in order |
| `kept_in_modes` | the run's boss-music tracks, which chocobo and summon music do not replace |
| `offset` | the run's file offset in `musicctrl.bin` |
| `page` | the page whose offset leads to the run |
| `track_titles` | each track the run and its ladder name, with the title in section 0 of its music file ([Sound banks](sound-banks.md), [`sound-music-bank-files.tsv`](sound-music-bank-files.tsv)); `-` for a run with no track |
| `zone_names` | the map and region of each zone in `zones`, in order ([Zone asset list](../World-Areas-And-Travel/zone-asset-list.md)); for the four `ttl` zones, whose map name entry is empty, what the zone shows; `-` for an id with no zone |

### Each area's track by story stage and mode

[`music-resolved.tsv`](music-resolved.tsv) gives every field id's track for each stretch of the story counter, as
`0x003EAA70` resolves the table: 869 rows for the 726 field ids. The counter is read signed¹, so `end` is
32,767 and a negative counter plays what 0 plays. Field 742 `bul_b02` plays 75 to 1,976, no track to 1,982, 39 to
2,200, no track to 2,250, 31 to 2,350, 59 to 11,000 and no track after; field 866 `alc_z01` plays no track to 1,950,
75 to 1,973, 22 to 11,000 and no track after.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EAB10` |

</details>

The music that plays is decided at `0x00261F90`: the saved override replaces the table's track while payload `+0x1063`
bit `0x40` is set¹. A boss-music track stays². Any other track, and no track³, gives way to the summon track 91 (`0x5B`, `0x00262053`) in summon mode, or else to the chocobo track
90 (`0x5A`, `0x00262063`) in chocobo mode. 12 rows keep a boss track: fields 357, 552, 777, 933-936, 1150, 1246, 1291,
1302 and 1311.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026201B`-`0x00262029` |
| ² | `0x00262041` |
| ³ | `0x0026203D` |

</details>

### Columns of music-resolved.tsv

| Column | Meaning |
|---|---|
| `field` | the field id |
| `zone` | the field id's zone, as in [`music-table.tsv`](music-table.tsv); `-` for an id with no zone |
| `counter_from`, `counter_to` | the first and last story counter value of the stretch; `end` is 32,767 |
| `track` | the track the table gives, or `no track` |
| `on_chocobo` | the track in chocobo mode and the instruction that picks it |
| `with_summon` | the track in summon mode and the instruction that picks it |

### Zone-script music calls

[`music-script-overrides.tsv`](music-script-overrides.tsv) lists the 21,825 music verb calls in the `us` zone
scripts, in 327 of the 769 zones. It leaves out the helper actors many zones share, which are on
[Shared zone-script actors](../Story-Events-And-Hunts/shared-zone-script-actors.md). 21,503 calls sit under
a story counter, flag or other test, 2 only inside an endless loop and 320 under no test; 18,700 are the 187 calls of
each of the 100 Trial Mode zones. Every track number of 0 or more that a call passes is a shipped `musicNNN.win.mab`.

For `musicstop`, `musicclear`, `musicfadeout`, `musicfadeout_231` and `musictrans`, a track of -1 is the current
track¹. `musicread` and `musicplay` with -1 load nothing², and `musicreadsync` with -1 does
not wait³. `setnowmapmusicno` is called 1,363 times; its 229 calls with -1 clear the saved override
(`0x00345E70` -> `0x0026A720`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DEC00` |
| ² | `0x00361639` |
| ³ | `0x00341FA3` |

</details>

| Verb | Call id | Calls | What it does |
|---|---|---|---|
| `musicread` | `0x229` | 4,097 | loads a track into a music slot (`0x00341710` -> `0x00361630`) |
| `musicreadsync` | `0x22A` | 2,296 | waits while the track's slot state is neither 0 (free) nor 5 (ready) (`0x00341F90`, `0x00360C00`) |
| `musicplay` | `0x22B` | 3,081 | loads and starts a track (`0x00342770`, `0x00342F80`) |
| `musicstop` | `0x22C` | 2,189 | stops a track and keeps its resume point (`0x00345010` -> `0x002DEDE0`) |
| `musicclear` | `0x22D` | 2,083 | frees a track's slot (`0x00345600` -> `0x00360E50`) |
| `musiccrossplay` | `0x22E` | 42 | changes the music to a track (`0x00347A50`) |
| `musiccrossplay_22f` | `0x22F` | 99 | changes the music to a track with a length and release (`0x00346C00`) |
| `musicfadeout` | `0x230` | 2,063 | fades a track out (`0x00346460`) |
| `musicfadeout_231` | `0x231` | 348 | fades a track out and ends it (`0x00345B60` -> `0x002DEE50`, `0x00361170`) |
| `musicclearall` | `0x240` | 107 | frees every music slot (`0x0034BB00` -> `0x00360D70`) |
| `musictrans` | `0x2C7` | 338 | sets a track's volume over a length (`0x00340260` -> `0x002DEE50`) |
| `getnowmusicno` | `0x363` | 413 | reads the current track (`0x003549D0`) |
| `musicreplay` | `0x364` | 1 | plays a track again (`0x00344410` -> `0x00342770`) |
| `musicplaysync` | `0x3A2` | 114 | waits while a track plays (`0x003508E0`) |
| `getnowmapmusicno` | `0x470` | 647 | reads the area's track (`0x00345760` -> `0x0026DE00`) |
| `setnowmapmusicno` | `0x471` | 1,363 | saves or clears the area's override (`0x00345E70` -> `0x0026A720`) |
| `getnowmapmusicno_47a` | `0x47A` | 331 | reads the area's track, mode tracks left out for a non-zero argument (`0x00345400` -> `0x0026DE00`) |
| `isbossmusic` | `0x47B` | 86 | reads a track's boss-music bit (`0x00349E10` -> `0x00361010`) |
| `musicphraseplay` | `0x50E` | 4 | plays a track from a section (`0x003437A0`) |
| `musicfadeoutsync` | `0x536` | 2,123 | waits for the music fades to end (`0x003466F0`) |

`0x00340260` (`musictrans`) pops three ints: a value, the length and the track¹. A negative track is replaced by the answer of `0x002DEC00`, and
no call is made when that is negative too². A length of 0 or
less goes to `0x002DEE30(track, value)`, any other to `0x002DEE50(track, length, value)`³. While `0x00267310` answers non-zero for the calling actor's byte
`+0x15` it calls `0x002DE7F0(value)` and nothing else, and not even that when the track
is negative and `0x003604C0` answers a negative value⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0034027D`-`0x0034029A` |
| ² | `0x003402BB`-`0x003402C8` |
| ³ | `0x003402CA`-`0x003402DE` |
| ⁴ | `0x00340296`-`0x003402B4` |

</details>

`0x00346C00` first sets bit `0x40` of the scratch byte `+3`¹. While `0x00267310`
answers 0 for the calling actor's byte `+0x15` it pops the flag, the frames and the
track, a negative track becoming `0x002DEC00()`, and writes the track to the word `+0`,
the frames to the dword `+8`, the flag as bit `0x10` of the byte `+2`, whose high four
bits it clears first, and bit `0x80` of the byte `+3`, of which only bits `0xC0` are
kept².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00346C12` |
| ² | `0x00346CB7`-`0x00346CF2` |

</details>

On a non-zero answer it pops the same three, pushes back -1 for the track with the
other two, calls `0x00345B60`, clears bit `0x80` of the byte `+3` and calls
`0x00360960(track, 0, 0)`¹. Both paths end in a jump to `0x0025D5D0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00346C41`-`0x00346CA6` |
| ² | `0x00346D08` |

</details>

### Columns of music-script-overrides.tsv

| Column | Meaning |
|---|---|
| `zone` | the zone's place and field id |
| `script` | the zone script |
| `function` | the actor and function of the call; actors that share their code are named by the first of them |
| `verb` | the music verb |
| `track` | the track the call passes: a number, -1, the expression the script passes, or `-` for a verb without one |
| `condition` | the tests around the call, outermost first, joined with `and`; `not (...)` for an else branch; `always` for a call under no test |
| `effect` | what the call does, with the verb's instruction addresses |

### Pages

| Page | Field ids | Offset | Runs |
|---|---|---|---|
| 0 | 0-127 | `0x34` | 12 |
| 1 | 128-255 | `0x6A` | 28 |
| 2 | 256-383 | `0x104` | 39 |
| 3 | 384-511 | `0x1EB` | 29 |
| 4 | 512-639 | `0x274` | 30 |
| 5 | 640-767 | `0x316` | 33 |
| 6 | 768-895 | `0x400` | 35 |
| 7 | 896-1,023 | `0x4CB` | 18 |
| 8 | 1,024-1,151 | `0x531` | 29 |
| 9 | 1,152-1,279 | `0x5B7` | 27 |
| 10 | 1,280-1,407 | `0x623` | 11 |

Each page's runs end where the next page's begin, and the last run ends at `0x64F`, the end of the 1,615-byte file.
Four runs start in one page and end in the next: 253-256, 380-387, 767-768 and 1,009-1,031. Each is stored once,
as the first run of the later page.

### Track entries

[`music-track-flags.tsv`](music-track-flags.tsv) lists all 256 entries of `musicinfo.bin`; 122 are not zero.

| | |
|---|---|
| flags `0x06` | 86 tracks |
| flags `0x07`, boss music | 12 |
| flags `0x02` | 10 |
| flags `0x04` | 6 |
| flags `0x03`, boss music | 4 |
| flags `0x01`, boss music | 2: tracks 10 and 11 |
| flags `0x80` | 2: tracks 0 and 12 |
| flags `0x00` | 134 |
| byte `+1` | the entry's own track in 96; another track in 8 (101: 36, 102: 61, 104: 73, 106: 95, 111: 44, 112: 44, 114: 72, 116: 83); 0 in 152 |

Each of the 116 shipped `musicNNN.win.mab` has an entry that is not zero. Six entries that are not zero name a
track with no shipped bank: 0, 10, 11, 12, 93 and 130.

### Columns of music-track-flags.tsv

| Column | Meaning |
|---|---|
| `track` | the track, the entry's index |
| `offset` | the entry's file offset, 2 x track |
| `flags` | byte `+0` |
| `boss` | `yes` when bit `0x1` of the flags is set, the bit `0x00361010` answers |
| `b01`, `b01_is` | byte `+1`, and whether it is 0, the entry's own track or another track |
| `runs`, `rungs` | the runs and rungs of `musicctrl.bin` that name the track; for track 0, those with no track |
| `bank_file` | the track's shipped `music/magi_data/win/musicNNN.win.mab`, or `-` when no file ships |

</details>

## Loader behaviour

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Neither loader checks the magic or the sizes. |   |
| 2 | A page has no end marker: a lookup that runs past a page's last run walks on into the next page's runs. For the four runs that cross a page boundary (above), that is how the earlier page's ids reach their run. Every other page's next first run starts above every id of the page, and the walk stops there. On the last page the last run is field 1,311, and the header refuses anything above it. |   |
| 3 | A track number is the `NNN` of `music/magi_data/win/musicNNN.win.mab` ([Sound banks](sound-banks.md)). |   |
| 4 | `0x00361010(t)`, the boss-music test, returns 0 for a negative `t` and reads entry `t` with no upper bound, so a `t` of 256 or more reads past the file's 256 entries. | `0x00361010`-`0x00361027` |
| 5 | Four callers of `0x00361010` pass the track of the run lookup `0x003EAA70`, the first three the saved override byte `+0x1534` in its place while payload `+0x1063` bit `0x40` is set. | `0x0025DBCE`, `0x00262041`, `0x0026DE59`, `0x0026DF03` |
| 5 | Each skips the call for a negative track, so the value is a byte. The fifth is `isbossmusic` (`0x47B`, `0x00349E10`), which passes the script's value unchecked; all 591 of its calls in the `us` scripts pass `getnowmapmusicno_47a(1)`. | `0x0025DBCA`, `0x0026203D`, `0x0026DE55`, `0x0026DEFF` |

## Modding notes

- To change an area's music, edit its run's track byte; to change it at a story point, add or edit a rung, keeping
  the run's rung count in step.
- Rungs are tested in file order and stop at the first value the counter is not above, so keep them rising.
- Setting a track's boss-music bit keeps it playing through chocobo and summon music.
- The page offsets are rebased in place with a 32-bit add¹ and read back sign-extended², so
  the file must stay at an address below 2 GB.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EABBE` |
| ² | `0x003EAA9C` |

</details>

## Related

- [Music](music.md) - when the table is read and how the track starts.
- [Story counter values](../Story-Events-And-Hunts/story-counter-values.md) - the values the ladders compare.
- [Zone changes](../World-Areas-And-Travel/zone-changes-and-mapjump.md) - the field id.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 34 calls with 8 other topics</summary>

**Controls and input** (explained on [startup constants](../Engine-Core/startup-constants.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0032E620`](../Graphics/effect-file-list.md) (on effect file list) | is called by | [`0x00291C80`](../Graphics/effect-file-list.md) (on effect file list) |

**Graphics** (explained on [standard file formats](../Game-Files-And-Data-Tables/standard-file-formats.md), [file requests and the read queue](../Game-Files-And-Data-Tables/file-requests-and-the-read-queue.md), [character effects](../Graphics/character-effects.md), [effect files efx efb](../Graphics/effect-files-efx-efb.md), [effect element runtime](../Graphics/effect-element-runtime.md), [effect element types](../Graphics/effect-element-types.md), [effect anchors and targets](../Graphics/effect-anchors-and-targets.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0032E400`](../Graphics/effect-file-list.md) (on effect file list) | is called by | [`0x003B2310`](../Graphics/effect-file-list.md) (on effect file list)<br>[`0x003B53C0`](../Game-Files-And-Data-Tables/small-bin-tables.md) (on small bin tables) |
| [`0x0032E620`](../Graphics/effect-file-list.md) (on effect file list) | is called by | [`0x003B2310`](../Graphics/effect-file-list.md) (on effect file list)<br>[`0x003B53C0`](../Game-Files-And-Data-Tables/small-bin-tables.md) (on small bin tables) |
| [`0x0036A190`](../Game-Files-And-Data-Tables/resource-lifecycle.md) (on resource lifecycle) | is called by | [`0x003A7460`](../Graphics/effect-element-runtime.md) (on effect element runtime)<br>[`0x003A78A0`](../Game-Files-And-Data-Tables/resource-lifecycle.md) (on resource lifecycle)<br>[`0x003A8020`](../Graphics/effect-element-runtime.md) (on effect element runtime)<br>[`0x003A9100`](../Graphics/effect-element-runtime.md) (on effect element runtime)<br>[`0x003A9C10`](../Game-Files-And-Data-Tables/resource-lifecycle.md) (on resource lifecycle)<br>[`0x0044A620`](../Graphics/effect-element-types.md) (on effect element types)<br>[`0x0045FD50`](../Graphics/effect-element-types.md) (on effect element types)<br>[`0x0046F380`](../Game-Files-And-Data-Tables/resource-lifecycle.md) (on resource lifecycle)<br>[`0x004FF440`](../Graphics/effect-element-runtime.md) (on effect element runtime)<br>[`0x00504350`](../Game-Files-And-Data-Tables/resource-lifecycle.md) (on resource lifecycle)<br>[`0x00524800`](../Graphics/effect-element-runtime.md) (on effect element runtime)<br>[`0x00525D50`](../Graphics/effect-element-types.md) (on effect element types) |
| [`0x0036A190`](../Game-Files-And-Data-Tables/resource-lifecycle.md) (on resource lifecycle) | is also called by | [`0x00529200`](../Graphics/effect-element-types.md) (on effect element types)<br>[`0x0052A130`](../Graphics/effect-element-types.md) (on effect element types)<br>[`0x0052ADF0`](../Graphics/model-oscillators-and-pose-sequencer.md) (on model oscillators and pose sequencer)<br>[`0x0052D3B0`](../Graphics/effect-element-types.md) (on effect element types)<br>[`0x0052E430`](../Game-Files-And-Data-Tables/resource-lifecycle.md) (on resource lifecycle) |

**Saving, loading and settings** (explained on [script name bindings](../Scripts-And-Script-Commands/script-name-bindings.md), [file requests and the read queue](../Game-Files-And-Data-Tables/file-requests-and-the-read-queue.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00261F90`](../World-Areas-And-Travel/chocobos-and-airships.md) (on chocobos and airships) | calls | [`0x002EF2B0`](../Saving-Loading-And-Settings/save-data-fields.md) (on save data fields) |
| [`0x0026A720`](music-table.md) | calls | [`0x002EF2B0`](../Saving-Loading-And-Settings/save-data-fields.md) (on save data fields) |
| [`0x0032E620`](../Graphics/effect-file-list.md) (on effect file list) | is called by | [`0x002EF300`](../Saving-Loading-And-Settings/save-file-format.md) (on save file format) |

**Menus and HUD** (explained on [game over](../World-Areas-And-Travel/game-over.md), [resource arena and relocation](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md), [binmenu images](../Game-Files-And-Data-Tables/binmenu-images.md), [clan primer](../Menus-And-HUD/clan-primer.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002DEC00`](music-table.md) | is called by | [`0x003EF2E0`](../Menus-And-HUD/widgets.md) (on widgets) |
| [`0x002DEE50`](../Menus-And-HUD/menu-screens.md) (on menu screens) | is called by | [`0x0027FB70`](../Story-Events-And-Hunts/tutorials-scenes.md) (on tutorials scenes)<br>[`0x00280DE0`](../Menus-And-HUD/opening-the-main-menu.md) (on opening the main menu)<br>[`0x002814E0`](../Menus-And-HUD/status-and-equip-screen.md) (on status and equip screen)<br>[`0x003EF2E0`](../Menus-And-HUD/widgets.md) (on widgets) |
| [`0x00360D70`](music-table.md) | is called by | [`0x003EF2E0`](../Menus-And-HUD/widgets.md) (on widgets) |
| [`0x00361630`](../World-Areas-And-Travel/game-over.md) (on game over) | is called by | [`0x003EF2E0`](../Menus-And-HUD/widgets.md) (on widgets) |

**Movement and pathfinding** (explained on [facing and steering](../Movement-And-Pathfinding/facing-and-steering.md), [time stop and freeze](../Engine-Core/time-stop-and-freeze.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00267310`](../Graphics/effect-file-list.md) (on effect file list) | is called by | [`0x002E45E0`](../Scripts-And-Script-Commands/world-lock.md) Movement: update steering toward target (on world lock)<br>[`0x002E5750`](../Movement-And-Pathfinding/facing-and-steering.md) (on facing and steering) |

</details>
