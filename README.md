# Максим Стародуб · MaxStriX324

**Hardware & Embedded Systems Engineer · C/C++ · STM32 · Power Electronics · Electric Drives · Automotive**

Привет! Я Максим, инженер-схемотехник из Саратова. Занимаюсь разработкой электроники и встроенного ПО, микроконтроллерами, силовой преобразовательной техникой, электроприводом, автомобильными системами и автоматизацией.

Мне интересен **полный цикл разработки**: от идеи и расчётов до схемы, печатной платы, прошивки, измерений, поиска неисправностей и проверки устройства в реальных условиях. Если какую-то операцию приходится повторять много раз, стараюсь написать инструмент, который сделает её автоматически.

**[Персональный сайт](https://maxstrix324.github.io/)** · **[Каталог проектов](https://maxstrix324.github.io/project/)** · **[Автоматизация лаборатории](https://maxstrix324.github.io/project/lab-automation/)** · **[Habr](https://habr.com/ru/users/MaxStriX324/)** · **[DRIVE2](https://www.drive2.ru/users/maxstrix324/)**

## Инженерные направления

- **Embedded и firmware:** C/C++, bare-metal, STM32F103/F405, ESP32/ESP8266, ADC, DMA, таймеры, ШИМ, UART, SPI, I²C, CAN/CANopen, Modbus, RS-485.
- **Силовая электроника:** IGBT/MOSFET, драйверы, DC-link, импульсные источники питания, гальваническая развязка, измерение токов и напряжений.
- **Электропривод:** трёхфазные инверторы, управление электродвигателями, защиты, рекуперация.
- **Автомобильная и EV-электроника:** высоковольтные батареи, зарядка, CAN, диагностика и интеграция оборудования.
- **Схемотехника и PCB:** KiCad, аналоговые измерительные тракты, прототипирование, пайка, работа с осциллографами и логическими анализаторами.
- **Программная автоматизация:** Python, Linux, Docker, базы данных, веб-сервисы, боты и локальные инструменты для инженерной работы.

`C/C++` · `Python` · `Kotlin` · `STM32` · `ESP32` · `ESP8266` · `KiCad` · `Git` · `Linux` · `Docker` · `PostgreSQL` · `CAN/CANopen` · `Modbus` · `RS-485`

<!-- LAB_TOOLS_GENERATED_START -->
## Автоматизация лаборатории — open source

5 открытых утилит для работы с печатными платами, STM32 и лабораторными измерениями. Технические инструкции и ограничения поддерживаются в репозиториях.

| Проект | Задача | Результат |
| --- | --- | --- |
| **[KiCad BOM → ChipDip](https://github.com/MaxStriX324/kicad-bom-chipdip)** | Подготовка BOM для ChipDip | TXT со всеми позициями и CSV для проверки |
| **[KiCad SVG → LaserGRBL](https://github.com/MaxStriX324/kicad-svg-lasergrbl)** | Подготовка слоёв PCB для лазера | PNG, G-code .nc и отчёты по каждой плате |
| **[KiCad DRL → CNC3018](https://github.com/MaxStriX324/kicad-drl-cnc3018)** | Подготовка сверловки для GRBL | GUI, TAP для GRBL, сортировка сверловки |
| **[STM32 ST-Link Flasher](https://github.com/MaxStriX324/stm32-stlink-flasher)** | Прошивка STM32F103/F405 | GUI, запись BIN, verify и лог |
| **[Rigol Oscilloscope Sorter](https://github.com/MaxStriX324/rigol-oscilloscope-sorter)** | Архивирование измерений | Архив после 60 с; Excel: 20 каналов (4 аналоговых CH1–CH4 + 16 цифровых D0–D15) |

**Рабочий процесс:** спецификация компонентов → лазерные изображения платы → сверловка CNC3018 → прошивка STM32 → архивирование измерений.

**Ограничения:** Список ChipDip не является подтверждённым заказом. Для лазера необходимо проверить размер, ноль координат, полярность, мощность и траекторию до запуска. Сверление по контуру не заменяет чистовую фрезеровку; обновлённая версия не проверена на физическом станке. Verify не подтверждает совместимость BIN с платой; аппаратные испытания ещё требуются. Экспорт 20 каналов с DHO924S + PLA2216 подтверждён; разбор отдельных вариантов BIN и форматов требует проверки.

[Описание лабораторной автоматизации на сайте →](https://maxstrix324.github.io/project/lab-automation/)
<!-- LAB_TOOLS_GENERATED_END -->

## Инженерные и аппаратные проекты

### [Библиотека компонентов для KiCad](https://maxstrix324.github.io/project/kicad-component-library/)

Публичная библиотека собственных символов, посадочных мест и 3D-моделей для KiCad 8–10. Есть установщик и обновление для Windows. Среди опубликованных элементов — UCC21750 и каркас трансформатора EC3503; распиновка и некоторые модели пока требуют аппаратной проверки.

`KiCad` · `Schematic Symbols` · `Footprints` · `3D`


### [Nissan Leaf HV Lab](https://maxstrix324.github.io/project/nissan-leaf-hv/)

В проекте собраны HV-батарея Nissan Leaf (24 кВт·ч), PDM и вспомогательные узлы. Исследую Battery-Emulator на ESP32, CAN-обмен и зарядную электронику; отдельно изучаю возможное применение в стационарных системах и автодоме. Интеграция ещё не является готовым испытанным решением. [Подробная публикация на DRIVE2](https://www.drive2.ru/b/741266551264528987/).

`EV` · `CAN` · `Battery` · `High Voltage`

### [ПАЗ-3206 4×4 «Черепаха»](https://maxstrix324.github.io/project/paz-3206/)

Полноприводный автобус как основа для будущего автодома. После демонтажа салона и кузовных работ перенесена аварийная дверь на место пневматической «гармошки» и установлена другая водительская дверь. Подгонка и завершение отдельных кузовных операций продолжаются. Дальше — планировка, новая проводка и инженерные системы. Гибридный привод и солнечная энергетика остаются направлениями исследования, а не готовой конструкцией. [Отчёт о переносе двери](https://www.drive2.ru/l/747022494635931215/).

[Бортжурнал и автомобильные проекты на DRIVE2 →](https://www.drive2.ru/users/maxstrix324/)

### Автомобильные проекты из бортжурналов

- **[ВАЗ-2101](https://www.drive2.ru/r/lada/2101/607893316914131036/)** — переработка электропроводки и блоков предохранителей, доработка тормозов и переход от карбюраторного двигателя к инжекторному. [Материалы по проводке](https://www.drive2.ru/l/607977704431560409/) и [свапу](https://www.drive2.ru/l/741640934973783634/).
- **[Mitsubishi Chariot](https://www.drive2.ru/r/mitsubishi/chariot/679586697725356895/)** — кузовной ремонт, сварка, работа с АКПП F4A22 и двигателем 4G63. [Ремонт кузова](https://www.drive2.ru/l/681805237312303911/) и [работа с коробкой передач](https://www.drive2.ru/l/711813383535472310/).

## AVTOSTAR — автомобильная электроника и локальная автоматизация

Развиваю семейство инженерных проектов **AVTOSTAR — Powered by MaxStriX324**. У проектов разные стадии зрелости; концепции, прототипы и готовые решения обозначаются отдельно. [Обзор семейства и его направлений](https://maxstrix324.github.io/project/avtostar/).

### [AVTOSTAR Road](https://maxstrix324.github.io/project/avtostar-road/)

Исследовательская платформа дорожной телеметрии: автономный регистратор ESP32 с IMU/GPS и microSD, Android-шлюз и серверная аналитика. Базовые узлы проверялись на стенде и в полевых поездках; интеграция платформы продолжается. Исходники доступны в публичных кандидатных ветках, но единая версия firmware/Android/server ещё не принята в main. Проект не является готовым продуктом.

### [AVTOSTAR Home](https://maxstrix324.github.io/project/avtostar-home/)

Модульная локальная автоматизация дома и автодома на ESP8266, ESP-NOW и RS-485. Публично опубликованы исходники KiCad и производственный комплект отладочного модуля ESP-12F; изготовление и испытания физических устройств ещё впереди. [Репозиторий](https://github.com/MaxStriX324/avtostar-smart-home).

### [AVTOSTAR ECU](https://maxstrix324.github.io/project/avtostar-ecu/)

Концепция модульного семейства ECU-4/6/8 на STM32 с планируемой интеграцией rusEFI. Сейчас это проектирование архитектуры и требований, а не готовый испытанный блок управления. [Репозиторий](https://github.com/MaxStriX324/AVTOSTAR-ECU).

## Силовая электроника и расчётные инструменты

### [Flyback Transformer Designer](https://maxstrix324.github.io/project/flyback-transformer-designer/)

Ранний прототип инструмента для предварительного расчёта многобмоточных flyback-трансформаторов в режиме DCM. Результаты не подтверждены проверками электрической безопасности, изоляции и теплового режима. [Репозиторий](https://github.com/MaxStriX324/flyback-transformer-designer).

## Программные проекты

### [900 рук — афиша Саратова и Саратовской области](https://maxstrix324.github.io/project/900-pyk/)

Собственный веб-проект для поиска мероприятий и площадок. Вокруг сайта строится автоматизированный процесс сбора, обработки, проверки и публикации информации из различных источников, а также инфраструктура развёртывания и сопровождения на отдельном Linux-сервере. Сервис работает в production и продолжает развиваться. [Открыть афишу](https://900pyk.club/).

`Django` · `PostgreSQL` · `Docker` · `Caddy` · `Python` · `Self-hosting`

### [WorkBalance для Android](https://maxstrix324.github.io/project/workbalance/)

Локальное Android-приложение для учёта рабочего времени: приход, уход, перерывы, баланс часов, календарь и прогноз времени завершения рабочего дня. Поддерживает русский и английский интерфейсы. [Репозиторий](https://github.com/MaxStriX324/WorkBalance-Android).

`Kotlin` · `Android` · `Offline-first`

### Ранние проекты автоматизации (архив)

Эти репозитории сохранены как часть истории обучения. **Давно не поддерживаются и не предназначены для современной эксплуатации.**

- **[telegram_vk_chat_bot](https://github.com/MaxStriX324/telegram_vk_chat_bot)** — общая логика чат-бота для Telegram и ВКонтакте.
- **[poster_vk](https://github.com/MaxStriX324/poster_vk)** — отложенная публикация записей ВКонтакте через сообщения.

## Обо мне

Первое высшее образование — **материаловедение и технологии материалов**; также обучаюсь в магистратуре по направлению **электроэнергетики и электротехники**. Мне близка работа на пересечении механики, материалов, программирования и электроники.

Часть профессиональных разработок не может быть опубликована полностью. Здесь собираю личные проекты, открытые инструменты и технические материалы, которыми могу поделиться.

## English / About me

I'm **Maksim Starodub (MaxStriX324)**, a hardware and embedded systems engineer based in Saratov. My work and personal projects span **STM32, power electronics, motor drives, EV systems, CAN, PCB design, measurement and automation**.

I enjoy end-to-end engineering, from schematics and firmware to prototypes, oscilloscope measurements and testing on real hardware. I also publish small open-source tools that streamline PCB manufacturing and laboratory workflows.

**Portfolio:** [maxstrix324.github.io](https://maxstrix324.github.io/) · **Open-source lab tools:** [Lab Automation](https://maxstrix324.github.io/project/lab-automation/)

## Связь и публикации

[Персональный сайт](https://maxstrix324.github.io/) · [GitHub](https://github.com/MaxStriX324) · [Habr](https://habr.com/ru/users/MaxStriX324/) · [DRIVE2](https://www.drive2.ru/users/maxstrix324/) · [Telegram](https://t.me/MaxStriX324) · [VK](https://vk.ru/maxstrix324) · [YouTube](https://www.youtube.com/@MaxStriX324) · [RUTUBE](https://rutube.ru/channel/6327951/) · [Дзен](https://dzen.ru/maxstrix324) · [Пикабу](https://pikabu.ru/@MaxStriX324)

---

*Интереснее всего не просто придумать устройство, а понять, как оно работает, собрать и довести до результата.*
