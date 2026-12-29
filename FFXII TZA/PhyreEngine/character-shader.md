[Home](../../README.md) / [PhyreEngine](README.md) / Character shader

| title | kind | category | group | summary |
|---|---|---|---|---|
| Character shader: how a character's pixels are lit, tinted, shadowed and blended | system | PhyreEngine | Drawing and shaders | The compiled programs of phyrechrshader: skinning and the depth nudge in the vertex stage, the texture animation, colour palettes, normal map, six lights, highlight, reflection, camera light, rim light, skin scattering, shadow lookup and fog of the main pixel program, and the small programs for reflections, refraction, shadows and the depth pass, each with its equations and constant names. |

## What the player sees

Every person, monster and weapon in the field that is a model of its own, not part of the map's model, is drawn with
this shader. It moves the skin with the bones, swaps blinking eyes and talking mouths into the face, adds the light of
the place, the shine of metal, the soft red of light in skin, the shadow of trees and walls, and at last the haze of
the distance.

## How it works

The shipped effect is `phyrechrshader.fx`, compiled into 17 files with 40 different programs. A file is one
combination of the material's switches; [shader variant selection](shader-variant-selection.md) has the files, the
passes and which model uses which. This page says what the programs compute. The names in code spans are the shader's
own constants and switches. The program codes are the first eight digits of the codes in
[`shader-variant-selection-program-listing.tsv`](shader-variant-selection-program-listing.tsv).

In the equations `sat(x)` limits a value to 0 to 1, `lerp(a, b, t)` is `a + (b - a) * t`, `N` is the surface normal,
`V` the direction from the surface to the camera, and all other vectors have length 1 unless noted.

### Moving the vertices

A model with a skeleton is drawn with `7887726c`, one without with `08ed3bb4`. The skeleton form blends four bones:

```python
position = sum over 4 bones of weight[i] * (BoneTransforms[index[i]] * vertex)
normal, tangent, binormal = the same sum with the rotation part only
clip = Projection * View * position
```

`BoneTransforms` holds 120 matrices and already leads to world space. The form without a skeleton uses
`clip = Projection * WorldView * vertex`.

With `PS2ZBiasEnabled` the model is also moved a little in depth, as the original game did for faces, hair and clothes
that lie close on each other:

```python
q = PS2HSMatrix * (View * position)
q.z = q.z + PS2ZBiasOriginal * q.w
clip = Projection * InvPS2WHSMatrix * q
```

When this moves the vertex on the screen by less than 1/1024 of the width and 1/896 of the height (half a pixel of 512
x 448), the old screen place is kept, so only the depth changes. The vertex program does this only with `PS2ZBiasNoGS`
set. Else the geometry programs `274e7d39` and `b5bf8694` do it for a whole triangle: they take `PS2ZBiasInstance`
when more corners have a model `x` below 0 than above it, `PS2ZBiasOriginal` otherwise. They leave out a triangle with
a corner whose `w` is within 0.05 of 0.

### The texture and its moving parts

The colour comes from the texture. With `paletteEnabled` the texture holds palette numbers instead: the program takes
the four nearest numbers, looks up their four colours and blends them itself.

Up to four small pictures can lie over the texture, for example closed eyelids or an open mouth. Each has a target box
`origTexBBox`, a source box `animTexBBox` and a strength `texAnimEnabled`. They are used when the squared length of
the four strengths is above 0.1, and drawn in order 1 to 4:

```python
ss(t) = t * t * (3 - 2 * t)
in(u) = ss(sat((u - 0.5 * min) / (0.5 * min)))
out(u) = 1 - ss(sat((u - max) / (0.5 * (max + 1) - max)))
weight = in(x) * out(x) * in(y) * out(y) * texAnimEnabled[i]
colour = lerp(colour, picture i, weight)
```

`u` is the place inside the target box, from 0 to 1. `min` and `max` (`animUvMin`, `animUvMax`) are the edges of the
part shown at full strength. The normal map and the highlight map get the same treatment while `texAnimNormalEnabled`
and `texAnimSpecularEnabled` are set.

`clutBank` picks one of three colour changes, with `c` the texture colour and `lum` its brightness
`0.299 r + 0.587 g + 0.114 b`:

| `clutBank` | Colour |
|---:|---|
| 1 | `sat(c + 0.078431)`: a little lighter |
| 2 | the same, then `lum + 0.7 * (c - lum)`: lighter and paler |
| 3 | `sat(0.95 * lum + 0.05 * (c - 0.95 * lum)) + 0.188235`, at most 1: nearly grey and light |

### The normal map

```python
n.xy = 2 * map.xy - 1
n.z = sqrt(max(0, 1 - n.x * n.x - n.y * n.y))
N = tangent * n.x + binormal * n.y + normal * n.z
```

### The light on the surface

```python
ambient = lichtAmbient * (1 + k * (irr * chrIrrCubeMapIntensity - 1))
k = sat(chrIrrCubeMapFactor * (N.y + 1))
light = ambient + sum over 6 lights of sat(dot(lichtDir[i], N)) * lichtColor[i]
light = light * (1 - spec.x * chrDiffuseIntensity)          with specularEnabled
colour = 2 * texture * sat(light * vertex colour) * shadow
alpha = texture.a * vertex.a * lichtAmbient.w
```

`irr` is the light of the surroundings: up to four small light cubes of the map, read in the direction of `-N` and
added with their weights. [Map cubemaps](../Graphics/map-cubemaps.md) says which cubes are near.
Without `chrUseVertexColor` the vertex colour is 0.5, 0.5, 0.5 with alpha 1, which makes the factor 2 even. The six
lights and the ambient colour come from the [character's light
block](../Graphics/character-lighting-and-shadows.md).

### The shine

The highlight map gives `spec.x` = strength, `spec.y` = smoothness and `spec.z` = the skin mask; `spec.z` and `spec.w`
also pick the camera light below. The strength of a mirror at this angle is an approximation:

```python
r = 0.01 + 0.99 * sat(1 - spec.y)
q = r * (-1, -0.0275, -0.572, 0.022) + (1, 0.0425, 1.04, -0.04)
a = min(q.x * q.x, 2 ^ (-9.28 * dot(N, V))) * q.x + q.y
F = spec.x * (q.z - 1.04 * a) + (q.w + 1.04 * a)
```

Each of the six lights then adds a spot around its mirror direction `R`; the light with the number `sunIndex` is left
out:

```python
p = 1 / r ^ 4
spot = p * max(dot(L, N), 0) * 2 ^ ((0.721348 * p + 0.396741) * (dot(R, L) - 1)) * F * lichtColor
h = sum of the spots
h = h * sat(texture + mean(h) - mean(texture)) * chrSpecularIntensity
shine = 5 * sat(0.2 * (h + reflection * F * chrCubemapIntensity) * lichtAmbient) * shadow ^ 5
```

The second line gives the spots the hue of the texture and keeps their brightness; `mean` is the mean of red, green
and blue. `reflection` is the picture in the map's reflection cubes, read at the opposite of the mirror direction and
at the mip level `6 * r ^ chrCubeMapFactor`, so rough surfaces show a blurred one. The fifth power makes a shadow take
the shine away faster than the colour. Each light colour is limited to 5.

### The camera light

With `eCameraLightEnabled` a light that is fixed to the camera gives the highlight of the parts that `spec.z` and
`spec.w` pick, so that armour and eyes shine from every side. It takes the place of the six lights' spots there. Where
both values are below 0.501961 those spots are 0, with the camera light off too.

Its direction is the view direction plus three offsets, `normalize(view axis + (X, Y, Z modifiers))`. `eTp` picks one
of two sets of constants: `xChr` names below 1, `yChr` names from 1 on. The parts whose `spec.z` is below 0.501961 use
the `hChr` set, and those whose `spec.w` is below it the `x` or `y` set. The change is gradual: the camera light
counts with `sat(1 - 2 * spec.z)` for the `hChr` set and `sat(1 - 2 * spec.w)` for the other. The roughness and the
two strengths grow with the distance to the camera:

```python
roughness = r * PwrMdifir + distance * PwryCmrDistncFctr
before = IntnBfClpMdifir  + distance * its distance factor       applied before the limit to 1
after = IntnAftClpMdifir + distance * its distance factor       applied after it
```

The light's colour is brought to a mean of 0.5 first, so it adds the hue of the place and not its brightness.
`eChrAmbientBnd` and `eChrAmbientMdifir` make the light weaker where the ambient light is below the bound,
`eChrShdwMdifir` sets how strong the base colour stays under it and `eChrSpculrBlndMdifir` is the power of the blend.
[Render parameters](../Graphics/render-parameters-and-shader-assets.md) has the documents that hold
these values.

### The bright edge

`fresnelRefEnabled` adds light where the surface turns away from the camera, above the limit
`chrFresnelSpecularClampValue` of `dot(N, V)`:

```python
edge = (1 - dot(N, V)) ^ chrFresnelSpecularPower * spec.x * chrFresnelSpecularIntensity
edge = edge * (1 + skin * chrFresnelSpecularSkinIntensity) * (reflection * F * chrCubemapIntensity) * shadow ^ 5
skin = sat(spec.z - 0.501961) * 1.992187
```

Without `cubeMapEnabled` the factor in brackets is left out. The edge is made with `specularEnabled` only, for `eTp`
below 1 or for parts whose `spec.w` is 0.501961 or more.

### Light in the skin

With `sssEnable` the skin glows red where light passes through it. The colour is the usual sum of six bell curves for
skin, `d = 0.269388 * sssWidthInternal`:

```python
glow = exp2(-225.42 dd) * (0.233, 0.455, 0.649) + exp2(-29.81 dd) * (0.1, 0.336, 0.344) + exp2(-7.715 dd) * (0.118, 0.198, 0)      + exp2(-2.544 dd) * (0.113, 0.007, 0.007) + exp2(-0.725 dd) * (0.358, 0.004, 0)      + exp2(-0.1947 dd) * (0.078, 0, 0)          dd = d * d
colour = colour * (1 + skin * sat(0.3 - dot(ssssb, n)) * glow)          n = the vertex normal
```

The wider blur over the skin is a later step on the whole picture; see
[post-processing](../Graphics/post-processing.md).

### The shadow on the character

The shadow picture holds several tiles side by side, one for each distance range. The program finds the tile in one of
two ways: with `iShadowCascade_selection` = 1 by the distance from the camera, otherwise the first tile that holds the
point inside its padding (`m_fShadowMinBorderPadding`, `m_fShadowMaxBorderPadding`) at a depth below 1. A point
outside all tiles is lit.

```python
u = (0.5 * x + 0.5 + tile) * m_fShadowPartitionSize
v = -0.5 * y + 0.5
s = mean over the taps of (picture depth at (u, v) + offset >= depth - m_fShadowBiasFromGUI)
```

The number of taps follows the shadow setting `shadowLevel` and the tile, with `set = clamp(blur - tile, 2, 4) - 2`;
`blur` is a constant whose name ends in `PCFBlurForLoopEnd`. Near tiles get the larger sets:

| `shadowLevel` | Set 0 | Set 1 | Set 2 |
|---:|---:|---:|---:|
| 0 | 1 | 4 | 7 |
| 1 | 1 | 4 | 13 |
| 2 | 1 | 7 | 13 |
| 3 | 4 | 4 | 13 |
| 4 | 4 | 7 | 13 |

The offsets of each set, in texels of the shadow picture:

- Set 0: (0.706, -0.316), (-0.622, 0.745), (-1.093, -0.836), (0.728, 0.817).
- Set 1: (0.970, -1.219), (1.724, 0.900), (-1.394, 1.142), (-0.800, -1.641), (-1.195, -0.239), (0.120, 1.782), (0.157,
  0.085).
- Set 2: (2.729, 1.002), (1.200, -2.211), (-2.879, -0.097), (-0.231, 2.372), (-0.077, -1.247), (2.461, -0.625),
  (-1.073, -2.459), (-1.708, -0.764), (1.519, 0.973), (0.448, -0.161), (-2.219, 1.160), (-0.799, 0.974), (1.117,
  2.122).

When the first four taps are all lit or all dark, the program stops there. Near the edge of a tile, inside
`m_fShadowCascadeBlendArea`, the result is blended with the next tile. A character that fades out casts a weaker
shadow: the shadow picture's second texture `g_txChrAlpha` holds the caster's alpha. At the end:

```python
s = s + (1 - caster alpha) * (1 - s)
s = lerpMin + s * (1 - lerpMin)
shadow = mShadowColor * (1 - s) + s
```

`lerpMin` is `mChrShadowValueLerpMin`. A negative value turns the lookup off: `s` then runs from 1 on the side toward
the light down to `-lerpMin` on the far side, by `sat(3.333 * dot(n, -L))` with the vertex normal `n`.

### Fog and the second target

```python
colour = PS2FogVec.xyz + PS2FogVec.w * (colour - PS2FogVec.xyz)
```

The fog amount is one value for the whole model. A second target gets data for the later steps: the view-space normal
in x and y, 1.0 in z for skin (`spec.z` above 0.99) or 0.6 for the rest, and 1 in w. Where the texture's alpha is 0.1
or less, x, y and w are 0.

### Programs for see-through models

`26d58baf` and `ff9f8c33` add an alpha test: a pixel whose alpha is below `AlphaThreshold`, or below 1/510, is left
out. Alpha can go above 1, because the original game counted 128 as full. Three more programs draw such models in
steps:

| Programs | Keeps | Writes |
|---|---|---|
| `089e0eb1`, `88729573` | alpha up to 1 | the colour as it is |
| `74d83c15`, `6627a907` | alpha above 1 | colour times alpha, and alpha less 1 |
| `6b3f5c84`, `15101587` | alpha above 1 | `sat(colour * alpha - 1)` |

### The small programs

- **Reflection** (`a8980e0a`): draws a picture of the surroundings on the model. With `r` the mirror direction in view
  space, the place in the picture is `r.xy / (2 * sqrt(r.x^2 + r.y^2 + (r.z + 1)^2)) + 0.5`. The colour is lit like
  the main program, doubled and fogged.
- **Refraction** (`a3e4f0ed`): shows the screen behind the model, shifted by the view-space normal times
  `refractionPower`, with the alpha `refractionAlpha`. It draws nothing while `refractionEnabled` is 0.1 or less.
  `8a145943` and `e7a96fb4` are its two steps for an alpha above 1. The [render
  object](../Graphics/character-render-object.md) sets these values.
- **Shadow** (`5afdfddc`, `0d61b3ab`): the geometry program `bd93d5d4` sends each triangle to three tiles at once,
  `x = x / 3 - 4 / 3 * w + 2 / 3 * (i + 1) * w` for tile `i`. The pixel program leaves out what lies past its own tile
  and what fails the alpha test.
- **What the shadow program writes**: the model's alpha, 0 or 1 for the special shadow (`mSpecialShadowFlag`), and
  half its height over `m_objMaxHeight`; a flying model gets 0.5 plus half of the sum of its height and its height
  above ground, over `m_objMaxHeight`.
- **Alpha only** (`a70d3766`, `9f9f034d`): writes `lichtAmbient.w` where the alpha test passes; `0953e8f8` and
  `69b24b43` write nothing at all.
- **Depth** (`fec10d4f`, `3c06aad6`): the alpha test alone, for the pass that fills the depth buffer first. `c4997b3e`
  is the same without a test.

## State

<details>
<summary>Show the state it keeps</summary>

The programs keep nothing from one draw to the next. All values come from the material, the [parameter blocks of the
draw](phyre-mesh-instance-draws.md) and the scene's constant buffer.

</details>

## Modding notes

- The limit of 120 bones is in the vertex program, not only in the engine; a model with more needs a new program.
- `spec.z` of the highlight map decides several things at once: the skin glow, the skin part of the bright edge, the
  value 1.0 in the second target, how much the camera light uses its `hChr` set and, together with `spec.w`, whether
  the six lights give spots. A new highlight map with a bright blue channel makes metal look like skin.
- The factor 2 on the texture means that a lighting value of 0.5 leaves a texture unchanged.
- `iDebugMode` = 1 turns shadows off, `chrDebugCubemap` shows the light cubes, `drawNormal` the normals and
  `chrDebugTextureDensity` the texture density. The shipped programs still hold these branches.

## Related

- [Map shader](map-shader.md): the same light, shine and shadow for the ground, walls and water.
- [Shader variant selection](shader-variant-selection.md): the files, passes and material switches.
- [Character lighting and shadows](../Graphics/character-lighting-and-shadows.md): where the six
  lights come from and who casts a shadow.
- [Character render object](../Graphics/character-render-object.md): the object that fills the
  constants.
- [Graphics settings](../Engine-Core/graphics-settings.md): the settings block behind the scene's
  constants.
