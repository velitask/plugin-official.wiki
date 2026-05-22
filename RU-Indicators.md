# Индикаторы

[English](Indicators)

Обзор всех индикаторов плагина plugin-official. Каждый имеет свою страницу в [`Code/`](RU-Code) с полным исходником и подробным разбором.

## Тексты

| Индикатор | Источник | Что показывает |
|---|---|---|
| [TimeTextIndicator](RU-TimeTextIndicator) | — | Текущее время плеера, прошедшее с начала проекта, оставшееся до конца. Настраиваемый формат через `DateTimeFormatter`-pattern, выбор timezone. |
| [DistanceTextIndicator](RU-DistanceTextIndicator) | distance | Текущая пройденная дистанция и полная дистанция трека. Шаблон с переменными `currNum / currUnit / fullNum / fullUnit`. |
| [SlopeTextIndicator](RU-SlopeTextIndicator) | slope (+ БД плагина) | Текущий тип уклона (подъём/спуск/равнина), процент уклона, длина сегмента, накопленные подъём/спуск трека. 14 переменных в шаблоне, скины `short` / `detailed`. |
| [TemperatureTextIndicator](RU-TemperatureTextIndicator) | temperature | Текущая температура из temperature-сенсора. Шаблон с переменными `currNum / currUnit / celsius`, выбор Celsius/Fahrenheit/Kelvin через единицы измерения. |

## Скорость

| Индикатор | Источник | Что показывает |
|---|---|---|
| [SpeedometerIndicator](RU-SpeedometerIndicator) | distance | Классический круглый спидометр со стрелкой и числовым значением. Шкалы 40 / 80 / 160 / 320 km/h. SVG-графика с настраиваемыми цветами. |
| [SlopeSpeedIndicator](RU-SlopeSpeedIndicator) | slope + distance | Двухстрочный: сверху уклон со стрелкой и процентом, снизу скорость. Цвет уклона зависит от типа (подъём/спуск/равнина). |

## Графики

| Индикатор | Источник | Что показывает |
|---|---|---|
| [SpeedChartIndicator](RU-SpeedChartIndicator) | distance | График скорости вдоль дистанции — окно вокруг текущей позиции, заливка с цветовой интерполяцией (зелёный→красный по уровню скорости), пунктир средней, маркер «вы здесь». |
| [SlopeChartIndicator](RU-SlopeChartIndicator) | slope (+ БД плагина) | Профиль высоты по дистанции с цветной заливкой по типу slope-групп (подъёмы — красноватые, спуски — зеленоватые). |

## Геолокация

| Индикатор | Источник | Что показывает |
|---|---|---|
| [GeoMapIndicator](RU-GeoMapIndicator) | geo + OSM-тайлы | OSM-карта с автозумом по треку или ручным zoom; поддерживает прозрачность тайлов и скрытие фона. На карте отрисовываются figures: `GeoTrackFigure` (трек) и `GeoPositionFigure` (точка позиции). |
| [CompassIndicator](RU-CompassIndicator) | geo | Компас, поворачивающийся по bearing трека (направление движения, не магнитный север). SVG с настраиваемыми цветами. |

## Видео

| Индикатор | Источник | Что показывает |
|---|---|---|
| [VideoIndicator](RU-VideoIndicator) | video | Окно видеокадра выбранного источника на текущий момент времени. Настраиваемая рамка и скруглённые углы. Полезен для «картинка-в-картинке». |

## Декор / фигуры

| Индикатор | Источник | Что показывает |
|---|---|---|
| [LineIndicator](RU-LineIndicator) | — | Декоративная линия через слой: горизонтальная, вертикальная, диагональная (двух типов). Цвет, толщина, dash-pattern. |
| [RectangleIndicator](RU-RectangleIndicator) | — | Прямоугольник с заливкой и опциональной рамкой; поддерживает скруглённые углы. Чаще как «задник» для текстов. |
| [EllipseIndicator](RU-EllipseIndicator) | — | Овал, вписанный в прямоугольный слой. На квадратном слое — круг. Заливка + рамка. |

## Точка входа плагина

| Класс | Что делает |
|---|---|
| [VelitaskPlagin](RU-VelitaskPlagin) | Точка входа `IPlagin`: регистрирует все 12 индикаторов, объявляет `getDbVersion()` = 1 (своя SQLite-БД для slope-аналитики), при импорте source со slope-сенсором вычисляет slope-группы (подъёмы/спуски/равнины) через `SlopeDetector` и сохраняет в свои таблицы `slope_groups` + `slope_atom_groups`. От этих групп зависят `SlopeText`, `SlopeChart`, `SlopeSpeed`. |

## Internal helpers

Вспомогательные классы из подпакетов `charts/`, `slope/`, `geo/`. Не показываются в picker'е индикаторов, но имеют свои страницы в `Code/`, потому что используются в render-логике основных индикаторов.

| Класс | Использует | Что делает |
|---|---|---|
| [MillimetersChart](RU-MillimetersChart) | `charts/` | Конвертер мм↔пиксели для chart-индикаторов (используется `SpeedChart`, `SlopeChart`). |
| [SlopeDetector](RU-SlopeDetector) | `slope/` | Streaming-агрегатор slope-атомов в группы по типу уклона. Используется `VelitaskPlagin.onSourceImported`. |
| [SlopeGroup](RU-SlopeGroup) | `slope/` | Mutable-аккумулятор одной slope-группы; умеет построить сводный `SlopeGroupAtom` для INSERT в БД. |
| [SlopeGroupAtom](RU-SlopeGroupAtom) | `slope/` | DTO строки таблицы `slope_groups`. Маппится по reflection из `PluginDatabase`. |
| [GeoFigureContext](RU-GeoFigureContext) | `geo/` | Базовый figure-context для всех geo-фигур; даёт `toScreenX/Y` для проекции lat/lon в пиксели. |
| [GeoPositionFigure](RU-GeoPositionFigure) | `geo/` | Маркер «вы здесь» поверх `GeoMapIndicator`. |
| [GeoTrackFigure](RU-GeoTrackFigure) | `geo/` | Полный трек как ломаная линия поверх `GeoMapIndicator`. |

## Что внутри Code/

В папке `Code/` лежат подробные страницы по каждому Java-классу плагина:
- **Полный исходник** с inline `/* */` комментариями, объясняющими каждое поле и метод.
- **Назначение** — что класс делает и для кого.
- **Как работает** — три коротких параграфа: какие данные берёт → какие настройки учитывает → как рисует.
- **Особенности и ограничения** — не-очевидные ловушки, которые из кода не видно.

Production-исходник в `src/main/java/...` намеренно **чистый** (без JavaDoc и комментариев) — всё описание живёт здесь, в wiki.





