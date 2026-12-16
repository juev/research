---
title: "Jellyfin и субтитры: когда одна дорожка заставляет сервер перекодировать видео"
date: 2026-12-16T09:47:18+03:00
description: "Когда Android TV сам рисует ASS, почему смена звука может вынудить Jellyfin вжечь PGS и как отличить remux от перекодирования видео по журналу FFmpeg."
showToc: true
tocOpen: true
---

## Аннотация

Представим, что в одном MKV лежат текстовые субтитры ASS и графические PGS. На Android TV при штатных настройках Jellyfin может отдать фильм с PGS без изменений, а ради ASS запустить видеокодер. Если включить экспериментальный рендеринг через libass, каждую из них можно будет выбрать без перекодирования. Но если из-за другого звука серверу придётся перейти с исходного MKV на HLS, вжигать придётся именно PGS. Всё зависит от того, **как плеер может получить субтитры после выбора звука и видео**.[^1][^2][^3]

Данные на **2026-12-16**. Разбираем Jellyfin Server **12.4** и встроенный проигрыватель Jellyfin for Android TV **0.20.2** по исходникам, тестам проектов и документации. Допущения: обычный файл из локальной библиотеки, профиль `AndroidTV-Default`, серверу разрешены remux и перекодирование, видео и основной звук совместимы с устройством, битрейт укладывается в лимит. Для сценариев с HLS отдельно укажем, что изменилось. Это разбор решений программы, не замеры на телевизоре.[^4][^5][^1]

## Введение: фильм тот же, работа сервера другая

В сентябре в списке изменений Server 12.0 появилась поддержка клиентского вывода графических субтитров при remux.[^6][^7] В ноябре Android TV 0.20.0 получил прямое воспроизведение ASS и SSA. У этих изменений разные адресаты. Сервер научился сохранять определённый способ доставки при смене потока, а приложение научилось отрисовывать ещё один тип субтитров. Обновление только одной стороны не включает обе возможности.[^8][^9]

Начнём с вопроса, который можно проверить на конкретном сеансе: **что произошло с видеопотоком?** Процесс FFmpeg на сервере ещё не означает, что кадры пришлось декодировать и собирать заново. В режиме streamcopy FFmpeg копирует пакеты выбранного потока, а соседний поток в той же команде может перекодировать. Поэтому нагрузка на процессор и расширение выходного файла плохо заменяют проверку параметров видео.[^10][^11]

## 1. Что именно показывает Dashboard

> Remux: Changes the container but leaves both audio and video streams untouched.[^12]

В документации Jellyfin режимы воспроизведения названы по работе сервера. При **Direct Play** клиент получает исходный файл. При **Remux** меняется упаковка, звук и видео копируются. При **Direct Stream** перекодируется звук, но сохраняется видео. Наконец, **Transcode** в этой классификации означает перекодирование видео. У первых трёх режимов общий результат: сервер не рисует новые пиксели в кадре.[^12][^10]

В исходниках похожее название означает другое. Внутреннее значение `PlayMethod.Transcode` появляется, когда сервер строит план по профилю транскодирования. В этой ветке он может подготовить HLS и при этом передать FFmpeg параметр `copy` для видео. Ни это значение, ни сам факт выдачи HLS не доказывают, что видеокодер включился.[^3][^11][^13]

У дорожки субтитров есть собственный способ доставки. `Embed` означает, что она находится внутри передаваемого контейнера отдельным потоком. При `External` плеер получает её отдельно, при `Hls` — отдельным потоком HLS. `Drop` означает пропуск. Особняком стоит `Encode`: сервер должен наложить субтитры на само видео. Слово «встроенные» здесь двусмысленно: встроенную в MKV дорожку можно отключить, а в уже отданном кадре убрать нарисованные буквы нельзя.[^14][^15]

Отсюда полезное различие между `IsExternal` и `DeliveryMethod`. Первое поле рассказывает, откуда взялась дорожка, второе — как её предложили этому клиенту. Сервер может извлечь субтитры из MKV и выдать отдельный URL. Возможен и обратный ход: взять файл, лежащий рядом с фильмом, и упаковать его в новый MKV. Оба варианта сохраняют отдельную дорожку, хотя её положение относительно видео поменялось.[^16][^17][^18]

С вжиганием всё иначе. В Server 12.4 метод `CanStreamCopyVideo` отказывает в копировании, если выбран неотрицательный индекс субтитров и способ доставки `Encode`. В программном пути текст проходит через фильтр `subtitles`, для графики готовится слой и выполняется `overlay`. Фильтры работают с декодированными кадрами. Даже если на входе и выходе написано H.264, результат мог пройти через новый цикл сжатия.[^19][^10]

## 2. Что Android TV обещает серверу

Таблица совместимости Jellyfin отмечает и ASS/SSA, и PGSSUB в колонке MKV. Она отвечает на вопрос о контейнере. Для сеанса важнее профиль, который отправил конкретный плеер: сервер сопоставляет с ним контейнер, видеопоток, кандидатов на звук и выбранные субтитры. В Android TV приложение собирает профиль с учётом пользовательских настроек.[^15][^12][^1]

В версии 0.20.2 нужные переключатели находятся на экране «Дополнительные параметры воспроизведения». В таблице указаны исходные значения для нового профиля настроек. Если приложение уже настраивали, проверьте их на самом устройстве.[^20][^21][^2]

| Дорожка | Что заявляет Android TV 0.20.2 | Последствие для совместимого MKV |
|---|---|---|
| SRT / SubRip | `Embed`, `External` | Можно прочитать из файла или загрузить отдельно.[^1][^22] |
| ASS / SSA, настройка выключена | Только `Encode` | Для выбранной дорожки нужен видеокодер. Это исходная настройка.[^1][^2][^19] |
| ASS / SSA, настройка включена | `Embed`, `External`, `Encode` | Плеер может сам рисовать текст из MKV или отдельного файла.[^1][^22] |
| PGS / PGSSUB, настройка включена | `Embed`, `Encode` | Встроенная дорожка совместима с Direct Play. Это исходная настройка.[^1][^2][^3] |
| PGS / PGSSUB, настройка выключена | Только `Encode` | Клиент больше не предлагает читать картинки из контейнера.[^1][^23] |

Наличие `Encode` в списке не означает, что сервер сразу выберет вжигание. В `GetSubtitleProfile` он сначала ищет допустимое встраивание с тем же форматом, затем с преобразованием. Дальше проверяет отдельную доставку без преобразования и с ним. Когда подходящего варианта нет, метод сам возвращает `Encode`. Поэтому даже отсутствие явного `Encode` в строке SRT не гарантирует, что SRT никогда не придётся вжигать.[^3][^16]

### Почему текстовые ASS бывают дороже картинок

У ASS, кроме реплики, есть стиль, положение, эффекты и время появления. В Matroska описание стилей хранится в `CodecPrivate`, а события идут по отдельности. Шрифт может быть вложением контейнера. Для PGS в Matroska используется `S_HDMV/PGS`: это уже графика, а не строка, к которой проигрыватель должен подобрать шрифт.[^24][^25]

Когда включено «Прямое воспроизведение ASS-субтитров», Android TV создаёт `AssHandler` с OpenGL, подключает к ExoPlayer обработку MKV, парсер и рендерер. Для отдельных дорожек плеер читает `DeliveryUrl` и добавляет конфигурацию субтитров. В обоих случаях текст может появиться на экране уже после того, как видео покинуло сервер. Поэтому проверку ASS стоит начинать на телевизоре, прежде чем менять файлы в библиотеке.[^22][^20][^21]

Нельзя рассчитывать и на то, что при выключенной libass сервер автоматически подставит простой текст. В Server 12.4 `SupportsSubtitleConversionTo` отклоняет графические источники и отдельно исключает преобразования из ASS/SSA и в ASS/SSA. Это ограничение конкретного алгоритма согласования. Оно не говорит, что вручную подготовить другую дорожку невозможно. Если достаточно диалогов, отдельная SRT даёт другой вариант доставки, но её не стоит считать эквивалентом размеченной сцены с несколькими надписями.[^26][^1][^24]

### Почему внешний PGS бывает хуже встроенного

Расширение `.sup` есть в списке файлов субтитров Jellyfin. Но у профиля Android TV для PGS нет `External` даже с включённым прямым воспроизведением. При Direct Play сервер не может добавить внешний поток в исходный файл на лету. Если вынести исправную PGS из MKV, оставить рядом в виде распознанной внешней дорожки и выбрать её, можно как раз потерять тот путь, который работал.[^27][^1][^3]

У другого клиента результат может отличаться. В тестах Server 12.4 внешний `pgssub` получает `Embed`, когда запрошен выходной MKV по HTTP и профиль разрешает встраивание. Это **создание нового контейнера**, не Direct Play исходника. У рассматриваемого Android TV профили потоковой обработки видео используют HLS с TS либо, при соответствующей настройке, фрагментированным MP4. Подставлять в этот сценарий результат теста для MKV нельзя.[^16][^18][^1]

## 3. Как смена звука приводит к вжиганию PGS

Возьмём фильм, в котором главное аудио устраивает плеер. С выбранной встроенной PGS сервер находит `Embed`, проигрыватель получает MKV и рисует картинки. Теперь выберем другой звук. Если поток не перекодируется, `switchAudioStream` сначала пытается переключить звук в самом ExoPlayer. При успехе плеер меняет локальный выбор без перезапуска. Интересен другой случай: воспроизведение запускается заново и с выбранным звуком серверу приходится собирать HLS.[^28][^3][^1]

В этой ветке `StreamBuilder` повторно вызывает `GetSubtitleProfile`, теперь с выходным контейнером и протоколом. При `PlayMethod.Transcode` и протоколе HLS функция `CanConsiderEmbedSubtitle` исключает `Embed`. Для PGS в профиле Android TV не остаётся отдельного транспорта. Сервер выбирает `Encode`, и попытка скопировать видео с выбранными субтитрами прекращается. Получается цепочка: **звук потребовал другой упаковки, а субтитры потребовали новых кадров**.[^3][^1][^19]

Для ASS с включённой libass после потери `Embed` остаётся `External`. Однако для встроенной текстовой дорожки в этой ветке сервер проверяет возможность извлечения. В реализации `MediaEncoder.CanExtractSubtitles` ответ даёт настройка `EnableSubtitleExtraction`. При выключенном извлечении внешняя ASS и такая же ASS внутри файла оказываются в разных условиях: первую вынимать из контейнера не нужно.[^3][^29][^1]

Эту разницу можно проверить на более простом примере. В тесте `GetSubtitleProfile_RespectsExtractionSetting` клиент предлагает отдельную SRT. При выключенном извлечении внутренняя SRT в режиме `Transcode` получает `Encode`, внешняя — `External`. Если извлечение разрешить, внутренняя тоже получает `External`. В варианте `DirectPlay` проверка извлечения не закрывает этот путь. Тест касается указанного профиля, а не всех комбинаций SRT и MKV.[^16][^3]

### Что тогда исправил Server 12.0

> Keep embedded PGS and VobSub subtitles external when the client advertises support for rendering them.[^30]

Разработчики разбирали случай с дополнительным звуком и отключённым извлечением. В серверном коде PGS и VobSub теперь исключены из проверки, которая из-за запрета извлечения отбрасывает кандидата на отдельную доставку. **Исключение снимает запрет, но не добавляет клиенту отсутствующий способ доставки.** Для VobSub сервер к тому же отдельно сопоставляет вариант с контейнером MKS.[^31][^3][^16]

В регрессионном тесте `BuildVideoItemWithSecondaryAudioAndExternalGraphicalSubtitleKeepsVideoCopy` исходную дорожку явно делают внутренней: `IsExternal = false`. Взятый за основу профиль Chrome изменяют: в нём оставляют `External` для проверяемого формата. Выбирают второе аудио и выключают извлечение. Тест требует `PlayMethod.Transcode`, причину `SecondaryAudioNotSupported` и доставку `External`. В URL видеопотока он проверяет отсутствие `SubtitleStreamIndex` и `SubtitleMethod`.[^16][^32]

Здесь легко получить два ложных вывода. Во-первых, профиль из теста не описывает неизменённый Chrome и тем более Android TV. Во-вторых, несмотря на название, тест проверяет план и параметры URL. Он не запускает FFmpeg и не сверяет выходные кадры. Он доказывает, что в этой конфигурации субтитры больше не требуют вжигания. Было ли в реальном сеансе копирование, нужно смотреть отдельно.[^16][^13][^11]

## 4. Дискуссионные вопросы и противоречия

**Где включать ASS?** В описании первоначального PR указан раздел для разработчиков. В анонсе релиза названы расширенные параметры воспроизведения. В теге 0.20.2 переключатель действительно находится в `SettingsPlaybackAdvancedScreen`.[^33][^9][^20] Похожая ловушка есть у PGS: описание PR предлагало по умолчанию не объявлять поддержку, но в ходе обсуждения автор изменил значение. В опубликованном коде `pgs_enabled` равен `true`.[^23][^2]

**Стоит ли включать «Вшивать субтитры при перекодировании»?** Разработчики предлагают этот режим при рассинхронизации и предупреждают об утрате клиентской настройки оформления. По умолчанию флаг выключен. В `ShouldEncodeSubtitle` у сервера есть два основания: уже выбран `Encode` либо включён `AlwaysBurnInSubtitleWhenTranscoding` и выходное видео не копируется. Отключение флага убирает второе основание, но не отменяет первое.[^9][^2][^19]

Есть тонкость и в обратную сторону. При включённом флаге Android TV считает, что для `PlayMethod.TRANSCODE` субтитры вжигаются, если они не отброшены. Серверная проверка флага смотрит на выходной видеокодек. Поэтому по одной отметке в настройках или одному `DeliveryMethod` нельзя восстановить всю работу проигрывателя и сервера. Если план и экран расходятся, проверьте команду для этого сеанса.[^28][^19][^32]

**Означает ли Direct Play, что надписи верны?** В каталоге зависимостей Android TV 0.20.2 для Media3 указана версия 1.11.1. В обсуждении AndroidX есть отдельный пример именно для её штатного `PgsParser`: два графических объекта в одном наборе с одним маркером конца. Автор проверки получил одну картинку вместо двух, причём изображение от второго объекта оказалось на позиции первого.[^34][^35][^36]

В коде этого парсера видны один буфер изображения и одна пара координат. По маркеру конца он строит один `Cue` и сбрасывает состояние. Это согласуется с описанным результатом. Речь не о любых двух одновременных репликах и не о доказанном дефекте каждого телевизора. Для проверки конкретного плеера полезнее сцена с двумя надписями в разных местах, чем десять минут с одиночными строками.[^37][^36]

## 5. Как проверить свой сеанс

Для начала запишите версии, устройство, выбранный файл и время сцены. Выберите звук и субтитры явно. Если индекс не передан, сервер берёт дорожку по умолчанию, а при равных оценках нескольких кандидатов может предпочесть вариант с отдельной доставкой. В Android TV 0.20.1 исправили ошибку, из-за которой проигрыватель игнорировал предпочтительную дорожку сервера.[^3][^38] Приложение также умеет помнить язык субтитров между эпизодами. Два последовательных запуска не обязательно начинаются с одинакового выбора.[^9]

Состав исходного файла можно посмотреть, не извлекая дорожки. Эта команда выводит номера, типы и кодеки потоков, а также доступные метки языка и названия. Внешние файлы проверьте отдельно: `ffprobe` здесь получает только один MKV. Номер позиции в меню плеера не стоит принимать за индекс потока: в клиенте есть отдельный пересчёт индексов с учётом внешних дорожек.[^39][^22]

```sh
ffprobe -v error -show_entries stream=index,codec_type,codec_name:stream_tags=language,title -of json film.mkv
```

Дальше сравните четыре запуска на одном и том же месте. Это план проверки, а не результаты воспроизведения. Во всех строках оставьте одинаковыми качество, способ подключения и настройки субтитров.[^3][^12]

| Запуск | Звук | Субтитры | Что выясняем |
|---|---|---|---|
| A | Основной | Выключены | Получает ли клиент исходник вообще? |
| B | Основной | Встроенные PGS | Может ли плеер показать графику прямо из MKV? |
| C | Альтернативный | Выключены | Сохранилось ли копирование видео после смены звука? |
| D | Альтернативный | Те же PGS | Изменилось ли решение о видео относительно C? |

В C и D подтвердите новый запрос `PlaybackInfo` с нужными индексами и проверьте, что в обоих случаях сервер действительно отдаёт HLS. Если ExoPlayer лишь переключил аудио локально, вы не проверили переход на HLS. Если C уже требует видеокодера, приписывать его запуск PGS в D нельзя.[^28][^40][^11]

Если в B картинки работают, в C видео копируется, а в D появляются `Encode` и видеокодер, результат согласуется с потерей `Embed` при переходе на HLS. Для ASS повторите сравнение с переключателем libass в обоих положениях, не меняя одновременно звук.[^3][^1][^19]

Для каждого запуска сопоставьте три свидетельства:

1. **Решение сервера.** В ответе на `POST /Items/{itemId}/PlaybackInfo` с профилем устройства выберите нужный элемент `MediaSources`.[^40] Проверьте `TranscodeReasons` и `DefaultSubtitleStreamIndex`, затем `DeliveryMethod` у элемента `MediaStreams` с соответствующим `Index`.[^17][^32] Не перепутайте выбранную дорожку с остальными. `SubtitleCodecNotSupported` объясняет отказ от прямого пути при проверке профиля, но при повторном выборе способа доставки исходной причиной может остаться звук.[^3][^16]
2. **Состояние задания.** Когда есть `TranscodingInfo`, сопоставьте `IsVideoDirect` и `IsAudioDirect`. Сервер вычисляет их раздельно по выходным кодекам. `true` у видео и `false` у аудио означает, что планируется копировать видео и перекодировать звук. Отсутствие самого объекта не равнозначно двум значениям `false`.[^41][^13]
3. **Команда FFmpeg.** В журнале соответствующего запуска найдите выходное `-codec:v:0 copy` либо имя видеокодера. Смотрите именно выход, а не декодер перед `-i`; если опций несколько, для потока действует последняя подходящая.[^42][^11][^10] При кодировании проверьте, участвует ли выбранная дорожка в фильтре наложения. Не публикуйте URL целиком: в нём может быть ключ доступа.[^19][^32]

## Недостаточность данных

Из профиля нельзя вывести, сколько сеансов выдержит конкретная машина. Декодирование, масштабирование, tone mapping, наложение и кодирование могут ускоряться по-разному. Наличие GPU не означает, что все операции идут на нём. Для оценки запаса производительности нужны измерения с нужным файлом, драйвером и параллельной нагрузкой. В этом обзоре их нет.[^43]

Нет и гарантии визуального совпадения. Системные шрифты сервера используются при вжигании, а клиентский рендеринг выполняется в другой среде. Для ASS проверьте начертание, положение надписей и синхронность после перемотки; для PGS — полноту кадра с несколькими объектами. Верный ответ сервера и верная картинка на экране требуют разных проверок.[^44][^22][^36]

## Заключение

Если цель — обойтись без видеокодера, сначала убедитесь, что фильм идёт без него с нужным звуком и выключенными субтитрами. Для ASS на Android TV 0.20.2 следующим шагом будет проверка libass. Для PGS сначала оставьте дорожку внутри MKV и выясните, не меняется ли доставка на HLS. Выносить все дорожки в отдельные файлы заранее не стоит: у ASS и PGS в этом клиенте разные возможности.[^1][^2][^3]

Критерий успеха простой: сервер копирует видео или отдаёт оригинал, а зритель видит все нужные надписи в нужный момент. Если второе условие не выполняется, вжигание может быть оправдано. Решать это лучше по конкретной сцене и команде FFmpeg, а не по надписи Direct Play.[^12][^10][^36]

## Quality Metrics

| Metric | Value |
|---|---|
| Sources found | 73 |
| Sources read | 51 |
| Sources cited | 44 |
| Единица подсчёта | Кандидаты: URL, отобранные для чтения или найденные в поиске по задачам GitHub. Прочитанные и цитируемые: отдельные документы, обсуждения и файлы исходного кода, не независимые эксперименты. |
| Official/documentation | 38 (включая код, тесты и анонсы проектов) |
| GitHub PR / discussions / issues | 6 |
| Academic sources | 0 |
| Citation coverage | 98% (41/42) |
| Counter-arguments searched | Yes |
| Research rounds | 3: релизы и документация, код и тесты, ограничения рендеринга |
| Проверка на устройстве | Не проводилась |

[^1]: Jellyfin. «deviceProfile.kt». Jellyfin for Android TV v0.20.2, 2026-12-07. https://raw.githubusercontent.com/jellyfin/jellyfin-androidtv/v0.20.2/app/src/main/java/org/jellyfin/androidtv/util/profile/deviceProfile.kt
[^2]: Jellyfin. «UserPreferences.kt». Jellyfin for Android TV v0.20.2, 2026-12-07. https://raw.githubusercontent.com/jellyfin/jellyfin-androidtv/v0.20.2/app/src/main/java/org/jellyfin/androidtv/preference/UserPreferences.kt
[^3]: Jellyfin. «StreamBuilder.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/MediaBrowser.Model/Dlna/StreamBuilder.cs
[^4]: Jellyfin. «Release 12.4». GitHub Releases, 2026-10-26. https://github.com/jellyfin/jellyfin/releases/tag/v12.4
[^5]: Jellyfin. «Release v0.20.2». GitHub Releases, 2026-12-07. https://github.com/jellyfin/jellyfin-androidtv/releases/tag/v0.20.2
[^6]: Jellyfin. «Release 12.0». GitHub Releases, 2026-09-08. https://github.com/jellyfin/jellyfin/releases/tag/v12.0
[^7]: Jellyfin. «Jellyfin 12.0». Jellyfin Blog, 2026-09-07. https://jellyfin.org/posts/jellyfin-release-12.0
[^8]: Jellyfin. «Release v0.20.0». GitHub Releases, 2026-11-10. https://github.com/jellyfin/jellyfin-androidtv/releases/tag/v0.20.0
[^9]: Jellyfin. «Jellyfin for Android TV 0.20». Jellyfin Blog, 2026-11-10. https://jellyfin.org/posts/androidtv-v0.20.0
[^10]: FFmpeg. «ffmpeg Documentation». документация, дата обращения 2026-12-16. https://ffmpeg.org/ffmpeg.html
[^11]: Jellyfin. «DynamicHlsController.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/Jellyfin.Api/Controllers/DynamicHlsController.cs
[^12]: Jellyfin. «Transcoding». документация, дата обращения 2026-12-16. https://jellyfin.org/docs/general/post-install/transcoding
[^13]: Jellyfin. «TranscodeManager.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/MediaBrowser.MediaEncoding/Transcoding/TranscodeManager.cs
[^14]: Jellyfin. «SubtitleDeliveryMethod.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/MediaBrowser.Model/Dlna/SubtitleDeliveryMethod.cs
[^15]: Jellyfin. «Codec Support». документация, дата обращения 2026-12-16. https://jellyfin.org/docs/general/clients/codec-support
[^16]: Jellyfin. «StreamBuilderTests.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/tests/Jellyfin.Model.Tests/Dlna/StreamBuilderTests.cs
[^17]: Jellyfin. «MediaInfoHelper.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/Jellyfin.Api/Helpers/MediaInfoHelper.cs
[^18]: Jellyfin. «Embed external subtitles into MKV when transcoding». GitHub #16448, 2026-03-22. https://github.com/jellyfin/jellyfin/pull/16448
[^19]: Jellyfin. «EncodingHelper.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/MediaBrowser.Controller/MediaEncoding/EncodingHelper.cs
[^20]: Jellyfin. «SettingsPlaybackAdvancedScreen.kt». Jellyfin for Android TV v0.20.2, 2026-12-07. https://raw.githubusercontent.com/jellyfin/jellyfin-androidtv/v0.20.2/app/src/main/java/org/jellyfin/androidtv/ui/settings/screen/playback/SettingsPlaybackAdvancedScreen.kt
[^21]: Jellyfin. «strings.xml». Jellyfin for Android TV v0.20.2, values-ru, 2026-12-07. https://raw.githubusercontent.com/jellyfin/jellyfin-androidtv/v0.20.2/app/src/main/res/values-ru/strings.xml
[^22]: Jellyfin. «VideoManager.java». Jellyfin for Android TV v0.20.2, 2026-12-07. https://raw.githubusercontent.com/jellyfin/jellyfin-androidtv/v0.20.2/app/src/main/java/org/jellyfin/androidtv/ui/playback/VideoManager.java
[^23]: Jellyfin. «Add option to disable PGS direct play». GitHub #4729, 2025-06-17. https://github.com/jellyfin/jellyfin-androidtv/pull/4729
[^24]: Matroska. «Subtitles». документация, дата обращения 2026-12-16. https://www.matroska.org/technical/subtitles.html
[^25]: Matroska. «Codec Mappings». документация, дата обращения 2026-12-16. https://www.matroska.org/technical/codec_specs.html
[^26]: Jellyfin. «MediaStream.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/MediaBrowser.Model/Entities/MediaStream.cs
[^27]: Jellyfin. «NamingOptions.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/Emby.Naming/Common/NamingOptions.cs
[^28]: Jellyfin. «PlaybackController.java». Jellyfin for Android TV v0.20.2, 2026-12-07. https://raw.githubusercontent.com/jellyfin/jellyfin-androidtv/v0.20.2/app/src/main/java/org/jellyfin/androidtv/ui/playback/PlaybackController.java
[^29]: Jellyfin. «MediaEncoder.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/MediaBrowser.MediaEncoding/Encoder/MediaEncoder.cs
[^30]: Jellyfin. «Allow client-rendered graphical subtitles during remux». GitHub #17512, 2026-08-01. https://github.com/jellyfin/jellyfin/pull/17512
[^31]: Jellyfin. «Revert "Replace libpgs with libbitsub and adds support for vobsub rendering"». GitHub #8305, 2026-08-01. https://github.com/jellyfin/jellyfin-web/pull/8305
[^32]: Jellyfin. «StreamInfo.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/MediaBrowser.Model/Dlna/StreamInfo.cs
[^33]: Jellyfin. «Support Advanced SubStation Alpha direct play». GitHub #5121, merge 2026-03-05. https://github.com/jellyfin/jellyfin-androidtv/pull/5121
[^34]: Jellyfin. «libs.versions.toml». Jellyfin for Android TV v0.20.2, 2026-12-07. https://raw.githubusercontent.com/jellyfin/jellyfin-androidtv/v0.20.2/gradle/libs.versions.toml
[^35]: Jellyfin. «build.gradle.kts». Jellyfin for Android TV v0.20.2, 2026-12-07. https://raw.githubusercontent.com/jellyfin/jellyfin-androidtv/v0.20.2/app/build.gradle.kts
[^36]: AndroidX Media. «Multiple simultaneous PGS subtitles». GitHub #2534, комментарий от 2026-10-24. https://github.com/androidx/media/issues/2534
[^37]: AndroidX. «PgsParser.java». Media3 1.11.1, дата обращения 2026-12-16. https://raw.githubusercontent.com/androidx/media/1.11.1/libraries/extractor/src/main/java/androidx/media3/extractor/text/pgs/PgsParser.java
[^38]: Jellyfin. «Release v0.20.1». GitHub Releases, 2026-11-26. https://github.com/jellyfin/jellyfin-androidtv/releases/tag/v0.20.1
[^39]: FFmpeg. «ffprobe Documentation». документация, дата обращения 2026-12-16. https://ffmpeg.org/ffprobe.html
[^40]: Jellyfin. «MediaInfoController.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/Jellyfin.Api/Controllers/MediaInfoController.cs
[^41]: Jellyfin. «TranscodingInfo.cs». Jellyfin Server v12.4, 2026-10-26. https://raw.githubusercontent.com/jellyfin/jellyfin/v12.4/MediaBrowser.Model/Session/TranscodingInfo.cs
[^42]: Jellyfin. «Troubleshooting». документация, дата обращения 2026-12-16. https://jellyfin.org/docs/general/administration/troubleshooting
[^43]: Jellyfin. «Hardware Acceleration». документация, дата обращения 2026-12-16. https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration
[^44]: Jellyfin. «Configuration». документация, дата обращения 2026-12-16. https://jellyfin.org/docs/general/administration/configuration
