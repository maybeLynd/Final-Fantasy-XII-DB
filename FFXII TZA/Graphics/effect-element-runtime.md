[Home](../../README.md) / [Graphics](README.md) / Effect element runtime

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Effect element runtime: instances, emitters and elements, the per-step update, birth, release, child spawns and timeline tracks | system | Graphics | Visual effects / Effect Elements And Drawing | How a parsed effect runs: the 0x3B0-byte effect instance and its kind list, the emitters an instance keeps and the elements each emitter owns, the update pass that runs once per simulation step, birth, the base update and type tail, the cull test that releases an element, child emitters, the 0x700 path objects, timeline tracks and the method tables. | 0x0024B270, 0x020910F0, 0x02F97348, 0x02EBEF88, 0x0024ED80, 0x00258D70, 0x0024B9B0, 0x003A7050, 0x003A8390, 0x0043EF40, 0x00441B30, 0x002F3BC0, 0x002F2D60, 0x002F3910, 0x002F2530, 0x002F4020, 0x005004C0, 0x002F31C0, 0x005002E0, 0x003A8950, 0x003A8AE0, 0x003A4290, 0x003A2B20 |

## What the player sees

A spell effect is a crowd of small pieces: sparks, streaks, sprites, rings, meshes, lights. Each
piece is an element. Elements are born in bursts at set intervals, move and change colour as their
authored tracks say, spawn further pieces while they live or as they die, and disappear when their
lifetime runs out or they leave their visibility window.

The effect file holds the recipes. When an effect starts, the game copies a template into a live effect, which keeps a
list of emitters; each emitter takes one emitter record and one element definition from the file's parsed data and
keeps the pieces it gives birth to on its own list.

## How it works

### Instances, emitters and elements

The parsed data lives in an effect context, which is on the
[resource ownership](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md) page; its
records are on [effect files](effect-files-efx-efb.md). Running it takes three levels:

- An effect instance, `0x3B0` bytes made by `0x0024B270(template)` from a template. A null template returns 0
 ¹; otherwise the block from `0x0036A100(0x3B0)`, which is not tested for 0, takes a copy of all `0x3B0`
  template bytes².
- Its byte `+0` is its kind; it is linked at the head of `0x020910F0[kind]` through `+0x348` / `+0x350`, stamped with
  `0x00181DD0()` at `+0x3A8` (a 16-bit store), and made current³.
- Making it current there sets `0x02F97348`, `0x02EBEF98` (`+0x120`), `0x02EBEFB0` (`+0x130`) and `0x02EBEF88`
  (`+0x1B8`), and clears the `+0x120` pair⁴, the player block⁵ and the emitter
  block⁶. It leaves `0x02F97340` and the context's table globals to `0x0024ED80`, and returns the
  instance⁷.
- An emitter, on the list whose block is the instance's `+0x1B8` (first node at `+8`, next at
  node `+8`). Its `+0x100` is an `0x800` emitter record and its `+0x108` an `0xA00` element
  definition.
- An element, on its emitter's active list (head `+0x118`, tail `+0x128`, element links `+0x28`
  back and `+0x30` forward) or free list `+0x120`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024B279` |
| ² | `0x0024B286`-`0x0024B308` |
| ³ | `0x0024B270`-`0x0024B385` |
| ⁴ | `0x003A8000` |
| ⁵ | `0x003A72A0` |
| ⁶ | `0x003A8900` |
| ⁷ | `0x0024B391` |

</details>

### Making an instance current

`0x0024ED80(instance)` publishes the instance at `0x02F97348` and its context (`+0x340`) at
`0x02F97340`, then the context's record tables and the instance's lists: `0x02EBEF70` = context
`+0x18` (the `0xB00` record store), `0x02EBEFA8` = `+0x38`, `0x02EBEFA0` = `+0x840`, `0x02EBEF90` = `+0x848`
(emitter records), `0x02EBEF78` = `+0x850` (definitions), `0x02EBEF98` = instance `+0x120`, `0x02EBEFB0` =
`+0x130` and `0x02EBEF88` = `+0x1B8`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024ED80`-`0x0024EDFF` |

</details>

`0x0024D050` does the same for every instance in turn. It walks the ten list heads from `0x020910F0` up to
`0x02091140` and each list through `+0x348`; for each instance it stores the same ten pointers itself¹, calls `0x0024FCF0(instance)` and then `0x003A7420()`, and reads the instance's
`+0x348` only after the two calls².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024D080`-`0x0024D0FB` |
| ² | `0x0024D102`-`0x0024D116` |

</details>

It then tail-jumps to `0x0024FCF0`¹, which publishes the instance's draw state:
byte `+3` at `0x02096800`, the scale `+0x320` times `+0x39C`² with w 1.0 at `0x02096810`, `+0x310` at
`0x02096820` (zero when `+0x378` has bit `0x800`), `+0x300` at `0x02096830`, `+0x330` at `0x02096840` and the depth
offset `+0x338` at `0x02AEE7F4` (`0x0024FD05`-`0x0024FD86`; [menu effects](menu-effects.md)). All the code below
reads these globals.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024EDFF` |
| ² | `0x003A2B20` |

</details>

### The element pool

`0x0043F450(emitter, record, definition, …)` resets the emitter with `0x0043F210`, which frees its old
pool `+0x110` and clears its counters, lists and flags (byte `+0x138` keeps bits `0x3` set and bit `0x4`
clear). It then allocates one block of `+0x20` elements, the count from emitter-record word
`+0x2B2`, links them into the free list `+0x120` and stamps each with the definition's type.

`0x0043F210(emitter, byte)` also stores its second argument in the byte `+0x19`, zeroes the byte `+0x18`, the word
`+0x1A`, the dword `+0x1C` and the bytes `+0x139` and `+0x13B`, and leaves 0 at `+0x160`, 1.0 at `+0x164` and 0 at
`+0x168` and `+0x16C`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0043F23B`-`0x0043F29E` |

</details>

The element size depends on the type. `0x0043F450` handles the main range with `0x0036A230`; its
default arm passes the sub-range types to `0x004FF440`, which uses `0x0036A190` and returns 1 for a type
it does not know¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FF440` |

</details>

| Sub-range type | Element bytes |
|---|---|
| `0x42`, `0xA4`, `0xA7`, `0xAA` | `0x240` |
| `0xA6`, `0xA8`, `0xA9` | `0x260` |
| `0xAB` | `0x2B0` |
| `0xA3` | `0x2C0` |
| `0x70` | `0x310` |
| `0x6A` | `0x320` |
| `0x73` | `0x3B0` |
| `0x6B` | `0x3E0` |
| `0x72`, `0x74` | `0x400` |
| `0x71` | `0x440` |
| `0x68` | `0x4D0` |
| `0x69` | `0xAD0` |

`0x0036A230(size)` is `0x0036A1A0(size, 0)`¹; `0x0036A190` enters the same allocator with a second
argument of 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036A230`-`0x0036A232` |

</details>

### The update pass

In the field frame, each simulation step runs `0x00258D70` ([frame update
order](../Engine-Core/frame-update-order.md)). It calls `0x0024B9B0(0, kind)` for kind 2
when a map bank is loaded (`0x00258DC7` → `0x0026F9D0`), then for the kinds 3, 5, 6, 9, 1, 7 and 4 in
that order¹; the menu frame's `0x00258E40` runs kind 3 alone.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00258DCC`-`0x00258E0C` |

</details>

Around those calls `0x00258D70` runs under arena 8 (`0x0036C1D0(8, 10)` at `0x00258D82`, popped by `0x0036C140`
at `0x00258E16`). Before them it steps the loaded-file queue `0x003B25D0` and the battle effect slots
`0x002FCF00` ([effect file loading](effect-file-loading.md)), then `0x003CCF20` with 2 divided by `0x01DFE0B4`,
or by 1 when the frame-mode byte `0x00229EA0()` is 3¹, then `0x003B4840` and `0x003D7DC0`,
and it sets `0x02F8F320` to 1². After them come `0x00374950`, the pop, and `0x003D8190` when the low
nibble of `0x02096885` is 0 or `0x0209688C` is non-zero³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00258D87`-`0x00258DB2` |
| ² | `0x00258DC1` |
| ³ | `0x00258E11`-`0x00258E2D` |

</details>

`0x00258E40` selects arena 8 the same way (`0x0036C1D0(8, 10)`, undone by `0x0036C140`). It calls
`0x003CCF20(2 / [0x01DFE0B4])`, runs `0x003B4840` and `0x003D7DC0`, sets `0x02F8F320` to 1 and runs `0x0024B9B0(0, 3)`¹. It ends in `0x003D8190` when the low four bits of `0x02096885` are clear or the byte `0x0209688C`
is non-zero, and otherwise returns².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00258E44`-`0x00258E85` |
| ² | `0x00258E8A`-`0x00258EA5` |

</details>

`0x0024B9B0`
refuses kind 8, walks `0x020910F0[kind]` through `+0x348`, skips an instance whose `+0x3A8` differs
from `0x00181DD0()`, makes each current¹ and updates it through `0x003A7050`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024BB6D` |
| ² | `0x0024B9C8`, `0x0024BA12`-`0x0024BA65`, `0x0024BC16`, `0x0024BE28` |

</details>

### Starting and ending an instance

The instance's state byte `+0x370` picks what `0x0024B9B0` does with it after making it current:

- 2 and 8 start it with `0x003A74F0(+0x373)` and set state 1.
- 1 runs `0x003A7EE0` and then the update `0x003A7050`; when the update returns 0 the instance ends
  through `0x003A7300`. On steps where the pass holds the instance, state 1 runs only `0x003A7EE0` and
  `0x003A93F0`.
- 6 runs `0x0024C060`, then `0x003A7EE0` and the update `0x003A7050` with twice the time register `xmm7` holds
  (the step's time, below; `0x0024BE11`-`0x0024BE28`), and goes to 5. When the update returns 0 it ends the
  instance first¹, and the 4 it stores at `0x0024BE36` is overwritten by the 5 at
  `0x0024BE3D`. 4 starts the instance again with `0x003A74F0`² and also goes to 5³.
- **The step's time.** State 1 takes 1.0 when `0x001EDDA0` answers non-zero and the float `0x01DFE0BC`
  otherwise, and hands twice that to `0x003A7EE0` and `0x003A7050`⁴. State 6 uses twice
  what register `xmm7` then holds: the time of the last state-1 instance updated earlier in the same
  walk, or else the stack dword loaded at `0x0024BA2D`, which the body does not write
 ⁵.
- **The delay and the skip count.** A state-1 instance that is neither paused nor held is not updated
  while its word `+0x364` is not 0: each step takes 2 from it, and a value of 1 becomes 0
 ⁶. With a byte `+0x366` other than 0 the step adds 1 to
  the byte `+0x367` and updates only when that is above `+0x366`, compared unsigned, setting `+0x367`
  to 0⁷.
- **The pause.** For a kind below 8 the pass forms a mask from the words `0x02092160` and `0x0209215E`,
  ANDed, with bit `0x4` added while bit `0x1` of the byte `0x02EBDBBC` is set; the kind is paused when the
  mask, shifted right by the kind less 1, has bit `0x1` clear⁸. A kind-5, 6 or 9
  instance whose byte `+0x373` is `0x63` is not paused while bit `0x1` of `0x02EBDBBC` is set
 ⁹.
- **The holds.** Bit `0x2` or bit `0x40` of the word `+0x368` holds an instance¹⁰.
  A kind-5, 6 or 9 instance is also held when bit `0x10` of its word `+0x36A` is set and the mask, not
  shifted, has bit `0x1` clear, or when bit `0x8000` of `+0x36A` is set, `0x00254A70` answers 0, the word
  `0x020926E4` has bit `0x800` and the instance's dword `+0x04` differs from the answer of `0x002EF9F0(3)`
 ¹¹.
- **The hold of kind 9.** For kind 9 no mask is formed and it is 0, so bit `0x10` of `+0x36A` alone
  holds the instance¹².
- **What a paused or held instance gets.** In any state but 1 it is passed over before it is made
  current¹³. In state 1 it gets `0x0024C060`, `0x003A7EE0` with 0.0 and `0x003A93F0`
 ¹⁴.
- **States 2 and 8.** The dword `0x02092724` is 1 for state 8 and 0 for state 2 while `0x0024C060` and
  `0x003A74F0` run, and 0 after them¹⁵. The start from state 4 calls `0x003A74F0`
  alone¹⁶.
- **State 3** acts by the instance's byte `+0x00` through the table `0x0024BFAC`: 1 calls `0x002FC010`; 7
  calls `0x003B15C0`; 4 calls `0x003B2930` and then `0x0024EE60`; 5, 6 and 9 call `0x003B0220` and then
  `0x0024EE60`; every other value calls `0x0024EE60` alone¹⁷. State 7, and any state
  outside 1 to 8, does nothing once the instance is current (`0x0024BB72`-`0x0024BB86`, table `0x0024BF8C`).
- **The end without bit `0x1`.** Beside setting state 8, the end zeroes the instance's byte `+0x374`
  and dword `+0x0C` and clears bit `0x2` of its word `+0x36A`¹⁸.
- **The end with bit `0x1`** of the word `+0x368`: a kind-3 instance goes to state 7, and a kind
  other than 2, 3 and 7 to state 3¹⁹. For kinds 2 and 7 the pass reads
  `byte +0x16 >> 4` of the record `[[+0x340] + 0x40 + 8 × byte +0x373]`: 0 gives state 3; any other
  value gives state 3 when it equals bits `0xF` of the word `+0x378` and state 7 when it does not
 ²⁰.
- **Kinds 2 and 3.** A kind-3 instance is held while bit `0x1` of the byte `+0x30` of the record
  `0x02EBD480 + 0x38 × (dword +0x04 & 0x3F)` is clear; when the bit is set the pass clears it and does
  not hold for it²¹. A kind-2 instance is held when the byte
  `0x02F8F23C + word +0x04` or the byte `0x02F8F27C + word +0x06` has neither bit `0x1` nor bit `0x4`
 ²².
- **State 5** asks `0x001EDDA0`. With a non-zero answer and bits `0xF0` of the word `+0x378` all 0 it
  does nothing. Otherwise it takes 1 from the 4-bit count those bits hold, 0 becoming 15, and sets
  state 1²³.
- **After a kind-2 walk** of a list that is not empty the pass goes through the 64 bytes at
  `0x02F8F23C`: it clears bit `0x8` of each, and in a byte that has bit `0x4` it also clears bits `0x4`
  and `0x1`²⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A7300`, `0x0024BE31` |
| ² | `0x0024BDB3` |
| ³ | `0x0024BDB8` |
| ⁴ | `0x0024BBE9`-`0x0024BC16` |
| ⁵ | `0x0024BE16`-`0x0024BE28` |
| ⁶ | `0x0024BBAB`-`0x0024BBB5`, `0x0024BCE2`-`0x0024BD00` |
| ⁷ | `0x0024BBC0`-`0x0024BBDD` |
| ⁸ | `0x0024B9DF`-`0x0024BA07` |
| ⁹ | `0x0024BAED`-`0x0024BAFF` |
| ¹⁰ | `0x0024BA6B`-`0x0024BA81` |
| ¹¹ | `0x0024BA92`-`0x0024BAEA` |
| ¹² | `0x0024B9C2`, `0x0024B9DD`, `0x0024BAB4` |
| ¹³ | `0x0024BB54`-`0x0024BB64` |
| ¹⁴ | `0x0024BB9B`-`0x0024BBA5`, `0x0024BD05`-`0x0024BD12` |
| ¹⁵ | `0x0024BD1C`-`0x0024BD43` |
| ¹⁶ | `0x0024BDAC`-`0x0024BDB8` |
| ¹⁷ | `0x0024BD4F`-`0x0024BDA2` |
| ¹⁸ | `0x0024BCBF`-`0x0024BCD6` |
| ¹⁹ | `0x0024BC28`-`0x0024BC65` |
| ²⁰ | `0x0024BC6A`-`0x0024BCBA` |
| ²¹ | `0x0024BB04`-`0x0024BB29` |
| ²² | `0x0024BB2B`-`0x0024BB51` |
| ²³ | `0x0024BDBD`-`0x0024BE08` |
| ²⁴ | `0x0024BE6C`-`0x0024BF5A` |

</details>

The states that update the instance, and the group draw, first rebuild the effect matrices with
`0x0024C060`. One step of it is `0x0039D480(view)`, with the view `0x02AEDEF0`, or `0x02AEE9E0` in a kind-4
instance: it keeps the 64 bytes at `0x02AEEAA0`, turns the unit z vector by the view's rotation¹, and writes at `0x02AEEAE0` a single-axis rotation² by the
`atan2` of the result's x and z, which `0x0024C060` folds into `0x02AEEC70`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0039AF70`, `0x00398F90` |
| ² | `0x00398910` |
| ³ | `0x00397910` |

</details>

`0x003A74F0(index)` releases every emitter¹ and every `0x700` object², zeroes the counters
`+0x80` and `+0x84` of the block at `[0x02EBEFB0]`, frees its players³ and runs the record store's
kind-`0x59` (`'Y'`) nodes through `0x005043F0`⁴. It then attaches a
player for the `0x600` record `index`, or for index 1 the first record that exists⁵, and starts every attached player with `0x003337B0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A9160` |
| ² | `0x003A81E0` |
| ³ | `0x003A7360` |
| ⁴ | `0x003AA430` |
| ⁵ | `0x003A7460` |

</details>

The block at `[0x02EBEFB0]` (instance `+0x130`) holds 16 player pointers, which `0x003A72A0` clears with the counters when
an instance is made. `0x003A7460(index)` takes a `0x2A0`-byte player for the `0x600` record `index` into the first free
pointer and initialises it with `0x00333030`. It does nothing when the record's pointer, the qword at
`[0x02EBEFA8] + 8 + index x 8`, is null¹ or when all 16 pointers are in use².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A7478` |
| ² | `0x003A7490`-`0x003A74A2` |

</details>

`0x003A7360` tears each player down¹ and frees it, then, by the instance's flags, calls
`0x0024C6B0` (`+0x368` bit `0x80`), `0x0024C870` (`+0x368` bit `0x100`) and `0x003AF330(0)` (`+0x3A0` bit `0x1`,
which it clears). `0x003A7300` is `0x003A7360` followed by a call to `0x002FC340`² for each non-zero dword
at `+0x110`–`+0x11C`, which it then clears; `0x003A7420` passes every player to `0x00332FA0`.
`0x003AF330(v)` stores `v` in the dword `0x02B3F540`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00333350` |
| ² | `0x003A732E` |
| ³ | `0x003AF330` |

</details>

### Testing an instance's target

`0x0024E2F0(handle, target)` and `0x0024E6D0(handle, target)` answer whether an instance names a target. Both take the
kind from bits 28-31 of the handle and walk that kind's list `0x020910F0[kind]` through `+0x348` for the instance whose
words `+4` and `+6` equal the low and high words of the handle; with no such instance they answer 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024E2FE`-`0x0024E33E`, `0x0024E6DE`-`0x0024E71C` |

</details>

`0x0024E2F0` tests the instance's dword `+8` (jump table `0x0024E3C0`). Kind 3 compares it with the target. Kinds 1 and 7
pass it through `0x002E9B80` and compare the answer, and -1 never matches¹. Kinds 5, 6 and 9 ask
`0x003B0BF0(handle)`: with no entry the answer is 0, with the entry's byte `+0x11` equal to 1 the dword `+8` is compared
as it is, otherwise as for kind 1². Kinds 0, 2, 4, 8 and 10 to 15 answer 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024E387`-`0x0024E396` |
| ² | `0x0024E361`-`0x0024E376` |
| ³ | `0x0024E34B`-`0x0024E351` |

</details>

`0x0024E6D0` tests the instance's target slots, the byte `+0x372` count of dwords from `+0x10`. Kind 3 compares each
with the target¹; kinds 1, 5, 6, 7 and 9 compare `0x002E9B80` of each, skipping an answer of -1²; every other kind answers 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024E765`-`0x0024E785` |
| ² | `0x0024E789`-`0x0024E7B7` |
| ³ | `0x0024E733`-`0x0024E74E` |

</details>

### The free list

An owner table that lets go of a running instance does not free it at once. `0x0024EE10(instance)`
unlinks it from its kind list `0x020910F0[kind]` and `0x0024B1F0(instance)` pushes it on the free list
`0x02092170` through `+0x348` and `+0x350`. The loaded-file queue¹
and the kind-1 handles² do this for an entry in state 6 and set state 7.
`0x0024C3C0(kind, keep)` moves every instance of a kind except `keep` onto the list; the battle
effect program `0x003B8670` calls it with kind 7 and the current instance (opcode `0x21`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B1310`, `0x003B1710`, `0x003B18E0` |
| ² | `0x002FC3C0` |

</details>

`0x002FC3C0(handle)` acts by the handle's state, the bits under `0xF` of its byte `+0x23`, through the
jump table `0x002FC478`. State 1 answers 1. State 2 asks `0x0032E4D0` about the request id at `+0x18`: on
a 0 answer followed by a 0 answer of `0x0032E520(1)` it clears the byte `0x02EC3D7C` and answers 1;
otherwise it calls `0x0032E590` with the id, sets state 4 and answers 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002FC3F9`-`0x002FC436` |

</details>

State 3 clears `0x02EC3D7C` and answers 1¹. State 5 calls `0x0024F410` with the pointer at
`+0x08` and answers 1². State 6 is the one above and answers 0, as do states 0,
4 and 7 and any state above 7³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002FC411` |
| ² | `0x002FC43E`-`0x002FC447` |
| ³ | `0x002FC3D3`, `0x002FC46F` |

</details>

`0x0024B4F0`, from the field frame `0x0022A770` and the menu frames `0x0022B8C0` and `0x0022BC20`, frees the
blocks queued at `0x02091150` (count `0x02092168`), releases the render targets queued at `0x02091950`
(count `0x0209216A`, `0x00182CA0`) and then drains the free list with `0x0024B580`:

- a kind-1 instance goes back on the list while `0x002FC010` returns 0; that function first counts
  the instance's byte `+0x37B` down to 0;
- an instance of kind 5, 6 or 9 leaves the numbered requests¹, one of kind 7 the
  loaded-file queue² and one of kind 4 the menu registry³;
- every drained instance then releases its path objects, players and emitters⁴, queues its render target `+0x380` at `0x02091950` (freed at once when 256
  are queued) and frees its block⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B0220` |
| ² | `0x003B15C0` |
| ³ | `0x003B2930` |
| ⁴ | `0x003A81E0`, `0x003A7360`, `0x003A9160` |
| ⁵ | `0x003697F0` |

</details>

Once the byte `+0x37B` is 0, `0x002FC010` walks the handle list `0x02EC3D60` and, for each handle whose `+0x10` is the
instance, finishes the instance's sends through `0x002EB740`; it then returns 1. It sets bit `0x20` of the word `+0x36A`
of `[0x02F97348]`¹ and sends each queued target, the dwords at `+0x10` from the index byte `+0x374` up to
the count `+0x372`, with code 0². It then sets bit `0x40` and sends one code 1 with value 0,
once per instance, counted in the byte `+0x375`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002FC089` |
| ² | `0x002FC0F0`-`0x002FC11B` |
| ³ | `0x002FC11D`-`0x002FC15D` |

</details>

Both sends are skipped when the word `+0x368` of `[0x02F97348]` is `0x8000` or more¹, and the
queued targets are not sent when the word `+4` of the record at instance `+0x340` is in the zero-ended word list at
`0x01EEBCA8`². The handle's context is then freed³ and the handle moves
to the list `0x02EC3D70` with its dword `+0` masked by `0xF000003F` and its `+0x10` cleared⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002FC0A7`, `0x002FC144` |
| ² | `0x002FC0B1`-`0x002FC0E4` |
| ³ | `0x0024F410`, `0x002FC167` |
| ⁴ | `0x002FC16C`-`0x002FC1C9` |

</details>

`0x0024EE60(instance)` is the immediate form: when the instance is on its kind list it unlinks it
and frees it the same way through `0x0024EEE0`.

### Emptying a group

`0x0024C550(kind)` first clears the kind's owner table: `0x002FBEF0` for kind 1, `0x003B0130` for kinds 5,
6 and 9, `0x003B1310` for kind 7 and `0x00374930` for kind 8, the screen-effect pool of
[screen fades](screen-fades.md). It then frees every context on `0x020910A0[kind]`¹ and
every instance on `0x020910F0[kind]`². Its callers are `0x0026FB90`, `0x0026FF50`, `0x003B29B0`,
`0x003B2B40` and `0x003B3160`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024F410` |
| ² | `0x0024C460` |

</details>

- `0x002FBEF0`, with arena 8 selected, moves every handle on the kind-1 used list `0x02EC3D60` to the
  free list `0x02EC3D70`, keeps the bits under mask `0xF000003F` of its id, clears its `+0x10` and `+0x14`, zeroes
  `0x02EC3D78` and `0x02EC3D7C`, and frees the kind-1 instances (`0x0024C460(1)`).
- `0x003B0130` frees the instances of kinds 5, 6 and 9 and clears the handle and instance pointer of all
  36 numbered requests.
- `0x003B1310` walks the loaded files as `0x003B18E0` treats one ([effect file loading](effect-file-loading.md#filing-sharing-and-releasing-a-loaded-file)), without sparing kept entries,
  and then frees the kind-7 instances.

### The effect teardown

`0x0024E910` ends what a field holds. The area unload `0x002628B0` and the title-return reset `0x003601D0`
call it:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x002FBEF0`; then every kind-1 context and instance is freed; | `0x020910A8`, `0x0024F410` |
| 2 | `0x0026FF50`, the disposal of the map effect bank; |   |
| 3 | `0x003B2F90` moves every used model-effect slot to the free list `0x02EBDBA0`, ending its instance and keeping bits under mask `0xF000003F` of its id, and frees the kind-3 instances; | `0x02EBDB98`<br>`0x0024EE60` |
| 4 | `0x003B0130`, then `0x003B26D0`, which walks the 32 loaded-file slots once, up to the first empty one, and releases each file whose flag `+0x20` bit `0x1` is clear. A release in state 1, 3 or 5, or in state 2 when `0x0032E4D0` and `0x0032E520` answer 0, moves the later slots down one while the walk advances, so the file right after it is passed over on this walk; | `0x003B18E0` |
| 5 | `0x3FF` goes to the group mask `0x02092160`, and bit `0x2` of `+0x368` is cleared in the instance of every model-effect slot and of every numbered request; here both walks find none, because steps 3 and 4 have emptied the slots and the requests; | `0x003B3B50`<br>`0x003B1130`<br>`0x003B303A`-`0x003B3040`, `0x003B0170`-`0x003B0173` |
| 6 | `0x02EBEF68` bit `0x1`, bits `0x400` and `0x800` of `0x020926E4`, the low three bits of `0x02F8F29E` and bit `0x1` of `0x02EBDBBC` are cleared, and `0x003AF330(0)` runs; |   |
| 7 | with `0x020926E4` bit `0x40` set it drops the bit and queues the target `0x020926D0` for release; last come the motion blur clear `0x0024EB20` and the cut-in clear `0x0024CEB0`. |   |

Bit `0x2` of `+0x368` holds an instance: on such a step `0x0024B9B0` runs only `0x003A7EE0` and `0x003A93F0` for it. The
time stop sets it on the model-effect instances whose owner is a stopped actor and, among the kind-5 instances of the
numbered requests, on every one of request kind 0 (bits `0x6` of the request's byte `+0x13`) and on those of request
kinds 1 and 3 whose owner is a stopped actor (request byte `+0x11` at 0) or the value `0x002E9B80` returns for one
(`+0x11` at 1) (`0x003B3BA0`, `0x003B1180`, through `0x0024FCA0`), and `0x0024FC80` releases them all with step 5 alone.

### Keeping the path objects

The instance's path-object list at `0x02EBEF98` (head `+0`, tail `+8`, links `+0xE8` back and `+0xF0`
forward) is emptied by `0x003A8000` when an instance is made; `0x003A81E0` frees every object, and
`0x003A8130(key, byte)` frees every object with that key and byte. `0x003A7EE0(dt)` clears bit `0x1` of
every object's byte `+0x103`, then runs the step `0x004FF0D0(object, dt)` on each object whose bit is
still clear.

### Emitter bookkeeping

The emitter block (instance `+0x1B8`, published at `0x02EBEF88`) keeps, from `+0x18`, 32 use counts of
8 bytes, ended by an id of −1:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i32` |  | id (an emitter's `+0x1C`; -1 ends the table) |
| `+0x04` | `u8` |  | kind (an emitter's `+0x13B`) |
| `+0x05` | `u8` |  | bit `0x1`: release pending |
| `+0x06` | `u16` |  | emitters using it |

- `0x003A8900` resets the block: the frame stamp and both list ends to 0 and all 32 ids to −1.
- `0x003A8340(id, kind)`, from the emitter maker `0x003A8AE0`, adds one to a matching entry or fills the
  first free one with a count of 1.
- `0x003A9070(id, kind)` removes a matching entry whose count is 0 and closes the gap, returning 0;
  with a count left it sets the pending bit and returns 1. No match returns 1.
- `0x003A87B0(tag)` releases every emitter whose byte `+0x13A` equals the tag, and `0x003A9160` every emitter. Each
  emitter is unlinked, its pool `+0x110`, when set, freed after `0x003A92D0(emitter)` has released the active elements
  of the types it covers, and its use count lowered; when a pending entry reaches 0 it is removed and the path objects
  with the emitter's id and kind are freed¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8130` |

</details>

The stop byte `+0x139` has four writers: `0x0043F210` clears it when an emitter is set up, `0x003A8C80` sets it on every
emitter, `0x003A8CB0(n)` on emitters whose byte `+0x1C` is not `n`, and `0x003A8D40(tag)` on emitters whose `+0x13A` is
the tag; `0x003A8FC0(tag)` returns whether any emitter has the tag. `0x003A8CE0(n)` sets bit `0x1` of `+0x248` on every
element of the emitters whose `+0x1C` is not `n` and whose definition type is `0x40`.

### The record store's other fronts

The store at `0x02EBEF70` (context `+0x18`) is a list of nodes linked through encoded dwords¹: head `+0`, tail `+8`, a list of extra blocks at `+0x10`, and two words at `+0x18` and
`+0x1A`, all of which `0x003A9CC0` zeroes. `0x003AA1F0(key, kind)` returns the first node with that key
word `+0xC` and kind byte `+0xE`, and `0x003AA240(node)` the next node with the same pair.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0020E600` |

</details>

`0x003AA2E0(key)` runs once per context: when the word `+0x1A` is clear it calls `0x005011B0` for each
kind-`0x52` (`'R'`) node and `0x00501610` for each kind-`0x53` (`'S'`) node of the key, frees the extra
blocks and sets `+0x1A`. It returns 0 when one of those calls returned 0.

`0x00501610(node)` answers 1 at once for a node without the data block `+0x20`¹. Otherwise, for
each of the byte `+0x12` palettes, it calls `0x002D81D0(node + 0x28 + 8 x n, entries, 0, the handle +0xB0)`, with 256
entries when the mode byte `+0x10` is 1 and 16 otherwise, and answers 0 when that call does².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0050162C`-`0x00501636` |
| ² | `0x0050163C`-`0x0050168F` |

</details>

It then files a command for the palette's bytes in the current list record, `0x02EBEFC0 + 0x18 x` the dword `0x02EBEFF0`:
`0x003A22A0` takes bits 37 to 50 and bits 51 to 54 of the qword at `+0x28 + 8 x n` and the pair 16, 16 in mode 1 or 8, 2
otherwise, and `0x003A1DB0` follows¹. The data pointer advances `0x400` bytes per palette in mode
1 and `0x40` otherwise².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00501695`-`0x0050170E` |
| ² | `0x005016EF`, `0x00501709`, `0x0050171D` |

</details>

Below, "the half-rate cadence" means the cadence test `0x001EDDA0` returning 0
([global state accessors](../Engine-Core/global-state-accessors.md)). `0x003A8390(dt)`
adds 2 to the instance's frame stamp, the first dword of its `+0x1B8` block, or `2 / [0x01DFE0B4]` in
the half-rate cadence¹. It then calls
`0x0043EF40(emitter, dt)` for each emitter, with the emitter published at `0x02EBEF80`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A839E`-`0x003A83BB` |
| ² | `0x003A83E0` |

</details>

An emitter whose step returns 0 is released at once; the walk goes on from the next node it read before the step¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A83D6` |

</details>

The emitter is unlinked from the block's list¹, its pool `+0x110`, when set, is freed after
`0x003A92D0(emitter)` has released the active elements of the types it covers², and its use
count is lowered: the first entry with its id `+0x1C` and kind `+0x13B` loses one, and when that leaves 0 on a
pending entry, the later entries move down one place and `0x003A8130(id, kind)` frees the path objects³. The emitter itself is then freed⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A83F4`-`0x003A8422` |
| ² | `0x003A8426`-`0x003A843F` |
| ³ | `0x003A8444`-`0x003A84DC` |
| ⁴ | `0x003A84E4` |

</details>

### The emitter step

An emitter whose dword `+0x1B0` is set first asks `0x00250000()`: on an answer of 0 it clears the dword and, when
`0x001EDDA0()` also answers 0, returns 1 without stepping¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0043EF63`-`0x0043EF86` |

</details>

`0x0043EF40` returns 0 when the emitter has no emitter record¹. Otherwise it updates every
element on its active list through `0x002F3910(element, emitter, dt)`². It
then stops emitting when byte `+0x139` is set or its age `+0x2C` has reached a non-zero limit
`+0x28`³, and returns whether elements remain.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0043EF8B` |
| ² | `0x0043EF9B`-`0x0043EFC5` |
| ³ | `0x0043EFC7`-`0x0043EFEB` |

</details>

An emitting emitter adds `dt` to `+0x2C` and keeps the whole frame in `+0x30`. A top-level emitter
(no parent element at `+0x130`) fires when the integer track at emitter record `+0x10`, evaluated
at that frame, is no more than the time since its last firing `+0x34`. In the half-rate cadence it
fires on even frames only. A firing births as many elements as the integer track at record `+0`
gives, each through `0x00441B30(emitter, age, 0)`¹. The tracks are
[authored expressions](../Game-Files-And-Data-Tables/authored-expressions.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0043F180`-`0x0043F1E4` |

</details>

After keeping the frame, when the emitter record's byte `+0x2C4` has bits `0xC0` both set, or bits `0xC` equal to 8,
the step tracks the emitter's own movement¹. It samples the vector track at record `+0x70` at
the frame². For a record byte `+0x283` of 2 or 5 with a non-zero word `+0x286`, or of 7 with a non-zero
answer of `0x00441EA0`, it finds that `0x700` path object (`0x003A8240` with the emitter's key `+0x1C`) and turns the
sample through its matrix³⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0043F00E`-`0x0043F024` |
| ² | `0x00430B90` |
| ³ | `0x0039AF70`, `0x00398F90` |
| ⁴ | `0x0043F02A`-`0x0043F094` |

</details>

On a frame other than 0 it takes the sample less the last one at `+0x140`¹; a difference of 0 in x, y and
z changes nothing, any other is kept at `+0x150` with the sample at `+0x140`². On frame 0 the
difference `+0x150` is the parent element's `+0x70` less its `+0x80`, or 0 for an emitter with no parent element
`+0x130`; the sample goes to `+0x140`, and `+0x160` to `+0x16C` are set to 0, 1.0, 0, 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0043EEB0` |
| ² | `0x0043F099`-`0x0043F0F5` |
| ³ | `0x0043F0FE`-`0x0043F15D` |

</details>

`0x0043EEB0(a, b)` replaces the vector `a` with `a - b` in all four lanes, through the vector cells `0x022D92E0` and
`0x022D92F0`, and calls `0x0036DD80`, which puts (0, 0, 0, 1) into the vector cell `0x01EF93F0`¹. An emitter with a parent element never fires here: after the movement block it returns whether
elements remain².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0043EEB6`-`0x0043EF33`, `0x0036DD80`-`0x0036DD87` |
| ² | `0x0043F168`-`0x0043F17C` |

</details>

### Birth

`0x00441B30(emitter, age, parent)` needs an emitter record and a free element¹.
It places the next element through `0x00442170`, which dispatches on the emitter record's subtype
byte `+0x282` (0 to 8, `0x0044218A`–`0x004421B1`), counts the birth in `+0x24`, and takes the head of
the free list².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00441B5C`-`0x00441B6D` |
| ² | `0x00441BE1`-`0x00441C0D` |

</details>

Before the placement, an emitter record whose byte `+0x2C4` has bits `0xC0` both set, or bits `0xC` equal to 8, births
nothing on the emitter's frame 0¹. With a parent element it births nothing while the parent's
whole age `+0x40` is 0, and otherwise first sets the emitter's `+0x150` to the parent's `+0x70` less its `+0x80`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00441BB9`-`0x00441BBD` |
| ² | `0x00441B8B`-`0x00441BB2` |

</details>

Subtype 0 places nothing: it zeroes the position `+0x80` and the vector `+0x90` and puts 1.0 at `+0x9C`¹. After the dispatch, an element born of a parent adds one of the parent's vectors to its
position `+0x80`, by the emitter record's byte `+0x283`: the parent's `+0x70` when the byte is 0, or is 2 and the two
emitter records' words `+0x286` differ; the parent's `+0x60` when the byte is 7, or is 2 and the words are equal;
nothing for any other value².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004421B3`-`0x004421D9` |
| ² | `0x00442229`-`0x004422CC` |

</details>

When the record's byte `+0x2C4` has bits `0x3` equal to 2 a coin
(`0x003A6E60(2)`) can put the element at the tail; otherwise it goes to the head¹.
It samples the record's spawn tracks into the emitter (`+0xA0`–`+0xF0`) and calls the birth
dispatcher `0x002F3BC0(element, emitter, age)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00441C14`-`0x00441C9F` |
| ² | `0x00441CA6`-`0x00441E71` |

</details>

The tracks are read at the whole age: the scalars at record `+0x30`, `+0x40` and `+0x50`¹ into `+0xF4`,
`+0xF8` and `+0xFC`; the vectors at `+0xF0`, `+0x130`, `+0x170`, `+0x1B0` and `+0x1F0`² into `+0xA0`,
`+0xB0`, `+0xC0`, `+0xD0` and `+0xE0`; and the colour at `+0x230`³ into `+0xF0`⁴.
With bit `0x1` of record byte `+0x2D6` set, the `+0x1B0` sample is instead passed with the birth count less 1 to
`0x003A2B60` and added to `+0xC0`, and `+0xD0` is zeroed⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004309C0` |
| ² | `0x00430B90` |
| ³ | `0x0042FDB0` |
| ⁴ | `0x00441CA6`-`0x00441E52` |
| ⁵ | `0x00441D50`-`0x00441E03` |

</details>

`0x002F3BC0` bounds the element's type byte at `0xD1` and calls the type's birth method; every birth
method except type `0x70`'s calls the base birth `0x002F2D60`. Afterwards, unless `0x00314960()` is 0 or the cadence
test returns non-zero, it adds 1.0 to the age `+0x3C`; it stores `0x00250000()` at `+0x224` and clears
`+0x226`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F3E3F`-`0x002F3E73` |

</details>

`0x002F2D60` sets `+0x18` to the emitter record and `+0x20` to the definition, returning 0 when either
is missing¹. It clears bits `0x2` and `0x4` of `+1`, sets `+8` to the emitter and
`+0x10` to 0, copies the emitter's position, and reads the lifetime `+0x4C` from the integer track
at record `+0x20`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F2D6F`-`0x002F2DA2` |
| ² | `0x002F2DA4`-`0x002F3029` |

</details>

Between the position copy and the lifetime, the emitter record's byte `+0x283` picks where the world position `+0x70`
comes from¹. For 2, the path object `0x003A8240(emitter key +0x1C, record word +0x286)` goes to
`+0x10` and the position `+0x60` is turned through its matrix into `+0x70`². For 6 the
object's first `0x80` bytes are copied to the element's `+0x150`, `+0x10` points at the copy, and the position is
turned through the copy.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F2DD6`-`0x002F2FFF` |
| ² | `0x0039AF70`, `0x00398F90` |

</details>

For 7 the object is the one `0x00441EA0` names, kept in word `+0x204`; the position is turned through it, and when the
parent element's emitter record has byte `+0x283` equal to 9 the object is also copied to `+0x150` with bit `0x2` of
`+1` set; that parent element is read from the emitter's `+0x130` with no null test¹. For 9 the
word `+0x204` is the record's `+0x286` and the object is copied to `+0x150` with bit `0x2` set, without a turn. A
missing object, or a 7 whose `0x00441EA0` answer is 0, leaves `+0x70` as it was.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F2F06`-`0x002F2F11` |

</details>

For 10 with a parent element the element keeps the parent at `+0x210`, the parent's emitter's key `+0x1C` at `+0x218`
and its bytes `+0x1B` and `+0x1A` in the words `+0x21C` and `+0x21E`; it sets `+0x10` to its `+0x150`, runs `0x00250010`
on `+0x150` and `+0x190`, copies the parent's `+0x70` to `+0x180` and `+0x1C0`, and sets bit `0x4` of `+1`¹. Without a parent, 10 leaves `+0x10` at 0 and `+0x70` as it was². Any other value
copies `+0x60` to `+0x70`³. The position `+0x70` is then copied to `+0x80`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F2E18`-`0x002F2E91` |
| ² | `0x002F2E24` |
| ³ | `0x002F2E06` |
| ⁴ | `0x002F3004`-`0x002F3010` |

</details>

It then copies the sampled spawn values, and the colour `+0x1F0` from the emitter's `+0xF0` when
definition byte `+0x49` has bit `0x2` (else `0x80808080`). It zeroes the age `+0x3C` / `+0x40` and
the update count `+0x48`, copies the definition's type byte `+0x44` into the element's byte `+0`,
marks the eight spawn slots unfired (`+0x1D0`–`+0x1EF` = −1) and stamps `+0x38` with the
instance's frame stamp¹. A type-0 definition fires its spawn slots with
trigger 1 here².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F302C`-`0x002F315B` |
| ² | `0x002F317A`-`0x002F3188` |

</details>

The copied spawn values are the emitter's `+0xF4`, `+0xF8` and `+0xFC` into `+0x50`, `+0x54` and `+0x58` (and again
into `+0x1F8`, `+0x1FC` and `+0x200`), and its `+0xA0` to `+0xE0` into `+0xC0` to `+0x100`; `+0xE0` and `+0x100` are
kept a second time at `+0x110` and `+0x120`¹. When the dword `0x02096840` is not `0x80808080` the
colour is passed through `0x00432300(colour, 0x02096840, colour, 1)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F302C`-`0x002F3174` |
| ² | `0x002F30A7`-`0x002F30C3` |

</details>

The birth also clears bit `0x1` of `+1` and the word `+2`, sets `+0x140` to `+0x14C` to 0, 1.0, 0, 0, and stores the
dword `+0x1C` of the emitter published at `0x02EBEF80` in `+0x208`; it returns 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F3124`-`0x002F319C` |

</details>

### The update

`0x002F3910(element, emitter, dt)` bounds the type at `0xD1` and jumps to the type's update method¹; type 0's is the base `0x002F2530` itself², and every other
update except type `0x70`'s calls the base, most of them followed by a type tail. Type `0x70`'s
update `0x005C5230` returns 0 at once.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F3910`-`0x002F3939` |
| ² | `0x002F393C` |

</details>

A type above `0xD1`, or one without a main arm, goes to the sub-range dispatcher `0x0043EAB0`¹, which returns 0 for a type it has no arm for². The base³:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F3918`, `0x002F3A27` |
| ² | `0x0043EB35` |
| ³ | `0x002F2530` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | While `+0x224` is set and `0x00250000()` is 0, clears it and stops unless the cadence test returns non-zero. | `0x002F2550`-`0x002F2572` |
| 2 | Returns 0 when `+0x38` equals the frame stamp, so an element updates at most once per stamp and not on the step of its birth; otherwise adds `dt` to `+0x3C`. | `0x002F2574`-`0x002F2587` |
| 3 | In the half-rate cadence, types `0x67`, `0x68`, `0x6A`, `0x6B`, `0x71`, `0x73` and `0x74` (bit set `0x341B` from `0x67`) skip steps whose whole age is odd. | `0x002F258C`-`0x002F25B0` |
| 4 | With a lifetime set, once the whole age with bit `0x1` cleared exceeds it, fires the spawn slots with trigger 3, releases the element and returns 0. | `0x002F25B2`-`0x002F25DD` |
| 5 | Computes `n` = whole age minus `+0x44`; returns 0 when `n` is not positive. Otherwise counts the update in `+0x48`, stores the whole age in `+0x40`, and sets `+0x44` to the whole age, or to its remainder by definition word `+0x40` when definition byte `+0x47` is set. | `0x002F25E4`-`0x002F262A` |
| 6 | Returns `n` at once for a definition type of `0xA0` or more; otherwise goes on to sample the definition's motion tracks at `+0x44`. | `0x002F262D`-`0x002F263C` |

The motion step samples three scalar tracks of the definition at `+0x44`¹: `track(+0x00) * [+0x50]` is
kept at `+0x1F8`, `track(+0x10) + [+0x54]` at `+0x1FC` and `track(+0x20) + [+0x58]` at `+0x200`². It then runs `n` cycles³. With `+0x1F8` at 0 a cycle sets the velocity
`+0xB0` to `+0xB0 + +0xC0`, the acceleration being `+0xC0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004309C0` |
| ² | `0x002F2693`-`0x002F2707` |
| ³ | `0x002F2750`-`0x002F2B84` |

</details>

Otherwise the cycle sets the velocity to `v * (0.1 * (+0x1F8 - +0x200)) + +0xC0`¹, passes it to
`0x003A2900(v, 0.1 * +0x1F8)`² and then sets its y to `y + (-0.1 * +0x1FC)`³.
`0x003A2900(v, d)` sets x, y and z to `x / d + [0x01EF93F0]`, `y / d + [0x01EF93F4]` and `z / d + [0x01EF93F8]`, and w to
`w + [0x01EF93F0]`, not divided and from the x cell⁴, calling `0x0036DDA0` when the y or z result
is 0 and `0x0036DD90` when it is below 0⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A2B20` |
| ² | `0x002F2864` |
| ³ | `0x002F27CE`-`0x002F28CF` |
| ⁴ | `0x003A2933`-`0x003A2949` |
| ⁵ | `0x003A290B`-`0x003A2A00` |

</details>

Every cycle then sets the position `+0x60` to `+0x60 + v`, with w set to 1.0, and the acceleration to `+0xC0 + +0xD0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F28E9`-`0x002F29E7` |

</details>

Next in the cycle comes the definition's byte `+0x45`. For 1, a value from `0x002F3750` above the position's y `+0x64`
ends the element: `0x002F3890`, the spawn slots with trigger 3, the release `0x002F31C0`, and an answer of 0¹. For 2 it bounces when the value is above y: the velocity's y `+0xB4`
changes sign, y becomes the value, and `+0xB4` becomes `b - b * [def + 0x46] / 100`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F2A50`-`0x002F2A5F`, `0x002F2D37`-`0x002F2D57` |
| ² | `0x002F2A00`-`0x002F2A46` |

</details>

The cycle ends with the angles `+0xE0` set to `+0xE0 + +0xF0`; each of `+0xE0`, `+0xE4` and `+0xE8` above 6.2831855 is
brought down by that much, and each below -6.2831855 up by it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F2A65`-`0x002F2B77` |

</details>

After the cycles an element with bit `0x2` of `+1` copies its path object again (`0x003A8240` with the word `+0x204`):
bytes `+0x00` to `+0x2F` and `+0x40` to `+0x7F` of the object into `+0x150` and `+0x190`¹. One
with bit `0x4` looks its parent's emitter up again (`0x003A8F80` with `+0x218`, `+0x21E` and `+0x21C`) and, while
`0x00441EE0` finds the parent `+0x210` on that emitter's active list, copies the parent's `+0x70` to `+0x180` and
`+0x1C0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F2B8A`-`0x002F2BE9` |
| ² | `0x002F2BF0`-`0x002F2C46` |

</details>

A type-0 definition then runs `0x002F3890` and fires its spawn slots with trigger 2, except in the half-rate cadence on
an odd whole age `+0x40`¹. The closing `0x001EDBB0` question is not asked for an element of type
`0xD1`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F2C4D`-`0x002F2C76` |
| ² | `0x002F2CAF`-`0x002F2CB2` |

</details>

Before the base fires an element's spawn slots with trigger 2, and with trigger 3 on the branch taken at `0x002F2A5F`
when the value from `0x002F3750` exceeds `+0x64`¹, it runs `0x002F3890(element)`; the lifetime firing of step
4 does not. `0x002F3890` copies the colour `+0x1F0` to `+0x1F4`, moves the world position `+0x70` to `+0x80`, and makes
the position `+0x60` the new `+0x70`, turned through the parent's matrix² when `+0x10` is set.
The children of those two firings therefore start from where the element is on that step.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8950` |
| ² | `0x0039AF70`, `0x00398F90` |

</details>

In 60 fps mode (`0x001EDDA0()` returns 0) the base ends by asking `0x001EDBB0(whole age, kind, effect
number, frame)`, the last three read from the instance's `+0x3AC`, `+0x3AE` and `+0x3A2`, and
returns 0 for the step when it answers 1. Outside an event that is a kind-1 effect `0x14A` on an odd
whole age. In an event¹ it is the one frame when the cut-scene name²
contains `spc_z0000`, `0x01EF9218` is 8 and the cut-scene frame `0x01F832C4` is `0x39F`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EC560` |
| ² | `0x001C50C0` |

</details>

### The cull, the release and the spawn slots

The type tails end in one fork: `0x005002E0(definition, position)` returns 1 to keep and 0 to cull,
and a culled element is released while a kept one fires its spawn slots with trigger 2. The cull
record is the current instance's `+0x2E0`, or the definition's `+0x60` when that record's first
byte is `0xFF`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005002F9`-`0x0050030F` |

</details>

| Cull record field | Meaning |
|---|---|
| byte `+0` | 1: cull by distance; 2: the same with the Y components zeroed; other: no distance test |
| float `+4`, `+8` | cull when the distance is below `+4` or above `+8` |
| byte `+1` bit `0x1` | also cull when the point projected through `0x02AEECB0` is rejected or falls outside `0x6000`–`0xA000` on either screen word |

The distance is from the point at `0x02AED5F0` to the position transformed by `0x02AEEA20`, computed by `0x002F1D90`
(`0x00500324`–`0x00500381` for kind 2, `0x0050038A`–`0x005003D7` for kind 1).

The release `0x002F31C0(element, emitter)` runs the type's release method. Six types have a main arm:
`0x40`¹, `0x41`², `0x67`³, `0xA1`⁴, `0xD0`⁵
and `0xD1`⁶. Every other type, inside or outside `0x40`–`0xD1`, goes to the sub-range table
`0x0043E9C0`⁷, which has release arms for `0x42`, `0x6A`, `0x6B`, `0x70`–`0x74` and `0xA3` and
returns for anything else⁸.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00464050` |
| ² | `0x00464B80` |
| ³ | `0x00460120` |
| ⁴ | `0x00461250` |
| ⁵ | `0x00465120` |
| ⁶ | `0x003D90C0` |
| ⁷ | `0x002F3238` |
| ⁸ | `0x0043EA18` |

</details>

The release then unlinks the element
from the active list and pushes it on the free list `+0x120`¹. A culled
element is gone, not hidden.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F31CA`-`0x002F3297` |

</details>

`0x003A8950(trigger, element)` walks eight slots of the element's emitter record: tag byte
`+0x298 + i`, emitter-record index `+0x288 + 2i`, start frame `+0x2A0 + 2i`, definition index
`+0x2C6 + 2i`, and the element's last firing `+0x1D0 + 4i`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A896E`-`0x003A899A` |

</details>

| Tag | Fires |
|---:|---|
| 0 | never |
| 1 | once, on any trigger, when unfired (last firing −1) and the whole age has reached the start frame; the whole age becomes the last firing (`0x003A8A4A`–`0x003A8A56`) |
| 2 | on trigger 2 only, not on odd frames in the half-rate cadence (bit `0x1` of the whole age `+0x40`): first at the start frame, then whenever the time since the last firing reaches the integer track at the indexed emitter record's `+0x10`, sampled at the whole age (`0x004314E0`); that time is the age `+0x3C` less the last firing (`0x003A8A19`-`0x003A8A1C`), but once a tag-1 slot has fired earlier in the same call the fraction of the age takes the place of the age (`0x003A8A5E`-`0x003A8A68`); each firing stores the whole age as the last firing (`0x003A89DF`)–`0x003A8A46`) |
| 3 | on trigger 3 only, the element's ending; the last firing is left as it is |
| other | on every call; the last firing is left as it is |

A firing calls `0x003A8AE0(index, definition, 2, time, key, byte, element)` with the key `+0x1C` and the byte
`+0x1A` of the element's emitter `+0x08`¹. Tags 1 and 3 give as time the age `+0x3C`
minus the whole age `+0x40`². Tag 2 and the other tags give the time already in the
register: the age, or, once a tag-1 or tag-3 slot has fired in the same call, that slot's time³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8A6C`-`0x003A8A97` |
| ² | `0x003A8A58`-`0x003A8A68` |
| ³ | `0x003A8A70` |

</details>

### Child emitters

`0x003A8AE0` looks up the emitter record in `[[0x02EBEF90]]` and the definition in `[[0x02EBEF78]]`,
returning 0 when either is missing, the record's word `+0x2B2` is 0 or the definition index is 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8AE8`-`0x003A8B42` |

</details>

It reuses the emitter that `0x003A8F80(key, byte, index)` finds for its fifth, sixth and first arguments¹, or makes one (`0x003A9100`, then `0x0043F450` with the mode, the time, the key, the byte and the
parent). When either of those returns 0 it returns 0; a new emitter is counted with `0x003A8340(key, +0x13B)`². It records the parent element at `+0x130` and the byte `+0x11` of `[0x02EBA4F0]` as the tag
`+0x13A`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8AF2`, `0x003A8B5C`-`0x003A8B76` |
| ² | `0x003A8B5C`-`0x003A8BD1` |
| ³ | `0x003A8BD6`-`0x003A8BEB` |

</details>

`0x003A8F80` walks the emitters of the block at `[0x02EBEF88]` from its head `+0x08` through each emitter's `+0x08` and
returns the first whose dword `+0x1C` is the key, whose byte `+0x1A` is the second argument and whose byte `+0x1B` is
the third, or 0¹. `0x003A9100` takes `0x1C0` bytes from `0x0036A190` and returns 0 when there are
no bytes left; otherwise it zeroes the pool pointer `+0x110` and links the emitter at the block's tail `+0x10`,
previous at `+0x00`, next at `+0x08`, and as the head `+0x08` when the list was empty².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8F80`-`0x003A8FBD` |
| ² | `0x003A910D`-`0x003A9150` |

</details>

When `0x0043F2B0` returns 1 it births as many elements as the record's integer track at `+0` gives at
the firing time¹. While the simulation tick runs (`0x00314960()` non-zero) and the
cadence test returns 0, it then adds 1.0 to the emitter's age `+0x2C`². It returns
the emitter's byte `+0x19`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8BF1`-`0x003A8C22` |
| ² | `0x003A8C24`-`0x003A8C43` |
| ³ | `0x003A8C48` |

</details>

### The emitter's own cull and inheritance

Before an element is placed, `0x0043F2B0(emitter)` applies the cull record of the cull table above to
the emitter's position `+0x80`: the instance's `+0x2D0`, or the emitter record's `+0x2B4` when that
record's first byte is `0xFF`. `0x00441B30` places no element when it returns 0¹, and
`0x003A8AE0` births no children².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00441BD4` |
| ² | `0x003A8BF1` |

</details>

When a birth has a parent element, `0x00441F10(emitter, parent)` adds the parent's sampled values
into the emitter's spawn values before the birth dispatcher runs, one group per bit of the emitter
record's byte `+0x2C5`:

- bit `0x1` adds the parent's `+0xB0`, `+0xC0` and `+0xD0` vectors to the emitter's `+0x90`, `+0xA0`
  and `+0xB0`;
- bit `0x2` multiplies `+0xF4` by the parent's `+0x1F8`, `+0xF4 = +0xF4 × parent[+0x1F8]`¹,
  and adds `+0x1FC` and `+0x200` to `+0xF8` and `+0xFC`; bit `0x4` adds the parent's `+0x110` and `+0xF0` vectors to
  `+0xC0` and `+0xD0`;
- bit `0x8` multiplies `+0xE0`–`+0xE8` by the parent's `+0x120`–`+0x128`: `+0xE0 = +0xE0 × parent[+0x120]` and
  the same for `+0xE4`, `+0xE8`²; bit `0x10` mixes the colour `+0xF0` with the parent's colour
  `+0x1F0` through `0x0026EE00`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00442018`-`0x00442028` |
| ² | `0x00442106`-`0x00442146` |

</details>

`0x00441EA0(emitter)` returns, for an emitter whose parent element's emitter record has byte `+0x283`
above 1, that record's word `+0x286`, or the parent's own word `+0x204` when the byte is 7, and 0
otherwise; the base birth looks up the `0x700` path object the element follows with it¹. `0x00441EE0(emitter, element)` tells whether the element is on the emitter's active list.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8240` |

</details>

### Signals and extra steps

- `0x003B3CA0(handle, value)` makes the handle's instance current and calls `0x003A9490`, which signals every element of
  types `0x67`, `0x6B`, `0x71` and `0x72` through `0x0043EE70`: each type's handler sets one dword of the element to 1
  (`0x0045FD00` `+0x3D8`, `0x00529D40` `+0x3D4`, `0x0052A8A0` `+0x434`, `0x0052B5D0` `+0x3F8`).
- `0x0024B9B0` calls `0x003A93F0`, which updates the elements of each emitter of type `0x40` or `0xA1`
  that follows a subtype-0 path object whose byte `+0x118` is 3 or 11 a second time, through
  `0x00442310` with `dt` = 2 × `[0x01DFE0BC]`.
- `0x003A92D0(emitter)` releases every element of an emitter of type `0x40`, `0x41`, `0x67`, `0xA1`,
  `0xA3`, `0xD0` or `0xD1`; its default arm `0x004FF360` does the same for `0x42`, `0x6A`, `0x6B`,
  `0x70`–`0x74` and `0xA3`, and leaves the other types' elements alone.

### The 0x700 path objects

A `0x700` record describes a moving reference point. `0x003A8020(index, …, key, byte)` creates an
object for record `index` of `[[0x02EBEFA0]]`: `0x160`, `0x1B0` or `0x1C0` bytes for subtypes 0, 1 and
2–3, record at `+0xE0`, key at `+0x100`, linked on the instance list at `[0x02EBEF98]`; `0x003A8240(key,
index)` finds one. Each subtype has an initialiser, run through `0x004FF110`, and a step, through
`0x004FF0D0`:

| Subtype | Points | Initialiser | Step |
|---:|---|---|---|
| 0 | the anchor at record `+0xD0` | `0x00537C20` | `0x00537BA0` |
| 1 | anchors at `+0xD0` and `+0x160` | `0x00537EA0` | `0x00537CC0` |
| 2 | two anchors and one bend point | `0x00538280` | `0x00537FF0` |
| 3 | two anchors and two bend points | `0x005386F0` | `0x005383B0` |

`0x004FF0D0` reads the subtype from byte `+0xC2` of the record at object `+0xE0` and jumps to the step; a subtype above
3 runs no step and answers 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FF0D0`-`0x004FF103` |

</details>

- An initialiser resets the anchors' state blocks (`+0x110`, `+0x160`) with `0x003A3E20` and runs the
  step once. Subtypes 2 and 3 first sample a fixed bend value (`+0x210`, `+0x290`) into `+0x1B0` and
  `+0x1B4` when bit `0x2` of the bend's byte (`+0x221`, `+0x2A1`) is set. `0x003A3E20(block, word)` sets the block's
  dword `+0x44` to -1 and its word `+0x42` to the second argument¹.
- A step resolves the anchors with `0x003A56C0` and fails when one is missing. Subtypes 2 and 3 get
  each bend point from its curve (`0x004FE4E0`, records `+0x1F0` and `+0x270`) or from the fixed value
 ². `0x003A56C0(a, record, c, d)` is `0x003A56F0(a, the record's signed byte +0x102, its dword +0xFC, c, d)`
  and returns that call's answer³.
- Subtype 2 then moves along start, bend and end by the progress track `+0x270`, and subtype 3
  along start, both bends and end by `+0x2F0`, each part sized by its distance⁴.
  `0x004FEAD0` turns the point into the object's matrix.
- The aim queries `0x00537C50`, `0x00537EE0`, `0x00537F40` and `0x00538780` hand the anchor at `+0xD0`,
  `+0xE0`, `+0x170` or `+0x160` to the anchor query `0x003A4290`, for the aim modes of `0x004FEAD0`.
  Each anchor is an offset in the record the object's qword `+0xE0` points to, not in the object.
  - The four aim queries jump to `0x003A4290(anchor, object, state block, the caller's second argument)`, with the
    object's state block `+0x110` for the anchors `+0xD0` and `+0xE0` and `+0x160` for the anchors `+0x170` and
    `+0x160`⁵.
  - The point queries `0x005382F0`, `0x00537F70` and `0x00538320` take the anchors `+0xD0`, `+0x170` and `+0x160` of the
    same record and jump to the resolver `0x003A56C0(anchor, object, state block, the caller's second argument)`, with
    the state block `+0x110` for `+0xD0` and `+0x160` for the other two⁶.
- `0x004FF080(object)` resets a new object⁷: it clears `+0x103` bit `0x1`, `+0x100` and
  `+0xE0` to `+0xFF`, then stores the answer of `0x00250000` in `+0x103` bit `0x2`.
- Every subtype's step starts with `0x004FE930(object, dt)`⁸. It adds
  `dt` to the time `+0xF8`, takes the frame `+0xFC` as the whole time less the record's start `+0xC6`, and does
  nothing (returning 0) before the start or past the record's length `+0xC8` when that is not 0.
- Inside that window `0x004FE930` samples the record's tracks⁹: the point into `+0x80` (keeping the last
  one at `+0xC0` when the record's `+0xC3` is set), the track at record `+0x40` into `+0x90` and the one at `+0x80`
  into `+0xB0`, and sets `+0x103` bit `0x1`.
- Before any of that `0x004FE930` tests byte `+0x103`: at 2 or more, with `0x00250000()` answering 0, it clears every bit
  but `0x1`, and when `0x001EDDA0()` also answers 0 it returns 1 without stepping¹⁰. The length
  test compares the frame with its low bit cleared against the length, unsigned¹¹.
- With the record's `+0xC3` set, the last point is kept at `+0xC0` only when the new sample differs from `+0x80` in x,
  y or z¹². At frame 0 the sample goes to both `+0x80` and `+0xC0`, and the 16 bytes at
  `0x02064AB0` are copied to `+0xD0` with 1.0 then stored at `+0xD4`¹³.
- `0x004FF1B0` and `0x004FF1F0` choose a query by the record's subtype `+0xC2` for `0x0052F560`¹⁴:
  `0x004FF1B0` calls `0x00537F10` for subtype 1 and `0x005382F0` for the others; `0x004FF1F0` calls `0x005382F0` for 0,
  `0x00537F70` for 1 and `0x00538320` for 2 and 3.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A3E20`-`0x003A3E27` |
| ² | `0x004FE710` |
| ³ | `0x003A56C4`-`0x003A56DD` |
| ⁴ | `0x002F1D90` |
| ⁵ | `0x00537C50`-`0x00537C6E`, `0x00537EE0`-`0x00537EFE`, `0x00537F40`-`0x00537F5E`, `0x00538780`-`0x0053879E` |
| ⁶ | `0x005382F0`-`0x0053830E`, `0x00537F70`-`0x00537F8E`, `0x00538320`-`0x0053833E` |
| ⁷ | `0x003A80A3`, `0x003A82E4` |
| ⁸ | `0x00537BC3`, `0x00537CE3`, `0x0053801F`, `0x005383DF` |
| ⁹ | `0x00430B90` |
| ¹⁰ | `0x004FE936`-`0x004FE961` |
| ¹¹ | `0x004FE9BC`-`0x004FE9C1` |
| ¹² | `0x004FE9E6`-`0x004FEA24` |
| ¹³ | `0x004FEA2E`-`0x004FEA4C` |
| ¹⁴ | `0x0052F76A`, `0x0052F6B4` |

</details>

### Aiming an object

`0x004FEAD0(object, position)` sets a path object's orientation. It builds the object's matrix from its `+0x90` sample in
the record's kind `+0xC4`¹. Unless the record's `+0xC5` is set, it then adds the position it is
given to the object's point `+0x80`². After that the record's aim mode `+0xC3` picks what the
object faces³:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00398480`, `0x004FEAF9` |
| ² | `0x004FEB12`-`0x004FEB92` |
| ³ | `0x004FEB9C`-`0x004FEBCD` |

</details>

| Aim mode `+0xC3` | What the object faces |
|---|---|
| 1 | the point it kept at `+0xC0`, copied to the aim point `0x02CA80C0` (`0x004FEDF3`-`0x004FEDFA`) |
| 2 | the orientation of the anchor at `+0xD0` (`0x00537C50`), or at `+0xE0` for subtype 1 (`0x00537EE0`), copied into the aim matrix `0x02CA80D0` |
| 3 | the orientation of the anchor at `+0x170` for subtype 1 (`0x00537F40`), at `+0x160` for subtypes 2 and 3 (`0x00538780`), or at `+0xD0` for subtype 0 (`0x00537C50`), copied into `0x02CA80D0` |
| 4 | the point of the anchor at `+0xD0` (`0x005382F0`), or at `+0xE0` for subtype 1 (`0x00537F10`), written to `0x02CA80C0` |
| 5 | the point of the anchor at `+0xD0` for subtype 0 (`0x005382F0`), at `+0x170` for subtype 1 (`0x00537F70`), or at `+0x160` for subtypes 2 and 3 (`0x00538320`), written to `0x02CA80C0` |
| 0, or above 5 | nothing: the matrix stays as built (`0x004FEBCD`) |

- For modes 2 and 3 the anchor query `0x003A4290` writes the anchor's matrix into `0x02CA80D0`-`0x02CA810F`. `0x004FEAD0` then
  sets the last row `0x02CA8100` to `(0, 0, 0, 1)` from `0x008C5FD0`, which keeps the turn and drops the move¹.
- For modes 1, 4 and 5 the point query `0x003A56F0` writes the anchor's point into `0x02CA80C0`, with its last lane set to
  1.0², and adds the anchor's offsets to it.
- `0x004FEAD0` then subtracts the object's point from it, giving the aim vector: the point `+0x80`, or the position it
  was given when `+0xC5` is set³. The difference goes through the vector cells
  `0x022D92E0`-`0x022D92EC` and is stored back in `0x02CA80C0`⁴.
- The record's kind `+0xC4` then picks the builder (table at `0x004FF068`): `0x003A2690` for kinds 0 and 2, `0x003A2570` for
  1 and 4, `0x003A2440` for 3 and 5⁵; a kind above 5 skips the builder and keeps the matrix as
  it stands⁶.
- Each builder makes a rotation from the aim vector and the object's `+0xD0`. It normalises with `0x003A27C0` and
  crosses with `0x00398390`. An aim vector of 0 leaves the identity⁷. `0x004FEAD0` copies the
  result into `0x02CA80D0`-`0x02CA810F`⁸.
- In every mode from 1 to 5, `0x00397910(0x02CA80D0, object, object)` then combines the aim matrix with the object's
  matrix⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FECDF`, `0x004FED01`, `0x004FED23`, `0x004FED45`, `0x004FED81`, `0x004FEDA3`, `0x004FEDC5`, `0x004FEDE7` |
| ² | `0x003A5766`, `0x003A576B` |
| ³ | `0x004FEE02`-`0x004FEE85` |
| ⁴ | `0x004FEE99` |
| ⁵ | `0x004FEEB7`-`0x004FEF12` |
| ⁶ | `0x004FEEAE`-`0x004FEEB1` |
| ⁷ | `0x003A247A`, `0x003A24A3` |
| ⁸ | `0x004FEF17`-`0x004FEF3B` |
| ⁹ | `0x004FEF42`-`0x004FEF4F` |

</details>

After the subtraction that gives the aim vector `0x004FEAD0` calls `0x0036DD80`, which stores the 16 bytes at `0x008C5FD0`
in `0x01EF93F0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FEE8D` |

</details>

In every mode the function ends the same way¹. When the record's `+0xC5` is set it turns the
object's point `+0x80` through the object's matrix² and then adds the position it was given³. It copies the matrix rows `+0x00` to `+0x3F` to `+0x40` to `+0x7F`, passes the matrix and the
`+0xB0` sample to `0x0039ADE0`, sets the point's w to 1.0 and stores the point as the last row of both matrices, `+0x30`
and `+0x70`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FEF54`-`0x004FF05C` |
| ² | `0x0039AF70`, `0x00398F90` |
| ³ | `0x004FEF54`-`0x004FF006` |
| ⁴ | `0x004FF00D`-`0x004FF05C` |

</details>

A record subtype above 3 runs no query: in modes 2 and 3 only the last row `0x02CA8100` is set, to the 16 bytes at
`0x008C5FD0`¹, and in modes 4 and 5 the aim point `0x02CA80C0` is used as
it stands².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004FECC7`, `0x004FED69`, `0x004FED3E`-`0x004FED4C` |
| ² | `0x004FEBEB`, `0x004FEC59` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02CA80C0` | `vec` | 0 (zero-filled tail of `.data`) | the aim point, then the aim vector: an anchor's point (modes 4 and 5) or the kept point `+0xC0` (mode 1), less the object's point | `0x004FEAD0` (`0x004FEDFA`, `0x004FEE99`); `0x003A56F0` (`0x003A5766`, `0x003A576B`; adds at `0x003A5804`-`0x003A5825`, `0x003A5941`-`0x003A5958`, `0x003A667F`-`0x003A6690`, `0x003A6756`-`0x003A6787`, `0x003A6889`-`0x003A68AC`), through `0x003A56C0` from `0x005382F0`, `0x00537F10`, `0x00537F70` and `0x00538320` | `0x004FEAD0` (`0x004FEE09`); `0x003A2440` (`0x003A2473`, `0x003A247F`, `0x003A248D`, `0x003A2499`), `0x003A2570` (`0x003A25A3`, `0x003A25AF`, `0x003A25BD`, `0x003A25C9`), `0x003A2690` (`0x003A26C3`, `0x003A26CF`, `0x003A26DD`, `0x003A26E9`), through `0x004FEEDE`, `0x004FEEF8`, `0x004FEF12`; `0x003A56F0` (`0x003A57FF`-`0x003A581F`, `0x003A5930`-`0x003A593C`, `0x003A666E`-`0x003A668A`, `0x003A6717`, `0x003A6747`-`0x003A6781`, `0x003A6884`-`0x003A68A6`) |
| `0x02CA80D0` | `vec` | 0 (zero-filled tail of `.data`) | row 0 of the aim matrix | `0x004FEAD0` (`0x004FEF1A`); `0x003A4290` (`0x003A43BC`, `0x003A536B`, `0x003A5437`, `0x003A540C`, `0x003A540F`), through `0x00537C50`, `0x00537EE0`, `0x00537F40` and `0x00538780` | `0x00397910` (`0x00397966`, through `0x004FEF45`) |
| `0x02CA80E0` | `vec` | 0 (zero-filled tail of `.data`) | row 1 of the aim matrix | `0x004FEAD0` (`0x004FEF25`); `0x003A4290` (`0x003A43C3`, `0x003A5372`, `0x003A543E`, `0x003A5413`, `0x003A5417`), through the same four queries | `0x00397910` (`0x0039796E`, through `0x004FEF45`) |
| `0x02CA80F0` | `vec` | 0 (zero-filled tail of `.data`) | row 2 of the aim matrix | `0x004FEAD0` (`0x004FEF30`); `0x003A4290` (`0x003A43CB`, `0x003A537A`, `0x003A5446`, `0x003A541B`, `0x003A541F`), through the same four queries | `0x00397910` (`0x0039797F`, through `0x004FEF45`) |
| `0x02CA8100` | `vec` | 0 (zero-filled tail of `.data`) | row 3 of the aim matrix, the move: `(0, 0, 0, 1)` in modes 2 and 3 | `0x004FEAD0` (`0x004FEF3B`; `(0, 0, 0, 1)` at `0x004FECDF`, `0x004FED01`, `0x004FED23`, `0x004FED45`, `0x004FED81`, `0x004FEDA3`, `0x004FEDC5`, `0x004FEDE7`); `0x003A4290` (`0x003A43D3`, `0x003A43ED`, `0x003A5382`, `0x003A5423`, `0x003A5427`, `0x003A5454`, `0x003A5467`, `0x003A5489`, `0x003A54F1`, `0x003A54FC`, `0x003A5501`), through the same four queries | `0x003A4290` (`0x003A43DD`, `0x003A43E8`, `0x003A43F8`, `0x003A545E`, `0x003A5484`); `0x00397910` (`0x0039798E`, through `0x004FEF45`) |

### Timeline tracks

The instance's block at `+0x130` (`[0x02EBEFB0]`) holds sixteen timeline players. `0x003A7050` steps
each through `0x00332750` after the emitter step and frees a player whose step returns 0¹. A player's tracks are stepped by `0x0046E990(track, dt, slot)`, built from
the `0x600` record's sub-entries; a track's event list is at the sub-entry's `+0x20` (count byte
`+3`, 0 meaning 64), filled by `0x0046F380`, which frees the slot's old event first.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00333350`, `0x003697F0` |

</details>

When the checks at `0x00332A07`-`0x00332A39` pass, the player step `0x00332750` sets bit `0x4` of the player's `+0x90` on the
first such step¹. On later steps it counts the player's `+0xA0` up and returns 0 once the count reaches
the limit `0x02EC0F90`, so the player is freed².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00332A61` |
| ² | `0x00332A3B`-`0x00332A5C` |

</details>

`0x02EC0F90` (`i32`, 0 at start, zero-filled tail of `.data`) is set by `0x003333D0`¹, which `0x001EDDC0` calls
at `0x001EDE52`, to the frame-time factor `0x01DFE0B8` times 30.0², `(int)([0x01DFE0B8] × 30.0) << 2`,
truncated and shifted left by 2 (`cvttss2si`, `shl eax, 2`; `0x003333D0`-`0x003333E4`): 120 in this build. `0x00332750`
reads it at `0x00332A52`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003333E7` |
| ² | `0x008F8D80` |

</details>

`0x0046EE30(track, sub-entry, id, byte)` fills a new track and `0x0046EFD0(track, slot)` starts it at
time 0. `0x0046EFD0` creates the path objects the sub-entry lists¹, runs every
enabled subtype-2 event through `0x003B8670`, and fires the time-0 events: subtype 1 births an
emitter², first creating its path objects with `0x0046EF10`, and subtype 3 runs
`0x004FF2C0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8240`, `0x003A8020` |
| ² | `0x003A8AE0` |

</details>

The fill stores the sub-entry at `+0x00`, the id in the word `+0x08` and the byte at `+0x10`, zeroes the word `+0x0A`,
the dword `+0x0C` and the word `+0x12`, and keeps the answer of `0x00250000` at `+0x160`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046EE36`-`0x0046EE57` |

</details>

`0x0046E990` adds `dt` to the track's time `+0xC`. It keeps two lists the events start: vibrations
(count `+0x12`, `0x40` bytes each from `+0x20`) and a second kind of channel (count `+0x13`, 16
bytes each from `+0x120`). It then fires the events:

- subtype 2 once its start `+8` is reached, while the time is 0 or the whole time `+0xA` from the
  last step is below its end `+0xC`; if the player was freed meanwhile it returns 0;
- subtype 1 once, when the start is reached and the whole time from the last step is below it;
- subtype 3 from the start to its end, plus 1 in the half-rate cadence.

An event's byte `+5` bit `0x1` enables it; with bits `0x6` equal to 1 it also needs bit `track byte
+0x10` of the instance's word `+0xC`.

- `0x004FF2C0(event, track)` dispatches on the subtype: 0 and 1 to `0x00538820`, 2 to `0x003B8670`, 3 to
  `0x005372D0`. `0x004FF320(event)` prepares a newly loaded event and returns the address after it:
  subtype 0 is `0x10` bytes, 1 goes to `0x005388F0` (`0x20`), 2 to `0x003B9FB0`, 3 to `0x005375B0`
  (`0x20`). `0x003B9FB0(event)` calls `0x004FF2B0(event)` and returns the event `+0x14 + 0x10 x` its byte `+0x11`
 ¹.
- `0x00538820` births the emitter record `+0x10` with definition `+0x12` once the track has reached
  the start `+8`; with bit `0x1` of `+0x14` the key gets the event byte in its high byte and
  `0x0046EF10` creates the path objects first.
  An event whose word `+0x10` is 0 births nothing².
  - The birth is `0x003A8AE0(record, definition, duration, time offset, key, event byte +0, 0)`: the duration is the end
    `+0xC` less the start `+8`, or 0 when the event's byte `+2` is set, and the time offset is the track's time `+0xC`
    less the start³.
  - The key starts as the track's word `+8`⁴, and `0x0046EF10` is called with the track, the emitter
    record's pointer, the qword at `[[0x02EBEF90]] + 8 x` the event's word `+0x10`, and the event byte
   ⁵.
- `0x005372D0` starts a vibration when the track is within one frame after the start and fewer than
  four run: the kind-`0x58` pattern record at `+0x1C` (resolved by `0x005375B0` from slot byte
  `+0x10`) goes to a slot⁶ with a level from `0x00537410` / 127.
- `0x0046EDD0` (called by `0x00377230`) and the vibration loop of `0x0046E990` stop a finished vibration⁷ and
  otherwise set its scale from `0x00537410` / 127⁸. `0x0046EE70` stops a track's
  vibrations and channels. It does nothing for a null track.
  - It calls `0x0035B1A0` on the dword of each of the byte `+0x12` records, `0x40` apart from `+0x2C`
   ⁹, and then walks the byte `+0x13` entries of `0x10` bytes from `+0x121`: kind 1 calls
    `0x003EA3E0(dword +0x0B, 0)`, kind 2 calls `0x003EA3E0(0, dword +0x07)`, and every entry's kind byte is zeroed
   ¹⁰.
  - `0x0046F330` resets a sub-entry: `0xC0000000` at `+0` and 192 null slots.
- `0x0046EF10(track, record, byte)` creates the path object of an emitter record whose byte `+0x283`
  is above 1 (`+0x286`) when it does not exist, and recurses into the record's eight spawn slots
  (`+0x288`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B9FB9`-`0x003B9FCA` |
| ² | `0x00538830`-`0x00538837` |
| ³ | `0x00538887`-`0x005388D6` |
| ⁴ | `0x0053885C` |
| ⁵ | `0x00538862`-`0x00538882` |
| ⁶ | `0x0035B2F0`, `0x0035B580` |
| ⁷ | `0x0035B1A0` |
| ⁸ | `0x0035B550` |
| ⁹ | `0x0046EE8F`-`0x0046EEB4` |
| ¹⁰ | `0x0046EEBB`-`0x0046EEF5` |

</details>

### The track slots

A player holds sixteen track pointers at `+0x00`–`+0x78`, its `0x600` record at `+0x80`, a flag
byte `+0x90`, a target cursor `+0x91` and a running track counter `+0x92`. The record lists its
sub-entries as encoded pointers at `+0x2C + 4 × n`¹: byte `+1` and bytes `+2`–`+7` name
the sub-entries a start opens, byte `+9` the one opened per target, and bytes `+0x0A` onward the
one each signal opens.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0020E600` |

</details>

`0x0020E610(word)` is the null test of such an encoded word, `word == 0`; its only caller, the
type-`0x91` birth arm `0x00459420` ([Effect element types](effect-element-types.md)), uses it to pass over empty words
of the table at `+0x2B0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00459566`, `0x0045957B` |

</details>

- `0x003331A0(player, sub-entry, target)` publishes the player at `0x02EC0F88`, allocates a `0x170`-byte
  track¹ into the first empty pointer, fills it with `0x0046EE30(track, sub-entry,
  counter, target)`, clears its byte `+0x11` and starts it²; a start that returns 0
  frees the track³. A target of −1 becomes 0 unless bit `0x1` of `+0x90` is set.
- After a non-null sub-entry, the counter `+0x92` goes up by one whether or not a slot was free; a null
  sub-entry does nothing at all.
- `0x00333280(player, sub-entry, n)` does the same with two differences. It always passes a target of −1
 ⁴ and never applies the `+0x90` test, so the −1 is never turned into 0. It also stores `n` in
  the track's byte `+0x11`, the byte `0x003333F0` compares when a script waits on trigger `n`.
- `0x003337B0(player)`, the start, frees all sixteen tracks, then opens the sub-entries of bytes
  `+1`–`+7` whose delay words (`+0x18`, `+0x1A`–`+0x24`) are 0 through `0x003331A0`, and, with bit `0x1`
  of `+0x90` set and word `+0x26` 0, one track of byte `+9` for the next target from `+0x91` that
  `0x003A3E30` finds, stepping `+0x91` past it.
- `0x0024FE70(instance, n)`, the signal, makes the instance current. Without a player it starts a state-2 instance
  (`0x003A74F0`, with `0x02092720` set while `n` is non-zero) and sets state 1, or attaches one to a state-1 or state-7
  instance⁵ and, when that yields a player, sets state 1 and `+0x378` bit `0x400`. Without a player
  afterwards, or in any other state, it returns 0.
- With a player, `0x0024FE70` then opens the sub-entry of record byte `+0x0A + n` on the first player through
  `0x00333280` and returns 1, or 0 when that byte is 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0036A190` |
| ² | `0x0046EFD0` |
| ³ | `0x0046EE70`, `0x003697F0` |
| ⁴ | `0x003332D9` |
| ⁵ | `0x003A7460` |

</details>

A track's word `+8` is the counter value it was given¹, and the emitters its events
birth keep it at `+0x1C`². The battle effect program stops tracks by that key through `0x00333640(player,
track, frames)`: below 2 frames it frees the track at once and every emitter with its key³; otherwise it stores the key at instance `+0x37C`, the frames at `+0x358`
and `+0x35A`, 1.0 at `+0x35C`, and sets bit `0x2000` of `+0x368` (clearing `0x1000`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046EE30` |
| ² | `0x00538820`, `0x003A8AE0`, `0x0043F450` |
| ³ | `0x003336C0`, `0x003A8510` |

</details>

`0x003A7050` counts `+0x35A` down by the whole part of `dt` while bit `0x1000` or `0x2000` is set, keeping the fraction
left, `+0x35A / +0x358`, at `+0x35C`. At 0, bit `0x2000` frees through `0x00333740(player, key)`
the first track with the
key and every emitter with it¹; bit `0x1000` frees through `0x003334B0(player, key)`
every track and emitter without it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A8510` |
| ² | `0x003A8660` |

</details>

Each set bit takes its own subtraction¹. The test is a 16-bit compare with zero², so a count that steps past 0 wraps to a high word and does not fire on that step.
At 0 the key `+0x37C` goes to every player that is set, and the bit is cleared³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A708D`, `0x003A713D` |
| ² | `0x003A70A2`, `0x003A7152` |
| ³ | `0x003A70DF`, `0x003A718F` |

</details>

`0x003A7050(dt)` runs those countdowns first, then the emitter step `0x003A8390(dt)`¹. It adds `dt`
to the float `+0x84` of the `+0x130` block, steps the players, and stores the whole part of `+0x84` in
`+0x80`². It returns 1 when any of the sixteen slots held a player at its step, whether that
step returned non-zero or returned 0 and the player was freed³, or when the
first node `+8` of the `+0x1B8` block is set, and 0 otherwise⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A71D3` |
| ² | `0x003A71D8`-`0x003A726F` |
| ³ | `0x003A720E`, `0x003A721A`, `0x003A7247` |
| ⁴ | `0x003A7275`-`0x003A728D` |

</details>

### Moving the owner actor

Opcodes `0x1C` and `0x1D` of the battle effect program `0x003B8670` (cases `0x003B8EBD` and `0x003B8FB2`) move the actor
that owns the current instance: `0x003588B0` of the instance's `+0x08`, or of the slot-0 target `[0x02096A20]` when
`+0x378` bit `0x200` is set¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B8EBD`-`0x003B8EDA` |

</details>

The first of them in an instance, while `+0x368` bit `0x80` is clear, saves the actor's position (`0x00265020` into `0x02092180`-`0x02092188`), its facing¹ and its `+0x08`
bit `0x8` and `+0x09` bit `0x40`, the bits `partyusecharhit` sets
([party verbs](../Scripts-And-Script-Commands/party-verbs.md)). It then calls `0x003B7E10(0)` unless `+0x368` bit
`0x100` is set, and sets bit `0x80`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00265200` |
| ² | `0x003B8EF2`-`0x003B8F68` |

</details>

- `0x1C` clears both actor bits (`0x0026A430(actor, 0)`, `0x003B8F74`), sets `0x02092190` to 1 and places the actor at the
  operand's floats `+0x04`, `+0x08` and `+0x0C` times 0.01¹.
- `0x1D` sets `0x02092190` to 1 and turns the actor to operand `+0x08` in degrees, `x 2 x π / 360`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026AF80`, `0x003B8F79`-`0x003B8F9E` |
| ² | `0x0026B5A0`, `0x003B9064`-`0x003B9081` |

</details>

`0x0024C6B0` puts the actor back. Opcode `0x1E` calls it¹, `0x003A7360` calls it while `+0x368` bit `0x80` is
set², and `0x0024C870` calls it³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B9095` |
| ² | `0x003A73BD` |
| ³ | `0x0024C8D4` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It does nothing while bit `0x80` is clear. |   |
| 2 | It clears `0x02092190` and stops there while `0x020921B0` is non-zero. | `0x0024C6C8`-`0x0024C6D9` |
| 3 | It calls `0x003B7E10(1)`. When bit `0x100` is set it clears bit `0x80` and runs the target's restore `0x0024C870` first. | `0x0024C704`-`0x0024C71A` |
| 4 | When `0x003588B0` gives the actor, it restores the two bits, the position and the facing. It clears bit `0x80` in either case. | `0x0024C73F`-`0x0024C74A`<br>`0x0026A430`, `0x0026A3A0`<br>`0x0026AF80`<br>`0x0026B5A0`<br>`0x0024C74C`-`0x0024C793` |

`0x0024C870` restores the target actor the same way from `0x020921A0`-`0x020921BC`, clearing `0x020921B0`. It stops while
`0x02092190` is non-zero¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024C88D`-`0x0024C89E` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x0209218C` | `u32` | 0 (zero-filled tail) | the owner actor's saved `+0x08` bit `0x8` (`0x00263F70`); `0x0026A430` puts it back into `+0x08` bit `0x8` and `+0x09` bit `0x40` | `0x003B8670`: opcode `0x1C` (`0x003B8F33`), opcode `0x1D` (`0x003B9028`); `0x0024C970`, 0 (its `0x1670`-byte clear from `0x020910A0`, `0x0024C983`) | `0x0024C6B0` (`0x0024C74C`) |
| `0x02092190` | `u32` | 0 (zero-filled tail) | 1 once opcode `0x1C` or `0x1D` has moved the owner actor; while it is non-zero `0x0024C870` restores nothing | `0x003B8670`, 1: opcode `0x1C` (`0x003B8F79`), opcode `0x1D` (`0x003B9064`); `0x0024C6B0`, 0 (`0x0024C6CF`); `0x0024C970`, 0 (`0x0024C983`) | `0x0024C870` (`0x0024C88D`) |
| `0x02092194` | `f32` | 0 (zero-filled tail) | the owner actor's saved facing (`0x00265200`), restored with `0x0026B5A0` | `0x003B8670`: opcode `0x1C` (`0x003B8F23`), opcode `0x1D` (`0x003B9018`); `0x0024C970`, 0 (`0x0024C983`) | `0x0024C6B0` (`0x0024C788`) |
| `0x0209219C` | `u32` | 0 (zero-filled tail) | the owner actor's saved `+0x09` bit `0x40` (`0x00263E70`), restored with `0x0026A3A0` after `0x0209218C` | `0x003B8670`: opcode `0x1C` (`0x003B8F3E`), opcode `0x1D` (`0x003B9033`); `0x0024C970`, 0 (`0x0024C983`) | `0x0024C6B0` (`0x0024C75A`) |
| `0x020921AC` | `u32` | 0 (zero-filled tail) | the target actor's saved `+0x08` bit `0x8` (`0x00263F70`); `0x0026A430` puts it back into `+0x08` bit `0x8` and `+0x09` bit `0x40` | `0x0024B6F0` (`0x0024B76B`); `0x0024C970`, 0 (`0x0024C983`) | `0x0024C870` (`0x0024C8F9`) |
| `0x020921B4` | `f32` | 0 (zero-filled tail) | the target actor's saved facing (`0x00265200`), restored with `0x0026B5A0` | `0x0024B6F0` (`0x0024B75B`); `0x0024C970`, 0 (`0x0024C983`) | `0x0024C870` (`0x0024C935`) |

### The method tables

Every per-type behaviour is a switch on the element's type byte. Five tables cover the main range
and five more the sub-range `0x42`–`0xAB`, which each main table reaches through its default arm.

| Method | Main dispatcher | Key | Sub-range dispatcher |
|---|---|---|---|
| birth | `0x002F3BC0` | element `+0` | `0x0043EBF0` |
| update | `0x002F3910` | element `+0` | `0x0043EAB0` |
| draw | `0x002F4020` | element `+0` minus 1 | `0x0043ED30` |
| setup | `0x005004C0` | definition `+0x44` | `0x00538910` |
| release | `0x002F31C0` | element `+0` minus `0x40` | `0x0043E9C0` |

Decoded from the jump tables: 47 types have main birth, update and setup arms, 46 a draw arm and 6 a
release arm; 18 types have sub-range arms (9 with a release). 65 types have an arm somewhere, with
248 distinct handlers; the per-type list is on [effect element types](effect-element-types.md).

`0x005004C0(definition, value)` runs once per definition at load, from the `0xA00` record handlers `0x003A99F0`¹ and `0x003A9A70`², with the chunk's bias `0x02EBB738` plus the definition's low 32 bits as
`value`. The relocation walk `0x003A9BA0` runs it again for every stored definition except the one at id 0 each time a
moved source is repaired, with the rebased definition and the 32-bit delta³. The switch hands `edx` to the
arm unchanged⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A9A49` |
| ² | `0x003A9AAD` |
| ³ | `0x003A9BD9` |
| ⁴ | `0x005004C0`-`0x005006AC` |

</details>

The setup arm also fixes what a definition draws. From a started `0x600` record to its pictures:

- `0x003337B0` opens the sub-entries that the record's bytes `+1` to `+7` name. An event of subtype 0 or 1 reaches
  `0x00538820`, which births emitter `+0x10` with definition `+0x12` through `0x003A8AE0` (see "Timeline tracks").
- The setup arm for the definition's type `+0x44` binds its sprite rows with `0x003AA280(0, kind, number)`. Two
  adjacent bytes name the kind-`0x50` rows and the kind-`0x51` frame sequence:
  - type `0x02`: `+0x184` and `+0x185`¹;
  - type `0xA1`: `+0x1B0` and `+0x1B1`²;
  - types `0x84` and `0x96`: `+0x230` and `+0x231`³.
  - Both first run `0x00500470` on the record and rebase its tracks by their second argument. `0x00539980` rebases
    `+0x80`, `+0xC0` and `+0x100`⁴, `+0x140`⁵ and `+0x190`, `+0x1A0`, `+0x1B0` and `+0x1D0`
   ⁶, stores the two bound records (`0x0020E620` of each `0x003AA280` answer) at `+0x234` and `+0x238`, and
    returns the record `+ 0x240`⁷.
  - `0x0053A790` rebases `+0x80` and `+0x110`⁸, `+0xC0`⁹ and `+0x160`¹⁰, stores the
    two bound records at `+0x208` and `+0x20C`, and returns the record `+ 0x210`¹¹.
- Types with [draw-source blocks](effect-element-types.md#draw-source-blocks) bind through `0x00431610`. Type `0xA2`'s
  setup `0x0053A840` has four blocks, from `+0x410`.
- The first loader of a kind-`0x50` record, `0x00502CB0`, reads in order:
  - a `u16` row count, a count of texture numbers (byte `+2`, `0x00502CD6`), a count of palette numbers (byte `+3`,
    `0x00502CDD`) and a dword;
  - the `0x70`-byte rows¹²;
  - the texture numbers, each resolved as a kind-`0x52` record¹³;
  - the palette numbers, as kind `0x53`¹⁴.
- It copies each row into a `0x90`-byte [sprite row](effect-element-types.md#sprite-row-helpers):
  - `+0x00` to `+0x5F` as they are: the four corners as x, y, z, w, then four u, v pairs from `+0x40`;
  - the colour dword `+0x60`¹⁵;
  - the word pair `+0x64` to `+0x68`¹⁶;
  - the dword `+0x6C` to `+0x70`¹⁷, whose second byte (`+0x71`) is the texture.
- Type `0xA3` (`NhElementType_VRAIN2`) binds no record. Its setup `0x0054EE70`¹⁸ only rebases
  four track groups.
  - Its draw `0x00524A50` builds its packet with `0x00544A50`¹⁹, which copies the `0x130`-byte template at
    `0x02AEA270`²⁰.
  - `0x004DC6B0` fills the template at start-up²¹. The template unpacks 14 quadwords from `+0x20`
   ²², and the first of them is a GIF tag: PRIM `0x49` (line, Gouraud shading, alpha blending, texture
    off), packed, with the registers RGBAQ, XYZF2, RGBAQ, XYZF2²³.
  - The values the template starts with²⁴: 4090.0 at `+0x30` and `+0x34`, the dword `0x4B7FFF28`
    at `+0x38` and 0.98 at `+0x3C`; 200 at `+0x40`; 10.0, 1.0, 20.0 and 0.6 at `+0x50` to `+0x5C`; 250 at `+0x60`;
    `0x80` in each of the five dwords `+0x6C` to `+0x7C`; an identity matrix at `+0x80` to `+0xBC`; and 0, 0, 0, 1.0
    at `+0xC0` to `+0xCC`.
  - After the payload the template sets the registers ALPHA_1 to `0x48` and TEST_1 to `0x53001` through an A+D tag of
    2²⁵, and ends with the commands `0x15000000`, `0x11000000` (the answer of `0x004DC8B0`, which
    leaves `edx` at the 0 of `0x004DC704`) and 0, `0x50000001` with a tag of `0x8000`, and `0x13000000`
   ²⁶.
  - `0x004DB270` sends each batch of the template's routine `0x004DB350` under that tag, with bit `0x8000` set
   ²⁷. So the type's drops are drawn as untextured coloured lines.
  - Birth `0x00524800` allocates definition `+0x1A0` drops and copies the definition's `+0x1A4` and `+0x1C0` onwards
    to the element. Each step `0x00524C20` moves the drops with `0x00543E80(element + 0x230, emitter position)`
   ²⁸.
  - Before the move the step samples the definition's track `+0x80` at the element's frame `+0x44`²⁹ into
    `+0x1F4`, and the tracks `+0x120` and `+0x160`³⁰ into `+0x2A0` and `+0x2B0`³¹.
  - The emitter position is the emitter's `+0x30`, `+0x34` and `+0x38` with a w of 1.0, or the 16 bytes at `0x008C5FD0`
    for an element with no emitter at `+0x10`, and is kept at the element's `+0x70`³². After the
    move it calls `0x003A8950(2, element)`³³.
  - A drop restarts once its y is at or below definition `+0x1A4` plus the emitter's y³⁴,
    `y <= [definition + 0x1A4] + emitter.y`. It restarts at definition `+0x1C0` plus the emitter's y plus a random
    fraction of `+0x1C4`: `y = [definition + 0x1C0] + emitter.y + r × [definition + 0x1C4]`, with `r` the value
    `0x003D8E50(1.0)` returns³⁵.
  - y is the height: [battle locomotion](../Movement-And-Pathfinding/battle-locomotion.md) sets a point's y to the
    ground height plus its height above the ground³⁶.
  - In `ozm0101.efb` the three elements restart their drops 6.0 to 8.0, 5.0 to 6.0 and 12.0 to 15.0 above the
    emitter, and recycle them at 2.0, 2.5 and 10.0 below it. So the drops move down.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00538AB0`, `0x00538B0A`-`0x00538B3B` |
| ² | `0x0053A790`, `0x0053A7DC`-`0x0053A80D` |
| ³ | `0x00539980`, `0x00539A04`-`0x00539A35` |
| ⁴ | `0x00430AF0` |
| ⁵ | `0x0042FCF0` |
| ⁶ | `0x004304F0` |
| ⁷ | `0x0053998F`-`0x00539A4D` |
| ⁸ | `0x00430AF0` |
| ⁹ | `0x0042FCF0` |
| ¹⁰ | `0x004304F0` |
| ¹¹ | `0x0053A79F`-`0x0053A825` |
| ¹² | `0x00502D76` |
| ¹³ | `0x00502DD4`-`0x00502DE0` |
| ¹⁴ | `0x00502E54`-`0x00502E60` |
| ¹⁵ | `0x00502D60` |
| ¹⁶ | `0x00502D6D` |
| ¹⁷ | `0x00502D7E` |
| ¹⁸ | `0x00538910`, `0x0053894B` |
| ¹⁹ | `0x00524BD4` |
| ²⁰ | `0x00544A82` |
| ²¹ | `0x0037E2EC`-`0x0037E2F3` |
| ²² | `0x004DC6FD` |
| ²³ | `0x004DC70F`, `0x004DC716` |
| ²⁴ | `0x004DC724`-`0x004DC7FE` |
| ²⁵ | `0x004DC808`-`0x004DC848` |
| ²⁶ | `0x004DC853`-`0x004DC88A` |
| ²⁷ | `0x004DB287`, `0x004DB320` |
| ²⁸ | `0x00524CEF`-`0x00524CF6` |
| ²⁹ | `0x0042FDB0` |
| ³⁰ | `0x00430B90` |
| ³¹ | `0x00524C45`-`0x00524C92` |
| ³² | `0x00524C9A`-`0x00524CEA` |
| ³³ | `0x00524D03` |
| ³⁴ | `0x005441C0`-`0x005441CD` |
| ³⁵ | `0x005441F4`, `0x005442B4`-`0x005442CC` |
| ³⁶ | `0x0033A97C`-`0x0033A990` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

Effect instance (`0x3B0`, `0x0024B270`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u8` |  | kind (the group and the list `0x020910F0`[kind]) |
| `+0x120` | `...` |  | block published at `0x02EBEF98` |
| `+0x130` | `...` |  | block published at `0x02EBEFB0` |
| `+0x1B8` | `u32` |  | frame stamp |
| `+0x1C0` | `...` |  | first emitter |
| `+0x2E0` | `...` |  | cull record (first byte `0xFF`: use the definition's) |
| `+0x340` | `void*` |  | effect context |
| `+0x348` | `void*` | next |  |
| `+0x350` | `...` | previous |  |
| `+0x36A` | `u16` |  | flags: bit `0x1` draws every emitter; mask `0x7000` the target-lookup selector (3: `0x0036E620`), read as a word by `0x003A4220` (`0x003A4234`) and `0x003A40F0` (`0x003A4118`) and set by `0x0024F8D0` (`0x0024F90B`-`0x0024F916`) |
| `+0x378` | `u16` |  | high nibble: display layer |
| `+0x3A8` | `u16` |  | stamp from `0x00181DD0`() |

Emitter:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x008` | `void*` |  | next emitter |
| `+0x024` | `u32` | births |  |
| `+0x028` | `u32` |  | emission limit (frames) |
| `+0x02C` | `f32` | age |  |
| `+0x030` | `i32` |  | whole frame |
| `+0x034` | `f32` |  | last firing |
| `+0x0A0-0x0F0` | `...` |  | sampled spawn values (`+0x0F0` colour) |
| `+0x100` | `void*` |  | emitter record (`0x800`) |
| `+0x108` | `...` |  | element definition (`0xA00`) |
| `+0x118` | `void*` |  | active head |
| `+0x120` | `...` |  | free head |
| `+0x128` | `...` |  | active tail |
| `+0x130` | `void*` |  | parent element |
| `+0x139` | `u8` |  | stop emitting |

Element:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u8` |  | type (from definition `+0x44`) |
| `+0x001` | `u8` |  | flags: bit `0x1` draw skip |
| `+0x002` | `u16` |  | draw counter |
| `+0x008` | `void*` | emitter |  |
| `+0x010` | `...` | parent |  |
| `+0x018` | `...` |  | emitter record |
| `+0x020` | `...` | definition |  |
| `+0x028` | `void*` | previous |  |
| `+0x030` | `...` | next |  |
| `+0x038` | `u32` |  | frame stamp at the last update |
| `+0x03C` | `f32` | age |  |
| `+0x040` | `i32` |  | whole age |
| `+0x044` | `i32` |  | track frame |
| `+0x048` | `i32` | updates |  |
| `+0x04C` | `i32` |  | lifetime (0: no lifetime) |
| `+0x060` | `...` | position |  |
| `+0x1D0` | `i32[8]` |  | last firing per spawn slot (-1 unfired) |
| `+0x1F0` | `u32` |  | colour (`0x80808080` neutral) |
| `+0x224` | `u16` |  | hold word from `0x00250000`() |

</details>

## Operations

Per simulation step, one emitter step per emitter of the seven updated kinds, and one base update
per live element.

## State

<details>
<summary>Show the state it keeps</summary>

The instance lists `0x020910F0`, the current instance `0x02F97348` and context `0x02F97340`, the table
pointers `0x02EBEF70`–`0x02EBEFB0` and the current emitter `0x02EBEF80`.

The draw state `0x0024FCF0` publishes is the start of a block, `0x02096800`-`0x02096D2B`, that the start-up reset
`0x00259250` returns to its boot values ([start-up constants](../Engine-Core/startup-constants.md)). Other
pages name other words of it: the effect program's flags `0x020968C8`
([effect file loading](effect-file-loading.md)), the target slots `0x02096A20`-`0x02096B34`
([effect anchors and targets](effect-anchors-and-targets.md)), and the chunk words `0x02096B40` and `0x02096BA4`
([effect files](effect-files-efx-efb.md)).

The scale is `0x02096810`-`0x0209681C`. `0x0024FCF0` copies the instance's
`+0x320` into it and multiplies it by `+0x39C`, `[0x02096810 + 4i] = [instance + 0x320 + 4i] × [instance + 0x39C]`¹. It then sets w to 1.0², as `0x0024C060` also does³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A2B20`, `0x0024FD0B`-`0x0024FD29` |
| ² | `0x0024FD3B` |
| ³ | `0x0024C212` |

</details>

`0x003A2B20(vector, s)` multiplies all four lanes in place, `vector[i] = vector[i] × s` for lanes 0 to 3, with `s`
broadcast by `shufps xmm0, xmm0, 0` (`0x003A2B43`; `mulps` at `0x003A2B47`, stored at `0x003A2B51`), and leaves copies
in the
PS2 register state: `v0`¹ takes the bits of `s` sign-extended to 64 bits²,
`vf21`³ the 16 bytes of `v0`⁴ and `vf20`⁵ the product⁶. The rows give the words this page owns:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x022D8F30` |
| ² | `0x003A2B29`-`0x003A2B2E` |
| ³ | `0x022D92F0` |
| ⁴ | `0x003A2B35`-`0x003A2B3C` |
| ⁵ | `0x022D92E0` |
| ⁶ | `0x003A2B4A` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02096814` | `f32` | 0 (zero-filled tail) | the scale's y: `0x0024C060` scales the effect matrix `0x02AEEA20` by it (`0x0039ADE0`, called at `0x0024C21A`), and the anchor queries divide a point's y by it | `0x0024FCF0` (`0x0024FD12`, 16 bytes, then `0x003A2B20` at `0x003A2B51`); `0x00259250`, 1.0 (`0x00259303`) | `0x003A2B20` (`0x003A2B26`, from `0x0024FD29`); `0x0039ADE0` (`0x0039AE19`-`0x0039AE4B`, from `0x0024C21A`); `0x003A4290` (`0x003A456F`, `0x003A479E`); `0x003A56F0` (`0x003A5914`, `0x003A5B3E`) |
| `0x02096818` | `f32` | 0 (zero-filled tail) | the scale's z, used the same way | `0x0024FCF0` (`0x0024FD12`; `0x003A2B51`); `0x00259250`, 1.0 (`0x0025930D`) | `0x003A2B20` (`0x003A2B26`); `0x0039ADE0` (`0x0039AE5A`-`0x0039AE82`); `0x003A4290` (`0x003A4581`, `0x003A47AB`); `0x003A56F0` (`0x003A5922`, `0x003A5B52`) |
| `0x02096844` | `u8` | 0 (zero-filled tail) | the byte after the word `0x02096840`, which `0x0024FCF0` sets from the instance's `+0x330`; the reset sets it to 0 | `0x00259250`, 0 (`0x00259358`) | no instruction names it |
| `0x02096884` | `u8[8]` | 0 (zero-filled tail) | eight bytes the reset sets to `00 10 01 01 00 00 00 00`. Byte `0x02096885` (`0x10`) and `0x0209688C` decide whether the `0x42` pool's step `0x003D8190` runs after the effect updates. Byte `0x02096887` (1) makes the effect-camera chunk submit the camera record `0x02096D30` | `0x00259250` (`0x00259295`, one 8-byte store) | `0x00258D70` (`0x00258E1B`, `0x02096885`); `0x00258E40` (`0x00258E8A`, `0x02096885`); `0x003ED8A0` (`0x003ED965`, `0x02096887`) |
| `0x0209688C` | `u8` | 0 (zero-filled tail) | with the low nibble of `0x02096885`: the field step and the menu step run `0x003D8190` when that nibble is 0 or this byte is non-zero (`0x00258E1B`-`0x00258E2D`, `0x00258E8A`-`0x00258EA0`); the reset leaves the nibble 0 | `0x00259250`, 0 (`0x002592F3`) | `0x00258D70` (`0x00258E24`); `0x00258E40` (`0x00258E93`) |
| `0x0209688E` | `u32` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x002592A0`) | no instruction names it |
| `0x02096892` | `u32` | 0 (zero-filled tail) | set to `0x200` by the reset | `0x00259250` (`0x002592AA`) | no instruction names it |
| `0x02096896` | `u16` | 0 (zero-filled tail) | set to `0x8040` by the reset | `0x00259250` (`0x002592B4`) | no instruction names it |
| `0x020968A0` | `f32[4]` | 0 (zero-filled tail) | set to (0, 0, 0, 1.0) from `0x008C5FD0` by the reset | `0x00259250` (`0x00259269`) | no instruction names it |
| `0x020968B4` | `u32` | 0 (zero-filled tail) | set to `0x80000080` by the reset, after the neutral colour `0x020968B0` | `0x00259250` (`0x002592C7`) | no instruction names it |
| `0x020968B8` | `u16` | 0 (zero-filled tail) | set to 1 by the reset | `0x00259250` (`0x002592D1`) | no instruction names it |
| `0x020968E8` | `u32` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x002592E6`) | no instruction names it |
| `0x020968EC` | `u16` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x002592EC`) | no instruction names it |
| `0x020968EE` | `u8` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x002592E0`) | no instruction names it |
| `0x020969F0` | `u32` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x00259317`) | no instruction names it |
| `0x020969F8` | `u32` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x0025931D`) | no instruction names it |
| `0x02096A00` | `u32` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x00259323`) | no instruction names it |
| `0x02096A08` | `u32` | 0 (zero-filled tail) | set to 0 by the reset, below the target count `0x02096A20` | `0x00259250` (`0x00259329`) | no instruction names it |
| `0x02096B3C` | `u32` | 0 (zero-filled tail) | set to 0 by the reset, below the chunk word `0x02096B40` | `0x00259250` (`0x0025932F`) | no instruction names it |
| `0x02096BA0` | `u32` | 0 (zero-filled tail) | set to 0 by the reset, whose 8-byte store also clears the chunk word `0x02096BA4` ([effect files](effect-files-efx-efb.md), written by `0x003EE2D0` at `0x003EE319`, `0x003EE378`, `0x003EE395`) | `0x00259250` (`0x00259335`, 8 bytes) | no instruction names it |
| `0x02096BA8` | `u32` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x0025933C`) | no instruction names it |
| `0x02096C60` | `u8` | 0 (zero-filled tail) | flags; the reset clears bit `0x1` and keeps the rest | `0x00259250` (`0x00259260`) | `0x00259250` (`0x00259260`, the same `and`) |
| `0x02096C78` | `u32` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x00259352`) | no instruction names it |
| `0x02096D21` | `u8` | 0 (zero-filled tail) | set to 0 by the reset | `0x00259250` (`0x00259342`) | no instruction names it |
| `0x02096D24` | `f32` | 0 (zero-filled tail) | set to 0.0 by the reset, before `0x02096D28` = 1 | `0x00259250` (`0x00259285`) | no instruction names it |
| `0x02F8F320` | `u32` | 0 (zero-filled tail) | set to 1 by the field step `0x00258D70` and the menu step `0x00258E40` before they update the effects | `0x00258D70`, 1 (`0x00258DC1`, `edi` = 1 from `0x00258D95`); `0x00258E40`, 1 (`0x00258E74`) | no instruction names it |

The kind lists `0x020910F0[kind]` are eight-byte heads, cleared with the rest of `0x020910A0`-`0x0209270F` by `0x0024C970`
(`0x0024C983`, and the 8-byte stores `0x0024C9F0`-`0x0024CA2F`). The head of kind 3 is also read by name:

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02091108` | `void*` | 0 (zero-filled tail) | the head of the kind-3 list, `0x020910F0[3]`; the frame's draw setup `0x0024D540` walks it in draw 0 and makes each instance's context `+0x340` current at `0x02F97340` and the instance itself at `0x02F97348` in turn (`0x0024D573`-`0x0024D690`) | `0x0024C970` (`0x0024CA05`, `0x0024C983`); as the head of kind `kind`: `0x0024B270` (`0x0024B35A`), `0x0024C3C0` (`0x0024C3FB`), `0x0024C460` (`0x0024C531`), `0x0024DB80` (`0x0024DBF1`), `0x0024E7D0` (`0x0024E841`), `0x0024F4D0` (`0x0024F540`), each through `0x020910A0` + `0x50`; the unlinks `0x0024EE10` (`0x0024EE32`) and `0x0024EE60` (`0x0024EEA5`, through the head's address `0x0024EE72`) | `0x0024D540` (`0x0024D573`); as the head of kind `kind`: `0x0024B270` (`0x0024B324`), `0x0024C3C0` (`0x0024C3CD`), `0x0024C460` (`0x0024C47A`), `0x0024DB80` (`0x0024DBAA`), `0x0024E7D0` (`0x0024E7FA`), `0x0024F4D0` (`0x0024F4FA`), through `0x020910A0` + `0x50`; `0x0024B9B0` (`0x0024BA12`), `0x0024D050` (`0x0024D070`, walking every head from `0x0024D05F`), `0x0024D370` (`0x0024D38B`), `0x0024E210` (`0x0024E225`), `0x0024E2F0` (`0x0024E313`), `0x0024E6D0` (`0x0024E6F6`), `0x0024EE60` (`0x0024EE76`), `0x0024F680` (`0x0024F696`), `0x0024F8D0` (`0x0024F8E1`), `0x0024F920` (`0x0024F938`), `0x0024FDA0` (`0x0024FDBF`) |
| `0x020910B0` | `void*` | 0 (zero-filled tail) | `0x020910A0[2]`, the head of the kind-2 context list (a context's kind is its byte `+0`) | `0x0024C970`, 0 (`0x0024C983`, the `0x1670`-byte clear; `0x0024C9B8`); `0x0024B3A0` (`0x0024B457`); `0x0024F410` (`0x0024F438`); `0x0024C550`, 0 (`0x0024C5C1`) | `0x0024B3A0` (`0x0024B438`); `0x0024F610` (`0x0024F61F`); `0x0024C550` (`0x0024C5A0`); `0x0024C640` (`0x0024C658`, which walks kinds 1 to 7 and 9) |
| `0x020910B8` | `void*` | 0 (zero-filled tail) | `0x020910A0[3]`, the head of the kind-3 context list (a context's kind is its byte `+0`) | `0x0024C970`, 0 (`0x0024C983`, the `0x1670`-byte clear; `0x0024C9BF`); `0x0024B3A0` (`0x0024B457`); `0x0024F410` (`0x0024F438`); `0x0024C550`, 0 (`0x0024C5C1`) | `0x0024B3A0` (`0x0024B438`); `0x0024F610` (`0x0024F61F`); `0x0024C550` (`0x0024C5A0`); `0x0024C640` (`0x0024C658`, which walks kinds 1 to 7 and 9) |
| `0x020910C0` | `void*` | 0 (zero-filled tail) | `0x020910A0[4]`, the head of the kind-4 context list (a context's kind is its byte `+0`) | `0x0024C970`, 0 (`0x0024C983`, the `0x1670`-byte clear; `0x0024C9C6`); `0x0024B3A0` (`0x0024B457`); `0x0024F410` (`0x0024F438`); `0x0024C550`, 0 (`0x0024C5C1`) | `0x0024B3A0` (`0x0024B438`); `0x0024F610` (`0x0024F61F`); `0x0024C550` (`0x0024C5A0`); `0x0024C640` (`0x0024C658`, which walks kinds 1 to 7 and 9) |
| `0x020910C8` | `void*` | 0 (zero-filled tail) | `0x020910A0[5]`, the head of the kind-5 context list (a context's kind is its byte `+0`) | `0x0024C970`, 0 (`0x0024C983`, the `0x1670`-byte clear; `0x0024C9CD`); `0x0024B3A0` (`0x0024B457`); `0x0024F410` (`0x0024F438`); `0x0024C550`, 0 (`0x0024C5C1`) | `0x0024B3A0` (`0x0024B438`); `0x0024F610` (`0x0024F61F`); `0x0024C550` (`0x0024C5A0`); `0x0024C640` (`0x0024C658`, which walks kinds 1 to 7 and 9) |
| `0x020910D0` | `void*` | 0 (zero-filled tail) | `0x020910A0[6]`, the head of the kind-6 context list (a context's kind is its byte `+0`) | `0x0024C970`, 0 (`0x0024C983`, the `0x1670`-byte clear; `0x0024C9D4`); `0x0024B3A0` (`0x0024B457`); `0x0024F410` (`0x0024F438`); `0x0024C550`, 0 (`0x0024C5C1`) | `0x0024B3A0` (`0x0024B438`); `0x0024F610` (`0x0024F61F`); `0x0024C550` (`0x0024C5A0`); `0x0024C640` (`0x0024C658`, which walks kinds 1 to 7 and 9) |
| `0x020910D8` | `void*` | 0 (zero-filled tail) | `0x020910A0[7]`, the head of the kind-7 context list (a context's kind is its byte `+0`) | `0x0024C970`, 0 (`0x0024C983`, the `0x1670`-byte clear; `0x0024C9DB`); `0x0024B3A0` (`0x0024B457`); `0x0024F410` (`0x0024F438`); `0x0024C550`, 0 (`0x0024C5C1`) | `0x0024B3A0` (`0x0024B438`); `0x0024F610` (`0x0024F61F`); `0x0024C550` (`0x0024C5A0`); `0x0024C640` (`0x0024C658`, which walks kinds 1 to 7 and 9) |
| `0x020910E0` | `void*` | 0 (zero-filled tail) | `0x020910A0[8]`, the head of the kind-8 context list (a context's kind is its byte `+0`) | `0x0024C970`, 0 (`0x0024C983`, the `0x1670`-byte clear; `0x0024C9E2`); `0x0024B3A0` (`0x0024B457`); `0x0024F410` (`0x0024F438`); `0x0024C550`, 0 (`0x0024C5C1`) | `0x0024B3A0` (`0x0024B438`); `0x0024F610` (`0x0024F61F`); `0x0024C550` (`0x0024C5A0`) |
| `0x020910E8` | `void*` | 0 (zero-filled tail) | `0x020910A0[9]`, the head of the kind-9 context list (a context's kind is its byte `+0`) | `0x0024C970`, 0 (`0x0024C983`, the `0x1670`-byte clear; `0x0024C9E9`); `0x0024B3A0` (`0x0024B457`); `0x0024F410` (`0x0024F438`); `0x0024C550`, 0 (`0x0024C5C1`) | `0x0024B3A0` (`0x0024B438`); `0x0024F610` (`0x0024F61F`); `0x0024C550` (`0x0024C5A0`); `0x0024C640` (`0x0024C658`, which walks kinds 1 to 7 and 9) |
| `0x02091100` | `void*` | 0 (zero-filled tail) | `0x020910F0[2]`, the head of the kind-2 instance list (linked through `+0x348` / `+0x350`) | `0x0024C970`, 0 (`0x0024C983`; `0x0024C9FE`); `0x0024B270` (`0x0024B35A`); `0x0024C3C0` (`0x0024C3FB`); `0x0024C460` (`0x0024C531`); `0x0024DB80` (`0x0024DBF1`); `0x0024E7D0` (`0x0024E841`); `0x0024F4D0` (`0x0024F540`); `0x0024EE10` (`0x0024EE32`); `0x0024EE60` (`0x0024EEA5`, through the entry's address) | `0x0024B270` (`0x0024B324`); `0x0024B9B0` (`0x0024BA12`); `0x0024C3C0` (`0x0024C3CD`); `0x0024C460` (`0x0024C47A`); `0x0024D050` (`0x0024D070`, every kind in turn); `0x0024D370` (`0x0024D38B`); `0x0024DB80` (`0x0024DBAA`); `0x0024E210` (`0x0024E225`); `0x0024E2F0` (`0x0024E313`); `0x0024E6D0` (`0x0024E6F6`); `0x0024E7D0` (`0x0024E7FA`); `0x0024EE60` (`0x0024EE76`); `0x0024F4D0` (`0x0024F4FA`); `0x0024F680` (`0x0024F696`); `0x0024F8D0` (`0x0024F8E1`); `0x0024F920` (`0x0024F938`); `0x0024FDA0` (`0x0024FDBF`) |
| `0x02091110` | `void*` | 0 (zero-filled tail) | `0x020910F0[4]`, the head of the kind-4 instance list (linked through `+0x348` / `+0x350`) | `0x0024C970`, 0 (`0x0024C983`; `0x0024CA0C`); `0x0024B270` (`0x0024B35A`); `0x0024C3C0` (`0x0024C3FB`); `0x0024C460` (`0x0024C531`); `0x0024DB80` (`0x0024DBF1`); `0x0024E7D0` (`0x0024E841`); `0x0024F4D0` (`0x0024F540`); `0x0024EE10` (`0x0024EE32`); `0x0024EE60` (`0x0024EEA5`, through the entry's address) | `0x0024B270` (`0x0024B324`); `0x0024B9B0` (`0x0024BA12`); `0x0024C3C0` (`0x0024C3CD`); `0x0024C460` (`0x0024C47A`); `0x0024D050` (`0x0024D070`, every kind in turn); `0x0024D370` (`0x0024D38B`); `0x0024DB80` (`0x0024DBAA`); `0x0024E210` (`0x0024E225`); `0x0024E2F0` (`0x0024E313`); `0x0024E6D0` (`0x0024E6F6`); `0x0024E7D0` (`0x0024E7FA`); `0x0024EE60` (`0x0024EE76`); `0x0024F4D0` (`0x0024F4FA`); `0x0024F680` (`0x0024F696`); `0x0024F8D0` (`0x0024F8E1`); `0x0024F920` (`0x0024F938`); `0x0024FDA0` (`0x0024FDBF`) |
| `0x02091118` | `void*` | 0 (zero-filled tail) | `0x020910F0[5]`, the head of the kind-5 instance list (linked through `+0x348` / `+0x350`) | `0x0024C970`, 0 (`0x0024C983`; `0x0024CA13`); `0x0024B270` (`0x0024B35A`); `0x0024C3C0` (`0x0024C3FB`); `0x0024C460` (`0x0024C531`); `0x0024DB80` (`0x0024DBF1`); `0x0024E7D0` (`0x0024E841`); `0x0024F4D0` (`0x0024F540`); `0x0024EE10` (`0x0024EE32`); `0x0024EE60` (`0x0024EEA5`, through the entry's address) | `0x0024B270` (`0x0024B324`); `0x0024B9B0` (`0x0024BA12`); `0x0024C3C0` (`0x0024C3CD`); `0x0024C460` (`0x0024C47A`); `0x0024D050` (`0x0024D070`, every kind in turn); `0x0024D370` (`0x0024D38B`); `0x0024DB80` (`0x0024DBAA`); `0x0024E210` (`0x0024E225`); `0x0024E2F0` (`0x0024E313`); `0x0024E6D0` (`0x0024E6F6`); `0x0024E7D0` (`0x0024E7FA`); `0x0024EE60` (`0x0024EE76`); `0x0024F4D0` (`0x0024F4FA`); `0x0024F680` (`0x0024F696`); `0x0024F8D0` (`0x0024F8E1`); `0x0024F920` (`0x0024F938`); `0x0024FDA0` (`0x0024FDBF`) |
| `0x02091120` | `void*` | 0 (zero-filled tail) | `0x020910F0[6]`, the head of the kind-6 instance list (linked through `+0x348` / `+0x350`) | `0x0024C970`, 0 (`0x0024C983`; `0x0024CA1A`); `0x0024B270` (`0x0024B35A`); `0x0024C3C0` (`0x0024C3FB`); `0x0024C460` (`0x0024C531`); `0x0024DB80` (`0x0024DBF1`); `0x0024E7D0` (`0x0024E841`); `0x0024F4D0` (`0x0024F540`); `0x0024EE10` (`0x0024EE32`); `0x0024EE60` (`0x0024EEA5`, through the entry's address) | `0x0024B270` (`0x0024B324`); `0x0024B9B0` (`0x0024BA12`); `0x0024C3C0` (`0x0024C3CD`); `0x0024C460` (`0x0024C47A`); `0x0024D050` (`0x0024D070`, every kind in turn); `0x0024D370` (`0x0024D38B`); `0x0024DB80` (`0x0024DBAA`); `0x0024E210` (`0x0024E225`); `0x0024E2F0` (`0x0024E313`); `0x0024E6D0` (`0x0024E6F6`); `0x0024E7D0` (`0x0024E7FA`); `0x0024EE60` (`0x0024EE76`); `0x0024F4D0` (`0x0024F4FA`); `0x0024F680` (`0x0024F696`); `0x0024F8D0` (`0x0024F8E1`); `0x0024F920` (`0x0024F938`); `0x0024FDA0` (`0x0024FDBF`) |
| `0x02091130` | `void*` | 0 (zero-filled tail) | `0x020910F0[8]`, the head of the kind-8 instance list (linked through `+0x348` / `+0x350`) | `0x0024C970`, 0 (`0x0024C983`; `0x0024CA28`); `0x0024B270` (`0x0024B35A`); `0x0024C3C0` (`0x0024C3FB`); `0x0024C460` (`0x0024C531`); `0x0024DB80` (`0x0024DBF1`); `0x0024E7D0` (`0x0024E841`); `0x0024F4D0` (`0x0024F540`); `0x0024EE10` (`0x0024EE32`); `0x0024EE60` (`0x0024EEA5`, through the entry's address) | `0x0024B270` (`0x0024B324`); `0x0024B9B0` (`0x0024BA12`); `0x0024C3C0` (`0x0024C3CD`); `0x0024C460` (`0x0024C47A`); `0x0024D050` (`0x0024D070`, every kind in turn); `0x0024D370` (`0x0024D38B`); `0x0024DB80` (`0x0024DBAA`); `0x0024E210` (`0x0024E225`); `0x0024E2F0` (`0x0024E313`); `0x0024E6D0` (`0x0024E6F6`); `0x0024E7D0` (`0x0024E7FA`); `0x0024EE60` (`0x0024EE76`); `0x0024F4D0` (`0x0024F4FA`); `0x0024F680` (`0x0024F696`); `0x0024F8D0` (`0x0024F8E1`); `0x0024F920` (`0x0024F938`); `0x0024FDA0` (`0x0024FDBF`) |
| `0x02091138` | `void*` | 0 (zero-filled tail) | `0x020910F0[9]`, the head of the kind-9 instance list (linked through `+0x348` / `+0x350`) | `0x0024C970`, 0 (`0x0024C983`; `0x0024CA2F`); `0x0024B270` (`0x0024B35A`); `0x0024C3C0` (`0x0024C3FB`); `0x0024C460` (`0x0024C531`); `0x0024DB80` (`0x0024DBF1`); `0x0024E7D0` (`0x0024E841`); `0x0024F4D0` (`0x0024F540`); `0x0024EE10` (`0x0024EE32`); `0x0024EE60` (`0x0024EEA5`, through the entry's address) | `0x0024B270` (`0x0024B324`); `0x0024B9B0` (`0x0024BA12`); `0x0024C3C0` (`0x0024C3CD`); `0x0024C460` (`0x0024C47A`); `0x0024D050` (`0x0024D070`, every kind in turn); `0x0024D370` (`0x0024D38B`); `0x0024DB80` (`0x0024DBAA`); `0x0024E210` (`0x0024E225`); `0x0024E2F0` (`0x0024E313`); `0x0024E6D0` (`0x0024E6F6`); `0x0024E7D0` (`0x0024E7FA`); `0x0024EE60` (`0x0024EE76`); `0x0024F4D0` (`0x0024F4FA`); `0x0024F680` (`0x0024F696`); `0x0024F8D0` (`0x0024F8E1`); `0x0024F920` (`0x0024F938`); `0x0024FDA0` (`0x0024FDBF`) |
| `0x02091148` | `void*` | 0 (zero-filled tail) | entry 1 of the effect callback table `0x02091140`. `0x0024F780(n, f)` stores entry `n`, and its one caller `0x0036E310` passes 0 | `0x0024C970`, 0 (`0x0024C983`; `0x0024CAD6`); `0x0024F780` (`0x0024F78A`, entry `n`) | no instruction names it |
| `0x0209216C` | `u16` | 0 (zero-filled tail) | the word after the two queue counts `0x02092168` (blocks at `0x02091150`) and `0x0209216A` (render targets at `0x02091950`), cleared by the effect init | `0x0024C970`, 0 (`0x0024C983`; `0x0024CA80`) | no instruction names it |
| `0x020925C0` | `u8` | 0 (zero-filled tail) | cleared by the effect init | `0x0024C970`, 0 (`0x0024C983`; `0x0024CADD`) | no instruction names it |
| `0x020925D0` | `u64` | 0 (zero-filled tail) | cleared by the effect init | `0x0024C970`, 0 (`0x0024C983`; `0x0024CAE3`) | no instruction names it |

</details>

## Modding notes

- An element that leaves its cull window is released at once, and its trigger-2 children stop.
  Death bursts belong in tag-3 slots, which fire on the lifetime end.
- The lifetime test uses the whole age with bit `0x1` cleared, so a lifetime is effectively rounded to
  an even frame count.

## Related

- [Effect drawing](effect-drawing.md): the display layers and the draw list.
- [Effect anchors and targets](effect-anchors-and-targets.md): anchor queries and target slots.
- [Effect file loading](effect-file-loading.md): battle effect slots and the loaded-file queue.
- [Effects on actors and scripts](effects-on-actors-and-scripts.md): numbered effects on actors and script effect slots.
- [Effect files](effect-files-efx-efb.md): the chunk streams the records come from.
- [Effect element types](effect-element-types.md): what each type does in its methods.
- [Resource ownership and disposal](../Game-Files-And-Data-Tables/resource-ownership-and-disposal.md):
  contexts, instances and their teardown.
- [Authored expressions](../Game-Files-And-Data-Tables/authored-expressions.md): the tracks the
  emitters and elements sample.
- [Frame update order](../Engine-Core/frame-update-order.md): where the update pass runs.
- [Global state accessors](../Engine-Core/global-state-accessors.md): the cadence test
  `0x001EDDA0`.
- [`action-timeline-opcodes.tsv`](action-timeline-opcodes.tsv): the opcodes of the battle effect program `0x003B8670`,
  each with the case its switch selects and the functions that case calls (128 rows).

`opcode` is the opcode in decimal (28 is `0x1C`), `case_index` the byte the switch reads for it from the table at
`0x003B994C`, and `case_address` the case it jumps to through the table at `0x003B9854`; 66 opcodes select `0x003B88F4`,
which does nothing and goes back to the loop. `callees` lists the calls of the case, each as address and name, or
`indirect` with the operand of a call through memory.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 3 calls with 2 other topics</summary>

**Damage and battle formulas** (explained on [spawn record fields](../Enemy-Spawning/spawn-record-fields.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x00384F40`](../Damage-And-Battle-Formulas/damage-formula.md) (on damage formula) |

**Rewards: EXP, LP, gil and loot** (explained on [loot drops](../Rewards-EXP-Gil-And-Loot/loot-drops.md), [area flags navimapdata](../World-Areas-And-Travel/area-flags-navimapdata.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x002FB150`](../Rewards-EXP-Gil-And-Loot/loot-pickups.md) Loot: find overlapping pickup index (on loot pickups)<br>[`0x00312280`](../Rewards-EXP-Gil-And-Loot/exp-lp-and-level-ups.md) Battle unit: process defeat rewards and loot (on exp lp and level ups) |

</details>
