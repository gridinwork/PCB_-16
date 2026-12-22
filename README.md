# PCB ORA

![PCB ORA: обе платы, вид сверху, 3D](images/top_3d.png)

Две платы: контроллер Rev B (слева) и светодиодный модуль Rev B2 (справа), в одном масштабе. Это последняя версия, файлы от 26.11.2026.

Электроника автономного настольного прибора: управление светом, экран, звук, точное время, питание от USB-C и аккумулятора. Здесь всё для независимой проверки плат.

**Платы пришли?** Что проверить первым, чем и в каком порядке: [docs/FIRST_CHECK.md](docs/FIRST_CHECK.md), [для печати](docs/FIRST_CHECK.pdf).

**Проверяющему:** начните с [TASK.md](TASK.md).

> ⚠️ **Плату 1 нельзя включать без доработок.** Что исправить вручную и как включать: [docs/FIXES_BEFORE_POWER_ON.md](docs/FIXES_BEFORE_POWER_ON.md).
>
> 1. Усилить проводом 0,5 мм² цепь аккумулятора: H1 (контакты 1 и 2) → C5 (контакт 2).
> 2. Таким же проводом соединить F1 (вывод 2) → H6 (контакт 1).
> 3. На `H6` для первого включения поставить перемычку. Потом выключатель от 5 А постоянного тока. SS-12F15 напрямую не использовать.
> 4. Аккумулятор: один элемент и обязательная плата защиты 1S с отключением при коротком замыкании. До подключения измерить: 3,0–4,2 В.
> 5. Экран подключать отдельными проводами по подписям.
> 6. До полного света соединить платы двумя проводами 0,5 мм²: H6.2 → C38.1 и H1.3 → C38.2.
> 7. `R25` не менять: прежний совет был ошибкой.
>
> Плату 2 можно включать отдельно, с ограничением тока. Кабель CN1 сначала прозвонить.

| Плата 1, главная, Rev B | Плата 2, светодиодная, Rev B2 |
|---|---|
| ![Плата 1](board1_main_RevB/3d/3d_iso_front.jpg) | ![Плата 2](board2_led_RevB2/3d/3d_iso_front.jpg) |
| 105 × 75 мм, 4 слоя, ESP32-S3 | Кольцо Ø85 мм, 2 слоя, 28 светодиодов |

Файлы плат от 26.11.2026, по ним платы изготовлены. Под напряжением эта версия ещё не проверялась.

## Документы

| Файл | Что внутри |
|---|---|
| [TASK.md](TASK.md) | Что проверить и в каком виде ответить |
| [docs/TZ.md](docs/TZ.md) | Техническое задание: как должны работать платы |
| [docs/PERIPHERALS.md](docs/PERIPHERALS.md) | Вся внешняя периферия, разъёмы, контакты |
| [CHANGELOG.md](CHANGELOG.md) | История изменений и текущее состояние |
| [docs/DATASHEETS.md](docs/DATASHEETS.md) | Ссылки на даташиты |
| [docs/FIRST_CHECK.md](docs/FIRST_CHECK.md) | Приёмка: осмотр, проверка тестером, первое включение, нормы и графа для результатов |
| [docs/FIXES_BEFORE_POWER_ON.md](docs/FIXES_BEFORE_POWER_ON.md) | Отчёт проверки: доработки, порядок первого включения, соответствие C1–C16, что купить |

## Файлы плат

| | Плата 1 | Плата 2 |
|---|---|---|
| Схема | [PDF](board1_main_RevB/schematic_board1_main_RevB.pdf) | [PDF](board2_led_RevB2/schematic_board2_led_RevB2.pdf) |
| Схема картинками | [папка](board1_main_RevB/schematic_png) | [папка](board2_led_RevB2/schematic_png) |
| Цепи, номиналы, координаты | [нетлист](board1_main_RevB/netlist_board.md) | [нетлист](board2_led_RevB2/netlist_board.md) |
| Gerber и сверловка | [папка](board1_main_RevB/gerber), [zip](board1_main_RevB/PCB1_MainBoard_RevB_Gerber.zip) | [папка](board2_led_RevB2/gerber), [zip](board2_led_RevB2/PCB2_LEDBoard_RevB2_Gerber.zip) |
| BOM и CPL | [BOM](board1_main_RevB/PCB1_MainBoard_RevB_BOM.xlsx), [CPL](board1_main_RevB/PCB1_MainBoard_RevB_CPL.xlsx) | [BOM](board2_led_RevB2/PCB2_LEDBoard_RevB2_BOM.xlsx), [CPL](board2_led_RevB2/PCB2_LEDBoard_RevB2_CPL.xlsx) |
| Слои картинками (2D) | [папка](board1_main_RevB/layers) | [папка](board2_led_RevB2/layers) |
| Чертёж с размерами (2D) | [PDF](board1_main_RevB/2d/drawing_board1.pdf), [DXF](board1_main_RevB/2d/outline_board1.dxf) | [PDF](board2_led_RevB2/2d/drawing_board2.pdf), [DXF](board2_led_RevB2/2d/outline_board2.dxf) |
| 3D-модель | [GLB](board1_main_RevB/3d/board1_main_RevB.glb), [STEP в zip](board1_main_RevB/3d/board1_main_RevB_step.zip) | [GLB](board2_led_RevB2/3d/board2_led_RevB2.glb), [STEP в zip](board2_led_RevB2/3d/board2_led_RevB2_step.zip) |
| 3D-картинки | [папка](board1_main_RevB/3d) | [папка](board2_led_RevB2/3d) |

**Проект EasyEDA Pro:** [easyeda_project/boards_2026-11-26.epro2](easyeda_project/boards_2026-11-26.epro2), обе схемы и обе платы.

**Всё одним архивом:** [PCB_full_package.zip](PCB_full_package.zip)

## Насколько верить файлам

- **Gerber, BOM, CPL** те же, что отправлены на завод.
- **Нетлисты** восстановлены из Gerber-пакета. Если что-то расходится, верен нетлист.
- **Схемы PDF** построены по данным проекта EasyEDA, это не экспорт из самой программы. Цепи сверены с нетлистами плат, расхождений нет.
- **3D-модель** собрана по координатам из CPL. У части деталей корпус похожий или построен по размерам: высоту F1, L3–L5, U3, U21–U23 и светодиодов по модели не проверяйте. Штыревые разъёмы показаны условно. В STEP нет дорожек и надписей, они есть в GLB.
- **Проект `.epro2`** собран из сохранённых данных EasyEDA. Импорт в программу не проверялся.
- Имена цепей и надписи на плате оставлены как есть.

## Осторожно

Не подключайте экран к `H9` напрямую, не сверив порядок контактов: на плате контакт 1 это `GND`, контакт 2 это `5V`.
