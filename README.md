# Bimpo — BIM Process Optimization

**Beta 0.4.0** · Released December 28, 2026 · Windows x64

Bimpo is an Autodesk Revit add-in for managing models, coordinating openings and
reinforcement, reviewing design changes, and preparing sheets for issue. Open the
**Bimpo Beta** ribbon tab to find the [tools](#features).

[Compatibility](#compatibility) · [Installation](#installation) · [Changelog](#changelog) · [Support and feedback](#support-and-feedback)

## Compatibility

| Revit version | Runtime |
| --- | --- |
| 2023 and 2024 | .NET Framework 4.8 |
| 2025 and 2026, including all updates | .NET 8 |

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

# Changelog

Released December 28, 2026 · Changes since Beta 0.3.1

## Added

- **Progress and Cancel** — Long runs of **MEP Openings**, **Rebar Clash Check**, **Rebar Schedule**, **ParaMaayos**, **FamiLimpia**, **Sheetpo**, and **Printpo** show the current step and can be cancelled. MEP Openings and FamiLimpia then undo the whole run. ParaMaayos, Sheetpo, and Printpo keep what is finished.
- **Question before closing** — **ParaMaayos**, **FamiLimpia**, **MEP Openings**, and **Sheetpo** ask before you close them with changes that aren't applied or saved.
- **CAD Manager** — **Refresh** reloads the list. CAD links without an instance are listed as **Not placed**, and you can delete them.
- **Wipes** — All four tools have a search box. In **Rooms Cleanup**, **Select in Revit** shows the highlighted room.
- **ParaMaayos** — Every table has a search box, and the Apply buttons show how many changes are waiting.
- **FamiLimpia** — **Match case** makes find and replace tell upper from lower case.
- **Match Graphics** — **Pick several targets at once** lets you click or box-select all targets before they change.
- **MEP Openings**
  - Pipes, ducts, conduits, and cable trays that cross a wall or floor up to 5° off square now get an opening with room for the slope. Steeper ones are reported with their angle.
  - **Count insulation on both sides** keeps the full clearance around insulated services. It is off by default.
  - **Results** can be filtered by status and saved with **Export CSV…**. The check box in the header selects every obsolete opening that isn't locked.
- **Element by Coordinates**
  - Place columns with a top level and work-plane families, and turn what you place with **Rotation (°)**.
  - **Paste** rows from Excel or use **Open CSV…**.
  - Placed rows are marked and left out of the next run until you change them.
  - **Join ends with neighbours** lets Revit join walls, beams, and braces with what they meet.
- **Connector Stub-out** — Enter a stub length from 10 to 10,000 mm. The tool uses the elements you already selected and says when none of them has an open connector.
- **Slab Rebar** — U-bars also go along the straight edges of openings of 300 mm or more, and along the free part of an edge that is only partly supported.
- **Rebar Schedule** — Choose the text type, and show the concrete strength in psi or MPa. When the ties at the two ends of a column differ, both spacings are written.
- **Sheetpo**
  - **Batch Actions** has **Renumber** and **Find and Replace** for sheet names.
  - **Copy Notes, Symbols and Images** takes these over when you duplicate a sheet.
  - **View Manager** has lists for **Detail Level**, **Discipline**, **Parts Visibility**, **Show Hidden Lines**, and **Underlay Orientation**.
- **Printpo** — **Clean up names** replaces characters that Windows doesn't allow in file names. **Rename Set** renames a sheet set.
- **Navisworks Exporter**
  - **Include linked CAD files** exports linked DWG and other CAD files with the model. It is on by default.
  - In a batch, each model can have its own **NWC name**.
  - **This model** remembers its output folder, and a finished export offers **Open the folder**.
- **Pattern Maker** — Arcs, circles, splines, and lines at odd angles become part of the pattern. A larger tile adds space around the lines.
- **Delta** — **Certain** marks pairs of the same type within 100 mm when no other element of that type is as close. **Confirm All Certain** confirms all that are listed.
- **Headroom** — Choose the **Phase** whose rooms or spaces are checked. The status line counts those without an area and those in other phases.

## Fixed

- **All tools**
  - A command that fails shows its error once instead of twice, and an error in a window's button is shown in a message.
  - Tool windows stay open when you cancel closing a project.
- **CAD Manager** — Lists CAD files that are linked from Autodesk Docs, with their path there. **Show in 3D** says which view it uses.
- **Wipes and CAD Manager** — One item that has to stay no longer blocks the whole deletion. It is left out and named. **Cancel** keeps your ticks.
- **Unused Views** — No longer lists the starting view, keynote schedules, or panel schedules and schedules filtered by sheet that are on sheets.
- **Unused View Templates** — No longer lists panel schedule templates or the template that a view type gives to its new views.
- **Unused Filters** — **Select All** skips saved selections.
- **Rooms Cleanup** — Checks duplicate numbers within each phase and design option. **Select All** skips placed rooms that only have a duplicate number.
- **Import Worksets** — Says at once that a project needs worksharing. Rows that need nothing say **No change**, and after an import every row says what it would do now.
- **Link Checker** — Reads the status of links from Autodesk Docs. **Note** says why a link can't be checked and what helps.
- **Datum Checker** — Says **Nothing to compare** when no link could be compared, and gives the reason for each mismatch. Elevations count from the host's Project Base Point.
- **ParaMaayos**
  - Imports shared parameters that only a loaded family uses.
  - Reads typed lengths and other measures in the project's units for every family.
  - Asks before a parameter is deleted and says how many elements or types hold a value.
  - In the Family Editor, each Apply is one Undo step, and an Excel import stages only the values that differ.
- **Isolate** — Keeps the members of groups, assemblies, curtain walls, stairs, railings, beam systems, and trusses visible. In a copy with detailing, the copied dimensions, tags, and notes stay visible too.
- **Match Graphics** — A target that Revit refuses no longer undoes the others.
- **Select by Category** — **Entire project** lists only categories with placed elements.
- **Beam Openings and Column Openings** — Openings that are still needed are no longer offered for removal when you find beams or columns again or select **Reload**. The gap starts with the one that your openings already have.
- **MEP Openings**
  - A service that is too large for its sleeve with insulation gets the next larger sleeve.
  - Openings of a link that was removed and added again are matched to the new link, instead of being made a second time.
  - A service through a curved or curtain wall is reported with the reason instead of failing.
  - Failed runs and openings give Revit's reason.
  - The tool opens in projects where two users saved its settings separately for the first time.
  - The name after **Active view** follows the view you open.
- **Element by Coordinates** — Names every row that needs a change at once, and accepts decimal commas when Windows uses them. When a value can't be converted to another unit, the list goes back to the unit in use.
- **Connector Stub-out and Elbows** — Stubs, elbows, and new legs get the insulation and lining of their run.
- **Rebar tools**
  - Elements that can't get bars are left out and named, and one element that Revit refuses no longer undoes the others.
  - Running a tool again asks whether to replace the bars it made before.
  - Wall ties stay out of openings and below sloped tops.
  - Column ties beside a sloping member are kept.
  - **Column Rebar** measures its tie zones from the faces of beams and slabs, so the ties below a deep beam keep the top zone's spacing. The uniform layout ends below the beam too.
- **Rebar Clash Check** — Also lists clashes with elements outside the selection or view.
- **Rebar Schedule** — Reads joint ties with their own spacing and leaves out steel, wood, and aluminium columns without rebar. Cells grow with the text.
- **Sheetpo**
  - Views that an Excel import places without a position take a free place instead of lying on top of each other.
  - The number of a placeholder sheet counts as taken, and the message names that sheet.
  - The question before deleting sheets no longer has a wide gap in its text. The same gap is closed in three texts of **MEP Openings**.
- **Printpo** — A sheet without a clear paper size is left out of the PDF only. Shorter temporary names help with long folder paths.
- **Navisworks Exporter**
  - File names come from the central model instead of your local copy. Models that would save as the same file are asked about first.
  - A target file that is read-only or open in Navisworks is found before the export starts.
  - The batch report says when a cloud model was exported with all its worksets.
- **Pattern Maker** — No longer changes an existing filled region type that shows another pattern.
- **Headroom**
  - Measures with every open workset and without view filters, so a hidden duct can't make a room pass.
  - Heights start at the finished floor. Points where something stands on the floor count as occupied.
- **Headroom and Ripple** — Links that you add to the project later are checked too, and so are new levels in Headroom. The status line says when a link isn't loaded.
- **Freeze** — A level includes its beams and braces, and a system includes the equipment that serves another system too. This applies to new freezes.
- **Delta, Ripple, Headroom, and Freeze**
  - Reviews also show for colleagues who work in their own local copy.
  - The level filter goes from the lowest level up.
  - When a shared folder is offline, Bimpo asks after about five seconds whether to use your local journal.
- **Beta update notifications** — A check that fails is repeated at the next startup.

## Changed

- **Ribbon buttons** — Clicking the button of a tool that is already open brings its window to the front. The rebar tools and **Beam Openings** and **Column Openings** then also take the elements you selected.
- **ParaMaayos, MEP Openings, and Sheetpo** hide with their waiting changes when you switch projects and come back with their project.
- **FamiLimpia and Sheetpo** leave out what a colleague is working on and name the colleague.
- **MEP Openings** — In a floor, a grouped blockout turns with its services, or with the floor's edges when all of them are round, so it is no larger than needed. In a building that is turned in plan, blockouts from earlier versions change on the next run. Locked openings stay as they are.
- **Slab Rebar** — U-bars at openings are on by default. Clear **Also at openings of 300 mm or more** to leave them out.
- **Connector Stub-out** — Asks for the length before it creates stubs. It starts at 250 mm and remembers your last one.
- **Column Rebar, Beam Rebar, and Slab Rebar** — Ties and stirrups of a zone and rows of chairs are sets, unless hooks alternate. A tag then shows their count and spacing.
- **Headroom** — Checks the rooms or spaces of the last phase that has any, unless you choose another phase or **All phases**. **Floor offset** counts for every method. **Furniture** is off by default; if you chose categories in an earlier beta, clear it yourself or choose **Restore defaults**.
- **Beta update notifications** — A newer release is named again once a week until you install it.
- **Shared journals** — Update everyone who shares a journal folder at the same time. Beta 0.3.1 doesn't show reviews saved by this version.
- **Less waiting**
  - **Wipes and CAD Manager** work out a deletion once instead of twice, and long tables count their rows once after **Select All**.
  - **MEP Openings** leaves unchanged openings as they are and groups many services faster.
  - **Beam Openings and Column Openings** compare only elements that are near each other and cut all openings in one step.
  - **Rebar Clash Check** checks many elements with one search, **Beam Rebar** looks for the next beams only nearby, and **Rebar Schedule** opens before it reads the bars of every column.
  - **ParaMaayos** reads project values once, writes them together, and finds parameter descriptions with fewer searches. Long type lists build only the rows you see.
  - **FamiLimpia** reads placed elements only for its **Worksets** tab.
  - **Sheetpo** reads the project again only after changes that its lists show.
  - **Printpo** reads only the parameters that your file names use, and updates the preview after a pause in typing.
  - **Delta, Ripple, Headroom, and Freeze** save the shapes of a review once, so review files grow more slowly.
- **Offline Help** covers the new options, with updated pictures and walkthroughs.
- Beta validity extends through **June 28, 2027 at 23:59 (UTC+08:00)**.

## Removed

- No tools were removed.
- **Connector Stub-out** — The fixed stub length of 250 mm.
- **Printpo** — Its own progress window. It now uses the same one as the other tools.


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
