---
title: "PostgreSQL 19: как получить существующий ID без фиктивного UPDATE"
date: 2026-12-15T09:43:50+03:00
description: "Почему DO NOTHING с чтением в одном запросе может не вернуть ID, что меняет DO SELECT и когда нужна блокировка FOR KEY SHARE."
showToc: true
tocOpen: true
---

## Аннотация

Два процесса одновременно добавляют в справочник метку `sql`. Один создаёт запись, второму нужен её ID. В PostgreSQL 19 достаточно `ON CONFLICT (slug) DO SELECT RETURNING id`. В `READ COMMITTED` команда может дождаться чужого `COMMIT` и вернуть строку, которую обычный `SELECT` в начале той же команды не увидел бы.[^1] Обновлять метку ради ответа не приходится. Но если следующий шаг зависит от того, что метку не удалят, одного ID мало.[^2][^3]

Данные на **2026-12-15**. Сравниваем PostgreSQL **19.0** и **18.7** по руководствам, коду и ожидаемым результатам тестов проекта. Допущения: одно подключение к primary на транзакцию, обычная таблица, ограничение уникальности `NOT DEFERRABLE`, одна входная строка и `READ COMMITTED`, если не оговорено иное. В базовом примере нет триггеров, правил и ограничений видимости строк. Сценарии ниже — разбор семантики, не результаты собственного нагрузочного теста.[^4][^5][^6]

## Введение: что считать успехом

При импорте закладок можно пропустить уже знакомую метку. Нельзя пропустить связь новой закладки с этой меткой. Поэтому ответ «ничего не вставили» годится для пополнения справочника, но бесполезен для следующей операции: ей нужен ключ родительской записи. В PostgreSQL 18 команда `INSERT … RETURNING` выдавала только вставленные и обновлённые строки.[^7] В PostgreSQL 19, вышедшем 19 ноября 2026 года, в этот список попали и строки, выбранные при конфликте.[^5][^2]

Для примера возьмём справочник, где `slug` определяет тождество меток, а `label` — их отображаемое название. Предположим, что при повторном импорте название, уже исправленное редактором, важнее входного. `UNIQUE` создаёт индекс для проверки совпадений, а `NOT NULL` здесь существенен: по умолчанию два `NULL` не конфликтуют.[^8] Для `id` используем отдельный первичный ключ, значение которого выдаёт неявная последовательность.[^9]

```sql
CREATE TABLE tag (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    slug text NOT NULL UNIQUE,
    label text NOT NULL
);
```

## 1. Одна команда и два разных результата

В PostgreSQL 19 у `DO SELECT` обязательны и указание конфликта, и `RETURNING`.[^10] Здесь `(slug)` выбирает уникальный индекс по бизнес-ключу. Нельзя опустить цель, как у `DO NOTHING`, и принять за нужную метку результат произвольного нарушения уникальности. Если арбитром служит ограничение уникальности, оно должно быть `NOT DEFERRABLE`. Даже `DEFERRABLE INITIALLY IMMEDIATE` не подходит, как и exclusion constraints.[^2][^11]

```sql
INSERT INTO tag (slug, label) VALUES ('sql', 'SQL')
ON CONFLICT (slug) DO SELECT
RETURNING new.id, new.label, old.id IS NULL AS created;
```

Если метки не было, `new.id` содержит выданный ID, а `old.id` равен `NULL`. Если в справочнике уже лежала метка с названием «Язык SQL», вернётся именно «Язык SQL». В ветке чтения `old` и `new` обозначают одну сохранённую версию. Флаг `created` проверяет первичный ключ, потому что он заведомо не бывает `NULL` у существующей строки. Проверка необязательного поля такой гарантии не дала бы.[^2][^12][^8]

В регрессионном тесте PostgreSQL это показано на фруктах: после `Apple` приходит `Orange` с тем же ключом, но в обоих выходных полях остаётся `Apple`. В коде `ExecOnConflictSelect` передаёт в `ExecProcessReturning` дважды `existing`. Предложенную строку можно сравнить с сохранённой через `excluded` в условии конфликта; это не то, что означает `new` в ответе.[^10][^13][^2]

При переходе со старого запроса проверьте, как клиент считает новые записи. В командном теге `INSERT 0 1` последняя единица в версии 19 может означать и одну выбранную строку. Если раньше приложение по этому числу решало, нужно ли поставить задачу на обработку **новой** метки, после замены `DO NOTHING` на `DO SELECT` оно начнёт ставить её и при повторах. Решение о создании берите из `RETURNING`, а не из числа затронутых строк.[^2][^13]

## 2. Как потерять ID в запросе с UNION ALL

В PostgreSQL 18 хочется соединить два источника: забрать ID из `RETURNING`, если вставка удалась, иначе прочитать строку по ключу. Вот вариант, который проходит обе обычные проверки — на пустом справочнике и на метке, созданной вчера. Для разбора достаточно случая, когда во время запроса метку только добавляют, но не удаляют и не переименовывают.[^7][^14][^15]

```sql
WITH added AS (
    INSERT INTO tag (slug, label) VALUES ('sql', 'SQL')
    ON CONFLICT (slug) DO NOTHING
    RETURNING id
)
SELECT id FROM added
UNION ALL
SELECT id FROM tag WHERE slug = 'sql';
```

**Сессия A** открывает транзакцию, вставляет `sql` и пока не делает `COMMIT`. **Сессия B** запускает запрос целиком. В её снимке строки A ещё нет. Но при проверке уникальности PostgreSQL обязан выяснить, чем закончится незавершённая вставка. Если считать отсутствие строки в снимке достаточным основанием для второй вставки, после двух подтверждений в таблице могли бы оказаться два одинаковых ключа.[^14][^16]

**Теперь A выполняет `COMMIT`.** Проверка в B обнаруживает конфликт, `DO NOTHING` пропускает вставку, и `added` пуст.[^7][^14] Нижний `SELECT` читает `tag` со снимком начала команды B, на котором A ещё не зафиксировала метку. Обе части возвращают ноль строк. Это вывод из правил видимости и общего снимка изменяющего данные `WITH`. Даже если чтение таблицы выполнить после ожидания, новый снимок от этого не появится.[^15]

**Если A откатывается**, конфликт исчезает, B вставляет свою строку и получает ID из `added`. Отдельный тест PostgreSQL для `DO NOTHING` показывает обе развилки: после ожидания следующая команда B видит значение первой сессии при `COMMIT` и второй при `ABORT`. Это именно тест с последующим чтением, не демонстрация работы `UNION ALL`.[^16][^17]

### Что оставить на 18.7

В `READ COMMITTED` сделайте две **отдельные команды**. Начните с `INSERT … ON CONFLICT (slug) DO NOTHING RETURNING id`. Если пришёл ID, поиск закончен. Только при пустом ответе отправьте `SELECT id FROM tag WHERE slug = 'sql'`. У этой команды будет новый снимок даже внутри той же транзакции. Если между командами кто-то успел удалить метку или сменить её ключ, поиск снова может ничего не найти.[^7][^14][^16]

Когда пересоздание допустимо, при втором пустом ответе можно вернуться к попытке вставки. Ограничьте число попыток и сообщайте вызывающему коду, если получить запись не удалось. Если удаление означает запрет на повторное создание, повторять вставку нельзя по смыслу задачи. А если строка нужна до конца транзакции, добавьте к отдельному чтению `FOR KEY SHARE`: оно защитит найденную строку, но не забронирует отсутствующий ключ.[^14][^18]

## 3. Почему DO SELECT видит больше обычного SELECT

В руководстве PostgreSQL 19 результат сформулирован как выбор между двумя действиями:[^2]

> ON CONFLICT DO SELECT similarly allows an atomic INSERT or SELECT outcome.[^2]

При том же расписании `READ COMMITTED` сессия B дожидается решения A. После `COMMIT` она возвращает конфликтующую строку непосредственно из ветки `ON CONFLICT`. После отката A она может вставить свою. Исполнитель уже располагает адресом конфликтующей версии; без запроса блокировки он извлекает её через `table_tuple_fetch_row_version` с `SnapshotAny`. Затем `ExecCheckTupleVisible` проверяет видимость, если уровень изоляции требует снимка на всю транзакцию.[^1][^13][^19]

Это не обновляет снимок всей SQL-команды. Допустим, приложению кроме ID понадобилось сохранённое название. Если завернуть вставку в `WITH`, вернуть только `id`, а затем сделать внутренний `JOIN` обратно к `tag`, на прежнем расписании можно снова потерять результат. `RETURNING` передаст ID наружу, но сканирование `tag` не найдёт соответствующей строки. Второе чтение таблицы здесь лишнее: сразу верните `id, label`.[^1][^20][^2]

### Когда пустой ответ предусмотрен

Иногда два разных названия под одним ключом — повод остановить импорт. Тогда условие можно выразить явно. В этом варианте отличающееся название не перезапишет справочник, но и ID для привязки клиент не получит.[^2][^10]

```sql
INSERT INTO tag AS t (slug, label) VALUES ('sql', 'SQL')
ON CONFLICT (slug) DO SELECT WHERE t.label = excluded.label
RETURNING id;
```

`WHERE` относится к действию при конфликте. На свободном ключе вставка не проходит через этот фильтр. При конфликте с «Язык SQL» условие ложно, и результат пуст. Повторять такой запрос в цикле, как при гонке двух команд на 18.7, бессмысленно, пока данные не изменятся. Если добавить `FOR UPDATE` перед `WHERE`, блокировка успеет возникнуть даже на строке, которую фильтр отбросил.[^2][^13]

## 4. Сколько времени должен оставаться верным ответ

`DO SELECT` без дополнений не ставит блокировку на выбранную строку, которая удерживала бы её от удаления. Это не означает «никогда не ждёт»: остаётся проверка уникальности, а сама команда `INSERT` берёт табличную блокировку `ROW EXCLUSIVE`. В тесте с уже существующей строкой два обычных `DO SELECT` проходят подряд до фиксации первой сессии. С двумя `DO SELECT FOR UPDATE` второй ждёт завершения первой.[^3][^21][^19]

Режим удобно выбирать по тому, **что второй сеанс не должен успеть сделать**. Для уже существующей строки в нашем справочнике получаются такие варианты.[^2][^3]

| Что нужно до конца транзакции | Действие при конфликте | Что допустимо параллельно |
|---|---|---|
| Только узнать ID на момент решения | `DO SELECT` | Изменение и удаление строки[^13] |
| Сохранить ID и ключ `slug` для привязки | `DO SELECT FOR KEY SHARE` | Изменение неключевого `label`[^3] |
| Сохранить также прочитанное название | `DO SELECT FOR SHARE` | Другой читатель с `FOR SHARE`[^3] |
| Менять неключевые поля, исключив другого писателя | `DO SELECT FOR NO KEY UPDATE` | Чтение с `FOR KEY SHARE`[^3] |
| Исключить и конкурирующие блокировки строки всех этих режимов | `DO SELECT FOR UPDATE` | Обычное чтение без блокировки[^3] |

Под ключом для `FOR KEY SHARE` здесь имеются в виду столбцы с уникальным индексом, пригодным для ссылки внешнего ключа. В примере подходят и `id`, и `slug`. Если приложение проверило `label` и принимает решение именно по нему, `FOR KEY SHARE` недостаточен: изменение названия не меняет ни один из ключей. Для частичного или функционального индекса нельзя механически переносить этот вывод о защите `slug`.[^3][^8]

Блокировка нужна в той же транзакции, что и зависимая операция. В режиме autocommit сервер завершит транзакцию первой команды прежде, чем клиент отправит вторую. Поэтому откройте `BEGIN`, получите ID через `DO SELECT FOR KEY SHARE RETURNING id`, запишите связь с закладкой и только затем выполните `COMMIT`. За пределами этой транзакции срок жизни связи должна определять схема, в частности выбранное действие внешнего ключа при удалении.[^22][^3][^8]

## 5. Что стоил запрос SET label = t.label

Старый способ получить ID одной командой работает по веской причине. `ON CONFLICT (slug) DO UPDATE SET label = t.label RETURNING id`, где `t` — псевдоним целевой таблицы, действительно обновляет найденную строку. Обычный `UPDATE` включает в счётчик и совпавшие строки, у которых значения остались прежними. Поэтому результат приходит даже тогда, когда приложение не хотело менять ни одного символа.[^7][^14][^23]

> This overrides the normal behavior which always performs a physical row update regardless of whether or not the data has changed.[^24]

Здесь руководство описывает исключение — `suppress_redundant_updates_trigger`. Без подавления образуется новая версия строки. Если индексируемые значения не изменились и на странице хватает места, возможен HOT: для нашего справочника новые записи в индексах тогда не нужны.[^25] Версия строки всё равно появляется. Часть старых версий можно убрать при обычной работе со страницей, остальные потребуют уборки. Нельзя считать каждое такое обновление ни бесплатным, ни обязательной перезаписью всех индексов.[^26]

Попытка устранить запись через `DO UPDATE … WHERE false` ломает исходную цель: строка блокируется, но не обновляется и в `RETURNING` не попадает. Подавив фактическое обновление через `BEFORE UPDATE`, тоже нельзя рассчитывать на результат обновления. А триггеры `UPDATE` уровня оператора вызываются уже из-за присутствия `DO UPDATE`, даже если все предложенные строки удалось вставить без конфликта.[^2][^27][^24]

У `DO SELECT` остаются побочные эффекты самой попытки вставки. Значение identity может быть выделено до проверки конфликта, и последовательность не отдаст номер обратно.[^9][^28] `lastval()` при этом относится к последнему вызову `nextval` в сессии, а не к сохранённой метке. Построчные `BEFORE INSERT` тоже выполняются до разрешения конфликта: они могут изменить ключ или вообще отменить обработку строки.[^27][^13] Для аудита важно различать попытку добавления и состоявшуюся вставку.[^13]

## 6. Что проверить перед заменой в приложении

**Права рабочей роли.** Обычному варианту нужны права на вставку и чтение, в том числе на столбцы цели конфликта и `RETURNING`.[^2] Добавление даже `FOR KEY SHARE` требует права `UPDATE` хотя бы на один столбец.[^29][^2] В регрессионном тесте с `FOR UPDATE` отзыв такого права приводит к отказу, а возврат разрешения на столбец, который запрос не меняет, восстанавливает работоспособность.[^30]

**Row-level security.** Проверяются и предлагаемая строка, и доступ к существующей. В варианте с блокировкой добавляется проверка `USING` политик `UPDATE`.[^31] В тестах проекта отказ на существующей записи приводит к ошибке ещё до вычисления конфликтного `WHERE`.[^32] Проверка от владельца таблицы может этого не показать, поскольку владелец обычно обходит RLS. Проверьте оба исхода именно под ролью приложения.[^33]

**Пачки.** В тесте 19.0 на отсутствующий ключ поступают пары `(7,1), (7,2)`. Без блокировки в ответе дважды `(7,1)`: второй вход встретил результат собственной вставки. В аналогичной проверке с новым ключом и `FOR UPDATE` исполнитель выдаёт ошибку. Это частный случай повторения собственной вставки, а не утверждение о любых двух обращениях к ранее существовавшей строке. Если клиент ожидает один ответ на ключ, разрешите расхождения входных значений до отправки пачки.[^10]

> ON CONFLICT DO SELECT command cannot affect row a second time[^10]

## Дискуссионные вопросы и противоречия

**«Атомарно» означает, что повтор больше не нужен?** В `READ COMMITTED` специальная ветка действительно закрывает гонку проверки и чтения. В `REPEATABLE READ` и `SERIALIZABLE` нельзя произвольно расширить снимок транзакции.[^1][^13] В тесте с уже идущим конкурентным `UPDATE` на `SERIALIZABLE` команда ждёт, а после чужого `COMMIT` получает `could not serialize access due to concurrent update`.[^34] При SQLSTATE `40001` повторяют всю транзакцию с логикой выбора значений, а не последнюю команду.[^35][^36]

**Чтение без блокировки — значит, сервер не учитывает зависимость?** В августе до релиза разработчики получили именно такой результат: обе транзакции фиксировались, хотя первая читала строку в одной таблице и писала во вторую, а вторая делала обратное.[^37] Сентябрьское исправление учитывает прочитанную при проверке конфликта версию в Serializable Snapshot Isolation (SSI).[^38] Та же проблема у более старых вариантов `ON CONFLICT` отмечена в исправлениях 18.7.[^6]

В коде 19.0 для SSI исполнитель повторно читает версию со снимком запроса при обнаружении конфликта. Это позволяет обнаружить зависимость без блокирования писателя самой предикатной блокировкой.[^11][^1] В тесте с двумя таблицами и циклом зависимостей запрос специально останавливают после выбора версии. Пока он стоит, сосед успевает изменить значение и зафиксировать транзакцию. `DO SELECT` возвращает старое значение, а ошибка возникает **на следующей вставке**. Полученный ID ещё не означает, что транзакцию удастся зафиксировать.[^39][^40]

## Недостаточность данных

Из механизма не следует универсальный выигрыш в миллисекундах. По сравнению с двумя командами клиент экономит отдельный запрос при конфликте, а по сравнению с фиктивным обновлением убирает создание версии. Но в первом случае вставка нового ключа и раньше обходилась одной командой, а во втором выигрыш зависит в том числе от HOT и триггеров. Даже явная блокировка строки сама по себе способна вызвать запись на диск.[^41][^25][^3]

Для проверки на копии базы разделите новые ключи, попадания в готовый справочник и одновременные запросы одного ключа. Сравнивайте задержку до подтверждения транзакции, число повторов и пустых ответов. В `pg_stat_user_tables` смотрите прирост `n_tup_upd` и его части `n_tup_hot_upd`, а не их сумму. При включённом `pg_stat_statements` сопоставьте `wal_bytes` и `calls` по всем командам каждого варианта.[^42] Дайте статистике обновиться и снимайте показания в разных транзакциях.[^43] `EXPLAIN ANALYZE` действительно выполнит вставку, а откат не вернёт потраченный номер последовательности.[^44][^28]

## Заключение

Если при совпадении ключа ничего менять не нужно, в PostgreSQL 19 возвращайте нужные поля прямо из `DO SELECT`. Для связи, которую запишете следующей командой, отдельно решите, достаточно ли защитить ключ или нужно сохранить и состояние строки. На 18.7 без фиктивного обновления оставьте отдельное чтение на новом снимке `READ COMMITTED` с обработкой исчезновения записи. `DO UPDATE` стоит оставить там, где повторный импорт действительно должен изменить справочник.[^2][^3][^14]

## Quality Metrics

| Metric | Value |
|---|---|
| Sources found | 78 |
| Sources read | 52 |
| Sources cited | 44 |
| Единица учёта | Найдены: URL кандидатов; прочитаны и процитированы: страницы, сообщения, коммиты и файлы проекта, не независимые исследования |
| Official/documentation | 31 |
| Official code and tests | 12 |
| Academic sources | 0 |
| Industry reports | 0 |
| News/journalism | 0 |
| Blog/forum | 1 |
| Citation coverage | 91% (39/43; проверка включает блоки SQL) |
| Counter-arguments searched | Да |
| Research rounds | 3 |
| Questions emerged | 7 |
| Questions resolved | 6 |
| Questions insufficient data | 1 (выигрыш на конкретной нагрузке) |

[^1]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 13.2. Transaction Isolation". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/transaction-iso.html
[^2]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: INSERT". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/sql-insert.html
[^3]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 13.3. Explicit Locking". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/explicit-locking.html
[^4]: PostgreSQL Global Development Group. "PostgreSQL: Versioning Policy". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/support/versioning
[^5]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: E.1. Release 19". PostgreSQL, 2026-11-19. https://www.postgresql.org/docs/19/release-19.html
[^6]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 18: E.1. Release 18.7". PostgreSQL, 2026-11-12. https://www.postgresql.org/docs/18/release-18-7.html
[^7]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 18: INSERT". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/18/sql-insert.html
[^8]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 5.5. Constraints". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/ddl-constraints.html
[^9]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 5.3. Identity Columns". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/ddl-identity-columns.html
[^10]: PostgreSQL Global Development Group. "insert_conflict.out". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/test/regress/expected/insert_conflict.out
[^11]: PostgreSQL Global Development Group. "execIndexing.c". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/backend/executor/execIndexing.c
[^12]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 6.4. Returning Data from Modified Rows". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/dml-returning.html
[^13]: PostgreSQL Global Development Group. "nodeModifyTable.c". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/backend/executor/nodeModifyTable.c
[^14]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 18: 13.2. Transaction Isolation". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/18/transaction-iso.html
[^15]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 18: 7.8. WITH Queries (Common Table Expressions)". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/18/queries-with.html
[^16]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 18: 63.5. Index Uniqueness Checks". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/18/index-unique-checks.html
[^17]: PostgreSQL Global Development Group. "insert-conflict-do-nothing.out". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/test/isolation/expected/insert-conflict-do-nothing.out
[^18]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 18: 13.3. Explicit Locking". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/18/explicit-locking.html
[^19]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 63.5. Index Uniqueness Checks". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/index-unique-checks.html
[^20]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 7.8. WITH Queries (Common Table Expressions)". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/queries-with.html
[^21]: PostgreSQL Global Development Group. "insert-conflict-do-select.out". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/test/isolation/expected/insert-conflict-do-select.out
[^22]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: BEGIN". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/sql-begin.html
[^23]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: UPDATE". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/sql-update.html
[^24]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 9.30. Trigger Functions". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/functions-trigger.html
[^25]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 66.7. Heap-Only Tuples (HOT)". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/storage-hot.html
[^26]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 24.1. Routine Vacuuming". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/routine-vacuuming.html
[^27]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 37.1. Overview of Trigger Behavior". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/trigger-definition.html
[^28]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 9.18. Sequence Manipulation Functions". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/functions-sequence.html
[^29]: PostgreSQL Global Development Group. "analyze.c". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/backend/parser/analyze.c
[^30]: PostgreSQL Global Development Group. "privileges.out". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/test/regress/expected/privileges.out
[^31]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: CREATE POLICY". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/sql-createpolicy.html
[^32]: PostgreSQL Global Development Group. "rowsecurity.out". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/test/regress/expected/rowsecurity.out
[^33]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 5.10. Row Security Policies". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/ddl-rowsecurity.html
[^34]: PostgreSQL Global Development Group. "insert-conflict-serializable.out". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/test/isolation/expected/insert-conflict-serializable.out
[^35]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 13.5. Serialization Failure Handling". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/mvcc-serialization-failure-handling.html
[^36]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: Appendix A. PostgreSQL Error Codes". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/errcodes-appendix.html
[^37]: Zsolt Parragi. "PostgreSQL: SSI: ON CONFLICT DO SELECT takes no predicate lock on the returned row". pgsql-hackers, 2026-08-19. https://www.postgresql.org/message-id/CAN4CZFM1GkHJkpMeo4G5rxtacVsfeKCJYiik9E9AKX1E9VYQ1w%40mail.gmail.com
[^38]: PostgreSQL Global Development Group. "Fix missing SIREAD lock on the row found by ON CONFLICT. · postgres/postgres@e7006ec · GitHub". GitHub, 2026-09-15. https://github.com/postgres/postgres/commit/e7006ecaebe6a64402a5d9eb574aad3215ba0aa4
[^39]: PostgreSQL Global Development Group. "on_conflict_probe_window.spec". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/test/modules/injection_points/specs/on_conflict_probe_window.spec
[^40]: PostgreSQL Global Development Group. "on_conflict_probe_window.out". postgres/postgres, REL_19_0, 2026-11-19. https://raw.githubusercontent.com/postgres/postgres/REL_19_0/src/test/modules/injection_points/expected/on_conflict_probe_window.out
[^41]: PostgreSQL Global Development Group. "PostgreSQL: PostgreSQL 19 Released!". PostgreSQL, 2026-11-19. https://www.postgresql.org/about/news/postgresql-19-released-3449
[^42]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: F.34. pg_stat_statements — track statistics of SQL planning and execution". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/pgstatstatements.html
[^43]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: 27.2. The Cumulative Statistics System". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/monitoring-stats.html
[^44]: PostgreSQL Global Development Group. "PostgreSQL: Documentation: 19: EXPLAIN". PostgreSQL, доступ 2026-12-15. https://www.postgresql.org/docs/19/sql-explain.html
