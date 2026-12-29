[Home](../../README.md) / [Sound and music](README.md) / Sound variations

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Sound variations: the random, ordered, cycling and switched sound kinds the driver supports, and the trigger that arms a sound | system | Sound and music | Sound effects and voices | How the sound driver chooses what to play for one sound: the class byte that selects a plain, random, ordered, cycling or switched sound, the candidate and sequence records they read, sets of candidates by group, each kind's rule with its weighted roll, rotation, cycle timer or switch range, the random seed, the trigger that arms a sequence for the next update, what a track hands its voice on each pass with its four LFOs and their ten wave shapes, and the shipped banks, where every sound is plain with at most one candidate. | 0x007B2F70, 0x007BD370, 0x007E5160, 0x007E58D0, 0x007E6360, 0x007E67C0, 0x007BD240, 0x007E7540 |

## What the player sees

- One sound in a bank always plays the same way: no shipped sound uses the driver's random, ordered, cycling or
  switched kinds.
- The variety in swings, voices and footsteps comes from the character's sound emitter, which picks a different sound
  ([Animation sounds](animation-sounds.md)).

## How it works

### The sound kinds

The factory `0x007B2F70` builds one object per sound played. It reads the sound record's class byte `+4`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B30C7` |

</details>

| Class | Object | Select |
|---:|---|---|
| `0`, `1` | `Sound` | `0x007BD370`: plays every candidate: for each of the record's `+5` candidates it finds the sequence record that entry word `+4` names and calls the trigger, whatever the trigger returns, then returns 0 (`0x007BD3D7`-`0x007BD486`, `0x007BD4BC`) |
| `2` | `RandomSound` | `0x007E5160` |
| `3` | `OrderSound` | `0x007E58D0` |
| `4` | `CycleSound` | `0x007E6360` |
| `5` | `SwitchSound` | `0x007E67C0` |

The names are the classes' run-time type names. When the bank is a streaming bank not yet loaded, the factory builds a
`VariationSound` instead¹: the bank's readiness answer, `0x007E4300` for a streaming bank, is false, and
`0x007E56E0` builds it. It keeps only the requested sound number and never selects². `0x007E56E0` runs `0x007BC8D0`, writes the classes `0x01CB8940`, `0x01CB8AA8` and `0x01CB8AB8` at
`+0x00`, `+0x08` and `+0x10` and -1 at the dword `+0x538`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B2FF2` |
| ² | `0x007E57D0`, `0x007E57C0` |
| ³ | `0x007E56E9`-`0x007E5714` |

</details>

`0x007E57D0(sound, block)` runs `0x007BDDA0` with its own arguments and then stores the block's dword `+0x34`, the id, at
`+0x538`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E57E0`-`0x007E57ED` |

</details>

The factory finds the record by its index or, for an id with bit `0x40000000` set, by the sound number at record
`+8` that equals the id without that bit¹. A number that matches no record, an index below 0
or not below the count², a class above 5³ or a null block⁴ builds nothing and returns -1⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B302C`-`0x007B308E` |
| ² | `0x007B3095`-`0x007B30A9` |
| ³ | `0x007B311D` |
| ⁴ | `0x007B30D3`, `0x007B3149` |
| ⁵ | `0x007B3170` |

</details>

Otherwise the factory runs the class's constructor: `0x007BC8D0` for classes 0 and 1¹, `0x007E50A0`,
`0x007E5810`, `0x007E5CD0` or `0x007E6700` for classes 2 to 5², or
`0x007E56E0` for the `VariationSound`³. It then runs the object's slot 40 (`+0x140`) with a block of its
arguments and returns that slot's result⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B3127` |
| ² | `0x007B30DB`, `0x007B30EE`, `0x007B3101`, `0x007B3114` |
| ³ | `0x007B3151` |
| ⁴ | `0x007B315E`-`0x007B3168` |

</details>

The factory takes the memory for the object, the id, two handles by address and three more values. It finds the bank
with `0x007B2470` from the second handle and builds the argument block for slot 40: the two handles at `+0x00` and
`+0x08`, the class `0x01CB43E0` at `+0x10`, 0 at `+0x18`, and the three values at `+0x20`, `+0x28` and `+0x30`¹. For a ready bank `+0x18` then takes the address of the sound record²; for a bank
that is not ready it stays 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B2F97`-`0x007B2FEE` |
| ² | `0x007B30C3` |

</details>

The bank's slot 3 is the readiness answer¹. For a bank that is not ready the id goes to the block's dword
`+0x34` as it came and the bank stays at `+0x38`². For a ready bank the factory takes a reader
from the bank's slot 5 and `0x007CFB30`, reads a record with `0x007CFB00(reader, out, index)`, and counts the records by
the word `+0x04` of the reader's header³. It ends the reader with `0x007CF580` before it runs
slot 40⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B2FF2` |
| ² | `0x007B3145`, `0x007B2FEE` |
| ³ | `0x007B2FFD`-`0x007B30BA` |
| ⁴ | `0x007B312F`-`0x007B313E` |

</details>

### The records

A sound record lists its candidates as 16-byte entries¹; entry word `+4` names a sequence record in the
bank's `seq ` chunk. A sequence record is read by its version byte `+0`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CFAC0` |

</details>

| Field | Versions 0-2 | Version 3 and up | Read by |
|---|---|---|---|
| weight `u8` | `+4` | `+0x10` | `0x007CF9C0`, `0x007CF830` |
| group `u8` | `+5` | `+0x11` | `0x007CF9A0` |
| switch low `f32` | `+4` (0 below version 2) | `+0x10` | `0x007CFBF0` |
| switch high `f32` | `+8` (0 below version 2) | `+0x14` | `0x007CFBC0` |

The sound record also holds the candidate count at `+5`, the category at `+6`, the sound's number at `+8`, the last
pick or cursor at `+1`, the cycle interval in milliseconds at `+0x10`/`+0x14`, the cycle group limit at `+0x18` and
the allow-repeat bit `0x20` of `+0x19`. The select writes `+1` into the loaded bank data, so every object made from one
record shares it.

`0x007CFAC0(record holder, out, i)` answers the pair {`0x01CB6E40`, address}, the address of entry i being `16 * i` past
the start of the entries: the record plus its word `+0x02` up to version 5 and the record plus its word `+0x1A` from
version 6¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CFAC0`-`0x007CFAF0` |

</details>

### Sets

Random, ordered and cycling sounds walk the candidates in sets: from a candidate, the following ones with the same
group byte join it, and only the first one's weight counts. A plain or switched sound tests every candidate on its own.

### The rules

| Kind | Rule |
|---|---|
| Random | every set of weight 0 plays; one draw `rand() % 101` (`0x007E5325`-`0x007E5348`) picks a weighted set by running total; a repeat of `+1` is replaced by the heaviest other weighted set unless `+0x19` bit `0x20` allows it |
| Order | every set of non-zero weight plays; the weight-0 sets take turns, one per play, through the cursor `+1`, which wraps (`0x007E5BC7`-`0x007E5BD2`) |
| Cycle | as Random, but a set whose group still sounds is also replaced (`0x007E5E80`); while fewer than `+0x18` groups sound it picks again every `rand() % (max - min + 1) + min` milliseconds (`0x007E65B0`, `0x007E6620`) |
| Switch | every candidate whose `low <= v < high` plays, with `v` a named value: `default`, `distance`, or a lookup by name (`0x007BD9D0`) |

`0x007E65B0(sound, block)` draws `rand() % (max - min + 1) + min` from the dwords `+0x10` and `+0x14` of the block's
record, stores `0.001 * value` in seconds at the sound's `+0x538` and ends in a jump to `0x007BDDA0` with its own
arguments¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E65C4`-`0x007E6614` |

</details>

`0x007BD9D0` reads the value's name only when the sound's slot 38 (`+0x130`) answers false, the record's version is
`0xA` or more and its class byte `+0x04` is 5¹. The name block is at the record plus its word
`+0x02` plus `(byte +0x23 + 0x10) & 0xF0`; the name is at the block's `+0x10` while its first byte is 0 and at the
block plus its word `+0x02` otherwise².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BD9E9`-`0x007BDA0A` |
| ² | `0x007BDA0C`-`0x007BDA33` |

</details>

With no name, or the eight bytes of `default` and its end¹, the value is the float `+0x514`; for
`distance`² it is `+0x508`; any other name goes to `0x007B0E90(out, name)`, whose value is used when it
answers 0 or more and 0.0 when it does not³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CB39B8` |
| ² | `0x00D4ACF0` |
| ³ | `0x007BDA3B`-`0x007BDABC` |

</details>

### The random source

`rand` is the C runtime's (import at `0x008C3098`). The driver thread seeds it once with `srand` from a microsecond
clock¹, so the draws differ on every run.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A5404`-`0x007A540B` |

</details>

### Arming

When a sound plays¹, its start step `0x007BD120` runs the select once². The select calls the
trigger `0x007BD240(sound, sequence)` for each candidate it chooses:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BDFA0` |
| ² | `0x007BD205` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It refuses in states 0, 6 and 7, returning -1. | `0x007BD252`-`0x007BD260`<br>`0x007BD365` |
| 2 | It takes the next slot, counting it before the bind. | `0x007BD266`-`0x007BD276` |
| 3 | It binds a `Sequence` object into the slot's handle at `+0x400`; a negative result skips the next two steps and is returned, with the slot still counted. | `0x007B4EF0`, `0x007BD2A7`<br>`0x007BD2AF`-`0x007BD2B1` |
| 4 | It pushes the sound's settings to it: `0x007BFE30`, `0x007BFDB0`, `0x007BFD00`, `0x007BFEB0` for indexes 0 and 1, `0x007BFBA0` and `0x007BFC30`. | `0x007BD2D8`-`0x007BD30C` |
| 5 | It arms the sequence with a start offset and a start delay, which sets its state to 2 and plays nothing. The offset is `+0x500` while the sound's state is 1 or 2 and 0 otherwise; the delay is `+0x51C`. `0x007E7300` returns -1 without arming a sequence that is not in state 1, and the trigger does not test that result. | `0x007E7300`, `0x007BD311`-`0x007BD333`<br>`0x007BD311`-`0x007BD32B`<br>`0x007BD317`<br>`0x007E7307`, `0x007E7309` |
| 6 | On every exit it sets its sequence argument's vtable word to `0x01CB4D48`; after a bind it returns the bind's result. | `0x007BD342`-`0x007BD34C`, `0x007BD35B` |

The sequence's own update `0x007E7540` counts the delay down and then starts it¹: the update in
which a delay runs out does not start it yet, the next one does. The delay is 0, so a sound starts on its sequence's
next update.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E759A`-`0x007E75C7` |

</details>

### Playing a sequence

Each kind is the `Sound` object (`0x007BC8D0` builds it, `0x007BCE00` tears it down) with its own vtable, which the
kind's constructor writes after it runs `0x007BC8D0`: `RandomSound` `0x007E50A0` writes `0x01CB87A8`, `OrderSound`
`0x007E5810` writes `0x01CB8AD8`, `CycleSound` `0x007E5CD0` writes `0x01CB8C70` and `SwitchSound` `0x007E6700` writes
`0x01CB8E08`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E50AE`, `0x007E581E`, `0x007E5CDE`, `0x007E670E` |

</details>

Each constructor writes two more class pointers, at `+0x08` and `+0x10`: `0x01CB8910` and `0x01CB8920` for `RandomSound`,
`0x01CB8C40` and `0x01CB8C50` for `OrderSound`, `0x01CB8DD8` and `0x01CB8DE8` for `CycleSound`, which also zeroes its dword
`+0x538`, and `0x01CB8F70` and `0x01CB8F80` for `SwitchSound`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E50B8`-`0x007E50CA`, `0x007E5828`-`0x007E583A`, `0x007E5CE5`-`0x007E5D04`, `0x007E6718`-`0x007E672A` |

</details>

`0x007E5DA0`, from the cycling rule, walks the sound's sequences by group¹. A sound keeps its sequences'
handles at `+0x400`, their count at `+0x4C`. `0x007E6960` builds a `Sequence` and `0x007E71F0` binds it to its record,
printing "seq data invalid!" without one.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CF9A0` |

</details>

When its delay has run out, the sequence starts its track¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E6AA0` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It finds the track record the sequence names in the bank's `trk ` chunk and creates the track: a `MaterialTrack` plays a material, a `SoundTrack` plays another sound, both over the `Track` base `0x007E7A90` (`0x007E7D40` tears it down). When that fails or the limit is reached, the steps below are left out. | `0x007B5690`<br>`0x007E9240`<br>`0x007E99E0`<br>`0x007E6B6B`-`0x007E6B76` |
| 2 | It hands the track the sequence's values; a `SoundTrack` also passes its child sound a ramp and the switch value. | `0x007E8B30`, `0x007E8B20`, `0x007E8AA0`, `0x007E8AB0`, `0x007E8AF0`<br>`0x007E9F40`, `0x007E9EF0` |
| 3 | It applies the sequence's zero-one curves of type 3 to the track (its slot 3), then runs `0x007E8960` on it. |   |

What a sequence does is written in a small program, at the record plus its `u16 +0x06` in version 3 and up¹. `0x007E6DD0` steps through it. Byte `+0x01` of an instruction is its header size, `+0x02` its code and
`+0x03` the size of its data:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CF740` |

</details>

| Code | Does |
|---|---|
| 1 | ends the program (`0x007E6EAF`); a track that plays goes on |
| 2 | asks for the start of the track whose index is the `u32` at `+0x04` (`0x007E6F0A`) |
| 3 | waits the milliseconds of the `u32` at `+0x04` (`0x007E6F38`), counted down with the sequence's pitch factors `+0x40` and `+0x44` |
| 4 | drops a start still pending and stops the track (`0x007E6F41`-`0x007E6F77`) |
| 5 | waits a random time between two values, `+0x08` and `+0x04` (`0x007E6F8E`-`0x007E6FA2`) |
| 6 | starts a loop from this instruction, repeated a random number of times between the `u16` at `+0x06` and the one at `+0x04`, without end when both are 0 (`0x007E6FCF`-`0x007E7058`) |
| 7 | goes back to the loop's start (`0x007E705D`-`0x007E7088`) |

Of the 9,836 sequences in the `.win.sab` banks, 9,824 are a start and an end. The other 12 start the track, wait and
stop it, all in six-digit banks:

| Bank | Wait in ms |
|---|---:|
| `se606055` | 17,077 |
| `se606058` | 15,996 |
| `se606062` | 10,090 |
| `se606081` | 8,670 |
| `se606093` | 9,499 |
| `se606104` | 38,733 |
| `se606123` | 19,117 |
| `se606196` | 33,863 |
| `se606201` | 5,977 |
| `se606216` | 10,128 |
| `se606217` | 15,370 |
| `se606375` | 42,965 |

The five takers store a value and set a changed mark: `0x007E8B30` the float `+0x30` and the byte `+0x1ED`, `0x007E8B20`
the float `+0x68` and `+0x1EE`, `0x007E8AF0` three floats `+0xA0`, `+0xA4` and `+0xA8` and `+0x1EF`, `0x007E8AA0` the byte
`+0x1AC` and `+0x1F1`, `0x007E8AB0` the float `+0x1A8` and `+0x1F2`, which the track's update `0x007E8BB0` reads and
clears¹, each answering 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E8BF3`-`0x007E8BFA` |
| ² | `0x007E8B30`-`0x007E8B37`, `0x007E8B20`-`0x007E8B27`, `0x007E8AF0`-`0x007E8B0A`, `0x007E8AA0`-`0x007E8AA8`, `0x007E8AB0`-`0x007E8ABA` |

</details>

`0x007E8960` runs only in state 1 of `+0x1E8` and answers -1 otherwise¹. It sets state 2, calls
`0x007E7E00` with a local float as its third argument, hands the answer of `0x007E87E0` to the track's slot 5, that of
`0x007E8740` to slot 6 and the five floats of `0x007E8410` to slot 7, and ends in a jump to slot 13 with the local float². The constructors `0x007E9240` and `0x007E99E0` run the base `0x007E7A90`, write the classes
`0x01CB90C8` and `0x01CB91E8` and zero the qword `+0x3C8`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E8966`-`0x007E8972` |
| ² | `0x007E8985`-`0x007E8A30` |
| ³ | `0x007E9249`-`0x007E925B`, `0x007E99E9`-`0x007E99FB` |

</details>

A sequence's state `+0x9C`¹ is 2 while it plays, 3 while it stops, 4 once it has ended and 5 while paused:
`0x007E7340` resumes it, `0x007E74A0` stops it and `0x007E7500` pauses it, each passing the change to its track², whose own state `+0x1E8` ends at 5. `0x007E72E0` marks a stop request unless the sequence has
ended.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E71E0` |
| ² | `0x007E8A40`, `0x007E8B40`, `0x007E8B90` |

</details>

`0x007E7300` also stores the offset at `+0xAC` and the delay at `+0xC0` and sets the byte `+0xA9` to 1¹. `0x007E7340` and `0x007E7500` store the state 2 or 5 first, then find the track from the handle
at `+0x18` with `0x007B58C0`; with no track they answer -1 and the new state stays², and otherwise they return the answer of `0x007E8A40` or `0x007E8B90`³.
`0x007E72E0` sets the byte `+0x99` to 1 unless the state is 4, and answers 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E730D`-`0x007E7329` |
| ² | `0x007E7344`-`0x007E7366`, `0x007E7504`-`0x007E7526` |
| ³ | `0x007E7371`, `0x007E7531` |
| ⁴ | `0x007E72E0`-`0x007E72F2` |

</details>

On the track, `0x007E8A40` changes the state `+0x1E8` from 3 to 2 and `0x007E8B90` from 2 to 3; each then jumps to the
track's slot 16 (`+0x80`) or slot 15 (`+0x78`) whatever the state was¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E8A40`-`0x007E8A56`, `0x007E8B90`-`0x007E8BA6` |

</details>

Each pass the sound passes its values to every sequence, which marks them changed and hands them to its track on its
own update:

| Sound value | Forwarder | Sequence setter |
|---|---|---|
| slot 26 | `0x007BFE30` | `0x007E7420` (`+0x38`) |
| slot 27 | `0x007BFDB0` | `0x007E7410` (`+0x40`) |
| slot 28, three values | `0x007BFD00` | `0x007E73F0` (`+0x48`) |
| the ramp at `+0x2B0` | `0x007BFC30` | `0x007E73D0` (`+0x54`) |
| byte `+0x3F8` | `0x007BFBA0` | `0x007E73C0` (`+0x5C`) |
| the ramps at `+0x248`, by index | `0x007BFEB0` | `0x007E7430` (`+0x60`), which also ramps a `SoundTrack`'s child |
| four bus bytes `+0x80` | `0x007BF9B0` | `0x007E7380` (`+0x6C`) |
| four send ramps | `0x007BFA60` | `0x007E73A0` (`+0x70`) |

`0x007E73D0` also sets the changed mark, the byte `+0xA5`¹. On the track side, `0x007E8A60(track, i, bus)`
stores the byte at `+0x1B4 + i` and sets the byte `+0x1F5`; `0x007E8A80` stores a float at `+0x1B8 + 4 * i` and sets
`+0x1F4`; both answer -1 for an index of 4 or more². `0x007E8AD0` stores a float at `+0x1B0` and
sets `+0x1F3`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E73D7` |
| ² | `0x007E8A60`-`0x007E8A9E` |
| ³ | `0x007E8AD0`-`0x007E8ADA` |

</details>

On the sound, `0x007BE370(sound, i, bus)` stores the bus byte at `+0x80 + i`, 0.0 at `+0x70 + 4 * i` and the word
`0x101` at `+0x60`; `0x007BE390` stores a float at `+0x70 + 4 * i` and 1 in the byte `+0x60`; `0x007BE500` stores a float
at `+0x6C` and 1 in the byte `+0x5F`. Each answers 0, and the index is not tested¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BE370`-`0x007BE38B`, `0x007BE390`-`0x007BE39F`, `0x007BE500`-`0x007BE50B` |

</details>

The track side takes them through `0x007E8A60`, `0x007E8A80` and `0x007E8AD0`. `0x007BE370`, `0x007BE390` and `0x007BE500` set a
sound's send bus and level and its main send level, and `0x007BE4D0` clears `+0x180` and ramps a value from a macro.
`0x007E71C0` gives a sequence's sound (its handle at `+0x10`) and `0x007E73E0` stores a sequence's `+0x68`.
`0x007BD5E0` gives a sound's id, its bank's number over its sound number, once the bank is ready.

### A track's command list

`0x007E7E00(track, seconds, out)` steps the track's command list and returns 0. It runs only in state 2 with no stop
asked (`+0x1E8`, `+0x1EC`; `0x007E7E08`-`0x007E7E22`). It takes `seconds * [+0x68]`, the pitch base, off the wait `+0x2C`
and does nothing more while the wait is above 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E7E28`-`0x007E7E5A` |

</details>

Otherwise it sets `*out` to 0 when `out` is not null and walks the commands at
`[+0x20] + word [[+0x20] + 2] + [+0x28]`, adding each command's `byte +1 + byte +3` to the offset `+0x28` and going on
while the command allows it¹. With `a` the command's float `+0x04`, `n`
its dword `+0x08`, `b` its float `+0x08` and `c` its byte `+0x0C`, its byte `+0x02` chooses:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E7E94`-`0x007E7ECD`, `0x007E836E`-`0x007E837E` |

</details>

| Number | What it does |
|---|---|
| 0, and any number above `0x11` | nothing |
| 1 | ends the walk and marks the stop, `+0x1EC` = 1 (`0x007E7ED7`-`0x007E7EDA`) |
| 2 | waits: `+0x2C += m * 0.001` with `m` the command's dword `+0x04`, going on only while `+0x2C` is 0 or less (`0x007E7EE9`-`0x007E7F06`) |
| 3, 4, 5, 6 | moves the volume ramp `+0x38`, the pitch ramp `+0x70`, `+0xB8` or `+0xE8` to `a` over `n * 0.001` seconds with the curve `c`, or curve 0 when the command's byte `+0x00` is 0, starting from the ramp's old target (`0x007CA560` with 1, `0x007E7F13`-`0x007E8078`) |
| `0xF`, `0x10` | the same on `+0x148` and `+0x178`, always with the curve `c` (`0x007E8081`-`0x007E80DE`) |
| 7, 8, 9, `0xA` | the value `b + (rand() % 1000) * 0.001 * (a - b)` into the offset `+0x1CC`, `+0x1D4`, `+0x1DC` or `+0x1E4`, `c` into the mode byte 4 bytes below it and 1 into the changed byte `+0x1ED`, `+0x1EE`, `+0x1EF` or `+0x1F0` (`rand` through `0x008C3098`, `0x007E80E7`-`0x007E825B`) |
| `0xB`, `0xC`, `0xD`, `0xE` | sets the LFO at `+0x1F8`, `+0x268`, `+0x2D8` or `+0x348` at once: `c` into its wave byte `+0x68`, `a` into its period ramp `+0x38` and `b` into its depth ramp `+0x08`, each over 0 seconds with curve 0 (`0x007E826B`-`0x007E8349`) |
| `0x11` | starts a curve: `+0x3B8` is the command and `+0x3C0` is 0, then `0x007E9030(track, 0.0)` (`0x007E8354`-`0x007E8369`) |

With `out` given, command 4 then adds the pitch ramp's value¹ to `*out` once for each millisecond the wait
has gone past 0, `min(n, int(-1000.0 * [+0x2C]))` steps, moving the ramp's elapsed time `+0x80` on by 0.001 each step
up to its duration `+0x84`, its active byte `+0x90` 0 once it gets there². After the walk
`*out` becomes `*out * 0.001 - value * [+0x2C]`, the last part only while the wait is below 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A9E00` |
| ² | `0x007E7F7E`-`0x007E8000` |
| ³ | `0x007E83AB`-`0x007E83DA` |

</details>

The start `0x007E8960` moves the track from state 1 to 2 and passes `out`; the update `0x007E8BB0` passes null¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E8966`-`0x007E898F`, `0x007E8BBC`-`0x007E8BC5` |

</details>

### A track's update

The track pass `0x007B5AD0` runs `0x007E8BB0(track, seconds)` on every track:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It sets the track's state `+0x1E8` to 5 when a stop was asked (`+0x1EC`), or in state 4, unless its slot 4 still answers true. |   |
| 2 | When its volume ramp or volume LFO moved, it hands `0x007E87E0`'s value to slot 5. |   |
| 3 | When its pitch ramp or pitch LFO moved, it hands `0x007E8740`'s value to slot 6. |   |
| 4 | With a curve at `+0x3B8` it moves the curve on. | `0x007E9030` |
| 5 | When a panning ramp or a panning LFO moved, it hands `0x007E8410`'s five values to slot 7. |   |
| 6 | It passes changed flags and values to slots 8 to 12: the filter flag, the values `+0x1A8` and `+0x1B0`, the four bus bytes `+0x1B4` and the four send levels `+0x1B8`. |   |

A `MaterialTrack` passes slots 5 to 8 to its voice `+0x3C8` (`0x007E95D0` volume, `0x007E9580` pitch, `0x007E9500`
panning, `0x007E92D0` the filter flag through `0x007EA9C0`). The values are:

```python
volume = base(+0x30) * ramp(+0x38), then + offset(+0x1CC) when above 0 (mode +0x1C8 = 1) or * offset (mode 2) * (1 + LFO(+0x1F8))
pitch = base(+0x68) * ramp(+0x70), then + offset(+0x1D4) (mode +0x1D0 = 1) or * offset (mode 2) * (1 + LFO(+0x268))
```

`0x007E8410` builds the five panning values: two sums (`+0xA0` plus the ramp `+0xB8`, `+0xA8` plus the ramp `+0x118`)
and three products (`+0xA4`, `+0xB0` and `+0xAC` times the ramps `+0xE8`, `+0x178` and `+0x148`). The `+0xA0` sum also
takes the offset mode `+0x1D8` and the LFO `+0x2D8`, and the `+0xA4` product the mode `+0x1E0` and the LFO `+0x348`, each
LFO added.

`0x007E8720` gives a track's sequence (its handle `+0x10`, `0x007B5070`).

### Track LFOs

A track has four LFOs of `0x70` bytes from `+0x1F8`, which `0x007F3DF0` clears when the track is built¹: a phase at `+0x00`, a depth ramp at `+0x08`, a period ramp at `+0x38` and a wave byte at `+0x68`. `0x007F40B0(lfo, seconds)` moves
a running one on: it advances both ramps and adds `seconds / period` to the phase, keeping its fraction. `0x007F3E60`
gives its value, the depth times the wave at the phase `p`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E7B58`-`0x007E7B81` |

</details>

| Wave | Shape |
|---:|---|
| 0 | flat: 0 |
| 1 | `sin(2pi * p)` |
| 2 | 1 below `p` 0.5, then -1 |
| 3 | triangle: 0 up to 1 at 0.25, down to -1 at 0.75, up to 0 |
| 4 | rising saw: `2p`, then `2p - 2` from 0.5 |
| 5 | a new random value from 0 to 1 on every call (`0x007F3E30`, from `rand`) |
| 6 | `-sin(2pi * p)` |
| 7 | -1 below `p` 0.5, then 1 |
| 8 | 0 down to -1 at 0.25, up to 1 at 0.75, then on up to 2 at the end of the cycle |
| 9 | falling saw: `-2p`, then `2 - 2p` from 0.5 |

Wave 8's last quarter is `4(p - 0.75) + 1`¹, so it does not return to 0 before the phase wraps.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F3FFF`-`0x007F400B` |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

Over all 4,609 `.sab` banks:

| | |
|---|---|
| sound records | 13,150 |
| class 0 | 1,985, with no candidate |
| class 1 | 11,165, each with one candidate |
| classes 2-5 | 0 |
| weights, groups, switch ranges, cycle intervals, allow-repeat bits | 0 in every record |

So every shipped sound is a plain `Sound`, and the random, ordered, cycling and switched rules never run.

</details>

## Modding notes

- Setting a sound's class byte to 2-5 and giving it more than one candidate turns on the driver's variation rules;
  for classes 2 to 4 the sequence records must carry the weights and groups, and for class 5 the low and high of the
  switch range. Class 4 also reads the interval and the group limit in the sound record.
- A random or cycling sound advances the C runtime's `rand`, which the driver thread alone seeds.
- More than 32 candidates would walk past the slot array, because the trigger does not check the slot count.

## Related

- [Sound banks](sound-banks.md) - the bank container and its chunks.
- [Sound effects](sound-effects.md) - the play call that reaches the driver.
- [Animation sounds](animation-sounds.md) - where the game's variation comes from.
