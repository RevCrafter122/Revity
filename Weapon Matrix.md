# RevCraft: Ultimate – Metal & Weapon Matrix

> **Document Status:** Active Draft (Beta Phase)
> 
> **Scope:** RevCraft: Ultimate (Vanilla+ Perfected Sandbox) ONLY. 
> 
> **The Legendary Upgrade Rule:** If a base metal gets a weapon class, its legendary counterpart inherits that weapon class, retaining the Primary Quirk but upgrading the Secondary Base Stat to reflect its higher tier status.
> 
> **The Vanilla Metal Rule:** Vanilla metals (Gold, Diamond, Netherite) are fully integrated into the matrices. Their placements have passed the Six-Criterion Filter and have been carefully balanced to act as reliable, familiar stepping stones that do not overshadow the specialized Mythic Metals.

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
| **Tidesinger** (alloy) | **Tin** (ore) | **Unobtainium** (ore) | **Zinc** (ore) |

*Silver is the raw ore; **Silver Steel** is the alloy forged from Iron + Silver, and is the metal used for gear. Silver Steel has the same base stats as Bronze and Gold, but deals -20% damage to players and 3x damage to undead mobs, can legally hold mutually-exclusive enchantments (e.g. Sharpness V + Smite V), and reduces undead-applied effects.*

---

## 2. Weapons

> **Current Phase:** Planned for Beta.
> **Beta Rule:** Every metal gets a **Vanilla Sword** as a baseline. Additional weapons are assigned per class using the Six-Criterion Filter.

### 2.1 The Universal Baseline: Vanilla Swords
Every single metal, alloy, and rare drop in the game is guaranteed a **Vanilla Sword**. This is the "glue" of the combat system. Players will constantly hot-swap between their Sword and their specialized weapon. Swords provide the reliable, sweeping-edge AoE damage that anchors a player's loadout.

### 2.2 The Mace Matrix (Locked)
*The Mace is the only RevCraft weapon built on **fall-distance kinetic damage**. It has a 0.6 attack speed (the slowest class), a 6 HP normal attack, and a **smash attack** that triggers after falling **1.5 blocks or more** (regardless of attack cooldown). Smash damage adds **+4 HP per block for the first 3 blocks**, **+2 HP per block for the next 5**, then **+1 HP per block** after that; smash attacks are usually critical hits (×1.5) and knock back every entity within **2.5 blocks** (the attacker is not knocked back). Class-exclusive enchantments: **Density** (+0.5 HP per level per block fallen), **Breach** (reduces armor effectiveness), **Wind Burst** (launches the attacker upward on a successful smash, up to level III). Every entry below fuses the metal's identity with the smash formula, the fall trigger, the AoE knockback, or the smash-chaining loop while preserving the class implicit and the metal's innate quirk.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Bronze** | Early | (None — learner class) | +Attack Speed | **The Fast Brawler.** A fast, spammy mace for early-game grinding. Learner exception; no fusion required. |
| **Banglum** | Mid | **Explosive Momentum** — the smash attack's explosion scales with fall distance: radius and damage increase with blocks fallen (capped at 10 blocks). | +Knockback | **The Explosive.** A kinetic explosion. Baseline explosion preserved; fall-distance scaling added on top. |
| **Legendary Banglum** | Late | **Enhanced Explosive Momentum** — inherits Explosive Momentum via the Legendary Upgrade Rule; larger base radius, higher damage, and a higher scaling cap. | +Explosion Yield | **The Nuke.** The upgraded kinetic explosion. |
| **Osmium** | Mid | **Seismic Anchor** — smash attack's AoE knockback radius is increased (2.5 → 4 blocks), enemies hit are Slowed, and the wielder is immune to knockback while falling. | +Armor Toughness | **The Immovable.** Baseline smash and 2.5-block knockback preserved; radius, Slowness, and fall-time knockback immunity added. |
| **Star Silver** | Late | **Skybound Smash** — a successful smash refreshes fall-damage negation for 5s and grants +1 Jump Boost for 5s; the next airborne smash counts an extra +1 block fallen. | +Jump Height | **The Wind Mace.** Momentum-based. Baseline fall-damage negation preserved; chained-smash bonus added on top. |
| **Metallurgium** | Endgame | **Titan's Fall** — the smash attack's fall-distance damage bonus is increased by 25% (after the normal +4/+2/+1 formula), and smash knockback is doubled. | +Durability | **The Colossal.** The highest single-hit damage in the mod. Baseline raw damage and smash formula preserved; fall-distance bonus and knockback added. |

**⚠️ Implementation Footnotes (Do Not Dilute):**
- **Class traits that are NOT metal quirks:** the 6 HP normal attack, the 1.5-block smash trigger, the +4/+2/+1 per-block formula, the ×1.5 crit multiplier, the 2.5-block AoE knockback, and the 500 durability are the **class implicit**. No metal should be credited for these.
- **Density, Breach, and Wind Burst** are class-exclusive enchantments — they are not metal quirks. Banglum's and Legendary Banglum's explosions are the metal quirk; they stack with Density/Breach.
- **Banglum** — the explosion is the metal quirk; the fall-distance scaling is the **kinetic fusion**. The Mace's baseline smash formula is unchanged.
- **Osmium** — the Mace expresses Knockback Resistance as an **enlarged, slowing shockwave** and fall-time immunity; the Spear expresses it as **Bracing Charge**. Different delivery.
- **Star Silver** — the Mace expresses aerial mobility as **chained aerial smashes**; the Spear expresses it as a dive-bomb; the Twinblade as an airborne spin. Different payoff.
- **Metallurgium** — the Mace expresses raw power as **increased fall-distance damage and doubled knockback**; the Scythe expresses it as execute; the Great Hammer as Colossal Sunder. Different delivery.
- **Enhancement Principle note:** Every fusion above is **additive**. Baseline smash formula, baseline crit multiplier, baseline AoE knockback, baseline metal quirks, and baseline stats are preserved in full. No entry was weakened to fit a thematic fusion.

**🛑 Rejected (Dilution or Six-Criteria Failure):**
- **Adamantite** — Armor Shred is already expressed on the Spear, Scythe, Battle Axe, Glaive, and Twinblade. A Mace version would duplicate the shred identity rather than fuse with the smash formula.
- **Palladium** — Heat/Combustion is already expressed on the Spear, Katana, Battle Axe, and Scythe. A Mace version would duplicate fire-from-range.
- **Carmot** — Lifesteal is already expressed on the Katana, Scythe, Halberd, Twinblade, and Gauntlets. A Mace version would duplicate sustain.
- **Steel, Light Steel, Osmium, Kyber, Orichalcum, Durasteel** — their Bleed or shield fusions are already on the Glaive, Twinblade, and Halberd. A Mace version would duplicate those fusions.
- **Prometheum, Runite, Netherite, Hallowed, Aquarium / Tidesinger, Celestium** — their Poison, Freezing, Withering, Absorption, Aquatic, and Spatial fusions are already expressed on other weapons. A Mace version would be a second expression of the same niche.
- **Silver Steel** — Undead Bane is already expressed on the Spear, Scythe, Cutlass, Twinblade, and Halberd. A Mace version would duplicate the undead-hunter identity.
- **Mythril, Gold, Diamond** — high enchantability or reliability is already expressed across multiple weapon classes; a Mace version would be a stat-stick without a smash-specific fusion.
- **Enhancement Principle note:** Any fusion that removes or gates a metal's innate quirk, or reduces the class's baseline function below the class implicit, is rejected regardless of thematic fit. The correct response is to design an **additive** fusion — class implicit intact, metal quirk intact, new value layered on top.


### 2.3 The Spear Matrix (Locked)
*The Spear is the **Backported Spears** class (vanilla 1.21.11 spear mechanics). It has a **jab attack** (2–4.5 block reach with a 2-block minimum dead zone, hits everything in a line, pierces multiple entities, no crits, no sprint knockback, hard cooldown), a **charge attack** (hold right-click; damage = tier multiplier × closing speed in blocks/s, 4.6 b/s minimum; three stages Engaged → Tired → Disengaged; can start while the jab is on cooldown; works mounted, with elytra, and in the offhand), and a base **shield-disable** (3.5s on jab). It is the only class with the **Lunge** enchantment. Every entry below fuses the metal's identity with the jab, the charge, or the shield-disable while preserving the class implicit and the metal's innate quirk.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Bronze** | Early | (None — learner class) | +Attack Speed | **The Grunt.** Light and easily forged. The ultimate early-game poke weapon. Learner exception; no fusion required. |
| **Silver Steel** | Early | **Cleansing Thrust** — a jab that hits undead cleanses one undead-applied debuff per undead struck, up to 2 per jab (2s cooldown). | +Attack Speed | **The Purifying Pike.** Reach + illegal enchants make safe undead poking; the line-piercing jab cleanses multiple undead in one thrust. |
| **Steel** | Mid | **Extended Shield-Sunder** — the base 3.5s jab shield-disable is extended to 6s, and the charge attack also disables shields. | +Durability | **The Phalanx.** Industrial and tough. Baseline jab shield-disable preserved and extended; charge now also shield-sunders. |
| **Light Steel** | Mid | **Lance Charge** — an Earth & Water dash immediately before a charge attack counts as double closing speed for the charge damage calculation and advances one charge stage. | +Charge Damage | **The Lancer.** Built for momentum. The dash feeds the Spear's speed-scaled charge. Baseline charge preserved; dash synergy added. |
| **Osmium** | Mid | **Bracing Charge** — while holding the charge attack, the wielder is immune to knockback and cannot be dismounted; taking knockback while charging grants +1 charge stage (once per 4s). | +Armor Toughness | **The Anchor.** Heavy and dense. Baseline Knockback Resistance preserved; the charge becomes uninterruptible. |
| **Banglum** | Mid | **Sticky Jab** — every entity hit by the line-piercing jab receives a sticky bomb (one per entity, detonates after 2s, AoE). | +Explosion Knockback | **The Sticky Harpoon.** Explosive recoil pushes you back, helping maintain distance. Baseline jab preserved; line-piercing delivery added. |
| **Legendary Banglum** | Late | **Enhanced Sticky Jab** — inherits Sticky Jab via the Legendary Upgrade Rule; larger radius and higher damage. | +Explosion Radius | **The Volatile Harpoon.** The upgraded explosive spear. |
| **Mythril** | Late | **Enchanted Reach** — each enchantment on the spear reduces the minimum attack charge by 5% (capped at 25%), reduces the 2-block minimum attack reach dead zone by 0.1 blocks (capped at 0.5 blocks), and halves Lunge's durability cost. | +Attack Speed | **The Enchanter.** Incredibly light and sharp. Baseline High Enchantability preserved; enchantments now feed the Spear's charge, dead zone, and Lunge. |
| **Adamantite** | Late | **Shredding Jab** — every entity hit by the line-piercing jab gets Armor Shred. | +Armor Penetration | **The Shredder.** Brutal jabs partially ignore armor points. Baseline Armor Shred preserved; the line-piercing jab shreds everything in the line. |
| **Palladium** | Late | **Heat / Combustion** — applies on both jab and charge; the charge applies Heat to every entity hit. | +Reach (4.7 blocks) | **The Ignition Lance.** A longer, hotter lance to safely apply fire stacks. Baseline Heat/Combustion preserved; extended reach and charge delivery. |
| **Runite** | Late | **Freezing Jab** — every entity hit by the line-piercing jab is Frozen. | +Attack Speed | **The Frost Lance.** Crystalline and fast. Baseline Freezing preserved; the line-piercing jab freezes everything in the line. |
| **Star Silver** | Endgame | **Aerial Dive-Bomb** — the charge attack works while gliding with an elytra and gains +25% charge multiplier while airborne; landing after an airborne charge refreshes fall-damage negation for 3s. | +Charge Range | **The Wyvern's Sting.** Aerodynamic. Baseline aerial agility preserved; the charge attack becomes an airborne dive. |
| **Hallowed** | Endgame | **Aegis Charge** — each entity hit by a charge attack grants 1 absorption heart (capped at 4) for 4s. | +Durability | **The Aegis.** The ultimate defensive pike. Baseline +5 Max Hearts preserved; the charge now grants temporary absorption per hit. |

**⚠️ Implementation Footnotes (Do Not Dilute):**
- **Class traits that are NOT metal quirks:** shield disabling (3.5s base) and the 2–4.5 block reach / 2-block dead zone are the class implicit. Steel extends the shield-disable; Mythril reduces the dead zone. No other metal should be credited for these.
- **Spears cannot crit** (no critical hits, no sprint-knockback) — **Crit Chance secondary stats are invalid on this class** and must not appear on any Spear entry.
- **Metal Dictates Speed:** the Spear's attack speed varies by tier (Iron 1.05, Diamond 0.95, Netherite 0.87), consistent with Criterion 4. "+Attack Speed" entries are relative to the metal's own tier speed.
- **Lunge** is the Spear-exclusive enchantment; it launches on a jab at ~9.2/18.3/27.5 b/s at I/II/III, costs durability and hunger, and does not trigger while riding, gliding, or in water. Mythril is the only Spear that interacts with it (halved durability cost).
- **Osmium** — the Mace expresses Knockback Resistance as melee immovability; the Spear expresses it as an **uninterruptible charge**. Different delivery.
- **Mythril** — the Katana expresses enchantability as durability-free crits; the Rapier as durability repair on armor-ignore; the Spear as **charge-speed, dead-zone, and Lunge efficiency**. Different payoff.
- **Hallowed** — the Spear expresses +5 Max Hearts as a defensive pike; the Halberd expresses it as Aegis Bleed. The Spear version adds **absorption on charge hits**. Different trigger.
- **Steel, Light Steel, Banglum, Legendary Banglum, Adamantite, Palladium, Runite, Star Silver** — their current entries already fuse the metal quirk with the Spear's jab, line-piercing, or charge. No additional quirk needed.
- **Enhancement Principle note:** Every fusion above is **additive**. Baseline jab, baseline charge, baseline shield-disable, baseline metal quirks, and baseline stats are preserved in full. No entry was weakened to fit a thematic fusion.

**🛑 Rejected (Dilution or Six-Criteria Failure):**
- **Carmot** — Lifesteal is already expressed on the Katana, Scythe, Halberd, Twinblade, and Gauntlets. A Spear version would be a sixth expression of the sustain niche with no unique interaction beyond generic per-hit healing.
- **Aquarium / Tidesinger** — aquatic metals; the Spear is a land-based reach weapon, and Tidesinger already has the Trident as the aquatic polearm. Thematic mismatch.
- **Star Platinum, Celestium** — aerial mobility metals; Star Silver already owns the airborne-charge niche on the Spear, and Celestium is already the Rapier's spatial duelist. Dilution.
- **Metallurgium** — highest single-hit damage is already the Mace and Scythe identity; a 4.5-reach Spear with the highest raw damage would break the Reach Penalty.
- **Netherite** — Withering Bleed is on the Halberd, Immovable Sunder on the Great Hammer, Siegebreaker on the Battle Axe, Executioner on the Scythe; an uninterruptible charge is Osmium's Bracing Charge. Dilution.
- **Kyber, Orichalcum, Durasteel** — their Bleed fusions are on the Glaive; Orichalcum's toughness scaling is on the Great Hammer; Durasteel's immovability is on the Battle Axe. Dilution.
- **Prometheum** — Poison is on the Rapier; Verdant Bleed is on the Halberd. Dilution.
- **Midas Gold** — Golden Cleave is on the Battle Axe; Gilded Bleed is on the Halberd; Gilded Plunder is on the Cutlass. Dilution.
- **Gold, Diamond** — their reliability/enchantment fusions are already expressed across Rapier, Katana, Cutlass, Great Hammer, Scythe, Battle Axe, and Twinblade. A Spear version would be a generic stat-stick.
- **Silver Steel** is already present (Cleansing Thrust); **Hallowed** is already present (Aegis Charge).
- **Enhancement Principle note:** Any fusion that removes or gates a metal's innate quirk, or reduces the class's baseline function below the class implicit, is rejected regardless of thematic fit. The correct response is to design an **additive** fusion — class implicit intact, metal quirk intact, new value layered on top.


### 2.4 The Rapier Matrix (Locked)
*The Rapier is a fast, precision armor-piercer. It has a 2.2 attack speed, is one-handed, and carries an implicit **15–35% chance to ignore armor**. Its per-hit damage is the lowest of the weapon classes, so the armor-ignore roll is the entire payoff. Every entry below fuses the metal's identity with the armor-ignore implicit while preserving the class implicit and the metal's innate quirk.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Aquarium** | Early/Mid | **Tidewrought Precision** — while submerged or in rain, the armor-ignore chance is increased by +15%. Armor-ignoring thrusts while submerged apply Brief Glowing. | +Attack Speed | **The Tide-Piercer.** Light and fast. A blur in the water. Baseline armor-ignore preserved; water bonus layered on top. |
| **Tidesinger** | Late | **Tidewrought Precision (Upgraded)** — inherits the Aquarium fusion via the Legendary Upgrade Rule; the water armor-ignore bonus is increased to +20% and the Glowing duration is extended. | +Attack Reach (3.5 blocks) | **The Abyssal Tide-Piercer.** Legendary upgrade. Poke from outside the enemy's hitbox while swimming circles. |
| **Gold** | Mid | **Enchanted Precision** — each enchantment on the Rapier adds +2% to the armor-ignore chance (capped at +10%). Normal thrusts proc enchantments as usual. | +Attack Speed | **The Enchanter's Duelist.** Gleaming gold, ultra-fast. Procs enchantments at an absurd rate. Baseline armor-ignore preserved; enchantments feed the armor-ignore roll. |
| **Prometheum** | Mid | **Venomous Thrust (Poison)** — the 2.2 attack speed rapidly reapplies Poison; armor-ignoring thrusts let the poison bypass armor. | +Armor Penetration | **The Toxic Duelist.** Thorny thrusts slip through cracks. Baseline Poison preserved; speed amplifies reapplication. |
| **Mythril** | Late | **Durable Precision** — each successful armor-ignoring thrust repairs 1 durability to the Rapier. Non-ignoring thrusts consume durability as normal. | +Durability | **The Enchanter's Needle.** Absurdly high durability pool. The ultimate "set and forget" weapon. Baseline durability preserved; armor-ignore procs self-repair the blade. |
| **Runite** | Late | **Cryogenic Stab (Freezing)** — the 2.2 attack speed stacks Freezing faster than any other weapon; armor-ignoring thrusts let the freeze bypass armor. | +Attack Reach | **The Frost Needle.** Keep them frozen at the very edge of your hitbox. Baseline Freezing preserved; speed amplifies stacking. |
| **Star Silver** | Endgame | **Aerial Piercer** — while airborne, the armor-ignore chance is increased by +15%. Armor-ignoring thrusts while airborne refresh fall-damage negation for 2s. | +Movement Speed | **The Acrobat.** Dart in, land rapid thrusts, and dash out. Baseline armor-ignore preserved; airborne bonus layered on top. |
| **Celestium** | Endgame | **Spatial Piercer** — after using a firework rocket or while Elytra-flying, the next thrust's armor-ignore roll is guaranteed. Armor-ignore chance also scales with movement speed (+1% per 1% above base, capped at +20%). | +Movement Speed | **The Voidpiercer.** A Tier 4 spatial duelist blade. Out-positions everyone without violating the Reach Penalty. Baseline armor-ignore preserved; speed and firework synergy layered on top. |

**⚠️ Implementation Footnotes (Do Not Dilute):**
- **Aquarium vs. Aquarium Cutlass / Twinblade:** The Cutlass's *Tidewrought Plunder* boosts **Plunder on aquatic mobs**; the Twinblade's *Aerial Vortex* is airborne spin control. The Rapier's *Tidewrought Precision* boosts the **armor-ignore roll while submerged** — a distinct water-specific payoff.
- **Gold vs. Gold Katana / Cutlass:** The Katana's *Enchanted Edge* amplifies **enchantment effects on crits**; the Cutlass's *Gilded Plunder* upgrades the **loot table at full health**. The Rapier's *Enchanted Precision* feeds **enchantments into the armor-ignore roll** — a distinct enchantment payoff.
- **Mythril vs. Mythril Katana / Spear:** The Katana's *Durable Crit* makes **crits durability-free**; the Spear is **enchantment-proc based**. The Rapier's *Durable Precision* repairs **1 durability per armor-ignore proc** — a distinct durability payoff.
- **Star Silver vs. Star Silver Katana / Spear / Twinblade:** The Katana's *Aerial Crit* boosts **airborne crits**; the Spear is a dive-bomb; the Twinblade is an airborne spin. The Rapier's *Aerial Piercer* boosts the **armor-ignore roll while airborne** — a distinct aerial payoff.
- **Celestium:** Celestium currently appears only in the Rapier matrix, so the *Spatial Piercer* fusion has no dilution within the weapon roster. It is the movement-speed-scaled armor-ignore weapon.
- **Prometheum and Runite:** Their current entries already fuse the metal quirk with the Rapier's 2.2 attack speed and armor-ignore implicit. No additional quirk is needed.
- **Enhancement Principle note:** Every fusion above is **additive**. Baseline armor-ignore, baseline metal quirks, and baseline stats are preserved in full. No entry was weakened to fit a thematic fusion.

**🛑 Rejected (Dilution or Six-Criteria Failure):**
- **Adamantite** — Armor Shred is already expressed on the Spear, Scythe, Battle Axe, Glaive, and Twinblade. A Rapier version would duplicate the shred identity rather than fuse with the armor-ignore roll. It also risks the DPS Cap at 2.2 attack speed.
- **Metallurgium** — Highest single-hit damage is already the Mace and Scythe identity; a 2.2-speed Rapier with the highest raw damage would break the DPS Cap.
- **Banglum / Legendary Banglum** — Explosion is already the Mace, Spear, Battle Axe, Scythe, and Halberd identity. A Rapier version would dilute the armor-ignore focus.
- **Steel, Light Steel, Osmium, Kyber, Orichalcum, Durasteel** — their Bleed or shield fusions are already on the Glaive, Twinblade, and Halberd. A Rapier version would duplicate those fusions.
- **Prometheum (Poison), Runite (Freezing)** — already present and valid.
- **Netherite, Hallowed, Tidesinger (Aquatic)** — their Withering, Absorption, and Aquatic fusions are already expressed on other weapons. A Rapier version would be a second expression of the same niche.
- **Silver Steel** — Undead Bane is already expressed on the Spear, Scythe, Cutlass, Twinblade, and Halberd. A Rapier version would duplicate the undead-hunter identity.
- **Enhancement Principle note:** Any fusion that removes or gates a metal's innate quirk, or reduces the class's baseline function below the class implicit, is rejected regardless of thematic fit. The correct response is to design an **additive** fusion — class implicit intact, metal quirk intact, new value layered on top.

### 2.5 The Katana Matrix (Locked)
*The Katana is a fast, precision crit weapon. It has a 2.0 attack speed, a 3.1-block reach, is two-handed, and carries an implicit **5–15% chance to deal double damage**. It is not a sweeping crowd weapon and not a duelist needle — it is the single-target double-damage blender. Every entry below fuses the metal's identity with the double-damage implicit while preserving the class implicit and the metal's innate quirk.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Gold** | Early/Mid | **Enchanted Edge** — when the double-damage crit triggers, enchantment effects on the blade are amplified for that hit (e.g., Fire Aspect burns longer, infused Lifesteal heals more). Normal hits proc enchantments as usual. | +Attack Speed | **The Noble Edge.** A gleaming, fast blade. Relies on max-level enchants and double-damage crits. Baseline enchantability and double damage preserved; crits now amplify enchantments. |
| **Carmot** | Mid | **Sanguine Crit** — when the double-damage crit triggers, Lifesteal heals for **double**. Normal hits still proc Lifesteal at the normal amount. **+ Baked-in Looting 2** (innate, no enchant slot). | +Attack Speed | **The Blood Samurai.** Self-sustaining blender. Baseline Lifesteal and Looting 2 preserved; crits now double the heal. Nothing gated, only added. |
| **Palladium** | Late | **Heat / Combustion** — the 2.0 attack speed builds Heat stacks faster than slower weapons; double-damage crits apply an extra Heat stack. | +Armor Penetration | **The Firestorm Edge.** Applies Heat stacks instantly. Slices through armor with a superheated blade. Baseline Heat/Combustion preserved; speed and crits accelerate Combustion. |
| **Mythril** | Late | **Durable Crit** — double-damage crits do not consume durability; crits have a 20% chance to refund 1 durability. Normal hits consume durability as usual. | +Durability | **The Enchanter's Blade.** Elegant, sharp, and lasts forever. Baseline durability and double damage preserved; crits now preserve durability. |
| **Star Platinum** | Endgame | **Stellar Swiftness** — +attack speed; combined with Crit Chance and the double-damage implicit, the Katana rolls for double damage more often per second than any other weapon. | +Crit Chance | **The Stellar Swiftblade.** Attacks at the absolute maximum tick-rate of the server. Baseline speed and crit chance preserved; the double-damage roll frequency is the fusion. |
| **Star Silver** | Endgame | **Aerial Crit** — double-damage crits while airborne deal +25% bonus damage and apply brief Slowness. Landing after an airborne crit refreshes fall-damage negation for 2s. Grounded crits work as normal. | +Movement Speed | **The Aerial Reaper.** Dive from the sky and run circles around them. Baseline aerial agility and double damage preserved; airborne crits now hit harder and slow. |

**⚠️ Implementation Footnotes (Do Not Dilute):**
- **Carmot — Baked-in Looting 2 (Do Not Forget):** Every Carmot weapon carries the innate **Looting 2** property in addition to its listed Primary Quirk. It is applied like Gold's baked-in Fire Protection II: a passive property, not an enchantment, does not occupy an enchantment slot, and displays as `Looting: +2` on the tooltip. It stacks with a separately-enchanted Looting if the player chooses to add one.
- **Gold** — The Rapier and Cutlass express Gold's enchantability as fast enchant procs and a full-health loot table. The Katana expresses it as **crit-amplified enchantments** — a distinct payoff.
- **Carmot** — The Scythe heals instantly on a wide sweep; the Halberd heals on Bleed ticks; the Twinblade cashes out Blood Debt on a spin; the Gauntlets heal on rapid direct hits. The Katana expresses it as **double heal on crits** — a distinct payoff.
- **Mythril** — The Spear and Rapier express durability/enchantability as enchantment procs or a forever weapon. The Katana expresses it as **durability-free crits** — a distinct payoff.
- **Star Silver** — The Spear is a dive-bomb; the Mace is a high-altitude slam; the Rapier/Katana are dash-in/dash-out; the Twinblade is an airborne spin. The Katana expresses it as **airborne crits that hit harder and slow** — a distinct payoff.
- **Palladium and Star Platinum** — Their current entries already fuse the metal quirk with the Katana's 2.0 speed and double-damage roll (faster Heat stacks, more crit rolls per second). No additional quirk needed.
- **Enhancement Principle note:** Every fusion above is **additive**. Baseline double damage, baseline metal quirks, and baseline stats are preserved in full. No entry was weakened to fit a thematic fusion.

**🛑 Rejected (Dilution or Six-Criteria Failure):**
- **Adamantite** — Armor Shred is already expressed on the Spear, Scythe, Battle Axe, Glaive, and Twinblade. A Katana version would duplicate the shred identity rather than fuse with the double-damage roll. It also risks the DPS Cap at 2.0 attack speed.
- **Metallurgium** — Highest single-hit damage is already the Mace and Scythe identity; a 2.0-speed Katana with the highest raw damage would break the DPS Cap.
- **Banglum / Legendary Banglum** — Explosion is already the Mace, Spear, Battle Axe, Scythe, and Halberd identity. A Katana version would dilute the double-damage focus.
- **Steel, Light Steel, Osmium, Kyber, Orichalcum, Durasteel** — their Bleed or shield fusions are already on the Glaive, Twinblade, and Halberd. A Katana version would duplicate those fusions.
- **Prometheum, Runite, Netherite, Hallowed, Aquarium / Tidesinger, Celestium** — their Poison, Freezing, Withering, Absorption, Aquatic, and Spatial fusions are already expressed on other weapons. A Katana version would be a second expression of the same niche.
- **Silver Steel** — Undead Bane is already expressed on the Spear, Scythe, Cutlass, Twinblade, and Halberd. A Katana version would duplicate the undead-hunter identity.
- **Enhancement Principle note:** Any fusion that removes or gates a metal's innate quirk, or reduces the class's baseline function below the class implicit, is rejected regardless of thematic fit. The correct response is to design an **additive** fusion — class implicit intact, metal quirk intact, new value layered on top.


### 2.6 The Battle Axe Matrix (Locked)
*The Battle Axe is the Earth & Water dash-and-cleav class. Its implicit is a **3–4 block forward dash that slices any enemies in its path**. It is a gap-close + line-cleave weapon — every entry below fuses the metal's identity with the dash and the cleave while preserving the class implicit and the metal's innate quirk.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Steel** | Mid | **Shield-Disabling Sweep** — the dash-cleave disables shields on every enemy hit. | +Armor Penetration | **The Vanguard.** Industrial and heavy. The perfect frontline weapon. Baseline dash-cleave preserved; shield-disabling added on the sweep. |
| **Midas Gold** | Mid | **Golden Touch (Drops Gold)** — kills with the dash-cleave drop gold. | +Armor Penetration | **The Golden Cleave.** King Midas's greed. Dash in, cleave the crowd, and print money. Baseline Golden Touch preserved; the dash-cleave is the delivery. |
| **Diamond** | Mid | **Reliable Dash** — the dash cannot be interrupted, the cleave cannot miss (guaranteed to hit at least one target in the dash path), and a successful cleave reduces the dash cooldown by 20%. | +Durability | **The Soldier's Axe.** No flashy quirks, just reliable, heavy damage. Baseline dash-cleave preserved; guaranteed hit and cooldown refund added on top. |
| **Durasteel** | Late | **Immovable Charge** — during the dash, the wielder is immune to knockback. Each enemy hit during the dash grants +1 Armor Toughness (stacking, up to +4) for 4s. At the end of the dash, a short-range shockwave knocks enemies back 1–2 blocks. | +Knockback Resistance | **The Juggernaut.** Dash into the room, cleave the squad, and don't get pushed out. Baseline dash-cleave preserved; knockback immunity, toughness stacking, and an end-of-dash shockwave added. |
| **Palladium** | Late | **Heat / Combustion** — the dash-cleave applies Heat stacks to every enemy hit; Combustion triggers on targets reaching the Heat threshold. | +Attack Speed | **The Firestorm.** A wide sweeping dash that applies fire stacks to everyone hit. Baseline Heat/Combustion preserved; the dash-cleave is the area delivery. |
| **Adamantite** | Late | **Armor Shred** — the dash-cleave applies Armor Shred to every enemy hit. | +Durability | **The Armor Shredder.** Shred the durability of everyone in a squad at once. Baseline Armor Shred preserved; the cleave is the area delivery. |
| **Banglum** | Late | **Explosive Cleave** — the dash-cleave triggers an explosion on impact, dealing AoE damage and knockback. | +Knockback | **The Shockwave.** Dash in and trigger a massive explosion on the cleave. Baseline explosion preserved; the cleave is the delivery. |
| **Legendary Banglum** | Endgame | **Enhanced Explosive Cleave** — inherits Explosive Cleave via the Legendary Upgrade Rule; larger explosion radius and higher damage. | +Explosion Yield | **The Cataclysm.** The upgraded explosive axe. |
| **Netherite** | Late | **Immovable Cleave** — the cleave cannot be interrupted (the swing continues through incoming damage). While swinging, the wielder gains +50% Knockback Resistance. If the cleave hits 3+ enemies, the wielder gains Absorption hearts (1 per enemy hit, capped at 4) for 4s. | +Armor Toughness | **The Siegebreaker.** The dash-and-cleave combined with Netherite's immovability. Baseline cleave preserved; swing-through-damage, mid-swing knockback resistance, and multi-hit absorption added. |

**⚠️ Implementation Footnotes (Do Not Dilute):**
- **Diamond vs. Diamond Great Hammer / Cutlass / Scythe:** Diamond's reliability is expressed differently per class — *Reliable Sunder* (Hammer), *Reliable Plunder* (Cutlass), *guaranteed execute* (Scythe), and *Reliable Dash* (Battle Axe). The Battle Axe version makes the **dash and cleave** reliable, not the Sunder or the Plunder.
- **Durasteel vs. Durasteel Glaive:** The Glaive's *Immovable Bleed* scales Bleed ticks while standing still. The Battle Axe's *Immovable Charge* is a **dash-specific** knockback immunity + toughness stack + shockwave. Different delivery of Durasteel's immovability.
- **Netherite vs. Netherite Great Hammer / Halberd / Scythe:** The Great Hammer is *Immovable Sunder* (swing-through-damage Sunder); the Halberd is *Withering Bleed*; the Scythe is *Executioner* (unstoppable sweeps). The Battle Axe is *Immovable Cleave* — the **dash-cleave** specifically becomes uninterruptible and grants absorption on multi-hit.
- **Palladium / Adamantite / Banglum / Steel / Midas Gold:** These are already valid fusions — the metal quirk is applied via the **dash-cleave** rather than a direct hit or a sweep. No changes needed.
- **Enhancement Principle note:** Every fusion above is **additive**. Baseline dash-cleave, baseline metal quirks, and baseline stats are preserved in full. No entry was weakened to fit a thematic fusion.

**🛑 Rejected (Dilution or Six-Criteria Failure):**
- **Osmium** — Knockback Resistance is already the Mace's identity; the Battle Axe's *Immovable Charge* (Durasteel) and *Immovable Cleave* (Netherite) already cover the immovability niche.
- **Light Steel** — dash synergy is already on the Spear and Glaive. The Battle Axe already *has* a dash as its class implicit; adding a "dash synergy" fusion would be redundant with the class itself.
- **Kyber** — Void-Touched Bleed is on the Glaive. A Battle Axe version would duplicate the dimension-scaled Bleed identity.
- **Orichalcum** — Toughness-Fueled Bleed is on the Glaive; Toughness-Scaled Sunder is on the Great Hammer. A Battle Axe version would duplicate the toughness-scaling niche.
- **Carmot** — Lifesteal is on the Katana, Scythe, Halberd, Twinblade, and Gauntlets. A Battle Axe version would duplicate sustain.
- **Prometheum** — Poison is on the Rapier; Verdant Bleed is on the Halberd. A Battle Axe version would duplicate the double-DoT identity.
- **Runite** — Freezing is on the Spear and Rapier; Frostbite Bleed is on the Halberd. A Battle Axe version would duplicate control.
- **Silver Steel** — Undead Bane is on the Spear, Scythe, Cutlass, Twinblade, and Halberd. A Battle Axe version would duplicate the undead-hunter identity.
- **Hallowed** — +5 Max Hearts is on the Spear and Halberd. A Battle Axe version would duplicate the absorption/health-tank identity.
- **Aquarium / Tidesinger** — aquatic metals; the Battle Axe is a grounded dash-cleave weapon. Thematic mismatch.
- **Star Silver, Star Platinum, Celestium** — aerial mobility metals; the Battle Axe is grounded. Thematic contradiction.
- **Mythril, Gold** — high enchantability is on the Spear, Rapier, and Katana. A Battle Axe version would be a stat-stick without a dash-cleave fusion.
- **Enhancement Principle note:** Any fusion that removes or gates a metal's innate quirk, or reduces the class's baseline function below the class implicit, is rejected regardless of thematic fit. The correct response is to design an **additive** fusion — class implicit intact, metal quirk intact, new value layered on top.

### 2.7 The Scythe Matrix (Locked)
*The Scythe is the ultimate crowd-control weapon. It has a wide sweeping arc and an "Execute" implicit.*

| Metal                 | Tier    | Primary Quirk                                                                                           | Secondary Base Stat | Thematic / Technical Role                                                                                                                |
| :-------------------- | :------ | :------------------------------------------------------------------------------------------------------ | :------------------ | :--------------------------------------------------------------------------------------------------------------------------------------- |
| **Silver Steel**      | Early   | Grave Reaper (against undead, execute threshold raised from 10% to 15–20%; Smite V + Sharpness V legal) | +Durability         | **The Undead Reaper.** Horde-clearer; purifies the dead with execute and illegal enchants.                                               |
| **Diamond**           | Mid     | Balanced Stats                                                                                          | +Durability         | **The Reliable Reaper.** Solid damage to push enemies into the execute threshold.                                                        |
| **Carmot**            | Mid     | Lifesteal + **Baked-in Looting 2** (innate, no enchant slot)                                            | +Attack Speed       | **The Blood Harvest.** Hit 4 enemies with one sweep, proc Lifesteal 4 times. Baked-in Looting 2 applies to every executed or killed mob. |
| **Adamantite**        | Late    | Armor Shred                                                                                             | +Durability         | **The Entropy Sweeper.** Spin once and bankrupt a faction's gear supply.                                                                 |
| **Palladium**         | Late    | Heat / Combustion                                                                                       | +Sweep Range        | **The Firestorm.** Swing once, apply max Heat stacks to five players.                                                                    |
| **Banglum**           | Late    | Explosive Impact                                                                                        | +Knockback          | **The Shockwave.** Spin into a group and scatter their formation.                                                                        |
| **Legendary Banglum** | Endgame | Enhanced Explosive Impact                                                                               | +Explosion Radius   | **The Extinction Event.** The upgraded explosive scythe.                                                                                 |
| **Metallurgium**      | Endgame | Highest Single-Hit Dmg                                                                                  | +Armor Penetration  | **The Warlord's Reaper.** Slow, devastating. Cleaves armor and executes.                                                                 |
| **Netherite**         | Late    | Knockback Resistance                                                                                    | +Armor Toughness    | **The Executioner.** Heavy, unstoppable sweeps that refuse to be interrupted.                                                            |

### 2.8 The Great Hammer Matrix (Locked)
*The Great Hammer is a two-handed, methodical siege weapon. It has a 0.8 attack speed (the slowest in the game) and a 4.0-block reach. Its implicit quirk is **Armor Sunder** (reducing the enemy's armor points, not durability). It is the slow, committed, devastating class — every entry below fuses the metal's identity with the Sunder mechanic while preserving the class implicit and the metal's innate quirk.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Diamond** | Mid | **Reliable Sunder** — Sunder stacks never decay while the wielder holds the Hammer. The first Sunder application on each target is guaranteed (no miss chance). Sunder persists through knockback, disarm, and damage; only the target's death or a full disengage clears it. | +Durability | **The Reliable Crusher.** The siege that never resets. Baseline Sunder preserved; persistence added on top. |
| **Orichalcum** | Late | **Toughness-Scaled Sunder** — the Armor Sunder value scales with the wielder's Armor Toughness (+1% Sunder per 2 Toughness points, capped at +25% at full Orichalcum armor). Full Orichalcum armor also grants +1 Sunder stack cap. The Builder's hidden Protection → Toughness exploit becomes an offensive siege stat. | +Armor Toughness | **The Breaker.** Baseline Sunder preserved; Toughness scaling is the bonus. |
| **Metallurgium** | Endgame | **Colossal Sunder (Enhanced Highest Single-Hit Dmg)** — Metallurgium retains the highest single-hit damage in the game on every normal swing, and normal swings apply standard Armor Sunder. A **fully charged swing** additionally applies **double Armor Sunder** and deals bonus damage equal to the target's current Sunder-stack count. | +Armor Penetration | **The Warlord's Maul.** Baseline raw damage preserved on every swing; charging is a bonus payoff, not a gate. Nothing gated, only added. |
| **Netherite** | Late | **Immovable Sunder** — while the wielder is standing still, Sunder cannot be interrupted, the wielder gains +50% knockback resistance, and the Hammer's swing cannot be cancelled by incoming damage. The swing continues through damage and applies Sunder regardless. | +Armor Toughness | **The Immovable Siege.** Baseline Sunder preserved; swing-through-damage is the bonus. |

**⚠️ Implementation Footnotes (Do Not Dilute):**
- **Diamond vs. Diamond Battle Axe / Scythe / Cutlass:** The Battle Axe and Scythe are **combat weapons** — Diamond's reliability there means "won't break mid-swing." The Great Hammer's *Reliable Sunder* preserves standard Sunder and adds persistence and a guaranteed first hit. The Cutlass's *Reliable Plunder* preserves normal Plunder and adds a guaranteed first-hit payout. Different payoff per class.
- **Orichalcum vs. Orichalcum Glaive:** The Glaive's *Toughness-Fueled Bleed* scales **Bleed tick damage** with Armor Toughness. The Great Hammer's *Toughness-Scaled Sunder* scales **Armor Sunder value** with Armor Toughness. Both use the same metal stat, but they scale **different class mechanics**. This is consistent metal identity across weapons, not dilution.
- **Metallurgium vs. Metallurgium Mace / Scythe:** The Mace's *Colossal* is highest single-hit damage; the Scythe's *Warlord's Reaper* is slow, devastating execute. The Great Hammer preserves the highest single-hit damage on every swing and adds a charged-swing Sunder payoff — a distinct delivery of "the single committed blow."
- **Netherite vs. Netherite Halberd / Battle Axe / Scythe:** The Halberd is **Withering Bleed** (anti-heal); the Battle Axe is **Siegebreaker** (dash-cleave immovability); the Scythe is **Executioner** (unstoppable sweeps). The Great Hammer is **Immovable Sunder** — swing-through-damage siege. Different delivery of Netherite's immovability.

**🛑 Rejected (Dilution or Six-Criteria Failure):**
- **Adamantite** — Armor Shred (durability damage) is already expressed on the Spear, Scythe, Battle Axe, Glaive, and Twinblade. A Great Hammer version would duplicate the shred identity rather than fuse with Sunder.
- **Osmium** — Knockback Resistance is already the Mace's identity; the Great Hammer's *Immovable Sunder* already covers the "stand still and swing" niche via Netherite. Duplicative.
- **Banglum / Legendary Banglum** — Explosion is already the Mace, Spear, Battle Axe, Scythe, and Halberd identity. A Great Hammer version would dilute the Sunder focus.
- **Steel** — Shield-disabling is already expressed on the Spear, Battle Axe, Glaive, Twinblade, and Cutlass. A Great Hammer version would duplicate.
- **Light Steel** — Dash synergy is already on the Spear and Glaive. The Great Hammer is a stationary siege class; dash contradicts its 0.8-speed commitment.
- **Durasteel** — Dash Charge is on the Battle Axe, Immovable Bleed is on the Glaive. A Great Hammer version would duplicate either the dash or the immovability.
- **Kyber** — Void-Touched Bleed is on the Glaive. A Great Hammer version would duplicate the dimension-scaled Bleed identity.
- **Carmot** — Lifesteal is on the Katana, Scythe, Halberd, and Twinblade (Blood Debt). A Great Hammer version would duplicate sustain.
- **Palladium** — Heat/Combustion is on the Spear, Katana, Battle Axe, and Scythe. A Great Hammer version would duplicate fire-from-range.
- **Prometheum** — Poison is on the Rapier; Verdant Bleed is on the Halberd. A Great Hammer version would duplicate the double-DoT identity.
- **Runite** — Freezing is on the Spear and Rapier; Frostbite Bleed is on the Halberd. A Great Hammer version would duplicate the control identity.
- **Midas Gold** — Golden Touch is on the Battle Axe and Cutlass; Gilded Bleed is on the Halberd. A Great Hammer version would duplicate the gold-generation identity.
- **Silver Steel** — Undead Bane is on the Spear, Scythe, Cutlass, Twinblade, and Halberd. A Great Hammer version would duplicate the undead-hunter identity.
- **Hallowed** — +5 Max Hearts is on the Spear and Halberd. A Great Hammer version would duplicate the absorption/health-tank identity.
- **Aquarium / Tidesinger** — Aquatic metals; the Great Hammer is a grounded siege weapon. Thematic mismatch.
- **Mythril, Gold** — High enchantability is on the Spear, Rapier, and Katana. A Great Hammer version would be a stat-stick without a Sunder-specific fusion.
- **Star Silver, Star Platinum, Celestium** — Aerial mobility metals; the Great Hammer is grounded and committed. Thematic contradiction. Star Platinum also fails Base Stats (max-speed metal on a 0.8-speed class).
- **Enhancement Principle note:** Any fusion that removes or gates a metal's innate quirk, or reduces the class's baseline function below the class implicit, is rejected regardless of thematic fit. The correct response is to design an **additive** fusion — class implicit intact, metal quirk intact, new value layered on top.

### 2.9 The Cutlass Matrix (Locked)
*The Cutlass is a fast, slashing weapon with a 1.6 attack speed and a 3-block reach. Its implicit quirk is **Plunder** (1–3% chance per hit to pull an extra item from the target's loot while the target is still alive; only once per mob). It is the **loot-farming class** — every entry below fuses the metal's identity with Plunder while preserving both the class implicit and the metal's innate quirk.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Bronze** | Early | (None — learner class) | +Attack Speed | **The Swashbuckler.** Teaches the fast-slash rhythm and the once-per-mob Plunder timing. No fusion; Bronze is the baseline exception. |
| **Silver Steel** | Early | **Undead Bane + Illegal Enchants** (3x undead damage, -20% player damage; Sharpness V + Smite V legal) — Plunder pulls from undead loot tables | +Looting (Enchant Synergy) | **The Monster Hunter.** The undead loot grinder. Plunder works on undead; illegal enchants reward frequency. |
| **Aquarium** | Mid | **Tidewrought Plunder** — Plunder procs on aquatic or water-touched mobs have doubled chance and pull from an aquatic loot table (fish, prismarine, coral). While submerged, Plunder also applies Brief Glowing to the target. | +Attack Speed | **The Sea Raider.** Water-specific loot tool. Baseline Plunder unchanged; aquatic targets are a bonus pool. |
| **Steel** | Mid | **Shield-Sunder Plunder** — Plunder procs on a shield-blocked hit ignore the shield and disable it for 2s. If the target has no shield, Plunder chance is tripled against armored mobs. | +Armor Penetration | **The Naval Boarder.** Baseline Plunder unchanged; shield-blocked hits now trigger a Plunder proc and disable the shield. |
| **Gold** | Mid | **Gilded Plunder** — Plunder pulls from a higher-tier loot table (more enchanted books, gold ingots, rare drops) while the wielder is at full health. Baseline Plunder still works when damaged; the higher-tier table is the bonus. | +Attack Speed | **The Wealthy Duelist.** Baseline Plunder preserved; full-health bonus table layered on top. |
| **Diamond** | Mid | **Reliable Plunder** — Plunder cannot fail on the first hit against a new mob (the once-per-mob Plunder is guaranteed, not 1–3%). After that, it reverts to the normal chance. | +Durability | **The Pragmatic Grinder.** Baseline Plunder preserved; first-hit guarantee added on top. |
| **Midas Gold** | Late | **Gilded Plunder (Enhanced Golden Touch)** — Normal kills drop the target's full loot table as usual and **Golden Touch** procs gold on kill as normal. **Plunder** always pulls gold-related items (gold ingots, nuggets, gold armor/weapons), scaled by Luck. Against players, Plunder pulls from their inventory instead of their loot table (once per player per fight). | +Luck | **The Pirate King.** Baseline Golden Touch preserved; Plunder specifically pulls gold items and can pull from player inventories. Nothing gated, only added. |

**⚠️ Implementation Footnotes (Do Not Dilute):**
- **Bronze** — No fusion. Bronze teaches the fast-slash rhythm and the once-per-mob Plunder timing. It is the entry-level Cutlass.
- **Silver Steel** — The Scythe is an execute horde-clearer; the Spear is a cleansing poke; the Twinblade is mass-cleanse on 3+ hits; the Halberd is anti-undead Bleed. The Cutlass is **undead Plunder + illegal enchants** — a distinct loot-focused identity.
- **Aquarium** — The Rapier is an amphibious duelist; the Twinblade is an aerial water control weapon. The Cutlass is a **water-specific Plunder tool** — a different delivery of Aquarium's identity.
- **Steel** — The Spear disables shields on a jab; the Battle Axe disables on a dash-cleave; the Twinblade disables in a spin. The Cutlass is **Plunder-triggered shield-sunder** — a distinct trigger.
- **Gold** — The Rapier/Katana are fast **enchantment duelist** weapons. The Cutlass is a **loot-tier upgrade tool** — different payoff.
- **Diamond** — The Battle Axe/Scythe/Great Hammer are **combat weapons**. The Cutlass is a **guaranteed-first-Plunder farming tool** — different role.
- **Midas Gold** — The Battle Axe is **dash-cleave gold**; the Halberd is **Bleed-marked gold**. The Cutlass preserves Golden Touch on kill and adds Plunder-pulled gold — a distinct delivery.

**🛑 Rejected (Dilution or Six-Criteria Failure):**
- **Adamantite** — Armor Shred is already expressed on the Spear, Scythe, Battle Axe, Glaive, and Twinblade. A Cutlass version would duplicate shred rather than fuse with Plunder.
- **Carmot** — Lifesteal is already expressed on the Katana, Scythe, Halberd, and Gauntlets. A Cutlass version would duplicate sustain.
- **Palladium** — Heat/Combustion is already expressed on the Spear, Katana, Battle Axe, and Scythe. A Cutlass version would duplicate fire-from-range.
- **Banglum / Legendary Banglum** — Explosion is already expressed on the Mace, Spear, Battle Axe, Scythe, and Halberd. A Cutlass version would dilute the Plunder focus.
- **Osmium, Light Steel, Durasteel, Kyber, Orichalcum** — their Bleed or shield fusions are already on the Glaive, Twinblade, and Halberd. A Cutlass version would duplicate those fusions.
- **Prometheum, Runite, Netherite, Hallowed, Star Silver, Star Platinum, Celestium, Mythril** — their Poison, Freezing, Withering, Absorption, Aerial, Speed, Spatial, or Enchantment fusions are already expressed on other weapons. A Cutlass version would be a second expression of the same niche.
- **Enhancement Principle note:** Any fusion that removes or gates a metal's innate quirk, or reduces the class's baseline function below the class implicit, is rejected regardless of thematic fit. The correct response is to design an **additive** fusion — class implicit intact, metal quirk intact, new value layered on top.

### 2.10 The Twinblade Matrix (Locked)
*The Twinblade is a fast, double-ended spinning weapon. It has a 2.0 attack speed and a 3.5-block reach. Its implicit quirk is **attack-speed-on-hit** (5–25% chance per hit to gain attack speed), and its spin attack targets entities from all angles. It is the **momentum blender** of the weapon classes — every entry below fuses the metal's identity with the spin and the tempo-stacking loop while preserving the class implicit and the metal's innate quirk.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Silver Steel** | Early | **Cleansing Whirl** — spin hits on undead have a 15% chance to cleanse one undead-applied debuff from the wielder; if a single spin hits 3+ undead, cleanse all undead-applied debuffs (10s cooldown). Illegal enchants (Sharpness V + Smite V) legal. | +Attack Speed | **The Cleansing Storm.** AoE undead blender; mass-cleanse on 3+ hits. Early-game PvE harvester. |
| **Steel** | Mid | **Shield-Sunder Vortex** — every spin disables shields within the spin radius and extends shield cooldown recovery by 50% for 4s. Each enemy hit by the spin grants **+1 Tempo stack** (attack speed) for 3s, up to 5 stacks. | +Armor Penetration | **The Shieldbreaker.** An area shield-disabler that accelerates as it spins. Baseline shield-disabling preserved; Tempo stacking added on top. |
| **Carmot** | Mid | **Blood Debt (Enhanced Lifesteal)** — Lifesteal procs as normal on every hit (direct and spin). Direct hits additionally build **Blood Debt** (stored healing). Spin hits cash out all stored Blood Debt as bonus healing per enemy hit. Direct hits mark targets for +25% Debt gain. **+ Baked-in Looting 2** (innate, no enchant slot) | +Attack Speed | **The Blood Ledger.** Baseline Lifesteal preserved; the spin-through-crowd healing is **increased** by the Debt cash-out. Looting 2 is baked in, matching the Carmot Sword. Nothing gated, only added. |
| **Adamantite** | Late | **Shredding Momentum (Enhanced Armor Shred)** — Armor Shred applies at full strength on every sweep hit. Each spin hit also grants **+1 Shred Tempo** (attack speed) for 3s, up to 5 stacks. At 5 stacks, Armor Shred value is increased by 50% and stack duration extends by 1s. | +Armor Penetration | **The Accelerating Grinder.** Baseline Armor Shred preserved; at 5 stacks the shred is **50% stronger**. Nothing gated, only added. |
| **Star Silver** | Endgame | **Aerial Vortex** — spin attacks while airborne deal +25% damage, apply Slowness I for 2s, and refresh fall-damage negation for 3s. Landing from an airborne spin creates a small shockwave that knocks enemies back 1–2 blocks. | +Movement Speed | **The Storm Dancer.** The only Star Silver weapon that stays airborne while spinning. Sustained aerial crowd control. |
| **Star Platinum** | Endgame | **Stellar Overdrive** — attack-speed-on-hit stacks up to 10 instead of the standard cap. Each spin hit grants +1 Overdrive stack and +1% crit chance. At 10 stacks, spin attacks hit twice (second spin at half damage). | +Crit Chance | **The Overdrive Engine.** A runaway speed-stacking loop. Baseline attack-speed-on-hit preserved; Overdrive extends the cap and adds double-spin. |

**⚠️ Implementation Footnotes (Do Not Dilute):**
- **Carmot — Baked-in Looting 2 (Do Not Forget):** Every Carmot weapon carries the innate **Looting 2** property in addition to its listed Primary Quirk. It is applied like Gold's baked-in Fire Protection II: a passive property, not an enchantment, does not occupy an enchantment slot, and displays as `Looting: +2` on the tooltip. It stacks with a separately-enchanted Looting if the player chooses to add one.
- **Steel** — The Spear disables shields on a direct jab; the Glaive makes Bleed unblockable; the Battle Axe disables on a dash-cleave. The Twinblade's fusion is **area shield-sunder + tempo stacking** — a distinct delivery.
- **Carmot** — The Katana heals on fast direct hits; the Scythe heals instantly on a wide sweep; the Halberd heals on Bleed ticks. The Twinblade preserves Lifesteal on every hit and additionally stores healing as **Blood Debt**, converting it on a spin.
- **Adamantite** — The Spear shreds on jabs; the Scythe shreds instantly on a wide sweep; the Battle Axe shreds on a dash-cleave; the Glaive shreds on Bleed ticks. The Twinblade shreds at full strength on every spin and **accelerates the shred** through its own attack speed.
- **Star Silver** — The Spear is a dive-bomb; the Mace is a high-altitude slam; the Rapier/Katana are dash-in/dash-out. The Twinblade is the **only Star Silver weapon that stays airborne while spinning**.
- **Star Platinum** — The Katana is single-target speed crits; the Gauntlets are dual-wield speed. The Twinblade is **speed-stacking on a spin** — a distinct snowball identity.
- **Silver Steel** — The Scythe is an execute horde-clearer; the Spear is a cleansing poke; the Gauntlets are a single-target Smite flurry; the Halberd is anti-undead Bleed. The Twinblade is **AoE cleanse on 3+ hits** — a distinct mass-purge identity.

**🛑 Rejected (Dilution or Six-Criteria Failure):**
- **Orichalcum** — the Toughness-Fueled Bleed fusion is already on the **Glaive**. A Twinblade version would duplicate or dilute that fusion.
- **Kyber** — Void-Touched Bleed is already on the **Glaive**. A Twinblade version would duplicate the dimension-scaled Bleed identity.
- **Osmium, Light Steel, Durasteel** — their Bleed fusions are on the **Glaive**. Repeating them on the Twinblade dilutes the original identities.
- **Palladium, Prometheum, Runite, Netherite, Midas Gold, Banglum / Legendary Banglum, Hallowed** — their fusions are on the **Halberd** (Verdant Bleed, Frostbite Bleed, Withering Bleed, Gilded Bleed, Volatile Bleed, Aegis Bleed) or the **Spear/Battle Axe/Scythe** (Heat/Combustion). A Twinblade version would duplicate or dilute those identities.
- **Mythril, Gold, Diamond** — no unique spin-specific fusion; a "durable/enchantable/reliable Twinblade" is a generic stat-stick, not a fusion.
- **Aquarium / Tidesinger** — aquatic metals; the Twinblade is a grounded spin blender. Thematic mismatch.
- **Celestium** — Tier 4 spatial mobility; its identity is precision dueling (Rapier) and Elytra synergy, not a grounded spinning blender. It would also risk the Reach/Speed geometry.
- **Enhancement Principle note:** Any fusion that removes or gates a metal's innate quirk, or reduces the class's baseline function below the class implicit, is rejected regardless of thematic fit. The correct response is to design an **additive** fusion — class implicit intact, metal quirk intact, new value layered on top.


### 2.11 The Glaive Matrix (Locked)
*The Glaive is a reach attrition weapon (roughly 3.5 blocks). Its implicit quirk is **Bleed** (10–60% chance on hit; stacks up to 10 times and deals damage every second). It is not a burst finisher — it is a weapon of patient pressure, sustained stacking, and holding a line.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Steel** | Mid | Shield-Sunder Bleed (Bleed ticks cannot be blocked; Bleed ticks also disable shields) | +Armor Penetration | **The Attrition Infantry.** Disciplined, anti-shield pressure. The Spear disables shields on a direct jab; the Glaive makes the Bleed itself unblockable. |
| **Light Steel** | Mid | Lancer's Hemorrhage (after an Earth & Water dash, the next sweep applies double Bleed stacks and extends Bleed duration by 2s) | +Charge Damage | **The Lancer's Sweep.** Momentum-driven Bleed burst. The only Glaive that uses dash momentum to amplify Bleed. |
| **Osmium** | Mid | Concussive Bleed (taking explosion damage or knockback triggers a shockwave that applies 2–4 Bleed stacks to enemies within 3 blocks; 8s cooldown) | +Knockback Resistance | **The Blast-Attrition Engine.** Turns Osmium's Blast Protection and Knockback Resistance into an offensive area-Bleed trigger. |
| **Kyber** | Mid | Void-Touched Bleed (Bleed bypasses armor and cannot be removed by fire or water; +20% Bleed damage in the End or void dimensions) | +Armor Toughness | **The Void Survivor.** Anti-Bypass Absorption keeps the wielder alive; Bleed wears down armor-bypassing mobs in the End. The only dimension-scaled Glaive. |
| **Adamantite** | Late | Shredding Bleed (each Bleed tick also deals 1 durability damage to each worn armor piece; Armor Shred procs on Bleed ticks) | +Armor Penetration | **The Entropy Sweeper.** Patient, inevitable destruction. The only Glaive that turns Bleed into armor destruction. |
| **Orichalcum** | Late | Toughness-Fueled Bleed (Bleed tick damage scales with the wielder's Armor Toughness, +1% per toughness point, capped at +25%; full Orichalcum armor grants +1 Bleed stack cap) | +Armor Toughness | **The Builder's Attrition.** The Builder's hidden Toughness exploit becomes an offensive stat. |
| **Durasteel** | Late | Immovable Bleed (Bleed stacks cannot be cleansed by movement or knockback; while the wielder is standing still, Bleed ticks 25% faster) | +Armor Toughness | **The Juggernaut's Reach.** Turns "I refuse to move" into a Bleed amplifier. |

*(Note: **Netherite was rejected** for the Glaive. A fire-based Bleed quirk that bypasses Fire Resistance would duplicate **Palladium's Heat/Combustion** identity, failing Technical Resonance. Palladium, Prometheum, Carmot, Runite, Aquarium/Tidesinger, Silver Steel, Midas Gold, Star Silver, Star Platinum, Celestium, Mythril, and Banglum/Legendary Banglum also failed one or more of the Six-Criterion Filter checks. Mythril remains a reserve pick for an "enchanter's bleed" if the matrix ever needs one.)*

### 2.12 The Halberd Matrix (Locked)
*The Halberd is the longest-reach Bleed weapon. It has a 4.5-block reach, a 1.2 attack speed, and is two-handed. Its implicit quirk is **Bleed** (10–60% chance on hit; stacks up to 10 times and ticks every second). It is a max-range attrition weapon: stand at the edge of the fight, stack Bleed, and let time do the work.*

| Metal | Tier | Primary Quirk | Secondary Base Stat | Thematic / Technical Role |
| :--- | :--- | :--- | :--- | :--- |
| **Silver Steel** | Early | Silvered Bleed + Undead Bane (Bleed ticks deal +50% damage to undead and prevent undead regeneration; 3x undead damage, -20% player damage, illegal enchants) | +Armor Penetration | **The Hunter's Reach.** The only Halberd with an anti-undead Bleed fusion. |
| **Carmot** | Mid | Sanguine Bleed (Bleed ticks restore missing HP to the wielder, up to max health). **+ Baked-in Looting 2** (innate, no enchant slot) | +Attack Speed | **The Vampire's Siphon.** Instead of lifesteal on direct hits, the enemy's blood loss heals you. Looting 2 is baked in on top. |
| **Prometheum** | Mid/Late | Verdant Bleed (Bleed ticks also apply Poison for 2 seconds) | +Armor Toughness | **The Venomous Thicket.** The only Halberd with a double DoT. |
| **Runite** | Late | Frostbite Bleed (Bleed ticks apply Slowness for the Bleed duration) | +Attack Reach (4.7 blocks) | **The Frostbite Lash.** The only Halberd that combines Bleed with movement control. |
| **Netherite** | Late | Withering Bleed (Bleed ticks reduce the target's healing received by 50%, including natural regeneration) | +Knockback Resistance | **The Relentless Press.** The only Halberd with an anti-heal fusion. |
| **Midas Gold** | Late | Gilded Bleed (kills on a target marked by Bleed drop extra gold, scaled by Luck) | +Luck | **The Patient Greed.** Turns Golden Touch into a precondition: the target must be bleeding before they die for the jackpot. |
| **Banglum** | Late | Volatile Bleed (when Bleed reaches 10 stacks, the target detonates, dealing AoE damage to nearby enemies) | +Knockback | **The Delayed Detonation.** The only Halberd that turns attrition into an explosion. |
| **Legendary Banglum** | Endgame | Enhanced Volatile Bleed (larger detonation radius, higher detonation damage) | +Explosion Yield | **The Cascading Fuse.** Inherits the Volatile Bleed fusion via the Legendary Upgrade Rule and amplifies it. |
| **Hallowed** | Endgame | Aegis Bleed (Bleed ticks grant the wielder Absorption hearts, capped at 4) | +Durability | **The Paladin's Ward.** The enemy's suffering does not heal you; it manifests as a protective shield. |

**⚠️ Implementation Footnote — HP Restoration vs. Absorption (Do Not Dilute):**
- **Carmot — Baked-in Looting 2 (Do Not Forget):** Every Carmot weapon carries the innate **Looting 2** property in addition to its listed Primary Quirk. It is applied like Gold's baked-in Fire Protection II: a passive property, not an enchantment, does not occupy an enchantment slot, and displays as `Looting: +2` on the tooltip. It stacks with a separately-enchanted Looting if the player chooses to add one.
- **Carmot Halberd** restores **missing HP**. It is sustain for a war of attrition. It does nothing at full health and cannot prevent a sudden burst. It is countered directly by **Netherite Halberd's Withering Bleed** (healing received reduced by 50%).
- **Hallowed Halberd** generates **temporary Absorption hearts**. It does not restore lost HP. It is a shield built before the storm, capped at 4 hearts. It is countered by **burst damage** (Banglum detonations, Adamantite shred) that strips the yellow hearts before they can be replenished. It must NOT be suppressed by anti-heal effects, or it becomes redundant with Carmot.
- **Rock-Paper-Scissors:** Carmot beats slow chip damage; Hallowed beats a single predictable burst; Netherite suppresses Carmot; Banglum/Adamantite break Hallowed.

**🛑 Rejected (Dilution or Six-Criteria Failure):**
- **Steel, Light Steel, Osmium, Kyber, Adamantite, Orichalcum, Durasteel** — their Bleed fusions are already defined on the **Glaive**. Duplicating them on the Halberd dilutes the original identity.
- **Palladium** — Heat/Combustion at 4.5-block range is already expressed on the **Spear**. A Bleed-accelerated combustion Halberd would be a second "fire from range" fusion and dilute the Spear's unique role.
- **Star Silver, Star Platinum, Celestium** — aerial mobility metals. A grounded, committed, two-handed attrition weapon contradicts their identity. Star Platinum also fails Base Stats (max-speed metal on a 1.2 attack speed class).
- **Aquarium / Tidesinger** — aquatic metal with a land-based Bleed polearm is a thematic mismatch.
- **Mythril** — durability/enchantability is its identity. A "durable Bleed" weapon has no unique Bleed resonance; it is a stat-stick without a distinct fusion.
- **Gold, Diamond** — fast/balanced soldier metals with no unique Bleed resonance. A "reliable Bleed" or "enchantable Bleed" is not a fusion; it is a generic stat-stick.
- **Enhancement Principle note:** Any fusion that removes or gates a metal's innate quirk, or reduces the class's baseline function below the class implicit, is rejected regardless of thematic fit. The correct response is to design an **additive** fusion — class implicit intact, metal quirk intact, new value layered on top.

### 2.13b Silver Steel Weapon Roster (Locked Summary)
Silver Steel is the **PvE specialist** metal of RevCraft: Ultimate.

**Locked Weapons:**
- **Cutlass** — Undead Bane + Illegal Enchants + Plunder
- **Halberd** — Silvered Bleed + Undead Bane
- **Scythe** — Grave Reaper (raised execute threshold vs. undead)
- **Spear** — Cleansing Thrust (undead debuff cleanse)
- **Gauntlets** — Consecrated Knuckles (Smite burst + cleanse)
- **Twinblade** — Cleansing Whirl (AoE undead blender + mass-cleanse)

**Reserve:**
- **Battle Axe** — PvP-heavy class; Silver Steel’s −20% player damage makes it a poor fit.
- **Great Hammer** — slow siege class; undead niche is already covered by Scythe/Gauntlets.
- **Mace** — saturated class; undead damage does not add a distinct mechanical identity.

**Rejected:**
- **Katana** — duelist class; −20% player damage makes it PvP-poor.
- **Rapier** — duelist class; same issue.
- **Glaive** — Silver Steel already has the **Halberd** with Silvered Bleed; a Glaive would duplicate or dilute that anti-undead Bleed identity.

### 2.14 Other Weapon Classes (To Be Decided)

*   **Simply Swords (Remaining Classes):** [TBD after Beta texture pass]

## 3. The Infuser Table: Paths & Capacities

The Infuser Table is the ultimate endgame crafting station. It allows players to fuse the quirks of a metal into a book, and then fuse that book onto a weapon or tool. To prevent "God Weapons," the capacity of books an item can hold is strictly dictated by the metal's native tier and the chosen path.

### 3.1 The Core Rules & Sockets
The Infuser Table uses a "Socket" system to prevent God-Weapons. The tier of the base metal determines how many Sockets it has.

*   **The Self-Infusion Ban:** An item cannot be infused with properties from its own base metal. (e.g., You cannot infuse a Hallowed Chestplate with a Hallowed Book). The Infuser Table is for *cross-metal synergies*, not redundancy.
*   **The Single-Metal Rule:** A single Infuser Book cannot hold properties from multiple different metals.
*   **The Lockout Rule:** If a player uses a **Specialized Book** (a book containing multiple properties of a single metal), the item becomes permanently locked. No further books can be fused to it.

### 3.2 The Book Tiers
*   **Tier 1 Book:** Holds 1 Property.
*   **Tier 2 Book:** Holds up to 3 Properties (Specialized) OR 1 Property (Mixed).
*   **Tier 3 Book:** Holds up to 4 Properties (Specialized) OR 1 Property (Mixed).
*   **Tier 4 Book:** Holds up to 5 Properties (Specialized) OR 1 Property (Mixed).

### 3.3 The Progression Paths

**Tier 1 Metal:**
*   **Specialized:** 1x Tier 1 Book (1 Property). *(Lockout applied)*

**Tier 2 Metal (2 Slots Max):**
*   **Specialized:** 1x Tier 2 Book (Up to 3 Properties of Metal A). *(Lockout applied)*
*   **Mixed:** 2x Tier 2 Books (1 Property each of Metal A and Metal B).
*   **Hybrid:** *Not possible for Tier 2.*

**Tier 3 Metal (3 Slots Max):**
*   **Specialized:** 1x Tier 3 Book (Up to 4 Properties of Metal A). *(Lockout applied)*
*   **Mixed:** 3x Tier 3 Books (1 Property each of Metal A, Metal B, and Metal C).
*   **Hybrid:** Uses **Tier - 1** (2) Books of the **Same Tier**. 1x Tier 3 Book (3 Properties of Metal A) + 1x Tier 3 Book (1 Property of Metal B).

**Tier 4 Metal (4 Slots Max):**
*   **Specialized:** 1x Tier 4 Book (Up to 5 Properties of Metal A). *(Lockout applied)*
*   **Mixed:** 4x Tier 4 Books (1 Property each of Metal A, B, C, and D).
*   **Hybrid:** Uses **Tier - 1** (3) Books of the **Same Tier**. 1x Tier 4 Book (3 Properties of Metal A) + 1x Tier 4 Book (1 Property of Metal B) + 1x Tier 4 Book (1 Property of Metal C).

### 3.4 UI Integration: The Guide Button
To prevent player confusion and frustration (especially for the complex Hybrid/Mixed paths), the Infuser Table GUI will feature a dedicated **"Guide" Button** in the top right corner. 

*   **Function:** Clicking this button opens a visual flowchart overlay. 
*   **Content:** It visually demonstrates the Socket system, explicitly shows the "Self-Infusion Ban," and maps out how Tier 3 and Tier 4 gear can achieve Multi-Quirk setups. It acts as an in-game manual so players don't have to alt-tab to a wiki to understand the pathing limits.