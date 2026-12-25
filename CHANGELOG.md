# Changelog

## 2026-12-25 v0.0.1

### Highlights

- Initial unofficial Marrow port of Functional Storage `26.1-1.6.6` (`ed353f27`) by Buuz135 and Rid for standalone vanilla Minecraft `26.4.1`.
- Complete parity across all 52 blocks, 17 tools and upgrades, 81 recipes (including 28 `marrow:custom_crafting` recipes and 6 reloadable custom compacting rules), 14 tags, 52 loot tables, 74 recipe advancements, and 11 localizations.
- Verified live on Minecraft `26.4.1` at `1280x720` (`guiScale: 2`, with save/quit/relaunch persistence), `3440x1440` (`guiScale: 3`), and co-loaded with Tom's Simple Storage over `PortBus`.

### Storage & Automation

#### Improvements

- Added 1x1, 1x2, and 2x2 item drawers for all 11 upstream wood types plus framed variants, with full 24-way orientation, RMB deposit, double-RMB deposit-all, LMB single extract, and Shift+LMB stack extract.
- Added 3-tier Compacting and 2-tier Simple Compacting Drawers (plus framed variants) with dynamic 2-way 2x2/3x3 recipe lookup, 6 reloadable custom compacting rules, and single-pool conservation.
- Added 1x1, 1x2, and 2x2 Fluid Drawers (plus framed variants) with exact mB accounting, water/lava/milk bucket and water-bottle fill/drain, held fluid-drawer transfer, and `PORT_DOMAIN_FLUID` `PortBus` support.
- Added Storage Controller and Controller Access Point (plus framed variants) with wireless linking, upgrade-scaled range, priority sorting, and unified item and fluid `PortBus` access.
- Added Ender Drawer with global cross-dimension shared frequencies, 2-step overwrite protection, permanent void-upgrade absorption, and controller deduplication to prevent double-counting.
- Added Armory Cabinet supporting 4,096 unstackable items with vault-backed `MCP1` component preservation across break, replace, and world reload.
- Added all 7 storage upgrades (Copper, Gold, Diamond, Netherite, Iron Downgrade, Max Storage, Creative Vending) with removal guards, in-place swapping, and denylist tag enforcement.
- Added all 8 utility upgrades (Collector for items and fluid sources, Puller, Pusher, Void, slot-targeted Redstone, Dripping, Water Generator, Obsidian Generator), vanilla hopper/dropper interop, and comparator output.

### Tools, Rendering & UI

#### Improvements

- Added Linking Tool (`Single`/`Multiple`, `Add`/`Remove`, Ender frequency copy/paste, dynamic 4-layer tint and glint) with 3D linked-drawer outlines and controller-range box rendering.
- Added Configuration Tool (`Locking`, `Hide/Show Amounts`, `Hide/Show Renders`, `Hide/Show Upgrades`, `Indicator` modes `0..=3`) with dynamic tint, controller propagation, and offhand auto-configure on placement.
- Added 3-material framed crafting (`side`, `front`, optional `front_divider`) with live `marrow:retextured` item icons, chunk-baked `Gpu.set_block_materials`, and preserved drawer contents.
- Added animated 3D fluid rendering using runtime-loaded vanilla `water_still` and `lava_still` textures, `Data.fluid_tint`, and a clean-room milk texture, plus `indicator.png` fill-level bars and mini upgrade icons.
- Added native Minecraft 9-slice Drawer, Fluid, Controller, Armory Cabinet (searchable 8x4 grid with scrollbar and item hover tooltips), and Config (`OPEN_CONFIG`) screens, plus the Fluid Drawer crosshair HUD hint.
- Added dynamic item tooltips with inline item-icon and Ender-frequency strips, colored storage upgrade names (animated rainbow Netherite), and right-click direction/slot cycling in both vanilla and drawer GUIs.

### Credits

- Thanks to Buuz135, Rid, and all upstream Functional Storage contributors for creating and maintaining Functional Storage under the MIT license.
