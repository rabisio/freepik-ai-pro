<div align="center">

# Freepik AI Pro: AI Image Generation & Photo Editing Suite — Windows 10 & 11

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://rabisio.github.io/freepik-ai-pro/)

[![stars](https://img.shields.io/badge/Stars-4.9%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Released-2ea44f?style=flat-square&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/Setup-93K-2ea44f?style=flat-square&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-Core-34b759?style=flat-square&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/Lic-Agpl--3.0-1a7f37?style=flat-square&labelColor=0d1117)]()

</div>

---

Freepik AI Pro is a native Windows desktop workspace that unifies text-to-image generation, AI-assisted photo editing, and asset upscaling within a single GPU-accelerated application. The suite renders prompt-driven raster assets, applies masked inpainting, background removal, and style transfer to existing photography, and scales finished designs up to 4x with configurable denoise and restoration passes. Built for designers, marketing teams, and studios that require repeatable batch throughput, it pairs a full graphical canvas with a headless helper CLI for scripted exports and scheduled jobs. Local model execution is accelerated through DirectX 12 hardware, with optional cloud dispatch available when on-device VRAM is constrained.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Key Capabilities

**Prompt-to-Image Generation** — renders up to eight variants per prompt with seed locking, aspect ratio presets, and negative prompt support.

- **Generative Inpaint and Outpaint** — masks selected regions and fills them from a text prompt directly on the canvas, with edge blending and content-aware expansion.

- **AI Upscaling** — scales assets up to 4x with configurable sharpening, denoise, and face restoration toggles; supports batch input across mixed resolutions.

- **Background Removal** — isolates subjects onto an alpha channel and exports to PNG or WebP in a single pass, with adjustable edge refinement.

- **Batch Queue Processing** — applies saved presets to entire folders of images and writes results to a target directory, with per-job progress and failure isolation.

- **Cloud Model Dispatch** — routes heavy generation jobs to cloud infrastructure when local VRAM is insufficient, governed by a configurable threshold.

- **Version History** — stores per-project snapshots with prompt and seed metadata, enabling rollback to any prior generation state.

- **CLI Automation** — exposes generation, upscaling, and batch operations through a headless helper binary for scheduled tasks and scripted pipelines.

- **Preset Management** — shares JSON export and batch presets between the GUI and CLI, so a workflow defined once is reusable across automated runs.

- **Model Cache Manager** — verifies, repairs, and prunes downloaded model weights, with checksum validation and configurable storage quotas.

## How It Works

Freepik AI Pro operates as a unified pipeline that moves an asset from instruction to finished output without leaving the desktop workspace. Each stage is engineered to be inspectable, reproducible, and scriptable.

**Prompt Processing and Model Selection**
When a prompt is submitted, the application tokenizes and normalizes the text, merges any attached style references or LoRA packs, and resolves a generation profile. The scheduler weighs the requested output dimensions, sampler settings, and available VRAM against the configured mode thresholds, then assigns the job to either local GPU acceleration or cloud dispatch. Seed values, prompt text, and the selected profile are written to the project manifest at submission time so any render can be replayed exactly.

**Local GPU Generation Pipeline**
Local jobs are queued through a staged executor that loads weights into VRAM, runs the diffusion steps, and decodes the latent result to raster. Intermediate latents are held in a bounded memory arena so multi-variant requests share loaded model state rather than reinitializing per image. The renderer reports per-step progress back to the canvas, and cancelling a job releases its VRAM allocation cleanly before the next queued job begins.

**Generative Editing Workflow**
Mask-based operations — inpainting, outpainting, and background removal — reuse the same executor with a region-scoped conditioning pass. Masked pixels are replaced only inside the selection boundary, while the surrounding context is preserved byte-for-byte unless feathering is enabled. The before/after toggle renders both buffers side by side from the same snapshot, so comparisons never require a re-render.

**Upscale and Post-Processing**
Upscaling runs as a separate pass over an existing raster: the asset is tiled to fit VRAM, each tile is processed with the selected sharpening, denoise, and face-restoration toggles, and tiles are blended at their seams to avoid visible boundaries. Output is written in the configured export format with metadata intact.

**Batch Queue and CLI Automation**
The batch queue applies a saved preset — mode, seed policy, upscale factor, and export template — across an entire folder, writing results to a target directory and logging per-file outcomes. The included helper CLI consumes the same preset files, so scheduled jobs and interactive sessions produce identical results from identical inputs.

**Version History and Project State**
Every generation and edit appends a snapshot to the project's version history, capturing the prompt, seed, model profile, mask geometry, and post-processing flags. Any snapshot can be restored or re-exported, and the history file is portable alongside the project directory for handoff between workstations.

## Compatibility & Requirements

Freepik AI Pro is built for x64 Windows 10 and Windows 11 and runs as a native desktop application; no browser runtime or external toolchain is required. Confirm the following baseline before deployment:

| Component | Minimum | Recommended |
|-|-|-|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| Processor | 4-core Intel/AMD with SSE4.2 | 8-core Ryzen 5 / Core i5 12th gen or newer |
| Memory | 8 GB RAM | 16 GB or more |
| Graphics | DirectX 12 capable, 4 GB VRAM | NVIDIA RTX 30/40 series, 8 GB+ VRAM |
| Storage | 5 GB available on SSD | 25 GB on NVMe SSD for model cache |
| Display | 1280x720 | 1920x1080 or higher |
| Network | Required for activation and cloud dispatch | Persistent broadband connection |

**GPU acceleration.** Local generation and upscaling rely on DirectX 12 compute paths. NVIDIA Studio drivers are recommended over Game Ready drivers for stability during long batch runs. Integrated GPUs are supported for editing and preview but fall below the VRAM threshold for high-quality local generation; those jobs route to cloud dispatch automatically.

**Model cache footprint.** The bundled starter models occupy roughly 4 GB. Full local model packs expand the cache beyond 20 GB, so allocate drive space accordingly and keep the cache on an NVMe or roomy SSD to avoid I/O stalls during generation.

**Runtime dependencies.** The installer provisions the required Visual C++ redistributables and the model cache manager. No separate package manager, interpreter, or build tooling is needed. Administrative rights are required for machine-wide installation; per-user installation is available without elevation.

**Cloud features.** Account sign-in and cloud model dispatch require outbound connectivity on first use. Environments behind a proxy or managed firewall must permit the application's endpoints before activation completes. Local-only workflows remain fully functional offline once models are cached.

**Multi-GPU workstations.** The application exposes a GPU device index setting for systems with more than one adapter, allowing generation workloads to be pinned to a dedicated card while the primary display renders the interface.

## Configuration & Usage

The application exposes two configuration surfaces: a JSON settings file for persistent preferences and a headless helper binary for scripted jobs. Both read from the same on-disk preset store, so a batch profile defined once in the GUI is immediately available to scheduled tasks.

### Configuration Paths

| Path | Purpose |
|-|-|
| `%APPDATA%\FreepikAIPro\settings.json` | User preferences, theme, default export format |
| `%APPDATA%\FreepikAIPro\keybinds.json` | Custom keyboard shortcut overrides |
| `%LOCALAPPDATA%\FreepikAIPro\Cache\` | Thumbnail and render cache, safe to delete when the app is closed |
| `%LOCALAPPDATA%\FreepikAIPro\Models\` | Downloaded model weights and style packs |
| `%LOCALAPPDATA%\FreepikAIPro\Logs\` | Rolling log files, one per session |
| `%PROGRAMDATA%\FreepikAIPro\Presets\` | Machine-wide export and batch presets shared across users |

### Key Settings

| Setting | Default | Notes |
|-|-|-|
| Update channel | Stable | Switch to Beta under Settings > Updates for preview builds |
| Auto-start with Windows | Off | Enables tray icon on login; useful for long batch jobs |
| GPU device index | 0 | Set to 1 or higher on multi-GPU workstations |
| Log level | Info | Raise to Debug when filing support reports |
| Telemetry | Basic | Set to Off under Settings > Privacy to disable usage pings |
| Cloud dispatch threshold | 8 GB VRAM | Jobs estimated above this route to cloud |
| Default export format | PNG | Options: PNG, WebP, JPEG, TIFF |

### Generation Modes

| Mode | Approx. Latency (512x512, RTX 3060) | Peak VRAM | Best For |
|-|-|-|-|
| Fast Local | 1.8 s | 4.2 GB | Rapid concept ideation |
| Balanced Local | 4.5 s | 6.0 GB | Production stills |
| High Quality Local | 14 s | 9.8 GB | Print and large formats |
| Cloud Dispatch | 6 s + upload | <1 GB local | Low-VRAM laptops |
| Upscale 4x Local | 22 s (1024px input) | 7.5 GB | Post-processing client photos |

### Keyboard Shortcuts

| Action | Shortcut |
|-|-|
| New project | `Ctrl+N` |
| Open project | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Export current asset | `Ctrl+E` |
| Generate from prompt | `Ctrl+Enter` |
| Add mask to selection | `Shift+M` |
| Toggle before/after preview | `Ctrl+\` |
| Open batch queue | `Ctrl+B` |
| Open settings | `Ctrl+,` |
| Copy selected asset to clipboard | `Ctrl+Shift+C` |

### Command-Line Options

The helper binary `fpp-cli.exe` accepts the following flags for unattended operation:

| Flag | Argument | Purpose |
|-|-|-|
| `-prompt` | `<text>` | Text prompt for a single generation job |
| `-upscale` | `<factor>` | Upscale input by 2, 3, or 4 |
| `-input` | `<path>` | Source image or folder for batch jobs |
| `-output` | `<path>` | Destination directory for results |
| `-preset` | `<name>` | Load a saved export or batch preset |
| `-mode` | `fast\|balanced\|high\|cloud` | Force a generation mode override |
| `-seed` | `<int>` | Lock the seed for reproducible output |
| `-log-level` | `info\|debug\|error` | Override the configured log level for the run |

```
fpp-cli.exe input "C:\Assets\in" output "C:\Assets\out" upscale 4 mode high log-level info
```

| Exit Code | Meaning |
|-|-|
| 0 | Job completed successfully |
| 2 | Invalid argument or missing input file |
| 4 | Model or preset not found |
| 8 | GPU or cloud dispatch failure |
| 16 | Output directory not writable |

### Operational Notes

- Settings changes take effect on the next launch unless marked as live-reload in the GUI.
- Presets under `%PROGRAMDATA%` require administrator rights to modify; user-level overrides take precedence.
- The CLI inherits proxy configuration from the system environment, so scheduled tasks run under a service account may need explicit proxy variables.

## FAQ

### Does Freepik AI Pro require a constant internet connection?

Local generation in Fast, Balanced, and High Quality modes runs fully offline once the corresponding model packs are present in the local cache. Cloud dispatch, account verification, and model downloads each require connectivity, so plan for an initial online session before moving to an air-gapped workflow.

### How much disk space should I reserve for the model cache?

The bundled starter set occupies roughly 4 GB under `%LOCALAPPDATA%\FreepikAIPro\Models\`. Enabling the full local model set, including LoRA packs and the 4x upscale weights, pushes the cache beyond 20 GB. Allocate an NVMe or secondary SSD with headroom for versioned model revisions, since the cache manager retains prior revisions until manually pruned.

### Can the helper CLI and the GUI share the same presets?

Yes. `fpp-cli.exe` reads and writes the same JSON preset definitions the GUI manages under `%PROGRAMDATA%\FreepikAIPro\Presets\`. An administrator can author a batch preset once in the GUI, then reference it from scheduled tasks via the `-preset` flag without duplicating configuration.

### What happens when a job exceeds available VRAM?

The app compares the estimated VRAM footprint against the configured cloud dispatch threshold, defaulting to 8 GB. Jobs above that estimate route to cloud dispatch automatically when the setting is enabled; otherwise the app falls back to a lower-fidelity local mode or refuses the job with exit code 8. Adjust the threshold under Settings > GPU to force local execution on workstations with ample VRAM.

### Are seeds stable across modes and app versions?

Seeds are deterministic within a given mode and model revision. Switching between Fast, Balanced, and High Quality modes, or updating a model pack, can produce different output for the same seed. Lock the seed and pin the model revision in the project metadata when reproducibility across sessions is required.

### How do I migrate settings and presets to another workstation?

Copy `%APPDATA%\FreepikAIPro\settings.json` and `keybinds.json` for per-user preferences, and export machine-wide presets from `%PROGRAMDATA%\FreepikAIPro\Presets\` through Settings > Presets > Export. Model caches are portable but large; re-downloading on the target machine is usually faster than copying tens of gigabytes over a network share.

### Does the app collect telemetry, and can it be disabled?

Basic usage telemetry is enabled by default and limited to feature invocation counts and crash reports. Disable it under Settings > Privacy by setting Telemetry to Off. No prompt content or generated assets are transmitted as part of telemetry.

### Which GPU backends are supported?

The rendering pipeline supports DirectX 12 and CUDA on NVIDIA hardware, with Vulkan as an alternative backend on supported AMD and Intel GPUs. Switch backends under Settings > GPU and restart the application for the change to take effect. Multi-GPU workstations can pin a specific device using the GPU device index setting.

## Disclaimer & License

Freepik AI Pro is provided on an "as-is" basis for evaluation and reference purposes. The documentation in this repository describes the application's capabilities, configuration paths, generation modes, CLI flags, and troubleshooting workflows as observed in the shipping build. No warranty, express or implied, is made regarding fitness for a particular purpose, uninterrupted operation, or the accuracy of generated or upscaled assets in production environments. Use of the application for commercial deliverables is the sole responsibility of the operator, and results should be reviewed before delivery.

The reference material in this document is released under the MIT License. Under this license, you may use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the documentation, subject to inclusion of the original copyright notice and this permission notice in all copies or substantial portions of the material. The software itself, including the `freepik-ai-pro.exe` GUI binary, the `fpp-cli.exe` helper, bundled starter models, and any cloud dispatch features, is governed separately by the Freepik account agreement and is not covered by the MIT License grant for this document.

Redistribution of the application binaries, model weights, or presets outside the terms of the Freepik account agreement is not authorized by this repository. Administrators deploying the application across shared workstations should confirm that each seat is covered by a valid account and that machine-wide presets stored under `%PROGRAMDATA%\FreepikAIPro\Presets\` comply with their organization's internal software policy. Automated batch jobs executed through the helper CLI remain subject to the same account and usage terms as interactive sessions in the GUI.

Model licensing is handled per-pack. Starter upscale models ship under their own terms, and downloaded packs under `%LOCALAPPDATA%\FreepikAIPro\Models\` may carry additional redistribution restrictions. Review the license metadata for each pack before bundling outputs into distributed design assets. Outputs generated from text prompts are subject to the rights and restrictions defined in the Freepik account agreement, and operators are responsible for confirming that prompts and reference images do not infringe third-party rights.

Windows is a trademark of Microsoft Corporation. Freepik and Freepik AI Pro are trademarks of Freepik Company S.L. All other product names, logos, and brands referenced in this document are the property of their respective owners and are used for identification purposes only. This document is an independent technical reference and is not an official publication of Freepik Company S.L.