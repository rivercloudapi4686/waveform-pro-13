<h1 align="center">Waveform Pro 13 - Multitrack DAW and Music Production Suite on Windows 10/11</h1>

<p align="center"><i>Waveform Pro 13 is a multitrack audio workstation for Windows 10 and 11 used by producers, podcasters, and mix engineers. This page documents system requirements, configuration paths, keyboard shortcuts, CLI flags, and troubleshooting steps for the Windows build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Waveform Pro 13 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://rivercloudapi4686.github.io/waveform-pro-13/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Waveform Pro 13 combines linear multitrack recording, clip-based arranging, MIDI sequencing, and a built-in modular synth engine in a single Windows application. The sections below cover deployment details, config file locations, and runtime behavior for the Windows 10/11 build.

### What It Does

Waveform Pro 13 records and edits multitrack audio, hosts VST2/VST3 plug-ins, sequences MIDI, and renders finished mixes. Its internal synth engine (Collector) supports patch design without external plug-ins, and the arrangement view handles podcast and music sessions on the same timeline.

### Who It Is For

The Windows build targets music producers mixing in the box, podcast editors cutting multi-host sessions, and sound designers building synth patches. Users who prefer a linear arrangement workflow with a clip launcher overlap will find the two views cover most session types.

### What Ships in the Build

The installer provisions the Waveform Pro 13 application, the Collector synth and bundled plug-in set, the loop and sample library, and the `waveform-cli.exe` helper binary. A plug-in scanner runs on first launch to index any previously installed VST2/VST3 titles.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later (64-bit) |
| CPU | Intel Core i3 or AMD equivalent, 2 cores | Intel Core i7 / AMD Ryzen 7, 8 cores or more |
| RAM | 8 GB | 16 GB or more (32 GB for large sample libraries) |
| GPU / display | 1280x768, DirectX 11 capable | 1920x1080 or higher, discrete GPU for GPU-accelerated UI |
| Storage | 4 GB free for app and core content | SSD with 50 GB or more for loop library and plug-in content |
| Audio interface | WASAPI shared mode via onboard audio | ASIO 2.2 driver with sub-10 ms round-trip latency |

## Key Features

* **Multitrack recording** , captures up to 128 simultaneous input channels with per-track punch and loop recording.
* **Clip launcher** , triggers audio and MIDI clips in a grid for live arrangement and sketching.
* **Collector synth engine** , designs patches from oscillators, wavetables, and a modular modulation matrix.
* **VST2/VST3 hosting** , scans and loads third-party instrument and effect plug-ins with sandboxed processing.
* **MIDI sequencing** , edits notes in a piano-roll editor with quantization, groove templates, and step input.
* **Built-in effects rack** , applies EQ, compression, reverb, and delay per track or on the master bus.
* **Non-destructive editing** , preserves original takes and applies clip-level gain, fades, and time-stretch.
* **Offline mixdown** , renders stems or a full mix to WAV, FLAC, or MP3 with configurable bit depth and dithering.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\WaveformPro13\settings.json` | Primary application settings, audio device selection, and UI state |
| `%APPDATA%\WaveformPro13\keybinds.json` | User-defined keyboard shortcut map |
| `%LOCALAPPDATA%\WaveformPro13\Cache\` | Waveform preview cache, peak files, and rendered thumbnails |
| `%LOCALAPPDATA%\WaveformPro13\Logs\` | Rolling application, plug-in scanner, and crash logs |
| `%PROGRAMDATA%\WaveformPro13\Plugins\` | Machine-wide VST2/VST3 scan locations and plug-in index |
| `%PROGRAMDATA%\WaveformPro13\Licenses\` | Activation tokens and offline license cache |

| Setting | Default | Notes |
|---------|---------|-------|
| Audio backend | WASAPI shared | Switch to ASIO in Settings > Audio for low-latency monitoring |
| Buffer size | 512 samples | Lower to 128 or 256 with an ASIO device to reduce monitoring latency |
| Update channel | Stable | Change to Beta to receive preview builds; a restart is required |
| Auto-scan plug-ins on launch | Enabled | Disable to speed up startup when plug-in folders are stable |
| Log verbosity | Info | Raise to Debug when forwarding logs to support |
| Telemetry | Enabled (anonymous) | Disable in Settings > Privacy; no restart required |
| Autosave interval | 5 minutes | Range is 1 to 30 minutes; affects `.wfp13` recovery files |

## Engine Comparison

Waveform Pro 13 offers three rendering and monitoring paths. Latency figures are approximate round-trip values measured with a 256-sample buffer on a reference ASIO interface.

| Engine | Latency (round-trip) | CPU load (16-track mix) | Plug-in sandboxing | Best for |
|--------|----------------------|-------------------------|--------------------|----------|
| WASAPI shared | ~40 ms | Low | No | Podcast editing, casual monitoring |
| WASAPI exclusive | ~15 ms | Low | No | Mixing without an ASIO device |
| ASIO 2.2 | ~5-10 ms | Medium | Yes | Tracking with live monitoring, VST instrument play |
| Offline render | N/A | High (all cores) | Yes | Final mixdown and stem export |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Play / Stop | Space |
| Start / stop recording | R |
| Toggle metronome | K |
| Split clip at playhead | S |
| Toggle clip launcher / arrangement view | Tab |
| Open mixer panel | M |
| Toggle snap to grid | G |
| Solo selected track | Shift + S |
| Mute selected track | Shift + M |
| Export mixdown dialog | Ctrl + Shift + E |
| Open audio settings | Ctrl + , |

## Command-Line Options

Flags for `waveform-cli.exe`, installed alongside the main application. Run `waveform-cli.exe --help` for the full list.

| Flag | Argument | Purpose |
|------|----------|---------|
| `--render` | `<project.wfp13>` | Renders the project to the default output format and exits |
| `--output` | `<path>` | Sets the rendered file path; applies only with `--render` |
| `--format` | `wav\|flac\|mp3` | Selects the export container and codec |
| `--bitdepth` | `16\|24\|32` | Sets PCM bit depth for WAV and FLAC output |
| `--samplerate` | `<hz>` | Overrides the project sample rate for the render |
| `--stems` | `<none\|tracks\|buses>` | Exports individual tracks or bus stems alongside the mix |
| `--scan-plugins` | `<path>` | Scans a VST folder and updates the plug-in index |
| `--no-gui` | none | Runs in headless mode; required for batch and scheduled renders |

```bash
waveform-cli.exe --render "D:\Sessions\PodcastEp12.wfp13" --output "D:\Exports\Ep12.wav" --format wav --bitdepth 24 --no-gui
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Render or scan completed successfully |
| 1 | Invalid argument or missing project file |
| 2 | Plug-in failed to load during render |
| 3 | Output path not writable |
| 4 | License or activation check failed |

## Troubleshooting

### ASIO device not listed after install

Waveform Pro 13 shows no ASIO entry in the audio settings even though the interface driver is installed.

1. Confirm the interface driver is the 64-bit ASIO build from the vendor, not a 32-bit installer.
2. Close Waveform Pro 13 fully, then delete `%APPDATA%\WaveformPro13\settings.json` to force a device re-scan.
3. Relaunch the application and open Settings > Audio.
4. If the device still does not appear, run the vendor driver installer again and reboot before relaunching.

### Plug-in scanner hangs on launch

The splash screen stalls at "Scanning plug-ins" for more than two minutes.

1. Launch with `waveform-cli.exe --scan-plugins "C:\Program Files\Common Files\VST3"` to isolate the offending plug-in from the log.
2. Open `%LOCALAPPDATA%\WaveformPro13\Logs\plugin-scan.log` and identify the last entry before the hang.
3. Move that plug-in's folder out of the scan path, then relaunch.
4. Disable "Auto-scan plug-ins on launch" in Settings once startup is stable.

### Rendered output has dropouts or silence

`--render` completes with exit code 0 but the exported WAV contains gaps.

1. Check that the project sample rate matches the `--samplerate` value passed on the command line.
2. Re-render with `--format wav --bitdepth 24` to rule out MP3 encoder artifacts.
3. Confirm no plug-in license has expired; expired trials render silence in some sandboxes.
4. Inspect `%LOCALAPPDATA%\WaveformPro13\Logs\render.log` for warnings on specific tracks.

### Autosave recovery files not appearing

After a crash, no `.wfp13` recovery file is offered on relaunch.

1. Verify the autosave interval in Settings > General is not set to 30 minutes with no manual saves.
2. Check that `%APPDATA%\WaveformPro13\` is not read-only or redirected by a folder-sync client.
3. Look for `*.wfp13.recovery` files in the project directory and open them via File > Open.
4. Disable third-party antivirus real-time scanning on the project folder to prevent write blocks.

## FAQ

### Does Waveform Pro 13 support plug-in delay compensation across bus chains?

Yes. Waveform Pro 13 applies automatic plug-in delay compensation on track, bus, and master chains, and reports the compensated latency per chain in the mixer panel. Manual offset is available per track when a plug-in misreports its latency.

### Can I run multiple renders in parallel with the CLI?

Yes, provided each invocation targets a separate output path and a separate copy of the plug-in index. Concurrent runs sharing `%PROGRAMDATA%\WaveformPro13\Plugins\` can collide during a scan, so finish any `--scan-plugins` pass before launching parallel `--render` jobs.

### How does the clip launcher interact with the arrangement timeline?

Clips triggered in the launcher can be recorded into the arrangement by arming the target tracks and pressing record. Launcher state persists with the project, so a session can be reopened mid-performance without re-triggering clips manually.

## Notes

Waveform Pro 13 is a product of Tracktion Corporation. Windows, VST, and ASIO are trademarks of their respective owners. Configuration paths and CLI behavior reflect the Windows 10/11 build and may change between minor releases.