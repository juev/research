---
title: "OCI referrers и Harbor: переживут ли подпись и SBOM очистку реестра"
date: 2026-12-05T09:38:33+03:00
description: "Что Harbor 2.15.5 удаляет вместе с образом, почему подпись и SBOM могут не попасть в реплику и как проверить их по digest."
showToc: true
tocOpen: true
---

## Аннотация

После очистки или миграции образ может скачиваться по прежнему digest, а подпись и SBOM — больше не находиться. Возможно и обратное: Harbor удалил образ, но сгенерированный им SBOM остался без subject. Чтобы отличить эти случаи, проверяйте отдельно сам образ, обнаружение вложений, их читаемость и результат проверки подписи. Ни зелёный статус репликации, ни успешный pull образа не отвечают на все четыре вопроса.[^1][^16][^23][^28][^31]

Данные на **2026-12-05**. Допущение: self-hosted Harbor **v2.15.5**, образы закреплены по digest, часть приложений переезжает в другой OCI-реестр, а команда должна сохранить подписи Cosign и SBOM. Срез: OCI Image и Distribution Spec **v1.1.1**, Cosign **v3.1.6**, ORAS **v1.4.0**. Рассматриваем отдельные OCI-вложения, legacy-теги и attestations внутри image index. Это разбор спецификаций, исходников и опубликованных наблюдений, без своего прогона Harbor или GC.[^1][^2][^3][^9][^10][^12][^29][^30][^40]

## Введение: какой объект должен пережить очистку

У команды есть `registry.example.org/releases/app:stable`. Вчера тег указывал на один digest, сегодня на другой. Старый digest по-прежнему нужен для отката, подпись — для проверки перед развёртыванием, SBOM — для разбора инцидентов. Политика «оставить `stable`» защищает то, на что тег указывает сейчас; она не описывает срок хранения предыдущей сборки и всех документов к ней. Immutable-тег имеет другой смысл: он фиксирует конкретную пару «имя — артефакт» и не даст использовать то же имя как подвижный указатель.[^1][^13][^14]

В обзоре о воспроизводимых Go-бинарниках проверялось, как получить те же байты сборки. В материале о Btrfs — как доказать восстановимость реплики, в обзоре S3 — как проверять операции за общим названием API. Здесь вопрос другой: что надо унести из OCI-реестра, чтобы на новом месте проверялся **тот же релиз**, и при каких условиях Harbor 2.15.5 оставит или удалит связанные с ним записи.[^1][^2][^16][^18][^26]

## 1. Где находится связь между образом и SBOM

В OCI manifest вложения поле `subject` указывает на digest другого manifest. OCI Image Spec называет эту связь не частью дерева слоёв, а отдельным отношением:[^2]

> This value defines a weak association to a separate Merkle Directed Acyclic Graph (DAG) structure […]

Если скачать image manifest и пройти по `config`, `layers` и дочерним manifest из image index, получатся его зависимости. Подпись или внешний SBOM указывают в обратную сторону: их manifest ссылается на образ, а digest образа от добавления такого вложения не меняется. Поэтому одинаковый digest до и после переезда доказывает идентичность manifest, но не полноту набора документов, которые на него ссылаются.[^1][^2][^12]

Для обратного поиска OCI Distribution Spec задаёт `GET /v2/<name>/referrers/<digest>`. Он возвращает OCI image index из descriptors для того же repository, а не содержимое SBOM или bundle. Поддерживающий API реестр при обработанном push с `subject` должен вернуть `OCI-Subject`. На `404` при поиске клиент обязан попробовать индекс по схеме referrers tag, для `sha256` это `sha256-<hex>`. Тег содержит список descriptors, который ведёт клиент. Пустой ответ `200` сам по себе не запускает предписанный спецификацией fallback. При миграции со старого режима отдельно проверяйте, что ранее опубликованные через fallback вложения попали в выдачу нового API.[^1]

| Где опубликован документ | Где искать | Что не доказывает pull образа |
|---|---|---|
| OCI referrer с `subject` | Referrers API, при предусмотренном fallback — индекс `sha256-<hex>` | Что найден manifest вложения и скачиваются его blobs.[^1][^2] |
| Legacy Cosign | Отдельные digest-derived теги, например `sha256-<hex>.sig`, в согласованном repository | Что эти теги сохранились или что копировщик их вообще перечислял.[^11][^36][^40] |
| Attestation в image index BuildKit | Descendants исходного index, включая attestation manifests | Что перенесён именно целый index, а не только runnable manifest выбранной платформы.[^12][^29] |

BuildKit показывает, почему «найти SBOM» без уточнения формата — плохой тест. Его документация описывает attestation manifest как элемент корневого image index; при OCI artifact storage он также получает `subject`, указывающий на соответствующий platform manifest. Поиск referrers только у корневого digest не заменяет чтение самого index и проверку вложений конкретных platform digests. Не стоит сравнивать результаты `discover` на одном корне с числом SBOM во всей поставке.[^1][^12][^30]

## 2. Harbor видит вложение, но что именно он распознал

В Harbor 2.15.5 `subject` middleware на push регистрирует связь в модели accessory. При наличии `artifactType` берёт его, иначе смотрит на `config.mediaType`. Неизвестный тип остаётся общим `subject.accessory`. Обработчик Referrers API ищет записи по паре repository и subject digest, затем собирает descriptors из данных вложенных артефактов. Внутренний тип accessory, поле `artifactType` в OCI-ответе и семантика содержимого bundle — разные вещи.[^7][^8]

Изначальный повод для обзора, issue #22592, относится к **Harbor v2.14.0** и закрыт: автор видел bundle через Referrers API, а в Harbor тот оставался generic accessory. Поддержка типа `application/vnd.dev.sigstore.bundle.v0.3+json` вошла уже в **v2.15.0**, а не впервые в ноябрьский **v2.15.5**. В исходниках v2.15.5 это отдельная ветка классификации в `TypeCosignSignature`; для старого формата есть отдельный путь распознавания legacy-подписи. Это объясняет, почему старый скриншот с красным крестом не доказывает текущую несовместимость. Исторические записи после обновления всё равно стоит проверить на тестовом наборе, не выводя их состояние из обработки нового push.[^4][^5][^6][^7][^36]

У Cosign v3.1.6 новый bundle по умолчанию включён. Пути `sign` и `attest` используют один writer для нового bundle, который записывает в том числе аннотацию predicate type. Отсюда практическая граница: фильтр по bundle media type находит контейнеры подходящего формата, но не устанавливает, что найден именно нужный вид подписанного утверждения. Ветка Harbor content trust, проверенная в исходниках, ищет наличие accessory требуемого типа; для проверки подписи с ожидаемой идентичностью или ключом нужен отдельный verifier. Это разные критерии приёмки.[^7][^9][^10][^31][^39][^41]

## 3. Какие записи выбирают retention и GC

**Tag retention** отвечает за логическое сохранение артефактов в repository. Правило сопоставляется с тегами, но единица удаления — артефакт. Если совпал один из нескольких его тегов, документация обещает сохранить и артефакт, и остальные его теги. Клиент retention при удалении передаёт в core digest кандидата. Поэтому правило «сохранить последние N» не равно удалению N старых имён с одной и той же сборки. **Tag immutability** отдельно запрещает удалить или переместить защищённый тег, а также удалить сам артефакт с этим тегом.[^13][^14][^35]

**Garbage collection** освобождает storage. При `delete_untagged` GC сначала рассматривает артефакты без тегов для логического удаления, а не просто сканирует blobs старше заданного возраста. В v2.15.5 запрос с `Tags: nil` проходит через DAO, который в этом пути исключает зарегистрированные accessories и артефакты, являющиеся дочерними по `artifact_reference`. Без этого опциона плановая GC всё равно обрабатывает ранее удалённые артефакты и освобождает недостижимые данные. Двухчасовое окно для свежих загрузок относится к работе GC в storage; его нельзя использовать вместо retention для безымянной сборки.[^15][^16][^17]

> DRY RUN prints the blobs eligible for deletion and a rough estimation of free up space without removing any data.

Для распознанной подписи отсутствие тега само по себе не делает её корнем удаления. То же относится к зарегистрированному обычному `subject.accessory`: в этой версии он, как и `signature.cosign`, возвращает `IsHard() == true`. Когда удаляют сам subject, контроллер идёт по hard accessories и дочерним manifest, проверяя другие ссылки и условия удаления детей. Так что OCI-спецификация называет связь слабой, а Harbor при известных ему типах использует её для каскада. Это не противоречие: один документ описывает граф, другой — политику конкретного реестра.[^2][^17][^18][^19][^20][^37]

Практический вывод для одного Harbor: если образ нужен для отката, закрепите **его digest через сохраняемый release-тег** и проверяйте привязанные записи. Не создавайте искусственные теги на всех вложениях вслепую: сначала установите, какие объекты зарегистрированы как accessories. Отдельный OCI manifest, который не попал в эту модель и у которого нет тега или защищающей ссылки, не получает её исключения из GC. Если копию надо хранить дольше самого образа, выделите ей независимое место хранения с собственным сроком жизни.[^14][^16][^17][^18][^20]

## 4. Исключение: SBOM, сгенерированный самим Harbor

Встроенный Trivy может сгенерировать SBOM автоматически или по запросу. Harbor регистрирует свой тип `sbom.harbor`; реализация также объявляет его hard accessory. Но сборка `core` подключает фабрику этого типа, а в `jobservice` тега v2.15.5 такого импорта нет. Именно `jobservice` вызывает контроллер при GC untagged. Поэтому фраза «это тот же контроллер удаления» не означает, что в обоих процессах контроллер получит одинаковую модель объекта.[^16][^21][^22][^32][^38]

Issue #24007 описывает наблюдение на **v2.15.2**: GC удалил untagged subject и оставил SBOM; повторные GC не убрали сироту. Исходники **v2.15.5** дают объяснение, актуальное для этого тега: `accessory.Manager.List` при ошибке создания любой записи возвращает ошибку вместо частичного списка, а `populateAccessories` её логирует и не заполняет поле. Отсюда следует риск пропустить при каскаде и соседние accessories того же subject. Это вывод из кода, а не собственное наблюдение на v2.15.5 и не утверждение, что так ведёт себя любой внешний SBOM.[^18][^21][^22][^23][^24]

Если после GC сырой digest SBOM ещё читается, но subject уже удалён, не считайте это успешным архивированием. Для аудита нужен исходный subject digest в инвентаре, возможность прочитать содержимое и проверить его привязку. Исследование Zhou и соавторов о SBOM отделяет качество генерации от качества последующего анализа уязвимостей; оно не изучает GC. Сохранение байтов — необходимая предпосылка для такого анализа, но не гарантия полноты самого SBOM.[^2][^23][^32][^33]

## 5. Что переносится между реестрами

Поддержка Referrers API на приёмнике не помогает, если копировщик не перечислил вложения на источнике. В v2.15.5 встроенный Harbor v2 adapter читает список с `with_accessory=true` и проходит по вложенным аксессуарам. Ноябрьское изменение #24360 передаёт тип объекта в модели репликации дочерним accessories, чтобы фильтр ресурса не отбросил второй уровень. Это изменение Harbor-адаптера, а не добавление обхода OCI Referrers API ко всем входам репликации.[^3][^27][^34]

У generic Docker Registry (native adapter) другой путь: он перечисляет теги, а перенос образа идёт по `manifest.References()`. Такое перечисление может взять обычный legacy-тег, если он вошёл в отбор, но не выявит отдельно опубликованный tagless referrer, который не является дочерним manifest образа. В issue #23210 автор наблюдал именно такую разницу при переносе из Artifactory в Harbor 2.15.0. Этот отчёт и код v2.15.5 согласуются для описанной схемы; из них не следует, что Harbor → Harbor теряет те же вложения.[^25][^26][^27][^28]

В ORAS v1.4.0 `oras cp --recursive` помечен как Preview; код вызывает расширенное копирование графа с поиском referrers. Это подход для отдельно опубликованного OCI-графа, а не замена инвентарю legacy-тегов или отдельного repository, если его настроили через `COSIGN_REPOSITORY`. Если нужно сохранить подписанный index, не фильтруйте его по платформам: index с другим набором descriptors имеет другой digest. Сначала фиксируйте исходный digest и требуемые платформы; затем проверяйте результат копии, а не только её exit code.[^1][^11][^12][^29][^40]

## 6. Приёмка cleanup и миграции без риска для оригинала

1. **Снять инвентарь до операции.** Запишите repository и digest релиза, digest корневого index и требуемых platform manifests. Для каждого нужного subject сохраните список `{digest, artifactType}` из `oras discover --format json` и добавьте сведения о legacy-тегах или внешнем repository. Для SBOM зафиксируйте, нужен ли сырой отчёт или подписанная аттестация с определённым predicate. Начинайте с выдачи без фильтра по типу: так удобнее увидеть, что классификация и содержимое разошлись.[^1][^8][^9][^11][^12][^30][^40]

2. **Скопировать, не трогая источник.** Для OCI referrers попробуйте рекурсивную копию в отдельный тестовый repository; legacy-теги проверьте и переносите по инвентарю. На приёмнике сравните digest корня и вложений, скачайте сами документы и прогоните проверку подписи с исходной политикой доверия. Отдельно запишите результат для `discover`, прямого fetch по ожидаемому digest и верификатора. Если manifest читается только при известном заранее digest, то данные сохранились, а штатное обнаружение — нет.[^1][^9][^29][^30][^31][^40]

3. **Проверить очистку на копии.** Возьмите сохранённый тег, untagged subject, отдельную legacy-подпись и нативный SBOM; добавьте внешний SBOM как отдельный случай. Сверьте результаты retention и GC dry run, затем выполните сравнительный прогон реальной политики только на тестовом экземпляре: опция удаления untagged у GC относится к экземпляру Harbor, а не к одному подставленному имени. Заново получите тот же инвентарь и запустите verifier. Если отличается список, ищите сначала логическое удаление или потерю связи, а не отсутствие файлов в object storage.[^13][^15][^16][^18][^23][^31][^32]

## Дискуссионные вопросы и противоречия

«Подпись хранится вместе с образом», как сказано в руководстве Harbor, — рабочее сокращение для распознанного accessory на поддерживаемом пути. Исторические ошибки распознавания, перенос через native adapter и случай со встроенным SBOM показывают три разных ограничения этой фразы: тип записи, способ перечисления и процесс удаления. Ни одно из них не отменяет существование `subject`, и ни одно не проверяется одним pull.[^5][^7][^20][^23][^25][^26][^28]

Удобно сделать release-теги неизменяемыми, но считать это архивом нельзя. Такой тег защищает артефакт от удаления через соответствующую политику Harbor; он не подтверждает, что копия на другом endpoint содержит ту же обратную часть графа. Если нужна независимость от политики реестра, Sigstore документирует сохранение bundle в файл без загрузки в registry. Для SBOM нужен такой же явный выбор места и срока хранения; независимо от него должно оставаться понятно, к какому digest относится документ.[^1][^2][^14][^52]

## Недостаточность данных

Не установлено, заполнит ли конкретный обновлённый экземпляр все исторические связи после миграции с legacy-тегов или со старого fallback-индекса. Также нет собственного подтверждения последствий смешанного списка native SBOM и Cosign на одном subject в v2.15.5 и полной матрицы сторонних адаптеров. Issue дают реальные симптомы на названных версиях, а tagged source объясняет, что проверять; ни то ни другое не заменяет повторение на копии вашей конфигурации.[^1][^5][^21][^23][^24][^28]

## Заключение

В Harbor 2.15.5 зарегистрированная подпись или обычный OCI accessory не удаляются как самостоятельный untagged-кандидат: их судьба связана с удалением subject, пока связь корректно читается. Для встроенного SBOM есть исключение на границе `core` и `jobservice`. При миграции смотрите на способ обхода графа у **источника**, а не только на поддержку API у приёмника. Релиз можно считать перенесённым, когда совпал ожидаемый digest, читаются необходимые вложения и та же политика верификации принимает результат без доступа к исходному реестру.[^16][^17][^18][^21][^22][^25][^26][^29][^31]

## Quality Metrics

| Metric | Value |
|---|---|
| Sources found | 101 |
| Sources read | 42 |
| Sources cited | 42 |
| Academic sources | 1 |
| Official/documentation | 38 |
| Industry reports | 0 |
| News/journalism | 0 |
| Blog/forum | 3 |
| Count units | Found: URL кандидатов без страниц поиска; read: документы с выписанными фрагментами; cited: документы в сносках |
| Citation coverage | 93% (28/30) |
| Main text words | 2127 |
| Counter-arguments searched | Yes |
| Research rounds | Первичный поиск и два раунда уточнения |
| Evidence boundary | Спецификации, tagged source, документация и reports пользователей; без прогона Harbor |

[^1]: OCI. «OCI Distribution Specification». 2025-01-29. https://github.com/opencontainers/distribution-spec/blob/v1.1.1/spec.md
[^2]: OCI. «OCI Image Manifest». 2025-03-03. https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md
[^3]: Harbor. «v2.15.5». 2026-11-12. https://github.com/goharbor/harbor/releases/tag/v2.15.5
[^4]: Harbor. «v2.15.0». 2026-03-20. https://github.com/goharbor/harbor/releases/tag/v2.15.0
[^5]: Harbor. «cosign OCI referrers - Harbor sees the signature artifact as type: “UNKNOWN“ instead of recognizing it as a cosign signature». 2025-11-26. https://github.com/goharbor/harbor/issues/22592
[^6]: Harbor. «feat(cosign): Support Cosign v3 Bundle signature format». 2025-12-15. https://github.com/goharbor/harbor/pull/22628
[^7]: Harbor. «subject.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/server/middleware/subject/subject.go
[^8]: Harbor. «referrers.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/server/registry/referrers.go
[^9]: Sigstore. «write.go». v3.1.6. https://github.com/sigstore/cosign/blob/v3.1.6/pkg/oci/remote/write.go
[^10]: Sigstore. «sign.go». v3.1.6. https://github.com/sigstore/cosign/blob/v3.1.6/cmd/cosign/cli/options/sign.go
[^11]: Sigstore. «Registry Support». срез 2026-12-05. https://docs.sigstore.dev/cosign/system_config/registry_support
[^12]: Docker. «Image attestation storage». срез 2026-12-05. https://docs.docker.com/build/metadata/attestations/attestation-storage
[^13]: Harbor. «Create Tag Retention Rules». 2.15. https://goharbor.io/docs/2.15.0/working-with-projects/working-with-images/create-tag-retention-rules
[^14]: Harbor. «Tag Immutability Rules». 2.15. https://goharbor.io/docs/2.15.0/working-with-projects/working-with-images/create-tag-immutability-rules
[^15]: Harbor. «Garbage Collection». 2.15. https://goharbor.io/docs/2.15.0/administration/garbage-collection
[^16]: Harbor. «garbage_collection.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/jobservice/job/impl/gc/garbage_collection.go
[^17]: Harbor. «dao.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/pkg/artifact/dao/dao.go
[^18]: Harbor. «controller.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/controller/artifact/controller.go
[^19]: Harbor. «subject.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/pkg/accessory/model/subject/subject.go
[^20]: Harbor. «Sign Artifacts with Cosign or Notation». 2.15. https://goharbor.io/docs/2.15.0/working-with-projects/working-with-images/sign-images
[^21]: Harbor. «main.go (jobservice)». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/jobservice/main.go
[^22]: Harbor. «main.go (core)». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/core/main.go
[^23]: Harbor. «GC leaves orphan SBOM accessories, scan reports and executions behind: jobservice does not register the sbom accessory type nor the event handlers». 2026-09-25. https://github.com/goharbor/harbor/issues/24007
[^24]: Harbor. «manager.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/pkg/accessory/manager.go
[^25]: Harbor. «adapter.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/pkg/reg/adapter/native/adapter.go
[^26]: Harbor. «transfer.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/controller/replication/transfer/image/transfer.go
[^27]: Harbor. «client.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/pkg/reg/adapter/harbor/v2/client.go
[^28]: Harbor. «OCI 1.1 referrers (Cosign v3 signatures/SBOMs) are not replicated from Artifactory to Harbor». 2026-05-07. https://github.com/goharbor/harbor/issues/23210
[^29]: ORAS. «cp.go». v1.4.0. https://github.com/oras-project/oras/blob/v1.4.0/cmd/oras/root/cp.go
[^30]: ORAS. «discover.go». v1.4.0. https://github.com/oras-project/oras/blob/v1.4.0/cmd/oras/root/discover.go
[^31]: Sigstore. «Verifying Signatures». срез 2026-12-05. https://docs.sigstore.dev/cosign/verifying/verify
[^32]: Harbor. «SBOM Generation Capabilities». 2.15. https://goharbor.io/docs/2.15.0/administration/sbom-integration
[^33]: Li Zhou, Marc Dacier, Charalambos Konstantinou. «A Reality Check on SBOM-based Vulnerability Management: An Empirical Study and A Path Forward». 2026-04-17. https://arxiv.org/html/2511.20313v2
[^34]: Harbor. «(cherry-pick): preserve artifact type for multi-tier accessories». 2026-11-11. https://github.com/goharbor/harbor/pull/24360
[^35]: Harbor. «client.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/pkg/retention/dep/client.go
[^36]: Harbor. «cosign.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/server/middleware/cosign/cosign.go
[^37]: Harbor. «cosign.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/pkg/accessory/model/cosign/cosign.go
[^38]: Harbor. «sbom.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/pkg/accessory/model/sbom/sbom.go
[^39]: Harbor. «contentrust.go». v2.15.5. https://github.com/goharbor/harbor/blob/v2.15.5/src/server/middleware/contenttrust/contentrust.go
[^40]: Sigstore. «options.go». v3.1.6. https://github.com/sigstore/cosign/blob/v3.1.6/pkg/oci/remote/options.go
[^41]: Sigstore. «attest.go». v3.1.6. https://github.com/sigstore/cosign/blob/v3.1.6/cmd/cosign/cli/attest/attest.go
[^52]: Sigstore. «Signing Containers». срез 2026-12-05. https://docs.sigstore.dev/cosign/signing/signing_with_containers
