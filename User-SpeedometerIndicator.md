# Speedometer

[Back to list](User) | [JSON template](User-JSON-SpeedometerIndicator) | [Русский](RU-User-SpeedometerIndicator)

## What it does

Shows speed on a round dial with a needle and a number in the center. The sector swept by the needle is filled with the "tail" color.

## When to use it

- For videos with a GPX track where you want a dashboard-style speed display.
- When it is important to show speed visually, not only as a number.
- For dark videos: there is a ready-made "Night" skin.

## Settings

| Setting | What it does |
|---|---|
| Distance | Chooses the distance sensor the speed is taken from. |
| Scale | The scale maximum: 40, 80, 160 or 320 km/h. The default is 160. |
| Font | The name, style, size and color of the center number. The default is size 120, white. |
| Text Template | The format of the center number. |
| Scale color | The color of the scale ticks and numbers. |
| Needle color | The needle fill. |
| Needle stroke | The color of the needle outline and the center dot. |
| Tail color | The color of the sector filled behind the needle. |
| Background | The color of the circle under the scale and its transparency (80 by default). |

The "Night" skin changes the number color, the background and its transparency, and the scale, needle, outline and tail colors to dark ones. The skin does not change the text template.

## Text template variables

The center number is always shown in kilometers per hour: this indicator has no choice of units.

| Variable | Default format | What it shows |
|---|---|---|
| `{curr}` | `%.0f` | The current speed in km/h. |

The default template is `{curr}`. The format `%.1f` shows one decimal place.

## Tips

- If the speed is above the scale maximum, the needle stops at the end of the scale, while the number shows the real value.
- If there is no speed data in the frame, the needle stays at zero.
- Pick the scale for your sport: 40 for running and walking, 80 for cycling, 160 and 320 for vehicles.
