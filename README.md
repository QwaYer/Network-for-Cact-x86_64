# 🌐 Network-for-Cact

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0.0-green.svg?style=for-the-badge" alt="Version: 2.0.0">
  <img src="https://img.shields.io/badge/license-GPLv3-blue.svg?style=for-the-badge" alt="License: GPLv3">
  <img src="https://img.shields.io/badge/arch-x86_64-red.svg?style=for-the-badge" alt="Arch: x86_64">
  <img src="https://img.shields.io/badge/format-cctk-green.svg?style=for-the-badge" alt="Output: *.cctk">
</p>

<p align="center">
  All CactOS <strong>network drivers</strong> in one place — the out-of-tree
  kernel modules (<code>.cctk</code>) gathered under <code>drivers/</code>.
</p>

---

## 📦 Drivers

| Driver | Device | Module | Kind |
|---|---|---|---|
| [`drivers/virtio-net`](drivers/virtio-net) | virtio NIC (0x1AF4:0x1000 / 0x1041) | `virtio_net.cctk` | PCI |
| [`drivers/yukon`](drivers/yukon) | Marvell Yukon Ethernet (0x11AB:0x4354) | `yukon.cctk` | PCI, poll-only |
| [`drivers/rt2800usb`](drivers/rt2800usb) | Ralink RT2800 USB Wi-Fi | `rt2800usb.cctk` | USB |

The list lives in [`drivers.list`](drivers.list) — one `drivers/` subdirectory
per line — and drives this repository's own build.

Each driver is an independent Meson project with its own `cross/`, `README.md`
and `PORTING-x86_64.md`; this repository only collects them and provides a single
build entry point. Every driver is also published as its own repository.

## 🔨 Building

Build every driver and stage its `.cctk` into `../LocalRepoCactOS-x86_64/lib/`:

```sh
meson setup build-meson
ninja -C build-meson stage
ninja -C build-meson distclean
```

Override paths if needed:

```sh
meson configure build-meson -Dkern_root=/path/to/CactKernel-x86_64 -Dlocal_repo=/path/to/LocalRepoCactOS-x86_64
```

A single driver is still built as its own Meson project. Its path options are
resolved relative to the driver's own directory, so pass them absolute:

```sh
meson setup drivers/yukon/build-meson --cross-file drivers/yukon/cross/x86_64-cact-clang.ini \
    -Dkern_root="$PWD/../CactKernel-x86_64" -Dlocal_repo="$PWD/../LocalRepoCactOS-x86_64"
ninja -C drivers/yukon/build-meson stage
```

## 🚚 netdrvrepo — the boot module

Every driver above is also packed into **`netdrvrepo.tar.zst`**, the archive GRUB
hands to the kernel as the `netdrvrepo` Multiboot2 module
(`module2 /boot/netdrvrepo.tar.zst netdrvrepo`) and the kernel serves in place as
**`/dev/netdrvrepo`**:

```sh
ninja -C build-meson netdrvrepo    # → netdrvrepo.tar.zst at the repository root
```

The target builds every driver in `drivers.list`, **signs** each `.cctk`
(ECDSA P-256, via the kernel tree's `tools/cact_sign.py`) and packs them under
`usr/lib/modules/` into a ustar + zstd archive — the same shape as
`firmrepo.tar.zst`. At runtime the archive is not copied anywhere: the kernel
streams a single member straight out of `/dev/netdrvrepo` when a module is asked
for, so a bare name is enough:

```sh
modload yukon.cctk                      # kernel streams it out of /dev/netdrvrepo
```

Extract it by hand only when you want the `.cctk` as a file on disk. The zstd
CLI refuses a character device as a *named* input ("not a regular file"), so the
node is piped in (`cat`) rather than passed as a filename:

```sh
cat /dev/netdrvrepo | zstd -dc | tar -x - -C / usr/lib/modules/yukon.cctk
modload /usr/lib/modules/yukon.cctk
```

The archive is a build product (gitignored); the network driver set rides on its
own boot module, so it is not packed into the `localbinrepo` image.

## 🗂️ Layout

```
Network-for-Cact-x86_64/
├── drivers.list          ← canonical list of bundled drivers
├── meson.build           ← builds and stages every driver in drivers.list
├── netdrvrepo.tar.zst    ← boot module (generated: ninja … netdrvrepo)
└── drivers/
    ├── virtio-net/       ← virtio NIC module
    ├── yukon/            ← Yukon Ethernet module
    └── rt2800usb/        ← Ralink RT2800 USB Wi-Fi module
```

Each `.cctk` is a single relocatable object (`ET_REL`, `-mcmodel=kernel`) that
the kernel's module loader maps and relocates — compiled straight to that file
instead of being archived.
