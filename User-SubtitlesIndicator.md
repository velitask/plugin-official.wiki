# Subtitles

[Back to list](User) | [JSON template](User-JSON-SubtitlesIndicator) | [Русский](RU-User-SubtitlesIndicator)

## What it does

Shows the current line of subtitles (SRT, VTT, or ASS files) over the video. A line can appear as a whole, word by word, character by character, or in "Karaoke" mode with the already-sung part highlighted. You can turn on a semi-transparent plate under the text.

## When to use it

- Subtitles for a video with an SRT, VTT, or ASS track.
- Song lyrics in "Karaoke" mode.
- Lines that are "typed" on the screen as the speech goes on.

## Settings

| Setting | What it does |
|---|---|
| Subtitle | Selects the subtitle track the text is taken from. |
| Display mode | Selects how a line appears: "Whole block", "By words", "By characters", or "Karaoke". |
| Font | Changes the font name, style, size, and the text color. |
| Highlight color | Sets the color of the already-sung part of a line in "Karaoke" mode. |
| Background | Sets the color and transparency of the semi-transparent plate under the text. A transparency of 100 removes the plate. |
| Text Alignment | Selects the position of the text inside the layer: one of nine positions (bottom center by default). |
| Detail level | "Compact" joins a multi-line cue into a single line; "Standard" and "Full" keep the line breaks as in the file. |

### Display mode

| Option | What it shows |
|---|---|
| Whole block | The whole line is visible for as long as it is spoken. |
| By words | The line is typed in word by word; a half-typed word is not shown. |
| By characters | The line is typed in letter by letter. |
| Karaoke | The whole line is visible; the already-sung part is painted in the highlight color. |

## Tips

- The highlight color is needed only in "Karaoke" mode; in the other modes it has no effect.
- If a line is not visible, check that the source has a subtitle track and that you selected it in the "Subtitle" setting.
- If lines are long and run out of the layer, reduce the font size or choose "Compact".
- The plate adapts to the size of the visible text: when typing by words or characters, it grows together with the text.
