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

**86** boards — **71** passed, **15** failed. Most recent test of every board; failures first.

## ❌ Failed (15)

### ❌ BananaPi BPI-F3 01

`musepipro` · **inplace** · image `26.11.0-trunk.110` · 12 ✅ · 3 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 25 s | — |
| reboot | ✅ | 150 s | power-cycle · up 105 s |
| kernel-switch | ❌ | 98 s | branch=current · phase=install · dpkg_state=absent |
| reboot | ✅ | 256 s | power-cycle · 2/2 boots · up 106 s |
| hw-performance | ✅ | 27 s | AES 27 · mem 3000 · disk W 64 / R 81 MB/s · 52 °C · 1600 MHz |
| dvfs | ✅ | 23 s | performance · 614–1600 MHz (peak 1600) |
| network-iperf | ✅ | 98 s | eth0 ↑939/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 6.18.45-current-spacemit |
| kernel-switch | ❌ | 100 s | branch=edge · phase=install · dpkg_state=absent |
| reboot | ✅ | 261 s | power-cycle · 2/2 boots · up 110 s |
| hw-performance | ✅ | 24 s | AES 27 · mem 3000 · disk W 22 / R 81 MB/s · 51 °C · 1600 MHz |
| dvfs | ✅ | 23 s | performance · 614–1600 MHz (peak 1600) |
| network-iperf | ✅ | 35 s | eth0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 6.18.45-current-spacemit |
| kernel-switch | ❌ | 98 s | branch=current · phase=install · dpkg_state=absent |
| reboot | ✅ | 143 s | power-cycle · up 107 s |

**Power** — min 2.4 W · avg 3.8 W · peak 6.6 W · 1063 samples

```mermaid
xychart-beta
    title "Power — BananaPi BPI-F3 01"
    x-axis "sample" 1 --> 1063
    y-axis "W" 2.0 --> 7.0
    line [3.7, 3.8, 4.1, 3.7, 3.5, 3.7, 3.9, 3.9, 3.6, 4.0, 3.5, 3.5, 3.8, 3.8, 3.5, 3.7, 4.6, 3.9, 3.8, 3.7, 4.1, 3.9, 3.9, 3.5, 4.1, 3.5, 3.5, 3.9, 3.8, 3.4, 3.7, 4.2, 4.1, 4.0, 3.9, 4.0, 3.6, 4.1, 3.6, 3.5]
```

### ❌ Cubie A5E 01

`radxa-cubie-a5e` · **inplace** · image `26.11.0-trunk.133` · 1 ✅ · 1 ❌ · 14 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 113 s | nightly · 26.11.0-trunk.134 → 26.11.0-trunk.134 |
| reboot | ❌ | 221 s | power-cycle |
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

**Power** — min 2.2 W · avg 3.8 W · peak 4.3 W · 274 samples

```mermaid
xychart-beta
    title "Power — Cubie A5E 01"
    x-axis "sample" 1 --> 274
    y-axis "W" 2.0 --> 4.5
    line [3.8, 3.8, 4.0, 4.1, 4.1, 4.0, 4.0, 4.1, 4.2, 4.3, 4.0, 4.1, 4.0, 4.0, 4.2, 3.9, 3.9, 4.0, 2.5, 3.4, 3.4, 3.8, 3.7, 3.6, 3.6, 3.6, 3.7, 3.6, 3.6, 3.6, 3.6, 3.6, 3.6, 3.6, 3.6, 3.6, 3.6, 3.6, 3.6, 3.6]
```

### ❌ Edge2 01

`khadas-edge2` · **inplace** · image `26.11.0-trunk.146` · 14 ✅ · 1 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 14 s | — |
| reboot | ✅ | 148 s | power-cycle · up 116 s |
| kernel-switch | ✅ | 58 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 273 s | power-cycle · 2/2 boots · up 117 s |
| hw-performance | ✅ | 15 s | AES 1272 · mem 5700 · disk W 105 / R 204 MB/s · 42.5 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 33 s | wlP4p65s0 ↑163/↓259 (Wi-Fi 5) · enx00e04c360603 ↑?/↓? Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 59 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 271 s | power-cycle · 2/2 boots · up 117 s |
| hw-performance | ✅ | 16 s | AES 1272 · mem 5700 · disk W 105 / R 254 MB/s · 42.5 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 33 s | wlP4p65s0 ↑428/↓373 (Wi-Fi 5) · enx00e04c360603 ↑?/↓? Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 54 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ❌ | 125 s | power-cycle · up 95 s |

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

### ❌ NanoPi Neo 2 Black 01

`nanopineo2black` · **inplace** · image `26.11.0-trunk.146` · 15 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ❌ | 405 s | — |
| reboot | ✅ | 375 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 50 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 81 s | power-cycle · 2/2 boots · up 19 s |
| hw-performance | ✅ | 26 s | AES 402 · mem 2300 · disk W 43 / R 43 MB/s · 86.8 °C · 1368 MHz |
| dvfs | ✅ | 25 s | ondemand · 480–1008 MHz (peak 1008) |
| network-iperf | ✅ | 65 s | end0 ↑843/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-sunxi64 |
| kernel-switch | ✅ | 142 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 85 s | power-cycle · 2/2 boots · up 18 s |
| hw-performance | ✅ | 28 s | AES 378 · mem 2100 · disk W 42 / R 43 MB/s · 90.8 °C · 1368 MHz |
| dvfs | ✅ | 29 s | ondemand · 480–1008 MHz (peak 1008) |
| network-iperf | ✅ | 64 s | end0 ↑891/↓941 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 7.3.7-edge-sunxi64 |
| kernel-switch | ✅ | 152 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=7.3.7-edge-sunxi64 |
| reboot | ✅ | 58 s | power-cycle · up 19 s |

**Power** — min 1.7 W · avg 3.0 W · peak 4.7 W · 1277 samples

```mermaid
xychart-beta
    title "Power — NanoPi Neo 2 Black 01"
    x-axis "sample" 1 --> 1277
    y-axis "W" 1.5 --> 5.0
    line [3.3, 3.1, 2.4, 2.5, 2.5, 2.6, 2.4, 2.6, 2.4, 2.5, 2.6, 2.5, 2.5, 2.6, 2.7, 2.6, 2.6, 2.7, 2.8, 3.5, 3.5, 3.6, 3.5, 3.6, 3.3, 3.2, 3.5, 3.4, 3.4, 3.3, 3.3, 3.5, 3.5, 3.1, 3.5, 3.5, 3.4, 3.5, 3.3, 3.4]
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
| upgrade | ❌ | 106 s | nightly · ? → ? |
| reboot | ✅ | 60 s | power-cycle · up 24 s |
| kernel-switch | ✅ | 71 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 94 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 34 s | AES 704 · mem 3000 · disk W 21 / R 23 MB/s · 73.4 °C · 1512 MHz |
| dvfs | ✅ | 28 s | ondemand · 480–1512 MHz (peak 1512) |
| network-iperf | ✅ | 147 s | end0 ↑876/↓941 (1GE) · wlx7c023a625db1 ↑138/↓128 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 6.18.66-current-sunxi64 |
| kernel-switch | ✅ | 151 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 95 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 34 s | AES 704 · mem 3000 · disk W 21 / R 22 MB/s · 72.2 °C · 1512 MHz |
| dvfs | ✅ | 32 s | ondemand · 480–1512 MHz (peak 1512) |
| network-iperf | ✅ | 146 s | end0 ↑863/↓941 (1GE) · wlx7c023a625db1 ↑123/↓98 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 7 s | 7.3.7-edge-sunxi64 |
| kernel-switch | ✅ | 154 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=7.3.7-edge-sunxi64 |
| reboot | ✅ | 65 s | power-cycle · up 25 s |

**Power** — min 1.7 W · avg 3.5 W · peak 4.9 W · 954 samples

```mermaid
xychart-beta
    title "Power — Orange Pi Zero2 01"
    x-axis "sample" 1 --> 954
    y-axis "W" 1.5 --> 5.0
    line [3.3, 3.6, 3.7, 3.5, 2.8, 3.7, 3.7, 3.7, 3.0, 3.3, 3.8, 3.7, 3.8, 3.4, 3.5, 3.5, 3.5, 3.6, 3.6, 3.7, 3.6, 3.7, 3.8, 3.2, 3.3, 3.5, 3.4, 3.8, 3.7, 3.1, 3.8, 3.4, 3.5, 3.5, 3.6, 3.5, 3.6, 3.5, 3.4, 2.8]
```

### ❌ Orange Pi+ 2E 02

`orangepiplus2e` · **inplace** · image `26.11.0-trunk.146` · 1 ✅ · 1 ❌ · 14 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 115 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ❌ | 223 s | power-cycle |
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

### ❌ Rock 5T 01

`rock-5t` · **inplace** · image `26.11.3` · 3 ✅ · 1 ❌ · 12 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 1097 s | nightly · 26.11.4 → 26.11.4 |
| reboot | ✅ | 63 s | power-cycle · up 30 s |
| kernel-switch | ✅ | 274 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ❌ | 662 s | power-cycle · 0/2 boots |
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

**Power** — min 3.6 W · avg 7.5 W · peak 14.2 W · 1288 samples

```mermaid
xychart-beta
    title "Power — Rock 5T 01"
    x-axis "sample" 1 --> 1288
    y-axis "W" 3.5 --> 14.5
    line [8.4, 7.8, 7.7, 8.6, 7.8, 7.8, 8.0, 7.6, 7.5, 7.6, 7.5, 7.6, 7.6, 7.6, 7.6, 7.4, 7.4, 7.6, 7.5, 7.8, 6.5, 8.3, 7.9, 8.1, 8.8, 8.0, 7.6, 6.9, 7.1, 7.1, 7.1, 6.1, 7.5, 7.1, 7.1, 7.1, 6.2, 6.5, 6.6, 6.5]
```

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

### ❌ UEFI/DT arm64 01

`jetson-nano` · **inplace** · image `26.11.0-trunk` · 0 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| reachable | ❌ | — | ip=10.0.50.69 · reachable=False · port=22 |

### ❌ UNO Q 01

`arduino-uno-q` · **inplace** · image `26.11.0-trunk.141` · 3 ✅ · 1 ❌ · 4 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 74 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 110 s | power-cycle · up 75 s |
| kernel-switch | ✅ | 42 s | branch=edge · family=qrb2210 · installed=26.11.0-trunk.159 · boot_image=? · kernel_before=7.3.1-edge-qrb2210 |
| reboot | ❌ | 264 s | power-cycle · 1/2 boots · up 34 s |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |

### ❌ VIM3 01

`khadas-vim3` · **inplace** · image `26.11.0-trunk.146` · 9 ✅ · 1 ❌ · 6 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 38 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 32 s | warm · up 17 s |
| kernel-switch | ✅ | 22 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 60 s | warm · 2/2 boots · up 19 s |
| hw-performance | ✅ | 15 s | AES 852 · mem 3900 · disk W 66 / R 152 MB/s · 64.2 °C · 2016 MHz |
| dvfs | ✅ | 16 s | ondemand · 1000–1512 MHz (peak 1512) |
| network-iperf | ✅ | 82 s | end0 ↑941/↓941 (1GE) · wlan0 ↑43/↓40 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 69 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ❌ | 201 s | warm · 0/2 boots |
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

## ✅ Passed (71)

### ✅ A64 OLinuXino 01

`lime-a64` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 117 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 64 s | power-cycle · up 27 s |
| kernel-switch | ✅ | 62 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 96 s | power-cycle · 2/2 boots · up 26 s |
| hw-performance | ✅ | 32 s | AES 466 · mem 2600 · disk W 11 / R 68 MB/s · 48.2 °C · 1152 MHz |
| dvfs | ✅ | 23 s | performance · 648–1008 MHz (peak 1008) |
| network-iperf | ✅ | 278 s | end0 ↑921/↓842 (1GE) · wlan0 ↑20/↓24 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-sunxi64 |
| kernel-switch | ✅ | 182 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 92 s | power-cycle · 2/2 boots · up 27 s |
| hw-performance | ✅ | 33 s | AES 469 · mem 2600 · disk W 11 / R 67 MB/s · 49.1 °C · 1152 MHz |
| dvfs | ✅ | 25 s | performance · 648–1008 MHz (peak 1008) |
| network-iperf | ✅ | 36 s | end0 ↑921/↓911 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 7.3.7-edge-sunxi64 |
| kernel-switch | ✅ | 203 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=7.3.7-edge-sunxi64 |
| reboot | ✅ | 60 s | power-cycle · up 27 s |

### ✅ Banana Pi CM4IO 01

`bananapicm4io` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 35 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 72 s | power-cycle · up 28 s |
| kernel-switch | ✅ | 26 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 93 s | power-cycle · 2/2 boots · up 26 s |
| hw-performance | ✅ | 31 s | AES 1365 · mem 6200 · disk W 9 / R 22 MB/s · 64 °C · 2016 MHz |
| dvfs | ✅ | 15 s | performance · 1000–2016 MHz (peak 2400) |
| network-iperf | ✅ | 81 s | end0 ↑938/↓941 (1GE) · wlan0 ↑41/↓32 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 3 s | 26.11.0-trunk.159 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 123 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 83 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 33 s | AES 1364 · mem 6200 · disk W 8 / R 22 MB/s · 66.9 °C · 2016 MHz |
| dvfs | ✅ | 16 s | performance · 1000–2016 MHz (peak 2400) |
| network-iperf | ✅ | 226 s | end0 ↑937/↓941 (1GE) · wlan0 ↑43/↓36 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 3 s | 26.11.0-trunk.159 · 7.3.7-edge-meson64 |
| kernel-switch | ✅ | 131 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=7.3.7-edge-meson64 |
| reboot | ✅ | 60 s | power-cycle · up 25 s |

**Power** — min 1.9 W · avg 4.9 W · peak 11.5 W · 811 samples

```mermaid
xychart-beta
    title "Power — Banana Pi CM4IO 01"
    x-axis "sample" 1 --> 811
    y-axis "W" 1.5 --> 12.0
    line [4.8, 5.3, 4.9, 3.0, 5.3, 4.4, 4.4, 3.2, 5.7, 4.8, 6.0, 5.1, 4.7, 4.9, 5.3, 5.0, 4.9, 5.5, 5.4, 4.0, 4.6, 5.1, 4.9, 7.5, 4.7, 4.6, 4.6, 4.6, 4.8, 5.1, 4.7, 4.8, 5.2, 4.8, 4.8, 5.0, 5.2, 5.4, 3.7, 3.9]
```

### ✅ Banana Pi M2 Ultra 01

`bananapim2ultra` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 132 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 42 s | warm · up 25 s |
| kernel-switch | ✅ | 64 s | branch=current · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi · kernel_before=6.18.66-current-sunxi |
| reboot | ✅ | 79 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 34 s | AES 23 · mem 2000 · disk W 1 / R 42 MB/s · 56.3 °C · 1200 MHz |
| dvfs | ✅ | 25 s | ondemand · 720–1200 MHz (peak 1200) |
| network-iperf | ✅ | 198 s | end0 ↑821/↓922 (1GE) · wlan0 ↑25/↓25 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 6.18.66-current-sunxi |
| kernel-switch | ✅ | 181 s | branch=edge · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi · kernel_before=6.18.66-current-sunxi |
| reboot | ✅ | 80 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 31 s | AES 23 · mem 2000 · disk W 15 / R 42 MB/s · 55.1 °C · 1200 MHz |
| dvfs | ✅ | 28 s | ondemand · 720–1200 MHz (peak 1200) |
| network-iperf | ✅ | 98 s | end0 ↑816/↓938 (1GE) · wlan0 ↑9/↓21 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 7.3.7-edge-sunxi |
| kernel-switch | ✅ | 174 s | branch=current · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi · kernel_before=7.3.7-edge-sunxi |
| reboot | ✅ | 42 s | warm · up 23 s |

### ✅ Banana Pi M2Pro 01

`bananapim2pro` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 54 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 140 s | power-cycle · up 102 s |
| kernel-switch | ✅ | 30 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 249 s | power-cycle · 2/2 boots · up 104 s |
| hw-performance | ✅ | 18 s | AES 980 · mem 5300 · disk W 42 / R 158 MB/s · 53.4 °C · 2100 MHz |
| dvfs | ✅ | 18 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 181 s | end0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 95 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 249 s | power-cycle · 2/2 boots · up 104 s |
| hw-performance | ✅ | 19 s | AES 981 · mem 5300 · disk W 39 / R 152 MB/s · 54 °C · 2100 MHz |
| dvfs | ✅ | 20 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 32 s | end0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-meson64 |
| kernel-switch | ✅ | 94 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=7.3.7-edge-meson64 |
| reboot | ✅ | 140 s | power-cycle · up 104 s |

**Power** — min 1.4 W · avg 2.9 W · peak 4.8 W · 1062 samples

```mermaid
xychart-beta
    title "Power — Banana Pi M2Pro 01"
    x-axis "sample" 1 --> 1062
    y-axis "W" 1.0 --> 5.0
    line [3.0, 3.5, 2.3, 3.0, 2.6, 2.7, 3.5, 2.8, 2.6, 2.6, 2.4, 3.0, 2.6, 2.6, 3.2, 2.9, 2.7, 3.1, 2.7, 2.7, 2.9, 3.5, 3.4, 3.3, 3.0, 2.6, 2.6, 2.2, 3.1, 2.6, 2.6, 3.5, 3.1, 3.5, 3.6, 3.5, 2.4, 3.0, 2.6, 2.6]
```

### ✅ Banana Pi M5 01

`bananapim5` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 84 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 169 s | warm · up 153 s |
| kernel-switch | ✅ | 45 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 319 s | warm · 2/2 boots · up 145 s |
| hw-performance | ✅ | 37 s | AES 979 · mem 5200 · disk W 10 / R 15 MB/s · 58.3 °C · 2100 MHz |
| dvfs | ✅ | 19 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 265 s | end0 ↑941/↓941 (1GE) · wlx000f13960190 ↑1/↓10 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 165 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 167 s | warm · 2/2 boots · up 86 s |
| hw-performance | ✅ | 37 s | AES 980 · mem 5200 · disk W 10 / R 15 MB/s · 60.5 °C · 2100 MHz |
| dvfs | ✅ | 21 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 61 s | end0 ↑940/↓941 (1GE) · wlx000f13960190 ↑1/↓10 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-meson64 |
| kernel-switch | ✅ | 166 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=7.3.7-edge-meson64 |
| reboot | ✅ | 131 s | warm · up 116 s |

### ✅ Banana Pi M7 01

`bananapim7` · **inplace** · image `26.11.0-trunk.146` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 33 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 52 s | power-cycle · up 15 s |
| kernel-switch | ✅ | 18 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 71 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 13 s | AES 1250 · mem 13800 · disk W 927 / R 1257 MB/s · 68.4 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ✅ | 53 s | enP2p33s0 ↑2350/↓2316 (2.5GE) · enP4p65s0 ↑2349/↓2336 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 48 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 237 s | power-cycle · 2/2 boots · up 97 s |
| hw-performance | ✅ | 13 s | AES 1244 · mem 6200 · disk W 917 / R 1581 MB/s · 73.9 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 241 s | enP2p33s0 ↑2353/↓2354 (2.5GE) · enP4p65s0 ↑1934/↓1919 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 51 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 238 s | power-cycle · 2/2 boots · up 97 s |
| hw-performance | ✅ | 13 s | AES 1243 · mem 5600 · disk W 922 / R 1644 MB/s · 75.8 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 110 s | enP2p33s0 ↑2349/↓2354 (2.5GE) · enP4p65s0 ↑1999/↓1835 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 43 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 52 s | power-cycle · up 15 s |

**Power** — min 0.6 W · avg 7.1 W · peak 14.5 W · 807 samples

```mermaid
xychart-beta
    title "Power — Banana Pi M7 01"
    x-axis "sample" 1 --> 807
    y-axis "W" 0.5 --> 15.0
    line [6.3, 6.8, 6.4, 7.0, 5.8, 7.7, 7.2, 7.0, 8.0, 6.6, 6.8, 6.7, 6.3, 6.9, 6.7, 7.1, 8.7, 6.8, 6.9, 6.9, 7.0, 7.4, 6.9, 7.2, 7.6, 9.1, 6.8, 6.9, 6.8, 5.9, 7.0, 6.9, 6.8, 8.9, 7.4, 6.9, 7.5, 7.9, 8.5, 6.8]
```

### ✅ Banana Pi R2 01

`bananapir2` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 100 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 72 s | power-cycle · up 37 s |
| kernel-switch | ✅ | 55 s | branch=current · family=mt7623 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-mt7623 · kernel_before=6.18.66-current-mt7623 |
| reboot | ✅ | 108 s | power-cycle · 2/2 boots · up 36 s |
| hw-performance | ✅ | 34 s | AES 25 · mem 1600 · disk W 1 / R 22 MB/s · 55.1 °C · 1300 MHz |
| dvfs | ✅ | 28 s | ondemand · 98–1300 MHz (peak 1300) |
| network-iperf | ✅ | 172 s | lan2 ↑938/↓923 Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 6.18.66-current-mt7623 |
| kernel-switch | ✅ | 132 s | branch=edge · family=mt7623 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.2.15-edge-mt7623 · kernel_before=6.18.66-current-mt7623 |
| reboot | ✅ | 107 s | power-cycle · 2/2 boots · up 35 s |
| hw-performance | ✅ | 35 s | AES 25 · mem 1600 · disk W 20 / R 22 MB/s · 55.9 °C · 1300 MHz |
| dvfs | ✅ | 30 s | ondemand · 98–1300 MHz (peak 1300) |
| network-iperf | ✅ | 37 s | lan2 ↑915/↓924 Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 7.2.15-edge-mt7623 |
| kernel-switch | ✅ | 131 s | branch=current · family=mt7623 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-mt7623 · kernel_before=7.2.15-edge-mt7623 |
| reboot | ✅ | 71 s | power-cycle · up 34 s |

**Power** — min 2.5 W · avg 5.2 W · peak 6.5 W · 885 samples

```mermaid
xychart-beta
    title "Power — Banana Pi R2 01"
    x-axis "sample" 1 --> 885
    y-axis "W" 2.0 --> 7.0
    line [5.1, 5.4, 5.4, 5.5, 5.1, 4.3, 5.5, 5.3, 4.5, 5.5, 4.1, 5.3, 5.3, 5.4, 5.3, 4.9, 4.8, 4.9, 5.3, 4.8, 5.4, 5.5, 5.5, 5.2, 5.3, 4.8, 5.1, 4.7, 5.0, 5.5, 5.6, 5.2, 5.5, 5.2, 5.5, 5.4, 5.4, 5.3, 4.7, 4.9]
```

### ✅ Banana Pi R3 Mini 01

`bananapir3mini` · **inplace** · image `26.11.0-trunk.146` · 7 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 64 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 66 s | power-cycle · up 33 s |
| kernel-switch | ✅ | 33 s | branch=current · family=filogic · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-filogic · kernel_before=6.18.66-current-filogic |
| reboot | ✅ | 107 s | power-cycle · 2/2 boots · up 34 s |
| hw-performance | ✅ | 15 s | AES 933 · mem 3100 · disk W 647 / R 670 MB/s · 62.8 °C · None MHz |
| dvfs | ➖ | 2 s | no cpufreq |
| network-iperf | ✅ | 315 s | eth0 ↑2353/↓2350 (2.5GE) · eth1 ↑2353/↓2218 (2.5GE) · wlan0 ↑47/↓45 (Wi-Fi 6) · wlan1 ↑392/↓139 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-filogic |

**Power** — min 0.9 W · avg 8.7 W · peak 13.3 W · 366 samples

```mermaid
xychart-beta
    title "Power — Banana Pi R3 Mini 01"
    x-axis "sample" 1 --> 366
    y-axis "W" 0.5 --> 13.5
    line [8.9, 9.4, 9.2, 9.2, 9.5, 9.1, 7.6, 5.2, 8.1, 9.9, 9.3, 8.3, 5.4, 8.2, 8.4, 3.9, 7.4, 9.6, 9.6, 9.0, 8.8, 8.9, 9.0, 9.0, 9.3, 9.2, 8.8, 9.0, 8.9, 9.1, 9.9, 9.8, 8.9, 9.1, 9.1, 9.1, 9.1, 9.0, 11.5, 9.4]
```

### ✅ Banana Pi R4 01

`bananapir4` · **inplace** · image `26.11.0-trunk.108` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 159 s | nightly · 26.11.0-trunk.108 → 26.11.0-trunk.110 |
| reboot | ✅ | 62 s | power-cycle · up 34 s |
| kernel-switch | ✅ | 32 s | branch=current · family=filogic · installed=26.11.0-trunk.110 · boot_image=/boot/vmlinuz-6.12.108-current-filogic · kernel_before=6.12.108-current-filogic |
| reboot | ✅ | 84 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 26 s | AES 1024 · mem 6100 · disk W 20 / R 22 MB/s · 40.6 °C · 1800 MHz |
| dvfs | ✅ | 16 s | schedutil · 800–1800 MHz (peak 1800) |
| network-iperf | ✅ | 75 s | eth2 ↑7538/↓5285 (10GE) · lan2 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.110 · 6.12.108-current-filogic |

### ✅ Banana Pi R4 02

`bananapir4` · **inplace** · image `26.11.0-trunk.146` · 7 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 57 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 36 s | warm · up 20 s |
| kernel-switch | ✅ | 32 s | branch=current · family=filogic · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-filogic · kernel_before=6.18.66-current-filogic |
| reboot | ✅ | 67 s | warm · 2/2 boots · up 20 s |
| hw-performance | ✅ | 27 s | AES 853 · mem 3600 · disk W 22 / R 23 MB/s · 44 °C · 1800 MHz |
| dvfs | ❌ | 18 s | userspace · 800–1800 MHz (peak 1500) |
| network-iperf | ✅ | 167 s | lan2 ↑941/↓941 · eth2 ↑?/↓? Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-filogic |

### ✅ BananaPi BPI-M4-Zero 01

`bananapim4zero` · **inplace** · image `26.11.0-trunk.146` · 4 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | — | — |
| reboot | ⏭️ | — | reboot |
| hw-performance | ✅ | 38 s | AES 660 · mem 3600 · disk W 13 / R 22 MB/s · 54.1 °C · 1416 MHz |
| dvfs | ✅ | 20 s | ondemand · 480–1416 MHz (peak 1416) |
| network-iperf | ✅ | 35 s | wlan0 ↑16/↓70 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.65-current-sunxi64 |

### ✅ BananaPi M4 01

`bananapim4` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 95 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 60 s | power-cycle · up 27 s |
| kernel-switch | ✅ | 53 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-realtek-rtd129x · kernel_before=6.18.66-current-realtek-rtd129x |
| reboot | ✅ | 109 s | power-cycle · 2/2 boots · up 26 s |
| hw-performance | ✅ | 27 s | AES 564 · mem 2900 · disk W 35 / R 39 MB/s · 67.5 °C · 1300 MHz |
| dvfs | ✅ | 24 s | schedutil · 300–1300 MHz (peak 1300) |
| network-iperf | ✅ | 190 s | eth0 ↑87/↓87 (10/100ME) · wlan0 ↑10/↓58 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 6.18.66-current-realtek-rtd129x |
| kernel-switch | ✅ | 319 s | branch=edge · family=realtek-rtd129x · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-realtek-rtd129x · kernel_before=6.18.66-current-realtek-rtd129x |
| reboot | ✅ | 103 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 27 s | AES 596 · mem 2900 · disk W 33 / R 36 MB/s · 70 °C · 1300 MHz |
| dvfs | ✅ | 27 s | schedutil · 300–1300 MHz (peak 1300) |
| network-iperf | ✅ | 67 s | eth0 ↑92/↓86 (10/100ME) · wlan0 ↑57/↓76 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-realtek-rtd129x |
| kernel-switch | ✅ | 311 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-realtek-rtd129x · kernel_before=7.3.7-edge-realtek-rtd129x |
| reboot | ✅ | 58 s | power-cycle · up 25 s |

**Power** — min 1.5 W · avg 4.1 W · peak 5.8 W · 1183 samples

```mermaid
xychart-beta
    title "Power — BananaPi M4 01"
    x-axis "sample" 1 --> 1183
    y-axis "W" 1.0 --> 6.0
    line [3.9, 4.3, 4.2, 2.8, 4.6, 4.3, 2.7, 3.7, 4.0, 4.2, 3.8, 3.7, 3.9, 3.6, 3.9, 4.2, 4.4, 4.2, 4.6, 5.2, 5.0, 4.2, 4.3, 4.3, 3.0, 4.0, 3.9, 4.3, 4.1, 4.0, 4.2, 4.4, 4.3, 4.6, 5.5, 4.5, 4.3, 4.4, 4.2, 3.5]
```

### ✅ BananaPi W2 01

`bananapiw2` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 74 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 58 s | power-cycle · up 21 s |
| kernel-switch | ✅ | 38 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-realtek-rtd129x · kernel_before=6.18.66-current-realtek-rtd129x |
| reboot | ✅ | 87 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 22 s | AES 651 · mem 3600 · disk W 37 / R 114 MB/s · 66 °C · 1400 MHz |
| dvfs | ✅ | 20 s | schedutil · 300–1400 MHz (peak 1400) |
| network-iperf | ✅ | 57 s | eth0 ↑941/↓941 (1GE) · eth1 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-realtek-rtd129x |
| kernel-switch | ✅ | 99 s | branch=edge · family=realtek-rtd129x · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-realtek-rtd129x · kernel_before=6.18.66-current-realtek-rtd129x |
| reboot | ✅ | 83 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 22 s | AES 651 · mem 3600 · disk W 37 / R 114 MB/s · 67.1 °C · 1400 MHz |
| dvfs | ✅ | 23 s | schedutil · 300–1400 MHz (peak 1400) |
| network-iperf | ✅ | 206 s | eth0 ↑941/↓941 (1GE) · eth1 ↑940/↓942 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-realtek-rtd129x |
| kernel-switch | ✅ | 96 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-realtek-rtd129x · kernel_before=7.3.7-edge-realtek-rtd129x |
| reboot | ✅ | 54 s | power-cycle · up 16 s |

**Power** — min 1.2 W · avg 3.6 W · peak 5.7 W · 750 samples

```mermaid
xychart-beta
    title "Power — BananaPi W2 01"
    x-axis "sample" 1 --> 750
    y-axis "W" 1.0 --> 6.0
    line [3.1, 3.9, 3.9, 4.0, 3.5, 3.2, 3.9, 3.8, 2.6, 3.8, 3.2, 4.0, 4.3, 3.5, 3.6, 3.8, 4.5, 3.8, 4.0, 3.9, 3.1, 3.3, 3.6, 3.9, 4.1, 3.5, 3.2, 3.4, 3.3, 3.2, 3.1, 3.2, 3.3, 3.6, 3.9, 3.9, 4.0, 4.1, 3.5, 3.1]
```

### ✅ Cubieboard 1 01

`cubieboard` · **inplace** · image `26.11.0-trunk.141` · 15 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 49 s | — |
| reboot | ✅ | 85 s | power-cycle · up 48 s |
| kernel-switch | ✅ | 156 s | branch=current · family=sunxi · installed=26.11.0-trunk.140 · boot_image=/boot/vmlinuz-6.18.64-current-sunxi · kernel_before=6.18.64-current-sunxi |
| reboot | ✅ | 156 s | power-cycle · 2/2 boots · up 48 s |
| hw-performance | ✅ | 65 s | AES 16 · mem 600 · disk W 10 / R 22 MB/s · 42.2 °C · 1008 MHz |
| dvfs | ✅ | 42 s | ondemand · 624–1008 MHz (peak 1008) |
| network-iperf | ✅ | 86 s | end0 ↑91/↓94 (10/100ME) Mbps |
| store-versions | ✅ | 8 s | 26.11.0-trunk.141 · 6.18.64-current-sunxi |
| kernel-switch | ✅ | 776 s | branch=edge · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi · kernel_before=6.18.64-current-sunxi |
| reboot | ✅ | 159 s | power-cycle · 2/2 boots · up 50 s |
| hw-performance | ✅ | 65 s | AES 16 · mem 601 · disk W 9 / R 22 MB/s · 42.4 °C · 1008 MHz |
| dvfs | ✅ | 43 s | ondemand · 624–1008 MHz (peak 1008) |
| network-iperf | ✅ | 89 s | end0 ↑91/↓56 (10/100ME) Mbps |
| store-versions | ✅ | 9 s | 26.11.0-trunk.141 · 7.3.7-edge-sunxi |
| kernel-switch | ✅ | 1724 s | branch=current · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi · kernel_before=7.3.7-edge-sunxi |
| reboot | ✅ | 97 s | power-cycle · up 48 s |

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

`cubietruck` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 151 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 61 s | warm · up 40 s |
| kernel-switch | ✅ | 82 s | branch=current · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi · kernel_before=6.18.66-current-sunxi |
| reboot | ✅ | 113 s | warm · 2/2 boots · up 40 s |
| hw-performance | ✅ | 44 s | AES 19 · mem 1700 · disk W 15 / R 22 MB/s · 51.6 °C · 960 MHz |
| dvfs | ✅ | 35 s | ondemand · 528–960 MHz (peak 960) |
| network-iperf | ✅ | 363 s | end0 ↑779/↓762 (1GE) · wlan0 ↑21/↓17 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 8 s | 26.11.0-trunk.159 · 6.18.66-current-sunxi |
| kernel-switch | ✅ | 220 s | branch=edge · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi · kernel_before=6.18.66-current-sunxi |
| reboot | ✅ | 116 s | warm · 2/2 boots · up 41 s |
| hw-performance | ✅ | 46 s | AES 18 · mem 1700 · disk W 14 / R 22 MB/s · 52.2 °C · 960 MHz |
| dvfs | ✅ | 37 s | ondemand · 528–960 MHz (peak 960) |
| network-iperf | ✅ | 85 s | end0 ↑747/↓941 (1GE) · wlan0 ↑16/↓15 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.159 · 7.3.7-edge-sunxi |
| kernel-switch | ✅ | 212 s | branch=current · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi · kernel_before=7.3.7-edge-sunxi |
| reboot | ✅ | 60 s | warm · up 38 s |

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

`radxa-dragon-q6a` · **inplace** · image `26.11.0-trunk.122` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 29 s | nightly · 26.11.0-trunk.122 → 26.11.0-trunk.122 |
| reboot | ✅ | 141 s | power-cycle · up 106 s |
| kernel-switch | ✅ | 18 s | branch=vendor · family=qcs6490 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.0.11-vendor-qcs6490 · kernel_before=7.0.11-vendor-qcs6490 |
| reboot | ✅ | 251 s | power-cycle · 2/2 boots · up 107 s |
| hw-performance | ✅ | 14 s | AES 1525 · mem 18800 · disk W 232 / R 1086 MB/s · 77.7 °C · 1958 MHz |
| dvfs | ✅ | 14 s | ondemand · 300–1958 MHz (peak 2707) |
| network-iperf | ✅ | 393 s | enp1s0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.122 · 7.0.11-vendor-qcs6490 |
| kernel-switch | ✅ | 83 s | branch=edge · family=qcs6490 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.1-edge-qcs6490 · kernel_before=7.0.11-vendor-qcs6490 |
| reboot | ✅ | 250 s | power-cycle · 2/2 boots · up 106 s |
| hw-performance | ✅ | 13 s | AES 1496 · mem 15600 · disk W 226 / R 1050 MB/s · 78.5 °C · 1958 MHz |
| dvfs | ✅ | 16 s | ondemand · 300–1958 MHz (peak 2707) |
| network-iperf | ✅ | 29 s | enp1s0 ↑940/↓804 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.122 · 7.3.1-edge-qcs6490 |
| kernel-switch | ✅ | 205 s | branch=vendor · family=qcs6490 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.0.11-vendor-qcs6490 · kernel_before=7.3.1-edge-qcs6490 |
| reboot | ✅ | 141 s | power-cycle · up 106 s |

**Power** — min 1.1 W · avg 2.2 W · peak 8.1 W · 1278 samples

```mermaid
xychart-beta
    title "Power — Dragon Q6A 01"
    x-axis "sample" 1 --> 1278
    y-axis "W" 1.0 --> 8.5
    line [2.6, 2.0, 2.1, 1.8, 2.1, 2.4, 1.9, 1.8, 2.2, 1.8, 1.8, 3.2, 2.0, 1.9, 1.9, 1.8, 2.0, 1.8, 1.8, 1.9, 1.8, 2.1, 3.6, 2.6, 2.1, 1.8, 1.9, 2.1, 1.9, 2.0, 3.1, 2.3, 1.9, 1.8, 2.0, 3.9, 2.9, 2.4, 1.8, 1.8]
```

### ✅ Espressobin 01

`espressobin` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 136 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 76 s | power-cycle · up 41 s |
| kernel-switch | ✅ | 71 s | branch=current · family=mvebu64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-mvebu64 · kernel_before=6.18.66-current-mvebu64 |
| reboot | ✅ | 132 s | power-cycle · 2/2 boots · up 42 s |
| hw-performance | ✅ | 33 s | AES 371 · mem 2000 · disk W 13 / R 129 MB/s · None °C · 800 MHz |
| dvfs | ✅ | 31 s | ondemand · 200–800 MHz (peak 800) |
| network-iperf | ✅ | 109 s | lan0 ↑935/↓741 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 6.18.66-current-mvebu64 |
| kernel-switch | ✅ | 369 s | branch=edge · family=mvebu64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-mvebu64 · kernel_before=6.18.66-current-mvebu64 |
| reboot | ✅ | 127 s | power-cycle · 2/2 boots · up 42 s |
| hw-performance | ✅ | 36 s | AES 370 · mem 2000 · disk W 20 / R 128 MB/s · None °C · 800 MHz |
| dvfs | ✅ | 33 s | ondemand · 200–800 MHz (peak 800) |
| network-iperf | ✅ | 37 s | lan0 ↑936/↓801 (1GE) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.159 · 7.3.7-edge-mvebu64 |
| kernel-switch | ✅ | 346 s | branch=current · family=mvebu64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-mvebu64 · kernel_before=7.3.7-edge-mvebu64 |
| reboot | ✅ | 73 s | power-cycle · up 42 s |

### ✅ Helios4 01

`helios4` · **inplace** · image `26.11.0-trunk.146` · 14 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 61 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 118 s | warm · up 102 s |
| kernel-switch | ✅ | 35 s | branch=current · family=mvebu · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-mvebu · kernel_before=6.18.66-current-mvebu |
| reboot | ✅ | 231 s | warm · 2/2 boots · up 102 s |
| hw-performance | ✅ | 27 s | AES 43 · mem 3700 · disk W 20 / R 23 MB/s · 63.7 °C · None MHz |
| dvfs | ➖ | 2 s | no cpufreq |
| network-iperf | ✅ | 166 s | end1 ↑940/↓942 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-mvebu |
| kernel-switch | ✅ | 91 s | branch=edge · family=mvebu · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-mvebu · kernel_before=6.18.66-current-mvebu |
| reboot | ✅ | 229 s | warm · 2/2 boots · up 101 s |
| hw-performance | ✅ | 26 s | AES 43 · mem 3800 · disk W 21 / R 23 MB/s · 64.2 °C · None MHz |
| dvfs | ➖ | 2 s | no cpufreq |
| network-iperf | ✅ | 30 s | end1 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-mvebu |
| kernel-switch | ✅ | 93 s | branch=current · family=mvebu · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-mvebu · kernel_before=7.3.7-edge-mvebu |
| reboot | ✅ | 117 s | warm · up 102 s |

### ✅ K3 Pico-ITX 01

`k3picoitx` · **inplace** · image `26.11.0-trunk.146` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 37 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 51 s | power-cycle · up 24 s |
| kernel-switch | ✅ | 19 s | branch=legacy · family=spacemit-k3 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.3-legacy-spacemit-k3 · kernel_before=6.18.3-legacy-spacemit-k3 |
| reboot | ✅ | 84 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 13 s | AES 778 · mem 4100 · disk W 1324 / R 1444 MB/s · 46 °C · 2150 MHz |
| dvfs | ✅ | 15 s | performance · 614–2150 MHz (peak 2150) |
| network-iperf | ✅ | 388 s | eth0 ↑941/↓941 (1GE) · eth1 ↑8250/↓4811 (10GE) · wlan0 ↑47/↓70 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 3 s | 26.11.0-trunk.159 · 6.18.3-legacy-spacemit-k3 |

### ✅ MUSE Book 01

`musebook` · **inplace** · image `26.11.0-trunk` · 5 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 52 s | — |
| reboot | ✅ | 38 s | warm · up 20 s |
| hw-performance | ✅ | 30 s | AES 29 · mem 5800 · disk W 25 / R 77 MB/s · 51 °C · 1800 MHz |
| dvfs | ✅ | 27 s | performance · 614–1800 MHz (peak 1800) |
| network-iperf | ✅ | 64 s | eth0 ↑94/↓94 (10/100ME) · wlan0 ↑31/↓363 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk · 6.18.58-current-spacemit |

### ✅ MusePi Pro 01

`musepipro` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 167 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 63 s | power-cycle · up 25 s |
| kernel-switch | ✅ | 46 s | branch=current · family=spacemit · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-spacemit · kernel_before=6.18.66-current-spacemit |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 20 s | AES 41 · mem 3400 · disk W 60 / R 81 MB/s · 66 °C · 1800 MHz |
| dvfs | ✅ | 19 s | performance · 614–1800 MHz (peak 1800) |
| network-iperf | ✅ | 177 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑69/↓111 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-spacemit |
| kernel-switch | ✅ | 328 s | branch=edge · family=spacemit · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.4.0-rc5-edge-spacemit · kernel_before=6.18.66-current-spacemit |
| reboot | ✅ | 251 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 20 s | AES 36 · mem 5800 · disk W 62 / R 83 MB/s · 56 °C · 1600 MHz |
| dvfs | ✅ | 21 s | performance · 614–1600 MHz (peak 1600) |
| network-iperf | ✅ | 88 s | eth0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.4.0-rc5-edge-spacemit |
| kernel-switch | ✅ | 335 s | branch=current · family=spacemit · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-spacemit · kernel_before=7.4.0-rc5-edge-spacemit |
| reboot | ✅ | 58 s | power-cycle · up 24 s |

**Power** — min 0.7 W · avg 4.1 W · peak 9.1 W · 1326 samples

```mermaid
xychart-beta
    title "Power — MusePi Pro 01"
    x-axis "sample" 1 --> 1326
    y-axis "W" 0.5 --> 9.5
    line [4.6, 4.8, 4.8, 4.8, 4.1, 4.6, 4.2, 3.7, 5.2, 5.7, 4.2, 4.3, 4.6, 4.8, 5.1, 4.9, 4.8, 7.2, 5.5, 5.3, 5.0, 4.6, 3.2, 2.7, 2.7, 3.0, 2.6, 3.2, 3.1, 2.7, 3.2, 3.1, 3.0, 3.2, 4.0, 3.4, 3.5, 3.1, 3.0, 3.1]
```

### ✅ NanoPC T6 Plus 01

`friendlyelec-rk3588` · **inplace** · image `26.11.0-trunk.146` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 33 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 49 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 19 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 14 s | AES 1326 · mem 16100 · disk W 168 / R 270 MB/s · 43.5 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 1800–1800 MHz (peak 2400) |
| network-iperf | ✅ | 79 s | lan1 ↑2323/↓2353 (2.5GE) · lan2 ↑2348/↓2353 (2.5GE) · wlP3p49s0 ↑369/↓256 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 51 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 250 s | power-cycle · 2/2 boots · up 104 s |
| hw-performance | ✅ | 14 s | AES 1341 · mem 8500 · disk W 177 / R 269 MB/s · 45.3 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 55 s | lan1 ↑2353/↓2351 (2.5GE) · lan2 ↑2349/↓2345 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 43 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 240 s | power-cycle · 2/2 boots · up 103 s |
| hw-performance | ✅ | 14 s | AES 1341 · mem 5900 · disk W 175 / R 291 MB/s · 46.2 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 54 s | lan1 ↑2351/↓2354 (2.5GE) · lan2 ↑2351/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 40 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 50 s | power-cycle · up 23 s |

**Power** — min 2.1 W · avg 5.4 W · peak 11.1 W · 680 samples

```mermaid
xychart-beta
    title "Power — NanoPC T6 Plus 01"
    x-axis "sample" 1 --> 680
    y-axis "W" 2.0 --> 11.5
    line [4.6, 5.0, 4.4, 5.2, 4.6, 4.5, 6.0, 4.9, 5.2, 5.6, 5.3, 5.0, 4.6, 5.2, 5.2, 5.2, 4.3, 5.4, 5.2, 5.2, 6.5, 6.7, 6.1, 6.0, 6.7, 4.6, 5.3, 5.1, 5.1, 4.8, 5.0, 5.2, 5.2, 5.3, 7.3, 5.8, 6.1, 6.1, 6.0, 4.6]
```

### ✅ NanoPi Fire3 01

`nanopifire3` · **inplace** · image `26.11.0-trunk.146` · 7 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 130 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 83 s | power-cycle · up 44 s |
| kernel-switch | ✅ | 71 s | branch=edge · family=s5p6818 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-s5p6818 · kernel_before=7.3.7-edge-s5p6818 |
| reboot | ✅ | 122 s | power-cycle · 2/2 boots · up 40 s |
| hw-performance | ✅ | 33 s | AES 369 · mem 2000 · disk W 20 / R 20 MB/s · 72 °C · None MHz |
| dvfs | ➖ | 3 s | no cpufreq |
| network-iperf | ✅ | 65 s | eth0 ↑94/↓94 (10/100ME) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-s5p6818 |

**Power** — min 2.1 W · avg 3.0 W · peak 4.0 W · 413 samples

```mermaid
xychart-beta
    title "Power — NanoPi Fire3 01"
    x-axis "sample" 1 --> 413
    y-axis "W" 2.0 --> 4.5
    line [2.6, 2.9, 3.0, 3.1, 3.0, 3.0, 3.0, 3.1, 3.1, 2.9, 3.0, 3.0, 2.8, 2.6, 2.8, 3.1, 3.4, 3.4, 3.2, 3.3, 3.0, 3.0, 3.0, 2.9, 2.8, 3.4, 3.8, 3.2, 2.5, 2.8, 3.2, 3.7, 3.2, 3.1, 2.9, 3.0, 2.7, 2.8, 2.9, 2.8]
```

### ✅ NanoPi K2 01

`nanopik2-s905` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 72 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 40 s | warm · up 24 s |
| kernel-switch | ✅ | 40 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 67 s | warm · 2/2 boots · up 18 s |
| hw-performance | ✅ | 31 s | AES 51 · mem 3800 · disk W 10 / R 41 MB/s · 65 °C · 2016 MHz |
| dvfs | ✅ | 20 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 491 s | end0 ↑936/↓941 (1GE) · wlan0 ↑13/↓21 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 155 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 65 s | warm · 2/2 boots · up 19 s |
| hw-performance | ✅ | 32 s | AES 51 · mem 3800 · disk W 9 / R 41 MB/s · 65 °C · 2016 MHz |
| dvfs | ✅ | 22 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 62 s | end0 ↑937/↓941 (1GE) · wlan0 ↑14/↓20 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-meson64 |
| kernel-switch | ✅ | 168 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=7.3.7-edge-meson64 |
| reboot | ✅ | 36 s | warm · up 18 s |

### ✅ NanoPi M4 03

`nanopim4` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 47 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 53 s | power-cycle · up 17 s |
| kernel-switch | ✅ | 35 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 75 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 30 s | AES 1022 · mem 6500 · disk W 11 / R 62 MB/s · 38.8 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 89 s | end0 ↑940/↓941 (1GE) · wlan0 ↑12/↓37 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 122 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 76 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 29 s | AES 1018 · mem 6600 · disk W 19 / R 60 MB/s · 40 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 244 s | end0 ↑941/↓941 (1GE) · wlan0 ↑14/↓44 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 139 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 49 s | power-cycle · up 16 s |

**Power** — min 1.8 W · avg 4.3 W · peak 8.7 W · 825 samples

```mermaid
xychart-beta
    title "Power — NanoPi M4 03"
    x-axis "sample" 1 --> 825
    y-axis "W" 1.5 --> 9.0
    line [4.1, 5.1, 4.3, 3.6, 5.3, 4.0, 4.0, 3.6, 5.4, 5.2, 4.3, 3.8, 4.5, 4.3, 4.4, 4.0, 4.2, 5.0, 4.6, 3.9, 3.9, 5.1, 5.2, 4.3, 3.8, 4.0, 3.8, 4.0, 4.0, 4.4, 3.7, 3.9, 3.9, 4.9, 5.3, 4.1, 4.8, 4.9, 4.1, 3.6]
```

### ✅ NanoPi M4V2 01

`nanopim4v2` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 46 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 51 s | power-cycle · up 18 s |
| kernel-switch | ✅ | 27 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 77 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 18 s | AES 1020 · mem 6500 · disk W 95 / R 155 MB/s · 47.5 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 379 s | end0 ↑939/↓941 (1GE) · wlan0 ↑148/↓93 (Wi-Fi 5) · wlx803f5d16af63 ↑94/↓184 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 74 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 77 s | power-cycle · 2/2 boots · up 18 s |
| hw-performance | ✅ | 18 s | AES 1020 · mem 6600 · disk W 101 / R 155 MB/s · 49.4 °C · 1416 MHz |
| dvfs | ✅ | 22 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 95 s | end0 ↑941/↓941 (1GE) · wlan0 ↑134/↓124 (Wi-Fi 5) · wlx803f5d16af63 ↑4/↓29 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 73 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 49 s | power-cycle · up 17 s |

**Power** — min 1.7 W · avg 6.1 W · peak 11.7 W · 819 samples

```mermaid
xychart-beta
    title "Power — NanoPi M4V2 01"
    x-axis "sample" 1 --> 819
    y-axis "W" 1.5 --> 12.0
    line [5.5, 7.3, 6.5, 4.5, 7.2, 5.5, 6.1, 5.1, 7.3, 7.2, 5.9, 5.6, 5.5, 5.2, 5.4, 5.7, 5.4, 5.4, 5.8, 5.5, 5.2, 5.5, 5.9, 5.7, 6.8, 7.2, 7.6, 5.7, 5.6, 5.0, 7.0, 7.4, 6.3, 6.7, 6.1, 6.2, 7.0, 7.3, 6.1, 4.8]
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

`friendlyelec-rk3588` · **inplace** · image `26.11.0-trunk.146` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 46 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 135 s | power-cycle · up 104 s |
| kernel-switch | ✅ | 20 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 250 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 17 s | AES 1305 · mem 14500 · disk W 50 / R 77 MB/s · 53.6 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2304) |
| network-iperf | ✅ | 232 s | eth0 ↑941/↓941 (1GE) · wlP3p49s0 ↑399/↓417 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 112 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 248 s | power-cycle · 2/2 boots · up 108 s |
| hw-performance | ✅ | 18 s | AES 1241 · mem 7800 · disk W 45 / R 57 MB/s · 59.2 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 54 s | eth0 ↑941/↓941 (1GE) · wlP3p49s0 ↑522/↓257 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 71 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 251 s | power-cycle · 2/2 boots · up 106 s |
| hw-performance | ✅ | 18 s | AES 1174 · mem 5100 · disk W 48 / R 57 MB/s · 61 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 52 s | eth0 ↑940/↓941 (1GE) · wlP3p49s0 ↑604/↓254 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 70 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 140 s | power-cycle · up 104 s |

**Power** — min 0.6 W · avg 3.9 W · peak 11.9 W · 1411 samples

```mermaid
xychart-beta
    title "Power — Nanopi M6 V2 01"
    x-axis "sample" 1 --> 1411
    y-axis "W" 0.5 --> 12.0
    line [3.6, 4.1, 3.2, 3.0, 3.8, 3.4, 3.2, 3.0, 3.3, 3.0, 4.7, 3.1, 3.4, 3.6, 3.9, 3.1, 4.8, 4.0, 3.6, 3.8, 4.0, 3.8, 3.8, 3.8, 5.5, 5.3, 4.8, 5.1, 3.5, 3.9, 3.5, 3.9, 4.1, 4.5, 5.3, 5.1, 4.8, 3.7, 3.5, 3.3]
```

### ✅ NanoPi Neo 3 01

`nanopineo3` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 101 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 66 s | power-cycle · up 29 s |
| kernel-switch | ✅ | 57 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 101 s | power-cycle · 2/2 boots · up 28 s |
| hw-performance | ✅ | 26 s | AES 599 · mem 2400 · disk W 53 / R 62 MB/s · 80.8 °C · 1296 MHz |
| dvfs | ✅ | 28 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 74 s | end0 ↑915/↓938 (1GE) · wlx7cdd905518f9 ↑22/↓12 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 172 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 101 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 27 s | AES 576 · mem 2300 · disk W 1 / R 60 MB/s · 84.2 °C · 1296 MHz |
| dvfs | ✅ | 30 s | ondemand · 408–1200 MHz (peak 1296) |
| network-iperf | ✅ | 206 s | end0 ↑920/↓939 (1GE) · wlx7cdd905518f9 ↑25/↓17 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 172 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 61 s | power-cycle · up 27 s |

**Power** — min 1.6 W · avg 4.5 W · peak 5.7 W · 969 samples

```mermaid
xychart-beta
    title "Power — NanoPi Neo 3 01"
    x-axis "sample" 1 --> 969
    y-axis "W" 1.5 --> 6.0
    line [4.2, 4.6, 4.8, 4.5, 4.0, 5.0, 4.7, 4.3, 4.6, 4.2, 5.2, 4.9, 4.7, 4.8, 4.2, 4.8, 5.0, 4.8, 4.8, 4.8, 4.4, 4.4, 3.8, 4.6, 4.6, 4.6, 4.1, 4.0, 4.6, 3.9, 4.0, 4.8, 4.6, 5.0, 5.0, 4.7, 4.7, 4.8, 4.3, 4.4]
```

### ✅ NanoPi R3S LTS 01

`nanopi-r3s-lts` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 62 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 49 s | power-cycle · up 14 s |
| kernel-switch | ✅ | 33 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 73 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 17 s | AES 906 · mem 5000 · disk W 147 / R 167 MB/s · 48.9 °C · 1800 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1800 MHz (peak 1800) |
| network-iperf | ✅ | 203 s | lan ↑941/↓941 (1GE) · wan ↑941/↓942 (1GE) · wlx0087422045f0 ↑5/↓12 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 91 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 71 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 17 s | AES 908 · mem 5000 · disk W 152 / R 166 MB/s · 50 °C · 1800 MHz |
| dvfs | ✅ | 23 s | ondemand · 408–1800 MHz (peak 1800) |
| network-iperf | ✅ | 122 s | lan ↑941/↓942 (1GE) · wan ↑941/↓941 (1GE) · wlx0087422045f0 ↑20/↓20 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 91 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 49 s | power-cycle · up 16 s |

### ✅ NanoPi R6S 01

`nanopi-r6s` · **inplace** · image `26.11.0-trunk.83` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 33 s | nightly · 26.11.0-trunk.83 → 26.11.0-trunk.83 |
| reboot | ✅ | 42 s | power-cycle · up 16 s |
| kernel-switch | ✅ | 18 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 62 s | power-cycle · 2/2 boots · up 15 s |
| hw-performance | ✅ | 14 s | AES 1275 · mem 13800 · disk W 212 / R 274 MB/s · 41.6 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ✅ | 51 s | lan2 ↑941/↓942 (1GE) · wan ↑2345/↓2317 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.83 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 48 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 71 s | power-cycle · 2/2 boots · up 18 s |
| hw-performance | ✅ | 14 s | AES 1273 · mem 7300 · disk W 146 / R 155 MB/s · 42.5 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 53 s | lan2 ↑941/↓941 (1GE) · wan ↑2352/↓2304 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.83 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 42 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 59 s | power-cycle · 2/2 boots · up 13 s |
| hw-performance | ✅ | 14 s | AES 1273 · mem 8100 · disk W 150 / R 164 MB/s · 43.5 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 133 s | lan2 ↑941/↓941 (1GE) · wan ↑2351/↓2241 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.83 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 39 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 41 s | power-cycle · up 16 s |

**Power** — min 2.5 W · avg 4.0 W · peak 10.5 W · 602 samples

```mermaid
xychart-beta
    title "Power — NanoPi R6S 01"
    x-axis "sample" 1 --> 602
    y-axis "W" 2.0 --> 11.0
    line [2.9, 4.3, 3.9, 3.1, 3.9, 3.2, 3.3, 3.5, 3.8, 4.8, 3.4, 3.9, 3.6, 5.3, 4.3, 3.2, 4.6, 3.4, 4.3, 6.1, 3.8, 4.2, 4.2, 5.0, 4.4, 3.3, 3.8, 4.5, 5.4, 3.5, 3.5, 3.5, 3.4, 3.2, 3.6, 4.5, 3.8, 6.1, 4.2, 3.4]
```

### ✅ NanoPi R76S 01

`nanopi-r76s` · **inplace** · image `26.11.0-trunk.159` · 15 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 11 s | — |
| reboot | ✅ | 67 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 24 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 104 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 16 s | AES 1271 · mem 7700 · disk W 211 / R 301 MB/s · 47.2 °C · 2016 MHz |
| dvfs | ✅ | 19 s | ondemand · 2016–2016 MHz (peak 2208) |
| network-iperf | ✅ | 567 s | end0 ↑2351/↓2351 (2.5GE) · end1 ↑2345/↓2338 (2.5GE) · wlan0 ↑10/↓8 (Wi-Fi 5) · wlxe0e1a933de37 ↑180/↓206 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 84 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 95 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 16 s | AES 1299 · mem 8700 · disk W 214 / R 290 MB/s · 47.2 °C · 2016 MHz |
| dvfs | ✅ | 20 s | ondemand · 408–2016 MHz (peak 2208) |
| network-iperf | ✅ | 174 s | end0 ↑2347/↓2353 (2.5GE) · end1 ↑2353/↓2285 (2.5GE) · wlan0 ↑74/↓178 (Wi-Fi 5) · wlxe0e1a933de37 ↑26/↓8 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 64 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 57 s | power-cycle · up 22 s |

**Power** — min 0.6 W · avg 4.3 W · peak 8.7 W · 788 samples

```mermaid
xychart-beta
    title "Power — NanoPi R76S 01"
    x-axis "sample" 1 --> 788
    y-axis "W" 0.5 --> 9.0
    line [4.2, 3.8, 4.9, 3.4, 3.4, 4.7, 5.5, 4.1, 4.1, 4.9, 4.5, 4.0, 4.1, 4.2, 4.0, 4.0, 4.2, 4.3, 4.0, 4.2, 4.1, 4.2, 4.1, 4.6, 5.0, 5.2, 5.0, 4.2, 3.6, 3.3, 5.5, 4.6, 4.1, 5.0, 4.3, 4.7, 4.5, 5.1, 4.9, 3.5]
```

### ✅ Odroid C2 01

`odroidc2` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 65 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 33 s | warm · up 17 s |
| kernel-switch | ✅ | 37 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 60 s | warm · 2/2 boots · up 16 s |
| hw-performance | ✅ | 21 s | AES 50 · mem 3500 · disk W 33 / R 154 MB/s · 49 °C · 1536 MHz |
| dvfs | ✅ | 21 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 153 s | end0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 113 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 60 s | warm · 2/2 boots · up 16 s |
| hw-performance | ✅ | 21 s | AES 50 · mem 3500 · disk W 32 / R 140 MB/s · 50 °C · 1536 MHz |
| dvfs | ✅ | 23 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 30 s | end0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-meson64 |
| kernel-switch | ✅ | 112 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=7.3.7-edge-meson64 |
| reboot | ✅ | 33 s | warm · up 16 s |

### ✅ Odroid C4 01

`odroidc4` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 52 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 47 s | power-cycle · up 16 s |
| kernel-switch | ✅ | 29 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 75 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 21 s | AES 980 · mem 5300 · disk W 31 / R 76 MB/s · 49.4 °C · 2100 MHz |
| dvfs | ✅ | 18 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 112 s | end0 ↑941/↓942 (1GE) · wlx24050fdd332b ↑99/↓128 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 106 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 75 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 22 s | AES 980 · mem 5200 · disk W 18 / R 75 MB/s · 50.5 °C · 2100 MHz |
| dvfs | ✅ | 20 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 90 s | end0 ↑941/↓941 (1GE) · wlx24050fdd332b ↑116/↓127 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-meson64 |
| kernel-switch | ✅ | 105 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=7.3.7-edge-meson64 |
| reboot | ✅ | 48 s | power-cycle · up 16 s |

### ✅ Odroid M1 01

`odroidm1` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 56 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 59 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 30 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 82 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 15 s | AES 913 · mem 5000 · disk W 1077 / R 1050 MB/s · 38.3 °C · 1992 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1992 MHz (peak 1992) |
| network-iperf | ✅ | 31 s | eth0 ↑550/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 85 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 81 s | power-cycle · 2/2 boots · up 19 s |
| hw-performance | ✅ | 15 s | AES 912 · mem 5000 · disk W 1070 / R 1006 MB/s · 38.9 °C · 1992 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1992 MHz (peak 1992) |
| network-iperf | ✅ | 31 s | eth0 ↑939/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 85 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 59 s | power-cycle · up 23 s |

**Power** — min 1.9 W · avg 5.8 W · peak 10.0 W · 499 samples

```mermaid
xychart-beta
    title "Power — Odroid M1 01"
    x-axis "sample" 1 --> 499
    y-axis "W" 1.5 --> 10.5
    line [5.0, 5.5, 5.8, 5.6, 5.4, 5.6, 6.8, 6.3, 5.2, 3.8, 6.7, 4.3, 7.7, 4.9, 6.0, 4.9, 5.3, 4.8, 6.1, 7.2, 5.3, 5.4, 5.4, 4.4, 7.2, 5.4, 7.9, 5.4, 7.1, 5.3, 5.4, 5.6, 6.0, 8.2, 5.7, 5.4, 5.6, 4.7, 4.9, 6.7]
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
| upgrade | ⏭️ | 21 s | — |
| reboot | ✅ | 66 s | power-cycle · up 33 s |
| kernel-switch | ✅ | 38 s | branch=current · family=sunxi64 · installed=26.8.0-trunk.61 · boot_image=/boot/vmlinuz-6.18.33-current-sunxi64 · kernel_before=6.18.33-current-sunxi64 |
| reboot | ✅ | 322 s | power-cycle · 1/2 boots · up 29 s |
| hw-performance | ✅ | 27 s | AES 839 · mem 4600 · disk W 20 / R 23 MB/s · 50.9 °C · 1800 MHz |
| dvfs | ✅ | 19 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 143 s | end0 ↑915/↓940 (1GE) · wlan0 ↑56/↓90 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.58 · 6.18.33-current-sunxi64 |
| kernel-switch | ✅ | 102 s | branch=edge · family=sunxi64 · installed=26.8.0-trunk.61 · boot_image=/boot/vmlinuz-7.0.10-edge-sunxi64 · kernel_before=6.18.33-current-sunxi64 |
| reboot | ✅ | 313 s | power-cycle · 1/2 boots · up 24 s |
| hw-performance | ✅ | 28 s | AES 839 · mem 4600 · disk W 20 / R 23 MB/s · 50.8 °C · 1800 MHz |
| dvfs | ✅ | 19 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 58 s | end0 ↑913/↓941 (1GE) · wlan0 ↑16/↓90 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.58 · 7.0.10-edge-sunxi64 |
| kernel-switch | ✅ | 101 s | branch=current · family=sunxi64 · installed=26.8.0-trunk.61 · boot_image=/boot/vmlinuz-6.18.33-current-sunxi64 · kernel_before=7.0.10-edge-sunxi64 |
| reboot | ✅ | 56 s | power-cycle · up 24 s |

### ✅ Orange Pi 4 02

`orangepi4` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 45 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 56 s | power-cycle · up 18 s |
| kernel-switch | ✅ | 27 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 83 s | power-cycle · 2/2 boots · up 19 s |
| hw-performance | ✅ | 19 s | AES 1020 · mem 6600 · disk W 53 / R 254 MB/s · 60.6 °C · 1416 MHz |
| dvfs | ✅ | 18 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 59 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑50/↓137 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 78 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 81 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 19 s | AES 1018 · mem 6500 · disk W 54 / R 256 MB/s · 64.4 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 59 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑21/↓106 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 78 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 58 s | power-cycle · up 21 s |

**Power** — min 0.7 W · avg 6.7 W · peak 13.3 W · 558 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 4 02"
    x-axis "sample" 1 --> 558
    y-axis "W" 0.5 --> 13.5
    line [6.7, 7.7, 7.6, 5.5, 3.8, 8.2, 7.6, 6.4, 6.4, 6.0, 3.9, 7.4, 6.9, 8.3, 6.4, 6.5, 6.4, 6.2, 7.3, 6.9, 7.8, 7.6, 6.4, 6.8, 6.2, 5.8, 7.2, 7.2, 9.6, 6.5, 6.4, 6.2, 6.5, 7.7, 7.0, 7.7, 7.3, 6.1, 4.0, 6.5]
```

### ✅ Orange Pi 4 LTS 01

`orangepi4-lts` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 46 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 58 s | power-cycle · up 20 s |
| kernel-switch | ✅ | 28 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 21 s | AES 1017 · mem 6400 · disk W 48 / R 60 MB/s · 60 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 124 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑32/↓29 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 96 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 80 s | power-cycle · 2/2 boots · up 19 s |
| hw-performance | ✅ | 21 s | AES 1021 · mem 6300 · disk W 49 / R 62 MB/s · 64.4 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 64 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑36/↓23 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 96 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 59 s | power-cycle · up 23 s |

**Power** — min 0.7 W · avg 5.7 W · peak 13.3 W · 649 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 4 LTS 01"
    x-axis "sample" 1 --> 649
    y-axis "W" 0.5 --> 13.5
    line [4.9, 6.0, 5.5, 3.1, 4.3, 6.7, 5.6, 5.8, 5.5, 5.7, 6.1, 9.2, 5.4, 4.2, 4.1, 4.5, 5.0, 5.2, 5.0, 6.2, 4.9, 5.9, 6.7, 5.7, 7.3, 5.6, 5.4, 6.8, 8.3, 5.0, 5.8, 5.3, 5.0, 7.9, 6.2, 5.8, 6.8, 5.3, 4.1, 6.8]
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

`orangepi5-plus` · **inplace** · image `26.11.0-trunk.146` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 28 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 83 s | power-cycle · up 51 s |
| kernel-switch | ✅ | 21 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 119 s | power-cycle · 2/2 boots · up 35 s |
| hw-performance | ✅ | 17 s | AES 1257 · mem 11700 · disk W 54 / R 62 MB/s · 64.7 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ✅ | 81 s | enP3p49s0 ↑2349/↓2353 (2.5GE) · enP4p65s0 ↑2348/↓2311 (2.5GE) · wlxe0e1a9380c53 ↑566/↓206 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 110 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 103 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 18 s | AES 1243 · mem 7900 · disk W 51 / R 62 MB/s · 67.5 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 106 s | enP3p49s0 ↑2349/↓2354 (2.5GE) · enP4p65s0 ↑2353/↓2325 (2.5GE) · wlxe0e1a9380c53 ↑528/↓320 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 68 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 98 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 18 s | AES 1243 · mem 8000 · disk W 52 / R 57 MB/s · 68.4 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 108 s | enP3p49s0 ↑2352/↓2354 (2.5GE) · enP4p65s0 ↑2353/↓2304 (2.5GE) · wlxe0e1a9380c53 ↑642/↓334 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 68 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 66 s | power-cycle · up 28 s |

**Power** — min 0.6 W · avg 7.5 W · peak 15.7 W · 677 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 5+ 01"
    x-axis "sample" 1 --> 677
    y-axis "W" 0.5 --> 16.0
    line [7.7, 6.9, 4.0, 6.5, 7.6, 4.0, 6.4, 4.4, 6.8, 9.1, 8.0, 8.2, 8.5, 8.2, 7.5, 7.3, 7.3, 4.7, 7.5, 4.6, 8.7, 9.7, 8.4, 8.6, 9.7, 9.1, 8.8, 7.7, 6.4, 3.4, 8.2, 9.9, 8.8, 9.0, 8.3, 9.3, 9.2, 9.1, 5.4, 5.4]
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

`orangepioneplus` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 81 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 36 s | warm · up 20 s |
| kernel-switch | ✅ | 42 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 67 s | warm · 2/2 boots · up 19 s |
| hw-performance | ✅ | 27 s | AES 839 · mem 4600 · disk W 21 / R 23 MB/s · 67.2 °C · 1800 MHz |
| dvfs | ✅ | 20 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 90 s | end0 ↑913/↓937 (1GE) · wlx00e04c881724 ↑24/↓68 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-sunxi64 |
| kernel-switch | ✅ | 119 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 67 s | warm · 2/2 boots · up 20 s |
| hw-performance | ✅ | 27 s | AES 800 · mem 4600 · disk W 21 / R 23 MB/s · 69.6 °C · 1800 MHz |
| dvfs | ✅ | 21 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 58 s | end0 ↑913/↓919 (1GE) · wlx00e04c881724 ↑109/↓123 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-sunxi64 |
| kernel-switch | ✅ | 119 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=7.3.7-edge-sunxi64 |
| reboot | ✅ | 37 s | warm · up 20 s |

### ✅ Orange Pi PC + 01

`orangepipcplus` · **inplace** · image `26.11.0-trunk.128` · 15 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 62 s | — |
| reboot | ✅ | 42 s | warm · up 25 s |
| kernel-switch | ✅ | 233 s | branch=current · family=sunxi · installed=26.11.0-trunk.108 · boot_image=/boot/vmlinuz-6.18.57-current-sunxi · kernel_before=6.18.57-current-sunxi |
| reboot | ✅ | 85 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 35 s | AES 25 · mem 2400 · disk W 1 / R 77 MB/s · 56.4 °C · 1296 MHz |
| dvfs | ✅ | 27 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 301 s | end0 ↑93/↓94 (10/100ME) · wlan0 ↑25/↓23 (Wi-Fi 4) · wlan1 ↑20/↓24 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.128 · 6.18.57-current-sunxi |
| kernel-switch | ✅ | 202 s | branch=edge · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi · kernel_before=6.18.57-current-sunxi |
| reboot | ✅ | 81 s | warm · 2/2 boots · up 26 s |
| hw-performance | ✅ | 31 s | AES 25 · mem 2300 · disk W 14 / R 77 MB/s · 57.9 °C · 1296 MHz |
| dvfs | ✅ | 30 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 101 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑12/↓7 (Wi-Fi 4) · wlan1 ↑22/↓25 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.128 · 7.3.7-edge-sunxi |
| kernel-switch | ✅ | 203 s | branch=current · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi · kernel_before=7.3.7-edge-sunxi |
| reboot | ✅ | 44 s | warm · up 27 s |

### ✅ OrangePi 3 LTS 01

`orangepi3-lts` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 63 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 60 s | power-cycle · up 25 s |
| kernel-switch | ✅ | 35 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 92 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 19 s | AES 749 · mem 4100 · disk W 54 / R 128 MB/s · 71.5 °C · 1608 MHz |
| dvfs | ✅ | 20 s | ondemand · 480–1608 MHz (peak 1608) |
| network-iperf | ✅ | 57 s | end0 ↑915/↓941 (1GE) · wlan0 ↑138/↓105 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-sunxi64 |
| kernel-switch | ✅ | 90 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 95 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 19 s | AES 749 · mem 4100 · disk W 54 / R 127 MB/s · 72.8 °C · 1608 MHz |
| dvfs | ✅ | 21 s | ondemand · 480–1608 MHz (peak 1608) |
| network-iperf | ✅ | 58 s | end0 ↑919/↓933 (1GE) · wlan0 ↑34/↓27 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-sunxi64 |
| kernel-switch | ✅ | 91 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=7.3.7-edge-sunxi64 |
| reboot | ✅ | 58 s | power-cycle · up 24 s |

**Power** — min 1.0 W · avg 3.4 W · peak 5.1 W · 619 samples

```mermaid
xychart-beta
    title "Power — OrangePi 3 LTS 01"
    x-axis "sample" 1 --> 619
    y-axis "W" 0.5 --> 5.5
    line [3.5, 3.5, 3.4, 3.1, 3.0, 3.3, 3.7, 3.4, 2.8, 3.5, 2.4, 2.2, 3.4, 3.6, 4.2, 3.7, 3.8, 3.3, 3.5, 3.8, 3.5, 3.5, 3.5, 2.7, 3.7, 2.4, 3.6, 3.8, 3.8, 3.2, 3.7, 3.5, 3.5, 3.8, 3.7, 3.5, 3.6, 3.2, 2.2, 3.7]
```

### ✅ Quadra 01

`inovato-quadra` · **inplace** · image `26.11.0-trunk.146` · 15 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 1 s | — |
| reboot | ✅ | 107 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 109 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=6.18.65-current-sunxi64 |
| reboot | ✅ | 89 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 30 s | AES 787 · mem 2800 · disk W 22 / R 22 MB/s · 67.2 °C · 1704 MHz |
| dvfs | ✅ | 22 s | ondemand · 480–1704 MHz (peak 1704) |
| network-iperf | ✅ | 59 s | eth0 ↑94/↓94 (10/100ME) · wlan0 ↑4/↓14 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 6.18.66-current-sunxi64 |
| kernel-switch | ✅ | 121 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi64 · kernel_before=6.18.66-current-sunxi64 |
| reboot | ✅ | 92 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 30 s | AES 744 · mem 2800 · disk W 16 / R 23 MB/s · 70.7 °C · 1704 MHz |
| dvfs | ✅ | 24 s | ondemand · 480–1704 MHz (peak 1704) |
| network-iperf | ✅ | 92 s | eth0 ↑94/↓94 (10/100ME) · wlan0 ↑6/↓14 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 7.3.7-edge-sunxi64 |
| kernel-switch | ✅ | 120 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi64 · kernel_before=7.3.7-edge-sunxi64 |
| reboot | ✅ | 62 s | power-cycle · up 24 s |

**Power** — min 2.2 W · avg 3.9 W · peak 6.1 W · 757 samples

```mermaid
xychart-beta
    title "Power — Quadra 01"
    x-axis "sample" 1 --> 757
    y-axis "W" 2.0 --> 6.5
    line [2.8, 2.9, 2.8, 3.0, 4.5, 4.3, 4.0, 4.3, 4.0, 3.2, 4.8, 3.1, 4.2, 4.0, 4.8, 3.8, 3.9, 3.9, 4.1, 4.0, 4.2, 4.1, 4.2, 3.3, 4.3, 3.1, 4.7, 4.3, 4.9, 3.8, 3.9, 4.0, 4.0, 4.6, 4.1, 4.2, 4.3, 4.2, 3.4, 3.4]
```

### ✅ R58HD 01

`mekotronics-r58hd` · **inplace** · image `26.11.0-trunk.146` · 6 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 29 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 52 s | power-cycle · up 19 s |
| hw-performance | ✅ | 13 s | AES 1292 · mem 11000 · disk W 252 / R 288 MB/s · 49.9 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2304) |
| network-iperf | ✅ | 1126 s | end0 ↑737/↓901 (1GE) · enP3p49s0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 63 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |

**Power** — min 3.5 W · avg 4.7 W · peak 11.7 W · 1052 samples

```mermaid
xychart-beta
    title "Power — R58HD 01"
    x-axis "sample" 1 --> 1052
    y-axis "W" 3.0 --> 12.0
    line [5.5, 4.6, 5.5, 6.2, 4.8, 4.6, 4.8, 4.6, 4.6, 4.8, 4.7, 4.8, 4.6, 4.6, 4.6, 4.6, 4.6, 4.6, 4.6, 4.6, 4.6, 4.7, 4.6, 4.6, 4.6, 4.6, 4.6, 4.6, 4.7, 4.6, 4.6, 4.6, 4.6, 4.6, 4.6, 4.6, 4.6, 4.8, 4.7, 4.6]
```

### ✅ R58S2 01

`mekotronics-r58s2` · **inplace** · image `26.11.0-trunk.146` · 6 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 34 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 51 s | power-cycle · up 17 s |
| hw-performance | ✅ | 15 s | AES 1280 · mem 15000 · disk W 222 / R 273 MB/s · 44.4 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2352) |
| network-iperf | ✅ | 85 s | end1 ↑936/↓941 (1GE) · wlan0 ↑17/↓127 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |

**Power** — min 0.6 W · avg 3.6 W · peak 10.5 W · 165 samples

```mermaid
xychart-beta
    title "Power — R58S2 01"
    x-axis "sample" 1 --> 165
    y-axis "W" 0.5 --> 11.0
    line [2.6, 2.8, 3.4, 4.0, 4.2, 3.5, 3.8, 4.1, 3.0, 2.6, 2.2, 0.8, 1.4, 2.8, 3.0, 3.7, 4.2, 3.0, 3.9, 3.6, 8.3, 10.2, 8.6, 3.0, 3.5, 3.2, 3.4, 3.5, 3.4, 3.4, 3.4, 3.7, 2.9, 2.6, 2.7, 2.6, 2.6, 3.0, 3.3, 3.5]
```

### ✅ Raspberry Pi 3B

`rpi4b` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 141 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 48 s | warm · up 30 s |
| kernel-switch | ✅ | 73 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-bcm2711 · kernel_before=6.18.66-current-bcm2711 |
| reboot | ✅ | 91 s | warm · 2/2 boots · up 28 s |
| hw-performance | ✅ | 39 s | AES 20 · mem 1400 · disk W 20 / R 22 MB/s · 57.5 °C · 1200 MHz |
| dvfs | ✅ | 33 s | ondemand · 600–1200 MHz (peak 1200) |
| network-iperf | ✅ | 80 s | enxb827eb253a53 ↑94/↓94 (10/100ME) · wlan0 ↑26/↓29 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 8 s | 26.11.0-trunk.159 · 6.18.66-current-bcm2711 |
| kernel-switch | ✅ | 241 s | branch=edge · family=bcm2711 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-bcm2711 · kernel_before=6.18.66-current-bcm2711 |
| reboot | ✅ | 93 s | warm · 2/2 boots · up 30 s |
| hw-performance | ✅ | 40 s | AES 20 · mem 1400 · disk W 19 / R 22 MB/s · 57.5 °C · 1200 MHz |
| dvfs | ✅ | 35 s | ondemand · 600–1200 MHz (peak 1200) |
| network-iperf | ✅ | 187 s | enxb827eb253a53 ↑94/↓94 (10/100ME) · wlan0 ↑27/↓31 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.159 · 7.3.7-edge-bcm2711 |
| kernel-switch | ✅ | 238 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-bcm2711 · kernel_before=7.3.7-edge-bcm2711 |
| reboot | ✅ | 48 s | warm · up 29 s |

### ✅ Raspberry Pi 5B

`rpi4b` · **inplace** · image `26.11.0-trunk` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 53 s | nightly · 26.11.4 → 26.11.4 |
| reboot | ✅ | 55 s | power-cycle · up 20 s |
| kernel-switch | ✅ | 13 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-bcm2711 · kernel_before=6.18.66-current-bcm2711 |
| reboot | ✅ | 80 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 15 s | AES 1368 · mem 12000 · disk W 55 / R 85 MB/s · 73.2 °C · 2400 MHz |
| dvfs | ✅ | 14 s | ondemand · 1500–2400 MHz (peak 2400) |
| network-iperf | ✅ | 52 s | end0 ↑936/↓941 (1GE) · wld0 ↑39/↓35 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 3 s | 26.11.4 · 6.18.66-current-bcm2711 |
| kernel-switch | ✅ | 52 s | branch=edge · family=bcm2711 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-bcm2711 · kernel_before=6.18.66-current-bcm2711 |
| reboot | ✅ | 81 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 16 s | AES 1368 · mem 9200 · disk W 53 / R 88 MB/s · 76 °C · 2400 MHz |
| dvfs | ✅ | 15 s | ondemand · 1500–2400 MHz (peak 2400) |
| network-iperf | ✅ | 52 s | end0 ↑936/↓941 (1GE) · wld0 ↑181/↓105 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 3 s | 26.11.4 · 7.3.7-edge-bcm2711 |
| kernel-switch | ✅ | 51 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-bcm2711 · kernel_before=7.3.7-edge-bcm2711 |
| reboot | ✅ | 57 s | power-cycle · up 23 s |

**Power** — min 3.1 W · avg 6.5 W · peak 12.3 W · 472 samples

```mermaid
xychart-beta
    title "Power — Raspberry Pi 5B"
    x-axis "sample" 1 --> 472
    y-axis "W" 3.0 --> 12.5
    line [5.7, 5.8, 6.8, 7.1, 5.2, 3.5, 7.0, 7.2, 6.2, 6.5, 7.0, 3.7, 7.0, 6.9, 8.7, 7.2, 7.1, 6.2, 5.8, 6.7, 5.7, 7.0, 6.5, 5.4, 6.6, 4.8, 7.1, 6.7, 9.1, 7.8, 6.7, 6.4, 6.7, 7.3, 7.1, 6.8, 6.8, 5.4, 3.8, 7.6]
```

### ✅ Raspberry Pi Zero 2W

`rpi4b` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 110 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 44 s | warm · up 25 s |
| kernel-switch | ✅ | 54 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-bcm2711 · kernel_before=6.18.66-current-bcm2711 |
| reboot | ✅ | 81 s | warm · 2/2 boots · up 26 s |
| hw-performance | ✅ | 33 s | AES 33 · mem 2200 · disk W 20 / R 22 MB/s · 56.9 °C · 1000 MHz |
| dvfs | ✅ | 25 s | ondemand · 600–1000 MHz (peak 1000) |
| network-iperf | ✅ | 42 s | wlan0 ↑26/↓32 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 6.18.66-current-bcm2711 |
| kernel-switch | ✅ | 197 s | branch=edge · family=bcm2711 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-bcm2711 · kernel_before=6.18.66-current-bcm2711 |
| reboot | ✅ | 72 s | warm · 2/2 boots · up 20 s |
| hw-performance | ✅ | 33 s | AES 33 · mem 2200 · disk W 19 / R 22 MB/s · 59.1 °C · 1000 MHz |
| dvfs | ✅ | 27 s | ondemand · 600–1000 MHz (peak 1000) |
| network-iperf | ✅ | 70 s | wlan0 ↑19/↓32 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-bcm2711 |
| kernel-switch | ✅ | 194 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-bcm2711 · kernel_before=7.3.7-edge-bcm2711 |
| reboot | ✅ | 44 s | warm · up 24 s |

### ✅ ROCK 2F 01

`rock-2f` · **inplace** · image `26.11.0-trunk.146` · 21 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 16 s | — |
| reboot | ✅ | 10 s | power-cycle |
| kernel-switch | ✅ | 43 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 43 s | power-cycle · 1/2 boots · up 21 s |
| hw-performance | ✅ | 29 s | AES 831 · mem 6000 · disk W 21 / R 23 MB/s · 55.5 °C · 2016 MHz |
| dvfs | ✅ | 22 s | ondemand · 408–2016 MHz (peak 2016) |
| network-iperf | ✅ | 39 s | wlan0 ↑189/↓262 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 868 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 43 s | power-cycle · 1/2 boots · up 20 s |
| hw-performance | ✅ | 28 s | AES 885 · mem 4900 · disk W 21 / R 23 MB/s · 59.4 °C · 2016 MHz |
| dvfs | ✅ | 21 s | ondemand · 1200–2016 MHz (peak 2016) |
| network-iperf | ✅ | 36 s | wlan0 ↑209/↓268 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 710 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 50 s | power-cycle · 1/2 boots · up 20 s |
| hw-performance | ✅ | 29 s | AES 882 · mem 4800 · disk W 21 / R 23 MB/s · 61.6 °C · 2016 MHz |
| dvfs | ✅ | 23 s | ondemand · 1200–2016 MHz (peak 2016) |
| network-iperf | ✅ | 35 s | wlan0 ↑211/↓266 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 613 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 21 s | power-cycle |

### ✅ Rock 5B 01

`rock-5b` · **inplace** · image `26.11.0-trunk.133` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 29 s | nightly · 26.11.0-trunk.134 → 26.11.0-trunk.134 |
| reboot | ✅ | 147 s | power-cycle · up 110 s |
| kernel-switch | ✅ | 22 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.134 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 262 s | power-cycle · 2/2 boots · up 110 s |
| hw-performance | ✅ | 19 s | AES 1288 · mem 15600 · disk W 30 / R 74 MB/s · 57.3 °C · 1800 MHz |
| dvfs | ✅ | 18 s | ondemand · 1800–1800 MHz (peak 2352) |
| network-iperf | ✅ | 169 s | enP4p65s0 ↑2351/↓2354 (2.5GE) · wlP2p33s0 ↑351/↓211 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.134 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 99 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.134 · boot_image=/boot/vmlinuz-6.18.63-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 234 s | power-cycle · 2/2 boots · up 99 s |
| hw-performance | ✅ | 19 s | AES 1284 · mem 10400 · disk W 25 / R 87 MB/s · 64.7 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 54 s | enP4p65s0 ↑2353/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.134 · 6.18.63-current-rockchip64 |
| kernel-switch | ✅ | 81 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.134 · boot_image=/boot/vmlinuz-7.3.4-edge-rockchip64 · kernel_before=6.18.63-current-rockchip64 |
| reboot | ✅ | 240 s | power-cycle · 2/2 boots · up 102 s |
| hw-performance | ✅ | 21 s | AES 1281 · mem 8200 · disk W 24 / R 78 MB/s · 68.4 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 29 s | end0 ↑2353/↓2354 Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.134 · 7.3.4-edge-rockchip64 |
| kernel-switch | ✅ | 77 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.134 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.4-edge-rockchip64 |
| reboot | ✅ | 135 s | power-cycle · up 105 s |

**Power** — min 0.8 W · avg 5.0 W · peak 14.0 W · 1038 samples

```mermaid
xychart-beta
    title "Power — Rock 5B 01"
    x-axis "sample" 1 --> 1038
    y-axis "W" 0.5 --> 14.5
    line [4.3, 3.7, 3.2, 3.6, 4.2, 3.4, 3.4, 3.9, 3.3, 3.5, 4.7, 3.7, 3.8, 3.5, 4.3, 4.0, 4.2, 5.3, 5.7, 5.5, 5.7, 5.7, 6.2, 7.3, 6.5, 6.6, 6.8, 5.6, 5.8, 5.9, 5.5, 5.8, 5.9, 7.7, 6.7, 6.7, 6.7, 4.6, 3.4, 3.4]
```

### ✅ Rock 5B 02

`rock-5b` · **inplace** · image `26.11.0-trunk.146` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 26 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 138 s | power-cycle · up 109 s |
| kernel-switch | ✅ | 17 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 259 s | power-cycle · 2/2 boots · up 111 s |
| hw-performance | ✅ | 16 s | AES 1286 · mem 15700 · disk W 64 / R 81 MB/s · 61.9 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2352) |
| network-iperf | ✅ | 53 s | enP4p65s0 ↑2351/↓2346 (2.5GE) · wlP2p33s0 ↑384/↓203 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 80 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 235 s | power-cycle · 2/2 boots · up 103 s |
| hw-performance | ✅ | 16 s | AES 1295 · mem 10500 · disk W 65 / R 74 MB/s · 65.6 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 114 s | enP4p65s0 ↑2353/↓2354 (2.5GE) · wlP2p33s0 ↑263/↓348 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 64 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 235 s | power-cycle · 2/2 boots · up 100 s |
| hw-performance | ✅ | 17 s | AES 1280 · mem 8200 · disk W 63 / R 72 MB/s · 69.3 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 55 s | end0 ↑2353/↓2354 · wlP2p33s0 ↑531/↓337 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 63 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 131 s | power-cycle · up 104 s |

**Power** — min 0.6 W · avg 5.3 W · peak 13.0 W · 931 samples

```mermaid
xychart-beta
    title "Power — Rock 5B 02"
    x-axis "sample" 1 --> 931
    y-axis "W" 0.5 --> 13.5
    line [5.1, 4.2, 3.4, 3.4, 4.1, 4.2, 4.0, 3.6, 4.1, 4.1, 4.3, 6.2, 5.1, 5.2, 5.1, 5.0, 5.6, 5.7, 5.3, 5.7, 5.8, 7.5, 5.7, 6.4, 6.6, 6.6, 5.8, 5.7, 5.7, 5.2, 5.8, 5.6, 6.0, 7.7, 6.9, 6.6, 6.4, 4.3, 3.5, 3.5]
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

### ✅ Rockpi 4C 01

`rockpi-4c` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 46 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 79 s | power-cycle · up 48 s |
| kernel-switch | ✅ | 27 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 136 s | power-cycle · 2/2 boots · up 50 s |
| hw-performance | ✅ | 18 s | AES 1019 · mem 6300 · disk W 75 / R 146 MB/s · 59.4 °C · 1416 MHz |
| dvfs | ✅ | 18 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 122 s | end0 ↑941/↓941 (1GE) · wlan0 ↑30/↓126 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 79 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 176 s | power-cycle · 2/2 boots · up 69 s |
| hw-performance | ✅ | 19 s | AES 1020 · mem 6600 · disk W 76 / R 146 MB/s · 60.6 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 66 s | end0 ↑941/↓941 (1GE) · wlan0 ↑39/↓96 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 78 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 106 s | power-cycle · up 68 s |

**Power** — min 1.8 W · avg 6.3 W · peak 12.0 W · 787 samples

```mermaid
xychart-beta
    title "Power — Rockpi 4C 01"
    x-axis "sample" 1 --> 787
    y-axis "W" 1.5 --> 12.5
    line [7.1, 8.1, 5.4, 4.2, 5.8, 7.9, 5.7, 4.3, 7.0, 4.4, 4.6, 8.3, 8.8, 6.8, 6.1, 6.2, 6.4, 6.6, 7.0, 8.5, 7.8, 7.4, 4.6, 4.5, 5.8, 5.0, 4.5, 4.2, 7.9, 8.3, 7.1, 6.6, 6.8, 7.0, 7.5, 8.1, 6.7, 4.3, 4.4, 5.2]
```

### ✅ Rockpi E 01

`rockpi-e` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 70 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 51 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 39 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 86 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 29 s | AES 603 · mem 3300 · disk W 21 / R 23 MB/s · 65.8 °C · 1296 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 173 s | end0 ↑940/↓941 (1GE) · end1 ↑94/↓94 (10/100ME) · wlx7ca7b020e87c ↑124/↓179 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 146 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 86 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 30 s | AES 602 · mem 3300 · disk W 21 / R 23 MB/s · 66.2 °C · 1296 MHz |
| dvfs | ✅ | 24 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 118 s | end0 ↑940/↓941 (1GE) · end1 ↑94/↓94 (10/100ME) · wlx7ca7b020e87c ↑137/↓144 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 143 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 54 s | power-cycle · up 21 s |

### ✅ Rockpi S 01

`rockpi-s` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 140 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 67 s | power-cycle · up 30 s |
| kernel-switch | ✅ | 71 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 104 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 38 s | AES 219 · mem 1300 · disk W 20 / R 22 MB/s · 53.8 °C · 1008 MHz |
| dvfs | ✅ | 30 s | ondemand · 408–1008 MHz (peak 1008) |
| network-iperf | ✅ | 344 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑26/↓19 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 241 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 106 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 37 s | AES 219 · mem 1300 · disk W 2 / R 22 MB/s · 54.2 °C · 1008 MHz |
| dvfs | ✅ | 33 s | ondemand · 408–1008 MHz (peak 1008) |
| network-iperf | ✅ | 76 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑31/↓19 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 241 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 84 s | power-cycle · up 30 s |

**Power** — min 1.0 W · avg 1.4 W · peak 2.2 W · 1309 samples

```mermaid
xychart-beta
    title "Power — Rockpi S 01"
    x-axis "sample" 1 --> 1309
    y-axis "W" 0.5 --> 2.5
    line [1.4, 1.4, 1.4, 1.3, 1.4, 1.5, 1.5, 1.6, 1.4, 1.5, 1.5, 1.2, 1.1, 1.1, 1.2, 1.2, 1.2, 1.1, 1.2, 1.5, 1.5, 1.6, 1.4, 1.4, 1.5, 1.4, 1.4, 1.4, 1.5, 1.4, 1.4, 1.4, 1.4, 1.5, 1.6, 1.6, 1.4, 1.4, 1.2, 1.5]
```

### ✅ RockPro 64 01

`rockpro64` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 45 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 58 s | power-cycle · up 30 s |
| kernel-switch | ✅ | 27 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 96 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 19 s | AES 1018 · mem 6500 · disk W 67 / R 123 MB/s · 51.7 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 67 s | end0 ↑941/↓941 (1GE) · wlan0 ↑56/↓58 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-rockchip64 |
| kernel-switch | ✅ | 108 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-rockchip64 · kernel_before=6.18.66-current-rockchip64 |
| reboot | ✅ | 102 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 35 s | AES 1020 · mem 6400 · disk W 67 / R 123 MB/s · 52.2 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 64 s | end0 ↑94/↓94 (1GE) · wlan0 ↑60/↓61 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-rockchip64 |
| kernel-switch | ✅ | 103 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-rockchip64 · kernel_before=7.3.7-edge-rockchip64 |
| reboot | ✅ | 73 s | power-cycle · up 38 s |

**Power** — min 1.3 W · avg 4.7 W · peak 9.6 W · 669 samples

```mermaid
xychart-beta
    title "Power — RockPro 64 01"
    x-axis "sample" 1 --> 669
    y-axis "W" 1.0 --> 10.0
    line [4.5, 5.8, 4.9, 3.2, 4.8, 5.6, 4.7, 3.9, 5.6, 3.6, 5.2, 5.0, 6.0, 4.7, 4.6, 4.8, 4.9, 5.5, 4.4, 5.2, 4.5, 4.5, 5.0, 3.8, 4.0, 5.8, 4.4, 5.3, 4.5, 4.0, 4.2, 4.5, 5.1, 5.0, 4.3, 5.4, 5.0, 2.8, 3.6, 4.3]
```

### ✅ Tinker Board 01

`tinkerboard` · **inplace** · image `26.11.0-trunk.133` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 39 s | nightly · 26.11.0-trunk.134 → 26.11.0-trunk.134 |
| reboot | ✅ | 60 s | power-cycle · up 29 s |
| kernel-switch | ✅ | 28 s | branch=current · family=rockchip · installed=26.11.0-trunk.134 · boot_image=/boot/vmlinuz-6.18.63-current-rockchip · kernel_before=6.18.63-current-rockchip |
| reboot | ✅ | 97 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 26 s | AES 67 · mem 3300 · disk W 13 / R 63 MB/s · 62.5 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 600–1800 MHz (peak 1800) |
| network-iperf | ✅ | 56 s | end0 ↑940/↓941 (1GE) · wlan0 ↑16/↓26 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.134 · 6.18.63-current-rockchip |
| kernel-switch | ✅ | 80 s | branch=edge · family=rockchip · installed=26.11.0-trunk.134 · boot_image=/boot/vmlinuz-7.3.4-edge-rockchip · kernel_before=6.18.63-current-rockchip |
| reboot | ✅ | 99 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 26 s | AES 67 · mem 3300 · disk W 14 / R 63 MB/s · 65.4 °C · 1800 MHz |
| dvfs | ✅ | 20 s | ondemand · 600–1800 MHz (peak 1800) |
| network-iperf | ✅ | 122 s | end0 ↑941/↓941 (1GE) · wlan0 ↑2/↓8 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.134 · 7.3.4-edge-rockchip |
| kernel-switch | ✅ | 81 s | branch=current · family=rockchip · installed=26.11.0-trunk.134 · boot_image=/boot/vmlinuz-6.18.63-current-rockchip · kernel_before=7.3.4-edge-rockchip |
| reboot | ✅ | 66 s | power-cycle · up 28 s |

**Power** — min 1.3 W · avg 3.8 W · peak 7.7 W · 630 samples

```mermaid
xychart-beta
    title "Power — Tinker Board 01"
    x-axis "sample" 1 --> 630
    y-axis "W" 1.0 --> 8.0
    line [4.0, 4.5, 3.5, 2.9, 4.5, 4.2, 3.6, 2.6, 3.0, 2.7, 4.1, 3.9, 5.0, 4.3, 4.4, 4.1, 4.4, 4.0, 4.3, 3.8, 3.2, 3.7, 3.3, 3.2, 4.9, 3.6, 5.2, 3.1, 3.0, 2.8, 4.0, 3.9, 3.7, 4.2, 3.9, 4.2, 4.2, 3.3, 3.5, 3.6]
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

### ✅ UEFI arm64 01

`uefi-arm64` · **inplace** · image `26.11.0-trunk.108` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 141 s | nightly · 26.11.0-trunk.108 → 26.11.0-trunk.110 |
| reboot | ✅ | 51 s | warm · up 29 s |
| kernel-switch | ✅ | 16 s | branch=current · family=arm64 · installed=26.11.0-trunk.110 · boot_image=/boot/vmlinuz-6.18.57-current-arm64 · kernel_before=6.18.57-current-arm64 |
| reboot | ✅ | 94 s | warm · 2/2 boots · up 32 s |
| hw-performance | ✅ | 15 s | AES 1402 · mem 12000 · disk W 1544 / R 2096 MB/s · 44 °C · 2600 MHz |
| dvfs | ✅ | 16 s | ondemand · 800–2600 MHz (peak 2600) |
| network-iperf | ✅ | 203 s | enp1s0 ↑8059/↓2692 (10GE) · enp49s0 ↑7826/↓9242 (10GE) · wlp97s0 ↑15/↓64 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.110 · 6.18.57-current-arm64 |
| kernel-switch | ✅ | 72 s | branch=edge · family=arm64 · installed=26.11.0-trunk.110 · boot_image=/boot/vmlinuz-7.3.0-edge-arm64 · kernel_before=6.18.57-current-arm64 |
| reboot | ✅ | 94 s | warm · 2/2 boots · up 30 s |
| hw-performance | ✅ | 16 s | AES 1458 · mem 13000 · disk W 1456 / R 2009 MB/s · 45 °C · 2600 MHz |
| dvfs | ✅ | 21 s | ondemand · 800–2600 MHz (peak 2600) |
| network-iperf | ✅ | 89 s | enp1s0 ↑7399/↓2786 (10GE) · enp49s0 ↑7572/↓8547 (10GE) · wlp97s0 ↑12/↓64 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.110 · 7.3.0-edge-arm64 |
| kernel-switch | ✅ | 79 s | branch=current · family=arm64 · installed=26.11.0-trunk.110 · boot_image=/boot/vmlinuz-6.18.57-current-arm64 · kernel_before=7.3.0-edge-arm64 |
| reboot | ✅ | 56 s | warm · up 35 s |

### ✅ UEFI x86 01

`uefi-x86` · **inplace** · image `26.11.0-trunk.146` · 14 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 63 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 96 s | power-cycle · up 61 s |
| kernel-switch | ✅ | 33 s | branch=current · family=x86 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-x86 · kernel_before=6.18.66-current-x86 |
| reboot | ✅ | 157 s | power-cycle · 2/2 boots · up 58 s |
| hw-performance | ✅ | 23 s | AES 237 · mem 4600 · disk W 26 / R 107 MB/s · 65 °C · 1920 MHz |
| dvfs | ➖ | 21 s | schedutil · 480–1920 MHz (peak 1727) · max_khz is single-core turbo, not an all-core target |
| network-iperf | ✅ | 132 s | enp1s0 ↑909/↓941 (1GE) · wlan0 ↑11/↓5 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-x86 |
| kernel-switch | ✅ | 168 s | branch=edge · family=x86 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-x86 · kernel_before=6.18.66-current-x86 |
| reboot | ✅ | 141 s | power-cycle · 2/2 boots · up 55 s |
| hw-performance | ✅ | 24 s | AES 237 · mem 5000 · disk W 28 / R 113 MB/s · 65 °C · 1920 MHz |
| dvfs | ➖ | 23 s | schedutil · 480–1920 MHz (peak 1680) · max_khz is single-core turbo, not an all-core target |
| network-iperf | ✅ | 60 s | enp1s0 ↑923/↓941 (1GE) · wlan0 ↑20/↓20 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-x86 |
| kernel-switch | ✅ | 189 s | branch=current · family=x86 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-x86 · kernel_before=7.3.7-edge-x86 |
| reboot | ✅ | 95 s | power-cycle · up 58 s |

**Power** — min 0.8 W · avg 4.1 W · peak 8.4 W · 966 samples

```mermaid
xychart-beta
    title "Power — UEFI x86 01"
    x-axis "sample" 1 --> 966
    y-axis "W" 0.5 --> 8.5
    line [4.2, 3.9, 3.5, 4.1, 4.9, 4.2, 3.5, 4.1, 4.2, 4.3, 5.3, 4.0, 4.1, 4.1, 3.0, 2.8, 3.2, 4.0, 4.2, 4.1, 4.3, 4.0, 4.2, 4.2, 4.5, 4.3, 4.4, 3.8, 4.4, 4.1, 3.6, 4.2, 4.5, 3.8, 4.1, 4.3, 4.2, 3.8, 4.5, 5.5]
```

### ✅ VIM1 01

`khadas-vim1` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 72 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 87 s | power-cycle · up 47 s |
| kernel-switch | ✅ | 44 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 102 s | power-cycle · 2/2 boots · up 32 s |
| hw-performance | ✅ | 30 s | AES 657 · mem 3600 · disk W 17 / R 22 MB/s · 58 °C · 1512 MHz |
| dvfs | ✅ | 22 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 122 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑32/↓24 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 152 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 105 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 30 s | AES 659 · mem 3600 · disk W 19 / R 22 MB/s · 58 °C · 1512 MHz |
| dvfs | ✅ | 24 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 65 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑41/↓34 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-meson64 |
| kernel-switch | ✅ | 147 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=7.3.7-edge-meson64 |
| reboot | ✅ | 71 s | power-cycle · up 34 s |

**Power** — min 1.2 W · avg 2.2 W · peak 3.6 W · 853 samples

```mermaid
xychart-beta
    title "Power — VIM1 01"
    x-axis "sample" 1 --> 853
    y-axis "W" 1.0 --> 4.0
    line [2.3, 2.3, 2.5, 1.9, 1.7, 2.2, 2.3, 2.2, 2.3, 2.3, 2.0, 2.4, 2.2, 2.0, 1.7, 1.7, 2.0, 2.1, 2.3, 2.6, 2.2, 2.2, 2.2, 2.1, 2.0, 2.1, 2.4, 2.5, 2.1, 2.1, 2.0, 2.4, 2.4, 2.2, 2.1, 2.3, 2.2, 2.2, 1.6, 2.4]
```

### ✅ VIM1S 01

`khadas-vim1s` · **inplace** · image `26.11.0-trunk.146` · 7 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 73 s | — |
| reboot | ✅ | 78 s | power-cycle · up 32 s |
| kernel-switch | ✅ | 109 s | branch=edge · family=meson-s4t7 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson-s4t7 · kernel_before=7.3.7-edge-meson-s4t7 |
| reboot | ✅ | 133 s | power-cycle · 2/2 boots · up 32 s |
| hw-performance | ✅ | 39 s | AES 327 · mem 1500 · disk W 39 / R 123 MB/s · 65 °C · 2004 MHz |
| dvfs | ✅ | 31 s | performance · 100–2004 MHz (peak 2004) |
| network-iperf | ✅ | 99 s | eth0 ↑94/↓94 (10/100ME) · wlan0 ↑24/↓45 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 7.3.7-edge-meson-s4t7 |

**Power** — min 0.6 W · avg 2.7 W · peak 4.9 W · 447 samples

```mermaid
xychart-beta
    title "Power — VIM1S 01"
    x-axis "sample" 1 --> 447
    y-axis "W" 0.5 --> 5.0
    line [2.7, 2.7, 2.7, 2.8, 2.6, 2.5, 2.5, 2.9, 2.1, 2.3, 3.8, 3.3, 3.3, 3.1, 2.7, 2.9, 2.8, 2.7, 2.8, 2.5, 1.9, 2.6, 3.4, 3.4, 1.5, 1.7, 2.6, 3.1, 3.2, 3.2, 2.7, 3.1, 2.8, 2.8, 2.6, 2.5, 2.3, 2.2, 2.5, 2.5]
```

### ✅ VIM2 01

`khadas-vim2` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 89 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 40 s | warm · up 24 s |
| kernel-switch | ✅ | 48 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 73 s | warm · 2/2 boots · up 24 s |
| hw-performance | ✅ | 23 s | AES 659 · mem 3600 · disk W 35 / R 148 MB/s · 64 °C · 1512 MHz |
| dvfs | ✅ | 23 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 98 s | eth0 ↑940/↓941 (1GE) · wlan0 ↑104/↓82 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 6.18.66-current-meson64 |
| kernel-switch | ✅ | 151 s | branch=edge · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson64 · kernel_before=6.18.66-current-meson64 |
| reboot | ✅ | 72 s | warm · 2/2 boots · up 20 s |
| hw-performance | ✅ | 23 s | AES 658 · mem 3600 · disk W 35 / R 149 MB/s · 66 °C · 1512 MHz |
| dvfs | ✅ | 26 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 63 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑94/↓92 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.159 · 7.3.7-edge-meson64 |
| kernel-switch | ✅ | 150 s | branch=current · family=meson64 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-meson64 · kernel_before=7.3.7-edge-meson64 |
| reboot | ✅ | 37 s | warm · up 20 s |

### ✅ VIM4 01

`khadas-vim4` · **inplace** · image `26.11.0-trunk.146` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 44 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 59 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 26 s | branch=edge · family=meson-s4t7 · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-meson-s4t7 · kernel_before=7.3.7-edge-meson-s4t7 |
| reboot | ✅ | 84 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 18 s | AES 1252 · mem 5600 · disk W 61 / R 138 MB/s · 48 °C · 2208 MHz |
| dvfs | ✅ | 20 s | performance · 500–2208 MHz (peak 2208) |
| network-iperf | ✅ | 90 s | eth0 ↑938/↓941 (1GE) · wlan0 ↑220/↓216 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.159 · 7.3.7-edge-meson-s4t7 |

**Power** — min 1.6 W · avg 4.4 W · peak 9.1 W · 271 samples

```mermaid
xychart-beta
    title "Power — VIM4 01"
    x-axis "sample" 1 --> 271
    y-axis "W" 1.5 --> 9.5
    line [4.0, 4.6, 4.8, 4.7, 4.8, 4.8, 4.1, 4.2, 3.6, 3.0, 3.7, 4.8, 4.6, 4.7, 4.7, 4.3, 3.3, 3.9, 4.8, 4.4, 4.1, 3.1, 3.5, 5.0, 5.8, 4.7, 4.5, 5.5, 7.0, 4.4, 4.5, 4.5, 4.4, 4.4, 4.0, 3.9, 3.9, 5.1, 5.1, 4.2]
```

### ✅ ZeroPi 01

`zeropi` · **inplace** · image `26.11.0-trunk.146` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 114 s | nightly · 26.11.0-trunk.159 → 26.11.0-trunk.159 |
| reboot | ✅ | 60 s | power-cycle · up 24 s |
| kernel-switch | ✅ | 59 s | branch=current · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi · kernel_before=6.18.66-current-sunxi |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 33 s | AES 25 · mem 1500 · disk W 21 / R 23 MB/s · 50.4 °C · 1296 MHz |
| dvfs | ✅ | 26 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 33 s | end0 ↑693/↓941 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 6.18.66-current-sunxi |
| kernel-switch | ✅ | 167 s | branch=edge · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-7.3.7-edge-sunxi · kernel_before=6.18.66-current-sunxi |
| reboot | ✅ | 88 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 33 s | AES 25 · mem 1600 · disk W 21 / R 1 MB/s · 53.2 °C · 1296 MHz |
| dvfs | ✅ | 28 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 69 s | end0 ↑670/↓937 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.159 · 7.3.7-edge-sunxi |
| kernel-switch | ✅ | 163 s | branch=current · family=sunxi · installed=26.11.0-trunk.159 · boot_image=/boot/vmlinuz-6.18.66-current-sunxi · kernel_before=7.3.7-edge-sunxi |
| reboot | ✅ | 60 s | power-cycle · up 25 s |

**Power** — min 1.2 W · avg 2.2 W · peak 3.1 W · 824 samples

```mermaid
xychart-beta
    title "Power — ZeroPi 01"
    x-axis "sample" 1 --> 824
    y-axis "W" 1.0 --> 3.5
    line [2.0, 2.2, 2.1, 2.1, 2.0, 1.7, 2.5, 2.2, 2.1, 2.0, 2.6, 2.1, 2.4, 2.1, 2.4, 2.4, 2.2, 2.2, 2.3, 2.2, 2.1, 2.3, 2.2, 2.3, 2.3, 2.5, 2.3, 2.5, 2.2, 1.8, 2.4, 2.4, 2.3, 2.2, 2.2, 2.2, 2.2, 2.2, 1.9, 2.1]
```


<!-- FLEET-STOP -->
