[Home](../../README.md) / [Compiler and C runtime](README.md) / Lazy statics and one-time initialisation

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| Lazy statics and one-time initialisation: thread-safe local statics, their guards, the shared lock and the release on exceptions | system | Compiler and C runtime | Program start-up and memory | How FFXII_TZA.exe builds 1,681 function-local statics on first use: the inline gate that compares a per-static guard with the thread's epoch in TLS, the runtime's header, footer and abort routines around one critical section, the 100 ms wait on a condition variable, the 1,545 unwind funclets that reset a guard when a constructor throws, the teardowns registered on first build, and what the statics are, chiefly Phyre class descriptors and type descriptors. | 0x008092FC, 0x0080929C, 0x0080926C, 0x008093C0, 0x00809364, 0x00809124, 0x02EAED40, 0x02EAED68, 0x02EAED70, 0x02EAED78, 0x02EAED80, 0x01F44850, 0x02EAED3C, 0x00189CE0, 0x01F7F5C8, 0x008964A0, 0x005C3B10, 0x02CB5D48, 0x02CB5D58, 0x02CAD140, 0x00630180, 0x0062FF50, 0x006301F0, 0x00630490, 0x006B19A0, 0x005AD8F0, 0x005E5400, 0x00221770, 0x00210EC0 |

## What the player sees

Much of the engine's type information and many of its singletons do not exist when the game starts; each is built the
first time code asks for it, often during a load. If something stops a thread in the middle of such a first build
without letting it finish or unwind, every later thread that needs the same object waits forever: when the game
depends on such a thread it hangs, for example on a loading screen, using little CPU, and does not crash. That
outcome follows from the code below.

## How it works

### The gate at each use

Each function-local static with a dynamic initialiser has a 32-bit guard in `.data` and an inline gate.
From `0x00189CE0`, guard `0x01F7F5C8`:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Read this thread's epoch: the TLS block for index `_tls_index` through `gs:[0x58]`, dword `+0x04`. | `0x02EAED3C`<br>`0x00189D22`-`0x00189D3A` |
| 2 | `cmp [guard], epoch; jle`: when the guard is not greater, the static is ready and the block is skipped without any call. | `0x00189D3D` |
| 3 | Otherwise call `_Init_thread_header(&guard)`. | `0x00189D4C` |
| 4 | If the guard is now -1, this thread builds the object and calls `_Init_thread_footer(&guard)`; any other value means another thread finished it. | `0x00189D51` |

The accessor `0x005C3B10` is the smallest complete case (115 bytes): it returns the static `0x02CB5D48`
whose guard sits at `+0x10`¹, and on first use stores the class descriptor `0x02CAD140` with
bit `0x1` set and a zero beside it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02CB5D58` |

</details>

### Guard and epoch values

- A guard starts at 0 (all lie in the zero-filled part of `.data`, `0x01F7F5C8`–`0x02EBA258`).
- The header sets it to -1 while one thread builds the object.
- The footer increments the global epoch `0x01F44850` and stores the new value in the guard and in the
  thread's epoch. The global epoch starts at `0x80000000`, so a finished guard holds `0x80000001` or more
  and is negative as a signed number.
- The TLS template¹ starts every thread's epoch at `0x80000000`, below every finished
  guard, so a thread's first pass over a finished guard calls the header, which copies the global epoch
  into the thread and returns.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x03004000` |

</details>

### The runtime routines

All of them hold the critical section `0x02EAED40` only briefly:

- `_Init_thread_header`¹ enters the lock and loops: a guard of 0 becomes -1 and the routine
  returns; a guard that is neither 0 nor -1 copies the global epoch into the thread and returns; a guard
  of -1 calls `_Init_thread_wait(100)`² and checks again. It leaves the lock by a tail jump
  to `LeaveCriticalSection`³, so the object is built outside the lock.
- `_Init_thread_footer`⁴ enters the lock, increments the epoch, stores it in the guard and
  the thread, leaves the lock and calls `_Init_thread_notify`⁵.
- `_Init_thread_abort`⁶ enters the lock, sets the guard back to 0, leaves the lock and
  notifies.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008092FC` |
| ² | `0x00809321` |
| ³ | `0x0080935C` |
| ⁴ | `0x0080929C` |
| ⁵ | `0x00809364` |
| ⁶ | `0x0080926C` |

</details>

`_Init_thread_wait`¹ is called from that one site with 100 ms. With no event handle in
`0x02EAED70` it calls `SleepConditionVariableCS(0x02EAED68, 0x02EAED40, 100)`, which releases the lock while
asleep; otherwise it leaves the lock, waits on the event and re-enters. `_Init_thread_notify` wakes all
sleepers (`WakeAllConditionVariable`), or sets and resets the event. Both decode their function pointer
from `0x02EAED78` or `0x02EAED80` as `ror64(cookie xor value, cookie & 0x3F)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008093C0` |

</details>

Each passes the decoded pointer to `0x00809958`, which jumps through the check slot `0x008C31C0`, before
calling it¹. `_Init_thread_wait` returns true when `SleepConditionVariableCS`
returns non-zero², or when `WaitForSingleObjectEx(event, ms, FALSE)` returns 0³. `_Init_thread_header` ignores the result and tests the guard again⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008093F5`, `0x0080938F` |
| ² | `0x0080940D` |
| ³ | `0x0080942D`, `0x00809444` |
| ⁴ | `0x00809326` |

</details>

### Setting up the lock

The C initialiser `0x00809124` creates the lock (`__vcrt_InitializeCriticalSectionEx`, spin count 4000),
looks up `InitializeConditionVariable`, `SleepConditionVariableCS` and `WakeAllConditionVariable` in
`kernel32.dll`, and with all three present initialises the condition variable and stores the encoded
sleep and wake pointers, clearing `0x02EAED70`. If any is missing it stores a `CreateEventW` handle in
`0x02EAED70` instead; failure to find `kernel32.dll` or create the event fast-fails with code 7.

It encodes each pointer as `ror64(pointer, 64 - (cookie & 0x3F)) xor cookie`¹ and
calls `InitializeConditionVariable` through `0x00809958`². The event is
`CreateEventW(NULL, 1, 0, NULL)`, a manual-reset event³. On both paths it registers
`0x00809244` with `atexit`⁴ and returns 0⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008091C1`-`0x008091E7` |
| ² | `0x008091B3`-`0x008091BF` |
| ³ | `0x0080920C`-`0x0080921E` |
| ⁴ | `0x008091EE`-`0x008091F5` |
| ⁵ | `0x008091FF` |

</details>

### A first build that never finishes

The header returns before the object is built and the wait sleeps with the lock released, so a
stuck build blocks only the threads that reach the same guard. Those threads see -1 and wait 100 ms
at a time indefinitely, since only the footer or `_Init_thread_abort` change a -1 guard.

### Release when a constructor throws

For 1,545 guards the compiler emitted a 12-byte unwind funclet, `lea rcx, [guard]; jmp 0x0080926C`, all in
`0x008964A0`–`0x008A6950` (`0x008964A0` serves guard `0x01F7F5C8`). Each funclet's RVA appears in the `.rdata`
unwind maps, and each funclet guard is one of the gate guards. A constructor that throws therefore
resets its guard to 0 and wakes the waiters. The other 136 guards have no funclet.

### Teardown registration

526 of the 707 functions holding these statics call `atexit` inside the guarded block, at 1,541 sites,
so an object's teardown is registered at the moment it is first built and the teardown order follows
the build order. See [static initialisation and teardown](static-initialisation-and-teardown.md) for
what happens to those registrations at exit.

### What the statics are

Many hold Phyre type information:

- The 61 descriptor-pair accessors (115 bytes each, like `0x005C3B10`) are slot 4 of their caller classes' vtables,
  and each fills a two-entry argument-type list `{descriptor | 1, 0}` ([caller type lists](#caller-type-lists)):
  60 for methods without arguments (the receiver, then the 0 end) and one, `0x006AC6F0`, for the caller of a
  one-argument function (`PFunctionCallerConcrete<PEntity *, PWorldMatrix *>`: `PWorldMatrix *`, then the 0 end).
  - Their 27 descriptors are all Phyre class descriptors: the code that fills each one stores a
    `PClassDescriptorConcrete`, `PClassDescriptorForType` or `PClassDescriptorWithoutDefaultConstructor`
    vtable for classes such as `PAnimatableComponent`¹, `PNode`, `PEntity`, `PCamera`,
    `PLight`, `PString` and `PApplication`.
- The 57 pair initialisers each fill a three-entry list: a receiver, one argument and the 0 end. 41 of them take the
  argument's entry from a call to one of nine functions: the type-default
  descriptors `0x00630180` (`PTypeDefault<unsigned int>`), `0x0062FF50` (`<char>`), `0x006301F0`
  (`<float>`) and `0x00630490` (`<bool>`), and lazily built wrapper descriptors for `Vector4`
 ², `Vector3`, `Quat`, `PMatrix4` and `PMatrix4x3`.
- The four type-default functions return a descriptor already filled in `.data`: `0x01F2E5A0`
  (`unsigned int`, `0x006301A7`), `0x01F2E410` (`char`, `0x0062FF77`), `0x01F2E690` (`float`, `0x00630217`) and
  `0x01F2E3C0` (`bool`, `0x006304B7`).
- Their guarded blocks, under the guards `0x02CF950C`, `0x02CF94F8`, `0x02CF9518` and `0x02CF94F4`, only register
  the descriptor's exit teardown with `atexit`³: `0x008AFE50`⁴, `0x008AFE00`
 ⁵, `0x008AFE60`⁶ and `0x008AFEC0`⁷.
- The scalar-conversion tree registrars on [image hardening](image-hardening.md) are 144 more.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02CAD140` |
| ² | `0x006B19A0` |
| ³ | `0x00808B90` |
| ⁴ | `0x006301C8` |
| ⁵ | `0x0062FF98` |
| ⁶ | `0x00630238` |
| ⁷ | `0x006304D8` |

</details>

The largest holders, `0x005AD8F0` and `0x005E5400`, guard 28 statics each.

Plain null-checked singletons are a different pattern with no guard or lock: `0x0018A620` allocates its
object through `0x00210EC0` when the pointer at `0x01F7F5D0` is null. `0x00221770` is a one-argument
allocation thunk to the same entry.

## Layouts

<details>
<summary>Show the memory layouts</summary>

```
guard (u32, .data)
   0           never built
  -1           being built by one thread
  0x80000001+  built; the epoch at which it finished
```

Per-thread TLS block (template at `0x03004000`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x04` | `u32` | epoch | starts `0x80000000` |

Runtime globals:

| Address | Type | Name | Meaning |
|---|---|---|---|
| `0x01F44850` | `u32` | global epoch | starts `0x80000000` |
| `0x02EAED40` | `CRITICAL_SECTION` |  | critical section |
| `0x02EAED68` | `CONDITION_VARIABLE` |  | condition variable |
| `0x02EAED70` | `HANDLE` | event | 0 when the condition variable is used |
| `0x02EAED78` | `u64` | sleep | encoded SleepConditionVariableCS |
| `0x02EAED80` | `u64` | wake | encoded WakeAllConditionVariable |

Descriptor pair static (`0x005C3B10`'s `0x02CB5D48`):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `u64` | descriptor | address \| 1 |
| `+0x08` | `u64` | zero |  |
| `+0x10` | `u32` | guard |  |

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| header and footer call sites | 1,732 each |
| distinct guards | 1,681, in `0x01F7F5C8`–`0x02EBA258` |
| guards gated in more than one function | 19, accounting for 51 extra sites |
| functions holding statics | 707: 454 hold one, the largest 28 |
| unwind funclets calling `_Init_thread_abort` | 1,545, one per guard |
| holders registering teardowns | 526, at 1,541 `atexit` sites |
| `_Init_thread_wait` call sites | 1, timeout 100 ms |

Holders are counted by the function list: `.text` is decoded linearly from every listed function entry, and each
`_Init_thread_header`, `atexit` or `_Init_thread_abort` site counts for the listed function that holds it.

The member lists beside this page, each named `lazy-statics-and-one-time-init-<list>.tsv`:

| List | Members |
|---|---|
| `descriptor-pair-accessors` | 61 accessors with their static, guard and descriptor |
| `magic-static-pair-initialisers` | 57 pair builders that call a descriptor function |
| `magic-static-singleton-guards` | 17 holders whose only calls are header, footer and `atexit` |
| `holders-without-teardown` | 30 further holders that register no teardown |

### Columns of lazy-statics-and-one-time-init-descriptor-pair-accessors.tsv

One row per accessor, 61 rows in address order. Each body is 115 bytes: while the thread's epoch shows the static built it returns the static's address; otherwise, between `_Init_thread_header`¹ and `_Init_thread_footer`², it stores the descriptor's address with bit `0x1` set at the static and 0 at the static's `+8`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008092FC` |
| ² | `0x0080929C` |

</details>

| Column | Holds |
|---|---|
| `entry` | the accessor's entry address |
| `size` | the body length in bytes, 115 on every row |
| `static` | the 16-byte pair the accessor returns |
| `guard` | the guard it passes to `_Init_thread_header` and `_Init_thread_footer`: the static's `+0x10` on every row |
| `descriptor` | the class descriptor whose address the pair holds; 27 distinct values |

</details>

## State

<details>
<summary>Show the state it keeps</summary>

### Caller type lists

Most statics behind a gate are the argument-type lists of Phyre's callers. Each `PMethodCallerConcrete` or
`PFunctionCallerConcrete` class has its own holder in slot 4 (`+0x20`) of its vtable. The holder returns the
address of a static array of 8-byte entries, which it fills inside its guarded block on first use and never
changes afterwards. `0x005C4AD0`, slot 4 of `PMethodCallerConcrete<PAnimationSet, PResult, PCluster &>`
(vtable `0x00D34BD8`), fills `0x02CB59F0`:

```
0x02CB59F0  0x02CAE660 | 1   receiver: PAnimationSet       stored at 0x005C4B35
0x02CB59F8  0x02CF8780 | 1   argument 1: PCluster &        stored at 0x005C4B47
0x02CB5A00  0              end of the list               stored at 0x005C4B1F
0x02CB5A08  guard
```

Every list follows the same rules, checked entry by entry against the template arguments of its caller
class:

- a method's list starts with its class's descriptor (the receiver); a function's list starts with its first
  argument;
- the arguments follow in order; the return type has no entry;
- an entry is a static class descriptor, or the result of a descriptor function the holder calls inside the
  guarded block (`0x00630180` `unsigned int`, `0x0062FF50` `char`, `0x006301F0` `float`, `0x006B19A0` `Vector4`);
- bit `0x1` is set for the receiver and for an argument passed by reference or pointer, and clear for an
  argument passed by value;
- a 0 entry ends the list, and the guard is the next word.

The 61 descriptor-pair accessors hold two-entry lists: 60 of methods without arguments and one of the
caller of a one-argument function¹. The 57 pair initialisers hold three-entry lists: a receiver and one
argument.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006AC6F0` |

</details>

| Entries, end included | Method lists | Function lists |
|---|---:|---:|
| 2 | 60 | 5 |
| 3 | 71 | 0 |
| 4 | 13 | 0 |
| 5 | 4 | 0 |
| 6 | 5 | 0 |
| 7 | 2 | 0 |
| 8 | 1 | 0 |

### Who reads the lists

No instruction reads an entry in place. Apart from the holder's own store and its `lea` of the array, no
RIP-relative, image-base-relative or disp32 reference names any entry. The lists are read through slot 4, by
the animation target binders on the function or method they look up by name (see
[animation binding](../PhyreEngine/phyre-animation-binding.md)):

- `0x005C0B60` compares a function's entry 0 with `0x006B19A0() | 1`¹ and entry 1 with 0
 ²;
- `0x005C0C90` compares a method's entry 1 with `0x006B19A0() | 1`³ and entry 2 with 0
 ⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x005C0C23` |
| ² | `0x005C0C28` |
| ³ | `0x005C0D5A` |
| ⁴ | `0x005C0D60` |

</details>

On a mismatch each logs that the function or method "does not take a single const Vectormath::Aos::Vector4 *
parameter"¹ and binds it anyway. Of the 226 calls and jumps through
`[reg + 0x20]` in `.text`, these two are the only ones that read the result as a type list. No code reads
the receiver entry, or any entry from `+0x18` on.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D31EA0`, `0x00D31F30` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| each row of [lazy-statics-and-one-time-init-state.tsv](lazy-statics-and-one-time-init-state.tsv): the 406 entries of the 161 lists other than the first entries of the 61 descriptor-pair accessors, which are the `descriptor` column of [lazy-statics-and-one-time-init-descriptor-pair-accessors.tsv](lazy-statics-and-one-time-init-descriptor-pair-accessors.tsv) | `void*` | 0 (zero-filled tail of `.data`) | one entry of a caller's type list: its static, offset, guard, holder, caller vtable and class, the entry's type, its value and bit `0x1`, and the holder's abort funclet when it has one (75 of the 161 holders) | the holder, once, inside its guarded block (`set_by`) | `0x005C0B60` or `0x005C0C90` through slot 4, at the sites above (`read_by`); `-` for every other entry |

### The desktop probe

`0x0079E700` keeps `user32.dll` and three of its functions in lazy statics. Behind guard `0x02EACD50` it stores
`LoadLibraryA("user32.dll")`¹. Behind guard `0x02EACD60` it stores `GetProcAddress` results for
`OpenDesktopA`, `CloseDesktop` and `SwitchDesktop` in `0x02EACD58`, `0x02EACD68` and `0x02EACD70`. It then opens
the desktop `"Default"` with access `0x100` (`DESKTOP_SWITCHDESKTOP`), calls `SwitchDesktop` on it and
closes it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0079E7E6` |

</details>

It returns 0 only when the desktop opens and `SwitchDesktop` succeeds, and 1 when the library or any
function is missing, the desktop does not open or the switch fails. The window procedure `0x00798FF0` calls it
for message `0x8001`¹ and calls `0x007A0A80` only on 0, with the byte `0x01F3DA05` set. No other code
uses the two globals below: no RIP-relative, image-base-relative or disp32 reference outside `0x0079E700` names
them.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00799720` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EACD48` | `void*` | 0 (zero-filled tail of `.data`) | module handle of `user32.dll`; 0 means the probe returns 1 | `0x0079E700` (`0x0079E7F3`), once behind guard `0x02EACD50` | `0x0079E700`: the null test (`0x0079E72F`) and the three `GetProcAddress` calls (`0x0079E81D`, `0x0079E831`, `0x0079E84C`) |
| `0x02EACD58` | `void*` | 0 (zero-filled tail of `.data`) | address of `OpenDesktopA`; 0 means the probe returns 1 | `0x0079E700` (`0x0079E83F`), once behind guard `0x02EACD60` | `0x0079E700` (`0x0079E74B`), which calls it at `0x0079E782` |

### Physics enum name records

The physics module's init `0x006A4100` calls `0x0069E790`¹ and then `0x0069E880`². Each
builds a `0x20`-byte record on first use with `0x006CCD80`: `+0x00` the enum's name, `+0x08` the next record,
`+0x10` its table of `{name, value}` pairs and `+0x18` the pair count, which `0x006CCDA0` stores on every call.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006A438F` |
| ² | `0x006A4394` |

</details>

| Record | Guard | Name | Table | Pairs |
|---|---|---|---|---|
| `0x02E4BDC8` | `0x02E4BDE8` | `PCollisionGroup` | `0x00D7A020` | 15: `PE_COLLISIONGROUP_DYNAMIC` 0, `_STATIC` 1, `_CHARACTER` 2, `_LAYER0`-`_LAYER11` 3-14 |
| `0x02E4BDF0` | `0x02E4BE10` | `PRigidBodyType` | `0x00D7A300` | 3: `PE_RIGIDBODYTYPE_STATIC` 0, `_DYNAMIC` 1, `_KINEMATIC` 2 |

Each call then walks the list from `0x02E5BF88` comparing names. Only when its name is absent does it store the
old head in its record's `+0x08` and make the record the head. After the init the head is `PRigidBodyType`,
whose `+0x08` is `PCollisionGroup`, whose `+0x08` is 0. Nothing else reads the list: no RIP-relative,
image-base-relative or disp32 reference outside the two holders names `0x02E5BF88`.

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02E5BF88` | `void*` | 0 (zero-filled tail of `.data`) | head of the enum name records | `0x0069E790` (`0x0069E867`), `0x0069E880` (`0x0069E957`): the new record | `0x0069E790` (`0x0069E81D`), `0x0069E880` (`0x0069E90D`) |
| `0x02E4BDD0` | `void*` | 0 (zero-filled tail of `.data`) | `PCollisionGroup` record `+0x08`: the head when it was linked, 0 | `0x0069E790` (`0x0069E860`) | the list walks of `0x0069E790` (`0x0069E857`) and `0x0069E880` (`0x0069E947`) |
| `0x02E4BDF8` | `void*` | 0 (zero-filled tail of `.data`) | `PRigidBodyType` record `+0x08`: the head when it was linked, `0x02E4BDC8` | `0x0069E880` (`0x0069E950`) | the list walks of `0x0069E790` (`0x0069E857`) and `0x0069E880` (`0x0069E947`) |

### The largest-channel start value

`0x00712910` (called from `0x007125B0` at `0x00712830`) copies a colour of three floats, raising negative channels
to 0, `c[j] = c[j] > 0 ? c[j] : 0`¹. When the target at `[r8]` is positive it scales the
colour so its weighted sum equals the target, `c[j] = c[j] × target / w` with `w = kr × c[0] + kg × c[1] + kb × c[2]`,
unless w is 0²; kr, kg and kb are `0.2126`, `0.7152`, `0.0722` when `r9b` is set, else
`0.29891`, `0.58661`, `0.11448`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0071291A`-`0x0071297F` |
| ² | `0x00712982`-`0x00712A14` |

</details>

When the target is negative it finds the largest channel m, index i, starting from `0x02EA1718` (a later
channel replaces it only when greater). Unless m is 0 it scales, `c[j] = c[j] × (target / m × -1.0)`, so that
channel equals minus the target, and then stores `-target` in `c[i]` exactly¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00712A29`-`0x00712B1D` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EA1718` | `f32` | 0 (zero-filled tail of `.data`) | `-3.40282e+38` (`0xFF7FFFFF`): the lesser of `-FLT_MAX` (`0x01F3C514` with the sign mask `0x01CEBDA0`) and `FLT_MIN` (`0x01F3C510`), the start of the largest-channel search | `0x00712910` (`0x00712A90`), once behind guard `0x02EA171C` | `0x00712910` (`0x00712A9D`) |

`0x007125B0` turns a colour temperature into an RGB scale (r, g, b), which its callers `0x00710FC0` and `0x007110C0`
multiply into a matrix through `0x006F1070`: `M = M × diag(r, g, b, 1)`¹. For the requested
temperature it takes the chromaticity (x, y) from `0x00712380`, forms `X = x × Y / y` and `Z = (1 - x - y) × Y / y`
with the caller's luminance Y², and makes them an RGB colour with `0x006E1530`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007110A0`, `0x007111A0` |
| ² | `0x00712774`-`0x007127B3` |

</details>

`0x00710FC0(effect, index, temperature, value)` and `0x007110C0` hold the temperature between 2000.0¹ and
25000.0²³. Their M is the `0x40`-byte block at
`+0x7A4 + 0x40 * index` of the effect, and each sets the byte `+0x924 + index` to 1 and returns 0⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D10FA8` |
| ² | `0x00D99814` |
| ³ | `0x00710FD0`-`0x00710FFC`, `0x007110D0`-`0x007110FC` |
| ⁴ | `0x00711038`-`0x007110A7`, `0x00711138`-`0x007111A7` |

</details>

Both give `0x007125B0` the luminance 1.0, `value` as the target, a pointer to a dword 0 and a last flag byte of 1. Their
one difference is the flag byte before it: 0 from `0x00710FC0` and 1 from `0x007110C0`, which makes `0x007125B0` return
`1.0 / c[j]` for each channel¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00711008`, `0x00711108`, `0x007127BD`-`0x00712818` |

</details>

`0x00712380(out, temperature)` holds the temperature T between 2000.0 and 25000.0¹. Below 4000.0,
`x = 1.208 - 0.012 * ln(T) * ln(T)`². From 4000.0 to 7000.0,
`x = 2967800 / T^2 - 4607000000 / T^3 + 99.11 / T + 0.244063`³. Above 7000.0,
`x = 1901800 / T^2 - 2006400000 / T^3 + 247.48 / T + 0.23704`⁴. In every case
`y = 2.87 * x - 3 * x * x - 0.275`, and x and y go out as two floats⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0071238D`-`0x007123A7` |
| ² | `0x007123BB`-`0x007123D7` |
| ³ | `0x007123FC`-`0x00712428` |
| ⁴ | `0x00712432`-`0x0071245E` |
| ⁵ | `0x00712466`-`0x00712498` |

</details>

`0x006E1530(out, v, m)` is a general transform: `out[i] = v.x * m[i] + v.y * m[4 + i] + v.z * m[8 + i] + m[12 + i]` over
the floats of `m`, for i from 0 to 2; it returns `out`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006E1534`-`0x006E15D4` |

</details>

On its first call, while the byte `0x01F3CA50` is 1, it clears the byte¹, takes the chromaticity
`0x00712380` computes for 6500 K², makes it an RGB colour with the caller's luminance³, and
keeps the reciprocals of the three channels, `[0x02EA1708 + 4 × j] = 1.0 / white[j]`⁴. Every
call multiplies the requested temperature's colour by them, `c[j] = c[j] × [0x02EA1708 + 4 × j]`⁵, so 6500 K comes out with equal channels.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007126CF` |
| ² | `0x45CB2000` |
| ³ | `0x006E1530` |
| ⁴ | `0x00712748`-`0x00712760` |
| ⁵ | `0x007127D0`-`0x007127E0` |

</details>

A temperature of exactly 6500.0¹ never reaches `c[j] * [0x02EA1708 + 4 * j]`: all three channels get the
magnitude of the target float, or 1.0 when the target is 0, and the fourth output dword is the dword the fifth
argument points to². Every other temperature goes through the two guards `0x02EA1700` and
`0x02EA1714`, which guard no store of their own³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D99810` |
| ² | `0x007125C4`-`0x0071261B` |
| ³ | `0x00712620`-`0x007126AE` |

</details>

The first such call also builds the matrix at `0x02EA16C0` with `0x006E2660`¹. After
`c[j] * [0x02EA1708 + 4 * j]` a non-zero sixth argument makes each channel `1.0 / c[j]`².
`0x00712910` then gets the colour, the target and the seventh argument as its weight choice³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007126C8`-`0x007126D6` |
| ² | `0x007127BD`-`0x00712818` |
| ³ | `0x0071281D`-`0x00712830` |

</details>

`0x006E2660` stores the fixed `4x4` matrix that turns XYZ colours into linear red, green and blue; its first float is
3.2405¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006E2662`-`0x006E26AF` |

</details>

While the seventh argument of `0x007125B0` is 0 each channel is then held between 0 and 1, and a channel above 0 is
raised to the power `0x3EE8BA2F`¹, about 0.4545, with `powf`². The output is the
three channels and, as the fourth dword, the dword the fifth argument points to³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D9976C` |
| ² | `0x00712844`-`0x007128A6` |
| ³ | `0x007128B6`-`0x007128F5` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F3CA50` | `u8` | 1 | the reference white is still to be made | `0x007125B0`, 0 (`0x007126CF`) | `0x007125B0` (`0x007126B3`) |
| `0x02EA1708` | `f32` | 0 (zero-filled tail of `.data`) | 1 / red of the 6500 K colour | `0x007125B0` (`0x00712748`) | `0x007125B0` (`0x007127D0`) |
| `0x02EA170C` | `f32` | 0 (zero-filled tail of `.data`) | 1 / green of the 6500 K colour | `0x007125B0` (`0x00712758`) | `0x007125B0` (`0x007127D8`) |
| `0x02EA1710` | `f32` | 0 (zero-filled tail of `.data`) | 1 / blue of the 6500 K colour | `0x007125B0` (`0x00712760`) | `0x007125B0` (`0x007127E0`) |

</details>

## Modding notes

- Hook a holder before its gate or after it, never between the header and the footer. Returning early,
  suspending or killing the thread, or leaving by `longjmp` in that span leaves the guard at -1.
- A guard read from another process tells you the state: 0 never built, -1 being built (a stuck build if it stays
  there), anything else built. The finished values rise in the order in which the builds ended: an object built inside
  the constructor of another has the lower value, although the outer one was needed first.
- Do not write guards: a built value hands out an unbuilt object, and 0 over a built one constructs it a
  second time.
- Do not read one of these objects at load time: its address is fixed, but its contents are built only at first use.

## Related

- [Static initialisation and teardown](static-initialisation-and-teardown.md): the eager initialisers
  and the C initialiser that creates the lock.
- [Image hardening](image-hardening.md): the cookie used to encode the wait pointers, and the
  scalar-conversion registrars.
- [Object construction and destruction](object-construction-and-destruction.md): the objects these
  statics hold.
- [`exception-handling.md`](exception-handling.md): the unwind maps that hold the guard-release funclets.
- [Class hierarchy](../Engine-Core/class-hierarchy.md): the Phyre descriptor classes by RTTI.
- [`lazy-statics-and-one-time-init-holders-without-teardown.tsv`](lazy-statics-and-one-time-init-holders-without-teardown.tsv):
  the further holders that register no teardown, each with its size, its class, the number of `.data` globals it
  writes and the functions it calls (30 rows).
- [`lazy-statics-and-one-time-init-magic-static-pair-initialisers.tsv`](lazy-statics-and-one-time-init-magic-static-pair-initialisers.tsv):
  thread-safe local-static accessors that install a tagged pair of descriptor pointers and return the static: the
  133-byte ones only store, the 134- and 138-byte ones also call one initialiser of their own; with each one's size
  and the functions it calls (57 rows).
- [`lazy-statics-and-one-time-init-magic-static-singleton-guards.tsv`](lazy-statics-and-one-time-init-magic-static-singleton-guards.tsv):
  the holders whose only calls are `_Init_thread_header`¹, `_Init_thread_footer`² and the
  `atexit` wrapper³, with each one's size (17 rows).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x008092FC` |
| ² | `0x0080929C` |
| ³ | `0x00808B90` |

</details>

The tables have one row per function. In the pair-initialiser table `address` is where it starts, `size` its length
in bytes and `targets` the functions it calls directly; the singleton-guard table has `address` and `size`. In the
holders table `entry` is where it starts, `bytes` its length, `data_globals_written` the number of `.data` globals
it writes, `external_callees` every function outside it that it calls or jumps to, other than the guard's header and
footer, by name, and `class` what it initialises:

- `PAIR` (14): two `.data` globals 8 bytes apart;
- `TABLE` (7): a constant table, computed through a maths routine such as `cosf`, `sinf` or `powf`;
- `CACHED_PTR` (5): a pointer another function returns, the singleton `0x005CDA30` returns or `0x0018A620() + 8`;
- `NAMED_RECORD` (2): a `{name, 0, 0, 0}` record built by `0x006CCD80` (`PCollisionGroup`, `PRigidBodyType`);
- `COMPUTED_CONST` (1): one float, computed in the holder;
- `EMPTY_GUARD` (1): nothing between the guard's header and footer.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 4 calls with 3 other topics</summary>

**Platform** (explained on [bigfile archive](../Game-Files-And-Data-Tables/bigfile-archive.md), [runtime services](runtime-services.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00798FF0`](../PhyreEngine/phyre-application.md) (on phyre application) | calls | [`0x0019A510`](runtime-services.md) (on runtime services)<br>[`0x0079E700`](lazy-statics-and-one-time-init.md) |

**Steam and achievements** (explained on [steam integration](../Steam-And-Achievements/steam-integration.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00798FF0`](../PhyreEngine/phyre-application.md) (on phyre application) | calls | [`0x007A0810`](../Steam-And-Achievements/steam-integration.md) (on steam integration) |

**Saving, loading and settings** (explained on [screen mode and aspect](../Graphics/screen-mode-and-aspect.md))

Each row is a function this page names (left) and the functions from this topic it calls (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00798FF0`](../PhyreEngine/phyre-application.md) (on phyre application) | calls | [`0x001DFD40`](../Saving-Loading-And-Settings/game-settings.md) (on game settings) |

</details>
