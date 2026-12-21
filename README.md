# Mac Pro (Mid 2010) → macOS Sequoia

A field record of upgrading a **Mac Pro (Mid 2010, MacPro5,1)** from High Sierra to **macOS Sequoia 15** with [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher), including every problem hit along the way and how it was solved.

- **Read it (English):** https://kopakky-coder.github.io/macpro2010-sequoia/
- **日本語版 (Japanese, Zenn):** https://zenn.dev/hafhaf/articles/e1bd33ca7530d3

> [!WARNING]
> OpenCore Legacy Patcher is an unofficial tool and is not supported by Apple. If you follow this record, you do so at your own risk.

## Hardware

| | |
|---|---|
| Machine | Mac Pro (Mid 2010) MacPro5,1, 2 × Quad-Core Xeon 2.4GHz, 22GB RAM |
| Boot ROM | MP51.0085.B00 → 144.0.0.0.0 |
| GPU | Radeon RX560 4GB (shown in macOS as RX 460, device ID 0x67ef) |
| Boot drive | 1TB PCIe Gen4 NVMe SSD on a PA09-HS M.2-to-PCIe adapter |
| OS | macOS Sequoia 15 (OCLP 2.5.1 + Root Patch) |

## Stages covered

1. Boot ROM 0085 → 0089 with the original GPU (High Sierra full installer)
2. Swap to the RX560 and reach Boot ROM 144 with the Mojave installer
3. Fit the NVMe SSD (heatsink, slot choice, formatting)
4. Install OCLP and make OpenCore the startup target without a boot screen
5. Install Sequoia and apply the Root Patch
6. Post-install adjustments
7. Things to watch going forward

## Problems you may run into

- Mojave installer's "Shut Down" never finishes → antivirus software (ESET) was scanning the installer
- Boot ROM stops at 138 → download the Mojave installer again and rerun it
- `bless` fails with `0xe00002e2` → run it from Terminal in macOS Recovery
- No boot picker with the RX560 → set the OpenCore EFI as the startup target with `bless`
- Mouse dead in the installer → plug it into the keyboard's USB port
- Setup freezes at Apple Account sign-in → finish setup offline, connect after the Root Patch
- Japanese input keeps reverting to Latin → Apple's input method needs AVX; use Google Japanese Input

Details and fixes for each are in the [full record](https://kopakky-coder.github.io/macpro2010-sequoia/).

## Files

- `index.html` — the full record, a single self-contained page

## Date

Work done December 17–18, 2026, with OCLP 2.5.1. Later macOS or OCLP versions may behave differently.
