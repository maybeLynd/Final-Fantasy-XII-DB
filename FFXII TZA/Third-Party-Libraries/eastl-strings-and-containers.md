[Home](../../README.md) / [Third-party libraries](README.md) / EASTL strings and containers

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| EASTL strings and containers: the string, vector and tree layouts, the logging allocator and the static strings built at start-up | system | Third-party libraries | Library details | How the executable's EASTL code is laid out and behaves: the allocator_memory_log allocator and its vtable, the three-pointer string and the shared byte that strings built empty point at, vector growth, the red-black tree shared by every set and map, and the 64 start-up initialisers that build static EASTL strings and containers, most of them JsonBox's token strings. | 0x001EDF00, 0x00902720, 0x001EDF10, 0x001EDF80, 0x001EDFE0, 0x0016D690, 0x01F82E48, 0x001FF740, 0x02EBA2E0, 0x001E7D30, 0x0016D6D0, 0x0016D720, 0x0016D780, 0x0016D7E0, 0x0016D840, 0x0016DA60, 0x001A3380, 0x00200E60, 0x0015D610, 0x0015C560, 0x0015D2F0, 0x0015D230, 0x0015FFE0, 0x001A52A0, 0x001FC640 |

## What the player sees

Nothing directly. EASTL, Electronic Arts' container library, holds much of the game's text and many
of its lists, sets and maps, from JSON files read through JsonBox to sorted lookup tables. Knowing its layouts matters when reading any structure in the
executable: three consecutive pointers followed by an allocator are usually one string or one
vector, not four fields.

The screen-layout files are JSON text. The game reads a whole file into memory, and JsonBox turns it into these
containers: a map for each JSON object, a vector (a growable list) for each array and a string for each piece of text.

## How it works

### Identity

The image names the library in its own RTTI: `eastl::allocator_memory_log`¹ and
`eastl::allocator`². The allocator's constructor `0x001EDF00` writes the
`allocator_memory_log` vtable `0x00902720`. Containers pass one of five name strings to that
constructor: `EASTL basic_string`³, `EASTL vector`⁴, `EASTL set`⁵, `EASTL list`⁶ and `EASTL map`⁷. The constructor is called from
583 sites in 230 functions.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F480F8` |
| ² | `0x01F7E300` |
| ³ | `0x008F6600` |
| ⁴ | `0x008C5F58` |
| ⁵ | `0x008F3CB0` |
| ⁶ | `0x008F3CC0` |
| ⁷ | `0x008F4120` |

</details>

### The allocator

`0x001EDF00` stores the vtable and returns; the name argument is never kept. The vtable at `0x00902720`
has six slots, followed by 0 at `0x00902750`:

| Slot offset | Function | What it does |
|---|---|---|
| `+0x00` | `0x0016D680` | returns the object |
| `+0x08` | `0x001EDF10` | `_aligned_malloc(size, alignment)` |
| `+0x10` | `0x001EDF80` | `_aligned_malloc(size, 16)`; the allocation every container uses |
| `+0x18` | `0x001EDFE0` | `_aligned_free(p)` when `p` is not null; callers pass the size, which it ignores |
| `+0x20` | `0x0016D690` | returns the name `EASTL` (`0x01CDAE78`) |
| `+0x28` | `0x0016D6A0` | `ret 0`, an empty function at EASTL's `set_name` position |

Each of the three memory slots first creates a 32-byte record at `0x01F82E48` holding
`0x2000000`, `0x200000`, 0 and 0. Only those three functions refer to the record, and none of them
reads it, so no allocation is logged or attributed.

Each slot tests `0x01F82E48`¹ and, while it is null, takes `malloc(0x20)`². A block it gets receives `0x2000000` at `+0x00`, `0x200000` at `+0x04`, a
zero qword at `+0x10` and a zero dword at `+0x18`; the result is stored at `0x01F82E48` null or not³, so after a failed `malloc` the next call tries again.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EDF1A`, `0x001EDF86`, `0x001EDFE6` |
| ² | `0x001EDF2F`, `0x001EDF98`, `0x001EDFF8` |
| ³ | `0x001EDF56`, `0x001EDFBF`, `0x001EE01F` |

</details>

Then each slot leaves by a tail jump. Slot `+0x08` jumps to `_aligned_malloc`¹ with the size and the
caller's alignment², and slot `+0x10` jumps there with the size and 16³. Slot `+0x18`
jumps to `_aligned_free`⁴ for a non-null pointer⁵ and returns at once for null⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008C2B60` |
| ² | `0x001EDF6D` |
| ³ | `0x001EDFD3` |
| ⁴ | `0x008C2B70` |
| ⁵ | `0x001EE033` |
| ⁶ | `0x001EE029` |

</details>

### Strings

An `eastl::basic_string<char>` is `0x20` bytes: begin, end and capacity end pointers followed by an
allocator object (see Layouts). There is no inline buffer. Building a string from C text (`0x001FF740`
is one site):

1. measure the text; with `n` = length + 1,
2. when `n` is below 2, point end and capacity end at the shared byte `0x02EBA2E0` and `0x02EBA2E1`
   without allocating;
3. otherwise allocate `n` bytes through slot `+0x10` and set capacity end to the block plus `n`;
4. copy the text with `memmove`, set end just past the last character and write the terminator there.

A string built empty points at the shared byte. A string emptied after it held text keeps its block instead.

`0x0020A760` empties the shared event-slot name, which the pusher `0x0020AF10` fills, and the slot's own name, which the
setter `0x0020AC30` fills (both through `0x001A5760`, which grows the block with `0x001A52A0`): it writes a zero first byte
and sets end back to begin¹ and leaves capacity end where it was ([debug
menu](../Engine-Core/debug-menu.md)). Freeing is guarded by `capacity end - begin > 1` and a non-null
begin, so the shared byte is never freed.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0020A77D`-`0x0020A787`, `0x0020A7AE`-`0x0020A7B4` |

</details>

### Vectors

`0x001E7D30` inserts `n` copies of a 16-byte element. When the free capacity is too small it allocates
`max(size + n, size == 0 ? 1 : 2 × size)` elements through the vector's own allocator at `+0x18`,
copies the elements before the insertion point, writes the new ones, copies the rest and frees the
old block. A vector grown one element at a time therefore holds 1, 2, 4, 8 … elements.

`0x001E7D30(vector, position, n, value)` returns at once when `n` is 0¹, and grows only when `n` is above
the free count `(capEnd - end) / 16`². In place it loads the value before it moves any element³. When it grows, it first copies the elements before the position into the new block and then reads the
value through its pointer for each copy⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E7D63` |
| ² | `0x001E7D50`, `0x001E7D5A` |
| ³ | `0x001E7D69` |
| ⁴ | `0x001E7ED5`, `0x001E7EF6` |

</details>

When it grows, a new capacity of 0 allocates nothing¹. The old block is freed through slot `+0x18`
only when `begin` is not null². Then `begin` takes the new block³, `end`
the end of the copies⁴ and `capEnd` the address `block + newCapacity * 16`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E7EA4` |
| ² | `0x001E7F44`, `0x001E7F5F` |
| ³ | `0x001E7F72` |
| ⁴ | `0x001E7F7E` |
| ⁵ | `0x001E7F6B`, `0x001E7F7A` |

</details>

In place, with `k = (end - position) / 16` elements behind the position¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E7D73` |

</details>

- when `n < k`¹, it copies the last `n` elements past the end, moves `end` on by `n * 16` bytes
 ², shifts the other tail elements back from the last one (`0x001E7DC0` to `0x001E7DD2`) and writes
  `n` copies at the position³;
- otherwise it writes `n - k` copies past the end⁴, copies the `k` tail elements behind them
 ⁵, moves `end` on in two steps⁶ and writes the value over the `k` old
  places⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E7D7A` |
| ² | `0x001E7DAE` |
| ³ | `0x001E7DE1` |
| ⁴ | `0x001E7E09` |
| ⁵ | `0x001E7E38` |
| ⁶ | `0x001E7E1E`, `0x001E7E4F` |
| ⁷ | `0x001E7E60` |

</details>

### Sets and maps: the red-black tree

Every EASTL set and map in the game shares one balanced-tree runtime of six functions. A node starts
with right, left and parent pointers and a colour byte (red 0, black 1); the key and value follow at
`+0x20`.

- `0x0016D6D0` steps to the next node: down the right child and then left as far as possible, or up
  while the node is its parent's right child. It writes nothing. With a right child it returns the leftmost
  node below it (`0x0016D6E4` to `0x0016D6F0`). After the climb it returns the parent it reached, except that a node
  whose right link is that parent is returned itself¹.
- `0x0016D720` steps to the previous node. It first returns the anchor's right link when the node is the red anchor
  itself (its parent's parent is itself, `0x0016D727`-`0x0016D736`). With a left child it returns the rightmost node
  below it²; otherwise it climbs while the node is its parent's left child and returns the
  parent it reached³. It has no counterpart of the `0x0016D70C` test.
- `0x0016D780` and `0x0016D7E0` rotate left and right; only the erase calls them.
- `0x0016D780(node, root)` lifts the node's right child: the child's left subtree becomes the node's right
 ⁴, the child takes the node's parent⁵ and the node becomes the child's
  left child⁶.
- When the node is `root`, `0x0016D780` leaves its parent's links as they are and returns the child as the new
  root⁷. Otherwise the parent's matching link moves to the child⁸ and `root` is returned.
- `0x0016D7E0(node, root)` is the mirror image: it lifts the left child⁹, with the same
  root test¹⁰ and return value.
- `0x0016D840` inserts a node: it initialises the node's links and colour, hangs it on the chosen side
  of its parent, updates the anchor's leftmost, rightmost and root links, recolours, rotates inline
  (for example `0x0016D8C7` to `0x0016D912`, including the root update at the anchor's `+0x10`, and the
  mirror case), and paints the root black¹¹. It has 90 call sites in 56 functions.
- Its arguments are `(node, parent, anchor, side)`. The node gets null child links, `parent` as its parent and
  the colour red (`0x0016D842` to `0x0016D84D`). Side 0 hangs it as the parent's left child¹²; when the
  parent is the anchor the node also becomes the root, the leftmost (through that same left link) and the
  rightmost¹³, and when the
  parent was the leftmost the node takes its place¹⁴.
- Any other side hangs the node as the parent's right child¹⁵, and it replaces a parent that was the
  rightmost¹⁶. The fix-up loop runs while the node is not the root and its parent is red
 ¹⁷. The function returns the root¹⁸.
- `0x0016DA60` erases a node: it splices in the replacement, swaps the two nodes' colour bytes
  (`0x0016DBA9` to `0x0016DBB7`) and rebalances with the two rotations.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0016D70C`, `0x0016D70F` |
| ² | `0x0016D737`-`0x0016D75E` |
| ³ | `0x0016D75F`-`0x0016D77D` |
| ⁴ | `0x0016D787`, `0x0016D793` |
| ⁵ | `0x0016D79B` |
| ⁶ | `0x0016D7A7`, `0x0016D7AE` |
| ⁷ | `0x0016D79F`, `0x0016D7A4` |
| ⁸ | `0x0016D7BD`, `0x0016D7CD` |
| ⁹ | `0x0016D7E0`, `0x0016D807` |
| ¹⁰ | `0x0016D7FF` |
| ¹¹ | `0x0016DA4F` |
| ¹² | `0x0016D855` |
| ¹³ | `0x0016D85E`, `0x0016D878` |
| ¹⁴ | `0x0016D86A` |
| ¹⁵ | `0x0016D870` |
| ¹⁶ | `0x0016D878` |
| ¹⁷ | `0x0016D87B`, `0x0016D894`, `0x0016DA41` |
| ¹⁸ | `0x0016DA4B` |

</details>

The comparison that decides left or right is the caller's. `0x001A3380` is a typical map insert: it
walks from the root comparing an `int` key at node `+0x20`, allocates a `0x38`-byte node through the
container's allocator at `+0x30`, copies a 20-byte value to node `+0x20`, calls `0x0016D840` with the
anchor at container `+0x08`, and increments the count at `+0x28`.

`0x001A3380(map, result, value)` compares signed: a smaller key goes left, any other right (`0x001A33C0` to
`0x001A33D6`). After a left turn at the leftmost node it inserts at once¹. Otherwise it takes the last
node of the walk, or after a left turn that node's predecessor from `0x0016D720`². When that node's key
is not below the new key³, the key is present: it writes that node and 0 to the result and inserts
nothing⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A33EA` |
| ² | `0x001A33F3` |
| ³ | `0x001A33FE` |
| ⁴ | `0x001A34BD`, `0x001A34C0` |

</details>

On insert the side is 0 (left) when the parent is the anchor or the key is below the parent's key, else 1
(`0x001A3407` to `0x001A3412`, `0x001A3419` to `0x001A342D`). The value copy is skipped only when the block address
`block + 0x20` is 0¹. It writes the new node and 1 to the result² and returns the result³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A3448`, `0x001A3490` |
| ² | `0x001A346C`, `0x001A346F`, `0x001A34B4`, `0x001A34B7` |
| ³ | `0x001A34C9` |

</details>

### Static strings and containers built at start-up

64 entries of the start-up initialiser table build EASTL objects. Each constructs the allocator,
fills the object and registers its destructor with `atexit`¹. `0x0015D610` is typical: it
allocates 5 bytes for `null`, copies 4, terminates, and registers `0x008A70F0`. An initialiser for an
empty literal (`0x0015C560`, text `0x01CEB638`) takes the shared byte instead and copies 0 bytes. Two
more² build an empty string with no copy at all, and four build empty
containers (`0x0015D230` a vector, `0x001601C0` a list, `0x0015D260` and `0x0016A2C0` maps).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00808B90` |
| ² | `0x0015D2F0`, `0x0015DBB0` |

</details>

The vector initialiser `0x0015D230` constructs only the allocator at `0x01F832A0`, with the name `EASTL vector`¹, through `0x001EDF00`; it writes no begin, end or capacity and registers `0x008A6E90`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008C5F58` |
| ² | `0x0015D234`-`0x0015D252` |

</details>

At exit `0x008A6E90` runs `0x002001F0`, which frees what a JSON value holds, on each `0x10`-byte element from the begin
`0x01F83288` to the end `0x01F83290`. It then frees the vector's buffer, when there is one, through slot `+0x18` of the
allocator, with the size up to the capacity `0x01F83298`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008A6EA4`-`0x008A6EF4` |

</details>

`0x0015C560` builds the current cut name `0x01F81358`. It constructs the allocator twice, a stack temporary passed
the name `EASTL basic_string`, which `0x001EDF00` does not keep, and then the member `0x01F81370`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0015C576`, `0x0015C59B` |

</details>

The length is computed as
`esi - esi + 1`, always 1 (`0x0015C5A7` to `0x0015C5AB`), so the shared-byte branch is always taken (`0x0015C5B0`,
`0x0015C600` to `0x0015C60E`). `memmove` copies 0 bytes¹, `end` is set to the shared byte²,
the terminator 0 is written into the shared byte `0x02EBA2E0` itself³, and the routine tail-jumps to
`atexit` with `0x008A69F0`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0015C61E` |
| ² | `0x0015C624` |
| ³ | `0x0015C632` |
| ⁴ | `0x0015C63F` |

</details>

The 52 non-empty strings are four copies of the 13 strings a JSON writer and reader need: the escapes
`\"`, `\\`, `\/`, `\b`, `\f`, `\n`, `\r`, `\t`, `\u`, the words `true`, `false`, `null` and the hex
digits `0123456789ABCDEFabcdef`. They belong to JsonBox, which the image names in its RTTI
(`JsonBox::Indenter`, `JsonBox::IndentCanceller`, `JsonBox::SolidusEscaper`).
The four copies of `\t` are built by `0x0015D9D0`, `0x0015E780`, `0x0015F3B0` and `0x0015FFE0`; the last
allocates 3 bytes, copies the two characters from `0x009047BC` into the static string at `0x01FD3FB8`
and registers `0x008A8050`.

### Code instantiated per element type

The compiler emits the string, vector and tree operations once for each element type, so the same
operation appears many times with different element sizes. 55 such bodies are listed in
[`eastl-strings-and-containers-template-instances.tsv`](eastl-strings-and-containers-template-instances.tsv) with the operation and the element or node
size of each; the other 76 are on
[object construction and destruction](../Compiler-And-C-Runtime/object-construction-and-destruction.md).

- `0x001A52A0` appends a character range to a string. When the result does not fit, the new capacity
  is 8 while the old capacity is below 9, otherwise twice the old one, and never less than the
  length needed; it then copies both parts into the new block and frees the old one.
- `0x001A52A0(string, first, last)` returns the string at once for an empty range¹. The capacity is
  `capEnd - begin - 1` and the result fits when `size + n <= capacity`, in 32 bits (`0x001A52BB` to `0x001A52D5`).
  In place it copies all but the first character to `end + 1`², writes the terminator at `end + n`
 ³, then the first character at the old end⁴, and moves `end` on by `n`⁵.
- When it grows, it allocates `newCapacity + 1` bytes⁶, writes the terminator
 ⁷ and frees the old block through slot `+0x18` only when `capEnd - begin > 1` and `begin` is not
  null⁸. `capEnd` becomes `block + newCapacity + 1`⁹; both paths
  return the string¹⁰.
- `0x001FC640` is a map's `operator[]` with a `u32` key at node `+0x20`: it walks from the root
  `+0x18`, and when the key is missing it inserts a default value, an empty vector whose allocator
  is passed the name `EASTL vector`, through `0x001FD310`.
- `0x001FC640` keeps the first node whose key is not below the key, comparing unsigned (`0x001FC674` to
  `0x001FC689`); a key equal to that node's key skips the insert¹¹. For a missing key it builds the
  pair through `0x001FBFC0`¹², and after `0x001FD310`¹³ frees each temporary vector's block
  through slot `+0x18` when its `begin` is not null¹⁴.
- On both paths `0x001FC640` returns the address of the node's value, node `+0x28`¹⁵.
- `0x001FBFC0(new, source)` copies a vector of 4-byte elements: it copies the allocator `+0x18` through `0x001EDF00`,
  takes a block for the source's count from slot `+0x10` of that allocator, or no block for a count of 0, sets begin,
  end and capacity, copies the bytes with `memmove`¹⁶ and moves the end past them¹⁷.
- `0x001FD310(map, out, hint, pair)` inserts with a position hint. When the hint is the last node or the end, the map is
  not empty and the last key is below the new key, it links a new node after the last one¹⁸.
  - When the new key lies between the hint's key and the next node's key¹⁹, it links a new node before the
    next one if the hint's first link is not null, and otherwise calls `0x001FD6C0`²⁰. The keys
    compare unsigned.
- A new node is `0x48` bytes from slot `+0x10` of the allocator at map `+0x30`; the key goes to its `+0x20` and
  `0x001FBFC0` copies the vector to its `+0x28`. `0x0016D840` links it, the count `+0x28` rises by 1 and the node goes out
  through `out`. Every other case goes through the general insert `0x001FD190`²¹.
- `0x001FD190(map, result, pair)` walks from the root with unsigned compares. When the key is present it writes that
  node and 0 to the result and inserts nothing, so the vector there stays as it is²². Otherwise it links a new node the same way and writes that node and 1
 ²³. `0x001FD310` hands on only the node.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A52B5` |
| ² | `0x001A53B1` |
| ³ | `0x001A53BD` |
| ⁴ | `0x001A53CE` |
| ⁵ | `0x001A53D3` |
| ⁶ | `0x001A5304`, `0x001A530F` |
| ⁷ | `0x001A5346` |
| ⁸ | `0x001A5353`, `0x001A535C`, `0x001A536D` |
| ⁹ | `0x001A537F` |
| ¹⁰ | `0x001A5383`, `0x001A53D0` |
| ¹¹ | `0x001FC695` |
| ¹² | `0x001FC6CF` |
| ¹³ | `0x001FC701` |
| ¹⁴ | `0x001FC713`, `0x001FC72E`, `0x001FC737`, `0x001FC752` |
| ¹⁵ | `0x001FC756` |
| ¹⁶ | `0x008C2A40` |
| ¹⁷ | `0x001FBFD5`-`0x001FC048` |
| ¹⁸ | `0x001FD3F4`-`0x001FD469` |
| ¹⁹ | `0x0016D6D0` |
| ²⁰ | `0x001FD357`-`0x001FD3EF` |
| ²¹ | `0x001FD46B`-`0x001FD487` |
| ²² | `0x001FD27D`-`0x001FD280`, `0x001FD2EE`-`0x001FD2F1` |
| ²³ | `0x001FD20C`-`0x001FD274`, `0x001FD282`-`0x001FD2E8` |

</details>

The string bodies follow the rules under Strings: `0x001B38B0` and `0x001A4BF0` take the shared byte
`0x02EBA2E0` when the length plus one is below 2.

### Columns of eastl-strings-and-containers-template-instances.tsv

| Column | Holds |
|---|---|
| `evidence` | the instructions that show the body is the operation in `operation`: calls through the container allocator's vtable (slot `+0x10` allocates, slot `+0x18` frees), construction of the allocator through `0x001EDF00`, the shared empty byte `0x02EBA2E0`, the growth rule of a string or vector, or the other container bodies it calls, with their addresses |

### JsonBox values

JsonBox stores parsed JSON in EASTL containers. Its reader `0x00200E60` builds objects as EASTL maps, arrays as
EASTL vectors and strings as EASTL strings (the names it passes to `0x001EDF00` at `0x002011C3`, `0x00201234` and
`0x0020130A` are not kept), and its object
reader `0x00201C40` carries JsonBox's message `Expected '"', got '`¹. `0x00200BF0` reads a
whole file into a stream and hands it to `0x00200E60`; the screen-layout files are read this way.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00905008` |

</details>

`0x00200E60(value, stream)` first reads two characters and returns when either is 0; otherwise it puts both back¹. It then reads one character at a time while the stream's state is 0. `"` starts a string, `{`
an object and `[` an array²; `-` or a digit starts a number, which `0x00201890` reads after the
character is put back³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00200E88`-`0x00200EC8` |
| ² | `0x00200F04`-`0x00200F19` |
| ³ | `0x00200FC1`-`0x00200FD8`, `0x00201191`-`0x002011A0` |

</details>

A matched `null` empties the value¹ and sets its type dword to 6 with a null pointer²; `true` and `false` go to `0x00202740(value, 1)` and `0x00202740(value, 0)`³, which makes the value type 5 and stores the 1 or 0 in its one-byte block. A value of type 5
keeps its block; any other is emptied first and gets a new one, or a null pointer when there is no memory⁴. Any other character, and a literal that stops matching part way, is
passed over and the loop reads on.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002001F0` |
| ² | `0x00201159`-`0x0020116A` |
| ³ | `0x00201173`-`0x00201187` |
| ⁴ | `0x0020274A`-`0x00202759`, `0x00202766`-`0x00202792` |

</details>

For an array it gives the value an empty vector through `0x002026D0` and reads the elements with
`0x00201720(stream, vector)`, the vector being the qword at the value's `+0x08`¹. For an object
it gives the value an empty map through `0x002028B0` and reads the members with `0x00201C40(stream, map)`, the map taken
the same way².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002011AA`-`0x0020121F` |
| ² | `0x00201229`-`0x002012F5` |

</details>

`0x002028B0(value, map)` makes the value a copy of the given map. A value of type 3 keeps its map object, whose nodes
are freed and replaced by copies of the given map's¹; when the given map is that
same object, nothing changes². Any other value is emptied with `0x002001F0`, gets type 3 and a
new `0x38`-byte map from `0x00210EC0`, copied by `0x001FE5E0`, or a null pointer when there is no memory³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FEA20`, `0x002028CF`-`0x002028D8` |
| ² | `0x001FEA30`-`0x001FEA33` |
| ³ | `0x002028DF`-`0x00202910` |

</details>

`0x002026D0(value, vector)` does the same with a vector and type 4. A value of type 4 keeps its vector object, which
`0x001FEAE0` makes equal to the given one¹. Any other value is emptied with `0x002001F0`, gets type
4 and a new `0x20`-byte vector from `0x00210EC0`, copied by `0x001C3600`, or a null pointer when there is no memory².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002026EA`-`0x002026F3` |
| ² | `0x002026FA`-`0x00202725` |

</details>

`0x001FEAE0(target, source)` does nothing when both are the same vector. When the source has more values than the
target's buffer has room for, it copies them into a new buffer¹, empties every old value with `0x002001F0`,
frees the old buffer when there is one, and stores the new buffer and its capacity end².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FE0E0` |
| ² | `0x001FEB02`-`0x001FEB93` |

</details>

Otherwise it copies over the values that are there¹, and then either adds the missing ones behind them² or empties the surplus ones³. In both cases it sets the end by the source's count⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FE320` |
| ² | `0x001C3590` |
| ³ | `0x001FEB99`-`0x001FEC02` |
| ⁴ | `0x001FEC04`-`0x001FEC0D` |

</details>

`0x001FE320(first, last, target)` empties each target value with `0x002001F0`, copies the type and makes a new block with
a copy of the content, or a null pointer when there is no memory. A type outside 0 to 5 becomes 6 with a null pointer.
A value that is its own source is left alone¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FE360`-`0x001FE48B` |

</details>

`0x00201720` reads until a `]` or the end of the stream. It passes over tab, line feed, carriage return and space and
puts any other character back¹. It then adds a value to the vector, with `0x001FE6B0` or, when
the vector is full, `0x001FFF00`, sets its type to 7 and has `0x00200E60` read it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00201750`-`0x0020179A` |
| ² | `0x002017A0`-`0x0020180D` |

</details>

A value whose type is still 7 after that is taken out of the vector again¹. `0x00201720` then
reads on to the next `,`, after which it looks for another element, or to the `]` that ends the array².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00201812`-`0x00201825` |
| ² | `0x0020182B`-`0x00201870` |

</details>

For a string `0x00200E60` builds an empty string. A value whose type dword is already 0 has the string assigned to the
one at its `+0x08` through `0x001A5760`; any other value is emptied, gets type 0 and a new `0x20`-byte string from
`0x00210EC0`, or a null pointer when that fails¹. `0x00201EB0(stream, string)`, the string being
the qword at the value's `+0x08`, then reads the text².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002012FF`-`0x00201404` |
| ² | `0x00201432`-`0x00201439` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

Eastl::basic_string&lt;char&gt;   `0x20` bytes:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | begin | first character |
| `+0x08` | `void*` | end | the terminator; length = end - begin |
| `+0x10` | `void*` | capacityEnd | one past the block; `0x02EBA2E1` for a string built empty |
| `+0x18` | `void*` | allocator | the allocator object itself (its vtable pointer) |

Eastl::vector&lt;T&gt;:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | begin |  |
| `+0x08` | `void*` | end | size = (end - begin) / sizeof(T) |
| `+0x10` | `void*` | capacityEnd |  |
| `+0x18` | `void*` | allocator | the allocator object itself |

Tree node (set and map elements):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | right |  |
| `+0x08` | `void*` | left |  |
| `+0x10` | `void*` | parent |  |
| `+0x18` | `u8` | colour | 0 red, 1 black |
| `+0x20` | `...` | value | key first; node size is `0x20` plus the value |

Map container, as `0x001A3380` uses it:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x08` | `node` | anchor | its `+0x00` rightmost, `+0x08` leftmost, `+0x10` root |
| `+0x28` | `u32` | count |  |
| `+0x30` | `void*` | allocator | the allocator object itself |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| start-up initialisers in the executable's C++ table | 1,172 |
| initialisers that build EASTL objects | 64 |
| strings copied from a literal | 58: 52 non-empty, 6 empty |
| strings built empty without a copy | 2 |
| containers built empty | 4: 2 maps, 1 vector, 1 list |
| distinct non-empty literals | 13, each copied 4 times |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

### The escapes of the JSON string writer

`0x002002E0(out, text)`, from `0x001FEE80`¹ and `0x001FF210`², writes a string for JSON output.
For each character it appends the matching escape from one copy of the static strings, read through the string's
`begin` and `end`: `"`³, `\`⁴, `0x08`⁵, `0x0C`⁶, `0x0A`⁷, `0x0D`⁸ and `0x09`⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FEF70` |
| ² | `0x001FF30C` |
| ³ | `0x002003C5` |
| ⁴ | `0x00200440` |
| ⁵ | `0x002004BD` |
| ⁶ | `0x0020053A` |
| ⁷ | `0x002005B7` |
| ⁸ | `0x00200633` |
| ⁹ | `0x002006AC` |

</details>

Each string is a `basic_string` (Layouts) with its own initialiser and destructor:

1. one 16-byte store zeroes `begin` and `end`;
2. both take the two-byte buffer, from the allocator or the shared byte `0x02EBA2E0`, and `end` moves past the two
   characters;
3. the `atexit` destructor reads `begin` and `capacityEnd` to free the buffer.

All are 0 in the file (the zero-filled tail of `.data`).

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F83090` | `void*` | 0 | `\n` `begin` (text `0x009047B4`) | `0x0015D520` (`0x0015D553`, `0x0015D597`, `0x0015D5C5`) | `0x002002E0` (`0x002005FC`); `0x008A70A0` (`0x008A70B7`) |
| `0x01F83098` | `void*` | 0 | `\n` `end` | `0x0015D520` (`0x0015D553`, `0x0015D59E`, `0x0015D5CC`, `0x0015D5F0`) | `0x002002E0` (`0x002005F5`) |
| `0x01F830B0` | `void*` | 0 | `\t` `begin` (text `0x009047BC`) | `0x0015D9D0` (`0x0015DA03`, `0x0015DA47`, `0x0015DA75`) | `0x002002E0` (`0x002006F1`); `0x008A7230` (`0x008A7247`) |
| `0x01F830B8` | `void*` | 0 | `\t` `end` | `0x0015D9D0` (`0x0015DA03`, `0x0015DA4E`, `0x0015DA7C`, `0x0015DAA0`) | `0x002002E0` (`0x002006EA`) |
| `0x01F83110` | `void*` | 0 | `\\` `begin` (text `0x009047A4`) | `0x0015D7F0` (`0x0015D823`, `0x0015D867`, `0x0015D895`) | `0x002002E0` (`0x00200485`); `0x008A7190` (`0x008A71A7`) |
| `0x01F83118` | `void*` | 0 | `\\` `end` | `0x0015D7F0` (`0x0015D823`, `0x0015D86E`, `0x0015D89C`, `0x0015D8C0`) | `0x002002E0` (`0x0020047E`) |
| `0x01F831B0` | `void*` | 0 | `\f` `begin` (text `0x009047B0`) | `0x0015D430` (`0x0015D463`, `0x0015D4A7`, `0x0015D4D5`) | `0x002002E0` (`0x0020057F`); `0x008A7050` (`0x008A7067`) |
| `0x01F831B8` | `void*` | 0 | `\f` `end` | `0x0015D430` (`0x0015D463`, `0x0015D4AE`, `0x0015D4DC`, `0x0015D500`) | `0x002002E0` (`0x00200578`) |
| `0x01F831D0` | `void*` | 0 | `\r` `begin` (text `0x009047B8`) | `0x0015D050` (`0x0015D083`, `0x0015D0C7`, `0x0015D0F5`) | `0x002002E0` (`0x00200677`); `0x008A6DF0` (`0x008A6E07`) |
| `0x01F831D8` | `void*` | 0 | `\r` `end` | `0x0015D050` (`0x0015D083`, `0x0015D0CE`, `0x0015D0FC`, `0x0015D120`) | `0x002002E0` (`0x00200670`) |
| `0x01F83210` | `void*` | 0 | `\"` `begin` (text `0x009047A0`) | `0x0015D700` (`0x0015D733`, `0x0015D777`, `0x0015D7A5`) | `0x002002E0` (`0x00200408`); `0x008A7140` (`0x008A7157`) |
| `0x01F83218` | `void*` | 0 | `\"` `end` | `0x0015D700` (`0x0015D733`, `0x0015D77E`, `0x0015D7AC`, `0x0015D7D0`) | `0x002002E0` (`0x00200401`) |
| `0x01F83230` | `void*` | 0 | `\b` `begin` (text `0x009047AC`) | `0x0015CE70` (`0x0015CEA3`, `0x0015CEE7`, `0x0015CF15`) | `0x002002E0` (`0x00200502`); `0x008A6D50` (`0x008A6D67`) |
| `0x01F83238` | `void*` | 0 | `\b` `end` | `0x0015CE70` (`0x0015CEA3`, `0x0015CEEE`, `0x0015CF1C`, `0x0015CF40`) | `0x002002E0` (`0x002004FB`) |

No other instruction reaches these globals: no other RIP-relative, image-base-relative or 32-bit offset reference
names them. The addresses taken near them are the strings' `allocator` fields, which `0x001EDF00` fills with 8 bytes
and the destructors call through, and the objects at `0x01F83070` and `0x01F83080`¹, whose code
reaches only their `+0x00` and `+0x08`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FBD80`, `0x001FBE50` |
| ² | `0x001FB840`, `0x001FB810` |

</details>

### How every static string is filled

Every static string is filled in the same steps as the escapes above. `0x0015D610`, which builds `null` from
`0x00904780`, shows each store:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x0015D62E` sets `capacityEnd` to 0, and `0x0015D643` zeroes `begin` and `end` with one 16-byte store. |   |
| 2 | With a block from the allocator, `0x0015D687`, `0x0015D68E` and `0x0015D69E` set `begin` and `end` to the block and `capacityEnd` to the block plus 5. When the length plus one is below 2, `0x0015D6B5`, `0x0015D6BC` and `0x0015D6C3` set them to `0x02EBA2E0`, `0x02EBA2E0` and `0x02EBA2E1` instead. |   |
| 3 | After the copy, `0x0015D6E0` moves `end` past the four characters and `0x0015D6EE` writes the terminator. |   |
| 4 | At exit, `0x008A70F0` reads `capacityEnd` and `begin` and frees the block through the allocator's slot `+0x18` when it is longer than one byte. | `0x008A70FD`<br>`0x008A7107` |

### Who reads the token strings

The 52 token strings are four copies of the same 13: copy 1 from `0x01F83090` to `0x01F83230` (around the empty string `0x01F83130`), copies 2 to 4 at
`0x01FD3C58` to `0x01FD4118`. While the game runs, only copy 1 and one string of copy 4 are read:

- the escapes of copy 1, by `0x002002E0` (above);
- `null`: the value writer `0x001FF210` builds a string value from its `begin`¹ and `end`
 ², and the value reader `0x00200E60` matches its four letters against the input³;
- `true` and `false`: `0x00200E60` matches them letter by letter (`true` at `0x00200FDE`, `0x00201005`, `0x00201038`,
  `0x0020106B`; `false` at `0x00201084`, `0x002010AB`, `0x002010DE`, `0x00201111`, `0x00201144`);
- for a boolean value, `0x001FF210` passes the address of `true` or `false` (`0x001FF41E`, `0x001FF425`, chosen at
  `0x001FF42F`) to `0x001FE820`, which copies its `begin`⁴ and `end`⁵ into a string value.
  - `0x001FE820(value, source)` sets the value's type dword `+0x00` to 0, takes a `0x20`-byte string from `0x00210EC0`,
    zeroes its three pointers, copies the source's allocator `+0x18` through `0x001EDF00` and assigns the text through
    `0x001A4BF0`. The string, or null when the allocation fails, goes to the value's `+0x08`⁶;
- `0123456789ABCDEFabcdef`⁷: `0x00200E60` starts a number on a character from entry 0 to entry 9
 ⁸, the number reader `0x00201890` tests for a leading `0`⁹, and the string reader
  `0x00201EB0` accepts a `\u` digit in entries 0 to 9, 10 to 15 or 16 to 21¹⁰;
- `\/` of copy 4¹¹, by JsonBox's `SolidusEscaper` `0x002165B0`
  ([Third-party libraries](third-party-libraries.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FF491` |
| ² | `0x001FF48A` |
| ³ | `0x00200F1F`, `0x00200F42`, `0x00200F75`, `0x00200FA8` |
| ⁴ | `0x001FE879` |
| ⁵ | `0x001FE875` |
| ⁶ | `0x001FE846`-`0x001FE889` |
| ⁷ | `0x01F830F0` |
| ⁸ | `0x00200FCA` |
| ⁹ | `0x0020197F` |
| ¹⁰ | `0x00202281` |
| ¹¹ | `0x01FD4058` |

</details>

Copy 4's `\r` sits at `0x01FD40D8`, with its end at `0x01FD40E0` and its capacity end at `0x01FD40E8`. `0x001600D0` builds
it, setting the capacity end to 0¹ and then to the end of its block² or, for an empty
string, `0x02EBA2E1`³; its exit routine `0x008A80A0` reads it⁴ before it frees the block.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001600EE` |
| ² | `0x0016015E` |
| ³ | `0x00160183` |
| ⁴ | `0x008A80AD` |

</details>

`\u` and `\/` of copy 1, and every other string of copies 2 to 4, are read only by their own destructors.

### The empty string value and the empty map

`0x0015D2F0` builds `0x01F83130` without a copy: `begin` and `end` take the shared byte `0x02EBA2E0`¹ and `capacityEnd` takes `0x02EBA2E1`². `0x00200BA0` returns its address for every value whose
type tag is not 0, the string tag. Its two callers read it: `0x001C3760` its `begin` (`0x001C38FF`, after the call at
`0x001C38FA`), and `0x001C6E20` its `end` and `begin` (`0x001C6F68`, `0x001C6F6C`, after the call at `0x001C6F47`). The
destructor `0x008A6FB0` reads `capacityEnd` and `begin`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0015D30E`, `0x0015D31C` |
| ² | `0x0015D32A` |

</details>

`0x0015D260` builds an empty map at `0x01F83250` with an allocator passed the name `EASTL map`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008F4120` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | the anchor's right and left links point at the anchor `0x01F83258`; | `0x0015D2C1`, `0x0015D2C8` |
| 2 | the root is 0, the anchor's colour byte is 0 and the count is 0. | `0x0015D2AF`<br>`0x0015D2CF`<br>`0x0015D2D6` |

Only `0x0015D260` and the destructor `0x008A6F10` refer to the map, so it stays empty. `0x008A6F10` reads the root¹ and returns at `0x008A6F2E` because it is 0. Its loop would free `0x50`-byte nodes², each
with a string key at `+0x20` and a value at `+0x40` that it passes to `0x002001F0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008A6F24` |
| ² | `0x008A6F75` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| each row of [`eastl-strings-and-containers-state.tsv`](eastl-strings-and-containers-state.tsv): the 138 string fields that no table above lists and the five written fields of the empty map | `void*`; the map's colour `u8` and count `u32` | 0 (zero-filled tail of `.data`) | one field of a static string (its object, literal and copy) or of the empty map | the initialiser, at the sites in `set_by` | the readers above and the destructors (`read_by`); `-` for the 45 fields that no code reads: 41 `end` pointers and the map's two anchor links, colour byte and count |

</details>

## Modding notes

- Never free or write through a string whose capacity end is `0x02EBA2E1`: that is the shared empty
  byte a string built empty points at. A string emptied after it held text keeps its block¹.
- Every non-empty string owns a heap block; there is no short-string storage to overflow into.
- Replacing the allocator vtable's slots `+0x10` and `+0x18` redirects every EASTL allocation. The
  container names are not passed through, so a hook cannot tell containers apart by name.
- A tree node's payload starts at `+0x20` whatever the container; the key is its first field.
- Changing one of JsonBox's static token strings changes only one of its four copies.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0020A760` |

</details>

## Related

- [Screen layouts](../Menus-And-HUD/screen-layouts.md): JSON files parsed through `0x00200BF0` into JsonBox
  values.
- [`eastl-strings-and-containers-string-static-initialisers.tsv`](eastl-strings-and-containers-string-static-initialisers.tsv),
  [`eastl-strings-and-containers-basicstring-variant-initialisers.tsv`](eastl-strings-and-containers-basicstring-variant-initialisers.tsv) and
  [`eastl-strings-and-containers-container-static-initialisers.tsv`](eastl-strings-and-containers-container-static-initialisers.tsv): 62 of the 64
  start-up initialisers.
  - The other two, `0x0015C560`, which builds the cut name, and `0x0015FFE0`, which builds the fourth copy of `\t`,
    are described under "Static strings and containers built at start-up" above.
- [`eastl-strings-and-containers-ordered-container-runtime.tsv`](eastl-strings-and-containers-ordered-container-runtime.tsv) and
  [`eastl-strings-and-containers-ordered-container-runtime-callers.tsv`](eastl-strings-and-containers-ordered-container-runtime-callers.tsv): the tree runtime and its
  callers.
- [`eastl-strings-and-containers-template-instances.tsv`](eastl-strings-and-containers-template-instances.tsv): container code instantiated per element
  type.
- [Object construction and destruction](../Compiler-And-C-Runtime/object-construction-and-destruction.md):
  the other per-type container bodies and the record-pool template they build.

### Columns of eastl-strings-and-containers-ordered-container-runtime.tsv

One row per function, 6 rows in address order.

| Column | Holds |
|---|---|
| `entry` | one of the six tree functions: the next-node step `0x0016D6D0`, the previous-node step `0x0016D720`, the rotations `0x0016D780` and `0x0016D7E0`, the insert `0x0016D840` and the erase `0x0016DA60` |

### Columns of eastl-strings-and-containers-ordered-container-runtime-callers.tsv

| Column | Holds |
|---|---|
| `member_signature` | which of the six tree functions the caller calls directly, joined by `+`: `inc` the next-node step `0x0016D6D0`, `dec` the previous-node step `0x0016D720`, `rotL` and `rotR` the rotations `0x0016D780` and `0x0016D7E0`, `ins` the insert `0x0016D840`, `era` the erase `0x0016DA60`. Six signatures occur across the 99 rows: `inc+era` 30, `dec+ins` 24, `inc+ins` 16, `ins` 16, `inc` 12 and `rotL+rotR` 1, the erase `0x0016DA60` itself; no caller uses more than two of the six |

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 5 calls with 2 other topics</summary>

**Engine core** (explained on [text drawing](../Menus-And-HUD/text-drawing.md), [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x001FBD80`](../Graphics/effect-drawing.md) (on effect drawing) | calls | [`0x001A1470`](../Graphics/gi-render-commands.md) (on gi render commands) |
| [`0x001FBD80`](../Graphics/effect-drawing.md) (on effect drawing) | is called by | [`0x0022B8C0`](../Graphics/graphics-thread-handshake.md) (on graphics thread handshake) |
| [`0x001FBE50`](../Graphics/gi-render-commands.md) (on gi render commands) | calls | [`0x001A1470`](../Graphics/gi-render-commands.md) (on gi render commands) |
| [`0x001FBE50`](../Graphics/gi-render-commands.md) (on gi render commands) | is called by | [`0x0022B8C0`](../Graphics/graphics-thread-handshake.md) (on graphics thread handshake) |

**Story, events and hunts** (explained on [debug menu](../Engine-Core/debug-menu.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0020AC30`](../Engine-Core/debug-menu.md) (on debug menu) | calls | [`0x0020A800`](../Engine-Core/debug-menu.md) (on debug menu) |

</details>
