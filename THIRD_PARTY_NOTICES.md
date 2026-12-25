# Third-Party Notices

`functionalstorage` is an **unofficial Marrow port** of Functional Storage for
standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or
affiliated with Buuz135, Rid, or Mojang Studios.

## Upstream Source and Assets

- **Project:** Functional Storage (`functionalstorage`)
- **Authors:** Buuz135, Rid, and Functional Storage contributors
- **Repository:** https://github.com/Buuz135/FunctionalStorage
- **Pinned tag / version:** `26.1-1.6.6` (branch `26.1.2`, Minecraft `26.1.2`)
- **Pinned commit SHA:** `ed353f271174c501c17d446a7b0e2e031a0d6635`
- **Root license:** MIT (`Copyright (c) 2021 Buuz135, Rid`), verbatim copy in `LICENSE-UPSTREAM`
- **Root `LICENSE` git blob SHA:** `f414f865ce1550b6c40b551b4dfda10c8d1bc7a0`

## Included Upstream Material

Static resources under `assets/functionalstorage/` and `data/` (block and item
textures and `.mcmeta` animations, block and item models flattened from
composite definitions into standard vanilla JSON, blockstates, 11 localization
files, recipes, custom compacting rules, tags, loot tables, and recipe
advancements) are derived from upstream `src/main/resources/` and
`src/generated/resources/` at the pinned commit and adapted for standalone
Minecraft `26.4.1` and Marrow.

Drawer front preview sprites under `assets/functionalstorage/textures/gui/sprites/drawer_front/`
are exact copies of the upstream MIT 16x16 `textures/block/*_front*.png` files
so Marrow's UI sprite atlas can render the 48x48 drawer preview inside the
Drawer GUI.

All `.blood` source files are clean-room implementations written from scratch
for Marrow.

## Excluded Upstream Material

- `src/main/java/com/buuz135/functionalstorage/recipe/TagWithoutComponentIngredient.java`
  (`Copyright (c) Forge Development LLC and contributors`, `SPDX-License-Identifier: LGPL-2.1-only`):
  strictly excluded; neither read nor copied. Empty-drawer recipe matching in
  `recipes.blood` is written clean-room from the MIT recipe JSON specifications.
- `gradle/`, `gradlew`, `gradlew.bat` (Apache-2.0 wrapper), `build.gradle`,
  `settings.gradle`, `META-INF/`, and all upstream Java/test sources: not copied.
- `Titanium` (upstream library dependency, MIT) and third-party compat modules
  (`compat/ftb`, `compat/jade`, `compat/jei`, `compat/top`): not copied. All
  container and config screens are rendered with Marrow's native `kit_vanilla` /
  `theme` 9-slice bevels.
- Vanilla `water_still.png` and `lava_still.png` are never bundled; they are
  read at runtime from the host Minecraft client `ResourceManager`.
- Upstream contains zero `.ogg`/`.wav`/`.mp3` sound files, zero bundled font
  files, and zero `textures/gui/` sheets.
