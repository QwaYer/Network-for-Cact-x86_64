# План работ: Network-for-Cact x86_64 (CactOS 3.0.0)

Сборник сетевых драйверов CactOS — все out-of-tree модули ядра (`.cctk`)
в одном репозитории под `drivers/`. Репозиторий не содержит собственного кода
драйверов: каждый драйвер — самостоятельный Meson-проект, а этот репозиторий
лишь собирает их вместе и даёт единую точку сборки.

## Состав (см. `drivers.list`)

| Драйвер | Модуль | Шина | Собственный план |
|---|---|---|---|
| `drivers/virtio-net` | `virtio_net.cctk` | PCI | `drivers/virtio-net/PORTING-x86_64.md` |
| `drivers/yukon` | `yukon.cctk` | PCI (poll-only) | `drivers/yukon/PORTING-x86_64.md` |
| `drivers/rt2800usb` | `rt2800usb.cctk` | USB | `drivers/rt2800usb/PORTING-x86_64.md` |

Каждый драйвер перенесён сюда вместе со своей историей (`git subtree`) и
сохраняет собственную нумерацию фаз; план x86_64 ведётся в его подпапке.

## Решения

1. **Сборник, а не слияние кода.** Драйверы лежат в `drivers/<name>/` как есть и
   остаются отдельными Meson-проектами со своими `cross/` и `meson_options.txt`.
2. **Свой список.** `drivers.list` в корне перечисляет подпапки `drivers/`;
   агрегирующий `meson.build` читает его и собирает/раскладывает каждый модуль.
   Список независим от `CactBridge-x86_64/drivers.list` (тот выбирает модули для
   образа) — существующую сборку не трогаем.
3. **Пути по умолчанию** — как у отдельных драйверов: `../CactKernel-x86_64`,
   `../LocalRepoCactOS-x86_64`, cross-файл каждого драйвера.

## Этапы

### Фаза 0 — каркас сборника

### Фаза 1 — перенос драйверов (`drivers/virtio-net`, `drivers/yukon`, `drivers/rt2800usb`)

**Milestone:** `ninja -C build-meson stage` собирает все три `.cctk` и
раскладывает их в `<local_repo>/lib/`.

### Фаза 2 — загрузочный модуль `netdrvrepo`

**Milestone:** `ninja -C build-meson netdrvrepo` собирает все три `.cctk`,
подписывает их (`tools/cact_sign.py` дерева ядра, ECDSA P-256) и упаковывает под
`usr/lib/modules/` в `netdrvrepo.tar.zst` (ustar + `zstd -3`, в корне
репозитория). GRUB кладёт архив третьим Multiboot2-модулем
(`module2 /boot/netdrvrepo.tar.zst netdrvrepo`), ядро отдаёт его in-place как
`/dev/netdrvrepo`; `zstd -dc /dev/netdrvrepo | tar -x - usr/lib/modules/<mod>.cctk`
извлекает модуль, `modload` его грузит. Так сетевые модули едут отдельно от
`localbinrepo` и не занимают его `.bss`-стейдж.

## Проверки

- **Сборка** — `meson setup build-meson && ninja -C build-meson stage`.
- **Архив** — `ninja -C build-meson netdrvrepo` и `zstd -dc netdrvrepo.tar.zst | tar -tvf -`.
- **`readelf -h`** — каждый `.cctk`: `ELF64`/`EM_X86_64`, тип `REL`.

## Открытые вопросы

- **RT2800USB нет в `CactBridge-x86_64/drivers.list`** — модуль собирается
  здесь, но в основной образ (`localbinrepo`) по-прежнему не попадает
  (Wi-Fi-стек, отдельная задача). На загрузочный носитель он попадает в составе
  `netdrvrepo.tar.zst`.
