[Home](../../README.md) / [Third-party libraries](README.md) / Lua runtime

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Lua runtime: the embedded Lua 5.2.1 interpreter, its chunk loader, its standard libraries and why no script runs | system | Third-party libraries | Library details | The Lua 5.2.1 interpreter linked into the executable with a 4-byte float lua_Number: the PhyreEngine loader that passes no mode and so accepts both source text and precompiled chunks, the 18-byte chunk header it checks, the standard libraries compiled in and the four that are registered but never opened, and the static facts that keep it idle: no code creates a lua_State and no shipped file holds a script. | 0x00683C30, 0x00812F70, 0x00810180, 0x0081DF50, 0x0081D790, 0x0082BE30, 0x0082E910, 0x0082E490, 0x00684D10, 0x00686280, 0x00684F60, 0x00685AC0, 0x006844C0, 0x02E41570, 0x02E41578, 0x00685F60, 0x01CCB3E0, 0x01CCB470, 0x00824340, 0x01CCBA90, 0x00818AC0, 0x00825660, 0x00681840, 0x008216A0, 0x008162F0, 0x00827600 |

## What the player sees

Nothing. The executable carries a complete Lua 5.2.1 interpreter, wired to PhyreEngine's script
objects, but the shipped game never creates a Lua state and ships no script, so no Lua code runs.
Everything scripted in the game runs on Square Enix's own script machine instead.

## How it works

### Identity and version

The image carries Lua's own banner, `$LuaVersion: Lua 5.2.1  Copyright (C) 1994-2012 Lua.org,
PUC-Rio $`¹, the 5.2-only names `LUA_PATH_5_2`² and `_ENV`³, and
the 5.2-only library `bit32`. The chunk-header check below confirms version byte `0x52`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CCA080` |
| ² | `0x01CCCB48` |
| ³ | `0x01CCB6BC` |

</details>

### Numbers are single precision

This build is configured with a 4-byte `lua_Number`, a `float`, where stock Lua 5.2 on x64 uses an
8-byte `double`. The chunk-header check expects number size 4, and the library code works in floats:
`math.sin`¹ reads its argument as a float, calls the C `sin` on it as a double and
pushes the result back as a float. Thirteen `math` functions share that one shape (`sin`, `sinh`,
`cos`, `cosh`, `tan`, `tanh`, `asin`, `acos`, `atan`, `ceil`, `floor`, `sqrt`, `exp`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00818AC0` |

</details>

### The chunk loader

PhyreEngine loads a chunk through `0x00683C30(L, script)`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | When the script's data pointer `+0x18` is null it returns false without touching Lua. |   |
| 2 | Otherwise it calls `luaL_loadbufferx` with the data, the length `+0x10` with bit `0x80000000` cleared, the chunk name `+0x48` with its low bit cleared, and a null mode. | `0x00812F70` |
| 3 | On success it returns true. On failure it reads the error message (`0x00811530` on index -1), pops it (`0x00811130` with -2) and returns false; the message is not reported. |   |

`0x00812F70` wraps the buffer in a reader¹ and calls `lua_load`², which runs the
parser through `luaD_protectedparser`³. That function takes the address of `f_parser`
(`0x0081D790`, at `0x0081DF7C`), which nothing calls directly.
The reader `0x00812170(L, data, size)` answers null when the qword at `data + 0x08` is 0. Otherwise it writes that qword
to `size`, stores 0 in its place and answers the qword at `data + 0x00`, so the buffer is handed over once⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00812170` |
| ² | `0x00810180` |
| ³ | `0x0081DF50` |
| ⁴ | `0x00812170`-`0x00812188` |

</details>

### Source text and bytecode

`f_parser` looks at the first byte of the chunk:

- `0x1B` (the start of `\x1bLua`): the binary loader `luaU_undump`¹, which first checks
  the header². It names the chunk `binary string` when the name starts with `0x1B` and drops
  a leading `@` or `=`³.
- anything else: the source parser `luaY_parser`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0082E910` |
| ² | `0x0082E490` |
| ³ | `0x0082E922`-`0x0082E940` |
| ⁴ | `0x0082BE30` |

</details>

Each branch refuses its form only when a mode string is given and lacks `b` or `t`
(`attempt to load a %s chunk (mode is '%s')`). `0x00683C30` passes no mode, so both plain Lua source
and precompiled chunks are accepted.

A refusal names the form `binary` or `text` and is thrown with status 3 (`0x0081D8A8`-`0x0081D8C9`,
`0x0081D8CF`-`0x0081D8F0`, through `0x0081E2C0`). After either loader, `f_parser` gives each upvalue slot of the
new closure, counted by its byte `+0x0A`, a new closed upvalue¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081ED90`, `0x0081D84D`-`0x0081D891` |

</details>

`0x0081E2C0(L, status)` tests the thread's recovery point `+0x70`. With one, it stores the status at the point's
`+0x110` and calls `0x00861EE4(point + 0x10, 1)`¹. With no point it stores the status in the
thread's byte `+0x0A` and takes the main thread from `+0x108` of the global state `+0x18`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081E316`-`0x0081E32E` |
| ² | `0x0081E2D0`-`0x0081E2D8` |

</details>

When the main thread has a recovery point, the value at `[L + 0x10] - 0x10`, below the thread's top, is copied to the
main thread's top, which moves up `0x10`, and the throw goes on from the main thread's point¹.
When it has no point, the function at global `+0x100` is called when set, and then the import slot `0x008C2D38`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081E2DF`-`0x0081E314` |
| ² | `0x0081E334`-`0x0081E342` |

</details>

`luaU_undump` loads the main prototype¹ into a closure of one upvalue, and replaces
that closure with one of the prototype's own upvalue count `+0x50` when the count is not 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0082E350`, `0x0082E9B4` |
| ² | `0x0082E9BD`-`0x0082E9D9` |

</details>

`luaY_parser` reads statements¹ until the end of the text. A main chunk cut short by `else`,
`elseif`, `end` or `until`, or text after its `return`, raises `%s expected` with `<eof>`². It closes the function³ and returns the closure⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0082D130` |
| ² | `0x0082C010`-`0x0082C0A1` |
| ³ | `0x00829F50` |
| ⁴ | `0x0082C054`-`0x0082C061` |

</details>

### Who calls the loader

Three functions load and run a script, each calling `0x00683C30` and then `lua_pcall`, and printing
`execute: lua_pcall failed - error code: %d`¹ on failure:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D6FEB0`, `0x00D6FFD8` |

</details>

| Function | Reached from |
|---|---|
| `0x00684D10` | slot 1 of the `PCallerScript` vtable `0x00D6FDB8` |
| `0x00686280` | slot 2 of the same vtable |
| `0x00684F60` | `0x00685140`, `0x00685560` and `0x006853C0`, slots 0, 1 and 4 of the `PScheduler` vtable `0x00D6FD68` |

Each takes the script from a `PScript` object. `0x00684D10` takes the state from its argument or from
an entry of the buffer pool at `0x02E41050`; none of the three creates one.

### The buffer pool

When the pool exists, `0x00684D10` takes its next free entry: entries are `0x28` bytes from the
pointer at pool `+0x50`, `+0x58` counts the entries in use and `+0x48` (bit `0x80000000` cleared) is the
capacity. It copies entry `+0x10` bytes (bit `0x80000000` cleared) from the buffer at entry `+0x18` to the one
at entry `+0x08` and runs the script on the state at entry `+0x20`.

`0x00684D10(this, L)` runs in this order:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | It reads the `PScript` from `[this + 8] + 0x50` and a function name from `[this + 8] + 0x60` with its low bit cleared, and returns 0 at once when the name is null. | `0x00684D37`-`0x00684D52` |
| 2 | It takes a pool entry only when `+0x58` is below the capacity; without an entry it runs on its argument `L`. | `0x00684D6B`-`0x00684D74`<br>`0x00684D8A` |
| 3 | When `0x00683C30` fails it returns 0. It runs the chunk with `lua_pcall` with no arguments and no results. | `0x00684DD8`<br>`0x00810340`<br>`0x00684DDE`-`0x00684DF2` |
| 4 | On a failure it passes `0x005CDAA0` the level 3, the text `0x00D6FEB0`, the code and the message, pops the message and returns 0. | `0x00811530`<br>`0x00684DFE`-`0x00684E30` |
| 5 | It pushes the global of that name and returns 0 when its type is 0, nil. | `0x0080FB20`<br>`0x008119F0`, `0x00684E68` |
| 6 | It hands the function the values of the argument state, n of them, n being that state's top before the push of step 5, read at that point. On the argument state itself it pushes copies of indices 1 to n; on a pool state it copies them over with `0x00682AA0`. | `0x0080FD00`, `0x00684E38`<br>`0x00810730`, `0x00684E75`-`0x00684E92`<br>`0x00684EA5` |
| 7 | It calls the function with n arguments and one result; a failure is logged and popped as in step 4. On a pool state it copies the result back to the argument state. | `0x00684EB4`-`0x00684ECA`<br>`0x00684EDF`-`0x00684EE6`<br>`0x00682AA0`, `0x00684F00` |
| 8 | It returns `gettop(argument state) - n`. Every exit after step 1 first gives the pool entry back as below. | `0x00684F05`-`0x00684F0F`<br>`0x00684F12`-`0x00684F37` |

On its way out it gives the entry back by decrementing `+0x58`, but only when the entry is still the
last one taken. `0x00681840` is the same release as a separate function; the only callers are two
exception-unwind funclets, `0x008A0030` and `0x008A0070`, which pass it the pool and entry they find in
their parent's frame.

`0x00681840` reads the pool from its argument's `+0x00` and the entry from `+0x08`¹.
Both copies of the release do nothing for a null pool, a null entry or a count of 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00681840`, `0x00681848` |
| ² | `0x00681843`-`0x00681856`, `0x00684F12`-`0x00684F21` |

</details>

### No code creates a Lua state

Creating a state runs `lua_newstate` and its `f_luaopen`, which interns the memory-error message,
initialises the metamethod names and the lexer's reserved words. None of that is in the image:

- the text `not enough memory` occurs nowhere, nor `luaL_newstate`'s `PANIC: unprotected error`;
- the metamethod-name table `0x01CCBA90` (`__index`, `__newindex`, `__gc` …) is referenced by no
  instruction;
- the reserved-word table `0x01CCBBE0` is read only by `luaX_token2str`¹, not by an
  initialiser.
  - `0x00824340(ls, token)` formats a token below `0x101` through `0x0081BFF0` with the state at `ls + 0x38`: as `'%c'`
   ² when the byte `0x01CCCBC0 + token + 1` has `0x4` set, else as `char(%d)`³. From `0x101` it
    takes the name from `0x01CCBBE0[token - 0x101]`; below `0x11E` it formats the name as `'%s'`⁴, and from
    `0x11E` it answers the name itself⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00824340` |
| ² | `0x01CCBDB4` |
| ³ | `0x01CCBDC0` |
| ⁴ | `0x01CCBDCC` |
| ⁵ | `0x00824343`-`0x008243B0` |

</details>

The rest of the core is linked, including the lexer and the protected-call machinery, so the
interpreter can run only on a state built outside the executable and handed to one of the three
functions above.

### Standard libraries

Every standard library of Lua 5.2 is compiled in, each with its registration array:

| Library | Opener | Registered functions |
|---|---|---|
| base | `0x00814F90` | 22 |
| coroutine | `0x00815500` | 6 |
| table | `0x00815E30` | 6 |
| string | `0x00817550` | 14 |
| bit32 | `0x00818A40` | 12 |
| math | `0x00819410` | 27 |
| io | `0x00826500` | 11, plus 9 file methods |
| os | `0x00827430` | 11 |
| debug | `0x00828540` | 16 |
| package | `0x00828D30` | 2, plus the global `require` |

No library is ever opened:

- `luaL_openlibs`' two lists, `loadedlibs` at `0x01CCB3E0` (`_G`, `table`, `package`, `coroutine`,
  `io`, `os`, `string`, `debug`) and `preloadedlibs` at `0x01CCB470` (`bit32`, `math`, `string`), are
  referenced by no instruction.
- No opener has a call or jump site.
- `0x00685AC0`, slot 1 of the `PUtilityScripting` vtable `0x00D6FD98`, makes five other setup calls
  and then appends four pairs, `math`, `bit32`, `string` and `coroutine` with their openers,
  to a list through `0x006844C0`. The list's count `0x02E41570` and buffer `0x02E41578` are touched only by
  `0x006844C0` and by `0x00685F60` (slot 2) and `0x008B25C0` (exit), which free it.
- Apart from `0x006844C0`, which copies the earlier pairs into each new buffer of count + 1 16-byte entries
 ¹, nothing reads the pairs, and no code calls an opener from the list.
- `0x006844C0` returns `0xD` when the new buffer cannot be had². Otherwise it writes
  the new pair last³, frees the old buffer when it is set and bit `0x80000000` of
  the count is clear⁴, stores the new buffer and count with that bit clear
 ⁵ and returns 0⁶.
  - The count used is `[0x02E41570] & 0x7FFFFFFF`, and the new buffer is `0x0017D260((count + 1) << 4, 8)`⁷. The old buffer is freed with `0x00584730`, and only when it also differs from the new one
   ⁸. A pair is the name pointer at `+0x00` and the opener at `+0x08`.
- `0x00685F60` does nothing when the count is 0⁹. Otherwise it frees the buffer when
  it is set and bit `0x80000000` of the count is clear¹⁰, then zeroes the buffer and
  the count¹¹. It returns 0 on both paths.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006844E5`, `0x0068452C`-`0x00684533` |
| ² | `0x006844ED`-`0x006844F2` |
| ³ | `0x0068454E`-`0x00684553` |
| ⁴ | `0x0068455D`-`0x00684576` |
| ⁵ | `0x0068457B`-`0x0068458A` |
| ⁶ | `0x00684590` |
| ⁷ | `0x006844CB`-`0x006844E5` |
| ⁸ | `0x0068455D`-`0x00684576` |
| ⁹ | `0x00685F6C`, `0x00685F9C` |
| ¹⁰ | `0x00685F75`-`0x00685F83` |
| ¹¹ | `0x00685F88`-`0x00685F91` |

</details>

The `io`, `os`, `debug` and `package` functions, among them `io.open`
(`0x00825660`, which checks its mode against `[rwa]%+?b?` and opens a `FILE*`) and `package.loadlib`¹, are therefore present and unreachable.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00828580` |

</details>

`io.open` takes the mode `r` when its second argument is absent or nil¹ and pushes
the `0x10`-byte `FILE*` userdata, with the closer `0x008262E0`, before it checks the mode². A
mode that fails raises `invalid mode '%s' (should match '[rwa]%%+?b?')`³. When `fopen` returns
null it returns the result of `0x00812A50(L, 0, name)`⁴; otherwise it returns 1⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00825690`, `0x008256A3`, `0x008133A4` |
| ² | `0x008256A8`-`0x008256DE` |
| ³ | `0x0082573D`-`0x0082574A` |
| ⁴ | `0x0082572A`-`0x00825737` |
| ⁵ | `0x00825739` |

</details>

`0x00812A50(L, ok, name)` reads `_errno` first¹. With `ok` not 0 it pushes true with
`0x00810450(L, 1)` and answers 1². Otherwise it pushes nil³, then the `strerror` text
through `0x00810540`, as `%s: %s`⁴ after the name or as `%s`⁵ with no name, then the error
number with `0x00810580`, and answers 3⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00812A6C`-`0x00812A75` |
| ² | `0x00812A78`-`0x00812A86` |
| ³ | `0x00810620` |
| ⁴ | `0x01CB39B0` |
| ⁵ | `0x008F4438` |
| ⁶ | `0x00812A8D`-`0x00812AD0` |

</details>

The closer `0x008262E0` takes the userdata with `0x00812780(L, 1, "FILE*")`¹, calls the import slot `0x008C2F00`
on its first qword and ends in a jump to `0x00812A50(L, result == 0, 0)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01CCBEF0` |
| ² | `0x008262E6`-`0x00826315` |

</details>

`0x00812780(L, arg, name)` answers the userdata at the argument when its metatable is the one the registry holds under
the name¹. For any other argument it raises `%s expected, got %s`, with the name and the argument's type,
through `0x008122D0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008136B0` |
| ² | `0x00812794`-`0x008127DF` |

</details>

`0x008136B0(L, arg, name)` makes that test. It takes the address of the userdata's contents from `0x00811950` and answers
it when the argument has a metatable and that is the same object as the registry's value under the name, else null.
The two values it pushes for this are off the stack again when it returns¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008136CC`-`0x00813720` |

</details>

`io.open`, `os.remove`¹ and `os.rename`² take their names with `0x00812500(L, arg, 0)`,
`luaL_checklstring` with a null length: it answers the string from `0x00811530` and raises `%s expected, got %s`³ for an argument that is not one⁴. Each passes the name as it is to the narrow
`fopen`, `remove` or `rename` (`0x0082571C`, `0x00826ACF`, `0x00826B31`; [runtime
services](../Compiler-And-C-Runtime/runtime-services.md)). Their `luaL_Reg` entries are `open` at `0x01CCC0F0`,
`remove` at `0x01CCC340` and `rename` at `0x01CCC350`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00826AB0` |
| ² | `0x00826B00` |
| ³ | `0x01CCA200` |
| ⁴ | `0x00812514`-`0x00812565` |

</details>

### Objects and the collector

Every collectable object is created by `luaC_newobj`¹. It allocates through `0x00823670`²,
writes the type tag at `+0x08`³ and the current white, global `+0x54` bits `0x3`, at `+0x09`⁴. It then links the object at `+0x00` into the list it is given, or into the all-objects list at global
`+0x60`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081A620` |
| ² | `0x0081A644` |
| ³ | `0x0081A664` |
| ⁴ | `0x0081A670` |
| ⁵ | `0x0081A659`, `0x0081A67A` |

</details>

`0x00823670(L, block, old size, new size)` calls the function at global `+0x00` with the qword at global `+0x08`, the
block and the two sizes¹. A null answer for a new size that is not 0 runs `0x0081A4F0(L, 1)` and
one more call when the global byte `+0x57` is set²; a null answer after that, or with the byte
clear, throws status 4 through `0x0081E2C0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00823688`-`0x008236A5` |
| ² | `0x008236A7`-`0x008236CE` |
| ³ | `0x008236F5`-`0x008236FD` |

</details>

On success the global debt `+0x18`, which makes the next check run a collector step once it is above 0¹, grows by `new size - old size`, the old size counting as 0 for a null block².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081055B`-`0x00810562` |
| ² | `0x0082369D`, `0x008236DA`-`0x008236DD` |

</details>

`0x0081A4F0(L, emergency)` runs a whole collection. With a second argument of 0 it also runs the waiting finalizers
before and after¹; with any other value it runs none².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008197F0` |
| ² | `0x0081A525`-`0x0081A539`, `0x0081A5F6`-`0x0081A602` |

</details>

The collection is a series of steps of `0x0081A690(L, phases)`, which works on until the phase byte, global `+0x55`, is
one whose bit is set in `phases`. `0x0081A4F0` runs to phase 5, the pause between two collections, on to any other
phase, and on to phase 5 again, so that one whole cycle is made¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081A583`-`0x0081A5A5` |

</details>

When the old global byte `+0x56` is 2, or the collector is still marking (phase 0 or 1), `0x0081A4F0` first gives up
that marking and goes over to sweeping, phase 2¹. For an old `+0x56` of
2 it runs on to phase 0 after that cycle².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081A50C`-`0x0081A520`, `0x0081A53E`-`0x0081A57F` |
| ² | `0x0081A5AA`-`0x0081A5B5` |

</details>

At the end `0x0081A4F0` puts the global byte `+0x56` back to its old value. For the run that byte is 0, or 1 when
`emergency` is not 0, and while it is 1 the string table, the text buffer `+0xD8` and the threads' stacks are not made
smaller or freed¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081A52A`-`0x0081A535`, `0x0081A757`-`0x0081A794`, `0x0081B288`-`0x0081B291` |

</details>

`0x0081A4F0` also sets the debt `+0x18` to `-(total / 200 * pause)`, with the total `[+0x10] + [+0x18]`, which
`0x00813F00` keeps the same by changing `+0x10` the other way, and the pause dword `+0xF0`, so that the next collection
waits for that many new bytes¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081A5BA`-`0x0081A5F1` |

</details>

`0x008197F0(L, raise)` empties the list of waiting objects at global `+0xA8`. It puts each object back into the
all-objects list `+0x60` and clears two bits of its mark byte `+0x09`: `0x40`, and `0x10`, which an object with a
`__gc` metamethod has while it is kept out of that list¹. When the phase byte `+0x55` is above
1 and the global byte `+0x56` is not 2, the object also gets the current white².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081A2EB`-`0x0081A2FC` |
| ² | `0x00819830`-`0x0081987B` |

</details>

`0x008197F0` then calls the object's `__gc` metamethod when that is a function¹. The call is
protected, and the thread's byte `+0x49` and the global byte `+0x57`, which allow debug hooks and the collector, are 0
while it runs².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081987E`-`0x0081990B` |
| ² | `0x008198B4`-`0x008198C3`, `0x00819910`-`0x00819914` |

</details>

An error in the metamethod is dropped when `raise` is 0. Otherwise `0x008197F0` throws it on with `0x0081E2C0`, a run-time
error (status 2) as `error in __gc metamethod (%s)` with status 5, where the text is `no message` when the error value
is not a string¹. `0x0081A4F0` passes 1 in both calls.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00819917`-`0x00819988` |

</details>

| Object | Constructor | Tag | Size |
|---|---|---|---|
| C closure | `0x0081ECA0` (`0x0081ECC0`), from `lua_pushcclosure` `0x00810470` (`0x008104C5`) | `0x26` | `(nupvalues + 2) << 4` (`0x0081ECA6`, `0x0081ECB4`) |
| Lua closure | `0x0081ECD0` (`0x0081ECF3`), from `0x00823310` (`0x00823345`), `0x0082BE30` (`0x0082BE61`) and `0x0082E910` (`0x0082E96A`, `0x0082E9C8`) | 6 | `nupvalues * 8 + 0x20` (`0x0081ECE6`) |
| long string | `0x0081EFB0` (`0x0081F003`) | `0x14` | `length + 0x21` (`0x0081EFEB`) |
| short string, up to `0x28` bytes | `0x0081F1F0` (`0x0081F258`), from `0x0081EDC0` (`0x0081EE72`), which `0x0081EFB0` jumps to (`0x0081EFD0`) | 4 | `length + 0x21` (`0x0081F234`) |
| userdata | `0x0081F050` (`0x0081F079`), from `0x00810240` (`0x00810269`) | 7 | `length + 0x30` (`0x0081F071`) |
| table | `luaH_new` `0x0081F6B0` (`0x0081F6C6`), from `lua_createtable` `0x0080F740` (`0x0080F76A`), `0x0081CA00`, `0x008216A0`, `0x00829B10` and `0x0082BE30` | 5 | `0x40` (`0x0081F6C2`) |
| function prototype | `luaF_newproto` `0x0081ED30` (`0x0081ED46`), from `0x00829680`, `0x0082BE30`, `0x0082DCE0` and `0x0082E910` | 9 | `0x80` (`0x0081ED42`) |
| upvalue | open: `0x0081EAA0` (`0x0081EAEC`), from `0x00823310` (`0x00823393`), linked into the thread's open list; closed: `0x0081ED90` (`0x0081EDA7`), from `0x0081D790` (`0x0081D863`) | `0xA` | `0x28` (`0x0081EAE8`, `0x0081EDA3`) |
| thread | `lua_newthread` `0x00813F20` (`0x00813F57`), from `coroutine.create` `0x008150F0` and `coroutine.wrap` `0x00815150` | 8 | `0xD0` (`0x00813F47`) |

The collector's sweeps `0x0081B050`¹ and `0x0081B1A0`² free a dead object through `0x00819C90`.
It picks an arm by tag from the byte table `0x00819D50`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081B0EC` |
| ² | `0x0081B24C` |

</details>

- a Lua closure¹, a C closure², userdata³ and strings⁴ are freed
  at the same size through `0x00823670`; a short string first decrements the string table's count at global
  `+0x38`⁵;
- a table jumps to `0x0081F420`⁶;
- a thread jumps to `0x00813EB0`⁷;
- a prototype jumps to `0x0081EB50`⁸, which frees its vectors and then its `0x80` bytes⁹;
- an upvalue jumps to `0x0081EC10`¹⁰, which frees `0x28` bytes¹¹.
  An upvalue whose value pointer `+0x10` is not its own `+0x18` is first taken out of its list: the qwords `+0x18` and
  `+0x20` are written to `+0x18` of the entry at `+0x20` and to `+0x20` of the entry at `+0x18`
 ¹². The free is a jump to `0x00823670(L, upvalue, 0x28, 0)`¹³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00819CD5` |
| ² | `0x00819CEA` |
| ³ | `0x00819D09` |
| ⁴ | `0x00819D20` |
| ⁵ | `0x00819D12` |
| ⁶ | `0x00819CF4` |
| ⁷ | `0x00819CF9` |
| ⁸ | `0x00819CC0` |
| ⁹ | `0x0081EBEA` |
| ¹⁰ | `0x00819CEF` |
| ¹¹ | `0x0081EC33`, `0x0081EC37` |
| ¹² | `0x0081EC10`-`0x0081EC2C` |
| ¹³ | `0x0081EC30`-`0x0081EC37` |

</details>

No code in the image creates a state (above), so these functions run only on a state built outside the
executable.

Five kinds of record live inside these objects and are never collected on their own:

- a value is `0x10` bytes, the payload at `+0x00` and the tag at `+0x08`: `lua_createtable` pushes a table as
  the pointer¹, the tag `0x45`² and a step of `0x10`³;
- a call frame is `0x50` bytes: a thread's base frame sits at its `+0x80`, every further frame comes from
  `luaE_extendCI` `0x00813E10`⁴ and is freed by `0x00813D90`⁵ or `0x00813E50`⁶.
  `0x00813E10` asks for the frame with `0x00823670(L, 0, 0, 0x50)`, stores it at `+0x18` of the current frame
  `[L + 0x20]`, stores the current frame at its `+0x10` and 0 at its `+0x18`, and answers it⁷;
- the global state shares the `0x2C0` block `close_state` `0x00813D00` frees with the main thread⁸;
- a table's hash nodes are `0x28` bytes, `1 << lsizenode` of them from `setnodevector` `0x00820260`
 ⁹, run by `luaH_resize` `0x0081F9B0`¹⁰, which frees the old vector
 ¹¹; a table without a hash part points at the shared node `0x01CCB8C8`¹²;
- a prototype's local-variable and upvalue descriptors are `0x10` bytes each, in vectors its loader allocates
  (`0x0082E103` in `0x0082E050`, `0x0082E7D7` in `0x0082E790`).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0080F773` |
| ² | `0x0080F776` |
| ³ | `0x0080F77D` |
| ⁴ | `0x00813E24` |
| ⁵ | `0x00813DDE` |
| ⁶ | `0x00813E8E` |
| ⁷ | `0x00813E16`-`0x00813E46` |
| ⁸ | `0x00813D77` |
| ⁹ | `0x008202DE`-`0x008202EB` |
| ¹⁰ | `0x0081F9FB` |
| ¹¹ | `0x0081FB2B` |
| ¹² | `0x00820283` |

</details>

`0x00819990(global state, first, end)` sweeps the keys of a list of tables; it does nothing when first equals
end. Its caller `0x00819610` loads the global state from the `+0x18` of its Lua state¹.
For each table from first, following the link `+0x30` until end, it visits every `0x28`-byte node of the
hash part at `+0x20`, `1 << [+0x0B]` nodes in all. A node whose value tag, the dword `+0x08`, is 0, or
whose key tag, the dword `+0x18`, lacks bit `0x40`, is passed over².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00819631` |
| ² | `0x00819990`-`0x008199EC` |

</details>

For a key tag whose low four bits are 4 the key object at `+0x10`, when not null and with either of bits
`0x3` set in its byte `+0x09`, goes to `0x0081AE20(global state, key)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008199EE`-`0x00819A06` |

</details>

For any other key tag, when the key object's byte `+0x09` has either of bits `0x3` set, the node's value tag
becomes 0¹ and its key tag `0xB`². Before the key-tag store the code tests bit `0x40`
of the key tag³ and bits `0x3` of the byte `+0x09`⁴ once more; both hold on this
path, so the store is always made⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00819A1F` |
| ² | `0x00819A2B` |
| ³ | `0x00819A1A` |
| ⁴ | `0x00819A25` |
| ⁵ | `0x00819A0D`-`0x00819A2B` |

</details>

### Interpreter bodies outside the member list

Three of the largest Lua functions are not in [`lua-runtime-members.tsv`](lua-runtime-members.tsv); each carries Lua's own
messages:

- `0x008216A0` is `luaV_execute`, the bytecode loop: it raises "'for' initial value must be a
  number", "'for' limit must be a number" and "'for' step must be a number". `luaD_call`¹
  and the coroutine resume `0x0081E5A0` (with "cannot resume dead coroutine") and `0x0081E920`, which
  it calls, call it.
- `0x008162F0` is `string.format`: the string library's registration array pairs the name `format`
  with it², and it raises "invalid option '%%%c' to 'format'".
- `0x00827600` is `debug.getinfo`: the debug library's array pairs `getinfo` with it³; its
  default option string is "flnStu" and it raises "function or level expected".

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081D900` |
| ² | `0x01CCAD98` |
| ³ | `0x01CCC6F8` |

</details>


The precompiled-chunk header `0x0082E490` compares, 18 bytes:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u8[4]` | signature | 1B 4C 75 61  "\x1bLua" |
| `+0x04` | `u8` | version | 52  (5.2) |
| `+0x05` | `u8` | format | 00 |
| `+0x06` | `u8` | endianness | 01  little-endian |
| `+0x07` | `u8` | sizeofInt | 04 |
| `+0x08` | `u8` | sizeofSizeT | 08 |
| `+0x09` | `u8` | sizeofInstr | 04 |
| `+0x0A` | `u8` | sizeofNumber | 04  float |
| `+0x0B` | `u8` | integralNumbers | 00 |
| `+0x0C` | `u8[6]` | tail | 19 93 0D 0A 1A 0A  (`0x01CCD300`) |

It reads 17 bytes after the signature byte the parser has already taken¹ and compares all 18 with the
expected header: its first 12 bytes are immediates² and its tail is loaded from
`0x01CCD300` and `0x01CCD304`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0082E4CC` |
| ² | `0x0082E4C7`, `0x0082E4D6`, `0x0082E4DE` |
| ³ | `0x0082E4AE`, `0x0082E4B9` |

</details>

A short read raises `truncated`¹. A mismatch is named by its first difference:
`not a` for the signature², `version mismatch in` for the version or format byte³, `incompatible` for `+0x06` to `+0x0B`⁴ and `corrupted` for the tail⁵. Each goes into `%s: %s precompiled chunk` with the chunk name and is thrown with status 3⁶.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0082E4F7`, `0x0082E56B` |
| ² | `0x0082E521` |
| ³ | `0x0082E52D` |
| ⁴ | `0x0082E536`, `0x0082E544` |
| ⁵ | `0x0082E5BB` |
| ⁶ | `0x0081E2C0` |

</details>

The `PScript` fields `0x00683C30` reads:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x10` | `u32` | length | bit `0x80000000` is a flag and is cleared |
| `+0x18` | `void*` | data | null: nothing is loaded |
| `+0x48` | `void*` | name | low bit is a flag and is cleared |

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| archive files searched | 89,414 (58,894,815,547 bytes) |
| files with a `.lua` name | 0 |
| files containing a Lua 5.2 header start `1B 4C 75 61 52 00` | 0 |
| bare `1B 4C 75 61` matches | 2, inside `anx.webm` and `vnp.webm` video data, followed by `08` and `17`, not `52` |
| files containing `PScript`, `PScheduler`, `PCallerScript`, `PUtilityScripting` or a Lua 5.2 chunk header | 0 of 89,414, among them 0 of the 35,984 `.phyre` files |

### Columns of lua-runtime-lua-math-unaryfunctionadapter.tsv

One row per function, 13 rows in address order. Each body is 54 bytes: it reads its argument with `0x00812590`, widens it to a double, calls an import stub of its own, narrows the result, pushes it with `0x00810640` and returns 1.

`0x00812590(L, arg)` answers the number from `0x00811640(L, arg, &flag)` when the flag is set. Otherwise it takes the name
of type 3 and the name of the argument's type¹, both through `0x00811A70`, formats `%s expected, got %s`² with `0x00810540` and raises it through `0x008122D0(L, arg, message)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008119F0` |
| ² | `0x01CCA200` |
| ³ | `0x0081259A`-`0x008125FE` |

</details>

`0x00810540(L, format, ...)` pushes the finished text as a string and answers it¹. While the global debt
`+0x18` is above 0 it first runs a collector step².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081C020` |
| ² | `0x00810554`-`0x00810574` |

</details>

`0x0081C020(L, format, arguments)` knows six forms: `%s` (a null pointer gives `(null)`), `%c`, `%d`, `%f`, `%p` and
`%%`. Any other raises `invalid option '%%%c' to 'lua_pushfstring'`¹. It
pushes the pieces one by one, `%d` and `%f` as numbers of four bytes, and joins them with `0x008211B0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0081C0C1`-`0x0081C192`, `0x0081C27B`-`0x0081C28A` |
| ² | `0x0081C126`-`0x0081C161`, `0x0081C239`-`0x0081C245` |

</details>

`0x008211B0(L, n)` joins the n values on top of the stack into one string, which takes the place of the lowest. It works
from the top down and joins as many strings and numbers in one step as it can, a number written with `%.14g`¹. When one of the two is the empty string, the other is the result, as a string².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008213A5`-`0x008214A6`, `0x008214CA` |
| ² | `0x0082126F`-`0x0082128C`, `0x0082137B`-`0x00821398` |

</details>

When one of the top two values of `0x008211B0` is neither a string nor a number, it calls the `__concat` metamethod of
the left value, or of the right one when the left has none, and goes on with the answer¹. With
neither it raises the `concatenate` error², and a joined length that is too large raises
`string length overflow`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00821291`-`0x00821376` |
| ² | `0x008214FE`-`0x00821507` |
| ³ | `0x00821409`-`0x00821416`, `0x0082150D`-`0x00821517` |

</details>

`0x008122D0(L, arg, message)` raises `bad argument #%d to '%s' (%s)` with the running function's name. When it has none,
the name is the one under which the global table, or a table in it, holds the function, written `table.key` for one in
a table¹, else `?`. It raises `bad argument #%d (%s)` when there is no running function². For a function called as a method it lowers the argument number by 1,
and number 0 then gives `calling '%s' on bad self`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00813BF0`, `0x00811FD0` |
| ² | `0x008122FC`-`0x00812315`, `0x0081236F`-`0x008123BB` |
| ³ | `0x00812330`-`0x00812368` |

</details>

| Column | Holds |
|---|---|
| `entry` | the function's entry address. The `math` library's registration array names them `sin` (`0x00818AC0`), `sinh` (`0x00818B00`), `cos` (`0x00818B40`), `cosh` (`0x00818B80`), `tan` (`0x00818BC0`), `tanh` (`0x00818C00`), `asin` (`0x00818C40`), `acos` (`0x00818C80`), `atan` (`0x00818CC0`), `ceil` (`0x00818D60`), `floor` (`0x00818DA0`), `sqrt` (`0x00818EA0`) and `exp` (`0x00819000`) |

</details>

## Modding notes

- The game never builds a Lua state. Running Lua needs a state created outside the executable and a
  `PScript` object supplied to `PCallerScript` or `PScheduler`, which no shipped asset declares.
- Plain Lua source is accepted; nothing needs compiling.
- Precompiled chunks must come from a 64-bit Lua 5.2 compiler (8-byte `size_t`) built with a 4-byte float number type.
  A stock x64 `luac` writes number size 8 and the header check rejects it.
- Numbers are single precision: integers are exact only up to 16,777,216.
- A compile error is swallowed by `0x00683C30`; the script silently does not load.
- No standard library is opened, so even `print`, `pairs` and `string` are absent unless the state's
  creator opens them.

## Related

- PhyreEngine: the scripting classes (`PScript`,
  `PScheduler`, `PCallerScript`) and object bindings around this interpreter.
- [Script interpreter](../Scripts-And-Script-Commands/script-interpreter.md): the game's own script
  machine, which runs every shipped script.
- [The member table](lua-runtime-members.tsv): the interpreter's functions, from `0x0080F2E0` up to `0x00830760`,
  217 of the 600 with their Lua 5.2.1 name; the evidence is in each row.
  - 130 are named from the libraries' `luaL_Reg` tables (`print`, `string.format`, `file:read`, the `luaopen_`
    openers).
  - 81 are named from a message only that function uses.
  - 4 are named from their code (`lua_pcallk` `0x00810340`, `index2addr` `0x0080F300`, `lua_gc` `0x0080F800`,
    `lua_getglobal` `0x0080FB20`).
  - 2 are named as on [Phyre Lua bindings](../PhyreEngine/phyre-lua-bindings.md)
    (`lua_pushcclosure` `0x00810470`, `lua_setglobal` `0x00810ED0`).
- [The one-argument math functions](lua-runtime-lua-math-unaryfunctionadapter.tsv): the thirteen `math` functions
  that take one argument.
