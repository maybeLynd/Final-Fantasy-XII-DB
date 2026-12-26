[Home](../../README.md) / [PhyreEngine](README.md) / Map shader

| title | kind | category | group | summary |
|---|---|---|---|---|
| Map shader: how ground, walls, water and map objects are lit and shaded | system | PhyreEngine | Drawing and shaders | The compiled programs of phyredefaultlitshader: the vertex stage with its five object types, the painted light, sun, detail normals, shine and reflections of the main pixel program, how much of the shadow counts, shadow fading, fog, and what each material switch changes: water waves, refraction and depth, soft edges, moving colours and shapes, light streams. |

## What the player sees

Everything that belongs to a map is drawn with this shader: ground, walls, plants, water, and the people and machines
that are part of the map's own model. Most of the light on a map is painted into its vertex colours. The shader adds
the sun, small bumps, shine, moving water and the shadows of the characters.

## How it works

The shipped effect is `phyredefaultlitshader.fx`, compiled into 63 files with 234 different programs. Almost all of
them are one program with parts switched in or out, so this page describes the plain file `5b374ae6`, which all 456
maps use, and then each switch. The notation is that of the [character shader](character-shader.md), which also has
the equations for the shine and the shadow lookup that both shaders share. The program codes and switches of every
file are on [shader variant selection](shader-variant-selection.md).

### Moving the vertices

`b439dbc7` brings the vertex through `World`, `View` and `Projection` and then moves it a little in depth, so that a
decal does not flicker on its wall:

```python
clip.z = clip.z + clip.w * PS2ZBias.x / (PS2ZBias.z - PS2ZBias.y)
```

A missing tangent (squared length below 0.01) becomes 0, 1, 0 and a missing binormal 1, 0, 0. The colour is the vertex
colour times `MaterialColour`. `ObjectType` changes the colour or the texture place:

| `ObjectType` | What it does |
|---:|---|
| 0 | nothing |
| 1 | the colour is multiplied by a point light at `PS2PLPos` and two directions, see below |
| 2 | the texture place comes from the mirror direction, so the texture looks like a reflection |
| 3 | the texture place is `sat(n.x + s)`, `1 - sat(n.y + s)` with `n` the normal turned by `TextureMatrix` and `s` its corner value |
| 4 | the colour is multiplied by three lights |

For type 1 the light vector is the way from the light to the vertex divided by the third power of its length, so the
light falls with the square of the distance. The four values below go through the colour matrix `PS2PLColor`:

```python
type 1: max(0, (dot(n, PS2MatLight[0]), dot(n, PS2MatLight[1]), dot(n, light vector), 1))
type 4: max(0, (dot(n, PS2MatLight[0]), dot(n, PS2MatLight[1]), dot(n, PS2MatLight[2]))), dot(n, PS2MatLight[0]) ^ 2
type 2: m = 2 * dot(n', SphereVec) * n' - SphereVec         n' = n turned by TextureMatrix, s = its corner value
        q = length(m.x, m.y + 1, m.z);  u = s + s * m.x / q;  v = 1 - (s + s * m.z / q)
```

The light cubes of the map are read here, once for each vertex, and not for each pixel:

```python
irr = 1 + mapIrrCubeMapFactor * (cube light at -n * mapIrrCubeMapIntensity - 1)
```

### The colour before the light

`720697cb` is the main pixel program. A pixel past `FarPlane` is left out.

```python
colour = 2 * sat(vertex colour) * texture
alpha = 2 * vertex.a * texture.a
```

`EnableIndexedTex` marks a texture of palette numbers, whose four nearest colours the program blends itself. A pixel
whose alpha is below `AlphaThreshold`, or below 0.001961, is left out. With 2, 4 or 8 samples for each pixel the test
is made for each sample at its own place in the texture, which gives fences and leaves smooth edges.

### Light

```python
base = colour * vMapAmbientColor
g = dot(-vDLDir, n)              the vertex normal
h = dot(-vDLDir, N)              the normal with the bumps
lit = colour * (vMapAmbientColor * (1 - vMapAmbColorCutPercent * g) * irr + h * vDLColor)
```

`vDLColor` is the sun, and `vMapAmbColorCutPercent` takes painted light away where the sun shines, so that the sum is
not too bright. In the main program neither dot product is limited: a surface that turns away from the sun gets more
of the painted light and less than nothing from the sun. Without `EnableNormalMap` both are 0.

The bumps come from the normal map. `EnableProceduralTexture` adds fine bumps that do not follow the texture: a small
normal picture is laid over the surface from three sides, by the place in the model (value 3) or in the world (other
values), and mixed by the slope of the surface:

```python
side weight = max(7 * abs(face normal) - 3.5, 0), divided by the sum of the three
detail.xy = (2 * picture.xy - 1) * ProceduralNormalBlendingRatio
strength = sat(10 * n.y + 10)
```

`strength` picks between two ways to add the detail. On all surfaces but those that face down it is subtracted from
the x and y of the normal; on those that face down it is turned into the direction of the normal map.

### Shine

The equations are those of the character shader, with these differences. The roughness is `max(0.01, 1 - spec.y)`. The
sun is the only light, and its spot has no factor `max(dot(L, N), 0)`. The spot does not take the hue of the texture.
The shine has no factor for the shadow or the ambient light. The highlight is tinted by `0.7 + 0.3 * vertex colour`.

```python
shine = (sat(spot * F * vDLColor) * specularIntensity + sat(reflection * F) * cubemapIntensity) * tint
```

A map model of a person or creature has `isBgNpc` set. It gets the camera light of the characters with its own
constants (`eMap`, `hMap`), the bright edge (`mapFresnelRefEnabled`) and the light in the skin (`sssEnable`, here with
`d = 0.346356 * sssWidthInternal`, and added as it is, not multiplied by the colour).

### Where the fog is thick

```python
f = max(sat((PS2FogVec.w - depth) * PS2FogVec.z), PS2FogVec.x)       1 = clear
w = sat((f - 0.3) * 5)                                             1 without EnableFog
color = lerp(base, lit + shine, w)
```

Below `w` = 0.05 the program leaves the light out to save time, so a far wall has only its painted colour.

### How much of the shadow counts

A painted map already has dark places. A character's shadow must not make them darker still, so the shader works out
how much of the shadow it may use:

```python
sun = sat((dot(-vDLDir, n) - shadowVertexBlendLimit.z) / shadowVertexBlendLimit.w)
paint = sat((brightness(vertex colour / MaterialColour) - shadowVertexBlendLimit.x) / shadowVertexBlendLimit.y)
part = sun * paint * sat((alpha - 0.3) * 5)
color = lerp(color, color * shadow, part)
```

The shadow value `s` is found as for characters, with these additions:

- **Decay** (`mShadowEnableDecay`): the shadow gets weaker with the distance `d` between the surface and what covers
  it. With `D` = `mShadowDecayDistance` divided by the depth of the tile, `s` moves toward 1 by
  `sat(2 * (d / D - 1))`.
- **Height fade** (`mMapEnableHeightFade`): a shadow far below its caster goes away. The shadow picture's second
  texture holds the caster's height `h`; `drop` is `d` in world units times `0.5 * abs(m_shadowLightDir.y)`:

```
on the ground (h up to 0.5): sat((drop / (2 * h * m_objMaxHeight * mShadowFadeRange) - 1) * mShadowFadeSpeed)
flying        (h above 0.5): the same with h - 0.5, mShadowFlyingFadeRange and mShadowFlyingFadeSpeed
```

- **Special shadow**: where the second texture has less than 0.5 in y, the colour is also multiplied by
  `lerp(mSpecialShadowColor, 1, s)`.

The lower limit is `mMapShadowValueLerpMin`. `m_iShadowVisualizeCascades` paints each tile in its own colour.

### Fog and the second target

```python
color = FogColor + f * (color - FogColor)          with EnableFog
alpha = limited to 0 to 0.999
```

The second target gets the view-space normal in x and y, 1 in w, and 1.0 in z for the skin of a map person, 0.3 for
the rest.

### The other passes

| Program | Use | What is different |
|---|---|---|
| `a3138c9d` | passes without an alpha test | the texture's alpha is left out, alpha is 1 |
| `6827891c` | leaves and fences with alpha to coverage | alpha becomes a sample mask, moved by a fixed noise of the screen place |
| `e2a254d1` | first step of the see-through passes | only `2 * sat(vertex colour) * texture` and an alpha test at `AlphaThreshold - 0.0001`; no light, no fog |
| `4949c22d` | second step, blended | alpha test at 0.001961 |
| `7d9f7f4d` | second step, added or subtracted | the same, with 0 in w of the second target |
| `779d75b0` | second step on water | the water light below |
| `2350c5ae` | shadow | alpha test, writes 1, 1, `m_mapFadeHeight` and 1 |
| `75d920f8` | colour picking | one colour for each object |
| `7cd9147a`, `8f76b762` | clearing and marking the water area | fixed colours |

The noise of `6827891c` is `fract(sin(dot(place, (12.9898, 78.233))) * 43758.546875)`.

### What the switches change

| Switch | Change |
|---|---|
| `RECEIVE_SHADOWS` | without it the whole shadow part is gone |
| `CASTS_SHADOWS`, `PROCEDURAL_TEXTURE_ENABLED`, `DISABLE_ALPHA_BLEND`, `DISABLE_ZWRITE`, `CULL_FRONT`, `IS_WATER_TEX_BLEND`, `IS_WATER_VERTEX_BLEND` | nothing in the programs: a file with one of these holds the same programs as the file without it |
| `LIGHT_COLOR_STREAM` | a second vertex colour, multiplied into the first and limited to 1; alpha is multiplied by 4 instead of 2; the light cubes are read for each pixel |
| `NO_IBL` | no light from the cubes: `irr` is 1 |
| `NO_HBAO` | writes 0.01 instead of 0.3 in z of the second target; the name says that it is meant for the corner darkening |
| `POSITION_MORPH` | the place is `lerp(first shape, second shape, PositionWeight)` |
| `VERTEX_COLOR_MORPH` | the colour is `lerp(first colours, second colours, VertexColorWeight)` |
| `SKINNING_ENABLED` | each vertex follows one of 64 matrices in `BoneTransforms`, without weights |
| `SOFT_PARTICLE` | the see-through steps fade where the surface comes near to what is behind it, see below |
| `IS_WATER` | the water programs, see below |
| `WATER_ANIMATION` | waves, see below; one file has it |

### Water

The files with `IS_WATER` have no fine bumps. Their second step draws the water's own light with `e417a5a1`:

```python
rough = max(0.01, 1 - spec.y) * mapWaterRoughnessFactor
edge = 0.041951 + 0.958049 * (1 - dot(N, V)) ^ mapWaterFresnelFactor
colour = 2 * mapWaterTexBlendFactor * sat(vertex colour) * texture
light = colour * (vMapAmbientColor * (1 - vMapAmbColorCutPercent * sat(g)) + sat(h) * vDLColor)
shine = 5 * edge * (sat(0.2 * F * spot * vDLColor) * mapWaterSpecFactor + sat(0.2 * F * reflection) * mapWaterCubemapFactor)
result = light * irr + shine * (0.7 + 0.3 * vertex colour)
```

Before that, `mapParallaxEnabled` moves the texture place by the look direction, so that waves seem to have depth. The
program walks into the height map in `4 - 2 * dot(V, n)` steps, rounded down, over a length of
`mapWaterParallaxFactor`, and blends the last two places.

`cecaee62` is the vertex program of water. It lowers the surface by `mapWaterBias`. The first step, `b21b5a7e`, draws
the screen behind the water with a shift:

```python
bump = normalize of the sum of two normal-map values (at the place, and at twice the place with four times the shift)
shift = 0.01 * mapRefractionFactor * bump.xy * sat(3.333 * (depth behind - own depth) + 1.667)
```

`depth behind` is the nearest of four depth values, so that a thing in front of the water does not leak into it.
Depths are turned into distances by `cameraNearTimesFar / (cameraFar - cameraFarMinusNear * z)`.

- With **soft edges** the alpha in `a5c08d8d` is multiplied by
  `sat((depth behind - own depth) / mapSoftParticleFactor)`, and by `sat(own depth - 0.5)`, so the water also fades
  just before the camera. What stands more than 0.5 in front of the water does not fade it. `dd1e6d70`, the first
  step, fades the shift in the same way, over five times the distance; its alpha is 1.
- With **waves** (`ac6ab50c`, `5503eafb`) the vertices move up and down. With `t` = `time`, `a` =
  `mapWaterExtraFactorTwo` and `p` = the model's x plus the lowered height:

```python
y = y + a * sin(p + t) + 0.75 * a * sin(0.5 * p + 2 * t) + 0.5 * a * sin(0.25 * p + 3 * t)
```

  The texture also moves by `waterUFactor` and `waterVFactor`. A second normal, from the same map at twice the scale
  and moving by 0.025 a second, gives a second reflection; each of the two counts half.

## State

<details>
<summary>Show the state it keeps</summary>

The programs keep nothing between draws; `time` and all other values come from the material and the scene's constant
buffer.

</details>

## Modding notes

- The painted vertex colours are the main light of a map. A new model without them gets the default colour and does
  not fit into the place, and the shadow rule above uses them too.
- To let a dark painted place still get character shadows, lower `shadowVertexBlendLimit.x`.
- 0.3, 0.01 and 1.0 in z of the second target are marks for the later steps; a new program for this shader must write
  one of them.

## Related

- [Character shader](character-shader.md): the shared equations for shine, camera light and shadow lookup.
- [Shader variant selection](shader-variant-selection.md): the files, passes and switches.
- [Map art](../World-Areas-And-Travel/map-art.md): the materials of a map and their settings.
- [Map cubemaps](../Graphics/map-cubemaps.md): the light and reflection cubes.
- [Post-processing](../Graphics/post-processing.md): the steps that use the second target.
