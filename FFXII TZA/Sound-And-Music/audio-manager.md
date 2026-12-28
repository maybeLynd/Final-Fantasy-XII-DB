[Home](../../README.md) / [Sound and music](README.md) / Audio manager

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Audio manager: the five bank controllers, their bank pools, the sound objects and how a game request reaches a bank | system | Sound and music | The sound engine | The game-side layer between the play calls and the sound driver: the audio manager and its five controllers, the fixed bank pools each controller takes banks from, the sound and bank objects the driver works through, how each play, stop, volume, position and listener request is routed, the load ids, the file load thread, and the pause mask that pauses sounds by kind. | 0x00210AF0, 0x002105E0, 0x00212710, 0x0021E570, 0x00221D60, 0x00211840, 0x00212970, 0x00210FF0 |

## What the player sees

- Every sound effect, music track, battle voice and spoken line is loaded and played through one audio manager.
- At most 96 sound-effect blocks, 256 single sound banks, two music tracks, six battle-voice banks and four spoken
  lines can be loaded at one time.
- Sounds can be paused by kind, music apart from effects, and come back with a short fade when resumed.

## How it works

### The manager

`0x00210AF0` allocates the manager, `0x40` bytes, once and keeps it at `0x01FD36A0`; `0x00210B30` returns that pointer to
every caller. Its builder `0x002105E0` creates one controller per bank family:

| Manager offset | Controller | Built by | Bank class | Bank size | Pool |
|---|---|---|---|---|---:|
| `+0x00` | `MusicAudioController` | `0x00217FD0` | `MusicAudioBank` | `0x58` | 2 |
| `+0x08` | `SebAudioController` | `0x0021A9F0` | `SebAudioBank` | `0xA0` | 96 |
| `+0x10` | `SepAudioController` | `0x00219400` | `SepAudioBank` | `0x68` | 256 |
| `+0x18` | `StreamAudioController` | `0x0021CC10` | `StreamAudioBank` | `0x48` | 4 |
| `+0x20` | `ShoutAudioController` | `0x0021BDB0` | `ShoutAudioBank` | `0x68` | 6 |

The pool counts are immediate operands of the five builders. The bank families and their files are on
[Sound banks](sound-banks.md).

`0x002105E0` first sets `+0x28` to the `AudioCallback` vtable `0x00906A18`¹ and `+0x34`, a four-byte `Lay`
handle, to -1². It allocates each controller through `0x00210EC0`, `0xB8` bytes for music,
line and battle voice and `0xE0` for block and six-digit, and stores 0 for an allocation that fails³. It builds them in the order music, block, six-digit, battle voice,
line, then sets `+0x30` to -1 and zeroes `+0x38` and `+0x3C` with one 8-byte store⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002105FD` |
| ² | `0x007A59F0`, `0x00210605` |
| ³ | `0x0021061D`, `0x0021063D`, `0x0021065E`, `0x0021067F`, `0x002106A0` |
| ⁴ | `0x002106AF`, `0x002106B6` |

</details>

After the base each builder stores its class vtable and builds the pool at `+0x20` with its count:
`MusicAudioController` `0x00907970`¹, `SebAudioController` `0x00907DE0`², `ShoutAudioController`
`0x00907FF0`³ and `StreamAudioController` `0x00908200`⁴. The block controller's builder also
builds and creates a lock record at `+0xB8`⁵, as the six-digit one's
does (below); the music, battle-voice and line builders do not.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00217FEC` |
| ² | `0x0021AA11` |
| ³ | `0x0021BDCC` |
| ⁴ | `0x0021CC2C` |
| ⁵ | `0x005CC8A0`, `0x005CD0A0`, `0x0021AA2A`-`0x0021AA3D` |

</details>

### Controllers and the live list

Every controller starts from the base `0x00212710`, which installs the `AudioController` vtable `0x00906CD0` and an empty
EASTL list at `+0x08`. That list holds the controller's loaded banks, and every per-bank request walks it:

- `0x00212910` asks each bank to drop its finished sounds¹;
- `0x00212B80` stops the sound with one handle in each bank over 0.1 s²;
- `0x00212BD0`, `0x00212AE0`, `0x00212A90` and `0x00212B30` call bank vtable slot 0, 3, 4 or 5, the four pause groups below.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222050` |
| ² | `0x00222390` |

</details>

### Bank pools

Each controller owns a pool at `+0x20`: an EASTL vector of its bank objects and two EASTL sets of bank pointers. The
reserve step puts every bank in the first set, the free set¹. Taking a bank moves the set's first node to
the second set and rebuilds the bank in place: `0x0021C280` does this for battle voices and calls the
`ShoutAudioBank` builder `0x00224BF0` on it. Each pool is its own template instance:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00218990` |

</details>

| Bank class | Pool build, reserve, resize, insert, erase | Element copies, fill and destroy |
|---|---|---|
| `MusicAudioBank` | `0x00217E10`, `0x00218990`, `0x00218E80`, `0x00218380`, `0x00218880` | `0x00217BA0`, `0x00217C30`, `0x00217CC0`, `0x00217D70`, `0x00218100` |
| `SepAudioBank` | `0x00219300`, `0x00219B20`, `0x00219CA0`, `0x002196A0`, `0x00219A70` | `0x00218F40`, `0x00219000`, `0x002190B0`, `0x00219170`, `0x00219240` |
| `SebAudioBank` | `0x0021A820`, `0x0021B160`, `0x0021B350`, `0x0021AC90`, `0x0021B030` | `0x0021A340`, `0x0021A4E0`, `0x0021A5A0`, `0x0021A670`, `0x0021A750` |
| `ShoutAudioBank` | `0x0021BCB0`, `0x0021C450`, `0x0021C4F0`, `0x0021BFD0`, `0x0021C330` | `0x0021B8F0`, `0x0021B9B0`, `0x0021BA60`, `0x0021BB20`, `0x0021BBF0`, `0x0021BE80` |
| `StreamAudioBank` | `0x0021CB10`, `0x0021D440`, `0x0021D580`, `0x0021CE30`, `0x0021D330` | `0x0021C8D0`, `0x0021C960`, `0x0021C9F0`, `0x0021CA90`, `0x0021CCE0` |

Every bank class starts from `AudioBank`: `0x00221780` builds it with a family number at `+0x34` and an empty sound
list at `+0x08`. `0x00217F10` copies one, appending its list through `0x00217B10`, and the element copies assign one
list to another through `0x002181A0`. The class builders are `0x002226A0` (music, family 1), `0x002235F0` (block, 2),
`0x00222CB0` (six-digit, 4), `0x00225160` (spoken line, 6) and `0x00224BF0` (battle voice, 8). The block bank's destructor
`0x00223730` frees its slot map at `+0x58` through `0x002236B0`.

After `0x00221780` the six-digit builder stores the vtable `0x00907B48`, -1 in the qword `+0x38`, 0 in the qwords `+0x50`
and `+0x60` and 2 in the dword `+0x58`¹. The battle-voice builder stores `0x00907F90`, -1 in the
qwords `+0x38` and `+0x40` and 0 in `+0x48` and `+0x50`, the two language copies². The
spoken-line builder stores `0x009081A0`, -1 in the qword `+0x38` and 0 in the qword `+0x40`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222CC3`-`0x00222CE2` |
| ² | `0x00224C03`-`0x00224C22` |
| ³ | `0x00225173`-`0x00225188` |

</details>

### The object manager

`0x002216B0` builds the object manager, `0x8D8` bytes at `0x01FD4138`, from the sound start-up `0x00210760` with 1,024 bank
objects and 1,024 sound objects¹; `0x00221710` returns it. Its constructor `0x0021E570` lays out five pools of
the same vector-and-sets shape:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0021088E` |

</details>

| Offset | Holds | Element | Count | Taken by |
|---|---|---|---:|---|
| `+0x008` | `AudioSeadObjectBank` | `0x30` | 1,024 | `0x00220CE0`, under the lock at `+0x300` |
| `+0x0A0` | `AudioSeadObjectSound` | `0x30` | 1,024 | `0x00220D30` |
| `+0x138` | slot nodes of block banks | 10 bytes | 2,048 | `0x00220CD0` |
| `+0x1D0` | `MemoryStreamingReader` | `0x28` | 32 | `0x00220D40`, under the lock at `+0x350` |
| `+0x268` | `MusicStreamingReader` | `0x218` | 5 | `0x00220C70`, under the lock at `+0x378` |

`0x0021E570(obj, banks, sounds)` also sets the vtable `0x00908830`¹, builds four lock records at `+0x300`,
`+0x328`, `+0x350` and `+0x378`² and creates each one³. It leaves an
empty tree at `+0x3A0`, its anchor at `+0x3A8` pointing at itself, the count `+0x3C8` at 0 and its allocator at
`+0x3D0` holding the vtable `0x00902720`⁴, which `0x00220760` empties again⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0021E5A4` |
| ² | `0x005CC8A0` |
| ³ | `0x005CD0A0`, `0x0021E6A7`-`0x0021E6BF` |
| ⁴ | `0x0021E650`-`0x0021E686` |
| ⁵ | `0x0021E6E5` |

</details>

It reserves the bank-object pool for `banks` and the sound-object pool for `sounds`¹, each
raised to 1 when it is 0 or below², and zeroes the 256 entries of both resume arrays³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00220E80`, `0x00220F20` |
| ² | `0x0021E691`-`0x0021E6A1` |
| ³ | `0x0021E700`-`0x0021E716` |

</details>

The resume table of [Music](music.md) follows at `+0x3D8` and `+0x7D8`. Each pool's template code:

| Pool | Build | Insert, erase | Element copies and destroy |
|---|---|---|---|
| bank objects | `0x0021E190` | `0x0021F440`, `0x00220860` | `0x0021D990`, `0x0021DD40`, `0x0021E020` |
| sound objects | `0x0021E280` | `0x0021F790`, `0x00220960` | `0x0021DA50`, `0x0021DAD0`, `0x0021DDD0`, `0x0021DEE0` |
| slot nodes | `0x0021E090` | `0x0021F130`, `0x002207E0` | `0x0021E730`, `0x0021EBC0` |
| memory readers | `0x0021E370` | `0x0021FB20`, `0x00220A00` | `0x0021DA00`, `0x0021DE80` |
| music readers | `0x0021E470`, reserve `0x00221060`, resize `0x002215D0` | `0x0021FEF0`, `0x00220AE0` | `0x0021DB50`, `0x0021DBE0`, `0x0021DC60`, `0x0021DF70` |

### Bank objects and sound objects

A bank keeps its driver bank object at `+0x20`. `0x00221D10` returns it, taking one from the pool on first use, and
`0x00221C70` does the same and passes it to the driver with a sound object and its slot¹. A sound object
is the game's handle on one driver `Sound`, kept in the bank's sound list:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A87C0` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x00221D60` takes a sound object and appends it to the bank's list. When the pool is empty it first sweeps finished sounds from every bank of the block, six-digit and battle-voice controllers and tries once more. A second miss still appends a `0x18`-byte node holding 0 and returns 0. | `0x00220D30`<br>`0x00210A60`<br>`0x00221DAC`-`0x00221DE4` |
| 2 | `0x00221E60`, `0x00221ED0` and `0x00221F40` find a bank's sound by slot `+0x14`, handle `+0x18` or id `+0x24`. `0x00221E00` sweeps, then returns the sound for a slot or takes a new one. |   |
| 3 | `0x00222050` sweeps the bank's list and the pending list at `0x01FD4140`; `0x00222280` returns each sound in state 0 or 2 to the pool. | `0x00221210` |
| 4 | `0x00222080` and `0x002225B0` stop every sound of a bank, over 0.1 s or `frames / 60` s, and park them on the pending list until they finish; `0x00222410` stops only the sounds with one id over 0.1 s. |   |

All three stop a sound with the driver call `0x007A84A0(sound + 0x08, seconds, -1)`¹, the seconds being 0.1² or, in `0x002225B0`, `(float)frames / 60.0`³.
`0x00222410` picks its sounds by `0x00225690`, the id `+0x24`⁴, and leaves them in the bank's list.
`0x00222080` and `0x002225B0` take each pending node, `0x18` bytes, from the pending list's allocator `0x01FD4150` and
append it at the list's tail `0x01FD4148`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002220CF`, `0x002225FF`, `0x0022245B` |
| ² | `0x008C5F6C` |
| ³ | `0x002225E1`-`0x002225E8` |
| ⁴ | `0x00222447`-`0x0022244E` |
| ⁵ | `0x002220D4`-`0x00222110` |

</details>

Afterwards they free every node of the bank's own list through the allocator at bank `+0x18` and leave that list empty¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222129`-`0x0022215B`, `0x00222659`-`0x0022268B` |

</details>

`0x002256B0` resets a sound object to slot -1, volume `0x7F`, pan `0x40` and state 2. `0x002255B0` and `0x00225CC0` store a
bank object's two data pointers and a memory reader's data and size. The reset's first store is one qword of -1 at
`+0x14`, which covers the slot and the handle `+0x18`; it also sets the id `+0x24` to -1, the dword `+0x28` to 0 and
the state `+0x10` to 2¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002256B0`-`0x002256D4` |

</details>

### Bank methods

Every bank class answers the same requests through its own methods:

| Class | Methods |
|---|---|
| `MusicAudioBank` | play `0x002228A0`, is playing `0x00222A20` (driver state 2), keep the position `0x00222A40`, stop with a fade `0x00222A80`, music version `0x00222AD0`, volume `0x00222B20`, volume over frames `0x00222B70` |
| `SepAudioBank` | start `0x00223190` through `0x00223030` and `0x00223160`, stop `0x00223300`, volume `0x00223410`, pan `0x00223060`; every sound's pan `0x00222490` and volume `0x002224F0` |
| `SebAudioBank` | start `0x00224570` through `0x00223EB0` and `0x00224540`, stop `0x00224870`, position `0x00224890`, volume `0x002249D0` |
| `ShoutAudioBank` | language `0x00224C40`, keep one language's data `0x00224DC0`, play at a point `0x00224E40` (kind 9), play `0x00224F10` (kind 8), stop `0x00225000`, release `0x00225030` |
| `StreamAudioBank` | open `0x002251B0`, play or resume `0x002252C0` (kind 6), pan `0x00225280`, is playing `0x002253D0`, volume `0x00225400` |

`0x00224890(bank, handle, position)` takes a handle of 0 as a fault: it writes to address 0¹.
`0x0021B720` hands it the handle for each bank until one answers 1, so with no bank it returns 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00224899`, `0x002248EC` |

</details>

`0x00224540` is a forwarder: it leaves its first four arguments in their registers, copies its fifth, a
dword, into the fifth place, and adds a zero byte as the sixth argument and a null qword as the seventh
before it calls `0x00224570`¹. It returns what `0x00224570` returns.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00224544`-`0x0022455A` |

</details>

The kind is stored at sound `+0x2C`¹. For a six-digit or block bank, `0x00222170` answers whether a handle,
or with 0 any sound, still plays, that is whether its state is not 2²; `0x0021B2F0` asks it of
every bank of one controller.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002256E0` |
| ² | `0x002221B4`-`0x002221BC` |

</details>

When the driver refuses to start a battle voice, `0x00224F10` only sets the sound's state to 2¹:
the call still gives a handle, the sound counts as not playing, and the next sweep takes it off the list. The stop
`0x00225000` answers 1 whenever it finds the sound, whatever the driver says².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00224FBC`-`0x00224FC8` |
| ² | `0x0022501E`-`0x00225023` |

</details>

A battle-voice bank holds both language copies, at `+0x50` (language 0) and `+0x48`, and `0x00224C40` loads the chosen
one into its driver bank. `0x00225030(bank, language)` releases the driver bank and keeps fresh copies of the other
language, or of both for -1. A music bank's reader opens its file and keeps its name through `0x00225C40`.

`0x00224C40` loads a copy when none is loaded yet or when the language differs from the last one asked, kept at bank
`+0x60`¹. For a new language it first posts a stop of the old bank's sounds². It
does not look at the load's answer, so a failed load is not tried again until the language changes.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00224C7F`-`0x00224CDD` |
| ² | `0x007A8FE0` |

</details>

`0x002DF050(id)` releases a six-digit bank through `0x00219F40` of the controller at manager `+0x10` and ignores a
negative id; `0x002DF060()` passes -1, which releases every bank¹. For -1 `0x00219F40`
calls the controller's slot `+0x18`, `0x00219C40`, for every bank in the list and then frees all the list's entries². For any other id it makes that call for the first bank whose dword `+0x38` is the id and
removes and frees its entry; an id that no bank has changes nothing³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DF050`-`0x002DF063`, `0x00210C30` |
| ² | `0x00219F4D`-`0x00219FAF` |
| ³ | `0x00219FC3`-`0x0021A027` |

</details>

`0x00219C40` lowers the bank's count `+0x58`, which starts at 2, and only at 0 releases the bank's resources and gives
it back to the pool¹. The other step comes from the bank's load: `0x00222F20` calls the same slot
when the load is done². A bank released while it is still loading therefore lives until its
load ends.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00219C61`-`0x00219C7A` |
| ² | `0x00222FA5`-`0x00222FCD` |

</details>

`0x00224DC0(bank, a, b, data, size, language, load index)` stores the load index at `+0x28`, a at `+0x3C` and b at
`+0x40`, and sets the state `+0x30` to 2¹. It takes a buffer of the size from `0x00221770` and
copies the data into it²; for language 0 the buffer goes to `+0x50` and the size to `+0x5C`, otherwise to
`+0x48` and `+0x58`³. It ends in a jump to `0x00212A70` with the load index⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00224DDE`-`0x00224DE8` |
| ² | `0x00861EBA` |
| ³ | `0x00224DEF`-`0x00224E16` |
| ⁴ | `0x00224E1B`-`0x00224E2D` |

</details>

`0x00225C40(reader, name)` allocates `0x50` bytes with `0x00584740`, builds them with `0x00597A20` and keeps the object at
reader `+0x210`, 0 when the allocation fails; it then stores 2 in the object's byte `+0x38` with no test for 0, and
copies the name, its terminator included, to reader `+0x10`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00225C72`-`0x00225CAD` |

</details>

### How a request reaches a bank

The play calls of [Sound effects](sound-effects.md) reach the manager through one-line forwarders, each of which
fetches the manager with `0x00210B30` and calls one method:

| Forwarder | Manager method | Goes to | Does | Caller |
|---|---|---|---|---|
| `0x001DBE00` | `0x00210BE0` | block `0x0021B200` or six-digit `0x00219BC0` | plays a placed sound with a new handle | `0x002DEFA0` |
| `0x001DBED0` | `0x00210CD0` | block, then six-digit `0x0021B720` | moves a playing sound (`0x007A77F0`) | `0x002DF120` |
| `0x001DBFA0` | `0x00210E10` | block `0x0021B870`, then six-digit `0x0021A2C0` | sets a volume over frames | `0x002DF1A0`, `0x002DF1E0` |
| `0x001DC000` | `0x00210F60` | the spatial layer | posts `Lay` action 1 with a position and a target | `0x002DF2C0` |
| `0x001DC390` | `0x00211340` | the spatial layer | posts `Lay` action 2, the listener ([Spatial sound](spatial-sound.md)) | `0x002DF560` |
| `0x001DC040` | `0x002110C0` | the mixer | posts driver action `0x2E` for parameter 0 with two values over 127 | `0x002DE360` |
| `0x001DC090` | `0x00211140` | the mixer | posts action `0x2E` for parameter 7 at `volume / 127` over `frames / 60` s | `0x002DF410` |
| `0x001DC190` | `0x00211200` | battle voice `0x0021C760` | plays a battle-voice line at a point | `0x002DF460` |
| `0x001DC1E0` | `0x00211210` | battle voice `0x0021C7E0` | plays a battle-voice line | `0x002DF4D0` |
| `0x001DC2E0` | `0x00211270` | spoken line `0x0021D770` | opens a line's stream | `0x002DF660` |
| `0x001DC280` | `0x00211230` | spoken line `0x0021D6B0` | plays a line at a pan and volume | `0x002DF680` |
| `0x001DC2C0` | `0x00211260` | spoken line `0x0021D700` | answers whether a line still plays | `0x003E9A10` |
| `0x001DC330` | `0x00211280` | spoken line `0x0021D840`, then battle voice `0x0021C870` | stops | `0x002DF690`, `0x003A0E80` |
| `0x001DC240` | `0x00211220` | spoken line `0x0021D640` | pans a line | `0x002DF610` |
| `0x001DC350` | `0x002112C0` | spoken line `0x0021D920` | sets a line's volume | `0x002DF6A0` |
| `0x001DBB00` | `0x002112D0` | category volume | sets a category to 1.0 or 0 at once (action 3) | `0x001D1660` |
| `0x001DBE60` | `0x00210C40` | six-digit `0x0021A040` | loads a six-digit bank | `0x002DF070` |
| `0x001DBE90` | `0x00210C50` | with a handle, every block and six-digit bank (`0x00212B80`); by id, block `0x0021B640` or six-digit `0x0021A100` | stops | `0x002DF0F0`, `0x002DEE70` |

A spoken line has four banks. When all four are taken, `0x0021D4E0` stops the one that was opened first, whatever it is
playing, and puts it back among the free ones, where `0x0021D3D0` takes it for the new line; no priority is compared¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0021D3EE`-`0x0021D400`, `0x0021D50B`-`0x0021D556` |

</details>

`0x0021D700(id)` answers from the game's own list: 1 when a bank with that id, or any bank for the id 0, has a sound in
slot 0 whose state is not 2¹. It does not ask the driver.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0021D724`-`0x0021D757`, `0x002253D0`-`0x002253F2` |

</details>

A request that two families can own asks the block controller first and the six-digit one only when no block bank
takes it¹. The six-digit stop `0x0021A100` stops every sound of
the bank with that id, of every bank for -1 and -3, and runs bank slot 1 on every bank for -4². `0x00210710`, called by both starts, runs bank slot 6 over every six-digit bank and,
when no bank answered, over every block bank (`0x0021B0D0`, slot 2 of both controllers' vtables `0x00907BA8` and
`0x00907DE0`); the block bank's slot 6 is `0x002238F0`, the one-at-a-time fade of flag bit `0x40`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00210CD0`, `0x00210E10` |
| ² | `0x00223300` |

</details>

`0x00210E10(manager, flag, handle, v, frames, volume)` masks the volume with `0x7F` and, when the flag is 0, sets bit
`0x80000000` of v¹. With frames not 0 it asks the block controller `+0x08` through
`0x0021B870(handle, v, frames, volume)` and, on an answer of 0, the six-digit one `+0x10` through `0x0021A2C0`. With
frames 0 it asks `0x0021B790(handle, v, volume)` and then `0x0021A1E0` the same way². `0x002112C0`
masks its volume argument with `0x7F` and jumps to `0x0021D920` on the line controller, manager `+0x18`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00210E35`-`0x00210E43` |
| ² | `0x00210E46`-`0x00210E93` |
| ³ | `0x002112C0`-`0x002112C8` |

</details>

`0x001DBF00(flag, handle, v, volume)` is the forwarder for a volume set at once, called by `0x002DF150`, `0x002DF1A0` and
`0x002DF1E0`. It fetches the manager and calls `0x00210D20`, which treats the volume and v as `0x00210E10` does and asks
`0x0021B790` and then, on an answer of 0, `0x0021A1E0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001DBF1E`-`0x001DBF32`, `0x00210D34`-`0x00210D71` |

</details>

`0x0021B790` and `0x0021A1E0` ask each bank in their controller's list until one answers 1, and answer 0 when none does¹. A bank looks for the sound with the handle. For a handle of 0 a block
bank² looks for the sound in slot v, and a six-digit bank³ whose id `+0x38` is v sets the
volume of all its sounds and answers 1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0021B7AA`-`0x0021B7FD`, `0x0021A1FA`-`0x0021A24D` |
| ² | `0x00224900` |
| ³ | `0x00223320` |
| ⁴ | `0x0022490D`-`0x00224920`, `0x00223364`-`0x00223374` |

</details>

A sound that is missing or whose state `+0x10` is 0 makes the bank answer 0¹. For any other `0x002257E0` holds the volume to 0 to 127, keeps it at the sound's `+0x1C` and
passes `volume / 127` to the driver².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00224923`-`0x00224932`, `0x00223339`-`0x00223348` |
| ² | `0x002257E0`-`0x00225827` |

</details>

The constructor `0x00219400` of the controller with vtable `0x00907BA8` runs the base `0x00212710`, stores
the vtable, calls `0x00219300(object + 0x20, 0x100)`, and then calls `0x005CC8A0` and `0x005CD0A0`, each with
the address of the object's `+0xB8`; it returns the object¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0021941B`-`0x00219453` |

</details>

### Load ids

A load is tracked by an id in the 128-entry table `0x01FD36C0`, eight bytes per entry: the id and a count:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x002129F0(out, count)` asks `0x00212970` for an entry. It takes the next id from `0x01FD36B0`, 1 to `0x7FFFFFFF` and then 1 again, writes it to out and stores it in the first free entry from the rotating cursor `0x01E027D0`. With no free entry out is 0. |   |
| 2 | `0x00212A70(index)` frees the entry, for example once a battle-voice bank's data is in; an index of 128 or more is ignored. | `0x00224DC0` |
| 3 | `0x00212A10(id)` answers the entry's index plus one while id is pending and 0 once it is done. Id 0 answers the highest pending entry plus one. A negative id answers 0 even while loads are pending. | `0x00212A56`-`0x00212A5F` |

`0x002DEE90(id)` is that query through `0x00210AE0`. With -1 it calls `0x00212A10(-1)` once, gets 0 and returns without
waiting.

`0x00212970` writes the entry's id and count¹, moves the cursor to the next entry, back to
`0x01FD36C0` after the last one², and returns the entry's index. With every entry taken it returns -1
once the walk is back at the cursor³; the id counter has already moved on, and `0x002129F0` writes 0 to
out⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002129CD`, `0x002129D3` |
| ² | `0x002129E7` |
| ³ | `0x002129C6` |
| ⁴ | `0x00212A02` |

</details>

### The file load thread

The `AudioFileLoadManager` object, `0x158` bytes at `0x01FD36A8`, reads bank files on its own thread:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x00211840` builds it with 1,024 request records of `0x128` bytes, and `0x00212130` starts the thread named `AudioFileLoadManager`. | `0x002116B0` |
| 2 | `0x002120E0` takes a free record and `0x002121C0` queues it, or runs it at once. |   |
| 3 | The thread `0x00212600` takes the request at the tail of the queue, the one queued first: `0x002121C0` links each new request in front of the first. It sleeps 1 ms when there is no request. | `0x00212207`-`0x0021223A` |
| 4 | `0x00212050` runs it: kind 1 reads the whole file named at `+0x20` into a new buffer, then the record's callback runs and the record goes back to the free set. | `0x00212260` |
| 5 | A bank's callback `0x00222200` calls bank slot 8 when the bank is still loading (`+0x30` = 1). Otherwise it cancels the bank's other queued requests and releases the bank. | `0x00212300` |

The request vector's own code is `0x002123E0`, `0x00211BC0`, `0x00211530`, `0x00211600`, `0x00211480` and `0x002113D0`, and
`0x002118E0`, `0x00211A60` and `0x00211AC0` tear it down.

`0x00211840` lays the object out in this order¹: the thread record at `+0x08` zeroed², the byte `+0x20` = 0, the vtable `0x00906C80`, a lock record at `+0x30`³, an empty two-way
list at `+0x58` (both links point at `+0x58`; its allocator at `+0x68` holds the vtable `0x00902720`, `0x001EDF00`), the
1,024 records at `+0x70` (`0x002116B0(obj + 0x70, 0x400, 0)`), a second lock record at `+0x130`⁴, and
then `0x00212130(obj)`. It returns the object⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0021185B`-`0x002118C5` |
| ² | `0x005CC900` |
| ³ | `0x005CC8A0` |
| ⁴ | `0x005CC8A0` |
| ⁵ | `0x002118CB` |

</details>

`0x00212130` calls `0x002218D0` on the list at `+0x58` and creates the two lock records (`0x005CD0A0` on `+0x30` and
`+0x130`). It fills a thread description on the stack through `0x005CC8C0` with the entry `0x002125F0`, a jump to
`0x00212600`: `0x10000` at `+0x08`, the object at `+0x10`, 0 at `+0x18` and the name text `0x00906C88` at `+0x20`. It sets
the object's byte `+0x28`, starts the thread record `+0x08` with `0x005CD1E0` and sets the byte `+0x20`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0021213D`-`0x002121AA` |

</details>

`0x00212050(manager, record)` calls `0x0017D940(0)` before the read and `0x0017D960(0)` after it¹.
The kind is the record's dword `+0x00`; the callback is the qword `+0x08`, called with the qword `+0x10` and the
record when it is not null². The record goes back through `0x002124C0` on the set at manager
`+0x70`, between `0x005CD4F0` and `0x005CD820` on the lock `+0x130`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00212071`, `0x00212088` |
| ² | `0x0021208D`-`0x0021209D` |
| ³ | `0x0021209F`-`0x002120C4` |

</details>

`0x00212260` opens the file with `0x00597970(local, name, 1)`. The length is `[local + 0x1C] - [local + 0x18]`; with
`+0x1C` at -1, or a length of 0 or below, nothing is read¹. Otherwise it takes `length + 1`
bytes from `0x00221770`, reads the length into them with `0x0059F4A0`, puts a 0 byte after them and stores the buffer
through the pointer at record `+0x120`². It ends with `0x0059BD40` and `0x00598100` on the local³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00212289`-`0x0021229E` |
| ² | `0x002122A0`-`0x002122C9` |
| ³ | `0x002122CC`-`0x002122DC` |

</details>

In the callback `0x00222200(bank, record)` the manager given to `0x00212300` is the one `0x002125E0` returns, the qword at
`0x01FD36A8`, and the release is bank slot 2¹. The instruction after the release stores the dword
0 to address 0². The loading path leaves through a jump to slot 8 and does not reach that store³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00222235`-`0x0022224E` |
| ² | `0x00222251` |
| ³ | `0x00222267`-`0x00222277` |

</details>

`0x00212300` unlinks each of the bank's other requests, but gives back the wrong record: it has already stepped to the
next node¹ when it reads the record to return². The removed request's record stays marked as
in use, and the next request's record counts as free while it is still queued.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00212353` |
| ² | `0x0021237F` |

</details>

### Pausing by kind

`0x002DF370(mask, on, force)` keeps the paused kinds at `0x0215EFD8` and passes a change to `0x00210FF0`
(through `0x001DBA90`), which stores the mask at manager `+0x3C` and the switch at `+0x38`:

| Mask bit | Pauses |
|---|---|
| `0x01` | music banks, bank slot 0 |
| `0x02` | every block and six-digit bank, slot 0 |
| `0x04` | every spoken line and battle-voice bank, slot 0 |
| `0x08`, `0x10`, `0x20` | without `0x02`: block and six-digit banks' slots 3, 4 and 5 |

Slot 0 of the other classes, `0x00222550`, runs slot 9 on each sound, `0x00222340`: pause¹ or resume with a
0.1 s fade². The music bank's slot 0, `0x00222C00`, does the same with 0.1 s both ways. The block bank's
slot 9, `0x00223F40`, never pauses slots 2 and `0x59` of block 0. `0x00229AB0(on)` pauses or resumes all six bits: it
jumps to `0x002DF370(0x3F, 1, 1)` for a pause and `0x002DF370(0x3F, 0, 0)` for a resume³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A8590` |
| ² | `0x007A7A20` |
| ³ | `0x00229AB0`-`0x00229ACB` |

</details>

`0x00224B30` pauses a new block sound at once when the switch is on, the game mode `0x00229EA0` is 5 or 6¹
and the bank is not block 0. `0x02` pauses it; `0x08`, `0x10` and `0x20` pause it by its slot's flag byte (copy `+9`):

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002287A0` |

</details>

| Bit | Function | Pauses when |
|---|---|---|
| `0x08` | `0x00224290` | flag bit `0x1` set and bits `0x8`, `0x20` and `0x40` clear |
| `0x10` | `0x002240B0` | flags `0x69` all clear |
| `0x20` | `0x00224470` | flag bit `0x1` clear and the sound id over 1,000 is 150 |

The id test reads sound `+0x24`, which a block sound holds with bit `0x80000000` set¹. Divided by 1,000
as a signed number² it is never 150, so bit `0x20` pauses no new block sound, and the id test
of bits `0x08` and `0x10` never excludes one.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002245ED`, `0x00224789` |
| ² | `0x00224493`-`0x002244A5` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

The sound object, `AudioSeadObjectSound`, `0x30` bytes, in the object manager's pool at `+0x0A0`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | vtable | `AudioSeadObjectSound` |
| `+0x08` | `void*` | sound | the driver `Sound` the play, stop and ramp calls act on |
| `+0x10` | `i32` | state | 1 once started, 2 when the start fails; `0x00222280` returns states 0 and 2 to the pool |
| `+0x14` | `i32` | slot | the block slot, or 0 for a line (`0x002257D0`) |
| `+0x18` | `i32` | handle | the play handle (`0x00225580`) |
| `+0x1C` | `i32` | volume | 0-127 |
| `+0x20` | `i32` | pan | the pan byte (`0x002256F0`) |
| `+0x24` | `i32` | id | the sound id (`0x002257C0`) |
| `+0x2C` | `i32` | kind | 2 and 3 a block-bank sound, 3 when `0x00224570` has a non-zero sixth and a non-null seventh argument (`0x002247E3`, `0x002247C3`), 4 and 5 a six-digit sound, 5 when the byte `0x00223190` tests at `0x00223245` is not 0, the branch that calls `0x00221940` (`0x00223273`, `0x00223254`), 6 line, 8 battle voice, 9 placed battle voice (`0x002256E0`) |

The manager, `0x40` bytes, kept at `0x01FD36A0`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `MusicAudioController*` | music | |
| `+0x08` | `SebAudioController*` | block | |
| `+0x10` | `SepAudioController*` | sixDigit | |
| `+0x18` | `StreamAudioController*` | line | |
| `+0x20` | `ShoutAudioController*` | battleVoice | |
| `+0x28` | `void*` | callback | the `AudioCallback` vtable the driver reports to |
| `+0x30` | `i32` | musicVersion | -1 when built; 0-2 from the Config option ([Music](music.md)) |
| `+0x34` | `i32` | lay | a four-byte `Lay` handle, -1 when built (`0x007A59F0`, `0x00210605`) |
| `+0x38` | `u32` | pauseOn | the last pause switch; 0 when built (`0x002106B6`) |
| `+0x3C` | `u32` | pauseMask | the paused kinds; 0 when built (`0x002106B6`) |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

The pending list at `0x01FD4140` is a two-way list with its own head node: `+0x00` the first node, `+0x08` the last,
then its allocator at `0x01FD4150`, which holds the vtable `0x00902720`: `0x001601C0` hands the text "EASTL list" to
`0x001EDF00`¹, which stores only the vtable and never reads that text².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001601E2` |
| ² | `0x001EDF00`-`0x001EDF0D` |

</details>

Each node holds the next node, the previous node
and the sound object (`+0x10`), `0x18` bytes. `0x00222080` and `0x002225B0` put each stopped sound at the end¹; `0x00222280`, the sweep, unlinks a node through the list address it
is given².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002220D4`-`0x00222110`, `0x00222604`-`0x00222640` |
| ² | `0x002222EF`-`0x00222318` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01FD4148` | `void*` | 0 | the pending list's last node, the head node itself when the list is empty | `0x001601C0`, the head (`0x001601DB`, `0x001601FC`); `0x00222080` (`0x00222110`); `0x002225B0` (`0x00222640`); `0x00222280` when it unlinks the last node (`0x00222307`), through the address `0x00221E00` (`0x00221E1D`) and `0x00222050` (`0x0022205F`) pass | `0x00222080` (`0x002220FB`, `0x00222106`); `0x002225B0` (`0x0022262B`, `0x00222636`); `0x00222280` (`0x002222F2`), the same way |
| `0x0215EFDC` | `i32` | 0 | a running number given to each spoken-line stream as it opens: `0x002DF660` passes it through `0x001DC2E0`, `0x00211270` and `0x0021D770` to the stream bank's open `0x002251B0`, which keeps it at the bank's `+0x3C` (`0x002251F7`), and adds 1 (`0x002DF660`-`0x002DF673`) | `0x002DF660` (`0x002DF673`) | `0x002DF660` (`0x002DF660`), from `0x003B9136`, `0x003E9CEC` and `0x003EAE9B` |

No other instruction reaches these two. The list's address is taken by `0x001601C0`, `0x00221E00`, `0x00222050`, `0x00222080`,
`0x002225B0` and `0x008A80F0`, which frees its nodes at exit.

</details>

## Modding notes

- The pool counts are the second argument to each pool builder in `0x00217FD0`, `0x0021A9F0`, `0x00219400`, `0x0021BDB0` and
  `0x0021CC10`; the bank vector is sized once from it.
- A script or map that needs more than 96 sound-effect blocks loaded at once runs out of `SebAudioBank` objects.
- Waiting on load id -1 does not wait; wait on a bank's own id.

## Related

- [Sound effects](sound-effects.md) - the play calls in front of the manager.
- [Sound banks](sound-banks.md) - the bank families and their files.
- [Sound engine](sound-engine.md) - the driver behind the bank and sound objects.
- [Music](music.md) - the music bank's version and resume table.
- [Voices](voices.md) - the spoken-line streams.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 1 call with 1 other topic</summary>

**Application** (explained on [game application](../Engine-Core/game-application.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00584740`](../Compiler-And-C-Runtime/memory-and-allocation.md) (on memory and allocation) | is called by | [`0x001A98B0`](../World-Areas-And-Travel/map-art.md) (on map art) |

</details>
