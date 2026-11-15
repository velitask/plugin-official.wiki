# G-force Text

[Back to list](User) | [JSON template](User-JSON-GForceTextIndicator) | [Русский](RU-User-GForceTextIndicator)

## What it does

Shows G-force as text: the total value, the longitudinal (acceleration and braking) and lateral (turns) components and the peak since the start of the recording, in g or m/s².

## When to use it

- The source contains a G-force sensor (for example, a video with telemetry).
- You need to show the loads as numbers: in a corner of the frame or as part of a dashboard.
- You need a compact replacement for the circular "G-force" indicator.

## Settings

| Setting | What it does |
|---|---|
| G-force | Chooses the G-force sensor the values are taken from. |
| Font | Changes the font name, style (plain, bold, italic), size and color of the text. |
| Text Alignment | Defines which of the nine places in the layer the text is in: top, center or bottom, and left, center or right. By default the text is centered. |
| Units | The measurement system, the unit caption format and the acceleration unit (g or m/s²). |
| Text Template | Sets the string the values are substituted into. |
| During a pause | What to show when the frame falls into a recording pause: "Center and dash" (the default) — "—" is output instead of the text, or "Last value" — the values before the pause are shown. |

## Text template variables

The template builds a string from the current G-force values. All numbers are already converted to the chosen acceleration unit.

| Variable | Default format | What it shows |
|---|---|---|
| `{total}` | `%.2f` | The total G-force: the overall magnitude over all components in the chosen unit. |
| `{longitudinal}` | `%.2f` | The longitudinal component (acceleration and braking) in the chosen unit; can be negative. |
| `{lateral}` | `%.2f` | The lateral component (turns) in the chosen unit; can be negative. |
| `{peak}` | `%.2f` | The largest G-force (over the longitudinal and lateral components) from the start of the recording to the current frame, in the chosen unit. |
| `{unit}` | `%s` | The caption of the acceleration unit (g or m/s²); depends on the "Units" settings. |

The default template is `{total} {unit}`.

The "Compact" skin replaces the template with `{total}`.

## Tips

- To show the components, change the template, for example: `{total} {unit} ({longitudinal} / {lateral})`.
- Change the acceleration unit (g or m/s²) and the format of its caption in the "Units" setting.
- The peak is calculated without the vertical component, so `{peak}` can turn out smaller than `{total}`.
- If you need a dash instead of numbers in a recording pause, keep "During a pause" at "Center and dash"; the template is not applied in that case.
- The circular chart of the same G-force is drawn by the "G-force" indicator.
