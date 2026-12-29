[Home](../../README.md) / [Graphics](README.md) / Bone trails

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Bone trails: the ribbon trails drawn behind weapon bones, from the model descriptor to the triangle strip | system | Graphics | Visual effects / Effect Elements And Drawing | The trails a model's trail section asks for: the 0x50-byte descriptor naming a bone and four colours, the authored command that switches trails on and off through the record hierarchy, the sixteen-entry pool, the per-frame sampling of each bone's base and tip into sixteen-sample histories with a fade of two frames in and five out, and the draw that hands the histories to a VU1 program which emits a textured, alpha-blended triangle strip, two vertices a sample. | 0x00520160, 0x00425E70, 0x003E6770, 0x0042F250, 0x02CA8420, 0x0051C270, 0x0051CC30, 0x0051CC10, 0x0051BC10, 0x0051CDC0, 0x0051C380, 0x0051C3C0, 0x0051BC70, 0x00422170, 0x003711D0, 0x005409C0, 0x0053F490, 0x003A35E0, 0x01F2A220 |

## What the player sees

A swung weapon leaves a short coloured ribbon that follows the blade and fades toward its tail. A few summons and one
monster have trails on other bones. A trail fades in over two frames when a command in the character's motion turns it
on and fades out over five when it turns off, and it fades with its character.

A model's own data lists up to four trails, each naming the bone it follows and four colours. When an authored command
turns trails on, the order is passed from the character down to the weapon in its hand, and the game opens one trail
for each entry in the list it finds there.

## How it works

### The descriptor

A model asks for trails in its model block, the block a render record holds at `+0x400`. `0x003E6770` finds the trail
section through the block's offset word `+8`, reads a `u32` count, caps it at four, and walks `0x50`-byte descriptors
from section `+0x10`. The descriptor is copied whole into the trail entry at `+0x370`:

| Descriptor | Entry | Use |
|---|---|---|
| `+0x00` u8 | `+0x370` | non-zero binds an image stored after the descriptors (`0x003E6D80`) instead of the engine's own |
| `+0x02` u16 | `+0x372` | the bone sampled |
| `+0x04` u32 | `+0x374` | written by `0x003E6770`: the owning render-record index |
| `+0x08` f32 | `+0x378` | uploaded to the program |
| `+0x0C` f32 | `+0x37C` | copied to entry `+0x14` each update and uploaded |
| `+0x10` u32[16] | `+0x380` | four colours of four components, uploaded |

`0x003E6D80(record)` answers the address of the trail section, the model block `+0x400` plus its word `+8`, formed in 32
bits¹, or 0 when the block is null or the word is 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E6D98`-`0x003E6D9A` |
| ² | `0x003E6D80`-`0x003E6D9F` |

</details>

### Switching trails on and off

- Authored presentation command `0x11` of the bank `0x0041D6C0` registers¹ stores the command's byte `+2` in
  render record `+0x3D0` and sets bit `0x1000000` of `+0x294` ([Authored presentation commands](authored-presentation-commands.md)).
- The record pass `0x00427DE0` sees bit `0x1000000`² and calls `0x00425E70(record, byte +0x3D0)`, which runs `0x003E6770`
  on the record and its first child `+8`, then through `0x0042EF90` on the rest of the tree
 ³. A command addressed to a character reaches the weapon in
  its hand this way.
- `0x0042EF90` calls `0x0042BDD0`, which runs `0x003E6770` with the same value, on that child's children and on its
  following siblings `+0xA`, each with every record below it. `0x00425E70` does nothing for a record index of -1
 ⁴.
- On: when the record's first trail handle `+0x438` is `0xFFFF`, `0x003E6770` creates one entry per descriptor
 ⁵ and stores the handles at `+0x438`-`+0x444`. Otherwise it creates nothing.
- Before each create it writes the record's index word, sign-extended, into the descriptor's `+4` in the model block
 ⁶. It stores what `0x0051CC30` returns, 0 when the pool is full⁷; handle slots past
  the count keep their values. A 0 stored at `+0x438` is not `0xFFFF`, so a later on-command creates nothing until an
  immediate release has reset the slots.
- Both paths need the trail section: with no model block or an offset word `+8` of 0, `0x003E6770` creates and
  switches off nothing⁸.
- With a value of 0 it first clears bit `0x1000000` of `+0x294` when that bit is set and byte `+0x3D0` is non-zero
 ⁹, so an on-command still waiting for the record pass is dropped.
- Off: it calls `0x0051CC10` for each handle that is not `0xFFFF` and stores nothing, so the handles stay in place. A
  stale handle other than 0 is harmless: every pool routine compares it with the entry's own `+0`.
- A handle of 0 from a full pool matches entry 0 while that entry is free (its `+0` is 0). `0x003E74C0` passes it to
  `0x0051BC10`, which then lowers the live count and unlinks entry 0 again through the `+0x18` and `+0x20` it kept
  from its last time in the list¹⁰.
- `0x0042F250(record index)` is a second off path: it clears bits `0x40000` and `0x80000` of `+0x290`, sets bit `0x100000` and calls
  `0x003E6770(record, 0)` as a tail jump¹¹. It does nothing for an index of -1 or a record
  whose `+0x284` is 0¹².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00520160` |
| ² | `0x0042858C` |
| ³ | `0x00425EB7`-`0x00425F15` |
| ⁴ | `0x00425E90`-`0x00425E94` |
| ⁵ | `0x0051CC30` |
| ⁶ | `0x003E6810`-`0x003E6813` |
| ⁷ | `0x003E682A` |
| ⁸ | `0x003E6783`-`0x003E679B`, `0x003E67D3` |
| ⁹ | `0x003E679E`-`0x003E67BB` |
| ¹⁰ | `0x003E74D6`-`0x003E74E0`, `0x0051BC21`-`0x0051BC65` |
| ¹¹ | `0x0042F279`-`0x0042F290` |
| ¹² | `0x0042F250`-`0x0042F277` |

</details>

`0x0051CC10` only clears the entry's on byte `+4`; the entry keeps updating and drawing while it fades and frees itself at
zero. `0x0051BC10` frees an entry at once. `0x0051CDC0` stores the character's opacity in `+8`, and `0x0051C380`, called from
`0x004213E0` and `0x00421280`, writes the two flag bits of byte `+5`.

`0x0051BC10(handle)` changes nothing when the entry's `+0` is not the handle. Otherwise it zeroes `+0`, lowers the live
count `0x02CA8400` by one and unlinks the entry, moving the list head `0x02CA8408` or tail `0x02CA8410` when the entry was
first or last; the entry's own `+0x18` and `+0x20` keep their values¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051BC21`-`0x0051BC65` |

</details>

`0x0051C380(handle, v)` stores `(+5 & (v >> 2)) | (v & 3)` and returns 1, or returns 0 without writing for a stale
handle¹. `0x00421280` gives it 4 or 6, which clear or set bit `0x2` (do not draw), and
`0x004213E0` 8 or 9, which clear or set bit `0x1` (do not update), for each of the record's four handles that is not
`0xFFFF`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051C392`-`0x0051C3B1` |
| ² | `0x0042135F`, `0x0042138F`, `0x004214F5`, `0x0042152F` |

</details>

When `0x0051C380` returns 0, `0x004213E0` calls `0x0051BC10` with the same handle, which makes the same test (`0x0051BC21`, as
`0x0051C392`) and so frees nothing, and sets the slot to `0xFFFF`¹: only
that reset takes effect.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004214FA`-`0x00421505`, `0x00421534`-`0x0042153F` |

</details>

`0x003E70F0(record, v)`, from `0x0042CBF0` and `0x0042D050`, passes the opacity to each of the record's
four handles that is not `0xFFFF`¹. `0x003E74C0(record)` frees each such entry at once² and sets its handle to `0xFFFF`; `0x003E6890` broadcasts it over the record tree
(`0x00425F40` with 0).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051CDC0` |
| ² | `0x0051BC10` |

</details>

### The pool

`0x0051C270` allocates `0x3C00` bytes, sixteen entries of `0x3C0`, at `[0x02CA8420]`, clears every handle and zeroes the
header: live count `0x02CA8400`, flag byte `0x02CA8402`, serial `0x02CA8404`, list head `0x02CA8408` and tail `0x02CA8410`. It
builds the parameter template at `0x02CA8A90`¹ and binds the engine's trail image from `0x01F2A220`.
The only instruction that stores to `0x02CA8402` writes 0², so both tests of `entry +5 | 0x02CA8402` below³ depend on the entry's `+5` alone.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005409C0` |
| ² | `0x0051C341` |
| ³ | `0x0051BE44`, `0x0051C454` |

</details>

The order is the image, the template, then the pool¹. It allocates only while `[0x02CA8420]` is
null, under arena 6 (`0x0036C1D0(6, 6)` and `0x0036C140` around `0x0036A100(0x3C00)`, `0x0051C2FF`-`0x0051C321`); every call
clears the handles and the header again². The flag byte is cleared with a 16-bit store,
which also zeroes `0x02CA8403`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051C276`-`0x0051C2F3` |
| ² | `0x0051C32D`-`0x0051C36C` |
| ³ | `0x0051C341` |

</details>

The image is 64 × 64 with 256 colours. `0x0051C270` keeps the texture's handle from `0x00184140` in `0x02EBA478`¹ and the palette's from `0x001837A0` in `0x02EBA470`²; `0x0051BC70` binds them to GS
addresses `0x2A00`³ and `0x2E00`⁴ through `0x002D7E00`.
`0x00184140` gets the pixels at `0x01F2A220` + word `+2` and the width `1 << byte +0xB` and height `1 << byte +0xC`,
each twice; `0x001837A0` gets the palette at `0x01F2A220` + word `+2` + word `+4`, `0x100` and 1⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051C2C6` |
| ² | `0x0051C2EC` |
| ³ | `0x0051BFD6` |
| ⁴ | `0x0051BFEA` |
| ⁵ | `0x0051C276`-`0x0051C2E0` |

</details>

`0x0051CC30` takes the first entry whose handle is 0; with no entry free it returns 0 and the trail is not made. It sets
the handle to `serial << 8 | slot` (the serial wraps to 1 above `0xFFFFFF`), on = 1, opacity 1.0, `+0xC` = 20.0, fade
0, copies the descriptor, clears the histories, takes the first sample and appends the entry to the list.

In detail¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051CC64`-`0x0051CDA2` |

</details>

- It raises the live count `0x02CA8400`. The `u16` store of 1 at `+0x04` also clears the flags `+0x05`, and the `u64`
  store of 0 at `+0x10` also zeroes param14 `+0x14`.
- The descriptor's `0x50` bytes go to `+0x370`-`+0x3BF`, and the histories cleared are the `0x100` bytes at `+0x30`,
  the `0x100` at `+0x130` and the `0x140` at `+0x230`.
- The first sample is `0x00422170(record, bone +0x372, +0x130, +0x30)`, taken only when the record index `+0x374` is
  not -1, the render record `[0x022C6F28] + index × 0x740` is not null and its `+0x284` is not 0
 ¹.
- The samples byte `+0x06` and the alternator `+0x07` are set to 1 whether or not the sample is taken
 ². It returns the handle³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051CD23`-`0x0051CD5E` |
| ² | `0x0051CD63`, `0x0051CD77` |
| ³ | `0x0051CD99` |

</details>

### Sampling a bone

`0x00422170(record, bone, base out, tip out)` resolves the record's model instance and calls `0x003711D0`, or `0x003712C0`
when the instance's first byte has bit `0x80`. `0x003711D0` refuses a bone at or past the skeleton's count, copies the
bone's world position (`+0xB0` of its `0x290`-byte runtime record) as the base, and builds the tip by putting
`(length, 0, 0, 1)` through the bone's matrix at `+0x80`.

`0x003712C0` is a jump to `0x003736D0` for a kind-2 skeleton (dword `+0x9C` = 2) and answers 0 for any other¹. `0x003736D0` answers 0 with nothing behind the handle `+0xA0` or a bone at or past the word
`+0x88`. Otherwise it copies the bone's `+0xB0` to `+0xBF` as the base, puts `(length, 0, 0, 1)` through the matrix
`+0x80` for the tip, the length read by `0x004092A0` from the entry `0x00409270` gives for the bone's word `+0x27E`, and
answers 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003712C0`-`0x003712CC` |
| ² | `0x003736EB`-`0x003737A0` |

</details>

`0x00422170` returns 0 without sampling when the record's `+0x18` is -1 or the instance
`0x002ED570([unit + 0xD98], +0x18)`, the unit being `0x0020E600(record +0x10)`, is null¹, and
otherwise returns what the callee returns. `0x003711D0` returns 0 when the block its handle `+0xA0` resolves to is
null² or the bone is not below the instance's signed word `+0x88`, the count³,
and 1 after the tip⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0042218F`-`0x004221B2` |
| ² | `0x003711FF` |
| ³ | `0x00371215`-`0x00371223` |
| ⁴ | `0x00371298` |

</details>

The runtime records are the block the instance handle `+0x84` resolves to¹; `length` is the float at `+0x74 + 0x4C × n` of the other block, the one handle `+0xA0` resolves to², with `n` the word `+0x27E` of the bone's runtime record³. A trail runs
along the bone's x axis for that length.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00371227`-`0x00371239` |
| ² | `0x003711EB`-`0x00371215` |
| ³ | `0x0037123C`-`0x00371276` |

</details>

### The update

`0x0051C3C0` walks the list once a frame. For each entry:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It skips the entry when bit `0x1` of `entry +5 \| 0x02CA8402` is set. |   |
| 2 | When the alternator `+7` is set or `0x001EDDA0` returns 1, the sample count rises to at most 16 and the three histories shift down one slot. `0x001EDDA0` returns 0 only while the 60 fps flag `0x01F82E38` is set and `0x01DFE0C0` is 0, so at 30 fps the histories shift every frame and at 60 fps every second frame. The alternator flips every update. |   |
| 3 | It samples slot 0 again when the owner record is live. |   |
| 4 | It measures how far the tip and the base moved since the last sample, and the angle between the blade directions now and one sample ago (`0x0046F460`, an arccosine table), stored at `+0x330`. |   |
| 5 | It stores a unit direction in direction slot 0: from the tip toward half-way back along its last step, displaced by that step turned a quarter turn about the swing axis and scaled to `0.2 × tip distance × angle`. | `0x00202E10` |
| 6 | Tip `w` = `max(tip distance, 0.8 × angle × tip distance)`, and the same for the base. When the count is exactly 2 these are copied into slot 1. |   |
| 7 | While on, the fade `+0x10` rises by `0.5 × [0x01DFE0BC]` to 1.0. While off it falls by `0.2 × [0x01DFE0BC]`, and at zero the entry frees itself. |   |

### The draw

The render root's model pass `0x0041E4D0` ends by calling `0x0051BC70`. It first draws effect layer 3, the one the effect
system names `TsEffMan_Layer_AfterOBJ` (`0x00258EE0(3)`, [Effect drawing](effect-drawing.md)), binds the
trail image and palette, and copies the `0x4A0`-byte template. For each listed entry it:

- skips it when bit `0x2` of `entry +5 | 0x02CA8402` is set, when it holds fewer than two samples, or when its opacity `+8` is
  not above 0;
- binds the model's own image when descriptor byte `+0` is set: the render record is the word `+0x374`, its trail
  section comes from `0x003E6D80`, and the image header sits at section `+0x10 + 0x50 * count`; pixels and palette go to
  `0x003A22A0` for the addresses `0x2F00` and `0x3B00`¹.
  - The section pointer is read with no null test², so an index of -1, a record slot that is null or a
    record with `+0x284` = 0 reads address 0;
- stores a texture word at template `+0x440`: `0x2007600400002F00` with the own image's header bytes `+0x09` to
  `+0x0D` packed in, else `0x2005C00400002A00` with the bytes `0x01F2A229` to `0x01F2A22D`³;
- copies the three histories and a parameter block into the template: `0x20`, the sample count, `+0x14`,
  fade × opacity, descriptor float `+8`, the four colours and the four rows of the matrix at `0x02AEDDB0`. The
  histories are `0x100` bytes each, from entry `+0x30`, `+0x130` and `+0x230` to template `+0x40`, `+0x140` and
  `+0x240`; the parameter block starts at template `+0x348`⁴;
- registers a render command with a `0x488`-byte payload, the template from `+0x18`, and the VU1 program `0x0053F490`
  through `0x003A35E0` ([PS2 VIF1 and VU1 emulation](../Engine-Core/ps2-vif1-vu1-emulation.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051BE6A`-`0x0051BF4A` |
| ² | `0x0051BEB2` |
| ³ | `0x0051BF54`-`0x0051BFD3`, `0x0051C002` |
| ⁴ | `0x0051BFFE`-`0x0051C201` |

</details>

Before the list it calls `0x001FBD80(2)` and `0x0039D3F0()`, hands the engine's image and palette at `0x01F2A220` to
`0x003A22A0` for the addresses `0x2A00` and `0x2E00`, and keeps the answer of `0x003A1DB0`¹. The
list starts at `[0x02CA8408]` and follows each entry's `+0x20`²; `0x001FBE50()` ends
the function, also for an empty list³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051BCA3`-`0x0051BD78` |
| ² | `0x0051BDE6`, `0x0051C20D`-`0x0051C217` |
| ³ | `0x0051BDFB`, `0x0051C23D` |

</details>

### The strip

`0x005409C0` writes the template as a VIF1 packet: BASE and OFFSET at `+0x08` and `+0x0C`, STCYCL at `+0x18`, an UNPACK
of `0x45` quadwords to VU address 0 at `+0x1C`, MSCALF at `+0x470` that calls the program, and a DIRECT at `+0x47C`. The
first quadword it uploads, at template `+0x20`, is a GIF tag: `0x00008000`, `0x602E4000`, `0x00412412`, `0x00008000`.

It first zeroes all `0x4A0` bytes¹. BASE and OFFSET carry 0 and STCYCL a cycle and a write
length of 4². FLUSH and a NOP follow the MSCALF at `+0x474`, the DIRECT moves one quadword, the
GIF tag at `+0x480` with EOP set and NLOOP 0, and FLUSHA at `+0x490` ends the packet³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005409C6`-`0x005409D1` |
| ² | `0x01000404` |
| ³ | `0x005409D6`-`0x00540C10` |

</details>

The uploaded area also holds fixed values¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00540A10`-`0x00540BCA` |

</details>

- the floats 4090.0, 4090.0, 16777000.0 and 0.98 at `+0x30`-`+0x3C`; the dwords 8 and 15 at `+0x348` and
  `+0x34C`; 0.2, 1.0 and 1.0 at `+0x350`-`+0x358`;
- the dword `0x80` at `+0x360`, `+0x36C`, `+0x370`, `+0x37C`, `+0x388`, `+0x38C`, `+0x398` and `+0x39C`; 0.1 at
  `+0x3A0`; 1.0 at `+0x3B4`, `+0x3C8` and `+0x3DC`; the floats 2, -2, 1, 1, -3, 3, -2 and -1 at
  `+0x3E0`-`+0x3FC`; 1.0 at `+0x408` and `+0x410`;
- an A+D list: the GIF tag at `+0x420` (NLOOP 4, EOP, one register, A+D), then CLAMP_1 = 0, TEX0_1 = 0,
  ALPHA_1 = `0x48` and TEST_1 = `0x53001` (registers `0x08`, `0x06`, `0x42` and `0x47`).

| Field | Value |
|---|---|
| EOP | 1 |
| PRE, PRIM | 1, `0x05C`: triangle strip, Gouraud, textured, alpha-blended |
| FLG | 0, packed |
| NREG | 6 |
| REGS | ST, RGBAQ, XYZF2, ST, RGBAQ, XYZF2 |

The program reads VU cell 0 through the bank cell `0x02064B0C`, which the image only reads, and after its main loop
writes the tag back with NLOOP set to the number of samples it emitted¹. Each sample is two
vertices, the base and the tip, each as ST, RGBAQ and XYZF2. The loop's trip count is the sample count in the
uploaded parameter block².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00540905`-`0x00540955` |
| ² | `0x0053F995` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

Trail entry, [`0x02CA8420`] + slot × `0x3C0`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u32` | handle | serial << 8 \| slot, 0 = free |
| `+0x004` | `u8` | on |  |
| `+0x005` | `u8` | flags | bit `0x1` do not update, bit `0x2` do not draw |
| `+0x006` | `u8` | samples | 1 to 16 |
| `+0x007` | `u8` | alternator |  |
| `+0x008` | `f32` | opacity | the character's |
| `+0x00C` | `f32` | init20 | 20.0 at create |
| `+0x010` | `f32` | fade |  |
| `+0x014` | `f32` | param14 | descriptor `+0x0C` |
| `+0x018` | `void*` | prev |  |
| `+0x020` | `void*` | next |  |
| `+0x030` | `f32[16][4]` | tip | w = tip speed figure |
| `+0x130` | `f32[16][4]` | base | w = base speed figure |
| `+0x230` | `f32[20][4]` | direction |  |
| `+0x330` | `f32` | angle |  |
| `+0x334` | `f32` | angle2 | the angle when the second sample arrived |
| `+0x370` | `0x50` | descriptor |  |

Trail image, `0x01F2A220`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x02` | `u16` | pixels | offset of the 64 × 64 eight-bit pixels |
| `+0x04` | `u16` | palette | offset of the 256-entry palette after the pixels |
| `+0x0B` | `u8` | logW | 6 |
| `+0x0C` | `u8` | logH | 6 |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

Measured over the 1,066 `.cm` models in the archive; the model block is the `@FCP` chunk's payload.

| Fact | Value |
|---|---|
| models with a trail section | 216 of 1,066 |
| trails per model | 1 in 199, 2 in 14, 3 in 1, 4 in 2; 238 in all, no model over four |
| by folder | weapon 202 models (218 trails), gadget 9, summon 4 (10), monster 1 |
| bones | 2 in 202 trails, 3 in 20, 4 in 3, 0 and 20 in 2 each, 41-44 in 2 each, 54 in 1 |
| own-image byte, word `+4` | 0 in all 238 |
| float `+8` | 1.0 in all 238 |
| float `+0xC` | 2.0 in 235; 2.4, 2.6 and 3.0 once each |
| colours | values 0 to 255; 14 distinct sets of four colours; the first two `(96, 96, 96, 32)`, `(192, 254, 255, 70)` in 179 and 180 trails |
| colour alpha | the third and fourth colours have alpha 0 in 236 trails |
| pool | 16 entries; the image 64 × 64 with a 256-entry palette |

[`bone-trail-descriptors.tsv`](bone-trail-descriptors.tsv) lists all 238 descriptors, and
[`bone-trail-commands.tsv`](bone-trail-commands.tsv) all 10,617 authored commands `0x11`, one row each.

A descriptor's image reference is byte `+0`. When it is not 0, the draw reads an image header at section
`+0x10` + count × `0x50`, right after the descriptors, with the pixel and palette offsets of words `+2` and `+4` and
the sizes of bytes `+0xA` to `+0xF`¹. The byte is 0 in all 238, and every section ends at its
last descriptor (`section_span` = `0x10` + count × `0x50`), so every shipped trail draws the engine's image.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051BE6A`-`0x0051BF4A` |

</details>

`bone` indexes the skeleton's `0x290`-byte node records¹, one for each `@FTR` node, so it is a `node` of
[`model-files-cm-ca-ftr-nodes.tsv`](model-files-cm-ca-ftr-nodes.tsv), and each bone is below that model's node
count.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003711D0` |

</details>

The commands sit only in `.ca` files: 4,516 under `monster`, 4,064 under `npc`, 1,737 under `chara` and 300 under
`summon`, 4,254 with value 1 and 6,363 with value 0. The `weapon` and `gadget` folders hold no `.ca`, so their
`commands_in_folder` is 0: a weapon's trails are reached through the character holding it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00425E70`, `0x0042EF90` |

</details>

| Column | Meaning |
|---|---|
| `path`, `trail`, `trails` | the model, the descriptor's place, and the section's count `+0` |
| `section_span` | the section's bytes, to the next `@FCP` section or the payload's end |
| `file_offset`, `own_image`, `byte_01` | the descriptor's offset in the file, its byte `+0`, its byte `+1` |
| `bone`, `bone_key`, `bone_parent` | word `+2`, the node's key as `0x00409250` reads it, and its parent (`-` for none) |
| `owner_word` | word `+4` as stored; at run time `0x003E6770` overwrites it with the owner's record index |
| `float_08_bits`, `float_08` | float `+8`, its bits and value |
| `float_0c_bits`, `float_0c` | float `+0xC`, its bits and value |
| `colour0` to `colour3` | the four colours of `+0x10`, four components each, as stored |
| `section_head` | the twelve bytes between the count and the first descriptor, hex |
| `commands_in_folder`, `on_commands_in_folder` | rows of the command table from the model's own folder; those not 0 |
| `path`, `fmc`, `name` | the `.ca` file; its `@FMC` entry's number in the file and name (command table) |
| `record`, `sub_record`, `key` | the place in the `@FMC`, and the sub-record's key |
| `file_offset`, `value`, `command_bytes` | the command's offset, byte `+2` (1 on, 0 off), the whole command in hex |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

- `[0x02CA8420]`: the sixteen entries; `0x02CA8400`-`0x02CA8410` the header.
- `0x02CA8A90`: the parameter template.
- Render record `+0x438`-`+0x444`: the owner's four handles; `+0x3D0` the commanded state.

</details>

## Modding notes

- `0x003E6770` finds the trail section with a 32-bit sum of the model block and its offset, sign-extended back to
  64 bits¹, so a model block must sit below 2 GB.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003E6794`-`0x003E6796` |

</details>

- A trail's length and direction come from the bone's length entry and x axis; the descriptor only picks the bone.
- At most sixteen trails exist at once; a request beyond that makes nothing.
- The trail's alpha is fade × the character's opacity, so a fading character takes its trail with it.
- The four colour groups are integers on the 0-255 scale, uploaded as they are.

## Related

- [Authored presentation commands](authored-presentation-commands.md): command `0x11`.
- [Model files](model-files-cm-ca.md): the model block that carries the trail section.
- [Character fades](character-fades.md): the opacity `0x0051CDC0` stores.
- [Effect drawing](effect-drawing.md): display layer 3, drawn just before the trails.
- [PS2 VIF1 and VU1 emulation](../Engine-Core/ps2-vif1-vu1-emulation.md): the packet interpreter and the
  recompiled programs.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 6 calls with 3 other topics</summary>

**Characters and objects** (explained on [zone changes and mapjump](../World-Areas-And-Travel/zone-changes-and-mapjump.md), [ps2data bin families](../Game-Files-And-Data-Tables/ps2data-bin-families.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0036A100`](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md) (on resource arena and relocation) | is called by | [`0x00330310`](../EBP-Script-Files/ebp-script-container.md) Actor resource: begin primary payload load (on ebp script container)<br>[`0x003306E0`](../EBP-Script-Files/atel-debug-companions.md) (on atel debug companions) |

**Scripts and script commands**

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0036A100`](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md) (on resource arena and relocation) | is called by | [`0x0050D8F0`](../Game-Files-And-Data-Tables/resource-lifecycle.md) (on resource lifecycle) |

**World, areas and travel** (explained on [ps2data bin families](../Game-Files-And-Data-Tables/ps2data-bin-families.md), [frame update order](../Engine-Core/frame-update-order.md), [item and ability ids](../Engine-Core/item-and-ability-ids.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0036A100`](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md) (on resource arena and relocation) | is called by | [`0x00267930`](../World-Areas-And-Travel/weather.md) (on weather)<br>[`0x003319D0`](../World-Areas-And-Travel/zone-changes-and-mapjump.md) (on zone changes and mapjump)<br>[`0x003EA820`](../Game-Files-And-Data-Tables/ard-area-battle-data.md) Area ard: load or unload field resource (on ard area battle data) |

</details>
