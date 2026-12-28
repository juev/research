---
title: "MCP после 2026-07-28: server/discover, версия в каждом запросе и цена пробы эры"
date: 2026-12-28T09:34:00+03:00
description: "Как server/discover и UnsupportedProtocolVersionError заменяют handshake, почему HTTP-клиент читает тело 400 и во что обходится проба на stdio."
---

## Аннотация

Ревизия MCP **2026-07-28** убрала `initialize`/`notifications/initialized`: версия протокола теперь объявляется в каждом запросе, а у сервера появился обязательный RPC `server/discover`, который в одном ответе отдаёт список поддерживаемых версий, возможности и имя реализации.[^1][^2][^3][^4] Вызывать его клиент не обязан — достаточно один раз получить `UnsupportedProtocolVersionError` с кодом `-32022` и повторить запрос с версией из `data.supported`.[^4][^9] Отсюда весь практический вопрос статьи: где клиент узнаёт, какую эру протокола говорит сервер, чем он за это платит и что на этой границе остаётся неопределённым.

Данные на **2026-12-28**. Допущения: self-hosted MCP-сервер по Streamable HTTP и несколько локальных stdio-серверов, один хост-приложение с клиентами на официальных SDK. Спецификация зафиксирована на ревизии **2026-07-28** (тег репозитория), поведение SDK — по документации типов `typescript-sdk` **v2.6.0** и `python-sdk` **v2.4.1**.[^14][^17][^29][^30] Это обзор спецификации, схемы, документации SDK и обсуждений в репозитории, а не стендовый замер.

## Введение: три вопроса вместо одного handshake

Раньше один обмен `initialize` отвечал сразу на три вопроса: какую версию протокола мы говорим, что умеет клиент и кто такой сервер.[^2][^10] Ревизия 2026-07-28 развела их по разным местам: версию несёт каждый запрос в `_meta`, возможности клиента объявляются там же в `io.modelcontextprotocol/clientCapabilities`, а имя и версия сервера появились в `_meta` каждого результата.[^2][^7][^9]

[Первый обзор ревизии](../mcp-2026-07-28/) описывал изменения на проводе, [разбор stateless-ядра](../mcp-stateless-stateful-server-boundaries/) — что должно пережить смену реплики.[^1][^3] Здесь вопрос уже: **по какому признаку клиент понимает, что перед ним сервер 2026-07-28, а не 2025-11-25, и что происходит, если признак угадан неверно?** Это единственный вопрос, где у protocol-уровня нет ни одной строки, которая бы решалась на стороне сервера: согласование версии целиком переехало в клиентскую логику с оглядкой на один-единственный код ошибки.[^4][^6]

## 1. Что теперь обязан уметь сервер

`server/discover` — единственный RPC, который спецификация требует от сервера без оговорок: «Servers **MUST** implement it».[^3] Запрос не несёт тела сверх стандартного `_meta` (`protocolVersion`, `clientInfo`, `clientCapabilities`), а ответ содержит `supportedVersions`, `capabilities`, `instructions` и `_meta['io.modelcontextprotocol/serverInfo']`.[^3][^9]

Две детали схемы важнее остального. Первая: `DiscoverResult` наследует `CacheableResult`, то есть сервер обязан отдать `ttlMs` и `cacheScope`, а результат помечен `resultType: "complete"`.[^8][^9] Пример в разделе Discovery задаёт `ttlMs: 3600000` и `cacheScope: "public"` — то есть штатная формулировка спецификации предлагает считать ответ discover общедоступным на час.[^3] Вторая: `serverInfo` объявлен самоописанием. Спецификация говорит прямо: «`serverInfo` is self-reported by the server and is not verified by the protocol… Clients **SHOULD NOT** rely on it for security decisions».[^3][^9]

Вызывать `server/discover` клиент не обязан, и спецификация называет всего два сценария, где он полезен: показать пользователю, что умеет сервер, не дёргая `tools/list`/`prompts/list`/`resources/list`, и послужить пробой на stdio, где нет HTTP-статуса для ветвления.[^3] Третья причина прикладная: хост может решать, нужно ли вообще подключать сервер к контексту модели, опираясь на один его advertisement вместо полного списка инструментов — в документации для разработчиков клиентов это отдельный шаблон «dynamic server management».[^32]

Параллельно существует статический путь — MCP Server Cards. SEP-2575 фиксирует, что оба механизма оставлены намеренно: карточка рассчитана на HTTP (без авторизации, кэшируемая, индексируемая), а `server/discover` даёт единый RPC для HTTP и stdio.[^10] Но статус карточки нестабилен: SEP-2127 «Final» с идентификатором расширения `io.modelcontextprotocol/server-card`,[^28] таблица расширений в документации пишет «Beta», а README репозитория расширения — «Experimental», и это расхождение заведено как открытый issue.[^26][^27] Каталог для доменного поиска при этом живёт в `/.well-known/ai-catalog.json`, а сама карточка рекомендуется по `GET <streamable-http-url>/server-card`.[^27][^28] Для самодела с одним сервером это значит простое: опираться можно только на `server/discover`.

## 2. Версия в каждом запросе и одна ошибка, которая учит клиента

Версия объявляется дважды: в `_meta["io.modelcontextprotocol/protocolVersion"]` и, для Streamable HTTP, в заголовке `MCP-Protocol-Version`. Значения обязаны совпадать; если нет — `400 Bad Request` и JSON-RPC ошибка `-32020` (`HeaderMismatch`).[^4][^5][^7] Запрос без обязательных полей `_meta` (версия и `clientCapabilities`) сервер обязан отклонить с `-32602` (`Invalid params`), тоже с HTTP-статусом `400`.[^7]

Если версия запроса серверу незнакома или известна, но не поддерживается, он отвечает `-32022` и перечисляет поддерживаемое:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": {
      "supported": ["2026-07-28", "2025-11-25"],
      "requested": "1900-01-01"
    }
  }
}
```

По HTTP статус снова `400`, а клиент **SHOULD** выбрать взаимно поддержанную версию из `supported` и повторить запрос либо показать ошибку пользователю.[^4][^9] Существенно, что коды в этой ревизии переехали: вводившиеся в драфте `-32001` и `-32004` стали `-32020` и `-32022`, потому что диапазон `-32020…-32099` объявлен зарезервированным за спецификацией, а `-32000…-32019` — «legacy» для кодов, занятых реализациями до появления политики.[^2][^7] Тот, кто писал миграцию под драфт, получит несовпадение кодов.

Третья ветка — метод, которого сервер не знает: `404 Not Found` и JSON-RPC `-32601` (`Method not found`). Спецификация подчёркивает, что тело этого `404` отличает современный сервер от legacy-сервера HTTP+SSE, который отдаёт `404` просто потому, что у него нет такого эндпоинта.[^5] И четвёртая мелочь: сервер, поддерживающий клиентов до `2025-06-18` (где заголовка `MCP-Protocol-Version` ещё не было), **MAY** трактовать запрос без заголовка как версию `2025-03-26`, а сервер без такой поддержки обязан его отклонить.[^5]

## 3. Один 400 на три случая: почему различителем стало тело ответа

Для клиента, который умеет и `initialize`, и `_meta`-запросы, HTTP-фолбэк превращается в разбор тела. Спецификация говорит: сначала отправить современный запрос, а на `400 Bad Request` — посмотреть тело, потому что современные серверы используют `400` для трёх разных вещей: `UnsupportedProtocolVersionError`, `MissingRequiredClientCapabilityError` (`-32021`) и провала валидации заголовков. Если в теле узнаваемая современная JSON-RPC ошибка — сервер современный, надо повторить с версией из `supported`; если тело пустое или неразборчивое — сервер legacy, надо уходить в `initialize`.[^5][^7]

Это правило не из первого издания: в мае 2026 года pull request #2727 заменил «падать в legacy на любом 400» на разбор тела, потому что один и тот же `400` приходил и на неподдерживаемую версию, и на отсутствующую возможность клиента, и на несовпадение заголовка.[^23] Там же починено имя поля (`supportedVersions` в тексте про фолбэк против `supported` в схеме) и отдельно оговорено, что допущение `2025-03-26` при отсутствии заголовка применимо только к серверам, которые сознательно поддерживают старых клиентов.[^23]

Где правило всё ещё не додумано — тоже проверяемо. Issue #3449 от 22 октября 2026 года описывает запрос, который шлёт клиент `2025-11-25`: `MCP-Protocol-Version` в нём есть, а `Mcp-Method` нет, потому что в той ревизии такого заголовка не существовало. Условия срабатывания у `-32022` («версия не поддерживается») и у `-32020` («нет обязательного заголовка») выполняются одновременно, а порядок проверок спецификация не задаёт.[^18] Автор приводит аргумент за первичность версии: сервер не вправе оценивать соответствие ревизии, которую он не реализует, а только `-32022` даёт клиенту `data.supported` для повторной попытки. В комментариях предложено сформулировать полный порядок (валидность транспорта → наличие и синтаксис заголовка версии → поддержка версии → совпадение заголовка с `_meta` → обязательный набор заголовков этой версии → поля `_meta` запроса), а для пары `400`/`404` при неизвестной версии и неизвестном методе — сначала версия, потом поиск метода.[^18] Issue закрыт 28 декабря 2026 года с ответом, что упорядочивание требует отдельного SEP.[^19]

Практический вывод для тех, кто держит сервер или прокси: статус `400` на неподдерживаемую версию — норма, а различать причины придётся по коду в теле. Если в вашем логе только HTTP-статус, инцидент «клиент перестал подключаться» будет читаться как «плохой запрос» в трёх разных случаях из четырёх.

## 4. Проба на stdio и цена неверно определённой эры

На stdio HTTP-статуса нет, поэтому ветвление ложится на пробу. Клиент, поддерживающий оба поколения, **SHOULD** отправить `server/discover` с предпочитаемой современной версией до любого другого запроса: успешный `DiscoverResult` означает современный сервер; узнаваемая современная ошибка (в первую очередь `-32022`) — тем более современный, и в этом случае падать в `initialize` **нельзя**; любая другая ошибка или отсутствие ответа за разумный таймаут — legacy, тогда выполняется `initialize`.[^6][^24]

Фолбэк **MUST NOT** быть привязан к одному конкретному коду: legacy-серверы на неизвестный запрос до `initialize` отвечают реализационно-определёнными ошибками (часто `-32601` или `-32602`) либо молчат.[^6][^24] Пробовать стоит даже клиенту, который умеет только современную ревизию: часть legacy-серверов не проверяет порядок и обработала бы метод с неоднозначной семантикой (`tools/call`) по старым правилам, а проба даёт детерминированный отказ.[^6] Симметрично, сервер только современной ревизии **SHOULD** назвать поддерживаемые версии в ошибке на `initialize`, потому что у legacy-клиента нет механизма «пойти дальше» — это сообщение может быть единственной диагностикой, которую он покажет пользователю.[^4]

Матрица совместимости в разделе Versioning говорит жёстко: «Modern → Legacy Fails», «Legacy → Modern Fails», а работает всё только в сочетаниях dual-era или совпадающих эр.[^4] Сервер dual-era выбирает семантику по тому, как клиент открывается: запрос с поэлементным `_meta` обслуживается stateless по новой ревизии, `initialize` включает legacy-семантику в пределах процесса stdio или сессии HTTP; оба режима можно держать на одном эндпоинте одновременно.[^4] При этом эра — свойство сервера, а не запроса: клиент **SHOULD** запомнить вывод на время жизни процесса (stdio) или origin (HTTP) и **MAY** сохранить его между перезапусками, перепроверив, если допущение перестало работать.[^4]

Цена пробы на stdio видна в инструментах, а не в спецификации. Отладчик MCP Inspector ставит по умолчанию эру `legacy` и не зондирует вовсе, объясняя это так: «A server/discover probe stalls against silent legacy stdio servers, and it pollutes the recorded transcript you came here to read».[^13] То же предупреждение есть в TypeScript SDK: не делайте `mode: 'auto'` значением по умолчанию для CLI, запускаемого на каждый вызов, потому что молчащий legacy-сервер задержит `connect()` на весь таймаут пробы и добавит лишний процесс сервера на каждое подключение.[^14][^15]

## 5. Что делают SDK: при одной ревизии — противоположные значения по умолчанию

Самое ощутимое расхождение в документации двух официальных SDK: их дефолты противоположны. Python SDK (v2.4.1) по умолчанию использует `mode="auto"` — отправляет один `server/discover` на самой новой версии, а при ошибке падает в `initialize`; `client.protocol_version` показывает, что получилось.[^17] TypeScript SDK (v2.6.0) по умолчанию молчит: «Absent, or `mode: 'legacy'` — the 2025 `initialize` handshake, byte for byte. No probe», а `auto` включается явно.[^14][^15] То есть хост, обновивший SDK и не задавший режим, останется на 2025-11-25 при любом содержимом сервера.[^14][^17]

Остальные различия режимов внутри SDK тоже стоит знать, потому что именно они определяют, что клиент увидит:

- **Явная пинящая привязка не даёт ни трафика, ни идентичности.** В Python `mode="2026-07-28"` не отправляет ничего; `client.server_info` остаётся `None`, а `client.server_capabilities` — пустым по всем возможностям, и код, который по возможностям решает, что предлагать пользователю, ломается молча.[^17] В TypeScript `mode: { pin: '2026-07-28' }` не имеет фолбэка и отклоняет подключение типизированной ошибкой `SdkError(EraNegotiationFailed)`.[^14]
- **Проба на stdio идёт отдельным процессом.** TypeScript-клиент на `StdioClientTransport` поднимает одноразового «sibling»-процесса с теми же параметрами, потому что часть stdio-серверов (на официальном Rust SDK, `rmcp`) выходит на любом запросе до `initialize`; транспорт вызывающего процесса потом спавнится ровно один раз и `server/discover` по его проводу не идёт.[^14][^15]
- **Таймаут пробы трактуется по транспорту.** На stdio молчание — это legacy, на HTTP молчание — это авария, и `connect()` отклоняется с `SdkError(RequestTimeout)` вместо того, чтобы назвать мёртвый сервер legacy.[^14]
- **Статусы авторизации не являются признаком эры.** `401` и `403` на пробу дают типизированную ошибку авторизации, а не legacy-фолбэк: «Auth settles first, era second».[^14][^15]
- **`2xx` без разбираемого ответа — не признак эры.** Тело не JSON под `application/json`, голый `204`, отсутствующий content type дают `EraNegotiationFailed`; пустой SSE-поток или `202` выходят как таймаут пробы.[^14][^15]
- **Одно исключение про браузер:** непрозрачный CORS `TypeError` во время пробы откатывает к legacy, потому что развёрнутые 2025-серверы часто имеют allow-list, написанный до появления заголовков 2026 года.[^14]

Что это означает на практике, показывает issue #3422: квикстарт «Build an MCP server» для 2026-07-28 собирал stdio-сервер через устаревшую точку входа `StdioServerTransport`, и Inspector в режиме `modern` не мог подключиться — «the server did not offer pinned protocol version 2026-07-28 via server/discover (no fallback in pin mode)». Поскольку Inspector по умолчанию legacy, шаг «проверьте в Inspector» из туториала выглядел успешным.[^20]

## 6. Кэш вердикта: TTL, область авторизации и молча устаревший legacy

`server/discover` — кэшируемый результат, а `ttlMs`/`cacheScope` для него задаются так же, как для `tools/list`.[^8][^9] Значения `cacheScope` спецификация определяет жёстче, чем можно ожидать от «подсказки»: `"public"` допускает хранение и выдачу ответа любым посредником в любом контексте авторизации, `"private"` — только в пределах одного контекста, причём другой access token требует другого кэша.[^8] В разделе Security Considerations отдельно сказано, что `"public"`-ответ с аутентифицированного эндпоинта может уйти за пределы исходного контекста, поэтому серверу **MUST NOT** полагаться на `cacheScope` как на контроль доступа.[^8]

Отсюда два риска, которые самодельный оператор создаёт себе сам же. Первый: кэшируя discover на общем шлюзе с `public`, вы отдаёте список версий и возможностей одного арендатора другому — спецификация это разрешает, потому что считает advertisement не пользовательскими данными, а пример в разделе Discovery прямо использует `public`.[^3][^8] Второй: поддержка версий меняется при деплое, а TTL истекает по часам. TypeScript-документация для шлюзов формулирует асимметрию отказа прямо: устаревший `modern`-вердикт падает громко на первом же запросе, а устаревший `legacy`-вердикт работает молча вечно, потому что обновлённый сервер всё ещё отвечает на `initialize` — поэтому датируйте кэш своей меткой и прекращайте его подавать после горизонта, а повторное включение `mode: 'auto'` без `prior` и есть перепроверка.[^16] Там же — правило про область: «Reuse a `DiscoverResult` only across clients that present the same authorization context».[^16]

Ещё одна ловушка лежит в диагностике. Поэлементный `_meta`-конверт присутствует уже в самой пробе, до того как эра установлена, поэтому «увидел конверт» не равно «современная эра согласована»: legacy-фолбэк тоже начинается с одного конвертного запроса.[^15] Классификатор трафика, построенный на наличии `_meta`, пометит legacy-сервер как современный.

## 7. Идентичность, которую нельзя использовать в проверках

`serverInfo` в `_meta` результата и `clientInfo` в `_meta` запроса симметричны и оба не проверяются протоколом: клиент **SHOULD** присылать `clientInfo`, если не настроен обратное, а серверу **SHOULD NOT** использовать его для изменения поведения.[^7][^9] Формально этого достаточно для логов и отладки, и ровно этого не хватило практикам: issue #2842 заведён как регрессия SEP-2575 — «security gap around server identity being completely optional», потому что клиент может ни разу не вызвать `server/discover` и никогда не увидеть, с кем он говорит, а инвентаризация и SBOM тогда не строятся.[^21] В обсуждении мейнтейнер перевёл это в «observability gap» и заметил, что самоописанные имя и версия — не надёжная точка для security-решений, но зато помогают заметить несогласованность заполнения; итогом стал PR #3002, добавивший необязательное поле `io.modelcontextprotocol/serverInfo` в `_meta` каждого результата и сделавший `clientInfo` необязательным в запросах.[^21][^22]

Практический вывод для мониторинга: идентичность сервера можно собирать из `_meta` каждого ответа, но как подсказку. Участники обсуждения отдельно отметили, что подменённый сервер просто повторит ту же пару `(name, version)`, поэтому решение о доверии к идентичности требует привязки к подписи или к дайджесту поверхности инструментов, а не только к строке версии.[^21]

Заодно видно, как рождаются ошибки реализации: в тексте SEP-2575 (тот же тег 2026-07-28) `serverInfo` объявлен полем верхнего уровня `DiscoverResult`, а в опубликованной схеме этого поля нет вообще — там `_meta`-форма и тип `ResultMetaObject`.[^9][^10] Тот, кто пишет сервер по примеру из SEP, добавит поле, которого схема не определяет.

## 8. Что проверить у себя перед обновлением

Список ниже — не чеклист спецификации, а те места, где расхождение между MUST-текстом и поведением SDK даёт наблюдаемую поломку:

- **Режим двух эр или только современная?** Если сервер обслуживает только 2026-07-28, ошибка на `initialize` должна называть поддерживаемые версии — у legacy-клиента это единственная диагностика.[^4] Если сервер dual-era, проверьте, что `_meta`-запросы он действительно обрабатывает stateless, а не через сессию.[^4]
- **Что получает старый клиент.** Запрос `2025-11-25` без `Mcp-Method` формально попадает под два MUST одновременно, и какой из кодов вы отдадите, зависит от вашего порядка проверок, а не от спецификации; сегодня это предмет будущего SEP.[^18][^19]
- **Служебные методы старого транспорта.** Сервер, поддерживающий только эту ревизию, на `GET`/`DELETE` **SHOULD** отвечать `405`, заголовок `Mcp-Session-Id` — игнорировать без создания сессий, `Last-Event-ID` — игнорировать.[^5]
- **Прокси и шлюзы.** Промежуточный слой, принимающий решения по зеркалируемым заголовкам, **SHOULD** проверять, что `MCP-Protocol-Version` указывает на версию, где соответствие заголовка и тела обязательно; для более старой версии или без заголовка запрос лучше отклонить, чем доверять непроверенным значениям.[^5]
- **Кэш discover.** `public` — только если advertisement идентичен для всех вызывающих; иначе `private`, и помните, что сам сервер не вправе считать `cacheScope` защитой.[^8]
- **Клиенты с пином.** Ждите `server_info = None` и пустых возможностей: пин не делает discovery.[^17]

## Дискуссионные вопросы и противоречия

Спецификация 2026-07-28 оставила три места, где текст и поведение расходятся, и одно из них уже признано предметом будущего SEP.

Во-первых, порядок ошибок при неподдерживаемой версии не задан, а его следствия уже воспроизводимы на клиенте `2025-11-25`.[^18][^19] Во-вторых, дефолты двух официальных SDK противоположны: Python пробует `auto`, TypeScript остаётся на `legacy`.[^14][^17] В-третьих, в теге 2026-07-28 документация под этим же путём всё ещё утверждает, что «the **current** protocol version is 2025-11-25», хотя та же страница считает 2026-07-28 актуальной; issue #3169 закрыт 29 июля, а в main строка исправлена — но в релизном теге она осталась.[^11][^12][^25] Схема и текст SEP расходятся в поле `serverInfo`, а статус Server Cards одновременно «Beta» в таблице расширений и «Experimental» в репозитории.[^9][^10][^26][^27]

Отдельно стоит помнить, что версия протокола — не единственная ось согласования. Расширения объявляются в поле `extensions` внутри `clientCapabilities` каждого запроса и в ответе `server/discover`, всегда выключены по умолчанию, а при отсутствии поддержки с одной стороны спецификация требует от поддерживающей стороны либо вернуться к базовому поведению, либо отклонить запрос.[^3][^4][^31] Итого у self-hosted сервера три независимых измерения совместимости: эра, версия в пределах эры и расширения.

## Недостаточность данных

Пробелов здесь больше, чем находок. Не проверялись conformance-тесты и поведение реальных реализаций серверов: утверждение о выходе `rmcp`-серверов на запрос до `initialize` взято из документации TypeScript SDK, а не из воспроизведения.[^14][^15] Нет ни одного замера стоимости пробы (латентность, доля лишних раундов при `auto`), нет данных о том, какая доля публичных MCP-серверов уже отвечает на `server/discover`, и нет статистики по `ttlMs`/`cacheScope`, которые они реально отдают. Ничего не найдено и о том, как существующие MCP-шлюзы кэшируют `DiscoverResult` между арендаторами — спецификация это лишь разрешает.[^8][^16] Наконец, не проверялось, как ведёт себя `server/discover` за аутентификацией в чужих реализациях: спецификация этого не оговаривает, а документация TypeScript SDK описывает `401`/`403` как отдельный класс ошибок.[^14]

## Заключение

Согласование версии в MCP 2026-07-28 устроено как односторонняя инструкция клиенту, а не как переговоры: сервер обязан ответить на `server/discover` и обязан отдавать `-32022` со списком поддерживаемых версий, а всю стратегию — зондировать, угадывать, падать в `initialize`, кэшировать вердикт — несёт клиент.[^3][^4][^6]

Что из этого следует для своего стека. Если сервер современный и dual-era, дорогого решения не требуется: `_meta`-запросы обслуживаются stateless, `initialize` остаётся для старых клиентов, а `server/discover` можно считать дешёвым advertisement с честным `ttlMs`.[^4][^3] Если сервер только современный, придётся принять, что legacy-клиенты не подключатся вовсе, и единственная диагностика для них — текст вашей ошибки на `initialize`.[^4]

Главная же цена новой схемы — не трафик, а число мест, где клиент принимает решение по чужому ответу: тело `400`, таймаут пробы, `2xx` без JSON, код ошибки, кэшированный вердикт. Различия в дефолтах SDK и недописанный порядок ошибок означают, что одна и та же пара «клиент-сервер» может вести себя по-разному в зависимости от того, на каком SDK написан хост.[^14][^17][^18] Первое, что имеет смысл измерить у себя, — не латентность, а сколько разного поведения вы получаете на одном и том же сервере от разных клиентов.

## Quality Metrics

| Metric | Value |
|--------|-------|
| Sources found | 46 |
| Sources read | 32 |
| Sources cited | 32 |
| Official specification and schema files (tag 2026-07-28) | 9 |
| Official SDK documentation and releases (pinned tags) | 7 |
| GitHub issues, pull requests and comments | 9 |
| Documentation, SEP texts and extension repository | 7 |
| Academic sources | 0 |
| Independent benchmarks | 0 |
| Citation coverage | 96% |
| Counter-arguments searched | Yes |
| Research rounds | 3 |
| Units | Found: candidate URLs seen in search and reference trails; read and cited: distinct documents, relevant sections only; raw tag copies count once |

[^1]: Model Context Protocol. "2026-07-28." GitHub Releases, 28 July 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/releases/tag/2026-07-28
[^2]: Model Context Protocol. "Key Changes." Specification 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/changelog.md
[^3]: Model Context Protocol. "Discovery." Specification 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/server/discover.md
[^4]: Model Context Protocol. "Versioning and Compatibility." Specification 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning.md
[^5]: Model Context Protocol. "Streamable HTTP." Specification 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http.md
[^6]: Model Context Protocol. "stdio." Specification 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio.md
[^7]: Model Context Protocol. "Base Protocol." Specification 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/basic/index.md
[^8]: Model Context Protocol. "Caching." Specification 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching.md
[^9]: Model Context Protocol. "schema.ts." schema/2026-07-28/schema.ts at tag 2026-07-28. https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/schema/2026-07-28/schema.ts
[^10]: Model Context Protocol. "SEP-2575: Make MCP Stateless." seps/2575-stateless-mcp.md at tag 2026-07-28. https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/seps/2575-stateless-mcp.md
[^11]: Model Context Protocol. "Versioning." Docs for 2026-07-28. https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning.md
[^12]: Model Context Protocol. "learn/versioning.mdx." docs/docs/2026-07-28 at tag 2026-07-28. https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/docs/2026-07-28/learn/versioning.mdx
[^13]: Model Context Protocol. "Protocol eras." MCP Inspector documentation, 2026-07-28. https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/protocol-eras.md
[^14]: Model Context Protocol. "Protocol versions." TypeScript SDK v2 documentation, tag v2.6.0. https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/v2.6.0/docs/protocol-versions.md
[^15]: Model Context Protocol. "Support the 2026-07-28 protocol revision." TypeScript SDK v2 migration guide, tag v2.6.0. https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/v2.6.0/docs/migration/support-2026-07-28.md
[^16]: Model Context Protocol. "Gateways and worker fleets." TypeScript SDK v2 documentation, tag v2.6.0. https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/v2.6.0/docs/advanced/gateway.md
[^17]: Model Context Protocol. "Protocol versions." Python SDK documentation, tag v2.4.1. https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/v2.4.1/docs/protocol-versions.md
[^18]: ChristianPresley. "Streamable HTTP: no precedence between UnsupportedProtocolVersionError (-32022) and HeaderMismatch (-32020) when an unsupported version arrives without the modern headers." Issue #3449, modelcontextprotocol/modelcontextprotocol, 22 October 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3449
[^19]: localden. Comment on issue #3449, 28 December 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3449#issuecomment-8139612017
[^20]: ANcpLua. "The 2026-07-28 TypeScript quickstart builds a server that 2026-07-28 clients cannot connect to." Issue #3422, modelcontextprotocol/modelcontextprotocol, 8 October 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3422
[^21]: Angelomirabella. "SEP-2575 Regression: security gap around server identity being completely optional." Issue #2842, modelcontextprotocol/modelcontextprotocol, 2 June 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/issues/2842
[^22]: Model Context Protocol. "feat(schema): add optional serverInfo response metadata and make clientInfo optional." Pull request #3002, merged 16 July 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3002
[^23]: pja-ant. "Disambiguate HTTP backward-compat fallbacks: inspect 400/404 body before falling back." Pull request #2727, merged 15 May 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2727
[^24]: kurtisvg. "docs(SEP-2575): consolidate back-compat rule and broaden stdio fallback." Pull request #2776, modelcontextprotocol/modelcontextprotocol, 22 May 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2776
[^25]: dhruvbhavsar0612. "docs: versioning.mdx still lists 2025-11-25 as 'current' under the 2026-07-28 docs path." Issue #3169, modelcontextprotocol/modelcontextprotocol, 29 July 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3169
[^26]: Model Context Protocol. "docs: Server Cards listed as 'Beta' in the extensions overview but 'Experimental' in the extension repo." Issue #3555, modelcontextprotocol/modelcontextprotocol. https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3555
[^27]: Model Context Protocol. "MCP Server Cards (Experimental Extension)." README, ext-server-card. https://github.com/modelcontextprotocol/ext-server-card/blob/main/README.md
[^28]: Model Context Protocol. "SEP-2127: MCP Server Cards - HTTP Server Discovery." Pull request #2127, merged 6 October 2026. https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2127
[^29]: Model Context Protocol. "v2.4.1 - Bounded JSON decoding, elicitation lists, and Rich logging." Python SDK releases, 21 December 2026. https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.1
[^30]: Model Context Protocol. "2.6.0." TypeScript SDK releases, 17 December 2026. https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.6.0
[^31]: Model Context Protocol. "Extensions Overview." https://modelcontextprotocol.io/extensions/overview
[^32]: Model Context Protocol. "Client best practices." Docs for 2026-07-28. https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices.md
