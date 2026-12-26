[Home](../../README.md) / [Graphics](README.md) / Presentation entries

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Presentation entries: the reference container, how an entry picks its track, the choice selectors and the per-entry update | system | Graphics | Character models / Animation And Motion | The presentation entries a render record plays: the reference container that holds them, how an entry picks its track, the choice selectors that steer the pick, and the update each entry runs per frame. | 0x004269A0, 0x0051F240, 0x0051F080, 0x0051F410, 0x0051F190, 0x0051BA40, 0x0051BA80, 0x0051B9F0, 0x0051B970, 0x0041CD30, 0x0041CFC0, 0x0041C9A0, 0x00417920, 0x00417110 |

## What the player sees

A character's motion stream is played by its presentation entries: each picks the track to play, such as the
walking, running or stopping gait the locomotion selector chooses, or a track chosen by which way the character
faces, and advances it every frame.

## How it works

### The presentation-entry reference container

The container at root `+0x160` maps an entry id to a `0x3A0`-byte presentation entry. A node is `0x30`
bytes: `+0x00` state (bit `0x1` used, bit `0x2` refresh on lookup), `+0x04` id, `+0x08` / `+0x0C` previous and
next id, `+0x10` source, `+0x18` cached pointer, `+0x20` 32-bit offset.

- `0x0051F240(container, id)` takes the table by the container's mode (`+0x04` low two bits: 1 direct,
  0 through `0x003AB7F0`, anything else returns 0), indexes it by `id & 0xFFFF`, and when node bit `0x2` is
  set rebuilds `+0x18` as `(i64)(i32)(0x003AB7F0(source) + offset)`, the sign-extended 32-bit sum of the resolved
  source and the offset¹.
- `0x0051F240` returns the node's `+0x18`² without testing the used bit or the id's high half, and
  0 when the node address is 0³.
- `0x0051F080` admits: `0x0051F410` takes the cursor slot, the id is `slot | 0x10000`, and the node joins
  the active list. The high half never changes, so a reused slot gets the same id.
- `0x0051F080(container, source, offset, flags)` returns a negative result of `0x0051F410` as it is
 ⁴. Otherwise it sets node bit `0x1`, and bit `0x2` when `flags` has bit `0x2`
 ⁵, stores the id at `+0x04`, `source` at `+0x10`, `offset` at `+0x20` and the
  pointer `(i64)(i32)(0x003AB7F0(source) + offset)` at `+0x18`⁶, appends the id
 ⁷ and returns it⁸.
- `0x0051F410(container)` returns −10 when the used count `+0x14` has reached the capacity `+0x10`
 ⁹. Otherwise it counts the node in¹⁰ and returns the cursor `+0x18`, after moving the
  cursor on to the next node whose state dword is 0, wrapping at the capacity¹¹, or to
  0 when the container is now full¹².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051F2A3`-`0x0051F2B7` |
| ² | `0x0051F2BB` |
| ³ | `0x0051F291` |
| ⁴ | `0x0051F0A8` |
| ⁵ | `0x0051F0F3`-`0x0051F0FC` |
| ⁶ | `0x0051F0FF`-`0x0051F121` |
| ⁷ | `0x0051F380` |
| ⁸ | `0x0051F12A` |
| ⁹ | `0x0051F423` |
| ¹⁰ | `0x0051F438` |
| ¹¹ | `0x0051F490`-`0x0051F4B1` |
| ¹² | `0x0051F441` |

</details>

- The container's own list helpers: `0x0051F2F0`, run by the initialiser `0x0051F170`, clears every node
  (state 0, id and links −1, source, pointer and offset 0); `0x0051F380`, run by `0x0051F080`, appends
  an id at the tail (head `+0x1C`, tail `+0x20`); `0x0051F4C0`, run by `0x0051F190`, unlinks one; and
  `0x0051F150`, used by `0x0051BA80`, returns the cursor `+0x18` while the used count `+0x14` is below
  the capacity `+0x10`, else −10.
- Before the clear, `0x0051F170` sets bit `0x1` and clears bit `0x2` of `+0x04`, zeroes the dword `+0x00` and the used
  count `+0x14`, and stores the capacity at `+0x10` and the table address at `+0x08`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051F170`-`0x0051F186` |

</details>

- `0x0051BA80(container, id, source, offset, …)` builds a payload on the stack¹,
  admits a node when `id` is -1, copies the payload in, rebuilds its pointers² and writes the
  id into its first dword; if the payload build fails it releases the existing entry and returns -1.
- With `id` -1 `0x0051BA80` returns -1 before the build when `0x0051F150` is negative³ and
  after it when `0x0051F080` is⁴. The release on a failed build is `0x0041CF00` and then `0x0051F190` of the
  id in the entry's first dword, read before the reset; with `id` -1 a failed build releases nothing
 ⁵.
- `0x0051BA40` releases: it resets the entry⁶ and clears the node⁷ without
  comparing ids. It finds the entry with `0x0051F240` and does nothing when that returns null⁸;
  the node it clears is the one the id in the entry's first dword names, read before the reset⁹.
- `0x0051F190(container, id)` unlinks the node¹⁰, clears it as the initialiser does (state 0, id
  and links −1, source, pointer and offset 0; `0x0051F1F8`-`0x0051F211`) and lowers the used count `+0x14` to
  `count - 1`; when that reaches 0 it sets the cursor `+0x18` to 0¹¹.
- `0x0051B9F0` rebuilds every active node's cached pointer¹² and every payload¹³.
- `0x0051B970` updates the entries in three walks: entries with `+0x0C` bit `0x1000` set first¹⁴,
  then twice the others¹⁵ with the phase word `0x02CA83F4` at 1 and then 2.
  Each walk is `0x0051F580(container, callback, container)`, both callbacks jump to the per-entry update
  `0x0041C410`, and the phase word goes back to 0 at the end¹⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0041CB90`, `0x0041D220` |
| ² | `0x0041CA70` |
| ³ | `0x0051BAB3`-`0x0051BABF` |
| ⁴ | `0x0051BAFC` |
| ⁵ | `0x0051BB8F`-`0x0051BBB2` |
| ⁶ | `0x0041CF00` |
| ⁷ | `0x0051F190` |
| ⁸ | `0x0051BA51` |
| ⁹ | `0x0051BA5B` |
| ¹⁰ | `0x0051F4C0` |
| ¹¹ | `0x0051F215`-`0x0051F21B` |
| ¹² | `0x0051F620` |
| ¹³ | `0x0041CA70` |
| ¹⁴ | `0x0051BBE0` |
| ¹⁵ | `0x0051BBF0` |
| ¹⁶ | `0x0051B979`-`0x0051B9C0` |

</details>

### How an entry picks its track

An entry plays an authored stream (`+0x368`) made of tracks. It keeps `+0x28` track states of `0xA0`
bytes from `+0x30`; the playing one is `+0x388`. The command handlers are on
[authored presentation commands](authored-presentation-commands.md).

- `0x0041CD30(entry, state, n)` sets up track `n`. It returns at once when the stream `+0x368` is null or `n` is not
  below the stream's track count, dword `+0x0C`¹, and walks the headers from stream `+0x30`
  (each header's word `+4` is the distance to the next, added in 32 bits; `0x0041CD61`-`0x0041CD69`).
- The state defaults it writes are `+0x00` and `+0x68` −1, word `+0x04` 0, `+0x08`-`+0x17` 0, dword `+0x18`
  `0x1E0000`, the float `+0x20` 30.0, `+0x48`, `+0x60`, `+0x70` and `+0x78` 0, the words `+0x50` and `+0x52` −1,
  `+0x84`-`+0x93` 0, byte `+0x94` `0xFF` with `+0x95`-`+0x97` 0, and `+0x80` = `n`²; with
  entry `+0x0C` bit `0x1000` set the word `+0x96` becomes `0x20`³.
- It makes the track primary (entry `+0x18` / `+0x20`, state flag bit `0x1`, active byte `+0x95` 1) when its kind
  byte, header `+0`, is 1 or the stream has one track⁴. `+0x84` is the header's offset in
  the stream⁵.
- Its start cursor `+0x88` is the first sub-record, header `+6`, or the sub-record after a `0xFFFF` marker when
  the track has one among its header byte `+3` sub-records; `+0x90` keeps the marker's offset, else −1, and
  `+0x8C` starts at `+0x88`⁶. Each next sub-record is the word `+2` shifted right by 6 on
  from it, added in 32 bits⁷.
- `0x0041CFC0(entry)` resets: it keeps a snapshot of an interrupted transition (`+0x380`, `+0x384`, entry
  `+0x2E8` bit `0x4`), rewinds every state's cursor to its start, and leaves only the primary active.
- `0x0041CFC0` takes the snapshot only when the playing state `+0x388` is set and active (byte `+0x95` = 1) with
  word `+0x96` bit `0x10`, entry `+0x0C` bit `0x1000` is clear and the state's float `+0x98` is at least 0 and
  below 0.99⁸. It then sets `+0x2E8` bit `0x4` and copies the state's `+0x98` and `+0x9C` to
  `+0x380` and `+0x384`⁹, and on every path it clears `+0x388`¹⁰.
- For each of the `+0x28` states `0x0041CFC0` clears bits `0x84` of word `+0x96`, sets byte `+0x94` to `0xFF`,
  copies bit `0x1` of `+0x96` (the primary flag) into the active byte `+0x95` and the start cursor `+0x88` to
  `+0x8C`¹¹.
- It also writes `+0x00` and `+0x68` −1, word `+0x04` 0, `+0x08`, `+0x10`, `+0x48`, `+0x60`, `+0x70` and
  `+0x78` 0, `+0x18` `0x1E0000`, the float `+0x20` 30.0 and the words `+0x50` and `+0x52` −1 in each state
 ¹².
- `0x0041C9A0(entry, n)` hands out a state other than state 0: one already holding track `n` (wiped), else
  the first inactive one. It looks at the states from 1 while below the count `+0x28`
 ¹³; an inactive state, byte `+0x95` = 0, is returned as it is¹⁴, and with
  neither it returns null¹⁵.
- The wipe of `0x0041C9A0` zeroes the state's `0xA0` bytes¹⁶ and sets `+0x00` and
  `+0x68` to −1, `+0x18` to `0x1E0000`, the float `+0x20` to 30.0, the words `+0x50` and `+0x52` to −1 and
  byte `+0x94` to `0xFF`¹⁷.
- Command class `0x01`¹⁸ asks for a track at once (mode 0), only when the current state's word is 2 (mode
  1), or when entry `+0x0C` bit `0x40` allows (mode 2, otherwise it raises bit `0x80` and waits).
- `0x00417920(command, state, entry)` takes the track from bits `0xFFF0` of the command's word `+2` and the
  mode from its bits `0xF`. It does nothing when the current state already plays the track (`+0x80`,
  `0x00417943`), for modes 3 to 15¹⁹, or in mode 1 when the current state's word `+0x04` is not 2
 ²⁰.
- In modes 0 and 1 the state from `0x0041C9A0(entry, track)` gets word `+0x96` bit `0x2`, the track at `+0x80`
  and its start cursor `+0x88` copied to `+0x8C`²¹. A current state on track 0 is then
  left as it is²²; one whose dword `+0x00` is −1 becomes inactive, byte `+0x95` = 0²³;
  any other loses word `+0x96` bit `0x4` and gets word `+0x04` = 2²⁴.
- In mode 2 with bit `0x40` the new state gets word `+0x96` bit `0x2` and the track²⁵,
  entry `+0x0C` loses bits `0x40` and `0x80`²⁶, and the current state is reset in place: `+0x00`
  and `+0x68` −1, `+0x18` `0x1E0000`, `+0x20` 30.0, the words `+0x50` and `+0x52` −1, word `+0x04`, the
  eight-byte fields `+0x08`, `+0x10`, `+0x48`, `+0x60`, `+0x70`, `+0x78` and byte `+0x95` 0
 ²⁷.
- Neither mode tests the answer of `0x0041C9A0`: with no free state the first write goes to address `0x96`
 ²⁸.
- Bit `0x2` of `+0x96` is a request; the state starts in the entry update through `0x0041DD40(state, entry)`. It clears
  the request bit first and answers 0 when the bit was clear or the state is already active²⁹.
- Otherwise it binds the track³⁰, sets bit `0x2` of `+0x08`, clears bit `0x80` of `+0x96`, copies the start
  cursor `+0x88` to `+0x8C`, makes byte `+0x94` `0xFF` and byte `+0x95` 1, runs the walker `0x0041DA90` once and answers
  1³¹.
- Command class `0x0B`³² asks the selector `[0x02CA4668]` (entry kind `+0x2DC`) for a choice
  and plays `table[choice] + addend` through class `0x01`. A record with `+0x284` bit `0x8000000` and a parent
  reads the parent's cached choice (`+0x4B8`..`+0x4BB` for selector kinds 0, 2, `0x0A`, `0x10`) instead.
  - `0x00417110` does nothing while the entry's `+0x0C` has bit `0x40000` or its kind `+0x2DC` is `0xFF`
   ³³. Before it asks, it stores `command word +0x02 >> 4` at the entry's `+0x2DA`
   ³⁴. The answer goes to the record's `+0x6DC`, with bit `0x2000` of the entry's `+0x0C` as 0
    or 1 at `+0x6D8`³⁵.
  - A record with `+0x284` bit `0x8000000` keeps the answer's low byte in its own `+0x4B8` to `+0x4BB`, by kind, with
    bit `0x40` added when the answer has bit `0x10000`³⁶. The choice is the answer's low word
    and the addend its signed high half.
  - Nothing plays for an answer of -1, for a choice at or past the count in the low byte of the command word `+0x04`,
    or for a choice equal to the slot's byte `+0x94`³⁷. Before it plays, it walks the entry's
    slots, `0xA0` bytes each from `+0x30`, for the count in the word `+0x28`.
  - A slot whose dword `+0x80` differs from the playing slot's, whose byte `+0x96` has bit `0x1` clear and whose byte
    `+0x95` is 1 is cleared and given the reset values, with `0xFF` in the word `+0x94`³⁸.
  - The command it plays through `0x00417920` has the word `0x201` at `+0x00` and, at `+0x02`,
    `((table[choice] + addend) << 4) | (word +0x02 & 0xF)` of the given command³⁹. Afterwards
    the slot's byte `+0x94` keeps the choice, the entry's `+0x0C` loses bit `0x4000` and its word `+0x26` keeps
    `table[choice] + addend`⁴⁰.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0041CD3E`-`0x0041CD4F` |
| ² | `0x0041CD75`-`0x0041CDC8` |
| ³ | `0x0041CDCF`-`0x0041CDDD` |
| ⁴ | `0x0041CDE4`-`0x0041CE01` |
| ⁵ | `0x0041CE1C` |
| ⁶ | `0x0041CE08`-`0x0041CE8A` |
| ⁷ | `0x0041CE48`-`0x0041CE58` |
| ⁸ | `0x008F3110` |
| ⁹ | `0x0041CFC7`-`0x0041D024` |
| ¹⁰ | `0x0041D030` |
| ¹¹ | `0x0041D060`-`0x0041D085` |
| ¹² | `0x0041D08B`-`0x0041D0F6` |
| ¹³ | `0x0041C9A6`-`0x0041C9F5` |
| ¹⁴ | `0x0041C9E0` |
| ¹⁵ | `0x0041C9F7` |
| ¹⁶ | `0x00861EC0`, `0x0041CA0A` |
| ¹⁷ | `0x0041CA0F`-`0x0041CA5C` |
| ¹⁸ | `0x00417920` |
| ¹⁹ | `0x00417967` |
| ²⁰ | `0x00417A08` |
| ²¹ | `0x00417A0D`-`0x00417A2D` |
| ²² | `0x00417A33` |
| ²³ | `0x00417A66` |
| ²⁴ | `0x00417A41`-`0x00417A52` |
| ²⁵ | `0x00417978`-`0x0041798F` |
| ²⁶ | `0x00417995` |
| ²⁷ | `0x0041799C`-`0x004179D5` |
| ²⁸ | `0x00417978`-`0x00417987`, `0x00417A0D`-`0x00417A19` |
| ²⁹ | `0x0041DD47`-`0x0041DD72` |
| ³⁰ | `0x0041CD30` |
| ³¹ | `0x0041DD94`-`0x0041DFE8` |
| ³² | `0x00417110` |
| ³³ | `0x0041711A`-`0x00417144` |
| ³⁴ | `0x004171D4`-`0x004171E0` |
| ³⁵ | `0x004171FC`-`0x0041721D` |
| ³⁶ | `0x0041721F`-`0x0041725C` |
| ³⁷ | `0x00417262`-`0x004172A0` |
| ³⁸ | `0x004172A6`-`0x00417351` |
| ³⁹ | `0x0041735C`-`0x00417390` |
| ⁴⁰ | `0x0041739A`-`0x004173B2` |

</details>

### The choice selectors

`0x004269A0` installs the selector table `0x01F000A0` with `0x0041D6E0`: 48 kinds of `0x10` bytes, a
count and a pointer to a handler list, of which `0x00417110` calls the first handler with the stream.
The authored command `0x00` also ends with kind `0x2F`'s handler. Every kind not listed returns 0¹; the handlers read the stream's render record `+0x2E0`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005C5230` |

</details>

| Kind | Handler | Choice |
|---|---|---|
| `0x00`, `0x0A`, `0x0B` | `0x004223F0`, `0x00422400`, `0x00422410` | jumps to the locomotion selector `0x004256E0` with 0, 1 or 2 |
| `0x01` | `0x00422420` | a counter in byte `+0x40E`: at 0 it draws a random 0–4 (`0x003A6E60(5)`) into `+0x411`, returns it and starts counting at `[0x01DFE0B4]`; at `11 × [0x01DFE0B4]`, when the query `0x0041F2F0(record, 0x20)` reports bit `0x4`, it adds 5 to `+0x411` and returns that; otherwise it counts up to at most 100 and returns −1 |
| `0x02` | `0x00422500` | the byte `+0x410`, chosen once while it is −1 from the bits of `0x0041F2F0(record, 0x30)`: bit `0x2` counts `+0x40E` up (back to `[0x01DFE0B4]` past three times that) and chooses 0; otherwise 1 with bit `0x4`, else 2, and `+0x40E` is cleared |
| `0x04` | `0x00660570` | −1 |
| `0x10` | `0x004225A0` | counts down `+0x412`, armed while it is −1 with `(rand() % (b - a + 1) + a - 1) x [0x01DFE0B4]` for the stream's bytes `a` = `+0x2DD` and `b` = `+0x2DE` (`0x004225C3`-`0x004225F8`), and chooses 1 when it reaches 0, setting it back to −1 |
| `0x20` | `0x00422630` | 0 when the point from `0x0041F2F0(record, 4)` lies within ±90° of the record's heading (`0x00424370`: `atan2` of x and z in the record's own frame), else 1 |
| `0x21` | `0x004226C0` | with `d` the angle from `0x00424370` times 57.295776: 0 for `-60 <= d <= 60`, else 1 for `d > 0` and 2 for `d <= 0`; plus 3 when `0x003A6E60(2)` is non-zero (`0x004226FF`-`0x00422742`) |
| `0x22` | `0x00422760` | 1 when the vertical angle to the point (`0x00424460`) is negative |
| `0x23` | `0x004227D0` | 0 within ±60°, else 2 or 3 by side |
| `0x24` | `0x00422870` | the quarter the point lies in (0 ahead, 1 at 45°–135°, 2 at −45° to −135°, 3 behind) in record byte `+0x2AF`, plus 4 on a random half: with `d` the angle from `0x00424370` times 57.295776, `+0x2AF = -45 <= d <= 45 ? 0 : 45 < d <= 135 ? 1 : -135 <= d < -45 ? 2 : 3`, and the return value is that byte plus 4 when `0x003A6E60(2)` is non-zero (`0x004228AF`-`0x00422929`) |
| `0x25` | `0x00422940` | from the angle to the record that the look controller's source names (`0x003E2CD0`): 0 between −90° and 0°, 1 at −90° or less, 2 above 90°, 3 between 0° and 90°; 0 without a source |
| `0x2F` | `0x00422A10` | clears the word `+0x456` and sets byte `+0x2AF` to −1, returning −1 |

`0x00510740`, the result callback of the script verb `btlAtelGetYuugouWazaId` (`0x3082`), takes no argument and pushes
`0x00660570`'s answer as its result through `0x0026B4E0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00510749`-`0x00510758` |

</details>

`0x00424460(matrix, point)` turns the point into the record's own frame (the matrix at `+0x180`) and
takes `atan2` of its y and z.

### The per-entry update

`0x0041C410(entry)`, from `0x0041D820`, `0x00422EB0`, `0x002EE3E0` and the two walk callbacks `0x0051BBE0` and `0x0051BBF0`¹, runs an entry only when its record's `+0x6E0` is 1 in main-loop state 3² or
0 in any other state, the entry's `+0x0C` has
bit `0x2` set and bits `0x40000` and `0x800000` clear, the speed `+0x340` is non-zero, and the status table entry
`0x003E7D10(+0x6A4, 3)` is 0 or the record's `+0xC0` bit `0x40` is clear. In phase 1 of `0x02CA83F4` it runs
only records with `+0x284` bit `0x8000000` and no parent, and in phase 2 it skips those.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051BBE7`, `0x0051BBF7` |
| ² | `0x00229EA0` |

</details>

`0x002EE3E0(index)` takes the entry `0x00422D50` gives for `0x003EC580(index)`, clears bit `0x800000` of its `+0x0C`, runs
`0x0041C410` on it and sets the bit again; it does nothing when either lookup answers null¹.
`0x00422EB0` does nothing for a current entry `+0xC4` of -1. Otherwise it runs `0x0041CA70` on the entry, and it runs
`0x0041C410` and answers 1 only when the entry's `+0x368` is not 0 and bit `0x100` of its `+0x0C` is clear; in every
other case it answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002EE3E4`-`0x002EE415` |
| ² | `0x00422EBF`-`0x00422F18` |

</details>

`0x0041D820(entry, frame)` brings an entry to a frame, 0 for a negative one. It does nothing for an entry with no
current motion `+0x18`. It sets the speed to 30.0, resets the entry¹, puts state word `+0x24` to 1 and
runs `0x0041C410` once. It then goes to the frame in one of two ways²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0041CFC0` |
| ² | `0x0041D83D`-`0x0041DA0C` |

</details>

- When a playing track in the table form has a channel whose first dword has bit `0x80000000`, it jumps there with
  `0x0041C850`.
- Otherwise it plays up to the frame: it runs `0x003B5C00` and `0x003AFB30` on the effect handles `+0x35C` and `+0x360`
  and `0x0041C410`, and adds the current motion's speed `+0x20` divided by its word `+0x1A`, until the frame is reached
  or the motion ends (`+0x2C8` bit `0x1000`).

At the end it sets `+0x24` to 0 and gives back the speed and the bits `0x8` and `0x10` of `+0x0C`¹. A motion that ended on the way loses bit `0x8`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0041DA16`-`0x0041DA5C` |

</details>

For an entry that may run, `0x0041C410` then does these steps in order:

- In state word `+0x24` = 1 with `+0x0C` bit `0x8` and `+0x2C8` bit `0x1000` set, it resets the entry
 ¹, clears `+0x2C8` bit `0x1000` and `+0x0C` bit `0x200` and, for a positive
  `+0x348`, seeks there² and sets `+0x24` to 0 when `+0x348` equals `+0x34C`, else 1.
  With only `+0x2C8` bit `0x1000` set and `+0x348` not −1 it sets `+0x24` to 2.
- The next two steps run only when the state word `+0x24` was 1 at the start of the first step³. With the
  record's `+0x4B7` bit `0x10` set it picks the locomotion mode⁴.
- It runs every track state through the walker `0x0041DA90`, then calls `0x0041DD40` on states 1 and up until a pass finds
  no state to act on.
- In either case it then sets `+0x0C` bit `0x100` and copies whether `0x003E7D10(+0x6A4, 3)` is non-zero into the
  record's `+0xC0` bit `0x40`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0041CFC0` |
| ² | `0x0041D820` |
| ³ | `0x0041C4F6` |
| ⁴ | `0x004255B0` |
| ⁵ | `0x0041C665`-`0x0041C695` |

</details>

`0x004255B0` gives controller 5 (`0x003E4890` → `0x0051A920`) a mode from the record's speed `+0x23C`
(taken as 0 while `+0x62C` bit `0x1` is set or `0x003AEF20(+0x550)` reports): 0 below the walk threshold
`0x003E58B0` (the scale times an `@FCP` value, 0.013333 without one), 2 at or above `+0x420`, and
otherwise 1 when the move direction `+0x244` is within 45° of the facing `+0x124`, 3 from 45° to
135°, 4 from −45° to −135°, and 5 behind.

`0x004256E0(entry, mode)` is the full locomotion selector; motion commands `0x00`, `0x0A` and `0x0B` jump to it with
mode 0, 1 and 2. It reads the entry's render record (`+0x2E0`), takes the speed `+0x23C` as 0 in the same two
cases as `0x004255B0`, and turns headings into degrees wrapped to ±180. The turn is the facing `+0x124` minus
`+0x254`, taken as 0 unless the entry's `+0x31C` top nibble is 2. It picks a state:

| State | When |
|---|---|
| 14 | the actor is asleep: `0x003E7D10(+0x6A4, 4)`, the status-visual record's Sleep dword `+0xD0` |
| 0 | below the walk threshold `0x003E58B0` and the turn is 0 or under `[0x01DFE0BC]` degrees either way |
| 6, 7 | below the walk threshold with a larger turn: 7 when section 9's `+0xA4` (`0x003E5EA0`) is set and the turn times `[0x01DFE0B8]` reaches its `+0xA8` (`0x003E5C90`) in degrees, else 6 |
| 1, 3, 4, 5 | below the run threshold `+0x420`: as `0x004255B0`, 1 within 45° of the facing, 3 from 45° to 135°, 4 from −45° to −135°, 5 behind |
| 2, 10, 9, 11 | at or above `+0x420`: 2, or, when the record has a target record (`0x00512EC0(+0x650)`) and bit `0x20` is set in byte `+0x3C` of the record `0x002ED500(+0x108, 0x1000, out)` fills, the angle to that target (`0x00424370`, `0x00424280`): 2 within 45°, 10 from 45° to 135°, 9 from −45° to −135°, 11 behind |

A model can lack a state. Through `0x004FE2F0` the selector reads one byte per direction from dword `0x30` of the
model's `@FCP` section 9 (ids `0x63070F30`, `0x62070E30`, `0x61070D30`, `0x60070C30`; payload version 7 or later,
else the default 0) and byte 3 of dword `0x2D`¹ for state 7, and falls back:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x63070B2D` |

</details>

| States | Property | 0 | 1 | 2 or more |
|---|---|---|---|---|
| 1, 2 | `0x63070F30` | 0, and the mode goes to controller 5 (`0x003E4890`) | kept | kept |
| 3, 4 | `0x62070E30` | 0, and the mode goes to controller 5 | 1 | kept |
| 9, 10 | `0x62070E30` | 0 | 2 | kept |
| 5 | `0x61070D30` | 0 | 1 | kept |
| 11 | `0x61070D30` | 2 | 2 | kept |
| 7 | `0x63070B2D` | 0 | 1 | kept |
| 6 | `0x60070C30` | 0 | 1 | 2: 1 when the low six bits of byte `+2` of the actor's resource block (`0x00422D90` of entry `+0x310`, `+0x318`) are below 16; 3 and 5 kept; 4: 1 when those bits are non-zero |

Over the 1,066 shipped models the forward byte is 0 in 626 (343 of them by default), 1 in 129, 2 in 10 and 3 in
301; the sideways and backward bytes are 0, 1 or 2; the turn byte runs 0 to 5.

The selector then sets the entry's `+0x0C` bit `0x2000`. In mode 1, and in mode 2 when `0x002ED530` answers for the
record's actor (`+0x108`), it times the states with two byte counters in 30 fps frames (`[0x01DFE0B4]`, 1 at 30
fps, 2 at 60):

- Walking (1, 3, 4, 5) counts `+0x456` up to 90 frames, starting it at 30 when the previous state `+0x2A0` was 0.
  Below 3 frames it keeps the previous state, so a change of gait waits a tenth of a second; a previous state 15
  becomes 0.
- Running (2, 9 to 11) counts `+0x457` up to 90 frames.
- Standing (0) after at least 30 frames of running becomes 8, the stop; a previous 8 stays while `0x0041C720`
  reports its motion still on byte `+0x95` = 1. States 0, 6 to 8 and above 11 clear both counters.

`0x002ED530(actor)` is 0 without an actor. While the field is live (the cached copy `0x02099DE0` of `0x00265680`,
which `0x00265760` reads) it is `0x0030BEB0`: for a party-side battle unit (stats `+0x05` = 0) with unit flag bit `0x8`
set, the inverse of unit flag bit `0x800000`, else 0. Otherwise it is bit `0x2` of the presentation record's byte `+0x29`
when its bit `0x1` is set, else 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002637D0` |

</details>

The state is stored at `+0x2A0`. Mode 0 returns 9 to 11 as 8 to 10 and 14 as 11; mode 1 returns 14 as 12; mode
2 returns every state from 9 one lower, and 8 as 12 and 2 as 11 when `0x002ED530` answers, else 8 as 0. The
return value's low word is the state; its high word is 1 minus a flag that is the record's `+0x418` bit `0x1`, set
for states 0 and 14, and for 6 and 7 whether the turn is positive.

Smaller entry helpers:

- `0x0041D7E0(entry, start, end, limit)` stores the time window `+0x344`, `+0x348`, `+0x34C`, pulling
  `+0x344` down to the limit when both are set and the limit is smaller.
- `0x0041D110(entry)` resets, clears `+0x2C8` bit `0x1000`, seeks to `+0x344` when it is set (with `+0x0C`
  bit `0x10000000` raised around the call) and sets `+0x24` to 1.
- `0x0041D4D0(entry, on)` sets or clears `+0x0C` bit `0x1000`, `+0x33C`, and bit `0x20` of every state's word
  `+0x96`.
- `0x0041CEC0(entry)` calls bank-A slot `0x0C` (`[0x02CA4470]`) with the actor `+0x2C0` and `+0x31C` and
  sets `+0x0C` bit `0x200`, as the walker does at a motion's end.
- `0x0041C970(entry, n)` returns the state playing track `n` (state `+0x80`); `0x0041C720(entry)` returns
  whether the state playing the entry's track `+0x26` has byte `+0x95` equal to 1; `0x0041C6B0(entry)`
  returns `+0x0C` bit `0x8000`. `0x0041C3A0(entry)`, which `0x00423280` reaches by a tail jump¹,
  returns the word `+0x1A` of the record at `+0x18` as a float².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004232B9` |
| ² | `0x0041C3A0`-`0x0041C3AF` |

</details>

- `0x0041C770(entry)`, for `0x00423380`, returns the float `+0x0C` of the first state after state 0 whose byte `+0x95` is
  1, or 0.0.

## Layouts

<details>
<summary>Show the memory layouts</summary>

The access tables beside this page list every instruction found touching each structure:

- [the reference container](character-render-records-presentation-entry-reference-container-accesses.tsv).

</details>

## State

<details>
<summary>Show the state it keeps</summary>

- A presentation-entry id carries no generation: a stale id names whatever now occupies its slot.

</details>

## Related

- [Character render records](character-render-records.md): the record array, its lifecycle and render events.
- [Skeleton entries and bones](skeleton-entries-and-bones.md): the skeleton entries, bones, bone points and ties.
- [Authored presentation commands](authored-presentation-commands.md): the command handlers.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 52 calls with 14 other topics</summary>

**Characters and objects** (explained on [script requests](../Scripts-And-Script-Commands/script-requests.md), [frame update order](../Engine-Core/frame-update-order.md), [time stop and freeze](../Engine-Core/time-stop-and-freeze.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265680`](../Story-Events-And-Hunts/script-censuses.md) (on script censuses) | is called by | [`0x0025B600`](../Scripts-And-Script-Commands/script-requests.md) (on script requests)<br>[`0x00263660`](../Characters-And-Objects/actor-managers.md) (on actor managers)<br>[`0x0026C5D0`](../Controls-And-Input/action-availability.md) (on action availability)<br>[`0x0026DFB0`](../Scripts-And-Script-Commands/script-requests.md) (on script requests) |
| [`0x0030BEB0`](presentation-entries.md) | calls | [`0x0031B760`](../Enemy-Spawning/enemy-spawning.md) (on enemy spawning) |

**Sound and music** (explained on [mpk map pack](../World-Areas-And-Travel/mpk-map-pack.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00229EA0`](effect-drawing.md) (on effect drawing) | is called by | [`0x003638B0`](../Sound-And-Music/map-sounds.md) (on map sounds) |

**Damage and battle formulas** (explained on [damage formula](../Damage-And-Battle-Formulas/damage-formula.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x004FE2F0`](model-files-cm-ca.md) (on model files cm ca) | is called by | [`0x00384E50`](../Damage-And-Battle-Formulas/damage-formula.md) (on damage formula) |

**Engine core** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265760`](presentation-entries.md) | is called by | [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x0041C410`](presentation-entries.md) | calls | [`0x00229EA0`](effect-drawing.md) (on effect drawing) |

**Controls and input** (explained on [force fight mode](../Engine-Core/force-fight-mode.md), [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265680`](../Story-Events-And-Hunts/script-censuses.md) (on script censuses) | is called by | [`0x00253C70`](../Menus-And-HUD/map-screens.md) (on map screens)<br>[`0x002E09A0`](../Menus-And-HUD/menus.md) (on menus) |

**Movement and pathfinding** (explained on [time stop and freeze](../Engine-Core/time-stop-and-freeze.md), [script binding lifecycle](../Scripts-And-Script-Commands/script-binding-lifecycle.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265680`](../Story-Events-And-Hunts/script-censuses.md) (on script censuses) | is called by | [`0x0026C3E0`](../Engine-Core/time-stop-and-freeze.md) (on time stop and freeze) |
| [`0x0030BEB0`](presentation-entries.md) | is called by | [`0x00345430`](../Scripts-And-Script-Commands/verb-table.md) (on verb table) |
| [`0x00423280`](../Game-Files-And-Data-Tables/pkfl-packages.md) (on pkfl packages) | is called by | [`0x002E28E0`](../Movement-And-Pathfinding/movement-bodies-and-separation.md) (on movement bodies and separation) |

**Party** (explained on [movement bodies and separation](../Movement-And-Pathfinding/movement-bodies-and-separation.md), [player movement](../Movement-And-Pathfinding/player-movement.md), [actor record](../Characters-And-Objects/actor-record.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265680`](../Story-Events-And-Hunts/script-censuses.md) (on script censuses) | is called by | [`0x00358CB0`](../Movement-And-Pathfinding/player-movement.md) (on player movement)<br>[`0x00358F90`](../Movement-And-Pathfinding/player-movement.md) Party focus: process actor control presentation state (on player movement) |
| [`0x002ED530`](presentation-entries.md) | calls | [`0x0030BEB0`](presentation-entries.md) |

**Game files and data tables** (explained on [resource sections](../Game-Files-And-Data-Tables/resource-sections.md), [resource ownership and disposal](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md), [animation playback](animation-playback.md), [native limits](../Engine-Core/native-limits.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003AB7F0`](animation-playback.md) (on animation playback) | is called by | [`0x002ED570`](skeleton-entries-and-bones.md) Resource table: resolve entry by index (on skeleton entries and bones)<br>[`0x00409600`](animation-playback.md) Resource entry: get resolved base pointer (on animation playback)<br>[`0x00409780`](../Game-Files-And-Data-Tables/resource-sections.md) Resource entry: find section index and offset (on resource sections)<br>[`0x00409A60`](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md) (on resource ownership and disposal)<br>[`0x00409FE0`](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md) (on resource ownership and disposal)<br>[`0x0040A210`](../Game-Files-And-Data-Tables/resource-sections.md) (on resource sections)<br>[`0x0051FBB0`](character-render-records.md) (on character render records)<br>[`0x0051FCF0`](skeleton-entries-and-bones.md) (on skeleton entries and bones)<br>[`0x0051FE30`](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md) (on resource ownership and disposal)<br>[`0x0051FF30`](../Game-Files-And-Data-Tables/resource-sections.md) (on resource sections) |
| [`0x0041CA70`](animation-playback.md) (on animation playback) | calls | [`0x00408F80`](animation-playback.md) (on animation playback)<br>[`0x004090D0`](animation-playback.md) (on animation playback)<br>[`0x004096C0`](animation-playback.md) (on animation playback)<br>[`0x00409F50`](model-files-cm-ca.md) (on model files cm ca) |
| [`0x0041CF00`](animation-playback.md) (on animation playback) | calls | [`0x002ED570`](skeleton-entries-and-bones.md) Resource table: resolve entry by index (on skeleton entries and bones) |
| [`0x0041D220`](animation-playback.md) (on animation playback) | calls | [`0x002ED570`](skeleton-entries-and-bones.md) Resource table: resolve entry by index (on skeleton entries and bones)<br>[`0x00409210`](animation-playback.md) (on animation playback)<br>[`0x00409660`](../Game-Files-And-Data-Tables/resource-sections.md) (on resource sections)<br>[`0x00409A30`](animation-playback.md) (on animation playback)<br>[`0x00409F50`](model-files-cm-ca.md) (on model files cm ca) |
| [`0x0041DD40`](presentation-entries.md) Presentation embedded record: activate pending state | calls | [`0x002ED570`](skeleton-entries-and-bones.md) Resource table: resolve entry by index (on skeleton entries and bones) |
| [`0x00422940`](presentation-entries.md) | calls | [`0x002ED570`](skeleton-entries-and-bones.md) Resource table: resolve entry by index (on skeleton entries and bones) |
| [`0x00422D90`](animation-playback.md) (on animation playback) | calls | [`0x00408F80`](animation-playback.md) (on animation playback)<br>[`0x00408F90`](../Game-Files-And-Data-Tables/resource-sections.md) (on resource sections) |
| [`0x004256E0`](animation-playback.md) (on animation playback) | calls | [`0x00409600`](animation-playback.md) Resource entry: get resolved base pointer (on animation playback)<br>[`0x00409F50`](model-files-cm-ca.md) (on model files cm ca) |

**Scripts and script commands** (explained on [zone changes and mapjump](../World-Areas-And-Travel/zone-changes-and-mapjump.md), [script censuses](../Story-Events-And-Hunts/script-censuses.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00229EA0`](effect-drawing.md) (on effect drawing) | is called by | [`0x00354D00`](../World-Areas-And-Travel/zone-changes-and-mapjump.md) (on zone changes and mapjump) |
| [`0x00265680`](../Story-Events-And-Hunts/script-censuses.md) (on script censuses) | is called by | [`0x00343690`](presentation-entries.md) |
| [`0x0030BEB0`](presentation-entries.md) | is called by | [`0x00345CD0`](presentation-entries.md) |
| [`0x00660570`](presentation-entries.md) | is called by | [`0x00510740`](presentation-entries.md) |

**Status effects and KO** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265680`](../Story-Events-And-Hunts/script-censuses.md) (on script censuses) | is called by | [`0x00310DB0`](../Battle-Actions/action-results.md) Battle unit: run periodic combat maintenance (on action results) |

**Menus and HUD** (explained on [clan primer](../Menus-And-HUD/clan-primer.md), [widget messages](../Menus-And-HUD/widget-messages.md), [tutorial battle commands](../Battle-Actions/tutorial-battle-commands.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00229EA0`](effect-drawing.md) (on effect drawing) | is called by | [`0x002468A0`](../Menus-And-HUD/menu-lists.md) (on menu lists)<br>[`0x00246C20`](../Menus-And-HUD/widgets.md) (on widgets) |
| [`0x00265680`](../Story-Events-And-Hunts/script-censuses.md) (on script censuses) | is called by | [`0x00279E20`](../Menus-And-HUD/widgets.md) (on widgets) |

**World, areas and travel** (explained on [debug logging](../Engine-Core/debug-logging.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265760`](presentation-entries.md) | is called by | [`0x00314020`](../Movement-And-Pathfinding/movement-bodies-and-separation.md) (on movement bodies and separation) |

</details>
