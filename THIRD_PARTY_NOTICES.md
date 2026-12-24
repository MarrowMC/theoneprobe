# Third-Party Notices

This repository is an **unofficial Marrow port** of **The One Probe** written in
clean-room Blood for standalone vanilla Minecraft `26.4.1`. It is not made by,
endorsed by, or affiliated with McJty or Mojang Studios.

## Upstream Project

- **Name:** The One Probe (`theoneprobe`)
- **Author:** McJty
- **Repository:** https://github.com/McJtyMods/TheOneProbe
- **Branch:** `26.4_neo` (version `26.4_neo-17.0.1`)
- **Pinned commit SHA:** `59462017d0328ff008dcbe811781b7908758332d` (2026-12-21)
- **License:** MIT License (`Copyright (c) 2016 McJty`; `README.md` also notes `Copyright (c) 2023 McJty`)
- **License file:** `LICENCE` (blob SHA `aba3f7a3a308fff83045031eded0611a204426fc`), preserved verbatim as `LICENSE-UPSTREAM`
- **Nested license scan:** No separate `LICENSE.ASSETS`, `COPYING`, `NOTICE`, `CREDITS`, or sound-credit files exist in `src/main/resources/`. Upstream ships no `.ogg` sounds or custom fonts.

## Copied and Adapted Upstream Assets (MIT)

- `assets/theoneprobe/textures/item/probe.png` (verbatim)
- `assets/theoneprobe/textures/item/creativeprobe.png` (verbatim)
- `assets/theoneprobe/textures/item/probe_note.png` (verbatim)
- `assets/theoneprobe/textures/item/helmet_probe.png` (verbatim overlay; helmet base `layer0` references vanilla `minecraft:item/*_helmet` at runtime and is not bundled)
- `assets/theoneprobe/textures/gui/icons.png` (verbatim 32x32 harvestability checkmark/cross sheet)
- `assets/theoneprobe/lang/{en_us,de_de,fr_fr,pt_br,ru_ru,zh_cn}.json` (upstream translations preserved; added `itemGroup.theoneprobe.probe`, `key.category.theoneprobe.keys`, and `key.theoneprobe.toggle_*` keys)
- `assets/theoneprobe/items/*.json` and `assets/theoneprobe/models/item/*.json` (adapted with explicit `minecraft:` namespaces for `26.4.1`)
- `data/theoneprobe/recipe/{probe,probenote}.json` (verbatim shaped recipes)
- `data/theoneprobe/recipe/{iron,gold,diamond}_helmet_probe.json` (migrated to vanilla `minecraft:crafting_transmute` so input helmet enchantments, durability, custom name, and components are preserved)
- `data/theoneprobe/tags/item/hasprobe.json` (upstream tag, plus empty `hasprobe_hand.json` for datapack opt-in)

## Excluded Upstream Files

- `src/main/java/**`: Not copied. All `.blood` source files are clean-room implementations targeting Marrow's SDK.
- `src/api/java/baubles/**`: Excluded. Unused legacy 1.12 Baubles API stubs.
- `assets/theoneprobe/{items,models/item,textures/item}/probe_goggles.*`: Excluded. `ProbeGoggles` is commented out and unregistered in upstream `26.4_neo-17.0.1` (legacy Baubles-only item).
- `assets/theoneprobe/textures/models/armor/{iron,gold,diamond}_helmet_probe_layer_1.png`: Excluded. Unused in upstream `26.4_neo-17.0.1` (which uses vanilla `ArmorMaterials.IRON/GOLD/DIAMOND`) and visually derived from legacy vanilla Mojang armor layer sheets.
- `assets/theoneprobe/textures/gui/config.png` and `note.png`: Excluded. Replaced with Marrow's native `kit_vanilla` pixel-art 9-slice beveled panels.
- `assets/theoneprobe/textures/gui/scene.png`: Excluded. Legacy pre-Marrow screenshot; replaced in `GuiConfig` with a framed live-world preview pane and 3x3 anchor grid.
- `gradlew`, `gradlew.bat`, `gradle/**`, `build.gradle`, `settings.gradle`, `META-INF/**`: Excluded. Never executed.
