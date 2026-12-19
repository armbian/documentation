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

**82** boards — **69** passed, **13** failed. Most recent test of every board; failures first.

## ❌ Failed (13)

### ❌ Banana Pi R4 01

`bananapir4` · **inplace** · image `26.11.0-trunk.174` · 1 ✅ · 1 ❌ · 6 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 52 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ❌ | 213 s | power-cycle |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |

### ❌ BananaPi M4 01

`bananapim4` · **inplace** · image `26.11.0-trunk.174` · 15 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ❌ | 55 s | — |
| reboot | ✅ | 61 s | power-cycle · up 27 s |
| kernel-switch | ✅ | 52 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-realtek-rtd129x · kernel_before=6.18.68-current-realtek-rtd129x |
| reboot | ✅ | 109 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 28 s | AES 603 · mem 3200 · disk W 34 / R 39 MB/s · 66.2 °C · 1300 MHz |
| dvfs | ✅ | 25 s | schedutil · 300–1300 MHz (peak 1300) |
| network-iperf | ✅ | 329 s | eth0 ↑86/↓86 (10/100ME) · wlan0 ↑74/↓104 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-realtek-rtd129x |
| kernel-switch | ✅ | 315 s | branch=edge · family=realtek-rtd129x · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-realtek-rtd129x · kernel_before=6.18.68-current-realtek-rtd129x |
| reboot | ✅ | 104 s | power-cycle · 2/2 boots · up 27 s |
| hw-performance | ✅ | 28 s | AES 602 · mem 3300 · disk W 27 / R 37 MB/s · 68.3 °C · 1300 MHz |
| dvfs | ✅ | 27 s | schedutil · 300–1300 MHz (peak 1300) |
| network-iperf | ✅ | 136 s | eth0 ↑91/↓86 (10/100ME) · wlan0 ↑88/↓105 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-realtek-rtd129x |
| kernel-switch | ✅ | 310 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-realtek-rtd129x · kernel_before=7.3.9-edge-realtek-rtd129x |
| reboot | ✅ | 60 s | power-cycle · up 26 s |

**Power** — min 1.4 W · avg 4.1 W · peak 5.8 W · 1317 samples

```mermaid
xychart-beta
    title "Power — BananaPi M4 01"
    x-axis "sample" 1 --> 1317
    y-axis "W" 1.0 --> 6.0
    line [4.0, 4.2, 3.5, 4.4, 3.2, 3.8, 3.8, 4.2, 3.8, 3.7, 3.6, 3.7, 3.6, 3.6, 3.6, 3.9, 4.1, 4.4, 4.2, 5.3, 5.2, 4.3, 4.3, 4.3, 3.2, 3.3, 4.4, 4.4, 3.7, 3.8, 3.9, 4.3, 4.4, 4.3, 5.2, 5.2, 4.4, 4.3, 4.2, 3.4]
```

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

`khadas-edge2` · **inplace** · image `26.11.0-trunk.174` · 0 ✅ · 1 ❌ · 15 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 14 s | — |
| reboot | ❌ | 126 s | power-cycle · up 95 s |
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
| upgrade | ❌ | 107 s | nightly · ? → ? |
| reboot | ✅ | 61 s | power-cycle · up 25 s |
| kernel-switch | ✅ | 74 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 34 s | AES 657 · mem 3000 · disk W 21 / R 23 MB/s · 74.7 °C · 1416 MHz |
| dvfs | ✅ | 30 s | ondemand · 480–1416 MHz (peak 1416) |
| network-iperf | ✅ | 73 s | end0 ↑860/↓941 (1GE) · wlx7c023a625db1 ↑139/↓130 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 157 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 92 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 34 s | AES 704 · mem 3000 · disk W 21 / R 23 MB/s · 75.5 °C · 1512 MHz |
| dvfs | ✅ | 32 s | ondemand · 480–1512 MHz (peak 1512) |
| network-iperf | ✅ | 111 s | end0 ↑857/↓941 (1GE) · wlx7c023a625db1 ↑123/↓105 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 6 s | 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 155 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 61 s | power-cycle · up 25 s |

**Power** — min 1.5 W · avg 3.5 W · peak 4.9 W · 883 samples

```mermaid
xychart-beta
    title "Power — Orange Pi Zero2 01"
    x-axis "sample" 1 --> 883
    y-axis "W" 1.0 --> 5.0
    line [3.5, 3.7, 3.6, 3.6, 3.1, 3.0, 3.6, 3.6, 3.5, 3.5, 3.1, 3.3, 3.5, 3.6, 3.7, 3.9, 3.9, 3.7, 3.7, 3.6, 3.8, 3.7, 3.5, 3.7, 3.2, 3.4, 3.5, 3.8, 3.6, 3.8, 3.6, 3.3, 3.5, 3.5, 3.8, 3.5, 3.5, 3.5, 3.3, 2.8]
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

### ❌ Tinker Board 2 01

`tinkerboard-2` · **inplace** · image `26.11.0-trunk.160` · 9 ✅ · 4 ❌ · 3 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 361 s | — |
| reboot | ✅ | 406 s | power-cycle · up 51 s |
| kernel-switch | ✅ | 101 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 109 s | power-cycle · 2/2 boots · up 32 s |
| hw-performance | ✅ | 29 s | AES 680 · mem 4500 · disk W 21 / R 22 MB/s · 43.9 °C · 1416 MHz |
| dvfs | ✅ | 207 s | ondemand · 408–1416 MHz (peak 1416) |
| network-iperf | ⏭️ | 61 s | no iperf3 on board |
| store-versions | ❌ | 16 s | — |
| kernel-switch | ❌ | 91 s | branch=edge · phase=install · dpkg_state=absent |
| reboot | ✅ | 445 s | power-cycle · 1/2 boots · up 33 s |
| hw-performance | ✅ | 28 s | AES 680 · mem 4500 · disk W 21 / R 22 MB/s · 46.9 °C · 1416 MHz |
| dvfs | ✅ | 106 s | ondemand · 408–1416 MHz (peak 1416) |
| network-iperf | ⏭️ | 19 s | no iperf3 on board |
| store-versions | ❌ | 13 s | — |
| kernel-switch | ❌ | 25 s | branch=current · phase=install · dpkg_state=absent |
| reboot | ✅ | 86 s | power-cycle · up 33 s |

**Power** — min 0.7 W · avg 5.0 W · peak 7.7 W · 1698 samples

```mermaid
xychart-beta
    title "Power — Tinker Board 2 01"
    x-axis "sample" 1 --> 1698
    y-axis "W" 0.5 --> 8.0
    line [4.2, 4.2, 4.3, 4.2, 4.2, 4.2, 4.2, 4.3, 4.2, 4.2, 4.2, 4.2, 4.3, 5.0, 4.7, 4.8, 5.2, 4.5, 5.1, 5.6, 5.8, 5.7, 5.7, 5.7, 5.7, 5.7, 5.7, 5.8, 5.8, 5.8, 5.8, 5.8, 5.5, 4.3, 5.5, 5.1, 4.7, 4.7, 4.7, 5.2]
```

### ❌ VIM1S 01

`khadas-vim1s` · **inplace** · image `26.11.0-trunk.174` · 0 ✅ · 1 ❌ · 7 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 72 s | — |
| reboot | ❌ | 160 s | power-cycle · up 110 s |
| kernel-switch | ⏭️ | — | skipped=board down after reboot/power-cycle |
| reboot | ⏭️ | — | reboot |
| hw-perf | ⏭️ | — | board down after reboot/power-cycle |
| dvfs | ⏭️ | — | — |
| net-iperf | ⏭️ | — | board down after reboot/power-cycle |
| store-versions | ⏭️ | — | — |

**Power** — min 1.1 W · avg 2.1 W · peak 2.9 W · 178 samples

```mermaid
xychart-beta
    title "Power — VIM1S 01"
    x-axis "sample" 1 --> 178
    y-axis "W" 1.0 --> 3.0
    line [1.9, 2.1, 2.4, 2.1, 2.2, 2.1, 2.1, 2.1, 2.1, 2.1, 2.1, 2.2, 2.5, 2.3, 2.2, 1.9, 2.0, 2.1, 2.0, 1.8, 1.7, 1.9, 2.0, 2.8, 2.9, 2.5, 2.1, 2.1, 1.9, 1.9, 1.9, 1.9, 1.9, 1.9, 1.9, 1.9, 1.9, 1.9, 1.9, 2.2]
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

## ✅ Passed (69)

### ✅ A64 OLinuXino 01

`lime-a64` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 100 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 59 s | power-cycle · up 24 s |
| kernel-switch | ✅ | 59 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 96 s | power-cycle · 2/2 boots · up 27 s |
| hw-performance | ✅ | 32 s | AES 469 · mem 2600 · disk W 11 / R 70 MB/s · 49 °C · 1152 MHz |
| dvfs | ✅ | 23 s | performance · 648–1008 MHz (peak 1008) |
| network-iperf | ✅ | 121 s | end0 ↑914/↓886 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 307 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 95 s | power-cycle · 2/2 boots · up 26 s |
| hw-performance | ✅ | 32 s | AES 468 · mem 2600 · disk W 11 / R 67 MB/s · 49 °C · 1152 MHz |
| dvfs | ✅ | 27 s | performance · 648–1008 MHz (peak 1008) |
| network-iperf | ✅ | 37 s | end0 ↑920/↓871 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 306 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 61 s | power-cycle · up 27 s |

### ✅ Banana Pi CM4IO 01

`bananapicm4io` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 36 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 54 s | power-cycle · up 25 s |
| kernel-switch | ✅ | 26 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 92 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 34 s | AES 1365 · mem 6200 · disk W 7 / R 22 MB/s · 67.3 °C · 2016 MHz |
| dvfs | ✅ | 15 s | performance · 1000–2016 MHz (peak 2400) |
| network-iperf | ✅ | 181 s | end0 ↑938/↓941 (1GE) · wlan0 ↑43/↓28 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 3 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 141 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 93 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 33 s | AES 1365 · mem 6100 · disk W 8 / R 22 MB/s · 68.4 °C · 2016 MHz |
| dvfs | ✅ | 16 s | performance · 1000–2016 MHz (peak 2400) |
| network-iperf | ✅ | 188 s | end0 ↑938/↓941 (1GE) · wlan0 ↑42/↓36 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 3 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 141 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 53 s | power-cycle · up 25 s |

**Power** — min 2.2 W · avg 4.9 W · peak 11.5 W · 874 samples

```mermaid
xychart-beta
    title "Power — Banana Pi CM4IO 01"
    x-axis "sample" 1 --> 874
    y-axis "W" 2.0 --> 12.0
    line [5.0, 4.9, 4.0, 5.4, 4.6, 4.4, 3.0, 5.9, 5.0, 6.7, 4.8, 4.9, 4.8, 4.8, 4.7, 4.9, 5.5, 5.0, 4.9, 5.1, 5.6, 4.1, 4.7, 3.5, 5.5, 7.0, 5.0, 5.0, 5.0, 5.2, 4.8, 4.8, 4.7, 5.1, 5.1, 4.7, 5.3, 5.2, 4.6, 4.1]
```

### ✅ Banana Pi M2 Ultra 01

`bananapim2ultra` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 105 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 43 s | warm · up 25 s |
| kernel-switch | ✅ | 64 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 79 s | warm · 2/2 boots · up 24 s |
| hw-performance | ✅ | 31 s | AES 23 · mem 2100 · disk W 1 / R 42 MB/s · 57.6 °C · 1200 MHz |
| dvfs | ✅ | 26 s | ondemand · 720–1200 MHz (peak 1200) |
| network-iperf | ✅ | 99 s | end0 ↑823/↓941 (1GE) · wlan0 ↑30/↓36 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 190 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 79 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 31 s | AES 23 · mem 2100 · disk W 1 / R 42 MB/s · 57.9 °C · 1200 MHz |
| dvfs | ✅ | 29 s | ondemand · 720–1200 MHz (peak 1200) |
| network-iperf | ✅ | 106 s | end0 ↑817/↓941 (1GE) · wlan0 ↑28/↓33 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 185 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 43 s | warm · up 25 s |

### ✅ Banana Pi M2Pro 01

`bananapim2pro` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 49 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 142 s | power-cycle · up 104 s |
| kernel-switch | ✅ | 31 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 246 s | power-cycle · 2/2 boots · up 102 s |
| hw-performance | ✅ | 19 s | AES 981 · mem 5300 · disk W 37 / R 149 MB/s · 53.3 °C · 2100 MHz |
| dvfs | ✅ | 19 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 95 s | end0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 100 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 247 s | power-cycle · 2/2 boots · up 102 s |
| hw-performance | ✅ | 19 s | AES 981 · mem 5300 · disk W 37 / R 151 MB/s · 53.9 °C · 2100 MHz |
| dvfs | ✅ | 20 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 90 s | end0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 100 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 137 s | power-cycle · up 102 s |

**Power** — min 1.4 W · avg 2.9 W · peak 4.8 W · 1064 samples

```mermaid
xychart-beta
    title "Power — Banana Pi M2Pro 01"
    x-axis "sample" 1 --> 1064
    y-axis "W" 1.0 --> 5.0
    line [2.6, 3.5, 3.1, 2.8, 2.6, 2.6, 3.0, 3.0, 3.1, 2.6, 2.7, 2.5, 2.7, 2.6, 2.9, 3.7, 2.7, 2.8, 3.4, 3.4, 3.4, 3.3, 3.1, 2.6, 2.6, 2.2, 3.1, 2.6, 2.7, 3.5, 3.4, 2.7, 2.9, 3.5, 3.6, 3.4, 2.6, 3.1, 2.6, 2.7]
```

### ✅ Banana Pi M5 01

`bananapim5` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 72 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 172 s | warm · up 155 s |
| kernel-switch | ✅ | 47 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 320 s | warm · 2/2 boots · up 146 s |
| hw-performance | ✅ | 37 s | AES 980 · mem 5200 · disk W 10 / R 16 MB/s · 58.5 °C · 2100 MHz |
| dvfs | ✅ | 19 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 61 s | end0 ↑941/↓941 (1GE) · wlx000f13960190 ↑34/↓27 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 180 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 100 s | warm · 2/2 boots · up 21 s |
| hw-performance | ✅ | 38 s | AES 980 · mem 5300 · disk W 9 / R 15 MB/s · 60.9 °C · 2100 MHz |
| dvfs | ✅ | 21 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 66 s | end0 ↑941/↓941 (1GE) · wlx000f13960190 ↑31/↓4 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 169 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 131 s | warm · up 116 s |

### ✅ Banana Pi M7 01

`bananapim7` · **inplace** · image `26.11.0-trunk.174` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 30 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 44 s | power-cycle · up 15 s |
| kernel-switch | ✅ | 19 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 65 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 13 s | AES 1251 · mem 13800 · disk W 883 / R 1298 MB/s · 67.5 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ✅ | 51 s | enP2p33s0 ↑2353/↓2285 (2.5GE) · enP4p65s0 ↑2351/↓2346 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 54 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 233 s | power-cycle · 2/2 boots · up 97 s |
| hw-performance | ✅ | 13 s | AES 1245 · mem 10100 · disk W 927 / R 1544 MB/s · 73 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 90 s | enP2p33s0 ↑2346/↓2351 (2.5GE) · enP4p65s0 ↑1234/↓1894 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 47 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 235 s | power-cycle · 2/2 boots · up 101 s |
| hw-performance | ✅ | 14 s | AES 1246 · mem 5700 · disk W 890 / R 1562 MB/s · 74.8 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 29 s | enP2p33s0 ↑2352/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 41 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 45 s | power-cycle · up 15 s |

**Power** — min 0.7 W · avg 7.2 W · peak 13.7 W · 650 samples

```mermaid
xychart-beta
    title "Power — Banana Pi M7 01"
    x-axis "sample" 1 --> 650
    y-axis "W" 0.5 --> 14.0
    line [6.3, 6.9, 6.2, 7.0, 7.2, 6.0, 7.2, 7.6, 7.3, 6.6, 8.0, 6.8, 7.0, 6.8, 6.7, 6.7, 7.1, 6.8, 6.7, 7.0, 9.5, 7.7, 7.1, 7.0, 7.8, 8.3, 7.3, 7.4, 6.8, 6.7, 6.8, 7.2, 6.8, 6.8, 6.9, 8.7, 7.8, 8.5, 8.3, 6.9]
```

### ✅ Banana Pi R2 01

`bananapir2` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 85 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 71 s | power-cycle · up 36 s |
| kernel-switch | ✅ | 54 s | branch=current · family=mt7623 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mt7623 · kernel_before=6.18.68-current-mt7623 |
| reboot | ✅ | 106 s | power-cycle · 2/2 boots · up 34 s |
| hw-performance | ✅ | 34 s | AES 25 · mem 1600 · disk W 20 / R 22 MB/s · 55.9 °C · 1300 MHz |
| dvfs | ✅ | 28 s | ondemand · 98–1300 MHz (peak 1300) |
| network-iperf | ✅ | 35 s | lan2 ↑939/↓916 Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 6.18.68-current-mt7623 |
| kernel-switch | ✅ | 134 s | branch=edge · family=mt7623 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.2.15-edge-mt7623 · kernel_before=6.18.68-current-mt7623 |
| reboot | ✅ | 108 s | power-cycle · 2/2 boots · up 35 s |
| hw-performance | ✅ | 35 s | AES 25 · mem 1600 · disk W 1 / R 22 MB/s · 55.9 °C · 1300 MHz |
| dvfs | ✅ | 30 s | ondemand · 98–1300 MHz (peak 1300) |
| network-iperf | ✅ | 134 s | lan2 ↑912/↓928 Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.2.15-edge-mt7623 |
| kernel-switch | ✅ | 133 s | branch=current · family=mt7623 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mt7623 · kernel_before=7.2.15-edge-mt7623 |
| reboot | ✅ | 70 s | power-cycle · up 34 s |

**Power** — min 2.5 W · avg 5.2 W · peak 6.8 W · 839 samples

```mermaid
xychart-beta
    title "Power — Banana Pi R2 01"
    x-axis "sample" 1 --> 839
    y-axis "W" 2.0 --> 7.0
    line [5.0, 5.5, 5.5, 5.3, 4.1, 5.0, 5.4, 5.3, 4.2, 5.4, 4.1, 5.2, 5.3, 5.6, 5.2, 5.4, 5.4, 5.5, 5.4, 5.3, 5.4, 4.2, 5.7, 4.2, 5.8, 5.3, 5.6, 5.2, 5.0, 5.1, 4.9, 4.8, 5.5, 5.4, 5.6, 5.4, 5.4, 5.3, 4.5, 4.6]
```

### ✅ Banana Pi R3 Mini 01

`bananapir3mini` · **inplace** · image `26.11.0-trunk.174` · 7 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 52 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 70 s | power-cycle · up 36 s |
| kernel-switch | ✅ | 34 s | branch=current · family=filogic · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-filogic · kernel_before=6.18.68-current-filogic |
| reboot | ✅ | 109 s | power-cycle · 2/2 boots · up 36 s |
| hw-performance | ✅ | 15 s | AES 931 · mem 3200 · disk W 698 / R 671 MB/s · 64.8 °C · None MHz |
| dvfs | ➖ | 2 s | no cpufreq |
| network-iperf | ✅ | 316 s | eth0 ↑2349/↓2351 (2.5GE) · eth1 ↑2353/↓2259 (2.5GE) · wlan0 ↑40/↓38 (Wi-Fi 6) · wlan1 ↑358/↓204 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-filogic |

**Power** — min 0.9 W · avg 8.7 W · peak 12.2 W · 373 samples

```mermaid
xychart-beta
    title "Power — Banana Pi R3 Mini 01"
    x-axis "sample" 1 --> 373
    y-axis "W" 0.5 --> 12.5
    line [8.9, 10.0, 9.5, 9.2, 9.1, 8.3, 4.4, 7.1, 9.2, 10.1, 9.2, 9.0, 4.3, 8.4, 9.2, 4.4, 7.0, 9.0, 9.5, 9.3, 9.0, 8.8, 9.0, 8.9, 9.3, 8.9, 9.1, 8.9, 9.2, 9.2, 8.9, 9.3, 10.0, 9.3, 8.9, 9.1, 10.9, 9.0, 9.0, 9.4]
```

### ✅ BananaPi BPI-F3 01

`musepipro` · **inplace** · image `26.11.9` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 65 s | nightly · 26.11.9 → 26.11.9 |
| reboot | ✅ | 61 s | power-cycle · up 24 s |
| kernel-switch | ✅ | 43 s | branch=current · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-spacemit · kernel_before=6.18.68-current-spacemit |
| reboot | ✅ | 83 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 25 s | AES 40 · mem 3400 · disk W 16 / R 81 MB/s · 63 °C · 1800 MHz |
| dvfs | ✅ | 22 s | performance · 614–1800 MHz (peak 1800) |
| network-iperf | ✅ | 157 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑12/↓104 (Wi-Fi 6) · wlan1 ↑239/↓175 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.9 · 6.18.68-current-spacemit |
| kernel-switch | ✅ | 112 s | branch=edge · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.4.0-rc7-edge-spacemit · kernel_before=6.18.68-current-spacemit |
| reboot | ✅ | 248 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 23 s | AES 36 · mem 5800 · disk W 21 / R 81 MB/s · 53 °C · 1600 MHz |
| dvfs | ✅ | 25 s | performance · 614–1600 MHz (peak 1600) |
| network-iperf | ✅ | 150 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑236/↓234 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.9 · 7.4.0-rc7-edge-spacemit |
| kernel-switch | ✅ | 114 s | branch=current · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-spacemit · kernel_before=7.4.0-rc7-edge-spacemit |
| reboot | ✅ | 57 s | power-cycle · up 22 s |

**Power** — min 2.9 W · avg 5.7 W · peak 8.7 W · 924 samples

```mermaid
xychart-beta
    title "Power — BananaPi BPI-F3 01"
    x-axis "sample" 1 --> 924
    y-axis "W" 2.5 --> 9.0
    line [6.2, 6.5, 6.2, 5.0, 7.0, 6.4, 5.0, 5.4, 7.1, 6.7, 6.4, 5.8, 6.6, 6.8, 6.0, 6.2, 6.4, 6.6, 6.5, 6.0, 5.6, 4.9, 5.0, 4.8, 5.4, 4.9, 4.9, 5.2, 6.0, 5.4, 5.2, 5.1, 5.1, 5.4, 5.5, 5.3, 5.4, 5.4, 5.3, 4.8]
```

### ✅ BananaPi BPI-M4-Zero 01

`bananapim4zero` · **inplace** · image `26.11.0-trunk.174` · 4 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | — | — |
| reboot | ⏭️ | — | reboot |
| hw-performance | ✅ | 36 s | AES 660 · mem 3600 · disk W 19 / R 22 MB/s · 56 °C · 1416 MHz |
| dvfs | ✅ | 20 s | ondemand · 480–1416 MHz (peak 1416) |
| network-iperf | ✅ | 35 s | wlan0 ↑30/↓81 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |

### ✅ BananaPi W2 01

`bananapiw2` · **inplace** · image `26.11.0-trunk.174` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 60 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 60 s | power-cycle · up 24 s |
| kernel-switch | ✅ | 38 s | branch=current · family=realtek-rtd129x · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-realtek-rtd129x · kernel_before=6.18.68-current-realtek-rtd129x |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 21 s | AES 652 · mem 3600 · disk W 39 / R 125 MB/s · 66.8 °C · 1400 MHz |
| dvfs | ✅ | 21 s | schedutil · 300–1400 MHz (peak 1400) |
| network-iperf | ✅ | 473 s | eth0 ↑941/↓941 (1GE) · eth1 ↑939/↓942 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-realtek-rtd129x |

**Power** — min 1.1 W · avg 3.4 W · peak 5.6 W · 618 samples

```mermaid
xychart-beta
    title "Power — BananaPi W2 01"
    x-axis "sample" 1 --> 618
    y-axis "W" 1.0 --> 6.0
    line [3.3, 4.0, 3.9, 3.9, 3.5, 2.1, 4.1, 4.0, 3.6, 2.3, 4.1, 2.5, 3.6, 4.0, 4.4, 3.7, 3.2, 3.3, 3.3, 3.1, 3.3, 3.1, 3.2, 3.2, 3.3, 3.3, 3.1, 3.5, 3.1, 3.3, 3.3, 3.1, 3.2, 3.1, 3.3, 3.2, 3.2, 3.3, 3.2, 3.6]
```

### ✅ Cix-ACPI 01

`uefi-arm64` · **inplace** · image `26.11.9` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 302 s | nightly · 26.11.9 → 26.11.9 |
| reboot | ✅ | 44 s | warm · up 23 s |
| kernel-switch | ✅ | 17 s | branch=current · family=cix-p1 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-cix-p1 · kernel_before=6.18.68-current-cix-p1 |
| reboot | ✅ | 70 s | warm · 2/2 boots · up 19 s |
| hw-performance | ✅ | 16 s | AES 1396 · mem 14400 · disk W 244 / R 1364 MB/s · 45 °C · 2600 MHz |
| dvfs | ✅ | 18 s | schedutil · 800–2600 MHz (peak 2600) |
| network-iperf | ✅ | 294 s | enp1s0 ↑6437/↓3023 (10GE) · enp49s0 ↑7042/↓6110 (10GE) · wlp97s0 ↑617/↓409 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.9 · 6.18.68-current-cix-p1 |
| kernel-switch | ✅ | 321 s | branch=edge · family=cix-p1 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-cix-p1 · kernel_before=6.18.68-current-cix-p1 |
| reboot | ✅ | 75 s | warm · 2/2 boots · up 20 s |
| hw-performance | ✅ | 17 s | AES 1411 · mem 12600 · disk W 1000 / R 1444 MB/s · 45 °C · 2600 MHz |
| dvfs | ✅ | 21 s | schedutil · 800–2600 MHz (peak 2600) |
| network-iperf | ✅ | 114 s | enp1s0 ↑7547/↓7400 (10GE) · enp49s0 ↑6205/↓3011 (10GE) · wlp97s0 ↑763/↓526 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.9 · 7.3.9-edge-cix-p1 |
| kernel-switch | ✅ | 272 s | branch=current · family=cix-p1 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-cix-p1 · kernel_before=7.3.9-edge-cix-p1 |
| reboot | ✅ | 44 s | warm · up 22 s |

### ✅ Cubieboard 1 01

`cubieboard` · **inplace** · image `26.11.0-trunk.174` · 15 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 35 s | — |
| reboot | ✅ | 88 s | power-cycle · up 51 s |
| kernel-switch | ✅ | 100 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 153 s | power-cycle · 2/2 boots · up 49 s |
| hw-performance | ✅ | 55 s | AES 27 · mem 1200 · disk W 11 / R 22 MB/s · 41.6 °C · 1008 MHz |
| dvfs | ✅ | 39 s | ondemand · 624–1008 MHz (peak 1008) |
| network-iperf | ✅ | 150 s | end0 ↑91/↓94 (10/100ME) Mbps |
| store-versions | ✅ | 9 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 777 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 159 s | power-cycle · 2/2 boots · up 52 s |
| hw-performance | ✅ | 59 s | AES 31 · mem 1200 · disk W 7 / R 22 MB/s · 41.6 °C · 1008 MHz |
| dvfs | ✅ | 40 s | ondemand · 624–1008 MHz (peak 1008) |
| network-iperf | ✅ | 48 s | end0 ↑91/↓94 (10/100ME) Mbps |
| store-versions | ✅ | 9 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 729 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 91 s | power-cycle · up 54 s |

### ✅ Cubieboard 4 01

`cubieboard4` · **inplace** · image `26.11.9` · 4 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | — | — |
| reboot | ⏭️ | — | reboot |
| hw-performance | ✅ | 34 s | AES 43 · mem 3800 · disk W 25 / R 64 MB/s · 47.8 °C · 1200 MHz |
| dvfs | ✅ | 32 s | ondemand · 480–1200 MHz (peak 1200) |
| network-iperf | ✅ | 73 s | end0 ↑935/↓940 (1GE) · wlan0 ↑17/↓16 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.9 · 6.18.67-current-sunxi |

### ✅ Cubietruck 01

`cubietruck` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 128 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 63 s | warm · up 41 s |
| kernel-switch | ✅ | 85 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 117 s | warm · 2/2 boots · up 40 s |
| hw-performance | ✅ | 45 s | AES 19 · mem 1600 · disk W 14 / R 22 MB/s · 53.2 °C · 960 MHz |
| dvfs | ✅ | 35 s | ondemand · 528–960 MHz (peak 960) |
| network-iperf | ✅ | 295 s | end0 ↑721/↓841 (1GE) · wlan0 ↑18/↓26 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 221 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 121 s | warm · 2/2 boots · up 44 s |
| hw-performance | ✅ | 46 s | AES 19 · mem 1600 · disk W 15 / R 22 MB/s · 54.3 °C · 960 MHz |
| dvfs | ✅ | 38 s | ondemand · 528–960 MHz (peak 960) |
| network-iperf | ✅ | 94 s | end0 ↑656/↓930 (1GE) · wlan0 ↑18/↓22 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 217 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 63 s | warm · up 42 s |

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
| upgrade | ✅ | 30 s | nightly · 26.11.0-trunk.122 → 26.11.0-trunk.122 |
| reboot | ✅ | 142 s | power-cycle · up 106 s |
| kernel-switch | ✅ | 17 s | branch=vendor · family=qcs6490 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.0.11-vendor-qcs6490 · kernel_before=7.0.11-vendor-qcs6490 |
| reboot | ✅ | 250 s | power-cycle · 2/2 boots · up 106 s |
| hw-performance | ✅ | 13 s | AES 1525 · mem 15700 · disk W 236 / R 1070 MB/s · 77.1 °C · 1958 MHz |
| dvfs | ✅ | 14 s | ondemand · 300–1958 MHz (peak 2707) |
| network-iperf | ✅ | 55 s | enp1s0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.122 · 7.0.11-vendor-qcs6490 |

**Power** — min 1.1 W · avg 2.1 W · peak 6.6 W · 427 samples

```mermaid
xychart-beta
    title "Power — Dragon Q6A 01"
    x-axis "sample" 1 --> 427
    y-axis "W" 1.0 --> 7.0
    line [1.7, 1.7, 2.2, 3.2, 1.7, 2.1, 2.5, 2.5, 1.7, 1.8, 1.8, 1.7, 1.7, 1.7, 2.7, 2.3, 2.7, 2.1, 1.7, 1.7, 1.9, 1.7, 1.9, 1.7, 1.7, 1.6, 3.5, 2.0, 1.7, 1.9, 2.0, 1.8, 1.7, 2.2, 2.9, 4.3, 2.2, 1.7, 2.0, 2.2]
```

### ✅ Espressobin 01

`espressobin` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 111 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 74 s | power-cycle · up 41 s |
| kernel-switch | ✅ | 72 s | branch=current · family=mvebu64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mvebu64 · kernel_before=6.18.68-current-mvebu64 |
| reboot | ✅ | 133 s | power-cycle · 2/2 boots · up 44 s |
| hw-performance | ✅ | 32 s | AES 371 · mem 2000 · disk W 16 / R 140 MB/s · None °C · 800 MHz |
| dvfs | ✅ | 31 s | ondemand · 200–800 MHz (peak 800) |
| network-iperf | ✅ | 81 s | lan0 ↑925/↓728 (1GE) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 6.18.68-current-mvebu64 |
| kernel-switch | ✅ | 365 s | branch=edge · family=mvebu64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-mvebu64 · kernel_before=6.18.68-current-mvebu64 |
| reboot | ✅ | 126 s | power-cycle · 2/2 boots · up 42 s |
| hw-performance | ✅ | 39 s | AES 370 · mem 2000 · disk W 6 / R 128 MB/s · None °C · 800 MHz |
| dvfs | ✅ | 33 s | ondemand · 200–800 MHz (peak 800) |
| network-iperf | ✅ | 41 s | lan0 ↑891/↓903 (1GE) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 7.3.9-edge-mvebu64 |
| kernel-switch | ✅ | 355 s | branch=current · family=mvebu64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mvebu64 · kernel_before=7.3.9-edge-mvebu64 |
| reboot | ✅ | 73 s | power-cycle · up 41 s |

### ✅ Helios4 01

`helios4` · **inplace** · image `26.11.0-trunk.174` · 14 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 52 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 118 s | warm · up 103 s |
| kernel-switch | ✅ | 32 s | branch=current · family=mvebu · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mvebu · kernel_before=6.18.68-current-mvebu |
| reboot | ✅ | 231 s | warm · 2/2 boots · up 102 s |
| hw-performance | ✅ | 26 s | AES 43 · mem 3700 · disk W 21 / R 23 MB/s · 62.7 °C · None MHz |
| dvfs | ➖ | 2 s | no cpufreq |
| network-iperf | ✅ | 33 s | end1 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-mvebu |
| kernel-switch | ✅ | 96 s | branch=edge · family=mvebu · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-mvebu · kernel_before=6.18.68-current-mvebu |
| reboot | ✅ | 229 s | warm · 2/2 boots · up 101 s |
| hw-performance | ✅ | 27 s | AES 43 · mem 3700 · disk W 21 / R 23 MB/s · 63.7 °C · None MHz |
| dvfs | ➖ | 2 s | no cpufreq |
| network-iperf | ✅ | 29 s | end1 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-mvebu |
| kernel-switch | ✅ | 93 s | branch=current · family=mvebu · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-mvebu · kernel_before=7.3.9-edge-mvebu |
| reboot | ✅ | 119 s | warm · up 103 s |

### ✅ K3 Pico-ITX 01

`k3picoitx` · **inplace** · image `26.11.0-trunk.174` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 34 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 47 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 19 s | branch=legacy · family=spacemit-k3 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.3-legacy-spacemit-k3 · kernel_before=6.18.3-legacy-spacemit-k3 |
| reboot | ✅ | 103 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 13 s | AES 778 · mem 5100 · disk W 1327 / R 867 MB/s · 46 °C · 2150 MHz |
| dvfs | ✅ | 15 s | performance · 614–2150 MHz (peak 2150) |
| network-iperf | ✅ | 325 s | eth0 ↑941/↓941 (1GE) · eth1 ↑7014/↓4827 (10GE) · wlan0 ↑1/↓8 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.3-legacy-spacemit-k3 |

### ✅ MusePi Pro 01

`musepipro` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 83 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 59 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 47 s | branch=current · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-spacemit · kernel_before=6.18.68-current-spacemit |
| reboot | ✅ | 93 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 20 s | AES 41 · mem 3400 · disk W 60 / R 80 MB/s · 66 °C · 1800 MHz |
| dvfs | ✅ | 19 s | performance · 614–1800 MHz (peak 1800) |
| network-iperf | ✅ | 62 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑100/↓77 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-spacemit |
| kernel-switch | ✅ | 330 s | branch=edge · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.4.0-rc7-edge-spacemit · kernel_before=6.18.68-current-spacemit |
| reboot | ✅ | 252 s | power-cycle · 2/2 boots · up 104 s |
| hw-performance | ✅ | 19 s | AES 36 · mem 5800 · disk W 60 / R 81 MB/s · 57 °C · 1600 MHz |
| dvfs | ✅ | 21 s | performance · 614–1600 MHz (peak 1600) |
| network-iperf | ✅ | 32 s | eth0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.4.0-rc7-edge-spacemit |
| kernel-switch | ✅ | 345 s | branch=current · family=spacemit · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-spacemit · kernel_before=7.4.0-rc7-edge-spacemit |
| reboot | ✅ | 61 s | power-cycle · up 24 s |

**Power** — min 0.8 W · avg 4.1 W · peak 9.0 W · 1141 samples

```mermaid
xychart-beta
    title "Power — MusePi Pro 01"
    x-axis "sample" 1 --> 1141
    y-axis "W" 0.5 --> 9.5
    line [4.5, 4.7, 4.6, 4.5, 4.9, 3.4, 4.2, 4.3, 5.2, 5.0, 5.1, 5.2, 4.9, 4.9, 5.5, 6.7, 5.2, 5.3, 5.2, 5.0, 3.8, 2.9, 2.7, 3.0, 3.1, 2.6, 2.8, 3.3, 3.2, 3.0, 3.1, 3.1, 3.4, 4.1, 4.0, 3.3, 3.4, 3.1, 2.9, 3.1]
```

### ✅ NanoPC T6 Plus 01

`friendlyelec-rk3588` · **inplace** · image `26.11.0-trunk.174` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 30 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 58 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 19 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 77 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 14 s | AES 1326 · mem 14600 · disk W 185 / R 266 MB/s · 43.5 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2400) |
| network-iperf | ✅ | 82 s | lan1 ↑2300/↓2352 (2.5GE) · lan2 ↑2348/↓2353 (2.5GE) · wlP3p49s0 ↑319/↓197 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 60 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 250 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 15 s | AES 1325 · mem 10600 · disk W 167 / R 261 MB/s · 45.3 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 50 s | lan1 ↑2353/↓2354 (2.5GE) · lan2 ↑2351/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 49 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 240 s | power-cycle · 2/2 boots · up 104 s |
| hw-performance | ✅ | 14 s | AES 1324 · mem 8500 · disk W 174 / R 302 MB/s · 46.2 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 102 s | lan1 ↑2352/↓2354 (2.5GE) · lan2 ↑2347/↓2353 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 44 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 50 s | power-cycle · up 23 s |

**Power** — min 2.9 W · avg 5.3 W · peak 11.0 W · 720 samples

```mermaid
xychart-beta
    title "Power — NanoPC T6 Plus 01"
    x-axis "sample" 1 --> 720
    y-axis "W" 2.5 --> 11.5
    line [4.5, 4.8, 4.5, 4.9, 4.3, 4.4, 6.0, 5.0, 5.1, 5.3, 5.2, 5.2, 4.7, 5.3, 5.2, 5.2, 4.8, 5.5, 5.2, 5.2, 7.0, 6.1, 6.1, 6.1, 6.2, 4.8, 5.2, 5.2, 4.9, 4.9, 5.2, 5.2, 5.7, 7.3, 5.2, 5.5, 6.0, 5.9, 6.0, 4.6]
```

### ✅ NanoPi Fire3 01

`nanopifire3` · **inplace** · image `26.11.0-trunk.174` · 7 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 114 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 86 s | power-cycle · up 47 s |
| kernel-switch | ✅ | 67 s | branch=edge · family=s5p6818 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-s5p6818 · kernel_before=7.3.9-edge-s5p6818 |
| reboot | ✅ | 127 s | power-cycle · 2/2 boots · up 42 s |
| hw-performance | ✅ | 33 s | AES 370 · mem 2000 · disk W 19 / R 22 MB/s · 70 °C · None MHz |
| dvfs | ➖ | 3 s | no cpufreq |
| network-iperf | ✅ | 94 s | eth0 ↑94/↓94 (10/100ME) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-s5p6818 |

**Power** — min 1.9 W · avg 3.0 W · peak 3.9 W · 427 samples

```mermaid
xychart-beta
    title "Power — NanoPi Fire3 01"
    x-axis "sample" 1 --> 427
    y-axis "W" 1.5 --> 4.0
    line [2.6, 3.0, 3.0, 3.0, 3.1, 2.9, 3.0, 3.1, 3.0, 3.1, 2.9, 2.8, 2.8, 2.8, 3.4, 3.4, 3.2, 3.1, 3.0, 3.0, 3.0, 2.8, 2.9, 3.2, 3.6, 3.2, 2.4, 2.7, 3.4, 3.4, 3.0, 3.0, 3.0, 2.8, 2.6, 2.7, 2.7, 2.6, 2.7, 2.8]
```

### ✅ NanoPi K2 01

`nanopik2-s905` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 61 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 45 s | warm · up 29 s |
| kernel-switch | ✅ | 41 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 65 s | warm · 2/2 boots · up 19 s |
| hw-performance | ✅ | 33 s | AES 51 · mem 3800 · disk W 7 / R 40 MB/s · 65 °C · 2016 MHz |
| dvfs | ✅ | 20 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 91 s | end0 ↑935/↓941 (1GE) · wlan0 ↑13/↓17 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 171 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 70 s | warm · 2/2 boots · up 23 s |
| hw-performance | ✅ | 32 s | AES 51 · mem 3700 · disk W 8 / R 40 MB/s · 66 °C · 2016 MHz |
| dvfs | ✅ | 22 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 248 s | end0 ↑935/↓941 (1GE) · wlan0 ↑13/↓16 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 174 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 35 s | warm · up 19 s |

### ✅ NanoPi M4 03

`nanopim4` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 45 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 58 s | power-cycle · up 19 s |
| kernel-switch | ✅ | 32 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 32 s | AES 1015 · mem 6500 · disk W 9 / R 1 MB/s · 38.1 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 240 s | end0 ↑941/↓941 (1GE) · wlan0 ↑48/↓93 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 151 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 33 s | AES 1020 · mem 6600 · disk W 9 / R 61 MB/s · 39.4 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 90 s | end0 ↑940/↓941 (1GE) · wlan0 ↑43/↓87 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 144 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 51 s | power-cycle · up 18 s |

**Power** — min 1.3 W · avg 4.3 W · peak 8.6 W · 857 samples

```mermaid
xychart-beta
    title "Power — NanoPi M4 03"
    x-axis "sample" 1 --> 857
    y-axis "W" 1.0 --> 9.0
    line [4.0, 5.1, 3.9, 3.6, 5.4, 3.8, 4.6, 3.8, 4.8, 5.4, 4.0, 3.8, 3.7, 3.9, 3.9, 3.7, 4.2, 3.7, 5.1, 4.4, 4.2, 4.1, 4.2, 4.8, 4.8, 4.3, 3.7, 5.2, 4.1, 5.1, 4.2, 4.2, 5.2, 4.7, 4.3, 4.1, 4.3, 4.9, 4.5, 3.6]
```

### ✅ NanoPi M4V2 01

`nanopim4v2` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 40 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 51 s | power-cycle · up 18 s |
| kernel-switch | ✅ | 27 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 18 s |
| hw-performance | ✅ | 18 s | AES 1018 · mem 6500 · disk W 104 / R 156 MB/s · 47.5 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 215 s | end0 ↑939/↓941 (1GE) · wlan0 ↑105/↓129 (Wi-Fi 5) · wlx803f5d16af63 ↑57/↓138 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 81 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 18 s |
| hw-performance | ✅ | 18 s | AES 1016 · mem 6500 · disk W 101 / R 154 MB/s · 47.5 °C · 1416 MHz |
| dvfs | ✅ | 22 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 181 s | end0 ↑940/↓941 (1GE) · wlan0 ↑131/↓114 (Wi-Fi 5) · wlx803f5d16af63 ↑127/↓204 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 78 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 51 s | power-cycle · up 18 s |

**Power** — min 1.6 W · avg 6.3 W · peak 12.4 W · 764 samples

```mermaid
xychart-beta
    title "Power — NanoPi M4V2 01"
    x-axis "sample" 1 --> 764
    y-axis "W" 1.5 --> 12.5
    line [5.5, 7.2, 6.1, 4.7, 7.5, 5.2, 6.4, 4.8, 8.4, 8.2, 6.5, 6.7, 5.7, 5.2, 5.4, 5.4, 5.5, 5.6, 6.6, 6.4, 7.7, 7.3, 5.8, 6.7, 4.5, 7.8, 8.2, 6.7, 5.5, 6.2, 6.8, 5.9, 5.5, 6.0, 7.6, 6.8, 7.0, 7.4, 6.3, 5.5]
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

`friendlyelec-rk3588` · **inplace** · image `26.11.0-trunk.174` · 19 ✅ · 3 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 38 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 141 s | power-cycle · up 105 s |
| kernel-switch | ✅ | 22 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 243 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 17 s | AES 1304 · mem 15700 · disk W 49 / R 77 MB/s · 53.6 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2304) |
| network-iperf | ❌ | 490 s | eth0 ↑941/↓941 (1GE) · wlP3p49s0 ↑0/↓0 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 119 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 251 s | power-cycle · 2/2 boots · up 106 s |
| hw-performance | ✅ | 18 s | AES 1240 · mem 10100 · disk W 49 / R 56 MB/s · 61 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ❌ | 462 s | eth0 ↑940/↓941 (1GE) · wlP3p49s0 ↑0/↓0 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 81 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 251 s | power-cycle · 2/2 boots · up 104 s |
| hw-performance | ✅ | 18 s | AES 1240 · mem 7900 · disk W 48 / R 56 MB/s · 61 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ❌ | 460 s | eth0 ↑941/↓941 (1GE) · wlP3p49s0 ↑0/↓0 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 72 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 133 s | power-cycle · up 104 s |

**Power** — min 0.6 W · avg 3.8 W · peak 12.4 W · 2304 samples

```mermaid
xychart-beta
    title "Power — Nanopi M6 V2 01"
    x-axis "sample" 1 --> 2304
    y-axis "W" 0.5 --> 12.5
    line [3.7, 2.8, 2.7, 3.2, 3.3, 3.1, 4.7, 3.3, 3.4, 3.2, 3.2, 3.3, 3.1, 4.2, 4.1, 4.0, 4.0, 4.0, 4.6, 4.4, 3.9, 3.9, 4.1, 3.8, 4.1, 4.2, 4.7, 4.3, 3.5, 4.0, 5.8, 4.0, 3.9, 3.9, 3.9, 3.9, 3.9, 4.5, 3.8, 3.0]
```

### ✅ NanoPi Neo 2 Black 01

`nanopineo2black` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 80 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 60 s | power-cycle · up 20 s |
| kernel-switch | ✅ | 55 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 26 s | AES 380 · mem 2100 · disk W 42 / R 44 MB/s · 92.5 °C · 1368 MHz |
| dvfs | ✅ | 26 s | ondemand · 480–816 MHz (peak 960) |
| network-iperf | ✅ | 70 s | end0 ↑837/↓933 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 148 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 87 s | power-cycle · 2/2 boots · up 21 s |
| hw-performance | ✅ | 27 s | AES 379 · mem 2100 · disk W 42 / R 43 MB/s · 95.4 °C · 1368 MHz |
| dvfs | ✅ | 30 s | ondemand · 480–816 MHz (peak 816) |
| network-iperf | ✅ | 69 s | end0 ↑887/↓941 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 153 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 59 s | power-cycle · up 23 s |

**Power** — min 1.8 W · avg 3.3 W · peak 4.5 W · 783 samples

```mermaid
xychart-beta
    title "Power — NanoPi Neo 2 Black 01"
    x-axis "sample" 1 --> 783
    y-axis "W" 1.5 --> 5.0
    line [3.0, 3.6, 3.4, 3.4, 2.8, 3.6, 3.5, 3.2, 3.1, 3.6, 2.9, 3.9, 3.4, 3.4, 3.0, 2.8, 3.5, 3.4, 3.4, 3.3, 3.2, 3.3, 3.2, 3.4, 3.6, 3.5, 3.6, 3.4, 3.2, 3.2, 2.7, 3.6, 3.4, 3.3, 3.4, 3.3, 3.4, 3.4, 2.9, 3.6]
```

### ✅ NanoPi Neo 3 01

`nanopineo3` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 85 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 64 s | power-cycle · up 27 s |
| kernel-switch | ✅ | 58 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 100 s | power-cycle · 2/2 boots · up 28 s |
| hw-performance | ✅ | 27 s | AES 594 · mem 2300 · disk W 52 / R 62 MB/s · 80.4 °C · 1296 MHz |
| dvfs | ✅ | 28 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 261 s | end0 ↑916/↓938 (1GE) · wlx7cdd905518f9 ↑34/↓31 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 178 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 99 s | power-cycle · 2/2 boots · up 27 s |
| hw-performance | ✅ | 28 s | AES 598 · mem 2300 · disk W 34 / R 62 MB/s · 83.5 °C · 1296 MHz |
| dvfs | ✅ | 31 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 238 s | end0 ↑896/↓940 (1GE) · wlx7cdd905518f9 ↑30/↓29 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 174 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 63 s | power-cycle · up 27 s |

**Power** — min 1.6 W · avg 4.5 W · peak 5.7 W · 1144 samples

```mermaid
xychart-beta
    title "Power — NanoPi Neo 3 01"
    x-axis "sample" 1 --> 1144
    y-axis "W" 1.5 --> 6.0
    line [4.4, 4.7, 4.3, 4.3, 4.8, 4.6, 4.4, 4.2, 4.9, 4.9, 4.7, 4.0, 4.1, 4.1, 4.4, 4.0, 4.0, 4.5, 4.7, 4.9, 4.7, 4.7, 4.5, 4.7, 4.1, 4.9, 4.7, 4.7, 4.1, 4.1, 4.1, 4.2, 3.9, 4.6, 4.7, 5.0, 4.9, 4.6, 4.3, 4.3]
```

### ✅ NanoPi R3S LTS 01

`nanopi-r3s-lts` · **inplace** · image `26.11.0-trunk.174` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 56 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 49 s | power-cycle · up 16 s |
| kernel-switch | ✅ | 33 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 70 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 17 s | AES 907 · mem 5000 · disk W 149 / R 167 MB/s · 48.3 °C · 1800 MHz |
| dvfs | ✅ | 20 s | ondemand · 408–1800 MHz (peak 1800) |
| network-iperf | ✅ | 229 s | lan ↑941/↓941 (1GE) · wan ↑941/↓941 (1GE) · wlx0087422045f0 ↑13/↓29 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |

### ✅ NanoPi R6S 01

`nanopi-r6s` · **inplace** · image `26.11.0-trunk.83` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 27 s | nightly · 26.11.0-trunk.83 → 26.11.0-trunk.83 |
| reboot | ✅ | 41 s | power-cycle · up 15 s |
| kernel-switch | ✅ | 19 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 74 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 14 s | AES 1275 · mem 14200 · disk W 212 / R 274 MB/s · 42.5 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ✅ | 304 s | lan2 ↑940/↓941 (1GE) · wan ↑2345/↓2310 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.83 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 56 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 69 s | power-cycle · 2/2 boots · up 15 s |
| hw-performance | ✅ | 15 s | AES 1267 · mem 10200 · disk W 149 / R 150 MB/s · 43.5 °C · 1800 MHz |
| dvfs | ✅ | 14 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 52 s | lan2 ↑940/↓941 (1GE) · wan ↑2351/↓2294 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.83 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 50 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 66 s | power-cycle · 2/2 boots · up 14 s |
| hw-performance | ✅ | 15 s | AES 1273 · mem 8100 · disk W 151 / R 160 MB/s · 43.5 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 193 s | lan2 ↑941/↓941 (1GE) · wan ↑2349/↓2322 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.83 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 42 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 49 s | power-cycle · up 15 s |

**Power** — min 2.6 W · avg 3.7 W · peak 9.6 W · 868 samples

```mermaid
xychart-beta
    title "Power — NanoPi R6S 01"
    x-axis "sample" 1 --> 868
    y-axis "W" 2.5 --> 10.0
    line [3.9, 3.2, 4.2, 3.7, 3.6, 4.5, 4.7, 3.0, 3.0, 2.8, 2.9, 2.9, 2.9, 3.0, 3.0, 3.2, 3.0, 3.6, 4.0, 4.0, 4.2, 4.4, 5.2, 3.9, 4.4, 3.8, 4.2, 3.6, 3.7, 6.0, 3.6, 3.3, 3.2, 3.3, 3.2, 3.4, 4.3, 4.0, 4.4, 3.3]
```

### ✅ NanoPi R76S 01

`nanopi-r76s` · **inplace** · image `26.11.3` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 92 s | nightly · 26.11.9 → 26.11.9 |
| reboot | ✅ | 69 s | power-cycle · up 33 s |
| kernel-switch | ✅ | 97 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 238 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 18 s | AES 1270 · mem 7200 · disk W 68 / R 77 MB/s · 46.2 °C · 2016 MHz |
| dvfs | ✅ | 18 s | ondemand · 2016–2016 MHz (peak 2208) |
| network-iperf | ✅ | 444 s | lan ↑2322/↓2340 · wan ↑2332/↓2349 · wlan0 ↑41/↓90 (Wi-Fi 5) · wlxe0e1a933de37 ↑192/↓216 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.9 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 126 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 104 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 17 s | AES 1306 · mem 8800 · disk W 65 / R 69 MB/s · 47.2 °C · 2016 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–2016 MHz (peak 2208) |
| network-iperf | ✅ | 220 s | end0 ↑2352/↓2354 (2.5GE) · end1 ↑2350/↓2295 (2.5GE) · wlan0 ↑96/↓142 (Wi-Fi 5) · wlxe0e1a933de37 ↑30/↓147 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.9 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 80 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 72 s | power-cycle · up 29 s |

**Power** — min 0.6 W · avg 4.3 W · peak 9.0 W · 932 samples

```mermaid
xychart-beta
    title "Power — NanoPi R76S 01"
    x-axis "sample" 1 --> 932
    y-axis "W" 0.5 --> 9.5
    line [4.7, 4.9, 4.4, 3.1, 4.6, 4.9, 3.7, 3.3, 3.5, 3.5, 3.4, 2.9, 4.4, 5.2, 4.2, 4.1, 4.9, 4.2, 4.2, 4.2, 4.3, 4.8, 4.3, 4.5, 5.2, 5.2, 5.0, 4.8, 4.1, 3.2, 4.3, 5.4, 4.5, 4.5, 4.4, 4.4, 4.7, 4.9, 4.7, 3.0]
```

### ✅ Odroid C2 01

`odroidc2` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 56 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 33 s | warm · up 17 s |
| kernel-switch | ✅ | 37 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 60 s | warm · 2/2 boots · up 17 s |
| hw-performance | ✅ | 21 s | AES 51 · mem 3500 · disk W 33 / R 151 MB/s · 48 °C · 1536 MHz |
| dvfs | ✅ | 20 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 183 s | end0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 117 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 62 s | warm · 2/2 boots · up 16 s |
| hw-performance | ✅ | 21 s | AES 51 · mem 3500 · disk W 33 / R 153 MB/s · 49 °C · 1536 MHz |
| dvfs | ✅ | 22 s | ondemand · 500–1536 MHz (peak 1536) |
| network-iperf | ✅ | 120 s | end0 ↑940/↓941 (1GE) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 115 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 32 s | warm · up 16 s |

### ✅ Odroid C4 01

`odroidc4` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 44 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 48 s | power-cycle · up 16 s |
| kernel-switch | ✅ | 34 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 69 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 21 s | AES 980 · mem 5300 · disk W 31 / R 80 MB/s · 49.1 °C · 2100 MHz |
| dvfs | ✅ | 18 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 169 s | end0 ↑941/↓941 (1GE) · wlx24050fdd332b ↑116/↓122 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 111 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 76 s | power-cycle · 2/2 boots · up 16 s |
| hw-performance | ✅ | 21 s | AES 980 · mem 5200 · disk W 30 / R 78 MB/s · 50 °C · 2100 MHz |
| dvfs | ✅ | 20 s | ondemand · 1000–2100 MHz (peak 2100) |
| network-iperf | ✅ | 146 s | end0 ↑941/↓941 (1GE) · wlx24050fdd332b ↑117/↓97 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 111 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 48 s | power-cycle · up 17 s |

### ✅ Odroid M1 01

`odroidm1` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 48 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 59 s | power-cycle · up 23 s |
| kernel-switch | ✅ | 30 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 86 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 15 s | AES 913 · mem 5000 · disk W 1033 / R 1062 MB/s · 38.3 °C · 1992 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1992 MHz (peak 1992) |
| network-iperf | ✅ | 29 s | eth0 ↑540/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 89 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 83 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 15 s | AES 910 · mem 5000 · disk W 1029 / R 1020 MB/s · 38.9 °C · 1992 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1992 MHz (peak 1992) |
| network-iperf | ✅ | 62 s | eth0 ↑941/↓941 (1GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 90 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 57 s | power-cycle · up 19 s |

**Power** — min 2.0 W · avg 6.0 W · peak 10.8 W · 538 samples

```mermaid
xychart-beta
    title "Power — Odroid M1 01"
    x-axis "sample" 1 --> 538
    y-axis "W" 1.5 --> 11.0
    line [5.5, 6.4, 5.7, 5.8, 5.8, 6.2, 7.0, 5.4, 7.6, 7.3, 4.2, 7.1, 5.4, 5.7, 5.3, 5.2, 6.2, 7.5, 7.7, 5.5, 5.5, 5.2, 5.7, 5.5, 5.1, 6.9, 6.1, 5.9, 5.2, 4.4, 5.0, 5.5, 6.2, 6.8, 8.2, 6.5, 6.4, 5.8, 6.2, 7.4]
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
| upgrade | ⏭️ | 20 s | — |
| reboot | ✅ | 62 s | power-cycle · up 30 s |
| kernel-switch | ✅ | 36 s | branch=current · family=sunxi64 · installed=26.8.0-trunk.61 · boot_image=/boot/vmlinuz-6.18.33-current-sunxi64 · kernel_before=6.18.33-current-sunxi64 |
| reboot | ✅ | 311 s | power-cycle · 1/2 boots · up 25 s |
| hw-performance | ✅ | 27 s | AES 839 · mem 4600 · disk W 20 / R 23 MB/s · 49.1 °C · 1800 MHz |
| dvfs | ✅ | 18 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 55 s | end0 ↑917/↓942 (1GE) · wlan0 ↑20/↓36 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.58 · 6.18.33-current-sunxi64 |
| kernel-switch | ✅ | 100 s | branch=edge · family=sunxi64 · installed=26.8.0-trunk.61 · boot_image=/boot/vmlinuz-7.0.10-edge-sunxi64 · kernel_before=6.18.33-current-sunxi64 |
| reboot | ✅ | 316 s | power-cycle · 1/2 boots · up 23 s |
| hw-performance | ✅ | 28 s | AES 839 · mem 4600 · disk W 21 / R 23 MB/s · 49.8 °C · 1800 MHz |
| dvfs | ✅ | 18 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 87 s | end0 ↑917/↓941 (1GE) · wlan0 ↑6/↓40 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.58 · 7.0.10-edge-sunxi64 |
| kernel-switch | ✅ | 97 s | branch=current · family=sunxi64 · installed=26.8.0-trunk.61 · boot_image=/boot/vmlinuz-6.18.33-current-sunxi64 · kernel_before=7.0.10-edge-sunxi64 |
| reboot | ✅ | 55 s | power-cycle · up 23 s |

### ✅ Orange Pi 4 02

`orangepi4` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 40 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 55 s | power-cycle · up 18 s |
| kernel-switch | ✅ | 27 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 75 s | power-cycle · 2/2 boots · up 17 s |
| hw-performance | ✅ | 20 s | AES 1018 · mem 6400 · disk W 54 / R 256 MB/s · 61.2 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 148 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑56/↓149 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 81 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 84 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 19 s | AES 1018 · mem 6600 · disk W 54 / R 258 MB/s · 64.4 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 66 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑53/↓137 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 84 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 53 s | power-cycle · up 17 s |

**Power** — min 0.8 W · avg 6.5 W · peak 13.4 W · 633 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 4 02"
    x-axis "sample" 1 --> 633
    y-axis "W" 0.5 --> 13.5
    line [6.2, 7.6, 6.2, 3.0, 6.7, 7.0, 6.0, 8.4, 5.0, 6.7, 6.7, 7.5, 5.5, 5.4, 5.3, 5.7, 5.9, 6.3, 6.6, 6.2, 8.6, 6.8, 7.4, 6.9, 6.5, 5.9, 5.8, 6.6, 8.0, 8.7, 6.7, 6.6, 6.9, 6.9, 7.3, 7.1, 7.8, 6.9, 3.9, 5.7]
```

### ✅ Orange Pi 4 LTS 01

`orangepi4-lts` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 41 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 59 s | power-cycle · up 20 s |
| kernel-switch | ✅ | 28 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 79 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 21 s | AES 1016 · mem 6500 · disk W 46 / R 61 MB/s · 60 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 95 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑35/↓35 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 106 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 84 s | power-cycle · 2/2 boots · up 19 s |
| hw-performance | ✅ | 21 s | AES 1017 · mem 6600 · disk W 48 / R 61 MB/s · 63.1 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 58 s | eth0 ↑940/↓941 (1GE) · wlan0 ↑29/↓31 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 97 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 61 s | power-cycle · up 23 s |

**Power** — min 0.7 W · avg 5.6 W · peak 13.7 W · 629 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 4 LTS 01"
    x-axis "sample" 1 --> 629
    y-axis "W" 0.5 --> 14.0
    line [4.9, 6.2, 4.7, 2.7, 6.6, 6.7, 5.1, 6.1, 5.4, 4.6, 6.7, 7.9, 5.0, 4.1, 5.1, 5.2, 5.3, 5.1, 6.4, 7.4, 5.2, 6.1, 6.0, 5.1, 6.5, 2.6, 5.9, 6.0, 7.2, 5.7, 5.4, 6.1, 6.3, 6.5, 5.9, 6.0, 6.6, 5.1, 4.6, 5.5]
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

`orangepi5-plus` · **inplace** · image `26.11.0-trunk.174` · 21 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 27 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 66 s | power-cycle · up 36 s |
| kernel-switch | ✅ | 22 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 97 s | power-cycle · 2/2 boots · up 28 s |
| hw-performance | ✅ | 17 s | AES 1257 · mem 13600 · disk W 53 / R 63 MB/s · 65.6 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2256) |
| network-iperf | ❌ | 365 s | enP3p49s0 ↑2351/↓2342 (2.5GE) · enP4p65s0 ↑2347/↓0 (2.5GE) · wlxe0e1a9380c53 ↑709/↓443 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 101 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 101 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 18 s | AES 1244 · mem 10100 · disk W 53 / R 58 MB/s · 66.5 °C · 1800 MHz |
| dvfs | ✅ | 13 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 106 s | enP3p49s0 ↑2351/↓2353 (2.5GE) · enP4p65s0 ↑2352/↓2290 (2.5GE) · wlxe0e1a9380c53 ↑547/↓321 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 70 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 100 s | power-cycle · 2/2 boots · up 28 s |
| hw-performance | ✅ | 18 s | AES 1254 · mem 8000 · disk W 51 / R 56 MB/s · 68.4 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 134 s | enP3p49s0 ↑2353/↓2354 (2.5GE) · enP4p65s0 ↑2352/↓2320 (2.5GE) · wlxe0e1a9380c53 ↑607/↓208 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 74 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 64 s | power-cycle · up 27 s |

**Power** — min 0.6 W · avg 7.4 W · peak 14.4 W · 822 samples

```mermaid
xychart-beta
    title "Power — Orange Pi 5+ 01"
    x-axis "sample" 1 --> 822
    y-axis "W" 0.5 --> 14.5
    line [7.8, 4.8, 7.1, 6.3, 6.4, 5.3, 8.7, 6.7, 6.8, 7.7, 7.3, 6.9, 6.6, 6.6, 7.6, 6.7, 6.6, 7.6, 7.5, 7.5, 6.9, 6.7, 4.3, 9.5, 7.9, 8.8, 9.5, 8.6, 8.9, 6.4, 4.9, 9.0, 9.4, 8.5, 9.5, 8.3, 8.5, 8.6, 8.2, 4.8]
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

`orangepioneplus` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 63 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 36 s | warm · up 19 s |
| kernel-switch | ✅ | 45 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 75 s | warm · 2/2 boots · up 24 s |
| hw-performance | ✅ | 28 s | AES 839 · mem 4600 · disk W 21 / R 1 MB/s · 66 °C · 1800 MHz |
| dvfs | ✅ | 20 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 122 s | end0 ↑918/↓941 (1GE) · wlx00e04c881724 ↑107/↓124 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 129 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 72 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 27 s | AES 839 · mem 4600 · disk W 21 / R 23 MB/s · 67.7 °C · 1800 MHz |
| dvfs | ✅ | 21 s | ondemand · 480–1800 MHz (peak 1800) |
| network-iperf | ✅ | 90 s | end0 ↑913/↓936 (1GE) · wlx00e04c881724 ↑27/↓36 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 122 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 37 s | warm · up 20 s |

### ✅ Orange Pi PC + 01

`orangepipcplus` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 103 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 44 s | warm · up 26 s |
| kernel-switch | ✅ | 64 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 81 s | warm · 2/2 boots · up 26 s |
| hw-performance | ✅ | 32 s | AES 25 · mem 2200 · disk W 9 / R 77 MB/s · 57.4 °C · 1296 MHz |
| dvfs | ✅ | 25 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 264 s | end0 ↑91/↓94 (10/100ME) · wlan0 ↑32/↓24 (Wi-Fi 4) · wlan1 ↑25/↓21 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 188 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 81 s | warm · 2/2 boots · up 26 s |
| hw-performance | ✅ | 30 s | AES 25 · mem 2200 · disk W 12 / R 77 MB/s · 57.8 °C · 1296 MHz |
| dvfs | ✅ | 28 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 137 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑28/↓20 (Wi-Fi 4) · wlan1 ↑29/↓21 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 177 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 44 s | warm · up 26 s |

### ✅ OrangePi 3 LTS 01

`orangepi3-lts` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 53 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 56 s | power-cycle · up 24 s |
| kernel-switch | ✅ | 36 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 90 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 20 s | AES 750 · mem 4100 · disk W 42 / R 127 MB/s · 69.9 °C · 1608 MHz |
| dvfs | ✅ | 20 s | ondemand · 480–1608 MHz (peak 1608) |
| network-iperf | ✅ | 61 s | end0 ↑915/↓941 (1GE) · wlan0 ↑29/↓30 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 93 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 23 s |
| hw-performance | ✅ | 20 s | AES 750 · mem 4100 · disk W 51 / R 127 MB/s · 70.8 °C · 1608 MHz |
| dvfs | ✅ | 21 s | ondemand · 480–1608 MHz (peak 1608) |
| network-iperf | ✅ | 112 s | end0 ↑916/↓941 (1GE) · wlan0 ↑137/↓130 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 94 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 60 s | power-cycle · up 26 s |

**Power** — min 1.0 W · avg 3.4 W · peak 4.8 W · 653 samples

```mermaid
xychart-beta
    title "Power — OrangePi 3 LTS 01"
    x-axis "sample" 1 --> 653
    y-axis "W" 0.5 --> 5.0
    line [3.4, 3.6, 3.5, 2.8, 3.4, 3.6, 3.5, 2.6, 3.6, 3.0, 3.2, 3.6, 4.0, 3.4, 3.7, 3.6, 3.4, 4.0, 3.6, 3.5, 3.3, 2.8, 3.8, 2.1, 3.3, 3.6, 3.5, 3.2, 2.9, 2.6, 3.7, 3.9, 3.5, 3.7, 3.6, 3.6, 3.5, 3.3, 2.4, 3.5]
```

### ✅ Quadra 01

`inovato-quadra` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 56 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 66 s | power-cycle · up 24 s |
| kernel-switch | ✅ | 39 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 90 s | power-cycle · 2/2 boots · up 25 s |
| hw-performance | ✅ | 29 s | AES 795 · mem 3600 · disk W 16 / R 1 MB/s · 66.6 °C · 1704 MHz |
| dvfs | ✅ | 20 s | ondemand · 480–1704 MHz (peak 1704) |
| network-iperf | ✅ | 57 s | eth0 ↑94/↓94 (10/100ME) · wlan0 ↑9/↓20 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi64 |
| kernel-switch | ✅ | 119 s | branch=edge · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi64 · kernel_before=6.18.68-current-sunxi64 |
| reboot | ✅ | 89 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 32 s | AES 795 · mem 2800 · disk W 21 / R 22 MB/s · 68.6 °C · 1704 MHz |
| dvfs | ✅ | 23 s | ondemand · 480–1704 MHz (peak 1704) |
| network-iperf | ✅ | 90 s | eth0 ↑94/↓94 (10/100ME) · wlan0 ↑10/↓22 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi64 |
| kernel-switch | ✅ | 115 s | branch=current · family=sunxi64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi64 · kernel_before=7.3.9-edge-sunxi64 |
| reboot | ✅ | 62 s | power-cycle · up 25 s |

**Power** — min 2.2 W · avg 3.9 W · peak 6.5 W · 700 samples

```mermaid
xychart-beta
    title "Power — Quadra 01"
    x-axis "sample" 1 --> 700
    y-axis "W" 2.0 --> 7.0
    line [4.0, 3.9, 3.7, 3.6, 2.9, 4.3, 4.0, 3.6, 3.8, 3.3, 3.1, 4.2, 3.9, 4.1, 3.5, 3.5, 3.5, 3.9, 3.6, 4.1, 4.2, 4.0, 3.7, 4.4, 2.6, 4.6, 3.8, 4.8, 3.9, 3.8, 3.8, 4.0, 4.2, 4.2, 4.5, 4.1, 4.3, 4.2, 3.6, 3.7]
```

### ✅ R58HD 01

`mekotronics-r58hd` · **inplace** · image `26.11.0-trunk.174` · 5 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 366 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 241 s | power-cycle · up 18 s |
| hw-performance | ✅ | 14 s | AES 1301 · mem 16000 · disk W 244 / R 287 MB/s · 49.9 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1200–1800 MHz (peak 2304) |
| network-iperf | ❌ | 627 s | end0 ↑664/↓0 (1GE) · enP3p49s0 ↑941/↓941 (1GE) · wlan0 ↑399/↓176 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 62 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |

**Power** — min 3.6 W · avg 4.8 W · peak 11.8 W · 1072 samples

```mermaid
xychart-beta
    title "Power — R58HD 01"
    x-axis "sample" 1 --> 1072
    y-axis "W" 3.5 --> 12.0
    line [5.2, 4.7, 4.7, 4.7, 4.7, 5.0, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.5, 7.2, 5.4, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.7, 4.8, 4.9, 4.7, 4.7, 5.0, 4.7, 5.2, 4.7, 4.7, 4.7, 4.8, 4.8, 4.7]
```

### ✅ R58S2 01

`mekotronics-r58s2` · **inplace** · image `26.11.0-trunk.174` · 6 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 29 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 52 s | power-cycle · up 17 s |
| hw-performance | ✅ | 14 s | AES 1272 · mem 16000 · disk W 228 / R 274 MB/s · 44.4 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2352) |
| network-iperf | ✅ | 110 s | end1 ↑941/↓941 (1GE) · wlan0 ↑59/↓152 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |

**Power** — min 0.8 W · avg 3.5 W · peak 10.6 W · 180 samples

```mermaid
xychart-beta
    title "Power — R58S2 01"
    x-axis "sample" 1 --> 180
    y-axis "W" 0.5 --> 11.0
    line [2.6, 3.2, 3.9, 4.2, 4.2, 3.8, 3.6, 2.6, 2.7, 1.2, 1.9, 2.6, 3.0, 4.5, 3.5, 3.7, 3.6, 7.8, 10.3, 8.0, 2.8, 3.4, 2.6, 2.6, 2.6, 3.0, 3.0, 2.6, 2.5, 2.6, 2.6, 3.2, 3.0, 3.3, 3.3, 3.1, 3.2, 3.5, 3.6, 3.4]
```

### ✅ Raspberry Pi 3B

`rpi4b` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 114 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 49 s | warm · up 30 s |
| kernel-switch | ✅ | 75 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 92 s | warm · 2/2 boots · up 31 s |
| hw-performance | ✅ | 39 s | AES 20 · mem 1400 · disk W 20 / R 22 MB/s · 58 °C · 1200 MHz |
| dvfs | ✅ | 33 s | ondemand · 600–1200 MHz (peak 1200) |
| network-iperf | ✅ | 151 s | enxb827eb253a53 ↑94/↓94 (10/100ME) · wlan0 ↑32/↓34 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 6.18.68-current-bcm2711 |
| kernel-switch | ✅ | 245 s | branch=edge · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 90 s | warm · 2/2 boots · up 29 s |
| hw-performance | ✅ | 40 s | AES 20 · mem 1400 · disk W 19 / R 22 MB/s · 58 °C · 1200 MHz |
| dvfs | ✅ | 36 s | ondemand · 600–1200 MHz (peak 1200) |
| network-iperf | ✅ | 73 s | enxb827eb253a53 ↑94/↓94 (10/100ME) · wlan0 ↑31/↓38 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 7.3.9-edge-bcm2711 |
| kernel-switch | ✅ | 244 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=7.3.9-edge-bcm2711 |
| reboot | ✅ | 49 s | warm · up 31 s |

### ✅ Raspberry Pi 5B

`rpi4b` · **inplace** · image `26.11.4` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 21 s | nightly · 26.11.4 → 26.11.4 |
| reboot | ✅ | 57 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 13 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 16 s | AES 1368 · mem 10000 · disk W 54 / R 90 MB/s · 71.6 °C · 2400 MHz |
| dvfs | ✅ | 14 s | ondemand · 1500–2400 MHz (peak 2400) |
| network-iperf | ✅ | 52 s | end0 ↑936/↓941 (1GE) · wld0 ↑229/↓215 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.4 · 6.18.68-current-bcm2711 |
| kernel-switch | ✅ | 55 s | branch=edge · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 78 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 15 s | AES 1368 · mem 9200 · disk W 53 / R 86 MB/s · 75.5 °C · 2400 MHz |
| dvfs | ✅ | 16 s | ondemand · 1500–2400 MHz (peak 2400) |
| network-iperf | ✅ | 54 s | end0 ↑936/↓941 (1GE) · wld0 ↑205/↓126 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 3 s | 26.11.4 · 7.3.9-edge-bcm2711 |
| kernel-switch | ✅ | 58 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=7.3.9-edge-bcm2711 |
| reboot | ✅ | 57 s | power-cycle · up 23 s |

**Power** — min 2.3 W · avg 6.4 W · peak 12.3 W · 460 samples

```mermaid
xychart-beta
    title "Power — Raspberry Pi 5B"
    x-axis "sample" 1 --> 460
    y-axis "W" 2.0 --> 12.5
    line [5.6, 6.3, 5.3, 3.0, 6.1, 6.8, 6.8, 5.3, 6.5, 5.9, 5.6, 6.3, 7.4, 10.2, 6.7, 7.2, 6.4, 6.5, 6.7, 6.0, 7.3, 6.5, 5.3, 6.3, 6.8, 6.9, 7.1, 6.7, 8.2, 6.4, 6.7, 6.6, 6.4, 6.2, 5.9, 7.1, 6.2, 4.6, 3.9, 6.5]
```

### ✅ Raspberry Pi Zero 2W

`rpi4b` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 93 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 45 s | warm · up 26 s |
| kernel-switch | ✅ | 54 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 78 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 33 s | AES 33 · mem 2100 · disk W 1 / R 22 MB/s · 56.9 °C · 1000 MHz |
| dvfs | ✅ | 24 s | ondemand · 600–1000 MHz (peak 1000) |
| network-iperf | ✅ | 43 s | wlan0 ↑33/↓36 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-bcm2711 |
| kernel-switch | ✅ | 205 s | branch=edge · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-bcm2711 · kernel_before=6.18.68-current-bcm2711 |
| reboot | ✅ | 75 s | warm · 2/2 boots · up 21 s |
| hw-performance | ✅ | 33 s | AES 33 · mem 2200 · disk W 19 / R 22 MB/s · 58.5 °C · 1000 MHz |
| dvfs | ✅ | 27 s | ondemand · 600–1000 MHz (peak 1000) |
| network-iperf | ✅ | 44 s | wlan0 ↑31/↓31 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-bcm2711 |
| kernel-switch | ✅ | 199 s | branch=current · family=bcm2711 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-bcm2711 · kernel_before=7.3.9-edge-bcm2711 |
| reboot | ✅ | 42 s | warm · up 23 s |

### ✅ ROCK 2F 01

`rock-2f` · **inplace** · image `26.11.0-trunk.174` · 7 ✅ · 0 ❌ · 1 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ⏭️ | 16 s | — |
| reboot | ✅ | 13 s | power-cycle |
| kernel-switch | ✅ | 44 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 44 s | power-cycle · 1/2 boots · up 21 s |
| hw-performance | ✅ | 29 s | AES 816 · mem 5900 · disk W 21 / R 23 MB/s · 54.9 °C · 2016 MHz |
| dvfs | ✅ | 22 s | ondemand · 408–2016 MHz (peak 2016) |
| network-iperf | ✅ | 41 s | wlan0 ↑213/↓271 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |

### ✅ Rock 5B 01

`rock-5b` · **inplace** · image `26.11.0-trunk.174` · 21 ✅ · 1 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 28 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 141 s | power-cycle · up 103 s |
| kernel-switch | ✅ | 22 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 241 s | power-cycle · 2/2 boots · up 105 s |
| hw-performance | ✅ | 19 s | AES 1288 · mem 15700 · disk W 25 / R 80 MB/s · 59 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2352) |
| network-iperf | ❌ | 466 s | enP4p65s0 ↑2351/↓2354 (2.5GE) · wlP2p33s0 ↑0/↓0 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 87 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 237 s | power-cycle · 2/2 boots · up 99 s |
| hw-performance | ✅ | 20 s | AES 1282 · mem 10300 · disk W 26 / R 80 MB/s · 66.5 °C · 1800 MHz |
| dvfs | ✅ | 13 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 30 s | enP4p65s0 ↑2352/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 71 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 239 s | power-cycle · 2/2 boots · up 102 s |
| hw-performance | ✅ | 20 s | AES 1280 · mem 8100 · disk W 24 / R 79 MB/s · 70.2 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 28 s | end0 ↑2353/↓2354 Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 70 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 135 s | power-cycle · up 104 s |

**Power** — min 0.8 W · avg 4.8 W · peak 13.8 W · 1161 samples

```mermaid
xychart-beta
    title "Power — Rock 5B 01"
    x-axis "sample" 1 --> 1161
    y-axis "W" 0.5 --> 14.0
    line [4.1, 3.4, 3.3, 4.0, 3.6, 3.3, 3.8, 3.3, 5.0, 3.6, 3.4, 3.4, 3.5, 3.4, 3.4, 3.4, 3.4, 3.4, 4.0, 4.3, 5.1, 5.7, 5.8, 5.8, 5.8, 6.4, 7.3, 6.6, 6.4, 6.0, 5.8, 5.7, 5.9, 6.0, 7.7, 7.0, 6.8, 5.5, 3.5, 3.5]
```

### ✅ Rock 5B 02

`rock-5b` · **inplace** · image `26.11.0-trunk.174` · 22 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 23 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 132 s | power-cycle · up 104 s |
| kernel-switch | ✅ | 17 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 242 s | power-cycle · 2/2 boots · up 104 s |
| hw-performance | ✅ | 16 s | AES 1299 · mem 15700 · disk W 63 / R 82 MB/s · 61 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 1800–1800 MHz (peak 2352) |
| network-iperf | ✅ | 59 s | enP4p65s0 ↑2352/↓2354 (2.5GE) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.1.172-vendor-rk35xx |
| kernel-switch | ✅ | 84 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.1.172-vendor-rk35xx |
| reboot | ✅ | 244 s | power-cycle · 2/2 boots · up 103 s |
| hw-performance | ✅ | 18 s | AES 1296 · mem 10500 · disk W 65 / R 73 MB/s · 64.7 °C · 1800 MHz |
| dvfs | ✅ | 15 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 55 s | enP4p65s0 ↑2352/↓2354 (2.5GE) · wlP2p33s0 ↑579/↓286 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 63 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 249 s | power-cycle · 2/2 boots · up 107 s |
| hw-performance | ✅ | 17 s | AES 1281 · mem 8100 · disk W 63 / R 74 MB/s · 67.5 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 54 s | end0 ↑2353/↓2354 · wlP2p33s0 ↑572/↓305 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 63 s | branch=vendor · family=rk35xx · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.1.172-vendor-rk35xx · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 131 s | power-cycle · up 105 s |

**Power** — min 0.6 W · avg 5.1 W · peak 12.9 W · 902 samples

```mermaid
xychart-beta
    title "Power — Rock 5B 02"
    x-axis "sample" 1 --> 902
    y-axis "W" 0.5 --> 13.0
    line [4.8, 4.3, 4.0, 4.6, 4.4, 3.4, 3.5, 3.6, 3.4, 3.6, 5.0, 3.9, 4.5, 4.3, 4.7, 5.7, 5.7, 4.0, 5.8, 5.6, 6.0, 7.8, 6.8, 6.8, 6.8, 5.0, 5.8, 5.6, 5.1, 5.7, 5.6, 5.7, 7.7, 6.9, 6.4, 6.5, 5.6, 4.2, 3.4, 3.5]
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
| upgrade | ✅ | 80 s | nightly · 26.11.4 → 26.11.4 |
| reboot | ✅ | 62 s | power-cycle · up 30 s |
| kernel-switch | ✅ | 32 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 106 s | power-cycle · 2/2 boots · up 34 s |
| hw-performance | ✅ | 23 s | AES 1151 · mem 9000 · disk W 21 / R 78 MB/s · 56.4 °C · 1800 MHz |
| dvfs | ✅ | 17 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 116 s | enP3p49s0 ↑2349/↓2268 (2.5GE) · enP4p65s0 ↑2342/↓2345 (2.5GE) · wlP2p33s0 ↑562/↓249 (Wi-Fi 6) Mbps |
| store-versions | ✅ | 4 s | 26.11.4 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 367 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 101 s | power-cycle · 2/2 boots · up 28 s |
| hw-performance | ✅ | 24 s | AES 1247 · mem 8000 · disk W 17 / R 64 MB/s · 58.2 °C · 1800 MHz |
| dvfs | ✅ | 20 s | ondemand · 408–1800 MHz (peak 2400) |
| network-iperf | ✅ | 37 s | wlP2p33s0 ↑474/↓174 (Wi-Fi 6) · end0 ↑?/↓? · end1 ↑?/↓? Mbps |
| store-versions | ✅ | 4 s | 26.11.4 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 270 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 66 s | power-cycle · up 30 s |

**Power** — min 1.8 W · avg 7.7 W · peak 14.7 W · 780 samples

```mermaid
xychart-beta
    title "Power — Rock 5T 01"
    x-axis "sample" 1 --> 780
    y-axis "W" 1.5 --> 15.0
    line [8.1, 8.7, 7.1, 6.7, 8.2, 6.5, 4.7, 8.2, 9.1, 8.3, 7.5, 7.9, 8.0, 8.0, 7.7, 7.7, 8.0, 9.1, 8.5, 7.7, 7.6, 8.0, 8.2, 5.8, 7.4, 5.6, 8.1, 9.4, 8.4, 8.1, 7.8, 8.0, 9.2, 8.2, 7.7, 7.8, 8.1, 8.3, 5.7, 6.9]
```

### ✅ Rockpi 4C 01

`rockpi-4c` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 39 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 82 s | power-cycle · up 51 s |
| kernel-switch | ✅ | 28 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 142 s | power-cycle · 2/2 boots · up 52 s |
| hw-performance | ✅ | 19 s | AES 1018 · mem 6600 · disk W 73 / R 143 MB/s · 58.9 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 88 s | end0 ↑941/↓941 (1GE) · wlan0 ↑61/↓124 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 82 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 186 s | power-cycle · 2/2 boots · up 71 s |
| hw-performance | ✅ | 19 s | AES 1019 · mem 6600 · disk W 75 / R 145 MB/s · 60 °C · 1416 MHz |
| dvfs | ✅ | 21 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 67 s | end0 ↑941/↓941 (1GE) · wlan0 ↑56/↓125 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 80 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 78 s | power-cycle · up 50 s |

**Power** — min 1.5 W · avg 6.3 W · peak 12.1 W · 751 samples

```mermaid
xychart-beta
    title "Power — Rockpi 4C 01"
    x-axis "sample" 1 --> 751
    y-axis "W" 1.0 --> 12.5
    line [7.0, 7.9, 5.3, 4.2, 5.0, 8.0, 5.7, 4.4, 5.8, 5.7, 4.1, 6.1, 7.7, 8.4, 6.5, 6.5, 6.2, 7.0, 7.2, 7.6, 8.2, 6.2, 4.6, 4.5, 6.4, 4.7, 4.6, 4.1, 6.5, 8.9, 7.5, 6.9, 6.9, 7.1, 7.5, 7.8, 7.8, 5.1, 4.1, 5.8]
```

### ✅ Rockpi E 01

`rockpi-e` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 59 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 51 s | power-cycle · up 21 s |
| kernel-switch | ✅ | 40 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 87 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 29 s | AES 602 · mem 3300 · disk W 21 / R 22 MB/s · 65 °C · 1296 MHz |
| dvfs | ✅ | 22 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 239 s | end0 ↑940/↓941 (1GE) · end1 ↑94/↓94 (10/100ME) · wlx7ca7b020e87c ↑157/↓176 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 155 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 84 s | power-cycle · 2/2 boots · up 22 s |
| hw-performance | ✅ | 30 s | AES 596 · mem 3300 · disk W 21 / R 22 MB/s · 66.9 °C · 1296 MHz |
| dvfs | ✅ | 24 s | ondemand · 408–1296 MHz (peak 1296) |
| network-iperf | ✅ | 88 s | end0 ↑941/↓941 (1GE) · end1 ↑94/↓94 (10/100ME) · wlx7ca7b020e87c ↑43/↓106 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 146 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 58 s | power-cycle · up 24 s |

### ✅ Rockpi S 01

`rockpi-s` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 115 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 69 s | power-cycle · up 30 s |
| kernel-switch | ✅ | 74 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 333 s | power-cycle · 1/2 boots · up 33 s |
| hw-performance | ✅ | 37 s | AES 219 · mem 1300 · disk W 21 / R 22 MB/s · 52.5 °C · 1008 MHz |
| dvfs | ✅ | 31 s | ondemand · 408–1008 MHz (peak 1008) |
| network-iperf | ✅ | 79 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑1/↓1 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 7 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 243 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 105 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 39 s | AES 218 · mem 1300 · disk W 20 / R 22 MB/s · 54.2 °C · 1008 MHz |
| dvfs | ✅ | 33 s | ondemand · 408–1008 MHz (peak 1008) |
| network-iperf | ✅ | 75 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑3/↓2 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 8 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 241 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 68 s | power-cycle · up 30 s |

**Power** — min 0.9 W · avg 1.5 W · peak 3.1 W · 1238 samples

```mermaid
xychart-beta
    title "Power — Rockpi S 01"
    x-axis "sample" 1 --> 1238
    y-axis "W" 0.5 --> 3.5
    line [1.4, 1.4, 1.6, 1.3, 1.7, 1.5, 1.4, 1.5, 1.2, 1.4, 1.4, 1.4, 1.4, 1.5, 1.6, 1.4, 1.5, 1.3, 1.7, 1.4, 1.7, 1.5, 1.4, 1.4, 1.5, 1.4, 1.6, 1.6, 1.4, 1.6, 1.4, 1.5, 1.5, 1.6, 1.5, 1.5, 1.4, 1.4, 1.3, 1.5]
```

### ✅ RockPro 64 01

`rockpro64` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 39 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 65 s | power-cycle · up 30 s |
| kernel-switch | ✅ | 28 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 95 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 19 s | AES 1020 · mem 6400 · disk W 68 / R 120 MB/s · 52.8 °C · 1416 MHz |
| dvfs | ✅ | 19 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 149 s | end0 ↑941/↓941 (1GE) · wlan0 ↑101/↓93 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 6.18.68-current-rockchip64 |
| kernel-switch | ✅ | 106 s | branch=edge · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-rockchip64 · kernel_before=6.18.68-current-rockchip64 |
| reboot | ✅ | 93 s | power-cycle · 2/2 boots · up 29 s |
| hw-performance | ✅ | 19 s | AES 1022 · mem 6600 · disk W 68 / R 124 MB/s · 53.9 °C · 1416 MHz |
| dvfs | ✅ | 24 s | ondemand · 408–1416 MHz (peak 1800) |
| network-iperf | ✅ | 61 s | end0 ↑920/↓887 (1GE) · wlan0 ↑107/↓132 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-rockchip64 |
| kernel-switch | ✅ | 101 s | branch=current · family=rockchip64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip64 · kernel_before=7.3.9-edge-rockchip64 |
| reboot | ✅ | 62 s | power-cycle · up 28 s |

**Power** — min 1.3 W · avg 4.8 W · peak 9.9 W · 696 samples

```mermaid
xychart-beta
    title "Power — RockPro 64 01"
    x-axis "sample" 1 --> 696
    y-axis "W" 1.0 --> 10.0
    line [5.0, 5.5, 3.9, 3.4, 5.4, 5.3, 4.0, 4.9, 4.6, 4.9, 5.7, 6.9, 4.4, 4.0, 3.8, 4.1, 3.8, 4.4, 4.9, 4.7, 5.0, 4.5, 5.6, 6.1, 3.9, 5.3, 3.7, 4.7, 5.1, 7.1, 4.5, 4.9, 5.0, 5.7, 4.5, 4.6, 5.5, 4.9, 3.1, 4.4]
```

### ✅ Tinker Board 01

`tinkerboard` · **inplace** · image `26.11.9` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 38 s | nightly · 26.11.9 → 26.11.9 |
| reboot | ✅ | 65 s | power-cycle · up 30 s |
| kernel-switch | ✅ | 25 s | branch=current · family=rockchip · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip · kernel_before=6.18.68-current-rockchip |
| reboot | ✅ | 98 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 18 s | AES 67 · mem 3300 · disk W 53 / R 64 MB/s · 60.4 °C · 1800 MHz |
| dvfs | ✅ | 16 s | ondemand · 600–1800 MHz (peak 1800) |
| network-iperf | ✅ | 54 s | end0 ↑941/↓941 (1GE) · wlan0 ↑30/↓29 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 4 s | 26.11.9 · 6.18.68-current-rockchip |
| kernel-switch | ✅ | 66 s | branch=edge · family=rockchip · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.4.0-rc7-edge-rockchip · kernel_before=6.18.68-current-rockchip |
| reboot | ✅ | 98 s | power-cycle · 2/2 boots · up 30 s |
| hw-performance | ✅ | 18 s | AES 67 · mem 3300 · disk W 52 / R 64 MB/s · 63.3 °C · 1800 MHz |
| dvfs | ✅ | 20 s | ondemand · 600–1800 MHz (peak 1800) |
| network-iperf | ✅ | 60 s | end0 ↑941/↓941 (1GE) · wlan0 ↑5/↓6 (Wi-Fi 4) Mbps |
| store-versions | ✅ | 5 s | 26.11.9 · 7.4.0-rc7-edge-rockchip |
| kernel-switch | ✅ | 65 s | branch=current · family=rockchip · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-rockchip · kernel_before=7.4.0-rc7-edge-rockchip |
| reboot | ✅ | 58 s | power-cycle · up 29 s |

**Power** — min 1.4 W · avg 3.8 W · peak 8.6 W · 527 samples

```mermaid
xychart-beta
    title "Power — Tinker Board 01"
    x-axis "sample" 1 --> 527
    y-axis "W" 1.0 --> 9.0
    line [4.0, 4.0, 4.1, 2.7, 3.0, 4.0, 4.6, 3.7, 3.4, 3.6, 2.8, 3.5, 4.2, 5.2, 3.6, 4.0, 4.1, 3.4, 4.3, 4.2, 4.4, 4.0, 2.7, 3.8, 3.2, 2.9, 4.4, 3.9, 5.5, 4.5, 4.1, 3.5, 3.2, 4.0, 3.7, 4.9, 4.3, 3.4, 3.0, 3.7]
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

`uefi-x86` · **inplace** · image `26.11.0-trunk.174` · 14 ✅ · 0 ❌ · 2 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 50 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 97 s | power-cycle · up 59 s |
| kernel-switch | ✅ | 35 s | branch=current · family=x86 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-x86 · kernel_before=6.18.68-current-x86 |
| reboot | ✅ | 147 s | power-cycle · 2/2 boots · up 60 s |
| hw-performance | ✅ | 24 s | AES 237 · mem 5500 · disk W 25 / R 113 MB/s · 64 °C · 1920 MHz |
| dvfs | ➖ | 21 s | schedutil · 480–1920 MHz (peak 1680) · max_khz is single-core turbo, not an all-core target |
| network-iperf | ✅ | 124 s | enp1s0 ↑914/↓940 (1GE) · wlan0 ↑16/↓36 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-x86 |
| kernel-switch | ✅ | 170 s | branch=edge · family=x86 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-x86 · kernel_before=6.18.68-current-x86 |
| reboot | ✅ | 156 s | power-cycle · 2/2 boots · up 59 s |
| hw-performance | ✅ | 23 s | AES 235 · mem 4500 · disk W 25 / R 102 MB/s · 65 °C · 1920 MHz |
| dvfs | ➖ | 23 s | schedutil · 480–1920 MHz (peak 1680) · max_khz is single-core turbo, not an all-core target |
| network-iperf | ✅ | 61 s | enp1s0 ↑910/↓941 (1GE) · wlan0 ↑18/↓15 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-x86 |
| kernel-switch | ✅ | 188 s | branch=current · family=x86 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-x86 · kernel_before=7.3.9-edge-x86 |
| reboot | ✅ | 94 s | power-cycle · up 57 s |

**Power** — min 1.0 W · avg 4.0 W · peak 8.3 W · 952 samples

```mermaid
xychart-beta
    title "Power — UEFI x86 01"
    x-axis "sample" 1 --> 952
    y-axis "W" 0.5 --> 8.5
    line [4.4, 4.8, 4.2, 4.4, 4.9, 4.0, 4.2, 4.3, 4.3, 5.3, 3.6, 3.3, 2.6, 2.7, 3.5, 2.9, 3.4, 4.1, 3.9, 4.4, 4.2, 3.8, 3.4, 4.9, 4.3, 3.9, 5.7, 4.0, 4.2, 3.9, 3.4, 3.9, 4.2, 3.7, 4.2, 4.1, 4.0, 3.2, 4.5, 5.1]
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

`khadas-vim1` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 67 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 82 s | power-cycle · up 44 s |
| kernel-switch | ✅ | 45 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 109 s | power-cycle · 2/2 boots · up 34 s |
| hw-performance | ✅ | 30 s | AES 657 · mem 3600 · disk W 19 / R 22 MB/s · 57 °C · 1512 MHz |
| dvfs | ✅ | 22 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 183 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑32/↓21 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 156 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 110 s | power-cycle · 2/2 boots · up 34 s |
| hw-performance | ✅ | 31 s | AES 658 · mem 3600 · disk W 19 / R 1 MB/s · 58 °C · 1512 MHz |
| dvfs | ✅ | 24 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 66 s | end0 ↑94/↓94 (10/100ME) · wlan0 ↑19/↓12 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 158 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 69 s | power-cycle · up 32 s |

**Power** — min 0.6 W · avg 2.2 W · peak 3.5 W · 915 samples

```mermaid
xychart-beta
    title "Power — VIM1 01"
    x-axis "sample" 1 --> 915
    y-axis "W" 0.5 --> 4.0
    line [2.3, 2.3, 2.1, 2.2, 2.1, 2.4, 2.0, 2.1, 2.4, 2.0, 2.3, 2.6, 1.8, 1.7, 1.9, 1.7, 1.8, 2.1, 2.0, 2.3, 2.2, 2.3, 2.3, 2.1, 2.1, 2.8, 2.3, 2.8, 2.4, 2.2, 2.0, 2.1, 2.2, 2.4, 2.2, 2.3, 2.4, 2.2, 1.7, 2.1]
```

### ✅ VIM2 01

`khadas-vim2` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 77 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 41 s | warm · up 24 s |
| kernel-switch | ✅ | 49 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 68 s | warm · 2/2 boots · up 20 s |
| hw-performance | ✅ | 23 s | AES 658 · mem 3600 · disk W 36 / R 144 MB/s · 64 °C · 1512 MHz |
| dvfs | ✅ | 23 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 186 s | eth0 ↑939/↓941 (1GE) · wlan0 ↑86/↓91 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 6.18.68-current-meson64 |
| kernel-switch | ✅ | 149 s | branch=edge · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson64 · kernel_before=6.18.68-current-meson64 |
| reboot | ✅ | 78 s | warm · 2/2 boots · up 25 s |
| hw-performance | ✅ | 23 s | AES 658 · mem 3500 · disk W 43 / R 157 MB/s · 65 °C · 1512 MHz |
| dvfs | ✅ | 27 s | ondemand · 500–1512 MHz (peak 1512) |
| network-iperf | ✅ | 64 s | eth0 ↑941/↓941 (1GE) · wlan0 ↑79/↓84 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 5 s | 26.11.0-trunk.174 · 7.3.9-edge-meson64 |
| kernel-switch | ✅ | 151 s | branch=current · family=meson64 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-meson64 · kernel_before=7.3.9-edge-meson64 |
| reboot | ✅ | 38 s | warm · up 20 s |

### ✅ VIM4 01

`khadas-vim4` · **inplace** · image `26.11.0-trunk.174` · 8 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 39 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 58 s | power-cycle · up 22 s |
| kernel-switch | ✅ | 33 s | branch=edge · family=meson-s4t7 · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-meson-s4t7 · kernel_before=7.3.9-edge-meson-s4t7 |
| reboot | ✅ | 83 s | power-cycle · 2/2 boots · up 20 s |
| hw-performance | ✅ | 18 s | AES 1252 · mem 5600 · disk W 60 / R 138 MB/s · 48.3 °C · 2208 MHz |
| dvfs | ✅ | 21 s | performance · 500–2208 MHz (peak 2208) |
| network-iperf | ✅ | 163 s | eth0 ↑938/↓941 (1GE) · wlan0 ↑56/↓95 (Wi-Fi 5) Mbps |
| store-versions | ✅ | 4 s | 26.11.0-trunk.174 · 7.3.9-edge-meson-s4t7 |

**Power** — min 1.8 W · avg 4.2 W · peak 8.8 W · 333 samples

```mermaid
xychart-beta
    title "Power — VIM4 01"
    x-axis "sample" 1 --> 333
    y-axis "W" 1.5 --> 9.0
    line [3.9, 4.7, 4.5, 4.4, 4.0, 3.9, 3.7, 4.1, 4.8, 4.7, 4.5, 4.6, 4.4, 3.5, 4.1, 4.4, 4.1, 3.2, 3.6, 4.3, 4.5, 4.4, 7.5, 5.1, 4.3, 3.9, 3.7, 4.0, 4.4, 4.0, 3.8, 3.8, 4.2, 3.8, 3.9, 4.0, 3.9, 4.0, 4.9, 4.3]
```

### ✅ ZeroPi 01

`zeropi` · **inplace** · image `26.11.0-trunk.174` · 16 ✅ · 0 ❌ · 0 ⏭️

| Module | Status | Time | Detail |
|:--|:--:|--:|:--|
| upgrade | ✅ | 92 s | nightly · 26.11.0-trunk.174 → 26.11.0-trunk.174 |
| reboot | ✅ | 59 s | power-cycle · up 25 s |
| kernel-switch | ✅ | 59 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 91 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 33 s | AES 25 · mem 1500 · disk W 21 / R 22 MB/s · 49.5 °C · 1296 MHz |
| dvfs | ✅ | 26 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 73 s | end0 ↑690/↓941 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 6.18.68-current-sunxi |
| kernel-switch | ✅ | 169 s | branch=edge · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-7.3.9-edge-sunxi · kernel_before=6.18.68-current-sunxi |
| reboot | ✅ | 93 s | power-cycle · 2/2 boots · up 24 s |
| hw-performance | ✅ | 34 s | AES 25 · mem 1500 · disk W 21 / R 22 MB/s · 51.7 °C · 1296 MHz |
| dvfs | ✅ | 29 s | ondemand · 480–1296 MHz (peak 1296) |
| network-iperf | ✅ | 38 s | end0 ↑684/↓941 (1GE) Mbps |
| store-versions | ✅ | 6 s | 26.11.0-trunk.174 · 7.3.9-edge-sunxi |
| kernel-switch | ✅ | 165 s | branch=current · family=sunxi · installed=26.11.0-trunk.174 · boot_image=/boot/vmlinuz-6.18.68-current-sunxi · kernel_before=7.3.9-edge-sunxi |
| reboot | ✅ | 61 s | power-cycle · up 25 s |

**Power** — min 1.1 W · avg 2.2 W · peak 3.5 W · 824 samples

```mermaid
xychart-beta
    title "Power — ZeroPi 01"
    x-axis "sample" 1 --> 824
    y-axis "W" 1.0 --> 4.0
    line [2.0, 2.1, 2.2, 2.2, 1.9, 2.1, 2.4, 2.2, 2.1, 2.3, 2.1, 2.6, 2.1, 2.4, 2.0, 1.8, 2.5, 2.3, 2.4, 2.3, 2.2, 2.1, 2.3, 2.0, 2.3, 2.4, 2.1, 2.2, 2.3, 2.0, 2.5, 2.3, 2.3, 2.5, 2.2, 2.2, 2.2, 2.2, 1.8, 2.4]
```


<!-- FLEET-STOP -->
