# RevCraft: Ultimate - Animation & Resource Pack Integration Plan

## 🛠️ Mods to be Implemented (The Animation Stack)
To achieve the seamless, dynamic animation experience without breaking the Vanilla+ feel, the following Fabric 1.21.1 mods are required:

1.  **Better Combat**: Provides the underlying mechanics for distinct weapon swinging (thrusts, chops) and dual-wielding.
2.  **Fresh First Person**: Renders the player model in the first-person view, allowing you to see your body and arms.
3.  **Entity Player Compat** *(The Compatibility Bridge)*: Essential for making Better Combat's attack animations and Fresh Animations' player idles/movements work together without conflicting or snapping. *(Alternative: EMF Compat: Better Combat, if a lighter-weight solution is preferred).*

## 📦 Resource Packs Chosen
These resource packs will be merged directly into the RevCraft mod's `assets` folder:

1.  **Fresh Animations (Base Pack)**: The foundation for all mob animations.
2.  **Fresh Animations: Player Extension**: The specific pack that gives the player model the expressive, fluid animations (breathing, sprinting, etc.) that will be viewed via Fresh First Person.

---

## 🤖 Prompt for Claude

**Copy and paste the text below to Claude:**

> Claude, I need you to generate a maintenance and merging guide for my Fabric 1.21.1 mod, **RevCraft**. 
> 
> **Context:** I have an existing `src/main/resources/assets/` folder in my mod that already contains all my custom textures, custom models, and previously merged resource packs (like Fresh Animations for vanilla mobs). I am now integrating **Fresh First Person**, **Better Combat**, and **Fresh Animations: Player Extension**.
> 
> **Do not analyze my codebase.** I have a separate `REVCRAFT_ARCHITECTURE.md` document for structural context. Your sole task is to write a practical guide for merging the new resource packs into my existing assets folder.
> 
> **Your Task:** Write a detailed guide titled **`ANIMATION_ASSETS_MERGE_GUIDE.md`**. This guide must explain exactly how to extract and merge the new Resource Packs (Fresh Animations: Player Extension) into my existing `assets` folder.
> 
> The guide must include:
> 1. **The Folder Mapping:** Explain exactly where the files from the "Fresh Animations: Player Extension" pack need to go inside the `assets/minecraft/` (or `assets/revcraft/` if custom) directory. Specify the folders for models, textures, and animations (e.g., `assets/minecraft/textures/entity/player/`).
> 2. **The Windows Merge Command:** Provide the exact command-line instruction (using `robocopy` or PowerShell) or a step-by-step guide using **WinMerge** to safely copy only the new player animation files into the existing `assets` folder without overwriting my custom RevCraft textures.
> 3. **The Linux Merge Command:** Provide the exact **`rsync`** command I can use in Linux Mint to merge the new player animation files into the folder. The command should be safe (e.g., using flags that prevent deleting existing custom files).
> 4. **The Configuration Check:** Explain how to verify that EMF and Better Combat are properly reading these merged assets. Specifically, how to check that the player model is using the Fresh Animation idles while using Better Combat attacks (via the Entity Player Compat settings or EMF config).
> 5. **File Overwrite Warnings:** A checklist of what to do if the new resource pack tries to overwrite a file I have already customized for RevCraft (e.g., if I have a custom player skin or custom armor texture).

> Output the full contents of this guide in the chat so I can review it and save it to my project root.
