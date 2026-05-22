# Velitask Official Plugin — wiki

[English](Developer)

Документация для [`plugin-official`](https://github.com/velitask/plugin-official) — пакета встроенных индикаторов [Velitask](https://velitask.com): спидометр, текстовая дистанция, текст температуры, slope-chart, slope-text, slope-speed, geo-карта, video-overlay, текст времени, компас, простые фигуры (линия, прямоугольник, эллипс).

Эта wiki — **техническое описание именно этого плагина**: что у нас сделано, как, какие свойства, как считаются slope / distance / geo. Это **не туториал** «как написать свой плагин» — для этого читайте [SDK Quick Start](https://github.com/velitask/velitask-sdk/wiki/Quick-Start) и [Plugin Architecture](https://github.com/velitask/velitask-sdk/wiki/Plugin-Architecture).

## Хочу свой плагин

Два пути:

- **С нуля** — самый чистый. Прочитайте [SDK Quick Start](https://github.com/velitask/velitask-sdk/wiki/Quick-Start), форкните [`plugin-example`](https://github.com/velitask/plugin-example) как стартовый шаблон, начинайте.
- **Форк нашего плагина** — если хотите расширить или модифицировать существующие индикаторы. Форкайте [`plugin-official`](https://github.com/velitask/plugin-official), правьте, и присылайте pull request — мы рассматриваем и принимаем разумные предложения.

## Сообщество

Чаты, каналы, обсуждения — на [velitask.com](https://velitask.com), раздел community с актуальными ссылками (Telegram и др.).

Баги и фича-реквесты по плагину — [GitHub Issues](https://github.com/velitask/plugin-official/issues).

## Состав плагина

Полный обзор индикаторов — на странице [Indicators](RU-Indicators) (что показывает каждый, к какому сенсору привязан).

## Ресурсы

Описание файлов в `src/main/resources/` плагина (SQL миграции БД плагина, локализация, SVG-графика индикаторов, дефолтные Mixel-шаблоны для source-типов) — на странице [Resources](RU-Resources).

## Как читать Code/

Каждому Java-классу плагина соответствует страница в [`Code/`](RU-Code) с **полным исходником** и подробным разбором: что хранит каждое поле, какой контракт у каждого метода, как выглядит render-цикл, какие ловушки. Production-код в `src/main/java/...` намеренно **чистый** (без JavaDoc и комментариев) — всё описание живёт здесь, в wiki, как «книга о коде».

Эталонная страница — [DistanceTextIndicator](RU-DistanceTextIndicator). На ней видно, какого уровня детализации мы держимся.

## Полезные ссылки

- [README](https://github.com/velitask/plugin-official/blob/main/README) — quick start, build, install плагина
- [SDK wiki](https://github.com/velitask/velitask-sdk/wiki) — концепции и Quick Start для разработки плагинов
- [SDK JavaDoc](https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/latest/javadoc/) — точный контракт API
- [`plugin-example`](https://github.com/velitask/plugin-example) — минимальный плагин-шаблон для форка





