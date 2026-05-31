# Map

[Back to list](User) | [JSON template](User-JSON-GeoMapIndicator) | [Russian](RU-User-GeoMapIndicator)

## What it does

Shows an OpenStreetMap map and overlays a GPS track, a current position marker, and the boundaries and names of settlements on it. The map can rotate by direction of travel and be shown in a 3D view.

## When to use

Use it for routes, trips, runs, and any video where the viewer needs to see movement on a map, the towns passed through, and the direction of travel.

## Settings

| Setting | What it does |
|---|---|
| Geo data source | Selects the GPS sensor. |
| Map tiles | Defines the source and cache of the map tiles. |
| Show map | Enables or hides the background map. |
| Fit track | Automatically picks a scale so the track fits into the layer. |
| Scale | Sets the map scale when auto-fit is off. |
| Map transparency | Makes the background map more transparent. |
| Border | Color, thickness, and rounding of the layer border. |
| 3D view | Enables the tilted 3D view of the map. |
| Tilt | Tilt strength in the 3D view (0–80°). Available only when 3D view is on. |
| Rotation | How the map is oriented: "North up", "By direction of travel", or "Manual". |
| Manual bearing | Fixed map rotation angle (0–359°). Available in "Manual" mode. |
| Min. speed for rotation (km/h) | Below this speed the map does not turn by heading. Available in "By direction of travel" mode. |
| Vehicle anchor | Where to keep the current position: "Centered" or "In the bottom third" of the frame. |

3D view, rotation, and vehicle anchor are not applied when "Fit track" is on: in this mode the map is always shown north up, without tilt.

## Figure settings

The map has figures, each with its own settings. By default all four are enabled.

### Settlement boundaries

| Setting | What it does |
|---|---|
| Display mode | "Active only" (where you are now), "Nearest", or "All polygons". |
| Line | Color and thickness of the outline. |
| Fill color | Fill color of the outline. |
| Show fill | Fill the outline with color or keep the line only. |
| Highlight current | Highlight the settlement you are in. |
| Highlight color | Color of the current settlement highlight. |
| Show cities / towns / villages / hamlets | Enables outlines by settlement type. |
| Cities / Towns / Villages / Hamlets from zoom | The scale from which to show outlines of this type. |

### Settlement labels

| Setting | What it does |
|---|---|
| Text color | Color of the names. |
| Halo color | Color of the halo around the text for readability. |
| Font size | Base size of the names. |
| Show marker | Draw a dot next to the settlement name. |
| Show cities / towns / villages / hamlets | Enables names by settlement type. |
| Cities / Towns / Villages / Hamlets from zoom | The scale from which to show names of this type. |
| Cities / Towns / Villages / Hamlets size, % | Relative size of names of this type. |

### Track

| Setting | What it does |
|---|---|
| Line | Color, thickness, and style of the track line. |
| Traveled path only | Draw only the already traveled part of the route. |

### Position marker

| Setting | What it does |
|---|---|
| Fill color | Color of the current position dot. |
| Border color | Color of the marker border. |
| Size | Size of the marker. |

## Tips

- Settlement names and outlines come from OpenStreetMap and appear as the data loads; in preview they may show up with a delay.
- In the 3D view, names of distant settlements automatically shrink — creating a depth effect.
- "By direction of travel" mode is handy for dynamic trips; to keep the map from jittering at stops, raise "Min. speed for rotation".
- "In the bottom third" together with the 3D view gives a "from behind the vehicle" view, where more of the map is visible ahead.
