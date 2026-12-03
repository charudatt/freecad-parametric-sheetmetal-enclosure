# Parametric Sheet-Metal Instrument Enclosure (FreeCAD)

A spreadsheet-driven **FreeCAD Python Macro (`.FCMacro`)** that generates a two-piece interlocking sheet-metal instrument enclosure (`260 × 140 × 62 mm`, `0.8 mm` Mild Steel) with flush front and rear panels, ventilation louvers, and standard transceiver/controller I/O cutouts.

![Front and Back 3D Preview](docs/enclosure_front_back_preview.png)

## Features
- **Spreadsheet-Controlled (`Params`):** Every box dimension, clearance, and connector coordinate is stored in an editable FreeCAD `Spreadsheet` object (`Params`). Re-running the macro updates the 3D geometry without overwriting your custom spreadsheet values.
- **Two-Piece Sheet-Metal Construction:**
  - `Top_Cover`: Inverted U-channel with 2×2 side ventilation slots and M3 side mounting holes.
  - `Base_Chassis`: Bottom tray with side flanges, vertical front panel, and vertical rear panel.
- **Pre-Configured Front Panel Cutouts:**
  - **3.5" SPI TFT LCD (ILI9488, 480×320, Landscape):** `74.5 × 49.5 mm` viewing window + 4× `Ø 3.2 mm` M3 PCB mounting holes (`91.4 × 49.8 mm` pitch).
  - **Rotary Encoder:** `Ø 7.2 mm` shaft hole + `Ø 3.2 mm` anti-rotation keyway hole (`7.0 mm` below center).
- **Pre-Configured Rear Panel Cutouts:**
  - **SO-239 UHF Coax Connector:** `Ø 16.0 mm` center bore + 4× `Ø 3.2 mm` flange holes (`18.0 × 18.0 mm` square pitch).
  - **9-Pin D-Sub (DE-9 / DB9):** Standard trapezoidal cutout (`19.5 / 17.5 × 11.4 mm`) + 2× `Ø 3.2 mm` mounting holes (`24.99 mm` pitch).
  - **Panel-Mount USB Type-A:** `15.0 × 7.5 mm` rectangular opening + 2× `Ø 3.2 mm` flange holes (`22.0 mm` pitch).
  - **DC Barrel Power Socket:** `Ø 8.0 mm` circular mounting hole.

## Quick Start in FreeCAD
1. Open **FreeCAD** (tested on FreeCAD 0.21 / 1.0+).
2. Go to **Macro → Macros... → Create**, name it `Flush_Enclosure_260x140x62`, and paste the contents of `Flush_Enclosure_260x140x62.FCMacro`.
3. Press **Ctrl + S** to save and click **Execute** (green play button).
4. **To customize dimensions:** Double-click **`Params`** in the Model tree, edit any value in **Column B**, and re-run the macro.

## Exporting Flat Patterns (DXF) for Laser Cutting
1. Switch to the **SheetMetal** workbench in FreeCAD (installable via **Tools → Addon Manager**).
2. Select the bottom face of `Base_Chassis` (or top face of `Top_Cover`) and click **Unfold**.
3. Export the resulting flat sketch/solid as a **`.dxf`** file for CNC laser cutting and press-brake bending.

## License
Released under the [MIT License](LICENSE).
