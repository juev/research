---
title: "OpenWrt и смена IPv6-префикса: почему клиенты продолжают ходить со старых адресов"
date: 2026-12-06T09:39:40+03:00
description: "Как отличить потерю DHCPv6-PD, запоздалый отзыв SLAAC-префикса и ошибочный отзыв рабочего /64 в OpenWrt 25.12.6."
showToc: true
tocOpen: true
---

## Аннотация

После переподключения WAN у OpenWrt уже есть новый префикс, а ноутбук держит старый IPv6-адрес. Это ещё не поломка: адрес мог стать `deprecated` и остаться только для текущих соединений. Хуже, если клиент открывает с него новые соединения или если роутер сам объявляет нулевые сроки для **рабочего** `/64`. Последний случай наблюдали и без смены `/64`: сменился суффикс адреса LAN-интерфейса роутера, а два адреса одного префикса попали в один Prefix Information Option (PIO).[^7][^9][^24][^25]

Данные на **2026-12-06**. Допущение: один OpenWrt **25.12.6**, один провайдер с DHCPv6 Prefix Delegation (PD), OpenWrt раздаёт Router Advertisements (RA) на LAN, клиенты получают адреса через SLAAC. Ветку с LAN-side DHCPv6 рассмотрим отдельно; для поведения хоста возьмём реализацию RA в ядре Linux **v6.18**, а не будем выдавать её за поведение всех ОС. Это обзор стандартов, закреплённых исходников и опубликованных наблюдений, без собственного стенда и замеров времени восстановления.[^3][^5][^12][^14][^17][^19][^24][^36]

## Введение: что должно сойтись после переподключения

В [разборе Docker и IPv6](/articles/docker-ipv6-published-port-firewall/) вопрос был в том, куда попадает **входящий** пакет; в [обзоре домашних DNS-фильтров](/articles/home-dns-adguard-home-pihole-blocky/) — почему перестаёт разрешаться имя; в [статье об overlay-сетях](/articles/overlay-networks-internals/) — как две стороны находят путь через NAT. Здесь вопрос другой: **с какого глобального адреса клиент открывает новое IPv6-соединение после смены делегации и кто ещё должен пропускать этот трафик**. Ответ требует сопоставить делегацию на WAN, объявление на LAN, состояние клиента и фактический пакет.[^1][^4][^6][^9]

При плановой перенумерации можно некоторое время маршрутизировать оба префикса, выдать новые адреса, перестать предпочитать старые и только затем убрать прежний маршрут. RFC 4192 строится на таком перекрытии. При *flash renumbering* провайдер может уже не обслуживать старый префикс, хотя LAN ещё считает его пригодным. RFC 8978 разбирает именно эту рассинхронизацию; работа Rye, Beverly и claffy отдельно подтверждает, что у некоторых провайдеров бывает регулярная ротация целого клиентского префикса. Из неё нельзя вывести ни частоту смены у другого ISP, ни время восстановления домашнего клиента.[^1][^2][^38]

## 1. На WAN меняется делегация, а не адрес ноутбука

В DHCPv6 нужно различать `IA_NA` с адресом самого клиента DHCPv6 и `IA_PD` с делегированным префиксом. Глобальный IPv6-адрес на WAN-интерфейсе роутера не доказывает, что ему выдали сеть для LAN. У `IA_PD` есть таймеры T1/T2 для Renew/Rebind, а в каждой вложенной `IA Prefix` — свой preferred и valid lifetime. Таймер запроса на продление не равен сроку действия префикса. Актуальная базовая спецификация — **RFC 9915** (STD 102), заменившая RFC 8415, на которую ещё ссылается RFC 9096.[^4][^5]

Идти по цепочке OpenWrt можно от тега: `odhcp6c` закреплён на `10a52220` (package release 3), `netifd` на `cbb83a18` (release 2), `odhcpd` на `5d7be43f` (release 1). Те же короткие ревизии и номера сборок перечислены в manifest стандартного образа x86/64 (`odhcpd-ipv6only` для серверной части IPv6).[^39] Скрипт запуска `dhcpv6.sh` собирает параметры запроса, включая подсказку о префиксе и IAID. Обратный вызов `dhcpv6.script` по `bound`, `updated` и `rebound` передаёт `PREFIXES` через `proto_add_ipv6_prefix`; `netifd` распределяет полученное адресное пространство по интерфейсам и переносит сроки делегации на адреса назначений. Запросить длину префикса или увидеть новую делегацию в состоянии WAN — ещё не то же самое, что получить отдельный `/64` на нужном LAN.[^14][^15][^16][^17][^18][^19]

В **25.12.6** появился `sendclientid`. Для DHCPv6 это выбор идентификатора: штатный `auto` сохраняет прежнее поведение ветки 25.12, `hardware` возвращает DUID-LL на основе MAC. Release notes предупреждают: новый идентификатор сервер может принять за нового клиента и выдать другой префикс. Аналогично, стабильный IAID и отсутствие автоматического `RELEASE` при перезапуске уменьшают число смен, инициированных самим роутером, но не превращают динамическую делегацию в статическую. Не меняйте `sendclientid` или `reqprefix` в середине диагностики: вы добавите ещё одну причину изменения PD.[^3][^4][^5][^15]

## 2. Один RA, три независимых состояния клиента

- **Маршрутизатор по умолчанию.** `Router Lifetime` в заголовке RA относится к отправителю RA как к default router. Ноль убирает его из списка default routers; это не сокращает автоматически сроки PIO, которые идут в том же пакете.[^6]
- **On-link префикс.** Флаг `L` означает, что PIO используется для определения достижимости соседей на этом канале. Для записи, ранее изученной из RA с `L=1`, `Valid Lifetime=0` означает немедленное истечение записи в Prefix List. `L=0` не является отзывом прежнего on-link объявления.[^6][^8]
- **Адрес SLAAC.** При `A=1` хост может собрать адрес из подходящего префикса. Для уже созданного адреса `Preferred Lifetime=0` означает `deprecated`, а истечение эффективного `Valid Lifetime` — `invalid`. При этом валидность адреса не обязана меняться синхронно с on-link записью. Остался адрес, но исчез on-link маршрут — это допустимое сочетание, не доказательство потери RA.[^6][^7][^8]

У неаутентифицированного RA с PIO `0/0` есть важный предел. По RFC 4862 §5.5.3(e), если у существующего адреса оставалось больше двух часов, valid lifetime сокращается до двух часов; если оставалось не больше двух часов, ноль **не обнуляет и не продлевает** оставшийся срок. Preferred lifetime обновляется независимо. Например, адрес с оставшимся valid lifetime 20 минут может сразу стать `deprecated` и быть виден ещё 20 минут; отсчёт двух часов заново не начнётся. Правило касается адреса SLAAC, а не маршрута из предыдущего пункта и не IA Address, выданного DHCPv6.[^4][^6][^7]

> A deprecated address SHOULD continue to be used as a source address in existing communications, but SHOULD NOT be used to initiate new communications if an alternate (non-deprecated) address of sufficient scope can easily be used instead.[^7]

У Linux v6.18 при обработке RA ядром `ra_honor_pio_life` по умолчанию равен `0`: используется правило RFC 4862. Значение `1` заставляет учитывать объявленный valid lifetime, но это уже другой выбор политики приёма RA, а не способ починить отсутствие новой делегации. Internet-Draft `draft-ietf-6man-slaac-renum-14` предлагает убрать двухчасовое ограничение; на дату среза это проект, не опубликованная поправка к §5.5.3(e). Не переносите ни sysctl ядра, ни текст проекта на клиент с собственной обработкой RA.[^7][^12][^13][^36]

## 3. Чем OpenWrt ограничивает время жизни устаревших данных

RFC 9096 §3.3 требует, чтобы сроки в LAN-объявлениях не заходили за остаток сроков WAN-делегации. §3.4 рекомендует дополнительно ограничить preferred lifetime 2700 секундами, valid lifetime — 5400 секундами. Для stale PIO §3.5 требует повторного объявления с двумя нулями и неизменными `A/L`; список объявленных префиксов и флагов рекомендуется сохранять на долговечном носителе. Одна отправка `0/0` не заменяет этот механизм: часть клиентов могла пропустить пакет.[^4][^5]

В `odhcpd` из **25.12.6** `send_router_advert` берёт список адресов LAN и записи прежних PIO, считает остаток сроков, ограничивает его `max_preferred_lifetime` / `max_valid_lifetime` (документированные defaults 45/90 минут для PIO), а preferred дополнительно ограничивает valid. Если прежней записи больше не соответствует адрес либо обработанный адрес уже не preferred, код записывает оба нуля. Для известного префикса он удерживает stale-запись до `now + max_valid_lifetime`. Это время, в течение которого роутер знает, *что отзывать*, а не ещё 90 минут права пользоваться старым источником. Флаги строятся из текущей конфигурации; одно присутствие кода со ссылкой на RFC 9096 не доказывает, что исходные `A/L` восстанавливаются после изменения настроек.[^5][^20][^22][^23]

Скрипт defaults для тега задаёт `piodir=/tmp/odhcpd-piodir`. В этой конфигурации состояние можно перечитать после перезапуска демона в пределах той же загрузки, но оно не переживёт полную перезагрузку OpenWrt. При persistent-каталоге проверьте, что он смонтирован и доступен к запуску сервиса и что файлы действительно обновляются. В закреплённом коде запись идёт через временный файл с `fsync` и переименованием; частоту записи определяют изменения PIO. Сразу переносить каталог на flash без проверки смысла и частоты обновлений не стоит: в #405 описана повторная перезапись при нескольких адресах одного префикса.[^5][^21][^22][^27]

Если LAN выдаёт `IA_NA` или делегирует префикс следующему роутеру, захват одних RA недостаточен. RFC 9096 требует сообщать нулевые сроки stale-назначений в DHCPv6 Reply на Request/Renew/Rebind и инициировать Reconfigure, если стороны это поддерживают. В рассматриваемом `dhcpv6-ia.c` есть отправка Reconfigure для подходящих назначений и ветки добавления прежних адресов/префиксов с нулевыми сроками; это не подтверждение, что все bindings сохраняются и восстанавливаются после холодного старта. SLAAC PIO-файл и stateful DHCPv6 требуют разных проверок.[^4][^5][^22][^34]

## 4. Свежий `/64` может получить нули по ошибке

Ноябрьский исправляющий PR odhcpd **#438** важен потому, что симптом играет роль ложного подтверждения смены префикса. В #387 на LAN у самого роутера одновременно были новый preferred и старый deprecated адреса **того же `/64`**, в том числе с настройкой `ip6ifaceid 'random'`. В `netifd` генерация случайного IID меняет младшие 64 бита; сохранение старого адреса у роутера в deprecated-состоянии и двухчасовое правило на клиенте — разные места с разными таймерами. Смотрите на префикс с его длиной, не сравнивайте адреса целиком.[^7][^18][^24][^25]

Как устроен дефект в закреплённом `router.c`: цикл находит один PIO для совпадающего префикса, но устанавливает его сроки внутри обработки **каждого адреса**. Если строка с deprecated-адресом обрабатывается после preferred, она может перезаписать ненулевую пару на `0/0`, и клиенты увидят отзыв всё ещё рабочего `/64`. Рядом обнаружился другой эффект той же модели учёта: в #405 несколько адресов заставляли запись PIO меняться даже без смены префикса. Сочетание сообщений `stale` и `piofile updated` само по себе не говорит, что ISP действительно забрал делегацию.[^19][^20][^24][^25][^27]

В коде после мержа #438, **26 ноября**, для PIO берутся максимальные сроки пригодных записей, а решение пометить префикс stale принимается после объединения. Для хранения используется объявленный префикс, а не полный адрес интерфейса. Автор PR описывает тест с двумя порядками адресов в network namespace; участник #387 сообщил об исчезновении петли на устройстве с **25.12.6 и применённым патчем**, после очистки старого состояния. Такой результат полезен, но не изолирует эффект очистки и не делает патч частью октябрьского тега. Тег по-прежнему указывает на июньский `odhcpd` с исходной веткой перезаписи; на установленной системе проверьте конкретный пакет, особенно если образ или репозиторий пакетов нестандартный.[^3][^19][^20][^24][^25][^26]

## 5. Проверка без перезапуска сети

Нужна одна временная шкала: состояние до обычного переподключения, сразу после него и после первых RA на каждом затронутом сегменте. Для примеров префиксы `2001:db8:1::/64` и `2001:db8:2::/64` обозначают старую и новую LAN-сети; это документационные адреса, не внешние тестовые цели.[^5][^6][^35]

1. **Роутер, WAN и LAN.** Снимите `ifstatus wan6` и `ifstatus lan` (подставьте имена своих логических интерфейсов), сравните делегацию, назначенный LAN-префикс и сроки. `ifstatus` читает статус интерфейса через ubus. Если PD нет или он не назначен LAN, нет смысла сначала менять параметры SLAAC на ноутбуке.[^4][^16][^18][^30]
2. **Провод, каждый LAN.** На своём сегменте снимите RA, например `tcpdump -ni br-lan -vv icmp6`. Сопоставьте отправителя, `Router Lifetime`, каждый PIO, `A/L` и оба срока. Новый PIO с положительными сроками и старый `0/0` — сигнал обычного отзыва. Если `0/0` получает единственный текущий `/64`, сравните адреса самого роутера в этом префиксе и версию `odhcpd`. Если старый PIO вовсе исчез из RA, проверьте, был ли он сохранён и не пропустил ли клиент рассылку.[^5][^6][^20][^22][^25][^37]
3. **Клиент и новый поток.** На Linux посмотрите `ip -6 addr show dev eth0`, затем `ip -6 route get <IPv6-адрес цели>` для своей достижимой цели, отдельно при необходимости — lookup с `from <исходный IPv6>`. Первое показывает адреса и сроки, второе — решение ядра для заданного запроса, а не результат сетевой доставки. Откройте **новое** IPv6-соединение и проверьте source пакета; сравните со старым соединением, которое приложение могло оставить открытым. RFC 6724 Rule 3 предпочитает не-deprecated адрес среди сопоставимых кандидатов, но не пересаживает открытые сокеты и не отменяет явный выбор приложения.[^7][^9][^28][^29][^36]

Новые соединения, которые используют новый источник, но не получают ответа, нужно расследовать уже как проблему маршрута, политики или внешней достижимости. Если проблема видна только по именам, проверьте RDNSS и его lifetime отдельно от PIO. Обратный симптом тоже обманчив: открывшаяся dual-stack страница не доказывает, что сработал IPv6. Реализация Happy Eyeballs может выбрать IPv4, поэтому для диагностики нужен IPv6-only пробный поток, а не только отметка браузера «страница загрузилась».[^6][^28][^31][^32]

## Дискуссионные вопросы и противоречия

**«Поставим короткие lifetimes — исчезнут обрывы».** Это ограничивает время жизни уже известной клиенту конфигурации после последнего подходящего объявления. При потере RA меньший запас, наоборот, даёт меньше времени до истечения; активный TCP-поток с оставшимся локально valid адресом всё равно потеряется, если его префикс уже недоступен снаружи. Короткие сроки полезны против устаревшего состояния, а для бесшовного перехода нужен период маршрутизации обоих префиксов или восстановление соединения на уровне приложения.[^1][^2][^5][^7]

**«Пусть клиенты пользуются ULA или временными адресами».** ULA разумны для локальных сервисов с локальным DNS, но не заменяют маршрутизируемый GUA для выхода в Интернет. RFC 10076 от ноября 2026 обновляет RFC 6724 и меняет политику для известных локальных ULA; это не утверждение о поддержке нового RFC любым из домашних клиентов. RFC 8981, в свою очередь, описывает временные IID внутри объявленного префикса: новый IID не чинит исчезнувший маршрут к самому префиксу. Поэтому появление нескольких адресов на интерфейсе стоит сначала прочитать как смесь разных целей и сроков, а не как диагноз.[^9][^10][^11][^33]

## Недостаточность данных

Нет сопоставимого прогона стоковой 25.12.6 на разных устройствах, раздельно для WAN reconnect, рестарта `odhcpd` и холодной перезагрузки. Отчёт #387 и тест автора #438 не отвечают, как часто встречается комбинация двух адресов под одним `/64`, и что делают в этих условиях конкретные сборки Android, iOS или Windows. Нет и основания обещать выдержку заданного времени до восстановления: оно зависит от доставки RA, конфигурации клиента и маршрутизации ISP.[^1][^5][^24][^25]

## Заключение

Проверяйте три наблюдения в таком порядке: **делегация действительно сменилась → RA отзывает именно старый префикс → новый поток выходит с нового адреса**. Старый `deprecated` в списке адресов при работающем новом потоке — не повод сбрасывать сеть. Нулевые сроки для рабочего `/64` на OpenWrt 25.12.6 — повод проверить несколько адресов одного префикса и наличие исправления #438, а не крутить клиентские таймеры наугад. Повторите ту же проверку на каждом LAN и отдельно после выключения и включения роутера: временный PIO-файл не переживает холодный старт.[^5][^7][^20][^21][^24][^25][^28]

## Quality Metrics

| Metric | Value |
|---|---|
| Sources found | 93 |
| Sources read | 39 |
| Sources cited | 39 |
| Count units | Found: уникальные URL кандидатов без фрагментов и служебных записей о статусе; read/cited: разные документы или исходные файлы |
| Academic sources | 1 |
| Official/documentation | 36 |
| Issue reports | 2 |
| Citation coverage | 100% (25/25) |
| Words (main text) | 2119 |
| Counter-arguments searched | Yes |
| Research rounds | 3 |
| Questions emerged | 6 |
| Questions resolved | 5 |
| Questions insufficient data | 1 |

[^1]: F. Gont, J. Žorž, R. Patterson. "Reaction of IPv6 Stateless Address Autoconfiguration (SLAAC) to Flash-Renumbering Events." RFC 8978, March 2021. https://www.rfc-editor.org/rfc/rfc8978.txt
[^2]: F. Baker, E. Lear, R. Droms. "Procedures for Renumbering an IPv6 Network without a Flag Day." RFC 4192, September 2005. https://www.rfc-editor.org/rfc/rfc4192.txt
[^3]: OpenWrt. "Release v25.12.6." GitHub, October 2026. https://github.com/openwrt/openwrt/releases/tag/v25.12.6
[^4]: T. Mrugalski et al.. "Dynamic Host Configuration Protocol for IPv6 (DHCPv6)." RFC 9915, §§6.3, 21.21–21.22, January 2026. https://www.rfc-editor.org/rfc/rfc9915.txt
[^5]: F. Gont et al.. "Improving the Reaction of Customer Edge Routers to IPv6 Renumbering Events." RFC 9096, §§3–4, August 2021. https://www.rfc-editor.org/rfc/rfc9096.txt
[^6]: T. Narten et al.. "Neighbor Discovery for IP version 6 (IPv6)." RFC 4861, §§4.2, 4.6.2, 6.3.4, September 2007. https://www.rfc-editor.org/rfc/rfc4861.txt
[^7]: S. Thomson, T. Narten, T. Jinmei. "IPv6 Stateless Address Autoconfiguration." RFC 4862, §§5.5.3–5.5.4, September 2007. https://www.rfc-editor.org/rfc/rfc4862.txt
[^8]: H. Singh, W. Beebee, E. Nordmark. "IPv6 Subnet Model: The Relationship between Links and Subnet Prefixes." RFC 5942, July 2010. https://www.rfc-editor.org/rfc/rfc5942.txt
[^9]: D. Thaler et al.. "Default Address Selection for Internet Protocol Version 6 (IPv6)." RFC 6724, §5, September 2012. https://www.rfc-editor.org/rfc/rfc6724.txt
[^10]: N. Buraglio, T. Chown, J. Duncan. "Prioritizing Known-Local IPv6 ULAs Through Address Selection Policy." RFC 10076, November 2026. https://www.rfc-editor.org/rfc/rfc10076.txt
[^11]: R. Hinden, B. Haberman. "Unique Local IPv6 Unicast Addresses." RFC 4193, October 2005. https://www.rfc-editor.org/rfc/rfc4193.txt
[^12]: Linux. "IP Sysctl." Documentation/networking/ip-sysctl.rst, v6.18. https://raw.githubusercontent.com/torvalds/linux/v6.18/Documentation/networking/ip-sysctl.rst
[^13]: F. Gont, J. Žorž, R. Patterson. "Improving the Robustness of Stateless Address Autoconfiguration (SLAAC) to Flash Renumbering Events." Internet-Draft draft-ietf-6man-slaac-renum-14, §§5.3, 5.5, July 2026, work in progress. https://www.ietf.org/archive/id/draft-ietf-6man-slaac-renum-14.txt
[^14]: OpenWrt. "package/network/ipv6/odhcp6c/Makefile." v25.12.6. https://raw.githubusercontent.com/openwrt/openwrt/v25.12.6/package/network/ipv6/odhcp6c/Makefile
[^15]: OpenWrt. "dhcpv6.sh." v25.12.6. https://raw.githubusercontent.com/openwrt/openwrt/v25.12.6/package/network/ipv6/odhcp6c/files/dhcpv6.sh
[^16]: OpenWrt. "dhcpv6.script." v25.12.6. https://raw.githubusercontent.com/openwrt/openwrt/v25.12.6/package/network/ipv6/odhcp6c/files/dhcpv6.script
[^17]: OpenWrt. "package/network/config/netifd/Makefile." v25.12.6. https://raw.githubusercontent.com/openwrt/openwrt/v25.12.6/package/network/config/netifd/Makefile
[^18]: OpenWrt netifd. "interface-ip.c." cbb83a18, `generate_ifaceid`, `interface_set_prefix_address`, `interface_update_prefix`. https://raw.githubusercontent.com/openwrt/netifd/cbb83a1857407a28a63dc09412a1f209195914ef/interface-ip.c
[^19]: OpenWrt. "package/network/services/odhcpd/Makefile." v25.12.6. https://raw.githubusercontent.com/openwrt/openwrt/v25.12.6/package/network/services/odhcpd/Makefile
[^20]: OpenWrt odhcpd. "src/router.c." 5d7be43f, `router_stale_ra_pio`, `send_router_advert`. https://raw.githubusercontent.com/openwrt/odhcpd/5d7be43f8b9dec0eb47e245cfab81108bb131273/src/router.c
[^21]: OpenWrt. "odhcpd.defaults." v25.12.6. https://raw.githubusercontent.com/openwrt/openwrt/v25.12.6/package/network/services/odhcpd/files/odhcpd.defaults
[^22]: OpenWrt odhcpd. "src/statefiles.c." 5d7be43f, PIO state files. https://raw.githubusercontent.com/openwrt/odhcpd/5d7be43f8b9dec0eb47e245cfab81108bb131273/src/statefiles.c
[^23]: OpenWrt odhcpd. "README.md." 5d7be43f, DHCP/RA options. https://raw.githubusercontent.com/openwrt/odhcpd/5d7be43f8b9dec0eb47e245cfab81108bb131273/README.md
[^24]: OpenWrt odhcpd tracker. "odhcpd: RFC 9096 piodir causes permanent stale prefix loop after wan reconnect, LAN devices only get ULA addresses." Issue #387, March–November 2026. https://github.com/openwrt/odhcpd/issues/387
[^25]: OpenWrt odhcpd. "router: fix RFC 9096 PIO handling with multiple addresses per prefix." PR #438, merged November 26, 2026. https://github.com/openwrt/odhcpd/pull/438
[^26]: OpenWrt odhcpd. "src/router.c." 3ea6317f, `send_router_advert`. https://raw.githubusercontent.com/openwrt/odhcpd/3ea6317fc7e28d5e4522334099b63609267b3c2c/src/router.c
[^27]: OpenWrt odhcpd tracker. "rfc9096: br-lan: changed x-> y and piofile updated messages repeated in log." Issue #405, July 2026. https://github.com/openwrt/odhcpd/issues/405
[^28]: iproute2. "ip-route(8) – Linux manual page." section `ip route get`. https://man7.org/linux/man-pages/man8/ip-route.8.html
[^29]: iproute2. "ip-address(8) – Linux manual page." sections `valid_lft`, `preferred_lft`. https://man7.org/linux/man-pages/man8/ip-address.8.html
[^30]: OpenWrt. "ifstatus." v25.12.6. https://raw.githubusercontent.com/openwrt/openwrt/v25.12.6/package/network/config/netifd/files/sbin/ifstatus
[^31]: J. Jeong et al.. "IPv6 Router Advertisement Options for DNS Configuration." RFC 8106, §5.1, March 2017. https://www.rfc-editor.org/rfc/rfc8106.txt
[^32]: D. Schinazi, T. Pauly. "Happy Eyeballs Version 2: Better Connectivity Using Concurrency." RFC 8305, §§1, 5, December 2017. https://www.rfc-editor.org/rfc/rfc8305.txt
[^33]: F. Gont et al.. "Temporary Address Extensions for Stateless Address Autoconfiguration in IPv6." RFC 8981, February 2021. https://www.rfc-editor.org/rfc/rfc8981.txt
[^34]: OpenWrt odhcpd. "src/dhcpv6-ia.c." 5d7be43f, DHCPv6 stateful assignments and reconfiguration. https://raw.githubusercontent.com/openwrt/odhcpd/5d7be43f8b9dec0eb47e245cfab81108bb131273/src/dhcpv6-ia.c
[^35]: G. Huston, A. Lord, P. Smith. "IPv6 Address Prefix Reserved for Documentation." RFC 3849, July 2004. https://www.rfc-editor.org/rfc/rfc3849.txt
[^36]: Linux. "net/ipv6/addrconf.c." v6.18, PIO lifetimes and source address selection. https://raw.githubusercontent.com/torvalds/linux/refs/tags/v6.18/net/ipv6/addrconf.c
[^37]: The Tcpdump Group. "tcpdump(1) man page." capture and verbosity options. https://www.tcpdump.org/manpages/tcpdump.1.html
[^38]: E. C. Rye, R. Beverly, kc claffy. "Follow the Scent: Defeating IPv6 Prefix Rotation Privacy." arXiv:2102.00542v2, §§1–2, December 2021. https://arxiv.org/html/2102.00542v2
[^39]: OpenWrt. "openwrt-25.12.6-x86-64.manifest." x86/64, release 25.12.6. https://downloads.openwrt.org/releases/25.12.6/targets/x86/64/openwrt-25.12.6-x86-64.manifest
