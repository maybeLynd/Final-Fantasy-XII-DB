[Home](../../README.md) / [Controls and input](README.md) / Phyre input semantics

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Phyre input semantics: the type, axis and pad-button names of the engine's input sources, how a source turns them into codes, and the one path that reads them | reference | Controls and input | Engine input registries | Each named object of PhyreEngine's three input-semantic registries (the input types, the axes and the pad buttons): its class, code, registry, initialiser, teardown and every function that writes or reads it, with the input-source classes that point at them, how a source resolves its semantics to codes and falls back, the evaluator that reads a source against the devices, and why the shipped game never runs it. | 0x02EB8260, 0x02EB82D8, 0x02EB8348, 0x02EB8270, 0x02EB82E0, 0x02EB8350, 0x0079CFB0, 0x0079E2C0, 0x0079DA10, 0x00873FB0, 0x00873FE0, 0x00874080, 0x00874120, 0x00874170, 0x00873100, 0x008760A0, 0x00876490, 0x008768A0, 0x00879750 |

## What it lists

PhyreEngine's input module describes an input as a list of sources, and each source names what it reads through
semantics: static named objects in three registries. The type semantics say which device a source reads (the 25 listed in the next paragraph),
the axis semantics name a stick axis, and the pad-button semantics name a
pad button. This page lists every one of those objects in
[`phyre-input-semantics.tsv`](phyre-input-semantics.tsv).

The 25 type semantics, in table order: `Key`, `JoypadButton`, `JoypadAxis`, `MouseButton`, `MouseDeltaX`, `MouseDeltaY`, `TouchDragX`, `TouchDragY`, `TouchTwoFingerDragX`, `TouchTwoFingerDragY`, `TouchPinch`, `TouchRotate`, `MotionQuatX`, `MotionQuatY`, `MotionQuatZ`, `MotionQuatW`, `MotionAngularVelocityX`, `MotionAngularVelocityY`, `MotionAngularVelocityZ`, `MotionLinearAccelerationX`, `MotionLinearAccelerationY`, `MotionLinearAccelerationZ`, `VisionTrackerX`, `VisionTrackerY`, `VisionTrackerZ`.

### What the player sees

Nothing. The game reads its keys, buttons and sticks through its own control code ([Controls](controls.md)). The
engine's input sources described here are reached only through a script method of the application, which the game
never calls, so none of these names changes how the game plays.

### The three registries

Each semantic is a static object: a vtable, a name and a link, and for axes and pad buttons a code. At start-up one
small initialiser per object passes it to its registry's insert and registers its teardown with `atexit`; the insert
refuses a null name (`0x11`) or a duplicate (`0x12`) and otherwise pushes the object at the front of the list, the
shape [static initialisation and teardown](../Compiler-And-C-Runtime/static-initialisation-and-teardown.md)
describes (`0x008760A0`: `0x008760AE`, `0x00876116`, `0x00876100`-`0x0087610A`).

The three inserts `0x008760A0`, `0x00876490` and `0x008768A0` are the same code on their own heads. The duplicate test
compares the name byte for byte with that of every object on the list¹; the push stores the
old head at the object's `+0x10`, makes the object the head and returns 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008760D0`-`0x008760FE` |
| ² | `0x00876100`-`0x0087610A` |

</details>

| Class | Objects | vtable | Head | Insert | Named-semantic descriptor |
|---|---|---|---|---|---|
| `PInputTypeSemantic` | 25, `0x01F44D90`-`0x01F44FD0`, no code | `0x01CD7F68` | `0x02EB8260` | `0x008760A0` | `0x02EB8270` |
| `PInputAxisSemantic` | 10, `0x01F45008`-`0x01F45128`, codes 1-10 | `0x01CD80B8` | `0x02EB82D8` | `0x00876490` | `0x02EB82E0` |
| `PInputJoypadButtonSemantic` | 44, `0x01F45148`-`0x01F456A8`, codes 0 and 11-26 | `0x01CD8448` | `0x02EB8348` | `0x008768A0` | `0x02EB8350` |

The pad-button vtable has a second slot, `0x00879750`, which returns the code at `+0x18`; the type and axis vtables
hold only the deleting destructor (`0x01CD7F68`, `0x01CD80B8`; the next qword is the class name). Two more registries
of the same module, the key names and the mouse-button names (head `0x02EB8428`), are on
[Control names](control-names.md) and
[static initialisation and teardown](../Compiler-And-C-Runtime/static-initialisation-and-teardown.md).

### The exit teardowns

Each object's teardown stores the class vtable back into the object and unlinks it from its list (`0x008B9950`:
`0x008B9957`, `0x008B99A3`-`0x008B99AA`). The teardowns run from the runtime's exit table, which the game's normal quit
does not reach ([static initialisation and teardown](../Compiler-And-C-Runtime/static-initialisation-and-teardown.md)).
The deleting destructors `0x00876020`, `0x00876410` and `0x008767F0` do the same store and unlink through the object
they are given¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00876030`, `0x00876420`, `0x00876800` |

</details>

### The named-semantic descriptors

Each class has a reflection descriptor that lets a pointer to one of its objects be stored and read as the object's
name. `0x00875F00`, `0x008762F0` and `0x008766D0` build them once each, under the guards `0x02EB82D0`, `0x02EB8340` and
`0x02EB83B0`, by calling `0x006B6820`:

| Descriptor | Class name | Size | `+0x40` name getter | `+0x48` name resolver | vtable | Slot 9: find | Slot 10: list |
|---|---|---|---|---|---|---|---|
| `0x02EB8270` | `PInputTypeSemantic` | `0x18` | `0x00876870` | `0x00876130` | `0x01CD7F90` | `0x00876280` | `0x008761A0` |
| `0x02EB82E0` | `PInputAxisSemantic` | `0x20` | `0x00876870` | `0x00876520` | `0x01CD80E0` | `0x00876670` | `0x00876590` |
| `0x02EB8350` | `PInputJoypadButtonSemantic` | `0x20` | `0x00876870` | `0x00876930` | `0x01CD8480` | `0x00876A80` | `0x008769A0` |

- `0x00876870` returns the object's name and its length with the terminator¹.
- The resolvers walk the list comparing names, store the object found through their first argument and return 0, or
  store 0 there and return `0x13` when the name is null or no object has it².
- Slot 9 returns the object with a name, or 0³; slot 10 copies every object pointer into
  an array⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00876870`-`0x00876894` |
| ² | `0x00876130`-`0x00876196` |
| ³ | `0x00876280`-`0x008762D6` |
| ⁴ | `0x008761A0` |

</details>

`0x006B6820(descriptor, name, size, alignment, getter, resolver)` makes the three qwords at `+0x08`, `+0x10` and `+0x18`
point at `+0x08`, zeroes the dword `+0x20` and the qword `+0x28`, and stores the name at `+0x30`, the two dwords at
`+0x38` and `+0x3C`, the getter at `+0x40`, the resolver at `+0x48` and the vtable `0x00D80970` at `+0x00`. The node at
`+0x50` goes to the front of the list whose head is `0x01F2EBB8`: its `+0x00` takes the old head, its `+0x08` the
address `0x01F2EBB8`, and both the head and the old head's `+0x08` take the node. It returns the descriptor¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006B6820`-`0x006B6891` |

</details>

These are the type-reference hooks of [Phyre reflection](../PhyreEngine/phyre-reflection.md): the
loader resolves a semantic member through `+0x48`. The PInputs module register `0x00875E10`
([Phyre modules](../PhyreEngine/phyre-modules.md)) adds the three descriptors to the type tree¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00875EA0`, `0x00875EBA`, `0x00875EE1` |

</details>

Before the descriptors `0x00875E10` calls 28 functions, the first `0x0086DA70` (below) and the last `0x0086D990`;
`0x0086D670`, which registers `m_name` of `PInputAction`, is the 27th¹. It then passes six
descriptors to `0x006388C0`, in this order: those of `0x008762F0`, `0x008793D0`, `0x008766D0`, `0x00876AE0`, `0x00876EC0` and
`0x00875F00`², and returns 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00875E14`-`0x00875E9B` |
| ² | `0x00875EA0`-`0x00875EE9` |

</details>

The three that are not in the table build the descriptors of `PInputChannelSemantic`¹, `PInputKeySemantic`² and `PInputMouseButtonSemantic`³. On every call `0x0086D990` passes the descriptor of
`PInputMap`⁴ to `0x006388C0`, which enters it in the type tree unless a type of that name is there already,
and then calls `0x0086E470` with the type name `PArray<PInputAction *>` from `0x01F44D68`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008793D0` |
| ² | `0x00876AE0` |
| ³ | `0x00876EC0` |
| ⁴ | `0x02EB6DF0` |

</details>

The first such call builds that array type¹ and enters it in the tree too². Once, behind the guard `0x02EB7620`, `0x0086D990` builds the record `0x02EB75C0` of the member
`m_inputActions`, a `PArray<PInputAction *>` at `+0x00`, gives it the array-member vtable `0x01CD6770` and files the
exit handler `0x008B96D0` for it. It ends in a jump to `0x00639450` with the descriptor, which links the class into its
namespace and marks its members as registered³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02EB7860` |
| ² | `0x0086E4B8`-`0x0086E585`, `0x0086E58A`-`0x0086E77E` |
| ³ | `0x0086D99D`-`0x0086DA5D` |

</details>

`0x008793D0`, `0x00876AE0` and `0x00876EC0` have the shape of the three in the table: class size `0x20`, alignment 8, the
name getter `0x00876870` and a resolver that searches the class's own list for a name and answers as the resolvers above
do¹. `0x008793D0` builds `0x02EB9D90` under the guard
`0x02EB9DF0`, with the resolver `0x00879600` for the list `0x02EB9D80` and the vtable `0x01CD9938`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00876D10`-`0x00876D76`, `0x008770F0`-`0x00877156`, `0x00879600`-`0x00879666` |
| ² | `0x008793DF`-`0x00879482` |

</details>

`0x00876AE0` builds `0x02EB83C0` under the guard `0x02EB8420`, with the resolver `0x00876D10` for the list `0x02EB83B8` and the
vtable `0x01CD8A08`¹. `0x00876EC0` builds `0x02EB8430` under the guard `0x02EB8490`, with the resolver
`0x008770F0` for the list `0x02EB8428` and the vtable `0x01CD8B20`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00876AEF`-`0x00876B92` |
| ² | `0x00876ECF`-`0x00876F72` |

</details>

Each of the three builds its descriptor on the first call only and answers its address on every call. The first call
also files an exit handler through `0x00808B90`: `0x008C14D0` for `0x008793D0`, `0x008BDB80` for `0x00876AE0` and `0x008BDD10` for
`0x00876EC0`. The handler takes the descriptor out of the list `0x01F2EBB8` again¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0087945D`-`0x00879482`, `0x00876B6D`-`0x00876B92`, `0x00876F4D`-`0x00876F72`, `0x006B68A0`-`0x006B68CA` |

</details>

### The input sources

A source is an object of one of 25 classes derived from `PInputSource` (descriptor `0x02EB52F0`, `0x28` bytes). The
base class reflects four members, registered by `0x0086DA70`: `m_typeSemantic` at `+0x10`¹, `m_id` at
`+0x18`², `m_invert` at `+0x1C`³ and `m_scale` at `+0x20`⁴. Six classes add
semantic pointers, each typed by a named-semantic descriptor:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0086DB02` |
| ² | `0x0086DB71` |
| ³ | `0x0086DBE0` |
| ⁴ | `0x0086DC4F` |

</details>

| Class | Size | vtable | Members | Member type | Registered at |
|---|---|---|---|---|---|
| `PInputSourceKey` | `0x40` | `0x01CD6288` | `m_positiveKeySemantic` `+0x30`, `m_negativeKeySemantic` `+0x38` | key semantic | `0x0086DF22`, `0x0086DF95` |
| `PInputSourceJoypadButton` | `0x40` | `0x01CD62A8` | `m_positiveButtonSemantic` `+0x30`, `m_negativeButtonSemantic` `+0x38` | pad-button semantic | `0x0086DDE2`, `0x0086DE55` |
| `PInputSourceJoypadAxis` | `0x38` | `0x01CD62C8` | `m_joypadAxisSemantic` `+0x30` | axis semantic | `0x0086DD19` |
| `PInputSourceMouseButton` | `0x38` | `0x01CD62E8` | `m_mouseButtonSemantic` `+0x30` | mouse-button semantic | `0x0086E119` |
| `PInputSourceMouseDeltaX` | `0x40` | `0x01CD6308` | `m_modifierButtonSemantic` `+0x30`, `m_modifierKeySemantic` `+0x38` | mouse-button, key semantic | `0x0086E1E2`, `0x0086E255` |
| `PInputSourceMouseDeltaY` | `0x40` | `0x01CD6328` | the same two | mouse-button, key semantic | `0x0086E322`, `0x0086E395` |

The other 19 classes (`PInputSourceTouchDragX` and `Y`, `TouchTwoFingerDragX` and `Y`, `TouchPinch`,
`TouchRotate`, `MotionQuatX`-`W`, `MotionAngularVelocityX`-`Z`, `MotionLinearAccelerationX`-`Z` and
`VisionTrackerX`-`Z`, vtables `0x01CD6348`-`0x01CD6588`) are `0x28` bytes and have no semantic member.

`0x0086DA70` first hands the descriptor `0x02EB52F0` to `0x006388C0`¹ and ends by jumping to `0x00639450` with it². Each member is built once, behind a guard, by
`0x00632960(member, 0x02EB52F0, type, name, offset, flags, 0, 0)` and gets a teardown through `0x00808B90`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0086DA8B` |
| ² | `0x0086DC6D`-`0x0086DC7E` |

</details>

| Member | Offset | Type from | Flags | Member object | Guard | Teardown |
|---|---|---|---|---|---|---|
| `m_typeSemantic` | `0x10` | `0x00875F00` (`0x0086DACC`) | 2 | `0x02EB6EF0` | `0x02EB6F48` | `0x008B97C0` |
| `m_id` | `0x18` | `0x00630180` (`0x0086DB3F`) | 0 | `0x02EB6F50` | `0x02EB6FA8` | `0x008B96C0` |
| `m_invert` | `0x1C` | `0x00630490` (`0x0086DBAE`) | 0 | `0x02EB6FB0` | `0x02EB7008` | `0x008B96F0` |
| `m_scale` | `0x20` | `0x006301F0` (`0x0086DC1D`) | 0 | `0x02EB7010` | `0x02EB7068` | `0x008B97B0` |

The class registrars below share one body. Each calls `0x00632D80(descriptor, 0x006373D0(), name, size, a, base, b)`,
stores the descriptor vtable, sets bit `0x2` of the descriptor's dword `+0xFC` and hands three statics to `0x0063DC80`,
`0x0063DF90` and `0x0063DFA0`, which store their addresses at the descriptor's `+0xC0`, `+0xC8` and `+0xD0`: the places of
the class's default instance and of its two masks¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0063DC80`-`0x0063DFA7` |

</details>

Here a is the alignment, kept at `+0x3C`, base the parent descriptor, at `+0x78`, and b the class's adjustment, at
`+0xF0`¹. The registrar returns the descriptor. For `PInputSource`,
`PInputAction` and `PInputMapper` the base is the answer of `0x006372A0()`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00632DA5`-`0x00632DDA`, `0x00632E4B`-`0x00632E4F` |

</details>

| Registrar | Name | Size | a | Base | b | vtable | The three statics |
|---|---|---|---|---|---|---|---|
| `0x0086B410` | `PInputSource` | `0x28` | `0x10` | `0x006372A0()` | 8 | `0x01CD1170` | `0x02EB5260`, `0x02EB5290`, `0x02EB52C0` |
| `0x0086B2B0` | `PInputAction` | `0x28` | 8 | `0x006372A0()` | 8 | `0x01CD0FE8` | `0x02EB5170`, `0x02EB51A0`, `0x02EB51D0` |
| `0x0086B4C0` | `PInputSourceJoypadAxis` | `0x38` | 8 | `0x02EB52F0` | 0 | `0x01CD2DB8` | `0x02EB43C0`, `0x02EB4400`, `0x02EB4440` |
| `0x0086BCE0` | `PInputSourceMouseButton` | `0x38` | 8 | `0x02EB52F0` | 0 | `0x01CD3868` | `0x02EB4480`, `0x02EB44C0`, `0x02EB4500` |
| `0x00791CD0` | `PInputMapper` | `0x2C8` | 8 | `0x006372A0()` | 0 | `0x01CB10F0` | `0x02EAB830`, `0x02EABB00`, `0x02EABDD0` |
| `0x005D9890` | `PMeshInstanceSegmentContext` | `0x48` | 8 | `0x02E522F0` | 0 | `0x00D38028` | `0x02CBC700`, `0x02CBC750`, `0x02CBC7A0` |

The sites are `0x0086B42B`-`0x0086B49F`, `0x0086B2CB`-`0x0086B33F`, `0x0086B4D6`-`0x0086B549`, `0x0086BCF6`-`0x0086BD69`,
`0x00791CEB`-`0x00791D5F` and `0x005D98A6`-`0x005D9919`. The class's static initialiser replaces the descriptor vtable the
registrar stores: `0x0016A400` puts `0x01CD3048` over the `0x01CD2DB8` of `0x0086B4C0`.

### How a source comes into being

Each class's constructor sits in slot 10 of its class descriptor's vtable, which the class's static initialiser
installs (`0x0016A440` stores `0x01CD24E8`, whose slot 10 `0x01CD2538` holds the `PInputSourceJoypadButton` constructor
`0x00869670`; the 25 initialisers are `0x0016A400`-`0x0016AA00`). For the key, pad-button, mouse-button and mouse-delta
classes the entry only calls the real constructor (`0x00869670` calls `0x0086C460` at `0x0086968F`); the other entries
construct in place.

`0x0016A400`, `0x0016A440` and `0x0016AA00` share one shape: each has the class registrar build the descriptor, clears bit
`0x2` of the descriptor's dword `+0xFC`, stores the descriptor vtable and hands a teardown to `0x00808B90`:

- `0x0016A400` builds `0x02EB55F0` (`PInputSourceJoypadAxis`) through `0x0086B4C0`, clears the bit in `0x02EB56EC`, stores
  `0x01CD3048` and registers `0x008B9240`¹;
- `0x0016A440` builds `0x02EB54F0` (`PInputSourceJoypadButton`) through `0x0086B560`, clears the bit in `0x02EB55EC`, stores
  `0x01CD24E8` and registers `0x008B9260`²;
- `0x0016AA00`, the last, builds `0x02EB6BF0` (`PInputSourceVisionTrackerZ`) through `0x0086C3C0`, clears the bit in
  `0x02EB6CEC`, stores `0x01CD0820` and registers `0x008B9540`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016A400`-`0x0016A430` |
| ² | `0x0016A440`-`0x0016A470` |
| ³ | `0x0016AA00`-`0x0016AA30` |

</details>

`0x0086C3C0` has the body of the class registrars above: the name `PInputSourceVisionTrackerZ`, size `0x28`, a 8, base
`0x02EB52F0`, b 0, vtable `0x01CD0688`, bit `0x2` set in the dword `+0xFC`, and the three statics `0x02EB50E0`, `0x02EB5110`
and `0x02EB5140`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0086C3D6`-`0x0086C44F` |

</details>

`0x0086B560` has the same body: the name `PInputSourceJoypadButton`, size `0x40`, a 8, base `0x02EB52F0`, b 0, vtable
`0x01CD2300`, bit `0x2` set in the dword `+0xFC`, and the three statics `0x02EB4300`, `0x02EB4340` and `0x02EB4380`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0086B576`-`0x0086B5EF` |

</details>

`0x00869670(descriptor, object)` runs `0x0086C460` on its second argument only when that is not null, and returns 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00869687`-`0x00869695` |

</details>

No instruction calls a slot-10 entry directly. The default-buffer builder `0x00639A60` calls it through the descriptor¹ to build the class's default instance at descriptor `+0xC0`. A source a cluster creates is a
byte copy of that instance (`0x0063C961`-`0x0063C974`: the descriptor's `+0x38` bytes from `+0xC0`); only a descriptor
with no default instance has slot 10 construct it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00639B20`, `0x00639B3E` |
| ² | `0x0063C990` |

</details>

- Every constructor stores the vtable, the class descriptor at `+0x08`, its type semantic at `+0x10`, 0 at `+0x18`
  and `+0x1C`, and 1.0 at `+0x20`¹.
- The pad-button, key and mouse-delta constructors then clear `+0x30` and `+0x38` and run their slot 1², so a new key source holds the key `Empty` object in both pointers.
- The pad-axis constructor clears `+0x30` and `+0x28` itself³.
- The mouse-button constructor sets `+0x30` to the mouse-button `Empty` object `0x01F462E8` and reads its code through
  that object's slot 1⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0086C460`-`0x0086C49B`, `0x00866FA0`-`0x00866FD0` |
| ² | `0x0086C4B0`, `0x0086C510`, `0x0086C5E0`, `0x0086C640` |
| ³ | `0x00869E65`, `0x00869E69` |
| ⁴ | `0x0086C568`-`0x0086C57D` |

</details>

The semantic pointers are filled by name when the reflection loader builds a source from data, through the
descriptor's `+0x48` resolver. Slot 2 copies a source: it creates a new object of the same class with
`0x0063A990` (`PCluster::create`), copies `+0x30`, `+0x38` where the class has it, `+0x18`, `+0x1C` and `+0x20`,
and runs the copy's slot 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00873100`-`0x0087315C` |

</details>

The pad-button slot 2 `0x00873100` calls `0x0063A990(cluster, 1, 0x02EB54F0, 0)` for one `PInputSourceJoypadButton` in
the cluster it is given as its second argument¹, takes the object 8 bytes before the
pointer returned², copies `+0x1C` as a byte and the others whole, and returns the copy³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0087310A`-`0x00873121` |
| ² | `0x0087312B` |
| ³ | `0x0087315F` |

</details>

The key slot 2 `0x00873170` is the same code with the key descriptor `0x02EB53F0`¹, and so are the
mouse-delta copies `0x00873610` and `0x00873680` with `0x02EB57F0` and `0x02EB58F0`. The pad-axis copy `0x00873090` and the
mouse-button copy `0x008735A0` copy `+0x30` alone besides `+0x18`, `+0x1C` and `+0x20`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0087317D` |
| ² | `0x008730CA`-`0x008730DE`, `0x008735DA`-`0x008735EE` |

</details>

### Slot 1: from semantics to codes

Slot 1 of each source class that holds semantics stores the code of each semantic at `+0x28` (and `+0x2C` for the
second), replacing a semantic outside the class's band with an `Empty` object first.

| Slot 1 | Class | Out-of-band test | Replacement |
|---|---|---|---|
| `0x00873FE0` | `PInputSourceJoypadButton` | code above 26, a signed test (`0x0087401C`, `0x00874025`); a null semantic is not replaced: it stays null and its code is stored as 0 (`0x00874000`, `0x00874013`, `0x0087403F`, `0x00874061`) | pad-button `Empty` `0x01F45148` (`0x00874015`) |
| `0x00874080` | `PInputSourceKey` | code below 28, a null semantic counting as 0 (`0x008740BC`, `0x008740C5`) | key `Empty` `0x01F456C8` (`0x008740B5`) |
| `0x00874120` | `PInputSourceMouseButton` | null, or a code outside 11-13 (`0x00874138`-`0x0087413E`) | mouse-button `Empty` `0x01F462E8` (`0x00874140`) |
| `0x00874170` | `PInputSourceMouseDeltaX` and `Y` | `+0x30` as for the mouse button (`0x00874188`); `+0x38` null, or the `+0x30` code outside 11-13 (`0x0087419B`-`0x008741B2`) | `0x01F462E8` for `+0x30`, `0x01F456C8` for `+0x38` (`0x008741B4`) |
| `0x00873FB0` | `PInputSourceJoypadAxis` | no test | no replacement; a null semantic gives code 0 (`0x00873FD0`) |

The pad-button, key and mouse slots read a code through the semantic's own slot 1 (`call [rax+8]` at `0x00873FF9`,
`0x0087400E`, `0x0087403A`, `0x00874050`, `0x00874099`, `0x008740AE`, `0x008740DA`, `0x008740F0`, `0x00874135`, `0x00874157`,
`0x00874185`, `0x008741A9`, `0x008741CB`, `0x008741E1`). The axis slot calls `0x00879750` directly¹, since the axis
vtable has no slot 1. In `0x00874170` the test of `+0x38` reads the code of `+0x30`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00873FC2` |
| ² | `0x008741A2` |

</details>

### Where the input mapper lives

The player's controls are read through one input mapper that lasts the whole run. It is part of the application
object itself, at its `+0xE00`: the application's constructor `0x00792350` runs the mapper constructor `0x00792DD0` there¹ and then stores that address at `+0xDF8`². The mapper's descriptor destroy slot `0x0061ECF0`
only returns 1, so nothing tears the mapper down.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00792515` |
| ² | `0x00792557` |

</details>

`0x00792DD0` clears the mapper field by field; it does not zero the whole `0x2C8` bytes. It clears the qwords `+0x00`,
`+0x08`, `+0x18` to `+0x20`, `+0x30` to `+0x80`, the 18 pad pointers `+0x88` to `+0x110`, the seven keyboard pointers
`+0x118` to `+0x148`, `+0x150` to `+0x160`, `+0x16C`, `+0x178` to `+0x188`, `+0x198`, `+0x228` and `+0x2C0`, the
dwords `+0x10` and `+0x194` and the word `+0x168`.

`0x00792DD0` sets the dword `+0x174` to `0x10000` and `+0x2B8` to `0x17`, and returns the mapper¹. `+0x198` and `+0x228` are each cleared by `0x00874D60`, which stores one zero qword and returns
its argument².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00792DDF`-`0x00792EFF` |
| ² | `0x00792E07`-`0x00792E1A`, `0x00874D60`-`0x00874D6A` |

</details>

### Reading a source: the evaluator chain

The application's input object at `+0xDF8`, which its script method `getInputMapper` returns¹, is a
`PInputMapper` (descriptor `0x02EA5560`, named at `0x00791D16`) whose
reflected member `m_inputMap`, at `+0x00`, points at a `PInputMap`². Three functions read sources against
the devices:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079D000` |
| ² | `0x00795627` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x0079CFB0(application, name)` takes the input mapper, finds the action with that name in the input map's `m_inputActions` with `0x00873C70`, returning 0.0 when there is no map or no such action, and jumps to `0x0079E2C0`. | `0x0079CFCE`<br>`0x0079CFE3` |
| 2 | `0x0079E2C0(mapper, action)` runs `0x0079DA10` on each of the action's sources and keeps the value of largest magnitude.<br>• The sources are the pointer array at the action's `+0x18`, counted by its `+0x10` under mask `0x7FFFFFFF`; a null action or a count of 0 returns 0.0, and `0x0079CFB0` never passes a null action.<br>• The kept value starts at 0.0 and is replaced only by a strictly larger magnitude (`jbe` at `0x0079E342`), so the first of two equal magnitudes wins; the value returned keeps its sign. | `0x0079E31B`<br>`0x0079E329`-`0x0079E344`<br>`0x0079E2D8`-`0x0079E2E9`<br>`0x0079CFD6`<br>`0x0079E344`, `0x0079E365` |
| 3 | `0x0079DA10(mapper, source)` picks the device by comparing the source's `+0x10` with the 25 type objects, in the order of the table below, and multiplies the result by `m_scale`: `result × m_scale` (`mulss`, `0x0079E291`). |   |

The sign is 1.0¹, or -1.0² when `m_invert` is set³. A negative
semantic flips the sign (`xorps` with `0x01CEBDA0`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CEBBA8` |
| ² | `0x01CEBC9C` |
| ³ | `0x0079DA1D`-`0x0079DA5E` |

</details>

| Type | Compare | What the evaluator reads |
|---|---|---|
| `Key` | `0x0079DA6A` | keyboard device `[mapper + 0x118 + 8 × m_id]`, `m_id` below 7: the byte at `+0x30 + code − 28` for `+0x28` (sign) and `+0x2C` (minus sign), code − 28 below 256 |
| `JoypadAxis` | `0x0079DAD0` | pad `[mapper + 0x88 + 8 × m_id]`: codes 1, 2, 4 and 5 read the stick values at pad `+0x58`, `+0x60`, `+0x68` and `+0x70` (codes 2 and 5 negated); any other code calls the pad's slot 4 (`0x0079DCBE`) |
| `JoypadButton` | `0x0079DCCA` | pad `[mapper + 0x88 + 8 × m_id]`, `m_id` below 18: the byte at `+0x30 + code − 11` for code − 11 below 17 (codes 11-27); codes 17 and 18 take the trigger value from `0x0079C6C0` (`0x0079DD22`, `0x0079DD6E`) |
| `MouseButton` | `0x0079DD78` | mapper bytes `+0x170`, `+0x172`, `+0x171` for codes 11, 12, 13; the result is 1.0 without the sign (`0x0079DDB1`) |
| `MouseDeltaX`, `MouseDeltaY` | `0x0079DDC3`, `0x0079DE1D` | when the modifier code is 0 or its mouse byte is set: the integer at mapper `+0x184` or `+0x188`, times the sign and 0.05 (`0x008F30E8`) |
| `TouchDragX` to `TouchRotate` | `0x0079DE90`-`0x0079E0DB` | the touch device `0x00796FC0(3, m_id)`: values at `+0x8C`, `+0x90`, `+0xE4`, `+0x170`, and two-finger drags computed with `sqrtf` and `cosf` (`0x0079DF6B`, `0x0079DFBF`) |
| `MotionQuatX` to `MotionLinearAccelerationZ` | `0x0079E134`-`0x0079E214` | the motion device `0x00796FC0(4, m_id)`: floats at `+0xE0`-`+0xEC`, `+0x50`-`+0x58`, `+0x40`-`+0x48` |
| `VisionTrackerX` to `Z` | `0x0079E24A`-`0x0079E279` | the vector at mapper `+0x234 + 16 × m_id`, when the byte at `+0x2B4 + m_id` is set |

For the touch, motion and vision types, each class reads one value:

| Class | Value | Read at |
|---|---|---|
| `TouchDragX`, `TouchDragY` | the touch device's `+0x8C`, `+0x90` | `0x0079DEC7`, `0x0079DF0C` |
| `TouchTwoFingerDragX`, `TouchTwoFingerDragY` | computed from the touch device's `+0x120`, `+0x124` with `cosf` and `sqrtf` | `0x0079DFCD`, `0x0079E095` |
| `TouchPinch`, `TouchRotate` | the touch device's `+0xE4`, `+0x170` | `0x0079E0D0`, `0x0079E0F4` |
| `MotionQuatX`, `Y`, `Z`, `W` | the motion device's `+0xE0`, `+0xE4`, `+0xE8`, `+0xEC` | `0x0079E144`, `0x0079E15F`, `0x0079E17A`, `0x0079E195` |
| `MotionAngularVelocityX`, `Y`, `Z` | the motion device's `+0x50`, `+0x54`, `+0x58` | `0x0079E1AE`, `0x0079E1C6`, `0x0079E1DE` |
| `MotionLinearAccelerationX`, `Y`, `Z` | the motion device's `+0x40`, `+0x44`, `+0x48` | `0x0079E1F4`, `0x0079E20C`, `0x0079E224` |
| `VisionTrackerX`, `Y`, `Z` | the first, second and third float of the mapper's vector | `0x0079E25B`, `0x0079E270`, `0x0079E285` |

For a pad axis with codes 1, 2, 4 or 5 the value is zeroed only when both it and its partner axis (`+0x58` with
`+0x60`, `+0x68` with `+0x70`) are inside their dead zones, the float at each record's `+0x24`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079DB04`-`0x0079DB52` |

</details>

The type compares are not exclusive: `0x0079DA10` runs down all of them for every source, and an arm whose type does not
match is passed over. So `0x00796FC0(3, m_id)` and `0x00796FC0(4, m_id)` are called and the vision byte
`mapper + 0x2B4 + m_id` is read for a source of any type¹.
The key arm needs `m_id` below 7 and the pad-button arm `m_id` below 18; the pad-axis arm and the vision read index by
`m_id` with no bound².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079DE77`-`0x0079DE7F`, `0x0079E109`-`0x0079E111`, `0x0079E235` |
| ² | `0x0079DA7D`, `0x0079DCE0`, `0x0079DAE3`, `0x0079E235`-`0x0079E242` |

</details>

A pad axis with a null pad gives 0.0 for codes 1, 2, 4 and 5 and skips the slot call for any other code¹. The slot call passes the code and its answer `a` gives `a * sign`². A pad button whose byte is set gives the sign, or minus the sign for the negative semantic;
for codes 17 and 18 that value `v` becomes `v * 0x0079C6C0(mapper, code)`³. A mouse button whose
byte is clear gives 0.0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079DAFF`-`0x0079DB02`, `0x0079DCB6`-`0x0079DCB9` |
| ² | `0x0079DCBB`-`0x0079DCC5` |
| ³ | `0x0079DCFF`-`0x0079DD73` |
| ⁴ | `0x0079DDB7` |

</details>

`0x0079C6C0(mapper, code)` walks the 18 pad pointers from `+0x88`. For each pad it calls the pad's slot 4 with the code
when the code is `0x11` or `0x12`, and takes 0.0 for any other code. It stops at the first null pointer or the first
value that is not 0.0 and returns the last value¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079C6D4`-`0x0079C712` |

</details>

The touch arms run only when `0x00796FC0(3, m_id)` answers a device¹. `TouchDragX` and `TouchDragY` need the
device's byte `+0x174` set and its bytes `+0x176` and `+0x177` clear².
`TouchPinch` needs `+0x176` set and `TouchRotate` needs `+0x179` set³. Each value becomes
`value * sign`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079DE87` |
| ² | `0x0079DE9C`-`0x0079DEBD`, `0x0079DEE1`-`0x0079DF02` |
| ³ | `0x0079E0C3`, `0x0079E0E7` |

</details>

The two-finger drags need `+0x177` set. The vectors (`+0x118`, `+0x11C`) and (`+0xF8`, `+0xFC`) are each brought to
length 1 with `sqrtf`, and the drag counts only when their dot product is above `cosf(0.5236)`; 0.5236 radians is 30
degrees. The X value is (`+0x120` + `+0x100`) × sign × 0.5 and the Y value (`+0x124` + `+0x104`) × sign × 0.5¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079DF36`-`0x0079DFE4`, `0x0079E002`-`0x0079E0AC` |

</details>

### The one entry

`0x0079CFB0` has no caller. Its only reference is the `lea` at `0x00794A52`, where `0x007943E0` builds the caller object
`0x02EAC670` (vtable `0x01CB3BD8`, function `0x0079CFB0`) for the method `getInput` that it registers on the application
class¹. `0x007943E0` runs from the application's slot 1, `0x0079F9E0`². `0x0079E2C0` and
`0x0079DA10` each have one caller³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007949E2` |
| ² | `0x0079F9E4` |
| ³ | `0x0079CFE3`, `0x0079E31B` |

</details>

After `0x007943E0`, `0x0079F9E0` calls `0x00794E80`, `0x00795590` and `0x00795320` and returns 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F9E4`-`0x0079F9F8` |

</details>

So a source is read against the devices only when a script calls `getInput` on the application, and only through a
source that the reflection loader built from data. No game function reads a semantic or a source: outside their
initialisers and teardowns, the registry functions, the source classes and the evaluator, the only references to
the 79 objects are the input recorder `0x0079E880` and the input replay `0x0079A120`, which
[the application framework](../PhyreEngine/phyre-application.md) shows are never called in the
shipped game.

### The code space

The pad-button codes are the pad-button band of the game's own control codes: `Button_0`, `Button_Square` and
`Button_X` are 11, through `Button_15` and `Button_Left` at 26, the same codes [keymap.ini](keymap-file.md) stores
and [Control names](control-names.md) lists for the channel names. The key fallback keeps a key source in the
keyboard band, 28 and up. The axis codes 1-10 are a separate space: they select a stick value of the pad, not a
control code. Inside a mouse source, codes 11-13 mean the three mouse buttons; in keymap.ini the mouse buttons are
codes 1-3.

## Columns

[`phyre-input-semantics.tsv`](phyre-input-semantics.tsv), one row per object, sorted by address:

| Column | Meaning |
|---|---|
| `global` | the object's address; its first qword is the vtable pointer |
| `name` | the name string the object points at (`+0x08`) |
| `class` | `PInputTypeSemantic`, `PInputAxisSemantic` or `PInputJoypadButtonSemantic` |
| `code` | the code at `+0x18`, decimal; `-` for a type object, which has no code |
| `registry` | the head of the list the object is inserted into |
| `initialiser` | the static initialiser, with the address of its insert call |
| `teardown` | the exit teardown it registers |
| `writers` | every instruction that stores into the object's vtable slot: the teardown's store and the class's deleting destructor |
| `readers` | every function that takes the object's address or reads its fields, with the instruction |

## Data

### Semantic objects

`InputTypeSemantic` (`0x18` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | vtable | `0x01CD7F68`, stored back by the exit teardown |
| `+0x08` | `void*` | name | the name string, compared by the registry's insert, resolver and find |
| `+0x10` | `void*` | next | the next object in the list, set by the insert `0x008760A0` |

`InputCodeSemantic` (`0x20` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | vtable | `0x01CD80B8` for an axis, `0x01CD8448` for a pad button |
| `+0x08` | `void*` | name | the name string |
| `+0x10` | `void*` | next | the next object in the list, set by `0x00876490` or `0x008768A0` |
| `+0x18` | `u32` | code | returned by `0x00879750`; read by the source slot-1 functions |

### Sources and actions

`PInputSource` (`0x28` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | vtable | the class vtable, `0x01CD6268` for the base class |
| `+0x08` | `void*` | descriptor | the class descriptor, stored by every source constructor (`0x0086C460`-`0x0086C49B`; `0x00869E3D` in the pad-axis constructor `0x00869E20`); no registered member covers it (`0x0086B410` registers the `0x28`-byte class at `0x0086B460`) |
| `+0x10` | `void*` | m_typeSemantic | one of the 25 type objects; compared by `0x0079DA10` |
| `+0x18` | `u32` | m_id | the device index: keyboard below 7, pad below 18 (`0x0079DA7D`, `0x0079DCE0`); m_id (u32), registered by `0x0086DA70` (`0x00632960` at `0x0086DB71`); no shipped .phyre file declares PInputSource |
| `+0x1C` | `u8` | m_invert | 1 makes the sign -1.0 (`0x0079DA1D`); m_invert (u8), registered by `0x0086DA70` (`0x00632960` at `0x0086DBE0`); no shipped .phyre file declares PInputSource |
| `+0x1D` | `u8[3]` | pad1D | alignment bytes after m_invert (u8 at `+0x1C`) up to m_scale (f32 at `+0x20`); no registered member covers it (`0x0086B410` registers the `0x28`-byte class at `0x0086B460`) |
| `+0x20` | `f32` | m_scale | multiplies the result (`0x0079E291`); 1.0 from the constructor; m_scale (f32), registered by `0x0086DA70` (`0x00632960` at `0x0086DC4F`); no shipped .phyre file declares PInputSource |
| `+0x24` | `u8[4]` | pad24 | the bytes after m_scale (`+0x20`) up to the end of the `0x28`-byte base class, where the derived sources' own fields start; no registered member covers it (`0x0086B410` registers the `0x28`-byte class at `0x0086B460`) |

`PInputSourceJoypadButton` (`0x40` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[40]` | base | the PInputSource fields |
| `+0x28` | `u32` | positiveCode | code of `+0x30`, written by `0x00873FE0` |
| `+0x2C` | `u32` | negativeCode | code of `+0x38`, written by `0x00873FE0` |
| `+0x30` | `void*` | m_positiveButtonSemantic | a pad-button object |
| `+0x38` | `void*` | m_negativeButtonSemantic | a pad-button object |

`PInputSourceKey` (`0x40` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[40]` | base | the PInputSource fields |
| `+0x28` | `u32` | positiveCode | code of `+0x30`, written by `0x00874080` |
| `+0x2C` | `u32` | negativeCode | code of `+0x38`, written by `0x00874080` |
| `+0x30` | `void*` | m_positiveKeySemantic | a key object |
| `+0x38` | `void*` | m_negativeKeySemantic | a key object |

`PInputSourceMouseDelta` (`0x40` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[40]` | base | the PInputSource fields; the X and Y classes share this layout |
| `+0x28` | `u32` | modifierButtonCode | code of `+0x30`, written by `0x00874170` |
| `+0x2C` | `u32` | modifierKeyCode | code of `+0x38`, written by `0x00874170` |
| `+0x30` | `void*` | m_modifierButtonSemantic | a mouse-button object |
| `+0x38` | `void*` | m_modifierKeySemantic | a key object |

`PInputSourceJoypadAxis` (`0x38` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[40]` | base | the PInputSource fields |
| `+0x28` | `u32` | axisCode | code of `+0x30`, written by `0x00873FB0` and the constructor `0x00869E20` |
| `+0x2C` | `u8[4]` | pad2C | alignment bytes between axisCode (u32 at `+0x28`) and m_joypadAxisSemantic (pointer at `+0x30`); no registered member covers it (`0x0086B4C0` registers the `0x38`-byte class at `0x0086B50A`) |
| `+0x30` | `void*` | m_joypadAxisSemantic | an axis object |

`PInputSourceMouseButton` (`0x38` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[40]` | base | the PInputSource fields |
| `+0x28` | `u32` | buttonCode | code of `+0x30`, written by `0x00874120` and the constructor `0x0086C520` |
| `+0x2C` | `u8[4]` | pad2C | alignment bytes between buttonCode (u32 at `+0x28`) and m_mouseButtonSemantic (pointer at `+0x30`); no registered member covers it (`0x0086BCE0` registers the `0x38`-byte class at `0x0086BD2A`) |
| `+0x30` | `void*` | m_mouseButtonSemantic | a mouse-button object |

`PInputAction` (`0x28` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x08` | `void*` | m_name | the action name, compared by `0x00873C70` (read through `0x00873C40`); m_name (ptr), registered by `0x0086D670` (`0x00632960` at `0x0086D705`); no shipped .phyre file declares PInputAction; the destructor `0x0086C830` frees it when it owns the text (bit `0x1` clear; `0x0086C8E4`) |
| `+0x10` | `u32` | sourceCount | m_inputSources count; bit `0x80000000` is masked off (`0x0079E2E4`) |
| `+0x14` | `u8[4]` | pad14 | the four bytes between the source count at `+0x10` and the source pointer at `+0x18`, the array header the destructor `0x0086C830` clears (`0x0086C8BB`, `0x0086C8BF`); no registered member covers it (`0x0086B2B0` registers the `0x28`-byte class at `0x0086B300`) |
| `+0x18` | `void*` | sources | m_inputSources, the source pointers `0x0079E2C0` walks |

`0x0086C830` first stores the vtable `0x01CD65A8`. With an owner at `+0x20` it hands each source of the array to
`0x0063ABF0(owner, source + 8)`, or 0 for a null source, for the count under mask `0x7FFFFFFF`¹.
The array storage `+0x18` is freed with `0x00584730` when the pointer is not null and bit `0x80000000` of the count
dword is clear: a count of 0 skips the first test² but not the second³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0086C84C`-`0x0086C89A` |
| ² | `0x0086C89C`-`0x0086C8B5` |
| ³ | `0x0086C8C2`-`0x0086C8D7` |

</details>

`0x0086C830` then sets the pointer and the count to 0 (`0x0086C8DD`-`0x0086C8E1`, and `0x0086C8BB`-`0x0086C8BF` after the first
test). Last, it frees the qword `+0x08` with `0x00584730` when that is not null and its bit `0x1` is clear¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0086C8E4`-`0x0086C8F5` |

</details>

`0x00873C40` returns the qword `+0x08` less bit `0x1` of its low byte, the name pointer without its ownership bit¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00873C40`-`0x00873C4B` |

</details>

`PInputMapper` (`0x2C8` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x014` | `u8[4]` | bytes14 | the four bytes after the dword the constructor `0x00792DD0` clears at `+0x10` (`0x00792EFF`), before the qword it clears at `+0x18` (`0x00792DE6`); no registered member covers it (`0x00791CD0` registers the `0x2C8`-byte class at `0x00791D20`) |
| `+0x028` | `u8[8]` | bytes28 | the eight bytes between the qword the constructor `0x00792DD0` clears at `+0x20` (`0x00792DEA`) and the one it clears at `+0x30` (`0x00792DEE`); no registered member covers it (`0x00791CD0` registers the `0x2C8`-byte class at `0x00791D20`) |
| `+0x2BC` | `u8[4]` | bytes2BC | the four bytes between the dword the constructor `0x00792DD0` sets to `0x17` at `+0x2B8` (`0x00792E1F`) and the qword it clears at `+0x2C0` (`0x00792E30`); no registered member covers it (`0x00791CD0` registers the `0x2C8`-byte class at `0x00791D20`) |

`PMeshInstanceSegmentContext` (`0x48` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x2C` | `u8[4]` | pad2C | the four bytes between the dword the placement constructor `0x005CF520` sets to -1 at `+0x28` (`0x005CF53B`) and the qword it clears at `+0x30` (`0x005CF542`); no registered member covers it (`0x005D9890` registers the `0x48`-byte class at `0x005D98DA`) |

### Registry globals

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x02EB8260` | `void*` | typeHead | head of the PInputTypeSemantic list (`0x008760A0`, `0x00876130`, `0x00876280`, `0x008761A0`) |
| `0x02EB8270` | `void*` | typeDescriptor | the PInputTypeSemantic named-semantic descriptor, vtable `0x01CD7F90` (`0x00875F86`) |
| `0x02EB82D8` | `void*` | axisHead | head of the PInputAxisSemantic list (`0x00876490`, `0x00876520`, `0x00876670`, `0x00876590`) |
| `0x02EB82E0` | `void*` | axisDescriptor | the PInputAxisSemantic named-semantic descriptor, vtable `0x01CD80E0` (`0x00876376`) |
| `0x02EB8348` | `void*` | buttonHead | head of the PInputJoypadButtonSemantic list (`0x008768A0`, `0x00876930`, `0x00876A80`, `0x008769A0`) |
| `0x02EB8350` | `void*` | buttonDescriptor | the PInputJoypadButtonSemantic named-semantic descriptor, vtable `0x01CD8480` (`0x00876756`) |

## Related

- [Control names](control-names.md) - the key and channel registries, built the same way, and the control codes.
- [Keymap file](keymap-file.md) - the file that stores the same pad-button and key codes.
- [Controls](controls.md) - how the game itself reads keys, buttons and sticks.
- [Static initialisation and teardown](../Compiler-And-C-Runtime/static-initialisation-and-teardown.md) - the
  registry insert shape, the exit teardowns and the mouse-button registry.
- [Phyre modules](../PhyreEngine/phyre-modules.md) - the `PInputs` module and its register
  `0x00875E10`.
- [PhyreEngine application framework](../PhyreEngine/phyre-application.md) - the input mapper, its
  devices, and the recorder and replay that never run.
- [Phyre reflection](../PhyreEngine/phyre-reflection.md) - class descriptors, type references by
  name and `PCluster::create`.

### Calls to and from other topics

<details>
<summary>Show the list</summary>

Calls between the functions this page cites and code in other parts of the program, from the program's call graph:

- Application: `0x00792350` is called by `0x0015BC40`; those functions are documented on
  [game application](../Engine-Core/game-application.md).
- Audio: `0x00879750` is called by `0x00221ED0`, `0x00222390`; those functions are documented on
  [audio manager](../Sound-And-Music/audio-manager.md).
- Platform: `0x00792350` calls `0x005CD0A0`; those functions are documented on
  [game application](../Engine-Core/game-application.md).
- Presentation: `0x0063A990` is called by `0x0018D850`, `0x001946E0`, `0x001B72B0`; those functions are documented on
  [game application](../Engine-Core/game-application.md),
  [random number generators](../Random-Numbers/random-number-generators.md),
  [movies](../Graphics/movies.md).
- Resource: `0x00630490` is called by `0x00586170`, `0x00587370`, `0x00588570`, `0x00589770`, `0x0058A970`, `0x0058BB70`,
  `0x0058CD70`, `0x0058DF70`, `0x0058F170`, `0x00590370`, `0x00591570`, `0x005916F0`; `0x00630490` is also called by `0x00591870`,
  `0x005919F0`, `0x00591B70`, `0x00591CF0`, `0x00591E70`, `0x00591FF0`, `0x00592170`, `0x005922F0`, `0x00592470`, `0x005925F0`,
  `0x00592770`.
- Resource: `0x00592770` is documented on [phyre field schema](../PhyreEngine/phyre-field-schema.md).

</details>
