# atmopryanik (чистая сборка)

Сборка с нуля на последних официальных релизах:

- **Atmosphère 1.12.3** — `atmosphere/` (package3 с собственным splash-экраном atmopryanik), `switch/`, `hbmenu.nro`
- **Hekate v6.5.6 + Nyx 1.9.5** — `bootloader/`, `payload.bin`
- **fusee.bin** (Atmosphère 1.12.3) — `bootloader/payloads/fusee.bin`

## Брендинг

- Заставка Hekate: `bootloader/res/bootscreen.bmp` (720×1280)
- Иконки профилей: `atmo_cfw.bmp`, `atmo_sm.bmp`, `atmo_fusee_nobox.bmp`
- Иконки для Semi Stock / Semi Safe / Full Stock: `sys_cfw_nobox.bmp`, `sys_sm_nobox.bmp`, `stock_nobox.bmp`
- Splash при запуске Atmosphère: вшит в `atmosphere/package3` (собственный экран с GitHub-знаком и `pryanik-corp/atmopryanik` слева)

## Профили загрузки

- `bootloader/hekate_ipl.ini`: `[Atmosphere]`, `[Safe Mode]`, `[Fusee Mode]`
- `bootloader/ini/!more_configs.ini`: `[Semi Stock]`, `[Semi Safe]`, `[Full Stock]`
- `bootloader/nyx.ini`: настройки Nyx
- `exosphere.ini`: настройки Exosphère (blank prodinfo, mem mode)
