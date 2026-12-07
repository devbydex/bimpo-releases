# Bimpo — BIM Process Optimization

Bimpo is an Autodesk Revit add-in for managing models, coordinating MEP openings,
and preparing sheets for issue. Its tools appear on the **Bimpo** ribbon tab.

Bimpo 0.2.0-beta, released November 28, 2026, expires on May 27, 2027 at 16:00 (UTC+00:00)
Starting May 14, users see one advance warning per Revit session. At expiry, Bimpo blocks new commands
and queued operations and asks the user to install an updated release. The offline check uses the workstation
clock. Changing it can affect enforcement.

## Compatibility

Revit 2027 toolkit with builds for Revit 2025.5 and 2026.5, targeting .NET 10 on Windows x64.

| Item | Destination relative to `%APPDATA%/Autodesk/Revit/Addins/<year>/` |
| --- | --- |
| Manifest | `Bimpo.addin` |
| Plugin and private dependencies | `Bimpo/` |
| Opening families | `Bimpo/Families/<year>/` for the selected Revit year |
| Shared parameter file | `Bimpo_MEP_Openings_SharedParameters.txt` beside `Bimpo.dll` |

## Features

| Panel | Tools |
| --- | --- |
| Model Management | [CAD Manager](#cad-manager), [Worksets](#worksets), [Link Checker](#link-checker), [Datum Checker](#datum-checker), [ParaMaayos](#paramaayos), [FamiLimpia](#familimpia), [Wipes](#wipes) |
| Modelling | [MEP Openings](#mep-openings), [Element by Coordinates](#element-by-coordinates) |
| Architecture | [Beam Opening](#beam-and-column-openings), [Column Opening](#beam-and-column-openings) |
| MEP | [MEP Connector Stub-out](#mep-connector-stub-out), [Elbows](#elbows), [Disconnect](#disconnect) |
| Structure | [Rebars](#rebars) |
| Documentation | [Navisworks exporter](#navisworks-exporter), [Printpo](#printpo), [Sheetpo](#sheetpo) |

Revit owns the tool windows. Modeless project windows close on a project switch or document close.
Use Revit **Undo** to reverse committed model operations.

### CAD Manager

| Action | Workflow |
| --- | --- |
| **Review** | Inspect each linked or imported CAD instance. The table shows scope, owner view, workset, pinning, and path. Use **Refresh** to reload the list. |
| **Locate** | Select an instance. Use **Open Owner View** for view-specific CAD or **Show in 3D** for model-wide CAD. |
| **Delete Selected** | Check the instances to remove and review the affected-element count before confirming. Bimpo unpins checked instances as part of deletion. |

### Worksets

| Action | Workflow |
| --- | --- |
| **Export Worksets** | Select **Export .xlsx** to save host and linked-model worksets in separate **Worksets** and **Links** worksheets. |
| **Import Worksets** | In a workshared project, select **Browse .xlsx…**. Review **Source**, **Visible**, and **Import Action**. Shift-select a range and toggle a checkbox to check or clear the eligible rows together. Select **Import Selected** to create missing worksets or update default visibility for matching host rows. |
| **Include Links** | Add worksets from the workbook’s **Links** worksheet. The second and later rows with the same name appear in red. Checking another eligible row with that name switches the selection to it. Linked-model rows create missing user worksets and preserve existing host workset settings. |

### Link Checker

| Tab or action | Workflow |
| --- | --- |
| **Revit** | Review Overlay or Attachment and the four coordinate summaries. Select a link to inspect its host, link and difference values. |
| **CAD Formats**, **PDF**, and **Images** | Review each reference’s path, status, and pinning. |
| **Apply Pin Changes** | Toggle the editable **Pinned** checkboxes and select **Apply Pin Changes** to save them. References deleted since the window opened are skipped and counted in the message. |

**Status** shows Revit's link status: Loaded, Unloaded, Not Found, Unloaded for Me, In Closed
Workset or Needs Upgrade. Reopen Link Checker to see changes made in Revit while it is open.

**Shared Coordinates** checks the placed link’s shared origin, elevation, orientation, and
mirroring against the site the instance is placed at, or the linked model's current site when
it is Not Shared. It uses a 5 mm displacement tolerance and a 0.000001° rotation allowance.
**Project Base Point** reports the 3D distance between the host PBP at its current site and
the link PBP at the instance's site, plus the signed Angle to True North difference.
**Survey Point** reports the distance between the host and link survey points once the link
is placed, both read in host shared coordinates. The detail panel shows each component as
link minus host.
**After placement** shows the distance between the placed PBPs and their True North heading
difference. **Link Placement** reports the instance translation length and plan rotation,
with signed X/Y/Z translation in host axes below.

### Datum Checker

Choose the **Reference model** and the models to **Compare**, then select **Check**. Set
**Name matching** to exact or to ignore case and spaces, and choose whether **Levels** compares
elevations or names only. Position and angle tolerances default to 1 mm and 0.01°.

| Status | Meaning |
| --- | --- |
| **Missing** or **Extra** | The datum is only in the reference or only in the compared model. |
| **Moved** | A grid is off the reference line or rotated, an arc grid's centre or radius differs, or a level's elevation differs beyond tolerance. |
| **Renamed** | A datum sits at a reference datum's position under another name. |
| **Duplicate** | Two datums in one model share a position or elevation. |
| **Short** | A grid's extent stops short of a level, so plans of that level may not show it. |
| **Different base** | A level is measured from a different base point than the reference. |
| **Not monitored** or **Unpinned** | A host datum lacks the Copy/Monitor link other host datums have, or can be moved by accident. |

Tick host rows and select **Fix Host Datums** to give renamed datums the reference name and pin
unpinned ones. **Rename matching plan views** also renames plan views named after a renamed
level. **Issues only** hides matching rows. Multi-segment grids are compared by name only.

### ParaMaayos

| Project tab | Workflow |
| --- | --- |
| **Parameters** | Create shared parameters and manage existing project parameters. **Group Under** offers project-specific groups. **Description** is the last column. |
| **Categories** | Right-click **Assign…** and use the discipline checkboxes to filter top-level categories. **Clear** empties the draft assignment, and **Revert Category Changes** restores the saved assignment. **Apply to Project** saves eligible changes from both project tabs and skips rows that still need categories. |
| **Transfer** | Select family and shared parameters in name order. Use **Map Types** when family type names differ. **Apply Transfer** copies definitions, family type values, instance defaults, and formulas, including compatible missing formula dependencies. |
| **Families** | Add parameters and default values to selected loaded family definitions. |
| **Shared Editor** | Use **Open File** or **Change File** to load a shared parameter `.txt` file. **Parameter Type** groups choices by discipline. **Apply to Shared File** saves staged edits. Confirm **Delete** to remove saved definitions from the file immediately. |

Use **Import / Export** to exchange Excel workbooks (`.xlsx`) and Revit shared parameter files
(`.txt`). Transfer replaces differing values in mapped family types. In **Parameters** or
**Categories**, right-click **Delete** to delete a project parameter immediately and remove it
from both tabs.

In the Family Editor, **Parameters** edits values by family type, **Nested Associations** links
nested component parameters to the host family, and **Nested Type Selection** sets interchangeable
component types for each host family type.

### FamiLimpia

**Families** previews find-and-replace, prefix, and suffix changes to family or type names.
Search and category filters limit bulk actions. A family rename updates every type row in that family.
Use **Shift+click** to select a range, **Ctrl+click** to toggle a row, and **Ctrl+Shift+click** to add a range.

**Worksets** shows placed instances grouped by family and type. Open the tool from the view or
Revit selection you want to use. Filter by current workset, check the types, choose a destination,
and select **Stage assignment**. Ranges cover visible type rows. A family checkbox includes its
matching types even when collapsed.

**Undo** clears the active tab’s staged changes. **Apply** commits valid changes and leaves
failed changes in the preview with the Revit error. Correct a proposed name in its table cell and reapply.

### Wipes

| Tool | Workflow |
| --- | --- |
| **Unused Filters** | Review filters that are absent from all views and view templates. |
| **Unused View Templates** | Review templates that are assigned to no views. |
| **Unused Views** | Review unplaced views, schedules, legends, and dependent views. Bimpo protects the active view and primary views with placed dependents. |
| **Rooms Cleanup** | Review rooms marked **Redundant**, **Duplicate Number**, **Not Enclosed**, or **Not Placed**. Bimpo checks duplicate numbers within each phase and design option. |

Use **Refresh** to update the list. Check the items to remove and choose **Delete Selected** to
review the affected-element count before confirming.

### MEP Openings

Create sleeves and blockouts where linked MEP services pass through host walls or floors.
Configure the scan and sizing, then select **Create / Update Openings**.

| Tab | Workflow |
| --- | --- |
| **Model scope** | Choose **Entire model**, **Active view**, or **Selected walls/floors**. Set the host types, levels, MEP categories, and linked models to scan. Assign a discipline to each selected link. |
| **Sleeve sizing** | Map nominal circular service sizes to sleeve diameters in millimetres. Optionally ignore small services. Sizes without a mapping are skipped and reported in **Results**. |
| **Blockouts** | Set per-side clearance and optional width and height filters. Enable grouping and set the grouping gap to combine nearby services into a rectangular blockout. |
| **Results** | Review the run and use **Select in Revit** to locate an opening. Locked openings retain their manual edits. Use **Remove Selected Obsolete** to remove the obsolete openings you select. |
| **Settings Transfer** | Import or export settings as JSON. Select **Save Settings** to keep the settings in the active project. |

Bimpo recognises legacy opening records and preserves their shared parameter GUIDs.

### Element by Coordinates

Enter coordinates in metres using the active shared site. For supported **2D placement**, select
a plan view or level. Bimpo uses its elevation and disables the Z fields. Select **Place Elements**
when the rows are ready.

| Placement | Workflow |
| --- | --- |
| **Point-based** | Place model families using one X, Y, and Z coordinate per row. |
| **Line-based model families and Model Lines** | Enter start and end coordinates. Use **2D placement** to place them at the selected view or level elevation. |
| **Walls** | Choose architectural, structural, or curtain walls. Enter start and end coordinates and an **Unconnected Height (m)** for each row. |
| **Structural Framing** | Choose beams, braces, or trusses. Enter start and end coordinates and use **2D placement** for a level span when needed. |
| **MEP Segments** | Choose ducts, pipes, conduits, or cable trays. Set the diameter or width and height in millimetres for the whole batch. Select a system type for ducts or pipes. |
| **Boundary & Separation Lines** | Choose a floor plan for room or space separation lines, or an area plan for area boundary lines. Enter the start and end X and Y coordinates. |
| **Grids** | Enter start and end X and Y coordinates and select the target plan view or level. |

For 3D placements that use a reference level, Bimpo chooses the nearest level at or below the
point or start elevation and falls back to the lowest level.

### Beam and Column Openings

**Beam Opening** cuts Wall Openings in architectural walls where linked beams pass through.
**Column Opening** cuts Vertical Openings in architectural floors and ceilings where linked
columns pass through.

| Step | Workflow |
| --- | --- |
| **Set up** | For columns, choose whether to **Cut through** floors, ceilings, or both. Choose **Where to look**: the entire model, the active view, or hosts you select in Revit. Choose the **Linked model** and the gap around each beam or column. Use **Preview** to show the opening shape. |
| **Find** | Select **Find beams** or **Find columns**. New and out-of-date rows are ticked. Beams running along a wall within 15° are skipped, and angled crossings cover the beam's footprint through the wall. Round columns get circular openings and other columns get a rectangle lined up with the column. Thin ceilings are cut at their height. |
| **Create Openings** | Create, update, or remove the ticked openings. Confirm before Bimpo removes openings that are no longer needed. |
| **Reload** | Update and move existing openings to follow their linked beams or columns. |

Bimpo leaves openings edited by hand and openings from unloaded links unchanged.

### MEP Connector Stub-out

| Step | Workflow |
| --- | --- |
| **Select elements** | Pick MEP runs, equipment, fixtures, or fittings in Revit, then select **Finish**. |
| **Create stubs** | Bimpo creates 250 mm stubs on unused physical pipe, duct, conduit, and cable tray connectors. It inherits a compatible run type where possible and otherwise uses a compatible project type. For ducts, the type must match the connector shape. |
| **Review skipped connectors** | Expand the results dialog to see individual connector errors. Bimpo rolls back failed connectors and keeps successfully created stubs when Revit commits the run. |

### Elbows

Choose **Elbow Up 90°**, **Elbow Down 90°**, **Elbow Down 45°**, **Elbow Left 90°**, or
**Elbow Right 90°** from the **Elbows** split button. Select the open end of a pipe, duct,
conduit, cable tray, or fitting. Bimpo adds an elbow and a new leg of the run's type and size.

Left and right follow the run as seen from above. A vertical end turns relative to the active
view. **Elbow Down 45°** needs a horizontal run end. A fitting or equipment end first gets a
short stub, and the bend starts at its open end. Flex runs and placeholders are not supported.

### Disconnect

Select a pipe, duct, conduit, cable tray, or MEP fitting. Bimpo disconnects it from every
element it connects to and reports the number of connections broken.

### Rebars

| Tool | Workflow |
| --- | --- |
| **Column Rebar** | Select a vertical structural column. Set longitudinal bars for each pair of faces, then ties with alternating hook placements and bottom, middle, and top confinement zones or a uniform layout. |
| **Beam Rebar** | Select a straight beam. Set top and bottom bars, an optional middle layer, top support bars, and side bars. Set stirrups with hooks and start, middle, and end zones or a uniform layout. |
| **Wall Rebar** | Select a straight structural wall. Add the exterior or interior face and set vertical and horizontal bar types and spacing. |
| **Slab Rebar** | Select a structural floor. Add top or bottom bars and set the bar types and spacing in each direction. |

Each selected host keeps its own settings. Use **Show 3D Preview** to review the proposed bars
in 3D, elevation, plan, or section. Select **Create Rebar** and confirm the summary. Bimpo adds
the new bars alongside existing reinforcement. The model needs at least one Rebar Bar Type.

### Navisworks exporter

Install the Autodesk NWC Export Utility matching your Revit year, then choose
**Bimpo → Documentation → Navisworks Exporter**. Without the utility, the exporter still opens
and links to Autodesk's download page, but you can't export until you install it and restart
Revit.

- **This model** exports the entire project, the current 3D view or selected elements. For
  selected elements, use **Select elements** to pick them in the model; the window hides
  while you pick. Choose an output folder to enable Export.
- **Batch** exports several models in one run. Add every opened model, including cloud
  models, or `.rvt` files. For each model, export the whole model, views whose names match
  your keywords, or picked views. Files that aren't open in Revit are opened in the
  background, detached from central, and closed without saving. Bimpo remembers your last
  batch. To take a model out of it, right-click and choose **Remove from batch**, or press
  Delete.
- **Settings** holds the conversion settings both tabs use. **Save Settings** keeps them for
  next time.

| Export | Example file |
| --- | --- |
| Entire project or whole model | `North Wing.nwc` |
| A 3D view | `North Wing - Coordination.nwc` |
| Selected elements | `North Wing - Selection.nwc` |

### Printpo

| Tab or control | Workflow |
| --- | --- |
| **Sheets** | Select sheets or Revit sheet sets. Build filenames with **Add Parameter**, **Add Text**, and a separator, then select **Preview**. |
| **Settings** | Configure PDF, DWG, DXF, or DWF/DWFx output. PDF defaults to the paper size and orientation detected from title blocks. |
| **Export** | Choose a destination folder and whether to keep files together or split them by format. Review the output and select **Create**. |
| **Naming Preset** | Manage personal naming presets beside the logo in the olive header. Use **Import / Export** to exchange JSON presets. Printpo remembers the last-used preset per saved project. |

### Sheetpo

| Tab | Workflow |
| --- | --- |
| **Sheet List** | Create, edit, or duplicate sheets. Review the staged changes and select **Apply Sheet**. |
| **View List** | Place views, legends, and schedules in sheet slots. Use **View Manager** to manage views and **Apply View** to save staged changes. |
| **Revision List** | Assign revisions to sheets and select **Apply Revision**. Use **Revisions** to open Revit’s native Sheet Issues/Revisions dialog. |

Each tab supports Excel workbooks through **Import / Export**. Sheet and revision imports stage
selected changes. View List imports apply eligible changes after workbook matching. Sheetpo displays
its icon in the title bar and uses the olive header.

## Support and Feedback

For installation help or to report a problem, include your Bimpo release version and your exact Revit ersion, and any error message you saw.

Developer: https://github.com/devbydex

Feedback: https://forms.gle/qqUbzfKQ9w91MaHQA

Support: bimpo.solutions@gmail.com

Donate: https://buymeacoffee.com/devbydex

Copyright © 2026 Bimpo. All rights reserved.

## License

Refer to the license terms accompanying the Bimpo release you download.
Autodesk Revit and Microsoft .NET are supplied separately under their respective
license terms.
