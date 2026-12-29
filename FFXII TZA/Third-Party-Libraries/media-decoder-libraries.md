[Home](../../README.md) / [Third-party libraries](README.md) / Media decoder libraries

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Media decoder libraries: libwebm, libvpx VP8, libvorbis, Tremor, libogg and the CRI HCA decoder as the game uses them | system | Third-party libraries | Library details | The decoders linked for movies and sound: libwebm's mkvparser and libvpx 1.6.0's VP8 decoder with libvorbis for the WebM movies, opened in one call that picks the video and audio tracks; and the CRI HCA decoder and Tremor with vorbisfile and libogg for the sound driver's bank materials. For each, what identifies it, its span, the entry points the game calls, and the VP8 codec interface with its control map. | 0x0067A480, 0x00679A50, 0x00679600, 0x006CCB00, 0x0016F070, 0x01CDB290, 0x01CDB320, 0x0016DEC0, 0x0016DFE0, 0x0016E040, 0x0016DDD0, 0x0016EE70, 0x0016F080, 0x00801210, 0x00803190, 0x008800C0, 0x00882AC0, 0x007F5970, 0x007F6750, 0x007F6280, 0x007F6730, 0x007BA7E0, 0x0017C890, 0x01CEB590, 0x00121DB0, 0x01CBA5D0, 0x01CBA610, 0x00679BF0, 0x006CC6A0, 0x006CC7C0, 0x0016FE80, 0x001294D0, 0x007FF1C0 |

## What the player sees

The full-motion movies are WebM files: libwebm's `mkvparser` reads the container, libvpx decodes
the VP8 picture and libvorbis the sound track. Music, voices and sound effects come from the sound
banks, whose materials the sound driver decodes with the CRI HCA decoder or, for Ogg Vorbis
material, with Tremor and libogg. None of these libraries is the game's own code; each is linked in
whole or in part as its authors published it.

When a movie opens, the game keeps its picture track and the sound track whose language matches the movie player's
English or other-language flag (with fewer than three tracks, any sound track). It then reads the file's blocks into
queues that a picture thread and a sound thread decode separately.

## How it works

### Opening a movie

`0x0067A480(player, path, flag)` opens a movie for the movie player `0x001B7F30` (call at `0x001B8029`).
It is `PVideoPlaybackWin32`'s open, the class its two thread names carry:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It counts the processors in the process affinity mask, or asks `GetSystemInfo` when the mask is empty, and builds the VP8 decoder configuration `{threads, 0x780, 0x438}` (1920 x 1080). |   |
| 2 | It starts the VP8 decoder: `0x0016DEC0` (`vpx_codec_dec_init_ver`) with the interface `0x0016F070` returns, that configuration, flags 0 and ABI version 10 (call at `0x0067A57D`). |   |
| 3 | It opens the file with the game's own `mkvparser::IMkvReader`, `0x006CCB00`, which reads through the engine's file stream. | `0x00597930` |
| 4 | It parses the container: the segment is created and loaded, and each track is read from the track list. `0x008028F0` answers the track count, `([+0x30] - [+0x28]) >> 3`; `0x00802880(list, i)` answers the qword at index i of the array `+0x28`, or 0 for an index at or past that count. | `0x00801210`<br>`0x00803190`<br>`0x008028E0`, `0x008028F0`, `0x00802880`<br>`0x008028F0`-`0x008028F8`<br>`0x00802880`-`0x00802898` |
| 5 | A track of type 1 becomes the video track (`+0x478`). A track of type 2 becomes the audio track (`+0x480`) when its language equals "eng" exactly as the player's flag `+0x538` asks (0 for English, 1 for another language), or when the file has fewer than three tracks. The loop does not stop at a match: with three or more tracks, the last audio track that passes the language test wins. | `0x00D6CDC0` |
| 6 | It reads the video's frame rate (`0x008024F0`, 29.97 when the file gives 0), width, height and duration. | `0x00802A00`<br>`0x00802500`<br>`0x008020D0` |
| 7 | With an audio track it starts libvorbis; when that fails the movie plays silent. | `0x00679A50` |
| 8 | It starts the threads `PVideoPlaybackWin32::_VideoDecodingThread` and, with audio, `PVideoPlaybackWin32::_AudioDecodingThread`. The thread function `0x0067A230` calls the video work `0x0067A010` with its own argument and returns 0. | `0x0067A230`<br>`0x00679A40`<br>`0x0067A234`-`0x0067A239` |

Before step 1 the open zeroes `+0x530`. When the byte `+0x210` is not 0 it runs the close `0x0067A9B0`, and otherwise
`0x0067A350(player, 0, 0x5A, 0)`¹. It then zeroes the bytes `+0x4E5` and `+0x534` and the dword
`+0x278`, sets the byte `+0x4F4` to 1, stores `GetTickCount` at `0x02E3F800` and keeps its third argument as the byte
`+0x26C`². It answers 0 when the decoder's start or the reader's open gives anything but 0³, and 1 at its end⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067A4AE`-`0x0067A4CE` |
| ² | `0x0067A4D3`-`0x0067A4FA` |
| ³ | `0x0067A582`-`0x0067A59E` |
| ⁴ | `0x0067A949` |

</details>

In step 5 the track's type is `0x00802900(track)` and its language `0x00802510(track)`; a language pointer of 0 counts as
another language¹. The comparison takes four bytes, so the language must be "eng" and end there².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067A624`-`0x0067A65A` |
| ² | `0x0067A639`-`0x0067A654` |

</details>

From step 6 it keeps the frame time `1000.0 / rate` as a double at `+0x280`¹, the width at
`+0x2E0` and the height at `+0x2E4`², and the duration `0x008020D0() * 0.001 * 0.001` as an
unsigned qword at `+0x270`³. It also stores `width >> 1` at `+0x51C`, `height >> 1` at
`+0x520`, `width * height` at `+0x524` and `(width * height) >> 2` at `+0x528`⁴, and
`[+0x270] / rate`, converted to a whole number toward 0, at `+0x518`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067A6C4`-`0x0067A6D7` |
| ² | `0x0067A6DF`-`0x0067A6FD` |
| ³ | `0x0067A703`-`0x0067A777` |
| ⁴ | `0x0067A74F`-`0x0067A792` |
| ⁵ | `0x0067A784`-`0x0067A7BE` |

</details>

In step 7 a failed `0x00679A50` zeroes the audio track `+0x480`¹. With audio the open then calls
`0x006794D0(player + 0x488, channels)`, the channel count being the dword `+0x324`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067A7C6`-`0x0067A7D2` |
| ² | `0x0067A7D9`-`0x0067A7F0` |

</details>

Before the threads it sets up two queues with `0x006CC5A0`, both with the functions held at `0x01F2EAA8` and `0x01F2EAB0`.
The frame size `+0x52C` is `[+0x524] + ([+0x524] >> 1)`¹. The player's own queue gets
`0x2000000` and the frame size²; the queue at `+0xA8` gets `([+0x52C] + 0x10) * [+0x2F0]` and the frame
size³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067A7F5`-`0x0067A81F` |
| ² | `0x0067A826` |
| ³ | `0x0067A82B`-`0x0067A857` |

</details>

For the video thread it zeroes `+0x260`, builds a start record with `0x005CC8C0(record, 0x0067A230)`, adds the player as
the argument, the values 2 and 1 and the name "PVideoPlaybackWin32::_VideoDecodingThread"¹, and starts it
on the object `+0x218` with `0x005CD1E0`; the bytes `+0x230` and `+0x2E8` become 1². With audio
it does the same for `0x00679A40` with `+0x264`, the name at `0x00D6CE48`, the object `+0x238` and the bytes `+0x250` and
`+0x2E9`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D6CE18` |
| ² | `0x0067A85C`-`0x0067A8BA` |
| ³ | `0x0067A8C3`-`0x0067A914` |

</details>

Last it calls `0x005CD0E0(player + 0x508, 1)`, sets the byte `+0x510` to 1 and the play state `+0x268` to 1, and calls
`0x005CD5E0(player + 0x4F8)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067A91B`-`0x0067A944` |

</details>

The reader and the segment calls of steps 3 and 4:

- `0x006CCB00(reader, path)`, called on the player's `+0x290`¹, returns -1 for a null path or when the
  reader's `+0x10` already holds a stream². It allocates `0x30` bytes through `0x00210EC0`
 ³, opens the path in that block with `0x00597930(block, path, 1, 1)`⁴, keeps the block at
  `+0x10`⁵ and returns 1 when it is null.
- It then stores the stream's 32-bit `+0x00`, read by `0x001FDF70`, at `+0x08`⁶ and
  returns 1 when that is 0 and 0 otherwise⁷. The open gives up on any result but 0⁸.
- `0x00801210(reader, 0, &segment)` (call at `0x0067A5D0`, the segment pointer at the player's `+0x288`) returns -1 for a
  null reader or a negative position⁹ and otherwise clears the segment pointer¹⁰.
  It asks the reader's slot `+0x08` for the total and available lengths¹¹ and returns a negative status as
  it is, or -1 when the available length is negative or above a known total¹².
- It walks the top-level elements from the position, reading each ID¹³ and size¹⁴ with
  their lengths from `0x00802910`. An element other than Segment `18538067` is skipped by its size¹⁵.
- For such an element a size of all ones, `(1 << 7 * len) - 1`¹⁶, or an end past the
  total returns -2¹⁷, as does reaching the total¹⁸; data not yet in the
  reader returns the position `pos + len` it needs¹⁹.
- For the Segment it allocates `0xB8` bytes through `0x008098D4` with `0x02EAECF1`²⁰ and builds the
  segment there with `0x007FFBC0(block, reader, element start, data start, size)`²¹, the size being -1
  when it is all ones or runs past the total²². It stores the segment²³ and
  returns 0, or -1 when the block is null²⁴.
  - `0x007FFBC0` stores the reader at `+0x00`, the element start at `+0x08`, the data start at `+0x10` and again at
    `+0x60`, and the size at `+0x18`; it zeroes every other field from `+0x20` to `+0xB0` and returns the block
   ²⁵.
- `0x00803190(segment)` returns -1 when the segment's `+0xA0` is not null or `+0xB0` or `+0xA8` is not 0
 ²⁶. It parses the headers with `0x00806F20`²⁷ and returns a negative result as it
  is and -3 for a positive one²⁸. With a null Info `+0x78` or Tracks `+0x80` it returns -2
 ²⁹.
- Otherwise `0x00803190` calls `0x00803230` until that returns a negative value, which it returns, or 1 or more,
  which returns 0³⁰. The open tests neither the result of `0x00801210` nor that of
  `0x00803190`: it reads `+0x288` and goes on³¹.
  `0x00803230` repeats `0x00801550` while its answer is above 1 and returns the first answer of 1 or less
 ³².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067A597` |
| ² | `0x006CCB24`, `0x006CCB29` |
| ³ | `0x006CCB35` |
| ⁴ | `0x006CCB53` |
| ⁵ | `0x006CCB5D` |
| ⁶ | `0x006CCB6E`, `0x006CCB73` |
| ⁷ | `0x006CCB7A` |
| ⁸ | `0x0067A59E` |
| ⁹ | `0x00801226`, `0x0080122F` |
| ¹⁰ | `0x00801245` |
| ¹¹ | `0x00801250` |
| ¹² | `0x00801284` |
| ¹³ | `0x00807E20` |
| ¹⁴ | `0x00807F30` |
| ¹⁵ | `0x008013C8` |
| ¹⁶ | `0x00801385`-`0x0080138E` |
| ¹⁷ | `0x0080139D`, `0x008013B7` |
| ¹⁸ | `0x008012A8` |
| ¹⁹ | `0x0080145D`, `0x008013D0` |
| ²⁰ | `0x00801418` |
| ²¹ | `0x00801438` |
| ²² | `0x008013E8`-`0x00801409` |
| ²³ | `0x00801440` |
| ²⁴ | `0x00801443`-`0x0080144C` |
| ²⁵ | `0x007FFBC0`-`0x007FFC34` |
| ²⁶ | `0x00803196`-`0x0080321A` |
| ²⁷ | `0x008031B5` |
| ²⁸ | `0x008031C1` |
| ²⁹ | `0x0080320F` |
| ³⁰ | `0x008031E0`-`0x00803207` |
| ³¹ | `0x0067A5D5`, `0x0067A5E1` |
| ³² | `0x00803240`-`0x00803255` |

</details>

What the movie files hold is on
[Standard file formats](../Game-Files-And-Data-Tables/standard-file-formats.md).

### Reading the movie's blocks

`0x00679ED0` loops until the player's `+0x258` is 1, waiting on the event at `+0x4F8`; while the play
state `+0x268` is 1 or 2 and `+0x25C` is not 2, it runs `0x00679BF0`, which reads the whole file:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It sets `+0x25C` to 1 and walks the clusters from the segment's first (`0x008022F0`, next with `0x008025B0`) and the blocks of each, stopping early when `+0x268` becomes 3. `0x008022F0` answers the first entry of the array `+0xA0` when that pointer is set and the count `+0xA8` is above 0, and the address of the segment's `+0x20` otherwise. | `0x008022F0`-`0x00802309` |
| 2 | A block whose track number names no track is skipped after a log line (`0x00D6CDA0`, through `0x0017D280`). A failed step to the next block logs "Error parsing next block of cluster" and returns. |   |
| 3 | Video blocks (type 1) always pass. Audio blocks (type 2) pass the same language test the open applies: language "eng" matching flag `+0x538`, or fewer than three tracks. | `0x00D6CDC0` |
| 4 | Each frame of a passing block gets a slot in a queue, video at `+0x00` and audio at `+0x150` when the movie has an audio track (`+0x480`): `0x006CC6A0` reserves the frame length rounded down to 16 plus 16 bytes, the reader's slot 0 (`+0x290`) reads the frame into the slot's data, and a read that returns 0 commits the slot. | `0x006CC710` |
| 5 | At the end it starts again from the first cluster when the byte `+0x26C` is set and the state is not 3. Otherwise it stops both queues, sets `+0x25C` to 2 and signals `+0x508`. | `0x006CC670` |

### The frame queues

The player holds three `0xA8`-byte ring queues: compressed video at `+0x00`, decoded pictures at
`+0xA8` and compressed audio at `+0x150` (see Layouts). Each entry is a 16-byte header, the slot size
and the data length, followed by the data; an entry takes its slot size plus 16 bytes. One function
per step:

| Function | Step |
|---|---|
| `0x006CC6A0(q, size, length)` | writer: wait for room, write the header at the write offset, return it; it passes `0x006CC7C0` the reserved end `+0x18`, the write offset `+0x14`, the size, the read offset `+0x10` and the space event `+0x28` (`0x006CC6D4`), stores `size` at the header's `+0x00` and `length` at its `+0x04` (`0x006CC6E7`, `0x006CC6E9`), and returns 0 when the wait returns false (`0x006CC6DB`, `0x006CC701`) |
| `0x006CC710` | writer: commit; count the entry, move the write offset, signal the data event |
| `0x006CC4F0` | reader: wait for an entry and return its header |
| `0x006CC550` | reader: release; count it, move the read offset, signal the space event when the writer waits |
| `0x006CC7C0` | the shared wait: blocks on the queue's event (`0x005CD840`) until the end offset fits, wraps it at the capacity, and returns false once the queue is stopped. With the arguments (q, end, offset, size, other, event) it stores `*end = offset + size + 16` (`0x006CC7DF`-`0x006CC7EC`); the limit is `*other`, or `*other + capacity` (`+0x4C`) when `offset > *other` (`0x006CC806`-`0x006CC80B`); `*end < limit`, compared unsigned, fits (`0x006CC811`) and returns true after an end that reached the capacity becomes `*end - capacity` (`0x006CC82D`-`0x006CC835`); a slot that does not fit returns false when `+0x48` is clear (`0x006CC825`) and otherwise waits on `event` and tests again (`0x006CC81E`) |
| `0x006CC580` | entries waiting: written minus read, 0 while `+0x20` is clear |
| `0x006CC920` | waits on the space event and sets it again; false once the queue is stopped |
| `0x006CC670` | stop: clear `+0x48` and set both events, so every waiter returns |

The video work `0x0067A010` takes each packet from the first queue, passes it to `vpx_codec_decode`¹, releases it, and copies the three planes of every decoded image² into a
reserved slot of the picture queue. While that queue holds more than `+0x2F0` minus 3 pictures it
waits through `0x006CC920`. When the movie closes, `0x0067A9B0` closes the reader with `0x006CCA70`³, which closes the `0x30`-byte file stream at reader `+0x10`⁴ and frees it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016DFE0` |
| ² | `0x00679570` |
| ³ | `0x0067AA59` |
| ⁴ | `0x0059BD80` |

</details>

`0x005CD840(event)` calls `WaitForSingleObject` on the handle at the event's `+0x00` with no time-out and answers 0.
Only a result of `0x80` answers 9, after `GetLastError`, `FormatMessageA` with the flags `0x1300` and, when that gave
a text, `LocalFree` of it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005CD844`-`0x005CD8A1` |

</details>

`0x0067A9B0` does nothing unless the play state `+0x268` is 1, and answers 1 in every case¹. It sets the state to 3 and `+0x260` to 1 and calls `0x006CC670` on the player's own queue; with an audio
track at `+0x480` it also sets `+0x264` to 1 and calls `0x006CC670` on the audio queue `+0x150`².
It waits on the handle at `+0x508`³, passes it to `0x005CD700` and zeroes the byte `+0x510`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067A9B6`-`0x0067A9C2`, `0x0067AB2E` |
| ² | `0x0067A9C8`-`0x0067AA02` |
| ³ | `0x005CD840` |
| ⁴ | `0x0067AA07`-`0x0067AA1F` |

</details>

The segment at `+0x288`, when there is one, goes through its destructor `0x008001B0` and the sized release `0x00809950`
with `0xB8`, and the pointer is zeroed¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067AA26`-`0x0067AA4E` |

</details>

`0x008001B0` destroys and frees every cluster of the array `+0xA0` with its block entries, the array itself, the Tracks
`+0x80` with every track, the Info `+0x78` with its three texts, the Cues `+0x88` and the objects `+0x90`, `+0x98` and
`+0x70`, each when there is one¹. Last, `0x007FFEE0` destroys the block entries of the cluster
inside the segment at `+0x20` and frees their array `+0x50`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008001B7`-`0x0080037E` |
| ² | `0x00800383`-`0x0080038D` |

</details>

After the reader's close, `0x006CC670` runs on the queue `+0xA8` and, with audio, on `+0x150` again¹. The object `+0x218` goes through `0x005CD330` and `0x005C5230` and its byte `+0x230` is zeroed,
and the codec `+0x2A8` is destroyed².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067AA5E`-`0x0067AA7B` |
| ² | `0x0067AA80`-`0x0067AAAB` |

</details>

With audio, `0x005CD5E0` runs on `+0x4B8` and on `+0x4D0`, the object `+0x238` goes the same way as `+0x218` with its
byte `+0x250` zeroed, and `0x006CC730(+0x150, 0)` and `0x00679F40` follow¹. Last come
`0x006CC730(player, 0)` and `0x006CC730(+0xA8, 1)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067AAB0`-`0x0067AB07` |
| ² | `0x0067AB0C`-`0x0067AB1F` |

</details>

`0x006CCA70` does nothing when the stream pointer `+0x10` is 0 or `0x0059BD80` answers 0 for it¹.
Otherwise the stream goes through the empty `0x0016D6A0` and the sized release `0x00809950` with `0x30`, and `+0x10` is
zeroed². `0x0059BD80` releases the object at the stream's `+0x10`, when there is one³, through `0x002150D0` and zeroes the field, releases a file cache view `+0x20` above 0 through
`0x001D6AA0(dword +0x28, view)` and sets it to -1, and always answers 1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006CCA79`-`0x006CCA89` |
| ² | `0x006CCA90`-`0x006CCAB3` |
| ³ | `0x0059BD8D` |
| ⁴ | `0x0059BD89`-`0x0059BDB8` |

</details>

### libwebm mkvparser

The container parser is identified by the RTTI of eight `mkvparser::` classes: `IMkvReader`¹, `Track`, `BlockEntry`, `SimpleBlock`, `BlockGroup`, `Track::EOSBlock`, `VideoTrack`
and `AudioTrack` (`0x01F784D8` to `0x01F785F0`). `IMkvReader`'s vtable `0x00D89AE0` has two pure virtual
slots², which the game's reader fills. The Matroska element IDs are immediates in the
parse code, among them `18538067` Segment³, `1654AE6B` Tracks, `1F43B675` Cluster (9
places) and `1C53BB6B` Cues (5 places).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F70C90` |
| ² | `0x00861EC6` |
| ³ | `0x00801391` |

</details>

Only the parser is linked: the image has no `mkvmuxer` text. The movie player (`0067xxxx`) and the
game's reader are the only game code that calls it.

Two of the parser's larger bodies:

- `0x00806F20`, called from `0x00803190`¹, parses the segment's headers. It creates the Info
 ² and Tracks³ objects, returning -2 when either is already present, and the
  Cues object⁴ when there is no Cues object.
- `0x00801550`, called from `0x00803230`⁵, loads the next cluster: it sets up the Cues object
  when it meets that element first and parses a Cluster⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008031B5` |
| ² | `1549A966` |
| ³ | `1654AE6B` |
| ⁴ | `1C53BB6B` |
| ⁵ | `0x0080324D` |
| ⁶ | `1F43B675` |

</details>

### libvpx: the VP8 decoder

`0x0016F070` is `lea rax, [0x01CDB290]; ret`, and `0x01CDB290` is libvpx's codec interface, named "WebM
Project VP8 Decoder v1.6.0"¹. Its single caller is the movie open². The
movie player uses four libvpx calls, each a thin wrapper that calls through the interface:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CEB698` |
| ² | `0x0067A55F` |

</details>

| Function | libvpx call | Calls interface slot | Called from |
|---|---|---|---|
| `0x0016DEC0` | `vpx_codec_dec_init_ver` (ABI 10 required) | `+0x10` init | `0x0067A57D` |
| `0x0016DFE0` | `vpx_codec_decode` | `+0x38` decode | `0x0067A091` |
| `0x0016E040` | `vpx_codec_get_frame` | `+0x40` get frame | `0x0067A0AF`, `0x0067A1C5` |
| `0x0016DDD0` | `vpx_codec_destroy` | `+0x18` destroy | `0x0067AAAB` |

The three wrappers check their arguments before they call the interface, and each stores its result at the
context's `+0x10` when the context is not null:

- `0x0016DEC0(context, interface, config, flags, version)` returns 3 for a version other than 10¹ or
  an interface whose `+0x08` is not 5², and 8 for a null context or interface³.
- It returns 4 when the flags ask for bit `0x10000`, `0x20000` or `0x40000` and the interface's `+0x0C` lacks
  bit `0x40000`, `0x80000` or `0x100000` in turn⁴, or when `+0x0C` lacks bit `0x1`
 ⁵.
- It then clears the context, stores the interface at `+0x08`, its name at `+0x00`, the flags at `+0x20` and the
  configuration at `+0x28`⁶, and calls slot `+0x10` with the context and 0⁷.
  A non-zero result copies the first qword of the block at `+0x30` (0 when that is null) to `+0x18` and runs
  `0x0016DDD0` on the context⁸; the init's result is returned.
- `0x0016DFE0(context, data, size, user, deadline)` returns 8 for a null context, or for a data pointer and size
  of which one is 0 and the other is not⁹; a null pointer with size 0 goes on. It
  returns 1 when the interface `+0x08` or the block `+0x30` is null¹⁰, and otherwise what slot
  `+0x38` returns, called with the block at `+0x30` and the other four arguments¹¹.
- `0x0016DDD0(context)` returns 8 for a null context¹², and 1 when the interface or the block at
  `+0x30` is null¹³. Otherwise it calls slot `+0x18` with that block¹⁴, sets `+0x00`,
  `+0x08`, `+0x30` and `+0x10` to 0 and returns 0¹⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016DECA` |
| ² | `0x0016DEF8` |
| ³ | `0x0016DFB7` |
| ⁴ | `0x0016DF08`-`0x0016DF4A` |
| ⁵ | `0x0016DF53` |
| ⁶ | `0x0016DF64`-`0x0016DF8F` |
| ⁷ | `0x0016DF93` |
| ⁸ | `0x0016DFA6`-`0x0016DFB0` |
| ⁹ | `0x0016DFE9`-`0x0016E00E` |
| ¹⁰ | `0x0016E030` |
| ¹¹ | `0x0016E02A` |
| ¹² | `0x0016DDDE` |
| ¹³ | `0x0016DE12` |
| ¹⁴ | `0x0016DDF9` |
| ¹⁵ | `0x0016DDFE`-`0x0016DE09` |

</details>

The decoder's SIMD kernels lie before it, from `0x00125740` (`emms; ret`). `0x0016F080` reads the
processor's features with `cpuid` and installs kernels by address (`0x0016F144` to `0x0016F167`:
`0x00126E10`, `0x001260E7`, `0x00127104`, `0x001263AD`).

### Creating the decoder instance

`0x0016F2A0` is libvpx's decoder create. Its one caller is the VP8 decode body `0x0016E4A0`, which calls
it while the dword at `+0x1A8` of its context is 0 and stores the instance at `+0x1B0`. In order:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It allocates `0x44A7` bytes, rounds the block up to 32-byte alignment, keeps the raw pointer just below it and clears `0x4480` bytes. |   |
| 2 | It arms the error handler: `setjmp` into `+0x1320`, with the armed flag `+0x1318` set to 1. |   |
| 3 | `0x00172C30(+0x12C0)` sets up the common decoder state (below). |   |
| 4 | It sets `+0x4440` to 1 and `+0x34DC` to 0, builds the dequantiser tables and the loop filter (`0x00173640`, `0x001735C0` on `+0x1ED0`), fills the four 16-byte entries at `+0x2AD0` with the bytes 0, 1, 2 and 3, entry k with the byte k, and disarms the handler. | `0x00174540`<br>`0x0016F3B0`-`0x0016F3C9` |
| 5 | The first instance runs the one-time table setup `0x0016F1F0`, guarded by `0x02EBA2EC`; a later instance spins on `Sleep(0)` until that word reads 2. |   |

When the `setjmp` returns non-zero it frees the state with `0x00172750(+0x12C0)` and the block, and
returns 0.

`0x00172C30` (176 bytes, called only at `0x0016F357`) fills the common state: `0x00179B70` stores the
processor count (`GetNativeSystemInfo`, at least 1) at `+0x2228` and the SIMD feature bits from
`cpuid` at `+0x2E70`; it copies default probabilities from `0x01CDBC88` (9 bytes, to `+0x1DC2`),
`0x01CDC058` (4, to `+0x1DCB`), `0x01CDC034` (3, to `+0x1DCF`) and `0x01CDC054` (3, to `+0x1DD2`); it
writes the qword `+0xBC0` = 1¹ and zeroes `+0xBC8`, `+0xC00`, `+0x2224`, `+0x770`,
`+0x1938`, `+0x1944` and `+0x194C`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00172CA1` |

</details>

### The decoder's memory while a movie plays

The decoder's memory exists only while a movie is open. The movie open creates it, and its close releases it, so the
memory a cutscene movie uses is gone once the movie ends. Offsets below are from the decoder instance unless a line
says otherwise.

- **The codec context, `0x330` bytes.** libvpx's init `0x0016E110` (interface slot `+0x10`) calls `0x0016E070` at
  `0x0016E1B7`. It allocates `0x347` bytes¹, aligns the block to 16 bytes and clears `0x330` bytes
 ². The context keeps the decoder instance at `+0x1B0`.
  - The allocation is the CRT `malloc`³, and its pointer is kept in the 8 bytes before the aligned block
   ⁴. The context goes to the codec object's `+0x30`, takes the object's flags `+0x20` at `+0x08` and
    `0x10` at `+0xE4`, and zeroes `+0x108` and `+0x110`⁵.
  - When the object's `+0x28` points to a configuration, its 12 bytes are copied to the context's `+0xD8` and `+0x28`
    is pointed at the copy⁶. `0x0016E070` answers 1 when the allocation fails and 0 otherwise.
    `0x0016E110` makes the context only when the object's `+0x30` is 0, and answers 2 when `0x0016E070` fails
   ⁷.
  - A new context gets `[+0x08] & 0x40000` at `+0x2B8` and 0 at `+0x2BC`⁸; in both cases
    `+0x1A8` is zeroed and the answer is 0⁹.
- **The macroblock decoder, `0x12A0` bytes, at `+0x0000`.** The create sets its block pointers through `0x0016FA40`
 ¹⁰, and the decode body refreshes it through `0x0016FB80` before each frame¹¹. It holds 25 block
  records of `0x38` bytes from its `+0x860`: 16 luma, 4 + 4 chroma and one second-order block.
  - `0x0016FB80` writes the dword `+0x20` of the 16 luma records, `((i >> 2) * [+0xE80] + (i & 3)) * 4` for record i
   ¹². In each group of four chroma records it writes 0, 4, `[+0xE94] * 4` and
    `[+0xE94] * 4 + 4` at their `+0x20`: at `+0xC00`, `+0xC38`, `+0xC70` and `+0xCA8`, and at `+0xCE0`, `+0xD18`,
    `+0xD50` and `+0xD88`¹³.
- **The common state at `+0x12C0`.** `0x00172C30` fills it (above). Its first `0x160` bytes are the error record the
  create's `setjmp` uses (`+0x1318`, `+0x1320`). In the same state are the loop-filter tables at `+0x1ED0` (`0xD10`
  bytes), the last frame's probabilities at `+0x2C29` and the current frame's at `+0x3082` (`0x459` bytes each), and
  the post-processing state at `+0x34F0` (`0xC40` bytes).
- **The frame buffers.** When a key frame brings a new size, the decode body calls `0x001728C0`¹⁴. It
  releases the old set through `0x00172750`¹⁵, then allocates four `0x90`-byte frame records from `+0x1A40`
  through `0x00179C80` (`0x00172963`, loop bound 4 at `0x0017297E`), and two more at `+0x1CA0`¹⁶ and `+0x1D30`
 ¹⁷.
- **The mode grid.** The same call allocates `0x4C`-byte records for a grid one record wider and one row taller than
  the frame's macroblocks¹⁸. It keeps the block at `+0x1EA8`¹⁹ and the first visible
  record, one row and one record in, at `+0x1EB0`²⁰.
  `0x00172750` frees it²¹ and nulls the pointer²².
- **The readers.** The frame decode `0x00175EF0` runs from `0x0016F840`²³, which the decode body calls at
  `0x0016EA2D`. It starts the mode reader at `+0x42C0`²⁴, and the eight partition readers of `0x30` bytes
  from `+0x4140` through `0x00175A00`²⁵. On a key frame it resets the current probabilities through
  `0x00175CA0`²⁶.
  - `0x00175CA0` goes by the frame type `+0x1E64`. For 0, a key frame, it copies the defaults: 38 bytes from `0x01CDCF30`
    to `+0x34B5`, 4 from `0x01CDC058` to `+0x308B`, 3 from `0x01CDC034` to `+0x308F`, 3 from `0x01CDC054` to `+0x3092` and
    `0x420` from `0x01CDC6E0` to `+0x3095`²⁷.
  - It also zeroes the byte `+0xF63`, the qword `+0xF67`, the dwords `+0xF75`, `+0xF7D`, `+0x2BF8` and `+0x2BFC` and
    the qword `+0x2C0C`, and stores 1 at `+0x2BF0` and `+0x2BF4`²⁸.
  - For any other type it stores the four sub-pixel pointers (Sub-pixel predictor pointers, below; the second set has
    `0x001487F4` at `+0xF98` and `0x001486BC` at `+0xFA0`), and stores 1 at `+0x444C` when that is 0 and `+0x4450` and
    `+0x4448` are both not 0²⁹.
  - For every frame it points `+0xF58` at `+0x2C20` and `+0xF00` at the mode record `[+0x1EB0]`, whose first byte it
    zeroes, copies `+0x1E64` to `+0xF0C` and `+0x1E7C` to `+0xF08`, zeroes `+0xFC0`, and stores -8 at `+0xDD8` when
    `+0x1E8C` is not 0 and -1 when it is³⁰.
- **Post-processing.** Get frame `0x0016EA80` runs the post-processor `0x00177A70`³¹, which seeds its noise
  through `0x00177850`³².
- **Decoder threads.** The decode body starts the threads through `0x00171480`³³, which allocates one
  `0x18`-byte start record per thread. Each thread has its own macroblock decoder in the array at `[+0x4410]` (count
  `+0x4390`). The decode body copies the current frame record into each one's `+0xE70`³⁴ and refreshes
  each one through `0x0016FB80`³⁵.
- **The close.** `vpx_codec_destroy` `0x0016DDD0`³⁶ calls interface slot `+0x18`, `0x0016E210`. When
  `+0x4380` is set it stops the threads through `0x00171790`³⁷. It frees the thread memory through
  `0x00172160`³⁸ and the frame buffers and mode grid through `0x00172750`³⁹. Then it frees the
  instance⁴⁰ and the context⁴¹ through the CRT free.
  - The instance is the context's `+0x1B0`; when the context's `+0x1A8` is not 0 or the instance is null, only the
    context is freed⁴². `0x00171790` gets the instance's `+0x1E74` as its second argument
   ⁴³.
  - Both frees pass the pointer kept in the 8 bytes before the block⁴⁴, the context's only when
    it is not null, and the close answers 0⁴⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016E07E` |
| ² | `0x0016E0A5` |
| ³ | `0x008C2B40` |
| ⁴ | `0x0016E0A1` |
| ⁵ | `0x0016E0AA`-`0x0016E0C4` |
| ⁶ | `0x0016E0CE`-`0x0016E0EC` |
| ⁷ | `0x0016E1A9`-`0x0016E1C0` |
| ⁸ | `0x0016E1D2`-`0x0016E1E4` |
| ⁹ | `0x0016E1EA`-`0x0016E1F1` |
| ¹⁰ | `0x0016F3E2` |
| ¹¹ | `0x0016E977` |
| ¹² | `0x0016FB90`-`0x0016FBB7` |
| ¹³ | `0x0016FBB9`-`0x0016FC03` |
| ¹⁴ | `0x0016E744` |
| ¹⁵ | `0x001728E5` |
| ¹⁶ | `0x0017299E` |
| ¹⁷ | `0x00172AE1` |
| ¹⁸ | `0x00172A3F`-`0x00172A47` |
| ¹⁹ | `0x00172A73` |
| ²⁰ | `0x00172A9E` |
| ²¹ | `0x00172897` |
| ²² | `0x001728A2` |
| ²³ | `0x0016F98E` |
| ²⁴ | `0x00175F32` |
| ²⁵ | `0x00176BCD` |
| ²⁶ | `0x0017625D` |
| ²⁷ | `0x00175CB0`-`0x00175D9D` |
| ²⁸ | `0x00175DA1`-`0x00175DD8` |
| ²⁹ | `0x00175DE4`-`0x00175E73` |
| ³⁰ | `0x00175E7D`-`0x00175EDA` |
| ³¹ | `0x0016EB25` |
| ³² | `0x00177D86` |
| ³³ | `0x0016E617` |
| ³⁴ | `0x0016E8BF` |
| ³⁵ | `0x0016E958` |
| ³⁶ | `0x0067AAAB` |
| ³⁷ | `0x0016E245` |
| ³⁸ | `0x0016E24D` |
| ³⁹ | `0x0016E259` |
| ⁴⁰ | `0x0016E262` |
| ⁴¹ | `0x0016E276` |
| ⁴² | `0x0016E216`-`0x0016E231` |
| ⁴³ | `0x0016E23C` |
| ⁴⁴ | `0x0016E25E`, `0x0016E272` |
| ⁴⁵ | `0x0016E26D`-`0x0016E27C` |

</details>

### Decoder bodies the decoder calls, and five kernels nothing refers to

Five bodies the decoder calls, two in the decoder's list and three in the kernels' list:

- `0x0016FE80` and `0x00174790` decode one macroblock, called from `0x00170370`¹ and
  `0x00175070`². Both read the macroblock's mode info through `+0xF00` and, for mode 4,
  predict each 4x4 subblock³ before adding its residual.
- `0x001294D0` is VP8's inverse Walsh-Hadamard transform of the second-order block, called from `0x0016FE80`
 ⁴ and `0x00174790`⁵ with the 16 coefficients at the pointer in the caller's `+0xDA8` and
  the output at its `+0x180`⁶.
- Its two butterfly passes only add and subtract; each result becomes `(x + 3) >> 3`⁷ and is written as a 16-bit word at output `+0x00`, `+0x20` and so on to `+0x1E0`, the
  first word of each of 16 blocks⁸. It loads no constant from memory; the constants
  20091 and 35468 (stored as -30068) at `0x03001350` and `0x03001340` belong to `0x00129640` (below).
- `0x00149DC0` and `0x0014A48A` are loop-filter kernels: they take absolute differences between
  neighbouring rows of 16 pixels and keep the larger. The row decoders `0x00170370`⁹ and `0x001738B0`¹⁰ call them.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001709E6` |
| ² | `0x00175572` |
| ³ | `0x001790A0` |
| ⁴ | `0x0017027C` |
| ⁵ | `0x00174B05` |
| ⁶ | `0x0017026E`, `0x00170275` |
| ⁷ | `0x00129535`, `0x00129567`-`0x00129574` |
| ⁸ | `0x0012958B`-`0x0012962B` |
| ⁹ | `0x00170FDA`, `0x00170F12` |
| ¹⁰ | `0x00173AD8`, `0x00173A2B` |

</details>

The constants 20091 and 35468 (stored as -30068) at `0x03001350` and `0x03001340` are loaded by `0x00129640`¹, the 4x4 inverse transform with add that the unreferenced-kernels table below lists.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00129692`, `0x00129685` |

</details>

Five more kernels lie among the others but no instruction and no stored pointer in any section refers
to them:

- `0x001274D0` copies a block 32 bytes wide, four rows per pass, as `0x00125770` does but with 64-bit strides.
- `0x00129870` computes three sums of absolute differences of a 16x16 block at offsets 0, 1 and
  2, the operation of an encoder's motion search.
- `0x0012A290` is an 8x8 Hadamard transform: three add and subtract butterfly stages over eight rows of eight 16-bit
  values, a transpose, and the same stages again.
- `0x0012B980` is an 8x8 inverse transform that adds its result to the destination block, and `0x00147B00` an 8x8 forward
  transform; both are built on 14-bit cosine constants: the pairs 15137 and 6270, 16069 and 3196, 13623 and 9102
  (tables from `0x030015A0` and from `0x03001A60`) and 23170¹, and `0x00147B00` also on 11585
 ². VP8 itself uses only the 4x4 transform.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x03001380`, `0x03001A20` |
| ² | `0x03001A40`, `0x03001A50` |

</details>

All five have rows in the kernels table linked below.

The other kernels from `0x00125770` to `0x00158C97` that are in neither list are not reached either:
no rel32 call, jump or conditional branch in `.text`, no rip-relative operand in any listed function and
no 8-byte pointer in any section has one of them as its target; the four installs at `0x0016F144` to
`0x0016F167` are the only references of their kind.

They are sums of absolute differences, quantizers, 8x8 and 32x32 inverse transforms, intra predictors,
VP8 loop filters, two- and eight-tap filters and sub-pixel variance kernels. Each is listed with its
arguments and what it computes in
[media-decoder-libraries-libvpx-unreferenced-kernels.tsv](media-decoder-libraries-libvpx-unreferenced-kernels.tsv).

`0x00158C09`, the last entry of the kernel list, takes a source, its stride, a destination, its stride and a weight w,
and blends 8 rows of 8 bytes into the destination: each byte becomes `(src * w + dst * (16 - w) + 8) >> 4`, the 16 and
the 8 being the words at `0x030021A0` and `0x030021B0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00158C1F`-`0x00158C8E` |

</details>

### The VP8 control map

The interface's `+0x20` points at the control map `0x01CDB320`, `{u64 id, handler}` pairs ending with
id `0xFFFFFFFF`¹. The ids are libvpx 1.6.0's VP8 decoder controls:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CDB3D0` |

</details>

| Id | Handler | Control |
|---|---|---|
| 1 | `0x0016EC20` | set reference frame |
| 2 | `0x0016ECE0` | copy reference frame |
| 3 | `0x0016EE40` | set post-processing |
| 4 to 7 | `0x0016EE70` | the four debug-display controls; the one shared body is `mov eax, 4; ret`, "incapable" |
| `0x100` | `0x0016EE80` | last reference updates |
| `0x101` | `0x0016EFF0` | frame corrupted |
| `0x102` | `0x0016EEC0` | last reference used |
| `0x103` | `0x0016F030` | set decryptor |

No instruction in the image refers to any of the handlers. `0x0016EC20`, `0x0016ECE0`, `0x0016EE40`,
`0x0016EE80`, `0x0016EFF0`, `0x0016EEC0` and `0x0016F030` appear only in the map. `0x0016EE70` is a body the
linker shares: besides its four map entries¹ it is
stored at `0x009010E8`, `0x01CB40B8`, `0x01CCFC10` and `0x01CCFC30`, in other classes' tables.
The movie player calls no control, so the map is linked data that nothing reads.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CDB358`, `0x01CDB368`, `0x01CDB378`, `0x01CDB388` |

</details>

Handlers 1 and 2 answer 8 when the argument's first qword, the frame record, is 0 or the context's `+0x1A8` is not 0¹. Otherwise both build a frame-buffer
description on the stack from the record's image: the width `+0x20` and height `+0x24`, then both again, the stride
`+0x58`, the chroma width and height as `(size + 1) >> 1`, then both again, the dword `+0x5C`, the three plane
pointers `+0x38`, `+0x40` and `+0x48`, and `(stride - width) >> 1`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016EC27`-`0x0016EC3D`, `0x0016ECEA`-`0x0016ED00`, `0x0016ECCE`, `0x0016EE30` |
| ² | `0x0016EC43`-`0x0016ECBD`, `0x0016ED06`-`0x0016ED8A` |

</details>

`0x0016EC20` passes the description and the record's first dword, the frame type, to `0x0016F450` on the instance `+0x1B0`
and returns its answer¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016EC89`-`0x0016ECC1` |

</details>

`0x0016ECE0` works on the instance's `+0x12C0`. The frame type picks a buffer index: type 1 the dword `+0x9D4`, type 2
`+0x9D8`, type 4 `+0x9DC`; any other type reports "Invalid reference frame" through `0x0016DE20(block, 1, text)`¹. The buffer is the `0x90`-byte record at `+0x780 + index * 0x90`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016ED8F`-`0x0016EDAE`, `0x0016EE02`-`0x0016EE11` |

</details>

When its width `+0x00`, height `+0x04`, chroma width `+0x14` and chroma height `+0x18` equal the description's,
`0x00173FA0(buffer, description)` runs; if not, it reports "Incorrect buffer dimensions"¹. It
returns the block's first dword².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016EDB4`-`0x0016EE00` |
| ² | `0x0016EE16` |

</details>

`0x0016DE20(block, code, format, ...)`, which makes these reports, stores the code in the block's first dword and 1 in
the dword `+0x04` when there is a text, else 0. The text goes to `+0x08`, cut to `0x4E` characters and closed with a
0, and the byte `+0x57` is set to 0 as well¹. When the dword `+0x58` is not 0, it does not
return but jumps with `longjmp` to the place saved at `+0x60`, with the code as the answer there².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016DE37`-`0x0016DE95` |
| ² | `0x0016DE99`-`0x0016DEAA` |

</details>

`0x0016F450` picks the same buffer index. A type other than 1, 2 and 4 reports "Invalid reference frame", and sizes that
differ from the description's report "Incorrect buffer dimensions"; after a report that returns, it answers the
block's first dword, now 1, and changes no buffer¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016F460`-`0x0016F4CA`, `0x0016F526`-`0x0016F54A` |

</details>

With no report `0x0016F450` takes the first of the four buffers whose count is 0¹, lowers the count of the
buffer the index named when that is above 0, stores the new index and counts it once². It then
copies the description's picture into that buffer with `0x00173FA0` and answers the block's first dword³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016F550` |
| ² | `0x0016F4CC`-`0x0016F4FA` |
| ³ | `0x0016F501`-`0x0016F51E` |

</details>

The counts are the block's four dwords from `+0x9C0`. `0x0016F550` stores 1 in the count it takes, and `0x0016F450` lowers
that again before it counts the new use¹. When no count is 0, `0x0016F550` answers 4
and stores its 1 past the four counts, at `+0x9D0`; `0x0016F450` does not test for that. It then stores 4 as the index
and hands `0x00173FA0` the block's `+0x9C0`, where the counts themselves stand, as the target's record².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016F574`-`0x0016F577`, `0x0016F4D7` |
| ² | `0x0016F550`-`0x0016F577`, `0x0016F4CF`-`0x0016F519` |

</details>

`0x00173FA0(source, target)` copies the three planes row by row, by the source's sizes: the first with its width `+0x00`
and height `+0x04`, the second and third with its chroma width `+0x14` and height `+0x18`. Each side steps by its own
strides `+0x10` and `+0x24`. It ends in `0x00173ED0`, which fills the target's borders¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00173FC9`-`0x00174091` |

</details>

`0x00173ED0(target)` runs `0x00173D40` on each plane, which repeats the picture's edge pixels outwards on all four sides.
It fills each row's left and right border with the row's first and last pixel, and then copies the whole first row,
borders included, into every row above and the whole last row into every row below, so a corner holds the picture's
corner pixel¹. The border is the dword `+0x64` wide for the first plane
and half that for the other two².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00173DC0`-`0x00173DE8`, `0x00173E60`-`0x00173EB5` |
| ² | `0x00173EDA`-`0x00173F18` |

</details>

On the right and at the bottom `0x00173ED0` adds what the plane's size exceeds the picture's by: `+0x00` and `+0x04`
against `+0x08` and `+0x0C` for the first plane, `+0x14` and `+0x18` against `+0x1C` and `+0x20` for the others¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00173EE1`-`0x00173F06`, `0x00173F24`-`0x00173F47`, `0x00173F58`-`0x00173F7B` |

</details>

One function between the decoder's is not libvpx's. `0x001744F0` keeps its register arguments as a variable
list and calls the C runtime's `__stdio_common_vfprintf` (import slot `0x008C2F10`, `0x00174527`) on the stream
pointer kept at `0x02EBA3D0`¹: a formatted print to a stream. Its five callers
are outside the decoder².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016D670`, `0x00174511`-`0x00174524` |
| ² | `0x006798CD`, `0x00826268`, `0x0082817A`, `0x0082827D`, `0x008282BC` |

</details>

### libvorbis: the movie's sound

`0x00679A50` starts the decoder for the audio track:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It initialises the stream info and comment. | `0x00880AF0`, `0x00880BF0` |
| 2 | It reads the track's codec private data and feeds the three Vorbis header packets in it to `0x008800C0`, the header reader, which compares the packet's "vorbis" signature (`0x01CEBB50`, at `0x00880134`). | `0x008020C0` |
| 3 | The packet record at `+0x2F8` starts 3 bytes into the data with the data's length, the dword `+0x304` set to 1 and `+0x308`, `+0x310` and `+0x318` set to 0. After the first header the packet moves on by the returned `n`, after the second by `n + 4`. Only the third result is tested: a non-zero one returns false at once. | `0x00679AC2`, `0x00679ACA`<br>`0x00679AD4`<br>`0x00679A98`-`0x00679AB7`<br>`0x00679ADF`-`0x00679B1C`<br>`0x00679B24`, `0x00679B28` |
| 4 | It starts the synthesis and block state and allocates an output buffer of 48,000 four-byte samples per channel. When either start returns non-zero it calls `0x006CC730(+0x150, 0)` and returns false. | `0x00881830`, `0x00882200`<br>`0x00679BCC` |

   `0x00881830` runs `0x00881C40` on the state; a non-zero answer clears the state through `0x008818E0` and returns 1, and
   otherwise `0x00881870` resets the state and the answer is 0¹. `0x00881870` stores -1 in `+0x28`,
   `+0x48`, `+0x50` and the qword `+0xC8` of the object at `+0x78`, and 0 in `+0x30`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00881839`-`0x0088185A` |

</details>

   With the long block size `+0x04` and the shift s `+0x1668` of the stream info's setup `+0x20`, it stores
   `size >> (s + 1)` in `+0x40` and that value `>> s` in `+0x24`. When the object, the stream info `+0x08` or its
   setup is null it stores nothing and answers -1, in every other case 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00881870`-`0x008818D9` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 5 | When both starts return 0 `0x00679A50` sets `+0x4F0` to `0x1000` and sets up the audio queue at `+0x150` with `0x006CC5A0`, giving it `0x800000`, `channels * 0x2000` for the channel count at `+0x324`, and the functions held at `0x01F2EAA8` and `0x01F2EAB0`. | `0x00679B84`<br>`0x00679B7B`-`0x00679B93` |

   The buffer is `channels * 48000 * 4` bytes from `0x00584740`¹, kept at `+0x4E8` and cleared
   with `memset`²; it returns true.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00679B98`-`0x00679BA5` |
| ² | `0x00861EC0`, `0x00679BB9` |

</details>

The states are all inside the player: the stream info at `+0x320`, the comment at `+0x348`, the synthesis state at
`+0x368` and the block state at `+0x3E8`¹. The codec private data is
read from the audio track kept at `+0x480`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00679A68`, `0x00679A74`, `0x00679B36`, `0x00679B46` |
| ² | `0x00679A80` |

</details>

`0x008800C0(info, comment, packet)` returns -133 for a null packet¹. It reads the type byte through
`0x0017CB40`² and six bytes through `0x00880C10`³; a signature other than "vorbis" returns
-132⁴. A header that fails the test of its type, and any other type, returns -133⁵:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0088020B` |
| ² | `0x0088010B` |
| ³ | `0x0088012B` |
| ⁴ | `0x008801FC` |
| ⁵ | `0x008801D0` |

</details>

- Type 1 needs the packet's `+0x0C` not 0 and the info's `+0x08` 0¹; that field is the
  third value `0x00880720` stores². A null codec setup at info `+0x20` returns `-129 + 7`³;
  otherwise the result is `r + 7` for the `r` of `0x00880720(info, reader, setup)` with the setup from info `+0x20`
 ⁴.
- `0x00880720` stores the two block sizes `1 << e` at the codec setup's `+0x00` and `+0x04`⁵.
- `0x00880720` returns `0x17` for a header it accepts⁶, so an accepted first header gives
  `0x17 + 7`, the 30 bytes the open steps over.
- `0x00880720` reads through `0x0017CB40`: 32 bits to the info's `+0x00`, and it returns -134 at once when they are not 0
 ⁷; then 8 bits to `+0x04`, 32 bits each to `+0x08`, `+0x0C`, `+0x10` and `+0x14`, and the two
  4-bit exponents⁸.
  - It accepts a header with `+0x08` and `+0x04` at 1 or more, a first block size of `0x40` or more and a second one
    from the first up to `0x2000`⁹; for any other it calls `0x00880840(info)` and returns -133
   ¹⁰.
- Type 3 needs the info's `+0x08` not 0 and the comment's `+0x18` null¹¹ and returns
  what `0x00880540(comment, reader)` returns¹².
- Type 5 needs the info's `+0x08` not 0 and the comment's `+0x18` not null; a null codec setup returns -129
 ¹³, and a setup whose `+0x18` is above 0 fails¹⁴. It returns what
  `0x00880230(info, reader)` returns¹⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008801C3`, `0x008801CA` |
| ² | `0x00880789` |
| ³ | `0x008801E5` |
| ⁴ | `0x008801D7`, `0x008801F2`, `0x008801F7` |
| ⁵ | `0x008807D2`, `0x008807E1` |
| ⁶ | `0x00880805` |
| ⁷ | `0x00880739`-`0x0088074C` |
| ⁸ | `0x00880762`-`0x008807E1` |
| ⁹ | `0x008807E5`-`0x00880803` |
| ¹⁰ | `0x0088080C`-`0x00880814` |
| ¹¹ | `0x008801A7`, `0x008801AD` |
| ¹² | `0x008801BC` |
| ¹³ | `0x00880177` |
| ¹⁴ | `0x00880192` |
| ¹⁵ | `0x008801A0` |

</details>

The audio thread `0x00679A40` runs `0x00679600`, which decodes packet by packet¹, takes the samples² and writes them as 16-bit sound, logging
"Clipping in frame %ld" when it clips. `0x00679F40`, called from `0x0067A9B0`, releases the decoder
state. Only these three movie-player functions call into libvorbis.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008822F0`, `0x00880DF0` |
| ² | `0x00880D70`, `0x00880D40` |

</details>

`0x00880D40(state, n)` adds n to the dword `+0x28` and answers 0; when n is not 0 and the sum would pass the dword
`+0x24` it answers -131 and adds nothing¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00880D40`-`0x00880D5C` |

</details>

This is the floating-point Vorbis decoder: `0x00882AC0` unpacks codebook floats with mantissa
`& 0x1FFFFF`, exponent `(v >> 21) & 0x3FF` and bias 788 through `ldexp`. A `v` with bit `0x80000000` set
negates the mantissa¹, the call is `ldexp(m, e - 788)`², and
the double result is returned as a `float`³. Its
`_book_maptype1_quantvals`⁴ has none of the guards libvorbis 1.3.6 added, so the copy
predates 1.3.6.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00882ADE`, `0x00882AE2` |
| ² | `0x00882AE9`, `0x00882AEF` |
| ³ | `0x00882AF5` |
| ⁴ | `0x00882850` |

</details>

Two floor functions: `0x0088DE20`, called by `0x0088DB70`, is `floor0_map_lazy_init`, which builds a window's
map of `blocksizes[W] / 2` linear bins to Bark bins through `atan`¹: `13.1 atan(0.00074 f) +
2.24 atan(1.85e-8 f^2) + 0.0001 f` (the constants at `0x01CEBC40`, `0x01CEBB64`, `0x01CEBC20`, `0x01CEBB58`,
`0x01CEBB60`), capped at the map length less 1 and ended with -1. `0x00894EE0`, called three times by
`0x0088E8C0`, is the encoder's `floor1_fit`: its fit values start at -200 and a post it drops carries bit
`0x8000`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00862064` |

</details>

`0x00887630` is `seed_curve` of libvorbis's psychoacoustic model, kept as a body of its own that no call, jump or
stored pointer in the image reaches. With `seed`, `curves`, `amp`, `oc`, `n`, `linesper` and `dBoffset` as the
library names them:

- the curve is `curves[c]`, `c = (int)((amp + dBoffset - 30.0) * 0.1)` held to 0 to 7¹;
- the first seed index is `oc + (curve[0] - 16.0) * linesper - (linesper >> 1)`²;
- for each `i` from `(int)curve[0]` up to `(int)curve[1]` it raises `seed[index]` to `amp + curve[i + 2]` when the
  index is above 0 and the sum is larger, then adds `linesper` to the index and stops once the index reaches `n`
  (`0x00887700`-`0x008877E4`, four entries at a time and then one by one).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00887649`-`0x00887699` |
| ² | `0x008876A1`-`0x008876D3` |

</details>

`0x00893E80` is `floor1_unpack` of libvorbis's `floor1.c`, slot 1 of the floor 1 function table `0x01CEB098`. It
allocates the `0x460`-byte floor description with `calloc`¹, uses the answer without testing it², and reads it from the packet with
`oggpack_read`³:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00893EBE` |
| ² | `0x00893EC3`-`0x00893ED1` |
| ³ | `0x0017CB40` |

</details>

- 5 bits, the partition count at `+0x00`; then 4 bits for each partition, its class at `+0x04 + 4i`
 ¹;
- for each class up to the highest one a partition names: 3 bits plus 1, the dimension at `+0x80`; 2 bits, the
  subclass bits at `+0xC0`; when those are not 0, 8 bits, the class book at `+0x100`; then one value for each
  subclass, 8 bits less 1: the subclass books, in the class's `0x20`-byte row from `+0x140`. The subclasses
  number 1 shifted left by the subclass bits²;
- 2 bits plus 1, the multiplier at `+0x340`; 4 bits, the range bits³;
- for each partition, as many values of range bits each as its class's dimension: the posts from `+0x34C`
 ⁴. `+0x344` is 0 and `+0x348` is 1 shifted left by the range bits⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00893EDB`-`0x00893F26` |
| ² | `0x00893F60`-`0x0089401C` |
| ³ | `0x00894027`-`0x00894047` |
| ⁴ | `0x0089406C`-`0x0089411C` |
| ⁵ | `0x00894133`-`0x00894140` |

</details>

It refuses a negative class, subclass bits, range bits or post¹.
It refuses a negative class book², a stored subclass book below -1³, and either book
when it is not below the book count, the dword `+0x18` of the setup block at `+0x20` of its first argument⁴. It refuses more than 63 posts⁵ and a post that is not below the value stored at `+0x348`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00893F11`, `0x00893F83`, `0x00894050`, `0x008940CE` |
| ² | `0x00893F9E` |
| ³ | `0x00893FD1` |
| ⁴ | `0x00893FA6`-`0x00893FAA`, `0x00893FDA`-`0x00893FDE` |
| ⁵ | `0x00894093` |
| ⁶ | `0x008940D4` |

</details>

It also refuses two equal posts: it sorts pointers to the posts and to the two fixed values with `qsort`
(`0x00894248`, comparator `0x008942D0`) and compares neighbours¹. On a refusal it zero-fills
the block, frees it and returns 0; otherwise it returns the block².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00894260`-`0x0089426E` |
| ² | `0x00894278`-`0x00894296` |

</details>

### CRI HCA decoder: the sound banks

The HCA decoder occupies the start of `.text`, from `0x00121000`. Its banner "HCA Decoder (Float)
Ver.2.05.00 Build:Jul 31 2015 16:45:20"¹ sits directly before its copyright text
"Copyright (c) 2009-2010 CRI Middleware Co., Ltd."².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CBA5D0` |
| ² | `0x01CBA610` |

</details>

`0x00121DB0` is the decoder's start-up. It counts calls in `0x02EAE0C8`, and on the first it checks
that every character of the copyright text is printable and that its checksum (`0x001248B0`, over
`0x32` bytes) is `0x64F5`; if either fails it loops forever. Only the sound driver (`0x007A0000` to
`0x007F1FFF`) calls the decoder, apart from `0x001243B0`, a three-byte `ret 0` body inside it that the
linker shares with the game's code. The entry points it uses, and the bank materials they decode, are on
[Sound engine](../Sound-And-Music/sound-engine.md).

`0x00124C20` reads an HCA header, whose numbers are big-endian, and `0x00121F40` copies them into the decoder. `0x001220D0`
returns the frame count and the samples to drop at the start and the end (decoder `+0x0C`, `+0x10`, `+0x14`), and
`0x00122130` the loop's first frame, the samples to skip in it, its last frame and the samples to drop there (`+0x18` to
`+0x24`). `0x001221B0` sets the samples to skip and the samples left (`+0xF8`, `+0x100`).

`0x00124C20(data, size, header)` answers 0 when the header is good. It answers 1 when fewer than 8 bytes are given or
the header is longer than the data¹, and 3 for a version outside `0x102`
to `0x200`². It answers 2 when the `HCA` mark is missing, the header's checksum is not 0, the
`fmt` chunk is missing, neither a `comp` nor a `dec` chunk follows, or `0x00124920` finds a value out of range³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00124C4D`-`0x00124C69`, `0x00124CE9`-`0x00124D15` |
| ² | `0x00124CB5`-`0x00124CD2` |
| ³ | `0x00124C96`-`0x00124C9E`, `0x00124D16`-`0x00124D5C`, `0x00124E3F`-`0x00124E45`, `0x00125082`-`0x001250AB` |

</details>

The chunks `ath`, `loop`, `ciph`, `rva` and `comm` may each be missing¹. `0x00124920` accepts the
`ciph` types 0, 1 and `0x38`², but `0x00121F40` does not copy the type into the decoder.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00124EE7`-`0x0012507E` |
| ² | `0x00124997`-`0x001249A8` |

</details>

`0x00124C20` first zeroes the `0x60`-byte header and stores `0x400` at `+0x48`, the samples to drop in the loop's last
frame. These values stay when the chunks are missing; only `rva`'s value `+0x50` becomes 1.0 then¹. The contents of `ath` are skipped, and a track count `+0x34` below 1 becomes 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00124C35`-`0x00124C46`, `0x0012503F` |
| ² | `0x00124EE7`-`0x00124EEF`, `0x00124EAA`-`0x00124EB8` |

</details>

`0x00124920(header)` answers 0 when every value is in range: 1 to 16 channels at `+0x18`, no more tracks at `+0x34` than
channels, a sample rate `+0x04` of 1 to `0x7FFFFF`, a frame size `+0x14` of 8 to `0xFFFF`, and 0 <= `[+0x20]` <=
`[+0x1C]` <= 31¹. The frame count `+0x08` may not be below 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00124920`-`0x0012496B` |

</details>

The loop's start `+0x3C` and end `+0x44` may not be below 0 either, the start may not lie after the end, and the end
must be below a frame count that is not 0¹. The dword `+0x4C`, the `ciph` type, must be 0, 1 or
`0x38`². For a value out of range the answer is a number from 2 to 9.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0012496D`-`0x00124995` |
| ² | `0x00124997`-`0x001249A6` |

</details>

`0x001220D0` and `0x00122130` first store 0 in every result the caller asks for. They answer 1 without a decoder, 6 while
the decoder's dword `+0x28`, the size of the header it has taken¹, is not above 0, and otherwise 0 with
the values².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00123C06` |
| ² | `0x001220D0`-`0x00122127`, `0x00122130`-`0x001221A2` |

</details>

`0x00121F40(decoder, header)` answers 11 and changes nothing when the header has more channels than the decoder's dword
`+0x00` or a frame size above its qword `+0xF0`, or when the header's dwords `+0x20` and `+0x1C` are not 1 and 15¹. Otherwise it answers 0. It also works out the number of high-frequency groups at
`+0x40`, and gives each channel its kind and its number of coded bands².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00121F5F`-`0x00121F8C`, `0x0012209E` |
| ² | `0x0012200B`-`0x00122090` |

</details>

`0x00121F40` copies the header's channels `+0x18`, sample rate `+0x04` and frame size `+0x14` to the decoder's `+0x04`,
`+0x08` and `+0x2C`, and stores the frame's size in bits, `8 * [+0x14]`, at `+0x30`. The three dwords from the
header's `+0x08` go to `+0x0C`, the four loop values from `+0x3C` to `+0x18`, the three from `+0x24` to `+0x34`, the
three from `+0x30` to `+0x44`, and the `rva` value `+0x50` to `+0x50`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00121F92`-`0x00122008` |

</details>

The group count is `([+0x24] - [+0x28] - [+0x2C]) / [+0x30]` of the header, one more when a remainder above 0 is left,
and 0 when `[+0x30]` is not above 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0012200E`-`0x00122030` |

</details>

`0x001249D0` picks the kinds: 1 and 2 for the first and second channel of a stereo pair, 0 for a channel on its own. The
channels of a track get 1, 2 for two channels; 1, 2, 0 for three; 1, 2, 1, 2 for four, or 1, 2, 0, 0 when the header's
`+0x38` is not 0; 1, 2, 0, 1, 2 for five, or 1, 2, 0, 0, 0 when `+0x38` is above 2; and 1, 2, 0, 0, 1, 2 for six, to
which seven adds 0 and eight adds 1, 2¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00124A4B`-`0x00124B69` |

</details>

All are 0 when the header's `+0x2C` is not above 0 or each track has one channel, and the channels of a track with
more than 8 are 0 too¹. `0x00121F40` stores the
kind at the channel's `+0x510`. The coded bands at `+0x514` are the header's `[+0x28]` for kind 2 and
`[+0x28] + [+0x2C]` for the others².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001249ED`-`0x001249F9`, `0x00124A31`-`0x00124A35`, `0x00124B6F`-`0x00124B8D` |
| ² | `0x00122033`-`0x00122090` |

</details>

`0x00121DB0` raises its call count on every call¹, and the checks run only when the new count is 1². The text at `0x01CBA610` is 50 bytes: a newline, the 48 characters and a newline. The loop tests
characters 1 to 48 with the signed compares `c >= 0x20` and `c < 0x7F` (`0x00121DD7`, `0x00121DDF`, bound `0x31` at
`0x00121DE6`), so the two newlines are not tested; a failing character jumps to the `jmp` to itself at `0x00121E10`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00121DBC` |
| ² | `0x00121DC2` |

</details>

The checksum call is `0x001248B0(0, text, 0x32)`¹, a table-driven 16-bit CRC over all 50 bytes: each
step is `crc = (crc << 8) ^ table[(crc >> 8) ^ byte]` with the table at `0x01CBAC80`²,
starting from the first argument. A result other than `0x64F5` stops at the `jmp` to itself at `0x00121E01`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00121DF2` |
| ² | `0x001248B5`-`0x001248DD` |

</details>

When both checks pass it calls `0x00124350`¹. Its only caller `0x00121000`² has already run
`0x00124350`³, so this call only raises that count `0x02EAE0CC` to 2. Every return gives 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00121E03` |
| ² | `0x0012101C` |
| ³ | `0x00121017` |
| ⁴ | `0x00121E08` |

</details>

### Tremor, vorbisfile and libogg: Ogg Vorbis bank material

For an Ogg Vorbis material the sound driver uses Tremor, the integer Vorbis decoder, through its
`vorbisfile` layer:

| Function | vorbisfile call | Body |
|---|---|---|
| `0x007F5970` | `ov_open_callbacks` | `_ov_open1` (`0x007F5580`), then `_ov_open2` (`0x007F5770`) when that succeeds |
| `0x007F59C0` | `ov_pcm_seek` | `ov_pcm_seek_page` (`0x007F5CC0`), then `0x007F5370`, which starts the decoder for the current link when the state `+0x80` is 3, and whose errors it returns: `0x007F5370` answers -129 for a lower state, -137 when the set-up `0x007F8E70` of the synthesis state `+0x218` fails, and 0 for a higher state or once it has set up the block `+0x278`, zeroed `+0x90` and `+0x98` and set the state to 4 (`0x007F5376`-`0x007F5413`); `ov_pcm_seek` then skips packets, then samples (`0x007F8F60`), until the position `+0x78` reaches the target, and returns 0 (`0x007F5C94`) |
| `0x007F6280` | `ov_pcm_tell` | -131 when the state `+0x80` is below 2, else `+0x78` |
| `0x007F6730` | `ov_raw_tell` | -131 when the state is below 2, else `+0x10` |
| `0x007F6750` | `ov_read` | 16-bit output: each integer sample shifted right by 9 and clipped; -131 when the state `+0x80` is below 2 (`0x007F6779`); at state 4 it takes the decoded samples (`0x007F8EE0`, `0x007F67A5`); at another state, or with 0 samples, it fetches the next packet (`0x007F4710`, `0x007F67BE`) and returns 0 at the stream's end, -2 (`0x007F67C3`, `0x007F691B`), and any other result of 0 or below as it is (`0x007F67D0`); a negative sample count is returned as it is (`0x007F67E2`); the count is cut to `bytes / (2 * channels)` (`0x007F6825`-`0x007F682C`), with the channels from the info at `+0x68`, indexed by the link `+0x88` when `+0x08` is set and the state is 3 or more (`0x007F67E8`-`0x007F681A`); channel `i` goes to the bytes from `2 * i` at a stride of `2 * channels`, clipped to -32768 to 32767 (`0x007F6870`-`0x007F68AA`); it then consumes the samples (`0x007F8F60`, `0x007F68E3`), adds them to `+0x78` (`0x007F68E8`), stores the link `+0x88` through the fourth argument when it is not null (`0x007F68FC`) and returns `samples * channels * 2` bytes (`0x007F6900`, `0x007F6908`) |
| `0x007F5850` | `ov_clear` | |

`0x007F5CC0(file, position)`, `ov_pcm_seek_page`, answers -131 when the state `+0x80` is below 2 or the position is
below 0 or above the total, and -138 when the dword `+0x08` is 0, for a file that cannot seek¹.
It takes the last link that starts at or before the position and narrows the link's byte range, each time estimating
the place from the sample positions at its two ends², until it has the last page whose sample position is
below the wanted one, or the link's start when no page is³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F5D24`-`0x007F5D5D` |
| ² | `0x007F6930` |
| ³ | `0x007F5D6F`-`0x007F6034` |

</details>

Each search starts reading `0x400` bytes before the estimated place, or at the range's start when that starting place
would be less than `0x400` bytes into the range¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F5E10`-`0x007F5E49` |

</details>

`0x007F5CC0` then goes to that page, makes its link the current one and takes `+0x78` from the first packet that carries
a sample position: that position less the link's first one, or 0 when this is below 0, plus the lengths of the links
before it. It zeroes `+0x90` and `+0x98` and answers 0¹. When the page
has no such packet, it goes back page by page to one of the link that carries a position or starts with a new packet,
and answers what the raw seek `0x007F6330` answers for that page's place².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F603C`-`0x007F60F9`, `0x007F61F8`-`0x007F624A` |
| ² | `0x007F612E`-`0x007F61A4`, `0x007F6264`-`0x007F626A` |

</details>

`0x007F6930(x, from, to)` answers `to` for an x at or above `from`, 0 for any other x of 0 or below, and else
`x * to / from` rounded down, worked out bit by bit¹. The ratio x / from is first cut off at 63
binary places, so a result can come out 1 lower: 1, 3, 3 gives 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F6936`-`0x007F69B7` |
| ² | `0x007F6950`-`0x007F6978` |

</details>

`0x007F6330(file, offset)`, `ov_raw_seek`, answers -131 when the state is below 2 or the offset is below 0 or above the
qword `+0x18`, the file's size, and -138 for a file that cannot seek¹. When the seek `0x007F57E0`
fails it leaves `+0x78` at -1, ends the decoding, which sets the state to 2, and answers -137².
Otherwise it reads pages on from the offset.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F6358`-`0x007F6380` |
| ² | `0x007F63DD`-`0x007F640B` |

</details>

In state 3 or above, an offset outside the byte range of the current link first ends the decoding through `0x007F46D0`,
which frees the synthesis state `+0x218` and the block `+0x278` and sets the state to 2¹. While
`0x007F6330` reads, the first page of another stream ends the decoding in the same way².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F638A`-`0x007F63B4` |
| ² | `0x007F6544`-`0x007F657F` |

</details>

In state 2 the first page of a link of the file makes that link the current one and sets the state to 3¹. The reading stops when a packet carries a sample position, or when the packets of a page have
run out and none did².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F6588`-`0x007F65EA` |
| ² | `0x007F6480`-`0x007F6521` |

</details>

`0x007F6330` then sets `+0x78` to that position less the link's first one, or 0 when this is below 0, less the samples
of the packets read up to the one with the position, that one included, plus the lengths of the links before it, or to
0 when the sum is below 0¹. When the pages run out, `+0x78` takes the file's total from
`0x007F62A0(file, -1)`, and it stays -1 when packets came but none with a position². In all three
cases it zeroes `+0x90` and `+0x98` and answers 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F662D`-`0x007F66A5` |
| ² | `0x007F66A7`-`0x007F66B8` |
| ³ | `0x007F66D2`-`0x007F66FD` |

</details>

Each of those packets counts `(a + b) / 4` samples, a being its block size and b that of the packet before; the first
one counts none¹. A packet that `0x007F91B0` gives no block size for is dropped and counts none,
and the packet after it counts none either². The packets on a stream's
last page are dropped and count none either, unless the link was taken up at or before its first data page, the link's
qword in the array `+0x50`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F64F0`-`0x007F64FB` |
| ² | `0x007F64BB`-`0x007F64D8`, `0x007F64F0`-`0x007F6510` |
| ³ | `0x007F64DA`-`0x007F64EE`, `0x007F65E4`-`0x007F6625` |

</details>

`0x007F62A0(file, link)`, `ov_pcm_total`, answers the number of samples of one link, the second qword of the link's pair
in the array `+0x60`. For a link below 0 it adds up all links. It answers -131 when the state `+0x80` is below 2, for
a file that cannot seek and for a link at or above the count `+0x40`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F62A6`-`0x007F631F` |

</details>

An error in `0x007F5CC0` after its checks of the file and the position, such as -136 for a packet that cannot be read¹, or a `+0x78` above the wanted position (-129), sets `+0x78` to -1, frees the synthesis state
`+0x218` and the block `+0x278` and sets the state to 2, and `0x007F5CC0` answers the error².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F60F3`, `0x007F6258` |
| ² | `0x007F624C`, `0x007F61A6`-`0x007F61C8` |

</details>

`0x007F8EE0(state, out)`, the decoded samples, answers 0 when the read position `+0x28` is negative or not below the
sample count `+0x24`¹. Otherwise, with `out` not 0, it fills the array `+0x18` with
one pointer for each channel, the channel's buffer from the array `+0x10` moved on by `4 * position` bytes, and stores
that array at `out`; the channel count is dword `+0x04` of the object `+0x08`². It answers the
samples left, `[+0x24] - [+0x28]`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F8EE5`-`0x007F8EF7`, `0x007F8F4A` |
| ² | `0x007F8EF9`-`0x007F8F3B` |
| ³ | `0x007F8F3E`-`0x007F8F41` |

</details>

`0x007F41A0` is `_bisect_forward_serialno` of Tremor's `vorbisfile.c`, the recursive search for the place where
each logical stream of a chained file starts. Its arguments are the file, `begin`, `searched`, `end`, the end
granule position, the end serial number, the current link's serial list with its count, and the link index m.
`0x007F5420` calls it¹ and it calls itself for the next link².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F551F` |
| ² | `0x007F45D7` |

</details>

When the end serial number is in the list, the link is the last one¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F41F4`-`0x007F420F` |

</details>

- unless the end serial number already is the stream serial `+0x200`¹, it steps back with
  `0x007F5020` until that reports the stream serial, storing each answer in the offset `+0x10`
 ²;
- before each such call it stores the stream serial in its end serial number argument³, and
  `0x007F5020` is given the addresses of that argument and of the end granule position: it writes the granule
  position of each page that carries the stored stream serial and keeps that page⁴;
- a page whose serial number is not in the list drops the kept page⁵, and when it
  ends after reading a page with no page kept⁶ it writes the serial number and granule
  position of the last page it read⁷; its two error answers⁸
  write nothing;
- it sets the link count `+0x40` to m + 1, frees the arrays `+0x48`, `+0x58` and `+0x50`, and allocates the
  offsets `+0x48` with one entry more than the links, 8 bytes each, the serial numbers `+0x58`, 4 bytes a link,
  the data offsets `+0x50`, 8 bytes a link, and the PCM lengths `+0x60`, 16 bytes a link; the info array `+0x68`
  is resized to `0x28` bytes a link and the comment array `+0x70` to `0x20`⁹;
- the old `+0x60` array is not freed before its pointer is replaced¹⁰;
- it stores `end` in entry m + 1 of the offsets, `begin` in entry m and the end granule position, as the step
  back left it, in entry 2m + 1 of the PCM lengths, and returns 0¹¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F423E` |
| ² | `0x007F4250`-`0x007F427D` |
| ³ | `0x007F4254` |
| ⁴ | `0x007F5120`-`0x007F5130` |
| ⁵ | `0x007F5133`-`0x007F5151` |
| ⁶ | `0x007F5171`-`0x007F518A` |
| ⁷ | `0x007F519C`-`0x007F519F` |
| ⁸ | `0x007F50B6`, `0x007F5181` |
| ⁹ | `0x007F4283`-`0x007F433A` |
| ¹⁰ | `0x007F433A` |
| ¹¹ | `0x007F433E`-`0x007F4367` |

</details>

Otherwise it bisects while `searched` is below the end of the range¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F421A`, `0x007F44E0` |

</details>

- the probe is `searched` itself when fewer than `0x400` bytes remain, else the midpoint
 ¹;
- when the offset `+0x10` is not the probe it seeks: with no data source it returns -129; with no seek callback
  `+0x2F8`, or a callback answer of -1, it returns -128; else it stores the offset and resets the sync state
  `+0x20` with `0x007BA950`²;
- it takes the next page with `0x007BA7E0` on the sync state; a negative answer skips that many bytes
 ³;
- with no whole page yet it reads `0x400` bytes through the read callback `+0x2F0` into the buffer `0x007BA6A0`
  gives and reports them with `0x007BA970`; a missing callback, a negative read, or a read of 0 with `errno` set
  returns -128⁴. It clears `errno` first⁵; a null data source, or a read of
  0 with `errno` still clear, is the end of the data⁶;
- a page that is found moves the offset `+0x10` on by the page's length, and a page that began at offset
  -128 returns -128⁷;
- a page whose serial number⁸ is in the list moves `searched` up to the offset after that page
 ⁹;
- any other page, and the end of the data, moves the range end down to the probe; a page that was found also
  sets `next` to its own offset when that is not negative¹⁰. A page that began at a
  negative offset other than -128 skips the serial test and is handled as any other page¹¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F4224`-`0x007F4381` |
| ² | `0x007F4389`-`0x007F43D3` |
| ³ | `0x007F43E0`-`0x007F43F7` |
| ⁴ | `0x007F43FB`-`0x007F446E` |
| ⁵ | `0x007F4401` |
| ⁶ | `0x007F4411`, `0x007F4470` |
| ⁷ | `0x007F4477`-`0x007F4488` |
| ⁸ | `0x007BA0D0` |
| ⁹ | `0x007F4493`-`0x007F44B4`, `0x007F469E`-`0x007F46AB` |
| ¹⁰ | `0x007F44C2`-`0x007F44E3` |
| ¹¹ | `0x007F448A` |

</details>

After the loop it sets the offset to `next` and steps back with `0x007F5020` for the previous link's last granule
position¹. The step back runs at least once: the test ahead of it compares a value
with itself plus 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F44F5`-`0x007F452D` |
| ² | `0x007F44F5`-`0x007F44FE` |

</details>

Here and in the last-link path the answer of `0x007F5020` goes into the offset `+0x10` untested¹, also when it is one of its error answers -128 and -129².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F4526`, `0x007F4276` |
| ² | `0x007F50A5`, `0x007F50AC` |

</details>

It seeks to `next` with `0x007F57E0` when the offset moved, and reads the next
link's headers with `0x007F4A80` into a local info block, a local comment block and a new serial list¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F452F`-`0x007F4576` |

</details>

It takes the stream serial `+0x200`, the data offset `+0x10` and the first PCM offset from `0x007F51C0`, and calls
itself with `next`, the offset, the same end values, the new list and m + 1¹. A non-zero
answer of `0x007F57E0`, of `0x007F4A80` or of the call to itself is returned as it is²; a serial list
that `0x007F4A80` has filled by then is not freed. The answer of `0x007F51C0` is not tested³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F457C`-`0x007F45D7` |
| ² | `0x007F46B4` |
| ³ | `0x007F45B0` |

</details>

On the way back it frees the new serial list and fills entry m + 1 of the offsets, serial numbers, data offsets,
the `0x28`-byte info block and the `0x20`-byte comment block¹. Entry 2m + 1 of the PCM
lengths takes the previous link's last granule position and entry 2m + 2 the first PCM offset, which is also
taken off entry 2m + 3².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007F45E7`-`0x007F465A` |
| ² | `0x007F465F`-`0x007F468C` |

</details>

Their callers are the driver's voice code: `Voice::Initialize`¹, the feed `0x007EAA60` and
`0x007EA050`. Tremor's own header reader, `vorbis_synthesis_headerin`², compares the same "vorbis"
signature³ after the packet's type byte and dispatches on that type:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007EBAD0` |
| ² | `0x007F7FF0` |
| ³ | `0x007F807E` |

</details>

| Type | Accepted when | Unpacker |
|---:|---|---|
| 1 | the packet starts the stream (`+0xC` of the packet) and the info has no channels yet (`+8` is 0) | `0x007F7B70`, the info |
| 3 | the info has channels | `0x007F79C0`, the comment |
| 5 | the info has channels and the comment has a vendor string (`+0x18`) | `0x007F7680`, the codebooks |

A null packet and any other case return -133 (`OV_EBADHEADER`); a wrong signature returns -132 (`OV_ENOTVORBIS`).

Tremor's inverse MDCT works in fixed point, keeping the high 32 bits of each 64-bit product. Its entry `0x007FF1C0`,
called from `0x007FDC60`, rotates the input with the sine and cosine table `0x01CC4810` and calls `0x007FE530` and
`0x007FE0F0`. `0x007FE0F0` reorders the result by bit reversal, building each index from the nibble table `0x01F41F68`, and
rotates again with `0x01CC4810` or, when its step argument is below 4, `0x01CC5820`. All three are in the Tremor member
list.

libogg is linked in two parts:

- `framing.c` at `0x007B9D70`: its page seeker `0x007BA7E0` compares the "OggS" capture pattern
  (`0x01CB5780`, at `0x007BA835`) and its checksum code reads the CRC table `0x01CB5380`. Only
  `vorbisfile` calls it.
  - `0x007B9D70(state, n)` is the buffer grow: when the storage `+0x08` is not above the fill `+0x0C` with n added, it
    resizes the buffer `+0x00` through the pointer at `0x01F41D08` to `storage + n + 0x400` and raises the storage by
    `n + 0x400`¹. When the resize gives 0 it calls `0x007BA100(state)` and answers -1
   ²; in every other case it answers 0.
- `bitwise.c` at `0x0017C890`, the bit reader and writer: `0x0017C890`, `0x0017C9F0` and `0x0017CB40` index the mask
  table `0x01CEB590` (`0, 1, 3, 7, ...`). libvorbis and Tremor call it.
  - `0x0017CB40(buffer, n)` reads n bits, 32 at most, from the byte pointer `+0x10` at the bit position `+0x04`, low
    bits first, across up to five bytes, and keeps `value & mask[n]` from that table³.
  - With end the old position with n added, it stores `end & 7` as the new bit position and moves the pointer and the
    byte count `+0x00` on by `end >> 3`⁴. When the count is at least the size `+0x18` less 4, a
    read that would end past the size fails, and an end of 0 answers 0⁵.
  - A failed read, and an n above 32, set the count to the size, the pointer to null and the bit position to 1, and
    answer -1⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B9D7F`-`0x007B9DC9` |
| ² | `0x007B9DAA`-`0x007B9DB2` |
| ³ | `0x0017CB95`-`0x0017CC2E` |
| ⁴ | `0x0017CC0B`-`0x0017CC37` |
| ⁵ | `0x0017CB68`-`0x0017CB8C` |
| ⁶ | `0x0017CC41`-`0x0017CC58` |

</details>

`0x007BA7E0(sync, page)` returns 0 when the sync state's `+0x08` has bit `0x80000000` set¹, and when
fewer than 27 bytes, or fewer than the header and body the header announces, are buffered². It keeps the header length `27 + segments` in `+0x18` and the lacing values' total in
`+0x1C`³. It checks the CRC through `0x007B9F80` with the page's CRC field zeroed⁴; `0x007B9F80` reads the table at `0x007B9F9D`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BA7FF` |
| ² | `0x007BA82E`, `0x007BA84C`, `0x007BA883` |
| ³ | `0x007BA845`-`0x007BA877` |
| ⁴ | `0x007BA891`, `0x007BA8B6` |

</details>

`0x007B9F80(page)` does nothing for a page of 0¹. It zeroes the header bytes `+0x16` to `+0x19` itself², then runs the sum over the header (pointer `+0x00`, length `+0x08`) and the body (pointer
`+0x10`, length `+0x18`): for each byte, `table[(sum >> 24) ^ byte] ^ (sum << 8)`³. It stores
the sum in the same four header bytes, low byte first⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007B9F87` |
| ² | `0x007B9FA4`-`0x007B9FB6` |
| ³ | `0x007B9FB9`-`0x007BA020` |
| ⁴ | `0x007BA022`-`0x007BA048` |

</details>

A call that finds `+0x18` non-zero, the state a return of 0 at `0x007BA883` leaves, makes no 27-byte test,
pattern compare or lacing count and goes straight to the test of header plus body¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BA828`-`0x007BA82C`, `0x007BA87B` |

</details>

A wrong CRC first puts the CRC field back¹. Then a wrong CRC or capture pattern clears `+0x18` and
`+0x1C` and looks for the next "O" with `memchr`². It moves `+0x10` there, or to the
end of the data, and returns the negative count of bytes skipped³. A good page fills
`page` when it is not null (header, header length, body, body length; `0x007BA902`-`0x007BA91A`), moves `+0x10` on
by the page length, clears `+0x14`, `+0x18` and `+0x1C`, and returns the page length⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007BA8C0` |
| ² | `0x007BA8C3`-`0x007BA8D6` |
| ³ | `0x007BA8E8`-`0x007BA8F2` |
| ⁴ | `0x007BA91E`-`0x007BA92B` |

</details>

`0x0017C890(buffer, value, bits)` is the writer `oggpack_write`. Its error path frees the buffer `+0x08` with
`free` when it is not null and zeroes the 32-byte state¹; a `bits` above 32, compared
unsigned, takes it². When `endbyte >= storage - 4` for the end byte `+0x00` and the storage `+0x18`³, it returns at once for a null `+0x10`⁴, takes the error path for a storage above
`0x7FFFFEFF`⁵, and otherwise grows the buffer with `realloc` to `storage + 0x100`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017C9B8`-`0x0017C9D4` |
| ² | `0x0017C8A7` |
| ³ | `0x0017C8B6` |
| ⁴ | `0x0017C8BA` |
| ⁵ | `0x0017C8C5` |
| ⁶ | `0x0017C8DE` |

</details>

A failed `realloc` takes the error path¹; a good one updates `+0x18`, `+0x08` and `+0x10`². It masks the value with `mask[bits]`³, ORs `value << endbit` into the byte
at `+0x10`⁴ and writes one more byte for each of 8, 16, 24 and 32 that `n = endbit + bits` reaches
(`0x0017C932`-`0x0017C98B`; the fifth byte is 0 when the end bit is 0). It then adds `n / 8` to `+0x00` and `+0x10`
and keeps `n & 7` in the end bit `+0x04`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017C8E7` |
| ² | `0x0017C8ED`-`0x0017C8FE` |
| ³ | `0x0017C90D` |
| ⁴ | `0x0017C91B` |
| ⁵ | `0x0017C98F`-`0x0017C9A5` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

The VP8 codec interface at `0x01CDB290`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | 0x01CEB698 | "WebM Project VP8 Decoder v1.6.0" |
| `+0x08` | `i32` |  | value 5: interface ABI version |
| `+0x0C` | `u32` |  | value `0x140001`: capabilities: decoder, post-processing, input fragments |
| `+0x10` | `void*` | 0x0016E110 | init |
| `+0x18` | `void*` | 0x0016E210 | destroy |
| `+0x20` | `void*` | 0x01CDB320 | control map |
| `+0x28` | `void*` | 0x0016E380 | peek stream info |
| `+0x30` | `void*` | 0x0016E3A0 | get stream info |
| `+0x38` | `void*` | 0x0016E4A0 | decode |
| `+0x40` | `void*` | 0x0016EA80 | get frame |
| `+0x48` | `...` | 0 | every later field, the encoder half among them |

The decoder configuration `0x0067A480` builds on its stack:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | threads | the processor count |
| `+0x04` | `u32` |  | value `0x780`: width, 1920 |
| `+0x08` | `u32` |  | value `0x438`: height, 1080 |

One of the player's three frame queues, as the queue functions use it:

`FrameQueue` (`0xA8` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x08` | `u64` | buffer | pointer to the ring storage |
| `+0x10` | `u32` | readOffset | start of the next entry to read |
| `+0x14` | `u32` | writeOffset | start of the next entry to write |
| `+0x18` | `u32` | reservedEnd | end of the slot the writer has reserved |
| `+0x1C` | `u32` | readEnd | end of the entry the reader holds |
| `+0x20` | `u8` | counted | `0x006CC580` returns 0 while clear |
| `+0x28` | `u64` | spaceEvent | event handle; the writer waits on it |
| `+0x38` | `u64` | dataEvent | event handle; the reader waits on it |
| `+0x48` | `u8` | running | cleared by `0x006CC670` |
| `+0x4C` | `u32` | capacity | offsets wrap here |
| `+0x50` | `u32` | readCount | entries released |
| `+0x54` | `u32` | writeCount | entries committed |

`FrameQueueEntry` (`0x10` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | slotSize | data space reserved after the header |
| `+0x04` | `u32` | length | the data length; the data follows the header |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| libwebm `mkvparser` | `0x007FFBC0` to `0x008087C3` and four scattered vtable bodies; 112 functions in [`media-decoder-libraries-libwebm-mkvparser.tsv`](media-decoder-libraries-libwebm-mkvparser.tsv) |
| libvpx VP8 decoder | `0x0016DDD0` to `0x0017C88F`; 123 functions in [`media-decoder-libraries-libvpx-vp8-decoder.tsv`](media-decoder-libraries-libvpx-vp8-decoder.tsv), and the four control handlers the function list does not hold (`0x0016EE40`, `0x0016EE80`, `0x0016EFF0`, `0x0016F030`) in [`media-decoder-libraries-libvpx-vp8-control-handlers.tsv`](media-decoder-libraries-libvpx-vp8-control-handlers.tsv) |
| libvpx kernels | 66 in [`media-decoder-libraries-libvpx-vp8-dsp-kernels.tsv`](media-decoder-libraries-libvpx-vp8-dsp-kernels.tsv), `0x00125740` to `0x00158C09` |
| libvpx kernels nothing reaches | [`media-decoder-libraries-libvpx-unreferenced-kernels.tsv`](media-decoder-libraries-libvpx-unreferenced-kernels.tsv), entries `0x00125770` to `0x00158C97` |
| libvorbis | `0x008800C0` to `0x008958AF`; 124 functions in [`media-decoder-libraries-libvorbis.tsv`](media-decoder-libraries-libvorbis.tsv) |
| CRI HCA decoder | `0x00121000` to `0x0012573F`; 54 functions in [`media-decoder-libraries-cri-hca-decoder.tsv`](media-decoder-libraries-cri-hca-decoder.tsv) |
| Tremor with `vorbisfile` | `0x007F41A0` to `0x007F6FAF` and `0x007F7680` to `0x007FFBBF`; 107 functions in [`media-decoder-libraries-tremor-vorbisfile.tsv`](media-decoder-libraries-tremor-vorbisfile.tsv) |
| libogg | `framing.c` 22 functions in [`media-decoder-libraries-libogg-framing.tsv`](media-decoder-libraries-libogg-framing.tsv); `bitwise.c` 4 in [`media-decoder-libraries-libogg-bitwise.tsv`](media-decoder-libraries-libogg-bitwise.tsv) |
| VP8 decoder fields | the decoder instance and macroblock-decoder field accesses in [`media-decoder-libraries-vp8-decoder-instance-accesses.tsv`](media-decoder-libraries-vp8-decoder-instance-accesses.tsv) and [`media-decoder-libraries-vp8-macroblock-decoder-accesses.tsv`](media-decoder-libraries-vp8-macroblock-decoder-accesses.tsv) |
| encoder text | `mkvmuxer`, "VP8 Encoder" and "VP9" occur zero times |

### Columns of media-decoder-libraries-libwebm-mkvparser.tsv

One row per function, 112 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the function's entry address: 108 from `0x007FFBC0` to `0x00808770` and the four vtable bodies `0x007AD440`, `0x007B6C40`, `0x007BD590` and `0x007E3260` |

### Columns of media-decoder-libraries-tremor-vorbisfile.tsv

One row per function, 107 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the function's entry address: 26 from `0x007F41A0` to `0x007F6FAF` and 81 from `0x007F7680` to `0x007FFBBF` |

### Columns of media-decoder-libraries-libvpx-vp8-decoder.tsv

One row per function, 123 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the function's entry address, from `0x0016DDD0` to `0x0017C2F0` |

### Columns of media-decoder-libraries-libvpx-vp8-dsp-kernels.tsv

One row per kernel, 66 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the kernel's entry address, from `0x00125740` to `0x00158C09` |

### Columns of media-decoder-libraries-libvorbis.tsv

One row per function, 124 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the function's entry address, from `0x008800C0` to `0x008955A0` |

### Columns of media-decoder-libraries-cri-hca-decoder.tsv

One row per function, 54 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the function's entry address, from `0x00121000` to `0x00125710` |

### Columns of media-decoder-libraries-libogg-framing.tsv

One row per function, 22 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the function's entry address, from `0x007B9D70` to `0x007BA970` |

### Columns of media-decoder-libraries-libogg-bitwise.tsv

One row per function, 4 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the function's entry address, from `0x0017C890` to `0x0017CB40` |

### Columns of media-decoder-libraries-libvpx-vp8-control-handlers.tsv

One row per control handler, 4 rows, each inside the decoder's span `0x0016DDD0` to `0x0017C88F` between two
functions of the decoder list.

| Column | Holds |
|---|---|
| `member_below` | the nearest function of [`media-decoder-libraries-libvpx-vp8-decoder.tsv`](media-decoder-libraries-libvpx-vp8-decoder.tsv) below the body: `0x0016ECE0` on all 4 rows |
| `member_above` | the nearest function of that list above the body: `0x0016F070` on all 4 rows |
| `refs` | how many places in the image name the body's start address: a call, jump or RIP-relative operand, a call or jump byte sequence in the code that targets it, an 8-byte relocated pointer, or a 4-byte image offset in a data section (the unwind table `.pdata` is not counted); 1 on all 4 rows |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

### The movie open time

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02E3F800` | `u32` | 0 (zero-filled tail of `.data`) | the `GetTickCount` milliseconds when the last movie was opened | `0x0067A480` (`0x0067A4EE`) | no instruction names it |

### HCA decoder start-up counts

`0x00121000` and `0x00124350` are run-once wrappers: each adds 1 to its own count and does its work only on the call
that makes the count 1. `0x00121000` then runs `0x00124350` and the start-up check `0x00121DB0`, which keeps its own count
in `0x02EAE0C8`.

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EAE080` | `i32` | 0 (zero-filled tail of `.data`) | the number of calls to `0x00121000` | `0x00121000` (`0x0012100C`) | `0x00121000` (`0x00121004`); `0x001218B0` (`0x001218C2`: it returns 5 unless the count is greater than 0, a signed compare) |
| `0x02EAE0CC` | `i32` | 0 (zero-filled tail of `.data`) | the number of calls to `0x00124350`; the first runs `0x00125250` | `0x00124350` (`0x0012435C`) | `0x00124350` (`0x00124354`) |
| `0x02EAE0D0` | `i32` | 0 (zero-filled tail of `.data`) | raised by 1 on each call of `0x00125250`, which returns the new value | `0x00125250` (`0x00125250`, `inc`) | `0x00125250` (`0x00125256`) |

### A block counter in the Ogg Vorbis decoder

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EAE0D4` | `i32` | 0 (zero-filled tail of `.data`) | after each block it decodes, `0x007FDC60` adds the channel count it has just looped over (`+0x04` of the stream information at `[[block + 0x50] + 0x08]`) | `0x007FDC60` (`0x007FE0B2`, `add`) | no instruction names it |

### libvpx run-once words

Each of these words runs one set-up function once for all decoder instances. A caller that swaps 0 for 1 runs the
function and then raises the word to 2; a caller that finds 1 spins on `Sleep(0)` until it can swap 2 for 2. The
decoder-interface init `0x0016E110` runs `0x0016F080` and `0x00172580` through two of them and then calls `0x00172680`, which
runs its own; the one-time table set-up `0x0016F1F0` runs `0x00172580` and `0x001740A0`.

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EBA2E8` | `u32` | 0 (zero-filled tail of `.data`) | run-once word of `0x0016F080`, the processor-feature kernel install | `0x0016E110` (`lock cmpxchg` at `0x0016E12C`, `0x0016E146`, `0x0016E15A`; `lock inc` at `0x0016E13B`) | the same `lock cmpxchg` instructions |
| `0x02EBA2F0` | `u32` | 0 (zero-filled tail of `.data`) | run-once word of `0x00172580` | `0x0016E110` (`0x0016E166`, `0x0016E180`, `0x0016E19A`; `0x0016E175`, `lock inc`); `0x0016F1F0` (`0x0016F214`, `0x0016F22E`, `0x0016F242`; `0x0016F223`, `lock inc`) | the same `lock cmpxchg` instructions |
| `0x02EBA2F4` | `u32` | 0 (zero-filled tail of `.data`) | run-once word inside `0x00172680` | `0x00172680` (`0x0017268E`, `0x00172725`, `0x0017273A`; `0x00172711`, `lock inc`) | the same `lock cmpxchg` instructions |
| `0x02EBA2F8` | `u32` | 0 (zero-filled tail of `.data`) | run-once word of `0x001740A0`, which fills the intra-predictor tables below | `0x0016F1F0` (`0x0016F24E`, `0x0016F268`, `0x0016F27C`; `0x0016F25D`, `lock inc`) | the same `lock cmpxchg` instructions |
| `0x02EBA2E4` | `u32` | 0 (zero-filled tail of `.data`) | 1 once `0x0016F1F0` has run its two set-ups; it skips them while the word is not 0 | `0x0016F1F0` (`0x0016F28B`, 1) | `0x0016F1F0` (`0x0016F1F4`) |

The set-up `0x00172680` guards with `0x02EBA2F4` is a processor probe: `cpuid` leaf 0, then leaf 1, then, when `ecx` holds
both bits of `0x18000000`, `xgetbv`, and, when its low byte holds both bits of `0x6` and the highest leaf is 7 or
more, leaf 7. The results go to the stack and to no other place¹. A caller that finds the word
already taken calls `Sleep(0)` until it is 2².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017269D`-`0x0017270D` |
| ² | `0x0017271E`-`0x00172742` |

</details>

### Intra-predictor tables

`0x001740A0` stores the addresses of the intra-prediction functions in three tables: pairs from `0x02EBA310` to `0x02EBA378` and a third table of ten entries from `0x02EBA380`.

Two decoders index them: the
predictors `0x00174200`¹ and `0x001742D0`² read the entry at
`0x02EBA340` and `0x02EBA348` respectively plus 8 times `+0xF10 * 2 + +0xF14 * 4` of the macroblock decoder, both
flags being 0 or 1, and `0x001790A0`, the subblock predictor, reads the third table through the address it loads at
`0x001790DF`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017426E`-`0x00174275` |
| ² | `0x001743F6`-`0x001743FD` |

</details>

Each predictor takes that index while its own mode byte is 0: for `0x00174200` byte `+0` of what the macroblock
decoder's `+0xF00` points to¹, for `0x001742D0` byte `+1`². With a
non-zero mode byte m, `0x00174200` reads `[0x02EBA300 + m * 0x10]`³ and `0x001742D0` reads
`[0x02EBA308 + m * 0x10]`⁴, which for m = 1, 2 and 3 are the first three pairs. No instruction
that names an address reads an entry of the third table after its first.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00174238`, `0x00174254` |
| ² | `0x00174317`, `0x001743DC` |
| ³ | `0x0017427F`-`0x0017428C` |
| ⁴ | `0x00174407`-`0x00174414` |

</details>

Each predictor takes the destination in `rcx`, its stride in `rdx`, the row above in `r8` and the left column,
gathered into an array, in `r9`. `0x001742D0` first gathers eight bytes down each of two columns, at `r9` and at its
fifth argument, with the stride of its sixth argument, into two stack arrays¹. It then calls
the chosen predictor once for each chroma plane: destination the seventh and then the eighth argument, the stride the
ninth, the row above its second and then its third argument, and the matching array².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017431C`-`0x001743D8` |
| ² | `0x0017441C`-`0x00174442` |

</details>

`0x001790A0(above, left, left stride, mode, dst, dst stride, corner)` gathers four bytes down the left column into a
stack array¹, copies the qword at `above` to the stack with the corner byte just before it², and calls entry `mode` of the table `0x02EBA380` with the destination, its stride, the copied
row and the array³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001790B9`-`0x0017910A` |
| ² | `0x0017910E`-`0x00179121` |
| ³ | `0x00179125` |

</details>

`0x00149450` (the third pair's first entry) and `0x00149370` (third table, entry 1) write, for each row and column,
`left[row] + above[col] - corner`, saturated to 0-255, the corner being the byte at `r8 - 1`. `0x00149450` writes a
16x16 block two rows a pass, row i and row i + 8, in eight passes with aligned loads and stores¹; `0x00149370` writes the four rows of a 4x4 block².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0014945A`-`0x001494F7` |
| ² | `0x00149370`-`0x001493DA` |

</details>

`0x00148C40` (the second entry of the pair taken when both flags are 1) fills an 8x8 block with one byte,
`(sum of the 8 bytes above + sum of the 8 left bytes + 8) >> 4`, the 8 being the words at `0x03001DF0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00148C40`-`0x00148C9A` |

</details>

`0x00148AF0` (third table, entry 9) reads only the four left bytes b0 to b3 and extends them with b3. With
`a(i) = (b[i] + b[i+1] + 1) >> 1` and `t(i) = (b[i] + 2 * b[i+1] + b[i+2] + 2) >> 2`, row k for k from 0 to 2 is a(k),
t(k), a(k + 1), t(k + 1), and row 3 is b3 in all four bytes¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00148AF0`-`0x00148B5B` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EBA310`, `0x02EBA318` | `void*` | 0 (zero-filled tail of `.data`) | first pair: `0x001491A0`, `0x00149160` | `0x001740A0` (`0x001740A7`, `0x00174109`) | `0x00174200` (`0x0017428C`, `0x02EBA310`, for mode byte 1); `0x001742D0` (`0x00174414`, `0x02EBA318`, for mode byte 1) |
| `0x02EBA320`, `0x02EBA328` | `void*` | 0 (zero-filled tail of `.data`) | second pair: `0x001492B0`, `0x00149260` | `0x001740A0` (`0x001740B5`, `0x00174117`) | `0x00174200` (`0x0017428C`, `0x02EBA320`, for mode byte 2); `0x001742D0` (`0x00174414`, `0x02EBA328`, for mode byte 2) |
| `0x02EBA330`, `0x02EBA338` | `void*` | 0 (zero-filled tail of `.data`) | third pair: `0x00149450`, `0x001493E0` | `0x001740A0` (`0x001740C3`, `0x00174125`) | `0x00174200` (`0x0017428C`, `0x02EBA330`, for mode byte 3); `0x001742D0` (`0x00174414`, `0x02EBA338`, for mode byte 3) |
| `0x02EBA340`, `0x02EBA348` | `void*` | 0 (zero-filled tail of `.data`) | the pair taken when `+0xF10` and `+0xF14` are both 0: `0x00148F10`, `0x00148DA0` | `0x001740A0` (`0x001740D1`, `0x00174133`) | `0x00174200` (`0x00174275`, `0x02EBA340` plus the index); `0x001742D0` (`0x001743FD`, `0x02EBA348` plus the index) |
| `0x02EBA350`, `0x02EBA358` | `void*` | 0 (zero-filled tail of `.data`) | the pair taken when only `+0xF10` is 1: `0x00148E50`, `0x00148CB0` | `0x001740A0` (`0x001740DF`, `0x00174141`) | the indexed reads at `0x00174275` and `0x001743FD` |
| `0x02EBA360`, `0x02EBA368` | `void*` | 0 (zero-filled tail of `.data`) | the pair taken when only `+0xF14` is 1: `0x00148EB0`, `0x00148D10` | `0x001740A0` (`0x001740ED`, `0x0017414F`) | the indexed reads at `0x00174275` and `0x001743FD` |
| `0x02EBA370`, `0x02EBA378` | `void*` | 0 (zero-filled tail of `.data`) | the pair taken when both are 1: `0x00148DE0`, `0x00148C40` | `0x001740A0` (`0x001740FB`, `0x0017415D`) | the indexed reads at `0x00174275` and `0x001743FD` |
| `0x02EBA380` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 0: `0x00148B70` | `0x001740A0` (`0x0017416B`) | `0x001790A0`, through the table address it loads at `0x001790DF` |
| `0x02EBA388` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 1: `0x00149370` | `0x001740A0` (`0x00174179`) | `0x001790A0`, through the table address it loads at `0x001790DF` |
| `0x02EBA390` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 2: `0x00179460` | `0x001740A0` (`0x00174187`) | the same |
| `0x02EBA398` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 3: `0x001793B0` | `0x001740A0` (`0x00174195`) | the same |
| `0x02EBA3A0` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 4: `0x00179600` | `0x001740A0` (`0x001741A3`) | the same |
| `0x02EBA3A8` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 5: `0x00179810` | `0x001740A0` (`0x001741B1`) | the same |
| `0x02EBA3B0` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 6: `0x00179700` | `0x001740A0` (`0x001741BF`) | the same |
| `0x02EBA3B8` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 7: `0x001794F0` | `0x001740A0` (`0x001741CD`) | the same |
| `0x02EBA3C0` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 8: the pointer then held at `0x02F974F8` | `0x001740A0` (`0x001741DB`) | the same |
| `0x02EBA3C8` | `void*` | 0 (zero-filled tail of `.data`) | third table, entry 9: `0x00148AF0` | `0x001740A0` (`0x001741E9`) | the same |

### Sub-pixel predictor pointers

`0x0016F080` picks one of two kernels for each pointer by the processor features it reads with `cpuid`¹; "with the feature" below means bit `0x10` of `r8d` set at `0x0016F140`. `0x00175CA0` copies them into the macroblock decoder's `+0xF98`-`+0xFB0` when the decoder's
`+0x1E88` is 0² and copies another set, with `0x02F97510` and `0x02F97528`, otherwise.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016F140`-`0x0016F1D6` |
| ² | `0x00175DE4` |

</details>

That other set starts with two fixed kernels, `0x001487F4` at `+0xF98` and `0x001486BC` at `+0xFA0`¹. Both make a block of four rows with two-tap filters, `0x001487F4` 4 pixels wide and `0x001486BC`
8 pixels wide².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00175E20`-`0x00175E35` |
| ² | `0x001487F4`-`0x001488C4`, `0x001486BC`-`0x001487E7` |

</details>

The horizontal and the vertical offset i each pick a `0x20`-byte row at `0x01CDC060`: eight words `128 - 16 * i` and
eight words `16 * i`. `0x001487F4` and `0x001486BC` first mix each pixel with its right neighbour and then each row with
the row below, both as `(p * f0 + q * f1 + 64) >> 7`, so they read five source rows¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00148845`-`0x001488B4`, `0x0014870D`-`0x001487D7` |

</details>

`0x0016F080` runs `cpuid` leaf 0, and when the highest leaf is 0 it uses no feature¹.
Otherwise leaf 1 gives a mask: `0x1`, `0x2` and `0x4` for `edx` bits `0x800000`, `0x2000000` and `0x4000000`,
and `0x8`, `0x10` and `0x20` for `ecx` bits `0x1`, `0x200` and `0x80000`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016F08F`-`0x0016F094` |
| ² | `0x0016F0AA`-`0x0016F0FB` |

</details>

`0x40` joins the mask when `ecx` holds both `0x8000000` and `0x10000000` and `xgetbv` reports both bits of
`0x6`¹, and after that `0x80` when the highest leaf is 7 or more and leaf 7 reports
`ebx` bit `0x20`². `and r8d, 0x10` at `0x0016F140` keeps only the `0x10` from `ecx` bit
`0x200` (SSSE3), so that one bit decides all six pointers, `0x02F97528` among them³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016F0FE`-`0x0016F125` |
| ² | `0x0016F129`-`0x0016F13B` |
| ³ | `0x0016F159` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02F97520` | `void*` | 0 (zero-filled tail of `.data`) | the first set's pointer for `+0xF98`: `0x00172CE0`, or `0x00173450` with the feature | `0x0016F080` (`0x0016F1AB`) | `0x00175CA0` (`0x00175DED`, to `+0xF98`) |
| `0x02F97508` | `void*` | 0 (zero-filled tail of `.data`) | the first set's pointer for `+0xFA0`: `0x00173040`, or `0x00173360` with the feature | `0x0016F080` (`0x0016F1C4`) | `0x00175CA0` (`0x00175DFB`, to `+0xFA0`) |
| `0x02F97518` | `void*` | 0 (zero-filled tail of `.data`) | the first set's pointer for `+0xFA8`: `0x00172F00`, or `0x00173270` with the feature | `0x0016F080` (`0x0016F1D6`) | `0x00175CA0` (`0x00175E09`, to `+0xFA8`) |
| `0x02F97510` | `void*` | 0 (zero-filled tail of `.data`) | the second set's pointer for `+0xFA8`: `0x001263AD`, or `0x00127104` with the feature | `0x0016F080` (`0x0016F179`) | `0x00175CA0` (`0x00175E3C`, to `+0xFA8`) |
| `0x02F97500` | `void*` | 0 (zero-filled tail of `.data`) | the first set's pointer for `+0xFB0`: `0x00172DC0`, or `0x00173180` with the feature | `0x0016F080` (`0x0016F192`) | `0x00175CA0` (`0x00175E17`, to `+0xFB0` at `0x00175E51`) |
| `0x02F97528` | `void*` | 0 (zero-filled tail of `.data`) | the second set's pointer for `+0xFB0`: `0x001260E7`, or `0x00126E10` with the feature | `0x0016F080` (`0x0016F159`) | `0x00175CA0` (`0x00175E4A`, to `+0xFB0` at `0x00175E51`) |

</details>

## Modding notes

- A replacement movie must be WebM with a VP8 video track; its sound must be a Vorbis track, since
  the player starts libvorbis and nothing else for audio.
- In a movie with three or more tracks, the audio track is chosen by its language tag: "eng" when the player's flag
  `+0x538` is 0, any other tag when it is 1. Give only one track for each case: of several that match, the last one is
  taken, and the blocks of all of them go into the one sound queue.
- A movie whose Vorbis headers do not parse plays without sound.
- libvpx 1.6.0, libwebm and the Xiph decoders are published source; the functions on this page follow
  that source.
- Changing the CRI copyright text in the image makes the HCA decoder's start-up loop forever.

## Related

- [Standard file formats](../Game-Files-And-Data-Tables/standard-file-formats.md): the WebM
  files, their tracks and how the movie player finds them.
- [Sound engine](../Sound-And-Music/sound-engine.md): the sound driver, its codecs and where it calls the
  HCA decoder and Tremor.
- [Sound banks](../Sound-And-Music/sound-banks.md): the bank files whose materials these decoders read.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 4 calls with 3 other topics</summary>

**Application** (explained on [game application](../Engine-Core/game-application.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00584740`](../Compiler-And-C-Runtime/memory-and-allocation.md) (on memory and allocation) | is called by | [`0x001A98B0`](../World-Areas-And-Travel/map-art.md) (on map art) |

**Platform** (explained on [phyre post effect classes](../PhyreEngine/phyre-post-effect-classes.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00584740`](../Compiler-And-C-Runtime/memory-and-allocation.md) (on memory and allocation) | is called by | [`0x00650D40`](../Controls-And-Input/controllers.md) (on controllers) |

**Graphics** (explained on [render command list](../Graphics/render-command-list.md), [tim2 images](../Game-Files-And-Data-Tables/tim2-images.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x001FDF70`](yebis-ppfx-post-effects.md) (on yebis ppfx post effects) | is called by | [`0x00193AD0`](../Graphics/render-command-list.md) (on render command list)<br>[`0x001B4590`](../Menus-And-HUD/fonts.md) (on fonts) |

</details>
