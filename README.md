# Functional Storage (Unofficial Marrow Port)

An **unofficial Marrow port** of [Functional Storage](https://github.com/Buuz135/FunctionalStorage) (`26.1-1.6.6`, MIT) by Buuz135 and Rid, written clean-room in Blood for standalone, unmodified vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with Buuz135, Rid, or Mojang Studios.

![Functional Storage on standalone Minecraft 26.4.1](docs/cover.webp)

## Features

- **52 blocks:**
  - **1x1, 1x2, and 2x2 item drawers** in all 11 upstream wood types (`oak`, `spruce`, `birch`, `jungle`, `acacia`, `dark_oak`, `crimson`, `warped`, `mangrove`, `cherry`, `pale_oak`) plus `framed`, with full 24-way placement (including `up` and `down`).
  - **Compacting & Simple Compacting Drawers** (plus framed variants) with dynamic 2-way 2x2/3x3 crafting lookup, 6 reloadable `custom_compacting` rules (`amethyst`, `glowstone`, `ice`, `packed_ice`, `melon`, `quartz`), and a single pooled base-unit count.
  - **Fluid Drawers (1x1, 1x2, 2x2)** (plus framed variants) with animated 3D water, lava, and milk rendering, exact mB accounting, bucket and water-bottle fill/drain, crosshair interaction hint, and `PortBus` fluid support.
  - **Storage Controller & Controller Access Point** (plus framed variants) with wireless linking, upgrade-scaled range, per-drawer priority, and unified item + fluid `PortBus` access (verified live with Tom's Simple Storage).
  - **Ender Drawer** with global cross-dimension shared frequencies (8,192 base items), frequency copy/paste with a 2-step overwrite warning, permanent void-upgrade absorption, and zero double-counting on controllers.
  - **Armory Cabinet** holding 4,096 unstackable items (configurable) with a searchable, scrollable 8x4 GUI, `PortBus` access, and full `MCP1` component preservation across break, replace, and world reload.
- **17 tools and upgrades:**
  - **Linking Tool** (`Single`/`Multiple`, `Add`/`Remove`, Ender frequency mode, dynamic 4-layer tint and glint, 3D linked-drawer and controller-range overlay).
  - **Configuration Tool** (`Locking`, `Hide/Show Amounts`, `Hide/Show Renders`, `Hide/Show Upgrades`, `Indicator` modes `0..=3`, dynamic tint, offhand auto-configure on placement).
  - **Storage upgrades:** Copper, Gold, Diamond, Netherite (animated rainbow name), Iron Downgrade, Max Storage, and Creative Vending (with removal guards, in-place swapping, and denylist tags).
  - **Utility upgrades:** Collector (item entities and fluid source blocks), Puller, Pusher, Void, Redstone (slot-targeted), Dripping (lava), Water Generator, and Obsidian Generator.
- **3-material framed crafting:** Craft `[Side] [Front] [Framed]` (plus optional `[Divider]` in slot 4) in a crafting table to style any of the 10 framed blocks with live `marrow:retextured` item icons and preserved contents.
- **Native Minecraft UI & config:** Pixel-snapped 9-slice Drawer, Fluid, Controller, Armory Cabinet, and Config (`has_config_screen: true`) screens, plus 11 localizations.

## Build & Test

Requires Marrow `v0.3.8+` (`SDK_SCHEMA_HASH = 0xEFD215AE648041DD`, verified on `bb690a97`) and Blood `0.0.22`:

```sh
marrow check . --strict-wiring
marrow test .
marrow fuse --compile . -o functionalstorage.clot --mc 26.4.1 --release --include-c-tags
```

## License & Attribution

- Port code: MIT ([`LICENSE`](LICENSE)).
- Upstream Functional Storage assets and specifications: MIT, `Copyright (c) 2021 Buuz135, Rid` ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)).
- Full provenance and exclusions (including clean-room exclusion of upstream's LGPL-2.1-only `TagWithoutComponentIngredient.java`): [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
- Complete feature inventory: [`PARITY.md`](PARITY.md).
