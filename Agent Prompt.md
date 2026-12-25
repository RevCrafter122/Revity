Hello Claude. I need you to establish a permanent, deep understanding of my Fabric 1.21.1 project, RevCraft: Ultimate. We are not executing any coding tasks right now. This session is purely for you to research, analyze my codebase, and generate an architectural document.

### Phase 1: Mandatory Research Protocol (Do this first, internally)

Before analyzing my code, conduct your own research on Fabric 1.21.1 modding. Verify these core concepts:

1. **Item Registration:** How `Registry.register` works with `BuiltInRegistries.ITEM` in 1.21.1.
2. **Item Hiding:** How the `c:hidden_from_recipe_viewers` tag hides items from REI without unregistering them (to prevent world corruption).
3. **Custom Events vs. Mixins:** How Fabric API's `ItemTooltipCallback` (client) and `ServerLivingEntityEvents` (server) are used, and when a Mixin is strictly necessary.
4. **Source Set Structure:** The separation between `src/main/java` and `src/client/java`, and their respective entrypoints.

### Phase 2: Deep Analysis of My Codebase (Do this second)

Scan my entire source tree (`src/main/java/com/haimkashif/revcraft/` and `src/client/java/...`). Analyze every file, including:

- `RevCraft.java` (main initializer)
- `RevCraftClient.java` (client initializer/tooltips)
- `RevCraftItems.java` (item registration)
- `GoldRework.java`  (armor logic)
- Any Mixin classes in `mixin/` folders
- Any JSON datapacks in `src/main/resources/data/`

### Phase 3: Generate the Architectural Document (Do this third)

**Do not create a new document.** The `RevCraft Architecture.md` is the single source of truth for this project and must remain so. Your output is the **updated contents of that existing file**, not a new file with a different name.

Based on your analysis, output the contents of the `RevCraft Architecture.md` file directly in the chat. Your output must be **additive**: preserve all existing sections and content, and add new knowledge by appending to the relevant section or adding a new numbered subsection. If a section needs restructuring rather than addition, propose the change and wait for confirmation before applying it.

Your output must include:

1. A summary of how my mod currently works (your analysis of the code).
2. The updated Markdown document, which must include:
   - The strict "Mandatory Research Directive" (stating that for any future task, you MUST search online and inspect the source code of any third-party mod being modified or integrated).
   - A "Series vs. Edition" preamble stating that RevCraft is a nine-edition series, that the loader is an edition-level decision (Ultimate is Fabric 1.21.1 because its mod stack is Fabric-native), and that the other eight editions' loaders are not yet decided.
   - A loader-scoping step at the top of the Mandatory Research Directive.
   - A placeholder section for the Mod List (I will fill this in myself).
3. A placeholder "Edition Loader Matrix" table with Ultimate populated and the other eight editions marked TBD.

### Phase 4: Confirmation

Once you output the document, confirm that you understand this architecture and are ready for future tasks.

### Documentation Discipline (Applies to every future session)

- **Never create a new architecture document.** No `ARCHITECTURE_V2.md`, no `RevCraft_Architecture_New.md`, no parallel copies. The existing `RevCraft Architecture.md` is the single source of truth.
- **Additive edits only.** New knowledge goes into the relevant existing section or a new numbered subsection. Do not delete or rewrite existing content without explicit confirmation.
- **Loader scoping is mandatory.** Before any task, confirm which edition and which loader are in scope. Do not apply Fabric patterns to another edition's loader without verification.
- **Propose restructuring, don't perform it silently.** If a section genuinely needs to be reorganized, show the proposed diff and wait for approval.