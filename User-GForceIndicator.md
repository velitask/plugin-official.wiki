# G-force

[Back to list](User) | [JSON template](User-JSON-GForceIndicator) | [Русский](RU-User-GForceIndicator)

## What it does

Draws a circle with the point of the current G-force: the point moves away from the center during acceleration, braking and turns. Around the center there are three rings with a scale, a trail follows the point, and under the circle the total value and two components with a sign are shown.

## When to use it

- The source contains a G-force sensor (for example, a video with telemetry that has longitudinal and lateral accelerations).
- You need to show the driving style visually: sharp accelerations, braking and turns.
- You need to mark the maximum G-force of the trip on the circle (the peak marker).

## Settings

| Setting | What it does |
|---|---|
| G-force | Chooses the G-force sensor the values are taken from. |
| Units | The measurement system, the unit caption format and the acceleration unit (g or m/s²). |
| Circle limit | The G-force on the outer ring: 1 g, 1.5 g, 2 g or 3 g. The default is 1.5 g. If the value is above the limit, the point stays at the edge of the circle. |
| Point direction | "Felt force" (the default) or "Acceleration": defines which way the point moves. The side captions on the circle change together with the mode. |
| Trail length, s | How many of the last seconds the trail behind the point shows: from 0 to 10, 2 by default. At 0 the trail is not drawn. |
| During a pause | What to show when the frame falls into a recording pause: "Center and dash" (the default) or "Last value". |
| Show peak | Marks with a diamond on the circle the point of the largest G-force from the start of the recording to the current frame. Off by default. |
| Digits after the decimal point | How many digits after the decimal point in the value captions: from 0 to 3, 2 by default. |
| Background color | The color of the circle and its transparency. Black by default, transparency 65. |
| Rings and labels color | The color of the rings, axes and captions, and the transparency of the lines. Light gray by default, transparency 55. |
| Point color | The color of the current G-force point. Blue by default. |
| Trail color | The color of the trail behind the point. Blue by default. |
| Peak color | The color of the peak marker. Yellow by default. |
| Font | The name, style, size and color of the captions. The default is size 30, light gray color. |

All settings except the sensor and the font are in the "Appearance" group. The indicator has no skins.

## What is shown on the circle

- **The rings** stand at a third, two thirds and the full value of the limit; they are labeled in the chosen units.
- **The side captions** ("Acceleration", "Braking", "Left", "Right") show during which maneuver the point moves to that edge.
- **The large number at the bottom** is the total G-force over all components, in the chosen unit.
- **At the bottom left** is the longitudinal component (acceleration and braking), **at the bottom right** the lateral one (turns), both with a "+" or "-" sign.

## Tips

- For calm trips reduce the circle limit to 1 g so that the point moves more noticeably; for sport raise it to 2-3 g.
- If you need only a numeric output, use the "G-force Text" indicator.
- The peak marker is calculated only from the longitudinal and lateral components, so it may not match the large number at the bottom, which also takes the vertical component into account.
- In a recording pause the point either returns to the center (dashes at the bottom) or stays at the last value; the trail is not drawn in a pause.
- If the source contains no G-force, the indicator shows nothing.
