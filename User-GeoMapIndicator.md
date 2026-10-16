# Map

[Back to list](User) | [JSON template](User-JSON-GeoMapIndicator) | [Русский](RU-User-GeoMapIndicator)

## What it does

Shows an OpenStreetMap map that follows your current position from the GPS track, and draws the covered route and a position marker on it. The map can be rotated to the direction of movement, tilted into a 3D view, or shown with the whole track fitted in.

## When to use it

- A mini-map in the corner of the video with the route and the current position.
- An overview map of the whole track: turn on "Fit track".
- A "navigator-style" map: rotation to the direction of movement, tilt and the position in the bottom third.
- A map with city and town labels and a highlight of the place where you currently are.

## Settings

Settings of the map itself:

| Setting | What it does |
|---|---|
| Geo | Chooses the coordinate source (GPS track) the map is built from. |
| Visible | Shows or hides the map itself. The track, the marker and the labels remain visible. |
| Fit track | Scales the map so that the whole track fits in the frame. When on, the map is not rotated or tilted, and "Map zoom" is disabled. Off by default. |
| Map zoom | The map detail level from 8 to 19. The default is 14. The larger the number, the closer the scale. Unavailable while "Fit track" is on. |
| Transparency | Map transparency from 0 % (opaque) to 100 % (invisible). The track and markers are not affected. |
| Border | A border around the map: color, thickness, line style, dash pattern and corner radius. By default it is a white solid border 1 pixel wide with no rounding; a thickness of 0 removes the border. |
| 3D view | Turns on the map tilt, as if looking forward along the direction of movement. Off by default. |
| Tilt angle | How strongly the map is tilted in the 3D view: from 0° (flat) to 85°. The default is 50°. Available while "3D view" is on. |
| Rotation | How the map is rotated: "North up", "Heading up" or "Manual". The default is "North up". |
| Manual bearing | The map rotation angle from 0° to 359° in the "Manual" mode. The default is 0°. |
| Min speed to rotate (km/h) | In the "Heading up" mode the map turns only when the speed is not below this value (from 0 to 50 km/h, 2 by default). Below it the map keeps the last direction. |
| Vehicle anchor | Where on the map the current position is: "Center" or "Bottom third" (so more of the road ahead is visible). The default is "Center". |

There are two skins for ready-made looks: "Faded" (the map is visible with 60 % transparency) and "No map" (hides the map, leaving the track and the markers).

## Figures on the map

Figures are drawn on top of the map. By default "Track" and "Position marker" are added. Other figures can be added with the add-figure command of the map layer; the order of the figures sets the stacking order — each next one is drawn over the previous one.

### Track

The GPS track line.

| Setting | What it does |
|---|---|
| Line | The line color, thickness (from 1 to 30, 5 by default), line style and dash pattern. Red and solid by default. |
| Passed only | Shows the track only up to the current position. Off by default — the whole track is visible. |

Line styles: "Solid", "Dash", "Dot", "Dash-dot", "Dash-dot-dot", "Long dash", "Short dash", "Custom". "Dash pattern" is available for the "Custom" style: numbers separated by commas — the dash length, the gap length and so on, for example `12,6`.

### Position marker

A circle at the current position.

| Setting | What it does |
|---|---|
| Fill color | The circle color. Blue by default. |
| Stroke color | The circle outline color. White by default. |
| Size | The circle diameter from 4 to 100. The default is 30. |

### Place boundaries

The outlines of cities, towns, villages and hamlets. If a place has no outline, a circle of approximate size is drawn.

| Setting | What it does |
|---|---|
| Display mode | "Active only" — the outline of the place where you are; "Nearest" — the outline of the nearest place; "All polygons" — all places in the frame. The default is "Active only". |
| Line | The color, thickness (from 1 to 20, 2 by default), line style and dash pattern of the outline. Orange-brown and solid by default. |
| Fill color | The fill color of the outlines (semi-transparent orange by default). |
| Show fill | Turns on the fill of ordinary outlines. Off by default. |
| Highlight current | Marks the current (or nearest) place with a fill and a thicker line. On by default. |
| Highlight color | The highlight color. Yellow by default. |
| Transparency | The highlight transparency from 0 to 100 %. The default is 55 %. |
| Show cities / towns / villages / hamlets | Turns the outlines of this type on or off. All are on by default. |
| Cities from zoom / Towns from zoom / Villages from zoom / Hamlets from zoom | From which map zoom (from 1 to 19) this type is shown. The defaults are 8, 10, 12 and 14. |

In the "Active only" mode the place where you are is shown regardless of the type switches and the "from zoom" values.

### Place labels

The names of cities, towns, villages and hamlets. Labels do not overlap one another: when there is not enough room, small places are skipped.

| Setting | What it does |
|---|---|
| Text color | The letter color. Dark gray by default. |
| Halo color | The color of the letter outline for readability. White by default. |
| Size | The base font size from 8 to 72. The default is 16. |
| Show marker | Puts a dot next to the label. Off by default. |
| Show cities / towns / villages / hamlets | Turns the labels of this type on or off. All are on by default. |
| Cities from zoom / Towns from zoom / Villages from zoom / Hamlets from zoom | From which map zoom (from 1 to 19) this type is shown. The defaults are 8, 10, 12 and 14. |
| City size, % / Town size, % / Village size, % / Hamlet size, % | The label size of this type as a percentage of the base (from 10 to 300). The defaults are 100, 85, 72 and 62. |

## Tips

- If there is no map, check that a source with GPS coordinates is selected in "Geo".
- Map tiles are loaded over the network: when exporting a video, make sure the connection is available, otherwise part of the map may not be drawn.
- Small places (villages, hamlets) appear only at a close scale: the threshold is set by the "from zoom" setting.
- For a navigation view, turn on "3D view", choose the "Heading up" rotation and the "Bottom third" position.
- For a background map over the whole video, increase "Transparency", and in the "Fit track" mode remember that rotation and tilt are not applied.
