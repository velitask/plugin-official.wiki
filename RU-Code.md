# Разбор исходного кода

[Вверх](RU-Developer) | [Следующий](RU-VelitaskPlagin) | [English](Code)

Каждому Java-классу плагина соответствует страница с полным исходником и короткими пояснениями внутри листинга, а под ним — назначение, разбор работы и особенности. Production-код в `src/main/java/...` намеренно чистый (без JavaDoc и комментариев) — всё описание живёт здесь.

Страницы идут в том же порядке, что и навигация «Предыдущий / Следующий»: точка входа плагина, затем индикаторы в порядке регистрации (`VelitaskPlagin.defineIndicators()`), затем вспомогательные классы. Формат сохранения индикатора в проекте и шаблоне — на его JSON-странице.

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
