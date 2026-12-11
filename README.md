# Super Fertility - Anno 117: Pax Romana

[![Anno 117](https://img.shields.io/badge/Anno%20117-Pax%20Romana-red)](https://www.anno-union.com/games/anno-117-pax-romana/)
[![Version](https://img.shields.io/badge/version-1.5.0-blue)](https://github.com/peeweeh/anno-117-super-fertility/releases)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/mrfixit027)

Simple mod for Anno 117: Pax Romana that gives 28 supported farm and field assets one shared module limit of 64.

## 📋 Table of Contents
- [Features](#-features)
- [Installation](#-installation)
- [What Gets Changed](#-what-gets-changed)
- [Technical Details](#-technical-details)
- [Contributing](#-contributing)
- [Development](#-development)
- [License](#-license)

## ✨ Features

- **One Module Limit** - All 28 supported farm and field assets share a limit of 64
- **28 Farm/Field Assets** - Latium, Albion, and Aegyptus fields, floodplain variants, Reed Gatherers, and Blue Lotus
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

All 28 supported farm and field assets get a module limit of 64. Names and vanilla limits are read from the game data. Most vanilla limits are 60-180, so 64 lowers the cap on the largest farms; Roman Hemp (60), the Riverbank Hemp and Oat variants (60), and Blue Lotus (5) go up.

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
| 23723 | Field Roman Celtic Grapes | 100 | 64 |
| 31750 | Field Roman Hemp | 60 (template) | 64 |
| 31762 | Field Roman Celtic Hemp | 80 | 64 |
| 151993 | Field Egyptian Barley | 120 | 64 |
| 151994 | Field Egyptian Sesame | 100 | 64 |
| 151997 | Riverbank Egyptian Reed | 100 | 64 |
| 152107 | Pasture Egyptian Blue Lotus | 5 | 64 |
| 152143 | Field Greco Roman Wheat | 140 | 64 |
| 152144 | Field Greco Roman Hemp | 80 | 64 |
| 152145 | Field Greco Roman Pomegranate | 160 | 64 |
| 152151 | Field Greco Roman Oats | 80 | 64 |
| 152153 | Field Greco Roman Olives | 160 | 64 |
| 155404 | Riverbank Egyptian Barley | 80 | 64 |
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

### Roman Hemp

Roman Hemp (GUID 31750) has no `ModuleLimits` node of its own and inherits 60 from its template, so a second ModOp adds the node under `ModuleOwner`.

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
- Latest: **1.5.0 (2026-12-11)** – One shared module limit of 64 for all 28 targets; fixed Roman Hemp (31750) so its limit is applied.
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

**Summary:** One shared module limit of 64 for 28 supported farms and fields across Latium, Albion, and Aegyptus

**Description:**
```html
<p style="text-align: center;"><a href="https://ko-fi.com/mrfixit027"><img src="https://storage.ko-fi.com/cdn/brandasset/kofi_button_red.png" alt="Ko-fi" width="200" /></a></p>
<p style="text-align: center;">⚠️ Found a bug? Report it on <a href="https://github.com/peeweeh/anno-117-super-fertility/issues">GitHub Issues</a> ⚠️</p>

<hr />

<p>Gives 28 supported farm and field assets one shared module limit of 64.</p>

<h3>🌾 WHAT YOU GET</h3>

<ul>
<li><strong>Module limit 64</strong> - the same cap on every supported farm and field</li>
<li><strong>28 Farm/Field Assets</strong> - Latium, Albion, and Aegyptus fields, floodplain variants, Reed Gatherers, and Blue Lotus</li>
<li><strong>Only module limits</strong> - production and costs are unchanged</li>
</ul>

<p><strong>Heads-up:</strong> vanilla limits are 60-180 on most of these farms, so 64 lowers the cap on the largest ones (for example Wheat 140, Lavender 180). Roman Hemp (60), the Riverbank Hemp and Oat variants (60), and Blue Lotus (5) go up. The full list is on GitHub.</p>

<h3>🎯 AFFECTED FARMS</h3>

<ul>
<li>Barley, Wheat, Oat, Hemp, and Sesame fields, including Aegyptus floodplain variants</li>
<li>Lavender, Flax, Dye Plant, and Grape fields</li>
<li>Olive Growers, Pomegranate Farms, and Blue Lotus</li>
<li>Reed Gatherers in Albion and Aegyptus</li>
</ul>

<h3>✨ WHY THIS MOD ROCKS</h3>

<ul>
<li>Predictable layouts - every supported farm uses the same cap</li>
<li>Save Compatible - Drop it in anytime</li>
<li>Mod Compatible - Clean ModOps, no conflicts</li>
<li>Not a cheat - only changes module limits</li>
</ul>

<p>Just enable the mod and plan your farm layouts 🌾</p>

```

**Tags:** farms, modules, quality-of-life, layout, organization, agriculture

**Maturity Rating:** Everyone

**File to Upload:** `super-fertility-v1.5.0.zip` (from GitHub Releases)

**Changelog:**
```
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

---

Made with ⚡ for the Anno community
