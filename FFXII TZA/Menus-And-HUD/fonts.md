[Home](../../README.md) / [Menus and HUD](README.md) / Fonts

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Fonts: the font files a language uses, their kerning pairs and expansion lists, and how digits and glyphs are laid out | format | Menus and HUD | Fonts and text drawing | The PC font files: how a language picks its font list, the font data header and 0x24-byte glyph records with the flag word that asks for kerning and expansion files, the kerning pair and expansion list layouts and their loaders, how a kerning pair is looked up between two glyphs, how a glyph's advance is computed, why every digit of a number takes the width of a zero, and how a text code becomes a glyph index. | 0x001B44A0, 0x001B4D70, 0x001B5230, 0x001FDC10, 0x001FDDD0, 0x001B4C00, 0x002AC2F0, 0x002AE610, 0x0017FBC0, 0x0017FB90, 0x0039BAD0, 0x0039BEC0 |

## What the player sees

- Menu and dialogue text is drawn in proportional fonts. Fonts that ask for spacing pairs, such as the English
  subtitle font, set pairs such as "T." and "F," closer together; the main font does so only in the Korean version.
- Numbers such as HP, gil and counts line up in columns, because every digit takes the same width.
- The Japanese, Korean and Chinese versions carry extra fonts for guides, tutorials, quests and Bestiary texts.

Each language's font folder has a list, `fontlist.ah`, naming its fonts. For each name the game loads `<name>.dat`,
whose records give each character's rectangle in the picture `<name>.dds.phyre` and its advance. When the header asks,
it also loads `<name>.ker`, the spacing pairs, and `<name>.fex`, lists that renumber glyphs for one scene or map's
text.

## Where it comes from

### The font list

Before its list request `0x001B44A0` stores its third argument in the font display's path byte
`[0x01F811F8] + 0x2378`¹, and it ends by tail-jumping to `0x001E98A0`², which
loads every palette entry `fontclut_0` to `fontclut_27` not yet loaded through `0x001C5F20`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E9F30`, `0x001B4544` |
| ² | `0x001B4587` |

</details>

`0x001B44A0` picks the language's list and folder from the locale id `[0x01E02814]`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00229E40` |

</details>

| Locale id | Folder |
|---|---|
| 1-6 | `us` (`0x008F8620`) |
| 7 | `kr` (`0x008F8728`) |
| 8 | `ch` (`0x008F8678`) |
| 11 | `cn` (`0x008F86D0`) |
| any other | `jp` (`0x008F8188`) |

The folder is `GameData/D3D11/ArtData/font/<folder>/`, and the list is its `fontlist.ah`. The load runs in this order:

1. `0x001B53F0` requests the list, and its completion reaches `0x001B5140`.
2. `0x001B4930` reads one name at a time with `"%s"`, skipping line ends, and makes each into a path.
3. `0x001B5610` requests `<name>.dat` for each name, and its completion `0x001B5FE0` reaches the font builder `0x001B4D70`.

The two paths `0x001B44A0` picks are kept in two globals, which hold the Japanese list and folder in the file, and the
list request reads the list into a third:

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01DF6DE8` | `void*` | `0x008F8188`, the `jp` list `./GameData/D3D11/ArtData/font/jp/fontlist.ah` | the language's font list path | `0x001B44A0`: `cn` (`0x001B44C8`), `ch` (`0x001B44DF`), `kr` (`0x001B44F6`), `us` (`0x001B450D`), `jp` (`0x001B4524`) | `0x001B53F0`, which copies it with `strcpy_s` (import `0x008C3038`) into the list request (`0x001B542D`-`0x001B5434`) |
| `0x01DF6DF0` | `void*` | `0x008F81B8`, the `jp` folder `./GameData/D3D11/ArtData/font/jp/` | the language's font folder, which `0x001B4930` puts before each listed name with `"%s%s"` (`0x008F80F0`) | `0x001B44A0` (`0x001B453D`), the folder of the chosen language: `0x008F8700` `cn`, `0x008F86A8` `ch`, `0x008F8758` `kr`, `0x008F8650` `us`, `0x008F81B8` `jp` (`0x001B44CF`-`0x001B452B`) | `0x001B4930` (`0x001B4A0C`) |
| `0x01F81208` | `void*` | 0 | the loaded font list: the zero-terminated copy of `fontlist.ah` that the list request (kind 4) reads into a new block; `0x001B4930` reads the names from it and frees it | `0x001A0F80`, through the request's `+0x120`, which `0x001B53F0` points at it (`0x001B544B`-`0x001B5452`), storing the block (`0x001A1012`); `0x001B4930`, 0 after freeing it with `0x00210EB0` (`0x001B4BC2`) | `0x001B53F0`, which passes whether it is still 0 to the return stub `0x0016D6A0` (`0x001B543A`-`0x001B5446`); `0x001B4930` (`0x001B4973`, `0x001B4BB3`) |

No other instruction reaches these three. The one address taken near the first two, `0x01DF6DE0`¹, is the float key slot `+0x308` of the font
manager that `0x001CA600` writes with a 4-byte store ([Screen layouts](screen-layouts.md)), and reaches neither.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B456D` |

</details>

Each font's atlas is `<name>.dds.phyre`¹. The builder also names a shadow atlas `<name>_shadow.dds.phyre`², which the shipped build never requests and no font folder ships (the manager's list below).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008F6748` |
| ² | `0x008F81E0` |

</details>

### The font builder

`0x001B4D70` reads the header and every glyph record, builds the font¹ and files each glyph by its key². A font is known by the header's id, not by its place in the list. The header's flag word³
then asks for two more files:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FC060` |
| ² | `0x001FDCC0` |
| ³ | `0x001B4E19` |

</details>

| Bit | File | Request | Reader |
|---:|---|---|---|
| `0x1` | `<name>.ker` | `0x001B5750` (`0x001B5024`, `0x001B5040`) | `0x001B5230`, through `0x001B6080` |
| `0x2` | `<name>.fex` | `0x001B5480` (`0x001B5045`, `0x001B5061`) | `0x001B4C00`, through `0x001B6030` |

The font object keeps three maps keyed by code: the glyphs at `+0x38`, the kerning pairs at `+0x70` and the
expansion lists at `+0xA8` of the font, each built by the constructor¹. Each map
has its header node at its own `+0x08` and its root at its own `+0x18`², so the glyph map's
header and root are at the font's `+0x40` and `+0x50`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FC0E4`, `0x001FC134`, `0x001FC184` |
| ² | `0x001FC587`, `0x001FC58E` |

</details>

- the builder's filer `0x001FDCC0` searches the glyph map for the record's key and returns 0 when the map holds it
 ¹; for a new key it copies the record into the empty one that `0x001FC580(font + 0x38, &key)`
  inserts²; `0x001E9860` looks glyphs up in the same map through `0x001FDEC0(font, key)` (root
  `+0x50`, header `+0x40`), which returns null for a missing key;
- the `.fex` reader `0x001B4C00` adds a list of n entries for a key with `0x001FDB90(font, key, n)`, which returns 0
  when the map at `+0xA8` already holds the key, and writes entry i with `0x001FDB50(font, key, i, v)`; `0x001FDB90`
  searches the map itself³ and calls `0x001FC640` only for a new key, and `0x001FDB50` finds the
  key's entry through `0x001FC640`⁴;
- for a new key `0x001FDB90` inserts the entry, sizes its list to n zero values⁵ and returns 1
 ⁶. `0x001FDB50` stores v at index i of the list with no test of i⁷; the reader
  only gives it i below the chunk's count⁸;
- `0x001B4D70` builds three names from the file's name with `0x001B31E0`, each from a suffix pointer:
  - `<name>.dat` at `[rbp - 0x38]` (`0x01DF6E08` to `0x008F81F4`, `0x001B4DA8`);
  - `<name>.dds.phyre` at `[rbp - 0x58]` (`0x01DF6DF8` to `0x008F6748`, `0x001B4DB9`-`0x001B4DC7`);
  - `<name>_shadow.dds.phyre` at `[rbp - 0x78]` (`0x01DF6E00` to `0x008F81E0`, `0x001B4DCD`-`0x001B4DDB`).
- `0x001B4D70` copies `[rbp - 0x58]` (begin `[rbp - 0x58]`, end `[rbp - 0x50]`, `0x001B4F9E`-`0x001B4FAB`) into the font's atlas
  name `+0xE0` with `0x001FE080`⁹, and `[rbp - 0x78]`¹⁰ into the shadow name `+0x100`
  with `0x001FE020`¹¹; each of the two frees the string it is given;
- after filing every glyph, the builder tests `0x001FDF80(font)`, whether the glyph map's count `+0x60` (its own
  `+0x28`, which the inserter `0x001FD010` raises at `0x001FD0BB` and `0x001FD14E`) equals the count `+0x18` the
  constructor was given¹², and asserts on it (`0x001B4F6C`, "Font Info Buffer size Not Equal with Head
  Data!!").

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FDD09`, `0x001FDD4C` |
| ² | `0x001FDD27`-`0x001FDD3D` |
| ³ | `0x001FDBA3`-`0x001FDBE6` |
| ⁴ | `0x001FDB70` |
| ⁵ | `0x001FDF90` |
| ⁶ | `0x001FDBF0`-`0x001FDC07` |
| ⁷ | `0x001FDB78` |
| ⁸ | `0x001B4CBC`-`0x001B4CE9` |
| ⁹ | `0x001B4FB8` |
| ¹⁰ | `0x001B4FD9`-`0x001B4FE6` |
| ¹¹ | `0x001B4FF3` |
| ¹² | `0x001FC095` |

</details>

The font manager is the `0x378`-byte object `[0x01F81200]`, built by `0x001B5F10` with the text renderer `[0x01F811F8]`
(`0x2380` bytes, `0x001E71B0`); its constructor `0x001B3940` sets up a name vector, three maps keyed by font id
(`+0x28`, `+0x60`, `+0x98`), two pools¹ and 16 slots from `+0x278`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B36D0`, `0x001B3540` |

</details>

The manager's layout is in Layouts (The font manager), with every access in [`fonts-font-manager-accesses.tsv`](fonts-font-manager-accesses.tsv) beside
this page.

- `0x001B58E0(manager, id)`, from `0x001B4D70`, requests the font's atlas through the asynchronous loader
  (`0x001A1220`, `0x001A0A90`, `0x001A0BB0`; the path from `0x001FDF10`) with the completion `0x001B6230`, and, unless
  `0x001E9A20([0x01F811F8])` answers non-zero¹, its shadow atlas² with `0x001B6110`,
  each request filed in its map by the font id.
- `0x001B58E0` requests nothing when the manager's map `+0x28` holds no font of that id³. Each request
  is kind 1 with the font at `+0x10` and byte `+0x18` 0, and its `+0x120` points at the value `+0x28` of its map
  node, which `0x001AE9B0` inserts when the id has no node yet⁴.
- `0x001E9A20` returns the path byte `+0x2378`. Its one writer `0x001E9F30` is called from `0x001B44A0` with the third
  argument, which `0x0017F9E0` passes on from `0x0029CE40`: `[0x01E02818] > 0`⁵. `0x01E02818` holds 1
  in `.data`, and its only reference in the image is the read in `0x00229E30`, so the byte is 1 and the shadow atlas is
  not requested. None of the 62 shipped atlas files is a `_shadow` one.
- `0x001B6230(font, ...)` finds the texture of the loaded atlas (`0x0019CE20`, `0x0019CA80`, a resource of type
  `0x02CBB900` in its `+0x38` list) and hands it to the font⁶.
- `0x001B6230` returns at once for a null font⁷ and looks the cluster up by the font's atlas name
 ⁸. It takes the first entry of the `+0x38` list whose class is `0x02CBB900` or
  derives from it (the chain `+0x50`, then `+0x78`) and whose count `+0x74` is above 0⁹.
- The pointer it hands over is that entry's data `+0x60`, stepped by the class size `+0x38` for as long as it equals
  the next address of the entry's `+0x10` chain (the first difference ends the steps), plus the class's `+0xF8`
 ¹⁰.
- `0x001B60D0()` asks for the fonts again: `0x001B5140([0x01F81200])` requests every listed name.
- `0x001B5CC0(manager, id)`, from `0x0017FA70`, frees the slot registered under the key `[manager] x 32 + id`
 ¹¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B5A3F`-`0x001B5A46` |
| ² | `0x001FDE60` |
| ³ | `0x001B593A` |
| ⁴ | `0x001B5950`-`0x001B59DA`, `0x001B5A5C`-`0x001B5AEA` |
| ⁵ | `0x0029CE4A`-`0x0029CE55` |
| ⁶ | `0x00213560` |
| ⁷ | `0x001B6233` |
| ⁸ | `0x001FDF10`, `0x001B6254`-`0x001B6268` |
| ⁹ | `0x001B62A5`-`0x001B62E4` |
| ¹⁰ | `0x001B62F6`-`0x001B632F` |
| ¹¹ | `0x002124C0`, `0x001E9A30` |

</details>

## Layouts

All multi-byte fields are little-endian.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | fontId | the font's id (lookup `0x001B4E33`, insert `0x0020B5F0`) |
| `+0x04` | `u32` | glyphCount | number of glyph records |
| `+0x08` | `u32` | atlasW | atlas width; copied to font record `+0x24` |
| `+0x0C` | `u32` | atlasH | copied to font record `+0x28` |
| `+0x10` | `u32` | cellW | equal to every glyph record's cellW |
| `+0x14` | `u32` | cellH | equal to every glyph record's cellH |
| `+0x18` | `f32` | scale | divides advances and kerning (`0x001E9C01`) while the byte `0x01F811E0` is clear; start-up sets it |
| `+0x1C` | `u32` | flags | bit `0x1` asks for .ker, bit `0x2` for .fex |
| `+0x20` | `u32` | metricA | the space width: copied to font record `+0x1C`, which the space token `0x04` reads (below) |
| `+0x24` | `u32` | metricB | the blank width: copied to font record `+0x20`, which the blank token `0x01` reads (below) |

This is the `0x28`-byte header of the 62 listed `.dat` files. The one unlisted file, `us/fontex_expand.dat`, has a
`0x20`-byte header that stops after `flags`, with no `metricA` or `metricB` ([Font files](fonts-files.md)).

The two widths are read through `0x0017F920(which)`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x0017F920` takes the text renderer `[0x01F811F8]` and jumps to `0x001E9840`. | `0x001B5FA0`<br>`0x0017F939` |
| 2 | `0x001E9840` takes the current font from the renderer's `+0x00` and returns `metricA` through `0x001FDDC0` (`[font + 0x1C]`) when `which` is not 0, and `metricB` through `0x001F49E0` (`[font + 0x20]`) when it is 0; with no font it returns 0. | `0x001E9840`-`0x001E9857` |
| 3 | The text interpreter `0x002AC5F0` passes 0 for the blank token `0x01` and 1 for the space token `0x04` (`0x002ACBAB`-`0x002ACC06`, [Text codes](text-codes.md)), and `0x002B0280` does the same for the two tokens. | `0x002B0E1E`-`0x002B0E82` |
| 4 | The space width, 1, is also asked for by the fixed-advance escape `0F 20` with no glyph, by `0x002B0280` at `0x002B1224`, and by `0x00364530` and `0x003647E0`. | `0x002AD105`<br>`0x0036461C`, `0x003648EA` |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | key | the glyph's key: a glyph index in font00, fontguide, fontquest, fonttutorial and us fontex_subtitle, a Unicode code point in the others |
| `+0x04` | `u32` | utf8 | the glyph's UTF-8 bytes, packed from the low byte |
| `+0x08` | `u32` | atlasX | left edge in the atlas (`0x002AA5C7`) |
| `+0x0C` | `u32` | atlasY | top edge in the atlas (`0x002AA5E0`) |
| `+0x10` | `u32` | cellW | width in the atlas |
| `+0x14` | `u32` | cellH | height in the atlas |
| `+0x18` | `u32` | advance2 | equal to advance in every record of the 62 listed files |
| `+0x1C` | `u32` | advance | the pen advance (`0x002AC4EC`) |
| `+0x20` | `i32` | kernCp | the glyph's code point for kerning, or -1 for no kerning (`0x002AC527`) |

The atlas fills row by row: `jp/font00` records 0-36 sit on row 0 and record 37 starts the next row at y 55.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i32` | left | code point of the first glyph of the pair |
| `+0x04` | `i32` | right | code point of the second glyph |
| `+0x08` | `i32` | adjust | pen adjustment in font pixels; negative tightens |

A `.ker` is these records to the end of the file. Pairs such as `('T', '.', -3)` and `('F', ',', -1)` show the first
field is the left glyph; no file except `us/fontex_subtitle` has the reverse of such a pair.

The reader `0x001B5230` relies on nothing but the file's end. It finds the font by the request's path key¹ and files one pair per 12 bytes through `0x001FDC10` while the read position is below the end²: there is no header, count, version or checksum, and with `size % 12` not 0 the last pair
reads `12 - size % 12` bytes past the end, up to 11.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B5243`-`0x001B5284` |
| ² | `0x001B52A0`-`0x001B52CA` |

</details>

Its two messages, `Font data Load over buffer end data!!!` when the position does not land on the end and
`Failed Load Kerning data` when no font has the key¹ or the font entry's `+0x28` pointer is null², go to the bare `ret` `0x0016D6A0` and are never shown³. When the font is found, a
request whose data pointer at `+0x20` is null skips the walk and both messages⁴. It then frees the file⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B5295` |
| ² | `0x001B529E` |
| ³ | `0x001B52CC`-`0x001B52E7` |
| ⁴ | `0x001B52A7` |
| ⁵ | `0x001B52EC`-`0x001B530F` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | key | the hash of a resource path |
| `+0x04` | `i32` | count | number of u32 values that follow |

A `.fex` is chunks of `{key, count, value[count]}` to the end of the file. The values are glyph keys in first-use order.

### The font manager

The manager at `[0x01F81200]`, `0x378` bytes, from the constructor `0x001B3940`'s stores and every access of the object
([`fonts-font-manager-accesses.tsv`](fonts-font-manager-accesses.tsv) beside this page):

`FontMgr` (`0x378` bytes, offsets from the start of the [0x01F81200]):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u32` | count | 0 from the constructor (`0x001B395B`); `0x001B5CC0` reads it to form the slot key count x 32 + id (`0x001B5CFD`-`0x001B5D02`); `0x001B4590` forms count x 32 + 2 and + 3 (`0x001B45F1`-`0x001B45F7`, `0x001B4686`-`0x001B4696`); `0x001B6470` and `0x001B6510` read it the same way (`0x001B649F`, `0x001B653A`); `0x001FDF70` returns it, to `0x0017FC00` (`0x0017FC0C`-`0x0017FC14`) |
| `+0x004` | `u8[4]` | pad004 | written by no instruction in the table |
| `+0x008` | `void*` | namesBegin | the name vector: 0 from the constructor (`0x001B3966`); `0x001B4930` pushes the listed names through its end `+0x10` and capacity `+0x18` (`0x001B4AED`-`0x001B4B04`); `0x001B5140` walks it from begin to end (`0x001B5152`-`0x001B51A1`) |
| `+0x010` | `void*` | namesEnd |  |
| `+0x018` | `void*` | namesCap |  |
| `+0x020` | `void*` | namesAlloc | vtable `0x00902720` from `0x001EDF00` (`0x001B397C`); the name "EASTL vector" (`0x008C5F58`) is dropped |
| `+0x028` | `u8[56]` | fonts | the fonts by id, an EASTL map: `+0x08` header node pointing at itself, `+0x10` its mirror, `+0x18` root, `+0x20` flag byte, `+0x28` count, `+0x30` allocator (vtable `0x00902720`; the name "EASTL map" (`0x008F4120`) is dropped); built at `0x001B3993`-`0x001B39DE`; `0x001B4590`, `0x001B4C00`, `0x001B51C0`, `0x001B5230`, `0x001B5480`, `0x001B5750` and `0x001B58E0` search it from its header `+0x30` (`0x001B4639`, `0x001B4C71`, `0x001B51F8`, `0x001B5292`, `0x001B54E0`, `0x001B57B0`, `0x001B5937`) and read the node they find, not the manager |
| `+0x060` | `u8[56]` | atlasRequests | the atlas requests by font id, the same shape: built at `0x001B39E3`-`0x001B3A2E`; `0x001B58E0` files a request (lea `+0x60` at `0x001B59C2`, `+0x68` and `+0x78` at `0x001B596D`-`0x001B5971`) |
| `+0x098` | `u8[56]` | shadowRequests | the shadow-atlas requests by font id, the same shape: built at `0x001B3A33`-`0x001B3A72`; `0x001B58E0` files one when the shadow path is taken (`+0x98`, `+0xA0`, `+0xB0` at `0x001B5ACF`, `0x001B5A80`, `0x001B5A79`) |
| `+0x0D0` | `u8[192]` | requestPool | built by `0x001B36D0`(`+0xD0`, `0x200`, 0) (`0x001B3A75`-`0x001B3A84`), `0xC0` bytes (The pools below); `0x001B4C00`, `0x001B4D70`, `0x001B5230`, `0x001B5480` and `0x001B5750` take it by address (`0x001B4D2A`, `0x001B5089`, `0x001B52F5`, `0x001B54F4`, `0x001B57C4`) |
| `+0x190` | `u8[192]` | slotPool | built by `0x001B3540`(`+0x190`, 10, 0) (`0x001B3A8A`-`0x001B3A97`), `0xC0` bytes; `0x001B5330`, `0x001B5CC0`, `0x001B6350`, `0x001B6470` and `0x001B6510` take it by address (`0x001B53D0`, `0x001B5D09`, `0x001B6398`, `0x001B6485`, `0x001B651F`); `0x001B5B60` works inside it: the tree at `+0x1F0` with its root `+0x200` is the pool's second map (`+0x190` + `0x58` + 8) and the byte `+0x248` is that pool's flag `+0xB8` (`0x001B5BBD`-`0x001B5C17`) |
| `+0x250` | `void*` | pendingBegin | a second vector, 8-byte entries: 0 from the constructor (`0x001B3AA9`-`0x001B3AB0`), allocator at `+0x268`, vtable `0x00902720` from `0x001EDF00` (`0x001B3ABF`; the name "EASTL vector" (`0x008C5F58`) is dropped); `0x001B6350` pushes (`0x001B635D`-`0x001B63E3`); `0x001B47A0` and `0x001B5330` remove the matching entry (memmove `0x008C2A40` at `0x001B47FF` and `0x001B5383`, then `+0x258` -= 8 at `0x001B4805` and `0x001B5389`): `0x001B47A0` the entry whose `+0x04` is the id and `+0x10` is 0, `0x001B5330` the entry equal to `+0x270` |
| `+0x258` | `void*` | pendingEnd |  |
| `+0x260` | `void*` | pendingCap |  |
| `+0x268` | `void*` | pendingAlloc |  |
| `+0x270` | `void*` | current | 0 from the constructor (`0x001B3AC4`); `0x001B47A0` tests it for 0, stores one, hands it to `0x001B4590` and clears it (`0x001B47AA`-`0x001B4844`); `0x001B5330` reads it eight times (`0x001B5336`-`0x001B53D7`); `0x001B6430` writes the found entry or 0 (`0x001B6459`, `0x001B6461`) |
| `+0x278` | `void*[16]` | slots | zeroed by the constructor (rep stosq x16, `0x001B3AD9`); `0x001B4590` stores a record at the first empty slot, the index being the count of used ones, and stores nothing when all are used (`0x001B45B1`-`0x001B45D9`); `0x001B6470`(manager, id, slot) takes a record from the slot pool (`0x001BA860` on `+0x190`, `0x001B6485`) and stores it into the given slot when that slot is 0 (`0x001B64B3`-`0x001B64BD`); `0x001B5B60` clears each slot whose record's `+0x08` matches (`0x001B5B94`-`0x001B5C7A`); `0x001B5CC0` clears each slot whose record has byte `+0x00` at 0 and `+0x18` at count x 32 + id, returning the record to the pool (`0x001B5CF0`-`0x001B5D28`); `0x001B6510` takes a record from the slot pool (`0x001BA860` on `+0x190`, `0x001B651F`-`0x001B6526`), sets its `+0x18` to count x 32 + id (`0x001B653A`-`0x001B654D`) and tail-jumps to `0x001B4590` (`0x001B655B`), which stores it |
| `+0x2F8` | `void*` | italicVal | pointer slots the layout loader `0x001CA600` stores the three float keys FontItalicVal, FontItalicScale and FontShadowAlphaMuti through (`0x001CC589`, `0x001CC5AF`, `0x001CC5D5`; [Screen layouts](screen-layouts.md)): `0x001B44A0` points them at `0x01E0CF90`, `0x01E0CF94` and `0x01DF6DE0` (`0x001B4551`-`0x001B4574`); `0x001B5210` reads the third (`0x001B5210`) |
| `+0x300` | `void*` | italicScale |  |
| `+0x308` | `void*` | shadowAlphaMul |  |
| `+0x310` | `u8[104]` | tail | no instruction in the table reaches it (the constructor's last store is the slot clear ending at `+0x2F8`) |

The `0xC0`-byte pools built by `0x001B36D0` and `0x001B3540` open the same way: a vector `{begin, end, cap}` with its
allocator at `+0x18`, an EASTL map at `+0x20` (allocator at `+0x50`), a second map at
`+0x58` (allocator at `+0x88`, `0x001B3783`-`0x001B37BF`), a lock at `+0x90`¹, the flag byte the
constructor was given at `+0xB8`², and the capacity, which goes to `0x001B5DE0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005CC8A0`, `0x001B37C2` |
| ² | `0x001B37CE` |
| ³ | `0x001B37D5`-`0x001B37DB`; `0x001B36F5`-`0x001B3766`, `0x001B3565`-`0x001B35D6` |

</details>

Each of those allocators holds the vtable `0x00902720`, the only thing `0x001EDF00` stores¹;
the names passed to it, `EASTL vector`² and `EASTL set`³, are not kept
([EASTL strings and containers](../Third-Party-Libraries/eastl-strings-and-containers.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EDF00`-`0x001EDF0D` |
| ² | `0x008C5F58`, `0x001B3710` |
| ³ | `0x008F3CB0`, `0x001B371D` |

</details>

### The atlas files

Each of the 62 shipped `<name>.dds.phyre` atlases is a Phyre cluster: the u32 at `+0x00` is `0x50485952` ("PHYR"),
the one at `+0x0C` is `0x44583131` ("DX11"), and the cluster names one `PTexture2D` asset,
`ArtData/font/<folder>/<name>.dds`. The u32 at
`+0x50` is the pixel data size, and the pixels are the last that many bytes of the file, after a header of 2,524 to
2,535 bytes. Every atlas's width and height are the `.dat` header's `atlasW` and `atlasH`:

| Format (class name after `PTexture2D`) | Bytes a pixel | Atlases |
|---|---:|---|
| `A8` | 1 | 45 |
| `ARGB8` | 4 | 17: `font_bookman` in all five folders, the six `font_stf_*` in `jp` and `us` |

The rows are stored bottom row first: a glyph record's `atlasY` counts from the top, and its row *y* is stored row
`atlasH - 1 - y`. Measured over the shipped files:

- read that way, all of an atlas's ink (the A8 value, or the last byte of an ARGB8 pixel) lies inside the glyph
  rectangles in 59 of the 62 files, and 99.85 % in the two `font_stf_as` files and 99.46 % in `us/font_venus`;
- read top row first, 43 files have ink outside them;
- in `us/font00` (2,048 x 1,980), the ink of `.`, `,` and `_` has its centre at rows 38.5 to 44.6 of the 55-row cell,
  and that of `'` and `^` at rows 17.1 to 21.0.

The draw loop `0x002A9F00` passes the glyph's pixel rectangle, `atlasX` to `atlasX + cellW` and `atlasY` to
`atlasY + cellH`¹, to `0x0017F7C0`. The completion `0x001B6230` takes the `PTexture2D` instance
(class `0x02CBB900`) from the loaded cluster's `+0x38` list and hands the font a pointer into the cluster's instance
data for it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002AA5C7`-`0x002AA647` |
| ² | `0x001B62A5`-`0x001B6332` |

</details>

### The font object

`0x001B4D70` allocates `0x120` bytes¹ and builds the font with `0x001FC060`², which takes the
header's values as arguments and stores each.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B4E73` |
| ² | `0x001B4EC5` |

</details>

`Font` (`0x120` bytes, offsets from the start of the font):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u32` | fontId | header `+0x00` (`0x001FC089`) |
| `+0x004` | `u8[4]` | pad04 | not written by the constructor `0x001FC060`; `0x00210EC0` allocates the font (`0x001B4E73`) |
| `+0x008` | `void*` | atlas | the atlas texture: 0 from the constructor (`0x001FC08D`), set by `0x00213560` from the atlas completion `0x001B6230` (`0x001B6332`); read by `0x006B5C70` only, when `0x001E9D20` copies it into the open batch's `+0x08` (`0x001E9E90`) |
| `+0x010` | `void*` | shadow | the shadow atlas texture: 0 (`0x001FC091`), set by `0x00213540` from `0x001B6110` (`0x001B6212`); read by `0x005C5310` only, into the batch's `+0x10` (`0x001E9EA0`) |
| `+0x018` | `u32` | glyphCount | header `+0x04` (`0x001FC095`); `0x001FDF80` compares it with glyphsCount |
| `+0x01C` | `u32` | metricA | header `+0x20` (`0x001FC09F`); the space width: returned by `0x001FDDC0` when `0x001E9840` is asked for 1, as for the space token `0x04` (`0x002ACBFD`) |
| `+0x020` | `u32` | metricB | header `+0x24` (`0x001FC0A9`); the blank width: returned by `0x001F49E0` when `0x001E9840` is asked for 0, as for the blank token `0x01` (`0x002ACC04`) |
| `+0x024` | `u32` | atlasW | header `+0x08` (`0x001FC0AC`); read by `0x00225690` only, which the emitter `0x001E8070` calls to turn a glyph's x into u = x / atlasW (`0x001E815E`) |
| `+0x028` | `u32` | atlasH | header `+0x0C` (`0x001FC0B0`); read by `0x0079E3C0` only, for v = (atlasH - y) / atlasH (`0x001E817A`, `0x001E81A5`) |
| `+0x02C` | `u32` | cellW | header `+0x10` (`0x001FC0B8`) |
| `+0x030` | `u32` | cellH | header `+0x14` (`0x001FC0C2`) |
| `+0x034` | `f32` | scale | header `+0x18` (`0x001FC0CE`); returned by `0x001FDDB0`, which `0x001E9BF0` calls (`0x001E9BFC`) |
| `+0x038` | `u8[8]` | glyphsPad | map of the glyph records by key, filed by `0x001FDCC0` and looked up by `0x001FDEC0` (`0x001FC0E4`); not written by the constructor |
| `+0x040` | `void*` | glyphsHeadA | header node, first word: 0 (`0x001FC0F3`), then the header itself (`0x001FC111`) |
| `+0x048` | `void*` | glyphsHeadB | header node, second word: 0 (`0x001FC0F6`), then the header itself (`0x001FC114`) |
| `+0x050` | `void*` | glyphsRoot | root node: 0 when empty (`0x001FC0FA`, `0x001FC118`); `0x001FC580` starts here (`0x001FC587`) |
| `+0x058` | `u8` | glyphsHeadFlag | 0 (`0x001FC11C`) |
| `+0x059` | `u8[7]` | glyphsPad21 | zeroed by the qword store at `0x001FC0FE` |
| `+0x060` | `u32` | glyphsCount | entries: 0 (`0x001FC120`); `0x001FD010` raises it (`0x001FD0BB`, `0x001FD14E`) |
| `+0x064` | `u8[4]` | glyphsPad2C | not written by the constructor |
| `+0x068` | `void*` | glyphsAlloc | vtable `0x00902720` from `0x001EDF00` (`0x001FC10C`); the name "EASTL map" (`0x008F4120`) is dropped |
| `+0x070` | `u8[8]` | kerningPad | map of the kerning pairs, filed by `0x001FDC10` and looked up by `0x001FDDD0` (`0x001FC134`); not written by the constructor |
| `+0x078` | `void*` | kerningHeadA | header node, first word: 0 (`0x001FC143`), then the header itself (`0x001FC161`) |
| `+0x080` | `void*` | kerningHeadB | header node, second word: 0 (`0x001FC146`), then the header itself (`0x001FC164`) |
| `+0x088` | `void*` | kerningRoot | root node: 0 when empty (`0x001FC14A`, `0x001FC168`) |
| `+0x090` | `u8` | kerningHeadFlag | 0 (`0x001FC16C`) |
| `+0x091` | `u8[7]` | kerningPad21 | zeroed by the qword store at `0x001FC14E` |
| `+0x098` | `u32` | kerningCount | entries: 0 (`0x001FC170`) |
| `+0x09C` | `u8[4]` | kerningPad2C | not written by the constructor |
| `+0x0A0` | `void*` | kerningAlloc | vtable `0x00902720` from `0x001EDF00` (`0x001FC15C`); the name "EASTL map" (`0x008F4120`) is dropped |
| `+0x0A8` | `u8[8]` | expansionPad | map of the expansion lists by key, filled by `0x001FDB90` and `0x001FDB50` and found by `0x001FDD60` (`0x001FC184`); not written by the constructor |
| `+0x0B0` | `void*` | expansionHeadA | header node, first word: 0 (`0x001FC196`), then the header itself (`0x001FC1B4`) |
| `+0x0B8` | `void*` | expansionHeadB | header node, second word: 0 (`0x001FC199`), then the header itself (`0x001FC1B7`) |
| `+0x0C0` | `void*` | expansionRoot | root node: 0 when empty (`0x001FC19D`, `0x001FC1BB`) |
| `+0x0C8` | `u8` | expansionHeadFlag | 0 (`0x001FC1BF`) |
| `+0x0C9` | `u8[7]` | expansionPad21 | zeroed by the qword store at `0x001FC1A1` |
| `+0x0D0` | `u32` | expansionCount | entries: 0 (`0x001FC1C3`) |
| `+0x0D4` | `u8[4]` | expansionPad2C | not written by the constructor |
| `+0x0D8` | `void*` | expansionAlloc | vtable `0x00902720` from `0x001EDF00` (`0x001FC1AF`); the name "EASTL map" (`0x008F4120`) is dropped |
| `+0x0E0` | `void*` | atlasNameBegin | atlas name &lt;name&gt;.dds.phyre (`0x001FE080`, `0x001B4FB8`), first character; the empty string `0x02EBA2E0` from the constructor (`0x001FC1F5`); `0x001FDF10` copies the name for the request |
| `+0x0E8` | `void*` | atlasNameEnd | end of the characters; `0x02EBA2E0` when empty (`0x001FC1FC`) |
| `+0x0F0` | `void*` | atlasNameCap | end of the buffer; `0x02EBA2E1` when empty (`0x001FC20A`) |
| `+0x0F8` | `void*` | atlasNameAlloc | vtable `0x00902720` from `0x001EDF00` (`0x001FC1E9`); the name "EASTL basic_string" (`0x008F6600`) is dropped |
| `+0x100` | `void*` | shadowNameBegin | shadow name &lt;name&gt;_shadow.dds.phyre (`0x001FE020`, `0x001B4FF3`), first character; `0x02EBA2E0` when empty (`0x001FC239`); `0x001FDE60` copies the name for the request |
| `+0x108` | `void*` | shadowNameEnd | end of the characters; `0x02EBA2E0` when empty (`0x001FC240`) |
| `+0x110` | `void*` | shadowNameCap | end of the buffer; `0x02EBA2E1` when empty (`0x001FC247`) |
| `+0x118` | `void*` | shadowNameAlloc | vtable `0x00902720` from `0x001EDF00` (`0x001FC234`); the name "EASTL basic_string" (`0x008F6600`) is dropped |

### Kerning between two glyphs

`0x001FDC10` files a pair as `kern[right][left] = adjust` in the font's map at `+0x70`¹. While
drawing, `0x002AC2F0` looks a pair up for every glyph that has a kerning code point and follows another glyph²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FDC15`, `0x001FDC45` |
| ² | `0x002AC518`-`0x002AC52F` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x001E9780` passes the previous glyph's code point and the current one to `0x001FDDD0`. | `0x001E9797` |
| 2 | `0x001FDDD0` looks up `kern[current][previous]` and returns the adjustment, or 0. | `0x001FDDE6`, `0x001FDE24` |
| 3 | `0x0017F8E0` returns `ceil(adjust / scale)`, or the raw adjustment when the byte `0x01F811E0` is set. | `0x001E9C17`, `0x0017F908`<br>`0x001E9BE4`-`0x001E9C1C` |
| 4 | The draw loop `0x002A9F00` adds it to the pen before the glyph. | `0x002AA0D2`-`0x002AA0E8` |

The lookup takes the previous glyph's code point whatever font it came from¹, so a glyph from another font
can still be the left half of a pair.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E9780` |

</details>

So the authored pairs apply as authored. The current glyph then becomes the previous one¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017FAE0`, `0x002AC546` |

</details>

### Expansion lists

An expansion list remaps glyph indices for one piece of text. The key of each list is `0x00674A00` of a three-part path,
`event\<folder>\<name>` or `plan_map\<folder>\<name>`¹: a hash starting at `0x1505` that multiplies by 33
and adds each character, with bit `0x80000000` cleared².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B6350` |
| ² | `0x00674A03`-`0x00674A23` |

</details>

`0x001B6350(object, id, flag, name, value)` first looks through the pending vector `+0x250` for an entry
whose dword `+0x04` is the id and whose byte `+0x10` is the flag byte. When it finds one it adds
nothing and jumps to the empty stub `0x0016D6A0` with the message "Font param status has been set
loading before"¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B635D`-`0x001B6396`, `0x001B63F1`-`0x001B6407` |

</details>

Otherwise it takes a record from `0x001BA860(object + 0x190)` and fills it: byte `+0x00` = 1, qword
`+0x08` = 0, dword `+0x14` = the hash `0x00674A00` gives for the name, dword `+0x04` = the id, byte
`+0x10` = the flag and dword `+0x18` = the fifth argument¹. When the end
`+0x258` is below the capacity `+0x260` the end moves on by 8 and the record's address is stored at the
old end, unless that is null²; otherwise
`0x001AB570(vector, end, address of the record pointer)` is called³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B6398`-`0x001B63D2` |
| ² | `0x001B63D5`-`0x001B63EC` |
| ³ | `0x001B640C`-`0x001B6414` |

</details>

When text is drawn, `0x001E9D20` binds the
running font and the list for the text's key to the text context¹. `0x001FDD60` finds that list in the
font's map at `+0xA8`, the one the `.fex` reader fills, and returns 0 when the key has no list².
`0x001E9860` then reads glyph `list[index]` instead of `index`; an index at or past the list's end gives a null glyph,
as does a context with no font³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E9DB9`-`0x001E9DD5` |
| ² | `0x001E9DD0` |
| ³ | `0x001E9866`, `0x001E987E`, `0x001E9890` |

</details>

### Glyph advances

For each glyph `0x002AC2F0` computes the advance:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `ceil(advance / scale)` from the glyph record, or the raw advance when the byte `0x01F811E0` is set or no font is bound. A glyph with no record uses bits `0x1F00000000` of the font sheet's glyph entry. | `0x0017F9C0`, `0x001E9BD0`<br>`0x001E9BE4`-`0x001E9C1C`<br>`0x002AC4F6`-`0x002AC504` |
| 2 | Plus the letter spacing `state + 0x4C`. | `0x002AC507` |
| 3 | Plus 1.5, or 0.5 when `0x00254A10` returns 0, for glyphs marked by bit `0x80000000` of the sheet entry while the float `state + 0x40` is non-zero. | `0x002AC4B8`-`0x002AC4DF` |

The advance and kerning are then scaled by the text size `state + 0x34` and the x scale `state + 0x38`¹. The `0F 4` code overrides the advance of the next glyph only ([Text codes](text-codes.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002AC54B`-`0x002AC5A6` |

</details>

### Why digits line up

`0x002AE610`, which draws numbers, measures the glyph for `0` once before its loop¹. Each
character of the number is drawn at a copy of the pen, and the pen then moves by that one width²,
whatever the digit. The shipped fonts agree: every `font00` gives the ten digits one advance, 23 in `us`, 24 in `jp`,
`ch` and `cn`, and 26 in `kr`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002AE7B7`-`0x002AE7EA` |
| ² | `0x002AEA4C`-`0x002AEA59` |

</details>

`0x003EFD00` writes the digits, padded on the left with `0` or a space¹. It writes no minus sign:
a negative value gives only the padding².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EFD59`-`0x003EFD82` |
| ² | `0x003EFD20` |

</details>

### Character mapping

The text code reaches the font sheet through `0x0039C4A0(alt)`, which returns `[0x02AEE808]` when `alt` is non-zero
and that pointer is set, and `[0x02AEE800]` otherwise. `0x0039C4A0` has 24 callers; among them are the character mapping `0x002AC2F0`, the
number writer `0x002B3770`, the encoders `0x002B5AB0` and `0x002B5A20`, the text drawers `0x002AC5F0`, `0x002AE610` and
`0x002B0280`, and the font pack binder `0x0039C150`.

Two more lookups sit beside it: `0x0039C100()` returns entry `[0x02AEE894]` of the 26-entry table `0x02AEE898`, and
`0x0039C120(n)` entry n - 1 with n clamped to 1-26; the battle menu's `0x0027E530` reads both.

The font pack binder fills that table when the language test `0x00254A10` is false. For n = 1 to 26 it calls
`0x0039C4A0(0)` and `0x002B58F0(buffer, 0x20, n, 0, 1, 0)`, takes the buffer's third byte less `0x20` as an index into the
8-byte entries that `0x0020E600` gives for the dword `+0x0C` of `0x0039C4A0`'s answer, and stores the entry's first dword
under mask `0x01F00000`, shifted right 20, less 2, or 0 when that is negative. `0x02AEE894` takes the n, 1 to 26, of
each value larger than every one before it, starting from 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0039C2DF`-`0x0039C395` |

</details>

So `0x0039C100()`, which uses that n as an index from 0, returns the width of the letter after the widest one, and not
the greatest width. The battle menu's target list places its letters with that value¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0027E530` |

</details>

The index is used signed, and the answers of `0x0039C4A0` and `0x0020E600` are used with no null test¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0039C355`-`0x0039C363` |

</details>

The font a code is drawn with is a slot of the font manager: two-byte codes whose lead is at least `[0x01E0CDF8]` use
the context's index `+0xA6`, the place of its glyph sheet in `0x02AEE810`, and other codes index 0, or 7 with the
context's bit `0x800` in `0x002AC2F0` (0 in the drawer `0x002B0280`; `0x0017FD30`, `0x001E9D20`). font00 takes the first empty slot, 0,
fontex_subtitle slot 7 for locale ids 1 to 6 and 9, and fontguide, fontquest and fonttutorial the first empty slot, filed by the screen as
it registers its sheet ([Font files](fonts-files.md), Which text fonts 1, 3, 4, 5 and 6 draw).

`0x002AC2F0` turns a text code into a glyph index:

- A byte `0x20` or above is index `byte - 0x20`¹.
- A lead byte `0x10`-`0x1F` and the next byte are index `table[lead & 0xF] + second - 0x20`².
  The table is `0x00916570`, or `0x009165B0` for locale ids 7, 8 and 11³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002AC37C` |
| ² | `0x002AC38D`-`0x002AC3BC` |
| ³ | `0x002AB7D0` |

</details>

Numbers reach the font through the font sheet's two character maps¹: the first maps `0`-`9`
to the `font00` digits and the second to the full-width digits.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002AE77C`, `0x002AE861` |

</details>

The same maps turn plain characters into text codes. Each holds one `u16` code per character from `0x20`; a code of
`0x20`-`0xFF` is written as one byte and any other as two:

- `0x002B5AB0(out, ascii, n)` encodes up to `n` characters with the first map, writing a space as the token `0x04`
 ¹; the Brightness row and the title's text consumer use it².
- `0x002B5A20(out, size, plus, fullwidth)` writes the code of `+` (`plus` set) or `-` from the first map, or the second
  with `fullwidth`, and its terminator.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002B5B2A` |
| ² | `0x0023B5C6`, `0x00393B5B` |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Folder | Fonts listed |
|---|---:|
| `jp` | 17 |
| `us` | 12 |
| `ch`, `cn`, `kr` | 11 each |

| | |
|---|---|
| `.dat` files | 63; 62 named by a list (not `us/fontex_expand`) |
| flag word over the 62 | 0 in 26, 1 (kerning) in 24, 2 (expansion) in 11, 3 in 1 |
| `.ker` files | 34, 25 requested |
| `.fex` files | 14, 12 requested |
| glyph records | 22,440 in the 62 listed `.dat` files |
| kerning pairs with both glyphs in their own font | 12,363 of the 26,816 requested, 8,167 of them non-zero |
| font ids | font00 1, fontex_expand 2, fontex_subtitle 3, fontguide 4, fontquest 5, fonttutorial 6, fontmonster 7, font_venus 11, font_bookman 13, font_iwa_g12 14, font_square 15, font_stf 17-22 |

The `fontex_expand` lists are mostly `plan_map` keys (449 of 482 in `jp`) and the `fontex_subtitle` lists mostly
`event` keys (164 in `jp`). The `fontmonster` lists are keyed by no `event` or `plan_map` path: each key is the hash of
`handbook_monster<NNN>.txt`, the font name `0x00575710` gives Bestiary text bundle `NNN` (`0x00575782`-`0x005757B3`, format
string `0x00D23770`): 14 lists in `jp`, 7 in `kr` and `cn`, 6 in `ch`.

No `us` font asks for a `.fex`, so `us` text always draws glyphs by their own index. The two `us` files that are not
requested, `fontex_expand.fex` and `fontex_subtitle.fex`, are 12-byte `{key, index, value}` triples, 9,032 and 11,481 of
them.

</details>

## Loader behaviour

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The checks enforce nothing. Each test passes its result and message to `0x0016D6A0`, which returns at once (for example `0x001B4F69`-`0x001B4F7B`, `0x001B52D5`-`0x001B52E7`, `0x001B4CF1`-`0x001B4D1C`), so loading goes on whatever a test finds. |   |
| 2 | Short records are read past their end. The builder reads the `.dat` header's `0x28` bytes without testing the file's size and then a whole `0x24`-byte glyph record while any byte remains. The `.ker` reader does the same with its 12-byte pairs, and the `.fex` reader with each chunk's 8-byte key and count. | `0x001B4DEE`-`0x001B4E29`<br>`0x001B4ED2`, `0x001B4F4E`<br>`0x001B52A9`, `0x001B52C6`<br>`0x001B4C94`, `0x001B4CEB` |
| 3 | Counts are trusted. A `.dat` header's `glyphCount` bounds nothing: the builder files records to the end of the file, and only the unenforced test `0x001FDF80` compares the two. | `0x001B4F6C` |
| 3 | A `.fex` chunk's count sets how many values are read, with no test against the file's end, so a count too large reads past the end, and a count of 0 or below reads no value. For a new key the list is sized before that test, with the count taken as unsigned, so a negative count asks for a list of over 2,147,483,647 entries. | `0x001B4CA6`, `0x001B4CBE`-`0x001B4CE9`<br>`0x001FDFAE`-`0x001FDFCA` |
| 4 | Read this way, the two unrequested `us` `.fex` files would take their first key as a count and run about 2.3 GB past the end. |   |
| 5 | The `.fex` reader refuses a key already loaded and stops there, without freeing the file. It also leaves the request unfreed: the jump from `0x001B4D11` passes over `0x001B4D21`-`0x001B4D44`. | `0x001B4CBA`, `0x001B4D03` |
| 6 | A `.dat` flag bit asks for its file without checking that it exists; no shipped flag asks for a missing file. |   |
| 7 | A missing atlas file, or a cluster without a `PTexture2D` instance, is not reported: the completion `0x001B6230` skips the store and the font keeps atlas 0. The font is built and its text laid out, but the flush skips its batch, so its glyphs are never drawn ([Text drawing](text-drawing.md)). | `0x001B629F`, `0x001B62C0` |
| 8 | Each reader finds its font by the request's id `+0x30` in the manager's map `+0x28`. With no font of that id, or a null font, it reads nothing; with no file data `+0x20` it skips the reading. | `0x001B4C71`-`0x001B4C81`, `0x001B5292`-`0x001B529E`<br>`0x001B4C8E`, `0x001B52A7` |
| 9 | Those paths, and a reading that ends normally, free the file data, zero `+0x20` and `+0x28` and free the request in the pool `+0xD0`. The completions `0x001B6030` and `0x001B6080` call the readers only while the manager `[0x01F81200]` exists. | `0x00210EB0`<br>`0x002124C0`<br>`0x001B4D21`-`0x001B4D44`, `0x001B52EC`-`0x001B530F`<br>`0x001B604A`, `0x001B609A` |
| 10 | A repeated `.ker` pair does not stop its reader: `0x001FDC10` overwrites the adjustment already filed for the same two code points, so the last one in the file applies. | `0x001FDC5C`-`0x001FDC66` |

## Modding notes

- To kern a new pair, add `{left, right, adjust}` to the font's `.ker` and set bit `0x1` of the `.dat` flag word.
- A glyph needs a `kernCp` other than -1 to take part in kerning.
- A replacement digit glyph should keep the width of `0`, because every digit is spaced by it.
- The `scale` float divides the advance and kerning values of the font only while the byte `0x01F811E0` is clear.
  Start-up sets the byte¹, and the values are then used undivided.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022A113`-`0x0022A120` |

</details>

## Related

- [Text codes](text-codes.md) - the codes that set size, spacing and the next glyph's advance.
- [Menus](menus.md) - the screens that draw this text.
- [Font files](fonts-files.md) - every shipped font data file with its `.dat` header.
- [Font glyphs](fonts-glyphs.md) - every glyph record of every `.dat`.
- [Font kerning pairs](fonts-kerning.md) - every pair of every `.ker`.
- [Font expansion lists](fonts-expansion-lists.md) - every list of every `.fex`, with its path.
