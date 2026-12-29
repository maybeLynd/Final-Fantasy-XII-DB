[Home](../../README.md) / [Graphics](README.md) / Character rig and look

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Character rig and look: the seventeen procedural controllers, the staged look command and the focus point | system | Graphics | Character models / Character Rendering | The rig of seventeen procedural controllers a character carries on top of its animation, the two switches that turn them on and off, the record flags and script verbs behind the lip flap, nod, head shake, eyes and body shake, the status and event triggers of the Confuse, Immobilize, Float and flinch motions, the order the rig's frame solves and applies them, the staged look command that turns head-look requests into look-controller state, and the eased focus point other code reads as where a character is. | 0x003E1350, 0x003E1610, 0x00370E20, 0x003E6DA0, 0x003E00C0, 0x00427DE0, 0x0042DD90, 0x0042EE90, 0x002E8570, 0x002EDF30, 0x002EE0D0, 0x002EDE70, 0x002EDDC0, 0x002E75A0, 0x0042BDE0, 0x004718D0, 0x00471640, 0x004716A0, 0x00471150, 0x00427320, 0x00518F50, 0x003DFE70, 0x0042BED0, 0x00520430, 0x0051A890, 0x003E37F0, 0x00429920, 0x003E37E0, 0x002EC3F0, 0x003E2FD0, 0x003E3200, 0x003E2F30, 0x003E3340, 0x003E0910, 0x003E2810, 0x003E3D70, 0x00426220, 0x003E43D0, 0x003E5ED0, 0x003E5FA0, 0x003E6070, 0x003E5810, 0x004288E0, 0x0042C410 |

## What the player sees

- A talking character flaps its mouth, nods and shakes its head; scripts switch these on and off around message
  windows, and a third of the scripts do so.
- Heads turn toward a point or a person over a number of frames and relax back; a script can also turn the eyes apart
  from the head.
- A Confused character sways, and stops while it is also Asleep; an Immobilized character has its own motion; a
  Floating character bobs up and down and settles when Float ends.
- A character hit without dying is shoved for eight frames.
- Monsters and summons can have bones that spin at a speed that ramps up or down.
- When another character looks at a character, or an effect or an on-screen mark is placed on it, the game can use a
  point the model places. At 30 fps that point slides instead of jumping when its source changes; at 60 fps it jumps.

## How it works

### The rig and its two switches

The rig is the encoded pointer at `+0x94` of a character's resource entry¹; `0x003E6DA0` returns it for a
render record: the entry is element `+0x18` of the bank at `+0xD98` of the root decoded from `+0x10` (the skeleton
entries, `0x002ED570`, `0x003E6DA6`-`0x003E6DC4`), and it returns 0 when `+0x18` is −1² or `0x002ED570` answers
null³. Its first seventeen dwords are encoded pointers, one per controller, resolved through `0x0020E600` on
every use: controller *n* is the dword at `+4n`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00370E20` |
| ² | `0x003E6DAC` |
| ³ | `0x003E6DCC` |

</details>

`0x003E1350(rig, n)` switches controller *n* off and `0x003E1610(rig, n)` switches it on. Both refuse `n > 16`
(`0x003E1350`, `0x003E1610`: `cmp edx, 0x10`, an unsigned compare, so a negative `n` is refused too), jump through a
seventeen-entry table¹, resolve the controller and tail-jump to its own off or on routine; a
slot whose pointer resolves to null goes to the exit instead².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E15C8`, `0x003E1888` |
| ² | `0x003E15BF`, `0x003E187F` |

</details>

Slot 15, the head shake, is the one exception to the tail jump: both call its routine and then return (`0x003E15BA`
calls `0x00472810`, `0x003E187A` calls `0x00472950`). Entry 4 of both tables goes straight to the exit: slot 4 has no
controller.

| n | Offset | Controller | On, off | Switched by |
|---:|---|---|---|---|
| 0 | `+0x00` | per-model oscillators, updated by `0x0040B180` | `0x004158E0`, `0x0040EE90` | - |
| 1 | `+0x04` | bone physics | `0x00512C00`, `0x00512A80` | `denybonephysical`; the rig rebind |
| 2 | `+0x08` | the look controller | `0x00515600`, `0x00513150` | request bit `0x1` of the staged look |
| 3 | `+0x0C` | Confuse motion | `0x00515FE0`, `0x00515610` | the Sleep and Confuse arms |
| 4 | `+0x10` | no controller | - | - |
| 5 | `+0x14` | bone turn that the shadow follows | `0x0051B110`, `0x0051A370` | the rig rebind |
| 6 | `+0x18` | Float bob | `0x004718D0`, `0x00471640` | the Float arm |
| 7 | `+0x1C` | Immobilize motion | `0x004715D0`, `0x00471380` | the Immobilize arm |
| 8 | `+0x20` | solve `0x00516220`, apply `0x00516970` | `0x00517590`, `0x00516200` | the rig rebind |
| 9 | `+0x24` | lip flap | `0x00518820`, `0x005175C0` | `setkutipakustatus`; authored command `0x13` |
| 10 | `+0x28` | eyes | `0x007A3A90`, `0x005188B0` | `eyemove_381`, `eyemovediff_383` |
| 11 | `+0x2C` | rotators | `0x00519870`, `0x00519720` | authored command `0x13`; the rig rebind |
| 12 | `+0x30` | hit flinch | `0x00471310`, `0x00471140` | HP events `0x2005`, `0x2006` |
| 13 | `+0x34` | nod | `0x00472550`, `0x004719A0` | `setunazukistatus`; authored command `0x13` |
| 14 | `+0x38` | bone physics, second | `0x0051A320`, `0x00519A20` | `denybonephysical`; the rig rebind |
| 15 | `+0x3C` | head shake | `0x00472950`, `0x00472810` | `setkubifuristatus` |
| 16 | `+0x40` | body shake | `0x0051B950`, `0x0051B840` | `setbodyshake` |

The small switch routines store:

- `0x007A3A90` (eyes on): 1 in the dword `+0x08`¹.
- `0x00471310` (hit flinch on): 1 in the byte `+0x00` and the word `+0x02`, 0 in the word `+0x0C`
 ².
- `0x004719A0` (nod off): it clears the high nibble of byte `+0x09` and zeroes byte `+0x08`³.
- `0x00472950` (head shake on): only when bit `0x1` of byte `+0x00` is clear, it sets bits `0x1` and `0x4` there and
  stores 6 in the qword `+0x08`⁴.
- `0x00472810` (head shake off): it clears bit `0x1` of byte `+0x00`⁵.
- `0x00512C00` (bone physics on): it reads the pointer at the address `0x0020E600(dword +0x38)` makes of that dword
 ⁶. When bit `0x1` of byte `+0x35` is clear it copies the 16 bytes at the pointer's `+0x140` to
  `+0x00` and its dwords `+0x120`-`+0x128` to `+0x10`-`+0x18`, and sets bits `0x1`, `0x2` and `0x4` of byte `+0x35`
 ⁷; with the bit set it changes nothing (`0x00512C1B`, to `0x00512C49`).
- `0x00512A80` (bone physics off): it clears bits `0x1` and `0x4` of byte `+0x35` and keeps bit `0x2`⁸.
- `0x0051B110` and `0x0051A370` (controller 5 on and off): they set and clear bit `0x1` of byte `+0x15`⁹.
- `0x00517590` and `0x00516200` (controller 8 on and off): they store 1, or 0, in the word `+0xA6` and the byte `+0xA4`
 ¹⁰.
- `0x005188B0` (eyes off): 0 in the dword `+0x08`¹¹.
- `0x00519870` (rotators on): 1 in the byte `+0x06`¹².
- `0x0051A320` (second bone physics on): it reads the pointer at the address `0x0020E600(dword +0x34)` makes of that dword
 ¹³. It stores 1 in byte `+0x30`, zeroes the qword `+0x70` and the dwords `+0x78`, `+0x3C` and
  `+0xCC`, and copies the pointer's dwords `+0x140` and `+0x148` to `+0xB0` and `+0xB4`¹⁴, with
  no test before any of it.
- `0x0051B840` (body shake off): it clears bit `0x1` of byte `+0x34`¹⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A3A90` |
| ² | `0x00471310`-`0x00471321` |
| ³ | `0x004719A0`-`0x004719A8` |
| ⁴ | `0x00472950`-`0x00472963` |
| ⁵ | `0x00472810`-`0x00472813` |
| ⁶ | `0x00512C09`-`0x00512C15` |
| ⁷ | `0x00512C18`-`0x00512C46` |
| ⁸ | `0x00512A80` |
| ⁹ | `0x0051B110`, `0x0051A370` |
| ¹⁰ | `0x00517590`-`0x0051759C`, `0x00516200`-`0x00516209` |
| ¹¹ | `0x005188B0` |
| ¹² | `0x00519870` |
| ¹³ | `0x0051A329`-`0x0051A331` |
| ¹⁴ | `0x0051A334`-`0x0051A35C` |
| ¹⁵ | `0x0051B840` |

</details>

The two bone-physics pointers are the rig's first linked record: the binder `0x003E1C50` points slot 1's dword `+0x38`
and slot 14's dword `+0x34` at the rig's `+0x70`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E1E0A`-`0x003E1E21`, `0x003E2207`-`0x003E221E` |

</details>

The status arms are on [Character status visuals](character-status-visuals.md): Float switches 6, Immobilize 7, and
Confuse switches 3 on unless the Sleep flag is set, while Sleep switches it off for a Confused character and back on
when it ends. Each also sets bits `0x2` (asleep) and `0x4` (confused) of the look controller's byte `+0x1C`.

### Record flags and the dirty pass

Scripts do not call the switches. A verb's service sets a bit in render record `+0x304`, raises a dirty bit in
`+0x290`, and the record pass `0x00427DE0` later calls one wrapper per bit:

| `+0x304` bit | Dirty bit | Controller | Setter |
|---|---|---|---|
| `0x40` | `0x2000` | 9 lip flap | `0x002E8570`; timed `0x002EDF30` |
| `0x80` | `0x4000` | 13 nod | `0x002EE0D0`; timed `0x002EE130` |
| `0x8000` | `0x8000` | 15 head shake | `0x002EDE70`; timed `0x002EDED0` |
| `0x100` | `0x20000` | 10 eyes | `0x002E75A0`, from the `eyemove_381` and `eyemovediff_383` handlers (`0x00348040`, `0x00348750`), which set the bit (`0x0034808A`, `0x0034879A`); the `eyemovestop` handler `0x00349410` clears it (`0x00349415`); either way it raises the dirty bit (`0x002E75F5`), and it keeps no timer |
| `0x10000` | `0x10000` | 16 body shake | `0x002EDDC0`, which also stores the amount at `+0x4BC`; an amount of 0 clears the `+0x304` bit instead and still raises the dirty bit (`0x002EDDED`, `0x002EDDF7`) |

The `eyemove_381` handler `0x00348040` and the `eyemovediff_383` handler `0x00348750` take the actor as their second
argument and pop from their fourth. Each pops three values, each as a float, with `0x00267DB0` before its `0x002E75A0`
call and then jumps, `0x00348040` to `0x002E7530(actor, first, third, second)` and `0x00348750` to
`0x002E74C0(actor, first, third, second)`, the numbers being the order of the pops¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00348063`-`0x003480B6`, `0x00348773`-`0x003487C6` |

</details>

Each setter refuses a record whose `+0x284` is 0. `0x002E75A0` and `0x002E8570` take the actor and also do nothing for a
null actor, a null `+0xC0` object, or one whose first dword or index word is −1¹; the others take the render index and do nothing for −1². All six also do nothing when the record address `[0x022C6F28] + index × 0x740` is 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E75A3`-`0x002E75BD`, `0x002E8573`-`0x002E858D` |
| ² | `0x002EDDC4`, `0x002EDE74`, `0x002EDF34`, `0x002EE0D4` |
| ³ | `0x002E75D1`, `0x002E85A1`, `0x002EDDD8`, `0x002EDE88`, `0x002EDF48`, `0x002EE0E8` |

</details>

The plain forms zero the timer whether they set or clear the bit¹; the eyes and
body-shake setters keep no timer. The timed forms store
`frames / [0x01DFE0BC]` at `+0x640` (lip flap), `+0x644` (nod) or `+0x648` (head shake) when switching on² and zero it when switching off³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E85AC`, `0x002EE0F3`, `0x002EDE93` |
| ² | `0x002EDF76`, `0x002EE17C`, `0x002EDF1C` |
| ³ | `0x002EDF5E`, `0x002EE161`, `0x002EDF01` |

</details>

The division happens in the actor-side wrappers the timed verbs call: `setkutipakustatus_4a2`¹ uses `0x002E85E0`, `setunazukistatus_4a3`² `0x002E8B80` and
`setkubifuristatus_4a4`³ `0x002ED320`. Each takes the render index from the first dword
of the actor's `+0xC0` object, does nothing when it is −1, and passes `frames / [0x01DFE0BC]` to the
timed setter.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00352B90` |
| ² | `0x00352F20` |
| ³ | `0x0034F9B0` |

</details>

All three also do nothing for a null actor or a null `+0xC0` object; each reads the first dword's low word as the
index and jumps to its timed setter¹, passing its second argument on untouched².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002EDF30`, `0x002EE130`, `0x002EDED0` |
| ² | `0x002E85E0`-`0x002E8606`, `0x002E8B80`-`0x002E8BA6`, `0x002ED320`-`0x002ED346` |

</details>

The wrapper (`0x0042DD90` for the
lip flap, `0x0042E690`, `0x0042D8B0`, `0x0042DCD0`, `0x0042BDE0` for the others) runs on the record, its first child and the
child's subtrees, skips records `0x00426220` rejects and records without a rig (the lookup of `0x003E6DA0` done inline,
`0x0042DDDF`-`0x0042DDF2`, `0x0042BE33`-`0x0042BE46`), and switches the controller on when the owner's bit is set and off when
it is clear.

The body-shake wrapper, switching on, first copies the owner's `+0x4BC` into the controller's `+0x38` when the rig has
controller 16¹; switching off copies nothing². After the walk the sync routine
(`0x00429C40` for bit `0x40`) copies the bit into byte `+0x40B` (bits `0x20`, `0x40`, `0x80` for the three talking-head
bits).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0042BE52`-`0x0042BE7A` |
| ² | `0x0042BEA4` |

</details>

`0x00426220(record, owner)` returns 1, and the wrapper skips the record, when the record is not the owner, its `+0x284`
bit `0x4000000` is clear and its word `+0x2F8` is -1; when its bit `0x8000000` is set, its word `+0xCC` is below `0x1000` and `0x004232D0`
answers 0; or, for a record that is not the owner, when its byte `+0x3C` is not `'h'` and the owner's is `'b'`, or when
it is `'h'` and its bytes `+0x3D`-`+0x41` differ from the owner's `+0x3C`-`+0x40`.

### The countdown

`0x00428F80` walks the active-record list (head at `[0x022C6F28] + 0x48800`, next at each record's word `+4`) and calls
`0x0042EE90` on each. Unless bit `0x2` of `+0x290` is set¹, for each timer whose `+0x40B` bit is set and
whose value is not 0 (bit `0x20` for `+0x640`, `0x40` for `+0x644`, `0x80` for `+0x648`), it subtracts `[0x01DFE0BC]`
and stores the result; at 0 or below it clears the `+0x304` bit (`0x40`, `0x80`, `0x8000`), zeroes the timer and calls
the same sync routine.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0042EEA0` |

</details>

The sync routines are `0x00429C40` for the lip flap, `0x0042BBB0` for the nod and `0x00429B40` for the head shake¹; each runs its wrapper walk², copies the
`+0x304` bit into its `+0x40B` bit and clears its dirty bit³. A timed lip flap
ends exactly as `setkutipakustatus(0)` would, and a zero timer never counts down.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0042EEEC`, `0x0042EF35`, `0x0042EF7E` |
| ² | `0x0042DD90`, `0x0042E690`, `0x0042DCD0` |
| ³ | `0x00429D19`, `0x0042BC89`, `0x00429C17` |

</details>

### The Float bob

On¹ sets the active byte `+0` and the running byte `+3` and remaps the counter `+2` through `0x01F227A0`; off² clears `+0` and remaps `+2` through `0x01F22760`. The update `0x004716A0`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004718D0` |
| ² | `0x00471640` |

</details>

- first, on every call, the record's secondary-context base offset `+0x144` is set to 0, the float argument `0x00269E40`
  stores¹, and the shape is re-sized (`0x003E4350` → `0x00269E40` → `0x00268380`,
  `0x004716BF`, `0x00269E54`; [Movement bodies](../Movement-And-Pathfinding/movement-bodies-and-separation.md));
- the record is the pointer at the controller's decoded `+8`²; the reset and re-size go through
  the record's `+0x108` and its secondary context `+0xC0`, and do nothing when either is null³;
- active: the envelope `+0x10` rises by `0.125 × [0x01DFE0BC]` to 1.0; the phase `+1` steps round the 60-entry cycle
  `0x01F223B0`; the height `+0x14` = cycle[phase] × envelope; `+0x18` = 0.3 × the 28-entry rise curve `0x01F22590` at
  `+2`, held at its last entry;
- inactive: the envelope falls at the same rate and stops at 0⁴, the phase holds, the height `+0x14` is
  still cycle[phase] × envelope⁵, `+2` advances by one⁶, `+0x18` = 0.3 × the 30-entry settle
  curve `0x01F22670` at the advanced `+2`⁷, and the running byte clears when `+2` reaches 30
 ⁸; the rig frame runs the update only while that byte is set⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004716B6`-`0x004716B9`, `0x00269E4C` |
| ² | `0x004716AE`-`0x004716BC` |
| ³ | `0x003E435A`, `0x00269E4A` |
| ⁴ | `0x004716EC` |
| ⁵ | `0x00471716` |
| ⁶ | `0x00471713` |
| ⁷ | `0x00471727`, `0x004717AA` |
| ⁸ | `0x00471723` |
| ⁹ | `0x003E03B9` |

</details>

The set-up `0x00471660`, which `0x003E3D70` calls for a rig whose controller 6 resolves¹, zeroes
the word `+0x00`, the byte `+0x03`, the dword `+0x10` and the eight bytes at `+0x14`, stores 1.0 at `+0x04` and copies
the 16 bytes at `0x01EF93F0` (0, 0, 0 and 1.0 in the file) to `+0x20`, besides starting `+2` as the State table says².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E3ECA`, `0x003E3ED7` |
| ² | `0x00471660`-`0x00471690` |

</details>

### The hit flinch

The record event handler `0x00427320` switches controller 12 on for event `0x2005`, which the HP write posts for a
target that survives ([HP and KO](../Damage-And-Battle-Formulas/hp-and-ko.md)), when the argument record's byte `+1` is 0 and
the motion word `+0xCC` is not `0x2009` or `0x2031`, nor `0x2001` with `+0x2A0` equal to 0 or 14.

For `0x2006` it switches it on when `0x00422DE0` puts the motion word in class 3. Both are skipped while
`0x003E7D10(record +0x6A4, 3)` is non-zero and byte `+0xC0` has bit `0x40` set, because the handler ends there for a
kinded event other than `0x2007`, `0x2008`, `0x200C`, `0x200E`, `0x4035` and `0x4036`.

The update `0x00471150` steps a counter `+0xD` through the eight-entry
curves `0x01F22130` and `0x01F22170` and turns them by the record's heading `h` (`+0x124`): with
`a = [+0x10] x c1[n]` (kept at `+0x18`) and `b = [+0x10] x c2[n]` (kept at `+0x1C`), it writes
`+0x20 = a cos h - b sin h` and `+0x28 = b cos h + a sin h`, sine and cosine read from the 32,768-entry table
`0x01F004E0`¹. At the end of the curves it stops the controller.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00471180`-`0x00471221` |

</details>

The sine is entry `trunc(h / 6.2831855 * 32768.0) & 0x7FFF` of `0x01F004E0` and the cosine entry
`(0x2000 - trunc(h / 6.2831855 * -32768.0)) & 0x7FFF`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004711AF`-`0x00471203` |

</details>

It raises the counter before reading the curves¹. When the raised counter reaches the curve length
`0x01F22120` it stops the controller as the off routine `0x00471140` does, zeroing byte `+0` and word `+2`, and resets
`+0xD` to 0²; that call still writes the offsets, from entry 0. The record is the pointer at
the controller's decoded `+4`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00471164` |
| ² | `0x0047116B`-`0x0047117D` |
| ³ | `0x00471159`-`0x00471161` |

</details>

### Rotators and authored commands

The update `0x00518F50` walks `0x60`-byte entries (table at the controller's decoded `+0`, count at controller `+4`).
For each enabled entry (dword `+0x18` non-zero, `0x00518FE4`), while its counter `+0x10` is non-zero it counts down and
adds the acceleration `+0x14` to the speed `+0x08` (at 60 fps only on odd counts, tested after the count-down through
`0x001EDE70`, `0x00518FF4`-`0x00519010`).

The setup `0x00519730` turns the controller off (byte `+0x06` = 0) and gives every entry the same start: enabled
(`+0x18` = 1), counter `+0x10` 0, `+0x04` 0 and the identity matrix¹. A stored
`+0x18` of 0 in the model file is therefore no disabled entry.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00519736`, `0x00519810`-`0x0051985A` |

</details>

The angle `+0x04` advances by `speed × [0x01DFE0BC]`, wraps at ±2π (one step of 2π, `0x00519027`-`0x00519040`), and becomes
a 2 × 2 rotation through the sine table `0x01F004E0`: the cosine at `+0x34` and `+0x48`, minus the sine at `+0x38`, the
sine at `+0x44`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00519089`-`0x00519098` |

</details>

Two authored presentation commands of the bank `0x0041D6C0` registers drive the rig
([Authored presentation commands](authored-presentation-commands.md)):

- `0x13`¹, only while render record `+0x2F2` is 0, copies command bytes `+2`-`+5` to `+0x3F4`-`+0x3F6`
  and broadcasts the switch at once through `0x00429500(record, 1)`², holding bit `0x200` of `+0x290`
  meanwhile.
  - When byte `+2 & 0xB9` is `0x80` it instead runs `0x004288B0(record, byte +3)`, the byte read signed³,
  and `0x0042B580(record)` and clears bit `0x400` of `+0x290`⁴.
  - With no command it resets `+0x3F4` to `0x11` and broadcasts⁵, holding bit `0x200` the same way, unless
  bit `0x200` is already set and `+0x3F4 & 0xB9` is `0x10`, when it does nothing⁶. Every path
  returns 0⁷.
  - With bit `0x40` of `+0x3F4`
  set, the dirty-pass wrapper `0x0042BED0` switches controller 11 by bit `0x1` when the target word `+0x3F6` is 1, the lip
  flap when it is 2, and the nod when it is 4 and `+0x3F5` is 0 or the record's piece number plus 1.
- `0x24`⁸ calls `0x003DFE70(rig, index, target, frames)`, which sets the entry's counter to
  `frames × [0x01DFE0B4]` and the acceleration to `(target - speed) / frames`, or sets the speed itself to the target
  when frames is 0.
- In `0x003DFE70` the entry is rotator entry `index` of controller 11 (`0x60` bytes each): counter `+0x10`, step
  `+0x14`, speed `+0x08`⁹; with frames 0 the step keeps `target - speed`¹⁰. It does
  nothing without controller 11 or when `index` is not below its count word `+4`¹¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00520430` |
| ² | `0x005204D1` |
| ³ | `0x005204E8` |
| ⁴ | `0x005204EC`-`0x005204F9` |
| ⁵ | `0x0052047B` |
| ⁶ | `0x00520452`-`0x00520463` |
| ⁷ | `0x00520491`, `0x005204E0`, `0x00520503` |
| ⁸ | `0x005201B0` |
| ⁹ | `0x003DFED1`-`0x003DFF00` |
| ¹⁰ | `0x003DFED5` |
| ¹¹ | `0x003DFE9A`, `0x003DFEAC` |

</details>

- `0x25`¹ calls `0x003DFF20(rig, index, frames)`, which does the same toward the entry's
  default speed `+0x0C`: counter `+0x10` = `frames × [0x01DFE0B4]`, step `+0x14` = `(default − speed) /
  frames`, or the speed `+0x08` set to the default at once when frames is 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00520320` |

</details>

`0x005201B0` and `0x00520320` take the render record and the command. Each finds the rig as `0x003E6DA0` does, inline, and
answers 0 and does nothing when the record's `+0x18` is -1, when `0x002ED570` answers null or when the rig pointer
`+0x94` resolves to null; every other path answers 1 (`0x005201BF`-`0x00520207`, `0x0052032F`-`0x00520377`; 1 at `0x005202E7`
and `0x005203F8`, 0 at `0x00520306` and `0x00520417`).

`0x005201B0` first tests bit `0x80` of the word `+0x06`. With bit `0x80` set and bit `0x40` clear it does nothing. With
both set it calls `0x0051A780(controller 5, 1, target)` when controller 5 (rig `+0x14`) resolves, and no rotator is
touched¹. `0x00520320` has no such test: any non-zero word `+0x06` takes the id route².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0052020D`-`0x0052026B` |
| ² | `0x0052037D` |

</details>

The rotator index is the command's word `+0x02` itself when its word `+0x06` is 0. With a non-zero word `+0x06` the
word `+0x02` is an id: the handler does nothing without controller 11 (rig `+0x2C`), asks
`0x00519100(controller 11, id)` for the index and does nothing when the answer is `0xFFF`¹. The frames are the command's word `+0x04`, and the target of `0x24` is its float `+0x08` (the
calls of `0x003DFE70` at `0x005202D6`-`0x005202E2` and of `0x003DFF20` at `0x005203ED`-`0x005203F3`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0052026D`-`0x005202D4`, `0x0052037D`-`0x005203EB` |

</details>

The lip flap and the nod of `0x0042BED0`'s `0x40` branch (command `0x13`) go through `0x003E12A0`, which `0x0041DD40` also
calls for both with 1. Without bit `0x40`, `0x0042BED0` switches on `+0x3F4 & 0xB9`. In the first four cases `n` is
`+0x3F5 & 0x1F`, the value is word `+0x3F6`, and the top three bits of `+0x3F5` must be 0 or the record's piece number
(`+0x413`) plus 1:

| Case | Call | What it does |
|---|---|---|
| 0 | `0x003E0B50(rig, n, entry)` | for `n` = 0 switches oscillator entry `entry` off (see [model oscillators](model-oscillators-and-pose-sequencer.md)); for `n` = 11 clears rotator entry `entry`'s `+0x18` |
| 1 | `0x003E0F00(rig, n, entry)` | the same, switching on |
| 8 | `0x003E0E70(rig, n, id)` | case 0 for the entry whose id matches: `0x0040DB00` for oscillator entries (word `+0x2A >> 4`), `0x00519100` for rotators |
| 9 | `0x003E1210(rig, n, id)` | case 1 by id |
| `0x10` | `0x003E1950(rig, 0)`, or `0x003E1350(rig, 0)` | every oscillator entry off when the broadcast's `+0x70` is set, otherwise controller 0 off |
| `0x11` | `0x003E1950(rig, 1)`, or `0x003E1610(rig, 0)` | the same, on |
| `0x20` | inline | rig `+0x58` = `1 / +0x3F5` (1.0 for 0); the low nibble of rig byte `+0x5E` = `+0x3F6` when it is below 3, else 3; its high nibble from `+0x3F7`; sets bit `0x1` of rig `+0x5F` |
| `0x80` | `0x003E6F90` / `0x003E7040` | on the source record itself stores `0x003E6F90(record, byte +0x40A)` at the broadcast's `+0x6C`; on another record passes that value to `0x003E7040` |

`0x003E0860(rig)`, from `0x002E4150`, calls one routine of each of five controllers that exist: 2¹, 10², 13³, 15⁴ and 9⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005154B0` |
| ² | `0x00518E60` |
| ³ | `0x004719F0` |
| ⁴ | `0x00472820` |
| ⁵ | `0x005175F0` |

</details>

### Look parameters from the motion

The look controller (slot 2) also keeps a table of `0x60`-byte entries (pointer `+0x00`, count byte
`+0x04`) and two float pairs, `+0x20`/`+0x24` and `+0x28`/`+0x2C`. When the authored motion command
`0x09`¹ starts a motion whose header has bits `0x3000000` of `+0x04` equal to 2, it loads them
from the header's block for the header kind (`+0x04 & 3`): kind 0 reads byte `+0xBE`, floats from
`+0x44` and the pairs `+0x30`/`+0x34` and `+0x3C`/`+0x38`; kind 1 reads byte `+0xEE`, floats from
`+0x74` and `+0x60`/`+0x64`, `+0x6C`/`+0x68`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00417F40` |

</details>

Bit `0x80` of the byte sets bit `0x1` of the render record's `+0x66D`.

- `0x003E2D20(rig, n)`, with the byte's low three bits, stores `n` at the controller's `+0x06` when it
  changes. With the high nibble of `+0x05` clear each entry's `+0x08` takes its value `+0x50 + 4n` at
  once; otherwise the entry counts `+0x1C` = 6 × `[0x01DFE0B4]` steps of `(+0x08 − value) ×
  [0x01DFE0BC] / 6` at `+0x0C`.
- `0x003E2EA0(rig, floats)` copies one float per entry into the entry's `+0x04`.
- `0x003E3460(rig, a, b)` ramps `+0x28` and `+0x2C` toward `a` and `b`, and `0x003E3590` ramps `+0x20` and
  `+0x24`: each changed value gets a step of `(target − current) × [0x01DFE0BC] / 8` and a counter
  of 8 × `[0x01DFE0B4]` (`+0x48`, `+0x4C`, `+0x3A`, `+0x3B`; `+0x40`, `+0x44`, `+0x38`,
  `+0x39`).

`0x003E3400(rig, m)`, from the look switch `0x003E29F0`, puts `m` in the low nibble of `+0x1D`.
`0x003E2CD0(rig)`, from `0x00422940`, returns source A's first dword when the controller is on (low
nibble of `+0x05`) and source A is of kind 1, or −1. `0x003E1C10(rig, v)`, from `0x00372710`, stores `v`
at rig `+0x60` when the oscillator record's byte `+0x06` is set.

`0x00372710(entry, v)` reaches `0x003E1C10` only when bit `0x200` of the entry's first dword is set, its dword `+0x90` is
above 0 and the rig handle `+0x94` resolves through `0x0020E600`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037271A`-`0x00372750` |

</details>

### Controller 5 and the shadow

`0x0051A890` runs after controller 5's solve when bit `0x2` of the controller's byte `+0x17` is set, the render record
(the pointer at the controller's decoded `+0x18`) has a shadow (`+0x114`) and the controller's byte `+0x14` is set¹; otherwise it writes nothing. It stores `-(angle × weight)` of the first entry (the floats
`+0x6C` and `+0x04` of the block at the controller's decoded `+0x10`, `0x0051A8DD`-`0x0051A8ED`) into the shadow's `+0xBC`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051A8AD`-`0x0051A8C3` |
| ² | `0x003B6B60` |

</details>

`0x003B6B60` stores only while the shadow slot `[0x02B40528] + (handle & 0xFF) × 0xE0` still holds the handle at `+0x10`¹. `0x0051A890` then writes into the look controller's byte `+7` whether the controller's dword `+4` is
non-zero²; the rig frame hands it that byte when the rig has a look controller and a null
pointer otherwise, which skips the write³. The rig frame calls it only while controller 5's
byte `+0x15` has bit `0x1`⁴, and zeroes the shadow's `+0xBC` first every frame.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003B6B71` |
| ² | `0x0051A903`-`0x0051A90A` |
| ³ | `0x003E035B`, `0x003E0369` |
| ⁴ | `0x003E0325` |

</details>

### The rig frame

`0x003E00C0(rig)`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Slot 0's update `0x0040B180` runs when its byte `+6` is set, with the rig's flag byte `+0x63` ORed with `0x02B59D60`, which the image only reads. Its time input is the rig's `+0x58`, or 0 while slot 0's byte `+7` is set. |   |
| 2 | When that OR is non-zero, nothing else runs. Otherwise it calls `0x003E29F0(rig, 2, 1)` and `0x003E3C30`, and zeroes the shadow's `+0xBC`. |   |
| 3 | Solve, each behind its controller's own active field: 10, 8 (only when `0x00181DD0` is 0 and `0x001EDE80` is not), 1, 2, 9, 11, 13, 15, 14, 5 and `0x0051A890`, 16, 6, 7, 12, 3, then `0x0051B330` (16), `0x00519170` (11) and `0x00518D50` (10). |   |
| 4 | Apply 2, 9, 13, 15 while bit `0x2` of the rig's `+0x5F` is clear; then 8, 1, 14, 5, 12 while also the rig's byte `+0x62` (bone physics denied) is 0 and `0x02B59D64` is 0. |   |
| 5 | Apply 7, 3 and 6 while `0x02B59D68` is 0. Only the display-deny latch `0x003E7C70` writes `0x02B59D68`. | `0x004717E0` |

The nod and the Confuse motion share the apply `0x00471E40`; the flinch and the Immobilize motion share `0x00471230`.

`0x004717E0`, the Float bob's apply, writes nothing while `0x001ED1E0` answers 1: in 60 fps mode¹, during an event², at story progress `0x14B7`³ with the count
of the marked event slot⁴ at 4.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F82E38` |
| ² | `0x001EC560` |
| ³ | `0x00265270` |
| ⁴ | `0x01DFE40C`, `0x01F832B0` |

</details>

### Solve bodies

| Controller | Solve | What it does |
|---|---|---|
| 1 bone physics | `0x005121A0` | with byte `+0x35` bit `0x2`: an angle step wrapped at ±3.14, its rate `+0x1C` below 0.03 rad or `+0x24` above, clamped, turned into an axis-angle rotation for each of the `+0x34` entries |
| 7 Immobilize | `0x004713A0` | an envelope `+0xC` that falls by `0.375 × [0x01DFE0BC]`; while active, the cycle `0x01F221C0` / `0x01F222B0` (length `0x01F221B0`); the offset turned by the heading `+0x124` into `+0x20`, `+0x28` |
| 13 nod | `0x00471B60` | an envelope `+0x2C` moving by `0.125 × [0x01DFE0BC]`; pattern `+0x10` (0 to 7, 8 fading out) plays per-bone curves picked by `0x004723E0` and rebuilds each bone's rotation with `0x0046D560` |
| 15 head shake | `0x00472970` | the same envelope on three bones; patterns 0 to 4 from `0x01F24160`, `0x01F24870`, `0x01F24F80`, `0x01F25690` and `0x01F25DA0`, state 5 a countdown, state 6 a fade that then picks one of eight next patterns at random (`0x003A6E60(8)`) |
| 14 bone physics, second | `0x00519B60` | normalises its direction `+0x70` and classifies the motion against it into a state in byte `+0x32` |
| 16 body shake | `0x0051B150` | rebuilds its rotation (`0x0046D560`) and steps a counter `+0x30` that wraps at `30 × [0x01DFE0B4]` |

While byte `+0x08` is set¹, `0x00471B60` picks a new nod pattern when, in a pattern other than 8, the step
`+0x14`, raised by 1 in each such call, reaches `+0x1C` (the step then becomes 0; pattern 8 skips the step at
`0x00471C01`), or, in pattern 8, when the envelope `+0x2C`, lowered by `0.125 × [0x01DFE0BC]`, falls to 0 or below (it is
then stored as 0): it stores one of the ten bytes at `+0x20`, chosen by `0x003A6E60(10)`, as the pattern `+0x10` and
calls `0x004723E0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00471B74` |
| ² | `0x00471D92`-`0x00471DE3` |

</details>

The switch-on `0x00472550` clears bit `0x20` of byte `+0x09` and sets its bit `0x10`; when bits `0xC0` of that byte are
clear and byte `+0x08` is 0 it starts pattern 8 at once, with no pick: `+0x10` = 8, the step `+0x14` = 0, the word
`+0x0A` = 1 and byte `+0x08` = 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00472550`-`0x00472578` |

</details>

`0x004723E0(controller)` walks the dword `+0x04` bone entries, `0x50` bytes apart at the address the handle `+0x00`
resolves to: entry `i` gets `1 − (i & 1)` at its `+0x04` and, at its `+0x0C`, the handle `0x0020E620` makes of the
pattern's second curve for an even entry and of its first for an odd one¹. A pattern above 7
skips the jump table²: each entry then takes the handle of a stack slot the function never wrote, and
`+0x1C` gets the byte at `0x01F240F0 + p`, past the eight frame counts³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004724BF`-`0x00472506` |
| ² | `0x004723FF` |
| ³ | `0x00472510`-`0x0047251D` |

</details>

The head shake update `0x00472970(controller)`: with bit `0x1` of byte `+0x00` clear the envelope `+0x14` falls by
`0.125 × [0x01DFE0BC]` and, at 0 or below, becomes 0 and clears bit `0x4` of that byte¹. With
the bit set it runs its state `+0x08`: 5 and 6 as below, any other value a pattern `p`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0047297F`-`0x004729BC` |
| ² | `0x00472A0C`-`0x00472A89` |

</details>

Values 0 to 3 are tested one by one for the first curve; every other value, 4 or one above 6, takes `0x01F25DA0`,
pattern 4's¹, and a value above 6 reads its frame count, its scale entries and its step-0
entries past the five patterns' tables².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00472A4C`-`0x00472A85` |
| ² | `0x00472A34`-`0x00472A48`, `0x00472A93`-`0x00472AF9` |

</details>

In a pattern, at step 0 (`+0x0C`) each of the three `0x40`-byte bones from `+0x20` first takes the `f32` entries
`9p + 3b + c` from `0x01F264B0` times `+0x10` as its channels `+0x30`, `+0x34` and `+0x38`¹. Then
sample `c` of bone `b` at step `s`, the signed byte `3 × ((3 − [0x01DFE0B4]) × frames × b + s) + c` after the
pattern's first curve, is added as the State section gives², `frames` being the byte at
`0x01F264A8 + p`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00472A93`-`0x00472AF9` |
| ² | `0x00472AFE`-`0x00472BB3` |

</details>

The envelope then rises by the same step to at most 1.0, and the step `+0x0C` goes up by 1; when it reaches `frames`
it becomes 0 and the next pattern is picked¹. Every path ends with `0x0046D560` on each bone,
passing the envelope times its channels².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00472BB9`-`0x00472BFC` |
| ² | `0x004729BE`-`0x004729FA`, `0x00472C85`-`0x00472CBA` |

</details>

The head shake's next pattern is always one of the eight bytes at its `+0x18`, picked by `0x003A6E60(8)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00472C2B`-`0x00472C3D`, `0x00472C4F`-`0x00472C61` |

</details>

The pick at the end of a pattern or of the countdown (state 5 lowers byte `+0x03` by 1 in each call and, when it
reaches 0, sets the step `+0x0C` to 0 and picks, `0x00472C42`-`0x00472C4F`) gives a new 5 its length in byte `+0x03`,
`(0x003A6E60(byte +0x02) + byte +0x01) × [0x01DFE0B4]` with the sum and the product cut to a byte¹. State 6 lowers the envelope by the same step and, when it falls to 0 or below, stores 0 and
picks, setting no length (`0x00472BFE`-`0x00472C40`; the 0 at `0x00472C24`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00472BF5`, `0x00472C64`-`0x00472C82` |

</details>

Controller 14's apply `0x0051A280`¹ multiplies the rotations of three bones, named by
`+0xC0`, `+0xC4` and `+0xC8`, by the controller's three 3 × 3 matrices at `+0x00`, `+0x40` and `+0x80`
through `0x00519880`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E0624` |

</details>

`0x00516220(controller)`, the solve of controller 8, turns the slope of the ground ahead of and behind the record into
two eased angles, whose rotations the apply `0x00516970` puts on the bones `+0x88` and `+0x8C`.

Its record is the pointer `0x0020E600` resolves from the handle `+0xA8`¹. From the record's heading `+0x124`
it reads a sine and a cosine in the table `0x01F004E0`, and with the controller's floats `+0x90` and `+0x94`, each times
its float `+0xA0`, it places one point that far ahead of the record's position `+0x140` along the heading and one that
far behind².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051628D` |
| ² | `0x0051627C`-`0x00516484` |

</details>

Each point takes a height. It is the record's own height `+0x144` when `0x003E7D10(the record's dword +0x6A4, 0x1A)` is
not 0, which also sets bits 2 to 5 of the controller's byte `+0xA5` to 10; while those bits are not 0 the own height
is used again and they count down by 1 a call. Otherwise each point asks `0x0026E350`, and an answer of -1 gives it the
own height¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00516493`-`0x0051653C` |

</details>

The work is done in the scratch floats `0x022D9198`-`0x022D929F` and `0x022D9330`-`0x022D936F`, with `0x0036DD80` (which stores
(0, 0, 0, 1.0) at `0x01EF93F0`-`0x01EF93FF`) run between the steps¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005163A8`, `0x00516598`, `0x005165E5` |

</details>

The two offsets from the position are made unit vectors with the square root `0x00861F14`¹, a
zero length giving the factor `0x7F7FFFFF`. The angle `0x0046F460` returns for the dot product of the forward direction
with the front vector is negated when that vector's y is below 0; the angle for the backward direction and the back
vector is negated when that vector's y is above 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005166C5`, `0x0051673D` |
| ² | `0x00516541`-`0x0051689A` |

</details>

Each angle is eased: the controller's float `+0x80` (front) or `+0x84` (back) moves toward it by the fraction `+0x98`.
The cosine and sine of the eased front angle are stored at `+0x00` and `+0x14` (cosine), `+0x10` (sine) and `+0x04`
(minus sine); those of the back angle at `+0x40` and `+0x54`, `+0x50` and `+0x44`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005167D6`-`0x00516909` |

</details>

- `0x003E12A0(rig, n, on)` fades controller 9 or 13 instead of cutting it: off sets bit `0x40` of byte `+1` on the lip
  flap and of byte `+9` on the nod (`0x00517610` keeps the lip flap's current values at `+0x88` and `+0x8C`; `0x00471B20`
  clears the nod's byte `+8`), and on restarts a controller that was fading. Its callers are `0x0041DD40` and
  `0x0042BED0`.
- `0x00471B20(nod, on)` first clears bits `0xC0` of byte `+0x09`. With `on` not 0 it acts only when bit `0x10` or `0x20`
  of that byte is set: it clears bit `0x20`, sets bit `0x10` and, when byte `+0x08` is 0, stores 8 in the qword
  `+0x10` and 1 in the word `+0x0A` and in byte `+0x08`¹.
- `0x003E0740` resets the talking-head controllers of every active record; the lip flap's reset is
  `0x005175F0`.
- `0x005175F0` clears the high nibble of byte `+0x01`, zeroes the dwords `+0x10`, `+0x40` and `+0x4C` and clears the
  bytes `+0x02` and `+0x00`².
- `0x00517610(lip flap, on)` first clears bits `0xC0` of byte `+0x01`, in both directions³. Off,
  besides bit `0x40` and the copy at `+0x88` / `+0x8C` (from the dwords `+0x10` and `+0x4C`), clears byte `+0x00` and
  stores 1.0 at `+0x0C`⁴. On jumps to the on routine `0x00518820` only when bit `0x10` or `0x20`
  of byte `+0x01` is set, and otherwise does nothing more⁵.
- `0x0051A780(controller, mode, angle)` and `0x0051A920(controller, which)` set controller 5's target
  angle: each entry ramps from its current value to the target over its frame count times `[0x01DFE0B4]`.
- `0x0051A920(controller, which)` reads the signed word `+0x08` for `which` 1, `+0x0A` for 2, `+0x0E` for 3 and `+0x0C`
  for 4, and returns for any other `which` or an angle of 0⁶.
- It sets bit `0x1` of byte `+0x17`; when the dword `+0x04` already holds that angle nothing more happens, and
  otherwise it sets bit `0x8` of byte `+0x15`, stores the angle at `+0x04` and sets up a ramp in each of the byte
  `+0x14` entries, `0x70` bytes apart behind the handle `+0x10`⁷.
- In each entry the target `angle × 0.01` goes to `+0x1C` and the current value `+0x6C` to `+0x18`. With the two
  equal the counter `+0x10` becomes 0; otherwise the counter is `trunc(+0x08 + 0.1) × [0x01DFE0B4]`, `+0x14` is
  `1.0 / counter` with the counter taken as an unsigned dword, `+0x20` is `target − current` and `+0x24` is 0, so a
  counter of 0 there makes `+0x14` `1.0 / 0`⁸.
- `0x00519100(controller, id)` returns the index of the rotator entry with that id (`+0x1C` of each
  `0x60`-byte entry), or `0xFFF`; authored commands `0x24` and `0x25`⁹ use it.
- `0x00512EC0(controller)` returns `0x002E9B80(+0x08)` when the low nibble of `+0x0F` is 1, else −1.
  `0x00512EF0`, run with `0x0040DB70` from `0x003E0720`, numbers the 32 16-byte entries of the table at
  `0x02CA81F0` in their byte `+0x0C`¹⁰, clears the low nibble of their `+0x0F`¹¹, and clears
  `0x02CA83F0`, `0x02EBA480` and `0x02EBA481`.
- `0x00512D80(block, out)` first sets both dwords of `out` to -1¹² and drops what is gone: for kind 1,
  the low nibble of the block's `+0x0F`, the nibble is cleared when `0x002E9B80(dword +0x08)` is negative; for
  kind 3 it is cleared when the word `+0x08` is `0xFFFF` or the render record it indexes has dword `+0x284` at
  0¹³.
- It then walks the table `0x02CA81F0` from the block's head byte `+0x0C`, when that byte is not `0xFF`: an entry whose
  `0x002E9B80(entry dword +0x08)` is negative is unlinked with `0x00512CD0(block, entry)`, and the walk goes on by
  the entry's byte `+0x0E` until that is `0xFF`¹⁴.
- Its answer is 1 with `out` filled, or 0 with `out` left at -1: kind 1 gives `0x002E9B80(dword +0x00)` and
  `0x002E9B80(dword +0x08)`¹⁵; kind 3 the dwords `+0x00` and `+0x08` as they are
 ¹⁶; any other kind, when the head byte is not `0xFF`, `0x002E9B80` of the head entry's
  dwords `+0x00` and `+0x08`, `0x002E9B80(entry dword +0x00)` first¹⁷; else 0¹⁸.
- `0x002E9B80(handle)` is the dword `+0x00` of the context `+0xC0` of the actor `0x003588B0(handle)`, and -1
  when there is no actor or no context¹⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00471B20`-`0x00471B5E` |
| ² | `0x005175F0`-`0x00517606` |
| ³ | `0x00517610`-`0x00517616` |
| ⁴ | `0x00517623`-`0x0051763C` |
| ⁵ | `0x00517618`-`0x00517643` |
| ⁶ | `0x0051A929`-`0x0051A959` |
| ⁷ | `0x0051A95F`-`0x0051A999` |
| ⁸ | `0x0051A9B0`-`0x0051AA15` |
| ⁹ | `0x005201B0`, `0x00520320` |
| ¹⁰ | `0x00512F13` |
| ¹¹ | `0x00512F10` |
| ¹² | `0x00512D95` |
| ¹³ | `0x00512D9F`-`0x00512DFA` |
| ¹⁴ | `0x00512DFE`-`0x00512E39` |
| ¹⁵ | `0x00512E3B`-`0x00512E5D` |
| ¹⁶ | `0x00512E64`-`0x00512E72` |
| ¹⁷ | `0x00512E79`-`0x00512E9B` |
| ¹⁸ | `0x00512EA2` |
| ¹⁹ | `0x002E9B80`-`0x002E9BA4` |

</details>

- `0x002E7C10(actor, target, …, keep)` aims an actor's record at another's. It returns without a store when:
  - the actor is null, its `+0xC0` object is null or that object's dword `+0x00` is -1¹;
  - the target is null, its `+0xC0` object is null or that object's dword `+0x00` is -1²;
  - the actor's `+0xC0` object's word `+0x00` is `0xFFFF`³;
  - the record `[0x022C6F28]` + that signed word × `0x740` is 0⁴, or its dword `+0x284` is 0⁵.
- Otherwise it jumps to the record form `0x003E6C10(record, target, …, keep)`⁶, with the target `+0xC0`
  object's dword `+0x00` as `target`.
- When the record's `+0x18` is not -1 and its model record resolves⁷, `0x003E6C10` hands
  `{3, own index, own index, target index}` to `0x00512F30` on the record's `+0x650` block (a kind-3 request, below; a
  target equal to the record clears the aim). On every path it stores the target in word `+0x24C` when `keep` is set,
  else −1⁸.
- `0x003E6B50(record, request)` is `0x00512F30` on the record's `+0x650` block: it adds `0x650` to `rcx` and jumps to
  `0x00512F30`⁹. Its one direct reach, with no stored address, is the jump in
  `0x002ED2A0(handle, event)` (`0x002ED2F2`; [action commit](../Battle-Actions/action-commit.md)).
- `0x002ED2A0` jumps only when the actor `0x003588B0(handle)` has a context `+0xC0` whose dword `+0x00` is not -1 and
  whose word `+0x00`, `index`, is not `0xFFFF`, and the character record `[0x022C6F28] + index * 0x740`, with `index`
  read signed, is not null and has a non-zero dword `+0x284`¹⁰. It passes that record and the
  event.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E7C13`, `0x002E7C1F`, `0x002E7C24` |
| ² | `0x002E7C29`, `0x002E7C35`, `0x002E7C3C` |
| ³ | `0x002E7C45` |
| ⁴ | `0x002E7C59` |
| ⁵ | `0x002E7C62` |
| ⁶ | `0x002E7C62` |
| ⁷ | `0x003E6C36`-`0x003E6C66` |
| ⁸ | `0x003E6C8F`-`0x003E6C98` |
| ⁹ | `0x003E6B50`-`0x003E6B57` |
| ¹⁰ | `0x002ED2B1`-`0x002ED2E8` |

</details>

`0x00512F30(block, request)` reads the request as a kind byte `+0x00`, a byte `+0x01` and three dwords a `+0x04`, b
`+0x08` and c `+0x0C`; kind 1 goes to `0x005130FD` and kind 3 to `0x005130CB`¹. Kinds 1 and 3 keep
their values in the block itself: dwords `+0x00`, `+0x04` and `+0x08` and the low nibble of `+0x0F`. Kind 3 with
`+0x01` at 1, or with b equal to c, clears that nibble²; otherwise it stores a, b
and c at `+0x00`, `+0x04` and `+0x08` and makes that nibble 3³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00512F36`-`0x00512F4D` |
| ² | `0x005130CB`-`0x005130D7`, `0x00513110` |
| ³ | `0x005130D9`-`0x005130FC` |

</details>

Kind 1 with `+0x01` at 1 clears the nibble when the block's `+0x08` equals c, and otherwise returns at `0x00512FEB` with
the block unchanged¹. With `+0x01` other than 1 it clears the nibble when b equals c², and otherwise stores a, b and c and makes the nibble 1³. The two kinds
share the block, so a kind-1 store replaces a kind-3 aim and the reverse, and either kind's clear drops the other's.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005130FD`-`0x0051310A` |
| ² | `0x0051311B`-`0x0051311E` |
| ³ | `0x00513120`-`0x00513143` |

</details>

Every other kind works on a chain of the 32 16-byte entries of the table `0x02CA81F0`: the block's byte `+0x0C` is the
first entry's number, `+0x0D` the last one's and `+0x0E` their count, each entry's byte `+0x0E` names the next, and
`0xFF` ends the chain. The function looks along the chain for an entry whose low nibble of `+0x0F` is the kind and
whose `+0x04` equals b¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00512F53`-`0x00512F92` |

</details>

For a found entry, with `+0x01` at 1 and the entry's `+0x08` equal to c, it first calls `0x00512CD0(block, entry)`¹. Then, when a equals c, it jumps to `0x00512CD0(block, entry)`², so both
calls are made on the same entry when the two tests hold; otherwise the entry's `+0x08` becomes c³, so
with `+0x01` at 1, an entry whose `+0x08` differs from c and with a other than c stays linked and only its `+0x08`
becomes c.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00512FF1`-`0x00513005` |
| ² | `0x0051300A`-`0x00513022` |
| ³ | `0x00513027` |

</details>

With no such entry, `+0x01` at 0 and a different from c, it takes the first entry with a low nibble of `+0x0F` at 0,
looking from the number in byte `0x02CA83F0` to 31 and then, with `0x02CA83F0` zeroed, from 0¹;
with all 32 entries in use it takes none and returns with `0x02CA83F0` left at 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00512F94`-`0x00512FF0` |
| ² | `0x00512FC6`, `0x00512FE6` |

</details>

The taken entry gets a, b and c at `+0x00`, `+0x04` and `+0x08`, the kind in the low nibble of its `+0x0F`, `0xFF` at
`+0x0E` and the block's old last number `+0x0D` at its own `+0x0D`¹. When the chain was empty
the entry's number, its byte `+0x0C`, becomes the block's `+0x0C`²; when the block's old last
`+0x0D` named an entry, that entry's `+0x0E` becomes the new number³; and the block's `+0x0D`
becomes the new number⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00513067`-`0x0051308D` |
| ² | `0x00513090`-`0x0051309B` |
| ³ | `0x0051309F`-`0x005130B3` |
| ⁴ | `0x005130C1` |

</details>

Before those stores, byte `0x02EBA481` and the block's count `+0x0E` rise by 1, byte `0x02CA83F0` becomes `n + 1`, `n`
being the entry's number, and byte `0x02EBA480` becomes `max(0x02EBA480, 0x02EBA481)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00513035`-`0x00513060` |

</details>

### Binding the rig

`0x003E1C50(rig)`, run through `0x003713C0` whenever a model's rig section is bound, resolves the two
render records the rig names (words `+0x68`, `+0x6C`) and then fixes the controllers' stored
offsets. The rig keeps its own address at `+0x84`:

- when `+0x84` is 0, each controller's offset becomes an encoded pointer and the controller's own
  inner offset is rebased: `0x004719B0` (controllers 2, 3, 10, 11, 13; inner `+0x00`), `0x00512A90`
  (1; inner `+0x30`) and `0x0051A380` (5; inner `+0x10`), while `0x0051B850` only stores the pointer
  (6 to 9, 12, 14 to 16);
- when `+0x84` holds another address, the rig has moved and the inner pointers get the difference
  added: `0x00512C50` (1), `0x0051B120` (5) and `0x005161D0` (the others with an inner pointer).

### At 60 fps

When the frame rate is 60, `0x0033F020` doubles the length of each controller curve table and
refills it with the original entries at even positions and the midpoints of neighbours at odd
positions (`0x0033E310` for float tables, `0x0033E990` for byte tables, and the variants `0x0033E5E0`
and `0x0033ECE0`):

| Routine | Tables |
|---|---|
| `0x00471330` | the flinch curves `0x01F22130`, `0x01F22170` (length `0x01F22120`) |
| `0x004715F0` | the Immobilize cycle `0x01F221C0`, `0x01F222B0` (length `0x01F221B0`) |
| `0x004718F0` | the Float cycle `0x01F223B0`, rise `0x01F22590`, settle `0x01F22670` and the remap tables `0x01F22760`, `0x01F227A0` |
| `0x00472580` | the nod: doubles the lengths at `0x01F227E0` (copied as bytes to `0x01F240F0`), halves the per-pattern scales from `0x01F23FF0`, and stretches the sixteen curves from `0x01F22800` to `0x01F23E88` |
| `0x00473210` | the head shake: doubles the lengths at `0x01F24100` (copied to `0x01F264A8`), halves the scales from `0x01F24118`, and stretches the patterns from `0x01F24160` to `0x01F26250` |

### The staged look command

A request to turn a character's head or eyes is staged in a `0x50`-byte command at render record `+0x580`. Eighteen
forwarders, each `add rcx, 0x580` then a jump, lead to eighteen builders that set a request bit in the dword `+0`, set or
clear its value bit, clear the bits of the same group and store a payload
([character-rig-and-look-look-command-census.tsv](character-rig-and-look-look-command-census.tsv)).

### Columns of character-rig-and-look-look-command-census.tsv

One row per forwarder, 18 rows: the 18 functions of the image whose first two instructions are `add rcx, 0x580`
followed by a `jmp`.

| Column | Holds |
|---|---|
| `forwarder` | the start address of the forwarder, whose `jmp` leads to the row's `builder` |
| `builder_stores` | the builder's flag and payload instructions in order, separated by semicolons: every `or`, `and`, `bts`, `btr` and `xor`, and every `mov` or `movss` that stores into the command (`[rcx]` the flag dword, `[rcx + n]` the payload) |
| `service_callers` | the functions that call or jump to the forwarder directly, separated by spaces; `verbs` then names the script verbs that reach those functions |

`0x00429920` applies it: for the record, its first child and the child's two subtrees (callback `0x0042D970`), it skips
records `0x00426220` rejects, takes the rig from `0x003E6DA0` and calls `0x003E37F0(rig, command)`. Then `0x003E37E0` zeroes
the command, so a request lasts one pass and an attached piece looks where its owner looks.

Every visited record gets the owner's command¹; a record without a rig is skipped², and an owner whose index word `+0` is −1 visits no record but still has its command zeroed³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0042998E`, `0x0042D9A1` |
| ² | `0x00429984`, `0x0042D998` |
| ³ | `0x0042994A`, `0x00429A2D` |

</details>

| Request bit | Value or payload | What `0x003E37F0` does | Builder, verb |
|---|---|---|---|
| `0x1` | bit `0x400000` | `0x003E0910(rig, value)` | `0x003E0B20`, `denybonephysical` |
| `0x2` | bit `0x800000` | look controller `+0x1C` bit `0x1` := value; on `0x00515600`, off `0x00513150` | `0x003E33E0` |
| `0x4` | bit `0x1000000` | low nibble of `+0x1D` := value | `0x003E3440` |
| `0x10` | bit `0x4000000` | low nibble of `+0x1E` := value | `0x003E37C0`, `lookat_maxangle_limit_lock` and `_unlock` |
| `0x20`, `0x40` | - | `+0x8C` := 1, 0 | no builder |
| `0x200` with `0x400` or `0x800` | `+0x20`-`+0x28` | `+0x60`-`+0x68`, source kind `+0x6C` := 0 (three dwords) or 1 (two) | `0x003E36F0`; `0x003E36C0`, `lookatsrcboneid` |
| `0x1000` with `0x2000` or `0x4000` | `+0x30`-`+0x38` | `+0x50`-`+0x58`, source kind `+0x5C` := 0 or 1 | the same two builders |
| `0x8000`, `0x20000` | floats `+4`-`+0xC` | angles: `0x003E2FD0`, or `0x003E30A0` with a minimum duration | `0x003E31E0`, `0x003E3120` |
| `0x10000`, `0x40000` | floats `+4`-`+0xC` | direction from an angle: `0x003E3200`, or `0x003E3140` | `0x003E3320`, `0x003E31C0` |
| `0x80000`, `0x100000` | float `+4` | blend: `0x003E2F30`, or `0x003E3340` | `0x003E33C0`, `0x003E33A0` |
| `0x8000000`, `0x10000000` | floats `+0x40`-`+0x48` | eyes: `0x003E2810`, `0x003E28F0` | `0x003E29D0` `eyemove_381`, `0x003E29B0` `eyemovediff_383` |
| `0x20000000` | - | zeroes the eye object's `+0x2C`, `+0x14`, `+0x18` | `0x003E2800`, `eyemovereset` |
| `0x40000000` | bit `0x80000000` | `0x003E3720`: look `+0x1C` bit `0x20` := value; set with bit `0x1` clear starts the neutral return | `0x003E37A0` |

The bits under mask `0x1F8000` are one group, tested in the order `0x8000`, `0x20000`, `0x10000`, `0x40000`, `0x80000`, `0x100000`; the first set one runs. `0x003E36A0` (bit `0x80`) and
`0x003E3570` (bit `0x100`) are staged only from the bind path `0x002E28E0`, and `0x003E37F0` does not test them.

`0x003E3320(request, a, b, c)` and `0x003E31C0(request, a, b, c)` store the three floats at `+0x04`, `+0x08` and `+0x0C`
after clearing the other five bits of the `0x1F8000` group and bits `0x200` and `0x1000`, so a source staged before
them in the same request is dropped while its companion bits `0x400`, `0x800`, `0x2000` and `0x4000` stay¹. `0x003E36A0(request, a, b)` stores its floats at `+0x10` and `+0x14`,
`0x003E3570(request, a, b)` at `+0x18` and `+0x1C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E3320`-`0x003E333C`, `0x003E31C0`-`0x003E31DC` |
| ² | `0x003E36A0`-`0x003E36B0`, `0x003E3570`-`0x003E3580` |

</details>

`0x003E36F0(request, which, source)` copies the 16 bytes of `source` to `+0x20`, setting bits `0x200` and `0x400` and
clearing `0x800`, when `which` is 0, and to `+0x30`, setting bits `0x1000` and `0x2000` and clearing `0x4000`, for any
other value¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E36F0`-`0x003E371F` |

</details>

### Angles, blends and the eyes

- `0x003E2FD0(rig, frames, a, b)` stores the two angles at `+0x50`, `+0x54` and sets both source kinds to 2. `0x003E3200`
  also stores `a` and `b` at `+0x50`, `+0x54`¹, sets the kinds to 3 and stores the direction
  `(sin a, 0, cos a)` from the sine table at `+0x60`-`+0x68`².
- Both, and the plain blend `0x003E2F30`, set `+0x88` = 1, zero the progress `+0x70`, set the rate `+0x74` = 1 / frames
  (`[0x01DFE0BC]` when frames is 0), set `+0x3C` when `0x01F82E38` is set, clear the high nibble of `+0x1E` and copy
  `+0x10`, `+0x14` to `+0x78`, `+0x7C`.
- `0x003E2FD0` zeroes the progress with its 8-byte store at `+0x6C`, which writes the kind 2 and the zero `+0x70`
  together³, and `+0x3C` is set to 1 when `0x001EDE70`, which returns `0x01F82E38`, answers non-zero
 ⁴.
- The minimum-duration forms⁵ first raise frames to
  `[0x01DFE0B8] × controller +0x18`; `0x003E3340` takes the larger of the two⁶ and runs `0x003E2F30` with it
 ⁷.
- Each of `0x003E2FD0`, `0x003E3200`, `0x003E2F30` and `0x003E3340` does nothing when the rig has no look controller
 ⁸.
- The on routine `0x00515600` sets byte `+5` to `0x11`. The off routine `0x00513150` does nothing when the low nibble of
  `+5` is clear; otherwise it clears it and the low nibble of `+0x1D`, sets `+0x1E` to `0x11`, zeroes the progress, sets
  the rate to `[0x01DFE0BC] / +0x18` (`[0x01DFE0BC]` when that is 0) and copies the current angles to `+0x78`, `+0x7C`.
- `0x003E2810(rig, frames, x, y)` writes the eye object (slot 10): timer `+0x2C` = frames, velocity `+0x1C`, `+0x20` =
  (target − current) × (1 / frames), the reciprocal taken first⁹, current at
  `+0x14`, `+0x18`. Frames under 1 become `[0x01DFE0B8]`; the timer is stored negated when `0x01F82E38` is set. `0x003E28F0`
  takes the pair as a displacement.
- In `0x003E2810` the negation is tested through `0x001EDE70`, which returns `0x01F82E38`¹⁰; the velocity uses
  the frames before it¹¹. It does nothing for a null rig or a rig without the eye object¹².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E3243`, `0x003E326C` |
| ² | `0x003E3285`-`0x003E32AE` |
| ³ | `0x003E301B` |
| ⁴ | `0x003E3061`, `0x003E32E6`, `0x003E2F9C` |
| ⁵ | `0x003E3340`, `0x003E30A0`, `0x003E3140` |
| ⁶ | `0x003E337D` |
| ⁷ | `0x003E3381` |
| ⁸ | `0x003E300D`, `0x003E323D`, `0x003E2F5B`, `0x003E336B` |
| ⁹ | `0x003E2868`, `0x003E289A`, `0x003E28BB` |
| ¹⁰ | `0x003E2875` |
| ¹¹ | `0x003E2868` |
| ¹² | `0x003E2813`, `0x003E2848` |

</details>

### Where head-look requests come from

`0x002EC3F0(actor)` turns the steering record `[[actor + 0xB8] + 0xF0]` into a staged look for an actor whose byte `+3`
has `0x60` in its top three bits ([Facing and steering](../Movement-And-Pathfinding/facing-and-steering.md)). The
shape is bits `0x7` of the record's byte `+0x62` and the selector bits `0x38`; selector 2 becomes 1 when bit `0x1` of `+0x6A`
is set, and that bit is cleared.

| Shape | Selector 1 | Selector 2 |
|---|---|---|
| 0, 1 | `0x002E7650`, bit `0x80000` | `0x002E79A0`, bit `0x100000` |
| 2 | `0x002E7720`, bit `0x8000` | `0x002E77F0`, bit `0x20000` |
| 3 | stages bit `0x10000` with the frame count `+0x60` as a float (`0x002EC49F`-`0x002EC4AA`; `0x003E3327` stores it at `+4`) and the angle pair `+0x10`, `+0x14` (`0x003E6B90`), then bits `0x200`/`0x800` and `0x1000`/`0x4000` with the pair (the actor's record index, `0x30B`) (`0x003E6C00`); raises dirty bit `0x800` | stages bit `0x40000` with the frame count `+0x60` as a float (`0x002EC46D`-`0x002EC478`; `0x003E31C7` stores it at `+4`) and the angle pair (`0x003E6B70`); raises dirty bit `0x800` |

### Bone physics and the rebind

`0x003E0910(rig, deny)` stores the flag at rig byte `+0x62`. Only when the value changes to 0 does it reset and
re-initialise the two bone-physics slots¹, so physics resumes from
rest. It does nothing for a null rig² or an unchanged value³, and each slot's two calls run
only while that slot's pointer resolves⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00512AD0`, `0x00512C00`; `0x00519A30`, `0x0051A320` |
| ² | `0x003E0913` |
| ³ | `0x003E0925` |
| ⁴ | `0x003E093B`, `0x003E0958`; `0x003E0975`, `0x003E0992` |

</details>

`0x00372350(entry, record)`, when the entry's dword `+0x90` is above 0 and its rig handle `+0x94` resolves¹, stores the record index at rig `+0x68` and calls `0x003E3D70`², which
does nothing for a null rig³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037235A`-`0x00372376` |
| ² | `0x00372378`-`0x00372394` |
| ³ | `0x003E3D73` |

</details>

`0x003E3D70` re-resolves the first linked record (the render record numbered by the low word of `+0x68`, or null when
that word is -1 or the record's dword `+0x284` is 0) into `+0x70`, and its bone array (`0x00421D20`, into `+0x78`), and
the second the same way (`+0x6C` into `+0x74`, `+0x7C`) only when the dword `+0x6C` is not -1¹.
It sets the listed bone matrices to the identity through `0x003E3C30`² and calls the slot resets listed
below, each while its slot resolves³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E3D7E`-`0x003E3E25` |
| ² | `0x003E3E2B` |
| ³ | `0x003E3E30`-`0x003E3FF9` |

</details>

`0x003E3D70` then zeroes the dwords `+0x58` and `+0x60`, the latter also clearing the bytes `+0x62` and `+0x63`, stores
1 in the bytes `+0x5C` and `+0x5D` and 0 in `+0x5E`, and clears bit `0x1` of `+0x5F`¹. When
slot 0 resolves it calls `0x0040B5D0` with the mask 4 while `0x02B59D64` is non-zero and 1 otherwise, and stores 30 in the
word `+0x60` when that changes the mask². Last it calls the on routines of slots 1, 8, 11, 14
and 5³, each while its slot resolves⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E3FFE`-`0x003E4019` |
| ² | `0x003E401D`-`0x003E4050` |
| ³ | `0x00512C00`, `0x00517590`, `0x00519870`, `0x0051A320`, `0x0051B110` |
| ⁴ | `0x003E4054`-`0x003E4126` |

</details>

`0x003E3C30(rig)` sets to the identity, through `0x00203170`, the matrix at `+0x230` of each bone named in the list of
bone indices at the handle `+0x88`, `+0x8C` dwords long, the bones being the `0x290`-byte records of the array at the
handle `+0x78`, both handles resolved through `0x0020E600`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E3C42`-`0x003E3C8B` |

</details>

The slot resets, in call order (slot 4 has none):

| Slot | Controller | Reset | Called at |
|---:|---|---|---|
| 0 | per-model oscillators | `0x0040F390` | `0x003E3E46` |
| 1 | bone physics | `0x00512AD0` | `0x003E3E63` |
| 2 | the look controller | `0x005154B0` | `0x003E3E80` |
| 3 | Confuse motion | `0x00515DA0` | `0x003E3E9D` |
| 5 | bone turn that the shadow follows | `0x0051AFD0` | `0x003E3EBA` |
| 6 | Float bob | `0x00471660` | `0x003E3ED7` |
| 7 | Immobilize motion | `0x004715B0` | `0x003E3EF4` |
| 8 | solve `0x00516220`, apply `0x00516970` | `0x005173B0` | `0x003E3F11` |
| 9 | lip flap | `0x005175F0` | `0x003E3F2E` |
| 10 | eyes | `0x00518E60` | `0x003E3F4B` |
| 11 | rotators | `0x00519730` | `0x003E3F68` |
| 12 | hit flinch | `0x004712F0` | `0x003E3F85` |
| 13 | nod | `0x004719F0` | `0x003E3FA2` |
| 14 | bone physics, second | `0x00519A30` | `0x003E3FBF` |
| 16 | body shake | `0x0051B870` | `0x003E3FDC` |
| 15 | head shake | `0x00472820` | `0x003E3FF9` |

### The focus point

`0x004288E0` walks the active-record list and calls `0x003E43D0` on every record whose `+0x290` bit `0x2` is clear:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x003E5ED0` picks a local offset. When the record's resource (`+0xF0`) has an `@FRM` chunk with a non-zero sub-block, it is kind 1 and the offset is the block's `+0x3C`; otherwise kind 0 and the three floats at `+0xD4` of the model block (record `+0x400`, entered through its word `+2`). In kind 1 the height still comes from the model block unless bit `0x1` of `+0x66D` is set.<br>• Kind 0 without a model block gives (0, 0, 0); the fourth float is 1.0, and the kind is the return value. | `0x004234B0`<br>`0x003E5F52`-`0x003E5F57`<br>`0x003E5F87`<br>`0x003E5F6B` |
| 2 | `0x003E5FA0` gives the frame: for kind 1 with a model block of version 3 or later naming a bone (the first of the words `+0x3A`, `+0x3C`, `+0x3E` that is not `0xFFFF`), that bone's matrix; otherwise the record's matrix `+0x180`. Only its translation is kept, the rows come from `+0x180`, and the height is replaced by `+0x1B4` unless bit `0x1` of `+0x66D` is set. The result goes to `+0x670`.<br>• The version is the model block's byte `+0`. The bone's matrix is `+0x80` of its `0x290`-byte node in the skeleton entry `0x003E57D0` finds from the record's `+0x18`, copied by `0x003710E0`; when `0x003E57D0` gives no entry, as for `+0x18` −1, the frame is the identity matrix at `0x01F204E0`. | `0x003E604C`<br>`0x003E5FCD`<br>`0x003E6031`<br>`0x003E57DC`<br>`0x003E603B`, `0x0046D110` |
| 3 | Byte `+0x66C` holds two countdowns, the high nibble for kind 1 and the low for kind 0. While the current kind's is non-zero, the point is pulled toward the other kind's last point (`+0x690` for kind 1, `+0x660` for kind 0) by `ease(n / (8 × [0x01DFE0B4]))` from the 60-entry table `0x01F20C80`. | `0x0046FAA0` |
| 4 | It saves the point as this kind's last and reloads the other kind's nibble with `8 × [0x01DFE0B4]` truncated to four bits: 8 at 30 fps, 0 at 60 fps, so at 60 fps a change of kind jumps. `0x0042C410`, from the record pass, lowers each non-zero nibble by 1. |   |
| 5 | `0x003E6070` fetches a second vector (`@FRM` block `+0x60`; else, when the resource behind `+0x69C` has an `@FRM` chunk, that chunk, or the chunk of the resource behind `+0x430` if it has one and the motion word's low twelve bits are `0x36`; else model block `+0xEC`; else 0), and `+0x680` follows it by `sqrt(0.12)`, about 0.35, a frame; bit `0x2` of `+0x66D` snaps it once. `+0x6A8` gets 0.<br>• The `+0x430` source is tried only when the `+0x69C` one exists; both are the `@FRM` sub-block whose offset sits at `+0x0C` of the chunk data, where step 1's `0x004234B0` reads `+0x10`. The vector's fourth float is 1.0, and the 0 at `+0x6A8` is the return value of `0x003E6070`, 0 on both paths (`0x003E6108`, `0x003E6120`; stored at `0x003E4622`). | `0x003E60B1`<br>`0x00423510`, `0x0042354E`<br>`0x004234F9`<br>`0x003E6136` |

`0x003E5810(record, out)` returns `+0x670` plus `+0x680` turned by the record's matrix: it takes the frame `0x003E5FA0`
gives for the kind at `+0x6A8`¹, drops its translation², turns `+0x680` by it³ and adds `+0x670`⁴. The record initialiser `0x0041F730`⁵ and
the focus pass⁶ store 0 at `+0x6A8`, and for kind 0 the frame is the record's matrix `+0x180`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E5831` |
| ² | `0x003E5846`-`0x003E5854` |
| ³ | `0x0046D0C0`, `0x003E585F` |
| ⁴ | `0x003E5864`-`0x003E5890` |
| ⁵ | `0x0041FB54` |
| ⁶ | `0x003E4622` |

</details>

Its callers are `0x003A4290`, which also copies the view matrix at `0x02AEDEF0`, `0x003A56F0`, and the actor service
`0x002E9A90` through the jump `0x003E4E90`. The record initialiser
`0x0041F730` zeroes `+0x66C` and sets the snap bit.

## Layouts

<details>
<summary>Show the memory layouts</summary>

Rig (resource entry `+0x94`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32[17]` | slots | encoded controller pointers, slot 4 empty |
| `+0x58` | `u32` | time | slot 0's time input |
| `+0x5F` | `u8` | flags | bit `0x2` skips the look and physics applies |
| `+0x62` | `u8` | denyPhys | bone physics denied |
| `+0x63` | `u8` | sway | non-zero runs slot 0 only |
| `+0x68` | `u32[2]` | linked | record indices, the low word of each read as the index; a dword `+0x6C` of -1 means none |
| `+0x70` | `u32[2]` | linkedRec | encoded record pointers |
| `+0x78` | `u32[2]` | linkedBones | encoded bone arrays |

Staged look command (render record `+0x580`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | request | bits as in the table above |
| `+0x04` | `f32[3]` | target | frames, a, b |
| `+0x20` | `u32[3]` | sourceA |  |
| `+0x30` | `u32[3]` | sourceB |  |
| `+0x40` | `f32[3]` | eyes | frames, x, y |

Look controller (rig slot 2):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x05` | `u8` | mode | low nibble; `0x11` when on |
| `+0x10` | `f32[2]` | angles | current |
| `+0x18` | `f32` | duration | minimum blend frames |
| `+0x1C` | `u8` | state | bit `0x1` on, `0x2` asleep, `0x4` confused, `0x20` neutral |
| `+0x1D` | `u8` | modes | low nibble from request bit `0x4` |
| `+0x1E` | `u8` | limits | low nibble the angle lock |
| `+0x50` | `f32[3]` | sourceB |  |
| `+0x5C` | `u32` | kindB | 0 vector, 1 bones, 2 angles, 3 direction |
| `+0x60` | `f32[3]` | sourceA |  |
| `+0x6C` | `u32` | kindA |  |
| `+0x70` | `f32` | progress |  |
| `+0x74` | `f32` | rate |  |
| `+0x78` | `f32[2]` | start |  |
| `+0x88` | `u32` | blending |  |

Render-record fields:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x304` | `u32` | flags | bits `0x40`, `0x80`, `0x100`, `0x8000`, `0x10000` the controller requests |
| `+0x40B` | `u8` | timedOn | mask `0xE0` copies of the talking-head bits |
| `+0x4BC` | `f32` | shake | body-shake amount |
| `+0x640` | `f32[3]` | timers | lip flap, nod, head shake |
| `+0x660` | `f32[3]` | lastKind1 |  |
| `+0x66C` | `u8` | slide | high nibble kind 1, low nibble kind 0 |
| `+0x66D` | `u8` | focusFlags | bit `0x1` keep the source height, bit `0x2` snap |
| `+0x670` | `f32[4]` | focus |  |
| `+0x680` | `f32[4]` | second |  |
| `+0x690` | `f32[3]` | lastKind0 |  |

### What each model file holds

The tables cover `@FCP` section 2 of the 1,066 `.cm` models. The slots are offsets from the section until `0x003E1C50`
binds them, and a controller's inner table offset is from the controller.

| Slot | Table, count | Entry bytes | Bones | Read at |
|---|---|---|---|---|
| 1 | `+0x30`, `u8 +0x34` | `0x50` | `u32` entry `+0x0C` | `0x005124D0`, `0x005129EA` |
| 2 | `+0x00`, `u8 +0x04` | `0x60` | `u32` entry `+0x00` | `0x00514F20`, `0x0051541B` |
| 3, 13 | `+0x00`, `u32 +0x04` | `0x50` | `u32` entry `+0x00` | `0x00471E40`, `0x0047235A` |
| 5 | `+0x10`, `u8 +0x14` | `0x70` | `u16` entry `+0x00` | `0x0051AA30`, `0x0051AF4D` |
| 10 | `+0x00`, `u32 +0x04` | `0x10` | `u32` entry `+0x00` | `0x00518D50`, `0x00518E1E` |
| 11 | `+0x00`, `u16 +0x04` | `0x60` | `u32` entry `+0x00` | `0x00519170`, `0x005196A7` |
| 8 | none | - | `u32 +0x88`, `+0x8C` | `0x00516970` |
| 9 | none | - | `u32 +0x80`, `+0x84` | `0x005186A0` |
| 14 | none | - | `u32 +0xC0`, `+0xC4`, `+0xC8` | `0x0051A280` |
| 15 | none | - | `u32 +0x5C`, `+0x9C`, `+0xDC` | `0x00472CD0` |
| 16 | none | - | `u16 +0x32` | `0x0051B330` |
| 6, 7, 12 | none | - | special bone `0x104`, `@FCP` payload `+0x3A` | `0x003E5AD0`, `0x004717E0`, `0x00471230` |

A bone is a position in the model's `@FTR` nodes. Every bone in the tables is below that node count or is the
no-bone value. The oscillator tree is on [model oscillators](model-oscillators-and-pose-sequencer.md).

| Fact | Value |
|---|---|
| models with no controller | 471 of 1,066 |
| controllers | 3,816 |
| models per slot, 0 to 8 | 364, 101, 374, 315, 52, 14, 471, 471, 56 |
| models per slot, 9 to 16 | 109, 110, 21, 344, 387, 13, 224, 390 |
| bones | 10,640 named, 3,456 the no-bone value |
| of the no-bone values | 3,347 oscillator links, 107 at slot 9 `+0x84`, 2 at slot 9 `+0x80` |
| oscillator entries, chains, links | 1,449, 3,729, 9,284 |
| oscillator pairs, lists a to e | 8,462; 1,567, 38, 1,624, 2,677, 79 |
| oscillator sub-records, lists a to e | 3,809, 142, 3,734, 8,312, 312 |

Slot 4 holds bytes in 52 models, and no controller reads them through the slot: `0x003E1C50` binds every other slot,
and entry 4 of both switch tables goes to the exit¹. In all 52 the bytes start with the
offset `0x20` and a `u32` count, and their span is `0x20 + count * 0x50`.
[`model-rig-controllers.tsv`](model-rig-controllers.tsv) keeps them.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E15C8`, `0x003E1888` |

</details>

The tables hold what the file stores. The file does not hold the state that binding sets¹,
and a script's or a motion's request is on top of what these tables show.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0040EEA0`, `0x003E1C50` |

</details>

### Columns of the rig tables

The tables are [`model-rig-headers.tsv`](model-rig-headers.tsv),
[`model-rig-controllers.tsv`](model-rig-controllers.tsv), [`model-rig-entries.tsv`](model-rig-entries.tsv),
[`model-rig-fields.tsv`](model-rig-fields.tsv) and
[`model-rig-oscillator-records.tsv`](model-rig-oscillator-records.tsv).

| column | what it holds |
|---|---|
| headers: `path`, `name` | the model, and its `@FCP` entry name |
| headers: `section_offset`, `section_bytes` | section 2's file offset, and payload `+0x24` |
| headers: `controllers`, `first_controller` | non-zero slots, and the lowest slot offset |
| headers: `slots`, `tail_hex` | the 17 slot dwords, and the bytes from `+0x44` to the first controller |
| headers: `special_bone_104` | `@FCP` payload `+0x3A` |
| controllers: `path`, `slot`, `controller` | the model, the slot and the name from the table above |
| controllers: `section_offset`, `file_offset`, `span` | the slot's value, the file offset, bytes to the next one |
| controllers: `bound` | `no` for slot 4, `yes` otherwise |
| controllers: `table_offset`, `entries`, `entry_bytes` | the inner table, for slots that have one |
| controllers: `raw_hex` | the controller's bytes as stored |
| entries: `path`, `slot`, `controller`, `entry`, `field` | the place, and the bone field's offset |
| entries: `bone`, `bone_key`, `bone_parent` | the node position or `none`, its key and its parent |
| entries: `file_offset`, `entry_hex` | the file offset, and the entry's bytes, `-` for a bone in the controller |
| fields: `path`, `slot`, `controller`, `entry` | the place, `-` for a controller's own field |
| fields: `field`, `type`, `name`, `read_at`, `value` | the offset, the type, its use, a reader, the stored value |
| oscillator: `path`, `entry`, `kind`, `index`, `owner` | the place in the tree above |
| oscillator: `file_offset`, `bytes`, `count`, `raw_hex` | the record's offset, size, count byte and bytes |
| oscillator: `bone`, `bone_key`, `bone_parent` | a link's bone, as in the entries table |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

Counts of the talking-head verbs in the 1,114 `us` scripts
([calls per verb](character-rig-and-look-rig-verb-calls.tsv), [calls per first argument](character-rig-and-look-rig-verb-first-arguments.tsv), [calls per frame count](character-rig-and-look-rig-verb-frames.tsv)), and tables from the
executable image.

| Fact | Value |
|---|---|
| `setkutipakustatus` | 28,035 calls in 354 scripts; 14,201 with 1 and 13,834 with 0 |
| `setunazukistatus` | 26,389 calls in 347 scripts |
| `setkubifuristatus` | 1,179 calls in 164 scripts |
| timed forms `_4a2`, `_4a3`, `_4a4` | 160, 122 and 6 calls; the commonest lengths 150, 210 and 90 frames |
| staged-look forwarders | 18: every function whose first two instructions are `add rcx, 0x580` and a `jmp` |
| Float bob cycle `0x01F223B0` | 60 entries, a sine of amplitude 0.067 |
| Float rise `0x01F22590`, settle `0x01F22670` | 28 entries from 0.09 to 1.0 with a peak of 1.03; 30 entries from 1.0 to 0 |
| flinch curves `0x01F22130`, `0x01F22170` | 8 entries each, 0 at both ends, at most 0.08 |
| focus ease `0x01F20C80` | 60 entries from 0.0097 to 1.0 |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

- `0x02B59D60`: the slot 0 override, read only.
- `0x02B59D64`: suppresses the physics applies.
- `0x02B59D68`: set while the status display is turned off (the display-deny latch `0x003E7C70`, [Character status visuals](character-status-visuals.md#the-denial-latches)); suppresses the status-motion applies.
- `0x022C6F28 + 0x48800`: the head of the active-record list both per-record phases walk.

### The motion tables' counts and scales

The Float bob, nod and head shake tables hold one entry per frame at 30 fps. Their counts and per-pattern scales are
image values that only the 60 fps stretch, `0x0033F020` through `0x004718F0`, `0x00472580` and `0x00473210`, writes: each
count is doubled in place and each scale halved: `count = count + count`, `scale = scale × 0.5` (`0x0047259A`,
`0x0047259D`, `0x00471907`, `0x00473230`, `0x00473233`; 0.5 from `0x00D22600`). The nod and head shake counts are also copied,
as their low byte, into the byte tables their updates read¹. Every compare below is unsigned.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004725AC`, `0x00473248` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F223A0` | `u32` | 60 | the Float cycle `0x01F223B0`'s entry count: the phase `+1` wraps to 0 when it is not below it (`0x00471755`-`0x0047175F`) | `0x004718F0` (`0x00471912`) | `0x004718F0` (`0x004718F4`); `0x004716A0` (`0x00471755`) |
| `0x01F223A4` | `u32` | 28 | the rise curve `0x01F22590`'s count, also the count `0x01F22760` is stretched to: while active, the counter `+2` stops at count − 1 (`0x0047178E`-`0x0047179A`) | `0x004718F0` (`0x00471918`) | `0x004718F0` (`0x0047190A`, `0x00471931`, `0x00471961`); `0x004716A0` (`0x0047178E`) |
| `0x01F223A8` | `u32` | 30 | the settle curve `0x01F22670`'s count, also the count `0x01F227A0` is stretched to: while inactive, the running byte `+3` clears when `+2` reaches it (`0x0047171B`-`0x00471723`); the set-up `0x00471660` (from `0x003E3D70`) starts `+2` at its low byte − 1 (`0x00471684`-`0x0047168D`) | `0x004718F0` (`0x00471926`) | `0x004718F0` (`0x0047191E`, `0x00471949`, `0x00471979`); `0x004716A0` (`0x0047171B`); `0x00471660` (`0x00471684`, a byte load) |

The nod keeps eight patterns: the count of pattern *p* is the `u32` at `0x01F227E0` + 4*p*, the length of its two
three-channel signed-byte curves from `0x01F22800`¹, and its byte copy at `0x01F240F0` + *p* is
what `0x004723E0` stores at the controller's `+0x1C`². The scale of curve *n* of pattern *p* is
the `f32` entry 2*p* + *n* from `0x01F23FF0`, which `0x00471B60` multiplies into each sample³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00472660`-`0x00472800` |
| ² | `0x0047250D`-`0x0047251D` |
| ³ | `0x00471CBA`, `0x00471CFC`, `0x00471D38` |

</details>

The curves of each pattern, which `0x004723E0` takes through the jump table at `0x0047252C`¹ and
`0x00472580` stretches with `0x0033E990(curve, count, 3)` after the `count = count + count` above²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004723EF`-`0x004724BA` |
| ² | `0x00472580`-`0x00472800` |

</details>

| Pattern | First curve | Second curve |
|---:|---|---|
| 0 | `0x01F22800` | `0x01F22968` |
| 1 | `0x01F22AD0` | `0x01F22C38` |
| 2 | `0x01F22DA0` | `0x01F22FBC` |
| 3 | `0x01F231E0` | `0x01F23348` |
| 4 | `0x01F234B0` | `0x01F23618` |
| 5 | `0x01F23780` | `0x01F238E8` |
| 6 | `0x01F23A50` | `0x01F23BB8` |
| 7 | `0x01F23D20` | `0x01F23E88` |

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F227E4` | `u32` | 60 | nod pattern 1's count | `0x00472580` (`0x004725CD`) | `0x00472580` (`0x004725A0`, `0x004726B0`, `0x004726C8`) |
| `0x01F227E8` | `u32` | 90 | nod pattern 2's count | `0x00472580` (`0x004725E5`) | `0x00472580` (`0x004725C4`, `0x004726E0`, `0x004726F8`) |
| `0x01F227EC` | `u32` | 60 | nod pattern 3's count | `0x00472580` (`0x00472607`) | `0x00472580` (`0x004725DF`, `0x00472710`, `0x00472728`) |
| `0x01F227F0` | `u32` | 60 | nod pattern 4's count | `0x00472580` (`0x00472637`) | `0x00472580` (`0x00472601`, `0x00472740`, `0x00472758`) |
| `0x01F227F4` | `u32` | 60 | nod pattern 5's count | `0x00472580` (`0x00472654`) | `0x00472580` (`0x00472627`, `0x00472770`, `0x00472788`) |
| `0x01F227F8` | `u32` | 60 | nod pattern 6's count | `0x00472580` (`0x00472674`) | `0x00472580` (`0x00472648`, `0x004727A0`, `0x004727B8`) |
| `0x01F227FC` | `u32` | 60 | nod pattern 7's count | `0x00472580` (`0x00472687`) | `0x00472580` (`0x0047266C`, `0x004727D0`, `0x004727E8`) |
| `0x01F240F1` | `u8` | 60 | nod pattern 1's frame count | `0x00472580` (`0x004725D4`) | `0x004723E0` (`0x00472510`) |
| `0x01F240F2` | `u8` | 90 | nod pattern 2's frame count | `0x00472580` (`0x0047260E`) | `0x004723E0` (`0x00472510`) |
| `0x01F240F3` | `u8` | 60 | nod pattern 3's frame count | `0x00472580` (`0x00472615`) | `0x004723E0` (`0x00472510`) |
| `0x01F240F4` | `u8` | 60 | nod pattern 4's frame count | `0x00472580` (`0x00472641`) | `0x004723E0` (`0x00472510`) |
| `0x01F240F5` | `u8` | 60 | nod pattern 5's frame count | `0x00472580` (`0x0047265A`) | `0x004723E0` (`0x00472510`) |
| `0x01F240F6` | `u8` | 60 | nod pattern 6's frame count | `0x00472580` (`0x0047267A`) | `0x004723E0` (`0x00472510`) |
| `0x01F240F7` | `u8` | 60 | nod pattern 7's frame count | `0x00472580` (`0x0047268D`) | `0x004723E0` (`0x00472510`) |
| `0x01F24000` | `f32` | 6.06e-05 | the scale of pattern 2's curve 0; the 16-byte store also covers pattern 2's curve 1 and pattern 3's two (`0x01F24004`-`0x01F2400F`) | `0x00472580` (`0x004725EC`) | `0x00472580` (`0x004725B9`); `0x00471B60` (`0x00471CBA`, `0x00471CFC`, `0x00471D38`) |
| `0x01F24010` | `f32` | 1.95e-04 | pattern 4's curve 0; the store covers patterns 4 and 5 | `0x00472580` (`0x00472620`) | `0x00472580` (`0x004725F3`); `0x00471B60` (`0x00471CBA`, `0x00471CFC`, `0x00471D38`) |
| `0x01F24020` | `f32` | 7.44e-05 | pattern 6's curve 0; the store covers patterns 6 and 7 | `0x00472580` (`0x00472662`) | `0x00472580` (`0x0047262D`); `0x00471B60` (`0x00471CBA`, `0x00471CFC`, `0x00471D38`) |

The head shake keeps five patterns: the count of pattern *p* is the `u32` at `0x01F24100` + 4*p*, the length of its
three curves¹, and its byte copy at `0x01F264A8` + *p* is the frame count `0x00472970` reads in
each call of the pattern². The scale of bone *n* of pattern *p* is the `f32` entry 3*p* + *n* from
`0x01F24118`³, multiplied into each channel, `channel += sample × scale × [controller + 0x10]`
with `sample` the pattern's signed curve byte⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00473308`-`0x00473445` |
| ² | `0x00472A34` |
| ³ | `0x00472A3D`-`0x00472A48` |
| ⁴ | `0x00472B14`-`0x00472B32`; `0x00472B22`, `0x00472B5B`, `0x00472B94` |

</details>

The curves of each pattern, which `0x00473210` stretches the same way¹; bone *b* reads the row's
curve *b*, counting from 0, through the offset `3 × (3 − [0x01DFE0B4]) × frames × b`²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00473210`-`0x0047345C` |
| ² | `0x00472AFE`-`0x00472B14` |

</details>

| Pattern | Curves |
|---:|---|
| 0 | `0x01F24160`, `0x01F243B8`, `0x01F24610` |
| 1 | `0x01F24870`, `0x01F24AC8`, `0x01F24D20` |
| 2 | `0x01F24F80`, `0x01F251D8`, `0x01F25430` |
| 3 | `0x01F25690`, `0x01F258E8`, `0x01F25B40` |
| 4 | `0x01F25DA0`, `0x01F25FF8`, `0x01F26250` |

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F24104` | `u32` | 100 | head shake pattern 1's count | `0x00473210` (`0x00473267`) | `0x00473210` (`0x00473237`, `0x0047333D`, `0x00473355`, `0x0047336D`) |
| `0x01F24108` | `u32` | 100 | pattern 2's count | `0x00473210` (`0x00473287`) | `0x00473210` (`0x0047325A`, `0x00473385`, `0x0047339D`, `0x004733B5`) |
| `0x01F2410C` | `u32` | 100 | pattern 3's count | `0x00473210` (`0x004732B7`) | `0x00473210` (`0x00473281`, `0x004733CD`, `0x004733E5`, `0x004733FD`) |
| `0x01F24110` | `u32` | 100 | pattern 4's count | `0x00473210` (`0x004732CD`) | `0x00473210` (`0x004732A8`, `0x00473415`, `0x0047342D`, `0x00473445`) |
| `0x01F264A9` | `u8` | 100 | pattern 1's frame count | `0x00473210` (`0x0047326E`) | `0x00472970` (`0x00472A34`) |
| `0x01F264AA` | `u8` | 100 | pattern 2's frame count | `0x00473210` (`0x0047328D`) | `0x00472970` (`0x00472A34`) |
| `0x01F264AB` | `u8` | 100 | pattern 3's frame count | `0x00473210` (`0x004732BD`) | `0x00472970` (`0x00472A34`) |
| `0x01F24128` | `f32` | 1.94e-04 | the scale of pattern 1's bone 1; the 16-byte store also covers pattern 1's bone 2 and pattern 2's bones 0 and 1 (`0x01F2412C`-`0x01F24137`) | `0x00473210` (`0x0047329E`) | `0x00473210` (`0x00473260`); `0x00472970` (`0x00472B22`, `0x00472B5B`, `0x00472B94`) |
| `0x01F24138` | `f32` | 2.88e-04 | pattern 2's bone 2; the store also covers pattern 3's three bones (`0x01F2413C`-`0x01F24147`) | `0x00473210` (`0x004732D9`) | `0x00473210` (`0x004732AE`); `0x00472970` (`0x00472B22`, `0x00472B5B`, `0x00472B94`) |
| `0x01F24148` | `f32` | 1.18e-04 | pattern 4's bone 0 | `0x00473210` (`0x004732EC`) | `0x00473210` (`0x004732E0`); `0x00472970` (`0x00472B22`, `0x00472B5B`, `0x00472B94`) |
| `0x01F2414C` | `f32` | 1.94e-04 | pattern 4's bone 1 | `0x00473210` (`0x00473296`) | `0x00473210` (`0x00473228`); `0x00472970` (`0x00472B22`, `0x00472B5B`, `0x00472B94`) |
| `0x01F24150` | `f32` | 2.88e-04 | pattern 4's bone 2 | `0x00473210` (`0x00473300`) | `0x00473210` (`0x004732F4`); `0x00472970` (`0x00472B22`, `0x00472B5B`, `0x00472B94`) |

</details>

## Modding notes

- A script's lip flap, nod or head shake takes effect at the next dirty pass; a timed form ends through the same path
  as the plain off.
- A staged look is consumed by one pass; staging two requests of one group before the pass keeps the second.
- The look, eye, lip flap, nod, head shake and body shake requests reach the attached pieces through the record
  hierarchy, except a piece `0x00426220` rejects or one without a rig. The Confuse, Immobilize and Float motions switch
  only the rig of the character's own render record¹.
- At 60 fps the focus-point slide is skipped, because `8 × 2` does not fit the countdown nibble.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E7650` |

</details>

## Related

- [Character status visuals](character-status-visuals.md): the status arms that switch controllers 3, 6 and 7.
- [Character render records](character-render-records.md): the record, its hierarchy and the dirty pass.
- [Authored presentation commands](authored-presentation-commands.md): commands `0x13` and `0x24`.
- [Model oscillators and pose sequencer](model-oscillators-and-pose-sequencer.md): slot 0.
- [Model files](model-files-cm-ca.md): the model block at record `+0x400` and the `@FRM` chunk.
- [Facing and steering](../Movement-And-Pathfinding/facing-and-steering.md): the steering record.
- [Verb table](../Scripts-And-Script-Commands/verb-table.md): the verbs and their handlers.
- [HP and KO](../Damage-And-Battle-Formulas/hp-and-ko.md): events `0x2005` and `0x2006`.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 1 call with 1 other topic</summary>

**Gameplay** (explained on [battle locomotion](../Movement-And-Pathfinding/battle-locomotion.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0046F460`](character-rig-and-look.md) | is called by | [`0x00339630`](../Battle-Actions/action-phases.md) (on action phases) |

</details>
