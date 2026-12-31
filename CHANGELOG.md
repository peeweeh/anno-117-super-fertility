# Changelog

All notable changes to this project are documented here. This project follows Semantic Versioning.

## [1.6.0] - 2026-12-28
- Mod description translated into 11 languages
- Blue Lotus (GUID 152107) is back to its vanilla limit of 5: it is a pasture with large plots, so 64 (96 with the Ceres +50% blessing) was far too big
- Added the six crop fields that were missing: Sandarac (8579), Albion Herbs (31764), Aegyptus Flax (152142, riverbank 155405), Grapes (152141) and Lavender (152152)
- Every crop field and reed gatherer in the game, 33 in total, now has the limit of 64; animal pastures stay vanilla

## [1.5.0] - 2026-12-11
- One shared module limit of 64 for all 28 supported farm and field assets (was 72, and 100 for the Aegyptus Reed Gatherer)
- Fixed Roman Hemp (GUID 31750): its limit was never applied because the asset has no ModuleLimits node; the node is now added under ModuleOwner
- Documented the game's asset names and vanilla limits (60-180 on most targets, so 64 lowers the cap on the largest farms)

## [1.4.0] - 2026-11-10
- Added Aegyptus Wheat Farm GUIDs 152143 and 155407 at 72 modules
- Corrected GUID documentation for Latium Wheat Farm variants 2693 and 5972
- Expanded the supported module-limit inventory to 28 assets

## [1.3.0] - 2026-11-09
- Added missing Hemp Farm variants GUID 31750, 152144, and 155408 to the 72-module targets
- Expanded the supported module-limit inventory to 26 assets

## [1.2.0] - 2026-11-09
- Added the Aegyptus Reed Gatherer (GUID 151997) with a 100-slot module limit; the Albion variant remains at 72
- Expanded the supported module-limit inventory to 23 assets

## [1.1.0] - 2026-11-09
- Added module-limit targets for Aegyptus Barley, Oat, and Sesame fields, their floodplain variants, Olive Grower, Pomegranate Farm, and Blue Lotus Plantation
- Removed GUID 31764 (Herb Garden), which has no farm module-limit path
- Expanded the supported module-limit inventory to 22 assets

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
- Affects 14 different farm buildings across Latium, and Albion
