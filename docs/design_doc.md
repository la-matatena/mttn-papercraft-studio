# MTTN PaperCraft Studio design document

This design document explains the architecture, OpenFX 1.4 C++17 rendering pipeline, curated real-world Foley audio packaging, legacy Fusion packaging, and engineering trade-offs if you maintain, audit, or extend MTTN PaperCraft Studio.

## Context and goals

Video editors on the DaVinci Resolve 20 and 21 Edit pages often rely on complex Fusion node graphs to create stop-motion paper cutouts, torn cardstock rims, and 3D folded paper transitions. Distributing effects solely as `.drfx` Fusion `MacroOperator` templates forces DaVinci Resolve to spin out background Fusion render passes that increase timeline caching latency, risk opaque matte clipping on `V2` or higher overlay tracks, and break when host updates change node defaults.

MTTN PaperCraft Studio 3.1.0 solves this bottleneck by compiling the **Paper Cutout FX** filter and the **Paper Fold & Unfold** transition into a self-contained C++17 OpenFX 1.4 bundle (`PaperCraftStudioPro.ofx.bundle`) that runs directly inside the Edit page OpenFX host while bundling four real-world 48 kHz, 24-bit stereo Paper SFX WAV recordings and validated legacy `.drfx` templates (`MTTN_PaperCraft_Studio.drfx`).

### Goals

- **Direct Edit-page execution**: Register a filter under **Open FX** > **MTTN PaperCraft Studio** and a transition under **Open FX** > **Transitions** > **MTTN PaperCraft Studio** in the Edit page **Effects** panel without opening Fusion.
- **Compatibility across Free and Studio editions**: Use standard CPU OpenFX 1.4 APIs so DaVinci Resolve Free and DaVinci Resolve Studio run the effect without watermarks on Linux x86-64 and macOS (`arm64` and `x86_64`).
- **Upper-track alpha fidelity**: Preserve straight, premultiplied, and opaque input alpha channels so upper-track (`V2` and higher) overlays keep lower tracks visible.
- **Hermetic, deterministic packaging**: Validate and package the four stereo Foley WAV recordings, thumbnails, `.drfx` bundles, and source archives deterministically without network access at build time.

### Non-goals

- **Proprietary GPU shader lock-in**: The OpenFX renderer does not require CUDA, Metal, OpenCL, or Studio-only DCTL scripts.
- **Runtime external network calls**: Neither the build toolchain nor the runtime OpenFX bundle fetches remote assets or licenses.
- **Intel macOS support in DaVinci Resolve 21**: Blackmagic Design dropped Intel Mac hardware in DaVinci Resolve 21, so Apple Silicon (`arm64`) is the macOS target for Resolve 21 while the macOS installer continues building Universal binaries when `clang++` supports both architectures for Resolve 20.

## System architecture

MTTN PaperCraft Studio separates into a C++17 runtime plugin core under the `ofx/` directory and a deterministic Python asset-synthesis and packaging layer at the repository root.

```mermaid
flowchart TD
  S["C++17 OpenFX Source (ofx/*.cc, ofx/*.h)"] --> B["Native OpenFX Bundle (PaperCraftStudioPro.ofx.bundle)"]
  P["Real Foley WAVs & Python Builders (Paper_SFX/*.wav, png_renderer.py, fusion_templates.py)"] --> V["Validators (drfx_validator.py)"]
  B --> R["Release Assembler (bundle_builder_lib.py)"]
  V --> R
  D["Documentation (README.md, README.en.md, docs/*.md)"] --> R
  R --> Z1["Runtime Release (MTTN_PaperCraft_Studio_Full_Bundle.zip)"]
  R --> Z2["Standalone Templates (MTTN_PaperCraft_Studio.drfx)"]

  H["DaVinci Resolve Host (OpenFX 1.4)"] --> E["OfxGetPlugin Entry Table (papercraft_ofx_plugin.cc)"]
  E --> T["Multi-Thread Row Slicer (OfxMultiThreadSuiteV1)"]
  T --> K["CPU Pixel Kernels (RenderCutoutFrame, RenderPaperFoldTransition)"]
```

### Module responsibilities

| Component path | Language | Responsibility |
| :--- | :--- | :--- |
| `ofx/papercraft_kernel.h` | C++17 | Declares buffer views, alpha modes, parameter structs, and render entry points |
| `ofx/papercraft_kernel.cc` | C++17 | Implements keying, signed distance field transform, inverse perspective, fold stack, tear noise, and compositing |
| `ofx/papercraft_ofx_plugin.cc` | C++17 | Implements OpenFX 1.4 plugin table, parameter definitions, suite bindings, and thread dispatch |
| `ofx/papercraft_ofx_test.cc` | C++17 | Exercises compiled `.ofx` by using mock OpenFX 1.4 host suites and GoogleTest assertions |
| `ofx/Info.plist` and `ofx/openfx_sym.lds` | XML / linker | Defines macOS bundle metadata and restricts Linux dynamic symbol exports |
| `ofx/openfx_include/` | C | Vendored OpenFX 1.4 headers and license for hermetic and standalone builds |
| `ofx/Install_PaperCraft_OpenFX_macOS.command` and `ofx/Uninstall_PaperCraft_OpenFX_macOS.command` | Bash | Compiles standalone macOS bundle (`x86_64` and `arm64`), installs it, and cleanly removes OpenFX and `.drfx` files |
| `ofx/install_linux_ofx.sh` | Bash | Installs the prebuilt Linux x86-64 bundle to system or user OpenFX folders |
| `Paper_SFX/` | WAV / Markdown | Stores four real 48 kHz, 24-bit stereo Foley WAV recordings and public-domain credits |
| `png_renderer.py` | Python | Generates the `104x58` Effect Library thumbnails for the effect and fold transition |
| `fusion_templates.py` | Python | Builds the legacy **Paper Cutout FX** and **Paper Fold & Unfold** `.setting` Fusion `MacroOperator` graphs for `.drfx` export |
| `drfx_validator.py` | Python | Validates `.setting` delimiter balance, control counts, expressions, PNG dimensions, and WAV bounds |
| `bundle_builder_lib.py` and `build_papercraft_bundle.py` | Python | Assembles deterministic release folders, `MTTN_PaperCraft_Studio.drfx`, and `MTTN_PaperCraft_Studio_Full_Bundle.zip` |
| `papercraft_pro_test.py` | Python | Tests audio, image, and template validation, installer dry runs, archive permissions, and Markdown links |

## OpenFX 1.4 host integration

The compiled shared object exports only the two entry functions required by the OpenFX 1.4 specification: `OfxGetNumberOfPlugins` and `OfxGetPlugin`. On Linux, the `ofx/openfx_sym.lds` version script hides all internal symbols so C++ symbols cannot collide with DaVinci Resolve libraries. On macOS, the installer script passes the `-Wl,-exported_symbol` linker flag for both symbols alongside `-fvisibility=hidden`.

### Registered plugins

The bundle registers two OpenFX descriptors inside the **MTTN PaperCraft Studio** group. Each has its own `SetHost` and `MainEntry` pair and its own copy of the host suites, and both route every host callback through `DispatchAction` with a `PluginRole`:

| OpenFX identifier | Supported contexts | Display label |
| :--- | :--- | :--- |
| `com.papercraft.CutoutFX` | Filter | **Paper Cutout FX** |
| `com.papercraft.PaperFoldTransition` | Transition | **Paper Fold & Unfold** |

Both descriptors report version `3.1` (version label `3.1.0`). The `HandleDescribeInContext` action returns `kOfxStatErrMissingHostFeature` for every other context, so the host never instantiates the filter as a generator or transition, or the transition as a filter. The transition defines the mandatory `SourceFrom` and `SourceTo` clips and the host-animated `Transition` progress parameter. Its identifier differs from the transitions removed in 3.0, so older projects don't load it with mismatched parameters.

`HandleIsIdentity` reports `SourceFrom` when the stepped transition progress is `0` and `SourceTo` when it is `1`, so the host can skip rendering the first and last frames; when it does render them, the kernel copies the clip 1:1.

### Pixel depths, alpha modes, and region mapping

The plugin accepts `OfxBitDepthFloat` (32-bit float), `OfxBitDepthShort` (16-bit unsigned integer), and `OfxBitDepthByte` (8-bit unsigned integer) RGBA buffers. The `HandleGetClipPreferences` action reads unmapped source bit depth from the host and propagates it so 8-bit timelines do not force unnecessary format conversions. The transition keeps the depth both inputs share and falls back to float when `SourceFrom` and `SourceTo` disagree.

During image extraction, the `ExtractImageView` function reads both `kOfxImagePropBounds` (physical allocated buffer extent) and `kOfxImagePropRegionOfDefinition` (canonical frame extent) into the `ImageView` struct alongside signed `row_bytes` for hosts that store inverted scanlines. When reading pixels, the `ReadPixel` function inspects `AlphaMode`:

- `AlphaMode::kOpaque`: forces alpha to `1.0` so RGB footage with zeroed fourth bytes renders visibly.
- `AlphaMode::kUnPremultiplied`: premultiplies RGB channels by clamped alpha before bilinear filtering in `SampleBilinearTransparentOutside` to prevent color fringes around straight-alpha titles and PNG stickers.
- `AlphaMode::kPremultiplied`: reads premultiplied linear values directly.

During sampling, the `EffectiveRod` helper maps normalized frame coordinates across the clip region of definition (`rod`), while `SampleBilinearTransparentOutside` clips reads outside physical `bounds` cleanly to transparent black.

### Threading and tiling strategy

The plugin advertises `kOfxImageEffectRenderFullySafe` and sets `kOfxImageEffectPluginPropHostFrameThreading` to `1`. Inside `HandleRender`, the `parallel_for` lambda (`ParallelRowsFn`) delegates scanline ranges `[y_start, y_end)` to the host `OfxMultiThreadSuiteV1` pool (`multiThread`), falling back to sequential execution if the host omits the threading suite or runs with a single worker. Workers pull small chunks of rows from a shared atomic counter instead of taking one fixed slice each. Rows that cross the paper cost far more than empty background rows, so dynamic chunks keep every core busy, including the efficiency cores on Apple silicon.

The `HandleDescribe` action explicitly sets `kOfxImageEffectPropSupportsTiles` to `0` on both plugins and disables tiling on every clip descriptor. Because torn paper collars can expand up to 15% of frame width around off-edge subjects and folds move geometry across the whole canvas, requiring full-frame buffers eliminates visible rectangular tile seam artifacts while still honoring host `renderWindow` bounds during rendering.

## Procedural paper rendering pipeline

Each rendered frame of **Paper Cutout FX** flows sequentially from timing quantization and distance field computation to inverse-mapped paper synthesis and shadow compositing inside the `RenderCutoutFrame` function.

**Paper Cutout FX** renders only the resting cutout: it has no intro or outro animation. To animate a cutout in or out, editors place the **Paper Fold & Unfold** transition at the clip's start or end (see [Paper fold and unfold renderer](#paper-fold-and-unfold-renderer)). The legacy intro and outro parameters (`introStyle`, `introFrames`, `outroStyle`, `outroFrames`, `transitionAngle`, `glideDistance`, `mirrorTransH`, `mirrorTransV`) stay defined on the filter but hidden (`kOfxParamPropSecret`), so projects saved with earlier versions load without errors, and the renderer ignores their values. The technical controls (`sourceMode`, `sourcePremult`, `tearDetail`, `grainScale`, `creaseScale`, `randomSeed`) live in the `AdvancedGroup` page group, which is placed last and closed by default; parameter IDs are unchanged.

```mermaid
flowchart TD
  A["Step 1: Stop-Motion State (Hold Stepping, Jitter, Edge Boil)"] --> D["Step 2: BuildSubjectSignedDistanceField (When Border, Shadow, or Choke Active)"]
  D --> E["Step 3: Scanline Render Loop (Inverse Map & Paper Shading)"]
  E --> F["CutoutOutputBoxForRadius + Hoisted Inverse Master Transform"]
  F --> G["Sample SDF Collar + Narrow-Band EvalTearNoiseCached"]
  G --> H["Eval Cached Grain/Crease Shading + Drop Shadow"]
  H --> I["Porter-Duff CompositeOver & WritePixel"]
```

### Chroma key extraction and subject framing

If `source_mode` selects the built-in paper sticker or the source clip is unavailable, the `EvaluateSubjectAtCanonicalPx` function procedurally draws an anti-aliased layered craft badge. Otherwise, it transforms canonical output coordinates inversely using frame-constant subject scale, rotation, and offset values in `SubjectTransform` and samples the source image through the `EffectiveRod` mapping using a per-frame specialized `SampleBilinearTyped<PixelDepth, AlphaMode>` sampler. When chroma keying is active, `ApplyChromaKeyFast` computes a color-difference matte against `key_color` (using precomputed `ChromaKeyParams`), suppresses green or blue color spill on the keyed pixels, and scales edge opacity smoothly.

### Linear-time 2D Euclidean signed distance field

To generate an organic torn cardstock collar around arbitrary keyed shapes, `BuildSubjectSignedDistanceField` constructs a signed Euclidean distance field on a dynamically scaled coarse grid bounded by `kMaxSdfDim = 960` columns (and a minimum `540`-row target stride before clamping) in three fused parallel passes:

1. **Matte threshold pass**: evaluates the subject matte in parallel across coarse rows into a compact 1-byte mask (reading only the alpha channel when no chroma key or shadow detection is active, and using `EvaluateChromaKeyAlpha` without spill suppression when chroma keying is active), while recording the tight inside-cell bounding box and early-exiting on completely empty or full mattes.
2. **Dual-class column pass**: sweeps 16-column blocks in parallel using an L1-resident `int16_t` stack buffer to find each cell's vertical distance to the nearest opposite-class cell in one pass (`DistanceTransform2D` uses the same 16-column L1-resident sweep for unit-tested standalone transforms).
3. **Fused row pass**: runs `DistanceTransform1D` (the Felzenszwalb-Huttenlocher parabolic lower-envelope transform with exact 64-bit integer intersections) for both outer and inner squared distances in L1 stack buffers and writes the final signed pixel distances directly. All passes produce bit-identical values to the classic two-pass float implementation:

$$D(p) = \min_{q} \left( (p - q)^2 + f(q) \right)$$

Subtracting the inner distance field from the outer distance field and multiplying by the grid stride produces sub-pixel bilinear distance estimates in canonical canvas pixels through `CoarseSignedDistanceField::SamplePx`. Positive or negative `edge_choke_px` offsets shift the effective matte boundary prior to border width evaluation.

### Inverse cutout transform and output bounds pruning

For each scanline inside `render_window`, `RenderCutoutFlat` hoists the frame-constant and row-constant terms of the inverse master cutout transform (position, scale, rotation, flip axes, and per-step stop-motion jitter) to find the canonical paper coordinate to shade, and computes the offset drop shadow pixel (`px_out - sh_dx_px`, `py_out - sh_dy_px`) through the same inverse mapping. When the matte does not touch the SDF grid borders, `CutoutOutputBoxForRadius` projects conservative output boxes for the cutout and drop shadow so empty rows and margins clear directly via `std::memset`.

### Narrow-band torn edge noise and scanline-cached paper textures

`EvalTearNoiseCached`, `EvalFiberGrainCached`, and `EvalCreaseFieldCached` evaluate multi-octave value noise using a per-scanline `PaperNoiseCache` (`CachedValueNoise`), which stores each octave's current lattice cell origin and corner spans in floating-point registers so consecutive pixels inside the same cell skip both `Hash2D` and `std::floor` while remaining bit-identical to uncached evaluation. Because border roughness (`tear_amp_px`) influences alpha only close to the nominal cardstock rim (`base_edge_dist = dist_px - border_px`), the renderer skips torn-edge noise completely whenever `abs(base_edge_dist)` exceeds `tear_amp_px + 3.1f`. The subject matte is evaluated first so opaque interior pixels (when `media_texture_overlay` is zero) and borderless untextured cutouts skip grain and crease shading; otherwise cardstock fiber grain and fold crease shading are combined with foreground ink (`media_texture_overlay`) and composited over the drop shadow using `CompositeOver`.

### Stop-motion stepping

Enabling stop-motion stepping quantizes timeline time to `holdFrames` buckets (default `6`, a 4 fps look on a 24 fps timeline) and derives deterministic pseudo-random per-step XY jitter (`jitterPos`, default `0.001`), rotational wobble (`jitterRot`, default `0.3°`), and border tear boiling. The per-frame state is computed once per render and read by every worker thread.

## Paper fold and unfold renderer

The **Paper Fold & Unfold** transition uses a dedicated fold renderer. It folds the sheet along up to five straight hinges and draws the result by inverse mapping, so no geometry is ever rasterized.

```mermaid
flowchart TD
  A["Stepped progress (ComputeSteppedTransitionProgress)"] --> B{"Progress 0 or 1?"}
  B -- Yes --> C["Copy SourceFrom or SourceTo 1:1"]
  B -- No --> D["InspectClipContent + ResolveFoldAction (Auto)"]
  D --> E["Sheet: analytic frame box or matte SDF + outline"]
  E --> F["BuildFoldLayout (hinges, stage timing, packet slide)"]
  F --> P["FoldSheetBounds (conservative bounds per fold)"]
  P --> G["CenterFoldedPacket (coverage centroid)"]
  G --> H["Per pixel: EvalFoldStack over hinges, then EvalPaperLeaf"]
  H --> I["Drop shadow via EvalFoldCoverage, composite over underlay"]
```

### Sheet, hinges, and stage timing

The sheet is either an analytic rectangle (full-frame opaque clips, with 1.5 px of overscan so frame edges stay opaque) or the clip's matte, read through the same coarse signed distance field as the cutout collar. For mattes, `SheetFromSdf` also keeps a thinned outline so `SheetGeometry::Support` measures how far the paper really reaches in each direction; hinges then cut into round or irregular logos instead of their empty bounding-box corners.

`BuildFoldLayout` turns a pattern template into hinges. Each hinge has a foot point, a unit normal into its flap, a valley or mountain direction, and a fold angle. All hinges keep one shared core point on their stationary side. That part of the paper never moves, so hinge `k`, applied to the packet left by hinges `0..k-1`, reads the same in flat and folded coordinates. Templates list hinges in folding order; the last ones open first, so lowering **Fold Stages** drops the small corner flaps and keeps the big half folds. **Paper Seed** adds a few degrees of hand-folded irregularity.

Openness `q` runs from `0` (folded packet) to `1` (flat sheet). The packet slides in (or out) over `q` in `[0, 0.18]`, and the stages open over `q` in `[0.10, 1]` with 22% overlap and smoothstep easing. `CenterFoldedPacket` samples the folded coverage on a 40 x 40 grid and shifts the packet so its centroid stays at the sheet center while it is small, easing back to the resting place over `q` in `[0.55, 1]`.

### Inverse folding, layering, and shading

`EvalFoldStack` walks the hinges from the outermost one down. A flap opened less than 90 degrees covers its own side of the hinge, so the pixel maps into the flap with `s = d / cos(phi)` and a tangential perspective gain from the lift height. A flap folded past 90 degrees lies over the stationary side, so the pixel can see two layers: the flap, seen from its back, and the paper beneath. The evaluator recurses into both and composites them front to back. A `back_side` parity flag tracks which face of the paper is visible after each flip, and it decides whether a valley or mountain flap lands in front of or behind the stationary layer. The recursion stops as soon as an opaque front layer covers the pixel.

Visible faces get precomputed per-hinge Lambert shading (`ConfigureFoldLight`) from a light opposite the **Shadow Angle**, plus ambient occlusion along each crease. Folded flaps cast a soft shadow onto the layer beneath, offset further while the flap is still high (`EvalFoldCoverage` supplies the flap's coverage). `EvalPaperLeaf` finally shades one flat point: the print over its torn cardstock collar on the front, or toned paper with faint bleed-through of the print on the back, both with fiber grain, crumple creases, and wobbly crease lines along every hinge.

### Bounds pruning

Without help, every folded-over hinge doubles the layers a pixel may see, and pixels far from a small packet still walk the whole hinge stack. Before the pixel loop, `FoldSheetBounds` folds the sheet's bounding rectangle forward through the hinges as convex polygons: each fold clips the pieces at the hinge and replaces the flap part with a box around its folded image, widened for the perspective stretch of either face. It records both the union bounds after each fold (`stack_bounds` and `coverage_bounds`) and each hinge's folded flap bounds alone (`folded_flap_bounds` and `folded_cov_flap_bounds`), letting `EvalFoldStack` and `EvalFoldCoverage` skip flap recursion—and advance iteratively without recursive calls—on stationary-sheet pixels that no flap or flap shadow reaches. The final pieces, mapped to the canvas via `BoundsOfPieces`, give boxes outside of which `RenderTransitionRows` streams the underlay directly across both full rows and left/right row margins. The bounds are conservative (grown by the collar, the torn edge, shadow softness, and the coarse matte's slack), so the output is bit-identical to the unpruned renderer.

### Seamless transition endpoints and pre-cutout handoff

The first and last transition frames must match the clips exactly, so the renderer copies them 1:1 and lets every temporary detail settle away over the last 12% of an unfold (`settle`): collar width, tear amplitude, crease lines, crumple overlay, jitter, and drop shadow. While the collar is narrower than `2 px + SDF step`, torn edges don't clip the print, so soft matte edges survive. For see-through incoming clips, the outgoing clip fades out over the last 25% of an unfold (and the incoming clip fades in over the first 25% of a fold), so transparency also lands exactly.

When a clip already has **Paper Cutout FX** applied (the filter has no intro or outro animation of its own, so it never collides with timeline transitions), DaVinci Resolve feeds the finished cutout—including its premultiplied black drop shadow—into **Paper Fold & Unfold**. `InspectClipContent` detects soft unattached pure-black shadow skirts (`has_cutout_shadow`, ignoring 1–2 px anti-aliased edges of raw black graphics), excludes the shadow from `BuildSubjectSignedDistanceField`, and recovers un-shadowed 1-px perimeter alpha in `BuildCleanCutoutAlpha` using local opaque border reflectance. During the fold, `EvalPaperLeaf` skips adding a second collar or second front-face grain pass, uses the clean cutout alpha for ragged backside flaps, and hands the 3D `EvalFoldCoverage` shadow directly into the cutout's resting shadow over `q` in `[0.90, 1.0]` instead of fading the shadow to zero.

### Auto action

`InspectClipContent` scans each clip on a strided grid of about 360 rows, dense enough to catch small logos, and records whether it has visible alpha, non-black color, and full-frame opacity. Hosts pass the empty side of a clip edge as transparent or opaque black, so `ResolveFoldAction` folds the outgoing clip when only the incoming side is empty, unfolds the incoming clip when the outgoing side is empty or the incoming clip is full-frame opaque, and otherwise folds the outgoing clip away before unfolding the incoming one.

## Curated real-world Foley audio library

The `Paper_SFX/` directory ships four authentic microphone-recorded paper Foley clips released into the public domain (`CC0 1.0` and `Public Domain`, documented in [`CREDITS.md`](../Paper_SFX/CREDITS.md)), paired directly with the **Paper Cutout FX** and **Paper Fold & Unfold** presets (`01_Paper_Unfold.wav`, `02_Paper_Crumple.wav`, `03_Paper_Glide_Flip.wav`, and `04_Paper_Rip_Tear.wav`).

Each clip is mastered to 48 kHz, 24-bit stereo PCM WAV with DC removal, peak headroom below `-1.5 dBFS`, natural stereo separation, and smooth zero-crossing cosine edge fades verified at build time by `drfx_validator.validate_wav_bytes`.

## Legacy Fusion template generation and static validation

For existing `.drfx` workflows, `fusion_templates.py` builds two `.setting` scripts, which `bundle_builder_lib.py` packages into `MTTN_PaperCraft_Studio.drfx` with `png_renderer.py` thumbnails (`104x58` pixels): the **Paper Cutout FX** effect under `Edit/Effects/MTTN PaperCraft Studio/`, and the **Paper Fold & Unfold** transition under `Edit/Transitions/MTTN PaperCraft Studio/`. The Fusion transition is a three-panel letter fold: rectangle masks split the print into panels, `Merge` nodes with the `Atop` operator give each flap a paper back, and each flap swings on a `DVE` after a `Transform` moves its hinge to the frame center. Its hinges are vertical because Fusion mask heights depend on the frame aspect ratio. The `validate_drfx_bytes` function rejects any `.drfx` that doesn't contain exactly one `.setting` template under `Edit/Effects/` and one under `Edit/Transitions/`. To avoid Edit-page black frames observed in third-party Fusion macros, the templates follow strict structural invariants verified statically by `drfx_validator.py`:

- Top-level nodes declare `MacroOperator` paired with `ViewInfo = OperatorInfo` instead of `GroupOperator` or `GroupInfo`.
- Every `LBLC_DropDownButton` group count matches the exact number of nested child controls declared in `LBLC_NumInputs`.
- Every `SimpleExpression` omits Lua `math.` prefixes and C-style `&&` or `||` operators, and every macro control reference exists in `UserControls`.
- Every macro `Inputs` default row matches a declared `UserControls` entry, so a leftover row from a removed control (for example the retired `IntroStyle`) is rejected.

## Design decisions and trade-offs

| Decision area | Chosen option | Alternative considered | Why chosen |
| :--- | :--- | :--- | :--- |
| Primary Edit-page effect architecture | Native C++17 OpenFX 1.4 CPU plugin | Fusion `.drfx` macros only | Direct Edit-page execution without Fusion overhead, watermark-free on Free and Studio, upper-track alpha support |
| Compute API | Pure C++17 CPU with `OfxMultiThreadSuiteV1` | DCTL / OpenCL / Metal shaders | Runs identically on Free and Studio editions across macOS Apple Silicon, macOS Intel, and Linux without GPU driver differences |
| OpenFX tiling policy | `SupportsTiles = 0` on both plugins with `renderWindow` support | Per-tile OpenFX buffer processing | Torn paper borders and whole-sheet folds require global signed distance fields and bounds across full-frame silhouettes to avoid tile boundary seams |
| macOS binary delivery from Linux CI | Source-compiled Universal bundle built with `Install_PaperCraft_OpenFX_macOS.command` | Checking Mach-O binaries or third-party cross-compilers into source control | Keeps source control binary-free, supports `arm64` and `x86_64` with local Xcode Command Line Tools, and keeps `#include` parity checked in CI |
| Paper SFX library storage | Four real-world `CC0` / `Public Domain` Foley WAV recordings in `Paper_SFX/` | Procedural biquad audio synthesis | Delivers authentic acoustic paper transients in ~1.2 MB total with zero licensing restrictions |

## Verification architecture

Two automated test suites validate the runtime plugin and asset packager in CI and local builds:

1. **C++ OpenFX 1.4 host compliance and kernel suite (`ofx/papercraft_ofx_test.cc`)**: Dynamically loads (`dlopen`) the compiled `PaperCraftStudioPro.ofx` shared library and emulates full OpenFX 1.4 property, parameter, image, and multi-thread host suites. The tests verify that the library exports only `OfxGetNumberOfPlugins` and `OfxGetPlugin` and registers the Filter-context `com.papercraft.CutoutFX` and Transition-context `com.papercraft.PaperFoldTransition` plugins, that each rejects every other context with `kOfxStatErrMissingHostFeature`, and that rendering stays correct across float and byte depths, negative `row_bytes` scanlines, cropped `bounds` against `rod`, `kOfxImageOpaque` input, `V2` overlay transparency, and hidden legacy intro and outro parameters that no longer change the cutout render. For the transition they check that the first and last frames equal the clips and are reported by `IsIdentity`, that Auto unfolds at a clip start and folds at a clip end (including a missing incoming image), that folded flaps show the paper back, that stop-motion steps hold identical poses, and that every pattern, stage count, and action renders.
2. **Python packager and asset suite (`papercraft_pro_test.py`)**: Validates all four bundled Foley WAVs, checks both `.setting` graphs and negative mutation failures in `drfx_validator.py`, checks that `MTTN_PaperCraft_Studio.drfx` ships the effect and the transition, tests Bash syntax and `--dry-run` behavior of all OS installers and the macOS uninstaller, verifies nested-directory installation with `install_linux_ofx.sh`, confirms ZIP entry permissions (`0o755` for executables and `.ofx`), and audits relative Markdown links across `README.md`, `README.en.md`, `Paper_SFX/CREDITS.md`, and `docs/*.md`.

## What's next

- Read the [user guide](user_guide.md) for installation instructions, Edit-page workflows, Inspector parameters, and Paper SFX mixing guidance.
- Read the [developer and build guide](developer_guide.md) to compile standalone OpenFX bundles or add custom visual parameters and Foley audio presets.
