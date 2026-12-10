"Claude, I need to implement custom shields in RevCraft using the Shield Lib API for Fabric 1.21.1. I also have Universal Enchants installed to handle enchantment compatibility. Please do the following:

    Create a RevCraftShields class that registers shields for each of my ores (Bronze, Palladium, etc.) using Shield Lib's registration methods.

    Ensure these custom shields are added to the ConventionalItemTags.SHIELD_TOOLS tag so Universal Enchants recognizes them and allows them to receive Protection enchantments.

    Use Shield Lib's event hooks (specifically the shield block event) to implement the Bronze Shield's innate Blast Protection II quirk. When a player blocks an explosion, apply the damage reduction.

    Verify that Universal Enchants' protection stacking works correctly with the shield's innate ability."
