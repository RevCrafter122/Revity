# RevCraft: Ultimate – Metals and Stuff

> **Document Status:** Reference Document (Beta Phase)
> **Purpose:** Single source of truth for every metal's raw stats, innate quirks, and available equipment. The Weapon Matrix references this document instead of restating metal quirks in every table.

---

## 1. Metals

*Sorted alphabetically. Includes Ores, Alloys, Vanilla metals, Rare Drops, and Legendary variants.*

| Metal (Type) | Metal (Type) | Metal (Type) | Metal (Type) |
| :--- | :--- | :--- | :--- |
| **Adamantite** (ore) | **Aquarium** (ore) | **Aquarium Pearl** (drop) | **Banglum** (ore) |
| **Banglum Chunk** (drop) | **Bronze** (alloy) | **Carmot** (ore) | **Carmot Stone** (drop) |
| **Celestium** (alloy) | **Copper** (vanilla) | **Diamond** (vanilla) | **Durasteel** (alloy) |
| **Gold** (vanilla) | **Hallowed** (alloy) | **Iron** (vanilla) | **Kyber** (ore) |
| **Legendary Banglum** (alloy) | **Light Steel** (alloy) | **Manganese** (ore) | **Metallurgium** (alloy) |
| **Midas Gold** (ore) | **Mythril** (ore) | **Netherite** (vanilla) | **Orichalcum** (ore) |
| **Osmium** (ore) | **Palladium** (ore) | **Platinum** (ore) | **Prometheum** (ore) |
| **Quadrillium** (ore) | **Runite** (ore) | **Silver** (ore) | **Silver Steel** (alloy) |
| **Star Platinum** (alloy) | **Star Silver** (alloy) | **Starrite** (ore) | **Steel** (alloy) |
| **Tidesinger** (alloy) | **Tin** (ore) | **Unobtainium** (ore) | |

*Silver is the raw ore; **Silver Steel** is the alloy forged from Iron + Silver, and is the metal used for gear. Silver Steel has the same base stats as Bronze and Gold, but deals -20% damage to players and 3x damage to undead mobs, can legally hold mutually-exclusive enchantments (e.g. Sharpness V + Smite V), and reduces undead-applied effects.* 

### **Adamantite**

- **Location:**
  - Deep underground in **any Overworld biome** at **Y = -57 to -20**; highest concentration at **Y = -37** (0.0605% chance).
  - Generates as **Deepslate Adamantite Ore** in the deepslate layer, replacing deepslate.
  - Requires a **Mining Level 3 pickaxe** (Diamond tier) to mine.
- **Innate Quirk:**
  - **None by default.** RevCraft: Ultimate adds **Armor Shred** to all weapons made from Adamantite Ingots (see Weapon Matrix for exact fusions).
- **Recipe:**
  - **Smelting:** Blast Furnace or **Alloy Forge Tier 2+**. **1 Adamantite Ore → 1 Adamantite Ingot** per forge tier level (Tier 2 yields 2 ingots per ore). Cannot be smelted in a regular Furnace.
  - **Alloy input:** Adamantite ore/ingots are an ingredient in **Hallowed Ingots** (with Mythril and Orichalcum, Tier 2 Forge) and **Metallurgium Ingots** (with Mythril, Orichalcum, Palladium, and Unobtainium, Tier 2 Forge).
- **Uses:**
  - **Armor:** Adamantite Helmet, Chestplate, Leggings, Boots (+3/+8/+6/+3 Armor, +2.0 Toughness per piece).
  - **Tools:** Pickaxe, Axe, Shovel, Hoe.
  - **Weapons:** Vanilla Sword (universal baseline). Custom weapon assignments in `weapon matrix.md`: **Spear**, **Battle Axe**, **Scythe**.
  - **Special Items:**
    - **Block of Adamantite** — storage/decorative block; used to craft the Adamantite Anvil and the Adamantite Block Alloy Forge.
    - **Adamantite Nugget** — storage/conversion item (9 nuggets = 1 ingot).
    - **Adamantite Anvil** — anvil variant crafted from Adamantite Blocks (serves as an advanced anvil).
    - **Adamantite Block Alloy Forge** — a Tier 2 Alloy Forge variant built with Adamantite Blocks (requires Alloy Forgery).
    - **Adamantite Dust** — dust form used in smelting (added with dust-support mods such as Indrev/Mechanical Tech).
    - **Adamantite Horse Armor** — horse armor for Adamantite (added in 0.26.0-alpha; **not craftable in survival**, may not be present in 1.21.1 stable).

---

### **Aquarium**

- **Location:**
  - **Ocean biomes** — spawns between **Y = 38 and 60**; highest concentration at **Y = 43** (0.19% chance).
  - Requires **Mining Level 2** (Iron pickaxe) to mine.
- **Innate Quirk:**
  - **Amphibious Assassin** (RevCraft naming): **+100% underwater mining speed** on Aquarium tools and the Aquarium Helmet.
  - **Rare drop:** **Aquarium Pearl** when mining Aquarium Ore (2.5% base chance in 1.21.1).
- **Recipe:**
  - **Smelting:** Regular Furnace, Blast Furnace, or **Alloy Forge Tier 1+**; **1 Aquarium Ore → 1 Aquarium Ingot**.
- **Uses:**
  - **Armor:** Aquarium Helmet, Chestplate, Leggings, Boots (+2/+5/+4/+1 Armor, no Toughness).
  - **Tools:** Pickaxe, Axe, Shovel, Hoe — all grant **+100% underwater mining speed**.
  - **Weapons:** Vanilla Sword (universal baseline). Custom weapon assignments in `weapon matrix.md`: **Rapier**, **Cutlass**.
  - **Special Items:**
    - **Aquarium Glass** — decorative glass block that **counts toward a valid Conduit frame**, letting you see the Conduit while it is active.
    - **Aquarium Resonator** — a Conduit-dependent block that works like a small Beacon within an active Conduit's range, granting **Beacon Power II (Haste II + Water Breathing)**.
    - **Aquarium Steward** — a Conduit-dependent block that **damages nearby mobs**, similar to a Conduit but with increased range and damage.
    - **Aquarium Pearl** — rare drop used for Tidesinger gear and the Mythril Drill upgrade (see Aquarium Pearl entry).
    - **Aquarium Nugget** — storage/conversion item (9 nuggets = 1 ingot).
    - **Block of Aquarium** — storage/decorative block.

---

### **Aquarium Pearl** *(Metallic Drop)*

- **Location:**
  - **Rare drop from Aquarium Ore** when mined (2.5% base chance in 1.21.1; increases with Fortune).
  - Found in **Ocean biomes** (where Aquarium Ore generates).
- **Innate Quirk:**
  - **None.** It is a crafting material, not a gear metal.
- **Recipe / Source:**
  - **Drop:** Mined from Aquarium Ore (not crafted).
- **Uses:**
  - **Special Items:**
    - **Tidesinger Equipment** — combined with **Coral** to craft the Tidesinger Armor and Tools; superior to regular Aquarium in every way, grants **swim speed increase**, and Tidesinger weapons (Sword and Axe) come with **Riptide 3**.
    - **Mythril Drill Upgrade** — installed in a Smithing Table on the Mythril Drill; grants **Aqua Affinity** and **restores air when mining ores** (not reversible).
    - **Trident Crafting (legacy)** — historically used with Prismarine Shards and a Heart of the Sea to craft a Trident (verify current 1.21.1 recipe in-game).