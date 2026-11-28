# How FilamentCompagnon works

In short: the app starts from the **slicer's own generic profile** for the right filament type and printer, applies the **brand's values** on top, then checks that everything stays within the **limits the slicer's maker uses itself**.

## 1. The brand pack (built in advance, embedded in the app)

The filament values are not downloaded while you use the app. They come from a "pack" built once and embedded in the executable: 3,147 filaments from 229 brands, taken from five public sources:

| Source | Content | Priority |
|---|---|---|
| OrcaSlicer | complete slicer profiles, tuned per brand and sometimes per printer | 1 |
| PrusaSlicer | complete profiles (converted from Prusa's INI format) | 2 |
| Open Filament Database | datasheets: temperatures, bed, density, max flow | 3 |
| SpoolmanDB | datasheets: temperatures, density | 4 |
| Bambu Studio | Bambu Lab filaments, for Creality Print only | — |

These sources often overlap. Each filament is therefore kept from **one source only**, the one with the highest priority, so that no value ever overwrites another. Duplicates are detected even when the spelling differs ("eSUN 3D" = "eSUN", "HT-PLA Pro Matte" = "PLA HT-PLA PRO Matte").

For each filament, the pack keeps:
- brand, name, type (PLA, PETG…) and diameter;
- one or more **variants**: "general", or tuned for a specific printer (e.g. "eSUN PLA+ @BBL X1C");
- only the values **the brand itself defined** (temperatures, flow, cooling, density…). Settings shared by every PLA come from the slicer.

For datasheets that give a range ("190–230 °C"), the nozzle temperature is set at 60 % of the range, rounded to 5 °C, and the bed temperature at the middle of the range.

The full pack is published in [`data/`](data/).

## 2. What the app reads on your computer

At startup, it looks for the installed slicers:
- **where they are**: Windows registry or the Applications folder on Mac, and their data folders (`%APPDATA%\BambuStudio`, `%APPDATA%\Creality\Creality Print\7.0`, `~/Library/Application Support/...` on Mac);
- **their system profiles**, the maker's own: every filament, generic and printer of your slicer version. This is the reference for everything else;
- **your printers**: the one selected in the slicer and those of your user presets. They are ticked by default.

## 3. How a profile is built

For each ticked filament and each ticked printer:

1. **Source variant.**
   - **Bambu Studio:** the variant tuned for your model (e.g. H3C) if it exists, otherwise one from a close Bambu machine, otherwise the general variant.
   - **Creality Print:** the brand's general variant, otherwise a Bambu variant with the same nozzle size.
2. **Base profile:** the slicer's generic profile of the same type for that printer, e.g. "Generic PETG @BBL H3C".
   - If the exact type does not exist, the closest one is used (PET-CF → PETG-CF, PLA+ → PLA) and the status becomes "adapted".
   - In Creality Print, Creality publishes almost no generic profiles for the 0.6 and 0.8 nozzles; the app then starts from Creality's own profile tuned for that nozzle (Hyper PLA, CR-PETG…).
3. **Merge:** the complete base (speeds, cooling, G-code…) receives the brand's values on top.
   - Only settings the slicer knows are kept.
   - Some names are translated between Orca and Bambu (e.g. `chamber_temperature` ↔ `chamber_temperatures`).
4. **Identity of the profile:**
   - a name in the slicer's own format: "eSUN PLA+ @BBL H3C" or "eSUN PLA+ @Creality K1C 0.4 nozzle";
   - the brand, which creates the submenu;
   - the compatible printers;
   - a **stable ID per filament**: this is what lets the AMS *Synchronize filaments* find the right profile again.

## 4. Safety rules

For each profile, the app works out what **the slicer's maker** (Bambu or Creality) uses itself for the **same filament type** on the **same printer**: it reads all its official profiles and takes the minimums and maximums. Then:
- **Nozzle:** never above the maker's maximum, never more than 10 °C below its minimum.
- **Build plates and chamber:** never above the maximum.
- **Max volumetric speed, retraction, z-hop:** never above the maximum.
- **Out-of-range values** (flow ratio, density, fans): replaced with the base profile's value. Exception: foaming filaments (Aero, LW), which need a low flow ratio.
- **Abrasive filaments** (CF, GF, glow…): a hardened steel nozzle is required.
- **Pressure advance:** never imposed, it depends on your machine.

Every correction is recorded and shown in orange in the preview and in the report.

## 5. Installing into the slicer

- The profiles are written to the slicer's system folder, under `filament/FilamentCompagnon/<Brand>/`.
- They are declared in the slicer maker's bundle file (`BBL.json` or `Creality.json`) and marked as visible in the slicer's configuration file (`.conf`). That is why they show up under **System presets**, one submenu per brand.
- Before writing, the app runs the same checks as the slicer's loader: a single invalid file would make the slicer reject its **whole** profile list.
- It also makes a backup and keeps a manifest of everything it added. This is what allows it to **remove everything** cleanly, or **put everything back** after a slicer update has erased the profiles.
- Filaments the slicer already has (Bambu PLA in Bambu Studio, Hyper PLA in Creality Print) are skipped.

---

*Parts of FilamentCompagnon (code, rules, documentation) were created with the help of an AI (Claude, by Anthropic), under the author's direction. © 2026 by mdg*
