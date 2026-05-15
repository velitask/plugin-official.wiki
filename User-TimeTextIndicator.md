# Time Text

[Back to list](User) | [JSON template](User-JSON-TimeTextIndicator) | [Russian](RU-User-TimeTextIndicator)

## What it does

Shows current time, date, elapsed time, or remaining time through a template.

## When to use

Useful for timecodes, clocks, ride duration, and time markers in the frame.

## Settings

| Setting | What it does |
|---|---|
| Font | Changes text font and color. |
| Alignment | Aligns the text. |
| Time zone | Selects the time zone. |
| Time format | Defines the date/time format. |
| Duration format | Defines elapsed and remaining time format. |
| Text template | Defines the final string with time variables. |
## Text Template Variables

The text template builds a line from player time, selected time zone, and project duration.

| Variable | Default format | What it shows |
|---|---|---|
| `{curr}` | `%s` | Current player time formatted with `timeFormat` and the selected time zone. |
| `{tzid}` | `%s` | Full display name of the time zone. |
| `{passed}` | `%s` | Time passed from the project period start to the current moment, formatted with `durationFormat`. |
| `{left}` | `%s` | Time left from the current moment to the project period end, formatted with `durationFormat`. |

Default template: `Time {curr} / passed {passed}`.

