[Home](../../README.md) / [Third-party libraries](README.md) / YEBIS and PPFX

| title | kind | category | group | summary | addresses |
|---|---|---|---|---|---|
| YEBIS and PPFX: the post-effect library, how the game starts and drives it, its licence check and the EnableYebis switch | system | Third-party libraries | Library details | Silicon Studio's YEBIS post-effect library (its core is named PPFX) as linked into the game: its address span and identity, the source paths and diagnostic log it carries, the API entry points, how the renderer creates its context and runs it each frame, the licence verifier and why the shipped licence never reaches its date test, and the EnableYebis switch with its delayed form. | 0x006DA880, 0x006DA8A0, 0x006DA8F0, 0x006DAA50, 0x006DA990, 0x006DAA70, 0x006DE780, 0x006DFF40, 0x0071D9E0, 0x006FF900, 0x0070BA00, 0x00707560, 0x006DF480, 0x006CBD20, 0x006CBEA0, 0x00193DA0, 0x0018E470, 0x00194290, 0x00194A30, 0x001F3300, 0x00167990, 0x02E5BDE0, 0x02EA0B70, 0x02EA0B3C, 0x02EA0B90, 0x00D86C00, 0x00717760, 0x0065E530, 0x006CBAA0, 0x0078A530, 0x0072A320, 0x00E21F90 |

## What the player sees

The remaster's glare around bright light and its depth of field come from a bought-in post-effect library, Silicon
Studio's YEBIS, whose core calls itself PPFX. The game hands it each rendered frame and it writes the finished image.
The Glare and DepthofField options in the settings switch those two effects; the `EnableYebis` configuration key
switches the whole pass off, and then the frame is shown without the library's effects. The library also carries a
licence check with an expiry message, which the shipped game never prints.

The `EnableYebis` value is read from the scene and map configuration files, where 1 means on. A script command can
also switch the pass, and can ask for the change to wait a set number of frames.

## How it works

### The library in the image

The library is the code from `0x006DA880` to `0x007911DF`. Its identity is in its own type names and
texts:

- RTTI `Yebis::YebisPfxMemoryAllocatorD3D11` (`0x01F70BC8`, vtable `0x00D86BD8`) and
  `Yebis::PfxShimD3D11`¹, beside `PPFX::CPfxMemoryAllocator` (vtable `0x00D8E1E8`) and
  `PPFX::IPfxContext_Dx11`.
- The licence text `FeatureId = YEBIS_D3D11, ...`² and the messages "YEBIS Expiration
  Problem"³ and "The YEBIS library passed over the expiration date : %s"⁴.
- The string `TjmjdpoTuvejp`⁵, which is `SiliconStudio` with every character raised by
  one; no code or data refers to it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x01F70C38` |
| ² | `0x00D86C00` |
| ³ | `0x00D8F1A8` |
| ⁴ | `0x00D8F690` |
| ⁵ | `0x00D8F1C8` |

</details>

No version text is in the image. The library's diagnostics carry the date "Feb 18 2016".

### Source paths

The image holds 25 distinct PPFX source paths: 24 relative `..\src\` `.cpp` paths and one absolute
header, `d:\bamboo\build\yeblic-ppfxlic-bl2015\src\gpu\GPUClassUtil.h`. Code loads them at 363
places. They are the file argument of the library's tagged allocation:

- At 230 places the next call is the allocator `0x006DA880(allocator, size, file, line, name)`.
- At 99 places it is `0x006DA980`, an empty function (`ret 0`) that exception-unwind code calls with
  the same arguments.

So a path names the source file of the code that made the allocation, and a function that loads
`..\src\GPU\GPUDepthOfField.cpp` is that file's code.

### The diagnostic log

`0x006DF480` is the library's log. It has 801 direct call sites, 800 calls and the tail jump at
`0x00788471`, every one inside the library. At 798 of them every path into the call loads a literal
format string; the other three¹ print a message the function
assembled on the stack.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00727604`, `0x007276A0`, `0x007277A0` |

</details>

Seven calls are shared by branches that load different strings, so 422 distinct strings reach the
log over 835 string-and-call pairs. Most are a prefix naming the source file followed by the
message, such as "..\src\GPU\GPUPostEffect.cpp(%d) : Feb 18 2016 PPFX ERROR: " (113 sites).
The game's own code never calls it.

`0x006DF480` formats the message into the `0x800`-byte buffer `0x02EA0BA0` (`__stdio_common_vsprintf`, `0x006DF4CC`) and
passes it to the callback in `0x02EA0B88` when one is set¹, otherwise to `OutputDebugStringA`². The only store to `0x02EA0B88` is `0x006DF3A0`, which no instruction calls and no 8-byte pointer in the
image names, so the messages go to the debugger output. On both paths it returns the formatter's result, or -1
when that result is negative³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006DF4EF` |
| ² | `0x006DF4FA` |
| ³ | `0x006DF4D2`-`0x006DF4E0`, `0x006DF4F1`, `0x006DF500` |

</details>

Each call site tests two words first:

- `0x01F3BA80`, 2 in the image, must be at least 1 before a message of any kind;
- `0x01F3BA90`, 1 in the image, before the 240 ERROR messages, and `0x01F3BA8C`, 1 in the image, before the 41
  WARNING messages, so both kinds print;
- `0x02EA0B40`, 0, before the 86 plain messages that name their source file and line, and `0x02EA0B44`, 0, before
  15 plain messages such as the `IPfxBaseContext::Initialize()` banner, so none of those prints.

While `0x02EA0B44` is 0, each of the device functions `0x00725AA0`, `0x00725C80`, `0x00725E40`, `0x00725FF0`, `0x007261B0`,
`0x00726360`, `0x00726550`, `0x00726700`, `0x007268C0` and `0x00726A70` also skips one more block (for example `0x00725AF5`).

No instruction stores any of the five words: no RIP-relative store, address-forming instruction or 8-byte pointer
names them, and no base-plus-displacement operand reaches them through the image base.

### Methods named by their diagnostics

The messages a function prints name its method:

| Function | Method |
|---|---|
| `0x006DE950` | `ppfxInitialize()` |
| `0x00708110` | `CPostEffect::SetMultisampleMode` |
| `0x0070B780` | `CPostEffect::BeginPostEffectScene` |
| `0x0070B990` | `CPostEffect::EndPostEffectScene` |
| `0x0070CD40` | `CPostEffect::SetFramebuffer`, which refuses to run between Begin and End |
| `0x00705520` | `CPostEffect::Uninitialize`, which returns `0x80004005` between Begin and End |
| `0x006E04F0` | `IPfxBaseRenderToTexture::Initialize` |
| `0x006E07A0` | `IPfxBaseRenderToTexture::Uninitialize` |
| `0x007067E0` | `CPostEffect::UpdateAlternateFrame` |
| `0x00707880` | `CPostEffect::SetLightShaftEnable` |

`0x007067E0` is `CPostEffect::UpdateAlternateFrame` by its log string¹. With a null `m_pGPUDevice` (`+0x20`)
it returns `0x80004005`; with the byte `+0x00` set it returns the same, after the ERROR line of `0x00D96A70` (source
line `0xC33`) when the levels `0x01F3BA80` and `0x01F3BA90` are both at least 1; otherwise it calls
`0x007247E0(m_pGPUDevice)` and returns 0². The only direct call or jump to it is the jump of the
thunk `0x006DB460`, which loads `[0x02EA0B70]`; no direct call or jump and no stored address in the image names that
thunk.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D96A70` |
| ² | `0x007067E4`-`0x00706833` |

</details>

`CPostEffect::SetLightShaftEnable`¹ reads the byte `+0xFC` of `m_pRenderGlare` (`+0x110`) and tests it
against the enable². With it set, the enable byte goes to `+0x60` of the `0x68`-byte record
`[+0x6F0]` + `+0x6F8` x `0x68`, written 0 and then 1 for a non-zero enable, and the call returns 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00707880` |
| ² | `0x00707884`-`0x007078AC` |
| ³ | `0x007078AE`-`0x007078E8` |

</details>

With that byte clear a zero enable returns 0 and a non-zero one returns 1, after the WARNING line
`CPostEffect::SetLightShaftEnable(): Initialize() with PFXINIT_LIGHTSHAFT flag for light shafts.` (`0x00D94BB0`, source
line `0x2BDA`) when the levels `0x01F3BA80` and `0x01F3BA8C` are both at least 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007078ED`-`0x0070791C` |

</details>

### Render states the D3D11 device refuses

Three render-state methods of `IGPUDevice` do nothing and return `0x80004001` (E_NOTIMPL):
`0x00724EC0` DepthTestEnable, `0x00724F50` DepthFunc and `0x00724FF0` AlphaFunc. Each counts its calls¹. It prints its "is not supported" warning only when the count
is 0 or leaves 25 when divided by 100, and only while `0x01F3BA80` and `0x01F3BA8C` are both non-zero.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x02EA1988`, `0x02EA198C`, `0x02EA1990` |

</details>

### Messages no code prints

No instruction or stored pointer in the image refers to these texts:

- "IGPUDevice::ApplyRenderState_AlphaTestEnable() is not supported (DX10/11)."¹;
- the three log lines of
  `CDepthOfField::ApplyDepthOfField_ApertureFilterLevel_EAPERTUREFM_DISC_ApplyApertureFilter`
  (`0x00DA8660` failed, `0x00DA8710` succeeded, `0x00DAADB0` the call).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D9C8A0` |

</details>

### Start-up

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The static initialiser `0x00167990` builds the game's allocator object `0x02E5BDE0` with the vtable of `Yebis::YebisPfxMemoryAllocatorD3D11`: the base constructor `0x006DA860` stores the vtable `0x00D8E1E8` and the initialiser replaces it with `0x00D86BD8`.<br>• It zeroes the allocation count `+0x08` and the byte count `+0x10` and stores the head `0x02E5BDF8` in the six tree words `+0x18` to `+0x40`.<br>• It sets up the node pool at `+0x48` with `0x0067FFB0(pool, 0x40, 8, 8, "PMapPair")`, which stores the name at the pool's `+0x08`, `0x40` at `+0x18`, 8 at `+0x1C` and at `+0x20`, and zero at `+0x00` and `+0x10`.<br>• It ends by registering the teardown `0x008B6E00` with `atexit`, through a tail jump.<br>• The teardown stores the vtable `0x00D86BD8` in `0x02E5BDE0`. While the root `0x02E5BE10` is neither the head `0x02E5BDF8` nor 0, it erases that node with `0x0067FE20(head, node)` and calls `0x0016D6A0(node)`, an empty function, so nothing is freed there. Then it calls `0x006803D0(pool)` and `0x00680030(pool)` on the pool `0x02E5BE28` and `0x0067F580(head)` twice. | `0x001679A4`<br>`0x001679B0`<br>`0x001679B9`, `0x001679BF`<br>`0x001679D2`-`0x001679F5`<br>`0x02E5BE28`<br>`0x00167A1D`<br>`0x0067FFB8`-`0x0067FFDA`<br>`0x00808B90`<br>`0x00167A2E`<br>`0x008B6E14`-`0x008B6E1B`<br>`0x008B6E30`-`0x008B6E54`<br>`0x008B6E56`-`0x008B6E7B` |
| 2 | The renderer's start-up `0x006253D0` creates the integration object (`0x0065E5D0`, kept at `0x02D38540`) and marks it ready: `0x0065E580` (call at `0x0062549D`) sets its byte `+8` to 1. |   |
| 3 | The first frame that runs the pass calls `0x006CBD20` through `0x0065E5A0`; see the next section. |   |

### The integration object

`0x0065E5D0` allocates the 16-byte object once through `0x00210EC0` and builds it with `0x0065E530`, which
clears its record pointer and ready byte¹, allocates a `0x78`-byte record through
`0x00210EC0`² and fills it with `0x006CBAA0`³. When that allocation returns null, the record
pointer stays 0⁴. `0x0065E530` returns the object⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0065E549`, `0x0065E54C` |
| ² | `0x0065E553` |
| ³ | `0x0065E565` |
| ⁴ | `0x0065E560`, `0x0065E56D` |
| ⁵ | `0x0065E570` |

</details>

That constructor clears the context and shim pointers at `+0x00` and `+0x08`¹ and stores
nine fixed values: 1000.0 at `+0x10`, 1.0 at `+0x14`, 10.0 at `+0x18`, 1000.0 at `+0x1C`, 0.1 at `+0x20`, the
byte 1 at `+0x24`, 1.0 at `+0x68`, 10000.0 at `+0x6C` and 45.0 at `+0x70`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006CBAAD`, `0x006CBAA9` |
| ² | `0x006CBAA2`-`0x006CBAE1` |

</details>

The frame work `0x00193DA0` reaches the record only through one-line wrappers, each of which loads the
record pointer from the object's `+0x00` and jumps to the integration function:

| Wrapper | Target | Call in `0x00193DA0` |
|---|---|---|
| `0x0065E5B0` | no target: true when the record's context pointer is set | `0x00193DD1`, `0x00193DF5` |
| `0x0065E5A0` | `0x006CBD20`, create the context | `0x00193DE8` |
| `0x0065E6C0` | `0x006CC2F0` | the branch taken when the command's `+0x99` is set |
| `0x0065E6A0` | `0x006CC1F0`, the first block of scene values | `0x00193E11` |
| `0x0065E6B0` | `0x006CC260`, the second block | `0x00193E36` |
| `0x0065E670` | `0x006CC1E0`, glare, with mode 1 and 1.0 (`0x01CEBBA8`) added | `0x00193E6C` |
| `0x0065E630` | `0x006CC170`, scale and mode; the mode passes through `0x006CBD00`, which returns its second argument | `0x00193EB4` |
| `0x0065E610` | `0x006CC090`, depth of field | `0x00193F40` |
| `0x0065E5C0` | `0x006CBEA0`, the render targets and the effect run | `0x00193F58` |

### Creating the context

`0x006CBD20` runs on the first post-processed frame:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | Once (flag `0x01F31F70`), it installs `0x02E5BDE0` as the library's allocator and gives the library the licence text `0x00D86C00` (`0x006DAA50`, which copies it to `0x02EA0B58`). | `0x006DA8F0` |
| 2 | It creates the context (`0x006DA990`, a `0x18`-byte `PPFX::IPfxContext_Dx11`), through the jump `0x006DEF20`, and stores it at its first argument's `+0x00`. Only step 1 is behind the flag; this and the steps below run on every call. | `0x006CBD6D`, `0x006CBD72` |
| 3 | It builds a default parameter block and fills in four fields: 16/9 (1.777778, `0x008C5B38`) at `+0x20`, 0 at `+0x38`, the size `0x780` at `+0x48` and 2 at `+0x88`. | `0x006CBBC0`<br>`0x006CBDD7`-`0x006CBDF3` |
| 4 | It calls `0x006DAA70(context, record, 3, 5, 0x20001, parameters)`: the flags `0x20001` are the fifth argument, and `record` is three 8-byte words, the second argument's `+0x110` and two zeros. On failure (non-zero, `0x006CBE11`) it logs "Failed to initialize PPFX context." through the game's log `0x005CDAA0` at level 2 and carries on. | `0x006CBE0A`<br>`0x006CBD7C`-`0x006CBD8D` |
| 5 | It calls `0x006DB4C0(context, 0)` and `0x006DC5C0(context, 0, 5.0)`, then builds a `Yebis::PfxShimD3D11` object and hands it the context: `0x20` bytes from `0x00210EC0`, vtable `0x00D899A8`, 0 at `+0x10` and the context at `+0x18`, kept at the first argument's `+0x08`. | `0x009146E4`, `0x006CBE27`-`0x006CBE39`<br>`0x006CBE3E`-`0x006CBE73` |

When `0x00210EC0` returns null in step 5, the body stores 0 at the first argument's `+0x08` and writes the context to
address `0x18`, which faults¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006CBE53`, `0x006CBE69`-`0x006CBE73` |

</details>

`0x006DAA70` is `IPfxBaseContext::Initialize`. It runs the licence verifier once (flag `0x01F3BB28`) and keeps the result
at `0x02EA0B90`; with a negative result it returns that result and creates nothing. Otherwise, when `0x02EA0B70` holds no
block yet¹, it allocates the `0xD40`-byte global block (constructor `0x006FF5D0`, skipped when
the allocation fails, `0x006DABAA`) and stores it at `0x02EA0B70`; an existing block is kept. `0x006DAA70` then runs
`CPostEffect::Initialize`² on it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006DAB76`-`0x006DAB7D` |
| ² | `0x006FF900` |

</details>

`0x006DE950` is `ppfxInitialize()`, named by its log lines ("==== ppfxInitialize() ====", `0x00D8ED08`). No call, jump
or stored pointer in the image reaches it: the game starts the library through `0x006DAA70`. It has no licence step
and, unlike `0x006DAA70`, never keeps an existing block:

- it releases an existing global block (`0x006DEB40`, when `[0x02EA0B70]` is not null; `0x006DE9B2`-`0x006DE9BC`);
- it allocates the `0xD40`-byte block¹, constructs it², stores it at `0x02EA0B70` and runs
  `CPostEffect::Initialize`³ on it with its own five arguments⁴. A null
  allocation skips the constructor⁵, so 0 is stored and `0x006FF900` is given a null block, whose
  byte `+0x00` is the first thing it reads of the block⁶;
- on a negative result it logs the failure and returns 0⁷;
- otherwise it logs the GPU memory in use, the dword `+0x9F0` of the object at the block's `+0x20`, in bytes, KB
  and MB, and returns 1⁸.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006DA880` |
| ² | `0x006FF5D0` |
| ³ | `0x006FF900` |
| ⁴ | `0x006DE9C1`-`0x006DEA1F` |
| ⁵ | `0x006DE9EE` |
| ⁶ | `0x006FF9C3` |
| ⁷ | `0x006DEA28`-`0x006DEA67` |
| ⁸ | `0x006DEA6C`-`0x006DEB0F` |

</details>

`CPostEffect::Initialize`¹ first logs "==== CPostEffect::Initialize() ====" at line `0xF07` while
`0x01F3BA80` and `0x02EA0B40` are at least 1. It answers `0x80004005` while the byte `+0x00` is set, after logging "Cannot
be called while BeginPostEffectScene() and EndPostEffectScene()." at line `0xF23` while `0x01F3BA80` and `0x01F3BA90` are
at least 1². Otherwise it clears the bytes `+0x00` and `+0x02`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FF900` |
| ² | `0x006FF98C`-`0x006FF9F8` |
| ³ | `0x006FF9FD`-`0x006FFA00` |

</details>

It takes the pointer `+0x48`, or `+0x20` when that is null, and while `+0x20` and that pointer are both set it calls
slot `+0x18` of `+0x20` with it¹. While `+0x48` is null it then calls
`0x00705520(object, that pointer)`, and `+0x48` is set to null².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FFA0A`-`0x006FFA45` |
| ² | `0x006FFA4A`-`0x006FFA5B` |

</details>

Near its end `CPostEffect::Initialize` calls slot 0, `InitializeDevice`, of each member below with the device `+0x20`.
A negative answer is logged at the member's first line, "...->InitializeDevice() failed (0x%x: %s).", with the text
`0x0071B3C0` gives for it, while `0x01F3BA80` and `0x01F3BA90` are at least 1; a success is logged at its second line,
"...->InitializeDevice() succeeded.", while `0x01F3BA80` and `0x02EA0B40` are at least 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00703949`-`0x00704437` |

</details>

| Member | Name in the log text | Call | Lines (failed, succeeded) |
|---|---|---|---|
| `+0x108` | `m_pRenderBuffer` | `0x00703957` | `0x2010`, `0x2019` |
| `+0x128`, when not null | `m_pGlareModulatorWork` | `0x007039E8` | `0x2026`, `0x202D` |
| `+0x120`, when not null | `m_pEffectColorAlphaDestinationWork` | `0x00703A79` | `0x2036`, `0x203D` |
| `+0x110` | `m_pRenderGlare` | `0x00703AFC` | `0x2048`, `0x2052` |
| `+0x118`, while the byte `+0x130` is set | `m_pDepthOfField` | `0x00703B8C` | `0x205F`, `0x2068` |
| `+0x148`, when not null | `m_pMotionBlurInternalVelocityTexture` | `0x00703C1D` | `0x207C`, `0x2085` |
| `+0x150`, when not null | `m_pAmbientOcclusion_NormalDepthTexture` | `0x00703CAE` | `0x2090`, `0x2097` |
| `+0x158`, when not null | `m_pAmbientOcclusion_NormalDepthTexture_ReducedVertical` | `0x00703D3F` | `0x209F`, `0x20A6` |
| `+0x160`, when not null | `m_pAmbientOcclusion_NormalDepthTexture_Reduced` | `0x00703DD0` | `0x20AE`, `0x20B5` |
| `+0x168`, when not null | `m_pAmbientOcclusion_Result_Reduced` | `0x00703E61` | `0x20BD`, `0x20C4` |
| `+0x170`, when not null | `m_pAmbientOcclusion_Result_Reduced2` | `0x00703EF2` | `0x20CC`, `0x20D3` |
| `+0x178`, when not null | `m_pAmbientOcclusion_Result_Reduced3` | `0x00703F83` | `0x20DC`, `0x20E3` |
| `+0x180`, when not null | `m_pAmbientOcclusion_Result_ReducedVertical` | `0x00704014` | `0x20EB`, `0x20F2` |
| `+0x188`, when not null | `m_pAmbientOcclusion_Result` | `0x007040A5` | `0x20FA`, `0x2101` |
| `+0x1B8`[i], when not null | `m_ppFeedbackBuffer[%d]` | `0x0070415D` | `0x2110`, `0x2121` |
| `+0x1F8`[i] `+0x60`, when not null | `m_pAutoExposureParam[%d].m_pQuerySceneLuminance` | `0x0070428C` | `0x2133`, `0x213C` |
| `+0x200`[i] `+0x40`, when not null | `m_pAutoFocusParam[%d].m_pQuerySceneDepth` (failed), `.m_pQuerySceneLuminance` (succeeded) | `0x007042F7` | `0x2147`, `0x2150` |
| `+0x190`[i] | `m_ppTemporalAntialias_History[%d]` | `0x00704402` | `0x2160`, `0x2167` |

The last four rows are walked for i from 0 below the count `+0x328`, the feedback list and the history only while
`+0x1B8` and `+0x190` are set; the per-view records are `0x68` bytes at `+0x1F8` and `0x48` bytes at `+0x200`¹. After each feedback buffer's call, slot `+0x80` of each of its `+0x3C` entries, taken through
`0x007141C0`, is called with 1². A failed history entry calls `0x00705520(object, 0)` and its
answer is returned at once³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070411A`-`0x00704446` |
| ² | `0x00704169`-`0x007041B7` |
| ³ | `0x00704489`-`0x00704496` |

</details>

`0x0072F930` then runs on the texture utility, logged as `pTexUtil->InitializeDeviceSharedTexturePool()` at the lines
`0x2170` and `0x2176`¹. The utility's byte `+0x22250` is set to 1, the byte `+0xCE4` and the
words `+0x00` and `+0x08` are cleared, and the setters start with `0x00706760(object, 0)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007044A3`-`0x00704516` |
| ² | `0x0070451B`-`0x0070453A` |

</details>

`BeginPostEffectScene`¹ first calls slot `+0x1C0` of the object `+0x20` and keeps the answer².
It stores its second argument at `+0x598`, its fourth, a float, at `+0x59C` and its fifth at `+0x5A0`³. It makes the scene slot `+0x4C8` current at `+0x4D8`. A sixth argument of 0 or more stores 0
in `0x02EA1900`, calls `0x00722900(0x1F, 0, 0, 0, 0, 1.0, 0, 0, 0)`, keeps that answer in place of the first, and makes
`[+0x4CC]` plus that argument current⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070B780` |
| ² | `0x0070B7B5` |
| ³ | `0x0070B7CB`-`0x0070B7E0` |
| ⁴ | `0x0070B805`-`0x0070B850` |

</details>

The current slot goes to `+0xA0` of the render buffer `+0x108`, and `0x0075BFC0(buffer, [+0x594], 0x7FFFFFFF)` runs¹. While the byte `+0x147` is clear it then calls
`0x0075CD90(buffer, the current slot, 1, the second argument, the third, the float, the fifth, 0, 0, flag)` and keeps
that answer; the flag is `0x30000` when bit `0x10000000` of the second argument is set, else `0x10000`². A float below 0 is passed there as 0 while the byte `+0xCCC` is set and as 1.0 otherwise³; `+0x59C` holds the float as it came.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070B856`-`0x0070B87C` |
| ² | `0x0070B881`-`0x0070B913` |
| ³ | `0x0070B7C6`-`0x0070B7F8` |

</details>

With `+0x147` set it makes no such call. If the output target `+0x60` is then null it answers `0x80004005` and leaves
the byte `+0x00` as it was¹; when the levels `0x01F3BA80` and `0x01F3BA90` are both at least 1 it
first logs, through `0x006DF480`, a PPFX ERROR line, source line `0x2728`: "CPostEffect::BeginPostEffectScene(): At
least SetEffectSource() must be called if Initialize() was called with PFXINIT_RENDERSCENE_EXTERNAL flag."

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070B895`-`0x0070B8D8` |

</details>

Otherwise it looks at the answer it kept last. A negative one is returned, after an ERROR line under the same two
levels, source line `0x273D`: "CPostEffect::BeginPostEffectScene(): m_pRenderBuffer->SetRenderTarget() failed (0x%x:
%s).", with the answer and the text `0x0071B3C0(answer)` gives for it. Any other answer sets the byte `+0x00` to 1 and
`BeginPostEffectScene` returns 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070B915`-`0x0070B95B` |

</details>

`0x00708110` is `CPostEffect::SetMultisampleMode(mode)`. While the byte `+0x00` is set, which its message calls
being between `BeginPostEffectScene` and `EndPostEffectScene`, it logs and returns `0x80004005`¹. Otherwise it stores the mode at `+0x590`² and:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00708114`-`0x0070814D` |
| ² | `0x00708159` |

</details>

- with byte `+0x147` set it stores 0 at `+0x594` and returns 1¹;
- else it looks at the object at `+0x108`: whether its `+0x68` is not null, and whether either dword `+0xC0` or
  `+0xC4` of the object at its `+0x60` is not 0²;
- with `+0x68` null, mode 3 becomes mode 0 and mode 1 is refused: it logs "Cannot set multisample mode to
  PFXMSM_SINGLESAMPLE" and returns `0x80070057`³;
- with both dwords 0, mode 2 is refused the same way with "PFXMSM_MULTISAMPLE"⁴;
- a mode still 3 stores 1 at `+0x594` and at `+0xA4` of the `+0x108` object, mode 2 stores 0 at both and any
  other mode stores itself⁵. These paths return 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00708152`-`0x0070816E` |
| ² | `0x00708173`-`0x007081A6` |
| ³ | `0x007081AA`-`0x007081B4`, `0x007081F9`-`0x00708230` |
| ⁴ | `0x007081B6`-`0x007081F4` |
| ⁵ | `0x00708235`-`0x00708264` |

</details>

A refused mode has already been stored at `+0x590`. The game passes mode 0 both times: `0x006DB4C0`, which
`0x006CBD20` calls with 0¹, jumps here with the global block `[0x02EA0B70]`², and `CPostEffect::Initialize` calls it with 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006CBE25`-`0x006CBE27` |
| ² | `0x006DB4C0`-`0x006DB4C7` |
| ³ | `0x007051B2`-`0x007051B7` |

</details>

`CPostEffect::ApplyAmbientOcclusion`¹ takes a mode and one more value. It answers `0x80004005`
while the byte `+0x00` is set, and for a mode other than 2 and 3 while the pointer `+0x60` is null².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070BB00` |
| ² | `0x0070BB0A`-`0x0070BB90` |

</details>

Each of the two refusals first logs an ERROR line through `0x006DF480` when the levels `0x01F3BA80`
and `0x01F3BA90` are both at least 1: source line `0x6D77`, "CPostEffect::ApplyAmbientOcclusion(): Cannot be
called while BeginPostEffectScene() and EndPostEffectScene().", or source line `0x6D84`,
"CPostEffect::ApplyAmbientOcclusion(): Call SetEffectSource() before call ApplyAmbientOcclusion()."¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070BB12`-`0x0070BB3E`, `0x0070BB61`-`0x0070BB8B` |

</details>

Otherwise it calls `0x006FC160(object, its third argument)`, `0x006F3BE0(object)`, `0x007142F0()`, whose result it
keeps, and `0x00714560()`¹, and chooses what the pass draws from. For mode 1 and for every
mode not named here it is the pointer `+0x60`. Modes 2 and 3 pass null, and mode 3 also sets the pass's
fourth argument to 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070BBC2`-`0x0070BBDE` |
| ² | `0x0070BBE5`-`0x0070BC01` |

</details>

Mode 0 also uses `+0x60` while the byte `+0x8E0` of the device `+0x20` is set. With that byte clear it first
calls `0x007422F0(kept result, pointer +0x60, texture, twelve constants)` with the texture of a work slot of
the render buffer `+0x108`, and then uses that slot's texture¹. The slot index is the
object's dword `+0x4D0`, and -1 stands for the buffer's current slot, its `+0xA0`; the texture is the slot's
entry in the buffer's list `+0x48`, or null when the slot is not below the buffer's count `+0x3C`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070BC06`-`0x0070BCF3` |

</details>

The other twelve arguments of that `0x007422F0` call are constants: 0, the address of four floats of 1.0, a 0
dword, two 0 bytes, the floats 0 and 0, the dword 1, the floats 0 and 1.0, the address of two null qwords,
and 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070BC17`-`0x0070BCC0` |

</details>

`ApplyAmbientOcclusion` then calls the pass `0x006F61F0(object, that source, [+0xD38], the mode-3 byte, 1)`¹ and `0x006FC200(object)`², and returns the latter's answer when negative, else 0³. It tests the answer of none of the six calls before `0x006FC200`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070BD0D` |
| ² | `0x0070BD15` |
| ³ | `0x0070BD22`-`0x0070BD37` |

</details>

`0x006F61F0` does nothing while its last argument, a byte on the stack, and the byte `+0xD30` are both 0, and always
answers 0¹. When its third argument is null it takes the texture of the slot
`+0x4E0`, -1 standing for the render buffer's current slot, and passes it beside that argument; otherwise it passes
null there².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F61FE`-`0x006F621C`, `0x006F6587` |
| ² | `0x006F629B`-`0x006F62F3` |

</details>

It builds the frame's projection with `0x006E42C0`: the half height h is `[+0x5A4] * [+0x5B0]`, with the near distance
`+0x5A4`, the half width w is `h * [+0x348]`, and the window is shifted by the pair `+0x5B4`, so left and right are
`w * ([+0x5B4] - 1)` and `w * ([+0x5B4] + 1)`, bottom and top `h * ([+0x5B8] - 1)` and `h * ([+0x5B8] + 1)`, with the
near and far distances `+0x5A4` and `+0x5A8`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F62F7`-`0x006F6393` |

</details>

`0x006E42C0` writes a 4x4 off-centre perspective matrix from a left, right, bottom, top, near and far value; its two
byte arguments pick the depth range and the handedness. The depth runs from 0 to 1 when the first is 0 and else from
-1 to 1. The float `+0x2C`, which makes w from z, is 1 when the second is not 0 and else -1, and the floats `+0x20`,
`+0x24` and `+0x28` change their sign with it¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006E42C0`-`0x006E43F1` |

</details>

The draw is `0x00741680` on the texture utility with the seven AO textures `+0x150` to `+0x180`, where `+0x178` falls
back to `+0x168` when null, the two textures above, the second argument, the projection, the near and far distances,
the sample count `+0xBEC`, the floats `+0xBF0` to `+0xC00` and `+0xC14` to `+0xC1C`, the byte `+0xD31`, the dwords
`+0xBB8` and `+0xC20`, the qword `+0xBC0`, copies of the vectors `+0xC04`, `+0xBC8` and `+0xBD8`, 4 when the fourth
argument is set and 0 otherwise, and a last byte 0¹. Its answer is not kept.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F6398`-`0x006F6549` |

</details>

### Each frame

The frame routine `0x001F3300` returns at once while the byte `0x01DFE0C4` is 0¹. Otherwise, when the
context in its second argument has its bit `0x1` bracket open², it closes it with
`0x00600A60(ctx, 3)`³ and opens it again with `0x005FEFD0(ctx, 0)` before it returns⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F3317` |
| ² | `0x00609710`, `0x001F3325` |
| ³ | `0x001F3339` |
| ⁴ | `0x001F3429` |

</details>

Then it calls `0x00194A30`¹, which applies a delayed `EnableYebis` change: it stores
`+0x1F0 - 1` only while `+0x1F0 > 0`, and copies `+0xA1` to `+0xA0` when that store leaves 0².
`0x00194A30` also runs a one-time setup: while the block's byte `+0x19B` is 0, when `0x001DC510()`
returns non-null and `0x001FDF70` returns 1 for that result, it calls `0x00193A00` and `0x00193A80` on the
block and sets `+0x19B`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F3346` |
| ² | `0x00194A41`-`0x00194A55` |

</details>

`0x001DC510()` returns the `0x18`-byte object `[0x01F82D10]`, made once when `0x001DDAB0()` answers non-zero and null until
then, or when `0x00210EC0(0x18)` gives nothing¹. Its dwords `+0x00`, `+0x04` and
`+0x08` start at 0², with the defaults 1.0, 0.5 and 0.6 at `+0x0C`, `+0x10` and `+0x14`³; `0x001DC3D0(object)` then fills it and the pointer is stored⁴.
`0x001FDF70(object)` returns its first dword.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001DC51F`-`0x001DC54A`, `0x001DC582` |
| ² | `0x001DC54E`-`0x001DC551` |
| ³ | `0x001DC554`-`0x001DC562` |
| ⁴ | `0x001DC56C`-`0x001DC576` |

</details>

`0x001DC3D0` returns 0 on both paths¹; it stores nothing while `0x001DDAB0()` gives null². Otherwise, with h the value `0x002256A0(object)` returns for the object `0x001DDAB0()` gives³, it stores 0 at `+0x08`, h / 1080 at `+0x0C` and h / 1080 x 0.6 at `+0x14`, or 1.0 and 0.6
when h is not above 0, 0.5 at `+0x10` and 1 at `+0x00`⁴. It does not store the dword `+0x04`,
which the constructor left at 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001DC44A` |
| ² | `0x001DC3D9`-`0x001DC3E1` |
| ³ | `0x001DC3E3`-`0x001DC3EB` |
| ⁴ | `0x001DC3F8`-`0x001DC444` |

</details>

The setup copies its values into the block, each reader falling back to the default unless the first or second dword
is 1 (the last needs the first dword):

| Block field offset | Reader | Value | Clamp |
|---|---|---|---|
| `+0x19C` | `0x00193940` through `0x001DC460` | `+0x08`, else 0 | 0 to 3; a negative value gives 0 |
| `+0x1A0` | `0x00193A00` through `0x001DC4A0` | `+0x0C`, else 1.0 | at least 0 |
| `+0x1A4` | `0x001939A0` through `0x001DC480` | `+0x10`, else 0.5 | 0 to 1.0 |
| `+0x1EC` | `0x00193A80` through `0x001DC4C0` | `+0x14`, else 0.6 | at least 0 |

`0x00193A00` repeats the test itself, `0x001DC510()` not null and `0x001FDF70(object)` equal to 1, and stores nothing when
it fails¹. When it passes it calls `0x00193940(block)`², makes the same test once
more and, only when it holds again, stores `+0x1A0` from `0x001DC4A0(0x001DC510())`, at least 0³.
Either way it ends in a jump to `0x001939A0(block)`⁴, so that one call fills `+0x19C`, `+0x1A0` and
`+0x1A4`; `0x00193A80` fills `+0x1EC`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00193A09`-`0x00193A23` |
| ² | `0x00193A28` |
| ³ | `0x00193A2D`-`0x00193A5D` |
| ⁴ | `0x00193A6D` |

</details>

The frame routine then asks `0x0018E470`, which is true when the integration object is ready and the render
parameter block's byte `+0xA0` is set. Only then does it build the post-process command¹
whose work is `0x00193DA0`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018EEE0` |

</details>

| Step | What happens | Where in the code |
|---|---|---|
| 1 | With no context yet, it creates one. When the command's byte `+0x99` is set, it calls `0x006CC2F0` instead, whether a context exists or not. `0x006CC2F0` releases a context through its slot `+0x08` and a shim through its slot 0 with 1, and clears each pointer, so step 2 then stops the frame's work. | `0x006CBD20`<br>`0x00193DB8`-`0x00193DC2`<br>`0x006CC2FF`-`0x006CC321` |
| 2 | With no context, it stops. |   |
| 3 | It passes two blocks of scene values. `0x006CC1F0` keeps the last first block: while its byte `+0x24` is 0 it calls `0x006DB900(target, kept block +0x28, 1)` and `0x006DB8C0(target, new block, 1)`, the target being `[[+0x08] + 0x18]`, and it always copies the new `0x40` bytes to `+0x28`-`+0x67` and stores 0 at `+0x24`. | `0x006CC1F0`, `0x006CC260`<br>`0x006CC1FA`-`0x006CC228`<br>`0x006CC22D`-`0x006CC24C` |
| 4 | Glare: with the Glare option on, `0x006CC1E0` hands the command's two glare values to `CPostEffect::SetGlareParameters`; with it off, 1.0 and 0.0. | `0x00707560` |
| 5 | `0x006CC170` passes a scale and mode: 2.0 and mode 2 when the command's byte `+0x98` is set; otherwise 1.0 with mode 1 when the byte `+0x9A` is set and mode -1 when it is clear. `0x006CC170` first asks `0x006DC4B0(target, -1)` for a float and calls `0x006DC820(target, that float, scale, mode, 32.0, -3.4028235e38)`. | `0x00193E7F`, `0x00193E87`<br>`0x00193E8F`-`0x00193EAE`<br>`0x006CC182`-`0x006CC193`<br>`0x006CC198`-`0x006CC1C5` |
| 6 | Depth of field: with the DepthofField option on, `0x006CC090` passes the enable byte, a picture height of 35 mm for the lens (divided by 1000) and the focus values; off, it passes the effect disabled.<br>• `0x006CC090` calls `0x006DBC20(target, enable)` and does the rest only while the byte is set.<br>• While enabled it first passes its auto-focus byte, its sixth argument, through `0x006DC600(target, 0, byte)`; with that byte set it calls `0x006DC760(target, 0, seventh, eighth)` and `0x006DC700(target, 0, 0.1, 100.0)`, and the float `0x006DC650(target, -1)` returns replaces the focus distance.<br>• Last it calls `0x006DBC60(target, focus distance, fourth argument, fifth argument / 1000)`. | `0x006CC0B8`<br>`0x006CC0BF`<br>`0x006CC0CB`-`0x006CC0D8`<br>`0x006CC0DF`<br>`0x006CC0E1`-`0x006CC131`<br>`0x006CC134`-`0x006CC150` |
| 7 | `0x006CBEA0` passes the three render targets the command holds and runs `CPostEffect::ApplyEffects` (`0x0070BA00`, through `0x006DB660`).<br>• In `0x006CBEA0` a target whose byte `+0x08` is set counts as null. The first target's texture and size (`+0x90`, `+0x94`) go to `0x0070D360` through `0x006DD5F0`, and the second's to `0x007116A0` through `0x006DD700`.<br>• `0x007116A0` sets the byte `+0x6FD` to 1 and looks its third argument, the texture, up in the map `+0xC8`. The object found there goes to `SetDepthFactorSource` as its texture: `0x007114F0(this, kind, texture, 0, parameter, float, float)`, the kind being `0x007116A0`'s second argument and the last three its seventh, eighth and ninth. `0x007116A0` returns that call's answer.<br>• With no object there, a texture for which the map `+0xB8` holds a non-null entry is passed on as no source at all, both pointers null. Any other texture is first made through `0x006F1F60(object, texture, the fourth, fifth and sixth arguments, two stack addresses)`; a negative answer of it is returned, and otherwise the pointer it left goes on as the texture.<br>• The third target's `+0x28`, or `+0x20` while its byte `+0x09` is set, goes to `0x0070D270` through `0x006DD570`. The shim's `+0x08` and `+0x10` both take the first target.<br>• After the run `0x006CBEA0` takes the context lock, calls the state reset `0x0061C2B0` on the device context at `+0x110` of the object `0x00624670` returns and releases the lock. It ignores the result of `ApplyEffects`. | `0x006CBECF`, `0x006CBF3B`, `0x006CBFCC`<br>`0x006CBF2E`<br>`0x006CBFC7`<br>`0x007116AC`-`0x0071170E`<br>`0x00711798`-`0x007117C9`<br>`0x00711714`-`0x00711758`<br>`0x0071175A`-`0x00711793`<br>`0x006CBFDA`-`0x006CC01A`<br>`0x006CBF37`, `0x006CC023`<br>`0x00615BC0`, `0x006CC03E`<br>`0x006CC04C`-`0x006CC058`<br>`0x00616700`, `0x006CC066` |

Before it builds the command, `0x001F3300` compares its object's `+0x18` with the screen index `0x01F82EC0`¹
and passes the result to the builder `0x0018EEE0` as the fifth argument². After the build, when they match
and the device byte `+0xD48` of `0x00796E20()` is set, it calls `0x00189530(manager, 0)` on the render manager
`0x00189120()`³. Otherwise it hands `0x001EE8E0` the manager's targets from `0x001867C0`, `0x001867B0` and
`0x00186660`⁴. Whether or not it built the command, it then calls `0x00188730(manager)`⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001F3351` |
| ² | `0x001F3375` |
| ³ | `0x001F33A9` |
| ⁴ | `0x001F33C1`-`0x001F3408` |
| ⁵ | `0x001F3415` |

</details>

`CPostEffect::UpdateParameters_Base` (`0x006F7660`, named by its log text) sets the frame's gate bytes after a call of
`0x006FD580`. The byte `+0x71E`, while set, turns off every gate in the next two paragraphs but `+0x9DD`.

Ambient occlusion `+0xD30` needs `+0xBE8` and the floats `+0xBF0`, `+0xBF4`, `+0xBF8` above 0. Temporal anti-alias
`+0xD31` needs `+0xC24` and not both `+0xC30` at least 1.0 and `+0xC34` equal to 1.0; `+0xD32` repeats it for the mode
`+0xC28` = 2¹. Gaussian blur `+0xD08` needs `+0xA1E` and one of the floats `+0xA20` to `+0xA28`
not 0, `+0x9D5` needs `+0x9D4` and one of the floats `+0x9E0` to `+0x9EC` not 0, `+0x9DD` is 1 when `+0x9D4` and
`+0x9DC` are set, and `+0xC55` is `+0xC54`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F768E`-`0x006F7727` |
| ² | `0x006F772D`-`0x006F781E` |

</details>

After a call of `0x006FDD10`, `+0xD27` is the byte `+0x98C`, `+0xD26` is 1 when `+0xD27` or the byte `+0x994` is set,
and `+0xD28` needs the byte `+0xF8` and the pointer `+0xF0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F7824`-`0x006F788A` |

</details>

`+0xD29` is 1 when the byte `+0x78`, the depth-of-field gate `+0xCE3` and the pointer `+0x70` are set and there is a
depth-factor source: kind `+0x470` = 8, or `+0x468` or `+0x58` not null¹. The motion-blur
values are reset: `+0xD20` and `+0xD10` to 0, `+0xD09` to 0 and `+0xD0C` to -1, its old value, the type `0x006FC760`
set, kept as the frame's type².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F7883`-`0x006F78E4` |
| ² | `0x006F78D2`-`0x006F78FB` |

</details>

The motion-blur test runs only while `+0xA39` is set, `+0x71E` is clear and the floats `+0xA44` and `+0xA48` are both
above 0¹. It hands `+0xA4C` to `0x0072F060` on the texture utility, stores 1 in the utility's
dword `+0x22258` when the byte `+0xA40` is set and 2 when it is clear, builds this frame's and the previous frame's
projections with `0x006E42C0`, and takes five flags from `0x006F8410` and the level from `0x006FE4C0`². The work texture is that of the slot `+0x4D0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F78CA`-`0x006F7934` |
| ² | `0x006F797E`-`0x006F7B2B` |

</details>

`0x006F8410(object, five byte pointers)` compares this frame's camera with the previous frame's and answers 0. It stores
each of its five flags only where the pointer is not null¹. The first flag is 1 when the places
in the fourth rows of the two camera matrices, the floats `+0x604` to `+0x60C` and `+0x684` to `+0x68C`, are farther
apart than `+0xA5C`; the second is 1 when they are apart at all².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F86D8`-`0x006F872C` |
| ² | `0x006F855C`-`0x006F8601` |

</details>

The third flag is 1 when the view's edges differ, worked out from the tangent of the half angle, `+0x5B0` against
`+0x5C8`, and the projection offsets, `+0x5B4` and `+0x5B8` against `+0x5CC` and `+0x5D0`¹. The
fourth is 1 when one of the first three floats of the first three rows of the matrices `+0x5D4` and `+0x654` differs². The fifth is 1 when the second, third or fourth is³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F841A`-`0x006F8559` |
| ² | `0x006F85EA`-`0x006F86BB` |
| ³ | `0x006F86C5`-`0x006F86D6` |

</details>

The depth window `+0xD18` is cleared and filled by `0x006FE620` when `0x006FE590` answers true¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F7B6C`-`0x006F7BB4` |

</details>

The type picks the routine that counts the recurrences: 0 `0x007449B0`, run only when the fourth flag is set; 1
`0x00744B90`, when the third or the fourth is; 2 `0x007472C0`, when the fifth is or `+0xA80` is not 0¹. Any other type counts none. The blur length is a float the routine writes, for type 0 the
length of its pair `(x * [+0x348], y)`, and then becomes `length / size`, size being the work texture's dword `+0x60`². Type 2 also gives the velocity-map scale, another float it writes, `/ size`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F7BB9`-`0x006F7EBE` |
| ² | `0x006F7F01`-`0x006F7F0D` |
| ³ | `0x006F7ED9`-`0x006F7EF2` |

</details>

`+0xD09` becomes 1, with the type stored back in `+0xD0C`, the count in `+0xD10` and the scale in `+0xD20`, when the
count is not 0 and the length is above `+0xA58`. The length test is passed over for type 2 with `+0xA80` not 0 and the
byte `+0xA60` clear, and for type 2 when the first flag of `0x006F8410` is set¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F7F11`-`0x006F7F59` |

</details>

After that `+0xD14` and `+0xD15` are both 1 when `+0xD09` is set with a type of 2 or more, and `+0xD14` is also 1 when
`+0xD09` and `+0xA39` are set, `+0xA3C` is 1 or 2 and `0x007282F0` accepts the window `+0xA64`, `+0xA68`¹. With `+0xD31` set and the mode `+0xC28` 1 or 2, `+0xD20` is at least `+0xC38`². The depth-of-field gate `+0xCE3` is cleared when the byte `+0x48F` is set and the high half
of the encoding word `+0x730` is 7³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F7FA0`-`0x006F8001` |
| ² | `0x006F8008`-`0x006F8044` |
| ³ | `0x006F8048`-`0x006F8063` |

</details>

It derives `+0xD2A` to `+0xD2E` (their rows say how), copies the pair `+0xA6C` to `+0xA94` and sets `+0xA9C` to -1, or
to `+0xA84` with `+0xD2D` = 1 when `+0xA80` is 2 and the pointer `+0xA88` is set¹. With
`+0xD20` above 0 and `+0xA80` = 0 both floats of `+0xA94` take `+0xD20`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F8157`-`0x006F81A4` |
| ² | `0x006F81AB`-`0x006F81D4` |

</details>

The velocity-map textures `+0xAA0` and `+0xAA8` are cleared and, while `+0xD2C` is set, picked. With a texture
`+0xA88`, the mode `+0xA80` = 1 gives `+0xAA8` = `+0xA88` and `+0xAA0` = `+0x148`, 0 gives `+0xAA0` = `+0x148`, and
any other mode `+0xAA0` = `+0xA88`. Without it `+0xAA0` is `+0x148`, or the texture of the slot `+0x50C` when that is
null. The glare texture `+0xA0` is cleared¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F81DC`-`0x006F825F` |

</details>

`+0xCE5` is 1 when `+0xD2B` is set, the kind is 8 and neither `+0x468` nor `+0x58` is set. With it set, the byte
`+0x09` clear and an effect source `+0x60`, the function answers `0x80004005` before `+0xD2F`, `+0xCE6`, `+0xCFC` and
`+0xCFD` are written; while `0x01F3BA80` and `0x01F3BA90` are at least 1 it first logs line `0x477A`, "If
SetEffectSource() is called, depth texture cannot be used as dpeth factor source."¹. Otherwise
it writes those four and answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F8266`-`0x006F82F7` |
| ² | `0x006F82F8`-`0x006F8406` |

</details>

### The auto-exposure pass

`0x006F4390(effects, source)` works on the view's `0x68`-byte auto-exposure record R, `[+0x1F8] + 0x68 x` the view
`+0x1F0`¹, and on the object M at R's `+0x60`. It returns 0, at once when the byte `+0x55B` is
set².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F440F`-`0x006F4421` |
| ² | `0x006F43B2`-`0x006F43C0` |

</details>

It first calls `0x006FE7F0`, then `0x00781990(M, v)` with the first value `0x006FE7F0` gave, before any test of M¹. With M not null it sets two of M's fields and calls `0x00781240(M)`²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F440A`-`0x006F442C` |
| ² | `0x006F4431`-`0x006F450E` |

</details>

- `+0x500` = `(t - 6) / 6` in whole numbers, held to 0..16. `t` is a whole number cut from R's float `+0x24`:
  `+0x24 / +0x6D4` (the time step) when R's dword `+0x20` is 0, with a negative `+0x24` counted as 0.5; `+0x24`
  itself, not below 0, when it is 1; and 0 otherwise;
- `+0x504` = `1 - 0.05^(time step x 6 / 0.1)`.

When R's byte `+0x00` differs from its copy `+0x5C`, R's `+0x50` is cleared¹; the copy is
refreshed at the end².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F4513`-`0x006F451D` |
| ² | `0x006F4C0D`-`0x006F4C11` |

</details>

The measuring part runs while R's byte `+0x00` is set and its float `+0x1C` is 0 or less¹. R's
counter `+0x4C` picks the work. Below 5 the pass draws the source into one fifth of M's texture `[M + 0x50]`: a strip
0.2 of the texture's height, starting at `counter x 0.2` of it, with the y scale and y offset of R's four floats
`+0x0C` cut the same way².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F4545`-`0x006F455A` |
| ² | `0x006F4560`-`0x006F464F`, `0x006F4744`-`0x006F4773` |

</details>

When the byte `+0x8EB` of the object `+0x20` is set, it draws only at counter 4, into the whole texture¹. The draw binds the texture², calls `0x0070B2A0` and `0x006F1CD0`, then `0x00769FC0`,
and ends with `0x00722900`; the byte `+0x160` of the object `+0x110` is held at 0 for its length³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F4571`-`0x006F45BC` |
| ² | `0x00722E80` |
| ³ | `0x006F4654`-`0x006F484D` |

</details>

At counter 5 or more, once `0x00781180(M)` answers 0 or more, the counter becomes -1 and
`0x00781190(M, +0x728, +0xC68, +0x5A4, +0x5A8, 0)` is called¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F485C`-`0x006F48AB` |

</details>

`0x00781180` hands the object `[M + 0x48]` to `0x00780840`, which answers below 0¹ when its qword `+0x28` is
null or its float `+0x7C` is below 0, else the first negative answer of slot `+0x30` of its `+0x44` occlusion queries
(`PPFX::IGPUQueryOcclusion`) from `+0x48`, else 0². That slot answers 0 only for a query that
was made and whose state `+0x28` is neither below 0 nor 1³. Whether `0x00781190` was called or
not, R's `+0x54` takes M's float `+0x64` through `0x00781920`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x8000FFFF` |
| ² | `0x00780846`-`0x00780898` |
| ³ | `0x00789250`-`0x00789292` |
| ⁴ | `0x006F48B0`-`0x006F48B9` |

</details>

`0x00781190(M, a, b, c, d, flag)` first calls `0x007808B0` on the object `[M + 0x48]` and returns its answer when that is
below 0.

`0x007808B0` answers what `0x00780840` answers when that is below 0. Otherwise it sets the object's float `+0x7C`, the
last measured brightness, to -1.0, so that no new measurement starts until `0x007804C0` has stored the next one there¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007808D0`-`0x007808E0`, `0x00780544`-`0x00780573` |

</details>

With its third argument, the flag, set it runs `0x00731E80`, a jump to `0x00731DB0`, which puts the drawing state of the
device object `[utility + 0x28]` back¹: it calls that object's slots `+0x130`, `+0x138` with -1
and `+0x148` with 0, which set its dword `+0xA04`, the number of the draw state in use, and the twenty dwords from
`+0xA1C` to -1 and the draw state chosen last, `+0xA08`, to 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00780900`-`0x00780914` |
| ² | `0x00725280`-`0x0072528C`, `0x007252C0`-`0x00725330`, `0x007254A0`-`0x007254AD` |

</details>

`0x00731DB0` then sets the rasterizer, depth and blend states `+0x48`, `+0x50` and `+0x58` through `0x00725700`, empties
all `0x80` texture places of the pixel, vertex and geometry stages and takes the stream-output buffers off¹. For the texture places it hands over the `0x80` pointers from the device object's `+0x4E0`,
which the constructor `0x007243E0` sets to 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00731DBD`-`0x00731E67` |
| ² | `0x007243FE`-`0x0072444F` |

</details>

`0x007808B0` then ends the drawing into render target 0 with `0x00722900`, as it does again after two draws that succeed¹. Between the two calls it draws the texture `[M + 0x50]`, or the
object's `+0x90` when that is null, down through the object's `+0x88` textures from `[+0x80]`² and draws
the last of them into the texture `+0x38`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00780924`-`0x00780952`, `0x00780972`-`0x00780996` |
| ² | `0x007800C0` |
| ³ | `0x00780260`, `0x007808C9`-`0x00780969` |

</details>

`0x007808B0` returns a negative answer of `0x007800C0` or `0x00780260` at once, else 0¹. When it
answers 0 or more, `0x00781190` stores a, b, c and d at place `[M + 0x58] % 17` of the four float rows `+0x3F0`,
`+0x434`, `+0x478` and `+0x4BC`, sets the byte `+0x5C` to 1 and answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00780962`-`0x0078099B` |
| ² | `0x00781196`-`0x00781219` |

</details>

`0x007800C0(object, texture)` goes through the `+0x88` textures in order. It draws only into one whose width, the dword
`+0x5C`, is below that of the picture it draws from, and that one is then the next picture to draw from. When any was
drawn into, the last texture of the list goes to the object's `+0x90`, else the given texture. The answer is always 0,
also when a draw¹ fails².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007422F0` |
| ² | `0x007800E0`-`0x00780257` |

</details>

`0x00780260(object)` draws the texture `+0x90` into the texture `+0x38`¹. The object's mode
`+0x68` then picks how the result gets to the CPU. Modes 1, 2, 3 and 5 copy it to the texture `+0x98` with the
context's slot `+0x178`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00780293`-`0x00780344` |
| ² | `0x00780396`-`0x00780409`, `0x00780412`-`0x0078041A`, `0x00780452`-`0x0078048C` |

</details>

After the draw `0x00780260` stores `[[+0x28] + 0x28] % max(1, [0x02EA1970])` at `+0xAC`, and in mode 5 it zeroes the
counter `+0xA4` before the copy¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00780372`-`0x0078038D`, `0x00780467` |

</details>

Mode 1 also reads the result back at once with `0x0077FFE0`, and mode 3 calls the slots `+0x30` and `+0x40` of the
object `+0x48` before the draw and its slot `+0x48` after the copy¹. Mode 4 draws it with `0x0074D960`, which gets the `+0x40` objects from `+0x48` on². A negative answer of that slot `+0x48` or of `0x0074D960` is returned, else 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0078029E`-`0x007802B1`, `0x0078041F`, `0x007803C8`-`0x007803CF` |
| ² | `0x00780429`-`0x00780449` |

</details>

`0x0074D960(utility, texture, objects, count, weights)` binds the target `+0x22288` with the depth surface `+0x22290` of
the texture utility¹ and returns a negative answer of that at once². For each
object it calls the object's slot `+0x40`, draws the texture with `0x00738700` and calls the object's slot `+0x48`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00722E80` |
| ² | `0x0074D988`-`0x0074DA04` |

</details>

`0x00738700(utility, flag, texture, weights, options)` uses the technique handle `+0x22130`,
`tech_AnalyzeIntensityTest`, for the flag 0, and `+0x2212C`, `tech_AnalyzeIntensity`, for any other¹. It hands the dword `options` on to the draw `0x007330B0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00738718`-`0x00738731` |
| ² | `0x007387BC`-`0x00738800` |

</details>

In that draw a clear bit `0x20000` of `options` puts the effect's begin and end calls around it, the begin call with
the low 16 bits¹. With the bit `0x10000` clear the shape has three
corners in place of four: one triangle of twice the width and height, which covers the rectangle².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073312E`-`0x00733158`, `0x00733407`-`0x00733426` |
| ² | `0x0072FCE7`-`0x0072FDC1` |

</details>

A clear bit `0x40000` of `options` first puts the draw state chosen last, the device's dword `+0xA08`, in use, by the
device's slot `+0x140` with -1 and 1¹. That is `0x00725340(device, number, skip)`, where -1
stands for `+0xA08`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00733104`-`0x00733128` |

</details>

`0x00725340` sets the blend state (`OMSetBlendState`) when the low five bits of the number differ from those of the
number in use, `+0xA04`: the low three pick the blending, the bits `0x18` the channels written. It sets the rasterizer
state (`RSSetState`) when the bit `0x20`, the scissor test, differs. With -1 at `+0xA04`, which the slot `+0x130` puts
there, it sets both¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072534C`-`0x0072547E`, `0x00723CDA`-`0x00723F23` |

</details>

`0x00725340` refuses a number above `0x3F` with `0x80070057` and stores nothing. Any other number it stores at `+0xA08`
as the one chosen last. With `skip` not 0 and the number already at `+0xA04` it sets nothing and answers 1. Else it
sets the states that the rule above names, stores the number at `+0xA04` and answers 0. All this holds while the byte
`0x01F3CBA8` is 1, as it is in the program; with 0 there it would set both states at each call¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00725357`-`0x007253A4`, `0x00725462`-`0x0072547F` |

</details>

`0x00723CA0(device, number)` makes the two states of one number. The device's start-up calls it for every number from 0
to `0x3F`. The blend state goes to the device's `+0x60`, one entry of `0x10` bytes for each number, and the rasterizer
state to the qword after it. That one fills the triangles, culls none, has depth clipping off and multisampling on,
and the scissor test on for the bit `0x20`.

The low three bits pick the blend factors of source and target, whose products are added:

- 0: no blending;
- 1: `SRC_ALPHA` and `INV_SRC_ALPHA`;
- 2: `ONE` and `ONE`;
- 3: `ONE` and `INV_SRC_COLOR`, for the alpha `ONE` and `INV_SRC_ALPHA`;
- 4: `DEST_COLOR` and `ZERO`, for the alpha `DEST_ALPHA` and `ZERO`;
- 5: `ONE` and `BLEND_FACTOR`, the four floats at the device's `+0xA0C`.

The value of the bits `0x18` picks the channels: 0 all four, 1 the colour, 2 the alpha.

For 6 and 7 in the low bits, or 3 in the bits `0x18`, `0x00723CA0` answers 1 and makes nothing. It answers `0x80070057`
for a number above `0x3F`, the negative answer of a create call that fails, and else 0. The blend state is made first;
when that fails, no rasterizer state is made. Either failure is logged while `0x01F3BA80` and `0x01F3BA90` are at least 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00723CC9`-`0x00723F7D`, `0x0072542E` |

</details>

Two functions call `0x00738700`, both with the flag 0. `0x0074D960` passes 0 for `options` as well¹. `0x0074D870` passes its own fourth argument²; the program has no call of
`0x0074D870` and no pointer to it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0074DB38`-`0x0074DB51` |
| ² | `0x0074D903`-`0x0074D912` |

</details>

`0x0074D870(utility, texture, weights, options)` binds the same target `+0x22288` without a depth surface and returns a
negative answer of that at once. Then it draws the texture once with the given weights, calls the device's slot
`+0xB8` with 0 and returns the answer of the draw¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0074D893`-`0x0074D929` |

</details>

`0x007330B0(utility, x, y, width, height, start 1, end 1, start 2, end 2, options)` draws the rectangle with two sets of
texture coordinates, each going from its start pair to its end pair. `0x00738700` gives 0 for the first set, and 0 to 1
for the second¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00738792`-`0x00738800` |

</details>

`0x007330B0` lets `0x0072FC20` work out the corners and copies them into the vertex buffer `+0x22338` at the position
`+0x22328`: `0x18` bytes each, the place and the two coordinates. When they would reach the size `+0x2232C` it starts
again at 0. It draws them as a triangle strip (kind 5) with the device's slot `+0x1D0`¹,
through the index buffer `+0x22340`, which holds 0, 1, 2 and 3².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00733158`-`0x00733400` |
| ² | `0x007333CE`-`0x007333DF`, `0x00731847`-`0x00731880` |

</details>

There are three or four of these corners, and a place is only x and y. Behind `+0x22338` stand `0x300` buffers of
`0xC0` bytes¹. The new start at 0 maps with the kind 6 of `0x00788250`, which goes on to the next
of them and discards old content when it comes back to the first. Any other draw maps the same one again with the kind
2, which keeps its content unless the context is a deferred one².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007317F2`-`0x00731840` |
| ² | `0x00733341`-`0x0073337E` |

</details>

The vertex layout is the one at `+0x22220`, made there when it is still null¹.
`0x007330B0` tests the answer of none of these calls; when the map gives 0, it copies the corners to the address 0². Its own answer is that of the last one: the effect's end call, slot `+0xF8`, or with the bit
`0x20000` set the device's slot `+0x1D0`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00733319`, `0x007333AF`-`0x007333C8` |
| ² | `0x0073337E`-`0x0073338D` |
| ³ | `0x00733400`-`0x00733426` |

</details>

`0x0072FC20` turns the places from pixels of the device's viewport (slot `+0x80`) into the range -1 to 1, with y 0 at
-1, and answers 0. The corners come in the order left with y + height, left with y, right with y + height, right with
y. The start pair of a coordinate set belongs to x and y, the end pair to x + width and y + height¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072FCB2`-`0x0072FD45`, `0x0073023C`-`0x007302FC`, `0x00730370`-`0x007303B5` |

</details>

With the bit `0x10000` of `options` clear, `0x0072FC20` gives the number of corners as 3 and makes the width, the height
and each coordinate range twice as large: x away from the left side, y down from y + height. So the coordinates inside
the rectangle stay the same¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072FD96`-`0x00730234` |

</details>

For a coordinate set whose pointer at `+0x222D8` (8 bytes each) is not null, `0x0072FC20` also puts the coordinates
through the inverse of the 4x4 matrix there¹. For that the range which the caller gave first becomes -1 to
1 on both axes, also for the triangle, with the float `+0x22318` as a factor of x, and afterwards both steps are
undone. The middle it takes for y is the start and half the size in x, which is the true middle for a range of equal
sizes².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F0800` |
| ² | `0x007303BB`-`0x007306BC` |

</details>

That step has no test for a coordinate range of size 0, nor for a matrix without an inverse, for which `0x006F0800`
writes nothing¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007303D3`-`0x007304E5` |

</details>

`tech_AnalyzeIntensityTest` takes the sum of a pixel's four channels, each with its weight from
`afRGBA_Modulate`, and drops the pixel when that sum is below the alpha of the texture `m_pGPUTextureAnalyzer` there¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0074DB20`-`0x0074DB79`, `0x00738724`-`0x0073877A` |

</details>

`0x00738700` hands the effect the given texture, the analyzer texture and the four weights. For the draw it sets the low
two bits of the analyzer texture's sampler number `+0xE8` to 1, and after it to 0 (slot `+0x78`, `0x00786C10`). It
answers what the draw answers¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00738737`-`0x00738792`, `0x00738800`-`0x00738829` |

</details>

`0x00738700` draws over a rectangle of the size of that texture, 16 by 16 pixels, whose 256 texels hold the alphas 0 to
255¹. So the number of pixels kept grows with the brightness of the
picture.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00738792`-`0x00738800`, `0x007316CD`-`0x007317CC` |

</details>

The count picks what each draw of `0x0074D960` measures¹. With 1 it is the colour weighted by the
four floats `weights`, or by 0.29891, 0.58661, 0.11448 and 0 when that is null, as `0x00780260` passes it. With 2 it is
that and then alpha, with 3 red, green and blue, and with 4 red, green, blue and alpha.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0074DA42`-`0x0074DB4E` |

</details>

`0x0074D960` asks the device for depth testing, 1 before the draws and 0 after them (slot `+0xA8`, `0x00724EC0`), and for
the depth function 8 before them (slot `+0xB0`, `0x00724F50`); this device refuses both, so neither changes anything.
Its slot `+0xB8`, called after the draws, only returns 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0074DA0A`-`0x0074DA3C`, `0x0074DB7B`-`0x0074DB93` |

</details>

After the draws `0x0074D960` clears the bound render targets, the eight slots at `0x02EA18C0`, their surface numbers from
`0x01F3CB18` and the depth slot `0x02EA1900`. It answers the last negative answer among the two slot calls and the draw of
every object, a negative one not ending the loop, else 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0074DB7B`-`0x0074DC11` |

</details>

The adapting part runs while R's byte `+0x00` is set¹. With `dt` the time step `+0x6D4`,
`log2(x)` taken as `logf(x) / logf(2)` and `tiny` the smallest normal float `0x00800000`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F48BF`-`0x006F48DD` |

</details>

```python
L = R+0x1C when above 0, else R+0x54, or 0 with M null  # 0x006F48F9-0x006F4913
r = 0x00781950(M, R+0x04, +0xC68, 1.0) / (L + tiny)  # 0x006F4919-0x006F4959
k = R+0x30;  w = R+0x38 when k > r, else R+0x44
T = log2(k) + (log2(r) - log2(k)) * w  # 0x006F4962-0x006F49CC
c = log2(+0x728 + tiny)
if T > c:  # 0x006F49DB-0x006F4A82
    f    = 1 - (1 - R+0x40) ^ (dt / 0.3)
    step = min((T - c) * f, R+0x48 / +0xC64 * dt)
    R+0x50 = R+0x50 + (step - R+0x50) * f, held to 0..step
else:  # 0x006F4A87-0x006F4B17
    f    = 1 - (1 - R+0x34) ^ (dt / 0.3)
    step = max((T - c) * f, -(R+0x3C / +0xC64 * dt))
    R+0x50 = R+0x50 + (step - R+0x50) * f, held to step..0
level = c + R+0x50; when it reaches or passes T: level = T, R+0x50 = 0  # 0x006F4B1D-0x006F4B2C
R+0x58 = 2 ^ level held to R+0x28..R+0x2C; then 0x00781930(M)  # 0x006F4B30-0x006F4B6D
```

In the names of the setter `0x0070EC90`, `k` is `t5`, the weights are `q` and `t3`, the rates are `t2` going up and `p`
going down, and the step limits are `t4` and `t1`.

Last, with `n` the dword `0x02EA1970`, the counter `+0x4C` goes up by 1 when `n <= 1` or when
`[[+0x20] + 0x28] % n == 0`; a counter below 0 becomes 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F4B72`-`0x006F4C0B` |

</details>

### The feedback pass

`0x006F6D80(effects, source)` is the feedback pass. It clears the byte `+0xD33` on entry, sets it to 1 at the end and
returns 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F6DFA`, `0x006F72B8`-`0x006F72BA` |

</details>

It works with three textures. The target is the feedback tone-map texture `+0x1C0`; when that is null, it is a texture
of the view's feedback buffer `[+0x1B8]` (one per view, indexed by the view `+0x1F0`), at index `c & 1`, where `c` is
the view's dword in the array `+0x1E8`¹. The same pick gives the current feedback texture, and
the index `(c - 1) & 1` gives the previous one². An index not below the buffer's count `+0x3C`
gives a null texture, and so does a null `+0x1B8`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F6DF0`-`0x006F6E53` |
| ² | `0x006F6E57`-`0x006F6EE4` |

</details>

It binds the target¹ and calls `0x00769FC0` with the source, the target's size (`+0x5C`,
`+0x60`) and these effect values²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00722E80`, `0x006F6FF5` |
| ² | `0x006F6F41`-`0x006F7163` |

</details>

- the exposure ratio `+0x728 / +0x6D8`, or `+0x728 / (+0x728 * +0x6DC)` when the byte `+0x48C` is set;
- the ratio `+0x348 / +0x34C`;
- the floats `+0x998` to `+0x9A8`, with `+0x99C` and `+0x9A0` passed as 0 when the byte `+0x994` is 0;
- whether the byte `+0x55B` is 0;
- `+0x74C`, `+0x73C`, `+0x7A0` and `+0x110`.

It then takes the object `0x007142F0` returns and calls `0x00714560`. When the byte `+0x1C8` is 0, it binds the current
feedback texture¹. Last, it calls `0x00743B70` with that object, the previous texture, the
target, the current texture and two weights²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F7175`-`0x006F71CD` |
| ² | `0x006F72B3` |

</details>

```python
a = +0x978
b = +0x97C;  if b < 0:  b = 1 - a  # 0x006F71D2-0x006F71ED
if +0x980 > 0:  # 0x006F71F2-0x006F7230
    e = +0x6D4 / +0x980                              (the time step over the rate)
    a = powf(a, e)
    b = 1 - powf(1 - b, e)
```

Its other arguments are the block `+0x824` when the byte `+0x926` is set (else null), the block `+0x864` when the byte
`+0x927` is set (else null), and the float `+0x984`, or `+0x348` when `+0x984` is 0 or less¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F7234`-`0x006F7268` |

</details>

Initialize sets `+0x978` to 0¹. The setter `0x0070B000(effects, a, b, rate)` sets `+0x978`, `+0x97C` and
`+0x980`²; it is reached only by the jump at `0x006DC7A7` in `0x006DC7A0`, which passes the global
block `[0x02EA0B70]` and which no call, jump or stored pointer in the executable names. So while `+0x978` keeps its 0,
`a` is 0 whenever `+0x980` is 0 or less or the time step `+0x6D4` is above 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00704BBB` |
| ² | `0x0070B002`-`0x0070B01B` |

</details>

`0x006F7330(effects, source)` does the first half of the pass on another target. It clears `+0xD33`, takes its target
from `0x0070B150(effects)`¹, binds it², and calls `0x00769FC0` with the source, that target's size
and the same effect values³. It then returns 0 with `+0xD33` set to 1⁴, with no
blend with an earlier frame.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F7382` |
| ² | `0x006F743B` |
| ³ | `0x006F75FB` |
| ⁴ | `0x006F7600`-`0x006F7602` |

</details>

### The licence check

`0x006DFF40` refuses with "License text is not set." when no text was given. Otherwise it has `0x0071C550`
build a `0x20`-byte buffer from two constants of the image, the bytes at `0x00D8E9E8` with the string
`[0x01F3BB20]` names as the key (below), and checks the licence text with that buffer (`0x0071CD10`, which
calls `0x0071D9E0`). A failure is reported as status
1 "License is not valid.", 2 "License is expired." or anything else "Unexpected License Error.".

`0x0071CD10` builds a record on its stack that starts with the dwords 2000, 1, 1, 2000, 1, 1 and holds three empty
strings¹, stores 0 in the checker's qwords `+0x48` and `+0x50`, and calls
`0x0071D170(checker, record)` and then, only when that answers 0, `0x0071D9E0(checker, record)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0071CD3D`-`0x0071CD8B` |
| ² | `0x0071CD8F`-`0x0071CDB4` |

</details>

The first answer of the two that is not 0 is `0x0071CD10`'s own answer. When both answer 0 it copies the record's dwords
`+0x0C`, `+0x10` and `+0x14` to the checker's `+0x4C`, `+0x50` and `+0x54` and answers 0¹.
Either way it ends by calling `0x0071EF10(record)`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0071CDB6`-`0x0071CDC8` |
| ² | `0x0071CDD4` |

</details>

After a first argument it does not read, `0x0071C550` takes an out pointer, an out length, a source, its
length, a key and the key's length¹. For a length of 0 it
returns with nothing written².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0071C55E`-`0x0071C575`, `0x0071C5D2`, `0x0071C66B` |
| ² | `0x0071C56C`-`0x0071C56F` |

</details>

Otherwise it asks `0x006DA880` for length + 9 bytes¹, stores length + 1
in the block's first qword² and the address 8 bytes in through the out pointer, null for a null
block³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0071C5A2` |
| ² | `0x0071C5B0` |
| ³ | `0x0071C5AC`-`0x0071C5BA` |

</details>

It zero-fills length + 1 bytes there, copies the source in¹ and stores the length
through the out length². With a key length other than 0 it XORs each byte with the next key
byte, starting the key again at its end³; with a key length of 0 it inverts every byte⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0071C5BF`, `0x0071C5CD` |
| ² | `0x0071C5DF` |
| ³ | `0x0071C660`-`0x0071C68C` |
| ⁴ | `0x0071C5E7`-`0x0071C65C` |

</details>

`0x006DFF40` passes the `0x20` bytes at `0x00D8E9E8` as the source and the 32-character string `[0x01F3BB20]`
names (`0x00D8E998` in the image) as the key, its length taken at `0x006DFFBF`-`0x006DFFC9`¹, so its buffer is those bytes XORed with that string, byte for byte. The licence
text, the pointer `0x02EA0B60`, is first read after that call².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006DFFB8`-`0x006DFFF1` |
| ² | `0x006E0064` |

</details>

"No text" means the dword `0x02EA0B58` is 0¹. Otherwise `0x006DFF40` hands `0x0071C550` the
string pointer `[0x01F3BB20]` and that string's length, with the address `0x00D8E9E8` and the value `0x20`
before them, and gets back a buffer pointer and a length². A null buffer is
logged as "License is not valid." as well³. Both refusals answer
`0x8000FFFF`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006DFF6C` |
| ² | `0x006DFFB8`-`0x006DFFF1` |
| ³ | `0x006DFFFA`-`0x006E0029` |
| ⁴ | `0x006DFFA4`, `0x006E002E` |

</details>

With a buffer it builds a reader from the buffer and the length¹
and a checker². It makes a temporary string of the text the pointer
`0x02EA0B60` names and hands it to `0x001A5500` with the checker's `+0x08`, then does the same for the
text the reader's `+0x08` names with the checker's `+0x28`³. The answer of
`0x0071CD10(checker)` is `0x006DFF40`'s own answer⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007158B0`, `0x006E0038`-`0x006E0044` |
| ² | `0x0071CB80`, `0x006E004E` |
| ³ | `0x006E0064`-`0x006E0105` |
| ⁴ | `0x006E0129`-`0x006E012E`, `0x006E0201` |

</details>

After the check the buffer is freed with `0x006DA8A0([0x01F3BA68], buffer - 8)`¹.
Only when the answer is not 0 is the status fetched, with `0x0071CCE0(checker)`².
Each of the five log lines is written only while the dwords `0x01F3BA80` and `0x01F3BA90` are both at
least 1³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006E0130`-`0x006E0144` |
| ² | `0x006E0149`-`0x006E0155` |
| ³ | `0x006DFF75`-`0x006DFF85`, `0x006DFFFF`-`0x006E000F`, `0x006E015F`-`0x006E0171`, `0x006E0192`-`0x006E01A2`, `0x006E01BE`-`0x006E01CE` |

</details>

The first argument of `0x0071C550` is the address of a stack slot¹, and the reader call is
`0x007158B0(reader, buffer, length, -1)` with the length as a dword². Each
temporary string is filled by `0x001A5630` and handed over as `0x001A5500(field, string, 0, -1)`; when
its capacity is `0x10` or more after that, it is released by `0x001DFA10`³. Before the body returns with the checker's answer it calls
`0x0071CC30(checker)` and `0x00715C70(reader)`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006DFFED` |
| ² | `0x006E0038`-`0x006E0044` |
| ³ | `0x006E008E`-`0x006E00BE`, `0x006E00F0`-`0x006E0120` |
| ⁴ | `0x006E01EE`-`0x006E01FC` |

</details>

`0x0071D9E0` checks the dates:

| Step | What happens | Where in the code |
|---|---|---|
| 1 | The six date fields decoded from the signed part (begin and end year, month and day) must equal the plain-text fields one by one (`0x0071DC87` to `0x0071DCDB`); any difference sets status 1, and so does a `MacAddress` text that differs from the decoded one. | `0x0071E209`<br>`0x0071DCE1`-`0x0071DD4B` |
| 2 | When all six are 0 it jumps to success (`0x0071E0F4` to `0x0071E11A`, target `0x0071E216`). |   |
| 3 | Otherwise it builds begin at 00:00:00 and end at 23:59:59, converts both with `_mktime64`, reads `_time64` and sets status 2 when now is before begin or after end. | `0x0071E169`, `0x0071E1EB`<br>`0x0071E176`<br>`0x0071E1FF` |

The shipped text has all six dates 0, so the date window is never evaluated and the check depends
only on the decode and the field match. The expiry messages at `0x00D8F168`, `0x00D8F1A8` and
`0x00D8F690` have no code reference, so nothing prints them.

### EnableYebis

The switch lives in the render parameter block (`[0x01F81300]`, built by `0x0018CD90`, which sets it
on). `0x00194290(block, on, delay)` does nothing when the value is already current. Otherwise:

- Turning it on logs "[YEBIS]Yebis Enable Failed!!!" through `0x005CDAA0`. The line is printed on every
  change from off to on and reports no failure.
- With `delay` 0 it writes `+0xA0` at once. Otherwise it stores the value at `+0xA1` and the delay
  at `+0x1F0`; `0x00194A30` counts `+0x1F0` down once per frame and copies `+0xA1` to `+0xA0` when it
  reaches 0.

Four places call it. The scene and map configuration loaders¹ read the
`EnableYebis` key as an integer, 1 meaning on, with no delay. The debug menu handler `0x001D1660`
calls it twice. The script command `0x05B0` (`0x00353420`, through `0x001EC4D0`) passes a value and a
delay from its two arguments.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x001C3D50`, `0x001C7940` |

</details>

### The effect-source tokenizer

`0x00717760`, the code of `TFXString.cpp`, tokenizes effect source text: it skips `/*`, `*/` and `//`
comments¹ and calls `0x0071A230` to test for spaces, tabs and newlines. It calls itself
and is called only by `0x00719FB0`, whose only caller `0x0071A050` is neither called nor stored anywhere
in the image. The tokenizer is linked and never reached.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00717DEF` |

</details>

### The embedded effect archive

The library's compiled texture effects are a single block of `0xE8E9C2` bytes (15,264,194) in the
image, starting at `0x00E21F90`. It begins with text fields: `.tfxo file`, three decimal numbers, `hlsl`,
then the effect name `TexUtil_D3D11` and a newline-separated technique list that starts with
`tech_AlchemySsao_T1_S16`.

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00000` | `char[16]` |  | value ".tfxo file" |
| `+0x00010` | `char[16]` |  | decimal: the block's size less `0x40` (`15264130`) |
| `+0x00020` | `char[16]` |  | decimal: the size of the text at `+0x40` (313026) |
| `+0x00030` | `char[8]` |  | decimal: the program count (2621) |
| `+0x00038` | `char[8]` |  | value "hlsl" |
| `+0x00040` | `text` |  | effect name; technique count; one line per technique: name, vertex shader, its program, pixel shader, its program; "GlobalParameter:"; parameter count; one line per parameter |
| `+0x4C702` | `record[]` |  | 256 bytes each, one per program: name, decimal offset, decimal size, NUL-separated |
| `+0xF0402` | `DXBC[]` |  | the programs end to end; each record's offset is from here |

| Table | Rows | One row per |
|---|---:|---|
| [`yebis-ppfx-post-effects-techniques.tsv`](yebis-ppfx-post-effects-techniques.tsv) | 2,624 | technique: `index`, `technique`, `vertex_shader`, `vertex_program`, `pixel_shader`, `pixel_program` |
| [`yebis-ppfx-post-effects-parameters.tsv`](yebis-ppfx-post-effects-parameters.tsv) | 35 | global parameter: `index`, `name`, and the two stored numbers `field_2` and `field_3` |
| [`yebis-ppfx-post-effects-programs.tsv`](yebis-ppfx-post-effects-programs.tsv) | 2,621 | program: `index`, `name`, `profile` (`vs_4_0` 37, `ps_4_0` 2,584), both offsets, `bytes`, `sha256`, and `same_bytes_as`, the earlier program with the same bytes (68 rows) |
| [`yebis-ppfx-post-effects-program-outputs.tsv`](yebis-ppfx-post-effects-program-outputs.tsv) | 6,243 | each written output of each distinct program: `program`, `profile`, `register`, `components`, `semantic`, `computed_from` (`c:cb0[n]` constant registers, `t:` textures, `v:` inputs), `decided_by`. `computed_from` is `-` when only literals reach the component. The listing holds no reflection data, so this table names registers and `semantic` is `-` in all 6,243 rows. The programs' own names are in their RDEF chunks (constants in 2,534 programs, resources in all 2,553; the two reflection tables below) and OSGN chunks (all 2,553: `SV_TARGET`, `TEXCOORD`, `SV_POSITION`) |
| [`yebis-ppfx-post-effects-program-samples.tsv`](yebis-ppfx-post-effects-program-samples.tsv) | 32,442 | every texture read: `program`, `line`, `instruction`, `texture`, `sampler`, `level`, `coordinate_from`, `decided_by`. 31,770 read by derivatives, 30,636 of them with a fixed texel offset, and 672 at an explicit level |
| [`yebis-ppfx-post-effects-program-conditions.tsv`](yebis-ppfx-post-effects-program-conditions.tsv) | 17 | every `discard`: `program`, `line`, `instruction`, `operand`, `decided_by`. The programs have no other branch |
| [`yebis-ppfx-post-effects-program-listing.tsv`](yebis-ppfx-post-effects-program-listing.tsv) | 249,452 | profile line, declaration or instruction of each of the 2,553 distinct programs: `program`, `line`, `text`, the line in Direct3D's shader assembly language, `container_byte`, the byte offset of the instruction's first word in the DXBC container; `token`, its index in the bytecode words, where word 0 is the version word; `dwords`, its length in 32-bit words; and `immediates`, the exact words of each `l(...)` operand as hexadecimal, operands apart by a space and `-` when it has none. `add r1.x, r1.x, l(0.000000)` in program 51 is the word `0x34800000` |
| [`yebis-ppfx-post-effects-reflection-variables.tsv`](yebis-ppfx-post-effects-reflection-variables.tsv) | 81,088 | constant of each program's reflection data, 2,534 programs: `program`, `buffer`, `slot`, `buffer_bytes`, `variable`, `offset`, `bytes`, `register`, `class`, `base`, `rows`, `columns`, `elements`, `stored_used`, `instructions`, `default_words` (hexadecimal) and `default_value`, or `none` for no stored default |
| [`yebis-ppfx-post-effects-reflection-resources.tsv`](yebis-ppfx-post-effects-reflection-resources.tsv) | 7,590 | bound resource of each program: `program`, `name`, `kind`, `return`, `dimension`, `samples`, `slot`, `count`, `flags`, `instructions` (those naming any slot from `slot` to `slot + count - 1`) |
| [`yebis-ppfx-post-effects-parameter-handles.tsv`](yebis-ppfx-post-effects-parameter-handles.tsv) | 35 | global parameter: `parameter`, `handle_field` (its place in the effect set), `looked_up_at`, `stored_at`, `setter_calls` |
| [`yebis-ppfx-post-effects-parameter-setter-calls.tsv`](yebis-ppfx-post-effects-parameter-setter-calls.tsv) | 260 | call or tail jump that sets a parameter on the effect: `parameter`, `slot` of `IGPUEffect`, `slot_function`, `site`, `function`, and for a staged upload its `staging_buffer` and `vector_count` |

A technique's two program numbers are the positions of `TexUtil_D3D11\<shader>.vso` and `.pso` in the records,
in all 2,624.
These tables give what the block stores. Which technique a frame runs is the library's choice at run time.

A variable's `register` follows from its byte offset: `fParam_ScreenSpaceScale` at byte 80, eight bytes, is
`cb0[5].xy`. Every program was compiled by `Microsoft (R) HLSL Shader Compiler 9.29.952.3111`, and `$Globals` is
4,096 bytes in each of the 2,534 that have it. Three things are kept apart:

- `default_words` is what the program's container stores: for `fParam_ScreenSpaceScale`, `0x3F800000,0xBF800000`,
  which are (1, -1).
- `stored_used` is the compiler's own flag, and `instructions` counts the program's instructions that read a
  register and component the variable occupies. The two agree on all 81,088 rows: 9,840 are used and 71,248 are not.
- What the game writes at run time is neither of those. It is whatever the setter calls below pass.

`0x0072A320` looks up 34 of the 35 parameters by name through slot `+0x48`. 31 are single handles stored in the effect
set¹. Each setter then takes the handle back from that field, which ties the name to the
call. All 67 rows of [the constant uploads](yebis-ppfx-post-effects-constant-uploads.tsv) join to a parameter this
way.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072A4CB`-`0x0072A7C5` |

</details>

The three sampler arrays go through `0x0072EC00`, which looks up one name per index and stores each handle in the next
4-byte field¹: `asamp2D_Texture` 16 from `+0x10`, `asamp3D_Texture` 16 from `+0x50`,
`asamp2D_VertexTexture` 4 from `+0x90`. `asamp2D_Texture[0]` and `[1]` are also stored at `+0x08` and `+0x0C`². Slot `+0xB8` binds textures with handles from these fields, in 107 calls.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072ED75`, `0x0072ED78` |
| ² | `0x0072D10F`, `0x0072D124` |

</details>

`m44_ModelViewProject` is the one with no lookup, and no program reads it: `stored_used` is 0 in all 2,534.

`0x0078A530` copies the whole block into a `malloc` buffer in eight runs of `0x1D1D40` bytes (sources
`0x00E21F90` to `0x01ADEC50`, the last run shorter) and returns it. Its only caller is
`TEXSHADERSET::CreateEffect()` (`0x0072A320`, named by its log lines), which on its first call
(`+0x00` still null) hands the copy, its size and the name `_LUMINANCE_REMAP_S1.pso` to `0x0078A120`,
frees the copy, and then looks up the effect's parameter handles by name (`fParam_FocusDistance`,
`afRGBA_Modulate`, `fParam_GammaCorrection` and others).

### Bodies outside the member lists

Eight of the bodies below are in neither member list; the ninth, `0x00789D50`, is in the function list and no
instruction calls it directly. Each of the eight is called only from inside the span
(`0x006E9C20` from `0x007422F0`, `0x007428B0` and `0x0074CA90`; `0x0077FFE0` from `0x00780260`, `0x00780590` and
`0x007809C0`), and all are effect-pass code:

- `0x006E9C20` computes blur tap offsets: it divides the target size by the tap spacing, caps the
  count, and writes one `{x, y, 0, 0}` float vector per tap.
  - Per axis, with size `s` (third or fourth argument), spacing `p` (`s x` the tenth or eleventh argument when
    that is positive, else the fifth or sixth) and cap `m` (eighth): `n = min(ceil(s / 2 / p), m)` while the mode
    byte (ninth) is 0, else `n = min(ceil(s / p), m)`.
  - Before the cap, `n` drops by 1 when `n > 1`, `p >= 8` and `q = (n - 1) x p x 2` (mode 0) or `q = (n - 1) x p`
    satisfies `s - 2(n - 1) <= q < s` (mode 0) or `s - (n - 1) <= q < s`.
  - Tap `i` of an axis is at `(2i - (n - 1)) x k / R`, `R` the target resolution (first or second argument) and
    `k` 1 in mode 0, else 0.5¹. In mode 0 with a positive last argument `e` and one tap on both axes it
    uses two per axis, at `±e / R`.
  - The vectors take both axes in steps of `max(twelfth argument, 1)`, and the count is returned
   ².
- `0x00740BE0` clamps a sample count to 4 to 8, selects the shader for it, uploads constants through
  slot `+0x98` of the `PPFX::IGPUEffect` at `+0x38` (vtable `0x00DAF1B8`) and binds textures through its slot `+0xB8`.
- `0x0078AD20`, the code of `TinyEffect.cpp`, reflects a shader with `D3DReflect` and allocates its
  `0xC0`-byte variable records through `0x006DA880`.
- `0x0077FFE0` returns 0 and does nothing else when the float `+0x7C` is 0 or above³. Otherwise
  it maps a GPU resource, the `+0x38` of the object at `+0x98`, through slot `+0x70` of the object at
  `[+0x28] + 0x38`, which takes Map's arguments (the resource, subresource 0, type 1, and flag `0x100000`,
  do-not-wait, when `+0x68` is 2; `0x00780002`-`0x00780040`).
- When that map answers a negative value, `0x0077FFE0` returns it and stores nothing⁴. Otherwise
  the first four bytes it gave go to `+0xA2`, `+0xA1`, `+0xA0` and `+0xA3`, in that order⁵;
  `0x0077FFE0` then unmaps the resource (slot `+0x78`, `0x00780095`), calls `0x007804C0(object)`⁶ and returns
  the map's answer.
- `0x00787E40(buffer, size, count, data)` is `IGPUBuffer::BuildBuffer`. It makes `count` D3D11 buffers of `size` bytes
  with the device's `CreateBuffer`, each filled from `data` when that is not null. The byte `+0x20` becomes 0. The
  size goes to `+0xB0`, the count to `+0xB4` and the address of the array of their pointers to `+0xB8`
 ⁷.
- They are vertex buffers for an 8 at `+0x10` and index buffers for any other value there⁸.
  Their `D3D11_USAGE` is 1 (immutable) with the flag `0x800` in `+0x24`, else 2 (dynamic) with `0x200` there. With
  neither flag it is 3 (staging) when `+0x28` has the bit `0x1` and none of `0x6`, else 0 (default). The usages 2 and
  3 come with write access for the CPU⁹.
- When `CreateBuffer` fails, `0x00787E40` tries once more with the usage 2 and all else unchanged, so without write
  access for the CPU when the first usage was 0 or 1. When that fails too, it answers the second error at once and
  keeps the buffers made so far¹⁰.
- For such a failure `0x00787E40` logs two warnings before the second try while `0x01F3BA80` and `0x01F3BA8C` are at least
  1, and an error after it while `0x01F3BA80` and `0x01F3BA90` are¹¹.
- For each buffer made, `0x00787E40` stores the description at `+0xC8` and adds the size to the device's dword `+0x9F0`
 ¹². At the end it sets the index `+0xC0` to the count less 1 and the bytes `+0xC4` to `+0xC6`
  to 0, and answers 0¹³.
- For a size or a count of 0, `0x00787E40` stores both, sets `+0xB8` to 0 and answers `0x80070057` without making a
  buffer¹⁴.
- `0x00788250(buffer, kind, offset)`, which is `IGPUBuffer::Map`, maps one of those equal buffers and answers the
  address of its content plus the offset. Each call for a buffer not yet mapped first sets the byte `+0xC5` to 0. The
  bit `0x4` of the kind then moves the index `+0xC0` on by one; after the last it goes back to 0 and the bytes `+0xC5`
  and `+0xC6` become 1¹⁵.
- The first call with the bit `0x4` gets the buffer 0, since the index starts at the last one¹⁶.
- The kinds 1, 2, 3 and 6 stand for the `D3D11_MAP` types 1, 2, 3 and 4 (discard), any other for 5 (no overwrite). A
  buffer with the flag `0x200` in `+0x24` always takes type 5, except when the index has just gone back to 0: then the
  kind decides, and the kind 6 discards the old content¹⁷.
- While the byte `0x01F3D7A8` is not 0, as in the program, a deferred context takes type 4 each time, whatever the kind
 ¹⁸.
- `0x00788250` answers 0 for a buffer already mapped (byte `+0xC4`), for the bit `0x4` without the flag `0x200`, both
  with a log line when the levels `0x01F3BA80` and `0x01F3BA90` are 1 or more, and for a map that fails or gives no
  address. After such a map the index stays moved on. When the map gives an address, it sets the byte `+0xC4`
 ¹⁹.
- `0x00788430` is `IGPUBuffer::Unmap`. With the mapped byte `+0xC4` clear it only logs "IGPUBuffer::Unmap(): Buffer is
  not mapped." as a PPFX ERROR line of `GPUInterfaceBuffer.cpp`, line 1001, when the two log levels `0x01F3BA80` and
  `0x01F3BA90` are 1 or more²⁰.
- With the byte set, `0x00788430` calls slot `+0x78` of the device context at `+0x30` of the object `+0x18`, with
  the buffer the pointer array `+0xB8` holds at index `+0xC0` and subresource 0, and clears the byte
 ²¹. A null `+0x18` skips the `+0x30` load²², and the vtable
  pointer is then read from address 0²³.
- `0x00735E40` stages 21 to 32 float vectors in two parts at `0x02EA1C50`, up to eight in the first, picks its technique
  through slot `+0xD0` and uploads through slot `+0x98` of the same effect at `+0x38`²⁴.
  `0x00789E40` is a jump to slot `+0x88` of
  the object at the effect's `+0xE0`²⁵. `0x0074F740` runs `0x00735E40` twice
 ²⁶.
- `0x00789D50` counts the upload²⁷ and forwards it through slot `+0x58` of the `PPFX::CTinyEffect` at the effect's `+0xE0`
 ²⁸; the GPU device's own slots `+0x98` and `+0xD0` (vtable `0x00D9EA30`: `0x00724EA0`, `0x00725090`) only
  return `0x80004001`.
- `0x007850C0` stores the low byte of its second argument in the buffer `+0x30` at the index its third argument gives.
  For a negative index it uses `d % max([0x02EA1970], 1)`, both unsigned, where `d` is the dword `+0x28` of the object
  at `+0x18`²⁹.
- `0x00741680` runs `0x00740BE0` three times³⁰.
- `0x007651F0`, a stage of `GenerateGlare` (`0x00769C50`, its one caller at `0x00769F12`), returns 0 unless its source at
  `+0x260` is set, `+0x118` is above 0 and the parameter block `P` at `+0x150` has `+0x08` and `+0x18` above 0
 ³¹.
  - Otherwise it lays out two sets of eight lens-flare ghosts and draws them through `0x0074A550` and then `0x0074B280`
    with the scratch object `0x007142F0` returns³²; a negative answer of either is
    returned, and 0 otherwise³³.
- The ghosts are the same on every call. Each set reads a xorshift128 sequence whose state `x, y, z, w` is set from
  the constants below. A step is `t = x ^ (x << 11)`, then `x, y, z = y, z, w` and `w = w ^ (w >> 19) ^ t ^ (t >> 8)`,
  the last shift signed³⁴, and gives `u = (w & 0x7FFFFFFF) * 2^-31`.
- A ghost is a 16-byte record, `+0x00` its place on the flare line, `+0x04` its size and `+0x08`, `+0x0C` zero; its
  colour has a fourth lane of 0³⁵:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006E9A90` |
| ² | `0x006E9C20`-`0x006EA05B` |
| ³ | `0x0077FFE6`-`0x0077FFF6` |
| ⁴ | `0x00780046`-`0x00780048` |
| ⁵ | `0x00780052`-`0x00780079` |
| ⁶ | `0x0078009B` |
| ⁷ | `0x00787E5D`-`0x00787E7E`, `0x00787F2A`-`0x00787F5B`, `0x00787F8C`-`0x00788006` |
| ⁸ | `0x00787F79`-`0x00787F89` |
| ⁹ | `0x00787E96`-`0x00787F26`, `0x00787FBB`-`0x00787FE2` |
| ¹⁰ | `0x0078800A`-`0x0078809D`, `0x007880D9`-`0x00788114` |
| ¹¹ | `0x0078800A`-`0x0078809D`, `0x007880D9`-`0x00788114` |
| ¹² | `0x0078809F`-`0x007880B9` |
| ¹³ | `0x00788156`-`0x00788179`, `0x00788234` |
| ¹⁴ | `0x00787E71`-`0x00787E90`, `0x0078823B` |
| ¹⁵ | `0x007882A5`-`0x0078831D` |
| ¹⁶ | `0x00788156`-`0x0078816C` |
| ¹⁷ | `0x0078833D`-`0x00788385` |
| ¹⁸ | `0x00788388`-`0x007883B2` |
| ¹⁹ | `0x0078825A`-`0x007882F5`, `0x007883B2`-`0x00788429` |
| ²⁰ | `0x00788436`-`0x00788471` |
| ²¹ | `0x00788476`-`0x007884A0` |
| ²² | `0x0078848B`-`0x0078848E` |
| ²³ | `0x00788494` |
| ²⁴ | `0x00789E40`, `0x00789D50` |
| ²⁵ | `0x00789E40`-`0x00789E4A` |
| ²⁶ | `0x0074FDD9`, `0x007502CD` |
| ²⁷ | `0x02EA40B8`, `0x02EA40BC` |
| ²⁸ | `0x0078FCF0` |
| ²⁹ | `0x007850C7`-`0x00785105` |
| ³⁰ | `0x00741B5C`, `0x00741D2A`, `0x00741F18` |
| ³¹ | `0x00765219`-`0x00765258` |
| ³² | `0x007652B2`, `0x00765CB1`, `0x007665C2` |
| ³³ | `0x00765CB8`, `0x007665C9` |
| ³⁴ | `0x007655B3`-`0x007655D4`, `0x00765DE0`-`0x00765E02` |
| ³⁵ | `0x007654AF`-`0x007656E8`, `0x00765CBE`-`0x00765EE6` |

</details>

```
first set   state   0x47DB4EB0, 0x8979C4D7, 0xA533A50C, 0x3C169C8A
            place   -0.33, -0.56, -0.75, -0.4, -0.85, -0.25, -0.5, -1.0
            size    2.5 ^ ([+0x1A8] * r), v = 2u - 1, r = sign(v) * sqrt(abs(v)), and r * 0.5 when r < 0
            colour  (1, 0.4, 0.6), (0.3, 1, 0.6), (0.6, 0.3, 1), (1, 0.6, 0.3), (0.3, 1, 0.7), (0.45, 0.9, 1.5),
                    (0.3, 1, 0.5), (3.5, 2.5, 5), each * 0.05
second set  state   0xE5BCAA48, 0xE69E5299, 0xF0E100C5, 0xFF994422
            place   1.0, 0.2, -0.3, -1.0, -7.0, 4.0, 2.0, -1.6
            size    2 ^ ([+0x1A8] * sin(u * pi / 2) ^ 2)
            colour  (0.15, 0.375, 1.5), (1, 0.2, 0.5), (0.6, 1.8, 1.6), (1.44, 0.72, 4.08), (0.032, 0.008, 0.16),
                    (0.014, 0.002, 0.02), (0.001, 0.004, 0.02), (0.01, 0.0005, 0.002), each * K
K = [+0x114] * 0.035 * [P + 0x08] * [+0x118] * ([P + 0x18] * 0.05 * 20)
```

- In the first set, with `a` = `+0x15C`, the places of ghosts 1, 3, 4 and 6 take the factors `0.25 * cos(3a) + 0.75`,
  `0.5 * cos(0.7a) + 1.5`, `0.25 * cos(2.1a - 0.2) + 0.7` and `0.3 * cos(0.4 - 1.4a) + 0.7`, and a place below -1
  becomes -1¹.
- The first set's colours are weighted by level. With `L` = `+0x2F8`, `l(k)` = `k` kept within 0 to `+0x2B8 - 1` and
  `w(k) = 4^min(l(k) - k, 0) / ([+0x1B0]^l(k) * [+0x2DC]^l(k))`, a level's texture is `+0x18` of its `0x38`-byte entry
  in the array `+0x240`.
  - While the byte `P + 0x24` is 0, colours 0-2 take `w(L)`, colours 3-4 `w(L + 1)`, colours 5-6 `w(L + 2)` and colour
    7 `w(L + 2) * 0.3333`, and the four textures passed are those of `l(L)`, `l(L + 1)`, `l(L + 2)` and `l(L + 2)`
    again².
- With that byte set, colours 0-2 keep their values and the first texture is the third entry of the list `+0x48` of
  the object `+0x210` (null while its count `+0x3C` is 2 or less). Colours 3-6 take `1 / ([+0x1B0]^l * [+0x2DC]^l)`
  for `l = l(L + 1)`, and the second and third textures are that entry's `+0x28`, or `+0x18` when it is null; colour 7
  and the fourth texture are as above³.
- Before its draw the second set keeps ghosts and colours 0-3 as listed; only ghosts and colours 4-7 are changed, by
  level⁴. The two draws⁵:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00765AAC`-`0x00765C34` |
| ² | `0x00765828`-`0x00765AC7` |
| ³ | `0x00765703`-`0x00765823`, `0x00765A07`-`0x00765AC7` |
| ⁴ | `0x00765EE8`-`0x00766559` |
| ⁵ | `0x00765C21`-`0x00765CB1`, `0x00766560`-`0x007665BE` |

</details>

```python
0x0074A550(scratch, the four textures, [+0x268], source texture 1, the records, f1, the colours, [+0x204], 0)
0x0074B280(scratch, three textures, source texture 0, the records, f2, the colours, [+0x204], 0)
f1 = [P + 0x20] * 2, or [P + 0x20] itself when +0x1A8 is 0
f2 = [P + 0x20], * 0.5 when +0x1A8 is 0, then * z, z a register that holds 0 for the whole function: f2 is 0
```

- Source texture `n` is entry `n` of the list `+0x48` of the source `+0x260` while its count `+0x3C` is above `n`,
  else null.
- `0x0070E1B0` is `CPostEffect::ApplyStaticSceneEffects`, named by its two messages; it takes a dword that selects the
  depth conversion, two floats, a byte and one more value. It answers `0x80004005` while the byte `+0x00` is set
 ¹.
- Otherwise `0x0070E1B0` calls `BeginPostEffectScene` as `0x0070B780(object, 0, 0, lowest float, 0, -1)`
 ², then `0x007142F0()`, whose result it keeps, `0x00714560()` and
  `0x00731E80(that result, 0x10, 1, 2)`³.
- Unless the depth-factor kind `+0x470` is 3, `0x0070E1B0` then answers `0x80004005` again, with no call that undoes
  what `BeginPostEffectScene` did⁴.
- Each of those two refusals first logs an ERROR line through `0x006DF480` when the levels `0x01F3BA80` and `0x01F3BA90` are
  both at least 1: source line `0x79A9`, "CPostEffect::ApplyStaticSceneEffects(): Cannot be called while
  BeginPostEffectScene() and EndPostEffectScene().", or source line `0x79C0`, "CPostEffect::ApplyStaticSceneEffects():
  If ApplyStaticSceneEffects() is called, SetDepthFactorSource() must be PFXDFSRC_A."
- The two ERROR lines are logged at `0x0070E1D7`-`0x0070E201` and `0x0070E265`-`0x0070E28F`.
- With kind 3 it takes a depth conversion: the constants 1.0, 0, 1.0, 0 when the selecting dword is 7, else what
  `0x00708D10(object, block, that dword, 0, its two floats)` writes⁵. It runs the update
  `0x006FC760(object)` while the byte `+0x6FD` is set (`0x0070E2ED`-`0x0070E2F9`, and again at `0x0070E352`-`0x0070E367`).
- It calls slot `+0x88` of the object `+0x50`, keeps the dword answered and calls that object's slot `+0x78` with 1
 ⁶; after the draw it calls slot `+0x78` again with the kept dword⁷. It
  does not test `+0x50` for null.
- The draw is `0x007407E0(kept result, the values below)`⁸; in order they are: 0, 0, the dwords `+0x5C` and
  `+0x60` of the scene slot's texture as floats, 0, 0, 1.0, 1.0, the object `+0x50`, two bytes of 1, the near and far
  distances `+0x5A4` and `+0x5A8`, the reference distance `+0xCF8`, the float `+0x6D8`, a float `m`, the conversion
  block, a copy of the 16 bytes at `+0xCE8`, and 0⁹.
- `m` is `+0x6D8` while the byte `+0x48E` is set and the byte argument is 0, else 1.0¹⁰. The
  scene slot is `+0x4C8`, or the current slot `+0xA0` of the render buffer `+0x108` for -1; its texture is the slot's
  entry in the buffer's list `+0x48`, taken as null, and still read, when the slot is not below the count `+0x3C`
 ¹¹.
- `0x0070E1B0` ends with `0x006FB810(object, its sixth argument, 0)`¹². A negative answer is returned, after an
  ERROR line under the same two levels, source line `0x5D29`: "CPostEffect::EndPostEffectScene():
  EndPostEffectScene_Process() failed (0x%x: %s).", with the answer and the text `0x0071B3C0(answer)` gives for it. Any
  other answer gives 0¹³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070E1BF`-`0x0070E20B` |
| ² | `0x0070E210`-`0x0070E235` |
| ³ | `0x0070E23A`-`0x0070E257` |
| ⁴ | `0x0070E25C`-`0x0070E299` |
| ⁵ | `0x0070E29E`-`0x0070E2E5` |
| ⁶ | `0x0070E333`-`0x0070E34E` |
| ⁷ | `0x0070E47C`-`0x0070E485` |
| ⁸ | `0x0070E477` |
| ⁹ | `0x0070E3D0`-`0x0070E474` |
| ¹⁰ | `0x0070E2FE`-`0x0070E32B` |
| ¹¹ | `0x0070E36C`-`0x0070E3CD` |
| ¹² | `0x0070E495` |
| ¹³ | `0x0070E4A5`-`0x0070E4E8` |

</details>

### Reading the luminance back

`0x00780590(object, flag)` is `CTextureUtil::GetResult_UpdateInternalLuminance`, the name its own warning gives
(`0x00DAC250`, logged with the file `..\src\GPU\GPUTextureLuminance.cpp`). It is one of the three callers of `0x0077FFE0`
([above](#bodies-outside-the-member-lists)). It returns 0 and does nothing else when the float `+0x7C` is 0 or above¹. Otherwise the mode `+0x68` picks what runs before `0x007804C0(object)`², and it
returns 0:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007805A7`-`0x007805B9` |
| ² | `0x0078073A` |

</details>

- Mode 2 calls `0x0077FFE0(object)` until it answers 0, after one "CPU may be blocked." warning (line `0x589`) when the
  log levels `0x01F3BA80` and `0x01F3BA8C` are 1 or more¹.
- Mode 5 runs the same loop and gives the warning (line `0x626`, under the same log levels) only before the second
  call².
- Modes 3 and 4 ask each of the `+0x44` objects in the pointer array `+0x48` for a value through its slot `+0x58`,
  with the flag as the third argument, and cap each answer at `0xFF`, a negative answer kept³.
- Mode 4 then stores four bytes: with three or more objects, `+0xA2`, `+0xA1`, `+0xA0` and `+0xA3` take answers 0, 1,
  2 and 3; with fewer, `+0xA0`, `+0xA1` and `+0xA2` take answer 0 and `+0xA3` takes answer 1⁴.
  Mode 3 stores none of them.
- Mode 1 and any other mode go straight to `0x007804C0`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007805D5`-`0x0078060E` |
| ² | `0x0078062E`-`0x0078066E` |
| ³ | `0x00780675`-`0x007806D9` |
| ⁴ | `0x007806EF`-`0x00780729` |

</details>

## Layouts

<details>
<summary>Show the memory layouts</summary>

The library's global block, `CPostEffect`, is `0xD40` bytes at `[0x02EA0B70]`: the constructor `0x006FF5D0` zeroes the
byte `+0x00`, many of its pointers and counts and the custom glare fields `+0xC78` to `+0xCBF`¹, makes the heads of its three maps², fills the two init descriptors at
`+0x210` and `+0x328` with their defaults through `0x006CBBC0`³ and leaves the other fields as
the allocator gave them.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FF7DE`-`0x006FF816` |
| ² | `0x006FF643`-`0x006FF684` |
| ³ | `0x006FF744`-`0x006FF7A1` |

</details>

`CPostEffect::Initialize`¹ builds its members and stores the parameter defaults by calling the library's
own setters. The member names are the allocation names Initialize passes to `0x006DA880`; the init flags are the word
`0x20001` the game passes².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FF900` |
| ² | `0x006CBE02` |

</details>

`CPostEffect` (`0xD40` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x002` | `u8` | initByte002 | cleared by Initialize (`0x006FFA00`); read by no instruction |
| `+0x00A` | `u8` | heightReverse | the SetRenderSceneHeightReverse_Gcm flag: only cleared, by Initialize (`0x006FFBD1`) and by the setter `0x007112F0` (`0x00711332`), so it is always 0; read by `0x006FD110` (`0x006FD479`) |
| `+0x010` | `void*` | deviceContext | the device context: SetDeviceContext `0x00706690` stores it (`0x0070673A`); Initialize hands it to the GPU-device creation in its parameter record (`0x00700110`) |
| `+0x018` | `u64` | qword018 | cleared by the constructor (`0x006FF5FA`); read by no instruction |
| `+0x020` | `void*` | gpuDevice | m_pGPUDevice, the IGPUDevice Initialize creates through `0x00727050` (`0x0070012F`; "IGPUDevice::CreateDevice() failed") and resets through its vtable `+0x28` ("m_pGPUDevice->Reset() failed", `0x00700183`); used by every pass for its draws |
| `+0x028` | `void*` | deviceSurface | the first object the device returns through its vtable `+0x58` (`0x007001D3`); `0x006FD070` falls back to it as the effect source (`0x006FD0F7`) |
| `+0x030` | `void*` | deviceSurface2 | the second object the device returns through its vtable `+0x50` (`0x007001E1`); may be null |
| `+0x038` | `void*` | surfaceDesc | a `0x18`-byte description `+0x28` fills (`0x00700206`-`0x0070024B`); its `+0x08` and `+0x0C` are the width and height Initialize sizes the buffers from (`0x0070033C`-`0x0070034E`) |
| `+0x040` | `void*` | surfaceDesc2 | the matching `0x18`-byte description `+0x30` fills, or a copy of `+0x38` with its first dword 0 when `+0x30` is null (`0x00700232`-`0x00700280`) |
| `+0x048` | `void*` | keptDevice | a device Uninitialize keeps for the next Initialize (`0x007055FC`); Initialize prefers it to `+0x20` (`0x006FFA0A`-`0x006FFA14`) and clears it (`0x006FFA5B`) |
| `+0x050` | `void*` | ptr050 | no instruction stores a pointer here: the constructor clears it (`0x006FF616`) and Uninitialize releases and clears it (`0x00705A68`-`0x00705A77`); ApplyStaticSceneEffects `0x0070E1B0` calls its slots `+0x88` and `+0x78` without a null test (`0x0070E333`-`0x0070E34E`, `0x0070E485`) |
| `+0x058` | `void*` | depthFactorSource | the depth-factor source texture SetDepthFactorSource stores (`0x00711588`, `0x00711615`); the passes test it with `+0x468` before using the depth-factor path (`0x006F91A2`, `0x006F8073`) |
| `+0x060` | `void*` | outputTarget | the output target `0x0070D340` and `0x0070D360` set (`0x0070D340`, `0x0070D3ED`); ApplyEffects requires it while the byte `+0x147` is set (`0x0070BA53`, `0x0070BA5C`); EndPostEffectScene_Process swaps in its own target for the alpha pass and restores it (`0x006FBB20`, `0x006FBD89`) |
| `+0x068` | `u32` | outputKind | the kind stored with `+0x60` (`0x0070D346`, `0x0070D3E8`); 1 during the alpha pass (`0x006FBB2B`); with 1 the internal process takes format code `0x15` (`0x006F9219`-`0x006F9222`) |
| `+0x070` | `void*` | auxSource | the texture `0x0070DD30` stores (`0x0070DD30`); passed with `+0x7C`, `+0x80`, `+0x84` and `+0x88` by `0x006F35B0` (`0x006F3660`-`0x006F3674`) and EndPostEffectScene_InternalProcess (`0x006F94AA`-`0x006F94BE`); Initialize clears it (`0x00704C3F`) |
| `+0x078` | `u8` | auxFlag | cleared by Initialize (`0x00704C3B`) and written by nothing else; UpdateParameters_Base tests it (`0x006F78A9`) |
| `+0x07C` | `u32` | auxValue | 0 from Initialize (`0x00704C43`), written by nothing else; passed with `+0x70` (`0x006F3664`, `0x006F94AE`) |
| `+0x088` | `f32` | auxScale | 0 from Initialize (`0x00704C52`), written by nothing else; passed with `+0x70` (`0x006F3674`, `0x006F94BE`) |
| `+0x090` | `void*` | glareModulatorSource | the source texture of SetGlareModulatorSource (`0x0070D414`-`0x0070D479`): its third argument for a non-zero kind while the byte `+0x143` is set, cleared for kind 0 and for a non-zero kind while `+0x143` is 0 |
| `+0x098` | `u32` | glareModulatorKind | the source kind of SetGlareModulatorSource (`0x0070D40E`, `0x0070D461`): a kind above 5 answers `0x80070057` with nothing stored, after the ERROR line when the levels `0x01F3BA80` and `0x01F3BA90` are both at least 1 (`0x0070D409`-`0x0070D40C`, `0x0070D488`-`0x0070D4B7`); a non-zero kind while `+0x143` is 0 is stored as 0 with the answer 1, after the WARNING line (line `0x7A9B`) when `0x01F3BA80` and `0x01F3BA8C` are both at least 1 (`0x0070D427`-`0x0070D46E`); every other call answers 0; with a kind and no source texture the internal process uses m_pGlareModulatorWork (`+0x128`) instead (`0x006F9174`-`0x006F9185`, `0x006F9260`) |
| `+0x0A0` | `void*` | glareModulatorTexture | the glare-modulator texture of the current frame: EndPostEffectScene_InternalProcess sets it (`0x006F9304`-`0x006F9548`) and UpdateParameters_Base clears it (`0x006F825F`) |
| `+0x0A8` | `void*` | mapA | the header of the map built by `0x00714800` (`0x006FF643`-`0x006FF648`), keyed by texture: `0x0070D270` looks a source texture up in it for its view (`0x0070D276`-`0x0070D2BE`) and on a miss calls `0x006F1E00`(this, texture, its third to seventh arguments, &view), returning a negative answer with nothing stored (`0x0070D2C7`-`0x0070D2FB`); `0x006FF840` walks it at shutdown (`0x006FF8B7`) |
| `+0x0B0` | `u64` | mapASize | the element count of the `+0xA8` map, set to 0 by the constructor (`0x006FF63C`), by Uninitialize (`0x007058B7`) and, through `0x00714C60` (`0x00714CC6`), by Initialize (`0x006FFAEE`) and the shutdown `0x006FF840` (`0x006FF8D0`) |
| `+0x0B8` | `void*` | mapB | the header of the map built by `0x007147A0` (`0x006FF661`-`0x006FF666`); walked by `0x006FF840` (`0x006FF88B`) |
| `+0x0C0` | `u64` | mapBSize | the element count of the `+0xB8` map, set to 0 by the constructor (`0x006FF65A`), by Uninitialize (`0x00705977`) and, through `0x00714BE0` (`0x00714C46`), by Initialize (`0x006FFAFA`) and the shutdown `0x006FF840` (`0x006FF8A4`) |
| `+0x0C8` | `void*` | mapC | the header of the map built by `0x00714740` (`0x006FF67F`-`0x006FF684`); walked by `0x006FF840` (`0x006FF85F`) |
| `+0x0D0` | `u64` | mapCSize | the element count of the `+0xC8` map, set to 0 by the constructor (`0x006FF678`), by Uninitialize (`0x00705A64`) and, through `0x00714B60` (`0x00714BC6`), by Initialize (`0x006FFB06`) and the shutdown `0x006FF840` (`0x006FF878`) |
| `+0x0D8` | `void*` | effectSourceView | the effect source as a view, set by `0x0070D270` (`0x0070D325`); `0x006FD070` uses it first (`0x006FD076`-`0x006FD085`); cleared by `0x0070D240` (`0x0070D249`) |
| `+0x0E0` | `void*` | effectSourceTexture | the effect source as a texture; `0x006FD070` asks it for a view through its vtable `+0xA0` when `+0xD8` is null (`0x006FD094`-`0x006FD0BF`): a negative answer is returned as it is (`0x006FD0B7`), otherwise the view the call wrote stays in `+0xD38` and `0x006FD070` calls slot `+0x08` of that view (`0x006FD0B9`-`0x006FD0BF`) and returns 0; cleared by `0x0070D240` and `0x0070D270` |
| `+0x0E8` | `void*` | effectSourceBuffer | the effect source as a render buffer, set by `0x0070D240` (`0x0070D242`); `0x006FD070` takes its current texture when `+0xD8` and `+0xE0` are null (`0x006FD0CA`-`0x006FD0E8`); cleared by `0x0070D270` (`0x0070D30F`) |
| `+0x0F0` | `void*` | ptr0F0 | cleared by the constructor (`0x006FF687`) and Initialize (`0x00704C34`), stored by `0x0070DC90` (`0x0070DD14`); read by UpdateParameters_Base (`0x006F786A`) and the internal process (`0x006FB3E1`) |
| `+0x0F8` | `u8` | initBit31 | 1 when init flag `0x80000000` was given (`+0x145`, `0x00704C24`-`0x00704C2E`); UpdateParameters_Base tests it (`0x006F7861`) |
| `+0x100` | `u64` | qword100 | cleared by Initialize (`0x00704D60`); read by no instruction |
| `+0x108` | `void*` | renderBuffer | m_pRenderBuffer, the `0xA8`-byte render buffer Initialize allocates under that name (`0x00700977`-`0x007009BB`, constructor `0x0075B710`); its texture array (`+0x48`, current index `+0xA0`) holds the slots the `+0x4C8`.. indices name |
| `+0x110` | `void*` | renderGlare | m_pRenderGlare, the `0x310`-byte glare object (`0x007009C2`-`0x00700A06`, constructor `0x007687E0`); its Initialize, GenerateGlare and TonemapToSurface run from `0x00702223` and the internal process (`0x006FB14E`, `0x006FB6F6`) |
| `+0x118` | `void*` | depthOfField | m_pDepthOfField, the `0x4C0`-byte depth-of-field object (`0x00700AB5`-`0x00700AF9`, constructor `0x007790E0`); ApplyEffects_DepthOfField runs it (`0x006F60A1`). While `+0x130` is set, `0x00711820` stores its float argument at `+0x184` and its third argument, a dword, at `+0x188` of it and returns 0 (`0x0071182F`-`0x0071184E`); while `+0x130` is 0 it stores nothing and returns 1 (`0x00711820`-`0x0071182E`) |
| `+0x120` | `void*` | effectColorAlphaDestinationWork | m_pEffectColorAlphaDestinationWork, a `0xA8`-byte render buffer made when `+0x146` is set (`0x00700A61`-`0x00700AAE`); for the alpha output EndPostEffectScene_Process takes its current texture as the effect source (`0x006FB9B5`-`0x006FB9D5`) |
| `+0x128` | `void*` | glareModulatorWork | m_pGlareModulatorWork, a `0xA8`-byte render buffer made when `+0x143` is set (`0x00700A0D`-`0x00700A5A`); the glare-modulator step uses it (`0x006F9260`) |
| `+0x130` | `u8` | dofBuilt | 1 when the depth-of-field quality argument of Initialize is not negative (`0x007004C3`-`0x007004CA`). Without it `0x00711820` stores nothing and returns 1 (`0x00711829`), `0x007111C0` skips only its store at `+0x250` of m_pDepthOfField (`0x007111D1`-`0x007111DA`), and `0x00708710` stores a 0 enable (`0x00708720`) |
| `+0x133` | `u8` | airyDiscBuilt | aperture Airy disc: 1 with init flag `0x40000` (`0x006FFFB9`-`0x006FFFD3`); SetApertureAiryDiscEnable refuses while it is 0 (`0x0070A066`) |
| `+0x136` | `u8` | temporalAntialiasBuilt | temporal anti-alias: 1 with init flag `0x100000` when the device's `+0x8EB` is 0 (`0x00700283`-`0x007002AA`); Initialize then makes the history buffers (`0x007017E6`); while it is 0 SetTemporalAntialiasEnable (`0x0070AB80`) stores 0 at `+0xC24` and returns 1, for a non-zero enable after the WARNING line when the levels `0x01F3BA80` and `0x01F3BA8C` are both at least 1 (`0x0070AB86`-`0x0070ABCC`) |
| `+0x137` | `u8` | geometryBlurBuilt | geometry blur: 1 with init flag `0x40000` (`0x006FFE82`-`0x006FFE9C`); Initialize tests it at `0x00701131` |
| `+0x138` | `u8` | gaussianBlurBuilt | Gaussian blur: 1 with init flag `0x40000` (`0x006FFFD9`-`0x006FFFF3`); SetGaussianBlurEnable refuses while it is 0 (`0x0070A0F6`) |
| `+0x13D` | `u8` | heatShimmerParticleBuilt | heat-shimmer particles: 1 when `+0x13C` is set (`0x006FFF43`-`0x006FFF59`); SetHeatShimmerParticleEnable refuses while it is 0 (`0x0070A356`) |
| `+0x13E` | `u8` | feedbackBuilt | feedback: 1 with init flag `0x800000`, which also makes the per-view feedback buffers `+0x1B8` (`0x00703456`-`0x007034BB`); SetFeedbackEnable refuses while it is 0 (`0x0070AF96`) |
| `+0x13F` | `u8` | tonemapConvolutionBuilt | tonemap convolution: 1 when `+0xC48` is 1 or more or init flag `0x80000000` is set (`0x0070377E`-`0x00703802`); then m_pTonemapConvolutionTexture (`+0x1D0`) is made; SetTonemapResampleFilter refuses filter 1 while it is 0 (`0x0070B081`) |
| `+0x144` | `u8` | effectMaskBuilt | effect mask: 1 with init flag `0x400` (`0x00700036`-`0x00700050`); SetEffectMaskColorSource and SetEffectMaskAlphaSource refuse while it is 0 (`0x0070D5E7`, `0x0070D7A7`) |
| `+0x145` | `u8` | initBit31Byte | 1 with init flag `0x80000000` (`0x007037E8`-`0x007037FB`), which also forces `+0x13F`; copied to `+0xF8` (`0x00704C24`) |
| `+0x148` | `void*` | motionBlurInternalVelocityTexture | m_pMotionBlurInternalVelocityTexture (`0x00702AD5`-`0x00702B18`), sized from descriptor `+0xF0`/`+0xF4`; tested by GetMaxMotionBlurCameraRecurrences (`0x006FE52B`) |
| `+0x150` | `void*` | aoNormalDepthTexture | m_pAmbientOcclusion_NormalDepthTexture (`0x00702C5F`-`0x00702CA5`), sized from descriptor `+0xFC`/`+0x100`; used by ApplyEffects_GenerateNormalAndLinearDepth (`0x006F3D32`) and the ambient-occlusion pass `0x006F61F0` (`0x006F6268`) |
| `+0x158` | `void*` | aoNormalDepthReducedVertical | m_pAmbientOcclusion_NormalDepthTexture_ReducedVertical (`0x00702DD4`-`0x00702E17`); read by the ambient-occlusion pass `0x006F61F0` (`0x006F6288`) |
| `+0x160` | `void*` | aoNormalDepthReduced | m_pAmbientOcclusion_NormalDepthTexture_Reduced (`0x00702E1E`-`0x00702E61`); read by `0x006F61F0` and DrawDebugBuffers |
| `+0x168` | `void*` | aoResultReduced | m_pAmbientOcclusion_Result_Reduced (`0x00702E68`-`0x00702EAB`); read by `0x006F61F0` and DrawDebugBuffers |
| `+0x170` | `void*` | aoResultReduced2 | m_pAmbientOcclusion_Result_Reduced2 (`0x00702EB2`-`0x00702EF5`); read by `0x006F61F0` (`0x006F62AC`) |
| `+0x178` | `void*` | aoResultReduced3 | m_pAmbientOcclusion_Result_Reduced3: Initialize initialises it when present ("m_pAmbientOcclusion_Result_Reduced3->Initialize() failed", `0x00703148`-`0x007031B9`); read by `0x006F61F0` (`0x006F626F`) |
| `+0x180` | `void*` | aoResultReducedVertical | m_pAmbientOcclusion_Result_ReducedVertical (`0x00702EFC`-`0x00702F3F`); read by `0x006F61F0` (`0x006F62BB`) |
| `+0x188` | `void*` | aoResult | m_pAmbientOcclusion_Result: Initialize sets it to null (`0x00703238`) and initialises its device only when present (`0x00704089`-`0x007040DF`) |
| `+0x190` | `void*` | temporalAntialiasHistory | m_ppTemporalAntialias_History, one history buffer per effect view, made when `+0x136` is set (`0x007017F3`-`0x00701831`, `0x00701980`-`0x00701A67`); read by the temporal anti-alias pass `0x006F65A0` (`0x006F663C`) |
| `+0x198` | `void*` | taaWeightA | temporal anti-alias: a per-view float array made with the history buffers (`0x00701847`-`0x0070187E`); `0x0070E7A0` resets an entry to 1.0 (`0x0070E7F5`-`0x0070E7FC`): the view its second argument names, -1 meaning the active view `+0x1F0`, and every view only for `0x7FFFFFFF` (`0x0070E7C0`-`0x0070E7F3`, `0x0070E832`-`0x0070E843`); it answers 1 with nothing done while `+0x136` is 0 (`0x0070E7A4`-`0x0070E7B7`), else 0; read by the temporal anti-alias pass (`0x006F68A0`) |
| `+0x1A0` | `void*` | taaWeightB | temporal anti-alias: a second per-view float array (`0x00701885`-`0x007018BC`); `0x0070E7A0` resets the same entry to 1.0 (`0x0070E803`-`0x0070E80A`); read by `0x006F65A0` |
| `+0x1A8` | `void*` | taaLuminanceScale | temporal anti-alias: a per-view float array (`0x007018C3`-`0x007018FA`); `0x0070E7A0` resets the same entry to the scene luminance scale `+0x6D8` (`0x0070E811`-`0x0070E81F`); read by `0x006F65A0` |
| `+0x1B0` | `void*` | taaPerView16 | temporal anti-alias: a per-view array of 16-byte entries (`0x00701901`-`0x0070195E`); `0x0070E7A0` clears the same entry (`0x0070E822`-`0x0070E82D`); read by `0x006F65A0` |
| `+0x1B8` | `void*` | feedbackBuffers | m_ppFeedbackBuffer, one `0xA8`-byte render buffer per effect view, made when `+0x13E` is set (`0x0070347D`-`0x007035E7`); read by `0x006F6D80` and `0x0070B150` |
| `+0x1C0` | `void*` | feedbackTonemapTexture | m_pFeedbackTonemapTexture, allocated from the texture pool (`0x0075E2D0`, which calls `0x0075E330`(this, 1, its second to eighth arguments), `0x0075E2D4`-`0x0075E311`) when `+0x1C8` and the device's `+0x8E0` are 0 (`0x00703706`-`0x00703733`); read by `0x006F6D80` (`0x006F6DF0`) |
| `+0x1D0` | `void*` | tonemapConvolutionTexture | m_pTonemapConvolutionTexture, allocated from the texture pool when `+0x13F` is set and `+0x13E` is not (`0x00703809`-`0x00703855`); read by `0x0070B150` (`0x0070B22A`) |
| `+0x1D8` | `u32` | textureCount1D8 | Initialize counts textures into it and then stores 0 (`0x0070389B`-`0x00703916`), so it is always 0; Uninitialize reads it as the count for `+0x1E0` (`0x0070612A`) |
| `+0x1E0` | `void*` | textureArray1E0 | cleared by the constructor (`0x006FF728`) and only released by Uninitialize (`0x0070606F`-`0x00706158`); nothing stores a pointer here |
| `+0x1E8` | `void*` | viewFrameCounts | a per-view dword array (`0x00700DAF`-`0x00700DE9`); EndPostEffectScene_PreProcess increments the active view's entry each frame (`0x006F87A6`-`0x006F87AD`) |
| `+0x1F0` | `i32` | activeView | the active effect view, set by SetActiveView (`0x007067B5`, 0 to m_nEffectViews); -1 in a per-view call means this view. The setter `0x00706760` answers `0x80004005` while the byte `+0x00` is set, after the ERROR line when the levels `0x01F3BA80` and `0x01F3BA90` are both at least 1 (`0x00706764`-`0x00706798`), and `0x80070057` for a view below 0 or above `+0x328` (`0x007067A2`-`0x007067CD`); it also stores the view at `+0x20C` of m_pRenderGlare (`+0x110`) when that pointer is not null (`0x007067AE`-`0x007067C0`) and returns 0 |
| `+0x1F8` | `void*` | autoExposureParams | m_pAutoExposureParam, one `0x68`-byte record per effect view (`0x00700B5A`-`0x00700BBF`); its `+0x60` holds m_pQuerySceneLuminance (`0x00700CAC`) and its `+0x58` the exposure the game reads (`0x006DC4B0`) |
| `+0x200` | `void*` | autoFocusParams | m_pAutoFocusParam, one `0x48`-byte record per effect view (`0x00700BC6`-`0x00700C04`); its `+0x40` holds m_pQuerySceneDepth (`0x00700D63`) and its `+0x38` the focused distance the game reads (`0x006DC650`) ; `0x0070F200`(object, view, byte, float, float) first stores 1.0 in the object's dword `+0xC60` (`0x0070F252`), then writes the record's `+0x20` (its first float, below 0 as 0 and above 1.0 as 1.0, `0x0070F20D`-`0x0070F226`), its float `+0x28` (fifth argument, 0 unless above 0, `0x0070F229`-`0x0070F234`) and byte `+0x24` (the low byte of its byte argument) (`0x0070F2C1`-`0x0070F2D1`): for the view named when it is 0 or more and below the signed count `+0x328` (any other view gets no write and the answer 0), for the view of field `+0x1F0` when -1 is named, and for every view below the signed count `+0x328` when `0x7FFFFFFF` is named (`0x0070F25C`-`0x0070F29C`, `0x0070F2D6`-`0x0070F2E0`) ; it answers 1 when a record it wrote has a null `+0x40`, else 0 (`0x0070F2BB`-`0x0070F2C7`, `0x0070F2EC`). The tests at `0x0070F237`-`0x0070F24C` end in the answer `0x80070057` (`0x0070F2F1`) and are not true after the two clamps |
| `+0x208` | `u32` | initFlags | the init flag word as given to Initialize (`0x006FFB86`), before the adjustments made to the copy at `+0x20C` |
| `+0x330` | `u32[2]` | descCopy08 | descriptor copy `+0x08` and `+0x0C` (see PpfxInitDescriptor): the copy at `+0x328` that Initialize takes of `+0x210` (`0x006FFB0B`-`0x006FFB7C`) and adjusts |
| `+0x338` | `u32[2]` | descCopy10 | descriptor copy `+0x10` and `+0x14`, the render width and height overrides |
| `+0x340` | `u32[2]` | descCopy18 | descriptor copy `+0x18` and `+0x1C`, the render-scene width and height overrides |
| `+0x358` | `u8` | descCopy30 | descriptor copy `+0x30`; read at `0x0070256E` for the depth-of-field buffer scale |
| `+0x35C` | `i32` | descCopy34 | descriptor copy `+0x34`, the tonemap convolution level; read at `0x007037A2` and `0x007037B5` |
| `+0x360` | `u32[2]` | descCopy38 | descriptor copy `+0x38` |
| `+0x380` | `u32[2]` | descCopy58 | descriptor copy `+0x58` and `+0x5C`, the two format codes |
| `+0x394` | `u32` | descCopy6C | descriptor copy `+0x6C`, copied into the glare initialisation record (`0x00702120`) |
| `+0x440` | `u8` | depthTexture | the depth texture is used: 1 when init flag `0x10000` (PFXINIT_DEPTHTEXTURE, named by the message at `0x007000C1`) is given and the device's `+0x8E4` is set, else 0 (`0x00700465`-`0x00700486`); then 0 when `0x0071BB00` answers 1 for the dwords `+0x248` and `+0x24C`, descriptor `+0x38` and `+0x3C` (`0x0070048C`-`0x0070049A`). `0x0071BB00` answers 0 when the first of them is 0 or 1 and 1 for every other first value, whatever the second is (`0x0071BB03`-`0x0071BB63`). SetDepthFactorSource and UpdateParameters_Base test it (`0x00711526`, `0x006F8079`) |
| `+0x448` | `void*` | reductionTextures | an array of `+0x450` textures made when slots `+0x4C8` and `+0x4D0` differ (`0x00701BD3`-`0x00701C3B`); read by `0x006F2AF0` (`0x006F2BB0`) |
| `+0x450` | `i32` | reductionCount | ceil(log(size ratio of slots `+0x4D0` to `+0x4C8`) / log 0.5) - 1, at least 0 (`0x00701AD4`-`0x00701BD1`); the length of `+0x448` |
| `+0x458` | `void*` | array458 | an array Initialize makes (`0x00701DA3`-`0x00701DFD`); read by the internal process (`0x006F9E50`-`0x006FA151`) |
| `+0x460` | `i32` | count460 | -1 with init flag `0x400000`, else 0 (`0x0070054D`-`0x00700561`); the bound of Initialize's loops over `+0x458` (`0x00701E4A`, `0x00701ED4`) and of the internal process's (`0x006F9DA3`-`0x006F9F80`) |
| `+0x464` | `u8` | initBit17 | bit `0x20000` of the init flags (`0x007004D0`-`0x007004DB`); SetDepthFactorSource tests it (`0x0071164A`) |
| `+0x465` | `u8` | needsDepth | 1 when ambient occlusion, motion blur, depth of field, heat shimmer, init bit `0x10000000` or the antialias falloff (`+0x141`) is on together with `+0x440` or `+0x464` (`0x007004F4`-`0x00700547`); Initialize then checks the depth format (`0x00700693`, `0x0070107B`) |
| `+0x468` | `void*` | depthFactorTexture | the depth-factor texture of SetDepthFactorSource (`0x0071158C`, `0x0071160E`); the passes take the depth-factor path while it or `+0x58` is set |
| `+0x470` | `i32` | depthFactorKind | the kind SetDepthFactorSource stores (`0x007115B1`); the passes compare it with 8 (`0x006F3864`, `0x006F7883`); ApplyStaticSceneEffects requires 3, which its message calls PFXDFSRC_A (`0x0070E25C`, the text at `0x00D931D0`) |
| `+0x474` | `u32` | depthFactorParam | stored by SetDepthFactorSource (`0x0071159F`); `0x00708D10` takes it as the depth form when it is called with form 6 (`0x00708D4C`, `0x00708D58`) |
| `+0x478` | `f32` | depthFactorA | the first float SetDepthFactorSource stores (`0x00711593`-`0x007115B7`, as the first of 16 bytes); the passes take the 16 bytes from here (`0x006DBE4C`, `0x006F31CC`, `0x006F3D77`) |
| `+0x47C` | `f32` | depthFactorB | the second float SetDepthFactorSource stores (`0x00711599`-`0x007115B7`) |
| `+0x480` | `f32` | depthFactorC | 1.0 / `+0x478`, written by SetDepthFactorSource (`0x007115BE`-`0x007115E5`) |
| `+0x484` | `f32` | depthFactorD | -(`+0x47C` / `+0x478`), written by SetDepthFactorSource (`0x007115C6`-`0x007115DD`) |
| `+0x488` | `u8` | separateSceneBuffer | 1 when the effects need their own copy of the scene: the descriptor's `+0x110`, `+0x48B`, `+0x147`, `+0x48C`, a format or size different from the render buffer, or `0x0071B9C0` (`0x0070060B`-`0x00700670`, `0x00700FC6`-`0x00701074`); tested by the internal process (`0x006F9088`) |
| `+0x489` | `u8` | initBit2 | bit `0x4` of the init flags (`0x007002D1`-`0x007002DD`) |
| `+0x48A` | `u8` | initBit1 | bit `0x2` of the init flags (`0x007002E3`-`0x007002EE`); with `+0x489` and flag `0x100` it sets `+0x48C`; `0x006FC370` uses it to pick the HDR mode (`0x006FC3A8`) |
| `+0x48B` | `u8` | initBit3 | bit `0x8` of the init flags (`0x007002F4`-`0x00700300`); `0x006FC370` and `0x006FE7F0` test it |
| `+0x48C` | `u8` | hdrScene | set when `+0x489` or `+0x48A` is set and init flag `0x100` is given (`0x00700306`-`0x0070032B`); tested by most passes (`0x006F30E2`, `0x006F60C2`) |
| `+0x48D` | `u8` | srgbFormat | set with init flag `0x4000` when `+0x48E` is set (`0x007005A1`-`0x007005B6`), which also picks format code `0x1D` instead of `0x1C` (`0x007005BD`); Initialize tests it for descriptor `+0x5C`'s format (`0x00700FA4`-`0x00700FB4`) |
| `+0x48E` | `u8` | hdrInput | 1 when any of `+0x489`, `+0x48A`, `+0x48B` is set (`0x00700567`-`0x00700588`); `0x0070B390` then stores the inverse scale (`0x0070B3B0`); tested by the internal process |
| `+0x491` | `u8` | initBit3Copy | 1 when `+0x48B` is set (`0x00700618`-`0x0070062F`); tested at `0x00701169` |
| `+0x492` | `u8` | sceneBufferOnly | 1 when the scene needs its own buffer (`+0x488`) but no effect that draws in between is on (none of `+0x130`, `+0x131`, `+0x133`, `+0x134`, `+0x137`, `+0x138`, `+0x13A`, `+0x13C`, `+0x13E`, `+0x140`, `+0x142`), `+0x491` and `+0x147` are clear and the scene size fits the render size (`0x007010E0`-`0x007011A0`); then `+0x4D0` stays 0 (`0x007011CF`) |
| `+0x493` | `u8` | depthOfFieldDeviceFlag | the device's byte `+0x8E0` when depth of field is built (`0x0070123E`-`0x0070125D`), cleared when the depth-of-field table value is 5 to 7 and `0x0077F3C0` answers non-zero (`0x00701263`-`0x0070127A`); EndPostEffectScene_PreProcess tests it (`0x006F89CA`, `0x006F8AB9`) |
| `+0x494` | `u8` | byte494 | cleared and set by `0x006FD110` (`0x006FD1CB`, `0x006FD388`); tested by the internal process (`0x006F9B18`) |
| `+0x498` | `f32` | sceneScaleX | set by `0x0070D190` (`0x0070D1BF`, 0 becomes 1.0); the internal process multiplies by it (`0x006FB1A4`); 1.0 during the alpha pass (`0x006FB9E6`) |
| `+0x49C` | `f32` | sceneScaleY | set by `0x0070D190` (`0x0070D1C7`, 0 becomes 1.0); the internal process multiplies by it (`0x006FB1B1`) |
| `+0x4A0` | `f32` | sceneScale4A0 | the third float of `0x0070D190` (`0x0070D1CF`), stored as it is |
| `+0x4A4` | `f32` | sceneScale4A4 | the stack float of `0x0070D190` (`0x0070D1AF`-`0x0070D1B7`), stored as it is; `0x0070D190` returns 0 (`0x0070D1B5`), and turns a first or second float of 0 into 1.0 before it stores them (`0x0070D19B`-`0x0070D1AC`) |
| `+0x4A8` | `void*` | effectMaskColorSource | the source of SetEffectMaskColorSource (`0x0070D5DA`-`0x0070D639`); read by EndPostEffectScene_Process (`0x006FBEF4`) |
| `+0x4B0` | `void*` | effectMaskAlphaSource | the source of SetEffectMaskAlphaSource (`0x0070D79A`-`0x0070D7F9`); read by EndPostEffectScene_Process (`0x006FBEFB`) |
| `+0x4B8` | `u32` | effectMaskColorKind | the kind of SetEffectMaskColorSource (`0x0070D5CE`): above 4 answers `0x80070057` with nothing stored (`0x0070D5C9`-`0x0070D5CC`, `0x0070D648`-`0x0070D677`); kind 0 clears the source `+0x4A8`; a non-zero kind while the byte `+0x144` is 0 clears both and answers 1 (`0x0070D5D4`-`0x0070D62E`); the accepting paths answer 0 (`0x0070D5D8`, `0x0070D640`); the ERROR line (`0x7AEF`) and the WARNING line (`0x7B06`) print under the same two level tests as SetGlareModulatorSource's |
| `+0x4BC` | `u32` | effectMaskAlphaKind | the kind of SetEffectMaskAlphaSource (`0x0070D78E`), with the same rules for `+0x4B0` (`0x0070D789`-`0x0070D837`; the ERROR line `0x7B59` and the WARNING line `0x7B70`; the accepting paths answer 0 at `0x0070D798` and `0x0070D800`) |
| `+0x4C0` | `i32` | alphaOutputType | the alpha output type of SetAlphaOutputParameters (`0x0070DBFA`): -1 means the dword `+0x43C` (`0x0070DBA4`-`0x0070DBA9`), and a type above `+0x43C` answers `0x80070057` with nothing stored, after the ERROR line (line `0x7BCD`) when the levels `0x01F3BA80` and `0x01F3BA90` are both at least 1 (`0x0070DBAF`-`0x0070DBE6`); with 2 EndPostEffectScene_Process runs a second internal pass with neutral colour values for the alpha (`0x006FB92F`, `0x006FBA8E`); the storing path answers 0 (`0x0070DBF8`) |
| `+0x4C4` | `f32` | alphaOutputScale | the scale of SetAlphaOutputParameters (`0x0070DBF0`); applied at `0x006FBF55` |
| `+0x4C8` | `i32` | slotScene | a render-buffer slot index (-1 = the buffer's current one): 0 from Initialize (`0x007011AD`); BeginPostEffectScene copies it to `+0x4D8` (`0x0070B805`) |
| `+0x4CC` | `i32` | slotSceneOffset | 1 when the descriptor's `+0x40` count is not 0 (`0x007011B4`-`0x007011C0`); BeginPostEffectScene adds it to its slot argument (`0x0070B846`) |
| `+0x4D0` | `i32` | slotWork | a render-buffer slot: the `+0x40` count plus 1, or 1, when `+0x488` is set, else 0 (`0x007011C6`-`0x007011F0`) |
| `+0x4D4` | `i32` | slotRingStart | the first slot of the ring the passes rotate through (`0x00701211`, `0x00701315`); EndPostEffectScene_PreProcess and `0x006FE080` wrap within `+0x4D4` .. `+0x4D4` + `+0x36C` - 1 (`0x006F8951`-`0x006F8963`) |
| `+0x4D8` | `i32` | slotCurrent | the slot BeginPostEffectScene makes current in m_pRenderBuffer (`0x0070B80B`-`0x0070B869`) |
| `+0x4DC` | `i32` | slotChainStart | the image the effect chain starts from: the scene slot `+0x4C8` when `+0xD00` lets the chain read the scene buffer itself, else the work slot `+0x4D0` (`0x006F88FB`-`0x006F892E`); the ambient-occlusion pass `0x006F61F0` takes it as its source (`0x006F971B`-`0x006F9756`) |
| `+0x4E0` | `i32` | slotAmbientOcclusionResult | the ambient-occlusion result: the next ring slot while ambient occlusion is on (`+0xD30`), else `+0x4DC` (`0x006F8934`-`0x006F8967`); `0x006F61F0` draws into it (`0x006F62CF`) |
| `+0x4E4` | `i32` | slotTemporalAntialiasSource | the temporal anti-alias source, the same slot as `+0x4E0` (`0x006F896D`); the temporal anti-alias pass `0x006F65A0` reads it (`0x006F6647`) |
| `+0x4E8` | `i32` | slotTemporalAntialiasResult | the temporal anti-alias result: the next ring slot while temporal anti-alias is on (`+0xD31`), else `+0x4E4` (`0x006F8973`-`0x006F89A6`); `0x006F65A0` draws into it (`0x006F6680`) |
| `+0x4EC` | `i32` | slotDepthOfFieldSource | the depth-of-field source: the image after temporal anti-alias when `+0x55C` puts depth of field before motion blur (`0x006F89AC`-`0x006F89B5`), else the image after heat shimmer (`0x006F8A97`-`0x006F8AA4`); the first texture m_pDepthOfField->ApplyDepthOfField (`0x0077ECE0`) gets (`0x006F615B`-`0x006F618B`); also read by the auto-focus pass `0x006F4C40` (`0x006F4EEE`) |
| `+0x4F0` | `i32` | slotDepthOfFieldWork | the depth-of-field work buffer: a ring slot of its own while depth of field is on (`+0xCE3`) and the device flag `+0x493` is clear, else `+0x4EC` (`0x006F89BB`-`0x006F8A04`, `0x006F8AAA`-`0x006F8AF3`); the second texture ApplyDepthOfField gets (`0x006F6135`) |
| `+0x4F4` | `i32` | slotDepthOfFieldResult | the depth-of-field result: one more ring slot when, with `+0xCE3` set and `+0x493` clear, m_pDepthOfField's `+0x139` is also set (`0x0077F3A0`), else `+0x4F0` (`0x006F8A0A`-`0x006F8A3D`, `0x006F8AF9`-`0x006F8B2C`); the third texture ApplyDepthOfField gets (`0x006F6105`-`0x006F6131`) and the render buffer's current texture for the auto-focus pass (`0x006F6046`-`0x006F605C`); with `+0xD29` and `+0xD2A` set the internal process hands it to `0x006F2CB0` (`0x006F97A5`-`0x006F9822`) |
| `+0x4F8` | `i32` | slotOpticalVignetteSource | the optical-vignette source: the image after heat shimmer and the late depth of field (`0x006F8B32`); the vignette step `0x007436B0` reads it while `+0x494` is set (`0x006F9B18`-`0x006F9C4D`) |
| `+0x4FC` | `i32` | slotOpticalVignetteResult | the optical-vignette result: a ring slot of its own while `+0x494` is set, else `+0x4F8` (`0x006F8B38`-`0x006F8B6B`); `0x007436B0`'s destination (`0x006F9B91`-`0x006F9C4D`) |
| `+0x500` | `i32` | slotMotionBlurSource | the motion-blur source: the slot `0x006FE080` is given (`0x006FE08D`); the motion-blur pass `0x006F5740` reads it (`0x006F594B`) |
| `+0x504` | `i32` | slotMotionBlurWork | the motion-blur work buffer, written only while `+0xD09` is set: the source slot, or a ring slot of its own when the frame's recurrence count `+0xD10` is 2 or more (`0x006FE0A3`, `0x006FE0D0`-`0x006FE0DA`); `0x006F5740` passes it to the blur draws with the result slot (`0x006F59C0`-`0x006F59F5`, `0x006F5A88`) |
| `+0x508` | `i32` | slotMotionBlurResult | the motion-blur result: while `+0xD09` is set the next ring slot after the work buffer, or after the velocity buffer, else the source slot (`0x006FE093`, `0x006FE12D`, `0x006FE14C`); `0x006FE080` returns it as the chain's next image (`0x006FE153`) and `0x006F5740` draws into it (`0x006F5992`) |
| `+0x50C` | `i32` | slotMotionBlurVelocity | the motion-blur velocity buffer, written only while `+0xD09` is set: a ring slot of its own when the motion-blur type `+0xD0C` is 2 and neither a velocity source (`+0xA88`) nor m_pMotionBlurInternalVelocityTexture (`+0x148`) exists, else the source slot (`0x006FE0A9`, `0x006FE100`-`0x006FE11E`); UpdateParameters_Base then takes its texture as the velocity map `+0xAA0` (`0x006F821D`-`0x006F8258`) |
| `+0x510` | `i32` | slotHeatShimmerSource | the heat-shimmer source: the image after the early motion blur (`+0xD14`) (`0x006F8A43`-`0x006F8A58`); pTexUtil->HeatShimmerParticles (`0x00749FB0`, named by the message at `0x006F9AC6`) reads it (`0x006F9883`, `0x006F9A8E`) |
| `+0x514` | `i32` | slotHeatShimmerResult | the heat-shimmer result: a ring slot of its own while heat-shimmer particles are on (`+0xD24`, from SetHeatShimmerParticleEnable's `+0xAB0` in `0x006FDD10`), else `+0x510` (`0x006F8A5E`-`0x006F8A91`); HeatShimmerParticles' destination (`0x006F98B0`-`0x006F9A8E`) |
| `+0x518` | `i32` | slotAiryDiscSource | the aperture Airy-disc source: the image after the optical vignette and the late motion blur (`0x006F8B71`-`0x006F8B86`); the Airy-disc step reads it while `+0xD01` is set (`0x006F9CAC`-`0x006F9D21`) |
| `+0x51C` | `i32` | slotAiryDiscWork | the Airy-disc work buffer: the first of two ring slots, written only while `+0xD01` is set (`0x006F8B8C`-`0x006F8BC3`); read by the Airy-disc step (`0x006F9D25`) |
| `+0x520` | `i32` | slotAiryDiscResult | the Airy-disc result: the second ring slot while `+0xD01` is set, else `+0x518` (`0x006F8BC9`-`0x006F8BE2`); read by the Airy-disc step (`0x006F9D4F`) |
| `+0x524` | `i32` | slotGaussianBlurSource | the Gaussian-blur source, the same slot as `+0x520` (`0x006F8BE8`); the Gaussian-blur step, which passes the Gaussian parameters `+0xA20` to `0x00758860` (`0x006FA1ED`-`0x006FA226`), reads it while `+0xD08` is set (`0x006FA00C`-`0x006FA081`) |
| `+0x528` | `i32` | slotGaussianBlurWork | the Gaussian-blur work buffer: the first of two ring slots, written only while `+0xD08` is set (`0x006F8BEE`-`0x006F8C25`); read by the Gaussian-blur step (`0x006FA085`) |
| `+0x52C` | `i32` | slotGaussianBlurResult | the Gaussian-blur result: the second ring slot while `+0xD08` is set, else `+0x524` (`0x006F8C2B`-`0x006F8C44`); read by the Gaussian-blur step (`0x006FA0AF`) |
| `+0x530` | `i32` | slotLensDistortionSource | the lens-distortion source, the same slot as `+0x544` (`0x006F8D07`); the lens-distortion step `0x00743410` reads it while `+0xD27` is set (`0x006FA68F`-`0x006FA6E4`, `0x006FA8B6`) |
| `+0x534` | `i32` | slotLensDistortionResult | the lens-distortion result: a ring slot of its own while `+0xD27` is set, else `+0x530` (`0x006F8D0D`-`0x006F8D47`); `0x00743410`'s destination (`0x006FA711`) |
| `+0x538` | `i32` | slotChromaticAberrationSource | the chromatic-aberration source, the same slot as `+0x54C` (`0x006F8C89`); the chromatic-aberration step `0x00743930`, which takes the parameters `+0x9D8`..+`0xA14`, reads it while `+0x9D5` is set (`0x006FA416`-`0x006FA569`) |
| `+0x53C` | `i32` | slotChromaticAberrationResult | the chromatic-aberration result: a ring slot of its own while `+0x9D5` is set, else `+0x538` (`0x006F8C8F`-`0x006F8CC2`); `0x00743930`'s destination (`0x006FA48F`) |
| `+0x540` | `i32` | slotChromaticAberrationCopySource | the source of the chromatic-aberration copy, the same slot as `+0x53C` (`0x006F8CC8`); `0x007422F0` copies it to `+0x544` while `+0x9DD` is set (`0x006FA56E`-`0x006FA66F`); `+0x9DD` needs `+0x9DC`, which is always 0: its only caller `0x006DCCD0` calls it as `0x00709FB0`([`0x02EA0B70`], its second argument, 0, its third, fourth, fifth) (`0x0070476B`, `0x006DCCD4`-`0x006DCCF0`), so the copy never runs |
| `+0x544` | `i32` | slotChromaticAberrationCopyResult | the destination of the chromatic-aberration copy: a ring slot of its own while `+0x9DD` is set, else `+0x540` (`0x006F8CCE`-`0x006F8D01`), so always `+0x540`; read at `0x006FA5E7` |
| `+0x548` | `i32` | slotAntialiasSource | the antialias source, the same slot as `+0x52C` (`0x006F8C4A`); the antialias step `0x0074DC40`, which takes the falloff distances `+0xC58`/`+0xC5C`, reads it while `+0xC55` is set (`0x006FA2C1`-`0x006FA30D`, `0x006FA405`) |
| `+0x54C` | `i32` | slotAntialiasResult | the antialias result: a ring slot of its own while `+0xC55` is set, else `+0x548` (`0x006F8C50`-`0x006F8C83`); `0x0074DC40`'s destination (`0x006FA33A`) |
| `+0x550` | `i32` | slotEffectsResult | the finished effect image, the same slot as `+0x534` (`0x006F8D4D`): the render buffer's current texture while m_pRenderGlare->GenerateGlare (`0x00769C50`) and the tonemap run (`0x006FA9B3`, `0x006FAB76`, `0x006FB116`, `0x006FB1C3`); the scene slot `+0x4C8` replaces it when `+0xD00` is clear, `+0x48F` is set and the HDR encoding word's high half is 7 (`0x006FAA3A`-`0x006FAA50`) |
| `+0x554` | `i32` | slotLuminanceSource | the same slot as `+0x550` (`0x006F8D53`); when the HDR encoding word's high half is 7 the internal process hands its texture to the auto-exposure pass `0x006F4390`, the feedback pass `0x006F6D80` and `0x006F7330` (`0x006FB1FC`-`0x006FB2A0`) |
| `+0x55A` | `u8` | depthOfFieldApplied | 1 once ApplyEffects_DepthOfField has run in the frame (`0x006F61D3`); cleared by EndPostEffectScene_Process (`0x006FB88D`, `0x006FBCD0`) |
| `+0x55B` | `u8` | frameMode55B | set by EndPostEffectScene_Process from bit `0x10` of its flags or the byte `0x02EA147C`, and also when `+0x6D4` is 0 or less (`0x006FB8A2`-`0x006FB8CE`); 1 for the alpha pass (`0x006FBCEA`); tested by the passes (`0x006F43B2`, `0x006F4C61`, `0x006F8779`) |
| `+0x55C` | `u8` | depthOfFieldBeforeMotionBlur | 1 when `+0xD29` is set (`0x006F8912`-`0x006F8928`): EndPostEffectScene_PreProcess then gives depth of field its slots right after temporal anti-alias (`0x006F89AC`) instead of after heat shimmer (`0x006F8A97`), and the internal process draws it there (`0x006F9778`, `0x006F9AD4`) |
| `+0x560` | `i32` | hdrCode560 | the HDR code when `+0x48F` is clear, else 0 (`0x006FC575`-`0x006FC58C`); with `+0x48A` set the code for a high half of 7 and 0 for any other (`0x006FC593`-`0x006FC5B5`); 3 for an HDR scene `+0x48C` (`0x006FC5CC`) |
| `+0x564` | `i32` | hdrCode564 | the HDR code when `+0x48F` is set, else 0 (`0x006FC575`-`0x006FC58C`); 0 with `+0x48A` set and a high half other than 7 (`0x006FC5AE`) |
| `+0x568` | `i32[2]` | hdrFormatCodes | the HDR encoding codes `0x006FC370` derives from the mode `+0x730`: `+0x568` is 2, 5, 8, 11 or 14 (1, 4, 7, 10 or 13 while the byte `+0xCE1` is set) and `+0x56C` is 3, 6, 9, 12 or 15 for modes 3 to 7 in the high half (`0x006FC46E`-`0x006FC557`), both 3 and 1 for an HDR scene `+0x48C` (`0x006FC5CC`-`0x006FC5E2`), 0 without a mode (`0x006FC5EB`-`0x006FC5F2`) and with `+0x48A` set and a high half other than 7 (`0x006FC5AE`-`0x006FC5BC`); 0 from Initialize (`0x007011FD`); `+0x568` is read by ApplyApertureFilter (`0x0070BE4C`, `0x0070C1A2`) |
| `+0x570` | `i32` | hdrTechnique | `0x10` to `0x13` by the HDR encoding, else 0 (`0x006FC45E`-`0x006FC522`), and 0 again for an HDR scene `+0x48C` (`0x006FC5E2`); read by EndPostEffectScene_PreProcess (`0x006F8EB6`) |
| `+0x574` | `i32` | hdrFormatCodeCopy | a copy of `+0x568` (`0x006FC565`, `0x006FC5F9`); 0 from Initialize (`0x00701204`); read by the internal process (`0x006FAAA5`); taken before `+0x48A` and `+0x48C` change `+0x568` (`0x006FC5AE`, `0x006FC5D7`) |
| `+0x578` | `i32` | hdrCode578 | `+0x560` with 1, 4, 7, 10 and 13 raised to 2, 5, 8, 11 and 14 (`0x006FC600`-`0x006FC641`) |
| `+0x57C` | `i32` | hdrCode57C | 2, 5, 8, 11 or 14 from `+0x564` (`0x006FC648`-`0x006FC689`), 0 while `+0x48F` is clear; read by ApplyEffects_DepthOfField (`0x006F6074`) |
| `+0x580` | `i32` | hdrCode580 | `+0x568` with 1, 4, 7, 10 and 13 raised to 2, 5, 8, 11 and 14 (`0x006FC690`-`0x006FC6EB`) |
| `+0x584` | `i32` | hdrValue584 | the result of `0x007140C0` (`0x006FC449`-`0x006FC450`); read by `0x006FE7F0` (`0x006FE80F`) |
| `+0x590` | `i32` | multisampleMode | the mode of SetMultisampleMode (`0x00708159`) |
| `+0x594` | `i32` | multisampleValue | set by SetMultisampleMode (`0x00708163`-`0x00708257`); read by BeginPostEffectScene (`0x0070B86F`) and the internal process |
| `+0x598` | `i32` | sceneArgSlot | BeginPostEffectScene's second argument (`0x0070B7CB`) |
| `+0x59C` | `f32` | sceneArgValue | BeginPostEffectScene's fourth argument, a float, as it came (`0x0070B7E0`) |
| `+0x5A0` | `i32` | sceneArgFifth | BeginPostEffectScene's fifth argument (`0x0070B7D1`), which it also hands to `0x0075CD90` (`0x0070B8FE`) |
| `+0x5A4` | `f32` | cameraNear | the first float of `0x00706C20`, 1.0 when it is 0 or below (`0x00706C53`-`0x00706C81`); the float before the far distance, read with it by the depth-of-field update `0x006FC760` (`0x006FC7E2`) |
| `+0x5A8` | `f32` | cameraFar | the far distance of the render-scene perspective: `0x00706C20` stores its second float, 1000.0 when 0 or below (`0x00706C60`-`0x00706C90`); the game passes the camera's far value (`0x006CC260`) |
| `+0x5AC` | `f32` | cameraFieldOfView | twice the arctangent of `+0x5B0`, the field-of-view angle (atanf through the import thunk, `0x00861F44`(`+0x5B0`); `0x00706CA0`-`0x00706CB9`) |
| `+0x5B0` | `f32` | cameraTanHalfAngle | tan of half `0x00706C20`'s third float, or tan(0.392699) when that tangent is 0 or below (tanf through the import thunk: `0x00861F1A`(half the float), `0x00861F1A`(0.392699); `0x00706C26`-`0x00706C98`) |
| `+0x5B4` | `f32[2]` | cameraPair5B4 | set to 0 by `0x00706C20` as one qword (`0x00706C89`); both floats are read by `0x006FC760` (`0x006FCC11`, `0x006FCC1F`) |
| `+0x5BC` | `f32` | prevCameraNear | the previous frame's first float: `0x00706D90` stores it, 1.0 when it is 0 or below (`0x00706DC3`-`0x00706DF1`) |
| `+0x5C0` | `f32` | prevCameraFar | the previous frame's far distance: `0x00706D90` stores it, 1000.0 when it is 0 or below (`0x00706DD0`-`0x00706E00`), the game passing last frame's values (`0x006CC2A3`) |
| `+0x5C4` | `f32` | prevCameraFieldOfView | the previous frame's field-of-view angle (`0x00861F44`(`+0x5C8`); `0x00706E10`-`0x00706E29`) |
| `+0x5C8` | `f32` | prevCameraTanHalfAngle | the previous frame's tan of half the angle, tan(0.392699) when it is 0 or below (`0x00861F1A`(half the float), `0x00861F1A`(0.392699); `0x00706DB4`-`0x00706E08`) |
| `+0x5CC` | `u64` | prevCameraQword5CC | set to 0 by `0x00706D90` as one qword (`0x00706DF9`) |
| `+0x5D4` | `f32` | viewMatrix00 | cell [0][0] of the camera matrix at `+0x5D4`..+`0x613` that `0x00706F60` copies (`0x00706F89`) and converts with `0x006E3E00` unless its flag is set; identity without a matrix (`0x00707048`) |
| `+0x5E8` | `f32` | viewMatrix11 | cell [1][1] of the camera matrix (`0x0070703E`) |
| `+0x5FC` | `f32` | viewMatrix22 | cell [2][2] of the camera matrix (`0x00707034`) |
| `+0x610` | `f32` | viewMatrix33 | cell [3][3] of the camera matrix (`0x0070702A`) |
| `+0x614` | `f32` | viewInverse00 | cell [0][0] of the inverse `0x006F0800` computes of the camera matrix, at `+0x614`..+`0x653` (`0x00706FC8`; identity at `0x0070709A`) |
| `+0x628` | `f32` | viewInverse11 | cell [1][1] of the inverse camera matrix (`0x00707090`) |
| `+0x650` | `f32` | viewInverse33 | cell [3][3] of the inverse camera matrix (`0x0070707C`) |
| `+0x654` | `f32` | prevViewMatrix00 | cell [0][0] of the previous frame's camera matrix at `+0x654`..+`0x693` (`0x00707249`; identity at `0x00707304`); without its flag `0x00707220` converts `+0x5D4`, not this copy (`0x00707253`) |
| `+0x668` | `f32` | prevViewMatrix11 | cell [1][1] of the previous camera matrix (`0x007072FA`) |
| `+0x67C` | `f32` | prevViewMatrix22 | cell [2][2] of the previous camera matrix (`0x007072F0`) |
| `+0x690` | `f32` | prevViewMatrix33 | cell [3][3] of the previous camera matrix (`0x007072E6`) |
| `+0x694` | `f32` | prevViewInverse00 | cell [0][0] of the inverse of the previous camera matrix at `+0x694`..+`0x6D3` (`0x00707284`; identity at `0x00707356`) |
| `+0x6A8` | `f32` | prevViewInverse11 | cell [1][1] of the previous inverse (`0x0070734C`) |
| `+0x6D0` | `f32` | prevViewInverse33 | cell [3][3] of the previous inverse (`0x00707338`) |
| `+0x6D4` | `f32` | timeStep6D4 | the fifth argument of SetRenderSceneLuminanceScale (`0x00706B98`), 1/60 by default (`0x00704D6E`, `0x00705017`); a value of 0 or less sets `+0x55B` each frame (`0x006FB8C3`-`0x006FB8CE`); read by the auto-exposure pass `0x006F4390`, `0x006F4C40` and `0x006F6D80` |
| `+0x6D8` | `f32` | sceneLuminanceScale | SceneLuminanceScale, the sixth argument of SetRenderSceneLuminanceScale (`0x00706B70`), which must be above 0: otherwise the setter leaves the field and returns `0x80070057`, after the ERROR line when the levels `0x01F3BA80` and `0x01F3BA90` are both at least 1 (`0x00706BA0`-`0x00706BD9`); 1.0 during the alpha pass (`0x006FBC02`). The setter first runs `0x00706C20`(this, its three floats) (`0x00706B7F`), stores `+0x6D4` in either case (`0x00706B98`) and returns `0x00706C20`'s answer when that is negative, else 0, after storing the accepted value at `+0x6D8` (`0x00706BE6`-`0x00706BFF`); `0x00706C20` returns 0 at its one exit (`0x00706CAD`), so the negative case does not arise |
| `+0x6DC` | `f32` | luminanceFactor6DC | 1.0 from Initialize (`0x00704EE8`), forced to 1.0 for the alpha pass and restored (`0x006FBBF8`, `0x006FBDB2`); written by nothing else |
| `+0x6EC` | `u8[4]` | unusedSpan6EC | written and read by no function; nothing fixes its width |
| `+0x6F8` | `i32` | lightShaftIndex | the light shaft the light-shaft setters act on: Initialize sets it to each shaft while it sets them up and then to 0 (`0x00704884`, `0x0070492F`); read by SetLightShaftEnable (`0x00707880`), `0x00707950` and `0x00707A40` |
| `+0x6FD` | `u8` | changeFlag6FD | a change flag for the update `0x006FC760`, which clears it (`0x006FC7D0`). Set to 1 by `0x00706C20` and `0x00706D90` (`0x00706C4C`, `0x00706DBC`), `0x00706F60` and `0x00707220` (`0x00706F6A`, `0x0070722A`), `0x00708470`, `0x007084E0` and `0x00708540`, each twice (`0x00708486` and `0x007084C2`, `0x007084ED` and `0x00708510`, `0x0070854D` and `0x00708570`), `0x00708710` (`0x00708717`), `0x007114F0` (`0x007114F6`) and `0x007116A0` (`0x007116AC`), among others: the library's code holds 48 byte stores of 1 at displacement `+0x6FD`, 31 in 22 listed functions from `0x006F2690` to `0x007116A0` and 17 outside the function list, and one store of 0, the update's. `0x00708CD0` runs the update first while it is set (`0x00708CD6`-`0x00708CE2`) |
| `+0x700` | `f32` | focusDistance | depth of field: the focus distance; `0x00708540` stores the game's value (`0x00708542`, from `0x006CC090`), which is the auto-focus distance while the command's auto-focus byte is set; `0x00708470` and `0x007084E0` store their first float (`0x0070847B`, `0x007084E2`) |
| `+0x704` | `f32` | imageHeight | depth of field: the lens's picture height in metres, stored when 0 or more and left as it was for a negative value or a NaN (`0x0070855E`-`0x00708560`; `0x00708494`-`0x00708496` from the seventh argument of `0x00708470`, `0x007084FE`-`0x00708500` from the third float of `0x007084E0`); the game passes 35 / 1000 (`0x006CC144`); 0.024 by default (`0x00704C59`) |
| `+0x708` | `i32` | lensMode | depth of field: 0 from `0x00708540`, 1 from `0x007084E0`, the argument of `0x00708470` (`0x00708577`, `0x00708517`, `0x007084C9`) |
| `+0x70C` | `f32` | apertureFNumber | depth of field: the aperture f-number (`0x00708568`, `0x007084BA`, `0x00708508`); the game passes its f-number |
| `+0x710` | `f32` | lensParam710 | 1.0 from `0x00708540`, 0 from `0x007084E0`, a stack argument of `0x00708470` (`0x0070857D`, `0x00708521`, `0x007084AA`) |
| `+0x714` | `f32` | lensAngle714 | π/4 from `0x00708540` and `0x007084E0`, a stack argument of `0x00708470` (`0x00708587`, `0x00708527`, `0x007084B2`) |
| `+0x718` | `f32` | dofScale718 | 1.0 from Initialize (`0x00704C84`), written by nothing else; read by ApplyEffects_DepthOfField |
| `+0x720` | `f32[2]` | lensPair720 | set to 0 as one qword by `0x00708470`, `0x007084E0` and `0x00708540` (`0x0070848D`, `0x007084F7`, `0x00708557`); both floats are read by `0x006FC760` (`0x006FCB97`, `0x006FCBA6`) |
| `+0x728` | `f32` | exposure | the first float of `0x0070B390`, clamped to at least FLT_MIN (`0x0070B390`-`0x0070B3A8`); the game passes the active view's auto-exposure value (`0x006DC4B0` through `0x006CC170`); 1.0 during the alpha pass |
| `+0x72C` | `f32` | exposureScale | the second float of `0x0070B390`, stored as 0 when it is 0 or below (`0x0070B3FA`-`0x0070B420`); the game passes 2.0 when the device byte is set, else 1.0 (`0x00193E7F`, `0x00193EA6`) |
| `+0x730` | `i32` | exposureMode | the fourth argument of `0x0070B390`, stored on every call (`0x0070B3B7`) |
| `+0x734` | `f32` | hdrRange | the HDR range of `0x0070B390` (stack argument, the game passes 32.0), or 1.0 when `+0x48E` is set and `+0x738` takes 1 / range (`0x0070B3B0`-`0x0070B3F0`); `0x006FC370` keeps `+0x734` / `+0x738` clamped to 0.1..16 or 32 at `+0xC68` |
| `+0x740` | `f32` | block73C_04 | the second float of the 16 bytes Initialize copies from `0x008C5FD0` to `+0x73C` (`0x00704FC7`); read by no instruction |
| `+0x744` | `f32` | block73C_08 | the third float of that copy; read by no instruction |
| `+0x748` | `f32` | block73C_0C | the fourth float of that copy; read by the internal process and EndPostEffectScene_Process |
| `+0x74C` | `f32` | param74C | `0x0070AE10`'s float clamped to 0..1 (`0x0070AE18`-`0x0070AE30`); Initialize passes its default at `0x00704FBB`; read by the internal process and `0x006F4390` |
| `+0x758` | `f32` | focusNear | `+0x750` clamped between the near distance `+0x5A4` and 0.99 × far (`0x006FC7BC`-`0x006FC806`, `0x006FC760`) |
| `+0x75C` | `f32` | focusFar | `+0x754` clamped to the far distance and above `+0x758` (`0x006FC7C4`-`0x006FC846`) |
| `+0x764` | `i32` | vignetteMode | vignette: 0 off, 1 from `0x0070B4B0`, 2 from CPostEffect::SetVignetteByOptics `0x0070B500`, 3 from CPostEffect::SetVignetteByOpticsImageCircle `0x0070B610`, 4 from `0x0070B700` (`0x0070B4EC`, `0x0070B5F9`, `0x0070B6E2`, `0x0070B764`); the two optics setters store 0 first (`0x0070B511`, `0x0070B630`) and the other two store 0 only when they refuse (`0x0070B4CD`, `0x0070B724`); Initialize leaves it 0 through `0x0070B4B0`(0, 0.05) (`0x0070502C`); read by `0x006FD110` and `0x006FC760` |
| `+0x768` | `f32` | vignetteA | vignette: `0x0070B4B0`'s first float (`0x0070B4DA`) |
| `+0x76C` | `f32` | vignetteB | vignette: `0x0070B4B0`'s second float (`0x0070B4E4`), `0x0070B700`'s stack float (`0x0070B75C`) or SetVignetteByOpticsImageCircle's stack float (`0x0070B66A`) |
| `+0x770` | `f32` | vignetteC | vignette: the first float of SetVignetteByOptics (`0x0070B54D`), SetVignetteByOpticsImageCircle (`0x0070B64C`) and `0x0070B700` (`0x0070B744`) |
| `+0x774` | `f32` | vignetteOpticsA | vignette by optics: SetVignetteByOptics's second float (`0x0070B571`); read by `0x006FC760` and `0x006FD110` |
| `+0x778` | `f32` | vignetteOpticsB | vignette by optics: its third float (`0x0070B579`); read by `0x006FC760` and `0x006FD110` |
| `+0x77C` | `f32` | vignetteOpticsC | vignette by optics: its first stack float (`0x0070B581`); read by `0x006FC760` and `0x006FD110` |
| `+0x780` | `f32` | vignetteOpticsD | vignette by optics: its second stack float (`0x0070B589`); read by `0x006FC760` and `0x006FD110` |
| `+0x784` | `u8` | vignetteOpticsFlagA | vignette by optics: SetVignetteByOptics's third stack argument, a byte (`0x0070B555`-`0x0070B55A`) |
| `+0x785` | `u8` | vignetteOpticsFlagB | its fourth stack argument (`0x0070B566`-`0x0070B56B`), or the third stack argument of SetVignetteByOpticsImageCircle (`0x0070B641`-`0x0070B646`) |
| `+0x788` | `f32` | vignetteCircleA | vignette by optics image circle: SetVignetteByOpticsImageCircle's second float (`0x0070B654`); read by `0x006FC760` and `0x006FD110` |
| `+0x78C` | `f32` | vignetteCircleB | vignette by optics image circle: its third float (`0x0070B65F`); read by `0x006FC760` |
| `+0x790` | `f32` | vignetteCircleC | vignette by optics image circle: its second stack float (`0x0070B672`); read by `0x006FC760` |
| `+0x794` | `f32` | vignetteD | vignette: `0x0070B700`'s second float (`0x0070B74C`) |
| `+0x798` | `f32` | vignetteE | vignette: `0x0070B700`'s third float (`0x0070B754`) |
| `+0x79C` | `u8` | vignetteFlag79C | vignette: `0x0070B700`'s third stack argument, a byte (`0x0070B731`-`0x0070B73C`); not stored when the setter refuses |
| `+0x7A0` | `f32` | hdrLimit | `0x0070B390`'s last stack float, FLT_MAX becoming `0x7EFFFFFF` (`0x0070B40D`-`0x0070B42A`); the game passes -FLT_MAX (`0x006CC198`). `0x0070B390` returns 0; its `0x80070057` return (`0x0070B433`) sits behind a test of 0 above 0 (`0x0070B405`-`0x0070B40B`) and is never taken |
| `+0x96C` | `i32` | colourSpaceA | 0 from Initialize (`0x0070500C`). `0x0070B2A0` copies the 64 bytes at `+0x92C` to its second argument (`0x0070B2AD`-`0x0070B2DA`) and returns that pointer; when `+0x96C` differs from `+0x970` it first calls `0x006E2C30`(&a, `+0x96C`), `0x006E3000`(&b, `+0x970`) and `0x006F1070`(&c, &a, &b) (`0x0070B2DE`-`0x0070B318`) and then `0x006F1070`(copy, copy, &c) (`0x0070B32B`); `+0x92C` itself is not written |
| `+0x970` | `i32` | colourSpaceB | 0 from Initialize (the qword at `0x0070500C`); the second value `0x0070B2A0` compares |
| `+0x974` | `u8` | dofEnable | the depth-of-field enable: `0x00708710` stores the game's enable byte when `+0x130` is set and returns 0, else stores 0 and returns 1 (`0x00708710`-`0x00708733`), setting `+0x6FD` in both cases (`0x00708717`); read by the depth-of-field update `0x006FC760` |
| `+0x975` | `u8` | feedbackEnable | the feedback enable of SetFeedbackEnable (`0x0070AFE7`), 0 when `+0x13E` is clear (`0x0070AFD5`); read by the internal process and `0x0070B150` |
| `+0x978` | `f32` | feedbackParam978 | 0 from Initialize (`0x00704BBB`); also the setter `0x0070B000`'s second argument (`0x0070B002`), reached only from `0x006DC7A0`, which no call, jump or stored pointer names; read by `0x006F6D80` (`0x006F71DE`) |
| `+0x9CC` | `f32` | lensParam9CC | π from Initialize (`0x00704582`); read by `0x006F4C40`, the internal process and `0x006FD760` |
| `+0x9F0` | `f32[2]` | pair9F0 | the third float pair of `0x00709FB0` (`0x00709FE6`, from its sixth argument); (0, 0) from Initialize (`0x0070479A`) |
| `+0xA4C` | `i32` | sampleCountA4C | `0x0070A510`'s count argument clamped to 3..8, a negative value kept (`0x0070A526`-`0x0070A57F`); read by UpdateParameters_Base |
| `+0xA78` | `f32` | motionBlurParamA78 | -0.01 from Initialize (`0x00704AE5`), written by nothing else; read by the motion-blur pass `0x006F5740` |
| `+0xAA8` | `u64` | motionBlurStateAA8 | set by UpdateParameters_Base (`0x006F81E3`, `0x006F8200`); read by `0x006F36D0` and the motion-blur pass `0x006F5740` |
| `+0xACC` | `f32` | paramACC | 1.0, the first of four 1.0 floats Initialize stores at `+0xACC` (`0x007049A9`); read by `0x006FC760` |
| `+0xAF8` | `f32` | paramAF8 | 0.28 from Initialize (`0x007049ED`), written by nothing else; read by the internal process |
| `+0xB0C` | `f32` | paramB0C | 1.0 from Initialize (`0x00704A3E`); read by no instruction |
| `+0xB4C` | `f32` | matrixB38_11 | cell [1][1] of the matrix `0x0070A7F0` copies to `+0xB38` (identity at `0x0070A8D4`) |
| `+0xB60` | `f32` | matrixB38_22 | cell [2][2] of the `+0xB38` matrix (`0x0070A8CA`) |
| `+0xB78` | `f32` | matrixB78_00 | cell [0][0] of the inverse `0x0070A7F0` stores at `+0xB78` (`0x0070A868`; identity at `0x0070A930`) |
| `+0xB8C` | `f32` | matrixB78_11 | cell [1][1] of the `+0xB78` inverse (`0x0070A926`) |
| `+0xBA0` | `f32` | matrixB78_22 | cell [2][2] of the `+0xB78` inverse (`0x0070A91C`) |
| `+0xBB4` | `f32` | matrixB78_33 | cell [3][3] of the `+0xB78` inverse (`0x0070A912`) |
| `+0xBB8` | `i32` | aoMaskSource | ambient occlusion: the mask source channel of SetAmbientOcclusionMaskSource, 0 to 5 (`0x0070D945`), 0 when refused; read by the ambient-occlusion pass `0x006F61F0` |
| `+0xBBC` | `u8[4]` | unusedSpanBBC | written and read by no function; nothing fixes its width |
| `+0xBC8` | `f32` | aoMaskWeightR | ambient occlusion: the first float of the 16-byte vector SetAmbientOcclusionMaskSource copies to `+0xBC8` (`0x0070D93B`); 1.0 by default (`0x00704B91`) |
| `+0xBCC` | `f32` | aoMaskWeightG | the second float of the `+0xBC8` vector |
| `+0xBD0` | `f32` | aoMaskWeightB | the third float of the `+0xBC8` vector |
| `+0xBD4` | `f32` | aoMaskWeightA | the fourth float of the `+0xBC8` vector |
| `+0xBD8` | `f32` | aoMaskBiasR | the first float of the second vector SetAmbientOcclusionMaskSource copies to `+0xBD8` (`0x0070D94B`); 0 by default (`0x00704B9C`) |
| `+0xBDC` | `f32` | aoMaskBiasG | the second float of the `+0xBD8` vector |
| `+0xBE0` | `f32` | aoMaskBiasB | the third float of the `+0xBD8` vector |
| `+0xBE4` | `f32` | aoMaskBiasA | the fourth float of the `+0xBD8` vector |
| `+0xBEC` | `i32` | aoSampleCount | ambient occlusion: 16 from Initialize (`0x007046A0`); read by the ambient-occlusion pass `0x006F61F0` |
| `+0xBF0` | `f32` | aoParamBF0 | ambient occlusion: 1.0 from Initialize (`0x007046A6`); read by `0x006F61F0` and UpdateParameters_Base |
| `+0xBF4` | `f32` | aoParamBF4 | ambient occlusion: 1.0 from Initialize (`0x007046B0`); read by `0x006F61F0` and UpdateParameters_Base |
| `+0xC00` | `f32` | aoParamC00 | ambient occlusion: 0.0001 from Initialize (`0x007046C5`); read by `0x006F61F0` |
| `+0xC04` | `f32` | aoParamC04 | ambient occlusion: the first of four 0.5 floats from Initialize (`0x007046D3`); read by `0x006F61F0` |
| `+0xC08` | `f32` | aoParamC08 | the second 0.5 of that vector |
| `+0xC0C` | `f32` | aoParamC0C | the third 0.5 of that vector |
| `+0xC10` | `f32` | aoParamC10 | the fourth 0.5 of that vector |
| `+0xC14` | `f32` | aoParamC14 | ambient occlusion: 1.0 from Initialize (`0x007046DA`); read by `0x006F61F0` |
| `+0xC18` | `f32` | aoParamC18 | ambient occlusion: 1.0 from Initialize (`0x007046E4`); read by `0x006F61F0` |
| `+0xC24` | `u8` | temporalAntialiasEnable | the enable byte of SetTemporalAntialiasEnable: its argument while `+0x136` is set (`0x0070ABD7`, answer 0), else 0 (`0x0070ABC5`, answer 1) |
| `+0xC28` | `i32` | taaParamC28 | temporal anti-alias: 2 from Initialize (`0x00704668`); read by the temporal anti-alias pass `0x006F65A0` and UpdateParameters_Base |
| `+0xC30` | `f32` | taaBlend | temporal anti-alias: `0x0070ABF0`'s first float clamped to 0..1 (`0x0070ABF6`-`0x0070AC49`); 0.05 by default (`0x0070464B`) |
| `+0xC34` | `f32` | taaParamC34 | temporal anti-alias: `0x0070ABF0`'s second float (`0x0070AC04`) |
| `+0xC38` | `f32` | taaParamC38 | temporal anti-alias: a stack float of `0x0070ABF0` clamped to 0..1 (`0x0070AC1F`-`0x0070AC9B`) |
| `+0xC3C` | `f32` | taaParamC3C | temporal anti-alias: `0x0070ABF0`'s third float (`0x0070AC27`) |
| `+0xC40` | `f32` | taaParamC40 | temporal anti-alias: a stack float of `0x0070ABF0` clamped to 0..1 (`0x0070AC0F`-`0x0070AC6B`) |
| `+0xC44` | `f32` | taaParamC44 | temporal anti-alias: `0x0070ACB0`'s float clamped to 0..1 (`0x0070ACB8`-`0x0070ACD0`); read by `0x006F65A0` |
| `+0xC48` | `i32` | tonemapConvolutionLevel | the tonemap convolution level (`0x0070377E`-`0x007037CA`, from descriptor `+0x34`); read by the internal process and `0x0070B150` |
| `+0xC4C` | `i32` | tonemapResampleFilter | the filter of SetTonemapResampleFilter (`0x0070B0CF`); read by the internal process and `0x0070B150` |
| `+0xC50` | `f32` | tonemapResampleScale | \|SetTonemapResampleFilter's float\|, at most 1.0 (`0x0070B0C1`-`0x0070B0FF`) |
| `+0xC60` | `f32` | autoFocusSet | 1.0 once `0x0070F200` accepts auto-focus values (`0x0070F252`); read by the auto-focus pass `0x006F4C40` |
| `+0xC64` | `f32` | autoExposureSet | 1.0 from every call of `0x0070EC90`, whose one refusing return no input reaches (`0x0070ED70`); read by the auto-exposure pass `0x006F4390` |
| `+0xC68` | `f32` | hdrRangeRatio | `+0x734` / `+0x738` clamped to 0.1..16 when `+0x48E` is set, else 0.1..32 (`0x006FC6D1`-`0x006FC74A`); read by `0x006F4390` (`0x006F488E`) |
| `+0xC6C` | `i32` | glareMode | the glare mode of SetGlareParameters (`0x007075C4`); the game passes 1 (`0x006CC1E0`); read by the internal process |
| `+0xC70` | `f32` | glareRemapFactor | SetGlareParameters' fifth argument, refused when 0 or below (`0x0070756D`); stored when above 0.001, 0.001 (`0x3A83126F`) otherwise (`0x007075AB`-`0x007075E1`); read by the internal process (`0x006FAB86`, `0x006FB015`) |
| `+0xC74` | `i32` | glareActive | 1 from Initialize (`0x00704F0C`), and set by nothing else in the code the game reaches; two library setters no instruction or table references write it too: `0x006DB9C0` jumps to `0x00707600` with the object `0x02EA0B70`, which stores its edx argument, and `0x00707610` (behind `0x006DB9E0`) stores -1 (`0x0070761B`); `0x006FE7A0` reports glare on (1.0) while it is non-zero and the glare luminance `+0x6E4` is above 0, and with -1 only while the word `+0xC78` is not below 0 (`0x006FE7A0`-`0x006FE7DD`); read by the internal process and `0x006FE7F0` |
| `+0xCC0` | `i32` | paramCC0 | 1 from Initialize (`0x00704F6B`), written by nothing else; read by `0x006FECC0` |
| `+0xCD0` | `f32` | paramCD0 | 0 from Initialize (`0x007051A1`), written by nothing else; read by the internal process (`0x006FABE9`) |
| `+0xCD4` | `f32` | paramCD4 | 1.0 from Initialize (`0x007051A8`); the internal process divides by it (`0x006FAC47`, `0x006FACD2`) |
| `+0xCD8` | `f32` | paramCD8 | 1.0 from Initialize (`0x0070517D`); read by the internal process (`0x006FAE1E`) |
| `+0xCDC` | `f32` | paramCDC | 1.0 from Initialize (`0x00705187`); read by the internal process (`0x006FAE38`) |
| `+0xCE3` | `u8` | depthOfFieldActive | 1 when depth of field draws this frame: the f-number `+0x70C` and the near distance above 0, far above near, and `+0xCE4` and `+0x974` set (`0x006FCE54`-`0x006FCEA0`, in `0x006FC760`); cleared by UpdateParameters_Base when `+0x48F` is set and the high half of `+0x730` is 7 (`0x006F8063`) |
| `+0xCE4` | `u8` | depthOfFieldObjectFlag | 0 at the start of `0x006FC760` (`0x006FC7D7`), then the byte `+0x190` of the depth-of-field object `+0x118` (`0x006FCE32`-`0x006FCE39`) |
| `+0xCE5` | `u8` | depthTextureAsFactor | 1 when `+0xD2B` is set, the kind `+0x470` is 8 and neither `+0x468` nor `+0x58` is set (`0x006F8266`-`0x006F8292`) |
| `+0xCE6` | `u8[2]` | depthCopyPair | both 1 when `+0xD2B` is set, `+0xCE5` is clear and neither `+0x468` nor `+0x58` is set, else both 0 (`0x006F82FF`-`0x006F8323`, one word store) |
| `+0xCE8` | `f32` | depthOfFieldDepthScale | the depth scale: float 0 of the object's 16 bytes `+0x1EC` while `+0xCE3` is set, else 1.0 or 64000 * end / (end - start) (`0x006FCEAA`-`0x006FCFD2`) |
| `+0xCEC` | `f32` | depthOfFieldDepthOffset | the offset with `+0xCE8`: float 1 of those 16 bytes, else 0 or -64000 (`0x006FCEC4`, `0x006FCEE6`, `0x006FCFB5`) |
| `+0xCF0` | `f32` | depthOfFieldDepthScaleInverse | 1 / `+0xCE8` (`0x006FD02E`-`0x006FD037`), set by the depth-of-field update `0x006FC760`; with `+0xCF4` it undoes the `+0xCE8`/`+0xCEC` depth map, the last step of `0x00708D10`'s depth conversion (`0x00708E92`-`0x00708ECB`); `0x006FE620` starts the motion-blur depth window from it (`0x006FE671`) |
| `+0xCF4` | `f32` | depthOfFieldDepthOffsetInverse | -(`+0xCEC` / `+0xCE8`) (`0x006FD033`-`0x006FD04C`), the offset that goes with `+0xCF0`; added in `0x00708D10`'s last step (`0x00708EAB`) and in `0x006FE620` (`0x006FE681`) |
| `+0xCF8` | `f32` | depthReferenceDistance | the reference distance of the first step of `0x00708D10`'s depth conversion, which also uses the near and far distances (`0x00708DEF`-`0x00708E36`): the focus distance `+0x700` while depth of field is on (`0x006FCEAA`-`0x006FCEB0`); otherwise the near end of the depth window that motion blur (`+0xA64`/`+0xA68`), heat shimmer (`+0xB10`/`+0xB14`) and the antialias falloff (`+0xC58`/`+0xC5C`) need, the whole near-to-far range when `0x006FD760` asks or motion blur is type 2, raised to at least `+0x758`, and the far distance when nothing needs a window (`0x006FC9DA`-`0x006FCB26`, `0x006FCEDD`), or that window's far end capped at near x 64000 when both scene textures have depth formats and `+0x760` is clear (`0x006FCF3C`-`0x006FCFF5`); also read by `0x006F2CB0`, `0x006FD760`, `0x006FE620`, `0x0070E1B0` and `0x00708CD0`, which returns it after running the update `0x006FC760`(this) when `+0x6FD` is set (`0x00708CD6`-`0x00708CF5`) |
| `+0xCFC` | `u8` | effectsBeforeTonemap | 1 when any effect draws before the tonemap this frame: depth of field (`+0xCE3`), ambient occlusion (`+0xD30`), antialias (`+0xC55`), temporal anti-alias (`+0xD31`), chromatic aberration (`+0x9D5`, `+0x9DD`), lens distortion (`+0xD27`), Airy disc (`+0xD01`), Gaussian blur (`+0xD08`), motion blur (`+0xD09`) or heat shimmer (`+0xD24`) (`0x006F832C`-`0x006F8394`); while it is set the chain cannot start in the scene buffer (`0x006F8862`) |
| `+0xCFD` | `u8` | depthResolveNeeded | 1 when the frame needs the depth buffer: `+0xCE5` or `+0xCE0`, or ambient occlusion (`+0xD30`) or the velocity temporal anti-alias (`+0xD32`) working from the depth texture (`+0x440`) rather than a depth-factor source (`+0x468`, `+0x58`) (`0x006F839A`-`0x006F83F1`); EndPostEffectScene_PreProcess then resolves the depth-stencil texture (`0x00722800`, `0x00722900`) and sets `+0x558` (`0x006F8DD3`-`0x006F8DDC`, `0x006F8E3A`-`0x006F8E66`, `0x006F8F6F`-`0x006F8FAD`) and `0x02EA1900` is cleared while it is clear (`0x006F8D40`-`0x006F8D64`) |
| `+0xCFE` | `u8` | hdrEncodingsMatch | 1 when the two 16-bit halves of the HDR encoding word `+0x730` are equal (`0x006FC3EE`-`0x006FC422`); EndPostEffectScene_PreProcess lets HDR input (`+0x48E`) start the chain in the scene buffer only while it is set (`0x006F886B`-`0x006F887B`) |
| `+0xCFF` | `u8` | hdrEncodingAlternate | 1 when `+0x48F` is set and the low half of the HDR encoding word `+0x730` is not 8 (`0x006FC408`-`0x006FC43A`); `0x007140C0` then picks the encoding code `+0x584` (`0x006FC441`-`0x006FC450`), and `0x006FE7F0` moves its encoding code one step (2 to 3, 4 to 5, 6 to 7, 8 to 9; `0x006FE893`-`0x006FE8D1`) |
| `+0xD00` | `u8` | chainFromSceneBuffer | 1 when the effect chain reads the scene buffer itself: no output target (`+0x60`), no effect before the tonemap (`+0xCFC`) and, for HDR input (`+0x48E`), matching encodings (`+0xCFE`) (`0x006F885C`-`0x006F8885`); cleared when the scene texture is larger than the work texture (`0x006F888F`-`0x006F88F4`); `+0x4DC` is then `+0x4C8`, else `+0x4D0` (`0x006F88FB`-`0x006F890C`); while it is clear the internal process first copies the scene into the work slot (`0x006F90CC`-`0x006F94F3`) |
| `+0xD01` | `u8` | airyDiscActive | 1 when the aperture Airy disc is drawn: SetApertureAiryDiscEnable's flag `+0xA16`, `+0x71E` clear, the lens flag `+0xCE4`, `+0xA1D` or depth of field (`+0xCE3`), and the work texture's size times `+0xD04` above 0.725952 (`0x006FD580`-`0x006FD638`; UpdateParameters_Base calls it first, `0x006F7689`); gates the Airy-disc step (`0x006F9CAC`) and its two slots (`0x006F8B8C`) |
| `+0xD04` | `f32` | airyDiscScale | the aperture Airy-disc size per unit of image size: half of what m_pDepthOfField's `0x0076BA40` returns for `+0xA18` (`0x006FCE1F`-`0x006FCE4C`); `0x006FD580` tests the work texture's size times it against 0.725952 (`0x006FD5F9`-`0x006FD638`), the Airy-disc step multiplies by it (`0x006F9D8A`) and `0x006FD110` subtracts it from the vignette value (`0x006FD3B2`) |
| `+0xD08` | `u8` | gaussianBlurActive | 1 when Gaussian blur is drawn: SetGaussianBlurEnable's flag `+0xA1E`, `+0x71E` clear, and one of `+0xA20`, `+0xA24`, `+0xA28` not 0 (`0x006F772D`-`0x006F777E`); gates the Gaussian-blur step (`0x006FA00C`) and its two slots (`0x006F8BEE`) |
| `+0xD09` | `u8` | motionBlurActive | 1 when camera motion blur draws this frame: cleared each frame (`0x006F78EA`), set when the type's routine returns at least one recurrence and the blur passes the length test against `+0xA58` (`0x006F7F11`-`0x006F7F4B`); gates the late motion-blur draw (`0x006F9C52`), `0x006FE080`'s slots (`0x006FE080`), `+0xD14` (`0x006F7FA7`) and `+0xCFC` (`0x006F837D`) |
| `+0xD0C` | `i32` | motionBlurType | the camera motion-blur type for the frame: the type `+0xA3C` while motion blur is enabled (`+0xA39`) and `+0x71E` is clear, else -1 (`0x006FC8EC`-`0x006FC924`); UpdateParameters_Base picks the recurrence routine by it (0: `0x007449B0`, 1: `0x00744B90`, 2: `0x007472C0`; `0x006F7BB9`-`0x006F7EBE`), sets -1 (`0x006F78F1`) and stores it back when the blur draws (`0x006F7F52`); the motion-blur pass picks its draw by it (`0x006F5A46`-`0x006F5B98`); with 2 `0x006FE080` gives the velocity map a slot (`0x006FE100`) |
| `+0xD10` | `i32` | motionBlurRecurrences | the recurrence count the type's routine returned for the frame (`0x006F7C70`, `0x006F7DA8`, `0x006F7EC3`; stored `0x006F7F59`), 0 otherwise (`0x006F78FB`); with 2 or more `0x006FE080` gives the motion blur a work slot of its own (`0x006FE0D0`) |
| `+0xD14` | `u8` | motionBlurEarly | 1 when motion blur runs early in the chain, before heat shimmer: velocity motion blur (`+0xD09` with type 2, `0x006F7FA7`-`0x006F7FB9`), or type 1 or 2 with a usable depth window `+0xA64`/`+0xA68` (`0x007282F0`, `0x006F7FC2`-`0x006F8001`); EndPostEffectScene_PreProcess then gives it its slots before `+0x510` (`0x006F8A43`-`0x006F8A51`) and the internal process draws it there (`0x006F9829`-`0x006F9835`); else after the optical vignette (`0x006F8B71`-`0x006F8B7F`, `0x006F9C5B`-`0x006F9C67`) |
| `+0xD15` | `u8` | velocityMotionBlur | 1 with `+0xD14` when the frame's motion blur is type 2 (`0x006F7FB0`-`0x006F7FB9`); with it UpdateParameters_Base asks for the velocity map (`+0xD2C`, `0x006F8130`-`0x006F816B`) |
| `+0xD18` | `f32` | motionBlurDepthScale | the motion-blur depth window as a scale on depth: `0x006FE620` computes it from `+0xA64`/`+0xA68`, the near and far distances and `+0xCF0`..+`0xCF8` (`0x006FE658`-`0x006FE78A`) when `0x006FE590` accepts motion-blur type 1 or 2 with that window (`0x006F7B8D`-`0x006F7BB4`); cleared each frame (`0x006F7B79`); the motion-blur pass and `0x006F36D0` hand it with `+0xD1C` to their draws (`0x006F5A3F`, `0x006F3A04`) |
| `+0xD1C` | `f32` | motionBlurDepthOffset | the offset that goes with `+0xD18`: written by `0x006FE620` (`0x006FE68D`, `0x006FE78A`), cleared with it (`0x006F7B79`) |
| `+0xD20` | `f32` | velocityMapScale | the velocity-map scale: 0 each frame (`0x006F78E0`); for motion-blur type 2 the float `0x007472C0` writes through its 17th argument (the length is its 18th) over the work texture's size `+0x60` (`0x006F7EDE`-`0x006F7EF2`, stored `0x006F7F45`); raised to at least the temporal anti-alias value `+0xC38` when temporal anti-alias reprojects (`+0xC28` 1 or 2) (`0x006F8008`-`0x006F8044`); `0x006F36D0` and the motion-blur pass give it to the velocity-map draw `0x007485F0` (`0x006F3AF6`, `0x006F5DC2`) |
| `+0xD26` | `u8` | gateD26 | 1 when `+0xD27` or the byte `+0x994` is set and `+0x71E` is clear (`0x006F7842`-`0x006F785B`) |
| `+0xD27` | `u8` | lensDistortionActive | the byte `+0x98C` while `+0x71E` is clear (`0x006F7829`-`0x006F783C`) |
| `+0xD28` | `u8` | gateD28 | 1 when the byte `+0xF8` and the pointer `+0xF0` are set and `+0x71E` is clear (`0x006F7861`-`0x006F788A`) |
| `+0xD29` | `u8` | gateD29 | 1 when the byte `+0x78`, `+0xCE3` and the pointer `+0x70` are set and there is a depth-factor source: the kind `+0x470` is 8 or `+0x468` or `+0x58` is set (`0x006F7883`-`0x006F78E4`) |
| `+0xD2A` | `u8` | depthNeededEarly | 1 when `+0xD14`, `+0xD24` or `+0xA15` is set, or `+0xC54` is set and `0x007282F0` accepts the window `+0xC58`, `+0xC5C`, or `+0xD30` or `+0xD32` is set while none of `+0x468`, `+0x58` and the byte `+0x440` is set (`0x006F806A`-`0x006F8102`) |
| `+0xD2B` | `u8` | depthNeeded | 1 when `+0xD2A` or `+0xCE3` is set (`0x006F8108`-`0x006F8121`) |
| `+0xD2C` | `u8` | velocityMapWanted | 1 when `+0xD15` is set, or `+0xD31` with the mode `+0xC28` 1 or 2 (`0x006F8130`-`0x006F816B`) |
| `+0xD2D` | `u8` | velocityMapDrawn | 0 each frame, 1 at once when `+0xA80` is 2 and the pointer `+0xA88` is set (`0x006F8172`-`0x006F81A4`); set by the motion-blur pass (`0x006F5E41`, `0x006F5F87`) |
| `+0xD2E` | `u8` | ambientOcclusionCopy | 1 when `+0xD30` is set (`0x006F811A`-`0x006F812A`) |
| `+0xD2F` | `u8` | byteD2F | 0 each frame unless UpdateParameters_Base answers `0x80004005` first (`0x006F82F8`) |
| `+0xD30` | `u8` | ambientOcclusionActive | 1 when `+0xBE8` is set, `+0xBF0`, `+0xBF4` and `+0xBF8` are above 0 and `+0x71E` is clear (`0x006F768E`-`0x006F76DD`) |
| `+0xD31` | `u8` | temporalAntialiasActive | `+0xC24` while `+0x71E` is clear, 0 when `+0xC30` is at least 1.0 and `+0xC34` is 1.0 (`0x006F76CE`-`0x006F771B`) |
| `+0xD32` | `u8` | temporalAntialiasVelocity | `+0xD31` when the mode `+0xC28` is 2, else 0 (`0x006F7714`-`0x006F7727`) |
| `+0xD34` | `u8[4]` | unusedSpanD34 | written and read by no function; nothing fixes its width |
| `+0xD38` | `void*` | effectSourceCurrent | the effect source in use: `0x006FD070` picks it from `+0xD8`, `+0xE0`, `+0xE8` or `+0x28` (`0x006FD085`-`0x006FD0FB`); EndPostEffectScene_Process sets and restores it around the alpha pass (`0x006FB9D5`, `0x006FBE90`); cleared by `0x0070D240` (`0x0070D257`), which also clears `+0xD8` and `+0xE0` (`0x0070D249`, `0x0070D250`), and by `0x0070D270` (`0x0070D31A`), which also clears `+0xE0` and `+0xE8` (`0x0070D302`, `0x0070D30F`) |

`SetDepthFactorSource`¹ takes a kind, a texture, a second source object, a parameter and two
floats, and first sets the byte `+0x6FD` to 1². It has a source when either pointer is set³. A kind of 9 is resolved first⁴: with no source it becomes 8
while the byte `+0x440` is set and 3 otherwise; with a source it becomes 0 when the source's format code is
`0x14`, `0x28`, `0x2D` or `0x37` and 3 otherwise. The format code is the texture's dword `+0x44`, or the
second object's `+0xB0` when no texture is given.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007114F0` |
| ² | `0x007114F6` |
| ³ | `0x007114FD`-`0x0071150C` |
| ⁴ | `0x0071151C`-`0x00711557` |

</details>

A parameter of 5 is resolved next¹: with a source it becomes 0 for those four format
codes and 2 for any other; with no source it becomes 0 when the kind, as resolved, is 8 and 2 otherwise.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0071156B`-`0x00711640` |

</details>

With a source while the byte `+0x464` is 0, the call stores nothing more and answers `0x80004001`¹. When the levels `0x01F3BA80` and `0x01F3BA90` are both at least 1 it first logs, through
`0x006DF480`, a PPFX ERROR line, source line `0x8001`: "CPostEffect::SetDepthFactorSource(): Initialize() with
PFXINIT_DEPTHFACTORSOURCETEXTURE flag for user depth factor texture."

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00711645`-`0x00711682` |

</details>

Otherwise it answers 0 and stores the kind at `+0x470` and the parameter at `+0x474`. With a source and a kind
other than 8 it keeps the texture at `+0x468`, the second object at `+0x58` and the two floats at `+0x478` and
`+0x47C`¹; in every other case it stores 0 in both pointers and the floats 1.0 and 0². The 16-byte store that carries the floats also puts 0 in `+0x480` and `+0x484`³; the last two stores replace that with `1.0 / [+0x478]` at `+0x480` and
`-([+0x47C] / [+0x478])` at `+0x484`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007115F8`-`0x00711619` |
| ² | `0x00711585`-`0x0071158C` |
| ³ | `0x007115A7`-`0x007115B7` |
| ⁴ | `0x007115BE`-`0x007115E5` |

</details>

`EndPostEffectScene_PreProcess`¹ gives each effect that is on its own render-buffer slots from the ring `+0x4D0`, `+0x4D4` .. `+0x4D4` + `+0x36C` - 1². An effect that is off passes its source slot on as its result. `EndPostEffectScene_InternalProcess`³ then draws the effects in this order:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F8740` |
| ² | `0x006F8904`-`0x006F8D53` |
| ³ | `0x006F9030` |

</details>

| Step | Effect | Runs while | Draw (call site) | Source slot | Result slot |
|---|---|---|---|---|---|
| 1 | Ambient occlusion | `+0xD30` | `0x006F61F0` (`0x006F9756`) | `+0x4DC` | `+0x4E0` |
| 2 | Temporal anti-alias | `+0xD31` | `0x006F65A0` (`0x006F9771`) | `+0x4E4` | `+0x4E8` |
| 3 | Depth of field, early | `+0xCE3` and `+0x55C` | `ApplyDepthOfField` `0x0077ECE0` in `0x006F6010` (`0x006F9791`) | `+0x4EC` | `+0x4F4`, work `+0x4F0` |
| 4 | Motion blur, early | `+0xD14` | `0x006F5740` (`0x006F9835`) | `+0x500` | `+0x508`, work `+0x504`, velocity `+0x50C` |
| 5 | Heat-shimmer particles | `+0xD24` | `HeatShimmerParticles` `0x00749FB0` (`0x006F9A8E`) | `+0x510` | `+0x514` |
| 6 | Depth of field, late | `+0xCE3`, `+0x55C` clear | `0x006F6010` (`0x006F9AE9`) | `+0x4EC` | `+0x4F4`, work `+0x4F0` |
| 7 | Optical vignette | `+0x494` | `0x007436B0` (`0x006F9C4D`) | `+0x4F8` | `+0x4FC` |
| 8 | Motion blur, late | `+0xD09`, `+0xD14` clear | `0x006F5740` (`0x006F9C67`) | `+0x500` | `+0x508`, work `+0x504`, velocity `+0x50C` |
| 9 | Aperture Airy disc | `+0xD01` | `0x00758860` (`0x006F9F78`) | `+0x518` | `+0x520`, work `+0x51C` |
| 10 | Gaussian blur | `+0xD08` | `0x00758860` (`0x006FA226`) | `+0x524` | `+0x52C`, work `+0x528` |
| 11 | Antialias | `+0xC55` | `0x0074DC40` (`0x006FA405`) | `+0x548` | `+0x54C` |
| 12 | Chromatic aberration | `+0x9D5` | `0x00743930` (`0x006FA569`) | `+0x538` | `+0x53C` |
| 13 | Chromatic-aberration copy | `+0x9DD`, never set | `0x007422F0` (`0x006FA66F`) | `+0x540` | `+0x544` |
| 14 | Lens distortion | `+0xD27` | `0x00743410` (`0x006FA8B6`) | `+0x530` | `+0x534` |
| 15 | Glare and tonemap | always; glare while `+0xC74` and `+0x6E4` allow (`0x006FAB37`-`0x006FAB69`) | `GenerateGlare` `0x00769C50` (`0x006FB116`), `TonemapToSurface` `0x00769FC0` (`0x006FB53F`) | `+0x550` | the output target |

Each result slot is the next step's source slot: `+0x4E0` = `+0x4E4`, `+0x52C` = `+0x548`, `+0x54C` = `+0x538`, `+0x53C` = `+0x540`, `+0x544` = `+0x530` and `+0x534` = `+0x550` = `+0x554` are stored from one register¹. Motion blur takes its slots from `0x006FE080` at whichever of the two places `+0xD14` picks.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F8967`-`0x006F8D53` |

</details>

`CPostEffect::EndPostEffectScene_InternalProcess` (`0x006F9030`, named by its log text) runs the steps of the table. It
first takes the texture utility from `0x007142F0` and calls `0x00714560`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F9069`, `0x006F9075` |

</details>

At six places it calls `0x00722900` and `0x0075BFC0(buffer, n, 0x7FFFFFFF)` on the render buffer `+0x108`, the pair the
motion-blur pass opens with: before the scene copy and the glare copy (first argument `0x1F`), after `0x006F35B0`,
before `0x006F3BE0`, after the glare setters and before the tonemap, where n is the dword `+0x594` instead of 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F91DF`-`0x006F91F6`, `0x006F9579`-`0x006F958E`, `0x006F967F`-`0x006F9694`, `0x006F96EE`-`0x006F9703`, `0x006FAE04`-`0x006FAE19`, `0x006FB2D1`-`0x006FB2E9` |

</details>

The scene copy runs while the byte `+0xD00` is 0 and one of the byte `+0x488`, the effect source `+0x60` and the byte
`+0xCE2` is set¹. Its source is the effect source, or the texture of the slot `+0x4C8` when
there is none, and its target the texture of the slot `+0x4D0`. It is skipped when there is no effect source, the
source is already in the target's list `+0x108` to `+0x110`, `+0xCE5`, `+0x468` and `+0x58` are all clear and no glare
copy is owed².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F9088`-`0x006F90DA` |
| ² | `0x006F90E0`-`0x006F91AB` |

</details>

The copy's HDR code is `+0x560`, or `0x15` when the dword `+0x68` is 1, and the range `+0x734`, `+0x738` goes to
`0x0073BB50`, which sets the constants of the three HDR formats from it
([Post-processing](../Graphics/post-processing.md); `0x006F91FB`-`0x006F9222`).

The source first goes through `0x006F2AF0`¹. With `+0xCE5`, `+0x468` and `+0x58` clear,
`0x006F1D40` runs and `0x007422F0` copies the source into the target with that code². Otherwise
`0x006F2CB0` makes the copy, with the depth-factor texture `+0x70` and the values `+0x7C` to `+0x88` while the byte
`+0xD29` is set, else null, 0, 2, 0 and 0.0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F924F`, `0x006F93B5` |
| ² | `0x006F9322`-`0x006F939D` |
| ³ | `0x006F9491`-`0x006F94F3` |

</details>

A glare copy is owed while the dword `+0x98` is not 0 and the texture `+0x90` is null. The scene copy then first
copies its source into the current texture of the buffer `+0x128` and stores that texture in `+0xA0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F9260`-`0x006F9315`, `0x006F93C6`-`0x006F947E` |

</details>

After the scene copy, while `+0x98` is not 0 and `+0xA0` is still null, `+0xA0` takes `+0x90` when that texture's
dword `+0x5C` is at most `2 * [+0xB0]` of the glare object `+0x110`. Else `+0x90`, or what `0x006F1650` answers when
`+0x90` is null, is copied into the current texture of the buffer `+0x128` and `+0xA0` takes that texture¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F950F`-`0x006F9631` |

</details>

Three calls follow before step 1. `0x006F35B0(object, flag)` runs while `+0xD2B` is set, its flag the byte `+0xD29`¹. `0x006FECC0` gives a float that is stored in the depth-of-field object's `+0x1C0` when there is
one². `0x006F3BE0` runs while `+0xD2E` is set³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F9638`-`0x006F9653` |
| ² | `0x006F969C`-`0x006F96B7` |
| ³ | `0x006F96C0`-`0x006F970B` |

</details>

Step 15 first picks the texture the glare reads¹. Glare is allowed when the dword `+0xC74` is
not 0 and the float `+0x6E4` is above 0, unless `+0xC74` is -1 and the float `+0xC78` is below 0; the test is made at
three places².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FA9E7`-`0x006FAA79` |
| ² | `0x006FAA7D`, `0x006FAAD8`, `0x006FAB37` |

</details>

When it is allowed, `0x00769110` hands the glare object `+0x110` the code `+0x574` with -1, -1 and `0x0073BB50` gets the
range, while `+0x48F` is set or `+0xD00` and `+0x48E` are both set¹; with `+0xD00` and `+0x48F`
both clear it hands -1, -1, -1². `0x00769110` stores its three codes at the object's `+0x200`,
`+0x204` and `+0x208`, and for a -1 the object's own code `+0xD8`, `+0xDC` or `+0xE0`³. The
glare object's floats `+0x128`, `+0x12C` and `+0x130` are set to 0, 2.0 and 1.0 on every path⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FAAA5`-`0x006FAAD1` |
| ² | `0x006FAB00`-`0x006FAB11` |
| ³ | `0x00769110`-`0x00769162` |
| ⁴ | `0x006FAB16`-`0x006FAB2D` |

</details>

While glare is allowed, a threshold is worked out from `+0x6E0`: with `+0x48E` set it is `[+0x6E0] * [+0x738]` when
the byte `+0x6E8` is set, else what `0x00729920` gives for it with the code `0x00714040` returns for the high half of
`+0x730`¹. A factor k is `+0xC70` when the dword `+0xC6C` is 1 and `+0xC70` is above 1.0, else
1.0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FAB98`-`0x006FABE0` |
| ² | `0x006FAB7D`-`0x006FAB94` |

</details>

The float `+0xCD0` then sets the glare object through the eight setters `0x00768E00` to `0x00768F50`. Above 0, the first
four get `+0xCD0`¹. Otherwise the first two get a value a, the next two `b - threshold` and the
last four 1.0. With `+0x48E` set, a is `+0x734` and b is `0x00769070() * [+0x738] * k`, at most
`[+0x734] / [+0xCD4] * k * k`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FAD71`-`0x006FAD9F` |

</details>

With it clear, a is `0x00769070()` and b that value `* k`, and when `0x00713D70(0x00713820(format))` answers false for the
format `+0x44` of the slot `+0x4D0`'s texture, a is at most `[+0x728] / ratio / [+0xCD4] * k * k`, ratio being
`+0x6D8` or `[+0x728] * [+0x6DC]` while `+0x48C` is set¹. On both paths the last four then get
`+0xCD4`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FABE9`-`0x006FAD6A` |
| ² | `0x006FADA4`-`0x006FADDA` |

</details>

`0x00769070()` answers a value by the format code at the glare object's dword `+0xC8`: 2048.0 for the codes `0x0B` to
`0x0E`, `0x23` to `0x26` and `0x37` to `0x3B`, 128.0 for `0x18` and `0x19`, 64.0 for any other¹. `0x00713D70` puts its code through `0x00713820` once more and answers true for the floating-point
formats, the results 2, 6, `0x0A`, `0x10`, `0x14`, `0x15`, `0x1A`, `0x22`, `0x28`, `0x29`, `0x36` and `0x43`, and
false for a code of 0 and any other².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00769076`-`0x007690EE` |
| ² | `0x00713D74`-`0x00713DE8` |

</details>

The glare object's `+0x1B8` and `+0x1B0` take `+0xCD8` and `+0xCDC`, and `+0x1BC` 1.0¹.
`0x00713F60` turns the glare type `+0xC74` into an index. For -1, the custom type, the function fills the static glare
description `0x02EA1640` (set up once by `0x0075F410` under the guard `0x02EA16B0`, `0x006FAE6F`-`0x006FAEC9`, which zeroes it
up to `+0x6F` except for `+0x10` to `+0x17`, `+0x20` to `+0x27`, `+0x34` to `+0x37` and `+0x40` to `+0x47`,
`0x0075F410`-`0x0075F43C`) through `0x0075F830` with the 18 fields from `+0xC78` to `+0xCBC` and a 1.0 and a 0 besides².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FAE1E`-`0x006FAE4B` |
| ² | `0x006FAECE`-`0x006FAFD2` |

</details>

`0x0075F830` first runs `0x0075F6A0`, described with the glare records below, on the description with the star-line number
-1, which frees the pointer at `+0x68` and zeroes `+0x48` to `+0x6F`. It then stores its own values over those that
`0x0075F6A0` works out at `+0x10`, `+0x24`, `+0x30` and `+0x34`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0075F89A`-`0x0075F913` |

</details>

The eight fields from `+0xC78` to `+0xC94` go to `+0x08` to `+0x24` in the same order, `+0xC98` to `+0x28`, `+0xCAC`
to `+0x2C`, `+0xCB0` to `+0x30`, `+0xCB4` to `+0x34`, `+0xCBC` to `+0x38` and `+0xCB8` to `+0x3C`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0075F6B7`-`0x0075F6DE`, `0x0075F70C`-`0x0075F7E3`, `0x0075F8BE`-`0x0075F913` |

</details>

`+0xC9C` goes to `+0x50`, `+0xCA0` to `+0x58`, `+0xCA4` to `+0x5C` and the byte `+0xCA8` to `+0x60`. The 1.0 goes to
`+0x54` and the 0 to `+0x40`; the qword `+0x00` is 0 and `+0x48` points at the name `UserDef`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0075F709`, `0x0075F7D9`, `0x0075F8F0`-`0x0075F94B` |

</details>

The glare source is first replaced by what `0x0076B1E0(depth-of-field object, glare +0xB0)` answers, when that is not
null, while `+0x48A` and `+0xCE3` are set and `+0x9D5`, `+0x9DD`, `+0xD24` and `+0xD27` are all clear¹. `0x0076B1E0(object, n)` walks the `+0x4A8` texture pointers from `[+0x4A0]` up to the first
whose dword `+0x5C` is below n and keeps the last before it.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FB021`-`0x006FB082` |

</details>

While bit `0x8` of the dword `+0x160` is clear it goes on in the same way through the pointers at `+0x38` of the
`+0x210` records of `0x108` bytes from `[+0x4B8]`. Null pointers are passed over, and with no such texture it answers
null¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0076B1E4`-`0x0076B26F` |

</details>

`GenerateGlare` `0x00769C50` then gets the glare object, the source, `+0x728`, the luminance scale `+0x6D8` (or
`[+0x728] * [+0x6DC]` while `+0x48C` is set), `[+0x6E4] / [+0x738]`, the threshold, the entry of `0x02EA1540` for
`+0xC6C`, the float `+0xC70`, the index, the description (null unless the type is -1), the float `+0x6D4`, the float
of `0x006FECC0`, the byte `+0x55B`, the dword `+0x98` and the texture `+0xA0`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FB086`-`0x006FB116` |

</details>

A negative answer is logged at line `0x6A4F` with the text `0x0071B3C0` gives for it, while `0x01F3BA80` and `0x01F3BA90`
are at least 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FB11D`-`0x006FB157` |

</details>

Between the two calls `0x006FE7F0` gives the frame values¹, and with a high half of 7 the tonemap source
becomes the texture of the slot `+0x554`². Passes then run on it: `0x006F4390` always, the
auto-focus pass `0x006F4C40` while the byte `+0x559` is clear, and either `0x006F6D80` while `+0x975` is set or, when it
is clear, `0x006F7330` while `+0xD28` is set or the dword `+0xC4C` (`+0xC48` when it is -1) is at least 1³. While `+0xD33` is set the source is what `0x0070B150` answers⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FB1F7` |
| ² | `0x006FB1FC`-`0x006FB22E` |
| ³ | `0x006FB232`-`0x006FB2A0` |
| ⁴ | `0x006FB2F5`-`0x006FB313` |

</details>

The dword `+0x988` is turned into a code for the tonemap: 0 gives 0, 1 gives 2, `0x301` 1, `0x501` 3, `0x60101` 4,
`0x801` 5 and any other value -1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FB32A`-`0x006FB37C` |

</details>

After `TonemapToSurface` `0x00769FC0`, while the dword `+0x4C0` is 1, slot `+0x160` of the device `+0x20` is called with
2, `0x00735720` draws the scene texture of the slot `+0x4C8` (or the effect source `+0x60`) with the code `0x15`, and
the slot is called again with 0; the draw's answer takes the place of the tonemap's¹. Slot
`+0x140` is then called with -1 and 1, and `0x00769110`, called with -1, -1, -1, puts the glare object's own codes
`+0xD8`, `+0xDC` and `+0xE0` back into `+0x200`, `+0x204` and `+0x208`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FB544`-`0x006FB696` |
| ² | `0x006FB6B6`-`0x006FB6C0`, `0x00769110`-`0x00769150` |

</details>

A negative answer is logged at line `0x6C30` under the `TonemapToSurface` text, and `0x006FF050` runs last¹. The function answers that negative value, or 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FB69C`-`0x006FB707` |
| ² | `0x006FB72E`-`0x006FB74C` |

</details>

`0x006F6010` answers 0 at once while the byte `+0xCE3` is 0¹. Otherwise it makes the result slot
`+0x4F4` the current slot of the render buffer `+0x108`², runs the auto-focus pass `0x006F4C40`,
and hands the depth-of-field object `+0x118` an HDR code with `0x00779910(object, code, -1, -1)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F6016`-`0x006F6029` |
| ² | `0x006F6046`-`0x006F6053` |

</details>

`0x00779910(object, code, b, c)` stores the code at `+0x228`, b at `+0x230` and c at `+0x22C`; for -1 the code and c
become 0 and b becomes what `0x00713760` gives for the code: 3 for 1 and 2, 6 for 4 and 5, 9 for 7 and 8, 12 for 10 and
11, 15 for 13 and 14, and any other code itself¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00779927`-`0x00779965`, `0x00713760`-`0x007137DC` |

</details>

The code `0x006F6010` hands over is its own object's `+0x57C`, and travels with the range `+0x734` and the float
`+0x738`; while the float `+0x718` is not 1.0 a code of 0 becomes 11 with both floats 1.0, and the second float,
`[+0x738]` or that 1.0, is then replaced by itself `/ [+0x718]`¹. The two floats go to
`0x0073BB50` on the texture utility².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F6061`-`0x006F60AF` |
| ² | `0x006F60BD` |

</details>

It then stores the exposure ratio in the object's float `+0x3BC`: the exposure `+0x728` over the float `+0x6D8`, or
over `[+0x728] * [+0x6DC]` while the byte `+0x48C` is set, which leaves `1 / [+0x6DC]`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F60C2`-`0x006F60FD` |

</details>

`ApplyDepthOfField` `0x0077ECE0` gets the textures of the slots `+0x4EC` (source), `+0x4F0` (work) and `+0x4F4`
(result), each null when the slot is not below the buffer's count `+0x3C` and -1 standing for the current slot, and
the byte 1¹. A negative answer is logged at line `0x5749` with the text `0x0071B3C0` gives for
it, while `0x01F3BA80` and `0x01F3BA90` are at least 1. The byte `+0x55A` is set to 1 and the answer returned².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F6105`-`0x006F618B` |
| ² | `0x006F6190`-`0x006F61E4` |

</details>

`0x006F5740` is the motion-blur pass. It does nothing while the byte `+0xD09` is 0 and always answers 0¹. It first calls `0x00722900` and `0x0075BFC0(buffer, 1, 0x7FFFFFFF)` on the render buffer `+0x108`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F5753`, `0x006F5FFB` |
| ² | `0x006F57DF`-`0x006F57F5` |

</details>

It builds two projections with `0x006E42C0`, both with the near and far distances `+0x5A4` and `+0x5A8`: this frame's
from the float `+0x5B0` and the pair `+0x5B4`, and the previous frame's from the float `+0x5C8` and the pair `+0x5CC`¹. `0x006FE4C0` gives a sample level, and the textures of the slots `+0x500` (source), `+0x508`
(result) and `+0x504` (work) are looked up².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F57FA`-`0x006F592C` |
| ² | `0x006F5946`-`0x006F59EE` |

</details>

A depth window is used only while the byte `+0xA39` is set, the type `+0xA3C` is 1 or 2 and `0x007282F0` accepts the
near and far distances with `+0xA64` and `+0xA68`; it is then the pair at `+0xD18`¹. The type
for the frame, `+0xD0C`, picks the draw. Type 0 calls `0x00744A90` with the three textures, the camera matrices `+0x5D4`
and `+0x654`, this frame's projection, the floats `+0xA44`, `+0xA48` and `+0xA54` and the level². Type 1
calls `0x007467E0` with the same and the previous projection and the depth window³. Any other type but 2
draws nothing.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F59F9`-`0x006F5A3F` |
| ² | `0x006F5AD9` |
| ³ | `0x006F5B82` |

</details>

Type 2 runs `0x006F36D0` and picks a depth texture. With a depth-factor kind `+0x470` other than 8 and neither `+0x468`
nor `+0x58` set it is the texture of the slot `+0x4D0`, read as plain depth. With kind 8 it is the render buffer's
texture `+0x90`[`+0xA4`], or the source texture read as plain depth when the dword `+0xC0` of the object at that
texture's `+0xA8` is not 0. Otherwise it is `+0x468`¹. `0x00709110` and `0x00708D10` give two depth
conversions for it and `0x007091B0` a sampler value².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F5B9D`-`0x006F5C3F` |
| ² | `0x006F5C56`-`0x006F5CB8` |

</details>

`0x00709110(object, out, buffer, plain, target)` ends in `0x00708D10`, which writes to `out` the conversion from a depth
kind to the depth form `target`, 0 in this pass¹. `0x00709110` also hands it a pair, a scale c and an offset
d that the depth read already carries. `0x00708D10` works them in last, so that its conversion `a * x + b` becomes
`a * (x - d) / c + b`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F5C46` |
| ² | `0x00708F00`-`0x00708F5F` |

</details>

The pair is the one at `+0x478` while `+0x468` or `+0x58` is not null, else 1.0 and 0. With `buffer` set, for the
render buffer's own depth texture, the kind is 0, and the pair becomes -1.0 and 1.0 when the byte `+0xCCC` is not 0.
Without it the kind is 6, or 2 with the pair 1.0 and 0 when `plain` is set, for a texture read as plain depth¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00709116`-`0x00709198` |

</details>

The dword `+0xA80` then sets the velocity mode: 0 gives a velocity map with the value -2, 1 a velocity map with the
dword `+0xA84`, anything else no map and `+0xA84`¹. A depth window, when there is one and the
texture is not plain depth, becomes `(s * a * c, s * (a * d + b) + o)` for the window pair s, o, the pair a, b of
`0x00708D10` and the pair c, d of `0x00709110`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F5CBD`-`0x006F5CEB` |
| ² | `0x006F5D03`-`0x006F5D65` |

</details>

While the byte `+0xD2D` is 0 and the mode asks for a map, `0x007485F0` draws the velocity map into `+0xAA0` with
`+0xAA8`, the float `+0xD20` and the pair `+0xA94`, and `+0xD2D` becomes 1¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F5DC2`-`0x006F5E41` |

</details>

`0x007485F0` turns the value -2 into 0 or 1 by the target texture¹. It gives 0 when the format
codes at the texture's `+0x44` and `+0x78` are both one of 2, 6, `0x0A`, `0x10`, `0x15`, `0x22`, `0x29` and `0x36`,
and 1 for any other. The draw gets the pair 1.0 and 0 for the value 0 and the pair 0.5 and 0.5 for every other². When the call `0x00722900` after the draw does not answer below 0, `0x007485F0` stores the value
at `+0xA9C` and answers 0; else it returns that answer³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0074880B`-`0x0074886D` |
| ² | `0x007489B0`-`0x007489CC` |
| ³ | `0x00748B63`-`0x00748BB6` |

</details>

The blur itself is `0x00747960`¹, which gets the number of passes and of samples from `0x007472C0` and draws
the passes along each pixel's movement. The last goes into the result, the others in turn into the work texture and
the source texture itself, and each pass reads the one before and averages its samples, with a step between them that
is longer than in the pass before by the factor of the sample count. The last pass has a sample count of its own and
also weights the colour by the four floats `0x00747960` is given, here 1.0 each².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F5F82` |
| ² | `0x007482BC`-`0x00748526` |

</details>

`0x007472C0` starts from a sample count n in the texture utility's dword `+0x22254`, or 5 when that is 1 or below. It
makes n odd when the dword `+0x22258` is 1 and even when that is 2. It then lowers n, by 2 in these two cases and else
by 1, until a shader for that count exists or n is below 2¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00747737`-`0x00747803` |

</details>

The number of passes then comes from `0x006EA580`. L is `h * [+0xA48]` for the picture height h, or h itself when that
float is 0 or below, and s is the step `+0xA54`. An s above 1 with `n * s` at least L becomes the larger of `L / n`
and 1. With `q = L / s + 1` there is no pass for a q of 1.1 or below¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007476CF`-`0x0074772F`, `0x006EA5B4`-`0x006EA60B` |

</details>

For a larger q the number of passes p is `log(q) / log(n)`, at least 1, rounded up, and the last pass takes
`q * n / n^p` samples, rounded up. That count is raised by one when it is even and `+0x22258` is 1, or odd and
`+0x22258` is 2, and is at most n.

When p is above the level of `0x006FE4C0`, and that is not negative, p becomes the level and the last pass takes n
samples¹. The step between the samples of the first pass is `L / (n^(p - 1) * m - 1)`, m being
the samples of the last pass; `0x007472C0` hands it on as a share of the length².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006EA611`-`0x006EA6BF` |
| ² | `0x006EA6C1`-`0x006EA751`, `0x00747855`-`0x007478CB` |

</details>

With no pass to draw `0x00747960` copies the source into the result with `0x007422F0` and returns the answer of that. When
the two are the same it draws nothing and answers 0, as it does after its passes¹. After the call `+0xD2D` is set to 1 again. `0x00747960` gets `+0xAA8` and the byte `+0xA90` only
while `+0xD2D` was 0 and the mode asked for no map; else it gets a null and 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00747C4E`-`0x00747D05`, `0x0074859E`-`0x007485A0` |
| ² | `0x006F5DB3`-`0x006F5E5D` |

</details>

`0x006FC370` derives the frame's HDR codes from the encoding word `+0x730` and answers 0. A word of -1 is first
replaced: `0x50005` when the byte `+0x490` is set, `0x50008` when it is clear and `+0x48A` is set, either of them
`0x30002` instead when the HDR-scene byte `+0x48C` is set, and 2 when neither byte is set¹.
While `+0x48B` is set, a low half of 8 is then replaced by the high half².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC384`-`0x006FC3CB` |
| ² | `0x006FC3D4`-`0x006FC3E7` |

</details>

For a high half of 3, 4, 5, 6 or 7 the code `+0x568` is 2, 5, 8, 11 or 14, or one less while the byte `+0xCE1` is set,
with `+0x56C` = 3, 6, 9, 12 or 15 and the technique `+0x570` = `0x10` to `0x13`, which stays 0 for 7¹. Any other high half but 0 leaves all three 0. `+0x574` takes `+0x568` here².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC46E`-`0x006FC557` |
| ² | `0x006FC565` |

</details>

The code then goes to `+0x564` when the byte `+0x48F` is set and to `+0x560` when it is clear, the other of the two
taking 0¹. While `+0x48A` is set, a high half of 7 puts the code in `+0x560` as well, and any
other clears `+0x560`, `+0x564`, `+0x568` and `+0x56C`². While `+0x48C` is set, `+0x560` and
`+0x568` become 3, `+0x56C` 1 and `+0x570` 0³. A high half of 0 clears `+0x560` to `+0x56C` and
`+0x574`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC56C`-`0x006FC58C` |
| ² | `0x006FC593`-`0x006FC5BC` |
| ³ | `0x006FC5CC`-`0x006FC5E2` |
| ⁴ | `0x006FC5EB`-`0x006FC5F9` |

</details>

`+0x578`, `+0x57C` and `+0x580` are `+0x560`, `+0x564` and `+0x568` with 1, 4, 7, 10 and 13 raised to 2, 5, 8, 11 and
14 and every other value kept, 0 among them¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC600`-`0x006FC6EB` |

</details>

`0x006FC760` is the per-frame depth-of-field update. It clears the bytes `+0x6FD` and `+0xCE4` and copies the focus
window `+0x750`, `+0x754` into `+0x758`, `+0x75C`. `+0x758` is kept at or above the near distance `+0x5A4` and at or
below `[+0x5A8] * 0.99`; `+0x75C` is kept at or below the far distance `+0x5A8`, which also takes its place when it is
0 or less, and when `+0x758` is not below it `+0x75C` becomes `[+0x758] + ([+0x5A8] - [+0x758]) * 0.01`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC7BC`-`0x006FC846` |

</details>

It asks `0x007282F0` whether the near and far distances accept the motion-blur window `+0xA64`, `+0xA68` (only while the
byte `+0xA39` is set and the type `+0xA3C` is 1 or 2) and the window `+0xC58`, `+0xC5C` (only while the byte `+0xC54`
is set)¹. It keeps the answer of `0x006FD760` and answers what `0x006FC280(object, 0, 1)` answers,
always 0², or, with a depth-of-field object `+0x118`, what the last call on that object below answers³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC84B`-`0x006FC8C2` |
| ² | `0x006FC350` |
| ³ | `0x006FC8C8`-`0x006FC8E5`, `0x006FCC40`, `0x006FCE18`, `0x006FD015` |

</details>

`0x006FC280(object, given, value)` does nothing without a depth-of-field object. With one, at `+0x118`, it stores a byte
at `+0x1E4` of the depth-of-field object: the third argument, or the byte `+0x760` of its own object when the second
argument is 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC295`-`0x006FC2B4` |

</details>

It then takes the format of the picture in slot `+0x4C8`, or the dword `+0x588` without one, that of the picture in
slot `+0x4D0`, which it reads with no test for a missing one, and the depth-of-field object's dword `+0xE0`; a slot of
-1 is the render buffer's current slot. It puts them in this order in a list of three codes and hands what `0x007141F0`
answers for these three to `0x00779830`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC2BB`-`0x006FC34B` |

</details>

`0x00779830(object, value)` stores the value of `0x007141F0` at `+0x17C`, and for a value below 0 that of the object's own
format `+0xE0`, where a format of 0 gives `0x18`. It sets the dword `+0x178` to 1 when `+0x17C` is not 0 or the byte
`+0x1E4` is set, else to 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00779844`-`0x007798F1` |

</details>

`0x007141F0(codes, count)` answers the smallest value its format codes give, or 0 when none gives one; a code of 0 is
passed over. After `0x00713820`, the codes `0x1C` to `0x20`, `0x31` to `0x34`, `0x3D` to `0x41`, `0x57` and `0x58`, the
formats with 8 bits a channel, give 8, and `0x0B` to `0x0E`, `0x23` to `0x26` and `0x37` to `0x3B`, those with 16 bits
a channel that are not floating-point, give 16. Any other code gives 24 when `0x00713D70` answers false for it and no
value when it answers true¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007141F7`-`0x007142D8` |

</details>

The motion-blur type for the frame, `+0xD0C`, is set to -1, and to the type `+0xA3C` with a call of the camera
comparison `0x006F8410`, whose five flags are not used here, while `+0xA39` is set and the byte `+0x71E` is clear¹. A third window, `+0xB10`, `+0xB14`, counts while the byte `+0xAB0`, the dword `+0xAB4`, the
pointer `+0xAB8` and the byte `+0xB18` are all set, one of the four floats from `+0xACC` is not 0 and `0x007282F0`
accepts it².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC8EC`-`0x006FC942` |
| ² | `0x006FC947`-`0x006FC9D8` |

</details>

Each window that counts, the motion-blur one left out for type 2, gives a span from its two values a and b:
`max(b, near)` to far when b is below a, near to `min(b, far)` when b is above a, and near to far when they are equal.
The depth range runs from the lowest start to the highest end of those spans¹. With no window
it is near to far when `0x006FD760` answered true or `+0xA39` is set with type 2, and no range is set otherwise. A range
that was set starts at `+0x758` or later and ends at `+0x75C` or sooner².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FC9DA`-`0x006FCAE6` |
| ² | `0x006FCAEC`-`0x006FCB26` |

</details>

With a depth-of-field object `+0x118`, `0x0077A1C0` gets the near and far distances, the float `+0x5B0`, the pair
`+0x5B4`, the focus distance `+0x700`, the picture height of the lens `+0x704`, the f-number `+0x70C`, the entry of
the table `0x02EA1528` for the lens mode `+0x708`, the floats `+0x710`, `+0x714`, `+0x720` and `+0x724`, and the range's
start, or 0 when no range was set¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FCB2A`-`0x006FCC3B` |

</details>

`0x0077A1C0` keeps the near and far distances at `+0x194` and `+0x198` and the pair at `+0x1A4` and `+0x1A8`. The float
after the distances is the tangent of half the view angle; at 0 or below it is that of 22.5 degrees. It is kept at
`+0x1A0`, and the whole view angle, twice its arc tangent, at `+0x19C`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077A1D9`-`0x0077A238`, `0x0077A29B`-`0x0077A30D` |

</details>

The focus distance is kept at `+0x1B4` and the picture height at `+0x1BC`¹, and both go to
`0x00779BC0` with the view angle and the remaining arguments. The byte `+0x190` becomes 1 when that answers 0 and the
angle is above 0 and below pi, else 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077A315`-`0x0077A31D` |
| ² | `0x0077A325`-`0x0077A351` |

</details>

`0x00779BC0` works out the lens. With the focus distance D, the picture height h and the view angle v the focal length
is `D * h / 2 / (tan(v / 2) * D + h / 2)`, or `h / (2 * tan(v / 2))` for a D of 0 or below¹. It
stores the focal length at `+0x1AC`, the f-number at `+0x1B8`, the aperture size at `+0x1B0`, the blur size of an
endlessly far point, `A * f / (D - f)` with A the aperture size and f the focal length, at `+0x1C8` and that size over
h at `+0x1E8`, both 0 when it answers 1².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00779C5B`-`0x00779CDB` |
| ² | `0x0077A0ED`-`0x0077A187` |

</details>

The lens mode says what the f-number argument p is. With f the focal length, `f0 = h / (2 * tan([+0x714] / 2))`, or 0
for a `+0x714` of 0 or below, and g the float `+0x710`, mode 0 takes p as the f-number and mode 1 as the aperture
size. Mode 2 takes `f^(1 - g) * p / f0 * f0^g` as the f-number, and mode 3 `f^g * p / f0 * f0^(1 - g)` as the aperture
size. The other of the two is f over the one taken¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00779CD3`-`0x00779D05`, `0x00779DBC`-`0x00779EF4` |

</details>

In modes 1 and 3, when the distance d in `+0x720` is above 0 and the blur c in `+0x724` is not 0, p is instead
`sign(d - D) * abs(c) * 2 * tan(v / 2) * (D - f) * (d - f) / (d - D)`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00779D21`-`0x00779DA5` |

</details>

`0x00779BC0` replaces the f-number N by what `0x0077F3D0(N, s)` gives, s being the float `+0x3C0`:
`2^(floor(2 * log2(N) / s + 0.49999) * s / 2)`, or N itself for an s of 0 or below¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077F3E1`-`0x0077F43A` |

</details>

While the byte `+0x3C4` is set `0x00779BC0` raises N to at least the limit that `0x00779980` answers, taken as 0 when
negative; the aperture size follows. That limit is the smallest f-number the lens has at the focal length of the view
angle `+0x19C`, worked out from up to three pairs kept from `+0x3CC` to `+0x3E4`, each an f-number and the focal
length it holds for, or the view angle while the byte `+0x3D4` is 0.

With f the focal length now and f1, f2 the ones of the pairs, each worked out as f is from its view angle where that
is what is kept, the limit with only the first pair (N1, f1) set is `N1 * (f / f1)^(1 - e)`, e being the float
`+0x3C8`. With more pairs it is `N1 * (f / f1)^(log(N2 / N1) / log(f2 / f1))` for the first two, or the same with the
second and third pair when N3 is above 0 and N2 is not above the view angle `+0x19C`. With two pairs and `+0x3D4` set,
the first length is still converted as if it were a view angle¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007799FC`-`0x00779B92` |

</details>

The limit is 0 when the first f-number `+0x3CC` is 0 or below, and `+0x3CC` itself when the length after it is¹. When D and h are above 0 but the f-number or the aperture size is not,
the f-number becomes 1e20 and the aperture size f over that².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077999F`-`0x007799DB`, `0x00779B12`-`0x00779B92` |
| ² | `0x00779E6A`-`0x00779EF4`, `0x00779F2A`-`0x00779F72` |

</details>

When the first f-number and the length after it are both above 0, `0x00779980` answers -1 for a view angle or a float
`+0x1B4` or `+0x1BC` of 0 or below¹. The set-up `0x00779150` leaves the f-numbers at
0 and e at 0.75², so the limit is 0 until a first f-number above 0 is stored.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007799DC`-`0x007799F1`, `0x00779B93` |
| ² | `0x007792D8`-`0x007792F4` |

</details>

`0x007087D0(object, N1, e, angle)` stores a first pair and sets the other two to 0¹;
`CPostEffect::Initialize` calls it with an N1 of 0². `0x00708770` stores N1 with an e of 1.0, and
`0x00708830` and `0x007088B0` store three pairs, with lengths and with view angles³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007087E5`-`0x0070880B` |
| ² | `0x00704D38`-`0x00704D4F` |
| ³ | `0x00708785`-`0x007087AC`, `0x00708843`-`0x0070888C`, `0x007088C3`-`0x0070890C` |

</details>

The limit goes to `+0x3F4`. `+0x1C4` takes the stepped p in mode 2, or the f-number before the 1e20 case in the other
modes and when that p is not above 0, and is raised to the limit while `+0x3C4` is set¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00779C10`-`0x00779C60`, `0x00779DB3`-`0x00779DBA`, `0x00779E16`-`0x00779E34`, `0x00779EF9`-`0x00779F28` |

</details>

The four floats at `+0x1EC` are the scale and the offset for storing a blur and the pair that undoes them; they are
1.0, 0, 1.0 and 0 while the dword `+0x178` is not 1 or when `0x00779BC0` answers 1¹. In every other case the scale s for a `+0x17C` above 0 is `c / (max(m, n) + c)`, held between
0.0001 and 0.5, and the offset is `1 - s`. Here c is the size at `+0x1E8`, and n is the blur size over h at the
range's start, used only when that start is above 0 and nearer than D.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00779F79`-`0x00779FBE`, `0x0077A0C2`-`0x0077A198` |

</details>

The limit m is 0.2 for a `+0x17C` up to 8, 0.4 up to 10 and 1.0 above¹. For a `+0x17C` of 0 or
below s is `64000 * z / D` and the offset is -s, z being the near distance `+0x194`, or the range's start when that is
above 0 and not above it; for a z of 0 or below s is 1.0². The pair that undoes them is `1 / s`
and `-offset / s`. `0x00779BC0` answers 1 when the focus distance or the picture height is not above 0, else 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00779FC4`-`0x0077A065` |
| ² | `0x0077A067`-`0x0077A0BE` |
| ³ | `0x00779F58`-`0x00779F77`, `0x0077A19B`-`0x0077A1AB` |

</details>

`0x006FC760` then picks one more call on the depth-of-field object by its own vignette mode `+0x764`: 2 `0x0077A380`, 3
`0x0077A3C0`, 4 `0x0077A640`¹. `0x0077A380` stores its two floats, a size and a distance, at `+0x1D0`
and `+0x1D4` and 0 in the dword `+0x1CC`. With that 0 the depth-of-field draws hand the two to `0x0076BA90`, which works
out from them and the lens the largest blur radius and the radius at that distance². In `0x0077A380` a first float below 0 changes nothing and gives `0x80070057`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FCC47`-`0x006FCE13` |
| ² | `0x00771EE5`-`0x00771F2F`, `0x00772E24`-`0x00772E62` |
| ³ | `0x0077A380`-`0x0077A3A0` |

</details>

`0x0077A3C0(object, size, blur, angle)` works out the same two floats, the distance being the one that gives the wanted
blur, and also puts 0 in `+0x1CC`. A size of 0 stores 0 in both¹, a blur of 0 counts as `2^-24`², and the answer is 0. When the first float comes out below 0 it changes nothing and gives
`0x80070057`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077A3DA`-`0x0077A3F7` |
| ² | `0x0077A3FC`-`0x0077A430` |
| ³ | `0x0077A5DA`-`0x0077A5E5` |

</details>

In `0x0077A3C0` F is the focal length `+0x1AC`, A the aperture size `+0x1B0`, D the focus distance `+0x1B4`, N the
f-number `+0x1B8`, h the picture height `+0x1BC` and T the tangent `+0x1A0`. With e the value `F * A` for a blur below
0 and `A / 2` for one above, x is the size, without its sign, of
`tan(angle / 2) / T * (D - F) / (D * N) * h * blur / 2 / e`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077A439`-`0x0077A596` |

</details>

The factor k is `1 / (x * F)` for a blur below 0 and `2 / (x + 1)` for one above. The size `+0x1D0` becomes
`k * h * size * (D - F) / (2 * D)`, and the distance `+0x1D4` `k * F / 2` for a blur below 0 and `-k * F / 2` for one
above¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077A4BE`-`0x0077A4E4`, `0x0077A59A`-`0x0077A5FD` |

</details>

`0x0077A640` stores its two floats at `+0x1D8` and `+0x1DC` and 1 in `+0x1CC`¹. The byte `+0xCE4`
takes the object's byte `+0x190`, and `+0xD04` is `0x0076BA40(object, [+0xA18], 1.0) * 0.5`².
Without the object `+0xCE4` stays 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077A640`-`0x0077A652` |
| ² | `0x006FCE1F`-`0x006FCE4C` |

</details>

The byte `+0xCE3` is 1 when the f-number and the near distance are above 0, far is above near and the bytes `+0xCE4`
and `+0x974` are set¹. It then copies `+0x700` to `+0xCF8` and the 16 bytes at the object's
`+0x1EC` to `+0xCE8`². Otherwise `+0xCF8` is the range's start (far when no range was set) and
`+0xCE8`, `+0xCEC` are 1.0 and 0³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FCE54`-`0x006FCEA0` |
| ² | `0x006FCEAA`-`0x006FCEC4` |
| ³ | `0x006FCED0`-`0x006FCEE6` |

</details>

In that case, when the format dwords `+0x44` of the textures of the slots `+0x4C8` and `+0x4D0` are not 0 and
`0x00713820` answers 2, 6, 10, 16, 20, 21, 34, 40, 41, 54 or 67 for both, the byte `+0x760` picks: set, `+0xCE8` is
`64000 * end / (end - start)` and `+0xCEC` is -64000; clear, `+0xCF8` is the lower of the end and `64000 * near`¹. The dword `+0x44` is read with no null test, and a slot not below the buffer's count `+0x3C`
gives a null texture there².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FCF3C`-`0x006FCFF5` |
| ² | `0x006FCF03`, `0x006FCF13`, `0x006FCF2C`, `0x006FCF39` |

</details>

Last, `+0xCF0` is `1.0 / [+0xCE8]` and `+0xCF4` is `-([+0xCEC] / [+0xCE8])`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FCFFD`-`0x006FD04C` |

</details>

`0x00708D10` writes a depth conversion to its second argument: 16 bytes holding a scale `a`, an offset `b`, `1.0 / a`
and `-(b / a)`¹, and returns 0. Its third and fourth arguments name the depth form converted
from and to; a 6 stands for the parameter `+0x474`². While the byte `+0x6FD` is set it runs the
update `0x006FC760(object)` first (`0x00708D5E`-`0x00708D67`, and once more at `0x00708DDE`-`0x00708DEA` when the two forms
differ).

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00708F65`-`0x00708FA2` |
| ² | `0x00708D46`-`0x00708D58` |

</details>

It starts from `a = 1.0`, `b = 0` and, when the two forms differ, applies each step that lies between the lower and
the higher of them, in rising order¹. Step 0 to 1 uses the near distance `n` (`+0x5A4`), the
far distance `f` (`+0x5A8`) and the reference distance `r` (`+0xCF8`): `a = (f - n) × r / (f × n)` and
`b = 1.0 - r / n`. Step 1 to 2 applies the depth-of-field map: `a = a × [+0xCE8]`, `b = b × [+0xCE8] + [+0xCEC]`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00708D8F`-`0x00708ECB` |

</details>

Step 2 to 3 applies the inverse map the same way, `a = a × [+0xCF0]`, `b = b × [+0xCF0] + [+0xCF4]`, and then
`a = a × k`, `b = b × k` with `k` the float `0x00709540(object)` returns¹. When the form
converted to is the lower of the two, the result is then inverted: `b = -(b / a)`, `a = 1.0 / a`². Last, on every path, come its two stack floats `s` and `o`, unless `s` is 1.0 and `o` is 0:
`b = b - (o / s) × a`, then `a = a × (1.0 / s)`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00708E92`-`0x00708ECB` |
| ² | `0x00708ED9`-`0x00708EFA` |
| ³ | `0x00708F00`-`0x00708F5F` |

</details>

`0x0070EC90`, the auto-exposure setter, takes a view, two floats `p` and `q` and five stack floats `t1` to `t5`. It
holds `p` to 0..1.0 and `q` and `t1` to 0 or more¹. `t2`, `t3` and `t4`, each when below 0,
take `p`, `q` and `t1` as just limited², and are then held to the same limits: `t2` to 0..1.0,
`t3` and `t4` to 0 or more³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070ECA7`-`0x0070ECD9` |
| ² | `0x0070ECDC`-`0x0070ED03` |
| ³ | `0x0070ED06`-`0x0070ED25` |

</details>

It stores 1.0 at `+0xC64`¹ and writes the values to the `0x68`-byte auto-exposure record of the view,
`[+0x1F8] + 0x68 × view`: the view named when it is 0 or more and below the signed count `+0x328`, the active view
`+0x1F0` standing for -1, and every view below the count for `0x7FFFFFFF`; any other view gets no record². The record takes `t5` at `+0x30`, `p` at `+0x34`, `q` at `+0x38`, `t1` at `+0x3C` and `t2`,
`t3`, `t4` at `+0x40`, `+0x44` and `+0x48`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070ED70` |
| ² | `0x0070ED7A`-`0x0070EE0E` |

</details>

`0x0070EC90` answers 1 when a record it wrote has a null qword `+0x60`, else 0¹. Its
`0x80070057` return² is never taken: the eight tests before it³ ask whether a value
lies outside the limit it has just been held to, and each is a `comiss` / `ja` pair, which a value that is not a
number does not take either.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0070EDD9`-`0x0070EDE3`, `0x0070EE15` |
| ² | `0x0070EE26` |
| ³ | `0x0070ED28`-`0x0070ED6A` |

</details>

The init descriptor, `PFX_INITPARAM` (named by Initialize's check of its first field), is `0x118` bytes. `0x006CBBC0` writes its defaults; `0x006CBD20` builds one on its stack and changes four fields before `0x006DAA70` passes it on (`0x006CBDD7` to `0x006CBDF3`). Initialize copies it to `+0x210` and again to `+0x328`¹ and works from the second copy.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FFA65`, `0x006FFB0B` |

</details>

`PpfxInitDescriptor` (`0x118` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x000` | `i32` | effectViews | PFX_INITPARAM::m_nEffectViews, the number of effect views: default 1 (`0x006CBBC2`); Initialize refuses a value below 1 with "PFX_INITPARAM::m_nEffectViews must be greater than or equal to 0." (`0x006FFDBB`) and allocates one auto-exposure record (`0x68` bytes) and one auto-focus record (`0x48` bytes) per view (`0x00700B5A`-`0x00700D9E`) |
| `+0x004` | `u32` | sceneFormat | a texture format code for the effect buffers; 0 (the default) lets `0x006F2380` choose, or the value at rbp-`0x80` when CPostEffect `+0x48F` is set (`0x00700F2B`-`0x00700F59`); read at `0x007003ED`. `0x006F2380` returns `0x00726FB0`(CPostEffect `+0x20`, flags, 3, list, 7, `0xA`): the flags 1 plus `0x80000` when bit `0x1000` of CPostEffect `+0x20C` is set, the list `0xA`, `0xA`, `0xB`, 2, `0x18`, `0x1C`, `0x57`, its count and the fallback `0xA` (`0x006F2393`-`0x006F23F2`) |
| `+0x008` | `u32` | sourceFormat | a second format code (`0x007003F7`); 0 takes `+0x04`'s value unless CPostEffect `+0x48C` is set (`0x00700443`); when it differs from `+0x04`'s result Initialize sets CPostEffect `+0x488` (`0x00700FB8`-`0x00700FC6`) |
| `+0x00C` | `u32` | sampleLimit | read at `0x00700402`; 0 becomes `0x7FFFFFFF` (`0x00701002`-`0x00701011`), the limit Initialize passes to `0x0071B9C0` (`0x0070104D`-`0x0070106A`); 2 or more back from that call sets CPostEffect `+0x488` |
| `+0x010` | `u32` | renderWidth | the render width; 0 (the default) takes the width of the device surface description at CPostEffect `+0x38` (`+0x08`) (`0x00700340`-`0x0070035D`) |
| `+0x014` | `u32` | renderHeight | the render height; 0 takes the device surface's height (`+0x0C`) (`0x0070034B`-`0x0070036C`) |
| `+0x018` | `u32` | sceneWidth | the render-scene width; 0 takes `+0x10`'s result (`0x00700370`-`0x0070037B`); a size different from the render size sets CPostEffect `+0x488` (`0x00700FCD`-`0x00700FE8`) |
| `+0x01C` | `u32` | sceneHeight | the render-scene height; 0 takes `+0x14`'s result (`0x0070037E`-`0x00700389`) |
| `+0x020` | `f32[2]` | aspect | `+0x20` is the view aspect ratio as a float: the game stores 16 / 9 (`0x008C5B38`, `0x006CBDD7`); 0 or less makes Initialize use render width / height (`0x007007AB`-`0x007007C1`, copy at CPostEffect `+0x348`); `+0x24` is a float kept at `+0x34C`: 0 or less becomes 4/3 with init flag `0x20000000`, else 1.0 (`0x0070083F`-`0x00700849`, `0x00700887`-`0x00700891`) |
| `+0x028` | `f32[2]` | sizeRatios | two floats kept at CPostEffect `+0x350` and `+0x354`: a value of 0 or less becomes 1.0, or 1.5 (`+0x28`) and 2/3 (`+0x2C`) when init flags `0x20000000` / `0x40000000` are set (`0x00700829`-`0x007008A5`); the glare sizing divides the aspect ratio by `+0x28` (`0x00701EFA`-`0x00701F18`) and the depth-of-field sizing divides by `+0x2C` (`0x00702566`); default 0 (`0x006CBBD9`) |
| `+0x030` | `u8` | dofScaleLinear | default 1 (`0x006CBC06`); when 0 the depth-of-field buffer scale becomes a square root (`0x0070256E`-`0x0070257F`, copy at CPostEffect `+0x358`) |
| `+0x031` | `u8[3]` | pad031 | written and read by no function; nothing fixes its width |
| `+0x034` | `i32` | tonemapConvolution | the tonemap convolution level: default -1 (`0x006CBC0A`) lets Initialize pick 1 when the render size differs from the device surface and 0 otherwise; any other value is kept at CPostEffect `+0xC48` (`0x0070377E`-`0x007037CA`), and 1 or more allocates m_pTonemapConvolutionTexture (`+0x1D0`) |
| `+0x038` | `u8[8]` | views | the qword 1 (`0x006CBC11`); the game's stack copy stores 0 in its first dword (`0x006CBDE8`) |
| `+0x040` | `i32[2]` | bufferCounts | `+0x40`: a count clamped to 0..16 into CPostEffect `+0x368` (`0x006FFE05`-`0x006FFE1E`), which sets the render-buffer slots `+0x4CC` and `+0x4D0` (`0x007011B7`-`0x007011F0`); `+0x44`: a count kept at `+0x36C`, raised to at least 1 by init flag `0x40000` and to at least 2 by `0x80000` (`0x006FFE2A`-`0x006FFE80`); default 0 (`0x006CBBDD`) |
| `+0x048` | `u32` | referenceWidth | the width the effect buffers are sized from; 0 (the default) takes the render width, or 1280 with init flag `0x200` (`0x007006D9`-`0x0070070B`); the game stores 1920 (`0x006CBDF3`) |
| `+0x04C` | `u8[4]` | glareScale | the glare buffer scale, a float; 0 or less takes `+0x00` of the glare quality row at `0x01F3C5B0` (8 bytes per row, indexed by the glare quality argument) (`0x00701EE7`-`0x00701EF7`); default 0 |
| `+0x050` | `u32[2]` | glareSize | `+0x50`: the glare buffer width, 0 = from the scale (`0x00701F64`-`0x00701F69`); `+0x54`: overrides the glare quality row's `+0x04` (`0x00701F6F`-`0x00701F7C`); default 0 (`0x006CBBE5`) |
| `+0x058` | `u32` | formatA | a texture format code; 0 lets `0x006F2410` choose (`0x00700F5C`-`0x00700F74`); passed into the glare initialisation record (`0x007020F0`) |
| `+0x05C` | `u32` | formatB | a texture format code; 0 lets `0x006F24F0` choose, or `0x1D` when CPostEffect `+0x48D` is set (`0x00700F77`-`0x00700FB4`); passed into the glare initialisation record (`0x007020F9`). `0x006F24F0` returns `0x00726FB0`(CPostEffect `+0x20`, `0x20001`, 3, list, 5, `0x18`): the list `0x18`, `0x18`, `0x1C`, `0x57`, `0x58`, its count and the fallback `0x18` (`0x006F2503`-`0x006F253D`) |
| `+0x060` | `f32[2]` | glareParams | `+0x60` (default 0.25, `0x006CBC19`) and `+0x64`: the first two values of the record Initialize hands m_pRenderGlare->Initialize (`0x007020C6`-`0x007020DC`, record at rbp+`0xB0`, call at `0x007021E0`) |
| `+0x068` | `u8[2]` | glareFlags | two bytes, default 1 and 1 (`0x006CBC21`), copied into the glare initialisation record (`0x0070213C`-`0x00702150`) |
| `+0x06A` | `u8[2]` | pad06A | written and read by no function; nothing fixes its width |
| `+0x06C` | `u32` | glareCount | default 8 (`0x006CBC27`); copied into the glare initialisation record (`0x00702120`) |
| `+0x070` | `u8[8]` | glareTail | `+0x70`: a float, default 0.25 (`0x006CBC2E`), copied into the glare initialisation record (`0x0070212C`); `+0x74`: 0 makes Initialize call `0x00711C10` after the glare set-up (`0x007022A8`-`0x007022B7`) |
| `+0x078` | `u32[2]` | lightShafts | `+0x78`: the number of light shafts, default 1 (`0x006CBC36`), clamped to 1..16 at CPostEffect `+0x3A0` (`0x007008AF`-`0x007008CA`); with init flag bit `0x10000000` Initialize allocates that many `0x68`-byte light-shaft records at `+0x6F0` (`0x007008D7`-`0x0070092F`) and sets each up (`0x00704878`-`0x00704920`); `+0x7C`: the depth-of-field buffer scale, 0 or less = `+0x00` of the depth-of-field quality row (`0x00700717`, `0x0070254A`-`0x0070255A`) |
| `+0x080` | `u32[2]` | dofSize | `+0x80`: the depth-of-field buffer width, 0 = from the scale (`0x007025E4`); `+0x84`: overrides `+0x04` of the depth-of-field quality table row at `0x01F3C5F0` (`0x1C` bytes per row) (`0x007025F0`-`0x00702600`); default 0 (`0x006CBBED`) |
| `+0x088` | `i32[2]` | dofTable | `+0x88`: overrides `+0x08` of the depth-of-field quality row when above -1 (`0x007007D9`-`0x007007ED`), which `0x00713EB0` converts for the depth-of-field initialisation record (`0x0070276D`-`0x007027A6`); the game stores 2 (`0x006CBDDD`); `+0x8C`: overrides the quality row's `+0x10` when not negative (`0x00702603`-`0x0070261C`); default -1 (`0x006CBC3E`) |
| `+0x090` | `i32[14]` | dofRow | fourteen values that replace the depth-of-field table row at `0x01F3C820` (`0x38` bytes per row) in the depth-of-field initialisation record when the first is not negative (`0x00702620`, `0x007027C9`-`0x0070286E`); default -1 each (`0x006CBC7D`-`0x006CBCBF`) |
| `+0x0C8` | `u32` | dofFormat | the depth-of-field texture format, 0 (the default) = the scene format; checked with the device (vtable `+0x260`) before use (`0x007026FF`-`0x00702757`) |
| `+0x0CC` | `i32` | dofTableB | overrides `+0x0C` of the depth-of-field quality row when above -1, and is forced to 0 while the byte `0x00D9F05E` is 0 (`0x007007F0`-`0x00700819`); 0 makes Initialize call `0x007233F0` on the device (`0x0070275B`-`0x00702768`); default -1 (`0x006CBC49`) |
| `+0x0D0` | `f32` | dofParamA | default 0.85 (`0x006CBC53`); the first of five floats copied into the depth-of-field initialisation record (`0x007029B9`) |
| `+0x0D4` | `f32[2]` | dofParamB | default 0.75 and 0 (`0x006CBC5D`); the second and third floats of the depth-of-field initialisation record (`0x007029C9`, `0x007029D9`) |
| `+0x0DC` | `f32` | dofParamC | default 1.0 (`0x006CBC68`); the fourth float of the depth-of-field initialisation record (`0x007029E9`) |
| `+0x0E0` | `u8[8]` | dofParamD | `+0xE0`: default 1.0 (`0x006CBC72`), the fifth float of the depth-of-field initialisation record (`0x007029F9`); `+0xE4`: overrides the depth-of-field quality row's `+0x14` when non-zero (`0x00702643`-`0x00702650`) |
| `+0x0E8` | `f32` | dofParamE | overrides the depth-of-field quality row's float `+0x18` when positive (`0x00702654`-`0x00702664`); default 0 (`0x006CBBFA`) |
| `+0x0EC` | `u8` | dofFlag | default 0 (`0x006CBC00`); copied into the depth-of-field set-up at `0x00702668` |
| `+0x0ED` | `u8[3]` | pad0ED | written and read by no function; nothing fixes its width |
| `+0x0F0` | `u8[8]` | velocitySize | `+0xF0`: the motion-blur velocity texture scale, a float, 0 = 1.0 (`0x00702B23`-`0x00702B2E`); `+0xF4`: its width, 0 = from the scale (`0x00702B5F`-`0x00702B64`); default 0 (`0x006CBCCA`) |
| `+0x0F8` | `u8[8]` | velocityFormat | `+0xF8`: the motion-blur velocity texture format, 0 = the value `0x00713820` picks (`0x00702BC0`-`0x00702BC8`); `+0xFC`: the ambient-occlusion normal-depth texture scale, a float, 0 = 1.0 (`0x00702D53`-`0x00702D61`); default 0 (`0x006CBCD1`) |
| `+0x100` | `u32` | aoWidth | the ambient-occlusion normal-depth texture width, 0 (the default) = from the scale (`0x00702D96`-`0x00702D9E`) |
| `+0x104` | `u32` | aoFormat | the ambient-occlusion normal-depth texture format, 0 (the default) = `0xA` (`0x00702CAC`-`0x00702CBA`) |
| `+0x108` | `u32` | dword108 | default 0 (`0x006CBCDF`); Initialize reads it into rbp+`0x28` (`0x00700435`) and uses it at `0x0070305A` in the ambient-occlusion set-up |
| `+0x10C` | `u32` | texUtilSize | default `0x100` (`0x006CBCE5`); Initialize hands it to the texture utility as its `+0x222C0` (`0x00700E27`-`0x00700E2D`) |
| `+0x110` | `u8` | externalFlag | default 0 (`0x006CBCEF`); kept at CPostEffect `+0x438`, which Initialize also sets when `+0x114` is 1 or 2 (`0x006FFC99`-`0x006FFCA6`) and copies to `+0x488` (`0x0070060B`) |
| `+0x111` | `u8[3]` | pad111 | written and read by no function; nothing fixes its width |
| `+0x114` | `u32` | externalMode | default 0 (`0x006CBCF5`); 1 or 2 sets CPostEffect `+0x438`, and 2 also adds init flag `0x400` (`0x006FFC99`-`0x006FFDB1`) |

`0x00713820`, which picks the velocity format of `+0xF8`, turns seven texture format codes into others and returns every
other code as it came: `0x1D` gives `0x1C`, `0x48` gives `0x47`, `0x4B` gives `0x4A`, `0x4E` gives `0x4D`, `0x5B`
gives `0x57`, `0x5D` gives `0x58` and `0x63` gives `0x62`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00713822`-`0x00713897` |

</details>

The integration object at `0x02D38540`, `0x10` bytes from `0x0065E5D0`:

`PostProcessingLibraryWrapper` (`0x10` bytes, offsets from the start of the record):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x00` | `void*` | record | the `0x78`-byte integration record built by `0x006CBAA0` (`0x0065E553`-`0x0065E56D`); every wrapper of `0x00193DA0` loads it first |
| `+0x08` | `u8` | ready | the ready flag: 0 from the constructor `0x0065E530` (`0x0065E54C`), 1 from `0x0065E580` after `0x006CBD10` (`0x0065E591`, called at `0x0062549D`), which only stores its second argument's low byte at `+0x74` of the record (`0x006CBD10`); `0x0018E470` reads the flag through `0x001976E0` (`0x0018E481`) and returns it combined by AND with the render parameter block's `+0xA0` (`0x0018E486`); the frame routine builds the post-process command only when the answer is not 0 |
| `+0x09` | `u8[7]` | pad009 | written and read by no function; nothing fixes its width |

The render parameter block's switch fields (the block is `0x4A8` bytes; the rest is on
[Graphics settings](../Engine-Core/graphics-settings.md)):

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0A0` | `u8` |  | the pass is on (constructor value 1) |
| `+0x0A1` | `u8` |  | the pending value of a delayed change |
| `+0x1F0` | `i32` |  | frames left before the pending value is applied |

The three map headers and the custom glare fields of the library's global block, `0xD40` bytes at `[0x02EA0B70]`, as its
constructor `0x006FF5D0` sets them up:

| Offset | Type | Name | Meaning |
|---|---|---|---|
| `+0x0A8` | `u8[16]` |  | map header, built by `0x00714800` |
| `+0x0B8` | `u8[16]` |  | map header, built by `0x007147A0` |
| `+0x0C8` | `u8[16]` |  | map header, built by `0x00714740` |
| `+0xC78` | `u8[72]` |  | the custom glare fields, zeroed by the constructor (`0x006FF7DE`-`0x006FF816`) |

The licence text at `0x00D86C00`, as shipped:

```python
FeatureId = YEBIS_D3D11, BeginYear = 0, BeginMonth = 0, BeginDay = 0, EndYear = 0, EndMonth = 0,
EndDay = 0, MacAddress = 00-00-00-00-00-00, License = 5F7EAB4F21F6A264...
```

</details>

## Shipped data

<details>
<summary>Show the shipped data</summary>

| Fact | Value |
|---|---|
| span | `0x006DA880` to `0x007911DF` |
| member lists | [`yebis-ppfx-post-effects-members.tsv`](yebis-ppfx-post-effects-members.tsv), 1,599 functions; [`yebis-ppfx-post-effects-unlisted-bodies.tsv`](yebis-ppfx-post-effects-unlisted-bodies.tsv), 732 bodies in the span that the function list does not hold |
| source paths | 25 distinct, 299 copies, 363 loading sites; most sites: `GPUDepthOfField.cpp` 75, `GPUPostEffect.cpp` 48, `GPURenderGlare.cpp` 39, `TFXString.cpp` 30 |
| absolute header path | 12 copies, 6 of them loaded, 20 sites |
| diagnostic log | 801 call sites, 422 distinct literal strings; listed in [`yebis-ppfx-post-effects-diagnostic-strings.tsv`](yebis-ppfx-post-effects-diagnostic-strings.tsv) |
| licence dates | all six 0 |
| calls into the span from outside | the integration functions at `0x006CBD20` to `0x006CC2F0`, static initialisers, exit and unwind code, and seven PhyreEngine calls to `0x0071F970`, a formatted-scan body (`__stdio_common_vsscanf`) the linker placed inside the span |

### Columns of yebis-ppfx-post-effects-members.tsv

One row per function, 1,599 rows in address order.

| Column | Holds |
|---|---|
| `entry` | the function's entry address, from `0x006DA880` to `0x00791140`, all inside the span |

### Columns of yebis-ppfx-post-effects-unlisted-bodies.tsv

One row per body, 732 rows, each inside the span between two functions of
[`yebis-ppfx-post-effects-members.tsv`](yebis-ppfx-post-effects-members.tsv).

| Column | Holds |
|---|---|
| `member_below` | the nearest function of the member list below the body (183 distinct values) |
| `member_above` | the nearest function of the member list above the body (183 distinct values) |
| `refs` | how many places in the image name the body's start address: a call, jump or RIP-relative operand, a call or jump byte sequence in the code that targets it, an 8-byte relocated pointer, or a 4-byte image offset in a data section (the unwind table `.pdata` is not counted); 0 on 618 rows, 1 on 112, 2 on 2 |

### Columns of yebis-ppfx-post-effects-diagnostic-strings.tsv

| Column | Holds |
|---|---|
| `format_string` | the literal as the image holds it, with a backslash written `\\`, a line feed `\n` and a tab `\t`; 422 rows, one per distinct string |
| `call_sites` | the calls to `0x006DF480` that the string reaches as the format: the `lea rcx` that loads it is followed forward through branches to the call, so a call shared by several branches counts once for each string. The column sums to 835 over 798 calls |
| `owner_functions` | the start addresses of the functions that hold the string's call sites, in address order and separated by spaces; one function on 383 of the 422 rows, up to 44 on one row. 160 functions occur, all inside the span; `0x006FF900` is the one owner of 73 strings |

</details>

## Operations

| Address | Entry point | Name from its own diagnostics |
|---|---|---|
| `0x006DA880` | allocate through the installed allocator, count it in `0x02EA0B3C` | |
| `0x006DA8A0` | free, uncount | |
| `0x006DA8F0` | install an allocator; refused while `0x02EA0B3C` is not 0: then it prints the ERROR line "SetMemoryAllocator(): Call when any pfx interface is not instantiated yet." while `0x01F3BA80` and `0x01F3BA90` are both non-zero and returns `0x80004005` (`0x006DA8FB`, `0x006DA91B`-`0x006DA92C`); otherwise it stores its argument at `0x01F3BA68`, or the built-in allocator `0x01F3BA78` for a null argument, and returns 0 (`0x006DA936`-`0x006DA94B`) | `SetMemoryAllocator()` |
| `0x006DAA50` | set the licence text | |
| `0x006DA990` | create the context: `0x18` bytes from `0x006DA880` through the installed allocator `[0x01F3BA68]`, tagged `..\src\ppfx.cpp`, line 702 and "IPfxContext::Instantiate()" (`0x006DA9C4`); a block it gets is built by `0x006E0390` (vtable `0x00D8FA10`, 1 at `+0x08`, zero at `+0x10`) and given the vtable `0x00D8F918` (`0x006DA9D9`-`0x006DA9E5`); a failed allocation returns null (`0x006DA9ED`) | `IPfxContext::Instantiate()` |
| `0x006DAA70` | initialise: licence, global block, post-effect | `IPfxBaseContext::Initialize()` |
| `0x006DE780` | shut down: uninitialise, clear the block's maps, clear `0x02EA0B70`. It sets the vtable `0x00D8F8E8` (`0x006DE7AD`); with `[0x02EA0B70]` null it goes straight to the closing banner (`0x006DE7E9`). Otherwise it releases `0x02EA0B78` and `0x02EA0B80`, each when it is not null, through their slot `+0x08` and clears them (`0x006DE7F2`-`0x006DE81F`), runs `0x00705520(block, 0)`, `CPostEffect::Uninitialize` (`0x006DE82F`), and on a negative result prints an ERROR line with the code and its text from `0x0071B3C0` while `0x01F3BA80` and `0x01F3BA90` are both non-zero (`0x006DE83B`-`0x006DE873`). Then `0x006FF840` clears the block's maps (`0x006DE8C2`), `0x006DA8A0` frees the block through `[0x01F3BA68]` (`0x006DE8CE`), `0x02EA0B70` is cleared (`0x006DE8D4`) and the object's `+0x10` is zeroed (`0x006E0370`, `0x006DE8E4`). It ends by a tail jump to `0x006E03C0`, which stores the vtable `0x00D8F9E8` (`0x006DE939`). The opening banner, the success line and the closing banner print only while `0x01F3BA80` and `0x02EA0B40` are non-zero, and the closing banner is skipped after a failed Uninitialize (`0x006DE8E9`) | `IPfxBaseContext::~IPfxBaseContext()` |
| `0x006FF900` | build the effect chain on the GPU device | `CPostEffect::Initialize()` |
| `0x00707560` | glare parameters: refuses a fifth argument (GlareRemapFactor) of 0 or below with the ERROR line "GlareRemapFactor must be greater than 0.0." and returns `0x80004005` (`0x0070756D`, `0x007075A1`); otherwise it stores the mode at `+0xC6C` (`0x007075C4`), the two values at `+0x6E4` and `+0x6E0` (`0x007075CB`, `0x007075D3`) and the factor at `+0xC70` when it is above 0.001, or 0.001 otherwise (`0x007075AB`, `0x007075DB`, `0x007075E1`), and returns 0 (`0x007075E7`) | `CPostEffect::SetGlareParameters()` |
| `0x0070B4B0` | vignette, mode 1: clears the byte `+0x3B8` of the object `+0x118` when that object is set (`0x0070B4B0`-`0x0070B4BC`); a first float of 0 stores mode 0 at `+0x764` and neither float (`0x0070B4C6`-`0x0070B4D7`); any other value stores both floats at `+0x768` and `+0x76C` and mode 1; it returns 0 either way | |
| `0x0070B500` | vignette by optics: stores mode 0, clears the byte `+0x3B8` of the object `+0x118` with no pointer test (`0x0070B504`-`0x0070B51B`) and stores its five floats and two bytes at `+0x770`-`+0x785`. It returns 0 with mode 0 when the first float is 0 or below and the optics values are unusable: the second float 0 or below, the second stack float 0, or the third float and the first stack float both 0 (`0x0070B50E`-`0x0070B549`, `0x0070B591`-`0x0070B595`). Otherwise, while the byte `+0x132` is 0, it returns 1 with mode 0, after the WARNING line "CPostEffect::SetVignetteByOptics(): Initialize() with PFXINIT_OPTICALVIGNETTING flag for optical vignetting." (line `0x298E`) when the levels `0x01F3BA80` and `0x01F3BA8C` are both at least 1 and the optics values are usable or the first float is above 0 (`0x0070B597`-`0x0070B5D8`); with `+0x132` set it stores its fifth stack argument, a byte, at `+0x3B8` of the object `+0x118`, when that is set, and mode 2, and returns 0 (`0x0070B5E2`-`0x0070B603`) | `CPostEffect::SetVignetteByOptics()` |
| `0x0070B610` | vignette by optics image circle: stores mode 0, clears the byte `+0x3B8` of the object `+0x118` without testing the pointer (`0x0070B630`-`0x0070B63A`), stores its third stack argument, a byte, at `+0x785` (`0x0070B646`) and its five floats. With the first and the second float both 0 or below it returns 0 with mode 0 (`0x0070B62D`, `0x0070B65C`-`0x0070B67E`). Otherwise, while the byte `+0x132` is 0, it returns 1, after the same WARNING text under its own name (line `0x29CE`) when the levels `0x01F3BA80` and `0x01F3BA8C` are both at least 1 and, besides, the second float is not 0 or below, or the first is above 0 (`0x0070B680`-`0x0070B6C1`); with `+0x132` set it stores its fourth stack argument, a byte, at `+0x3B8` of the object, when that is set, and mode 3, and returns 0 (`0x0070B6CB`-`0x0070B6EC`) | `CPostEffect::SetVignetteByOpticsImageCircle()` |
| `0x0070B700` | vignette, mode 4: stores its second stack argument, a byte, at `+0x3B8` of the object `+0x118` when that object is set (`0x0070B700`-`0x0070B711`). When its first float is 0 or below and its third is below 0 it stores mode 0 and nothing else (`0x0070B71A`-`0x0070B72E`); otherwise it stores its third stack argument, a byte, at `+0x79C`, the four floats and mode 4 (`0x0070B731`-`0x0070B764`). It returns 0 either way | |
| `0x0070B990` | end the scene: calls `0x006FB810(its own first three arguments, unchanged)` (`0x0070B996`) and returns 0, or the negative result it gave, after the ERROR line "CPostEffect::EndPostEffectScene(): EndPostEffectScene_Process() failed (0x%x: %s)." (line `0x5D29`, the result and its name from `0x0071B3C0(result)`) when the levels `0x01F3BA80` and `0x01F3BA90` are both at least 1 (`0x0070B99D`-`0x0070B9E4`) | `CPostEffect::EndPostEffectScene()` |
| `0x0070BA00` | run the effects on a frame: refused with `0x80004005` while the byte `+0x00` is set ("Cannot be called while BeginPostEffectScene() and EndPostEffectScene()", `0x0070BA0A`, `0x0070BA43`), and while the byte `+0x147` is set with no output target at `+0x60` ("At least SetEffectSource() must be called", `0x0070BA53`-`0x0070BA92`); otherwise it calls `BeginPostEffectScene` (`0x0070B780`, `0x0070BAC2`) with 0, 0, the float `0xFF7FFFFF`, 0 and -1, then `EndPostEffectScene` (`0x0070B990`, `0x0070BACF`) with its own second argument and 0, and returns End's result when it is negative, else 0 (`0x0070BAD9`-`0x0070BADE`). Each refusal prints its ERROR line only when the levels `0x01F3BA80` and `0x01F3BA90` are both at least 1 (`0x0070BA14`-`0x0070BA3E`, `0x0070BA63`-`0x0070BA8D`) | `CPostEffect::ApplyEffects()` |
| `0x006DF480` | write a diagnostic line | |

## State

<details>
<summary>Show the state it keeps</summary>

| Address | Holds |
|---|---|
| `0x02D38540` | the game's integration object; byte `+8` is the ready flag |
| `0x02E5BDE0` | the game's allocator object |
| `0x01F3BA68` | the allocator the library uses |
| `0x02EA0B3C` | live allocations made through `0x006DA880` |
| `0x02EA0B58` | the licence text |
| `0x02EA0B90` | the licence result |
| `0x02EA0B70` | the global block; only code inside the library reads it |
| `0x02EA0B78`, `0x02EA0B80` | two render-to-texture objects `0x006DAA70` creates (`0x006DADF8`, `0x006DAE35`), the second only when the global block's `+0x148` is not null (`0x006DAE2B`). `0x006DAA70` first releases the ones already there (`0x006DAB44`-`0x006DAB6F`); `0x006DE780`, `IPfxBaseContext::Uninitialize()` `0x006DAFB0` and `IPfxBaseContext::UninitializeDeviceResources()` `0x006DB1B0` release them too |

### The depth of field's sample count

`0x006EF480(n, out, scale)` called with a null `out` returns `3 x n x (n + 1) + 1` at once¹. The static initialiser `0x00168EE0` calls it with 5, a null `out` and 1.0, and keeps the
result.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006EF48E`-`0x006EF4B3` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EA4024` | `i32` | 0 (zero-filled tail) | 91, the count `0x006EF480(5, 0, 1.0)` returns; both readers take `trunc(sqrtf(count x 4 / π))` from it (`0x00DABDDC`, 1.27324), which is 10 | `0x00168EE0` (`0x00168EF6`) | `CDepthOfField::CreateDeviceResources` `0x0076F400` (`0x0077075B`); `CDepthOfField::CreateScatterBokehTexture` `0x0077A8C0` (`0x0077AA08`) |

No other instruction reaches `0x02EA4024`: no other RIP-relative, image-base-relative or 32-bit offset reference names
it. The addresses taken near it are two one-time initialisation guards, `0x02EA4020`¹ and `0x02EA4008`², and a loop bound, `0x02EA4010`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00763890` |
| ² | `0x00764240` |
| ³ | `0x00764240` |

</details>

### The library's other statics

Every other written static of the library is a row of
[yebis-ppfx-post-effects-state.tsv](yebis-ppfx-post-effects-state.tsv), with its type, start value, meaning and
every writing and reading instruction. The sections below explain each group; the table names the rows.

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| each row of [yebis-ppfx-post-effects-state.tsv](yebis-ppfx-post-effects-state.tsv): 211 statics from `0x01F3C500` to `0x02EA40BC` | per row | per row: the image value for the `01F3xxxx` rows, 0 (zero-filled tail of `.data`) for the rest | per row, by group below | per row (`set_by`) | per row (`read_by`); `-` for the 8 statics that no code reads |

### Render-target bindings

`CRenderTexture` (vtable `0x00D9C040`) keeps the device's eight colour targets in two parallel arrays: the render
texture bound to slot *n* at `0x02EA18C0` + 8*n* and the surface of it in use at `0x01F3CB18` + 4*n*. The binder
`0x007224C0` stores both¹; a caller passing surface -1 gets the stored one². Every
loop over the slots stops at 8.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007225A9`, `0x007225B1` |
| ² | `0x0071FD78` |

</details>

The binder takes the texture, the slot, a flag word, a byte, the surface index and one more value. The surface pointer
is the entry for that index in the list at the texture's `+0xD0 + 8 × [+0xA0]`¹. It first
calls `0x007226E0(slot, flag word, flag word, 0, 1.0, 0, &local)`, unless bit `0x2` of the flag word is set while the
tiling flag `0x02EA18B1` is 0, and returns a negative answer of that call at once².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007224D0`-`0x00722500` |
| ² | `0x00722504`-`0x0072253B` |

</details>

Then it binds the surface through slot `+0x30` of the device at the texture's `+0x28`, passing the slot, the surface
pointer and its last argument; it returns a negative answer of that call and otherwise stores the two array entries¹. It calls `BeginTiling`, `0x00722A40(8, 0, 1.0, 0)`², unless bit `0x4` of the flag
word or bit `0x80000000` of the texture's `+0x38` is set, or the texture's second list, at `+0xE0 + 8 × [+0xA0]`,
holds null for that surface³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072257F`-`0x007225B1` |
| ² | `0x007225E9` |
| ³ | `0x007225B9`-`0x007225DC` |

</details>

Last, when the byte argument is set, the binder hands slot `+0x78` of the device a block of four dwords and two floats
taken from the texture: `([+0x64] >> s) + [+0x9C]`, `([+0x68] >> s) + [+0x9C]`, `[+0x5C] >> s` and `[+0x60] >> s`,
with `s` the surface index, then the texture's floats `+0x6C` and `+0x70`¹. It returns a
negative answer of that call, and 0 in every other case².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072261D`-`0x0072266A` |
| ² | `0x0072266D`-`0x00722671` |

</details>

That last call is made only when one of three things holds, every offset here being the texture's: `+0x9C` is not 0;
the surface's recorded size, the dwords `+0x08` and `+0x0C` of its `0x18`-byte entry in the list at `+0x80`, differs
from `[+0x5C] >> s` and `[+0x60] >> s`; or the floats `+0x6C` and `+0x70` are not 0 and 1.0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00722541`-`0x0072257C`, `0x007225EE`-`0x0072261B` |

</details>

- `0x02EA1914` counts the render textures attached to the current device. Slots 0¹ and 5²
  add 1 when a texture attaches to a new device; slot 1³ subtracts 1 when it detaches. An attach at 0
  stores the device in `0x02EA1918` and clears both arrays; a detach back to 0 clears `0x02EA1918` and both arrays. No
  instruction reads `0x02EA1918`.
- Slot 0⁴ answers 1 at once when bit `0x80000000` of the texture's dword `+0x38` is set
 ⁵. Otherwise it calls `0x007273E0(its own two arguments)` and returns a negative answer as it is
 ⁶.
- Slot 0 counts the attach in `0x02EA1914` when its second argument, the device, is not null and the texture's `+0x28`
  after that call differs from the value read before it; with the count at 0 it first stores the device in `0x02EA1918`
  and zeroes the four qwords from `0x01F3CB18` and the nine from `0x02EA18C0`⁷.
- Slot 0 then calls `0x00720320(texture)` when the texture's `+0x28` and the dword `+0x44` are both set and `+0xA8` or
  `+0xB8` is 0, and returns its answer when negative; in every other case it returns 0⁸.
- `CRenderTexture::BeginTiling`⁹ counts the bound targets into `0x02EA190C` and keeps its first, third and
  fourth arguments and the 16 bytes at its second in `0x02EA1908`, `0x01F3CB38`, `0x02EA1910` and `0x02EA1938`. No
  instruction reads those five. `EndTiling`¹⁰ clears both arrays and `0x02EA1908`.
- `0x02EA18B1` is 1 while tiling is on: `BeginTiling` returns at once when it is set¹¹ and sets it
 ¹²; `EndTiling` tests it¹³ and clears it (`0x00722E21`, `r8d` cleared at `0x00722CD5`).
- `BeginTemporaryFilter` `0x006F2560`¹⁴ and `EndPostEffectScene_PreProcess` `0x006F8740` (`0x006F8D78`, its copy to
  `CPostEffect` `+0xCE2`) read the flag, and so do `0x00721B10`, `0x00722110`, `0x007224C0`, `0x007226E0`, `0x00722800`, `0x00722900`
  and `0x00722E80`.
- `BeginTiling` is called only inside the library, by `0x007224C0`¹⁵ and `0x00722E80`¹⁶. The
  game's calls at `0x005FED6F`¹⁷ and `0x0060F9A0`¹⁸ go to the per-draw block builder `0x00602A40`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007214A0` |
| ² | `0x007215C0` |
| ³ | `0x00721B10` |
| ⁴ | `0x007214A0` |
| ⁵ | `0x007214AF`-`0x007214C2` |
| ⁶ | `0x007214D7`-`0x007214DE` |
| ⁷ | `0x007214B9`, `0x007214EB`-`0x00721564` |
| ⁸ | `0x0072156A`-`0x00721598` |
| ⁹ | `0x00722A40` |
| ¹⁰ | `0x00722C80` |
| ¹¹ | `0x00722A44` |
| ¹² | `0x00722C30` |
| ¹³ | `0x00722C84` |
| ¹⁴ | `0x006F25EB` |
| ¹⁵ | `0x007225E9` |
| ¹⁶ | `0x0072311A` |
| ¹⁷ | `0x005FECF0` |
| ¹⁸ | `0x0060F830` |

</details>

### Device and resource registry

- `0x02EA1948` is the current `IGPUDevice` (vtable `0x00D9EA30`): `IGPUDevice::InitializeDevice`¹ stores
  it and `~IGPUDevice`² clears it. The texture creators `0x007875F0` and `0x00787A90` use it when their
  caller passes no device.
- `0x02EA1960` is a 0x28-byte device description. `InitializeDevice` copies it from its argument or clears it; slot 5
 ³ copies it when an argument is given and otherwise leaves it⁴.
- Slot 5 then calls `0x00724830(device)`⁵. When the argument's `+0x18` is set and differs from the device's
  `+0x30`, it calls slot `+0x10` of the old one, if any, and stores 0 there⁶, then stores the new one
  there and calls its slot `+0x08`⁷. It ends with `InitializeDeviceBuffers`, `0x00723440(device)`
 ⁸, and returns that answer when it is negative, else 0⁹.
- `0x00724830` calls slot `+0x08` of each pointer that is set among the eight from the device's `+0x8F0` and those at
  `+0x930`, `+0x9B8`, `+0x9E0` and `+0x9E8`, stores 0 in each of these, and returns 0¹⁰.
- `InitializeDeviceBuffers`¹¹ replaces a 0 width¹² or height¹³
  with the one the device reports through its slot `+0x80`¹⁴, and takes a reference to the back buffer at
  `+0x20`¹⁵ when one is given.
- `0x02EA1998` and `0x02EA19A8` are the resource registry of `GPUResourceManage.cpp`: the device of the first
  registration (`0x00727460`, through `0x00727800`) and a 0x18-byte list of the registered resources.
- `0x00727800` stores its argument at `0x02EA1998`¹⁶, sets the count `0x02EA19A0` to 0¹⁷ and stores at
  `0x02EA19A8` the list with its three qwords at 0, or 0 when the allocation
  `0x006DA880([0x01F3BA68], 0x18, 0x00D9ECE8, 0x12A, 0)` answers null¹⁸; it returns 0 either way.
- The unregistration `0x007276F0` does nothing and returns 0 for a resource whose `+0x28` is 0¹⁹.
  Otherwise it takes 1 from the count `0x02EA19A0`²⁰ and looks the resource up in the list
 ²¹. Found, it closes the gap with `memmove` (the import slot `0x008C2A40`) and takes 8 from the
  list's end pointer `+0x08`²².
- Not found, it builds the text `WORN: "<name>" is not registered.` from the name at the resource's `+0x18` with
  `0x007195B0(&first, 0x00D9ED98, resource + 0x18)` and `0x00719460(its answer, &second, 0x00D9EE08)`²³
  and calls `0x00715C70(&first)` on the first temporary string²⁴.
- It then logs the text through `0x006DF480` as a PPFX WARNING line, source line `0x1C8`, only when the levels
  `0x01F3BA80` and `0x01F3BA8C` are both at least 1²⁵; logged or not, it goes on and calls
  `0x00715C70(&second)` on the second temporary string²⁶.
- Either way `0x007276F0` then clears the resource's byte `+0x30`²⁷. When the count is 0 or less it frees the
  list and clears both statics and the count through `0x00727870()`²⁸. It returns the count
 ²⁹.
- `CRenderTextureArray::InitializeDevice`³⁰ hands each member's `InitializeDevice`³¹ its
  depth-stencil format through `0x02EA1920` (`0x2D` when the array's `+0x58` is 0) and `0x02EA1924` (the same when its
  flag `0x10000` is set, else 0), and clears both after the call.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00723760` |
| ² | `0x00724500` |
| ³ | `0x00724940` |
| ⁴ | `0x00724955`-`0x00724974` |
| ⁵ | `0x0072497C` |
| ⁶ | `0x007249A5` |
| ⁷ | `0x00724983`-`0x007249B4` |
| ⁸ | `0x007249BA` |
| ⁹ | `0x007249C4`-`0x007249C9` |
| ¹⁰ | `0x00724847`-`0x007248D9` |
| ¹¹ | `0x00723440` |
| ¹² | `0x02EA1960` |
| ¹³ | `0x02EA1964` |
| ¹⁴ | `0x00723473` |
| ¹⁵ | `0x02EA1980` |
| ¹⁶ | `0x00727808` |
| ¹⁷ | `0x00727823` |
| ¹⁸ | `0x00727831`-`0x00727855` |
| ¹⁹ | `0x00727707`-`0x00727710` |
| ²⁰ | `0x00727715` |
| ²¹ | `0x00727729`-`0x00727741` |
| ²² | `0x007277B2`-`0x007277C3` |
| ²³ | `0x00727743`-`0x00727768` |
| ²⁴ | `0x00727773` |
| ²⁵ | `0x00727778`-`0x007277A0` |
| ²⁶ | `0x007277AB` |
| ²⁷ | `0x007277C8` |
| ²⁸ | `0x007277CC`-`0x007277D6` |
| ²⁹ | `0x007277DB` |
| ³⁰ | `0x0075C080` |
| ³¹ | `0x00720320` |

</details>

### Effect-constant staging buffers

The passes stage their shader constants in three static buffers and hand each to their effect's vector-array setter,
slot `+0x98` of `IGPUEffect` (vtable `0x00DAF1B8`, built by `0x00789900`):

| Buffer | Size | Filled by | Handed over by |
|---|---|---|---|
| A, `0x02EA1A50` | `0x100` bytes, up to the next static `0x02EA1B50` | the loops below and direct stores | 25 calls |
| B, `0x02EA1C50` | 16 vectors: `0x0074AB30` and `0x0074B6A6` hand over 16 | the loops below and direct stores | 40 calls |
| `0x02EA1B50` | 3 vectors | `0x00737740`, `0x00737A30` | `0x0073792C`, `0x00737C86` |

`0x00789D50`, the setter, adds 1 to `0x02EA40B8` and the vector count to `0x02EA40BC`, then calls the effect it wraps
(`+0xE0`) at slot `+0x58`. That is `CTinyEffect` `0x0078FCF0`, which copies the smaller of the count and the
parameter's size, in 16-byte vectors, with `memcpy`¹. Nothing reads `0x02EA40B8` or `0x02EA40BC` except
their own adds.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0078FD45` |

</details>

`0x0078FCF0` answers `0x80070057` and copies nothing when its second argument minus 1 is negative or not below the
number of pointers between `+0xD0` and `+0xD8`, or when the dword `+0x20` of the parameter that pointer names is not 2¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0078FCF4`-`0x0078FD27`, `0x0078FD51` |

</details>

Otherwise the copy, a `memcpy` through the import thunk, `0x00861EBA(destination, source, length)`, takes its source
from the function's third argument¹, goes to the address in the parameter's `+0x50`, is
`[0x01F3D9F4] × min(count, s)` bytes long with `s` the parameter's dword `+0x30`, and `0x0078FCF0` answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0078FCF7`, `0x0078FD42` |
| ² | `0x0078FD29`-`0x0078FD4A` |

</details>

`0x00789900`, the constructor, first runs the base constructor `0x00784E80(this)`¹, then stores the vtable
`0x00DAF1B8` at `+0x00`², 0 in the four qwords `+0xC8` to `+0xE0`³ and `0xA` in the
dword `+0x10`⁴, and returns the object. The getter `0x0072F920` returns the address of buffer A, `0x02EA1A50`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00789909` |
| ² | `0x00789915` |
| ³ | `0x0078991A`-`0x0078992F` |
| ⁴ | `0x00789939` |

</details>

Every call is a row of
[yebis-ppfx-post-effects-constant-uploads.tsv](yebis-ppfx-post-effects-constant-uploads.tsv) with its vector count. A
staged vector is read when a call's count reaches it; the state table lists those calls in each vector's `read_by`.
The loops that write the buffers through a pointer:

| Buffer | Function | Loop stores |
|---|---|---|
| A | `0x00735240`, `0x00735530`, `0x00735720`, `0x00735B70`, `0x007364D0`, `0x00737740`, `0x00737A30`, `0x00737D70` | copy the pass's vectors from its argument, then zero the rest of the count (`0x007353B8`, `0x00735400`, `0x00735440`; `0x00735608`, `0x00735640`; `0x00735A18`, `0x00735A63`, `0x00735AB0`; `0x00735CD9`, `0x00735D20`, `0x00735D60`; `0x007365D8`, `0x00736610`; `0x00737820`, `0x00737848`, `0x00737877`; `0x00737B90`, `0x00737BB9`, `0x00737BE7`; `0x00737F4C`, `0x00737F83`, `0x00737FC0`) |
| A | `0x0073AC70`, `0x0073B5A0` | copy the caller's weights into *n* taps, or 1/*n* when none are given, then add them into tap *n* (`0x0073ADD0`-`0x0073AF73`; `0x0073B670`-`0x0073B752`) |
| A | `0x00735E40` | packs its floats, zero-filled (`0x00736343`, `0x00736365`) |
| A | `0x00774260` | `0x00774A6C`-`0x00774AC4` |
| B | `0x00735E40` | copies up to 8 vectors and zeroes the rest (`0x00735FE8`, `0x00736017`), then the later vectors less the first, filled up with minus the first (`0x007360CE`-`0x007362E7`) |
| B | `0x00734EB0` | copies the first vectors (`0x00734F30`-`0x00734F41`), then stores the later ones less the first (`0x00734FF0`-`0x007351B2`); zeros fill each part (`0x00734F50`-`0x00734F8F`, `0x007351C1`-`0x007351FF`) |
| B | `0x00774260`, `0x00777590`, `0x007788A0` | through `0x0072F910`, which returns `0x02EA1C50` (`0x00774AD6`-`0x00774B5E`; `0x00777AE4`-`0x00777CFD`; `0x00778D31`-`0x00778D40`) |

`0x00735E40` draws with a count of 1 to 32 vectors and one float per vector; any other count answers `0x80004001`¹. With a count of 20 or less, or when the dword at `+0xFC + (count * 0x16 + variant) * 4` is
not 0, it repeats each float into the four floats of a local vector² and hands everything to
`0x00735720`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00735E9D`-`0x00735EA4` |
| ² | `0x00736420`-`0x0073643C` |
| ³ | `0x007364B1` |

</details>

Otherwise it looks for a technique in the dword table at `+0xBFC`, indexed by `k * 0x16 + variant`, starting at k =
count: upward to 32 when `0x007233F0` on the object `+0x28` answers true¹, downward to 1 when it
answers false². The first entry that is not 0 is set through slot `+0xD0`³. Variant
`0x15` skips every entry, and a search that finds no entry answers `0x80004001`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00735EE8`-`0x00735F08` |
| ² | `0x00735F53`-`0x00735F72` |
| ³ | `0x00735F85` |
| ⁴ | `0x00735F0A` |

</details>

The first part is the first `min(count, 8)` vectors, copied to `0x02EA1C50`, with zeros after them up to `min(k, 8)`,
and uploaded with that count under the handle `+0xFC`¹. The second part reuses `0x02EA1C50`:
vectors 8 onward, each less vector 0², with minus vector 0 after them up to `k - 8`³, uploaded with the count `max(k - 8, 0)` under the handle `+0x100`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00735F8B`-`0x00736031` |
| ² | `0x00736090`-`0x0073623C` |
| ³ | `0x0073624A`-`0x007362F3` |
| ⁴ | `0x00736308` |

</details>

The floats are copied to `0x02EA1A50`, with zeros after them up to k, and uploaded as `(k + 3) / 4` vectors under the
handle `+0x108`¹. An optional texture, the stack pointer argument, is bound through slot
`+0xB8` under the handle `+0x40`². The draw is `0x00732D80` with the function's three float
arguments, five stack floats and its last stack dword³, and its answer is returned.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00736340`-`0x00736383` |
| ² | `0x00736389`-`0x0073639C` |
| ³ | `0x007363FF` |

</details>

`0x00734EB0` uploads one vector list in two parts. It takes a count, the vectors, a second count (0 stands for the
first, `0x00734ED9`-`0x00734EE4`) and a limit. The first part is `min(count, limit)` vectors copied to `0x02EA1C50` as they
are, or as many zeros when no vectors are given, with zeros after them up to `min(second count, limit)`; that many
vectors are uploaded through slot `+0x98` of the effect `+0x38` under the handle `+0xFC`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00734F14`-`0x00734FA5` |

</details>

The second part starts at `0x02EA1C50` again: the `max(count - limit, 0)` vectors from vector [limit] on, each stored
less vector [0] of the list, float by float¹, or as many zeros when no vectors are given², with zeros after them up to `max(second count - limit, 0)`. That many vectors are uploaded
under the handle `+0x100` by a jump to the same slot, whose answer is thus the function's (`+0x98` again;
`0x007351D2`-`0x00735231`). A second count not above the limit makes that an upload of 0 vectors.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00734FAE`-`0x007351B2` |
| ² | `0x007351B6`-`0x007351D0` |

</details>

`0x0073AC70` is a weighted draw of 1 to 8 source textures; any other count answers `0x80004001`¹. Its technique is a dword of a table in the object, at index `count × 0x16 + v`, with `v` its fifteenth
argument²: the table `+0x1B348`, or `+0x1B608` when a remap pair, its twelfth argument, is
given whose first float is not 0; an entry of 0 falls back to the tables `+0x1ADC8` and `+0x1B088`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073ACA2`-`0x0073ACA8`, `0x0073B13B` |
| ² | `0x0073ACEA`-`0x0073ACF9` |
| ³ | `0x0073ACD6`-`0x0073AD27` |

</details>

It sets the technique through slot `+0xD0` of the effect `+0x38`¹ and hands the textures to slot `+0xB0`
under the handle `+0x150`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073AD39` |
| ² | `0x0073AD57` |

</details>

The weights go to `0x02EA1A50`: the caller's vectors, its thirteenth argument, when given, else `1.0 / count` in all
four floats of each tap¹. Vector [count] is their sum, float by float²,
and count + 1 vectors are uploaded through slot `+0x98` under the handle `+0x108`³. An extra texture, when
given, is bound through slot `+0xB8` under the handle `+0x40`⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073AD74`-`0x0073ADDB` |
| ² | `0x0073ADE9`-`0x0073AF7C` |
| ³ | `0x0073AF92` |
| ⁴ | `0x0073AFA8`-`0x0073AFB7` |

</details>

Its sixth to ninth arguments are a rectangle `x0`, `y0`, `x1`, `y1`. `0x02EA1C50` takes `(x1 - x0) × 0.5`,
`-(y1 - y0) × 0.5`, `x0 + (x1 - x0) × 0.5` and `y0 + (y1 - y0) × 0.5`¹. With a remap pair
`p`, `q` whose `p` is not 0 a second vector follows: `u = p / 0.99609375`, `v = q - 0.00390625`, `1.0 / u` and
`-(v / u)`². One vector, or two in that case, is uploaded through slot `+0x98` under the handle
`+0x118`³; with no pair or `p` = 0 there is no second vector.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073AFBD`-`0x0073B028` |
| ² | `0x0073B030`-`0x0073B07A` |
| ³ | `0x0073B093`-`0x0073B0A1` |

</details>

`0x0073AC70` then sets the 16 bytes at `0x00DA5E90` (the floats 1.0, 1000.0, 0, 0) under the handle `+0xDC` through slot
`+0x88`¹ and ends in
`0x00732D80(object, its first three floats, its fifth argument, -1.0, 1.0, 1.0, -1.0, its last argument)`, whose answer
it returns².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073B0C5` |
| ² | `0x0073B10C` |

</details>

`0x0073B5A0` is the same weighted draw of 1 to 8 taps with the rectangle handed on to the draw; any other count answers
`0x80004001`¹. It binds no list of textures: the count is that of the weight
vectors. It asks `0x0075B260(this, count, byte, w > 0, 1, 1, dword)` for the technique, the byte and the dword being
arguments of its own and `w` its stack float, and sets it through slot `+0xD0`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073B5D5`-`0x0073B5DB`, `0x0073BB1D` |
| ² | `0x0073B5E1`-`0x0073B641` |

</details>

It stages the weights and their sum in `0x02EA1A50` as `0x0073AC70` does and uploads count + 1 vectors through slot
`+0x98` under the handle `+0x108`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073B659`-`0x0073B8BE` |

</details>

It then uploads five vectors from `0x02EA1C50` through slot `+0x98` under the handle `+0x10C`¹.
Vector 0 is the 16 bytes `a` its first pointer argument names; vector 1 is `p0 × a0`, `p1 × a1`, `p0 × a2`,
`p1 × a3` for the pair `p` its second pointer names. Vector 2 is `p0`, `p1`, a stack float and `w`; vector 3 is two
more stack floats and two zeros. Vector 4 is `2.0 / (x1 - x0)`, `2.0 / (y1 - y0)`, `-1.0 - x0 × 2.0 / (x1 - x0)` and
`-1.0 - y0 × 2.0 / (y1 - y0)`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073B8C4`-`0x0073BA2B` |

</details>

An optional texture object has its slot `+0x70` called and the dword answered kept, its slot `+0x68` called with 4,
and is bound through slot `+0xB8` under the handle `+0x40`; a second optional texture is bound under `+0x44`¹. The draw is
`0x00732D80(object, the first three floats, the fifth argument, x0, y0, x1, y1, the last argument)`²;
afterwards slot `+0x68` of the first texture is called with the kept dword³, and the draw's
answer is returned.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0073BA3C`-`0x0073BA86` |
| ² | `0x0073BACF` |
| ³ | `0x0073BAF8`-`0x0073BB05` |

</details>

### Columns of yebis-ppfx-post-effects-constant-uploads.tsv

| Column | Holds |
|---|---|
| `count_set_at` | the address of the instruction that writes the vector count into `r9d`, the setter's fourth argument, before the call at `site`: a `mov` on 59 of the 67 rows, `lea` on 5, and `add`, `cmovl` and `sar` on one each. It lies in the same function, 4 to 336 bytes before the call |

### Lookup tables built on first call

Four converters fill a small `i32` table the first time they run, set a flag and return the entry their argument
indexes:

| Function | Table | Flag | Entries | Called at |
|---|---|---|---|---|
| `0x00714040` | `0x02EA1498` | `0x02EA14BC` | 0, 1, 10, 2, 4, 6, 8, 14, 1 | `0x0071410B` (`0x007140C0`, the HDR encoding code), `0x006F27BF`, `0x006FABC5`, `0x0070C76A` |
| `0x00713DF0` | `0x02EA14C0` | `0x02EA14E0` | 0, 1, 2, 3, 4, 5, 5, 5 | `0x00702779` (`CPostEffect::Initialize`) |
| `0x00713EB0` | `0x02EA14E8` | `0x02EA14FC` | 0, 0, 2, 6, 6 | `0x00702770` (`0x006FF900`), `0x00711393`, `0x00711431` |
| `0x00713F60` | `0x02EA1550` | `0x02EA1588` | 0 to 13 | `0x006FAE5B` (`0x006F9030`), `0x0070768D` (`0x00707670`) |

`0x00713EB0` is `GetEffectDofEdgeQualityTypeFromEdgeQualityType`: above 4 it logs "Unsupported EPFX_DOFEDGEQUALITY"¹, and -1 returns `0x10000000`. `0x00713F60` returns -1 for -1.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00D90AE0` |

</details>

Four more first-call tables fill with an 8-byte store of -1 and then their values, under a byte flag:

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EA1500` | `i32` | 0 (zero-filled tail) | entry 0 of a two-entry table; the leaf `0x00708350` fills it with 0 | `0x006FF900` (`0x007051CC`, 8 bytes over entries 0 and 1; `0x007051D7`); `0x00708350` (`0x0070835A`, 8 bytes; `0x00708365`) | `0x00708350` (`0x0070838B`, for a second argument of 0) |
| `0x02EA1504` | `i32` | 0 (zero-filled tail) | entry 1; `0x00708350` fills it with 1 | `0x006FF900` (`0x007051CC`; `0x007051DE`); `0x00708350` (`0x0070835A`; `0x0070836B`) | `0x00708350` (`0x0070838B`, for a second argument of 1) |
| `0x02EA1508` | `u8` | 0 (zero-filled tail) | 1 once that table is filled | `0x006FF900` (`0x007051C5`); `0x00708350` (`0x00708375`) | `0x006FF900` (`0x007051BC`); `0x00708350` (`0x00708352`) |
| `0x02EA1510` | `i32` | 0 (zero-filled tail) | entry 0 of a four-entry table, 0, 1, 2, 3 (the 16 bytes of `0x01CEBCE0`), filled by whichever of `0x007091B0` and `0x00713FF0` runs first | `0x007091B0` (`0x007091FA`, 8 bytes, -1; `0x00709210`, 16 bytes over the four entries); `0x00713FF0` (`0x00714001`, `0x00714017`) | `0x007091B0` (`0x00709229`, index the dword `+0x470`, or 3 when its fourth argument is set; `0x007091D6`-`0x007091E5`); `0x00713FF0` (`0x00714030`, index its argument); both sign-extend the index and do not bound it |
| `0x02EA1518` | `i32` | 0 (zero-filled tail) | entry 2 of the same table, 2 | `0x007091B0` (`0x00709205`, 8 bytes over entries 2 and 3; `0x00709210`); `0x00713FF0` (`0x0071400C`, `0x00714017`) | `0x007091B0` (`0x00709229`); `0x00713FF0` (`0x00714030`) |
| `0x02EA1520` | `u8` | 0 (zero-filled tail) | 1 once that table is filled | `0x007091B0` (`0x00709218`); `0x00713FF0` (`0x0071401F`) | `0x007091B0` (`0x007091E9`); `0x00713FF0` (`0x00713FF0`) |
| `0x02EA1528` | `i32` | 0 (zero-filled tail) | entry 0 of a four-entry table, 0 to 3 (`0x01CEBCE0`) | `0x006FC760` (`0x006FCB72`, 8 bytes, -1; `0x006FCB88`, 16 bytes) | `0x006FC760` (`0x006FCBD1`, index the dword `+0x708`, sign-extended, not bounded) |
| `0x02EA1530` | `i32` | 0 (zero-filled tail) | entry 2 of that table, 2 | `0x006FC760` (`0x006FCB7D`, 8 bytes over entries 2 and 3; `0x006FCB88`) | `0x006FC760` (`0x006FCBD1`) |
| `0x02EA1538` | `u8` | 0 (zero-filled tail) | 1 once that table is filled | `0x006FC760` (`0x006FCB90`) | `0x006FC760` (`0x006FCB61`) |
| `0x02EA1540` | `i32` | 0 (zero-filled tail) | entry 0 of a two-entry table, 1 | `0x006F9030` (`0x006FAFE0`, 8 bytes over both entries, -1; `0x006FAFF0`) | `0x006F9030` (`0x006FB01D`, index the dword `+0xC6C`, sign-extended, not bounded) |
| `0x02EA1544` | `i32` | 0 (zero-filled tail) | entry 1, 3 | `0x006F9030` (`0x006FAFE0`; `0x006FAFFD`) | `0x006F9030` (`0x006FB01D`) |
| `0x02EA1548` | `u8` | 0 (zero-filled tail) | 1 once that table is filled | `0x006F9030` (`0x006FAFF6`) | `0x006F9030` (`0x006FAFD7`) |

`0x007091B0` leaves through a jump to `0x00729870(dword +0x44 of its second argument)` when its third argument is set, or
when that dword is `0x14`, `0x28`, `0x2D` or `0x37` (the mask `0x80210000100000`, `0x007091B0`-`0x007091D0`,
`0x00709256`-`0x00709259`). Otherwise it takes the dword `+0x470` of the object, or 3 when its fourth argument is set, as
the index into the four-entry table `0x02EA1510` and returns the entry when that is 0 to 3 and -1 for any other value¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007091D6`-`0x00709255` |

</details>

`0x006FE7F0(object, eight pointers)` gives the effect pass its frame values; each pointer may be null and the function
answers 0. The first receives an HDR code: the dword `+0x584`, put through `0x00714410` while the bytes `+0xD00`,
`+0x48E` and `+0x48B` are all set, and then stepped the same way while the byte `+0xCFF` is set¹. Both steps turn 2, 4, 6, 8 and 10 into the next odd number and 14 into 15, and leave every
other code as it is².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FE80F`, `0x006FE873`-`0x006FE8E2` |
| ² | `0x00714410`-`0x0071444C` |

</details>

The second and third receive the HDR range `+0x734` and the float `+0x738`. While the byte `+0x48F` is set and
`+0xCFF` is clear they are `[+0x734] / [+0x738]` and 1.0, and the code becomes 15 when the high half of the encoding
word `+0x730` is 7 and the byte `+0xD00` is set¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FE949`-`0x006FE979` |

</details>

The fourth receives 1.0 when the dword `+0xC74` is not 0 and the float `+0x6E4` is above 0, unless `+0xC74` is -1 and
the float `+0xC78` is below 0; otherwise 0¹. The fifth, a byte, receives 1 when the exposure
scale `+0x72C` is not 1.0, and the sixth that scale².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FE90F`-`0x006FE945` |
| ² | `0x006FE8E6`-`0x006FE90C`, `0x006FEC5C`, `0x006FEC73` |

</details>

`0x006FE7F0` hands the effect pass two colour matrices through its last two out-parameters¹: the matrix at `+0x7A4` when the byte `+0x924` is set and the one at `+0x7E4` when `+0x925` is set,
otherwise 0². Two statics, each behind a thread-safe static guard³, can stand in for them:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FEC8D`, `0x006FECA4` |
| ² | `0x006FE97D`-`0x006FE999` |
| ³ | `0x02EA15E0`, `0x02EA1630`; `0x008092FC`, `0x0080929C` |

</details>

- It copies the matrix at `+0x92C`, composed with the colour-space conversion when `+0x96C` differs from
  `+0x970`¹. When the copy is not the identity², it is stored at `0x02EA15A0`,
  multiplied by the `+0x7E4` matrix when there is one (the 4×4 product `0x006F1070`), and becomes the second
  out-parameter³.
- The second static, `0x02EA15F0`, would be filled the same way from a matrix built as the identity on the stack
 ⁴. The identity test always passes, so its stores⁵ never run, it
  stays 0, and the first out-parameter is passed on as it was.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006FEA23`-`0x006FEA64` |
| ² | `0x007124B0` |
| ³ | `0x006FEA97`-`0x006FEAD2` |
| ⁴ | `0x006FEB37`-`0x006FEB8A` |
| ⁵ | `0x006FEBA5`-`0x006FEBC4` |

</details>

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x02EA15A0` | `f32[4]` | 0 (zero-filled tail) | row 0 of the colour matrix copy | `0x006FE7F0` (`0x006FEA97`) | `0x006F1070` through the pointer passed at `0x006FEABF`; `0x006FE7F0`'s callers (`0x006F440A`, `0x006F6F3C`, `0x006F73DD`, `0x006FB1F7`) through its last out-parameter (`0x006FECA4`) |
| `0x02EA15B0` | `f32[4]` | 0 (zero-filled tail) | row 1 | `0x006FE7F0` (`0x006FEA9F`) | the same |
| `0x02EA15C0` | `f32[4]` | 0 (zero-filled tail) | row 2 | `0x006FE7F0` (`0x006FEAA7`) | the same |
| `0x02EA15D0` | `f32[4]` | 0 (zero-filled tail) | row 3 | `0x006FE7F0` (`0x006FEAAF`) | the same |
| `0x02EA15F0` | `f32[4]` | 0 (zero-filled tail) | row 0 of the second static, 0 at run time | `0x006FE7F0` (`0x006FEBA5`, never reached) | its address is taken only on the same unreached path (`0x006FEBD3`, `0x006FEBDA`, `0x006FEBE6`) |
| `0x02EA1600` | `f32[4]` | 0 (zero-filled tail) | row 1 of the second static | `0x006FE7F0` (`0x006FEBB1`, never reached) | the same |
| `0x02EA1610` | `f32[4]` | 0 (zero-filled tail) | row 2 of the second static | `0x006FE7F0` (`0x006FEBBD`, never reached) | the same |
| `0x02EA1620` | `f32[4]` | 0 (zero-filled tail) | row 3 of the second static | `0x006FE7F0` (`0x006FEBC4`, never reached) | the same |

Three more words of the library:

| Global | Type | Start | Meaning | Set by | Read by |
|---|---|---|---|---|---|
| `0x01F3CAFC` | `i32` | 1 | a three-way setting: `0x00708350` stores entry `n` of the table `0x02EA1500` for its second argument `n` of 0 or 1 (an unsigned bound, `0x0070837C`-`0x0070838E`), -1 for -1 and 0 for any other value (`0x00708397`-`0x0070839F`); `CPostEffect::Initialize` stores -1. When its second argument is 0, `0x007083B0` answers -1, 0 or 1 for those values and -2 for any other (`0x00708436`-`0x00708467`); otherwise it passes the value to `0x007226A0` (`0x00708415`-`0x00708426`) and answers the same way for that result | `0x006FF900` (`0x007051E5`); `0x00708350` (`0x0070838E`, `0x0070839F`) | `0x007083B0` (`0x007083B4`) |
| `0x01F3CB3C` | `u8` | 1 | while it is set, the render-texture `InitializeDevice` (`0x00720320`) ends by calling `0x00722110(texture, 0, -1)` (`0x00720C26`-`0x00720C38`); `IPfxBaseRenderToTexture::Initialize` and `CPostEffect::Initialize` clear it | `0x006E04F0` (`0x006E06D7`); `0x006FF900` (`0x00700DF8`) | `0x00720320` (`0x00720C26`) |
| `0x02EA16B4` | `i32` | 0 (zero-filled tail) | a call counter of `0x006FF050`, kept while the byte `0x02EA147D` is set (`0x006FF074`): `(count + 1) mod 100`, a signed division (`0x006FF084`-`0x006FF0CA`); at 25, with the log levels `0x01F3BA80` and `0x01F3BA8C` at 1 or more (unsigned compares), it logs from source line `0x6DEB` (`0x006FF0DE`-`0x006FF0FB`) | `0x006FF050` (`0x006FF0CA`) | `0x006FF050` (`0x006FF084`) |
| `0x02EA1970` | `u32` | 0 (zero-filled tail) | the device description's `+0x10`; `InitializeDevice` copies it to the device's `+0x28` (`0x00723901`-`0x0072390A`), and the effect code takes it as an unsigned maximum (`cmova`) | `0x00168C10` (`0x00168C20`, 8 bytes over `+0x10` to `+0x17`); `0x00723760` (`0x007238C4`, 8 bytes, 0; `0x007238ED`, 16 bytes over `+0x10` to `+0x1F` from its argument); `0x00724940` (`0x00724968`, 16 bytes) | `0x00723760` (`0x00723901`); `0x006F4390` (`0x006F4B72`); `0x006F4C40` (`0x006F4CF2`, `0x006F4CF8`, `0x006F5660`); `0x00780260` (`0x00780372`, `0x0078037C`); `0x007809C0` (`0x00780A2E`, `0x00780A34`, `0x00780A9A`, `0x00780AA4`); `0x00784E80` (`0x00784F05`, `0x00784F60`, `0x00784F9C`); `0x007850C0` (`0x007850CC`, `0x00785117`); the code at `0x0070684D`, `0x007068A0` and `0x007068A6` |

### Technique-name suffix tables

`TEXSHADERSET::CreateEffect`¹ looks up its techniques by name. Five helpers keep tables of name
suffixes, filled once while a flag byte (1 in the image) is set; each walk appends every suffix to the base name and
looks the technique up:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072A320` |

</details>

| Flag | Table | Suffixes | Filled by | Walked by |
|---|---|---|---|---|
| `0x01F3CD60` | `0x02EA2250` | 22 tone-map pairs, the first empty: `_REINHARDRGB_RGB` to `_ALPHA_RGB` | `0x0072DAC0`, `0x0072DCF0`, `0x0072DFD0` | the same three (`0x0072DC6D`, `0x0072DEFD`, `0x0072E1DD`) |
| `0x01F3CD61` | `0x02EA2300` | 16 curves: `_LINEAR` to `_ALPHALUM_PREMAP`, entry 10 empty | `0x0072E740` | `0x0072E740` (`0x0072E8AD`) |
| `0x01F3CD62` | `0x02EA2380` | 7 channels: `_RVALUE` to `_ABGR8` | `0x0072E2B0`, `0x0072E3E0` | `0x0072E2B0` (`0x0072E370`), `0x0072E3E0` (`0x0072E500`) |
| `0x01F3CD63` | `0x02EA23B8` | empty, `_USNORM` | `0x0072E5B0`, `0x0072E3E0` | `0x0072E5B0` (`0x0072E690`), `0x0072E3E0` (`0x0072E470`) |
| `0x01F3CD64` | `0x02EA23C8` | 7 steps: `_PreMatrix` to `_Gamma` | `0x0072E940` | `0x0072E940` (`0x0072EA34`) |

No instruction calls `0x0072E3E0` and no table points to it; its only references are its unwind entries
(`.pdata` `0x02FEBC28`, `.rdata` `0x01DCBD28`).

`0x0072A320` answers 0 at once when the effect pointer `+0x00` is already set¹. Otherwise it calls
`0x0078A120` with its second argument, the copy `0x0078A530` returned and the size `0xE8E9C2`², and
frees the copy through `0x0078A960`, a jump to the C runtime's `free`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072A394` |
| ² | `0x0072A3A6`-`0x0072A3D1` |
| ³ | `0x0072A3DB` |

</details>

A negative answer is returned¹ after the log line "CreateEffectFromFile() failed (0x%x: %s)", whose text
comes from `0x0071B3C0`, and a second line with the loader's message when it gave one, both only while `0x01F3BA80` and
`0x01F3BA90` are at least 1². The function answers 0 after the last lookup³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072A45E` |
| ² | `0x0072A3E6`-`0x0072A459` |
| ³ | `0x0072D7DF` |

</details>

Twenty-six numbered families go through `0x0072EB20(set, slots, name, n)`: it drops the name's last character, and for i
from 1 to n formats the rest and i with `%s%d`¹, looks the result up through slot `+0x60` and stores the
handle in the next dword. A handle that is not 0 is then passed to slot `+0xC8`, and a negative answer there puts 0 in
its place². `tech_TransformMadT1_Sn` with n = 8 becomes `tech_TransformMadT1_S1` to `_S8` this
way³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0017D2E0` |
| ² | `0x0072EB5A`-`0x0072EBCB` |
| ³ | `0x0072AA01` |

</details>

Eight loops inside `0x0072A320` do the same inline with a count of 8 or 4, each with the slot `+0xC8` test: three of 8
handles at `+0x1AD48`, `+0x1AD68` and `+0x1AD88`¹, one of 4 from `+0x220E4` for
`tech_ConstantColorO4`'s stem² and four of 4 at `+0x22198` to `+0x221C8`³. After the `+0x220E4` loop the handle `+0x220E0` is copied over its first slot⁴.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072C9C5`-`0x0072CB6B` |
| ² | `0x0072D1BB`-`0x0072D240` |
| ³ | `0x0072D57F`-`0x0072D7BC` |
| ⁴ | `0x0072D24C`-`0x0072D253` |

</details>

The bokeh techniques are built from 40 base names, `tech_BokehBlur_S` to
`tech_BokehBlurCenterAlpha_RadEclipseSeparateXY_S`, held as 40 string objects¹, each made by
`0x007157A0`, and the five tap counts 7, 19, 37, 61 and 91 (`0x00DA5ED0` and the dword `0x5B`; `0x0072B77F`-`0x0072B78F`).
These are the counts `0x006EF480` returns for 1 to 5 rings.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072B7A5`-`0x0072BA81` |

</details>

`0x007157A0(string, text)` stores the text's length n at `+0x00`, the size of a new block at `+0x04` and at `+0x08` a
pointer to that block, which gets a copy of the text. The size is `0x40` for an n below `0x20`, `0x80` for one below
`0x40` and else `2 * n + 0x11`, or `n + 0x400001` when `2 * n + 2` is above `0x400000`, with its low four bits
cleared. For a null or empty text it stores 0, 0 and the address of a shared empty text¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007157B7`-`0x00715889` |

</details>

The 800 bytes from `+0x1A9C0` are first set to 0 with `memset`¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0072B3EA`-`0x0072B3F9` |

</details>

Each of the five passes turns its count into decimal text¹, and for each base name makes a new
string of the name and that text², copies it into one work string³, looks it up through slot
`+0x60` and stores the handle⁴. The passes for 61 and 91 taps skip the last eight base names,
`tech_BokehBlurCenterAlpha_*`⁵, so the loop fills 184 of the 200 dwords from `+0x1A9C0` to
`+0x1ACDC`. A skipped name, or one the effect lacks, leaves 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0071A380`, `0x0072BABD` |
| ² | `0x00719380` |
| ³ | `0x007182F0` |
| ⁴ | `0x0072BAB0`-`0x0072C5C3` |
| ⁵ | `0x0072C384`-`0x0072C388` |

</details>

With i the pass from 0 to 4 and j the name's slot from 0 to 39, a handle lands at `+0x1A9C0 + j * 0x14 + i * 4`. Each
of the five groups of eight names takes eight slots in the order `S`, `SeparateXY`, `Eclipse`, `EclipseSeparateXY`,
`Rad`, `RadSeparateXY`, `RadEclipse`, `RadEclipseSeparateXY`, not in the order of the lookups.

### Random states for noise

Two draws keep four 32-bit random states each, seeded once behind a thread-safe guard (`_Init_thread_header`
`0x008092FC`) with 1, `0x3391`, `0x61E9B` and `0xBF1`. While the draw's animate byte is set, each state steps as
`x = x * 0x5D588B65 + 0x1000001`, and `(x >> 14) / 262143` is a value from 0 to 1 that offsets the dither noise:

| States | Guards | Draw |
|---|---|---|
| `0x02EA2400`, `0x02EA2410`, `0x02EA2420`, `0x02EA2430` | `0x02EA2408`-`0x02EA2438` | `0x00739530` (animate byte `+0x130`) |
| `0x02EA2440`, `0x02EA2450`, `0x02EA2460`, `0x02EA2470` | `0x02EA2448`-`0x02EA2478` | `CTextureUtil::DrawRectGPU_TonemapHDR` `0x0073BD30` (`+0x2D0`) |

Two depth-of-field functions keep a xorshift-128 state each, seeded `0x6C078966`, `0xDD5254A5`, `0xB9523B81`,
`0x03DF95B3`: `0x02EA4038`-`0x02EA4044` in `0x00771B30` (guard `0x02EA4048`) and `0x02EA4050`-`0x02EA405C` in `0x00777590`
(guard `0x02EA4060`). Each step is:

```python
t = x ^ (x << 11);  x = y;  y = z;  z = w;  w = w ^ (w >> 19) ^ t ^ (t >> 8)
```

In both functions `w >> 19` is a logical shift and `t >> 8` an arithmetic one, which copies the sign bit of t in¹. In `0x00777590` the step's result has no effect on the tap:
`((w & 0x7FFFFFFF) * 2^-31 * 2 - 1) * (0 / n)` is what it adds to v².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007779DD`, `0x007779E0`; `0x007722B4`, `0x007722BE` |
| ² | `0x007778C8`, `0x007778F9`, `0x007779F6`-`0x00777A14` |

</details>

`0x00777590` does not draw: it builds the depth of field's tap table and uploads it. It takes the object, a byte, a ring
count n as its fourth argument and a stack float. `0x006EF480(n, 0, 1.0)` gives the tap count, and a second call with
`n / (n + 1)` fills a local list of x, y pairs¹. The upload is one vector per tap from
`0x02EA1C50` under the handle `+0x100` of the object `0x007142F0` returns, through slot `+0x98` of that object's effect
`+0x38`². The function answers 0.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077760B`, `0x0077763A` |
| ² | `0x00777D0C`-`0x00777D24` |

</details>

The aspect is the float `+0x140`; while the byte `+0x150` is 0 and the float `+0x144` is not 1.0 it is the dword
`+0xD0` over the dword `+0xD4`, both as unsigned values¹. When the stack float s is above 0 and
differs from the aspect, the aspect becomes `aspect * aspect / s`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077763F`-`0x0077767B` |
| ² | `0x0077767F`-`0x0077769F` |

</details>

A 4x4 matrix is built from a turn by the float `+0x1C0` about the axis 0, 0, 1¹ and a factor of
`1 / aspect` in x and 1 in y². With the byte argument set both factors take one more, the float
of the table `+0x348`[`+0x2B8`] at the index `(1 - 0x0077DC80()) * [+0x300] * f`, the dword `+0x300` taken as a float
and f the float `0x3F7FF972` at `0x00D22C34`³.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006F0D60` |
| ² | `0x00777783`-`0x007777FA` |
| ³ | `0x007776BE`-`0x007776FD` |

</details>

`0x0077DC80` answers 0 while the byte `+0x139` is clear. With q the quotient `[+0x3F4] / [+0x1C4]` held between 0 and 1,
and 0 for a `+0x3F4` of 0 or below, it answers the float `+0x3FC` when the dword `+0x3F8` is 1 or q is 0. Otherwise it
takes `v = q ^ -(10 ^ (1 - 2 * [+0x3FC]))` and the table of floats t that `+0x3A8` points at, a first float and as
many more as the dword `+0x300` says.

With i the first place whose next float is above v, it answers `1 - (i + (v - t[i]) / (t[i + 1] - t[i])) / count`,
held between 0 and 1, the count being that dword; it answers 0 when no float after the first is above v¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077DC86`-`0x0077DDAF` |

</details>

With the byte argument of `0x00777590` clear each tap is the pair put through its `4x4` matrix in floats 0 and 1, and
`pair * -0.5 + 0.5` in floats 2 and 3. For the pair x, y and the matrix's 16 floats m `0x006E16C0` answers
`x * m[0] + y * m[4] + m[12]` and `x * m[1] + y * m[5] + m[13]`¹. It works out both halves of
the tap².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x006E16C0`-`0x006E1703` |
| ² | `0x00777B63`-`0x00777D0A` |

</details>

With the byte argument set, each tap reads the 24-byte record `0x0077F930` returns for that index, calls `0x00727F90` with
`-pair * 0.5 + 0.5` and the pair 1/128, 1/128, and keeps the first float v of its answer within 0 to 1¹. The pair then gets the factor `length / (1 - v) / r`, r being the record's float `+0x14`, or
1.0 when the length is 0, and is put through the matrix into floats 0 and 1; float 2 is the pair's length and float 3
is `1 - length`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00777900`-`0x00777A8F` |
| ² | `0x00777A2F`-`0x00777B34` |

</details>

`0x02EA404C` counts the `SetApertureFilterLevelVisualize` branch of `0x00772410`, which prints "does not work properly"
only when the count after the add is 0 or leaves 100 when divided by 200, `c == 0 || c % 200 == 100` with
`c = [0x02EA404C] + 1` (a signed division, `0x007732E7`-`0x00773314`), and only while `0x01F3BA80` and `0x01F3BA8C` are both
at least 1 (unsigned compares, `0x00773316`-`0x00773326`).

### Glare definitions and colours

`CRenderGlare`'s constructor `0x007687E0` runs the base constructor `0x00727200(this, 0)`¹, stores the vtable
`0x00DA8420` at `+0x00`² and its member defaults, and allocates the one-byte definition object through
`0x006DA880([0x01F3BA68], 1, 0x00DA7960, 0x118, 0)` (source line 280). When that allocation answers it runs `0x0075F160()` and
`0x0075F960()`; it stores the pointer, or 0, in `0x02EA3D50`³. It ends with
`0x007603E0(object, its second argument)`⁴ and returns the object.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00768802` |
| ² | `0x0076880F` |
| ³ | `0x00768919`-`0x00768951` |
| ⁴ | `0x0076895E` |

</details>

The member defaults¹ are 0 in the qwords `+0x38` and `+0x40`, the dword `+0x48`, the byte
`+0x4C`, the six qwords `+0x50` to `+0x78`, the three qwords `+0x9C` to `+0xAC`, the dword `+0xB4`, the byte `+0xB8`,
the six qwords `+0xBC` to `+0xE4` and the qword `+0x108`. At `+0x80` and again at `+0xEC` stands a block of the same
shape: the word `0x0101`, a 0 byte at the block's `+0x02`, the dword 1 at `+0x04`, a 0 byte at `+0x08`, the dword 2 at
`+0x0C`, a 0 byte at `+0x10`, the dword 1 at `+0x14` and a 0 word at `+0x18`.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00768814`-`0x0076890D` |

</details>

The glare code builds its look tables from two `.data` row lists when `CRenderGlare`'s constructor¹
allocates the definition object `0x02EA3D50`:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x007687E0` |

</details>

- `0x02EA3D40`: the star-line types, from the seven rows at `0x01F3CF20` (Disable, Cross, CrossFilter, SnowCross,
  SunnyCross, Vertical, Anamorphic), built by `0x0075F160`.
- `0x02EA3D48`: the glare types, from the 14 rows at `0x01F3D000` (Disable, Bloom, Lens Flare, Standard, Cheap Lens
  Camera, Afterimage, the cross filters and the streaks), built by `0x0075F960`, which does nothing when the pointer is
  already set¹ and returns 0 either way.
- Otherwise `0x0075F960` runs `0x0075F160()`² and allocates `0x628` bytes through
  `0x006DA880([0x01F3BA68], 0x628, 0x00DA6F38, 0x28C, 0)`³: the number 14 in the first qword, then 14
  records of `0x70` bytes, in each of which it stores 0 in the qwords `+0x00`, `+0x08`, `+0x18`, `+0x28`, `+0x38` and
  `+0x48` to `+0x68` and in the dword `+0x30`⁴.
- It stores the first record's address in `0x02EA3D48`, or 0 when the allocation answered null⁵,
  and in both cases calls `0x0075FC50(record k, row k)` for the 14 rows of `0x38` bytes, record k being at
  `[0x02EA3D48] + 0x70 × k`⁶.
- `0x0075F160` also writes two colour orders for the lines: `0x02EA3D60` white, red, green, blue and `0x02EA3DA0` white,
  blue, green, red. `0x00764240` picks one⁷ and hands it to the effect⁸.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0075F964`-`0x0075F96C` |
| ² | `0x0075F981` |
| ³ | `0x0075F9A6`-`0x0075F9B1` |
| ⁴ | `0x0075F9B7`-`0x0075FA0F` |
| ⁵ | `0x0075F9B3`, `0x0075FA11` |
| ⁶ | `0x0075FA18`-`0x0075FA40` |
| ⁷ | `0x007644C3` |
| ⁸ | `0x00764FA1` |

</details>

`0x0075FC50(record, row)` hands the row's fields to `0x0075F6A0`, which fills one glare record¹.
`0x0075F6A0` frees the point table `+0x68` the record had and zeroes `+0x48` to `+0x6F`. It stores the name at `+0x00`,
the dword 4 at `+0x14` and 1.0 at `+0x1C`, and the row's `+0x08`, `+0x0C`, `+0x10`, `+0x14`, `+0x18`, `+0x20`,
`+0x28`, `+0x2C` and `+0x30` at the record's `+0x08`, `+0x0C`, `+0x18`, `+0x20`, `+0x28`, `+0x2C`, `+0x38`, `+0x3C`
and `+0x40`².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0075FC54`-`0x0075FCC0` |
| ² | `0x0075F6B4`-`0x0075F7E3` |

</details>

The record's byte `+0x24` is 1 when `+0x20` is at least 0.05¹. The row's float w at `+0x24`
gives three fields. The record's `+0x10` is `0.8 * |w|`, or 0.4 for a w between -1 and 0. The byte `+0x34` is 1 when
`|w|` is 1 or more, and `+0x30` is then `0.36 * w`, else w².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0075F6EE`, `0x0075F750` |
| ² | `0x0075F74D`-`0x0075F7B2`, `0x0075F7DE` |

</details>

The row's dword `+0x1C` is the number of a star-line type, whose `0x28`-byte record `0x0075EFE0(target, source)` copies
to `+0x48`; for -1 those fields stay 0. When target and source are the same record `0x0075EFE0` does nothing. Otherwise
it frees the target's own point table `+0x20`, zeroes the target and copies the source's first `0x20` bytes¹. It then copies the points, 12 bytes each and as many as the dword `+0x08` says, into a new
table when the type's `+0x20` points at one.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0075EFF0`-`0x0075F03C` |

</details>

The types `0x0075F160` builds have none, so `+0x68` stays null¹. `0x0075F6A0` always
answers 0².

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0075F040`-`0x0075F0C9`, `0x0075F26A` |
| ² | `0x0075F7E8`-`0x0075F80A`, `0x0075F032`-`0x0075F0C9` |

</details>

The destructor `0x007693B0` frees the glare table, the star-line table and the definition object¹. `0x00707670` copies a glare type by index, but the thunk `0x006DBA00`, which jumps to it, is referenced by no
instruction or table.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0075FA60`, `0x0075F390` |

</details>

For an index (its third argument) from 0 to 13, compared unsigned, and a non-null output (its second), `0x00707670`
takes the `0x70`-byte record `[0x02EA3D48]` + `0x00713F60(index)` x `0x70` and copies 18 fields into the output's
`+0x00`-`+0x44`, returning the output pointer; otherwise it returns 0¹.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00707677`-`0x00707728` |

</details>

`0x0075B2F0` returns a seven-entry hexagon pattern built once (flag `0x02EA3D24`): `0x02EA3CB0` is (0, 0, 0, 0) and
entry *i* + 1 is (-sin 60*i*°, cos 60*i*°, 0, 0) for *i* = 0 to 5.

`0x00769640` is slot 3 (`+0x18`) of the `PPFX::CRenderGlare` vtable `0x00DA8420`: it gives back what the glare
renderer created on the device. It first calls `0x007142F0`, whose result it keeps, and `0x00714560`¹, and then:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00769660`-`0x00769668` |

</details>

- for each of the thirteen objects at `+0x238`, `+0x280`, `+0x288`, `+0x290`, `+0x298`, `+0x210`, `+0x248`,
  `+0x250`, `+0x258`, `+0x2A0`, `+0x2B0`, `+0x2A8` and `+0x260` that is not null it calls the object's slot `+0x20`
  with 0, frees it through the library allocator (`0x006DA8A0` on `[0x01F3BA68]`) and clears the field
 ¹;
- it frees the array at `+0x1C8` and clears the field²; this free and every array or block
  free below starts 8 bytes before the stored pointer;
- it releases each non-null entry of the pointer array at `+0x270`, whose count is the dword `+0xF0`, the same
  way, then frees that array and the one at `+0x278`³;
- it does the same for the entries of the array at `+0x230`, whose count is the dword `+0xD0`, and frees it and
  the array at `+0x240`⁴. The `+0x270` pass is skipped when that pointer is null
 ⁵ and compares its count unsigned⁶; this pass reads the count signed⁷
  and indexes `+0x230` without a null test⁸;
- for a non-null block at `+0x220` it calls `0x0075E690` with the qword `+0x22248` of the first call's result,
  the dword `+0x228` and the block, frees the block and clears both fields⁹;
- it ends with `0x007604A0` and `0x00727450` on the renderer and returns the latter's result when that is negative,
  else 0¹⁰. `0x00727450` is `xor eax, eax` and `ret`, so the result is 0 every time.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0076966D`-`0x007698FC` |
| ² | `0x007698B0`-`0x007698CC` |
| ³ | `0x00769903`-`0x007699A1` |
| ⁴ | `0x007699A8`-`0x00769A53` |
| ⁵ | `0x0076990A` |
| ⁶ | `0x00769914` |
| ⁷ | `0x007699A8` |
| ⁸ | `0x007699C0`-`0x007699C7` |
| ⁹ | `0x00769A5A`-`0x00769A9B` |
| ¹⁰ | `0x00769AA1`-`0x00769AB6` |

</details>

`0x0077E0B0` is slot 3 of the `PPFX::CDepthOfField` vtable `0x00DABD60` and does the same for the depth of field. A
counted object below is dropped: 1 is taken off its dword `+0x08` and, at 0, its slot `+0x20` is called with 0
and it is freed; the field is cleared either way¹. After the same two calls²:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077E19B`-`0x0077E1BF` |
| ² | `0x0077E0C7`-`0x0077E0D4` |

</details>

- for each of the `+0xDC` records of `0x108` bytes in the array at `+0x4B8`, it hands the record's `+0x38` to
  `0x0075E7C0` on the object at `+0x4B0` when the record's byte `+0x40` is 0¹;
- it hands the record's blocks `+0x68` and `+0x78`, with the counts `+0x60` and `+0x70`, to `0x0075E690` and frees
  them²;
- it drops the record's counted objects: `+0xA0` and `+0xA8` while the effect's byte `+0x130` is 0, else `+0x80`,
  `+0x88`, `+0x90` and `+0x98`, with `+0xA0` and `+0xA8` cleared undropped; the `+0x18C` entries from `+0x48`; and
  `+0xB0` and `+0xB8`³;
- it drops the counted object at `+0x258`⁴;
- for each of the `+0x300` entries of the four array pairs at `+0x308 + 8k` and `+0x328 + 8k`, `k` from 0 to 3,
  it calls the entry's slot `+0x08` and clears it; it frees the twenty arrays at `+0x308` to `+0x3A0`, clears the
  count and frees the array at `+0x3A8`⁵;
- it calls slot `+0x08` of the objects at `+0x268`, `+0x270`, `+0x290`, `+0x298` and `+0x3B0` and clears the
  fields⁶;
- it does the per-entry call for the `+0x2D0` entries of the arrays at `+0x2D8` and `+0x2E0`, and frees those and
  the arrays at `+0x2E8`, `+0x2F0` and `+0x2F8`⁷.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077E100`-`0x0077E11B` |
| ² | `0x0077E120`-`0x0077E17E` |
| ³ | `0x0077E182`-`0x0077E3D8` |
| ⁴ | `0x0077E3DE`-`0x0077E40E` |
| ⁵ | `0x0077E415`-`0x0077E531` |
| ⁶ | `0x0077E538`-`0x0077E5AE` |
| ⁷ | `0x0077E5B7`-`0x0077E6C8` |

</details>

The last group has the dword `+0x408` as its count `n`, and the body skips its loop when `n` is 0¹:

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077E6CF`-`0x0077E6E3` |

</details>

- it drops entries 0 to `n` of the array at `+0x440`, one more than the count¹;
- for entries below `n` it calls slot `+0x08` of the entries of `+0x420` and `+0x428`, and drops the counted
  entries of `+0x448`, `+0x450`, `+0x458`, `+0x460`, `+0x478`, `+0x480` and, when that array is not null,
  `+0x498`²;
- it frees the eighteen arrays at `+0x410` to `+0x498` and clears the count³;
- it frees the record array `+0x4B8`, calls slot `+0x20` of the object at `+0x4B0` with 0 and frees it, hands
  the block `+0x4A0` with the count `+0x4A8` to `0x0075E690` and frees that⁴;
- it ends with `0x0076BFA0` and `0x00727450` on the effect and returns the latter's result when that is negative,
  else 0⁵; `0x00727450` always answers 0, so this result is 0 too.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0077E6F0`-`0x0077E72B`, `0x0077E93B`-`0x0077E94B` |
| ² | `0x0077E72F`-`0x0077E937` |
| ³ | `0x0077E951`-`0x0077EBCE` |
| ⁴ | `0x0077EBC7`-`0x0077EC62` |
| ⁵ | `0x0077EC68`-`0x0077EC82` |

</details>

### Constant colours and the allocator's map

- Three draws keep the colour (1, 1, 1, 1) in a guarded lazy static: `0x02EA2480`¹, `0x02EA3FF8`
 ² and `0x02EA4010`³.
- The game's allocator `0x02E5BDE0` counts its live allocations at `+0x08`⁴ and their bytes at `+0x10`
 ⁵. It maps each address to its size, file and line in a red-black tree headed at `+0x18`
 ⁶. The head is also the nil node that leaf links point to; `+0x30`⁷ holds the root, and
  `+0x30` to `+0x40` stand in as the root's parent.
- The initialiser `0x00167990` stores the head's address in all six words. Inserts⁸, rebalancing
 ⁹ and erases¹⁰ rewrite the root and the nil node's parent word¹¹, and
  read the second link and the colour bit of the root's parent position¹².
- `0x01F3C500` lets `0x006F1270` fill the eleven maximum vectors at `0x02EA13C0` once.
- `0x02EA17B0` is the text `0x0071B070` builds for the texture-creation log lines. It empties the text¹³,
  appends `GPUUSAGE_RENDERTARGET` for bit `0x1` of its first argument and `GPUUSAGE_DEPTHSTENCIL` for bit `0x2`, with
  ` | ` between them when both are set, and returns the text's address¹⁴.
- With its second argument, a byte, set, `0x0071B070` appends the short forms `RT` and `DS` in their place, with `|`
  between them. Each piece is written at the text's end by `0x0017D2E0(end, format, name)`¹⁵.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x00748C00` |
| ² | `0x00764240` |
| ³ | `0x00763890` |
| ⁴ | `0x02E5BDE8` |
| ⁵ | `0x02E5BDF0` |
| ⁶ | `0x02E5BDF8` |
| ⁷ | `0x02E5BE10` |
| ⁸ | `0x006CBA20` |
| ⁹ | `0x0067F700`, `0x0067F9D0` |
| ¹⁰ | `0x0067FE20` |
| ¹¹ | `0x02E5BE08` |
| ¹² | `0x02E5BE18`, `0x02E5BE20` |
| ¹³ | `0x0071B086` |
| ¹⁴ | `0x0071B09D`-`0x0071B160` |
| ¹⁵ | `0x0071B0EA`, `0x0071B156` |

</details>

</details>

## Modding notes

- Setting `EnableYebis` to anything but 1 in a scene or map configuration turns the YEBIS pass off, with its glare and
  depth of field, until the switch is set again; the context stays alive and nothing is re-initialised. The game's own
  ambient occlusion¹ and anti-aliasing² do not read the switch.
- A delay above 0 through script command `0x05B0` applies the change that many frames later; with a negative one the
  change is never applied.
- A pending delayed change cannot be cancelled: `0x00194290` compares a request only with the current
  `+0xA0`. With `+0xA0` = 1 and a delayed 0 pending, a later call asking for 1 (with any delay) is
  ignored, and the 0 still lands when the count reaches 0. An immediate change (delay 0) leaves
  `+0x1F0` running, so an older pending value overwrites it later.
- The "[YEBIS]Yebis Enable Failed!!!" line in the game's log means the pass was switched on.
- The licence check compares the six dates and `MacAddress` with what `License` decodes to, so a change to one of them
  alone fails it. The nine named fields must all be there, but spaces around a name or a value do not count, and the
  value of `FeatureId` is not compared.
- The source path a function loads tells which PPFX source file it was compiled from; this is the
  quickest way to find the depth-of-field (`GPUDepthOfField.cpp`) or glare (`GPURenderGlare.cpp`)
  code.

<details>
<summary>Where in the code</summary>

| | Code |
|---|---|
| ¹ | `0x0018F510` |
| ² | `0x00191DA0` |

</details>

## Related

- [Graphics settings](../Engine-Core/graphics-settings.md): the render parameter block
  and the configuration keys, `EnableYebis` among them.
- [Game settings](../Saving-Loading-And-Settings/game-settings.md): the Glare and DepthofField options.
- [Script verb table](../Scripts-And-Script-Commands/verb-table.md): command `0x05B0`.
- [Debug menu](../Engine-Core/debug-menu.md): the menu rows that switch the pass.
- [Post-processing](../Graphics/post-processing.md): the passes the game runs, the
  feature setters and the init bits that leave features off.

### Calls to and from other topics

The functions on this page call, or are called by, functions that belong to other parts of the game. Each topic below lists those calls and the pages that explain the other side.

<details>
<summary>Show the 4 calls with 3 other topics</summary>

**Developer** (explained on [game application](../Engine-Core/game-application.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00796E20`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes) | is called by | [`0x001C2F50`](../Game-Files-And-Data-Tables/standard-file-formats.md) (on standard file formats) |

**Steam and achievements** (explained on [steam integration](../Steam-And-Achievements/steam-integration.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x00796E20`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes) | is called by | [`0x008655A0`](../Scripts-And-Script-Commands/event-scenes.md) (on event scenes) |

**Saving, loading and settings** (explained on [debug logging](../Engine-Core/debug-logging.md))

Each row is a function this page names (left) and the functions from this topic that call it (right). Each function's name is given where the database has one, and the link goes to the page that explains it.

| Function named on this page | | Functions from this topic |
|---|---|---|
| [`0x001A5500`](yebis-ppfx-post-effects.md) | is called by | [`0x001DE5D0`](../Saving-Loading-And-Settings/game-settings.md) (on game settings) |
| [`0x001A5630`](yebis-ppfx-post-effects.md) | is called by | [`0x001DE5D0`](../Saving-Loading-And-Settings/game-settings.md) (on game settings) |

</details>
