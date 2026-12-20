# RevCraft: Ultimate – Shield Implementation Prompt

> **Document Status:** Implementation Prompt (Beta Phase)
> **Target:** Claude Agent
> **Scope:** RevCraft custom shields via Shield Lib + Universal Enchants (Fabric 1.21.1)
> **Purpose:** Implement the custom shield layer — registration, enchantment compatibility, and the Bronze Shield's innate Blast Protection II quirk.

---

## Context

RevCraft adds custom shields for each metal. The following mods are installed and must be integrated:

- **Shield Lib** — provides the shield registration API, custom shield classes, and shield block event hooks.
- **Universal Enchants** — removes enchantment restrictions so Protection enchantments can be applied to shields, and enables Protection stacking with innate abilities.
- **Shield Fixes** — fixes vanilla shield bugs (rendering, sounds) for custom shields.

---

## Task 1 — Register the Custom Shields

Create a **`RevCraftShields`** class that registers a shield for each metal using Shield Lib's registration methods.

- One shield per metal (Bronze, Palladium, etc. — the metals defined in the `weapon matrix.md` shield roster).
- Register the items, their textures, and their base shield properties.
- Follow the existing `RevCraftItems` registration pattern for consistency.

---

## Task 2 — Enchantment Compatibility

Ensure the custom shields are added to the **`ConventionalItemTags.SHIELD_TOOLS`** tag.

- This allows **Universal Enchants** to recognize the custom shields as valid targets for Protection enchantments.
- Verify the tag is applied to every registered shield item.

---

## Task 3 — Bronze Shield Innate Quirk

Use **Shield Lib's shield block event hook** to implement the Bronze Shield's innate **Blast Protection II** quirk.

- When a player blocks an explosion with a Bronze Shield, apply the damage reduction.
- The quirk must be **innate** (not an enchantment) and must **not** occupy an enchantment slot.
- It must stack with separately-enchanted Blast Protection up to the vanilla EPF cap.

---

## Task 4 — Verify Universal Enchants Stacking

Confirm that **Universal Enchants' protection stacking** works correctly with the shield's innate ability.

- Test: a Bronze Shield with innate Blast Protection II + a separately-enchanted Protection enchantment should stack correctly within the EPF cap.
- Confirm Protection enchantments are accepted on all custom shields.
- Confirm the innate quirk does not conflict with or replace the enchanted Protection.

---

## Deliverables

- `RevCraftShields` class (registration + event hooks).
- Tag additions for `ConventionalItemTags.SHIELD_TOOLS`.
- Bronze Shield innate Blast Protection II implementation.
- Verification notes for Universal Enchants stacking.


