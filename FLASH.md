# Flashing / boot-testing on the Mac

This repo is the transfer channel between the cloud build container and your Mac.
The container builds the kernel and pushes `kernel/Image.gz` + `kernel/mt8167s_ref.dtb`
here; you pull them on the Mac and boot-test them over fastboot.

Nothing here is proprietary: `Image.gz` is the GPL kernel we compiled, the DTB is from
the open kernel source, `stock.config` is just build options. Your `boot_a` backup (the
only Lenovo/Google blob) stays on the Mac at `~/clock-hack/backup/boot_a.bin` and is never
uploaded — the repack reads it locally.

## One-time, on the Mac

```sh
git clone https://github.com/tainehemmingsen-jpg/smart-clock-build ~/smart-clock-build
```

To get later builds, just `cd ~/smart-clock-build && git pull`.

## Boot-test a build (RAM only — nothing is written to the device)

Device must be in **fastboot mode**: power off, hold **volume-up**, apply power, keep
holding ~20-30 s (screen stays dark). Confirm with:

```sh
~/clock-hack/platform-tools-dl/platform-tools/fastboot devices
```

### Build 1 — stock-config validation (reproduce stock Android)

Keeps the stock ramdisk and kernel command line, swaps in our freshly-built kernel. If the
clock boots to the normal Google Home setup screen, the toolchain + config + DTB + repack
chain are all proven.

```sh
cd ~/smart-clock-build
python3 tools/repack_boot.py \
    ~/clock-hack/backup/boot_a.bin \
    kernel/Image.gz \
    kernel/mt8167s_ref.dtb \
    boot_linux.img
~/clock-hack/platform-tools-dl/platform-tools/fastboot boot boot_linux.img
```

`fastboot boot` loads the image into RAM and runs it once. Pull the power to return to the
normal on-flash system; nothing on the device changed.

## Later: Linux build

The Linux build (slot B / Alpine) will add `--cmdline` and a built-in initramfs. Those
commands will be added here when that build is ready — do not add `--cmdline` to the
validation build above, or it won't match stock.
