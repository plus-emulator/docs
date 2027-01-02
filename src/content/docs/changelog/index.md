---
title: Changelog
description: What changed in PlusEMU, Volt, Volt Renderer and the installer, from the first release to today.
sidebar:
  order: -1
  label: Overview
---

This changelog lists the changes in every part of the hotel:

- **PlusEMU**, the emulator (server).
- **Volt**, the client, and **Volt Renderer**, the part of the client that draws rooms and avatars.
- **The installer**, which sets up and updates a hotel, and the **hotel files pack** it installs.
- **Atom CMS**, the hotel website.
- **The database migrator**, which moves an Arcturus or Morningstar hotel to PlusEMU.

The newest changes come first. Each page covers a few days and names the versions released in that time.

## Latest versions

- [PlusEMU 1.26.0](https://github.com/plus-emulator/PlusEMU/releases/tag/v1.26.0)
- [Volt 1.17.1](https://github.com/plus-emulator/Volt/releases/tag/v1.17.1)
- [Volt 2.1.0](https://github.com/plus-emulator/Volt/tree/next), not in the installer yet
- [Volt Renderer 1.12.0](https://github.com/plus-emulator/Volt-Renderer/releases/tag/v1.12.0)
- [Official plugins 1.10.0](https://github.com/plus-emulator/official-plugins/releases/tag/v1.10.0)
- [Installer 2.29.0](https://github.com/plus-emulator/plusemu-installer/releases/tag/v2.29.0)
- [Plus Manager 0.13.3](https://github.com/plus-emulator/plus-manager/releases/tag/v0.13.3)
- [Atom CMS 1.13.2](https://github.com/atom-projects/atom-cms/releases/tag/v1.13.2)
- [Atom Nuxt 1.6.2](https://github.com/atom-projects/atom-nuxt/releases/tag/v1.6.2)

To update a hotel, see [Update PlusEMU](/getting-started/updates/).

## All changes

- [27 December 2026 - 2 January 2027](/changelog/2027-01-02/): PlusEMU 1.24.0 to 1.26.0, Volt 2.1.0, Volt 1.17.0 and 1.17.1, Volt Renderer 1.12.0, Plus Manager 0.13.3.
- [20-27 December 2026](/changelog/2026-12-20/): PlusEMU 1.14.0 to 1.23.1, Volt 1.11.0 to 1.16.0, Volt Renderer 1.6.0 to 1.11.0, official plugins 1.5.0 to 1.10.0, installer 2.25.0 to 2.29.0.
- 5-19 December 2026: there is no page yet. See the [release notes on GitHub](#versions).
- [4 December 2026](/changelog/2026-12-04/): plugins and themes in PlusEMU 1.1.0, Volt 1.2.0, Volt Renderer 1.1.0 and installer 2.7.0.
- [30 November - 1 December 2026](/changelog/2026-12-01/): Volt 1.1.15 and 1.1.16, Volt Renderer 1.0.15 and 1.0.16.
- [27-30 November 2026](/changelog/2026-11-27/): PlusEMU 1.0.43 to 1.0.48, Volt 1.1.1 to 1.1.14, Volt Renderer 1.0.11 to 1.0.14, installer 2.5.1, Atom CMS 1.7.0 to 1.9.0, Atom Nuxt 1.0.1 to 1.2.0.
- [26 November 2026](/changelog/2026-11-26/) covers the mobile hotel, avatar dance and posture fixes, catalog icons, installer changes and Atom CMS updates.
- [23-25 November 2026](/changelog/2026-11-23/): PlusEMU 1.0.38 to 1.0.41, Volt 1.0.17 to 1.0.19, Volt Renderer 1.0.9, installer 2.4.0, Atom CMS 1.6.0.
- [18-22 November 2026](/changelog/2026-11-18/): PlusEMU 1.0.32 to 1.0.37, Volt 1.0.10 to 1.0.16, Volt Renderer 1.0.5 to 1.0.8, installer, Atom CMS.
- [9-18 November 2026](/changelog/2026-11-09/): PlusEMU 1.0.28 to 1.0.31, Volt 1.0.4 to 1.0.9, Volt Renderer 1.0.2 to 1.0.4, installer 2.3.0 and 2.3.1, Atom CMS.
- [31 October - 8 November 2026](/changelog/2026-10-31/): PlusEMU 1.0.26 and 1.0.27, Volt 1.0.1 to 1.0.3, Volt Renderer 1.0.1, installer 2.1.0 to 2.2.1.
- [27-30 October 2026](/changelog/2026-10-27/): PlusEMU 1.0.25, Volt 1.0.0, Volt Renderer 1.0.0, installer 2.0.1.
- [24-25 October 2026](/changelog/2026-10-24/): PlusEMU 1.0.24, installer 2.0.0.
- [20-23 October 2026](/changelog/2026-10-20/): PlusEMU 1.0.2 to 1.0.23, Volt 3.5.1, installer 1.4.0 to 1.7.0.
- [18-19 October 2026](/changelog/2026-10-18/): PlusEMU 1.0.0 and 1.0.1, installer 1.3.0.
- [15-17 October 2026](/changelog/2026-10-15/): the public launch, Builders Club, AIR client support, Volt Renderer 2.1.0, installer 1.2.1.
- [8-14 October 2026](/changelog/2026-10-08/): the first updates after the first release.
- [1-7 October 2026: first release](/changelog/2026-10-01/): the first public builds of PlusEMU and Volt.
- [Before the first release](/changelog/before-release/): what changed when we forked PlusEMU and Octane.

## Versions

PlusEMU used a date in its version until 19 October 2026, for example `v2026.10.17-1c63590`. Since then it uses normal version numbers, starting at 1.0.0.

Volt and Volt Renderer use normal version numbers since 30 October 2026, starting at 1.0.0. Before that, their releases carried the version and the build, for example `client-v3.5.1-83b02ae`. Volt 1.0.0 is the next release after `client-v3.5.1-83b02ae`, and `plusemu-update` installs it like any other update.

Each part counts its own version, so the numbers do not have to match. Use the newest release of each part. This changelog says when parts must be updated together.

All releases are on GitHub:

- [PlusEMU releases](https://github.com/plus-emulator/PlusEMU/releases)
- [Volt releases](https://github.com/plus-emulator/Volt/releases)
- [Volt Renderer releases](https://github.com/plus-emulator/Volt-Renderer/releases)
- [Installer releases](https://github.com/plus-emulator/plusemu-installer/releases)
