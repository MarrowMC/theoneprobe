# The One Probe Parity Manifest

- **Upstream:** `https://github.com/McJtyMods/TheOneProbe`
- **Branch / Version:** `26.4_neo` / `26.4_neo-17.0.1`
- **Pinned Commit:** `59462017d0328ff008dcbe811781b7908758332d` (2026-12-21)
- **License:** MIT (`LICENCE` blob `aba3f7a3a308fff83045031eded0611a204426fc`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`f2ab81b0`, `SDK_SCHEMA_HASH=0x04393F27529464E3`)
- **Namespace:** `theoneprobe` (matches mod ID, repo, and Blood package)

Status values: `done`, `blocked:<GAP-ID>`, `n/a` (explicitly unused/commented out in upstream `26.4_neo-17.0.1`).

## Summary Counts

| Surface | Upstream Count | Done | Blocked | N/A |
|---|---:|---:|---:|---:|
| 1. Blocks | 0 | 0 | 0 | 0 |
| 2. Items | 6 (+1 disabled) | 3 | 3 (worn 3D armor asset) | 1 |
| 3. Creative tabs | 1 | 1 | 0 | 0 |
| 4. Recipes | 5 | 5 | 0 | 0 |
| 5. Tags & data | 3 | 2 | 1 (3rd-party `Equippable` check) | 0 |
| 6. Entities/effects/fluids/particles | 0 | 0 | 0 | 0 |
| 7. Block probe providers | 14 | 6 | 8 | 0 |
| 8. Entity probe providers | 10 | 2 | 8 | 0 |
| 9. HUD elements & renderer | 13 | 8 | 5 | 0 |
| 10. GUIs (`GuiConfig`, `GuiNote`) | 2 | 2 | 0 | 0 |
| 11. Keybinds | 2 | 0 | 2 | 0 |
| 12. Commands | 4 (+2 aliases, +1 op) | 4 (exec) | 1 (Brigadier tab-complete) | 0 |
| 13. Config options | 53 | 53 | 0 | 0 |
| 14. Networking & persistence | 6 packets + 1 save blob | 7 | 0 | 0 |
| 15. Audio | 0 | 0 | 0 | 0 |
| 16. Localization | 6 lang files | 6 | 1 (vanilla `Language` fallback) | 0 |

## 1. Blocks (0)

Upstream registers zero blocks.

## 2. Items (6 registered, 1 disabled)

| ID | Upstream Spec | Status | Notes |
|---|---|---|---|
| `theoneprobe:probe` | `maxStack=1`, `use()` opens `GuiConfig`, `item/handheld` | `done` | `on_item_action` cancels event and sends `S2C_OPEN_GUI(GUI_CONFIG)` |
| `theoneprobe:creativeprobe` | `maxStack=1`, enables `ProbeMode.DEBUG` in either hand | `done` | Server verifies held stack before allowing `DEBUG` |
| `theoneprobe:probenote` | `maxStack=1`, `use()` opens `GuiNote`, sneak+`use()` opens `GuiConfig` | `done` | `on_item_action` cancels event and sends `S2C_OPEN_GUI` |
| `theoneprobe:iron_helmet_probe` | `ArmorMaterials.IRON` helmet (dur 165, def 2, tough 0, ench 9, `HEAD`) | `blocked:GAP-TOP-12` | Item, stats, slot, icon, and recipe `done`; 3D worn `Equippable.assetId`, `equipSound`, and `REPAIRABLE` need core |
| `theoneprobe:gold_helmet_probe` | `ArmorMaterials.GOLD` helmet (dur 77, def 2, tough 0, ench 25, `HEAD`) | `blocked:GAP-TOP-12` | Same as above (`minecraft:gold` equipment asset) |
| `theoneprobe:diamond_helmet_probe` | `ArmorMaterials.DIAMOND` helmet (dur 363, def 3, tough 2, ench 10, `HEAD`) | `blocked:GAP-TOP-12` | Same as above (`minecraft:diamond` equipment asset) |
| `theoneprobe:probe_goggles` | Commented out in `TheOneProbe.java` and `ProbeGoggles.java` (1.12 Baubles) | `n/a` | Not registered in upstream `26.4_neo-17.0.1` |

Note: Upstream `26.4_neo-17.0.1` does not register a netherite, leather, chainmail, copper, or turtle probe helmet.

## 3. Creative Tabs (1)

| ID | Title | Icon | Items | Status |
|---|---|---|---|---|
| `theoneprobe:probe` | `The One Probe` (`itemGroup.theoneprobe.probe`) | `theoneprobe:probe` | All 6 registered items | `done` |

## 4. Recipes (5)

| ID | Type | Ingredients -> Result | Status | Notes |
|---|---|---|---|---|
| `theoneprobe:probe` | `minecraft:crafting_shaped` | `C  / n /  r` (comparator, gold nugget, redstone) -> `probe` | `done` | Exact upstream |
| `theoneprobe:probenote` | `minecraft:crafting_shaped` | `r  / p /  r` (redstone, paper, redstone) -> `probenote` | `done` | Exact upstream |
| `theoneprobe:iron_helmet_probe` | `minecraft:crafting_transmute` | `iron_helmet` + `probe` -> `iron_helmet_probe` | `done` | Preserves enchantments, durability, custom name, components |
| `theoneprobe:gold_helmet_probe` | `minecraft:crafting_transmute` | `golden_helmet` + `probe` -> `gold_helmet_probe` | `done` | Preserves enchantments, durability, custom name, components |
| `theoneprobe:diamond_helmet_probe` | `minecraft:crafting_transmute` | `diamond_helmet` + `probe` -> `diamond_helmet_probe` | `done` | Preserves enchantments, durability, custom name, components |

## 5. Tags & Data (3)

| Tag | Values / Behavior | Status | Notes |
|---|---|---|---|
| `theoneprobe:hasprobe` (item) | 3 probe helmets; enables probe on `HEAD`, or in hand if not head equipment | `blocked:GAP-TOP-12` | Works for all 3 probe helmets + `#minecraft:head_armor`; 3rd-party items with `DataComponents.EQUIPPABLE(HEAD)` outside `#minecraft:head_armor` need `ItemDetails.equippable_slot` |
| `theoneprobe:hasprobe_hand` (item) | Empty default; datapack opt-in for held probe items | `done` | Checked via `Data.tag_has` |
| `minecraft:head_armor` (item) | 3 probe helmets (`replace: false`) | `done` | Grants vanilla `#minecraft:enchantable/head_armor` |

Upstream has zero loot tables, advancements, enchantments, damage types, worldgen features, or villager trades.

## 6. Entities, Effects, Fluids, Particles (0)

Upstream registers none.

## 7. Block Probe Providers (14)

| Row | Feature | Upstream Source | Status | Notes |
|---|---|---|---|---|
| B01 | Standard block icon (`getCloneItemStack`) & name | `DefaultProbeInfoProvider.showStandardBlockInfo` | `blocked:GAP-TOP-06,GAP-TOP-07` | Works for blocks with matching item ID via `VCAT` + `Assets.localize`; non-item blocks (`wheat`, `redstone_wire`, `wall_torch`, etc.) need `getCloneItemStack` and vanilla `Language` |
| B02 | Mod display name (`MODNAME` style) | `Tools.getModName(Block)` | `blocked:GAP-TOP-08` | Capitalized namespace fallback implemented; needs `Core.mod_name_for_namespace` |
| B03 | Silverfish disguise (`InfestedBlock.getHostBlock`) | `showStandardBlockInfo` | `blocked:GAP-TOP-06` | Needs `InfestedBlock` host block metadata (no hardcoded table) |
| B04 | Liquid block display (water/lava/modded, `showLiquids`) | `showStandardBlockInfo` | `blocked:GAP-TOP-06,GAP-TOP-10` | Water/lava raycast, name, and bucket icon `done`; fluid still-sprite & modded `LiquidBlock` bucket/raycast need core |
| B05 | Crop growth (`age` / `maxAge`, `Fully grown` / `Growth: X%`) | `showGrowthLevel` | `done` | Discovers exact `maxAge` dynamically via `WorldRead.block_state_id` (cached, zero hardcoded table) |
| B06 | Harvest tool & tier tags (`tooltypeTags`, `harvestabilityTags`) | `HarvestInfoTools.showHarvestLevel` | `done` | Uses `Data.tag_has` against live `MTAG` (vanilla + mod tags) |
| B07 | Harvestability with held item (checkmark/X, `icons.png`) | `HarvestInfoTools.showHarvestInfo` / `showCanBeHarvested` | `blocked:GAP-TOP-04` | Pure builder + `icons.png` rendering `done`; live `BLOCK_NEEDS_TOOL` blocks need `WorldRead.block_can_harvest` (no fake guess) |
| B08 | Redstone power (wire + sided block signal) | `showRedstonePower` | `blocked:GAP-TOP-11` | `redstone_wire` `power` `done`; non-wire uses `WorldRead.redstone_get`, needs sided weak/strong + LRU eviction |
| B09 | Lever, comparator, repeater settings | `showLeverSetting` | `done` | Parsed from `WorldRead.block_state_name` |
| B10 | Container contents (compact 10x4 & detailed, loot table, lock) | `ChestInfoTools` | `blocked:GAP-TOP-03` | `port_slot_get` + `PortBus` item reading, compacting, detailed/grid, allow/deny lists `done`; needs slot count, unresolved loot-table flag/ID, lock check, unsided `WorldlyContainer`, and component/hover-name identity |
| B11 | Energy (`FE` bar & text) | `showEnergy` | `done` | Reads `PortBus` `PORT_DOMAIN_ENERGY` across faces / `FACE_NONE` |
| B12 | Fluid tanks & chemicals (`mB`, modes 1/2/3) | `showTankInfo` | `blocked:GAP-TOP-10` | `PortBus` `PORT_DOMAIN_FLUID` & `PORT_DOMAIN_CHEMICAL` modes 2/3 and bar layout `done`; mode 1 tiled fluid still-sprite needs core |
| B13 | Brewing stand (`fuel`, `brewTime`), spawner (`Mob:`), skull (`Player:`) | `showBrewingStandInfo`, `showMobSpawnerInfo`, `showSkullInfo` | `blocked:GAP-TOP-03` | Pure builders `done` and unit-tested; live reads need block-entity inspection opcode (also covers optional furnace/beehive/jukebox) |
| B14 | Note block (`instrument`, `F#..F#`, `0..24`) | `showNoteblockInfo` | `done` | Parsed from `WorldRead.block_state_name` |
| B15 | Debug block info (`creativeprobe`) | `DebugProbeInfoProvider` | `blocked:GAP-TOP-06,GAP-TOP-11,GAP-TOP-03` | `Reg Name`, `Unlocname`, `Hardness`, `Power`, ambient `Light` `done`; `Class`, `TE`, light emission, and sided `W/S` signal need core |

(Note: B15 is the debug provider alongside the 14 default-provider rows.)

## 8. Entity Probe Providers (10)

| Row | Feature | Upstream Source | Status | Notes |
|---|---|---|---|---|
| E01 | Entity targeting (`mc.hitResult` + `blacklistEntities`) | `OverlayRenderer.renderHUDEntity` | `done` | Uses `PlayerVitals.target_kind == TARGET_ENTITY` + ray-AABB extension; supports `*`, `modid`, `modid:id` |
| E02 | Standard entity name & mod name | `DefaultProbeInfoEntityProvider.showStandardInfo` | `blocked:GAP-TOP-07,GAP-TOP-08` | Custom name & player name `done`; localized `entity.<ns>.<path>` (incl. villager profession) and mod display name need core |
| E03 | 3D rotating entity preview (`renderBlacklist`) | `ElementEntityRender` / `RenderHelper.renderEntity` | `blocked:GAP-TOP-02` | Element & `renderBlacklist` `done`; needs `Ui.entity` (no fake icon drawn) |
| E04 | Mob health (hearts bar + `EXTENDED` `Health: X / Y`) | `DefaultProbeInfoEntityProvider` | `blocked:GAP-TOP-01,GAP-TOP-10` | Player full `health`/`max_health` and mob current `health` `done`; mob `max_health` and vanilla heart sprites need core |
| E05 | Mob armor bar | `DefaultProbeInfoEntityProvider` | `blocked:GAP-TOP-01,GAP-TOP-10` | Player `armor` `done`; mob `getArmorValue()` and vanilla armor sprites need core |
| E06 | Baby mob growth (`Growing time: Xs`) | `DefaultProbeInfoEntityProvider` | `blocked:GAP-TOP-01` | Pure builder `done`; needs `AgeableMob.getAge()` |
| E07 | Mob potion effects (beneficial color, potency, duration) | `DefaultProbeInfoEntityProvider` | `blocked:GAP-TOP-01,GAP-TOP-07` | Pure builder `done` (player effects wired); needs mob `getActiveEffects()`, `isBeneficial()`, and vanilla `effect.*`/`potion.potency.*` localization |
| E08 | Item frame (item, hover name, `EXTENDED` rotation, `Empty`) | `DefaultProbeInfoEntityProvider` | `blocked:GAP-TOP-01` | Pure builder `done`; needs `ItemFrame.getItem()` + `getRotation()` |
| E09 | Animal owner (`Owned by:` / `Unknown owner` / `Tameable`), horse stats (jump/speed), wolf collar | `DefaultProbeInfoEntityProvider` | `blocked:GAP-TOP-01` | Pure builders `done` (exact upstream jump polynomial); needs core entity details |
| E10 | Debug entity info (`Tot armor`, `Age`, `Absorption`, `AI Move Speed`, `Revenge Timer`, `Growing Age`) | `DebugProbeInfoEntityProvider` | `blocked:GAP-TOP-01` | Pure builder `done`; needs `Mob`/`LivingEntity`/`AgeableMob` fields |

## 9. HUD Elements & Renderer (13)

| Row | Feature | Status | Notes |
|---|---|---|---|
| H01 | `Vertical` & `Horizontal` panels (spacing, padding, alignment, border) | `done` | Flat arena-indexed `ProbeInfo` tree (stack-safe) |
| H02 | `Text` & `ItemLabel` with 11 `TextStyleClass` + `context` + rich codes | `blocked:GAP-TOP-14` | Rendering `done` (`GLYPH_FLAG_RICH \| GLYPH_FLAG_SHADOW`); `OP_UI_MEASURE_TEXT` ignores `flags` and over-measures `§` codes by ~12px per code |
| H03 | `Item` icon + compact count (`k`/`m`/`g`) | `done` | `Ui.item` |
| H04 | `Icon` (`theoneprobe:textures/gui/icons.png`) | `done` | `Ui.sprite` |
| H05 | `Progress` bar (solid & alternating 1px stripes, alignment, `NumberFormat`) | `done` | `FULL`, `COMPACT` (with `mB` -> `B`/`kB`), `COMMAS`, `NONE` |
| H06 | `Progress` `lifeBar` & `armorBar` (vanilla `hud/heart/*`, `hud/armor_*`) | `blocked:GAP-TOP-10` | Probes `Ui.sprite`; needs vanilla GUI sprite loading |
| H07 | `Tank` & `Fluid` still-sprite rendering | `blocked:GAP-TOP-10` | Needs vanilla/modded fluid still-sprite + tint |
| H08 | `Entity` 3D rotating preview | `blocked:GAP-TOP-02` | Needs `Ui.entity` |
| H09 | `Padding` element | `done` | Exact width/height spacer |
| H10 | `OverlayStyle` box (`boxLeftX/RightX/TopY/BottomY`, `boxThickness`, `boxOffset`, `boxBorderColor`, `boxFillColor`, `tooltipScale`) | `done` | Pixel-snapped, `0px` radius, publishes HUD exclusion rect |
| H11 | Mining break progress (`showBreakProgress` 0/1/2) | `blocked:GAP-TOP-05` | Pure bar/text builder `done`; needs `MultiPlayerGameMode.destroyProgress` |
| H12 | Cache, 500ms backoff, 5s cleanup, anti-flicker, `waitingForServerTimeout` | `done` | Bounded to 128 block + 128 entity entries |
| H13 | Hidden on `F1`, `TitleScreen`, `PauseScreen`, `ChatScreen`, open screens; exact eye height | `blocked:GAP-TOP-13` | Suppression `done` (`hud.hidden` + `Ui.gui_screen_open()`); exact `getEyeY()` for `Attributes.SCALE` noted in `GAP-TOP-13` |

## 10. GUIs (2)

| Screen | Trigger | Features | Status |
|---|---|---|---|
| `GuiConfig` (`0x5401`) | Right-click `probe`, sneak+right-click `probenote`, `/theoneprobe config`, `/top config`, `/topcfg` | 9-zone placement preview with live `Oak Log` sample, 4 presets, 5 scale buttons (`--`, `-`, `0`, `+`, `++`), option toggles (`Visible`, `Liquids`, `Compact`, `Ext. Main`, `Break`), `Done`, `Escape`, immediate `Save.cfg_set` | `done` |
| `GuiNote` (`0x5402`) | Right-click `probenote`, `/theoneprobe need`, `/top need`, `/topneed` | All 4 `needsProbe` explanations, `Needed` / `Not needed` / `Extended` buttons (hidden when `PROBE_NEEDEDHARD`), `Config` & `Close`, `Escape` | `done` |

## 11. Keybinds (2)

| ID | Default | Context | Category | Status |
|---|---|---|---|---|
| `theoneprobe:toggle_visible` (`key.toggleVisible`) | Unbound (`0`) | `IN_GAME` | `theoneprobe:keys` | `blocked:GAP-TOP-09` |
| `theoneprobe:toggle_liquids` (`key.toggleLiquids`) | Unbound (`0`) | `IN_GAME` | `theoneprobe:keys` | `blocked:GAP-TOP-09` |

Both are declared in `MCNT` `TBL_KEYBIND` and their toggle/hold handlers are implemented and unit-tested; `mc264` does not yet register `TBL_KEYBIND` into `Options.keyMappings` or expose `Input.keybind_down` / `keybind_just_pressed`.

## 12. Commands (4 upstream + 2 aliases + 1 op setter)

| Command | Perm Level | Behavior | Status |
|---|---:|---|---|
| `/theoneprobe config`, `/top config`, `/topcfg` | `0` | Sends `S2C_OPEN_GUI(GUI_CONFIG)` to calling player | `done` (tab-complete `blocked:GAP-TOP-13`) |
| `/theoneprobe need`, `/top need`, `/topneed` | `0` | Sends `S2C_OPEN_GUI(GUI_NOTE)` to calling player | `done` (tab-complete `blocked:GAP-TOP-13`) |
| `/theoneprobe need <0..3>`, `/top need <0..3>`, `/topneed <0..3>` | `2` | Sets server `needsProbe`, persists, syncs `S2C_SERVER_POLICY` | `done` (tab-complete `blocked:GAP-TOP-13`) |

## 13. Config Options (53)

All upstream `COMMON_CONFIG` and `CLIENT_CONFIG` keys are implemented in `config.blood` with exact defaults and bounds:
`needsProbe` (3, 0..3), `extendedInMain` (false), `supportBaubles` (true, no-op without Baubles), `spawnNote` (true), `showCollarColor` (true), `showRF` (1, 0..2), `showTank` (1, 0..3), `rfFormat` (COMPACT), `tankFormat` (COMPACT), `timeout` (300, 10..100000), `waitingForServerTimeout` (2000, -1..100000), `maxPacketToServer` (20000, -1..32768), `probeDistance` (6.0, 0.1..200.0), `showDebugInfo` (true), `compactEqualStacks` (true), `loggingThrowableTimeout` (20000, 1..10000000), `rfbarFilledColor` (`ffdd0000`), `rfbarAlternateFilledColor` (`ff430000`), `rfbarBorderColor` (`ff555555`), `tankbarFilledColor` (`ff0000dd`), `tankbarAlternateFilledColor` (`ff000043`), `tankbarBorderColor` (`ff555555`), `showItemDetailThresshold` (4, 0..20), `showSmallChestContentsWithoutSneaking` (0, 0..1000), `showContentsWithoutSneaking`, `dontShowContentsUnlessSneaking`, `dontSendNBT`, `blacklistEntities`, `renderBlacklist`, `tooltypeTags`, `harvestabilityTags`, `harvestStyleVanilla` (true), `boxLeftX` (5), `boxRightX` (-1), `boxTopY` (5), `boxBottomY` (-1), `boxBorderColor` (`ff999999`), `boxFillColor` (`55006699`), `boxThickness` (2, 0..20), `boxOffset` (0, 0..20), `showLiquids` (false), `isVisible` (true), `holdKeyToMakeVisible` (false), `tooltipScale` (1.0, 0.4..5.0), `chestContentsBorderColor` (`ff006699`), `showBreakProgress` (1, 0..2), 17 `ConfigMode` entries (`showModName`, `showHarvestLevel`, `showCanBeHarvested`, `showCropPercentage`, `showChestContents`, `showChestContentsDetailed`, `showRedstone`, `showMobHealth`, `showMobGrowth`, `showMobPotionEffects`, `showLeverSetting`, `showTankSetting`, `showBrewStandSetting`, `showMobSpawnerSetting`, `showAnimalOwnerSetting`, `showHorseStatSetting`, `showSilverfish`) plus `showNoteblock` and `showSkullInfo`, and all 11 `style.<TextStyleClass>` entries. Status: `done`.

## 14. Networking & Persistence

| Message / Blob | Direction | Validation | Status |
|---|---|---|---|
| `C2S_GET_INFO` | C2S | Exact length, finite `hit_vec`, valid `mode`/`face`, rate limit, alive, same dim, loaded chunk, reach, `needsProbe`, `DEBUG` held check | `done` |
| `C2S_GET_ENTITY_INFO` | C2S | Exact length, finite `hit_vec`, valid `mode`, rate limit, alive, same dim, entity exists, reach, blacklist, `needsProbe`, `DEBUG` held check | `done` |
| `S2C_RETURN_INFO` | S2C | Bounded elements (<=256), depth (<=8), strings (<=512), fail-closed decode | `done` |
| `S2C_RETURN_ENTITY_INFO` | S2C | Same bounded `ProbeInfo` decode | `done` |
| `S2C_OPEN_GUI` | S2C | Exact length, `gui` in `{0, 1}` | `done` |
| `S2C_SERVER_POLICY` | S2C | Exact length, `needs_probe` in `0..=3` (sent on join and op change) | `done` |
| `TOPN` v1 (`playergotnote`) | World save blob | Magic, version, count cap, exact length, FNV/xxh64 integrity tag; fail-closed | `done` |

## 15. Audio (0)

Upstream has no `sounds.json` or `.ogg` files.

## 16. Localization (6)

`en_us`, `de_de`, `fr_fr`, `pt_br`, `ru_ru`, `zh_cn` JSON files shipped and validated (`done`). Vanilla/active-locale fallback in `Assets.localize` is `blocked:GAP-TOP-07`.
