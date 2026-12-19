---
title: Tested boards
seo_title: "Armbian tested boards: automated fleet test results"
description: "Automated per-board test results from the Armbian autotests fleet — upgrade, reboot, performance, DVFS and network checks across single-board computers."
---
# Tested boards

Every board in the Armbian test datacenter runs an automated pipeline — a nightly **upgrade**, a **reboot**, hardware **performance** and **DVFS** checks and a **network** throughput test — before being restored to the stable release. Boards are grouped **failures first**, each with its per-module results, timings and power shown inline; use the table of contents on the right to jump straight to a board. The set is the **current status**: the most recent test of every board.

The list is refreshed automatically by the Armbian autotests fleet: a scheduled job reads the fleet's rolling test results and opens a pull request to update this page — the same mechanism used for the [datacenter boards](/status/boards/) and [Wi-Fi performance](/status/wifi-performance/) pages.

Legend: ✅ pass · ❌ fail · ⏭️ skipped · ➖ not run.

<!-- FLEET-START -->

**82** boards — **70** passed, **12** failed. Most recent test of every board; failures first.

## ❌ Failed (12)

### ❌ Cubie A5E 01

`radxa-cubie-a5e` · **inplace** · image `26.11.0-trunk.161` · 1 ✅ · 1 ❌ · 6 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 65 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ❌ | 216 s | power-cycle |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |

**Power** — min 0.6 W · avg 4.2 W · peak 5.8 W · 235 samples

```mermaid
xychart-beta
    title "Power — Cubie A5E 01"
    x-axis "sample" 1 --> 235
    y-axis "W" 0.5 --> 6.0
    line [3.7, 3.7, 5.2, 4.8, 4.5, 4.2, 4.5, 4.5, 4.4, 5.0, 4.6, 3.8, 4.3, 2.7, 1.3, 2.9, 3.6, 3.8, 4.1, 4.1, 4.2, 4.2, 4.2, 4.2, 4.3, 4.3, 4.3, 4.3, 4.3, 4.3, 4.4, 4.4, 4.4, 4.4, 4.4, 4.4, 4.4, 4.4, 4.5, 4.5]
```

### ❌ Edge2 01

`khadas-edge2` · **inplace** · image `26.11.0-trunk.161` · 2 ✅ · 1 ❌ · 13 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 15 s | — |
| reboot | ✅ | 149 s | power-cycle · up 117 s |
| kernel-switch | ✅ | 19 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ❌ | 276 s | power-cycle · 2/2 boots · up 95 s |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |

### ❌ NanoPi M5 01

`nanopi-m5` · **inplace** · image `26.11.0-trunk.110` · 18 ✅ · 2 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 42 s | nightly · 26.11.0-trunk.128 → 26.11.0-trunk.128 |
| reboot | ✅ | 48 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 24 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.128 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 83 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 17 s | AES 1272 · mem 8000 · disk W 64 / R 74 MB/s · 48.1 °C · 2016 MHz |
| dvfs | ✅ | 17 s | ondemand · 2016–2016 MHz (peak 2208) |
| network-iperf | ✅ | 641 s | end0 ↑941/↓942 (1GE) · end1 ↑941/↓941 (1GE) · wlan0 ↑32/↓62 (Wi-Fi 5) · wlx44334c47dec3 ↑39/↓19 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.128 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 105 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.128 · boot_image=/boot/vmlinuz-6.18.62-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 82 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 25 s | AES 1325 · mem 9000 · disk W 20 / R 21 MB/s · 46.2 °C · 2016 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–2016 MHz (peak 2208) |
| network-iperf | ✅ | 141 s | end0 ↑939/↓942 (1GE) · end1 ↑941/↓942 (1GE) · wlan0 ↑50/↓74 (Wi-Fi 5) · wlx44334c47dec3 ↑38/↓17 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.128 · 6.18.62-current-rockchip64 |
| kernel-switch | ✅ | 108 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.128 · boot_image=/boot/vmlinuz-7.3.3-edge-rockchip64 · kernel_before=6.18.62-current-rockchip64 |
| reboot | ✅ | 85 s | power-cycle · 2/2 boots · up 26 s |
| hw-performance | ✅ | 156 s | AES 1324 · mem 8800 · disk W None / R None MB/s · None °C · None MHz |
| dvfs | ➖ | 13 s | no cpufreq |
| network-iperf | ⏭️ | 32 s | no iperf3 on board |
| store-versions | ❌ | 15 s | — |
| kernel-switch | ❌ | 33 s | branch=vendor · phase=install · dpkg_state=absent |
| reboot | ✅ | 64 s | power-cycle · up 24 s |

### ❌ NanoPi R76S 01

`nanopi-r76s` · **inplace** · image `26.11.0-trunk.174` · 0 ✅ · 1 ❌ · 15 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 12 s | — |
| reboot | ❌ | 146 s | power-cycle · up 103 s |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |

**Power** — min 0.7 W · avg 3.5 W · peak 5.5 W · 90 samples

```mermaid
xychart-beta
    title "Power — NanoPi R76S 01"
    x-axis "sample" 1 --> 90
    y-axis "W" 0.5 --> 6.0
    line [4.0, 5.2, 5.2, 4.9, 4.2, 4.0, 4.0, 4.8, 3.3, 3.4, 3.7, 1.1, 1.9, 2.2, 2.5, 4.5, 4.5, 3.8, 3.5, 3.4, 3.3, 3.4, 3.4, 3.3, 3.3, 3.3, 3.4, 3.3, 3.3, 3.3, 3.3, 3.3, 3.3, 3.3, 3.3, 3.3, 3.3, 3.3, 3.3, 3.8]
```

### ❌ Odroid XU4 01

`odroidxu4` · **inplace** · image `26.11.0-trunk.99` · 0 ✅ · 1 ❌ · 15 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 1 s | — |
| reboot | ❌ | 263 s | power-cycle |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |

### ❌ Orange Pi Prime 01

`orangepiprime` · **inplace** · image `26.11.0-trunk` · 8 ✅ · 1 ❌ · 7 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 373 s | nightly · 26.11.0-trunk → 26.11.0-trunk.128 |
| reboot | ✅ | 72 s | power-cycle · up 35 s |
| kernel-switch | ✅ | 63 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.128 · boot_image=/boot/vmlinuz-6.18.62-current-sunxi64 · kernel_before=6.18.62-current-sunxi64 |
| reboot | ✅ | 111 s | power-cycle · 2/2 boots · up 33 s |
| hw-performance | ✅ | 39 s | AES 375 · mem 2100 · disk W 1 / R 23 MB/s · 40.8 °C · None MHz |
| dvfs | ➖ | 3 s | no cpufreq |
| network-iperf | ✅ | 73 s | end0 ↑890/↓743 (1GE) · wlan0 ↑25/↓23 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.128 · 6.18.62-current-sunxi64 |
| kernel-switch | ✅ | 174 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.128 · boot_image=/boot/vmlinuz-7.3.3-edge-sunxi64 · kernel_before=6.18.62-current-sunxi64 |
| reboot | ❌ | 646 s | power-cycle · 0/2 boots |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |

### ❌ Orange Pi Zero2 01

`orangepizero2` · **inplace** · image `26.11.0-trunk.141` · 15 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ❌ | 94 s | nightly · ? → ? |
| reboot | ✅ | 61 s | power-cycle · up 25 s |
| kernel-switch | ✅ | 73 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 95 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 34 s | AES 660 · mem 3000 · disk W 21 / R 22 MB/s · 72.2 °C · 1416 MHz |
| dvfs | ✅ | 29 s | ondemand · 480–1416 MHz (peak 1416) |
| network-iperf | ✅ | 173 s | end0 ↑876/↓940 (1GE) · wlx7c023a625db1 ↑132/↓108 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 156 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 95 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 35 s | AES 705 · mem 3000 · disk W 21 / R 22 MB/s · 73.2 °C · 1512 MHz |
| dvfs | ✅ | 30 s | ondemand · 480–1512 MHz (peak 1512) |
| network-iperf | ✅ | 271 s | end0 ↑875/↓941 (1GE) · wlx7c023a625db1 ↑125/↓122 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 162 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 61 s | power-cycle · up 25 s |

**Power** — min 1.5 W · avg 3.4 W · peak 4.7 W · 1077 samples

```mermaid
xychart-beta
    title "Power — Orange Pi Zero2 01"
    x-axis "sample" 1 --> 1077
    y-axis "W" 1.0 --> 5.0
    line [3.5, 3.6, 3.6, 3.4, 3.7, 3.6, 3.4, 3.7, 3.6, 3.5, 3.8, 3.2, 3.2, 3.8, 3.2, 3.7, 3.6, 3.7, 3.6, 3.5, 3.7, 3.2, 2.7, 3.7, 3.5, 3.4, 3.1, 3.1, 3.2, 3.6, 3.1, 3.0, 3.4, 3.5, 3.6, 3.5, 3.6, 3.5, 3.2, 3.2]
```

### ❌ Orange Pi+ 2E 02

`orangepiplus2e` · **inplace** · image `26.11.0-trunk.161` · 1 ✅ · 1 ❌ · 14 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 98 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ❌ | 218 s | power-cycle |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |

### ❌ Rockpi 4B 01

`rockpi-4b` · **inplace** · image `26.11.0-trunk.110` · 0 ✅ · 1 ❌ · 15 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 70 s | — |
| reboot | ❌ | 226 s | power-cycle |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |

**Power** — min 2.7 W · avg 3.5 W · peak 8.2 W · 200 samples

```mermaid
xychart-beta
    title "Power — Rockpi 4B 01"
    x-axis "sample" 1 --> 200
    y-axis "W" 2.5 --> 8.5
    line [3.5, 3.8, 3.4, 2.8, 3.3, 3.1, 3.2, 2.9, 2.9, 3.5, 4.4, 3.2, 3.6, 3.2, 2.9, 3.3, 3.1, 3.3, 3.1, 6.0, 3.2, 2.9, 3.0, 3.9, 3.1, 3.0, 3.1, 3.2, 3.1, 2.9, 5.1, 5.1, 3.0, 4.2, 6.2, 2.9, 3.5, 3.1, 3.7, 4.1]
```

### ❌ VIM1S 01

`khadas-vim1s` · **inplace** · image `26.11.0-trunk.161` · 2 ✅ · 1 ❌ · 5 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 61 s | — |
| reboot | ✅ | 84 s | power-cycle · up 32 s |
| kernel-switch | ✅ | 111 s | branch=edge · family=meson-s4t7 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson-s4t7 · kernel_before=7.3.9-edge-meson-s4t7 |
| reboot | ❌ | 208 s | power-cycle · 2/2 boots · up 110 s |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |

**Power** — min 1.1 W · avg 2.5 W · peak 3.7 W · 355 samples

```mermaid
xychart-beta
    title "Power — VIM1S 01"
    x-axis "sample" 1 --> 355
    y-axis "W" 1.0 --> 4.0
    line [2.2, 2.4, 2.4, 2.4, 2.3, 2.5, 2.2, 2.5, 2.3, 1.6, 2.2, 2.8, 3.1, 3.2, 3.2, 3.3, 2.8, 2.7, 2.8, 2.7, 2.6, 2.7, 2.7, 2.7, 2.1, 2.1, 2.9, 3.4, 3.3, 2.9, 1.9, 2.5, 2.6, 2.1, 1.9, 1.9, 1.9, 1.9, 1.9, 2.2]
```

### ❌ VIM3 01

`khadas-vim3` · **inplace** · image `26.11.0-trunk.161` · 3 ✅ · 1 ❌ · 12 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 34 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 30 s | warm · up 16 s |
| kernel-switch | ✅ | 74 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ❌ | 198 s | warm · 0/2 boots |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |

### ❌ ZERO 3 01

`radxa-zero3` · **inplace** · image `26.5.1` · 2 ✅ · 1 ❌ · 19 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 35 s | — |
| reboot | ✅ | 62 s | warm · up 45 s |
| kernel-switch | ✅ | 502 s | branch=vendor · family=rk35xx · installed=26.8.3 · boot_image=/boot/vmlinuz-6.1.115-vendor-rk35xx · kernel_before=6.18.44-current-rockchip64 |
| reboot | ❌ | 218 s | warm · 0/2 boots |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |

## ✅ Passed (70)

### ✅ A64 OLinuXino 01

`lime-a64` · **inplace** · image `26.11.0-trunk.161` · 15 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 101 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 61 s | power-cycle · up 27 s |
| kernel-switch | ✅ | 60 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 93 s | power-cycle · 2/2 boots · up 26 s |
| hw-performance | ✅ | 32 s | AES 467 · mem 2600 · disk W 11 / R 69 MB/s · 48.8 °C · 1152 MHz |
| dvfs | ✅ | 24 s | performance · 648–1008 MHz (peak 1008) |
| network-iperf | ❌ | 470 s | end0 ↑921/↓856 (1GE) · wlan0 ↑0/↓0 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 252 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 93 s | power-cycle · 2/2 boots · up 27 s |
| hw-performance | ✅ | 33 s | AES 470 · mem 2600 · disk W 11 / R 64 MB/s · 47.8 °C · 1152 MHz |
| dvfs | ✅ | 26 s | performance · 648–1008 MHz (peak 1008) |
| network-iperf | ✅ | 39 s | end0 ↑923/↓913 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 290 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 61 s | power-cycle · up 27 s |

### ✅ Banana Pi CM4IO 01

`bananapicm4io` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 32 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 58 s | power-cycle · up 25 s |
| kernel-switch | ✅ | 26 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 92 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 32 s | AES 1365 · mem 6200 · disk W 9 / R 22 MB/s · 64.9 °C · 2016 MHz |
| dvfs | ✅ | 15 s | performance · 1000–2016 MHz (peak 2400) |
| network-iperf | ✅ | 158 s | end0 ↑938/↓941 (1GE) · wlan0 ↑35/↓35 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 3 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 141 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 86 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 33 s | AES 1365 · mem 6100 · disk W 7 / R 22 MB/s · 66.4 °C · 2016 MHz |
| dvfs | ✅ | 16 s | performance · 1000–2016 MHz (peak 2400) |
| network-iperf | ✅ | 81 s | end0 ↑938/↓941 (1GE) · wlan0 ↑43/↓36 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 133 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 53 s | power-cycle · up 26 s |

**Power** — min 2.2 W · avg 5.0 W · peak 11.5 W · 762 samples

```mermaid
xychart-beta
    title "Power — Banana Pi CM4IO 01"
    x-axis "sample" 1 --> 762
    y-axis "W" 2.0 --> 12.0
    line [4.2, 5.4, 4.2, 4.3, 5.2, 4.1, 5.1, 3.0, 5.2, 5.0, 7.5, 4.9, 4.7, 5.0, 4.7, 4.8, 4.7, 4.8, 5.0, 5.0, 5.0, 4.9, 5.2, 5.1, 4.7, 4.3, 4.4, 5.1, 7.1, 5.3, 4.8, 5.1, 5.5, 5.0, 5.0, 5.0, 5.4, 5.3, 4.8, 5.0]
```

### ✅ Banana Pi M2 Ultra 01

`bananapim2ultra` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 106 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 49 s | warm · up 31 s |
| kernel-switch | ✅ | 62 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 81 s | warm · 2/2 boots · up 27 s |
| hw-performance | ✅ | 36 s | AES 23 · mem 2100 · disk W 1 / R 42 MB/s · 55.7 °C · 1200 MHz |
| dvfs | ✅ | 26 s | ondemand · 720–1200 MHz (peak 1200) |
| network-iperf | ✅ | 325 s | end0 ↑822/↓929 (1GE) · wlan0 ↑21/↓26 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 193 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 79 s | warm · 2/2 boots · up 24 s |
| hw-performance | ✅ | 32 s | AES 23 · mem 2100 · disk W 1 / R 42 MB/s · 56.6 °C · 1200 MHz |
| dvfs | ✅ | 29 s | ondemand · 720–1200 MHz (peak 1200) |
| network-iperf | ✅ | 199 s | end0 ↑795/↓941 (1GE) · wlan0 ↑15/↓35 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 181 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 42 s | warm · up 25 s |

### ✅ Banana Pi M2Pro 01

`bananapim2pro` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 47 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 140 s | power-cycle · up 103 s |
| kernel-switch | ✅ | 31 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 247 s | power-cycle · 2/2 boots · up 102 s |
| hw-performance | ✅ | 19 s | AES 978 · mem 5300 · disk W 38 / R 158 MB/s · 51.8 °C · 2100 MHz |
| dvfs | ✅ | 18 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 92 s | end0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 105 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 247 s | power-cycle · 2/2 boots · up 101 s |
| hw-performance | ✅ | 19 s | AES 980 · mem 5300 · disk W 41 / R 150 MB/s · 52.6 °C · 2100 MHz |
| dvfs | ✅ | 20 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 33 s | end0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 98 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 138 s | power-cycle · up 102 s |

**Power** — min 1.4 W · avg 3.0 W · peak 5.3 W · 1000 samples

```mermaid
xychart-beta
    title "Power — Banana Pi M2Pro 01"
    x-axis "sample" 1 --> 1000
    y-axis "W" 1.0 --> 5.5
    line [3.4, 3.5, 2.5, 3.0, 2.6, 2.6, 3.5, 3.2, 2.9, 2.6, 2.7, 2.7, 2.8, 2.6, 2.8, 3.5, 2.7, 2.8, 3.3, 3.3, 3.7, 3.5, 3.2, 3.0, 2.6, 2.6, 2.4, 3.1, 2.6, 2.6, 3.2, 3.5, 3.5, 3.5, 3.4, 3.5, 2.3, 3.1, 2.6, 2.6]
```

### ✅ Banana Pi M5 01

`bananapim5` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 70 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 166 s | warm · up 150 s |
| kernel-switch | ✅ | 47 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 318 s | warm · 2/2 boots · up 146 s |
| hw-performance | ✅ | 38 s | AES 980 · mem 5000 · disk W 9 / R 15 MB/s · 56.4 °C · 2100 MHz |
| dvfs | ✅ | 19 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 152 s | end0 ↑940/↓941 (1GE) · wlx000f13960190 ↑34/↓23 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 175 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 103 s | warm · 2/2 boots · up 24 s |
| hw-performance | ✅ | 38 s | AES 980 · mem 5300 · disk W 9 / R 15 MB/s · 59 °C · 2100 MHz |
| dvfs | ✅ | 21 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 57 s | end0 ↑940/↓941 (1GE) · wlx000f13960190 ↑27/↓13 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 167 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 132 s | warm · up 115 s |

### ✅ Banana Pi M7 01

`bananapim7` · **inplace** · image `26.11.0-trunk.160` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 28 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 54 s | power-cycle · up 15 s |
| kernel-switch | ✅ | 19 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 73 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 13 s | AES 1256 · mem 15300 · disk W 919 / R 1251 MB/s · 63.8 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ✅ | 106 s | enP2p33s0 ↑2347/↓2272 (2.5GE) · enP4p65s0 ↑2349/↓2344 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 52 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 236 s | power-cycle · 2/2 boots · up 97 s |
| hw-performance | ✅ | 13 s | AES 1248 · mem 5700 · disk W 843 / R 1157 MB/s · 69.3 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 87 s | enP2p33s0 ↑2352/↓2353 (2.5GE) · enP4p65s0 ↑904/↓1915 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 54 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 230 s | power-cycle · 2/2 boots · up 97 s |
| hw-performance | ✅ | 14 s | AES 1248 · mem 5700 · disk W 876 / R 1564 MB/s · 72.1 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 198 s | enP2p33s0 ↑2351/↓2354 (2.5GE) · enP4p65s0 ↑2284/↓2313 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 37 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 46 s | power-cycle · up 15 s |

**Power** — min 0.6 W · avg 7.0 W · peak 14.3 W · 792 samples

```mermaid
xychart-beta
    title "Power — Banana Pi M7 01"
    x-axis "sample" 1 --> 792
    y-axis "W" 0.5 --> 14.5
    line [6.7, 5.8, 7.0, 6.5, 5.0, 7.9, 6.8, 6.0, 5.6, 6.7, 8.0, 6.9, 6.7, 6.7, 6.6, 5.9, 6.7, 6.7, 8.8, 7.2, 7.1, 7.2, 7.9, 7.7, 7.2, 6.7, 7.0, 7.2, 6.8, 6.7, 7.5, 8.8, 6.9, 7.6, 6.9, 6.8, 6.8, 7.1, 8.8, 6.9]
```

### ✅ Banana Pi R2 01

`bananapir2` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 84 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 71 s | power-cycle · up 35 s |
| kernel-switch | ✅ | 54 s | branch=current · family=mt7623 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mt7623 · kernel_before=6.18.68-current-mt7623 |
| reboot | ✅ | 107 s | power-cycle · 2/2 boots · up 35 s |
| hw-performance | ✅ | 34 s | AES 25 · mem 1600 · disk W 20 / R 22 MB/s · 54.6 °C · 1300 MHz |
| dvfs | ✅ | 28 s | ondemand · 98–1300 MHz (peak 1300) |
| network-iperf | ✅ | 35 s | lan2 ↑938/↓923 Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-mt7623 |
| kernel-switch | ✅ | 133 s | branch=edge · family=mt7623 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.2.15-edge-mt7623 · kernel_before=6.18.68-current-mt7623 |
| reboot | ✅ | 107 s | power-cycle · 2/2 boots · up 34 s |
| hw-performance | ✅ | 35 s | AES 25 · mem 1600 · disk W 20 / R 21 MB/s · 53.4 °C · 1300 MHz |
| dvfs | ✅ | 30 s | ondemand · 98–1300 MHz (peak 1300) |
| network-iperf | ✅ | 38 s | lan2 ↑939/↓924 Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.2.15-edge-mt7623 |
| kernel-switch | ✅ | 132 s | branch=current · family=mt7623 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mt7623 · kernel_before=7.2.15-edge-mt7623 |
| reboot | ✅ | 75 s | power-cycle · up 37 s |

**Power** — min 2.6 W · avg 5.2 W · peak 6.4 W · 770 samples

```mermaid
xychart-beta
    title "Power — Banana Pi R2 01"
    x-axis "sample" 1 --> 770
    y-axis "W" 2.5 --> 6.5
    line [4.9, 5.3, 5.2, 5.3, 5.1, 4.3, 5.5, 5.5, 5.3, 4.3, 5.4, 4.1, 5.3, 5.4, 5.3, 5.5, 5.3, 5.5, 5.5, 5.4, 5.4, 5.4, 5.4, 4.3, 5.5, 4.3, 4.9, 5.5, 5.2, 5.4, 5.4, 5.4, 5.5, 5.4, 5.3, 5.4, 5.4, 5.1, 3.9, 5.4]
```

### ✅ Banana Pi R3 Mini 01

`bananapir3mini` · **inplace** · image `26.11.0-trunk.161` · 7 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 52 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 68 s | power-cycle · up 34 s |
| kernel-switch | ✅ | 34 s | branch=current · family=filogic · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-filogic · kernel_before=6.18.68-current-filogic |
| reboot | ✅ | 107 s | power-cycle · 2/2 boots · up 34 s |
| hw-performance | ✅ | 15 s | AES 927 · mem 3200 · disk W 697 / R 676 MB/s · 63.3 °C · None MHz |
| dvfs | ➖ | 2 s | no cpufreq |
| network-iperf | ✅ | 456 s | eth0 ↑2352/↓2353 (2.5GE) · eth1 ↑2353/↓2246 (2.5GE) · wlan0 ↑42/↓42 (Wi-Fi 6) · wlan1 ↑500/↓217 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-filogic |

**Power** — min 0.9 W · avg 8.8 W · peak 13.3 W · 461 samples

```mermaid
xychart-beta
    title "Power — Banana Pi R3 Mini 01"
    x-axis "sample" 1 --> 461
    y-axis "W" 0.5 --> 13.5
    line [9.0, 9.5, 9.2, 9.2, 7.5, 5.3, 8.2, 9.7, 9.2, 6.8, 6.8, 9.0, 4.8, 8.3, 9.3, 9.2, 9.4, 9.2, 9.1, 8.9, 9.6, 8.9, 9.0, 8.9, 8.9, 9.1, 9.1, 9.1, 8.9, 8.9, 9.0, 8.9, 9.0, 8.9, 9.0, 9.0, 9.0, 9.1, 10.9, 9.4]
```

### ✅ Banana Pi R4 01

`bananapir4` · **inplace** · image `26.11.0-trunk.161` · 7 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 47 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 49 s | power-cycle · up 24 s |
| kernel-switch | ✅ | 32 s | branch=current · family=filogic · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-filogic · kernel_before=6.18.68-current-filogic |
| reboot | ✅ | 85 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 27 s | AES 853 · mem 3600 · disk W 14 / R 1 MB/s · 42.1 °C · 1800 MHz |
| dvfs | ❌ | 17 s | userspace · 800–1800 MHz (peak 1500) |
| network-iperf | ✅ | 114 s | eth2 ↑4153/↓5123 (10GE) · lan2 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-filogic |

### ✅ BananaPi BPI-F3 01

`musepipro` · **inplace** · image `26.11.6` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 111 s | nightly · 26.11.9 → 26.11.9 |
| reboot | ✅ | 59 s | power-cycle · up 21 s |
| kernel-switch | ✅ | 43 s | branch=current · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-spacemit · kernel_before=6.18.68-current-spacemit |
| reboot | ✅ | 86 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 21 s | AES 40 · mem 3400 · disk W 63 / R 81 MB/s · 62 °C · 1800 MHz |
| dvfs | ✅ | 21 s | performance · 614–1800 MHz (peak 1800) |
| network-iperf | ✅ | 298 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑225/↓269 (Wi-Fi 6) · wlan1 ↑239/↓150 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.9 · 6.18.68-current-spacemit |
| kernel-switch | ✅ | 116 s | branch=edge · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.4.0-rc7-edge-spacemit · kernel_before=6.18.68-current-spacemit |
| reboot | ✅ | 249 s | power-cycle · 2/2 boots · up 102 s |
| hw-performance | ✅ | 23 s | AES 36 · mem 5800 · disk W 21 / R 81 MB/s · 53 °C · 1600 MHz |
| dvfs | ✅ | 24 s | performance · 614–1600 MHz (peak 1600) |
| network-iperf | ✅ | 128 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑239/↓224 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 6 s | 26.11.9 · 7.4.0-rc7-edge-spacemit |
| kernel-switch | ✅ | 111 s | branch=current · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-spacemit · kernel_before=7.4.0-rc7-edge-spacemit |
| reboot | ✅ | 56 s | power-cycle · up 22 s |

**Power** — min 2.7 W · avg 5.8 W · peak 10.5 W · 1072 samples

```mermaid
xychart-beta
    title "Power — BananaPi BPI-F3 01"
    x-axis "sample" 1 --> 1072
    y-axis "W" 2.5 --> 11.0
    line [6.0, 6.4, 6.3, 6.5, 5.5, 7.2, 6.2, 5.1, 5.2, 7.2, 6.2, 5.9, 6.2, 6.1, 7.0, 5.9, 6.3, 5.8, 6.0, 6.4, 6.8, 6.4, 6.4, 4.8, 4.9, 4.9, 4.7, 5.2, 4.9, 5.0, 5.8, 5.5, 5.1, 5.0, 5.7, 5.4, 5.3, 5.3, 5.2, 5.0]
```

### ✅ BananaPi BPI-M4-Zero 01

`bananapim4zero` · **inplace** · image `26.11.0-trunk.161` · 4 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | — | — |
| reboot | ⏭️ | — | reboot |
| hw-performance | ✅ | 40 s | AES 660 · mem 3600 · disk W 12 / R 22 MB/s · 53 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 480–1416 MHz (peak 1416) |
| network-iperf | ✅ | 36 s | wlan0 ↑12/↓60 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.67-current-sunxi64 |

### ✅ BananaPi M4 01

`bananapim4` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 70 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 60 s | power-cycle · up 27 s |
| kernel-switch | ✅ | 54 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-realtek-rtd129x · kernel_before=6.18.68-current-realtek-rtd129x |
| reboot | ✅ | 110 s | power-cycle · 2/2 boots · up 27 s |
| hw-performance | ✅ | 27 s | AES 558 · mem 2800 · disk W 31 / R 39 MB/s · 64.4 °C · 1300 MHz |
| dvfs | ✅ | 25 s | schedutil · 300–1300 MHz (peak 1300) |
| network-iperf | ✅ | 363 s | eth0 ↑85/↓86 (10/100ME) · wlan0 ↑57/↓106 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-realtek-rtd129x |
| kernel-switch | ✅ | 335 s | branch=edge · family=realtek-rtd129x · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-realtek-rtd129x · kernel_before=6.18.68-current-realtek-rtd129x |
| reboot | ✅ | 97 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 28 s | AES 564 · mem 2900 · disk W 32 / R 38 MB/s · 67.3 °C · 1300 MHz |
| dvfs | ✅ | 28 s | schedutil · 300–1300 MHz (peak 1300) |
| network-iperf | ✅ | 105 s | eth0 ↑85/↓87 (10/100ME) · wlan0 ↑77/↓82 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-realtek-rtd129x |
| kernel-switch | ✅ | 322 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-realtek-rtd129x · kernel_before=7.3.9-edge-realtek-rtd129x |
| reboot | ✅ | 60 s | power-cycle · up 27 s |

**Power** — min 1.5 W · avg 4.0 W · peak 5.9 W · 1365 samples

```mermaid
xychart-beta
    title "Power — BananaPi M4 01"
    x-axis "sample" 1 --> 1365
    y-axis "W" 1.0 --> 6.0
    line [4.0, 4.2, 2.9, 4.5, 3.9, 3.4, 3.3, 4.3, 4.2, 3.7, 3.6, 3.6, 3.7, 3.8, 3.9, 3.8, 3.7, 4.1, 4.4, 4.2, 4.8, 5.4, 4.3, 4.3, 4.3, 3.4, 3.4, 4.3, 4.1, 3.6, 4.0, 4.0, 4.3, 4.2, 4.8, 5.3, 4.4, 4.3, 4.1, 3.2]
```

### ✅ BananaPi W2 01

`bananapiw2` · **inplace** · image `26.11.0-trunk.161` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 62 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 54 s | power-cycle · up 18 s |
| kernel-switch | ✅ | 37 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-realtek-rtd129x · kernel_before=6.18.68-current-realtek-rtd129x |
| reboot | ✅ | 84 s | power-cycle · 2/2 boots · up 19 s |
| hw-performance | ✅ | 21 s | AES 652 · mem 3600 · disk W 39 / R 126 MB/s · 65.3 °C · 1400 MHz |
| dvfs | ✅ | 20 s | schedutil · 300–1400 MHz (peak 1400) |
| network-iperf | ✅ | 186 s | eth0 ↑941/↓941 (1GE) · eth1 ↑937/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-realtek-rtd129x |

**Power** — min 1.3 W · avg 3.5 W · peak 5.7 W · 382 samples

```mermaid
xychart-beta
    title "Power — BananaPi W2 01"
    x-axis "sample" 1 --> 382
    y-axis "W" 1.0 --> 6.0
    line [3.1, 3.2, 3.9, 3.7, 4.0, 4.0, 4.2, 3.5, 3.0, 2.2, 4.3, 3.9, 4.0, 4.1, 3.1, 2.1, 3.9, 3.8, 2.4, 4.1, 3.8, 4.0, 3.8, 4.6, 3.7, 3.5, 3.2, 3.1, 3.3, 3.5, 3.4, 3.1, 3.4, 3.7, 3.2, 3.1, 3.3, 3.1, 3.1, 3.4]
```

### ✅ Cubieboard 1 01

`cubieboard` · **inplace** · image `26.11.0-trunk.141` · 15 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 40 s | — |
| reboot | ✅ | 91 s | power-cycle · up 51 s |
| kernel-switch | ✅ | 370 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.66-current-sunxi |
| reboot | ✅ | 160 s | power-cycle · 2/2 boots · up 51 s |
| hw-performance | ✅ | 68 s | AES 16 · mem 600 · disk W 9 / R 22 MB/s · 40.8 °C · 1008 MHz |
| dvfs | ✅ | 42 s | ondemand · 624–1008 MHz (peak 1008) |
| network-iperf | ✅ | 120 s | end0 ↑91/↓94 (10/100ME) Mbps |
| store-versions | ✅ | 9 s | 26.11.0-trunk.141 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 773 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 161 s | power-cycle · 2/2 boots · up 51 s |
| hw-performance | ✅ | 70 s | AES 16 · mem 601 · disk W 7 / R 22 MB/s · 41.5 °C · 1008 MHz |
| dvfs | ✅ | 43 s | ondemand · 624–1008 MHz (peak 1008) |
| network-iperf | ✅ | 53 s | end0 ↑91/↓91 (10/100ME) Mbps |
| store-versions | ✅ | 9 s | 26.11.0-trunk.141 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 249 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 92 s | power-cycle · up 52 s |

### ✅ Cubieboard 4 01

`cubieboard4` · **inplace** · image `26.11.0-trunk` · 4 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | — | — |
| reboot | ⏭️ | — | reboot |
| hw-performance | ✅ | 33 s | AES 43 · mem 3900 · disk W 26 / R 64 MB/s · 47.4 °C · 1200 MHz |
| dvfs | ✅ | 31 s | ondemand · 480–1200 MHz (peak 1200) |
| network-iperf | ✅ | 72 s | end0 ↑933/↓941 (1GE) · wlan0 ↑17/↓15 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk · 6.18.57-current-sunxi |

### ✅ Cubietruck 01

`cubietruck` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 130 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 61 s | warm · up 40 s |
| kernel-switch | ✅ | 84 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 117 s | warm · 2/2 boots · up 40 s |
| hw-performance | ✅ | 45 s | AES 19 · mem 1600 · disk W 15 / R 22 MB/s · 53.4 °C · 960 MHz |
| dvfs | ✅ | 35 s | ondemand · 528–960 MHz (peak 960) |
| network-iperf | ✅ | 145 s | end0 ↑741/↓941 (1GE) · wlan0 ↑11/↓23 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 222 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 119 s | warm · 2/2 boots · up 42 s |
| hw-performance | ✅ | 46 s | AES 19 · mem 1600 · disk W 12 / R 22 MB/s · 53.3 °C · 960 MHz |
| dvfs | ✅ | 37 s | ondemand · 528–960 MHz (peak 960) |
| network-iperf | ✅ | 250 s | end0 ↑716/↓941 (1GE) · wlan0 ↑17/↓23 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 215 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 62 s | warm · up 41 s |

### ✅ Cubox i2eX/i4 01

`cubox-i` · **inplace** · image `26.11.0-trunk.73` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 634 s | nightly · 26.11.0-trunk.73 → 26.11.0-trunk.74 |
| reboot | ✅ | 88 s | power-cycle · up 48 s |
| kernel-switch | ✅ | 72 s | branch=current · family=imx6 · installed=26.11.0-trunk.74 · boot_image=/boot/vmlinuz-6.18.55-current-imx6 · kernel_before=6.18.55-current-imx6 |
| reboot | ✅ | 162 s | power-cycle · 2/2 boots · up 47 s |
| hw-performance | ✅ | 47 s | AES 26 · mem 782 · disk W 19 / R 20 MB/s · 54.3 °C · 996 MHz |
| dvfs | ✅ | 40 s | ondemand · 396–996 MHz (peak 996) |
| network-iperf | ✅ | 305 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑18/↓16 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 9 s | 26.11.0-trunk.74 · 6.18.55-current-imx6 |
| kernel-switch | ✅ | 298 s | branch=edge · family=imx6 · installed=26.11.0-trunk.74 · boot_image=/boot/vmlinuz-7.1.13-edge-imx6 · kernel_before=6.18.55-current-imx6 |
| reboot | ✅ | 144 s | power-cycle · 2/2 boots · up 46 s |
| hw-performance | ✅ | 47 s | AES 25 · mem 727 · disk W 19 / R 20 MB/s · 56 °C · 996 MHz |
| dvfs | ✅ | 44 s | ondemand · 396–996 MHz (peak 996) |
| network-iperf | ✅ | 160 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑17/↓17 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 9 s | 26.11.0-trunk.74 · 7.1.13-edge-imx6 |
| kernel-switch | ✅ | 280 s | branch=current · family=imx6 · installed=26.11.0-trunk.74 · boot_image=/boot/vmlinuz-6.18.55-current-imx6 · kernel_before=7.1.13-edge-imx6 |
| reboot | ✅ | 87 s | power-cycle · up 46 s |

**Power** — min 1.8 W · avg 3.0 W · peak 6.1 W · 1937 samples

```mermaid
xychart-beta
    title "Power — Cubox i2eX/i4 01"
    x-axis "sample" 1 --> 1937
    y-axis "W" 1.5 --> 6.5
    line [3.2, 2.2, 3.1, 3.4, 3.0, 3.0, 2.1, 2.3, 3.8, 3.0, 3.0, 3.6, 3.6, 3.0, 2.4, 3.4, 3.3, 3.0, 2.5, 2.3, 2.4, 2.4, 3.3, 2.5, 3.3, 3.3, 3.2, 3.4, 3.5, 3.5, 3.3, 2.9, 3.0, 2.7, 3.2, 3.4, 3.4, 3.1, 3.0, 3.3]
```

### ✅ Dragon Q6A 01

`radxa-dragon-q6a` · **inplace** · image `26.11.0-trunk.122` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 27 s | nightly · 26.11.0-trunk.122 → 26.11.0-trunk.122 |
| reboot | ✅ | 142 s | power-cycle · up 106 s |
| kernel-switch | ✅ | 18 s | branch=vendor · family=qcs6490 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.0.11-vendor-qcs6490 · kernel_before=7.0.11-vendor-qcs6490 |
| reboot | ✅ | 252 s | power-cycle · 2/2 boots · up 107 s |
| hw-performance | ✅ | 13 s | AES 1523 · mem 15400 · disk W 232 / R 1146 MB/s · 75.7 °C · 1958 MHz |
| dvfs | ✅ | 14 s | ondemand · 300–1958 MHz (peak 2707) |
| network-iperf | ✅ | 144 s | enp1s0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.122 · 7.0.11-vendor-qcs6490 |

**Power** — min 1.0 W · avg 2.1 W · peak 6.5 W · 503 samples

```mermaid
xychart-beta
    title "Power — Dragon Q6A 01"
    x-axis "sample" 1 --> 503
    y-axis "W" 0.5 --> 7.0
    line [1.9, 2.0, 2.8, 2.0, 1.4, 2.7, 1.9, 1.9, 1.8, 2.1, 1.7, 1.7, 3.1, 2.0, 3.4, 1.8, 1.7, 1.7, 1.7, 1.7, 2.2, 1.5, 2.6, 1.9, 1.7, 1.7, 1.7, 1.7, 1.8, 2.9, 4.6, 2.1, 2.2, 1.8, 2.0, 2.1, 1.9, 1.7, 1.7, 2.0]
```

### ✅ Espressobin 01

`espressobin` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 118 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 80 s | power-cycle · up 44 s |
| kernel-switch | ✅ | 74 s | branch=current · family=mvebu64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mvebu64 · kernel_before=6.18.68-current-mvebu64 |
| reboot | ✅ | 128 s | power-cycle · 2/2 boots · up 42 s |
| hw-performance | ✅ | 33 s | AES 371 · mem 2000 · disk W 15 / R 140 MB/s · None °C · 800 MHz |
| dvfs | ✅ | 31 s | ondemand · 200–800 MHz (peak 800) |
| network-iperf | ✅ | 45 s | lan0 ↑936/↓746 (1GE) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 6.18.68-current-mvebu64 |
| kernel-switch | ✅ | 362 s | branch=edge · family=mvebu64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-mvebu64 · kernel_before=6.18.68-current-mvebu64 |
| reboot | ✅ | 129 s | power-cycle · 2/2 boots · up 43 s |
| hw-performance | ✅ | 40 s | AES 371 · mem 2000 · disk W 8 / R 136 MB/s · None °C · 800 MHz |
| dvfs | ✅ | 32 s | ondemand · 200–800 MHz (peak 800) |
| network-iperf | ✅ | 135 s | lan0 ↑916/↓769 (1GE) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 7.3.9-edge-mvebu64 |
| kernel-switch | ✅ | 351 s | branch=current · family=mvebu64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mvebu64 · kernel_before=7.3.9-edge-mvebu64 |
| reboot | ✅ | 74 s | power-cycle · up 41 s |

### ✅ Helios4 01

`helios4` · **inplace** · image `26.11.0-trunk.161` · 14 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 54 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 118 s | warm · up 102 s |
| kernel-switch | ✅ | 34 s | branch=current · family=mvebu · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mvebu · kernel_before=6.18.68-current-mvebu |
| reboot | ✅ | 231 s | warm · 2/2 boots · up 102 s |
| hw-performance | ✅ | 27 s | AES 43 · mem 3700 · disk W 20 / R 23 MB/s · 61.8 °C · None MHz |
| dvfs | ➖ | 2 s | no cpufreq |
| network-iperf | ✅ | 61 s | end1 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-mvebu |
| kernel-switch | ✅ | 95 s | branch=edge · family=mvebu · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-mvebu · kernel_before=6.18.68-current-mvebu |
| reboot | ✅ | 229 s | warm · 2/2 boots · up 101 s |
| hw-performance | ✅ | 27 s | AES 43 · mem 3700 · disk W 21 / R 23 MB/s · 62.3 °C · None MHz |
| dvfs | ➖ | 2 s | no cpufreq |
| network-iperf | ✅ | 30 s | end1 ↑941/↓942 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-mvebu |
| kernel-switch | ✅ | 93 s | branch=current · family=mvebu · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mvebu · kernel_before=7.3.9-edge-mvebu |
| reboot | ✅ | 118 s | warm · up 102 s |

### ✅ K3 Pico-ITX 01

`k3picoitx` · **inplace** · image `26.11.0-trunk.161` · 7 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 32 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 64 s | power-cycle · up 36 s |
| kernel-switch | ✅ | 20 s | branch=legacy · family=spacemit-k3 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.3-legacy-spacemit-k3 · kernel_before=6.18.3-legacy-spacemit-k3 |
| reboot | ✅ | 98 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 13 s | AES 778 · mem 6600 · disk W 1319 / R 1412 MB/s · 46 °C · 2150 MHz |
| dvfs | ✅ | 15 s | performance · 614–2150 MHz (peak 2150) |
| network-iperf | ❌ | 210 s | eth0 ↑941/↓941 (1GE) · eth1 ↑7619/↓4862 (10GE) · wlan0 ↑0/↓7 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 3 s | 26.11.0-trunk.174 · 6.18.3-legacy-spacemit-k3 |

### ✅ MusePi Pro 01

`musepipro` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 68 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 57 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 47 s | branch=current · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-spacemit · kernel_before=6.18.68-current-spacemit |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 20 s | AES 41 · mem 3400 · disk W 60 / R 83 MB/s · 63 °C · 1800 MHz |
| dvfs | ✅ | 19 s | performance · 614–1800 MHz (peak 1800) |
| network-iperf | ✅ | 60 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑110/↓109 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-spacemit |
| kernel-switch | ✅ | 335 s | branch=edge · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.4.0-rc7-edge-spacemit · kernel_before=6.18.68-current-spacemit |
| reboot | ✅ | 250 s | power-cycle · 2/2 boots · up 104 s |
| hw-performance | ✅ | 19 s | AES 36 · mem 5800 · disk W 58 / R 82 MB/s · 55 °C · 1600 MHz |
| dvfs | ✅ | 21 s | performance · 614–1600 MHz (peak 1600) |
| network-iperf | ✅ | 30 s | eth0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.4.0-rc7-edge-spacemit |
| kernel-switch | ✅ | 336 s | branch=current · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-spacemit · kernel_before=7.4.0-rc7-edge-spacemit |
| reboot | ✅ | 60 s | power-cycle · up 24 s |

**Power** — min 0.8 W · avg 4.0 W · peak 8.9 W · 1129 samples

```mermaid
xychart-beta
    title "Power — MusePi Pro 01"
    x-axis "sample" 1 --> 1129
    y-axis "W" 0.5 --> 9.0
    line [4.4, 4.6, 4.5, 3.4, 4.7, 3.6, 4.0, 4.7, 5.7, 5.3, 4.9, 4.9, 4.7, 4.9, 5.7, 7.2, 5.2, 5.4, 5.0, 5.0, 3.6, 3.0, 2.7, 2.5, 3.0, 2.6, 2.6, 3.5, 2.9, 3.3, 3.1, 3.0, 3.1, 3.7, 4.1, 3.2, 3.1, 3.0, 2.9, 3.5]
```

### ✅ NanoPC T6 Plus 01

`friendlyelec-rk3588` · **inplace** · image `26.11.0-trunk.161` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 29 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 50 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 20 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 84 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 14 s | AES 1345 · mem 16100 · disk W 183 / R 271 MB/s · 41.6 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2400) |
| network-iperf | ✅ | 80 s | lan1 ↑2347/↓2352 (2.5GE) · lan2 ↑2352/↓2351 (2.5GE) · wlP3p49s0 ↑483/↓245 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 55 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 247 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 14 s | AES 1326 · mem 10600 · disk W 170 / R 286 MB/s · 43.5 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 138 s | lan1 ↑2348/↓2354 (2.5GE) · lan2 ↑2353/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 46 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 248 s | power-cycle · 2/2 boots · up 104 s |
| hw-performance | ✅ | 14 s | AES 1325 · mem 8500 · disk W 186 / R 301 MB/s · 44.4 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 113 s | lan1 ↑2347/↓2352 (2.5GE) · lan2 ↑2352/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 40 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 50 s | power-cycle · up 22 s |

**Power** — min 2.2 W · avg 5.3 W · peak 11.5 W · 779 samples

```mermaid
xychart-beta
    title "Power — NanoPC T6 Plus 01"
    x-axis "sample" 1 --> 779
    y-axis "W" 2.0 --> 12.0
    line [4.5, 4.7, 4.7, 4.8, 4.5, 4.7, 5.8, 5.2, 5.6, 5.2, 5.2, 4.5, 5.3, 5.2, 5.2, 4.9, 5.2, 5.2, 6.1, 6.7, 5.6, 5.3, 5.3, 6.0, 6.5, 5.4, 5.2, 5.2, 5.2, 4.8, 5.2, 5.2, 5.3, 7.1, 6.1, 5.6, 5.3, 5.9, 6.3, 4.7]
```

### ✅ NanoPi Fire3 01

`nanopifire3` · **inplace** · image `26.11.0-trunk.161` · 7 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 134 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 88 s | power-cycle · up 43 s |
| kernel-switch | ✅ | 71 s | branch=edge · family=s5p6818 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-s5p6818 · kernel_before=7.3.9-edge-s5p6818 |
| reboot | ✅ | 122 s | power-cycle · 2/2 boots · up 39 s |
| hw-performance | ✅ | 33 s | AES 368 · mem 2000 · disk W 20 / R 1 MB/s · 69 °C · None MHz |
| dvfs | ➖ | 3 s | no cpufreq |
| network-iperf | ✅ | 186 s | eth0 ↑94/↓94 (10/100ME) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-s5p6818 |

**Power** — min 1.9 W · avg 2.9 W · peak 4.0 W · 517 samples

```mermaid
xychart-beta
    title "Power — NanoPi Fire3 01"
    x-axis "sample" 1 --> 517
    y-axis "W" 1.5 --> 4.5
    line [2.6, 2.9, 2.9, 2.8, 3.0, 2.9, 2.9, 3.0, 3.0, 2.9, 3.0, 2.7, 3.2, 3.7, 3.3, 3.0, 3.1, 2.9, 3.0, 2.8, 2.8, 3.4, 3.2, 2.7, 2.9, 3.7, 3.1, 3.0, 3.0, 2.9, 2.8, 2.7, 2.6, 2.8, 2.6, 2.8, 2.6, 2.8, 2.6, 2.9]
```

### ✅ NanoPi K2 01

`nanopik2-s905` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 70 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 41 s | warm · up 24 s |
| kernel-switch | ✅ | 41 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 65 s | warm · 2/2 boots · up 19 s |
| hw-performance | ✅ | 34 s | AES 50 · mem 3800 · disk W 11 / R 41 MB/s · 62 °C · 2016 MHz |
| dvfs | ✅ | 20 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 277 s | end0 ↑937/↓941 (1GE) · wlan0 ↑12/↓24 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 169 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 65 s | warm · 2/2 boots · up 19 s |
| hw-performance | ✅ | 34 s | AES 51 · mem 3800 · disk W 8 / R 41 MB/s · 64 °C · 2016 MHz |
| dvfs | ✅ | 22 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 63 s | end0 ↑934/↓941 (1GE) · wlan0 ↑14/↓14 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 163 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 35 s | warm · up 18 s |

### ✅ NanoPi M4 03

`nanopim4` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 46 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 55 s | power-cycle · up 17 s |
| kernel-switch | ✅ | 30 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 77 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 30 s | AES 1022 · mem 6600 · disk W 11 / R 60 MB/s · 36.9 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 235 s | end0 ↑940/↓941 (1GE) · wlan0 ↑7/↓62 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 120 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 79 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 34 s | AES 1019 · mem 6500 · disk W 9 / R 61 MB/s · 37.5 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 120 s | end0 ↑936/↓941 (1GE) · wlan0 ↑40/↓91 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 133 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 51 s | power-cycle · up 20 s |

**Power** — min 1.5 W · avg 4.4 W · peak 9.0 W · 853 samples

```mermaid
xychart-beta
    title "Power — NanoPi M4 03"
    x-axis "sample" 1 --> 853
    y-axis "W" 1.0 --> 9.5
    line [3.6, 4.8, 4.6, 3.7, 5.1, 4.7, 4.9, 3.3, 5.5, 5.0, 4.4, 3.9, 3.9, 3.8, 3.8, 4.7, 4.1, 3.8, 3.8, 4.7, 4.8, 4.3, 4.9, 4.9, 4.0, 3.8, 5.0, 4.2, 5.5, 3.9, 3.8, 4.4, 5.1, 4.9, 5.0, 4.3, 4.5, 4.9, 4.3, 4.4]
```

### ✅ NanoPi M4V2 01

`nanopim4v2` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 39 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 51 s | power-cycle · up 18 s |
| kernel-switch | ✅ | 27 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 18 s | AES 1016 · mem 6500 · disk W 105 / R 154 MB/s · 45.6 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 370 s | end0 ↑940/↓941 (1GE) · wlan0 ↑153/↓116 (Wi-Fi 5) · wlx803f5d16af63 ↑141/↓195 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 77 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 79 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 18 s | AES 1020 · mem 6500 · disk W 103 / R 157 MB/s · 46.9 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 182 s | end0 ↑940/↓941 (1GE) · wlan0 ↑150/↓183 (Wi-Fi 5) · wlx803f5d16af63 ↑9/↓23 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 77 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 51 s | power-cycle · up 19 s |

**Power** — min 0.9 W · avg 6.0 W · peak 12.2 W · 893 samples

```mermaid
xychart-beta
    title "Power — NanoPi M4V2 01"
    x-axis "sample" 1 --> 893
    y-axis "W" 0.5 --> 12.5
    line [5.8, 6.6, 4.5, 6.4, 6.4, 5.5, 5.4, 7.6, 7.2, 6.0, 5.2, 6.3, 5.1, 5.4, 5.3, 5.2, 5.1, 5.2, 5.6, 5.3, 6.0, 6.1, 6.5, 7.3, 6.9, 5.4, 5.8, 7.3, 7.8, 6.0, 5.6, 6.6, 5.7, 5.1, 5.2, 5.8, 6.5, 7.2, 6.4, 5.5]
```

### ✅ Nanopi M6 01

`friendlyelec-rk3588` · **inplace** · image `26.11.0-trunk.146` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 37 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 56 s | power-cycle · up 19 s |
| kernel-switch | ✅ | 21 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 75 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 17 s | AES 1272 · mem 15300 · disk W 50 / R 74 MB/s · 42.5 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ✅ | 84 s | lan ↑940/↓941 (1GE) · wlP3p49s0 ↑134/↓188 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 107 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 246 s | power-cycle · 2/2 boots · up 107 s |
| hw-performance | ✅ | 18 s | AES 1218 · mem 9900 · disk W 46 / R 61 MB/s · 45.3 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 88 s | lan ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 75 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 252 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 19 s | AES 1217 · mem 7800 · disk W 48 / R 56 MB/s · 46.2 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 55 s | lan ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 72 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 58 s | power-cycle · up 22 s |

**Power** — min 0.9 W · avg 2.9 W · peak 9.1 W · 1052 samples

```mermaid
xychart-beta
    title "Power — Nanopi M6 01"
    x-axis "sample" 1 --> 1052
    y-axis "W" 0.5 --> 9.5
    line [2.2, 2.8, 2.3, 3.5, 2.7, 2.8, 3.6, 2.0, 2.7, 3.1, 3.4, 2.7, 2.4, 2.8, 2.7, 2.6, 2.5, 2.9, 2.7, 2.6, 4.3, 2.8, 2.6, 3.3, 3.6, 3.7, 3.1, 2.9, 2.7, 2.6, 2.9, 2.6, 2.6, 3.2, 4.0, 2.9, 3.4, 3.2, 3.4, 2.6]
```

### ✅ Nanopi M6 V2 01

`friendlyelec-rk3588` · **inplace** · image `26.11.0-trunk.161` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 31 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 134 s | power-cycle · up 105 s |
| kernel-switch | ✅ | 21 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 246 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 17 s | AES 1300 · mem 14200 · disk W 51 / R 76 MB/s · 53.6 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2304) |
| network-iperf | ✅ | 228 s | eth0 ↑938/↓941 (1GE) · wlP3p49s0 ↑626/↓323 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 122 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 253 s | power-cycle · 2/2 boots · up 106 s |
| hw-performance | ✅ | 18 s | AES 1244 · mem 10000 · disk W 46 / R 54 MB/s · 60.1 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 55 s | eth0 ↑940/↓941 (1GE) · wlP3p49s0 ↑509/↓253 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 76 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 245 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 18 s | AES 1236 · mem 8000 · disk W 49 / R 61 MB/s · 61 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 58 s | eth0 ↑941/↓941 (1GE) · wlP3p49s0 ↑605/↓353 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 76 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 142 s | power-cycle · up 106 s |

**Power** — min 2.1 W · avg 3.8 W · peak 11.7 W · 1420 samples

```mermaid
xychart-beta
    title "Power — Nanopi M6 V2 01"
    x-axis "sample" 1 --> 1420
    y-axis "W" 2.0 --> 12.0
    line [3.6, 3.8, 2.9, 3.0, 3.5, 3.2, 3.3, 3.2, 3.0, 3.1, 4.6, 3.2, 3.4, 3.1, 3.4, 4.2, 3.8, 4.0, 3.5, 3.8, 3.9, 3.5, 4.0, 3.9, 5.3, 4.8, 5.6, 4.5, 3.8, 4.1, 3.6, 4.6, 4.0, 5.0, 5.1, 4.8, 4.7, 3.6, 2.3, 2.1]
```

### ✅ NanoPi Neo 2 Black 01

`nanopineo2black` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 78 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 59 s | power-cycle · up 20 s |
| kernel-switch | ✅ | 52 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 89 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 26 s | AES 462 · mem 2500 · disk W 42 / R 44 MB/s · 90.4 °C · 1368 MHz |
| dvfs | ✅ | 25 s | ondemand · 480–960 MHz (peak 960) |
| network-iperf | ✅ | 92 s | end0 ↑872/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 143 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 90 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 27 s | AES 379 · mem 2100 · disk W 42 / R 43 MB/s · 93 °C · 1368 MHz |
| dvfs | ✅ | 28 s | ondemand · 480–816 MHz (peak 960) |
| network-iperf | ✅ | 99 s | end0 ↑892/↓941 (1GE) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 149 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 55 s | power-cycle · up 20 s |

**Power** — min 1.8 W · avg 3.4 W · peak 4.4 W · 817 samples

```mermaid
xychart-beta
    title "Power — NanoPi Neo 2 Black 01"
    x-axis "sample" 1 --> 817
    y-axis "W" 1.5 --> 4.5
    line [2.9, 3.5, 3.4, 3.3, 2.8, 3.8, 3.5, 3.4, 3.4, 3.4, 3.4, 3.4, 3.4, 3.2, 2.8, 2.9, 3.4, 3.3, 3.2, 3.4, 3.2, 3.3, 3.3, 3.6, 3.0, 3.7, 3.5, 3.6, 3.5, 2.9, 3.3, 3.3, 3.5, 3.4, 3.8, 3.5, 3.4, 3.4, 3.3, 3.4]
```

### ✅ NanoPi Neo 3 01

`nanopineo3` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 85 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 67 s | power-cycle · up 29 s |
| kernel-switch | ✅ | 57 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 102 s | power-cycle · 2/2 boots · up 28 s |
| hw-performance | ✅ | 26 s | AES 598 · mem 2300 · disk W 1 / R 62 MB/s · 79.2 °C · 1296 MHz |
| dvfs | ✅ | 28 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 296 s | end0 ↑902/↓939 (1GE) · wlx7cdd905518f9 ↑26/↓16 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 176 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 99 s | power-cycle · 2/2 boots · up 27 s |
| hw-performance | ✅ | 28 s | AES 599 · mem 2300 · disk W 35 / R 63 MB/s · 81.9 °C · 1296 MHz |
| dvfs | ✅ | 30 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 244 s | end0 ↑917/↓939 (1GE) · wlx7cdd905518f9 ↑29/↓24 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 171 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 65 s | power-cycle · up 28 s |

**Power** — min 1.7 W · avg 4.5 W · peak 5.9 W · 1186 samples

```mermaid
xychart-beta
    title "Power — NanoPi Neo 3 01"
    x-axis "sample" 1 --> 1186
    y-axis "W" 1.5 --> 6.0
    line [4.5, 4.7, 4.3, 4.2, 5.0, 4.5, 4.5, 4.2, 5.0, 4.5, 4.7, 4.0, 4.1, 4.6, 4.0, 4.0, 3.9, 4.0, 4.6, 5.0, 4.8, 4.7, 4.7, 4.5, 4.3, 5.0, 4.8, 4.2, 4.6, 4.5, 3.9, 4.0, 3.9, 4.2, 4.9, 4.9, 4.7, 4.6, 4.3, 4.2]
```

### ✅ NanoPi R3S LTS 01

`nanopi-r3s-lts` · **inplace** · image `26.11.0-trunk.161` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 52 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 48 s | power-cycle · up 15 s |
| kernel-switch | ✅ | 33 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 68 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 17 s | AES 913 · mem 5000 · disk W 153 / R 169 MB/s · 46.7 °C · 1800 MHz |
| dvfs | ✅ | 20 s | ondemand · 408–1800 MHz (peak 1800) |
| network-iperf | ✅ | 346 s | lan ↑941/↓941 (1GE) · wan ↑941/↓941 (1GE) · wlx0087422045f0 ↑7/↓24 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |

### ✅ NanoPi R6S 01

`nanopi-r6s` · **inplace** · image `26.11.0-trunk.83` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 31 s | nightly · 26.11.0-trunk.83 → 26.11.0-trunk.83 |
| reboot | ✅ | 45 s | power-cycle · up 18 s |
| kernel-switch | ✅ | 17 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 69 s | power-cycle · 2/2 boots · up 14 s |
| hw-performance | ✅ | 13 s | AES 1277 · mem 14000 · disk W 207 / R 274 MB/s · 39.8 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ✅ | 52 s | lan2 ↑941/↓941 (1GE) · wan ↑2348/↓2330 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.83 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 57 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 64 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 14 s | AES 1269 · mem 10200 · disk W 149 / R 155 MB/s · 41.6 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 236 s | lan2 ↑941/↓942 (1GE) · wan ↑2342/↓2320 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.83 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 48 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 65 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 14 s | AES 1274 · mem 8100 · disk W 148 / R 161 MB/s · 41.6 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 79 s | lan2 ↑941/↓941 (1GE) · wan ↑2346/↓2294 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.83 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 41 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 48 s | power-cycle · up 22 s |

**Power** — min 2.3 W · avg 3.8 W · peak 9.4 W · 746 samples

```mermaid
xychart-beta
    title "Power — NanoPi R6S 01"
    x-axis "sample" 1 --> 746
    y-axis "W" 2.0 --> 9.5
    line [2.8, 3.6, 3.7, 3.2, 4.0, 3.4, 3.1, 4.0, 4.4, 3.7, 3.7, 3.8, 4.2, 3.5, 3.5, 3.8, 5.1, 3.7, 3.4, 3.9, 3.5, 3.2, 3.2, 3.3, 3.2, 3.4, 3.2, 4.5, 4.3, 4.4, 3.5, 3.6, 4.7, 4.1, 4.0, 3.6, 3.9, 4.0, 4.4, 3.3]
```

### ✅ Odroid C2 01

`odroidc2` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 55 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 33 s | warm · up 16 s |
| kernel-switch | ✅ | 37 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 59 s | warm · 2/2 boots · up 15 s |
| hw-performance | ✅ | 21 s | AES 50 · mem 3500 · disk W 32 / R 141 MB/s · 47 °C · 1536 MHz |
| dvfs | ✅ | 21 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 63 s | end0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 116 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 58 s | warm · 2/2 boots · up 15 s |
| hw-performance | ✅ | 21 s | AES 51 · mem 3500 · disk W 31 / R 141 MB/s · 49 °C · 1536 MHz |
| dvfs | ✅ | 22 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 90 s | end0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 114 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 33 s | warm · up 17 s |

### ✅ Odroid C4 01

`odroidc4` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 44 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 48 s | power-cycle · up 16 s |
| kernel-switch | ✅ | 30 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 75 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 24 s | AES 979 · mem 5300 · disk W 30 / R 77 MB/s · 47.4 °C · 2100 MHz |
| dvfs | ✅ | 18 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 117 s | end0 ↑941/↓941 (1GE) · wlx24050fdd332b ↑44/↓16 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 109 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 73 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 21 s | AES 979 · mem 5200 · disk W 31 / R 76 MB/s · 48.8 °C · 2100 MHz |
| dvfs | ✅ | 20 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 85 s | end0 ↑941/↓942 (1GE) · wlx24050fdd332b ↑69/↓95 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 107 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 48 s | power-cycle · up 16 s |

### ✅ Odroid M1 01

`odroidm1` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 48 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 60 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 31 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 82 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 16 s | AES 913 · mem 5000 · disk W 1046 / R 1047 MB/s · 37.2 °C · 1992 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1992 MHz (peak 1992) |
| network-iperf | ✅ | 33 s | eth0 ↑516/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 89 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 85 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 16 s | AES 912 · mem 5000 · disk W 1032 / R 1057 MB/s · 37.8 °C · 1992 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1992 MHz (peak 1992) |
| network-iperf | ✅ | 29 s | eth0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 90 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 60 s | power-cycle · up 23 s |

**Power** — min 2.0 W · avg 5.8 W · peak 9.9 W · 501 samples

```mermaid
xychart-beta
    title "Power — Odroid M1 01"
    x-axis "sample" 1 --> 501
    y-axis "W" 1.5 --> 10.0
    line [5.4, 5.5, 5.5, 4.8, 4.4, 6.8, 5.9, 6.0, 4.4, 7.5, 5.0, 7.8, 5.9, 6.8, 4.9, 5.1, 5.0, 6.0, 6.6, 7.8, 6.3, 5.5, 5.9, 5.1, 5.9, 5.6, 6.9, 5.5, 5.8, 5.5, 5.4, 5.5, 5.8, 7.0, 5.5, 6.4, 6.2, 4.5, 4.5, 6.4]
```

### ✅ Odroid N2 01

`odroidn2` · **inplace** · image `26.11.3` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 98 s | nightly · 26.11.4 → 26.11.4 |
| reboot | ✅ | 73 s | power-cycle · up 39 s |
| kernel-switch | ✅ | 25 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 106 s | power-cycle · 2/2 boots · up 31 s |
| hw-performance | ✅ | 24 s | AES 1085 · mem 5000 · disk W 19 / R 22 MB/s · 41.5 °C · 1992 MHz |
| dvfs | ✅ | 15 s | performance · 1000–1992 MHz (peak 1992) |
| network-iperf | ✅ | 29 s | end0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 3 s | 26.11.4 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 94 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 102 s | power-cycle · 2/2 boots · up 31 s |
| hw-performance | ✅ | 25 s | AES 1085 · mem 5000 · disk W 19 / R 22 MB/s · 41.7 °C · 1992 MHz |
| dvfs | ✅ | 16 s | performance · 1000–1992 MHz (peak 1992) |
| network-iperf | ✅ | 28 s | end0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 3 s | 26.11.4 · 7.3.7-edge-meson64 |
| kernel-switch | ✅ | 90 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=7.3.7-edge-meson64 |
| reboot | ✅ | 69 s | power-cycle · up 34 s |

**Power** — min 0.9 W · avg 3.8 W · peak 8.5 W · 628 samples

```mermaid
xychart-beta
    title "Power — Odroid N2 01"
    x-axis "sample" 1 --> 628
    y-axis "W" 0.5 --> 9.0
    line [3.7, 3.9, 3.8, 4.0, 4.4, 2.9, 1.9, 3.6, 4.3, 3.7, 2.7, 4.9, 3.0, 2.4, 4.0, 3.9, 5.1, 3.7, 3.9, 5.0, 3.5, 3.9, 4.0, 3.5, 2.8, 3.7, 2.5, 3.6, 4.3, 4.9, 4.4, 3.6, 4.0, 4.9, 3.8, 4.2, 3.9, 2.9, 2.9, 3.7]
```

### ✅ Orange Pi 3 01

`orangepi3` · **inplace** · image `26.11.0-trunk.58` · 15 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 18 s | — |
| reboot | ✅ | 63 s | power-cycle · up 30 s |
| kernel-switch | ✅ | 36 s | branch=current · family=sunxi64 · installed=26.8.0-trunk.61 · boot_image=/boot/vmlinuz-6.18.33-current-sunxi64 · kernel_before=6.18.33-current-sunxi64 |
| reboot | ✅ | 313 s | power-cycle · 1/2 boots · up 23 s |
| hw-performance | ✅ | 26 s | AES 840 · mem 4600 · disk W 21 / R 23 MB/s · 48.9 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 143 s | end0 ↑918/↓942 (1GE) · wlan0 ↑47/↓114 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.58 · 6.18.33-current-sunxi64 |
| kernel-switch | ✅ | 101 s | branch=edge · family=sunxi64 · installed=26.8.0-trunk.61 · boot_image=/boot/vmlinuz-7.0.10-edge-sunxi64 · kernel_before=6.18.33-current-sunxi64 |
| reboot | ✅ | 311 s | power-cycle · 1/2 boots · up 25 s |
| hw-performance | ✅ | 27 s | AES 839 · mem 4600 · disk W 21 / R 23 MB/s · 46.8 °C · 1800 MHz |
| dvfs | ✅ | 18 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 116 s | end0 ↑912/↓941 (1GE) · wlan0 ↑21/↓81 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.58 · 7.0.10-edge-sunxi64 |
| kernel-switch | ✅ | 101 s | branch=current · family=sunxi64 · installed=26.8.0-trunk.61 · boot_image=/boot/vmlinuz-6.18.33-current-sunxi64 · kernel_before=7.0.10-edge-sunxi64 |
| reboot | ✅ | 56 s | power-cycle · up 24 s |

### ✅ Orange Pi 4 02

`orangepi4` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 40 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 49 s | power-cycle · up 18 s |
| kernel-switch | ✅ | 27 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 18 s |
| hw-performance | ✅ | 19 s | AES 1019 · mem 6600 · disk W 54 / R 260 MB/s · 60.6 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 86 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑56/↓149 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 83 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 74 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 19 s | AES 1019 · mem 6600 · disk W 55 / R 256 MB/s · 64.4 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 62 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑26/↓30 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 82 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 55 s | power-cycle · up 18 s |

**Power** — min 0.8 W · avg 6.6 W · peak 12.9 W · 567 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 4 02"
    x-axis "sample" 1 --> 567
    y-axis "W" 0.5 --> 13.0
    line [6.0, 7.4, 6.7, 5.3, 5.6, 7.1, 6.6, 5.9, 6.2, 4.9, 7.1, 6.7, 8.6, 6.0, 6.2, 5.5, 5.7, 6.5, 6.8, 7.2, 6.9, 7.8, 6.7, 6.6, 6.6, 5.2, 8.8, 6.4, 8.6, 6.8, 6.4, 6.2, 5.7, 6.9, 6.6, 7.5, 7.2, 5.9, 4.5, 7.9]
```

### ✅ Orange Pi 4 LTS 01

`orangepi4-lts` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 41 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 59 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 30 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 86 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 21 s | AES 1021 · mem 6500 · disk W 49 / R 62 MB/s · 57.2 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 213 s | eth0 ↑940/↓941 (1GE) · wlan0 ↑38/↓32 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 100 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 80 s | power-cycle · 2/2 boots · up 19 s |
| hw-performance | ✅ | 21 s | AES 1021 · mem 6600 · disk W 50 / R 60 MB/s · 61.2 °C · 1416 MHz |
| dvfs | ✅ | 22 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 172 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑33/↓31 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 103 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 58 s | power-cycle · up 21 s |

**Power** — min 0.7 W · avg 5.2 W · peak 13.6 W · 818 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 4 LTS 01"
    x-axis "sample" 1 --> 818
    y-axis "W" 0.5 --> 14.0
    line [5.3, 5.5, 3.1, 6.7, 6.0, 4.8, 4.3, 6.0, 5.7, 8.7, 5.4, 4.3, 4.0, 3.9, 4.2, 4.4, 4.1, 5.1, 5.2, 5.0, 5.4, 6.7, 5.1, 6.3, 4.5, 6.5, 7.2, 5.0, 4.3, 5.0, 5.1, 4.4, 4.2, 4.5, 5.9, 6.2, 5.8, 6.2, 3.8, 5.1]
```

### ✅ Orange Pi 5 01

`orangepi5` · **inplace** · image `26.11.0-trunk.83` · 21 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 8 s | — |
| reboot | ✅ | 58 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 84 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.90 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.0-rc6-edge-rockchip64 |
| reboot | ✅ | 77 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 25 s | AES 1314 · mem 15900 · disk W 21 / R 23 MB/s · 43.5 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2304) |
| network-iperf | ✅ | 106 s | end0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.90 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 107 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.90 · boot_image=/boot/vmlinuz-6.18.56-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 85 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 26 s | AES 1259 · mem 10200 · disk W 21 / R 22 MB/s · 45.3 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 59 s | end0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 3 s | 26.11.0-trunk.90 · 6.18.56-current-rockchip64 |
| kernel-switch | ✅ | 86 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.90 · boot_image=/boot/vmlinuz-7.3.0-rc6-edge-rockchip64 · kernel_before=6.18.56-current-rockchip64 |
| reboot | ✅ | 86 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 26 s | AES 1257 · mem 8000 · disk W 20 / R 22 MB/s · 48.1 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 32 s | end0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.90 · 7.3.0-rc6-edge-rockchip64 |
| kernel-switch | ✅ | 82 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.90 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.0-rc6-edge-rockchip64 |
| reboot | ✅ | 52 s | power-cycle · up 23 s |

**Power** — min 1.5 W · avg 2.8 W · peak 8.6 W · 800 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 5 01"
    x-axis "sample" 1 --> 800
    y-axis "W" 1.0 --> 9.0
    line [2.5, 2.9, 3.3, 3.3, 3.1, 2.8, 2.5, 2.5, 2.3, 4.8, 1.6, 1.6, 1.8, 1.9, 2.3, 2.0, 2.4, 2.3, 2.2, 3.0, 3.1, 2.8, 4.2, 2.8, 2.3, 3.1, 2.9, 2.8, 3.1, 2.6, 2.8, 2.7, 3.0, 5.0, 2.9, 2.9, 2.8, 3.2, 2.5, 2.9]
```

### ✅ Orange Pi 5+ 01

`orangepi5-plus` · **inplace** · image `26.11.0-trunk.161` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 24 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 72 s | power-cycle · up 45 s |
| kernel-switch | ✅ | 22 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 111 s | power-cycle · 2/2 boots · up 32 s |
| hw-performance | ✅ | 17 s | AES 1259 · mem 15200 · disk W 54 / R 63 MB/s · 62.8 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ✅ | 106 s | enP3p49s0 ↑2351/↓2341 (2.5GE) · enP4p65s0 ↑2351/↓2299 (2.5GE) · wlxe0e1a9380c53 ↑499/↓276 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 99 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 111 s | power-cycle · 2/2 boots · up 33 s |
| hw-performance | ✅ | 18 s | AES 1245 · mem 6600 · disk W 47 / R 58 MB/s · 64.7 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 223 s | enP3p49s0 ↑2353/↓2354 (2.5GE) · enP4p65s0 ↑2351/↓2295 (2.5GE) · wlxe0e1a9380c53 ↑704/↓336 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 73 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 97 s | power-cycle · 2/2 boots · up 28 s |
| hw-performance | ✅ | 18 s | AES 1243 · mem 8000 · disk W 51 / R 57 MB/s · 67.5 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 110 s | enP3p49s0 ↑2348/↓2354 (2.5GE) · enP4p65s0 ↑2352/↓2325 (2.5GE) · wlxe0e1a9380c53 ↑672/↓324 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 66 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 56 s | power-cycle · up 26 s |

**Power** — min 0.6 W · avg 7.5 W · peak 14.4 W · 758 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 5+ 01"
    x-axis "sample" 1 --> 758
    y-axis "W" 0.5 --> 14.5
    line [7.8, 5.3, 5.8, 7.5, 4.2, 5.0, 5.3, 8.7, 6.8, 7.5, 8.5, 8.3, 7.7, 7.8, 7.0, 5.8, 6.8, 3.7, 7.3, 9.5, 7.9, 7.8, 8.2, 7.8, 8.0, 9.0, 9.8, 8.6, 8.9, 5.8, 6.0, 6.5, 9.8, 8.7, 9.5, 8.3, 8.9, 8.5, 8.8, 5.2]
```

### ✅ Orange Pi Lite 2 01

`orangepilite2` · **inplace** · image `26.11.0-trunk.108` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 306 s | nightly · 26.11.0-trunk.108 → 26.11.0-trunk.110 |
| reboot | ✅ | 45 s | warm · up 27 s |
| kernel-switch | ✅ | 39 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.110 · boot_image=/boot/vmlinuz-6.18.57-current-sunxi64 · kernel_before=6.18.57-current-sunxi64 |
| reboot | ✅ | 74 s | warm · 2/2 boots · up 24 s |
| hw-performance | ✅ | 29 s | AES 771 · mem 4400 · disk W 22 / R 1 MB/s · 73.9 °C · 1800 MHz |
| dvfs | ✅ | 20 s | ondemand · 480–1704 MHz (peak 1704) |
| network-iperf | ✅ | 37 s | wlan0 ↑5/↓27 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.110 · 6.18.57-current-sunxi64 |
| kernel-switch | ✅ | 118 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.110 · boot_image=/boot/vmlinuz-7.3.0-edge-sunxi64 · kernel_before=6.18.57-current-sunxi64 |
| reboot | ✅ | 75 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 31 s | AES 771 · mem 4300 · disk W 14 / R 1 MB/s · 78.2 °C · 1800 MHz |
| dvfs | ✅ | 22 s | ondemand · 480–1704 MHz (peak 1800) |
| network-iperf | ✅ | 37 s | wlan0 ↑9/↓19 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.110 · 7.3.0-edge-sunxi64 |
| kernel-switch | ✅ | 122 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.110 · boot_image=/boot/vmlinuz-6.18.57-current-sunxi64 · kernel_before=7.3.0-edge-sunxi64 |
| reboot | ✅ | 40 s | warm · up 22 s |

### ✅ Orange Pi One+ 01

`orangepioneplus` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 61 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 36 s | warm · up 20 s |
| kernel-switch | ✅ | 43 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 67 s | warm · 2/2 boots · up 20 s |
| hw-performance | ✅ | 27 s | AES 839 · mem 4600 · disk W 21 / R 23 MB/s · 63.8 °C · 1800 MHz |
| dvfs | ✅ | 21 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 115 s | end0 ↑918/↓940 (1GE) · wlx00e04c881724 ↑116/↓126 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 125 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 67 s | warm · 2/2 boots · up 20 s |
| hw-performance | ✅ | 27 s | AES 840 · mem 4600 · disk W 21 / R 23 MB/s · 68.5 °C · 1800 MHz |
| dvfs | ✅ | 21 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 87 s | end0 ↑913/↓941 (1GE) · wlx00e04c881724 ↑38/↓63 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 126 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 40 s | warm · up 23 s |

### ✅ Orange Pi PC + 01

`orangepipcplus` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 95 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 49 s | warm · up 32 s |
| kernel-switch | ✅ | 64 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 87 s | warm · 2/2 boots · up 32 s |
| hw-performance | ✅ | 33 s | AES 25 · mem 2200 · disk W 1 / R 77 MB/s · 53.6 °C · 1296 MHz |
| dvfs | ✅ | 25 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 98 s | end0 ↑93/↓94 (10/100ME) · wlan0 ↑12/↓11 (Wi-Fi 4) · wlan1 ↑5/↓3 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 182 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 81 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 34 s | AES 25 · mem 2200 · disk W 1 / R 78 MB/s · 59.2 °C · 1296 MHz |
| dvfs | ✅ | 28 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 94 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑19/↓16 (Wi-Fi 4) · wlan1 ↑30/↓12 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 187 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 44 s | warm · up 27 s |

### ✅ OrangePi 3 LTS 01

`orangepi3-lts` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 55 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 57 s | power-cycle · up 25 s |
| kernel-switch | ✅ | 44 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 94 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 19 s | AES 750 · mem 4100 · disk W 47 / R 128 MB/s · 69.1 °C · 1608 MHz |
| dvfs | ✅ | 20 s | ondemand · 480–1608 MHz (peak 1608) |
| network-iperf | ✅ | 91 s | end0 ↑915/↓940 (1GE) · wlan0 ↑114/↓79 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 95 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 95 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 20 s | AES 750 · mem 4100 · disk W 44 / R 127 MB/s · 71.3 °C · 1608 MHz |
| dvfs | ✅ | 21 s | ondemand · 480–1608 MHz (peak 1608) |
| network-iperf | ✅ | 180 s | end0 ↑918/↓941 (1GE) · wlan0 ↑135/↓98 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 90 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 58 s | power-cycle · up 25 s |

**Power** — min 1.0 W · avg 3.3 W · peak 4.7 W · 747 samples

```mermaid
xychart-beta
    title "Power — OrangePi 3 LTS 01"
    x-axis "sample" 1 --> 747
    y-axis "W" 0.5 --> 5.0
    line [3.2, 3.6, 3.3, 2.6, 3.6, 3.3, 3.4, 2.8, 2.8, 2.9, 3.7, 4.0, 3.6, 3.2, 3.2, 3.6, 3.7, 3.5, 3.7, 3.5, 3.1, 3.3, 2.4, 3.0, 3.4, 3.6, 3.6, 2.9, 3.0, 3.0, 2.9, 3.0, 3.6, 3.8, 3.5, 3.7, 3.4, 3.5, 2.6, 3.3]
```

### ✅ Quadra 01

`inovato-quadra` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 59 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 62 s | power-cycle · up 25 s |
| kernel-switch | ✅ | 39 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 88 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 28 s | AES 794 · mem 3600 · disk W 16 / R 1 MB/s · 66.6 °C · 1704 MHz |
| dvfs | ✅ | 21 s | ondemand · 480–1704 MHz (peak 1704) |
| network-iperf | ✅ | 120 s | eth0 ↑94/↓94 (10/100ME) · wlan0 ↑9/↓20 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 117 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 90 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 30 s | AES 792 · mem 2800 · disk W 21 / R 1 MB/s · 68.1 °C · 1704 MHz |
| dvfs | ✅ | 22 s | ondemand · 480–1704 MHz (peak 1704) |
| network-iperf | ✅ | 206 s | eth0 ↑94/↓94 (10/100ME) · wlan0 ↑8/↓16 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 112 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 62 s | power-cycle · up 23 s |

**Power** — min 2.2 W · avg 3.8 W · peak 6.0 W · 848 samples

```mermaid
xychart-beta
    title "Power — Quadra 01"
    x-axis "sample" 1 --> 848
    y-axis "W" 2.0 --> 6.5
    line [4.2, 4.1, 3.7, 2.6, 4.0, 3.9, 3.3, 4.0, 3.1, 4.2, 4.5, 3.7, 3.4, 3.3, 3.5, 3.7, 4.0, 3.7, 3.9, 3.9, 3.7, 4.0, 3.3, 4.2, 4.0, 4.8, 3.7, 3.8, 3.7, 3.7, 3.6, 4.0, 3.6, 4.0, 4.3, 4.1, 4.4, 4.3, 3.8, 3.4]
```

### ✅ R58HD 01

`mekotronics-r58hd` · **inplace** · image `26.11.0-trunk.161` · 5 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 26 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 55 s | power-cycle · up 22 s |
| hw-performance | ✅ | 14 s | AES 1302 · mem 11000 · disk W 249 / R 285 MB/s · 48.1 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1200–1800 MHz (peak 2304) |
| network-iperf | ❌ | 865 s | end0 ↑875/↓0 (1GE) · enP3p49s0 ↑940/↓941 (1GE) · wlan0 ↑543/↓152 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 9 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |

**Power** — min 2.8 W · avg 4.9 W · peak 11.7 W · 806 samples

```mermaid
xychart-beta
    title "Power — R58HD 01"
    x-axis "sample" 1 --> 806
    y-axis "W" 2.5 --> 12.0
    line [4.9, 5.6, 4.3, 5.5, 7.7, 5.0, 4.7, 4.7, 4.7, 4.7, 4.8, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.8, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.9, 4.8, 4.7, 4.8, 4.8, 5.3, 4.7, 4.7, 4.7, 4.9]
```

### ✅ R58S2 01

`mekotronics-r58s2` · **inplace** · image `26.11.0-trunk.161` · 6 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 29 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 56 s | power-cycle · up 16 s |
| hw-performance | ✅ | 14 s | AES 1273 · mem 14000 · disk W 211 / R 272 MB/s · 43.5 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2352) |
| network-iperf | ✅ | 58 s | end1 ↑941/↓941 (1GE) · wlan0 ↑58/↓164 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |

**Power** — min 2.3 W · avg 3.6 W · peak 10.5 W · 136 samples

```mermaid
xychart-beta
    title "Power — R58S2 01"
    x-axis "sample" 1 --> 136
    y-axis "W" 2.0 --> 11.0
    line [2.5, 2.5, 3.7, 3.6, 3.9, 4.6, 3.5, 3.7, 3.9, 2.5, 2.7, 2.8, 3.6, 2.7, 2.5, 2.8, 2.8, 3.6, 4.4, 4.3, 3.9, 3.7, 3.1, 8.0, 8.7, 3.4, 3.5, 3.5, 3.2, 3.1, 3.2, 3.4, 3.4, 3.3, 3.2, 3.4, 3.3, 3.3, 3.5, 3.4]
```

### ✅ Raspberry Pi 3B

`rpi4b` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 120 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 50 s | warm · up 31 s |
| kernel-switch | ✅ | 75 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 92 s | warm · 2/2 boots · up 30 s |
| hw-performance | ✅ | 39 s | AES 20 · mem 1400 · disk W 20 / R 22 MB/s · 55.8 °C · 1200 MHz |
| dvfs | ✅ | 33 s | ondemand · 600–1200 MHz (peak 1200) |
| network-iperf | ✅ | 77 s | enxb827eb253a53 ↑94/↓94 (10/100ME) · wlan0 ↑26/↓32 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 6.18.68-current-bcm2711 |
| kernel-switch | ✅ | 247 s | branch=edge · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 93 s | warm · 2/2 boots · up 31 s |
| hw-performance | ✅ | 40 s | AES 20 · mem 1400 · disk W 19 / R 22 MB/s · 56.9 °C · 1200 MHz |
| dvfs | ✅ | 35 s | ondemand · 600–1200 MHz (peak 1200) |
| network-iperf | ✅ | 146 s | enxb827eb253a53 ↑94/↓94 (10/100ME) · wlan0 ↑30/↓36 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 7.3.9-edge-bcm2711 |
| kernel-switch | ✅ | 238 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=7.3.9-edge-bcm2711 |
| reboot | ✅ | 49 s | warm · up 30 s |

### ✅ Raspberry Pi 5B

`rpi4b` · **inplace** · image `26.11.4` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 25 s | nightly · 26.11.4 → 26.11.4 |
| reboot | ✅ | 58 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 13 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 81 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 15 s | AES 1368 · mem 10000 · disk W 51 / R 87 MB/s · 70.5 °C · 2400 MHz |
| dvfs | ✅ | 14 s | ondemand · 1500–2400 MHz (peak 2400) |
| network-iperf | ✅ | 53 s | end0 ↑935/↓940 (1GE) · wld0 ↑175/↓147 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 3 s | 26.11.4 · 6.18.68-current-bcm2711 |
| kernel-switch | ✅ | 54 s | branch=edge · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 80 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 15 s | AES 1368 · mem 9100 · disk W 51 / R 84 MB/s · 72.7 °C · 2400 MHz |
| dvfs | ✅ | 16 s | ondemand · 1500–2400 MHz (peak 2400) |
| network-iperf | ✅ | 51 s | end0 ↑936/↓941 (1GE) · wld0 ↑223/↓219 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.4 · 7.3.9-edge-bcm2711 |
| kernel-switch | ✅ | 52 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=7.3.9-edge-bcm2711 |
| reboot | ✅ | 55 s | power-cycle · up 21 s |

**Power** — min 2.3 W · avg 6.4 W · peak 12.3 W · 467 samples

```mermaid
xychart-beta
    title "Power — Raspberry Pi 5B"
    x-axis "sample" 1 --> 467
    y-axis "W" 2.0 --> 12.5
    line [6.2, 6.0, 5.4, 4.4, 5.1, 6.1, 7.0, 4.8, 7.3, 4.9, 3.9, 7.2, 7.4, 9.8, 7.2, 6.6, 6.2, 6.5, 7.1, 6.0, 6.9, 7.2, 5.2, 6.6, 5.5, 3.5, 7.0, 6.6, 8.2, 7.5, 7.3, 7.0, 7.1, 7.4, 6.4, 6.9, 7.1, 5.4, 3.9, 6.2]
```

### ✅ Raspberry Pi Zero 2W

`rpi4b` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 93 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 42 s | warm · up 23 s |
| kernel-switch | ✅ | 55 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 79 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 33 s | AES 33 · mem 2100 · disk W 1 / R 22 MB/s · 56.9 °C · 1000 MHz |
| dvfs | ✅ | 25 s | ondemand · 600–1000 MHz (peak 1000) |
| network-iperf | ✅ | 43 s | wlan0 ↑32/↓38 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-bcm2711 |
| kernel-switch | ✅ | 203 s | branch=edge · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 73 s | warm · 2/2 boots · up 21 s |
| hw-performance | ✅ | 33 s | AES 33 · mem 2200 · disk W 19 / R 22 MB/s · 58 °C · 1000 MHz |
| dvfs | ✅ | 27 s | ondemand · 600–1000 MHz (peak 1000) |
| network-iperf | ✅ | 39 s | wlan0 ↑31/↓32 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-bcm2711 |
| kernel-switch | ✅ | 202 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=7.3.9-edge-bcm2711 |
| reboot | ✅ | 44 s | warm · up 25 s |

### ✅ ROCK 2F 01

`rock-2f` · **inplace** · image `26.11.0-trunk.161` · 7 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 16 s | — |
| reboot | ✅ | 11 s | power-cycle |
| kernel-switch | ✅ | 44 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 43 s | power-cycle · 1/2 boots · up 22 s |
| hw-performance | ✅ | 28 s | AES 819 · mem 5900 · disk W 21 / R 2 MB/s · 53.8 °C · 2016 MHz |
| dvfs | ✅ | 22 s | ondemand · 408–2016 MHz (peak 2016) |
| network-iperf | ✅ | 39 s | wlan0 ↑178/↓263 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |

### ✅ Rock 5B 01

`rock-5b` · **inplace** · image `26.11.0-trunk.161` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 29 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 142 s | power-cycle · up 110 s |
| kernel-switch | ✅ | 23 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 258 s | power-cycle · 2/2 boots · up 112 s |
| hw-performance | ✅ | 20 s | AES 1291 · mem 15600 · disk W 27 / R 75 MB/s · 57.3 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2352) |
| network-iperf | ✅ | 112 s | enP4p65s0 ↑2349/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 87 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 240 s | power-cycle · 2/2 boots · up 102 s |
| hw-performance | ✅ | 20 s | AES 1285 · mem 10400 · disk W 25 / R 78 MB/s · 64.7 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 29 s | enP4p65s0 ↑2352/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 69 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 255 s | power-cycle · 2/2 boots · up 102 s |
| hw-performance | ✅ | 20 s | AES 1281 · mem 8200 · disk W 26 / R 75 MB/s · 68.4 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 28 s | end0 ↑2353/↓2354 Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 69 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 133 s | power-cycle · up 103 s |

**Power** — min 0.8 W · avg 5.0 W · peak 12.7 W · 945 samples

```mermaid
xychart-beta
    title "Power — Rock 5B 01"
    x-axis "sample" 1 --> 945
    y-axis "W" 0.5 --> 13.0
    line [4.2, 4.1, 3.5, 3.3, 4.3, 3.9, 3.2, 3.3, 4.0, 3.3, 3.4, 5.2, 3.4, 3.4, 4.1, 4.3, 4.2, 5.5, 5.7, 5.8, 5.7, 5.8, 6.1, 7.4, 6.7, 6.6, 6.0, 5.9, 5.8, 5.8, 5.6, 5.8, 6.1, 7.7, 6.7, 6.8, 6.7, 4.6, 3.4, 3.5]
```

### ✅ Rock 5B 02

`rock-5b` · **inplace** · image `26.11.0-trunk.161` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 23 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 137 s | power-cycle · up 110 s |
| kernel-switch | ✅ | 17 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 259 s | power-cycle · 2/2 boots · up 109 s |
| hw-performance | ✅ | 16 s | AES 1287 · mem 14000 · disk W 66 / R 82 MB/s · 60.1 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2352) |
| network-iperf | ✅ | 107 s | enP4p65s0 ↑2348/↓2345 (2.5GE) · wlP2p33s0 ↑493/↓397 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 85 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 245 s | power-cycle · 2/2 boots · up 110 s |
| hw-performance | ✅ | 17 s | AES 1296 · mem 10300 · disk W 63 / R 73 MB/s · 65.6 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 81 s | enP4p65s0 ↑2353/↓2350 (2.5GE) · wlP2p33s0 ↑676/↓190 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 64 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 256 s | power-cycle · 2/2 boots · up 108 s |
| hw-performance | ✅ | 18 s | AES 1293 · mem 5100 · disk W 43 / R 81 MB/s · 68.4 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 54 s | end0 ↑2353/↓2354 · wlP2p33s0 ↑623/↓304 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 62 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 131 s | power-cycle · up 105 s |

**Power** — min 0.6 W · avg 5.3 W · peak 13.9 W · 973 samples

```mermaid
xychart-beta
    title "Power — Rock 5B 02"
    x-axis "sample" 1 --> 973
    y-axis "W" 0.5 --> 14.0
    line [4.8, 4.4, 4.0, 4.7, 4.4, 4.0, 4.2, 3.8, 4.2, 4.1, 5.8, 4.4, 5.1, 4.7, 5.1, 4.6, 5.6, 5.6, 5.1, 5.9, 5.6, 6.0, 6.9, 6.9, 6.6, 6.6, 5.5, 5.6, 5.6, 5.1, 5.7, 5.6, 6.1, 7.7, 6.9, 6.5, 6.4, 4.3, 4.0, 4.1]
```

### ✅ Rock 5B+ 01

`rock-5b-plus` · **inplace** · image `26.11.0-trunk.135` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 254 s | nightly · 26.11.0-trunk.135 → 26.11.0-trunk.159 |
| reboot | ✅ | 46 s | power-cycle · up 12 s |
| kernel-switch | ✅ | 60 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.12.28-current-meson |
| reboot | ✅ | 105 s | power-cycle · 2/2 boots · up 32 s |
| hw-performance | ✅ | 18 s | AES 1277 · mem 14100 · disk W 69 / R 82 MB/s · 58.2 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 1800–1800 MHz (peak 2304) |
| network-iperf | ✅ | 30 s | enP4p65s0 ↑2350/↓2353 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 120 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 89 s | power-cycle · 2/2 boots · up 26 s |
| hw-performance | ✅ | 19 s | AES 1276 · mem 10000 · disk W 21 / R 73 MB/s · 59.2 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 54 s | enP4p65s0 ↑2351/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 65 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 88 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 17 s | AES 1274 · mem 8200 · disk W 63 / R 73 MB/s · 61.9 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 29 s | end0 ↑2351/↓2354 Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 67 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 55 s | power-cycle · up 24 s |

**Power** — min 0.9 W · avg 5.0 W · peak 13.8 W · 675 samples

```mermaid
xychart-beta
    title "Power — Rock 5B+ 01"
    x-axis "sample" 1 --> 675
    y-axis "W" 0.5 --> 14.0
    line [4.0, 3.9, 3.7, 4.0, 4.4, 3.9, 4.7, 3.8, 4.4, 3.7, 4.0, 3.6, 3.8, 3.8, 3.2, 4.2, 5.7, 4.4, 4.3, 4.4, 3.7, 3.7, 3.7, 5.6, 4.3, 6.6, 7.8, 6.5, 6.7, 6.9, 6.5, 5.0, 4.3, 6.5, 8.1, 6.8, 7.0, 6.7, 6.1, 3.6]
```

### ✅ Rock 5T 01

`rock-5t` · **inplace** · image `26.11.4` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 53 s | nightly · 26.11.4 → 26.11.4 |
| reboot | ✅ | 65 s | power-cycle · up 32 s |
| kernel-switch | ✅ | 33 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 268 s | power-cycle · 2/2 boots · up 111 s |
| hw-performance | ✅ | 24 s | AES 1260 · mem 10000 · disk W 18 / R 68 MB/s · 54.5 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 87 s | enP3p49s0 ↑2347/↓2230 (2.5GE) · enP4p65s0 ↑2344/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.4 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 377 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 102 s | power-cycle · 2/2 boots · up 31 s |
| hw-performance | ✅ | 24 s | AES 1253 · mem 8000 · disk W 22 / R 68 MB/s · 55.5 °C · 1800 MHz |
| dvfs | ✅ | 20 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 35 s | wlP2p33s0 ↑591/↓251 (Wi-Fi 6) · end0 ↑?/↓? · end1 ↑?/↓? Mbps |
| store-versions | ✅ | 4 s | 26.11.4 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 231 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 69 s | power-cycle · up 32 s |

**Power** — min 1.8 W · avg 7.3 W · peak 14.1 W · 843 samples

```mermaid
xychart-beta
    title "Power — Rock 5T 01"
    x-axis "sample" 1 --> 843
    y-axis "W" 1.5 --> 14.5
    line [8.0, 8.0, 6.1, 8.3, 5.9, 7.1, 6.5, 6.4, 5.6, 6.5, 6.5, 7.2, 7.9, 7.0, 7.5, 7.4, 7.3, 7.0, 7.0, 7.2, 8.5, 7.7, 7.0, 7.0, 7.4, 7.7, 6.3, 4.9, 8.2, 8.8, 8.1, 8.3, 7.7, 8.1, 8.8, 7.8, 8.2, 8.1, 6.5, 6.4]
```

### ✅ Rockpi 4C 01

`rockpi-4c` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 40 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 89 s | power-cycle · up 52 s |
| kernel-switch | ✅ | 28 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 142 s | power-cycle · 2/2 boots · up 53 s |
| hw-performance | ✅ | 19 s | AES 1021 · mem 6500 · disk W 75 / R 143 MB/s · 57.2 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 89 s | end0 ↑941/↓941 (1GE) · wlan0 ↑39/↓36 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 80 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 179 s | power-cycle · 2/2 boots · up 74 s |
| hw-performance | ✅ | 19 s | AES 1017 · mem 6600 · disk W 75 / R 147 MB/s · 58.9 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 63 s | end0 ↑941/↓941 (1GE) · wlan0 ↑58/↓114 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 80 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 86 s | power-cycle · up 50 s |

**Power** — min 1.5 W · avg 6.2 W · peak 12.5 W · 759 samples

```mermaid
xychart-beta
    title "Power — Rockpi 4C 01"
    x-axis "sample" 1 --> 759
    y-axis "W" 1.0 --> 13.0
    line [6.8, 7.2, 5.2, 4.0, 4.5, 8.2, 7.0, 4.2, 4.4, 6.9, 4.0, 5.0, 7.8, 7.9, 6.4, 6.6, 6.0, 5.9, 7.1, 7.1, 7.7, 6.2, 4.5, 4.4, 5.7, 5.0, 4.5, 4.1, 6.8, 8.1, 7.6, 6.8, 7.0, 7.2, 9.0, 7.8, 7.5, 4.5, 4.3, 6.5]
```

### ✅ Rockpi E 01

`rockpi-e` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 62 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 51 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 40 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 86 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 29 s | AES 603 · mem 3300 · disk W 21 / R 23 MB/s · 62.9 °C · 1296 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 94 s | end0 ↑939/↓941 (1GE) · end1 ↑94/↓94 (10/100ME) · wlx7ca7b020e87c ↑154/↓97 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 154 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 87 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 30 s | AES 603 · mem 3300 · disk W 21 / R 22 MB/s · 63.8 °C · 1296 MHz |
| dvfs | ✅ | 24 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 149 s | end0 ↑939/↓941 (1GE) · end1 ↑94/↓94 (10/100ME) · wlx7ca7b020e87c ↑162/↓194 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 145 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 55 s | power-cycle · up 22 s |

### ✅ Rockpi S 01

`rockpi-s` · **inplace** · image `26.11.0-trunk.161` · 14 ✅ · 2 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 121 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 71 s | power-cycle · up 33 s |
| kernel-switch | ✅ | 76 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 109 s | power-cycle · 2/2 boots · up 33 s |
| hw-performance | ✅ | 38 s | AES 218 · mem 1300 · disk W 21 / R 22 MB/s · 52.9 °C · 1008 MHz |
| dvfs | ✅ | 30 s | ondemand · 408–1008 MHz (peak 1008) |
| network-iperf | ❌ | 322 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑0/↓1 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 242 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 106 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 38 s | AES 217 · mem 1300 · disk W 21 / R 22 MB/s · 53.8 °C · 1008 MHz |
| dvfs | ✅ | 33 s | ondemand · 408–1008 MHz (peak 1008) |
| network-iperf | ❌ | 86 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑0/↓1 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 8 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 248 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 88 s | power-cycle · up 33 s |

**Power** — min 1.0 W · avg 1.4 W · peak 3.5 W · 1305 samples

```mermaid
xychart-beta
    title "Power — Rockpi S 01"
    x-axis "sample" 1 --> 1305
    y-axis "W" 0.5 --> 4.0
    line [1.4, 1.4, 1.5, 1.5, 1.6, 1.5, 1.3, 1.6, 1.5, 1.4, 1.5, 1.3, 1.4, 1.1, 1.7, 1.7, 1.4, 1.1, 1.2, 1.4, 1.6, 1.5, 1.5, 1.4, 1.5, 1.5, 1.4, 1.6, 1.5, 1.3, 1.9, 1.4, 1.4, 1.6, 1.5, 1.4, 1.4, 1.5, 1.2, 1.5]
```

### ✅ RockPro 64 01

`rockpro64` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 40 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 65 s | power-cycle · up 28 s |
| kernel-switch | ✅ | 28 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 99 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 19 s | AES 1022 · mem 6600 · disk W 68 / R 123 MB/s · 51.7 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 178 s | end0 ↑941/↓941 (1GE) · wlan0 ↑67/↓75 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 102 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 95 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 19 s | AES 1019 · mem 6600 · disk W 67 / R 119 MB/s · 53.3 °C · 1416 MHz |
| dvfs | ✅ | 22 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 87 s | end0 ↑941/↓941 (1GE) · wlan0 ↑108/↓91 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 100 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 65 s | power-cycle · up 29 s |

**Power** — min 1.3 W · avg 4.7 W · peak 9.6 W · 748 samples

```mermaid
xychart-beta
    title "Power — RockPro 64 01"
    x-axis "sample" 1 --> 748
    y-axis "W" 1.0 --> 10.0
    line [4.2, 5.3, 3.5, 3.5, 4.9, 5.3, 3.9, 4.6, 3.2, 5.5, 6.4, 4.8, 4.4, 4.4, 4.1, 3.8, 3.8, 3.9, 4.1, 4.9, 4.9, 4.5, 5.3, 5.1, 4.1, 4.7, 5.6, 5.1, 6.4, 4.5, 4.2, 4.7, 4.8, 5.3, 4.6, 4.8, 5.7, 4.7, 3.2, 5.3]
```

### ✅ Tinker Board 01

`tinkerboard` · **inplace** · image `26.11.6` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 73 s | nightly · 26.11.9 → 26.11.9 |
| reboot | ✅ | 65 s | power-cycle · up 28 s |
| kernel-switch | ✅ | 25 s | branch=current · family=rockchip · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip · kernel_before=6.18.68-current-rockchip |
| reboot | ✅ | 97 s | power-cycle · 2/2 boots · up 28 s |
| hw-performance | ✅ | 18 s | AES 68 · mem 3300 · disk W 52 / R 64 MB/s · 60 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 600–1800 MHz (peak 1800) |
| network-iperf | ✅ | 85 s | end0 ↑941/↓941 (1GE) · wlan0 ↑25/↓23 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.9 · 6.18.68-current-rockchip |
| kernel-switch | ✅ | 64 s | branch=edge · family=rockchip · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.4.0-rc7-edge-rockchip · kernel_before=6.18.68-current-rockchip |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 19 s | AES 67 · mem 3300 · disk W 52 / R 62 MB/s · 62.5 °C · 1800 MHz |
| dvfs | ✅ | 19 s | ondemand · 600–1800 MHz (peak 1800) |
| network-iperf | ✅ | 58 s | end0 ↑941/↓941 (1GE) · wlan0 ↑16/↓32 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.9 · 7.4.0-rc7-edge-rockchip |
| kernel-switch | ✅ | 64 s | branch=current · family=rockchip · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip · kernel_before=7.4.0-rc7-edge-rockchip |
| reboot | ✅ | 63 s | power-cycle · up 28 s |

**Power** — min 2.1 W · avg 3.9 W · peak 7.5 W · 578 samples

```mermaid
xychart-beta
    title "Power — Tinker Board 01"
    x-axis "sample" 1 --> 578
    y-axis "W" 2.0 --> 8.0
    line [3.6, 3.8, 4.2, 4.2, 3.4, 3.2, 3.8, 4.8, 4.1, 2.7, 3.7, 3.1, 4.0, 4.3, 5.4, 4.4, 2.8, 3.5, 4.5, 5.0, 4.3, 3.8, 4.5, 4.2, 3.1, 4.5, 3.2, 3.0, 4.5, 4.8, 4.5, 4.2, 3.7, 3.1, 4.3, 3.9, 4.6, 3.9, 2.8, 4.0]
```

### ✅ Tinker Board 2 01

`tinkerboard-2` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 54 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 102 s | power-cycle · up 64 s |
| kernel-switch | ✅ | 33 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 116 s | power-cycle · 2/2 boots · up 31 s |
| hw-performance | ✅ | 28 s | AES 680 · mem 4500 · disk W 20 / R 22 MB/s · 43.9 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1416) |
| network-iperf | ✅ | 62 s | end0 ↑94/↓94 (10/100ME) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 131 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 114 s | power-cycle · 2/2 boots · up 34 s |
| hw-performance | ✅ | 29 s | AES 678 · mem 4500 · disk W 20 / R 22 MB/s · 45 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1416) |
| network-iperf | ✅ | 33 s | end0 ↑94/↓94 (10/100ME) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 131 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 69 s | power-cycle · up 30 s |

**Power** — min 0.7 W · avg 5.0 W · peak 7.8 W · 752 samples

```mermaid
xychart-beta
    title "Power — Tinker Board 2 01"
    x-axis "sample" 1 --> 752
    y-axis "W" 0.5 --> 8.0
    line [5.0, 5.5, 5.0, 3.8, 5.9, 4.5, 4.7, 5.3, 4.4, 5.9, 4.5, 4.2, 5.5, 4.9, 5.8, 4.8, 4.3, 4.6, 5.3, 4.9, 5.0, 5.1, 5.2, 4.4, 5.9, 4.8, 4.3, 5.1, 5.0, 5.5, 4.9, 4.9, 5.4, 5.5, 5.0, 5.1, 5.4, 4.9, 3.4, 5.6]
```

### ✅ Udoo 01

`udoo` · **inplace** · image `26.11.0-trunk.72` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 149 s | nightly · 26.11.0-trunk.72 → 26.11.0-trunk.72 |
| reboot | ✅ | 76 s | power-cycle · up 34 s |
| kernel-switch | ✅ | 79 s | branch=current · family=imx6 · installed=26.11.0-trunk.72 · boot_image=/boot/vmlinuz-6.18.55-current-imx6 · kernel_before=6.18.55-current-imx6 |
| reboot | ✅ | 117 s | power-cycle · 2/2 boots · up 34 s |
| hw-performance | ✅ | 51 s | AES 26 · mem 756 · disk W 13 / R 20 MB/s · 54.9 °C · 996 MHz |
| dvfs | ✅ | 44 s | ondemand · 396–996 MHz (peak 996) |
| network-iperf | ✅ | 93 s | end0 ↑400/↓235 (1GE) · wlx7cdd903aa418 ↑33/↓9 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 10 s | 26.11.0-trunk.72 · 6.18.55-current-imx6 |
| kernel-switch | ✅ | 901 s | branch=edge · family=imx6 · installed=26.11.0-trunk.72 · boot_image=/boot/vmlinuz-7.1.13-edge-imx6 · kernel_before=6.18.55-current-imx6 |
| reboot | ✅ | 138 s | power-cycle · 2/2 boots · up 35 s |
| hw-performance | ✅ | 52 s | AES 26 · mem 704 · disk W 13 / R 20 MB/s · 55.5 °C · 996 MHz |
| dvfs | ✅ | 47 s | ondemand · 396–996 MHz (peak 996) |
| network-iperf | ✅ | 100 s | end0 ↑399/↓228 (1GE) · wlx7cdd903aa418 ↑31/↓20 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 10 s | 26.11.0-trunk.72 · 7.1.13-edge-imx6 |
| kernel-switch | ✅ | 1062 s | branch=current · family=imx6 · installed=26.11.0-trunk.72 · boot_image=/boot/vmlinuz-6.18.55-current-imx6 · kernel_before=7.1.13-edge-imx6 |
| reboot | ✅ | 90 s | power-cycle · up 35 s |

**Power** — min 1.3 W · avg 5.5 W · peak 8.5 W · 2467 samples

```mermaid
xychart-beta
    title "Power — Udoo 01"
    x-axis "sample" 1 --> 2467
    y-axis "W" 1.0 --> 9.0
    line [6.1, 6.1, 5.9, 6.1, 5.7, 6.0, 5.9, 6.2, 5.7, 5.1, 5.0, 5.0, 5.0, 5.0, 5.0, 5.0, 5.0, 6.0, 6.1, 6.0, 5.7, 5.8, 6.1, 5.7, 6.0, 5.4, 5.0, 5.0, 5.0, 5.0, 5.0, 5.0, 5.0, 5.0, 5.0, 5.1, 6.2, 6.0, 6.2, 5.5]
```

### ✅ UEFI x86 01

`uefi-x86` · **inplace** · image `26.11.0-trunk.161` · 14 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 54 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 96 s | power-cycle · up 58 s |
| kernel-switch | ✅ | 34 s | branch=current · family=x86 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-x86 · kernel_before=6.18.68-current-x86 |
| reboot | ✅ | 144 s | power-cycle · 2/2 boots · up 56 s |
| hw-performance | ✅ | 23 s | AES 237 · mem 4900 · disk W 26 / R 108 MB/s · 62 °C · 1920 MHz |
| dvfs | ➖ | 22 s | schedutil · 480–1920 MHz (peak 1680) · max_khz is single-core turbo, not an all-core target |
| network-iperf | ✅ | 96 s | enp1s0 ↑907/↓941 (1GE) · wlan0 ↑25/↓26 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-x86 |
| kernel-switch | ✅ | 172 s | branch=edge · family=x86 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-x86 · kernel_before=6.18.68-current-x86 |
| reboot | ✅ | 147 s | power-cycle · 2/2 boots · up 59 s |
| hw-performance | ✅ | 23 s | AES 237 · mem 4900 · disk W 28 / R 113 MB/s · 62 °C · 1920 MHz |
| dvfs | ➖ | 23 s | schedutil · 480–1920 MHz (peak 1680) · max_khz is single-core turbo, not an all-core target |
| network-iperf | ✅ | 59 s | enp1s0 ↑914/↓941 (1GE) · wlan0 ↑31/↓35 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-x86 |
| kernel-switch | ✅ | 188 s | branch=current · family=x86 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-x86 · kernel_before=7.3.9-edge-x86 |
| reboot | ✅ | 94 s | power-cycle · up 56 s |

**Power** — min 2.0 W · avg 4.0 W · peak 7.9 W · 932 samples

```mermaid
xychart-beta
    title "Power — UEFI x86 01"
    x-axis "sample" 1 --> 932
    y-axis "W" 1.5 --> 8.0
    line [3.6, 3.6, 3.4, 4.1, 5.0, 4.3, 3.4, 4.8, 3.9, 4.0, 5.0, 4.0, 3.8, 3.6, 2.5, 3.4, 4.0, 3.1, 4.2, 4.1, 3.9, 4.0, 3.9, 4.9, 4.3, 4.0, 5.1, 3.6, 3.5, 3.5, 3.7, 3.6, 4.3, 3.6, 4.2, 4.1, 3.7, 3.1, 4.5, 5.6]
```

### ✅ UNO Q 01

`arduino-uno-q` · **inplace** · image `26.11.7` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 157 s | nightly · 26.11.9 → 26.11.9 |
| reboot | ✅ | 71 s | power-cycle · up 37 s |
| kernel-switch | ✅ | 45 s | branch=edge · family=qrb2210 · installed=26.11.0-trunk.174 · boot_image=? · kernel_before=7.3.9-edge-qrb2210 |
| reboot | ✅ | 119 s | power-cycle · 2/2 boots · up 37 s |
| hw-performance | ✅ | 25 s | AES 940 · mem 5100 · disk W 157 / R 199 MB/s · 43.7 °C · 2016 MHz |
| dvfs | ✅ | 33 s | schedutil · 300–2016 MHz (peak 2016) |
| network-iperf | ✅ | 51 s | wlan0 ↑10/↓22 (Wi-Fi 5) · usb0 ↑?/↓? Mbps |
| store-versions | ✅ | 7 s | 26.11.9 · 7.3.9-edge-qrb2210 |

### ✅ VIM1 01

`khadas-vim1` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 61 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 84 s | power-cycle · up 45 s |
| kernel-switch | ✅ | 45 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 104 s | power-cycle · 2/2 boots · up 32 s |
| hw-performance | ✅ | 30 s | AES 659 · mem 3600 · disk W 18 / R 22 MB/s · 57 °C · 1512 MHz |
| dvfs | ✅ | 22 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 125 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑31/↓34 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 155 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 104 s | power-cycle · 2/2 boots · up 31 s |
| hw-performance | ✅ | 30 s | AES 651 · mem 3600 · disk W 19 / R 22 MB/s · 57 °C · 1512 MHz |
| dvfs | ✅ | 24 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 62 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑35/↓33 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 149 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 73 s | power-cycle · up 32 s |

**Power** — min 1.2 W · avg 2.2 W · peak 3.6 W · 847 samples

```mermaid
xychart-beta
    title "Power — VIM1 01"
    x-axis "sample" 1 --> 847
    y-axis "W" 1.0 --> 4.0
    line [2.2, 2.4, 2.1, 2.0, 2.5, 2.5, 2.1, 2.2, 2.3, 2.1, 2.6, 2.3, 2.5, 1.9, 1.8, 2.1, 1.7, 1.9, 2.1, 2.1, 2.4, 2.3, 2.1, 2.1, 2.4, 2.1, 2.2, 2.3, 2.2, 1.9, 2.2, 2.1, 2.4, 2.4, 2.1, 2.3, 2.3, 2.1, 2.0, 2.4]
```

### ✅ VIM2 01

`khadas-vim2` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 74 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 39 s | warm · up 23 s |
| kernel-switch | ✅ | 49 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 77 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 23 s | AES 659 · mem 3600 · disk W 36 / R 150 MB/s · 63 °C · 1512 MHz |
| dvfs | ✅ | 23 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 129 s | eth0 ↑940/↓941 (1GE) · wlan0 ↑103/↓96 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 147 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 73 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 23 s | AES 658 · mem 3600 · disk W 36 / R 146 MB/s · 64 °C · 1512 MHz |
| dvfs | ✅ | 26 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 61 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑48/↓65 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 151 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 40 s | warm · up 24 s |

### ✅ VIM4 01

`khadas-vim4` · **inplace** · image `26.11.0-trunk.161` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 40 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 58 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 26 s | branch=edge · family=meson-s4t7 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson-s4t7 · kernel_before=7.3.9-edge-meson-s4t7 |
| reboot | ✅ | 83 s | power-cycle · 2/2 boots · up 19 s |
| hw-performance | ✅ | 18 s | AES 1252 · mem 5600 · disk W 62 / R 139 MB/s · 48.3 °C · 2208 MHz |
| dvfs | ✅ | 21 s | performance · 500–2208 MHz (peak 2208) |
| network-iperf | ✅ | 61 s | eth0 ↑938/↓941 (1GE) · wlan0 ↑52/↓40 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-meson-s4t7 |

**Power** — min 1.6 W · avg 4.3 W · peak 8.8 W · 243 samples

```mermaid
xychart-beta
    title "Power — VIM4 01"
    x-axis "sample" 1 --> 243
    y-axis "W" 1.5 --> 9.0
    line [4.0, 4.4, 4.5, 4.7, 4.5, 4.5, 4.0, 4.1, 3.8, 3.0, 4.0, 4.9, 4.7, 4.6, 4.8, 4.7, 4.2, 4.3, 3.4, 4.7, 4.8, 3.8, 4.3, 2.3, 3.4, 4.8, 5.4, 4.4, 4.3, 4.3, 7.3, 4.2, 3.7, 4.2, 4.5, 4.3, 4.2, 4.9, 4.2, 4.0]
```

### ✅ ZeroPi 01

`zeropi` · **inplace** · image `26.11.0-trunk.161` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 94 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 59 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 60 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 33 s | AES 25 · mem 1500 · disk W 20 / R 23 MB/s · 48.3 °C · 1296 MHz |
| dvfs | ✅ | 25 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 34 s | end0 ↑677/↓939 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 167 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 35 s | AES 25 · mem 1600 · disk W 1 / R 22 MB/s · 50.4 °C · 1296 MHz |
| dvfs | ✅ | 29 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 33 s | end0 ↑683/↓941 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 162 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 58 s | power-cycle · up 23 s |

**Power** — min 1.2 W · avg 2.2 W · peak 3.1 W · 787 samples

```mermaid
xychart-beta
    title "Power — ZeroPi 01"
    x-axis "sample" 1 --> 787
    y-axis "W" 1.0 --> 3.5
    line [2.0, 2.1, 2.1, 2.3, 1.9, 2.2, 2.5, 2.2, 2.0, 2.0, 2.2, 2.2, 2.5, 2.2, 2.3, 2.5, 2.3, 2.2, 2.2, 2.1, 2.1, 2.2, 2.3, 2.1, 2.5, 2.0, 2.6, 1.9, 2.4, 2.2, 2.4, 2.2, 2.2, 2.4, 2.2, 2.3, 2.1, 2.2, 1.9, 2.1]
```


<!-- FLEET-STOP -->
