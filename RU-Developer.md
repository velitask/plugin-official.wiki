# Velitask Official Plugin — wiki

[English](Developer)

Документация для [`plugin-official`](https://github.com/velitask/plugin-official) — пакета встроенных индикаторов [Velitask](https://velitask.com): видео, звук, изображения, слайдер, спидометр, графики уклона и скорости, индикатор перегрузки, текстовые индикаторы данных (дистанция, скорость, уклон, температура, пульс, мощность, баланс, передачи, педалирование, перегрузка, ускорение, вращение, ориентация, каденс, круги, координаты, время), субтитры, карта, компас и простые фигуры (линия, прямоугольник, эллипс). Полный список из 38 индикаторов — на странице [Indicators](RU-Indicators).

Эта wiki — **техническое описание именно этого плагина**: что у нас сделано, как, какие свойства, как считаются уклон, дистанция и координаты. Это **не туториал** «как написать свой плагин» — для этого читайте wiki SDK: [Введение](https://github.com/velitask/velitask-sdk/wiki/RU-01-introduction) и [Сборка и подключение](https://github.com/velitask/velitask-sdk/wiki/RU-03-build-and-connect).

## Хочу свой плагин

Два пути:

- **С нуля** — самый чистый. Прочитайте [Введение](https://github.com/velitask/velitask-sdk/wiki/RU-01-introduction) в wiki SDK, форкните [`plugin-example`](https://github.com/velitask/plugin-example) как стартовый шаблон, начинайте.
- **Форк нашего плагина** — если хотите расширить или модифицировать существующие индикаторы. Форкайте [`plugin-official`](https://github.com/velitask/plugin-official), правьте, и присылайте pull request — мы рассматриваем и принимаем разумные предложения.

## Сообщество

Чаты, каналы, обсуждения — на [velitask.com](https://velitask.com), раздел community с актуальными ссылками (Telegram и др.).

Баги и фича-реквесты по плагину — [GitHub Issues](https://github.com/velitask/plugin-official/issues).

## Состав плагина

Версия плагина — 1.1.0.

Полный обзор индикаторов — на странице [Indicators](RU-Indicators) (что показывает каждый, к какому датчику привязан). Описания для пользователя — [User](RU-User), JSON-шаблоны для ручной сборки — [User-JSON](RU-User-JSON).

Кроме индикаторов плагин отдаёт приложению:

- **обработку данных сенсоров при импорте** — формулы пауз, фильтры плохих точек, сглаживания и дрейфа, сжатие данных и планы импорта GPX, FIT, TCX, TMG, GoPro, DJI и DJI SRT; всё перечисляет [BuiltinScenarios](RU-BuiltinScenarios), параметры формул создаёт [FormulaParameters](RU-FormulaParameters);
- **генераторы превью источников** — видео, картинка, звук, геоданные: [VideoPreviewGenerator](RU-VideoPreviewGenerator), [ImagePreviewGenerator](RU-ImagePreviewGenerator), [AudioPreviewGenerator](RU-AudioPreviewGenerator), [GeoPreviewGenerator](RU-GeoPreviewGenerator).

Страницы всех этих классов — в оглавлении [Code](RU-Code).

## Ресурсы

Описание файлов в `src/main/resources/` плагина (схема БД плагина, локализация, SVG-графика индикаторов, шаблоны Mixel по умолчанию для типов источников и материалы для ИИ-помощника) — на странице [Resources](RU-Resources).

## Как читать страницы кода

Каждому Java-классу плагина соответствует страница с **полным исходником** и разбором: что хранит каждое поле, какой контракт у каждого метода, как выглядит цикл рисования, какие ловушки. Оглавление — [Code](RU-Code). Production-код в `src/main/java/...` намеренно **чистый** (без JavaDoc и комментариев) — всё описание живёт здесь, в wiki, как «книга о коде».

Эталонная страница — [SpeedometerIndicator](RU-SpeedometerIndicator). На ней видно, какого уровня детализации мы держимся.

Формат сохранения каждого индикатора в проекте и шаблоне — на его JSON-странице `RU-<Индикатор>-JSON` (например, [RU-TemperatureTextIndicator-JSON](RU-TemperatureTextIndicator-JSON)).

## Полезные ссылки

- [README](https://github.com/velitask/plugin-official/blob/main/README_ru.md) — быстрый старт, сборка и установка плагина
- [Wiki SDK](https://github.com/velitask/velitask-sdk/wiki) — концепции и пошаговое руководство по разработке плагинов
- [`plugin-example`](https://github.com/velitask/plugin-example) — минимальный плагин-шаблон для форка
