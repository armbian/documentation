---
seo_title: "Armbian first boot config: preset password, IP & Wi-Fi"
description: "Automate Armbian first boot on single-board computers: preset root password, IP address and Wi-Fi via the .not_logged_in_yet file or a remote config."
---

# Automatic first boot configuration

## Reading presets from local config

It is possible to configure your device automatically at first boot. Settings like: root password, IP address, connecting to wireless.

After flashing an image to boot media, mount it and add a file containing your config to `/root/.not_logged_in_yet`

???+ tip
    You may also mount the image and edit it prior to flashing, if this is preferable.

## Loading a remote config

It is also possible to load this config file from a remote server, as above, however the **only** directive you should include is:

```bash title="/root/.not_logged_in_yet"
PRESET_CONFIGURATION="http://path/to/config/file"
```

## Configuration directives

- The directives in this file are specified using `key="value"` format.  
- The presets are applied at first boot by the root autologin on the console, so a headless board configures itself without anyone logging in.  
- Once the file sets `PRESET_ROOT_PASSWORD` or `PRESET_USER_NAME`, first login runs **unattended**: a question whose directive is unset takes its default instead of waiting for an answer (see the table). Only the account details themselves (user name, passwords, real name) are still asked for if missing, so for a fully-unattended setup specify at least `PRESET_ROOT_PASSWORD`, `PRESET_USER_NAME`, `PRESET_USER_PASSWORD` and `PRESET_DEFAULT_REALNAME`.  
- Without either of those two, first login is interactive: leave a directive unset or comment it out to be asked for it.  
- [Armbian Imager](https://github.com/armbian/imager) writes this file for you from its first-boot settings.  

!!! caution
    No validation of this network config is performed, wrong settings will lead to broken network.  
    Armbian supports [netplan.io](https://netplan.io), this is the preferred config method.  
    See [netplan guides](https://netplan.readthedocs.io/en/stable/examples/) for various example configurations.  
    Netplan config is stored in `/etc/netplan/`.  

| Configuration directive | `[default]` \| `option` | Description: |
| :---------------------- | :-------------- | :----------- |
| `PRESET_CONFIGURATION` |  `http://path/to/config/file` |  See [Loading a remote config](#loading-a-remote-config) |
| `PRESET_NET_CHANGE_DEFAULTS` | `[0]` \| `1` | Change default network settings<br>if unset, **no network changes will be applied** |
| `PRESET_NET_ETHERNET_ENABLED` | `0` \| `1` | Enable Ethernet, ignored if WiFi enabled |
| `PRESET_NET_WIFI_ENABLED` | `0` \| `1` | Enable WiFi, **takes priority over Ethernet** |
| `PRESET_NET_WIFI_SSID` | `MySSID` | WiFi SSID |
| `PRESET_NET_WIFI_KEY` | `MyWPA-PSK` | WiFi Pre-Shared Key (Password), **stored in plaintext** |
| `PRESET_NET_WIFI_COUNTRYCODE` | `CC` | Country code, **required** for WiFi<br>e.g. `GB`, `US`, `DE`; see [Wikipedia/ISO_3166](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) |
| `PRESET_CONNECT_WIRELESS` | `Y` \| `n` | Answers "Connect via wireless?", asked when first login finds no internet connection and the board has a WiFi adapter. `n` skips it; unattended runs default to `n` |
| `PRESET_NET_USE_STATIC` | `[0]` \| `1` | Use the static IP provided, DHCP is the default<br>Applies to **WiFi when `PRESET_NET_WIFI_ENABLED=1`** (Ethernet then stays on DHCP), otherwise to Ethernet. One static address only; it can't be set on both<br>Leaving **any** value unset will result in a broken config |
| `PRESET_NET_STATIC_IP` | `xxx.xxx.xxx.xxx` | Static IPv4 address, dotted decimal notation<br>Must be a host address in the gateway's subnet, not the network or broadcast address (e.g. not `.0` or `.255` in a `/24`) |
| `PRESET_NET_STATIC_MASK` | `xxx.xxx.xxx.xxx` | Subnet mask, typically `255.255.255.0` |
| `PRESET_NET_STATIC_GATEWAY` | `xxx.xxx.xxx.xxx` | Default gateway address |
| `PRESET_NET_STATIC_DNS` | `x.x.x.x x.x.x.x` | DNS Servers to use, separated by spaces or commas. If unsure:<br>CloudFlare is `1.1.1.1 1.0.0.1`<br>Google is `8.8.8.8 8.8.4.4` |
| `SET_LANG_BASED_ON_LOCATION` | `Y` \| `n` | "Set user language based on your location?"; unattended runs default to `Y` |
| `PRESET_LOCALE` | `locale` | Locale e.g. `en_GB.UTF-8`, `de_DE.UTF-8`, `zh_TW.UTF-8`<br>Unattended runs without it take the first locale for the detected location |
| `PRESET_TIMEZONE` | `timezone` | Timezone e.g. `Etc/UTC`<br>Unattended runs without it use the detected timezone, or keep the image's if none was detected |
| `PRESET_KEYBOARD_LAYOUT` | `layout` | Keyboard layout, an xkb name e.g. `us`, `de`, `gb`. Written to `/etc/default/keyboard` for the console and X11<br>Without it, first login asks on a local console only. Unattended runs keep the image's layout |
| `PRESET_KEYBOARD_VARIANT` | `variant` | Keyboard variant, an xkb name e.g. `nodeadkeys`. Used only with `PRESET_KEYBOARD_LAYOUT` |
| `PRESET_ROOT_PASSWORD` | `[1234]` \| `password` | Preset `root` password<br>**Stored in plaintext**, *SSH keys are safer!* |
| `PRESET_ROOT_KEY` | `https://path/to/key.file` | Fetches public keys from the URL for the `root` user<br>The answer must contain a key. A download error prints a warning. First login continues |
| `PRESET_DISABLE_ROOT_SSH_PASSWORD` | `yes` \| `[no]` | `yes`: `root` logs in over SSH with a key only, unless an `sshd_config` `Match` block allows root password login for the client. It needs a key for `root` (`PRESET_ROOT_KEY`, `PRESET_USER_KEY` or an earlier key): without one, `root` keeps password login and a warning shows. Only valid keys without options (`from=`, `command=`) count<br>Without it, nothing changes: `root` keeps password login over SSH<br>The graphical and text first-run setup sets it by default |
| `PRESET_USER_NAME` | `username` | Username to create |
| `PRESET_USER_PASSWORD` | `password` | Preset created user password<br>**Stored in plaintext**, *SSH keys are safer!* |
| `PRESET_USER_KEY` | `https://path/to/key.file` | Fetches public keys from the URL for the created user. They open `root` too<br>`file://` URLs work: the first-run setup passes the keys of the looked-up account this way<br>The answer must contain a key. A download error prints a warning. The user is created without the key |
| `PRESET_DOTFILES_URL` | `https://host/user/armbian-dotfiles.git` | Public git repository with dotfiles. `armbian-dotfiles init` clones it to `~/.armbian-dotfiles` and copies its files into the home directory of the created user. Needs `git` |
| `PRESET_GIT_ACCOUNT` | `host/user` | Git account that the first-run setup used. Information only |
| `PRESET_GIT_EMAIL` | `email` | Without a GitHub sign-in: `git` `user.email` of the created user, and `user.name` from the full name. Settings from dotfiles stay<br>The first-run setup sets it for a looked-up account: its public email, or the GitHub noreply address |
| `PRESET_GIT_HOME` | | Set by the first-run setup after a GitHub sign-in: the SSH key of the device for signed commits. With "Push from this device" also for push, and the GitHub CLI login. Do not set it |
| `PRESET_DEFAULT_REALNAME` | `Real Name` | RealName to use for created user |
| `PRESET_USER_SHELL` | `shell` | Currently only `bash` (default) or `zsh` (`armbian-zsh`) supported; unattended runs default to `bash` |

## Sample config file

The following is an example configuration, it may be used as a template  

```bash title="/root/.not_logged_in_yet"
#/root/.not_logged_in_yet
# Network Settings
PRESET_NET_CHANGE_DEFAULTS="1"
## Ethernet
PRESET_NET_ETHERNET_ENABLED="1"     #   Ignored due to WiFi
## WiFi
PRESET_NET_WIFI_ENABLED="1"
PRESET_NET_WIFI_SSID="MySSID"
PRESET_NET_WIFI_KEY="MyWiFiKEY"
PRESET_NET_WIFI_COUNTRYCODE="GB"
PRESET_CONNECT_WIRELESS="n"
## Static IP
PRESET_NET_USE_STATIC="1"
PRESET_NET_STATIC_IP="192.168.0.100"
PRESET_NET_STATIC_MASK="255.255.255.0"
PRESET_NET_STATIC_GATEWAY="192.168.0.1"
PRESET_NET_STATIC_DNS="8.8.8.8 8.8.4.4"

# System
SET_LANG_BASED_ON_LOCATION="y"
PRESET_LOCALE="en_US.UTF-8"
PRESET_TIMEZONE="Etc/UTC"

# Root
PRESET_ROOT_PASSWORD="RootPassword"
PRESET_ROOT_KEY=""
# "yes" needs a key in PRESET_ROOT_KEY or PRESET_USER_KEY: else root keeps password login
PRESET_DISABLE_ROOT_SSH_PASSWORD="no"

# User
PRESET_USER_NAME="armbian"
PRESET_USER_PASSWORD="UserPassword"
PRESET_USER_KEY=""
PRESET_DOTFILES_URL=""
PRESET_DEFAULT_REALNAME="Armbian user"
PRESET_USER_SHELL="bash"
```

???+ tip

    If you want to use first run automatic configuration at build time, [check this GitHub pull request](https://github.com/armbian/build/pull/6194).

    tl;dr;

    1. Copy the template with `cp extensions/preset-firstrun.sh userpatches/extensions/`
    2. Edit the template `userpatches/extensions/preset-firstrun.sh` according to your situation
    3. Build your Armbian image using the additional parameter `ENABLE_EXTENSIONS=preset-firstrun`

## Provisioning script

`/root/provisioning.sh` is executed once as root after the first successful login, either manual or automated. It’s used to perform final system setup tasks like installing packages, configuring the system, or enabling services.

The example script updates package lists, installs htop, sets a custom hostname.


```bash title="/root/provisioning.sh"
#!/bin/bash
set -e
echo "Provisioning started"
apt update && apt install -y htop
hostnamectl set-hostname my-device
echo "Provisioning complete"
```
