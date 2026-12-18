# RevCraft: Ultimate – Weapon Assignment Criteria

> **Document Status:** Core Design Document (Finalized)
> **Scope:** Strictly RevCraft: Ultimate (Vanilla+ Perfected Sandbox).
> **Purpose:** To ensure that every weapon added to the pack feels intentional, balanced, and deeply integrated into the game's progression. No weapon should be assigned to a metal based on guesswork.

## 🕸️ The Core Progression Philosophy: Linear + Branched
RevCraft: Ultimate does not use a purely linear progression (where Tier 4 is always mathematically better than Tier 3). Nor is it purely branched (where a wooden stick can be as good as a diamond sword if you build it right). 

It uses a **Hybrid Progression**, modeled exactly after Mythic Metals:
*   **Linear (The Ladder):** Higher-tier metals (Adamantite, Metallurgium, Celestium) have higher raw stat ceilings. A Tier 4 weapon will always have a higher potential damage output than a Tier 2 weapon.
*   **Branched (The Web):** Metals within the *same tier* (e.g., Adamantite, Mythril, Orichalcum) are **lateral peers**. They share the same stat ceiling, but offer completely different quirks. The player chooses their path based on playstyle, not raw numbers.

To assign a weapon type to a specific metal, it must pass through a **Six-Criterion Filter**. If a metal fails even one of these criteria, the combination is excluded, and the player must use the **Infuser Table** to apply that metal's quirk to a safer weapon base.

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

### 6. The Custom/Fused Quirk Rule (The Design Layer)
*A metal can be assigned to a weapon class if its **custom or fused quirk** conforms to Criteria 1–5.*

Simply Swords provides the **class implicit** (Bleed, Plunder, Armor Sunder, etc.). RevCraft provides the **metal quirk**. Neither exists "pre-fused" — the two are combined into a **fused quirk** at the design layer, and that fusion is what gets evaluated.

*   **The Fusion Principle:** Every metal/weapon combination produces a fused quirk that is unique to that pairing. The question is never "does this metal's existing quirk already fit this weapon?" — it is "does the fusion of the metal's identity with the weapon's class identity produce a quirk that passes Criteria 1–5?"
*   **The Enhancement Principle (No Weakening):** A fused quirk must be **additive**, never subtractive. If a proposed fusion removes or gates the metal's innate quirk, or reduces the weapon class's baseline function below what the class implicit already provides, the fusion is **rejected**. Instead, introduce a custom fused quirk that **enhances** the weapon's existing abilities — preserving the class implicit and the metal's innate quirk in full, while adding new value that still passes Criteria 1–5. Weakening a weapon to fit a "thematic" fusion is a design-layer failure, not a feature.
*   **The Dilution Test:** A fusion fails if it blurs or duplicates an identity the metal already expresses on another weapon, or if it collapses two metals' fusions into the same mechanical space. A fusion that dilutes the metal's own roster or another metal's niche is rejected even if it is technically functional.
*   **Rejection is only valid if:**
    - The fused quirk fails **Criterion 1 (Thematic)**, **Criterion 2 (Philosophic)**, **Criterion 3 (Technical)**, or **Criterion 4 (Base Stats & Geometry)**.
    - The fused quirk **dilutes** the metal's existing identity on another weapon (e.g., "second fire-from-range fusion" or "second generic bleed").
    - The fused quirk **weakens** the weapon below its baseline (fails the Enhancement Principle).

**Example (Pass):** The **Midas Gold Halberd**. Golden Touch does not "exist" on a Halberd until it is fused with Bleed → **Gilded Bleed** (Bleed-marked kills drop extra gold). The fusion passes all five criteria.
**Example (Fail):** The **Palladium Halberd**. Fusing Heat/Combustion with Bleed from 4.5 blocks would duplicate the **Spear's** "fire from range" identity and dilute it. The fusion fails the Dilution Test.
**Example (Fail — Enhancement Principle):** Replacing a metal's Lifesteal on spin hits with a "stored healing" mechanic that only cashes out on the finisher. That gates the metal's baseline sustain behind a condition. The fusion weakens the weapon and is rejected; the corrected version keeps Lifesteal on every hit and **adds** the stored-healing bonus on top.

---
**Conclusion:** 
If a metal and weapon combination fails any of the **Six Criteria** — including the Custom/Fused Quirk Rule — the quirk must not be forced onto the weapon. The player must use the Infuser Table to put that metal's quirk onto a weapon with a safer geometry. *Everything has a place; not everything belongs to everything.*