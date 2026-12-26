[Home](../../README.md) / [Sound and music](README.md) / Interactive music

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Interactive music: the driver's music object, its sections, modes and layers, the commands that start, switch and end it, and its bar-beat-tick timing | system | Sound and music | Music | How the sound driver plays a music bank: the Magi music object and its states, the parts of a music header (sections, modes, layers, meters, custom points, start and end methods) and the classes that read them, every music command with its checks and messages, how the object is built, loaded and freed, its two sets of layer voices and what each pass hands them, the mode blend, the transition states and requests, the reverb end, how the play position, loops and timing callbacks are followed, the instruments that play in time with a music, how the game's three music versions are the three sections of every shipped music, and the bar, beat and tick arithmetic that places a transition. | 0x007C82D0, 0x007CAB80, 0x007C1620, 0x007C9E70, 0x007C91F0, 0x007CA7C0, 0x007C5760, 0x007F3570 |

## What the player sees

- Switching the music version in the Config menu keeps the track playing from the same point in the new version,
  with a short crossfade.
- Every track can start from a chosen bar.

Every shipped music bank holds one music with three sections, and the three sections are the three music versions.
Changing the version finds the same bar, beat and tick in the new section and moves into it over four seconds, from
the next sync point.

## How it works

### The music object

A playing music is a `Magi::Music` (vtable `0x01CB5E38`), one of eight `0x8D8`-byte objects
([Sound driver objects](sound-driver-objects.md)). It keeps its bank's music header at `+0x18` and a state at `+0xC8`:
1 once built, 2 while it waits for its data, and 7 when it has ended and the update pass frees it¹. Its
sample rate is at `+0x64C` and its current section at `+0x638`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B7D60` |

</details>

### The music header

A `.mab` bank's `musc` chunk holds one header per music, read through `MabFile` wrapper classes, each named by its
run-time type and built by one accessor:

| Class | Accessor | From |
|---|---|---|
| `Music` | `0x007D0550` | the `musc` chunk, by index |
| `Section` | `0x007D0600` | the music, by index below byte `+0x04` |
| `Mode` | `0x007D0460` | the music, by index below byte `+0x05` |
| `EndMethod`, `StartMethod` | `0x007D0180`, `0x007D0650` | the music; the start-method count is byte `+0x42` |
| `ZeroOne` | `0x007D0710` | the music, by index below byte `+0x43` |
| `Layer`, `Meter`, `CustomPointList`, `VolumeAutomation` | `0x007D03B0`, `0x007D0400`, `0x007D0120`, `0x007D06B0` | a section |
| `ModeParam`, `ModeTransitionParam` | `0x007D04C0`, `0x007D0510` | a mode; the transition records are `0x20` bytes and skip the mode's own index |
| `MusicPoint` | `0x007D05D0` | `0x10`-byte records |
| `Instrument`, `InstrumentChunk`, `InstrumentMaterial` | `0x007D01E0`, `0x007D0210`, `0x007D0380` | the `inst` chunk; materials are `0x20`-byte records |

A header's offset table starts at its `u16` `+0x02`, moved on by `(nameLength + 0x10) & 0xF0`: the name length is
byte `+0x48` of a music header from version 9 and byte `+0x04` of a section header from version 8. `0x007CFFB0` and `0x007CFFE0` build and drop the `MabFile` wrapper. `0x007C30C0` refuses a music whose
section or mode headers are older than the driver reads, a section header version below 7¹ or a
mode header version below 2² ("Music::CheckVersion failed"); every higher version is accepted.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C30FF` |
| ² | `0x007C3193` |

</details>

Each accessor reads the header kept at its object's `+0x08` and fills a pair: the class's table address and the
record's address. `0x007D0460(music, out, i)` reads entry `byte +0x04 + i` of the music's offset table, so the mode
entries follow the section entries, and gives the header moved on by that offset, with `0x01CB6F60`; it does not test i¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007D0467`-`0x007D04A4` |

</details>

`0x007D04C0(mode, out, i)` finds the mode's table at the mode moved on by its word `+0x02`, and further by
`(byte +0x06 + 0x10) & 0xF0` from mode version 3; record i is at `table + i * w`, `w` being the table's word `+0x02`,
with `0x01CB6F40`¹. `0x007D0510(mode, out, i)` lowers an i at or above the mode's word `+0x04` by 1
and gives `mode + dword +0x08 + 0x20 * i`, with `0x01CB6F50`². Neither bounds i.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007D04C7`-`0x007D0502` |
| ² | `0x007D0514`-`0x007D0542` |

</details>

`0x007D01E0(chunk, out, i)` gives the `inst` chunk moved on by entry i of the dword table at the chunk's word `+0x02`,
with `0x01CB4420`, and `0x007D0380(instrument, out, i)` gives `instrument + word +0x02 + 0x20 * i`, with `0x01CB5DF8`;
neither bounds i¹. `0x007CF860(chunk, out, i)` gives the `mtrl` chunk's
entry i the same way, with `0x01CB4E88`; for an i below 0 or not below the chunk's word `+0x04` the pair's address is
null².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007D01E0`-`0x007D0207`, `0x007D0380`-`0x007D03A7` |
| ² | `0x007CF860`-`0x007CF8A9` |

</details>

### Commands

The game's calls post these commands ([Sound driver objects](sound-driver-objects.md)); the driver thread runs them
in `0x007AB5C0`:

| Type | Arm | Does |
|---:|---|---|
| `0x1C` | `0x007C8370(music, section, ..., time)` | plays a section: only in state 1, fading `+0x190` in to 1.0 over the time, starting at once when the data is in (`0x007C2280`, `0x007C36C0`) and otherwise setting state 2 |
| `0x1D` | `0x007C9E70(music, section)` | moves to a section: `0x007C8B20` builds the transition and `0x007C4790` runs it, and its result is returned; the request carries no timing (`0x007C9F12`) and the current section's sync type, byte `+0x20`, with 3 added to a type of 2 or more before section version 5, as for `0x26` (`0x007C9EF3`-`0x007C9F0D`); with no header yet it only stores the section at `+0x680` and returns 0 (`0x007C9E9D`); a bad index, below 0 or not below header byte `+0x04`, prints "Invalid section index" and returns -1 (`0x007C9EC4`-`0x007C9F98`) |
| `0x1E` | `0x007C91B0` | stores a flag byte at `+0x5F6`, sets the changed byte `+0x5FC` to 1 and returns 0 (`0x007C91B0`-`0x007C91BF`) |
| `0x1F` | `0x007C91D0` | ramps the value at `+0x340` |
| `0x20` | `0x007C91F0(music, layer, value, time)` | ramps one of the eight layer volumes at `+0x3A0`, `0x30` bytes apart, to the value over the time (`0x007CA560`, `0x007C9231`) and returns 0; a layer of 8 or more prints "SetLayerVolume index out of range", as does a negative layer through the same unsigned test (`0x007C920F`), and returns -1 (`0x007C92A8`) |
| `0x22` | `0x007C1620(music, mode, value, time)` | starts a mode change: in states 2 and 4 it returns -1 without a message (`0x007C165E`-`0x007C1667`); in a state below 2, in state 7 or with `+0x70C` at 0 it prints "Not appropriate state for transition"; a bad mode index, below 0 or not below header byte `+0x05` (`0x007C168F`-`0x007C16A1`), prints "Invalid mode index"; both messages return -1. Otherwise, when the mode state `+0x70C` is 4, it first hands -1 to every playing layer voice of the current section (`0x007CA440`, `0x007C16D2`); it stores the mode at `+0x704`, clamps the value to 0-1 into `+0x708` (`v < 0` gives 0, `v >= 1` gives 1.0; `0x007C16E2`-`0x007C1700`), sets `+0x740` to -1, builds the blend blocks (`0x007C8010`, `0x007C1715`), ramps `+0x710` to 1.0 over the time (`0x007CA560`, `0x007C1735`), sets `+0x70C` to 5 and returns 0 |
| `0x23` | `0x007C82D0(music, timing, value, section, mode)` | plays a section from a bar, beat and tick, with the same state rule as `0x1C`: outside state 1 it returns -1 (`0x007C82E0`). It stores the section at `+0x638`, seek type 1 at `+0xD4`, the timing at `+0xD8`-`+0xDB`, the value at `+0xDC`, the mode at both `+0x700` and `+0x704`, and 0 at `+0x708` (`0x007C82EB`-`0x007C8332`); unlike `0x1C` it leaves the volume ramp `+0x190` alone. With the data in it starts at once (`0x007C2280`, `0x007C36C0`), otherwise it sets state 2 and returns 0 |
| `0x24` | `0x007C7120(music, section, timing)` | moves to a section at a timing: the sample of the timing (`0x007C65C0`), then `0x007C4790` |
| `0x25` | `0x007C9FB0` | sets the next section and the timing to switch at; a timing past the end prints "SetNextSectionAndTiming timing is over EndTiming!!" |
| `0x26` | `0x007CAB80(music, section, seconds)` | moves to the same timing in another section, as below |
| `0x27` | `0x007CA7C0(music, method)` | starts by a start method below the count: a method of type 1 or 2 plays its section (`0x007C8370`), and type 3 calls `0x007C82D0` with the method's timing `+0x08` and section `+0x06`; an index past the count prints "Invalid method index", and any other type prints a message naming the type that ends "try stop.", and returns -1 without stopping anything. Outside states 1 and 2 it returns -1 at once (`0x007CA7E4`-`0x007CA7E9`); with no header yet it stores the method at `+0x8A0`, sets state 2 and returns 0 (`0x007CA7F6`-`0x007CA7FE`). The count is header byte `+0x42` from header version 7, and 0 before (`0x007CA81D`-`0x007CA828`); a negative index also prints "Invalid method index" (`0x007CA80F`). A valid index sets state 1 first (`0x007CA837`). Every type hands over the method's mode, byte `+0x07`: type 1 plays from 0 seconds with no fade time (`0x007CA94D`-`0x007CA963`), type 2 from the seconds `+0x08` with the fade time `+0x0C` (`0x007CA901`-`0x007CA92F`), and type 3 passes `+0x0C` as the value of `0x007C82D0` (`0x007CA8C0`-`0x007CA8FA`); the callee's result is returned |
| `0x28` | `0x007C5760(music, method)` | ends by an end method; a method type it does not handle prints a message and stops the music. With no header it prints "musicData_ is not streamed yet." and returns -1 (`0x007C5783`); an index below 0 or not below the count, header byte `+0x41` from header version 5 and 0 before, prints "Invalid method index" and returns -1 (`0x007C57FA`-`0x007C581C`). Type 1 stops the music (`0x007C5650`) over the seconds `+0x10` with the curve byte `+0x14`; type 2 moves to the section byte `+0x10` (`0x007C9E70`); type 3 starts a reverb end (`0x007C4030`) with the send `+0x18`, the seconds `+0x10` and the fade `+0x14`; each returns its callee's result. Any other type prints a message naming the type that ends "try stop.", stops the music at once through slot 2 with no time (`0x007C58B8`-`0x007C58C5`) and returns -1 |
| `0x29`, `0x2A` | `0x007C87E0`, `0x007CB320` | add an entry to, and remove one from, the list at `+0x8A8` (`0x007DCB50` appends, `0x007DD220` removes) |
| `0x2B` | `0x007C9C20` | queues the next music, or prints "Music::SetNextMusic can't find nextMusic" |

`0x007C2280(music)` answers 0 while the header `+0x18` is null or slot 4 of the music's bank (`0x007B2470` of the handle
`+0x28`) answers false¹. A bank whose slot 1 does not answer 2 gives 1 at once². Otherwise the answer is 0 while the bank's qword `+0xA8` is not null, and 1 only
when, for each layer of the section `+0x638`, the stream that `0x007E3040(bank, layer word +0x04)` finds exists and its
`0x007E2F90` is 1.0 or above³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C2299`-`0x007C22C8` |
| ² | `0x007C22DE`-`0x007C22E4`, `0x007C2388` |
| ³ | `0x007C22EA`-`0x007C2388` |

</details>

`0x007C8370(music, section, mode, time, seconds)` returns -1 outside state 1¹. It zeroes the
qword `+0x1C8`, ramps `+0x190` to 1.0 over the time with `0x007CA560`, and stores the seconds as a double at `+0xD8`,
the section at `+0x638`, seek type 0 at `+0xD4`, the mode at both `+0x700` and `+0x704` and 0 at `+0x708`². With the data in it ends in a jump to `0x007C36C0(music, 0.0)`; otherwise it sets state 2 and
returns 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C837F`-`0x007C8390` |
| ² | `0x007C83A3`-`0x007C83F7` |
| ³ | `0x007C8401`-`0x007C843B` |

</details>

Commands that need the music's data print "musicData_ is not streamed yet." when it has not arrived. `0x007C6490` gives
the play position in seconds, or prints "Music::GetPlaySec Failed to get currentSample!".

`0x007C6490` answers 0.0 without a message outside state 5 of `+0xC8`¹. In state 5 it takes the
section `+0x638`² and its current sample from the voices at `+0x30`³; a sample below 0 prints
the message with the dword `+0x650` and answers 0.0, and a rate `+0x64C` of 0 answers 0.0 as well. Otherwise the
answer is `(float)sample / (float)rate`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C64AB`-`0x007C64B5` |
| ² | `0x007D0600` |
| ³ | `0x007C5AC0` |
| ⁴ | `0x007C64BB`-`0x007C658E` |

</details>

### Moving to another section

`0x007CAB80(music, section, seconds)` is how a music changes version:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It takes the current section's sync type, byte `+0x20` (from version 5; earlier ones add 3 when it is 2 or more), and finds the next sync point at least `seconds + 0.2` ahead (`0x007C1830`, "Music::SyncTo failed to CalcSampleDelay" when there is no sync point). |   |
| 2 | It finds the same bar, beat and tick in the target section, moving it back so the change starts `seconds` before that point. | `0x007C65C0` |
| 3 | It starts the transition into the target section over `seconds`. | `0x007C4790` |

`0x00222AD0` calls it with the new music version as the section and 4.0 seconds ([Music](music.md)); `0x002228A0` passes
the version as the section to `0x1C` and `0x23`. `0x00222AD0(object, version)` first calls `0x007A9250` on the music
handle at the object's `+0x38`¹ and sends the move, `0x007A9650(handle, version, 4.0)`, only when `0x007A7010`
of that handle answers other than 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222AE3` |
| ² | `0x00222AEB`-`0x00222B01` |

</details>

### Finding a sync point

`0x007C1830(music, out, type, d)` ("Music::CalcSampleDelay") finds the first sync point of the given type at least `d`
samples after the current sample `c` of the current section. It writes the extra samples past `c + d` at `out + 0`,
`c` at `+4`, the sync sample `c + d + extra` at `+8` and its bar, beat and tick at `+0x0C`, and returns 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C19C9`-`0x007C19E1`, `0x007C21BB`-`0x007C21C6` |

</details>

It prints a `[sead][!!error!!]` message and returns -1 for type 0 ("Invalid Sync Type!!"), for a music state `+0xC8`
other than 5 ("Invalid State!! %d"), when `0x007C5AC0` gives no current sample, and for a type outside 0-19 (the message
at `0x01CB6628`)¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C1881`-`0x007C19C2`, `0x007C21FF`-`0x007C2257` |

</details>

| Type | Sync point |
|---|---|
| 1 | `c + d` itself (extra 0): its timing is 0 up to the first meter's start, the timing of that sample inside the section, and past the end the same sample brought back into the loop as `start + (s - start) % length` (from section version 7 start `+0x10` and length `+0x14 - +0x10`, before it 0 and `+0x0C - +0x08`), or for a section that does not loop its end timing `+0x2C` moved up to a bar line (`0x007F2F10`) (`0x007C19F9`-`0x007C1ACA`) |
| 2 to 10 | the next point of the type's grid ([Bar, beat and tick](#bar-beat-and-tick)) at or after `c + d`: from the music's current timing `+0x654` and meter `+0x648` it takes the later of the meter's start and that timing down to the grid (`0x007F3430`), then steps one grid unit at a time (`0x007F3080`) until the step's sample (`0x007F3570`) is at least `c + d`, going on to the next meter past each meter's end timing (`0x007C1BC0`-`0x007C1EB1`) |
| 11 | the section's end sample `+0x0C`, with the loop length added while it is before `c + d`; timing `+0x2C` moved up to a bar line (`0x007C1AF1`-`0x007C1B5E`) |
| 12 to 19 | the first point of custom point list `type - 12` (`0x007D0120`, points `0x007D05D0`, sample `0x007F3510`) at or after `c + d`, in list order (`0x007C1FAA`-`0x007C21AD`) |

- A meter without timing counts (its cursor's byte `+0x18` clear) offers only its start and end samples as points
 ¹.
- Past the last meter or the last custom point, a looping section starts over with the loop length taken off `c`: the
  grid search from meter `+0x1A` and the loop start timing `+0x34` (from section version 8), the custom points from
  the first².
- A section that does not loop ends the search at the pending change sample `+0x67C`, or fails with `0x84000000` when
  no change is pending³. Type 11 fails the same way when its
  end is before `c + d`⁴.
- When a change is pending and the point found lies past `+0x67C`, the search moves into the next section `+0x63C`
  from its start sample `+0x6BC`, counting the samples up to the change⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C1D2B`-`0x007C1D79`, `0x007C1F77`-`0x007C1F9C` |
| ² | `0x007C1C4B`-`0x007C1CD8`, `0x007C1FFE`-`0x007C2029` |
| ³ | `0x007C1EB6`-`0x007C1EE6`, `0x007C2031`-`0x007C2052`, `0x007C21F8` |
| ⁴ | `0x007C1B05`-`0x007C1B35` |
| ⁵ | `0x007C1DFE`-`0x007C1E9B`, `0x007C20FB`-`0x007C21A8` |

</details>

### Building and freeing

`0x007B7460` creates a music in two steps:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x007C05C0` builds the object: one voice slot in each of the two layer sets (`+0x674`, `+0x6F8`), every volume, pitch and layer ramp at 1.0, a cleared meter cursor at `+0x604`, and an eight-node timing-callback list at `+0x8A8` (`0x007C6EA0`, whose `0x30`-byte nodes `0x007C8830` links into a free chain). | `0x007F31C0`, `0x007F3930` |
| 2 | `0x007C6FB0` stores the creation values: the bank handles `+0x20` and `+0x28`, the header `+0x18`, the music number `+0xB0` and the callback object `+0xB8` with its argument `+0xC0`. It reads the sample rate into `+0x64C`, refuses a header older than the driver reads and sets state 1. It also stores the dword `+0x38` of the creation record at `+0x600`.<br>• The rate is read in place, header `+0x44` from version 6 and otherwise section 0's `+0x18`, and only with a header. With a header a negative `0x007C30C0` returns -1 and leaves the state as it was; otherwise `0x007D0890` is run on the bank of the handle `+0x28`, state 1 is set and the answer is 0. | `0x007C30C0`<br>`0x007C6FE4`<br>`0x007C6FDF`-`0x007C7015`<br>`0x007C7041`-`0x007C704D`<br>`0x007C705B`-`0x007C7080` |

`0x007C6770` gives the rate: header `+0x44` from version 6, otherwise section 0's `+0x18`. `0x007C6340` gives the music's
bank from its handle `+0x28`¹. When the update pass frees an ended music, `0x007C5980` gives back its stream
claims², releases the bank³, calls slot 2 of the callback object and frees the
callback nodes; `0x007C1100` then puts back the base vtables (slot 0, `0x007C15D0`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B2470` |
| ² | `0x007E4720`, `0x007E4F70` |
| ³ | `0x007D0A00` |

</details>

### Loading

While the music waits for its data (states 2 to 4), `0x007CAF70` ("Music::TryLoad") runs on each pass:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It waits until the bank is a streaming bank that is ready (slots 1 and 4). |   |
| 2 | Without a header yet, it checks the `.mab` (`0x007D07A0`, "Music::TryLoad failed, mab file is not valid!") and the music number against the bank's count ("music number is out of range"), takes the header and the rate, and checks the version. | `0x007D0550` |
| 3 | Unless a start method is pending at `+0x8A0`, it finds the start point: seconds `+0xD8` for seek type 0, or a timing for seek type 1. | `0x007C67B0` |
| 4 | It claims a stream for every layer of the current section, or prints "Music::TryLoad failed, can't find unused audio stream!" and fails, which ends the music. | `0x007C3570` |

`0x007C3570(music, section, seconds)` finds the stream already holding each layer's material¹ or claims a
free one² and requests the material from `seconds` minus the layer's start³. `0x007C67B0` gives
the seek timing in seconds⁴, or prints "GetSeekTimingSec seekType_ is not SEEK_TYPE_TIMING.".

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E3040` |
| ² | `0x007E3270` |
| ³ | `0x007E4310` |
| ⁴ | `0x007C65C0` |

</details>

### Layer voices

A music plays each layer of a section as its own voice, in two sets: the current section's at `+0x30` and the
entering or leaving section's at `+0x70`, eight handles each. Two more voices sit at `+0x6F0` and `+0x758`.
`0x007C6B80(music, i)` gives voice `i` across all of them, in that order:

| Function | Does |
|---|---|
| `0x007C3230(music, section, handles, seconds)` | builds one voice per layer (`0x007B5D20`) from the stream (`0x007E3040`, `0x007E3150`) or the `mtrl` chunk (`0x007CF8B0`, `0x007CF860`); a failure stops the voices built so far |
| `0x007C3D60(music, section, handles, a, b)` | sets each live voice's start (`0x007EE450`) to the layer's start minus `a` seconds, less the stream's buffered start when streaming, plus `b` seconds; applies the panning (`0x007EDE90`) and plays it (`0x007EDA60`) |
| `0x007C8440(music, instrument, seconds, handle, material)` | builds and plays a voice for an instrument material of the `inst` chunk with the music's volume, pitch, filter and panning, paused when the music is; a failure prints "failed to create effect voice! materialIndex = %d" |
| `0x007C5AC0(music, out, section, handles)` | gives the section's current sample from its layer voices that report 2 (`0x007EBAB0`): a layer's start plus its voice's position (`0x007EBA40`), wrapped into the loop region when the section loops on itself; -1 when no layer voice plays |
| `0x007C5A70`, `0x007C68E0` | the current sample of the current set, and of the other set's section during a transition (`+0x63C` in states 5 and 6, `+0x640` in 7) |
| `0x007C7090` | answers whether any current layer voice reports 2 |
| `0x007CA440(music, sample, section, handles)` | passes `sample` minus the layer's start to the playing layer voice that holds it (`0x007EE430`), or -1 to every playing layer voice |
| `0x007C6960(music, instrument, material)` | an instrument material's length in seconds, `(double)+0x0C / (double)+0x10` of the material record, both unsigned dwords (`0x007C6A31`-`0x007C6A4B`). The answer is 0.0 when the music's bank handle `+0x28` gives no bank (`0x007B2470`) or the bank's slot 4 answers false (`0x007C699A`-`0x007C69B6`). The instrument comes from the bank's slot 6 through `0x007D0210` and `0x007D01E0`; a material index below 0 takes the record from `0x007D0260(instrument, out, 0)` in place of `0x007D0380` (`0x007C69BC`-`0x007C6A2C`) |

`0x007EBA40(voice)` reads the source voice at `+0x68`: it answers that voice's double `+0x98` when its double `+0xA0` is
0 or above, and `+0xA0` itself when that is below 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007EBA40`-`0x007EBA61` |

</details>

The first set holds `+0x674` voices and the second `+0x6F8`. `0x007C6B80` answers null for an index below 0 or not below
the count `+0x674 + +0x6F8`, raised by 1 for each of the handles `+0x6F0` and `+0x758` that is not null¹. The index after the two sets gives `+0x6F0`, or `+0x758` when `+0x6F0` is null, and the one
after that gives `+0x758`². Each handle is turned into its voice with `0x007B5E50`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C6B84`-`0x007C6BC4` |
| ² | `0x007C6C12`-`0x007C6C56` |

</details>

`0x007C5AC0` walks the layers in order and turns each handle into its voice with `0x007B5E50`. For a voice that reports 2
the sample is `layer dword +0x08 + (int)0x007EBA40(voice)`. A layer whose word `+0x06` is 1 ends the walk with that
sample¹. A layer whose word `+0x06` is 0 ends it too when the section's byte
`+0x22` is not its own number, byte `+0x01`, or when the layer's dword `+0x0C` is not below the section's `+0x0C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C5BA7`-`0x007C5BAD`, `0x007C5C23` |
| ² | `0x007C5B86`-`0x007C5BA1` |

</details>

In that last case a sample at or past the loop end becomes `start + (sample - start) % (end - start)`, unsigned: from
section version 7 the loop runs from `+0x10` to `+0x14`, and before it from 0 with the length `+0x0C - +0x08`¹. Any other playing layer leaves the highest sample so far in the output and the walk goes on.
The answer is 0 once a layer voice reported 2 and -1 otherwise, and the section pair's first qword is set to
`0x01CB4450`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C5BCF`-`0x007C5C1D` |
| ² | `0x007C5C33`-`0x007C5C3D` |

</details>

`0x007CA440` walks the layers the same way. With a sample below 0 every voice that reports 2 gets `0x007EE430(voice, -1)`
and the answer is 0. Otherwise the first such voice whose layer holds the sample, below `dword +0x08 + dword +0x0C`,
gets `0x007EE430(voice, sample - dword +0x08)` and that call's answer is returned; with no such voice the answer is -1¹. It also sets the section pair's first qword to `0x01CB4450`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CA4C6`-`0x007CA522` |
| ² | `0x007CA524`-`0x007CA52B` |

</details>

A voice reports 2 while it plays or is paused. Two more functions keep a looping section whole:

- `0x007CC880` ("Music::UpdateNonLoopVoiceReplay"): when the section loops on itself, it rebuilds every non-looping layer
  (layer `+0x06` 0) whose voice has ended and starts it at the loop position matching the current sample.
- `0x007CCDD0` ("Music::UpdateRemainingLoopCount"): while a change point is set (`+0x67C`), it turns off looping
 ¹ on each looping layer voice whose material ends within that distance plus 128 frames.
  `0x007EA920(voice, flag)` answers -1 for a voice with no source `+0x68` or in state 4 of `+0x70`.
  - When slot 1 of the voice's bank (`0x007B2470` of `+0x48`) answers 2 it first finds the stream with
    `0x007E2EB0(bank, voice)` and passes the flag to `0x007E4E20`; a null stream or a negative answer gives -1 with
    nothing stored. In the other cases it stores the flag at `+0x120` and answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007EA920` |
| ² | `0x007EA92A`-`0x007EA9A5` |

</details>

### The update pass

The music pass `0x007B7D60` runs `0x007CB330(music, seconds)` on every music once per driver pass:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Below state 2, and in state 7, it does nothing. |   |
| 2 | In states 2 to 4 it tries to load (`0x007CAF70`; a failure sets state 7) and runs a pending start method, until the current section's streams are full; it then starts playing. | `0x007CA7C0`<br>`0x007C2280`<br>`0x007C36C0` |
| 3 | In state 5 it runs `0x007CC880`, `0x007CDC20`, `0x007CD350` and `0x007CD920` in that order, then `0x007CC4A0`, `0x007CBC40` and, during a reverb end, `0x007CD000`. With no next section (`+0x63C`) and no meter end (`+0x608`), it instead ends the music once no layer voice reports 2. | `0x007C7090` |
| 4 | In state 6 it waits for the music's volume (slot 26) to reach 0, then stops every voice and sets state 7. |   |
| 5 | With pausing on (`+0xCC` 1), it pauses every voice once the pause ramp `+0x1D0` reaches 0 and sets `+0xCC` to 2; while paused it stops here, except in state 6. |   |
| 6 | During a mode change it moves the mode ramp `+0x710` on by the seconds times the music's pitch, at least 0.1, and blends the two modes. | `0x007CC110` |
| 7 | It reads the music's zero-one curves and moves its ramps on, handing each changed value to the voices (below). |   |

`0x007C5650(music, seconds, curve)`, slot 2 through `0x007CA9E0`, stops a music: it ramps the volume `+0x190` to 0 and sets
state 6, or with no time, or while paused, stops every voice and sets state 7.

`0x007C5650` does nothing in states 0, 6 and 7 and always returns 0¹. Otherwise it
zeroes the qword `+0x1C8` and starts the ramp with `0x007CA560(music + 0x190, 0.0, seconds, curve, 0)`². State 6 is set for a time above 0 while `+0xCC` is not 2³. In the
other case it stops with `0x007EE670` every voice `0x007C6B80(music, i)` that is not null, for each i below the count
`0x007C6B80` bounds by, and sets state 7⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C5656`-`0x007C5675`, `0x007C5752` |
| ² | `0x007C567B`-`0x007C56A0` |
| ³ | `0x007C56A5`-`0x007C56B8` |
| ⁴ | `0x007C56CF`-`0x007C5748` |

</details>

### What the voices are given

The pass recomputes a value only when its ramp moved, and hands it to every voice through `0x007C6B80`:

| Value | From | Handed over by | Voice call |
|---|---|---|---|
| volume | slot 26: header `+0x28` times the curved ramps `+0x150`, `+0x190` and `+0x1D0` and the factors `+0x5B0`-`+0x5B8` | `0x007CE730` | `0x007EE500` |
| pitch | slot 27: the ramps `+0x310` and `+0x340` times the factors `+0x5DC`-`+0x5E8` | `0x007CCD20` | `0x007EE300` |
| granular pitch | `0x007C5DE0`: the ramp `+0x340` times `+0x5E4` | `0x007CBF70`, with `1/value` and `0.025 x value x` the meter's `+0x1C` (120 without one) | `0x007EDB60` |
| low-pass | `0x007C5F70`: the ramp `+0x370` times `+0x5EC` and `+0x5F0` | `0x007CC070` | `0x007EDD20` |
| filter reset | the flags `+0x5F4` and `+0x5F5` | `0x007CBEB0` | `0x007EA9C0` |
| pitch shifter on | the flags `+0x5F6` and `+0x5F7` | `0x007CBDD0` | `0x007EA850` |
| panning | slot 28 | `0x007CCC30` | `0x007EDE90` |
| sends | the end methods of type 3, or the send ramp `+0x840` during a reverb end | `0x007CD110` | `0x007EE470` |

Granular pitch and the pitch shifter switch apply only when header byte `+0x0A` has bit `0x1` set¹, and the ramp `+0x340` joins the pitch only then²; no shipped music sets it
([Audio effects](audio-effects.md)). `0x007CE730` gives each layer voice the volume times its own factor: `0x007C5E60` for the current set (layer
ramp `+0x3A0 + 0x30 x i`, factor `+0x5BC + 4 x i`, and the blend of the two modes' layer values) and `0x007C6A80` for
the other set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CBF70`, `0x007CBDD0` |
| ² | `0x007C6370` |

</details>

Each set also has a volume-automation ramp, `+0x290` and `+0x2D0`. During a transition `0x007CE730` multiplies the
entering set by the fade-in `+0x210` and the leaving set by the fade-out `+0x250`, each times its section's volume
(section `+0x30` from version 8, `+0x40` from version 6, otherwise 1.0).

`0x007C5C90` gives a zero-one curve its input by name: "zeroone_slot0" and "zeroone_slot1" read the ramps at `+0xF0` and
`+0x120`, and any other name an external parameter¹. The curve's kind byte `+0x06` decides where the mapped
value goes²: 1 the volume factor `+0x5B8`, 2 the pitch factor `+0x5E8`, 4 a layer's factor
`+0x5BC + 4 x layer`, and 5 the low-pass factor `+0x5F0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B0E90` |
| ² | `0x007CFD00` |

</details>

### Modes

A mode gives eight layer volumes and four more values. `0x007C8A00` fills a `0x34`-byte block from a mode record: `+0x10`,
`+0x14` (a pitch, as `2^(x/12)` when bit `0x2` of byte `+0x01` is set), `+0x18`, `+0x1C` (1.0 for a version-0 record),
two flags from bits `0x1` and `0x4` of byte `+0x01`, and the eight layer values from the record's `ModeParam` for the section¹. `0x007C6E10` resets a block: layer 0 at 1.0, the other layers 0, the four values 1.0 and both flags clear.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007D04C0` |

</details>

`0x007C8E60` fills a block between two modes at a blend `t`, and `0x007C8CE0` blends two blocks the same way. Values mix
linearly; a flag the target sets is on once `t` is above 0, a flag the target clears is off once `t` reaches 1, and
before that each keeps the start's value.

`0x007C8010(music, t)` keeps the present blend as the new start blocks (`+0x760`, `+0x7C8`) and builds the target blocks
(`+0x794`, `+0x7FC`) between mode `+0x700` and mode `+0x704` at `t`; with no other section both of its blocks are reset. `0x007CC110` blends the from and to blocks by the mode ramp into the music's factors
(`+0x5B4`, `+0x5E0`, `+0x5E4`, `+0x5EC`, the flags `+0x5F5` and `+0x5F7`) and marks them changed. When the change is
done (mode state `+0x70C` 4), `0x007C7BE0` makes `+0x704` the current mode, resets the ramp, hands every value to the
voices and sets the mode state to 1.

The present blend is `0x007C8CE0` of the old start and target blocks at the mode ramp's value v¹.
v is the target `+0x71C` for a duration `+0x724` of 0, and otherwise
`start + 0x007A9E50(elapsed / duration, curve) * (target - start)`, with the start `+0x718`, the elapsed time `+0x720`
and the curve `+0x72C`². The other section is `+0x640` when the dword `+0x650` is 7 and
`+0x63C` otherwise, and counts as absent when it is below 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C80DE`-`0x007C80ED` |
| ² | `0x007C8089`-`0x007C80D6` |
| ³ | `0x007C813D`-`0x007C8156` |

</details>

`0x007C8010` ends by zeroing the ramp's start, target, elapsed time, duration, curve, byte `+0x730` and dword `+0x734`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C829E`-`0x007C82B8` |

</details>

`0x007CC110` reads v the same way before each value. Each factor is `from + v * (to - from)`: `+0x5E0` from `+0x784` and
`+0x7B8`, `+0x5B4` from `+0x780` and `+0x7B4`, `+0x5EC` from `+0x788` and `+0x7BC`, and `+0x5E4` from `+0x78C` and
`+0x7C0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CC116`-`0x007CC3AA` |

</details>

The flag `+0x5F5` follows the to block's byte `+0x7C4`: when that is set the flag is 1 for a v above 0, when it is
clear the flag is 0 for a v of 1.0, and in both other cases it is the from block's byte `+0x790`¹. The flag `+0x5F7` follows `+0x7C5` and `+0x791` the same way². The
changed bytes `+0x5F8`, `+0x5F9`, `+0x5FA`, `+0x5FB` and `+0x5FC` are set to 1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CC27E`-`0x007CC337` |
| ² | `0x007CC3B2`-`0x007CC475` |
| ³ | `0x007CC194`-`0x007CC485` |

</details>

### Transition states

A music's transition state `+0x650` drives section changes and the change to a next music. `0x007C72A0(music, state)`
sets it and acts on entering some states; `0x007CDC20` ("Music::UpdateTransition") works each one on every pass:

| State | On entering (`0x007C72A0`) | Each pass (`0x007CDC20`) |
|---:|---|---|
| `1` | | moves to 2 once a meter is in use (`+0x648`) |
| `2` | starts a queued next music (`+0x830`, `0x007C43F0`), the stored request (`+0x6A8`; `0x007C4790`, or `0x007CAB80` with `+0x6AE` set), or the section's own next section | |
| `3` | | stops the other set's playing voices, and moves to 2 when no voices are left |
| `4` | | claims the target section's (`+0x644`) streams and moves to 2 once all, and a requested instrument's, are full |
| `5` | | refreshes the loop counts (`0x007CCDD0`) and moves to 6 at the change sample `+0x6B8` |
| `6` | resets the fade-out and, with a fade-in time `+0x6C0`, ramps the fade-in `+0x210` to 1.0 | starts the fade-out `+0x250` past its start point and moves to 7 at `+0x6BC` |
| `7` | swaps the two sets with their voice handles, counts and mode blocks (`0x007C7323`-`0x007C762F`), blends the modes again (`0x007CC110`), swaps the two volume-automation ramps and finishes the change (`0x007C7CD0`) | once the fade-out is at 0, the extra voice has ended and the fade-in is full, stops the old set and moves to 3 |
| `8` | | loads the next music (`0x007CAF70`) and plays it when ready (`0x007C43F0`), or drops it and moves to 2 |
| `9` | resets the fade-out | fades this music out from the start point and ends it (state 7) at 0 |

Case 7 prints "Music::UpdateTransition (TRANSITION_STATE_POST_ENTRY) Failed to get currentSample!" when no voice
plays. In states 5 to 7 `0x007CDC20` also keeps the change points inside the loop region and moves the other set's
volume automation (`0x007C6D00`, ramp `+0x2D0`).

`0x007C7CD0` finishes a section change: the current section becomes the previous (`+0x640`), the next becomes current,
and the next is the request's target or the new section's own next (byte `+0x22`). It then reloads the meter and the
bar, beat and tick¹, moves a running mode change's end point², and tells the callback object (slot 3).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C5FE0`, `0x007C6090`, `0x007F3800` |
| ² | `0x007CA440`, `0x007C7BE0` |

</details>

### Requests

`0x007C23C0` ("SetNextSection") checks a request and stores it at `+0x680` (target `+0x680`, sync type `+0x684`,
timing `+0x6AA`):

- Below state 2, in state 7, or with no next section (`+0x63C`) and no meter end (`+0x608`), it prints "Not appropriate state for
  transition. state_ = %d"; a bad target prints "Invalid section index = %d".
- In states 2 and 4 it only stores the request.
- Sync types 12 to 19 are the section's custom points 0 to 7: "Invalid custom point index = %d, numCustomPoints = %d"
  or "There is no custom points! index = %d" refuse a missing one.
- A request for the current section with no timing cancels a pending change; during state 5 it stops the entering
  set, turns looping back on for the current layers¹ and returns to state 3.
- Transition state 0 prints "Transition state is invalid!", and states 8 and 9 print "SetNextSection canceled!
  Transitioning to next music...".

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007EA920` |

</details>

`0x007C23C0(music, request, out)` clears the byte at `out` first¹ and tests in this order. The state test
prints its message and returns -1². In states 2 and 4 the request is stored whole
and the answer is 0, before the target is tested³. A target below 0 or
not below header byte `+0x04` then prints its message and returns -1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C23E3` |
| ² | `0x007C23F7`-`0x007C241C`, `0x007C29AE` |
| ³ | `0x007C2422`-`0x007C242B`, `0x007C2930`-`0x007C29A9` |
| ⁴ | `0x007C2431`-`0x007C2448` |

</details>

A request has no timing when its word `+0x2A` and its bytes `+0x2C` and `+0x2D` are all 0. Such a request for the
current section `+0x638` resets the stored request: -1 at `+0x680`, and 0 in the dword `+0x684`, the three qwords from
`+0x688`, the byte `+0x6A0`, the dword `+0x6A4`, the byte `+0x6A8` and the timing `+0x6AA`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C244E`-`0x007C24C7` |

</details>

With the transition state `+0x650` at 5 it then stops each voice of the entering set with `0x007EE670`, calls
`0x007EA920(voice, 1)` for each current layer whose word `+0x06` is not 0, stops the voice of `+0x6F0`, stores the
current section's signed byte `+0x22` at `+0x63C` and calls `0x007C72A0(music, 3)`¹. Every handle
is turned into its voice with `0x007B5E50`. With the transition state at 6 the same request is then stored after the
reset², and the answer is 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C24CD`-`0x007C2609` |
| ² | `0x007C260E`-`0x007C2688` |

</details>

A request with no timing for the next section `+0x63C` while the transition state is 6 or above returns 0 with nothing
stored¹. For sync types 12 to 19 the point index is `type - 12`. An index not below the current
section's word `+0x06` prints the first custom-point message, and a point list from `0x007D0120(section, out, index)`
whose word `+0x06` is 0 prints the second; both return -1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C26B9`-`0x007C26D8` |
| ² | `0x007C26DA`-`0x007C27DA` |

</details>

The transition state `+0x650` then decides through the table at `0x007C2A30`¹. 0 prints
"Transition state is invalid!" and 8 and 9 print the cancel message; these return -1. 3, 6 and 7 store the request. 1
stores it unless its sync type is 1². 5 stores it only when the voice of `+0x6F0` exists and its
`0x007EBA40` is 0 or above³. For transition states 2 and 4, above 9, and in the two cases just
named that do not store, the byte at `out` is set to 1⁴. All of these return 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C27DF`-`0x007C27FC` |
| ² | `0x007C2842` |
| ³ | `0x007C2855`-`0x007C2886` |
| ⁴ | `0x007C284C` |

</details>

A stored request copies the request's dwords `+0x00` to `+0x1C`, the byte `+0x20`, the dword `+0x24`, the byte
`+0x28`, the timing dword `+0x2A` and the byte `+0x2E` to the same offsets from `+0x680`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C2617`-`0x007C2688` |

</details>

`0x007C2A60` ("Music::CheckTransitionTime") works out how long until a request lands: the time to the next sync point of
its type¹, or to its own bar, beat and tick in the current section²; when that has passed it
warns "Failed to sync to (%d,%d,%d)" and takes the sync point. It is at least the length of the target's transition instrument (section `+0x1C`,
`0x007C6960`) when the request asks for one. With no time left it warns "Transition failed because there remains no time
for transition. keep playing" and drops the request.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C1830` |
| ² | `0x007C65C0` |

</details>

`0x007C43F0(music, next)` hands over to a next music. In states 1, 3, 6 and 7 it does nothing; when the next music's streams
are not ready it sets state 8;
otherwise it plays it at this music's next sync point (`0x007C1830`, `0x007C36C0`; "NextMusic CorePlay failed!!" on
failure), takes the fade values from the current section and sets state 9.

### Starting a section change

`0x007C4790(music, request)` ("Music::CoreSetNextSection") carries out a request:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x007C23C0` checks it; an error, or a request it does not pass on, ends the call with its answer. | `0x007C47CF`-`0x007C47E1` |
| 2 | `0x007C2A60` gives the time `T` left before the change, the change sample in the current section and the sample it measured from, and picks the transition instrument's material (`+0x6E8`); its error is returned. | `0x007C4843` |
| 3 | A target whose byte `+0x23` names another section is entered through that section first. When `+0x23` is not negative and not the current section and the request has no timing, `0x007C2A60` turns the request to that section, from its start. | `0x007C2AEF`-`0x007C2B17` |
| 4 | The pending change sample `+0x67C` is cleared to -1, and the transition state `+0x650` decides the rest. A state of 0 or less, state 3 and states above 5 print "Transition failed! transitionState_ = %d" and return -1. | `0x007C48C0`-`0x007C48F9`, `0x007C55D9` |

| State | What it does |
|---:|---|
| `5` | a change is under way: it stores the request at `+0x680`, stops the entering set and the transition voice `+0x6F0`, turns looping back on for the current layers that loop (`0x007EA920`) and sets state 3 (`0x007C48FF`-`0x007C4A85`) |
| `4` | streams are being claimed: it gives back the old target's streams (`0x007E3040`, `0x007E4F10`), claims the new target's (`0x007C3570`), stores the request and sets the target `+0x644` (`0x007C4A8A`-`0x007C4C57`) |
| `1`, `2` | in a streaming bank, while any layer of the target or the asked-for instrument has no stream or one not yet full (`0x007E2F90` below 1.0), it stores the request, sets `+0x644` and moves to state 4 (`0x007C4C5C`-`0x007C4E63`); otherwise it starts the change |

Starting the change¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C4E6C`-`0x007C55D2` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It builds the entering set's voices at `+0x70`, or prints "Create transitionVoice failed!" and returns -1. It sets the change sample `+0x67C`, the next section `+0x63C` and `+0x644` to -1, and copies the request to `+0x6B0`; the request's `+0x08` and `+0x0C` become `+0x6B8` and `+0x6BC`, and its fade-in time `+0x10` becomes `+0x6C0`. | `0x007C3230` |
| 2 | With an instrument asked for (target section version 2 or later, `+0x1C` not negative and request byte `+0x20` set), it plays it on the voice `+0x6F0`, starting at the change point. | `0x007C8440` |
| 3 | It refreshes the loop counts, sets the fade-in `+0x210` to 0 when the request has a fade-in time and to 1.0 when not, and moves to state 5 while `T` is above 0, else to state 6. | `0x007CCDD0` |
| 4 | It sets the entering set's volume automation `+0x2D0` to where the entry point falls: from the last point before it (`0x007C6D00`, kept at `+0x6FC`), a ramp from the point before that one's value, or 1.0, to the point's value over its time with its curve, already advanced by the samples since the point began. | `0x007CA560` |
| 5 | It fills the entering set's mode blocks `+0x7C8` and `+0x7FC` for the target and hands every value to the voices as the update pass does (`0x007CC110` to `0x007CD110`). | `0x007C8E60` |
| 6 | A request turned to an entry section stays stored with sync type 11, so it is carried out when that section ends; any other stored request is cleared. | `0x007C8B20`<br>`0x007C5282`-`0x007C52E1` |
| 7 | It plays the entering voices. On failure it prints "Play transitionVoice failed!", stops them and the transition voice, and returns -1. | `0x007C3D60` |
| 8 | When samples have passed since `0x007C2A60` measured, each entering voice not yet started has its start moved by that many. | `0x007C5424`-`0x007C54D0`, `0x007EE450` |
| 9 | It reads the entering set's position into `+0x668` (`0x007C68E0`; on failure it prints "Failed to get transition currentSample!" and takes -1) and adds `+0x6B8` when it is negative. It pauses the new voices when the music is paused (`+0xCC` 2, `0x007EE6F0`) and returns 0. |   |

### Reverb end

`0x007C4030(music, send, seconds, fade)`, from the end command¹, ends a music by raising one of its sends:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C5760` |

</details>

1. It needs the header ("musicData_ is not streamed yet."), a send from 1 to the header's count `+0x40` ("Invalid
   sendIndex = %d") and no reverb end already running ("Already executing reverb end!").
2. It finds the next sync point at least `seconds` ahead (`0x007C1830`; "Music::ReverbEnd failed to CalcSampleDelay").
3. It stores the send `+0x838`, the time `+0x880`, the fade `+0x884` and the point `+0x87C`, sets `+0x898` and drops
   any pending request.

On each pass `0x007CD000` waits for the point, ramps the send `+0x840` to 1.0 over the time with the curve `+0x894`, and
once it is full stops the music over the fade (slot 2).

While the byte `+0x860` is 0, the ramp to 1.0 is started (`0x007CA560` with the time `+0x880` and the curve `+0x894`)
only when the send's present value is 0 or below and the dword `+0x664` has reached the point `+0x87C`¹. On every pass the music is stopped through slot 2 with the fade `+0x884` and a curve of -1
once the send's value is 1.0 or above². Both reads take the ramp's target for a duration of 0
and otherwise ease it with `0x007A9E50`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CD006`-`0x007CD08D` |
| ² | `0x007CD097`-`0x007CD106` |

</details>

### Bar, beat and tick

A timing is a bar (`i16`), a beat (`i8`) and a tick (`i8`); a meter gives the ticks per bar (`+0x20`) and per beat
(`+0x21`; `0x007F2EA0`-`0x007F2ECB`, `0x007F30F2`-`0x007F310B`). Every helper works on the total tick count and splits
it back:

```python
total = bar * ticksPerBar + beat * ticksPerBeat + tick
bar = total / ticksPerBar
beat = (total - bar * ticksPerBar) / ticksPerBeat
tick = the rest
```

| Function | Does |
|---|---|
| `0x007F2EA0` | normalises a timing |
| `0x007F2E30`, `0x007F2F30` | one tick back, one tick forward |
| `0x007F3140` | subtracts one timing from another |
| `0x007F2F10` | rounds up to the next bar when the beat or tick is not 0 |
| `0x007F2FA0`, `0x007F3080` | round a timing (bar `+0`, beat `+2`, tick `+3`) down to the grid of a sync type, and step it by one grid unit: 3 two ticks, 4 three ticks, 5 a beat, 6 two beats, 7 a bar, 8 two bars, 9 four bars, 10 eight bars, and for the step only 2 one tick; rounding clears the smaller units, and a step carries into the next beat when the tick reaches `+0x21` (`0x007F30DB`-`0x007F30ED`) and into the next bar when `beat × +0x21 + tick` reaches `+0x20`, the ticks per bar (`0x007F30F2`-`0x007F3113`) |
| `0x007F3570` | the sample of a timing: with `d` = timing − start timing `+0x08` (`0x007F3140`), `[+0x00] + d.bar x [+0x2C] + d.beat x [+0x28] + d.tick x [+0x24]`, or `[+0x04]` at the end timing `+0x0C`; a timing before the start or past the end is clamped with a warning ("GetSampleFromTiming timing is before startTiming"), and with byte `+0x18` clear it logs "Invalid Timing!" and returns `[+0x00]` (`0x007F3570`-`0x007F37FE`) |
| `0x007F3800` | the timing of a sample, through `0x007F2EA0`; "GetTimingFromSample Invalid Timing!" outside the music |
| `0x007F3510` | the sample of a custom point for a meter cursor: when the cursor's byte `+0x18` is set, from the point record's timing dword `+0x04` through `0x007F3570` (`0x007F3523`-`0x007F3543`); otherwise `record dword +0x08 + cursor dword +0x00` (`0x007F3558`-`0x007F355B`). Both paths store `0x01CB5D58` in the first qword of the point pair |
| `0x007F3430` | the timing of a meter record `+0x08`, or with its byte `+0x18` set the later of it and a given timing, rounded down to the sync grid (`0x007F2FA0`) |
| `0x007F31C0`, `0x007F3930`, `0x007F3DE0` | clear a timing record, clear a meter cursor, store a meter's three values |

`0x007F31F0` converts between seconds, samples and these units ([Sound engine](sound-engine.md)).

### Following the play position

`0x007CD350` ("Music::UpdateTiming") keeps the music's position on each pass:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It keeps last pass's timings (`+0x65C`, `+0x660`) and reads the current sample `+0x664` from the current set. With no voice playing and no change to another section under way (transition state 5 or above), it stops every voice and sets state 7. | `0x007C5AC0` |
| 2 | A sample below the last one means the section looped, and `0x007C7950` runs. |   |
| 3 | While the sample is past the meter's end `+0x608`, it moves to the next meter, or prints "Next meter not found. currentSample = %d" when no meter is left. | `0x007C6090` |
| 4 | At the section's exit point (section `+0x0C`) with no next section, or in state 9, it sets the timing to the section's end timing `+0x2C` rounded up to a bar. During a change to another section it waits, and otherwise it logs "Music::UpdateTiming exceeded exitPoint". | `0x007F2F10` |
| 5 | When the meter carries counts (`+0x61C`), it turns the sample into a bar, beat and tick at `+0x654`, with a copy at `+0x658` moved one tick on when the sample is past half a tick. | `0x007F3800`<br>`0x007F2F30` |

`0x007C7950` handles a loop: it wraps the pending change points (`+0x67C`, the mode change's `+0x740`, the reverb end's
`+0x87C`) into the section's loop region, finishes or re-marks a mode change, restarts the volume automation at the
current point (`0x007C6D00`, ramp `+0x290`), counts the loop at `+0x670` and reloads the meter¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C6090` |

</details>

| Function | Gives |
|---|---|
| `0x007C61A0` | a section's meter count: byte `+0x04` before version 8, `u16` `+0x18` from version 8 |
| `0x007C5FE0(section, sample)` | the index of the meter holding `sample`, by each meter's start `+0x0C` |
| `0x007C6090(music, cursor, section, meter)` | loads a meter into a cursor (`0x007F3950`), or clears it and prints "Invalid section index:%d" |
| `0x007C61C0` | a section's volume-automation point count: `u16` `+0x1E` from version 10, otherwise 0 |
| `0x007C6D00(music, sample, section)` | the index of the last automation point that starts before `sample`, or -1 |

`0x007F3950(cursor, section, meter, rate)` refuses a meter below 0 or not below the section's meter count with "Invalid
meter index:%d" and returns -1¹. It copies from the meter record: bit `0x1` of its
byte `+0x01` to the cursor's byte `+0x18` and bit `0x2` to `+0x19`, the start sample `+0x0C` to the cursor's `+0x00`,
and the start timing to `+0x08`: the word `+0x06`, and the bytes `+0x04` and `+0x05` when bit `0x1` is set and bit
`0x2` is clear, else 0². The meter number goes to `+0x14` and the rate to `+0x30`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F398A`-`0x007F39AC`, `0x007F3D54` |
| ² | `0x007F39CB`-`0x007F3A43` |
| ³ | `0x007F3A46`, `0x007F3AF4` |

</details>

The end sample `+0x04` and end timing `+0x0C` come from the next meter in the same way when there is one¹; for the last meter they are the section's dwords `+0x0C` and `+0x2C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F3A5D`-`0x007F3AC7` |
| ² | `0x007F3ACD`-`0x007F3AE9` |

</details>

With the cursor's byte `+0x18` at 0 the dword `+0x10`, the word `+0x18`, the dword `+0x1C`, the word `+0x20`, the
qword `+0x24` and the dword `+0x2C` are zeroed and the answer is 0¹. Otherwise
`+0x1C` takes the meter's float `+0x08`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F3AF7`, `0x007F3D2E`-`0x007F3D4D` |

</details>

The bytes `+0x20` and `+0x21` and the dword `+0x10` take the bytes `+0x05` and `+0x04` and the word `+0x06` of the
meter itself when its bit `0x2` is set, and otherwise of the nearest earlier meter that has bit `0x2`; the two bytes
are 0 unless that meter has both bits set¹. With no such meter the same fields are zeroed,
"Can't find original meter index:%d" is printed and the answer is -1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F3B19`-`0x007F3CA6` |
| ² | `0x007F3BA9`-`0x007F3C2C` |

</details>

With `t = 60.0 / f`, `f` being the meter's float `+0x08`, the three step sizes are
`+0x24 = (int)(1.0 / b21 * t * rate)`, `+0x28 = (int)(rate * t)` and `+0x2C = (int)(b20 * t * (1.0 / b21) * rate)`,
`b20` and `b21` being the bytes `+0x20` and `+0x21`¹. Every path stores `0x01CB4450` in the first
qword of the section pair.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F3CA9`-`0x007F3D1A` |

</details>

### Timing callbacks

A music tells its callback object (`+0xB8`) when the music reaches a timing it asked for. Commands `0x29` and `0x2A`
add and remove the requests in the eight-node list `+0x8A8`. `0x007CD920`, on each pass, walks the list while the
callback object exists:

- A request of kind 0 looks at the bar, beat and tick `+0x654`, kind 1 at the rounded copy `+0x658`, and only when it
  changed since the last pass.
- A sync type of 1 to 11 fires when the timing sits on that grid (`0x007F2FA0` leaves it unchanged).
- A sync type of 12 to 19 fires when the timing equals one of that custom point list's points¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007D0120`, `0x007D05D0` |

</details>

A request that fires calls slot 4 of the callback object with the timing and the request's two values.

### Instruments

A `Magi::Instrument` plays one instrument of a music's `inst` chunk in time with that music; the run-time type data
names it in its list type, `FixedList<4, Magi::Instrument*>`. The shipped game never creates one: the start-up
value that enables the instrument builder is 0¹, so the pool, which that
builder would size for 32, and its list stay empty ([Sound driver objects](sound-driver-objects.md)). The
structure and commands below are those of this unused system. Each instrument keeps its voice at `+0x40` and a
state at `+0x58`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00210831`, `0x007A519B`-`0x007A51A0` |

</details>

| Function | Does |
|---|---|
| `0x007CEF60(instrument, music, sync, semitones, fade)` | command `0x2C`: only in state 1; stores the music and the sync type `+0x28`, starts the volume ramp `+0xB8` over the fade, sets the pitch `2^(semitones/12)` at `+0x200`, and starts it (`0x007CEAB0`) |
| `0x007CEF10` | command `0x2D`: turns off the voice's loop when it has one (`0x007EBA90`, `0x007EA920`), so it ends with its material |
| `0x007CEAB0` | adds it to the category its record's byte `+0x06` names (`0x007A9A10`): an answer of 1 sets state 7 and 2 sets state 3; while paused it sets state 4; otherwise it plays it (`0x007CEB80`), sets state 5 and calls slot 1 of the callback object. The category step runs only in states 1 to 3 of `+0x58`; a null category from `0x007AAA20` or a negative `0x007A9A10` sets state 7 and returns -1 (`0x007CEAB6`-`0x007CEAFD`). The pause test is the dword `+0x5C` equal to 2 (`0x007CEB27`). A negative `0x007CEB80(instrument, instrument + 0x40)` is returned with the state left as it was; otherwise slot 1 of the callback object `+0x48` is called with `+0x50` only when the object is not null (`0x007CEB3C`-`0x007CEB6A`) |
| `0x007CEB80` | picks the material: for kind 4 (record byte `+0x04`) material 1 when the music's next sync point is not on a bar line, otherwise 0; for kind 3 the value `+0x74` times 100; for other kinds 0. It then plays it from the music's next sync point (`0x007C1830`) with its own volume, pitch, filter flag, low-pass and panning |
| `0x007CF010(instrument, seconds)` | the pass (`0x007B82D0`): in state 5 it sets 7 once the voice has gone or ended; in states 2 to 4 it retries the start; in state 6 it stops the voice once the volume ramp `+0xB8` is at 0; then it pauses like a music and hands changed values to the voice |
| `0x007CEE30` | on free: releases the bank and calls slot 2 of the callback object |
| `0x007CEEE0` | gives the instrument's bank (`+0x38`); `0x007B8230`, from `0x007D0A20` and `0x007D0A70`, uses it to stop every instrument of one bank |

The handovers are `0x007CF4F0` (volume, slot 26, `0x007EE500`), `0x007CF4A0` (pitch, slot 27, `0x007EE300`), `0x007CF410`
(panning, slot 28, `0x007EDE90`) and `0x007CF370` (low-pass ramp `+0x140`, `0x007EDD20`); the filter flag `+0x204` goes to
`0x007EA9C0`.

## Layouts

<details>
<summary>Show the memory layouts</summary>

A section's offset table follows its name. It holds the layers, then the meters¹, then the
custom point lists² and, after `+0x06` more entries, the volume automation³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007D03B0`, `0x007D0400` |
| ² | `0x007D0120` |
| ³ | `0x007D06B0` |

</details>

| Offset | Type | Section field | Read at |
|---|---|---|---|
| `00`, `01` | `u8` | version, own index | `0x007C5BCF`, `0x007C5B8E` |
| `02`, `04` | `u16`, `u8` | table offset, name length | `0x007D03CF`, `0x007D03BA` |
| `+5` | `u8` | layer count | `0x007C5AF1` |
| `+6` | `u16` | entries between the meters and the automation | `0x007D06D2` |
| `+8` | `u32` | start sample, kept at music `+0x6BC` | `0x007C4681`, `0x007C4704` |
| `+12` | `u32` | end sample: the last meter's end and the exit point | `0x007F3ACD`, `0x007C5B9A` |
| `10`, `14` | `u32` | loop start and loop end, in samples | `0x007C5BE1`-`0x007C5C0B` |
| `+24` | `u16` | meter count | `0x007C61AE` |
| `+26` | `u16` | the meter reloaded at a loop | `0x007C1C81`, `0x007C7BA2`-`0x007C7BC2` |
| `+28` | `i16` | transition instrument | `0x007C2B9F` |
| `+30` | `u16` | automation point count | `0x007C61C9` |
| `+32` | `u8` | sync type | `0x007CAB80` |
| `+33` | `u8` | fade type, kept at `+0x6D4` | `0x007C467C`, `0x007CE283` |
| `+34` | `i8` | next section; its own index means it loops | `0x007C5B8A`-`0x007C5B92` |
| `+35` | `i8` | entry section: a request without a timing for this section plays that section first, unless it is negative or the current section ([Starting a section change](#starting-a-section-change)) | `0x007C2AEF`-`0x007C2B17` |
| `+36` | `f32` | fade seconds, kept at `+0x6C4` | `0x007C469D`, `0x007CE291` |
| `+40` | `f32` | fade start, kept at `+0x6C8` | `0x007C4690`, `0x007CE269` |
| `+44` | `bar, beat, tick` | end timing | `0x007F3AD7` |
| `+48` | `f32` | volume | `0x007CE79D` |
| `+52` | `bar, beat, tick` | loop start timing | `0x007C1CC5`, `0x007CADF1` |

A timing is `i16` bar, `i8` beat and `i8` tick (read signed, `0x007F2EAD`-`0x007F2EC0`). Each section has its layers as records:

| Offset | Type | Layer field | Read at |
|---|---|---|---|
| `+0x04` | `u16` | material in the `mtrl` chunk | `0x007CF860` |
| `+0x06` | `u16` | 1 when the layer's material loops | `0x007C5B7C` |
| `+0x08` | `u32` | start, in samples of the section | `0x007C5B5C` |
| `+0x0C` | `u32` | end, in samples of the section | `0x007C5B9D` |

| Offset | Type | Meter field | Read at |
|---|---|---|---|
| `+0x01` | `u8` | flags: `0x1` has a tempo and a start, `0x2` has its own signature | `0x007F39D0`-`0x007F39E1` |
| `+0x04` | `u8` | flag `0x2` clear: start beat; set: ticks per beat | `0x007F3A07`, `0x007F3B3E` |
| `+0x05` | `u8` | flag `0x2` clear: start tick; set: ticks per bar | `0x007F3A20`, `0x007F3B29` |
| `+0x06` | `u16` | start bar | `0x007F39ED` |
| `+0x08` | `f32` | tempo | `0x007F3B0A` |
| `+0x0C` | `u32` | start sample | `0x007F39E4` |

A meter without flag `0x2` takes its signature from the nearest earlier meter with it¹.
A meter's end is the next meter's start, and the last one's end is section `+0x0C` and `+0x2C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F3B4F`-`0x007F3C80` |
| ² | `0x007F3ACD`-`0x007F3AE9` |

</details>

### Samples and time

```python
seconds = samples / rate                                  0x007C2B41-0x007C2B5C, rate is music +0x44 (0x007C6FFC)
samples per tick = (1 / ticksPerBeat) * (60 / tempo) * rate    0x007F3CD4-0x007F3CF5
samples per beat = (60 / tempo) * rate                    0x007F3CEE-0x007F3CFC
samples per bar = ticksPerBar * (60 / tempo) * (1 / ticksPerBeat) * rate    0x007F3CFF-0x007F3D1A
```

### Three ways music repeats or moves on

- A material loop belongs to the voice. A layer with `+0x06` 1 plays its material with the loop flag, and the feed
  wraps over the material's `+0x0C` to `+0x10` ([Sound engine](sound-engine.md)).
- A section loop belongs to the music. When `+0x22` is the section's own index, `0x007C5AC0` brings the position
  back into `+0x10` to `+0x14` for a layer with flag 0¹, and `0x007CC880` restarts it.
- A request moves between sections. It comes through `0x007C23C0` and lands at a sync point, not at a loop bound
  (Requests above).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007C5B86`-`0x007C5C1D` |

</details>

A looping material has its loop twice, in the material record and in the HCA header. The two agree in 293 of the 294
looping music materials. In `music039`, material 1, the record says samples 214,160 to 3,670,159 and the HCA header
135,210 to 3,591,209: the same length, 78,950 samples earlier.

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

Over the 116 `.mab` banks, each with one music:

| Field | Value in every music |
|---|---|
| header version | 11 |
| sections | 3 |
| modes | 1 |
| start methods | 0 |
| end methods | 0 |

So the three sections are the three music versions, the mode change has no other mode to go to, and with any shipped music
commands `0x27` and `0x28` fail their method checks.

### Sections, loops and meters

[`music-sections.tsv`](music-sections.tsv) has one row for each of the 348 sections, and
[`music-section-meters.tsv`](music-section-meters.tsv) one row for each of their 4,827 meters.
`Database/Tools/catalogues/music_sections.py` produces both.

| | |
|---|---|
| rate | 48,000 in every music and material |
| sections | version 10, one layer each, sync type 7 |
| looping sections | 294 with `+0x22` their own index; each has a layer with flag 1 and a material with a loop region |
| sections that end | 54 with next section -1, none with a loop region |
| loop bounds | the section's loop region is the material's plus the layer's start in all 294 |
| layer start | 0 except `bgm_070s`, 19,484 |
| layer end | equal to the section's end in 317 of 348 |
| section start | above 0 in 151 |
| fades | 0.5 seconds and start 0 in all; type 0 in 344, type 1 in 2, type 3 in 2 |
| empty fields | `+0x06` and `+0x1E` are 0 and `+0x1C` is -1 in all 348 |
| meters | 759 with their own signature and 4,068 that use an earlier one; tempo from 25.2144985 to 250 |

The meter named by `+0x1A` holds the loop start in all 294. Through that meter, `+0x34` is the timing of the loop
start's sample in 290 of them, and one tick earlier in the other 4.

| Column | Meaning |
|---|---|
| `track`, `section`, `name` | the bank's number, the section and its name |
| `file_offset`, `version` | the section header's offset in the file, and its version |
| `sample_rate` | music `+0x44` |
| `start_sample`, `end_sample`, `loop_start`, `loop_end` | `+0x08`, `+0x0C`, `+0x10`, `+0x14` |
| `loops_itself`, `next_section` | 1 when `+0x22` is the section's own index, and `+0x22` |
| `sync_type`, `fade_type`, `fade_seconds`, `fade_start`, `volume` | `+0x20`, `+0x21`, `+0x24`, `+0x28`, `+0x30` |
| `end_bar`, `end_beat`, `end_tick` | `+0x2C` |
| `loop_bar`, `loop_beat`, `loop_tick` | `+0x34` |
| `meters`, `loop_meter` | `+0x18`, `+0x1A` |
| `word_06`, `automation_points`, `instrument`, `byte_23` | `+0x06`, `+0x1E`, `+0x1C`, `+0x23` |
| `layer_offset`, `material`, `layer_loops`, `layer_start`, `layer_end` | the layer's offset and fields |
| `material_offset`, `channels`, `codec`, `material_rate` | the material's offset, `+0x04`, `+0x05`, `+0x08` |
| `material_loop_start`, `material_loop_end`, `data_bytes` | the material's `+0x0C`, `+0x10`, `+0x18` |
| `start_seconds`, `end_seconds`, `loop_start_seconds`, `loop_end_seconds` | the four sample fields over the rate |
| `section_hex`, `layer_hex`, `material_hex` | the records as stored |
| meters: `meter`, `file_offset`, `flags`, `record_hex` | the number, the offset, `+0x01`, the record as stored |
| meters: `start_sample`, `end_sample`, `start_seconds` | `+0x0C`, the end as above, and the start over the rate |
| meters: `start_bar`, `start_beat`, `start_tick`, `end_bar`, `end_beat`, `end_tick` | the timings as above |
| meters: `tempo`, `ticks_per_beat`, `ticks_per_bar`, `meter_source` | `+0x08`, the signature, and the meter it comes from |
| meters: `samples_per_tick`, `samples_per_beat`, `samples_per_bar` | the formulas above, in whole samples |

</details>

## Modding notes

- A replacement `.mab` needs three sections, or a music version past its last section prints "Invalid section index"
  and keeps playing the old one.
- A section's sync type decides how far ahead a version change can land: the change waits for the next sync point at
  least 4.2 seconds away.

## Related

- [Music](music.md) - which track plays and the music version option.
- [Sound driver objects](sound-driver-objects.md) - the music pool and the posters.
- [Sound streaming](sound-streaming.md) - the streams a music bank reads.
- [Sound engine](sound-engine.md) - the time-unit converter.
- [Audio effects](audio-effects.md) - the pitch shifter and filters the music's voices carry.
