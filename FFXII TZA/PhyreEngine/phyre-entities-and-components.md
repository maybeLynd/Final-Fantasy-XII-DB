[Home](../../README.md) / [PhyreEngine](README.md) / Phyre entities and components

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Phyre entities and components: PEntity, its component list, the world-matrix registry and the hooks that run on loaded components | system | PhyreEngine | Engine framework | PhyreEngine's gameplay layer in the executable: the 0x38-byte PEntity with its singly linked list of PComponent objects and its world matrix, the ordered tree at 0x01F2EB40 that maps a world matrix back to its entity, the script methods PEntity publishes (addComponent, removeComponent, getComponent, setWorldMatrix, FindEntityForWorldMatrix, FindEntityForObject), and the hooks that fix up entities and components when a cluster is loaded. | 0x006AB7E0, 0x006AC300, 0x006ACA70, 0x006ACAC0, 0x006ABEC0, 0x006ABF40, 0x006AB600, 0x006ABFA0, 0x006AB410, 0x006AADD0, 0x006AFF00, 0x006AF4F0, 0x0069ECE0, 0x01F2EB40, 0x01F2EB78, 0x02E4EAF0, 0x02E4E720, 0x0067F6F0 |

## What the player sees

Nothing directly. An entity is PhyreEngine's container for an object placed in a scene: it owns a world matrix and a
list of components. The registry on this page can answer "which entity does this matrix, or this object, belong to"
for a script, and the shipped game runs no such script.

When a `.phyre` file is loaded, every entity in it that has a world matrix is entered into this registry; an entity
given a new matrix with `setWorldMatrix` is moved to that matrix in the registry. A matrix that is already registered
keeps the entity it has.

## How it works

### Entities and components

A `PEntity` (descriptor `0x02E4EAF0`, `0x38` bytes) holds the first of its components at `+0x00`, its
world matrix at `+0x08` and a node of the world-matrix registry at `+0x10`. A `PComponent`
(descriptor `0x02E4E720`, `0x18` bytes) holds the next component at `+0x00`, its entity at `+0x08` and
its own class descriptor at `+0x10`. Six classes derive from `PComponent`: `PAnimatableComponent`,
`PInstancesComponent`, `PNameComponent`, `PQuarryComponent`, `PScriptableComponent` and
`PTriggerReceiverComponent`.

The registrar `0x006AB7E0` publishes the entity's script methods, each as a method record whose
function sits `0x30` bytes in, and the member `m_firstComponent`:

| Method | Function | What it does |
|---|---|---|
| `getComponent` | `0x006ACA10` | walks the list and returns the first component whose class is the given class or derives from it |
| `getWorldMatrix` | `0x006B5C70` | returns `+0x08` |
| `setWorldMatrix` | `0x006ACAC0` | moves the entity in the registry to the new matrix |
| `addComponent` | `0x006AC300` | adds a component at the front of the list |
| `removeComponent` | `0x006ACA70` | unlinks a component |
| `FindEntityForWorldMatrix` | `0x006ABF40` | looks a matrix up in the registry |
| `FindEntityForObject` | `0x006ABEC0` | finds the matrix of any object, then its entity |

### Adding and removing components

`0x006AC300(entity, component)` returns 0 at once when the component already belongs to this entity¹. It returns `0x12` when the component's class does not derive from `PComponent`, and
also when the entity already has a component whose class is the same as, an ancestor of or a
descendant of the new one's, so an entity holds at most one component of each line of classes. A
null class pointer at the component's `+0x10` returns `0x12`², and a listed component
with a null class pointer does not conflict³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006AC317` |
| ² | `0x006AC327` |
| ³ | `0x006AC36A`, `0x006AC38A` |

</details>

Otherwise it removes the component from its old entity¹, sets its entity and links it at
the front. The removal call is made only when the component's `+0x08` holds an entity²,
and its result is ignored. The component's `+0x00` takes the entity's old first component³, and the function returns 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006ACA70` |
| ² | `0x006AC39A` |
| ³ | `0x006AC3AE` |
| ⁴ | `0x006AC3B4` |

</details>

`0x006ACA70(entity, component)` returns 5 when the component belongs to another entity; otherwise it
unlinks it from the list and clears its entity. The test compares the component's `+0x08` with the
entity¹, so a component with no entity returns 5 for any non-null entity; a null entity
with such a component passes the test and faults reading the list head at address 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006ACA73` |
| ² | `0x006ACA7F` |

</details>

The unlink points the previous component's `+0x00`, or the entity's `+0x00` for the first component,
at the component's next one¹ and clears the component's `+0x00`². A component
missing from the list only has its entity cleared³. Both of these paths return 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006ACAAD` |
| ² | `0x006ACAB0` |
| ³ | `0x006ACAA0` |

</details>

### The world-matrix registry

The entities are kept in an ordered tree headed by the six qwords at `0x01F2EB40` (root at
`0x01F2EB58`), keyed by world-matrix address. It is the same tree code as the asset-name registry of
the memory page: `0x0067F700` rebalances after an insert, `0x0067FE20` erases a node and `0x0067F6F0`
points a head's three links back at itself.

- `0x006ACAC0(entity, matrix)` erases the entity's node when it had a matrix, stores the new one and,
  unless that matrix is already registered, inserts the node with the matrix as key and the entity
  as value. A null new matrix is stored and nothing is inserted¹.
- `0x006ACAC0` sets the node's links to the head `0x01F2EB40` and writes its key and value before the
  search (`0x006ACB05` to `0x006ACB3E`), so a node skipped as a duplicate² holds them while it
  stays out of the tree.
- The erase test reads only the entity's `+0x08`³. For a node left out as a duplicate,
  `0x0067FE20` finds its left link at the head⁴, writes the head's `+0x10` qword and the
  node's own `+0x08`, and skips the rebalance because the node's bit `0x1` is set⁵; the
  registered nodes are not changed, and the node is reset to point at itself⁶.
- `0x006ABF40(matrix)` walks the tree from the root and returns the entity, or null.
- `0x006ABEC0({object, class})` uses the object itself when its class is `PWorldMatrix`⁷
  or derives from it. Otherwise it looks up the class's `getLocalToWorldMatrix` method
 ⁸ and calls it through `0x006AB600`, which calls slot `+0x10` of the handler at the method's
  `+0x28` with the object and takes the matrix from the result. It then looks the matrix up like `0x006ABF40`.
- `0x006ABEC0` returns null for a null object⁹, for a class without the method, a null
  class included¹⁰, and for a null matrix¹¹; otherwise it
  tail-jumps to `0x006ABF40`¹².
- `0x006AB600` gives the handler the object, the `PWorldMatrix` descriptor with bit `0x1` set
 ¹³, a 16-byte-aligned result buffer on its stack and, as a fifth argument, a list that
  holds the address of its own third argument; the matrix is the buffer's `+0x08`¹⁴.
- With a null handler¹⁵ `0x006AB600` makes no call and returns the qword at the buffer's
  `+0x08`, a stack qword that the body leaves unwritten.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006ACAF6` |
| ² | `0x006ACBA6` |
| ³ | `0x006ACACF` |
| ⁴ | `0x0067FE3E` |
| ⁵ | `0x0067FF15` |
| ⁶ | `0x0067FF28` |
| ⁷ | `0x02E404B0` |
| ⁸ | `0x005A7B50` |
| ⁹ | `0x006ABECC` |
| ¹⁰ | `0x005A7B65`, `0x006ABF08` |
| ¹¹ | `0x006ABF18` |
| ¹² | `0x006ABF22` |
| ¹³ | `0x006AB656` |
| ¹⁴ | `0x006AB661` |
| ¹⁵ | `0x006AB642` |

</details>

### Loaded entities and components

Descriptor slot `+0x70` runs on each instance list a cluster load fixes up (the asset-file page). For
these classes it walks the list's objects, using the class's instance size (`+0x38` of the
descriptor) as the stride. The list holds the descriptor at `+0x50`, the first object at `+0x58`
and the count at `+0x70`; a count of zero skips the walk¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006AADDF`, `0x006ABFB8`, `0x006AFF1F` |

</details>

- `PEntity`: `0x006AB410` passes the list to `0x006ABFA0`, which inserts every entity with a world matrix
  into the registry, skipping a matrix already present. An entity whose `+0x08` is null is left
  untouched¹. Every other node is set up as in `0x006ACAC0` before the search (`0x006AC006`
  to `0x006AC037`), the skipped duplicate's included², and the function returns 0
 ³.
- Components: `0x006AADD0` sets each component's class pointer `+0x10` to the list's descriptor. It is slot `+0x70`
  itself for `PInstancesComponent`, `PQuarryComponent`, `PScriptableComponent` and `PTriggerReceiverComponent`
  (through `0x006ADD70`) and is called first by the `PAnimatableComponent` hook `0x005B80E0` (through `0x005A2610`) and by
  `0x006AFF00`.
- `0x006AADD0` returns 0⁴, so the exits of `0x005B80E0` and `0x006AFF00` on a nonzero result
 ⁵ are not taken. A null first object with a nonzero count faults at its
  first store (`0x006AADF0`, address `0x10`).
- `PNameComponent`: `0x006AFF00` (through `0x006AFA70`) also links every name component at the front of
  the list headed at `0x01F2EB78`, through a `{next, previous}` node at `+0x18`. Each node's next is the
  old first node and its previous is the head, and the old first node's previous becomes the node
  (`0x006AFF47` to `0x006AFF55`), so the list's last component ends up first; it returns 0⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006ABFF7` |
| ² | `0x006AC0C7` |
| ³ | `0x006AC0BF` |
| ⁴ | `0x006AADFD` |
| ⁵ | `0x005B80F0`, `0x006AFF10` |
| ⁶ | `0x006AFF5F` |

</details>

### Instances components

`0x006AF4F0(component, &result, class)`, a method that `0x006AE350` registers for
`PInstancesComponent`, searches the component's array of 16-byte `{object, class}` pairs
(`+0x18` count, `+0x20` data) for the first pair whose class is the given class or derives from it,
and returns that pair. With no such pair, or with a null class, it returns a null object with the `PBase`
descriptor (`0x02CF8270`, from `0x006372A0`).

The count is the dword at `+0x18` with bit `0x80000000` cleared¹, and a pair whose class
is null is skipped². The found pair is copied into `result`³; otherwise the
null object and the descriptor are written there⁴. Both paths return the
address of `result`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006AF505` |
| ² | `0x006AF51C` |
| ³ | `0x006AF557` |
| ⁴ | `0x006AF537`, `0x006AF543` |
| ⁵ | `0x006AF547`, `0x006AF554` |

</details>

### The object behind a physics body

`0x0069ECE0(collision object, record)` fills `+0x20` and `+0x28` of a physics callback record with the
gameplay object behind a Bullet collision object and its class: when bit `0x2` of the object's type
word `+0x104` is set, the pointer at `+0x108` with `PPhysicsRigidBody`'s descriptor¹;
when the type is 4, the same pointer with `PPhysicsCharacterController`'s². A null
pointer leaves both null. The physics functions `0x006A1A70` and `0x006A1DD0` call it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02E48BD0` |
| ² | `0x02E47ED0` |

</details>

It clears both fields first¹, so a null collision object² and a
type word with bit `0x2` clear that is not 4 also leave both null. The two cases are separate tests,
of the byte³ and of the dword⁴ at `+0x104`; a dword of 4 has bit `0x2`
clear, so at most one case fills the record.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0069ECE6`, `0x0069ECEA` |
| ² | `0x0069ECF1` |
| ³ | `0x0069ECF3` |
| ⁴ | `0x0069ED20` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

### Reflected members

The members below are the ones the code of this page's classes uses or the reflection registers; each registered member is named by its registration (the registering function, through 0x00632960), and each class fence covers only those members.

`PNameComponent` (`0x30` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x28` | `void*` | m_name | m_name (ptr), registered by `0x006AFC20` (`0x00632960` at `0x006AFCB2`); no shipped .phyre file declares PNameComponent |

`PQuarryComponent` (`0x68` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x48` | `f32[4]` | m_min | m_min (f32[4]), registered by `0x006A9840` (`0x00632960` at `0x006A993C`); no shipped .phyre file declares PQuarryComponent |
| `+0x58` | `f32[4]` | m_size | m_size (f32[4]), registered by `0x006A9840` (`0x00632960` at `0x006A99AB`); no shipped .phyre file declares PQuarryComponent |

`PScriptableComponent` (`0x40` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x20` | `void*` | m_entryPoint | m_entryPoint (ptr), registered by `0x006CD000` (`0x00632960` at `0x006CD0FF`); no shipped .phyre file declares PScriptableComponent |
| `+0x30` | `u8[16]` | bytes30 | `+0x30` to `+0x3F`; no registered member covers it (`0x006CCF50` registers the `0x40`-byte class at `0x006CCF9A`) |

`PTriggerReceiverComponent` (`0x58` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x24` | `u8[4]` | bytes24 | the four bytes after the dword the constructor `0x006CDF00` clears at `+0x20` (`0x006CDF36`), before m_entryHandler at `+0x28`; no registered member covers it (`0x006CDFF0` registers the `0x58`-byte class at `0x006CE03A`) |

`0x006CDF00` builds the component at the address in its second argument and does not read its first.
With a null address it does nothing¹. Otherwise it calls
`0x006AAA20(address, 0x02E5C710)`, clears the qword `+0x18` and the dword `+0x20`, and calls `0x00681640`
on `+0x28` and then on `+0x40`². It answers 1 in its low byte in both cases³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006CDF1B`-`0x006CDF1E` |
| ² | `0x006CDF20`-`0x006CDF47` |
| ³ | `0x006CDF4D` |

</details>

### Entities and components

The structures below are the ones the mechanisms above use.

`PEntity` (`0x38` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | m_firstComponent | first PComponent, or null |
| `+0x08` | `void*` | worldMatrix | PWorldMatrix; the registry key |
| `+0x10` | `void*` | left | registry node |
| `+0x18` | `void*` | right |  |
| `+0x20` | `u64` | parent | parent node; bit `0x1` is the node colour |
| `+0x28` | `void*` | key | the world matrix again |
| `+0x30` | `void*` | value | this entity |

`PComponent` (`0x18` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | next | next component of the entity |
| `+0x08` | `void*` | entity | owning PEntity, or null |
| `+0x10` | `void*` | classDescriptor | set by `0x006AADD0` on load and checked by `0x006AC300` |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

| Address | What |
|---|---|
| `0x01F2EB40` | head of the world-matrix registry; root at `0x01F2EB58` |
| `0x01F2EB78` | head of the list of loaded `PNameComponent` objects |
| `0x02E4EAF0` | `PEntity` class descriptor |
| `0x02E4E720` | `PComponent` class descriptor |

</details>

## Modding notes

- An entity accepts one component of each line of classes; adding a second component of a related
  class fails with `0x12` and changes nothing.
- The registry is keyed by the world matrix's address, so two entities sharing one matrix cannot both
  be found; only the first registered is kept.
- Changing an entity's matrix pointer directly leaves the registry pointing at the old matrix; use
  `setWorldMatrix`.

## Related

- [Phyre reflection](phyre-reflection.md): class descriptors, their slots and the instance lists these hooks walk.
- [Phyre asset files](phyre-asset-files.md): the cluster load that calls slot `+0x70`.
- [Memory and allocation](../Compiler-And-C-Runtime/memory-and-allocation.md): the asset-name registry built on the same tree.
- [Phyre Lua bindings](phyre-lua-bindings.md): the script method records these registrations fill.
