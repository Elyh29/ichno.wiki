# Ichno PRO

Ichno PRO contains every feature of the free edition and adds six more, each in the panel where it belongs.
Each feature sits in the panel where it belongs: DXF in Output, CSV / Excel and balloons in Bill of Materials, manual dimensions in Dimensions, plus the Templates and Batch Export panels.

Install: disable the free Ichno first (one edition at a time), then Preferences ‣ Add-ons ‣ Install from Disk with the PRO zip.

## DXF export
- One DXF file per sheet, AutoCAD R12 format, declared in millimetres.
- Layers: VISIBLE, HIDDEN (dashed), DIMENSIONS, TEXT, FRAME.
- **Real Size (1:1)**, on by default: the views measure their true dimensions in the CAD tool. Off: paper millimetres, like the PDF.
- A bill of materials on a separate sheet becomes one more DXF file.
- Blender's own DXF import does not scale texts: import at scale 1, then scale by 0.001.

## BOM to CSV and Excel
`<number>-bom.csv` and `<number>-bom.xlsx`, with headers in the drawing language, a total row and a Sheet column when there are several sheets.

## Balloons
Numbered balloons (5 mm numbers in a 10 mm circle, ISO 6433) on the Front, Side, Top or Isometric view; one per row of the bill of materials, leader on a visible part of the matching object.

## Manual dimensions
1. **From 2 Vertices**: select two vertices in Edit Mode, click the button.
2. **From 3D Cursor**: place the 3D cursor on the first point, click; move it to the second point, click again.
3. **View**: Auto draws the true length; Front, Side or Top draws the distance seen in that plane.
4. **Name** is your own note (not drawn); **Remove Dimension** deletes the selected one.

## Title block templates
Save company, logo, author, ownership, custom fields, legend, sheet settings, standard and tolerances under a name; apply, delete, export or import them (one JSON file with the logo included).

## Batch export
All scenes of the current file, or every .blend of a folder: one drawing each, with its own settings. Cancel stops the batch.

Get Ichno PRO: https://ely29.gumroad.com/l/ichno-pro
