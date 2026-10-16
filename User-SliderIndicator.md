# Slider

[Back to list](User) | [JSON template](User-JSON-SliderIndicator) | [Русский](RU-User-SliderIndicator)

## What it does

Turns the project's videos and images into a slideshow: shows them one after another, with pauses and appearance and disappearance effects. The slider itself draws nothing — the picture is drawn by the "Video" and "Image" indicators nested inside it.

## When to use it

- You want to show a series of photos or clips one after another, for example a route gallery.
- You need pauses between slides and smooth appearance and disappearance.
- The video inside a slide must play at its own pace, freeze on the first frame, or follow the project speed.

## How to use it

1. Add videos and images to the project timeline at the moments when they should appear.
2. Add a "Slider" indicator and put "Video" and/or "Image" indicators inside it.
3. In each nested indicator turn on "Adaptive source": then it shows by itself the file whose slide is playing at the moment.
4. Set the slide duration, pauses and effects.

The slider takes all the videos and images of the project and arranges them in order of start time. If the start of the next file falls within the display time or pause of the previous slide, it is not lost: its slide begins right after them. A video is shown for no less than its own length, an image for exactly the set slide time.

Between slides the nested indicators are hidden.

## Settings

| Setting | What it does |
|---|---|
| Slide duration, s | How many seconds a slide is shown. For a short video the last frame stays on the screen until the end of this time; a long video is shown in full. |
| Min pause, s | The minimum gap between slides in seconds. |
| Time mode | How the video plays inside a slide: "Parent speed" — at the project pace, "Freeze frame" — stays on the first frame (sound is off), "Real speed" — at the normal pace, regardless of the project speed. |
| Appearance | The effect at the start of a slide: "None", "Fade", "From left", "From right", "From top", "From bottom", "From point". |
| Disappearance | The effect at the end of a slide: "None", "Fade", "To left", "To right", "To top", "To bottom", "To point". |
| Appearance, s | How many seconds the appearance lasts. `0` — no effect. |
| Disappearance, s | How many seconds the disappearance lasts. `0` — no effect. |
| Point X | The horizontal coordinate of the point for the "From point" and "To point" modes. The default is 960. |
| Point Y | The vertical coordinate of the point for the "From point" and "To point" modes. The default is 540. |

All durations are in real seconds: when playback is sped up, slides do not flash by faster.

## Tips

- If the appearance and disappearance together are longer than the slide, they are shortened automatically.
- Any effect other than "None" also smoothly fades the slide's sound in and out.
- "Point X" and "Point Y" are needed only in the "From point" and "To point" modes. The default values (960 and 540) are the center of a Full HD frame.
- The slider also affects the project time: if the gap between slides is shorter, the pauses are stretched to the "Min pause, s" value.
