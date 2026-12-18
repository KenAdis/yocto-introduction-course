# Notes

U-Boot built from upstream source and booted to the `U-Boot>` prompt:

- on a real **Raspberry Pi 5**, over the serial console
  (`serial-output-rpi5.log`);
- on an emulated **Raspberry Pi 4**, in QEMU 11.0.3 built from source
  (`serial-output-rpi4.log`).

The same `u-boot.bin` is used for both boards.

## Contents

| Path                     | What it is                                               |
| ------------------------ | -------------------------------------------------------- |
| `u-boot/`                | Submodule: upstream U-Boot, tag `v2026.07` (`ece349ad`)  |
| `firmware/`              | Submodule: `raspberrypi/firmware`, `master` at `65b6a5a` |
| `qemu/`                  | Submodule: QEMU, tag `v11.0.3` (`aeec49e`)               |
| `boot-rpi4/`             | Boot partition contents for the Raspberry Pi 4           |
| `boot-rpi5/`             | Boot partition contents for the Raspberry Pi 5           |
| `serial-output-rpi5.log` | Serial console capture, real Raspberry Pi 5              |
| `serial-output-rpi4.log` | Console capture, Raspberry Pi 4 emulated in QEMU         |

The sources are submodules, not copies: the repo stores only their URL and the
exact commit used. To get them:

```sh
git submodule update --init --recursive
```

All three are marked `shallow = true` in `.gitmodules`, so only the pinned
commit is fetched. `git submodule add` cannot take a tag, so each was first
shallow-cloned at the tag (`git clone --depth=1 --branch <tag>`) and then
registered with `git submodule add <url> <path>`, which reuses the existing
clone and records its commit.

## Toolchain

- Compiler: `aarch64-linux-gnu-gcc` 13.3.0 (Ubuntu 13.3.0-6ubuntu2~24.04.2)
- Host: Ubuntu 24.04
- Extra host packages: `bison` and `flex` (Kconfig generates its parser with
  them; without `bison` the configure step fails with `bison: not found`)

## Build

```sh
git clone --depth=1 --branch v2026.07 https://github.com/u-boot/u-boot.git
cd u-boot
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64
make O=build rpi_arm64_defconfig
make O=build -j$(nproc)
```

`O=build` is an out-of-tree build: every generated file goes into `build/`
inside the source folder, and the source files stay untouched. U-Boot's own
`.gitignore` ignores `/build*`.

`-j$(nproc)` runs as many build jobs in parallel as there are CPU cores.

Firmware:

```sh
git clone --depth=1 --single-branch --branch master \
    https://github.com/raspberrypi/firmware.git
```

## Board and defconfig

- Architecture: 64-bit (ARM64, `aarch64-linux-gnu-` toolchain).
- Defconfig: `rpi_arm64_defconfig`.

From `doc/board/broadcom/raspberrypi.rst`, `rpi_arm64_defconfig` covers the
Raspberry Pi 3, 4, 400, CM3/CM4 and Zero 2 W. It does not embed a device
tree: it uses the one the firmware loads and passes on. That is why one
`u-boot.bin` works on both boards here; only the DTB differs. The Raspberry Pi
5 is not in that list, but it booted (the log shows `devicetree: board`, the
DTB from the firmware).

`rpi_4_defconfig` would also work for the Raspberry Pi 4, but it is specific to
that board.

## Boot files

| File                       | Pi 4 | Pi 5 | Source                    |
| -------------------------- | :--: | :--: | ------------------------- |
| `u-boot.bin`               | yes  | yes  | `u-boot/build/u-boot.bin` |
| `bcm2711-rpi-4-b.dtb`      | yes  |      | `firmware/boot/`          |
| `bcm2712-rpi-5-b.dtb`      |      | yes  | `firmware/boot/`          |
| `start4.elf`               | yes  |      | `firmware/boot/`          |
| `fixup4.dat`               | yes  |      | `firmware/boot/`          |
| `overlays/disable-bt.dtbo` | yes  |      | `firmware/boot/overlays/` |
| `config.txt`               | yes  | yes  | written by hand           |

Both DTBs come from the firmware repo, not from the U-Boot build. With
`rpi_arm64_defconfig` the firmware's DTB is the one U-Boot actually runs with,
so the two must match. The U-Boot build does produce a `bcm2711-rpi-4-b.dtb`
too, but it differs from the firmware's copy, and it has no `bcm2712` DTB at
all.

### Raspberry Pi 4 `config.txt`

```ini
enable_uart=1         # turn on the UART on GPIO 14/15
kernel=u-boot.bin     # firmware loads U-Boot instead of a Linux kernel
arm_64bit=1           # start the ARM cores in 64-bit mode
dtoverlay=disable-bt  # give the PL011 UART back from Bluetooth to the console
```

On the Pi 4, Bluetooth uses the good PL011 UART by default and the console gets
the mini-UART, whose baud rate follows the GPU clock. `disable-bt` moves the
console to the PL011 so U-Boot and the kernel share one stable UART.

### Raspberry Pi 5 `config.txt`

```ini
kernel=u-boot.bin
arm_64bit=1
```

The Pi 5 has a dedicated 3-pin debug UART connector, which is the console by
default and is not shared with Bluetooth, so neither `enable_uart` nor
`disable-bt` is needed.

## Answers to the task questions

**Full vs shallow clone.** `--depth=1 --branch <tag>` downloads one commit: much
faster and smaller than the full history (over 100,000 commits). The cost is no
history: no `git log`, `git bisect`, or switching to another release without
fetching more (`git fetch --unshallow`). A full clone matters when developing
or bisecting a regression; for building one known release, shallow is enough.

**DTB naming.** `<SoC>-rpi-<model>-<variant>.dtb`. Raspberry Pi 4 Model B is
`bcm2711-rpi-4-b.dtb`; a Raspberry Pi 2 Model B is `bcm2836-rpi-2-b.dtb`.

**Which firmware files the Pi 4 needs.** `start4.elf`, `fixup4.dat` and the
`disable-bt` overlay. It skips `bootcode.bin`: on the Pi 4 that first stage
lives in the on-board SPI EEPROM, while the Pi 1/2/3 load it from the SD card.

**Why `start*.elf` differs.** It is the VideoCore GPU firmware, built per GPU
generation: `start.elf` for the BCM2835/6/7 GPU (Pi 1/2/3), `start4.elf` for the
BCM2711 (Pi 4). The `fixup*.dat` file must match its `start*.elf` (it sets the
memory split). Variants such as `start4x.elf` (extra codecs) and `start4cd.elf`
(cut-down) exist as well.

**Raspberry Pi 5.** It needs no `start*.elf`, `fixup*.dat` or `bootcode.bin`:
all of its boot firmware is in the EEPROM. The log shows the EEPROM bootloader
reading `config.txt`, the DTB, and `u-boot.bin` straight from the FAT
partition.

## Boot result (Raspberry Pi 5)

Captured with `tio /dev/ttyACM0`. Boot chain, as seen in the log:

1. EEPROM bootloader (`BOOTLOADER release VERSION:57db150d`) finds the FAT32
   partition and reads `config.txt`.
2. Loads `bcm2712-rpi-5-b.dtb` and `u-boot.bin`.
3. `armstub8-2712.bin` not found, so it uses its built-in ARM Trusted Firmware
   (`BL31: v2.6`).
4. `U-Boot 2026.07 (Dec 18 2026 - 13:05:34 +0100)` starts, with 8 GiB of DRAM
   detected, and stops at the `U-Boot>` prompt.

The failures after that are expected at this stage: there is no OS on the card
yet, so the EFI boot manager finds nothing to load (`Boot failed (err=-14)`).

## Boot result (Raspberry Pi 4, emulated in QEMU)

Run from `u-boot/build/`:

```sh
qemu-system-aarch64 -M raspi4b -kernel u-boot.bin \
    -dtb arch/arm/dts/bcm2711-rpi-4-b.dtb \
    -display none -serial null -serial mon:stdio
```

- `-M raspi4b` emulates a Raspberry Pi 4 Model B.
- `-kernel` and `-dtb` load U-Boot and the device tree directly into memory.
  QEMU does the job of the GPU firmware itself, so `start4.elf`, `fixup4.dat`
  and `config.txt` are not used.
- `-serial null -serial mon:stdio`: the first emulated UART (the PL011) is
  discarded and the second (the mini-UART) goes to the terminal. U-Boot's
  console is on the mini-UART here, because QEMU does not apply the
  `disable-bt` overlay.
- `mon:stdio` also gives access to the QEMU monitor: `Ctrl-A` then `X` quits.
- The `-dtb` path is relative to the current directory. From `boot-rpi4/` it
  is `-dtb bcm2711-rpi-4-b.dtb`.

U-Boot reaches the `U-Boot>` prompt. Differences from real hardware, all from
the emulated board, not from U-Boot:

- `DRAM: 960 MiB`: QEMU's `raspi4b` model has less memory than a real board.
- `USB DWC2` and `Net: No ethernet found`: QEMU emulates the older DWC2 USB
  controller, and not the Pi 4's PCIe, USB 3 (XHCI) or GENET Ethernet.
- `Card did not respond to voltage select! : -110`: no SD card image was
  attached (`-sd` not given), so there is nothing to boot.


## QEMU

QEMU 11.0.3, built from source:

```sh
cd qemu
mkdir build && cd build
../configure --prefix=/usr/local --target-list=aarch64-softmmu --enable-slirp \
    --disable-docs --disable-gtk --disable-sdl --disable-vnc \
    --disable-curses --disable-spice --disable-guest-agent
make -j$(nproc)
sudo make install
```

- `--target-list=aarch64-softmmu` builds one emulator, `qemu-system-aarch64`
  (a whole ARM64 machine), instead of one for every supported architecture.
  That brings the build down to about 3,300 steps.
- `--enable-slirp` gives user-mode networking without root or a host bridge.
- The `--disable-*` options drop the display front-ends and extras that are not
  needed for a serial console.
- `KVM support: NO` is expected: KVM only speeds up guests with the host's
  CPU architecture, and an ARM64 guest on an x86 host is fully emulated.

`sudo make install` copies the programs to `/usr/local/bin` (on `PATH`) and
the data files to `/usr/local/share/qemu`. Meson records every installed file
in `build/meson-logs/install-log.txt`, and `sudo ninja uninstall` in `build/`
removes them.

`make install DESTDIR=<dir>` is the alternative used for staging: it puts
`<dir>` in front of every install path, needs no `sudo` and touches nothing
outside `<dir>`. Yocto's `do_install` works the same way, with `DESTDIR=${D}`.
