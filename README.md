# atmopryanik

**atmopryanik — это форк сборки UltraNX (Ultra).** Проект взят за основу у UltraNX (redraz) и переименован: все упоминания Ultra заменены на atmopryanik, добавлена своя заставка и обновление с GitHub. Это не оригинальная разработка с нуля, а переработанный форк.

Сборка Atmosphere CFW для Nintendo Switch (Hekate + Atmosphère + Ultrahand Reload + atmopryanik Tuner).

## Загрузчик Hekate

Загрузчик Hekate в этой сборке настроен на русском языке. При запуске Hekate показывает меню с профилями `Атмосфера (Atmosphere)`, `Безопасный режим (Safe Mode)` и `Режим Fusée (Fusee Mode)` — см. `bootloader/hekate_ipl.ini`.

- Автор форка и обновлений: [pryanik-corp/atmopryanik](https://github.com/pryanik-corp/atmopryanik)
- Обновления: [github.com/pryanik-corp/atmopryanik/releases](https://github.com/pryanik-corp/atmopryanik/releases/latest)

## Установка

Скопируйте содержимое репозитория (папки `atmosphere`, `bootloader`, `config`, `switch`, `SaltySD`, `warmboot_mariko`, файлы `exosphere.ini`, `hbmenu.nro`, `payload.bin`) в корень SD-карты.

## Обновление

### AIO-Switch-Updater (всё в одном)

В `config/aio-switch-updater/custom_packs.json` уже прописаны пользовательские пакеты:

- `[PACK] atmopryanik` — полная сборка: `https://github.com/pryanik-corp/atmopryanik/releases/latest/download/atmopryanik.zip`
- `[PACK] atmopryanik Tuner` — только пакет тюнера: `https://github.com/pryanik-corp/atmopryanik/releases/latest/download/atmopryanik-tuner.zip`

Откройте `aio-switch-updater` на консоли → вкладка Custom Downloads → выберите пакет. Скрипт скачает последний релиз с GitHub и распакует его в корень SD.

### atmopryanik Tuner

В пакете `switch/.packages/atmopryanik Tuner` раздел Updater — `Update All` скачивает обновления с релизов `pryanik-corp/atmopryanik` (`atmopryanik-tuner.zip`, `HOC.zip`, `atmocam-*.zip`).

## Заставка

- `bootloader/res/bootscreen.bmp` (и иконки `atmo_cfw.bmp`, `atmo_sm.bmp`, `atmo_fusee_nobox.bmp`) — заставка Hekate: логотип Atmosphère, крупная надпись `atmopryanik`, в правом нижнем углу значок GitHub и ник `pryanik-corp/atmopryanik`.
- `atmosphere/package3` — встроенный splash-экран при запуске Atmosphère (вместо логотипа Nintendo): собственный экран с крупным знаком GitHub и надписью `pryanik-corp/atmopryanik` слева. Вшит официальным скриптом Atmosphère `utilities/insert_splash_screen.py` (изображение 1280×720).

## Благодарности

Сборка основана на UltraNX (redraz), Atmosphère-NX, Hekate (CTCaer), Ultrahand Overlay (ppkantorski), AIO-Switch-Updater (HamletDuFromage) и других открытых проектов. Внешние ссылки на загрузку сторонних хомбрю в `Data/Updater/Software.ini` ведут на их оригинальные источники.
