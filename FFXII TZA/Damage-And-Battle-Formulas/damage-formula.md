[Home](../../README.md) / [Damage and battle formulas](README.md) / Damage formula

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Damage formula: how an attack or a magick is resolved, from the hit, evade, block and parry rolls to the final number | system | Damage and battle formulas | Damage and formulas | The resolver every action, status tick and effect goes through: the scratch values it resets, the context of merged statuses and effects the slots read, the first list that rolls hit, knockback, combo, evade, block and parry when the action executes, and the committed list that builds attack, defence and scale, applies statuses, augments, criticals and elements, and finishes the HP number, with the order a weapon attack and a magick run their slots in. | 0x00385F60, 0x00385680, 0x003847C0, 0x003849B0, 0x003848E0, 0x003896B0, 0x0038B950, 0x0038B010, 0x0038D280, 0x0038F890, 0x00384E50, 0x00385E50, 0x00389040, 0x0038E870, 0x0038E8B0, 0x0038E8F0, 0x0038E920, 0x0038F970, 0x00390190 |

## What the player sees

An attack first has to land: the target may evade, block with a shield or parry with a weapon. Then its
damage is the attacker's attack minus the target's defence, times a scale built from level and stats,
with a little randomness.

- **Weapon attacks** scale with Strength, alone or with a second stat, for most weapon types, with Magick Power for
  maces, and with Attack Power alone for guns and measures ([Weapon formulas](weapon-formulas.md)); Berserk and
  Bravery raise them, Protect lowers them, and a sleeping target takes 50 % more.
- **Magicks** scale with Magick Power against Magick Resist; Faith raises them, Shell lowers them, and a
  sleeping target takes 50 % more.
- **Augments** such as Adrenaline (augment 10) add their own multipliers after the status multipliers, which include
  Oil's ×3 on fire damage; Float's miss on earth magicks is tested in the same step. The element stages come after
  these augments ([Elements](elements.md)), and Attack Boost and Double-Edged multiply the finished HP loss of a
  weapon attack.

Which steps an action runs is set by its recipe number, read from the action's row or, for recipe 0, from the equipped
weapon's row: one list of steps lands the hit, a second builds the number. Which of the evade chances a target can use
is read from two values in its model's `@FCP` block.

## How it works

### The resolver

`0x00385F60(action, source, target, result)` resolves one target¹. It first finds the
user's memo record (below) and stores the action id in `0x02AEDFD4`; for Shades of Black (`0x9F`) the id
is replaced by the record's word `+0x10`². Then:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00385F60`-`0x0038685D` |
| ² | `0x00385FE4`-`0x00385FF7` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It resets the scratch block with `0x003849B0` and the result record with `0x003848E0`. | `0x00386001`<br>`0x0038600F` |
| 2 | An action outside `0xF5`-`0x105` needs both a source and a target record. When the caller left bit `0x20` in result byte `+0`, an action without flag bit `0x800` resolves nothing. | `0x00386014`-`0x00386027`<br>`0x00386029`-`0x00386087` |
| 3 | An enemy-table target with KO, Stone or X-Zone gets result kind 6 at once. | `0x00386091`-`0x003860A7` |
| 4 | It builds the context with `0x003847C0`. | `0x003860D5` |
| 5 | It copies bits `0xE` of the memo record's byte `+0x12` into result `+0x18`, and goes on only when the result kind is 0 or 9, setting it to 0. | `0x003860DF`-`0x00386108`<br>`0x0038610B`-`0x0038612D` |
| 6 | It takes the recipe from the action row, or from the weapon for recipe 0. | `0x0038617E`-`0x00386210` |
| 7 | Against a target with KO, Stone or X-Zone, no slot runs (`0x02AEDFB8` = 1) unless the recipe is 1, 2, 3, 6, 34, 36 or 54, the mask `0x4000140000004E`. An Esper target at 0 HP is a miss. | `0x00386249`-`0x00386278`<br>`0x0038627E`-`0x003862A9` |
| 8 | A bit for the target in the memo record's `+0x08` makes result kind 10, a bit in `+0x04` kind 6, before any slot. | `0x003862B6`-`0x0038634B` |
| 9 | It calls each slot of the recipe's committed list, stopping when `0x02AEDFB8` is 1, and then `0x00390F20(source, target, &context)`. | `0x00386350`-`0x003863E6`<br>`0x003863F8` |
| 10 | It clears bit `0x1` of the memo record's `+0x12` and turns the scratch block into the result (below). | `0x00386402` |

The resolver answers 0 when it ends, and also at each early end: a missing source or target record, an action without
flag bit `0x800` under the caller's bit `0x20`, which it then clears¹, and the enemy-table target of step
3². In step 5 an action id of `0x21F` or more answers -3 after the kind is set to
0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00386082` |
| ² | `0x00386085`, `0x003860AB`, `0x00386853` |
| ³ | `0x00386123`-`0x00386133` |

</details>

In step 6 a recipe of `0x6D` or more answers -1, from the action row or from the weapon row¹. For recipe 0 a main-hand id `+0x50` that is not below `0x1000` plus the weapon table's count,
or a weapon row whose byte `+0x19` is 0, answers -2². The
three negative answers leave the result unfilled.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00386182`-`0x00386185`, `0x0038620D`-`0x00386212` |
| ² | `0x003861A7`-`0x003861B4`, `0x003861FD`-`0x00386207`, `0x00386242` |

</details>

A result kind other than 0 or 9 after step 5, and a stop dword `0x02AEDFB8` that is not 0 after step 7, skip steps 8 and
9 and `0x00390F20` and go straight to step 10¹. Step 8 is also skipped
without a source record or a memo record². A stop inside the list still runs `0x00390F20`³. The resolver keeps each unit it looks up through `0x0031B860` in the qword `0x02EBF188`: the
user's, for the memo record⁴, and the target's, for each bit test of step 8⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038611B`-`0x0038611D`, `0x003862AE`-`0x003862B0` |
| ² | `0x003862B6`-`0x003862C2` |
| ³ | `0x003863DE`-`0x003863F8` |
| ⁴ | `0x00385FC0` |
| ⁵ | `0x003862DD`, `0x00386321` |

</details>

### The scratch block

The slots pass their numbers to the resolver through one static block of `0xA8` bytes at `0x02AEDFB8`, laid out
under Layouts. `0x003849B0` resets it before each resolve and each first-list run¹²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00386001`, `0x0038585E` |
| ² | `0x003849B2`-`0x00384B03` |

</details>

- -1 (no value) goes into the Mist-charge words `0x02AEDFF8` and `0x02AEDFFC` and the HP, MP, stat, level and poach
  words `0x02AEE004`-`0x02AEE050`, except the steal bytes `0x02AEE04C`-`0x02AEE04E`;
- 0 goes into the flags, chances and bands `0x02AEDFB8`-`0x02AEDFD0` and `0x02AEDFD8`-`0x02AEDFF4`, the word `0x02AEE000`,
  the steal bytes and the scale, attack and defence `0x02AEE054`-`0x02AEE05C`;
- the action id `0x02AEDFD4` and the byte `0x02AEE04F` are left as they are.

### Turning the scratch block into the result

After the slots, the resolver fills the result record from the block (`0x00386406`-`0x00386819`;
[Action results](../Battle-Actions/action-results.md)):

| Step | What happens | Where in the code |
|---|---|---|
| 1 | A user with KO, Stone or X-Zone keeps none of its own changes: its HP, MP and level words count as -1. | `0x0038640B`-`0x0038643D` |
| 2 | The presence bits of result `+0x2C` are set from the words that are not -1. | `0x00386474`-`0x00386595` |
| 3 | Each loss and gain word that is -1 is then written back as 0, so after this step an absent value and a 0 look the same. | `0x0038659C`-`0x0038662A` |
| 4 | Each change is the gain minus the loss: target HP into `+0x24`, user HP into `+0x20`, target MP into `+0x2A` and user MP into `+0x28` (16 bits), Mist charges into `+0x1D` (8 bits). | `0x00386635`-`0x00386664` |
| 5 | A set-outright word that is not -1 replaces its change and sets its bit of `+0x2C`: target HP bit `0x8`, user HP bit `0x2`, target MP bit `0x10`, user MP bit `0x4`. | `0x00386669`-`0x003866BE` |
| 6 | `0x02AEDFBC` gives result kind 6 and `0x02AEDFC0` kind 10; the stat, level, steal and poach words are copied. | `0x003866C1`-`0x003866D7`<br>`0x0038679F`-`0x00386819` |

A set-outright word also clears one presence bit of `+0x2C`: target HP clears `0x40`, user HP `0x20`, target MP
`0x1000` and user MP `0x800`¹. With `0x02AEDFBC` and `0x02AEDFC0` both set
the kind is 10, the later store².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00386677`, `0x0038668B`, `0x003866A2`, `0x003866BA` |
| ² | `0x003866CA`, `0x003866D7` |

</details>

Result kind 10 then clears bit `0x1` of result `+0x18`, and kind 6 clears bits `0x1`, `0x4` and `0x8`¹. Next the resolver takes each set bit i of the result's dword `+0x54` and reads row i of the
table `[0x02EBF118]`. When at least one such row has bit `0x2000` in its word `+0x06` and no such row lacks it, it sets
bit `0x40000` of `+0x2C`². With a null table a set bit reads the word at address 6³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003866DB`-`0x003866EB` |
| ² | `0x003866EF`-`0x00386784` |
| ³ | `0x0038675A`-`0x0038675D` |

</details>

A `+0x2C` with bit `0x80` and without bit `0x200` gains bit `0x20000`¹. After the copies and
the knockback value, a result whose byte `+0` lacks bit `0x20` goes to `0x00385B10(target, result)`². Last the resolver clears bit `0x20` of `+0`, clears bits `0xF0` of `+0x140` and stores 1 in
the byte `+0x1C`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038678B`-`0x0038679C` |
| ² | `0x00386836`-`0x00386841` |
| ³ | `0x00386846`-`0x00386855` |

</details>

### The memo record

Each user has a 64-byte record that carries the first list's outcome to the committed resolve: for a party record
`0x0208D480 + type * 0x40`, otherwise `0x0208DE80 + unit[+0xEA9] * 0x40`¹. The target's index is
its unit's `+0xEA9`, or its type byte without a unit.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00385FA0`-`0x00385FDE` |

</details>

A first-list run that ends failed or immune sets the target's bit in the record's `+0x04` or `+0x08`¹, so the committed resolve gives that target kind 6 or 10 without running a slot, and 10 when both bits are
set²; the combo count lives in the high nibble of `+0x12` (slot 10).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00385A7F`, `0x00385AC0` |
| ² | `0x003862FE`-`0x00386342` |

</details>

Bit `0x1` of `+0x12` is the stored-preview flag. When the first list resolves the user's current target (its `+0x710`
target, or the `+0x6B9` slot when `+0x6B6` is set), it clears the record's first `0x14` bytes, keeping the word
`+0x10` and, with unit `+0x6B7` set, the high nibble of `+0x12`, and sets bit `0x1`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00385733`-`0x003857E1` |

</details>

The committed resolve clears it at its end¹, but not when an enemy target already has KO, Stone or X-Zone:
that gives kind 6 at once². The other early ends skip the clear too³. Numerology, Traveler and Dark Matter read the
bit ([Weapon formulas](weapon-formulas.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00386402` |
| ² | `0x00386091`-`0x003860AD` |
| ³ | `0x00386082`-`0x00386087`, `0x00386133`-`0x00386138`, `0x00386212`-`0x00386215`, `0x00386242`-`0x00386247` |

</details>

### The context

`0x003847C0` fills the context the slots read¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003847D4`-`0x003848BC` |

</details>

| Context offset | Holds |
|---|---|
| `+0x00` | the action id |
| `+0x02-0x03` | nothing: written only by the builder's qword clear (`0x003847D8`) and read by no instruction; nothing fixes their width |
| `+0x04` | the source's statuses (`+0x64 \| +0x3C`) |
| `+0x08` | the target's statuses |
| `+0x0C-0x0F` | nothing: written only by the builder's qword clear (`0x003847DE`) and read by no instruction; nothing fixes their width |
| `+0x10` | the result record |
| `+0x18` | the target unit's byte `+0x55`, or -1 without a unit |
| `+0x1A-0x29` | the source's 128 augment bits, from both layers `+0x68` and `+0x78` |

A null source record leaves `+0x04` and the augment bits 0, and a null target record leaves `+0x08` and `+0x18` 0,
not -1: both come from the builder's clears¹. For a target record
the builder keeps the unit `0x0031B860` finds in `0x02EBF188`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003847D8`-`0x003847F3`, `0x00384806`, `0x0038485D` |
| ² | `0x00384870` |

</details>

Without a target unit, Reverse (status 12) is removed from `+0x08` and augment 15 (Medicine Reverse) from the merged bits¹. When the result's bit `0x20` is set it also removes Reverse, Disease (16) and Reflect
(23) from `+0x08`, sets a `+0x18` of `0x0D` to 0, and removes augment 15 (Medicine Reverse)².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00384896`-`0x0038489D` |
| ² | `0x003848A1`-`0x003848B8` |

</details>

### The first list: landing the hit

A recipe's first list runs when the action executes, through `0x00385680` (slot call `0x003859FF`), which
`0x00303830` calls at `0x00303910` and `0x00303A00` at `0x00303AD7`. A weapon recipe's first list is
`5 6 7 8 9 10 22 33 34 41`:

| Slot | Function | Does |
|---:|---|---|
| `5` | `0x00388350` | knockback chance = weapon byte `+0x1B`, adjusted by a random share of both levels |
| `6` | `0x00388440` | rolls knockback against it, unless the target has augment 0 (Stability) |
| `7`, `8` | `0x00388490`, `0x003884F0` | the counter flag `0x02AEDFC4`: rolled against the target's Speed / 2, or Speed × 2 with augment 7 (Counter Boost), when it has augment 6 (Counter) and no Stop, Sleep or Disable |
| `9`, `10` | `0x00388550`, `0x00388660` | the combo chance and count ([Combos](../Battle-Actions/combos.md)) |
| `22` | `0x00388FB0` | loads the target's shield, weapon and innate evade (`+0x33`, `+0x32`, `+0x31`) and sets the hit chance to 100 |
| `33` | `0x00389310` | halves the hit for a Blind source, `0x02AEDFE0 = 0x02AEDFE0 / 2` signed (`0x00389318`-`0x00389323`); clears the bands for an Invisible source or a target under Stop, Sleep or Disable, and the innate band under Immobilize |
| `34` | `0x00389370` | adds 25 to the innate band (30 for a party-side target) under target augment 4 (Evasion Boost), adds augment 3 and the three Shield Block licenses' augments 88-90 to the block band, clears all three bands when the user has augment 2 (Accuracy Boost, the Cameo Belt's augment), and clears bands the target's equipment does not allow |
| `41` | `0x003896B0` | the outcome roll below |

The bands slot 34 keeps come from `0x00384E50(target)`, which reads the integers `0x2902032B` and
`0x6003082D` of the target's model `@FCP` block through `0x004FE2F0`¹. It gets
the block from `0x002E7FD0(actor)`: 0 for a null actor, a null `[actor+0xC0]` or an id of -1 there,
otherwise `0x002EDBD0(id)` for the character record that id names².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00384EBC`-`0x00384F12` |
| ² | `0x002E7FD0`-`0x002E7FF0` |

</details>

`0x00384E50` answers 0 for a null target, a target without a battle unit, a unit whose actor `+0x10` is null, or no
block¹. Both lookups of the unit through `0x0031B860` also store it in the qword `0x02EBF188`². Otherwise the first integer picks bits `0x1` and `0x2`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00384E59`-`0x00384EAA` |
| ² | `0x00384E6B`, `0x00384E8B` |

</details>

- at 0 or 3, bit `0x1` when the target's word `+0x50` is not `0x1000` and bit `0x2` when its word `+0x52` is not
 ¹;
- at 2, both bits;
- at 4, both bits when neither word is `0x1000`, bit `0x1` alone when only `+0x52` is, and none when `+0x50` is
 ²;
- at any other value, neither.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00384EF5`-`0x00384F07` |
| ² | `0x00384EDE`-`0x00384EF1` |

</details>

A non-zero second integer adds bit `0x4`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00384F0A`-`0x00384F1B` |

</details>

`0x00385680(action, source, target, result)` answers 0 at once for a null source or target¹.
After the reset and the context it stores kind 9 in the result's byte `+4`². A target whose byte `+5` is 1
and whose statuses have a bit of `0x80000003` gets kind 6 instead, and the call answers 0 with no slot run³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003856AB`-`0x003856B7` |
| ² | `0x0038588A` |
| ³ | `0x0038588F`-`0x003858A7` |

</details>

The recipe is the action row's byte `+0x08`¹. For 0 it is the byte `+0x19` of the source's main-hand
weapon row; an id out of range or a byte of 0 there answers -2². A recipe of `0x6D` or more
answers -1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00385859` |
| ² | `0x00385906`-`0x0038598E` |
| ³ | `0x003858F3`, `0x00385980`-`0x00385986` |

</details>

Before the list it calls `0x00390AB0(source, target, &context, recipe)` and skips the list when that leaves the stop
dword `0x02AEDFB8` set¹. After the list, bit `0x4` of result `+0x18` takes bit `0x1` of the dword
`0x02AEDFC4`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00385998`-`0x003859B2` |
| ² | `0x00385A1C`-`0x00385A2D` |

</details>

Without a memo record it answers 0 there¹. With one, it sets the target's bit, its unit's byte `+0xEA9`
or, without a unit, its byte `+4`, in the record's dword `+4` when the dword `0x02AEDFBC` is set and in its dword `+8`
when `0x02AEDFC0` is set², each lookup again kept at `[0x02EBF188]`³. It
copies bits `0x2`, `0x4` and `0x8` of result `+0x18` into the record's byte `+0x12`⁴ and
answers 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00385A31` |
| ² | `0x00385A3A`-`0x00385AC0` |
| ³ | `0x00385A5D`, `0x00385AA0` |
| ⁴ | `0x00385AC3`-`0x00385AF2` |

</details>

A magick recipe such as 7 has only slot 2¹: an action with flag bit `0x20000` can be blocked by a
shield, against the target's magick evade `+0x34` plus the Shield Block augments 88-90².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00387FD0` |
| ² | `0x00387FD0`-`0x0038823B` |

</details>

- Slot 2 returns at once when the target record has no unit (`0x0031B860`, kept in `0x02EBF188`), the unit lacks bit
  `0x800000` of its first dword, `+0x34` is 0, or the action row of `0x02AEDFD4` lacks flag bit `0x20000` of `+0x0C`
 ¹.
- It sets the hit chance `0x02AEDFE0` to 100². The block chance `0x02AEDFF0` is `+0x34` plus the values of
  augments 88, 89, 90 and 3 the target holds in either layer, at most 100³; a target under
  Stop, Sleep or Disable (context `+0x08` bits `0x2018`) gets 0⁴.
- `MT19937 % 100` below the block chance blocks the magick: result kind 11 (result `+0x04` = `0x0B`) and the stop
  flag `0x02AEDFB8` = 1⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00387FE3`-`0x0038805F` |
| ² | `0x0038806C` |
| ³ | `0x0038807C`-`0x003881FC` |
| ⁴ | `0x00388065`, `0x00388210` |
| ⁵ | `0x00388216`-`0x0038823B` |

</details>

### The outcome roll

Slot 41 rolls the outcome¹. When the target unit has bit `0x800000` of its first dword:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003896B0`-`0x00389805` |

</details>

```
r = MT19937 % hit
r < shield band  -> blocked with the shield, result kind 3 (or 4 with 0x02AEDFC4)
fresh r < weapon band -> parried with the weapon, kind 1 (or 2 with 0x02AEDFC4)
fresh r < innate band -> evaded, kind 5
```

Each failed band draws again, and when all three fail `MT19937 % 100` at or above the hit chance is a miss¹. Without that bit only the hit chance is rolled. With knockback², a landed hit, a
shield block of kind 3 and a parry of kind 1 set result `+0x18` bit `0x8`; kinds 2, 4 and 5 do not³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02AEDFBC` |
| ² | `0x02AEDFC8` |
| ³ | `0x00389734`-`0x00389741`, `0x003897F8`-`0x00389805` |

</details>

Every outcome but a landed hit sets the stop flag `0x02AEDFB8`¹, so no later
slot runs; a miss also sets `0x02AEDFBC`². The slot keeps the target's unit in `0x02EBF188`³.
With a hit chance of 0 the band rolls draw nothing and use r = 0⁴, so a
non-zero band then always takes the hit.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038971B`, `0x00389745`, `0x003897E3` |
| ² | `0x003897D9` |
| ³ | `0x003896C5` |
| ⁴ | `0x003896EF`, `0x0038975E`, `0x003897A5` |

</details>

### Before the first list

`0x00385680` calls `0x00390AB0(source, target, &context, recipe)` before the list¹. It decides whether the
action lands at all; each refusal sets the stop dword `0x02AEDFB8`, so no slot runs:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003859A7` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Unless the recipe is 1, 2, 3, 6, 34, 36 or 54, a target with KO, Stone or X-Zone (context `+8` bits `0x80000003`) stops the list. | `0x00390AC8`-`0x00390AE7`, `0x00390B10` |
| 2 | A party-side Esper target (type `0x1B`-`0x27`) at 0 HP also sets the failed dword `0x02AEDFBC`. | `0x00390AE9`-`0x00390B10` |
| 3 | When the class row `+0xE68` of the target has byte `+0x12` bit `0x80` and the source's does not, the action needs a mark: with row flag `0x4000000` bit `0x4` of the source's main-hand weapon row byte `+0x07`, otherwise bit `0x10` of the row's word `+0x36`. Without it, or with a main-hand id out of range, the result fails and the list stops. | `0x02AEDFBC`<br>`0x00390B2A`-`0x00390D6D`, `0x00390EF6` |
| 4 | A target with Reflect (status 23) bounces an action with row flag `0x10000` when the result's byte `+0` lacks bit `0x2`, the source lacks augment 31 in both augment sets (`+0x6B`, `+0x7B` bit `0x80`) and the target has a battle unit and neither KO nor Stone. The result kind becomes 8 and result `+0x10` takes `0x00384F40(source, target, &context)`. | `0x00390D79`-`0x00390E46` |
| 5 | Otherwise a target with augment 55, Physical-Immunity (`+0x6E` or `+0x7E` bit `0x80`), voids an action with row flag `0x4000`, and one with augment 56, Magick-Immunity (`+0x6F` or `+0x7F` bit `0x1`), an action with flag `0x2000`: result kind 7. | `0x00390E4B`-`0x00390EF6` |

Each unit `0x00390AB0` looks up through `0x0031B860` is kept in the qword `0x02EBF188`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00390B3C`, `0x00390B6E`, `0x00390BC1`, `0x00390BF1`, `0x00390E18` |

</details>

### The knockback value

When the committed resolve ends with result `+0x18` bit `0x8` set, the resolver stores
`0x00385E50(source, target, &context)` as an `f32` in result `+0x134`¹. The
value starts from a property of the target's model:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038680F`-`0x0038682E` |

</details>

```python
k = 2.0                                  the target has no battle unit (0x01CEBC08, 0x00385E79)
k = p / s / 100.0                        p: @FCP float 0x09001E1F of the target's model s: the float at [actor+0xB8]+0x28
k = k * 0.5   when the outcome (result +0x04) is 1, 3, 7 or 11      mask 0x88A (0x00385EA9-0x00385EBC)
ref = min(7000, maxHp +0x24, doubled under Bubble)
ref = min(7000, max(hp +0x48, 1))        under Disease instead
k = k * 1.5   when the HP loss 0x02AEE004 > ref * 0.6                 (0x00385EC4-0x00385F32)
```

`p / s` is number 33 of `0x003204E0`, reached through `0x003204D0`, which passes the unit's actor
`[unit+0x10]`¹: `0x002ECE50` reads property `0x09001E1F` through `0x003E6150`
([Model files](../Graphics/model-files-cm-ca.md)), and number 33 then divides by the
float `0x00265240` returns from `[actor+0xB8]+0x28`². Outcome 1 is a weapon parry
and 3 a shield block (above). The constants are 100.0³, 0.5⁴, 0.6⁵ and 1.5⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00385E7F`-`0x00385E8C` |
| ² | `0x0032055C`-`0x0032056A` |
| ³ | `0x008F3134` |
| ⁴ | `0x01CEBB70` |
| ⁵ | `0x008F3100` |
| ⁶ | `0x00901B3C` |

</details>

A target without a battle unit gets 2.0 as it stands: the return at `0x00385F45` comes before the outcome and HP-loss
factors¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00385E79` |

</details>

### The committed list: the number

A weapon recipe's committed list is `28 or 29, prep, 96 97 98 99, 125, 165 171 176 182`, and the magick
recipe 7's is `62 92 93 94 95 113 170 175 182`:

| Slot | Function | Does |
|---:|---|---|
| `29` | `0x00389140` | ranged critical roll (recipes 25-27) |
| `65`-`79` | various | attack, defence and scale for the weapon type ([Weapon formulas](weapon-formulas.md)) |
| `62` | `0x00389DD0` | magick: scale `2 + Mag * (Lv + Mag) / 256`, attack = power + 12.5 % variance, defence = Magick Resist |
| `96` | `0x0038B950` | weapon status multipliers, table below |
| `92` | `0x0038B010` | magick status multipliers, table below |
| `97`, `93` | `0x0038BC00`, `0x0038B150` | the HP Critical and full-HP augments, below |
| `98` | `0x0038BE00` | doubles the scale on a critical |
| `99`, `94`, `95` | `0x0038BE30`, `0x0038B220`, `0x0038B6A0` | elements and weather ([Elements](elements.md)) |
| `125`, `113` | `0x0038D280` | the finisher: `(attack - defence) * scale` into HP loss or gain |
| `165` | `0x0038F890` | ×1.2 for augment 49 (Attack Boost), ×2 for augment 50 (Double-Edged) (`0x0038F89B`-`0x0038F8D0`), each on the HP loss `0x02AEE004` only when it is not -1; Double-Edged also copies the loss, or -1 when it has no loss, into the user's HP loss `0x02AEE014` (`0x0038F8D0`) |
| `170`, `171` | `0x0038F970`, `0x0038F9D0` | the status chance: the action's `+0x14`, or the weapon's `+0x1F` |
| `175`, `176` | `0x0038FB80`, `0x0038FBC0` | roll it; a miss stops the list |
| `182` | `0x0038FCD0` | add the action's or weapon's statuses |

Slot 25¹ loads four values at once: the hit chance `0x02AEDFE0` from the action row's byte `+0x12`², and the three bands `0x02AEDFF0`, `0x02AEDFF4` and `0x02AEDFEC` from the target's bytes `+0x33`,
`+0x32` and `+0x31`³. The action row is row `0x02AEDFD4` of the table `[0x02EBF138]`, as in slot
170⁴, which stores the row's byte `+0x14` in `0x02AEDFE8`⁵. With a null table, or a
null row base from `0x0020E600`⁶, both read through address 0⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00389040` |
| ² | `0x00389089`-`0x0038908D` |
| ³ | `0x00389093`-`0x003890AB` |
| ⁴ | `0x0038F970` |
| ⁵ | `0x0038F9B0`-`0x0038F9B4` |
| ⁶ | `0x00389060`, `0x0038F98B` |
| ⁷ | `0x00389087`, `0x0038F9BF` |

</details>

Slots 136 to 139¹ each store a cut copy of one target byte,
`trunc(byte * factor)`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038E870`, `0x0038E8B0`, `0x0038E8F0`, `0x0038E920` |

</details>

| Slot | Byte | Stat ([stats](stats.md)) | Factor | Stored in |
|---:|---|---|---:|---|
| 136 | `+0x2A` | Strength | 0.7 | `0x02AEE034` |
| 137 | `+0x2B` | Magick Power | 0.7 | `0x02AEE038` |
| 138 | `+0x2F` | Defense | 0.9 | `0x02AEE03C` |
| 139 | `+0x30` | Magick Resist | 0.9 | `0x02AEE040` |

A byte of 0 sets the failed dword `0x02AEDFBC` to 1 and stores nothing else (`0x0038E874`-`0x0038E882`, and the same in the
other three).

Slot 191¹ returns at once when the status dword `+8` of its third argument holds KO or X-Zone (the bits
`0x80000001`), or Stone (`0x2`) while the action id is not `0x59`². With augment 15 (Medicine
Reverse, bit `0x80` of the byte `+0x1B`) it calls slots 24, 37 and 46 through the slot table, returning after any that
leaves the stop dword set, and ends in a jump to slot 181³; without it, it calls slot 180⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00390190` |
| ² | `0x0039019F`-`0x003901BC` |
| ³ | `0x003901BE`-`0x0039021C` |
| ⁴ | `0x00390223` |

</details>

### Multipliers from statuses

The two status slots multiply the scale `0x02AEE054`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038B965`-`0x0038BBE6`, `0x0038B01A`-`0x0038B131` |

</details>

| Status | Weapon (slot 96) | Magick (slot 92) |
|---|---:|---:|
| source Berserk | ×1.5 | - |
| source Bravery | ×1.3 | - |
| source Faith | - | ×1.3 |
| target Sleep | ×1.5 | ×1.5 |
| target Protect | ×0.75 | - |
| target Shell | - | ×0.75 |
| source or target Stone or Petrify | × (its `+0xC4` - 1) / 10 | - |

Slot 96 applies its factors in this order: source Stone or Petrify, source Berserk, source Bravery, target Sleep,
target Protect, target Stone or Petrify¹. In the Stone and Petrify factor a `+0xC4` of 0 or
less counts as 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038B96B`-`0x0038BA3C` |
| ² | `0x0038B976`-`0x0038B97E`, `0x0038BA1F`-`0x0038BA27` |

</details>

Last, for a target with Oil (status bit `0x800`, `0x0038BA44`), it multiplies the scale by 3.0 (`scale * 3.0`) when the
weapon row's element byte `+0x1E` has bit `0x1`, fire¹. The row is the main-hand weapon's,
source word `+0x50`. When that row's byte `+0x11` is `0x17` to `0x1A` it is the row of the word `+0x52` instead², as for the [element](elements.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038BBC8`-`0x0038BBE6` |
| ² | `0x0038BADC`-`0x0038BB77` |

</details>

Slot 92 applies source Faith, target Sleep and target Shell in this order, then the factor 3.0 for a target with Oil
when the action row's element byte `+0x13` has bit `0x1`¹. A target with Float (status bit
`0x4000000`) and an element byte with bit `0x8`, earth, instead sets the failed dword `0x02AEDFBC` and the stop dword
`0x02AEDFB8` to 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038B076`-`0x0038B0DB` |
| ² | `0x0038B0E3`-`0x0038B131` |

</details>

No row is read, and the factor is not applied, when the main-hand id is not below `0x1000` plus the table's count¹, or when the `+0x52` id is `0x1000` or not below that bound².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038BA72` |
| ² | `0x0038BB46`, `0x0038BB4F` |

</details>

### Augment multipliers

Slots 97 and 93 test the user's merged augment bits and the target's layers¹. "Party" here means a party or Esper record or an allied unit, those for which
`0x002F8E90() & 7` is non-zero:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0038BC0F`-`0x0038BDDE`, `0x0038B15A`-`0x0038B1FC` |

</details>

| Effect | License | Condition | Factor |
|---:|---|---|---|
| 10 | Adrenaline | user HP Critical | ×2 party, ×1.7 others |
| 11 | Focus | user at full HP | ×1.5 party, ×1.4 others |
| 8 | Spellbreaker | user HP Critical | ×2 party, ×1.7 others |
| 103 | Serenity | user at full HP | ×1.5 party, ×1.4 others |
| 5 (target) | Last Stand | target HP Critical | ×0.5 party, ÷3 others |
| 40 (target) | no license (the augment is Resist Piercing) | the user's main hand is a gun or a measure (class 9 or 16) | ×0.125 |

## Layouts

<details>
<summary>Show the memory layouts</summary>

The scratch block, `0xA8` bytes at `0x02AEDFB8` in the zero-filled tail of `.data`. "Slot n" is calculator slot n
([Formula slots](formula-slots.md)); "result" is the action result record. The words where -1 means no value are set
to -1 by the reset (above).

`BattleFormulaScratch` (`0xA8` bytes, offsets from the start of the block):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u32` | stop | 1 ends the slot list: the first list (`0x00385A07`) and the committed list (`0x003863D7`) run no later slot, and slots that call others return (`0x00388250`, `0x003889F0`, `0x00390190`, `0x00390240`); set by each slot that decides the outcome, e.g. the outcome roll (`0x0038971B`, `0x00389745`, `0x003897E3`) and the status-chance roll (`0x0038FBB2`), and by the resolver before any slot (`0x00386278`, `0x003862A2`) |
| `+0x04` | `u32` | failed | 1 when the action fails on this target: result kind 6 (`0x003866C1`-`0x003866CA`) and, after a first-list run, the target's bit in the memo record's `+0x04` (`0x00385A3A`); set by the outcome roll's miss (`0x003897D9`), the stat-lowering slots on a stat of 0 (`0x0038E878`), Steal with nothing to take (`0x0039049A`) and the other refusing slots |
| `+0x08` | `u32` | immune | 1 when the target is immune: result kind 10 (`0x003866CE`-`0x003866D7`) and, after a first-list run, the target's bit in the memo record's `+0x08` (`0x00385A82`); set by slot 0 for a target with augment 1 (Safety) (`0x00387F4C`), by the status step `0x00387CB0` (`0x00387F03`) and by the finishers when the element is nullified (`0x0038D2B0`, `0x0038D6C5`, `0x0038DBAE`, `0x0038E495`) |
| `+0x0C` | `u32` | counter | 1 when the target counters: slot 8 sets it when MT19937 % 100 is below `+0x24` for a target whose unit has bit `0x800000` (`0x00388512`-`0x00388537`); the outcome roll then gives kind 4 for a block and 2 for a parry (`0x0038970A`, `0x00389779`), and the first list copies it into result `+0x18` bit `0x4` (`0x00385A21`-`0x00385A2D`); slot 10 clears it when a combo goes on (`0x003888A1`) |
| `+0x10` | `u32` | knockback | 1 when the hit knocks the target back: slot 6 sets it when MT19937 % 100 is below `+0x20`, unless the target has augment 0 (Stability) (`0x00388440`-`0x0038847E`); the outcome rolls of slots 41-44 turn it into result `+0x18` bit `0x8` (`0x00389734`, `0x003897F8`, `0x00389882`, `0x00389927`, `0x003899AE`, `0x00389A27`, `0x00389A95`); slot 10 clears it when a combo goes on (`0x003888AB`) |
| `+0x14` | `u32` | elementImmune | 1 when the target is immune to the action's element: set by the element stages, slot 95 for a magick (`0x0038B717`) and slot 99 for a weapon (`0x0038C016`); the finishers then store no HP number and set `+0x08` (`0x0038D2A3`, `0x0038D6B0`, `0x0038DBA1`, `0x0038E480`) |
| `+0x18` | `u32` | elementAbsorb | 1 when the target absorbs the action's element: set by slots 95 (`0x0038B8D1`) and 99 (`0x0038C75F`), which read it back (`0x0038B8C8`, `0x0038C756`); the finishers then store an HP gain instead of a loss (`0x0038D2CC`, `0x0038D6DC`, `0x0038DBD9`, `0x0038E4B8`) |
| `+0x1C` | `u32` | actionId | the action being resolved, by which every slot reads its action row; stored by the first list (`0x003857EC`) and the resolver (`0x00385FE4`), which put the memo record's word `+0x10` in place of Shades of Black, `0x9F` (`0x00385806`, `0x00385FFB`); the reset leaves it |
| `+0x20` | `u32` | knockbackChance | knockback chance in percent: slot 5 from the weapon's byte `+0x1B` (`0x00388430`), slot 16 from the action row's byte `+0x04` (`0x00388BFB`), each plus MT19937 % the user's level minus MT19937 % the target's level, not below 0; rolled by slot 6 (`0x00388474`) |
| `+0x24` | `u32` | counterChance | counter chance in percent: slot 7 sets the target's Speed / 2 under augment 6 (Counter), Speed × 2 under augments 6 and 7 (Counter Boost), and 0 without Counter or under Stop, Sleep or Disable (`0x00388490`-`0x003884DF`); rolled by slot 8 (`0x0038852D`) |
| `+0x28` | `u32` | hitChance | hit chance in percent: 100 from slot 22 (`0x00388FCE`), the action row's byte `+0x12` from slots 25 and 26 (`0x0038908D`, `0x00389108`), or a recipe's own value; halved for a Blind user by slot 33 (`0x00389323`); the outcome rolls count MT19937 % 100 at or above it as a miss (`0x003897D0`) and draw the evade bands modulo it (`0x003896E3`) |
| `+0x2C` | `u32` | comboChance | chance in percent that a combo starts: slot 9 (`0x00388648`), rolled by slot 10 (`0x00388716`) |
| `+0x30` | `u32` | statusChance | chance in percent that the action's statuses land: slot 170 from the action row's byte `+0x14` (`0x0038F9B4`), slot 171 from the weapon's byte `+0x1F` (`0x0038FB48`, `0x0038FB63`); slots 175 and 176 stop the list when MT19937 % 100 is at or above it (`0x0038FBA8`, `0x0038FBE2`) |
| `+0x34` | `u32` | innateBand | the target's innate evade: its stats byte `+0x31` from slots 22 and 25 (`0x00388FC8`, `0x003890AB`), 0 from slot 26 (`0x00389122`); raised for Evasion Boost by slot 34 (`0x003893BF`) and cleared by slots 33 and 34 (`0x00389368`, `0x003895AD`); a band draw below it is an evade, kind 5 (`0x003897A5`) |
| `+0x38` | `u32` | shieldBand | the target's shield evade: its stats byte `+0x33` from slots 22 and 25 (`0x00388FB4`, `0x00389097`); in slot 2 the magick block chance (`0x00388080`-`0x003881FC`); raised for Shield Boost and the Shield Block augments by slots 2 and 34; a band draw below it is a block, kind 3 or 4 (`0x00389702`) |
| `+0x3C` | `u32` | weaponBand | the target's weapon evade: its stats byte `+0x32` from slots 22 and 25 (`0x00388FBE`, `0x003890A1`); cleared by slots 33 and 34 (`0x00389339`, `0x00389597`); a band draw below it is a parry, kind 1 or 2 (`0x00389771`) |
| `+0x40` | `i32` | chargesLost | Mist charges the target loses: slot 129 sets 0, or all the target's charges (stats `+0x4E`) under Reverse or the user's Medicine Reverse (`0x0038E11C`, `0x0038E149`, `0x0038E1CF`, `0x0038E1F7`, `0x0038E29B`); the resolver subtracts it from `+0x44` into result `+0x1D` (`0x00386621`-`0x00386655`) |
| `+0x44` | `i32` | chargesGained | Mist charges the target regains: slot 129 sets its MP bars (stats `+0x37`) minus its charges, or 0 under Reverse (`0x0038E127`, `0x0038E161`, `0x0038E1DA`, `0x0038E20F`, `0x0038E2A6`); result `+0x1D` is this minus `+0x40`, low byte (`0x0038660E`-`0x00386655`) |
| `+0x48` | `u32` | mpFlag | read only by the resolver, which sets result `+0x2C` bit `0x1000` from it when the target's MP words `+0x54` and `+0x58` are -1 (`0x00386537`-`0x0038654B`); its one writer is the reset's 0 (`0x00384A16`), so it never sets the bit |
| `+0x4C` | `i32` | targetHpLoss | HP the target loses, the damage: written by the finishers and the damage slots (`0x0038D280` and others); the HP loss in the knockback value (`0x00385F13`); result `+0x24` is `+0x50` minus this (`0x00386635`, `0x00386658`); not -1, it sets result `+0x2C` bits `0x40`, `0x100` and `0x40000` |
| `+0x50` | `i32` | targetHpGain | HP the target regains, from a cure or an absorbed element (`0x0038D2E9` and others); not -1, it sets result `+0x2C` bits `0x40`, `0x100` and `0x400` |
| `+0x54` | `i32` | targetMpLoss | MP the target loses: slots 107, 117, 128 and 153 (`0x0038CF0F`, `0x0038D658`, `0x0038E04D`, `0x0038F108`); result `+0x2A` is `+0x58` minus this in 16 bits (`0x00386638`, `0x0038665F`); not -1, it sets result `+0x2C` bits `0x1000` and `0x4000` |
| `+0x58` | `i32` | targetMpGain | MP the target regains: slots 109, 128, 134 and 201 (`0x0038D0CF`, `0x0038E034`, `0x0038E789`, `0x00390A46`); not -1, it sets result `+0x2C` bits `0x1000`, `0x4000` and `0x10000` |
| `+0x5C` | `i32` | userHpLoss | HP the user loses: Double-Edged's cost (`0x0038F8D0`), Damage Spikes on the target (`0x00390F85`), slots 103, 116, 135 and 140 (`0x0038CB5E`, `0x0038D4B3`, `0x0038E830`, `0x0038E97F`); result `+0x20` is `+0x60` minus this (`0x00386642`, `0x0038665B`); not -1, it sets result `+0x2C` bits `0x20` and `0x80` |
| `+0x60` | `i32` | userHpGain | HP the user regains: the drain slots 116, 148 and 151 (`0x0038D46B`, `0x0038EE2A`, `0x0038EF84`) and slot 162, the target's HP (`0x0038F6CA`); not -1, it sets result `+0x2C` bits `0x20`, `0x80` and `0x200` |
| `+0x64` | `i32` | userMpLoss | MP the user loses; no slot writes it: its writers are the reset's -1 (`0x00384A81`) and the resolver's write-back of 0 (`0x00386617`), and its one reader is the resolver (`0x00386453`), so it adds nothing to result `+0x28` and never sets result `+0x2C` bit `0x800` or `0x2000` |
| `+0x68` | `i32` | userMpGain | MP the user regains: the MP drain of slot 117 (`0x0038D65E`); result `+0x28` is this minus `+0x64` in 16 bits (`0x00386651`, `0x00386664`); not -1, it sets result `+0x2C` bits `0x800`, `0x2000` and `0x8000` |
| `+0x6C` | `i32` | userHpSet | the user's HP set outright; no slot writes it: its writers are the reset's -1 (`0x00384A95`) and the resolver's -1 for a user with KO, Stone or X-Zone (`0x00386424`), and its one reader is the resolver (`0x0038645A`), which would put it in result `+0x20` with result `+0x2C` bit `0x2` (`0x0038667D`-`0x0038668E`); it is always -1 there |
| `+0x70` | `i32` | userMpSet | the user's MP set outright: 0 from slot 164 (`0x0038F85B`, `0x0038F869`), -1 for a user with KO, Stone or X-Zone (`0x0038641D`); result `+0x28` with result `+0x2C` bit `0x4` (`0x003866A9`-`0x003866BE`) |
| `+0x74` | `i32` | targetHpSet | the target's HP set outright: full HP from slots 1 and 129 (`0x00387FA5`, `0x0038E0ED`), 0 from slot 3 (`0x003882FC`), a swap from slot 152 (`0x0038F00C`), among others; result `+0x24` with result `+0x2C` bit `0x8` (`0x0038664B`-`0x0038667A`); not -1, it sets bit `0x100` (`0x0038647E`) |
| `+0x78` | `i32` | targetMpSet | the target's MP set outright: 0 from slot 48 (`0x00389C29`), max MP from slot 129 (`0x0038E103`), slots 152, 154, 155 and 159 (`0x0038EFBD`, `0x0038F199`, `0x0038F23A`, `0x0038F54E`); result `+0x2A` with result `+0x2C` bit `0x10` (`0x00386691`-`0x003866A6`); not -1, it sets bit `0x4000` (`0x003864E1`) |
| `+0x7C` | `i32` | newStrength | an enemy's new Strength: 70 % from slot 136 (`0x0038E89A`), raised by the action's power from slot 149 (`0x0038EEBC`); the resolver copies its low 16 bits to result `+0x11E` (`0x0038679F`), and not -1 it sets result `+0x2C` bit `0x40000` (`0x00386571`) |
| `+0x80` | `i32` | newMagickPower | an enemy's new Magick Power: 70 % from slot 137 (`0x0038E8DA`), raised from slot 150 (`0x0038EF4C`); result `+0x120` (`0x003867AD`); bit `0x40000` (`0x0038657A`) |
| `+0x84` | `i32` | newDefense | an enemy's new Defense: 90 % from slot 138 (`0x0038E919`); result `+0x122` (`0x003867BB`); bit `0x40000` (`0x00386583`) |
| `+0x88` | `i32` | newMagickResist | an enemy's new Magick Resist: 90 % from slot 139 (`0x0038E949`); result `+0x124` (`0x003867C9`); bit `0x40000` (`0x0038658C`) |
| `+0x8C` | `i32` | targetLevel | the target's new level: slot 161 adds level × the action row's byte `+0x10` / 100, at most 99 (`0x0038F620`); the resolver copies the low byte to result `+0x11C` (`0x003867D7`) |
| `+0x90` | `i32` | userLevel | the user's new level: slot 162 (`0x0038F6D4`); -1 for a user with KO, Stone or X-Zone (`0x00386430`); the resolver copies the low byte to result `+0x11D` (`0x003867E4`) |
| `+0x94` | `u8` | stealCommon | 1 when Steal takes the target's first item, `+0x32` (`0x0039055B`, `0x00390635`); result `+0x32` (`0x003867F1`) |
| `+0x95` | `u8` | stealUncommon | 1 when Steal takes the second item, `+0x34` (`0x00390527`, `0x00390650`); result `+0x33` (`0x003867FB`) |
| `+0x96` | `u8` | stealRare | 1 when Steal takes the third item, `+0x36` (`0x003904EB`, `0x0039066A`); result `+0x34` (`0x00386805`) |
| `+0x97` | `u8[1]` | unused97 | read and written by no function; nothing fixes its width |
| `+0x98` | `i32` | poachItem | the item Poach takes, from slot 196 (`0x003906D9`-`0x003907AB`); result `+0x38` (`0x00386813`) |
| `+0x9C` | `f32` | scale | the damage scale: set by the preparation slots, multiplied by the status and augment slots, and applied by the finishers, (attack - defense) × scale (`0x0038D2D3`) |
| `+0xA0` | `f32` | attack | attack, with its variance (`0x0038D280`) |
| `+0xA4` | `f32` | defense | the defence subtracted from attack (`0x0038D28B`) |

No instruction reads or writes `+0x97`. No instruction takes the address of any part of the block, so every access
is one of these direct ones.

</details>

## State

<details>
<summary>Show the state it keeps</summary>

The two words of the block that no slot writes:

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02AEE01C` | `i32` | 0 (zero-filled tail); -1 after each reset | the user's MP loss, `+0x64` | `0x003849B0`, -1 (`0x00384A81`); `0x00385F60`, 0 in place of -1 (`0x00386617`) | `0x00385F60` (`0x00386453`) |
| `0x02AEE024` | `i32` | 0 (zero-filled tail); -1 after each reset | the user's HP set outright, `+0x6C` | `0x003849B0`, -1 (`0x00384A95`); `0x00385F60`, -1 for a user with KO, Stone or X-Zone (`0x00386424`) | `0x00385F60` (`0x0038645A`) |

</details>

## Modding notes

- A multiplier lives in its slot; changing Berserk's ×1.5 means editing the constant that slot `0x0038B950`
  loads (`0x00901B3C`, shared with other code).
- Moving a slot between a recipe's lists moves it from the landing rolls to the damage step or back.
- The scratch block is global: a slot added to a recipe sees every value the earlier slots of the same list left. The
  block is reset before each list¹, so the first list hands on only what it puts in the user's memo
  record.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x003849B0` |

</details>

## Related

- [Formula slots](formula-slots.md) - every slot.
- [Formula recipes](formula-recipes.md) - every recipe's lists.
- [Weapon formulas](weapon-formulas.md) - the weapon preparation slots and criticals.
- [Elements](elements.md) - the element stages and the finisher.
- [Action results](../Battle-Actions/action-results.md) - the record the resolver fills.
- [Combos](../Battle-Actions/combos.md) - slots 9 and 10.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 16 calls with 7 other topics</summary>

**Sound and music** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00202C70`](../Graphics/skeleton-entries-and-bones.md) (on skeleton entries and bones) | is called by | [`0x00362850`](../Sound-And-Music/spatial-sound.md) (on spatial sound) |

**Engine core** (explained on [startup constants](../Engine-Core/startup-constants.md), [screen mode and aspect](../Graphics/screen-mode-and-aspect.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x003820C0`](../Graphics/scripted-camera.md) (on scripted camera) | calls | [`0x00229D20`](../Graphics/screen-mode-and-aspect.md) (on screen mode and aspect)<br>[`0x00229D60`](../Graphics/screen-mode-and-aspect.md) (on screen mode and aspect) |

**Items, equipment, shops and licenses** (explained on [battle verbs](../Scripts-And-Script-Commands/battle-verbs.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0031B860`](damage-formula.md) Battle stats: find owning battle unit | is called by | [`0x0031A410`](../Items-Equipment-Shops-And-Licenses/equipment.md) Battle stats: set equipment slot by stats index (on equipment)<br>[`0x0031A510`](../Items-Equipment-Shops-And-Licenses/equipment.md) Battle stats: set equipment slot by mapped id (on equipment)<br>[`0x0031A630`](../Items-Equipment-Shops-And-Licenses/equipment.md) Battle stats: set equipment slot direct (on equipment)<br>[`0x00323910`](../Items-Equipment-Shops-And-Licenses/buying-a-license.md) Battle stats: set license node state and apply side effects (on buying a license) |

**Party** (explained on [movement bodies and separation](../Movement-And-Pathfinding/movement-bodies-and-separation.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x004742A0`](damage-formula.md) | is called by | [`0x00358CB0`](../Movement-And-Pathfinding/player-movement.md) (on player movement) |

**Rewards: EXP, LP, gil and loot** (explained on [area flags navimapdata](../World-Areas-And-Travel/area-flags-navimapdata.md), [battle verbs](../Scripts-And-Script-Commands/battle-verbs.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x0031B860`](damage-formula.md) Battle stats: find owning battle unit | is called by | [`0x002F8BB0`](../Rewards-EXP-Gil-And-Loot/stat-growth-per-level.md) Reward: compute experience for recipient (on stat growth per level)<br>[`0x0030C650`](../Menus-And-HUD/hud.md) Battle stats: advance level to target and recompute growth (on hud) |

**Menus and HUD** (explained on [text drawing](../Menus-And-HUD/text-drawing.md), [menu lists](../Menus-And-HUD/menu-lists.md), [ui typed lists](../Game-Files-And-Data-Tables/ui-typed-lists.md), [hud](../Menus-And-HUD/hud.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00202C70`](../Graphics/skeleton-entries-and-bones.md) (on skeleton entries and bones) | is called by | [`0x002AF960`](../Menus-And-HUD/text-drawing.md) (on text drawing)<br>[`0x002D2600`](../Menus-And-HUD/menu-lists.md) (on menu lists)<br>[`0x002D28E0`](../Menus-And-HUD/text-drawing.md) (on text drawing)<br>[`0x003F26F0`](../Menus-And-HUD/hud.md) (on hud)<br>[`0x003F2A70`](../Menus-And-HUD/hud.md) (on hud) |

**World, areas and travel** (explained on [frame update order](../Engine-Core/frame-update-order.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00384F40`](damage-formula.md) | calls | [`0x00313F60`](../Items-Equipment-Shops-And-Licenses/equipping-an-item.md) (on equipping an item) |

</details>

---

[Elements →](elements.md)
