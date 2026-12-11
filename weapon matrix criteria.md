# RevCraft: Ultimate - Weapon Assignment Criteria

> **Document Status:** Core Design Document
> **Scope:** Strictly RevCraft: Ultimate (Vanilla+ Perfected Sandbox).
> **Purpose:** To ensure that every weapon added to the pack feels intentional, balanced, and deeply integrated into the game's progression. No weapon should be assigned to a metal based on guesswork. 

To assign a weapon type to a specific metal, it must pass through a **Four-Criterion Filter**. If a metal fails even one of these criteria, it either gets a different weapon, or the combination is left to the Infuser Table.

---

### 1. Thematic Resonance (The "Vibe")
*Does the metal's lore, color palette, and real-world inspiration match the physical identity of the weapon?*

*   **Example (Pass):** Steel and the Spear. Steel represents disciplined, industrial military might. The Spear represents structured infantry formations and reach. They belong together.
*   **Example (Fail):** Steel and the Rapier. The Rapier is a finesse duelist's weapon for the nobility, not an industrial grunt. Steel feels too clunky for it.
*   **Example (Pass):** Prometheum and the Rapier. Prometheum is the "living" jungle metal. Using it to deliver a toxic, venomous thrust (Poison) fits the "nature's thorns" theme perfectly.

### 2. Philosophic Resonance (The Playstyle)
*What does the metal represent emotionally or tactically, and does it match the weapon's combat loop?*

*   **Example (Pass):** Osmium and the Spear. Osmium is the "Immovable Object" (Knockback Resistance). The Spear is about holding your ground and controlling space. Philosophically, they are the same: "You will not push me back."
*   **Example (Fail):** Carmot and the Spear. Carmot is about Lifesteal and sustain (getting in the thick of it to heal). The Spear is about keeping enemies far away. Philosophically, they contradict each other—if you are using the spear correctly, you don't need the lifesteal.
*   **Example (Pass):** Wemmbu / Banglum and the Mace. Banglum is explosive chaos. The Mace is a kinetic, high-impact slam. It represents pure, unadulterated aggression.

### 3. Technical Resonance (The Quirk)
*Do the metal's innate modded abilities actually synergize with the weapon's hitbox and mechanics?*

*   **Example (Pass):** Palladium and the Spear. Palladium applies Heat/Combustion (which bypasses Fire Resistance). A Spear lets you apply these stacks safely from 4.5 blocks away. The quirk is perfectly amplified by the weapon.
*   **Example (Fail):** Adamantite and the Spear. We initially thought about this, but Adamantite has the highest raw damage. Giving a high-damage, armor-shredding quirk to a weapon with 4.5 blocks of reach makes it mathematically unbeatable in PvP.
*   **Example (Pass):** Star Silver and the Mace. Star Silver negates fall damage. The Mace scales damage with fall distance. The quirk enables the weapon's core mechanic.

### 4. Base Stats Criterion (The Mathematics)
*Does the metal's raw damage and durability scale properly with the weapon's attack speed and reach?*

*   **The Golden Rule:** High base damage metals (Adamantite, Metallurgium) must get **slow weapons** (Maces, Battle Axes, Greathammers). Low/Mid base damage metals (Aquarium, Bronze, Prometheum) should get **fast weapons** (Rapiers, Katanas, Twinblades).
*   **The Reach Factor:** Reach (Spears) is the most powerful stat in Minecraft PvP. High-tier damage metals *cannot* have Spears, or players will one-shot from complete safety.
*   **The DPS Cap:** A Rapier has a 2.2 attack speed. If you give it a high-damage metal, its DPS will eclipse a Sword. The base damage of a Rapier must be artificially capped or adjusted in the code to maintain the "fast but weak" identity.
*   **Example (Pass):** Aquarium and the Rapier. Aquarium has lower base stats, but its underwater speed makes up for it. A high-speed weapon for a high-speed playstyle.
*   **Example (Fail):** Metallurgium and the Spear. The highest single-hit damage in the game combined with the longest reach in the game. This completely breaks the progression ladder.

---
**Conclusion:** 
If a metal and weapon combination fails the **Base Stats** or **Technical Resonance** tests, the quirk should not be forced onto the weapon. Instead, the player should be encouraged to use the **Infuser Table** to put that metal's quirk onto a weapon with a better base foundation.