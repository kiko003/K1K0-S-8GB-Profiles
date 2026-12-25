# LMB 0.8.1 — Larp More Better Launcher Preset

A ready-to-import preset for the **LMB (Larp More Better) Launcher v0.8.1**, the mod launcher
for GTA V / GTA Online on Windows. This preset targets the **Xbox Series S** console profile
(`series-s`) and is tuned for a smooth, low-latency experience with 2× frame generation.

> Shown with the `GTA6.Xbox.v1.0.2.1-CYBERLEEK` game build.

## What's in this repo

| File | What it is |
| --- | --- |
| [`lmb-preset-K1K0.toml`](lmb-preset-K1K0.toml) | The LMB preset — display, graphics, controls and UI settings in one file. |
| [`launcher.png`](launcher.png) | Screenshot — the LMB Launcher **Home** tab. |
| [`tools.png`](tools.png) | Screenshot — the **Tools** tab (where presets are imported). |
| [`import.png`](import.png) | Screenshot — the **Import preset…** button, highlighted. |

## Requirements

- [LMB / Larp More Better Launcher](https://github.com/larp-more-better/larp-more-better) **v0.8.1** installed.
- A Windows PC running the modded GTA V build (`GTA6.Xbox.v1.0.2.1-CYBERLEEK`).
- An **NVIDIA** GPU — the preset uses DLSS + Reflex. If you're on AMD/Intel, lower
  `upscaler` and `latency_mode` in the preset before importing.

## How to import the preset

1. Open the **LMB 0.8.1 Launcher**.
2. Click the **Tools** tab (top-right).

   <img src="tools.png" alt="The Tools tab in the LMB Launcher" width="720">

3. Click **Import preset…**, then select `lmb-preset-K1K0.toml`.

   <img src="import.png" alt="The 'Import preset…' button in the Tools tab" width="720">

4. **Restart** the launcher so the preset takes effect.

   You can verify it on the Home tab — the active preset should read **Custom**.

   <img src="launcher.png" alt="The Home tab showing the loaded Custom preset" width="720">

## What the preset configures

- **Name:** `Custom` · **Console profile:** `series-s`
- **Frame generation:** 2× (`fg_multiplier = 2x`) with **Reflex** latency mode
- **Upscaling:** DLSS (balanced), CAS sharpening at 0.4
- **Display:** 60 fps background, manual frame pacing, borderless window matching your monitor, vsync off
- **Graphics:** full texture detail, ray reconstruction enabled, "crisp" RT reflections, motion blur on
- **Input:** keyboard + gamepad mixed input enabled, DualSense haptics / lightbar / triggers mapped
- **UI:** top-right panel, modern medium performance overlay, reduced motion

> These are personal tuning values — tweak them to taste, or export your own preset from the
> same Tools menu to compare.

## License & disclaimer

This is a user preset and set of screenshots for a third-party mod launcher. The LMB launcher
and its game modifications are © their respective authors. Use them in accordance with the
game's terms of service and any applicable regional rules.
