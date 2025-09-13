# Zigbee координатор Zigstar LAN V3.1

![RFS_ZIGSTAR](https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR.jpg)

Zigbee координатор в виде сетевого шлюза ZigStar LAN V3.1 от [***DIY&Zi***](https://t.me/Novgorod_DIYZi).

Изначально разработал проект уважаемый [***Radu***](https://t.me/mercenaruss), вся подробная документация опубликована в первоисточнике на сайте [***Zigstar***](https://zig-star.com/) и на [***GitHub***](https://github.com/mercenaruss/zigstar_gateways).

Его разработка на фото ниже.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_OLD.jpg"/>
<br><br>
</div>

Моя версия ZigStar LAN V3.1, является одной из многочисленных реализаций его разработки.

Мой релиз ничем не хуже и не лучше версии V1.0 от ***Radu***, просто я сделал свой. Насколько у меня хорошо получилось, судить естественно Вам, фото ниже.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_ALL.jpg"/>
</div>

## А что же у нас внутри?

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_PCB.jpg"/>
</div>
На фото видно основное отличие это то что я перенес Zigbee модуль на верхнюю строну платы подальше от Wifi антенны ESP32. Еще убрана ненужная кнопка RST, и заменена микросхема UART на более компактную.

Так как посадочное у модулей одинаковое, то можно устанавливать любой из двух модулей:

1. модуль RF-BM-2652P2 с чипом CC2652P1 (для данного чипа релизы прошивок координатора выпускаются с 11/2020 )
2. модуль RF-BM-2652P4 с чипом CC2652P7 (для данного чипа релизы прошивок координатора выпускаются с 05/2023 )

Разница между чипами выделена в таблицах ниже, CC2652P7 более современный чип с перспективной возможностью поддержки Thread-Matter протокола. Но на сегодня в живой природе существует скудное количество Thread устройств, которые поддерживают данный протокол, и никто не знает, когда начнут массово производиться устройства для него.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_CHIP.jpg"/>
</div>

## Чем его кормить и в куда его включать? Питание/Подключение к LAN

**Устройство питается через Type-C напряжением 5V и ток потребления не более 0.20А!(при не включенном Wifi)**

* Не 9-20 вольт, а именно 5 вольт!
* подойдет любой стандартный зарядный блок для телефона с выходом 5 вольт и током до 2 ампер
* пожалуйста, не используйте ново-модные скоростные автоматические зарядки, они могут создавать сильные помехе работе Zigbee сети.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_POWER.jpg"/>
</div>

Для подключения устройства к локальной сети используйте стандартный Lan кабель с разъёмом RJ45.

Альтернативный вариант питания устройства возможен через активный POE сплиттер совместимый с IEEE802.3af/at PoE. Это означает, что сплиттер питается через ethernet кабель напряжением от 37v до 57v от POE коммутатора, преобразует данное напряжение в 5v и выдает его в разъём usb type-C. Показано на фото ниже.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_POE.jpg"/>
</div>

После подключения устройства к локальной сети и подачи на него питания через usb-C, Ваш роутер назначит ему IP адрес (DHCP включен в шлюзе по умолчанию) и Вы сможете по этому адресу зайти в веб его интерфейс. (настоятельно рекомендую фиксировать назначенный IP и MAC адрес  на стороне роутера, а не на стороне шлюза). Ниже на фото представлен внешний вид WEB интерфейса устройства.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_XZG_WEB.jpg"/>
</div>

## Настройка устройства и подключение.

Никаких дополнительных настроек шлюз не требует и запускается в режиме координатора сразу после прописывания его в настройках Zigbee2mqtt.

Установка и настройка самого Zigbee2mqtt описана подробно у его разработчика на его сайте [***zigbee2mqtt.io***](https://www.zigbee2mqtt.io/guide/installation/).

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_Z2M.jpg"/>
</div>

Прописать требуется в интерфейс только следующее:

* путь для папки zigbee2mqtt (на фото выше как пример ***zigbee2mqtt_lan***)
* в секции serial указать port и тип адаптера

После того как запустите первый раз Z2M, вместо WEB интерфейса сначала Вам будет предложено поменять ключевые настройки (канал,топик,panID и т.п.) и только после этого Вам станет доступен WEB от Z2M.

## Обновление прошивок через WEB интерфейс

Данный шлюз состоит из двух отделяемых модулей. Первый модуль это WT32-ETH01 - ESP32 to Ethernet. Второй модуль это Zigbee координатор с UART выходом для передачи данных в первый модуль.

Соответственно, прошивки тоже две. Первая для ESP32 и вторая для Zigbee.

Прошивку ESP32 можно обновить через WEB интерфейс устройства через OTA, как показано на фото ниже.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_XZG_up-esp.jpg"/>
</div>

Прошивку Zigbee тоже можно обновить через WEB интерфейс устройства через OTA, фото ниже.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_XZG_up-zigbee.jpg"/>
</div>

Если Вам потребуется очистить NVRAM вашего Zigbee координатора, то сделайте так как указана на фото ниже.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_XZG_erase.jpg"/>
</div>

## Как прошить ESP модуль в Zigstar через USB?

Если у Вас был ранее куплен или самостоятельно собран Zigstar, и в нем старый релиз прошивки Zigstar GW такой как на скрине ниже.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_OLDWEB.jpg"/>
</div>

Заменить его на новый релиз XZG можно только полной перепрошивкой через компьютер и USB порт.

Обновить через WEB ОТА старый релиз Zigstar GW  до нового XZG **НЕЛЬЗЯ**!

Прошивку для ESP32 модуля можно скачать с [***GitHub***](https://github.com/xyzroe/XZG/releases) (**качаем только актуальный НЕ БЕТА FULL релиз прошивки**).

**Программа для прошивки ESP модуля** - [***NodeMCU-PyFlasher***](https://github.com/marcelstoer/nodemcu-pyflasher/releases/download/v4.0/NodeMCU-PyFlasher-4.0-x64.exe).

Далее надо разобрать свой Zigstar(снять корпус) и посмотреть, в каком положении/состоянии пины UART на основной плате, фото ниже как и в каком положении они могут быть на разных платах.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_MODE.jpg"/>
</div>

* Для прошивки ESP модуля (для старой платы) перемычки не должны быть запаяны или дипы (для новой платы) выставляют так как на фото слева.
* Для прошивки Zigbee модуля (**обязательно убрать ESP модуль**) перемычки должны быть запаяны (для старой платы) или дипы подняты вверх (для новой платы) как на фото справа.

Далее (**только для прошивки ESP**)  нужно зажать кнопку "BOOT" на плате и, не отпуская кнопку, подключить к USB компьютера и прошить согласно скрину ниже.

<div align="center">
<img src="https://github.com/DIYZi/RFS_ZIGSTAR_V3/blob/main/images/RFS_ZIGSTAR_up-esp-usb.jpg"/>
</div>

## Видео обзоры по теме Lan координаторов и работы с ними

> [!TIP]
> Настоятельно не рекомендую следовать пошагово этим обзорам, они устаревают за 1-2 недели! Буквально с выходом нового релиза/обновления вносятся глобальные изменения в конфигурации и способы настроек. Поэтому я рекомендую включать голову и читать только актуальную документацию к соответствующему софту, а ссылки на видео я даю исключительно для общего ознакомления с использованием и понимания принципов настройки Zigbee оборудования.

* [**Ethernet Zigbee шлюз ZigStar, установка нескольких zigbee2mqtt на одном сервере**](https://www.youtube.com/watch?v=KBEaVZyvSgY&t)
* [**ZigStar GW Multitool - приложение для обновления прошивки Zigbee стиков CC2538 и CC2652**](https://www.youtube.com/watch?v=o8u1tMEa9lA)
* [**Home Assistant - Mosquitto broker, Zigbee2mqtt, MQTT - октябрь 2023**](https://www.youtube.com/watch?v=fEu_V1pkjGo)
* [**Сколько устройств можно подключить на Zigbee стик RF-Star CC2652P в zigbee2mqtt?**](https://www.youtube.com/watch?v=vhDZYdSpEH4&pp)
* [**Резервирование серверов с zigbee2mqtt на LAN Zigbee координаторе Zigstar**](https://www.youtube.com/watch?v=g7BpjCrOhk8)

## Вся техническая документация

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/RFS_ZIGSTAR_V3/tree/main/files) <sup>**- Gerber/BOM/Schematic/Firmware для всех кто желает самостоятельно изготовить этот устройство**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/[telink-watermeter-zigbee](https://oshwlab.com/novgorod73/zigstarlan)) <sup>**- Full open source project on EasyEDA**</sup>

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернуться в начало**](https://github.com/DIYZi/RFS_ZIGSTAR_V3/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!

