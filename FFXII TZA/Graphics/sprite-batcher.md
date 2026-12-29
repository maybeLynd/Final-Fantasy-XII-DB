[Home](../../README.md) / [Graphics](README.md) / Sprite batcher

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Sprite batcher: the 2D vertex batcher, its register mirror and the menu quad emitters | system | Graphics | Render pipeline | How menu sprites, coloured rectangles and soft-edged windows are drawn: the 0x4300-byte batcher kept at 0x01F811E8 with its 64 vertex batches, its menu texture registries and its mirror of the GS registers, the two flushes that turn batches into DynGeo drawing objects, and the quad emitters that write each sprite twice, as a GS packet and as batcher vertices. | 0x01F811E8, 0x001B1C00, 0x001B1BA0, 0x001ADD30, 0x001B06D0, 0x001B0A20, 0x001B0CE0, 0x001B22F0, 0x001B2410, 0x001B03D0, 0x001B0190, 0x001B0100, 0x001B1910, 0x001B1440, 0x001B1C10, 0x00181460, 0x002DAF30, 0x002DD1E0, 0x00248EB0, 0x00248E10, 0x002DD350, 0x002DD4C0, 0x002DD420, 0x0215E6D0, 0x002D9DB0, 0x002DA2D0, 0x002DA7C0, 0x002DAC70, 0x002DBDD0, 0x002DC7F0, 0x002DD090, 0x00392A10 |

## What the player sees

Menu pictures, icons, gauges, coloured panels and the soft-edged dark windows behind menu text are flat
quads. Each is still written as a PlayStation 2 GS packet, as the original game drew it, and at the same
time as vertices in a batcher that the PC renderer draws. What appears on screen comes from the batcher.

## How it works

### The batcher object

The installer `0x0017D4C0` calls `0x001B1BA0`, which allocates 0x4300 bytes¹, builds them with
`0x001ADD30` and stores the object at `0x01F811E8`; `0x001B1C00` returns it. `0x001B1BA0` does this only while
`0x01F811E8` is null², and a failed allocation stores null there³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00210EC0` |
| ² | `0x001B1BC9` |
| ³ | `0x001B1BDD`, `0x001B1BEA` |

</details>

The object holds two texture registries, 64 vertex batches at `+0x2328` (`0x58` bytes each, built by
`0x001ADD30` through the vector constructor), the current batch index `+0x3928` (-1 when empty), and from
`+0x3930` a block of drawing state that mirrors the GS registers. The UI layout values bound from
`UISize.json` also live in this object, from `+0x3B00` ([screen layouts](../Menus-And-HUD/screen-layouts.md)).

`0x001ADD30` builds the other members too¹: an empty vector at `+0x00`; five empty trees, at
`+0x20`, `+0x2200`, `+0x2278`, `+0x22B8` and `+0x22F0`; `0x00633040` on `+0x60`; an empty string at `+0x2118`, whose
first two pointers are the shared empty buffer `0x02EBA2E0` and whose third is `0x02EBA2E1`;
`0x001ADBA0(+0x2140, 0x100, 0)`; and `0x001FB360` on `+0x2238`. It stores -1 at `+0x3928` and the float 1.6 at `+0x3AFC`², and zeroes `+0x58`, `+0x2108`, `+0x2110`, `+0x2138`, `+0x22B0` and the 20 bytes from
`+0x3AE8`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001ADD4B`-`0x001ADFF6` |
| ² | `0x001ADFD2`-`0x001ADFDC` |

</details>

`0x00633040` makes an empty `0xA0`-byte PhyreEngine cluster ([PhyreEngine asset
files](../PhyreEngine/phyre-asset-files.md)). `0x001ADBA0` makes a vector of 256 empty records of `0x40`
bytes at `+0x2140`, a tree with the address of each at `+0x2160`, an empty tree at `+0x2198` and a lock at `+0x21D0`.
It keeps its third argument in the byte `+0x21F8` and creates the lock only when that is not 0, so not here¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001ADC53`-`0x001ADD02` |

</details>

`0x001FB360(object)` stores 0 in the object's first qword and makes an empty EASTL map at `+0x08`: both links of the
anchor `+0x10` point at the anchor, the root `+0x20`, the byte `+0x28` and the count `+0x30` are 0, and the allocator
at `+0x38` gets its vtable `0x00902720`¹. It answers the object.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FB37D`-`0x001FB3CF` |

</details>

The batches come from `0x00808FE4(+0x2328, 0x58, 64, 0x001AE010, 0x001AE450)`¹, which runs the
constructor `0x001AE010` on each of the 64. `0x001AE450` is a batch's destructor: it frees the buffer of the vector at
`+0x38` when there is one². `0x001ADD30` answers the object³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001ADFAC`-`0x001ADFCD` |
| ² | `0x001AE460`-`0x001AE49D` |
| ³ | `0x001ADFFC` |

</details>

Each batch is built by `0x001AE010`: it clears the vector at `+0x38` and reserves 1,024 entries of
`0x30` bytes in it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B1A20` |

</details>

### Menu textures

There are two registries, both keyed by a name hash:

- `0x001B1440(batcher, name)` builds `./GameData/D3D11/ArtData/menu/<name>.dds.phyre` (`%s%s%s` with the
  strings at `0x008F74C0` and `0x008F6748`), lower-cases A to Z and hashes it with `0x00674A00` (start `0x1505`,
  times 33 plus each byte sign-extended (`movsx`), `& 0x7FFFFFFF`).
- `0x001B1C10(name)` registers a menu texture: it hashes the lower-cased path and, when the tree at `+0x28` lacks
  the hash, finds the loaded asset of that path¹ and stores its first
  object whose class descriptor is `PTexture2D`².
- Indexed pictures from TIM2 files are registered by name in the tree at `+0x2208`, each with a table of
  palettes ([TIM2 images](../Game-Files-And-Data-Tables/tim2-images.md)). `0x001B11D0` returns a
  registered picture's texture; `0x001FB720(table, index, half)` finds the palette with key `half + index × 2`.
  - `0x001B11D0` takes the hash `0x001B1440` gives for its arguments as the key, answers 0 when the tree has no entry with
    that key, and otherwise jumps to `0x006B5C60` with the entry's value `+0x28`, so the texture is what that call
    answers³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0019CE20`, `0x0019CA80` |
| ² | `0x02CBB900` |
| ³ | `0x001B11D9`-`0x001B122C` |

</details>

- A third tree at `+0x2278` maps names to strings. `0x001B1240(batcher, n)` looks up `shape<n>` and
  returns the string at the entry's `+0x40`, or null; `0x001814F0(n)` wraps it for `0x002A3600`, which
  copies the string into the buffer that `0x0209C518 + 0x20 × i` points to. `0x002A3600(i, n)` copies up to and with the
  string's closing 0 byte, and does nothing when that buffer pointer is null or `0x001814F0(n)` answers null
 ¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002A3619`-`0x002A363F` |

</details>

### Batches

A batch holds one texture, one clamp region and a vector of 0x30-byte vertices (the `DynGeoVertex` of
[text drawing](../Menus-And-HUD/text-drawing.md)). Every routine below works on the batch at the current index and
moves to the next one when its state no longer matches; an index above 63 drops the vertices.

- `0x001B06D0(batcher, vertex)` appends one vertex. When the current batch already has a texture, or the index
  is -1 or past 63, it opens the next batch untextured first¹: no texture, palette
  or vertices, region flag `+0x28` 0, and width and height 0².
- A full vector goes to `0x001AED50`³; the vector grows by doubling⁴, to `count * 2`
  entries, or 1 when empty⁵.
- `0x001B0A20(batcher, vertices, count, width, height, name, clut)` names the texture as given, or
  `%s_clut_%d` with a non-zero `clut`, and looks it up in the `+0x28` tree; an empty name uses the texture at
  `+0x100`. A name that is not registered draws nothing.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B06FA`, `0x001B0700` |
| ² | `0x001B0727`-`0x001B0754` |
| ³ | `0x001B078F` |
| ⁴ | `0x001AED50` |
| ⁵ | `0x001AEE2B`, `0x001AEE38` |

</details>

- `0x001B13C0(batcher, name)` is the `+0x28` lookup alone: an empty name returns `+0x100`, an
  unregistered one null. The texture objects' method `0x00215F80` uses it, with the name or
  `%s_clut_%d`, and keeps the result at its `+0x08`.

- `0x001B0CE0` does the same through the `+0x2208` registry and a palette, unless `+0x2108` and `+0x2110`
  already hold a texture and palette; a palette argument of -1 takes the default table at `+0x2238`.
- Both continue the current batch when it holds the same texture, give the texture to a batch that has a
  clamp region but no texture yet, and otherwise open the next batch and carry the clamp region over. They
  store the width and height at batch `+0x2C` and `+0x30` and append `count - 2` triangles.
- `0x001B22F0` sets the clamp region: the mode words `+0x10` and `+0x14` and the bounds `+0x18` to `+0x24`.
  An unset region is filled, an equal one is kept, and a different one opens the next batch, with the
  exception below.
- Its arguments after the batcher are mode 1, mode 2, min u, max u, min v and max v, stored at `+0x10`,
  `+0x14`, `+0x18`, `+0x20`, `+0x1C` and `+0x24`¹; a region is unset while `+0x28`
  is 0.
- The equality test reads `+0x10`, `+0x14`, `+0x20`, `+0x24` and `+0x1C`, not min u `+0x18`
 ², so a region that differs only in min u keeps the batch and its old min u. An
  index of -1 or past 63 also opens the next batch³. The batch it opens has no
  texture, palette or vertices and width and height 0, and takes the region with `+0x28` = 1
 ⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B233D`-`0x001B234D` |
| ² | `0x001B235A`-`0x001B2372` |
| ³ | `0x001B231F`, `0x001B2325` |
| ⁴ | `0x001B2374`-`0x001B23C2` |

</details>

`0x00181460(vertices, n)` turns a strip into a list: it appends vertices `i`, `i+1`, `i+2` for each of the
`n - 2` triangles, with no change of winding. `0x00181350(vertices, n)` appends `n` vertices as they are.

### The register mirror

`0x001B1910` resets the batches¹, zeroes the 0x178-byte state block at `+0x3930`, and sets the
four colour words `+0x3A4C` to `+0x3A58` to `0x80`. The state setters take the GS register values the
emitters also write into their packets:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B0100` |

</details>

| Wrapper | Body | Stores |
|---|---|---|
| `0x00181800`, `0x00181930`, `0x001819A0`, `0x00181A10` | `0x001B2410` | width `+0x3930`, height `+0x3934`, texture name `+0x3938`, `+0x3AA0`, palette `+0x3A38`, and `+0x3A3C`, `+0x3A40`, `+0x3A44`, `+0x3A48` |
| `0x001816F0` | `0x001B1F80` | the colour `+0x3A4C` to `+0x3A58` |
| `0x00181870` | `0x001B2490` | `+0x3A60` from the table `0x008F80F8` (0, 1, 6, 2, 3, 4, 5) |
| `0x001816B0` | `0x001B22D0` | the ALPHA_1 value `+0x3A68` |
| `0x00181910` | `0x001B22E0` | the TEST_1 value `+0x3A70` |
| `0x00181740` | `0x001B1FA0` | `+0x3A8C` |
| `0x001817A0` | `0x001B1FE0` | `+0x3A94` |
| `0x001817D0` | `0x001B1FF0` | the float `+0x3AFC` |
| `0x00181890` | `0x001B22F0` | the clamp region of the current batch |
| `0x00181390`, `0x001813F0` | `0x001B0A20`, `0x001B0CE0` | a textured strip |

`0x001B2410` copies the name with `sprintf(+0x3938, name)`¹, so the name is used as a
format string; a null name leaves an empty string there². Each wrapper fetches the batcher
through `0x001B1C00`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017D2E0`, `0x001B243E` |
| ² | `0x001B242B` |

</details>

### The flushes

The 2D flush `0x001B03D0` is run by `0x00181330` (25 callers) and the 3D flush `0x001B0190` by `0x00181310`
(7 callers). Both walk batches 0 to the current index and, for each, take 0x238 bytes from the command arena
`[0x01F7F4C0]` and build a drawing object: `DynGeoTextureInstance`¹ for 2D,
`DynGeo3DInstance`² for 3D ([Gi render commands](gi-render-commands.md)). A current index
below 0 returns at once³, and a batch past 63 is skipped⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FB870` |
| ² | `0x001FBB40` |
| ³ | `0x001B03FE`, `0x001B01C4` |
| ⁴ | `0x001B046B`, `0x001B022D` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Slot `+0x90` gets the vertex count. |   |
| 2 | A batch with no texture passes the state block to slot `+0x68`; a textured one calls slot `+0x48` with its texture, passes its palette to slot `+0x70`, and copies its width and height over `+0x3930` and `+0x3934`. | `0x001B04C3`-`0x001B04E2`, `0x001B0285`-`0x001B02A4` |
| 3 | Slot `+0x78` gets the clamp region with the width and height, and slot `+0x88` the state block. |   |
| 4 | The vertices go one by one to slot `+0x80`, and a 4 × 4 matrix to slot `+0xA0`: the 2D flush passes the matrix before the vertices, the 3D flush after them. | `0x001B059C`<br>`0x001B0357` |
| 5 | The object is filed with class key `0x20`; the batch is emptied: its vertex end goes back to its start, its texture to null and its width and height to 1, and the 2D flush also nulls its palette. | `0x001FB840`, `0x001FB810`<br>`0x001B05E2`-`0x001B05F8`, `0x001B0376`-`0x001B0388` |

The 2D flush also passes `+0x3AE8` to slot `+0x98`. Its matrix is the identity, except that in Super Wide¹ the first element is `0x00183280()`: the height times `0x001DD110()` divided by the width, which
keeps the 2D layer at 16:9 ([screen mode and aspect](screen-mode-and-aspect.md)). The identity comes from
`0x008C5F80`-`0x008C5FD0`; the flush reaches `0x00183280()` through the jump `0x00229DE0`², and
`0x00183280` takes 16/9 from `0x008C5B38` in place of `0x001DD110()` when `0x001DDAB0()` returns null³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00182F50` |
| ² | `0x001B0575` |
| ³ | `0x001832C4` |

</details>

The 3D flush first copies the render manager's matrix `+0x6C8` into `+0x3AA8` and rewrites its depth
terms from `+0x750` and `+0x754`¹; the matrix it passes to slot `+0xA0` is the
identity². Both end with `0x001B0100`, which restores each batch's defaults and sets
the index to -1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B2000`, `0x00678B50` |
| ² | `0x001B0319`-`0x001B0357` |
| ³ | `0x001B0611`, `0x001B03A1` |

</details>

### Sprite mode and the GS packets

The menu draw `0x002450B0` (and `0x00245110`) brackets the widget tree with `0x002DD4C0` and `0x002DD420`. The first
closes the current GS command buffer, writing `0x10000000` into the dwords `+0x08` and `+0x0C` at the
pointer `+0x08` of the buffer record `0x02EBEFC0 + 0x18 * [0x02EBEFF0]`¹, and flips it
twice: once directly² and once inside `0x002B4710`³, which also sets the
text painter's byte `+0x1103`. Then it sets `0x0215E6D0` to 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DD4CA`-`0x002DD50E` |
| ² | `0x003A1DB0`, `0x002DD52F` |
| ³ | `0x002DD534` |

</details>

The second, `0x002DD420`, also closes the current buffer with the packet word `0x11000000` and flips it once¹, then clears both: the painter byte through `0x002B4700`² and `0x0215E6D0`³. `0x002DD4B0` returns `0x0215E6D0`, and the emitters that test it draw nothing outside the bracket.
`0x002DD4A0` clears the same two without writing or flipping the buffer⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A1DB0`, `0x002DD476` |
| ² | `0x002DD47B` |
| ³ | `0x002DD485` |
| ⁴ | `0x002DD4A0`-`0x002DD4AA` |

</details>

The menu frames reach it through `0x002529F0`: `GiBeginScene(1)`¹, `0x002450B0` on `[0x0208EA48]`,
then `0x00252500` and `GiEndScene`². `0x00252500` writes one plain packet: TEST_1 `0x2001`, RGBAQ
0, PRIM 6 and two XYZ2 corners covering the screen, a sprite whose pixels all fail the alpha test and
update depth only.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FBD80` |
| ² | `0x001FBE50` |

</details>

A packet writer is three pointers on the caller's stack: the GS command buffer record, the packet header and
the write cursor ([render command list](render-command-list.md)). The 16-byte records are
`{value, register}`:

- `0x00248EB0` opens a plain packet with a 0x10-byte header. `0x00248E10(writer, tag)` closes it, with an A+D
  record `{0x8000, 0xE}` when `tag` is non-zero¹, writing VIF FLUSH and DIRECT with
  the record count into the header, then flips the buffer².
- The header's `+0x08` gets FLUSH `0x11000000` only in sprite mode (`0x002DD4B0` non-zero) and 0 outside it,
  and its `+0x0C` gets DIRECT `0x50000000 | count`, the count of 16-byte records after the header
 ³.
- `0x002DAF30(writer, widget, gouraud)` opens a sprite packet: it copies the widget's first 0x40 bytes (its
  matrix) to `0x022D8F30` and into the packet, writes TEX1_1 (`0x14`) from widget `+0x88`, a record of the
  brightness `s16 +0x5A` three times and the alpha `s16 +0x58`, and a GIF tag.
- That tag's register list is A+D then four times RGBAQ, UV, XYZF2, with PRIM `0x15C` (Gouraud) or `0x154`,
  a textured, blended triangle strip with UV coordinates. `0x002DD1E0` writes the untextured variant: PRIM
  `0x4C`, four times RGBAQ, XYZF2.
- Outside sprite mode `0x002DAF30` returns at once⁴. Otherwise it points the writer at the
  current GS command buffer record `0x02EBEFC0 + 0x18 * [0x02EBEFF0]`, takes that record's pointer `+0x08` as
  the header and starts the cursor 0x20 bytes past it⁵, so it opens with seven
  records after the header.
- Outside sprite mode `0x002DD1E0` returns at once, before it touches the writer⁶.
  Otherwise it sets up the writer and copies the matrix like `0x002DAF30`, then writes the brightness record
  and its tag with no TEX1_1 record⁷, so it opens with six records.
- Both openers also reset the register mirror⁸, set its colour to brightness, brightness,
  brightness, alpha⁹ and select entry 3¹⁰.
- `0x002DD350(writer, code)` closes a sprite packet: at the cursor it appends a record with a zero first
  qword, `0x10000000` in its third dword and `code | 0x14000000` in its last, and advances the cursor
 ¹¹; it zeroes the header's dwords `+0x08` and `+0x0C`¹² and
  flips the buffer¹³; `0x002DD3C0` closes it with zeroed header words.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00248E2A`-`0x00248E3D` |
| ² | `0x003A1DB0` |
| ³ | `0x00248E46`-`0x00248E74` |
| ⁴ | `0x002DAF43` |
| ⁵ | `0x002DAF49`-`0x002DAF6D` |
| ⁶ | `0x002DD1E6`-`0x002DD1F3` |
| ⁷ | `0x002DD1F9`-`0x002DD2BA` |
| ⁸ | `0x00181560` |
| ⁹ | `0x001816F0` |
| ¹⁰ | `0x00181870` |
| ¹¹ | `0x002DD356`-`0x002DD376` |
| ¹² | `0x002DD385`, `0x002DD393` |
| ¹³ | `0x003A1DB0`, `0x002DD3B2` |

</details>

### The quad emitters

The emitters take the widget as their context: its matrix at `+0x00` (applied by `0x00202B70`, then divided
by w), depth `+0x70`, ALPHA_1 `+0x78`, TEST_1 `+0x80`, colour bytes `+0x90`. Each writes one packet loop
and the same quad to the batcher as a four-vertex strip¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00181460` |

</details>

| Emitter | Draws | Colour | Clamp |
|---|---|---|---|
| `0x002D9DB0(writer, widget, src, x, y, w, h, flags)` | a textured quad | widget `+0x90` | region from `src` |
| `0x002DA2D0(writer, widget, colours, src, x, y, w, h, flags)` | a textured quad | four corners | region from `src` |
| `0x002DA7C0(writer, widget, colours, clamp, src, x, y, w, h, flags)` | a textured quad | four corners | the caller's CLAMP_1 value, decoded into the mirror |
| `0x002DC7F0(writer, widget, colours, x, y, w, h, flags)` | an untextured patch | four corners | no clamp |

- `src` is `s16` x, y, width, height in texels. When its size differs from the target's, the first three add
  flag `0x2` to the `flags` argument¹
  and store it only in the first UV record's dword `+8`²; the other three
  UV records get u and v only. `CLAMP_1` (register 8) gets region mode on both axes, `0xA` in its low bits.
- `0x002D9DB0` and `0x002DA2D0` also put those flags in each batcher vertex's `+0x28`³; `0x002DA7C0` gives its batcher vertices no flags word⁴.
- Colours are four RGBA dwords in packet order: top left, top right, bottom left, bottom right. The batcher
  strip runs top left, bottom left, top right, bottom right.
- `0x002DC7F0` with flag `0x8` draws two strips meeting at the patch centre, coloured with the average of the
  four corners; the vertex flags at `+0x28` carry the flags with `0x8` or `0x4` cleared.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002D9E5F`-`0x002D9E85`, `0x002DA385`-`0x002DA3AB`, `0x002DA85C`-`0x002DA87B` |
| ² | `0x002D9ED3`, `0x002DA3F0`, `0x002DA8B6` |
| ³ | `0x002DA1A9`-`0x002DA1EE`, `0x002DA697`-`0x002DA6DC` |
| ⁴ | `0x002DAB06`-`0x002DAC3D` |

</details>

`0x002DD8B0(quad, left, right, top, bottom)` writes the corner positions of a four-vertex quad as floats at
`+0x20`/`+0x24`, `+0x50`/`+0x54`, `+0x80`/`+0x84` and `+0xB0`/`+0xB4`: top left, bottom left, top right,
bottom right. The text icons¹, `0x002AFDC0` and the HUD billboards² fill quads with it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002AEB20` |
| ² | `0x003F0610` |

</details>

Three more emitters set state around them:

- `0x002DAC70(writer, widget, picture)` binds a picture. It writes A+D with TEX0_1 (`6`) from the picture's
  `+0x30` with its palette offset from widget `+0x5C` (and, for a 4-bit picture, a TEX2_1 `0x16` record), then
  TEX1_1, TEST_1 and ALPHA_1, and closes with `0x5D76EC`.
  - A picture is 4-bit when its `+0x38` bits under mask `0x3F00` are `0x1400`, the pixel format `0x14`
   ¹.
  - It then sets the mirror² and runs the 2D flush.
- `0x002DD090(writer, widget)` closes an untextured run: A+D with TEST_1 and ALPHA_1, the close code
  `0x5D76EB`, an untextured 1 × 1 state³ and the 2D flush. `0x002DAC70` closes an empty packet
  when no quad was added: its test is the seven records `0x002DAF30` opens with⁴.
- `0x002DD090` first writes `0x10000000` and `0x6C008000 | count << 16` at header `+0x18` and `+0x1C`, with
  `count` the records after the 0x20-byte header⁵. Its empty path, at five records
 ⁶, zeroes the header's `+0x08` and `+0x0C` and flips the buffer with no mirror state and no
  flush.
- `0x002DD1E0` opens with six records and the cell drawer `0x002DC7F0` never reads its writer argument, so
  the soft window always takes the full close of `0x002DD090`.
- The full close sets bit `0x1` of the dword at `cursor - 0x64`⁷, the header's `+0x1C` word at
  six records, and appends `{0, 0x10000000, 0x6C038100}`, the A+D tag `{0x1000000000000002, 0xE}`, TEST_1
  from widget `+0x80` and ALPHA_1 from `+0x78`⁸. After `0x002DD350`⁹ it
  sets the mirror's TEST_1 and ALPHA_1 from the same fields¹⁰ and jumps to the 2D
  flush `0x00181330`¹¹.
- `0x002DBDD0(widget, rect)` draws a flat colour rectangle alone. Its colour is widget `+0x90` scaled by
  brightness and alpha, kept at `+0x94`: `rgb = (byte +0x90..+0x92 x s16 +0x5A) >> 7` and
  `a = (byte +0x93 x s16 +0x58) >> 7`¹²; it writes TEST_1, ALPHA_1 and RGBAQ, a flat strip of four
  XYZF2, closes with `0x00248E10`, and draws the same rectangle untextured through the batcher.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DAD7B`-`0x002DAD85` |
| ² | `0x001819A0`, `0x00181910`, `0x001816B0` |
| ³ | `0x00181930` |
| ⁴ | `0x002DACBD` |
| ⁵ | `0x002DD0A8`-`0x002DD0CC` |
| ⁶ | `0x002DD0D0` |
| ⁷ | `0x002DD125` |
| ⁸ | `0x002DD129`-`0x002DD19C` |
| ⁹ | `0x002DD1A1` |
| ¹⁰ | `0x00181910`, `0x001816B0` |
| ¹¹ | `0x002DD1D7` |
| ¹² | `0x002DBEB4`-`0x002DBF0E` |

</details>

### Soft windows

`0x00392A10(widget, rect, colours)`, entered through `0x00392A00`, draws a rectangle whose edges fade out. `rect` is eight
`s16`: x, y, width, height, then left, right, top and bottom border sizes. It builds a 4 × 4 grid of colours: the
four given colours on the inner corners and the same colours with alpha 0 on the outer ring.

In sprite mode it opens an untextured packet¹, draws each non-empty cell of the 3 × 3 grid with
`0x002DC7F0`, and closes with `0x002DD090`. Outside sprite mode nothing is drawn, since `0x002DC290` returns at once there²: `0x00392A10` calls `0x00392CE0`, which sends the non-empty cells through `0x002DC290`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DD1E0` |
| ² | `0x002DC2AF`-`0x002DC2BC` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

Batcher¹, `0x4300` bytes, built by `0x001ADD30`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F811E8` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0028` | `map` | menu textures | key: `0x001B1440` hash; value `+0x28` the texture (`0x001B1C10`) |
| `+0x0100` | `void*` |  | texture used by an empty name (`0x001B0A20`) |
| `+0x2108` | `void*` | override texture | `0x001B0CE0` |
| `+0x2110` | `void*` | override palette | `0x001B0CE0` |
| `+0x2140` | `vec` |  | 256 records of `0x40` (`0x001ADBA0`, sized by `0x001B1B10`, trimmed by `0x001B0640`) |
| `+0x2208` | `map` | indexed pictures | key: `0x001B1440` hash (`0x001B11D0`, `0x001B0CE0`) |
| `+0x2238` | `...` |  | default palette table (`0x001B0CE0` with palette -1) |
| `+0x2328` | `u8[64][88]` |  | batches, 64 records of `0x58` bytes |
| `+0x3928` | `i32` |  | current batch, -1 when empty |
| `+0x3930` | `...` |  | register mirror, `0x178` bytes (`0x001B1910`) |
| `+0x3AA8` | `f32[16]` |  | 3D matrix copied by `0x001B2000` |
| `+0x3AFC` | `f32` |  | 1.6 (`0x001ADD30`) |
| `+0x3B00` | `...` |  | UISize.json values |

Batch, `0x58` bytes (`+0x2328` + `0x58` * i):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | texture | 0: untextured, drawn with the register mirror |
| `+0x08` | `void*` | palette |  |
| `+0x10` | `u32` | clamp word 1 | default 1 |
| `+0x14` | `u32` | clamp mode | default 1; the emitters pass 2 (region) |
| `+0x18` | `u32` |  | min u |
| `+0x1C` | `...` |  | min v |
| `+0x20` | `...` |  | max u |
| `+0x24` | `...` |  | max v |
| `+0x28` | `u32` | clamp set | `0x001B22F0` |
| `+0x2C` | `u32` | width | default 1 |
| `+0x30` | `u32` | height | default 1 |
| `+0x38` | `void*` |  | vertices begin |
| `+0x40` | `...` | end |  |
| `+0x48` | `...` | capacity |  |
| `+0x50` | `...` | allocator |  |

Register mirror (`+0x3930`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x3930` | `u32` | width |  |
| `+0x3934` | `...` | height |  |
| `+0x3938` | `char[256]` | texture name | sprintf'd by `0x001B2410` |
| `+0x3A38` | `u32` | palette |  |
| `+0x3A3C-0x3A48` | `...` |  | `0x001B2410`'s last four |
| `+0x3A4C` | `u32[4]` | colour | `0x80` each after `0x001B1910` |
| `+0x3A60` | `u32` | table value | from `0x008F80F8` |
| `+0x3A68` | `u64` | ALPHA_1 |  |
| `+0x3A70` | `...` | TEST_1 |  |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

| Address | What |
|---|---|
| `0x01F811E8` | the batcher |
| `0x0215E6D0` | sprite mode: 1 between `0x002DD4C0` and `0x002DD420` |
| `0x022D8F30` | the last sprite packet's widget matrix |
| `0x008F80F8` | the table `0x00181870` indexes |

</details>

## Modding notes

- Only 64 batches exist per flush. A run that changes texture or clamp region more often loses the rest of
  its quads until the next flush, with no error.
- A sprite whose texture name is not registered draws nothing; register `.dds.phyre` menu textures through
  `0x001B1C10` before drawing them by name.
- Texture names reach `sprintf` as the format; a name containing `%` is expanded.
- The GS packet and the batcher are written side by side. A hook that changes what appears must change the
  batcher calls; the packet values alone do not reach the screen.
- Outside the menu draw's sprite-mode bracket, `0x002DAF30`, `0x002DD1E0` and `0x002D0650` emit nothing.

## Related

- [Gi render commands](gi-render-commands.md): the command arena and the filing the flushes use.
- [Text drawing](../Menus-And-HUD/text-drawing.md): the DynGeo classes and the vertex layout.
- [Render command list](render-command-list.md): the GS command buffers the packets go into.
- [Graphics thread handshake](graphics-thread-handshake.md): how a flipped buffer is published.
- [Screen mode and aspect](screen-mode-and-aspect.md): the Super Wide test.
- [Widgets](../Menus-And-HUD/widgets.md): the widgets the emitters draw.
- [TIM2 images](../Game-Files-And-Data-Tables/tim2-images.md): the indexed pictures and palettes.
- [Phyre frame](../PhyreEngine/the-frame.md): the pass that runs the menu draw.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 1 call with 1 other topic</summary>

**Application** (explained on [game application](../Engine-Core/game-application.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00633040`](sprite-batcher.md) | is called by | [`0x001A98B0`](../World-Areas-And-Travel/map-art.md) (on map art) |

</details>
