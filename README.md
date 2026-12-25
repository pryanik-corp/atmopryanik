# atmopryanik 1.0.2

**atmopryanik — это форк сборки UltraNX (Ultra).** Проект взят за основу у UltraNX (redraz) и переименован: все упоминания Ultra заменены на atmopryanik, добавлена своя заставка и обновление с GitHub. Это не оригинальная разработка с нуля, а переработанный форк.

Сборка Atmosphere CFW для Nintendo Switch (Hekate + Atmosphère + Sphaira + Ultrahand Reload + atmopryanik Tuner).

Текущая версия: **1.0.2**.

- Автор форка и обновлений: [pryanik-corp/atmopryanik](https://github.com/pryanik-corp/atmopryanik)
- Обновления: [github.com/pryanik-corp/atmopryanik/releases](https://github.com/pryanik-corp/atmopryanik/releases/latest)

## Установка

Скопируйте содержимое репозитория (папки `atmosphere`, `bootloader`, `config`, `switch`, `SaltySD`, `warmboot_mariko`, файлы `exosphere.ini`, `hbmenu.nro`, `payload.bin`) в корень SD-карты. Файл `hbmenu.nro` содержит Sphaira 1.1.6.

## Обновление

### Atmopryanik Updater

В приложении `Atmopryanik Updater` (AIO-Switch-Updater) верхняя вкладка `Обновить Atmopryanik` показывает текущую версию Atmopryanik, версию Atmosphere, тип консоли (Erista/Mariko) и кнопку `Atmopryanik 1.0.2` — она скачивает и распаковывает `atmopryanik.zip` из последнего релиза GitHub в корень SD. Если установлена не Atmopryanik, приложение сообщает об этом. Вкладка `Скачать прошивку` берёт списки из локального `nx-links.json` (THZoria/NX_Firmware), старая вкладка `Сторонние загрузки` отключена. После распаковки Atmopryanik Updater перезагружает консоль в специальный payload AIO, который применяет `.aio`-файлы (`package3` и `stratosphere.romfs`).

### atmopryanik Tuner

В пакете `switch/.packages/atmopryanik Tuner` раздел Updater — `Update All` скачивает обновления с релизов `pryanik-corp/atmopryanik` (`atmopryanik-tuner.zip`, `HOC.zip`, `atmocam-*.zip`).

## Заставка

- `bootloader/res/bootscreen.bmp` (и иконки `atmo_cfw.bmp`, `atmo_sm.bmp`, `atmo_fusee_nobox.bmp`) — заставка Hekate: логотип Atmosphère, крупная надпись `atmopryanik`, в правом нижнем углу значок GitHub и ник `pryanik-corp/atmopryanik`.
- `atmosphere/package3` — встроенный splash-экран при запуске Atmosphère (вместо логотипа Nintendo): собственный экран с крупным знаком GitHub и надписью `pryanik-corp/atmopryanik` слева. Вшит официальным скриптом Atmosphère `utilities/insert_splash_screen.py` (изображение 1280×720).

## Благодарности

Сборка основана на UltraNX (redraz), Atmosphère-NX, Hekate (CTCaer), Ultrahand Overlay (ppkantorski), AIO-Switch-Updater (HamletDuFromage) и других открытых проектов. Внешние ссылки на загрузку сторонних хомбрю в `Data/Updater/Software.ini` ведут на их оригинальные источники.
