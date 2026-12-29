[Home](../../README.md) / [Compiler and C runtime](README.md) / Memory and allocation

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Memory and allocation: the C runtime heap, the game's allocation wrappers, new and delete, aligned blocks and the subsystem allocators | system | Compiler and C runtime | Program start-up and memory | Where the game's memory comes from: the eight heap imports and the forwarders in front of them, the game's own operator new and delete, the aligned allocation pair and the standard library's 32-byte big-block rule, the two EASTL allocator classes and their inert log record, the big blocks taken at boot, the file-cache budget and working set sized from physical memory, the actor record pool, the movie player's ring buffers, and what each path does when an allocation fails. | 0x008C2B40, 0x008C2B48, 0x008C2B60, 0x008C2B70, 0x008C2B78, 0x00210EC0, 0x00210EB0, 0x00809950, 0x0085E730, 0x0019C590, 0x0017D260, 0x00584740, 0x00584730, 0x0019C580, 0x0019C570, 0x002099D0, 0x001A5A80, 0x0016D6B0, 0x0016D6C0, 0x008F6500, 0x00902720, 0x001EDF00, 0x001EDF10, 0x001EDF80, 0x001EDFE0, 0x01F82E48, 0x00808D5C, 0x0036D240, 0x0036D250, 0x0020C610, 0x01F83448, 0x01F83440, 0x01F83441, 0x0020C6B0, 0x01F83438, 0x00792F10, 0x002679F0, 0x01E0C328, 0x00267930, 0x00267BB0, 0x00267C20, 0x006CC5A0, 0x01F2EAA8, 0x01F2EAB0, 0x01F2EA70, 0x00675460, 0x003E9AA0, 0x0025A990, 0x0025AA30, 0x0085E690 |

## What the player sees

The game's memory use in Task Manager climbs as areas, models and movies load and falls as they are released. About
257 MiB is taken at start-up, nearly all of it for the resource arenas. The RAM file cache may grow to a third of the
machine's physical memory, never below 32 MiB and never above 4 GiB, and on start the game raises its own process
priority and widens its working set to nearly all physical memory.

The start-up memory is taken as eleven blocks, nine of which become resource arenas. Later arenas, such as the ones
labelled `EVTMEM` and `SMNMEM`, are cut from an existing arena instead of being taken from the system again.

## How it works

### One heap, reached through eight imports

All dynamic memory comes from the C runtime heap of `api-ms-win-crt-heap-l1-1-0.dll`. Its eight
imports sit in consecutive slots: `malloc` `0x008C2B40`, `free` `0x008C2B48`, `_msize` `0x008C2B50`,
`realloc` `0x008C2B58`, `_aligned_malloc` `0x008C2B60`, `calloc` `0x008C2B68`, `_aligned_free` `0x008C2B70`
and `_set_new_mode` `0x008C2B78`. The image imports no `VirtualAlloc`, `HeapAlloc`, `HeapCreate` or
`MapViewOfFile`, and no `operator new`, `operator delete` or `_callnewh` from `VCRUNTIME140.dll` or
`MSVCP140.dll`.

Every other memory system on this page, and the arenas on the [resource arena
page](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md), sits on top of these imports. The remaining
allocating imports serve narrow jobs: `GlobalAlloc` has one call¹, filling a clipboard buffer before
`SetClipboardData`; `LocalAlloc` has sixteen, in `0x00159420` to `0x0015B5F0`, the first of which sizes a buffer for a
`GetSystemDirectoryW` path.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00798DED` |

</details>

The `GlobalAlloc` call is in `0x00798D70(text)`, the clipboard setter. It does nothing when `OpenClipboard(0)` fails¹. It walks the text with the decoder `0x00797050(out, text, end)`, which stores one character as
a dword and answers its length, 1 to 4 bytes², up to a 0 byte or a decoded 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00798D79`-`0x00798D83` |
| ² | `0x00797058`-`0x00797203` |

</details>

`0x00797050` also gives a 0, with a length of 0, for bytes that are not valid UTF-8, and for a character of 2 to 4 bytes
that goes past `end`; an `end` of null, as `0x00798D70` passes it, sets no such limit¹. The setter counts the characters
below `0x10000`², asks `GlobalAlloc(2, 2 * (count + 1))` and, when that fails, returns without
closing the clipboard³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00798DB0`, `0x00797069`-`0x00797082`, `0x007970CE`-`0x007970DA`, `0x0079715E`-`0x0079716A`, `0x00797204` |
| ² | `0x00798DA0`-`0x00798DD8` |
| ³ | `0x00798DDA`-`0x00798DF9` |

</details>

Otherwise it locks the block, writes each character below `0x10000` as one 16-bit unit and a closing 0¹, unlocks it, and calls `EmptyClipboard`, `SetClipboardData(13, block)` and `CloseClipboard`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00798DFE`-`0x00798E4D` |
| ² | `0x00798E4A`-`0x00798E6B` |

</details>

The first entry of the C++ initialiser table¹ is `0x00808D5C`. It installs the unhandled
exception filter² and then calls `_set_new_mode` through `0x00808D70` and the import stub
`0x00862046` with the result of `0x005C5230`, which is `xor eax, eax; ret`. The new mode is therefore 0:
`malloc` returns null on failure and calls no handler.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008C31D8` |
| ² | `0x00809B44` |

</details>

### The game's operator new and delete

The game supplies its own global `new` and `delete`, each a forwarder to the C runtime:

- `0x00210EC0` is `new`: it presets `r8d = -1` and `edx = 0`, which nothing reads, and jumps to the
  `malloc` stub `0x0085E730`. A `new` expression calls it and tests the result before the constructor
  runs: `0x001D50D0` calls `0x00210EC0(0x10E8)`, stores the result, and calls the constructor `0x001CCB20`
  only when it is not null¹. It returns null on failure and throws nothing.
- `0x00210EB0` is `delete(void*)`: a jump to the `free` stub `0x0019C590`.
- `0x00809950` is the sized `delete(void*, size_t)`: a jump to `0x00210EB0`. Scalar deleting
  destructors call it after `test dl, 1` with the object's size in `edx`, for example
  `0x0018D11D` (`mov edx, 8`) and `0x00195551` (`mov edx, 0x98`).
  `0x0018D100` is the whole pattern: it stores the vtable `0x008C6C80` in the object, calls `0x00809950(object, 8)` when
  `0x1` of `dl` is set and returns the object².
- 48 call sites call the `malloc` stub `0x0085E730` directly after clearing `edx`, the same setup as
  `0x00210EC0` (`0x0017E92C`: `or r8d, -1; xor edx, edx; mov ecx, 0x188`).
- Two more reach `0x0085E730` by tail jump after the same setup: `0x00210EC0`³ and `0x0036D240` (`0x0036D249`,
  after `movsxd rcx, ecx`). `0x0085E690` stores the stub's address, or `rcx` when it is not null, into `0x01F44CE0`
 ⁴, and the `free` stub `0x0019C590`'s, or `rdx` when it is not null, into `0x01F44CE8`
 ⁵.
- `0x00221770` takes an `int` size, sign-extends it and jumps to `0x00210EC0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D50FB` |
| ² | `0x0018D106`-`0x0018D122` |
| ³ | `0x00210EC6` |
| ⁴ | `0x0085E693`-`0x0085E6A1` |
| ⁵ | `0x0085E6A8`-`0x0085E6B3` |

</details>

### Aligned blocks

`_aligned_malloc` is reached only by tail jumps: from `0x0019C580` and from the two EASTL allocate
methods below. `0x0019C580` is `mov edx, edx` (the alignment as a 32-bit value) and the jump.

- `0x0017D260(size, alignment)` presets `r9d = -1` and `r8d = 0` and jumps to `0x0019C580`, so it
  allocates with the caller's alignment.
- `0x00584740(size)` does the same with the alignment materialised as `lea edx, [r9 + 0x11]` from the
  `-1` already in `r9d`, which is 16.
- `0x00584730(p)` frees: `test rcx, rcx` and, when the pointer is not null, a jump to the
  `_aligned_free` stub `0x0019C570`. It is the most called function of this page.

Neither allocate wrapper checks the alignment it passes. Blocks from `0x0017D260`, `0x00584740` and the
EASTL logging allocator go back through `0x00584730`, `0x0019C570` or `0x001EDFE0`; blocks from
`0x00210EC0` go back through `0x00210EB0` or `0x00809950`.

### The standard library's 32-byte rule

The MSVC standard library's allocator reaches `new` and `delete`, not the aligned pair, and aligns
large blocks itself. `0x002099D0(this, count)` allocates `count` 16-byte elements:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | a count of 0 returns null, and a count above `0x0FFFFFFFFFFFFFFF` calls `_Xbad_alloc`, as does a size of 4 KiB or more whose `+0x27` wraps past 64 bits; | `0x002099EF`<br>`0x00209A0C` |
| 2 | below 4 KiB it returns `0x00210EC0(bytes)`; |   |
| 3 | from 4 KiB it allocates `bytes + 0x27`, rounds the result up to 32 bytes and stores the raw pointer in the qword just below the returned address. | `0x00209A03`<br>`0x00209A27`, `0x00209A2B`<br>`0x00209A2F` |

Either path that gets null from `0x00210EC0` calls `_invalid_parameter_noinfo_noreturn`¹. Its siblings `0x00209950`, `0x00209A50`, `0x0020D970`, `0x005FEC70`, `0x00783E10`,
`0x007910C0` and `0x00195C70` have the same shape for elements of 4, 24, 12, 8, 32, 8 and 2 bytes.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00209A20`, `0x00209A45` |

</details>

The matching release `0x001A5A80(this, p, count)` for 8-byte elements repeats the size test: from 4 KiB it
requires `p` to be 32-byte aligned, reads the raw pointer from `p - 8`, requires the difference to
lie between 8 and `0x27`, and frees the raw pointer through `0x00210EB0`; any failed test calls
`_invalid_parameter_noinfo_noreturn`. A count above `0x1FFFFFFFFFFFFFFF` calls it too¹, the raw
pointer must lie below `p`², and below 4 KiB `p` itself goes to `0x00210EB0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A5A8E` |
| ² | `0x001A5ABA` |
| ³ | `0x001A5AE6`-`0x001A5AED` |

</details>

### The two EASTL allocator classes

The image carries RTTI for `eastl::allocator` and `eastl::allocator_memory_log`. Both vtables have
six slots:

| Slot | `eastl::allocator` `0x008F6500` | `eastl::allocator_memory_log` `0x00902720` |
|---|---|---|
| 0 | `0x0016D680`, returns `this` | `0x0016D680` |
| 1 | `0x0016D6B0`, `malloc(size)` | `0x001EDF10`, `_aligned_malloc(size, alignment)` |
| 2 | `0x0016D6B0`, the same body | `0x001EDF80`, `_aligned_malloc(size, 16)` |
| 3 | `0x0016D6C0`, `delete(p)` through `0x00210EB0` | `0x001EDFE0`, `_aligned_free(p)` when not null |
| 4 | `0x0016D690`, returns `"EASTL"` (`0x01CDAE78`) | `0x0016D690` |
| 5 | `0x0016D6A0`, `ret 0` | `0x0016D6A0` |

`0x0016D6B0` is `mov rcx, rdx` and a jump to `malloc`: the alignment, offset and flags arguments are
dropped. The containers construct the logging class through `0x001EDF00`, which stores the vtable
`0x00902720` and returns. The plain vtable `0x008F6500` is loaded at five sites, in `0x001A2130`,
`0x001A9940`, `0x001E1670` and `0x00676BD0` and at `0x006CC33D`.
The last is the constructor `0x006CC330`, which stores 0 in the qwords `+0x00`, `+0x08` and `+0x10` of its object and
the vtable `0x008F6500` at `+0x18`, and returns the object¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006CC330`-`0x006CC348` |

</details>

The site at `0x001A99D5`, in `0x001A9940`, builds a guarded local static at `0x01F81188`: an EASTL tree
whose `0x60`-byte nodes hold two `std::string`s at `+0x20` and `+0x40`, with the plain allocator at
`+0x30`. On first use `0x001A9940` passes it with `/GameData/D3D11/ArtData/shared/phyremaps.txt` to
`0x00677030`, through the jump thunk `0x00677340`¹. Its `atexit` teardown `0x008A69A0` hands the root to `0x001A49C0`, which walks the nodes,
frees both strings and returns each node through slot 3 of the allocator.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A998D` |

</details>

The static's words, as the first-use code builds them¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A99C5`-`0x001A9A07` |

</details>

- `0x01F81190` and `0x01F81198`, the first two links of the tree anchor, both set to the anchor itself¹;
- `0x01F811A0`, the root: 0², and read by the teardown³;
- `0x01F811A8`, the anchor's colour byte, cleared by an 8-byte store and a byte store⁴;
- `0x01F811B0`, the node count, 0⁵;
- `0x01F811B8`, the plain EASTL allocator vtable `0x008F6500`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A99EA`, `0x001A99F1` |
| ² | `0x001A99FA` |
| ³ | `0x008A69AD` |
| ⁴ | `0x001A99CE`, `0x001A9A01` |
| ⁵ | `0x001A9A07` |
| ⁶ | `0x001A99DC` |

</details>

`0x01F811C0` is the thread-safe static guard¹. The byte `0x01F811C4`
is set to 1 before the file is read², so later calls return the tree without reading it again³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008092FC`, `0x0080929C`; `0x001A995F`-`0x001A9A19` |
| ² | `0x001A997C` |
| ³ | `0x001A9967` |

</details>

### The memory log that logs nothing

Each of the three memory methods of `allocator_memory_log` begins by testing the pointer
`0x01F82E48`. When it is null, the method takes `malloc(0x20)` and, when that succeeds, writes
`0x2000000` at `+0x00`, `0x200000` at `+0x04`, a zero qword at `+0x10` and a zero dword at `+0x18`
(`0x001EDF3A` to `0x001EDF4F`), then stores the result at `0x01F82E48`, null or not.

The only six instructions that address `0x01F82E48` are these three tests and three stores. No code
reads the record, so the two sizes are never used, the counters never change, and `+0x08`, `+0x0C`
and `+0x1C` keep whatever `malloc` returned. A failed `malloc(0x20)` leaves the pointer null, and the
next call tries again.

### Big blocks at boot

Start-up takes eleven blocks, `0x10120930` bytes in all (269,617,456, 257.13 MiB), through `0x0036D240`, which
sign-extends a 32-bit size
and jumps to the `malloc` stub; nine of them become arenas 2 to 9 and 11. The block table, the slot
counts and the registrar are on the [start-up constants](../Engine-Core/startup-constants.md)
page, and what an arena does with its block is on the
[resource arena page](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md). The boot
routine passes each result to the registrar with no null test.

`0x0036D250` is the matching release: `free` when the pointer is not null. Its one caller, `0x0037B3D0`,
frees arena 11's block and takes a new one of `0x3C0000` or `0x400000` bytes. Arena 7's block is
also used raw: `0x003B0660`, `0x002FC860` and `0x003B2334` pass the block in `0x01FD4A30` itself as the
destination of their resource requests through `0x0032E620`.

The later arenas take their memory from other arenas, not from the heap:

- `0x0025A990` selects arena 5, takes `0x100000` bytes top-down with `0x0036A190`, labels the block
  `EVTMEM` and registers it as arena 13; `0x0025AA30` does the same with `0x19000` bytes labelled
  `SMNMEM` for arena 14.
- `0x0025A990` and `0x0025AA30` each first release the block they built before (`0x00369760`, `0x0036D160` and `0x003697F0`,
  then a null pointer: `0x0025A99E`-`0x0025A9BE`, `0x0025AA3E`-`0x0025AA5E`), and skip both the label and the registration
  when the allocation returns null¹, though the null result is still stored. The
  registration is a tail jump to `0x00369D30`².
- `0x003E9AA0(arena, size)` takes arena 12's block top-down from the arena it is given, or from arena 6
  when the argument is negative. A null result spins forever at `0x003E9AE0`.
- `0x003E9AA0` first calls `0x003EA200`, which acts only when `0x02B5E0B0` already holds a block³. It
  selects the arena with `0x0036C1D0(arena, 5)`, keeps the new block at `0x02B5E0B0`⁴, registers it
  with `0x00369D30(12, block, size, 0)`⁵ and pops the selection by a tail jump to
  `0x0036C140`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0025A9F5`, `0x0025AA95` |
| ² | `0x0025AA21`, `0x0025AAC1` |
| ³ | `0x003EA204` |
| ⁴ | `0x003E9ACE` |
| ⁵ | `0x003E9AE2`-`0x003E9AEF` |
| ⁶ | `0x003E9AFE` |

</details>

### The machine's memory: the file-cache budget and the working set

`0x001D6BE0`, called once from `0x0017D6B0`, runs `0x0020C610` and then `0x0020C6B0`. `0x0020C610` reads
`GlobalMemoryStatusEx` and sets the budget `0x01F83448` to a third of the physical memory, at least
`0x2000000` (32 MiB) and capped at `0x100000000` (4 GiB) when the third exceeds `0xFFFFFFFF`. It sets
`0x01F83441` to 1 when the physical memory is below 1 GiB and to 0 otherwise, and sets `0x01F83440` to 1.
A budget of exactly `0x2000000` also sets `0x01F83441` to 1¹, which a memory of 1 GiB
or more cannot give. `0x001D6BE0` then ends in a jump to `0x001DAD60`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0020C684`-`0x0020C68C` |
| ² | `0x001D6BF2` |

</details>

`0x0020C6B0` creates the RAM file cache manager once: `0x00210EC0(0x158)`, constructed by
`0x0020B2E0(manager, budget)` and kept at `0x01F83438`; a null allocation is stored without the constructor¹, so a later call tries again. The constructor stores the budget as the
manager's limit `+0x00` and builds its pool of `0x18`-byte cache entries at `+0x98` with
`(budget >> 31) × 10,000` entries, at least 10,000 and at most 1,000,000; with a budget below
4 GiB that is 10,000, and 20,000 when the budget is 4 GiB.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0020C6D9`, `0x0020C6EB` |

</details>

`0x0020B2E0` first calls `0x0020B0D0(manager, budget, 0x10000)`¹. It then builds an empty container
at `+0x20` whose allocator name is "EASTL map"², calls `0x005CC8A0` on `+0x58`, and
stores -1 in the qword `+0x80`, 0 in the dword `+0x88` and 0 in the qword `+0x90`³. The entry
count is worked out from the global `0x01F83448`, not from the argument⁴, and passed to
`0x0020B150(manager + 0x98, count, 0)`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0020B2FD`-`0x0020B303` |
| ² | `0x008F4120`, `0x0020B309`-`0x0020B358` |
| ³ | `0x0020B35B`-`0x0020B375` |
| ⁴ | `0x0020B37C`-`0x0020B3A6` |
| ⁵ | `0x0020B3AA`-`0x0020B3B6` |

</details>

It ends with `0x00220760(manager + 0x20)` and `0x005CD0A0(manager + 0x58)` and returns the manager¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0020B3BC`-`0x0020B3CE` |

</details>

The cache's own allocator sits on `malloc`: `0x0020B130(manager, size)` returns null when the usage
`+0x10` is above the limit, and otherwise adds the size to the usage with `lock xadd` and jumps to
`malloc`; `0x0020B0F0(manager, p)` subtracts `_msize(p)` (the only `_msize` call in the image,
`0x0020B103`) and jumps to `free`. How the cache evicts when this allocator refuses, and how the two
flags steer file reads, is on the
[file path resolution](../Game-Files-And-Data-Tables/file-path-resolution.md) page.

The second reader of `GlobalMemoryStatusEx` is `0x00792F10`, the constructor of
`Phyre::PFramework::PWindowWin32Base`. It sets the process priority class to
`ABOVE_NORMAL_PRIORITY_CLASS` (`0x8000`, `0x00792F80`), reads the page size and the physical memory,
and calls `SetProcessWorkingSetSize` with the current minimum (50 pages when
`GetProcessWorkingSetSize` fails) and a maximum of the physical memory less 512 pages, less 1
(`0x00792FD9` to `0x00792FE8`). It skips that call when either value is `-1`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00792FEB`-`0x00792FF5` |

</details>

Before that the constructor stores its second argument at `+0x08` and the vtable `0x01CB2468`¹, zeroes `+0x10`, the byte `+0x18` and the dword `+0x1C`², and sets up
`+0x20` with `0x005CC8A0` and `+0x48` with `0x007A3810`. It ends with `0x005CD0A0(+0x20)`³ and returns
the object⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00792F4A`, `0x00792F55` |
| ² | `0x00792F5A`-`0x00792F61` |
| ³ | `0x00793010` |
| ⁴ | `0x00793016` |

</details>

### The actor record pool

An actor manager carves all its records out of one block. `0x002679F0(manager)`, called once from
`0x0026CE60`, reads the definition data `L` at manager `+0x00`: a row count (u16 at
`L + [L + 0x14]`) followed by one u16 record count per row. Each row's record size comes from the
eight-row table at `0x01E0C328`. The block size is

```python
header = (n * 8 + 0x17) & ~0xF            ; n = manager +0x20, the total record count
total = 2 * header + sum over rows of round16(size[row]) * count[row]
```

It takes the block through the function pointer at manager `+0x88`¹, clears it with
`memset`² without a null test, writes `n` at `+0x00` and points manager `+0x1F0` at
`block + header`. The records follow from `block + 2 * header`, each rounded up to 16 bytes, and
the record pointers fill `block + 0x08` onward.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00267A79` |
| ² | `0x00267A8B` |

</details>

Every record's byte `+3` is set to `(row & 0x1F) | (class << 5)`, the class being the table's byte
`+0`; an earlier write of the same byte in the loop is overwritten at once. The record counts per
class are added to the four words at manager `+0x1D0`, and `+0x1D8` receives their running starts.
`0x00266530` then initialises each record. A record is an interior pointer: only the block itself can
be freed.

The block function is installed by `0x0026C8C0`, which stores `0x00267930` or its third argument at
manager `+0x88`¹. Its one caller, `0x0032F850`, passes one of three hooks. Each selects an
arena, allocates with `0x0036A100`, labels the block with `0x0036C660` and the source file name
`ateldecode.c`, and pops the selection:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026CAE6` |

</details>

- `0x00267930` uses arena 5 and the label tag `0x1676`;
- `0x00267BB0` uses arena 13 when it is enabled (`0x0036B200(13)` tests its bit in `0x022D89B8`), else
  arena 5, with tag `0x16C1`;
- `0x00267C20` uses arena 14 when enabled, else arena 5, with tag `0x16E6`.
  In both, the arena is selected with `0x0036C1D0`, the name comes from `0x0036C750` on the source path that ends in
  `ateldecode.c`¹, the argument goes to `0x0036A100`, and `0x0036C660` gets that answer, the name and the tag.
  Its block is the answer after `0x0036C140` pops the selection².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x009156E8` |
| ² | `0x00267BD4`-`0x00267C08`, `0x00267C44`-`0x00267C78` |

</details>

`0x0032F850` picks the hook from the low four bits of its argument: 1 and 2 give `0x00267BB0` when arena 13 is enabled¹, 3 gives `0x00267C20` when arena 14 is enabled², and every other case
gives `0x00267930`. For a block whose first byte is 0 the function returns before it picks a hook³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032F8E3`-`0x0032F8F1` |
| ² | `0x0032F8D0`-`0x0032F8DE` |
| ³ | `0x0032F87E`-`0x0032F8A6` |

</details>

### The movie player's ring buffers

`0x006CC5A0(ring, size, extra, alloc, free)` builds a ring buffer that takes its allocator as
arguments. It stores `size + 0x20` at `+0x4C` and the release function at `+0x58` (`0x00584730` when
no release function is given), allocates `size + 0x20 + extra + 0xF` bytes with `alloc` (`0x00584740` when no
allocator is given) into `+0x08`, sets `+0x10` to `size + 0x10` and zeroes the dword there, and returns whether
the block is non-null.

The zero store at `block + size + 0x10` comes before that test¹. It also zeroes `+0x14`, `+0x50` and `+0x54`² and sets the
bytes `+0x20` and `+0x48` to 1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006CC645`, `0x006CC648` |
| ² | `0x006CC600`, `0x006CC603`, `0x006CC634` |
| ³ | `0x006CC651`, `0x006CC658` |

</details>

Its three calls pass the pair held in the static cells `0x01F2EAA8`¹ and `0x01F2EAB0`², so the rings come from the 16-byte aligned heap. The
[movie player](../Third-Party-Libraries/media-decoder-libraries.md) makes them:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00584740` |
| ² | `0x00584730` |

</details>

- `0x00679A50`, the Vorbis start, builds an `0x800000`-byte ring at `+0x150` with `extra` =
  `[+0x324] << 13`¹, then takes `[+0x324] × 48,000 × 4` bytes directly from `0x00584740`
  for its output buffer at `+0x4E8` and clears it².
- The movie open `0x0067A480` builds a `0x2000000`-byte ring at `+0x00`³ and a second one
  at `+0xA8`⁴, both with `extra` = `[+0x524] + [+0x524] / 2`; the second ring's size is
  `(extra + 0x10) × [+0x2F0]`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00679B93` |
| ² | `0x00679BA5` |
| ³ | `0x0067A826` |
| ⁴ | `0x0067A857` |

</details>

The cells are initialised data in the image; no instruction writes them.

### The asset-name registry beside the hook pair

The six qwords at `0x01F2EA70`, just before the pair, are the head of an ordered tree of named Phyre
`PAssetReference` objects; its accesses are listed in
[`memory-and-allocation-p-asset-reference-registry-01f2ea70-accesses.tsv`](memory-and-allocation-p-asset-reference-registry-01f2ea70-accesses.tsv).
The head is six qwords that point at `0x01F2EA70` when the tree is empty, with the root at `+0x18`.
It is built on first use, under the lock `0x02D3E880`, by a guarded one-time initialiser¹ that also registers `0x008B1C00` with `atexit`; that destructor clears the tree through
`0x0067F580`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02D3EC9C` |

</details>

- `0x00677BA0(object)` registers one object. A null name at `+0x30` (bit `0x1` masked off) returns `0x15`.
  Otherwise it resets the node at `+0x08`, stores the name's hash (`0x00677350`, seed `0x7B5`) at
  `+0x20` and the name at `+0x28`, and calls `0x006750C0`, which links the node when the name is not present
 ¹; `0x0067F700` then rebalances². A name already present returns `0x12`.
- `0x00675460(object)` removes one: when the object is linked it erases the node under the same lock
 ³, then frees an owned name at `+0x30` (bit `0x1` clear) with `0x00584730`. It is reached
  through `0x00674A30`, slot 11 of the three `PAssetReference` class-descriptor vtables `0x00D6BA78`,
  `0x00D6BB00` and `0x00D6BB88`.
- In `0x00675460` linked means the stored name `+0x28` is set and the node's link `+0x18`, bit `0x1` masked
  off, is not the node itself⁴. The lock is `0x02D3E880`⁵, and
  the inlined tree-head initialiser also registers `0x008B1C00` with `atexit`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067516D`-`0x0067517F` |
| ² | `0x00677CB1` |
| ³ | `0x0067FE20` |
| ⁴ | `0x0067547C`-`0x0067549D` |
| ⁵ | `0x005CD4F0`, `0x005CD820` |
| ⁶ | `0x0067551C`-`0x00675523` |

</details>

The qword `0x01F2EAA0` between the head and the pair holds 2. Its one reader, `0x00677030`, reads a text
file into a block two bytes longer than the file, zeroes the two extra bytes, and uses the same
value as the length of its `"\r\n"` comparison when it splits the text into lines.

### When an allocation fails

- `malloc`, `calloc` and `realloc` return null; the new mode is 0, so no handler runs.
- `new`¹ returns null and constructs nothing; `new` expressions test before the
  constructor.
- The standard library allocator calls `_invalid_parameter_noinfo_noreturn` on a null and
  `_Xbad_alloc` on an oversized count; `_Xbad_alloc` is called at 23 sites in 14 functions in all.
- `realloc`'s five call sites, in `0x00203490`, `0x00204DA0`, `0x00204E50` and `0x00205384`, grow the
  standard library's regular-expression character buffer by 16 bytes and call `_Xbad_alloc` on a
  null.
- The boot blocks and the actor pool use the result without a test.
- Arena 12's setup spins forever; arenas 13 and 14 stay unregistered.
- The file cache refuses over its budget, evicts and retries; the arena allocator's own retry is on
  the [resource arena page](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00210EC0` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

Memory log record   `0x01F82E48` -> malloc(`0x20`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | budget | `0x2000000`, never read |
| `+0x04` | `u32` | block | `0x200000`, never read |
| `+0x08` | `u32` | - | never written |
| `+0x0C` | `u32` | - | never written |
| `+0x10` | `u64` | total | 0, never read |
| `+0x18` | `u32` | count | 0, never read |
| `+0x1C` | `u32` | - | never written |

Actor record size table   `0x01E0C328`, 8 rows of 4 bytes:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8` | class | 0 to 3; indexes the manager's words `+0x1D0` and the record's byte +3 |
| `+0x01` | `u8` | - | 0 or 1; read by nothing |
| `+0x02` | `u16` | size | record bytes before rounding to 16 rows   0: class 0 `0x328`   1: class 1 `0x3A8`   2: class 1 `0x330`   3: class 2 `0x348` 4: class 2 `0x2D0`   5: class 3 `0x6E0`   6: class 3 `0x6E0`   7: class 3 `0x668` |

Actor pool block:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` |  | n, the record count |
| `+0x08` | `void*` |  | record pointers, n entries +header           -    manager `+0x1F0` points here +2*header         -    records, each round16(size) bytes, in row order |

Ring buffer¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006CC5A0` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x08` | `void*` | block | from the alloc argument |
| `+0x10` | `u32` |  | size + `0x10`; the dword at block + this value is zeroed |
| `+0x14` | `u32` |  | 0; the byte at `+0x20` is set to 1 |
| `+0x28` | `-` | object | set up by `0x005CD0E0`(this + `0x28`, 1) |
| `+0x30` | `u8` |  | value 1: stored after `+0x28` is set up |
| `+0x38` | `-` | object | set up by `0x005CD0E0`(this + `0x38`, 1) |
| `+0x40` | `u8` |  | value 1: stored after `+0x38` is set up |
| `+0x4C` | `u32` |  | size + `0x20`; the byte at `+0x48` is set to 1, the dwords at `+0x50` and `+0x54` to 0 |
| `+0x58` | `void*` |  | release function |

Static block `0x01F2EA70`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*[6]` |  | registry tree head, self-pointing when empty; root at `+0x18` (`0x01F2EA88`). The guarded initialiser, inlined in `0x00675460`, `0x00676450`, `0x00676A70`, `0x00676BD0` and `0x00677BA0`, sets all six, `0x01F2EA70` to `0x01F2EA98`, to `0x01F2EA70` (`0x006754F2`-`0x00675515` in `0x00675460`). The references and the accesses table find reads of the root only: `0x00676A70` (`0x00676B2C`) and the tree functions through `+0x18` (the six: `0x01F2EA70`, `0x01F2EA78`, `0x01F2EA80`, `0x01F2EA88`, `0x01F2EA90`, `0x01F2EA98`) |
| `+0x30` | `u64` |  | 2, the line-terminator length read by `0x00677030` |
| `+0x38` | `void*` |  | `0x00584740`, allocate 16-byte aligned |
| `+0x40` | `void*` |  | `0x00584730`, aligned free |

The file cache manager's other fields are on the
[file path resolution](../Game-Files-And-Data-Tables/file-path-resolution.md) page.

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

Imports, call sites of the allocation routines, and the boot blocks, in the executable.

| Fact | Value |
|---|---|
| Import symbols | 538, from 30 DLLs |
| Heap imports | 8, slots `0x008C2B40` to `0x008C2B78` |
| Direct `call [malloc]` / `call [free]` | 30 / 37 |
| `0x00584730` aligned free | 2,596 calls and 2 jumps (`jmp` at `0x0069ECD0`, `jbe` at `0x007A1229`), in 2,308 functions |
| `0x0017D260` aligned allocate | 281 calls and 2 jumps, in 226 functions |
| `0x00584740` 16-byte allocate | 45 calls, in 29 functions, and the cell `0x01F2EAA8` |
| `0x00210EC0` new | 257 calls and 1 jump, in 180 functions |
| `0x00210EB0` delete | 316 calls and 25 jumps, in 221 functions |
| `0x00809950` sized delete | 502 calls and 6 jumps, in 469 functions |
| `0x0085E730` `malloc` stub | 48 calls and 2 jumps |
| `0x0019C570` `_aligned_free` stub | 17 calls and 1 jump, in 4 functions |
| `0x001EDF00` EASTL allocator constructor | 583 calls, in 230 functions |
| `calloc` stub `0x00861FBC` | 30 calls, in 16 functions from `0x00880230` to `0x00893E80` |
| `realloc` / `_msize` | 5 / 1 direct calls |
| `_Xbad_alloc` | 23 calls, in 14 functions |
| Boot blocks | 11, `0x10120930` bytes (257.1 MiB) |
| Actor record size rows | 8 |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

The heap state lives in the C runtime. The game keeps the boot block pointers (`0x01FD49F0` to
`0x01FD4A40`, `0x01FD4A18`, `0x01FD4A20`, `0x01FD4A90`), the memory-log pointer `0x01F82E48`, the file-cache
budget `0x01F83448`, its flags `0x01F83440` and `0x01F83441` and manager `0x01F83438`, the registry head
`0x01F2EA70`, and each actor manager's block pointer, class counts and hook.

</details>

## Modding notes

- Hooking the import slots `0x008C2B40`, `0x008C2B48`, `0x008C2B60` and `0x008C2B70` catches every route on
  this page at once, including the arenas' boot blocks.
- To redirect only the game's own wrappers, patch `0x00210EC0`, `0x00210EB0`, `0x0017D260`, `0x00584740`
  and `0x00584730` together; the two EASTL vtables live in read-only data and the forwarder chains
  (`0x00809950` to `0x00210EB0` to `0x0019C590`) must be followed or hooked at their end.
- Release a block with the family that allocated it: aligned blocks through `0x00584730`, `new`
  blocks through `0x00210EB0`, standard-library blocks of 4 KiB or more only through `0x001A5A80` or its
  siblings, which recover the raw pointer.
- Never free an actor record; only the pool block is a block.
- A record kind larger than its row in `0x01E0C328` overruns the next record; the table has exactly
  eight rows, and a definition with more rows reads past it.
- The memory-log record is not a budget: writing to it changes nothing.
- The file cache's limit comes from physical memory at start-up; changing `0x01F83448` afterwards
  does not resize the entry table.

## Related

- [Resource arenas and relocation](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md): the fifteen arenas built on the boot blocks.
- [Start-up constants](../Engine-Core/startup-constants.md): the boot block table and the arena registrar.
- [File path resolution](../Game-Files-And-Data-Tables/file-path-resolution.md): the RAM file cache this page sizes.
- [Media decoder libraries](../Third-Party-Libraries/media-decoder-libraries.md): the movie player that owns the ring buffers.
- [Jump thunks](../Engine-Core/jump-thunks.md): the forwarders, including the `free` chain.
- [Game application](../Engine-Core/game-application.md): the init job that runs the boot routines.
