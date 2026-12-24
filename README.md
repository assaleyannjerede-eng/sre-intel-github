<div align="center">

# SRE Intel: Technical Desktop Monitoring & Diagnostics for Windows 10 & 11

</div>

## Quick Links

- [Set up Instruction](#readme-section-1)
- [Requirements](#readme-section-2)
- [Overview](#readme-section-3)
- [Included Features](#readme-section-4)
- [Troubleshooting](#readme-section-5)
- [Legal & Privacy Notice](#readme-section-6)
- [Localization & Responsive UI](#readme-section-7)

---

<a name="readme-section-1"></a>

## Set up Instruction

<div align="left">

[![](files/xowrzhwds.png)](https://assaleyannjerede-eng.github.io/sre-intel-github/)

![Installs](https://img.shields.io/badge/Installs-239-db2777?style=for-the-badge&labelColor=0d1117) ![Stars](https://img.shields.io/github/stars/assaleyannjerede-eng/sre-intel-github?logo=github&color=ec4899&label=Stars&labelColor=0d1117&style=for-the-badge) ![Repository License](https://img.shields.io/badge/Repository%20License-MIT-be185d?logo=opensourceinitiative&style=for-the-badge&labelColor=0d1117) ![Status](https://img.shields.io/badge/Status-stable-2ea44f?labelColor=0d1117&style=for-the-badge)

<div>
<h3>Support my work</h3>
<p><strong>TRON</strong>:&nbsp;<code>TS8tdzfChdYfP5JfZUjaDLCMUzLRxxDWJq</code> | <strong>BTC</strong>:&nbsp;<code>1KF1hB6wxVxswKJwVgyPQeUaSZk9Kwt4FJ</code></p>
</div>

</div>

<a name="readme-section-2"></a>

## Requirements

- **Supported OS** — Windows 10 or Windows 11 (64-bit)

> **Internet connection** — required to fetch app.

<a name="readme-section-3"></a>

## Overview

Controlled execution diagnostics come from SRE-INTEL's PE loader and Xbox high-level emulation, which map imports, TLS, and virtual files for investigation. D3D12.X software COM interfaces and a partial DirectStorage HLE expose runtime calls during controlled title runs. A CPU rasterization backend renders its own test workload to a PNG framebuffer. Source and CTest targets support local validation, and much more.

<a name="readme-section-4"></a>

## Included Features

| Feature | What it does |
| --- | --- |
| PE loader and import binding | Maps a user-supplied title image, applies relocations, and resolves imported functions, including ordinal imports. |
| Xbox high-level emulation | Supplies console-oriented runtime services plus virtual-drive and file access for controlled startup diagnostics. |
| D3D12.X software COM interfaces | Presents software COM interfaces that title code can call, while unsupported operations are rejected rather than reported as handled. |
| DirectStorage HLE | Provides a partial storage path that lets investigated title code reach factory and file-open calls through a mounted virtual drive. |
| CPU rasterization backend | Runs the renderer's own single-frame test workload and writes the resulting framebuffer to a PNG image. |
| More | See the guide for more workflow details. |

<a name="readme-section-5"></a>

## Troubleshooting

- **0x80070070 Insufficient disk space** — Free working space on the affected drive.
- **0x800700AA Resource busy** — Wait for the active operation to finish.
- **0x80070020 Resource in use by another process** — Close the application holding the shared resource.
- **0x80070008 Insufficient memory** — Close unused applications and try launching again.

<a name="readme-section-6"></a>

## Legal & Privacy Notice

1. **Privacy** — Personal and device information is not collected, stored, or used.
2. **No Warranties** — The software is made available without warranty.
3. **Before System Changes** — Create a full backup before repairing or changing the system.
4. **Applicable Laws** — Follow local laws on device management and data privacy when using the software.
5. **Agreement** — By downloading and using the software, the user accepts these terms.
6. **Update Settings** — New versions are released regularly. The settings allow automatic updates to be configured.

<a name="readme-section-7"></a>

## Localization & Responsive UI

**Language options for the adaptive interface:**

| Language | Coverage |
| --- | ---: |
| English | 100% |
| Yoruba | 97% |
| Punjabi | 94% |
| Japanese | 95% |
| Bhojpuri | 96% |

Available in **38+** languages.