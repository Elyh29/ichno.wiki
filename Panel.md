# The panel

Everything lives in the Ichno tab of the Sidebar, in the order you usually work, two levels at most.
Closed panels show a short summary of what is enabled in their header.

| Panel | What it holds |
| --- | --- |
| Ichno | Objects to draw, title, drawing number, Make Plan, Cancel, View in Blender |
| Views › Section Views, Style | Which views, front side, projection, standard › cutting planes › line weights, hidden lines, marked edges, layer colours |
| Sheet › Sheets by Collection, Output | Size, orientation, scale, units, language › several sheets in one PDF › folder, files, what opens when done |
| Annotations › Chain Dimensions, Coordinate Grid, Manual Dimensions | Overall size, centre lines, holes, chamfers › rows of parts › ruler or grid › your own dimensions and angles |
| Bill of Materials | Counting, collections, separate sheet |
| Title Block › Approval and Manufacturing, Revisions and Notes | Company, logo, author › tolerances, edges, material › revisions, fields, legend, remarks |

## Output
- **Folder**: where the files go. `//plan/` means a `plan` folder next to the .blend.
- **Folder per Drawing** (on by default): all files of a drawing go in `<Folder>/<Drawing No.>/`.
- **Files**: one checkbox per file: **PDF** (all the sheets in one file) and **SVG** (one file per sheet, with layers). An unticked format is not written.
- **When Done**: **Open the PDF** in your PDF reader, **View in Blender** (the viewer below, needs the SVG files) or **Nothing**.
- The files are named after the **Drawing No.** Characters Windows refuses (`: ? * < > |`) are replaced automatically.

## Viewer
**View in Blender** (next to Make Plan) shows the last drawing in an **Ichno** workspace (Image Editor), sheet by sheet:
- thumbnails of the sheets (click one to show it), previous / next sheet;
- layers on and off: visible lines, hidden lines, dimensions, text, frame…;
- **Fit** or **Paper Size**, **Draft / Normal / High** quality;
- **Save Sheet as PNG**, and **Back** to the workspace you were in.

The viewer reloads after each drawing and only shows the sheets of the last one.
