# RevCraft Architecture & Research Protocol

> **Document Status:** Living document. **Additive edits only** — never create a parallel or replacement architecture document. New knowledge is appended to the relevant section or added as a new numbered subsection.

## 0. Series vs. Edition (Read First)

**The series.** RevCraft is a nine-edition modpack series. Every edition shares the same design philosophy: Minecraft reimagined as a sandbox that gives players a place to experience generative chaos, build their dreams, and learn to be builders and fighters, all with warmth and joy, not fear. The **Ultimate** edition is the flagship.

**The loader is an edition-level decision, not a series-level one.** Each edition independently chooses its mod loader based on the mod stack it needs. Ultimate is **Fabric 1.21.1** because the mods Ultimate required (Mythic Metals, Better Combat, Shield Lib, Universal Enchants, Entity Player Compat, Fresh First Person, EMF/ETF, etc.) are Fabric-native. This is a dependency-driven choice, not a philosophical one. The other eight editions' loaders are **not yet decided**.

**What this document covers.** This document describes the **Ultimate** edition (Fabric 1.21.1) in detail. It is the single source of truth for Ultimate's structure. When another edition's loader is decided, that edition gets its own architecture section or document that inherits the series philosophy from this preamble but replaces the loader-specific implementation layer.

**What survives a loader change.** The design systems are loader-independent and must survive intact across editions:
- The Six-Criterion Filter and the Enhancement Principle (`Weapon Matrix Criteria.md`)
- The Tier Ceiling, Reach Penalty, and DPS Cap rules
- The Infuser Table socket/progression rules (`Weapon Matrix.md` §3)
- The armor/shield Primary Quirk + Secondary Base Stat model (`Armor & Tools Matrix.md`, `Shield Prompt.md`)
- The "hide, don't unregister" principle for recipe-viewer visibility

**What does not survive a loader change.** Registration APIs, event systems, mixin configuration, source-set layout, entrypoint declarations, and asset-merging mechanics are loader-bound. A Fabric pattern must never be assumed to have a NeoForge (or any other loader) equivalent without verification.

### Edition Loader Matrix (TBD)

| Edition | Loader | MC Version | Rationale | Key mods forcing the choice |
| :--- | :--- | :--- | :--- | :--- |
| **Ultimate** (flagship) | Fabric | 1.21.1 | Mod stack is Fabric-native | Mythic Metals, Better Combat, Shield Lib, Universal Enchants, Entity Player Compat, Fresh First Person, EMF/ETF |
| Edition 2 | TBD | TBD | — | — |
| Edition 3 | TBD | TBD | — | — |
| Edition 4 | TBD | TBD | — | — |
| Edition 5 | TBD | TBD | — | — |
| Edition 6 | TBD | TBD | — | — |
| Edition 7 | TBD | TBD | — | — |
| Edition 8 | TBD | TBD | — | — |
| Edition 9 | TBD | TBD | — | — |

## 1. Mandatory Research Directive

**For every future task, Claude MUST:**

0. **Confirm scope first.** Identify which edition and which loader are in scope before doing anything else. If the task is about Ultimate, the loader is Fabric 1.21.1. If the task is about another edition, confirm that edition's loader (from the Edition Loader Matrix or from the user) and do not assume Fabric. Do not port patterns across loaders without verifying the target loader's equivalent.
1. **Search online** for official documentation for the **in-scope loader and MC version** (Fabric 1.21.1 docs for Ultimate; the appropriate docs for any other edition).
2. **Inspect the source code** of any third-party mod being integrated — unzip the `.jar` or check GitHub — for the **in-scope loader's build** of that mod.
3. **Verify** that suggested code uses the correct event/mixin/registration pattern for the in-scope loader and MC version.
4. **Never guess at an API; search first.**

## 2. Project Structure (RevCraft: Ultimate — Fabric 1.21.1)

> Note: the source-set split below is Fabric Loom's convention. It is Ultimate-specific. Other loaders use different layouts (e.g., a single source set with client-only event subscribers gated by `Dist.CLIENT`). The invariant that survives loader changes is: **client-only code must never be reachable from the common/server entrypoint.**

- **Main Source Set**: `src/main/java/com/haimkashif/revcraft/`
  - Contains `ModInitializer` (`RevCraft.java`), item registration (`RevCraftItems.java`), and server-side event logic.
  - Mixins go in `mixin/` and are registered in `revcraft.mixins.json`.
- **Client Source Set**: `src/client/java/com/haimkashif/revcraft/client/`
  - Contains `ClientModInitializer` (`RevCraftClient.java`).
  - **CRITICAL**: Client-only code (rendering, tooltips) must NEVER go in `src/main/java`.
- **Data Pack**: `src/main/resources/data/`
  - `c/tags/item/hidden_from_recipe_viewers.json` for hiding items.
  - `revcraft/recipes/` for custom recipes.

## 3. Core Mechanics & Patterns

### 3.1 Loader-Independent Design Constraints

These are **design constraints, not code**. They must be respected by any implementation on any loader:

- **Six-Criterion Filter + Enhancement Principle**: every metal/weapon fusion must pass all six criteria and must be additive — no weakening, no gating, no dilution.
- **Tier Ceiling**: a weapon class never elevates a metal above its tier.
- **Reach Penalty**: highest-damage metals are restricted to short-reach, high-commitment classes.
- **DPS Cap**: fast classes have their base damage capped by metal tier to prevent tick-rate breakage.
- **Self-Infusion Ban**: no item can be infused with its own base metal's properties.
- **Primary Quirk + Secondary Base Stat**: every metal entry carries both, so it is mathematically unique without breaking the tier ceiling.
- **Hide, don't unregister**: recipe-viewer visibility is controlled by tags (`c:hidden_from_recipe_viewers`), never by unregistering the item.

### 3.2 Fabric 1.21.1 Implementation Patterns (Ultimate)

- **Item registration**: `Registry.register(BuiltInRegistries.ITEM, Identifier.of("revcraft", "name"), new Item(...))` in the main initializer or `RevCraftItems`.
- **Recipe-viewer hiding**: add the item ID to `src/main/resources/data/c/tags/item/hidden_from_recipe_viewers.json`.
- **Client tooltips**: `ItemTooltipCallback` (Fabric API, client) in `RevCraftClient`.
- **Server-side entity events**: `ServerLivingEntityEvents` (Fabric API) in the main source set.
- **Mixins**: only when a Fabric API event does not exist for the hook. Registered in `revcraft.mixins.json`.
- **Entrypoints**: `fabric.mod.json` declares `main` → `RevCraft` and `client` → `RevCraftClient`.

### 3.3 Third-Party Mod Integration Surfaces (Ultimate)

- **Shield Lib**: shield registration API, custom shield classes, shield block event hooks.
- **Universal Enchants**: removes enchantment restrictions; optional Protection stacking with innate abilities (EPF cap respected).
- **Better Combat**: resource-driven `WeaponAttributes` JSON for range, combos, animations, sounds.
- **Entity Player Compat**: compatibility layer for EMF/PlayerAnimator-based animations; tunes two-handed idle stances and attack animations so Better Combat and Fresh Animations' player extension do not conflict.
- **Fresh First Person**: renders the third-person player model in first-person view; designed to pair with Fresh Animations: Player Extension.
- **EMF/ETF**: entity model/texture features; asset-driven.

## 4. The Mod List (Subject to Change)

**Current Focus**: RevCraft: Ultimate (Fabric 1.21.1).
*(If a task involves a mod not listed, Claude must research it before proceeding).*

> Note: this list is Ultimate's. Other editions will have their own mod lists. The list below is not a series-wide manifest.

- "Limitless" Banners
- 3d-Skin-Layers
- ALICompat
- Accessories
- Accessories Compatibility Layer
- AdvancedCoreInfo
- AdvancedLootInfo
- Alex's Mobs
- Alexandria
- AllTheTrims
- Alloy Forgery
- Animal Feeding Trough
- AppleSkin
- Architectury
- BBE
- Backported Spears
- BadOptimizations
- Balm
- Bartering Station
- Better Advancements
- BetterThanMending
- Biolith
- BiomesOPlenty
- Blur+
- Bogged Spawn
- CIT Resewn
- CYE: Recipe Control
- Cherished Worlds
- ChoiceTheorem's Overhauled Village
- Citadel
- ClearWaterLava
- Cloth Config v15
- Collective
- Configurable
- Continuity
- Controlify
- Controlling
- CosmeticArmorReworkedForked
- Critters and Companions
- Crops Love Rain
- Croptopia
- CustomSkinLoader Bootstrap
- Cut Through
- Debugify
- Dungeons and Taverns
- Dynamic FPS
- Earth & Water
- Easy Anvils
- Easy Elytra Takeoff
- Easy Magic
- Easy Shulker Boxes
- Elytra Vaults
- Entity Model Features
- Entity Texture Features
- EntityCulling
- EpheroLib
- Equipment Compare
- Expanded Axe Enchanting
- Expanded Trident Enchanting
- Explorer's Compass
- Fabric API
- Fabric Language Kotlin
- Falling Leaves
- FallingTree
- Farmer's Delight
- Fast Item Frames
- Fast Noise
- FastQuit
- FerriteCore
- Forge Config API Port
- Fragmentum
- Freecam
- Friends&Foes
- Fzzy Config
- Gamma Utils
- GeckoLib 4
- GlitchCore
- Glowing Torchflower
- Gravestones
- Husk Spawn
- Hybrid API
- Hybrid Aquatic
- Iceberg
- ImmediatelyFast
- Incendium
- Jump Over Fences
- Krypton
- LambDynamicLights
- Lazy Chunk Load
- Lithostitched
- Luck All Bonus
- MCPitanLib
- MaLiLib
- MidnightLib
- Mob Lassos
- Mod Menu
- Model Gap Fix
- ModernFix
- Mythic Metals
- Nature's Compass
- Nether Weather
- NexusLib
- No Feather Trample
- No Resource Pack Warnings
- NotEnoughAnimations
- Nullscape
- Obscure Tooltips
- OptiGUI
- Packed Packs
- Pick Up Notifier
- Pickable Villagers
- Platform
- PneumonoCore
- Potion Cauldron
- Puzzles Lib
- Reese's Sodium Options
- Resourceful Lib
- Resourcefulconfig
- RevCraft
- Roughly Enough Items
- RuntimeTrims
- Saturation Plus
- Searchables
- Sensible Stackables
- Shield Fixes
- Shield Lib
- Shulker Box Tooltip
- Simple Homing XP
- Simply Swords
- Smooth Boot
- Sodium
- Sodium Extra
- Sophisticated Backpacks
- Sophisticated Core
- Sophisticated Storage
- Status Effect Bars
- Stray Spawn
- TerraBlender
- Trade Cycling
- Trimmable Tools
- Trimmed
- Trinkets
- Uncrafting Table
- Universal Enchants
- VanillaBackport
- Walksy Lib
- Waystones
- Xaero's Minimap
- Xaero's World Map
- YUNG's API
- YUNG's Better Desert Temples
- YUNG's Better Dungeons
- YUNG's Better Jungle Temples
- YUNG's Better Mineshafts
- YUNG's Better Ocean Monuments
- YUNG's Better Strongholds
- YUNG's Better Witch Huts
- YetAnotherConfigLib
- ZConfig
- Zoomify
- oωo

## 5. Task Execution Protocol

1. **Scope**: Confirm edition and loader before anything else.
2. **Research**: Search the web/read source code for the in-scope loader and MC version.
3. **Analyze**: Read the relevant RevCraft files.
4. **Propose**: Suggest a plan with file paths.
5. **Code**: Implement in chunks, explaining each step.
6. **Verify**: Check for syntax errors and logical consistency.
7. **Document**: If the task produced durable architectural knowledge (a new pattern, a new integration surface, a corrected rule), add it **additively** to this document in the relevant section. Do not create a new architecture document, a "v2", or a parallel file. If a section needs restructuring, propose the edit and wait for confirmation.