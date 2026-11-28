# FilamentCompagnon

**Real filament brands for Bambu Studio and Creality Print.**
A free app for Windows (and macOS, experimental) that adds 229 filament brands (about 3,100 filaments) to the *System presets* menu of your slicer, one submenu per brand, for the printers you choose. No more "Generic PLA" for every third-party spool.

> ⚠️ **Beta.** It works on the author's machines, but there may be bugs. Feedback, bug reports and brand requests are welcome in [Issues](../../issues).

*© 2026 by mdg*

---

## Download

**[⬇ Download FilamentCompagnon v2.0.3 (beta) for Windows](download/FilamentCompagnon_v2.0.3.zip?raw=1)** — unzip it and run `FilamentCompagnon.exe`.

All versions are in the [`download/`](download/) folder (and in [Releases](../../releases) when available).

- **Windows 10 / 11, 64-bit.**
- Requires the **.NET Desktop Runtime 8** (or newer). If it is missing, Windows offers to download it the first time you start the app.
- **SmartScreen warning:** the exe is not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. To avoid it entirely, right-click the downloaded zip → **Properties → Unblock** before unzipping.

### 🍎 macOS (experimental)

A first macOS version is available in [**Releases**](../../releases) (from v2.0.3), with the same features as Windows:

| File | For |
|---|---|
| `FilamentCompagnon_vX.Y.Z_macOS_AppleSilicon.zip` | Mac with Apple chip (M1, M2, M3, M4…) |
| `FilamentCompagnon_vX.Y.Z_macOS_Intel.zip` | Mac with Intel processor |

- **macOS 12 Monterey or newer.** Nothing else to install: .NET is included.
- Unzip, drag `FilamentCompagnon.app` into **Applications**.
- The app is not signed by Apple yet, so run this once in Terminal:
  ```
  xattr -dr com.apple.quarantine /Applications/FilamentCompagnon.app
  ```
  (or double-click the app, then System Settings → Privacy & Security → **Open Anyway**).
- ⚠️ **Experimental:** it has not been tested on many Macs yet. Please report any problem in [Issues](../../issues).

## Supported slicers

| Slicer | Versions | Printers |
|---|---|---|
| **Bambu Studio** | 2.x | every Bambu Lab model known to your Bambu Studio (X1, P1, A1, H2D, H2S, H3C…) |
| **Creality Print** | 6 and 7 | every Creality model known to your Creality Print (K1C, K2 Plus…), each nozzle size |

If both are installed, pick the slicer in the list at the top of the window. Each slicer keeps its own selection.

## Features

- **229 brands, ~3,100 filaments** — eSUN, Polymaker, SUNLU, Prusament, Elegoo, Overture, addnorth, 3DJAKE…
- **Bambu Lab filaments in Creality Print** — Bambu PLA Basic, PLA Matte, PETG HF, ABS… with Creality-safe values (Bambu Studio already has them).
- **Native menu** — profiles appear in *System presets*, grouped by brand, next to the slicer's own brands.
- **No duplicates** — filaments the slicer already provides (Bambu PLA, Creality Hyper PLA…) are skipped.
- **AMS sync friendly** — set an AMS slot to one of these filaments **once, from Bambu Studio's *Device* tab**. After that, every *Synchronize filaments* brings it back instead of "Generic PLA".
- **Safety rules** — every profile is kept within what the slicer's maker itself uses for the same filament type on the same printer (nozzle and bed temperatures, chamber, max volumetric speed, retraction…). Abrasive filaments (CF, GF, glow…) require a hardened nozzle. Pressure advance is never imposed.
- **Clean and reversible** — backup before every change, full uninstall in one click.
- **Survives slicer updates** — when a slicer update removes the profiles, the app offers to restore them. Shortcut tip: `FilamentCompagnon.exe launch bambu` (or `launch creality`) restores them if needed and starts the slicer.
- **Free, no ads, no account, no data collection.**

## How to use

1. **Close** Bambu Studio / Creality Print.
2. Start FilamentCompagnon, accept the disclaimer.
3. Tick your **printers** and the **brands** you want. Click a brand name to preview its filaments and the safety corrections.
4. Click **Apply**, then open your slicer: the brands are in the filament list under *System presets*.

The built-in **Help** button explains everything in detail. To understand how profiles are generated, see [**How it works**](HOW_IT_WORKS.md).

**After a slicer update or reinstall**, the slicer removes the FilamentCompagnon profiles: start the slicer once, quit it, then **start FilamentCompagnon again** and click **Restore them** (or tick your brands and click **Apply**). Details in [How it works](HOW_IT_WORKS.md#6-after-a-slicer-update-or-reinstall). Curious about what happens under the hood? See **[How it works](HOW_IT_WORKS.md)**.

## Good to know

- Profiles are **starting points**, not lab-tested values. For technical filaments (PA, PC, CF…), calibrate (flow, pressure advance) and print a small test part first.
- The profiles live only on your computer: they are not synced to the Bambu cloud.
- FilamentCompagnon is **not affiliated** with Bambu Lab, Creality, OrcaSlicer, Prusa Research or any filament manufacturer.
- **Made with AI assistance**: parts of the app (code, conversion and safety rules, documentation) were created with the help of an AI (Claude, by Anthropic), under the author's direction. AI-created content may contain errors, so always check the settings before printing.

## Filament data and credits

The filament values come from public sources, in this order of priority (the first one wins, so no profile overwrites another):

| Source | License | Filaments used |
|---|---|---|
| [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer) filament profiles | AGPL-3.0 | 857 |
| [PrusaSlicer-settings](https://github.com/prusa3d/PrusaSlicer-settings) by Prusa Research | AGPL-3.0 | 356 |
| [Open Filament Database](https://github.com/OpenFilamentCollective/open-filament-database) by the Open Filament Collective | MIT | 1,672 |
| [SpoolmanDB](https://github.com/Donkie/SpoolmanDB) by Donkie | MIT | 212 |
| [Bambu Studio](https://github.com/bambulab/BambuStudio) profiles by Bambu Lab (Bambu Lab filaments only) | AGPL-3.0 | 51 |

The complete data pack used by the app is published in [`data/`](data/) under these licenses — see [`data/README.md`](data/README.md).

## License

- **The application** (`FilamentCompagnon.exe`) is freeware: free to use and share unmodified. Its source code is not public. See [LICENSE.md](LICENSE.md).
- **The filament data** keeps the licenses of its sources (AGPL-3.0 and MIT), see [`data/`](data/).

---

Made by **mdg** · Bug or idea? Open an [issue](../../issues).
