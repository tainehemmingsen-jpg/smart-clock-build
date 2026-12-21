# Step 2 — Boot a USB root shell on the clock (RAM-only, non-destructive)

This boots a tiny Linux (BusyBox) **initramfs built into the kernel**, instead of Android.
It forces the USB-A port into *device* mode and exposes a **USB serial console** (and a USB
Ethernet link) so you get a root shell on the clock from the Mac. It is a `fastboot boot`
(RAM only) — **nothing is written to flash**, so a power-cycle returns straight to stock.

The kernel here has `CONFIG_MTK_MUSB_SW_WITCH_MODE=y` + the built-in initramfs. `clock.shell`
on the cmdline tells init to stay in the rescue shell (it does not touch any partition; the
flash-writing diagnostic is OFF unless you add `clock.diag`).

## 0. Prereqs (you already have these from Step 1)
- `~/clock-hack/platform-tools-dl/platform-tools/fastboot`
- `~/clock-hack/backup/boot_a.bin` (the stock boot image, your template — stays local)
- The clock in **fastboot** mode (`fastboot devices` shows `HA15HFY6`).

## 1. Get the new kernel
```
cd ~/smart-clock-build
git pull
```
You should now have `kernel/Image.gz` and `kernel/mt8167s_ref.dtb` updated (check `git log -1`).

## 2. Repack a boot image (keeps stock header + ramdisk; our kernel ignores the ramdisk)
```
python3 tools/repack_boot.py \
  ~/clock-hack/backup/boot_a.bin \
  kernel/Image.gz \
  kernel/mt8167s_ref.dtb \
  boot_shell.img \
  --cmdline "bootopt=64S3,32N2,64N2 buildvariant=user clock.shell"
```
It prints the size and confirms `cmdline '... clock.shell'`.

## 3. Boot it (RAM only)
```
~/clock-hack/platform-tools-dl/platform-tools/fastboot boot boot_shell.img
```
Watch the screen's **backlight**:
- **2 slow blinks** → init started.
- **4 fast blinks** → USB gadget bound. The Mac should now see a USB serial device.
- **stays dim / no blinks** → something failed early (tell me; we re-boot with `clock.diag`).

## 4. Open the serial console (primary)
```
ls /dev/cu.usbmodem*
screen /dev/cu.usbmodem<TAB>      # whatever showed up; press Enter for a prompt
```
You should get a `#` root shell on the clock. (To leave `screen`: Ctrl-A then K, then Y.)

Useful first checks once you're in:
```
uname -a
cat /proc/cmdline
ls /sys/class/udc
dmesg | grep -i -E 'musb|gadget|usb0|ttyGS'
```

## 5. (Optional) USB network link
A USB Ethernet interface also appears on the Mac (CDC-ECM). The clock is `192.168.7.2`.
```
# find the new interface, e.g. en5/en6:
ifconfig | grep -B3 -i 'ether' | grep -i 'en'
sudo ifconfig <en?> 192.168.7.1 255.255.255.0 up
ping 192.168.7.2
```
There's a telnet shell on `192.168.7.2:23` too, but the serial console in step 4 is the
simplest and always works.

## If it hangs
Just power-cycle (hold power / pull USB power). Nothing was flashed. Tell me what the
backlight did and the last thing `screen`/`dmesg` showed, and I'll adjust.
