# Разбор исходного кода

[Вверх](RU-Developer) | [Следующий](RU-VelitaskPlagin) | [English](Code)

Каждому Java-классу плагина соответствует страница с полным исходником и короткими пояснениями внутри листинга, а под ним — назначение, разбор работы и особенности. Production-код в `src/main/java/...` намеренно чистый (без JavaDoc и комментариев) — всё описание живёт здесь.

Страницы идут в том же порядке, что и навигация «Предыдущий / Следующий»: точка входа плагина, затем индикаторы в порядке регистрации (`VelitaskPlagin.defineIndicators()`), затем вспомогательные классы по пакетам: фигуры карты, аналитика уклонов, графики, слайдер, перегрузка, превью источников, обработка данных при импорте (формулы паузы, фильтры, сжатие, планы импорта). Формат сохранения индикатора в проекте и шаблоне — на его JSON-странице.

## Точка входа

- [VelitaskPlagin](RU-VelitaskPlagin)

## Индикаторы

| Индикатор | Страница кода | JSON |
|---|---|---|
| Видео | [VideoIndicator](RU-VideoIndicator) | [JSON](RU-VideoIndicator-JSON) |
| Аудио | [AudioIndicator](RU-AudioIndicator) | [JSON](RU-AudioIndicator-JSON) |
| Картинка | [ImageIndicator](RU-ImageIndicator) | [JSON](RU-ImageIndicator-JSON) |
| Слайдер | [SliderIndicator](RU-SliderIndicator) | [JSON](RU-SliderIndicator-JSON) |
| Спидометр | [SpeedometerIndicator](RU-SpeedometerIndicator) | [JSON](RU-SpeedometerIndicator-JSON) |
| Дистанция Текст | [DistanceTextIndicator](RU-DistanceTextIndicator) | [JSON](RU-DistanceTextIndicator-JSON) |
| Высота График | [SlopeChartIndicator](RU-SlopeChartIndicator) | [JSON](RU-SlopeChartIndicator-JSON) |
| Скорость График | [SpeedChartIndicator](RU-SpeedChartIndicator) | [JSON](RU-SpeedChartIndicator-JSON) |
| Уклон Текст | [SlopeTextIndicator](RU-SlopeTextIndicator) | [JSON](RU-SlopeTextIndicator-JSON) |
| Уклон и скорость | [SlopeSpeedIndicator](RU-SlopeSpeedIndicator) | [JSON](RU-SlopeSpeedIndicator-JSON) |
| Температура Текст | [TemperatureTextIndicator](RU-TemperatureTextIndicator) | [JSON](RU-TemperatureTextIndicator-JSON) |
| Пульс Текст | [HeartTextIndicator](RU-HeartTextIndicator) | [JSON](RU-HeartTextIndicator-JSON) |
| Мощность Текст | [PowerTextIndicator](RU-PowerTextIndicator) | [JSON](RU-PowerTextIndicator-JSON) |
| Баланс Текст | [BalanceTextIndicator](RU-BalanceTextIndicator) | [JSON](RU-BalanceTextIndicator-JSON) |
| Передачи Текст | [GearsTextIndicator](RU-GearsTextIndicator) | [JSON](RU-GearsTextIndicator-JSON) |
| Уклон прибора Текст | [GradeTextIndicator](RU-GradeTextIndicator) | [JSON](RU-GradeTextIndicator-JSON) |
| Перегрузка | [GForceIndicator](RU-GForceIndicator) | [JSON](RU-GForceIndicator-JSON) |
| Перегрузка Текст | [GForceTextIndicator](RU-GForceTextIndicator) | [JSON](RU-GForceTextIndicator-JSON) |
| Акселерометр Текст | [AccelerometerTextIndicator](RU-AccelerometerTextIndicator) | [JSON](RU-AccelerometerTextIndicator-JSON) |
| Гироскоп Текст | [GyroscopeTextIndicator](RU-GyroscopeTextIndicator) | [JSON](RU-GyroscopeTextIndicator-JSON) |
| Ориентация Текст | [OrientationTextIndicator](RU-OrientationTextIndicator) | [JSON](RU-OrientationTextIndicator-JSON) |
| Углы ориентации Текст | [AttitudeTextIndicator](RU-AttitudeTextIndicator) | [JSON](RU-AttitudeTextIndicator-JSON) |
| Эффективность педалирования Текст | [PedalEfficiencyTextIndicator](RU-PedalEfficiencyTextIndicator) | [JSON](RU-PedalEfficiencyTextIndicator-JSON) |
| Плавность педалирования Текст | [PedalSmoothnessTextIndicator](RU-PedalSmoothnessTextIndicator) | [JSON](RU-PedalSmoothnessTextIndicator-JSON) |
| Динамика педалирования Текст | [PedalDynamicsTextIndicator](RU-PedalDynamicsTextIndicator) | [JSON](RU-PedalDynamicsTextIndicator-JSON) |
| Круг Текст | [LapTextIndicator](RU-LapTextIndicator) | [JSON](RU-LapTextIndicator-JSON) |
| Скорость Текст | [SpeedTextIndicator](RU-SpeedTextIndicator) | [JSON](RU-SpeedTextIndicator-JSON) |
| Каденс Текст | [CadenceTextIndicator](RU-CadenceTextIndicator) | [JSON](RU-CadenceTextIndicator-JSON) |
| Время Текст | [TimeTextIndicator](RU-TimeTextIndicator) | [JSON](RU-TimeTextIndicator-JSON) |
| Субтитры | [SubtitlesIndicator](RU-SubtitlesIndicator) | [JSON](RU-SubtitlesIndicator-JSON) |
| Текст | [TextIndicator](RU-TextIndicator) | [JSON](RU-TextIndicator-JSON) |
| Расширение файла | [FileExtensionIndicator](RU-FileExtensionIndicator) | [JSON](RU-FileExtensionIndicator-JSON) |
| Координаты Текст | [LatLonTextIndicator](RU-LatLonTextIndicator) | [JSON](RU-LatLonTextIndicator-JSON) |
| Карта | [GeoMapIndicator](RU-GeoMapIndicator) | [JSON](RU-GeoMapIndicator-JSON) |
| Компас | [CompassIndicator](RU-CompassIndicator) | [JSON](RU-CompassIndicator-JSON) |
| Прямоугольник | [RectangleIndicator](RU-RectangleIndicator) | [JSON](RU-RectangleIndicator-JSON) |
| Эллипс | [EllipseIndicator](RU-EllipseIndicator) | [JSON](RU-EllipseIndicator-JSON) |
| Линия | [LineIndicator](RU-LineIndicator) | [JSON](RU-LineIndicator-JSON) |

## Фигуры карты (`geo/`)

- [GeoFigureContext](RU-GeoFigureContext) — общий контекст фигур: проекция широты и долготы в пиксели с учётом поворота и наклона карты.
- [GeoTrackFigure](RU-GeoTrackFigure) — трек.
- [GeoPositionFigure](RU-GeoPositionFigure) — маркер текущей позиции.
- [GeoPlaceBoundaryFigure](RU-GeoPlaceBoundaryFigure) — границы населённых пунктов.
- [GeoPlaceLabelsFigure](RU-GeoPlaceLabelsFigure) — надписи населённых пунктов.

## Аналитика уклонов (`slope/`)

- [SlopeDetector](RU-SlopeDetector) — разбивка трека на группы подъёмов, спусков и равнин при импорте источника.
- [SlopeGroup](RU-SlopeGroup) — накопитель одной группы.
- [SlopeGroupAtom](RU-SlopeGroupAtom) — строка таблицы групп в БД плагина.

## Графики (`charts/`)

- [MillimetersChart](RU-MillimetersChart) — пересчёт миллиметров дистанции в пиксели для графиков.

## Слайдер

- [SliderTimeMode](RU-SliderTimeMode) — режим времени слайдов.
- [SliderAppearanceIn](RU-SliderAppearanceIn) — эффекты появления.
- [SliderAppearanceOut](RU-SliderAppearanceOut) — эффекты ухода.
- [SliderSegmentKind](RU-SliderSegmentKind) — вид отрезка расписания.
- [SliderSegment](RU-SliderSegment) — отрезок расписания.
- [SliderTimelineMap](RU-SliderTimelineMap) — расписание слайдов и пауз.

## Перегрузка

- [GForcePause](RU-GForcePause) — что показывать индикаторам «Перегрузка» и «Перегрузка Текст», когда время кадра попало в паузу записи.

## Превью источников (`previews/`)

Генераторы превью регистрируются в `VelitaskPlagin.definePreviewGenerators()` и собирают программный шаблон миниатюры из одного слоя индикатора.

- [VideoPreviewGenerator](RU-VideoPreviewGenerator) — превью видеофайлов: слой индикатора «Видео».
- [ImagePreviewGenerator](RU-ImagePreviewGenerator) — превью изображений: слой индикатора «Картинка».
- [AudioPreviewGenerator](RU-AudioPreviewGenerator) — превью звуковых файлов: слой индикатора «Аудио».
- [GeoPreviewGenerator](RU-GeoPreviewGenerator) — превью геоданных: слой индикатора «Карта».

## Обработка данных при импорте (`processing/`)

Формулы обработки (паузы, фильтры, сжатие) и планы импорта, которые плагин отдаёт приложению через `defineImportSteps()` и `defineImportPlans()`.

- [FormulaParameters](RU-FormulaParameters) — фабричные методы, которыми формулы создают свои параметры.
- [BuiltinScenarios](RU-BuiltinScenarios) — единая точка, где плагин перечисляет шаги (формулы) и планы импорта.

### Планы импорта (`processing/plans/`)

Для каждого вида источника план задаёт этапы и значения по каждому сенсору.

- [GpxImportPlan](RU-GpxImportPlan) — треки GPX.
- [FitImportPlan](RU-FitImportPlan) — файлы активности FIT.
- [TcxImportPlan](RU-TcxImportPlan) — файлы тренировок TCX.
- [TmgImportPlan](RU-TmgImportPlan) — записи телеметрии TMG.
- [GoproImportPlan](RU-GoproImportPlan) — телеметрия из роликов GoPro.
- [DjiImportPlan](RU-DjiImportPlan) — телеметрия внутри видеофайлов DJI.
- [DjiSrtImportPlan](RU-DjiSrtImportPlan) — телеметрия DJI из файла субтитров SRT.

### Паузы (`processing/gaps/`)

- [StepGaps](RU-StepGaps) — «Паузы по разрыву записи»: пауза там, где между соседними точками прошло заметно больше времени, чем обычно.
- [ExplicitGaps](RU-ExplicitGaps) — «Паузы из файла»: только паузы, записанные самим прибором.
- [UnchangedGaps](RU-UnchangedGaps) — «Паузы по застывшему значению»: значение сенсора не менялось дольше заданного времени.
- [FollowGaps](RU-FollowGaps) — «Паузы как у опорного сенсора»: повторяет паузы другого сенсора источника.
- [ThresholdGaps](RU-ThresholdGaps) — основа формул с двумя порогами: остановки и движения.
- [SpeedThresholdGaps](RU-SpeedThresholdGaps) — «Паузы по остановке: скорость».
- [StayGaps](RU-StayGaps) — основа формул «стоянка»: точки дольше заданного времени в пределах радиуса.
- [GeoStayGaps](RU-GeoStayGaps) — «Паузы на стоянке: GPS».

### Фильтры (`processing/filters/`)

- [ValueFilter](RU-ValueFilter) — основа фильтров, меняющих одно числовое значение, не удаляя атомы.
- [BadPointFilter](RU-BadPointFilter) — основа семейства «Плохие точки…»: удаляет значения, которым нельзя верить.
- [GeoBadPointFilter](RU-GeoBadPointFilter) — «Плохие точки GPS».
- [HeartBadPointFilter](RU-HeartBadPointFilter) — «Плохие точки пульса».
- [SpeedBadPointFilter](RU-SpeedBadPointFilter) — «Плохие точки скорости».
- [CyclingPowerBadPointFilter](RU-CyclingPowerBadPointFilter) — «Плохие точки мощности».
- [PowerBalanceBadPointFilter](RU-PowerBalanceBadPointFilter) — «Плохие точки баланса мощности».
- [ElevationBadPointFilter](RU-ElevationBadPointFilter) — «Плохие точки высоты».
- [SlopeBadPointFilter](RU-SlopeBadPointFilter) — «Плохие точки уклона».
- [ExponentialFilter](RU-ExponentialFilter) — основа фильтров «Плавное сглаживание».
- [SpeedExponentialFilter](RU-SpeedExponentialFilter) — «Плавное сглаживание: скорость».
- [DriftFilter](RU-DriftFilter) — основа фильтров «Дрейф … на стоянке».
- [SpeedDriftFilter](RU-SpeedDriftFilter) — «Дрейф скорости на стоянке».
- [StayFilter](RU-StayFilter) — основа фильтров «Стоянка в одной точке».
- [GeoStayFilter](RU-GeoStayFilter) — «Стоянка в одной точке: GPS».
- [WindowAverage](RU-WindowAverage) — общий расчётный блок сглаживания средним (не шаг импорта).
- [AverageFilter](RU-AverageFilter) — основа «Сглаживание средним» для сенсоров с одним числом в атоме.
- [SpeedAverageFilter](RU-SpeedAverageFilter) — «Сглаживание средним: скорость».
- [VectorAverageFilter](RU-VectorAverageFilter) — основа «Сглаживание средним» для сенсоров с несколькими числами в атоме.
- [AccelAverageFilter](RU-AccelAverageFilter) — «Сглаживание средним: ускорение».
- [GyroAverageFilter](RU-GyroAverageFilter) — «Сглаживание средним: вращение».
- [OrientAverageFilter](RU-OrientAverageFilter) — «Сглаживание средним: ориентация камеры».
- [AttitudeAverageFilter](RU-AttitudeAverageFilter) — «Сглаживание средним: углы».

### Сжатие (`processing/compress/`)

- [SameValueCompress](RU-SameValueCompress) — «Сжатие данных»: объединяет подряд идущие одинаковые точки, значения не меняются.
- [ToleranceCompress](RU-ToleranceCompress) — основа «Сжатие с допуском» для сенсоров с несколькими компонентами.
- [AccelToleranceCompress](RU-AccelToleranceCompress) — «Сжатие с допуском: ускорение».
- [GyroToleranceCompress](RU-GyroToleranceCompress) — «Сжатие с допуском: вращение».
- [OrientToleranceCompress](RU-OrientToleranceCompress) — «Сжатие с допуском: ориентация камеры».
- [AttitudeToleranceCompress](RU-AttitudeToleranceCompress) — «Сжатие с допуском: углы».
