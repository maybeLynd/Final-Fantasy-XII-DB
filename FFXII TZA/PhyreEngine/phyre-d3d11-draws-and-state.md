[Home](../../README.md) / [PhyreEngine](README.md) / Phyre D3D11 draws, state and buffers

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Phyre D3D11 draws, state and buffers: the draw and dispatch calls, topology and index formats, the state translation tables, material parameters and the buffer rings behind data blocks | system | PhyreEngine | Drawing and shaders | The lowest layer of PhyreEngine's Direct3D 11 renderer in the executable: the eight functions that issue every draw and compute dispatch on the immediate context, how a pass switch creates and binds the four shaders and the pass state and binds each shader's resources through the per-stage caches, the primitive-type to topology table with its one-entry cache, how an index data block chooses its index format and buffer, the tables that turn engine blend, compare and stencil values into D3D11 ones inside the context's pending state descriptions, material parameter writes, bind caches, the ring of buffers behind each data block with its deferred upload queue, and the helpers that unbind vertex buffers and unordered-access views. | 0x0060E7A0, 0x001B81B0, 0x0062C9A0, 0x00671B30, 0x00674610, 0x0062EBC0, 0x01F7F5B8, 0x006BA720, 0x00622350, 0x00622450, 0x006224E0, 0x006226D0, 0x006223D0, 0x006225D0, 0x00621F80, 0x00621FA0, 0x0061ED00, 0x0061C1C0, 0x01F2DEF8, 0x01F2DEF0, 0x00616F00, 0x0061BF40, 0x0061C010, 0x0061C150, 0x00627F10, 0x00628570, 0x0062A920, 0x00618740, 0x006187A0, 0x0061C8A0, 0x02CED880, 0x01F2DE88, 0x00608DD0, 0x0060B860, 0x0060EC80, 0x00629AA0, 0x00629C70, 0x0061D260, 0x00623180, 0x006231F0, 0x00622F40, 0x00623050, 0x00622D90, 0x0061E340, 0x0062A0A0, 0x0061DFE0, 0x0061DCA0, 0x0061DD60, 0x0061DBE0, 0x0061E0B0, 0x02CEDA20, 0x02CEE3D0, 0x02CEED80, 0x02CEF730, 0x00621C00 |

## What the player sees

Every model, menu and effect on screen, apart from what the YEBIS post-effect library draws itself, reaches the
graphics card through the eight functions on this page. A primitive type the table does not know is skipped without a
draw, and a triangle fan is drawn as a strip, which gives a different shape from a fan with more than three vertices.

A material pairs one shader build with one block of values for it. The shader build lists each value by name with its
type and its place and size in the block, and the game writes a value into the block by looking its name up in that
list.

## How it works

### The render context

The draw and dispatch calls, `0x00618740` and `0x0061E340` take PhyreEngine's render context, the static object
`0x005FD050` returns, and reach Direct3D through two of its fields: the device at `+0x108` and the immediate device
context at `+0x110`. Each draw first translates the engine's primitive type, then sets the topology, binds an
index buffer where it needs one and calls the context.

The shader creators fetch the render context themselves with `0x005FD050`¹. The vertex-buffer helpers `0x0061C8A0` and `0x006187A0` take the immediate device context itself:
`0x006C9222` loads `+0x110` for the call at `0x006C9229`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061DFFA`, `0x0061DCB8`, `0x0061DD78`, `0x0061DBF8` |

</details>

### Draw and dispatch calls

| Function | Arguments after the context | Direct3D call (context slot) |
|---|---|---|
| `0x00622350` | type, first vertex, vertex count | `Draw` (`+0x68`); nothing for a count of 0 |
| `0x00622450` | type, first vertex, vertex count, instance count | `DrawInstanced` (`+0xA8`); nothing when either count is 0 |
| `0x006224E0` | type, index count, index block, buffer index | `IASetIndexBuffer` (`+0x98`), `DrawIndexed` (`+0x60`) |
| `0x006226D0` | type, index count, index block, buffer index, instance count | `IASetIndexBuffer`, `DrawIndexedInstanced` (`+0xA0`) |
| `0x006223D0` | type, argument buffer | `DrawInstancedIndirect` (`+0x140`) |
| `0x006225D0` | type, argument buffer, index block, buffer index | `IASetIndexBuffer`, `DrawIndexedInstancedIndirect` (`+0x138`) |
| `0x00621F80` | three group counts | `Dispatch` (`+0x148`) |
| `0x00621FA0` | argument buffer | `DispatchIndirect` (`+0x150`) |

The draws return 1, or 0 when the primitive type has no topology; the two dispatches return 0. `0x00622350` and
`0x00622450` test their counts before the type, so a count of 0 returns 1 for any type¹. The mesh-segment draws `0x005FDEA0` (opcode `0x01`) and `0x005FE010` (opcode `0x02`) show the
choice between them, below. The render-thread executor `0x0060A410` and `0x00670790`, `0x00670810` and `0x0079B850` also call
them.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00622368`, `0x0062246B`-`0x00622472` |

</details>

Both take the address of a render block's payload (block `+0x08`) and first set the pass through `0x00608DD0`. Without a
dynamic object (block `+0x10`):

- `0x005FDEA0` dispatches one group per 64 elements, rounded up, when the variant entry has a pointer at `+0x18`, even
  with an index block¹. Otherwise it draws with `0x006224E0` when block `+0x68` names an index
  block and with `0x00622350` when it is null².
- `0x005FE010` draws instanced, with `0x006226D0` or `0x00622450` by the same index-block test and the instance count at
  block `+0x78`; it has no dispatch branch³.
- The primitive type is the segment's `+0x18`, the element count block `+0x74` and the index buffer block `+0x72`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005FDF98`-`0x005FDFC2` |
| ² | `0x005FDFC4`-`0x005FDFE1` |
| ³ | `0x005FE106`-`0x005FE137` |

</details>

With a dynamic object the draw is that object's own method: slot `+0x18` for `0x005FDEA0`¹, slot `+0x20` for
`0x005FE010` with the instance count². It gets a pair on the stack, the count from `0x00670E00` with bit
`0x80000000` set and block `+0x18` as the pointer. When the method leaves a non-null pointer and a count with that bit
clear, the caller destroys each `0x88`-byte record³ and frees the memory⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005FDF42` |
| ² | `0x005FE0BC` |
| ³ | `0x00662EA0` |
| ⁴ | `0x00584730`; `0x005FDF46`-`0x005FDF88`, `0x005FE0C0`-`0x005FE0FE` |

</details>

`0x00662EA0(block)` is the teardown of a data block. When bit `0x1` of the byte `+0x74` is set, it releases the block's
buffers with `0x00674230`. It then waits with `0x00673780` until no buffer record is in use, and frees the ring of records
`+0x28` when the count `+0x20` is above 1 and bit `0x80000000` of it is clear; a single record lies in the block
itself. The array `+0x10` is freed unless bit `0x80000000` of its count `+0x08` is set, and both pointers and counts
become 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00662EB4`-`0x00662F29` |

</details>

`0x00674230(block)` releases the Direct3D buffers of a bound block and answers 0. For a block whose bit `0x1` of `+0x74`
is clear it only logs that the block is not bound¹. Otherwise it first waits with `0x00673780`.
For each `0x48`-byte record with a main-memory copy at `+0x40` it takes the record out of the set of the current frame
slot, when there are sets², and frees the copy³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00674236`-`0x00674257` |
| ² | `0x006742D8`, `0x0062EC70` |
| ³ | `0x006742B0`-`0x00674348` |

</details>

For every record `0x00674230` then calls slot `+0x10`, the release, of the objects at `+0x08`, `+0x00` and `+0x18` that
are set, and zeroes the three pointers¹. At the end it clears bit `0x1` of `+0x74`². The records themselves stay.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067434D`-`0x006743E6` |
| ² | `0x00674403` |

</details>

### Primitive topology

`0x0061C1C0` turns the engine's primitive type into a `D3D11_PRIMITIVE_TOPOLOGY`. The last value set
is kept in `0x01F2DEF8`, and a draw calls the setter in `0x01F2DEF0` only when the value changes; the
setter is `0x00616F00`, a jump to the context's `IASetPrimitiveTopology` (`+0xC0`).

| Engine type | Topology |
|---|---|
| 0, 5 | 1, point list |
| 1 | 2, line list |
| 2 | 4, triangle list |
| 3 | 5, triangle strip |
| 4 | 5, triangle strip; logs `FAN_NOT_SUPPORTED` once (byte `0x02CF6C3C`) |
| any other | 0: the draw returns 0 |

### Index buffers

The indexed draws take an index data block and the number of the buffer to use. The index format is
`R32_UINT` (`0x2A`) when the block's type byte `+0x0C` is 8 and `R16_UINT` (`0x39`) otherwise; the
offset is the block's `m_offsetInIndexBuffer` (`+0x68`). The buffer is entry *n* of the block's
array of `0x48`-byte buffer records at `+0x18`, used only when bit `0x1` of `+0x6C` is set; otherwise a
null buffer is bound.

The array's count is the `u32` at `+0x18` with bit `0x80000000` cleared. A single record sits in the block at
`+0x20`, and more are reached through the pointer at `+0x20`¹. Entry *n* is taken with no
bound test. With bit `0x1` set and an empty array the record address is *n* × `0x48` from 0, below `0x10000` for
any *n* below 911, so the read faults (`0x00622572`-`0x00622586`; the same at `0x00622662`, `0x00622769`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00622554`-`0x0062256C` |

</details>

`DrawIndexed` gets start index 0 and base vertex 0¹. `DrawIndexedInstanced` gets the
instance count and 0 for the start index, base vertex and start instance².
`DrawIndexedInstancedIndirect` reads its arguments from offset 0 of the argument buffer's `+0x08`, after the
`0x0061ED00` copy³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062259A`-`0x006225AC` |
| ² | `0x00622790`-`0x006227AC` |
| ³ | `0x0062268A`-`0x006226B0` |

</details>

### Indirect arguments

An argument buffer record keeps a source resource at `+0x10` and the resource the GPU reads at
`+0x08`. When its byte `+0x20` is set, the draw first calls `0x0061ED00`, which copies `+0x10` into
`+0x08` with the context's `CopyResource` (`+0x178`), and clears the byte.

The caller clears the byte once `0x0061ED00` returns¹. `0x0061ED00` holds the
render lock `0x02CC03D8` around the copy: it takes it with `0x00615BC0` and releases it with `0x005CD7D0`². Before the release it reads the lock's count at `+0x24`³ and, when that is
1, calls `0x005FD050` and drops the result⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00621FC2`, `0x00622428`, `0x0062269F` |
| ² | `0x0061ED17`, `0x0061ED5A` |
| ³ | `0x00225690` |
| ⁴ | `0x0061ED48`-`0x0061ED4D` |

</details>

`0x006223D0` translates the type before the copy, so a type with no topology returns 0 with the byte still set¹. `DrawInstancedIndirect` and `DispatchIndirect` read the arguments from offset 0 of `+0x08`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006223E9` |
| ² | `0x0062242F`, `0x00621FC9` |

</details>

### Blend and depth-stencil state

The context keeps the pending state descriptions in its own body, with dirty bits in the word
`+0x9C0`: a `D3D11_DEPTH_STENCIL_DESC` at `+0x9EC` (bit `0x4`) and a `D3D11_BLEND_DESC` at `+0xA20`
(bit `0x2`). The render-block handlers fill them through three translation tables:

- `0x00627F10` (opcode `0x1B`) turns blending on or off, translates the source and destination factors
  with `0x0061BF40`, and sets the alpha factors to `SRC_ALPHA` and `INV_SRC_ALPHA`.
- `0x00627F10` takes the block's byte `+0x08` as the enable and its `+0x0C` and `+0x10` as the two factors
 ¹, translating them whether blending is on or off. It also clears
  `IndependentBlendEnable` (`+0xA24`, `0x00627F1A`), keeps the blend operations and write mask, sets dirty bit
  `0x2`² and returns 0.
- `0x00628570` (opcode `0x21`) enables depth and stores the compare function from `0x0061C010`, or
  `ALWAYS` (8) when its flag is clear.
- `0x00628570` takes the block's byte `+0x08` as the flag and `+0x0C` as the function³. Both
  paths write `DepthEnable` (`+0x9EC`) as 1⁴, keep `DepthWriteMask` (`+0x9F0`), set dirty bit `0x4`
 ⁵ and return 0.
- `0x0062A920` fills the stencil half: enable, read and write masks, and for both faces three
  `0x0061C150` operations and a `0x0061C010` function.
- `0x0062A920` is the handler of opcode `0x2A`⁶. From the block it takes the byte `+0x08` as
  `StencilEnable`, the bytes `+0x14` and `+0x24` as the read and write masks, `+0x0C` and `+0x18`-`+0x20` as the
  front function and fail, depth-fail and pass operations, and `+0x28` and `+0x34`-`+0x3C` as the back ones.
- The handler also passes the block's `+0x10`, `+0x2C`, `+0x30` and `+0x40` as the fourth, eleventh, twelfth and
  sixteenth arguments⁷; `0x0062A920` ignores those four. It sets
  dirty bit `0x4`⁸ and returns 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006075B2`-`0x006075C2` |
| ² | `0x00627F67` |
| ³ | `0x00607687`-`0x00607693` |
| ⁴ | `0x00628576` |
| ⁵ | `0x0062858F`, `0x006285A4` |
| ⁶ | `0x0060777E` |
| ⁷ | `0x00607785`, `0x006077B2`, `0x006077AA`, `0x0060777E` |
| ⁸ | `0x0062A9C2` |

</details>

### Material parameters

A material keeps its parameter values in one buffer whose first `u32` is its size. `0x0018D240(effect
variant, name)` finds a parameter record (`0x18` bytes) by name; the record's byte `+0x02` is its type,
`+0x10` its offset in the buffer and the low 13 bits of `+0x12` its size. These setters copy a value
in:

- `0x0060E7A0(buffer, record, value)` takes any type;
- `0x0060E5A0` only type `0x44` and `0x001B81B0` only types `0x12`, `0x16`, `0x42` and `0xD9`–`0xDC`,
  returning 5 for any other;
- `0x0065CC90` only type `0x43`, `0x0065CB90` only `0x4D` and `0x0065CC10` only `0x4E`, returning 5 for any other
 ¹.
- `0x0060E7A0` and `0x001B81B0` copy the record's size in bytes from the value to the buffer at the offset with
  `memcpy`² and return 0. A value that ends exactly at the buffer's size
  passes the bound³.
- `0x001B81B0` tests the type before the value, so a null value of another type returns 5⁴.
  When the value's `+0x08` and `+0x10` are both non-zero it first calls `0x005C5230`, which returns 0, so the
  copy follows⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0065CCAE`, `0x0065CBA0`, `0x0065CC20` |
| ² | `0x00861EBA`; `0x0060E7F6`, `0x001B8265` |
| ³ | `0x0060E7D7`, `0x001B8239` |
| ⁴ | `0x001B81D1`-`0x001B81EB` |
| ⁵ | `0x001B8205`-`0x001B821E` |

</details>

Each returns 1 for a null value and 3 when the offset is below 4 or the value would run past the
buffer's size. `0x005FD5F0` returns true for a record of type `0x12`–`0x16`, `0x42`–`0x44`,
`0x48`–`0x4E`, `0x90`, `0x91`, `0xD9`–`0xDC` or `0xDE`–`0xE2`. `0x00194540` sets a sampler without a type check:
it builds a `0x18`-byte record of type `0x47` holding the sampler on the stack¹ and
copies it under the same bound, returning 3 past it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0019455F`, `0x0019456F` |
| ² | `0x0019457C`, `0x00194586`, `0x0019459D` |

</details>

`0x00600120(effectVariant, pool)` creates a material for an effect variant: a `PParameterBuffer`
(class `0x02CB7480`) of the variant's buffer size (`u16 +0x60`), zeroed, with the size in its first
`u32`, the variant at `+0x08` and its definition array (`+0x10` count, `+0x18` data) pointed at the
variant's (`+0x40`, `+0x48`) without owning it¹; then a `PMaterial` (class `0x02CB6B80`)
holding the variant and that buffer.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0060EFE0` |

</details>

`0x0060EFE0(array, data, count)` answers 5 and stores nothing for a count that already has bit `0x80000000`¹. Otherwise an old data pointer `+0x08` that differs from `data`, in an array whose count has
that bit clear, goes to `0x005F03A0(old, count)`². It then stores `data` at `+0x08` and the count
with the bit set at `+0x00`, and answers 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0060EFF8`-`0x0060EFFD` |
| ² | `0x0060F012`-`0x0060F02C` |
| ³ | `0x0060F031`-`0x0060F040` |

</details>

`0x0060DEA0(material, effectVariant, parameterBuffer)` stores
`m_effectVariant` (`+0x00`) and `m_parameterBuffer` (`+0x08`). The map-art function `0x001EE1D0`, which
gives a model instance materials of its own, calls it after copying each parameter's value into the
new buffer.

A stage program's constant buffer is created on first use by `0x0061F650`: when the record has no
buffer and a non-zero size at `+0x28` it calls the device's `CreateBuffer` (`+0x18`) with that size,
default usage and bind flag 4 (constant buffer), passes the name `PShaderProgramConstantBuffer` to
`0x0061C550`, and sizes a main-memory copy at `+0x08`¹. A failed creation returns 5.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067B100` |

</details>

### Bind caches

`0x006238E0` updates three caches of bound pointers in its object, 8, 128 and 16 slots wide (at `+0x490`, `+0x000` and
`+0x408`), each followed by the function that binds them. `0x0062C9A0`, `0x0062CA70` and `0x0062CB40` update one cache each:
they skip the leading and trailing entries that already match, copy the one run from the first to the last entry that
differs, equal entries between them included, and call the bind function for it, so an unchanged binding costs no
Direct3D call.

The order is constant buffers, views, samplers. Each pending array has a lowest and a highest changed slot
(`+0x9A8`/`+0x9AC`, `+0x8D8`/`+0x8DC`, `+0x960`/`+0x964`); the update runs over that span only when the highest is at
least the lowest, and then sets the pair to 8/0, 128/0 or 16/0, which marks it empty¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006238FE`-`0x006239A1` |

</details>

`0x0062C9A0(bound constant buffers, context, first pending entry, first slot, count)` is the constant-buffer one,
called from `0x00623920`. It copies the changed run from the pending array into the bound one with `memcpy`¹. It then calls the function stored `0x40` past the bound array (the cache's `+0x4D0`) with the context,
the run's first slot, its length and the run's place in the bound array². When every entry
matches the length is 0 and it makes no call³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062CA31` |
| ² | `0x0062CA36`-`0x0062CA49` |
| ³ | `0x0062CA22` |

</details>

### Data blocks and their buffer rings

A vertex data block (`PDataBlockD3D11`, `0x88` bytes) and an index data block hold a ring of
Direct3D buffers, a `PSharray` of `0x48`-byte records (vertex blocks `+0x20`, index blocks `+0x18`)
with the ring position before it. A record holds the buffer at `+0x00`, a staging buffer at `+0x18`,
an in-use count at `+0x20`, a `TAsyncUpdate` record at `+0x28` (owner `+0x30`, ring index `+0x38`) and
a main-memory copy at `+0x40`. Bit `0x1` of `+0x74` (vertex, `0x00671B10`) or `+0x6C` (index, `0x00671B20`)
marks a bound block.

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Writing takes the next record of the ring and sleeps 1 ms at a time while its in-use count is above 0; `0x00673780` and `0x006737F0` wait the same way for every record. | `0x0067BE10`, `0x0067BEC0` |
| 2 | Mapping a vertex record reads the buffer's description. Without CPU write access it creates a staging buffer once and maps it for writing; with it, it hands out the main-memory copy, allocated at the buffer's size on first use. An index record always uses the copy. Either way the caller gets the block's offset into the buffer and its data size. | `0x00671B30`<br>`0x00671D80` |
| 3 | Committing a staged vertex record unmaps the staging buffer and copies it into the buffer with `CopyResource`. A record written through the copy is queued instead: its `TAsyncUpdate` record goes into the set for the current frame slot (`0x0062EB90`; `0x006747D0` for index blocks). | `0x00674610` |

`0x00671B30(block, n, out)` reads record *n* of the ring. The ring's count is the `u32` at `+0x20` with bit
`0x80000000` cleared; a single record sits in the block at `+0x28`, and more are reached through the pointer at
`+0x28`¹. *n* has no bound test. With an empty ring the record address is *n* × `0x48` from
0, below `0x10000` for any *n* below 911, so the read faults².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00671B5C`-`0x00671B76` |
| ² | `0x00671B86` |

</details>

The CPU-write test is bit `0x10000` of the description's `CPUAccessFlags`¹. The staging buffer comes from
the device's `CreateBuffer` (`+0x18`) with that description changed to usage 3 (staging), no bind flags, CPU access
`0x30000` (read and write) and no misc flags, stored at the record's `+0x18`². A failed
creation returns 9³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00671B95` |
| ² | `0x00671BD2`-`0x00671C15` |
| ³ | `0x00671C1A` |

</details>

`Map` (`+0x70`) runs on the immediate context with type 2 (`WRITE`) under the render lock, taken with `0x00615BC0`
and released with `0x00616700`¹. A failed map or a null data pointer returns 9 after the
release². The main-memory copy is allocated by `0x0017D260(ByteWidth, 1)` and stored at `+0x40`
with no null test³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00671C25`-`0x00671C9C` |
| ² | `0x00671C7C`-`0x00671CA1` |
| ³ | `0x00671D1E`-`0x00671D23` |

</details>

On success `0x00671B30` writes the data pointer plus the block's `+0x70` to `out` and the block's `u32` `+0x78` to
`out + 8`, and returns 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00671D49`-`0x00671D59` |

</details>

`0x00674610(block, n)` reads record *n* the same way and returns 0 on every path¹. A record with no
buffer at `+0x00` returns at once². The staged path needs no CPU write access and a staging buffer at
`+0x18`. It runs `Unmap` (`+0x78`) and `CopyResource` (`+0x178`; destination the buffer, source the staging
buffer) on the immediate context under the render lock³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006747B1` |
| ² | `0x0067466B` |
| ³ | `0x006746D1`-`0x0067476D` |

</details>

A record without CPU write access and with no staging buffer is queued like one written through the copy¹. Queueing stores the block at the record's `+0x30` and *n* at `+0x38`, and gives `0x0062EB90` the
queue, the record's `+0x28` and the slot `0x01F7F590`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006746CB` |
| ² | `0x00674790`-`0x006747AC` |

</details>

The queue is a `0xE0`-byte heap object whose address `0x01F7F5B8` holds, four `0x38`-byte sets (`0x0062EA20`,
each set built by `0x0062EB20`). The game's `0x00185A50` posts an opcode `0x2F` render block¹ whose
function `0x00186610` jumps to `0x0062EBC0` on the queue, and then advances the slot `0x01F7F590` modulo 4.
`0x0062EBC0` calls slot 0 of every record in one slot's set and empties the set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005FEA50` |

</details>

`0x0062EB20(set)` calls `0x001EDF00` twice, on a stack object with the text `EASTL set` and on the allocator at the set's
`+0x30` with the first call's answer¹. It leaves the head `+0x08` and `+0x10` pointing at the
head, and `+0x18`, the byte `+0x20` and the count `+0x28` at 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062EB2D`-`0x0062EB5D` |
| ² | `0x0062EB62`-`0x0062EB7A` |

</details>

`0x005A08E0` allocates the queue's `0xE0` bytes¹, builds them with `0x0062EA20` unless the allocation returned
null², and stores their address, or that null, in `0x01F7F5B8`³. The teardown `0x005A0840` calls
`0x0062EAF0` on a non-null queue and frees it⁴, and zeroes the pointer in either case⁵. `0x00674610` and `0x00186610` load the pointer with no null test⁶; while it is 0 the
set address is below `0x10000` and the first read of it faults⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005A0901` |
| ² | `0x005A090E` |
| ³ | `0x005A0919` |
| ⁴ | `0x005A089E`-`0x005A08B0` |
| ⁵ | `0x005A08BA` |
| ⁶ | `0x006747A5`, `0x00186613` |
| ⁷ | `0x00199DC9`, `0x0062EBD8` |

</details>

`0x0062EBC0(queue, slot)` takes the set at queue + slot × `0x38` with no bound on the slot¹; `0x00186610`
passes the dword at `+0x10` of its argument. It walks the set in order from `+0x10` up to the head at `+0x08`
(`0x0016D6D0` gives the next node), calling slot 0 of each node's record (`+0x20`) with the record alone².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062EBD1` |
| ² | `0x0062EBE5`-`0x0062EBEC` |

</details>

Only after the walk does `0x0062EBC0` free every `0x28`-byte node, from the root at `+0x18`, through slot `+0x18` of
the allocator at `+0x30`, with `0x00220390` for the subtree at each node's `+0x00`¹. It then
points `+0x10` and the head at the head, zeroes `+0x18`, the byte `+0x20` and the count `+0x28`, and returns 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062EBFE`-`0x0062EC30` |
| ² | `0x0062EC45`-`0x0062EC59` |

</details>

`0x00220390(set, node)` returns at once for a null node. For each node it calls itself on the node's `+0x00`, reads the
node's `+0x08`, frees the `0x28` bytes through slot `+0x18` of the allocator at `+0x30` and goes on with the node read¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00220393`-`0x002203D9` |

</details>

`0x006BA720` gives the bytes per element of a data type code (`0x0C`, the text index type, is 2):

| Bytes | Codes |
|---|---|
| 1 | `0x10`, `0x18`, `0x24`, `0x2C` |
| 2 | `0x04`, `0x0C`, `0x11`, `0x14`, `0x19`, `0x20`, `0x25`, `0x28`, `0x2D` |
| 3 | `0x12`, `0x1A`, `0x26`, `0x2E` |
| 4 | `0x00`, `0x05`, `0x08`, `0x0D`, `0x13`, `0x15`, `0x1B`, `0x1C`, `0x21`, `0x27`, `0x29`, `0x2F`, `0x32` |
| 6 | `0x06`, `0x0E`, `0x16`, `0x22`, `0x2A` |
| 8 | `0x01`, `0x07`, `0x09`, `0x0F`, `0x17`, `0x1D`, `0x23`, `0x2B` |
| 12 | `0x02`, `0x0A`, `0x1E` |
| 16 | `0x03`, `0x0B`, `0x1F` |
| 48, 64 | `0x30`, `0x31` |
| 0 | any other |

### Unbinding

- `0x0061C8A0(context, n, buffers, strides, offsets)` binds `n` vertex buffers from slot 0 and binds null buffers to the
  slots from `n` up to the count in `0x02CED880`.
- That is the count of the last vertex-buffer binding, by this function, `0x00629E50`¹ or `0x006227D0` (3,
  `0x00622B44`), or 0 after `0x006187A0`, the state reset `0x0061C2B0`² or a `0x00629E50` without a layout
 ³. Its `context` is the immediate device context, whose `IASetVertexBuffers` (`+0x90`) it calls
 ⁴.
- The second `0x0061C8A0` call runs only when `n` is below the kept count, compared unsigned⁵. It
  passes the zeroed `0x02CED890` as the buffers and `0x02CED990` as both strides and offsets⁶; then
  `n` becomes the kept count⁷.
- `0x006187A0` unbinds all of those slots and sets the count to 0. It takes the same immediate device context,
  binds from slot 0 with the same two arrays⁸, and makes no call when the count is already 0
 ⁹.
- `0x00618740` unbinds the compute stage's unordered-access views once (byte `0x01F2DE88`):
  `CSSetUnorderedAccessViews` (`+0x220`) from slot 0 with null views, 8 slots, or 1 when the feature
  level at context `+0x168` is below `0xB000`. The scene begin `0x006CA7B0` and `0x006CA8D0` call it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00629FE9` |
| ² | `0x0061C532` |
| ³ | `0x0062A03E` |
| ⁴ | `0x0061C8C9` |
| ⁵ | `0x0061C8DA` |
| ⁶ | `0x0061C8FF` |
| ⁷ | `0x0061C905` |
| ⁸ | `0x006187CD` |
| ⁹ | `0x006187AE` |

</details>

### Shader objects

A shader pass (`PShaderPassD3D11`) holds four stage programs at `+0x00`–`+0x18`, vertex, pixel, geometry and
compute (`PShaderVertexProgramD3D11`, `PShaderFragmentProgramD3D11`, `PShaderGeometryProgramD3D11`,
`PShaderComputeProgramD3D11`). Each stage program keeps its
bytecode as an array at `+0x18`/`+0x20`, a profile word at `+0x70` and its Direct3D shader, which
is created on first use:

| Function | Shader | Device call | Stored at | Refused profiles |
|---|---|---|---|---|
| `0x0061DFE0` | vertex | `CreateVertexShader` (`+0x60`) | `+0x90` | `vs50` below level `0xB000`, `vs41` below `0xA100` |
| `0x0061DCA0` | pixel | `CreatePixelShader` (`+0x78`) | `+0x78` | `ps50`, `ps41` likewise |
| `0x0061DD60` | geometry | `CreateGeometryShader` (`+0x68`) | `+0x78` | `gs50`, `gs41` likewise |
| `0x0061DBE0` | compute | `CreateComputeShader` (`+0x90`) | `+0x78` | `cs50`, `cs41` likewise |

A refused profile only logs `Unable to compile … shader - profile not supported.`; a failed creation
returns 9. Each then creates its constant buffer¹, and the vertex shader its input layout
with `0x0061E0B0`: one `D3D11_INPUT_ELEMENT_DESC` per named input of the `0x20`-byte input array at
`+0x78`, taking the semantic index, format and input slot from the input's `+0x10`, `+0x14` and
`+0x18`, offset 0, and per-instance data with step rate 1 when byte `+0x10` of the input's stream
(`+0x08`) is set. `CreateInputLayout` (`+0x58`) stores the layout at `+0x88`; 9 on failure.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061F650` |

</details>

`0x0061E0B0(inputs, program)` returns 0 at once when `+0x10` of the input array (the program's `+0x88`) already
holds a layout¹. An input is named when its pointer at `+0x00` with bit `0x1` cleared is non-zero;
that pointer is the semantic name². Per-instance data sets both the input slot class and
the step rate to 1³. With no named input it makes no device call, leaves the layout at 0
and returns 0⁴, so the next creation call runs it again.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061E0D8` |
| ² | `0x0061E110`-`0x0061E11C` |
| ³ | `0x0061E133`-`0x0061E168` |
| ⁴ | `0x0061E186`, `0x0061E1D2` |

</details>

`CreateInputLayout` gets the program's bytecode (`+0x20`, size `+0x18` with bit `0x80000000` cleared), and a
success that leaves the layout null also returns 9¹. The descriptions fill a stack array
with room for 32 (`rsp+0x40` up to the cookie at `rsp+0x440`); the loop writes one per named input with no limit.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061E1C1`-`0x0061E1CB` |

</details>

The profile word is tested for the two refusals alone; any other value goes to the device call with the code
unchanged¹. A refused profile leaves the stage's shader at 0, so the test and the log line
run again each time the pass is bound², and `0x00629AA0` sets no shader for that stage.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061E018`-`0x0061E092` |
| ² | `0x0061DFF4`-`0x0061E04F` |

</details>

Before the profile test each creator reads the device from `0x005FD050`; a null device returns 0 at once, with no
shader, constant buffer or input layout¹. The device call gets the
bytecode at `+0x20`, its size from the `u32` at `+0x18` with bit `0x80000000` cleared², a null class
linkage and the shader's slot as the output.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061E009`, `0x0061DCC7`, `0x0061DD87`, `0x0061DC07` |
| ² | `0x0061E081` |

</details>

A shader already created, a refused profile and a created one all go on to `0x0061F650`. The pixel, geometry and
compute creators return its result (tail jumps `0x0061DD1F`, `0x0061DDDF`, `0x0061DC5F`); the vertex creator returns it
when non-zero and otherwise the result of `0x0061E0B0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061E057`-`0x0061E067` |

</details>

When a creation returns 9, `0x00629AA0`, which creates and sets the stages in the order vertex, geometry, pixel,
compute, stops there¹: that stage and the ones after it keep the
shaders the previous pass set. Its two callers do not test the result and go on to the pass state and the
parameters².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00629AF0`, `0x00629B50`, `0x00629BAD`, `0x00629C0A` |
| ² | `0x00608EC9`-`0x00608EE5`, `0x0060905B`-`0x00609066` |

</details>

`0x00629AA0(shader pass, holder)`, where the holder is the tracker + `0x08` and its `+0x00` the render context, first
stores the shader pass's vertex, pixel, geometry and compute programs at holder `+0x30`, `+0x38`, `+0x40` and `+0x48`
and the shader pass at `+0x28`¹. It stops the same way on any non-zero result of a creator,
such as 5 from a failed constant buffer², and returns that result; otherwise it returns 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00629ACD`-`0x00629ADD` |
| ² | `0x0061F650` |
| ³ | `0x00629C54` |

</details>

Each stage is set through its one-entry cache with no class instances: `VSSetShader` (`0x00616EC8`, context slot
`+0x58`), `GSSetShader` (`0x00616EF4`, `+0xB8`), `PSSetShader` (`0x00616EB8`, `+0x48`) and `CSSetShader` (`0x00616E84`,
`+0x228`). A stage with no program, or whose program's slot is 0 after a refused profile, gets a null shader when
its cache holds one (`0x00629AE1`-`0x00629B3B` for the vertex stage).

The kept shaders last until both callers run `0x00623180`¹, which sets the slot of each
program the holder names. A stage after the failure keeps the previous pass's shader only when the new shader pass
has no program for it. A program after the failure is set with its slot, 0 unless an earlier bind created its
shader².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00608EF3`, `0x00609085` |
| ² | `0x0061DFF4` |

</details>

The failed stage is set with its slot too. After a failed constant buffer or input layout the slot holds the
shader already created, or 0 after a refused profile; after a failed device call it holds whatever that call left
there.

### Switching passes

`0x00608DD0(tracker, pass)` makes a pass current. The pass names its shader pass (`PShaderPassD3D11`) at `+0x28` and
four parameter blocks at `+0x38`–`+0x50`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | With no current pass it takes the new one whole. With the same shader pass it marks only the parameter blocks that differ, bits `0x1`, `0x2`, `0x4` and `0x8` for blocks 0–3; with another shader pass all four. |   |
| 2 | `0x0060B860` unbinds the old pass's marked blocks through `0x00627160`, which hands each stage's resource records for that block to `0x006272C0`. It zeroes their pending view and constant-buffer slots, puts the render context's sampler `+0x1840` in their sampler slots and, for a UAV parameter, stores its view again in the old program's array at `+0x30`. |   |
| 3 | When the shader pass changes it also clears the old one and binds the new one: `0x00629AA0` creates the four stage programs' Direct3D shaders as needed and sets each through a one-entry cache; `0x00629C70` builds the shader pass's state at `+0x30` and applies it with `0x0061D260`.<br>• `0x00627140` stores 0 in five qwords of its second argument, `+0x28`, `+0x30`, `+0x38`, `+0x40` and `+0x48`, and answers 0. | `0x00627140`<br>`0x01F2DE98`, `0x01F2DEA8`, `0x01F2DEB8`, `0x01F2DEC8`<br>`0x0061DE20`<br>`0x00627140`-`0x00627156` |
| 4 | `0x0060EC80` binds the marked blocks of the new pass: `0x00629970` writes the value parameters and `0x00629CD0` the resource parameters, stage by stage; block 3 also runs `0x00629CB0`, which calls `0x00629E50` when a vertex shader is bound. | `0x00628B40`<br>`0x0062A0A0` |
| 5 | `0x00623180` applies the shaders, and the pass becomes current. |   |

`0x00629E50(vertex program, renderer, pass record)` binds the vertex inputs. The layout is the program's `+0x88`;
without one it clears the vertex buffers and the layout¹. Otherwise it takes each input from
the variant entry at pass record `+0x28` (count `+0x20`, `u16` offsets `+0x28`) as a capture in the block at `+0x50`:
data block, stream and buffer index².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062A008`-`0x0062A066` |
| ² | `0x00629EAB`-`0x00629EEA` |

</details>

Each input gives a buffer, null for an index past the block's buffers, a stride, the data block's first dword, and an
offset, the stream's first dword plus the block's `+0x70`¹. `IASetVertexBuffers` (`+0x90`)
binds them from slot 0, a second call clears the slots of the last draw that are left over, and the layout is set when
it changed². The arrays on the stack hold 32 inputs, and nothing limits the count to that.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00629EEE`-`0x00629F65` |
| ² | `0x00629FA7`-`0x0062A066` |

</details>

When a data block's `+0x74` bit `0x1` is clear, it returns 0 before it binds anything¹; without the pass record's block or variant entry it returns 1 and leaves the old inputs in place². `0x00629CB0` ignores both answers and returns 0³, so the draw goes on with the
inputs of the draw before.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00629EDA`-`0x00629EE1`, `0x0062A004` |
| ² | `0x00629E99`-`0x00629EA5` |
| ³ | `0x00629CC2` |

</details>

`0x00629C70(shader pass, holder)` gives `0x0061DE20` the state at `+0x30` and the mask −1¹. It
returns the non-zero result of `0x0061DE20`, or else the result of `0x0061D260`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00629C7A`-`0x00629C87` |
| ² | `0x00629C8C`-`0x00629C96` |

</details>

To drop the current pass, `0x005DE1D0` calls `0x0060B750`, which unbinds all four of its blocks and
clears the shader pass¹, and then clears the tracker's pass.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00627140` |

</details>

`0x005C5230`, called before each block in step 2, once more after block 3¹ and when the shader pass
changes, returns 0 and does nothing.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0060B958` |

</details>

At the bytes `0x00608DD0` also does the following:

- With no current pass¹ it skips step 2 and the clearing in step 3 and goes straight to `0x00629AA0`.
  With one, it calls `0x0060B860(old shader pass, tracker + 0x08, old pass, mask)`².
- Whenever it binds a new shader pass it copies the pass's `+0x20` and `+0x30` to the tracker's `+0x18` and
  `+0x28` and the shader pass to `+0x20`³.
- The same pass again marks no block, so steps 2 and 4 do nothing and only `0x00623180` does work.
- `0x0060B860` and `0x0060EC80` stop at the first callee that returns non-zero. `0x00627160`, `0x00629970`, `0x00629CD0`,
  `0x00629CB0` and `0x005C5230` all return 0⁴, so every
  marked block is handled and both return 0.
- `0x0060EC80` handles each marked block in the order block 0 to 3, value parameters before resource parameters
 ⁵, and `0x00608DD0` drops the results of all its callees.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00608E0E` |
| ² | `0x00608E8F` |
| ³ | `0x00608E10`-`0x00608E24`, `0x00608EAF`-`0x00608EBF` |
| ⁴ | `0x006272A5`, `0x00629A85`, `0x00629E38`, `0x00629CC2`, `0x005C5230` |
| ⁵ | `0x0060ECA9`-`0x0060ED66` |

</details>

`0x0061D260`
sets the rasterizer state at `+0x168` (`RSSetState`, `+0x158`; the one at `+0x170` instead when the
context's word `+0x9C4` is 2), the blend state at `+0x180` with a zero blend factor and mask
`0xFFFFFFFF` (`+0x118`) and the depth-stencil state at `+0x178` with the stencil reference byte at
`+0x188` (`+0x120`). `0x0061D180` applies only the states selected by bits `0x1`, `0x2` and `0x4` of its mask, and
`0x0061D320` all three without the alternative rasterizer state. `0x00629680(state, value)` stores a
dword at `+0x20` of a pass state and sets dirty bit `0x1`.

`0x00629C70` calls `0x0061D260(state, holder)` only when `0x0061DE20` returns 0¹. `0x0061D260` reads the render
context from the pointer its second argument holds² and sets each state only when its pointer is
non-zero³. A null `+0x168` skips `RSSetState` even when `+0x170` is set, and a
null `+0x170` falls back to `+0x168`⁴. It returns 0⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00629C8E` |
| ² | `0x0061D283` |
| ³ | `0x0061D289`, `0x0061D2BD`, `0x0061D2EA` |
| ⁴ | `0x0061D29B` |
| ⁵ | `0x0061D304` |

</details>

### The stage caches

Each shader stage has a `0x9B0`-byte cache of what is bound and what is pending (layout below):
vertex `0x02CEDA20`, pixel `0x02CEE3D0`, geometry `0x02CEED80`, compute `0x02CEF730`, hull
`0x02CF00E0` and domain `0x02CF0A90`. A shader pass keeps, per stage and per parameter block, a run of 16-byte
parameter records: start and count as `u16` at `+0x1C0`/`+0x1C8` (value parameters) and
`+0x240`/`+0x248` (resource parameters), `0x20` apart per stage, with the record arrays at `+0x1D8`
and `+0x258`.

`0x001630E0` and `0x001630B0` build the vertex and pixel caches at start-up through
`0x006155B0(cache, views, samplers, constant buffers)`, which stores the three setters and clears
the arrays: `VSSetShaderResources`, `VSSetSamplers` and `VSSetConstantBuffers` through the thunks
`0x00616F0C`, `0x00616F18` and `0x00616EA8` (context slots `0xC8`, `0xD0`, `0x38`), and the `PS` ones
through `0x00616EB0`, `0x00616EC0` and `0x00616ED0` (`0x40`, `0x50`, `0x80`).

In the cache the views setter is at `+0x400` over a `0x400`-byte array at `+0x00`, the samplers setter at `+0x488`
over `0x80` bytes at `+0x408`, and the constant-buffer setter at `+0x4D0`¹. The eight qwords
`+0x490` to `+0x4C8` and the `0x400` bytes at `+0x4D8` are zeroed, the qword `+0x8D8` is `0x80`, the `0x80` bytes at
`+0x8E0` are zeroed, the qword `+0x960` is `0x10`, the eight qwords `+0x968` to `+0x9A0` are zeroed and the qword
`+0x9A8` is 8².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006155C2`-`0x006155F9` |
| ² | `0x00615600`-`0x006156B5` |

</details>

It then fills the sixteen qwords at `+0x8E0` with the qword `+0x1840` of the object `0x005FD050` returns, lowering the
dword `+0x960` to the least index written, 0, and raising the dword `+0x964` to the greatest, 15¹. It returns the cache.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006156C0`-`0x006156FE` |

</details>

The other four caches are built the same way: geometry by `0x00163050` (`0x00616F24`, `0x00616E0C`, `0x00616EE8`;
slots `0xF8`, `0x100`, `0xB0`), compute by `0x00162FF0` (`0x00616E78`, `0x00616E90`, `0x00616E9C`; `0x218`, `0x230`,
`0x238`), hull by `0x00163080` (`0x00616E18`, `0x00616E30`, `0x00616E3C`; `0x1D8`, `0x1E8`, `0x1F0`) and domain by
`0x00163020` (`0x00616E48`, `0x00616E60`, `0x00616E6C`; `0x1F8`, `0x208`, `0x210`).

A few draws bind fixed slots straight through the cache: each compares the slot with the object
it needs and calls the stage's setter for that slot alone when they differ. The slots are:

- the
vertex stage's constant buffer 0 (`0x02CEDEB0`, setter `0x02CEDEF0`);
- the pixel stage's views 0 to
  5 (`0x02CEE3D0`-`0x02CEE3F8`, setter `0x02CEE7D0`), sampler 0 (`0x02CEE7D8`, setter `0x02CEE858`) and
  constant buffer 0 (`0x02CEE860`, setter `0x02CEE8A0`);
- the geometry stage's constant buffer 0 (`0x02CEF210`, setter `0x02CEF250`; `0x006C99CA`-`0x006C99ED`,
  `0x006CA898`-`0x006CA8B8`).

The draws are `0x0061E760`, `0x006227D0`,
`0x006C8CA0`, `0x006CA7B0` and `0x006CA8D0`; for example `0x006C96EF`-`0x006C9714` binds view 1 with
`setter(ctx, 1, 1, &view)`. Views 2, 3 and 4¹ are bound the same way at
`0x006C9721`-`0x006C9735`, `0x006C97AD`-`0x006C97C0` and `0x006C90C5`-`0x006C90D6`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02CEE3E0`, `0x02CEE3E8`, `0x02CEE3F0` |

</details>

View 1's cached view is the word `0x02CEE3D8`: `0x006C8CA0` compares the record's `+0x168` with it¹ and, when
they differ, stores the new view² and calls the setter with slot 1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006C96EF` |
| ² | `0x006C9702` |
| ³ | `0x006C9714` |

</details>

`0x0062A0A0` reads each resource record's slot (`+0x04`, −1 skips it) and the parameter at its offset
(`+0x00`) in the pass's block, and fills the pending arrays by parameter type:

| Type | What it binds | Pending array |
|---|---|---|
| `0x42`, `0x43`, `0x44` | 2D, 3D or cube-map shader view (`0x00623FA0`, `0x00623FF0`, `0x00624040`) | views |
| `0x47` | a sampler state's object at `+0x20` | samplers |
| `0x48`, `0x4B` | structured-buffer view (`0x00623F50`) or vertex-block view (`0x00624690`) | views |
| `0x49`, `0x4C` | structured-buffer or vertex-block UAV (`0x00624180`, `0x00624730`); `0x4C` also an indirect-arguments buffer's `+0x18`, marking it for copy | the shader's UAVs at `+0x30` |
| `0x4A` | constant buffer: `0x006239C0` uploads it, `0x00623EB0` gives it; slots 0-7 are stored, −1 is skipped, any other is logged | constant buffers |
| `0x4D`, `0x4E` | 2D texture UAV (`0x006241D0`) or `0x00624220` | the shader's UAVs at `+0x30` |
| `0x4F`, `0xDE`–`0xE1` | vertex data block view (`0x00624690`) | views |
| `0x50`, `0xE2` | index data block view (`0x006246E0`) | views |

`0x00624690(block, i)` and `0x00624730(block, i)` answer 0 when `i` is at or above the count (the low 31 bits of `+0x20`)
or when bit `0x1` of the byte `+0x74` is clear¹. Otherwise the record is
`0x48 * i` bytes into the array at `+0x28`, which is the pointer stored there for a count above 1 and the field itself
for a count of 1. The first answers the record's qword `+0x08`, the second its qword `+0x10`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062469A`-`0x006246A2`, `0x0062473A`-`0x00624742` |
| ² | `0x006246B0`-`0x006246CE`, `0x00624750`-`0x0062476E` |

</details>

A texture without a view logs `Texture2D (%p) missing Shader Resource View%s` (or the `Texture3D`
and `Cubemap` forms) once per kind (bytes
`0x02CF6ABC`–`0x02CF6ABE`), adding ` - read before use as a render target?` for a render-target texture;
a missing data block logs `Unable to provide a data block for data block shader parameter`. Every
write lowers and raises the array's dirty range.

### Applying the shaders

`0x00623180` applies the vertex¹, geometry², pixel³ and compute⁴ shaders that are present. Each:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006231F0` |
| ² | `0x00623050` |
| ³ | `0x00622F40` |
| ⁴ | `0x00622D90` |

</details>

- uploads the shader's own constant buffer from its copy with `UpdateSubresource` (`+0x180`) and
  puts it in its stage's pending constant-buffer slot, when the shader has a slot (`+0x2C` not −1),
  widening the cache's changed range (for the compute stage `0x02CF00D8` and `0x02CF00DC`, the
  compute cache's `+0x9A8` and `+0x9AC`, `0x00622E6F`-`0x00622E8E`);
- sets the shader through its cache and flushes the stage cache with `0x006238E0`.

The other three caches keep their changed range in the same two words: vertex `0x02CEE3C8` and `0x02CEE3CC`¹, pixel `0x02CEED78` and `0x02CEED7C`², geometry `0x02CEF728` and
`0x02CEF72C`³. Each takes the lowest and highest slot it has set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00623252`-`0x00623271` |
| ² | `0x00622FD1`-`0x00622FF0` |
| ³ | `0x006230B5`-`0x006230D4` |

</details>

`0x00623180(shader pass, holder, pass)` reads only the holder. It calls each path with the stage program `0x00629AA0`
last stored there and the holder, in the order vertex (`+0x30`), geometry (`+0x40`), pixel (`+0x38`) and compute
(`+0x48`), skipping a null program¹. Each path returns 1; `0x00623180` drops the results and
returns 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062318A`-`0x006231D5` |
| ² | `0x006231DA` |

</details>

The upload is `UpdateSubresource(buffer +0x00, 0, null, copy +0x10, size, size)`, the size being the `u32` at
`+0x08` with bit `0x80000000` cleared¹. A null buffer skips the upload, and the null is still
stored in the pending slot². The slot indexes the 8-entry pending array with no bound test,
so a slot of 8 stores over the range words at `+0x9A8`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062321F`-`0x00623247` |
| ² | `0x0062321D`, `0x0062327A` |

</details>

Each path sets the program's shader (vertex `+0x90`, the others `+0x78`) through the cache `0x00629AA0` uses, calling
the setter only when it differs¹, and passes the immediate context to `0x006238E0`. The pixel
path binds its UAVs before its constant buffer².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00623282`-`0x006232A9` |
| ² | `0x00622F81` |

</details>

The compute UAV unbind of the vertex and geometry paths runs only while `0x01F2DE88` is 0 and then sets it to 1:
`CSSetUnorderedAccessViews` (`+0x220`) from slot 0, 8 slots or 1 below level `0xB000`, with the views of the array
`0x02CED840` and the initial counts at `0x00D50168`¹. The four code
references to `0x02CED840`² each pass its address as the view list.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006232BA`-`0x00623301`, `0x0062311A`-`0x00623161` |
| ² | `0x0061877D`, `0x0062291A`, `0x0062312A`, `0x006232CA` |

</details>

The compute path works in this order: `0x0061E6B0` on the six caches with the immediate context¹, `OMSetRenderTargets` (`+0x108`) with no targets and no depth view², the
constant buffer, `CSSetUnorderedAccessViews` from slot 0 with the shader's `+0x30` and the initial counts at
`0x00D50168`³, the stores to `0x01F2DE88` and `+0x6D4`⁴, then the shader and
`0x006238E0`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00622DC4`-`0x00622E12` |
| ² | `0x00622E25` |
| ³ | `0x00622ED1` |
| ⁴ | `0x00622ED7`, `0x00622EDE` |
| ⁵ | `0x00622F11` |

</details>

The vertex and geometry paths then unbind the compute UAVs once¹. The pixel path first
binds the shader's UAVs (`+0x30`) after the render targets with `0x0061E340`: up to 8 views from the
slot after the last render target (`+0x6D0`), through `OMSetRenderTargetsAndUnorderedAccessViews`
(`+0x110`) with the targets at `+0x648` and depth view `+0x688`, skipped when nothing changed. The
compute path empties the shader views of all six caches², unbinds the render targets,
sets the compute UAVs from `+0x30` (8 slots, 1 below level 11.0) and clears `0x01F2DE88` and `+0x6D4`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F2DE88` |
| ² | `0x0061E6B0` |

</details>

`0x0061E6B0(cache, context)` treats the cache as 128 qword slots followed by a function pointer at `+0x400`. It finds
the first and the last slot that are not null¹; with no such slot it does nothing. Otherwise it
sets the slots of that span to 0 through `0x00861EC0`² and calls the function with the context, the first
slot's index, the span's slot count and the address of the first slot³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061E6CA`-`0x0061E715` |
| ² | `0x0061E729` |
| ³ | `0x0061E72E`-`0x0061E741` |

</details>

The pixel path calls `0x0061E340(context, views, count, initial counts)` with the shader's `+0x30`, 8 (0 below level
`0xB000`) and the eight −1 initial counts at `0x00D55120`¹. It caps the count at 8². For each of the 8 slots from the start slot `+0x6D0` it takes the view at that slot's own index in
the array, or null at or past the count³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00622F57`-`0x00622F81` |
| ² | `0x0061E35F` |
| ³ | `0x0061E365`-`0x0061E3F8` |

</details>

The call is skipped only when the count equals the one kept at `+0x6D4`, the 8 views equal those kept at `+0x690`
to `+0x6C8` and each initial count is −1¹. Otherwise it stores the 8 views at `+0x690`
and passes the start slot as the render-target count, with a null target array when it is 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061E3FC`-`0x0061E49C` |
| ² | `0x0061E506` |

</details>

The start slot is also the first view slot, and the view count is the count minus the start slot¹.
It then keeps the count at `+0x6D4`² and returns 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061E4F1` |
| ² | `0x0061E524` |
| ³ | `0x0061E52F` |

</details>

### Full-screen quads

`0x00621C00(context, texture, x0, y0, x1, y1, sampler)` draws a texture as a quad with the object at
context `+0x7D8`, using the default sampler at `+0x1820` when no sampler is given.

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x00629580` copies the context's pending state block (`+0x9C0`, `0x190` bytes) into that object's pass state, turning depth on with `ALWAYS`. It first runs `0x0062BA30` on the pass state at the object's `+0x58`. After the copy it sets bit `0x4` of the state's first dword, stores 1 at the state's `+0x2C` and 8 at its `+0x34`, and ends in a jump to `0x0061DE20(state, -1)`. | `0x0062958A`-`0x00629594`<br>`0x00629600`-`0x0062961B` |
| 2 | It maps the object's vertex buffer (`0x00626010`, `WRITE_DISCARD`) and writes six `0x30`-byte vertices: positions as two triangles with `0x0061C690` (0–1 mapped to −1–1), white colours, and with `0x0061C740` the texture coordinates, V flipped for a render-target texture. |   |
| 3 | It unmaps the buffer and draws six vertices as a triangle list. | `0x006227D0` |

## Layouts

<details>
<summary>Show the memory layouts</summary>

Render context¹, fields used here:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005FD050` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x108` | `void*` | ID3D11Device |  |
| `+0x110` | `void*` | ID3D11DeviceContext |  |
| `+0x168` | `u32` |  | feature level |
| `+0x9C0` | `u32` |  | dirty bits: `0x2` blend, `0x4` depth-stencil |
| `+0x9EC` | `D3D11_DEPTH_STENCIL_DESC` |  | pending depth-stencil state |
| `+0xA20` | `D3D11_BLEND_DESC` |  | pending blend state |

`D3D11_DEPTH_STENCIL_DESC` (`0x34` bytes, offsets from the start of the context+0x9EC):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | DepthEnable | set to 1 by `0x00628570` (context `+0x9EC`) |
| `+0x08` | `u32` | DepthFunc | compare function (context `+0x9F4`) |
| `+0x0C` | `u32` | StencilEnable | (context `+0x9F8`) |
| `+0x10` | `u8` | StencilReadMask | (context `+0x9FC`) |
| `+0x11` | `u8` | StencilWriteMask | (context `+0x9FD`) |
| `+0x14` | `u32[4]` | FrontFace | fail, depth-fail and pass operations, function (context `+0xA00`) |
| `+0x24` | `u32[4]` | BackFace | the same for back faces (context `+0xA10`) |

`D3D11_BLEND_DESC` (`0x108` bytes, offsets from the start of the context+0xA20):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x04` | `u32` | IndependentBlendEnable | 0 from the set-up `0x00615ED0` (`0x00615F39`), and cleared again by the blend handlers `0x00627F10` (`0x00627F1A`) and `0x00627F80` (`0x00627F8A`) (context `+0xA24`) |
| `+0x08` | `u32` | BlendEnable | render target 0 (context `+0xA28`) |
| `+0x0C` | `u32` | SrcBlend | (context `+0xA2C`) |
| `+0x10` | `u32` | DestBlend | (context `+0xA30`) |
| `+0x18` | `u32` | SrcBlendAlpha | (context `+0xA38`) |
| `+0x1C` | `u32` | DestBlendAlpha | (context `+0xA3C`) |

Index data block, fields used here:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0C` | `u8` |  | index type: 8 = 32-bit |
| `+0x18` | `...` |  | PSharray of `0x48`-byte buffer records; `+0x00` of a record is the ID3D11Buffer |
| `+0x68` | `u32` | m_offsetInIndexBuffer |  |
| `+0x6C` | `u32` |  | bit `0x1`: buffers bound |

`StageCache` (`0x9B0` bytes, offsets from the start of the 0x02CEDA20):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `void*[128]` | boundViews | shader-resource views as bound |
| `+0x400` | `void*` | bindViews | binds a run of views |
| `+0x408` | `void*[16]` | boundSamplers | samplers as bound |
| `+0x488` | `void*` | bindSamplers |  |
| `+0x490` | `void*[8]` | boundConstantBuffers | constant buffers as bound |
| `+0x4D0` | `void*` | bindConstantBuffers |  |
| `+0x4D8` | `void*[128]` | views | pending views |
| `+0x8D8` | `i32` | viewsLow | lowest changed slot; `0x80` when clean |
| `+0x8DC` | `i32` | viewsHigh | highest changed slot |
| `+0x8E0` | `void*[16]` | samplers | pending samplers |
| `+0x960` | `i32` | samplersLow | `0x10` when clean |
| `+0x964` | `i32` | samplersHigh |  |
| `+0x968` | `void*[8]` | constantBuffers | pending constant buffers |
| `+0x9A8` | `i32` | constantBuffersLow | 8 when clean |
| `+0x9AC` | `i32` | constantBuffersHigh |  |

`ShaderPassState` (`0x190` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u32` | dirty | the same block as context `+0x9C0` |
| `+0x168` | `void*` | rasterizer | RSSetState |
| `+0x170` | `void*` | rasterizerAlt | used when context `+0x9C4` is 2 |
| `+0x178` | `void*` | depthStencil | OMSetDepthStencilState |
| `+0x180` | `void*` | blend | OMSetBlendState |
| `+0x188` | `u8` | stencilRef |  |

Blend factors¹, engine value to `D3D11_BLEND`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061BF40` |

</details>

| Engine | D3D11 | Engine | D3D11 |
|---|---|---|---|
| 0 | 1 `ZERO` | 9 | 8 `INV_DEST_ALPHA` |
| 1, 12, 13, others | 2 `ONE` | 10 | 14 `BLEND_FACTOR` |
| 2 | 3 `SRC_COLOR` | 11 | 15 `INV_BLEND_FACTOR` |
| 3 | 4 `INV_SRC_COLOR` | 14 | 11 `SRC_ALPHA_SAT` |
| 4 | 9 `DEST_COLOR` | 15 | 16 `SRC1_COLOR` |
| 5 | 10 `INV_DEST_COLOR` | 16 | 17 `INV_SRC1_COLOR` |
| 6 | 5 `SRC_ALPHA` | 17 | 18 `SRC1_ALPHA` |
| 7 | 6 `INV_SRC_ALPHA` | 18 | 19 `INV_SRC1_ALPHA` |
| 8 | 7 `DEST_ALPHA` | | |

Compare functions¹ and stencil operations²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061C010` |
| ² | `0x0061C150` |

</details>

| Engine | `D3D11_COMPARISON_FUNC` | `D3D11_STENCIL_OP` |
|---|---|---|
| 0 | 1 `NEVER` | 1 `KEEP` |
| 1 | 2 `LESS` | 2 `ZERO` |
| 2 | 4 `LESS_EQUAL` | 3 `REPLACE` |
| 3 | 3 `EQUAL` | 4 `INCR_SAT` |
| 4 | 5 `GREATER` | 5 `DECR_SAT` |
| 5 | 6 `NOT_EQUAL` | 7 `INCR` |
| 6 | 7 `GREATER_EQUAL` | 8 `DECR` |
| 7 | 8 `ALWAYS` | 6 `INVERT` |
| other | 8 `ALWAYS` | 1 `KEEP` |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

| Address | What |
|---|---|
| `0x01F2DEF8` | last primitive topology set |
| `0x01F2DEF0` | topology setter, `0x00616F00` |
| `0x02CED880` | number of vertex-buffer slots bound last; stored by `0x0061C8A0`, `0x00629E50` and `0x006227D0`, set to 0 by `0x006187A0`, `0x0061C2B0` and a `0x00629E50` without a layout |
| `0x02CED890`, `0x02CED990` | zeroed arrays passed when unbinding |
| `0x01F2DE88` | set once the unordered-access views are unbound |
| `0x02CF6C3C` | set once the fan warning is logged |
| `0x02CEDA20`, `0x02CEE3D0`, `0x02CEED80`, `0x02CEF730` | vertex, pixel, geometry and compute stage caches |
| `0x02CF00E0`, `0x02CF0A90` | hull and domain stage caches, emptied by the compute path |
| `0x01F2DE98`, `0x01F2DEA8`, `0x01F2DEB8`, `0x01F2DEC8` | the shader last set on each of the four stages |
| `0x01F2DED8`, `0x01F2DEE8` | the hull and domain shader last set; only the state reset `0x0061C2B0` (called by `0x006CBEA0` at `0x006CC058`) names them: it clears each and, when it was non-zero, calls its setter with null (`0x01F2DED0` = `0x00616E24`, context slot `0x1E0`, `HSSetShader`; `0x01F2DEE0` = `0x00616E54`, slot `0x200`, `DSSetShader`; `0x0061C43C`, `0x0061C45D`) |
| `0x01F2DF08` | the input layout last set; `0x00629E50`, `0x0061E760`, `0x006227D0`, `0x006C8CA0` and `0x006CA8D0` call `IASetInputLayout` (`0x01F2DF00` = `0x00616EDC`, slot `0x88`) only when it differs (`0x0061E934`-`0x0061E93F`), and `0x0061C2B0` clears it (`0x0061C4B7`) |
| `0x02CF6ABC` | set once the missing 2D view message (`0x00D54E60`) is logged (`0x0062A1F3`, `0x0062A212`) |
| `0x02CF6ABD` | the same for the 3D form (`0x00D54E90`; `0x0062A289`, `0x0062A2A8`) |
| `0x02CF6ABE` | the same for the cube-map form (`0x0062A327`, `0x0062A34A`) |

</details>

## Modding notes

- Engine primitive type 4 is drawn as a triangle strip, so fan geometry needs converting to lists
  or strips before it reaches the engine.
- The topology cache `0x01F2DEF8` assumes nothing else sets the topology. Code that calls
  `IASetPrimitiveTopology` directly should store its value there too, or the next draw with the old
  value skips the call.
- An index block's type byte decides the index width for every draw that uses it; any value other
  than 8 is read as 16-bit.
- A shader's constant buffer may only use slots 0-7; a resource parameter with a higher constant-buffer
  slot is logged and not bound.

## Related

- [Render commands](../Graphics/gi-render-commands.md): the render thread and the
  render-block opcodes whose handlers end in these calls.
- [Shader variant selection](shader-variant-selection.md): the context switches applied before a draw.
- [Phyre frame](the-frame.md): the draw routine of a frame.
- [Phyre D3D11 device and resources](phyre-d3d11-device-and-resources.md): the device, texture formats, textures and buffers these calls bind.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 4 calls with 1 other topic</summary>

**Controls and input** (explained on [screen mode and aspect](../Graphics/screen-mode-and-aspect.md), [game application](../Engine-Core/game-application.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00615BC0`](phyre-d3d11-device-and-resources.md) (on phyre d3d11 device and resources) | is called by | [`0x0079C140`](phyre-application.md) (on phyre application)<br>[`0x007A05D0`](phyre-d3d11-device-and-resources.md) (on phyre d3d11 device and resources) |
| [`0x00616700`](phyre-d3d11-draws-and-state.md) | is called by | [`0x0079C140`](phyre-application.md) (on phyre application)<br>[`0x007A05D0`](phyre-d3d11-device-and-resources.md) (on phyre d3d11 device and resources) |

</details>
