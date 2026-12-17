<p align="center">
  <img src="./ashfall-icon.png" width="128" height="128" alt="AshFall">
</p>

<h1 align="center">AshFall</h1>

<p align="center">
  A LineageOS 24.0 (Android 17) ROM for the <strong>Retroid Pocket 5</strong>
  (Snapdragon 865 / SM8250).<br>
  Starts as a self-built GSI, grows into a full device ROM.
</p>

## Screenshots

| | |
|---|---|
| ![AshFall launcher](screenshots/home.png) | ![AshFall settings](screenshots/ashfall-settings.png) |
| **Home:** the controller-first AshFall launcher | **AshFall settings:** handheld controls in one place |
| ![Controller and Fusion](screenshots/controller.png) | ![Power presets](screenshots/power.png) |
| **Controller:** test, calibrate and Fusion player slots | **Power:** CPU/GPU presets and stress tools |

## Repositories

| Repository | What it is |
|---|---|
| [**ashfall**](https://github.com/ashfall-rom/ashfall) | Source: build tooling, contracts and the hardware notes |
| [**ashfall-install**](https://github.com/ashfall-rom/ashfall-install) | One-command installer for the RP5, checksum-pinned |
| [**rp5-vendor_boot**](https://github.com/ashfall-rom/rp5-vendor_boot) | The exact `vendor_boot` we flash: provenance, DTBs, pinned images |

## Start here

* **Installing on a device** — [ashfall-install](https://github.com/ashfall-rom/ashfall-install):
  one command, no build tools, verifies every checksum.
* **Building it** — [ashfall](https://github.com/ashfall-rom/ashfall/blob/main/docs/PLAN.md):
  plan, decisions and repository contracts.
* **Booting it** — [rp5-vendor_boot](https://github.com/ashfall-rom/rp5-vendor_boot):
  what is changed in `vendor_boot` and what is not.

## Brand

The mark is a geometric **A** in two drifting ash strokes on a warm bloom: one
glyph, three colours (Ember `#FF8A3D`, Ash `#EDE9E4`, Soot `#0B0C0F`). Assets,
sizes and regeneration live in
[`ashfall/assets/brand`](https://github.com/ashfall-rom/ashfall/tree/main/assets/brand).
