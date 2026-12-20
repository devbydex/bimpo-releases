# Bimpo — BIM Process Optimization

**Beta 0.3.1** · Released December 21, 2026 · Windows x64

Bimpo is an Autodesk Revit add-in for managing models, coordinating openings and
reinforcement, reviewing design changes, and preparing sheets for issue. Open the
**Bimpo Beta** ribbon tab to find the [tools](#features).

[Compatibility](#compatibility) · [Installation](#installation) · [Changelog](#changelog) · [Support and feedback](#support-and-feedback)

## Compatibility

| Revit version | Runtime |
| --- | --- |
| 2023 and 2024 | .NET Framework 4.8 |
| 2025 and 2026, including all updates | .NET 8 |

Beta 0.3.1 does not support Revit 2027.

## Installation

1. Close Revit and run `Bimpo-Setup.exe`. Setup does not require administrator rights.
2. Review and accept the license, then select the Revit versions you want to use. You can select a version before installing Revit.
3. Finish setup, start Revit, and open **Bimpo Beta**. Run setup again to change the selected versions.

Install only one edition of Bimpo at a time. The beta and Autodesk App Store editions
share an add-in ID, so Revit can load only one. Uninstall the existing edition before switching.

Setup installs the bundle in `%APPDATA%\Autodesk\ApplicationPlugins\BimpoBeta.bundle`.
Each selected Revit version has a folder under `Contents\<year>\` containing the add-in
manifest, the Bimpo assemblies, opening families, and shared parameters.
All selected versions share one offline help site in `Contents\Help\`.

To uninstall, open **Windows Settings → Apps → Installed apps**, find **Bimpo Beta**,
and choose **Uninstall**. Your settings remain in `%APPDATA%\Bimpo\RevitToolkit`.

### Beta expiry

Beta 0.3.1 works through **June 21, 2027, at 11:59 PM Manila time (UTC+8)**.
During the last 14 days, Bimpo displays one reminder per Revit session. At midnight
on June 22 (16:00 UTC on June 21), Bimpo disables open tool windows and blocks new
commands and queued operations. Install an updated build to continue. The offline check uses the
workstation clock.

## Features

| Panel | Tools |
| --- | --- |
| Model Management | [CAD Manager](#cad-manager), [ParaMaayos](#paramaayos), [FamiLimpia](#familimpia), [Worksets](#worksets), Checks ([Link Checker](#link-checker), [Datum Checker](#datum-checker)), [Wipes](#wipes) |
| View | [By Category](#select-by-category), [Isolate](#isolate), [Match Graphics](#match-graphics) |
| Modelling | [Element by Coordinates](#element-by-coordinates), [MEP Openings](#mep-openings), [Beam Openings](#beam-and-column-openings), [Column Openings](#beam-and-column-openings), [Elbows](#elbows), [Connector Stub-out](#mep-connector-stub-out), [Disconnect](#disconnect), [Rebar](#rebars), [Rebar Schedule](#rebar-schedule) |
| Documentation | [Navisworks exporter](#navisworks-exporter), [Printpo](#printpo), [Sheetpo](#sheetpo), [Pattern Maker](#pattern-maker) |
| Intelligence | [Delta](#delta), [Ripple](#ripple), [Headroom](#headroom), [Freeze](#freeze) |
| Bimpo | About |

Revit owns the tool windows. Modeless project windows close on a project switch or document
close. When a tool asks you to pick in Revit, its window hides and comes back on **Finish** or
**Esc**. Use Revit **Undo** to reverse committed model operations.

Press **F1** or select **?** in a tool window to open its offline help page in your
browser. For tools without a window, hover over the ribbon button and press **F1**.

Help includes 46 animated walkthroughs across 38 topics. Select a timeline segment
to jump to a step, or pause and replay an example. For release notes, open
**Getting started → What’s new in 0.3.1-beta**.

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

**Beam Openings** creates Wall Openings in architectural walls where linked beams pass through.
**Column Openings** creates Vertical Openings in architectural floors and ceilings where linked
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
**Bimpo Beta → Documentation → Navisworks Exporter**.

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

### Delta

Use Delta to compare the current host model with an earlier version.

| Action | Workflow |
| --- | --- |
| **Settings → Tracking** | Set the movement and size tolerance and enter the Revit parameter names to track before saving a baseline. |
| **Save baseline** | Open a saved project before editing. Give the baseline a unique name. Delta and Ripple share the active baseline. |
| **Compare** | After editing, reopen Delta and compare. Filter **Changes** by level or result. Check possible replacements in **Match** before running Ripple. |
| **Model Preview** | Compare previous and current geometry. Drag to pan, Shift-drag to orbit in 3D, and scroll to zoom. Older baselines without geometry still support bounds and identity checks. |
| **Manage Baselines** | Switch, rename, delete, or exchange baselines as JSON. Exports include model identifiers, tracked values, and geometry. Deleting a baseline also deletes its review history. |
| **Review History** | Review Delta and Ripple decisions or export a filtered CSV. Bimpo stores decisions separately from snapshots. History is local by default and can be shared. |

### Ripple

Use Ripple to find elements near a change. For example, after moving a duct, check
whether any hangers remain along its previous route.

| Action | Workflow |
| --- | --- |
| **Settings → Models & Categories** | Choose the host or loaded links, select affected categories, and set the search distance (100 mm by default). |
| **Analyze** | Select a Delta baseline and run the analysis. **Element** identifies the potentially affected element. **Detail** shows which change triggered the result and whether it involved the old or new position. |
| **Model Preview** | Inspect the changed and affected geometry. **Overlap** indicates an estimated intersection, **Touching** a gap of at most 0.01 mm, and **Nearby** a gap within the search distance. **Unverified** means geometry was unavailable. Verify results in Revit. |
| **Review** | Select **Flag** for follow-up or **Mark reviewed** after checking. Use **Export CSV** to share the filtered results. |

### Headroom

Headroom measures vertical clearance above rooms, MEP spaces, or floors. For rooms
and spaces, sampling starts at the level plus the base offset. For floors, it starts
at the highest top face at each sample point plus the finish offset.

| Action | Workflow |
| --- | --- |
| **Models & Categories** | Select sources and obstructions in the host or loaded links. Choose levels and obstruction categories. |
| **Settings** | The default minimum is 2,100 mm with a 25 mm warning margin. Reduce grid spacing to catch smaller obstructions between samples. |
| **Check** | Bimpo creates a temporary 3D view and removes it after measurement. Only visible faces count. Check link loading, phases, and visibility if measurements are missing. |
| **By source** | Review the lowest clearance for each source. |
| **By obstruction** | List each distinct obstruction below the minimum per source and any sources without measurements. Passing sources are omitted. |
| **Create Section** | Select one measured finding or check several rows. Clear any **Unknown** rows first. Bimpo creates a dimensioned section for each finding or updates the existing section for the same source and obstruction. |
| **Verify** | Check the annotated measurement against the model and finished floor. After edits, run **Check** again and regenerate the section. |

| Result | Meaning with default settings |
| --- | --- |
| **Fail** | At least one measurement is below 2,100 mm. |
| **Unknown** | No sample returned a measurement. Check room boundaries and view visibility. |
| **Incomplete** | Some samples missed and none of the measured points failed. |
| **Near limit** | All samples hit and the minimum is between 2,100 mm and 2,125 mm, excluding 2,125 mm. |
| **Pass** | All samples hit and the minimum is at least 2,125 mm. |

Open **Settings** from any Intelligence tool to change the section template, scale,
crop margin, and minimum far clip. **Reset to defaults** preserves approvals, baselines,
and review decisions. Settings apply to the current project and Windows profile.

### Freeze

Freeze records an approved condition for later review. It does not lock or restore elements.

| Action | Workflow |
| --- | --- |
| **Settings → Tracking** | Set tolerances and choose parameters for new approvals. Enable addition checks to find new elements within a saved scope. |
| **Create Freeze** | Name the approval, confirm the approver, and choose the entire model, preselected elements, a category, a level, a workset, a saved selection filter, or a system. Freeze approvals are separate from Delta baselines. |
| **Check Deviations** | Review moved, modified, or missing elements. A replacement with a new identity leaves the approved element marked missing. Fixed preselections cannot gain elements. To check for additions in older approvals without scope identifiers, recapture the scope first. |
| **Review** | Compare approved and current geometry in **Model Preview**. Select **Flag** or **Accept deviation** and enter a reason. Accepting a deviation preserves the approved snapshot. Export filtered results with **Export CSV**. |
| **Manage Freezes** | Inspect approvals, decisions, and outstanding deviations. Import, export, or rename an approval, or remove it along with its history. |

## Changelog

### Beta 0.3.1

**December 21, 2026** · Changes since Beta 0.3.0

- [Delta](#delta) compares captured geometry and tracked parameter values. **Model Preview** supports pan, orbit, and zoom. Reviewers can share decision history separately from snapshots.
- [Ripple](#ripple) checks nearby geometry at both the old and new positions. Choose models, categories, and a search distance.
- [Headroom](#headroom) checks rooms, MEP spaces, and floors in host and linked models using a temporary 3D view. Review results by source or obstruction.
- [Freeze](#freeze) adds configurable tolerances, parameter tracking, and optional checks for additions within a saved scope.
- Offline help adds 46 animated walkthroughs across 38 topics. Setup now includes license acceptance and installs one shared help folder.
- **Model Management** groups tools under **Worksets**, **Checks**, and **Wipes**. Find openings, routing, and reinforcement alongside coordinate placement in **Modelling**.
- Website and support links now use the Bimpo Solutions domain.

### Beta 0.3.0

**December 17, 2026** · Changes since Beta 0.2.0

#### Added

- **Intelligence** brings together [Delta](#delta), [Ripple](#ripple), [Headroom](#headroom), and [Freeze](#freeze) for model comparison, impact reviews, clearance checks, and approval tracking.
- **Select by Category**, **Isolate**, and **Match Graphics** provide new view and selection tools.
- **Pattern Maker** converts detail lines into fill patterns and exports `.pat` files.
- **Foundation Rebar**, **Rebar Schedule**, **Rebar Coordination Rules**, and **Rebar Clash Check** extend structural detailing and review.
- Beam reinforcement now supports automatic span detection and lap splicing. Wall and slab tools add cross-ties, end and edge U-bars, and chairs.
- **Navisworks Batch Export** supports saved settings, workset selection, and CSV reports.
- MEP tools add 45° elbows up, left, and right, plus multi-element disconnection.
- Offline help is available through **F1** and the title bar help button.
- Revit 2023 and 2024 are now supported.

#### Fixed

- Corrected rebar preview orbit direction, resizing, concrete face offsets, and stirrup start positions.
- Improved bar placement at intersections between beams, columns, walls, slabs, and pile caps.
- Corrected repeated downward 45° elbow placement.
- Navisworks retries damaged models with Audit, blocks Desktop Connector copies of cloud models, and preserves exports if temporary folder cleanup fails.
- Printpo refreshes sheet information after model edits. Tool windows hide during Revit selection.
- Corrected the default installer output directory.

#### Changed

- Updated tool title bars and ribbon icons for light and dark themes.
- Rebar tools now offer full-size 3D previews, Revit-style navigation, and shared inputs from a reference host.
- Navisworks Exporter now groups controls under **This Model**, **Batch**, and **Settings**.
- Printpo previews filenames as you edit and blocks export when a selected name is invalid.
- Sheetpo refreshes only affected sheets and views when applying changes.
- All updates of Revit 2025 and 2026 are supported. Setup installs a per-user bundle for selected versions.

#### Removed

- Revit 2027 support, the manual Printpo preview button, legacy vector ribbon icons, and separate per-version add-in installation.

### Beta 0.2.0

**December 6, 2026** · Changes since Beta 0.1.0

#### Added

- **Datum Checker** audits host grids and levels independently or against linked models and applies selected host corrections.
- **Beam Opening** and **Column Opening** cut architectural walls, floors, and ceilings for linked structural elements.
- **Elbows** creates 90° bends in four directions and downward 45° bends. **Disconnect** separates an element from connected runs.
- **Column Rebar**, **Beam Rebar**, **Wall Rebar**, and **Slab Rebar** support reinforcement previews and batch creation.
- **Navisworks Exporter** exports a model, active 3D view, or selection to NWC.
- Added support for Revit 2027.

#### Fixed

- Corrected Link Checker status reporting, shared site detection, survey point calculations, and selection after pin changes.
- Corrected grid matching, rounding discrepancies, decimal comma handling, and fixes applied outside the active Datum Checker tab.
- Corrected reinforcement measurements for rotated members and column tie spacing within available cover.
- Corrected left and right elbow direction and skipped beams running along walls when finding openings.

#### Changed

- Added dedicated Architecture, MEP, and Structure panels. Moved **MEP Connector Stub-out** to MEP.
- Updated Datum Checker tables, structural opening previews, host selection, and the ready-to-place count in Element by Coordinates.
- Elbow leg lengths now adapt to the connected run. Buttons and input panels use consistent styles.

#### Removed

- No tools from Beta 0.1.0 were removed.

### Beta 0.1.0

**November 28, 2026** · Initial beta release

#### Added

- **CAD Manager**, **Worksets**, **Link Checker**, **ParaMaayos**, and **FamiLimpia** support model audits, parameter management, family renaming, and workset assignments.
- **Wipes** identifies unused filters, templates, unplaced views and schedules, and rooms requiring cleanup.
- **MEP Openings**, **MEP Connector Stub-out**, and **Element by Coordinates** support sleeves, blockouts, connector runs, and coordinate-based placement.
- **Printpo** exports sheets with custom filenames and output settings. **Sheetpo** manages sheets, view placements, and revisions.
- The initial beta includes Excel workflows, a per-user Windows installer, and a six-month validity period for Revit 2025.5+ and 2026.5+.

#### Fixed

- Corrected Link Checker comparisons of shared coordinates, base points, and placement offsets.
- Made newly added shared parameter rows visible in the editor.

#### Changed

- Improved coordinate entry, parameter workbook labels, and bulk row selection.
- Expanded Link Checker details and added progress feedback when opening Sheetpo.

#### Removed

- No user-facing removals were documented for the initial beta.

## Support and Feedback

For installation help or a bug report, include your Bimpo version, exact Revit version
and update, steps to reproduce the issue, and any error message.

- [Bimpo Solutions](https://bimposolutions.com)
- [Send feedback](https://forms.gle/qqUbzfKQ9w91MaHQA)
- [Email support](mailto:support@bimposolutions.com)
- [Developer on GitHub](https://github.com/devbydex)
- [Donate](https://buymeacoffee.com/devbydex)

## License

Refer to the license terms accompanying your Bimpo release. Autodesk Revit and
Microsoft .NET are supplied separately under their respective license terms.

Copyright © 2026 Bimpo. All rights reserved.
