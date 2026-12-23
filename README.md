# Bimpo — BIM Process Optimization

**Beta 0.3.1** · Released December 21, 2026 · Notes updated December 23, 2026 · Windows x64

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

## Changelog

### Beta 0.3.1

**December 21, 2026** · Notes updated December 23, 2026 · Changes since Beta 0.3.0 

## Changelog

### Added

- **Beta update notifications** — On Revit startup, Bimpo Beta checks for new releases in the background, at most once every 24 hours across installed Revit versions. When a newer release is available, Bimpo shows one notification for that version. Select **View release** to open its release page.
- **Intelligence tools** — Added analysis and review options across all four tools.
  - **Delta** compares element geometry and tracked parameter values between model snapshots.
  - **Ripple** lets you select host and linked models, filter affected categories, and set search distances.
  - **Headroom** checks rooms, MEP spaces, and floor surfaces, including those in linked models. Results can be grouped by source or listed by individual obstruction.
  - **Freeze** lets you set tracking tolerances, select approval parameters, and detect additions within saved scopes.
- **Shared review history** records reviewer names, timestamps, and decisions.
- **Beam Openings and Column Openings** now have **Model Scope** and **Results** tabs with level selection, linked model selection, and opening previews.
- **Sheetpo** supports sorting by sheet number or sheet name in both the Sheet List and the View List.
- **Offline Help** includes animated walkthroughs with playback controls and step-by-step examples.

### Fixed

- **Link Checker** now accounts for each link’s placement in host coordinates when calculating point alignment.
- **Link Checker and Datum Checker** now load their branding correctly in the beta edition.
- **MEP Openings** now displays model names and clears individual level selections when you reselect **All Levels**.
- Fixed issues saving opening metadata and reading opening data from earlier versions.
- **Sheetpo** now preserves the correct sheet information and checkbox states when scrolling through long lists. Newly added or duplicated sheets are brought into view.
- **Offline Help** preserves the sidebar’s scroll position when switching tools.
- Website and support links now use the current address without `www`.

### Changed

- **Link Checker and Datum Checker** now use read-only comparison tables with dedicated settings and standalone HTML report exports. Both windows use standard Bimpo tool headers and larger text.
  - **Link Checker** separates **Links** and **Alignment**. Review host coordinates, compare host and linked Project Base Points and Survey Points, verify shared coordinates, and set position and angle tolerances.
  - **Datum Checker** separates **Levels** and **Grids**. Compare host and linked datums, review alignment summaries, filter issues, set matching rules and tolerances independently for levels and grids, and choose what to include in the report.
- **Model Preview** shows more detailed element geometry and measured contacts, with pan, orbit, and zoom controls.
- Model snapshots and review records are stored separately so teams can share review decisions independently.
- **Headroom** now prepares its temporary 3D view automatically.
- **Sheetpo** loads faster and uses natural sheet number ordering.
- The ribbon now groups **Worksets**, **Checks**, and **Wipes** into compact menus, adds separators between modelling tools, and stacks tools in the **View**, **Documentation**, and **Intelligence** panels.
- **Offline Help** now covers the redesigned checker workflows and HTML report exports.
- The redesigned beta installer uses the filename `Bimpo-Setup.exe` and installs a dedicated `BimpoBeta.bundle` for Revit 2023–2026.
- Beta validity extends through **June 21, 2027 at 23:59 (UTC+08:00)**.

### Removed

- **Link Checker** — CAD, PDF, and image review tabs and direct pinning controls.
- **Datum Checker** — Direct host datum corrections, automatic plan view renaming, and linked reference model selection.
- **Offline Help** — Duplicate Help folders for individual Revit versions.
- **Headroom** — The requirement to prepare an orthographic 3D view manually.
- **Installation** — The requirement to uninstall the official Bimpo release before installing Bimpo Beta.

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
