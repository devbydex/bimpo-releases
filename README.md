# Bimpo — BIM Process Optimization

Bimpo is an Autodesk Revit add-in for managing models, coordinating MEP openings,
and preparing sheets for issue. Its tools appear on the **Bimpo** ribbon tab.

Bimpo 0.2.0-beta, released December 12, 2026, expires on June 12, 2027 at 16:00 (UTC+0).
Starting May 29, users see one advance warning per Revit session. At expiry, Bimpo
blocks new commands and queued operations and asks the user to install an updated
release. The offline check uses the workstation clock. Changing it can affect enforcement.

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
| View | [Select by Category](#select-by-category), [Isolate](#isolate), [Match Graphics](#match-graphics) |
| Modelling | [MEP Openings](#mep-openings), [Element by Coordinates](#element-by-coordinates) |
| Architecture | [Beam Opening](#beam-and-column-openings), [Column Opening](#beam-and-column-openings) |
| MEP | [MEP Connector Stub-out](#mep-connector-stub-out), [Elbows](#elbows), [Disconnect](#disconnect) |
| Structure | [Rebars](#rebars), [Rebar Schedule](#rebar-schedule) |
| Documentation | [Navisworks exporter](#navisworks-exporter), [Printpo](#printpo), [Sheetpo](#sheetpo), [Pattern Maker](#pattern-maker) |

Revit owns the tool windows. Modeless project windows close on a project switch or document
close. When a tool asks you to pick in Revit, its window hides and comes back on **Finish** or
**Esc**. Use Revit **Undo** to reverse committed model operations.

Every tool has a help page with its steps, settings and messages. Select **?** in a window's
title bar or press **F1** to open it in your browser. For tools without a window, hover over the
ribbon button and press **F1**. The pages install with the add-in and work offline.

### CAD Manager

| Action | Workflow |
| --- | --- |
| **Review** | Inspect each linked or imported CAD instance: scope, owner view, workset, pinning and path. **Refresh** reloads the list. |
| **Locate** | Select an instance. Use **Open Owner View** for view-specific CAD or **Show in 3D** for model-wide CAD. |
| **Delete Selected** | Check the instances to remove and review the affected-element count before confirming. Bimpo unpins checked instances as part of deletion. |

### Worksets

| Action | Workflow |
| --- | --- |
| **Export Worksets** | Select **Export .xlsx** to save host and linked-model worksets in separate **Worksets** and **Links** worksheets. |
| **Import Worksets** | In a workshared project, select **Browse .xlsx…** and review **Source**, **Visible** and **Import Action**. Shift-select a range to toggle its eligible rows together. **Import Selected** creates missing worksets or updates default visibility for matching host rows. |
| **Include Links** | Adds worksets from the **Links** worksheet. Repeated names after the first appear in red, and checking one switches the selection to it. Linked rows create missing user worksets and keep existing host settings. |

### Link Checker

| Tab or action | Workflow |
| --- | --- |
| **Revit** | Review Overlay or Attachment and the four coordinate checks below. Select a link to see its host, link and difference values. |
| **CAD Formats**, **PDF** and **Images** | Review each reference's path, status and pinning. |
| **Apply Pin Changes** | Toggle the editable **Pinned** checkboxes and apply them. References deleted since the window opened are skipped and counted. |

| Check | What it reports |
| --- | --- |
| **Status** | Revit's link status: Loaded, Unloaded, Not Found, Unloaded for Me, In Closed Workset or Needs Upgrade. Reopen Link Checker to see changes made while it's open. |
| **Shared Coordinates** | The placed link's shared origin, elevation, orientation and mirroring against the site it's placed at, or its current site when Not Shared, within 5 mm and 0.000001°. |
| **Project Base Point** | The 3D distance between the host and link base points at their sites, and the signed Angle to True North difference. |
| **Survey Point** | The distance between the host and link survey points once placed, in host shared coordinates. The detail panel shows each component as link minus host. |
| **After placement** and **Link Placement** | The distance and True North difference between the placed base points, and the instance's translation and plan rotation, with signed X/Y/Z in host axes. |

### Datum Checker

| Step | Workflow |
| --- | --- |
| **Check** | Choose the **Reference model** and the models to **Compare**. Set **Name matching** to exact or to ignore case and spaces, and **Levels** to compare elevations or names only. Tolerances default to 1 mm and 0.01°. |
| **Review** | Read each row's status below. **Issues only** hides matching rows. Multi-segment grids are compared by name only. |
| **Fix Host Datums** | Tick host rows to give renamed datums the reference name and pin unpinned ones. **Rename matching plan views** also renames plan views named after a renamed level. |

| Status | Meaning |
| --- | --- |
| **Missing** or **Extra** | The datum is only in the reference or only in the compared model. |
| **Moved** | A grid is off the reference line or rotated, an arc grid's centre or radius differs, or a level's elevation differs beyond tolerance. |
| **Renamed** | A datum sits at a reference datum's position under another name. |
| **Duplicate** | Two datums in one model share a position or elevation. |
| **Short** | A grid stops short of a level, so plans of that level may not show it. |
| **Different base** | A level is measured from a different base point than the reference. |
| **Not monitored** or **Unpinned** | A host datum lacks the Copy/Monitor link other host datums have, or can be moved by accident. |

### ParaMaayos

| Project tab | Workflow |
| --- | --- |
| **Parameters** | Create shared parameters and manage existing project parameters. **Group Under** offers project-specific groups. Right-click **Delete** removes a project parameter immediately. |
| **Categories** | Right-click **Assign…** and filter top-level categories by discipline. **Clear** empties the draft and **Revert Category Changes** restores the saved assignment. **Apply to Project** saves eligible changes from both project tabs. |
| **Transfer** | **Select Family** hides the window while you pick a family instance. Choose family and shared parameters, use **Map Types** when type names differ, then **Apply Transfer** to copy definitions, type values, instance defaults and formulas. |
| **Families** | Add parameters and default values to selected loaded family definitions. |
| **Shared Editor** | **Open File** or **Change File** loads a shared parameter `.txt` file. Stage edits and select **Apply to Shared File**; a confirmed **Delete** removes definitions immediately. |

| Mode or action | Workflow |
| --- | --- |
| **Import / Export** | Exchange Excel workbooks (`.xlsx`) and Revit shared parameter files (`.txt`). Transfer replaces differing values in mapped family types. |
| **Family Editor** | **Parameters** edits values by family type, **Nested Associations** links nested component parameters to the host family, and **Nested Type Selection** sets interchangeable component types per host type. |

### FamiLimpia

| Tab or action | Workflow |
| --- | --- |
| **Families** | Preview find-and-replace, prefix and suffix changes to family or type names. Search and category filters limit bulk actions, and a family rename updates its type rows. **Shift+click** selects a range, **Ctrl+click** toggles a row and **Ctrl+Shift+click** adds a range. |
| **Worksets** | Placed instances by family and type, from the view or selection you opened the tool with. Filter by current workset, check types, choose a destination and **Stage assignment**. A family checkbox includes its matching types even when collapsed. |
| **Undo** and **Apply** | **Undo** clears the active tab's staged changes. **Apply** commits valid changes and leaves failed ones in the preview with the Revit error; correct a name in its cell and reapply. |

### Wipes

| Tool | Workflow |
| --- | --- |
| **Unused Filters** | Review filters that are absent from all views and view templates. |
| **Unused View Templates** | Review templates that are assigned to no views. |
| **Unused Views** | Review unplaced views, schedules, legends and dependent views. Bimpo protects the active view and primary views with placed dependents. |
| **Rooms Cleanup** | Review rooms marked **Redundant**, **Duplicate Number**, **Not Enclosed** or **Not Placed**. Duplicate numbers are checked within each phase and design option. |

Use **Refresh** to update the list. Check the items to remove and choose **Delete Selected** to
review the affected-element count before confirming.

### Select by Category

| Step | Workflow |
| --- | --- |
| **Look in** | Choose **Active view**, **Current selection** or **Entire project**. |
| **Check categories** | Show all, model or annotation categories, or search by name. **Check All** and **Check None** act on the rows shown. Bimpo remembers the checked categories per project on your computer. |
| **Select** or **Pick in View** | **Select** selects every element of the checked categories. **Pick in View** lets you click or box-select in the view, limited to those categories, then **Finish**. |

### Isolate

Select elements and run **Isolate**, or run it first and pick them.

| Option | Workflow |
| --- | --- |
| **Temporary** | Uses Revit's Temporary Hide/Isolate, which isn't saved with the model. **Reset Temporary Hide/Isolate** brings everything back. |
| **Permanent** | Hides every other element in the view. Use **Reveal Hidden Elements** to show them again. |
| **Duplicate the view first** | Isolates in a named copy, with or without detailing, and leaves the original view as it was. A 3D copy gets a section box around the elements. |

### Match Graphics

| Step | Workflow |
| --- | --- |
| **Source** | Select one element before you run the tool, or pick it when asked. |
| **Copy these overrides** | Choose from projection lines, surface patterns, cut lines, cut patterns, halftone and transparency. Each shows the source's current value. |
| **Pick Targets** | Click elements in the view and press **Esc** to finish. The whole run is one Undo step. |

Match Graphics copies By Element overrides in the active view. Overrides the source doesn't
have are cleared on the targets; view filters and object styles stay as they are.

### MEP Openings

Create sleeves and blockouts where linked MEP services pass through host walls or floors.
Configure the scan and sizing, then select **Create / Update Openings**.

| Tab | Workflow |
| --- | --- |
| **Model scope** | Choose **Entire model**, **Active view** or **Selected walls/floors**, picked with the window hidden. Set the host types, levels, MEP categories and linked models, and a discipline for each link. |
| **Sleeve sizing** | Map nominal circular service sizes to sleeve diameters in millimetres, and optionally ignore small services. Sizes without a mapping are skipped and reported in **Results**. |
| **Blockouts** | Set per-side clearance and optional width and height filters. Grouping combines nearby services into one rectangular blockout within the grouping gap. |
| **Results** | Review the run. **Select in Revit** shows a result with the window hidden until **Esc** clears the selection. Locked openings keep manual edits, and **Remove Selected Obsolete** removes the obsolete openings you select. |
| **Settings Transfer** | Import or export settings as JSON. **Save Settings** keeps them in the active project. |

Bimpo recognises legacy opening records and preserves their shared parameter GUIDs.

### Element by Coordinates

Choose the **Input units** and enter coordinates in the active shared site. For supported **2D
placement**, select a plan view or level; Bimpo uses its elevation and disables the Z fields.
Select **Place Elements** when the rows are ready.

| Placement | Workflow |
| --- | --- |
| **Point-based** | Place model families using one X, Y and Z coordinate per row. |
| **Line-based model families and Model Lines** | Enter start and end coordinates. Use **2D placement** to place them at the selected view or level elevation. |
| **Walls** | Choose architectural, structural or curtain walls. Enter start and end coordinates and an **Unconnected Height** for each row. |
| **Structural Framing** | Choose beams, braces or trusses. Enter start and end coordinates and use **2D placement** for a level span when needed. |
| **MEP Segments** | Choose ducts, pipes, conduits or cable trays. Set the diameter, or width and height, in millimetres for the batch, and a system type for ducts or pipes. |
| **Boundary & Separation Lines** | Choose a floor plan for room or space separation lines, or an area plan for area boundary lines, then enter start and end X and Y. |
| **Grids** | Enter start and end X and Y coordinates and select the target plan view or level. |

For 3D placements that use a reference level, Bimpo chooses the nearest level at or below the
point or start elevation and falls back to the lowest level.

### Beam and Column Openings

**Beam Opening** cuts Wall Openings in architectural walls where linked beams pass through.
**Column Opening** cuts Vertical Openings in architectural floors and ceilings where linked
columns pass through.

| Step | Workflow |
| --- | --- |
| **Set up** | For columns, choose whether to **Cut through** floors, ceilings or both. Choose **Where to look**: the entire model, the active view, or hosts you pick in Revit with the window hidden. Choose the **Linked model** and the gap, and use **Preview** to show the opening shape. |
| **Find** | Select **Find beams** or **Find columns**; new and out-of-date rows are ticked. Beams along a wall within 15° are skipped, angled crossings cover the beam's footprint, round columns get circular openings and thin ceilings are cut at their height. |
| **Select in Revit** | Highlight rows to show each one's opening, or its linked beam or column, or its host. The window hides until **Esc** clears the selection; the ribbon button also brings it back. |
| **Create Openings** | Create, update or remove the ticked openings. Bimpo asks before removing openings that are no longer needed. |
| **Reload** | Update and move existing openings to follow their linked beams or columns. |

Bimpo leaves openings edited by hand and openings from unloaded links unchanged.

### MEP Connector Stub-out

| Step | Workflow |
| --- | --- |
| **Select elements** | Pick MEP runs, equipment, fixtures or fittings in Revit, then select **Finish**. |
| **Create stubs** | Bimpo creates 250 mm stubs on unused physical pipe, duct, conduit and cable tray connectors, with a compatible run or project type. For ducts, the type must match the connector shape. |
| **Review skipped connectors** | Expand the results dialog for individual connector errors. Failed connectors roll back and successful stubs stay when Revit commits the run. |

### Elbows

Choose a direction from the **Elbows** split button and pick the open end of a pipe, duct,
conduit, cable tray or fitting. Bimpo adds an elbow and a new leg of the run's type and size.
A fitting or equipment end first gets a short stub. Flex runs and placeholders aren't supported.

| Button | Bend |
| --- | --- |
| **Elbow Up 90°** | Turns the run straight up. |
| **Elbow Up 45°** | Tilts the run 45° up. Repeat it to go straight up; after **Down 45°** it brings the run back level. |
| **Elbow Down 90°** | Turns the run straight down. |
| **Elbow Down 45°** | Tilts the run 45° down. Repeat it to go straight down. Both 45° tilts need an end that isn't vertical. |
| **Elbow Left 90°** and **Elbow Right 90°** | Turn square to the run, seen from above. A vertical end turns relative to the active view. |
| **Elbow Left 45°** and **Elbow Right 45°** | Turn 45° to the side, seen from above, so eight in a row go full circle. A vertical end leans relative to the active view. |

### Disconnect

| Step | Workflow |
| --- | --- |
| **Select** | Use the MEP elements already selected in Revit, or pick pipes, ducts, conduits, cable trays or MEP fittings and select **Finish**. |
| **Disconnect** | Bimpo breaks every connection of the selected elements in one Undo step. A connection between two selected elements counts once. |
| **Review** | The summary reports connections and elements, and notes any element that wasn't connected. Nothing to disconnect adds no Undo step. |

### Rebars

| Tool | Workflow |
| --- | --- |
| **Column Rebar** | Select vertical structural columns. Set bars for each pair of faces, offset from the concrete ends (negative extends into the footing or up for a lap splice). Ties start 50 mm from the slab faces, with alternating hooks and confinement zones or a uniform layout. |
| **Beam Rebar** | Select straight beams. The columns and structural walls along a beam split it into spans; tick or untick supports on the **Beam** tab to change them. Set top and bottom bars, offset from the concrete ends past the end cover (negative extends into the support), an optional middle layer, top support bars and side bars. Bars over the stock length, 12 m by default, split into lapped pieces. Stirrups start 50 mm from each support face, in start, middle and end zones or a uniform layout. |
| **Wall Rebar** | Select straight structural walls. Add exterior and interior face bars, cross-ties that link the faces in a staggered or aligned pattern, and U-bars at free ends. |
| **Slab Rebar** | Select structural floors. Add top and bottom bars in X and Y, U-bars along straight outer edges and chairs between the layers. |
| **Foundation Rebar** | Select flat, rectangular pile caps. Add bottom bars in X and Y that rest on the pile heads, optional top bars and closed side bars. |
| **Rebar Coordination Rules** | Set the project rules that keep the bars of different rebar tools apart: clear gap, beam–column joints, crossing beams, slabs, walls and pile caps. **Show Preview** draws a sample joint as you edit. **Save Rules** keeps them in the model for everyone on the project. |
| **Rebar Clash Check** | Check the selected elements, the active view or the whole model for bars of different elements that overlap. **Show** zooms to a clash and **Select Clashing Bars** selects them all. |

| Control | Workflow |
| --- | --- |
| **Same Inputs for All** | With two or more hosts, every host that **Follows** the starred reference uses its inputs. Untick **Follows** to give a host its own; size, covers read from the model and a beam's supports stay per host. |
| **Show 3D Preview** | Review the proposed bars in 3D, elevation, plan or section. **Full size** maximizes the window for the preview. Shift+drag orbits, drag pans, Ctrl+drag zooms to a box, the wheel zooms at the cursor and a double-click fits. Elevation shows the stirrup or tie zones. |
| **Coordination** | Review the elements around the host, the bars already in them and what this run does about them under the project rules. Choose whether it may move a neighbour's bars and whether to check for clashes afterwards. |
| **Create Rebar** | Confirm the summary, which lists how each host gets its inputs. Bimpo adds the new bars alongside existing reinforcement. The model needs at least one Rebar Bar Type, and column ties and beam stirrups use Stirrup / Tie hook types. |

### Rebar Schedule

Reinforce the columns first, then draw their schedule from the rebar in the model.

| Step | Workflow |
| --- | --- |
| **Groups** | Check the column groups to draw. Each shows its mark, levels and column count, and notes columns that differ from the rest of the group. |
| **Schedule** | Set the title, marks per row, section scale and whether to show the concrete strength. The preview updates as you edit. |
| **Create Schedule** | Draw it as a new drafting view or legend and optionally place it on a sheet. A legend needs an existing legend in the project to copy. |

The schedule is lines and text, so it doesn't follow later rebar changes; run the tool again to
redraw it. Pile cap and beam schedules aren't available yet.

### Navisworks exporter

Install the Autodesk NWC Export Utility matching your Revit year, then choose
**Bimpo → Documentation → Navisworks Exporter**.

| Tab | Workflow |
| --- | --- |
| **This model** | Export the entire project, the active 3D view or selected elements. **Select elements** hides the window while you pick and reopens it where it was. Choose an output folder; Export becomes available once it's set. |
| **Batch** | Add opened models and files, then export each model or its matching or picked 3D views. Files open detached with the chosen worksets and close without saving. Damaged files retry with Audit, and Desktop Connector copies of cloud models are blocked when added. A CSV report lists every file. |
| **Settings** | Set coordinates, linked models, parameters and conversion options, then **Save Settings**. |

| Scope | Example file |
| --- | --- |
| Entire project | `North Wing.nwc` |
| Current 3D view | `North Wing - Coordination.nwc` |
| Selected elements | `North Wing - Selection.nwc` |

### Printpo

| Tab or control | Workflow |
| --- | --- |
| **Sheets** | Select sheets or Revit sheet sets. Build filenames with **Add Parameter**, **Add Text** and a separator. **Name Preview** updates for every sheet as you edit and says in red why a name can't be used. |
| **Settings** | Configure PDF, DWG, DXF or DWF/DWFx output. PDF defaults to the paper size and orientation detected from title blocks. |
| **Export** | Choose a destination folder and whether to keep files together or split them by format. Review the output and select **Create**, which stays disabled while a selected sheet has an invalid file name. |
| **Naming Preset** | Manage personal naming presets beside the logo. **Import / Export** exchanges JSON presets, and Printpo remembers the last preset per saved project. |

### Sheetpo

| Tab | Workflow |
| --- | --- |
| **Sheet List** | Create, edit or duplicate sheets. Review the staged changes and select **Apply Sheet**. |
| **View List** | Place views, legends and schedules in sheet slots. Use **View Manager** to manage views and **Apply View** to save staged changes. |
| **Revision List** | Assign revisions to sheets and select **Apply Revision**. **Revisions** opens Revit's native Sheet Issues/Revisions dialog. |

Each tab supports Excel workbooks through **Import / Export**. Sheet and revision imports stage
the selected changes; View List imports apply eligible changes after workbook matching.

### Pattern Maker

| Step | Workflow |
| --- | --- |
| **Draw one tile** | In a drafting view, draw one tile of the pattern with detail lines, select them and run **Pattern Maker**. Lines that don't repeat from tile to tile are left out and counted. |
| **Set up** | Name the pattern and choose **Drafting** or **Model**. Adjust the scale, rotation and flips, and check the preview. |
| **Create Pattern** | Create the fill pattern, or replace one of the same name and type. **Create filled region** also makes a filled region type and a sample region beside the lines. |
| **Export PAT File** | Save the pattern as a `.pat` file in millimetres or inches. |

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
