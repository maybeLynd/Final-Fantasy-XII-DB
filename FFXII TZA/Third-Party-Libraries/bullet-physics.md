[Home](../../README.md) / [Third-party libraries](README.md) / Bullet Physics

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Bullet Physics: the linked rigid-body library, how PhyreEngine bodies become Bullet bodies, and why nothing is simulated | system | Third-party libraries | Library details | The Bullet rigid-body library linked into the executable (the 2.77 line, bounded by its serializer names), the PhyreEngine route that would build a Bullet world and turn each PPhysicsRigidBody into a btCompoundShape and btRigidBody with stock construction defaults, the motion types and collision groups it applies, and the two static gates that keep the route from ever running: a physics manager that nothing enables and shipped files with no physics objects. | 0x0069FB10, 0x006A0310, 0x006A2320, 0x006A4A60, 0x0069F070, 0x0069EF20, 0x00698C80, 0x006883A0, 0x0069E6F0, 0x00691240, 0x0068B9E0, 0x00832390, 0x00852DB0, 0x008542B0, 0x00854080, 0x0083A3A0, 0x0083A030, 0x00854980, 0x0085E680, 0x008365C0, 0x02E4AFF0, 0x008531F0, 0x008324B0, 0x006A3E20 |

## What the player sees

Nothing. No object in the game is moved by rigid-body physics: characters, monsters and props are
placed by animation, scripts and the game's own movement code. The Bullet library and the
PhyreEngine code that would feed it are in the executable, but the physics manager they depend on is
never switched on and no shipped asset declares a physics object, so no Bullet world or body is ever
created.

Had the route run, the game would take each physics world of a PhyreEngine scene and build a Bullet world for it. It
would then turn each rigid body into one Bullet shape made of its child shapes, with friction and bounce taken from
its material.

## How it works

### Identity and version

The library identifies itself through its own class names. The constructors write the RTTI-named
vtables `btCompoundShape`¹, `btRigidBody`² and `btDiscreteDynamicsWorld`³, and the text `Overflow in AABB, object removed from simulation`⁴ is
Bullet's own warning. There is no version string and no `btGetVersion` constant; the version is
bounded by the serializer's chunk names instead:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00832390` |
| ² | `0x00852DB0` |
| ³ | `0x00854980` |
| ⁴ | `0x01CCE6A0` |

</details>

- `btStridingMeshInterface::serialize`¹ names its short-index chunk
  `btShortIntIndexTripletData` (`0x01CCDD58`, loaded at `0x00836762`). The older name
  `btShortIntIndexData` occurs nowhere in the image; upstream Bullet renamed it after the 2.76
  release.
- Its index-type switch has two arms, integer (type 2) and short (type 3), at `0x008366DA` to
  `0x008366E6`. The name `btCharIndexTripletData`, which belongs to the third (byte) arm that every
  release from 2.78 carries, occurs nowhere in the image.
- No `m_rollingFriction` name and no multibody type name is present.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008365C0` |

</details>

The only Bullet release between those two upstream changes is 2.77, so the linked library is the
2.77 line. The library's code sits from `0x00830760` (`btCollisionShape::calculateTemporalAabb`) up to
the import thunks at `0x00861E90`, plus a second block from `0x0087F180`, whose first function sorts
contact manifolds by their bodies' island tags (`+0xEC`).

### The route from a Phyre scene to Bullet

PhyreEngine wraps Bullet in its `PPhysics` classes; the Bullet-backed ones are named in the image as
`PPhysicsRigidBodyBullet`, `PPhysicsShapeBullet`, `PPhysicsBoxBullet`, `PPhysicsSphereBullet`,
`PPhysicsCapsuleBullet`, `PPhysicsCylinderBullet`, `PPhysicsPlaneBullet`, `PPhysicsMeshBullet` and
`PPhysicsCharacterControllerBullet`. The single route into Bullet is a chain of four calls:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x006883A0` is slot 14 of both vtables of the one `PPhysicsWorld` descriptor `0x02E494D0` (`0x00D70BC8`, which its registrar `0x00690950` installs, then `0x00D70ED0`, which its initialiser `0x00166B30` installs) and has no direct caller. It passes its second argument, an array of `PPhysicsWorld` instances (data `+0x58`, count `+0x70`, stride at `+0x38` of the class record at `+0x50`), to `0x00698C80`.<br>• The initialiser `0x00166B30` calls the registrar `0x00690950` on `0x02E494D0`, clears `0x2` of the dword `0x02E495CC`, stores `0x00D70ED0` and files the exit handler `0x008B2B50` through `0x00808B90`. | `0x00166B34`-`0x00166B60` |
| 2 | `0x00698C80` returns at once unless the first byte of the physics manager is set. Otherwise, for each `PPhysicsWorld` instance, it builds the Bullet world and walks the world's body lists. With a count `+0x70` of 0 it calls neither. It drops the results of both calls and returns 0 on every path. | `0x006A0310`<br>`0x0069EF20`<br>`0x00698CA5`<br>`0x00698CCF`, `0x00698CDC`, `0x00698CE9` |
| 3 | `0x0069EF20` calls `0x0069F070` for every rigid body in every list and links each body to its list. |   |
| 4 | `0x0069F070` removes the body from a Bullet world it is already in (world slot `+0xA0`), builds the Bullet body when it has no Bullet body, builds the world if it is still missing, and puts a body that was in a world back into it. | `0x0069FB10`<br>`0x006A65A0` |

In `0x0069EF20(world)` the lists chain from the world's `+0x48` through their first qword, and each list's bodies
from its `+0x08` through theirs¹. After each `0x0069F070` call it stores the world at `+0x10`
of the list that the body's `+0xC8` already names, when there is one². A non-zero result
is returned at once, before `+0xC8` changes³; otherwise `+0xC8` becomes the current list⁴. After a list's last body the list's `+0x10` becomes the world⁵, and after the last list
the function returns 0⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0069EF2F`-`0x0069EF40` |
| ² | `0x0069EF5B`-`0x0069EF67` |
| ³ | `0x0069EF6D` |
| ⁴ | `0x0069EF6F` |
| ⁵ | `0x0069EF7E` |
| ⁶ | `0x0069EF8A` |

</details>

`0x0069F070(world, body)` runs these steps in order:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | When the world's Bullet world `+0x60` and the body's Bullet body `+0x118` are both set, it removes the body from that world through slot `+0xA0`, whatever `+0xE9` holds. | `0x0069F08E`-`0x0069F0A5` |
| 2 | When `+0xE9` is set, it also removes the body from the Bullet world of its list (`+0xC8` → `+0x10` → `+0x60`, each link tested for null) and clears `+0xE9`. | `0x0069F0B7`-`0x0069F0EA` |
| 3 | With no Bullet body at entry it calls `0x0069FB10` and returns a non-zero result at once. | `0x0069F0F1`-`0x0069F100` |
| 4 | When the world's `+0x60` is null it calls `0x006A0310`, returns a non-zero result at once, and returns 0 when `+0x60` is still null afterwards. | `0x0069F102`-`0x0069F11A` |
| 5 | Only when `+0xE9` was set at entry does it call `0x006A65A0` with the body, 1 and the byte `+0xE9` as it is then. It returns 0. `0x006A65A0(body, want, now)` does nothing when `want` equals `now`.<br>• Otherwise it stores `want` in the byte `+0xE9`, and first, when the body's `+0xC8`, that object's `+0x10`, that object's world `+0x60` and the body's Bullet body `+0x118` are all set, it acts on the world. For a `want` of 0 it calls world slot `+0xA0` with the Bullet body.<br>• For any other `want` it calls world slot `+0x130` with the Bullet body, the group `1 << [+0xE0]` and the mask word at `+0x78 + 2 * [+0xE0]` of the object at `+0x10`, then `0x0083A030(Bullet body, 0)`. It answers 0. | `0x0069F11C`-`0x0069F12E`<br>`0x0069F133`<br>`0x006A65B0`-`0x006A65B3`<br>`0x006A662B`<br>`0x006A661F`-`0x006A6625`<br>`0x006A65E4`-`0x006A6618` |

`0x0069FB10` is the only caller of the `btRigidBody` constructor and `0x006A0310` the only caller of the
`btDiscreteDynamicsWorld` constructor.

### The physics manager, and why the route never runs

The manager is a static object at `0x02E4AFF0`, created on first use by `0x0069E6F0`. Its first byte is
the enable flag, and the qwords at `+0x18`, `+0x20` and `+0x28` are the collision configuration,
collision dispatcher and constraint solver a world needs. Its constructor `0x00691240` clears the enable
byte and sets `+0x08` to `0x10`; it does not write the three slots, which keep the static object's
zero fill.

The constructor also zeroes `+0x04`, the qword `+0x10` and the fields `+0x48` to `+0x67` (`0x0069126A`-`0x00691295`,
with `0x005CC900` zeroing `+0x48` to `+0x5F`). It zeroes the bytes `+0x60`, `+0x70` and `+0x80`, the qwords `+0x68`
and `+0x78`¹, `+0x88` and `+0x90`, and the word `+0x98`², and returns the object³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00874D60` |
| ² | `0x0069129A`-`0x006912C9` |
| ³ | `0x006912D0` |

</details>

Only three functions obtain the manager (`0x00698C80`, `0x006A0310` and the script-callback function
`0x00698720`, which reads only its `+0x10`), and none of them writes it. Apart from the getter, its
exit-time destructor `0x008B3BE0` and its unwind funclet `0x008A09F0` (`_Init_thread_abort` on the guard
`0x02E4B090`), no instruction in the image addresses `0x02E4AFF0` to `0x02E4B098`. The enable byte therefore
stays 0, so `0x00698C80` returns before doing anything; and even a direct call to `0x006A0310` returns
`0x15` because the three solver slots stay null.

The manager also holds an array: a count word at `+0x30`¹, whose bit `0x80000000`
marks memory the array does not own, and a data pointer at `+0x38`². The constructor
zeroes both³. The destructor `0x008B3BE0` frees the data when that bit is
clear and the pointer is non-null⁴, then zeroes both again⁵.
No other instruction names them, so the array is never filled.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02E4B020` |
| ² | `0x02E4B028` |
| ³ | `0x00691278`, `0x0069127B` |
| ⁴ | `0x00584730` |
| ⁵ | `0x008B3C1C`, `0x008B3C23` |

</details>

### Building the world

`0x006A0310` returns 0 at once when the `PPhysicsWorld` already has a Bullet world `+0x60` or a broadphase `+0x68`¹. It returns `0x15` when the manager's `+0x20`, `+0x28` or `+0x18` is null².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A032A`-`0x006A033A` |
| ² | `0x006A0348`-`0x006A0363`, `0x006A0527` |

</details>

When its inputs exist, `0x006A0310` builds a `btAxisSweep3` broadphase of 16,384 handles over the
world's box (`0x00838600` with `0x4000`), hands a new `btGhostPairCallback` to the broadphase's pair
cache, creates the `btDiscreteDynamicsWorld` from the manager's dispatcher, solver and configuration,
stores `0x0069E970` in the world's callback slot `+0x90`, and sets gravity from the `PPhysicsWorld`
(world slot `+0x80`, `0x00858560`). When the manager's `+0x08` is not 0, it copies that value into the
`PPhysicsWorld`'s `+0xB8` and sizes two tables with it (`0x006A5450` on `+0x98`, `0x006A54E0` on `+0xA8`).

The broadphase call is `0x00838600(broadphase, min, max, 0x4000, 0, 0)` with the minimum corner from `+0x14` and the
maximum from `+0x24`¹, and the result is stored at `+0x68`². The ghost callback
is an 8-byte object with vtable `0x00D7AB70` stored at `+0x70`³ and handed to the pair cache
through broadphase slot `+0x48` and cache slot `+0x70`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A0382`-`0x006A03F5` |
| ² | `0x006A03FB` |
| ³ | `0x006A0422`-`0x006A042C` |
| ⁴ | `0x006A043C`, `0x006A0449` |

</details>

`0x00838600` passes its arguments to the base constructor `0x008382D0` with `0xFFFE` and `0xFFFF` placed before its own
fourth to sixth arguments, and then installs the vtable `0x01CCE310`¹. `0x00858560(world, gravity)`
stores the vector at the world's `+0x140` and calls `0x00854110(body, gravity)` for each body of the array `+0x130`
(count `+0x124`) whose state `+0xF4` is neither 2 nor 5 and whose byte `+0x230` has `0x1` clear².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00838612`-`0x00838643` |
| ² | `0x0085856F`-`0x008585C9` |

</details>

`0x008382D0` stores the two values at `+0x08` and `+0x0A`, the corners at `+0x10` and `+0x20`, and
`0xFFFF / (max - min)` for each axis at `+0x30`, the scale that turns a place into a 16-bit number¹. For the null pair cache it makes a `btHashedOverlappingPairCache` of
its own with `0x00847E60` at `+0x88` and sets the byte `+0x98`, which says so².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00838306`-`0x00838313`, `0x00838428`-`0x00838494` |
| ² | `0x00838350`-`0x00838386` |

</details>

`0x00847E60` is the constructor of that pair cache (`0x80` bytes, vtable `0x01CCEEF0`) and answers it. The cache starts
empty, with room for 2 pairs of `0x20` bytes in the block that `+0x18` points to (count `+0x0C`, room `+0x10`). The
two callbacks, `+0x28` for the filter and `+0x78` for ghost pairs, start null.

Then `0x00848360` makes the two tables of dwords that `+0x48` and `+0x68` point to, each as long as that room. The first
gives the number of the first pair for a hash value, the second the number of the next pair after a given one, and -1,
with which both start, stands for none¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00847E60`-`0x00847F6C`, `0x00848369`-`0x00848531`, `0x00848651`-`0x0084869A` |

</details>

A pair that finds the cache full gets it twice the room, and `0x00848360` runs again¹. It does
nothing when the first table is already as long as the room or longer. Else it makes both tables at the new length,
frees the old ones that the cache owns, and puts -1 in every entry. Then it enters as many pairs as the old first
table had entries, so not the one being added, each by a hash of the ids `+0x18` of its two proxies².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008486CD`-`0x008487BF` |
| ² | `0x00848369`-`0x008485C3` |

</details>

Because the last argument is 0, `0x008382D0` also makes a second broadphase, a `btDbvtBroadphase` at `+0xA0` with a
`btNullPairCache` at `+0xA8`. The byte `+0xDD` of that broadphase is set to 1, so that it does not look for
overlapping pairs itself when a box is added or moved¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0083838D`-`0x00838421`, `0x0084A1BD`, `0x0084A989` |

</details>

`0x0084A740(broadphase, proxy, min, max)` moves a box of that second broadphase. It holds two trees, at `+0x08` and
`+0x48`, and a proxy of stage 2 (`+0x58`) is in the second: that one goes into the first tree with its new box¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0084A762`-`0x0084A79F` |

</details>

For any other stage a new box that no longer touches the box of its leaf is put into the leaf as it is. One that still
touches it changes the tree only when it sticks out of that box: `0x00841720` then stores it 0.05 larger on each side.
It also makes it longer on each axis by half the old box's size times the float `+0xA8`, on the lower side when the
box moved down that axis and else on the upper¹. The constructor sets that float to 0, so that
this adds nothing².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0084A7A8`-`0x0084A8E4` |
| ² | `0x00849B92` |

</details>

`0x00841720(tree, leaf, box, lengthening, margin)` answers 1 for a changed tree, and 0 with nothing written for a box
that the leaf's box already holds, equal sides included¹. It writes the
larger box over the caller's box before it changes the tree with `0x008416A0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00841724`-`0x00841770`, `0x00841829`-`0x0084184C` |

</details>

In each case the proxy gets the exact box at `+0x20` and `+0x30` and the current stage `+0xAC`, and becomes the first
of that stage's list at `+0x88`¹. When the tree has changed, the byte `+0xDE` becomes 1. With
the byte `+0xDD` at 0, `0x00848E90` then looks for the boxes of both trees that overlap the moved one and gives each
pair to the pair cache at `+0xA0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0084A8ED`-`0x0084A977` |
| ² | `0x0084A974`-`0x0084A9C3`, `0x008492A4`-`0x008492C3` |

</details>

`0x00848E90(tree, a, b, collector)` does nothing when one of the two nodes is null. Else it works through pairs of nodes
from a stack whose address the tree keeps at `+0x30`, with room for 128 pairs at first. It gets twice the room shortly
before it is full, when it takes off a pair¹. A node paired with itself gives its children,
each with itself and one with the other; a leaf paired with itself gives nothing².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00848FD3`-`0x008490BC` |
| ² | `0x008490BF`-`0x00849141` |

</details>

Two different nodes whose boxes touch or overlap give new pairs: each child of the one with each child of the other,
or, when one of them is a leaf, that leaf with each child of the other. For two leaves, their proxies (`+0x28`) go to
the pair cache of the collector's broadphase. The count `+0xBC` of the broadphase goes up for each such pair, also
when the cache already has it or refuses it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00848E90`-`0x00848FB8`, `0x00849146`-`0x008492CB` |

</details>

`0x00849B30(broadphase, cache)` is the constructor of that second broadphase. It makes the two trees with `0x00840F90`,
empties the three stage lists, sets `+0xDD` to 0 and `+0xDE` to 1, and stores the cache at `+0xA0`.

For a null cache it makes a `btHashedOverlappingPairCache` with `0x00847E60`; without memory for it the cache stays
null. The byte `+0xDC` is 1 for a cache it had to make and 0 for a given one. Its vtable is `0x01CCF070`. It sets the
count `+0xBC` and the dword `+0xB0` to 1, `+0xB8` to 10, and the float `+0xA8`, the current stage `+0xAC` and the
dwords `+0xB4`, `+0xC0` to `+0xCC` and `+0xD0` to `+0xD8` to 0. It answers the broadphase¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00849B4B`-`0x00849C1E` |

</details>

`0x00840F90(tree)` makes an empty tree of `0x40` bytes and answers it. The root `+0x00`, the qwords `+0x08` and `+0x14`,
the stack's size `+0x24`, room `+0x28` and address `+0x30` are 0, the byte `+0x38` is 1, and `+0x10` is -1.
`0x008416A0(tree, leaf, box)` first takes a moved leaf out, which gives the lowest node above the leaf whose box stayed
the same, or else the root. With -1 at `+0x10` it puts the leaf back in from the root; with 0 or more it starts at
most that many parents above that node¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00840F90`-`0x00840FB3`, `0x008416B8`-`0x008416EC` |

</details>

`0x008382D0` then makes `0x4001` handles of `0x60` bytes at `+0x48`, one more than asked for. It stores their number in
the word `+0x42` and 0, the number in use, in the word `+0x40`, and links all but handle 0 into the free list that
starts at `+0x50`¹. It also makes three edge arrays, one for each axis, at `+0x58`, `+0x60` and
`+0x68`, with room for two edges of 4 bytes per handle. The first two edges of each array belong to handle 0, the
lowest at 0 and the highest at `0xFFFF`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00838499`-`0x0083854E` |
| ² | `0x00838553`-`0x008385E1` |

</details>

The world is stored at `+0x60`¹ and gets its byte `+0x51` cleared² and 0 at `+0xA0`³. The gravity vector is `+0x00` to `+0x08` with a fourth component of 0⁴.
Every path past these steps returns 0⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A0492` |
| ² | `0x006A049F` |
| ³ | `0x006A04B5` |
| ⁴ | `0x006A04C0`-`0x006A04E0` |
| ⁵ | `0x006A052E` |

</details>

A failed broadphase allocation¹ or ghost-callback allocation² returns `0xE`.
A failed world allocation does not: when `0x0017D260` returns 0 (`je` at `0x006A046D`), the function
falls through to `0x006A04A3`, loads the null world from `+0x60` and writes `+0x90` and `+0xA0` through
it³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0085E680` |
| ² | `0x00210EC0` |
| ³ | `0x006A04AE` |

</details>

### Building a rigid body

`0x0069FB10` turns one `PPhysicsRigidBody` into Bullet objects:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It returns 0 at once when the body already has a Bullet body (`+0x118`). |   |
| 2 | It allocates a 128-byte `btCompoundShape` when there is no shape (`+0x120`). The one call to the constructor passes 0 for the dynamic AABB tree, so no compound in the game has one. | `0x0069FBBA` |
| 3 | Each child shape builds itself (its vtable slot `+0x08`); the first failure is returned. The children's masses (`+0x0C`) are summed. |   |
| 4 | Each child's scale (`+0x50`) is multiplied by the body's scale (`+0x88`) and set on its Bullet shape (slot `+0x28`). This loop reads `+0x50`, `+0x54` and `+0x58` of every child entry without the null check the build loop has, so a null child entry crashes the build. The child's transform is written into the compound with the body's centre of mass subtracted: x takes minus `+0x28`, y minus `+0x2C`, z minus `+0x30`.<br>• `0x00833390(compound, index, transform)` copies the `0x40` bytes into the child record `[+0x28] + 0x60 * index`. With a tree at `+0x60` it asks the child shape (record `+0x40`, slot `+0x08`) for its box at the new transform and calls `0x008416A0(tree, the record's +0x50, &box)`. It ends in a jump to the compound's own slot `+0x78`. | `0x00833390`<br>`0x0083339A`-`0x00833439` |
| 5 | Mass and inertia are chosen (see the next heading), and a construction info is filled with Bullet's stock defaults (see Layouts). |   |
| 6 | Friction and restitution come from a material: the body's `+0x98`, or else the `+0x18` of the first child shape whose `+0x18` is set. With neither, the function returns 9 and builds no body. | `0x006A0133`-`0x006A0167` |
| 7 | A 704-byte, 16-aligned `btRigidBody` is allocated through Bullet's allocator hook and constructed (`0x00852DB0` → `0x008542B0`); failure returns `0xE`. | `0x0085E680` |
| 8 | A non-dynamic body is put to sleep (`0x0083A3A0` with state 2), the Bullet body gets a back-pointer to the Phyre body at its `+0x108`, the motion type is applied and the transform and velocities are pushed in. | `0x006A2320`<br>`0x006A4A60` |

### Mass and inertia

The byte `+0xE8` selects the motion type. Only type 1 (dynamic) gets mass: the authored mass `+0xE4`,
or the sum of the children's masses when that is 0, and the authored inertia `+0x58` to `+0x60`, or
the compound's computed inertia (slot `+0x38`) when all three are 0. Every other type is built with
mass 0.

The inertia call¹ passes the authored mass `+0xE4` (`xmm8`, loaded at `0x0069FFEA`), not
the summed mass. A dynamic body with mass 0 and zero inertia therefore gets the children's summed mass
but an inertia computed for mass 0, which is zero.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A0032` |

</details>

### Motion types and collision groups

`0x006A2320(body, type)` sets the Bullet collision flags and activation state:

| Type | Collision flags (`+0xE8` of the Bullet body) | Activation state |
|---|---|---|
| 0, static | static set, kinematic cleared | 2, sleeping |
| 1, dynamic | both cleared | 1, active |
| 2, kinematic | kinematic set, static cleared | 4, never deactivates |
| other | unchanged | unchanged; returns 9 |

The activation write goes through `0x0083A3A0`, which refuses to overwrite states 4 and 5. When the
body's group byte `+0xE0` is 15, it becomes 1 for types 0 and 2 and 0 for type 1. With no Bullet body
(`+0x118` null) the function skips the flags and the activation state¹
but still applies the group rule, and it returns 0 for types 0 to 2².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A234C`, `0x006A236D`, `0x006A23A9` |
| ² | `0x006A2397`, `0x006A23DA` |

</details>

`0x006A4A60` re-inserts a body. When the body's `+0xE9` is set, it removes it from the Bullet world
of its list (`+0xC8` → `+0x10` → `+0x60`, world slot `+0xA0`). It copies the linear velocity `+0x68`
and angular velocity `+0x78` into the Bullet body, builds its world transform from the orientation
quaternion `+0x48`¹, the position `+0x38` and the centre of mass, and, when asked,
re-applies child scales.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A57C0` |

</details>

Only when `+0xE9` was set does it re-add the body (slot `+0x130`) with group `1 << +0xE0` and the mask
the world keeps for that group (a 16-bit table at its `+0x78`), and wake it¹. A new body from `0x0069FB10` has `+0xE9` clear, so `0x006A4A60` gives it only its velocities and
transform.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0083A030` |

</details>

`0x006A4A60(body, children)` answers 0 and does nothing for a body with no Bullet body at `+0x118`¹. It reads the byte `+0xE9` once at entry; when it was set, the removal is followed by a 0
stored there². The angular velocity `+0x78` goes to the Bullet body's `+0x160` and the linear
velocity `+0x68` to its `+0x150`³. The transform's origin is `R * [+0x28] + [+0x38]` for the
rotation R that `0x006A57C0` builds from the quaternion `+0x48`, and `0x00853FE0(Bullet body, &transform)` applies it⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A4A85`-`0x006A4A8F` |
| ² | `0x006A4A99`-`0x006A4AE6` |
| ³ | `0x006A4AED`-`0x006A4B64` |
| ⁴ | `0x006A4B6C`-`0x006A4C49` |

</details>

`0x00853FE0(Bullet body, transform)` first fills the Bullet body's second transform `+0x50` to `+0x8F`: with its own
transform `+0x10` to `+0x4F` while the dword `+0xE8` has bit `0x1` or `0x2`, else with the new one¹. It copies the velocities `+0x150` and `+0x160` to `+0x90` and `+0xA0`, stores the new
transform at `+0x10`, and ends in `0x00854560`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00853FE0`-`0x00854028` |

</details>

`0x00854560` works out the body's inverse inertia in world directions: the rows `+0x120` to `+0x140` become
`R * D * transposed(R)`, with R the new turn and D the diagonal matrix of the floats `+0x1B0` to `+0x1B8`, the inverse
inertia about the body's own axes¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00854030`-`0x00854071`, `0x008545AE`-`0x008547D4` |

</details>

With `children` not 0 `0x006A4A60` walks the children counted by `[+0xB0] & 0x7FFFFFFF`: the list is the pointer at
`+0xB8`, or `+0xB8` itself when the count is 1¹. For a child scale `(x, y, z)` at `+0x50`, the
vector `(x * [+0x88], y * [+0x8C], z * [+0x90])` is set on the shape at `+0x40` of the child record `0x60 * index` in
the compound `+0x120` (shape slot `+0x28`). The compound's slot `+0x78` then runs once, also for a count of 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A4CB0`-`0x006A4CD7` |
| ² | `0x006A4CDB`-`0x006A4D56` |

</details>

The re-add needs the byte read at entry to be set. It is skipped when `+0xE9` is 1 by then; otherwise it runs when the
list, its world and the Bullet body are all set, with its own `0x0083A030(Bullet body, 0)`, and `+0xE9` is stored as 1
whether or not they are¹. `0x0083A030(Bullet body, 0)` then runs once more on every path that
reached the re-add².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A4D6A`-`0x006A4DF7` |
| ² | `0x006A4DFE`-`0x006A4E07` |

</details>

The wake is `0x0083A030(body, 0)`¹. Unless its second argument is set², it leaves a static or kinematic body (`+0xE8` bit `0x1` or `0x2`) as it is³. For any
other body it sets the activation state `+0xF4` to 1 unless the state is 4 or 5⁴, and it
clears the dword `+0xF8`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A4DF0`-`0x006A4DF2`, `0x006A4E05`-`0x006A4E07` |
| ² | `0x0083A030` |
| ³ | `0x0083A034` |
| ⁴ | `0x0083A03D`-`0x0083A04B` |
| ⁵ | `0x0083A055` |

</details>

### Bullet bodies outside the member list

Three Bullet functions are not in [`bullet-physics-members.tsv`](bullet-physics-members.tsv):

- `0x008531F0` is `btRigidBody::applyDamping`, called from `0x00857E70`. It multiplies the linear
  velocity `+0x150` by `(1 - linearDamping)` to the power of the time step (damping at `+0x1E0`, via
  `powf`) and the angular velocity `+0x160` the same way with `+0x1E4`.
  - `0x00857E70(world, step)` walks the same array as `0x00858560`: for each body whose flags `+0xE8` have neither bit of
    `0x3` it calls `0x008537B0(body, step)`, `0x008531F0(body, step)` and `0x00853AE0(body, step, body + 0x50)`
   ¹.
- When the additional-damping byte `+0x1E8` is set, `0x008531F0` goes on to scale both velocities by
  `+0x1EC` when their squared lengths are below `+0x1F4` (angular) and `+0x1F0` (linear). It then
  pulls each velocity shorter than its damping value toward zero by 0.005, or zeroes it when it is
  no longer than 0.005.
- `0x008324B0` is the `btCompoundShape` destructor body that the deleting destructor `0x00832530` calls.
  It writes the `btCompoundShape` vtable `0x01CCD7A8`², frees the dynamic AABB tree at `+0x60`
  when there is one (`0x00840FC0`, then the aligned free `0x0085E710`), and frees the child array at `+0x28`
  when it is set and the byte `+0x30` says the shape owns it³.
  - `0x00840FC0(tree)` runs `0x00841010(tree)`, frees the array at `+0x30` with `0x0085E710` when it is set and the byte
    `+0x38` is not 0, and leaves `+0x30` 0, the byte `+0x38` 1 and the qword `+0x24` 0⁴.
- `0x008324B0` then sets `+0x30` to 1 and zeroes `+0x28` and the qword at `+0x1C`⁵,
  and leaves the `btCollisionShape` vtable in place: it writes `0x01CCD3C8` last⁶.
- `0x006A3E20` converts a 3x3 rotation, rows 16 bytes apart, to a quaternion `x, y, z, w`: from the
  trace when it is positive, otherwise from the largest diagonal element. The linker placed it at
  `0x006A3E20`, outside both Bullet ranges; its only callers are Bullet's `0x0083B050`⁷,
  `0x0083B580`⁸ and `0x0084C6B0`⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00857EA0`-`0x00857EE5` |
| ² | `0x008324CE` |
| ³ | `0x008324F3`-`0x008324FB` |
| ⁴ | `0x00840FD7`-`0x00841000` |
| ⁵ | `0x00832505`-`0x0083250D` |
| ⁶ | `0x00832518` |
| ⁷ | `0x0083B3DC` |
| ⁸ | `0x0083B6A8` |
| ⁹ | `0x0084C855` |

</details>

`0x00841010(tree)` empties a tree: with a root it frees the nodes under it¹, then the spare node `+0x08`,
then the root; without one it frees only the spare node. It leaves `+0x00` and `+0x08` 0, stores -1 in `+0x10` and 0
in `+0x18`, and treats the array `+0x30` as `0x00840FC0` does².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008414E0` |
| ² | `0x0084101F`-`0x00841094` |

</details>

`0x008414E0(tree, node)` frees a node together with everything below it. When the node's `+0x30` is not null it first
does the same for the two nodes at `+0x28` and `+0x30`. The node then becomes the tree's spare node `+0x08`, and the
spare node before it is freed, so the last one is left for `0x00841010`. For the tree's root it also zeroes `+0x00`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008414EA`-`0x00841521` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

`PPhysicsRigidBody`, the fields the Bullet route reads and writes:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x028` | `f32[3]` | centreOfMass | subtracted from every child's position in the compound |
| `+0x038` | `f32[3]` | position |  |
| `+0x048` | `f32[4]` | orientation | quaternion x, y, z, w |
| `+0x058` | `f32[3]` | inertia | all zero: computed from the compound shape |
| `+0x068` | `f32[3]` | linearVelocity |  |
| `+0x078` | `f32[3]` | angularVelocity |  |
| `+0x088` | `f32[3]` | scale | multiplies every child's scale |
| `+0x098` | `void*` | material | friction at `+0x04`, restitution at `+0x08` |
| `+0x0B0` | `u32` | childCount | bit `0x80000000` is a flag; one child is stored inline at `+0xB8` |
| `+0x0B8` | `void*` | children | the child array, or the single child itself |
| `+0x0C0` | `f32[2]` | damping | linear, angular |
| `+0x0E0` | `u8` | collisionGroup | index into the world's mask table |
| `+0x0E4` | `f32` | mass | 0: the children's summed mass |
| `+0x0E8` | `u8` | motionType | 0 static, 1 dynamic, 2 kinematic |
| `+0x0E9` | `u8` | inWorld | set when the Bullet body is in a world |
| `+0x118` | `void*` | bulletBody | btRigidBody, set once |
| `+0x120` | `void*` | compoundShape | btCompoundShape |

The construction info `0x0069FB10` fills, as `0x008542B0` reads it:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `f32` | mass |  |
| `+0x08` | `void*` | motionState | 0 |
| `+0x10` | `f32[16]` | startWorldTransform | identity |
| `+0x50` | `void*` | collisionShape | the compound |
| `+0x60` | `f32[4]` | localInertia |  |
| `+0x70` | `f32[2]` | linearDamping, angularDamping | from `+0xC0`, clamped to 0..1 by `0x00854080` |
| `+0x78` | `f32[2]` | friction, restitution | from the material |
| `+0x80` | `f32` | linearSleepingThreshold | 0.8 |
| `+0x84` | `f32` | angularSleepingThreshold | 1.0 |
| `+0x88` | `u8` | additionalDamping | 0 |
| `+0x8C` | `f32` | additionalDampingFactor | 0.005 |
| `+0x90` | `f32` | additionalLinearDampingThresholdSqr | 0.01 |
| `+0x94` | `f32` | additionalAngularDampingThresholdSqr | 0.01 |
| `+0x98` | `f32` | additionalAngularDampingFactor | 0.01 |

The default instance of `PPhysicsWorldBase`¹: gravity (0, -9.8, 0) at `+0x00`, 1.0 at `+0x10`, and the
broadphase box from (-5000, -5000, -5000) at `+0x14` to (5000, 5000, 5000) at `+0x24`. It also zeroes `+0x34` to
`+0x5F`² and leaves `+0x0C`, `+0x20` and `+0x30` as they are. With a null instance pointer it
writes nothing³, and it returns 1 on both paths⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0068B9E0` |
| ² | `0x0068BA24`-`0x0068BA37` |
| ³ | `0x0068B9E3` |
| ⁴ | `0x0068BA3B` |

</details>

`PPhysicsWorld` has its own construct slot `0x006886D0`: it zeroes all `0xE8` bytes and writes the same gravity, 1.0 and
box through `0x00691490`¹. `0x00691490` also fills the 15 words at `+0x78`, the collision mask of
each group: `0xFFFD` for group 1, 3 for group 2 and `0xFFFF` for every other group². With a
null instance pointer `0x006886D0` writes nothing³, and it returns 1 on both paths⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006886E9`, `0x006886F1` |
| ² | `0x0069154B`-`0x00691561` |
| ³ | `0x006886DC` |
| ⁴ | `0x006886F6` |

</details>

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| `.phyre` files in the archive | 35,984 (27,154,292,432 bytes) |
| files containing the text `Physics` | 0 |
| files containing `PPhysicsWorld` or `PPhysicsRigidBody` | 0 |
| control: files containing `PEffect` | 2,184 |
| control: files containing `PContextSwitch` | 2,184 |

No shipped cluster declares or instantiates a `PPhysics` class, so even with the manager enabled the
class-descriptor callback would have no instances to visit.

### Columns of bullet-physics-members.tsv

One row per function, 467 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the function's entry address: 453 from `0x00830760` to `0x00861C80` and 14 from `0x0087F180` to `0x00880020` |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

Six statistics globals of the library, all 0 in the zero-filled tail of `.data`. Like the rest of the library they
run only inside a world, which the game never builds (above).

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EAF390` | `i32` | 0 | the count of pair removals: the hashed pair cache's remove `0x00848960` adds 1 on entry, before it orders the two proxies by their id `+0x18` and looks the pair up | `0x00848960` (`0x00848971`, `inc`) | only that increment |
| `0x02EAF394` | `i32` | 0 | the count of pair-add requests: `0x00848170` adds 1 before the filter test (the callback at the cache's `+0x28`, or the two proxies' group and mask words `+0x08`/`+0x0A`) and the jump to the insert `0x008485E0` | `0x00848170` (`0x0084817F`, `inc`) | only that increment |
| `0x02EAF398` | `i32` | 0 | the count of pair lookups: `0x00848270` adds 1 on entry | `0x00848270` (`0x00848275`, `inc`) | only that increment |
| `0x02EAF39C` | `i32` | 0 | the count of overlapping pairs, which the game only lowers: by 1 for each pair `0x00848880` removes after the callback's test (`0x008488C0`, removal through `+0x10`), and for each pair the sweep-and-prune pass `0x00838D80` finds no longer overlapping on the three 16-bit axes (`0x00838F60`-`0x00838F89`) | `0x00848880` (`0x008488DA`, `dec`); `0x00838D80` (`0x00838FAE`, `dec`) | only those decrements |
| `0x02EAF3C0` | `u8` | 0 | the no-deactivation switch: the world step `0x008588A0` sets it, when the world has a debug drawer (`0x00858938`), to bit `0x10` of the drawer's debug mode (`0x0085894F`-`0x00858955`); while it is non-zero `0x00858C80` puts no body to sleep | `0x008588A0` (`0x00858957`) | `0x00858C80` (`0x00858DA7`) |
| `0x02EAF3CC` | `i32` | 0 | the count of split-impulse recoveries: each of the two contact passes `0x0085A900` and `0x0085AC50` adds 1 for a contact row whose penetration term `+0xA8` is not 0 | `0x0085A900` (`0x0085A91F`, `inc`); `0x0085AC50` (`0x0085AC6B`, `inc`) | only those increments |

No other instruction reaches these six globals.

Five more words of the library, which run only inside a world too:

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F44CC0` | `u8` | 1 | report once: the AABB update `0x00840DF0`, for an object whose box overflows, prints "Overflow in AABB, object removed from simulation" (`0x01CCE6A0`) and the bug-report line (`0x01CCE6E0`) through the debug drawer's slot `+0x40` only while it is set, and clears it | `0x00840DF0` (`0x00840EFE`, 0) | `0x00840DF0` (`0x00840ED7`) |
| `0x02EAF388` | `i32` | 0 (zero-filled tail of `.data`) | the most nodes one walk of a bounding-volume tree has visited: each of the four tree walks keeps the larger of it and its own count | `0x008456B0` (`0x008457E3`); `0x00845800` (`0x00845F1B`); `0x00846040` (`0x0084614E`); `0x00846170` (`0x008465D7`) | the same four (`0x008457D1`, `0x00845EDB`, `0x0084613C`, `0x0084658A`) |
| `0x02EAF3B8` | `i32` | 0 (zero-filled tail of `.data`) | the count of penetration-depth checks: the GJK closest-points routine `0x0084CB30` adds 1 before it calls the depth solver (`0x0084D3E9`) | `0x0084CB30` (`0x0084D38D`, `inc`) | only that increment |
| `0x02EAF3BC` | `i32` | 0 (zero-filled tail of `.data`) | the count of GJK checks: `0x0084CB30` adds 1 on each run, after its two-dimensional test of the shape types 17 and 18 | `0x0084CB30` (`0x0084CCDA`, `inc`) | only that increment |
| `0x02EAF3C4` | `i32` | 0 (zero-filled tail of `.data`) | the next rigid-body id: `0x008542B0`, which builds a rigid body from its construction info, gives the body the value at `+0x234` and adds 1 | `0x008542B0` (`0x00854490`) | `0x008542B0` (`0x00854477`) |
| `0x02EAF3C8` | `i32` | 0 (zero-filled tail of `.data`) | the count of continuous-collision sweeps: `0x00857970` adds 1 for a body whose step moves it farther than its non-zero threshold `+0x118` and whose shape type is below `0x14`, then sweeps the shape (`0x00857A39`-`0x00857AAE`) | `0x00857970` (`0x00857A9D`, `inc`) | only that increment |

`0x00840DF0(world, object)` asks the object's shape `+0xD0` (slot `+0x08`) for its box at the transform `+0x10`, then
subtracts `[0x01F44CC4]` (0.02) from each minimum and adds it to each maximum¹. An object with
`0x1` of `+0xE8` set, or one whose box diagonal squared is below `[0x01CCE8A8]` (1e12), has the box set on its proxy
`+0xC8` through slot `+0x18` of the broadphase at the world's `+0x78`, with the world's `+0x28`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00840E02`-`0x00840E8D` |
| ² | `0x00840E93`-`0x00840EC4`, `0x00840F54`-`0x00840F71` |

</details>

Any other object gets `0x0083A3A0(object, 5)` and no box. The report then needs the byte `0x01F44CC0` set and a drawer at
the world's `+0x80`; it clears the byte and prints four texts through the drawer's slot `+0x40`: "Overflow in AABB,
object removed from simulation"¹, the bug-report line², "Please include above information,
your Platform, version of OS."³ and "Thanks."⁴⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CCE6A0` |
| ² | `0x01CCE6E0` |
| ³ | `0x01CCE730` |
| ⁴ | `0x01CCE778` |
| ⁵ | `0x00840ECA`-`0x00840F41` |

</details>

`0x00857970(world, step)` sets each body's `+0x110` to 1.0 and skips a body whose state `+0xF4` is 2 or 5 or whose flags
`+0xE8` have a bit of `0x3`¹. For the others `0x00853AE0(body, step, &next)` gives the next
transform, from the body's transform `+0x10` and its linear and angular velocities `+0x150` and `+0x160` through
`0x0084C6B0`². The sweep runs when the threshold `+0x118` is not 0, the squared move from `+0x40`
to the next origin is above the threshold squared and the shape type is below `0x14`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008579F0`-`0x00857A24` |
| ² | `0x00853AE4`-`0x00853B01` |
| ³ | `0x00857A2A`-`0x00857A97` |

</details>

The sweep is `0x0083B580(world, sphere, body + 0x10, &next, &result, 0.0)` with a sphere and a result object (vtable
`0x01CCF768`) that takes its group and mask from the words `+0x08` and `+0x0A` of the proxy `+0xC8`¹. A fraction below 1.0² is stored at `+0x110`, the next transform is taken again
with `step * fraction`, and `+0x110` is set to 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00857AA3`-`0x00857B68` |
| ² | `0x01CEBBA8` |
| ³ | `0x00857B6D`-`0x00857B94` |

</details>

The sphere is then destroyed through `0x00830C40`¹. `0x00831990` builds only the sphere's base
part: the type `0x23` at `+0x08` and 0 in the qword `+0x10`², the vtable `0x00D7A770`, the scale
1.0, 1.0, 1.0, 0 at `+0x20` and the margin 0.04 at `+0x40`³. The caller then stores the
sphere's vtable `0x00D7AA18`, the type 8 at `+0x08` and the body's radius `+0x114` at `+0x30` and `+0x40`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00857B9B`-`0x00857BA3` |
| ² | `0x00830C20`-`0x00830C3C` |
| ³ | `0x00831999`-`0x008319C1` |
| ⁴ | `0x00857B13`-`0x00857B2A` |

</details>

Every body not skipped ends with `0x00853B10(body, &next)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00857BA9`-`0x00857BB0` |

</details>

</details>

## Modding notes

- The whole route is dormant. Adding `PPhysicsWorld` and `PPhysicsRigidBody` objects to a cluster is
  not enough: the manager at `0x02E4AFF0` also needs its enable byte and its dispatcher, solver and
  collision configuration, which no code in the game creates.
- Set the motion type, mass and inertia before the Bullet body is built; `0x0069FB10` runs once per
  body.
- A dynamic body with mass 0 is not static: it takes its children's summed mass. With zero inertia as well, its
  inertia is computed for mass 0 and is zero, so no torque or contact turns it and it rotates only with the angular
  velocity it is given (`+0x78`); author the mass or the inertia.
- A body without a material on itself or on any child is never built (return 9).
- Damping outside 0..1 is clamped by `0x00854080`.
- Bullet's allocator hooks are four pointers from `0x01F44CE0` (allocate, free, aligned allocate at
  `0x01F44CF0`, aligned free); `0x0085E680` counts live aligned allocations at `0x02EAF6C4` and calls the
  hook.

## Related

- PhyreEngine: the engine whose `PPhysics` classes wrap
  Bullet.
- [Movement bodies and separation](../Movement-And-Pathfinding/movement-bodies-and-separation.md):
  the collision bodies the game actually uses for actors.
- [Heading and speed to position](../Movement-And-Pathfinding/heading-speed-to-position-delta.md):
  how actors move without physics.
- [`bullet-physics-members.tsv`](bullet-physics-members.tsv): the library's functions in its two link ranges.
- The field accesses of the `PPhysics` classes' class descriptors and vtables, one table per class:
  - [`bullet-physics-pphysics-capsule-base-accesses.tsv`](bullet-physics-pphysics-capsule-base-accesses.tsv);
  - [`bullet-physics-pphysics-character-camera-accesses.tsv`](bullet-physics-pphysics-character-camera-accesses.tsv);
  - [`bullet-physics-pphysics-character-controller-base-accesses.tsv`](bullet-physics-pphysics-character-controller-base-accesses.tsv);
  - [`bullet-physics-pphysics-character-controller-bullet-accesses.tsv`](bullet-physics-pphysics-character-controller-bullet-accesses.tsv);
  - [`bullet-physics-pphysics-cylinder-base-accesses.tsv`](bullet-physics-pphysics-cylinder-base-accesses.tsv);
  - [`bullet-physics-pphysics-interface-base-accesses.tsv`](bullet-physics-pphysics-interface-base-accesses.tsv);
  - [`bullet-physics-pphysics-interface-bullet-accesses.tsv`](bullet-physics-pphysics-interface-bullet-accesses.tsv);
  - [`bullet-physics-pphysics-rigid-body-base-accesses.tsv`](bullet-physics-pphysics-rigid-body-base-accesses.tsv);
  - [`bullet-physics-pphysics-shape-base-accesses.tsv`](bullet-physics-pphysics-shape-base-accesses.tsv);
  - [`bullet-physics-pphysics-shape-bullet-accesses.tsv`](bullet-physics-pphysics-shape-bullet-accesses.tsv);
  - [`bullet-physics-pphysics-sphere-base-accesses.tsv`](bullet-physics-pphysics-sphere-base-accesses.tsv);
  - [`bullet-physics-pphysics-tapered-capsule-accesses.tsv`](bullet-physics-pphysics-tapered-capsule-accesses.tsv);
  - [`bullet-physics-pphysics-tapered-cylinder-accesses.tsv`](bullet-physics-pphysics-tapered-cylinder-accesses.tsv);
  - [`bullet-physics-pphysics-world-base-accesses.tsv`](bullet-physics-pphysics-world-base-accesses.tsv);
  - [`bullet-physics-pphysics-world-bullet-accesses.tsv`](bullet-physics-pphysics-world-bullet-accesses.tsv).

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 3 calls with 2 other topics</summary>

**Sound and music** (explained on [audio manager](../Sound-And-Music/audio-manager.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x005CC900`](bullet-physics.md) | is called by | [`0x00211840`](../Sound-And-Music/audio-manager.md) (on audio manager) |

**Game files and data tables** (explained on [game application](../Engine-Core/game-application.md), [prefetch manifests](../Game-Files-And-Data-Tables/prefetch-manifests.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x005CC900`](bullet-physics.md) | is called by | [`0x0019F620`](../Graphics/effect-file-list.md) (on effect file list)<br>[`0x001D9400`](../Game-Files-And-Data-Tables/prefetch-manifests.md) (on prefetch manifests) |

</details>
