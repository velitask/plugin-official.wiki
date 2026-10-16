# File extension

[Back to list](User) | [JSON template](User-JSON-FileExtensionIndicator) | [Русский](RU-User-FileExtensionIndicator)

## What it does

Draws the extension of the source file (for example, `dat` or `xyz`) as large text across the whole layer. The font size is chosen automatically so that the label takes up as much space as possible.

## When to use it

- As a fallback preview for unidentified files in the project browser: this indicator is the one set in the preview template for such files.
- When you want to show the file type as a large label.

## Settings

| Setting | What it does |
|---|---|
| File source | Selects the file whose extension is shown. By default, the file the player is opened on is selected. |
| Font | Changes the font name, style, and color of the label (light gray by default). The font size is chosen automatically; the value you set does not affect the result. |
| Padding, % | Sets the padding from the layer edges as a percentage of the shorter side, from 0 to 40 (12 by default). |

## Tips

- The extension is shown in lowercase, without the dot, regardless of the case in the file name.
- If the file has no extension or no source is selected, the layer stays empty.
- To make the label fill the whole layer, reduce the padding to 0.
