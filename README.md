# FilamentCompagnon

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20the%20project-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/o0mdg0o)

**Real filament brands for Bambu Studio, Creality Print and Flash Studio (Flashforge).**
A free app for Windows (and macOS and Linux, experimental) that adds 229 filament brands (about 3,100 filaments) to the *System presets* menu of your slicer, one submenu per brand, for the printers you choose. No more "Generic PLA" for every third-party spool.

> ⚠️ **Beta.** It works on the author's machines, but there may be bugs. Feedback, bug reports and brand requests are welcome in [Issues](../../issues).

> 🛑 **USE AT YOUR OWN RISK.** FilamentCompagnon modifies your slicer's configuration and generates filament profiles that have **not** been tested or validated by Bambu Lab, Creality, Flashforge or the filament manufacturers. Wrong settings can cause failed prints, clogs, damage to your printer or, in rare cases, fire. **You alone are responsible** for checking every setting before printing. The author accepts **no liability** for any damage or loss. See the full [Disclaimer](#disclaimer).

*© 2026 by mdg*

## Screenshots

![FilamentCompagnon main window: printers, brands and the preview with the safety corrections in orange](https://cdn.jsdelivr.net/gh/o0mdg0o/FilamentCompagnon@main/docs/screenshots/main.png)

| After **Apply** | **Safety check** |
|---|---|
| ![Install summary: profiles installed and corrected by the safety rules](https://cdn.jsdelivr.net/gh/o0mdg0o/FilamentCompagnon@main/docs/screenshots/apply.png) | ![Safety check: every profile stays within the limits Bambu uses](https://cdn.jsdelivr.net/gh/o0mdg0o/FilamentCompagnon@main/docs/screenshots/safety.png) |

---

## Download

**Latest version: 2.1.1 (beta)** — [release notes](../../releases/tag/v2.1.1)

**[⬇ Download FilamentCompagnon v2.1.1 (beta) for Windows](download/FilamentCompagnon_v2.1.1.zip?raw=1)** — unzip it and run `FilamentCompagnon.exe`.

All versions are in [Releases](../../releases). The Windows version is also in the [`download/`](download/) folder.

- **Windows 10 / 11, 64-bit.**
- Requires the **.NET Desktop Runtime 8** (or newer). If it is missing, Windows offers to download it the first time you start the app.
- **SmartScreen warning:** the exe is not code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. To avoid it entirely, right-click the downloaded zip → **Properties → Unblock** before unzipping.

### 🍎 macOS (experimental)

The macOS version has the same features as Windows. Download it from the [latest release](../../releases/tag/v2.1.1):

| File | For |
|---|---|
| [`FilamentCompagnon_v2.1.1_macOS_AppleSilicon.zip`](https://github.com/o0mdg0o/FilamentCompagnon/releases/download/v2.1.1/FilamentCompagnon_v2.1.1_macOS_AppleSilicon.zip) | Mac with Apple chip (M1, M2, M3, M4…) |
| [`FilamentCompagnon_v2.1.1_macOS_Intel.zip`](https://github.com/o0mdg0o/FilamentCompagnon/releases/download/v2.1.1/FilamentCompagnon_v2.1.1_macOS_Intel.zip) | Mac with Intel processor |

- **macOS 12 Monterey or newer.** Nothing else to install: .NET is included.
- Unzip, drag `FilamentCompagnon.app` into **Applications**.
- The app is not signed by Apple yet, so run this once in Terminal:
  ```
  xattr -dr com.apple.quarantine /Applications/FilamentCompagnon.app
  ```
  (or double-click the app, then System Settings → Privacy & Security → **Open Anyway**).
- ⚠️ **Experimental:** it has not been tested on many Macs yet. Please report any problem in [Issues](../../issues).

### 🐧 Linux (experimental)

The Linux version has the same features as macOS. Download it from the [latest release](../../releases/tag/v2.1.1):

| File | For |
|---|---|
| [`FilamentCompagnon_v2.1.1_Linux_x64.tar.gz`](https://github.com/o0mdg0o/FilamentCompagnon/releases/download/v2.1.1/FilamentCompagnon_v2.1.1_Linux_x64.tar.gz) | Linux 64-bit (x86_64) desktop |

- Works with Bambu Studio, Creality Print and Flash Studio installed as **AppImage, Flatpak or package**. Nothing else to install: .NET is included.
- Unpack the archive, then:
  ```
  chmod +x FilamentCompagnon
  ./FilamentCompagnon
  ```
  `./install-menu.sh` adds it to your applications menu.
- ⚠️ **Experimental:** tested on a virtual desktop, not yet on many real Linux machines. Please report any problem in [Issues](../../issues).

## Supported slicers

| Slicer | Versions | Printers |
|---|---|---|
| **Bambu Studio** | 2.x | every Bambu Lab model known to your Bambu Studio (X1, P1, A1, H2D, H2S, H3C…) |
| **Creality Print** | 6 and 7 | every Creality model known to your Creality Print (K1C, K2 Plus…), each nozzle size |
| **Flash Studio** (Flashforge, formerly Orca-Flashforge) — *experimental* | 2.x | AD5X, Adventurer 5M / 5M Pro / A5 / 3 Series, Guider 2s / 3 Ultra / 4 / 4 Pro, each nozzle size |

> 🧪 **Flashforge support is experimental:** it was tested on Flashforge's published profiles, not yet on a real printer. AD5X and Adventurer 5M owners: feedback is very welcome in [Issues](../../issues).

If several are installed, pick the slicer in the list at the top of the window. Each slicer keeps its own selection.

## Features

- **229 brands, ~3,100 filaments** — eSUN, Polymaker, SUNLU, Prusament, Elegoo, Overture, addnorth, 3DJAKE…
- **Bambu Lab filaments in Creality Print and Flash Studio** — Bambu PLA Basic, PLA Matte, PETG HF, ABS… with values kept within the slicer maker's limits (Bambu Studio already has them).
- **Native menu** — profiles appear in *System presets*, grouped by brand, next to the slicer's own brands.
- **No duplicates** — filaments the slicer already provides (Bambu PLA, Creality Hyper PLA…) are skipped.
- **AMS sync friendly** — set an AMS slot to one of these filaments **once, from Bambu Studio's *Device* tab**. After that, every *Synchronize filaments* brings it back instead of "Generic PLA".
- **Safety rules** — every profile is kept within what the slicer's maker itself uses for the same filament type on the same printer (nozzle and bed temperatures, chamber, max volumetric speed, retraction…). Abrasive filaments (CF, GF, glow…) require a hardened nozzle. Pressure advance is never imposed.
- **Clean and reversible** — backup before every change, full uninstall in one click.
- **Survives slicer updates** — when a slicer update removes the profiles, the app offers to restore them. Shortcut tip: `FilamentCompagnon.exe launch bambu` (or `launch creality`) restores them if needed and starts the slicer.
- **Free, no ads, no account, no data collection.**

## How to use

1. **Close** your slicer (Bambu Studio, Creality Print or Flash Studio).
2. Start FilamentCompagnon, accept the disclaimer.
3. Tick your **printers** and the **brands** you want. Click a brand name to preview its filaments and the safety corrections.
4. Click **Apply**, then open your slicer: the brands are in the filament list under *System presets*.

The built-in **Help** button explains everything in detail. To understand how profiles are generated, see [**How it works**](HOW_IT_WORKS.md).

**After a slicer update or reinstall**, start FilamentCompagnon again to restore the profiles (see [How it works](#how-it-works), step 6).

## How it works

In one sentence: the app starts from **the slicer's own generic profile** for the right filament type and the right printer, applies the **brand's values** on top, then checks that everything stays within **the slicer maker's own limits**.

1. **The brand pack** — 3,147 filaments from 229 brands, built in advance from public sources (OrcaSlicer, PrusaSlicer, Open Filament Database, SpoolmanDB, and Bambu Studio for Bambu Lab filaments) and embedded in the app. Each filament comes from **one source only** (the highest-priority one), so no value ever overwrites another. Only the values set by the brand are kept: temperatures, flow, cooling, density…
2. **Reading your setup** — the app finds your slicers, reads their official profiles (every filament, generic profile and printer of your version) and detects your printers.
3. **Building each profile** — for each brand and printer, it takes the best variant of the brand's profile (tuned for your model if available), starts from the slicer's **generic profile of the same type** for that printer (e.g. "Generic PETG @BBL H3C"), and applies the brand's values on top. Each profile gets a **stable ID**, which is what makes AMS sync work.
4. **Safety rules** — values are kept within what Bambu, Creality or Flashforge themselves use for the same filament type on the same printer (nozzle, plates, chamber, max volumetric speed, retraction…). Abrasives require a hardened nozzle; pressure advance is never imposed. Every correction is shown in orange in the preview.
5. **Installing** — profiles are written to the slicer's system folder and registered so they appear under **System presets**, one submenu per brand. The app runs the same checks as the slicer's loader, makes a backup and keeps a manifest, so it can remove everything cleanly or restore it.
6. **After a slicer update or reinstall** — the slicer removes the FilamentCompagnon profiles, but your selection is kept. Start the slicer once, quit it, then **start FilamentCompagnon again** and click **Restore them** (or tick your brands and click **Apply**). The shortcut `FilamentCompagnon.exe launch bambu` (or `launch creality`) does it automatically.
7. **AMS sync** — set an AMS slot once from Bambu Studio's **Device** tab (not from the printer's screen): every *Synchronize filaments* then brings back the right profile instead of "Generic PLA".

Full details: [**How it works**](HOW_IT_WORKS.md).

## Good to know

- Profiles are **starting points**, not lab-tested values. For technical filaments (PA, PC, CF…), calibrate (flow, pressure advance) and print a small test part first.
- The profiles live only on your computer: they are not synced to the Bambu cloud.
- FilamentCompagnon is **not affiliated** with Bambu Lab, Creality, Flashforge, OrcaSlicer, Prusa Research or any filament manufacturer.
- **Made with AI assistance**: parts of the app (code, conversion and safety rules, documentation) were created with the help of an AI (Claude, by Anthropic), under the author's direction. AI-created content may contain errors, so always check the settings before printing.

## Filament data and credits

The filament values come from public sources, in this order of priority (the first one wins, so no profile overwrites another):

| Source | License | Filaments used |
|---|---|---|
| [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer) filament profiles | AGPL-3.0 | 856 |
| [PrusaSlicer-settings](https://github.com/prusa3d/PrusaSlicer-settings) by Prusa Research | AGPL-3.0 | 356 |
| [Open Filament Database](https://github.com/OpenFilamentCollective/open-filament-database) by the Open Filament Collective | MIT | 1,672 |
| [SpoolmanDB](https://github.com/Donkie/SpoolmanDB) by Donkie | MIT | 212 |
| [Bambu Studio](https://github.com/bambulab/BambuStudio) profiles by Bambu Lab (Bambu Lab filaments only) | AGPL-3.0 | 51 |

The complete data pack used by the app is published in [`data/`](data/) under these licenses — see [`data/README.md`](data/README.md).

## ☕ Support the project

FilamentCompagnon is free and will stay free. If you find it useful, you can support it on [Ko-fi](https://ko-fi.com/o0mdg0o).

**A donation is a voluntary thank-you.** It is not a payment for a product or a service: it doesn't entitle you to support, assistance, new features or priority, and it doesn't change the [Disclaimer](#disclaimer). The app is provided as is, at your own risk. Donations are non-refundable.

## Disclaimer

**By downloading, installing or using FilamentCompagnon, you accept the following terms. If you do not accept them, do not use the software.**

1. **Use at your own risk.** FilamentCompagnon is provided free of charge, "AS IS", **without warranty of any kind**, express or implied, including but not limited to warranties of accuracy, reliability, merchantability, fitness for a particular purpose and non-infringement. It is a **beta** version and may contain errors.

2. **Untested profiles.** The filament profiles are generated automatically from third-party data and adjusted by software. They have **not** been tested or validated by the author, by Bambu Lab, by Creality, by Flashforge or by the filament manufacturers. The safety rules are a best effort only and cannot detect every error or unsafe combination of settings. **AI-created content** (part of the code, rules and documentation) may contain undetected errors.

3. **Your responsibility.** You alone are responsible for:
   - checking every setting before use (nozzle and bed temperatures, chamber, speeds, flow, nozzle type, build plate);
   - following the recommendations of the filament and printer manufacturers;
   - calibrating each filament and printing a small test part before any important print;
   - supervising your prints and never leaving a 3D printer unattended without appropriate safety precautions;
   - keeping backups of your slicer configuration.

4. **No liability.** To the maximum extent permitted by applicable law, **the author (mdg) and the publisher shall not be liable for any direct, indirect, incidental, special or consequential damage of any kind**, including but not limited to damage to printers, nozzles, hotends, build plates, equipment or property, fire, loss of material, prints, data, configuration, time or profit, arising from the use of, the inability to use, or the results of the software or of the profiles it generates, even if advised of the possibility of such damage. This applies whatever the legal basis of the claim.

5. **Your configuration.** The software modifies configuration files of Bambu Studio, Creality Print and Flash Studio. Backups are made, but a slicer update, a software error or any other event may cause loss or corruption of settings. The author is not responsible for such loss.

6. **Not affiliated.** FilamentCompagnon is an independent project. It is not affiliated with, endorsed, approved or supported by Bambu Lab, Creality, Flashforge, the OrcaSlicer project, Prusa Research or any filament manufacturer. All brand names and trademarks belong to their respective owners.

7. **Mandatory acceptance.** The application shows these terms at first start and cannot be used until you accept them.

Nothing in these terms excludes or limits any liability that cannot be excluded or limited under the law applicable to you.

## License

- **The application** (`FilamentCompagnon.exe`) is freeware: free to use and share unmodified. Its source code is not public. See [LICENSE.md](LICENSE.md).
- **The filament data** keeps the licenses of its sources (AGPL-3.0 and MIT), see [`data/`](data/).

---

Made by **mdg** · Bug or idea? Open an [issue](../../issues).
