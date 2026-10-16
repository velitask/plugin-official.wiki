# Video

[Back to list](User) | [JSON template](User-JSON-VideoIndicator) | [Русский](RU-User-VideoIndicator)

## What it does

Shows a video from the project in a small window over the main clip ("picture in picture") and plays its sound. The window can be outlined with a border and have rounded corners.

## When to use it

- You need to show a second camera (for example, a rear view or a handlebar view) over the main video.
- You need several clips to follow one another in the frame without switching manually.
- You need to turn down or mute the sound of the overlaid video.

## Settings

| Setting | Group | What it does |
|---|---|---|
| Video source | General | Selects a video from the project sources. |
| Adaptive source | General | If enabled, the video is chosen automatically: the project video file that is playing at the current moment is shown. When there is no suitable video, the window is empty. Disabled by default. |
| Scaling | General | How the frame fits into the window: "Fill (crop)" (default), "Fit (letterbox)", "Stretch", "Center". |
| Border | Appearance | Configures the border around the video (see below). |
| Sound | Audio | Turns the sound of this video on or off. On by default. |
| Volume, % | Audio | Volume from 0 to 100. 100 by default. |

### Scaling

| Option | What happens |
|---|---|
| Fill (crop) | The frame covers the whole window, the aspect ratio is kept, and the excess at the edges is cropped. |
| Fit (letterbox) | The whole frame is visible, the aspect ratio is kept, and there may be empty margins at the sides or at the top and bottom. |
| Stretch | The frame is stretched over the whole window, the aspect ratio is not kept. |
| Center | The frame at its original size in the center, everything extra is cropped. |

### Border

| Parameter | What it does |
|---|---|
| Line color | Color and transparency of the border. White by default. |
| Thickness | Border thickness from 0 to 50; 0 means no border. 1 by default. |
| Corner Radius | Rounding of the video corners from 0 to 500; 0 means square corners. 0 by default. |
| Line style, Dash pattern | Present in the settings, but they do not affect this indicator's border yet: the line is always solid. |

### Presets

| Preset | What it sets |
|---|---|
| Framed | A white border 4 thick, square corners. |
| Rounded | No border, corners rounded with radius 30. |

After choosing a preset, the border values can be adjusted manually.

## Tips

- By default the window appears in the bottom-right corner; its position and size are changed on the canvas like for any layer.
- If the video is not shown, check that a source is selected; in adaptive mode the video must fall on the current moment of the project.
- To only round the corners without an outline, set the border thickness to 0 and set the radius.
- The sound plays regardless of whether the window is visible; to remove the sound, turn off "Sound" or set the volume to 0.
- In the preview, the frame may lag slightly behind the current moment; frames are exact during export.
