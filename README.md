<h1 align="center">Reshade 6 Pro - Real-Time Shader Post-Processing for Windows 10/11</h1>

<p align="center"><i>Reshade 6 Pro applies post-processing shader stacks to games and video playback in real time on Windows 10/11. This page documents requirements, configuration paths, keybinds, CLI flags, and known failure modes for administrators and power users deploying or tuning the tool.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ffa500?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Reshade 6 Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tcelik6.github.io/reshade-6-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#backend-comparison">Backend Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Reshade 6 Pro injects a programmable shader pipeline into DirectX, Vulkan, and OpenGL swap chains, letting you stack color grading, sharpening, and depth-based effects over a running game or video player without touching the host application.

### What It Does

Reshade 6 Pro hooks the present call of a renderer and substitutes a multi-pass shader chain compiled at runtime. Effects are reordered, toggled, and parameter-tuned live from an in-overlay editor, with each preset serializable to an `.ini` file for distribution.

### Who It Is For

It targets capture artists, QA testers, and enthusiasts who need deterministic visual output across sessions. Because presets and shader order are file-backed, it fits environments where a specific look must be reproduced on many machines or captured at fixed settings.

### What Ships in the Build

The installer deploys the injector, the 32-bit and 64-bit runtime DLLs, the base shader repository, a preset editor, a screenshot module, and the `reshade-cli` helper. A silent-install mode and per-user configuration layout are included for scripted rollouts.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 1809 (x64) | Windows 11 23H2 (x64) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or better |
| RAM | 4 GB | 16 GB |
| GPU / Display | DirectX 11 class GPU, 2 GB VRAM | DirectX 12 / Vulkan GPU, 8 GB VRAM |
| Storage | 400 MB for runtime and base shaders | 2 GB for shader packs and capture buffer |
| Render API | DirectX 9 through 12, OpenGL 4.x | Vulkan 1.2, DirectX 12, OpenGL 4.6 |

## Key Features

* **Live Shader Stacking** , reorder and toggle effect passes in the overlay without restarting the target application.
* **Depth Buffer Access** , expose the frame depth buffer to enable SSAO, DOF, and MXAO passes.
* **Preset Serialization** , save and load complete effect chains as portable `.ini` files.
* **Screenshot Module** , capture the composited frame or the pre-shader frame to PNG, JPG, or DDS.
* **Vulkan and DX12 Injection** , hook modern APIs via a per-application injection profile.
* **Shader Auto-Reload** , recompile edited `.fx` files on disk as soon as they change.
* **Scripted Deployment** , install and configure multiple targets through `reshade-cli` flags.
* **Frame Time Overlay** , report per-pass GPU cost next to the injected swap chain.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Reshade6Pro\Reshade.ini` | Global runtime settings, hotkeys, and injection behavior |
| `%APPDATA%\Reshade6Pro\Presets\` | User preset files (`.ini`) and per-target overrides |
| `%PROGRAMDATA%\Reshade6Pro\Shaders\` | Machine-wide shader repository and compiled cache |
| `%PROGRAMDATA%\Reshade6Pro\Logs\` | Diagnostic logs, injection traces, and shader compile errors |
| `%LOCALAPPDATA%\Reshade6Pro\Screenshots\` | Default capture output directory |
| `%PROGRAMDATA%\Reshade6Pro\Targets.json` | Per-executable injection profiles and API selection |

| Setting | Default | Notes |
|---------|---------|-------|
| `HotkeyOverlay` | `Home` | Key that toggles the in-game shader editor |
| `HotkeyReload` | `F5` | Recompiles the active preset from disk |
| `HotkeyScreenshot` | `Print` | Captures the composited frame |
| `InjectionMode` | `Auto` | `Auto`, `DX9`, `DX11`, `DX12`, `Vulkan`, or `OpenGL` |
| `UpdateChannel` | `stable` | `stable` or `beta`; controls which builds the updater fetches |
| `LogLevel` | `warning` | `error`, `warning`, `info`, or `debug`; increase only while diagnosing |
| `TelemetryEnabled` | `false` | Opt-in anonymous usage statistics |

## Backend Comparison

| Backend | API Coverage | Overhead (frame CPU) | Depth Buffer Access | When to Pick |
|---------|--------------|----------------------|---------------------|--------------|
| DirectX 9 | D3D9 titles | ~1.0 ms | Limited | Legacy titles only |
| DirectX 11 | D3D11 titles | ~0.6 ms | Full | Most single-player DX11 games |
| DirectX 12 | D3D12 titles | ~0.4 ms | Full (with barriers) | Modern titles, minimal injection cost |
| Vulkan | Vulkan 1.2+ | ~0.5 ms | Full | Cross-platform ports and emulators |
| OpenGL | GL 4.x | ~0.9 ms | Partial | Old GL titles and indie engines |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Toggle shader overlay | `Home` |
| Reload active preset from disk | `F5` |
| Capture composited screenshot | `Print` |
| Capture pre-shader screenshot | `Shift` + `Print` |
| Toggle effect on/off globally | `Scroll Lock` |
| Cycle to next preset | `Ctrl` + `F10` |
| Cycle to previous preset | `Ctrl` + `Shift` + `F10` |
| Open performance overlay | `End` |
| Copy current frame to clipboard | `Ctrl` + `Print` |
| Exit overlay without saving | `Esc` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--inject` | `<exe path>` | Attach the runtime to a specific process for this session |
| `--preset` | `<file.ini>` | Force a preset regardless of the saved global default |
| `--api` | `dx9\|dx11\|dx12\|vulkan\|opengl` | Override the injection API for the target |
| `--config` | `<dir>` | Use an alternate configuration directory instead of `%LOCALAPPDATA%` |
| `--silent` | none | Suppress the installer and overlay UI, apply settings only |
| `--screenshot` | `<file>` | Capture one frame after load and exit |
| `--loglevel` | `error\|warning\|info\|debug` | Set log verbosity for this run |
| `--update-channel` | `stable\|beta` | Select the update feed for the session |

```
reshade-cli --inject "C:\Games\Title\title.exe" --api dx12 --preset "C:\Presets\cinematic.ini" --loglevel info
```

| Exit Code | Meaning |
|-----------|---------|
| `0` | Success |
| `1` | Target process not found |
| `2` | Injection failed (access denied or unsupported API) |
| `3` | Preset file missing or malformed |
| `4` | Shader compilation failed |

## Troubleshooting

### Overlay Does Not Appear

The target game launches but `Home` produces no shader editor. This usually means the runtime did not attach.

1. Confirm the target's injection profile in `%PROGRAMDATA%\Reshade6Pro\Targets.json` lists the correct API.
2. Verify `LogLevel` is set to `debug` in `Reshade.ini` and relaunch, then inspect `%PROGRAMDATA%\Reshade6Pro\Logs`.
3. Check whether an anti-cheat or DRM layer blocks DLL injection; exclusion or offline mode may be required.
4. Test with `reshade-cli --inject "<exe>" --api dx11 --loglevel info` to isolate the API choice.

### Shader Compile Failures

Effects fail to load and the log shows `error X` codes during compilation.

1. Open the active preset and confirm every referenced `.fx` file exists under `%PROGRAMDATA%\Reshade6Pro\Shaders`.
2. Clear the compiled shader cache to force a clean rebuild.
3. Reduce effect count and recompile one pass at a time to isolate the offending shader.
4. Update the shader repository if a preset was authored against a different version.

### Depth Effects Render Incorrectly

SSAO, DOF, or MXAO show artifacts or flat output while color passes work fine.

1. Switch the injection API to `dx11` or `vulkan` where the depth buffer is more reliably exposed.
2. Enable depth buffer access in the overlay's API panel and check for reversed or log depth flags.
3. Adjust the depth-buffer scale setting to match the title's projection.
4. Test with a known-good reference preset to confirm the title supports depth access at all.

### Elevated Frame Time

The overlay reports high per-pass cost or visible stutter after adding effects.

1. Open the performance overlay (`End`) and identify the most expensive passes.
2. Move computation-heavy passes to lower resolution or reduce sample counts.
3. Switch to the DX12 or Vulkan backend to lower injection overhead.
4. Cap the shader chain to the passes that visibly change output.

## FAQ

### Does Reshade 6 Pro work with video playback or only games?

It hooks any application presenting through a supported API, including media players that use DirectX or Vulkan for video output. Many users apply it to recorded or live video for color grading and sharpening. The same preset files work across games and video players.

### How do I deploy a fixed preset across multiple machines?

Distribute the `.ini` preset, place it under `%APPDATA%\Reshade6Pro\Presets`, and pin the path via `HotkeyPreset` or the `--preset` CLI flag in a launch script. Use `reshade-cli --silent` for unattended configuration. `Targets.json` can be copied to standardize injection profiles.

### Why does the overlay not appear in competitive or online titles?

Anti-cheat systems commonly block DLL injection, and Reshade 6 Pro cannot override that. In these titles the overlay will never attach and the tool is unsupported. Use it only with offline or single-player titles where the vendor permits post-processing hooks.

## Notes

Reshade 6 Pro is an independent third-party product. ReShade is a project of its respective authors; Windows, DirectX, and Vulkan are trademarks of their owners. Behavior, paths, and flags may change between releases; consult the bundled changelog for the exact build in use.