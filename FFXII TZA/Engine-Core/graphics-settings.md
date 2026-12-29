[Home](../../README.md) / [Engine core](README.md) / Graphics settings

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Graphics settings: the render settings block, its scene-config keys, its defaults and the shader constants it feeds | system | Engine core | Main loop and game states | The static block at 0x02CB7FD0 that holds the remaster's render settings: the two constructors that write its defaults, the two scene-config loaders that overwrite thirty of them from named keys, the eight shadow-map matrices and the derived shadow scalars written into it every frame, the snapshot the frame builder compares against the last one before it rewrites the shader constant buffer, the post-process and shadow objects the other keys land in, the second run of character-light settings outside the block, the developer-menu rows that step the fields, and the tonemap byte the scene config switches. | 0x02CB7FD0, 0x00162410, 0x005DC720, 0x005DC580, 0x005DC430, 0x008AB7C0, 0x001C7940, 0x001C3D50, 0x001FF740, 0x001C51D0, 0x00200B50, 0x00200B80, 0x00200BE0, 0x001F0AD0, 0x001EF6D0, 0x00187950, 0x006084B0, 0x005DEC50, 0x00604750, 0x001D1660, 0x001CD0E0, 0x001846B0, 0x001846F0, 0x00193F70, 0x00194300, 0x00194250, 0x00194290, 0x001A9930, 0x0018EEE0, 0x00193D50, 0x001C5750, 0x001A9AA0, 0x001A9A70, 0x001A9AD0, 0x001A7770, 0x001A9ED0, 0x001802E0, 0x001A9DA0, 0x001A9D70, 0x001A9B30, 0x001A7E40, 0x001A97F0, 0x005DDDB0, 0x00214C30, 0x00214B90, 0x001CC800, 0x001CC920, 0x001F38B0, 0x01FD3AE6 |

## What the player sees

The remaster draws things the PlayStation 2 original could not: depth of field that blurs the
background, ambient occlusion in corners, image-based lighting on skin and metal, cascaded
shadows, water with reflection and refraction, and a post-processing pass over the whole frame.
The options menu can switch several of them on or off or pick a quality level ([game settings](../Saving-Loading-And-Settings/game-settings.md)),
but no option has a strength slider.

Their strengths are shipped as numbers: each area's scene configuration sets some of them, a cutscene's own
configuration sets some for its scene, a summon scene's own file or an event script can change the depth of field, and
the rest stay at the values compiled into the game.

All of these numbers live in one settings block. Every frame the game copies the block, compares the copy with the
previous frame's, and only when something changed rewrites the list of values the shipped shaders read, so a changed
number shows from the next frame on.

## How it works

### The block and its defaults

The settings live in one C++ static object at `0x02CB7FD0`. Its initializer `0x00162410` runs the constructor `0x005DC720`
on it and registers the destructor `0x008AB7C0` with `atexit`. The constructor writes the object out to `+0x1020`:
`0x005DC580` fills `+0x000` to `+0x0C7`, `0x005DC430` fills `+0x0D0` to `+0x187`, the constructor itself fills `+0x42C` to
`+0x4A8`.

Its own stores are the word `+0x42C` = 0 (both bytes, `+0x42C` and `+0x42D`), `+0x438` to `+0x447` = 0, `+0x448` =
1.0, `+0x450` = 0, `+0x454` = -0.5, `+0x458` = 0.5, `+0x460` = 0.5, the byte `+0x464` = 1 and `+0x468` = 7.0¹. It then zeroes `+0x478`, `+0x480`, the word `+0x488`, `+0x490`, `+0x498`, `+0x4A0` and
`+0x4A8`², sets up the lock at `+0x4B0`³, zeroes the slot index
`+0x4D8`⁴ and the three pointers of the callback vector at `+0x1010`, `+0x1018` and `+0x1020`⁵, and returns the block.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005DC756`-`0x005DC7A4` |
| ² | `0x005DC7AE`-`0x005DC7D5` |
| ³ | `0x005CC8A0`, `0x005DC7E3` |
| ⁴ | `0x005DC7E8` |
| ⁵ | `0x005DC85D`-`0x005DC86B` |

</details>

The destructor loads the block's address and jumps to `0x005DDDB0`, which frees the callback vector at `+0x1010` (below)
and the arrays at `+0x4A0` and `+0x478`. The vector is freed only when its begin pointer is non-null: `0x001A5A80` gets
the begin pointer and the capacity in 8-byte entries, and the three pointers are zeroed¹. Each
array is a count word with its pointer 8 bytes on (`+0x4A0` with `+0x4A8`, `+0x478` with `+0x480`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005DDDD8`-`0x005DDDF8` |

</details>

While bit `0x80000000` of the count is clear, the pointer and the count without that bit go to `0x005F01B0`¹, which runs `0x00616420` on each `0x50`-byte element (after `0x0062B7B0` when `0x00625EC0` answers non-zero),
or to `0x005F03A0`², which frees the pointer at `+8` of each `0x18`-byte entry when it is non-null and its
bit `0x1` is clear; both then free the array with `_aligned_free`³. Either way the pointer and the count
are then zeroed⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005DDE18` |
| ² | `0x005DDE47` |
| ³ | `0x00584730` |
| ⁴ | `0x005DDE1E`-`0x005DDE25`, `0x005DDE4D`-`0x005DDE54` |

</details>

`0x00616420(element)` runs the wait `0x0062B020` and the release `0x0062B7B0`¹, frees the ring array
`+0x20` with `0x00584730` only while bit `0x80000000` of the count `+0x18` is clear, the count is above 1 and the
pointer is non-null², zeroes both³ and ends in a jump to `0x0016D6A0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00616432`, `0x0061643B` |
| ² | `0x00616441`-`0x00616461` |
| ³ | `0x00616469`, `0x0061646D` |

</details>

The constructor then runs the first two again on the block images inside the two snapshot slots at `+0x4E0` and
`+0xA78` (a slot is `0x598` bytes and carries the block image at its `+0x110`, so the copies sit
at `+0x5F0` and `+0xB88`), so that the first frame's comparison has something to compare against.
It also writes its own `+0x42C` to `+0x468` values into each image at the same offsets¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005DC818`-`0x005DC849` |

</details>

The defaults are immediates in those three bodies; the table
[graphics-settings.tsv](graphics-settings.tsv) carries every one except `+0x0B4`, which `0x005DC580` sets to 4¹ and which has no row.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005DC695` |

</details>

The first `0x190` bytes are the tunables the developer menu steps ([debug menu](debug-menu.md)):
`0x001D1660`'s arms touch 86 addresses in the block, 84 of them below `+0x190`. 78 floats are stepped with
`addss` and `subss`; the bytes `+0x000`, `+0x014`, `+0x178` and `+0x464` and the dword `+0x180` are flipped
between 0 and 1 with `cmp` and `sete`; the int `+0x16C` is cycled from 0 to 2; `+0x17C` is set to 1 when the
menu's own counter `+0xC2C` (cycled from 0 to 3) is 1 or 3, else to 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D1B50`-`0x001D1BAF` |

</details>

Row 28 alone sets `+0x0B0`, to a weighted sum of three values of the `0x001A9930` object¹;
it also saves and clears `+0x000`, `+0x014` and `+0x160` to `+0x168`, and puts all of them back when switched
off². The console's row renderer `0x001CD0E0` reads 84 of the 86 back to print the current
value beside the label; it does not read `+0x0B0` or `+0x17C`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D1A10`-`0x001D1A48` |
| ² | `0x001D1A55`-`0x001D1B04` |

</details>

### The scene-config loaders

`0x001C7940` (an area's scene config) and `0x001C3D50` (a cutscene's) read settings out of a string-keyed map.
`0x001FF740(map, "key")` finds the entry, `0x00200BE0` tests its type tag for 6 ("absent"), `0x00200B50` reads it as a float
(tag 2 `cvtpd2ps`, tag 1 `cvtdq2ps`, else 0) or `0x00200B80` as an integer, and the value is stored. `0x001FF740` copies
the key into an EASTL string, passes it to `0x001FF6B0`¹, frees the copy and returns `0x001FF6B0`'s answer.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FF81D` |

</details>

`0x001FF6B0` first turns a value whose tag is not 3 (a map) into an empty map¹; then
`0x001FF4F0` returns the value of the entry with that key, and for a key the map lacks it inserts an entry whose value
has tag 6 (`0x001FF5E1`, `0x001FFD40` at `0x001FF647`) and returns that. A key that is asked for and missing therefore
becomes an absent entry of the map.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002001F0`, `0x001FF6CF`-`0x001FF713` |

</details>

`0x002001F0(value)` switches on the value's kind dword `+0` and returns for a kind above 5 (`0x002001FF`-`0x00200205`, table
`0x002002C0`). It frees the payload `+8` through `0x00809950`: kind 0 a string object of `0x20` bytes after its own
buffer, kind 1 four bytes, kind 2 eight bytes, kind 3 a map of `0x38` bytes after `0x00200140`, kind 4 a vector of
`0x20` bytes after `0x001C36F0`, kind 5 one byte.

`0x001C36F0` runs `0x002001F0` on each of the vector's `0x10`-byte values and then frees its buffer, when there is one,
through slot `+0x18` of the allocator at `+0x18`¹. A null payload of kind 0, 3 or 4 frees
nothing².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C3709`-`0x001C3744` |
| ² | `0x0020021F`, `0x0020026B`, `0x0020028B`, `0x002002AB` |

</details>

`0x00200BA0` reads it as a string: the string object at
`+8` for tag 0, otherwise `0x01F83130`, an empty string that the initialiser `0x0015D2F0` builds at start-up
on the shared byte `0x02EBA2E0` ([EASTL strings](../Third-Party-Libraries/eastl-strings-and-containers.md)).

The area loader inlines a two-level lookup: the given map, then the global defaults at `0x01F813C8` when the tag is 6.
The cutscene loader calls `0x001C51D0(map, "key")` (its only caller), a four-level chain: the given map, then the
`Common` section of the current scene map (`0x01F813D8 + 0x01F813F8 × 0x10` when `0x01F81418` is set, else `0x01DF6E50`'s),
then `0x01F81328`, then `0x01F813C8`. Each level is a `0x001FF740` lookup whose tag `0x00200BE0` tests for 6¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C51E0`, `0x001C5248`, `0x001C5263` |

</details>

The first level whose entry is not absent is looked up once more and returned¹, and `0x01F813C8`
is returned without a test². With `0x01F81418` set, the scene map `0x01F813D8 + 0x01F813F8 × 0x10` is used only
while it is not absent itself; otherwise the chain takes `0x01DF6E50`'s document, as in mode 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C52B3`, `0x001C529E` |
| ² | `0x001C5288` |
| ³ | `0x001C5213`-`0x001C522C` |

</details>

`0x001C3D50(mode)` keeps the mode in `0x01F81418` and picks the document whose cut section it reads.
- In mode 0 that is `0x01DF6E50`.
- In mode 1, the second-screen run, it is `0x01DF6E58`. The cut section comes from `0x001FF6B0(document, name)`
 ¹.
- `0x001C3D50` sets `0x01DF6E58` on every call that gets past its first tests. Normally it holds the slot's `_2ndScreen`
  document, `0x01F813D8 + slot × 0x10`². In mode 1, while the crossfade byte `0x01F81280` is set and that
  document is absent³, it holds the slot's main document `0x01F813A8 + slot × 0x10` instead⁴.
  When the document it picked is also absent, the call returns 0⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C3E9F`-`0x001C3EBB` |
| ² | `0x001C3E78` |
| ³ | `0x00200BE0` |
| ⁴ | `0x001C3E5A` |
| ⁵ | `0x001C3E84`-`0x001C3E8B` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01DF6E58` | `void*` | `0x01F813D8`, slot 0's second-screen document | the document a second-screen (mode 1) cutscene settings run reads its cut section from | `0x001C3D50` (`0x001C3E5A`, `0x001C3E78`) | `0x001C3D50` (`0x001C3E98`, in mode 1 only; in mode 0 `rcx` is replaced by `0x01DF6E50`'s value at `0x001C3EB8`) |

`0x001C52C0(map, key, map_key)` is the same chain with two key names: the given map is asked for the third
argument¹, and the `Common` section, `0x01F81328` and `0x01F813C8` for the second². The cutscene loader calls it three times³, with
`mCascadePartition0_1` and `mCascadePartition0`, and the same pairs for 1 and 2.
`0x001CC9A0(out, n)` makes the decimal string of n (`"%d"`, `0x008F6D3C`) that `0x001C5570` and `0x001CC600` append to
their key names.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C52D5` |
| ² | `0x001C533A`, `0x001C5350`, `0x001C536B` |
| ³ | `0x001C4760`-`0x001C47BA` |

</details>

Thirty keys land in the block, twenty-nine through the float reader and `mMapEnableShadowFade`
as `value == 1` at `+0x42C` through the integer reader¹; `mMapShadowFadeRange` at
`+0x43C` is raised to 0.9 when the file gives less²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C8F2B` |
| ² | `0x001C8FAB` |

</details>

- the four `chrFresnelSpecular*` at `+0x0D0` to `+0x0DC`;
- `mMapAmbientColorR/G/B` at `+0x0A0` to `+0x0A8`, `mMapAmbientColorCutPercent` at `+0x0B0` and
  `mMapIrrCubemapIntensity` at `+0x09C`;
- `mDebugRefractionFactor` and the seven `mDebugWater*` at `+0x074` to `+0x090`, `mWaterBias` at
  `+0x098`;
- the eye modifiers `mEyeMap*` at `+0x028`, `mEyeAB*` at `+0x104`, `+0x108` and `+0x114`,
  `mEyeA*` at `+0x134` and `mEyeB*` at `+0x158`;
- `mCubemapIntensity` at `+0x168` (`0x001846F0` parks it in `0x01F7F53C` and zeroes it, `0x001846B0`
  restores it, around the work those two bracket) and the four `mMapShadow*Fade*` at `+0x438`
  to `+0x444`.

`0x001846F0(n)` and `0x001846B0` open and close the monster viewer ([clan
primer](../Menus-And-HUD/clan-primer.md#the-monster-viewer)); their only call sites are `0x0057025A` and `0x00570355`. Both first
run `0x001E0580`, which clears `0x01F82D31` and `0x01F82D32`¹. `0x001846F0` saves `mCubemapIntensity`
(`+0x168`, `0x02CB8138`) in `0x01F7F53C`², stores 0 there³, posts a
`MonsterGallerySoftParticleEnable` command with byte 0 through `0x0018CCF0([0x01F7F5E8], 0)`⁴ and
tail-jumps to `0x001EB7B0(viewer, n)` on the viewer `0x001EBA40()`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001846F8`, `0x001846B4` |
| ² | `0x00184708` |
| ³ | `0x00184710` |
| ⁴ | `0x00184718`-`0x00184722` |
| ⁵ | `0x00184727`-`0x00184736` |

</details>

`0x001846B0` runs `0x001EB940` on the viewer¹, restores `+0x168` from `0x01F7F53C`² and tail-jumps to `0x0018CCF0([0x01F7F5E8], 1)`, the same command with byte 1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001846B9`-`0x001846C1` |
| ² | `0x001846C6`-`0x001846CE` |
| ³ | `0x001846D6`-`0x001846E4` |

</details>

The same loaders write everything else somewhere other than the block, among others:

- into the post-process parameter object (`0x4A8` bytes, allocated on first use by `0x00193D50` into `0x01F7F5F0`, and
  cached again at `0x01F81300` by the static initializer `0x0015CAF0`): `EnableAO` at `+0x198`, `mGammaValue` at `+0xF0`
 ¹, the unsharp mask, the glare, the colour correction, `EnableYebis` (`0x00194290`, the YEBIS pass's switch
  at `+0xA0`, `+0xA1`, `+0x1F0`) and the motion blur at `+0x334` to `+0x33C`;
- into the same object, the depth of field: `EnableDof`, `mDofApertureFnumber` and `mDofFocusDistance` at `+0x110` to
  `+0x120` through `0x00194250`;
- a cutscene with a `PresetDof` section selected (the slot in `0x01F81400` is not -1, `0x001C4048`; `0x001C6E20` sets it)
  reads the pair from that section, which stands in its `Common`, and stores the enable 1 without reading `EnableDof`
 ²; the area loader also stores the enable 1³ and fills `+0x11C` from
  `mDofSpecialApertureFnumber`⁴;
- `0x00194250(object, enable, focus, aperture, a, b)` stores `+0x11C` = a, `+0x120` = b, `+0x114` = focus, `+0x118` =
  aperture and the byte `+0x110` = enable⁵, with no test;
- into the shadow object (`0xB08` bytes, constructor `0x001EF2D0`, allocated on first use by
  `0x001F0850` into `0x01F82EA8` and cached again at `0x01F812C8` by `0x0015CC00`): `ShadowBias` at
  `+0x898`, `ShadowValueR/G/B` at `+0xEC` to `+0xF4`, `mCascadePartition*` at `+0x870`,
  `m_iPCFBlurSize*` at `+0x890` and `+0x894`, `EnableShadow` at `+0`;
- the cutscene loader also sends `mShadowValueLerpMin*` to the shadow object's `+0x140` and
  `+0x144`, where the area loader sends them to `[0x01F81168]`;
- into `[0x01F81168]`: `EnableIBL` at `+0x2E4` (and the byte `0x01DFE190`), the water tiling and
  sampling at `+0x2E8` to `+0x308`, `EnableMapNormalMap` at `+0x3D9`;
- the area loader also reads `lightShaft*`, `lightHeight` and `lightOrientation` 1 to 3,
  `mMapLightColor` R/G/B, `mMapFarPlane`, `m2dBgNpc*`, `mShadowVertexBlend*`, `mShadowAngle*`,
  `mMapObjectShadowFade*`, `mMapShadowDepthBias`, `mMapShadowSlopeOffset`, `earlyAO`,
  `mEarlyWaterDraw` and `mUseSubCameraForShadow`, each into its own subsystem object;
- the second run of thirteen character-light settings: `mMapChrAmbientIntensity` R/G/B at
  `0x01F82ED8`, `mMapChrAmbientOffset` R/G/B at `0x01F82EE8`, `mMapChrDirLightColorIntensity` R/G/B at
  `0x01F82EF8`, `mChrShadowSlopeOffset` at `0x01F82EF4`, `mChrShadowDepthBias` at `0x01F82F08`, and
  `mMapChrUpwardDirLight*` at `0x01DFE198` / `0x01DFE19C`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00194300` |
| ² | `0x001C41E0` |
| ³ | `0x001C7B86` |
| ⁴ | `0x001C7B88` |
| ⁵ | `0x0019425C`-`0x0019427C` |

</details>

`mEarlyWaterDraw` lands as `value == 1` (the loader's own `cmp` and `sete`) in the dword `0x01F7F504` (`0x00182FE0`, called at
`0x001C9146`); its getter `0x0017FE20` is read by the frame draw `0x0022B0B0` ([frame update order](frame-update-order.md)).

### The map-art context's keys

Several area keys land in the map-art context `[0x01F81168]` (getter `0x001A9930`) through its own setters. The three
`m2dBgNpcAnimRotation` keys, authored in degrees, are converted with `v / 180 × π`: `…Speed` by `0x001A9AA0` to
`+0x480`, `…Limit` by `0x001A9A70` to `+0x484`, `…SpeedMargin` by `0x001A9AD0` to `+0x488`. A setter that changes its
field calls `0x001A7770`, which resets every entry of the map at `+0x490`: angle `+0x30` = 0, limit `+0x28` = `+0x484`,
speed `+0x24` = `+0x480` plus a `rand()` offset inside ±`+0x488`. The load `0x001A5B30` also calls it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A69C4` |

</details>

With an empty map it returns at once¹. The offset is `2 × +0x488 × rand() / 32767 - +0x488`
(`0x001A77E4`-`0x001A7811`, 32767.0 at `0x008F6834`), and `rand()` is drawn only while `+0x488` is non-zero²; with `+0x488` = 0 the speed is `+0x480` itself.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A7790`-`0x001A7793` |
| ² | `0x001A77DD`-`0x001A77E2` |

</details>

The map-art update `0x001A9ED0` then moves each angle by speed × frame time and reverses the speed when the angle goes
past the limit on either side, but only while both `+0x480` and `+0x484` are non-zero¹ and the
map has an entry². The new angle is speed × dt + angle in double precision, dt being the double second
argument³. The speed's sign flips when the angle is above `+0x28` while the speed is positive,
or below minus `+0x28` while it is 0 or negative⁴; an angle equal to the limit keeps its speed.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A9FDC`-`0x001A9FFF` |
| ² | `0x001AA013` |
| ³ | `0x001AA030`-`0x001AA04D` |
| ⁴ | `0x001AA052`-`0x001AA072` |

</details>

Before the sway the update runs the map-art load check and the pass over the views' byte `+0x251` that [map
art](../World-Areas-And-Travel/map-art.md#the-context) describes. The draw-list build `0x002F5550` reads a model's angle
through `0x001802E0` (`0x001A7410`:
the entry with that model's index, 0 without one) and multiplies the model's placement by a
rotation of that angle¹. The 2D background figures therefore sway back and forth,
each at its own speed.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00202F00` |

</details>

The three per-slot shadow sets are stored by slot index and applied for the current slot:

- `mShadowValueLerpMinForMap`, `…Map2`, `…Map3` go through `0x001A9DA0(ctx, i, v)` to `+0x338 + i × 4`,
  and the three `…ForChr` keys through `0x001A9D70` to `+0x344 + i × 4`;
- `lightHeight` and `lightOrientation`, `…2` and `…3`, read only when the area's own file has both
  `lightOrientation` and `lightHeight` (`0x001C7F41`-`0x001C7F6F`; `…2` and `…3` then come from the area's file or
  `init.json`), become
  a direction (`0x001C4F50`, the two angles in degrees) that `0x001C78D0` hands to `0x001A9B30(ctx, i, x, y, z)`
  at `+0x374 + i × 0xC`, setting the byte `+0x398`; without them the loader clears `+0x398`;
- the cutscene loader's `0x001C7850(height, orientation)` makes the same direction and passes it, with its third
  component (z) negated¹, straight to the shadow object²;
- the cascade rows of `mCascadePartition%d_%d` sit at `+0x350 + i × 0xC`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C7895` |
| ² | `0x001F0850`, `0x001F08A0` |

</details>

After each of these the setter (or `0x001AA3B0` after the cascade loop and after each light)
calls `0x001A7E40(ctx, slot - 1)`, slot being `0x00265920()`: the developer menu's weather-slot override
`0x0017D490` when positive, else the area's slot byte `+0x1060` plus 1. `0x001A7E40` copies that slot's map and character
values to the shadow object's `+0x140` and `+0x144`, its cascade row to `+0x870` to `+0x878`, and, while `+0x398` is
set, its direction through `0x001F08A0` to the shadow object's `+0xFC` to `+0x104` (normalised) and the block's `+0x450`
to `+0x458`.

It takes the shadow object from `0x001F0850()`¹, which builds it on first use, writes `+0x144` before
`+0x140`², passes the direction as a stack copy of its three floats with the third argument 1³, and uses the slot index without a bound⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A7E5A` |
| ² | `0x001A7E6D`, `0x001A7E7A` |
| ³ | `0x001A7E9D`-`0x001A7EC5` |
| ⁴ | `0x001A7E54` |

</details>

The map-art constructor `0x001A2130` registers `0x001A97F0` as a callback of the block (`0x0060B720`
appends it to the vector at `+0x1010`). The callback writes `mapIrrCubeMapFactor` (`+0x0B8`) =
the context's `+0x2DC` while `EnableIBL` (`+0x2E4`) is set and `0x001AC720(0x001AD440(), 0)` returns
an object, else 0. It writes `rtWidth` / `rtHeight` (`+0x0C0` / `+0x0C4`) from the render manager's target
(`0x001867B0`, its `+0x28` and `+0x2C` as floats), and `m_mapFadeHeight` (`+0x448`) = the context's `+0x32C` while
`+0x328` is set, else 1.0.

`0x001867B0` runs on the render manager `0x00189120()` and returns its target entry¹; the callback
takes the entry's first pointer while the entry's byte `+0x08` is clear and reads `+0x28` and `+0x2C` of what it
points to as unsigned 32-bit integers²; with the byte set it reads them through a null pointer³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A9834`-`0x001A983C` |
| ² | `0x001A9841`-`0x001A985F` |
| ³ | `0x001A984C`-`0x001A9854` |

</details>

The character render-object manager's constructor `0x001BC9D0` registers `0x001BD9D0` the same way¹. It
writes the block's `+0x184`²: 0 while byte `+0x118` of `0x001EBA40()` is set, otherwise `0x01DFE194`
when `0x01DFE190` is set and that value is at least 0.001 in size, else 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001BCC6C` |
| ² | `0x02CB8154` |

</details>

Two more fields follow the light direction and the far plane. The byte `+0x464`¹ switches subsurface
scattering: its execute `0x001F3740` does nothing unless both it and `0x01DFE0C4` are set², and
the developer menu `0x001D1660` flips it³. The float `+0x468`⁴ is a tunable that the developer
menu steps⁵ and the console prints⁶; the snapshot copies both⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02CB8434` |
| ² | `0x001F3749`, `0x001F3759` |
| ³ | `0x001D298A` |
| ⁴ | `0x02CB8438` |
| ⁵ | `0x001D29AA`, `0x001D29BF` |
| ⁶ | `0x001CE8BD` |
| ⁷ | `0x006089F2`, `0x006089FF` |

</details>

### The shadow matrices

`+0x190` to `+0x38F` is an array of eight 64-byte matrices and `+0x390` to `+0x434` the shadow
scalars beside them. `0x001F0AD0` is called once per frame by the render pass list `0x00187950`
inside its `"update shadowmap"` scope, from one of two sites¹ that pass
the camera block at `+0x690` or `+0x358` of the `0x00189120` object, chosen by that object's byte
`+0xDC5` (the sub-camera-for-shadow switch, cleared after use at `0x00187D69`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00187D56`, `0x00187D64` |

</details>

It copies the matrices out of the shadow object at `[0x01F82EA8]`: entry n of the block from
`object + 0x1C0 + n × 0xD8`, after `0x001EF6D0` has retargeted each of the object's eight slot
cameras (`+0x148 + n × 0xD8`, vtable at `+0`, matrix at `+0x78`). `0x001EF6D0` also writes the
last slot's far plane to `+0x460`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F045C` |

</details>

`0x001EF6D0(object, _, camera block)` ignores its second argument. It copies the camera block's three rows at `+8`,
`+0x18` and `+0x28` into the object: the fourth floats to `+0x98`, `+0x9C` and `+0xA0` with `+0xA4` = 0, and the first
three of each row to `+0xA8`, `+0xB8` and `+0xC8` with `+0xB4` = `+0xC4` = 0 and `+0xD4` = 1.0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EF724`-`0x001EF81D` |

</details>

The light matrix is kept at object `+0xABC`. When the three floats `+0xDC`, `+0xE0` and `+0xE4` are all equal to 0.0
it is the identity¹. Otherwise it is the inverse² of what `0x001EB4B0` builds from
the vector at `+0xDC`, a zero vector and (0, -1, 0), with the three floats at `+0xAEC` zeroed afterwards³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EF8AB`-`0x001EF979` |
| ² | `0x00185AF0` |
| ³ | `0x001EF985`-`0x001EFA5E` |

</details>

The range is the camera block's `+0xC4` less its `+0xC0`, held at 1000.0 or below¹. For slot n
below the count `+0x13C` the slice starts at 0.0 while `+0x8B0` is non-zero. While it is 0 the start is the larger of
`+0x804 + 4n` and, for n above 0, range × `+0x86C + 4n`². The slice ends at the larger of
`+0x808 + 4n` and range × `+0x870 + 4n`³. The near plane `+0xC0` is added to both.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EFA94`-`0x001EFAB0` |
| ² | `0x001EFB03`-`0x001EFB3C` |
| ³ | `0x001EFB47`-`0x001EFB6C` |

</details>

The angle given to `0x001EF560` is 45.0¹. The camera block's `+0xD0` replaces it while byte `+0xAFC` is 0,
and once when byte `+0xAFD` is set, which clears that byte². With `k` the float `0x3D567750`
(0.0524), the call gets `0x00861F4A(angle / k) * k`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00902EF0` |
| ² | `0x001EFB71`-`0x001EFB9E` |
| ³ | `0x001EFBA6`-`0x001EFBCF` |

</details>

Per slot it stores the slice end in object `+0x850 + 4n`¹ and the slot camera's far less near in
`+0x860 + 4n`², which `0x001F0AD0` copies to the block's `+0x390 + 4n` and `+0x3A0 + 4n`. It stores the
camera's near `+0xC0`, far `+0xC4`, height `+0xD0` and width over height `+0xC8`, calling the camera's vtable slot
`+8` after the near, after the far and once after both the height and the ratio³, and runs
`0x0018A120(object + 0x150 + n × 0xD8)`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F04D5` |
| ² | `0x001F0456` |
| ³ | `0x001F0467`-`0x001F04A2` |
| ⁴ | `0x001F04A5`-`0x001F04B9` |

</details>

The shadow map height `+0x848` gives the texel size¹. While byte `+0x8A8` is set the slot's
bounds become `0x008098C0(bound / texel) * texel`². The depth bounds are picked by `+0x8B4`, with
separate arms for 2 and for 0 or 3³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EFED1`, `0x001EFF52` |
| ² | `0x001F00E1`-`0x001F0244` |
| ³ | `0x001F0249`-`0x001F02A2` |

</details>

For a slot camera `0x001EF6D0` takes the eight corners of its view volume from `0x001EF560(out, fov, aspect, near,
far)`: four at the depth `-2 x near x far / (near + far)` and four at `-far`, each with y = ±depth / tan(pi/2 -
fov/2), x = ±y x aspect and w = 1. `0x001F0A00`, from `0x00169580`, `0x001EF280` and `0x006ACEE0`, builds an
orthographic matrix with `0x001F05B0(out, left, right, bottom, top, near, far)`: scales `2 / (right - left)`,
`2 / (top - bottom)` and `1 / (near - far)`, offsets `-(left + right) / (right - left)`, `-(top + bottom) /
(top - bottom)` and `near / (near - far)`.

The element constructor of the eight slot cameras, `0x001EF280`, runs `0x00184E60` on the camera's `+8`, stores the vtable
`0x00902ED8` and 1.0 in `+0xC8` and `+0xD0`, and runs `0x001F0A00`¹. The construct slot
`0x006ACEE0(_, camera)` does the same for a non-null camera and returns 1. `0x001F1600(v)` builds the shadow object the
way `0x001F0850` does when `0x01F82EA8` is null² before it stores its four floats in the block's
`+0x3C0` to `+0x3CC`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EF28D`-`0x001EF2B3` |
| ² | `0x001F1604`-`0x001F1650` |
| ³ | `0x001F1657`-`0x001F1680` |

</details>

At start-up the application set-up `0x00186CD0` gives the shadow object¹ its map size through
`0x001F0570`: the Shadows setting's pair (`0x001DE5A0` on `[0x01F82D20]`) as its high half at `+0x844` and its low
half at `+0x848`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F0850` |

</details>

`0x001F0850` returns `[0x01F82EA8]` when it is non-null. Otherwise it asks `0x00210EC0` for `0xB08` bytes, runs the
constructor only on a non-null block and stores the result, null included, in `0x01F82EA8`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F0869`-`0x001F0886` |

</details>

The constructor `0x001EF2D0` stores¹: the enable byte `+0` = 1; the two map pointers `+8` and
`+0x10` = 0, the qwords `+0x18` and `+0x30` = `0xFF` and `+0x20`, `+0x28`, `+0x38` and `+0x40` = 0; the byte `+0xD8` =
0; `+0x138` = 4 and the slot count `+0x13C` = 3; `+0x140` = 0.6 and `+0x144` = 0.7; `+0xEC` to `+0xF4` = 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EF2DC`-`0x001EF489` |

</details>

It also stores `+0x808`, `+0x80C`, `+0x810` = 5.0, 10.0, 30.0; `+0x828` = 20.0, `+0x82C` = 0, `+0x830` = 5.0 and
`+0x834` = 0; the byte `+0x838` = 0 and `+0x83C` to `+0x843` = 0; the map size `+0x844` = `+0x848` = `0x400` and the
request `+0xB00` = `+0xB04` = `0x400` with byte `+0xAFE` = 0.

It builds the eight slot cameras at `+0x148`, `0xD8` bytes apart, with the array helper `0x00808FE4`, the element
constructor `0x001EF280` and the destructor `0x001EF4A0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EF344` |

</details>

It also stores `+0x868` = 0 and `+0x86C` = 1.0; the partitions `+0x870`, `+0x874`, `+0x878` = 0.008, 0.016, 0.035;
`+0x890` = 7 and `+0x894` = 3; `+0x898` = 0.0002¹; `+0x8A0` = 1 and `+0x8A4` = 0.1; byte `+0x8A8` = 1;
`+0x8AC` = 0, `+0x8B0` = 1, `+0x8B4` = 3 and `+0x8B8` = 0; `+0x118` to `+0x12F` = 0 and `+0x130` = `+0x134` = 6.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x3951B717` |

</details>

The shadow scalars are written in the same function. `+0x390` to `+0x3AF` is a copy of object
`+0x850` to `+0x86F`; the fields in the table below are derived, with h = the map size at object `+0x848`.
`0x001F0AD0` does not store `+0x3BC`, `+0x3C0` to `+0x3CC` (written by `0x001F1600`), `+0x3DC`, `+0x3E0` (written
by `0x001FB310`), `+0x42C` (the area loader) or `+0x42D`:

| block | value |
|---|---|
| `+0x3B0` to `+0x3B8` | object `+0xFC` to `+0x104` |
| `+0x3D0` to `+0x3D8` | object `+0xEC` to `+0xF4` (`ShadowValue`) |
| `+0x3E4` | the slot count `+0x13C` |
| `+0x3E8`, `+0x3FC` | 1/h |
| `+0x3EC` | (h - 1)/h |
| `+0x3F0`, `+0x414` | object `+0x8A4`, `+0x8A0` |
| `+0x3F4` | object `+0x898` (`ShadowBias`) |
| `+0x3F8` | 1/3 |
| `+0x400` | 1/(3h) |
| `+0x404`, `+0x408` | object `+0x830`, `+0x82C` |
| `+0x40C` | object `+0x138` |
| `+0x410` | object `+0x8B8` != 0 |
| `+0x418` | object `+0x118` |
| `+0x41C`, `+0x420` | -n/2 and n/2 + 1 for n = the PCF size `+0x890` capped at 7 |
| `+0x424`, `+0x428` | the same of `+0x894` |
| `+0x430`, `+0x434` | object `+0x140`, `+0x144` |

`0x001F0AD0(object, pass object +8, camera block)`¹ also services the map resize request at
object `+0xAFE`. When either map exists it first calls slot `+0x10` of the second argument's vtable and `0x00610330` on
it², then passes object `+8` and `+0x10` to `0x001EEE80` with three times the requested `+0xB00`
and with `+0xB04`³. With or without a map it copies the requested size `+0xB00`, `+0xB04` to
`+0x844`, `+0x848` and clears `+0xAFE`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00187D0A`-`0x00187D64` |
| ² | `0x001F0B07`-`0x001F0B13` |
| ³ | `0x001F0B18`-`0x001F0B45` |
| ⁴ | `0x001F0B4A`-`0x001F0B62` |

</details>

While the enable byte `+0` is set, a null map at `+8` or `+0x10` is created by
`0x001EE040(3 × +0x844, +0x848, 0x02CF7480 or 0x02CF79C0, 0, 0, 0)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F0B6E`-`0x001F0BD5` |

</details>

After the scalars it stores in `+0x28` the first qword of the map `+0x10`, or 0 when that map's byte `+8` is non-zero,
when the map is set, and zeroes `+0x20` and the dword `+0x1C` in either case¹. For a set map
`+8` the same value goes to `+0x40`, with `+0x38` and the dword `+0x34` zeroed². `+0x48` takes
`+0x11C`, or 1 while the enable byte is 0³. It ends in `0x001F06D0` when the
enable byte `+0` is set. No developer-menu arm touches this range.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F1437`-`0x001F1459` |
| ² | `0x001F145C`-`0x001F1476` |
| ³ | `0x001F1549`-`0x001F1556` |

</details>

### From the block to the shaders

`0x006084B0` builds a `0x598`-byte snapshot for the frame: the block's `+0x000` to `+0x18F` sixteen
bytes at a time into snapshot `+0x110`, `+0x190` to `+0x44F` in one `0x005DEC50` copy into snapshot
`+0x2A0`, and `+0x450` to `+0x470` field by field.

`0x006084B0(snapshot, a, b, c)` fills the snapshot's first `0x110` bytes from its other arguments. `+0x00` to `+0x3F` is
a's `+0x30` to `+0x6F`¹, whose two depth terms `+0x28` and `+0x38` `0x00678B50` then rewrites
from a's near `+0xB8` and far `+0xBC`². `+0x80` to `+0xAF` is a's `+0x00` to `+0x2F`³; `+0x40` to `+0x7F` is the `0x001854C0` product of the snapshot's first matrix and the 4 × 4
built from `+0x80`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006084D5`-`0x00608549` |
| ² | `0x0060855C` |
| ³ | `0x00608561`-`0x006085D2` |
| ⁴ | `0x0060869B`-`0x00608703` |

</details>

`+0xB0` to `+0xDF` is the `0x30` bytes at `[a + 0xB0]`, or a fixed default when that pointer is null¹. `+0xE0` and `+0xE4` are a's `+0xB8` and `+0xBC`; `+0xE8` and `+0xEC` are c's dwords `+0x14`
and `+0x18` as floats². `+0xF0` to `+0xF8` are b's first three floats with `+0xFC` = 0,
`+0x100` is b's qword `+0x48` and `+0x108` b's dword `+0x50`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00608706`-`0x006087C5` |
| ² | `0x006087CB`-`0x006087FA` |
| ³ | `0x00608802`-`0x0060883F` |

</details>

It then calls every pointer of the block's callback vector, from `[0x02CB8FE0]` up to `[0x02CB8FE8]`, and calls nothing
when the begin is above the end¹. The block copy takes `+0x000` to `+0x0CF` in 13 moves and
`+0x0D0` to `+0x18F` in 12². The field-by-field tail takes `+0x450`, `+0x454`, `+0x458`,
`+0x460`, the byte `+0x464`, `+0x468`, `+0x46C` and `+0x470`, not `+0x45C`, and stores 0 in the snapshot's `+0x590`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00608846`-`0x0060887C` |
| ² | `0x00608885`-`0x0060898B` |
| ³ | `0x0060899E`-`0x00608A27` |

</details>

`0x00604750` builds that snapshot on its stack (the defaults of `0x005DC580` and `0x005DC430` first,
then `0x006084B0` over them), takes the lock at `+0x4B0` (`0x005CD4F0` / `0x005CD820`), and compares
the `0x598` bytes against the slot `idx & 1` at `+0x4E0` with `idx` = `+0x4D8`. When they are
equal it returns the previous ring entry and writes nothing. When they differ it sets
`idx = (idx + 1 == [+0x498]) ? 0 : idx + 1`¹, copies the snapshot into that slot², waits on the ring entry's busy
word (a `Sleep(1)` loop) and rewrites the constant buffer.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006048E1`-`0x006048EE` |
| ² | `0x005DF3E0` |

</details>

`0x00604750(object, a, b, c)` hands its last three arguments to `0x006084B0`¹. Its own stores into
the stack snapshot, at the block's word `+0x42C` 0, `+0x438` to `+0x447` 0, `+0x448` 1.0, `+0x450` 0, `+0x454` -0.5,
`+0x458` and `+0x460` 0.5, the byte `+0x464` 1 and `+0x468` 7.0², all lie in what `0x006084B0`
writes next, as do the two constructors' values. None of them reaches the comparison.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00604869`-`0x00604879` |
| ² | `0x006047F2`-`0x00604861` |

</details>

`0x005DEC50` copies the block's `+0x190` to `+0x44F` field by field, leaving out the dword `+0x3DC` and the bytes
`+0x42E` and `+0x42F`¹. No call writes the snapshot's `+0x10C` to
`+0x10F`, `+0x4EC` to `+0x4EF`, `+0x53E` and `+0x53F`, `+0x56C` to `+0x56F`, `+0x575` to `+0x577`, `+0x584` to
`+0x58F` or `+0x594` to `+0x597`, so the `0x598`-byte comparison takes those bytes as the stack holds them.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005DF266`-`0x005DF278`, `0x005DF356`-`0x005DF376` |

</details>

The ring entries are `[+0x490]` + index × the word `+0x488`. When the snapshot equals the slot the answer is the
entry of the unchanged index¹. When it differs, the wait calls `0x005CCB80(1)` while the entry's
dword `+4` is non-zero and then stores the word `+0x488` in the entry's dword `+0`². The lock
is released on both paths³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006048CB`-`0x006048DC` |
| ² | `0x00604938`-`0x00604966` |
| ³ | `0x00606503`-`0x00606506` |

</details>

After the buffer it walks the parameter array: the count is `+0x478` without bit `0x80000000`, and the `0x18`-byte
entries start at `[+0x480]`¹. The entry's byte `+2` is the kind. A kind above `0x16` is
skipped, and the 23 others each pick a value and pass it to `0x0060E7A0` with the ring entry (`0x0060614C`-`0x00606164`,
`0x00606466`-`0x00606469`, table `0x00606574`). The arm that passes b itself skips `0x0060E7A0` when b is null².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006060D0`-`0x0060611B` |
| ² | `0x006063CE`-`0x006063DA` |

</details>

The write fills the shipped shaders' `SceneWideParameterConstantBuffer` from the snapshot, field
by field and reordered in places, so every block field below `+0x190`
is one HLSL variable: `mapFresnelRefEnabled` at `+0x000`, `vMapAmbientColor` at `+0x0A0`,
`chrDiffuseIntensity` at `+0x160`, `chrCubemapIntensity` at `+0x168` and so on. The table gives
the constant-buffer offset and variable for all 276 fields the map reaches.

[The render settings inputs](graphics-settings-inputs.tsv) table gives each of the 276 fields as a setting: its
values and who writes them, which write lands last, when it takes effect, the shipped programs that read it, what
the player sees where this page states it, and when it changes nothing.

- 162 fields are rewritten every frame from the shadow object¹, 30 by the scene-config loaders on each
  area or cutscene load, and 15 by other code; the other 69 keep the value the constructors or the zero-filled block
  give them; no instruction outside the developer menu names one of them in a store, and that menu, which the shipped game
  never opens, steps 65 of them.
- The reflection data of the shipped programs marks 272 of the fields as read. `m_iChrPCFBlurForLoopStart`,
  `m_iMapPCFBlurForLoopStart`, `mChrEnableHeightFade` and `sssFarPlane` are declared by all 228 program codes that
  carry `SceneWideParameterConstantBuffer`, and every one of them marks the four as unread.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F0AD0` |

</details>

The two use generic matrix helpers: `0x001854C0` (the product of two affine 4 × 4 matrices, used by
`0x006084B0`), `0x00185AF0` (the inverse of an affine matrix through `0x001871B0`, with `+0x0C`, `+0x1C`
and `+0x2C` set to 0 and `+0x3C` to 1, used by `0x00604750`) and `0x00187460` (the same inverse, copied
out).

### Columns of graphics-settings.tsv

One row per field of the render settings block that feeds a shader constant, 276 rows; a field is 4 bytes,
except the seven byte fields `+0x000`, `+0x014`, `+0x094`, `+0x178`, `+0x42C`, `+0x42D` and `+0x464`.

| Column | Holds |
|---|---|
| `block_off` | the field's offset in the render settings block, `+0x000` to `+0x468`; `address` is `0x02CB7FD0` plus this offset on all 276 rows |
| `cbuffer_off` | the byte offset, `0x184` to `0x5E0`, of the variable in `SceneWideParameterConstantBuffer` that `0x00604750` writes from this field (`shader_constant` names it) |
| `config_key` | the scene-config key that `0x001C7940` stores into the field (30 rows; `0x001C3D50` stores 19 of them too); `-` on the 246 others |
| `default` | the value a constructor stores, as a decimal: `0x005DC580` for `+0x000` to `+0x0C4`, `0x005DC430` for `+0x0D0` to `+0x184`, `0x005DC720` for `+0x42C` to `+0x468`; `+0x17C`, `+0x184` and `+0x42D` hold 0 from `0x005DC43E`, from the high half of the 8-byte store at `0x005DC569` and from the high byte of the word store at `0x005DC756`; 108 rows have one, and `-` marks the 168 fields no constructor stores |
| `menu_ids` | the developer-console command ids whose arm writes the field, separated by commas (91 ids on 86 rows, ids 28 to 168; see [debug menu commands](debug-menu-commands.md)); `-` on the 190 fields no console row reaches |
| `menu_labels` | the console labels of those ids, separated by semicolons; id 28, `Use PS2 lighting`, writes several fields, and on some of its rows its label is not the first |

### Columns of graphics-settings-inputs.tsv

One row per field of graphics-settings.tsv, 276 rows.

| Column | Holds |
|---|---|
| `input` | the field's offset in the render settings block, as `block_off` in graphics-settings.tsv |
| `label` | the field's offset and address in the render settings block and the shader variable it feeds, then its scene-config key and the labels of the developer-menu rows that step it where it has them |
| `domain` | the field's type (`f32` on 256 rows, `i32` on 13, `u8` on 7) and its values: the constructor default with the constructor's address, and, for a field the scene-config loaders set, the values in init.json and the area files |
| `precedence` | which store lands last: on 162 fields `0x001F0AD0` rewrites it every frame from the shadow object `[0x01F82EA8]`; on the others the scene-config loaders, another named writer, or the constructors with the developer menu as the only other store |
| `takes_effect` | when a change reaches the constant buffer, the same on all 276 rows: from the next frame, as `0x006084B0` copies the block into the frame's snapshot after running the block's callbacks (`0x00608870`), and `0x00604750` rewrites the constant buffer only when the snapshot differs from the last one in some byte |
| `consumers` | the `SceneWideParameterConstantBuffer` variable the field feeds, with its offset and size, and how many of the shipped program codes that declare the variable mark it as used |
| `visible_effect` | the shader files whose programs read the variable and how many programs and variant files that is (271 rows); `switches subsurface scattering` for `+0x464`; `-` on the four fields no program reads |
| `inert_when` | when a change has no effect: `-` on 271 fields; `always: no shipped program reads the variable` on `+0x41C`, `+0x424`, `+0x42D` and `+0x460`; on `+0x094`, that every store after the constructor's 1 (`0x005DC67A`) writes 0 (`0x001A2130`, `0x001A5B00`) |

`0x001A5B00(object, v)` stores v in the object's dword `+0x2F8`. For v = 0 it clears the object's byte `+0x2E5` and the
block's byte `+0x094`¹; for any other v it sets `+0x2E5` to 1 and still writes 0 to `+0x094`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001A5B0A`, `0x001A5B10` |
| ² | `0x001A5B17`, `0x001A5B1E` |

</details>

### The tonemap byte

`0x001C7940` reads `mUseLinearTonemap` as an integer and stores `value == 1` at `+0x4A2` of the
post-process parameter object¹. The post-process frame build `0x0018EEE0` copies that
byte to `+0x9A` of the frame parameters it hands to `0x005FEA50`, along with the DOF values from
`+0x110`, the byte `+0xEE` as a float at `+0x94` (the loader's `mGammaValue` at `+0xF0` is not
forwarded) and the light-shaft values at `+0xC4` to `+0xE8`, which `0x001C7940` reads from the
`lightShaft*` keys and sets with `0x00194400` (`0x001C8AF5`; the alpha is not stored, `+0xD0` is set to 0).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F7F5F0` |

</details>

### Scripted depth of field

Event scripts set depth of field through two request slots (0 and 1) that `0x00214C30` applies:

| Call | Handler | Request |
|---|---|---|
| `0x5C1` | `0x003513F0` → `0x00214B90(kind, focus, aperture, slot)` (a tail jump at `0x0035144E`; the slot is the fourth value it pops, `0x0035142A`) | a full request; kind 0 replaces focus and aperture with `mDofFocusDistance` and `mDofApertureFnumber` from the map's file `0x01F81328` (`0x001C5530`, falling back to `0x01F813C8`); the enable word becomes 1. Kind 0 reads both keys with `0x00200B50` (`0x00214BC4`, `0x00214BE2`), so a key absent from both files gives 0.0; any other kind keeps the focus and aperture it is given. `0x00214B90` stores the enable word `0x01FD3AE8` + slot × 4 = 1, the kind, focus and aperture at `0x01FD3AC8`, `0x01FD3ACC` and `0x01FD3AD0` plus slot × `0xC`, and the full-request byte `0x01FD3AE0` + slot = 1 (`0x00214BF2`-`0x00214C20`) |
| `0x5BA` | `0x0034D870` → `0x00214B40(enable)` | an enable-only request for slot 0 |
| `0x5C0` | `0x0034DAF0` → `0x00214B50(enable, slot)` | an enable-only request for the given slot |

Three more calls read the cutscene's presets. Each first marks the event slot of the calling
script's record (`+0x28` of `0x002640C0()`) in `0x01DFE40C`, or -1 for a slot above 4:

| Call | Handler | What it does |
|---|---|---|
| `0x5AE` | `0x003526F0` → `0x001EC520(slot, n)` | pushes `mDofFocusDistance` of section `PresetDof n` |
| `0x5AF` | `0x00352B30` → `0x001EC540(slot, n)` | pushes `mDofApertureFnumber` of section `PresetDof n` |
| `0x59F` | `0x0034C7E0` → `0x001EC620(slot, n, 0x00358320())` | posts a `ReadPresetDofForCutSceneObj` (`0x0018C200`, `0x001F1CB0`) whose execute `0x001F3500` runs `0x001C6E20(n, value)` |

`0x001C5570(n, key)` reads the preset: it builds `"PresetDof "` plus n and looks the key up in that
section of `Common` in scene map 0¹ for n = 0, else scene map 1², at index
`0x01F813F8`, or at `0x01DF6E4C` while `0x01F81415` is set. `0x001C5530(map, key)`, used by `0x5C1` with kind
0, looks a key up in the map unless its type is 6 (absent), in which case it looks in `0x01F813C8`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F813A8` |
| ² | `0x01F813D8` |

</details>

Neither `0x00214B50` nor `0x00214B90` bounds the slot. `0x00214B70`, called at the end of `0x00378BC0`, raises the map-reload
byte, and `0x00214B30` (from `0x001EC4B0`) the scene-reset byte.

`0x00214C30(i)` runs with i = 0 from the main state machine¹ and with i = 1 from the
frame draw `0x0022B0B0`². It refuses an i above 1 (`__report_rangecheckfailure`).
For a pending request of slot i it posts a command on the ordered command list `[0x01F7F5E8]`
([render command list](../Graphics/render-command-list.md)):

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022A5C8` |
| ² | `0x0022B127` |

</details>

- an enable-only request: `0x001CC920(enable, i)`, then `0x0018BC90`, which posts an `EnableDofObj`
 ¹ whose execute `0x001F2F50` calls `0x00194240(post-process object, enable)`;
- a full request: `0x001CC800(enable, focus, aperture, i)`, then `0x0018CA50`, which posts a `SetDofObj`
 ² whose execute `0x001F38B0` calls `0x00194250` with the enable, focus and aperture, the
  object's current `+0x11C` and 35.0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F1940` |
| ² | `0x001F1DF0` |

</details>

The object `0x001F38B0` passes is the post-process parameter object `0x00193D50()`, fetched once for `+0x11C` and
once as the target¹. The enable is the command's byte `+0x18`, the focus its `+0x1C` and
the aperture its `+0x20`, the three that `0x001F1DF0` stores².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F38BE`, `0x001F38CB` |
| ² | `0x001F38DB`-`0x001F38F5` |

</details>

`0x001CC920` and `0x001CC800` also write the values into the running cutscene's data, but only for slot 0 and only while
an event slot is marked with queued events (`0x01DFE40C` below 5, its count at `0x01F832B0` non-zero). They look up the
section named by the cut name `0x01F81358` ("Cut N") in the current scene map `0x01F813A8 + [0x01F813F8] × 0x10`¹ and set `EnableDof`², `mDofFocusDistance` and `mDofApertureFnumber`³. Any i other
than 0 returns at once⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001FF6B0` |
| ² | `0x00202820` |
| ³ | `0x002027B0` |
| ⁴ | `0x001CC800`, `0x001CC924` |

</details>

`0x01DFE40C` is compared with 4 as an unsigned number, so the unmarked -1 also returns¹, and the
count must be above 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001CC824`, `0x001CC92F` |
| ² | `0x001CC834`-`0x001CC838`, `0x001CC93B`-`0x001CC93F` |

</details>

`0x001CC920` writes only `EnableDof`, tail-jumping to `0x00202820`¹; `0x001CC800` looks the section up once
per key and also writes the two floats². `EnableDof` becomes the integer 1 or 0 (`setne` at
`0x001CC861` and `0x001CC95F`; `0x00202820` gives the value tag 1), and the focus and aperture are widened
to doubles, `cvtss2sd xmm6, xmm6` at `0x001CC89E` and `cvtss2sd xmm6, xmm7` at `0x001CC8D9` (`0x002027B0` gives the
value tag 2).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001CC98B` |
| ² | `0x001CC889`-`0x001CC8F7` |

</details>

### The crossfade hold

The crossfade that script call `crossfade` (`0x016F`, `0x00353260`) opens through `0x002F1A90` lives at
`0x022BE7C8` until `0x002F1950` clears it. `0x001CC600` keeps `0x01F81280` = that task exists and
`0x0022A550()` holds, with the previous value in `0x01F81281`. `0x00214C30(0)` treats its edges:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | on the rising edge it saves the live depth of field (`0x0018D5F0`: the post-process object's `+0x110` to `+0x120`) into both saved copies and sets the hold byte `0x01FD3AE6`; | `0x001C53B0` |
| 2 | on the falling edge it clears the hold byte; | `0x001C53D0` |
| 3 | while the hold byte is set and `0x001EC560()` is 0 (no marked event slot with queued events, or `0x00265680()` non-zero), pending requests of both slots go into the saved copies (and, for slot 0, the cut data) instead of the live state, and every call re-posts a `SetDofObj` from saved copy i. |   |

`0x00214C30` then serves the two bytes: the map-reload byte runs the map document reader `0x001C61F0`,
and the scene-reset byte runs `0x001C7290` (when `0x01F81288` differs from `0x01F81290`) and `0x001C5040`.

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x01FD3AC8` | `i32` | kind | request kind of slot 0; slot 1 at `0x01FD3AD4` |
| `0x01FD3ACC` | `f32` | focus | requested focus distance of slot 0; slot 1 at `0x01FD3AD8` |
| `0x01FD3AD0` | `f32` | aperture | requested aperture of slot 0; slot 1 at `0x01FD3ADC` |
| `0x01FD3AE0` | `u8[2]` | fullPending | a full request waits, per slot |
| `0x01FD3AE2` | `u8` | mapReload | run `0x001C61F0` on the next call |
| `0x01FD3AE3` | `u8` | sceneReset | run `0x001C5040` on the next call |
| `0x01FD3AE4` | `u8[2]` | enablePending | an enable-only request waits, per slot |
| `0x01FD3AE6` | `u8` | hold | a crossfade holds the depth of field |
| `0x01FD3AE8` | `i32[2]` | enable | requested enable, per slot |
| `0x01FD3AF0` | `DofCopy[2]` | saved | the held values, stride `0x14` |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8` | enable | from post-process `+0x110` |
| `+0x04` | `f32` | focus | from `+0x114` |
| `+0x08` | `f32` | aperture | from `+0x118` |
| `+0x0C` | `f32` | value3 | from `+0x11C` |
| `+0x10` | `f32` | value4 | from `+0x120` |

Slot 0's saved copy is `0x01FD3AF0` (enable), `0x01FD3AF4` (focus), `0x01FD3AF8` (aperture), `0x01FD3AFC` and `0x01FD3B00`;
slot 1's is `0x01FD3B04`, `0x01FD3B08`, `0x01FD3B0C`, `0x01FD3B10` and `0x01FD3B14`. The crossfade's rising edge copies
`+0x110` to `+0x120` into both: `0x00214C75` and `0x00214C7F` for slot 0, `0x00214C88` and `0x00214C92` for slot 1.

A held request stores its enable with `setne` and its focus and aperture with `movss` into slot 1's copy¹, whichever slot it came from; slot 0's copy is written² only when a slot-0 request meets a pending slot-1 request of the same kind,
which then fills slot 1's copy. Slot 1's pending bytes are `0x01FD3AE1` (full request) and `0x01FD3AE5`
(enable-only request).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00214D3E`; `0x00214E01`, `0x00214DF9`, `0x00214E08` |
| ² | `0x00214CFB`; `0x00214D96`-`0x00214DA5` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x02CB7FD0` | `...` |  | the render settings object, `0x1028` bytes (constructor `0x005DC720`) |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000-0x18F` | `...` |  | console-tunable floats, one shader constant each (graphics-settings.tsv) |
| `+0x190-0x38F` | `...` |  | 8 x 64-byte shadow-map matrices (`0x001F0AD0`, per frame) |
| `+0x390-0x434` | `...` |  | shadow scalars (`0x001F0AD0`, per frame); `+0x3E4` the live slot count |
| `+0x42C` | `u8` | mMapEnableShadowFade |  |
| `+0x438-0x444` | `...` |  | mMapShadowFadeSpeed, FadeRange, FlyingFadeSpeed, FlyingFadeRange |
| `+0x450-0x470` | `...` |  | copied field by field into the snapshot; `+0x460` the last slot's far plane (`0x001EF6D0`, per frame) |
| `+0x478` | `...` |  | constant-buffer binding list (`0x18`-byte entries, kind byte at +2, 23 kinds); with `+0x480` |
| `+0x480` | `...` |  | constant-buffer binding list (`0x18`-byte entries, kind byte at +2, 23 kinds); with `+0x478` |
| `+0x488` | `...` | stride |  |
| `+0x498` | `...` |  | ring length |
| `+0x4B0` | `...` | lock |  |
| `+0x4D8` | `...` |  | slot index |
| `+0x4E0` | `...` |  | two `0x598`-byte snapshot slots; block image at slot `+0x110` (= `+0x5F0`, `+0xB88`); with `+0xA78` |
| `+0xA78` | `...` |  | two `0x598`-byte snapshot slots; block image at slot `+0x110` (= `+0x5F0`, `+0xB88`); with `+0x4E0` |

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x01F7F5F0` | `void*` |  | post-process parameter object = `0x01F81300` (`0x4A8` bytes) |
| `0x01F82EA8` | `void*` |  | shadow object = `0x01F812C8` (`0xB08` bytes, ctor `0x001EF2D0`) |

Post-process parameter object¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F81300` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0A0` | `...` | EnableYebis | with `+0xA1` and `+0x1F0` |
| `+0x0A1` | `...` | EnableYebis | with `+0xA0` and `+0x1F0` |
| `+0x1F0` | `...` | EnableYebis | with `+0xA0` and `+0xA1` |
| `+0x0F0` | `...` | mGammaValue |  |
| `+0x110-0x120` | `...` | DOF |  |
| `+0x17C` | `...` | contrast |  |
| `+0x198` | `...` | EnableAO |  |
| `+0x1C0` | `...` |  | SAO fade |
| `+0x1DC` | `...` |  | HBAO fade |
| `+0x1E9` | `...` | AODepthFullRes |  |
| `+0x334-0x33C` | `...` |  | motion blur |
| `+0x4A2` | `u8` |  | linear tonemap |

Shadow object¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F812C8` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `...` | EnableShadow |  |
| `+0x0EC-0x0F4` | `...` | ShadowValue | R/G/B |
| `+0x13C` | `...` |  | slot count |
| `+0x148` | `...` |  | slot cameras, + n*`0xD8` |
| `+0x1C0` | `...` |  | matrices, + n*`0xD8` |
| `+0x82C` | `...` | decay | with `+0x830` |
| `+0x830` | `...` | decay | with `+0x82C` |
| `+0x848` | `...` |  | map size |
| `+0x870` | `...` |  | cascade partitions, from here |
| `+0x890` | `...` |  | PCF sizes; with `+0x894` |
| `+0x894` | `...` |  | PCF sizes; with `+0x890` |
| `+0x898` | `...` | ShadowBias |  |
| `+0xAFE` | `...` |  | resize request; with `+0xB00` and `+0xB04` |
| `+0xB00` | `...` |  | resize request; with `+0xAFE` and `+0xB04` |
| `+0xB04` | `...` |  | resize request; with `+0xAFE` and `+0xB00` |

```
0x01F82ED8..0x01F82F08  the second settings run (character light); 0x01DFE190 EnableIBL byte
snapshot (0x006084B0): +0x110 <- block +0x000; +0x2A0 <- block +0x190 (704 bytes); then +0x450..+0x470
```

The map-art context at `[0x01F81168]`, the fields its setters write:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x338` | `f32[3]` | lerpMinMap | `mShadowValueLerpMinForMap`, `…2`, `…3` |
| `+0x344` | `f32[3]` | lerpMinChr | `mShadowValueLerpMinForChr`, `…2`, `…3` |
| `+0x350` | `f32[9]` | cascadeRows | three rows of `mCascadePartition%d_%d` |
| `+0x374` | `f32[9]` | lightDirs | three light directions |
| `+0x398` | `u8` | lightDirSet | the directions apply |
| `+0x480` | `f32` | swaySpeed | radians per second |
| `+0x484` | `f32` | swayLimit | radians |
| `+0x488` | `f32` | swayMargin | radians |
| `+0x498` | `SwayMap` | sway | one entry per model: speed `24`, limit `28`, angle `30` |

The block's `+0x1010` is the vector of callbacks `0x0060B720` appends to, `0x001A97F0` among them.

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| block fields with a shader constant | 276, in [graphics-settings.tsv](graphics-settings.tsv) |
| fields with a scene-config key | 30 in the block (25 below `+0x190`), 13 in the second run |
| constructor defaults | 108 fields in the table, and `+0x0B4` = 4 outside it; `mMapAmbientColor` 1, 1, 1; `chrFresnelSpecularIntensity` 3.9; `mCubemapIntensity` 0.6; `mDebugWaterSpecFactor` 3.59; `+0x0C0` / `+0x0C4` 1920 and 1080 |
| shadow matrices | 8 of 64 bytes, block stride 64, object stride `0xD8` |
| developer-menu arms on the block | 86 addresses, 84 below `+0x190` |

</details>

## Operations

At boot: the constructor's defaults. At every area or cutscene load: the loader's keyed stores.
Every frame: `0x001F0AD0`'s matrix copy, `0x006084B0`'s snapshot, `0x00604750`'s comparison with the
last slot and, only when a byte differs, its constant-buffer write; `0x0018EEE0`'s frame
parameters. On a developer-menu press: an `addss` or `subss` on one float, a `cmp` and `sete` flip of one flag,
a step of the int `+0x16C`, a 0 or 1 into `+0x17C` from the menu's own counter, or, for row 28, stores to six
fields (`+0x000`, `+0x014`, `+0x0B0`, `+0x160`, `+0x164`, `+0x168`).

## State

<details>
<summary>Show the state it keeps</summary>

The block with its two snapshot slots and ring index, the post-process parameter object
(`0x01F7F5F0`, also at `0x01F81300`), the shadow object (`0x01F82EA8`, also at `0x01F812C8`), the second
settings run and the frame's snapshot.

### The previous-cut name copy

`0x01F812E0` is a static EASTL string (`+0x00` begin, `+0x08` end, `+0x10` capacity end) that the initialiser
`0x0015C650` builds empty and the destructor `0x008A6A40` frees. `0x001C3C30` copies the previous cut name `0x01F81338` into
it through `0x001A5760`¹, and the cutscene scene-config reader `0x001C3D50` passes it, with the current cut
name `0x01F81358`, to the scene-map lookup `0x001FF6B0`², which compares names in `0x001FF4F0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C3C80` |
| ² | `0x001C3EA6` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F812E0` | `void*` | 0 (zero-filled tail of `.data`) | `+0x00` begin of the copy | `0x0015C650` (`0x0015C683`, `0x0015C6C2`, `0x0015C6F0`); `0x001A52A0` (`0x001A5386`) | `0x001A52A0` (`0x001A52BE`, `0x001A52C5`, `0x001A5312`, `0x001A5349`); `0x001A5760` (`0x001A577A`, `0x001A5782`, `0x001A579C`, `0x001A57D5`); `0x001FF4F0` (`0x001FF534`, `0x001FF5A2`, `0x001FF611`); `0x008A6A40` (`0x008A6A57`) |
| `0x01F812E8` | `void*` | 0 (zero-filled tail of `.data`) | `+0x08` end of the copy | `0x0015C650` (`0x0015C683`, `0x0015C6C9`, `0x0015C6F7`, `0x0015C714`); `0x001A52A0` (`0x001A538E`, `0x001A53D3`); `0x001A5760` (`0x001A57BC`) | `0x001A52A0` (`0x001A52C0`, `0x001A5318`, `0x001A53A0`, `0x001A53B7`, `0x001A53C5`, `0x001A53D3`); `0x001A5760` (`0x001A5774`, `0x001A5798`, `0x001A57BC`, `0x001A57C2`, `0x001A57CF`); `0x001FF4F0` (`0x001FF530`, `0x001FF59E`, `0x001FF60D`) |
| `0x01F812F0` | `void*` | 0 (zero-filled tail of `.data`) | `+0x10` capacity end of the copy | `0x0015C650` (`0x0015C66E`, `0x0015C6D9`, `0x0015C6FE`); `0x001A52A0` (`0x001A537F`) | `0x001A52A0` (`0x001A52BB`, `0x001A534C`, `0x001A535E`); `0x008A6A40` (`0x008A6A4D`) |

The previous cut name is the same kind of string: `0x01F81338` its begin, `0x01F81340` its end and `0x01F81348` its
capacity end. The initialiser `0x0015CB10` builds it, storing the end at `0x0015CB89` or, for an empty name, `0x0015CBB7`,
and again after the copy¹. `0x001C3C30` passes the end to the copy `0x001A5760`², and `0x001C7290`
empties the string: it loads the end³, moves the terminator to the begin and sets the end back to the
begin⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0015CBD4` |
| ² | `0x001C3C79` |
| ³ | `0x001C72B1` |
| ⁴ | `0x001C72DC` |

</details>

`0x001C7290` also zeroes `0x01F81284`, `0x01F81410` and the bytes `0x01F81414` and `0x01F81415`¹, sets
`0x01DF6E4C` to (`[0x01F813F8]` + 1) mod 2², runs `0x00202880` on the four values at `0x01F813A8`,
`0x01F813B8`, `0x01F813D8` and `0x01F813E8`, and ends with `0x001C7940(0x01F81328)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C72E5`-`0x001C72F7` |
| ² | `0x001C72FD`-`0x001C731A` |

</details>

`0x001C3C30(mode)` also keeps three words of its own, in the zero-filled tail of `.data`:

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F813FC` | `i32` | 0 | the mode of the last cutscene settings run that `0x001C3D50` reported done; a call with the same mode and no swap pending returns at once (`0x001C3CE8`-`0x001C3CF2`) | `0x001C3C30` (`0x001C3D3E`) | `0x001C3C30` (`0x001C3CE8`, `0x001C3D33`) |
| `0x01F81410` | `i32` | 0 | the scene-map swaps still to make: a mode-0 call with the swap byte set takes one and flips the scene-map index `0x01F813F8` between 0 and 1 (`0x001C3CFC`-`0x001C3D20`) | `0x001C5930` (`0x001C5EB1` 2; `0x001C5ECB` 1, or 2 while `0x01F81414` is set); `0x001C6E20` (`0x001C71D0` 2; `0x001C71EA` the same 1 or 2); `0x001C7290` (`0x001C72EB` 0); `0x001C3C30` (`0x001C3D20`) | `0x001C3C30` (`0x001C3CFC`) |
| `0x01F81414` | `u8` | 0 | the swap byte: set by a mode-0 call that finds the countdown `0x01F81284` at 1, as it steps it to 0 (`0x001C3CB4`-`0x001C3CD9`); cleared when the last pending swap is taken (`0x001C3D26`) | `0x001C3C30` (`0x001C3CD9`, `0x001C3D26`); `0x001C7290` (`0x001C72F1` 0) | `0x001C3C30` (`0x001C3CC8`, `0x001C3CE1`); `0x001C5930` (`0x001C5EBD`); `0x001C6E20` (`0x001C71DC`) |

Only a mode-0 call runs the opening steps. While byte `0x01F81280` is set and byte `0x01F81281` is clear it runs
`0x001FEC30(0x01F812D0, 0x01F813A8 + [0x01F813F8] * 0x10)`, which replaces the JSON value at `0x01F812D0` with a copy of that
slot's cutscene document, and copies the name with `0x001A5760(0x01F812E0, [0x01F81338], [0x01F81340])`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C3C46`-`0x001C3C8E` |

</details>

While byte `0x01F81415` is set it clears the byte and flips `0x01DF6E4C` between 0 and 1¹. The
countdown `0x01F81284` is stepped only while it is above 0. After those steps the call goes on to `0x001C3D50(mode)` when
`0x01F813FC` differs from the mode or the swap byte is set, and stores the mode in `0x01F813FC` only when `0x001C3D50`
answers non-zero².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C3C93`-`0x001C3CAE` |
| ² | `0x001C3D2C`-`0x001C3D3E` |

</details>

No other instruction reaches the string's words: no other RIP-relative, image-base-relative or disp32 reference names them,
and the string's address is taken only at `0x001C3C80` and `0x001C3EA6`.

</details>

## Modding notes

- The defaults are immediates in `0x005DC580`, `0x005DC430` and `0x005DC720`; patching them changes the
  value every area starts from, and a scene config with the key overrides it on load.
- A field below `+0x190` is live: the next frame's snapshot carries what is written there, and the constant
  buffer is rewritten because the snapshot changed; the block's callbacks, which `0x006084B0` runs before its copy
 ¹, can first rewrite `+0x0B8`, `+0x0C0` and `+0x0C4`² and `+0x184`³.
- A field in `+0x190` to `+0x434` is overwritten by `0x001F0AD0`, and `+0x460` by `0x001EF6D0`, before the frame
  uses it, except `+0x3BC`, `+0x3C0` to `+0x3CC` (written by `0x001F1600`), `+0x3DC`, `+0x3E0` (written by
  `0x001FB310`) and `+0x42D`, which `0x001F0AD0` does not store; `+0x42C` and `+0x438` to `+0x444` hold until the
  next area load.
- `EnableYebis` is the whole YEBIS pass, glare and depth of field together, and not the game's own ambient occlusion
  and anti-aliasing; `EnableAO`, `EnableDof`, `EnableShadow` and `EnableIBL` each switch one.
- Depth of field has three authors writing the same `+0x110` to `+0x120`: the area's config through the loaders, event
  scripts through the request slots (above), and `JsonData/CutScenes/<name>.json` through `0x001C5750`, whose one caller
  is the event-slot setter `0x0020AC30` (from the area load `0x0032FCA0`), and only when a slot gets a new event name that
  contains `sum_`, the summon scenes⁴.
- `0x001C5750(name)` builds the path as the 19 bytes `JsonData/CutScenes/`⁵ followed by the
  name it is given⁶; the caller has already appended `.json`⁷.
  It parses the file into a local document (`0x001FE8B0`; `0x00200BF0` at `0x001C5841`; freed by `0x001FEA00`).
- `0x001C5750` reads `mDofApertureFnumber` and `mDofFocusDistance` of the document's `Common` section with no
  absence test, so a missing key gives 0.0, and calls `0x00194250([0x01F81300], 1, focus, aperture, w, 35.0)`
 ⁸, w being `+0x11C` of `0x00193D50()`⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00608870` |
| ² | `0x001A97F0` |
| ³ | `0x001BD9D0` |
| ⁴ | `0x0020ACD2`, `0x0020AD37`-`0x0020AD6A` |
| ⁵ | `0x001C5802`-`0x001C581C` |
| ⁶ | `0x001A52A0`, `0x001C582A` |
| ⁷ | `0x001B31E0`, `0x0020AD61` |
| ⁸ | `0x001C58C7` |
| ⁹ | `0x001C584B` |

</details>

## Related

- [Debug menu](debug-menu.md): the rows that step the block.
- [Debug menu commands](debug-menu-commands.md): which row steps which field.
- [Game settings](../Saving-Loading-And-Settings/game-settings.md): the options that switch these effects and the quality presets.
- [`graphics-settings-02cb7fd0-accesses.tsv`](graphics-settings-02cb7fd0-accesses.tsv): every access to the
  render settings object `0x02CB7FD0`, one row per instruction (1,113 rows).
