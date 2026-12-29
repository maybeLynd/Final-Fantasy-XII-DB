[Home](../../README.md) / [World, areas and travel](README.md) / Zone changes

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Zone changes: mapjump and the other jump verbs, the loading flags, the moment the new zone is ready and what names a map | system | World, areas and travel | Changing areas and travel | From the script line mapjump(map, entrance, mode) to the frame the new zone runs: the verb's wait and request, the transition record in the save data, the fade, the tick that tears the old zone down and starts the load, the pending-load and busy masks, the ready point, the scene loader, the jump-index verbs, the jump lock and the field id's file table. | 0x00354D00, 0x00355350, 0x00314440, 0x003145E0, 0x00314020, 0x0032FC30, 0x0032FCA0, 0x003321E0, 0x002620E0, 0x0034AD70 |

## What the player sees

You walk into the glowing edge of an area, or a scene ends and the story moves the party somewhere else. The screen
fades to black, or to white for a crystal teleport, the next area loads, the party appears at that area's entrance and
the screen fades back in. While the screen is dark nothing moves and the menu cannot be opened.

The same thing happens when a scene moves the party, when a gate crystal sends you to another region
and when a save is loaded. A second jump asked for while one is already under way is ignored, and a
scene can hold a jump back until it is ready to let the party go.

## How it works

### The script asks with the mapjump verb

A zone change starts as the script verb `0x8D`, which the script sources call `mapjump(map, entrance,
mode)`. Its handlers are read from the family-0 verb table at `0x01EED700`, one 32-byte record per verb from `+8`
([verb dispatch](../Scripts-And-Script-Commands/verb-dispatch.md)): record `0x8D` holds the Start handler
`0x00354D00` at `+0` and the Poll handler `0x00355350` at `+8`, and its result slot `+0x18` is 0, so the verb has no
End handler.

The Start handler `0x00354D00` pops the three arguments in reverse into the verb's context words (`ctx[3]`
= mode, `ctx[2]` = entrance, `ctx[1]` = map). When byte `0x02064AD3`¹ is 2 it calls
`0x001831A0`. It then calls `0x005C5230`, which is `xor eax, eax; ret`, so `ctx[0]` is always 0 and the
handler always returns 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00229EA0` |

</details>

The Poll handler `0x00355350` runs every frame. In state 0 it does the following, in order:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Takes the current field context `c = 0x002640C0()` (`[0x02099D70]`). |   |
| 2 | When `c+0x28` is 0 and byte `c+0x16` is 0 it waits (returns 1) while `0x02099DB8` is non-zero or while `0x00264830` finds a manager with `+0x10` bit `0x1` and `+0x200` bit `0x4` set (the jump lock). It asks both every time, `0x00264180` first; a scene's context (`c+0x28` non-zero) or a set `c+0x16` skips both waits. | `0x00264180`<br>`0x0035539C`-`0x003553B6`<br>`0x00355391`-`0x0035539A` |
| 3 | Calls `0x001D6AE0(map)`, which loads the prefetch manager `[0x01F82CF0]` and tail-jumps with it and the map to the `ret 0` stub `0x0016D6A0`: a no-op. | `0x001DADA0`<br>`0x001D6AF7` |
| 4 | Calls `0x00314440(map, entrance, mode, 1)`. A non-zero result means the resource queue is busy; the poll returns 1 and tries again next frame. |   |
| 5 | Sets `ctx[0]` = 1 and returns 1 in that call: `edi` is already 1, so the `cmovne` at `0x003553DE` leaves 1 whatever `c+0x28` holds. The state 1 test runs from the next frame's poll. | `0x003553D8`<br>`0x003553CA`<br>`0x003553DA`-`0x003553E1` |

In state 1 the poll returns 1 while `c+0x28` is 0 and 0 (done) once it is non-zero. `+0x28` is the index
of the actor manager the script runs in: 0 for the zone's own scripts, 1 to 3 for a scene. So a jump
asked for by a scene completes and the scene continues, while a jump asked for by the zone's own
script waits until the jump tears that script down. State 2 calls `0x002EF890` and returns done; nothing
in the Start handler produces it. Any other state returns done with no call¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00355384`-`0x0035538F` |

</details>

### The request

`0x00314440(map, entrance, mode, nonblocking)` is the one funnel every jump passes through:

```c
if (0x00408B00() == 0 && map == 0) map = 0xC;          // byte 0x02B62DB9: input channel mode
if (0x01EED064 < 0) {                                   // no jump pending
    r = 0x003145E0(map, entrance, mode, nonblocking);   // staging
    if (nonblocking && r != 0) return r;              // resource queue busy: caller retries
    0x0026A5F0(0);                                      // request managers 0..3 for the tick's unload
    if ((mode & 1) == 0 && 0x002EFD20(2) == 0) {        // fade slot 2 idle
        0x002EFE40(6); 0x002EFE50(0xFF);
        0x002EFA70(2, ~(mode * 2) & 8, 0, (mode >> 1) & 1);
    }
    0x002E1C40(0, 2); 0x00254AC0(); 0x00183240(0);
    0x001D6C40(0x01EED064);                               // file cache: "[FileCache] OnMapJumpBefore (%d)"
    0x00182D80();
}
return 0;
```

`mode` bit `0x1` set means no fade-out from this request; bits `0x2` and `0x4` shape the fade call. A request made
while `0x01EED064` is non-negative is dropped without error. `0x0026A5F0(0)` ORs the bits under mask `0xF` into the
manager request mask `0x02099ABC` (requesting manager 0 also requests 1, 2 and 3).

A request dropped this way answers 0, as an accepted one does¹, so the poll
`0x00355350` moves to state 1 as it would for an accepted jump². The poll does not read
`0x01EED064`: in state 0 it waits only on the two tests of step 2³ and on a non-zero answer from
`0x00314440`, which step 4 retries⁴, so it cannot tell a dropped request from an accepted one.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00314471`-`0x00314478`, `0x00314512` |
| ² | `0x003553CF`-`0x003553D8` |
| ³ | `0x0035539C`-`0x003553B6` |
| ⁴ | `0x003553D4`-`0x003553D6` |

</details>

Callers of `0x00314440`: the mapjump poll¹, `0x00280140`², `0x00394130`³, `0x0050C8A0`⁴, the load-completion callbacks `0x00331920`⁵ and `0x003318C0`⁶, and `0x00319F50`⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003553CF` |
| ² | `0x0028027C` |
| ³ | `0x003941FC` |
| ⁴ | `0x0050C8B6` |
| ⁵ | `0x0033194E`, `0x0033197F` |
| ⁶ | `0x003318E5`, `0x00331914` |
| ⁷ | `0x0031A0F1` |

</details>

### Staging and the transition record

`0x003145E0(map, entrance, mode, nonblocking)` runs in this order:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x0032E520(0)` drains the resource queue; with `nonblocking` it calls `0x0032E520(1)` instead and returns 1 when the queue is busy, before any write. | `0x00314623`<br>`0x0031460E`<br>`0x00314617` |
| 2 | `0x0026E0D0(0, 0)`, busy bit `0x1000` set (`0x003601B0(0xC)` at `0x0031463E`), `0x0026A5F0(1)`, `(2)`, `(3)`. |   |
| 3 | The transition record in the persistent payload: `+0x104C` = old `+0x1044`; `+0x1044` = map, also copied to `0x01EED064`; `+0x1050` = old `+0x1048`; `+0x1048` = entrance; `+0x1054` = mode; `+0x1058` = `0x00264F90(map)`, the persistence group; `+0x105C` = map; `+0x1062` bit `0x20` cleared. | `0x002EF2B0` |
| 4 | `0x005C5230()`, which returns 0; `0x022C2540` = 0; `0x002EFA70(3, 0, 1, 0)` (fade slot 3, `0x00314700`). | `0x003146E5` |
| 5 | Steps 5 and 6 run only when `0x01EED064` is non-negative: `s = 0x00236760()` (bit `0x1000` of `[0x02EBF190]+4`). For destination `0xC`: `0x00287D00(0)` and `0x01E0C3EC` = 1. For any other destination the map id is written to the runtime buffer at `0x002EF640() + 0x4E664` only when `s` is 0, and `0x003C8670()` runs whatever `s` is. | `0x00314705`-`0x0031470C`<br>`0x00314731`<br>`0x00314744` |
| 6 | Autosave: when `0x0020E500(map, 0x00265270(), entrance)` returns non-zero, staging zeroes three stack buffers of `0x80`, `0x80` and `0x400` bytes, then `0x00229B40(s)`, `0x005844A0(buffers, 1, s)`, `0x00584580()` and `0x00583260()` capture the runtime state and create the autosave widget `0x0057E4D0`. The middle argument of `0x0020E500` is the low 16 bits of the result of `0x00265270`, sign-extended. | `0x00314774`-`0x0031477B`<br>`0x003147BB`-`0x003147E9`<br>`0x00314771` |
| 7 | Staging then returns 0, and the funnel goes on to `0x0026A5F0(0)` and the slot-2 fade. | `0x003147F6` |

Field `0xC` is the title map (`ttl_a01`, see the file table below): a request for map 0 becomes `0xC`
when the input channel mode is 0, and staging `0xC` skips the runtime-buffer write.

`0x00314530` is the restore path: it arms the loading icon¹, requests managers 1, 2, 3
and 0², sets `+0x1062` bit `0x20`³, copies `+0x1044` to `0x01EED064` and
`+0x105C`⁴, calls `0x005C5230`⁵ and clears `0x022C2540`⁶.
It then starts fade slot 2 with `0x002EFE40(6)`, `0x002EFE50(0xFF)` and `0x002EFA70(2, 0, 0, 0)`⁷, sets `0x022C2528` = 1⁸, notifies the file cache with `0x001D6C40(0x01EED064)`⁹ and tail-jumps to `0x00182D80`¹⁰.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001831A0`, `0x00314534` |
| ² | `0x00314539`-`0x00314559` |
| ³ | `0x00314563` |
| ⁴ | `0x00314575`, `0x00314586` |
| ⁵ | `0x0031458C` |
| ⁶ | `0x00314596` |
| ⁷ | `0x003145A0`-`0x003145BA` |
| ⁸ | `0x003145C5` |
| ⁹ | `0x003145CF` |
| ¹⁰ | `0x003145D8` |

</details>

Unlike the funnel it tests neither `0x01EED064` nor `0x002EFD20(2)` and does not set busy bit `0x1000`, so the
fade always starts. `0x003145E0` is also called by the area initialisation `0x00266D10`¹.
`0x00314D00(v)` writes bit `0x4` of `+0x1062`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00267127` |

</details>

### The tick tears the old zone down and starts the load

`0x00314020`, the simulation tick, runs this before any actor:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x0025BFB0` drains the request mask `0x02099ABC`. When bit `0x1` is set, it calls `0x0026CE60(m)` for every requested manager from 4 down to 0 and clears the party roster `0x0209A1F0` to `0x0209A208`. Whether or not that bit is set, it then unloads every requested manager, again from 4 down to 0, with `0x002628B0(m)` and clears its bit. | `0x0025BFD6`-`0x0025C01F`<br>`0x0025C027`-`0x0025C052` |

   `0x0026CE60` changes nothing for a manager that is still running: it returns at once while the manager's `+0x10` bit
   `0x1` is set or its `+0x13` is 0¹, and `0x002628B0` clears that bit afterwards².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026CE94`-`0x0026CEA2` |
| ² | `0x00262DA8` |

</details>

   Past that test, `0x0026CE60` sets that bit only if `+0x13` is still set, clearing it¹; for m 0
   it ends either way with `0x00253A30()`, `0x002EA650()` and `0x00233CF0()`². `0x0026CE60` is told on
   [Actor managers](../Characters-And-Objects/actor-managers.md#the-record-pool).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026D2D9`-`0x0026D305` |
| ² | `0x0026D374`-`0x0026D37E` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 2 | `0x01EED060` is reset to -1 when non-negative. |   |
| 3 | When `0x01EED064` is non-negative: two console lines, `0x0032FC30(0, map)`, then `0x01EED064` = -1. | `0x00D103E0`, `0x00D10420` |

`0x0032FC30(0, map)` calls `0x003EA6E0(map, byte 0x022C6D1D)`, then `0x0032FCA0(0, map)`, `0x0025D4D0(0)`, and sets
bit `0x1` of `0x022C6E48`, the start hold. A branch guarded by `0x005C5230(5)` is dead in this build.

That dead branch calls `0x003319D0(map)`. It takes the zone's `.ebp` path (kind 5, index
`map * 3`) and makes four sibling paths with `0x00331F50`, which replaces every occurrence of one
substring with another: the folder `global` becomes `entry`, `entry`, `treasure` or `icon` and the
extension `eps`, `ard`, `eps` or `icn`.

The branch would read each into a block labelled `POSENT`, `MAPARD`, `TREENT` or `NV_ICON` with the source name
`atelload.c` (`0x0036C750` cuts a path to its file name), with the completions `0x003320E0`, `0x003320D0`, `0x00332110` and
`0x00332100`, but only when `0x0032E400(0xFF, path)` returns more than 0¹. For kind `0xFF` that function returns -1 before any lookup², so none of the four
is read, whether it exists or not.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00331CEE`, `0x00331D77`, `0x00331E01`, `0x00331E8D` |
| ² | `0x0032E404`-`0x0032E43D` |

</details>

### Where the files come from

`0x0032FCA0(m, ctx)` unloads the manager¹, resets it², stores `ctx` at
`0x022C6D28[m]` and `0x022C6D40[m]`, and chooses the resource kind and base index:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002628B0` |
| ² | `0x0032ED80` |

</details>

| Manager | Kind | Base index | Used for |
|---:|---:|---|---|
| 0 | 5 | `ctx * 3` | the zone |
| 1 to 3 | 8 | `ctx * 4` | event scenes |
| 4 | 1 | `ctx + 0x6B` | the fifth manager |

It then queues the asynchronous loads, each setting a bit of the manager's pending mask
`0x022C6E48 + m*8` that its completion callback clears:

| Load | Pending bit | Condition |
|---|---:|---|
| `base + 2` (callback `0x00331760`, buffer `0x022C6E98[m]`) | `0x1000` | managers 1 to 3 |
| `base + 1` (callback `0x003302B0`, buffer `0x022C6E70[m]`) | `0x2000` | managers 0 to 3 |
| `base + 3` from kind 8 (callback `0x00331820`) | `0x8000` | managers 1 to 3 |
| `base + 3` from kind `0x25` (callback `0x003317C0`) | `0x4000` | managers 1 to 3 |
| the primary payload, `0x00330310(m, ctx, ns, base)` (callback `0x003304A0`) | `0x20000` | all |

Pending bit `0x1` is a start hold, not a load. `0x0032ED70(m)` sets it, `0x0032F6C0(m)` reads the mask without
it, and `0x00332130(m)` clears it; when the mask thereby becomes 0, `0x00332130` clears manager `+0x11` bit `0x8`
and calls `0x0032F1B0(m)` to finalise the manager. For the zone, `0x00378120` (called by `0x003775D0` at
`0x003776DD`) binds the new area's navigation data and then calls `0x00332130(0)`, so the zone's actors and
scripts cannot start before its navigation exists.

### The busy mask

`0x022CB720` is a 32-bit mask of reasons the game is busy: `0x003601B0(n)` sets bit `1 << n`, `0x003601C0(n)` clears it,
`0x00360360(n)` tests it, `0x00360100` and `0x00360370` zero it¹. Every call
site, with the argument loaded into `ecx` before the call:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003601B0`-`0x003601CF`, `0x00360360`-`0x0036036E` |

</details>

| `n` | Bit | Set by | Cleared by |
|---:|---|---|---|
| 3 | `0x8` | `0x00228130` (`0x0022826D`) | `0x00228130` (`0x00228187`) |
| 6 | `0x40` | `0x003615F1` | `0x00361469` |
| 7 | `0x80` | `0x003321E0` (`0x00332244`): a manager has a pending load | `0x003321E0` |
| 10 | `0x400` | `0x0037C4D0` | `0x0037C6C8` |
| 11 | `0x800` | `0x002628B0` (`0x00262BA8`), the manager unload | `0x002620E0` (`0x002621AD`) |
| 12 | `0x1000` | `0x003145E0` (`0x0031463E`), `0x002678C0` (`0x002678F5`) | `0x002620E0` (`0x002621BC`), `0x0025D580` (`0x0025D5B3`) |
| 13 | `0x2000` | `0x00344CAE`, `0x0034571B` | `0x00345169`, `0x003464F2` |
| 15 | `0x8000` | `0x00360710` (`0x003607E1`, `lea ecx, [rbp + 0xe]` with `ebp` 1 from `0x0036078B`) | `0x003603F0` (`0x00360424`, `0x00360440`), `0x00360A20` (`0x00360A36`) |
| 16 | `0x10000` | `0x0035B840` (`0x0035B881`) | `0x0035B8FC` |
| 18 | `0x40000` | `0x00342C90` (`0x00342C99`) | `0x00343325` |
| 19 | `0x80000` | nine party-command verb bodies (`0x0034C3B1`, `0x0034CCD9`, `0x0034CE3B`, `0x0034D542`, `0x00350184`, `0x00350D17`, `0x00351A66`, `0x003521C8`, `0x00352B05`) | `0x0034C398`, `0x0034CE18`, `0x003506B4`, `0x0034D465` |

The clears at `0x0034C398`, `0x0034CE18` and `0x003506B4` load `lea ecx, [rax + 0x13]` only when `0x003596B0()` has
returned 0¹, so their argument is 19.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0034C38A`-`0x0034C395`, `0x0034CE0A`-`0x0034CE15`, `0x003506A6`-`0x003506B1` |

</details>

`0x003321E0` sets bit `0x80` when any of the five pending masks has a bit other than bit `0x1` set and clears it
otherwise; it tests the low 32 bits of each mask¹ and ends in a jump to `0x003601B0(7)` or
`0x003601C0(7)`². `0x00360120`, called from the main loop, runs `0x003321E0` and, when the whole mask
is 0 and byte
`0x022CB72A` or `0x022CB72B` is set, runs the resume routine `0x003601D0`. `0x002628B0` zeroes the mask through
`0x00360100`³; the boot routine `0x0022A0B0` calls `0x00360370`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003321E0`-`0x00332232` |
| ² | `0x00332236`-`0x00332244` |
| ³ | `0x00262B9E` |
| ⁴ | `0x0022A39E` |

</details>

### The zone is ready

`0x0025D9E0`, the per-manager field pass, calls `0x002620E0(manager)` at `0x0025DB7D` and `0x0025DC27`. Only
manager 0 gets past its first test (`+0x28` == 0). On the first pass for a load (`+0x10` bit `0x4` clear) it
runs the start work once: `0x00259B30`, `0x003E8980(0)`, `0x0025ACA0`, `0x0026FAD0(0, n, 0)` and `0x0026FAD0(0x1F,
n, 0)` with `n` = `0x0017D490()` when positive, else payload byte `+0x1060` plus 1, read again before each use¹, then `0x00379860(n)`, `0x00379290`, `0x003DE920(0, 1)`, `0x00363B40`, and sets
`+0x10` bit `0x4`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026210E`, `0x00262139`, `0x00262167` |
| ² | `0x002621A4` |

</details>

On every pass that gets past the first test it clears busy bits `0x800` and
`0x1000` (`0x003601C0(0xB)` at `0x002621AD`, then a tail jump to `0x003601C0(0xC)` at `0x002621BC`); a manager other
than 0 returns at once¹ without touching them. This is the moment the new zone counts as started;
with bit `0x80` also clear the mask carries no transition reason.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002621C6` |

</details>

### Scenes use the same loader

The End handlers of verbs `0xE7` and `0xE8` (the `eventread` pair; table records `0xE8` and `0xE9`, first slots
`0x00353080` and `0x003522C0`) call `0x0032FC30(m, id)` and `0x0032ED70(m)` with `m` = the scene slot plus 1, held to 1 to 3,
when `0x00264170()` is non-zero, `0x001C3370()` is not 1 and the slot is not negative¹. `0x00353080`
first calls `0x00314D40(1)`. A scene is therefore loaded into manager 1, 2 or 3 from kind 8 at index `id * 4` when the
verb finishes, through the same pending-mask pipeline as a zone.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003522E6`, `0x003530B7` |

</details>

### The menu scene in manager 3

Two menu tasks load a scene into manager 3 while they are open. A small state machine keeps the state at
`0x02B47748`, the scene id at `0x02B4774C` and an in-use flag at `0x02B47750`:

| Function | What it does |
|---|---|
| `0x003CA140(n)` | when not in use: sets in use, state 1, and the id `0x1B5` for n = 0, `0x1B6` for 1, `0x1B7` for 2, `0x1B8` otherwise |
| `0x003C9FD0(3)` | the step, run each UI frame by `0x00250540` (`0x0025060A`), only while in use and `0x022C6D20[3]` (`0x0032F6E0`) is clear: state 1 runs `0x0032FC30(3, id)` and `0x0032ED70(3)` and becomes 2; state 3, once `0x0032F6C0(3)` reports nothing pending, runs `0x00332130(3)` and becomes 0; state 4, once nothing is pending, runs `0x00332190(3)` and becomes 5 with the flag cleared and the id -1. It answers -1 for an argument other than 3, while not in use, or while `0x0032F6E0(3)` is set (`0x003C9FD4`-`0x003C9FF6`), and 0 on every other path (`0x003CA025`, `0x003CA060`, `0x003CA095`) |
| `0x003CA0C0()` | true in state 2 with nothing pending: the scene is loaded and held |
| `0x003CA1B0(s)` | stores state `s`; the menus call it with 3 to start the held scene |
| `0x003CA0A0()` | while in use, sets state 4 to dispose the scene |
| `0x003CA0F0()` | true when idle: the in-use dword `0x02B47750` is 0 and the state `0x02B47748` is 0, or 5 once `0x022C6D20[3]` is clear |

The menu task `0x002D70F0` starts it with n = 0 for its mode `0x40` and 1 for `0x41`¹; `0x0027F5D0` with
n = 2 for its entry `0x42`². Each waits in its state 8 for `0x003CA0C0` and then calls `0x003CA1B0(3)` in its
state `0xC`. Their close path `0x002D6F90` ends by calling `0x003CA0A0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002D73F3` |
| ² | `0x0027FA00` |
| ³ | `0x002D6FF0` |

</details>

### The jump lock

Verbs `0x599` (`lockmapjump`, handler `0x0034AD70`) and `0x59A` (`unlockmapjump`, `0x0034B1C0`) set and
clear bit `0x4` of byte `+0x200` of the current field context `0x002640C0()`. `0x00264830` reports a lock when
any of managers 0 to 2 (`0x02098E10`, stride `0x288`) has `+0x10` bit `0x1` and `+0x200` bit `0x4` set; the mapjump
poll waits on it, except for a scene's context or a set `c+0x16` (step 2 above).

The only other reader is the `sysucoff` poll¹, which reports the lock in its result for the exit
triggers that test it ([Boss fights](../Battle-Actions/boss-fights.md)). A script that locks and never unlocks
holds those `mapjump` waits and those exits, not every jump.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00346A83` |

</details>

### The jump-index verbs

Immediate verbs keep their handler in the first slot of the following table record. The verbs that read
or write the transition record:

| Verb | Handler | What it does |
|---|---|---|
| `0x8F` `setmapjumppos(i)` | `0x00356E10` | entrance `i` (negative: the current entrance `0x003148B0`) through `0x00377AB0`; places the actor at its position (`0x0026AF80`, or `0x0026B0C0` when the actor's byte `+0x10` is not 0), sets steering mode 0 (`0x0026AE90`) and turns the actor to its angle (`0x0034D1B0`) |
| `0x90` `nowmap()` | `0x0033F310` | payload `+0x1044` (`0x003148F0`), negatives clamped to 0 |
| `0x91` `nowjumpindex()` | `0x0033F7F0` | the entrance `+0x1048` resolved by `0x00264CE0` against manager 0's header: -1 gives `short +0x52`, -2 `+0x78`, -3 `+0x7A`, other negatives `+0x52`, then clamped to 0 or above |
| `0x92` `lastmap()` | `0x0033FC40` | payload `+0x104C` (`0x00314870`) |
| `0x93` `lastjumpindex()` | `0x0033FFF0` | payload `+0x1050` (`0x00314850`) |
| `0xD5` `mapjumpstatus(v)` | `0x0034A250` | bit `0x1` of the `flags3` byte `+0x17` of the running manager slot (`0x002640C0`, `0x0034A26D`-`0x0034A27B`; [actor managers](../Characters-And-Objects/actor-managers.md)) |
| `0x211` `getmapjumpposbyindex(i, ...)` | `0x003538F0` | x, y, z and angle of entrance `i` into four script variables |
| `0x2C5` `effectkeepmapjump(v)` | `0x0033FC20` | `0x0036E9B0(v, 1)` |
| `0x323` `getmapjumpanglebyindex(i)` | `0x00353490` | the angle of entrance `i` |
| `0x365` `getmapdestposbyindex(i, ...)` | `0x00353ED0` | x, y, z and angle of destination `i` into four script variables, through `0x00377900` |
| `0x331` `getmapjumpmode()` | `0x00343930` | payload `+0x1054` (`0x003148D0`) |
| `0x332` `setmapjumpmode(v)` | `0x00343D90` | payload `+0x1054` (`0x00314DA0`) |
| `0x3D1` `setnowjumpindex(i)` | `0x0034AC10` | payload `+0x1048` (`0x00314D80`) |
| `0x40B` `clearmapjumpstatus()` | `0x0033F940` to `0x0025D580` | `0x00238B00(0)`; leaves the `0x02099DA7` hold (`0x00250960`); `0x002E1CD0(1)`; clears busy bit `0x1000`; `0x00225CD0(0x13)`; `0x00226280()` |
| `0x56D` `setposparty_mapjump(x, y, z, angle)` | `0x0033F070` | pops four floats and calls `0x0037D000({x, y, z, 1.0}, angle, 0)`: formation placement of party slots 0 to 3 around the point (`0x0031BD60`, `0x0031BAC0`, `0x0026B0C0`), each member turned to the angle |
| `0x576` `fadeout_check_nextmap(map)` | `0x00343710` | when `0x0026DEF0(map)` is negative, `0x00361200(-1, 1, 1)` fades the four music slots at `0x022CB9F0` |
| `0x4EA` `set_ignore_mapjump_func(v)` | `0x00510720` | pops its argument and tail-jumps to `0x0016D6A0`, a `ret 0` stub: a no-op |

`0x00377AB0(i, out)` looks entrance `i` up in the field data through `0x00264B50`; when there is no such entrance it takes
`[[0x0209A678]] + 0x28` and `+0x2C` when `0x02ADD0D8` is set and neither `0x0209A670` nor `[[0x0209A678]]` is null, else zero,
and passes the angle through `0x003A1C50`.

`0x00264B90(table, manager, i, …)` is the reader under both: table 0 is
the list whose offset is at `+0x54` of the manager's header¹, table 1 the list at `+0x84`². Each list starts with a count, and entry `i` has x, y, z and the angle at
`+0x04 + i × 0x20` to `+0x10 + i × 0x20`; an index at or above the count gives zeros and the result 0.
The aliases -1, -2 and -3 resolve as in `0x00264CE0`. `0x00377900(i, out)` reads table 1 of
manager 0, writes zeros when there is no such record and passes the angle through `0x003A1C50`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00264B50` |
| ² | `0x00264110` |

</details>

`0x0026DEF0(map)` reads the per-area music number table `0x003EAA70` (blocks of 128
area ids under `[0x02B5E0D0]`, entries selected by the story variable `0x00265270()`); when the number is
negative or its byte in `[0x022CBA50]` lacks bit `0x1`¹ it returns `0x5B` while the summon mode
`0x003135C0` is on and `0x5A` while `0x00303EC0` reports non-zero.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00361010` |

</details>

### What names a map

A map is named by one integer, the field id: the first argument of `mapjump`, payload `+0x1044`, and the
index into three tables.

The archive file table is the first:

- `0x0032FCA0` loads a zone from [resource kind](../Game-Files-And-Data-Tables/file-size-tables-fst.md) 5 at index `id * 3`, and `0x002DF980(ns, i)` returns
  `[[0x0215F000 + ns*8] + i*8]`, a path pointer.
- `0x002DF9A0` fills `0x0215F000`. Its ten arms store ten language copies of the kind-5 table
  (`0x0215F028` is written at `0x002DFC03`, `0x002DFC71`, `0x002DFCD1`, `0x002DFD31`, `0x002DFD91`, `0x002DFDE3`,
  `0x002DFE35`, `0x002DFEBF`, `0x002DFF18` and `0x002DFF71`); the `us` copy is `0x01EE23A0`¹.
- Each id has three path pointers, `.ebp`, `.mot` and `.fpk`, of the form
  `PS2Data\plan_master\us\plan_map\<area>\<area><nn>\global\<area><nn>.<ext>`, and `<area><nn>`
  is the zone's internal name:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002DFBFC` |

</details>

| Field id | File |
|---:|---|
| 0 | `tst_a01` (under `plan_work`) |
| `0xC` | `ttl_a01`, the title map |
| `0x132` | `rbn_a18` |
| `0x320` | `nac_b01` |

The `MapRef` resource (kind 9, loaded by `0x00268750`) has 8 bytes per field id; `0x00264F90(id)` reads
its `+6` word, the persistence group written to the transition record. The music table `0x003EAA70` is the
third.

### Where each map change lands

[`zone-changes-and-mapjump-arrivals.tsv`](zone-changes-and-mapjump-arrivals.tsv) has one row for each of the 12,626
map changes of the [door table](../Story-Events-And-Hunts/script-censuses.md), with the columns of that table
that say where the change starts and what it tests, and these:

| Column | Meaning |
|---|---|
| `destination_zone` | the zone script the change loads; `-` when the zone is not one fixed zone |
| `entrance_resolved` | the entry number after the aliases: −1 or any other negative uses `entryDefault`, −2 `entryMinus2`, −3 `entryMinus3` |
| `entries_in_list` | how many records the destination's list `entryPointsA` holds |
| `status` | `entry`; `index past the list: zeros`; `entrance chosen at run time`; or `destination is not one zone` |
| `arrival_x`, `arrival_y`, `arrival_z`, `arrival_angle` | the record's four floats, for `entry` rows |

11,756 rows land on a record. 12 take their entrance from a value the script works out, and 661 have no single
destination: 551 return to the field the party came from, 10 name a field with no `us` zone file, 3 reload the
current map, 1 names field 64, which has no map, and 96 name several zones (77 debug menus, 13 Strahl flights and
6 script functions). On the 197 rows past the list `0x00264B90` gives zeros; the destination's script can still place
the party with `setmapjumppos`. The list is the same for every language.

### One row per way in

[`zone-ways-in.tsv`](zone-ways-in.tsv) has one row for each map change and destination, 14,514 in all, so that a
way's trigger, exit, destination, arrival, gate and walls are on one line. It starts from the step tables' `mapjump`
rows. An exit the door table lists keeps that table's 12,626 branches, including the 2,025 of the crystal teleports,
whose 25 steps are one shared template. The other 1,871 rows are calls the door table does not list, and each takes
its destination from its step's `addresses` cell.

| Column | Meaning |
|---|---|
| `destination_zone` | the zone script the change loads; `-` when the row names no single zone |
| `destination_field`, `destination_map` | the field and map as the door table or the step gives them; `destination_map` says which value holds a field that a script works out |
| `entrance`, `entrance_resolved`, `entries_in_list` | the entrance argument, the entry number after the aliases and the size of the destination's list, as above |
| `mode` | the third argument of `mapjump` |
| `arrival_status` | a `status` value of the table above, `field outside the zone list`, or `field held in a variable; zone named by zone-openings` |
| `arrival_x`, `arrival_y`, `arrival_z`, `arrival_angle` | the entrance record's four floats, for `entry` rows |
| `source_script`, `script_kind` | the script that makes the jump, and `zone` or `developer (evt_t)` |
| `source_field`, `source_place` | that script's field and map name; `-` for a developer script |
| `trigger` | the door table's exit kind; a call the door table does not list gets the kind that its actor and function names give, the rule that reproduces all 10,619 non-crystal rows of that table |
| `actor`, `function`, `step`, `line` | where the call is: the step number in the step tables and the `us` listing line |
| `exit_group` | the argument of `setmapjumpgroup` in the actor's own `init`; `-` for an actor with none |
| `gate`, `gate_text`, `tests` | the door table's condition, its wording and the kinds of test; a call the door table does not list has the step's condition, and `-` in the other two, except that in 178 such rows the step's condition asks for another map's zone or excludes this map's own (`nowmap()`), and `gate_text` names that map and says the way in does not open from this map |
| `opens` | the story counter value of [zone-openings.tsv](zone-openings.tsv), on a row that is the way dating `destination_zone`; `-` on every other row |
| `wall_state` | on a way that dates a zone, the verdict of [zone-openings-wall-verdicts.tsv](zone-openings-wall-verdicts.tsv), the result of [zone-openings-wall-gates.tsv](zone-openings-wall-gates.tsv) and the arrival of [zone-openings-saved-arrivals.tsv](zone-openings-saved-arrivals.tsv), or that its basis names no wall; on another row, the number of `setmapidwall` steps in the source script, since a walk with walls is worked out only for the way that dates a zone |

13,396 rows land on an entrance record. 832 name no single zone, 229 are past the list, 12 take their entrance at run
time and 28 name one of 11 fields outside the zone list. In 17 rows a way dates a zone through a field held in a
variable: the step has no row for that zone, so the table adds one, named by zone-openings, with no arrival.

Crystal teleports are map changes here and do not date a zone. 576 rows carry `opens`: the 566 ways that date a zone
and 10 further branches of those ways. `script_kind` marks the 1,910 developer rows.

## Layouts

<details>
<summary>Show the memory layouts</summary>

`ZoneTransitionRecord` (`0x20` bytes, offsets from the start of the payload+0x1044):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i32` | destinationField | payload `+0x1044`: the map being jumped to; also `0x01EED064` while pending (`0x003145E0`) |
| `+0x04` | `i32` | destinationEntrance | payload `+0x1048`: the entrance index (`0x003145E0`, `0x00314D80`) |
| `+0x08` | `i32` | previousField | payload `+0x104C`: the old destinationField (`0x003145E0`) |
| `+0x0C` | `i32` | previousEntrance | payload `+0x1050`: the old destinationEntrance (`0x003145E0`) |
| `+0x10` | `u32` | mode | payload `+0x1054`: the mode argument (`0x003145E0`, `0x00314DA0`) |
| `+0x14` | `i32` | persistenceGroup | payload `+0x1058`: `0x00264F90`(destinationField) (`0x003145E0`) |
| `+0x18` | `i32` | loadedField | payload `+0x105C`: destinationField (`0x003145E0`, `0x00314530`) |
| `+0x1C` | `u8` | startSelector | payload `+0x1060`: 0 to 2, written by `0x0026D910` while `+0x1D` is 0 and passed to `0x00180620`; read by `0x002620E0` when `0x0017D490`() is not positive |
| `+0x1D` | `u8` | initPending | payload `+0x1061`: set to 1 by `0x00268320` and `0x0026D8F0`, cleared by `0x0026D910` after it has written `+0x1C` |
| `+0x1E` | `u8` | flags | payload `+0x1062`: bit `0x20` cleared by `0x003145E0` and set by `0x00314530`; bit `0x4` written by `0x00314D00`; bits `0x1` and `0x80` read by the area-flag accessors |
| `+0x1F` | `u8` | flags2 | payload `+0x1063`: mask `0x30` the MP-regime override (area flags page); bit `0x40` selects payload `+0x1534` as the music number (`0x0026DE20`) |

</details>

## Operations

| Function | Role |
|---|---|
| `0x00354D00` | mapjump Start: pops map, entrance, mode |
| `0x00355350` | mapjump Poll: waits for quiet, requests, waits for the context to change |
| `0x00314440` | the request: staging, manager unload requests, fade, file-cache notice |
| `0x003145E0` | staging: transition record, busy bit `0x1000`, autosave decision |
| `0x00314530` | the restore path's re-request of the current field |
| `0x00314020` | the tick: drains `0x02099ABC`, consumes `0x01EED064` |
| `0x0025BFB0` | unloads the requested managers (`0x002628B0`); its `0x0026CE60` pass leaves a running manager as it is |
| `0x0026A5F0(m)` | ORs manager `m` into `0x02099ABC`; 0 also requests 1 to 3 |
| `0x0032FC30(m, ctx)` | area refresh (`0x003EA6E0`, manager 0 only), begins the load (`0x0032FCA0`), clears bit `0x2` of the manager slot's `+0x10` (`0x0025D4D0`), sets pending bit `0x1` (manager 0 only, `0x0032FC87`-`0x0032FC8B`) |
| `0x0032FCA0(m, ctx)` | chooses kind and index, queues the loads |
| `0x00330310` | the primary payload load, pending bit `0x20000` |
| `0x0032ED70` / `0x0032F6C0` / `0x00332130` | set the start hold, read the mask without it, release the hold |
| `0x003321E0` | busy bit `0x80` from the pending masks |
| `0x00360120` | main-loop busy check and resume |
| `0x003601B0` / `0x003601C0` / `0x00360360` | busy set, clear, test |
| `0x002620E0` | the ready point: start work once, busy bits `0x800` and `0x1000` off |
| `0x00264830` | the jump-lock test over managers 0 to 2 |
| `0x00264CE0` | entrance aliases -1, -2, -3 |
| `0x00377AB0` | entrance position and angle |
| `0x001DA090` | file cache notice, records the new and previous map id |
| `0x002DF980` | archive path lookup |

## State

<details>
<summary>Show the state it keeps</summary>

| Address | Width | Meaning | Written by |
|---|---|---|---|
| `0x01EED064` | `i32` | pending map id, -1 when no map is pending | `0x003145E0`, `0x00314530`, `0x00314020`; -1 from `0x00314970` (`0x0031497E`), which `0x00266D10` calls (`0x00267117`) |
| `0x02099ABC` | `u32` | manager request mask | `0x0026A5F0`, `0x0025BFB0`; 0 from `0x00266D10` (`0x0026713B`) |
| `0x022C6E48` | `u64[5]` | pending-load mask per manager; bit `0x1` the start hold | `0x0032FC30`, `0x0032FCA0`, `0x00330310`, `0x0032ED70`, `0x00332130`, the load callbacks |
| `0x022CB720` | `u32` | the busy mask | the table above |
| `0x02099D70` | `void*` | current field context | the actor manager runtime |
| `0x02098E10` | 5 × `0x288` | the actor managers; `0x02098E20` is manager 0's `+0x10` flag byte, bit `0x1` the active bit | the actor manager runtime |
| `0x02099DB8` | `u32` | sum of the active managers' `+0x1E4` over managers 0 to 2 (`0x02098FF4`, `0x0209927C`, `0x02099504`) | `0x00266D10` (`0x002670C7`), `0x002628B0` (`0x00262F04`), `0x0025B500` (`0x0025B558`), `0x0025C830` (`0x0025D400`) |
| `0x022C6D28`, `0x022C6D40` | `i32[5]` each | the request context per manager | `0x0032FCA0` |

</details>

## Modding notes

- The request `0x00314440` is the single funnel every scripted jump passes through; the poll
  `0x00355350` is already a wait loop and can be held in state 0 without touching staging.
- A ready signal that needs no hook: busy bits `0x80`, `0x800` and `0x1000` of `0x022CB720` clear and `0x01EED064` equal
  to -1.
- The pending mask regenerates itself every load; writing it breaks the load. The busy mask is zeroed by the manager
  unload¹ and its bits are then set and cleared by the code that owns them; only bit `0x80` is computed
  again from the pending masks².
- A second request while one is pending is dropped (`0x00314440` tests `0x01EED064 < 0`).
- The field id is stable across languages: all ten tables under `0x0215F000` name the same zone for the
  same id, so the `<area><nn>` code from the active language's table is a readable name for any map.
- `set_ignore_mapjump_func` does nothing in this build.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00262B9E` |
| ² | `0x003321E0` |

</details>

## Related

- [Area flags: the navimapdata.bin record for every area, the town flag, the KO, Stone and X-Zone override and the other bits](area-flags-navimapdata.md)
- [The world tick and the field frame](../Engine-Core/frame-update-order.md)
- [The time-stop registry](../Engine-Core/time-stop-and-freeze.md)
- [Spawn placement and retirement](../Enemy-Spawning/enemy-spawning.md)
- [How a cutscene runs](../Scripts-And-Script-Commands/event-scenes.md)
- [The save payload field map](../Saving-Loading-And-Settings/save-data-fields.md)

---

[← Changing areas](changing-areas.md) | [Doors, gates and map changes →](doors-gates-and-map-changes.md)
