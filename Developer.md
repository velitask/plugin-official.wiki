# Velitask Official Plugin — wiki

[Русский](RU-Developer)

Documentation for [`plugin-official`](https://github.com/velitask/plugin-official) — the package of built-in [Velitask](https://velitask.com) indicators: speedometer, distance text, temperature text, slope-chart, slope-text, slope-speed, geo map, video-overlay, time text, compass, simple shapes (line, rectangle, ellipse).

This wiki is a **technical description of this specific plugin**: what is implemented, how it works, which properties exist, and how slope / distance / geo are calculated. This is **not a tutorial** on "how to write your own plugin" — for that, read [SDK Quick Start](https://github.com/velitask/velitask-sdk/wiki/Quick-Start) and [Plugin Architecture](https://github.com/velitask/velitask-sdk/wiki/Plugin-Architecture).

## I want my own plugin

Two paths:

- **From scratch** — the cleanest. Read [SDK Quick Start](https://github.com/velitask/velitask-sdk/wiki/Quick-Start), fork [`plugin-example`](https://github.com/velitask/plugin-example) as a starter template, and begin.
- **Fork our plugin** — if you want to extend or modify existing indicators. Fork [`plugin-official`](https://github.com/velitask/plugin-official), edit it, and send a pull request — we review and accept reasonable proposals.

## Community

Chats, channels, discussions — on [velitask.com](https://velitask.com), in the community section with current links (Telegram and others).

Plugin bugs and feature requests — [GitHub Issues](https://github.com/velitask/plugin-official/issues).

## Plugin contents

A full overview of the indicators is on the [Indicators](Indicators) page (what each one shows and which sensor it is bound to).

## Resources

A description of files in the plugin's `src/main/resources/` (plugin DB SQL migrations, localization, indicator SVG graphics, default Mixel templates for source types) is on the [Resources](Resources) page.

## How to read Code/

Each Java class of the plugin has a corresponding page in [`Code/`](Code) with the **full source code** and detailed analysis: what each field stores, the contract of each method, what the render cycle looks like, and what traps exist. The production code in `src/main/java/...` is intentionally **clean** (without JavaDoc or comments) — all descriptions live here in the wiki, as a "book about the code".

The reference page is [DistanceTextIndicator](DistanceTextIndicator). It shows the level of detail we maintain.

## Useful links

- [README](https://github.com/velitask/plugin-official/blob/main/README) — quick start, build, plugin install
- [SDK wiki](https://github.com/velitask/velitask-sdk/wiki) — concepts and Quick Start for plugin development
- [SDK JavaDoc](https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/latest/javadoc/) — the exact API contract
- [`plugin-example`](https://github.com/velitask/plugin-example) — a minimal plugin template for forking




