[Home](../../README.md) / [World, areas and travel](README.md) / Chocobos and airships

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Chocobos and airships: riding a chocobo, the ride timer and its dismount, and aerodrome travel | system | World, areas and travel | Changing areas and travel | What riding a chocobo is to the engine: one mode bit in the party block and one story flag, the three-minute ride timer and the turbo timer in the shared timer slots, the dismount task that fades, swaps the party back and clears the flag, the menu's Dismount command and the ground test behind it, the mode ladder that tells riding from the other modes, the music the ride selects, who lends a chocobo and what each asks for, the verbs the keeper, wild-chocobo and crystal scripts use, how a save carries the riding bit, and airship travel, which has no verb of its own and is a gil charge, a scene a private cabin can skip and map jumps in the aerodrome scripts. | 0x00303D90, 0x00303EE0, 0x00303EC0, 0x0030D9A0, 0x003135C0, 0x00303F00, 0x003514D0, 0x00347230, 0x00347820, 0x00347C60, 0x00356630, 0x00355910, 0x0033F650, 0x0050F8A0, 0x0037CFF0, 0x0037CFC0, 0x0037D100, 0x00304440, 0x00234590, 0x00303CC0, 0x00336390, 0x0017D380, 0x0017D3A0, 0x0031B8C0, 0x00311E20, 0x0035CFA0, 0x0035C960, 0x0035CA70, 0x003CA310, 0x003CA860, 0x00304680, 0x00304060, 0x00304140, 0x00237DF0, 0x0034EE20, 0x0034DD90, 0x0032AB60, 0x003EBA90, 0x003EBB70, 0x003EBC50, 0x003EBD00, 0x002E73C0, 0x002EB030, 0x00263750, 0x00306760, 0x005843E0, 0x002EF3C0, 0x002EF410, 0x00261F90, 0x002DEE50, 0x003611F0, 0x0026A7F0, 0x00342E50, 0x00265680, 0x001D50D0, 0x005C5230, 0x003CA280, 0x003CA2B0, 0x003CA1C0, 0x003CA1E0, 0x0028FD70, 0x003CAE00, 0x003CA530, 0x003CB0C0, 0x003CB150, 0x003CAB00, 0x003CA200, 0x003200A0, 0x003045A0, 0x00304790, 0x003047C0, 0x002E28C0, 0x002E26F0, 0x002EDAA0, 0x0042F310, 0x0042F3B0, 0x0025D480, 0x00249C60, 0x0035C630, 0x003EB9A0, 0x00314020, 0x003EBAB0, 0x003EBB90, 0x003EBBB0, 0x0030D8B0, 0x004215A0, 0x003E5AD0, 0x0046E640, 0x00370390, 0x01EECFC0, 0x02B5EBC0, 0x022CA624, 0x02064AB0 |

## What the player sees

A chocobo comes from a keeper or a wild chocobo. A keeper rents one for gil, each at its own price; a wild chocobo
asks for one Gysahl Greens, except the one at The Shred, which asks for nothing. On the Sunlit Path an Imperial
soldier lends one once the party has given him a Potion, and the Jahara keeper gives one free ride to Haulo Green from
story counter 1,650 on.

Then the screen fades and the leader is riding, with the chocobo theme playing. The ride lasts three minutes; when the
time runs out the party is set down where it stands, and the player can also get off by pressing the cancel button,
which asks "Dismount?", by touching a crystal, by boarding an airship or when a scene needs the party on foot. The
question becomes "You cannot dismount here." where the chocobo has no room to stand.

While riding, the screen shows the time left in seconds and tenths, which changes colour over the last second
and pulses once the time is up, and up to three marks for the dashes left. The confirm button spends one
mark on a dash at double speed, ten seconds at Frame Rate 30 and twenty at Frame Rate 60; a ride has three, and
nothing gives them back before the next mount.

At an aerodrome counter the player buys a ticket for the leisure craft or a private cabin. With the leisure craft the
party sees the departure scene and spends the flight aboard, starting in the Observation Parlour. A private cabin
takes it straight to the other aerodrome. Until a story arrival scene has played, either ticket shows the departure
scene; after that a private cabin skips it, while the leisure craft still shows it. Now and then a monster attacks
the airship in flight, and the party is taken to the Sky Saloon, with a private cabin as well.

## How it works

### The riding state

Riding is held in the party block at `[0x02EBF190]` ([the block's field map](../Party/party-data.md)):

| Field | Meaning |
|---|---|
| `+0x5B04` bit `0x2` | riding |
| `+0x5AE0` bit `0x1` | the ride timer is running |
| `+0x5AE0` bit `0x2` | turbo is on |
| `+0x5AE0` bits under mask `0xC` | turbo charges, 3 on mounting |
| `+0x5AE4` | f32, the ride time left in seconds; 180.0 on mounting |
| `+0x5AE8` | f32, the turbo time left in seconds |
| `+0x5AEC` | the last turbo argument |

`0x00303D90(on)` is the one setter and does nothing when bit `0x2` already equals `on`. The compare takes the
whole argument¹, so a non-zero `on` other than 1 takes the on branch even while riding and
refills the charges and the ride time:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00303DA9` |

</details>

- `on`: `+0x5B04 |= 2`, `+0x5AE0 |= 0xC`, `+0x5AE4 = 180.0`¹;
- off: `+0x5B04 &= ~2`; the chocobo, the actor in roster entry 3 (`0x00263750(3)`), has its render
  record set to mode 3 (`0x002E73C0(actor, 3)`: `+0x294` bit `0x8000000` and the top five bits of `+0x304`);
  `+0x5AEC = 0`; when turbo was on, animation `0x2001` is requested on the chocobo²
  and bit `0x2` of `+0x5AE0` is cleared.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x43340000` |
| ² | `0x002EB030` |

</details>

Its callers are the verb thunks `0x0037CFF0` (on), `0x0037CFC0` (off) and `0x0037D100` (argument), the
full reset `0x00304680`, the dismount task `0x0035CA70` and the special presentation `0x00306760`, whose
kind 5 mounts (the same three stores) and kind 6 dismounts.

### Riding and the mode ladder

`0x0030D9A0` ranks the block's mode bits: `+0x5B04` bit `0x8` gives 5, bit `0x4` gives 4, the current area's
record bit `0x8000` (`0x00377C20`, a town) gives 3, bit `0x2` gives 2, otherwise bit `0x1` gives 0 or 1. So
`getchocobomodebit` (`0x00303EE0`, the raw bit) and `getchocobomode` (`0x00303EC0`, ladder = 2) differ:
riding into a town, or while bit `0x4` or `0x8` is set, keeps the bit but leaves chocobo mode. `0x003135C0`
is ladder = 1.

The area music follows the ladder: unless the field's own track is boss music (`0x00361010`, tested at
`0x00262041`), the field music select `0x00261F90` plays track `0x5B` when the ladder is 1 and track `0x5A`, the
chocobo theme, when it is 2 (`0x0026204A`-`0x00262063`; [music](../Sound-And-Music/music-table.md));
the dismount task stops that track again.

The select runs once per field and for manager 0 only¹, and it picks a track only while the
manager's `+0x17` bit `0x80` is set². The field's own track is the saved track at payload `+0x1534` when
payload `+0x1063` bit `0x40` is set, else the music table's entry for the field³;
with no track (a negative id, `0x0026203D`) the ladder still picks `0x5B` or `0x5A`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00261F96`-`0x00261FA7` |
| ² | `0x00262000` |
| ³ | `0x003EAA70`, `0x0026201B`-`0x00262034` |

</details>

### The verbs

| Verb | Id | Handler | Effect |
|---|---|---|---|
| `setchocobomode(v)` | `0x3EC` | `0x003514D0` → `0x0037D100` | `0x00303D90(v)` |
| `ridechocobo` | `0x37E` | Start `0x00347230` → `0x0037CFF0`, Poll `0x00347C60` | `0x00303D90(1)`; the Poll returns `0x005C5230() != 0`, always 0, so it ends on its first poll |
| `getoffchocobo` | `0x37F` | Start `0x00347820` → `0x0037CFC0`, Poll `0x00347C60` | `0x00303D90(0)`, the same Poll |
| `getchocobomodebit()` | `0x511` | `0x00356630` | `+0x5B04` bit `0x2` |
| `getchocobomode()` | `0x407` | `0x00355910` | ladder = 2 |
| `enable_by_chocobo(v)` | `0x40A` | `0x0033F650` | bit `0x1` of byte `+0x0B` of the calling actor = `v != 0` |
| `btlAtelSetChocoboTurboMode(v)` | `0x302F` | `0x0050F8A0` | `0x00303F00(v != 0)` |
| `setmapjumpgroupflag(id)` / `releasemapjumpgroupflag(id)` | `0x430` / `0x431` | `0x0034EE20` / `0x0034DD90` | `0x0032AB60(id, 1)` / `(id, 0)`: a story flag of the primary bank ([Story flags](../Story-Events-And-Hunts/story-flags.md)) |
| `setflystatus(v)` | `0x1E0` | `0x00342E50` → `0x0026A7F0` | bit `0x1` of the actor's secondary context `+0x151`, and `+0x152` 1 ↔ 2 with the mode word refreshed (`0x002681E0`, `0x0026A85A`) when it flips; then bits `0x1` and `0x2` of `+0x151` are copied to bits `0x1` and `0x2` of `+0x90` of the record at context `+0x138` (`0x002682D0`, `0x0026A862`) |

Bit `0x1` of the actor byte `+0x0B` lets the rider interact with that actor: while `0x0037C860` answers non-zero, the talk,
touch and trigger tests¹ and two more actor tests² leave out every actor without it ([actor record](../Characters-And-Objects/actor-record.md#the-verb-accessors)). The byte is cleared
to its top two bits by the record initialiser and has bit `0x40` cleared by the movement defaults.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0025BB74`, `0x0025BE8B`, `0x0025C367`, `0x0025C8D7` |
| ² | `0x0025B7FB`, `0x002675FF` |

</details>

### Who lends a chocobo

Eight keepers rent a chocobo for gil. Each reads its own price id with `getprice`, takes the gil with `subgill` and
mounts the party; seven then jump it to a field outside, and the West Barbican keeper sets it down where it stands
(`setposparty`). The prices are the price ids' rows of
[price-list-buys.tsv](../Rewards-EXP-Gil-And-Loot/price-list-buys.tsv).

| Script | Keeper's field | Actor | Price id | Gil | Jump |
|---|---|---|---|---|---|
| `rbn_a17` | 305 Eastgate | `NPC01` | `0xB000` | 500 | 227, The Stepping |
| `rbn_a18` | 306 Southgate | `NPC01` | `0xB000` | 500 | 236 or 253, Throne Road, by `mp_sav季節` |
| `rbn_a19` | 307 Westgate | `NPC01` | `0xB000` | 500 | 345, Galtea Downs |
| `glf_a01` | 751 Banks of the Sogoht | `ガーディ` | `0xB011` | 30 | 527, Haulo Green |
| `nac_a01` | 630 West Barbican | `NAC_ガーディ` | `0xB028` | 800 | no jump: `setposparty` in the same field |
| `bul_b02` | 742 Sand-strewn Pass | `ガーディ` | `0xB02A` | 600 | 465, Freezing Gorge |
| `var_a01` | 823 Sea Breeze Lane | `NPC_MOG_GARDY` | `0xB02B` | 800 | 504, South Liavell Hills |
| `fon_b01` | 488 Hunters' Camp | `ガーディ` | `0xB02E` | 1,400 | 491, Caima Hills, or 484, The Hakawea Shore, by the answer to its question |

The Jahara keeper charges 30 gil before story counter 1,650 (`0x672`). The first ride asked for from then on is free
and sets the global byte `0x312` to 1; every later ride costs 30 gil again. Every ride from Jahara goes to Haulo
Green.

The Sand-strewn Pass keeper is part of quest 164. While the quest is taken (`isquestorder(164)`) and its stage is 30
or below, he asks a question instead of lending: one answer sets stage 50 and the Trickster's battle flag
(`g_btl_nm_トリックスター`), the other stage 30. At stage 70 he sets stage 90 and clears the quest (`賞金首監督::クエストクリア`) instead
of lending. At any other stage, and while the quest is not taken, he lends for 600 gil.

Five wild chocobos (`野良騎乗チョコボ`) stand in `enw_a05` (394, The Sandscale Bank), `fon_a07` (484, The Hakawea Shore),
`fon_c01` (491, Caima Hills), `mnt_b01` (215, Rays of Ashen Light) and `ozm_c01` (536, The Shred). With at least one
Gysahl Greens (`haveitem(0x20D8)`), the first answer to the chocobo's question takes one (`subitem(0x20D8, 1)`);
without, the chocobo refuses.

Each copy first tests for field 536 (`nowmap() == 0x218`) and there asks its question with no item, so The Shred's
chocobo, the only one in that field, lends for nothing.

On the Sunlit Path (`ozm_b04`, field 533) an Imperial soldier (`帝国兵01_before`, `帝国兵01`) asks for a Potion while the
global byte `0x30A` is 0. Handing it over (`subitem(0, 1)`) sets the byte to 1, and from then on he lends a chocobo
with no payment.

[`chocobo-lenders.tsv`](chocobo-lenders.tsv) has one row per lender, 14 in all: the eight keepers, the five
wild chocobos and the Sunlit Path soldier, whose two actors share a row. Each row gives the field, the
actor and its name, the price, when it lends, what renting does and the steps. The Sea Breeze Lane
keeper lends only while a Balfonheim byte is below 2. It reaches 2 once a moogle traveller has been sent
to a strange chocobo and is spoken to again, and at 2 she plays the Cockatrice scene instead, which gives
the party a Defender.

### Mounting and dismounting in the scripts

A keeper and a wild chocobo mount the party with the same steps: `suspendbattle`, a fade,
`setchocobomode(1); partyallread();`, the riding motion and `setmapjumpgroupflag(115)`. Seven keepers then call
`resumebattle` and jump the party to a field outside (above); the West Barbican keeper (`nac_a01`), like a wild
chocobo (`fon_a07` and the others), instead re-reads the map music (`musicplay(getnowmapmusicno_47a(0))`) before its
`resumebattle`.

The dismount routine `sumcho_byebye` is defined 114 times in 101 of the 1,114 `us` scripts, in the actors
`choco_sum_ctrl_murasawa` (81), `choco_sum_ctrl` (28) and the aerodromes' `発着イベント監視` (5). 81 copies first end summon
mode (`getsummonmodebit`); the other 33 first end event party modes 1 and 2 (`geteventpartymodebit`,
`geteventparty2modebit`) and then summon mode. Every copy ends with the same chocobo block:

```python
if (getchocobomodebit()) { setchocobomode(0); partyallread(); releasemapjumpgroupflag(115); }
```

So story flag 115 of the primary bank means "the party is riding" to the scripts, and both the script dismount
and the native one below clear it. The crystal and aerodrome scripts call it before a teleport or a
flight ([save and teleport crystals](save-and-teleport-crystals.md)).

### The ride timer and the turbo timer

The two countdowns live in the eight shared timer slots at `0x02B5EBC0`, 20 bytes each (Layouts; the
ride is slot 1, the dash slot 2, which the summon timer also uses, `0x00313600`):

- `0x003EBC50(slot, value, target)` loads a slot: `+0x00` = the value truncated to an integer (`cvttss2si eax, xmm6`,
  `0x003EBC70`), `+0x04` = the target, `+0x08` = the value, `+0x0C` = the step, `0.016675` (`0x3C889A05` at
  `0x00D1181C`, one 59.97 Hz frame), negated when the integer value is at or above the target¹;
- the loader's other arm, `0.02`², is dead code, because `0x00290180` is `mov eax, 2; ret`
  and the arm needs any other value;
- the loader clears the running byte `+0x10` and the expired byte `+0x11`³; its store of 1
  for a zero step (`0x003EBCD0`; `0x003EBC24` in `0x003EBBB0`) cannot run, because the step is never 0;
- `0x003EBD00(slot)` sets the running byte, or the expired byte when `+0x00` already equals the
  target⁴; `0x003EBBB0(slot, start, target)` is the integer loader the other
  slot users take⁵;
- `0x003EBA90(slot)` reads the value, `0x003EBB70(slot)` the expired byte, `0x003EBB90(slot)` clears the
  running byte, and `0x003EBAB0` resets all eight slots to start, target and value 0, running 0 and expired 1
  (the two bytes written as the word `0x100`), leaving the step⁶, at the
  start-up step `0x00266D10`⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EBC98`-`0x003EBCA8` |
| ² | `0x009002BC` |
| ³ | `0x003EBCBB`, `0x003EBCD7` |
| ⁴ | `0x003EBD12`-`0x003EBD1D` |
| ⁵ | `0x0032A100`, `0x0034F1A0` |
| ⁶ | `0x003EBAB2`-`0x003EBB5D` |
| ⁷ | `0x00266D95` |

</details>

The ticker is `0x003EB9A0`, run by the simulation tick `0x00314020`¹ when no time stop
restricts anything², slot 0 is live with its field-busy bit `0x80` clear (`0x00267330(0)`) and its
request flag `+0x13` clear (`0x002673F0(0)`; [actor managers](../Characters-And-Objects/actor-managers.md)), the
frame mode `0x00229EA0()` is 2, `0x002672B0()` is non-zero and the field is live³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00314056` |
| ² | `0x00226BA0` |
| ³ | `0x00265680` |

</details>

`0x00265680()` is 1 only while the party is under player control: manager 0 live (`0x02098E20` bit `0x1`) with
`0x02098E21` bit `0x1` and `0x02098E20` bit `0x80` clear, every live manager's byte `+0x17` holding bits `0x1` and
`0x2` and its bytes `+0x14` to `+0x16` non-zero¹, and no text window holding the field
(`0x002E0540()` = 0); any other case gives 0 ([player movement](../Movement-And-Pathfinding/player-movement.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00265720` |

</details>

For every slot that is running and not expired it adds `step x frame steps` to the
value, the frame steps being the dword `0x022CA624` that `0x0035E790` returns¹;
when `step >= 0 ? value >= target : value <= target` the value is clamped to the target and the slot marked expired². The values are therefore seconds counted at the frame rate: the ride is
180 seconds.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003EBA17`-`0x003EBA4A` |
| ² | `0x003EBA4F`-`0x003EBA60` |

</details>

A mount starts the ride timer through the mode transition table, not through the verb
([party control modes](../Engine-Core/party-control-modes.md#the-transition-dispatcher)):

- `0x00303D90(1)` sets the riding bit and the count;
- the next committed transition pass `0x00233AA0` (from the actor drive pass `0x0025D9E0`) finds the
  level changed to 2 and runs row 2's enter-with-commit handler `0x00304060`: it attaches the rider
  (below), loads slot 1 with `max(+0x5AE4, 2.0)`, 180 at that point, and slot 2 with `+0x5AE8`,
  re-applies turbo from bit `0x2` and sets bit `0x1`¹;
- the same handler runs again on every later committed pass that finds level 2 unchanged (the
  dispatcher's "stay" call, `0x0030D915`-`0x0030D929`; `0x00304060` has no once-only test and returns early only
  when roster entry 3 has no unit, `0x00304073`-`0x00304076`): each run re-ties the rider
  and reloads both slots from `+0x5AE4` and `+0x5AE8`, which `0x00304440` keeps current;
- the uncommitted enter handler `0x00304180` places the chocobo at the rider, builds the focus list
 ² and sets `0x022C83E8` bit `0x8` (`0x0035C900(1)`, `0x003043DE`); it skips all of
  this when roster entry 3 has no unit (`0x0031B8C0(3)`, `0x003041A5`);
- `0x00304180` builds the focus list only when the saved leader's member record³ exists with
  byte `+5` zero and a row type from 7 to `0x19`⁴, and places the chocobo only once
  per ride (unit flag bit `0x4000000`, tested at `0x003042C3` and set at `0x00304398`);
- the uncommitted leave
  `0x00304400` clears bit `0x1` and detaches the rider⁵;
- the committed leave `0x00304140`
  runs `0x0025A160` on the rider's slot and, only when the riding bit is already clear⁶, the
  full reset `0x00304680` and `0x0035C770(0)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003040BC`-`0x00304131` |
| ² | `0x00327850`, `0x003042AE` |
| ³ | `0x00327240` |
| ⁴ | `0x003041B3`-`0x003041D7` |
| ⁵ | `0x0030440B`, `0x00304435` |
| ⁶ | `0x0030415E` |

</details>

`0x00304440` runs every field frame from the tick's per-slot pre-pass `0x00234590`¹ while
`+0x5AE0` bit `0x1` is set:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00234712` |

</details>

1. `+0x5AE4` = slot 1's value, or 180.0 while the debug-menu byte `+0xE1D` of `[0x001D50D0()]` is set
   (`0x0017D380`; row 229, "Enable infinite chocobo time", in the
   [debug menu commands](../Engine-Core/debug-menu-commands.md)); `+0x5AE8` = slot 2's value;
2. when `0x00303CC0()` allows a dismount, slot 1 has expired, that byte is clear, the ladder is 2
   and the chocobo (`0x0031B8C0(3)`, the unit of roster entry 3) exists: `0x00311E20()` records the party
   anchor from the character under control (below) and `0x0035CFA0(1)` starts the dismount task;
3. when slot 2 has expired and turbo is on: the chocobo's render mode is set to 3, `+0x5AEC` = 0,
   animation `0x2001` is requested and bit `0x2` is cleared.

`0x00311E20` records the anchor by a tail jump to `0x0033CA00` (`0x00311E73`;
[navigation](../Movement-And-Pathfinding/navigation-mesh-and-pathfinding.md)) and does nothing while `0x022BE974`,
which `0x00311E10` writes, is non-zero¹; its own read of the character's position² is not used.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00311E24`-`0x00311E2B` |
| ² | `0x00265020`, `0x00311E65` |

</details>

Turbo (`0x00303F00(on)`) sets `+0x5AEC`, puts the chocobo's render record in mode 1 (on) or 3 (off)
and, when the bit changes:

- on requires ladder 2 and a non-zero charge count¹, tested before anything else, so an
  empty count refuses even with the endless-turbo byte set;
- it loads slot 2 with `[0x01DFE0B8] × [0x008F8180]` seconds²: the time base, 1.0 in the image
  and 2.0 under FrameLimit 1, times 10.0;
- with the debug-menu byte `+0xE1E` set (`0x0017D3A0`; row 230, "Enable infinite chocobo turbo time") it sets the
  count back to 3 (`0x00303FDD` `or 0xC`), otherwise it stores the count less one³;
- it requests animation `0x2010` on the chocobo⁴; off requests `0x2001`; no request is made
  when `0x0031ABF0(3)` returns null⁵; either way bit `0x2` is toggled⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00303F82`-`0x00303F92` |
| ² | `0x00303F98`-`0x00303FC8` |
| ³ | `0x00303FED`-`0x00303FFD` |
| ⁴ | `0x0030401A`, `0x00329A10` |
| ⁵ | `0x00304003`-`0x00304006` |
| ⁶ | `0x00304026`-`0x0030403B` |

</details>

The count is written only by the mounts (`0x00303DC6` and the special presentation's `0x00306A23`, both `or 0xC`),
by turbo, by the reset `0x00304680` (`0x00304726`, cleared) and by the transition restore `0x002EF410` (below), so a ride
has three dashes and gets no dash back. While turbo is on the chocobo's speed is doubled, `speed * 2`: `0x003045A0`
computes `speed * [0x01CEBC08]`, the chocobo definition's speed times `[0x01CEBC08]` = 2.0, when bit `0x2` is set
(`0x003045D5`-`0x003045DA`;
[player movement](../Movement-And-Pathfinding/player-movement.md)).

`0x003045A0` works on roster entry 3, the actor `0x0031ABF0(3)` returns (a jump to `0x00263750`, `0x003045AD`-`0x003045CA`). Its
speed `0x003204E0(actor, 1)` is the model parameter `0x09000202`¹ times the time base
`[0x01DFE0BC]` (1.0, or 0.5 at 60 fps; [startup constants](../Engine-Core/startup-constants.md);
`0x003205AD`-`0x003205B9`) and, for an actor of kind `0x60`, times the actor's scale, the third float of `0x00265240`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01EED324`, `0x0032052D`-`0x00320538` |
| ² | `0x00265240`-`0x00265248`, `0x00320541`-`0x0032057A` |

</details>

For an actor of any other kind `0x00265240` writes no float, and `0x003204E0` takes a stack slot it never writes, its own
home slot `[rsp + 0x68]`, as the scale¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0032055C`-`0x0032057A` |

</details>

The one direct way to `0x003045A0` is the riding arm of `0x00235EA0`¹, whose direct calls are in `0x00358A20`,
as the walk ratio's divisor when the controlled character has an actor², and in `0x00358CB0`, for
the placement's speed past its manager, skip-flag and placement tests (`0x00358CC7`-`0x00358D19`; [player
movement](../Movement-And-Pathfinding/player-movement.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00235EB1` |
| ² | `0x00358A37`-`0x00358A51` |

</details>

The dash drains in slot 2 at the ticker's rate, from `[0x01DFE0B8] x 10.0` to 0 (10.0 with the image value 1.0;
20.0 when FrameLimit 1 makes `0x001EDDC0` store 2.0 there, `0x001EDDD8`), and `0x00304440` ends it in its step 3 when
the slot expires. The gauge the player sees is the count alone: of the twelve call sites of the record
filler `0x003200A0` (in seven functions), no site reads the turbo time `+0x10` (the ride HUD record access
table), so a running dash shows no bar and no number, only the spent mark's fade (below).

At Frame Rate 60, with a chocobo hired from Gurdy in West Barbican (field 630), the ride time
fell by 0.016675 a frame, one second a second, and the dismount task `0x0035CFA0` started when it ran out, 183
seconds after the riding setter `0x00303D90(1)` ran. One dash took the marks from three to two,
loaded the turbo time with 20.0 (`0x01DFE0B8` 2.0 times 10.0) and ended after 1,200 frames, twenty seconds, with
two marks left.

### The debug switches

Two debug-menu rows reach the ride, both toggles of a byte of the debug object `[0x001D50D0()]`
([debug menu commands](../Engine-Core/debug-menu-commands.md)):

| Row | Text | Toggle | Byte | Reader | Read at | Effect |
|---|---|---|---|---|---|---|
| 229 | Enable infinite chocobo time | `0x001D3B31` | `+0xE1D` | `0x0017D380` | `0x00304458`, `0x003044BD` | the ride time is written as 180.0 every frame and the timer dismount is skipped |
| 230 | Enable infinite chocobo turbo time | `0x001D3B46` | `+0xE1E` | `0x0017D3A0` | `0x00303FCD` | a dash sets the count back to 3 instead of spending one |

The two readers have no other callers; the dash length itself is not changed by either row.

### The ride HUD

The HUD is a widget tree under the manager `0x003CA860`, a `0xAA0`-byte task that `0x003CA280` builds once into
`0x02B47758` when the field HUD is set up (`0x0035C630`, run by `0x00253780`) and `0x003CA2B0` frees with the HUD
([HUD](../Menus-And-HUD/hud.md), `0x0028F2F0`). `0x0028FD70` asks the manager to show it while chocobo mode is on
(`0x0037C860`, `0x003CA1E0`: `+0xA90` = 1) and to hide it otherwise (`0x003CA1C0`: `+0xA90` = 2); the dismount task asks
for the hide in state 1.

`0x0028FD70` makes neither request while the field HUD `[0x0209BE80]` does not exist: it
returns 0 at once¹. Its chocobo-mode test is `0x003CA2E0`, a jump to `0x0037C860`²,
and its other work is the party list's ([party list](../Menus-And-HUD/party-list.md)). On message 2 the manager acts on
`+0xA90`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0028FD74`-`0x0028FD7E` |
| ² | `0x0028FD85` |

</details>

| Request | State of the children | Then |
|---|---|---|
| 1, show | chocobo mode does not hold (`0x0037C860`, a thunk to `0x00303EC0`) | nothing yet |
| 1, show | the marks widget is up and not closing (its `+0x1D4` bit `0x2`, set on message 15) | clears the request (`0x003CAA07`-`0x003CAA2C`) |
| 1, show | none of the marks, the control window and the TIME root is up | builds the marks widget `0x003CB150` at `+0xC0` (`0x003CB0C0`, which sends it message 16) and the TIME root `0x003CAE00` at `+0x460` (`0x190` bytes), then clears the request (`0x003CA9FA`-`0x003CAA94`) |
| 2, hide | the Dismount dialog is up | closes the dialog's window once (`+0x6B0`, marked in `+0xA80` bit `0x1`) |
| 2, hide | the marks widget has set up (its `+0x1D4` bit `0x1`, read at `+0x294`) and is not closing | closes the marks, the TIME root and the control window (`+0xC0`, `+0x460`, `+0x2A0`, `0x00244F00`) and clears the request (`0x003CA96B`-`0x003CA9EE`) |
| 2, hide | no marks widget, or one closing | clears the request (`0x003CA9AC`, `0x003CA9C2` to `0x003CAA94`) |

The children:

| Widget | Built | Does |
|---|---|---|
| TIME root `0x003CAE00` | by the show | on message 1 decodes record 2 of the field HUD layout file (`0x002432B0`, `0x003CAE7D`), takes its rectangle from the record's `+0x04`-`+0x0A` (`0x003CAE94`-`0x003CAEAE`) and installs the descriptor at `0x00D11730` (`0x00247570`, `0x003CAEBF`); when opened (message 14) it builds the timer `0x003CA530` (`0xD0` bytes, `0x003CAE3D`), attaches it (`0x00244960`) and opens it (`0x00246AC0`, `0x003CAE53`) |
| timer `0x003CA530` | by the TIME root | each tick writes the ride time left as three digits of whole seconds and one digit of tenths (`0x0029F6E0`, `0x003CA76A`, `0x003CA798`) |
| marks `0x003CB150` | by the show | the turbo marks below; when opened (message 14) it posts message `0x1D` up the chain (`0x003CB249`) |
| control window `0x003CAB00` | by the manager on message `0x1D` (`0x1C0` bytes at `+0x2A0`) | the buttons below |
| Dismount dialog `0x003CA310` | by the manager on message `0x1E` (`0x4A0` bytes at `+0x5F0`), unless one is up | the question below |

The timer's colour is menu colour 0 while at least 1.0 second is left. Below that it blends from colour 0 towards
colour 6 as the time falls (`0x002752E0` with `t × 256`, `0x003CA684`-`0x003CA6F5`). At or below 0 it also pulses: from
the first such tick (kept at `+0xC0`) the red, green and blue are scaled by `(128 + 64 × sin(pi × ticks / 30)) /
128`, `ticks` counted on the UI tick counter `0x0208F570` (`0x003CA603`-`0x003CA64A`, `sinf` through `0x00861F0E`).

`+0xC0` is read before it is stored, so the first pulse tick uses the whole value of `0x0208F570` as `ticks`¹. The red, green and blue of the blended colour become `c * (int)scale >> 7`; the
alpha is the blend's own².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CA603`, `0x003CA61B`-`0x003CA653` |
| ² | `0x003CA64A`, `0x003CA6FA`-`0x003CA740` |

</details>

The timer acts on messages 1 and 2; any other goes to `0x005C5230`¹. On message 1 it decodes
record 3 of the field HUD layout file, copies the record's rectangle to `+0x98`-`+0x9E`², and
gives its second child node a picture: `0x00272CB0` on the dword at `+0x08` of the ride record that `0x003200A0` fills
goes to the node's `+0x18`, and `0x0020E620(0)` to its `+0x20`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CA54F`-`0x003CA562` |
| ² | `0x003CA7BA`-`0x003CA803` |
| ³ | `0x003CA80A`-`0x003CA83B` |

</details>

On message 2 the time left `t` is the float at `+0x0C` of that record¹. The whole seconds are
`(int)t` and the tenths are `(int)((t - whole) * 10)`². Both digit writes go to the object held
at `+0x18` of the timer's fourth node³: the first `0x0029F6E0` call writes the seconds as 3
digits on that object's first node, and the second writes the tenths as 1 digit on its fourth node⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CA593`, `0x003CA5AB` |
| ² | `0x003CA5BF`-`0x003CA5D8` |
| ³ | `0x003CA5A3`-`0x003CA5B8` |
| ⁴ | `0x003CA752`-`0x003CA798` |

</details>

The control window reads its buttons on message `0x1F`, which `0x003CA200` sends while it is up and its `+0x2E0`
bit `0x10` is set (from `0x00253C70`, `0x00253F6B`). Its legend is scene `0xC` of the button legend¹, and its
two keys are signals 13 and 14 ([small bin tables](../Game-Files-And-Data-Tables/small-bin-tables.md)), which
the shipped table ties to buttons `0x16` and `0x17`, so `0x0029DBE0` returns the confirm mask `0x01E0C2A0` and the
cancel mask `0x01E0C2A4`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0029DA70` |

</details>

- cancel (`0x10E`, `0x003CAC76`-`0x003CAC89`) posts message `0x1E` up the chain¹, which opens the Dismount
  dialog;
- confirm (`0x10D`, `0x003CACB0`-`0x003CACC3`) starts turbo (`0x00303F00(1)`) and plays sound `0x55` when turbo is off and
  a charge is left, and plays sound 5 otherwise²;
- each tick (message 2) it shows its confirm prompt node only while turbo is off and a charge is left
 ³;
- on its input turn (message 10), once the ride time is at or below 0 and `0x00303CC0()` allows a dismount, it asks the
  manager for the hide⁴;
- message 1 builds it; the label loop runs for buttons 0 and 1 only while the button number is below the legend's
  count byte `+0x02`⁵, and the template text comes from `0x002F9860(0x467C)`
 ⁶;
- message `0x0E` gives it the focus with `0x002470D0(self)`⁷, and message `0x12` calls `0x002470C0(self)`
 ⁸;
- the six arms are picked through the byte table `0x003CADD4` and the jump table `0x003CADB8` for messages 1 to `0x1F`;
  every other message goes to `0x005C5230`⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00275440` |
| ² | `0x003CACC9`-`0x003CACF7` |
| ³ | `0x003CAD1F`-`0x003CAD35` |
| ⁴ | `0x003CAD49`-`0x003CAD6F` |
| ⁵ | `0x003CABF0`-`0x003CABF7`, `0x003CAC4F` |
| ⁶ | `0x003CAC0B`-`0x003CAC13` |
| ⁷ | `0x003CAC5B` |
| ⁸ | `0x003CAD7A` |
| ⁹ | `0x003CAB25`-`0x003CAB52`, `0x003CAD86` |

</details>

The control window's two button labels are text buffers of `0x80` bytes at its `+0xC0` and `+0x140`. For button i (0 and 1), `0x003CAB00` takes `+0xC0 + i x 0x80`¹, has the formatter `0x002B4090` write the template text `0x467C` into it with the values of legend entry i of `0x0029DA70`², and gives the buffer to child node i as its text at `+0x18`³, with `0x0020E620(0)` at `+0x20`⁴. The signal widgets of [Message windows](../Menus-And-HUD/message-windows.md) build their labels the same way.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CAC00`-`0x003CAC10` |
| ² | `0x003CAC13`-`0x003CAC2F` |
| ³ | `0x003CAC39` |
| ⁴ | `0x003CAC3D`-`0x003CAC44` |

</details>

All the widgets read the ride through `0x003200A0(0, out)`, which fills a `0x34`-byte record (Layouts): the
summon's half when an Esper is out¹, else the chocobo's half while the riding bit is set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003135E0` |

</details>

#### The turbo charge marks

The marks widget `0x003CB150` shows the charges as up to three marks, and keeps the
record `[0x0209AC30] + 0x28` at `+0x1C8` on message 1:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Message 16 sets `+0x1D4` bit `0x1`, decodes the child's layout from that record (`0x002432B0`, item 0, `0x003CB1CF`), installs descriptor entry 1 (`0x002735E0(1)`, `0x00247570`), takes its rectangle from the item's `+0x04`-`+0x0A`, runs `0x003CB320` and then opens itself. | `0x003CB1EC`-`0x003CB217`<br>`0x00246AC0`, `0x003CB227` |
| 2 | `0x003CB320` gives the three 0x58-byte mark records at `+0xC0` their nodes (`+0x40`, from the table `0x00D11758`) and shows the marks below the charge count, `+0x14` of `0x003200A0` (mask `0xC` of `+0x5AE0`, `0x00304610`); the count, at most 3, goes to `+0x1D0`. |   |
| 3 | Message 2, while `+0x1D4` bit `0x1` is set, runs `0x003CAED0`. When the count has dropped, the last shown mark gets two tweens: the alpha of its four vertex colours over 32 steps and their colour over 16. | `0x002726C0`, `0x002727C0` |
| 4 | While a tween runs, `0x003CAED0` writes its value into the node's colours; a mark whose tweens have both ended is hidden. | `0x00271960`<br>`0x00272710` |

#### The HUD parts

The five widgets are built inside the manager's `0xAA0` bytes with `0x00245000` ([widgets](../Menus-And-HUD/widgets.md#construction)).
Four take a record of the field HUD layout file at `[0x0209AC30] + 0x28`, decoded by `0x002432B0` (the dialog takes
no record); the marks, the control window and the TIME root install an animation descriptor with `0x00247570`, while
the timer and the dialog keep the default `0x00915198` ([widgets](../Menus-And-HUD/widgets.md#opening-and-closing-runs)):

| Part | Procedure | Size | At | Layout record | Descriptor | Nodes |
|---|---|---|---|---|---|---|
| manager | `0x003CA860` | `0xAA0` | `0x02B47758` | no record: its rect is `0x01E0C1D8` x `0x01E0C1DC` at 0, 0 (`0x003CAA9D`-`0x003CAABD`) | no descriptor; it sets its draw priority to `0xA0` with `0x00247930` (`0x003CAACC`) | |
| marks | `0x003CB150` | `0x1E0` (`0x003CB0ED`) | `+0xC0` (`0x003CB0E3`) | 0 (`0x003CB1C7`) | table entry 1 (`0x003CB1D4`) | items 3, 4, 5 of the record, from `0x00D11758` (`0x003CB347`) |
| control window | `0x003CAB00` | `0x1C0` | `+0x2A0` | 1, through the marks' record (`0x003CAB65`) | table entry 4 (`0x003CAB9D`) | two `0x80`-byte labels at `+0xC0` and `+0x140` from legend scene `0xC` |
| TIME root | `0x003CAE00` | `0x190` | `+0x460` | 2 (`0x003CAE73`) | its own at `0x00D11730` (`0x003CAEB5`) | |
| timer | `0x003CA530` | `0xD0` | the TIME root's `+0xC0` (`0x003CAE22`) | 3 (`0x003CA7C8`) | default | the digits through `0x0029F6E0`: three whole seconds, one tenth |
| Dismount dialog | `0x003CA310` | `0x4A0` | `+0x5F0` | no record: text `0x832` or `0x87C` into a `0x200`-byte buffer, window flags `0x418` plus `0x101` when the test fails (`0x003CA4A8`-`0x003CA4E0`) | default | its window at `+0xC0` (`0x00241C90`) |

The descriptors are two halves of `0x14` bytes, open and close; their words are (1, 200, 1, 40) at
`0x00D11730`, (1, 200, 1, −50) for entry 1 (the marks) and (1, 200, 1, 0) with 50 in the third dword for
entry 4 (the control window) of the table at `0x009158C0`¹, the second word being the length in
milliseconds (`0x00246BC4` reads `+2`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002735E0` |

</details>

The marks widget's layout-record pointer at its `+0x1C8` (a qword,
`0x003CB198`) is read by the manager as its own `+0x288`, low dword sign-extended¹, and passed as
the control window's message `+8`; the marks' flags `+0x1D4` are the manager's `+0x294`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CA8FC` |
| ² | `0x003CA9B4` |

</details>

#### The ride's sounds

Six system sound ids are played by the two input widgets, all through `0x00249C60`
([sound effects](../Sound-And-Music/sound-effects.md)):

| Id | Site | When |
|---|---|---|
| `0x55` | `0x003CACE6` (the id loaded at `0x003CACE1`) | confirm with turbo off and a charge left: the dash starts |
| 5 | `0x003CACF7` | confirm otherwise: refused |
| 4 | `0x003CA3F8` | the Dismount dialog's first tick after opening |
| `0x56` | `0x003CA3CB` | yes, with the ground test passing: the dismount task starts |
| 3 | `0x003CA379` | cancel (`0x8102`) |
| 2 | `0x003CA3E8` to `0x003CA379` | any other answer, or yes with the test failing |

### Where a dismount is allowed

`0x00303CC0()` returns 1 only when the ladder is 2, the chocobo exists, the leader's actor
(`0x00263750(0x00327200())`, `0x00303D0D`-`0x00303D1F`) exists and `0x00336390(position,
radius, 0)` passes: the chocobo's position¹ and the four corners `radius` away along
both axes, (x ± radius, z ± radius) at the same height, all lie on walkable ground², with `radius` the
larger of the leader's two `0x00265090` radii.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00265020` |
| ² | `0x0026E100` |

</details>

`0x00336390` tests the centre first and then (x + r, z + r), (x + r, z − r), (x − r, z + r) and (x − r, z − r), each
through the thunk `0x0032A6A0` with its third argument as a 16-bit value and 0¹, and returns 0
at the first point that fails², 1 when all five pass³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003363BD`-`0x003364A0` |
| ² | `0x003363C6` |
| ³ | `0x003364A9` |

</details>

The Dismount dialog uses the same test. The dialog `0x003CA310`, which the HUD manager builds when the
control window's cancel button asks for it (The ride HUD, above), shows text `0x832` "Dismount?" when the test
passes and `0x87C` "You cannot dismount here." when it does not¹. Its answers, by the
message-12 sub-code²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CA4BA`-`0x003CA4C6` |
| ² | `0x003CA36A`-`0x003CA3E8` |

</details>

| Answer | Sound | Then |
|---|---|---|
| `0x8102`, cancel | 3 | closes |
| `0x8100`, yes, with the test passing | `0x56` | `0x0035CFA0(0)`, `0x0035D010(1)`, closes |
| any other, or a failed test | 2 | `0x0035D010(0)`, closes |

On its first tick after opening (`+0x490` bit `0x2`) it plays sound 4¹. With the turbo sounds
`0x55` and 5 these are the ride's system sounds, all through `0x00249C60`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CA3EA`-`0x003CA3FD` |

</details>

On opening (message 1) the dialog first hides the menu hand¹ and runs `0x002470D0`, stores the
menu mode `0x02092730` at `+0x494`², sizes itself to the screen, 0, 0 by `[0x01E0C1D8]` x `[0x01E0C1DC]`³, and attaches the window it builds to itself⁴. The ground test runs
at opening for the flags and the text⁵ and again for any answer other than the cancel⁶, so a yes counts only while the test still passes.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003678F0`, `0x003CA425` |
| ² | `0x003CA432` |
| ³ | `0x003CA44C`-`0x003CA47B` |
| ⁴ | `0x00244960`, `0x003CA500` |
| ⁵ | `0x003CA49C`, `0x003CA4BA` |
| ⁶ | `0x003CA396` |

</details>

Each tick (message 2) the dialog also tests its window (`0x00273A20(+0xC0)`, `0x003CA40B`): once the window is gone it
destroys itself¹, which sends it message 18, the close message below.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00245020`, `0x003CA41B` |

</details>

The dialog's open message runs `0x0035CF10`¹: it clears `0x022CA45C`, resets the battle menu
(`0x00252B40(0x14)`) and takes two holds through `0x002E1C20(8)`. A confirmed Dismount then calls `0x0035D010(1)`², which stores 0 in `0x022CA45C`; a refused test or any answer other than `0x8100` and the cancel
`0x8102` calls `0x0035D010(0)`³, which stores 1. The close message runs `0x0035CF50`⁴: with
no dismount task in `0x022CA468`, or with `0x022CA45C` set, it releases both holds (`0x002E1CA0(8)`), runs
`0x00252D90` and clears `0x022CA45C`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CA43E` |
| ² | `0x003CA3B5` |
| ³ | `0x003CA3DE` |
| ⁴ | `0x003CA360` |

</details>

### The dismount task

`0x0035CFA0(fromTimer)` spawns a `0xD0`-byte task on `0x0035C960` when the field is live (`0x00265680()` = 1, as for
the ticker) and no dismount task is running (`0x022CA468` = 0), passing `fromTimer` at `+0x08` of the creation record¹; otherwise it does nothing. The handler's open step (message 1) sets the state
byte `+0xC0` to 6, keeps `fromTimer` in byte `+0xC2`², records the task in `0x022CA468` and, for a timer
dismount, clears `0x022CA45C` and resets the battle menu (`0x00252B40(0x14, 1)`, `0x002E1C20(8, 0)` and
`0x002E1C20(8, 0xB)`, `0x0035C9F7`-`0x0035CA20`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00244F50`, `0x0035CFCC`-`0x0035CFEB` |
| ² | `0x0035C9ED` |

</details>

Every dismount then takes `0x002E1C20(8, 0xC)`, sets its draw priority to `0xF`¹, opens under the main
root² and runs `0x00247870(task, 0)` and `0x002470D0`³. When the task is destroyed
(message 18) it releases `0x002E1CA0(8, 0xC)`, `0x002E1CA0(8, 0)` and `0x002E1CA0(8, 0xB)`, clears `0x022CA468`, runs
`0x00252D90` and clears `0x022CA45C`⁴; other messages go to `0x005C5230`, which returns 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00247930` |
| ² | `0x00246AC0` |
| ³ | `0x0035CA25`-`0x0035CA54` |
| ⁴ | `0x0035C988`-`0x0035C9BE` |

</details>

Every later frame (message 2) runs the state machine `0x0035CA70`:

| State | What it does | Next |
|---|---|---|
| 6 | fade out, 30 frames (`0x002EFA70(0, 0x1E, 0)`) | 8, then 1 |
| 8 | waits for the fade (`0x002EFD20(0)` = 1) | the stored next state |
| 1 | `0x0026C3C0(0)`, `0x00303D90(0)` (the dismount), `0x003CA1C0`, `0x003C58B0`, `0x003634B0(0xF)` | 9 |
| 9 | `0x002DEBE0(-1)` finds the music slot; `0x002DEE50(slot, 0x5A)` and `0x003611F0(0x5A)` stop the chocobo theme | 10, or 12 with no slot |
| 10 | waits for `0x002F1A30(1)` = 0, then `0x002DEDE0(slot)` | 11, or 12 for a negative slot |
| 11 | waits for `0x001DBBF0(slot)` = 0 | 12 |
| 12 | `0x00360D70` or `0x00360E50`; `0x0026DE00(0)` picks the field's track | 13 or 14, or 2 with no track |
| 13 | `0x00360C20(track)` = 5 restarts the field music (`0x002DEC00`, `0x002DECE0`); stays in 13 until then | 2 |
| 14 | `0x00361630(track)`, repeated while it returns a negative value | 13 |
| 2 | `0x00282F80`, `0x00283270(1)`, `0x002839B0`: rebuild the party status records | 3 |
| 3 | builds the slot list from the roster (`0x00282DF0`, the `0x0209AC30 + 0xB10` membership bytes) and applies it (`0x00283870`, `0x003273D0(unit, 1)`, `0x00283840(0)`) | 4 |
| 4 | waits for `0x00283980()`, then `0x00283940`, **`0x0032AB60(0x73, 0)`** (story flag 115 cleared, `0x0035CE74` `xor edx, edx`), `0x0026C840(0)`, `0x003634B0(0xF)` | 7 |
| 7 | fade in, 30 frames (`0x002EFA70(0, 0x1E, 1)`) | 5 |
| 5 | ends the task (`0x00244F00`) | |

`0x0026C3C0(m)` is `0x0026C3E0(0x02098E10 + 0x288 x m, 1)` and `0x0026C840(m)` is `0x0026C5D0(0x02098E10 + 0x288 x m)`, each by a
jump¹; states 1 and 4 pass an `m` of 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0026C3C0`-`0x0026C3D9`, `0x0026C840`-`0x0026C854` |
| ² | `0x0035CB3A`, `0x0035CE80` |

</details>

### Reset, restore and the save

- `0x00304680` is the full reset: `0x00303D90(0)`, the turbo end, `+0x5AE0` bits `0x1`, `0x4` and `0x8` cleared,
  the two floats `+0x5AE4` and `+0x5AE8` and the last turbo argument `+0x5AEC` zeroed
 ¹, `0x0035C900(0)`. It runs from the battle runtime reset `0x00237DF0`
 ² and from `0x00304140`, which calls it when the riding bit is clear.
- `0x00304060` and `0x00304140` are row 2's committed enter and leave handlers of the transition table
  `0x01EECFC0` (`0x0030D8B0`; The ride timer and the turbo timer, above).
  - `0x00304060` restores a ride: it attaches the leader to the chocobo (`0x002E28C0(chocobo, leader)`, `0x00304097`, then
  `0x002ECF10`; the attach below),
  reloads slot 1 with `max(+0x5AE4, 2.0)` (the floor at `0x01CEBC08`) and slot 2 with `+0x5AE8`,
  re-applies turbo from bit `0x2` and sets bit `0x1`.
- The ride is in the save, in the transition record ([save data fields](../Saving-Loading-And-Settings/save-data-fields.md)):
  - `0x002EF3C0` copies the whole dword `+0x5B04` into the record's `+0x28` and the ride state `+0x5AE0`-`+0x5AEF`
    into its `+0x08`³; `0x002EF410` writes both back;
  - when the restored ride's timer bit is set⁴, `0x002EF410` also reloads slot 1 with
    `max(+0x5AE4, 2.0)`⁵ and slot 2 with `+0x5AE8`⁶, sets the riding bit and clears bit `0x1`
    of `+0x5B04`⁷;
  - the restore `0x005843E0` calls `0x002EF410` only while the block's flag bit `0x1000` is clear (`0x00236760`, tested at
    `0x00584418`; the call at `0x00584423`), and then restores the first spawn-keep pair⁸;
  - with the bit set it restores the second spawn-keep pair instead when the load mode `0x00394450()` is not 3 or the
    save header's `+0x57` bit `0x1` is set⁹, and in either case clears
    bit `0x2` of `+0x5B04`¹⁰, so such a load never arrives riding.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00304734`-`0x0030474E` |
| ² | `0x00237E4B` |
| ³ | `0x002EF3D3` |
| ⁴ | `0x002EF45D` |
| ⁵ | `0x00304790` |
| ⁶ | `0x003047C0` |
| ⁷ | `0x002EF47E`-`0x002EF48C` |
| ⁸ | `0x0058442F`, `0x0058443B` |
| ⁹ | `0x00584442`-`0x0058445E` |
| ¹⁰ | `0x0058446A` |

</details>

### The rider attach

`0x002E28C0(mount, rider)` is `0x002E26F0(mount, rider, 15)`: the rider is tied to attach slot 15 of the mount's model.
`0x002E26F0(parent, child, slot)` needs both actors' secondary records (`+0xC0`; a null actor counts as
a missing record, `0x002E2714`-`0x002E273D`) and both render ids (dword `+0` of each, not -1, `0x002E275B`/`0x002E2764`;
their low words are passed on).

Between those two tests it detaches the child when its secondary `+0x14F` bit `0x1`
is set¹, so a child refused for a render id of -1 is left detached. Past both tests it sets
that bit and runs `0x0025D540`², then:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E6B10`, `0x002E2756` |
| ² | `0x002E2777`-`0x002E277E` |

</details>

- with the child's `+0x14F` bit `0x4` set, it passes the child's three authored vectors to `0x0042F3B0`: secondary
  `+0x120` to the render record's `+0x140`¹, `+0x128` to its angles `+0x120`² and `+0x130`
  to its scales `+0x160`³; a missing vector gives 0, 0, 0, or 1, 1, 1 for the scale;
- otherwise `0x002EDAA0(parent id, slot, child id)`⁴ sets the child record's angles `+0x120` and its
  `+0x140` to 0, 0, 0 with 1.0 in the fourth float and clears its `+0x284` bit `0x200` (`0x00420CF0` and `0x00420F20`
  with 0, 0, 0; `0x00420CF0` first copies the old angles to `+0x250`-`+0x258`, `0x00420D00`-`0x00420D18`), then
  `0x0042F310` ties it (a tail jump with the child id, the parent id and the slot, `0x002EDB28`);
- `0x002EDAA0` takes the child record as `[0x022C6F28] + 0x740 x child id`; for a child id of `0xFFFF` or a record whose
  `+0x284` is 0 it skips the zeroing and still jumps to `0x0042F310`⁵, which returns at once
  for the child id `0xFFFF`⁶ and stores nothing on the empty record⁷;
- both ties store the parent's render id at the child record's `+0x3CE` and the slot at `+0x3CC`, set `+0x290` bit
  `0x80000` and clear bits `0x40000` and `0x100000`⁸, a
  pending attachment ([character fades](../Graphics/character-fades.md), `0x0042F880`);
- both do nothing when either render id is -1⁹, and both set the
  parent record's `+0x284` bit `0x40000000` when its bit `0x4` is set¹⁰;
- `0x0042F310` skips the stores when the child's record is empty (`+0x284` 0, `0x0042F37D`); `0x0042F3B0` has already
  passed the vectors to that null record by then (`0x0042F447`-`0x0042F47D`, test at `0x0042F485`);
- `0x0025D480` then clears the three vector pointers and bit `0x4`, so the vectors serve one attach. It runs on every
  path out of `0x002E26F0`, the refusals included¹¹, so a refused attach also drops the vectors.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00420F20` |
| ² | `0x00420CF0` |
| ³ | `0x00420D50` |
| ⁴ | `0x002E2892` |
| ⁵ | `0x002EDAB9`-`0x002EDAE6` |
| ⁶ | `0x0042F314` |
| ⁷ | `0x0042F380` |
| ⁸ | `0x0042F382`-`0x0042F3A0`, `0x0042F487`-`0x0042F4A4` |
| ⁹ | `0x0042F314`, `0x0042F31E`, `0x0042F3B4`, `0x0042F3CF` |
| ¹⁰ | `0x0042F34E`-`0x0042F356`, `0x0042F404`-`0x0042F40C` |
| ¹¹ | `0x002E289A` |

</details>

`0x002E28D0(actor)` jumps to the detach `0x002E6B10(actor)`. For a non-null actor with a secondary record whose render id
is not -1¹, the detach calls `0x0042F250` with the render id's low word, runs `0x002E8E20(actor)`,
calls `0x002E5C90(actor, x, y, z, 1)` with the three floats at `+0x00`-`+0x08` of the movement context `+0xB8`, and
`0x002E5E10(actor, +0xA8, +0xAC, 1)` with that context's two floats².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E6B19`-`0x002E6B2D` |
| ² | `0x002E6B3E`-`0x002E6B82` |

</details>

On every path it then clears the secondary's `+0x14F` bit `0x1` when the actor has one and ends in `0x002E8FD0(actor)`¹; a null actor skips the calls but still reads address `0xC0` there.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002E6B8C`-`0x002E6BA7` |

</details>

The script verb `attachinfo` (`0x0026A140`, [actor record](../Characters-And-Objects/actor-record.md)) sets the vectors for the
next attach. The ride's path (`0x00304060` to `0x002E28C0`) sets no vectors, and the previous attach cleared them, so the
rider sits where slot 15 of the chocobo's model puts it
([character render records](../Graphics/character-render-records.md)). `0x002E26F0`'s other caller is
`0x0034A640`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0034A686` |

</details>

The verb's handler `0x00355D20` ends in a jump to `0x0026A140(actor, index, address)`¹, which stores the
address at `+0x120 + 8 x index` of the secondary context `+0xC0` and sets bit `0x4` of its byte `+0x14F`²; a null actor or a null context stores nothing³, and the index is not
tested. `0x0025D480` is the clear: it stores 0 in the three slots and then clears bit `0x4`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00355D82` |
| ² | `0x0026A154`-`0x0026A163` |
| ³ | `0x0026A143`, `0x0026A14F` |
| ⁴ | `0x0025D491`-`0x0025D4BD` |

</details>

Slot 15 is resolved when the request service runs `0x0042F880` and `0x004215A0` on the pending tie
([character render records](../Graphics/character-render-records.md#attaching-a-record-the-pending-tie-and-the-slot-table)).
The tie takes the slot path because the rider's own skeleton entry has bit `0x80` of `+0x00` set (`0x00421649`
tests the child's entry, `0x004215CE`-`0x004215FE`; the kind-2 builder sets the bit at `0x00372CB3`); a rider
without it would go to the named link `0x004218A0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00421838` |

</details>

The slot is then looked up in the chocobo's
model: `0x003E5AD0(parent, 15)`, entry 15 of the u16 table at `+0x14C` of section 1 of its `@FCP`
([model files](../Graphics/model-files-cm-ca.md#fcp)).

The ride chocobo is party-table row 26, model id 173, `monster/m11/m1178/m1178.cm`
([party table](../Party/party-table.md), [model asset list](../Graphics/model-asset-list.md)).
In that file the entry is 0, so the rider's skeleton is linked to node 0, the root (key `0x1D`, the
`model` bone, no pool translation), by `0x0046E640` and `0x00370390` (`0x00421738`-`0x0042175C`;
[animation playback](../Graphics/animation-playback.md#the-node-records-and-the-attach-tree)).

Only an entry of `0xFFFF` would fall back to bone key `0x1E`, `n_hara`, which in `m1178` is node 1,
at (0, 1.632, 0.122) from the root.

The slot-15 branch then sets the chocobo's `+0x284` bit `0x8000000` and the rider's bits `0x4000000` and `0x8000000`, bit `0x40` of
`+0x4B7` on both, resets both presentation entries¹, copies the 16 bytes at `0x02064AB0`
into the rider's angles `+0x120` and runs `0x00512C80` on its `+0x650`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0041CFC0` |
| ² | `0x0042177F`-`0x004217F0` |

</details>

`0x02064AB0` lies in `.data`'s zero-filled tail, and its only direct references are eight `movaps` reads¹, so the
angles are zero; with the authored vectors unset, `0x002EDAA0` had already zeroed `+0x140`. The rider's seat
is therefore the chocobo's root, with no offset and zero angles from the tie; the tie sets no posture.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002F36BC`, `0x003C51DE`, `0x003F53B0`, `0x003F5977`, `0x003F67E0`, `0x003F6B50`, `0x004217DB`, `0x004FEA3E` |

</details>

### Airship travel

There is no airship verb; `setflystatus` is the only flight-named verb and no shipped script calls it. Each of the
five aerodrome scripts (`rbn_b01`, `nac_b01`, `byu_b01`, `alc_e01`, `var_b01`) defines its own boarding counter and
departure watcher (`発着イベント監視`) actors, with its own price ids and route codes; the steps are the same in all five:

1. the counter prices the route with its own price ids, `0xB002` to `0xB00F` in all, three per aerodrome and two at
   `byu_b01` ([price-list-buys.tsv](../Rewards-EXP-Gil-And-Loot/price-list-buys.tsv)), and keeps the route code
   in `global_flag[2]`;
2. a monster attack is rolled with `rand_29(100)` against a chance that rises with quest 153's
   progress, into `battle_global_flag[1]`;
3. `subgill(price)`; a fade; the same dismount steps as `sumcho_byebye`, written out in `イベント再生とマップジャンプ`; scene 214
   (`eventread_e8(0, 214)`, `eventplay_ec(0)`). A party that books a private cabin (the counter's second answer) after
   the arrival scene in `alc_e01` has set `event_global_flag[2]` skips the scene: the counter's `高速移動時のマップジャンプ` fades,
   runs `sumcho_byebye` and jumps at once (steps 4 and 5);
4. the jump, always `mapjump(field, entrance, 1)`, in both functions: with the attack, tested first and for either
   ticket, `setmapjumpgroupflag(94)` and field 125 (`asp_a02`, the Sky Saloon);
5. without it, for a private cabin the destination aerodrome by route code (`0x314`/4, `0x320`/3, `0x317`/7,
   `0x31A`/7, `0x31D`/7); otherwise `setmapjumpgroupflag(94)` and field 124 (`asp_a01`, the Observation
   Parlour), which leads on to `asp_a02` or the Air Deck; `asp_a02` jumps to the destination by the same code.

Each route has its own clerk, who is placed and can be talked to only from a story counter value. The clerk's talk
stores the route code, and the counter's switch prices it.
[`airship-routes.tsv`](airship-routes.tsv) lists the 14 routes: from and to, the fare and its price id, the clerk,
the story point from which the route is sold, and the steps that show it.

In the Observation Parlour (`asp_a01`) the left shopkeeper's shop follows the route code in `global_flag[2]`: her
`set` step names it (`setshopname`), and the talk the director picks for that route opens it
(`openfullscreenmenu_48d(2, shop)`), in the ordinary and the battle version alike. The right shopkeeper is shop 36
on every route. What each shop sells, and from which story point, is in
[`shops.tsv`](../Items-Equipment-Shops-And-Licenses/shops.tsv), whose place column names the route.

| Route, either way | Route codes | Left shop |
|---|---|---|
| Rabanastre - Archades | 1, 2 | 31 |
| Rabanastre - Nalbina Town | 3, 4 | 30 |
| Rabanastre - Bhujerba | 5, 6 | 29 |
| Nalbina Town - Archades | 7, 8 | 32 |
| Nalbina Town - Balfonheim Port | 9, 10 | 33 |
| Bhujerba - Balfonheim Port | 11, 12 | 34 |
| Archades - Balfonheim Port | 13, 14 | 35 |

- Rabanastre sells Nalbina from story counter 350, Bhujerba from 670 and Archades from 4000.
- Bhujerba's clerks are placed from the start but cannot be talked to below 710.
- Every route to or from Balfonheim Port opens at 4100, and the other routes to and from Archades at 4000.
- The chocobo keepers and their prices are in
  [`price-list-buys.tsv`](../Rewards-EXP-Gil-And-Loot/price-list-buys.tsv).

The private airship's counter in `nac_b01` (`シュトラール受付`) and the `NPC01` actors of `rbn_b01`, `byu_b01` and `var_b01`
jump with `mapjump(dest, entrance, 4)`.
Everything in a flight is therefore a gil write, a scene that a private cabin can skip, and map jumps
([zone changes](zone-changes-and-mapjump.md)).

[`strahl-destinations.tsv`](strahl-destinations.tsv) lists the 18 destinations of the private airship's
menu (text 3075, "Choose your destination."): its entry, the number the scripts give it, the World Map
area, the field and arrival zone, the entrance, from when it is offered, and the steps.

The menu (selector 0, id 17) opens the World Map host in mode 2 (`0x0027F98E`, `0x002903F0(2)` at `0x0027FA27`).
Its area list¹ lists a destination's area while it is the current area, while its area gate
passes or while one of its persistence groups passes (`0x003C08B0`, with `0x003C0D70`), and otherwise while
its extra gate passes²; an area that fails all four is left out of the
list³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003BD1B0` |
| ² | `0x003C0C50`, `0x003BD291`-`0x003BD29B` |
| ³ | `0x003BD288`-`0x003BD29B` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

Struct ChocoboRide base=[`0x02EBF190`]`+0x5AE0` size=`0x10`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | flags | bit `0x1` timer running, bit `0x2` turbo on, mask `0xC` turbo charges |
| `+0x04` | `f32` | rideLeft | seconds; 180.0 at mounting (`0x00303D90`, `0x00304440`) |
| `+0x08` | `f32` | turboLeft | seconds (`0x00303F00`, `0x00304440`) |
| `+0x0C` | `u32` | turboArg | the last `0x00303F00` argument |

Struct RideHudRecord size=`0x34`     filled by `0x003200A0`(0, out); zeroed first:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x04` | `u32` | flags | bit `0x1` riding (`0x00303EE0`), bit `0x2` turbo on (`0x003045F0`) |
| `+0x08` | `u32` | chocobo | actor handle of roster entry 3 (`0x003589B0`) in chocobo mode, else 0 (`0x00303E90`, `0x0032011B`) |
| `+0x0C` | `f32` | rideLeft | `+0x5AE4` (`0x00304660`) |
| `+0x10` | `f32` | turboLeft | `+0x5AE8` (`0x00304670`) |
| `+0x14` | `u32` | charges | bits `0xC` of `+0x5AE0` (`0x00304610`) |
| `+0x18` | `u32` | leaderRow | block byte `+0x5AA4` (`0x00304630`, `0x003271D0`) |
| `+0x1C` | `u32` | summon | bit `0x1` an Esper is out (`0x003135E0`); `+0x20` to `+0x33` the summon's fields (`0x00313590`, `0x00313820`, `0x00313830`, `0x003137E0`, `0x003137F0`); when set, `+0x04` to `+0x18` stay 0 |

Struct TimerSlot base=`0x02B5EBC0` size=`0x14` count=8     slot 1 the ride, slot 2 the dash and the summon timer:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `i32` | start | the loaded value truncated to an integer (`0x003EBC79`), or the integer start (`0x003EBBC8`) |
| `+0x04` | `i32` | target | `0x003EBC74`; the ticker compares the value with it as a float (`0x003EBA3A`) |
| `+0x08` | `f32` | value | `0x003EBA90`; stepped by `0x003EB9A0`, clamped to the target on expiry |
| `+0x0C` | `f32` | step | +-0.016675 per frame step (`0x003EBCA8`; the 0.02 arm is unreachable); not written by the reset |
| `+0x10` | `u8` | running | 1 from `0x003EBD00`, 0 from the loaders, `0x003EBB90` and the reset |
| `+0x11` | `u8` | expired | 1 from `0x003EBD00`, the ticker and the reset; 0 from every load (`0x003EBCD7`, `0x003EBC34`); the loaders' zero-step store of 1 (`0x003EBC24`, `0x003EBCD0`) is unreachable |
| `+0x12` | `u8[2]` |  | no instruction in the access table reaches it |

Struct RideHudManager size=`0xAA0` at [`0x02B47758`]     procedure `0x003CA860`; the widget header to `+0xC0`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0C0` | `RideHudMarks` |  | the marks widget, `0x1E0` bytes, built by `0x003CB0C0`; the manager reads its `+0x1C8` as a sign-extended dword at its own `+0x288` (`0x003CA8FC`) and its `+0x1D4` at `+0x294` (`0x003CA9B4`, `0x003CAA18`) |
| `+0x2A0` | `u8[448]` |  | the control window `0x003CAB00`: `+0xC0` and `+0x140` its two `0x80`-byte labels |
| `+0x460` | `u8[400]` |  | the TIME root `0x003CAE00`; its `+0xC0` holds the `0xD0`-byte timer `0x003CA530` |
| `+0x5F0` | `u8[1184]` |  | the Dismount dialog `0x003CA310`; `+0xC0` its window, closed by the hide (`0x003CA988`, through the manager's `+0x6B0`); `+0x490` flags (bit `0x1` window closed, by an answer `0x003CA38A`, `0x003CA3D0` or by the hide `0x003CA994`, which tests it first `0x003CA97C`; bit `0x2` first tick pending), `+0x494` the menu mode `0x02092730` at open (`0x003CA432`) |
| `+0xA90` | `u32` |  | mask `0x3` the request: 1 show, 2 hide, cleared when acted on |

Struct RideHudMarks size=`0x1E0` at manager+`0xC0`     procedure `0x003CB150`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0C0` | `TurboMark[3]` |  | the three `0x58`-byte mark records |
| `+0x1C8` | `void*` |  | the field HUD layout record [`0x0209AC30`]`+0x28`, kept on message 1 (`0x003CB198`) |
| `+0x1D0` | `u32` |  | the shown count, at most 3 (`0x003CB3A9`, `0x003CAFC1`) |
| `+0x1D4` | `u32` |  | bit `0x1` set up (message 16, `0x003CB1BD`), bit `0x2` closing (message 15, `0x003CB29F`) |

Struct TurboMark size=`0x58`:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[32]` |  | alpha tween (`0x002726C0` / `0x002727C0` at `0x003CAF5F` / `0x003CAF6A`); `+0x14` i16 its value |
| `+0x20` | `u8[32]` |  | colour tween (`0x003CAF8F` / `0x003CAFB0`); `+0x28`, `+0x2C`, `+0x30` the targets `0xBF0`, `0xFF0`, `0xBF0`; `+0x34` i16 its value |
| `+0x40` | `void*` |  | the mark's layout item, item 3 + k of the record (`0x003CB36E`) |
| `+0x48` | `u32` |  | bit `0x1` shown, bit `0x2` spent, bit `0x4` alpha tween running, bit `0x8` colour tween running |

The timer widget keeps one field of its own, `+0xC0`, the UI tick at which the time first reached 0¹; the control window's two labels are the only fields past its header.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003CA653` |

</details>

The access tables beside this page list every instruction found reaching
[the ride state](chocobos-and-airships-ride-state-accesses.tsv) (`+0x5AE0`-`+0x5AEF`, `+0x5B04`,
`+0x5B08` of the block), [the ride HUD record](chocobos-and-airships-ride-hud-record-accesses.tsv) and
[the timer slots](chocobos-and-airships-timer-slot-accesses.tsv).

```python
mode = bit3(+0x5B04) ? 5 : bit2 ? 4 : town ? 3 : bit1 ? 2 : bit0  # 0x0030D9A0
riding            = bit1(+0x5B04)                                        (getchocobomodebit)
chocobo mode      = mode == 2                                            (getchocobomode)
ride ends when    timer slot 1 expired && mode == 2 && 0x00303CC0() && chocobo unit exists
```

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Verb or flag | Scripts | Calls |
|---|---|---|
| `setchocobomode` | 126 | 209 |
| `getchocobomodebit` | 503 | 5,228 |
| `getchocobomode` | 251 | 338 |
| `enable_by_chocobo` | 72 | 326 |
| `ridechocobo`, `getoffchocobo`, `btlAtelSetChocoboTurboMode`, `setflystatus` | 0 | 0 |
| `setmapjumpgroupflag(115)` / `releasemapjumpgroupflag(115)` | | 45 / 190 |
| `setmapjumpgroupflag(94)` | | 21 |
| `eventread_e8(0, 214)` | | 10 |
| `releasemapjumpgroupflag(94)` | | 4 |

Counts over the 1,114 `us` zone and event scripts. Five scripts spend the Gysahl Greens
(`subitem(0x20D8, 1)`), and 14 scripts call `setchocobomode(1)`.

</details>

## Operations

- Riding is engine-global: one bit, one flag, one timer. There is no per-actor rider state; the
  chocobo is the actor in roster entry 3 and the render-mode and animation calls target it.
- Two dismount paths exist, the scripts' `setchocobomode(0)` plus `releasemapjumpgroupflag(115)`
  and the native task, which clears the same flag in state 4. The Dismount dialog and the
  timer both go through the task.
- The ride timer pauses with the field: it only counts while `0x00304440` runs, and `0x00304060`
  reloads it from the saved seconds, never below 2.0.

## State

<details>
<summary>Show the state it keeps</summary>

| Address | Kind | Role |
|---|---|---|
| `[0x02EBF190] + 0x5B04` | u32 | the mode bits; bit `0x2` riding; saved in the transition record |
| `[0x02EBF190] + 0x5AE0`-`+0x5AEF` | struct | the ride state above |
| `0x02B5EBC0` | TimerSlot[8] | slot 1 the ride, slot 2 turbo (and the summon timer) |
| `0x022CA624` | u32 | the frame steps the ticker multiplies the step by (`0x0035E790`) |
| `0x01EECFC0` row 2 | ptr[4] | the chocobo level's transition handlers `0x00304180`, `0x00304400`, `0x00304060`, `0x00304140` |
| `0x02064AB0` | f32[4] | the rider's angles after the tie: uninitialised, read only |
| `0x022CA468` | ptr | the running dismount task, 0 when no dismount runs (set on the task's open, `0x0035C9E6`; cleared when it is destroyed, `0x0035C997`) |
| `0x022CA45C` | u32 | cleared when a timer dismount starts; 1 after a refused Dismount (`0x0035D010`), read by `0x0035CF50`; cleared again when the dismount task is destroyed (`0x0035C9BE`) |
| `0x01CEBC08` | f32 | 2.0, the restore floor for slot 1 |
| `0x01DFE0B8` | f32 | the frame base the turbo length multiplies, image value 1.0 |
| `[0x001D50D0()] + 0xE1D`, `+0xE1E` | u8 | debug-menu rows 229 and 230: endless ride, turbo charges refilled to 3 |
| `0x02B47758` | ptr | the ride HUD manager `0x003CA860`; its `+0xA90` low two bits are the show (1) or hide (2) request |
| story flag 115 (primary bank) | flag | riding, as the scripts see it |
| story flag 94 (primary bank) | flag | set before the Observation Parlour and attack jumps (scripts) |

</details>

## Modding notes

- To change the ride length, change the `180.0` that the setter and the per-frame refresh write
  (`0x43340000` at `0x00303D90` and `0x00304440`); the timer counts seconds at the frame rate.
- The dash length is `[0x01DFE0B8] × [0x008F8180]`¹. Both are shared constants: `0x008F8180`
  (10.0) also scales the HUD's tenths², so change the dash at the `mulss` in `0x00303F00`. The dash speed
  factor is `0x01CEBC08` (2.0), which is also the restore floor of the ride timer.
- The three charges come from the `or 0xC` at `0x00303DC6` and `0x00306A23`; a refill needs a write of bits `0xC` of
  `+0x5AE0`.
- The rider's seat is the chocobo model's special-id entry 15 (`m1178.cm`, `@FCP` payload `+0x40 + 0x14C + 30`, 0 = the
  root); another node there moves the seat. `attachinfo` vectors set on the rider before the committed pass
  (`0x002E26F0` with `+0x14F` bit `0x4`) offset (`+0x140`) and scale (`+0x160`) it from that node; their angles are
  replaced by the slot-15 branch's copy of `0x02064AB0`³.
- A mount without a script is `0x00303D90(1)` plus flag 115; a dismount without the fade is
  `0x00303D90(0)` plus clearing the flag. The task adds the fade, the music swap and the party
  rebuild.
- Mounting in a town is possible but leaves chocobo mode: the ladder puts the town flag above the
  riding bit, so the theme and the menu command do not follow.
- Airship travel needs no engine change: it is the aerodrome script's gil charge, a scene that a private cabin can
  skip, and `mapjump` calls; the route is a story global and the attack is a local random roll.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00303F98`-`0x00303FA3` |
| ² | `0x003CA5D0` |
| ³ | `0x004217E9` |

</details>

## Related

- [Zone changes and mapjump](zone-changes-and-mapjump.md): the jump the flights and the Observation Parlour use.
- [Save and teleport crystals](save-and-teleport-crystals.md): the crystal's dismount.
- [Save data fields](../Saving-Loading-And-Settings/save-data-fields.md): the transition record that carries `+0x5B04`.
- [The party block field map](../Party/party-data.md): the block the riding fields sit in.
- [Story flags](../Story-Events-And-Hunts/story-flags.md): flags 115 and 94 of the primary bank.
- [Actor record](../Characters-And-Objects/actor-record.md): the roster entries and the actor byte `+0x0B`.
- [The music control file and the BGM stream](../Sound-And-Music/music-table.md): tracks `0x5A` and `0x5B`.
- [Area flags](area-flags-navimapdata.md): the town bit the ladder ranks above riding.
- [Game over](game-over.md): what a party wipe does.
- [HUD](../Menus-And-HUD/hud.md) and [widget messages](../Menus-And-HUD/widget-messages.md): the field HUD the ride's widgets
  join and the message ids they answer.
- [Debug menu commands](../Engine-Core/debug-menu-commands.md): rows 229 and 230.
- [Party control modes](../Engine-Core/party-control-modes.md): the transition table whose row 2 starts and ends the ride.
- [Model files](../Graphics/model-files-cm-ca.md) and [animation playback](../Graphics/animation-playback.md): the special-id table and the node link the rider's seat uses.
- [Sound effects](../Sound-And-Music/sound-effects.md): the system sound player the ride's six ids go through.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 10 calls with 3 other topics</summary>

**Game files and data tables** (explained on [battle text tables](../Game-Files-And-Data-Tables/battle-text-tables.md), [resource sections](../Game-Files-And-Data-Tables/resource-sections.md), [character render records](../Graphics/character-render-records.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00253780`](../Game-Files-And-Data-Tables/ps2data-bin-families.md) (on ps2data bin families) | calls | [`0x00249180`](../Game-Files-And-Data-Tables/ps2data-bin-families.md) (on ps2data bin families)<br>[`0x00249580`](../Game-Files-And-Data-Tables/mrp-menu-resource-packages.md) (on mrp menu resource packages) |
| [`0x004215A0`](chocobos-and-airships.md) | calls | [`0x002ED570`](../Graphics/skeleton-entries-and-bones.md) Resource table: resolve entry by index (on skeleton entries and bones) |
| [`0x004218A0`](../Graphics/skeleton-entries-and-bones.md) (on skeleton entries and bones) | calls | [`0x002ED570`](../Graphics/skeleton-entries-and-bones.md) Resource table: resolve entry by index (on skeleton entries and bones) |
| [`0x0042F880`](../Graphics/character-render-records.md) (on character render records) | calls | [`0x002ED570`](../Graphics/skeleton-entries-and-bones.md) Resource table: resolve entry by index (on skeleton entries and bones)<br>[`0x004780B0`](../Graphics/animation-playback.md) (on animation playback) |
| [`0x0046E640`](../Graphics/animation-playback.md) (on animation playback) | calls | [`0x002ED570`](../Graphics/skeleton-entries-and-bones.md) Resource table: resolve entry by index (on skeleton entries and bones) |

**Characters and objects** (explained on [actor record](../Characters-And-Objects/actor-record.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002E8FD0`](../Scripts-And-Script-Commands/party-during-scenes.md) Actor: refresh presentation visibility (on party during scenes) | is called by | [`0x00265B60`](../Characters-And-Objects/actor-record.md) (on actor record)<br>[`0x002E35B0`](../Menus-And-HUD/clan-primer.md) (on clan primer) |
| [`0x0042F250`](../Menus-And-HUD/clan-primer.md) (on clan primer) | is called by | [`0x002E35B0`](../Menus-And-HUD/clan-primer.md) (on clan primer) |

</details>
