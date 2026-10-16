# Audio

[Back to list](User) | [JSON template](User-JSON-AudioIndicator) | [Русский](RU-User-AudioIndicator)

## What it does

Shows a scrolling waveform of an audio file from the project and plays its sound. The current-moment line sits in the center of the window: the sound that has already played is on the left, the upcoming sound is on the right.

## When to use it

- You want to add music or a voice to a clip and show how the volume changes.
- You want to lay a separate audio track over the video with volume control.
- You want a visual "pulse" of the sound in the frame.

## Settings

| Setting | Group | What it does |
|---|---|---|
| Audio source | General | Chooses an audio file from the project sources. |
| Window, sec | Appearance | How many seconds of audio are visible on the waveform at once: from 2 to 60. The default is 10. |
| Sound | Audio | Turns playback on or off. On by default. |
| Volume, % | Audio | Volume from 0 to 100. The default is 100. |

The waveform colors cannot be changed: the background is dark, the part already played is lighter, the upcoming part is darker, and the current-moment line is yellow.

## Tips

- By default the layer appears in the bottom-left corner; its position and size are changed on the canvas like any other layer.
- If the waveform is empty, check that an audio source is selected.
- A short window shows the sound larger and more precisely, a long one shows the big picture.
- At the start and at the end of the file the current-moment line moves from the center toward the edge — this is normal.
- Turning "Sound" off removes only the sound; the waveform stays on the screen.
