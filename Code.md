# Source Code Walkthrough

[Up](Developer) | [Next](VelitaskPlagin) | [Русский](RU-Code)

Every Java class of the plugin has a page with the full source and short explanations inside the listing, followed by the purpose, how it works, and its particulars. The production code in `src/main/java/...` is intentionally clean (no JavaDoc and no comments) — all the description lives here.

The pages follow the same order as the "Previous / Next" navigation: the plugin entry point, then the indicators in registration order (`VelitaskPlagin.defineIndicators()`), then the helper classes. The format in which an indicator is saved in a project and in a template is on its JSON page.

## Entry point

- [VelitaskPlagin](VelitaskPlagin)

## Indicators

| Indicator | Code page | JSON |
|---|---|---|
| Video | [VideoIndicator](VideoIndicator) | [JSON](VideoIndicator-JSON) |
| Audio | [AudioIndicator](AudioIndicator) | [JSON](AudioIndicator-JSON) |
| Image | [ImageIndicator](ImageIndicator) | [JSON](ImageIndicator-JSON) |
| Slider | [SliderIndicator](SliderIndicator) | [JSON](SliderIndicator-JSON) |
| Speedometer | [SpeedometerIndicator](SpeedometerIndicator) | [JSON](SpeedometerIndicator-JSON) |
| Distance Text | [DistanceTextIndicator](DistanceTextIndicator) | [JSON](DistanceTextIndicator-JSON) |
| Elevation Chart | [SlopeChartIndicator](SlopeChartIndicator) | [JSON](SlopeChartIndicator-JSON) |
| Speed Chart | [SpeedChartIndicator](SpeedChartIndicator) | [JSON](SpeedChartIndicator-JSON) |
| Slope Text | [SlopeTextIndicator](SlopeTextIndicator) | [JSON](SlopeTextIndicator-JSON) |
| Slope and Speed | [SlopeSpeedIndicator](SlopeSpeedIndicator) | [JSON](SlopeSpeedIndicator-JSON) |
| Temperature Text | [TemperatureTextIndicator](TemperatureTextIndicator) | [JSON](TemperatureTextIndicator-JSON) |
| Heart Text | [HeartTextIndicator](HeartTextIndicator) | [JSON](HeartTextIndicator-JSON) |
| Power Text | [PowerTextIndicator](PowerTextIndicator) | [JSON](PowerTextIndicator-JSON) |
| Lap Text | [LapTextIndicator](LapTextIndicator) | [JSON](LapTextIndicator-JSON) |
| Speed Text | [SpeedTextIndicator](SpeedTextIndicator) | [JSON](SpeedTextIndicator-JSON) |
| Cadence Text | [CadenceTextIndicator](CadenceTextIndicator) | [JSON](CadenceTextIndicator-JSON) |
| Time Text | [TimeTextIndicator](TimeTextIndicator) | [JSON](TimeTextIndicator-JSON) |
| Subtitles | [SubtitlesIndicator](SubtitlesIndicator) | [JSON](SubtitlesIndicator-JSON) |
| Text | [TextIndicator](TextIndicator) | [JSON](TextIndicator-JSON) |
| File extension | [FileExtensionIndicator](FileExtensionIndicator) | [JSON](FileExtensionIndicator-JSON) |
| Coordinates Text | [LatLonTextIndicator](LatLonTextIndicator) | [JSON](LatLonTextIndicator-JSON) |
| Map | [GeoMapIndicator](GeoMapIndicator) | [JSON](GeoMapIndicator-JSON) |
| Compass | [CompassIndicator](CompassIndicator) | [JSON](CompassIndicator-JSON) |
| Rectangle | [RectangleIndicator](RectangleIndicator) | [JSON](RectangleIndicator-JSON) |
| Ellipse | [EllipseIndicator](EllipseIndicator) | [JSON](EllipseIndicator-JSON) |
| Line | [LineIndicator](LineIndicator) | [JSON](LineIndicator-JSON) |

## Map figures (`geo/`)

- [GeoFigureContext](GeoFigureContext) — the shared figure context: projects latitude and longitude to pixels, taking the map rotation and tilt into account.
- [GeoTrackFigure](GeoTrackFigure) — the track.
- [GeoPositionFigure](GeoPositionFigure) — the current position marker.
- [GeoPlaceBoundaryFigure](GeoPlaceBoundaryFigure) — settlement boundaries.
- [GeoPlaceLabelsFigure](GeoPlaceLabelsFigure) — settlement labels.

## Slope analytics (`slope/`)

- [SlopeDetector](SlopeDetector) — splits the track into groups of climbs, descents and flats when a source is imported.
- [SlopeGroup](SlopeGroup) — the accumulator of a single group.
- [SlopeGroupAtom](SlopeGroupAtom) — a row of the group table in the plugin database.

## Charts (`charts/`)

- [MillimetersChart](MillimetersChart) — converts distance millimeters to pixels for the charts.

## Slider

- [SliderTimeMode](SliderTimeMode) — the time mode of slides.
- [SliderAppearanceIn](SliderAppearanceIn) — appearance effects.
- [SliderAppearanceOut](SliderAppearanceOut) — disappearance effects.
- [SliderSegmentKind](SliderSegmentKind) — the kind of a schedule segment.
- [SliderSegment](SliderSegment) — a schedule segment.
- [SliderTimelineMap](SliderTimelineMap) — the schedule of slides and pauses.
