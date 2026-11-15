# Indicators

[Up](Developer) | [Русский](RU-Indicators)

An overview of all 38 indicators of the plugin-official plugin. Each one has a code page with the full source and a walkthrough (table of contents — [Code](Code)) and a JSON page with the save format. The user-facing description is at [User](User).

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
| [BalanceTextIndicator](BalanceTextIndicator) | power balance | The current share of power of the left and right leg from a text template. |
| [GearsTextIndicator](GearsTextIndicator) | gears | The current gear — the numbers, the tooth counts and the gear ratio — from a text template. |
| [GradeTextIndicator](GradeTextIndicator) | device grade | The grade recorded by the device itself, from a text template (unlike the calculated "Slope Text"). |
| [GForceIndicator](GForceIndicator) | g-force | A circle with a dot for the current g-force, a trail over the last seconds, an optional peak mark, the full value and its longitudinal and lateral components. |
| [GForceTextIndicator](GForceTextIndicator) | g-force | The full g-force, the longitudinal and lateral components with a sign, and the peak since the start of the recording, from a text template in the selected units (g or m/s²). |
| [AccelerometerTextIndicator](AccelerometerTextIndicator) | accelerometer | The acceleration along the three camera axes and the vector magnitude in the selected units (g or m/s²) from a text template. |
| [GyroscopeTextIndicator](GyroscopeTextIndicator) | gyroscope | The angular velocity around the three camera axes and the vector magnitude in °/s from a text template. |
| [OrientationTextIndicator](OrientationTextIndicator) | orientation | The camera roll, pitch and yaw in degrees from a text template. |
| [AttitudeTextIndicator](AttitudeTextIndicator) | orientation angles | The yaw, pitch and roll of a drone body or gimbal in degrees from a text template. |
| [PedalEfficiencyTextIndicator](PedalEfficiencyTextIndicator) | pedal efficiency | The torque effectiveness and the pedal smoothness of the selected leg from a text template. |
| [PedalSmoothnessTextIndicator](PedalSmoothnessTextIndicator) | pedal smoothness | The overall pedal smoothness from a text template. |
| [PedalDynamicsTextIndicator](PedalDynamicsTextIndicator) | pedal dynamics | The platform center offset, the power phase and its peak of the selected leg from a text template. |
| [LapTextIndicator](LapTextIndicator) | laps | The current lap number, the total number of laps and how many are left. |
| [CadenceTextIndicator](CadenceTextIndicator) | cadence | The current cadence from a text template. |

## Time and text

| Indicator | Source | What it shows |
|---|---|---|
| [TimeTextIndicator](TimeTextIndicator) | reference source (optional) | The current time in the selected zone and format, the elapsed and remaining time — from the reference source or from the project period. |
| [SubtitlesIndicator](SubtitlesIndicator) | subtitles | The current subtitle line: whole, word by word, character by character or karaoke; highlight and background. |
| [TextIndicator](TextIndicator) | — | An arbitrary static caption. |
| [FileExtensionIndicator](FileExtensionIndicator) | source file | The file extension, large, across the whole layer — a fallback preview for files of an unknown type. |

## Geolocation

| Indicator | Source | What it shows |
|---|---|---|
| [LatLonTextIndicator](LatLonTextIndicator) | geolocation | Latitude and longitude: signed decimal, with N/S/E/W, or degrees-minutes-seconds. |
| [GeoMapIndicator](GeoMapIndicator) | geolocation + OSM tiles | A map around the current position or over the whole track, with a 3D tilt and rotation; on top of it, the figures: the track, the position marker, the settlement boundaries and labels. |
| [CompassIndicator](CompassIndicator) | geolocation | A compass rose rotated to the direction of travel (by GPS, not by magnetic north). |

## Shapes

| Indicator | Source | What it shows |
|---|---|---|
| [RectangleIndicator](RectangleIndicator) | — | A rectangle with a fill and a frame with rounded corners — for example, a backing under text. |
| [EllipseIndicator](EllipseIndicator) | — | An ellipse inscribed in the layer (a circle on a square layer), with a fill and a stroke. |
| [LineIndicator](LineIndicator) | — | A straight line across the layer: horizontal, vertical or one of the two diagonals; color, thickness, dashes. |

## Plugin entry point

| Class | What it does |
|---|---|
| [VelitaskPlagin](VelitaskPlagin) | The `IPlagin` entry point: registers all 38 indicators, declares its own database (`getDbVersion()` = 1) and, when a source with a slope sensor is imported, builds groups of climbs, descents and flats through `SlopeDetector`. "Slope Text", "Elevation Chart" and "Slope and Speed" depend on these groups. |

## Helper classes

Classes from the `geo/`, `slope/` and `charts/` subpackages, and the slider and G-force classes. They are not in the application's indicator list, but each one has a code page — they are used by the main indicators.

| Class | Package | What it does |
|---|---|---|
| [GeoFigureContext](GeoFigureContext) | `geo/` | The shared context of the map figures: projects latitude and longitude to pixels through the map transform (rotation, tilt). |
| [GeoTrackFigure](GeoTrackFigure) | `geo/` | The track as a polyline — whole or only the part already passed. |
| [GeoPositionFigure](GeoPositionFigure) | `geo/` | The current position marker. |
| [GeoPlaceBoundaryFigure](GeoPlaceBoundaryFigure) | `geo/` | Settlement boundaries with the current one highlighted. |
| [GeoPlaceLabelsFigure](GeoPlaceLabelsFigure) | `geo/` | Settlement labels by type and zoom thresholds. |
| [SlopeDetector](SlopeDetector) | `slope/` | Streaming split of slope points into groups by type. Used by `VelitaskPlagin.onSourceImported`. |
| [SlopeGroup](SlopeGroup) | `slope/` | The accumulator of a single group; builds the resulting database row. |
| [SlopeGroupAtom](SlopeGroupAtom) | `slope/` | A row of the `slope_groups` table of the plugin database. |
| [MillimetersChart](MillimetersChart) | `charts/` | Converts distance millimeters to pixels for "Elevation Chart" and "Speed Chart". |
| [SliderTimeMode](SliderTimeMode) | slider | The time mode of slides. |
| [SliderAppearanceIn](SliderAppearanceIn) | slider | Appearance effects. |
| [SliderAppearanceOut](SliderAppearanceOut) | slider | Disappearance effects. |
| [SliderSegmentKind](SliderSegmentKind) | slider | The kind of a schedule segment: a source (slide) or an empty segment (pause). |
| [SliderSegment](SliderSegment) | slider | A schedule segment. |
| [SliderTimelineMap](SliderTimelineMap) | slider | The schedule of slides and pauses and the time conversion. |
| [GForcePause](GForcePause) | g-force | What to show in the "G-force" and "G-force Text" indicators when the frame time falls into a recording pause. |

## Source previews and processing on import

The plugin gives the application more than indicators. Four preview generators (`previews/`: [VideoPreviewGenerator](VideoPreviewGenerator), [ImagePreviewGenerator](ImagePreviewGenerator), [AudioPreviewGenerator](AudioPreviewGenerator), [GeoPreviewGenerator](GeoPreviewGenerator)) build the source thumbnails. The processing of sensor data on import — pause formulas, filters, compression — and the import plans (GPX, FIT, TCX, TMG, GoPro, DJI, DJI SRT) are listed by [BuiltinScenarios](BuiltinScenarios); the formula parameters are created by [FormulaParameters](FormulaParameters). The full list of classes of these packages is in the [Code](Code) table of contents.
