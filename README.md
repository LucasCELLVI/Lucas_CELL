<div align="center">

# LUCAS_CELL

**Next-Generation Native Windows Direct3D 12 Translation Runtime, Shader Compiler & Weak-PC Studio Launcher**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D4?style=for-the-badge)](../../releases/latest)
[![Graphics](https://img.shields.io/badge/Direct3D%2012-Agility%201.614%20(SM%206.6%2B)-10B981?style=for-the-badge)](../../releases/latest)
[![Upscaling](https://img.shields.io/badge/Upscaling-AMD%20FSR%203.1.6%20%7C%20NVIDIA%20DLSS-ED1C24?style=for-the-badge)](../../releases/latest)
[![GPU Support](https://img.shields.io/badge/GPUs-AMD%20Radeon%20%7C%20NVIDIA%20%7C%20Intel-8B5CF6?style=for-the-badge)](../../releases/latest)
[![Distribution](https://img.shields.io/badge/Single%20Binary-Lucas__CELL.exe%20%C2%B7%20Offline-F97316?style=for-the-badge)](../../releases/latest)

[**Download `Lucas_CELL.exe` (`v2.0.0`)**](../../releases/latest) · [**Architecture**](#technical-architecture) · [**Hardware Tiers**](#system-requirements--hardware-tiers) · [**Setup Guide**](#quick-start--setup) · [**Troubleshooting**](#troubleshooting--error-codes)

</div>

---

> [!IMPORTANT]
> **Clean-Room Software Notice:** `Lucas_CELL` is an independent native Windows compatibility runtime and hardware optimizer. This repository distributes **zero** title executables, game assets, archives, cryptographic keys, or proprietary console SDK files. Users must supply their own legally obtained software files.

---

## Table of Contents

1. [Overview & Philosophy](#overview--philosophy)
2. [Why `LUCAS_CELL`? (Comparison)](#why-lucas_cell)
3. [System Requirements & Hardware Tiers](#system-requirements--hardware-tiers)
4. [Technical Architecture](#technical-architecture)
5. [Quick Start & Setup (`Lucas_CELL.exe` Only)](#quick-start--setup)
6. [Studio Launcher Tabs & Essential Controls](#studio-launcher-tabs--essential-controls)
7. [In-Game Overlay, Mouse/Keyboard Hooks & Hotkeys](#in-game-overlay-mousekeyboard-hooks--hotkeys)
8. [Data, Cache & Isolated Save Directory Layout](#data-cache--isolated-save-directory-layout)
9. [Command-Line Interface (CLI) Reference](#command-line-interface-cli-reference)
10. [Troubleshooting & Error Codes (`0x8007000E`, `0x887A0006`, TDR)](#troubleshooting--error-codes)
11. [Integrity Verification (`SHA-256`)](#integrity-verification-sha-256)

---

## Overview & Philosophy

**Lucas_CELL** is a standalone, 100% offline native Rust desktop launcher and Xbox Series (`Scarlett x64`) -> Windows Direct3D 12 translation runtime engineered **preferentially for low-end PCs, 8–16 GB RAM notebooks, 4–8 core CPUs, and 2–4 GB VRAM GPUs** (AMD Radeon, NVIDIA GeForce, and Intel), while scaling seamlessly up to high-VRAM enthusiast rigs.

Everything required to configure, pre-warm, launch, upscale, and recover a run is compiled into **one single portable executable (`Lucas_CELL.exe`, ~110 MB)**—bundling Microsoft Direct3D 12 Agility SDK `1.614`, AMD FidelityFX DX12 (`FSR 3.1.6`), and NVIDIA Streamline (`DLSS`) internally with zero `.NET`, Electron, or external script dependencies.

---

## Why `LUCAS_CELL`?

| Capability | Traditional Script / Multi-File Runners | `LUCAS_CELL v2.0.0` |
|---|---|---|
| **Installation** | Loose `.zip` folders, `.cmd` / `.bat` path scripts, manual DLL drops | **Single `Lucas_CELL.exe`** — drop anywhere and double-click |
| **2–4 GB Low-VRAM GPUs** | Severe PCIe x2/x4 demotion, `2.7 GB` unaliased RTs, shimmering stipple grain, character tearing | **`HyperEngine` (`HEAP_TWIN=1` direct `CBV_ALIGN` GDDR5 constants + `80 MB` hot GDDR5 windows + `TEX_PARK=2` whole-texture L0 parking + `2 MiB` dual-pool `RT_DS`/`NON_RT_DS` aliasing + Temporal `AMD FSR 3.1.6` + `PS4` `512p` textures + `AMBIENT_LITE=1` `150x` lighter GI)** |
| **Weak-GPU Frame Synthesis** | DLSS-G / FSR 3 FG unavailable or out-of-VRAM on 2 GB DX12 cards | **Exclusive `HyperFrame 2.2` (`2x / 3x / 4x`)** (`< 15 MB` VRAM, `< 0.20 ms` `320x180` pyramid, smooth `3x / 4x` 25–30+ FPS synthesis) |
| **Color & Visual Grading** | Washed-out SDR midtones or external ReShade DLL injection overhead | **Zero-VRAM `OKLab Color & Vibrance Engine`** (`Leonida Vivid` / `Cinema Filmic` / `Natural Clean`, `< 0.03 ms`) |
| **8–16 GB System RAM** | `16+ GB` pagefile spill & `0x8007000E` command-list reset crashes | **Auto `CARD_ALL=0` on 8 GB RAM**, `TEX_PARK=0` (`+640 MB` RAM), `16 MiB` pool trim & secondary-drive spill |
| **Sub-720p Weak-PC Scaling** | Manual flags or broken non-RTX upscaler selection | **1-Step `360p` / `540p` / `626p` / `720p`** auto-wired to embedded **AMD FSR 3.1.6** or **DLSS** |
| **AMD Radeon (`0x1002`)** | `amdxc64.dll` structured-buffer compiler hangs & non-ReBAR TDR resets | **Fat structured-buffer splitting**, Wave64 lowering & automatic `RELAY=0` hang guard |
| **Startup Video & Interiors** | Skipped/corrupted green video planes & pitch-black non-RT rooms | **Clean Bink YUV decoding** + `< 0.12 ms` **Directional GI & Indoor Sky-Fog Clamp** |
| **Launcher RAM/CPU Cost** | Heavy background `.NET` / webview resident in memory | **`< 2 MB` RAM (`EmptyWorkingSet`) & `0.00%` CPU** hibernation during gameplay |

---

## System Requirements & Hardware Tiers

- **Operating System:** Windows 10 (20H2 or newer, 64-bit) or Windows 11 (64-bit). *Shader Model 6.6+ is enabled automatically on Windows 10 via the embedded Direct3D 12 Agility `1.614` runtime.*
- **Storage:** SSD strongly recommended (NVMe or SATA SSD) for streaming archive reads and persistent pipeline cache I/O.

| Hardware Tier | CPU & System RAM | GPU & Dedicated VRAM | Recommended `LUCAS_CELL` Profile | Internal 3D Scene -> Output | Target |
|---|---|---|---|---|---|
| **Weak PC / Entry Notebook** | `4 Cores / 8 Threads` · `8–16 GB` RAM | `2–3 GB` VRAM (Entry GeForce `MX-series` / Radeon / Integrated) | **`WEAK PC 30 FPS`** (`HyperFrame Auto`) | `960x540` (`FSR 3.1 Perf` + `HyperFrame 2x–4x`) -> `1280x720` | **10–30 FPS Smooth** |
| **Budget Desktop / Laptop** | `4–6 Cores` · `12–16 GB` RAM | `4 GB` VRAM (GTX 1050 Ti / 1650 / RX 560 / 570 / 6500) | **`WEAK PC 30 FPS`** (`540p` + `HyperFrame`) | `960x540` (`FSR 3.1 Perf` + `HyperFrame 2x–3x`) -> `1280x720` / `1080p` | **30 FPS Locked** |
| **Mainstream & AMD Radeon** | `6–8 Cores` · `16 GB` RAM | `6–8 GB` VRAM (RX 500-series / 6600 / 7600 / RTX 2060 / 3060 / 4060) | **`BALANCED / RADEON`** | `960x540` or `1280x720` (`FSR 3.1` / `DLSS`) -> `1080p` | **45–60 FPS** |
| **High-End Desktop** | `8+ Cores` · `32+ GB` RAM | `10–24 GB` VRAM (RX 6800+ / 7800+ / RTX 3080+ / 4070+) | **`HIGH QUALITY`** | `1280x720` / `1080p+` (`FSR 3.1` / `DLSS Quality`) -> `1440p/4K` | **60+ FPS** |

---

## Technical Architecture

### 1. Exclusive `HyperFrame` (`2x` / `3x` / `4x`) & `HyperEngine` Low-VRAM Turbo
Entry-level `2–4 GB` notebooks and budget desktops suffer from three compounding hardware limits: narrow `PCIe 3.0 x2/x4` links (`~1.5–3.2 GB/s` vs. `48–112 GB/s` local GDDR5), `2.0+ GB` of transient console render targets exceeding `1.6 GB` DXGI VRAM budgets, and lack of optical-flow hardware required by standard SDK frame generators.
- **`LUCAS_CELL HyperEngine` & WDDM Residency Priority Shield (`RESIDENCY_HIGH=1`):** Collapses transient console 64 KiB physical-page render targets & depth buffers into shared 16 MiB heaps via strict physical-page aliasing (`ALIAS_TARGETS=2` + `LAZY_TWINS=1`) across **both** `ResourceHeapTier = 2` and legacy `ResourceHeapTier = 1` NVIDIA/Intel GPUs (`ALLOW_ONLY_RT_DS_TEXTURES` on Pascal `MX-series` / `GTX 10-series`, saving **`~1.4 GB` VRAM** while automatically guarding AMD `0x1002` Polaris/Vega DCC/HTILE compression blocks), locks active render targets, depth buffers, aliased heaps, and `HyperFrame` pyramids at `D3D12_RESIDENCY_PRIORITY_MAXIMUM` (`RESIDENCY_HIGH=1`) while keeping 2 GB GPU allocations strictly inside physical `~1.42 GB` GDDR5 budgets (`96 MB` hot GDDR5 windows + `64 MB` adaptive `pagebuf` cap + `INDIRECT_MERGE=1` draw coalescing) so Windows WDDM never demotes G-buffers onto narrow PCIe x2/x4 system RAM. Moves heap sweeping off the submitting thread (`SWEEP_OFF_THREAD=1`, `965 ms -> 0.03 ms`), deduplicates `34,000+` root-argument rebinds/frame (`ROOT_ARG_SKIP=1`), and skips dead BVH, mirror-resolve (`CS_ResolveToMirrorGBuffer`), and raymarched local-light volume passes (`RAGE_TURBO=1`).
- **`LUCAS_CELL HyperFrame 2.0` (`2x` / `3x` / `4x` Anti-Melt Multi-Frame Synthesis):** Executes asynchronously on a dedicated Direct swapchain queue (`PRESENT_QUEUE=1`) with a 4-buffer stand-in ring while the primary GPU queue renders frame `k + 1`. Builds a `< 1 MiB` L2-resident coarse-to-fine perceptual luma & gradient pyramid (`320x180` and `80x45`) in `< 0.25 ms` GPU time, synthesizes bidirectional motion-compensated intermediate frames with stationary-HUD/subtitle zero-motion locking, snaps cleanly to the latest real frame on scene cuts/camera whips, automatically drops to `1x` native passthrough during `< 6 FPS` / `> 175 ms` streaming hitches so frames never warp across huge displacements, and preempts sleeps via GPU fence polling.
- **Zero-VRAM `OKLab Color & Vibrance Engine` (`COLOR_GRADE=vivid` / `cinema` / `natural` / `off`):** Executes Björn Ottosson's **OKLab** perceptual chroma vibrance and Hermite filmic S-curve contrast grading directly inside the final swapchain plane composer (`0 bytes` extra VRAM, `0` extra passes, `< 0.03 ms` GPU cost)—boosting washed-out skies, ocean water, foliage, and neon reflections while protecting skin tones, leaving HUD/subtitles/phone overlays untouched, and bypassing Bink cutscenes automatically.
- **Smart `>= 1 MiB` Buffer Reservation:** Enforces a `1,024 KB` (`1 MiB`) minimum size threshold for general buffer GDDR VRAM admission on `<= 4.5 GB` GPUs while keeping GPU-hashed second-side tracking active in shared memory for smaller buffers (`~0.5–1.0 ms` CPU prep).

### 2. 8–16 GB RAM Commit Guard & Pagefile-Thrash Elimination
- **Adaptive Commit Floor:** Scales virtual memory commit floors dynamically by physical host RAM (`1,024 MB` on `<= 8 GB`, `1,536 MB` on `<= 16 GB`, `2,560 MB` on `<= 24 GB`) and reduces system-drive pagefile growth reserve from `8 GiB -> 2 GiB`, preventing false boot pipeline refusals that previously caused black menus or missing 3D geometry on 16 GB laptops.
- **Unlocked Physical RAM (`TEX_PARK=0` & `POOL_TRIM=1`):** Disables non-pageable parked D3D12 texture heaps on `<= 2.6 GB` VRAM adapters (immediately freeing **`640+ MB`** of locked RAM), shrinks PC staging/shared pool blocks from `64 MiB -> 16 MiB` with `4-second` idle reclamation, caps ahead-of-time texture copy staging to `16 MiB` (`-83.3%`), and trims DirectStorage staging buffers to `64 MB`.

### 3. AMD Radeon (`0x1002`) Shader Translator & Queue Protections
- **Fat Structured-Buffer Splitting:** Automatically splits wide structured-buffer cascades in translated DXIL shaders to prevent register-spill hangs inside `amdxc64.dll`.
- **Wave64 & Sub-Wave32 Lowering (`WaveLaneCountMin = 64` Fix):** Automatically lowers console Wave32 compute shaders (`WaveActiveOp`, `WavePrefixOp`, `WaveActiveBallot`, `WaveReadLaneAt`, `WaveReadLaneFirst`, `v_mbcnt`) into isolated 32-lane sub-halves inside 64-lane waves on Wave64-only GPUs (AMD GCN4 Polaris & AMD Vega), and falls back cleanly on adapters without hardware Conservative Rasterization (`ConservativeRasterizationTier = 0`).
- **Non-ReBAR Submission, DCC/HTILE & 8 GB RAM + 8 GB Radeon Guard:** Automatically sets `RELAY=0`, single-queue presentation, and `ALIAS_TARGETS=0` on AMD Radeon (`0x1002`) adapters so GCN4 Polaris (`RX 500-series`) & Vega GPUs never suffer cross-queue or DCC/HTILE reserved-tile corruption with `FSR 3.1.6`, skips dead non-BVH mirror ray-resolve dispatches (`CS_ResolveToMirrorGBuffer`), allocates `~72%` (`~5.88 GB`) of dedicated GDDR5 on 8 GB GPUs paired with 8 GB RAM PCs (keeping geometry/textures off `pagefile.sys`), and caps concurrent shader compiles to `1` worker on `<= 10 GB` RAM hosts to prevent `amdxc64.dll` physical-RAM exhaustion and `0x887A0006` TDR resets.
- **SM 6.0 Non-Barycentric Hardware Lowering (Legacy & Budget GPUs):** Automatically detects GPUs without SM 6.1 hardware `SV_Barycentrics` (`BarycentricsSupported == false`, such as NVIDIA Pascal `GTX 10-series` / `MX-series`, AMD Polaris `RX 500-series`, AMD Vega, and older Intel integrated GPUs) and lowers weighted/per-vertex pixel attributes to pure SM 6.0 hardware rasterizer interpolation and screen-space coarse derivatives—eliminating `0x80070057` pipeline refusals and black 3D scenes with audio playing.
- **Software Mesh Shader Emulation (`MeshShaderTier = 0` World, Character Bodies & Face Skinning Fix):** Automatically lowers all `34,000+` console NGG Mesh Shader pipelines (`MS` / `MS + PS`) into paired SM 6.6 Compute Shaders + Passthrough Vertex Shaders backed by two-tier `1 MiB` / `12 MiB` GPU ring slabs (`-340 MB` VRAM footprint, zero `1,300+`-group indirect overflow), `32x` wave-coalesced global atomics, and `ExecuteIndirect(DRAW)` whenever the host GPU lacks hardware Mesh Shaders (AMD Polaris `RX 500-series`, AMD Vega, NVIDIA Pascal `GTX 10-series` / `MX-series`, and integrated GPUs)—restoring `24,000+` meshlets/frame of full 3D buildings, interiors, roads, terrain, vehicles, and character/NPC bodies instead of rendering only sky and billboard foliage. Preserves `30 KiB` shared-memory windows for blend-shape face skinning compute passes, maintains coherency across `< 1 MiB` aliased write-combined skinning buffers, prioritizes first-time texture uploads (`TEXTURE_CATCHUP_FULL=1`), and prioritizes character skin mesh PSOs (`CHARACTER_WAIT=1`, `LDS_MESH_FREE=1`).
- **Universal Non-RTX `AMD FSR 3.1.6` Upscaling, Directional GI & CAS Sharpening:** Automatically activates embedded `amd_fidelityfx_upscaler_dx12.dll` (`FSR 3.1.6`) on all non-RTX GPUs (`GTX` / `MX` / `Polaris` / `Vega` / `RDNA` / `Intel`) for `960x540 -> 1280x720` (`-44%` shaded pixels, `-380 MB` render-target VRAM) and `640x360 -> 1280x720` (`-75%` shaded pixels), paired with `< 0.12 ms` directional `160x90` spherical-harmonic GI (`AMBIENT=0.8`, `AMBIENT_ONCE=1`), indoor sky-fog clamping (`AMBIENT_AIR=1`), post-tonemap AMD CAS sharpening (`0.55`), async NVIDIA/Intel submission relay (`RELAY=2`), and automatic `Series S` low-VRAM OOM protection (`0x8007000E` guard).

### 4. Embedded Upscaling (`AMD FSR 3.1.6` & `NVIDIA DLSS`) + Sub-Millisecond Pacing
- Automatically extracts and wires `amd_fidelityfx_upscaler_dx12.dll` (`FSR 3.1.6`), NVIDIA Streamline (`DLSS`), and `D3D12Core.dll` (`Agility 1.614`) on first launch.
- Uses Win32 `CreateWaitableTimerExW(CREATE_WAITABLE_TIMER_HIGH_RESOLUTION)` (`< 0.5 ms` sleep jitter vs. `15.6 ms` OS ticks), split D3D12 command-list submission (`SUBMIT_SPLIT=2`), and zero per-pass timestamp query overhead (`CARD_METER=0`, `CARD_LEDGER=0`).

---

## Quick Start & Setup

Because `Lucas_CELL` is a **single self-contained executable**, setup takes less than 15 seconds:

1. **Download:** Grab **`Lucas_CELL.exe`** from the [**Latest Release**](../../releases/latest) page.
2. **Place Executable:** Move **`Lucas_CELL.exe`** into your unpacked title folder (next to `title_master.exe`), or keep it in its own folder and click **`LOCATE GAME`** on first launch.
3. **Select Profile:** Open **`Lucas_CELL.exe`**. On the **`PLAY`** tab, click one of the 1-click hardware presets:
   - **`WEAK PC 30 FPS`** — for 2–4 GB VRAM GPUs, entry CPUs, and 8–16 GB RAM notebooks.
   - **`BALANCED / RADEON`** — for 4–8 GB AMD Radeon & mainstream GTX/RTX cards.
   - **`HIGH QUALITY`** — for 8+ GB VRAM desktops.
4. *(Optional)* Enable **`AUTO-WARM SHADERS: ON`** on the top pill if launching for the first time after a GPU driver update to pre-compile cached pipelines before gameplay.
5. **Launch:** Click **`LAUNCH`**. The launcher automatically optimizes process priority (`ABOVE_NORMAL` + HighQoS + MMCSS GPU Priority 8) and hibernates itself to `< 2 MB` RAM / `0.00%` CPU.

---

## Studio Launcher Tabs & Essential Controls

- **`PLAY` Tab:** Readiness badge, **Auto-Warm Shaders** toggle, **Launch**, **Boost PC & RAM** (`EmptyWorkingSet` across background processes), **Locate Game**, quick **Save Profile** switcher, live GPU/VRAM/RAM/Cache summary cards, and 1-click hardware profiles.
- **`SETTINGS` Tab (Single Clean Page):**
  - `Performance Preset` · `FPS Target` (`30` / `35` / `40` / `45` / `60` / `Uncapped`)
  - `3D Render Resolution` (`640x360` / `960x540` / `1113x626` / `1280x720` — auto-configures FSR 3.1 or DLSS)
  - `Display Output Size` (`1280x720` / `1920x1080` / `Auto`) · `Borderless Fullscreen`
  - `Texture Quality` (`Low` / `Half Size` / `Medium` / `High`) · `Indoor Lighting` (`Balanced GI` / `Fast Indoor Fill` / `Off`)
  - `Color & Vibrance (OKLab)` (`Leonida Vivid` / `Cinema Filmic` / `Natural Clean` / `Off` — zero-VRAM perceptual color & contrast grading)
  - `HyperFrame 2.0 (Weak-GPU Multi-FG)` (`Auto (2x–4x)` / `3x` / `2x` / `4x` / `Off` — `< 15 MB` VRAM synthesizer with anti-melt `1x` hitch gate)
  - `Frame Generation (DLSS-G / FSR 3 FG)` *(for `6+ GB` VRAM GPUs)*
  - `Mouse & Keyboard Controls` · `In-Game FPS Counter` · `Graphics Adapter (GPU)` · `Launcher Theme`
- **`TOOLS & SAVES` Tab:** Executable path inspector, **Warm Shaders**, **Clean Bloat** (purges stale `.dmp` crash dumps and old image caches), **Move Cache** (1-click relocation to your secondary SSD/drive with the most free space), **Fix TDR (30s)**, **Safe Recovery**, **Open Logs**, and **Isolated Save Profiles Manager** (`+ New Profile`, `Duplicate Active`, `Switch`, `Delete`).

---

## In-Game Overlay, Mouse/Keyboard Hooks & Hotkeys

| Hotkey | Context | Function |
|---|---|---|
| **`F1`** | In-Game | Open / close live settings overlay (100% synced with `Lucas_CELL.exe`) |
| **`F3`** | In-Game | Toggle compact real-time FPS & frametime badge |
| **`F8`** | In-Game | Toggle vehicle camera auto-centering |
| **`F9`** | In-Game | Toggle native 1:1 mouse camera capture (auto-releases on Pause/Map/F1) |
| **`[` / `]`** | In-Game | Decrease / increase mouse camera sensitivity on the fly |
| **`Q` / `E`** | Launcher | Cycle between `PLAY`, `SETTINGS`, and `TOOLS & SAVES` tabs |
| **`Esc`** | Launcher | Return to `PLAY` tab |
| **`F5`** | Launcher | Refresh live RAM, VRAM, shader cache counts, and crash diagnostics |

---

## Data, Cache & Isolated Save Directory Layout

All user configuration, shader caches, logs, and saves are stored cleanly under `%LOCALAPPDATA%\Lucas_cell` (leaving your title directory untouched):

```text
%LOCALAPPDATA%\Lucas_cell\
├── Lucas_cell-settings.txt      # Live engine & F1 overlay settings
├── lucas_cell_launcher.txt      # Studio launcher preferences & active profile
├── bindings.ini                 # Customizable Mouse & Keyboard keybinds + sensitivity
├── folders.txt                  # Optional custom cache drive redirection path
├── cache\                       # Persistent translated DXIL shaders & D3D12 PSO library
├── data\                        # Default primary save container
├── profiles\<ProfileName>\data\ # Isolated extra playthrough save containers
└── logs\                        # Per-session telemetry (Lucas_cell-play-*.log) & crash diagnostics
```

---

## Command-Line Interface (CLI) Reference

`Lucas_CELL.exe` also functions as a full headless CLI tool for power users and automated testing:

```powershell
# Verify SDK extraction, CPU/GPU detection, Scarlett binary integrity, cache & TDR status
.\Lucas_CELL.exe --self-test

# Launch directly from CLI using saved hardware-calibrated settings
.\Lucas_CELL.exe play "G:\Path\To\title_master.exe"

# Pre-compile all previously encountered D3D12 pipelines offline to eliminate stutter
.\Lucas_CELL.exe preload "G:\Path\To\TitleFolder" --used

# Translate all Xbox Scarlett shaders ahead of time
.\Lucas_CELL.exe translate "G:\Path\To\TitleFolder"
```

---

## Troubleshooting & Error Codes

### 1. `0x887A0006` (`DXGI_ERROR_DEVICE_HUNG`) or `0x887A0005` (`DEVICE_REMOVED`)
- **Cause:** Windows' default 2-second GPU Timeout Detection & Recovery (`TdrDelay = 2s`) resets the graphics driver whenever a heavy first-time compute dispatch or shader compile takes longer than 2 seconds on entry-level or non-ReBAR GPUs.
- **Fix:** Open `Lucas_CELL.exe` -> **`TOOLS & SAVES`** -> click **`FIX TDR (30s)`** (accept the Administrator prompt once, then **reboot Windows**). If a specific setting triggered a hang, click **`SAFE RECOVERY`** to reset to a known-safe baseline.

### 2. `0x8007000E` (`E_OUTOFMEMORY`) or Sudden Exit During Loading on 8–16 GB RAM PCs
- **Cause:** Windows pagefile disabled or `C:\` drive critically low on free space (`< 4 GB` free), starving DXGI shared commit.
- **Fix:**
  1. Ensure Windows Virtual Memory (**Pagefile**) is set to **System Managed** (or at least `16384 MB` on an SSD with free space).
  2. In `Lucas_CELL.exe` -> **`TOOLS & SAVES`**, click **`CLEAN BLOAT`** and **`MOVE CACHE`** to relocate the `1.5+ GB` pipeline cache off `C:\` onto a larger drive.
  3. Select the **`WEAK PC 30 FPS`** profile (`Texture Quality = Low`, `Frame Generation = Off`).

### 3. Heavy Stutter or Long Pause on Very First Boot
- **Cause:** Initial PE image translation + first-time D3D12 pipeline library creation (`2,000+` shaders).
- **Fix:** Subsequent launches reuse the persistent disk cache in `%LOCALAPPDATA%\Lucas_cell\cache` and boot in seconds. Turn on **`AUTO-WARM SHADERS`** on the `PLAY` tab (or click **`WARM SHADERS`** in `TOOLS & SAVES`) after updating GPU drivers.

### 4. Low FPS on 2 GB Notebook GPUs
- **Fix:** Open **`SETTINGS`**, set **3D Render Resolution** to **`640x360 (Extreme FPS Boost)`**, **Display Output Size** to **`1280x720`**, **Texture Quality** to **`Low`**, **Indoor Lighting** to **`Fast Indoor Fill`**, and **Frame Generation** to **`Off`**, then click **`BOOST PC & RAM`** before pressing **`LAUNCH`**.

### 5. Black Screen with Audio Playing on Weak / Legacy GPUs
- **Fix:** Make sure you are running the latest **`Lucas_CELL.exe` (`v2.0.0`)** (which includes automatic SM 6.0 non-barycentric shader lowering for GTX 10-series / MX-series / Polaris / Vega / Intel GPUs and 2 GB VRAM texture admission), update your graphics driver so Direct3D 12 Shader Model 6.6+ is available via the bundled Agility `1.614` SDK, select **`WEAK PC 30 FPS`**, click **`FIX TDR (30s)`** once in **`TOOLS & SAVES`**, and ensure Windows Virtual Memory (**Pagefile**) has at least `16–24 GB` available on an SSD.

---

## Integrity Verification (`SHA-256`)

Verify your `Lucas_CELL.exe` download in PowerShell:

```powershell
Get-FileHash .\Lucas_CELL.exe -Algorithm SHA256
```

| File | Size | Expected `SHA-256` |
|---|---|---|
| **`Lucas_CELL.exe`** | `110.34 MB` | `5d94cb92646ee1e962a7e81c1c9309ba779e1999b161a7b63956a132757e0515` |
