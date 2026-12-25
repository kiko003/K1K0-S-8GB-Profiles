# K1K0 8 GB — Series S Launcher Presets

Ready-to-import presets for two GTA V / GTA Online mod launchers on Windows, both
targeting the **Xbox Series S** console profile and tuned for an 8 GB card.

| Preset | Launcher | File |
| --- | --- | --- |
| LMB 0.8.1 | Larp More Better Launcher | [`lmb-preset-K1K0.toml`](lmb-preset-K1K0.toml) |
| K1K0 8GBS | Fidelity-Enhance (Fidelity-Hustler 5) | [`fidelity-hustler/K1K0 8GBS.ini`](fidelity-hustler/K1K0%208GBS.ini) |

Both presets are personal tuning values — tweak them to taste, or export your own
preset from the launcher of your choice to compare.

## LMB 0.8.1

A ready-to-import preset for the **LMB (Larp More Better) Launcher v0.8.1**, the mod
launcher for GTA V / GTA Online on Windows. This preset targets the **Xbox Series S**
console profile (`series-s`) and is tuned for a smooth, low-latency experience with
2× frame generation.

> Shown with the `GTA6.Xbox.v1.0.2.1-CYBERLEEK` game build.

### What's in this repo

| File | What it is |
| --- | --- |
| [`lmb-preset-K1K0.toml`](lmb-preset-K1K0.toml) | The LMB preset — display, graphics, controls and UI settings in one file. |
| [`launcher.png`](launcher.png) | Screenshot — the LMB Launcher **Home** tab. |
| [`tools.png`](tools.png) | Screenshot — the **Tools** tab (where presets are imported). |
| [`import.png`](import.png) | Screenshot — the **Import preset…** button, highlighted. |

### Requirements

- [LMB / Larp More Better Launcher](https://github.com/larp-more-better/larp-more-better) **v0.8.1** installed.
- A Windows PC running the modded GTA V build (`GTA6.Xbox.v1.0.2.1-CYBERLEEK`).
- An **NVIDIA** GPU — the preset uses DLSS + Reflex. If you're on AMD/Intel, lower
  `upscaler` and `latency_mode` in the preset before importing.

### How to import the preset

1. Open the **LMB 0.8.1 Launcher**.
2. Click the **Tools** tab (top-right).

   <img src="tools.png" alt="The Tools tab in the LMB Launcher" width="720">

3. Click **Import preset…**, then select `lmb-preset-K1K0.toml`.

   <img src="import.png" alt="The 'Import preset…' button in the Tools tab" width="720">

4. **Restart** the launcher so the preset takes effect.

   You can verify it on the Home tab — the active preset should read **Custom**.

   <img src="launcher.png" alt="The Home tab showing the loaded Custom preset" width="720">

### What the preset configures

- **Name:** `Custom` · **Console profile:** `series-s`
- **Frame generation:** 2× (`fg_multiplier = 2x`) with **Reflex** latency mode
- **Upscaling:** DLSS (balanced), CAS sharpening at 0.4
- **Display:** 60 fps background, manual frame pacing, borderless window matching your monitor, vsync off
- **Graphics:** full texture detail, ray reconstruction enabled, "crisp" RT reflections, motion blur on
- **Input:** keyboard + gamepad mixed input enabled, DualSense haptics / lightbar / triggers mapped
- **UI:** top-right panel, modern medium performance overlay, reduced motion

---

## Fidelity-Hustler (Fidelity-Enhance)

A ready-to-use preset for the **Fidelity-Enhance** launcher (`Fidelity-Hustler5`), the
sibling launcher from the same `larp-more-better` project family. Unlike LMB, which
imports a TOML preset through the Tools tab, this launcher loads presets as `.ini`
files dropped into the `profiles` folder of its install directory.

> Shown with the `GTA6.Xbox.v1.0.2.1-CYBERLEEK` game build.

### What's in the folder

| File | What it is |
| --- | --- |
| [`K1K0 8GBS.ini`](fidelity-hustler/K1K0%208GBS.ini) | The preset — drop this file into the launcher's `profiles` folder. |
| [`fidelity-launcher.png`](fidelity-hustler/fidelity-launcher.png) | Screenshot — the launcher's **Play** page. |
| [`profiles-folder.png`](fidelity-hustler/profiles-folder.png) | Screenshot — the `profiles` folder in the launcher root. |
| [`paste-preset-into-profiles.png`](fidelity-hustler/paste-preset-into-profiles.png) | Screenshot — the preset in place in `profiles`. |
| [`apply-preset.png`](fidelity-hustler/apply-preset.png) | Screenshot — the **Presets** page, ready to apply `K1K0 8GBS`. |

### Requirements

- **Fidelity-Enhance** (`Fidelity-Hustler5`) installed.
- A Windows PC running the modded GTA V build (`GTA6.Xbox.v1.0.2.1-CYBERLEEK`).
- An **8 GB** GPU — the preset's stream budget is sized for that.

### How to install the preset

1. Open the **Fidelity-Enhance** launcher (the Play page).

   <img src="fidelity-hustler/fidelity-launcher.png" alt="The Play page in the Fidelity-Enhance launcher" width="720">

2. Open the launcher's root folder in File Explorer and click the `profiles` folder.

   <img src="fidelity-hustler/profiles-folder.png" alt="The profiles folder in the launcher root" width="720">

3. Paste `K1K0 8GBS.ini` into that folder (keep the file name — the launcher reads
   the preset name from it).

   <img src="fidelity-hustler/paste-preset-into-profiles.png" alt="The preset in place in the profiles folder" width="720">

4. In the launcher, open the **Presets** page and click **Apply** next to `K1K0 8GBS`
   (under *Your presets*) so the profile actually takes effect.

   <img src="fidelity-hustler/apply-preset.png" alt="The Presets page with K1K0 8GBS marked in use and the Apply button" width="720">

5. Start the game — the **K1K0 8GBS** preset loads from `profiles`.

### What the preset configures

- **Name:** `K1K0 8GBS` · **Console profile:** `s` (Series S)
- **Resolution:** 1920×1080, upscaler `balanced`, CAS sharpening at 0.4
- **Frame generation:** 2× (Skodar) with MFG unlocker on
- **Ray reconstruction:** on · raw reflections, previous-frame depth on, NVIDIA specular
- **Stream budget:** 2500 MB
- **Input:** the full K1K0 binding set (mixed keyboard + gamepad, custom vehicle and aircraft controls)

---

## License & disclaimer

This is a user preset and set of screenshots for third-party mod launchers. The LMB
and Fidelity-Enhance launchers, and their game modifications, are © their respective
authors. Use them in accordance with the game's terms of service and any applicable
regional rules.
