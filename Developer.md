# Velitask Official Plugin — wiki

[Русский](RU-Developer)

Documentation for [`plugin-official`](https://github.com/velitask/plugin-official), the package of built-in [Velitask](https://velitask.com) indicators: video, audio, images, slider, speedometer, slope and speed charts, a G-force indicator, text data indicators (distance, speed, slope, temperature, heart rate, power, balance, gears, pedalling, g-force, acceleration, rotation, orientation, cadence, laps, coordinates, time), subtitles, map, compass, and simple shapes (line, rectangle, ellipse). The full list of 38 indicators is on the [Indicators](Indicators) page.

This wiki is a **technical description of this specific plugin**: what we built, how it works, which properties exist, and how slope, distance and coordinates are calculated. It is **not a tutorial** on writing your own plugin; for that, read the SDK wiki: [Introduction](https://github.com/velitask/velitask-sdk/wiki/EN-01-introduction) and [Build and connect](https://github.com/velitask/velitask-sdk/wiki/EN-03-build-and-connect).

## I want my own plugin

There are two paths:

- **From scratch** is the cleanest. Read the [Introduction](https://github.com/velitask/velitask-sdk/wiki/EN-01-introduction) in the SDK wiki, fork [`plugin-example`](https://github.com/velitask/plugin-example) as a starter template, and start building.
- **Fork our plugin** if you want to extend or modify the existing indicators. Fork [`plugin-official`](https://github.com/velitask/plugin-official), make your changes, and send a pull request. We review and accept reasonable proposals.

## Community

Chats, channels and discussions are on [velitask.com](https://velitask.com), in the community section with up-to-date links (Telegram and others).

Bugs and feature requests for the plugin go to [GitHub Issues](https://github.com/velitask/plugin-official/issues).

## What the plugin contains

The plugin version is 1.1.0.

A full overview of the indicators is on the [Indicators](Indicators) page (what each one shows and which sensor it is bound to). The user-facing descriptions are at [User](User), and the JSON templates for manual assembly are at [User-JSON](User-JSON).

Besides the indicators, the plugin gives the application:

- **processing of sensor data on import** — pause formulas, bad-point filters, smoothing and drift filters, data compression, and the import plans for GPX, FIT, TCX, TMG, GoPro, DJI and DJI SRT; everything is listed by [BuiltinScenarios](BuiltinScenarios), and the formula parameters are created by [FormulaParameters](FormulaParameters);
- **source preview generators** — video, image, audio, geodata: [VideoPreviewGenerator](VideoPreviewGenerator), [ImagePreviewGenerator](ImagePreviewGenerator), [AudioPreviewGenerator](AudioPreviewGenerator), [GeoPreviewGenerator](GeoPreviewGenerator).

The pages of all these classes are in the [Code](Code) table of contents.

## Resources

A description of the files in the plugin's `src/main/resources/` (plugin database schema, localization, indicator SVG graphics, default Mixel templates for source types, and materials for the AI assistant) is on the [Resources](Resources) page.

## How to read the code pages

Each Java class of the plugin has a page with the **full source** and a walkthrough: what each field stores, the contract of each method, what the drawing cycle looks like, and the pitfalls. The table of contents is [Code](Code). The production code in `src/main/java/...` is intentionally **clean** (no JavaDoc and no comments); all the description lives here in the wiki, as a "book about the code".

The reference page is [SpeedometerIndicator](SpeedometerIndicator). It shows the level of detail we aim for.

The save format of each indicator in a project and in a template is on its JSON page `<Indicator>-JSON` (for example, [TemperatureTextIndicator-JSON](TemperatureTextIndicator-JSON)).

## Useful links

- [README](https://github.com/velitask/plugin-official/blob/main/README.md): quick start, build and plugin installation
- [SDK wiki](https://github.com/velitask/velitask-sdk/wiki): concepts and a step-by-step guide to plugin development
- [`plugin-example`](https://github.com/velitask/plugin-example): a minimal plugin template to fork
