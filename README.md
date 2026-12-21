# smart-clock-build

Custom software and firmware for the **Lenovo Smart Clock Gen 1** (model CD-24501P,
MediaTek MT8167, 800×480). Goal: replace the stock Android Things UI with our own clock
face that shows Claude's status and approval prompts, plus accurate MetService weather for
Hastings, NZ.

This repo is also the **transfer channel** between the cloud build container (where the
kernel and rootfs are compiled) and the Mac (which is wired to the clock and does the
flashing). See [`FLASH.md`](FLASH.md).

## Layout

| Path | What |
|---|---|
| `kernel/Image.gz` | Compiled 64-bit kernel (4.4.95, `ivy-smart-display`) — pushed by the build container |
| `kernel/mt8167s_ref.dtb` | Device tree blob to append at repack time |
| `kernel/stock.config` | The stock kernel's own config, extracted from `boot_a` (build base) |
| `tools/repack_boot.py` | Swaps our kernel into the stock Android boot image, keeping every other header field |
| `FLASH.md` | Exact Mac commands to pull a build and boot-test it over fastboot |

## Status

Device is fully unlocked (bootloader + AVB) and fully backed up. First milestone: a
stock-config kernel we built boots Android identically to stock, proving the
toolchain / DTB / repack chain. Then: Linux (Alpine) on slot B and our LVGL clock UI.

Nothing proprietary lives here — the kernel is GPL, the config is build options. The one
Lenovo/Google blob (`boot_a`) stays only on the Mac.
