# Super Fertility - Anno 117: Pax Romana

[![Anno 117](https://img.shields.io/badge/Anno%20117-Pax%20Romana-red)](https://www.anno-union.com/games/anno-117-pax-romana/)
[![Version](https://img.shields.io/badge/version-1.6.0-blue)](https://github.com/peeweeh/anno-117-super-fertility/releases)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/mrfixit027)

Simple mod for Anno 117: Pax Romana that gives all 33 crop fields and reed gatherers one shared module limit of 64.

## 📋 Table of Contents
- [Features](#-features)
- [Installation](#-installation)
- [What Gets Changed](#-what-gets-changed)
- [Technical Details](#-technical-details)
- [Contributing](#-contributing)
- [Development](#-development)
- [License](#-license)

## ✨ Features

- **One Module Limit** - All 33 crop fields and reed gatherers share a limit of 64
- **33 Farm/Field Assets** - Latium, Albion, and Aegyptus fields, floodplain variants, and Reed Gatherers
- **Save Compatible** - Works with existing saves
- **Mod Compatible** - Clean ModOps, no conflicts
- **Lightweight** - Only modifies module limits, nothing else

## 📦 Installation

### For Players

1. Download the latest release from [mod.io](https://mod.io/g/anno-117-pax-romana) or [GitHub Releases](https://github.com/peeweeh/anno-117-super-fertility/releases)
2. Extract to your Anno 117 mods folder (typically `Documents/Anno 117 Pax Romana/mods/`)
3. Launch Anno 117 and enable the mod in-game
4. Start building your agricultural empire!

### For Developers

```bash
git clone https://github.com/peeweeh/anno-117-super-fertility.git
cd anno-117-super-fertility
```

## 🌾 What Gets Changed

All 33 crop fields and reed gatherers get a module limit of 64. Names and vanilla limits are read from the game data. Most vanilla limits are 60-180, so 64 lowers the cap on the largest farms; Roman Hemp, Albion Herbs, and the Riverbank Hemp and Oat variants (all 60) go up.

Animal pastures and Blue Lotus are not changed. They use 3-5 large plots, so 64 would be far too big. The Ceres blessing adds 50% on top, which takes 64 to 96.

| GUID | Game asset | Vanilla limit | Mod limit |
| --- | --- | --- | --- |
| 2200 | Field Roman Oats | 80 | 64 |
| 2669 | Field Roman Flax | 140 | 64 |
| 2693 | Field Roman Wheat | 140 | 64 |
| 2694 | Field Roman Grapes | 100 | 64 |
| 2698 | Field Roman Lavender | 180 | 64 |
| 2699 | Field Roman Olives | 160 | 64 |
| 2799 | Field Celtic Barley | 120 | 64 |
| 2800 | Field Celtic Dye Plants | 100 | 64 |
| 5849 | Marsh Celtic Reed | 140 | 64 |
| 5971 | Field Roman Celtic Flax | 120 | 64 |
| 5972 | Field Roman Celtic Wheat | 140 | 64 |
| 8579 | Field Roman Sandarac Wood | 120 | 64 |
| 23723 | Field Roman Celtic Grapes | 100 | 64 |
| 31750 | Field Roman Hemp | 60 (template) | 64 |
| 31762 | Field Roman Celtic Hemp | 80 | 64 |
| 31764 | Field Roman Celtic Herbs | 60 (template) | 64 |
| 151993 | Field Egyptian Barley | 120 | 64 |
| 151994 | Field Egyptian Sesame | 100 | 64 |
| 151997 | Riverbank Egyptian Reed | 100 | 64 |
| 152141 | Field Greco Roman Grapes | 100 | 64 |
| 152142 | Field Egyptian Flax | 120 | 64 |
| 152143 | Field Greco Roman Wheat | 140 | 64 |
| 152144 | Field Greco Roman Hemp | 80 | 64 |
| 152145 | Field Greco Roman Pomegranate | 160 | 64 |
| 152151 | Field Greco Roman Oats | 80 | 64 |
| 152152 | Field Greco Roman Lavender | 180 | 64 |
| 152153 | Field Greco Roman Olives | 160 | 64 |
| 155404 | Riverbank Egyptian Barley | 80 | 64 |
| 155405 | Riverbank Egyptian Flax | 80 | 64 |
| 155406 | Riverbank Egyptian Sesame | 70 | 64 |
| 155407 | Riverbank Greco Roman Wheat | 100 | 64 |
| 155408 | Riverbank Greco Roman Hemp | 60 | 64 |
| 155409 | Riverbank Greco Roman Oats | 60 | 64 |

### Why This Change?

- **Predictable layouts**: every supported farm and field uses the same cap
- **One value to tune**: a single number in `assets.xml` covers all targets

## 🎮 Usage

1. **Enable the Mod** - Activate in game mod manager
2. **Build or Upgrade Farms** - Supported farms use a module limit of 64
3. **Enjoy** - Plan your farm layouts around the shared limit

### Balance Notes

- Only affects module limits - production and costs unchanged
- Quality of life improvement, not a cheat mod
- Compatible with base game and other mods

## 🛠️ Technical Details

### How It Works

The mod uses ModOps in `assets.xml` to modify farm properties:

```xml
<ModOp Type="merge" GUID="[FARM_GUID]" Path="/Values/ModuleOwner/ModuleLimits/Main">
  <Limit>64</Limit>
</ModOp>
```

### Roman Hemp and Albion Herbs

Roman Hemp (GUID 31750) and Albion Herbs (GUID 31764) have no `ModuleLimits` node of their own and inherit 60 from their template, so a second ModOp adds the node under `ModuleOwner`.

### Why Merge Operations?

We use `Type="merge"` instead of `Type="replace"` to:
- Keep original asset structure intact
- Avoid conflicts with other mods
- Reduce mod file size
- Make updates easier

## 🤝 Contributing

Contributions welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details.

### Quick Start for Modders

See [DEVELOPMENT.md](DEVELOPMENT.md) for comprehensive documentation:

- Step-by-step guide to modifying farms
- GUID structure and asset pools
- Testing checklist and debugging tips
- Packaging for mod.io

## 📂 Development

### Project Structure

```
anno-117-super-fertility/
├── data/
│   └── base/
│       └── config/
│           └── export/
│               └── assets.xml           # Farm modifications
├── modinfo.json                         # Mod metadata
├── README.md                            # This file
├── CONTRIBUTING.md                      # Contribution guide
├── DEVELOPMENT.md                       # Technical docs
└── LICENSE                              # MIT License
```

### Building for Release

See [DEVELOPMENT.md](DEVELOPMENT.md#modio-packaging) for complete packaging instructions.

```bash
# Quick package command (auto-detects version from modinfo.json)
zip -r super-fertility-v$(jq -r '.Version' modinfo.json).zip \
  modinfo.json data/ README.md LICENSE \
  -x "*.git*" "*.github*" "*.vscode*" "*plans/*" "*references/*" "*scripts/*" "*.zip"
```

### Versioning

Follow [Semantic Versioning](https://semver.org/):

- **MAJOR.x.x** - Breaking changes, incompatible with saves
- **x.MINOR.x** - New farm types/features, backward compatible
- **x.x.PATCH** - Bug fixes, balance tweaks

Before releasing:
1. Update `Version` in `modinfo.json`
2. Add entry to changelog below
3. Test in-game
4. Create release package
5. Upload to mod.io and GitHub

## 📝 Changelog
- Latest: **1.6.0 (2026-12-28)** – Blue Lotus back to 5 plots; six missing crop fields added.
- Full history: see [CHANGELOG.md](CHANGELOG.md).

## 📜 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## 🙏 Credits

- **Modding Framework** - Anno modding community
- **Inspiration** - Players wanting more agricultural productivity
- **Support** - ☕ [Buy me a coffee on Ko-fi](https://ko-fi.com/mrfixit027)

## 🔗 Links

- [mod.io Page](https://mod.io/g/anno-117-pax-romana)
- [Anno Discord](https://discord.anno-mods.dev)
- [Modding Guide](https://github.com/anno-mods/modding-guide)

---

## 📝 mod.io Submission Guide

When uploading to mod.io, use these details:

**Name:** Super Fertility

**Summary:** One shared module limit of 64 for all 33 crop fields and reed gatherers across Latium, Albion, and Aegyptus

**Description:** paste the contents of [modio.html](modio.html)

**Tags:** farms, modules, quality-of-life, layout, organization, agriculture

**Maturity Rating:** Everyone

**File to Upload:** `super-fertility-v1.6.0.zip` (from GitHub Releases)

**Gallery Images:** Upload the banner and `img/modio-sales-1.6.0.jpg` TL;DR card.

**Changelog:**
```
## [1.6.0] - 2026-12-28
- Blue Lotus (GUID 152107) is back to its vanilla limit of 5: it is a pasture with large plots, so 64 (96 with the Ceres +50% blessing) was far too big
- Added the six crop fields that were missing: Sandarac (8579), Albion Herbs (31764), Aegyptus Flax (152142, riverbank 155405), Grapes (152141) and Lavender (152152)
- Every crop field and reed gatherer in the game, 33 in total, now has the limit of 64; animal pastures stay vanilla

## [1.5.0] - 2026-12-11
- One shared module limit of 64 for all 28 supported farm and field assets (was 72, and 100 for the Aegyptus Reed Gatherer)
- Fixed Roman Hemp (GUID 31750), whose limit was never applied

## [1.4.0] - 2026-11-10
- Added Aegyptus Wheat Farm GUIDs 152143 and 155407 at 72 modules
- Total supported module-limit assets: 28

## [1.3.0] - 2026-11-09
- Added Hemp Farm variant GUIDs 31750, 152144, and 155408 at 72 modules
- Total supported module-limit assets: 26

## [1.2.0] - 2026-11-09
- Added Aegyptus Reed Gatherer GUID 151997 with a 100-module limit; Albion Reed Gatherer remains at 72
- Total supported module-limit assets: 26

## [1.1.0] - 2026-11-09
- Added Aegyptus Barley, Oat, Sesame, Olive, Pomegranate, and Blue Lotus farm targets, including floodplain field variants
- Removed invalid GUID 31764 (Herb Garden)
- Total supported module-limit assets: 22

## [1.0.2] - 2025-12-20
- Documentation fixes to match actual ModOps (72-limit only; no production or maintenance tweaks)
- Corrected Albion farm GUID reference in table
- Updated release badge and packaging target

## [1.0.1] - 2025-12-20
- Updated release workflow for better mod.io compatibility
- Improved GitHub release automation

## [1.0.0] - 2024-11-22
- Initial release
- Increases module limit to 72 for all farm types (7+2=9!)
- Affects 14 different farm buildings across Latium and Albion
```

## mod.io upload

- **Name:** Super Fertility
- **Summary:** One number to rule them all: all 33 crop fields and reed gatherers get a module limit of 64. No favourites, no drama, pastures left alone.
- **Release notes:** Blue Lotus has been talked down from its 96-plot ocean back to 5. Six forgotten crops found behind the sofa and given their 64.
- **Description:** contents of [modio.html](modio.html)
- **Tags:** gameplay, farming, quality-of-life
- **Gallery:** [img/modio-sales-1.6.0.jpg](img/modio-sales-1.6.0.jpg)

---

Made with ⚡ for the Anno community
