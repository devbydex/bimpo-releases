# Bimpo — BIM Process Optimization

Bimpo is an Autodesk Revit add-in for managing models, coordinating openings and
reinforcement, reviewing design changes, and preparing sheets for issue. Open the
**Bimpo Beta** ribbon tab to find the [tools](#features).

[Compatibility](#compatibility) · [Installation](#installation) · [Support and feedback](#support-and-feedback)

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

Beta works through 6 months after release. During the last 14 days, Bimpo displays one reminder 
per Revit session. Bimpo disables open tool windows and blocks new commands and queued operations. 
Install an updated build to continue. The offline check uses the workstation clock.

## Features

| Panel | Tools |
| --- | --- |
| Model Management | [CAD Manager](#cad-manager), [ParaMaayos](#paramaayos), [FamiLimpia](#familimpia), [Worksets](#worksets), Checks ([Link Checker](#link-checker), [Datum Checker](#datum-checker)), [Wipes](#wipes) |
| View | [By Category](#select-by-category), [Isolate](#isolate), [Match Graphics](#match-graphics) |
| Modelling | [Element by Coordinates](#element-by-coordinates), [MEP Openings](#mep-openings), [Beam Openings](#beam-and-column-openings), [Column Openings](#beam-and-column-openings), [Elbows](#elbows), [Connector Stub-out](#mep-connector-stub-out), [Disconnect](#disconnect), [Rebar](#rebars), [Rebar Schedule](#rebar-schedule) |
| Documentation | [Navisworks exporter](#navisworks-exporter), [Printpo](#printpo), [Sheetpo](#sheetpo), [Pattern Maker](#pattern-maker) |
| Intelligence | [Delta](#delta), [Ripple](#ripple), [Headroom](#headroom), [Freeze](#freeze) |
| Bimpo | About |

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
