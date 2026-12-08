---
seo_title: "Install a desktop environment on Armbian"
description: "Install, remove and configure desktop environments such as GNOME, KDE and XFCE on Armbian single-board computers with the armbian-config utility."
comments: true
---

# Desktop


Install, remove and configure desktop environments


<!--- header START from tools/include/markdown/Desktops-header.md --->
Armbian desktop installation uses upstream meta-packages from Debian and Ubuntu repositories, making it distro-agnostic and independent of pre-built Armbian desktop packages.

**Tiered installs**

Every desktop ships at one of three sizes. You can install at any tier and switch between tiers later without uninstalling.

| Tier | Contents | Approximate size |
|---|---|---|
| **Minimal** | Desktop environment + display manager + base utilities. No browser, no office suite. | ~500 MB |
| **Mid** | Minimal plus a browser, text editor, calculator, image and PDF viewer, media player, archive manager and torrent client. | ~1 GB |
| **Full** | Mid plus LibreOffice, GIMP, Inkscape, Thunderbird and Audacity. | ~2.5 GB |

The browser shipped at mid and full tiers is chosen automatically: `chromium` on Debian, `firefox-esr` on Debian riscv64, and `epiphany-browser` on Ubuntu (Ubuntu's `chromium` and `firefox` packages are snap-shim wrappers that don't work without `snapd`, which Armbian doesn't ship).

**How it works**

- Installs the desktop meta-package (e.g. `xfce4`, `gnome-session`) plus the per-tier extras and any release-specific packages your distribution needs.
- Tracks every package the install pulls in. The list is saved to `/etc/armbian/desktop/<de>.packages`, the chosen tier to `/etc/armbian/desktop/<de>.tier`. Uninstall and downgrade use these files so they only ever remove packages the desktop install added — packages you installed manually after the fact are never touched.
- Applies Armbian branding: wallpapers, icons, login screen theme, and default user settings.
- Configures the display manager (LightDM, GDM3 or SDDM) with auto-login enabled by default. You can disable auto-login from the desktop menu without removing the desktop.
- Sets up Profile Sync Daemon (psd) to keep browser profiles in RAM, reducing flash media wear.
- Removes a small set of unwanted extras pulled in by some meta-packages (e.g. Ubuntu's `apport` crash reporter, snap-related stubs).

**Switching tiers after install**

You don't need to reinstall to add or remove tier extras. The desktop menu offers "Change *desktop* to *tier*" entries for any tier other than the one currently installed. Behind the scenes:

- Going up (minimal → mid → full) installs only the new packages introduced by the higher tier.
- Going down (full → mid → minimal) removes only the packages the install added that aren't in the lower tier. Your manually-installed packages are not touched.

**Networking**

Some desktops (notably GNOME) require NetworkManager. When installed, NetworkManager is configured to coexist with Armbian's existing `systemd-networkd`: wired Ethernet stays managed by `systemd-networkd`, while NetworkManager handles WiFi and VPN connections. This avoids disrupting your existing network configuration.

**Choosing a desktop**

Armbian maintains and tests the **Supported** desktops. Community members maintain the **Community** desktops.

| Desktop | Status | Best for | Approximate RAM (minimal tier) |
|---|---|---|---|
| XFCE | Supported | Single board computers, low-end hardware | ~300 MB |
| GNOME | Supported | Modern desktops, touchscreen devices | ~800 MB |
| Cinnamon | Supported | Users familiar with Windows layout | ~500 MB |
| KDE Plasma | Supported | Power users, heavy customization | ~600 MB |
| Hyprland | Supported | Keyboard-driven Wayland tiling, modern look | ~200 MB |
| COSMIC | Supported | Modern Wayland desktop with tiling, from System76 | ~1.4 GB |
| MATE | Community | Classic GNOME 2 fans, low-resource systems | ~350 MB |
| i3-wm | Community | Developers, keyboard-driven workflows | ~150 MB |
| Enlightenment | Community | EFL-based, lightweight and stylish | ~250 MB |

Mid and full tiers add roughly 500 MB and 2 GB on top of these minimum figures, depending on which tier extras your release/architecture combination ships.

!!! warning "Desktop installation is resource-intensive"

    Installing a desktop environment will download and install a large number of packages. The full tier on a fresh Ubuntu image pulls in roughly 2.5 GB and may take a significant amount of time depending on your internet connection and device performance. A reboot is required after installation.

    Running `module_desktops remove` reclaims the disk space; `apt-get clean` is run automatically as part of the remove path.

!!! note "Switching desktops"

    Only one desktop environment should be installed at a time. Remove the current desktop before installing a different one to avoid package conflicts and mixed configurations.

<!--- header STOP from tools/include/markdown/Desktops-header.md --->

## Supported


Armbian maintains and tests these desktops.

### Cinnamon


Install Cinnamon (minimal)


<!--- album START from tools/include/images/CINM01/ --->
<div class="gallery-row" markdown>
![LightDM login screen](/images/CINM01/00-greeter.webp){ data-gallery="CINM01" loading=lazy }
![Desktop with the panel](/images/CINM01/01-desktop.webp){ data-gallery="CINM01" loading=lazy }
![Main menu](/images/CINM01/02-menu.webp){ data-gallery="CINM01" loading=lazy }
![Calendar popup](/images/CINM01/05-calendar.webp){ data-gallery="CINM01" loading=lazy }
![Workspace overview (Expo)](/images/CINM01/08-expo.webp){ data-gallery="CINM01" loading=lazy }
![Nemo file manager](/images/CINM01/10-file-manager.webp){ data-gallery="CINM01" loading=lazy }
![System Settings](/images/CINM01/13-settings.webp){ data-gallery="CINM01" loading=lazy }
![armbian-config in a terminal](/images/CINM01/18-armbian-config.webp){ data-gallery="CINM01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/CINM01/ --->


<!--- header START from tools/include/markdown/CINM01-header.md --->
Cinnamon is a Linux desktop environment that provides advanced innovative features and a traditional user experience. The desktop layout is similar to GNOME 2 with underlying technology forked from GNOME Shell. Cinnamon makes users feel at home with an easy-to-use and comfortable desktop experience.

<!--- header STOP from tools/include/markdown/CINM01-header.md --->


~~~ bash title="Cinnamon"
armbian-config --cmd CINM01
~~~


<!--- footer START from tools/include/markdown/CINM01-footer.md --->
=== "Display Manager"

    Cinnamon uses **LightDM** as its default display manager.

=== "Session files"

    - `/usr/share/xsessions/cinnamon.desktop`
    - `/usr/share/xsessions/cinnamon2d.desktop`

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/cinnamon.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/cinnamon.yaml): packages by tier and release
    - [`postinst/cinnamon.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/cinnamon.sh): setup after install

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers
    - [`greeters/lightdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/lightdm): LightDM login screen

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/lightdm/lightdm.conf.d/22-armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/CINM01-footer.md --->


~~~ bash title="Cinnamon mid"
armbian-config --cmd CINM05
~~~


~~~ bash title="Cinnamon full"
armbian-config --cmd CINM06
~~~


~~~ bash title="Uninstall Cinnamon"
armbian-config --cmd CINM02
~~~


~~~ bash title="Enable autologin (Cinnamon)"
armbian-config --cmd CINM03
~~~


~~~ bash title="Disable autologin (Cinnamon)"
armbian-config --cmd CINM04
~~~


~~~ bash title="Change Cinnamon to minimal"
armbian-config --cmd CINM07
~~~


~~~ bash title="Change Cinnamon to mid"
armbian-config --cmd CINM08
~~~


~~~ bash title="Change Cinnamon to full"
armbian-config --cmd CINM09
~~~










### GNOME


Install GNOME (minimal)


<!--- album START from tools/include/images/GNME01/ --->
<div class="gallery-row" markdown>
![GDM login screen](/images/GNME01/00-greeter.webp){ data-gallery="GNME01" loading=lazy }
![Desktop with the top bar](/images/GNME01/02-desktop.webp){ data-gallery="GNME01" loading=lazy }
![Activities overview with workspaces and dash](/images/GNME01/03-activities-overview.webp){ data-gallery="GNME01" loading=lazy }
![App grid](/images/GNME01/04-app-grid.webp){ data-gallery="GNME01" loading=lazy }
![Quick settings menu](/images/GNME01/06-quick-settings.webp){ data-gallery="GNME01" loading=lazy }
![Files](/images/GNME01/09-files.webp){ data-gallery="GNME01" loading=lazy }
![Settings: Appearance](/images/GNME01/12-appearance.webp){ data-gallery="GNME01" loading=lazy }
![armbian-config in a terminal](/images/GNME01/17-armbian-config.webp){ data-gallery="GNME01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/GNME01/ --->


<!--- header START from tools/include/markdown/GNME01-header.md --->
GNOME is a modern, user-friendly desktop environment for Linux, offering a clean interface, essential apps, and customization through extensions. It prioritizes simplicity, accessibility, and efficiency.

<!--- header STOP from tools/include/markdown/GNME01-header.md --->


~~~ bash title="GNOME"
armbian-config --cmd GNME01
~~~


<!--- footer START from tools/include/markdown/GNME01-footer.md --->
=== "Display Manager"

    GNOME uses **GDM3** as its default display manager.

=== "Session files"

    - `/usr/share/xsessions/gnome.desktop`

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/gnome.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/gnome.yaml): packages by tier and release
    - [`postinst/gnome.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/gnome.sh): setup after install

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers
    - [`branding/gdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/gdm): GDM login screen

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/gdm3/custom.conf`

<!--- footer STOP from tools/include/markdown/GNME01-footer.md --->


~~~ bash title="GNOME mid"
armbian-config --cmd GNME05
~~~


~~~ bash title="GNOME full"
armbian-config --cmd GNME06
~~~


~~~ bash title="Uninstall GNOME"
armbian-config --cmd GNME02
~~~


~~~ bash title="Enable autologin (GNOME)"
armbian-config --cmd GNME03
~~~


~~~ bash title="Disable autologin (GNOME)"
armbian-config --cmd GNME04
~~~


~~~ bash title="Change GNOME to minimal"
armbian-config --cmd GNME07
~~~


~~~ bash title="Change GNOME to mid"
armbian-config --cmd GNME08
~~~


~~~ bash title="Change GNOME to full"
armbian-config --cmd GNME09
~~~










### KDE Plasma


Install KDE Plasma (minimal)


<!--- album START from tools/include/images/KDEP01/ --->
<div class="gallery-row" markdown>
![SDDM login screen](/images/KDEP01/00-greeter.webp){ data-gallery="KDEP01" loading=lazy }
![Desktop with the panel](/images/KDEP01/01-desktop.webp){ data-gallery="KDEP01" loading=lazy }
![Application launcher](/images/KDEP01/02-launcher.webp){ data-gallery="KDEP01" loading=lazy }
![Overview](/images/KDEP01/06-overview.webp){ data-gallery="KDEP01" loading=lazy }
![Calendar popup](/images/KDEP01/09-calendar.webp){ data-gallery="KDEP01" loading=lazy }
![System Settings](/images/KDEP01/13-system-settings.webp){ data-gallery="KDEP01" loading=lazy }
![Dolphin file manager](/images/KDEP01/15-dolphin.webp){ data-gallery="KDEP01" loading=lazy }
![armbian-config in Konsole](/images/KDEP01/16-armbian-config.webp){ data-gallery="KDEP01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/KDEP01/ --->


<!--- header START from tools/include/markdown/KDEP01-header.md --->
KDE Plasma is a feature-rich desktop environment with extensive customization options. It provides a familiar taskbar and start menu layout with modern effects, widgets, and a powerful system settings application.

<!--- header STOP from tools/include/markdown/KDEP01-header.md --->


~~~ bash title="KDE Plasma"
armbian-config --cmd KDEP01
~~~


<!--- footer START from tools/include/markdown/KDEP01-footer.md --->
=== "Display Manager"

    KDE Plasma uses **SDDM** as its default display manager.

=== "Session files"

    - `/usr/share/xsessions/plasma.desktop`

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/kde-plasma.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/kde-plasma.yaml): packages by tier and release
    - [`postinst/kde-plasma.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/kde-plasma.sh): setup after install

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers
    - [`greeters/sddm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/sddm): SDDM login screen theme

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/sddm.conf.d/autologin.conf`

<!--- footer STOP from tools/include/markdown/KDEP01-footer.md --->


~~~ bash title="KDE Plasma mid"
armbian-config --cmd KDEP05
~~~


~~~ bash title="KDE Plasma full"
armbian-config --cmd KDEP06
~~~


~~~ bash title="Uninstall KDE Plasma"
armbian-config --cmd KDEP02
~~~


~~~ bash title="Enable autologin (KDE Plasma)"
armbian-config --cmd KDEP03
~~~


~~~ bash title="Disable autologin (KDE Plasma)"
armbian-config --cmd KDEP04
~~~


~~~ bash title="Change KDE Plasma to minimal"
armbian-config --cmd KDEP07
~~~


~~~ bash title="Change KDE Plasma to mid"
armbian-config --cmd KDEP08
~~~


~~~ bash title="Change KDE Plasma to full"
armbian-config --cmd KDEP09
~~~










### Hyprland


Install Hyprland (minimal)


<!--- album START from tools/include/images/HYPR01/ --->
<div class="gallery-row" markdown>
![SDDM login screen](/images/HYPR01/00-greeter.webp){ data-gallery="HYPR01" loading=lazy }
![Desktop with the top bar](/images/HYPR01/01-desktop.webp){ data-gallery="HYPR01" loading=lazy }
![Armbian menu](/images/HYPR01/02-armbian-menu.webp){ data-gallery="HYPR01" loading=lazy }
![App launcher](/images/HYPR01/03-app-launcher.webp){ data-gallery="HYPR01" loading=lazy }
![Theme menu](/images/HYPR01/06-theme-menu.webp){ data-gallery="HYPR01" loading=lazy }
![Calendar popup](/images/HYPR01/09-calendar.webp){ data-gallery="HYPR01" loading=lazy }
![armbian-config in a terminal](/images/HYPR01/15-armbian-config.webp){ data-gallery="HYPR01" loading=lazy }
![Two tiled windows](/images/HYPR01/16-tiling.webp){ data-gallery="HYPR01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/HYPR01/ --->


<!--- header START from tools/include/markdown/HYPR01-header.md --->
Hyprland is a dynamic tiling Wayland compositor with smooth animations. Armbian installs it with the Omarchy desktop in Armbian style (`armbian-hyprland-shell`). Debian forky only.

!!! info "Keyboard shortcuts"

    The modifier key is **Super** (Windows key). Press **Super+Enter** for a terminal, **Super+Alt+Space** for apps, **Super+Space** for the Armbian menu, **Super+Escape** for the system menu and **Super+K** for all shortcuts.

<!--- header STOP from tools/include/markdown/HYPR01-header.md --->


~~~ bash title="Hyprland"
armbian-config --cmd HYPR01
~~~


<!--- footer START from tools/include/markdown/HYPR01-footer.md --->
=== "Display Manager"

    Hyprland uses **SDDM** as its default display manager.

=== "Session files"

    - `/usr/share/wayland-sessions/omarchy.desktop`

=== "Configuration"

    - `/usr/share/omarchy/default/hypr/`: Omarchy defaults, replaced on update
    - `~/.config/hypr/`: your settings

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/hyprland.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/hyprland.yaml): packages by tier and release

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers
    - [`greeters/sddm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/sddm): SDDM login screen theme

    Desktop packages from [armbian/external](https://github.com/armbian/external):

    - [`armbian-hyprland-shell`](https://github.com/armbian/external/blob/main/build/armbian-hyprland-shell.yaml): the desktop shell
    - [`build/armbian-hyprland-shell/`](https://github.com/armbian/external/tree/main/build/armbian-hyprland-shell): shell packaging, Armbian changes and change rules
    - [`aether`](https://github.com/armbian/external/blob/main/build/aether.yaml): theme generator
    - [`hyprland-preview-share-picker`](https://github.com/armbian/external/blob/main/build/hyprland-preview-share-picker.yaml): screen share picker
    - [`omarchy-hyprland-titlebars`](https://github.com/armbian/external/blob/main/build/omarchy-hyprland-titlebars.yaml): window title bars

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/sddm.conf.d/autologin.conf`

<!--- footer STOP from tools/include/markdown/HYPR01-footer.md --->


~~~ bash title="Hyprland mid"
armbian-config --cmd HYPR05
~~~


~~~ bash title="Hyprland full"
armbian-config --cmd HYPR06
~~~


~~~ bash title="Uninstall Hyprland"
armbian-config --cmd HYPR02
~~~


~~~ bash title="Enable autologin (Hyprland)"
armbian-config --cmd HYPR03
~~~


~~~ bash title="Disable autologin (Hyprland)"
armbian-config --cmd HYPR04
~~~


~~~ bash title="Change Hyprland to minimal"
armbian-config --cmd HYPR07
~~~


~~~ bash title="Change Hyprland to mid"
armbian-config --cmd HYPR08
~~~


~~~ bash title="Change Hyprland to full"
armbian-config --cmd HYPR09
~~~










### COSMIC


Install COSMIC (minimal)


<!--- album START from tools/include/images/COSM01/ --->
<div class="gallery-row" markdown>
![COSMIC login screen](/images/COSM01/00-greeter.webp){ data-gallery="COSM01" loading=lazy }
![Desktop with the panel and the dock](/images/COSM01/01-desktop.webp){ data-gallery="COSM01" loading=lazy }
![App library](/images/COSM01/02-app-library.webp){ data-gallery="COSM01" loading=lazy }
![Launcher](/images/COSM01/03-launcher.webp){ data-gallery="COSM01" loading=lazy }
![Calendar popup](/images/COSM01/04-calendar.webp){ data-gallery="COSM01" loading=lazy }
![Settings with the Armbian accent color](/images/COSM01/05-settings.webp){ data-gallery="COSM01" loading=lazy }
![COSMIC Store with Flathub and apt apps](/images/COSM01/06-store.webp){ data-gallery="COSM01" loading=lazy }
![COSMIC Files](/images/COSM01/07-files.webp){ data-gallery="COSM01" loading=lazy }
![Window tiling](/images/COSM01/08-tiling.webp){ data-gallery="COSM01" loading=lazy }
![armbian-config in COSMIC Terminal](/images/COSM01/09-armbian-config.webp){ data-gallery="COSM01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/COSM01/ --->


<!--- header START from tools/include/markdown/COSM01-header.md --->
COSMIC is a modern Wayland desktop from System76, written in Rust. It has a panel, a dock, an app library and optional window tiling. Armbian installs it with the Armbian accent color and wallpaper. Ubuntu noble and resolute only.

!!! info "Keyboard shortcuts"

    The modifier key is **Super** (Windows key). Press **Super** for the launcher, **Super+T** for a terminal, **Super+B** for the browser, **Super+A** for the app library, **Super+W** for workspaces and **Super+Y** to turn window tiling on or off.

<!--- header STOP from tools/include/markdown/COSM01-header.md --->


~~~ bash title="COSMIC"
armbian-config --cmd COSM01
~~~


<!--- footer START from tools/include/markdown/COSM01-footer.md --->
=== "Display Manager"

    COSMIC uses **cosmic-greeter** on greetd as its display manager.

=== "Session files"

    - `/usr/share/wayland-sessions/cosmic.desktop`

=== "Configuration"

    - `/usr/share/cosmic/`: COSMIC defaults, replaced on update
    - `~/.config/cosmic/`: your settings

=== "App store"

    COSMIC Store installs apps from Flathub and from the apt repositories.

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/cosmic.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/cosmic.yaml): packages by tier and release
    - [`postinst/cosmic.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/cosmic.sh): setup after install
    - [`branding/cosmic/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/cosmic): default settings

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers

    COSMIC comes from the Pop!_OS archive. Armbian mirrors it in armbian/external: [`cosmic-noble`](https://github.com/armbian/external/blob/main/mirror/cosmic-noble.yaml) and [`cosmic-resolute`](https://github.com/armbian/external/blob/main/mirror/cosmic-resolute.yaml). The desktop packages:

    - `cosmic-session`: session, pulls in the parts below
    - `cosmic-comp`: compositor
    - `cosmic-panel`: panel and dock
    - `cosmic-applets`: panel applets
    - `cosmic-app-library`: app library
    - `cosmic-launcher`: launcher
    - `cosmic-workspaces`: workspace overview
    - `cosmic-bg`: wallpaper service
    - `cosmic-notifications`: notifications
    - `cosmic-osd`: on-screen display
    - `cosmic-osk`: on-screen keyboard
    - `cosmic-idle`: idle and screen lock
    - `cosmic-settings`: settings app
    - `cosmic-settings-daemon`: settings daemon
    - `cosmic-randr`: display setup
    - `cosmic-files`: file manager
    - `cosmic-screenshot`: screenshots
    - `cosmic-icons`: icon theme
    - `cosmic-greeter`: login screen
    - `xdg-desktop-portal-cosmic`: desktop portal

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/greetd/armbian-autologin.toml`
    - `/etc/systemd/system/cosmic-greeter.service.d/armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/COSM01-footer.md --->


~~~ bash title="COSMIC mid"
armbian-config --cmd COSM05
~~~


~~~ bash title="COSMIC full"
armbian-config --cmd COSM06
~~~


~~~ bash title="Uninstall COSMIC"
armbian-config --cmd COSM02
~~~


~~~ bash title="Enable autologin (COSMIC)"
armbian-config --cmd COSM03
~~~


~~~ bash title="Disable autologin (COSMIC)"
armbian-config --cmd COSM04
~~~


~~~ bash title="Change COSMIC to minimal"
armbian-config --cmd COSM07
~~~


~~~ bash title="Change COSMIC to mid"
armbian-config --cmd COSM08
~~~


~~~ bash title="Change COSMIC to full"
armbian-config --cmd COSM09
~~~










### XFCE


Install XFCE (minimal)


<!--- album START from tools/include/images/XFCE01/ --->
<div class="gallery-row" markdown>
![LightDM login screen](/images/XFCE01/00-greeter.webp){ data-gallery="XFCE01" loading=lazy }
![Desktop with the top panel](/images/XFCE01/01-desktop.webp){ data-gallery="XFCE01" loading=lazy }
![Applications menu](/images/XFCE01/02-applications-menu.webp){ data-gallery="XFCE01" loading=lazy }
![Application Finder](/images/XFCE01/05-appfinder.webp){ data-gallery="XFCE01" loading=lazy }
![Calendar popup](/images/XFCE01/06-calendar.webp){ data-gallery="XFCE01" loading=lazy }
![Settings Manager](/images/XFCE01/10-settings-manager.webp){ data-gallery="XFCE01" loading=lazy }
![Thunar file manager](/images/XFCE01/15-thunar.webp){ data-gallery="XFCE01" loading=lazy }
![armbian-config in a terminal](/images/XFCE01/16-armbian-config.webp){ data-gallery="XFCE01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/XFCE01/ --->


<!--- header START from tools/include/markdown/XFCE01-header.md --->
Xfce is a lightweight, fast, and user-friendly desktop environment for Linux, offering a classic interface, essential apps, and customization. It prioritizes performance, simplicity, and efficiency, making it an excellent choice for devices with limited resources.

<!--- header STOP from tools/include/markdown/XFCE01-header.md --->


~~~ bash title="XFCE"
armbian-config --cmd XFCE01
~~~


<!--- footer START from tools/include/markdown/XFCE01-footer.md --->
=== "Display Manager"

    Xfce uses **LightDM** as its default display manager.

=== "Session files"

    - `/usr/share/xsessions/xfce.desktop`

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/xfce.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/xfce.yaml): packages by tier and release
    - [`postinst/xfce.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/xfce.sh): setup after install

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers
    - [`greeters/lightdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/lightdm): LightDM login screen

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/lightdm/lightdm.conf.d/22-armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/XFCE01-footer.md --->


~~~ bash title="XFCE mid"
armbian-config --cmd XFCE05
~~~


~~~ bash title="XFCE full"
armbian-config --cmd XFCE06
~~~


~~~ bash title="Uninstall XFCE"
armbian-config --cmd XFCE02
~~~


~~~ bash title="Enable autologin (XFCE)"
armbian-config --cmd XFCE03
~~~


~~~ bash title="Disable autologin (XFCE)"
armbian-config --cmd XFCE04
~~~


~~~ bash title="Change XFCE to minimal"
armbian-config --cmd XFCE07
~~~


~~~ bash title="Change XFCE to mid"
armbian-config --cmd XFCE08
~~~


~~~ bash title="Change XFCE to full"
armbian-config --cmd XFCE09
~~~










## Community


Community members maintain these desktops. Armbian does not test them. They can break after an update.

### MATE


Install MATE (minimal)


<!--- section image START from tools/include/images/MATE01.png --->
![MATE](/images/MATE01.png)
<!--- section image STOP from tools/include/images/MATE01.png --->


<!--- header START from tools/include/markdown/MATE01-header.md --->
MATE is a continuation of GNOME 2, providing a traditional desktop experience with a classic two-panel layout. It is lightweight, stable, and fully customizable — a good choice for users who prefer a familiar desktop without the overhead of modern compositing effects.

<!--- header STOP from tools/include/markdown/MATE01-header.md --->


~~~ bash title="MATE"
armbian-config --cmd MATE01
~~~


<!--- footer START from tools/include/markdown/MATE01-footer.md --->
=== "Display Manager"

    MATE uses **LightDM** as its default display manager.

=== "Session files"

    - `/usr/share/xsessions/mate.desktop`

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/mate.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/mate.yaml): packages by tier and release
    - [`postinst/mate.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/mate.sh): setup after install

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers
    - [`greeters/lightdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/lightdm): LightDM login screen

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/lightdm/lightdm.conf.d/22-armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/MATE01-footer.md --->


~~~ bash title="MATE mid"
armbian-config --cmd MATE05
~~~


~~~ bash title="MATE full"
armbian-config --cmd MATE06
~~~


~~~ bash title="Uninstall MATE"
armbian-config --cmd MATE02
~~~


~~~ bash title="Enable autologin (MATE)"
armbian-config --cmd MATE03
~~~


~~~ bash title="Disable autologin (MATE)"
armbian-config --cmd MATE04
~~~


~~~ bash title="Change MATE to minimal"
armbian-config --cmd MATE07
~~~


~~~ bash title="Change MATE to mid"
armbian-config --cmd MATE08
~~~


~~~ bash title="Change MATE to full"
armbian-config --cmd MATE09
~~~










### i3


Install i3 (minimal)


<!--- section image START from tools/include/images/I3WM01.png --->
![i3](/images/I3WM01.png)
<!--- section image STOP from tools/include/images/I3WM01.png --->


<!--- header START from tools/include/markdown/I3WM01-header.md --->
i3 is a tiling window manager designed for power users and developers. It is keyboard-driven, highly configurable, and extremely lightweight — making it ideal for single board computers and headless-to-desktop conversions.

!!! info "Keyboard shortcuts"

    i3 is controlled primarily via keyboard. The default modifier key is **$mod** (Super/Windows key). Press **$mod+Enter** to open a terminal, **$mod+d** to launch applications via rofi, and **$mod+Shift+e** to exit.

<!--- header STOP from tools/include/markdown/I3WM01-header.md --->


~~~ bash title="i3"
armbian-config --cmd I3WM01
~~~


<!--- footer START from tools/include/markdown/I3WM01-footer.md --->
=== "Display Manager"

    i3 uses **LightDM** as its default display manager.

=== "Session files"

    - `/usr/share/xsessions/i3.desktop`

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/i3-wm.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/i3-wm.yaml): packages by tier and release
    - [`postinst/i3-wm.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/i3-wm.sh): setup after install

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers
    - [`greeters/lightdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/lightdm): LightDM login screen

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/lightdm/lightdm.conf.d/22-armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/I3WM01-footer.md --->


~~~ bash title="i3 mid"
armbian-config --cmd I3WM05
~~~


~~~ bash title="i3 full"
armbian-config --cmd I3WM06
~~~


~~~ bash title="Uninstall i3"
armbian-config --cmd I3WM02
~~~


~~~ bash title="Enable autologin (i3)"
armbian-config --cmd I3WM03
~~~


~~~ bash title="Disable autologin (i3)"
armbian-config --cmd I3WM04
~~~


~~~ bash title="Change i3 to minimal"
armbian-config --cmd I3WM07
~~~


~~~ bash title="Change i3 to mid"
armbian-config --cmd I3WM08
~~~


~~~ bash title="Change i3 to full"
armbian-config --cmd I3WM09
~~~










### Budgie


Install Budgie


~~~ bash title="Budgie"
armbian-config --cmd BDGE01
~~~


~~~ bash title="Uninstall Budgie"
armbian-config --cmd BDGE02
~~~


~~~ bash title="Enable autologin (Budgie)"
armbian-config --cmd BDGE03
~~~


~~~ bash title="Disable autologin (Budgie)"
armbian-config --cmd BDGE04
~~~





### Deepin


Install Deepin


~~~ bash title="Deepin"
armbian-config --cmd DEEP01
~~~


~~~ bash title="Uninstall Deepin"
armbian-config --cmd DEEP02
~~~


~~~ bash title="Enable autologin (Deepin)"
armbian-config --cmd DEEP03
~~~


~~~ bash title="Disable autologin (Deepin)"
armbian-config --cmd DEEP04
~~~





### Enlightenment


Install Enlightenment


~~~ bash title="Enlightenment"
armbian-config --cmd ENLT01
~~~


~~~ bash title="Uninstall Enlightenment"
armbian-config --cmd ENLT02
~~~


~~~ bash title="Enable autologin (Enlightenment)"
armbian-config --cmd ENLT03
~~~


~~~ bash title="Disable autologin (Enlightenment)"
armbian-config --cmd ENLT04
~~~





### Cutefish


Install Cutefish


<!--- album START from tools/include/images/CUTE01/ --->
<div class="gallery-row" markdown>
![Cutefish login screen](/images/CUTE01/00-greeter.webp){ data-gallery="CUTE01" loading=lazy }
![Desktop with the menu bar and the dock](/images/CUTE01/01-desktop.webp){ data-gallery="CUTE01" loading=lazy }
![Launcher](/images/CUTE01/02-launcher.webp){ data-gallery="CUTE01" loading=lazy }
![Files](/images/CUTE01/03-files.webp){ data-gallery="CUTE01" loading=lazy }
![Settings](/images/CUTE01/04-settings.webp){ data-gallery="CUTE01" loading=lazy }
![armbian-config in Cutefish Terminal](/images/CUTE01/05-armbian-config.webp){ data-gallery="CUTE01" loading=lazy }
![System Monitor](/images/CUTE01/06-system-monitor.webp){ data-gallery="CUTE01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/CUTE01/ --->


<!--- header START from tools/include/markdown/CUTE01-header.md --->
Cutefish is a Qt desktop on its own Wayland compositor. It has a global menu bar at the top, a dock and a full-screen launcher. Cutefish ships its own apps: Files, Terminal, Settings, Text Editor, Calculator, Calendar, System Monitor and Video Player. Packages come from the Cutefish nightly repository, built every night from the latest code. Debian trixie only, on arm64 and amd64.

!!! warning "Nightly builds"

    The Cutefish repository has no stable release yet. An update can break the desktop.

<!--- header STOP from tools/include/markdown/CUTE01-header.md --->


~~~ bash title="Cutefish"
armbian-config --cmd CUTE01
~~~


<!--- footer START from tools/include/markdown/CUTE01-footer.md --->
=== "Display Manager"

    Cutefish uses **cutefish-dm** as its display manager.

=== "Session files"

    - `/usr/share/wayland-sessions/cutefish-wayland.desktop`

=== "Repository"

    - `/etc/apt/sources.list.d/cutefish.list`
    - `/usr/share/keyrings/cutefish.gpg`

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/cutefish.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/cutefish.yaml): packages by tier and release
    - [`postinst/cutefish.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/cutefish.sh): setup after install

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/cutefish-dm.conf`

<!--- footer STOP from tools/include/markdown/CUTE01-footer.md --->


~~~ bash title="Uninstall Cutefish"
armbian-config --cmd CUTE02
~~~


~~~ bash title="Enable autologin (Cutefish)"
armbian-config --cmd CUTE03
~~~


~~~ bash title="Disable autologin (Cutefish)"
armbian-config --cmd CUTE04
~~~





## Unsupported


Nobody maintains these desktops. They can fail to install or to start.

### KDE Neon


Install KDE Neon


<!--- header START from tools/include/markdown/KDEN01-header.md --->
KDE Neon provides the latest KDE Plasma desktop built on top of Ubuntu. It uses the KDE Neon repository to deliver cutting-edge Plasma releases, offering the newest features and improvements ahead of distribution packages. Not available now: the KDE Neon repository has no base for Ubuntu Resolute.

!!! note "KDE Neon vs KDE Plasma"

    **KDE Neon** uses the KDE Neon repository for the latest Plasma releases (Ubuntu only). **KDE Plasma** uses distribution packages and works on both Debian and Ubuntu.

<!--- header STOP from tools/include/markdown/KDEN01-header.md --->


~~~ bash title="KDE Neon"
armbian-config --cmd KDEN01
~~~


<!--- footer START from tools/include/markdown/KDEN01-footer.md --->
=== "Display Manager"

    KDE Neon uses **SDDM** as its default display manager.

=== "Session files"

    - `/usr/share/wayland-sessions/plasma.desktop`
    - `/usr/share/xsessions/plasmax11.desktop`

=== "Development"

    Start here to change this desktop.

    Desktop files:

    - [`yaml/kde-neon.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/kde-neon.yaml): packages by tier and release
    - [`postinst/kde-neon.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/kde-neon.sh): setup after install

    Shared files:

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml): packages for every desktop
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh): installs wallpapers, icons and login screen themes
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers): wallpapers
    - [`greeters/sddm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/sddm): SDDM login screen theme

=== "Autologin"

    Autologin configuration is stored in:

    - `/etc/sddm.conf.d/autologin.conf`

<!--- footer STOP from tools/include/markdown/KDEN01-footer.md --->


~~~ bash title="Uninstall KDE Neon"
armbian-config --cmd KDEN02
~~~


~~~ bash title="Enable autologin (KDE Neon)"
armbian-config --cmd KDEN03
~~~


~~~ bash title="Disable autologin (KDE Neon)"
armbian-config --cmd KDEN04
~~~





### Bianbu


Install Bianbu (minimal)


~~~ bash title="Bianbu"
armbian-config --cmd BIAN01
~~~


~~~ bash title="Bianbu mid"
armbian-config --cmd BIAN05
~~~


~~~ bash title="Bianbu full"
armbian-config --cmd BIAN06
~~~


~~~ bash title="Uninstall Bianbu"
armbian-config --cmd BIAN02
~~~


~~~ bash title="Enable autologin (Bianbu)"
armbian-config --cmd BIAN03
~~~


~~~ bash title="Disable autologin (Bianbu)"
armbian-config --cmd BIAN04
~~~


~~~ bash title="Change Bianbu to minimal"
armbian-config --cmd BIAN07
~~~


~~~ bash title="Change Bianbu to mid"
armbian-config --cmd BIAN08
~~~


~~~ bash title="Change Bianbu to full"
armbian-config --cmd BIAN09
~~~









