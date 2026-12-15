---
title: First boot and login
seo_title: "First boot & login on Armbian"
description: "Power the board up for the first time and finish the first-run setup: user account, password, network, language, optional GitHub keys, desktop and kernel, in the graphical or the text wizard. Unlock and log in with a FIDO2 security key."
---
# First boot and login

## First boot

If you used an SD card, insert it into the slot and power on the board. On a slow board with a class 10 SD card, the first boot (with DHCP) can take up to two minutes.

## First-run setup

At the first boot, a setup wizard asks a few questions and creates your user account. It has the same steps in two forms:

- **Graphical wizard**: desktop images, and boards with a touchscreen and no keyboard. It shows on the screen.
- **Text wizard**: CLI images on the screen, a serial console and SSH.

To reach the board over SSH, log in as **root** with the password **1234**. To find the IP address of the board, you can use [this tool](https://angryip.org/).

The setup asks for:

1. **Network.** Without a wired connection, the wizard offers the Wi-Fi networks it finds. You can also skip this step.
2. **Username.** Type a new username, for example `jane`, for a local account. Or type `@` and your GitHub username, for example `@jane-doe`: the wizard looks up the account and uses its full name, its username and its public SSH keys.
3. **Password.** One password for the new user and for `root`. The new user can use `sudo`.
4. **Customize** (optional). Shell, language, time zone, keyboard, full name and username, and **Disable root password login over SSH**. With a GitHub account also: import its SSH keys, and apply its dotfiles (a public `armbian-dotfiles` repository of the account: its files go to the home directory of the new user; the image needs dotfiles support in first login). On some images also **Desktop** and **Kernel**. See [Desktop and kernel](#desktop-and-kernel).
5. **Install** (UEFI only). With another drive, the wizard then offers to copy the system to it. The graphical wizard can also install it with a new file system and encryption, under **Advanced**. On a live ISO, the text wizard also offers encryption. See [Installing to internal storage](install-to-internal-storage.md#copy-from-the-first-run-wizard).

**Disable root password login over SSH** is on by default: `root` then logs in over SSH with a key only. The imported SSH keys work for `root` too. Without a key, `root` keeps password login. If another sshd setting allows root password login, first login prints a warning. Check it with `sudo sshd -T -C user=root,host=localhost,addr=127.0.0.1 | grep permitrootlogin` (`-C` applies the `Match` blocks for `root`). To keep password login for `root`, clear the option in Customize.

The language, time zone and keyboard come from the location of the board. Press **F2** to switch the wizard to English and back.

### Desktop and kernel

**Desktop** shows on desktop images. It lists the desktops that Armbian supports for this release, and the package set: minimal, mid or full. The new desktop downloads during the setup and replaces the installed desktop.

**Kernel** shows when the repository has another kernel branch and the board has a network. Each branch shows its Linux version:

* **current**: the recommended kernel.
* **edge**: the newest kernel, less tested.
* **legacy**: an older kernel, for hardware that needs it.
* **vendor**: the kernel of the board maker.

The new kernel installs during the setup and starts after a restart. The last page then offers **Restart now**.

* Graphical wizard: **Desktop** and **Kernel** are in Customize. Each opens its own page.
* Text wizard: **desktop** is in Customize. The kernel is a separate step after the password: **Left** and **Right** change the branch.

On a live ISO, both choices are in the **Advanced** section of the install. The install downloads the packages. The installed system switches at its first start.

### Encrypted disk

On an encrypted system with a passphrase, the boot screen asks for the passphrase. With a key file, the boot screen shows **Unlocking encrypted disk** and the disk unlocks without a question.

With a security key, the boot screen shows **Touch the security key to unlock the disk.** Touch the key. Without the key:

* Plug in the recovery stick: the disk unlocks without a question.
* Or press **Enter**, then type the recovery key with the dashes.

The graphical wizard can encrypt an install to another drive. On a live ISO, the text wizard can too. See [Encryption from the first-run wizard](install-to-internal-storage.md#encryption-from-the-first-run-wizard).

### Security key

With **Also log in with a touch**, a FIDO2 security key logs you in. The password still works.

* Login on the screen of the board: touch the key at the prompt. After about 30 seconds without a touch, the password prompt follows.
* Login screen, lock screen, `sudo`, `su` and polkit: press **Enter** on an empty password, then touch the key.
* SSH, Cockpit, xrdp and a serial console: the key does not answer. Use a password or an SSH key. A request from another computer cannot make the key blink.

Manage the security key with `armbian-security-key`:

    sudo armbian-security-key status                # the keys present and what they unlock
    sudo armbian-security-key enroll-login jane     # a touch logs jane in
    sudo armbian-security-key remove-login jane     # the password only
    sudo armbian-security-key lock-on-removal on    # removal of the key locks all sessions
    sudo armbian-security-key enroll-ssh jane       # an SSH key on the security key (ed25519-sk)
    sudo armbian-security-key enroll-disk --usb /dev/sdb1   # the key unlocks the disk, recovery key file on a USB stick

**Lock on removal** works with the desktops that `loginctl lock-sessions` locks. It is tested with XFCE.

A [YubiKey](https://link.amazon/B06zAnnZm) can also type a one-time password at a touch. At a login screen, a touch then types a wrong password first. You can turn off the OTP application over USB with `ykman config usb --disable OTP`. This also turns off HMAC-SHA1 challenge-response, for example for a password database or an encrypted disk. Check all uses of OTP and challenge-response first. To turn it on again, run `ykman config usb --enable OTP`.

### GitHub sign-in

With a GitHub account, the wizard offers **Sign in**. It shows a code and a QR code. Open [github.com/login/device](https://github.com/login/device) on a phone or a computer and enter the code. After the sign-in, the setup makes an SSH key for the device and adds it to your GitHub account as a signing key: your commits from the device show as verified.

By default the device can only sign commits. **Push from this device** also adds the key for login and keeps a GitHub CLI login: the device can then push to every repository of the account. Select it before you sign in: the sign-in asks GitHub for the permissions of this choice.

With **Push from this device** and a FIDO2 security key plugged in, the setup makes a second SSH key on the security key. Touch the key when the setup asks. GitHub gets this key for login: a push then needs a touch of the key. After a touch, the connection stays open for 60 minutes: the next pushes need no touch. The device key still signs the commits, without a touch.

* Graphical wizard: the option is in the GitHub card, next to **Sign in**. It shows only before the sign-in.
* Text wizard: the option is in Customize. A change after the sign-in starts a new sign-in with a new code, and the setup waits until it is complete or cancelled.

Without a sign-in, a found account still sets the `git` name and email of the new user. The SSH keys of the account open the new user and `root`.

### Graphical wizard

![Graphical wizard: account](../images/firstrun-gui-account.png)

The GitHub account was found. **Sign in** is optional:

![Graphical wizard: GitHub account found](../images/firstrun-gui-github.png)

The sign-in shows the code and a QR code of the page:

![Graphical wizard: GitHub sign-in](../images/firstrun-gui-signin.png)

**Customize** opens the other settings:

![Graphical wizard: customize](../images/firstrun-gui-customize.png)

**Time zone**, **Language** and **Keyboard** open a list with a search field:

![Graphical wizard: region and keyboard](../images/firstrun-gui-region.png)

**Desktop** and **Kernel** open their own page:

![Graphical wizard: desktop](../images/firstrun-gui-desktop.png)

![Graphical wizard: kernel](../images/firstrun-gui-kernel.png)

Without a wired connection, the wizard starts with the Wi-Fi networks:

![Graphical wizard: Wi-Fi](../images/firstrun-gui-wifi.png)

### Text wizard

The text wizard shows the same steps, one question per screen. The keys are at the bottom of each screen: **Enter** goes on, **Tab** opens Customize, **F3** starts the GitHub sign-in.

![Text wizard: username](../images/firstrun-text-username.png)

![Text wizard: GitHub account found](../images/firstrun-text-account.png)

The QR code shows where the terminal is large enough (80x24 or more) and the font has the half blocks. Else the page and the code show as text:

![Text wizard: GitHub sign-in](../images/firstrun-text-signin.png)

![Text wizard: Wi-Fi](../images/firstrun-text-wifi.png)

![Text wizard: customize](../images/firstrun-text-customize.png)

The kernel step shows when another kernel branch is available:

![Text wizard: kernel](../images/firstrun-text-kernel.png)

After the setup, the login prompt follows. On a desktop image, the desktop starts.

Press **Ctrl-C** in the text wizard to answer the plain text prompts instead.

??? note "Text prompts (fallback)"
    The plain text prompts show when the wizard is not installed (for example on `armhf` images), after **Ctrl-C** in the text wizard, and on a terminal without a type (`TERM=dumb`, for example automation over SSH).

    On the local console, the prompts also ask for the keyboard layout first. Over SSH and on a serial console, the layout of your computer applies.

    ```text
    Welcome to Armbian!

    Documentation: https://docs.armbian.com | Community support: https://forum.armbian.com

    IP address: 192.168.1.42

    Create root password: ********
    Repeat root password: ********

    Shell: BASH

    Creating a new user account. Press <Ctrl-C> to abort

    Please provide a username (eg. your first name): jane
    Create user (jane) password: ********
    Repeat user (jane) password: ********

    Please provide your real name: Jane

    Dear Jane, your account jane has been created and is sudo enabled.
    Please use this account for your daily work from now on.

    Internet connection was not detected.

    Connect via wireless? [Y/n] y

    Detected wireless networks:

    1        NETWORK
    2        MY-WIFI

    Enter a number of SSID: 2

    Enter a password for MY-WIFI: ********

    Detected timezone: Europe/Ljubljana

    Set user language based on your location? [Y/n] y

    Generating locales: sl_SI.UTF-8
    root@bananapim2pro:~#
    ```

???+ tip "Automated config"
    All answers can be preset, so that the first boot needs no questions. See [Autoconfig](../user-guide/autoconfig.md).

---

**Previous:** [Writing the image to media](writing-the-image.md)

**Next:** [First steps after login](first-steps.md)

Back to the [Getting Started](index.md) overview.
