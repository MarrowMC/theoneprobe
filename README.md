# The One Probe (Unofficial Marrow Port)

![The One Probe on standalone Minecraft 26.4.1](./docs/cover.webp)

An **unofficial Marrow port** of [McJtyMods/TheOneProbe](https://github.com/McJtyMods/TheOneProbe)
(`26.4_neo-17.0.1`, MIT), written in clean-room Blood for standalone vanilla
Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with McJty or Mojang Studios.
> Original mod and MIT-licensed assets by McJty (see `LICENSE-UPSTREAM` and
> `THIRD_PARTY_NOTICES.md`).

## Status

`v0.0.1` reaches full parity (`130/130` tracked rows, `0` todo, `0` blocked; see
`PARITY.md`) with upstream `26.4_neo-17.0.1` (commit
`59462017d0328ff008dcbe811781b7908758332d`). Requires Marrow `v0.3.8+`
(post-`v0.3.7` `42f2c509`, `SDK_SCHEMA_HASH = 0x0B4908A82CFC5FD9`).

## Features

- **Items, 3D armor, and recipes:** `probe`, `creativeprobe`, `probenote`,
  `iron_helmet_probe`, `gold_helmet_probe`, and `diamond_helmet_probe` in the
  `The One Probe` creative tab. Probe helmets render worn 3D vanilla armor
  models with matching equip sounds and repair tags via `MITM`. Helmet recipes
  use vanilla `minecraft:crafting_transmute` to keep enchantments, durability,
  custom names, and components.
- **Tags:** `theoneprobe:hasprobe` (head slot, or held if not `HEAD` equipment),
  `theoneprobe:hasprobe_hand` (datapack opt-in for held use), and
  `minecraft:head_armor`.
- **Probe requirement modes (`needsProbe`):** `0` not needed, `1` needed,
  `2` needed and enforced server-side (cannot be overridden by clients),
  `3` needed for extended info only (default).
- **Probe modes:** `NORMAL`, `EXTENDED` (sneaking or `extendedInMain`), and
  `DEBUG` (server-verified `creativeprobe` in either hand).
- **Server-authoritative inspection:** Bounded `NetC2s`/`NetS2c` protocol with
  per-player rate limiting (20 req/s), alive/dimension/chunk-loaded/reach
  checks, `needsProbe` enforcement, `DEBUG` verification, and client-side
  caching with anti-flicker, held-item invalidation, and
  `waitingForServerTimeout`.
- **Block, container, and `PortBus` inspection:** Pick-block item icon and
  localized name, `MCAT` mod display name, infested block disguise, held-tool
  harvestability (checkmark/cross and tier tags), live mining break progress
  (bar or text), dynamic crop growth, sided weak/strong redstone,
  lever/comparator/repeater state, note block instrument and pitch, tinted
  `water_still`/`lava_still` fluid sprites when `showLiquids` is enabled,
  furnace/brewing stand/spawner/beehive/jukebox/skull details, vanilla
  containers (compact and detailed, distinct named/enchanted items, silent lock
  check, unopened loot tables never unpacked), and `PortBus` energy (FE),
  fluids, chemicals, and items for Marrow mods.
- **Entity inspection:** Live rotating 3D `Ui.entity` preview, localized
  display name (including villager professions), vanilla heart and armor
  sprites, baby growth timer, active potion effects (beneficial color, potency,
  duration), tamed animal owner name and wolf collar color, horse jump/speed
  stats, item frame contents and rotation, debug stats, and entity/render
  blacklists.
- **HUD styling, GUIs, and Mod Menu:** All 4 upstream presets (`Default style`,
  `WAILA style`, `Full transparent style`, `Black & White style`), 9-anchor and
  exact `boxLeftX`/`boxRightX`/`boxTopY`/`boxBottomY` placement,
  `tooltipScale`, all 11 `TextStyleClass` styles, `GuiConfig` (also wired to
  Mod Menu via `has_config_screen: true` and `SCREEN_EVENT_OPEN_CONFIG`), and
  `GuiNote`. Hidden on `F1`, `F3`, `TitleScreen`, `PauseScreen`, `ChatScreen`, and
  open screens.
- **Brigadier commands and native keybinds:** `/theoneprobe` (alias `/top`),
  `/topcfg`, and `/topneed` with tab-completion and `/execute` support
  (`need <0..3>` requires permission level 2+). Native `Visibility Toggle` and
  `Toggle Liquid View` bindings appear in `Options -> Controls -> Key Binds`
  under `The One Probe`.
- **First-join note:** Optional `spawnNote` (default `true`) granting one
  `probenote` per player UUID, persisted across world saves and deaths.

## Building and Testing

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o out/theoneprobe.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

## License

MIT. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.
