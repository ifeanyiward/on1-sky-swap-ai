<h1 align="center">On1 Sky Swap AI - Sky Replacement and Relighting on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0a65c2?style=flat" alt="Version v1.0"></p>

<p align="center"><i>On1 Sky Swap AI - sky replacement, AI segmentation, foreground relighting, Windows photo editor</i></p>

<p align="center"><img src="./assets/cover.png" alt="On1 Sky Swap AI on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Run the Setup</h2>

<p align="center">
  <a href="https://ifeanyiward.github.io/on1-sky-swap-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added edge-aware relighting to the Sky Swap AI panel so foreground shadows and highlights track the new horizon gradient.
* Fixed a crash when batch-replacing skies across mixed JPEG and HEIC files in the Export dialog.
* Improved mask refinement speed by roughly 30% on CPUs without AVX2 support.
* Added support for 10-bit TIFF exports with embedded sky replacement masks.
* Removed the legacy Sky Library 1.x converter from the Migration menu; existing libraries are now read directly.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-11 | Horizon-aware relighting, 10-bit TIFF export, mask edge fixes |
| 2026.2 | 2026-01-27 | New sky library format, batch HEIC support, faster segmentation |
| 2026.1 | 2025-11-18 | Undo history for sky stacks, Windows 11 taskbar previews |
| 2025.4.2 | 2025-09-30 | Fixed RAW file sky alignment, improved mask feathering |
| 2025.4 | 2025-08-12 | Sky Stack presets, per-photo horizon lock, GPU memory fix |

## Core features

* Replaces sky regions in photo layers using AI segmentation on both RAW and JPEG sources.
* Relights foreground objects from the new sky gradient with adjustable shadow falloff.
* Carries editable sky stacks per photo so multiple skies can be toggled non-destructively.
* Exports a matching mask alongside the final image as a TIFF or PSD layer.
* Aligns the new horizon using detected horizon lines in single or batch mode.
* Supports JPEG, TIFF, PSD, HEIC, and common camera RAW formats on import.
* Applies sky swaps across folders from the Batch dialog with per-file overrides.
​
## Migration from previous versions

Version 2026.2 replaced the old Sky Library database with a folder based sky library and dropped the Sky Library 1.x converter menu item. Existing sky collections and per-photo sky stacks move across automatically, but any custom horizon presets saved under the 2025.4 settings tree need to be re-exported. Batch jobs saved in 2025.x will not open until they are rebuilt in the 2026 Batch dialog.

Back up the `%APPDATA%\On1\SkySwap` folder before upgrading, then run the 2026.2 installer over the existing installation. On first launch, use the Import Legacy Sky Library command to copy skins, stack entries, and presets from the previous folder, and confirm the migration report before deleting the old backup.

## FAQ

### Do sky stacks work with RAW files from multiple camera bodies in one batch?
Yes. The Batch dialog matches sky regions per file and applies the chosen stack to each RAW file independently, keeping per-body overrides in the job log.

### Can I export just the replacement mask without the edited photo?
Select Mask Only in the Export dialog and choose TIFF or PSD to write the sky mask as a separate layer file.

### How does relighting respond to manually painted foreground masks?
Relighting uses the intersection of the AI segmentation mask and any brush edits, so painted corrections take precedence in edge areas.

### Where are my custom sky libraries stored after the upgrade?
Sky libraries move to `%APPDATA%\On1\SkySwap\Libraries` and appear in the Sky Browser sidebar on first launch.

## Notes

On1 and Sky Swap AI are trademarks of On1 Software. Windows is a trademark of Microsoft Corporation. This page documents release history for On1 Sky Swap AI on Windows 10 and Windows 11.

<!-- m:9c6bba795b -->

