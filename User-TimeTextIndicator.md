# Time Text

[Back to list](User) | [JSON template](User-JSON-TimeTextIndicator) | [Русский](RU-User-TimeTextIndicator)

## What it does

Shows as text the current time of the frame, the time zone and two intervals: how much time has passed since the start of the period and how much is left until its end. The period can be taken from the selected source (video, track, telemetry) or from the whole project.

## When to use it

- A clock in the frame with the date and time of shooting.
- A "passed / left" timer for a video, a track or a whole day.
- Time on the way on top of a video fragment, if a long GPX track is chosen as the reference.

## Settings

| Setting | What it does |
|---|---|
| Reference source | Selects the source whose start and end are used to calculate "passed" and "left". By default the source with the longest duration is selected. If there is no source, the period of the whole project is used. |
| Font | Changes the font name, style, size and the text color. |
| Text Alignment | Selects the position of the text inside the layer: one of nine positions (centered by default). |
| Time zone | Sets the time zone for the current time. By default it is the time zone of the computer. |
| Time format | Sets the look of the date and time for the current time. The default is `dd.MM.yyyy HH:mm:ss`. |
| Duration format | Sets the look of the "passed" and "left" intervals. The default is `HH:mm:ss`. |
| Text Template | Sets the resulting string with variables. |

### Time format

Applies to the `{curr}` variable. The main designations:

| Designation | What it outputs | Example |
|---|---|---|
| `dd` | Day of the month | `07` |
| `MM` | Month as a number | `03` |
| `yyyy` | Year | `2026` |
| `HH` | Hours (0–23) | `14` |
| `mm` | Minutes | `05` |
| `ss` | Seconds | `09` |

If the format is written with an error, `yyyy-MM-dd HH:mm:ss` is used instead.

### Duration format

Applies to the `{passed}` and `{left}` variables.

| Designation | What it outputs |
|---|---|
| `d` / `dd` | Whole days (`dd` with a leading zero) |
| `H` / `HH` | Hours within a day, from 0 to 23 |
| `m` / `mm` | Minutes |
| `s` / `ss` | Seconds |
| `'text'` | Any text in single quotes, for example `'h.'` |

Negative intervals are shown as zero. To show a time longer than a day, add `d` to the format, for example `d 'd' HH:mm:ss`.

## Text template variables

The text template builds a string from four values. The default template is `Time {curr} / passed {passed}`.

| Variable | Default format | What it shows |
|---|---|---|
| `{curr}` | `%s` | The current time of the frame in the selected time zone and time format. |
| `{tzid}` | `%s` | The full name of the time zone, for example "Moscow Time". |
| `{passed}` | `%s` | How much has passed since the start of the period (source or project) in the duration format. |
| `{left}` | `%s` | How much is left until the end of the period in the duration format. |

Ready-made looks: the "Compact" skin sets the template `{curr}`, the "With time zone" skin sets `{curr} ({tzid})`. Both skins change only the text template.

## Tips

- To make the clock follow the shooting time of the video, keep the default time zone or specify the time zone of the shooting place.
- If the video is a short fragment of a long day, choose a GPX track for the whole day as the reference source: then "passed" and "left" are calculated for the day, not for the fragment.
- The name of the time zone is shown in the system language.
