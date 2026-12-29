[Home](../../README.md) / [Graphics](README.md) / Effect drawing

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Effect drawing: the six display layers, drawing a group and an element, soft particles and the draw list | system | Graphics | Visual effects / Effect Elements And Drawing | How live effects reach the screen: the six display layers and the frame points they are requested at, the draw of one group and one element, the instance flags read at draw time, widescreen and mask-border flags, soft particles, and the 40,960-entry draw list. | 0x020910F0, 0x002F4020, 0x00258EE0, 0x00259030, 0x0024D370, 0x0024D4E0, 0x00441970, 0x02AEE910, 0x02F8F2F8, 0x02F8F2C6, 0x003A3740, 0x003A3A00, 0x0024D540 |

## What the player sees

Effects are drawn in six passes at fixed points of the frame, so some effects sit behind characters
and others in front of the menu.

## How it works

### The six display layers

`MainLoop_Draw`¹ asks for effects six times through `0x00258EE0(layer)`, each request
bracketed by the engine's marker text. The draw-side order inside a layer comes from the grouped
pass `0x00259030`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B0B0` |

</details>

`0x0022B0B0(pass, capture)` gates each effect request on the pass: layers 1, 2, 3, 5 and 6 run when `0x003583F0(pass)`
answers non-zero and layer 4 when `0x00358350(pass)` does¹. `0x00375500(layer)` runs before the request for layers 2 and 6 and after it for layers 3 and 5².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B31C`, `0x0022B34B`, `0x0022B3EF`, `0x0022B50B`, `0x0022B5A2`, `0x0022B64B` |
| ² | `0x0022B356`, `0x0022B404`, `0x0022B5B7`, `0x0022B671` |

</details>

For `pass` = 1 the draw first runs `0x001829F0`, `0x001829A0(1)`, `0x001EC490(1)` and `0x00214C30(1)`, clears `0x02064ADC` and
`0x02064AE0` and sets `0x01FD49E8` to whether `0x00358380(1)` answers non-zero; any other pass runs `0x00183060(0)`, clears
the same two words and sets `0x01FD49E8` to 1¹. It then opens with `0x00183120(1)` and the marker
`mainLoopDraw`, then `0x0024D540(pass)`². A skip request in `0x01FD4A70` ends it there: the request
is cleared and `0x02064AE4` set³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B10D`-`0x0022B15E` |
| ² | `0x0022B168`-`0x0022B191` |
| ³ | `0x0022B196`-`0x0022B1AE` |

</details>

Before layer 1 the draw runs `0x00182370` alone when `0x02064AE4` is set¹. Otherwise, for capture
0, it runs `0x00182370` when `0x00182410()` answered non-zero and `0x00182390` when it answered 0, and then in every case
`0x0036D400(a, b)`, with a set when `0x00358300(pass)` answers non-zero or for a capture and b the same for `0x003582E0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B1C0`-`0x0022B1D2` |
| ² | `0x0022B1D4`-`0x0022B238` |

</details>

Next come `0x00332420(3)` under `0x003582C0(pass)` or `0x003582A0(pass)`; `0x00377230` under `0x00358350(pass)`; `0x003769E0`,
`0x00377520` and `0x0036F410` under `0x00358380(pass)`; and `0x00332420(0)` under the first gate again¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B23D`-`0x0022B29F` |

</details>

Then, under `0x003583D0(pass)`, a block that waits until two reads of `0x02EBA3F8` agree and runs `0x0036F2C0`,
`0x005C5230(0, 0)`, `0x00184900`, `0x005C5230(0, 0)` and `0x0036F2F0`; and in every case `0x00182220`, `0x001809E0` and `0x001830C0`¹. Between layers 1 and 2 come `0x0017F270` and, under `0x00358380(pass)`, `0x0036FBB0` and `0x0036F430`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B2A4`-`0x0022B317` |
| ² | `0x0022B331`-`0x0022B346` |

</details>

Between layers 2 and 3: `0x00332420(1)` under `0x003582C0(pass)`; `0x0017F2F0`, `0x0017F070` and `0x00332420(2)` under
`0x003582A0(pass)`; `0x00183120(0)`; the marker `mask border 0` around `0x0017F670(0)`; and, when `0x0017FE10()` and
`0x01FD49E8` are both non-zero, the marker `AO render` around `0x0017F670(1)`, `0x001826E0` and `0x0017ECF0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B36A`-`0x0022B3EA` |

</details>

Between layers 3 and 4: the early `Water effect` pass; `0x001826E0` when `0x0017FE10()` is 0; `0x0036F450` under
`0x00358380(pass)`; `0x00229F20(e)` when `0x0017FE10()` is 0, with e 1 when `0x0017FE20()` is 0; the late `Water effect` pass;
`0x00182370` when `0x00182410()` answered 0; and, with `0x01FD49E8` non-zero, `0x00182A10` and `0x02064ADC` = 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B40E`-`0x0022B4A6` |

</details>

The marker `post-processing render` with `0x00182970([0x01FD4A6C])` runs once, before layer 4 when `0x00180040()` answers 0
and after it when it answers 1¹. It needs `0x02064ADC` set and `0x02064AE0` clear, and for a pass
other than 0 the word `0x020926E4` without bits `0x1`, `0x8` and `0x10`; it then sets `0x02064AE0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B4B0`-`0x0022B56D` |

</details>

Between layers 4 and 5: `0x00182730`; `0x0036F440` under `0x00358380(pass)`; the marker `PS2 DOF` around `0x001827E0`¹. Between layers 5 and 6 a flag f is set when the byte `0x02064AD3` is 2 and `0x00358330(1)`
answers non-zero². Unless f is set with `pass` = 0, `0x0017F370(0)` runs when `0x0017F280()`
answers 0 and capture is 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B577`-`0x0022B59D` |
| ² | `0x0022B5C1`-`0x0022B5D8` |
| ³ | `0x0022B5DD`-`0x0022B5F0` |

</details>

`0x0017F370(n)` files a `CopyFrontBufferForVFXObj` through `0x0018BAB0` with 1 for any n but 0, else 0, and does nothing
without a command list¹. The object keeps that value at `+0x18` and the manager's dword
`+0xDD0` at `+0x1C`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017F370`-`0x0017F3A1` |
| ² | `0x0018BAEF`-`0x0018BB06`, `0x001F18C4`-`0x001F18D2` |

</details>

The object's execute `0x001F2D40` draws the scene's colour target, the manager's `+0xB08 + 8 * [+0xC30]`, into one of
the screen-size targets through `0x001EE8E0` (it passes 0 for a scene target whose byte `+0x08` is set,
`0x001F2DE0`-`0x001F2DE6`), and the object's values at `+0x18` and `+0x1C` pick which one¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F2DA9`-`0x001F2DF7`, `0x001867B0`-`0x001867BE` |

</details>

While the manager's byte `+0xDBB` is set, 1 takes the one at `+0xB50 + 8 * [+0x1C]`, and 0 takes it only when
`0x0017F280()` also answers other than 0. In every other case it is the one at `+0xB48 + 8 * [+0x1C]`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F2DA9`-`0x001F2DCB`, `0x00186990`-`0x001869CD`, `0x001869E0`-`0x001869FD` |

</details>

`0x001F2D40` makes the draw outside the command list's scene: it opens a scene with `0x005FEFD0` when none is open, and
ends it with `0x00600A60`¹. After the draw `0x00188730` binds the manager's targets again, and
`0x005FEFD0` opens a new scene when one was open at the start².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F2D5D`-`0x001F2D7B` |
| ² | `0x001F2E0B`-`0x001F2E22` |

</details>

`0x00182A10` and `0x001827E0` do nothing when `0x0018CA40()` gives no command list; otherwise `0x00182A10` files a
`RenderSSSObj`, the subsurface-scattering blur, on it through `0x0018C7D0` and `0x001827E0` a `Ps2DofObj`, the depth of
field, through `0x0018C6B0` ([Post-processing](post-processing.md))¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00182A14`-`0x00182A2A`, `0x001827E4`-`0x001827FA` |

</details>

`0x0018BAB0`, `0x0018C6B0` and `0x0018C7D0` each allocate their object, `0x20` bytes for the first and `0x18` for the other
two. They add it at the end of the command list and, with `0x0018AFF0`, at the end of the ordered list that `0x0018B4E0()`
answers¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018BACC`-`0x0018BB5F`, `0x0018C6C4`-`0x0018C736`, `0x0018C7E4`-`0x0018C85B` |

</details>

`0x00182730` runs `0x001944D0` on the object `0x00193D50()` gives with 0 in every other argument¹.
That clears the byte `+0x349`, without which the depth-of-field pass draws nothing, and the pass's values from
`+0x34C` to `+0x368`². `0x001830C0(a, b)` stores a and b in the same object's dwords `+0x490` and
`+0x494`³. Both do nothing when `0x00193D50()` answers 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00182734`-`0x00182770` |
| ² | `0x001944D0`-`0x0019452B` |
| ³ | `0x001830D8`-`0x001830E3` |
| ⁴ | `0x00182739`-`0x0018273C`, `0x001830D3`-`0x001830D6` |

</details>

The two values are the top and bottom rows of the picture between the black bands. The scene draw passes 0 and the
screen height from `0x00182490`, which means no bands¹; the band widget
`0x0029CF90` passes the lower edge of its top band and the upper edge of its bottom band, or the full height in place of
the second when the dword `0x0209C310` (`MaskGradationHeight`, 0 as shipped) is above 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B0C7`-`0x0022B0D2`, `0x0022B311`-`0x0022B317` |

</details>

When the screen height differs from the layout height `0x01E0C1DC` `0x0029CF90` brings both edges to screen rows and moves
each one row further into its band¹. The depth mask `0x00191130`, when it runs, covers the rows
above a and below b in every mode but 3².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029D0AF`-`0x0029D119` |
| ² | `0x0019132A`-`0x001913D3` |

</details>

`0x00191130(block, device, mode)` does nothing while the block's byte `+0x498` is 0. In modes 0, 1 and 2 it also needs a
above 0 or b below the block's height `+0x2E4`, and the byte `+0x230` of the object `0x001BC000()` clear¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00191161`-`0x001911A9` |

</details>

Every mode but 0 covers a strip at the left and one at the right, mode 3 only these, each half of what the width
`+0x2E0` has over `[+0x2E0] * 0x0017FFD0()`¹. The depth `MaskDepth` is 1.0 in mode 2 and 0 in
modes 0 and 3. Mode 1 works it out from the block's floats `+0x480` and `+0x484` and holds it to 0 to 1². At the end `0x00191130` sets the viewport back to the whole picture, 3840 x 2160 while the
manager's dword `+0xC30` is 3³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0019140D`-`0x001914EF` |
| ² | `0x00191215`-`0x001912A8` |
| ³ | `0x001914F5`-`0x00191531` |

</details>

After `0x0017F370(0)`, the marker `Gaussian Filter` holds `0x0017F720(0)` when f is set for a pass other than 1 or clear
for a pass other than 0. In the other cases it holds `0x0017FD70()` for a capture or when `0x003583B0(pass)` answers 0,
and nothing otherwise¹. After it come `0x00251010(pass)` for a capture, else `0x00252A70` under
`0x003583B0(pass)`². The marker `mask border 2` around `0x0017F670(2)` is inside layer 6's gate³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B5F5`-`0x0022B63B` |
| ² | `0x0022B616`-`0x0022B646` |
| ³ | `0x0022B656`-`0x0022B66C` |

</details>

After layer 6: `0x002450B0([0x0208EA40])` when capture is 0 and `0x003583B0(pass)` and `0x00357780()` both answer non-zero;
`0x0017F720(1)` when f is set with `pass` = 0; then `0x0017F6B0`, `0x001823B0` and the closing marker¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022B685`-`0x0022B6C3` |

</details>

The menu draw callback `0x0022BEB0` asks for layers 1 to 5 as well, while a monster is shown (`0x00181DD0()` non-zero)
and `0x002EF030()` is 1, each request behind `0x003583F0(0)` or `0x00358350(0)` (`0x0022BECC`-`0x0022BF55`,
[frame update order](../Engine-Core/frame-update-order.md)). It never asks for layer 6.

Two more requests ask for layer 3 alone: the bone-trail draw `0x0051BC70`¹, which ends the render root's
model pass `0x0041E4D0` ([bone trails](bone-trails.md)), and `0x0051D1D0`, which the section 8 draw stage `0x00425DC0`
runs first (`0x0051D1ED`, [model files](model-files-cm-ca.md)). `0x00425DC0` then walks the active records of
`[0x022C6F28]`, from the head dword `+0x48800` along each record's word `+4` to -1, the records `0x740` bytes apart, and
calls `0x003E6680(record)` on each².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0051BC9E` |
| ² | `0x00425DC9`-`0x00425E02` |

</details>

| Layer | Marker | Work |
|---:|---|---|
| 1 | `display VFX [layer : first]` | grouped pass, then `0x0024C640` |
| 2 | `display VFX [layer : after BG]` | the same |
| 3 | `display VFX [layer : TsEffMan_Layer_AfterOBJ]` | no grouped pass: `0x0039D570(0)`, `0x0039D3F0`, a pair of calls chosen on `0x02F8F310` bit `0x4`, then `0x003A3990` |
| 4 | `display VFX [layer : in EFF]` | `0x0039CFF0(0, 0x3C00)`, `0x0036F550` unless `0x00181DD0()` is non-zero, grouped pass, `0x0039CFF0(0, 0x3700)`, `0x0024C640` |
| 5 | `display VFX [layer : after EFF & MENU]` | `0x0036F9F0` unless `0x00181DD0()` is non-zero, then the grouped pass |
| 6 | the same text as 5 | grouped pass |

Every layer request runs between `0x00862C10(0, layer)` and `0x00862C30`. The opening call
(`0x001B2530` on the object `[0x01F7F4D8]`) binds three textures of the render manager to the texture ids
`0xE00`, `0xDFF` and 0, choosing the second set for a layer above 5, stores the pass id at
`+0x90` and the layer without bit `0x10` at `+0x94`, and files a `GiBeginScene` (`0x001FBD80(2)`); the closing call
files a `GiEndScene`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B2600` |

</details>

`0x001B2530(object, pass, layer)` first stores in the byte `+0x98` whether `0x00182560()` answered 0, and calls
`0x00182250()` when it did; it then calls `0x001823E0(3)` and `0x00182250()`¹. The texture for id
`0xE00` is `0x0017FEE0(layer > 5)` when `0x0017D980()` answers non-zero and `0x0017FE60(layer > 5)` otherwise; id `0xDFF`
takes `0x0017FEE0(layer > 5)` and id 0 takes `0x0017FDE0()`, each through `0x002D7E00(id, texture, 0)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B254C`-`0x001B256F` |
| ² | `0x001B2574`-`0x001B25C7` |

</details>

After `GiEndScene` the closing call `0x001B2600` runs `0x001823E0(3)` when the byte `+0x98` is set¹. `0x00862C40(&pass, &layer)` copies `+0x90` and `+0x94` through its two pointers and does
nothing when either pointer or the object `[0x01F7F4D8]` is null².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B260E`-`0x001B2621` |
| ² | `0x00862C40`-`0x00862C6B` |

</details>

`0x00862C40`, `0x00862C00` and `0x00862BF0` return those two words; the drain uses them to close and
reopen the bracket around the post-processing block, with `0x10` added to the layer¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A3740` |

</details>

`0x00258EE0` opens the bracket and then the marker, except in layer 3, where the marker comes first¹; a layer outside 1 to 6 only opens and closes the bracket². In
layer 5 `0x0036F9F0` runs before the marker³. Layer 3's pair is `0x00862FD0` and `0x00863010(2)`
while `0x02F8F310` bit `0x4` is set, else `0x00862E50` and `0x00862E90(2)`, the pairs the drain opens with⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00258EED`-`0x00258EFD` |
| ² | `0x00258F5A`, `0x00259009` |
| ³ | `0x00258FE3`-`0x00258FF8` |
| ⁴ | `0x00258F0E`-`0x00258F30` |

</details>

`0x0039D570(mode)` with 0 runs `0x008652B0` and `0x008652F0(2)`; with any other value it runs `0x00862E50` and `0x00862E90(2)`¹. `0x00862E90(mode)` runs `0x001FB840` on the node `0x02EAF8F8` and then `0x0020E630(node, mode)`;
`0x00863010(mode)` does the same on the node `0x02EAF908`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0039D574`-`0x0039D599` |
| ² | `0x00862E98`-`0x00862EB2`, `0x00863018`-`0x00863032` |

</details>

`0x00259030(layer)` selects arena 8 (`0x0036C1D0(8, 10)`), calls `0x0039D570(0)` and `0x0039D3F0` as layer 3 does¹, then `0x0024D370(layer, group)` for groups 2, 3, 5, 6, 9, 1, 7 and
4, then drains the draw list²³, and ends with a tail jump to `0x0036C140`,
which restores the arena⁴. A group is an instance kind.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00259054`-`0x0025905B` |
| ² | `0x003A3740` |
| ³ | `0x00259036`-`0x002590C0` |
| ⁴ | `0x002590DE` |

</details>

### Drawing one group

`0x0024D370(layer, group)` takes the list `0x020910F0[group]` and asks the group gate `0x0024D4E0`¹; an empty list or a refusal returns 0². The gate refuses group 8; groups 1–4
and 7 need the bit value `1 << (group − 1)` (`0x1`, `0x2`, `0x4`, `0x8`, `0x40`) in the AND
of `0x02092162`, `0x02092164` and `0x02092166`; group 2 also needs `0x02F8F29E` bit `0x1` clear and group 5
`0x02EBEF68` bit `0x1` clear, and groups 6 and 9 always pass³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024D382`-`0x0024D3AF` |
| ² | `0x0024D394` |
| ³ | `0x0024D4E0`-`0x0024D538` |

</details>

Once the gate passes, the group draw stores the group at `0x02092700` (`0x0024D3B8`, before the walk), and it
skips an instance unless its `+0x3A8` equals `0x00181DD0()`, the high nibble of its word `+0x378` equals the layer, and the
per-instance gate `0x0024D770(instance, 1)` passes¹. It makes the instance
current and walks its emitters through `0x003A72F0` → `0x003A8D80`, which calls `0x00441970` for each². So an effect's layer is authored in its
instance.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024D3C0`-`0x0024D3FC` |
| ² | `0x0024D405`, `0x0024D499`, `0x003A8D84`-`0x003A8DAB` |

</details>

The call at `0x0024D405` that makes the instance current is `0x0024ED80`, and `0x0024C060` rebuilds the effect matrices
just before the walk¹. The two waits on `0x02EAF6D8` fall through (`0x0024D40A`, `0x0024D47E`;
[graphics thread handshake](graphics-thread-handshake.md)). After the last instance the group draw stores −1 at
`0x02092700` and returns 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024D494` |
| ² | `0x0024D4C2`-`0x0024D4CF` |

</details>

`0x00441970(emitter)` returns when the emitter has no elements. Unless the instance's flag byte
`+0x36A` has bit `0x1`, only emitters whose definition type is `0x40`, `0x41`, `0xA1`, `0xA2`, `0xA5`
or `0xD0` are drawn (`0x0044198E`–`0x004419CE`; the table is
[`effect-element-runtime-effect-kind-441970.tsv`](effect-element-runtime-effect-kind-441970.tsv)). It sets the pass nibble `0x02AEE910`: definition
byte `+0x4C` when `+0x4A` is `0x40` or more, else 8¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004419F5`-`0x00441A0E` |

</details>

### Columns of effect-element-runtime-effect-kind-441970.tsv

One row per definition type `kind` from `0x40` to `0xD0`, 145 rows, read from the switch's byte map at `0x00441A98`
and its two-entry offset table at `0x00441A90` (image base plus each offset).

| Column | Holds |
|---|---|
| `slot` | the kind's byte in the byte map, the entry of the offset table it uses: 0 for the six drawn kinds, 1 for the other 139 |
| `action` | what the arm at `target` does: for slot 0 (`0x004419D0`), set the pass nibble `0x02AEE910` from definition `+0x4A` and `+0x4C`, then walk the element chains; for slot 1 (`0x00441A89`, the function's tail), return without walking them |

That rule has one exception. While bit `0x400` of `0x020926E4` is set and the current instance is of kind 3, the
nibble is `0x020926F8` + 8¹. Opcode `0x3E` of the battle effect program `0x003B8670` sets the bit
and stores its operand byte `+4` in `0x020926F8`². Opcode `0x3F` clears the bit³, and so does the effect teardown `0x0024E910`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004419D0`-`0x004419F3` |
| ² | `0x003B9797`-`0x003B97A7` |
| ³ | `0x003B97B2`-`0x003B97B7` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x020926F8` | `u8` | 0 (zero-filled tail) | the pass nibble less 8 for kind-3 instances while `0x020926E4` bit `0x400` is set | `0x003B8670`: opcode `0x3E`, its operand byte `+4` (`0x003B97A7`); `0x0024C970`, 0 (its `0x1670`-byte clear from `0x020910A0`, `0x0024C983`) | `0x00441970` (`0x004419E4`) |

It then calls `0x002F4020(element, emitter)` for each element, forward from the head `+0x118` along each element's
`+0x30`, or backward from the tail `+0x128` along `+0x28` when the emitter record `+0x100` has bit `0x1` or `0x2`
of its byte `+0x2C4` set¹. It reads the next element before each call.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00441A15`-`0x00441A82` |

</details>

### Instance flags at draw time

Before the emitter walk, `0x0024D370` reads the instance's flag byte `+0x36A`. With bit `0x1` set it
records the instance's target `+0x380`, when there is one, for texture id `0x3300` at 256
× 224¹, then calls `0x003AA2E0(0)` and skips the instance when that returns 0. With bit `0x2`
set it files a `GiZNormalOnOff` command with 1 (`0x0039D410`, through `0x00864E00`) and sets bit `0x1` of
`0x02F8F310`, which makes the drain open with `GiTransNz` instead of `GiTrans`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002D7D90` |
| ² | `0x003A3740` |

</details>

Between the bit `0x1` and bit `0x2` work, while the open layer `+0x94`¹ is 2, it calls
`0x00183060(1)`, which sets `0x01F7F50E`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00862BF0` |
| ² | `0x0024D451`-`0x0024D45E` |

</details>

`0x002D7D90(id, target, width, height, flag)` calls `0x002D7E30(id, 0x00182B20(target), flag, 0)`, which releases what the
id held when its old flag `+0x18` is not 0 and binds the target's texture to the id¹.
`0x002D7D90` then fills the id's `0x30`-byte entry of the table `0x0209E6B0`: the width at `+0x1C`, the height at `+0x20`
and the target at `+0x10`². The group draw passes the flag 0³. Each instance's next
pointer `+0x348` is read before its tests⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002D7E62`-`0x002D7EC4` |
| ² | `0x002D7DAA`-`0x002D7DEF` |
| ³ | `0x0024D434` |
| ⁴ | `0x0024D3C0` |

</details>

### Widescreen and mask-border flags

`0x0024E4B0` classifies the current instance's context while the pass id `+0x90` of `[0x01F7F4D8]` is
0¹, by its kind byte and its id word `+4`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00862C40` |

</details>

| Context | Ids | Bits |
|---|---|---|
| kind 1 | `0x80` | `0x10` |
| kind 1 | `0x89` | `0x8` |
| kind 1 | `0xD5`–`0xD7`, `0xE2`, `0x17A`, `0x182` | `0x2` |
| kind 7 | `0xB0`, `0x2C0`–`0x373` | `0x1` |
| kind 7 | `0x240`–`0x2BF` | `0x1` for 25 listed ids, `0x4` for `0x289`, `0x3` for `0x28B` and `0x2A3`, `0x2` for the rest |

Any other context gets 0. For each instance it draws, `0x0024D370` calls `0x00183090(1)` after the emitter walk when the
flags have bit `0x2`, which sets `0x01F7F4F8`, one of the flags the mask-border wrapper `0x0017F6B0` tests; the frame
state machine `0x0022A580` clears it each frame (`0x00183090(0)`). `0x0024E640` turns the flags into the widescreen mode the
element draws use: 1 for bit `0x1` or, while the pass id is 0, a kind-7 id from `0x200` to `0x23F`, else 2, 3 or 4 for
bit `0x4`, `0x8` or `0x10`, else 0.

`0x00184740`, from the frame `0x0022A770`, reads the current instance through `0x0024DE30(&kind, &id, &frame)`, which
returns its byte `+0x3AC`, its word `+0x3AE` and its word `+0x3A2` + 1. While a kind-1 effect `0x17A` is current and
the latch `0x01F7F540` is clear, it sets both; any other current effect clears `0x01F7F500`, another flag `0x0017F6B0`
tests. `0x00182D30` clears the latch.

### Soft particles

`0x0024D140(&factor)` answers whether the current context draws soft particles, for the `GiSprite`
builder `0x008647C0` (`+0xD0` and `+0xD4` of the command) and the VU program packet `0x001DB840`
(`+0x630` and `+0x634`). It answers no with a factor of 0.1 unless the pass id is 0 and the layer
`+0x94` is 4, or 3 or 4 when `0x0017FE10()` (the dword `0x01DF08F4`) is non-zero. Otherwise the kind
picks a table from `softparticle_*.csv` ([standard file formats](../Game-Files-And-Data-Tables/standard-file-formats.md)):

| Kind | Key | Table |
|---|---|---|
| 1 | id word `+4` | `0x02F95B40` (`magic`) |
| 2 | the instance's word `+4` against the map's rows | `0x02F8F340` (`softparticle_bg.csv`) |
| 3 | `0x003B33D0(id)` | `0x02F96B40` (`chara`) |
| 5, 6, 9 | the effect number `0x003B0940(handle)` | `0x02F95340` (`common`) |
| 7 | id word `+4` | `0x02F96340` (`event`) |

Kinds 4 and 8 answer no. A table entry answers yes when its byte 0 is set, with the factor its
word `+2` / 100; a bound of 512 entries applies. For kind 2 the answer and factor are the matched
row's bytes `+1` and `+2`.

`0x008647C0(holder)` calls `0x0016D6A0(1)`, takes `0xE0` bytes from the arena `[0x01F7F4C0]`¹, sets the vtable
`0x01CCFB08` and keeps the command at the holder's `+0x08`². It stores the answer of `0x0024D140`
as 0 or 1 in the byte `+0xD0`, the factor in `+0xD4` and the answer of `0x002105C0()` in the byte `+0xD1`, and answers
the command plus `0x10`, or null without a command³. The stores are made with no null test⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A1470` |
| ² | `0x008647D4`-`0x0086480B` |
| ³ | `0x0086480F`-`0x0086484B` |
| ⁴ | `0x0086482A`-`0x00864845` |

</details>

`0x0024F790`, run by the EFB loader `0x0026FB90`, picks the map's rows: it takes the text after the
backslash of the map-art context's name `+0x241`¹, finds the matching 16-byte record in `0x02F93340`, and
stores its first row in `0x01E0C290` and the row count in `0x02092710` (up to the next record, or to
`0x02092714` for the last). No match stores −1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00180370` |

</details>

### Drawing one element

`0x002F4020` returns when the type byte is outside `[0x022BE7D8]`..`[0x01EEBAE0]`, or when `+0x224` is set
while the cadence test returns 0¹. With definition byte `+0x4D` non-zero, a
counter in word `+2` and the cadence test set a skip bit in byte `+1` bit `0x1`, and a set bit skips
the draw². Through `0x003A3D10(value)` it stores definition byte `+0x75` at `0x02AEF41C`, calls
the type's draw method, and clears `0x02AEF41C` again³; a skipped
element makes neither store⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F402A`-`0x002F405B` |
| ² | `0x002F4070`-`0x002F40E6` |
| ³ | `0x002F40EC`-`0x002F4124`, `0x002F4369`-`0x002F436B` |
| ⁴ | `0x002F40E6` |

</details>

With the definition byte `+0x4D` non-zero the element's word `+2` becomes `count + 1`. Nothing more happens, and the
element draws, while that count is below `0x001EDDA0() * byte` and the dword `0x01DFE0B4` is 0¹;
`0x01DFE0B4` is 1 in the file. Otherwise the count becomes `count - 1`, or `count - [0x01DFE0B4]` (the word) when
`0x001EDDA0() * byte` is 0². The skip bit is then the inverse of its old value when `0x001EDDA0()`
is non-zero, and `((count + 1) >> 1) & 1` when it is 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F4070`-`0x002F409A` |
| ² | `0x002F409C`-`0x002F40B9` |
| ³ | `0x002F40BD`-`0x002F40DF` |

</details>

The debug console's "Particle Draw Type Range" entries set the bounds through `0x002F1CD0(low,
high)`; they ship as 0 and `0xD1`, so every type draws.

The draw method is picked in two steps: the byte at `0x002F443C + type - 1` is an arm number, and the dword at
`0x002F4380 + 4 * arm` is the arm¹. A type of 0, a type above `0xD1` and every type whose byte is
`0x2E` go to `0x0043ED30(element, emitter)`². Types 2 and 8 also pass the emitter, to `0x004490D0`
and `0x0044A620`³; every other arm passes the element alone. Type `0xD1`
has the arm `0x002F4354`, which calls the empty function `0x0016D6A0`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F40F9`-`0x002F4124` |
| ² | `0x002F4103`, `0x002F435E` |
| ³ | `0x002F4133`-`0x002F4139`, `0x002F4184`-`0x002F418A` |
| ⁴ | `0x002F4354`-`0x002F4357` |

</details>

### The draw list

Blended primitives do not draw at once. An emitter appends a `0x28`-byte entry to the list at
`[0x02F8F2F8]`, counted by the word `0x02F8F2C6`; the point emitter `0x0039D970`, for one, writes the
projected depth word as the sort key `+8` and ORs the pass nibble into the bits under mask `0xF0000000`¹. `0x003A3670` allocates the list, `0x190000` bytes, which is 40,960 entries.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0039D986`-`0x0039DA05` |

</details>

`0x003A3740` drains it. For an empty list it only clears bit `0x1` of `0x02F8F310` and returns¹.
Otherwise it sorts the entries by `+8`², and for each entry calls the function at `+0x10` with `+0x00`;
without one, and only when `+0x00` is null, it submits the node at `+0x18` through `0x0020E630(node, 2)`, or with flag
bit `0x4` defers it to `0x02AEF420` for layer 3's `0x003A3990`³. It empties the list and keeps
the last and peak counts⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A374E`, `0x003A397F` |
| ² | `0x003A3A50` |
| ³ | `0x003A3744`-`0x003A3908` |
| ⁴ | `0x003A3929`-`0x003A3973` |

</details>

Before the walk the drain copies bit `0x1` of `0x02F8F310` into bit `0x4`, the bit layer 3 tests, and opens with
`0x00862FD0` and `0x00863010(2)` while bit `0x1` is set, else `0x00862E50` and `0x00862E90(2)`¹.
Before an entry's callback come the one-time post-processing insert and, for flag bit `0x1`, a call of `0x003A2BD0`
([GI render commands](gi-render-commands.md#the-draw-list)). The count is read again after every entry, so entries
filed during the walk are drained too².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A3765`-`0x003A37A4` |
| ² | `0x003A38FB`-`0x003A3908` |

</details>

At the end the drain stores the packet bytes used, the cursor `0x02F8F2D0` less the base `0x02F8F308`, at `0x02F8F2E8`,
keeps the larger of that and `0x02F8F2F0` in `0x02F8F2F0`, and clears bit `0x1` of `0x02F8F310`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A3929`-`0x003A397F` |

</details>

`0x0024D540`, the frame's draw setup, drains once more and then rewinds: `0x003A3A00` resets the packet
cursor `0x02F8F2D0` to the arena base `0x02F8F308`, sets its end `0x02F8F2D8` to the base plus `[0x02F8F2C0]` / 16 × 16
(the division signed, toward zero), zeroes the count and the byte `0x02F8F2C5`, and clears bit `0x1` of
`0x02F8F310`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024D556`, `0x0024D55B`, `0x003A3A00`-`0x003A3A42` |

</details>

`0x0024D540(draw)` runs `0x002D7FC0` and `0x003B3D20` before the drain and `0x0039D200` after the rewind¹. In draw 0 it then makes each kind-3 instance from `0x02091108` current in turn, storing
the same globals as `0x0024ED80`, runs `0x0024FCF0` on it and repeats the source repair that `0x003B3480` makes².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024D54C`-`0x0024D560` |
| ² | `0x0024D573`-`0x0024D690` |

</details>

While the main-loop state `0x00229EA0()` is 2 or 6 it runs the screen effect bodies
([script screen effects](script-screen-effects.md); `0x0024D6AA`-`0x0024D6F6`). On every draw it then sets the four
lanes of the scene colour `0x020926C0` to 1.0¹. When the AND of `0x02092162`, `0x02092164` and
`0x02092166` is 0 it calls `0x003ACA80`, `0x003B4A30(1)` and `0x0024DA40`, otherwise `0x003ACA90` and `0x003B4A40(1)`². Last it clears bit `0x80` of `0x020926E4` and bit `0x1` of `0x02EBDBBC`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0024D721` |
| ² | `0x0024D6FB`-`0x0024D74A` |
| ³ | `0x0024D74F`-`0x0024D75B` |

</details>

Three other producers copy data into the packet arena behind `0x02F8F2D0` and file an entry for it;
each does nothing when the arena lacks room. `0x003A2C80(callback, data, size, pass, key)`, called
from `0x004781A0`, stores the copy at `+0x00` and the callback at `+0x10`, so the drain calls it with
the copy.

`0x003A2C80` takes `n = (size + 15) >> 4` blocks of 16 bytes and tests the room only for a size other than 0¹. The entry is number `0x02F8F2C6` of the `0x28`-byte entries at `[0x02F8F2F8]`, and that count
becomes `count + 1`². It holds the cursor `0x02F8F2D0` at `+0x00`, the key at `+0x08` with the
pass in its top byte `+0x0B`, the size at `+0x0C` and the callback at `+0x10`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A2C9C`-`0x003A2CCB` |
| ² | `0x003A2CD1`-`0x003A2CF1` |
| ³ | `0x003A2CF9`-`0x003A2D0A` |

</details>

The entry's dword `+0x20` is `4 * [0x02AEF41C] + 2 * f`, with f 1 when `0x0024E460()` answers non-zero or `0x02AEF418` is
not 0¹. For a size other than 0, `16 * n` bytes of the data are copied to the cursor and the
cursor moves on by as many².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A2D0E`-`0x003A2D34` |
| ² | `0x003A2D3C`-`0x003A2D5E` |

</details>

`0x003A3010(data, size, key)` and `0x003A31A0`, called from effect types¹, build a GS packet around the data, with the blend
word of the current mode, and file it at `+0x00` with no callback and no command. The drain does
nothing with such an entry: it calls a callback when there is one and otherwise submits only when
`+0x00` is null².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0044D4A0`, `0x00453150`, `0x00460BC0`, `0x00522300`; `0x0045BAE0` |
| ² | `0x003A38BA`-`0x003A38CD` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

Draw-list entry (`0x28`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u64` |  | callback argument |
| `+0x08` | `u32` |  | sort key; mask `0xF0000000` pass nibble |
| `+0x10` | `void*` | callback |  |
| `+0x18` | `void*` |  | node that holds the command |
| `+0x20` | `u32` | flags |  |

</details>

## Operations

Per frame, six layer requests and up to 40 group draws, each walking the drawn
emitters of one group; each blended primitive costs one draw-list entry, and the list holds 40,960.

## State

<details>
<summary>Show the state it keeps</summary>

The pass nibble `0x02AEE910`, the blend pair `0x02AEE900` / `0x02AEE908`, the draw list `0x02F8F2F8` with its
count `0x02F8F2C6`, and the packet cursor `0x02F8F2D0` / `0x02F8F2D8` over `0x02F8F308`.

When `0x003A3740` empties the draw list it stores the count it drained in `0x02F8F2CC` and keeps the larger of that count
and `0x02F8F2CE` in `0x02F8F2CE`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A3929`-`0x003A3973` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02F8F2CE` | `u16` | 0 (zero-filled tail) | the largest number of entries the draw list has held when drained | `0x003A3740` (`0x003A3973`); `0x003A3670`, 0 (its 4-byte clear of `0x02F8F2CC`, `0x003A36E6`) | `0x003A3740` (`0x003A395E`) |

</details>

## Modding notes

- An effect's display layer is the high nibble of its instance word `+0x378`; its group is the
  instance kind. Group 8 is never drawn.
- More than 40,960 entries filed between two drains¹ overrun the draw list; nothing checks the count. Each
  grouped pass `0x00259030` ends with a drain, so the limit holds for one pass and not for the whole frame.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003A3740` |

</details>

## Related

- [Effect element runtime](effect-element-runtime.md): instances, emitters, the update and timeline tracks.
- [Effect anchors and targets](effect-anchors-and-targets.md): anchor queries and target slots.
- [Effect file loading](effect-file-loading.md): battle effect slots and the loaded-file queue.
- [Effects on actors and scripts](effects-on-actors-and-scripts.md): numbered effects on actors and script effect slots.
- [Effect element types](effect-element-types.md): what each type does in its methods.
- [Frame update order](../Engine-Core/frame-update-order.md): where the update pass runs.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 99 calls with 20 other topics</summary>

**Characters and objects** (explained on [event scenes](../Scripts-And-Script-Commands/event-scenes.md), [debug menu](../Engine-Core/debug-menu.md), [frame update order](../Engine-Core/frame-update-order.md), [identifier spaces](../Engine-Core/identifier-spaces.md), [force fight mode](../Engine-Core/force-fight-mode.md), [party verbs](../Scripts-And-Script-Commands/party-verbs.md), [ko and game over](../Status-Effects-And-KO/ko-and-game-over.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0024DA40`](lens-flares.md) (on lens flares) | calls | [`0x00263C30`](effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x00263FF0`](effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x00358940`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor manager: get record by ordinal (on party during scenes)<br>[`0x003589B0`](effect-anchors-and-targets.md) Actor handle: encode registry entry (on effect anchors and targets) |
| [`0x0024E910`](effect-lifecycle.md) (on effect lifecycle) | is called by | [`0x002628B0`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes) |
| [`0x003ACA90`](effect-drawing.md) | is called by | [`0x002628B0`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes)<br>[`0x0026C8C0`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) Actor manager: bind loaded definition payload (on character se tables chse) |
| [`0x003B8670`](effect-file-loading.md) (on effect file loading) | calls | [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes)<br>[`0x0026A430`](effect-file-loading.md) (on effect file loading)<br>[`0x002EB740`](character-effects.md) (on character effects)<br>[`0x003588B0`](../Characters-And-Objects/actor-record.md) Actor handle: resolve registry entry by packed id (on actor record) |

**Sound and music** (explained on [animation sounds](../Sound-And-Music/animation-sounds.md), [effect anchors and targets](effect-anchors-and-targets.md), [sound banks](../Sound-And-Music/sound-banks.md), [effect element runtime](effect-element-runtime.md), [mpk map pack](../World-Areas-And-Travel/mpk-map-pack.md), [frame update order](../Engine-Core/frame-update-order.md), [sound effects](../Sound-And-Music/sound-effects.md), [force fight mode](../Engine-Core/force-fight-mode.md), [character effects](character-effects.md), [file requests and the read queue](../Game-Files-And-Data-Tables/file-requests-and-the-read-queue.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00181DD0`](effect-drawing.md) | is called by | [`0x00332C40`](../Sound-And-Music/spatial-sound.md) (on spatial sound)<br>[`0x003B99D0`](effect-anchors-and-targets.md) (on effect anchors and targets)<br>[`0x003D7CE0`](../Sound-And-Music/sound-banks.md) (on sound banks)<br>[`0x003D7DC0`](../Sound-And-Music/sound-banks.md) (on sound banks)<br>[`0x003D7E90`](../Sound-And-Music/sound-banks.md) (on sound banks) |
| [`0x00229EA0`](effect-drawing.md) | is called by | [`0x003638B0`](../Sound-And-Music/map-sounds.md) (on map sounds) |
| [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x0036F460`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x0024D540`](effect-drawing.md) | calls | [`0x003B3D20`](effect-drawing.md) |
| [`0x003B3D20`](effect-drawing.md) | calls | [`0x002DF0F0`](../Sound-And-Music/sound-effects.md) (on sound effects)<br>[`0x003B3E40`](character-effects.md) (on character effects) |
| [`0x003B8670`](effect-file-loading.md) (on effect file loading) | calls | [`0x002DF660`](../Sound-And-Music/audio-manager.md) (on audio manager)<br>[`0x003B3EA0`](character-effects.md) (on character effects)<br>[`0x003B99D0`](effect-anchors-and-targets.md) (on effect anchors and targets) |

**Engine core** (explained on [frame update order](../Engine-Core/frame-update-order.md), [game application](../Engine-Core/game-application.md), [text drawing](../Menus-And-HUD/text-drawing.md), [global state accessors](../Engine-Core/global-state-accessors.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0017F6B0`](effect-drawing.md) | is called by | [`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake) |
| [`0x00181DD0`](effect-drawing.md) | is called by | [`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake) |
| [`0x00183090`](effect-drawing.md) | is called by | [`0x0022A580`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x00184740`](effect-drawing.md) | is called by | [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x001B2530`](effect-drawing.md) | calls | [`0x0017D980`](effect-drawing.md) |
| [`0x001DB840`](../Engine-Core/ps2-vif1-vu1-emulation.md) (on ps2 vif1 vu1 emulation) | calls | [`0x001A1470`](gi-render-commands.md) (on gi render commands) |
| [`0x001FBD80`](effect-drawing.md) | calls | [`0x001A1470`](gi-render-commands.md) (on gi render commands) |
| [`0x001FBD80`](effect-drawing.md) | is called by | [`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake) |
| [`0x0022A580`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x001E0560`](../Engine-Core/game-application.md) (on game application)<br>[`0x001E0580`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x001E05E0`](../Engine-Core/game-application.md) (on game application)<br>[`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x0022AF50`](graphics-thread-handshake.md) (on graphics thread handshake)<br>[`0x0022B000`](graphics-thread-handshake.md) (on graphics thread handshake)<br>[`0x0022B6E0`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar)<br>[`0x0022B7E0`](graphics-thread-handshake.md) (on graphics thread handshake)<br>[`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake)<br>[`0x0022BC20`](graphics-thread-handshake.md) (on graphics thread handshake) |
| [`0x0022A580`](../Engine-Core/frame-update-order.md) (on frame update order) | is called by | [`0x0022A490`](../Engine-Core/game-application.md) (on game application) |
| [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x001EC690`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x001EC760`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x00374FD0`](screen-fades.md) (on screen fades) |
| [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) | is called by | [`0x0022A580`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x0022B0B0`](effect-drawing.md) | is called by | [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x0022AF50`](graphics-thread-handshake.md) (on graphics thread handshake) |
| [`0x0024D540`](effect-drawing.md) | calls | [`0x00229EA0`](effect-drawing.md) |
| [`0x0024D540`](effect-drawing.md) | is called by | [`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake)<br>[`0x0022BC20`](graphics-thread-handshake.md) (on graphics thread handshake) |
| [`0x0024DE30`](effect-drawing.md) | is called by | [`0x001EC760`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x002F4020`](effect-drawing.md) | calls | [`0x001EDDA0`](effect-element-runtime.md) (on effect element runtime) |
| [`0x00358350`](effect-drawing.md) | is called by | [`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake) |
| [`0x003583F0`](effect-drawing.md) | is called by | [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x0022AF50`](graphics-thread-handshake.md) (on graphics thread handshake)<br>[`0x0022B000`](graphics-thread-handshake.md) (on graphics thread handshake)<br>[`0x0022B8C0`](graphics-thread-handshake.md) (on graphics thread handshake)<br>[`0x0022BC20`](graphics-thread-handshake.md) (on graphics thread handshake)<br>[`0x00374FD0`](screen-fades.md) (on screen fades) |
| [`0x003B8670`](effect-file-loading.md) (on effect file loading) | calls | [`0x001EDDA0`](effect-element-runtime.md) (on effect element runtime) |
| [`0x00862E50`](effect-drawing.md) | calls | [`0x001A1470`](gi-render-commands.md) (on gi render commands) |
| [`0x00862FD0`](effect-drawing.md) | calls | [`0x001A1470`](gi-render-commands.md) (on gi render commands) |
| [`0x008647C0`](effect-drawing.md) | calls | [`0x001A1470`](gi-render-commands.md) (on gi render commands) |
| [`0x00864E00`](effect-drawing.md) | calls | [`0x001A1470`](gi-render-commands.md) (on gi render commands) |

**Controls and input** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0022A580`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x0035E9B0`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x00360080`](../Engine-Core/frame-update-order.md) (on frame update order) |
| [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x0017DE60`](../Controls-And-Input/on-screen-keyboard.md) (on on screen keyboard)<br>[`0x002498B0`](../Controls-And-Input/controls.md) (on controls)<br>[`0x00250180`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x0035AE30`](../Controls-And-Input/vibration.md) (on vibration)<br>[`0x0035AF20`](../Controls-And-Input/vibration.md) (on vibration)<br>[`0x0035E9A0`](../Engine-Core/frame-update-order.md) (on frame update order)<br>[`0x0035FF90`](../Controls-And-Input/controls.md) (on controls)<br>[`0x0036FDF0`](../Controls-And-Input/controls.md) (on controls)<br>[`0x0036FF70`](../Story-Events-And-Hunts/script-censuses.md) (on script censuses)<br>[`0x0036FFD0`](../Controls-And-Input/controls.md) (on controls) |

**Movement and pathfinding** (explained on [the frame](../PhyreEngine/the-frame.md), [heading speed to position delta](../Movement-And-Pathfinding/heading-speed-to-position-delta.md), [effect anchors and targets](effect-anchors-and-targets.md), [party control modes](../Engine-Core/party-control-modes.md), [script name bindings](../Scripts-And-Script-Commands/script-name-bindings.md), [facing and steering](../Movement-And-Pathfinding/facing-and-steering.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0022B0B0`](effect-drawing.md) | calls | [`0x00357780`](../Menus-And-HUD/hud.md) (on hud) |
| [`0x003B8670`](effect-file-loading.md) (on effect file loading) | calls | [`0x0024B6F0`](effect-file-loading.md) (on effect file loading)<br>[`0x0024C6B0`](effect-element-runtime.md) (on effect element runtime)<br>[`0x0024C870`](effect-element-runtime.md) (on effect element runtime)<br>[`0x0024F9B0`](effect-file-loading.md) (on effect file loading)<br>[`0x00265200`](../Scripts-And-Script-Commands/party-during-scenes.md) (on party during scenes)<br>[`0x0026AF80`](effect-file-loading.md) (on effect file loading)<br>[`0x0026B5A0`](effect-file-loading.md) (on effect file loading) |

**Party** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x00358BB0`](../Engine-Core/frame-update-order.md) (on frame update order) |

**Steam and achievements** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x00316930`](../Steam-And-Achievements/achievements.md) (on achievements) |

**Game files and data tables** (explained on [frame update order](../Engine-Core/frame-update-order.md), [standard file formats](../Game-Files-And-Data-Tables/standard-file-formats.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x00324510`](../Game-Files-And-Data-Tables/file-requests-and-the-read-queue.md) (on file requests and the read queue) |
| [`0x0024C970`](script-screen-effects.md) (on script screen effects) | calls | [`0x0024EF90`](../Game-Files-And-Data-Tables/standard-file-formats.md) (on standard file formats)<br>[`0x0024F240`](../Game-Files-And-Data-Tables/standard-file-formats.md) (on standard file formats) |

**Scripts and script commands** (explained on [zone changes and mapjump](../World-Areas-And-Travel/zone-changes-and-mapjump.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00229EA0`](effect-drawing.md) | is called by | [`0x00354D00`](../World-Areas-And-Travel/zone-changes-and-mapjump.md) (on zone changes and mapjump) |

**Menus and HUD** (explained on [frame update order](../Engine-Core/frame-update-order.md), [clan primer](../Menus-And-HUD/clan-primer.md), [widget messages](../Menus-And-HUD/widget-messages.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00181DD0`](effect-drawing.md) | is called by | [`0x0024B9B0`](effect-element-runtime.md) (on effect element runtime) |
| [`0x00229EA0`](effect-drawing.md) | is called by | [`0x002468A0`](../Menus-And-HUD/menu-lists.md) (on menu lists)<br>[`0x00246C20`](../Menus-And-HUD/widgets.md) (on widgets) |
| [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x00254E50`](../World-Areas-And-Travel/game-over.md) (on game over) |
| [`0x0024C060`](effect-element-types.md) (on effect element types) | is called by | [`0x0024B9B0`](effect-element-runtime.md) (on effect element runtime) |
| [`0x0024ED80`](effect-drawing.md) | is called by | [`0x0024B9B0`](effect-element-runtime.md) (on effect element runtime) |

**World, areas and travel** (explained on [debug logging](../Engine-Core/debug-logging.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0022A770`](../Engine-Core/frame-update-order.md) (on frame update order) | calls | [`0x00314020`](../Movement-And-Pathfinding/movement-bodies-and-separation.md) (on movement bodies and separation) |

</details>
