[Home](../../README.md) / [PhyreEngine](README.md) / PhyreEngine application framework

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| PhyreEngine application framework: how the game process starts, runs its frames and shuts down | system | PhyreEngine | Engine framework | The PhyreEngine framework layer the game runs inside: the start-up function that brings up Steam, the settings, the single-instance mutex, the engine modules and the window, the run setup that calls the game's initApplication and initScene slots and starts the update thread, the per-frame update that calls the input, animate, resize and render slots, the window procedure's deferred requests, and the close, shutdown and restart paths. | 0x007A3770, 0x007980A0, 0x00792350, 0x02EA5368, 0x0079E520, 0x0079B300, 0x0079F150, 0x007A4190, 0x007A4250, 0x007A4310, 0x007A3110, 0x007A0340, 0x00793E8C, 0x0079C140, 0x0079D920, 0x00798FF0, 0x0079B160, 0x0079B190, 0x0079EDD0, 0x007A42D0, 0x007A42E0, 0x0017E030, 0x0017E050, 0x01CB2508, 0x01CB2480, 0x02EA5245, 0x02EA5220, 0x02EA5228, 0x02EA5230, 0x007A0180, 0x00799980 |

## What the player sees

Everything around the game itself: the one-instance check that refuses a second copy, the window and its switches
between windowed, borderless and full screen, alt-tab and minimise, the confirmation box when the window is closed
outside full-screen mode, and the restart after a display change that needs one. These come from PhyreEngine's
application framework (`Phyre::PFramework`), which owns the process, the window and the frame loop and calls the game
through the virtual slots of its application object.

## How it works

The game's application object is `GameApplication`, a static object whose class derives from
`Phyre::PFramework::PApplication`; its own slots (the archive mount, the frame tick, the init job) are
on [the game application page](../Engine-Core/game-application.md). This page covers the
framework side: what calls those slots, in what order and on which thread.

### Process start

The program's main function `0x007A3770` calls the framework start-up `0x007980A0` on both arms of its
`IsDebuggerPresent` test. The application object exists before that: `GameApplication`'s static
initialiser runs the `PApplication` constructor `0x00792350`, which stores the object's address in the
global `0x02EA5368`¹, sets the default size 1280 by 720 (`+0xD24`, `+0xD28`) and names the
object `PhyreFrameworkApplication`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00792550` |

</details>

The constructor stores the table `0x01CB2508` at `+0x00` and the table `0x00D497E0` at `+0x10`¹.
Its other defaults that are not 0 are -1 in the dword `+0x18`, 1 in the byte `+0x1C`, `0x18` in the dword `+0xD2C`, 8
in the qword `+0xD30`, 1 in the dwords `+0xD44` and `+0xD4C`, 2 in the dword `+0xD54`, 1 in the byte `+0x1128`, 2 in
the dwords `+0x0C` and `+0x08`, `0x400000` in the dword `+0xDB0` and `0x100000` in the dword `+0xDB4`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00792373`-`0x00792384` |
| ² | `0x00792388`-`0x0079238F`, `0x0079246D`-`0x007924AB`, `0x0079253D`-`0x00792565`, `0x007925A1`-`0x007925AB` |

</details>

The members are built in this order: `0x005DC2F0` on `+0xE8`, `0x00874320` on `+0x310`, `0x00874350(+0x380, +0x310)`,
`0x005CC8A0` on `+0xD70`, `0x005DBF80` on `+0xDA0`, `0x006331A0` on `+0xDC8` and `0x00792DD0` on `+0xE00`¹. After the last clears, `0x005CD0A0` runs on `+0xD70`². The address of
`+0xE00` goes to `+0xDF8`³ and, as the last store of the body, the address of `+0xE8` goes to `+0x10D8`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00792414`-`0x00792515` |
| ² | `0x00792544`-`0x0079254B` |
| ³ | `0x00792557` |
| ⁴ | `0x00792673` |

</details>

`0x005DC2F0(object, second argument)`, the constructor of `PRenderer`, stores the table `0x00D49930`, keeps its second
argument, here the address of the application's `+0x90`¹, at `+0x20`, zeroes eight `0x18`-byte records
from `+0x140` with `0x005DC1B0`, and zeroes the members at `+0x08` to `+0x18`, `+0x28` to `+0xA8`, `+0x130`, `+0x138`
and `+0x200` to `+0x224`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007923E2` |
| ² | `0x005DC310`-`0x005DC3E1` |

</details>

`0x00874350(object, owner)` keeps the owner at `+0x00` and zeroes the counts and pointers of the two arrays at `+0x08`
and `+0x18` and the dword `+0x28`. From `+0x30` it builds five blocks of `0x1D8` bytes, each a 2D texture¹
with the render target that draws into it `0x188` bytes further on (`0x00615C90(block + 0x188, block)`). It zeroes the
qwords `+0x968` to `+0x988`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006160B0` |
| ² | `0x0087436B`-`0x0087446F` |

</details>

`0x00792350` then looks the application's name up with `0x001C26B0("PhyreFrameworkApplication")`. Only when the answer is
not null is the old value of the application's `+0x10C8` released and the answer stored there¹.
`0x00792350` then calls slot `+0x08` of seven static objects in turn: `0x01F2E9B8`, `0x01F2D680`, `0x01F2CD80`, `0x01F44D70`,
`0x01F44FE8`, `0x01F47570` and `0x01F2E800`. The byte `0x01F2CDF0` is tested before each call, and the first time it is not 0
the rest of the calls are passed over². The constructor returns the object.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079256C`-`0x0079259A` |
| ² | `0x007925B5`-`0x00792670` |

</details>

### The start-up function `0x007980A0`

In order:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | `SetUnhandledExceptionFilter`, `ImmDisableIME`, `CoInitializeEx`; then the Steam context (see [Steam integration](../Steam-And-Achievements/steam-integration.md)):<br>• `SteamAPI_Init` runs when the context's utils slot `+0x18` is empty; the `jne` at `0x00798121` skips it when the slot is filled.<br>• When `SteamAPI_Init` succeeds (or the utils interface is already present), the Steam callback set-up runs.<br>• `SteamAPI_RestartAppIfNecessary(0x91640)` runs either way and calls `exit(1)` when Steam asks for a relaunch. | `0x0020CD30`, `0x008655E0`<br>`0x0079811C`-`0x00798137`<br>`0x0079813C` |
| 2 | The Steam callback object, the `My Games\FINAL FANTASY XII THE ZODIAC AGE\<SteamID>\` folder (`0x0079FA00` and the path built after it), and the game settings object, `0x65C` bytes, stored at `0x01F82D20`, read from its file or created with defaults. The path starts from `SHGetFolderPathW(0, 5, 0, 0, buffer)`.<br>• `0x00194EF0(buffer, format, ...)` writes formatted wide text into a buffer of `0x200` characters, the closing 0 included, with `__stdio_common_vswprintf_s`, which does not cut a longer text but treats it as an error. It answers the length, or -1 for any negative answer of that call.<br>• Three calls that pass the buffer as their own first `%s` append `\My Games\`, the game's name and the text `0x001F3ED0()` answers followed by a backslash, with `0x001F3EA0(buffer)` run before each append and after the last. The settings file name is that folder, a backslash and `GameSetting.ini`, built in a second buffer.<br>• After `0x001DED50` the body calls `0x007A0C60` and `0x007A0FC0`. | `0x007A0810`<br>`0x001DE050`<br>`0x001DED50`<br>`0x0079817E`<br>`0x00194F11`-`0x00194F3E`<br>`0x00798184`-`0x00798213`<br>`0x00798218`-`0x00798234`<br>`0x00798272`-`0x00798277` |
| 3 | The mutex `A8825348-F5CE-4E67-8735-D4AF7E7E58F1`. When it already exists (`ERROR_ALREADY_EXISTS`) or the settings file can be neither read nor written, a message box whose text comes from the string resources is shown and the function returns. The settings test comes first: a non-zero answer of `0x001DED50` shows the box and no mutex is made.<br>• The caption is string resource `0x7838`. For the answer `0x70` the text is string resource `0x783A`; for any other it is the settings folder, a line feed and the system's message for that code, `FormatMessageW(0x1300, 0, code, 0x400, ...)`. The box is `MessageBoxW(0, text, caption, 0x10)`. The mutex is `CreateMutexW(0, 1, name)`.<br>• When `GetLastError` answers `0xB7` the box has the caption `0x7838` and the text of string resource `0x7833`, and the mutex handle is closed. Both boxes return 0 from the function, and so does a null answer of `CommandLineToArgvW`. | `0x0019A510`<br>`0x0079827E`-`0x00798280`<br>`0x007982B0`-`0x0079833C`<br>`0x00798341`-`0x00798353`<br>`0x00798370`-`0x00798401`<br>`0x0079842B`, `0x007988D7` |
| 4 | The command line, converted to narrow strings; then application slot 1, which registers the application's script methods. The array of narrow strings is `0x00210EC0(8 * count)`, zeroed.<br>• Each argument is measured by `WideCharToMultiByte(0, 0, text, length, 0, 0, 0, 0)`; when the answer is above 0 a block of `answer + 1` bytes is allocated, filled by a second call and ended with a 0 byte, and otherwise the array's entry stays null. `LocalFree` then releases the wide array. | `0x00798542`<br>`0x00798431`-`0x0079851A`<br>`0x0079852F`-`0x00798532` |
| 5 | Window mode, size and options copied from the settings into the application (`+0xD20` full screen when the settings' mode is 1, `+0xD24`/`+0xD28` the size), and a `PWindow` object on the stack (vtable `0x01CB2480`). The size is one dword of the settings: `+0x2C` when ScreenMode `+0x08` is 0 and `+0x04` otherwise.<br>• Its high half, shifted down with the sign, goes to the width `+0xD24` and its low word, sign-extended, to the height `+0xD28`. The dword `+0xD3C` takes the answer of `0x001DE570(settings)`, `+0xD44` takes the settings' dword `+0x14`, and `+0xD4C` is 3 when the settings' dword `+0x44` is not 0 and 2 when it is.<br>• The byte `0x02EA523C` is set when ScreenMode is 2. The `PWindow` object is built by `0x00792F10(object, application + 0xD20)` before its table `0x01CB2480` is stored. | `0x00798572`-`0x007985A4`<br>`0x0079856F`<br>`0x007985B1`<br>`0x007985B4`-`0x007985C6`<br>`0x007985D0`-`0x007985D4`<br>`0x007985DB`-`0x007985EE` |
| 6 | `0x007979B0` (worker count from the process affinity mask), the engine module start-up `0x005A08E0` (`0x00798603`; [Phyre modules](phyre-modules.md)), and `0x0079E520`, which creates the window and runs the run setup. A non-zero result from any of the three runs the module shutdown and returns 1.<br>• That shutdown is the function's last block: `0x005A0840`, then it frees the narrow strings and their array through `0x00210EB0`, stores the table `0x01CB2468` in the `PWindow` object, runs `0x005CD6D0` on its `+0x20` and `0x007A3980` on its `+0x48` and returns 1. | `0x00798886`-`0x007988D5` |
| 7 | Two device callbacks, `0x00798910` and `0x007989B0`; the update thread is told its window, which releases it; then the `GetMessageW` loop until `WM_QUIT`, bracketed by `SetThreadExecutionState`. `SetThreadExecutionState` gets `0x80000003` before the loop and `0x80000000` after it.<br>• The message number in the structure is zeroed once before the loop. Each turn calls `GetMessageW(message, 0, 0, 0)`; `TranslateMessage` and `DispatchMessageW` run only on a non-zero answer, and the loop ends when the message number is `0x12`. | `0x007A4240`, `0x00798653`<br>`0x00798658`, `0x007986A0`<br>`0x00798663`<br>`0x00798670`-`0x0079869E` |

### Window and run setup

`0x0079E520` creates the window through `0x0079B300`, which registers the class `PhyreFrameworkClass` and
calls `CreateWindowExW`; a negative result from `0x0079B300` would return 9 at once¹, but
`0x0079B300` returns 0 on every path².
Otherwise it fills the render-interface parameter block at `0x01F403A8` from the window and
the settings, points the application's `+0xD10` at it, and calls the run setup `0x0079F150`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079E544`-`0x0079E548` |
| ² | `0x0079B81E` |

</details>

`0x0079B300(window object, title)` registers the class with `RegisterClassW`: style 0, the procedure `0x00798FF0`, no
extra bytes, the instance `GetModuleHandleA(0)`, the icon `LoadIconA(0, 0x7F00)`, the cursor `LoadCursorA(0, 0x7F00)`,
the background 6 and no menu¹. The parameter block is the qword `+0x08` of the window object:
the byte `+0x00` is the full-screen flag, the dword `+0x04` the width and the dword `+0x08` the height.
`0x001DF340(settings, 1, (width << 16) | height)` stores the size.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B333`-`0x0079B392` |

</details>

A set flag stores ScreenMode 1 with `0x001DF340(settings, 2, 1)`; with the flag clear and the byte `0x02EA523C` set it
stores 2¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B398`-`0x0079B3F3` |

</details>

A window handle already in the parameter block's qword `+0x40` is stored in `0x02EA5248` and no window is created¹. Otherwise the position is the settings' dwords `+0x6C` and `+0x70`. The frame comes from
`AdjustWindowRect` on an all-zero rectangle with the style `0x80000000` when `0x02EA523C` or the full-screen flag is set
and `0xCF0000` when both are clear, and the virtual screen from `GetSystemMetrics(0x4C)` to `(0x4F)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B53B`-`0x0079B54F` |

</details>

An x below the virtual left with the frame's left added, or above the virtual left with the virtual width added,
becomes 0 and is stored with `0x001DF340(settings, 0x1B, 0)`; y is held the same way against the top and the height,
with `0x001DF340(settings, 0x1C, 0)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B57C`-`0x0079B645` |

</details>

The title is string resource `0x7839`. The call is
`CreateWindowExW(0, "PhyreFrameworkClass", title, style | 0x6000000, x, y, width, height, 0, 0, instance, object)`,
with the instance `GetModuleHandleA(0)` and the window object, and its answer goes to `0x02EA5248`¹. The width and height are the outer size, or the block's own width and height when the hosted
path was taken.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B64A`-`0x0079B6CE` |

</details>

`SetWindowLongPtrA(window, -21, value)` stores the window object's address, passed as its low 32 bits sign-extended¹. `RegisterDeviceNotificationA(window, filter, 4)` gets a `0x20`-byte filter of type 5 with the
16 bytes at `0x01CC70F8` as its class; a null answer is logged through `0x005CDAA0(3, ...)`². The
icon is loaded only while `0x02EA5250` is null.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B6E2`-`0x0079B6EA` |
| ² | `0x0079B6F0`-`0x0079B73E` |

</details>

It is then posted to the window with `PostMessageA(window, 0x80, 1, icon)` and sent with
`SendMessageA(window, 0x80, 0, icon)` and `(window, 0x80, 1, icon)`, and the same two sends go to
`GetWindow(window, 4)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B743`-`0x0079B818` |

</details>

It then lowers the main thread's priority by one step (`SetThreadPriority(-1)`, `0x0079E600`) and runs
`0x007A3D70` on the window's `+0x48` with ScreenMode, the settings' `+0x08`¹; on a
failed run setup it runs the application shutdown `0x0079EDD0`². It returns the run setup's
result³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079E606`-`0x0079E614` |
| ² | `0x0079E624` |
| ³ | `0x0079E62E` |

</details>

The run setup `0x0079F150` resets the timing fields, initialises the Phyre render interface, the render
thread and DirectInput¹, then calls application slot 2 (`0x0079F591`, logged on failure as
`initApplication`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00797910` |

</details>

The reset is: 0 in the quit byte `+0x69`, the frame count `+0x64` and the total `+0x40`, 1 in the byte `+0x1E`, the
clock reading `0x005CC930()` less the start value `0x02CB60E8` in `+0x50`, `0x00793E8C` in `+0xD18` and the float `0x02EA5214`
in the fixed step `+0x6C`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F18F`-`0x0079F1CA` |

</details>

The render interface is set up under the render lock¹ on the device `0x00624670` answers. When
any of the four dwords `+0xDA0` to `+0xDAC` is not 0, the 16 bytes are copied to the device's `+0xF4` and
`0x006253D0(device, +0xD10)` runs; an answer of 0 sets the device's byte `+0x01`. Otherwise
`0x0079E4A0(device, +0xD10, +0xDB0, +0xDB4)` runs². An answer other than 0 is logged as
`Error initializing Phyre Render Interface` and returned³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00615BC0`, `0x00616700` |
| ² | `0x0079F462`-`0x0079F4D0` |
| ³ | `0x0079F4D2`-`0x0079F523` |

</details>

On success, when the dword `+0xD40` is not 0 and the device's qword `+0xE8` is null, `0x0061CE30(device, +0xD40)` runs.
When the count differs from the device's dword `+0x6F8`, it makes an array of that many `0x30`-byte records at the
device's `+0x700`, each with three Direct3D queries from `0x00615790`, one of kind 3 (disjoint timestamp) at `+0x10` and
two of kind 2 (timestamp) at `+0x18` and `+0x20`, and a zero word at `+0x28`.

Unless bit `0x80000000` of the old count is set, `0x00618FD0` releases the three queries of every record of the array
that was there and frees that array. The new count goes to `+0x6F8`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061CEBA`-`0x0061CEE7`, `0x00619005`-`0x00619049` |

</details>

With a changed or an equal count it then copies the pointer and the count to `+0xE8` and `+0xF0` and answers 0.
Without memory it changes nothing and answers `0xD`; the answer is not tested¹. Then comes `0x0064A0E0()`, whose answer other than 0 is returned with no log line².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061CE4B`-`0x0061CF0A`, `0x006157A2`-`0x006157F8` |
| ² | `0x0079F4F0`-`0x0079F523` |

</details>

After the lock is released come `0x0063C730` on `+0xDC8`, `0x00607D20(0x005FD0E0())`, logged as
`Error initializing Phyre Render Thread` on an answer other than 0, and `0x00797910`; each ends the setup on an answer
other than 0¹. Slot 2 gets the setup's second and third arguments².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F532`-`0x0079F57F` |
| ² | `0x0079F585`-`0x0079F591` |

</details>

It then allocates a 96 MiB arena (`+0xDE8`) split 64 MiB and 32 MiB for the render
context at `+0xE8`¹ and a 2 MiB block (`+0xDF0`), starts the worker threads when more than
one processor is available², calls slot 3 (`0x0079F69A`, `initScene`), and finally creates
the update thread `PhyreFrameworkApplicationUpdateThread`³. Any stage's
non-zero result is returned and ends the start-up.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00607E20` |
| ² | `0x0060E9C0` |
| ³ | `0x007A4250`, `0x0079F709` |

</details>

The arena is `0x0017D260(0x6000000, 0x10)`; a null answer returns `0xD`¹. The call is
`0x00607E20(context, arena, 0x4000000, 0x2000000)`. The 2 MiB block is `0x0017D260(0x200000, 0x10)`, stored with no null
test, and it is handed to the record `0x006B6410()` answers: the base goes to `+0x28`, `+0x40` and `+0x48`, the end to
`+0x30` and `0x200000` to the dword `+0x38`, and `0x005CD0A0` runs on the record².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F5BC`-`0x0079F5DC` |
| ² | `0x0079F604`-`0x0079F641` |

</details>

Between the worker threads and slot 3 come `0x005C5230(this + 0x10, 0x01CB2D18, 0x2000)` and
`0x005C5230(0x01F2ED08, this + 0x10)`, whose answer is tested¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F66A`-`0x0079F692` |

</details>

After slot 3 the setup runs the time update `0x0079D920`, stores `+0x50 + +0x40` in `+0x50` and zeroes the total
`+0x40`, calls `0x0079E3D0` on the input mapper `+0xDF8`, and copies the width and the height to `+0xD68` and `+0xD6C`
before it creates the update thread¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F6C2`-`0x0079F709` |

</details>

Three options of the run setup never run in the shipped game: a script file¹, a log file² and an input-replay file³ are all zero and have no writer. So the console
object at `+0x58` stays null, the per-frame function `+0xD18` keeps `0x00793E8C`, and the input
recorder (slot 30) and replay (slot 29) are never called.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02EA5220` |
| ² | `0x02EA5228` |
| ³ | `0x02EA5230` |

</details>

At the bytes the options are tested in this order. A script name at `0x02EA5220` is logged (`Trying to run %s`) and a
`0x48`-byte object is built by `0x00792760(object, application, name)` and stored at `+0x58`; when its qword `+0x10` is
not null, `+0xD18` becomes `0x00793E98`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F1CF`-`0x0079F22B` |

</details>

For a log name at `0x02EA5228`, `0x00599460(name)` builds a file writer stream of `0x50` bytes, opens the file with it and
gives the stream for `+0xD98`. The stream is null only when its memory cannot be had; a file that does not open still
leaves one¹. A fixed step of 0 then becomes the float `0x3C887A8D`
(0.01666) and is logged; with a stream, the line `0:Timestep:%f` is formatted by `0x0019C5D0` and written with
`0x0059F450(stream, text, length)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00599472`-`0x00599494`, `0x00597AB1`-`0x00597ADD` |
| ² | `0x0079F232`-`0x0079F2D8` |

</details>

The replay name at `0x02EA5230` is looked at only when both other names are null¹. It
gets `0x0079D430(name)`, a text `InputSource(%s) Frames(%06i)` with the name and `answer + 1`, built in a block of
`strlen(name) + 0x23` bytes from `0x0017D260`, and a `0x48`-byte object with the table `0x01CB2498`, then `0x01CB24B8`,
filled through `0x006176B0` and `0x007A0180` and stored at `+0x58`, with the same `+0xD18` store. The text block is freed
after it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F23C`, `0x0079F2E2`-`0x0079F2F5` |
| ² | `0x0079F2FB`-`0x0079F45C` |

</details>

`0x006176B0(count, bytes)` answers a new block that holds a copy of that many bytes, or null for a count of 0 or without
memory¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006176BF`-`0x00617711` |

</details>

### The script commands

The script-file and input-replay options would each create a `PApplicationScriptProxy` as that
console object, and both call `0x007A0180` on it: `0x00792760` for a script file, and the run setup itself¹ for a replay. It registers sixteen commands through `0x007A0090`, which appends a `0x50`-byte record,
the handler at `+0x00` and a name of up to 64 characters at `+0x08`, to the proxy's array (`+0x28`,
count `+0x30`, capacity `+0x34`, grown to twice the capacity or 16).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079F3F9` |

</details>

`0x00792760(this, arg2, arg3)` runs `0x00792690(this, arg3)`, zeroes the qwords `+0x28` and `+0x30`, stores arg2 at
`+0x38` and 0 in the dword `+0x40`, stores the table `0x01CB24B8`, calls `0x007A0180(this)` and returns the object¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00792781`-`0x007927AA` |

</details>

`0x00792690(this, name)` stores the table `0x01CB2498`, zeroes the dword `+0x08` and the qwords `+0x10` to `+0x20`, and
reads the whole file of that name, with a 0 byte added after it, into the array at `+0x08` (count) and `+0x10`
(bytes). When that read answers 0 it stores the start of the bytes at `+0x18` and the end, past the added byte, at
`+0x20`¹. When the file does not open it logs `Unable to get open reader stream to file '%s'`
through `0x005CDAA0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007926B5`-`0x00792712` |
| ² | `0x00792722`-`0x00792731` |

</details>

| Command | Handler | Command | Handler |
|---|---|---|---|
| `Frames` | `0x00796490` | `ButtonDown` | `0x00795800` |
| `Timestep` | `0x00799980` | `ButtonUp` | `0x00795A00` |
| `Framerate` | `0x007963C0` | `Buttonpress` | `0x00795C00` |
| `MinFramerate` | `0x005C5230` (returns 0) | `Mousepress` | `0x00798000` |
| `RenderFrame` | `0x00798A80` | `InputSource` | `0x00797A20` |
| `Keypress` | `0x00797F60` | `Expect` | `0x005C5230` (returns 0) |
| `KeyDown` | `0x00797EE0` | `Echo` | `0x00796210` |
| `KeyUp` | `0x00797F20` | `Quit` | `0x00798A30` |

`Quit`, `0x00798A30`, stores 1 in the byte `+0x69` and returns 0.

`Timestep`¹ reads one float with `%f` (`0x0071F970`, `vsscanf`) into the fixed step `+0x6C`,
whatever its value².
A value of 0 or less returns to real time: it sets the offset `+0x50` to the time since engine start³ less the total `+0x40`, so the total carries on from where the fixed steps left it
(`clock - [0x02CB60E8] - total`, `0x007999B3`-`0x007999CF`). The handler returns 0⁴.
Because neither option is ever set, none of these commands runs.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00799980` |
| ² | `0x007999AC` |
| ³ | `0x02CB60E8` |
| ⁴ | `0x007999D4` |

</details>

### The update thread

The game runs on the update thread, not on the thread that pumps window messages. The thread object
is the static `0x02EACF10`¹. `0x007A4250` sets its run word `+0x50` to 1² and creates
the thread through `0x005CD1E0`³ with a stack of `0x100000` bytes⁴, the routine
`0x007A4230`, a jump to the body `0x007A4310`, and the object as its argument⁵; it then sets the
object's `+0x48` to 1 and clears `+0x28`⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A4190` |
| ² | `0x007A42A7` |
| ³ | `0x007A42AE` |
| ⁴ | `0x007A428C` |
| ⁵ | `0x007A4299` |
| ⁶ | `0x007A42B8`, `0x007A42BC` |

</details>

`0x007A4240` hands the window over: it stores it at `+0x20` and sets `+0x28` to 1¹.
The body `0x007A4310` spins with `Sleep(0)` until `+0x28` is set, that is until the window is
handed to it, then loops while its run word `+0x50` is non-zero, calling the window's two slots:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A4240`, `0x007A4244` |

</details>

- slot 0, `0x007A3110`: returns 9 when the quit byte `+0x69` is set; otherwise `SteamAPI_RunCallbacks`
  and the input poll `0x007A2440` on the application's input object `+0xDF8`, then returns 0¹;
- slot 1, `0x007A0340`: under the lock at `+0x20`, when `+0x1C` is not 0, hands the drawing-area size parked there to
  the current screen-mode state as request 0 and clears `+0x1C`².
- It then runs the screen-mode state step `0x007A3FC0(+0x48, ScreenMode)`³, returns 9 on the quit byte, and
  otherwise jumps through the application's `+0xD18`⁴. `0x00793E8C` there tail-jumps to slot 28, the
  per-frame update `0x0079C140`.
  - `0x007A3BD0` jumps to slot `+0x28` of the state at `+0x48 + 0x30` and does nothing when no state is current
   ⁵.
  - In the state step the current state's slots `+0x30` and `+0x38` run; a result n other than -1 leaves the
    old state, makes entry n current, logs `[Screen Mode]=======Change State %d` and enters it.
  - `0x007A3FC0(this, arg2)` does nothing while the qword `+0x30`, the current state, is null. It calls slot `+0x30` of
    the current state with arg2, then slot `+0x38`; an answer of -1 ends the body. For any other answer slot `+0x20`
    of the current state is called, the qword at `this + 8 * index` becomes `+0x30`, `0x005CDAA0(2, 0x01CB4158, index)` is
    called, and slots `+0x10` and `+0x18` of the new state run⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A3140` |
| ² | `0x007A0359`-`0x007A0377` |
| ³ | `0x007A0395` |
| ⁴ | `0x007A03C4` |
| ⁵ | `0x007A3BD0`-`0x007A3BDC` |
| ⁶ | `0x007A3FC9`-`0x007A4026` |

</details>

Slot 1 runs only when slot 0 returns 0¹. A non-zero result from either slot sets the
thread's byte `+0x29`² and the loop goes on. When the run word is cleared
the thread posts `WM_CLOSE` with `wParam` 3 to the window³ and runs the game's
`0x0035E700`, which signals the two objects at `0x022CA610` and `0x022CA618` and waits for `0x022CA630` to
reach zero; the body then returns 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A4340` |
| ² | `0x007A4350` |
| ³ | `0x007A436D` |
| ⁴ | `0x007A4378` |

</details>

### The per-frame update `0x0079C140`

Inherited unchanged by `GameApplication` (slot 28 holds the same address in both vtables). Each call:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | When a screen-mode change is pending (`+0x20`), copies the size and frame rate from the settings. The copy runs under the lock pair `0x005CD4F0` and `0x005CD820` on `+0xD70`. The size is taken as in the start-up function, into `+0xD24` and `+0xD28`, and the frame rate is the answer of `0x0017FE30()`, stored in the dword `+0x3C`. | `0x0079C16D`-`0x0079C1C3` |
| 2 | Time: with a fixed step above 0 at `+0x6C` the delta `+0x48` is the step and the total `+0x40` grows by it; otherwise the total is the performance-counter time since engine start less `+0x50`, and the delta is the change in the total. Both paths also store the total as a float at `+0xE0`. | `0x0079D920`<br>`0x0079D92E`<br>`0x02CB60E8`<br>`0x0079D952`, `0x0079D988` |
| 3 | Returns 9 when the quit byte `+0x69` is set. On the first frame (`+0x64` = 0) clears the delta and calls slot 9, resize. Counts the frame at `+0x64`. A non-zero answer of that first-frame resize is returned as it is, with no log line and with the frame not counted. | `0x0079C1F1`<br>`0x0079C1F4`-`0x0079C1F6` |
| 4 | Calls slot 30 when a log stream is open, polls the input devices unless a mode, focus or size request is pending, and calls slot 7, input. | `0x0079D010`, `0x0079C260`<br>`0x0079C26B` |
| 5 | Measures frames per second over two seconds into `+0x60`, then calls slot 4, animate. | `0x0079C2D6` |
| 6 | Handles the deferred window requests (below), calling slot 9 again after a size change. | `0x0079C526` |
| 7 | Calls each viewport's slot 3 with the viewport as its only argument, and after each one that returns 0 passes the render context to `0x0060F6B0`. After the last viewport it calls the application's slot 8, render, once.<br>• Before the loop it reads the four dwords `+0x0C` to `+0x18` of the render context `+0xE8`; the loop runs for the count `+0xDB8` without its bit `0x80000000`, and the call after a viewport is `0x0060F6B0(context, the four dwords, 0)`. When `0x01FD4A68` is clear and render returned 0, it also runs `0x00600C20` on the render context and the context's slot 2. | `0x0079C5FE`<br>`0x0079C61C`<br>`0x0079C655`<br>`0x0079C5CD`-`0x0079C5D9`<br>`0x0079C5DF`-`0x0079C62F` |

One branch of the deferred window requests¹ clears `+0x20`, sets the bytes `+0x1E` and `+0x23` and
calls `0x00183260`, which sets byte `+0x02` of the game's render manager² when one exists.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079C4B1` |
| ² | `0x00189120` |

</details>

A non-zero result from animate, resize, a viewport or render is logged (`App failed during animate`,
`resize`, `viewport render`, `render`) and returned. The game's own slots behind these calls are on
[the game application page](../Engine-Core/game-application.md).

### Deferred window requests

The window procedure `0x00798FF0` runs on the main thread and does not touch the renderer. The
inherited request slots only set a flag and store their arguments, and the per-frame update does the
work on the update thread:

| Slot | Body | Flag set | Work done by `0x0079C140` |
|---|---|---|---|
| 12 | `0x007A0B10` | `+0x20`, `+0x1E`; mode `+0xD20` | full screen or window at `+0xD24` by `+0xD28`; a failed full-screen switch logs and falls back to window mode |
| 13 | `0x0079F140` | `+0x21`; argument `+0x26` | `0x0079F0F0`: `ShowWindow` restore (9) or minimise (6) |
| 18 | `0x007A1180` | `+0x29`; VSync mode `+0x2C`, buffer count `+0x30` | `0x0062AAB0` on the render context `0x00624670` returns, when it returns one (`0x0079C5A6`-`0x0079C5BA`): the VSync word `+0x1848` = 0, 1 or `0x101` for mode 0, 1 or 2 and the buffer count into `+0x184C`; any other mode stores nothing |
| 19 | `0x007A0AF0` | `+0x22`, or clears `+0x23` | re-checks the monitor's mode |
| 20 | `0x007A0FB0` | `+0x24` | `0x0079EBA0`: saves the window position into the settings |

The update takes the requests in a fixed order. First `+0x24`: `0x0079EBA0`, and the byte is cleared¹. Then `+0x22`, cleared at once: the device is taken with `0x00615BC0` and `0x00624670` under the
render lock, and it is asked only while no mode change is pending (`+0x20` is 0). A `0x00625F30` answer other than 0
logs `Main Screen change 1`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079C2FE`-`0x0079C309` |

</details>

An answer of 0 logs `Monitor no change`, and in full-screen mode (`+0xD20` equal to 1) `0x0062B250` follows, logging
`Reset Screen Mode` for an answer other than 0 and `Screen mode be change by Out Program` for 0¹. After either log the update releases the lock² and jumps to `0x00182DE0(0)` at
`0x0079C565`: the mode change, the size change and the size callback are not looked at in that frame³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079C30F`-`0x0079C390` |
| ² | `0x00616700` |
| ³ | `0x0079C392`-`0x0079C39E` |

</details>

Then `+0x20`, the mode change. With no device the update clears `+0x20`, sets `+0x1E` and `+0x23` and calls
`0x00183260`. With a device it copies `+0xD24` and `+0xD28` to `+0x34` and `+0x38` and calls
`0x00629690(device, +0x34, +0x38, full, +0x3C)`, full being 1 when the byte `+0xD20` is not 0¹,
then logs the screen size from `GetSystemMetrics(0)` and `(1)`². An answer other than 0 takes
the same three stores and `0x00183260`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079C3A6`-`0x0079C444` |
| ² | `0x0079C449`-`0x0079C484` |

</details>

An answer of 0 only clears `+0x20`; in full-screen mode it also logs `Change FullScreen Failed Return to Window Mode`
and `0x00182DE0(0)` runs later in the frame¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079C489`-`0x0079C4C2`, `0x0079C561`-`0x0079C567` |

</details>

Then `+0x1E`, the size change: the size is copied from the settings again, slot 2 of the render context `+0xE8` and
`0x00610330` on it run, and slot 9 follows. On an answer of 0 `+0x1E` is cleared; any other answer is logged and
returned at once¹. Then `+0x1F`: the size callback `0x0079F750`. Then `+0x21`:
`0x0079F0F0(byte +0x26)`. Last `+0x29`: slot 2 of the render context, `0x00610330`, and under the render lock
`0x0062AAB0(device, +0x2C, +0x30)` when there is a device².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079C4CE`-`0x0079C54E` |
| ² | `0x0079C552`-`0x0079C5C8` |

</details>

The window procedure calls slot 14 when the new window is the foreground window (`WM_CREATE`), slot 20
on `WM_MOVE`, and slot 17 with 1 or 0 around a mouse press on the title bar or border, installing a `WH_MOUSE` hook¹ for its duration. Activation changes are handed to the current screen-mode state through
`0x007A3BD0` (slot `+0x28` of the state at the window's `+0x48 + 0x30`), and a new drawing-area size is parked in the window's `+0x1C`² for the
window's slot 1 to apply.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00798F80` |
| ² | `0x007A07C0` |

</details>

The hook posts `PostMessageW(window 0x02EA5248, 0xA2, 0, 0)` only for hook code 0 and message `0x202` while the byte
`0x02EA5244` is set. Every call ends in a jump to `CallNextHookEx` with the hook handle `0x02EA5258`¹. `0x007A07C0(this, arg2, arg3)` calls `0x005CD4F0(this + 0x20)`, stores `(arg2 << 16) | arg3` in
the dword `+0x1C` and ends in `0x005CD820(this + 0x20)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00798F97`-`0x00798FE2` |
| ² | `0x007A07DA`-`0x007A07EE` |

</details>

The byte map `0x007997B8` sends message 1 to `0x007990FF`, 2 to `0x00799322`, 3 to `0x007993E3`, 5 to `0x007993F8`, 6 to
`0x007994C6`, `0x10` to `0x00799160`, `0x14` to `0x007994B4`, `0x24` to `0x0079932F`, `0x7E` to `0x00799639`, `0xA1` and `0xA4`
to `0x007995A7`, and `0xA2` and `0xA5` to `0x007995F8`. Every other message from 1 to `0xA5` goes to `DefWindowProcW` at
`0x00799750`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007990D5`-`0x007990FD` |

</details>

On message `0x24` the procedure takes the frame of a window of style `0xCF0000` with `AdjustWindowRect` on an all-zero
rectangle¹. The width is the high word and the height the low word of the settings' size dword,
`+0x2C` when ScreenMode is 0 and `+0x04` otherwise, each with the frame added². The two maximum
sizes of the structure, `+0x08`/`+0x0C` and `+0x20`/`+0x24`, are raised to that size when they are below it, compared
unsigned³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079932F`-`0x00799343` |
| ² | `0x00799349`-`0x00799388` |
| ³ | `0x0079938B`-`0x007993B9` |

</details>

The minimum track size `+0x18`/`+0x1C` is set to `0x280` by `0x168` with the frame added, and the procedure returns 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007993BC`-`0x007993DE` |

</details>

On message 5 a wParam of 1 only sets the byte `0x02EA523F`; any other clears it¹. The width and
the height, the low and the high word of lParam, are each held to at least `0x10`. When either was below `0x10` the
procedure resizes the window itself: `GetWindowRect`, `GetClientRect`, then `SetWindowPos(window, 0, 0, 0, cx, cy, 6)`
with cx and cy the held size and the difference of the two rectangles². Otherwise it logs the
size and parks it with `0x007A07C0(window object, width, height)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007993F8`-`0x00799409` |
| ² | `0x00799410`-`0x00799480` |
| ³ | `0x0079948B`-`0x007994AA` |

</details>

Message `0x112` with a wParam of `0xF100` is logged through `0x005CDAA0` and answered 0 with no call of
`DefWindowProcW`, unless lParam with its low word cleared is above 0 as a signed value; any other `0x112` goes to
`DefWindowProcW`¹. Message `0x8002` with a wParam other than 0 hands the event (4, 4) to
`0x007A3BD0(window object + 0x48, event)`. With a wParam of 0 it hands the event (4, 3), and only while the byte
`0x02EA5213` is set². Both return 1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00799653`-`0x00799685` |
| ² | `0x007996D8`-`0x00799719` |

</details>

### Window helpers

- `0x007A0FC0`¹ sets the thread's interface language from the language setting `[0x01F82D20]` `+0x00`
  (`SetThreadUILanguage`): 1 `0x409`, 2 `0x40C`, 3 `0x407`, 4 `0x410`, 5 `0x40A`, 6 `0x412`, 7 `0x7C04`,
  8 `0x804`, any other `0x411`.
- `0x0079F750` is the size callback². By ScreenMode (`+0x08` of the settings) it gives the window the style
  `0xCF0000` and the WindowSize at the saved position `+0x6C`/`+0x70` (0, windowed), only logs (1, full screen), or
  gives it `WS_POPUP` over the monitor rectangle `0x0017E220` or the screen (2), each time logging
  `[Screen Mode]onSizeCallBack ...` ([Screen mode and aspect](../Graphics/screen-mode-and-aspect.md)).
- `0x007A04F0`³ hands request 1 with the WindowSize or the Resolution, by ScreenMode, to the window
  object's current screen-mode state (`0x007A3BD0`, the state at `+0x48 + 0x30`).
- `0x00796310(full)` maximises the window (`ShowWindow` 3), or for 0 maximises and restores it (9)
 ⁴. `0x007A3D30` calls `0x007A0FA0(0)` and ends in `0x00796310(1)`
 ⁵.
- `0x0079B0B0` stores in `0x02EA5213` whether the game window `0x02EA5248` is the foreground window⁶; `0x0079EC80` brings it forward (`AttachThreadInput`, topmost and back, `SetForegroundWindow`,
  `SwitchToThisWindow`; `0x00799123`, `0x007A3F19`); `0x0079ED60(free)` clips the cursor to the drawing area, or frees it
 ⁷.
- `0x00798EB0` is a hook procedure the window procedure installs⁸: on code 5 it centres any other window
  that activates on the screen `0x01F3DA1C` by `0x01F3DA20`, then passes the call on (`CallNextHookEx`, `0x02EA5258`).
- `0x0079F740` and `0x0079F9D0` set the window object's bytes `+0x1E` and `+0x1F`, and `0x007A0FA0(v)` stores `0x02EA5247`,
  from the window-event code `0x007A3A60`-`0x007A40B0`; `0x007A3D70(obj, i)` makes one of the three objects at `+0x00`,
  `+0x08`, `+0x10` current at `+0x30` and calls its slots `+0x10` and `+0x18`⁹.
- `0x007A1320` (`0x0079F0AA`, at shutdown) unlinks the input object's devices, the one at `+0x150` and the 18 at `+0x88`,
  from their listener lists.
- `0x007A37B0` is a `swscanf` (`__stdio_common_vswscanf`) for the XInput test `0x00797AD0` (`0x00797D4F`, `0x00797D8C`;
  [Controllers](../Controls-And-Input/controllers.md)); `0x0079DA10`¹⁰ evaluates one input source against the
  devices: it reads the source's type tag `+0x10` (`0x01F44D90` to `0x01F44FD0`) and device index `+0x18`, with two
  thresholds taken with `sqrtf` and `cosf` ([Phyre input semantics](../Controls-And-Input/phyre-input-semantics.md)).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00798277` |
| ² | `0x0079C558` |
| ³ | `0x001DC78C` |
| ⁴ | `0x007A3CE2`, `0x007A3D41`, `0x007A4069`, `0x007A408F` |
| ⁵ | `0x007A3D34`-`0x007A3D41` |
| ⁶ | `0x007A3E27`, `0x007A3EFF`, `0x007A40EC` |
| ⁷ | `0x007A0A89` |
| ⁸ | `0x00799264` |
| ⁹ | `0x0079E614` |
| ¹⁰ | `0x0079E31B` |

</details>

### Script and replay helpers

These serve the script-file and input-replay options, so they never run in the shipped game:

- `0x0079BDF0` runs the next command line¹: a pending `Frames` count steps down and runs `Frames` again;
  otherwise it parses `name(arguments)`² and calls the handler, or logs `Unrecognised command %s(%s)`.
- `0x007A08A0` returns 9 while the byte `+0x69` is set³. While the dword `+0x64` is 0 it first
  calls slot `+0x48` of the object and returns a non-zero answer as it is, with `+0x64` left at 0
 ⁴; otherwise it raises `+0x64` by one⁵.
- `0x0079BFD0` splits a line at its parentheses (`Badly formed command %s`); `0x007A1230` skips spaces and `#` comment
  lines (`0x0079C0D0` finds the line end), `0x0079C0F0` finds the next space, and `0x0079D9A0(text, end, quote)` returns the
  text between two quote characters.
- `0x007A08F0` maps the `Buttonpress` names to pad bytes of `[+0xDF8] + 0x88`: `Square` `0x30`, `Cross` `0x31`,
  `Circle` `0x32`, `Triangle` `0x33`, `Select` `0x38`, `Start` `0x39`, `Up` `0x3C`, `Right` `0x3D`, `Down` `0x3E`,
  `Left` `0x3F`; any other name logs and returns 5.
- `0x00798AC0` is `RenderFrame`'s screenshot: it logs `PApplication::screenshot: %s`, reads the frame back under the
  render lock⁶, swaps red and blue and writes a 24-bit BMP.
- `0x0079A120` replays one record, logged as `INPUT:...`: kind 1 sets a keyboard key byte
 ⁷, kind 2 an action found by name
 ⁸, kind 3 runs a command; `0x0079A550` and `0x00799C90` append a 0x40-byte record, and
  `0x0079D430(file)` reads the replay file's `%d:` lines and returns the last number.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A08D6` |
| ² | `0x0079BFD0` |
| ³ | `0x007A08A6`-`0x007A08B9` |
| ⁴ | `0x007A08BA`-`0x007A08C8` |
| ⁵ | `0x007A08CA` |
| ⁶ | `0x00615BC0`, `0x00624960`, `0x0061EE30`, `0x00616700` |
| ⁷ | `0x0079A3E9`-`0x0079A401` |
| ⁸ | `0x00873C50`, `0x00873C40` |

</details>

The engine's smaller helpers (threads, locks, arrays, pools and the D3D11 resource accessors) are listed with their
callers in [phyre-engine-helpers.tsv](phyre-engine-helpers.tsv).

### Close, shutdown and restart

`WM_CLOSE` carries the reason in `wParam`:

- 1 or 2: sets the quit byte `+0x69` and clears the update thread's run word¹. The game
  posts 1 through `0x0017E030` (called from `0x002280B0`).
- 4: the same through `0x0079B160`, and sets `0x02EA5245`, the restart request. The game posts 4 through
  `0x0017E050` after a display change that needs a restart ([config screen](../Menus-And-HUD/config-screen.md)).
  `0x0079B160` stores 1 in the byte `+0x69` of the object at `[0x02EA5368]`; when the byte `+0x18` of its argument is 0 it
  ends in `0x007A42D0(0x007A4190())`².
- 3: posted by the update thread as it exits; `0x0079B190` runs the application shutdown `0x0079EDD0`
 ³ and logs `PWindowWin32Base::onClose: An error occurred closing the window on Win32.`
  when it returns non-zero⁴. It then releases the device context at its
  argument's `+0x10` (`ReleaseDC`, `0x0079B1C5`) and destroys the window `0x02EA5248` (`DestroyWindow`,
  `0x0079B1D7`), whose `WM_DESTROY` posts `WM_QUIT`.
- any other value, including 0 from the window's own close: ignored while the dwords `0x02B40E00` and `0x02CA99B0` are
  both non-zero⁵; otherwise quits at once in full-screen mode, and in the other modes shows an
  OK/Cancel box from the string resources and quits on OK. A Steam state check on the callback object⁶ can
  take the first close without quitting.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A42D0` |
| ² | `0x0079B164`-`0x0079B181` |
| ³ | `0x0079B1A0` |
| ⁴ | `0x0079B1A9`-`0x0079B1B5` |
| ⁵ | `0x0079919A`-`0x007991AA` |
| ⁶ | `0x00865510` |

</details>

For the reasons 1 and 2 the procedure stores 1 in the application's byte `+0x69` in every case, and calls
`0x007A42D0(0x007A4190())` only while the window object's byte `+0x18` is 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007992FA`-`0x00799318` |

</details>

The application shutdown `0x0079EDD0` stops the update thread¹, releases the viewports,
calls slot 5 (`0x0079EF47`, `exitScene`) and slot 6 (`0x0079EF75`, `exitApplication`), then tears down
the settings block, the renderer, the arenas and the input layer (`0x00799860`, `PInput::Terminate`).
While the list head `0x01F401E8` is not empty, `0x00799860` unlinks the first node, links it to itself and calls slot 0 of
the object 8 bytes below the node with 1². It ends in a jump to `0x007998E0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A42E0` |
| ² | `0x00799880`-`0x007998C2` |

</details>

To stop the thread, `0x007A42E0` clears its run word `+0x50`¹, waits for it through
`0x005CD330`², which calls `WaitForSingleObject` with no time limit³, calls
`0x005C5230`, which returns 0, on the thread part `+0x30`⁴ and clears `+0x48`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A42EA` |
| ² | `0x007A42F9` |
| ³ | `0x005CD346` |
| ⁴ | `0x007A4301` |
| ⁵ | `0x007A4306` |

</details>

The shutdown opens with `0x00863100(__acrt_iob_func(1))`¹, then stops the update thread. While
the byte `+0x30C` is set it calls slot 2 of the render context `+0xE8` and `0x00610330` on it; an answer other than 0
from either is returned at once². Each viewport gets its slot 2, whose answer other than 0 is
returned at once, and then its slot 0 with 1. When the count dword `+0xDB8` is not 0 the array `+0xDC0` is freed
through `0x00584730`, unless bit `0x80000000` of the count is set, and both fields are zeroed³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079EDF1`-`0x0079EDFF` |
| ² | `0x0079EE11`-`0x0079EE41` |
| ³ | `0x0079EE4B`-`0x0079EED8` |

</details>

A log stream at `+0xD98` is asked through its slot 2. On an answer other than 0 the line
`INFO: Wrote %d bytes to log file: %s` is logged with the stream's dword `+0x18` and the qword `0x02EA5228`, and slot 1
of the stream runs. The stream then gets its slot 0 with 1 and `+0xD98` is zeroed¹. An answer
other than 0 from slot 5 or from slot 6 is logged (`App failed during exitScene`, `App failed during exitApplication`)
and returned, and nothing after it runs².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079EEDE`-`0x0079EF3A` |
| ² | `0x0079EF47`-`0x0079EF98` |

</details>

After the two slots the order is: `0x0063E3D0` on `+0xDC8`, whose answer other than 0 is returned;
`0x00610420(0x005FD0E0())`; slot 1 of the render context `+0xE8`; `0x005C5230(0x01F2ED08, this + 0x10)`, whose answer other
than 0 is returned. When the qword `+0xDF0` is not null, `0x007A12B0(0x006B6410())` runs, an answer other than 0 is
returned, and the block is freed and zeroed; the block at `+0xDE8` is freed and zeroed. Then `0x006105F0` on `+0x70` and
`0x001EAD40(this + 0x10C8, 0)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079EF9D`-`0x0079F04D` |

</details>

`0x0063E3D0` and `0x006105F0` empty an array whose count dword is not 0: they free its block unless bit `0x80000000` of
the count is set, and zero the count and the pointer, `+0x10` and `+0x18` for the first, `+0x00` and `+0x08` for the
second. With a count of 0 they change nothing. `0x0063E3D0` always answers 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0063E3D6`-`0x0063E40D`, `0x006105F6`-`0x00610623` |

</details>

Under the render lock¹ the shutdown calls `0x0064AD60` and takes the device with `0x00624670`;
while the device's byte `+0x01` is set it calls `0x0062B5A0(device)` and clears the byte. The device pointer is read
with no null test². The object at `+0x58` gets its slot 0 with 1 and the field is zeroed. Last
come `0x007A1320(+0xDF8)` and `0x00799860`; an answer other than 0 from `0x00799860` is logged
(`App failed during PInput::Terminate()`) and returned, and otherwise the shutdown returns 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00615BC0`, `0x00616700` |
| ² | `0x0079F053`-`0x0079F087` |
| ³ | `0x0079F08C`-`0x0079F0D6` |

</details>

When the message loop ends, `0x007980A0` unregisters the Steam callbacks, calls `CoUninitialize`, runs
the module shutdown `0x005A0840`¹, closes the mutex and frees the argument strings. With
`0x02EA5245` set it then brings the window forward, takes its own path from `GetModuleFileNameA` and
starts it again with `CreateProcessA` and the arguments `"-scmd" "appid" "100" -nologo`. Both paths
end in `ExitProcess(0)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007986D5` |
| ² | `0x0079887F` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

The `PApplication` part of the application object, as the framework functions above use it. The
`GameApplication` fields from `+0x1130` on are on the game application page.

PApplication  (base of GameApplication; address in `0x02EA5368`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0000` | `void*` |  | vtable `0x01CB2508` (GameApplication: `0x008C5760`) |
| `+0x0010` | `void*` |  | PProcessorProfileTimelineCpu sub-object (its vtable) |
| `+0x001E` | `u8` |  | resize pending (slot 12, run setup) |
| `+0x001F` | `u8` |  | window-style refresh pending |
| `+0x0020` | `u8` |  | screen-mode change pending (slot 12) |
| `+0x0021` | `u8` |  | focus request pending (slot 13) |
| `+0x0026` | `u8` |  | restore (1) or minimise (0) |
| `+0x0022` | `u8` |  | monitor re-check pending (slot 19) |
| `+0x0023` | `u8` |  | skip the next re-check |
| `+0x0024` | `u8` |  | window moved (slot 20) |
| `+0x0028` | `u8` |  | title-bar or border mouse press (slot 17) |
| `+0x0029` | `u8` |  | VSync request pending (slot 18) |
| `+0x002C` | `i32` | VSync mode |  |
| `+0x0030` | `i32` | buffer count |  |
| `+0x003C` | `i32` |  | frame rate used for a full-screen switch |
| `+0x0040` | `f64` |  | total elapsed time |
| `+0x0048` | `f64` |  | frame delta |
| `+0x0050` | `f64` |  | time offset taken at run setup |
| `+0x0058` | `void*` |  | console object (script or replay mode only) |
| `+0x0060` | `f32` |  | frames per second, measured over two seconds |
| `+0x0064` | `u32` |  | frame counter |
| `+0x0069` | `u8` | quit |  |
| `+0x006C` | `f32` |  | fixed time step, 0 = real time |
| `+0x0090` | `f32[3]` |  | global ambient colour, shader parameter type `0x10` ('globalambientcolor'); opens the scene block `+0x090`..+`0x0E7` |
| `+0x00B0` | `void*` | texture of parameter type 0x12 | `+0x0B8` the second value of its capture record |
| `+0x00C8` | `void*` |  | texture of parameter type `0x14` |
| `+0x00D0` | `void*` | type 0x15 |  |
| `+0x00D8` | `void*` | type 0x16 |  |
| `+0x00E0` | `f32` |  | total elapsed time as a float, parameter type `0x11` ('time') |
| `+0x00E8` | `...` |  | render context |
| `+0x0D10` | `void*` |  | render-interface parameter block (`0x01F403A8`) |
| `+0x0D18` | `void*` |  | per-frame function: `0x00793E8C` (slot 28) or `0x00793E98` (slot 29) |
| `+0x0D20` | `u8` |  | full screen |
| `+0x0D24` | `i32` |  | width (default 1280) |
| `+0x0D28` | `i32` | height (default 720) |  |
| `+0x0D98` | `void*` |  | input-recording stream |
| `+0x0DB8` | `u32` |  | viewport count |
| `+0x0DC0` | `void*` | viewport array |  |
| `+0x0DE8` | `void*` |  | 96 MiB arena |
| `+0x0DF0` | `void*` | 2 MiB block |  |
| `+0x0DF8` | `void*` |  | input object |
| `+0x10D4` | `u8` |  | auto-test switch, 0 in retail: gates the map walker `0x001C2F50` and the scene verbs through `0x001C3370` |
| `+0x10D8` | `...` |  | embedded PDebugUtils (`0x58` bytes); its m_autoClear at `+0x1128` is set to 1 |

The application vtable slots the framework calls, named by the framework's own log strings where it
has them:

| Slot | Offset | Called from | Role |
|---|---|---|---|
| 1 | `+0x08` | `0x00798542` | script method registration |
| 2 | `+0x10` | `0x0079F591` | `initApplication` |
| 3 | `+0x18` | `0x0079F69A` | `initScene` |
| 4 | `+0x20` | `0x0079C2D6` | animate |
| 5 | `+0x28` | `0x0079EF47` | `exitScene` |
| 6 | `+0x30` | `0x0079EF75` | `exitApplication` |
| 7 | `+0x38` | `0x0079C26B` | input |
| 8 | `+0x40` | `0x0079C655` | render |
| 9 | `+0x48` | `0x0079C1F1`, `0x0079C526` | resize |
| 14, 17, 20 | `+0x70`, `+0x88`, `+0xA0` | the window procedure | foreground, title-bar press, move |
| 28 | `+0xE0` | `0x00793E8C` | per-frame update |
| 29, 30 | `+0xE8`, `+0xF0` | `0x00793E98`, `0x0079C23A` | input replay and recording |

`GameApplication` overrides slots 10, 15 and 16, but its overrides are referenced only by its vtable,
and no virtual call in the framework's code or in any function that loads `0x02EA5368` or calls its
getter `0x00796E20` goes through those slots.

The framework's other classes sit beside `PApplication` in `.rdata`:

| Vtable | Class | Slots |
|---|---|---:|
| `0x01CB2430` | `PInputDeviceKeyboard` | 6 |
| `0x01CB2468` | `PWindowWin32Base` | 2 |
| `0x01CB2480` | `PWindow` | 2 |
| `0x01CB2498` | `PApplicationScriptBuffer` | 1 |
| `0x01CB24A8` | `PApplicationScript` | 1 |
| `0x01CB24B8` | `PApplicationScriptProxy` | 1 |
| `0x01CB24C8` | `PInputDevicePad` | 7 |
| `0x01CB2508` | `PApplication` | 31 |
| `0x01CB2608` | `PApplicationViewport` | 5 |
| `0x01CB2638` | `PInputDevicePadDirectInput` | 7 |
| `0x01CB2678` | `PInputDevicePadXInput` | 7 |
| `0x01CB26B8` | `PInputDevicePadSteamController` | 7 |

[phyre-application-p-application-accesses.tsv](phyre-application-p-application-accesses.tsv) lists
the 667 instructions in 108 functions that read or write fields of the application object, in 1,183 rows: an
instruction that reaches the same field of several embedded copies has a row for each (`0x0062BDA1`, five).

### Reflected members

`0x00791AC0` calls `0x00632D80(this, 0x006373D0(), "PApplication", 0x1130, 0x10, 0x006372A0(), 8)`, the name being the text at
`0x01CB0D80`. It stores the table `0x01CB0E20`, sets bit `0x2` of the dword `+0xFC`, calls `0x0063DC80(this, 0x02EA40E0)`,
`0x0063DF90(this, 0x02EA95D0)` and `0x0063DFA0(this, 0x02EAA700)` and returns the object¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00791ADB`-`0x00791B55` |

</details>

The members below are the ones the code of this page's classes uses or the reflection registers; each registered member is named by its registration (the registering function, through 0x00632960), and each class fence covers only those members.

`PApplication` (`0x1130` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0050` | `f64` | timeOffset | time offset taken at run setup: the run setup `0x0079F150` stores the clock reading minus the start value at `0x02CB60E8` (`0x0079F1AF`) and adds the elapsed time `+0x40` after initScene (`0x0079F6CA`-`0x0079F6D4`); the time update `0x0079D920` subtracts it from each clock reading (`0x0079D96D`); 0 from the constructor `0x00792350` (`0x007923BB`); no registered member covers it (`0x00791AC0` registers the `0x1130`-byte class at `0x00791B10`) |
| `+0x0084` | `u8[1]` | bytes84 | the byte at `+0x84`, after the dword the constructor `0x00792350` clears at `+0x80` (`0x007923D4`) and before the qword it clears at `+0x88` (`0x007923DB`); no registered member covers it (`0x00791AC0` registers the `0x1130`-byte class at `0x00791B10`) |
| `+0x009C` | `u8[4]` | bytes9C | the four bytes at `+0x9C`, inside the sub-object at `+0x90` whose address the constructor `0x00792350` passes on (`0x007923E2`); no registered member covers it (`0x00791AC0` registers the `0x1130`-byte class at `0x00791B10`) |
| `+0x0D38` | `u32` | dwordD38 | zeroed by the constructor `0x00792350` together with `+0xD3C` (qword store `0x00792482`); no registered member covers it (`0x00791AC0` registers the `0x1130`-byte class at `0x00791B10`) |
| `+0x0D3C` | `u32` | settingD3C | set at start-up by `0x007980A0` from the settings object [`0x01F82D20`]: `0x001DE570` takes its `+0x20` modulo 5 and returns 1, 2, 4, 8 or 9 from the table `0x00900EE8` (`0x0079856F`); the game's `0x00186CD0` reads it through the getter `0x00796E20` (`0x00186D3C`), turns a 1 into 0 (`0x00186D54`-`0x00186D5E`) and stores the result in `0x01DF0900` and `0x02CB8084` (`0x00186D62`, `0x00186D68`), setting byte `+0xDBA` of the manager it is called with to 1 (`0x00186D57`); a 0 stores 0 and clears `+0xDBA` (`0x00186D70`- `0x00186D81`); no registered member covers it (`0x00791AC0` registers the `0x1130`-byte class at `0x00791B10`) |
| `+0x0D68` | `u32` | widthAfterInit | the width (`+0xD24`) as it stands after initScene, copied by the run setup `0x0079F150` (`0x0079F6E9`-`0x0079F6EF`); no registered member covers it (`0x00791AC0` registers the `0x1130`-byte class at `0x00791B10`) |
| `+0x0D6C` | `u32` | heightAfterInit | the height (`+0xD28`) as it stands after initScene, copied by the run setup `0x0079F150` (`0x0079F6F5`-`0x0079F6FB`); no registered member covers it (`0x00791AC0` registers the `0x1130`-byte class at `0x00791B10`) |
| `+0x10D0` | `u16` | iconId | the window icon's resource id: `0x0079B300` passes it to LoadIconA with the module handle (`0x0079B758`) and keeps the icon at `0x02EA5250`; the game-application constructor `0x0015BC40` sets it to 40101 (`0x9CA5`) through `0x007A1190`, a 4-byte store (`0x0015BC71`-`0x0015BC7D`); no registered member covers it (`0x00791AC0` registers the `0x1130`-byte class at `0x00791B10`) |
| `+0x10D5` | `u8[3]` | bytes10D5 | the bytes after the byte the constructor `0x00792350` clears at `+0x10D4` (`0x00792521`), before the qword it clears at `+0x10D8` (`0x00792528`); no registered member covers it (`0x00791AC0` registers the `0x1130`-byte class at `0x00791B10`) |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| window class | `PhyreFrameworkClass` |
| single-instance mutex | `A8825348-F5CE-4E67-8735-D4AF7E7E58F1` |
| Steam app id passed to `SteamAPI_RestartAppIfNecessary` | `0x91640` (595,520) |
| restart arguments | `"-scmd" "appid" "100" -nologo` |
| update thread name | `PhyreFrameworkApplicationUpdateThread` |
| default size | 1280 by 720 |
| arenas | 96 MiB (64 MiB and 32 MiB halves), 2 MiB |
| frame-rate window | 2.0 seconds |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

### Window and host statics

The window procedure `0x00798FF0` and the window set-up `0x0079B300` keep the window's state in plain statics. On its
first call the procedure registers the message `PHYREMSG_HOSTHWND`¹. A host program that sends that
message with its own window handle in `wParam` makes the game window its child (`SetParent`, `0x0079909F`), and the
procedure answers with the message `PHYREMSG_SENDHWND`² and the game window's handle (`SendMessageW`,
`0x007990BC`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CB33E0` |
| ² | `0x01CB31E0` |

</details>

The jump table at `0x007990E4` sends `WM_CREATE`, `WM_DESTROY`, `WM_MOVE`, `WM_SIZE`, `WM_ACTIVATE`,
`WM_CLOSE`, `WM_ERASEBKGND`, `WM_GETMINMAXINFO`, `WM_DISPLAYCHANGE` and the four title-bar button messages to their
own branches; the button-up messages above `0x112` are tested at `0x0079968A`.

While the hosted byte `0x02EA523E` is set and `GetClientRect` on the host window `0x02EA5238` succeeds, the set-up
`0x0079B300` only parks the size: under the lock pair `0x005CD4F0` and `0x005CD820` on the window object's `+0x20` it stores
`(width << 16) | height` in the dword `+0x1C`¹. A failed `GetClientRect`
clears `0x02EA523E`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B3F8`-`0x0079B41A`, `0x0079B554`-`0x0079B577` |
| ² | `0x0079B420` |

</details>

Otherwise the style is `0x80000000` when the byte `0x02EA523C` or the full-screen flag is set and `0xCF0000` when both
are clear. `AdjustWindowRect` on the rectangle 0, 0, width, height gives the outer size¹. When
the handle `0x02EA5248` is already set the window is centred with
`SetWindowPos(window, 0, x, y, outer width, outer height, 0x40)`, x being `(GetSystemMetrics(0) - outer width) / 2`
and y `(GetSystemMetrics(1) - outer height) / 2`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B426`-`0x0079B48D` |
| ² | `0x0079B43B`-`0x0079B4C5` |

</details>

When the application's name pointer `+0x10C8`, with its bit `0x1` taken off, and the title argument are both not null,
the set-up measures both texts, takes a stack block of `(name length + title length + 1 + 15) & ~15` bytes through
`0x00808F10`, and copies the name into it with the memcpy thunk `0x00861EBA`¹. No later instruction
of the body reads that block.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079B4CB`-`0x0079B536` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EACD24` | `u32` | 0 (zero-filled tail of `.data`) | the message number `RegisterWindowMessageW("PHYREMSG_HOSTHWND")` returns, taken by the first call that finds the word 0 | `0x00798FF0` (`0x00799043`) | `0x00798FF0` (`0x0079902C`, the zero test; `0x0079906D`, compared for equality with the message) |
| `0x02EA523E` | `u8` | 0 (zero-filled tail of `.data`) | 1 once the host message has arrived: the window is hosted | `0x00798FF0` (`0x00799081`, 1); `0x0079B300` (`0x0079B420`, 0 when `GetClientRect` on the host window fails) | `0x00798FF0` (`0x007994B4`: while it is set, `WM_ERASEBKGND` returns 1 without the default handling); `0x0079B300` (`0x0079B3F8`, `0x0079B554`: while it is set, the window takes the size of the host's drawing area from `GetClientRect`) |
| `0x02EA5238` | `u32` | 0 (zero-filled tail of `.data`) | the low 32 bits of the host message's `wParam`, the host window's handle | `0x00798FF0` (`0x00799088`) | `0x0079B300` (`0x0079B407`, sign-extended to 64 bits and passed to `GetClientRect`) |
| `0x02EA5240` | `u32` | 0 (zero-filled tail of `.data`) | the low 32 bits of the host message's `lParam` | `0x00798FF0` (`0x0079908E`) | no instruction names it |
| `0x02EA523C` | `u8` | 0 (zero-filled tail of `.data`) | 1 when ScreenMode (settings `+0x08`) is 2, borderless, at start-up | `0x007980A0` (`0x007985D4`, `sete`) | `0x0079B300` (`0x0079B3DB`, which then stores ScreenMode 2 through `0x001DF340(settings, 2, 2)` at `0x0079B3F3`; `0x0079B426` and `0x0079B5CE`, which choose the `WS_POPUP` style `0x80000000`) |
| `0x02EA523F` | `u8` | 0 (zero-filled tail of `.data`) | 1 while the window is minimised: `WM_SIZE` with `SIZE_MINIMIZED` (1) sets it and any other `WM_SIZE` clears it | `0x00798FF0` (`0x007993FD`, 1; `0x00799409`, 0) | no instruction names it |
| `0x02EA523D` | `u8` | 0 (zero-filled tail of `.data`) | 1 from a `WM_ACTIVATE` with `WA_CLICKACTIVE` (2) until the next `WM_LBUTTONUP` or `WM_RBUTTONUP`: the click that activated the window | `0x00798FF0` (`0x00799507`, 1; `0x007996B6`, 0) | `0x007A1790` (`0x007A19EF`): while it is set, the mouse poll zeroes the three button bytes `+0x1F4`-`+0x1F6` it has just filled from bit `0x80` of the device's state bytes, so the activating click does not reach the game |
| `0x01F3DA06` | `u8` | 1 (file-backed `.data`) | 1 when the framework last showed the cursor with `ShowCursor(1)`, 0 when it last hid it with `ShowCursor(0)` | `0x00798FF0` (`0x00799593`, 1: on `WM_ACTIVATE` with `WA_INACTIVE`, when the cursor was hidden); `0x007A0A80` (`0x007A0ABD`, 1, when asked to show a hidden cursor; `0x007A0ADB`, 0, when asked to hide a shown one) | no instruction names it |
| `0x02EACD30` | `u32` | 0 (zero-filled tail of `.data`) | `cbSize` of the `CURSORINFO` record `0x02EACD30`-`0x02EACD47`, set to `0x18` before each `GetCursorInfo` on it; the flags word `0x02EACD34` that call fills decides the stores to `0x01F3DA06` | `0x00798FF0` (`0x0079956A`); `0x007A0A80` (`0x007A0A95`) | `GetCursorInfo`, through the address `0x00798FF0` (`0x00799574`) and `0x007A0A80` (`0x007A0A8E`) pass |
| `0x02EA5244` | `u8` | 0 (zero-filled tail of `.data`) | 1 while a mouse button is held on the title bar or border | `0x00798FF0` (`0x007995C8`, 1, on `WM_NCLBUTTONDOWN` or `WM_NCRBUTTONDOWN`, after slot 17 with 1, and the `WH_MOUSE` hook `0x00798F80` is then installed; `0x00799617`, 0, on `WM_NCLBUTTONUP` or `WM_NCRBUTTONUP`, after slot 17 with 0, and the hook is then removed) | `0x00798FF0` (`0x007995A7`, `0x007995F8`); `0x00798F80` (`0x00798FA4`: while it is set, a `WM_LBUTTONUP` the hook sees posts `WM_NCLBUTTONUP` to the window) |
| `0x02EA5361` | `u8` | 0 (zero-filled tail of `.data`) | when set, the close confirmation stores ScreenMode 1 (`0x001DF340(settings, 2, 1)`, `0x007992CA`) and writes the settings file (`0x007992D6`) after its box closes, calling `0x0017DB40` first when the answer is OK, and then clears the byte | `0x00798FF0` (`0x007992DB`, 0) | `0x00798FF0` (`0x007992A7`) |
| `0x02EA5360` | `u8` | 0 (zero-filled tail of `.data`) | 1 after the borderless branch of the size callback has placed the window; while it is set, the next borderless placement adds `SWP_NOMOVE` (2) to the `SetWindowPos` flags `0x60` (`0x0079F96B`-`0x0079F981`) | `0x0079F750` (`0x0079F99D`, 1; `0x0079F89E`, 0, windowed; `0x0079F8C0`, 0, full screen); `0x00795DC0` (`0x00795EA9`, 0, after its own `SetWindowPos`); `0x007A03D0` (`0x007A03E0`, 0, before it hands request 5 to the screen-mode state) | `0x0079F750` (`0x0079F96B`) |

The only store to `0x02EA5361` is the clear at `0x007992DB`, so the settings write on close runs only if the byte is set
from outside the executable.

### Frame-rate statics

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EAC980` | `u32` | 0 (zero-filled tail of `.data`) | frames counted since the last frames-per-second measurement | `0x0079C140` (`0x0079C27E`, plus 1 after the input slot; `0x0079C2CA`, 0) | `0x0079C140` (`0x0079C276`; converted to a float as an unsigned value at `0x0079C2AD`) |
| `0x02EAC984` | `f32` | 0 (zero-filled tail of `.data`) | seconds accumulated over the same frames from the delta `+0x48`; when it exceeds 2.0 (`0x01CEBC08`), `+0x60` becomes the count divided by it, `+0x68` becomes 1 and both statics restart | `0x0079C140` (`0x0079C299`; `0x0079C2C2`, 0.0) | `0x0079C140` (`0x0079C28D`) |
| `0x02EA5378` | `u8` | 0 (zero-filled tail of `.data`) | 1 while the application's `+0xD44` (VSync, settings `+0x14`) is 0, Off; stored every frame | `0x0079C140` (`0x0079C224`, `sete`) | no instruction names it |

The `lea` of `0x02EA5370` at `0x00797942` names the 8-byte slot before it, which `0x00797910` passes to `0x008088FA` as its
output pointer¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079795D` |

</details>

### The render-interface parameter block

`0x0079E520` fills the block at `0x01F403A8` from the window and from `+0xD20` of the application (`[PWindow + 0x08]`,
which `0x00792F10` sets from its second argument at `0x00792F4A`), points the application's `+0xD10` at it¹ and runs the run setup. The run setup passes the block to `0x006253D0`², which reads it
through `r14`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079E5DF` |
| ² | `0x0079F492` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F403A8` | `u64` | 0 (file-backed `.data`) | `+0x00`: the game window handle `0x02EA5248` | `0x0079E520` (`0x0079E567`) | `0x006253D0` (`0x00625473`, passed to `GetClientRect`; `0x006257A8`, passed to `0x00625830`) |
| `0x01F403B0` | `u32` | 1 (file-backed `.data`) | `+0x08`: the application's `+0xD3C`, the MSAA sample count `0x001DE570` returns (1, 2, 4, 8 or 9), or 1 when that is 0 | `0x0079E520` (`0x0079E59C`) | no instruction names it; `0x006253D0` does not read `+0x08` |
| `0x01F403B4` | `u8` | 0 (file-backed `.data`) | `+0x0C`: the application's `+0xD20`, 1 for full screen (ScreenMode 1) | `0x0079E520` (`0x0079E578`) | `0x006253D0` (`0x006257AE`: 0 makes the device request windowed, `sete r9b`) |
| `0x01F403B8` | `u32` | 0 (file-backed `.data`) | `+0x10`: the application's `+0xD44`, VSync (settings `+0x14`); `0x006253D0` turns 0, 1 and 2 into the word `0`, `1` and `0x101` at its `+0x1848` | `0x0079E520` (`0x0079E585`) | `0x006253D0` (`0x006254D9`) |
| `0x01F403BC` | `u32` | 1 (file-backed `.data`) | `+0x14`: the application's `+0xD4C`, the swap-chain buffer count: 2 when BackBufferCount (settings `+0x44`) is 0, otherwise 3 (`0x007985BB`-`0x007985C6`) | `0x0079E520` (`0x0079E5A9`) | `0x006253D0` (`0x006254CF`, `0x006254DD`, both stored at its `+0x184C`) |
| `0x01F403C0` | `u32` | 0 (file-backed `.data`) | `+0x18`: DeviceID (settings `+0x4C`) | `0x0079E520` (`0x0079E5C2`) | `0x006253D0` (`0x006256A9`, compared for equality with each adapter's device id) |
| `0x01F403C4` | `u32` | 0 (file-backed `.data`) | `+0x1C`: LUIDLow (settings `+0x50`) | `0x0079E520` (`0x0079E5D2`) | `0x006253D0` (`0x006256C1`, compared for equality) |
| `0x01F403C8` | `u32` | 0 (file-backed `.data`) | `+0x20`: LUIDHigh (settings `+0x54`) | `0x0079E520` (`0x0079E5B9`) | `0x006253D0` (`0x006256B5`, compared for equality) |

An adapter is chosen by `0x006253D0` only when all three of DeviceID, LUIDLow and LUIDHigh match.

`0x006253D0` also prepares a multimedia timer period: it clears the byte `0x02CF2544`¹ and
keeps the minimum period `timeGetDevCaps` reports in `0x02CF2540`, or -1 when the call fails².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0062542A` |
| ² | `0x00625463` |

</details>

The render thread's block `0x19` arm `0x006234A0` ([screen
fades](../Graphics/screen-fades.md)) begins it on one path with
`timeBeginPeriod([0x02CF2540])` while `0x02CF2544` is 0, setting the byte to 1 when the call succeeds¹, and on the other ends it with `timeEndPeriod`, clearing the byte². `0x0062B5A0` ends a period still begun³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006236B1`-`0x006236D3` |
| ² | `0x0062380A`-`0x00623831` |
| ³ | `0x0062B781`-`0x0062B790` |

</details>

### Message-pump callbacks

`0x007980A0` registers two callbacks after the window is created, each with the `PWindow` on its stack (`[rbp - 0x40]`)
as the argument, and clears both after the message loop¹. Both callbacks, `0x00798910` and
`0x007989B0`, pump pending window messages with `PeekMessageW`, `TranslateMessage` and `DispatchMessageW`, so the
window keeps answering while the renderer waits.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007986BF`, `0x007986C8` |

</details>

`0x005CD8B0(event, time-out)` calls `WaitForSingleObject` on the handle at the qword `+0x00` of its first argument. It
returns 5 when the answer is `0x80`, `0x102` or -1, and 0 otherwise¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005CD8B4`-`0x005CD8DC` |

</details>

`0x00600C20(context)` returns `0x16` when bit `0x1` of the context's byte `+0x08` is set¹. It
waits with `0x005CD8B0(0x005FD0E0() + 0x2850, 1000)`. While the answer is not 0 it calls the callback at `0x02CB6348` with
the qword `0x02CB6340`, when the callback is not null, and waits again with 0 ms².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00600C26`-`0x00600C2F` |
| ² | `0x00600C3F`-`0x00600C81` |

</details>

It then posts a block as `0x00600070` does: slot 2 of the context runs when `0x00600B30(context, 0, 1)` answers 0, and the
block is `0x80` bytes at the cursor `+0x60`, or at the base `+0x50` when the cursor leaves no room before `+0x58`. The
first block is kept at `+0x88` and the end at `+0x90`. The block's dword `+0x00` is `0x19`, the dword `+0x220` of the
context is raised by one and the body returns 0; with no room at the base either it sets the cursor `+0x60` back to
the base¹ and returns `0xD`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00600CB7`, `0x00600CCF` |
| ² | `0x00600C83`-`0x00600D0B` |

</details>

`0x00798910` loops until no message is left or `WM_QUIT` is next¹. `0x007989B0` handles at most one message a call: it looks without removing², returns when
there is no message or the message is `WM_QUIT`³, else removes it⁴,
translates and dispatches it⁵, with no branch back. Both set the byte `+0x18` of
their argument to 1 on entry and to 0 before they return⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00798997` |
| ² | `0x007989D4` |
| ³ | `0x007989DC`, `0x007989E3` |
| ⁴ | `0x007989FA` |
| ⁵ | `0x00798A09`, `0x00798A14` |
| ⁶ | `0x0079891D` and `0x00798999`, `0x007989B8` and `0x00798A1A` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02CB6348` | `void*` | 0 (zero-filled tail of `.data`) | the callback `0x00600C20` calls while it waits: `0x007989B0` | `0x005FE190` (`0x005FE190`), from `0x007980A0` (`0x00798642`, `0x007989B0`; `0x007986C8`, 0) | `0x00600C20` (`0x00600C60`, called when not 0 on every turn of its wait at `0x005CD8B0`) |
| `0x02CB6340` | `void*` | 0 (zero-filled tail of `.data`) | that callback's argument, the `PWindow` | `0x005FE190` (`0x005FE197`), from `0x007980A0` (`0x00798642`; `0x007986C8`, 0) | `0x00600C20` (`0x00600C6C`) |
| `0x02CEDA10` | `void*` | 0 (zero-filled tail of `.data`) | the argument of the callback `0x00615BC0` calls while it waits for `0x02CC03D8` with a 1000 ms limit (`0x005CD720`); the callback, `0x00798910`, is the neighbour `0x02CEDA18` | `0x0061C540` (`0x0061C547`), from `0x007980A0` (`0x00798632`; `0x007986BF`, 0) | `0x00615BC0` (`0x00615C55`) |

### Input-replay statics

The input-replay option keeps its records in one array, which `0x0079FB10` fills from the replay file and `0x00796490`
(the `Frames` handler in the table above) replays. Like the rest of the replay path, none of it runs in the shipped
game.

`0x00796490` clears the byte `+0x1E` at entry¹. When a record was replayed it calls slot `+0x38` of the
object and returns a non-zero answer as it is². The array is freed by `0x00584730` only while bit
`0x80000000` of the count `0x02EA5480` is clear. With the quit byte `+0x69` set it frees the array the same way and
returns 0. With it clear it calls slot `+0xE0`: a non-zero answer is returned as it is, and on 0 the frame counter
`+0x64` is lowered by one and 0 returned³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007964A2` |
| ² | `0x00796575`-`0x00796585` |
| ³ | `0x007965D1`-`0x00796620` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EA5480` | `u32` | 0 (zero-filled tail of `.data`) | record count; bit `0x80000000` set marks a buffer the array does not own | `0x007A0540` through the address `0x0079FB10` passes (`0x0079FC78`); `0x00796490` (`0x007965CB`, `0x00796604`, 0, once every record is replayed or the quit byte is set); `0x008B7B90` (`0x008B7BC6`, 0), the exit teardown `0x00169510` registers | `0x00796490` (`0x007964A9`, `0x00796591`); `0x008B7B90` (`0x008B7B9D`) |
| `0x02EA5488` | `void*` | 0 (zero-filled tail of `.data`) | the records, `0x98` bytes each; `+0x04` is the frame number a record waits for | `0x007A0540`, as above; `0x00796490` (`0x007965C4`, `0x007965FD`, 0, after freeing it); `0x008B7B90` (`0x008B7BBF`, 0) | `0x00796490` (`0x007964E9`, `0x00796539`, `0x007965A6`, `0x007965E2`); `0x0079FB10` (`0x0079FD1F`, `0x0079FD49`, `0x0079FD9E`, `0x0079FDD0`, `0x0079FE1D`, `0x0079FE2C`, `0x0079FEEF`, `0x0079FF45`, `0x0079FFD6`); `0x008B7B90` (`0x008B7BAC`) |
| `0x02EA5364` | `u32` | 0 (zero-filled tail of `.data`) | index of the next record to replay; compared unsigned with the count and the record's frame with the frame counter `+0x64` (`0x007964CC`, `0x007964F0`) | `0x00796490` (`0x00796513`, `0x00796566`, plus 1 per replayed record; `0x0079659B`, `0x007965D7`, 0) | `0x00796490` (`0x007964C0`, `0x00796507`, `0x00796556`, `0x0079658B`) |
| `0x02EAC278` | `u8` | 0 (zero-filled tail of `.data`) | 1 once `0x0079A120` has logged its one-time warning `0x01CB2978` for a record whose kind is not 1, 2 or 3 | `0x0079A120` (`0x0079A16C`) | `0x0079A120` (`0x0079A158`) |
| `0x02EAC279` | `u8` | 0 (zero-filled tail of `.data`) | 1 once `0x0079FB10` has logged its one-time warning `0x01CB29D8`, that the input stream found no keyboard | `0x0079FB10` (`0x0079FDB8`) | `0x0079FB10` (`0x0079FDAF`) |

### Update-thread object bytes

`0x007A4190` builds the update-thread object `0x02EACF10` on first use: `0x005CC900` zeroes `+0x00`-`+0x17` and
`+0x30`-`+0x47`, and the bytes after each are cleared by hand. A guard word, `0x02EACF68`, makes the
building run once¹; it registers `0x008B8620`, a jump to `0x0016D6A0`,
which returns at once, as the exit teardown², and every call returns `0x02EACF10`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007A41BA`-`0x007A41D5`, `0x007A4214` |
| ² | `0x007A4207` |
| ³ | `0x007A4219`, `0x007A421E` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EACF28` | `u8` | 0 (zero-filled tail of `.data`) | `+0x18` of the object | `0x007A4190` (`0x007A41E6`, 0) | no instruction names it; `0x007A4240`, `0x007A4250`, `0x007A42D0`, `0x007A42E0` and `0x007A4310` do not access `+0x18` of the object |
| `0x02EACF58` | `u8` | 0 (zero-filled tail of `.data`) | `+0x48` of the object, `+0x18` of its thread part `+0x30`: 1 while the update thread exists | `0x007A4190` (`0x007A41F9`, 0); `0x007A4250` (`0x007A42B8`, 1, after `0x005CD1E0` creates the thread); `0x007A42E0` (`0x007A4306`, 0, after `0x005CD330` waits for it) | no instruction names it |

### Two counts cleared at shutdown

The application shutdown `0x0079EDD0` calls `0x0064AD60`, which empties two statics, `0x02D351F0` and `0x02D35278`. For each
it runs `0x00671690(static, 0, 0, 0)`, which stores the two zeros at `+0x00` and `+0x04`, and then compares the
product of `+0x00` and `+0x04` with `+0x78`; when they differ it releases the static through `0x00674230`, if bit `0x1` of
`+0x74` is set, and stores the product.

`0x00671690(this, arg2, arg3, arg4)` calls `0x00672990(this + 8, arg4)` first, then stores arg2 in the dword `+0x00` and
arg3 in the dword `+0x04`, and returns the answer of `0x00672990`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006716A4`-`0x006716BA` |

</details>

Before the two counts, `0x0064AD60` calls `0x00674230` on each static for which `0x00671B10` answers other than 0¹, then `0x00673860(0x02D35170)` and `0x00610350(0x01F2E8E0)`. After them the qword `0x02D34710` is zeroed². `0x0062BA00(state)` releases a sampler state's Direct3D object `+0x20`, zeroes that pointer and clears bit
`0x80` of the dword `+0x1C`³. `0x0062BA00(0x02D34718)` runs when bit `0x80` of the dword `0x02D34734`
is set, and the body ends in `0x0062BA00(0x02D35140)` when bit `0x80` of the dword `0x02D3515C` is set⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0064AD66`-`0x0064AD99` |
| ² | `0x0064AE55` |
| ³ | `0x0062BA09`-`0x0062BA20` |
| ⁴ | `0x0064AE4C`-`0x0064AE89` |

</details>

`0x00610350(object)` empties four arrays, each a count dword and a pointer 8 bytes after it: `+0x10`, `+0x48`, `+0xA0`
and `+0xB0`. An array with a count of 0 is left alone. For any other it frees the block unless bit `0x80000000` of the
count is set, and zeroes the pointer and the count¹. The block at `+0x50` goes through
`0x001B70E0`, which first frees the block at `+0x40` of each `0x48`-byte element whose count at `+0x38` is above 1 and
has bit `0x80000000` clear, and then the block of elements itself².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0061035A`-`0x00610411` |
| ² | `0x0061039F`-`0x006103A3`, `0x001B7109`-`0x001B7148` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02D35268` | `u32` | 0 (zero-filled tail of `.data`) | `+0x78` of `0x02D351F0`: the product last stored | `0x0064AD60` (`0x0064ADFB`, 0) | `0x0064AD60` (`0x0064ADD7`, compared for equality) |
| `0x02D352F0` | `u32` | 0 (zero-filled tail of `.data`) | `+0x78` of `0x02D35278`, the same | `0x0064AD60` (`0x0064AE46`, 0) | `0x0064AD60` (`0x0064AE22`, compared for equality) |

</details>

## Modding notes

- Game logic runs on the update thread. Code hooked into the window procedure runs on the main
  thread and must hand work over, as the framework does with its request flags.
- Setting `+0x69` on the object at `0x02EA5368` makes every later frame return 9 at once; quitting
  cleanly needs the update thread's run word cleared as well, which `0x0079B160` does.
- Posting `WM_CLOSE` with `wParam` 4 quits and starts the executable again.
- A fixed time step can be forced by writing `+0x6C`; the delta then no longer follows real time.

## Related

- [Game application](../Engine-Core/game-application.md): the `GameApplication` object and
  the slots it overrides.
- [Frame update order](../Engine-Core/frame-update-order.md): what the game's frame does
  inside the animate slot.
- [Phyre modules](phyre-modules.md): the engine modules `0x005A08E0` starts and `0x005A0840` stops.
- [Class hierarchy](../Engine-Core/class-hierarchy.md): the RTTI the class names come from.
- [Debug logging](../Engine-Core/debug-logging.md): the log call behind the failure messages.
- [Config screen](../Menus-And-HUD/config-screen.md): the display changes that end in a restart.
- [Keymap file](../Controls-And-Input/keymap-file.md): the `My Games` folder the start-up builds.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 8 calls with 2 other topics</summary>

**Engine core** (explained on [debug menu](../Engine-Core/debug-menu.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x001C2F50`](../Game-Files-And-Data-Tables/standard-file-formats.md) (on standard file formats) | is called by | [`0x0017D6E0`](../Engine-Core/game-application.md) (on game application) |

**Scripts and script commands** (explained on [event scenes](../Scripts-And-Script-Commands/event-scenes.md), [ebp script container](../EBP-Script-Files/ebp-script-container.md), [standard file formats](../Game-Files-And-Data-Tables/standard-file-formats.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x001C3370`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes) | is called by | [`0x003522C0`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes)<br>[`0x00353080`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes)<br>[`0x003541B0`](../Story-Events-And-Hunts/opening-setup-scripts.md) (on opening setup scripts)<br>[`0x00354B20`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes)<br>[`0x00354E80`](../Story-Events-And-Hunts/tutorials-scenes.md) (on tutorials scenes)<br>[`0x00355970`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes)<br>[`0x00355F60`](../Game-Files-And-Data-Tables/standard-file-formats.md) (on standard file formats) |

</details>

---

[Phyre frame →](the-frame.md)
