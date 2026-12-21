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

_Source: `https://github.armbian.com/armbian-images.json` — 2607 image assets across 437 boards, generated 2026-12-21 16:52 UTC._

## Overview

| channel | images | boards | version(s) |
| --- | --- | --- | --- |
| Download (dl.armbian.com, per-board releases) | 972 | 184 | 5 versions (…26.11.9) |
| Community nightly | 952 | 254 | 26.11.0-trunk.137, 26.11.0-trunk.138 |
| CI nightly | 405 | 181 | 26.11.0-trunk.176 |
| Appliance images (kali/omv/homeassistant) | 277 | 147 | 26.11.8 |
| (orphaned — no repo) | 1 | 1 | 26.11.10 |

Current download release line: **26.11.9/26.11.7/26.11.3**.

## Non-standard boards

_**1** `csc`/`wip`/`tvb` boards with images on `dl.armbian.com` (the main per-board download)._

| board | support | newest version | name |
| --- | --- | --- | --- |
| ztl-a568 | `csc` | 26.11.3 | A568 |

## Missing download images

_**1** `conf` (standard-support) boards absent from `dl.armbian.com` — only nightly/appliance, or nowhere._

| board | name | present in |
| --- | --- | --- |
| bananapim1plus | Banana Pi M1+ | CI, Community |

## Desktop images without video

_**1** boards whose inventory reports no video output yet have a desktop-variant image._

| board | name | desktop images (variant·branch·channel) |
| --- | --- | --- |
| radxa-e20c | E20C | gnome·vendor·community, kde-plasma·vendor·community |

<!-- download-images:end -->
