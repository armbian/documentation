---
title: Installing to internal storage
seo_title: "Install Armbian to eMMC, SSD, NVMe or UFS"
description: "Move Armbian off the SD card with armbian-install, or copy it from the first-run wizard on UEFI: eMMC, NVMe, SATA, USB or UFS targets, SPI boot, UEFI dual-boot with Windows, btrfs or f2fs root and LUKS encryption with a passphrase or a FIDO2 security key, also from the first-run wizard."
---
# Installing to internal storage

`armbian-install` copies the running system to a different disk. It can also flash only the bootloader. Run it from the SD card or USB stick that you booted:

    sudo armbian-install

The installer shows only the options that the board supports.

On UEFI systems, the [first-run wizard](first-boot-and-login.md) can also copy the system to an internal drive at the end of the setup. See [Copy from the first-run wizard](#copy-from-the-first-run-wizard).

!!! warning "Back up your data"

    The installer erases the target disk. The only exception is the Windows dual-boot mode.
    The `split-emmc` mode also erases the internal eMMC. Back up both devices.

## Steps

1. **Select an action.** The installer asks for an action only when the board supports more than one.

    ![Select an action](../images/armbian-install-action.png)

2. **Select the destination disk.** The list shows SD, eMMC, NVMe, SATA, USB and UFS disks. A disk that is in use does not show.

    ![Select the destination disk](../images/armbian-install-disk.png)

3. **Select the boot mode.** See [Boot modes](#boot-modes).

    ![Select the boot mode](../images/armbian-install-mode.png)

4. **Select the root file system.** See [File systems](#file-systems).

    ![Select the root file system](../images/armbian-install-fs.png)

5. **Select encryption.** You can encrypt the root file system. See [Encrypted root](#encrypted-root-luks).

    ![Encrypt the root file system](../images/armbian-install-encrypt.png)

6. **Confirm.** The installer partitions the disk, copies the system and writes the bootloader.

    ![Confirm the install](../images/armbian-install-confirm.png)

Reboot. Remove the boot media, except in the `sd` and `standalone` modes.

## Copy from the first-run wizard

On UEFI systems, the first-run wizard offers a copy of the system to another drive. It shows the offer after the setup. Other systems do not have this option yet. The wizard shows a drive when it is large enough and the computer can start from it: NVMe, SATA, eMMC, UFS, and also USB. The image resizes its root file system only after the setup, so that the copy stays small.

1. **Select where the system runs.** Keep running from the boot media, or copy the system to another drive. When you keep the boot media, its root file system grows to the full size of the media.

    ![Graphical wizard: install to an internal drive](../images/firstrun-gui-install.png)

    A drive with Windows also shows **Install next to Windows**. See [Next to Windows](#next-to-windows-from-the-first-run-wizard).

2. **Confirm.** This step is for a copy to the whole drive. The copy erases all partitions and all data on the drive. Select **Erase all data**. The copy is this system as it is: the same partitions, file system and encryption. For your own partitions, keep running from the boot media and use `armbian-install`.

    ![Graphical wizard: erase the drive](../images/firstrun-gui-erase.png)

    **Advanced** (graphical wizard only) makes a new install instead of the copy:

    * **File system**: `ext4`, `btrfs` or `f2fs`, as the running kernel supports them.
    * **Encryption**: an encrypted root file system. The row opens its own page. See [Encryption from the first-run wizard](#encryption-from-the-first-run-wizard).

    ![Graphical wizard: Advanced install with encryption](../images/firstrun-gui-advanced.png)

3. **Wait.** First the wizard checks the drives and saves open files. Then the bar shows the copy. Do not power off.

    ![Graphical wizard: copy](../images/firstrun-gui-copying.png)

4. **Power off.** Press **Power off**, or **Enter**. Remove the boot media, then start the computer again. The computer starts from the internal drive, and the root file system grows to the full size of the drive.

    ![Graphical wizard: copy complete](../images/firstrun-gui-copied.png)

After a copy, remove the boot media before the next start: the copy and the boot media have the same partition and file system IDs.

The text wizard has the same steps, without Advanced. On a live ISO, the text wizard offers encryption after the confirmation. To confirm, type `yes`:

![Text wizard: install to an internal drive](../images/firstrun-text-install.png)

![Text wizard: erase the drive](../images/firstrun-text-erase.png)

![Text wizard: copy complete](../images/firstrun-text-copied.png)

On a live ISO, the wizard installs the system instead: it makes new partitions with the default file system of `armbian-install`. **Advanced** also has the file system, encryption, and the [desktop and kernel](first-boot-and-login.md#desktop-and-kernel) of the installed system. The other choice, **Try without installing**, keeps the system in memory only: all changes are lost at power-off.

The same copy from the command line:

    sudo armbian-install clone --target /dev/nvme0n1 --yes

### Encryption from the first-run wizard

Select **Encrypt Armbian**. Then select how Armbian unlocks at each start:

* **Passphrase**: type it twice. The computer asks for it at each start.
* **No passphrase**: a key file unlocks the root at each start. This gives no protection if somebody steals the drive.
* **Unlock with a FIDO security key ([YubiKey](https://link.amazon/B06zAnnZm))**: touch the key at each start. The option shows only while a FIDO2 key is plugged in. The passphrase fields then hide.
* **Also log in with a touch**: on by default with a security key. The key also logs you in, unlocks the lock screen and confirms `sudo`. See [Security key](first-boot-and-login.md#security-key).

![Graphical wizard: encryption with a security key](../images/firstrun-gui-encryption.png)

With a security key, the install asks for touches of the key. Each prompt tells which touch it is and why:

1. The key registers for login. This touch is only for **Also log in with a touch**.
2. The key makes the disk key.
3. The key confirms the disk key.

Touch the key when it blinks.

![Graphical wizard: touch the security key](../images/firstrun-gui-touch.png)

At the end, the wizard shows a **recovery key**: 8 groups of 5 digits. The recovery key unlocks Armbian without the security key. Write it down. The wizard shows it only once. **Power off** works after you select **I wrote down the recovery key**.

![Graphical wizard: recovery key](../images/firstrun-gui-recovery.png)

You can also keep the recovery key on a USB stick with FAT or exFAT. Plug in the stick, then select **Write the recovery key to the USB stick**. The stick gets the file `armbian-recovery-<id>.key`. With this stick plugged in, Armbian starts without the security key. Write down the recovery key too: a new stick needs it. Keep the stick in a safe place, away from the device: it unlocks the disk.

![Graphical wizard: recovery key on a USB stick](../images/firstrun-gui-recovery-usb.png)

In the text wizard, **Left** and **Right** select the encryption: no encryption, passphrase, or FIDO security key. The next step asks about the login with a touch.

![Text wizard: encryption](../images/firstrun-text-encryption.png)

![Text wizard: log in with a touch](../images/firstrun-text-login-touch.png)

![Text wizard: touch the security key](../images/firstrun-text-touch.png)

On the last page, press **w** to write the recovery key to the USB stick. Press **p** to power off after you wrote down the recovery key. **Enter** does not power off: a touch of a [YubiKey](https://link.amazon/B06zAnnZm) can type **Enter**.

![Text wizard: recovery key](../images/firstrun-text-recovery.png)

### Next to Windows (from the first-run wizard)

**Install next to Windows** keeps Windows and its files. Armbian gets its own partition. Windows is not erased.

1. **Select the size for Armbian.** The install uses the free space first. Windows gets smaller only when the free space is not enough. Then select **Make Windows smaller** to confirm. Back up Windows first: a power cut during this step can damage Windows. If Windows cannot get smaller, the wizard tells why, for example BitLocker or Fast Startup.
2. **Wait, then power off.** At the next start, choose Armbian or Windows in the boot menu.

If the drive has an earlier Linux install, the first page also offers **Replace the Linux on** the drive. Armbian then goes in place of its partitions. Windows does not change.

**Advanced** is available here too.

## Boot modes

The installer offers each mode only when the hardware and the bootloader support it.

| Mode | Target disk | Result |
|---|---|---|
| `emmc` | eMMC or SD | Bootloader and system on this device. |
| `sd` | any | Bootloader stays on the current media. The system goes to the target disk. Keep the current media in the board. |
| `split-emmc` | NVMe, SATA, USB | Erases the internal eMMC and the target disk. Bootloader and `/boot` on the eMMC. System on the target disk. The rest of the eMMC mounts at `/emmc_storage`. |
| `mtd` | NVMe, SATA, USB, UFS | The installer writes the bootloader to SPI flash. Full system on the target disk. |
| `spi` | NVMe, SATA, USB | The bootloader is already in the on-board SPI flash, for example on the SpacemiT K3. Full system on the target disk. The installer does not change the SPI flash. |
| `standalone` | NVMe, SATA, USB | The current bootloader can load `/boot` from the target disk. Full system on the target disk. The installer does not change the current media. |
| `ufs` | UFS | Bootloader on the UFS boot LU. System on the UFS disk. |
| `native` | any | Self-contained install for boards without U-Boot, for example Raspberry Pi. |
| `uefi` | any | UEFI install with GRUB. |
| `bios` | any | Legacy BIOS install with GRUB. |
| `uefi-dualboot` | disk with Windows | Install next to Windows 10 or 11. See [Dual-boot with Windows](#dual-boot-with-windows). |

For boards with SPI flash and an NVMe disk, `mtd` or `spi` is the recommended mode. The board then does not need the SD card.

## File systems

* `ext4`: the default. Select it if you are not sure.
* `btrfs`: copy-on-write, compression and snapshots. The installer creates the root subvolume `@` and installs `armbian-snapshots`.
* `f2fs`: a file system for flash storage.

The installer shows `btrfs` and `f2fs` only when the running kernel supports them. U-Boot cannot read `btrfs`, `f2fs` or an encrypted root. For these roots, the installer adds a small `ext4` `/boot` partition.

## Encrypted root (LUKS)

The installer can encrypt the root file system with LUKS. `/boot` stays on its own unencrypted partition. The `sd` mode does not support encryption.

Select how the root unlocks at boot:

* **passphrase**: type the passphrase on the console.
* **ssh**: type the passphrase on the console or over SSH. The initramfs runs dropbear on port 2022 by default. Put your public key in `/root/.ssh/authorized_keys` first.
* **key**: a touch of a FIDO2 security key, for example a [YubiKey](https://link.amazon/B06zAnnZm), unlocks the root. A recovery key unlocks the root without the security key. The installer shows this option only when the system supports it. Plug in the key before you select it.
* **auto**: a keyfile in `/boot` unlocks the root. This option gives no protection if somebody steals the disk.

![Select the unlock method](../images/armbian-install-unlock.png)

With **key**, the install asks for two touches of the key:

![Touch the security key](../images/armbian-install-touch.png)

At the end, the installer shows the recovery key: 8 groups of 5 digits. Write it down.

![The recovery key](../images/armbian-install-recovery.png)

Then the installer offers to write a recovery key file to a USB stick with FAT or exFAT. At boot, this stick unlocks the root without the security key. Keep the stick safe. Select **Cancel** to skip.

![Write the recovery key file to a USB stick](../images/armbian-install-recovery-usb.png)

On the command line, plug in the key and add `--security-key`. The install asks for two touches. Then it prints a recovery key: the recovery key unlocks the root without the security key. With `--autounlock`, only the security key and the recovery key unlock the root. With a passphrase, the passphrase also stays valid.

    sudo armbian-install --target /dev/nvme0n1 --boot uefi --fs ext4 --encrypt --autounlock --security-key --yes

`--recovery-key-file FILE` writes the recovery key to `FILE` instead of the screen.

To add a security key to an encrypted system later, run `sudo armbian-security-key enroll-disk`. It also prints a recovery key. An encrypted image shares its LUKS volume key with all copies of the image. Then a security key adds no protection: renew the volume key first with **LUKS re-key** in `armbian-config`. An install from the wizard or from `armbian-install` makes a new volume key.

### A lost security key, recovery key or recovery stick

A lost key or stick still unlocks the disk. Revoke it. In the commands, `/dev/sdX2` is the LUKS partition of the root.

* **Recovery stick**: write a new stick. The new stick revokes the older ones. The command asks for the recovery key.

        sudo armbian-install --api recovery-usb --luks /dev/sdX2 --usb /dev/sdY1

* **Recovery key**: touch the security key. The command prints a new recovery key and removes the slot of the old one.

        sudo systemd-cryptenroll --unlock-fido2-device=auto --recovery-key --wipe-slot=recovery /dev/sdX2

    Write down the new recovery key before you close the output. It has letters, not digits. The installer and `armbian-security-key enroll-disk` mark the slot of the digit recovery key, so the command also removes it.

    Check the result. The list shows one `recovery` slot, the new one:

        sudo systemd-cryptenroll /dev/sdX2

    If you have a copy of the old recovery key, also check that it fails:

        sudo cryptsetup open --test-passphrase /dev/sdX2

* **Security key**:

    1. Check the recovery key first. Type it at the prompt. No message means it works.

            sudo cryptsetup open --test-passphrase /dev/sdX2

    2. Remove the security keys of the disk. The command removes all of them, and asks for no key.

            sudo systemd-cryptenroll --wipe-slot=fido2 /dev/sdX2

    3. Plug in the new key and enroll it. The command asks for the recovery key. It makes a new recovery key and revokes the old one. Write down the new recovery key before you close the output.

            sudo armbian-security-key enroll-disk

        Check that the old recovery key from step 1 fails. Type it at the prompt. An error means it no longer unlocks the disk.

            sudo cryptsetup open --test-passphrase -v /dev/sdX2

        If it still unlocks, the output names its slot, for example `Key slot 1 unlocked`. Remove only this slot. Do not use `--wipe-slot=recovery` here: it also removes the new recovery key.

            sudo systemd-cryptenroll --wipe-slot=1 /dev/sdX2

    4. Remove the login with a touch for each user. Then enroll the new key.

            sudo armbian-security-key remove-login jane
            sudo armbian-security-key enroll-login jane

    5. Remove the SSH keys of the lost key from `~/.ssh/authorized_keys` and from GitHub.

## Dual-boot with Windows

On UEFI systems, the installer offers `uefi-dualboot` when the disk holds Windows. Windows stays on the disk, and GRUB lets you select the system at boot.

* The installer uses free space first. Then it shrinks the Windows partition.
* The installer can also replace the partitions of an earlier Linux install.
* BitLocker volumes cannot shrink. Run `manage-bde -off C:` in Windows and wait for the decryption to complete.
* Disable Fast Startup and hibernation in Windows.

![Dual-boot with Windows](../images/armbian-install-dualboot-mode.png)

## Bootloader only

Use this option to install or update U-Boot without a change to the system. Select **Flash / update the bootloader only** in the first menu, or use the command line:

![Flash the bootloader only](../images/armbian-install-bootloader.png)

    sudo armbian-install bootloader --target mtd --yes            # SPI flash
    sudo armbian-install bootloader --target ufs --yes            # UFS boot LU
    sudo armbian-install bootloader --target /dev/mmcblk1 --yes   # SD or eMMC

## Non-interactive install

Use command line options for scripts or for installs over SSH. The installer changes the disk only with `--yes`.

    sudo armbian-install --target /dev/nvme0n1 --boot spi --fs ext4 --yes

Encrypted NVMe install. The installer asks for the passphrase:

    sudo armbian-install --target /dev/nvme0n1 --boot spi --fs ext4 --encrypt --yes

Dual-boot with 32 GiB for Armbian:

    sudo armbian-install --target /dev/nvme0n1 --boot uefi-dualboot --fs ext4 --size 32 --yes

Run `armbian-install --help` for all options. The installer writes its log to `/var/log/armbian-install.log`.

---

**Previous:** [First steps after login](first-steps.md)

**Next:** [Keeping Armbian up to date](updating.md)

Back to the [Getting Started](index.md) overview.
