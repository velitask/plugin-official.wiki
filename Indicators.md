# Indicators

[Up](Developer) | [Русский](RU-Indicators)

An overview of all 26 indicators of the plugin-official plugin. Each one has a code page with the full source and a walkthrough (table of contents — [Code](Code)) and a JSON page with the save format. The user-facing description is at [User](User).

## Media

| Indicator | Source | What it shows |
|---|---|---|
| [VideoIndicator](VideoIndicator) | video | The video source frame for the current moment in a picture-in-picture window: fit modes, a frame with rounded corners, sound with volume, adaptive source selection inside a slider. |
| [AudioIndicator](AudioIndicator) | audio | A scrolling waveform of an audio file with a current-moment line; plays the sound. |
| [ImageIndicator](ImageIndicator) | image | A static image: fit modes, a frame with rounded corners, adaptive source selection. |
| [SliderIndicator](SliderIndicator) | project videos and images | Draws nothing itself: lays the project sources out into a schedule of slides and pauses and controls the time, visibility and volume of the nested "Video" and "Image" indicators; appearance and disappearance effects; the project time map. |

## Speed and distance

| Indicator | Source | What it shows |
|---|---|---|
| [SpeedometerIndicator](SpeedometerIndicator) | distance | A round speedometer with a needle, a tail and a number. Scales of 40 / 80 / 160 / 320 km/h, SVG artwork with configurable colors. |
| [DistanceTextIndicator](DistanceTextIndicator) | distance | The covered and full track distance from a text template in the selected units. |
| [SpeedTextIndicator](SpeedTextIndicator) | speed | The current speed from a text template in the selected units. |

## Slope and charts

| Indicator | Source | What it shows |
|---|---|---|
| [SlopeChartIndicator](SlopeChartIndicator) | slope (+ plugin DB) | The elevation profile along the distance, filled by groups of climbs, descents and flats, with a position marker. |
| [SpeedChartIndicator](SpeedChartIndicator) | distance | A speed chart in a window around the current position: a fill whose color shifts with the speed level, and an average speed line. |
| [SlopeTextIndicator](SlopeTextIndicator) | slope (+ plugin DB) | The slope type, percent, length and height difference of the group, and the accumulated climb and descent, from a text template. |
| [SlopeSpeedIndicator](SlopeSpeedIndicator) | slope + distance | Two lines: the slope with a percent and a color by type, and the speed below it. |

## Sensors

| Indicator | Source | What it shows |
|---|---|---|
| [TemperatureTextIndicator](TemperatureTextIndicator) | temperature | The current temperature in the selected scale from a text template. |
| [HeartTextIndicator](HeartTextIndicator) | heart rate | The current heart rate from a text template. |
| [PowerTextIndicator](PowerTextIndicator) | power | The current power from a text template. |
| [LapTextIndicator](LapTextIndicator) | laps | The current lap number, the total number of laps and how many are left. |
| [CadenceTextIndicator](CadenceTextIndicator) | cadence | The current cadence from a text template. |

## Time and text

| Indicator | Source | What it shows |
|---|---|---|
| [TimeTextIndicator](TimeTextIndicator) | reference source (optional) | The current time in the selected zone and format, and the elapsed and remaining time — from the reference source or from the project period. |
| [SubtitlesIndicator](SubtitlesIndicator) | subtitles | The current subtitle line: whole, by words, by characters or karaoke; highlight and background. |
| [TextIndicator](TextIndicator) | — | An arbitrary static caption. |
| [FileExtensionIndicator](FileExtensionIndicator) | source file | The file extension drawn large across the whole layer — a fallback thumbnail for files of an unknown type. |

## Geolocation

| Indicator | Source | What it shows |
|---|---|---|
| [LatLonTextIndicator](LatLonTextIndicator) | geolocation | Latitude and longitude: signed decimal, with N/S/E/W, or degrees-minutes-seconds. |
| [GeoMapIndicator](GeoMapIndicator) | geolocation + OSM tiles | A map around the current position or over the whole track, with 3D tilt and rotation; on top of it are the figures: track, position marker, settlement boundaries and labels. |
| [CompassIndicator](CompassIndicator) | geolocation | A compass rose rotated to the direction of movement (by GPS, not by magnetic north). |

## Shapes

| Indicator | Source | What it shows |
|---|---|---|
| [RectangleIndicator](RectangleIndicator) | — | A rectangle with a fill and a border with rounded corners — for example, a backing under text. |
| [EllipseIndicator](EllipseIndicator) | — | An ellipse inscribed into the layer (a circle on a square layer) with a fill and a stroke. |
| [LineIndicator](LineIndicator) | — | A straight line across the layer: horizontal, vertical or one of the two diagonals; color, thickness, dashes. |

## Plugin entry point

| Class | What it does |
|---|---|
| [VelitaskPlagin](VelitaskPlagin) | The `IPlagin` entry point: registers all 26 indicators, declares its own DB (`getDbVersion()` = 1) and, when a source with a slope sensor is imported, builds the groups of climbs, descents and flats through `SlopeDetector`. "Slope Text", "Elevation Chart" and "Slope and Speed" depend on these groups. |

## Helper classes

Classes from the `geo/`, `slope/` and `charts/` subpackages and the slider classes. They do not appear in the application's indicator list, but each has a code page — they are used by the main indicators.

| Class | Package | What it does |
|---|---|---|
| [GeoFigureContext](GeoFigureContext) | `geo/` | The shared map figure context: projects latitude and longitude to pixels through the map transform (rotation, tilt). |
| [GeoTrackFigure](GeoTrackFigure) | `geo/` | The track as a polyline — whole, or only the covered part. |
| [GeoPositionFigure](GeoPositionFigure) | `geo/` | The current position marker. |
| [GeoPlaceBoundaryFigure](GeoPlaceBoundaryFigure) | `geo/` | Settlement boundaries with the current one highlighted. |
| [GeoPlaceLabelsFigure](GeoPlaceLabelsFigure) | `geo/` | Settlement labels by type and zoom thresholds. |
| [SlopeDetector](SlopeDetector) | `slope/` | Streaming split of slope points into groups by type. Used by `VelitaskPlagin.onSourceImported`. |
| [SlopeGroup](SlopeGroup) | `slope/` | The accumulator of a single group; builds the final row for the DB. |
| [SlopeGroupAtom](SlopeGroupAtom) | `slope/` | A row of the `slope_groups` table of the plugin DB. |
| [MillimetersChart](MillimetersChart) | `charts/` | Converts distance millimeters to pixels for "Elevation Chart" and "Speed Chart". |
| [SliderTimeMode](SliderTimeMode) | slider | The time mode of slides. |
| [SliderAppearanceIn](SliderAppearanceIn) | slider | Appearance effects. |
| [SliderAppearanceOut](SliderAppearanceOut) | slider | Disappearance effects. |
| [SliderSegmentKind](SliderSegmentKind) | slider | The kind of a schedule segment: a source (slide) or an empty segment (pause). |
| [SliderSegment](SliderSegment) | slider | A schedule segment. |
| [SliderTimelineMap](SliderTimelineMap) | slider | The schedule of slides and pauses and the time conversion. |
