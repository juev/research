---
title: "OpenTelemetry GenAI: какие данные о вызове LLM можно отправлять в трассировку"
date: 2026-12-04T09:42:56+03:00
description: "Что измерять без промптов, чем отличаются режимы захвата и где фильтровать данные до внешнего экспорта."
showToc: true
tocOpen: true
---

## Аннотация

Рост задержки и расхода токенов можно расследовать, не сохраняя переписку. Начать стоит с модели, типа операции, времени её выполнения, категории ошибки и счётчиков usage. Текст запроса, частичный ответ и результат инструмента требуют отдельного решения: они могут оказаться не только на span, но и в журнале событий или в объектном хранилище. Collector ограничивает дальнейшую передачу, но не отменяет того, что уже получил.[^3][^4][^6][^18][^30]

Данные на **2026-12-04**. Допущение: Python-приложение вызывает модель, отправляет OTLP в свой OpenTelemetry Collector, а из него — в общий или внешний backend. Срез: GenAI Semantic Conventions **v0.1.0**, Collector Contrib **v0.166.0**, `opentelemetry-instrumentation-genai-openai` **1.3b0** и OpenLLMetry OpenAI **0.63.1**. Смотрим только на копии данных, создаваемые наблюдаемостью: отправка запроса самой модели и политика хранения у её провайдера — другая граница. Это обзор документов и исходников; стенд с реальными запросами не запускался.[^1][^8][^11][^38][^42]

## Введение: какие данные нужны для первого ответа

Представим, что после релиза начало расти время до первого фрагмента ответа. Оператору сперва надо узнать, затронуты ли все модели или одна, успешные вызовы или ошибки, стриминг или весь запрос. Длительность логической операции и разбивка по модели пригодны для такого поиска без аннотирования запроса его текстом. Различить длинный вход и долгую генерацию помогают раздельные счётчики токенов. Но чтобы выяснить, почему конкретная модель выбрала не тот инструмент, этих данных может не хватить. Это уже другая диагностическая задача и отдельное основание собирать содержимое.[^3][^4][^6][^17]

21 ноября вышел первый самостоятельный релиз GenAI Semantic Conventions. Он перечисляет изменения относительно последнего релиза общего репозитория до переноса, `v1.41.0`: в числе прочего изменились инструменты для token usage, представление сложных атрибутов и настройка захвата. `v0.1.0` — удобная точка отсчёта, но не знак стабильности: документ помечен `Development`, а библиотеки не переходят на него автоматически. В отличие от разбора экономики prompt caching, здесь вопрос не в цене префикса, а в том, какие данные об операции допустимо сохранять для диагностики.[^1][^2][^7][^8][^40]

## 1. Длительность и usage — без копии запроса

Для основного контура я бы оставил имя операции, провайдера, проверенные имена запрошенной и фактической модели, длительность, статус и нормализованный `error.type`. Для стриминга полезен `gen_ai.response.time_to_first_chunk`: в v0.1.0 время начинается до аутентификации и первой попытки и заканчивается после получения первого фрагмента целиком, до обработки приложением. В него могут входить повторные попытки и backoff; если ни одного фрагмента нет, атрибут не выставляют. Это число нельзя читать как чистое время работы модели. Для разделения задержек в приложении, SDK и провайдере нужны отдельные точки измерения.[^3][^17]

`gen_ai.usage.input_tokens` и `gen_ai.usage.output_tokens` на span — итоги входа и выхода. Разбивки по кэшу входят во входной итог, а счётчик reasoning относится к выходу. Например, если условный ответ сообщает 1 200 входных токенов и 800 прочитанных из кэша, входной итог остаётся 1 200, а не 2 000. Для оценки счёта нужна отдельная информация о тарифе; если провайдер сообщает billable и consumed отдельно, на inference span конвенция рекомендует billable. Само наличие `usage` не даёт оснований воспроизводить счёт провайдера из одного trace.[^3][^4]

В v0.1.0 для общей суммы предусмотрены счётчики `gen_ai.client.inference.usage.*`. Туда попадают известные положительные значения, в том числе от неуспешных операций, если расход известен. Гистограммы `gen_ai.client.inference.operation.input_tokens` и `gen_ai.client.inference.operation.output_tokens` отвечают на другой вопрос: сколько токенов приходится на операцию. Редакция v0.1.0 рекомендует записывать `0`, если ответа или usage не было. Нулевое наблюдение в такой гистограмме не доказывает нулевой расход. Для дашборда это повод держать отдельно класс ошибки и долю операций, по которым приложение действительно получило usage.[^1][^4]

У старого `gen_ai.client.token.usage` вход и выход различались меткой `gen_ai.token.type`. Если новый SDK пишет в другие инструменты, прежняя панель может показать падение без всякого изменения трафика. Переход стоит проверять по фактически приходящим именам метрик и не складывать старый и новый ряды без разбиения по источникам. То же относится к trace: если gateway и приложение записали usage одного вызова, суммирование всех `gen_ai.usage.*` удвоит эту запись. Спецификация советует метрики вместо суммы по span, а при нескольких наблюдателях — отбор по операции и сервису. Для учёта нужен один выбранный наблюдатель, даже если trace полезно строить с обеих сторон.[^1][^4][^7][^27]

## 2. Что попадает под content capture, а что нет

В v0.1.0 к содержимому относятся `gen_ai.input.messages`, `gen_ai.output.messages` и `gen_ai.system_instructions` (если система передаёт инструкции отдельно; иначе они идут в истории сообщений). Тот же режим регулирует `gen_ai.tool.call.arguments`, `gen_ai.tool.call.result`, текст запроса retrieval, переменные шаблона и записи памяти. Входной prompt здесь только один из источников: документ из поиска может уйти в сообщении модели, а затем повториться в её ответе или в результате инструмента. Фильтр «замаскировать пользовательский ввод» такой путь не закрывает.[^3][^6][^30]

> Capturing model instructions, prompts, completions, retrieval queries, prompt template variables, and memory records is gated by an explicit user opt-in.[^30]

Для инструментирования, которое поддерживает capture, v0.1.0 требует соответствующей настройки. Если это переменная окружения, её имя — `OTEL_INSTRUMENTATION_GENAI_CAPTURE_CONTENT`. Значения: `NO_CONTENT` по умолчанию, `SPAN_ONLY`, `EVENT_ONLY`, `SPAN_AND_EVENT`; неизвестное значение рекомендуется трактовать как `NO_CONTENT`. Но `gen_ai.tool.definitions` явным образом исключён из этого переключателя. Описания инструментов и их схемы всё равно нужно ревизовать: например, шаблон с частным названием или чувствительным значением в примере не становится безобидным от того, что это схема, а не пользовательское сообщение.[^3][^6][^30]

`EVENT_ONLY` не значит «оставить payload в trace, но убрать с основного span». GenAI `gen_ai.client.inference.operation.details` — событие, которому конвенция рекомендует уровень `DEBUG` и которое может храниться независимо от trace. Log record имеет собственное поле `Body`, собственные атрибуты и необязательные `TraceId`/`SpanId` для корреляции. Есть и третий объект, который тоже называют event: событие внутри span. Оно идёт по `traces`, а не по `logs`. При ревизии надо смотреть реальные OTLP-сигналы и места записи, а не только вкладку trace в интерфейсе.[^3][^12][^18][^19][^30]

`NO_CONTENT` не делает оставшиеся поля анонимными. Идентификатор разговора, ответа или инструмента может связывать события; адрес сервера может называть внутренний узел; свободный текст в названии span или ошибке нужно проверять независимо от режима GenAI. Для обычного контура полезнее фиксированные категории ошибок и операций, чем текст провайдерской ошибки. Не переносите payload в `baggage`: он может передаваться стороннему API напрямую в заголовках. W3C Trace Context отдельно запрещает помещать чувствительные данные в `traceparent` и `tracestate`; даже корректный trace ID позволяет связывать запросы.[^3][^17][^20][^21]

## 3. Одинаковая переменная не управляет всеми SDK

В README и исходниках `opentelemetry-instrumentation-genai-openai` **1.3b0** используется `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`, с режимами `span_only`, `event_only`, `span_and_event` и `no_content` по умолчанию. Upload в документации этого выпуска включается через `OTEL_INSTRUMENTATION_GENAI_COMPLETION_HOOK=upload` и `OTEL_INSTRUMENTATION_GENAI_UPLOAD_BASE_PATH`. В ноябрьской конвенции имя hook уже `OTEL_INSTRUMENTATION_GENAI_CONTENT_HOOK`. Копирование примера настройки из новой спецификации в более раннюю сборку не доказывает, что её интерпретируют так, как ожидает оператор.[^8][^30][^38]

В OpenLLMetry **0.63.1** условие `should_send_prompts()` в пакете OpenAI другое: без `TRACELOOP_TRACE_CONTENT` функция подставляет строку `true`. Даже с `TRACELOOP_TRACE_CONTENT=false` она вернёт `true`, если текущий OpenTelemetry context имеет truthy `override_enable_content_tracing`. Это вывод по конкретному условию в коде, не утверждение о поведении всех интеграций Traceloop и не доказательство фактической доставки: нужны вызов, SDK и рабочий экспорт. Перед обновлением список инструментаторов, их версии и способ запуска надо считать частью политики сбора, а не приложением к ней.[^10][^17][^42]

Есть и различие формата. В v0.1.0 для атрибутов с JSON Schema требуется структурированный `AnyValue`, а не JSON-строка на span; переход Python util-genai к этому представлению виден в отдельном PR от 17 ноября. Старые правила разбора строки и новые правила доступа к карте не взаимозаменяемы. Если поле необязательно для производственной диагностики, удаление самого атрибута по ключу проще, чем разбор его внутренней формы. Если поле нужно частично — проверять надо обе формы и поведение при неожиданном типе, а не только удачный пример JSON.[^1][^3][^12][^40]

## 4. Где проходит граница Collector

Рассмотрим маршрут `приложение → свой Collector → backend`. Если файлы и сообщения не нужны на стороне диагностики, не создавайте их копии в телеметрии приложения. Если сырой payload нужен доверенному локальному Collector, этот Collector становится ещё одним обработчиком содержимого: данные уже пересекли границу процесса, пусть backend их и не получит. При размещении Collector у внешнего оператора очистка на нём — уже после передачи оператору. TLS отвечает за канал, а не за то, какие данные имеет право увидеть принимающая сторона.[^15][^17][^30]

В Collector Contrib **v0.166.0** у `redaction` можно задать `allow_all_keys: false` и узкий `allowed_keys`: это удаляет незнакомые ключи из обрабатываемых наборов атрибутов, а не ищет секреты только по известным именам. Просмотрите также `ignored_keys` и `allowed_values`: первое исключает ключи из обработки, второе имеет приоритет при конфликте со значениями для маскировки. Режим `summary: debug` добавляет в аудит имена затронутых полей; если сами имена могут быть чувствительными, стоит ограничиться счётчиками или `summary: silent`.[^11][^28]

Нельзя переносить на эту версию старый отчёт о том, что `redaction` не обходит span events: issue относится к **0.111.0**, а код **v0.166.0** вызывает `processSpanEvents` и обрабатывает атрибуты каждого события. Но даже в новой версии список полей атрибутов не означает «очистить всё». Например, для строкового log `Body` код идёт по ветке обработки значений, а не удаляет его, как неизвестный ключ карты атрибутов. Поэтому для обычного журнала с непредсказуемым `Body` требуется отдельное правило замены или отказ от маршрута; сначала уточните, что приложение или библиотека туда записывает.[^11][^18][^25][^28]

`transform` даёт отдельные контексты `span`, `spanevent`, `log`, `resource` и другие. В **v0.166.0** `error_mode: ignore` по умолчанию продолжает обработку после ошибки statement. Режим хорош для необязательного обогащения, но если это обязательное удаление содержимого, правило могло не сработать, а запись продолжит путь. `error_mode: propagate` возвращает ошибку вверх по pipeline и приводит к отбрасыванию payload на этом пути. Это выбор между потерей партии телеметрии и риском выпустить её неочищенной; `propagate` не защищает от правила, которое синтаксически верно, но смотрит не в то поле.[^12][^15]

Проверяйте порядок в каждом pipeline. Если сырые данные приняты доверенным Collector, очистите их до tail sampling и экспортных очередей там, где это совместимо с необходимыми контекстными процессорами. Tail sampling держит спаны в памяти до решения; `sending_queue` c `file_storage` пишет данные на диск до попытки экспорта. `debug` с `verbosity: detailed` выводит детали записей, так что отдельная диагностическая ветка до очистки может сохранить содержимое в локальном журнале. Результат одного экспортера не говорит ничего о параллельной ветке от того же receiver.[^13][^14][^15][^16]

## 5. Когда для разбора всё-таки нужен payload

Если инженер расследует конкретную ошибку маршрутизации инструментов, разумнее сначала повторить её на синтетическом запросе. Если этого недостаточно, отдельный режим захвата должен определять, кому и на какой срок доступна запись, какой трафик в него допускается и где прекращается сбор. Разделяйте основной экспорт без содержимого и закрытый маршрут диагностики. Для второго можно оставить в trace ссылку `gen_ai.input.messages_ref` или `gen_ai.output.messages_ref`; в URI не стоит вкладывать подписанные параметры доступа. Наличие ссылки по спецификации не доказывает ни успех записи, ни доступность объекта, а имя bucket и идентификатор объекта сами могут раскрывать лишние сведения.[^3][^17][^30]

> Uploading content and emitting external references SHOULD be explicitly enabled independently of the opt-in flags that control recording `gen_ai.system_instructions`, `gen_ai.input.messages`, `gen_ai.output.messages`, and `gen_ai.tool.definitions` directly on telemetry signals.[^30]

Если upload hook поддерживается и явно включён, конвенция рекомендует вызывать его независимо от решения span sampling. Получается два разных утверждения: «этот span не экспортирован» и «копия сообщений не создана». Первое может быть правдой при ложном втором. Аналогично, OpenTelemetry SDK различает `DROP` и `RECORD_ONLY`: во втором случае span записывается, хотя флаг `Sampled` не установлен. Система Hindsight показывает этот принцип с другой стороны: данные записываются локально, а выгружаются при триггере. Это исследование о диагностике редких событий, не измерение приватности LLM-трассировок.[^19][^22][^30]

До боевого включения предложил бы одну приёмку по всем выходам. Возьмите синтетический сценарий с разными контрольными строками в system instructions, пользовательском сообщении, аргументе, результате инструмента и сообщении об ошибке. Проверьте обычное завершение, прерванный stream и недоступный экспорт: отдельно исходящий OTLP приложения, выходы Collector для traces/logs/metrics и диагностический журнал, а при настроенном upload — очередь и хранилище. Тест должен ловить контрольные строки, но также подтверждать, что ожидаемые длительности, категории и счётчики не пропали. Повторите его после смены инструментатора или pipeline; отсутствие строки в одном интерфейсе не заменяет проверку на предыдущих границах.[^3][^14][^15][^16][^17][^30]

## Дискуссионные вопросы и противоречия

**«Включим только при ошибках»** даёт полезную выборку для диагностики, но обычно решение об ошибке известно позже начала операции. Tail sampler ограничивает то, что уйдёт дальше, а не то, что уже пришло в Collector. Retrospective sampling может перенести место ожидания к источнику, как в Hindsight, но и там запись предшествует триггеру. Прежде чем выбирать sampling policy, решите, допустима ли сама буферизация текста. Можно отправлять больше trace без payload и при этом собирать меньше чувствительных данных, чем при выборочной отправке полного текста.[^13][^19][^22][^30]

**«Достаточно заменить имена регуляркой»** — разумный тест на известные форматы, но не обещание анонимности. Исследование TAB на 1 268 англоязычных решениях ЕСПЧ размечает не только прямые идентификаторы, но и признаки, которые раскрывают человека в сочетании с другими сведениями. Работа не даёт оценки частоты утечки в чате, зато объясняет, почему гарантию по свободному тексту нельзя вывести из длины списка регулярных выражений. Хеширование тоже не превращает маленькое известное пространство значений в анонимные данные. Если нельзя выпустить исходный класс данных, лучше исключить поле целиком, а не надеяться на очистку его значения.[^11][^17][^43]

## Недостаточность данных

Не измерены полнота очистки для реальных промптов, поведение остальных языковых SDK и объём копий при сбоях в конкретном развёртывании. Документы и код подсказывают, где проверять OTLP и локальное хранение, но не заменяют проверку развернутой системы. Из того же сравнения нельзя вывести универсальный объём полезных логов или срок хранения: они зависят от того, какие инциденты нужно расследовать и кто может получить доступ к данным.[^13][^16][^17][^30][^43]

## Заключение

Для обычной эксплуатации достаточно начать с разрешённого набора метаданных, метрик длительности и usage, а запросы, ответы и результаты инструментов держать вне основного экспорта. Проверяйте настройку по установленному пакету и фактическим сигналам. На доверенном Collector добавьте второй рубеж до буферов и дальнейшего экспорта; хранение содержимого, если без него не обойтись, включайте и проверяйте независимо от sampling. Правильный критерий — не «поле скрыто в trace», а «у нужного получателя нет копии, которую он не должен был получить».[^3][^4][^8][^12][^16][^17][^30]

## Quality Metrics

| Metric | Value |
|---|---|
| Sources found | 43 |
| Sources read | 32 |
| Sources cited | 28 |
| Academic sources | 2 |
| Official/documentation | 24 |
| Industry reports | 0 |
| News/journalism | 0 |
| Blog/forum | 2 |
| Citation coverage | 100% (29/29) |
| Main text words | 2231 |
| Counter-arguments searched | Yes |
| Research rounds | 3 (первичный поиск, уточнение SDK и версий Collector, проверка форматов и границ) |
| Units | Found — URL отобранных кандидатов; read и cited — документы или файлы с проверенными фрагментами, без повторного счёта копий. Несколько страниц одной спецификации не считаются независимыми подтверждениями. |

[^1]: OpenTelemetry. «Release v0.1.0». GitHub, 21 ноября 2026. <https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0>
[^2]: OpenTelemetry. «Semantic conventions for generative AI systems». v0.1.0. <https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/README.md>
[^3]: OpenTelemetry. «Semantic conventions for generative AI client inference». v0.1.0. <https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/client-inference.md>
[^4]: OpenTelemetry. «Semantic conventions for generative AI inference token metrics». v0.1.0. <https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/gen-ai-token-metrics.md>
[^6]: OpenTelemetry. «Semantic conventions for generative AI tool execution». v0.1.0. <https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/execute-tool.md>
[^7]: OpenTelemetry. «Semantic conventions for generative AI metrics». semantic-conventions v1.41.0. <https://github.com/open-telemetry/semantic-conventions/blob/v1.41.0/docs/gen-ai/gen-ai-metrics.md>
[^8]: OpenTelemetry. «OpenTelemetry OpenAI Instrumentation». README.rst в теге 1.3b0. <https://github.com/open-telemetry/opentelemetry-python-genai/blob/opentelemetry-instrumentation-genai-openai%3D%3D1.3b0/instrumentation/opentelemetry-instrumentation-genai-openai/README.rst>
[^10]: Traceloop. `utils.py`, `should_send_prompts`. OpenLLMetry, тег 0.63.1. <https://github.com/traceloop/openllmetry/blob/0.63.1/packages/opentelemetry-instrumentation-openai/opentelemetry/instrumentation/openai/utils.py>
[^11]: OpenTelemetry. «Redaction Processor». Collector Contrib v0.166.0. <https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/README.md>
[^12]: OpenTelemetry. «Transform Processor». Collector Contrib v0.166.0. <https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md>
[^13]: OpenTelemetry. «Tail Sampling Processor». Collector Contrib v0.166.0. <https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md>
[^14]: OpenTelemetry. «Debug Exporter». Collector v0.166.0. <https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/debugexporter/README.md>
[^15]: OpenTelemetry. «Configuration». Документация Collector, проверено 4 декабря 2026. <https://opentelemetry.io/docs/collector/configuration>
[^16]: OpenTelemetry. «Resiliency». Документация Collector, проверено 4 декабря 2026. <https://opentelemetry.io/docs/collector/resiliency>
[^17]: OpenTelemetry. «Handling sensitive data». Документация, проверено 4 декабря 2026. <https://opentelemetry.io/docs/security/handling-sensitive-data>
[^18]: OpenTelemetry. «Logs Data Model». Спецификация OpenTelemetry 1.63.0. <https://opentelemetry.io/docs/specs/otel/logs/data-model>
[^19]: OpenTelemetry. «Tracing SDK». Спецификация OpenTelemetry, проверено 4 декабря 2026. <https://opentelemetry.io/docs/specs/otel/trace/sdk>
[^20]: OpenTelemetry. «Baggage». Документация, проверено 4 декабря 2026. <https://opentelemetry.io/docs/concepts/signals/baggage>
[^21]: W3C. «Trace Context». W3C Recommendation, 23 ноября 2021. <https://www.w3.org/TR/trace-context>
[^22]: Lei Zhang, Vaastav Anand, Zhiqiang Xie, Ymir Vigfusson, Jonathan Mace. «The Benefit of Hindsight: Tracing Edge-Cases in Distributed Systems». arXiv:2202.05769v2, 26 апреля 2022. <https://arxiv.org/html/2202.05769v2>
[^25]: OpenTelemetry Collector Contrib. «redaction processor does not seem to redact attributes of span event». GitHub issue #36633, 2024. <https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/36633>
[^27]: OpenTelemetry. «Inside the LLM Call: GenAI Observability with OpenTelemetry». Блог проекта, 14 мая 2026. <https://opentelemetry.io/blog/2026/genai-observability>
[^28]: OpenTelemetry. `processor.go`, `processSpanEvents` и `processLogBody`. Collector Contrib v0.166.0. <https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/redactionprocessor/processor.go>
[^30]: OpenTelemetry. «Semantic conventions for generative client AI spans». v0.1.0. <https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/gen-ai-spans.md>
[^38]: OpenTelemetry. `environment_variables.py`. opentelemetry-util-genai из тега OpenAI 1.3b0. <https://github.com/open-telemetry/opentelemetry-python-genai/blob/opentelemetry-instrumentation-genai-openai%3D%3D1.3b0/util/opentelemetry-util-genai/src/opentelemetry/util/genai/environment_variables.py>
[^40]: OpenTelemetry. «Record GenAI content attributes as structured AnyValue instead of JSON strings». GitHub PR #1013, 17 ноября 2026. <https://github.com/open-telemetry/opentelemetry-python-genai/pull/1013>
[^42]: Traceloop. `pyproject.toml` пакета opentelemetry-instrumentation-openai. OpenLLMetry, тег 0.63.1. <https://github.com/traceloop/openllmetry/blob/0.63.1/packages/opentelemetry-instrumentation-openai/pyproject.toml>
[^43]: Ildikó Pilán et al. «The Text Anonymization Benchmark (TAB): A Dedicated Corpus and Evaluation Framework for Text Anonymization». arXiv:2202.00443v2, 1 июля 2022. <https://arxiv.org/html/2202.00443v2>
