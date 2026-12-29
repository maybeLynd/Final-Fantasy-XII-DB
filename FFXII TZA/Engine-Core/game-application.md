[Home](../../README.md) / [Engine core](README.md) / Game application object

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Game application object: the root object, its vtable and the boot order | system | Engine core | Main loop and game states | The root object of the running game: the static GameApplication at 0x01F7E350, its PhyreEngine base class and the thirty-one slot vtable it overrides, the archive mount and the window set-up the framework calls at start, the init job that builds the managers and closes the startup latch, the frame tick that drives the per-frame pump of thirteen singletons and the game step, and the pause flag and time scale the framework reads through it. | 0x0015BC40, 0x0017CC70, 0x0017CEB0, 0x0017CF30, 0x0017CCD0, 0x0017CDE0, 0x0017CDC0, 0x0017CE50, 0x0017D090, 0x0017D0C0, 0x0017D120, 0x0017D160, 0x0017D1A0, 0x0017D210, 0x0017CFD0, 0x0017D170, 0x0017CDF0, 0x0017CE20, 0x0017D1E0, 0x0017D000, 0x0017D4C0, 0x0017D650, 0x0017D670, 0x0017D6B0, 0x0017D6E0, 0x0022A490, 0x0022A580, 0x00189000, 0x00189120, 0x0019A0A0, 0x001A11B0, 0x001B7EE0, 0x001C18A0, 0x001C2F00, 0x001D8CD0, 0x001BDA50, 0x001C0D40, 0x001BBFC0, 0x001A98B0, 0x00199790, 0x001997D0, 0x001E0550, 0x001E0590, 0x001E05E0, 0x001E05F0, 0x0018A620, 0x0018A7D0, 0x00186230, 0x005C5230, 0x001999D0, 0x00199F60, 0x0019DA30, 0x0019EB00, 0x001B9370, 0x00184F20, 0x01F82CD8, 0x001D89D0, 0x001D8AB0, 0x001D8700, 0x001D7A20, 0x001D8770, 0x001BAA30, 0x001E03F0, 0x00186010, 0x00187550, 0x00187860, 0x001876E0, 0x0017E720, 0x0017E4E0, 0x00229590, 0x00250540, 0x001D72F0, 0x0022A770 |

## What the player sees

The moment the game finds its data. Everything a player ever sees comes through one archive,
`FFXII_TZA.vbf`, opened once at start by the application object; a few steps later one byte is set
that the rest of the application waits on. Before it is set the window exists but nothing runs;
after it, every frame goes through the same tick: the managers are pumped in a fixed order, the
game's own state machine advances, the screen fade is stepped, and the frame ends.

Scaling the application's time passes through this object, which can also read and set the pause byte. The pause
screen sets that byte directly, and while the byte is set the field frame and the UI tick run only their short paused
paths and the loading icon is not drawn.

## How it works

### The object and its class

`GameApplication` is the static object at `0x01F7E350`, `0x1140` (4,416) bytes. Its static
initialiser `0x0015BC40` runs the base constructor `0x00792350`, installs the vtable `0x008C5760`,
clears the word at `+0x113C` (the latch and the run-once byte), stores the icon resource id `0x9CA5` at `+0x10D0`
through `0x007A1190(app, 0x9CA5)`, calls vtable slot 1 of `0x01F2CDF8` and of `0x01F2CE20` only while the byte `0x01F2CDF0`
is clear (that byte is 1 in the image and every instruction naming it only compares it, so neither call runs,
`0x0015BC82`-`0x0015BCB3`) and registers the destructor `0x008A6970` with
`atexit`.

`0x008A6970` stores the vtable `0x008C5760` at `0x01F7E350` again and jumps to the base
destructor `0x00793250`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008A6970`-`0x008A6985` |

</details>

The deleting destructor, slot 0¹, re-installs the vtable, runs the base
destructor `0x00793250` and, with flag bit `0x1` set, frees the object with `0x00584730(this)` when bit `0x4` is clear². When bit `0x4` is set it passes the size `0x1140` to `0x0016D6A0`, which is `ret 0`³, so the storage is kept. With bit `0x1` clear nothing is freed⁴;
every path returns the object⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017CC70` |
| ² | `0x0017CC9F`-`0x0017CCA8` |
| ³ | `0x0017CCB0`-`0x0017CCB8` |
| ⁴ | `0x0017CC99`-`0x0017CC9D` |
| ⁵ | `0x0017CCBE` |

</details>

The base is `Phyre::PFramework::PApplication`: `0x00793250` writes its vtable `0x01CB2508` into
`[this]`, and the RTTI chain names `PApplication` at displacement 0 and `Phyre::PBase` and
`Phyre::PMemoryBase` at 8. The base vtable has the same 31 slots; the ten slots this class does not
override (1, 12, 13, 17, 18, 19, 20, 28, 29, 30) hold the same addresses in both tables, slot 14 is a
thunk to the base's own body, and slots 11, 26 and 27 are shared stubs in both. So the frame tick,
the archive mount and the latch are game code overriding middleware entry points.

### The vtable

| Slot | Address | What it does |
|---|---|---|
| 0 | `0x0017CC70` | deleting destructor; states the size `0x1140` |
| 2 | `0x0017CEB0` | the archive mount (below) |
| 3 | `0x0017CF30` | sets up the post-process parameter block (`0x0018D850`) and the two job managers; queues the init job |
| 4 | `0x0017CCD0` | the frame tick (below) |
| 5 | `0x0017CDE0` | a thunk to the empty stub: an explicitly empty override |
| 6 | `0x0017CDC0` | shutdown: `0x0017D670` (`0x0019A120`, `0x001A11F0`, `0x001DC4E0`, `0x001993B0` on the input manager, `0x0022A090`, `0x0017DAC0(1)`) then the base's slot 6 `0x0079BF70` |
| 7 | `0x0017CE50` | input: with a dialog open (`0x00228480`) it hands the input manager `0x00198790()` to `0x001967D0` and returns 0 without reading the latch (`0x0017CE59`-`0x0017CE76`); otherwise, latched and with a handler `0x00194AF0()` set, it passes the handler and the application to `0x0016D6A0`, which is `ret 0`, so the handler itself is not called (`0x0017CE77`-`0x0017CE95`), and it returns 0 through `0x005C5230` (`0x0017CEA2`) |
| 8 | `0x0017D090` | render: 0 while unlatched, else `0x00187950` on the render manager `0x00189120()` |
| 9 | `0x0017D0C0` | resize: when the render manager `0x00189120()` exists (`0x0017D0C9`-`0x0017D0D1`), copies the viewport size `+0xD24`/`+0xD28` into the render manager's `+0xAD8`/`+0xADC` (`0x0017D0EE`, `0x0017D0F9`), then, on both paths, the base's `0x007A05D0` (tail jump, `0x0017D10C`) |
| 10 | `0x0017D120` | sets the render manager's byte `+0` to 1 |
| 14 | `0x0017D160` | the base's `0x007A0B40`: stores the argument byte at `+0x27` |
| 15, 25 | `0x0017D1A0`, `0x0017D1E0` | forward a byte to the input manager (`0x001989D0`, `0x00198E70`), each only when `0x00198790()` returns a manager (`0x0017D1B5`, `0x0017D1F1`); `0x0017D1A0` then returns 0 through `0x005C5230` on both paths (`0x0017D1DA`), and `0x0017D1E0` tail-jumps to `0x00198E70` (`0x0017D203`) or returns 0 without a manager (`0x0017D208`) |
| 16 | `0x0017D210` | `0x00227D40(byte)` |
| 21, 22 | `0x0017CFD0`, `0x0017D170` | read and write the pause byte at `0x01F810F0` (`0x00199780`, `0x001997E0`); `0x0017E4E0` reads it for the frame and the console draw `0x001D7A20` tests it |
| 23, 24 | `0x0017CDF0`, `0x0017CE20` | the base's `0x0079D560` and `0x0079D5B0` times the time scale `0x0017E440()` |
| 1, 12, 13, 17-20, 28-30 | the base's | inherited unchanged |
| 11, 26, 27 | `0x005C5230`, `0x0016D6A0`, `0x005C5230` | the shared return-zero and return stubs |

### The boot order

Slot 2, `0x0017CEB0(this, a, b)`, stores `a` at `+0x1130` and `b` at `+0x1138`, moves up three
directories (`0x0059A770("../../..")`), runs `0x0019B190()`, mounts `../FFXII_TZA.vbf` on the file system `0x0019B1F0()`¹, runs the early set-up `0x0017D6B0` (`0x0017DAC0(0)`, `0x001DDA70`, `0x001D6BE0`, `0x001BE3E0`,
`0x0019CDE0`, the debug display `0x001C2F00`, `0x001DBA40`) and `0x00182F70` with the viewport size
`+0xD24`/`+0xD28`. The archive path is relative to the executable.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0019B070` |

</details>

Three more words that the boot and the application object write:

- `0x0059A770(path)` only stores the path it is given in `0x02CA9D80`. Slot 2 gives it `"../../.."`¹.
- The burst's `0x001D6990` builds an 8-byte object at `0x01F82CB8` on first use and clears its `+0x00`.
- The getter of that object is `0x001D69F0`, and its one caller `0x00862BD0(language)` passes the object to
  `0x001D68F0(object, language)`. That stores at `+0x00` the address of a word by language (jump table `0x001D6958`, through `0x001D68FF`): `0x01F82CA8` for 0 and 10,
  `0x01F82C88` for 1 and 6, `0x01F82C90` for 2, `0x01F82C98` for 3, `0x01F82CA0` for 4 and `0x01F82CB0` for 5. For 7 to 9, and
  above 10, it stores 0.
- Slot 16, `0x00227D40(value)`, takes the lock `0x01F7F510`², stores the value in `0x01FD46DC` and 1 in
  `0x01FD46D8`, and leaves through the unlock `0x0017F760`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008C5858`, `0x0017CED3`-`0x0017CEDD` |
| ² | `0x0017ED20` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F82CB8` | `void*` | 0 (zero-filled tail of `.data`) | the language object: 8 bytes whose `+0x00` points at the language's word, or holds 0 | `0x001D6990` (`0x001D69CA`, the object; `0x001D69D6`, 0 when the allocation `0x00210EC0` fails), from the burst `0x0017D4C0` (`0x0017D5B3`) | `0x001D6990` (`0x001D6996`, `0x001D69A5`); `0x001D69F0` (`0x001D69F6`, `0x001D6A05`), from `0x00862BD0` (`0x00862BD8`) |
| `0x01FD46D8` | `u32` | 0 (zero-filled tail of `.data`) | 1 once slot 16 has stored a value in `0x01FD46DC` | `0x00227D40` (`0x00227D53`), from slot 16 `0x0017D210` (`0x0017D222`) | no other RIP-relative, image-base-relative or address-forming reference names it, and the stores beside it are byte and dword stores that stop short of it (`0x00225CF3`, `0x002265C1`, `0x00226B3E`, `0x00227D4D`) |
| `0x02CA9D80` | `void*` | 0 (zero-filled tail of `.data`) | the base path: the string `"../../.."` | `0x0059A770` (`0x0059A770`), from slot 2 `0x0017CEB0` (`0x0017CEDD`) | no other RIP-relative, image-base-relative or address-forming reference names it; the address `0x0059FE20` forms beside it (`0x0059FE4E`) is the list anchor `0x02CA9D88`, the next word |

`0x0017DAC0(on)` reads the Sticky Keys settings (`SystemParametersInfoW` action `0x3A`) and, when
their hot-key bit `0x4` differs from `on`, writes them back with that bit changed (action `0x3B`): the
boot turns the Sticky Keys shortcut off and the shutdown's `0x0017DAC0(1)` turns it on
(platform). `0x001DBA40` starts the sound engine
([sound engine config](../Sound-And-Music/sound-engine-config.md)). It runs `0x00210AF0`, then `0x002125A0`, and ends in
`0x00210760(0x00210B30())`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001DBA44`-`0x001DBA5A` |

</details>

Slot 3, `0x0017CF30`, sets up the post-process parameter block, its shader files and its render targets (`0x0018D850` with
the block `0x00193D50()`, the sizes `0x00182EB0()` and `0x00182E80()` and the device byte `+0xD48` of `0x00796E20()`), ensures
the two `AsyncJobManager` instances (`0x0019A0A0`: `0x01F810F8` and `0x01F81100`, `0x158` bytes each, flags 0 and 1), and
queues a job node `{0x0017D150, this}` on the first¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00199F10`, `0x0019A000` |

</details>

`0x0019A0A0` tests each pointer on its own¹: a null one gets `0x00584740(0x158)` and, on a
non-null block, `0x001999D0(obj, flag)`, and the constructor's result is stored, 0 when the allocation fails².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0019A0B1`, `0x0019A0E4` |
| ² | `0x0019A0DD`, `0x0019A112` |

</details>

That job runs `0x0017D000(app)`: the
manager-init burst `0x0017D4C0` with slot 2's arguments (`+0x1138`, `+0x1130`; `0x0017D012`-`0x0017D01F`), the
`0x80`-byte object at `0x01F7E340` (`0x0018A840` on the block from `0x00210EC0(0x80)`, and 0 in `0x01F7E340` when the
allocation fails, `0x0017D024`-`0x0017D041`), the render
manager (`0x00189000(app + 0xE8, app + 0x90, +0xD24, +0xD28, [0x01FD4A9C])`, `0xDD8` bytes at `0x01F7F598`),
and then the latch: `+0x113C = 1`¹. Nothing clears it afterwards.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017D074` |

</details>

`0x0017D4C0(b, a)` builds the managers in order: `0x001DB500`, the pause flag¹, four small objects at
`0x01F7F4C0` (`0x20`, `0x001A14E0`), `0x01F7F4C8` (`0xC0`, `0x001A16E0`), `0x01F7F4D0` (`0x10`, `0x001A17D0`) and `0x01F7F4D8`
(`0xA0`, `0x001B24D0`), the `AsyncLoadManager`², `0x00198750`, `0x0019EF40`, `0x001B6BC0` and `0x001B29F0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00199790` |
| ² | `0x001A11B0` |

</details>

It then builds the movie player (`0x001B7EE0`, then `0x001B7850` on `0x001B7F20()`), the `SaveloadManager` (`0x001C18A0`,
`0x001C1710` on `0x001C18E0()`, `0x001C1940`), `0x001B5F10`, `0x001D6990`, `0x001D8150`, `0x001D89D0`, `0x001831A0`, and the startup
constants `0x0022A0B0(b, a)` ([startup constants](startup-constants.md)).
`0x001C1710(manager)` first clears the manager's byte `+0x10` with an exchange and then
jumps to `0x001C1810`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C1710`-`0x001C1715` |

</details>

After the constants come `0x001B1BA0`, `0x001B1580` on `0x001B1C00()`, `0x0022A4B0`, the screen fade¹, a `0x10`-byte object at `0x01F7F4E0`², `0x001AD3E0`, the procedural-texture
context³, `0x001D62D0`, `0x00194AB0`, `0x00194AA0(0x00194AF0())` and `0x001DB1E0` (a tail jump, `0x0017D63E`).
`0x001D5600` zeroes the qword `+0x00` and the word `+0x08` of that object and returns it⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D8CD0` |
| ² | `0x001D5600` |
| ³ | `0x001C0D40` |
| ⁴ | `0x001D5600`-`0x001D560A` |

</details>

Each of the five objects comes from `0x00210EC0` of its size, and its constructor runs only on a non-null block;
when the allocation fails 0 is stored in its global¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017D4ED`-`0x0017D4F9`, `0x0017D510`-`0x0017D51C`, `0x0017D533`-`0x0017D53F`, `0x0017D556`-`0x0017D562`, `0x0017D5FA`-`0x0017D607` |

</details>

### What the burst builds

| Global | Size | Ensure | Constructor | What the constructor lays down |
|---|---|---|---|---|
| `0x01F810F8`, `0x01F81100` | `0x158` | `0x0019A0A0` | `0x001999D0(obj, flag)` | `AsyncJobManager`: a job list at `+0x50`, a pool of 128 sixteen-byte job nodes at `+0x90`, the flag at `+0x150`; `0x00199F60` then starts its worker. In order (`0x001999F2`-`0x00199A62`): the 24-byte thread record at `+0x08` zeroed (`0x005CC900`; handle, entry and argument once `0x005CD1E0` starts it), the running byte `+0x20` = 0, the vtable `0x008F3C68` (RTTI `AsyncJobManager`), a lock record at `+0x28` (`0x005CC8A0`), the job list made empty (both links at `+0x50` and `+0x58` point at `+0x50`, its allocator `+0x60` built by `0x001EDF00`, which stores only the vtable `0x00902720` and drops the name `"EASTL list"` it is passed), a second lock record at `+0x68` (`0x005CC8A0`), the pool `0x001997F0(obj + 0x90, 128, 0)`, the flag, then `0x00199F60(obj)`; it returns the object (`0x00199A68`) |
| `0x01F81150` | `0x120` | `0x0019CDE0` (early set-up) | `0x0019C7C0` | the loaded-asset registry `0x0019CE20` returns: a lock at `+0x00`, a map at `+0x28` and a pool of 6,144 records at `+0x60` (`0x0019C630`) |
| `0x01F81158` | `0x188` | `0x0019EF40` | `0x0019DA30` | `AssetListManager`: a pool of 192 lists of `0x130` bytes at `+0x08` (`0x0019D5B0`) and a pool of 3,072 entries of `0x118` bytes at `+0xC8` (`0x0019D740`). The constructor stores the vtable `0x008F4430` (RTTI `AssetListManager`, `0x0019DA4D`), passes the flag 1 to both pools (`0x0019DA54`, `0x0019DA69`), so each creates the lock at its `+0x90`, and returns the manager (`0x0019DA77`) |
| `0x01F81240` | `0x238` | `0x001BBFC0` | `0x001B9370` | the model asset cache: three maps, a list and a pool of 384 records of `0x2A8` bytes at `+0xE8` (`0x001B8E90`). In order (`0x001B938B`-`0x001B9503`): a map at `+0xB0` made empty (both anchor links `+0xB8` and `+0xC0` pointing at `+0xB8`, `+0xC8`, the byte `+0xD0` and the count `+0xD8` zero, its allocator `+0xE0` built by `0x001EDF00`, which stores only the vtable `0x00902720`, so the name `"EASTL map"` passed at `0x001B9397` is not kept), the pool `0x001B8E90(cache + 0xE8, 384, 0)` (flag 0, so the pool has no lock), the list at `+0x1A8` (both links pointing at `+0x1A8`, allocator `+0x1B8` built the same way, the name `"EASTL list"` dropped), the maps at `+0x1C0` and `+0x1F8` made empty the same way (allocators `+0x1F0` and `+0x228`), `0x00220760` emptying the map `+0xB0` again, zeroes in the qwords `+0x00`, `+0x08`, `+0x10`, `+0x18`, `+0x20` and the byte `+0xA8` (`0x001B94CF`-`0x001B94E6`), the 128 bytes `+0x28` to `+0xA7` zero-filled (`0x00861EC0`, `0x001B94F5`), then `0x001BB190(cache)`, which loads `anisolighting.dds.phyre` for `+0x00` ([render parameters](../Graphics/render-parameters-and-shader-assets.md)); it returns the cache (`0x001B9503`). The ensure `0x001BBFC0`, called by the render manager's installer `0x00186CD0` (`0x00186D0A`), returns at once while `0x01F81240` is set (`0x001BBFD5`); otherwise it takes `0x00210EC0(0x238)`, runs `0x001B9370` only on a non-null block and stores the result, 0 when the allocation fails (`0x001BBFF4`) |
| `0x01F7F4D8` | `0xA0` | `0x0017D4C0` itself | `0x001B24D0` | 32 words of 10,000 at `+0x00`, `+0x80` pointing at `+0x00` and `+0x88` at `+0x40`; `0x00862BF0` to `0x00862C40` read its `+0x90` and `+0x94` |
| `0x01F7F598` | `0xDD8` | `0x00189000` | `0x00184F20` | the render manager (below) |

`0x00199F60` names the worker thread `"AsyncJobManager Thread"`, or `"AsyncJobManager No Read No Write Thread"` when the
flag is non-zero, starts it¹ and sets `+0x154` and `+0x20`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005CD1E0` |

</details>

In order: it empties the job list `+0x50`¹, creates the locks `+0x28` and `+0x68`², fills a thread block³ with the entry `0x0019A190`, the stack size `0x10000`, the
priority selector 2 (with which `0x005CD1E0` calls `SetThreadPriority` with -1) and the name⁴,
hands the block and `0x7C` to the return stub `0x0016D6A0`⁵, stores the manager as the thread's argument⁶, sets `+0x154` to 1⁷, starts the thread on the record `+0x08`⁸ and sets `+0x20`
to 1⁹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x002218D0` |
| ² | `0x005CD0A0`, `0x00199F69`-`0x00199F7F` |
| ³ | `0x005CC8C0` |
| ⁴ | `0x00199F84`-`0x00199FC3` |
| ⁵ | `0x00199FCD` |
| ⁶ | `0x00199FD7` |
| ⁷ | `0x00199FE0` |
| ⁸ | `0x00199FE7` |
| ⁹ | `0x00199FEC` |

</details>

The destructor body `0x00199C30` (deleting wrapper `0x00199D50`, which frees `0x158` bytes) clears `+0x154`, waits for the
thread to exit (`0x005CD330`: `WaitForSingleObject`, `GetExitCodeThread`), and releases the pools and the job list.

The pools share one template (`0x001997F0` for the job nodes, `0x0019D5B0`, `0x0019D740`,
`0x001B8E90`): a vector of N records, a set at `+0x20` filled with the address of every record, a
second set at `+0x58`, and a lock at `+0x90` created¹ when the flag byte `+0xB8` is set.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005CD0A0` |

</details>

The loops `0x0019CE30`, `0x0019CEF0`, `0x0019D100`, `0x0019D1D0` and `0x0019D420` copy, move and fill the
`0x130`-byte lists while the vector is sized; `0x0019CFA0`, `0x0019D050`, `0x0019D350` and `0x0019D510` do
the same for the `0x118`-byte entries. The template's destructors¹ are described on [object construction and destruction](../Compiler-And-C-Runtime/object-construction-and-destruction.md).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00199A80`, `0x0019C870`, `0x0019DAD0`, `0x001B3AF0`, `0x001E74F0` |

</details>

An asset list is 256 bytes copied as a block, a vector of entry pointers at `+0x100`, a word at `+0x120` and a ready
byte at `+0x128`. `0x0019EB00(manager, list)` holds when the ready byte is set and every entry has its byte `+2` set: it
returns 1¹ after checking the entries from the first, re-reading the vector's end each time², and 0 for a null list³, a clear ready byte⁴ or at the first entry
whose byte `+2` is 0⁵; a ready list without entries holds⁶, and the body ignores the manager
argument.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0019EB53` |
| ² | `0x0019EB30`-`0x0019EB51` |
| ³ | `0x0019EB03` |
| ⁴ | `0x0019EB0C` |
| ⁵ | `0x0019EB3B` |
| ⁶ | `0x0019EB25` |

</details>

The map-art update `0x001A9ED0`, the model asset cache `0x001BC190`, the procedural-texture context `0x001C0DD0` and
`0x001BB120` ask it before they use a list.

In the model asset cache, `0x001B9A10` finds or inserts a node by a 32-bit key in a map (its caller
`0x001BAA30` uses it 16 times), `0x001BA910` empties a map of `0x58`-byte nodes, and `0x001BBF40`, from
the cache's update `0x001BC190`, releases the 32 handles at `+0xA0`¹ and zeroes `+0xA0`
and `+0x1A0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00183720` |

</details>

`0x001BAA30(cache, model)` binds a model's palette textures; `0x001BC190` calls it, and so does
`0x001BB120` once the model's asset list (`+0x08`) is ready¹. It reads the names of the
list in two passes:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0019EB00` |

</details>

1. a texture named `tex_<n>_clut_-1` is palette n: its data address goes to `+0x1A0 + n × 8`, and a
   handle from `0x00183780(0, 1 << d, 1, 0x20)`, d the digit after `idx` in the name, to `+0xA0 + n × 8`;
2. a texture `tex_<n>_clut_<m>` with any other m fills the entry of key `n << 16 | (m & 0xFF)` in the
   map at `+0x10` (`0x001B9A10`, which inserts a zeroed entry for a new key): a `_n.dds` name goes to
   `+0x08`, `_spec.dds` to `+0x10` and `_diffuseCorrection.dds` to `+0x18` while that field is empty.

   A name of none of these kinds, or one whose own field is already filled (the tests fall through in that
   order), goes to `+0x00` while it is empty, which then also takes palette n's address at `+0x20` and its
   handle at `+0x28`.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | base | the colour texture |
| `+0x08` | `void*` | normal | the `_n.dds` texture |
| `+0x10` | `void*` | specular | the `_spec.dds` texture |
| `+0x18` | `void*` | diffuseCorrection | the `_diffuseCorrection.dds` texture |
| `+0x20` | `void*` | palette | palette n's data |
| `+0x28` | `void*` | paletteHandle | palette n's handle |

`0x00184F20` builds the render manager: two `0x338`-byte camera blocks at `+0x20` and `+0x358` and a
third at `+0x690`¹, the viewport size at `+0xAD8` / `+0xADC`, the four callback slots
at `+0xC38`, 5.0 at `+0xD14`, the boot argument byte `[0x01FD4A9C]` at `+0xDB8`, then `0x00186CD0`. Its
height query `0x00186820` answers 2,160 while `+0xDB8` is set or `+0xC30` is 3, else `+0xADC`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184CE0` |

</details>

In full, in order: `0x00184F20` zeroes the word `+0x00` and the byte `+0x02`¹, stores its second
argument (`app + 0xE8`) at `+0x08` and its third (`app + 0x90`) at `+0x10`², zeroes `+0x18`
and the word `+0x1C`, builds the blocks at `+0x20` and `+0x358` with the array helper `0x00808FE4` (constructor
`0x00184CE0`, destructor `0x001850B0`) and the third directly.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184F43`, `0x00184F48` |
| ² | `0x00184F4C`, `0x00184F50` |

</details>

It then constructs two `Phyre::PWorldMatrixFlyController` objects at `+0x9C8` and `+0xA50` (`0x0062DD10`, vtable
`0x00D562A8`), stores the width (fourth argument) at `+0xAD8` and the height (fifth) at `+0xADC` and zeroes `+0xAE0`. It
builds the four 32-byte EASTL vectors at `+0xC38` with `0x00808FE4` (constructor `0x00184CB0`, destructor `0x00185070`),
zeroes `+0xCD0`, the byte `+0xCD4` and the capture state `+0xCD8`, sets the byte `+0xD10` to 1 and `+0xD14` to 5.0,
zeroes the bytes `+0xD18` and `+0xD5C`, the qword `+0xDA0` and the state `+0xDAC`, stores the sixth argument byte at
`+0xDB8`.

It then zeroes the word `+0xDB9`, the qword `+0xDBC`, the word `+0xDC4`, the dword `+0xDC8` and the byte `+0xDCC`¹, calls `0x00186CD0(manager)` and returns the manager².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184FE7`-`0x0018504C` |
| ² | `0x0018505C` |

</details>

`0x00184CE0` builds two cameras in the block, at `+0x00` and `+0x190`: each gets `0x00184E60` on its `+0x08`, 1.0 at
`+0xC8`, the table `0x008C5D68`, pi/4 at `+0xD0`, 1.0 at `+0xD4` and a call of `0x00189C20`. After each, twelve floats
follow it, at `+0xD8` and at `+0x268`: all 0 but the second, the fourth and the seventh, which are 1.0. A controller
is then built by `0x0062DD10` at `+0x108` and at `+0x298`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184D05`-`0x00184E3B` |

</details>

`0x0062DD10` runs the base constructor `0x006CB5F0`, stores the table `0x00D562A8`, stores 1.0 at `+0x38`, `+0x4C`, `+0x60`
and `+0x74` and 0 in the rest of `+0x38` to `+0x77`, and returns the object¹. `0x001850B0` runs
`0x0062DD70` on the element's `+0x298` and `+0x108` and stores the table `0x008C5D50` at `+0x190` and `+0x00`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062DD19`-`0x0062DD5A` |
| ² | `0x001850BD`-`0x001850E3` |

</details>

The base constructor `0x006CB5F0` stores the table `0x00D86B80`, makes the `4x4` matrix at `+0x38` the unit matrix, stores
1.0 at `+0x0C`, `+0x14` and `+0x20` and 0 in the rest of `+0x08` to `+0x37`, and zeroes the qwords `+0x78` and `+0x80`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006CB5F0`-`0x006CB66C` |

</details>

`0x00184CB0` zeroes the three qwords `+0x00` to `+0x10`, calls `0x001EDF00(this + 0x18, 0x008C5F58)` with the text "EASTL
vector" and returns the object¹. `0x001869E0(manager, n)` returns the qword at `+0xB50 + 8 × n`
while the byte `+0xDBB` is not 0, and the qword at `+0xB48 + 8 × n` otherwise². `0x00182370`
ends in `0x00186110(0x00189120())`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184CB6`-`0x00184CD6` |
| ² | `0x001869E0`-`0x001869FD` |
| ³ | `0x00182374`-`0x00182380` |

</details>

The ring step `0x00186230` first advances the index `+0xCB8` to (index + 1) & 3, then calls each 16-byte entry
{function, argument} of that slot's vector, from its begin `+0xC38 + 32 × index` to its end `+0xC40 + 32 × index`,
as function(argument) in order, and empties the slot by setting its end to its begin¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018623F`-`0x0018629A` |

</details>

### The frame tick

Slot 4, `0x0017CCD0`, returns 0 through the stub while the latch is clear. Otherwise it takes the
frame delta, the double at `+0x48`, ensures the camera-pair object `0x01F7F5D0` (`0x0018A620`, `0x270`
bytes with two `Phyre::PCameraPerspective` members; the first `0x0018A670` call hands it the delta), reads the running byte at `[0x0018A7D0()]`
(the three-byte object `0x01F7F5D8`), and on its first call runs `0x0017D650`¹
and sets the run-once byte `+0x113D`. The two calls to `0x0018A670` around that read are a thunk to
the byte getter `0x00229F90`² whose arguments are unused.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D6C00`, `0x001BE3E0` |
| ² | `0x01FD49ED` |

</details>

With the running byte clear the pump runs in mode 0. With it set and `0x01FD4A88` set, the object `0x01F7F5E0` is reset
(`0x0018B040`: `0x0018B3F0(obj, 0)`, `+0x24` = 0, `+0x2C` = -1), every element of the vector `0x01F7F5E8` that is not null
is destroyed through its vtable slot 0¹ and the vector emptied², the pump runs in mode 0 and
`0x01FD4A88` is cleared; with it set and `0x01FD4A88` clear the pump runs in mode 1. A pump result of 0 returns 9;
anything else returns 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018B853` |
| ² | `0x0018B810` |

</details>

`0x0018B3F0(vector, count)` is a resize. A count above the current one appends the difference through `0x0018ADB0` with a
null fill value¹; a count at or below it moves the end to begin + 8 × count².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018B40E`-`0x0018B42B` |
| ² | `0x0018B43B`-`0x0018B46B` |

</details>

`0x0018ADB0(vector, place, n, value)` puts n copies of the qword at `value` in front of the place and moves what stood
there on; an n of 0 changes nothing¹. When the n do not fit below the capacity `+0x10`, it
takes a new buffer from slot `+0x10` of the allocator at `+0x18`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018ADF2`-`0x0018AEEF` |

</details>

The new buffer holds twice the old count, or 1 for an empty vector, or the old count plus n when that is more. It gets
the elements before the place, the n copies and the elements from the place on. The old buffer, when there is one,
goes back through slot `+0x18`, and the vector's begin, end and capacity are set to the new one¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018AEF4`-`0x0018AFBF` |

</details>

`0x0017D6E0(dt, mode)` is the pump. It clears `0x01F7F4B8` (a dword store, `0x0017D706`), runs the render manager's
deferred callback ring (`0x00186230`: one of four slots at `+0xC38`, index `+0xCB8`; reached through the thunk
`0x00185C20` on `0x00189120()`, `0x0017D70E`-`0x0017D716`) while `0x01FD4A68` is clear,
and then loops over passes:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x0022CB90()`; when the pacing predicate `0x001E05F0` holds and this is not the second pass, `0x001E0550` arms `0x01F82D31` and clears `0x01F82D30`. The predicate, with `0x01E02801` set, runs `0x001E03F0()` and holds when `0x00187540` on the render manager returns 0 and `0x001E04F0()` is at or below `0x01F82D28`; with `0x01E02801` clear it resets `0x01DFDDF8` to the largest double and `0x01F82D28` to 0 and fails;<br>• `0x001E04F0` returns `0x00184950()` times the period, a double: 1/60 when `0x0017FE30()` is a multiple of 10 (`n % 10 == 0`) and 0.0166833 otherwise. | `0x001E04F9`-`0x001E0535` |
| 2 | the pause byte's getter `0x001997D0` is called and its result handed to the return stub `0x0016D6A0`, a compiled-out hook; `0x01F7F4B0 = dt`; `0x001A1460(0x01F7F4C0)`; `0x001DB600()`; the render manager's `0x00189CE0` and `0x00189570`; |   |
| 3 | the recycle queue `0x001BDAC0`, the `AsyncLoadManager` `0x001A1310`, the first `AsyncJobManager` `0x0019A170()`, only handed to the return stub `0x0016D6A0`, so no function of the manager runs here, the map-art context `0x001A9ED0(ctx, dt)`, the procedural-texture context `0x001C0DD0`, the model asset cache `0x001BC190`, `0x001CC600()`; | `0x01F81248`<br>`0x01F81160`<br>`0x01F810F8`<br>`0x0017D795`-`0x0017D79D`<br>`0x01F81168`<br>`0x01F81258`<br>`0x01F81240` |
| 4 | the movie player `0x001B8400(player, dt)` (`0x01F81218`: `+4` is the status `getmoviestatus` reads through `0x00184860`, `0x001B82F0` starts a movie); |   |
| 5 | the game step `0x0022A490(dt, mode != 0)`: it stores the mode at `0x02064AA0`, runs the main state machine `0x0022A580` (states 0 to 6 at `0x02064AD3`, [frame update order](frame-update-order.md)) and increments `0x02064AD0` when `0x0022A580` returns non-zero; `0x0022A490` returns nothing of its own, so the pump's result is `0x0022A580`'s register value surviving the increment; |   |
| 6 | `0x001D8AB0(0x001D8A60(), dt)`, the `SaveloadManager` `0x001C1910`, the screen fade `0x001D9080`, and the `MultipleDebugDisplay`: `0x0022FFE0` when its byte `+0x463C` is set, then the auto-test walker `0x001C2F50` ([event scenes](../Scripts-And-Script-Commands/event-scenes.md)); | `0x01F81260`<br>`0x01F82CE0`<br>`0x01F81270` |
| 7 | when `0x01F82D30` is clear the pump returns (`0x001E0560`, at the end of `0x0022A580`, sets it when `0x01F82D31` was armed; states 4 and 6 also call `0x001E0580` before their handlers); otherwise the frame-end reset `0x001E0590` runs (`0x00185D80` on the render manager, `0x0018B040(0x01F7F5E0)`, `0x0018C8F0(0x01F7F5E8)`, `0x001DB620`, `0x001A14D0(0x01F7F4C0)`, both bytes cleared), `0x01F7F4B8` is set, `dt` becomes 0 and the next pass starts. |   |

`0x001E03F0` keeps the pacing balance `0x01F82D28`. With `0x01FD4A68` clear it adds the real time since its last call
(`0x005CC930` minus `0x02CB60E8`, kept in `0x01DFDDF8`; nothing on the first call) minus n frame periods, n = `[0x01F3DA18]`¹. The period is 1/60 s when `0x0017FE30()` (`0x0079CFA0` on `0x001DDAB0()`) is a multiple of 10, else 0.0166833
s. The balance is clamped to plus or minus 4 × n periods, or 300 × n while the movie player is in state 3, playing
(`0x001B7D20`; [movies](../Graphics/movies.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00184950` |

</details>

With `0x01FD4A68` set it returns at once and leaves `0x01DFDDF8` as it is¹. A call that finds `0x01DFDDF8`
holding the largest double, the first call and the first after the predicate `0x001E05F0` has reset it, neither adds nor
clamps, `[0x01DFDDF8] == 0x7FEFFFFFFFFFFFFF`². Every call with `0x01FD4A68` clear stores the
current time in `0x01DFDDF8`, `[0x01DFDDF8] = t` with `t = 0x005CC930() - [0x02CB60E8]`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E03FB` |
| ² | `0x001E0485`-`0x001E0497` |
| ³ | `0x001E0475`, `0x001E048D`, `0x001E04DD` |

</details>

The sum is stored first, `b = [0x01F82D28] + (t - [0x01DFDDF8]) - n × period`¹; the clamp
then tests the upper bound, `b > L`², and the lower, `b < -L`³, with
`L = (playing ? 300 : 4) × n × period`⁴, and stores the bound that was passed⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E0499`-`0x001E04B4` |
| ² | `0x001E04B0` |
| ³ | `0x001E04BE`-`0x001E04C9` |
| ⁴ | `0x001E045A`-`0x001E0471` |
| ⁵ | `0x001E04CB` |

</details>

The movie player is `0x001B7F20()`, `[0x01F81218]`, and `0x001B7D20` compares its `+0x04` with 3¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001E044B`-`0x001E0453` |

</details>

The procedural-texture context's update `0x001C0DD0` does its work once: when its asset list `[ctx]`
is ready¹ it indexes it with `0x001BF2E0` and sets `ctx + 8`. For each asset name (from byte
3 of the entry) `0x001BF2E0` drops the directory and the extension, and `0x001C0670` splits the rest at
its last `_`: the part before is the key; a suffix of exactly `color` clears the second output and
any other suffix sets it; a name without `_` is skipped.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0019EB00` |

</details>

A key that `0x001C01B0` does not find gets a `0x28`-byte record, the key and its position, appended to
the vector at `ctx + 0x58` (`0x001BEEF0` grows it) and entered in the map at `ctx + 0x78`. For a
non-`color` asset the record's `+0x20` receives an address inside the asset's object whose class
chain reaches `0x02CBB900`.

`0x001CC600` keeps the cutscene bookkeeping: it saves the current cut name `0x01F81358` to `0x01F81338`,
rebuilds it as `"Cut "` plus the queued count of the marked event slot (`0x001C3390` joins the two
strings; its sibling `0x001C3420` joins a C string to a string), and moves `0x01F81280` to `0x01F81281`
before setting `0x01F81280` to `0x002F1A20() != 0` and `0x0022A550() != 0`. `0x001C53B0` and `0x001C53D0`
report the rising and the falling edge of that byte.

Each pumped object is a lazily built singleton: a global pointer, an ensure function that allocates a fixed size and
constructs on first use, and a getter.

The ensure functions `0x00189000` (the render manager), `0x0018A620` (the camera pair, constructor `0x0018A380`), `0x0018A7D0`
(the three running bytes, zeroed) and `0x00199790` (the pause byte, zeroed) return at once while their pointer is set¹; otherwise they allocate with `0x00210EC0`, construct or zero only a
non-null block, and store the result, 0 when the allocation fails².
`0x0018A620` and `0x0018A7D0` return the pointer³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018902A`, `0x0018A634`, `0x0018A7DB`, `0x00199794` |
| ² | `0x00189067`, `0x0018A656`, `0x0018A807`, `0x001997C1` |
| ³ | `0x0018A62D`, `0x0018A7D4` |

</details>

The screen fade `0x01F82CE0` is a `0x38`-byte record built disabled (`+0` = 0, `+0x10` = 3) ([screen
fade](../Graphics/screen-fades.md)).

The movie player's ensure `0x001B7EE0` (`0xBB8` bytes, constructor `0x001B6D90`), the model asset cache's `0x001BBFC0`
(`0x238`, `0x001B9370`), the `SaveloadManager`'s `0x001C18A0` (`0xA78`, `0x001C0E20`) and the `AsyncLoadManager`'s
`0x001A11B0` (`0x140228` bytes from `0x00584740`, `0x0019F620`) return at once while their pointer is set¹; otherwise they allocate (`0x00210EC0` for the first three), run the constructor
only on a non-null block and store its result, 0 when the allocation fails².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001B7EF5`, `0x001BBFD5`, `0x001C18B5`, `0x001A11C5` |
| ² | `0x001B7F14`, `0x001BBFF4`, `0x001C18D4`, `0x001A11E4` |

</details>

The recycle queue's `0x001BDA50` (`0x108`, `0x001BC9D0`) and the map-art context's `0x001A98B0` first hand the test that
their pointer is null to the return stub `0x0016D6A0`¹ and then follow the same rule
(`0x001BDA79`, `0x001A98D9`; stores `0x001BDA9A`, `0x001A9922`). `0x001A98B0` also builds the `0xA0`-byte object kept at
`0x01F81170`² before the `0x520`-byte context³ and stores it, 0 on a failed
allocation, without a test of its own⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001BDA6D`, `0x001A98CD` |
| ² | `0x00584740`, `0x00633040` |
| ³ | `0x001A2130` |
| ⁴ | `0x001A98FC` |

</details>

The procedural-texture context's `0x001C0D40` hands the same test to `0x0016D6A0`¹ but does not branch on it:
each call allocates `0x1B8` bytes, runs `0x001BE730` on a non-null block and stores the result, or 0²; it is called from `0x0017D4C0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C0D59` |
| ² | `0x001C0D7B`, `0x001C0D84` |
| ³ | `0x0017D613` |

</details>

The screen fade's ensure `0x001D8CD0` returns at once while `0x01F82CE0` is set¹; otherwise it takes
`0x00210EC0(0x38)` and on a non-null block writes the byte `+0` = 0, the qword at `+0x04` = 0 (bytes `+0x04` to
`+0x0B`), `+0x0C` = 0, `+0x10` = 3, the qword `+0x28` = 0 and `+0x30` = 0², leaving `+0x14` to
`+0x27` and `+0x34` unwritten, then stores and returns the pointer³; a failed allocation stores and
returns 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D8CDC` |
| ² | `0x001D8CF4`-`0x001D8D08` |
| ³ | `0x001D8D0B` |
| ⁴ | `0x001D8D1A` |

</details>

Its update `0x001D9080` draws first: inside a `"ScreenImage"` scope `0x001D8BB0` emits a quad over the screen
(corners from `0x001D8B20`) with colour 255, 255, 255 and the level `+0x1C` as alpha.

It then steps the float level `+0x1C` by the mode `+0x10`: `level += [+0x20]` in mode 0,
`level -= [+0x20]` in mode 1¹. It adds 1 to the counter `+0x0C`; in mode 0
with `+0x0C >= +0x14` it sets `level = min(level, 255)` and the mode to 2, and in mode 1 with
`+0x0C >= +0x18` it sets `level = max(level, 0)` and calls `0x001D8C80`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D90B5`-`0x001D90D0` |
| ² | `0x001D90D5`-`0x001D911F` |

</details>

The update does nothing while its byte `+0x00` is 0¹. With `+0x30` equal to 1 and the mode 2 it ends in
the fade-out start `0x001D8FF0` once the pass count `+0x04` reaches `+0x08` less the fade-out length `+0x18`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D9086` |
| ² | `0x001D9124`-`0x001D9143` |

</details>

### The screen captures

The render pass list `0x00187950` services two captures through the render manager:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x00186010`, when `+0xCD8` is 1, runs `0x00188730`, sets `+0xCD8` to 2, allocates width (`+0xCF0`) × height × 3 bytes at `+0xCF8` (the height is `0x00186820`'s answer) and reads the frame into it (`0x00600070`, the device's slot 2, `0x00610330`); in any other state it returns at once; | `0x00186020` |
| 2 | `0x00187550`, when `+0xCD8` is 2, clears it, writes `/capture.tga` (an 18-byte header for an uncompressed 24-bit image, then the rows from the last to the first), frees the buffer and clears `+0xCD4`; in any other state it returns at once. | `0x0018756F` |

Before its allocation `0x00186010` stores -1 in `+0x20` of `[0x01F7F5E0]` (`0x0018B4E0()`, `0x0018603A`-`0x00186046`) and takes
the height inline by `0x00186820`'s rule¹; it zero-fills the buffer² and
hands the render manager's `+0x08` to `0x00600070`, to its slot 2 and to `0x00610330`³. `0x00187550`
opens the file with `fopen(..., "wb")`⁴; when it does not open, nothing is written and the buffer is still
freed (`0x001875A3` to `0x001876A4`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018604D`-`0x0018605F` |
| ² | `0x00861EC0`, `0x001860A7` |
| ³ | `0x001860AC`-`0x001860CA` |
| ⁴ | `0x00187597` |

</details>

The header¹ has image type 2, the width `+0xCF0`, the height by the same rule and 24 bits per
pixel; each row is one `fwrite` of width × 3 bytes², then `fclose`³; after the free⁴ it nulls `+0xCF8`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001875A9`-`0x00187613` |
| ² | `0x00187640`-`0x00187682` |
| ³ | `0x00187694` |
| ⁴ | `0x00210EB0` |
| ⁵ | `0x001876B5` |

</details>

Only the constructor (0), `0x00186010` (2) and `0x00187550` (0) store to `+0xCD8`; `0x00186010`¹,
`0x00187550`² and `0x00188730`³ read it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00186016` |
| ² | `0x00187565` |
| ³ | `0x00188748` |

</details>

In state 1 `0x00188730` wraps the two targets with `0x005DC190`, binds the colour one with `0x0060D4F0(device, wrapper, 0)`
and the depth one with `0x0060DB50(device, wrapper)`, and sets the viewport with
`0x0060F6B0(device, 0, 0, width, height, 0)`¹. The width and height are the dwords `+0x28` and
`+0x2C` of the colour target's texture, its qword `+0x00`; the texture pointer is taken as null when the target's byte
`+0x08` is not 0, and the two reads follow with no test².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00188755`-`0x001887D8` |
| ² | `0x001887A2`-`0x001887CB` |

</details>

With the boot byte `+0xDB8` set, `0x00187860` also runs a 3840 × 2160 capture, keyed by the state
`+0xDAC`:

| State | Next | Action |
|---|---|---|
| 1 | 3 | sets `+0xDA8` to 6 |
| 3 | 4 | grabs the frame (`0x00185FB0`) and sets `+0xDA8` to 6 |
| 4 | 0 | writes the grab with `0x001876E0` |
| 6 | 7 | no action |
| 7 | 7 | grabs on the first call (`0x01F7F5AC` = 1), then on each call writes the last grab and grabs again |
| 0 | 0 | no action (jump table `0x0018792C` entry 0 to the return `0x001878DF`) |
| 2, 5, any value above 7 or below 0 | 0 | no action; the state is reset to 0 (table entries 2 and 5, and the unsigned `ja` at `0x0018787C`, to `0x001878D5`) |

`0x00185FB0` runs `0x00188730`, stores -1 in the dword `+0x20` of the object `0x0018B4E0()` answers, zeroes `0x17BB000`
bytes at the buffer `+0xDB0`, calls `0x00600070(device +0x08, buffer)`, calls slot `+0x10` of the device and ends in
`0x00610330(device)`¹. `0x00610330` jumps to `0x00610210` with the answer of `0x005FD0E0()` as its
first argument².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00185FB9`-`0x00186001` |
| ² | `0x00610334`-`0x00610340` |

</details>

`0x00610210(queue)` waits for the render thread. It only answers 0 unless the dword `+0x28` of the queue is 1¹. Otherwise it takes a free one of the four events from `+0x2860` with `0x00606600`
and waits for the semaphore `+0x2840`. It then makes a command of kind `0x2F` on its stack, whose function `0x005FE1A0`
sets the taken event.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061022B`-`0x00610232`, `0x00610328` |

</details>

`0x00606600` takes the event of the lowest clear bit among the low four of the queue's dword `+0x28A0` and sets that
bit; while all four are set, or when the dword changed before the bit was stored, it tries again without a pause. It
creates the event, one that stays set until it is reset and starts unset, on its first use, marked by the byte `+0x08`
of its `0x10`-byte slot, and resets it on every use¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00606610`-`0x0060666F` |

</details>

The command goes into the next place of the `0x100`-place ring at `+0x30`, `0x28` bytes each: its start at `+0x00`,
its end at `+0x08` and 0 at `+0x20`. The dword `+0x2834` of the queue, the index of that place, goes up by 1 and back
to 0 after the last, and `0x005CD5E0` sets the event at `+0x10` of the place¹. Then `0x00610210`
waits for the taken event, gives it back by clearing its bit in the dword `+0x28A0` and answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00610240`-`0x006102AD` |
| ² | `0x006102B2`-`0x0061030D` |

</details>

`0x00600070(device, buffer)` posts a block. When `0x00600B30(device, 0, 1)` answers 0 it calls slot `+0x10` of the device
first. It takes `0x80` bytes at the cursor `+0x60`, or at the base `+0x50` when the cursor plus `0x80` passes the
limit `+0x58`. With room it moves the cursor to the end of the block, stores the block at `+0x88` when that is null
and its end at `+0x90`, writes the dword `0x10` at the block's `+0x00` and the buffer at `+0x08`, and returns 0; with
no room it leaves the cursor at the base and returns `0xD`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00600086`-`0x00600103` |

</details>

`0x001876E0` writes `/Capture 4K/capture%03d.tga` (counter `0x01F7F5A4`), or in state 7 `/Capture
4K/capture_series%03d_%04d.tga` (series `0x01F7F5A8`, frame `0x01F7F5AC`): an 18-byte header and 2,160 rows of `0x2D00`
bytes from `+0xDB0`, last row first. It formats the name with `0x0017D2E0` into a zeroed 256-byte buffer and increments
the number it printed, the frame `0x01F7F5AC` in state 7¹ or the counter `0x01F7F5A4`², before it
opens the file with `fopen(name, "wb")`³; when the file does not open nothing is written⁴, and
the number has still advanced.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018773B` |
| ² | `0x0018775A` |
| ³ | `0x00187771` |
| ⁴ | `0x0018777D` |

</details>

The header has image type 2, 3,840 × 2,160 (`0xF00`, `0x870`) and 24 bits per pixel¹; each row
is one `fwrite`², and `fclose` ends the file³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00187783`-`0x001877D7` |
| ² | `0x001877F0`-`0x00187818` |
| ³ | `0x0018781D` |

</details>

### The loading page

The object the pump steps in pass step 6 through `0x001D8AB0(0x001D8A60(), dt)` is the `LoadingPage`
at `0x01F82CD8`, `0x40` bytes built by `0x001D89D0` in the init burst with a fade time of 0.264 s at
`+0x34` and a delay of 5.0 s at `+0x38`. It is the icon that turns while a load runs:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `0x001831A0` arms it (`0x001D8A90`: when the start time `+0x08` is 0, the armed byte `+0x1D` = 1). The start-up burst `0x0017D4C0`, the `mapjump` Start handler `0x00354D00` while byte `0x02064AD3` is 2, the save-load post-load sequence and the zone change's restore path (`0x00314530`, [zone changes](../World-Areas-And-Travel/zone-changes-and-mapjump.md)) call `0x001831A0`. | `0x0017D5C2`<br>`0x00354D39`<br>`0x00582860` |
| 2 | Each update `0x001D8700` stamps the start time on the first armed pass (`0x005CC930` minus `0x02CB60E8`); once 5 s have passed it sets the shown byte `+0x1C`, clears the armed byte and restarts the fade timer `+0x20`. |   |
| 3 | While shown, `0x001D8690` sets the alpha `+0x28`: timer / fade time × 255, capped at 255, on the way in; 255 minus that on the way out (`+0x24` set), clearing the shown byte once the timer passes the fade time. The update then adds `dt` to the timer and to the clock `+0x10`, and draws with the angle clock × π through `0x001D7A20`. |   |
| 4 | `0x001D7A20` draws nothing when qword `+0x10` of `[0x01F82CD0]` is 0 or the pause flag reads set. Otherwise it sets the sprite state, places the four corners of the layout rectangle of `[0x01F82CD0]` centred for a 1920 × 1080 or 512 × 448 frame, writes the alpha into each, rotates them by the angle while the running byte `[0x0018A7D0()]` is 0, and emits them.<br>• `0x001D7A20` reads its rectangle from the object at `+0x18`, its texture rectangle from the object at `+0x28` and its texture from `+0x20`, laid out as in `0x001D72F0`, and opens and closes the scene the same way.<br>• On the batcher it calls `0x001B1910`, then `0x001D8600(object)`, `0x001B2490(4)` and `0x001B2410` with the same arguments. Each vertex takes its alpha dword `+0x1C` from the dword `+0x28` of what `0x001D8A60()` answers, and the rotation is `0x001D8790(0x001D8A60(), angle, the four vertices)`. | `0x001D7A44`-`0x001D7A65`, `0x00199780`<br>`0x001D8600`<br>`0x001D8790`<br>`0x001B06D0`, `0x001B03D0`<br>`0x001D7A6B`-`0x001D7B31`<br>`0x001D7B35`-`0x001D7B44`, `0x001D7D90`-`0x001D7D9D`<br>`0x001D7B49`-`0x001D7BB5`<br>`0x001D7CA1`-`0x001D7CBB`<br>`0x001D7D46`-`0x001D7D57` |
| 5 | `0x00183070` dismisses it: it zeroes the start time, clears the armed byte and, unless a fade-out already runs, starts one. | `0x001D8770` |

   The actor drive pass `0x0025D9E0` calls it, and so do
   eight functions of the script layer: six command handlers, among them those of `fadesync` (`0x00B9`,
   `0x0033F4C0`) and `calltelepoeffect` (`0x333`, `0x00344170`), and `0x0035B840` and `0x00473E60`, which the
   handlers `0x00356460` (`0x368`) and `0x0034EA10` (`0x5A3`) call
   ([native commands](../Scripts-And-Script-Commands/native-commands.md)).

A load shorter than 5 s therefore never shows the icon.

`0x001D8AB0(page, dt)` first runs `0x001D8700`¹ and stops when the shown byte is then clear².
`0x001D8700` does nothing while the armed byte is clear³; the pass that finds the start time 0 stores the
time as a float and returns⁴; a later pass compares the time since the stamp with the delay `+0x38`⁵ and, at or past it, writes the word 1 at `+0x1C` (shown 1, armed 0, `0x001D8752`), 0 in the fade timer
`+0x20` and 0 in the fading-out byte `+0x24`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D8AC1` |
| ² | `0x001D8AC6` |
| ³ | `0x001D870D` |
| ⁴ | `0x001D872B` |
| ⁵ | `0x001D874C` |
| ⁶ | `0x001D8758`, `0x001D875F` |

</details>

After `0x001D8690` the update does not test the shown byte again, so the pass that ends a fade-out still advances and
draws. It converts `dt` (a double) to a float, adds it to the timer¹ and, widened again, to the f64 clock², stores the angle at `+0x18`³ and hands it to `0x001D7A20` with the layout object `[0x01F82CD0]`⁴ as the receiver⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D8AE8` |
| ² | `0x001D8AF1` |
| ³ | `0x001D8AFE` |
| ⁴ | `0x001D8210` |
| ⁵ | `0x001D8B03`-`0x001D8B0E` |

</details>

`0x001D89D0` hands the test that `0x01F82CD8` is null to the return stub `0x0016D6A0`¹ and stores nothing
while the pointer is set². Otherwise it takes `0x00210EC0(0x40)`; on a non-null block it writes the
vtable `0x00900390` (RTTI `LoadingPage`), zeroes `+0x08`, `+0x10`, `+0x18`, the word `+0x1C`, `+0x20`, the byte
`+0x24` and `+0x28`, stores 0.033 at `+0x2C`, 8 at `+0x30`, 0.264 at `+0x34` and 5.0 at `+0x38`³, and stores and returns the pointer⁴; a failed allocation stores and returns
0⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D89E4` |
| ² | `0x001D89F0` |
| ³ | `0x001D8A04`-`0x001D8A3A` |
| ⁴ | `0x001D8A41` |
| ⁵ | `0x001D8A4E` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

### The statics at 0x01F7F490

These cells sit in the static block at `0x01F7F490`; each row names the cell's own address first.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x38` | `void*` | containerCell | 0x01F7F4C8: the 0xC0-byte object the init burst 0x0017D4C0 builds (0x0017D4FC-0x0017D524) with 0x001A16E0, which runs 0x001A1500(object, 5000, 0): an EASTL vector of 16-byte elements at +0x00 grown to 5,000, two EASTL sets at +0x20 and +0x58, a lock at +0x90 and the byte +0xB8 = 0; no instruction reads the cell back |
| `+0x40` | `void*` | immediateTarget | 0x01F7F4D0: the 0x10-byte GeometryRenderTargetImmediate (vtable 0x008F5F28, RTTI) that 0x001A17D0 builds in the init burst, its +0x08 pointing at itself (0x0017D51F-0x0017D547). 0x001FB810(node, n) calls its +0x08's slot 0, 0x001F48B0, which wraps the command node[0] in a 0x28-byte GeometryInstanceOrderedObject from the ring allocator +0x30 and files it on [0x01F7F5E0] (0x001F48DE-0x001F4940); 0x001FB830 runs 0x001A1850, which with a render manager (0x00189120) wraps node[0] the same way and calls the new object's slot 1 with the manager's +0x08, and otherwise calls slot 0 of the object at its own +0x08 with 0x40 (0x001A186F-0x001A190E). 0x0020E630(node, kind) submits through it (0x0020E63C-0x0020E66A) |
| `+0x48` | `void*` | sceneBracket | 0x01F7F4D8: the 0xA0-byte object 0x001B24D0 builds in the init burst (0x0017D542-0x0017D565) that brackets each effect layer (Effect element runtime): 0x00862C10 opens a layer with 0x001B2530, which stores the pass id at +0x90 and the layer at +0x94; 0x00862C30 closes it with 0x001B2600; 0x00862BF0, 0x00862C00 and 0x00862C40 return the two words |
| `+0x74` | `u32` | earlyWaterDraw | 0x01F7F504: the area's mEarlyWaterDraw setting, 1 when the scene config holds 1 (0x001C913A-0x001C9146 through 0x00182FE0); MainLoop_Draw reads it (0x0017FE20 at 0x0022B0ED); while [0x01FD49E8] is non-zero it draws the "Water effect" pass (0x0017F330, 0x00180A30) right after effect layer 3 when this is set (0x0022B40E-0x0022B431), and otherwise later in the frame when [0x01DF08F4] (0x0017FE10) is also non-zero (0x0022B462-0x0022B48A) |
| `+0x78` | `u32` | nextRenderKey | 0x01F7F508: the key the next render record takes: each presentation set-up stores its model entry's id (entry +0x14) here just before 0x0042FB80 creates the render record (0x002E2980, 0x002E334D, 0x002EE2B3, and 0x003EB2DE through 0x002ED4E0; the monster viewer's loader stores 0x02164210 at 0x002EE55F) and sets it back to 0 after (0x002E299D, 0x002E3360, 0x002EE2C5, 0x002EE57E, 0x003EB2EF); the record's initialiser 0x00420480 copies it, when not 0, into the render record's key +0x6B0 (0x00420636-0x00420640) |
| `+0x7C` | `u8` | opaquePosted | 0x01F7F50C: once-per-frame latch of the RenderOpaqueObj command: 0x0017F070, called by MainLoop_Draw (0x0022B38F), posts the command on the render command vector (0x0018C580) only while this is 0 and the vector exists, and sets it to 1 (0x0017F074-0x0017F09A); 0x0017F270 (0x0022B331) clears it with +0x7D |
| `+0x7D` | `u8` | mapOpaquePosted | 0x01F7F50D: the same latch for the RenderMapOpaqueObj command, posted by 0x001809A0 (0x001809A4-0x001809CA; Map art); while it is set, +0x7E is 0 and the map-art context's +0x419 is 0, the map command's draw 0x001F3570 draws the characters' opaque objects before the map's (0x001F3586-0x001F35D0) and RenderOpaqueObj's draw 0x001F36B0 leaves them out (0x001F36B9-0x001F36D7) |
| `+0x7E` | `u8` | charsWithOpaque | 0x01F7F50E: set to 1 by the effect group draw 0x0024D370 when the open layer [0x01F7F4D8] + 0x94 (read by 0x00862BF0) is 2 (0x0024D451-0x0024D45E, through 0x00183060, which stores 1 when its argument is not 0, 0x00183060-0x00183062); a group whose +0x36A has bit 0x1 reaches that test only when 0x003AA2E0(0), called at 0x0024D448, answers non-zero (0x0024D419-0x0024D44F), and a group without the bit reaches it at once (0x0024D420); MainLoop_Draw clears it on a pass whose first argument is not 1 (0x0022B10D-0x0022B14D). While it is set both opaque draws leave the characters to RenderOpaqueObj (0x0017FE50 at 0x001F3586 and 0x001F36B9) |
| `+0xAC` | `f32` | parkedCubemapIntensity | 0x01F7F53C: mCubemapIntensity parked while the Bestiary's monster viewer is open: 0x001846F0 (0x0057025A) copies 0x02CB8138 here and zeroes 0x02CB8138 (0x001846FD-0x00184710); 0x001846B0 copies it back (0x001846C6-0x001846CE) |
| `+0xC0` | `f32[16]` | flareMatrix | 0x01F7F550: the lens-flare pass's corner matrix: 0x0017ED50 multiplies each row of the matrix it is given by the render manager's matrix +0x6C8 (0x0017E7E0 at 0x0017EDE4-0x0017EE20, `out[j] = in[0] * M[0][j] + in[1] * M[1][j] + in[2] * M[2][j] + in[3] * M[3][j]` for each row `in` and `M` at +0x6C8, 0x0017E7E4-0x0017E8D5) and stores the four rows here (0x0017EE41-0x0017EF01), returning this address (0x0017EE3A); its only caller 0x00376470 transforms the flare's corners by it (0x00202D70 at 0x00376843-0x00376850; Lens flares) |

### The main loop cells at 0x02064AA0

These cells sit in the static block at `0x02064AA0`, the main loop cells of [Frame update order](frame-update-order.md); each row names the cell's own address first.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x04` | `u32` | bootStubResult | 0x02064AA4: written once at boot by 0x0022A0B0 with the result of 0x005C5230, which returns 0 (0x0022A0BB-0x0022A0C0; Startup constants); read by no function |
| `+0x33` | `i8` | battleRuntimeMode | 0x02064AD3: the main state 0x0022A580 dispatches on (Frame update order): 0 start-up 0x0022B6E0, 1 title and loading 0x0022B7E0, 2 the field frame 0x0022A770 (also any other value), 3 the full menu 0x0022B8C0, 4 the capture before a menu 0x0022AF50, 5 the capture-backed frame 0x0022BC20, 6 a second capture 0x0022B000. 0 at boot (0x0022A1A0); the handlers move it on (0x0022B74E to 1, 0x0022B85B to 2, 0x0022AFF2 to 3, 0x0022B097 to 5, 0x0022BB81 and 0x0022BDC5 to 2); 0x00229F00 sets it and 0x00229EA0 returns it |
| `+0x34` | `f32` | bootOne | 0x02064AD4: 1.0, stored once at boot (0x0022A190); read by no function |
| `+0x44` | `u32` | drawSkipped | 0x02064AE4: 1 when MainLoop_Draw returned at once on the skip request 0x01FD4A70, clearing the request (0x0022B196-0x0022B1A4); the field frame clears it before each draw (0x0022A824, r12d = 0 from 0x0022A78B). While it is set the next draw runs 0x00182370 in place of the GS register batch (0x0022B1C0-0x0022B1D2) |
| `+0x48` | `u32` | monsterShown | 0x02064AE8: 1 while the Bestiary's monster viewer shows a monster in the full menu frame (0x00181DD0 at 0x0022BA5D, set at 0x0022BA66); on the first frame without one 0x0022B8C0 clears it and runs 0x00314370(1) and 0x0036F510 (0x0022BA9A-0x0022BAB2) |
| `+0x4C` | `u32` | endOfPassCallback | 0x02064AEC: the end-of-pass callback word: 0x0022A580 tests it as a dword after the state handler and, when it is set, calls the compiled-out hook 0x0016D6A0 (a bare ret, 0x0022A73A) and clears it (0x0022A731-0x0022A73F); nothing is called through the word; no instruction stores a non-zero value |
| `+0x54` | `u8[3]` | vuClipFlags | 0x02064AF4: the emulated VU1 clip flags, four 6-bit judgements: each clip step in the VU1 programs shifts the word left by 6, clears its top byte +0x57 and sets the bits 0x3F from comparing x, y and z with +w and -w (0x00476506-0x0047650D, 0x00476635-0x004766BC); the programs read its low word (0x00476622, 0x004766C3) |
| `+0x57` | `u8` | vuClipTop | 0x02064AF7: the top byte of the clip word at +0x54, cleared after every 6-bit shift so the flags keep 24 bits (0x0047650D, 0x00476641) |
| `+0x5C` | `u32` | vuRandomOn | 0x02064AFC: the switch of the emulated VU1 random generator: while it is 0, 0x004B97F0, 0x004B9C50, 0x004B9CA0 and 0x004B9CF0 return 1.0 without stepping the seed 0x01E02828 (0x004B97F0-0x004B9801, 0x004B9C50-0x004B9C68); 26 VU1 programs set it (37 stores: 0x0047C6B4 and 0x004884F3, for example, store 1; 0x00482B24 and 0x004EC23A store a register) and read it (105 reads, such as 0x0047C8EE, 0x0048347D, 0x004D47C7 and 0x004EC8FE) |

### The device-check pane

The pane is the `0xD0`-byte widget kept at `0x02CA99D0` with procedure `0x0057E8D0` that the save and load screen
`0x00582860` builds. On message 1 the procedure keeps the pane at `0x02CA99D0`, zeroes `+0xC8` and `+0xC0`, attaches it
with `0x00244960([0x0208EA28], pane)`, runs `0x00247870(pane, 0)` and gives it the priority `0x00247930(pane, 0x64)`, and
returns 0¹. Message 18 clears `0x02CA99D0` and returns 0²; any other
message goes to `0x005C5230`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0057E901`-`0x0057E93D` |
| ² | `0x0057E8F2`-`0x0057E900` |
| ³ | `0x0057E8E8`-`0x0057E8ED` |

</details>

`DeviceCheckPane` (`0xD0` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[192]` | header | the widget header, written by the constructor `0x002465F0` (Widgets, The header); procedure `0x0057E8D0` |
| `+0xC0` | `u32` | flags | bit `0x2`: the device check runs in save mode, bit `0x1` of `0x0057EA40`'s second argument (`0x0057EAAD`-`0x0057EAC2`); 0 at construction (`0x0057E914`) |
| `+0xC4` | `u8[4]` | pad0C4 | read and written by no function; nothing fixes its width |
| `+0xC8` | `void*` | controller | the first argument of the device check `0x0057EA40`, the save and load screen that runs it (`0x0057EAB4`); 0 at construction (`0x0057E90A`) |

### The application object

The application object and its parts are laid out as follows.

GameApplication  (static, `0x01F7E350`, `0x1140` bytes; base Phyre::PFramework::PApplication):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0000` | `void*` |  | vtable `0x008C5760` |
| `+0x0027` | `u8` |  | base byte written by slot 14 |
| `+0x0048` | `f64` |  | frame delta, read by the tick |
| `+0x0090` | `...` |  | passed to the render manager's constructor; with `+0x0E8` |
| `+0x00E8` | `...` |  | passed to the render manager's constructor; with `+0x090` |
| `+0x0D24` | `i32` |  | viewport width |
| `+0x0D28` | `i32` |  | viewport height |
| `+0x1130` | `void*` |  | slot 2's first argument |
| `+0x1138` | `i32` |  | slot 2's second argument |
| `+0x113C` | `u8` |  | startup latch: 0 until the init job finishes, 1 after |
| `+0x113D` | `u8` |  | run-once guard of the frame tick |

Vtables:

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x008C5760` | `...` |  | GameApplication, 31 slots (table above) |
| `0x01CB2508` | `...` |  | Phyre::PFramework::PApplication, 31 slots; RTTI locator `0x01D3E310`, named by the qword at `0x01CB2500` |

Globals:

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x01F7E340` | `void*` |  | `0x80`-byte object built by the init job |
| `0x01F7F4B0` | `f64` |  | the frame delta published by the pump |
| `0x01F7F4B8` | `u32` | second pass flag (0x0017D706, 0x0017D846; 0x0017D980) |  |
| `0x01F7F4C0` | `...` |  | the small objects of the init burst; with `0x01F7F4C8` and `0x01F7F4D0` and `0x01F7F4D8` and `0x01F7F4E0` |
| `0x01F7F4C8` | `...` |  | the small objects of the init burst; with `0x01F7F4C0` and `0x01F7F4D0` and `0x01F7F4D8` and `0x01F7F4E0` |
| `0x01F7F4D0` | `...` |  | the small objects of the init burst; with `0x01F7F4C0` and `0x01F7F4C8` and `0x01F7F4D8` and `0x01F7F4E0` |
| `0x01F7F4D8` | `...` |  | the small objects of the init burst; with `0x01F7F4C0` and `0x01F7F4C8` and `0x01F7F4D0` and `0x01F7F4E0` |
| `0x01F7F4E0` | `...` |  | the small objects of the init burst; with `0x01F7F4C0` and `0x01F7F4C8` and `0x01F7F4D0` and `0x01F7F4D8` |
| `0x01F7F598` | `void*` |  | render manager (`0xDD8`) |
| `0x01F7F5D0` | `void*` | camera pair (0x270) |  |
| `0x01F7F5D8` | `void*` | running byte (3) |  |
| `0x01F7F5C0` | `void*` |  | the camera pair's `+0x08` (`0x0018A620`() + 8), stored once by `0x00189CE0` (`0x00189D63`) under the thread-safe static guard `0x01F7F5C8` (`0x008092FC`, `0x0080929C`); no instruction names it after that store |
| `0x01F7F5E0` | `...` |  | the object reset on the `0x01FD4A88` path |
| `0x01F7F5E8` | `...` |  | the vector emptied on the `0x01FD4A88` path |
| `0x01F810F0` | `void*` |  | pause flag (1 byte) |
| `0x01F810F8` | `void*` | AsyncJobManager | (`0x158` each); with `0x01F81100` |
| `0x01F81100` | `void*` | AsyncJobManager | (`0x158` each); with `0x01F810F8` |
| `0x01F81160` | `void*` | AsyncLoadManager |  |
| `0x01F81168` | `void*` |  | map-art context (`0x520`) |
| `0x01F81170` | `void*` |  | the map-art context's PhyreEngine cluster (`0xA0`) |
| `0x01F81218` | `void*` |  | movie player (`0xBB8`; a PCameraPerspective at `+0x5A0`) |
| `0x01F81240` | `void*` | model asset cache (0x238) |  |
| `0x01F81248` | `void*` |  | recycle queue (`0x108`) |
| `0x01F81258` | `void*` | procedural-texture context (0x1B8) |  |
| `0x01F81260` | `void*` | SaveloadManager | (`0xA78`) |
| `0x01F81270` | `void*` | MultipleDebugDisplay (0x4670) |  |
| `0x01F82CE0` | `void*` |  | screen fade (`0x38`) |
| `0x01F82D30` | `u8` | second-pass latch pair: armed by 0x001E0550 (which | with `0x01F82D31` |
| `0x01F82D31` | `u8` | second-pass latch pair: armed by 0x001E0550 (which | with `0x01F82D30` clears `0x01F82D30`), set by `0x001E0560`, both cleared by `0x001E0590`, `0x01F82D31` also by `0x001E0580` |
| `0x01FD4A68` | `u32` |  | written by the main state machine; gates the callback ring and the pass count |
| `0x01FD4A88` | `u8` |  | the reset-then-pump request |
| `0x02064AA0` | `u32` | the pump mode |  |
| `0x02064AD0` | `u8` | game step count |  |

`LoadingPage`, `0x40` bytes at `[0x01F82CD8]`¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001D89D0` |

</details>

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | vtable | `LoadingPage` (`0x00900390`, one slot: the deleting destructor `0x001D8660`) |
| `+0x08` | `f32` | start | time the arming was stamped, 0 while idle |
| `+0x10` | `f64` | clock | seconds shown |
| `+0x18` | `f32` | angle | clock × π |
| `+0x1C` | `u8` | shown | the icon draws |
| `+0x1D` | `u8` | armed | waiting for the delay |
| `+0x20` | `f32` | fadeTimer | seconds into the fade |
| `+0x24` | `u8` | fadingOut | the fade runs out |
| `+0x28` | `i32` | alpha | 0 to 255 |
| `+0x2C` | `f32` | one eighth of fadeTime | 0.033 (`0x3D072B02`), stored once by `0x001D89D0` (`0x001D8A25`); read by no function. The object is reached only through `0x01F82CD8`, which only `0x001D89D0` (its tests and stores) and the getter `0x001D8A60` name; the getter's callers hand it to `0x001D8AB0`, `0x001D8770`, `0x001D8A90` and `0x001D8790` or read `+0x28` (`0x001D7CB8`), and the fields those read are `+0x08`, `+0x10`, `+0x1C`, `+0x1D`, `+0x20`, `+0x24`, `+0x28`, `+0x34` and `+0x38`; the vtable's one slot `0x001D8660` only rewrites the vtable and frees the block |
| `+0x30` | `i32` | the count 8 | 8, stored once by `0x001D89D0` (`0x001D8A2C`); read by no function, for the same reason as `+0x2C` |
| `+0x34` | `f32` | fadeTime | 0.264 |
| `+0x38` | `f32` | delay | 5.0 |

### The render manager

The render manager (`0xDD8` bytes at `[0x01F7F598]`, built by `0x00184F20`, its render targets made by the installer `0x00186CD0` through `0x001EE040(width, height, format, samples)`): the fields below are the ones the manager's functions use beyond those named above.

`0x001EE040(width, height, format, samples, flag5, flag6)` builds the `0xA0`-byte factory at `0x01F82E50` on first use
(`0x00584740(0xA0)`, `0x00633040`; `0x001EE06E`-`0x001EE09B`). The texture is `0x0063A990(factory, 1, 0x02CBB900, 0)`, sized by
`0x0060DD70(texture, width, height, format, 0)`. Bit `0x2` of its `+0x18` follows the sixth argument; after
`0x00610990(texture)` bit `0x200` follows the fifth¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EE0A2`-`0x001EE0FF` |

</details>

The target is the qword `+0x60` of what `0x006394E0(factory, 1, 0x02CB76A0, 0)` answers, set up by
`0x00615C90(target, texture)`. The samples argument goes to the target's byte `+0x09` and bit `0x1` of its `+0x0C` is
set; the target is returned¹. A null answer of `0x006394E0`, or a null `+0x60`, skips `0x00615C90`² but not those two stores, which then write through a null pointer.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001EE106`-`0x001EE156` |
| ² | `0x001EE120`-`0x001EE138` |

</details>

`RenderManager` (`0xDD8` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `u8[2]` | pendingRequests | two request bytes the pass list `0x00187950` serves at its end (`0x001885DB`-`0x001885F5`): byte `+0x00` (set to 1 by `0x0017D120`, the application's slot 10, by `0x001825A0` and by the installer `0x00186CD0` at `0x00187191`) runs `0x00188B10`, which clears both (`0x00188B22`); otherwise byte `+0x01` (set by `0x00189520`(manager, n) with the new multisample count at `+0xDC8`, `0x00189520`-`0x00189524`) runs `0x00188DA0`, which clears it (`0x00188DA6`) and calls the method at `+0x10` of the vtable of the object at `+0x08` (`0x00188DB4`) and `0x00610330` on that object (`0x00188DBB`), hands the count `0x02CB8084` to `0x001EE180` for the targets `+0xB28`, `+0xB18`, `+0xB20` and `+0xB60` (`0x00188DCD`, `0x00188DED`, `0x00188DFF`, `0x00188E11`), sets `+0xB08` to `+0xB28` (`0x00188DE0`), chooses `+0xB58` (`0x00188E16`-`0x00188E38`), calls `0x001F16C0`(`+0xB10`, the chosen target) (`0x00188E49`) and ends in `0x00193930` with the answer of `0x00193D50`() (`0x00188E4E`-`0x00188E5B`); while `+0x01` is set the pass list publishes `+0xDC8` to `0x01DF0900` (`0x00187A6D`-`0x00187A7A`); 0 from the constructor `0x00184F20` (`0x00184F43`) |
| `+0x002` | `u8` | frameDone | set to 1 by `0x00183260` (`0x00183273`) and by the installer (`0x00187194`), cleared at the end of each pass list (`0x001885FA`); `0x00187540` returns it to the frame pump; 0 from the constructor (`0x00184F48`) |
| `+0x018` | `u32` | settingD50 | the settings object's `+0xD50` ([`0x02EA5368`] through `0x00796E20`), copied by the installer `0x00186CD0` (`0x00186D42`-`0x00186D4D`); every test of it sits behind `0x005C5230`, which returns 0 (`0x005C5230` xor eax, eax), so it decides nothing (`0x00186139`-`0x00186142`, `0x00186420`-`0x00186429`, `0x00186EC8`-`0x00186ED1`, `0x00187FA8`-`0x00187FB5`, `0x0018848C`-`0x00188495`); 0 from the constructor (`0x00184F56`) |
| `+0x01E` | `u8[2]` | span001E | the two bytes between the bank selector `+0x1D` and the first camera block `+0x20` |
| `+0xAE4` | `i32` | viewportX | x of the saved viewport: `0x00188AC0` hands `+0xAE4`, `+0xAE8`, `+0xAEC` and `+0xAF0` to the device's viewport setter `0x0060F6B0` as x, y, width and height when `+0xAE0` is non-zero (`0x00188AC4`-`0x00188AF7`); called from `0x001F29E0` (`0x001F29F8`) |
| `+0xAE8` | `i32` | viewportY | y of the saved viewport (`0x00188ADA`) |
| `+0xAEC` | `i32` | viewportWidth | width of the saved viewport (`0x00188AD3`) |
| `+0xAF0` | `i32` | viewportHeight | height of the saved viewport (`0x00188ACD`) |
| `+0xB00` | `u8[8]` | span0B00 | the eight bytes between the qword `+0xAF8` and the render-target table `+0xB08` |
| `+0xB08` | `void*` | sceneTarget | the scene render target in use, element 0 of the target table `+0xB08`-`+0xB28` that `0x001867B0` and `0x00186910` index with `+0xC30` (`0x001867B6`, `0x0018695D`); the installer sets it to `+0xB28` (`0x00186E0D`-`0x00186E14`), the pass list resets it to `+0xB28` (`0x00187A33`-`0x00187A3A`, `0x00188606`-`0x0018860D`), `0x00188B10` and `0x00188DA0` copy `+0xB28` into it (`0x00188B83`-`0x00188B8A`, `0x00188DD2`-`0x00188DE0`) and `0x00189530` picks `+0xB28` or `+0xB30` by its flag (`0x0018953B`, `0x0018954A`) |
| `+0xB10` | `void*` | targetB10 | element 1 of the target table: a screen-size render target made by `0x001EE040` (`0x00186E1B`-`0x00186E57`) in format `0x02CF7480`, or `0x02CF76E8` when the settings byte `+0xD48` is set; `0x001867C0` returns it |
| `+0xB18` | `void*` | targetB18 | element 2 of the target table: a screen-size render target with the multisample count `0x02CB8084` (`0x00186E5E`-`0x00186E8D`); `0x00188DA0` re-applies the count to it (`0x00188DD9`-`0x00188DED`); `0x001867A0` returns it |
| `+0xB28` | `void*` | targetB28 | element 4 of the target table: the screen-size multisampled scene target (sample count from the settings' `+0xD3C`, format by its `+0xD48`; `0x00186D37`-`0x00186DD6`); `0x001868F0` returns it for a non-zero argument (`0x001868F4`); `0x00188DA0` re-applies the count (`0x00188DC6`) |
| `+0xB30` | `void*` | targetB30 | the screen-size single-sample counterpart of `+0xB28` (`0x00186DDD`-`0x00186E06`); `0x001868F0` returns it for 0 (`0x001868FC`) |
| `+0xB38` | `void*` | targetB38 | a render target the installer makes only when `0x005C5230`() is non-zero and `+0x18` is 0 (`0x00186EC8`-`0x00186F03`); `0x005C5230` returns 0, so the installer skips it; read by `0x00188730` (`0x001888A8`) and `0x001893C0` (`0x001893F4`) |
| `+0xB48` | `void*` | pingTargetA | first of the screen-size targets the getters index with `+0xDD0` (`0x00186FC4`-`0x00186FED`): `0x00186840` and its siblings return [`+0xB48` + 8 * index], or [`+0xB50` + 8 * index] when `+0xDBB` is set and `0x0017F280` agrees (`0x00186862`-`0x0018688A`) |
| `+0xB50` | `void*` | pingTargetB | second of those targets (`0x00186FF4`-`0x0018701D`), element 1 of the `+0xB48` pair and element 0 of the `+0xB50` pair (`0x00186875`, `0x001869EC`) |
| `+0xB58` | `void*` | resolveTarget | the target in use from the pair `+0xB60` (multisampled) and `+0xB68`: `+0xB60` while `+0xDB9` is clear and `+0xDBA` set, else `+0xB68` (`0x00187A41`-`0x00187A66`, `0x00188C22`-`0x00188C44`, `0x00188E16`-`0x00188E38`); the installer starts it at `+0xB60` (`0x00186FB6`-`0x00186FBD`); `0x00186660` returns it |
| `+0xB70` | `u8[8]` | span0B70 | the eight bytes between the target `+0xB68` and the target `+0xB78` |
| `+0xB78` | `void*` | viewportTarget | a render target at the viewport size `+0xAD8` x `+0xADC`, or 3840 x 2160 when the boot byte `+0xDB8` is set or `+0xC30` is 3 (`0x00187024`-`0x00187077`); `0x00186A80` returns it; the target rebuild `0x00188B10` resizes it to the fit size `0x00182EB0` x `0x00182E80` (`0x00188C85`-`0x00188C9D`) |
| `+0xB88` | `u8` | byte0B88 | the byte after the qword `+0xB80`, before `+0xB89` |
| `+0xB89` | `u8[7]` | span0B89 | the seven bytes between the byte `+0xB88` and the target array `+0xB90` |
| `+0xB90` | `void*[10]` | fixedTargetsA | ten fixed-size render targets the installer makes from the size table `0x008C5D80` (50 x 60, 100 x 60, 150 x 60, 200 x 60, 360 x 60, 960 x 60, 1920 x 108, 1920 x 220, 1920 x 540, 1920 x 1080; `0x00187090`-`0x001870C2`); `0x00186800` returns entry i, the last for i of 10 or more (`0x00186800`-`0x00186810`) |
| `+0xBE0` | `void*[10]` | fixedTargetsB | a second set of ten targets of the same sizes (`0x001870AE`-`0x001870D4`); `0x001867E0` returns entry i, the last for i of 10 or more (`0x001867E0`-`0x001867F0`) |
| `+0xCD5` | `u8[3]` | span0CD5 | the three bytes between the byte `+0xCD4` and the capture state `+0xCD8` |
| `+0xCDC` | `u8[4]` | span0CDC | the four bytes between the capture state `+0xCD8` and the capture colour target `+0xCE0` |
| `+0xCE0` | `void*` | captureColourTarget | the colour target `0x00188730` binds while the capture state `+0xCD8` is 1 (`0x00188748`-`0x00188788`), the width `+0x28` and height `+0x2C` of its texture (the target's qword `+0x00`, read while its byte `+0x08` is 0) giving the viewport (`0x0018879B`-`0x001887D8`); 0 from the installer (`0x001870FF`) |
| `+0xCE8` | `void*` | captureDepthTarget | the depth target `0x00188730` binds with it (`0x0018876A`-`0x00188796`); 0 from the installer (`0x00187106`) |
| `+0xCF4` | `u8[4]` | span0CF4 | the four bytes between the capture width `+0xCF0` and the capture buffer `+0xCF8` |
| `+0xD00` | `f32` | clearArg0 | first of the four float arguments of the last FastClearObj command, kept by `0x00185CD0` (`0x00185D01`) before it forwards them to `0x0018B710` (`0x00185D71`); called from `0x00182280` (`0x001822E6`); 0 from the installer (`0x0018717C`) |
| `+0xD04` | `f32` | clearArg1 | second FastClearObj argument (`0x00185D0A`) |
| `+0xD08` | `f32` | clearArg2 | third FastClearObj argument (`0x00185D13`); 0 from the installer (`0x00187183`) |
| `+0xD0C` | `f32` | clearArg3 | fourth FastClearObj argument (`0x00185D1B`) |
| `+0xD11` | `u8[3]` | span0D11 | the three bytes between the byte `+0xD10` and the float `+0xD14` (5.0 from the constructor) |
| `+0xD19` | `u8[47]` | span0D19 | the 47 bytes between the byte `+0xD18` and the byte `+0xD48` |
| `+0xD48` | `u8` | byte0D48 | the byte after the 47-byte span `+0xD19`, before `+0xD49` |
| `+0xD49` | `u8[19]` | span0D49 | the 19 bytes between the byte `+0xD48` and the byte `+0xD5C` |
| `+0xD5D` | `u8[67]` | span0D5D | the 67 bytes between the byte `+0xD5C` and the dword `+0xDA0` |
| `+0xDA8` | `u32` | captureStep | set to 6 by the 4K capture driver `0x00187860` when it moves from state 1 to 3 and from 3 to 4 (`0x0018789B`, `0x001878BD`) |
| `+0xDC6` | `u8[2]` | span0DC6 | the two bytes between the byte `+0xDC5` and the pending multisample count `+0xDC8` |
| `+0xDCD` | `u8[3]` | span0DCD | the three bytes between the byte `+0xDCC` and the dword `+0xDD0` |
| `+0xDD4` | `u8[4]` | span0DD4 | the last four bytes of the `0xDD8`-byte manager, after the dword `+0xDD0` |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| object size | `0x1140` = 4,416 bytes, the immediate of the sized delete in slot 0 |
| archive path | `"../FFXII_TZA.vbf"` after `"../../.."` |
| icon resource id | `0x9CA5` in the static initialiser |
| vtable | 31 slots; 18 overridden, 10 inherited, 3 stubs |
| base RTTI | `.?AVPApplication@PFramework@Phyre@@` at `0x01F47628` |
| singleton classes | `AsyncJobManager`, `AsyncLoadManager`, `Phyre::PCameraPerspective` (the movie player's camera), `SaveloadManager`, `MultipleDebugDisplay`, from the vtables their constructors install |
| procedural-texture context | loads `./GameData/D3D11/ArtData/map/proceduralTexture/proceduralTexture_D3D11.ah` and `proceduralTextureConfigs.txt` |

</details>

## Operations

At start: the framework calls slot 2 (mount), slot 3 (device and the init job); the job builds the
managers and closes the latch. Every frame: the framework calls slot 4 (the pump, the game step,
the frame end), slot 7 (input) and slot 8 (render), each gated on the latch. Slots 21 and 22 store
and read back the pause byte; slots 23 and 24 scale the framework's time by `0x0017E440()`.
`0x0017E440` returns the dword `+0x10D4` of the console object `0x001D50D0()` converted to a float, or the float at
`0x008C5A98`, 640.0, when there is no object¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017E444`-`0x0017E463` |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

The latch and the run-once byte; the thirteen singleton pointers and the objects behind them; the
published frame delta and the second-pass flag; the pump mode and the game-step count.

### The cut-name strings

The cutscene bookkeeping of `0x001CC600` keeps two static EASTL strings (`+0x00` begin, `+0x08` end, `+0x10`
capacity end), which start-up initialisers build empty and `atexit` destructors free:

- `0x01F81358`, the current cut name (initialiser `0x0015C560`, destructor `0x008A69F0`): `0x001CC600` reads its end
 ¹ and rebuilds it as `"Cut "` plus the count through `0x001A5760`². `0x001CC800`³, `0x001CC920`⁴ and the cutscene scene-config reader `0x001C3D50`⁵ pass it to the
  scene-map lookup `0x001FF6B0`, which compares names in `0x001FF4F0`.
- `0x01F81338`, the previous cut name (initialiser `0x0015CB10`, destructor `0x008A6BF0`): `0x001CC600` assigns the current
  name to it through `0x001A5760`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001CC622` |
| ² | `0x001CC715` |
| ³ | `0x001CC843`, `0x001CC890`, `0x001CC8C8` |
| ⁴ | `0x001CC94F` |
| ⁵ | `0x001C3E9F` |
| ⁶ | `0x001CC630` |

</details>

`0x001A5760` (assign) and `0x001A52A0` (grow), which it calls, reach the fields through the string's address.

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F81348` | `void*` | 0 (zero-filled tail of `.data`) | `+0x10` capacity end of the previous cut name `0x01F81338` | `0x0015CB10` (`0x0015CB2E`, `0x0015CB99`, `0x0015CBBE`); `0x001A52A0` (`0x001A537F`) | `0x001A52A0` (`0x001A52BB`, `0x001A534C`, `0x001A535E`); `0x008A6BF0` (`0x008A6BFD`) |
| `0x01F81360` | `void*` | 0 (zero-filled tail of `.data`) | `+0x08` end of the current cut name `0x01F81358` | `0x0015C560` (`0x0015C593`, `0x0015C5D9`, `0x0015C607`, `0x0015C624`); `0x001A52A0` (`0x001A538E`, `0x001A53D3`); `0x001A5760` (`0x001A57BC`) | `0x001A52A0` (`0x001A52C0`, `0x001A5318`, `0x001A53A0`, `0x001A53B7`, `0x001A53C5`, `0x001A53D3`); `0x001A5760` (`0x001A5774`, `0x001A5798`, `0x001A57BC`, `0x001A57C2`, `0x001A57CF`); `0x001CC600` (`0x001CC622`); `0x001FF4F0` (`0x001FF530`, `0x001FF59E`, `0x001FF60D`) |
| `0x01F81368` | `void*` | 0 (zero-filled tail of `.data`) | `+0x10` capacity end of the current cut name `0x01F81358` | `0x0015C560` (`0x0015C57E`, `0x0015C5E9`, `0x0015C60E`); `0x001A52A0` (`0x001A537F`) | `0x001A52A0` (`0x001A52BB`, `0x001A534C`, `0x001A535E`); `0x008A69F0` (`0x008A69FD`) |

No other instruction reaches these words: no other RIP-relative, image-base-relative or disp32 reference names them.

### The latch word

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F7F48C` | `u16` | 0 (zero-filled tail of `.data`) | `+0x113C` of the object `0x01F7E350`, the startup latch, with the run-once byte `+0x113D`; the initialiser clears both with one 16-bit store | `0x0015BC40` (`0x0015BC68`, 0); through the object, `0x0017D000` (`0x0017D074`, 1 in `+0x113C`) and `0x0017CCD0` (`0x0017CD31`, 1 in `+0x113D`) | through the object: `+0x113C` by `0x0017CCD0` (`0x0017CCD6`), `0x0017CE50` (`0x0017CE77`) and `0x0017D090` (`0x0017D094`); `+0x113D` by `0x0017CCD0` (`0x0017CD1E`) |

No other instruction has the displacement `0x113C` or `0x113D`.

</details>

## Modding notes

- Anything driving the application before the latch is set finds slots 4 and 8 returning at once
  and slot 7 serving only an open dialog.
- The archive path is relative, so relocating the executable away from the archive breaks the
  mount.
- Slot 5 is deliberately empty, not missing; a hook that expects an unimplemented slot there finds
  a thunk to the stub.
- A second pump pass runs only while `0x01F82D30` is set. `0x001E0560` sets it at the end of `0x0022A580`
 ¹ when `0x01F82D31` is armed, and `0x001E0550` arms that byte when the pacing predicate holds
 ². The game step then sees a delta of 0 on the second pass.
- The pause byte behind `0x01F810F0` is reached through `0x001997D0` (returns the pointer at `0x01F810F0`) and `0x00199780`
  (returns the byte). Its writers and readers:
  - `0x0017E720(flag)` stores `flag != 0` through `0x001997E0`³. Its only caller is the pause
    overlay `0x00229590`, which passes 0 at `0x002297B0` (after the policy-bit clears `0x002E1CA0` at `0x0022979C` and
    `0x002297A9`) and 1 at `0x002298C1` (after setting `0x01E027FC` = 1 at `0x002298B7`) ([pause screen](../Menus-And-HUD/pause-screen.md)).
  - The vtable slots 21 and 22⁴ read and write it too, each after `0x001997D0`'s null test
   ⁵.
  - `0x0017E4E0()` returns the byte⁶. The pre-dispatch step `0x0022A580` copies it to `0x02F974A0`
   ⁷ and, when `0x01FD4A68` is 0 (it stores 1 there in main states 4 and 6, 0 in the others,
    `0x0022A600`-`0x0022A632`), tests the copy at `0x0022A713`: clear, it runs `0x001E05E0()` and, when that is 0,
    `0x001832F0()`, before `0x00375B80(0)`; set, it goes to `0x00375B80(0)` at once.
  - The field frame `0x0022A770` runs `0x002506D0` only while the byte is set (`0x0022A8CA`,
    [frame update order](frame-update-order.md)). `0x002506D0` adds `0x00184950()` to `0x0208F570` only while the dword
    `0x02064AA0` is 0. It then calls `0x002481A0`, `0x00248030` on the root `0x0208EA48` alone, `0x00248190`, `0x002481C0`,
    `0x00244970` on the same root and `0x00250CA0`, and ends in `0x003676B0(1)`⁸.
  - The UI tick `0x00250540` first runs `0x00184960` with 1 or 2 (by `0x001EDE70()` and `0x00181DD0()`,
    `0x00250546`-`0x0025056B`) and then tests it at `0x00250570`-`0x00250577`. While the byte is set (paused) it runs only
    the short block `0x00250579`-`0x002505C4`: the `0x00184950()` add into `0x0208F570` when the pump's flag `0x02064AA0` is
    clear, `0x002481A0`, `0x00248030` and `0x00244970` on `0x0208EA48`, `0x00248190`, `0x002481C0`, `0x00250CA0`, then the tail
    `0x003676B0(1)`.
  - While it is clear the tick continues at `0x002505C9`: it adds 1 or 2 (by `0x001EDE70()` and `0x00181DD0()`,
    `0x00250546`-`0x00250565`) to `0x0208F570`, zeroes `0x020927DC`⁹, tail-jumps to `0x002508E0` when
    `0x00229EA0()` is 5¹⁰, and otherwise runs the full tick from `0x002505EF`.
  - The full tick is `0x003C9FD0(3)`, `0x00254CC0` (it does not read that 1 or 2), `0x002481A0`, `0x00248030`
    on each of the three
    objects `0x0208EA20`-`0x0208EA30` whose `+0x18` is non-null and on `0x0208EA40` and `0x0208EA48`, `0x00248190`,
    `0x002481C0`, `0x00244970` on the same objects, `0x00250CA0`, and the tail `0x00367200` of the 1 or 2¹¹,
    which ends the body; `0x002508D0` is a `ret` inside `0x002507C0`, not part of this tick.
  - Both paths of `0x00250540` call `0x002481A0`, the parity flip of `0x0208ED5C` ([widgets](../Menus-And-HUD/widgets.md)).
  - Two console drawers read it through `0x001997D0` and `0x00199780` directly: `0x001D7A20` draws nothing while it is set
    (`0x001D7A56`-`0x001D7A65` to `0x001D7DA2`), and the second-picture drawer `0x001D72F0` returns without drawing
    (`0x001D7319`-`0x001D7328` to its epilogue `0x001D7678`).
  - The pump `0x0017D6E0` reads the pointer at `0x0017D73B` only to hand it to `0x0016D6A0`, the compiled-out hook, which is a
    bare `ret`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0022A705` |
| ² | `0x0017D736` |
| ³ | `0x0017E728`, `0x0017E73B` |
| ⁴ | `0x0017CFD0`, `0x0017D170` |
| ⁵ | `0x0017CFD9` |
| ⁶ | `0x0017E4E4`-`0x0017E4F1` |
| ⁷ | `0x0022A67A` |
| ⁸ | `0x002506D4`-`0x0025071D` |
| ⁹ | `0x002505D0` |
| ¹⁰ | `0x002505EA` |
| ¹¹ | `0x002506BE` |

</details>

## Related

- [Startup constants](startup-constants.md): what `0x0022A0B0` fixes at boot.
- [Frame update order](frame-update-order.md): the main state machine `0x0022A580` and the field
  frame.
- [Class hierarchy](class-hierarchy.md): the RTTI the base class name comes from.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 1 call with 1 other topic</summary>

**Input gameplay** (explained on [force fight mode](force-fight-mode.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x002E1CA0`](../Controls-And-Input/action-availability.md) (on action availability) | is called by | [`0x00313A00`](../Controls-And-Input/action-availability.md) (on action availability) |

</details>

---

[Frame update order →](frame-update-order.md)
