# Functional Storage Parity Manifest (`PARITY.md`)

- **Mod ID / Repo:** `functionalstorage` (`MarrowMC/functionalstorage`)
- **Upstream:** `https://github.com/Buuz135/FunctionalStorage`
- **Pinned tag / version:** `26.1-1.6.6` (branch `26.1.2`, Minecraft `26.1.2`)
- **Pinned commit SHA:** `ed353f271174c501c17d446a7b0e2e031a0d6635`
- **License:** MIT (`Copyright (c) 2021 Buuz135, Rid`, `LICENSE` blob `f414f865ce1550b6c40b551b4dfda10c8d1bc7a0`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow `v0.3.8` (`sdk: "^0.3.7"`, verified on `snap-bb690a97`, `SDK_SCHEMA_HASH = 0xEFD215AE648041DD`)
- **Status:** `100%` complete (`0` `todo`, `0` `blocked`, `0` stubs).

## Summary Counts

| Surface | Upstream `26.1-1.6.6` | Implemented | Remaining |
|---|---:|---:|---:|
| Placeable blocks | 52 | 52 (`MBSP`, `MBLX`, `BlockSound`, `PUSH_IMMOVEABLE`) | 0 |
| Block items | 52 | 52 (incl. 10 `marrow:retextured` framed items) | 0 |
| Standalone items (tools + upgrades) | 17 | 17 (2 tools + 7 storage + 8 utility) | 0 |
| Creative tab (`functionalstorage:main`) | 1 (69 items) | 1 (69 items, icon `storage_controller`) | 0 |
| Recipes (standard shaped / shapeless / smithing) | 47 (43 / 3 / 1) | 47 | 0 |
| Recipes (custom `marrow:custom_crafting`) | 28 (1 framed + 5 copy + 3 woodless + 19 empty-drawer) | 28 (27 with shaped recipe-book display) | 0 |
| Custom compacting rules | 6 | 6 (`data/functionalstorage/compacting/*.json`, reloadable) | 0 |
| Tags (`c:*` / `minecraft:*` / `functionalstorage:*`) | 13 (+1 `ignore_crafting_check`) | 14 (1 / 2 / 11, plus 314 `c:*` via `--include-c-tags`) | 0 |
| Loot tables | 52 | 52 | 0 |
| Recipe advancements | 74 | 74 | 0 |
| GUIs / screens | 3 (+ config + HUD hint) | 3 (Drawer/Fluid/Controller, Armory, Config) + Fluid HUD hint | 0 |
| Localizations (`lang/*.json`) | 11 | 11 (`en_us` + 10 translations, 0 em dashes) | 0 |
| Config options (common / client) | 16 (14 / 2) | 16 (14 / 2, persisted + `OPEN_CONFIG` screen) | 0 |
| Custom sounds / entities / effects / worldgen / keybinds / commands | 0 | 0 | 0 |

## 1. Blocks (52 total)

| Group | Count | IDs | Properties / Behavior | Status |
|---|---:|---|---|---|
| Wooden drawers (1x1, 1x2, 2x2) | 33 | `{oak,spruce,birch,jungle,acacia,dark_oak,crimson,warped,mangrove,cherry,pale_oak}_{1,2,4}` (upstream has no `bamboo`) | 24-way (`facing` 6-way + `subfacing` `PROP_DIR` + `locked` `PROP_BOOL`), base 32/16/8 stacks, 4 storage + 3 utility slots, hardness 2.0 / blast 3.0, axe, `Wood`, `PUSH_IMMOVEABLE`, `BLK_ATTACK_INTERACT`, `BLK_HAS_COMPARATOR`, `BLK_EMITS_REDSTONE` | `done` |
| Framed drawers (1x1, 1x2, 2x2) | 3 | `framed_{1,2,4}` | Same as wooden drawers + 3-material `side`/`front_divider`/`front` (`RENDER_TRANSLUCENT`, `Gpu.set_block_materials`, `marrow:retextured`) | `done` |
| Fluid drawers (1x1, 1x2, 2x2) | 3 | `fluid_{1,2,4}` | 24-way + `locked`, base 32/16/8 B (mB exact), 4 storage + 3 utility slots, hardness 1.5 / blast 6.0, pickaxe, `Stone`, water/lava/milk buckets + water bottles + held fluid drawer transfer, `PORT_DOMAIN_FLUID` | `done` |
| Framed fluid drawers (1x1, 1x2, 2x2) | 3 | `framed_fluid_{1,2,4}` | Same as fluid drawers + 3-material framing (untinted recessed tank interior) | `done` |
| Compacting drawers (3-tier) | 2 | `compacting_drawer`, `compacting_framed_drawer` | 24-way + `locked`, base 8 (`64*9*9*mult` or `64*9*mult` for 2-tier), 3 storage + 3 utility slots, single pooled base-unit count, `/reload` recalculation | `done` |
| Simple compacting drawers (2-tier) | 2 | `simple_compacting_drawer`, `framed_simple_compacting_drawer` | 24-way + `locked`, base 8, 3 storage + 3 utility slots, slot 0 bottom / slot 1 top | `done` |
| Storage controllers | 2 | `storage_controller`, `framed_storage_controller` | 4-way `facing` + `locked`, 4 range upgrade slots, hardness 5.0 / blast 6.0, pickaxe, `Metal`, wireless linking, priority DESC / distSq ASC, item + fluid `PortBus` | `done` |
| Controller access points | 2 | `controller_extension`, `framed_controller_extension` | 4-way `facing` + `locked`, delegates RMB/GUI/lock/options/item+fluid `PortBus` to linked controller | `done` |
| Armory cabinet | 1 | `armory_cabinet` | 4-way `facing`, 4,096 unstackable slots (configurable), sparse sorted storage, `isCertifiedResource` filter, searchable scrollable 8x4 GUI, `PortBus`, vault-backed break/reload `MCP1` preservation | `done` |
| Ender drawer | 1 | `ender_drawer` | 24-way + `locked`, global cross-dimension shared frequency (`32*64*4 = 8,192` base), 0 storage + 3 utility slots, absorbs `void_upgrade` per frequency, hardness 22.5 / blast 600.0, light 7 | `done` |

Note on blockstate property names: upstream Titanium uses `subfacing` for the front face and `facing` for the UP/DOWN roll. This port binds `facing` (`STATE_FACING_6`) to the front face and `subfacing` (`PROP_DIR`) to the UP/DOWN roll (with `blockstates/*.json` mapped identically) so native placement, rotation, and mirroring work with zero flicker.

## 2. Standalone Items (17 total)

| Item | ID | Behavior | Status |
|---|---|---|---|
| Linking Tool | `linking_tool` | Max stack 1, `Single`/`Multiple`, `Add`/`Remove`, controller bind, 2-corner AABB link (node-scan, OOM-safe), Ender LMB copy / RMB paste with 2-step `ender_safety` warning, 4-layer `custom_model_data` tint, dynamic glint in Ender mode, 3D controller overlay, `ITEM_NO_CREATIVE_BREAK` | `done` |
| Configuration Tool | `configuration_tool` | Max stack 1, 5 modes (`Locking`, `ToggleNumbers`, `ToggleRender`, `ToggleUpgrades`, `Indicator` `0..=3`), sneak+RMB air cycle, propagates via controller/extension, offhand auto-configure on drawer placement (except Ender), 2-layer `custom_model_data` tint | `done` |
| Storage Upgrades (6) | `copper_upgrade`, `gold_upgrade`, `diamond_upgrade`, `netherite_upgrade`, `iron_downgrade`, `max_storage_upgrade` | Exact `SizeProvider` math (x8/x16/x24/x32, fluid `/2`, range `/4`, iron `SetBase(1)`, max `i32.MAX`), colored names via `TOOLTIP_KIND_NAME` (animated HSV rainbow Netherite), glint on `max_storage_upgrade`, removal guard, 1.6.6 in-place swap, RMB higher-tier auto-swap | `done` |
| Creative Vending Upgrade | `creative_vending_upgrade` | Glint, infinite extract, voids matching inserts, safe with `void_upgrade` (1.6.6), preserves real stored amount on removal (zero dupe), respects `creative_vending_denylist` and `creative_vending_upgrade_incompatible` | `done` |
| Collector Upgrade | `collector_upgrade` | Directional (default `NORTH`), collects item entities in adjacent block every `upgrade_tick` (atomic `entity_item_take`), picks up water/lava source blocks (including waterlogged blocks) every `upgrade_tick * 3` | `done` |
| Puller & Pusher Upgrades | `puller_upgrade`, `pusher_upgrade` | Directional, moves items and fluids every `upgrade_tick` across FS blocks, cross-mod `PortBus`, and vanilla containers (`storage_transfer_ex`), simulate-before-commit, shapeless mutual conversion recipes | `done` |
| Void Upgrade | `void_upgrade` | Max 1 per drawer, voids excess matching items/fluids, adds virtual `+1` void slot, absorbed permanently by Ender Drawer frequency | `done` |
| Redstone Upgrade | `redstone_upgrade` | Slot-targeted (`0..=3`), RMB cycle in Drawer GUI and any vanilla GUI, emits exact upstream weak redstone signal on all 6 faces | `done` |
| Generator Upgrades (3) | `dripping_upgrade`, `water_generator_upgrade`, `obsidian_upgrade` | 20 mB lava / 20t, 2,000 mB water / 1t, 1 obsidian / 300t | `done` |

Directional & redstone upgrades support: `onCraftedBy` default init (`EV_FLAG_ITEM_CRAFTED`), sneak+RMB on any block face to set direction (`ITEM_USE_FIRST`), RMB in any vanilla GUI (`EV_FLAG_ITEM_STACK_ON_ME`), and RMB inside the Drawer GUI utility/inventory slots.

## 3. Rendering, GUIs, Tooltips & Interop

| Feature | Status | Notes |
|---|---|---|
| 18 flattened composite block models + 52 standard models + 17 item models | `done` | Pure vanilla JSON, zero loader-specific model loaders |
| 24-way 3D item icons, counts, mini upgrade icons, `void` icon | `done` | `Gpu.world_item_draw` + `Gpu.world_text_draw`, lifted count above indicator bar |
| `indicator.png` fill-level bars (modes 0, 1, 2, 3) | `done` | Real upstream MIT PNG via `Gpu.vfx_draw` with exact UV progress crop |
| Animated 3D `FluidDrawer` rendering (water, lava, milk, modded) | `done` | Runtime-loaded vanilla `water_still.png` / `lava_still.png` via `Data.read_data_resource`, `Data.fluid_tint`, clean-room 16x16 milk, 0.3 alpha locked-empty ghost, min visible sliver |
| 3-material framed blocks (world + item icons) | `done` | `Gpu.set_block_materials` (`MAT_MATCH_TINT_INDEX` 0/1/2) + `marrow:retextured` |
| `LinkingTool` 3D controller range + linked-drawer + multi-link overlay | `done` | White `BEAM_NO_DEPTH` outlines + green range wireframe + translucent green filled box |
| Drawer / Fluid / Compacting / Ender / Controller GUI (`176x184`) | `done` | Native `SPR_PANEL_LIGHT` 9-slice, 48x48 front sprite preview, `LOCKED`/`VOID`/`CREATIVE` badges, `Priority` box, upgrade slots, Ender 5-item frequency strip, JEI exclusion rect |
| Armory Cabinet GUI (`176x184`) | `done` | 8x4 scrollable grid, search (name, ID, and tooltip lines/enchantments), pixel scrollbar, `used/cap` counter, colored `Ui.item_tooltip_lines` hover tooltips in `UiLayer.Tooltip` (Armory, upgrade, and player inventory slots) |
| Config GUI (`OPEN_CONFIG`, `has_config_screen: true`) | `done` | All 16 options in one recessed scrollable well with `-`/`+`, `Reset`, `Done` |
| Fluid Drawer crosshair HUD hint | `done` | Sharp-cornered Minecraft tooltip plate when holding a fluid container |
| `HOOK_ITEM_TOOLTIP` + inline `TooltipCmdBuilder` strips | `done` | Filled drawer item icons + counts, Ender 5-item frequency strip, fluid contents, framed materials, upgrade stats, relative direction, rainbow Netherite name |
| `PortBus` (item + fluid) + vanilla hopper/dropper + comparator + redstone | `done` | `PORT_FLAG_DYNAMIC` (`.PortIo`), verified live with vanilla hoppers, comparators, and `tomsstorage` co-load (zero Ender double-count) |
| Save/load (`FSW1` v1) + `MCP1` persistence | `done` | CRC-32 verified, external `MCP1` export/remap, embedded `MCP1` on broken drawers, vault-backed 4,096-slot Armory Cabinet (zero-dupe Survival claim, Creative clone), no ghost screens |
| Optional third-party NeoForge-only compat (`FTBChunks`, `Jade`, `TOP`, `JEI` plugin, `Capabilities.*.ITEM`) | `n/a` | Standalone Marrow: replaced by `PortBus`, `marrow:custom_crafting` shaped recipe-book displays, JEI HUD exclusion rects, and held `FluidDrawer` <-> placed `FluidDrawer` transfer |

## 4. Verification Summary

- `marrow check . --strict-wiring`: `ok`, 0 violations, 0 cycles, 0 upward deps.
- `marrow test .`: `15/15` passed (including 2,000-step compacting fuzz, 1,500-step fluid mB fuzz, 1,000-step GUI click fuzz, 4,096-slot Armory vault round-trip, corrupt-blob CRC-32 reject, spoofed C2S reject, all 12 24-way orientations, `@budget(max_heap_allocs: 0)`, and `SimHost` lifecycle tests).
- `marrow fuse --compile . --release --include-c-tags` (`snap-bb690a97`): `2,657,920 B`, `mcnt=124`, `mtag=508`, `mrcp2=75`, `mmdl=139`, `mloc2=1633`, `314 c:* tags`.
- Live headless Minecraft `26.4.1` E2E (`--strict-input --strict-logs --require-runtime`, 0 traps, 0 missing assets, `1,492/1,492` total checks):
  - `01_interactions_and_persistence_720p`: `527/527` passed (`1280x720`, `guiScale: 2`, `relaunch=true`, Ender Drawer GUI, Armory Cabinet `Blade of Marrow` / `Sharpness V` hover tooltip and reload preservation; `snap-bb690a97`).
  - `02_framing_crafting_automation_720p`: `275/275` passed (`1280x720`, `guiScale: 2`, framed crafting, 11 woods, 24-way UP, puller/pusher/hopper/comparator/collector, tooltips; `snap-bb690a97`).
  - `03_ultrawide_3440x1440`: `110/110` passed (`3440x1440`, `guiScale: 3`; `snap-bb690a97`).
  - `coload_tomsstorage`: `112/112` passed (`1280x720`, `functionalstorage` + `tomsstorage` `PortBus` co-load, zero Ender double-counting; `snap-aa2a399d`, compatible with `v0.3.8`).
  - `demo_showcase`: `468/468` passed (`1280x720`, live gameplay capture for `functionalstorage-demo.webm`; `snap-aa2a399d`).

## 5. Intentional Adjustments & Minor Deferred P2 Notes

- **LGPL-2.1-only file excluded:** Upstream `TagWithoutComponentIngredient.java` (`LGPL-2.1-only`) was never read or copied; empty-drawer recipe matching in `recipes.blood` is clean-room from MIT recipe JSONs (see `THIRD_PARTY_NOTICES.md`).
- **Custom compacting path:** The 6 `custom_compacting` JSONs live under `data/functionalstorage/compacting/` (loaded via `Data.list_data_resources` and reloaded on `Data.data_revision()`) so vanilla `RecipeManager` does not log unknown-serializer errors under `--strict-logs`.
- **Armory Cabinet drop vault:** Broken 4,096-slot Armory Cabinets store their contents in `FsWorld.armory_vaults` keyed by a `u64` `vault_id` inside `functionalstorage:armory_vault` `MCP1` (claimed once on Survival place, cloned on Creative place) to avoid `MCP1` packet overflow and duplication.
- **Deferred P2 (`DrawerSpecialRenderer` 16x16 item-icon overlay):** `FramedSpecialRenderer` is implemented via `marrow:retextured` for all 10 framed blocks, and filled drawer contents render on hover via inline `TooltipCmdBuilder` item-icon strips and fluid lines (plus full 3D rendering in-world). Marrow does not yet expose a per-`ItemStack` `SpecialModelRenderer` for drawing tiny stored items/fluids directly on the 16x16 inventory/hand icon.
- **Deferred P2 (`getCloneItemStack` `MCP1` on pick-block):** `MarrowBlock.getCloneItemStack` currently supports static `cloneItemHash` or `set_block_imitate` to a `BlockState`, not returning a per-position `meta_id`. Creative middle-click pick-block returns the base unframed/empty drawer item (same behavior as `MarrowMC/storagedrawers`), while breaking a drawer preserves full `MCP1` framing, upgrades, and contents.
