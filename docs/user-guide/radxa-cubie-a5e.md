---
seo_title: "Radxa Cubie A5E hardware on Armbian"
description: "Select USB 3 or NVMe, check HDMI and graphics, and enable the E906 on the Radxa Cubie A5E."
---

# Radxa Cubie A5E hardware

These checks cover the A527 board with an Armbian sunxi64 edge kernel based on Linux 7.4.
Radxa lists a 2 TOPS NPU only for the [T527 variant](https://docs.radxa.com/en/cubie/a5e).
Older images can use a different boot script or lack an overlay.
Check the installed kernel and boot files first.

```bash
uname -r
tr -d '\0' </proc/device-tree/model
echo
grep -E '^(combophy_mode|overlay_prefix|overlays|user_overlays)=' /boot/armbianEnv.txt
ls /boot/dtb/allwinner/overlay/sun55i-a527-*.dtbo
```

Back up `/boot/armbianEnv.txt` before editing it.
Keep a bootable microSD card available.
Change one setting at a time and reboot to apply it.

## Choose USB 3 or NVMe

The M.2 slot and USB 3 share one high-speed interface.
The [Cubie A5E boot script](https://github.com/armbian/build/blob/main/config/bootscripts/boot-radxa-cubie-a5e.cmd) selects the route before Linux starts.

| Setting in `/boot/armbianEnv.txt` | Result |
| --- | --- |
| `combophy_mode=auto` (default) | Use PCIe if the bootloader detects NVMe. Otherwise use USB 3. |
| `combophy_mode=pcie` | Keep PCIe available for NVMe. |
| `combophy_mode=usb3` | Use USB 3 even with an installed NVMe drive. |

**Keep PCIe active if the system uses NVMe for boot or storage.**
The `usb3` entry in `overlays=` overrides even `combophy_mode=pcie`.
Remove that entry before selecting PCIe or automatic detection.
Preserve other overlay names.

```bash
findmnt -no SOURCE /
lsblk -o NAME,TRAN,MOUNTPOINTS
lsusb -t
```

Look for `5000M` beside the USB storage device.
The root hub alone cannot confirm the device speed.
If the device shows `480M`, check the route, cable and enclosure.

## Check HDMI and graphics

```bash
cat /sys/class/drm/card*-HDMI-A-*/status
cat /sys/class/drm/card*-HDMI-A-*/modes
ls /dev/dri/
```

The modes list shows available resolutions. It does not confirm a stable signal.
If the screen goes blank, select 1080p at 60 Hz in the desktop display settings.
Then try 3840 × 2160 at 30 Hz before testing higher rates.
For HDMI audio, select the HDMI output in the desktop audio settings.

Run `glxinfo -B` in an X11 session with `mesa-utils` installed.
Check the renderer for Panfrost. A renderer named `llvmpipe` uses the CPU.
Check Vulkan separately with `vulkaninfo --summary` from `vulkan-tools`.
A software Vulkan device does not confirm GPU acceleration.

For video decoding, run `v4l2-ctl --list-devices` from `v4l-utils`.
A Cedrus device requires a player with stateless V4L2 decoding support.
Check the player log for the decoder in use.

## Enable the E906 RISC-V core

Check for `sun55i-a527-cubie-a5e-e906.dtbo` in the overlay directory.
On images with this optional overlay, Linux keeps about 10 MiB of RAM available until you enable the core.

With the `sun55i-a527` prefix, append `cubie-a5e-e906` to the single `overlays=` line.
Separate names with spaces. If no line exists, add this line.

```ini
overlays=cubie-a5e-e906
```

Reboot and identify the remote processor by name.

```bash
for dev in /sys/class/remoteproc/remoteproc*; do
    [ -r "$dev/name" ] || continue
    echo "$dev"
    cat "$dev/name" "$dev/state"
done
```

The overlay reserves memory and enables the controller.
Supply compatible E906 firmware separately.
RPMsg also requires firmware that advertises an endpoint.
To release the reservation, remove only `cubie-a5e-e906` and reboot.

## Check SPI flash and header devices

```bash
cat /proc/mtd
ls /sys/bus/spi/devices/
ls /sys/class/i2c-adapter/
```

SPI0 connects to the onboard boot flash.
Do not use SPI0 for a header peripheral.
Check the [Radxa Cubie A5E documentation](https://docs.radxa.com/en/cubie/a5e) for header pin assignments and board variants.
Use overlays that match the installed kernel and check for pin conflicts.
Enabling a bus alone does not register an SPI peripheral.
