[Home](../../README.md) / [Movement and pathfinding](README.md) / Navigation mesh and pathfinding

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Navigation mesh and pathfinding: the mesh in the map pack, finding a region, the route search and its waypoints, the doors a script opens, and the obstacle grid | system | Movement and pathfinding | Collision, bodies and pathfinding | How a battle unit finds its way across an area: the navigation dataset in slot four of the map pack and its layout, the grid lookup that says which region a point is in, the per-unit path record with its two caches, the region search with its integer portal costs and the waypoints laid on portals with clearance, the per-class portal test and the script verb that opens and closes doors, the per-frame step that follows the route, and the coarse obstacle grid refilled every tick from actors, trailer records and registry entries, with the query that reads it. | 0x00384160, 0x00391A30, 0x00391D90, 0x00391710, 0x00468A70, 0x00468580, 0x00336E40, 0x00336210, 0x00336AE0, 0x00383840, 0x00383C80, 0x00383A20, 0x00383740, 0x00383F10, 0x00384130, 0x00382D10, 0x00383A30, 0x00382FF0, 0x00383620, 0x00383850, 0x0026E300, 0x00382EA0, 0x003842E0, 0x003792E0, 0x003278D0, 0x003839C0, 0x003839F0, 0x00383670, 0x00383C90, 0x00325BB0, 0x0030A130, 0x00392740, 0x00392200, 0x003912E0, 0x00391410, 0x00336CE0 |

## What the player sees

A monster chasing you around a pillar, a party member catching up through a doorway, an enemy giving up on a target it
cannot reach: all of it runs on a flat mesh of regions the area carries, joined by portals. A unit searches for a
route once, keeps it while it still leads to the goal, remembers the last two pairs of start and goal region without a
route so it does not search for them again, and walks from portal to portal, aiming each waypoint afresh as it goes
and cutting corners it no longer needs.

Some portals are doors a zone script opens and closes, per kind of mover, so a gate can be closed
to monsters and open to the party. Height plays no part in any of it: the mesh is flat, and a
unit standing on a ledge above its goal is as close as one beside it.

## How it works

### The dataset

The mesh is slot four of the area's map pack ([map pack](../World-Areas-And-Travel/mpk-map-pack.md)).
Area setup hands the copied section to `0x00384160` (`0x003781A6`, in `0x00378120`), which stores its
address at `0x02AEDFB0` and rebases the offsets in place: the six header offsets `+0x0C` to `+0x20`,
the trailer offset `+0x28`, and the grid's own two at `+8` and `+0xC`. `0x00383840` returns the
pointer, `0x00383C80` whether it is set, `0x00383A20` clears it, and `0x00383740` returns the grid's
rectangle as four floats.

The teardown `0x00378230` calls `0x00384160` once more with 0¹: a null section returns at once², storing nothing, and leaves `0x02AEDFB0` as it was. `0x00383740` writes its four floats through its four
pointers and returns 1; with no dataset loaded it writes nothing and returns 0³. Both its callers test
that result: the obstacle grid's build `0x003924B0`⁴ and the call at `0x002343B5`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003782C0`, `0x003782C9` |
| ² | `0x00384167` |
| ³ | `0x0038376B` |
| ⁴ | `0x003924E9` |
| ⁵ | `0x002343C9` |

</details>

Struct NavDataset base=section:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` |  | value 1 |
| `+0x04` | `u16` | vertexCount |  |
| `+0x06` | `u16` | triangleCount (the whole-mesh test's bound) |  |
| `+0x08` | `u16` | portalCount |  |
| `+0x0A` | `u16` | regionCount, at most 128 (the search's arrays) |  |
| `+0x0C` | `off` | vertices | 8 B each: f32 x, f32 z |
| `+0x10` | `off` | triangles | 8 B each: u16 vertex[3], u16 region |
| `+0x14` | `off` | portals | 8 B each: u16 vertexA, u16 vertexB, u8 gated (+4), u8 mapId (+5), u8 classMask (+6) |
| `+0x18` | `off` | regions | `0x22` B each: +2 u16 triangleCount, `+0x14` u16 triangleIndex[] |
| `+0x1C` | `off` | adjacency | regionCount x regionCount u16: the portal index from i to j, 0 = no portal |
| `+0x20` | `off` | grid | u8 cellW, u8 cellH, u8 cols, u8 rows, i16 originX, i16 originZ, +8 off cellTable (u16 per cell), `+0xC` off listPool |
| `+0x24` | `u32` |  | trailer record count (at most 32 used) |
| `+0x28` | `off` | trailer records | `0x20` B each: u16 kind (0 circle, 1 ellipse, others skipped), f32 x +4, f32 z +8, f32 radius `+0xC`, f32 radius2 `+0x10`, f32 `+0x14` (kind 1; read by the segment query only) |

Portal index 0 means no portal, so the adjacency entries are 1-based and record 0 is padding. Across the 461 shipped
sections every triangle names a region that lists it back, the adjacency matrix has an empty diagonal, and the largest
region count is exactly 128. The matrix is symmetric in which pairs are joined, but 317 pairs in 15 maps name a
different portal record in each direction over the same edge.

In 311 of them neither record has a gate, with the masks `0x00` and `0x08` in 305, `0x00` and `0x2F` in 5 and `0x2B`
and `0x2F` in 1. In the other 6 a mask `0x00` stands against a gated `0x08`. So such an edge is open to some classes
one way only, and with a gate it depends on the gate's state. Everything is XZ: the two entry points that take world
positions¹ drop y.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00383620`, `0x00384130` |

</details>

### Which region a point is in

`0x00383F10(xz)` returns `0xFF` when either coordinate is NaN (`_fdclass` on the float) or the point
lies outside the grid's rectangle; both edges of the rectangle are admitted (`<=` on both upper bounds, a `ja` against `origin +
count * size`). The cell `(z - originZ) / cellH * cols + (x - originX) / cellW` (signed truncating
divides) indexes the cell table with no bound check; `0xFFFF` is an empty cell, anything else an
offset into the list pool, where a `0xFF`-terminated list of region ids waits.

Each listed region's
triangles are tried in turn with `0x00382D10`, and the first region with a containing triangle wins.

`0x00382D10(triangle, xz)` walks the three edges through the index table `{0, 1, 2, 0}` at
`0x00D112B0`, takes the cross product of each edge with the vector from the edge's start to the
point, keeps the first non-zero cross as the reference sign, and answers 0 as soon as a later
cross has the opposite sign. A zero cross is tolerated, so a point on a shared edge belongs to
whichever region the cell lists first. `0x00383A30(xz, region)` asks the narrower question without
the grid: it scans every triangle of the mesh for ones of that region and runs the same test;
region `0xFF` is never inside.

A point exactly on the upper x edge takes column `cols`, which is the next row's first cell, and on
the upper z edge reads past the table; a cell size of 0 divides by zero. Nothing checks either.

### The path record

Each battle unit carries one at `+0x200` (`0x490` bytes):

Struct NavPath base=unit+`0x200`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i32` |  | region the mover was last placed in (written by the same-region exit, the full search and each step of `0x00383670`, at `0x00383700`) |
| `+0x04` | `i32` |  | start region of the route held, `0xFF` = no route held |
| `+0x08` | `i32` |  | goal region of the route held, `0xFF` = no route held |
| `+0x0C` | `u8[2]` |  | the last (start, goal) pair that had no route |
| `+0x0E` | `u8[2]` |  | the one before that |
| `+0x10` | `u8[128]` |  | next[region]: the region to enter after this one; `0xFF` ends the chain |
| `+0x90` | `f32[128][2]` |  | waypoint[region]: the x, z to walk to while in this region |

`0x003839F0` fills `next[]` with `0xFF`; `0x003839C0` fills the two no-route pairs with `0xFFFF`.

### The search

`0x00382FF0(startXZ, goalXZ, path, moverClass, radius)`, reached only through `0x00383620`, which
repacks two world positions:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | both points are located; a start off the mesh returns -2, a goal off the mesh -3; |   |
| 2 | same region: `+0` = start, the region's waypoint is the goal itself, its `next` is `0xFF`; return 0; |   |
| 3 | known dead end: when `(start, goal)` equals either remembered pair, return -1 without searching; |   |
| 4 | route still good: follow `next[]` from the start region, stopping at `0xFF`, a self-loop or an id past the region count (a longer cycle is not caught; the search's own writes, a predecessor tree, never make one); when the chain reaches the goal region the goal's `next` becomes `0xFF` and its waypoint is refreshed, and `+0` is left alone; return 0; | `0x00383104`, `0x0038310D` |
| 5 | otherwise Dijkstra over regions in the plain quadratic form: integer distances start at `0x7FFFFFFF`, the start region at 0 with the start point as its entry point; |   |
| 6 | each round settles the current region, stops if it is the goal, and relaxes every unsettled region through the cost function below; a strict improvement records the predecessor, the new entry point (the closest point on the portal) and the distance walked to it. The next current region is the unsettled one with the least distance, ties to the lowest index; the search ends when no unsettled region is reachable; |   |
| 7 | the waypoints are laid walking back from the last region settled, carrying a target that starts as the goal. For each step from `pred` to `cur` with the portal's ends `A` and `B`: `c` is the point of `AB` closest to the target at distance `d1`, `e` the entry point recorded on the portal, reached after `d2`; the waypoint is `c + (e - c) * d1 / (d1 + d2)`, the midpoint when both are 0; | `0x00382EA0` |
| 8 | then the clearance rule: a portal shorter than `2 * radius` gives its midpoint, and a waypoint within `radius` of an end is pushed to `radius` from that end toward the other. `waypoint[pred]` = the point, `next[pred]` = `cur`, and the point becomes the next target; | `0x003842E0` |
| 9 | `+0` = start and `waypoint[goal]` = the goal. When the last region settled was the goal, `next[goal]` = `0xFF` and 0 is returned; otherwise the pair is pushed onto the two-deep memory, the held route marked empty, and -1 returned. |   |

An unreachable goal costs one full search, then nothing until the pair changes or the memory is
wiped. A unit chasing a target that moves about inside one region never searches twice.

### What a portal costs, and who may cross it

`0x00383850(from, to, goal, entryPoint, goalPoint, outPoint, moverClass, outDistance)`: an adjacency
entry of 0 costs `0x7FFFFFFF`. Otherwise the portal is tested for the mover class:

- an ungated portal (byte `+4` = `0xFF`), or one whose map id `0x0026E300` answers 0 for, is open when
  bit value `1 << moverClass` of its class mask `+6` is set¹; a closed portal costs
  `0x7FFFFFFF` like a missing one²;
- a gated portal asks `0x0026E300(mapId, moverClass)` (via `0x0032A780` at `0x003838D8`, class in `edx`): the class
  indexes the six-entry table at
  `0x00915760` (`{23, 25, 26, 27, -1, 24}`) for a bit; a negative entry returns -1 (closed); with the
  override table `0x0209A3E0` (two dwords per map id) holding that bit in its first dword the answer is
  1 (open) or, with the bit also in the second dword, 2 (closed); otherwise 0 falls back to the
  authored mask.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003838B4`-`0x003838C9` |
| ² | `0x0038389A`, `0x003838E6` |

</details>

An open portal costs `trunc(100 * (d + g))`, where `d` is the distance from the entry point to the
portal segment (`0x00382EA0`, which also returns the closest point) and `g` is the distance from that
closest point on to the goal when `to` is the goal region, else 0; `outDistance` receives `d`
alone, before the goal leg is added. Distances are centimetre-grained integers measured portal to
portal; only the last hop sees the goal, and the recorded entry distance never includes it.

In the shipped data 51,248 portals are ungated and 926 gated under 30 map ids; the class masks are `0x2F` (classes 0,
1, 2, 3 and 5, 32,467 portals), `0x08` (class 3 only, 19,374), `0x00` (324), `0x0C` (8) and `0x2B` (1): a walkable
core and a wider skirt only class-3 movers may enter.

### The two geometry leaves

`0x00382EA0(A, B, P, out)` is the distance from `P` to the segment `AB` in XZ: the far end when `P`
projects beyond it, the near end when it projects before it, else the foot of the perpendicular,
with the distance `|cross| / |AB|`; `out`, when given, receives the closest point. `0x003842E0(A, B,
out, r)`: `A` when `A` equals `B`; the midpoint when `AB` is shorter than `2r`; otherwise `A + r *
(sin a, cos a)` with `a = atan2(dx, dz)`, the point `r` from `A` toward `B`. Its only two callers are
the clearance steps of the search and the follower.

### The doors a script opens

The mover class is the unit's byte `+0x1F4` ([battle unit fields](../Characters-And-Objects/battle-unit-fields.md)).

The script verb `setmapidfloor(mapId, kind, on)` ends in `0x003792E0(mapId, kind, on)`¹, which switches on `kind` through six real arms (jump tables `0x003793D8` and `0x00379400`):
0 → bit `0x800000`, 1 → `0x2000000`, 2 → `0x4000000`, 3 → `0x8000000`, 7 → `0x1000000`, 9 → `0x1000`. The first
five are the class table's bits for classes 0, 1, 2, 3 and 5. `0x1000` is in no class entry, and the portal test
`0x0026E300` asks only for `1 << table[class]`², so a kind-9 override opens or closes no
portal.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0034385C`, `0x00343EB7`, `0x003441F2` |
| ² | `0x0026E30E`-`0x0026E330` |

</details>

`on` non-zero stores the override with the bit clear (open, `0x0026E880(mapId, on == 0, n, 1)`, a field one bit
wide at bit position n, 23 for `0x800000`, `0x0037930D`-`0x00379317`), `on` = 0 stores it set (closed), and a
negative `on` removes the override (`0x0026E850(mapId, n, 1)`).

The `us` scripts call `setmapidfloor` 84,066 times, 82,447 in the story scripts and 1,619 in the
developer events (each other language tree the same, the developer menus never), every call with a
literal kind (2: 28,510; 3: 26,951; 0: 8,706; 1: 8,699; 7: 7,223; 9: 2,091; 4: 1,886); kind 4 reaches
the bare return and does nothing. `resetmapidfloor_109` (184 `us` calls) also ends in `0x003792E0`, at
`0x003441F2`, and `setmapidfloor_101` has no caller. `resetmapidfloor` (22,552 `us` calls) takes only
a map id and ends in `0x003791D0`.

Every override change ends in `0x003278D0` (seven sites in the setters), which, for each live
battle-unit slot (byte `+0` bit `0x10`; the slot count re-read every iteration), wipes the no-route
memory and the `next[]` chain of the unit's path record. Opening or closing a door invalidates
every unit's cached route and every remembered dead end at once.

### One step of following the route

`0x00383670(position, _, outPoint, path, radius)` starts from the region the mover was last placed in
and advances along `next[]` while the mover's point is already inside the next region¹, so a corner cut skips the waypoint no longer needed.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00383A30` |

</details>

`0x00383C90(path, region, position, radius)` then re-aims the current region's waypoint: on the portal to the next region it
takes the closest point to the mover (`d1`) and the closest point to the following waypoint (`d2`),
divides them as the search does, and applies the same clearance rule. The region is stored back,
and the output is that waypoint with the mover's own y. In the goal region nothing is re-aimed and
the waypoint is the goal.

`0x00383C90` returns before reading a portal when no dataset is loaded or `next[region]` is `0xFF`¹. Otherwise the portal is the adjacency entry from the region to `next[region]`; `c1` and `c2` are its
closest points to the mover and to `waypoint[next]`², and the point is
`c1 + (c2 - c1) * d1 / (d1 + d2)`, half way when both are 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00383CC2`, `0x00383CE0` |
| ² | `0x00383D7B`, `0x00383D9B` |
| ³ | `0x00383DBA` |

</details>

A portal shorter than `2 * radius` then gives its midpoint; otherwise a point within `radius` of the portal's
first end is pushed `radius` off that end toward the other¹, and failing that one within `radius` of
the second end is pushed off it. The point is stored to `waypoint[region]`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003842E0` |
| ² | `0x00383ED6` |

</details>

The caller is the unit's navigation step `0x00325BB0(unit)` ([battle locomotion](battle-locomotion.md)),
run from four combat sites¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002FDBE9`, `0x002FDD69`, `0x00304D5B`, `0x00308341` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | when `0x00325D90(unit)` is 0 it runs `0x0033C9B0` on the locomotion block `+0x80` and returns true; |   |
| 2 | it clears unit flag bit `0x40000` and searches, `0x00383620(unit + 0xD0, unit + 0x100, unit + 0x200, class, r)`, from the start point at `+0xD0` to the goal at `+0x100` into the path record at `+0x200`, with the class byte `+0x1F4` and `r = 1.414 * 0x0030A130(unit)`: the larger of the actor's two collision radii times the `f32` at `0x00D10818`, `0x3FB4FDF4` = 1.4140000343, a decimal literal 0.015 percent below root two; | `0x00265090` |
| 3 | a non-zero search result passes the unit's stats record pointer `+0x698` to the empty function `0x0016D6A0`, which only returns, and returns false; | `0x00325C2B`-`0x00325C3C` |
| 4 | otherwise `0x00383670(unit + 0xE0, unit + 0x100, unit + 0xF0, unit + 0x200, r)` reads the mover position from `+0xE0` and writes the next waypoint to `+0xF0`; the step flag word `+0x1F0` takes bit `0x1` and bit `0x2` from the order record's (`[+0x708]`) word `+4` (`0x200`, `0x100`), bit `0x8` from unit flag bit `0x800000`, and bit `0x10` when the action id `+0x714` is below `0x21F` and not `0x96`; |   |
| 5 | the solver `0x00336CE0(block, block)` runs; bit `0x400` of the flag word zeroes `+0x158` and runs `0x00313500`; bit `0x80` zeroes `+0x158`, clears itself and places the unit at the point `+0x140` with the facing `+0x160` (`0x003003F0(unit, unit + 0x140, [unit + 0x160], 0, 0)`); the step then returns true. In step 4 a null order record `+0x708` leaves bits `0x1` and `0x2` clear. | `0x00325D61`-`0x00325D72`<br>`0x00325C7C`, `0x00325CA3` |

`0x00313500(unit)` calls `0x003299B0(unit, 0x2002, 0)` and `0x002EACD0(unit dword +0x08, 1, unit + 0x08, 0x83)`, then ORs
`0x40` into the unit's dword `+0x04`, `0x2000100` into its dword `+0x00` and `0x1000000` into its qword `+0x00`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00313506`-`0x00313537` |

</details>

### The obstacle grid

Beside the mesh the area keeps a coarse grid, built once per area (`0x003924B0`, in one block named
`MapGrid` from `0x00384580`), with `cols` at
`0x02AEE060`, `rows` at `0x02AEE064`, origin floats at `0x02AEE070`/`0x02AEE078`, the cell size at
`0x02AEE090`, a record of `0x02AEE0B8` = `0x24` bytes per cell at `[0x02AEE0A0]`, an occupancy byte per
cell at `[0x02AEE0A8]` and a mask scratch at `[0x02AEE0B0]`. Each record is a bitset of 288 obstacle
ids.

`0x00384580(size, name, third, flags)` calls `0x0036C1D0(4, flags)` and `0x0036C1A0(6)`, takes the block from
`0x0036A190(size)`, labels a block that is not null with `0x0036C660(block, name, third)`, calls `0x0036C110()` and
`0x0036C140()` and answers the block¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00384594`-`0x003845DA` |

</details>

`0x003924B0`, run by the area initialisation `0x002342F0`¹, takes the grid's extent from `0x00383740`. That
returns four floats: the low x and z from the dataset's words `+4` and `+6`, and the high x and z, the low value
plus the product of bytes `+0` and `+2` (x) or `+1` and `+3` (z). The build stores them as two three-float corners, low at `0x02AEE070` and high at
`0x02AEE080`. The middle float of each corner is copied from a stack dword that neither function writes
(`[rsp + 0x24]`, `[rsp + 0x34]`). The queries read only the low x and z:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0023441E` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02AEE074` | `f32` | 0 (zero-filled tail of `.data`) | the low corner's middle float: the stack dword at `[rsp + 0x24]`, which nothing in the build sets | `0x003924B0` (`0x003925DB`); `0x00392710`, 0 with the `0x460`-byte clear from `0x02AEE060` (`0x00392727`, `0x00392738`) | no RIP-relative, image-base-relative or address-forming reference reads it: the corner's readers (`0x00391410`, `0x00391710`, `0x00391A30`, `0x00391D90`, `0x00392200`) load `0x02AEE070` and `0x02AEE078` four bytes at a time, and the one address formed over it is the clear's base |
| `0x02AEE080` | `f32` | 0 (zero-filled tail of `.data`) | the grid's high x, from `0x00383740`'s third output | `0x003924B0` (`0x003925B1`); `0x00392710`, 0 with the `0x460`-byte clear from `0x02AEE060` (`0x00392727`, `0x00392738`) | as for `0x02AEE074`; the build uses the value in a register for the column count (`0x00392565`) |
| `0x02AEE084` | `f32` | 0 (zero-filled tail of `.data`) | the high corner's middle float: the stack dword at `[rsp + 0x34]`, which nothing in the build sets | `0x003924B0` (`0x003925F4`); `0x00392710`, 0 with the `0x460`-byte clear from `0x02AEE060` (`0x00392727`, `0x00392738`) | as for `0x02AEE074` |
| `0x02AEE088` | `f32` | 0 (zero-filled tail of `.data`) | the grid's high z, from `0x00383740`'s fourth output | `0x003924B0` (`0x003925C1`); `0x00392710`, 0 with the `0x460`-byte clear from `0x02AEE060` (`0x00392727`, `0x00392738`) | as for `0x02AEE074`; the build uses the value in a register for the row count (`0x00392579`) |

`0x003924B0` stores the record size `0x02AEE0B8` = `0x24`¹ and builds nothing when
`0x00383740(&lowX, &lowZ, &highX, &highZ)` answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003924CB` |
| ² | `0x003924D5`-`0x003924EB` |

</details>

Otherwise, with `w` = high x - low x and `d` = high z - low z, it aims at `N = (0x2800 - 0x24) / 0x25`, 275 cells¹: a first size `s = 0x00861F14(w * d / N)`, `0x00861F14` being the C runtime `sqrtf` (through
`0x008C2BB8`, `0x00392587`), with the two corners above stored in between²,
then the cell size `0x02AEE090` = `0x00861F86(max(w / (int)(w / s), d / (int)(d / s))) + 1.0`, `0x00861F86` being the C
runtime `floorf` (through `0x008C2BF0`) and 1.0 the float at `0x01CEBBA8`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003924F9`-`0x00392546` |
| ² | `0x02AEE070`, `0x02AEE078`, `0x00392590`-`0x003925F4` |
| ³ | `0x0039258C`-`0x00392627` |

</details>

It then takes `cols` `0x02AEE060` = `(int)((cell - 1.0 + w) / cell)` and `rows` `0x02AEE064` =
`(int)((cell - 1.0 + d) / cell)`¹, takes `rows * cols * 0x25 + 0x24` bytes as `MapGrid` with
`0x00384580(size, 0x00D112D8, 0, 0xE)`², keeps the block at `0x02AEE0A0`³ and zeroes it
with `0x00861EC0(block, 0, size)`⁴. The occupancy bytes `0x02AEE0A8` start after the `rows * cols` records and
the mask scratch `0x02AEE0B0` after the `rows * cols` bytes⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0039262F`-`0x0039265D` |
| ² | `0x00392614`-`0x0039266A` |
| ³ | `0x00392677` |
| ⁴ | `0x0039267E` |
| ⁵ | `0x00392683`-`0x003926F3` |

</details>

`0x00392740` refills it every field frame (`0x00234849` in `0x00234590`): it zeroes the count `0x02AEE0BC`,
every record, every occupancy byte and the 128-slot actor list at `0x02AEE0C0`, then assigns ids:

| Ids | Obstacles | Position and radius |
|---|---|---|
| 0-127 | the actors of the actor manager's three slot groups (`0x00263FF0`, `0x00263C50(g, 3)`, `0x00263B50(g, 3)`, `0x00358940`), while the count is below 128; each is stored at `list[id]` | `0x002646C0` position; the larger of `0x00265090`'s two radii |
| 128-159 | the dataset's trailer records, kinds 0 and 1 only (other kinds consume an id and mark nothing; the registry base 160 is fixed) | floats `+4`, `+8`; `+0xC`, or the larger of `+0xC` and `+0x10` for kind 1 |
| 160-287 | a registry's active entries (`0x0032A6B0` count, `0x0032A6C0` active, `0x0032A6E0` position and radii), at most 128 | the entry's position; the larger of its two radii |

`0x0032A6C0(index)` answers the first dword of the 12-byte entry `index`, the index taken as a signed dword, in the
array at qword `+0x1D8` of the object `[0x0209A670]`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032A6C0`-`0x0032A6D8` |

</details>

`0x00392200(id, x, z, r)` takes the cells under the square `[x - r, x + r] x [z - r, z + r]`, clamped to
the grid, tests each cell's rectangle against the circle¹, and for a hit sets bit value
`1 << (id & 7)` in byte `id >> 3` of the cell's record² and increments the cell's
occupancy byte (`0x0039242B`, a `u8`,
which wraps at 256). The id space is exactly the record: 128 + 32 + 128 = 288 = 0x24 × 8. The
registry count is read twice, and only a count that changed between the reads could reach id 288,
which would land in the next cell's record.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004690B0` |
| ² | `0x003923E3`-`0x00392412` |

</details>

`0x003912E0(x0, z0, x1, z1)` clears the mask scratch and ORs into it the records of every occupied
cell in the index rectangle, each index clamped piecewise, `i < 0 ? 0 : min(i, count - 1)`.
It clears `[0x02AEE0B8]` bytes¹; the x indexes clamp to `cols - 1` with `cols` `0x02AEE060` and the z
indexes to `rows - 1` with `rows` `0x02AEE064`², a rectangle whose low index exceeds its high
one after clamping ORs nothing (`z0 > z1` or `x0 > x1`, `0x00391363`-`0x00391376`), and it returns the mask scratch's
address `[0x02AEE0B0]`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0039130E` |
| ² | `0x00391313`-`0x00391360` |
| ³ | `0x003913E8` |

</details>

For each cell `c = z × cols + x` of the rectangle whose byte at `[0x02AEE0A8] + c` is non-zero it ORs
`scratch[k] |= [0x02AEE0A0][c × n + k]` for `k < n`, `n = [0x02AEE0B8]`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00391380`-`0x003913D1` |

</details>

`0x00391410(p1, p2, r)`, the segment query, returns 0 at once when no dataset is loaded (`0x00383840`
null). Otherwise it builds the rectangle from the two points widened by `r`, flattens both points
to y = 0, computes `0x003A1920(p1, p2)` and discards the result, then walks mask bits 128 to 287
(from byte `+0x10`).

Bits 128-159 test the segment against the trailer record of that index as a circle of radius `+0xC` (kind 0,
`0x00468D50`) or an ellipse of radii `+0xC` and `+0x10` turned by the angle `+0x14` in radians (kind 1, `0x00468E50`
through `0x00468580`, handed the five dwords `+4` to `+0x14`), bits 160-287 against the registry entry's shape¹; the first hit
returns 1, else 0. Actor ids 0-127 are never tested here; `0x00391710` is the query that walks the
listed actors.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00468E50` |

</details>

Both shape tests take a segment record (start `+0x00`, end `+0x10`, half-width float `+0x20`) and the shape.
`0x00468D50(segment, circle)`, for a segment whose ends are equal in x and in z, takes `dx`, `dy` and `dz` from the
start to the circle's first three floats¹. For any other segment it takes the closest point,
`0x004691A0(&point, segment, segment + 0x10, circle)`, answers 0 when that point equals the start in x and in z, and
takes them from the point².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00468D6B`-`0x00468DB8` |
| ² | `0x00468DBD`-`0x00468E24` |

</details>

`0x004691A0(out, A, B, P)` writes the point of the segment from `A` to `B` closest to `P`, all three axes counted: with
`t = ((A - P) . (A - B)) / |A - B|^2`, it copies the 16 bytes of `A` when `t < 0` and of `B` when `t > 1.0`, and
otherwise writes `A + t * (B - A)` in x, y and z, its fourth float left as the stack held it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004691A4`-`0x004692D2` |

</details>

It answers 1 when `halfWidth + [circle + 0x10]` is above `0x00861F14(dx^2 + dy^2 + dz^2)`, a jump to the import
`[0x008C2BB8]`, and 0 for any other¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00468E28`-`0x00468E32` |

</details>

`0x00468E50(segment, shape)` takes the closest point, `0x004691A0(&point, segment, segment + 0x10, shape)`, first¹. Unless the ends are equal in x and in z, a point that equals the start in x and in z makes it
answer 0². Otherwise it answers 1 when `0x00468580(shape, &point) + halfWidth` is above
`0x00861F14(dx^2 + dy^2 + dz^2)`, the differences being from the point to the shape's first three floats, and 0 for any
other³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00468E5A`-`0x00468E77` |
| ² | `0x00468E7C`-`0x00468EC1` |
| ³ | `0x00468ED1`-`0x00468F60` |

</details>

### The actor queries

Three queries list the actors (ids 0-127) whose shapes meet a query shape. Each ORs into the mask
scratch the records of the occupied cells under the query's bounding square (clamped to the grid),
tests every listed actor (count `0x02AEE0BC`, list `0x02AEE0C0`) whose bit is set, and copies the
handles that pass to its output, returning their count. Every shape is flat: the queries zero or
ignore y.

| Query | Query shape | Test per actor |
|---|---|---|
| `0x00391A30(circle, out, ellipse)`, from `0x00391D10` | centre, radius `+0x10` | without `ellipse`: the actor's circle (`0x002FB340`: position, larger radius) overlaps, `0x00468D10`; with it: the actor's ellipse (`0x002FB500`: position, both radii, facing) against the circle, `0x00469060` |
| `0x00391D90(segment, out, ellipse)`, from `0x003920F0` | ends `+0x00` and `+0x10`, half-width `+0x20` | without `ellipse`: the actor's centre lies between the ends within radius plus half-width of the line, or within that of the far end; with it: `0x00468F90` |
| `0x00391710(sector, out)`, from `0x003919B0` | centre, radius `+0x10`, start angle `+0x20`, sweep `+0x24` | the actor's circle against the sector, `0x00468A70` |

`0x00391D10` and `0x003920F0` pass bit `0x10` of their flags as `ellipse` and hand the list on to
`0x003911D0`. The segment test without `ellipse` has no cap at the start: an actor just behind the
first end is listed only when it is also near the far end.

### The shape tests

- `0x00468D10(a, b)`: two circles overlap when the squared centre distance is strictly below `(ra +
  rb)^2`.
- `0x00468580(ellipse, p)`: the ellipse's radius toward `p`. The offset is turned into the ellipse's
  frame by its angle `+0x18` (the sine table `0x01F004E0`, `0x8000` steps a turn) and divided by the semi-axes
  `+0x10` and `+0x14`, giving `(u, v)`; the radius is `|(a u, b v)| / |(u, v)|`, or `a` when `|(u,
  v)|` is at most `1e-6`.
- `0x00469060(ellipse, circle)`: overlap when the squared distance is at most `(radius toward the
  circle + r)^2`.
- `0x00468F90(segment, ellipse)`: `0x004691A0` takes the segment's closest point to the ellipse's centre
  (an end when the projection falls outside); overlap when the distance is below the ellipse's
  radius toward that point plus the half-width.
- `0x00469410(A, B, w, circle)`: the segment from `A` to `B` widened by `w` meets the circle when the
  closest point (the foot of the perpendicular, `B` past the end, `A` before the start) is closer
  than `w + r`; `0x00468F70` calls it on a record holding `A`, `B` and `w`.
- `0x00468A70(sector, circle)`: a circle on the centre passes; one at or beyond `R + r` fails; a sweep
  of a full turn or more passes everything in reach.
- Otherwise `0x00468A70` takes the angle from the start ray to the circle's centre (the arc-cosine
  table `0x00D12590`, 16,384 steps, made a full-turn angle by the sign of the cross product); it must
  lie in `(0, sweep]`, or either edge ray, from the centre to `R` along the start or the end angle,
  must meet the circle (`0x00469410` with width 0).
- A dot product that rounds above 1 has 1 subtracted rather than being clamped, so a circle exactly
  on the start ray reads as ninety degrees off.

### Finding a free spot beside an anchor

`0x00336E40(request)` picks a standing point for an actor next to another: the party placement after a
zone jump and the revive placement call it ([KO and game over](../Status-Effects-And-KO/ko-and-game-over.md)).
The request holds a mode at `+0x00`, the anchor unit at `+0x08`, the unit to place at `+0x10`, and
receives the point at `+0x20` and a heading at `+0x30`.

The base is the anchor's position dropped onto the floor¹, with the anchor's larger
radius and its facing. The position is `{0, 0, 0, 1}`² until `0x002646C0(actor, &x, &y, &z)` fills it for an
anchor `+0x08` whose actor (anchor `+0x10`) is set³; its `y` is then the height that `0x0032A790`
writes into `{x, 1.0, z, 1.0}`, which stays 1.0 when no map is bound or no polygon lies below⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026E350` |
| ² | `0x008C5FD0` |
| ³ | `0x00336EA6`-`0x00336ED8` |
| ⁴ | `0x0026E356`-`0x0026E388`, `0x00336EDD`-`0x00336F17` |

</details>

The radius comes from `0x00265090(actor, &a, &b)`, which writes the two floats only for a class-3 actor¹; for another class the two stack slots keep what they held. The facing comes from
`0x00265200(actor)` ([facing and steering](facing-and-steering.md#three-angles-and-two-wraps)). Both are 0 for an anchor
with no actor².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00265090`-`0x002650AA` |
| ² | `0x00336F0D`-`0x00336F77` |

</details>

Without an anchor and with nothing recorded (`0x022C7D10` = 0, `0x00336F79`-`0x00336F80`), `+0x20` takes the unit's
position, `0x002646C0` of the unit `+0x10`'s actor or `{0, 0, 0, 1}` without one, and `+0x30` its facing
`0x00265200(actor)` ([facing and steering](facing-and-steering.md#three-angles-and-two-wraps)) or 0, with result 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003373CF`-`0x00337427`, `0x00337429` |

</details>

Without an anchor but with a recording (`0x022C7D10` not 0), a unit `+0x10` equal to `0x003272A0()` (the party leader; 0
when there is none, so a request with no unit then matches too) gets `0x022C7DD0` at `+0x20` and the heading `0x022C7DE0`
at `+0x30`, with result 1¹; any other request without an anchor starts from the base
`0x022C7DD0`, the heading `0x022C7DE0` and radius 0.5².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00336F86`-`0x00336FAF` |
| ² | `0x00336FB4`-`0x00336FC0` |

</details>

The compare is with the leader of the moment, not with the actor of the recording¹. A change of leader
does not touch the recording, so until `0x0033CA00` runs again the new leader gets the place recorded for the old one.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x022C7D18` |

</details>

`0x0033CA00` records the anchor from the controlled character: its position, facing, actor¹ and a copy of
its placement (`0x022C7D20`, 0xB0 bytes).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x022C7D18` |

</details>

The distance and the first heading depend on the mode, the dword `+0x00`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00336FC6`-`0x0033700C` |

</details>

| Mode | Distance | First heading |
|---|---|---|
| 0 | the unit's larger `0x00265090` radius (0 for no unit or a unit with no actor; for an actor that is not class 3, the same two slots as the anchor's call, `0x00337132`-`0x00337148`) + the anchor's radius + 0.5 (`0x00337114`-`0x00337154`) | the anchor's facing |
| 1 | 3.6 when `0x0030D9A0()` is 1, else 2.0 (`0x00309AE0()`) | the bearing (`0x004687F0`, `0x00203080`) from the point `+0x90` of camera record 2's view (`0x00259B10(2)`, `0x02097320 + 2 * 0x110`) through the base, plus 40 degrees (`0x00D10AE4`) for an odd C runtime `rand()` (the import `[0x008C3098]`) and minus 40 for an even one (`0x00337073`-`0x00337112`) |
| 2 | as mode 0, `0x00265090` of the unit (`0x00337012`-`0x0033706E`) | the anchor's facing plus 210 degrees (`0x00D108D8`) |
| any other | 1.0 | the first heading as it stands (`0x0033700C`) |

Twelve headings are tried in order¹, try `i` = 1 to 12 adding `(i / 2) * 30` degrees² with the sign flipped at each try³, so 0, -30, +30, -60, +60 and so on to -180 degrees, each
wrapped into `[-pi, pi]`⁴ and taken at the distance: the axis `0x01F004C0` turned about y⁵ as `dir`, giving `base + dir * distance`⁶ with w 1.0⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003371B0`-`0x00337311` |
| ² | `0x00D10AE0` |
| ³ | `0x0033721F` |
| ⁴ | `0x003371D2`-`0x00337273` |
| ⁵ | `0x00203170`, `0x00202F00`, `0x00202B70` |
| ⁶ | `0x00202FE0`, `0x00202B10` |
| ⁷ | `0x00337277`-`0x003372E0` |

</details>

A second ring adds 1.0 to the distance and 20 degrees¹ to the first heading².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D10AD8` |
| ² | `0x00337191`-`0x0033719E`, `0x00337317`-`0x0033731C` |

</details>

The first point that passes both tests below, `0x00336210(point, base, unit +0x10, kind)` and then
`0x00336AE0(anchor +0x08, point)`¹, wins and goes to `+0x20` with result 1²; with no point passing, the base goes there and the call returns 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003372CC`-`0x00337308` |
| ² | `0x003373BF`-`0x003373CA` |
| ³ | `0x00337322`-`0x00337327` |

</details>

The point is dropped onto the floor, `[request + 0x24] = y` with `y` the height `0x0026E350` writes into
`{point.x, 1.0, point.z, 1.0}`, which stays 1.0 when it finds no polygon below the point (`0x0032A790` jumps to it;
`0x00337330`-`0x0033736D`), and the heading `+0x30` is the bearing `0x004687F0` of the base less the point¹, so a unit placed at a found point faces the anchor.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00203080`, `0x00337372`-`0x00337381`, `0x00337429` |

</details>

When no point passes the point is the base, the difference is 0 in x and z, and the heading comes out as 1.5708880,
about 90 degrees (entry 8191 of `0x00D12590`; `0x00469386`, `0x0046F460`).

`0x00336210(point, base, unit, kind)` accepts a point when the dynamic obstruction query
(`0x003357B0`, flags `0x20`, or `0xA0` for mode 2) finds nothing there for the unit's larger radius,
the straight walk from the point to the base is not blocked for class 2¹, the segment
query² finds no shaped obstacle at the point, the point is on the mesh³, and
`0x00336390` finds walkable terrain⁴ at the point and at the four corners `+-r` in x and
z. A null unit or a unit with no actor is accepted at once⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0033D3E0` |
| ² | `0x00391410` |
| ³ | `0x00384130` |
| ⁴ | `0x0026E100` |
| ⁵ | `0x00336235`, `0x00336248` |

</details>

The segment query runs from the point to itself, widened by the first of `0x00265090`'s two radii rather than the
larger¹. The one caller of `0x00336210`² passes kind 1, or 2 in mode 2³,
which select the flags `0x20` and `0xA0`. The body's kind-0 arm (flags `0x4`, refusing only on a result of 1,
`0x00336278`-`0x00336299`) and the skip of the query for any other kind are not reached from it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0033630D` |
| ² | `0x003372EF` |
| ³ | `0x003372CC`-`0x003372EC` |

</details>

`0x00336AE0(anchor, point)` then asks whether the anchor could walk there: it copies the anchor's body
placement (`0x00265970`, or the recorded copy when there is no anchor), makes it a kind-1 body with
radii 0.5, moves its start 0.6 toward the point and, when the point is within 10 of the moved start
(a 3-D distance, `0x003A1920`; farther fails, `0x00336C62`-`0x00336C6B`), sweeps the rest of
the way over the collision mesh (`0x00380C40`, the collision-mesh
sweep); it passes when the sweep ends within 0.001 of the point in x and z¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x004686D0`, `0x00336CB1`-`0x00336CBF` |

</details>

With no anchor and nothing recorded, the copy is the stack as it was. An anchor unit with no actor
passes at once¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00336B11` |

</details>

### Placing the party

`0x00310920(point, angle)` is the body of the zone-jump party placement¹. It asks for the leader
`0x003272A0()` first², then collects, for slots 0 to 3, each battle unit `0x0031B810(slot)` that is not null
and has a status record `+0x698` whose dwords `+0x64` and `+0x3C`, ORed together, are free of `0x80000003`, or any
such unit in a town (the town flag `0x00377C20()`), into the qwords from `0x022C1788` `+0x00`, four at most³:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037D000` |
| ² | `0x00310957` |
| ³ | `0x00310970`-`0x003109B7` |

</details>

- with no unit collected, the character `0x00327270()` names, when there is one, is placed at the point with
  `0x0026B0C0(c, x, y, z)` and turned to the angle with `0x0026A0D0(c, angle)` and `0x0026B620(c, angle)`
 ¹;
- with no leader, `0x00310D30(point, angle)` does the same² and every collected unit is placed at
  the point itself, after a count test that repeats `0x003109C9`'s³;
- with a leader, the leader is placed at the point⁴ and every other collected unit at the spot
  that `0x00336E40(request)` writes at the request's `+0x20`, its heading `+0x30` and result unused, the request being
  mode 2, the leader at `+0x08` and the unit at `+0x10`, after a count test that repeats `0x003109C9`'s⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003109C6`-`0x00310A0E` |
| ² | `0x00310A58`-`0x00310A67` |
| ³ | `0x00310A6F`, `0x00310A90`-`0x00310B31` |
| ⁴ | `0x00310B45`-`0x00310BD8` |
| ⁵ | `0x00310BE0`, `0x00310BF0`-`0x00310CDE` |

</details>

Each placed unit is placed the same way¹:
`0x00265020(a, ...)`, `a` the unit's actor (its qword `+0x10`), reads a position nothing then uses; when `0x00263F40(a)`
is not null, `0x0026B0C0(it, x, y, z)` moves it to its point; and the unit's `+0xD0` and `+0xE0` both take the point's
16 bytes, whose fourth float is a stack dword the function never writes.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00310AAE`-`0x00310AE0`, `0x00310B58`-`0x00310B8F`, `0x00310C51`-`0x00310C87` |

</details>

After those stores `0x00392170(a)` runs, the unit's flag qword `+0x00` takes bit `0x4000000`, `+0x15C` and `+0x160` take
the angle, and when `0x00263F40(a)` is not null, `0x0026A0D0(it, angle)` and `0x0026B620(it, angle)` set its yaw and facing¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00310AE8`-`0x00310B26`, `0x00310B97`-`0x00310BD8`, `0x00310C8E`-`0x00310CCC` |

</details>

`0x00313670` re-places every collected unit other than the leader with `0x00311F70(0, unit, 0)`.

`0x0033A380`, from the area initialisation `0x002342F0`, clears the recorded-anchor flag `0x022C7D10` and
the 48 bytes at `0x022C7CE0`, and `0x004696A0` resets the ten `0x20`-byte slots at `0x02EBB560`.

## Layouts

<details>
<summary>Show the memory layouts</summary>

Globals:

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x02AEDFB0` | `void*` |  | the navigation dataset (null when there is no dataset) |
| `0x00915760` | `i32[6]` |  | class to override bit: {23, 25, 26, 27, -1, 24} |
| `0x0209A3E0` | `u32[80][2]` |  | map-id overrides, mask then value; cleared at map bind as 32, 32 and 16 (`0x0026EA05`-`0x0026EA55`) |
| `0x00D10818` | `f32` |  | 1.4140000343, the clearance factor |
| `0x00D112B0` | `i32[4]` |  | {0, 1, 2, 0}, the edge index table |
| `0x02AEE060` | `u8[96]` |  | the obstacle grid's fields, up to the actor list at `0x02AEE0C0` (section above) |

Battle unit:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x080` | `...` |  | locomotion block (the solver's argument) |
| `+0x0D0` | `f32[4]` |  | search start point |
| `+0x0E0` | `f32[4]` |  | mover position read by the follower |
| `+0x0F0` | `f32[4]` |  | the waypoint written |
| `+0x100` | `f32[4]` | goal |  |
| `+0x158` | `u32` |  | zeroed on flag bits `0x80` and `0x400` |
| `+0x1F0` | `u32` |  | step flags |
| `+0x1F4` | `u8` |  | mover class |
| `+0x200` | `NavPath` | (0x490 bytes) |  |
| `+0x698` | `void*` |  | handler checked on a failed search |
| `+0x708` | `void*` |  | order record (word +4: `0x200`, `0x100`) |
| `+0x714` | `u16` |  | action id |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| sections with a mesh | 461 of 461 map packs |
| regions, portals | 31,672 and 52,174 |
| largest region count | 128, the array bound |
| portals ungated, gated | 51,248 and 926, under 30 map ids |
| class masks | `0x2F` 32,467; `0x08` 19,374; `0x00` 324; `0x0C` 8; `0x2B` 1 |
| `setmapidfloor` calls | 84,066 in the 1,114 `us` scripts, every one with a literal kind (2, 3, 0, 1, 7, 9 and 4, the 1,886 no-ops) |

</details>

## Operations

Per step: the combat site asks for a navigation step; the search returns at once when the held
route still reaches the goal, re-searches when it does not, and refuses a remembered dead end; the
follower advances past regions already entered, re-aims the waypoint, and hands it to the
locomotion solver. Per field frame: the obstacle grid is cleared and refilled from every actor,
trailer record and registry entry before the queries that read it.

## State

<details>
<summary>Show the state it keeps</summary>

The dataset pointer and the rebased section; each unit's path record; the override table; the
obstacle grid's records, occupancy bytes, mask scratch, count and actor list.

</details>

## Modding notes

- The route cache is keyed on regions alone; it stays valid only because every override change
  wipes every unit's cache. A reimplementation that changes the mask or the overrides by another
  route must wipe them too.
- The clearance factor is the decimal 1.414, not root two, and it is applied by the caller; the difference moves a
  point held off a portal's end by about 0.0002 of the radius¹.
- Costs are integers of `trunc(100 * distance)`; a port in floating point breaks ties differently.
- A gated portal defers to the script's override when one exists and to its authored mask otherwise; kind 4 has no bit
  and its verb calls do nothing, and every gated portal is closed to it².
- The region lookup admits the rectangle's upper edges and does not bound the cell index; keep
  computed columns and rows inside their counts and cell sizes non-zero.
- Shaped obstacles (ids 128 and up) are visible to the segment query and invisible to the actor
  query; actors the other way round.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003842E0` |
| ² | `0x0026E317`, `0x003838DD`-`0x003838E6` |

</details>

## Related

- [Battle locomotion](battle-locomotion.md): the solver that consumes the waypoint.
- [Map pack](../World-Areas-And-Travel/mpk-map-pack.md): slot four.
- [Battle unit fields](../Characters-And-Objects/battle-unit-fields.md): the unit's class byte and blocks.
- [Movement bodies and separation](movement-bodies-and-separation.md): the collision radii.
- [`navigation-mesh-run-state-block-accesses.tsv`](navigation-mesh-run-state-block-accesses.tsv): every access to the
  navigation dataset's header through its pointer `[0x02AEDFB0]` (97 rows).
- [`navigation-mesh-vertex-accesses.tsv`](navigation-mesh-vertex-accesses.tsv): every access to its
  vertices (from `+0x0C`) (40 rows).
- [`navigation-mesh-triangle-accesses.tsv`](navigation-mesh-triangle-accesses.tsv): every access to its
  triangles (from `+0x10`) (9 rows).
- [`navigation-mesh-portal-record-accesses.tsv`](navigation-mesh-portal-record-accesses.tsv): every access
  to its portals (from `+0x14`) (13 rows).
- [`navigation-mesh-region-record-accesses.tsv`](navigation-mesh-region-record-accesses.tsv): every access
  to its regions (from `+0x18`) (3 rows).
- [`navigation-mesh-broad-phase-header-accesses.tsv`](navigation-mesh-broad-phase-header-accesses.tsv): every
  access to its grid (from `+0x20`) (23 rows).
- [`navigation-mesh-slot-pointer-array-accesses.tsv`](navigation-mesh-slot-pointer-array-accesses.tsv): every
  access to the obstacle grid's 128-slot actor list `0x02AEE0C0` (6 rows).

In the `route` cells of these tables, `NavRunStateBlock` names the dataset's header, whose offsets are decoded at
run time.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 13 calls with 4 other topics</summary>

**Game files and data tables** (explained on [battle text tables](../Game-Files-And-Data-Tables/battle-text-tables.md), [as7 menu graphics](../Game-Files-And-Data-Tables/as7-menu-graphics.md), [startup constants](../Engine-Core/startup-constants.md), [file requests and the read queue](../Game-Files-And-Data-Tables/file-requests-and-the-read-queue.md), [authored data tables](../Game-Files-And-Data-Tables/authored-data-tables.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0036A190`](../Game-Files-And-Data-Tables/resource-lifecycle.md) (on resource lifecycle) | is called by | [`0x00249210`](../Game-Files-And-Data-Tables/mrp-menu-resource-packages.md) (on mrp menu resource packages)<br>[`0x0024A1D0`](../Game-Files-And-Data-Tables/cl2-menu-colour-tables.md) (on cl2 menu colour tables)<br>[`0x00259DF0`](../Graphics/field-camera.md) (on field camera)<br>[`0x0032E7C0`](../Game-Files-And-Data-Tables/file-requests-and-the-read-queue.md) (on file requests and the read queue)<br>[`0x00379E90`](../Game-Files-And-Data-Tables/small-bin-tables.md) (on small bin tables)<br>[`0x00384420`](../Game-Files-And-Data-Tables/authored-data-tables.md) (on authored data tables)<br>[`0x0051ED10`](../Game-Files-And-Data-Tables/file-requests-and-the-read-queue.md) (on file requests and the read queue) |
| [`0x0036C110`](navigation-mesh-and-pathfinding.md) | is called by | [`0x00259DF0`](../Graphics/field-camera.md) (on field camera)<br>[`0x00384420`](../Game-Files-And-Data-Tables/authored-data-tables.md) (on authored data tables) |
| [`0x0036C1A0`](navigation-mesh-and-pathfinding.md) | is called by | [`0x00259DF0`](../Graphics/field-camera.md) (on field camera)<br>[`0x00384420`](../Game-Files-And-Data-Tables/authored-data-tables.md) (on authored data tables) |
| [`0x0036C660`](navigation-mesh-and-pathfinding.md) | is called by | [`0x00384420`](../Game-Files-And-Data-Tables/authored-data-tables.md) (on authored data tables) |

**Sound and music** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00265020`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: get world position (on party during scenes) | is called by | [`0x00362850`](../Sound-And-Music/spatial-sound.md) (on spatial sound) |

</details>
