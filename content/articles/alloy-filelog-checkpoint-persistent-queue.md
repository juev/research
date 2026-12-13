---
title: "Alloy: offsets чтения, persistent queue и цена «гарантии доставки»"
date: 2026-12-13T09:28:00+03:00
description: "Три независимых состояния доставки логов в Grafana Alloy: позиция чтения файла, очередь отправки и подтверждение приёмника — что из этого переживает SIGKILL, а что только graceful shutdown."
showToc: true
tocOpen: true
---

## Аннотация

Фраза «у нас включён persistent queue, значит логи не теряются» смешивает три независимых состояния: насколько далеко дочитан файл, что лежит в очереди на отправку и что подтвердил приёмник. В Grafana Alloy эти состояния обслуживаются разными механизмами с разными окнами потерь, и ни один из них не даёт сквозной гарантии: receiver сохраняет offset, но не отвечает за доставку, а очередь сохраняет батчи, но не отвечает за их попадание в файл при выключенном fsync[^14][^18][^19].

Ниже разобрано, как устроены позиции чтения в Loki-пути и checkpoint в otelcol-пути, что реально переживает `SIGKILL`, а что — только graceful shutdown, почему `fsync = false` по умолчанию меняет свойства persistent queue и как ротация файлов теряет данные ещё до того, как их прочитает коллектор. Данные на **2026-12-13**. Версия под наблюдением — **Grafana Alloy v1.22.1** (публикация 10 декабря 2026), которая несёт OpenTelemetry Collector Contrib **v0.164.1** и `exporterhelper` **v0.164.0**[^1][^2][^26]. Допущение автономного обзора: один self-hosted Alloy под systemd, приложение пишет логи в файлы, приёмник — Loki или OTLP-совместимый backend. Это обзор документации, release notes и исходников тегов; собственных прогонов, замеров throughput и испытаний отказа не выполнялось.

## Введение: три разных «сохранено»

**Актуальность.** В ноябре 2026 года изменилась именно эта область: v1.22.0 содержит два исправления в `loki.source.file` — «Always update position» и «Read recreated files when the inode is reused», — а v1.22.1 добавил освобождение буфера при длинных строках[^2][^1]. Параллельно открыт запрос на перевод `otelcol.storage.file` из public preview в generally available: без этого компонента persistent queue нельзя включить на дефолтном уровне стабильности[^9].

**Цель** — разложить путь одного лога на состояния и показать для каждого, какой отказ он переживает, а какой нет. Практический вопрос, на который статья отвечает: какие настройки нужно поменять, чтобы заявленное окно потери данных было выполнено, и что при этом придётся принять как компромисс.

**Границы.** За рамками остаются Promtail и legacy positions, кворумная запись Loki (distributor/ingester), сам протокол OTLP и поведение конкретных SaaS-приёмников. Сравнение с vector и Fluent Bit не проводится: это отдельная задача с другими механизмами буферизации.

## 1. Два конвейера в одном бинарнике

Alloy содержит два независимых пути приёма логов. Нативный путь — `loki.source.file`, который читает файлы и передаёт записи компонентам `loki.*`, прежде всего `loki.write`[^3][^6]. Второй путь — `otelcol.receiver.filelog`, обёртка над upstream-`filelog` receiver из Collector Contrib, которая отдаёт данные в `otelcol.*` и дальше в `otelcol.exporter.*`[^4].

Разница не косметическая. У Loki-пути собственная реализация позиций и собственный fan-out на несколько endpoint'ов; у otelcol-пути — stanza-`fileconsumer` с fingerprint'ами и checkpoint'ами, storage-расширение и `exporterhelper` с очередью и retry[^12][^16][^18]. Один и тот же администратор может держать в одном конфиге оба пути и получать разные свойства доставки.

| Свойство | `loki.source.file` → `loki.write` | `otelcol.receiver.filelog` → `otelcol.exporter.*` |
|---|---|---|
| Ключ позиции | путь + строка меток | fingerprint (первые N байт) |
| Хранилище позиции | YAML-файл в data path компонента | storage-расширение, по умолчанию память |
| Периодичность записи | каждые 10 секунд и на остановке | зависит от storage; bbolt-транзакции |
| Очередь отправки | in-memory shards, WAL экспериментальный | in-memory или persistent queue |
| Позиция обновляется | после успешного flush в batcher | при выдаче записи в пайплайн |

Такое разделение объясняет, почему одинаковые на вид настройки дают разный результат: «позиция» в двух путях означает разные моменты времени относительно доставки[^13][^16].

## 2. Позиции в Loki-пути: файл на диске и десятисекундное окно

`loki.source.file` хранит offsets в файле позиций внутри data path компонента, который лежит в каталоге `--storage.path`[^3]. Позиции держатся в памяти и сбрасываются на диск периодически и при остановке: в исходнике периода синхронизации задан константой `syncPeriod = 10 * time.Second`, а запись выполняется атомарной заменой файла[^12].

> Positions are kept in memory and written to the file periodically and on Stop.[^12]

Отсюда первое окно потерь, и оно безопасное: при `SIGKILL` теряются последние до 10 секунд смещений, и после рестарта tailer перечитает эти строки. Дубликаты, а не пропуски — при условии, что файл ещё существует и не был переименован в другой путь вне списка целей. Если файл убрать из `targets`, запись позиции удаляется, а при добавлении обратно чтение начинается с начала файла[^3]. Периодическая очистка тоже удаляет записи для путей, которых больше нет на диске[^12].

Обратная ситуация — повреждённая или несовместимая запись. Аргумент `on_positions_file_error` по умолчанию равен `restart_from_beginning`, то есть файл читается целиком заново и логи дублируются; `restart_from_end` уменьшает дубликаты, но может пропустить данные, а `skip` вообще исключает файл из сбора[^3]. Дефолт выбран в пользу полноты, а не в пользу отсутствия дубликатов, и это стоит помнить при первом запуске на большом архиве.

Отдельный класс ошибок — идентификация файла по inode. На ext4 удалённый и созданный заново по тому же пути файл может получить тот же inode, после чего `os.SameFile` считает, что ничего не изменилось, tailer перестаёт читать и теряет новые строки. Исправление #7538, вошедшее в v1.22.0, трактует такой файл как новый, если размер меньше уже прочитанного смещения или изменился mtime, и читает его с начала — с возможными дубликатами префикса[^11].

> A deleted log file created again at the same path can get the old inode on ext4. os.SameFile then treats it as unchanged, so loki.source.file stops tailing and drops the new lines.[^11]

Второе исправление той же версии, #7641, меняет момент записи позиции: она обновляется после успешной передачи, а метрики — не чаще раза в 10 секунд или на EOF[^10]. Формулировка «после успешной передачи» звучит как подтверждение доставки, но в коде граница проходит по `batcher.Flush`: при ошибке записи логи логируются как потерянные, а `deliveredOffset` всё равно сдвигается вперёд и сохраняется[^13].

> Entries that fail to be delivered are dropped… read again on the next run.[^13]

То есть в Loki-пути позиция означает «прочитано и передано в `loki.write`», а не «принято Loki». Что произойдёт дальше, решает очередь `loki.write`: по умолчанию это in-memory шарды с `capacity` 10 MiB на шард, `batch_size` 1 MiB, `batch_wait` 1 s и до 10 повторов с backoff до 5 минут; при исчерпании повторов записи отбрасываются и учитываются в `loki_write_dropped_entries_total`[^6]. WAL, который даёт durability на границе компонента, существует, но помечен экспериментальным и по умолчанию выключен[^6].

## 3. Checkpoint в otelcol-пути: fingerprint, offset и storage

В otelcol-пути позиция называется checkpoint и состоит из fingerprint'а файла, байтового смещения и набора атрибутов файла; fingerprint — первые N байт, по умолчанию 1000, минимум 16[^14][^16]. Уменьшение `fingerprint_size` приводит к повторному сбору файлов, которые больше нового размера fingerprint'а[^14]. Дубликаты fingerprint'ов трактуются как один файл: это осознанное решение, из-за которого два файла с одинаковым началом не собираются оба, а типичный случай такой коллизии — окно copytruncate-ротации[^16].

Главное отличие от Loki-пути — checkpoint сохраняется только при наличии storage-расширения:

> If no storage extension is used, the receiver will manage offsets in memory only.[^14]

Без storage рестарт означает чтение с `start_at`, а он по умолчанию равен `end`: всё, что было записано в файл до запуска, не собирается. Более того, `start_at` игнорируется, если offset был успешно восстановлен из хранилища[^15]. Поэтому «мы ничего не настраивали, но логи идут» — это состояние, в котором после каждого рестарта теряется всё, что попало в файл во время простоя.

Практический вариант хранилища — `otelcol.storage.file`: компонент public preview, который пишет состояние в локальный каталог через bbolt и оборачивает upstream-`filestorage`[^7]. У него есть `fsync` со значением по умолчанию `false`, таймаут файловых операций 1 s, каталог по умолчанию внутри data-alloy и блок `compaction` с порогами 100 MiB и 10 MiB для online-сжатия[^7].

`fsync = false` — не мелочь. В upstream-расширении этот параметр описан так: принудительный fsync после каждой записи «helps to ensure database integrity if there is an interruption to the database process, but at the cost of performance», а сам bbolt предупреждает, что пропуск fsync при коммите — «THIS IS UNSAFE»[^19][^25]. То есть дефолтная конфигурация persistent queue переживает `SIGKILL` процесса, но не гарантирует, что последние транзакции окажутся на диске при отказе питания или хоста.

У файлового хранилища есть и собственные границы отказа. Параметр `max_size` ограничивает размер bbolt-файла: запись, для которой нужно вырасти за лимит, отклоняется с ошибкой storage-full[^19]. При повреждении базы расширение может переименовать файл в `.backup` и создать новую базу — «which may lead to data duplication or loss of component state»[^19]. Это лучше, чем паника при старте, но это не бесшовное восстановление.

Ещё одна деталь версионирования: в v0.164.1 checkpoint'ы всегда пишутся в protobuf, соответствующий feature gate стал stable в v0.164.0 и удалён в v0.165.0[^14]. При этом страница документации Alloy для `otelcol.receiver.filelog` до сих пор ссылается на upstream v0.161.0, где тот же gate описан как beta[^4]. Документация отстаёт от того, что реально собрано в бинарнике, и это нужно проверять по `go.mod`, а не по тексту страницы[^26].

## 4. Очередь отправки: что именно переживает рестарт

Очередь отправки в `otelcol.exporter.*` включена по умолчанию, `queue_size` равен 1000 батчей в единицах `sizer` (по умолчанию requests), `num_consumers` — 10, `block_on_overflow` — `false`[^5][^18]. Документация Alloy приводит полезную арифметику: при 100 запросах в секунду очередь на 1000 батчей даёт примерно 10 секунд терпимости к отказу endpoint'а, а слишком большое значение «can cause Out Of Memory (OOM) kills»[^5].

При `block_on_overflow = false` переполнение не ждёт места, а сразу возвращает retryable-ошибку, и данные отбрасываются; такие потери учитываются отдельной метрикой `otelcol_exporter_enqueue_failed_*`[^18]. С `retry_on_failure` ситуация другая: батч повторяется с backoff, но если `max_elapsed_time` истёк, он отбрасывается — по умолчанию это 300 секунд, а значение `0` означает бесконечные повторы[^5][^18].

Persistent queue меняет не только место хранения, но и саму модель: при указании `sending_queue.storage` in-memory очереди больше нет[^18].

> There is no in-memory queue when set.[^18]

Это значит, что вся очередь теперь ограничена скоростью диска и его объёмом, а не RAM. Если storage не может принять данные — кончилось место, ошибка ввода-вывода, сработал `max_size`, — данные отбрасываются, не доходя до retry-логики[^18]. Восстановление после `SIGKILL` работает: «Any data persisted will be processed on startup if Alloy is killed or restarted»[^5]. Но через persistent queue не переносится контекст auth-расширений: при записи на диск аутентификационная информация теряется и недоступна при последующей обработке[^18]. Для self-hosted конфигураций без auth-расширения это неважно, для multi-tenant gateway — важно.

Стоит отдельно проговорить арифметику памяти для in-memory варианта, потому что она объясняет, откуда берутся OOM. Батч в Alloy по умолчанию ограничен `max_size = 3000` записей, очередь — 1000 батчей: верхняя граница около 3 миллионов записей в памяти. При среднем размере записи 1 KiB это порядка 3 GiB до учёта накладных расходов. Цифра не измерена, это произведение двух документированных значений; она показывает, почему `sizer = "bytes"` и явный `queue_size` важнее, чем кажется[^5].

## 5. Ротация: где данные теряются до коллектора

До любого checkpoint'а данные проходят через ротацию, и именно там чаще всего исчезают: настройки ротации живут вне конфига Alloy, но определяют его фактическое окно потерь[^23][^22]. Три распространённых режима ведут себя по-разному.

**move/create** — файл переименовывается, создаётся новый. Оба receiver'а это поддерживают: stanza-`fileconsumer` отслеживает файлы по inode и fingerprint'у и продолжает читать переименованный файл, даже если новое имя больше не попадает в `include`[^14]. Но документация предупреждает: если новый файл не попадает в шаблон, сбор может потерять данные, и рекомендуемый обход — `max_concurrent_files` больше удвоенного числа отслеживаемых файлов[^15].

**copytruncate** — файл копируется, оригинал обнуляется на месте. У logrotate прямо сказано: между копированием и обнулением есть «very small time slice», поэтому «some logging data might be lost»[^23]. Receiver видит файл с тем же fingerprint'ом и меньшим размером, и дальше решает `on_truncate`: сравнение сохранённого смещения с текущим размером файла выполняется в коде `fileconsumer`[^17]. Значение по умолчанию `ignore` сохраняет прежнее смещение: «The receiver keeps the original offset and will not read any data until the file grows past the original offset» — то есть после ротации данные не читаются молча, пока файл не перерастёт старую отметку[^14]. `read_whole_file` перечитывает файл с нуля и даёт дубликаты, `read_new` прыгает на текущий размер и теряет всё, что было записано после копирования, но до обнаружения усечения[^14].

**Удаление по лимиту** — самый незаметный режим. Kubelet ротирует логи контейнеров с `containerLogMaxSize` 10 MiB и `containerLogMaxFiles` 5 по умолчанию, то есть на контейнер остаётся порядка 50 MiB истории[^22]. Docker с драйвером `json-file` по умолчанию не ротирует логи вообще[^24]. В первом случае медленный коллектор теряет данные, когда старые файлы удаляются; во втором — забивает диск. Ни одна из этих настроек не видна из конфига Alloy, и обе меняют фактическое окно потери сильнее, чем `queue_size`.

Для Loki-пути `file_watch` опрашивает файлы с частотой от 250 ms и увеличивает интервал вдвое при отсутствии изменений[^3]. Для otelcol-пути `poll_interval` по умолчанию 200 ms, а `skip_unmodified_files` позволяет пропускать файлы с неизменными путём и mtime — быстрее, но с явной оговоркой: включать только там, где неизменный mtime действительно означает неизменное содержимое[^4][^14].

## 6. Контракт доставки: собрать из четырёх решений

Сквозного «persistent queue = at-least-once» не существует; есть четыре независимых решения, каждое со своей ценой, и документация прямо ограничивает ожидания[^20][^14][^18].

Первое — хранилище offset'ов. Для otelcol-пути это `otelcol.storage.file` с `fsync = true`, если нужна устойчивость к отказу питания, и отдельный экземпляр storage для receiver'а и для очереди: официальный пример fault-tolerant collection заводит два каталога, `file_storage/filelogreceiver` и `file_storage/otlpoutput`, и передаёт их в `storage` receiver'а и в `sending_queue.storage` экспортёра[^21].

Ниже пример для одного узла: домены и пути заменены, значения параметров взяты из документации компонентов и примера fault-tolerant collection[^7][^5][^21].

```alloy
otelcol.storage.file "checkpoints" {
  directory = "/var/lib/alloy/checkpoints"
  fsync     = true
}

otelcol.storage.file "queue" {
  directory = "/var/lib/alloy/queue"
  fsync     = true
  compaction {
    on_start     = true
    on_rebound   = true
    check_interval = "30s"
  }
}

otelcol.receiver.filelog "app" {
  include = ["/var/log/app/*.log"]
  start_at = "beginning"
  storage  = otelcol.storage.file.checkpoints.handler
  output { logs = [otelcol.processor.batch.default.input] }
}

otelcol.exporter.otlp "backend" {
  client {
    endpoint = "https://otlp.example.org:4317"
  }
  sending_queue {
    storage    = otelcol.storage.file.queue.handler
    sizer      = "bytes"
    queue_size = 2147483648
  }
  retry_on_failure {
    max_elapsed_time = "0s"
  }
}

otelcol.processor.batch "default" {
  timeout = "1s"
  send_batch_size = 1000
  output { logs = [otelcol.exporter.otlp.backend.input] }
}
```

Второе — политика переполнения. `block_on_overflow = true` переносит давление обратно на источник: файл не читается, offset не двигается, данные остаются на диске приложения, но растёт задержка и риск переполнения диска. `false` предпочитает потерю логов потере памяти[^5].

Третье — окно повторов. `max_elapsed_time = "0s"` убирает верхнюю границу и делает поведение ближе к at-least-once, но тогда очередь растёт до `queue_size`, после чего потери всё равно начнутся — уже на входе в очередь[^5][^18]. Комбинация «бесконечные повторы + маленькая очередь» даёт ограничение по объёму, а не по времени, и это обычно то, что нужно на практике.

Четвёртое — уровень стабильности. `otelcol.storage.file` — public preview, и при дефолтном `generally-available` Alloy откажется стартовать с ним, требуя `--stability.level=public-preview`[^7][^8][^9]. Флаг глобальный: он открывает не только этот компонент, но и все остальные public-preview и experimental возможности[^8]. Именно это, а не техническое качество компонента, останавливает часть команд.

> We cant make it GA since it's still in beta and can have breaking changes[^9]

Ответ мейнтейнера в issue указывает на upstream-`filestorage`, который остаётся beta, так что статус Alloy — следствие статуса зависимости, а не отдельного решения[^9][^19].

## Дискуссионные вопросы и противоречия

**WAL или bbolt.** Документация OpenTelemetry описывает persistent очередь как запись в Write-Ahead Log: «the sending queue writes data to a WAL on disk before attempting to export it»[^20]. Фактическая реализация — bbolt-база через `filestorage`, у которой есть собственные семантика транзакций, compaction и порог `max_size`[^19]. Для операционных выводов разница существенна: у WAL обычно ограниченный набор сегментов и предсказуемое поведение при заполнении диска, а у bbolt — отказ записи и возможное пересоздание базы при повреждении[^19]. Документация более оптимистична, чем код.

**Насколько слабее «настоящей» очереди.** Там же сказано: «Guarantees might not be as strong as dedicated message queues»[^20]. Это честная формулировка, но она не объясняет, где именно проходит граница. По коду граница такая: батч, попавший в persistent queue, переживает рестарт процесса, но не обязательно — отказ питания при `fsync = false`, и не переживает истечение `max_elapsed_time` или переполнение диска[^18][^19].

**Что означает «Always update position».** Формулировка release notes читается как «позиция теперь двигается только после доставки», но в коде при ошибке flush логи отбрасываются, а offset сдвигается[^2][^13]. Это осознанный компромисс: альтернатива — застрять на одной строке навсегда. Но из неё следует, что `loki.source.file` даёт at-most-once относительно `loki.write`, а не at-least-once.

**Данные из практики.** В issue #7755 приведён результат проверки: 60 из 60 span'ов доставлены с persistent queue и только 10 — без неё, при остановке приёмника и `SIGKILL`[^9]. Это единственное найденное публичное измерение, оно сделано одним участником на своей конфигурации и не воспроизводилось независимо; как ориентир оно полезно, как доказательство — нет.

## Недостаточность данных

Не найдено публичных замеров стоимости `fsync = true` для очереди на logs: сколько транзакций в секунду выдерживает bbolt при таком режиме и как это соотносится с типичным потоком логов. Нет и данных о том, как ведёт себя persistent queue при заполнении диска в реальной эксплуатации: документация описывает механизм отказа, но не поведение метрик и не скорость деградации.

Открытым остаётся вопрос совместимости формата очереди между минорными версиями Alloy — он задан в issue #7755 и ответа в ветке нет[^9]. Практический риск: данные, накопленные на v1.22 во время аварии, могут оказаться нечитаемыми после обновления до v1.23. Проверить это без запуска двух версий и симуляции отказа нельзя, а такой проверки в рамках обзора не было.

## Заключение

Три состояния — offset, очередь и подтверждение приёмника — нужно настраивать по отдельности, и именно их комбинация, а не отдельный флаг, определяет окно потери.

Практический порядок действий для self-hosted узла:

1. Включить storage для offset'ов и убедиться, что `start_at = "beginning"` не маскирует отсутствие checkpoint'ов.
2. Включить persistent queue с отдельным каталогом и `fsync = true`, если требуется устойчивость к отказу питания; принять рост задержки и износ диска.
3. Выбрать `sizer` и `queue_size` из расчёта объёма, а не из дефолта: очередь в байтах предсказуемее очереди в батчах.
4. Решить, что важнее при переполнении — потеря логов или давление на источник, и выставить `block_on_overflow` соответственно.
5. Привести ротацию в соответствие с выбранным окном: при copytruncate выбрать `on_truncate`, при kubelet — проверить, что коллектор успевает за 10 MiB × 5.

Что остаётся неизменным: ни один из путей не даёт сквозной гарантии «каждая строка будет в Loki или backend». Loki-путь отбрасывает записи при ошибке flush и сдвигает позицию, otelcol-путь отбрасывает батчи при переполнении и истечении retry, а хранилище может потерять последние транзакции без fsync. Проектировать стоит от допустимого окна потери и объёма дубликатов, а не от названия флага.

## Quality Metrics

| Metric | Value |
|--------|-------|
| Sources found | 34 |
| Sources read | 26 |
| Sources cited | 26 |
| Academic sources | 0 |
| Official/documentation | 22 |
| Industry reports | 0 |
| News/journalism | 0 |
| Blog/forum | 2 |
| Source code / release notes | 15 |
| Citation coverage | 79% |
| Counter-arguments searched | Yes |
| Research rounds | 3 |
| Questions emerged | 9 |
| Questions resolved | 6 |
| Questions insufficient data | 3 |

[^1]: Grafana Labs. "v1.22.1". GitHub Releases, 10 December 2026. https://github.com/grafana/alloy/releases/tag/v1.22.1
[^2]: Grafana Labs. "v1.22.0". GitHub Releases, 13 November 2026. https://github.com/grafana/alloy/releases/tag/v1.22.0
[^3]: Grafana Labs. "loki.source.file". Grafana Alloy documentation, accessed 13 December 2026. https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.file/
[^4]: Grafana Labs. "otelcol.receiver.filelog". Grafana Alloy documentation, accessed 13 December 2026. https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.receiver.filelog/
[^5]: Grafana Labs. "otelcol.exporter.otlp". Grafana Alloy documentation, accessed 13 December 2026. https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.exporter.otlp/
[^6]: Grafana Labs. "loki.write". Grafana Alloy documentation, accessed 13 December 2026. https://grafana.com/docs/alloy/latest/reference/components/loki/loki.write/
[^7]: Grafana Labs. "otelcol.storage.file". Grafana Alloy documentation, accessed 13 December 2026. https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.storage.file/
[^8]: Grafana Labs. "Run Grafana Alloy". Grafana Alloy documentation, accessed 13 December 2026. https://grafana.com/docs/alloy/latest/reference/cli/run/
[^9]: Grafana Alloy issue #7755. "Promote otelcol.storage.file to generally available (persistent sending_queue)". GitHub, opened 19 November 2026. https://github.com/grafana/alloy/issues/7755
[^10]: Grafana Alloy pull request #7641. "fix(loki.source.file): Always update position". GitHub, merged 4 November 2026. https://github.com/grafana/alloy/pull/7641
[^11]: Grafana Alloy pull request #7538. "fix(loki.source.file): Read recreated files when the inode is reused". GitHub, merged 2 November 2026. https://github.com/grafana/alloy/pull/7538
[^12]: Grafana Labs. "positions.go at v1.22.1". GitHub, 2026. https://github.com/grafana/alloy/blob/v1.22.1/internal/component/loki/source/internal/positions/positions.go
[^13]: Grafana Labs. "tailer.go at v1.22.1". GitHub, 2026. https://github.com/grafana/alloy/blob/v1.22.1/internal/component/loki/source/file/tailer.go
[^14]: OpenTelemetry. "filelogreceiver README at v0.164.1". GitHub, 2026. https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.164.1/receiver/filelogreceiver/README.md
[^15]: OpenTelemetry. "file_input operator documentation at v0.164.1". GitHub, 2026. https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.164.1/pkg/stanza/docs/operators/file_input.md
[^16]: OpenTelemetry. "fileconsumer design at v0.164.1". GitHub, 2026. https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.164.1/pkg/stanza/fileconsumer/design.md
[^17]: OpenTelemetry. "fileconsumer/file.go at v0.164.1". GitHub, 2026. https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.164.1/pkg/stanza/fileconsumer/file.go
[^18]: OpenTelemetry. "exporterhelper README at v0.164.0". GitHub, 2026. https://github.com/open-telemetry/opentelemetry-collector/blob/v0.164.0/exporter/exporterhelper/README.md
[^19]: OpenTelemetry. "filestorage extension README at v0.164.1". GitHub, 2026. https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.164.1/extension/storage/filestorage/README.md
[^20]: OpenTelemetry. "Resiliency". OpenTelemetry Collector documentation, accessed 13 December 2026. https://opentelemetry.io/docs/collector/resiliency/
[^21]: OpenTelemetry. "fault-tolerant-logs-collection/otel-col-config.yaml at v0.164.1". GitHub, 2026. https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.164.1/examples/fault-tolerant-logs-collection/otel-col-config.yaml
[^22]: Kubernetes. "Logging Architecture". Kubernetes documentation, accessed 13 December 2026. https://kubernetes.io/docs/concepts/cluster-administration/logging/
[^23]: "logrotate(8) - Linux manual page". man7.org, accessed 13 December 2026. https://man7.org/linux/man-pages/man8/logrotate.8.html
[^24]: Docker. "Configure logging drivers". Docker documentation, accessed 13 December 2026. https://docs.docker.com/engine/logging/configure/
[^25]: "bbolt package documentation". pkg.go.dev, accessed 13 December 2026. https://pkg.go.dev/go.etcd.io/bbolt
[^26]: Grafana Labs. "go.mod at v1.22.1". GitHub, 2026. https://github.com/grafana/alloy/blob/v1.22.1/go.mod
