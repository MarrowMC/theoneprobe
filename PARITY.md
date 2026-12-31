# The One Probe Parity Manifest

- **Upstream:** `https://github.com/McJtyMods/TheOneProbe`
- **Branch / Version:** `26.4_neo` / `26.4_neo-17.0.1`
- **Pinned Commit:** `59462017d0328ff008dcbe811781b7908758332d` (2026-12-21)
- **License:** MIT (`LICENCE` blob `aba3f7a3a308fff83045031eded0611a204426fc`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`sdk: "^0.3.30"`, verified against Marrow `v0.3.22` and Blood `0.0.25`; mod version `0.0.3`)
- **Namespace:** `theoneprobe` (matches mod ID, repo, and Blood package)

Status values: `done`, `n/a` (explicitly unused or commented out in upstream `26.4_neo-17.0.1`).

## Summary Counts

| Surface | Upstream Count | Done | Todo | Blocked | N/A |
|---|---:|---:|---:|---:|---:|
| 1. Blocks | 0 | 0 | 0 | 0 | 0 |
| 2. Items | 6 (+1 disabled) | 6 | 0 | 0 | 1 |
| 3. Creative tabs | 1 | 1 | 0 | 0 | 0 |
| 4. Recipes | 5 | 5 | 0 | 0 | 0 |
| 5. Tags & data | 3 | 3 | 0 | 0 | 0 |
| 6. Entities/effects/fluids/particles | 0 | 0 | 0 | 0 | 0 |
| 7. Block probe providers | 15 (14 + debug) | 15 | 0 | 0 | 0 |
| 8. Entity probe providers | 10 | 10 | 0 | 0 | 0 |
| 9. HUD elements & renderer | 13 | 13 | 0 | 0 | 0 |
| 10. GUIs (`GuiConfig`, `GuiNote`) | 2 | 2 | 0 | 0 | 0 |
| 11. Keybinds | 2 | 2 | 0 | 0 | 0 |
| 12. Commands | 4 (+2 aliases, +1 op) | 7 | 0 | 0 | 0 |
| 13. Config options | 53 | 53 | 0 | 0 | 0 |
| 14. Networking & persistence | 6 packets + 1 save blob | 7 | 0 | 0 | 0 |
| 15. Audio | 0 | 0 | 0 | 0 | 0 |
| 16. Localization | 6 lang files | 6 | 0 | 0 | 0 |
| 17. Cross-mod API (`theoneprobe.api.v1`) | 6 hooks (+1 JVM-only) | 6 | 0 | 0 | 1 |
| **Total** | **136 (+2 n/a)** | **136** | **0** | **0** | **2** |

## 1. Blocks (0)

Upstream registers zero blocks.

## 2. Items (6 registered, 1 disabled)

| ID | Upstream Spec | Status | Notes |
|---|---|---|---|
| `theoneprobe:probe` | `maxStack=1`, `use()` opens `GuiConfig`, `item/handheld` | `done` | `on_item_action` cancels event and sends `S2C_OPEN_GUI(GUI_CONFIG)` |
| `theoneprobe:creativeprobe` | `maxStack=1`, enables `ProbeMode.DEBUG` in either hand | `done` | Server verifies held stack before allowing `DEBUG` |
| `theoneprobe:probenote` | `maxStack=1`, `use()` opens `GuiNote`, sneak+`use()` opens `GuiConfig` | `done` | `on_item_action` cancels event and sends `S2C_OPEN_GUI` |
| `theoneprobe:iron_helmet_probe` | `ArmorMaterials.IRON` helmet (dur 165, def 2, tough 0, ench 9, `HEAD`) | `done` | `MITM` `set_item_armor_material`: `minecraft:iron`, `minecraft:item.armor.equip_iron`, `#minecraft:repairs_iron_armor` |
| `theoneprobe:gold_helmet_probe` | `ArmorMaterials.GOLD` helmet (dur 77, def 2, tough 0, ench 25, `HEAD`) | `done` | `MITM` `set_item_armor_material`: `minecraft:gold`, `minecraft:item.armor.equip_gold`, `#minecraft:repairs_gold_armor` |
| `theoneprobe:diamond_helmet_probe` | `ArmorMaterials.DIAMOND` helmet (dur 363, def 3, tough 2, ench 10, `HEAD`) | `done` | `MITM` `set_item_armor_material`: `minecraft:diamond`, `minecraft:item.armor.equip_diamond`, `#minecraft:repairs_diamond_armor` |
| `theoneprobe:probe_goggles` | Commented out in `TheOneProbe.java` and `ProbeGoggles.java` (1.12 Baubles) | `n/a` | Not registered in upstream `26.4_neo-17.0.1` |

Note: Upstream `26.4_neo-17.0.1` does not register a netherite, leather, chainmail, copper, or turtle probe helmet.

**Worn helmet armor layer textures (verified against `59462017d0328ff008dcbe811781b7908758332d`):** Upstream still contains legacy `assets/theoneprobe/textures/models/armor/{iron,gold,diamond}_helmet_probe_layer_1.png`, but they are completely unused in `26.4_neo-17.0.1`. `ModItems.makeHelmet` calls `properties(name).humanoidArmor(material, ArmorType.HELMET)` with vanilla `ArmorMaterials.DIAMOND`, `GOLD`, and `IRON`; upstream ships zero `assets/theoneprobe/equipment/*.json` or `textures/entity/equipment/**` files, `ClientSetup.java` registers no armor-layer override, and `helmet_probe_layer` has zero references in the upstream repo. Those three legacy PNGs are also visually derived from legacy vanilla Mojang armor layer sheets, so they remain intentionally excluded (see `THIRD_PARTY_NOTICES.md`). Delegating to `minecraft:{iron,gold,diamond}` matches upstream `26.4_neo-17.0.1` directly.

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
| `theoneprobe:hasprobe` (item) | 3 probe helmets; enables probe on `HEAD`, or in hand if not head equipment | `done` | Checks `WorldRead.player_item_details` + `marrow.item_equippable_slot` (`ITEM_EQUIP_HEAD`) as well as `#minecraft:head_armor` |
| `theoneprobe:hasprobe_hand` (item) | Empty default; datapack opt-in for held probe items | `done` | Checked via `Data.tag_has` |
| `minecraft:head_armor` (item) | 3 probe helmets (`replace: false`) | `done` | Grants vanilla `#minecraft:enchantable/head_armor` |

Upstream has zero loot tables, advancements, enchantments, damage types, worldgen features, or villager trades.

## 6. Entities, Effects, Fluids, Particles (0)

Upstream registers none.

## 7. Block Probe Providers (15)

| Row | Feature | Upstream Source | Status | Notes |
|---|---|---|---|---|
| B01 | Standard block icon (`getCloneItemStack`) & name | `DefaultProbeInfoProvider.showStandardBlockInfo` | `done` | Uses `WorldRead.block_meta` (`clone_item_hash` -> `block_item_hash`) and `Assets.localize` with vanilla `Language` fallback |
| B02 | Mod display name (`MODNAME` style) | `Tools.getModName(Block)` | `done` | Uses `Core.mod_name_for_namespace` backed by `MCAT` (with capitalized namespace fallback) |
| B03 | Silverfish disguise (`InfestedBlock.getHostBlock`) | `showStandardBlockInfo` | `done` | Uses `BlockMeta.host_state_id` and `BLOCK_META_INFESTED` for both header and harvest info unless `DEBUG` or `showSilverfish` |
| B04 | Liquid block display (water/lava/modded, `showLiquids`) | `showStandardBlockInfo` | `done` | Uses `BlockMeta` `fluid_hash` / `fluid_bucket_hash`, `Data.fluid_tint`, and real `*_still` sprites via `Ui.sprite` |
| B05 | Crop growth (`age` / `maxAge`, `Fully grown` / `Growth: X%`) | `showGrowthLevel` | `done` | Discovers exact `maxAge` dynamically via `WorldRead.block_state_id` (cached, zero hardcoded table) |
| B06 | Harvest tool & tier tags (`tooltypeTags`, `harvestabilityTags`) | `HarvestInfoTools.showHarvestLevel` | `done` | Uses `Data.tag_has` against live `MTAG` (vanilla + mod tags) |
| B07 | Harvestability with held item (checkmark/X, `icons.png`) | `HarvestInfoTools.showHarvestInfo` / `showCanBeHarvested` | `done` | Uses `WorldRead.block_tool_check(player_id, TOOL_SLOT_MAINHAND, disp_state)`; client cache invalidates on held-item swap |
| B08 | Redstone power (wire + sided block signal) | `showRedstonePower` | `done` | `redstone_wire` `power` plus `WorldRead.redstone_signal(dim, x, y, z, face)` sided `(weak, strong)` |
| B09 | Lever, comparator, repeater settings | `showLeverSetting` | `done` | Parsed from `WorldRead.block_state_name` |
| B10 | Container contents (compact 10x4 & detailed, loot table, lock) | `ChestInfoTools` | `done` | `container_info` / `container_slot_get` / `container_slot_name` (unopened loot tables never unpacked, silent lock check, distinct `meta_id` hover names, `showSmallChestContentsWithoutSneaking`), plus `port_slot_count` and `port_slots_query` for `PortBus` |
| B11 | Energy (`FE` bar & text) & heat (`J`) | `showEnergy` | `done` | Reads `PortBus` `PORT_DOMAIN_ENERGY` and `PORT_DOMAIN_HEAT` (J above ambient) across faces / `FACE_NONE` |
| B12 | Fluid tanks & chemicals (`mB`, modes 1/2/3) | `showTankInfo` | `done` | `PortBus` `PORT_DOMAIN_FLUID` and `PORT_DOMAIN_CHEMICAL` via `port_slots_query`; mode 1 renders tiled tinted still-sprites |
| B13 | Brewing stand, spawner, skull, furnace, beehive, jukebox | `showBrewingStandInfo`, `showMobSpawnerInfo`, `showSkullInfo` | `done` | Live reads via `WorldRead.block_entity_info` (`fuel`/`brewTime`, `Mob:`, `Player:`, furnace cook/fuel, beehive bees/honey/sedated, jukebox disc/playing) |
| B14 | Note block (`instrument`, `F#..F#`, `0..24`) | `showNoteblockInfo` | `done` | Parsed from `WorldRead.block_state_name` |
| B15 | Debug block info (`creativeprobe`) | `DebugProbeInfoProvider` | `done` | `Reg Name`, `Unlocname`, `Class` (`block_class_name`), `Hardness`, sided `Power W/S`, `Light` (`BlockMeta.light_emission`), `TE` (`block_entity_info`), and unopened loot table ID |

## 8. Entity Probe Providers (10)

| Row | Feature | Upstream Source | Status | Notes |
|---|---|---|---|---|
| E01 | Entity targeting (`mc.hitResult` + `blacklistEntities`) | `OverlayRenderer.renderHUDEntity` | `done` | Uses `PlayerVitals.target_kind == TARGET_ENTITY` + ray-AABB extension with `player_eye_height`; supports `*`, `modid`, `modid:id` |
| E02 | Standard entity name & mod name | `DefaultProbeInfoEntityProvider.showStandardInfo` | `done` | `WorldRead.entity_display_name` (incl. custom name and villager profession) + `Core.mod_name_for_namespace` |
| E03 | 3D rotating entity preview (`renderBlacklist`) | `ElementEntityRender` / `RenderHelper.renderEntity` | `done` | Live `Ui.entity` with auto-fit `scale = 0.0`, rotating `yaw_deg`, `pitch_deg = 10.0`, honoring `renderBlacklist` |
| E04 | Mob health (hearts bar + `EXTENDED` `Health: X / Y`) | `DefaultProbeInfoEntityProvider` | `done` | `WorldRead.entity_details` `health`/`max_health` with vanilla `minecraft:hud/heart/{full,half}` sprites |
| E05 | Mob armor bar | `DefaultProbeInfoEntityProvider` | `done` | `WorldRead.entity_details` `armor` with vanilla `minecraft:hud/armor_{full,half}` sprites |
| E06 | Baby mob growth (`Growing time: Xs`) | `DefaultProbeInfoEntityProvider` | `done` | `EntityDetails.age` (`ED_FLAG_AGEABLE`) |
| E07 | Mob potion effects (beneficial color, potency, duration) | `DefaultProbeInfoEntityProvider` | `done` | `WorldRead.entity_effects` with `ENTITY_EFFECT_FLAG_BENEFICIAL` and localized `effect.*` / `potion.potency.*` |
| E08 | Item frame (item, hover name, `EXTENDED` rotation, `Empty`) | `DefaultProbeInfoEntityProvider` | `done` | `ED_FLAG_IS_ITEM_FRAME`, `EntityDetails.item_rotation`, and `WorldRead.entity_item(eid, ENTITY_HAND_MAIN)` |
| E09 | Animal owner, horse stats (jump/speed), wolf collar | `DefaultProbeInfoEntityProvider` | `done` | `EntityDetails` owner UUID + `WorldRead.username_for_uuid`, `collar_color`, and exact upstream horse jump polynomial / speed |
| E10 | Debug entity info (`Tot armor`, `Age`, `Absorption`, `AI Move Speed`, `Revenge Timer`, `Growing Age`) | `DebugProbeInfoEntityProvider` | `done` | Live `EntityDetails` fields when holding `creativeprobe` |

## 9. HUD Elements & Renderer (13)

| Row | Feature | Status | Notes |
|---|---|---|---|
| H01 | `Vertical` & `Horizontal` panels (spacing, padding, alignment, border) | `done` | Flat arena-indexed `ProbeInfo` tree (iterative, stack-safe) |
| H02 | `Text` & `ItemLabel` with 11 `TextStyleClass` + `context` + rich codes | `done` | `GLYPH_FLAG_RICH \| GLYPH_FLAG_SHADOW` passed to both `Ui.glyph_run` and `Ui.measure_text` (no trailing padding from formatting codes) |
| H03 | `Item` icon + compact count (`k`/`m`/`g`) | `done` | `Ui.item` |
| H04 | `Icon` (`theoneprobe:textures/gui/icons.png`) | `done` | `Ui.sprite` |
| H05 | `Progress` bar (solid & alternating 1px stripes, alignment, `NumberFormat`) | `done` | `FULL`, `COMPACT` (with `mB` -> `B`/`kB`), `COMMAS`, `NONE` |
| H06 | `Progress` `lifeBar` & `armorBar` (vanilla `hud/heart/*`, `hud/armor_*`) | `done` | Vanilla GUI sprites via `Ui.sprite` with tight `measure_icon_stat_width` |
| H07 | `Tank` & `Fluid` still-sprite rendering | `done` | Tiled `*_still` sprites tinted with `Data.fluid_tint` (`0xFF000000 \| rgb`) |
| H08 | `Entity` 3D rotating preview | `done` | `Ui.entity` |
| H09 | `Padding` element | `done` | Exact width/height spacer |
| H10 | `OverlayStyle` box (`boxLeftX/RightX/TopY/BottomY`, `boxThickness`, `boxOffset`, `boxBorderColor`, `boxFillColor`, `tooltipScale`) | `done` | Pixel-snapped, `0px` radius, publishes HUD exclusion rect |
| H11 | Mining break progress (`showBreakProgress` 0/1/2) | `done` | Live `WorldRead.break_progress()` appended as bar (`1`) or text (`2`) while mining the targeted block |
| H12 | Cache, 500ms backoff, 5s cleanup, anti-flicker, `waitingForServerTimeout` | `done` | Bounded to 128 block + 128 entity entries; invalidates on `ProbeMode` or held-item change |
| H13 | Hidden on `F1`, `F3`, `TitleScreen`, `PauseScreen`, `ChatScreen`, open screens; exact eye height | `done` | `hud.hidden`, `Ui.hud_bars()` (`HUD_BAR_FLAG_DEBUG_OPEN`) / `Ui.debug_overlay_state()`, `Ui.gui_screen_open()`, `Ui.is_screen_suspended()`, and `WorldRead.player_eye_height` |

## 10. GUIs (2)

| Screen | Trigger | Features | Status |
|---|---|---|---|
| `GuiConfig` (`0x5401`) | Right-click `probe`, sneak+right-click `probenote`, `/theoneprobe config`, `/top config`, `/topcfg`, Mod Menu (`SCREEN_EVENT_OPEN_CONFIG`) | 9-zone placement preview with live `Oak Log` sample, 4 presets, 5 scale buttons (`--`, `-`, `0`, `+`, `++`), option toggles (`Visible`, `Liquids`, `Compact`, `Ext. Main`, `Break`), `Done`, `Escape`, immediate `Save.cfg_set` | `done` |
| `GuiNote` (`0x5402`) | Right-click `probenote`, `/theoneprobe need`, `/top need`, `/topneed` | All 4 `needsProbe` explanations, `Needed` / `Not needed` / `Extended` buttons (hidden when `PROBE_NEEDEDHARD`), `Config` & `Close`, `Escape` | `done` |

**GUI background texture decision (`config.png`, `note.png`, `scene.png`):** Intentionally kept on Marrow's native `kit_vanilla` pixel-art 9-slice beveled panels (`0px` radius, `gui.blood`) instead of porting upstream's `config.png`, `note.png`, and `scene.png`. `scene.png` is a legacy pre-Marrow screenshot and is replaced in `GuiConfig` by a framed live-world preview pane (backdrop cutout showing the live 3D world) with a 3x3 anchor grid. Keeping `kit_vanilla` matches Marrow's native UI convention, avoids unused/legacy PNGs, and preserves the verified 720p and ultrawide golden snapshots (`43_gui_config_waila.png`, `uw_09_gui_config_waila.png`). See `THIRD_PARTY_NOTICES.md`.

## 11. Keybinds (2)

| ID | Default | Context | Category | Status |
|---|---|---|---|---|
| `theoneprobe:toggle_visible` (`key.theoneprobe.toggle_visible`) | Unbound (`0`) | `IN_GAME` | `key.category.theoneprobe.keys` | `done` |
| `theoneprobe:toggle_liquids` (`key.theoneprobe.toggle_liquids`) | Unbound (`0`) | `IN_GAME` | `key.category.theoneprobe.keys` | `done` |

Both are registered via `MCNT` `TBL_KEYBIND` into vanilla `Options -> Controls -> Key Binds` and polled via `Input.keybind_just_pressed` and `Input.keybind_down` (for `holdKeyToMakeVisible`).

## 12. Commands (4 upstream + 2 aliases + 1 op setter)

| Command | Perm Level | Behavior | Status |
|---|---:|---|---|
| `/theoneprobe config`, `/top config`, `/topcfg` | `0` | Declarative Brigadier `MCMD` + tab-complete + `/execute`; sends `S2C_OPEN_GUI(GUI_CONFIG)` | `done` |
| `/theoneprobe need`, `/top need`, `/topneed` | `0` | Declarative Brigadier `MCMD` + tab-complete + `/execute`; sends `S2C_OPEN_GUI(GUI_NOTE)` | `done` |
| `/theoneprobe need <mode>`, `/top need <mode>`, `/topneed <mode>` | `2` | Sets server `needsProbe` (`0..3` or `notneeded`/`needed`/`hard`/`extended`), persists, syncs `S2C_SERVER_POLICY`, sends feedback; enforced in both Brigadier and `server_on_command` | `done` |

## 13. Config Options (53)

All upstream `COMMON_CONFIG` and `CLIENT_CONFIG` keys are implemented in `config.blood` with exact defaults and bounds:
`needsProbe` (3, 0..3), `extendedInMain` (false), `supportBaubles` (true, no-op without Baubles), `spawnNote` (true), `showCollarColor` (true), `showRF` (1, 0..2), `showTank` (1, 0..3), `rfFormat` (COMPACT), `tankFormat` (COMPACT), `timeout` (300, 10..100000), `waitingForServerTimeout` (2000, -1..100000), `maxPacketToServer` (20000, -1..32768), `probeDistance` (6.0, 0.1..200.0), `showDebugInfo` (true), `compactEqualStacks` (true), `loggingThrowableTimeout` (20000, 1..10000000), `rfbarFilledColor` (`ffdd0000`), `rfbarAlternateFilledColor` (`ff430000`), `rfbarBorderColor` (`ff555555`), `tankbarFilledColor` (`ff0000dd`), `tankbarAlternateFilledColor` (`ff000043`), `tankbarBorderColor` (`ff555555`), `showItemDetailThresshold` (4, 0..20), `showSmallChestContentsWithoutSneaking` (0, 0..1000), `showContentsWithoutSneaking`, `dontShowContentsUnlessSneaking`, `dontSendNBT`, `blacklistEntities`, `renderBlacklist`, `tooltypeTags`, `harvestabilityTags`, `harvestStyleVanilla` (true), `boxLeftX` (5), `boxRightX` (-1), `boxTopY` (5), `boxBottomY` (-1), `boxBorderColor` (`ff999999`), `boxFillColor` (`55006699`), `boxThickness` (2, 0..20), `boxOffset` (0, 0..20), `showLiquids` (false), `isVisible` (true), `holdKeyToMakeVisible` (false), `tooltipScale` (1.0, 0.4..5.0), `chestContentsBorderColor` (`ff006699`), `showBreakProgress` (1, 0..2), 17 `ConfigMode` entries (`showModName`, `showHarvestLevel`, `showCanBeHarvested`, `showCropPercentage`, `showChestContents`, `showChestContentsDetailed`, `showRedstone`, `showMobHealth`, `showMobGrowth`, `showMobPotionEffects`, `showLeverSetting`, `showTankSetting`, `showBrewStandSetting`, `showMobSpawnerSetting`, `showAnimalOwnerSetting`, `showHorseStatSetting`, `showSilverfish`) plus `showNoteblock` and `showSkullInfo`, and all 11 `style.<TextStyleClass>` entries. Status: `done`.

## 14. Networking & Persistence (7)

| Message / Blob | Direction | Validation | Status |
|---|---|---|---|
| `C2S_GET_INFO` | C2S | Exact length, finite `hit_vec`, valid `mode`/`face`, rate limit, alive, same dim, loaded chunk, reach, `needsProbe`, `DEBUG` held check | `done` |
| `C2S_GET_ENTITY_INFO` | C2S | Exact length, finite `hit_vec`, valid `mode`, rate limit, alive, same dim, entity exists, reach, blacklist, `needsProbe`, `DEBUG` held check | `done` |
| `S2C_RETURN_INFO` | S2C | Bounded elements (<=256), depth (<=8), strings (<=512), fail-closed decode | `done` |
| `S2C_RETURN_ENTITY_INFO` | S2C | Same bounded `ProbeInfo` decode | `done` |
| `S2C_OPEN_GUI` | S2C | Exact length, `gui` in `{0, 1}` | `done` |
| `S2C_SERVER_POLICY` | S2C | Exact length, `needs_probe` in `0..=3` (sent on join and op change) | `done` |
| `TOPN` v1 (`playergotnote`) | World save blob | Magic, version, count cap, exact length, `xxh64` integrity tag; fail-closed | `done` |

## 15. Audio (0)

Upstream has no `sounds.json` or `.ogg` files.

## 16. Localization (6)

`en_us`, `de_de`, `fr_fr`, `pt_br`, `ru_ru`, and `zh_cn` JSON files shipped and validated (including `key.theoneprobe.toggle_visible` and `key.theoneprobe.toggle_liquids`), with vanilla `Language` fallback through `Assets.localize`. Status: `done`.

## 17. Cross-Mod Runtime API (`theoneprobe.api.v1`)

Declared in `marrow.blood` with `has_services: true` and `provides: ["theoneprobe.api.v1"]`, implemented in `api.blood` and dispatched via `on_service_call` in `lib.blood`. All payloads are bounded, strictly validated little-endian binary formats. Registrations are owner-isolated by `caller_slot`, capped at `MAX_API_PROVIDERS = 64`, sorted by `(priority, seq)`, and persisted across world loads (cleared on shutdown). When zero providers are registered (`active_kinds == 0`), `build_block_probe_info_with_api` and `build_entity_probe_info_with_api` take a zero-overhead fast path with zero `Core.service_call` invocations and zero request/reply allocations.

| Upstream `ITheOneProbe` Hook | `theoneprobe.api.v1` Contract | Status | Notes |
|---|---|---|---|
| `registerProvider` (`IProbeInfoProvider`) | `OP_REGISTER_PROVIDER` (`PROVIDER_KIND_BLOCK_INFO`) -> `CB_BLOCK_INFO` (`102`) | `done` | `64` B req; reply is `0` B or `codec.blood` `ProbeInfo` (`<= 16 KiB`, `<= 64` non-root nodes) appended under root |
| `registerEntityProvider` (`IProbeInfoEntityProvider`) | `OP_REGISTER_PROVIDER` (`PROVIDER_KIND_ENTITY_INFO`) -> `CB_ENTITY_INFO` (`105`) | `done` | `72` B req; reply is `0` B or `codec.blood` `ProbeInfo` (`<= 16 KiB`, `<= 64` non-root nodes) appended under root |
| `registerBlockDisplayOverride` (`IBlockDisplayOverride`) | `OP_REGISTER_PROVIDER` (`PROVIDER_KIND_BLOCK_OVERRIDE`) -> `CB_BLOCK_OVERRIDE` (`101`) | `done` | `64` B req; reply `[0]` (unhandled) or `[1] + ProbeInfo` (replaces standard header, stops chain) |
| `registerEntityDisplayOverride` (`IEntityDisplayOverride`) | `OP_REGISTER_PROVIDER` (`PROVIDER_KIND_ENTITY_OVERRIDE`) -> `CB_ENTITY_OVERRIDE` (`104`) | `done` | `72` B req; reply `[0]` (unhandled) or `[1] + ProbeInfo` (replaces standard header, stops chain) |
| `registerProbeConfigProvider` (`IProbeConfigProvider`) | `OP_REGISTER_PROVIDER` (`PROVIDER_KIND_CONFIG`) -> `CB_BLOCK_CONFIG` (`100`) / `CB_ENTITY_CONFIG` (`103`) | `done` | `85` B / `93` B req (includes 21-byte `ProbeConfigView`); reply is `0` B or 25-byte `mask: u32 + 21` field patch validated atomically; `TopConfig` is cloned only when a patch applies |
| `createProbeConfig` / version & lifecycle | `OP_API_VERSION` (`1`), `OP_REGISTER_PROVIDER` (`2`), `OP_UNREGISTER_PROVIDER` (`3`), `OP_GET_DEFAULT_CONFIG` (`4`) | `done` | Exact-length LE requests; owner-isolated update/unregister; `API_STATUS_*` responses |
| `registerElementFactory` (`IElementFactory`) | Not exposed | `n/a` | Marrow mods are isolated native `.bmod` modules with no shared JVM classloading or arbitrary client-side render callbacks inside TOP's HUD pass; providers compose from all 11 built-in `ElementKind` nodes (`Vertical`, `Horizontal`, `Text`, `Item`, `ItemLabel`, `Icon`, `Progress`, `Tank`, `Fluid`, `Entity`, `Padding`) |
