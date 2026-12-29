[Home](../../README.md) / [Movement and pathfinding](README.md) / Collision-mesh movement

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Collision-mesh movement: how a body is swept across the collision polygons, pushed out of walls and kept off closed edges, and the point queries on the same mesh | system | Movement and pathfinding | Collision, bodies and pathfinding | How a moving body crosses the map's collision part: the cell lists and their four banks, the body's footprint frame, the sweep that cuts a move into sub-steps, pushes the body out of walls with an ellipsoid penetration test and walks it from polygon to polygon, the edge and vertex push-out that keeps its footprint off closed edges, the flood over neighbouring cells for big bodies, the contact normal and distance of a wall record, and the point queries that find the floor and its height under a point. | 0x00380C40, 0x002327D0, 0x0022EF20, 0x00380A70, 0x0022D7E0, 0x0022E7D0, 0x0022E340, 0x00231E40, 0x002324F0, 0x0022F9B0, 0x0022F250, 0x00232760, 0x0022DE60, 0x0022EAC0, 0x00381D90, 0x003810B0, 0x00380E00, 0x00380EB0, 0x00231690, 0x00230C10, 0x003D97E0, 0x00232160, 0x00231890, 0x00231820, 0x00231900, 0x0026E350, 0x0026E3C0, 0x02088FE0, 0x020891F0, 0x02089280, 0x020892C0 |

## What the player sees

A character who walks into a wall slides along it instead of stopping dead, and one who walks into a
corner is eased back out of it. Ground a gate has closed works the same way: the character slides
along the line where the closed ground starts. A big monster tests a wider patch of the map around
itself than a party member does, so it is held at the mouth of a passage it does not fit. Whatever
stands on the ground stands at the height of the collision polygon under it. The follow camera uses
the same mesh to keep from passing through walls.

## How it works

### The collision part and its cell lists

The collision part is the descriptor `0x0026E500(0)` returns for the bound map ([doors, gates and map
changes](../World-Areas-And-Travel/doors-gates-and-map-changes.md)); `0x00322220`, run at the area
initialisation `0x002342F0` and the map bind `0x0026E760`, keeps part 0 at `0x02EC1370` and part 2 (else 1,
else 0) at `0x02EC1378`. The fields the code on this page reads:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `GridHeader*` | grid | the cell grid's size |
| `+0x08` | `void*` | vertices | `0x10` bytes each |
| `+0x10` | `CollisionPolygon*` | polygons | `0x20` bytes each |
| `+0x18` | `void*` | wallRecords | `0x90`-byte shape records ([geometry primitives](geometry-primitives.md)) |
| `+0x20` | `u16*` | listIndex | four banks of `n + 1` list starts |
| `+0x28` | `u16*` | idPool | below `0x4000` a polygon, `0x4000`-`0x4FFF` a wall record, from `0x5000` a dynamic shape |
| `+0x38` | `i32` | originX | added to x before the column divide |
| `+0x3C` | `i32` | originZ | added to z before the row divide |
| `+0x40` | `i16` | n | the bank stride minus one |

`GridHeader`: `8` `i32` columns, `C` `i32` rows, `10` `i32` cell width, `14` `i32` cell height.
`CollisionPolygon`: `0` `f32[3]` normal, `C` `u32` attribute word, `10` `i16[3]` vertices, `16`
`i16[3]` the neighbour across each edge, `1C` `u32` flags (bit `0x400` ends contacts past the third edge).

Neighbour links have a direction. Of the 1,892,501 in the shipped maps, 33 in five packs have no link back over the
same edge: 14 between floor polygons (type 0), 15 of type 1 and 4 of type 2. The code follows each link by itself¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022FB10` |

</details>

A cell's list in bank `k` is the ids from `index[k (n + 1) + cell]` up to `index[k (n + 1) + cell + 1]`. The cell of a
point is the staggered-grid lookup `0x00233050` ([geometry primitives](geometry-primitives.md)). `0x0022F830(query)` runs
the query's callback once per bank whose bit is set in the query's mask byte `+0x16` (mask `0xF`), each time with the
list start at `+0x12` and its count at `+0x14`.

The floor searches¹ read bank 0 directly, and `0x00233110`, unlike the ray walks, does not
refuse the cell -1 of a point outside the grid: it takes `index[-1]`, the word before the table, and `index[0]` as the
bounds². The marker search `0x00231A90` reads bank 3, and the sweep's penetration test reads bank
1, plus bank 0 for a flier.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00231900`, `0x00233110` |
| ² | `0x00233153`-`0x00233171` |

</details>

### The body's footprint frame

The record the sweep moves is the body's placement (the body's `+0x30`, [movement
bodies](movement-bodies-and-separation.md)); its stepped radii `+0x80` and `+0x84` are the
footprint. `0x0022EF20(placement)` builds the footprint frame at `0x02089280`: `0x00380A60` calls
`0x00380A70(placement, out, up)` with up `{0, 1, 0, 1}` from `0x00D22740`, which takes the x axis as
`(-[+0x10], 0, [+0x18])`, the z axis as the normalised cross product of x and up, x again as up
cross z, and the position `+0x00` as the translation.

The y row is `up` with its w cleared¹, and rows 0 to 2 get w 0; the translation row takes
all four floats of the position, w included². Nothing is tested: a direction pair of `(0,
0)` gives a zero cross product, a length of 0 and a reciprocal of infinity³, so the z and x rows come
out NaN.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00380AB9`-`0x00380ACA` |
| ² | `0x00380B51`-`0x00380B6A` |
| ³ | `0x00380B0A` |

</details>

`0x0022EF20` then zeroes the translation, keeps the rigid inverse¹ at `0x020892C0`, scales
the frame by the radii (x by `+0x80`, z by `+0x84`, each floored at 0.01) and the inverse by their
reciprocals. A point mapped through `0x020892C0` lands in a space where the footprint is the unit
circle; `0x02089280` maps a vector back.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00217610` |

</details>

Before it builds the frame, `0x0022EF20` sets two words below it to 1. After `0x00380A70` has put the placement's position
in the frame's translation row (`0x00380B53`-`0x00380B6A`, the frame's address in `rdx` from `0x0022EF3B`), it zeroes that
row's x, y and z. The rigid inverse `0x00217610` (through `0x0022EF81`) and the scaling `0x00217150` (through `0x0022F00F`) are
the only code that reads the row, since the vector transform `0x00202B90` reads rows 0 to 2 only:

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02089270` | `u32` | 0 (zero-filled tail of `.data`) | set to 1 on every frame build | `0x0022EF20` (`0x0022EF42`) | no other RIP-relative, image-base-relative or address-forming reference names it |
| `0x02089274` | `u32` | 0 (zero-filled tail of `.data`) | set to 1 on every frame build | `0x0022EF20` (`0x0022EF4F`) | as for `0x02089270` |
| `0x020892B0` | `f32[2]` | 0 (zero-filled tail of `.data`) | the frame's translation x and y, `0x02089280 + 0x30`: 0 once the frame is built | `0x00380A70` (`0x00380B53`, `0x00380B59`, through `0x0022EF59`); `0x0022EF20`, 0 with one 8-byte store (`0x0022EF65`); `0x00217150` (`0x002175FB`, the whole row, through `0x0022F00F`) | `0x00217610` (`0x00217633`, the whole row, through `0x0022EF81`); `0x00217150` (`0x0021744C`, `0x00217454`, through `0x0022F00F`) |
| `0x020892B8` | `f32` | 0 (zero-filled tail of `.data`) | the frame's translation z, `0x02089280 + 0x38`: 0 once the frame is built | `0x00380A70` (`0x00380B5F`, through `0x0022EF59`); `0x0022EF20`, 0 (`0x0022EF77`); `0x00217150` (`0x002175FB`, through `0x0022F00F`) | `0x00217610` (`0x00217633`, through `0x0022EF81`); `0x00217150` (`0x00217459`, through `0x0022F00F`) |

### The sweep

`0x00380C40(placement, move)` is the entry, run by the body solver `0x003DB140` on the body's `+0x30`
and by the straight-walk test `0x00336AE0`. It resets the push vector `+0x40` to `{0, 0, 0, 1}` and
clears flag `+0x60` bit `0x10`, and does nothing more without a collision part or for a move of 0.001
or less.

With a valid polygon at `+0x52` it runs the sweep `0x002327D0(part, placement, position, move,
polygon)`, stores the polygon it returns, stores the ground height¹ at `+0x7C` and into
the position's y unless flag `+0x60` bit `0x1` (a flier), and normalises `+0x40`² when bit
`0x10` was raised. `0x003808A0` then refreshes the cell attributes.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00231890` |
| ² | `0x00380800` |

</details>

The collision part is `0x0026E500(0)`¹, and the push reset writes all 16 bytes `{0, 0, 0, 1}`². The move's length is taken in three dimensions, y included, and a NaN length also ends
the call³. The polygon test is signed: with `+0x52` negative the sweep, the height and the
normalisation are skipped and `0x003808A0` still runs⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00380C5C` |
| ² | `0x00380C64`-`0x00380C71` |
| ³ | `0x00380C81`-`0x00380CB0` |
| ⁴ | `0x00380CB9`-`0x00380D0D` |

</details>

`0x002327D0` cuts the move into sub-steps. With `rMin` and `rMax` the smaller and larger of the two
radii, a walker uses a sub-step of `0.8 * rMin` and a penetration ellipsoid whose vertical half-axis
is 0.1 and whose centre sits `max(0.1, rMax) / 2` above the position. A flier (flag bit `0x1`) uses `h
= +0x6C / 2` as the half-axis and the centre offset, and `0.8 * min(rMin, h)` as the sub-step. The
horizontal half-axes are the frame's x axis times `+0x80` and its z axis times `+0x84`.

Each sub-step aims the centre at `position + unit(move) * min(step, remaining)` and runs these
stages:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Penetration rounds: the penetration query (below) runs on the centre's cell over bank 1, or banks 0 and 1 for a flier, with dynamic shapes included and, for a flier, the bit `0x4000000` walls. A body with a radius above 2.0 also floods the neighbouring cells. | `0x0022E340` |
| 2 | When the deepest penetration is above 0.01, the summed push (its vertical part dropped for a walker) is normalised, scaled by that depth and added to the centre and to `+0x40`, and flag bit `0x10` is set. Up to four rounds run; a body with a radius above 2.0 runs one. |   |
| 3 | The polygon walk: `0x002324F0` names the edge of the current polygon the centre lies beyond. When there is one and its neighbour `+0x16` exists, is open to the body's kind byte `+0x50` and has not been visited in this sub-step (`0x02088FE0`, at most 128), the walk moves into it and repeats. | `0x00230A40` |
| 4 | Otherwise `0x0022F9B0` keeps the footprint off the polygon's closed edges and `0x0022F250` off the vertices it collected, then the walk repeats; it ends when `0x0022F9B0` reports no contact or after four rounds of push-out. |   |
| 5 | The commit: when the centre ends inside the final polygon (`0x002324F0` = -1) the position takes the centre; otherwise this sub-step is dropped and the position stays. |   |

The sweep returns the final polygon. A blocked sub-step is not retried shorter: the next one starts
from the same position along the same direction.

### Which edge a point is beyond

`0x002324F0(part, polygon, ctx)` takes the point `p` whose address is at `ctx + 8` and, for each edge
`(v[i], v[next i])` with `next = {1, 2, 0}`¹, flattens the edge `e` and the offset `w = p - v[i]` to the
ground plane. An edge counts when the point is on its outer side (the y of `unit(e) x w` below -0.0001) and `|e|`
exceeds 0.0001. Of the edges that count it returns the one whose crossing parameter `t = (w . unit(e)) / |e|` is
nearest 0.5, the edge crossed nearest its middle, and -1 when no edge counts: the point is inside, seen from above.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00908DE8` |

</details>

It writes its working values into `ctx`: the two vertex pointers at `+0x10` and `+0x18`, `w` at `+0x20`, `unit(e)`
at `+0x30` with `|e|` at `+0x3C`, and the cross product at `+0x50`¹, so `ctx` spans at
least `0x60` bytes and holds the last edge's values on return. An edge replaces the one held only when strictly
nearer 0.5, so of two equally near the lower edge index wins².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002325AC`-`0x0023268A` |
| ² | `0x002326A2`-`0x002326F0` |

</details>

### Keeping the footprint off closed edges

`0x0022F9B0(part, placement, centre, polygon)` maps the polygon's three vertices through `0x020892C0`
and flattens them. For each edge it reads the neighbour across it, treating a neighbour closed to
the body's kind¹ as no neighbour, and finds the closest point `c` of the edge to the flattened
centre in footprint space. When the centre is less than 1 from `c`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00230A40` |

</details>

- a closed edge whose closest point lies inside the edge pushes the centre directly away from `c`
  until it is a radius away, mapped back through `0x02089280`; the push is added to the centre and
  to `+0x40`, and flag bit `0x10` is set;
- a closed edge whose closest point is an end vertex records the vertex in `0x020891F0` (16 at most);
- an open edge leads into the neighbour, which is visited¹ and handled the same way.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02088FE0` |

</details>

It returns 1 when it handled any contact. `0x0022F250(centre)` then takes each recorded vertex, maps
`centre - vertex` through `0x020892C0` (this time with its height) and, when that is shorter than 1,
pushes the centre out to 1 along it, mapped back through `0x02089280`.

`0x0022F250` walks the list while its index is below `0x020891E4`¹ and applies each push to
the centre before it takes the next vertex, so later vertices see the moved centre. The offset gets w 1.0 before
the mapping², and the push goes to the centre's x, y and z only³: unlike the
edge push-out it adds nothing to `+0x40` and sets no flag. A centre exactly on a vertex has a mapped length of 0,
whose reciprocal⁴ makes the push NaN.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022F273`, `0x0022F3DF` |
| ² | `0x0022F2EC` |
| ³ | `0x0022F3AB`-`0x0022F3D4` |
| ⁴ | `0x0022F341` |

</details>

`0x00232760(part, placement, cell, point)`, run when the placement's radii step in `0x003808A0`, uses the same
pieces on the standing position: `0x00233110` finds the polygon, `0x0022EF20` builds the frame,
`0x0022F9B0` and `0x0022F250` push the position off closed edges and vertices.

It reads only `part` and `placement`. The cell and the point stay in `r8` and `r9` as the caller left them and
reach `0x00233110` that way¹; the caller passes the cell `0x00233050` gave and the placement as the
point². `0x00233110` stores -1 at `+0x52` first³, and with `+0x52` still
negative the visited list is left empty⁴ and `0x0022F9B0` runs all the same⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00232770` |
| ² | `0x00380A10`-`0x00380A1F` |
| ³ | `0x00233135` |
| ⁴ | `0x00232790` |
| ⁵ | `0x002327B1` |

</details>

It runs one round of each, with no walk and no penetration test: it empties the visited list and seeds it with the
polygon `+0x52` when that is not negative, empties the vertex list¹, calls `0x0022F9B0(part,
placement, placement, polygon)` with the position `+0x00` as the centre and ignores its result², and tail-jumps to `0x0022F250(placement)`³. Its only call site is `0x00380A22` in
`0x003808A0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00232782`-`0x002327A2` |
| ² | `0x002327A8`-`0x002327B1` |
| ³ | `0x002327C3` |

</details>

### The penetration test

The query is built on the caller's stack:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | callback | `0x0022D7E0`, or `0x0022DE60` for the camera |
| `+0x08` | `void*` | part | the collision part |
| `+0x10` | `i16` | cell | the cell being tested |
| `+0x12` | `i16` | listStart | written by `0x0022F830` |
| `+0x14` | `i16` | listCount | written by `0x0022F830` |
| `+0x16` | `u8` | bankMask | the bits under mask `0xF` select the banks |
| `+0x18` | `f32*` | axes | three `f32[4]` rows, the ellipsoid's half-axis vectors |
| `+0x20` | `f32*` | centre | the ellipsoid's centre |
| `+0x28` | `f32*` | push | the summed push, `f32[4]` |
| `+0x30` | `f32` | deepest | deepest penetration, -1.0 at start |
| `+0x34` | `i16` | deepestId | its id, `FFFF` when nothing was hit |
| `+0x36` | `i16` | kind | a word `0x00231690` stores from one of its stack arguments (`0x002316F0`, `0x00231708`); neither callback reads it |
| `+0x38` | `i32` | dynamic | test ids from `0x5000` |
| `+0x3C` | `i32` | bit26Walls | test walls with attribute bit `0x4000000` |

For a direction `n`, the ellipsoid reaches `r(n) = sqrt((n . a0)^2 + (n . a1)^2 + (n . a2)^2)` from
its centre, with `a0`-`a2` the three rows. `0x0022D7E0(query)` walks the list:

- A polygon of any type other than 1 is tested; a type-1 polygon only when its wall-overridden
  attribute word is below `0x80000000` and its bit `0x4000000` is clear or `+0x3C` is set. The test takes the
  distance `d = (centre - v[0]) . n` to the polygon's plane and needs `0 < d < r(n)`.
- `0x0022E7D0` then gives the vector from the polygon to the centre: zero when the centre projects
  inside the face, else from the closest point of the first edge the centre lies outside. When that
  vector is longer than 0.001 and than `d`, its direction replaces `n` and its length `d`. With `d <
  r(n)`, `n * (r(n) - d)` is added to the push.
- A wall record (`0x4000`-`0x4FFF`) is tested when its wall-overridden word is below `0x80000000`
  and its bit `0x4000000` is clear or `+0x3C` is set: `0x00381D90` gives the contact normal and `0x003810B0` the
  distance, and a distance below `r(normal)` adds `normal * (r - distance)`.
- An id from `0x5000`, only with `+0x38` set, names entry `id - 0x5000` of the bound map's
  dynamic shapes (`[0x0209A670] + 0x1A0`, 0x10 bytes each), tested when its dword at `[map + 0x1D8] +
  0xC * index` is non-zero. `0x00230790` builds it as a cylinder shape record with attribute word 1,
  from sizes stored as 4.12 fixed point and a matrix from the map's table at `+0x188`, and it is then
  tested as a wall record.

`0x00230790(record, map, shape)` writes 1 to the record's dwords `+0x00` and `+0x04` and takes the matrix
`[map + 0x188] + 0x40 × signed word +2` of the shape¹. The sizes are the shape's signed words
`+4`, `+6` and `+8`, each as `word × (1 / 4096)`, called a, b and c below². One 16-byte copy
puts four floats at `0x022D91B0`³: a, b, c and, at `0x022D91BC`, a stack dword the function never writes,
times 1 / 4096.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002307C8`-`0x002307E8` |
| ² | `0x002307F2`-`0x00230813` |
| ³ | `0x0023082D` |

</details>

`0x00202C70(record + 0x10, matrix)` fills the record's matrix; its rows at `+0x10`, `+0x20` and `+0x30`, the floats
`+0x10`-`+0x3C`, are then each made `row × (1 / length(row))` and given a w of 0 (the first row through a pointer to
`+0x10`, at its `+0x00`-`+0x0C`), with `0x00861F14` called once for each row on the sum of its squares and with no test
for a zero length¹, and `0x00202D50(record + 0x50, record + 0x10)` fills the second matrix at
`+0x50`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00230836`-`0x0023094A` |
| ² | `0x0023094F`-`0x00230956` |

</details>

Two local matrices set to the identity by `0x00203170(m)`¹ then take the sizes. The first holds a
at `+0x00`, (c + 0.5) / 2 at `+0x14`, b at `+0x28` and (c - 0.5) / 2 at `+0x34`; the second holds 1 / a, 2 / (c +
0.5), 1 / b and -(c - 0.5) / 2 at the same offsets².
`0x00202D70(record + 0x10, record + 0x10, first)` and `0x00202D70(record + 0x50, second, record + 0x50)` end the build³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0023095B`-`0x0023096A` |
| ² | `0x0023096F`-`0x002309E7` |
| ³ | `0x002309F1`, `0x00230A01` |

</details>

Every hit whose depth is strictly greater than `+0x30` becomes the deepest, with its id at `+0x34`.
`0x0022E7D0` answers 0, skipping the polygon, when the centre lies outside the third edge (`v[2]` to
`v[0]`) and the polygon's flag word `+0x1C` has bit `0x400`.

### Big bodies and the neighbouring cells

`0x0022E340(query, point, extent)` floods the cells a big body's box overlaps. The sweep hands it the
centre and, as the box's half-extents, the larger `|x|` and the larger `|z|` of the two horizontal
half-axes. For each of six neighbour points (the point moved by a full cell height in z, or by a
cell width in x and half a cell height in z, matching the staggered columns) it takes the cell, and
skips it when it is outside the grid, already in the visited list `0x02088FE0` or the list is full at
128.

Otherwise it records the cell, builds the cell's rectangle widened by 0.1 on each side¹, and, when the box reaches past that rectangle's near edges in z and x, runs the query
on the cell² and floods on from the neighbour point.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00231E40` |
| ² | `0x0022F830` |

</details>

`0x00231E40(part, out, cell)` writes the rectangle as two points: column `cell % columns` and row `cell / columns`
(signed, `0x00231E4D`) give the corner `x = column * width - originX`, `z = row * height - originZ`, with half a
cell height (`height / 2`, rounded toward 0) added to z in an odd column¹. `out` gets `{x -
0.1, 0, z - 0.1, 1}` and `out + 0x10` gets `{x + width + 0.1, 0, z + height + 0.1, 1}`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00231E91`-`0x00231EAA` |
| ² | `0x00231EB0`-`0x00231F10` |

</details>

### The camera's variant

`0x0022DE60(query)` is the same test as `0x0022D7E0` with three differences: the plane distance may be
as low as -0.001, ids from `0x5000` and the bit `0x4000000` rule are not tested, and its edge contact
`0x0022EAC0` points along the sum of the polygon's normal and, when the edge has a neighbour (the `i16` at
polygon `+0x16` is not negative), the normal of the polygon across that edge, rescaled to the contact's
length. A sphere therefore slides over a crease instead of catching on it; across an open edge the
push follows the polygon's own normal.

`0x00230C10(part, out, start, end, kind, radius)` is the camera's sphere sweep: a ray cast from start
to end (the walker `0x0022F430` with `0x0022CC50`) shortened to its hit, the `0x0022DE60` test with a
sphere of the radius at the end over banks 0-2 (kind `0x13`), two more ray casts offset by the
radius at -30 and +30 degrees about the line when the sphere touches, and a final push back toward the start by the
deepest penetration¹. `0x00230C00` forwards to it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00231355`-`0x00231386` |

</details>

A side hit nearer to its ray's start than the best distance so far (the first ray's hit, else the start-end length)
moves the result onto the start-end line at that hit's projection¹, and the sphere test then
runs again there and gives the depth for the push². `0x00230C10` returns 1 when a ray hit or the
push moved the result, else 0³. The part is tested before the ray
casts⁴ but not before `0x00233050` reads it for the sphere test's cell⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0023119B`-`0x0023123A` |
| ² | `0x0023125B`-`0x00231344` |
| ³ | `0x00230E90`, `0x002311D3`, `0x00231360`, `0x0023138D` |
| ⁴ | `0x00230D95`, `0x002310C8` |
| ⁵ | `0x00230EC8` |

</details>

`0x00231690(part, push, id, axes, centre, kind, dynamic, placement)` runs `0x0022D7E0` on the centre's cell, once for each
selected bank¹, and returns the deepest penetration, with the push and the id written out; kind bit `0x1`
selects banks 0-2, or banks 0-1 with the bit `0x4000000` walls when `dynamic` is set; a placement with a radius above
2.0 adds the flood. `0x003D97E0` ray casts², and on a hit takes the hit's normal³ and moves the
hit point 0.1 along it; on a miss the normal is zero.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022F830` |
| ² | `0x00230B60` |
| ³ | `0x00232160` |

</details>

Without kind bit `0x1` the query takes bank 1 alone (mask 2, `0x002316F8`); `dynamic` goes to the query's `+0x38`
whatever the kind, so ids from `0x5000` are tested whenever it is non-zero¹. The push is reset to `{0,
0, 0, 1}` before the query²; with nothing hit the deepest is -1.0 and the id `0xFFFF`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0023170C` |
| ² | `0x00231730`-`0x00231737` |
| ³ | `0x002316D7`-`0x002316F3`, `0x002317F1`-`0x002317FA` |

</details>

The flood test reads the placement's radii `+0x80` and `+0x84` with no null test¹. The
flood's half-extents are the larger `|x|` and the larger `|z|` of axis rows 0 and 2²; the
visited list is emptied and seeded with the centre's cell when that is not negative³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00231743`-`0x00231767` |
| ² | `0x0023176D`-`0x002317C8` |
| ³ | `0x0023177D`-`0x002317D7` |

</details>

`0x003D97E0(part, hit, normal, aux, start, end, kind)` calls `0x00230B60(part, hit, start, end, kind, 0)`¹ and returns the id it gives. The normal is taken at `start`, not at the hit point², which is where a wall record's contact normal is measured; an id from `0x5000` leaves the normal as
the caller had it. The move is the normal times `0.1 / |normal|`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003D97F8`-`0x003D9829` |
| ² | `0x003D983A` |
| ³ | `0x003D9861`-`0x003D98E6` |

</details>

On a miss (a negative id) the normal is `{0, 0, 0, 1}` and the 16 bytes at `aux` are zeroed¹; a hit leaves `aux` alone. The follow camera's `0x0032CF50` passes kind 4².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003D98F4`-`0x003D9905` |
| ² | `0x0032CF9B` |

</details>

`0x00230B60(part, hit, start, end, kind, w)` answers -1 for a null part or a part whose first qword is null¹. Otherwise it fills a query on its stack with copies of `start` and `end`, the `hit` pointer,
the address of the ray cast `0x0022CC50`, `w`, and `kind` as the word `+0x46` that the ray casts read, runs
`0x0022F430(part, query)`² and answers the query's signed word `+0x42`, the id³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00230B7C`-`0x00230B88` |
| ² | `0x00230B8A`-`0x00230BD8` |
| ³ | `0x00230BDD` |

</details>

The follow camera (`0x0032AEC0`, reached from the mode-1 camera view `0x00259990`, [scripted
camera](../Graphics/scripted-camera.md)) is the caller of all three: `0x0032BCC0`,
`0x0032BEB0` and `0x0032CA70` use `0x00230C00`, `0x0032BCC0` and `0x0032CA70` use `0x00231690`, and `0x0032CF50`
uses `0x003D97E0`. `0x0032BCC0` counts a depth
between 0 and 0.27 as touching.

### Contact with a wall record

`0x00381D90(record, out, p)` maps `p` into the record's unit frame (`+0x50`) and takes the excess
over the unit shape with a 0.999 margin: a sphere's excess is the local point itself when it is
more than 0.999 from the centre, else zero; a cylinder's¹ is the radial part beyond
0.999 and the vertical part beyond `+-0.999`; a box's² is each coordinate's part beyond
`+-0.999`. The excess is mapped back as a direction through `+0x10` and normalised³, so a
point inside the shape gets a zero normal and no push.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00380EB0` |
| ² | `0x00380E00` |
| ³ | `0x00380800` |

</details>

The shape is the record's dword `+0x00`: 0 sphere, 1 cylinder, 2 box¹. Any other value
takes no excess and leaves `out` as the caller passed it, and that is then mapped and normalised like an excess². The map into the frame uses all four floats of `p`, w included³; before the map back the
excess's w is set to 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00381DBB`-`0x00381DEB` |
| ² | `0x00381DCB` |
| ³ | `0x00381DB6` |
| ⁴ | `0x00381E82` |

</details>

`0x00380800(out, in)` takes the length of `in`, `0x00861F14(x^2 + y^2 + z^2)`¹, and writes `out`'s
floats `+0x00`-`+0x08` as `in` times `1 / length`, or as 0 for a length below `1e-6`²³; it copies the w `+0xC` of its input to the output unchanged⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038080A`-`0x0038083A` |
| ² | `0x00908E10` |
| ³ | `0x0038083F`-`0x0038087C` |
| ⁴ | `0x00380881`-`0x00380889` |

</details>

`0x003810B0(record, p)` returns the distance from the shape in world units: the local point scaled by
`(|l| - 1) / |l|` for a sphere outside it, the radial and vertical parts beyond 1 for a cylinder,
and, for a box, the offset from the face the box segment test `0x00381450` finds along the excess
direction. The offset is mapped through `+0x10` as a direction and its length returned.

### Point queries

- `0x00231890(part, p, polygon)` is the height of the polygon's plane under `p`: `v[0].y + ((v[0].x -
  p.x) n.x + (v[0].z - p.z) n.z) / n.y`; with no polygon, or `n.y` at or below 0.001 or NaN, it is `p.y`
 ¹.
  `0x00231820` is the same, written into `p.y`.
- `0x00231900(part, p, typeMask)` is the highest polygon under `p`: of the bank-0 ids of `p`'s cell,
  the polygons with `n.y` above 0.001, a type (attribute bits `0x7`) whose bit value `1 << type` is set in
  `typeMask` (`bt`, `0x002319EB`), and `p` inside them seen from above (`0x002324F0` = -1), the one with the
  highest plane height wins; -1 without a part, a cell or a candidate.
- Without a part means a null grid pointer `[part]`²; an empty list also gives -1³. The
  first candidate is taken whatever its height and a later one only when strictly higher, so of equal heights the
  first in the list wins⁴.
- The id test against `0x4000` is signed⁵: an id of `0x8000` or more is read as a polygon at a
  negative index. The id comes back zero-extended, -1 as `0xFFFF`⁶.
- `0x0026E350(p)` drops `p` onto the highest type-0 polygon of the bound map (`0x00231900(..., 1)`, then
  `0x00231820`) and returns 0, or -1 when there is no such polygon.
- `0x0026E350` also returns -1, leaving `p` as it was, when no map is bound (`[0x0209A670]` null, `0x0026E361`) or the
  map has no collision part (`[0x0209A678]` null, `0x0026E372`); the part it searches is `[0x0209A678]`.
- `0x0026E3C0(part, p)`, reached from the terrain probe `0x003208C0`, drops `p` the same way and then raises a
  probe point from the floor by 1.0 at a time, up to 30 times, until the wall contact test
  `0x00232490` reports no contact; from there a ray cast⁷ down to the floor point replaces
  the height with the first hit.
- `0x0026E3C0` searches the part it is given and tests no bound map. It returns the polygon id that `0x00231900`
  found, zero-extended, not 0, and `0xFFFF` with `p` left as it was when no polygon qualifies⁸.
- The first test is at the floor plus 1.0, `probe.y = h + 1.0` with `h` the floor height `0x00231890` returns,
  which `0x0026E3C0` stores in `p.y`⁹, through `0x00232490(part, probe, 1)`
 ¹⁰. Each later test raises it again, `probe.y += 1.0` (`addss xmm2, xmm6`, `0x0026E460`).
- When all 30 raised points report contact (`cmp ebx, 0x1e`, `0x0026E483`), `0x0026E3C0` returns with `p.y` at the floor
  height and casts no ray. The ray is `0x00230B60(part, hit, probe, floor point, 0xFFFF, 0)`; with `r >= 0` for its
  result `r` it sets `p.y` to the hit's y¹¹, so a miss,
  `r < 0`, also keeps the floor height.
- `0x00232160(part, out, id, p)` is the normal of a hit: a polygon's 16 bytes (normal and attribute
  word), a wall record's contact normal at `p`¹²; an id from `0x5000` leaves `out`
  alone. `0x00231F20` copies a polygon's 16 bytes the same way; `0x002FB560` uses it to tilt a model to
  the floor.
- The id tests in `0x00232160` are signed 16-bit¹³: `0x4000`-`0x4FFF` tail-jumps to
  `0x00381D90(wallRecords + (id - 0x4000) * 0x90, out, p)`¹⁴, and an id below `0x4000`,
  `0x8000`-`0xFFFF` included as negative values, copies the 16 bytes of polygon `id`¹⁵.
- `0x0022F050(part, polygon, p, out)` gives `p`'s barycentric weights in the polygon, seen from above:
  the areas of the three sub-triangles `p` forms with each edge, over their sum. The marker search
  `0x00231A90` uses them to blend the vertex colour bytes (times 1/128) of the type-2 polygon under a
  body into the placement's `+0x30`-`+0x3C`, or copies `0x0209A3A0` there when there is no such polygon.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00231899`, `0x002318C0` |
| ² | `0x00231926` |
| ³ | `0x00231978` |
| ⁴ | `0x00231A14`-`0x00231A1E` |
| ⁵ | `0x002319C9` |
| ⁶ | `0x00231A36` |
| ⁷ | `0x00230B60` |
| ⁸ | `0x0026E3EB`, `0x0026E490`, `0x0026E4F4` |
| ⁹ | `0x0026E40E`-`0x0026E41E` |
| ¹⁰ | `0x0026E460`-`0x0026E478` |
| ¹¹ | `0x0026E4B8`-`0x0026E4DA`, `0x0026E4DF`-`0x0026E4ED` |
| ¹² | `0x00381D90` |
| ¹³ | `0x0023216B`, `0x00232176` |
| ¹⁴ | `0x0023217C`-`0x00232193` |
| ¹⁵ | `0x00232198`-`0x002321BE` |

</details>

- `0x0022F050` does not test the sum it divides by¹. For a polygon without area seen from above
  and a point on its line, the weights are not numbers.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022F1FE`-`0x0022F210` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `f32[4]` | position | committed by the sweep |
| `+0x10` | `f32` | dirX | the footprint x axis is `(-dirX, 0, dirZ)` |
| `+0x18` | `f32` | dirZ | the pair's second part |
| `+0x40` | `f32[4]` | push | push of this move, normalised by `0x00380C40` |
| `+0x50` | `u16` | kind | the kind `0x00230A40` tests, read as a zero-extended word (`0x0022FB1F`, `0x00232EAE`, `0x002331B5`); `0xFFFF` at set-up (`0x00380B97`) |
| `+0x52` | `i16` | polygon | polygon under the body |
| `+0x60` | `u32` | flags | bit `0x1` flier, bit `0x10` pushed this move |
| `+0x6C` | `f32` | height | a flier's ellipsoid |
| `+0x7C` | `f32` | groundHeight | plane height under the body |
| `+0x80` | `f32` | radiusA | stepped radius, the footprint's x |
| `+0x84` | `f32` | radiusB | stepped radius, the footprint's z |

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x02088FE0` | `i32[128]` | visited | cells (flood) or polygons (walk) already seen |
| `0x020891E0` | `i32` | visitedCount | entries in `visited` |
| `0x020891F0` | `void*[16]` | contactVertices | vertices met by the edge push-out |
| `0x020891E4` | `i32` | contactCount | entries in `contactVertices` |
| `0x02089280` | `f32[16]` | footprintFrame | the frame scaled by the radii |
| `0x020892C0` | `f32[16]` | footprintInverse | its inverse |
| `0x00908DE8` | `i32[3]` | nextVertex | `{1, 2, 0}` |
| `0x00D22740` | `f32[4]` | up | `{0, 1, 0, 1}`, w cleared on use |

</details>

## Operations

Per move of a body: the frame is built, the move is cut into sub-steps of 0.8 of the smaller
radius, and each sub-step is pushed out of walls, walked across the polygons it enters, kept off
closed edges and vertices, and committed only when its centre ends on a polygon. Then the ground
height is applied and the cell attributes refreshed. Per camera update: a sphere sweep, a
penetration query and a nudged ray cast on the same mesh.

## State

<details>
<summary>Show the state it keeps</summary>

The body's placement (position, polygon, push vector and flags); the shared scratch of the sweep:
the visited list, the vertex list and the two footprint matrices, rebuilt on every call and shared
by every body.

</details>

## Modding notes

- A sub-step is either committed whole or dropped; a body pressed into a corner keeps its last
  committed position rather than creeping in by a fraction.
- The sub-step is 0.8 of the smaller radius, or for a flier 0.8 of the smaller of that radius and half its height
  `+0x6C`, so a body with a tiny radius takes many sub-steps per move. A radius below 0.01 is treated as 0.01 by the
  frame only: the sub-step uses the radius as it is, and with a radius of 0 the sweep never ends.
- Bodies with a radius above 2.0 take one penetration round per sub-step instead of four but test
  every cell their box overlaps, up to 128 cells.
- A wall's push only acts on a point outside the shape: a body whose centre is already inside a
  wall record gets a zero normal and is not pushed out.
- The visited and vertex lists and the two matrices are globals; running the sweep for two bodies at once corrupts
  both, and running it from a hook inside a sweep corrupts the interrupted one, which goes on with the other body's
  matrices and lists.

## Related

- [Doors, gates and map changes](../World-Areas-And-Travel/doors-gates-and-map-changes.md): the
  attribute word, the override table, the kind test `0x00230A40` and the cell attributes.
- [Geometry primitives](geometry-primitives.md): the shape record, the unit primitives and the
  ray cast.
- [Movement bodies and separation](movement-bodies-and-separation.md): the body, its placement and
  the radius stepping.
- [Movement step](heading-speed-to-position-delta.md): the solver that hands the move in.
- [Scripted camera](../Graphics/scripted-camera.md): the camera records and the
  mode-1 view.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 15 calls with 5 other topics</summary>

**Sound and music** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00202C70`](../Graphics/skeleton-entries-and-bones.md) (on skeleton entries and bones) | is called by | [`0x00362850`](../Sound-And-Music/spatial-sound.md) (on spatial sound) |

**Gameplay** (explained on [battle locomotion](battle-locomotion.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00203170`](../Graphics/legacy-ps2-gs-layer.md) (on legacy ps2 gs layer) | is called by | [`0x00339630`](../Battle-Actions/action-phases.md) (on action phases) |

**Scripts and script commands**

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00203170`](../Graphics/legacy-ps2-gs-layer.md) (on legacy ps2 gs layer) | is called by | [`0x00356160`](../Graphics/legacy-ps2-gs-layer.md) (on legacy ps2 gs layer) |

**Menus and HUD** (explained on [text drawing](../Menus-And-HUD/text-drawing.md), [menu lists](../Menus-And-HUD/menu-lists.md), [ui typed lists](../Game-Files-And-Data-Tables/ui-typed-lists.md), [hud](../Menus-And-HUD/hud.md), [map screens](../Menus-And-HUD/map-screens.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00202C70`](../Graphics/skeleton-entries-and-bones.md) (on skeleton entries and bones) | is called by | [`0x002AF960`](../Menus-And-HUD/text-drawing.md) (on text drawing)<br>[`0x002D2600`](../Menus-And-HUD/menu-lists.md) (on menu lists)<br>[`0x002D28E0`](../Menus-And-HUD/text-drawing.md) (on text drawing)<br>[`0x003F26F0`](../Menus-And-HUD/hud.md) (on hud)<br>[`0x003F2A70`](../Menus-And-HUD/hud.md) (on hud) |
| [`0x00203170`](../Graphics/legacy-ps2-gs-layer.md) (on legacy ps2 gs layer) | is called by | [`0x00247AE0`](../Menus-And-HUD/widgets.md) (on widgets)<br>[`0x002D2600`](../Menus-And-HUD/menu-lists.md) (on menu lists)<br>[`0x002D28E0`](../Menus-And-HUD/text-drawing.md) (on text drawing)<br>[`0x00368010`](../Menus-And-HUD/menu-lists.md) (on menu lists)<br>[`0x003C5500`](../Menus-And-HUD/map-screens.md) (on map screens)<br>[`0x003F26F0`](../Menus-And-HUD/hud.md) (on hud)<br>[`0x003F2A70`](../Menus-And-HUD/hud.md) (on hud) |

</details>

---

[← Facing and steering](facing-and-steering.md) | [Movement bodies and separation →](movement-bodies-and-separation.md)
