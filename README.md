Volumetric Clouds v0.3.5 — IL-2 Sturmovik 1946 / IL2GE
===================================================

[Download v0.3.5 (ZIP)](https://github.com/4MWIT/IL2-1946-Volumetric-Clouds/releases/download/v0.3.5/HDR-Hybrid-Clouds-v0.3.5.zip) · [Release notes](https://github.com/4MWIT/IL2-1946-Volumetric-Clouds/releases/tag/v0.3.5)

### What's new

The portable renderer retries Java lookups when the main view is not ready,
supports a second way to identify `render3D1`, and checks Ctrl+O earlier.
It leaves `Landscape.cLoadMap` to IL2GE. Tested in flight with a local build
of Jimothy's IL2GE 1.6.0 (`ce1a497d`), Precomputed atmosphere and UltraPack.

### Installation

1. Close IL-2. If upgrading, disable the old mod in JSGME, then close JSGME.
2. Extract the ZIP and run `Setup.exe`. Select the folder containing `il2fb.exe`.
3. Choose Performance, Balanced or Ultra and click **Install / update mod**.
4. Enable **HDR Hybrid Clouds** in JSGME. Use `Cloud Settings.exe` to change the preset later.

Requires a working IL2GE installation, JSGME and OpenGL / Perfect mode.
The loader keeps your original IL2GE active. The add-on supplies clouds,
cloud shadows and cold-weather snow. It leaves game settings, the sun
and moon positions, and any existing renderer effects intact.

When the add-on's volumetric renderer is active, AI line-of-sight checks
use the moving volumetric cloud field. Dense banks can hide aircraft;
gaps remain visible. Stock cloud mode uses the original visibility rules.
Press Ctrl+O in flight to switch between HDR Hybrid and IL-2 Stock.
Clouds follow the mission wind and simulation clock. HDR Hybrid uses a
higher-resolution cloud grid and the Remaster's HDR highlight curve, including
on hosts that render to a standard display buffer.

### Troubleshooting and removal

If `il2ge.log` reports missing `applyMissionWeatherInscatter` or `blendMissionHorizon`
when linking `terrain_cdlod`, check that `il2ge/shaders/atmosphere_precomputed/lighting.frag`
is the file from the IL2GE 1.6 patch. The generic render_util version lacks these functions.
The cloud installer does not replace this shader.

For portable installations, check `il2ge/hdr-clouds-loader.log` and `il2ge/hdr-hybrid-clouds.log`.
Keep `il2ge/backups/hdr-hybrid-portable` while the loader is installed.
To disable, close the game and disable the mod in JSGME. To remove the portable loader,
close JSGME and choose **Restore portable loader** in Setup. For native runtime backups,
follow the rollback instructions in the ZIP's `README.txt`.

Support me and get access to exclusive mods: https://boosty.to/il2_4wit
