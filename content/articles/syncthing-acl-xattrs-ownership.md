---
title: "Syncthing и POSIX ACL: почему одинаковые байты не дают одинакового доступа"
date: 2026-12-11T09:41:18+03:00
description: "Что Syncthing переносит в mode bits, UID/GID и xattrs, почему Ignore Permissions не запрещает chmod и как проверить доступ на принимающем узле."
showToc: true
tocOpen: true
---

## Аннотация

У файла на двух узлах могут совпасть хеш и `0660`, а открыть его сможет разный круг пользователей. В Linux тройка `rw-` для группы при расширенном POSIX ACL показывает маску, а не права группы-владельца. Syncthing может перенести такую маску как mode bits, не перенести сам ACL либо записать ACL с числовыми ID, которые на другом узле относятся к другим людям. И даже `Ignore Permissions` не выключает служебные `chmod` родительского каталога.[^4][^7][^11][^19][^24][^25]

Данные на **2026-12-11**. Допущение: два доверенных узла Linux, обычная папка Syncthing без receive encryption, пользовательский доступ через файловую систему. Срез — **v2.2.0**, последний стабильный релиз от 8 декабря; v2.1.7 от 21 октября оставим как версию декабрьского отчёта по fnOS, а не как текущую. В качестве примера Linux берём код ядра v6.18; выводы о NAS с нестандартными ACL и сетевых ФС ограничены документацией и публичными отчётами. Собственного стенда нет.[^1][^2][^3][^11][^31]

## Введение

**Что должно совпасть, чтобы пользователь после синхронизации мог сделать то же самое с файлом?** Разделим четыре проверки: байты, mode bits, владелец и группа, фактические разрешения. Первые три можно сравнить по объекту. Последняя зависит ещё и от состава групп процесса, разрешений на каталогах по пути и от того, как принимающая ФС представляет ACL. В прежнем обзоре Syncthing разбирались индекс, удаления и история версий; здесь рассматривается доступ к уже полученной редакции.[^4][^7][^32][^34]

## 1. Что скрывается за одинаковым `0660`

На Linux POSIX ACL добавляет к владельцу, группе-владельцу и остальным именованные записи пользователей и групп. `ACL_MASK` задаёт потолок для именованных записей и группы-владельца. Права владельца и `other` эта маска не ограничивает. Наличие слова POSIX в названии не делает Linux-модель межплатформенным стандартом: в исторической статье автора реализации описан проект POSIX.1e, не принятый как стандарт.[^4][^5]

> If the ACL has an ACL_MASK entry, the group permissions correspond to the permissions of the ACL_MASK entry.[^4]

Допустим, у `report.txt` есть `user::rw-`, `user:1201:rw-`, `group::---`, `mask::rw-`, `other::---`. При таком ACL `stat` покажет `0660`: середина берётся из маски. Пусть на обоих узлах пользователь `1201` не входит в группу-владельца, второй пользователь в неё входит, ни один не владеет файлом и обоим доступен путь. На источнике файл прочитает только первый из них благодаря именной записи. Реплика без расширенного ACL и с тем же `0660` даёт `rw-` группе-владельцу, но не `1201`: первый теряет доступ, второй его получает. Это вывод из алгоритма проверки, а не результат прогона Syncthing.[^4][^5][^34]

Linux обслуживает access ACL и default ACL через `system.posix_acl_access` и `system.posix_acl_default`. Первый относится к самому объекту, второй применяют при создании потомков каталога. Синхронизация default ACL каталога сама по себе не меняет ACL уже существующих потомков. И наоборот: восстановление ACL на существующих файлах не сообщает, что получит следующий файл. Эти две проверки нужны даже на двух одинаково настроенных ext4.[^4][^6][^11][^29]

## 2. Что пересылается и где меняется смысл

В BEP `permissions` и `no_permissions` отделены от `platform`: в `UnixData` есть UID/GID и, когда известны, имена владельца и группы. А запись `Xattr` — это `name` и `bytes value`, без сведений об учётных записях внутри значения. В шаблоне настроек релиза режим по умолчанию не игнорируется, а `sendOwnership`, `syncOwnership`, `sendXattrs` и `syncXattrs` выключены. В типовой схеме «источник → получатель» включают соответствующий `send*` на первом и `sync*` на втором. При этом `sync*` тоже включает локальное сканирование этого класса метаданных: не стоит читать названия галочек как запрет сканировать на принимающей стороне.[^7][^8][^9]

`syncOwnership` сначала ищет локальное имя владельца или группы, затем использует переданный числовой ID, если поиск не удался. Запись **внутри ACL** этим путём не проходит: Syncthing передаёт байты xattr, а ядро Linux v6.18 декодирует именованные записи по числовому `e_id` в соответствующем пространстве идентификаторов. Поэтому даже успешное сопоставление владельца по имени при разных числовых UID не исправляет именованные ACL. Если `1201` на одном узле принадлежит бухгалтеру, а на втором — сервисной учётной записи, проверять нужно обе стороны сопоставления, а в контейнере ещё и `uid_map`/`gid_map` процесса.[^7][^10][^11][^12]

FAQ перечисляет POSIX и NFS ACL именно как часть xattrs, а документ `syncXattrs` говорит, что они разделены по ОС. Код v2.2.0 на Linux выбирает Linux-ветку `PlatformData`, не превращает Darwin-атрибут в Linux ACL. Два Linux-узла проходят эту проверку формата, но это ничего не говорит о поддержке конкретного атрибута на томе назначения. В частности, у фильтра первый подходящий шаблон выигрывает, без правил разрешено всё, а добавление правил меняет поведение для несовпавших имён на запрет. На стороне чтения код ещё проверяет ограничения размера; лишний атрибут может быть пропущен без ошибки синхронизации файла.[^13][^14][^15][^16][^17][^18]

В v2.2.0 применение xattrs — не безусловное слияние с локальными: `SetXattr` читает текущий набор с фильтром и удаляет видимые в нём атрибуты, которых нет во входном наборе. Затем записывает отличающиеся входящие значения. Здесь важна асимметрия: Linux-путь не повторяет `Permit` для каждого входящего значения непосредственно перед записью. Поэтому фильтр на получателе нельзя считать единственным запретом на установку атрибута. Отсутствие входящего ACL при включённом `syncXattrs` тоже не означает «оставить локальный как есть» — проверяйте, какой набор передал отправитель и какой ACL появился после применения.[^16][^18][^19]

## 3. Что происходит на диске при получении

Для обычной замены файла Syncthing пишет во временный файл, затем `performFinish` применяет полученный режим, если его не велено игнорировать, и вызывает `setPlatformData`: сначала xattrs, затем владельца и группу. Только после обработки старого объекта он переносит временный файл на конечный путь и ставит обновление индекса в очередь. Это другой объект по тому же имени, а не запись новых байтов в уже существующий inode. Однако есть и ветка обновления только метаданных: `shortcutFile` работает с существующим объектом. Для нового каталога порядок иной: `mkdir` → метаданные → условный заключительный `chmod`; переносить вывод о порядке для файла на каталог нельзя.[^19][^22][^23]

Отсюда два разных сценария при локальной политике прав. `Ignore Permissions` означает «не применять переданные mode bits», а не «скопировать ACL старого файла на новый». Для новой временной копии в этом режиме код запрашивает `0666`; в Linux default ACL родителя участвует в создании объекта и ограничивается запрошенным режимом, а без default ACL действует umask. Наследование не возвращает ручное исключение со старого файла. При включённом `syncXattrs` только что унаследованный access ACL может быть удалён, если он виден через фильтр, но отсутствует во входном наборе; установка входящего access ACL может изменить mode bits даже при `Ignore Permissions`. Вариант `copyOwnershipFromParent` меняет владельца и группу, но сам по себе не копирует с родителя именованные ACL.[^8][^11][^18][^19][^20][^21]

Не все отказы выглядят одинаково. В `setPlatformData` код отдельно пропускает `fs.ErrXattrsNotSupported`, но возвращает другую ошибку, полученную от `SetXattr`; в Linux-реализации ошибки системных вызовов оборачиваются и возвращаются. Если запись атрибута или смена владельца не удалась на этапе подготовки временного файла, `performFinish` возвращает `setting metadata` до замены. Не следует лечить любой отказ запуском от root: возможность менять владельца (`CAP_CHOWN` на Linux) и правила доступа к xattr — разные условия, а расширение привилегий не исправляет неправильное сопоставление идентификаторов.[^6][^10][^18][^19][^36]

## 4. Почему `Ignore Permissions` не спасает от любого `chmod`

`inWritableDir` смотрит на наличие бита записи **для владельца** `0200`, а не спрашивает, может ли текущий процесс записать в каталог по именованному ACL. При отсутствии бита функция пытается добавить `0700` к режиму родителя, выполняет операцию и при успешном первом `chmod` пытается вернуть сохранённый mode. Этот путь участвует, например, в открытии временного файла. В самой функции `ignorePerms` меняет уровень сообщения при ошибке восстановления, но не запрещает первый `chmod`. Есть и второй путь: `withPreparedTarget` при том же условии пробует `0755` перед rename, а после пытается восстановить прежний mode даже в случае ошибки первого `chmod`. Ошибки обоих вызовов он не возвращает.[^20][^24][^25]

В открытом #10971 от **1 декабря 2026 года** автор описывает fnOS с `trimacl`: на v2.1.7 `Ignore Permissions` был включён, перенос владельца и xattrs выключен, но синхронизация периодически останавливалась с отказом в доступе. В ручной проверке каталог имел `000` до и после `chmod`, однако чтение и запись после возврата режима пропали. Оба приведённых служебных пути совпадают в исходниках v2.1.7 и v2.2.0. Это подтверждает наличие механизма, который меняет mode, но не показывает, какой именно системный вызов сработал на fnOS и повторяется ли там отказ на v2.2.0. Трассировки в отчёте нет. Возврат числа `000` нельзя считать доказательством возврата состояния ACL.[^3][^24][^25][^26][^27]

## 5. Дискуссионные вопросы и противоречия

**«ACL синхронизируются» против «ACL потерялись».** В #9475 описан вполне конкретный случай: при переносе одного mode `0770` без ACL получатель принимает маску за права группы-владельца. FAQ отвечает про другой набор условий: ACL переносится в составе xattrs, насколько это позволяет ФС. Эти утверждения совместимы. Поверхность настройки действительно позволяет перенести ACL между совместимыми Linux-томами; из этого не следует, что получатель восстановит политику, заданную только именами пользователей или только локальными исключениями.[^4][^11][^13][^18][^28]

**«На обоих концах Linux» против «на обоих концах одинаковая ФС».** В Linux v6.18 поддержка POSIX ACL у ext4 зависит от отдельной опции ядра. На VFAT представление владельца и группы задаётся при монтировании, а для каталога и файла можно задать разные маски; это не персональный UID/GID исходного объекта. В CIFS опция `cifsacl` позволяет представить mode по Windows ACL, а возможность работы с POSIX ACL документация описывает отдельно. Сравнивать только результат `stat` на локальном ext4 и сетевом mount недостаточно: сначала выясните, где реально проверяется доступ и какая модель породила показанные биты.[^29][^30][^31]

## 6. Как принять реплику до переноса рабочей папки

Сначала выберите один из двух контрактов. Если копируете правила с источника, согласуйте имена и числовые ID, явно настройте отправку и применение метаданных и проверьте доступ и отказ для каждой роли. Если политики разные, не принимайте xattrs с ACL источника: назначайте права на каждом узле отдельно, через default ACL каталогов либо локальное назначение прав после получения. Проверяйте файл после его **замены**, а не только после первой загрузки. Применение `setfacl` по умолчанию пересчитывает маску, если она не указана явно: изменение именованной записи может менять наблюдаемый режим. Экспериментировать с масками лучше вне рабочих данных.[^4][^10][^18][^19][^21][^35]

Для приёмки достаточно изолированного дерева: файл с именованным пользователем, каталог с default ACL и учётная запись, которой доступ должен быть запрещён. На обоих узлах отдельно сравните хеши, числовые UID/GID и mode, затем `getfacl -n` для файла, каталога и важных родителей. Проверьте чтение, запись и создание потомка от имени предполагаемого потребителя, а не самого демона; для обхода каталогов нужно разрешение поиска по всему пути. Повторите проверки после замены файла свежей редакцией и создания нового потомка. Счётчики `inSync*` и нулевые `need*` показывают равенство по версии кластера, а не то, что эти операции разрешены нужному процессу.[^4][^19][^22][^32][^33][^34]

Одинаковый вывод `getfacl -n` — повод перейти от сравнения списков к сравнению пользователей, а не закончить проверку. И наоборот, разница в цифрах ещё не доказывает ошибку, если права на узлах назначаются локально: проверяйте, что локальные ID соответствуют нужным ролям. Сохраните отдельно ожидаемые права на каталог и на потомка: тот факт, что пользователь открывает уже существующий файл, не показывает ни возможности создать рядом новый, ни прав, с которыми файл появится.[^4][^12][^21][^33][^34]

## Недостаточность данных

Публичные отчёты не дают частоты отказов на разных версиях fnOS и не подтверждают причинную цепочку syscall для #10971. Не установлено и то, какие ACL конкретный CIFS-сервер сохранит при своём сочетании mount options и серверной конфигурации. Для первого вопроса нужен прогон на изолированном каталоге целевой версии NAS с трассировкой и сравнением ACL, для второго — эталон доступа на самом сервере и на смонтированном пути. Совпадение исходников двух функций не заменяет эти проверки.[^3][^24][^25][^26][^27][^31]

## Заключение

Принимайте реплику по двум результатам: байты совпали и нужные пользователи действительно могут (или не могут) выполнить операцию. Перенос mode без ACL может расширить доступ, перенос ACL без согласования ID — назначить его другому пользователю. При локальной политике проверяйте поведение после получения новой версии: даже с `Ignore Permissions` итог зависит от создания временного объекта, default ACL и служебных правок его родителя. По fnOS подтверждён код, а не воспроизведение проблемы на новой версии.[^3][^4][^11][^19][^20][^24][^25]

## Quality Metrics

| Metric | Value |
|---|---|
| Sources found | 44 |
| Sources read | 36 |
| Sources cited | 36 |
| Academic sources | 1 |
| Official/documentation and tagged source code | 33 |
| Issue reports | 2 |
| Citation coverage | 100% (23/23) |
| Main text words | 1853 |
| Counter-arguments searched | Yes |
| Research rounds | 3: версия и документация; цепочка приёма; сопоставление ACL и ФС |
| Unresolved | Трассировка fnOS и поведение конкретного CIFS-сервера |

[^1]: Syncthing Authors. «Release v2.2.0». 8 декабря 2026. https://github.com/syncthing/syncthing/releases/tag/v2.2.0
[^2]: Syncthing Authors. «Release v2.1.7». 21 октября 2026. https://github.com/syncthing/syncthing/releases/tag/v2.1.7
[^3]: Syncthing issue tracker. «Directory ACL permissions repeatedly become invalid during synchronization on fnOS». issue #10971, 1 декабря 2026. https://github.com/syncthing/syncthing/issues/10971
[^4]: acl project. «acl(5) — Access Control Lists». Debian bookworm, acl 2.3.1-3. https://manpages.debian.org/bookworm/acl/acl.5.en.html
[^5]: Andreas Grünbacher. «POSIX Access Control Lists on Linux». USENIX, 2003. https://www.usenix.org/legacy/event/usenix03/tech/freenix03/full_papers/gruenbacher/gruenbacher_html/main.html
[^6]: Linux man-pages. «xattr(7) — Extended attributes». Debian bookworm. https://manpages.debian.org/bookworm/manpages/xattr.7.en.html
[^7]: Syncthing Authors. «proto/bep/bep.proto». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/proto/bep/bep.proto
[^8]: Syncthing Authors. «man/syncthing-config.5». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/man/syncthing-config.5
[^9]: Syncthing Authors. «lib/model/folder.go». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/lib/model/folder.go
[^10]: Syncthing Authors. «syncOwnership». Syncthing documentation. https://docs.syncthing.net/advanced/folder-sync-ownership.html
[^11]: Linux kernel contributors. «fs/posix_acl.c». Linux v6.18. https://github.com/torvalds/linux/blob/v6.18/fs/posix_acl.c
[^12]: Linux man-pages. «user_namespaces(7) — overview of Linux user namespaces». Debian bookworm. https://manpages.debian.org/bookworm/manpages/user_namespaces.7.en.html
[^13]: Syncthing Authors. «FAQ». Syncthing documentation. https://docs.syncthing.net/users/faq.html
[^14]: Syncthing Authors. «syncXattrs». Syncthing documentation. https://docs.syncthing.net/advanced/folder-sync-xattrs.html
[^15]: Syncthing Authors. «lib/protocol/bep_fileinfo.go». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/lib/protocol/bep_fileinfo.go
[^16]: Syncthing Authors. «xattrFilter». Syncthing documentation. https://docs.syncthing.net/advanced/folder-xattr-filter.html
[^17]: Syncthing Authors. «lib/fs/basicfs_xattr_linuxish.go». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/lib/fs/basicfs_xattr_linuxish.go
[^18]: Syncthing Authors. «lib/fs/basicfs_xattr_unix.go». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/lib/fs/basicfs_xattr_unix.go
[^19]: Syncthing Authors. «lib/model/folder_sendrecv.go». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/lib/model/folder_sendrecv.go
[^20]: Syncthing Authors. «lib/model/sharedpullerstate.go». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/lib/model/sharedpullerstate.go
[^21]: Linux man-pages. «umask(2) — set file mode creation mask». Debian bookworm. https://manpages.debian.org/bookworm/manpages-dev/umask.2.en.html
[^22]: Syncthing Authors. «Understanding Synchronization». Syncthing documentation. https://docs.syncthing.net/users/syncing.html
[^23]: Linux man-pages. «rename(2) — change the name or location of a file». Debian bookworm. https://manpages.debian.org/bookworm/manpages-dev/rename.2.en.html
[^24]: Syncthing Authors. «lib/model/util.go». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/lib/model/util.go
[^25]: Syncthing Authors. «lib/osutil/osutil.go». v2.2.0. https://github.com/syncthing/syncthing/blob/v2.2.0/lib/osutil/osutil.go
[^26]: Syncthing Authors. «lib/model/util.go». v2.1.7. https://github.com/syncthing/syncthing/blob/v2.1.7/lib/model/util.go
[^27]: Syncthing Authors. «lib/osutil/osutil.go». v2.1.7. https://github.com/syncthing/syncthing/blob/v2.1.7/lib/osutil/osutil.go
[^28]: Syncthing issue tracker. «Support workflows making use of POSIX ACLs». issue #9475, 17 марта 2024. https://github.com/syncthing/syncthing/issues/9475
[^29]: Linux kernel contributors. «fs/ext4/Kconfig». Linux v6.18. https://github.com/torvalds/linux/blob/v6.18/fs/ext4/Kconfig
[^30]: Linux kernel contributors. «VFAT». Linux v6.18. https://docs.kernel.org/6.18/filesystems/vfat.html
[^31]: Linux kernel contributors. «Usage». Linux v6.18, CIFS. https://docs.kernel.org/6.18/admin-guide/cifs/usage.html
[^32]: Syncthing Authors. «GET /rest/db/status». Syncthing documentation. https://docs.syncthing.net/rest/db-status-get.html
[^33]: acl project. «getfacl(1) — get file access control lists». Debian bookworm, acl 2.3.1-3. https://manpages.debian.org/bookworm/acl/getfacl.1.en.html
[^34]: Linux man-pages. «path_resolution(7) — how a pathname is resolved to a file». Debian bookworm. https://manpages.debian.org/bookworm/manpages/path_resolution.7.en.html
[^35]: acl project. «setfacl(1) — set file access control lists». Debian bookworm, acl 2.3.1-3. https://manpages.debian.org/bookworm/acl/setfacl.1.en.html
[^36]: Linux man-pages. «chown(2) — change ownership of a file». Debian bookworm. https://manpages.debian.org/bookworm/manpages-dev/chown.2.en.html
