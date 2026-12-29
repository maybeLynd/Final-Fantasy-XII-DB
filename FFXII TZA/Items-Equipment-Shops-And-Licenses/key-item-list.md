[Home](../../README.md) / [Items, equipment, shops and licenses](README.md) / Key item list

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Key item list: every key item id with its name, sort order, icon and description | reference | Items, equipment, shops and licenses | Items and inventory | All 512 key-item ids of the shipped battle_pack.bin, decoded from the three tables the key-item class reads (m_daiji_data, g_daiji_data and q_daiji_data): the id, the table and row, the name, the sort order, the icon frame, the description text and a one-line explanation; 183 ids are named key items and 329 are Reserve rows. | 0x02EBF090, 0x02EBF088, 0x02EBF080, 0x02EBF078, 0x0031C5D0, 0x0031D1B6, 0x0031D218, 0x0031D26B, 0x0031D631, 0x0031D63E |

## What it lists

[`key-item-list.tsv`](key-item-list.tsv) holds one line for each of the 512 key-item ids `0x8000`-`0x81FF`, inventory class 13
([Item and ability ids](../Engine-Core/item-and-ability-ids.md)). The class-13 arm of `0x0031C5D0` splits
the range over three tables of 10-byte rows:

| Ids | Table | Entry | Slot | Rows | Named | Icon frame |
|---|---|---|---|---:|---:|---|
| `0x8000`-`0x803F` | m_daiji_data | `+0x88` | `0x02EBF090` | 64 | 47 | 112, and 0 on 16 Reserve rows |
| `0x8040`-`0x805F` | g_daiji_data | `+0x8C` | `0x02EBF088` | 32 | 27 | 113, and 0 on 4 Reserve rows |
| `0x8060`-`0x81FF` | q_daiji_data | `+0x90` | `0x02EBF080` | 416 | 109 | 114, and 49-53 on five rows; 0 on 307 Reserve rows |

The fourth sub-table the class counts, s_daiji_data (entry `+0x94`, `0x02EBF078`), has no rows. The other 329 rows are
named Reserve. The five q_daiji rows with their own icon frame are Dawn Shard, Manufacted Nethicite, Sword of Kings,
Treaty-Blade and Goddess's Magicite. The bounds the validator applies to each of these ranges, and where each one is
compiled in, are on [Item and ability ids](../Engine-Core/item-and-ability-ids.md) ("The thirty-two-class
validator").

### Where the values come from

Each line is read from one of the three `st2e` tables, and each row is decoded as the arm does. The m_daiji arm is quoted below; the g_daiji arm¹ and
the q_daiji arm (`0x0031D488`-`0x0031D61B`, base `0x8060` at `0x0031D622`) read the same offsets.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031D2C5`-`0x0031D460` |

</details>

| Offset | Type | Field | Meaning |
|---|---|---|---|
| `+0x00` | `u8[2]` | b00 | read and written by no function, so nothing fixes its width: the three table pointers `0x02EBF090`, `0x02EBF088` and `0x02EBF080` are loaded only by `0x0031C5D0`, whose arms read `+0x02`-`+0x09`, by the validator `0x00322C50`, which reads each table's count (`0x00322E3B`-`0x00322E65`), and by the loader `0x00236C30`, which fills each table whole through `0x003845F0` (`0x00236E8C`-`0x00236ECE`) |
| `+0x02` | `u16` | sortOrder | query record `+0x30` (`0x0031D631`-`0x0031D635`), the key Auto-sort `0x002CFFE0` orders by ([Dialogs](../Menus-And-HUD/dialogs.md)) |
| `+0x04` | `u8` | iconFrame | query record `+0x2C` (`0x0031D26B`-`0x0031D26F`) |
| `+0x05` | `u8` | | 0 on every row |
| `+0x06` | `u16` | textId | the description, through `0x002F9860` into query record `+0x10` (`0x0031D218`-`0x0031D221`) |
| `+0x08` | `u16` | nameWord | the name (`0x0031D1B6`) |

The arm sets the record's price `+0x28` to -1 for every key item¹. Every one-byte text code goes through
the glyph table of the shipped `us` font `font00.dat` ([Fonts](../Menus-And-HUD/fonts.md)). The 47 named m_daiji rows, the
27 named g_daiji rows and q_daiji rows 13-15 ("Available", "Accepted" and "Complete!") have empty description texts:
rows 0-95 of the shipped `listhelp_daijinamono.bin` are empty.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0031D63E` |

</details>

### Properties of the shipped rows

- The tables' headers give 64, 32 and 416 rows of 10 bytes and s_daiji_data 0, one TSV line per row.
- Byte `+0x05` is 0 on every row.
- Example rows: id `0x8000` is row 0 of m_daiji_data, Rabanastre, icon frame 112, text 20000; id
  `0x8060` is row 0 of q_daiji_data, sort order 73, icon frame 114, text 20096, "This small bottle contains a
  message: ...".

### Where each key item comes from

`sources` joins tables already in the database by id, and reads the scripts where a table stops short. It holds one part per kind of source, the parts separated by `;`:

- `bazaar:` each bazaar good that gives it, with the good's id ([`bazaar.tsv`](bazaar.tsv)).
- `scene gift (urn):`, `scene gift (talk):`, `scene gift (touch):`, `scene gift (map event):` and `scene gift (event scene):` each map (region) and script whose script gives it, with the reward package when the gift is one ([Scene rewards](../Story-Events-And-Hunts/scene-rewards.md), [Reward package list](../Rewards-EXP-Gil-And-Loot/reward-package-list.md)). The label says how the gift is handed over:
  - urn: the giving actor keeps a treasure flag (`settreasureflag`, `istreasureflag`), so it gives once;
  - talk: the gift comes from the actor's talk slot (slot 2, or a function `sysReqchg` puts in slot 2), or from a function that only such a function requests;
  - touch: the same for the touch slots 3 and 4;
  - map event: the gift comes from a function the map's script runs by itself (`main`, `init` or a function they request);
  - event scene: the gift is in an event script, named by the maps whose scripts play it.
- `gift in a script no field loads (no zone-script entry and no path in the executable):` the script, the actor and the functions of each such gift ([Scene rewards](../Story-Events-And-Hunts/scene-rewards.md), "Where a script is"):
  - the zone script `mic_b07` ships in the archive, and its gate crystal actor `system_crystal_actor` gives 25 teleport destinations in 26 gifts, Rabanastre (`0x8040`) in both `init` and talk and the other 24 in talk;
  - no entry of the zone-script array names `mic_b07` and the executable holds no path to it, so no field loads it;
  - the developer scripts `evt_t*` are not scene-rewards rows ("Scope" there) and are not joined.
- `seller:` the map (region) and script of each map seller who sells it, with the price ([Price list](../Rewards-EXP-Gil-And-Loot/price-list.md)). The seller's talk keeps the maps and their prices in two lists, offers the maps the player does not hold, takes the price and gives the chosen map; [Scene rewards](../Story-Events-And-Hunts/scene-rewards.md) lists that gift with its item chosen at run time.
- `first join:` the members whose first join adds it, with the count when it is above 1 ([Party table](../Party/party-table.md)).
- `rare game:` for the 31 trophies, the rare game whose map gives it:
  - the map's script places the rare game with its own battle actor (`FH_` in the actor's name) and gives the trophy in `hunt_kansi.main`, which closes the boss gauge, gives it and removes the foes of the group ([Cerobi Steppe scripts](../Story-Events-And-Hunts/cerobi-steppe-scripts.md));
  - the rare game is the one monster those actors place whose Clan Primer Bestiary entry is under Rare Game ([Bestiary](../Enemy-Spawning/bestiary.md), [Clan Primer entries](../Menus-And-HUD/clan-primer-entries.md)).

Every part names every source. A cell that would be longer than 1,000 characters moves its longest parts, longest first, to [`item-sources.tsv`](item-sources.tsv) until it fits, and gives for each moved part its label, its count and the table, as `drop (28): in item-sources.tsv` for the Potion.

That table has one line per entry: `id` and `name` of the row, `part` (the label, or `used_for` and the label for a key item's use) and `entry`. A treasure chest part counts chests, and one entry can hold several. `-` means that none of these tables names a source. No treasure chest gives a key item: the chest records' item words name items, equipment, loot, magicks and technicks ([Treasure chests](../World-Areas-And-Travel/treasure-chests.md)).

Three key items have no source, and their `sources` cells say so with `no source:`: the map Bahamut (`0x8025`) and the teleport destinations Zertinan Caverns (`0x804D`) and The Feywood (`0x804F`). No map seller's list, bazaar good, treasure chest, reward package, first join or scenario set holds their ids, and no give call of any `us` script names them, the developer scripts included.

### Rows that are not items

`kind` tells the key items from the other named rows:

- `map`: a named row of m_daiji_data, ids `0x8000`-`0x803F`: the area maps, with five Candles among them (Garamsythe, Barheim, Lhusu, Henne and Feywood).
- `teleport destination`: a named row of g_daiji_data, ids `0x8040`-`0x805F`: the key item a gate crystal gives and its teleport list names ([Shared zone-script actors](../Story-Events-And-Hunts/shared-zone-script-actors.md)). Zertinan Caverns and The Feywood are in the table and are the key items of the World Map's areas of those names, but none of the zone and event scripts gives them.
- `status word`: q_daiji rows 13-15, "Available", "Accepted" and "Complete!".
- `key item`: every other named row, and `Reserve` for the Reserve rows.

### What each key item is for

`used_for` lists what takes, tests or reads each key item, one part per kind of use, the parts separated by `;`:

- `map screens:` for an area map, the area whose points and locations the map screens show once the map is owned. `menumap_area.bin` lists one map key item per persistence group, and `0x002543F0` answers whether it is owned ([Map screens](../Menus-And-HUD/map-screens.md), "What is shown"; [Menu map files](../Game-Files-And-Data-Tables/menu-map-files.md)).
- `location map:` for the five Candles, the zones of their dungeon that the location map shows while the Candle is
  held, or once visited: `menumap_location.bin` gives each such zone the Candle as its gate, and `0x003C18A0` passes a
  key-item gate for an owned item and for the current or a visited area¹ ([Menu map
  files](../Game-Files-And-Data-Tables/menu-map-files.md), "lmap").
- `World Map:` for a teleport destination, the World Map area whose key item it is: `0x003BD480` marks the area owned
  while the item is held, and in the map's screen mode 4 `0x003C08B0` shows the area then², and without the
  item only when it is the current area or one of its persistence groups passes the group test `0x003C0D70` ( [Menu map
  files](../Game-Files-And-Data-Tables/menu-map-files.md), "wmap").
- `taken:` each map (region) and script whose script takes it from the player (`subitem`, [Scene rewards](../Story-Events-And-Hunts/scene-rewards.md)).
- `trophy trade:` for the 30 trophies, the three hunters at the Hunters' Camp who take them, and whose counts open the Outfitters' sales ([Equipment list](equipment-list.md), "Where each piece of equipment comes from").
- `tested:` each map (region) and script whose script tests whether the player holds it (`haveitem`, with the id written in the script or stored in a variable by the same function), and what the test decides:
  - that is what the block the test controls does, or the blocks of the conditions that read the stored result;
  - the outcomes named are a map jump, an event scene, taking an item, a gift, a quest step, story progress, a party member, gil, a map exit, the map's passable floors and walls, whether an actor is shown, whether an actor answers the player, and dialogue;
  - "other script steps" means the block does none of these;
  - the map sellers' and trophy hunters' tests of their own lists are left out, since they are the sale and the trade.
- `named in messages:` each map (region) and script whose script puts the item's name into a message (`setmesmacro` with the id written in the script).
- `teleport:` for a teleport destination, the number of map scripts whose gate crystal tests it to build its teleport list ([Shared zone-script actors](../Story-Events-And-Hunts/shared-zone-script-actors.md)).
- `monograph:` for a monograph or the Canopic Jar, the monsters whose monograph slot needs it, each name once, then the definitions no map script places with their area and row ([Bestiary](../Enemy-Spawning/bestiary.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003C18F7`-`0x003C1915` |
| ² | `0x003C0BE0` |

</details>

Every `used_for` part names every use; a long cell moves its longest parts to [`item-sources.tsv`](item-sources.tsv)
as `sources` does. A key item with none of these parts gets the number of zone and event scripts read here and what
none of them does with it: they give Writ of Transit, Rusted Scrap of Armor, Treaty-Blade and Dusty Letter, and none
of them takes, tests or names these four; none of them gives, takes, tests or names the Time-worn Necklace. The status
words read `not an item: a status word`, and the Reserve rows `-`.

The `test_opens` column says what each `tested:` site does for the player: for example the Clan Primer lets the player into The Clan Hall, the Lab Access Card works the lifts and doors of Draklor Laboratory, and Lente's Tear opens the way in Golmore Jungle.

Past the scripts read here, for those five ids: no instruction of the executable holds one as an immediate, no table
of its data sections or of the map and quest menu files holds one, and of the developer scripts `evt_t*`, which the
scene-rewards table leaves out, only `evt_t0505` holds one: it gives the Writ.

## Columns

| Column | Meaning |
|---|---|
| `id` | the key-item id |
| `table`, `row` | the table that holds it and the row in that table |
| `name` | the shipped name |
| `sort_order`, `icon_frame` | `+0x02`, `+0x04` |
| `b00` | `+0x00` |
| `text_id`, `description` | `+0x06` and its shipped text |
| `explanation` | the table it comes from, and whether its description is empty; "a Reserve row" for the others |
| `kind` | map, teleport destination, status word, key item or Reserve ("Rows that are not items" above) |
| `sources` | where the key item is obtained, one part per kind of source, with how a scene gift is handed over, the map sellers and each trophy's rare game ("Where each key item comes from" above), or for a part moved to [`item-sources.tsv`](item-sources.tsv) its count; `no source:` and the sources that do not hold it for the three key items no source gives; `-` for a row with no source |
| `used_for` | what takes, tests or reads the key item, one part per kind of use ("What each key item is for" above), or for a part moved to [`item-sources.tsv`](item-sources.tsv) its count; when no script uses it, the number of zone and event scripts and what none of them does with it |
| `test_opens` | for each of the 43 key items with a `tested:` part, what each test does in the game: the door, map jump, scene step, trade, gift, quest step or talk it controls, with the map (region) and script; `-` for the others |

## Related

- [Item and ability ids: the sixteen-bit id space, the fifteen inventory classes, the thirty-two-class validator and the query record](../Engine-Core/item-and-ability-ids.md)
- [Loot list: every loot id with its name, price, sell price, sort order and description](loot-list.md)
- [Item list: every item with its name, price, sort order, icon, the action it runs and its texts](item-list.md)
- [Treasure chests: where each chest stands, whether it appears and comes back, and what it holds with the odds of each content](../World-Areas-And-Travel/treasure-chests.md)

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 16 calls with 7 other topics</summary>

**Steam and achievements** (explained on [gil](../Rewards-EXP-Gil-And-Loot/gil.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00309EC0`](../Menus-And-HUD/map-screens.md) (on map screens) | is called by | [`0x00315E90`](../Steam-And-Achievements/achievements.md) (on achievements) |

**Graphics** (explained on [battle units](../Characters-And-Objects/battle-units.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00300E40`](equipping-an-item.md) Battle unit: teardown and despawn (on equipping an item) | calls | [`0x003125E0`](../Scripts-And-Script-Commands/party-during-scenes.md) Battle unit: compute presentation suppression mask (on party during scenes) |

**Scripts and script commands** (explained on [actor model rebuild](../Characters-And-Objects/actor-model-rebuild.md), [force fight mode](../Engine-Core/force-fight-mode.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0023A3B0`](item-list.md) (on item list) | is called by | [`0x00510160`](item-list.md) (on item list) |
| [`0x00510160`](item-list.md) (on item list) | calls | [`0x00267E10`](../Story-Events-And-Hunts/opening-setup-scripts.md) (on opening setup scripts)<br>[`0x0037CF50`](../Characters-And-Objects/actor-model-rebuild.md) (on actor model rebuild) |

**Enemy spawning** (explained on [battle units](../Characters-And-Objects/battle-units.md), [battle unit construction](../Characters-And-Objects/battle-unit-construction.md), [actor model rebuild](../Characters-And-Objects/actor-model-rebuild.md), [enemy respawning](../Enemy-Spawning/enemy-respawning.md), [frame update order](../Engine-Core/frame-update-order.md), [boss fights](../Battle-Actions/boss-fights.md))

Each row is a function this page names (left), whether it calls the functions on the right or is called by them, and those functions from this topic. Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0023A3B0`](item-list.md) (on item list) | calls | [`0x002355A0`](../Enemy-Spawning/enemy-spawning.md) Spawn: prepare random candidate for current entry (on enemy spawning) |
| [`0x0023A570`](../Characters-And-Objects/battle-unit-construction.md) Battle unit: apply unit definition (on battle unit construction) | calls | [`0x00236100`](../Enemy-Spawning/spawn-record-fields.md) (on spawn record fields) |
| [`0x0023A570`](../Characters-And-Objects/battle-unit-construction.md) Battle unit: apply unit definition (on battle unit construction) | is called by | [`0x0023A3B0`](item-list.md) (on item list) |
| [`0x00300E40`](equipping-an-item.md) Battle unit: teardown and despawn (on equipping an item) | calls | [`0x00237080`](../Enemy-Spawning/spawn-record-fields.md) Spawn entry: clear selection transient state for teardown (on spawn record fields) |
| [`0x00300E40`](equipping-an-item.md) Battle unit: teardown and despawn (on equipping an item) | is called by | [`0x00234880`](../Battle-Actions/boss-fights.md) Spawn group: teardown all grouped spawn units (on boss fights)<br>[`0x00234990`](../Enemy-Spawning/enemy-respawning.md) Spawn group: teardown units by group mask (on enemy respawning)<br>[`0x002350C0`](../Enemy-Spawning/enemy-spawning.md) Spawn lifecycle: check and retire by native range (on enemy spawning)<br>[`0x00237690`](../Battle-Actions/boss-fights.md) Spawn group: teardown all ungrouped spawn units (on boss fights) |
| [`0x00510160`](item-list.md) (on item list) | calls | [`0x0023A3B0`](item-list.md) (on item list) |

**Story, events and hunts** (explained on [identifier spaces](../Engine-Core/identifier-spaces.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003BD480`](../Game-Files-And-Data-Tables/menu-map-files.md) (on menu map files) | calls | [`0x0032A8A0`](../World-Areas-And-Travel/zone-asset-list.md) Persistent flag: query primary or authored threshold gate (on zone asset list) |
| [`0x003C18A0`](../Menus-And-HUD/map-screens.md) (on map screens) | calls | [`0x0032A8A0`](../World-Areas-And-Travel/zone-asset-list.md) Persistent flag: query primary or authored threshold gate (on zone asset list) |

</details>
