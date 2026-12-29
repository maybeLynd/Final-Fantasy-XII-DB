[Home](../../README.md) / [Party](README.md) / Party leader

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Party leader: switching who you control, why the others follow at once, where they walk, and when control is taken away | system | Party | The party in play | How the leader works: the leader as one actor handle and the request-and-commit step that changes it, who requests a change and the default member each party control mode starts with, the four-actor roster, the follow formation every other member is placed in around the leader, the leader's battle state that locks the stick and the camera, the area waiver, and the movement locks scripts, events and the leader's state each own. | 0x003272A0, 0x003594B0, 0x00358BC0, 0x00326500, 0x00263750, 0x00338490, 0x00339A60, 0x0023B040, 0x00359200, 0x00359250, 0x003592C0 |

## What the player sees

- Switching to another character takes effect at once, and the others immediately follow the new leader.
- The members who are not controlled walk in a formation around the leader.
- While the leader is KO'd, turned to stone or in X-Zone, the stick stops responding until the leader recovers or
  another member takes the lead; areas whose town flag is set waive this ([Area
  flags](../World-Areas-And-Travel/area-flags-navimapdata.md)).
- Scripts lock the stick (`setuclockstatus`) or only moving, turning or heading
  (`setucpcmovelockstatus`), and the controls lock when the last member of an enemy group falls
  ([Boss fights](../Battle-Actions/boss-fights.md)).

Who you control is saved as a member number in the party block. Each party refresh turns that number, or a mode's own
choice such as the chocobo, into the one leader the game reads, and every follower's place in the formation is worked
out from that leader each frame.

## How it works

### The leader handle

The leader is one actor handle, `0x022C7FE0`. `0x003272A0` turns it into the leader's battle unit, or no unit: the battle
flag `0x02089340` bit `0x10` must be set, the handle must resolve to an actor with a battle unit, and the unit's flag bit
`0x8` must be set¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003272A4`-`0x003272CE` |

</details>

Twenty-five functions call `0x003272A0` for the leader's battle unit. Of the 82 call sites of `0x003590D0`, which
returns the handle, eight more go straight on to `0x003588B0` and `0x00263E30` for that actor's unit. Six make
the same three tests inline¹, and
`0x00326BB0` and `0x00326D60` make the first two and take the unit with no test of its bit `0x8`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00317E60`, `0x00319090`, `0x00319490`, `0x0031ACC0`, `0x0031E630`, `0x00329220` |
| ² | `0x00326CDA`-`0x00326D1A`, `0x00326DA2`-`0x00326DC9` |

</details>

The lock setters below and the release `0x00358B40` resolve the handle `0x022C7FE0` to its actor directly, without
those three tests.

Two more readers keep only the bit `0x10` test. `0x00327270` returns the leader's actor (`0x003590D0()` through
`0x003588B0`), or no actor while bit `0x10` is clear¹. `0x003272F0` returns the leader's
roster slot, the first of slots 0-3 whose `0x00263750` actor is that actor, or -1 when bit `0x10` is clear,
the handle does not resolve or no slot holds it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00327274`-`0x0032728D` |
| ² | `0x003272F6`-`0x0032734E` |

</details>

### Changing the leader

A change is a request and a later commit:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x003594B0(handle)` stores the handle at `0x022C7FE4` and the request kind 1 at `0x022C7FF8`. | `0x003594B0`-`0x003594B6` |
| 2 | `0x00358BC0`, once a frame, commits a pending request. When the handle differs from the leader, the old leader is released and camera context 0 is re-seated with `0x0025A680`, or `0x0025A690` for request kind 2 or no previous leader, after `0x00259800(0)`. | `0x00358BC4`-`0x00358C52`<br>`0x00358B40`<br>`0x00358BFC` |
| 3 | The handle `0x022C7FE4`, re-read after the release, becomes the leader, the kind returns to 0, and the new leader's actor gets its animation mode set by `0x002681D0`, which writes it to the body's `+0x80` and the controller's `+0x153`, when the handle resolves to one. A request for the current leader skips the release and the camera calls of step 2 and still does this. | `0x002682A7`, `0x002682B5`<br>`0x00358C49`<br>`0x00358BE4` |

The commit runs from the main-loop frames `0x0022A770`, `0x0022B8C0` and `0x0022BC20`, which call it through the thunk
`0x00358BB0` (`0x0022AE3C`, `0x0022BAF9`, `0x0022BD49`; [Frame update
order](../Engine-Core/frame-update-order.md)). Four more functions call the thunk: `0x0025C830`¹,
`0x0026C3E0`², `0x0026CE60`³ and the verb `debug_setpc`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0025D424` |
| ² | `0x0026C5A3` |
| ³ | `0x0026D2CF` |
| ⁴ | `0x0050C64B` |

</details>

Kind 2 comes only from the script verb `0x205` `changetosummonparty`, which raises a pending request's kind¹. Between request and commit every reader still sees the old leader, so the formation
follows the new one from the frame of the commit.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003594C0`-`0x003594D3` |

</details>

The commit stores the new handle before it looks for the actor¹, so a handle that no longer
names an actor becomes the leader all the same, and the old one does not come back.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00358C2F`-`0x00358C49` |

</details>

### Who asks for a new leader

Three functions call `0x003594B0`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x00326500` picks the default controlled member and requests it. The party refreshes call it. | `0x003265F6`<br>`0x00326620`, `0x003266C0`, `0x00327850`, `0x00327870`, `0x00329CC0` |
| 2 | `0x00269C70` requests the actor it installs in a roster slot when the slot is 0 to 3 and no leader is set. | `0x00269D1C`-`0x00269D34` |
| 3 | The developer verb `0x2021` `debug_setpc` installs an actor in a roster slot. For slots 0-3 it requests the actor, commits at once through `0x00358BB0`, re-seats the camera with `0x0025A690` and sends the animation mode through `0x002681D0`. | `0x0050C610`<br>`0x0050C62C`-`0x0050C65D` |

`0x00237F40`, run by `0x0025C830`¹ and `0x0026C3E0`², replaces a fallen leader through the
first of them. It does nothing while bit `0x200` or bit `0x400` of `0x02089340` is set, or while the leader `0x003272A0` has unit
bit `0x4` and a stats record whose status words `+0x64` | `+0x3C` are clear of KO, Stone and X-Zone³,
or carry them while `0x00377C20()` holds.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0025D41F` |
| ² | `0x0026C59E` |
| ³ | `0x80000003` |

</details>

Otherwise it lists fighting seats 0-3 with `0x0030A880(list, 3)`: units
standing (or with `0x00377C20()`), of kind `+0x05` 0 and type `+0x04` below 7. The first becomes the selector
`+0x5AA4` through `0x00327810`, which then runs `0x00326500`.

A summon goes the same way: the summon arm of `0x00306760` passes the summoner to `0x00327810`¹, so the
summoner becomes the controlled member ([Quickenings and summons](../Battle-Actions/quickenings-and-summons.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0030696F` |

</details>

`0x00327810(unit)` writes byte `+4` of the unit's `+0x698` record, or `0xFF` for a null unit or record, zero-extended
into the dword at `[0x02EBF190] + 0x5AA4`, and `0x00327850(sel)` writes the low byte of `sel` there the same way¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00327813`-`0x00327836`, `0x00327857`-`0x0032785A` |

</details>

Six instructions store the selector by its displacement `0x5AA4`, and `0x00326500` runs right after each: those two,
`0x00327870(seat)`, which stores the selector held in seat `seat` of map 0, or `0xFF` when `0x00322C50(0x17, seat, 0)`
refuses the seat¹, `0x003220E0`², `0x00326620`³ and the new-game fill
`0x00329CC0`⁴. No other store has that displacement.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00327879`-`0x003278AF` |
| ² | `0x00322173` |
| ³ | `0x003266A3` |
| ⁴ | `0x00329DC2` |

</details>

`0x003220E0(actor)` stores only when the actor's handle, taken before `0x002659D0(actor)` runs, is that of the selector's
unit¹; it stores the actor's own selector, found again from its handle, while bit `0x10` of `0x02089340` is
set, and `0xFF` when that bit is clear or the actor, its unit or its record is missing².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00327150` |
| ² | `0x0032211F`-`0x00322173` |

</details>

Whole-block writes also reach it ([Party data](party-data.md)): the reset `0x002370C0` clears it with `memset`¹, `0x002EF5F0` and `0x002EF650` clear the image that holds the block², and `0x002EF4A0`
copies a loaded block's first `0x6000` bytes back over it³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002370D3` |
| ² | `0x002EF603`, `0x002EF663` |
| ³ | `0x002EF4A0`-`0x002EF504` |

</details>

### The default controlled member

`0x00326500` turns the party's leader selector, `+0x5AA4` of the party block ([Party slots](party-slots.md),
[Party data](party-data.md)), into the leader handle. The member it
picks depends on the party control mode¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00326516`-`0x00326542` |

</details>

| Party control mode | Member |
|---|---|
| 0 and 1 (normal, summon) | the party block's leader selector, `+0x5AA4` |
| 2 (chocobo) | party row 26, the chocobo |
| 3 (town) | the area's default leader, `0x00377C70` |
| 4 and 5 (event party) | no member, so the fallback below |

When that member has no battle unit with a stats record, it takes the first of fighting seats 0-3 that has one,
and otherwise the actor in roster slot 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00326571`-`0x003265D9` |

</details>

Before the pick it runs `0x00311E20` and `0x00326620`¹. `0x00326620` acts in mode 0 only:
when the selector `+0x5AA4` is `0xFF` or not among seats 0-3 of slot map 1 (`+0x5A5A`), it sets the selector to
the row of the first unit `0x0030A880(list, 3)` returns and runs `0x00326500` again². In mode
1 a member picked from the selector or the seats also goes through `0x00317400(unit)`³, and
`0x00311E20` runs again before the request⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032650C`, `0x00326511` |
| ² | `0x00326626`-`0x003266A9` |
| ³ | `0x003265FE`-`0x0032660B` |
| ⁴ | `0x003265DB` |

</details>

The pick needs a battle unit with a stats record, not a standing one, and a pick from the seats does not change the
selector. After the inner run the outer one goes on and makes its own request. The handle requested is the unit's
stored `+0x08`¹, or for roster slot 0 the actor's present one².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003265FB` |
| ² | `0x003265D4` |

</details>

### The roster

The four active actors are pointers at `0x0209A1F0`; `0x00263750(slot)` returns one for slots 0-3 and no actor above¹; the compare is unsigned, so a negative slot gives no actor too. `0x00269C70(actor, slot)` installs an actor in a slot, clearing the actor's previous slot, recording the slot in the
actor's byte `+0x12`, and requesting it as leader when no leader is set ([Party slots](party-slots.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00263750`-`0x00263766` |

</details>

### The follow formation

`0x00338490` places every follower each frame¹. It walks fighting seats 0-3² and
skips a member that is missing, down (KO, Stone or X-Zone), or the leader itself. Each follower gets an entry in
the four 0x60-byte formation slots at `0x022C7E00`, keyed by its unit's slot byte `+0xEA9`, with its angle around
the leader.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003385CD`-`0x00338686` |
| ² | `0x0031B810` |

</details>

The pass runs in this order:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It returns at once when `0x00383C80()` answers 0. The leader is the answer of `0x003272A0()`; its position comes from `0x002646C0` on its actor `+0x10` and its heading from `0x00265200` ([facing and steering](../Movement-And-Pathfinding/facing-and-steering.md#three-angles-and-two-wraps)). With no leader or no actor the position is the constant `0x008C5FD0` (0, 0, 0, 1.0) and the heading 0. | `0x003384D5`-`0x003384DC`<br>`0x00338513`-`0x0033857C` |
| 2 | Each follower's slot `+0x20` is the answer of `0x004687F0` for the vector `0x00203080` makes from the slot's position and the leader's, handed on through `0x0033CB70` and raised by 2π when negative. With no follower the pass ends here. | `0x00338634`-`0x0033866B`<br>`0x00338694`-`0x00338697` |

   The slot's position `+0x10` is stored just before: the follower's position from `0x002646C0`, or
   the constant `0x008C5FD0` when its unit has no actor¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00338608`-`0x0033863F` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 3 | The reference angle is the leader's heading plus π, brought into 0 to 2π. | `0x003386C0`-`0x00338854` |

   When `0x003135C0()` answers non-zero it is instead the `0x004687F0` answer, brought into the same
   range, for the vector `0x00203080` makes from the three floats at `+0x30` of the block `0x00202C70`
   fills from the answer of `0x0032A690()` and the leader's position, the first less the second as in
   step 2. `0x00338490` makes no store to the fourth float of the first vector¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003386CD`-`0x00338711` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 4 | Each filled slot's `+0x24` takes its `+0x20` less the reference angle, brought into -π to π. The sort that never swaps follows. | `0x00338860`-`0x003388D6` |
| 5 | The spread angle plus `0x022C7DF0` is the step. Two bounds are set for the angles still free: with one follower, reference + step to reference + 2π - step, or reference + 140 degrees to reference + 2π - 140 degrees when `0x003135C0()` answers non-zero; with two, reference + 15 degrees to reference + 2π - 15 degrees; with any other count, reference to reference + 2π. | `0x00D10AF8`<br>`0x00D10AD4`<br>`0x00338CC6`-`0x00338D39` |
| 6 | Then each filled slot is taken in turn. Its angle is `+0x24`, raised by 2π when negative, plus the reference. The stay test of step 7 is passed over for a unit whose qword `+0x708` is not 0 and whose order `+0x714` is not `0x4021`. | `0x00338D68`-`0x00338DED`, `0x00338F19`<br>`0x00338E06`-`0x00338E1C` |
| 7 | Stay test: the follower keeps its place, and slot `+0x30` and `+0x40` take its own position, when `r + f + 0.1 + 0.5` is above `0x004686D0(slot position, leader position)` and `0x0033A3D0` of the same two answers non-zero; r is the answer of `0x00309AE0()` and f the larger of its actor's two `0x00265090` floats, or 0 when the unit has no actor. | `0x00338E22`-`0x00338E9B` |

   `0x00265090` fills the two floats only for an actor whose byte `+3` has `0x60` under mask `0xE0`
  ¹; for any other actor they are what the stack held. The same holds where
   steps 9 and 12 use it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00265090`-`0x00265098` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 8 | Otherwise it tries `trunc(π / step)` angles: the slot's angle, then one step below, one above, two below, two above and so on, each held inside the two bounds. | `0x00338EEC`-`0x00338F67` |

   The point for an angle is built by `0x00203170`, `0x00202F00` with the angle, `0x00202B70` with the vector
   `0x01F004C0` (0, 0, 1.0, 1.0 in the image), `0x00202FE0` with the answer of `0x00309AE0()` and `0x00202B10`
   with the leader's position¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00338FCF`-`0x0033901D` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 9 | A point is refused when the search of step 10 finds a blocking object, when `0x0033D3E0(point, leader position, 2)` answers 1, when `0x00391410(point, point, a)` answers non-zero, when `0x00384130` of the point's first and third floats answers `0xFF`, or when `0x00336390(point, radius, 1)` answers 0. | `0x0033920A`-`0x00339282` |

   The radius is the larger of the follower's two `0x00265090` floats, and a is the first of the two
   alone, the one returned through `rdx`¹. A follower whose unit is
   null or has no actor takes the first point without any of the tests of steps 9 to 11
  ².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0033903C`-`0x00339059`, `0x00339233` |
| ² | `0x00339022`-`0x00339036` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 10 | The search runs only when `0x002EA7F0` answers non-zero for the follower's own object, which `0x0031ABE0` gives for the dword `+8` of `0x00236820(slot byte)`. It is `0x00391D10(sphere, list, 0x20, 0x1C)` with the point and the radius, or `0x003920F0` when a coordinate of the point is not a number. | `0x00339051`-`0x00339079`<br>`0x0033907F`-`0x00339119` |
| 11 | Of the objects found, the follower's own is ignored, and so is one whose unit's `+0xE68` record has `(byte +0x18 >> 1) & 7` equal to 1 while the follower's has 4. An object is tested further when it has no unit, when the follower is an enemy record (stats byte `+5` = 1) whose `0x00263C20` is not 3, or when its unit is an enemy record whose `0x00263C20` is not 3. |   |

    It is blocking when `0x00314EB0(own, object)` is not 0 and `0x00313F80(own, object, out)` is outside 1 to
    3¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00339130`-`0x003391FC` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 12 | The first point not refused goes to slot `+0x30` and `+0x40`. When every try is refused, or the count of tries is 0, both take the leader's position and `+0x50` the answer of a second `0x00309AE0()`. Before that `0x00203080`, `0x00309AE0()`, `0x004692F0` and `0x00202B10` build a point from the slot's position and the leader's that the slot does not take. | `0x0033932E`-`0x0033933B`<br>`0x003392D5`-`0x00339327`<br>`0x003392DE`-`0x00339311` |

    In the other two cases `+0x50` takes the larger of the leader actor's two `0x00265090` floats, or 0
    without one¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00338E9F`-`0x00338ED9`, `0x0033933F`-`0x0033937C` |

</details>
| Step | What happens | Where in the code |
|---|---|---|
| 13 | After each slot the bounds close in by one step around the angle A it used. For a slot whose `+0x24` is not negative the lower bound becomes at least A + step and the upper at most A + 2π - step; for a negative one the lower becomes at least A - 2π + step and the upper at most A - step. | `0x00339381`-`0x003393DC` |

`0x00339A60(unit)` returns a follower's destination¹. It gives no destination when there is no
leader, when the unit is the leader, or when the leader is an enemy-table record, and otherwise finds the unit's entry
by its slot byte. So every follower follows the controlled character, and nobody has to be told when the leader
changes.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00339A70`-`0x00339AC1` |

</details>

Its second argument `out` takes the result. With an entry it copies the slot's three vectors from `+0x30` and
returns 1¹. Otherwise it returns 0 and writes the unit's own position (`0x002646C0` on its
actor `+0x10`) to `out + 0x00` and `out + 0x10`, and to `out + 0x20` the larger of the actor's two `0x00265090`
radii plus 0.1². With no unit or actor the position is zero and
`out + 0x20` is 0.1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00339B27`-`0x00339B53` |
| ² | `0x00339AC3`-`0x00339B22`, `0x00339B62`-`0x00339BDB` |

</details>

### When control is taken away

`0x0023B040` recomputes the control lock once a frame¹. Battle flag `0x02089340` bit `0x40` raises
every lock bit, and nothing waives it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0023B050`-`0x0023B1FA` |
| ² | `0x0023B050`-`0x0023B063` |

</details>

The rest comes from the leader's state, and is skipped when the party control mode is chocobo¹ or
the area's town bit is set (`0x00377C20`, through its thunk `0x00313F60`; `0x0023B065`-`0x0023B079`), or when there is
no leader unit²; a skipped derivation publishes the start value. The lock is raised when the
leader is down, when a party wipe is latched
(battle flags `0x600`), on several of the leader's action and status states³, and in
summon mode when the summoner is down⁴. It is published three ways:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00303EC0` |
| ² | `0x003272A0`, `0x0023B08F` |
| ³ | `0x0023B0CA`-`0x0023B179` |
| ⁴ | `0x0023B17C`-`0x0023B1B8` |

</details>

| Lock bit | Published to | Effect |
|---|---|---|
| `0x1` | `0x022C8000` bit `0x2` (`0x00359200(on, 1)`, `0x0023B1D2`-`0x0023B1DC`) | the stick's speed is forced to 0 |
| `0x4` | `0x022C8005` bit `0x2` (`0x003592C0(1, on)`, `0x0023B1C0`-`0x0023B1CD`) | the controlled actor is not turned to the stick |
| `0x2`, inverted | `0x0209A2C5` (`0x0026BD40`, `0x0023B1E1`-`0x0023B1FA`) | read by the gameplay capability checks |

The full list of contributions, how each lock bit is published, and the readers and writers of `0x0209A2C5` are
under [The locks](../Movement-And-Pathfinding/player-movement.md#the-locks) in Player movement.

### The movement locks

The stick filter reads one dword and four bytes, and each source of a lock owns its own bit or byte¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00358DAA`, `0x00358DDF`-`0x00358DF4` |

</details>

| Lock | Owner | Setter |
|---|---|---|
| `0x022C8000` bit `0x1` | script `setuclockstatus` | `0x00347E14` |
| `0x022C8000` bit `0x2` | the leader's state, above | `0x0023B1DC` |
| `0x022C8000` bit `0x4` | the event lock `0x00307140` | `0x003071C7` |
| `0x022C8000` bit `0x8` | actor manager slot 3 loaded | `0x0026CC81`-`0x0026CCBA` |
| `0x022C8004` | script `setucpcmovelockstatus` | `0x00359250` |
| `0x022C8005` | the leader's state, above | `0x003592C0` |
| `0x022C8006` | the event lock, bit `0x2` | `0x00359330` |
| `0x022C8007` | nobody | no setter: it is read with the others, and only the reset `0x003590E0` clears it (`0x00359115`-`0x00359122`) |

Any bit of `0x022C8000` stops the stick. Of the OR of the four bytes, bit `0x1` stops the move, bit `0x2` the turn to the
stick and bit `0x4` the desired heading¹. A setter stops the leader's actor at once
with `0x0026D6D0`: `0x00359200` whenever the dword it leaves is non-zero², the byte setters
`0x00359250`, `0x003592C0` and `0x00359330` only when the OR of the four bytes they leave has bit `0x1`³; a turn or heading lock alone does not
stop it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00358DFB`-`0x00358E99` |
| ² | `0x00359221`-`0x00359242` |
| ³ | `0x0035927D`-`0x003592AD`, `0x003592ED`-`0x0035931D`, `0x00359353`-`0x00359387` |

</details>

The event lock also
clears capability byte `0x0209A2C6` while it stands¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003071DC`-`0x003071F2`, `0x0026BD20` |

</details>

`0x022C8000`-`0x022C800F` is the movement suppression block: at `+0x0` the dword of lock bits, set and cleared by
`0x00359200`; at `+0x4` the four lock bytes; at `+0x8` the stick magnitude `m = sqrtf(x * x + y * y)`, capped at
128 and divided by 128, as an `f32`: `[0x022C8008] = min(128.0, m) * 0.0078125`, with `x` one stick byte less 128
and `y` 128 less the other (`0x0035957F`, `0x003595A7`; `minss`, then `mulss` by 1/128, `0x003595CA`-`0x003595DF`); and at
`+0xC` the walk toggle (`0x003594E0`; both on [Player movement](../Movement-And-Pathfinding/player-movement.md)).

The reset `0x003590E0` clears the dword and the four bytes¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0035910F`, `0x00359115`-`0x00359122` |

</details>

The event lock goes up when the last member of an enemy spawn group falls: the group's death handler `0x00306F00`
calls `0x00307140(1)` once the defeated mask covers the member mask (`0x00306F95`-`0x00306F9A`;
[Boss fights](../Battle-Actions/boss-fights.md), [Enemy respawning](../Enemy-Spawning/enemy-respawning.md)).

## State

<details>
<summary>Show the state it keeps</summary>

Each pass of `0x00338490` first marks all four formation slots empty with `0xFF` in their first byte¹, then gives each follower the next slot: the unit's slot byte `+0xEA9` at `+0x00`, its
position at `+0x10`, its angle around the leader at `+0x20` and the unit at `+0x28`².
Bytes `+0x01`-`+0x0F` of each slot are read and written by no function on their own; the exchange sort's swaps, which
never run, move them inside their 16-byte copies of the slot's first vector (`0x00338969`, `0x00338980` and the other
four swap bodies). Nothing fixes their width.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00338590`-`0x003385B4` |
| ² | `0x0033863F`-`0x0033867C` |

</details>

It then runs an exchange sort over the filled slots¹ whose every test compares the float at `+0x24`
with itself (`comiss xmm0, xmm0`, then `jbe`, at `0x00338960`, `0x003389D3`, `0x00338A44`, `0x00338ACF`, `0x00338B94`), so it
never swaps two entries. `0x00339A60` finds a unit's slot by comparing the first bytes with its slot byte².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003388E1`-`0x00338C10` |
| ² | `0x00339A9D`-`0x00339AC1` |

</details>

The followers are spread around the leader by an angle that depends on the party: 30 degrees when `0x003135C0`
answers non-zero, otherwise 25, 50 or 40 degrees for one, two or three followers¹. The
global `0x022C7DF0` is added to it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00338C19`-`0x00338C4C` |
| ² | `0x00338CBC` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x022C7DF0` | `f32` | 0 | the random part of that angle: `rand() % 50` tenths of a degree, in radians (`0x00338C59`-`0x00338CA1`), drawn again on each pass in which every follower's committed order `+0x714` is the wait `0x4021` (`0x00338600`-`0x00338617`, `0x00338C54`), and kept from the last such pass otherwise | `0x00338490` (`0x00338CA1`) | `0x00338490` (`0x00338CAB`) |
| `0x022C7DF4` | `i32` | 0 | set to 0 each time the random part is drawn; nothing reads it | `0x00338490` (`0x00338C62`) | no instruction |
| `0x022C7E60` | `u8` | 0 | the slot byte of formation slot 1, `0xFF` when the slot is empty | `0x00338490`: `0xFF` (`0x0033859E`), the follower's slot byte (`0x00338679`); the sort's swaps never run | `0x00339A60` (`0x00339AB4`) |
| `0x022C7EC0` | `u8` | 0 | the slot byte of formation slot 2 | as for slot 1, `0xFF` at `0x003385A7` | as for slot 1 |
| `0x022C7F20` | `u8` | 0 | the slot byte of formation slot 3 | as for slot 1, `0xFF` at `0x003385B4` | as for slot 1 |

No other instruction reaches these globals. The slots' addresses are taken by `0x00338490` and `0x00339A60` only.

</details>

## Modding notes

- The readers of the leader on this page all start from the handle `0x022C7FE0`: through `0x003272A0`, through
  their own copy of all or some of its tests, or directly. So changing `0x022C7FE0` through the request and
  commit is enough for the formation, the camera and the controls to follow.
- A new lock source needs its own bit or byte; clearing someone else's bit releases their lock too.

## Related

- [Party slots](party-slots.md) - the seats and the fighting map the formation walks.
- [Party members](party-members.md) - joining and leaving.
- [KO and Game Over](../Status-Effects-And-KO/ko-and-game-over.md) - the wipe latches.
- [Party control modes](../Engine-Core/party-control-modes.md) - summon, chocobo and
  town modes.
- [Area flags](../World-Areas-And-Travel/area-flags-navimapdata.md) - the town bit.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 5 calls with 3 other topics</summary>

**Combat** (explained on [battle units](../Characters-And-Objects/battle-units.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00263E30`](../Game-Files-And-Data-Tables/character-se-tables-chse.md) Actor work: get battle unit raw (on character se tables chse) | is called by | [`0x003206E0`](../Characters-And-Objects/battle-units.md) (on battle units) |

**Saving, loading and settings** (explained on [resource arena and relocation](../Game-Files-And-Data-Tables/resource-arena-and-relocation.md), [item and ability ids](../Engine-Core/item-and-ability-ids.md), [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002EF650`](../Saving-Loading-And-Settings/loading-a-save.md) (on loading a save) | is called by | [`0x00280140`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar) |
| [`0x002EF650`](../Saving-Loading-And-Settings/loading-a-save.md) (on loading a save) | calls | [`0x00238A80`](../Items-Equipment-Shops-And-Licenses/bazaar.md) (on bazaar)<br>[`0x00253A80`](../Saving-Loading-And-Settings/save-data-fields.md) Save runtime: initialize header and image backed state (on save data fields)<br>[`0x002EF2D0`](../Story-Events-And-Hunts/story-flags.md) (on story flags) |

</details>

---

[← Party slots](party-slots.md)
