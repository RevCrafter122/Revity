# RevCraft: Ultimate – Weapon Assignment Criteria

> **Document Status:** Core Design Document (Finalized)
> **Scope:** Strictly RevCraft: Ultimate (Vanilla+ Perfected Sandbox).
> **Purpose:** To ensure that every weapon added to the pack feels intentional, balanced, and deeply integrated into the game's progression. No weapon should be assigned to a metal based on guesswork.

## 🕸️ The Core Progression Philosophy: Linear + Branched
RevCraft: Ultimate does not use a purely linear progression (where Tier 4 is always mathematically better than Tier 3). Nor is it purely branched (where a wooden stick can be as good as a diamond sword if you build it right). 

It uses a **Hybrid Progression**, modeled exactly after Mythic Metals:
*   **Linear (The Ladder):** Higher-tier metals (Adamantite, Metallurgium, Celestium) have higher raw stat ceilings. A Tier 4 weapon will always have a higher potential damage output than a Tier 2 weapon.
*   **Branched (The Web):** Metals within the *same tier* (e.g., Adamantite, Mythril, Orichalcum) are **lateral peers**. They share the same stat ceiling, but offer completely different quirks. The player chooses their path based on playstyle, not raw numbers.

To assign a weapon type to a specific metal, it must pass through a **Five-Criterion Filter**. If a metal fails even one of these criteria, the combination is excluded, and the player must use the **Infuser Table** to apply that metal's quirk to a safer weapon base.

---

### 1. Thematic Resonance (The "Vibe")
*Does the metal's lore, color palette, and real-world inspiration match the physical identity of the weapon?*

*   **Example (Pass):** Steel and the Spear. Steel represents disciplined, industrial military might. The Spear represents structured infantry formations.
*   **Example (Fail):** Steel and the Rapier. The Rapier is a finesse duelist's weapon. Steel feels too clunky for it.
*   **Example (Pass):** Prometheum and the Rapier. Prometheum is the "living" jungle metal. Using it to deliver a toxic, venomous thrust (Poison) fits the "nature's thorns" theme.

### 2. Philosophic Resonance (The Playstyle)
*What does the metal represent emotionally or tactically, and does it match the weapon's combat loop?*

*   **Example (Pass):** Osmium and the Spear. Osmium is the "Immovable Object" (Knockback Resistance). The Spear is about holding your ground and controlling space. 
*   **Example (Fail):** Carmot and the Spear. Carmot is about Lifesteal and sustain (getting close). The Spear is about keeping enemies far away. Philosophically, they contradict each other.
*   **Example (Pass):** Banglum and the Mace. Banglum is explosive chaos. The Mace is a kinetic, high-impact slam. Pure aggression.

### 3. Technical Resonance (The Quirk)
*Do the metal's innate modded abilities actually synergize with the weapon's hitbox and mechanics?*

*   **Example (Pass):** Palladium and the Spear. Palladium applies Heat/Combustion. A Spear lets you apply these stacks safely from 4.5 blocks away.
*   **Example (Fail):** Adamantite and the Rapier. Adamantite's Armor Shred combined with the Rapier's 2.2 attack speed would break the DPS cap and destroy tanks in two seconds.
*   **Example (Pass):** Star Silver and the Mace. Star Silver negates fall damage. The Mace scales damage with fall distance. The quirk enables the weapon's core mechanic.

### 4. Base Stats & Combat Geometry (The Mathematics)
*How do the metal's raw numbers interact with the weapon's specific physics (Reach, Speed, or AoE), and how do we prevent stat inflation?*

This is the ultimate mathematical filter. A weapon is a delivery system for stats, and every weapon type has a different "Geometry." If the metal's stats break the geometry of the weapon, the combination is excluded.

*   **The Toolkit Consistency Rule (Primary Quirk + Secondary Stat):** Identical to how Mythic Metals implements its metals and metallic drops, each ore's toolkit (armor, tool, weapon, any extra item) is designed to be mathematically consistent with their linear + branched progression while still retaining its uniqueness. We must remember that Mythic Metals implements uniqueness in a metal's toolkit's **base stats** as well, while still keeping the math logical. Therefore, every weapon must have a **Primary Quirk** (the special ability, e.g., Armor Shred) AND a **Secondary Base Stat** (e.g., +Durability, +Attack Speed, +Armor Penetration). This ensures the weapon is mathematically unique without breaking the Tier Ceiling. (Example: Mythril has immense durability and high enchantability but no combat quirk; Adamantite has slightly less durability but gains Armor Shred).
*   **The Tier Ceiling Rule (No Cross-Tier Power Creep):** A weapon class cannot artificially elevate a metal to a higher tier. **A Tier 2 Aquarium Rapier must never out-damage a Tier 3 Tidesinger Sword or a Tier 4 Adamantite Spear.** The weapon class determines *how* the damage is delivered (speed, reach, AoE), but the metal's native tier determines the *stat ceiling*. 
*   **Metal Dictates Speed, Class Dictates Reach:** A weapon's hitbox (e.g., Spear = 4.5 blocks, Mace = 2.5 blocks) is fixed by its class. But its swing speed is dictated by the metal. Bronze makes a fast Mace; Metallurgium makes a slow, heavy Mace.
*   **The Reach Penalty:** Reach is the most powerful stat in PvP. Giving a 4.5-block Reach weapon to the absolute highest-damage metal in the game (**Metallurgium**) creates a mathematically unkillable god-weapon. High-outlier damage metals are restricted to short-reach, high-commitment weapons.
*   **The DPS Cap (The Code Limit):** Fast weapons multiply base damage through attack speed. To prevent them from eclipsing slower weapons (and breaking the game's tick-rate), their base damage must be artificially capped in the code based on the metal's tier. 
*   **The Efficiency V Expansion (The Friction-Reducer):** Efficiency is allowed on all weapons to increase attack speed. Fast weapons (Rapiers) hit a hard speed cap quickly to prevent tick-desyncs, while slow weapons (Metallurgium Maces) benefit massively, allowing players to grind for Efficiency V to make their heavy weapons feel responsive.
*   **The Self-Infusion Ban (No Double-Dipping):** A weapon or tool cannot be infused with properties from its own base metal. A player must use the Infuser Table to cover their gear's weaknesses with other metals, not to artificially inflate its existing stats. This prevents redundancy (e.g., an Adamantite Spear with an Adamantite Armor Shred book) and forces cross-metal synergies.

**Example (Pass - Toolkit Consistency):** The **Palladium Spear**. Its Primary Quirk is Heat/Combustion. Its Secondary Base Stat is +Reach (4.7 blocks). The increased reach justifies why a fire weapon is so deadly, without giving it zero cooldown (which would break the geometry).
**Example (Fail - Stat Inflation):** A Tier 2 metal getting a high-speed weapon and having its base damage buffed to match a Tier 4 metal. 

### 5. The Legendary Upgrade Rule (The Evolution)
*If a base metal gets a weapon class, its legendary counterpart automatically inherits it.*

*   **The Rule:** If a base metal (like Banglum or Aquarium) passes the filter and gets a weapon, its Legendary variant (Legendary Banglum or Tidesinger) automatically inherits that weapon class. 
*   **The Balance:** The legendary version retains the Primary Quirk of the base metal, but its Secondary Base Stat is upgraded to reflect its higher-tier status. It must still respect the Tier Ceiling Rule.

---
**Conclusion:** 
If a metal and weapon combination fails the **Base Stats & Combat Geometry** or **Legendary Upgrade** tests, the quirk must not be forced onto the weapon. The player must use the Infuser Table to put that metal's quirk onto a weapon with a safer geometry. *Everything has a place; not everything belongs to everything.*