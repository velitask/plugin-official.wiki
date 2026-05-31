# Coordinates

[Back to list](User) | [JSON template](User-JSON-LatLonTextIndicator) | [Russian](RU-User-LatLonTextIndicator)

## What it does

Shows the current latitude and longitude from the selected GPS sensor as text. The format can be selected: decimal with sign, decimal with hemisphere letters (N/S/E/W), or degrees-minutes-seconds.

## When to use

Use it for GPX tracks and telemetry that contain coordinates. It works well as a position label at the bottom of the frame next to a map or track.

## Settings

| Setting | What it does |
|---|---|
| Coordinates source | Selects the GPS sensor that latitude and longitude are read from. |
| Font | Changes the text font and color. |
| Alignment | Aligns text inside the layer. |
| Format | Selects the coordinate notation: decimal with sign, decimal with N/S/E/W, or degrees-minutes-seconds. |
| Decimal places | Number of decimal places for decimal formats: from 0 to 12, default 7. |

## Coordinate Formats

| Format | Example | Description |
|---|---|---|
| Decimal (with sign) | `55.7512440, 37.6184230` | Latitude and longitude as decimal numbers; southern and western values are negative. |
| Decimal with N/S/E/W | `55.7512440°N, 37.6184230°E` | Unsigned decimal numbers with a hemisphere letter. |
| Degrees-minutes-seconds | `55°45'04.48"N, 37°37'06.32"E` | Coordinates in degrees, minutes, and seconds. |

## Tips

- The number of decimal places affects only the decimal formats. For degrees-minutes-seconds, seconds are always printed with two decimals.
- The decimal separator is always a dot, regardless of the interface language.
- If coordinates are not displayed, check that a GPS sensor is selected in the source and that the track has data at the current time.
