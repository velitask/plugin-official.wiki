# Image

[Back to list](User) | [JSON template](User-JSON-ImageIndicator) | [Русский](RU-User-ImageIndicator)

## What it does

Shows a still image from the project over the video. You can outline the image with a border and round its corners.

## When to use it

- You need to overlay a logo, a watermark, or a picture caption.
- You need to show a photo or a diagram during a certain part of the video.
- You want different pictures to replace each other automatically over time.

## Settings

| Setting | Group | What it does |
|---|---|---|
| Image source | General | Selects a picture from the project sources. |
| Adaptive source | General | If on, the picture is chosen automatically: the one whose time span is current is shown. When there is no suitable one, nothing is shown. Off by default. |
| Scaling | General | How the picture fits into the layer: "Fill (crop)" (default), "Fit (letterbox)", "Stretch", "Center". |
| Border | Appearance | Configures the border around the picture (see below). |

### Scaling

| Option | What happens |
|---|---|
| Fill (crop) | The picture covers the whole layer, the proportions are kept, and whatever sticks out at the edges is cropped. |
| Fit (letterbox) | The whole picture is visible, the proportions are kept, and there may be empty margins at the sides or at the top and bottom. |
| Stretch | The picture is stretched over the whole layer, the proportions are not kept. |
| Center | The picture at its original size in the center, everything extra is cropped. |

### Border

| Parameter | What it does |
|---|---|
| Line color | Color and opacity of the border. White by default. |
| Thickness | Border thickness from 0 to 50; 0 means no border. 1 by default. |
| Corner Radius | Rounding of the picture corners from 0 to 500; 0 means square corners. 0 by default. |
| Line style, Dash pattern | Present in the settings, but do not affect the border of this indicator yet: the line is always solid. |

### Presets

| Preset | What it sets |
|---|---|
| Framed | A white border of thickness 4, square corners. |
| Rounded | No border, corners rounded with a radius of 30. |

After you pick a preset, you can adjust the border values by hand.

## Tips

- By default the layer appears in the bottom-right corner; its position and size are changed on the canvas like for any layer.
- If the picture is not shown, check that an image source is selected; in adaptive mode, the image must cover the current moment of the project.
- To remove the border, set its thickness to 0.
- Rounded corners are set by the radius and work even with a border thickness of zero.
- For a logo with a transparent background, "Fit (letterbox)" is convenient: the logo is not cropped.
