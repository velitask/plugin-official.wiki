# Source Code Walkthrough

[Up](Developer) | [Next](VelitaskPlagin) | [Русский](RU-Code)

Every Java class of the plugin has a page with the full source and short explanations inside the listing, followed by the purpose, how it works, and its particulars. The production code in `src/main/java/...` is intentionally clean (no JavaDoc and no comments) — all the description lives here.

The pages follow the same order as the "Previous / Next" navigation: the plugin entry point, then the indicators in registration order (`VelitaskPlagin.defineIndicators()`), then the helper classes by package: map figures, slope analytics, charts, slider, G-force, source previews, and data processing on import (pause formulas, filters, compression, import plans). The format in which an indicator is saved in a project and in a template is on its JSON page.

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
| Balance Text | [BalanceTextIndicator](BalanceTextIndicator) | [JSON](BalanceTextIndicator-JSON) |
| Gears Text | [GearsTextIndicator](GearsTextIndicator) | [JSON](GearsTextIndicator-JSON) |
| Device Grade Text | [GradeTextIndicator](GradeTextIndicator) | [JSON](GradeTextIndicator-JSON) |
| G-force | [GForceIndicator](GForceIndicator) | [JSON](GForceIndicator-JSON) |
| G-force Text | [GForceTextIndicator](GForceTextIndicator) | [JSON](GForceTextIndicator-JSON) |
| Accelerometer Text | [AccelerometerTextIndicator](AccelerometerTextIndicator) | [JSON](AccelerometerTextIndicator-JSON) |
| Gyroscope Text | [GyroscopeTextIndicator](GyroscopeTextIndicator) | [JSON](GyroscopeTextIndicator-JSON) |
| Orientation Text | [OrientationTextIndicator](OrientationTextIndicator) | [JSON](OrientationTextIndicator-JSON) |
| Attitude Text | [AttitudeTextIndicator](AttitudeTextIndicator) | [JSON](AttitudeTextIndicator-JSON) |
| Pedal Efficiency Text | [PedalEfficiencyTextIndicator](PedalEfficiencyTextIndicator) | [JSON](PedalEfficiencyTextIndicator-JSON) |
| Pedal Smoothness Text | [PedalSmoothnessTextIndicator](PedalSmoothnessTextIndicator) | [JSON](PedalSmoothnessTextIndicator-JSON) |
| Pedal Dynamics Text | [PedalDynamicsTextIndicator](PedalDynamicsTextIndicator) | [JSON](PedalDynamicsTextIndicator-JSON) |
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

## G-force

- [GForcePause](GForcePause) — what to show in the "G-force" and "G-force Text" indicators when the frame time falls into a recording pause.

## Source previews (`previews/`)

The preview generators are registered in `VelitaskPlagin.definePreviewGenerators()` and build a programmatic thumbnail template from a single indicator layer.

- [VideoPreviewGenerator](VideoPreviewGenerator) — video file previews: a layer of the "Video" indicator.
- [ImagePreviewGenerator](ImagePreviewGenerator) — image previews: a layer of the "Image" indicator.
- [AudioPreviewGenerator](AudioPreviewGenerator) — audio file previews: a layer of the "Audio" indicator.
- [GeoPreviewGenerator](GeoPreviewGenerator) — geodata previews: a layer of the "Map" indicator.

## Data processing on import (`processing/`)

Processing formulas (pauses, filters, compression) and the import plans that the plugin hands to the application through `defineImportSteps()` and `defineImportPlans()`.

- [FormulaParameters](FormulaParameters) — the factory methods the formulas use to create their parameters.
- [BuiltinScenarios](BuiltinScenarios) — the single place where the plugin lists the steps (formulas) and the import plans.

### Import plans (`processing/plans/`)

For each kind of source, a plan defines the stages and the values for each sensor.

- [GpxImportPlan](GpxImportPlan) — GPX tracks.
- [FitImportPlan](FitImportPlan) — FIT activity files.
- [TcxImportPlan](TcxImportPlan) — TCX workout files.
- [TmgImportPlan](TmgImportPlan) — TMG telemetry recordings.
- [GoproImportPlan](GoproImportPlan) — telemetry from GoPro clips.
- [DjiImportPlan](DjiImportPlan) — telemetry inside DJI video files.
- [DjiSrtImportPlan](DjiSrtImportPlan) — DJI telemetry from an SRT subtitle file.

### Pauses (`processing/gaps/`)

- [StepGaps](StepGaps) — "Pauses by recording gap": a pause where noticeably more time passed between neighbouring points than usual.
- [ExplicitGaps](ExplicitGaps) — "Pauses from the file": only the pauses recorded by the device itself.
- [UnchangedGaps](UnchangedGaps) — "Pauses by frozen value": the sensor value did not change for longer than the given time.
- [FollowGaps](FollowGaps) — "Pauses as in the reference sensor": repeats the pauses of another sensor of the source.
- [ThresholdGaps](ThresholdGaps) — the base of the formulas with two thresholds: stop and movement.
- [SpeedThresholdGaps](SpeedThresholdGaps) — "Pauses by stop: speed".
- [StayGaps](StayGaps) — the base of the "stay" formulas: points within a radius for longer than the given time.
- [GeoStayGaps](GeoStayGaps) — "Pauses at a stop: GPS".

### Filters (`processing/filters/`)

- [ValueFilter](ValueFilter) — the base of the filters that change a single numeric value without deleting atoms.
- [BadPointFilter](BadPointFilter) — the base of the "Bad … points" family: deletes values that cannot be trusted.
- [GeoBadPointFilter](GeoBadPointFilter) — "Bad GPS points".
- [HeartBadPointFilter](HeartBadPointFilter) — "Bad heart rate points".
- [SpeedBadPointFilter](SpeedBadPointFilter) — "Bad speed points".
- [CyclingPowerBadPointFilter](CyclingPowerBadPointFilter) — "Bad power points".
- [PowerBalanceBadPointFilter](PowerBalanceBadPointFilter) — "Bad power balance points".
- [ElevationBadPointFilter](ElevationBadPointFilter) — "Bad elevation points".
- [SlopeBadPointFilter](SlopeBadPointFilter) — "Bad slope points".
- [ExponentialFilter](ExponentialFilter) — the base of the "Gradual smoothing" filters.
- [SpeedExponentialFilter](SpeedExponentialFilter) — "Gradual smoothing: speed".
- [DriftFilter](DriftFilter) — the base of the "Drift … at a stop" filters.
- [SpeedDriftFilter](SpeedDriftFilter) — "Speed drift at a stop".
- [StayFilter](StayFilter) — the base of the "Stop at a single point" filters.
- [GeoStayFilter](GeoStayFilter) — "Stop at a single point: GPS".
- [WindowAverage](WindowAverage) — the shared calculation block of average smoothing (not an import step).
- [AverageFilter](AverageFilter) — the base of "Smoothing by average" for sensors with a single number per atom.
- [SpeedAverageFilter](SpeedAverageFilter) — "Smoothing by average: speed".
- [VectorAverageFilter](VectorAverageFilter) — the base of "Smoothing by average" for sensors with several numbers per atom.
- [AccelAverageFilter](AccelAverageFilter) — "Smoothing by average: acceleration".
- [GyroAverageFilter](GyroAverageFilter) — "Smoothing by average: rotation".
- [OrientAverageFilter](OrientAverageFilter) — "Smoothing by average: camera orientation".
- [AttitudeAverageFilter](AttitudeAverageFilter) — "Smoothing by average: angles".

### Compression (`processing/compress/`)

- [SameValueCompress](SameValueCompress) — "Data compression": merges consecutive identical points, the values do not change.
- [ToleranceCompress](ToleranceCompress) — the base of "Tolerance compression" for sensors with several components.
- [AccelToleranceCompress](AccelToleranceCompress) — "Tolerance compression: acceleration".
- [GyroToleranceCompress](GyroToleranceCompress) — "Tolerance compression: rotation".
- [OrientToleranceCompress](OrientToleranceCompress) — "Tolerance compression: camera orientation".
- [AttitudeToleranceCompress](AttitudeToleranceCompress) — "Tolerance compression: angles".
