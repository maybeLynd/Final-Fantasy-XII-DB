[Home](../../README.md) / [PhyreEngine](README.md) / Phyre math and camera

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Phyre math and camera: the matrix helpers, the renderer's camera matrices, node and bounds transforms, and the light and shadow terms | system | PhyreEngine | Drawing and shaders | The small vector and matrix helpers PhyreEngine's renderer is built from (point and vector transforms, transposes, the affine inverse), how a camera's world and view matrices are set on the renderer, how a node's world matrix and a mesh instance's world bounding box are computed, the look-at script method of PWorldMatrix, and the light attenuation, light and shadow compatibility and shadow-split values handed to shaders. | 0x005DFCD0, 0x005DFDE0, 0x005EB670, 0x006107F0, 0x00185AF0, 0x001871B0, 0x0060CE50, 0x006A0E10, 0x006045E0, 0x005FD810, 0x005DC040, 0x0060E410, 0x0067F280, 0x005FF5A0, 0x006C18D0, 0x00606BE0, 0x006073D0, 0x0018A4A0, 0x01F2ED48, 0x01F2EDA8 |

## What the player sees

The camera position and the culling boxes of models come from the helpers on this page. Two more work out the fall-off
of point and spot lights and the distances at which shadow cascades change, but no shipped shader asks for those
values. A spot light's edge softness is the gap between its inner and outer cone angles; a point light fades from full
strength at its inner range to nothing at its outer range.

## How it works

### Vector and matrix helpers

Matrices are 16 floats, row-major, with the translation in the last row.

| Function | What it does |
|---|---|
| `0x005DFCD0(m, out, p)` | transforms the point `p` (w = 1): `out = p.x·row0 + p.y·row1 + p.z·row2 + row3`, three floats (`0x005DFD69`, `0x005DFDB8`, `0x005DFDC7`); the w lane of each row takes no part and `out` +0x0C keeps its value; it returns `out` (`0x005DFCD7`) |
| `0x005DFDE0(m, out, v)` | transforms the 4-vector `v` through the first three columns and copies `v.w`: `out.x = v.x·row0.x + v.y·row1.x + v.z·row2.x + v.w·row3.x`, and likewise y and z (`0x005DFE85`, `0x005DFEEF`, `0x005DFF08`), and `out.w = v.w` (`0x005DFE53`); it returns `out` (`0x005DFDE7`) |
| `0x005EB670(out, m)`, `0x006107F0(out, m)` | transpose a 4×4 matrix. Both load all of `m` before their first store to `out` (`0x005EB6CE`; `0x0061089B`), so `out` may be `m`. `0x006107F0` returns `out` (`0x006107FE`); `0x005EB670` returns with `rax` holding its entry stack pointer (`0x005EB670` `mov rax, rsp`), not `out` |
| `0x001871B0(out, m)` | affine inverse: inverts the upper 3×3 through its cofactors and determinant and negates the translation through it. It writes only the three float lanes of each row; the w lanes (`+0x0C`, `+0x1C`, `+0x2C`, `+0x3C`) are copied from stack slots it never sets (`0x00187417`–`0x00187448`), so its output must not be used as a full 4×4 |
| `0x00185AF0(out, m)` | that inverse as a 4×4 matrix with the last column `(0, 0, 0, 1)`: it copies the x, y and z lanes of each row of `m` to a stack matrix (`0x00185B0C`–`0x00185B7B`), inverts that with `0x001871B0` (`0x00185B80`), copies the x, y and z lanes of each result row to `out` and writes the w lanes itself, 0 for rows 0 to 2 (`0x00185B8A`, `0x00185BAA`, `0x00185BCB`) and 1.0 for row 3 (`0x00185BEC`), so the unset w lanes of `0x001871B0` never reach `out`; the w lanes of `m` take no part. It returns `out` (`0x00185BF3`) |
| `0x0018A4A0(out, camera)` | copies the `0xC0` bytes of a `PCamera` (dword moves, one qword at `+0xB0`) and returns `out` (`0x0018A614`); the script getter `0x00678140` uses it, reaching it by a tail jump (`0x0067815C`), and it is called at `0x006ACF59` and `0x006AD7C9` |

`0x006ACF30(_, source, out)` calls `0x006AD250(source)` and hands `0x0018A4A0` the `+0x08` of `out` and the `+0x08` of the
object it got, or a null source when that call answered 0; it then copies the object's dwords `+0xC8` and `+0xD0` to
`out`¹. `0x006AD7A0` does the same through `0x006AD9D0` and also copies `+0xD4`². Neither tests the object before those dword reads³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006ACF3A`-`0x006ACF75` |
| ² | `0x006AD7AA`-`0x006AD7F1` |
| ³ | `0x006ACF5E`, `0x006AD7CE` |

</details>

`0x006AD250` and `0x006AD9D0` take the value off the top of the Lua stack and answer the object 8 bytes before the pointer
it holds, or 0 for a null pointer. The value must be an object of the descriptor `0x02E4F290`, `PCameraOrthographic`,
for the first and `0x02E4F710`, `PCameraPerspective`, for the second, or of a class under it.

An object of another class raises a script error¹. So does a value that
is no Phyre object, after `0x0063BC00` has built the descriptor's default instance if there was none².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006AD25A`-`0x006AD2F2`, `0x006AD9DA`-`0x006ADA72` |
| ² | `0x006AD305`-`0x006AD357`, `0x006ADA85`-`0x006ADAD7` |

</details>

### The renderer's camera

`0x0060CE50(renderer, camera)` stores the camera at `+0xA8` and builds two matrices. Its callers hand it the
camera's `PCamera` part, 8 bytes into a `PCameraPerspective` (`0x001880CD` `lea rdx, [rax + 8]`), so the offsets
here are offsets in that part:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The camera-to-world matrix at `+0xB0`: the camera's `m_localToWorldMatrix` (`+0xB0` of the camera) when it has one, expanded from 4×3 to 4×4; otherwise the affine inverse of its `m_viewMatrix` (`+0x00`). | `0x00185AF0` |
| 2 | The view matrix at `+0xF0`: the affine inverse of the first. | `0x00187460` |

It then clears `+0xA0`. Six game functions call it, among them `0x00187950`, `0x001E2AF0` and
`0x001F06D0`.

### The perspective projection

`0x00189C20`, slot 1 of the `PCameraPerspective` vtable¹, rebuilds the camera's projection matrix
from its near and far planes, aspect ratio and field of view.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008C5D68` |

</details>

`0x006AD750(_, object)` does nothing for a null object. Otherwise it runs `0x00184E60` on the object's `+0x08`, stores 1.0
at `+0xC8`, the vtable `0x008C5D68` at `+0x00`, pi/4 at `+0xD0` and 1.0 at `+0xD4`, and calls `0x00189C20(object)`. It
answers 1 either way¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006AD759`-`0x006AD797` |

</details>

Its seven callers include the render manager's
camera set-up `0x00184CE0`, which stores the vtable¹, sets the field of view to pi/4 (45 degrees) and
the scale `+0xD4` to 1.0, then calls it, and `0x006AD750`. With `n` = `+0xC0`, `f` = `+0xC4`, `a` = `+0xC8`, `fov` = `+0xD0` (radians)
and `k` = `+0xD4`, and `c = tan(pi/2 - fov * 0.5)`, the cotangent of half the field of view (`tanf`, the import at
`0x008C2BC0`, through `0x00861F1A`):

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184D1F` |

</details>

```python
x scale   +0x38 = c * k / a
y scale   +0x4C = c * k
z         +0x60 = (n + f) / (n - f)      +0x64 = -1.0
w         +0x70 = 2 * n * f / (n - f)    +0x74 = 0
every other cell of +0x38..+0x77 = 0
```

The matrix is column-major (four columns of four floats from `+0x38`): a right-handed projection that looks
down the camera's -z, with clip-space depth from -1 at the near plane to +1 at the far plane and +y up.

### Node world matrices

`0x006A0E10(node, out)` copies the node's `m_localMatrix` (`+0x20`) and multiplies it by the local
matrix of each parent in turn (`m_parent` at `+0x08`, `0x00185100`), so the result is the node's
matrix in world space. Each step calls `0x00185100` with the parent's `+0x20` in `rcx` and `out` in `r8`¹, so `out` stays on the left (`out = out·parent`), and copies the 64 bytes it returns back to
`out`². The walk ends at the first null `m_parent`³, and the
function returns `out`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A0E5C` |
| ² | `0x006A0E68`-`0x006A0EC3` |
| ³ | `0x006A0E43`, `0x006A0EC9` |
| ⁴ | `0x006A0ECB` |

</details>

### Mesh-instance bounds

A `PMeshInstanceBounds` keeps a minimum corner at `+0x00`, a size at `+0x18`, the world matrix at
`+0x10` (`m_worldMatrix`) and its mesh instance at `+0x28`.

- `0x005DC040(bounds, meshInstance)` attaches new bounds: it takes the instance's world matrix
  (`+0x08`) and the instance, copies corner and size from the bounds the instance already has
  (`m_bounds`, `+0x38`) or zeroes them, and becomes the instance's `m_bounds`.
- In `0x005DC040` the copy¹ runs when `m_bounds` is set²; when it is null the
  corner and size are zeroed³. Both paths store the new bounds in `m_bounds`⁴, leave the earlier bounds object unchanged and return `bounds`⁵.
- `0x0060E410(bounds, corner, size)` sets the corner and size.
- `0x006045E0(bounds, &min, &max)` gives the world-space box: it expands the 4×3 world matrix to 4×4
  (identity when there is no world matrix) and transforms the box with `0x005FD810`, which puts all eight corners
  through the matrix and keeps the smallest and largest of each axis.
- The 4×3 holds rows 1 to 3 of the 4×4 in the x, y and z lanes of its three 16-byte rows and row 0 in their w
  lanes: `0x006045E0` builds row 0 from floats 3, 7 and 11⁶ and rows 1 to 3
  from floats 0–2, 4–6 and 8–10, with w lanes 0, 0, 0 and 1.0⁷.
- A null `m_worldMatrix`⁸ takes the identity rows at `0x008C5F80`–`0x008C5FD0`⁹. `0x006045E0`
  then calls `0x005FD810(&corner, &size, &min, &max, &matrix)`¹⁰ with copies of `+0x00` and `+0x18`
  and returns what it returns; row 3 is the translation `0x005FD810` adds to each corner¹¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005DC075`-`0x005DC08D` |
| ² | `0x005DC050` |
| ³ | `0x005DC097`-`0x005DC0A1` |
| ⁴ | `0x005DC092`, `0x005DC0A7` |
| ⁵ | `0x005DC072`, `0x005DC0A4` |
| ⁶ | `0x0060460A`, `0x0060461E`, `0x00604627` |
| ⁷ | `0x0060467F`, `0x00604686`, `0x0060468D`, `0x00604670` |
| ⁸ | `0x006045F5` |
| ⁹ | `0x00604696` |
| ¹⁰ | `0x00604737` |
| ¹¹ | `0x005FD929` |

</details>

### Look-at

`0x0067F280(matrix, target)` is a `PWorldMatrix` script method registered by `0x0067E6C0`. It rebuilds
the 4×3 matrix with the look-at builder `0x001EB4B0`, aimed at the point at `+0x20` of its second
argument. It first expands the 4×3 to 4×4 the way `0x006045E0` does¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067F293`-`0x0067F37C` |

</details>

It then calls `0x001EB4B0`¹ with that 4×4 as `out`, its row 3 (the matrix's own translation) as
the eye, the target, and its row 1 as `up`. Afterwards it packs rows 1 to 3 back into the x, y and z lanes
and row 0 into the w lanes², so the matrix keeps its position and turns to face the
target.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0067F383` |
| ² | `0x0067F3A3`-`0x0067F3CA` |

</details>

`0x001EB4B0(out, eye, target, up)` normalises the direction from eye to target, takes the
side axis as the normalised cross product of that direction and `up`, the new up axis as the cross
product of side and direction, and writes side, up, the negated direction and the eye as the four
rows.

### Light attenuation

`0x005FF5A0(&a, &b, &c, &d, light)` computes the four terms a shader uses to fade a light:

- Range: for a point light (type object `0x01F2ED48`, `PointLight`) or a spot light (`0x01F2EDA8`,
  `SpotLight`), `a = −1 / (outer² − inner²)` and `b = 1 + inner² / (outer² − inner²)`, from
  `m_innerRange` (`+0x34`) and `m_outerRange` (`+0x38`), so `a·d² + b` is 1 at the inner range and 0
  at the outer. Other lights get `a = 0`, `b = 1`.
- Cone: for a spot light, with `ci = cos(m_innerConeAngle − 1e-6)` (`+0x28`) and
  `co = cos(m_outerConeAngle + 1e-6)` (`+0x2C`), `c = −1 / (co − ci)` and `d = co / (co − ci)`, so
  `c·cosθ + d` is 1 at the inner angle and 0 at the outer. Other lights get `c = 0`, `d = 1`.
- Type test: the light's type object is the pointer at `+0x20`¹, compared with `0x01F2EDA8`
 ² and `0x01F2ED48`³. The divisions⁴ and
  both `cosf` calls (import slot `0x008C2BA8` through `0x00861F08`, at `0x005FF629` and `0x005FF63F`) run for every light
  before that test; the other-light values are set at `0x005FF679`–`0x005FF689`.
- The four terms are stored at `0x005FF692` (`a`), `0x005FF6A5` (`b`), `0x005FF6B3` (`c`) and `0x005FF6BB` (`d`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005FF644` |
| ² | `0x005FF668`, `0x005FF681` |
| ³ | `0x005FF674` |
| ⁴ | `0x005FF603`, `0x005FF65F`, `0x005FF663` |

</details>

### Lights and shadow types

`0x006C18D0(lightType, shadowType)` returns true for the pairs the renderer supports: a spot light¹ with `PCFShadowMap`², and a directional light³ with `CascadedShadowMap`⁴ or `CombinedCascadedShadowMap`⁵. Point lights take no shadow type.
`0x006B9CF0` calls it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F2EDA8` |
| ² | `0x01F2EDE8` |
| ³ | `0x01F2ED68` |
| ⁴ | `0x01F2EE08` |
| ⁵ | `0x01F2EE28` |

</details>

### Shadow-split distances

`0x00606BE0(shadowCaster, out)` writes the far planes of up to four shadow splits as one 4-vector:
the splits are the caster's `PShadowSplit` records (`+0x10` count, `+0x18` data, `0xE8` bytes each)
and `m_farPlane` is the split's `+0xC8`. A split the caster does not have gives 100000.0.

The count's bit `0x80000000` is cleared first¹. Split `k` is read when the count is above `k`
(`0x00606C36`, `0x00606C1F`, `0x00606C08`, `0x00606BF1` for `k` = 0 to 3), at `+0xC8`, `+0x1B0`, `+0x298` and `+0x380`
of the data; the four floats go to `out`², which it returns³. The
shader-parameter evaluator `0x00600F30` uses it for parameter type `0xD8`, passing the light's
`m_shadowCaster` (`+0x18`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00606BEC` |
| ² | `0x00606C47`-`0x00606C58` |
| ³ | `0x00606C4B` |

</details>

### LOD blend weight

`0x006073D0(lod, i)` returns the address of element `i` of the array of 12-byte elements at
`+0x20`/`+0x28` (the inline slot when there is one element). The shader-parameter evaluator
`0x00600F30` reads its first float as the LOD blend weight, the value the `LOD_BLEND` context switch
tests.

The count is the dword at `+0x20` with bit `0x80000000` cleared¹. Above 1 the base is the pointer
at `+0x28`², at 1 it is `+0x28` itself³, and at 0 it is 0⁴, so the result
is `12·i`. `0x00600F30` skips the call when the pointer it would pass is null⁵; otherwise it passes
`i` read at `0x00601F31` and reads the result at once⁶, which faults for a count of 0 while `12·i` is
below 0x10000.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006073D3` |
| ² | `0x006073DC` |
| ³ | `0x006073EB` |
| ⁴ | `0x006073F5` |
| ⁵ | `0x00601F2F` |
| ⁶ | `0x00601F39` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

### Reflected members

The members below are the ones the code of this page's classes uses or the reflection registers; each registered member is named by its registration (the registering function, through 0x00632960), and each class fence covers only those members.

`PCameraProjection` (`0xD0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0xC8` | `f32` | m_aspect | m_aspect (f32), registered by `0x006788C0` (`0x00632960` at `0x0067895A`); the cluster loader binds it by name (`0x0059B430`) in the 247 shipped .phyre files that declare PCameraProjection |
| `+0xCC` | `u8[4]` | bytesCC | the bytes after m_aspect (`+0xC8`) up to the end of the `0xD0`-byte class, where m_FOV of PCameraPerspective starts; no registered member covers it (`0x00678420` registers the `0xD0`-byte class at `0x0067846A`) |

### Camera and bounds records

The structures below are the ones the mechanisms above use.

`RendererCamera` (offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0xA0` | `u64` | cleared | zeroed by `0x0060CE50` |
| `+0xA8` | `void*` | camera | the PCamera |
| `+0xB0` | `f32[16]` | cameraToWorld | camera space to world |
| `+0xF0` | `f32[16]` | view | world to camera space |

A `PCameraPerspective` as `0x00189C20` uses it. Its `PCamera` part starts 8 bytes in, after the vtable, so the
`PCamera` members' offsets in the [field schema](phyre-field-schema.md) are 8 lower than here:

`PCameraPerspective` (offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | vtable | `0x008C5D68` |
| `+0x08` | `f32[12]` | m_viewMatrix | 4 x 3 |
| `+0x38` | `f32[16]` | m_projectionMatrix | written by `0x00189C20` |
| `+0x78` | `f32[16]` | m_viewProjectionMatrix |  |
| `+0xB8` | `void*` | m_localToWorldMatrix |  |
| `+0xC0` | `f32` | m_nearPlane |  |
| `+0xC4` | `f32` | m_farPlane |  |
| `+0xC8` | `f32` | m_aspect | PCameraProjection |
| `+0xD0` | `f32` | m_FOV | radians, the full vertical angle |
| `+0xD4` | `f32` | scale | a factor on both axes' scales |

`PMeshInstanceBounds` (`0x30` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `f32[3]` | m_min | minimum corner, object space; m_min (f32[3], a fixed-size array), registered by |

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x005E65B0` | `...` |  | (`0x00632A70` at `0x005E671D`) |

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x10` | `void*` | m_worldMatrix | the instance's world matrix |
| `+0x18` | `f32[3]` | m_size | extent along each axis; m_size (f32[3], a fixed-size array), registered by `0x005E65B0` (`0x00632A70` at `0x005E678B`) |
| `+0x28` | `void*` | m_meshInstance | owning PMeshInstance |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

| Address | What |
|---|---|
| `0x01F2ED48` | `PointLight` light-type object |
| `0x01F2ED68` | `DirectionalLight` light-type object |
| `0x01F2EDA8` | `SpotLight` light-type object |
| `0x01F2EDE8` | `PCFShadowMap` shadow-type object |
| `0x01F2EE08` | `CascadedShadowMap` shadow-type object |
| `0x01F2EE28` | `CombinedCascadedShadowMap` shadow-type object |

### A static orthographic camera

The C++ initialiser `0x00169580` builds a `PCameraOrthographic` in place at `0x02EA5760`: it constructs the part at
`+0x08`¹, installs the vtable `0x00902ED8`, sets `+0xC8` and `+0xD0` to 1.0, runs `0x001F0A00` on the object
and registers the exit stub `0x008B7C90`, which only puts back the `PCameraProjection` vtable `0x008C5D50`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184E60` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EA5760` | `void*` | 0 (zero-filled tail of `.data`) | the object's vtable: `0x00902ED8` (`PCameraOrthographic`), then `0x008C5D50` at exit | `0x00169580` (`0x001695A8`); `0x008B7C90` (`0x008B7C97`) | no instruction reads it; `0x00169580` passes the object's address to `0x001F0A00` (`0x001695A1`), which reads `+0xC0`, `+0xC4`, `+0xC8` and `+0xD0` and stores the 16 dwords `0x001F05B0` returns at `+0x38`-`+0x77` |
| `0x02EA5828` | `f32` | 0 (zero-filled tail of `.data`) | `+0xC8`, `m_aspect`: 1.0 | `0x00169580` (`0x00169597`) | `0x001F0A00`, through the address `0x00169580` passes (`0x001F0A1F`, times `+0xD0`) |
| `0x02EA5830` | `f32` | 0 (zero-filled tail of `.data`) | `+0xD0`, the first member after the `0xD0` bytes of `PCameraProjection`: 1.0 | `0x00169580` (`0x001695AF`) | `0x001F0A00`, through the address `0x00169580` passes (`0x001F0A09`) |

</details>

## Modding notes

- A light whose inner and outer ranges are equal divides by zero in `0x005FF5A0`; keep the outer range
  larger. The cone angles are nudged by 1e-6, so equal cone angles give a very steep but finite edge.
- Shadow casters are only accepted on spot and directional lights, and only with the matching shadow
  type.
- A shadow caster with fewer than four splits reports 100000.0 for the missing far planes, so a distance past its last
  far plane is still below the next value, up to 100000.0, although that split does not exist.

## Related

- [Shader variant selection](shader-variant-selection.md): the light code and the `LOD_BLEND` switch these values feed.
- [Phyre frame](the-frame.md): the camera snapshot a frame copies.
- [Phyre field schema](phyre-field-schema.md): the `PCamera`, `PLight`, `PNode` and `PMeshInstanceBounds` members named here.
- [Phyre entities and components](phyre-entities-and-components.md): the world-matrix registry.
