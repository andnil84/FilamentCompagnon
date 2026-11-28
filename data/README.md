# FilamentCompagnon — filament data pack

`filament-pack.json` is the complete filament data embedded in FilamentCompagnon (pack format 1, generated 2026-11-28): 3,147 filaments from 229 brands.

## Format

```json
{
  "format": 1,
  "generated": "2026-11-28",
  "source": "OrcaSlicer 755af907 + PrusaSlicer-settings 0f0548d + Open Filament Database d1ccf050 + SpoolmanDB 8e391c1 + Bambu Studio 23a3375 (BBL profiles 02.09.00.89)",
  "products": [
    {
      "vendor": "eSUN",
      "name": "eSUN PLA+",
      "variants": [
        {
          "suffix": "System",            // the printer the source profile was made for ("System" = any printer)
          "type": "PLA",
          "diameter": "1.75",
          "origin": "OrcaFilamentLibrary",// source of this variant (see table below)
          "values": { "nozzle_temperature": ["215"], "...": ["..."] }   // Bambu Studio option names
        }
      ]
    }
  ]
}
```

The app turns each product into a slicer profile: it starts from the slicer maker's generic profile of the same type for the target printer, applies these values, then applies its safety rules.

## Sources and licenses

Each variant records its source in `origin`. When several sources describe the same filament, only the one with the highest priority is kept (OrcaSlicer, then PrusaSlicer, then Open Filament Database, then SpoolmanDB).

| `origin` value | Source | Version | License |
|---|---|---|---|
| `Open Filament Database` | https://github.com/OpenFilamentCollective/open-filament-database | commit d1ccf050 | MIT |
| `SpoolmanDB` | https://github.com/Donkie/SpoolmanDB | commit 8e391c1 | MIT |
| `PrusaSlicer:<vendor folder>` (e.g. `PrusaSlicer:PrusaResearch @COREONE`) | https://github.com/prusa3d/PrusaSlicer-settings — prusa-fff and non-prusa-fff | commit 0f0548d | GNU AGPL-3.0 |
| `BambuStudio` (Bambu Lab filaments only) | https://github.com/bambulab/BambuStudio — `resources/profiles/BBL/filament` | commit 23a3375 (profiles 02.09.00.89) | GNU AGPL-3.0 |
| any other value: the OrcaSlicer vendor folder (e.g. `OrcaFilamentLibrary`, `Creality`, `Qidi`) | https://github.com/SoftFever/OrcaSlicer — `resources/profiles/<folder>` | commit 755af907 | GNU AGPL-3.0 |

Changes made: extraction of filament values, conversion of PrusaSlicer INI profiles and of datasheet values (temperature ranges, density…) to Bambu Studio option names, de-duplication between sources. These changes are released under the license of the corresponding source.

### GNU AGPL-3.0 (OrcaSlicer, PrusaSlicer-settings, Bambu Studio)

The parts of this pack derived from OrcaSlicer, PrusaSlicer-settings and Bambu Studio are licensed under the GNU Affero General Public License v3.0; full text in [`LICENSE-AGPL-3.0.txt`](LICENSE-AGPL-3.0.txt). This file is their complete source form.

### MIT — Open Filament Database

Copyright (c) the Open Filament Collective and contributors

### MIT — SpoolmanDB

Copyright (c) Donkie and contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
