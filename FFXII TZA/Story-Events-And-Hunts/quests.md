[Home](../../README.md) / [Story, events and hunts](README.md) / Quests

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Quests: the ordered and cleared state each quest keeps in the save, its progress byte and word, the verbs that change them, and the bug that clears the wrong ordered bit | system | Story, events and hunts | Quests and hunts | How a quest is tracked: the save payload's ordered bits, cleared bits and clear total, the scenario flag and contract word each of 256 quests has, the field id recorded when a quest is ordered, the OK bit, the script verbs that read and write each, the clear verb that clears another quest's ordered bit, and the clan rank count that reads the cleared bits. | 0x0046B3F0, 0x0046B290, 0x0046B490, 0x0046B350, 0x0046B380, 0x0046B240, 0x0046B1A0 |

## What the player sees

- Taking on a hunt marks it as ordered; finishing it marks it as cleared and adds one to the total of quests cleared.
  Few other quests use these marks.
- Each quest also keeps a small progress value and a word that records the field where it was ordered.
- Finishing a quest numbered above 7 also unmarks one of the first eight quests (finishing quest 13 unmarks quest
  5), through a slip in how the game finds the bit. On its own that would leave the finished quest marked as
  ordered, but every shipped script that finishes a quest unmarks it first ([the quests](#the-quests)).

A quest's state is a few bits and numbers in the save. The zone scripts write them with the quest verbs, and the quest
menu, the Clan Primer's hunt pages and the clan rank read the same bits back.

## How it works

### Where quest state lives

Every quest field is in the save payload, the bytes from `SaveImage_GetPersistentPayloadBase` (`0x002EF2B0`,
[Save data](../Saving-Loading-And-Settings/save-data-fields.md)). A quest is a number *q* from 0 to 255:

| Payload offset | Field | Size |
|---|---|---|
| `+0x1000` | ordered bits, bit *q* | 32 bytes |
| `+0x1020` | cleared bits, bit *q* | 32 bytes |
| `+0x1040` | how often a quest was set cleared, counted up to `0xFFFF`; setting one already cleared counts again, and undoing one takes nothing off (`0x0046B2BF`-`0x0046B2DA`) | `u32` |
| `+0x1064 + q` | scenario flag | 256 bytes |
| `+0x1164 + 2q` | contract word; set to the field id each time the quest's ordered bit goes from clear to set | 256 words |
| `+0x1364` | OK bits, bit *q* | 32 bytes |

The quest fields occupy `+0x1000`-`+0x1043` and `+0x1064`-`+0x1383`; the 32 bytes between them hold other save data,
and the story flag banks begin at `+0x1384`.

### The verbs

| Verb | Handler | Body | Effect |
|---|---|---|---|
| `0x1D1` `setquestorder(q, v)` | `0x0033FF80` | `0x0046B3F0` | with *v*, sets ordered bit *q* and writes the current field id to the contract word (`0x0046B436`-`0x0046B44E`); an already ordered quest is left as it is (`0x0046B42D`-`0x0046B434`); without *v*, clears the bit (`0x0046B466`-`0x0046B470`) |
| `0x1CF` `isquestorder(q)` | `0x0033F6E0` | `0x0046B240` | ordered bit *q* |
| `0x1D3` `getquestorder` | `0x00340690` | `0x0046B0F0` | the number of ordered bits set, over the 32 bytes (`0x0046B105`-`0x0046B163`) |
| `0x1D2` `setquestclear(q, v)` | `0x00340300` | `0x0046B290` | with *v*: total + 1 below `0xFFFF`, cleared bit *q* set, and an ordered bit cleared, below (`0x0046B2C4`-`0x0046B316`); without, cleared bit *q* cleared (`0x0046B32D`-`0x0046B33C`) |
| `0x1D0` `isquestclear(q)` | `0x0033FAA0` | `0x0046B1A0` | cleared bit *q* |
| `0x1D4` `getquestclear` | `0x00340C50` | `0x0046B020` | the number of cleared bits set |
| `0x1D5` `getquestcleartotal` | `0x00341050` | `0x0046B0B0` | the total |
| `0x2B3` `setquestscenarioflag(q, v)` | `0x00351140` | `0x0046B490` | the scenario flag = *v*; the handler keeps *q* and *v* between 0 and 255 (`0x00351155`-`0x0035117B`) |
| `0x2B4` `getquestscenarioflag(q)` | `0x00351F90` | `0x0046B180` | the scenario flag |
| `0x2B5` `setquestcontract(q, v)` | `0x00351560` | `0x0046B350` | the contract word = *v* (`0x0046B364`); the handler keeps *q* between 0 and 255 (`0x0035157F`-`0x0035158E`) |
| `0x2B6` `getquestcontract(q)` | `0x00351C40` | `0x0046B0D0` | the contract word |
| `0x2BC` `setquestok(q, v)` | `0x00353B20` | `0x0046B380` | OK bit *q* set or cleared (`0x0046B3B5`, `0x0046B3D1`) |
| `0x2BD` `isquestok(q)` | `0x00353E80` | `0x0046B1F0` | OK bit *q* |

Two dispatchers reach the same bodies outside the verbs. `0x00329E60(kind, unit, q, v)` reaches the `setquestorder` body
for kind 4 and the `setquestclear` body for kind 5¹; the action effect applier `0x00312170`² and `0x002FE660`³ call it. Its reader twin `0x00321190(kind, unit, q, out)` answers ordered,
cleared, scenario flag and contract word for kinds 4-7⁴; `0x00301AD0`, `0x002FAD40`, `0x002FE660` and
`0x00312170` call it. The developer verb `0x206C` `debug_clearquestall` does nothing: its handler `0x0017E7D0` returns at
once.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00329EC9`, `0x00329EE0` |
| ² | `0x0031225E` |
| ³ | `0x002FE74E` |
| ⁴ | `0x003211FC`-`0x00321232` |

</details>

`0x00329E60` jumps through the ten-entry table at `0x00329F40` for kinds 1-10¹ and returns 0 for
every kind in 1-10 but 6 and 7. Kinds 1, 2 and 3 pass the low word of `v` to `0x0026ADC0(q, v)`, `0x0026AD10(q, v)` and
`0x0026ABA0(q, v)`²; kinds 4, 5 and 8 pass `v != 0` to the `setquestorder` body
`0x0046B3F0(q, set)`, the `setquestclear` body `0x0046B290(q, set)` and the story-flag thunk `0x0032ABE0(q, set)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00329E64`-`0x00329E83` |
| ² | `0x00329E85`-`0x00329EBD` |
| ³ | `0x00329EBE`-`0x00329F02` |

</details>

Kind 9 stores the low word of `v` in word *q* of the sixteen at `0x0208D334` only for a *q* of 0-15, unsigned¹, and kind 10 stores `v` in the unit's dword `+0xB90` only for a unit that is not null and a
*q* of 0²; both return 0 also when they write nothing³. Kinds 6 and 7,
and any kind outside 1-10, write nothing and return -1⁴. The registers are listed on [Enemy
order sets](../Enemy-AI-And-Gambits/enemy-order-sets.md#the-registers).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00329F03`-`0x00329F1B` |
| ² | `0x00329F1C`-`0x00329F29` |
| ³ | `0x00329F31`-`0x00329F37` |
| ⁴ | `0x00329F38`-`0x00329F3F` |

</details>

None of the 1,114 decoded `us` listings calls `setquestcontract` or `getquestcontract` ([verb
table](../Scripts-And-Script-Commands/verb-table.md)). With those scripts a contract word is written only when
`setquestorder` or kind 4 of `0x00329E60` sets a clear ordered bit (the verbs table above); a negative field id is
stored as 0¹, and the word of a quest never ordered is not written.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00314903` |

</details>

### The wrong ordered bit

When `setquestclear` sets a cleared bit it also means to clear the quest's ordered bit, but it computes the byte
and bit again from the bit position, `q % 8`, instead of from *q*¹. The byte is therefore
always the first, and the bit value `1 << (q % 8)`: clearing quest 13 clears the ordered bit of quest 5, and the
verb leaves the quest's own bit as it was. Only quests 0-7 have their own ordered bit cleared by the verb. The
same happens when a clear arrives through `0x00329E60` kind 5.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0046B2EF`-`0x0046B316` |

</details>

The shipped scripts clear the quest's own bit themselves, one line before the clear, with
`setquestorder(q, 0)` ([the quests](#the-quests)).

### Who else reads it

The quest list of the `menuhandbook` object, bound at `0x022C2550`, gives a minimum scenario flag per quest:

- The clan rank counts the list's quests that are ordered or cleared and whose scenario flag reaches the minimum
  (`0x00316480`, `0x00316520`-`0x0031654D`; [Shops](../Items-Equipment-Shops-And-Licenses/shops.md) has the rank table).
- `0x00315DC0(q)` answers false for q = -1¹ and true for a cleared quest², else, for a quest in the list, whether its scenario
  flag reaches the minimum³. A quest the list does not hold, or an empty list, answers
  false⁴; only a missing list answers true⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00315DC8`-`0x00315DCD` |
| ² | `0x00315DD5` |
| ³ | `0x00315DE9`-`0x00315E6D` |
| ⁴ | `0x00315E27`-`0x00315E45` |
| ⁵ | `0x00315DF5`-`0x00315E10`, `0x00315E75` |

</details>

- The first row of the list with the quest's number decides; a later row with the same number is never read.

Besides these, the menu's quest readers¹ and the Clan Primer's hunt panes (`0x00577C30`, `0x005781A0`,
`0x00578310`, `0x00578450`, `0x005789D0`; [Clan Primer](../Menus-And-HUD/clan-primer.md), [Quest menu
files](../Game-Files-And-Data-Tables/quest-menu-files.md)) read the quest's bits or its scenario flag; `0x0037EB90`,
`0x0037EC70`, `0x0037EE10`, `0x0037EF70` and `0x00380170` read only the flag².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0037E780`, `0x0037EAA0`, `0x0037EB90`, `0x0037EC70`, `0x0037EE10`, `0x0037EF70`, `0x0037F060`, `0x00380170`, `0x003BC260`, `0x003C0A00`, `0x003F4C30` |
| ² | `0x0046B180` |

</details>

### The quests

[quest-list.tsv](quest-list.tsv) has 36 rows: one for each of the 18 quest ids outside the hunts that a shipping
script sets, 0, 3, 4, 5, 6, 8, 10, 11, 12, 13, 15, 18, 52, 53, 57, 58, 59 and 71, and one for each of 18 side quests
with no quest id of their own. The 45 hunts, quests 128 to 172, are in
[hunts.tsv](hunts.tsv).

These counts cover the 1,114 us listings that decode, 769 zone and 345 event scripts;
`evt_t0020.ebp` has no `EBP2` header and no listing. The developer scripts `evt_t0090` (`デバッグ監督`, the debug
director), `evt_t0500` (`イベントデバッグメニュー`, the event debug menu) and `evt_t0505` are left out of the rows, cells and counts.

Twelve are story chapters, the ids `menuquest.dat` puts in group 0 (records 0 to 18).
No script of the nine languages writes or reads the seven other group 0 ids, 14, 16, 17 and 19 to 22, or the two
ids of group 2, 50 and 51, whose records have no text.

Five scripts pass a quest verb its id in a variable, the same in each language: `rbn_a14` stores 167 or 170
(:2614, :2634), `rbn_a19` 53 (:5299) and `slm_a0380` 3 (:90), and no step of `rbn_a18` or `bhm_a04` stores theirs.
`rbn_a14` also tests the ids 160 to 171 one after another in two loops (:260-:262, :3412-:3414).

The chapters' scenario flag steps along the story beside the story counter, and their
`questtitle.bin` rows are empty in `us`. Six are quests that `menuquest.dat` does not list: July's soldier at Nalbina
(52), Rimzat's windvane (53), the Nabudis medallions of Ma'kleou (57), Roh'kenmou (58) and Roh'kenmu (59), and the
Hunt Club (71).

The eighteen side quests have `-` for a quest id: the Craftsmoogles' windmills of the Cerobi Steppe, the Dragon Scale,
the bottles and their messages, the Feather of the Flock and the escaped cockatrices, the Cactoid Compact, the Ring of
the Toad, the Errmonea Leaf, the sick traveler and the Barheim Key, the cactoids of the Nebra, the Soul Ward Key,
Pilika's diary, Ann's letter, Ktjn's choice, the wandering viera and her two admirers, the Imperial soldier's
Potion, the Jaya Stick, Jovy's strength and Ada's Empty Bottles.

They keep their state in key items and in bytes of the script globals; the cockatrices and the Ring of the Toad also
step along the scenario flag of hunt quests 160 and 138 after those hunts. The sick traveler and Pilika's diary begin
once hunt quests 130 and 161 are cleared, and the cactoids of the Nebra once Dantro's wife has the cactus flower.

The last six give a reward and keep their whole state in script bytes: Ktjn's four answers settle her in one of
five places, each with its own gift; the viera's choice between two admirers decides who hands over the Loxley Bow;
the Imperial on the Sunlit Path leaves two Prince's Kisses for a Potion; the Jaya Stick carried to Supinelu changes
Jahara's parting gift; Jovy thanks the party once the five Nalbina hunts are rewarded; and Ada gives an Electrum
for 99 Empty Bottles.

Few quests use the ordered and cleared bits. `setquestorder(q, 1)` with a literal id runs for 6, 18 and 53, and
`setquestclear(q, 1)` for 0, 4, 12, 18, 53, 57 and 58, each one line after `setquestorder(q, 0)`, which clears the
quest's own ordered bit; for 12, 18, 53, 57 and 58 the clear itself misses it (The wrong ordered bit, above). The
clears of 4, 12 and 18 and the order of 18 sit in the quest-clear and quest-accept screen functions
(`クエストクリア画面`, `クエスト受諾画面`) that no `us` listing requests by name.

The `quest_director` actor of `rbn_a18`, `rbn_a19`, `bhm_a04` and the scene `slm_a0380` orders, accepts and clears
the quest whose id a script variable holds; the variable is set to 53 in `rbn_a19` (line 5299) and 3 in `slm_a0380`
(line 90). No `us` listing requests a `quest_director` function: the name occurs only at the four actor headers.
The variable id of `rbn_a14`'s hunt clear is 167 or 170 (lines 2614, 2634), both hunts.

| Column | Meaning |
|---|---|
| `quest` | the quest id, or `-` for a side quest without one |
| `kind` | story chapter, with its `menuquest.dat` record, quest, or side quest (script bytes) |
| `what_it_is` | the quest in game terms, from its dialogue and scenes |
| `giver` | the character who asks, by the name the game shows |
| `place` | the fields where its steps are written, by zone name |
| `ordered_by`, `cleared_by` | the script, actor, function and line of the order and clear calls, or where the first and last steps are written |
| `condition` | what the scripts test before the order or the first step |
| `steps` | each scenario-byte value, what it marks, and where it is written; for a side quest, each step and the bytes it writes |
| `reward` | the items the clearing code gives or takes, with [scene-rewards.tsv](scene-rewards.tsv) |
| `menu_title` | the `questtitle.bin` row of its `menuquest.dat` text id |

## Modding notes

- Clearing a quest from a script also unmarks quest `q % 8` as ordered; `setquestclear` does not clear the
  ordered bit of a quest above 7.
- The field id written when a quest is ordered and the contract word are the same word, so a script that sets the
  contract replaces the recorded field.

## Related

- [Save data](../Saving-Loading-And-Settings/save-data-fields.md) - the payload the quest fields sit in.
- [Shops](../Items-Equipment-Shops-And-Licenses/shops.md) - the clan rank that counts quests.
- [Hunts](hunts.md) - the 45 hunts, quests 128 to 172.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 1 call with 1 other topic</summary>

**Enemy spawning** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0026ADC0`](quests.md) | is called by | [`0x00307030`](../Enemy-Spawning/enemy-respawning.md) (on enemy respawning) |

</details>
