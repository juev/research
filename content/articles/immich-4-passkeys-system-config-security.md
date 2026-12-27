---
title: "Immich 4.0: passkeys по умолчанию и конфиг через окружение — где теперь проходят границы доверия"
date: 2026-12-27T09:38:04+03:00
description: "Почему после обновления вход по passkey включается сам, что сервер считает доверенным Origin и когда immich-admin не возвращает вход."
showToc: true
tocOpen: true
---

## Аннотация

Immich 4.0.0 (18 декабря 2026) не «добавил passkeys»: функция появилась ещё в ветке 3.4.x, но там сервер принудительно сбрасывал `passkey.enabled` в `false` в конце сборки конфигурации, а в 4.0.0 эта строка исчезла и значение по умолчанию стало `true`[^1][^19][^11]. Одновременно любое поле системных настроек впервые можно задать переменной `IMMICH_CONFIG_*`, а файл конфигурации перестал блокировать весь административный интерфейс — он блокирует только те свойства, которые сам задаёт[^2][^3][^21]. Два изменения вместе переставляют границы: вход по passkey появляется без действий администратора, а привычная аварийная дверь через CLI может молча не сработать, если свойство зафиксировано файлом или окружением[^7][^12].

Данные на **2026-12-27**. Разбирается **v4.0.0**; точечно сверены **v4.0.1** и **v3.4.3**. Допущения: один self-hosted Immich на Docker Compose, https-домен, администратор уже прошёл первичную настройку. Это обзор релизных заметок, документации, исходников сервера на теге, спецификации W3C WebAuthn и сообщений проекта; контейнер не поднимался, вход по passkey и восстановление доступа на живом сервере не проверялись[^1][^28].

## Введение: что нужно проверить после обновления

**Актуальность.** Между 3.4.3 (16 декабря 2026) и 4.0.0 (18 декабря 2026) прошло двое суток, а изменение затронуло не только образы: миграционный гайд предупреждает о PostgreSQL 19, каталоге `/cache`, новой ревизии моделей ML и том, что настройки, сохранённые в веб-интерфейсе, теперь применяются иначе[^1][^2][^3]. На этом фоне два пункта — passkeys и системный конфиг через переменные — выглядят как «история про удобство», хотя оба меняют модель доступа к установке[^1][^2].

**Цель** — выяснить, что именно в 4.0.0 решает, кто может войти, кому сервер верит при проверке passkey и на какой источник истины можно опереться, если вход уже потерян.

**Границы.** Не разбираются FUTO Backups, HDR-превью и миграция PostgreSQL — это отдельные темы, уже описанные в обзоре про восстановление фотоархива. Здесь только конфигурация, аутентификация и пути восстановления доступа; производительность, тесты и поведение мобильных клиентов упоминаются лишь как источник регрессий[^1].

## 1. Passkeys в 4.0.0: снятая блокировка, а не новая функция

Релизные заметки v4.0.0 перечисляют passkeys в разделе «Highlights» и описывают их как «Immich now has passkeys support… passkeys can be turned on or off in admin settings»[^1]. Такое описание сбивает с толку: серверный код passkeys (`passkey.service.ts`) присутствует уже в теге v3.4.0 и остаётся в v3.4.3[^17][^32]. Разница между ветками 3.4.x и 4.0.0 — в трёх строках конфигурации и одном удалённом блоке:

- в v3.4.3 схема настроек задаёт `passkey: { enabled: false, … }` как значение по умолчанию, а функция сборки конфигурации заканчивается безусловной строкой `config.passkey.enabled = false;`[^18][^19];
- в v4.0.0 значение по умолчанию — `enabled: true`, а строки, принудительно сбрасывающей флаг, в сборке конфигурации больше нет[^11][^7];
- сама блокировка появилась не случайно: пул-реквест #33133 (9 ноября 2026) описан как «Disable passkeys on the server, regardless of the database or config file» и меняет именно `enabled: true` → `false` плюс добавляет сброс в сборке[^22].

**Почему это важно для восстановления, а не только для входа.** В v3.4.x администратор, снявший галочку в интерфейсе, не оставлял в базе вообще ничего: `updateConfig` пропускает значения, равные значению по умолчанию, и записывает только отличия[^7]. Значение по умолчанию тогда было `false`, поэтому «выключено» не сохранялось как решение. В v4.0.0 то же самое решение читается как «не задано», и на его место подставляется новый дефолт `true`[^11]. Вывод из кода: после обновления passkey-вход окажется включён в обоих случаях — и если администратор его никогда не трогал, и если он его отключал в 3.4.x[^7][^11][^18].

Что это даёт нападающему, а что нет. Passkey-вход не отменяет пароль и не даёт обойти его: ветка passkey проверяет только `passkey.enabled` и валидность credential[^10], а вход по паролю проверяет отдельный `passwordLogin.enabled`[^20]. Но новая поверхность появляется на публичной странице входа: кнопка «Login with passkey» становится доступной, и сервер начинает принимать `POST /passkeys/authentication/start` и `finish` без аутентификации[^1][^13]. Для установки, у которой администратор считал веб-интерфейс закрытым паролем за прокси, это не «плюс функция», а новый публичный эндпоинт[^13].

## 2. Кому сервер верит: Origin, RP ID и домены passkey

Регистрация и вход по passkey зависят от того, какой Relying Party ID (`rpId`) сервер считает своим. В v4.0.0 это вычисляет `getRelyingParty`[^10]:

- **Origin обязателен.** Если заголовка `Origin` нет, запрос падает с `BadRequestException('Origin header is missing')`[^10]. В v3.4.3 отсутствие `Origin` трактовалось как мобильное приложение: сервер подставлял жёстко прописанный в коде RP ID публичного домена проекта, а для Android принимал `android:apk-key-hash:`-origin'ы с двумя зашитыми отпечатками сертификатов[^17]. Именно этот путь удалён в v4.0.0: мобильный passkey-вход теперь открывает веб-страницу сервера `/auth/passkey` в системном браузере и возвращает одноразовый код[^23][^24].
- **Пустой `passkey.domain`.** Значение по умолчанию — `null`; в этом случае `rpId` берётся из hostname заголовка `Origin`, то есть доверие определяется тем именем, по которому клиент открыл интерфейс[^10][^11]. Спецификация WebAuthn описывает это же поведение как норму: «By default, the RP ID for a WebAuthn operation is set to the caller's origin's effective domain… An RP ID is based on a host's domain name. It does not itself include a scheme or port»[^28]. Практический смысл: пока домен не задан, credentials привязаны к имени хоста, и переезд на другое имя (или открытие через внутренний адрес за прокси) означает, что старые passkeys просто не предъявятся[^10][^28].
- **Заданный `passkey.domain`.** Схема принимает только `https` и требует, чтобы в URL не было пути, query и fragment[^11]. Дальше проверка асимметрична: основной домен сверяется по hostname, а `additionalDomains` — по полному origin, то есть с учётом схемы и порта[^10].

**Цена настройки.** Ввод домена без схемы (как это сделал автор issue #34277, указав имя хоста без `https://`) приводил не к понятному 400, а к `TypeError: Invalid URL` и HTTP 500, потому что `.refine()` и `.superRefine()` в Zod v4 продолжают выполняться после неудачной проверки `z.url()` и вызывают `new URL()` без обработки исключения[^25][^26]. Пул-реквест #34286 предложил helper `parseUrl()` и был закрыт без слияния[^26]; в теге v4.0.1 соответствующие строки — `.map((domain) => new URL(domain).origin)` и `value.domain && new URL(value.domain).origin` — те же, что в v4.0.0[^30][^11]. Это не значит, что баг воспроизводится до сих пор: живой запрос не отправлялся, issue закрыт 21 декабря 2026 без видимой привязки к коммиту[^25].

**Для клиентов без браузера.** Эндпоинт `/.well-known/webauthn` отдаёт список разрешённых origin'ов — основной домен и `additionalDomains` — и работает только при включённых passkeys и заданном домене[^14][^10]. Это механизм связывания приложения с сервером; при пустом `passkey.domain` он отвечает `404`, и мобильный сценарий, который в 4.0.x открывает страницу сервера в браузере, остаётся единственным путём[^10][^23].

## 3. Слои конфигурации и смысл «locked»

Документация v4 формулирует порядок в четыре слоя: значения по умолчанию, настройки из веб-интерфейса (хранятся в базе), файл конфигурации, переменные `IMMICH_CONFIG_*` — каждый перекрывает предыдущие по одному свойству[^3]. Релизные заметки дублируют это как «env > config file > web UI»[^1]. В коде слои собираются буквально в этом порядке через `mergeLayer`, и для каждого свойства хранится история источников[^7].

**Что значит «locked».** `isLocked` возвращает `true`, если последний источник свойства — не `Default` и не `Database`[^7]. Отсюда два следствия, которых не было в 3.4.x:

- `PUT /admin/config` с отличающимся значением заблокированного свойства отвечает 400 и перечисляет ключи: «Cannot update properties set by the config file or an environment variable: …»[^8];
- значение, запрятанное в базе под файлом или переменной, при сохранении не затирается: `updateConfig` для заблокированного свойства подставляет обратно то, что лежало в базе[^7][^21].

Тезис пул-реквеста #33634 звучит как раз об этом: «Allow saving config while a config file is in use. Only the properties the config file sets are locked, and a database value hidden by the file is kept»[^21]. Документация предупреждает о другом следствии смены модели: до v4 настройки из веб-интерфейса игнорировались, пока использовался файл, а теперь применяются ко всему, что файл не задаёт, — и советует проверить старые значения в админке[^3].

**Наблюдаемость.** В v4.0.0 появился `GET /admin/config/fields`: «Retrieve, for every configuration property, the effective value, every source that sets it (default, database, config file, or environment variable), and whether it can be changed»[^16]. Ответ строится из той же истории источников и добавляет имя переменной окружения для каждого ключа (`IMMICH_CONFIG_` + `snakeCase` пути в верхнем регистре)[^8][^7][^15]. В интерфейсе лок тоже виден, но поля дают ещё и историю источников — то, чего не покажет ни один экран настроек.

**Где ошибки фатальны, а где нет.** Невалидный файл конфигурации останавливает сервер и называет свойство: «Invalid config file immich-config.json: ffmpeg.crf=99: Too big: expected number to be <=51»[^3]. Невалидная переменная — тоже, с более длинным сообщением: «Invalid config environment variables: IMMICH_CONFIG_FFMPEG_CRF=99: …»[^6]. А вот невалидный слой из базы только логируется предупреждением «Ignoring invalid database config», и запуск продолжается[^7]. Неизвестная переменная `IMMICH_CONFIG_*` попадает в предупреждение, пустое значение игнорируется, списки принимаются как JSON-массив или через запятую, а список чисел — только как JSON[^6][^7]. Секретные ключи в тексте ошибки маскируются, а несекретные значения обрезаются до 100 символов[^7][^15].

**Откуда берётся значение переменной.** Окружение читается один раз при старте процесса и кэшируется, поэтому изменение переменной требует пересоздания контейнера, а не рестарта[^9][^6]. Документация добавляет: если запущено несколько контейнеров `immich-server` (например, отдельный microservices-воркер), одинаковые переменные должны получить все[^6]. Часть старых имён сохранена как deprecated-алиасы: `IMMICH_LOG_LEVEL` → `IMMICH_CONFIG_LOGGING_LEVEL`, `IMMICH_MACHINE_LEARNING_URL` → `IMMICH_CONFIG_MACHINE_LEARNING_URLS`, и они же пишут предупреждение на старте[^6][^15]. Отдельная деталь: наличие `IMMICH_LOG_LEVEL` дополнительно выставляет `IMMICH_CONFIG_LOGGING_ENABLED=true`[^9].

## 4. Восстановление входа: три двери и одна тихая

Потеря доступа к self-hosted сервису — не гипотетический сценарий: passkey живёт в конкретном authenticator'е, а пароль может быть отключён для всей установки[^1][^4]. В 4.0.0 путей возврата три, и ведут они себя по-разному.

**Пароль.** Документация разрешает администратору отключить вход по логину и паролю для всей установки и подчёркивает: «If OAuth Authentication is also disabled, no users will be able to login using any method. Changing this setting does not affect existing sessions, just new login attempts»[^4]. В коде это ровно одна проверка в `AuthService.login`: если `config.passwordLogin.enabled` равно `false`, возвращается `UnauthorizedException('Password login has been disabled')`[^20]. Про passkey-вход там нет ни слова — он проверяет только свой флаг[^10]. Значит фраза «no users will be able to login using any method» в документации устарела: после появления passkeys остаётся минимум один метод, который этой настройкой не выключается[^4][^10][^20].

**CLI.** Справочник серверных команд предлагает `immich-admin enable-password-login` и в разделе про пароль прямо пишет: «You can always use the Server CLI to re-enable password login»[^4][^5]. Реализация команды выглядит короче: `enablePasswordLogin()` читает конфигурацию, выставляет `config.passwordLogin.enabled = true` и вызывает `updateConfig`[^12][^33]. А `updateConfig` — это тот же слойный код, который для заблокированного свойства сохраняет только значение из базы и пропускает новое[^7]. Если `passwordLogin.enabled` зафиксирован файлом или переменной `IMMICH_CONFIG_PASSWORD_LOGIN_ENABLED`, команда напечатает «Password login has been enabled.» и не изменит итоговое значение[^12][^7]. Вывод из кода, не из запуска: проверять после CLI надо не вывод, а `GET /admin/config/fields` или реальную попытку входа[^16].

**Сброс администратора.** `immich-admin reset-admin-password` меняет пароль и спрашивает, инвалидировать ли существующие сессии[^5]. Passkey-credential'ы это не сносит: удаление и переименование passkey — отдельные операции API под правами `PasskeyDelete`/`PasskeyUpdate`, а регистрация нового passkey требует именно сессии, а не API-ключа[^13][^10]. Для passkey в списке CLI-команд `immich-admin` вообще нет ни одного пункта[^5].

Отдельная неприятность: операции над passkey проверяются как владельческие — `Permission.PasskeyRead`, `PasskeyUpdate` и `PasskeyDelete` ведут к `access.passkey.checkOwnerAccess(auth.user.id, ids)`, и обхода для администратора в этой ветке нет[^34][^13]. То есть администратор не может снести потерянный passkey другого пользователя через API: остаётся `reset-admin-password` для своей учётной записи или ручная правка базы[^5][^34].

## 5. Секреты в переменных окружения: что даёт и чего не даёт

Пул-реквест, описанный в заметках к 4.0.0, формулирует мотивацию прямо: «This is particularly helpful for passing secrets to Immich», и приводит пример `IMMICH_CONFIG_NOTIFICATIONS_APPRISE_PASSWORD`[^1]. Секретных ключей в коде ровно три: `oauth.clientSecret`, `notifications.smtp.transport.password`, `notifications.apprise.password`; именно они маскируются как `****`, если значение не прошло валидацию на старте[^15][^7]. Это полезное свойство: сообщение об ошибке больше не выкладывает пароль в лог.

Дальше начинаются ограничения, которые стоит понимать до того, как окружение используют как хранилище секретов. Документация Docker про secrets в Compose говорит прямым текстом: «If you're injecting passwords and API keys as environment variables, you risk unintentional information exposure» и «Environment variables are often available to all processes, and it can be difficult to track access. They can also be printed in logs when debugging errors without your knowledge»[^29]. Immich не исключение: значение переменной живёт в конфигурации контейнера, а ротация требует пересоздания контейнера, потому что окружение кэшируется на старте процесса[^9][^6]. Плюс рассинхрон между воркерами: `api` и `microservices` читают свои копии окружения, и если секрет задан только одному контейнеру, второй будет работать со старым значением или с пустым[^6].

Что закрывает новый слой на самом деле: разложение «постоянные настройки — в файл и git, секреты — в окружение» работает только при честном разделении на стороне потребителя. Если `notifications.apprise.password` приходит переменной, а адрес Apprise-сервера — из интерфейса, то локальное поле пароля станет недоступно для правки (`isLocked`), и администратор увидит только имя переменной, а не значение[^7][^8][^15].

## Дискуссионные вопросы и противоречия

**Документация против кода: «никаким методом».** Справочник по системным настройкам утверждает, что при отключённых пароле и OAuth войти нельзя никак[^4]. Код 4.0.0 проверяет пароль в `AuthService.login`, а passkey — отдельно и независимо, по `passkey.enabled`[^20][^10]. Обе позиции опираются на официальные материалы проекта; расхождение объясняется порядком обновления текста: passkeys описаны в релизных заметках, но не попали в раздел про блокировку входа[^1][^4]. Практическое чтение: считать, что «сервер заперт полностью», нельзя без проверки флага passkeys.

**Исправление 500 против закрытого issue.** Issue #34277 описывает падение с `TypeError: Invalid URL` при вводе домена без схемы; PR #34286 объясняет механизм (Zod v4 продолжает выполнять refine-проверки после провала `z.url()`) и вводит `parseUrl()`[^25][^26]. Issue закрыт 21 декабря 2026, а в теге v4.0.1 небезопасные `new URL(domain)` остались[^30]. Возможны две трактовки: закрытие «исправлено иначе» (например, не в этих строках) или «ошибка ввода»; проверка на живом сервере не выполнялась, поэтому вывод остаётся неопределённым[^25].

**Мобильные passkeys: браузер вместо нативного API.** Нативный путь с зашитым в код RP ID и Android-отпечатками сертификатов удалён в 4.0.0[^17][^24], а мобильный вход теперь открывает `/auth/passkey` в системном браузере и обменивает одноразовый код через `/auth/exchange`[^23]. Побочный эффект виден в issue #34231: при входе через прокси с пользовательскими заголовками мобильный сценарий их не пробрасывает, хотя вход по паролю их использовал[^27]. Выбор понятен (домен сервера становится RP ID, и credential'ы привязаны к нему), но он переносит часть доверия на браузер пользователя[^23][^28].

**Смена значения по умолчанию не объявлена.** Ни релизные заметки, ни миграционный гайд не сообщают, что `passkey.enabled` меняет значение по умолчанию с `false` на `true` и что принудительный сброс убран[^1][^2]. Это утверждение получено сравнением файлов тегов: `config.dto.ts` и `utils/config.ts` в v3.4.3 против v4.0.0[^18][^19][^11][^7]. Возможно, авторы считали passkeys «новой функцией 4.0» и не описывали переход — но для обновляющегося сервера это именно переход.

## Недостаточность данных

Открытыми остались два вопроса. Первый — воспроизводится ли до сих пор падение `TypeError: Invalid URL` на домене без схемы: и в v4.0.0, и в v4.0.1 проверки `.refine()` и `.superRefine()` вызывают `new URL()` без перехвата исключения, issue #34277 закрыт 21 декабря 2026 без видимой привязки к коммиту, а более позднего тега на дату обзора нет — ни подтвердить исправление, ни воспроизвести ошибку без запуска контейнера нельзя[^25][^30]. Второй — поведение восстановления на живом сервере: ветка `immich-admin enable-password-login` разобрана по коду, но не измерена, и что именно вернёт `GET /admin/config/fields` после неё, не проверялось[^7][^12][^16]. Контейнер v4.0.0 не поднимался, вход по passkey не выполнялся, поэтому все утверждения о поведении остаются утверждениями из исходного кода[^10][^13]. Отдельно проверено, что среди последних десяти опубликованных security advisory проекта нет записи о passkeys — это характеристика видимой части реестра, а не доказательство отсутствия проблем[^31].

## Заключение: чеклист перед обновлением

1. **Решить для себя, нужен ли passkey-вход.** Если нет — выставить `passkey.enabled = false` там, где значение нельзя потерять: в файле конфигурации или переменной, а не только в интерфейсе, и проверить результат в `GET /admin/config/fields`[^3][^7][^16].
2. **Задать `passkey.domain` заранее**, с полной `https`-схемой и без пути[^11]. Пока домен пуст, `rpId` берётся из заголовка `Origin`, и переезд между именами хостов ломает уже зарегистрированные проходы[^10][^28].
3. **Проверить `additionalDomains` как полные origin'ы**: основной домен сверяется по hostname, дополнительные — по origin целиком, и основной нельзя дублировать в списке[^10][^11].
4. **Помнить, что CLI не переспорит окружение.** При зафиксированном `passwordLogin.enabled` команда `enable-password-login` напечатает успех и не даст эффекта — держать запасной путь через удаление переменной и пересоздание контейнера[^6][^7][^12].
5. **Не считать окружение тайником.** Секреты в переменных доступны всем процессам и попадают в дистрибутивы вывода, а ротация требует пересоздания контейнера; ключи `oauth.clientSecret`, `notifications.smtp.transport.password`, `notifications.apprise.password` хотя бы маскируются в ошибках старта[^7][^9][^15][^29].
6. **Не полагаться на старые сохранённые значения.** После v4 настройки из интерфейса применяются ко всему, что файл не задаёт, — стоит перепроверить старые поля, которые раньше тихо игнорировались[^3][^21].

## Quality Metrics

| Metric | Value |
|--------|-------|
| Sources found | 71 |
| Sources read | 34 |
| Sources cited | 34 |
| Found unit | distinct works; raw/blob copies of one file counted once |
| Academic sources | 1 |
| Official/documentation | 8 |
| Project source code (pinned tags) | 18 |
| GitHub issues and pull requests | 7 |
| Industry reports | 0 |
| News/journalism | 0 |
| Blog/forum | 0 |
| Citation coverage | 94% |
| Counter-arguments searched | Yes |
| Research rounds | 3 |
| Questions emerged | 5 |
| Questions resolved | 3 |
| Questions insufficient data | 2 |

[^1]: Immich. "v4.0.0." GitHub Releases, 18 December 2026. https://github.com/immich-app/immich/releases/tag/v4.0.0
[^2]: Immich Team. "Migrating to v4." Immich Blog, 17 December 2026. https://immich.app/blog/v4-migration
[^3]: Immich. "Config file." Immich Documentation. https://docs.immich.app/install/config-file/
[^4]: Immich. "System settings." Immich Documentation. https://docs.immich.app/administration/system-settings
[^5]: Immich. "Server commands." Immich Documentation. https://docs.immich.app/administration/server-commands/
[^6]: Immich. "Environment variables." docs/docs/install/environment-variables.md, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/docs/docs/install/environment-variables.md
[^7]: Immich. "server/src/utils/config.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/utils/config.ts
[^8]: Immich. "server/src/services/system-config.service.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/services/system-config.service.ts
[^9]: Immich. "server/src/repositories/config.repository.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/repositories/config.repository.ts
[^10]: Immich. "server/src/services/passkey.service.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/services/passkey.service.ts
[^11]: Immich. "server/src/dtos/config.dto.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/dtos/config.dto.ts
[^12]: Immich. "server/src/services/cli.service.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/services/cli.service.ts
[^13]: Immich. "server/src/controllers/passkey.controller.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/controllers/passkey.controller.ts
[^14]: Immich. "server/src/controllers/app.controller.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/controllers/app.controller.ts
[^15]: Immich. "server/src/constants.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/constants.ts
[^16]: Immich. "server/src/controllers/config-admin.controller.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/controllers/config-admin.controller.ts
[^17]: Immich. "server/src/services/passkey.service.ts." immich-app/immich, tag v3.4.3. https://github.com/immich-app/immich/blob/v3.4.3/server/src/services/passkey.service.ts
[^18]: Immich. "server/src/dtos/config.dto.ts." immich-app/immich, tag v3.4.3. https://github.com/immich-app/immich/blob/v3.4.3/server/src/dtos/config.dto.ts
[^19]: Immich. "server/src/utils/config.ts." immich-app/immich, tag v3.4.3. https://github.com/immich-app/immich/blob/v3.4.3/server/src/utils/config.ts
[^20]: Immich. "server/src/services/auth.service.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/services/auth.service.ts
[^21]: jrasm91. "feat(server): per-property config locks." Pull request #33634, immich-app/immich. https://github.com/immich-app/immich/pull/33634
[^22]: jrasm91. "fix(server): disable passkeys." Pull request #33133, immich-app/immich, 9 November 2026. https://github.com/immich-app/immich/pull/33133
[^23]: santoshakil. "feat(mobile): passkeys through the server's web page." Pull request #33453, immich-app/immich. https://github.com/immich-app/immich/pull/33453
[^24]: "chore: remove the native passkey code." Pull request #34118, immich-app/immich. https://github.com/immich-app/immich/pull/34118
[^25]: "Zod validation error when setting passkey domain." Issue #34277, immich-app/immich. https://github.com/immich-app/immich/issues/34277
[^26]: "fix(server): guard URL parsing in passkey config validation." Pull request #34286, immich-app/immich. https://github.com/immich-app/immich/pull/34286
[^27]: "Immich Mobile App Passkey auth doesn't forward custom proxy headers for instances behind reverse proxies." Issue #34231, immich-app/immich. https://github.com/immich-app/immich/issues/34231
[^28]: W3C. "Web Authentication: An API for accessing Public Key Credentials Level 3." W3C Recommendation, 25 August 2026. https://www.w3.org/TR/webauthn-3/
[^29]: Docker. "Manage secrets securely in Docker Compose." Docker Docs. https://docs.docker.com/compose/how-tos/use-secrets/
[^30]: Immich. "server/src/dtos/config.dto.ts." immich-app/immich, tag v4.0.1. https://github.com/immich-app/immich/blob/v4.0.1/server/src/dtos/config.dto.ts
[^31]: Immich. "Security advisories." immich-app/immich. https://github.com/immich-app/immich/security/advisories
[^32]: Immich. "server/src/services/passkey.service.ts." immich-app/immich, tag v3.4.0. https://github.com/immich-app/immich/blob/v3.4.0/server/src/services/passkey.service.ts
[^33]: Immich. "server/src/commands/password-login.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/commands/password-login.ts
[^34]: Immich. "server/src/utils/access.ts." immich-app/immich, tag v4.0.0. https://github.com/immich-app/immich/blob/v4.0.0/server/src/utils/access.ts
