# VU2KD Parametric Sheet-Metal Enclosure (`260 × 140 × 62 mm`, `0.8 mm` MS)

Complete FreeCAD macro that generates both the **3D interlocked enclosure** and the **2D sheet-metal flat patterns (DXF-ready)** with bend deduction (`K-Factor = 0.44`) for laser cutting and CNC bending.

## Included Files
- **`VU2KD_BOX.FCMacro`**: Complete FreeCAD Python macro (copy directly into `C:/Users/Administrator/AppData/Roaming/FreeCAD/v1-1/Macro/`).

## What the Macro Creates
1. **`Params` (Editable Spreadsheet)**: Adjust `Width`, `Depth`, `Height`, `Thickness`, `K_Factor`, or any front/rear connector coordinate and re-run the macro.
2. **`Top_Cover_3D` & `Base_Chassis_3D`**: Complete 3D assembly preview.
3. **`DXF_Top_Cover_Flat_Pattern` & `DXF_Base_Chassis_Flat_Pattern`**: Unfolded 2D laser-cutting blanks with 90° bend lines included.
4. **Automatic DXF Export**: Saves `VU2KD_Top_Cover_Flat.dxf` and `VU2KD_Base_Chassis_Flat.dxf` directly into your FreeCAD Macro folder automatically when executed.

73 de VU2KD!
