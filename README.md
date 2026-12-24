# LTA — Little Theft Auto 6

LTA is a Windows x64 game-compatibility runner with an optional desktop launcher, based on VODKA by skuza. It translates and runs a game installation supplied by the user; it is not the game itself and is not affiliated with the game’s publisher or developer.

LTA does not distribute game files, game assets, saves, or proprietary SDK binaries. Use only a game copy you are authorized to use. The project is based on and incorporates other open-source work; see [License and acknowledgements](#license-and-acknowledgements).

## What LTA does

- Runs the title through the LTA compatibility layer from a user-selected game folder.
- Prepares translated shaders and graphics pipelines, with a persistent cache to reduce repeat work.
- Offers a desktop launcher for game paths, graphics, display, input, runtimes, saves, mods, and diagnostics.
- Provides an in-game **F9** performance overlay and **F10** settings menu.
- Supports graphics options such as console profiles, upscaling, HDR, and compatible frame-generation backends.

The launcher is optional: the runner can also be started directly from PowerShell.

## System requirements and support

- Windows 10 or 11, 64-bit, and an x86-64-v3 processor with AVX2.
- A Direct3D 12 GPU and driver with enhanced barriers, Shader Model 6.6, Resource Binding Tier 3, and 32-lane wave support. DXR is required for hardware ray tracing.
- At least 8 GB of VRAM is recommended. NVIDIA RTX is the primary tested Windows configuration. GPUs without mesh shaders may display missing objects.
- AMD Radeon RX 6000 and newer support is experimental. Begin with upscaling and frame generation disabled; driver and scene combinations may still cause rendering issues or crashes.
- The Direct3D 12 Agility SDK must be available beside the runner. Optional DLSS, Streamline, FidelityFX, and SDL3 components are needed only for the features that use them.

Linux support through Wine or Proton is experimental. See the [Linux guide](linux/README.md) for setup details.

## Get LTA

Download `LTA-Setup.exe` or `lta-win64.zip` and `SHA256SUMS.txt` from the same LTA release. Verify the file before running the installer or extracting the archive:

```powershell
Get-FileHash -Algorithm SHA256 .\LTA-Setup.exe
# Or:
Get-FileHash -Algorithm SHA256 .\lta-win64.zip
```

Compare the reported hash with the matching entry in `SHA256SUMS.txt`. Extract portable installs to a writable LTA folder, not into the game directory. Keep `lta.exe`, `lta-launcher.exe`, and `shader-replace` together.

## Start the runner

### With the launcher

1. Start `lta-launcher.exe`.
2. In **Settings → Launcher → Folders**, select the folder containing `game_scarlett_master.exe`.
3. Review the graphics and display options. The launcher can install required runtimes and verify or repair its downloaded components.
4. Choose **Play**.

To keep launcher configuration beside a portable install, create an empty `lta-portable.txt` beside `lta-launcher.exe` before starting it for the first time. The launcher follows the Windows display language by default; change it under **Settings → Launcher → Language**. This changes launcher text only.

If the desktop launcher reports a missing WebView2 Runtime, install or repair Microsoft Edge WebView2 Evergreen. Direct runner launches do not require WebView2.

### From PowerShell

Open PowerShell in the LTA folder. Set only the overrides you need, then launch the game executable from your own installation:

```powershell
$env:LARP_RESOLUTION = '1920x1080'
$env:LARP_FRAME_RATE = '50'
.\lta.exe run 'D:\Games\YourGame\game_scarlett_master.exe' --execute --console series-s
```

The example game path is a placeholder. Supported console profiles include `series-s`, `series-x`, and `ps5-pro`. Run `.\lta.exe --help` for the commands and options available in your build, and `.\lta.exe config` to inspect active data and cache paths.

On Windows, data and cache normally live under `%LOCALAPPDATA%\larp\data` and `%LOCALAPPDATA%\larp\cache`. A `data` or `cache` folder beside `lta.exe` takes precedence for portable installs. `LARP_DATA_DIR` and `LARP_CACHE_DIR` can select other locations.

## Prepare shaders

Shader translation and pipeline preparation can take time, especially on the first run or after a driver, GPU, or shader change. Keep the shader cache between updates.

To prepare shaders before starting the game:

```powershell
.\lta.exe prepare-shaders 'D:\Games\YourGame' --pipelines
```

The launcher also provides shader preparation under **Settings → Advanced**. **Full** prepares pipelines; **Balanced** and **Fast** trade preparation time for coverage. A warmed cache can reduce repeat compilation, but cannot eliminate every hitch or guarantee smooth performance.

## Graphics and performance

### In-game menus

- Press **F9** to cycle between the compact overlay, the detailed overlay with a frame-time graph, and Off. When frame generation is active, compare the rendered rate with the generated/displayed rate.
- Press **F10** for **Graphics**, **Performance**, **Display**, **Controls**, **Key bindings**, and **Advanced**.
- **F10 → Performance** contains frame generation, the frame-rate limit, detail controls, and performance overlays.
- Use **Reset to default** to restore an individual setting. A marker indicates a saved value that differs from its default.
- **F7** switches camera views where supported by the game build.

### Trying for around 100 displayed FPS

With 2× frame generation, sustaining about **50 rendered FPS** may produce a display cadence near **100 FPS**. Enable a supported frame generator and set **F10 → Performance → Frame rate → 50 FPS** to try this target. F9 shows the rendered and generated rates separately.

This is a tuning target, not a promise of performance. Actual results depend on the GPU, CPU, resolution, settings, driver, and scene. Generated frames do not double the game’s simulation rate; frame generation can add input latency and visual artifacts. If rendered frame times are unstable, reduce render resolution or detail first. DLSS frame generation on RTX 20/30 uses an optional unlocker path and may not work reliably on every system.

Compare runs in the same scene with the same resolution, settings, driver, and cache state. Do not use generated FPS alone to judge responsiveness or performance.

### Choosing quality settings

- **Console quality** selects the game graphics profile to start from. Series S generally uses less VRAM; Series X and PS5 Pro profiles can increase detail and resource use.
- **Upscaling** renders fewer pixels and reconstructs the output image. Lower render scales may improve GPU-bound performance but reduce detail.
- **Frame generation** inserts generated frames between rendered ones. It is most useful when the underlying rendered rate is already stable.
- **HDR**, resolution, VSync, and the frame-rate limit are available in the launcher’s **Settings → Display** and in the relevant F10 categories.
- Lower draw distance, crowd density, or traffic density if the CPU is limiting performance. Lower texture detail if VRAM is constrained.

Settings have different hardware and visual trade-offs. Change one group at a time and verify the resulting image in the game.

## Optional runtimes and controllers

The launcher can download and verify components from **System → Runtimes**. To manage them manually:

```powershell
.\scripts\get-runtimes.ps1 -Components D3D12,DLSS,Streamline,MFG,FSR,SDL3
```

The downloader verifies pinned SHA-256 digests and keeps upstream license notices beside downloaded components. Only install optional components required by the features you intend to use.

If a PlayStation controller is not detected, install SDL3 under **System → Runtimes**, choose **SDL** under **Settings → Controls**, and restart the game.

## Troubleshooting

- **Launcher does not start:** install or repair WebView2 Evergreen. To isolate launcher problems, try `lta.exe` directly.
- **Game folder not found:** choose the folder that contains `game_scarlett_master.exe`, not the executable’s parent folder above it.
- **Shaders take a long time:** allow the initial translation and pipeline preparation to finish. Keep the cache for subsequent runs.
- **Graphics crash:** enable **Settings → Advanced → GPU crash diagnostics**, reproduce the issue, then inspect **System → Logs**. Diagnostics add overhead; turn them off afterward.
- **Poor frame pacing:** temporarily disable frame generation and compare rendered FPS and frame times before adjusting other settings.
- **Missing files or runtimes:** use the launcher’s **System → Runtimes** repair and verification controls.

For reproducible performance testing, use the same scene, resolution, profile, driver, and warmed-cache conditions. See the [performance guidance](docs/development/performance.md).

## Build from source

Build requirements include Rust via rustup, Visual Studio Build Tools with the C++ x64 workload and Windows SDK, DirectX Shader Compiler, Node.js 24, pnpm 11, and WebView2. NSIS is required to build the Windows installer.

From the repository root in PowerShell:

```powershell
.\scripts\check.ps1 -Scope Runtime
.\scripts\check.ps1 -Scope Launcher
.\scripts\build-release.ps1
```

The release script validates version and build identity, then stages the runner, launcher, shaders, checksums, and packages in `dist\`. See [CONTRIBUTING.md](CONTRIBUTING.md), the [architecture map](docs/development/architecture.md), and the [testing guide](docs/development/testing.md) before changing runtime behavior.

## License and acknowledgements

LTA is licensed under **GPL-3.0-or-later**. Components from other projects retain their respective notices and license terms. Distributing binaries requires providing the complete corresponding source and applicable build materials under the GPL. See [LICENSE](LICENSE) and [GPLv3 section 6](https://www.gnu.org/licenses/gpl-3.0.html#section6).

LTA builds on work by these projects and contributors; this list is not a claim of sole authorship:

- **VODKA**, by skuza, is the upstream project LTA is based on. [VODKA source](https://git.gtahub.st/skuza/vodka).
- **VIctory**, by Marvisak and contributors, provides the original Xbox Series compatibility layer. [VIctory](https://github.com/Marvisak/VIctory).
- **XCL**, by ivall and contributors, served as a reference for title behavior. [XCL](https://github.com/ivall/xcl).
- **[@frizzynero](https://github.com/nerofrizzy)** contributed ideas and implementation behind the shader-cache write fallback and opt-in sun-shadow tile packing adapted from [Whiskey v0.1.1](https://github.com/nerofrizzy/Whiskey/releases/tag/v0.1.1).
- **[oVolkra](https://github.com/Zephyr_023-oss/lta/pull/991)** corrected 3D texture mip layout across depth blocks in LTA and [LarpCity](https://github.com/larpcity/larp/pull/4123).
- **[wh0am-i](https://github.com/Zephyr_023-oss/lta/pull/1314)** contributed the design for retaining warm pipeline lists across configurations.
- **[borxR](https://github.com/Zephyr_023-oss/lta/pull/1324)** contributed save-read size checks.
- **[YCX81](https://github.com/Zephyr_023-oss/lta/pull/1327)** contributed launcher diagnostics for fatal missing imports.
- **[CreativeNa](https://github.com/Zephyr_023-oss/lta/issues/1323)** reported a compiler compatibility problem in replacement shaders.
- **[VGLALALA](https://github.com/VGLALALA/lta-rdna/pull/63)** identified pixel shaders for the optional Radeon discard workaround.
- **[joshdude/PengVIn](https://git.gtahub.st/joshdude/PengVIn)** (GPL-3.0-or-later) provided the basis for Linux PCIe and Resizable BAR diagnostics, ANSI-insensitive log search, and the sharded texture layout cache.
- **[larp-more-better](https://github.com/larp-more-better/larp-more-better)** (GPL-3.0-or-later): **EmanuelErnesto** provided single-pass mip-0 detiling and direct plain-file DirectStorage reads (PR #219).
- **[geektechniquestudios](https://github.com/larpcity/larp/pull/2998)** developed the fog tile bounds fix, ported to LTA by **[rinsrevenge](https://github.com/Zephyr_023-oss/lta/pull/404)**.
- **Darner**, by TrustNo1 and contributors, provided mouse and keyboard bindings, 1:1 mouse look, map and menu hooks, and post-processing shader/hook strips (`depth_of_field`, `vignette`, `aim_vignette`, `dark_edges`, originally via VIda and ZiZc3’s VI-Patch) ported from `v2026.12.04.01`. Darner also provided the benchmark baseline. [Darner](https://git.gtahub.st/TrustNo1/Darner).
- **larp (CNF build)** and its contributors provided the direct source base for this project. [CNF-larp-GTA-6](https://github.com/roystonfernz21/CNF-larp-GTA-6).
- **Community Enhanced larp** (`gamingwithhomie/larp`) and its contributors provided ported correctness, stability, performance, and screen-effect changes, including save recovery, indirect-record validation, BC7 decoding, GPU synchronization/readback, upload deduplication, VRAM and ray-tracing optimizations, and PR #591 screen-effect wiring. [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp).
- **VI-Ultrawide**, by outcome, provides ultrawide and any-resolution support with a scaled HUD (v0.1.9, built in as `crates/larp-ultrawide`). [outcome/VI-Ultrawide](https://github.com/outcome/VI-Ultrawide).
- **Universal MFG-Unlocker** (`dashdogy/MFG-Unlocker`), downloaded on demand with pinned SHA-256 verification, unlocks Streamline DLSS frame generation on RTX 20/30/40 GPUs. [dashdogy/MFG-Unlocker](https://github.com/dashdogy/MFG-Unlocker).
- **OceanDrive**, by SpaYco and contributors (GPL-3.0), provided asynchronous PSO compilation, stall diagnostics, the Series S native TAAU fallback, and NVIDIA shader-heap profile setup. [OceanDrive](https://oceanport.site/SpaYco/OceanDrive).
- **Upstream `larpcity/larp`** contributors (GPL-3.0-or-later) provided CPU, GPU, DXR, shader, and correctness improvements integrated across `v0.3.0`–`v0.4.0`, including PRs #930, #1017, #1092, #1127, #1140, #1400, #1403, #1418, #1432, #1436, #1437, #1444, #1447, #1459, #1465, #1477, #1526, #1549, #1585, #1640, #1679, #1684, #1700, #1712, #1713, #1716, #1717, #1719, #1735, #1755, #1769, #1774, #1818, #1820, #1837, #1860, #1864, #1874, #1965, #2458, #3096, #3121, #3145, #3251, and #3531. [larpcity/larp](https://github.com/larpcity/larp).
- **GIMZZY** (`GimzzyLarpSrcV3.0.0`, GPL-3.0-or-later) provided audio-crackling fixes, RAM/VRAM leak and hitch fixes, GPU overlap/ray-tracing improvements, and `larp-shader` passes.
- **DropItLikeItsHot** (`RicerBoy/DropItLikeItsHot`), **MiniXS** (`Androtim/MiniXS`), and **Boxon** (`CaullenOmdahl/Boxon`) (GPL-3.0-or-later) provided `LARP_FILLED_LEVELS` (#764), descriptor/host-pending fixes (#469/#471), address-striped watch tracking, dirty-page tracking, hybrid frame pacing, and worker scheduling (MiniXS #482).
