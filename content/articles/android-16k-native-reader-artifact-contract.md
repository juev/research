---
title: "Android и страницы по 16 КиБ: почему рабочая native-библиотека не гарантирует рабочий APK"
date: 2026-12-02T09:51:40+03:00
description: "Как отдельно проверить ELF и GNU_RELRO, упаковку split APK из AAB и открытие PDF на Android с размером страницы памяти 16 КиБ."
showToc: true
tocOpen: true
---

## Аннотация

Читалка устанавливается и открывает EPUB; первый PDF не открывается. Или локальный APK работает, а сборка из того же коммита, полученная через Google Play, не устанавливается. В первом случае надо проверить фактически загруженные библиотеки и операции с памятью, во втором — ещё и упаковку. `PT_LOAD` описывает раскладку внутри `.so`, ZIP-выравнивание — положение её байтов внутри APK, а `mmap` работает с размером страницы запущенной системы. Успех одной проверки ничего не говорит о двух других.[^1][^4][^5][^9][^10][^22]

Данные на **2026-12-02**. Допущение: читалка на Kotlin, доставка через AAB в Google Play и отдельный APK для прямой установки, PDF через сторонний движок. Рассматриваем Android 15–17, AOSP `android-17.0.0_r1`, AGP 8.5.0 и 8.5.1 как границу изменения, NDK r27/r28, bundletool 1.18.3 и PDF-адаптер Readium Kotlin 3.2.0 как пример. В отличие от разбора жеста Back и верстки книг, здесь предмет — выпускаемый артефакт, а не UI. Исходники и заголовки опубликованного AAR проверены; собственный APK не собирался и на устройстве или в эмуляторе не запускался.[^1][^2][^4][^7][^8][^11][^14][^15][^17][^21]

## Введение: три разных вопроса о совместимости

Размер страницы — гранулярность управления памятью в ОС, не размер страницы PDF и не новый Android ABI. AOSP поддерживает конфигурацию 16 КиБ начиная с Android 15; один и тот же подходящий бинарник `arm64-v8a` может работать на ядрах с 4 и 16 КиБ. Поэтому не надо заводить отдельный `arm64-16k` flavor. Надо выяснить, устанавливается ли выпущенный комплект APK, загружаются ли все нужные ELF и корректно ли они работают на обеих конфигурациях. Номер Android сам по себе не сообщает размер страницы конкретного устройства.[^1][^2][^25]

Есть ещё четвёртый вопрос, не технический: пропустит ли обновление магазин. В мае 2025 года Google объявил требование для новых приложений и обновлений с 1 ноября 2025 года. Англоязычный гайд, обновлённый 30 ноября 2026 года, формулирует его для приложений с `targetSdk` 35 и выше на 64-битных устройствах и отдельно говорит: с **1 февраля 2027 года** несовместимое обновление не удастся выпустить. Поздняя формулировка относится именно к выпуску обновлений; из неё нельзя вывести правила продления для конкретного аккаунта или дату блокировки первой публикации. Установка вне Google Play избегает этой проверки магазина, но использует тот же загрузчик на устройстве.[^1][^3][^4][^13]

## 1. ELF: смотреть не только на число в колонке Align

Загрузчик работает с program headers. Для каждого `PT_LOAD` важны `p_align` и согласованность смещения в файле `p_offset` с виртуальным адресом `p_vaddr`. ELF gABI формулирует правило: «Loadable process segments must have congruent values for `p_vaddr` and `p_offset`, modulo the page size.» Это требование к **разности**, а не приказ начинать каждый сегмент ровно с кратного 16 КиБ адреса. Для проверяемых 64-битных `.so` Android Developers предлагает смотреть все `LOAD`: `align 2**14` (`0x4000`) или больше. Одна удачная строка, флаг CMake или номер NDK установленного SDK не заменяют чтение заголовков файла, который попал в релиз.[^1][^4][^5]

Отдельно смотрите `PT_GNU_RELRO`: после релокаций загрузчик защищает этот диапазон от записи. В просмотренном коде bionic начало округляется вниз, конец вверх, после чего защита применяется постранично. Если после конца RELRO в той же странице остаются данные, которым нужна запись, то даже при `p_align=0x4000` они могут оказаться read-only. Обратное тоже верно: остаток от деления конца RELRO на `0x4000` сам по себе не доказывает дефект. Если RELRO занимает остаток своего `PT_LOAD`, а следующий диапазон для записи начинается на отдельной странице, хвост округлённой области не захватывает эти данные. Проверяйте виртуальные диапазоны, а не число `Align` в строке `GNU_RELRO`.[^1][^4][^6]

В NDK r27 режим flexible page sizes был opt-in для `ndk-build` и CMake (`APP_SUPPORT_FLEXIBLE_PAGE_SIZES` и `ANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES` соответственно). В r28 он включён по умолчанию; это не запрет на opt-out и не обещание для произвольной сторонней системы сборки. Для r27 и более старого NDK текущий гайд указывает **оба** флага линковщика, `-Wl,-z,max-page-size=16384` и `-Wl,-z,common-page-size=16384`. Первый виден в рекомендациях AOSP для линковки библиотек; для приложения разумно следовать более полному гайду и отдельно перепроверять RELRO, особенно если библиотеку уже собирали по старой инструкции. Это параметры линковки своего ELF; флаг не меняет готовый `.so` из скачанного AAR.[^1][^2][^6][^7][^8][^27]

## 2. APK и AAB: те же байты, другое файловое смещение

В APK с несжатыми native-библиотеками система может отобразить `.so` прямо из архива. Тогда имеет значение смещение **начала данных ZIP-записи**, а не только относительный `p_offset` в самом ELF. `zipalign` меняет заполнение дополнительного поля локального ZIP-заголовка; он не перелинковывает `.so` и не правит `p_align`. Для финального APK проверка `zipalign -c -P 16 -v 4 app-release.apk` проверяет, в частности, 16-КиБ выравнивание несжатых `.so`. Ключ `-c` ничего не перепаковывает; если выравнивание выполняется отдельным шагом, при использовании `apksigner` это делают **до** подписи.[^1][^5][^9][^16]

AAB не устанавливается в таком виде. Play берёт его модули и формирует APK для конкретной конфигурации; код и ресурсы могут оказаться в base и feature APK, библиотеки — в конфигурационных APK нужного ABI. `bundletool dump config --bundle=app-release.aab` показывает настройки генерации. В схеме bundletool 1.18.3 `PAGE_ALIGNMENT_16K` — значение настройки `UncompressNativeLibraries`, а не результат анализа `.so`. Если AAB запрашивает выравнивание в 16 КиБ, проверка выпущенных APK всё равно нужна: просмотр запроса и просмотр получившейся ZIP-раскладки отвечают на разные вопросы.[^1][^10][^11][^12][^13]

Почему гайд называет именно **AGP 8.5.1**, а не 8.5.0? В исходниках обоих патчей `PackageAndroidArtifact.kt` задаёт 16-КиБ размер по умолчанию для упаковки APK. Но в `PackageBundleTask.kt` из 8.5.0 блок `UncompressNativeLibraries` выставляет `enabled` и не передаёт выравнивание. В 8.5.1 этот task получает размер из `getPageSize(creationConfig)`, преобразует `PAGE_SIZE_16K` в `PAGE_ALIGNMENT_16K` и передаёт его через `setAlignment(pageAlignment)`. Это объясняет, почему зелёный результат на локальном APK не переносится на APK из AAB, даже если обе сборки используют одну копию движка. Сравнение относится к исходникам двух патчей, не к нашей сборке на каждом из них.[^1][^11][^14][^15]

Если AGP пока не обновить, гайд предлагает временно включить `jniLibs.useLegacyPackaging = true` и проверить фактическую упаковку. При схеме с извлечением `.so` APK больше не нужен 16-КиБ ZIP-offset для прямого отображения библиотеки: загружают уже отдельный файл. Цена — место на диске для извлечённых библиотек. Существенное ограничение: сжатие **не исправляет** ELF, RELRO или обращения к ядру; успешный `zipalign -c` на APK со сжатыми `.so` ничего о них не доказывает. Для уже выпущенного файла переподписывание или ручная ZIP-правка также не подтверждают, что Play сформирует такой же APK из исходного AAB.[^1][^9][^13][^16][^29]

## 3. От Kotlin-адаптера до транзитивной `.so`

Реальная цепочка видна в Readium Kotlin 3.2.0. Гайд объясняет, что toolkit использует сторонние PDF-движки и разделяет извлечение метаданных и отрисовку на `document` и `navigator`. Имена исходных проектов в гайде не говорят, что именно разрешит Gradle. В `navigator/build.gradle.kts` есть `implementation(libs.pdfium)` и `implementation(libs.pdfviewer)`; каталог этого тега указывает на форки `com.github.marain87:PdfiumAndroid:1.9.8` и `com.github.marain87:AndroidPdfViewer:3.2.8`. У второго собственная зависимость `api 'com.github.marain87:PdfiumAndroid:1.9.8'`. Таким образом, тот же PDFium приходит и напрямую через адаптер, и через viewer. Это описание исходников, не результат разрешения зависимостей конкретной читалки.[^17][^18][^19][^20]

В опубликованном `PdfiumAndroid-1.9.8.aar` проверены `jni/{arm64-v8a,x86_64}/*.so` через `readelf -W -l` и `readelf -W -d`. В обоих ABI есть `libpdfiumandroid.so` и `libpdfium.cr.so`; первый ссылается на второй через `DT_NEEDED`. У всех четырёх `.so` каждый `LOAD` имеет `Align 0x4000`, и у каждого совпадают остатки `p_offset` и `p_vaddr` по модулю `0x4000`. Это проверка архивных байтов, без запуска: она не устанавливает, что тот же AAR выбрала сборка приложения или что тот же комплект библиотек доставит магазин.[^5][^19][^20][^21][^27]

У `arm64-v8a/libpdfium.cr.so` виден показательный случай: `GNU_RELRO` начинается с `0x4752d0`, его `MemSiz` — `0xcd30`, конец — `0x482000`. Он не кратен `0x4000`, но совпадает с концом содержащего его `LOAD`, а следующий `RW LOAD` начинается в `0x485638`, уже за границей `0x484000` округлённой зоны. Поэтому правило «остаток ненулевой — сразу бракуем» дало бы ложную тревогу для этого файла. Противоположная ошибка — проверить только JNI-обёртку и пропустить библиотеку, которую она загружает. Ни один из этих статических результатов не обещает, что движок откроет конкретный PDF.[^1][^4][^21]

## 4. После загрузки: настоящая страница ядра, а не константа

Допустим, читалка строит окно над файлом, начиная с позиции 4096. Для файлового `mmap` Linux требует, чтобы offset был кратен размеру страницы системы. На 4 КиБ такая позиция годится как смещение отображения; на 16 КиБ — нет. Практическое правило: взять `sysconf(_SC_PAGESIZE)` или `getpagesize()`, округлить файловое смещение вниз и прибавить разницу к возвращённому базовому адресу, учитывая её в длине отображения. Сохраняйте исходный mapping для снятия отображения, проверяйте границы файла и переполнение расчёта длины. Защита области (`mprotect`) тоже применяется страницами: структуру данных с разными требованиями к доступу нельзя разделять одной границей в 4096 байт, не глядя на реальный размер страницы.[^1][^2][^22][^23][^25]

Число `4096` не обязательно ошибка. Буфер чтения, логический блок контейнера и размер страницы ядра — разные вещи. Если число описывает формат файла, механическая замена на 16384 сломает сам формат. Если это шаг при вычислении адресов для ядра, он должен определяться в runtime. Если это длина маленького анонимного `mmap`, короткий запрос сам по себе допустим, но ядро работает целыми страницами: отдельные mapping для небольших буферов могут обходиться дороже. Для читалки это повод отдельно проверять RSS и задержки первого рендера, а не обещать ускорение перелистывания из-за конфигурации памяти.[^1][^2][^22][^24][^25]

## 5. Минимальный гейт релиза читалки

1. **Состав.** Записать `versionCode`, вариант выпуска и поддерживаемые ABI. Для standalone APK и комплекта из AAB перечислить `.so` по APK, модулю и ABI, включая PDF-модуль, если он доставляется по требованию. Искать владельца несовпадающей `.so` в разрешённом графе зависимостей и во входных AAR, но принимать решение по байтам финального артефакта. Отсутствие библиотеки в base APK не доказывает, что она не будет доставлена.[^10][^12][^13][^27][^28]
2. **Статика.** Отдельно записать результат проверки `PT_LOAD`/RELRO у каждой `.so` и `zipalign -c -P 16 -v 4` у каждого доставляемого APK с несжатыми библиотеками. Локальный комплект можно получить `bundletool build-apks` с конфигурацией устройства и извлечь `extract-apks`; для канала Play проверять также APK из Play Console или установку с внутреннего тестового трека. Universal APK удобен для smoke test, но не заменяет другие варианты доставки.[^1][^9][^10][^12][^13][^28]
3. **Устройство.** На 16-КиБ тестовом устройстве сначала получить `adb shell getconf PAGE_SIZE` → `16384`. На поддерживаемом тестовом образе отключить backcompat; в Android 17 гайд документирует режим `fatal` для linker вместе с `pm.16kb.app_compat.disabled=true`. В `android-17.0.0_r1` ветка, которая отказывает в загрузке из-за недостаточного выравнивания, в этом режиме поднимает `SIGABRT`; это способ сделать тест строгим, не новое поведение по умолчанию для всех телефонов. Записать режим и ABI явно, а на 4-КиБ устройстве тем же вариантом проверить отсутствие регрессии.[^1][^2][^4]
4. **Документы.** Для каждого релизного канала проверить холодный запуск, открытие EPUB и холодное **первое** открытие PDF, получение обложки или метаданных, рендер и повторное открытие. Для отложенного PDF-модуля добавить установку модуля и первый вызов после неё. Это предлагаемая матрица, не проведённые тесты. Если основной экран работает, а падает только PDF, записать стадию и файл: отказ при загрузке — не то же самое, что успешно загруженный движок, вернувший ошибку при обработке файла.[^1][^4][^17][^28]

## Дискуссионные вопросы и противоречия

**«Работает на 16 КиБ» может означать «работает с backcompat».** Режим обратной совместимости предусмотрен для части приложений с 4-КиБ выравниванием. Видимость предупреждения — плохой сигнал: гайд прямо говорит, что при заданном `android:pageSizeCompat` оно не показывается. Есть и расхождение в документации: пример синтаксиса `<application>` показывает `true`/`false`, а гайд и `attrs_manifest.xml` в `android-17.0.0_r1` задают значения `enabled`/`disabled`. Для этого среза опираться следует на схему атрибута, а для гейта — на конфигурацию контролируемого образа и проверку доставленных файлов, не на внешний вид предупреждения.[^1][^4][^26][^29]

**«Система делает меньше работы» не означает «книга откроется быстрее».** Отчёты Google приводят выигрыш в некоторых системных сценариях; AOSP показывает и обратную цену — большие хвосты мелких отображений. Из этих наблюдений нельзя вывести время до первого тайла или расход памяти конкретного движка. Если вместе меняются page size, версия PDFium и схема сжатия, разница времени открытия не приписывается одному параметру. Для оценки нужны одинаковая версия приложения, набор документов и устройство, сравнимые прогоны на 4 и 16 КиБ и отдельные метрики установки, первого рендера и памяти.[^1][^2][^24][^25]

## Недостаточность данных

Не проверены конкретная прошивка производителя, исключения на уровне Play Console и фактическая политика магазина для первой публикации после указанной даты. Просмотренный AAR не доказывает поведение закрытого SDK, другой версии движка или всего набора APK из Play. Также нет наших измерений cold start, памяти и скорости рендера на Android: статический разбор позволяет отбраковать ряд ошибок до эмулятора, но не заменяет этот этап.[^1][^13][^21][^25]

## Заключение

Выпускать стоит не «сборку на новом NDK», а конкретный комплект, у которого проверены ELF всех поставляемых `.so`, ZIP-размещение несжатых библиотек и открытие поддерживаемых форматов на 16-КиБ устройстве без backcompat. Место сбоя подсказывает владельца исправления: упаковщик отвечает за ZIP, поставщик движка — за его ELF, само приложение и SDK — за вычисление адресов и системные вызовы. Для читалки самый дешёвый тест, который нельзя заменить запуском главного экрана, — первый рендер PDF из фактически доставленного релизного комплекта.[^1][^4][^9][^10][^13][^17][^22]

## Quality Metrics

| Metric | Value |
|---|---|
| Sources found | 56 |
| Sources read | 29 |
| Sources cited | 29 |
| Official/documentation and primary code/artifacts | 29 |
| Citation coverage | 100% (21/21 содержательный абзац по строгой проверке) |
| Main-text words | 2030 (с заголовками, без frontmatter, метрик и сносок) |
| Counter-arguments searched | Yes |
| Research rounds | 3: документация; исходники; проверка артефакта и расхождений |
| Units | Найденные кандидаты — уникальные URL в реестре; прочитанные — материалы с подтверждёнными и записанными фрагментами по теме. Это документы, файлы исходников и артефакты, не независимые исследования |
| Runtime runs | 0; статическое чтение четырёх опубликованных ELF |

[^1]: Android Developers. «Support 16 KB page sizes». Обновлено 2026-11-30. https://developer.android.com/guide/practices/page-sizes?hl=en
[^2]: Android Open Source Project. «16 KB page size». https://source.android.com/docs/core/architecture/16kb-page-size/16kb
[^3]: Android Developers Blog. «Prepare your apps for Google Play’s 16 KB page size compatibility requirement». 2025-05-08. https://android-developers.googleblog.com/2025/05/prepare-play-apps-for-devices-with-16kb-page-size.html
[^4]: Android Open Source Project. `linker/linker_phdr.cpp`. Bionic, тег `android-17.0.0_r1`. https://android.googlesource.com/platform/bionic/+/refs/tags/android-17.0.0_r1/linker/linker_phdr.cpp
[^5]: ELF gABI. «7. Program Loading», §7.1–7.2. https://gabi.xinuos.com/elf/07-pheader.html
[^6]: LLVM. «Linker Script implementation notes and policy», `DATA_SEGMENT_RELRO_END`. https://lld.llvm.org/ELF/linker_script.html
[^7]: Android NDK. «Changelog r27». https://github.com/android/ndk/wiki/Changelog-r27
[^8]: Android NDK. «Changelog r28». https://github.com/android/ndk/wiki/Changelog-r28
[^9]: Android Developers. «zipalign». https://developer.android.com/tools/zipalign?hl=en
[^10]: Android Developers. «The Android App Bundle format». https://developer.android.com/guide/app-bundle/app-bundle-format?hl=en
[^11]: Google. `src/main/proto/config.proto`. bundletool 1.18.3. https://raw.githubusercontent.com/google/bundletool/1.18.3/src/main/proto/config.proto
[^12]: Android Developers. «bundletool». https://developer.android.com/tools/bundletool?hl=en
[^13]: Google Play Console Help. «Inspect app versions on the Latest releases and bundles page». https://support.google.com/googleplay/android-developer/answer/9844279?hl=en
[^14]: Google Maven. `gradle-8.5.0-sources.jar`; файлы `com/android/build/gradle/tasks/PackageAndroidArtifact.kt` и `com/android/build/gradle/internal/tasks/PackageBundleTask.kt`. https://dl.google.com/dl/android/maven2/com/android/tools/build/gradle/8.5.0/gradle-8.5.0-sources.jar
[^15]: Google Maven. `gradle-8.5.1-sources.jar`; те же два файла. https://dl.google.com/dl/android/maven2/com/android/tools/build/gradle/8.5.1/gradle-8.5.1-sources.jar
[^16]: Google. `NativeLibrariesCompressionSplitter.java`. bundletool 1.18.3. https://raw.githubusercontent.com/google/bundletool/1.18.3/src/main/java/com/android/tools/build/bundletool/splitters/NativeLibrariesCompressionSplitter.java
[^17]: Readium Foundation. «Supporting PDF documents». Readium Kotlin 3.2.0. https://raw.githubusercontent.com/readium/kotlin-toolkit/3.2.0/docs/guides/pdf.md
[^18]: Readium Foundation. `gradle/libs.versions.toml`. Readium Kotlin 3.2.0. https://raw.githubusercontent.com/readium/kotlin-toolkit/3.2.0/gradle/libs.versions.toml
[^19]: Readium Foundation. `readium/adapters/pdfium/navigator/build.gradle.kts`. Readium Kotlin 3.2.0. https://raw.githubusercontent.com/readium/kotlin-toolkit/3.2.0/readium/adapters/pdfium/navigator/build.gradle.kts
[^20]: AndroidPdfViewer. `android-pdf-viewer/build.gradle`. Форк marain87, тег 3.2.8. https://raw.githubusercontent.com/marain87/AndroidPdfViewer/3.2.8/android-pdf-viewer/build.gradle
[^21]: JitPack. `com.github.marain87:PdfiumAndroid:1.9.8`, файл `PdfiumAndroid-1.9.8.aar`, SHA-256 `8897d2ad45d59b233a44c5493f8c1055f3c843839d86e3e73aa7c8e3fc3371c2`. https://jitpack.io/com/github/marain87/PdfiumAndroid/1.9.8/PdfiumAndroid-1.9.8.aar
[^22]: Linux man-pages. «mmap(2) — Linux manual page». https://man7.org/linux/man-pages/man2/mmap.2.html
[^23]: IEEE / The Open Group. «mprotect». POSIX.1-2024. https://pubs.opengroup.org/onlinepubs/9799919799/functions/mprotect.html
[^24]: Android Open Source Project. «Optimize for 16 KB page size». https://source.android.com/docs/core/architecture/16kb-page-size/optimize
[^25]: Steven Moreland, Sandeep Patil. «Adding 16 KB Page Size to Android». Android Developers Blog, 2024-08-23. https://android-developers.googleblog.com/2024/08/adding-16-kb-page-size-to-android.html
[^26]: Android Open Source Project. `core/res/res/values/attrs_manifest.xml`, `pageSizeCompat`. Android framework, тег `android-17.0.0_r1`. https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-17.0.0_r1/core/res/res/values/attrs_manifest.xml
[^27]: Android Developers. «Create an Android library», «Anatomy of an AAR file». https://developer.android.com/studio/projects/android-library?hl=en
[^28]: Android Developers. «Configure on demand delivery». https://developer.android.com/guide/playcore/feature-delivery/on-demand?hl=en
[^29]: Android Developers. «<application>», `android:pageSizeCompat` и `android:extractNativeLibs`. https://developer.android.com/guide/topics/manifest/application-element?hl=en
