[Home](../../README.md) / [Sound and music](README.md) / Sound streaming

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Sound streaming: the streaming banks, their read streams and ring buffers, and how a voice claims, seeks and reads a stream | system | Sound and music | The sound engine | How the sound driver plays a bank that is not held whole in memory: the streaming sound and music banks and the checks that create them, the one to sixteen read streams each bank owns, a stream's read states and ring buffer, how a voice or a music claims a stream, requests a material, seeks into it and reads from it, how a bank is released through the job worker, and the stream object's layout. | 0x007B1AB0, 0x007B1E10, 0x007E2C50, 0x007E2BC0, 0x007E4310, 0x007E3450, 0x007E48D0, 0x007B6C50 |

## What the player sees

- Long sounds, such as spoken lines and music, start playing before their whole file is in memory.
- A streamed sound can start part-way into its file, as music does when it resumes.

## How it works

### Creating a streaming bank

The game hands the driver a buffer it has filled with the start of a bank file. `0x007A4AC0` calls `0x007B1AB0` for a
streaming sound bank and `0x007A4B30` calls `0x007B1E10` for a streaming music bank
([Sound driver objects](sound-driver-objects.md)):

| Step | What happens | Where in the code |
|---|---|---|
| 1 | A null buffer prints "CreateStreamingBank failed! streaming buffer is NULL" (or "CreateStreamingMusicBank ..."). |   |
| 2 | A buffer that overlaps one already used by a streaming bank prints "streamingBuffer already used!!!!" and returns `0x83000000`; the check walks the streaming-bank list `0x02EAD490`, comparing with each bank's buffer `+0x88` and size `+0x90`. |   |
| 3 | A music bank must ask for 2 to 16 streams, or it prints "( 2 or more && less than NUM_MAX_STREAMS ) streams are needed"; a sound bank asks for one. | `0x007B1E10`<br>`0x007B1D3F` |
| 4 | It takes a bank block and a kind 1 handle, builds a `StreamingBank` and runs its slot 8, which keeps the buffer and size, refuses a stream count outside 1 to 16 with "StreamingBank::Initialize invalid streamCount", and builds one `0xA0`-byte `AudioStream` per stream at `+0xB0`. | `0x007E2C50`<br>`0x007E32E0`<br>`0x007E2BC0` |
| 5 | It adds the bank to the streaming-bank list. `0x007E2CE0` destroys the streams and the bank. |   |

`0x007E2C50` runs the `Bank` base constructor `0x007D07C0` and writes the vtables `0x01CB84E8` at `+0x00`, `0x01CB8548` at
`+0x08` and `0x01CB8568` at `+0x50`, the job object¹. It sets up the critical section at
`+0x58` (`InitializeCriticalSection`, `0x007E2C86`), zeroes `+0x80`, the buffer `+0x88`, the size `+0x90`, the byte
`+0x94`, `+0x98`, `+0xA0`, the owner `+0xA8` and the 16 stream pointers from `+0xB0`², and
returns the bank³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E2C5D`-`0x007E2C82` |
| ² | `0x007E2C8C`-`0x007E2CC7` |
| ³ | `0x007E2CCA` |

</details>

The `Bank` base constructor `0x007D07C0` writes the vtables `0x01CB6FD8` at `+0x00` and `0x01CB7038` at `+0x08`, -1 to the
dword `+0x28`, and 0 to `+0x10`, the use count `+0x18`, the byte `+0x1C`, `+0x20`, `+0x30`, `+0x38`, `+0x40` and the
dword `+0x48`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007D07C2`-`0x007D07FD` |

</details>

`0x007E2CE0` writes the three `StreamingBank` vtables again, deletes each of the byte `+0x94` streams at `+0xB0` that is
not null through its slot 0 with the argument 1, and deletes the critical section `+0x58`¹. It
then writes the vtable `0x01CB84C0` at `+0x50` and ends in the `Bank` base destructor `0x007D0810`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E2CEA`-`0x007E2D50` |
| ² | `0x007E2D56`-`0x007E2D6E` |

</details>

### A stream's read states

Each stream has its own lock at `+0x08` and a read state at `+0x30`:

| State | Set by | Means |
|---:|---|---|
| `1` | `0x007E4F10`; `0x007E4F70` for each stream of a bank (`0x007E4FEF`) | stopped: material and owner cleared |
| `2` | `0x007E4310` | a material has been requested |
| `3`, `4` | `0x007E3450` | reading the material's chunk header, then its header |
| `5` | `0x007E4410` | marked unused by its owner |
| `6` | `0x007E3450`, `0x007E4310`, `0x007E4DB0`, `0x007E48D0` | ready: the ring buffer holds data |
| `7` | `0x007E3450` (`0x007E3C72`) | from 6, once a fill finds `writePos - readPos + buffered` at `ringSize` or more, or, for a material with no loop region, `+0x6C` at `+0x70` or more (`0x007E3A70`-`0x007E3AA2`, `0x007E3C59`) |
| `8` | `0x007E3450` (`0x007E3CAC`) | idle with its material still loaded: from 5 it empties the ring and clears the start time (`0x007E3C92`-`0x007E3CA5`) |

`0x007E3450` advances a requested stream: in state 2 it empties the ring¹ and reads the `mtrl` chunk
header; it then reads the material's header, and once the data is in it sets state 6 and seeks to the start time the
request gave². `0x007E42F0` answers whether a stream is past state 5. `0x007E4F70` stops every running stream
of a bank that has been set up (below).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E46D0` |
| ² | `0x007E48D0` |

</details>

The set-up step holds the stream's lock from `0x007E36D0`. A material whose codec is none of 1, 2, 3 and 7 is logged and
leaves by `0x007E3A53`, past the release at `0x007E3979`, so the lock stays held¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E39F6`-`0x007E3A53` |

</details>

### Requesting and claiming

- `0x007E4310(stream, material, seconds)` requests a material. When the stream already holds that material and is idle
  (state 8) it only seeks there and sets state 6; otherwise, once the bank is ready (`+0x80` = 4), it stores the
  material at `+0x34`, the start time at `+0x88` and sets state 2.
- `0x007E4310` holds the stream's lock `+0x08` throughout¹. A material below 0, or not below
  the count of the `mtrl` chunk of the bank's header (bank slot 7, `0x007E4363`; `0x007CF8B0`, `0x007E4366`-`0x007E4383`),
  or a bank that is not ready² returns -1 and changes nothing; a request returns 0³.
- In the idle case `0x007E4310` seeks⁴ only when `seconds` is above 0⁵, and it sets state 6
  either way⁶.
- `0x007E3040(bank, material)` finds a stream that holds a material and has no owner; in a sound bank whose header byte
  `+0x05` has bit `0x1` set, every material shares stream 0. `0x007E3270` gives a free stream: one with no material, or else
  one in state 8.
- `0x007E4DB0(stream, voice)` gives a stream to a voice when it has no owner (`+0x98`) and wakes an idle stream to state
  6. `0x007E4800(stream, voice)` gives it back through `0x007E4410`, which refuses below state 6 with
  "AudioStream::MarkAsUnused invalid readState_". `0x007E2EB0(bank, voice)` finds the stream a voice owns.
- A music claims the whole bank: `0x007E4D50(bank, music)` sets the bank's owner `+0xA8` when it is free, and
  `0x007E4720(bank, music)`, when it is the owner, clears it and gives back the bank's streams (below).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E4342`, `0x007E43E5` |
| ² | `0x007E43BE` |
| ³ | `0x007E4333`, `0x007E43EB` |
| ⁴ | `0x007E48D0` |
| ⁵ | `0x007E4393` |
| ⁶ | `0x007E43A7` |

</details>

`0x007CF8B0(reader, out)` works on the file at the reader's `+0x08`. The chunk table starts at the file's word `+0x06`
past its start, and for a file whose byte `+0x04` is 2 or more also past `(byte +0x09 + 0x10) & 0xF0`¹. It holds byte `+0x08` entries of 16 bytes; the first whose dword `+0x00` equals `0x01CB6EF0`,
the letters `mtrl`, gives the chunk: `out + 0x08` takes the file's address with the entry's dword `+0x08` on it, and
`out + 0x00` the vtable `0x01CB6E00`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CF8B4`-`0x007CF8DD` |
| ² | `0x007CF8E0`-`0x007CF92C` |

</details>

The case of no such entry is not handled: the offset is then read from address 8¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007CF915`-`0x007CF917` |

</details>

`0x007E4720(bank, music)` holds the bank's lock `+0x58` throughout¹. When the owner `+0xA8` is
not this music it answers -1 and changes nothing². Otherwise it clears the owner
and answers 0; only for a ready bank (`+0x80` = 4) does it go through the byte `+0x94` streams, reading each stream's
owner `+0x98` under the stream's lock and calling `0x007E4410(stream)` for every stream whose owner is not null³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E4738`, `0x007E47E8` |
| ² | `0x007E473E`-`0x007E4745`, `0x007E47E0` |
| ³ | `0x007E474E`-`0x007E47CD` |

</details>

`0x007E4F70(bank)` holds the bank's lock only while it tests `+0x80`: with 0 there it answers -1¹. Otherwise, under each stream's lock, a stream whose state `+0x30` is not 0 takes the material -1 at
`+0x34`, state 1 and a null owner `+0x98`; a stream in state 0 is left as it is². It answers 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E4F7E`-`0x007E4F97`, `0x007E4FAB` |
| ² | `0x007E4FD8`-`0x007E4FFD` |

</details>

### Reading

The voice feed reads from the ring buffer through:

| Function | Does |
|---|---|
| `0x007E2F40` | the address of the read position: base `+0x40` plus `+0x5C` modulo the ring size `+0x58` |
| `0x007E31B0` | the bytes readable in one piece from there, stopping at the end mark `+0x60`, the loop mark `+0x64` and the ring's end |
| `0x007E4680(stream, n)` | moves the read position on by up to that many bytes |
| `0x007E4860(stream, n)` | lowers the buffered count `+0x4C` by `n`, never below 0, and drops a pending skip `+0x7C` once its countdown `+0x80` runs out; that subtraction of the skip can leave `+0x4C` below 0 (`0x007E48A4`) |
| `0x007E4210`, `0x007E42A0` | whether the read position has reached the end mark (`0x007E4210`) or the loop mark (`0x007E42A0`) |
| `0x007E4E20`, `0x007E4E40` | set the loop flag `+0x84` while no loop mark is set, and at the loop mark wrap back into the material's loop region |
| `0x007E4500` | for an Ogg Vorbis material (codec byte `+0x05` = 3), sets the loop mark from its extra data once that much is buffered |
| `0x007E2F90` | the share of the ring that is filled: 0 below state 7, and 1.0 once a material has been read to its end, by the two tests below |
| `0x007E3150` | the stream's material header |

`0x007E2F90` holds the stream's lock `+0x08`. Below state 7 it answers 0.0¹. It answers 1.0 when
the material header's dword `+0x10` is not above its dword `+0x0C`, compared unsigned, and the stream's `+0x6C` is not
below its `+0x70`, compared signed². In every other case it answers
`(float)(+0x68 - +0x5C + +0x4C) / (float)+0x58`, the ring size³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E2FAC`-`0x007E2FB2` |
| ² | `0x007E2FD4`-`0x007E2FE9` |
| ³ | `0x007E2FF3`-`0x007E300B` |

</details>

`0x007E4680(stream, n)` cuts `n` to the answer of `0x007E31B0(stream)` and moves both the read position `+0x5C` and the
buffered count `+0x4C` on by it¹. `0x007E4860` subtracts `n` from `+0x4C` and replaces a result
below 0 by 0². With a pending skip `+0x7C` above 0 it also subtracts `n` from the countdown
`+0x80`; once that is 0 or less it subtracts the skip from `+0x4C`, which may then go below 0, and zeroes the skip³. Both hold the stream's lock `+0x08` and answer 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E46A1`-`0x007E46B2` |
| ² | `0x007E487E`-`0x007E488C` |
| ³ | `0x007E488F`-`0x007E48A7` |

</details>

A sound's slot 37¹ asks `0x007E3030`, which gives the fill share of the bank's first stream.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BD0A0` |

</details>

### Seeking

`0x007E48D0(stream, seconds)` turns a time into a byte offset in the material and restarts the ring there (`+0x5C`
and `+0x68` to 0, state 6). A codec it cannot seek prints "SeekData no support format!!! %d"; an Ogg Vorbis
material takes the offset from its seek table and prints "MaterialVorbisExtraData::GetSeekOffset failed!" when there is
no seek offset, and warns that seeking "will cause timing overlap when streaming Ogg vorbis file".

For HCA, codec 7, the offset is `((sample + start) >> 10) × frame bytes`, with the samples to drop at the start at
codec header `+0x0A` and the frame size at `+0x04`, 682 bytes in all music¹. The offset is a
whole frame; the decoder then drops the samples of that frame before the one asked for².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E4A61`-`0x007E4A78` |
| ² | `0x007ECDB5`-`0x007ECDD2` |

</details>

### Releasing a bank

A streaming bank is released on the job worker: `0x007E5040`, unless the bank is already released (`+0x1C`) or its
job is still queued¹, queues the bank's job object `+0x50`². Every path then ends in
`0x007D0A70`³, which stops the bank's sounds and music only for a bank whose byte `+0x1C` is set⁴ and does nothing for the others.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B7070` |
| ² | `0x007B6C50` |
| ³ | `0x007E5090` |
| ⁴ | `0x007D0A76` |

</details>

For a bank with the byte set the calls are `0x007B4960(bank, 0.0)`, `0x007B7CC0(bank, 0.0)` and, when `0x007B8220()` answers
non-zero, `0x007B8230(bank, 0.0)`; `0x007D0A70` always answers 0¹. `0x007E4260` answers that the bank
has finished once it is released, its use count `+0x18` is 0 or less and its job is done.
`0x007B6C50` puts a job in the 48-entry ring `0x02EAD8B0` with a fresh non-zero id and wakes the
worker²; with the ring full it gives id 0 and returns -1. `0x007B7070(id)` answers whether that job is
running or queued.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007D0A7F`-`0x007D0AA6` |
| ² | `0x007B6D40` |

</details>

`0x007B6C50(id, job)` holds the lock `0x02EAD828` throughout¹. The ring is full when
`posted - taken >= 48`². Each slot is 16 bytes, the id at `+0` and the job at `+8`³. It writes the id to its first argument (`0x007B6C99`; 0 at `0x007B6C84` when full), signals
the event only while a worker waits⁴ and returns 0⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B6C60`, `0x007B6D29` |
| ² | `0x007B6C6D`-`0x007B6C80` |
| ³ | `0x007B6CD5`, `0x007B6CDF` |
| ⁴ | `0x007B6CEA`-`0x007B6CF2` |
| ⁵ | `0x007B6D20` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

The read stream, `StreamingBank::AudioStream`, `0xA0` bytes, built by `0x007E2BC0`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x08` | `u8[40]` | lock | its critical section |
| `+0x30` | `i32` | readState | the states above |
| `+0x34` | `i32` | material | the material index, -1 for no material |
| `+0x38` | `u8*` | header | the material's header |
| `+0x40` | `u8*` | ring | the ring buffer |
| `+0x4C` | `i32` | buffered | bytes waiting to be read |
| `+0x58` | `i32` | ringSize | the ring's size in bytes |
| `+0x5C` | `i32` | readPos | the read position, counted from the material's data start |
| `+0x60` | `i32` | endMark | the write position at which the material's data ended (`0x007E3C1E`); -1 at first, and any value below 0 means not yet, as each wrap of the ring takes its size off (`0x007E3C36`) |
| `+0x64` | `i32` | loopMark | the write position at which the loop's end was reached and the file position went back to the loop's start (`0x007E3BE4`-`0x007E3BF6`); below 0 means not yet, as for `endMark` (`0x007E3C42`) |
| `+0x68` | `i32` | writePos | the write position |
| `+0x84` | `u8` | loop | 1 from `0x007E2BC0`; set by `0x007E4E20` |
| `+0x88` | `f64` | startTime | seconds to seek to once ready |
| `+0x90` | `StreamingBank*` | bank | the bank it belongs to |
| `+0x98` | `void*` | owner | the voice reading it, or 0 |

`0x007E2BC0(stream, bank)` writes the vtable `0x01CB84D8` at `+0x00`¹, sets up the lock
(`InitializeCriticalSection`, `0x007E2BDE`) and stores the bank at `+0x90`². It sets the read state 0,
the material -1, both marks -1 and the loop byte 1³, zeroes
`+0x38`-`+0x5F`, `+0x68`-`+0x83`, the byte `+0x85` and the owner `+0x98`⁴, and
returns the stream; `startTime` `+0x88` is not written.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007E2BD4` |
| ² | `0x007E2BE6` |
| ³ | `0x007E2BF2`, `0x007E2C25`, `0x007E2C2C`, `0x007E2C34` |
| ⁴ | `0x007E2BF5`-`0x007E2C1B`, `0x007E2C34` |

</details>

</details>

## State

<details>
<summary>Show the state it keeps</summary>

### The streaming-bank list

The list at `0x02EAD490` is an `ObjectList` ([Sound driver objects](sound-driver-objects.md)): `0x00169B10` sets it up
at start-up and `0x008B89A0` takes it down at exit, `0x007B2700` builds its nodes¹, the bank
creators add a bank at the front (`0x007AF380`, from `0x007B1DB6` and `0x007B216C`) and the update pass `0x007B2920` takes a
finished bank out (`0x007B2880`, from `0x007B2A12`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B2600`, `0x007B2854` |

</details>

`0x007B2600(list, n)` first deletes a node array the list already has: through the first node's slot 0 with the argument
3 when the qword before the array is not 0, else by `0x00210EB0` on the block 8 bytes before it¹.
It zeroes the qwords `+0x10`, `+0x18`, `+0x20` and `+0x28` and the dword `+0x0C`; for `n` = 0 it stops there and
answers -1². Otherwise `+0x08` takes `n` and `0x007AD460(8, 0x28 * n + 8, 0)` gives a block whose
first qword is `n`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B2615`-`0x007B2635` |
| ² | `0x007B2641`-`0x007B2658` |
| ³ | `0x007B2665`-`0x007B269B` |

</details>

Each `0x28`-byte node after that qword takes the vtable `0x01CB4C80`, 0 at `+0x08` and `+0x10`, -1 in the dword `+0x18`,
0 in the dword `+0x1C` and 0 at `+0x20`¹. The array goes to `+0x10`, null when the block was
refused, and `0x007B6AA0(list)` runs in both cases². At exit `0x008B89A0` writes the vtable
`0x01CB4AF8` at `0x02EAD490`, deletes the array in the same two ways, zeroes `0x02EAD49C` and `0x02EAD4A0`-`0x02EAD4BF`, and
leaves the vtable `0x01CB4470`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B26AA`-`0x007B26CE` |
| ² | `0x007B26D2`-`0x007B26DC` |
| ³ | `0x008B89A4`-`0x008B8A00` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EAD498` | `i32` | 0 | list `+0x08`, capacity: the nodes the list holds | `0x00169B10`, 0 with `+0x0C` (`0x00169B2D`); through the address: `0x007B2600` (`0x007B2665`), from `0x007B2700` | through the address: `0x007B6AA0` (`0x007B6AB1`, `0x007B6AE6`), from `0x007B2600` (`0x007B26DC`); `0x007B2880` (`0x007B2888`), from `0x007B2920` |
| `0x02EAD49C` | `i32` | 0 | list `+0x0C`, nodes in use | `0x00169B10` (`0x00169B2D`); `0x008B89A0`, 0 (`0x008B89DD`); through the address: `0x007B2600` (`0x007B2651`) with `0x007B6AA0` (`0x007B6AF5`), from `0x007B2700`; `0x007AF380` (`0x007AF459`), from `0x007B1AB0` and `0x007B1E10`; `0x007B2880` (`0x007B2908`), from `0x007B2920` | through the address: `0x007AF380` (`0x007AF459`); `0x007B2880` (`0x007B2908`) |
| `0x02EAD4A0` | `void*` | 0 | list `+0x10`, the `DriverListNode` array | `0x00169B10` (`0x00169B34`); `0x008B89A0`, 0 after freeing it (`0x008B89F1`); through the address: `0x007B2600` (`0x007B2641`, `0x007B26D5`), from `0x007B2700` | `0x008B89A0`, which frees it at exit (`0x008B89A4`); through the address: `0x007B2600` (`0x007B2615`) with `0x007B6AA0` (`0x007B6AA0`, `0x007B6AC0`, `0x007B6AC9`), from `0x007B2700`; `0x007B2880` (`0x007B2898`), from `0x007B2920` |
| `0x02EAD4B0` | `void*` | 0 | list `+0x20`, the first node in use; each node holds its bank at `+0x20` and the next node at `+0x10` | `0x00169B10` (`0x00169B3C`); `0x008B89A0` (`0x008B8A00`); through the address: `0x007B2600` (from `0x007B2700`), `0x007AF380` (from `0x007B1AB0`, `0x007B1E10`), `0x007B2880` (from `0x007B2920`) | `0x007B1AB0` (`0x007B1B62`) and `0x007B1E10` (`0x007B1EE7`), which walk the banks for an overlapping buffer; `0x007B2920` (`0x007B29E5`), which finds the node of the bank it retires |

### The job ring

`0x007B6C50` and the worker `0x007B6D40` share the ring `0x02EAD8B0` under the lock `0x02EAD828`. They count jobs posted and
taken in two words and use the slot `count mod 48`¹; when the taken
count `0x02EAD894` and the posted count `0x02EAD898` have both reached 48, `taken >= 48 && posted >= 48`, the worker
reduces each to its remainder mod 48, `taken % 48` and `posted % 48`²; while either is below
48 it leaves both as they are³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B6C9B`-`0x007B6CDF`, `0x007B6D99`-`0x007B6DCB` |
| ² | `0x007B6DD2`-`0x007B6E21` |
| ³ | `0x007B6DD6`, `0x007B6DDC` |

</details>

The worker sleeps on a
manual-reset event guarded by the lock `0x02EAD850`: it registers as a waiter, waits until a post has raised the
generation and released waiters remain, and the last released waiter resets the event¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B6E66`-`0x007B6F30` |

</details>

The worker runs while the stop flag `0x02EAD890` is 0, testing it first and at the end of every turn¹. A turn that finds a job copies its 16-byte ring entry to `0x02EAD8A0`,
releases the lock `0x02EAD828`, calls slot 1 of the job object `0x02EAD8A8` when it is not null, takes the lock again and
zeroes the id `0x02EAD8A0` and the object `0x02EAD8A8`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B6D44`-`0x007B6D4D`, `0x007B6F43`-`0x007B6F4C` |
| ² | `0x007B6DC6`-`0x007B6E5A` |

</details>

A turn that finds no job adds itself to the waiters `0x02EAD880` and reads the generation `0x02EAD888` under the lock
`0x02EAD850`, releases both locks and waits on the event with no time limit¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B6E66`-`0x007B6EAA` |

</details>

After each wake it tests, under `0x02EAD850`, that `0x02EAD884` is above 0 and the generation has changed, and waits again
when either fails¹. It then takes `0x02EAD828` before `0x02EAD850` and lowers `0x02EAD880` and
`0x02EAD884` by one each². Every turn ends by releasing `0x02EAD828`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B6EB0`-`0x007B6EE6` |
| ² | `0x007B6EE8`-`0x007B6F0F` |
| ³ | `0x007B6F36` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EAD858`, `0x02EAD860`, `0x02EAD868`, `0x02EAD870` | `u8[8]` each | 0 | bytes `+0x08`-`+0x27` of the event's lock `0x02EAD850`, a Windows critical section (`InitializeCriticalSection`, import `0x008C20B0`), whose state Windows keeps there | `0x00169E90`, 0 (`0x00169EA4`, `0x00169EAB`, `0x00169EB2`, `0x00169EB9`), then `InitializeCriticalSection` through the address (`0x00169ED5`); `EnterCriticalSection` and `LeaveCriticalSection` (`0x008C20B8`, `0x008C20C0`) through the address, from `0x007B6C50` (`0x007B6CE4`, `0x007B6D1A`) and `0x007B6D40` (`0x007B6E6D`, `0x007B6E86`, `0x007B6EB7`, `0x007B6EDE`, `0x007B6EFC`, `0x007B6F1F`); `DeleteCriticalSection` (`0x008C20D0`) from `0x008B8D40` at exit (`0x008B8D5C`) | only those Windows calls, through the address |
| `0x02EAD878` | `void*` | 0 | the event's handle, `CreateEventW` with manual reset, not signalled | `0x00169E90`, 0 and then the handle (`0x00169EC0`, `0x00169F07`) | `0x007B6C50`, `SetEvent` (`0x007B6CF4`); `0x007B6D40`, `WaitForSingleObject` and `ResetEvent` (`0x007B6EA0`, `0x007B6F29`); `0x008B8D40`, `CloseHandle` at exit (`0x008B8D44`) |
| `0x02EAD880` | `i32` | 0 | the waiters on the event | `0x00169E90` (`0x00169EC7`, `0x00169EE0`); `0x007B6D40`, 1 more before the wait and 1 less after (`0x007B6E73`, `0x007B6F02`) | `0x007B6C50`, which signals only when it is above 0 (`0x007B6CEA`, `0x007B6D01`) |
| `0x02EAD884` | `i32` | 0 | the waiters the last signal releases: a post sets it to the waiter count, each released waiter takes 1, and the one that brings it to 0 resets the event | `0x00169E90` (`0x00169EC7`, `0x00169EE9`); `0x007B6C50` (`0x007B6D07`); `0x007B6D40` (`0x007B6F0F`) | `0x007B6D40` (`0x007B6EBD`, `0x007B6F16`) |
| `0x02EAD888` | `i32` | 0 | the signal generation, 1 more on each post that signals; a waiter leaves only when it differs from the value it saw on arrival | `0x00169E90` (`0x00169ECE`, `0x00169EF1`); `0x007B6C50` (`0x007B6D0D`) | `0x007B6D40` (`0x007B6E80`, `0x007B6EC7`) |
| `0x02EAD894` | `i32` | 0 | the jobs taken | `0x007B6D40` (`0x007B6DB1`, `0x007B6E21`); `0x007B6F70`, 0 (`0x007B6FB0`) | `0x007B6C50` (`0x007B6C77`); `0x007B6D40` (`0x007B6D87`); `0x007B7070` (`0x007B7099`) |
| `0x02EAD898` | `i32` | 0 | the jobs posted; the ring is full at 48 more than the jobs taken | `0x007B6C50` (`0x007B6CB9`); `0x007B6D40` (`0x007B6E1A`); `0x007B6F70`, 0 (`0x007B6FC2`) | `0x007B6C50` (`0x007B6C6D`); `0x007B6D40` (`0x007B6D7D`); `0x007B7070` (`0x007B709F`) |
| `0x02EAD89C` | `i32` | 0 | the last job id given; the next is 1 more, skipping 0 (`0x007B6C8E`-`0x007B6CA3`) | `0x007B6C50` (`0x007B6CA3`); `0x007B6F70`, 0 (`0x007B6FCA`) | `0x007B6C50` (`0x007B6C8E`) |

No other instruction reaches these globals.

</details>

## Modding notes

- A streaming music bank can carry at most 16 streams; each layer of a music that plays at the same time needs its
  own.
- Ogg Vorbis materials can be streamed, but a seek into one may overlap its timing; HCA materials seek exactly.

## Related

- [Sound driver objects](sound-driver-objects.md) - the bank handles and the update pass.
- [Sound engine](sound-engine.md) - the voice feed that reads the streams.
- [Interactive music](interactive-music.md) - music banks and their streams.
- [Voices](voices.md) - the spoken lines the game streams.
