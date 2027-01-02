---
title: "Neovim LSP: почему правильный сервер подключается не к тому корню"
date: 2027-01-02T09:39:55+03:00
description: "Как Neovim 0.13 объединяет LSP-конфиги, выбирает корень для буфера и решает, запускать ли новый процесс: на примерах Lua, Go и смешанного TS/Deno-репозитория."
showToc: true
tocOpen: true
---

## Аннотация

Если `ts_ls` отображается в `:checkhealth vim.lsp`, это ещё не ответ на вопрос, какой клиент обслуживает текущий буфер. А правильный `root_dir` в конфиге не гарантирует, что только что запустился процесс с этим рабочим каталогом. Разбирать нужно по порядку: какой конфиг собрал редактор, разрешил ли он активацию для этого файла и какой экземпляр клиента в итоге был выбран.[^1][^2][^3][^4]

Данные на **2027-01-02**; срез — **Neovim v0.13.0** и **nvim-lspconfig v2.14.0**. Допущения: обычные именованные файлы локального checkout, native API `vim.lsp`, без конфигурационных надстроек; деревья в примерах синтетические. Это чтение руководств, кода и тестов на тегах, а не прогон реальных серверов.[^5][^1][^6][^7]

## Введение

Neovim 0.13 сделал ошибку выбора корня заметнее: для `cmd` в форме массива аргументов корень теперь по умолчанию служит ещё и рабочим каталогом дочернего процесса. Это изменение запуска, а не новое правило определения границ проекта. Более ранняя статья об LSP 3.18 разбирала контракт сообщений после выбора клиента; здесь вопрос начинается раньше: как при открытии файла в одном редакторе получить нужный workspace, не запустив лишний клиент и не унаследовав чужой контекст.[^1][^3][^8]

## 1. Сначала выясните, что именно было объединено

`nvim-lspconfig` не устарел как каталог конфигов. Пометка deprecated в его README относится к `require('lspconfig').…setup{}`, а не к `lsp/*.lua`, из которых встроенный клиент берёт команды и настройки серверов. Поэтому миграция состоит не в переписывании всех дефолтов в `init.lua`: можно оставить каталог и задавать только локальные отличия, добавляя их через native API.[^9][^10]

Порядок от слабого к сильному: `vim.lsp.config('*', …)`, обычные runtime-файлы `lsp/<name>.lua` в порядке поиска, поздние runtime-файлы (обычно `after/lsp/<name>.lua`), затем явная именованная конфигурация. В коде `after` не особый второй resolver: это часть порядка, возвращаемого `nvim_get_runtime_file`. Отсюда воспроизводимое объяснение жалобы #36540: пользовательский файл в обычном `lsp/` может быть прочитан раньше файла плагина и уступить ему поле `cmd`. Перенос в `after/lsp` или явный override меняет приоритет; переустановка бинарника — нет.[^1][^2][^9][^11]

Слово *merge* особенно обманчиво для `filetypes`, `cmd` и `root_markers`. В справке Lua: «Only |lua-dict| tables are merged recursively»; списки заменяются целиком. Если поверх каталожного списка задать `root_markers = { '.git' }`, старые маркеры не попадут в хвост. При этом таблица `settings` может унаследовать соседние ключи, а одноимённая функция `root_dir` не объединяется с другой функцией. Вызов `vim.lsp.config(name, patch)` наращивает именованные overrides; присваивание `vim.lsp.config[name] = table` заменяет их слой, но не удаляет автоматически конфиги из runtime или `'*'`.[^1][^2][^12][^13]

Если правка не видна, нужны две проверки, а не догадка по расположению файла: `:lua =vim.api.nvim_get_runtime_file('lsp/lua_ls.lua', true)` и `:lua =vim.lsp.config.lua_ls`. Первая показывает порядок источников, вторая — итоговые поля, включая `root_dir`, если он унаследован как функция. Исходник хранит результат для включённой конфигурации и инвалидирует его при записи через API. В #38302 описан исторический сбой порядка загрузки; само сообщение не доказывает, что этот баг воспроизводится в 0.13.0. Для проверки конфигурации разумно загрузить runtime плагина до `enable` и начать с новой сессии, если порядок менялся.[^1][^2][^14]

## 2. «Включён» не значит «обслуживает этот буфер»

`vim.lsp.enable()` регистрирует правила активации, не безусловный запуск. Внутренний обработчик `FileType` принимает обычные буферы и `help`, проверяет `filetypes` и валидность команды; если `cmd` — массив, первый элемент проверяется на исполнимость. Для `cmd`-функции на этом этапе проверяется тип функции, а не бинарник, который она выберет потом. Поэтому включённый конфиг для `typescript` не говорит ничего о файле с другим `filetype`, а успешная проверка `cmd`-функции не доказывает, что у неё получился запуск.[^1][^2][^6][^4]

У `root_dir = function(bufnr, on_dir)` есть три разных исхода. Вызов `on_dir(path)` передаёт конкретный корень. Если вообще не вызвать `on_dir`, старт для этого буфера не планируется — даже при `workspace_required = false`. Вызов `on_dir(nil)` планирует попытку старта: если есть `root_markers`, `start()` ещё попробует найти корень; если ни корня, ни непустых `workspace_folders` нет, `workspace_required = true` эту попытку остановит. Именно поэтому при переносе старого `root_pattern` нельзя автоматически считать, что `on_dir(nil)` значит «не запускать».[^1][^2][^10][^15]

Справка говорит, что `root_markers` не используется, когда определён `root_dir`. Это пригодное сокращение для строки и callback, передающего путь, но не полное описание точки ветвления. Перед передачей в `start()` исходная функция заменяется своим аргументом `on_dir`; проверяется уже получившееся значение. Если цель — изменить политику каталожного callback, добавления маркеров поверх него недостаточно. Пишите свой callback с явным решением, когда именно вызывать `on_dir`; если нужна только статическая политика, проверьте, что эффективная конфигурация не сохранила конкурирующую функцию.[^1][^2][^10]

## 3. Ближайший маркер — только среди равных

`{ 'go.work', 'go.mod', '.git' }` означает три поиска по предкам: сперва везде ищется `go.work`, только затем `go.mod`, затем `.git`. `{{ 'go.work', 'go.mod' }, '.git'}` означает один поиск ближайшего из двух Go-маркеров, а `.git` остаётся запасным. В дереве с `/work/repo/go.work` и `/work/repo/services/api/go.mod` первый набор для `/work/repo/services/api/main.go` даст `/work/repo`, второй — `/work/repo/services/api`. Проверка upstream `nested markers have equal priority` отдельно меняет порядок групп и ожидаемый каталог; это не эффект расстояния до текущей директории редактора.[^1][^16][^12][^17]

Тот же выбор виден у `lua_ls`: сначала группа `.emmyrc.json`, `.luarc.json`, `.luarc.jsonc`, затем группа линтеров и форматтеров, затем `.git`. Верхний `.luarc.json` выиграет у вложенного `stylua.toml`, хотя последний ближе к файлу. Если цель — анализировать каждую вложенную Lua-библиотеку отдельно, поместите в библиотеку маркер нужной группы или явно поменяйте порядок целиком. Просто добавить файл нижнего приоритета недостаточно.[^16][^17][^18]

В каталожном `gopls`, напротив, работает функция. Для обычного файла она предпочитает `go.work`, затем `go.mod`, затем `.git`. Для путей, распознанных как кеш модулей или стандартная библиотека, при наличии активных `gopls` она может вернуть корень последнего элемента списка клиентов: это выбор контекста проекта, а не поиск маркера рядом с зависимостью и не гарантия выбора последнего открытого проекта. И даже выбранный Neovim workspace не равен одной команде сборки: документация самого `gopls` описывает вывод отдельных сборочных контекстов по открытым файлам.[^2][^19][^20]

## 4. Почему TS и Deno могут оба решить, что файл их

В v2.14.0 `ts_ls` ищет ближайший lockfile менеджера пакетов из группы npm, Yarn, pnpm и Bun, а `.git` использует как запасной маркер. Он отказывается от запуска, если ближайший `deno.lock` строго ближе к файлу, чем выбранный проектный корень, или если найденный Deno config не дальше него. При отсутствии проектных и Deno-маркеров callback передаёт `vim.fn.getcwd()`: даже `workspace_required = true` не запретит запуск одиночного файла, потому что корень уже задан. `denols` определяет свой `project_root` иначе: его первая группа состоит из `deno.lock`, `deno.json`, `deno.jsonc`, с `.git` в запасе. При этом отдельный поиск `deno_root` сначала ищет `deno.json` по всем предкам и лишь затем `deno.jsonc`. Ни один из этих шагов не является глобальной блокировкой между двумя серверами.[^2][^16][^21][^22]

Возьмём `/work/repo/.git`, `/work/repo/deno.json`, `/work/repo/apps/web/package-lock.json` и `/work/repo/apps/web/src/index.ts`, без других маркеров. По исходнику настройки `denols` передадут `/work/repo`: найденный `deno.json` равен его собственному `project_root`. Настройки `ts_ls` передадут `/work/repo/apps/web`: верхний Deno config дальше его lockfile, отдельного `deno.lock` нет. Если обе конфигурации включены и серверы установлены и успешно инициализируются, один буфер может получить два клиента. Это прогноз по двум callback, а не наблюдение с живыми процессами.[^2][^21][^22]

Обратный крайний случай — каталог только с `deno.lock`, без Deno config, другого lockfile и родительских маркеров, кроме возможного `.git` выше. В функции `denols` собственный `project_root` совпадает с `deno_lock_root`, и строгое `>` оставляет `on_dir` невызванным. `ts_ls` тоже откажется: у него либо нет `project_root`, либо `.git` дальше. Добавление `deno.json` в нужном каталоге даёт `denols` ветку с `>=`, а явный локальный callback позволяет сформулировать иную политику без зависимости от этого совпадения. Это аргумент проверить случай «ни один клиент», а не только искать двойную активацию.[^16][^21][^22][^23]

Для смешанного репозитория сначала определите, кому принадлежит каждый участок дерева, а затем проверяйте оба callback на одних и тех же относительных путях. Например, если по правилам этого репозитория вложенный `apps/web` всегда принадлежит Node, одной правки `ts_ls` мало: в разобранном дереве он уже ведёт себя правильно. Ограничение нужно добавить со стороны `denols`: для файлов внутри `apps/web` не вызывать `on_dir`, а вне него сохранить предусмотренную политику. Обратный порядок проверок нужен для вложенного Deno-пакета внутри Node-проекта. Такое ограничение лучше держать локальным: рецепт для конкретного дерева не превращает любой `package.json` в универсальный признак Node.[^2][^21][^22][^26]

## 5. Какой клиент и какой каталог получились в итоге

При старте Neovim может взять существующий клиент. Реализация на теге проверяет имя и то, что клиент не остановлен; для непустого нового набора workspace folders каждый URI должен присутствовать у действующего клиента. Равенство наборов не требуется. Например, уже запущенный клиент с `[A, B]` может принять запрос с `[B]`, но `[B]` сам по себе не покрывает `[A, B]`. Для запроса без папок есть отдельная проверка: пустым должен быть набор, полученный из `client.config.workspace_folders or client.config.root_dir`, а не непосредственно из `client.workspace_folders`. Изменённый `cmd` или `settings` сами по себе не входят в этот предикат. Если нужно различать процессы по иному признаку, `reuse_client` — отдельное решение, которое не стоит смешивать с поиском маркера.[^1][^2][^24]

Не сравнивайте вывод `:pwd` с одним полем как с единственным «корнем». У редактора есть эффективный `cwd` (`:verbose pwd` также показывает область). У клиента есть `root_dir` и `workspace_folders`: явно заданные папки имеют приоритет для поля `workspaceFolders` при инициализации; `rootUri` и `rootPath` берутся из первой папки либо передаются как `null`. Наконец, у процесса есть рабочий каталог. В 0.13.0 для массива `cmd` он задаётся `cmd_cwd or root_dir`, а без обоих RPC запускает процесс без явного `cwd`. Upstream-тест отдельно проверяет все три случая. У `ts_ls` команда — функция, которая может выбрать исполнимый `node_modules/.bin/typescript-language-server` из выбранного root и запускает RPC без передачи `cwd` из конфига.[^3][^6][^22][^25][^8]

В проблемном буфере сохраните результаты `:set filetype? buftype?`, `:verbose pwd` и `:lua =vim.lsp.get_clients({bufnr = 0})`. Последняя команда по умолчанию не показывает ещё не инициализированных клиентов. Сравните `id`, `name`, `root_dir`, `workspace_folders` и форму `config.cmd`. Затем откройте `:checkhealth vim.lsp`: *Enabled Configurations* показывает правила, *Active Clients* — экземпляры. Чтобы сверить отправленный `initialize`, включите trace (`:lua vim.lsp.log.set_level('trace')`) **до** воспроизведения запуска, затем откройте `:log lsp` и верните прежний уровень логирования. Перед передачей журнала удалите пути и содержимое документов.[^1][^2][^3][^4][^25]

## Дискуссионные вопросы и противоречия

Руководство Deno описывает современные дефолты как защиту от совместного attach и предлагает раздельные `root_markers` плюс `workspace_required` для ручной настройки. Это разумная схема при простых деревьях и собственных статических конфигурациях; нельзя принять её за точное описание v2.14.0. Два callback используют разные наборы маркеров и относительно них сравнивают расстояние. Показательный контрпример — верхний `deno.json` и вложенный lockfile Node. Историческая жалоба #4129 сообщает о запуске `ts_ls` в Deno-проекте на другой редакции кода, но не показывает одновременный attach двух клиентов. Для диагностики приоритет имеет именно код загруженных конфигов.[^21][^22][^26][^27]

Перезапуск тоже двусмыслен. `:lsp restart` документирован для **работающего клиента**; реализация берёт `self.config` старого клиента и затем прикрепляет его прежние буферы. Это не то же самое, что заново разрешить runtime-слои и корень для каждого буфера. Если менялись эти правила, проще повторить открытие файлов в чистой сессии; для управляемого native-клиента можно выключить и снова включить конфиг, дождавшись остановки старого процесса. Не сравнивайте результаты до и после правки, если это один и тот же экземпляр клиента.[^1][^2][^3]

## Недостаточность данных

Не проверялись симлинки между checkout, удалённые буферы, настройки конкретной сборки Neovim и то, как установленные версии серверов интерпретируют workspace после `initialize`. Исходник даёт ответ о решении клиента и исходных параметрах запроса, но не о составе индекса или границе конкретной операции rename на стороне сервера. Для проверки своей среды достаточно начать с двух файлов по разные стороны ожидаемой границы, записать клиентов и workspace folders, затем повторить с обратным порядком открытия. Если результаты отличаются, сначала сравните идентификаторы клиентов, прежде чем менять маркеры.[^2][^3][^20][^24]

## Заключение

Если клиента нет, начните с активации: тип буфера, эффективный конфиг, ветка `on_dir` и наличие workspace. Если клиент есть, но каталог неправильный, выпишите маркеры по группам или пройдите условия callback для конкретного пути. Если каталог правильный, а команда, диагностика или rename выглядят чужими, проверьте reuse, переданные `workspaceFolders` и форму `cmd`. Это три разных места для исправления; менять `.git` или `:cd` до их разделения значит подгонять дерево под симптом.[^1][^2][^3][^16]

## Quality Metrics

| Metric | Value |
|--------|-------|
| Sources found | 44 |
| Count units | Found: candidate URLs; read/cited: distinct documents |
| Sources read | 27 |
| Sources cited | 27 |
| Official/documentation | 20 |
| Blog/forum (public issue reports) | 7 |
| Academic sources | 0 |
| Industry reports | 0 |
| News/journalism | 0 |
| Citation coverage | 100% (24/24) |
| Words (main text) | 1852 |
| Counter-arguments searched | Yes |
| Research rounds | 3 |
| Questions emerged | 5 |
| Questions resolved | 4 |
| Questions insufficient data | 1 |

[^1]: Neovim. «LSP client/framework». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/runtime/doc/lsp.txt
[^2]: Neovim. «runtime/lua/vim/lsp.lua». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/runtime/lua/vim/lsp.lua
[^3]: Neovim. «runtime/lua/vim/lsp/client.lua». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/runtime/lua/vim/lsp/client.lua
[^4]: Neovim. «runtime/lua/vim/lsp/health.lua». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/runtime/lua/vim/lsp/health.lua
[^5]: Neovim. «Nvim v0.13.0». 9 декабря 2026. https://github.com/neovim/neovim/releases/tag/v0.13.0
[^6]: Neovim. «test/functional/plugin/lsp_spec.lua». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/test/functional/plugin/lsp_spec.lua
[^7]: nvim-lspconfig. «Release v2.14.0». 16 декабря 2026. https://github.com/neovim/nvim-lspconfig/releases/tag/v2.14.0
[^8]: Neovim. «Notable changes in Nvim 0.13». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/runtime/doc/news.txt
[^9]: nvim-lspconfig. «nvim-lspconfig». v2.14.0. https://raw.githubusercontent.com/neovim/nvim-lspconfig/v2.14.0/README.md
[^10]: nvim-lspconfig. «User-contributed configs for the Nvim LSP client». v2.14.0. https://raw.githubusercontent.com/neovim/nvim-lspconfig/v2.14.0/doc/lspconfig.txt
[^11]: Neovim. «LSP: user runtime lsp/foo.lua doesn't override cmd from plugin lsp/foo.lua». issue. https://github.com/neovim/neovim/issues/36540
[^12]: Neovim. «Lua engine». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/runtime/doc/lua.txt
[^13]: Neovim. «`lsp.config` merging semantics, `lsp.get_configs(name, callback)`». issue. https://github.com/neovim/neovim/issues/33577
[^14]: Neovim. «lsp: configs in `after/lsp` not properly merged with configs in `runtime` path». issue. https://github.com/neovim/neovim/issues/38302
[^15]: Neovim. «`vim.lsp.enable()`: `workspace_required`: do not launch LSP server if root dir not found (like `single_file_support=false` from nvim-lspconfig)». issue. https://github.com/neovim/neovim/issues/31762
[^16]: Neovim. «runtime/lua/vim/fs.lua». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/runtime/lua/vim/fs.lua
[^17]: Neovim. «test/functional/lua/fs_spec.lua». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/test/functional/lua/fs_spec.lua
[^18]: nvim-lspconfig. «lsp/lua_ls.lua». v2.14.0. https://raw.githubusercontent.com/neovim/nvim-lspconfig/v2.14.0/lsp/lua_ls.lua
[^19]: nvim-lspconfig. «lsp/gopls.lua». v2.14.0. https://raw.githubusercontent.com/neovim/nvim-lspconfig/v2.14.0/lsp/gopls.lua
[^20]: Go team. «Gopls: Setting up your workspace». проверено 2 января 2027. https://go.dev/gopls/workspace
[^21]: nvim-lspconfig. «lsp/denols.lua». v2.14.0. https://raw.githubusercontent.com/neovim/nvim-lspconfig/v2.14.0/lsp/denols.lua
[^22]: nvim-lspconfig. «lsp/ts_ls.lua». v2.14.0. https://raw.githubusercontent.com/neovim/nvim-lspconfig/v2.14.0/lsp/ts_ls.lua
[^23]: nvim-lspconfig. «denols cannot be used for single typescript». issue. https://github.com/neovim/nvim-lspconfig/issues/4492
[^24]: Neovim. «LSP: multi-root projects (multiple workspaceFolders)». issue. https://github.com/neovim/neovim/issues/34872
[^25]: Neovim. «Editing files (editing.txt)». v0.13.0. https://raw.githubusercontent.com/neovim/neovim/v0.13.0/runtime/doc/editing.txt
[^26]: Deno. «Set up your environment». проверено 2 января 2027. https://docs.deno.com/runtime/getting_started/setup_your_environment/
[^27]: nvim-lspconfig. «ts_ls starting in deno projects again». issue. https://github.com/neovim/nvim-lspconfig/issues/4129
