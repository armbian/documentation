---
title: "OBS Studio"
seo_title: "Install OBS Studio on Armbian"
description: "Install and run OBS Studio on Armbian — OBS Studio with hardware acceleration. Runs on ARM64 and x86 single-board computers."
category: "Media"
comments: true
---
# OBS Studio


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://obsproject.com/)


<!--- header START from tools/include/markdown/OBS001-header.md --->
OBS Studio in the build that suits the board, the same approach as the Jellyfin module. Hardware encoders are available where the board has them.

- **arm64 Rockchip RK3588** (vendor kernel, Debian Trixie or Ubuntu Resolute): installs `obs-studio-rockchip`, built by [obs-jfmpp](https://github.com/HeyMeco/obs-jfmpp) against jellyfin-ffmpeg with Rockchip MPP and RGA — *Rockchip MPP H.264/HEVC* hardware encoders, a Rockchip HDMI Input source for RK3588 HDMI-in, a Rockchip camera source for MIPI CSI sensors, and the browser source. Hardware encoding and HDMI input need a vendor kernel (`/dev/mpp_service`, `/dev/rga`); it provides and replaces the distribution's `obs-studio` and installs a udev rule for the MPP, RGA and DMA heap devices. When the repository has no `obs-studio-rockchip`, the distribution's `obs-studio` is installed instead, without these encoders and sources.
- **x86 with an NVIDIA GPU**: the distribution's `obs-studio`, which uses *NVENC* at runtime (needs the proprietary NVIDIA driver).
- **x86 Intel/AMD**: the distribution's `obs-studio`, using *VAAPI* via `/dev/dri`.
- **anything else** on amd64/arm64: the distribution's `obs-studio` with *x264* software encoding.

The menu entry appears on amd64 and arm64. The install refreshes the package lists, then reports the package and the available acceleration. Select the hardware encoder in OBS Settings → Output; existing profiles keep their encoder.

<!--- header STOP from tools/include/markdown/OBS001-header.md --->


Install from **[armbian-config](/config/) → Software → Media → OBS Studio**

The app has no separate image. [Install an Armbian OS image first](/software/#how-to-install-an-app), then the app. For help with the app, [read its documentation](https://obsproject.com/).

~~~ custombash title="CLI install"
armbian-config --cmd OBS001
~~~


**All `armbian-config` commands**

| Action | Command |
| --- | --- |
| Install | `armbian-config --api module_obs install` |
| Remove OBS Studio | `armbian-config --api module_obs remove` |
| Status | `armbian-config --api module_obs status` |
| Supported | `armbian-config --api module_obs supported` |
| Help | `armbian-config --api module_obs help` |

---

_Part of Armbian's [Media servers, organizers and editors](/software/media/) software._
