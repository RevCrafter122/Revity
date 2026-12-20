# Prompt: Generate Resource Pack Maintenance Guide

## Context for Claude
You are the AI coding assistant for my Fabric 1.21.1 mod, **RevCraft**. 

I need you to create a permanent maintenance guide for my mod's built-in resource pack. I have extracted and merged multiple resource packs (Fresh Animations, Alex's Mobs compatibility, Vanilla Backports compatibility, etc.) directly into my `assets` folder so players don't have to download them separately. I bypassed the Resource Pack menu entirely using this built-in approach.

## Instructions

### Phase 1: Codebase Analysis (Do this first)
Look at my `RevCraft` project structure. Specifically, analyze:
1. My `src/main/resources/assets/` folder. Look at the namespaces present (e.g., `minecraft`, `alexsmobs`, `hybrid_aquatic`, `vanillabackport`, `revcraft`). 
2. My `pack.mcmeta` file (verify the `pack_format` for 1.21.1 is correct).
3. How my `fabric.mod.json` handles the built-in resource pack.

### Phase 2: Create the Maintenance Guide (Do this second)
Based on your analysis, write a comprehensive Markdown guide titled **`RESOURCEPACK_UPDATE_GUIDE.md`**. This guide is for *me* to follow whenever the original resource packs (like Fresh Animations or a mod compat patch) release a new update.

The guide must include:
1. **The "Source of Truth" Setup:** Instructions on how I should organize the raw, unmerged `.zip` files on my hard drive (outside of IntelliJ) so I can easily extract new versions.
2. **The Merge & Replace Workflow (Windows):** Exact step-by-step instructions using tools like **WinMerge** or **FreeFileSync** to compare the new extracted pack against my `src/main/resources/assets/` folder and safely overwrite only the changed files.
3. **The Merge & Replace Workflow (Linux):** Exact step-by-step instructions using terminal tools like **`rsync`** (give me the exact command) or GUI tools like **Meld** for my future Linux Mint setup.
4. **The "IntelliJ Drag-and-Drop" Method:** A quick way to do this if I only need to update one or two files.
5. **The Verification Checklist:** What to check after an update to ensure I didn't break anything (e.g., checking `pack.mcmeta`, spawning test mobs to verify animations, checking the `latest.log` for EMF/ETF errors).

## Output Requirement
Output the full contents of this `RESOURCEPACK_UPDATE_GUIDE.md` file in the chat so I can review it and save it to my project root.
