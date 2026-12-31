---
title: Download images
seo_title: "Armbian download images: coverage & anomalies"
description: "Which Armbian images are published per board on dl.armbian.com, plus anomalies: outdated boards, non-standard boards on the download, and supported boards missing an image."
---
# Download images

What we publish for download, from the source of truth
[`armbian-images.json`](https://github.armbian.com/armbian-images.json): image
counts per channel, and anomalies worth acting on — boards whose newest
download is behind the release, non-standard boards on the per-board download,
supported boards with no download image, and desktop images for boards without
video.

<!-- download-images:start -->

## Download images report

_Source: `https://github.armbian.com/armbian-images.json` — 2385 image assets across 453 boards, generated 2026-12-31 18:50 UTC._

## Overview

| channel | images | boards | version(s) |
| --- | --- | --- | --- |
| Community nightly | 965 | 267 | 26.11.0-trunk.181 |
| Download (dl.armbian.com, per-board releases) | 847 | 199 | 26.11.3, 26.11.11, 26.11.12 |
| CI nightly | 431 | 194 | 27.2.0-trunk.6 |
| Appliance images (kali/omv/homeassistant) | 141 | 116 | 26.11.10 |
| (orphaned — no repo) | 1 | 1 | 26.11.13 |

Current download release line: **26.11.12/26.11.11/26.11.3**.

## Non-standard boards

_**2** `csc`/`wip`/`tvb` boards with images on `dl.armbian.com` (the main per-board download)._

| board | support | newest version | name |
| --- | --- | --- | --- |
| radxa-dragonstation | `wip` | 26.11.11 | DragonStation |
| ztl-a568 | `csc` | 26.11.3 | A568 |

## Desktop images without video

_**7** boards whose inventory reports no video output yet have a desktop-variant image._

| board | name | desktop images (variant·branch·channel) |
| --- | --- | --- |
| easepi-r1 | EasePi-R1 | gnome·current·community, kde-plasma·current·community |
| hinlink-h68k | H68K | gnome·current·community, kde-plasma·current·community |
| hinlink-hnas | HNAS | gnome·current·community, kde-plasma·current·community |
| nanopi-r5c | NanoPi R5C | gnome·current·community, kde-plasma·current·community |
| nanopi-r5s | NanoPi R5S | gnome·current·community, kde-plasma·current·community |
| photonicat2 | Photonicat2 | gnome·current·community, kde-plasma·current·community |
| xiaobao-nas | xiaobao-nas | xfce·current·community |

<!-- download-images:end -->
