# The One Probe (Unofficial Marrow Port)

An **unofficial Marrow port** of [McJtyMods/TheOneProbe](https://github.com/McJtyMods/TheOneProbe)
(`26.4_neo-17.0.1`, MIT), written in clean-room Blood for standalone vanilla
Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with McJty or Mojang Studios.
> Original mod and MIT-licensed assets by McJty (see `LICENSE-UPSTREAM` and
> `THIRD_PARTY_NOTICES.md`).

## Status

In progress toward 100% parity with upstream `26.4_neo-17.0.1` (commit
`59462017d0328ff008dcbe811781b7908758332d`). All features supported by Marrow
`0.3.6` (`f2ab81b0`) are implemented and tested; remaining rows in `PARITY.md`
await general Marrow core SDK primitives (`GAP-TOP-01` through `GAP-TOP-14`)
before `v0.0.1` is tagged.

## Features

- **Items and recipes:** `probe`, `creativeprobe`, `probenote`,
  `iron_helmet_probe`, `gold_helmet_probe`, and `diamond_helmet_probe` in the
  `The One Probe` creative tab. Helmet recipes use vanilla
  `minecraft:crafting_transmute` to keep enchantments, durability, custom
  names, and components.
- **Tags:** `theoneprobe:hasprobe` (head slot), `theoneprobe:hasprobe_hand`
  (datapack opt-in for held use), and `minecraft:head_armor`.
- **Probe requirement modes (`needsProbe`):** `0` not needed, `1` needed,
  `2` needed and enforced server-side (cannot be overridden by clients),
  `3` needed for extended info only (default).
- **Probe modes:** `NORMAL`, `EXTENDED` (sneaking or `extendedInMain`), and
  `DEBUG` (server-verified `creativeprobe` in either hand).
- **Server-authoritative inspection:** Bounded `NetC2s`/`NetS2c` protocol with
  per-player rate limiting, alive/dimension/chunk-loaded/reach checks,
  `needsProbe` enforcement, `DEBUG` verification, and client-side caching with
  anti-flicker and `waitingForServerTimeout`.
- **Block and `PortBus` inspection:** Item icon, display name, mod name,
  dynamic crop growth (`age` / `maxAge` via block-state registry), tag-based
  tool type and harvest tier, redstone wire and block power, lever/comparator/
  repeater state, note block instrument and pitch, water/lava when
  `showLiquids` is enabled, vanilla container contents (compact and detailed,
  never unpacking unopened loot tables), and `PortBus` energy (FE), fluids,
  chemicals, and items for Marrow tech mods.
- **Entity inspection:** Crosshair entity targeting, custom/player/localized
  name, mod name, health, player vitals/armor/effects, and entity blacklist
  (`*`, `<modid>`, `<modid>:<entityid>`).
- **HUD styling and GUIs:** All 4 upstream presets (`Default style`,
  `WAILA style`, `Full transparent style`, `Black & White style`), 9-anchor and
  exact `boxLeftX`/`boxRightX`/`boxTopY`/`boxBottomY` placement,
  `boxThickness`, `boxOffset`, `boxBorderColor`, `boxFillColor`, `tooltipScale`,
  all 11 `TextStyleClass` styles, `GuiConfig`, and `GuiNote`. Hidden on `F1`,
  `TitleScreen`, `PauseScreen`, `ChatScreen`, and open screens.
- **Commands:** `/theoneprobe config` (`/top config`, `/topcfg`) and
  `/theoneprobe need` (`/top need`, `/topneed`) for all players;
  `/theoneprobe need <0..3>` for permission level 2+.
- **First-join note:** Optional `spawnNote` (default `true`) granting one
  `probenote` per player UUID, persisted across world saves and deaths.

## Building and Testing

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile . -o out/theoneprobe.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

## License

MIT. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.
