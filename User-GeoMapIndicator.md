# Map

[Back to list](User) | [JSON template](User-JSON-GeoMapIndicator) | [Русский](RU-User-GeoMapIndicator)

## What it does

Shows an OpenStreetMap map that follows your current position from the GPS track, and draws the route covered and a position marker on it. The map can be rotated along the direction of movement, tilted into a 3D view, or show the whole track at once.

## When to use it

- A mini-map in the corner of a video with the route and the current location.
- An overview map of the whole track: turn on "Fit track".
- A "navigator-style" map: rotation along the direction of movement, a tilt and the position in the lower third.
- A map with captions of cities and towns and a highlight of the place where you are now.

## Settings

Settings of the map itself:

| Setting | What it does |
|---|---|
| Geo | Chooses the source of coordinates (the GPS track) the map is built from. |
| Visible | Shows or hides the map itself. The track, the marker and the captions stay visible. |
| Fit track | Scales the map so that the whole track fits in the frame. When turned on, the map is not rotated or tilted, and "Map zoom" is disabled. Off by default. |
| Map zoom | The level of map detail from 8 to 19. The default is 14. The larger the number, the larger the scale. Not available when "Fit track" is on. |
| Transparency | The transparency of the map from 0 % (opaque) to 100 % (invisible). The track and the markers are not affected. |
| Border | A border around the map: color, thickness, line style, dash pattern and corner radius. By default, a white solid border of 1 pixel without rounding; thickness 0 removes the border. |
| 3D view | Turns on the tilt of the map, as when looking forward along the direction of movement. Off by default. |
| Tilt angle | How strongly the map is tilted in the 3D view: from 0° (flat) to 85°. The default is 50°. Available when "3D view" is on. |
| Rotation | How the map is rotated: "North up", "Heading up" or "Manual". The default is "North up". |
| Manual bearing | The rotation angle of the map from 0° to 359° in the "Manual" mode. The default is 0°. |
| Min speed to rotate (km/h) | In the "Heading up" mode the map turns only when the speed is not lower than this value (from 0 to 50 km/h, 2 by default). Below it, the map keeps the last direction. |
| Vehicle anchor | Where on the map the current position is: "Center" or "Bottom third" (so more of the road ahead is visible). The default is "Center". |

For ready-made looks there are two skins: "Faded" (the map is visible with a transparency of 60 %) and "No map" (hides the map, leaving the track and the markers).

## Figures on the map

Figures are drawn on top of the map. By default "Track" and "Position marker" are added. The other figures can be added with the add-figure command of the map layer; the order of the figures sets the order of overlay: each next one is drawn over the previous one.

### Track

The line of the GPS track.

| Setting | What it does |
|---|---|
| Line | The line color, the thickness (from 1 to 30, 5 by default), the line style and the dash pattern. Red and solid by default. |
| Passed only | Shows the track only up to the current position. Off by default: the whole track is visible. |

Line styles: "Solid", "Dash", "Dot", "Dash-dot", "Dash-dot-dot", "Long dash", "Short dash", "Custom". "Dash pattern" is available for the "Custom" style: numbers separated by commas, the length of a dash, the length of a gap and so on, for example `12,6`.

### Position marker

A circle at the current position.

| Setting | What it does |
|---|---|
| Fill color | The color of the circle. Blue by default. |
| Stroke color | The color of the outline of the circle. White by default. |
| Size | The diameter of the circle from 4 to 100. The default is 30. |

### Place boundaries

Outlines of cities, towns, villages and hamlets. If a place has no outline, a circle of approximate size is drawn.

| Setting | What it does |
|---|---|
| Display mode | "Active only": the outline of the place where you are; "Nearest": the outline of the nearest place; "All polygons": all places in the frame. The default is "Active only". |
| Line | The color, the thickness (from 1 to 20, 2 by default), the line style and the dash pattern of the outline. Orange-brown and solid by default. |
| Fill color | The fill color of the outlines (semi-transparent orange by default). |
| Show fill | Turns on the fill of ordinary outlines. Off by default. |
| Highlight current | Marks the current (or nearest) place with a fill and a thicker line. On by default. |
| Highlight color | The highlight color. Yellow by default. |
| Transparency | The transparency of the highlight from 0 to 100 %. The default is 55 %. |
| Show cities / Show towns / Show villages / Show hamlets | Turns the outlines of this type on or off. All are on by default. |
| Cities from zoom / Towns from zoom / Villages from zoom / Hamlets from zoom | From which map zoom (from 1 to 19) to show this type. The defaults are 8, 10, 12 and 14. |

In the "Active only" mode the place where you are is shown regardless of the type switches and the "from zoom" values.

### Place labels

Names of cities, towns, villages and hamlets. The captions do not overlap each other: when there is not enough room, small places are skipped.

| Setting | What it does |
|---|---|
| Text color | The color of the letters. Dark gray by default. |
| Halo color | The color of the outline of the letters for legibility. White by default. |
| Size | The base font size from 8 to 72. The default is 16. |
| Show marker | Puts a dot next to the caption. Off by default. |
| Show cities / Show towns / Show villages / Show hamlets | Turns the captions of this type on or off. All are on by default. |
| Cities from zoom / Towns from zoom / Villages from zoom / Hamlets from zoom | From which map zoom (from 1 to 19) to show this type. The defaults are 8, 10, 12 and 14. |
| City size, % / Town size, % / Village size, % / Hamlet size, % | The size of the caption of this type as a percentage of the base one (from 10 to 300). The defaults are 100, 85, 72 and 62. |

## Tips

- If there is no map, check that a source with GPS coordinates is selected in "Geo".
- The map tiles are loaded over the network: when exporting a video, make sure the connection is available, otherwise part of the map may not be drawn.
- Small places (villages, hamlets) appear only at a large scale: the threshold is set by the "from zoom" setting.
- For a navigation view turn on "3D view", choose the rotation "Heading up" and the position "Bottom third".
- For a map background over the whole video increase "Transparency", and in the "Fit track" mode remember that rotation and tilt are not applied.
- During a recording pause (a stop, a device auto-pause) the map and the marker stand at the last point before the pause.
- Until the map tiles are loaded, the source preview is not saved and is redrawn when the tiles appear.
