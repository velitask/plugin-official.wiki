# Индикаторы

[Вверх](RU-Developer) | [English](Indicators)

Обзор всех 38 индикаторов плагина plugin-official. У каждого есть страница кода с полным исходником и разбором (оглавление — [Code](RU-Code)) и JSON-страница с форматом сохранения. Описание для пользователя — [RU-User](RU-User).

## Медиа

| Индикатор | Источник | Что показывает |
|---|---|---|
| [VideoIndicator](RU-VideoIndicator) | видео | Кадр видеоисточника на текущий момент окошком «картинка в картинке»: режимы вписывания, рамка со скруглением, звук с громкостью, адаптивный подбор источника внутри слайдера. |
| [AudioIndicator](RU-AudioIndicator) | звук | Бегущая осциллограмма звукового файла с линией текущего момента; воспроизводит звук. |
| [ImageIndicator](RU-ImageIndicator) | изображение | Статичное изображение: режимы вписывания, рамка со скруглением, адаптивный подбор источника. |
| [SliderIndicator](RU-SliderIndicator) | видео и изображения проекта | Сам не рисует: раскладывает источники проекта в расписание слайдов и пауз и управляет временем, видимостью и громкостью вложенных «Видео» и «Картинки»; эффекты появления и ухода; карта времени проекта. |

## Скорость и дистанция

| Индикатор | Источник | Что показывает |
|---|---|---|
| [SpeedometerIndicator](RU-SpeedometerIndicator) | дистанция | Круглый спидометр со стрелкой, хвостом и числом. Шкалы 40 / 80 / 160 / 320 км/ч, SVG-графика с настраиваемыми цветами. |
| [DistanceTextIndicator](RU-DistanceTextIndicator) | дистанция | Пройденная и полная дистанция трека по шаблону текста в выбранных единицах. |
| [SpeedTextIndicator](RU-SpeedTextIndicator) | скорость | Текущая скорость по шаблону текста в выбранных единицах. |

## Уклон и графики

| Индикатор | Источник | Что показывает |
|---|---|---|
| [SlopeChartIndicator](RU-SlopeChartIndicator) | уклон (+ БД плагина) | Профиль высоты по дистанции с заливкой по группам подъёмов, спусков и равнин и маркером позиции. |
| [SpeedChartIndicator](RU-SpeedChartIndicator) | дистанция | График скорости в окне вокруг текущей позиции: заливка с переходом цвета по уровню скорости, линия средней скорости. |
| [SlopeTextIndicator](RU-SlopeTextIndicator) | уклон (+ БД плагина) | Тип уклона, процент, длина и перепад высоты группы, накопленные подъём и спуск по шаблону текста. |
| [SlopeSpeedIndicator](RU-SlopeSpeedIndicator) | уклон + дистанция | Две строки: уклон с процентом и цветом по типу, под ним скорость. |

## Датчики

| Индикатор | Источник | Что показывает |
|---|---|---|
| [TemperatureTextIndicator](RU-TemperatureTextIndicator) | температура | Текущая температура в выбранной шкале по шаблону текста. |
| [HeartTextIndicator](RU-HeartTextIndicator) | пульс | Текущий пульс по шаблону текста. |
| [PowerTextIndicator](RU-PowerTextIndicator) | мощность | Текущая мощность по шаблону текста. |
| [BalanceTextIndicator](RU-BalanceTextIndicator) | баланс мощности | Текущая доля мощности левой и правой ноги по шаблону текста. |
| [GearsTextIndicator](RU-GearsTextIndicator) | передачи | Текущая передача — номера, число зубьев и передаточное число — по шаблону текста. |
| [GradeTextIndicator](RU-GradeTextIndicator) | уклон прибора | Уклон, записанный самим прибором, по шаблону текста (в отличие от вычисленного «Уклон Текст»). |
| [GForceIndicator](RU-GForceIndicator) | перегрузка | Круг с точкой текущей перегрузки, следом за последние секунды, необязательной меткой пика, полным значением и его продольной и поперечной составляющими. |
| [GForceTextIndicator](RU-GForceTextIndicator) | перегрузка | Полная перегрузка, продольная и поперечная составляющие со знаком и пик с начала записи по шаблону текста в выбранных единицах (g или м/с²). |
| [AccelerometerTextIndicator](RU-AccelerometerTextIndicator) | акселерометр | Ускорение по трём осям камеры и модуль вектора в выбранных единицах (g или м/с²) по шаблону текста. |
| [GyroscopeTextIndicator](RU-GyroscopeTextIndicator) | гироскоп | Угловая скорость вокруг трёх осей камеры и модуль вектора в °/с по шаблону текста. |
| [OrientationTextIndicator](RU-OrientationTextIndicator) | ориентация | Крен, тангаж и рыскание камеры в градусах по шаблону текста. |
| [AttitudeTextIndicator](RU-AttitudeTextIndicator) | углы ориентации | Рыскание, тангаж и крен корпуса или подвеса дрона в градусах по шаблону текста. |
| [PedalEfficiencyTextIndicator](RU-PedalEfficiencyTextIndicator) | эффективность педалирования | Эффективность усилия и плавность педалирования выбранной ноги по шаблону текста. |
| [PedalSmoothnessTextIndicator](RU-PedalSmoothnessTextIndicator) | плавность педалирования | Общая плавность педалирования по шаблону текста. |
| [PedalDynamicsTextIndicator](RU-PedalDynamicsTextIndicator) | динамика педалирования | Смещение точки давления, фаза мощности и её пик выбранной ноги по шаблону текста. |
| [LapTextIndicator](RU-LapTextIndicator) | круги | Номер текущего круга, общее число кругов и сколько осталось. |
| [CadenceTextIndicator](RU-CadenceTextIndicator) | каденс | Текущий каденс по шаблону текста. |

## Время и текст

| Индикатор | Источник | Что показывает |
|---|---|---|
| [TimeTextIndicator](RU-TimeTextIndicator) | опорный источник (необязательно) | Текущее время в выбранном поясе и формате, прошедшее и оставшееся время — от опорного источника или от периода проекта. |
| [SubtitlesIndicator](RU-SubtitlesIndicator) | субтитры | Текущая реплика субтитров: целиком, по словам, по символам или караоке; подсветка и подложка. |
| [TextIndicator](RU-TextIndicator) | — | Произвольная статичная надпись. |
| [FileExtensionIndicator](RU-FileExtensionIndicator) | файл-источник | Расширение файла крупно на весь слой — запасное превью для файлов неизвестного типа. |

## Геолокация

| Индикатор | Источник | Что показывает |
|---|---|---|
| [LatLonTextIndicator](RU-LatLonTextIndicator) | геолокация | Широта и долгота: десятичные со знаком, с N/S/E/W или градусы-минуты-секунды. |
| [GeoMapIndicator](RU-GeoMapIndicator) | геолокация + тайлы OSM | Карта вокруг текущей позиции или по всему треку, с 3D-наклоном и поворотом; поверх — фигуры: трек, маркер позиции, границы и надписи населённых пунктов. |
| [CompassIndicator](RU-CompassIndicator) | геолокация | Роза компаса, повёрнутая по направлению движения (по GPS, не по магнитному северу). |

## Фигуры

| Индикатор | Источник | Что показывает |
|---|---|---|
| [RectangleIndicator](RU-RectangleIndicator) | — | Прямоугольник с заливкой и рамкой со скруглением — например, подложка под текст. |
| [EllipseIndicator](RU-EllipseIndicator) | — | Эллипс, вписанный в слой (на квадратном слое — круг), с заливкой и обводкой. |
| [LineIndicator](RU-LineIndicator) | — | Прямая линия через слой: горизонтальная, вертикальная или одна из двух диагоналей; цвет, толщина, пунктир. |

## Точка входа плагина

| Класс | Что делает |
|---|---|
| [VelitaskPlagin](RU-VelitaskPlagin) | Точка входа `IPlagin`: регистрирует все 38 индикаторов, объявляет свою БД (`getDbVersion()` = 1) и при импорте источника с датчиком уклона строит группы подъёмов, спусков и равнин через `SlopeDetector`. От этих групп зависят «Уклон Текст», «Высота График» и «Уклон и скорость». |

## Вспомогательные классы

Классы из подпакетов `geo/`, `slope/`, `charts/` и классы слайдера и перегрузки. В списке индикаторов приложения их нет, но у каждого есть страница кода — они используются основными индикаторами.

| Класс | Пакет | Что делает |
|---|---|---|
| [GeoFigureContext](RU-GeoFigureContext) | `geo/` | Общий контекст фигур карты: проекция широты и долготы в пиксели через преобразование карты (поворот, наклон). |
| [GeoTrackFigure](RU-GeoTrackFigure) | `geo/` | Трек ломаной линией — целиком или только пройденная часть. |
| [GeoPositionFigure](RU-GeoPositionFigure) | `geo/` | Маркер текущей позиции. |
| [GeoPlaceBoundaryFigure](RU-GeoPlaceBoundaryFigure) | `geo/` | Границы населённых пунктов с подсветкой текущего. |
| [GeoPlaceLabelsFigure](RU-GeoPlaceLabelsFigure) | `geo/` | Надписи населённых пунктов по типам и порогам масштаба. |
| [SlopeDetector](RU-SlopeDetector) | `slope/` | Потоковая разбивка точек уклона на группы по типу. Используется `VelitaskPlagin.onSourceImported`. |
| [SlopeGroup](RU-SlopeGroup) | `slope/` | Накопитель одной группы; строит итоговую строку для БД. |
| [SlopeGroupAtom](RU-SlopeGroupAtom) | `slope/` | Строка таблицы `slope_groups` БД плагина. |
| [MillimetersChart](RU-MillimetersChart) | `charts/` | Пересчёт миллиметров дистанции в пиксели для «Высота График» и «Скорость График». |
| [SliderTimeMode](RU-SliderTimeMode) | слайдер | Режим времени слайдов. |
| [SliderAppearanceIn](RU-SliderAppearanceIn) | слайдер | Эффекты появления. |
| [SliderAppearanceOut](RU-SliderAppearanceOut) | слайдер | Эффекты ухода. |
| [SliderSegmentKind](RU-SliderSegmentKind) | слайдер | Вид отрезка расписания: источник (слайд) или пустой отрезок (пауза). |
| [SliderSegment](RU-SliderSegment) | слайдер | Отрезок расписания. |
| [SliderTimelineMap](RU-SliderTimelineMap) | слайдер | Расписание слайдов и пауз и пересчёт времени. |
| [GForcePause](RU-GForcePause) | перегрузка | Что показывать индикаторам «Перегрузка» и «Перегрузка Текст», когда время кадра попало в паузу записи. |

## Превью источников и обработка при импорте

Плагин отдаёт приложению не только индикаторы. Четыре генератора превью (`previews/`: [VideoPreviewGenerator](RU-VideoPreviewGenerator), [ImagePreviewGenerator](RU-ImagePreviewGenerator), [AudioPreviewGenerator](RU-AudioPreviewGenerator), [GeoPreviewGenerator](RU-GeoPreviewGenerator)) собирают миниатюры источников. Обработку данных сенсоров при импорте — формулы пауз, фильтры, сжатие — и планы импорта (GPX, FIT, TCX, TMG, GoPro, DJI, DJI SRT) перечисляет [BuiltinScenarios](RU-BuiltinScenarios); параметры формул создаёт [FormulaParameters](RU-FormulaParameters). Полный список классов этих пакетов — в оглавлении [Code](RU-Code).
