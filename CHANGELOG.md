# Changelog

All notable changes to this unofficial Marrow port of The One Probe are documented here.

## 2026-12-28 v0.0.3

### Highlights

- The probe shows the right fluid and chemical amounts for tanks of all mods, and lists every slot of large storages. ([#4](https://github.com/MarrowMC/theoneprobe/pull/4))
- It shows the heat of machines that share it with other mods. ([#4](https://github.com/MarrowMC/theoneprobe/pull/4))
- Other mods can add their own information to the probe. ([#7](https://github.com/MarrowMC/theoneprobe/pull/7))

**Full Changelog**: https://github.com/MarrowMC/theoneprobe/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- **Hide Tooltip While F3 Is Open**: The probe overlay now hides automatically whenever the F3 debug screen is open (both vanilla F3 and BetterF3), so it no longer draws over the top-left debug lines. ([#2](https://github.com/MarrowMC/theoneprobe/pull/2))

### HUD, Items & Controls

#### Bug fixes

- Suppressed the world probe HUD in `client_render_hud` when the F3 debug overlay is active, reading `Ui.hud_bars()` (`HUD_BAR_FLAG_DEBUG_OPEN`) with a `Ui.debug_overlay_state()` fallback when the HUD-bars mailbox is unavailable. `GuiConfig` and `GuiNote` still render normally when opened. ([#2](https://github.com/MarrowMC/theoneprobe/pull/2))

#### Improvements

- Bumped `sdk` from `^0.3.7` to `^0.3.8` for Marrow `v0.3.8` and `v0.3.9` compatibility, and added `SimHost` regression coverage for F3 debug-overlay suppression and restoration. ([#2](https://github.com/MarrowMC/theoneprobe/pull/2))

**Full Changelog**: https://github.com/MarrowMC/theoneprobe/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

Initial unofficial, clean-room Marrow port of [McJtyMods/TheOneProbe](https://github.com/McJtyMods/TheOneProbe) `26.4_neo-17.0.1` (`59462017d0328ff008dcbe811781b7908758332d`, MIT) for standalone vanilla Minecraft `26.4.1`. Not made by, endorsed by, or affiliated with McJty or Mojang Studios. Requires Marrow `v0.3.8+` (post-`v0.3.7` `42f2c509`, `SDK_SCHEMA_HASH = 0x0B4908A82CFC5FD9`).

### Highlights

- **Full Block, Container, and Machine Inspection**: Look at any block to inspect its pick-block icon, localized name, mod name, held-tool harvestability, live mining progress, crop growth, redstone signal, block-entity state, and `PortBus` energy, fluid, chemical, or item slots. Unopened loot-table chests stay unopened and locked chests hide their contents unless you can unlock them. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- **Live 3D Entity Previews and Stats**: Look at mobs and entities to see a rotating 3D preview alongside vanilla heart and armor sprites, potion effects, baby growth timers, tamed owner names, wolf collar colors, horse jump and speed stats, and item frame contents. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- **Probe Items and 3D Worn Helmets**: Craft `probe`, `probenote`, and iron, golden, or diamond probe helmets using `minecraft:crafting_transmute` so existing enchantments, durability, and custom names stay intact, with 3D worn armor rendering, equip sounds, and repair tags. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- **In-Game Config, Brigadier Commands, and Keybinds**: Customize placement, scale, and all 4 visual presets in `GuiConfig` via `/topcfg`, `/theoneprobe config`, right-clicking a probe, or Mod Menu, and bind `Visibility Toggle` and `Toggle Liquid View` in `Options -> Controls -> Key Binds`. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))

### Block & Entity Inspection

#### Improvements

- Added server-authoritative block inspection with `BlockMeta` pick-block icons, infested block disguise, `MCAT` mod display names, held-tool harvestability checks with instant cache invalidation on tool swap, and live mining break progress bars and text. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- Added container inspection with compact and detailed layouts, distinct hover names for named or enchanted stacks, silent lock checks, unopened loot-table protection (revealing the table ID only in `DEBUG` mode), and `PortBus` item, fluid, chemical, and energy queries. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- Added block-entity providers for furnaces, brewing stands, mob spawners, beehives, jukeboxes, and player skulls, plus dynamic crop growth, note blocks, lever/comparator/repeater states, and sided weak/strong redstone signals. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- Added entity providers for localized display names, rotating 3D `Ui.entity` previews, `health`/`max_health`, armor, active potion effects with beneficial tinting and potency, baby growth timers, tamed owners and wolf collars, horse stats, item frames, and `DEBUG` fields with the Creative Probe. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))

### HUD, Items & Controls

#### Improvements

- Added all 4 upstream overlay presets (`Default style`, `WAILA style`, `Full transparent style`, `Black & White style`), 9-anchor placement, `tooltipScale`, all 11 `TextStyleClass` styles, vanilla heart and armor sprites, and tinted tiled `water_still`/`lava_still` fluid sprites. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- Added `GuiConfig` and `GuiNote` using native dark-slate 9-slice bevels, `has_config_screen: true` with `SCREEN_EVENT_OPEN_CONFIG` for Mod Menu, and automatic HUD suppression on `F1`, `TitleScreen`, `PauseScreen`, `ChatScreen`, and open screens. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- Added all 6 registered items (`probe`, `creativeprobe`, `probenote`, `iron_helmet_probe`, `gold_helmet_probe`, `diamond_helmet_probe`), the `The One Probe` creative tab, `MITM` armor metadata, 5 recipes, `theoneprobe:hasprobe` / `hasprobe_hand` / `minecraft:head_armor` tags, and persisted first-join `spawnNote`. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- Added declarative Brigadier commands (`/theoneprobe`, `/top`, `/topcfg`, `/topneed`) with tab-completion, `/execute` support, and permission level 2 enforcement on `need <mode>`, plus native `Visibility Toggle` and `Toggle Liquid View` keybinds and 6 locale files (`en_us`, `de_de`, `fr_fr`, `pt_br`, `ru_ru`, `zh_cn`). ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))

#### Bug fixes

- Fixed trailing right-side tooltip padding caused by rich formatting codes in text width measurement and matched `DEBUG` `Light:` output to block light emission. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))
- Ignored inventory slot-click and non-use item lifecycle flags in `on_item_action` so `probe` and `probenote` can be moved and crafted inside container screens without opening `GuiConfig` or `GuiNote`. ([#1](https://github.com/MarrowMC/theoneprobe/pull/1))

**Full Changelog**: https://github.com/MarrowMC/theoneprobe/commits/v0.0.1
