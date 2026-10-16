# Coordinates Text

[Back to list](User) | [JSON template](User-JSON-LatLonTextIndicator) | [Русский](RU-User-LatLonTextIndicator)

## What it does

Shows the latitude and longitude of the current track point as text. You can choose the decimal format, the decimal format with compass-side letters, or degrees-minutes-seconds.

## When to use it

- To show the exact place of shooting on the video.
- For travel and expedition videos with a GPX track.

## Settings

| Setting | What it does |
|---|---|
| Geo | Selects the geo sensor the coordinates are taken from. |
| Font | Name, style, size and color of the text. By default the size is 48 and the color is white. |
| Text Alignment | Position of the text inside the layer: one of nine (centered by default). |
| Format | Look of the coordinates: "Decimal (signed)", "Decimal with N/S/E/W" or "Degrees-minutes-seconds". |
| Decimal places | Number of digits after the decimal point, from 0 to 12. The default is 7. |

Format examples:

| Format | Example |
|---|---|
| Decimal (signed) | `55.7558000, 37.6173000` |
| Decimal with N/S/E/W | `55.7558000°N, 37.6173000°E` |
| Degrees-minutes-seconds | `55°45'20.88"N, 37°37'02.28"E` |

## Tips

- In the "Degrees-minutes-seconds" format the "Decimal places" setting has no effect: seconds are always shown with two decimal places.
- The order and the separator ("latitude, longitude") cannot be changed.
- If the coordinates do not appear, check that the source contains geolocation and that it is selected in the "Geo" setting.
