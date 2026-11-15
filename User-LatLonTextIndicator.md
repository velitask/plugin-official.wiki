# Coordinates Text

[Back to list](User) | [JSON template](User-JSON-LatLonTextIndicator) | [Русский](RU-User-LatLonTextIndicator)

## What it does

Shows the latitude and longitude of the current track point as text. You can choose the decimal format, the decimal format with compass-direction letters, or degrees-minutes-seconds.

## When to use it

- To show the exact place of shooting on the video.
- For travel and expedition videos with a GPX track.

## Settings

| Setting | What it does |
|---|---|
| Geo | Chooses the geo sensor the coordinates are taken from. |
| Font | The name, style, size and color of the text. The default is size 48, white. |
| Text Alignment | The position of the text inside the layer: one of nine (centered by default). |
| Format | The look of the coordinates: "Decimal (signed)", "Decimal with N/S/E/W" or "Degrees-minutes-seconds". |
| Decimal places | The number of digits after the decimal point, from 0 to 12. The default is 7. |

Format examples:

| Format | Example |
|---|---|
| Decimal (signed) | `55.7558000, 37.6173000` |
| Decimal with N/S/E/W | `55.7558000°N, 37.6173000°E` |
| Degrees-minutes-seconds | `55°45'20.88"N, 37°37'02.28"E` |

## Tips

- In the "Degrees-minutes-seconds" format the "Decimal places" setting has no effect: seconds are always shown with two decimal places.
- The order and the separator ("latitude, longitude") cannot be changed.
- If the coordinates did not appear, check that the source has a geolocation and that it is selected in the "Geo" setting.
- During a recording pause the coordinates of the last point before the pause are shown; outside the recording the text is empty.
