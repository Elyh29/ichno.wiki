# Bill of materials

Ichno counts the parts of the drawing and lists them above the title block, read from bottom to top (ISO 7573).

![Bill of materials counted by base name: 6 uprights, 3 storage boxes, 20 shelves, 12 feet, 5 back panels](images/bom.png)

- **Count by**:
  - **Base Name**: objects named `Shelf`, `Shelf.001`, `Shelf.002` count as 3 × Shelf;
  - **Collection**: one row per collection;
  - **Custom Property**: the value of a property you set on the objects (Object Properties ‣ Custom Properties), e.g. a part number.
- **Counted collections**: only these collections are counted; leave the list empty to count everything drawn.
- Linked and instanced collections (furniture from a library, for example) are drawn and counted as one part each.
- **Separate Sheet**: Auto puts the bill of materials on its own sheet at the end of the drawing above 30 rows; Always or Never force it. The drawing then shows “Bill of materials: see sheet n”.
- With **Sheets by Collection**, each sheet counts its own parts, and its **Bill of Materials** box decides whether it shows them.
