# RevCraft Architecture & Research Protocol

## 1. Mandatory Research Directive
**For every future task, Claude MUST:**
1. Search online for official Fabric 1.21.1 documentation.
2. Inspect the source code of any third-party mod being integrated (unzip the `.jar` or check GitHub).
3. Verify that suggested code uses the correct event/mixin pattern for 1.21.1.
4. Never guess at an API; search first.

## 2. Project Structure (RevCraft: Ultimate)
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


## 4. The Mod List (Subject to Change)
**Current Focus**: RevCraft: Ultimate (Fabric 1.21.1).
*(If a task involves a mod not listed, Claude must research it before proceeding).*

- "Limitless" Banners
- 3d\-Skin\-Layers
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
- Blur\+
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
1. **Research**: Search the web/read source code.
2. **Analyze**: Read the relevant RevCraft files.
3. **Propose**: Suggest a plan with file paths.
4. **Code**: Implement in chunks, explaining each step.
5. **Verify**: Check for syntax errors and logical consistency.
