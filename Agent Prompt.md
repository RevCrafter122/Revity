    Hello Claude. I need you to establish a permanent, deep understanding of my Fabric 1.21.1 project, RevCraft: Ultimate. We are not executing any coding tasks right now. This session is purely for you to research, analyze my codebase, and generate an architectural document.

    Phase 1: Mandatory Research Protocol (Do this first, internally)
    Before analyzing my code, conduct your own research on Fabric 1.21.1 modding. Verify these core concepts:

        Item Registration: How Registry.register works with BuiltInRegistries.ITEM in 1.21.1.

        Item Hiding: How the c:hidden_from_recipe_viewers tag hides items from REI without unregistering them (to prevent world corruption).

        Custom Events vs. Mixins: How Fabric API's ItemTooltipCallback (client) and ServerLivingEntityEvents (server) are used, and when a Mixin is strictly necessary.

        Source Set Structure: The separation between src/main/java and src/client/java, and their respective entrypoints.

    Phase 2: Deep Analysis of My Codebase (Do this second)
    Scan my entire source tree (src/main/java/com/haimkashif/revcraft/ and src/client/java/...). Analyze every file, including:

        RevCraft.java (main initializer)

        RevCraftClient.java (client initializer/tooltips)

        RevCraftItems.java (item registration)

        GoldRework.java, BronzeRework.java, OsmiumRework.java (armor logic)

        Any Mixin classes in mixin/ folders

        Any JSON datapacks in src/main/resources/data/

    Phase 3: Generate the Architectural Document (Do this third)
    Based on your analysis, output the contents of the REVCRAFT_ARCHITECTURE.md file directly in the chat. I will review it, add my 150+ mod list to it, and save it to the project root.

    Your output must include:

        A summary of how my mod currently works (your analysis of the code).

        The Markdown document, which must include a strict "Mandatory Research Directive" (stating that for any future task, you MUST search online and inspect the source code of any third-party mod being modified or integrated).

        A placeholder section for the Mod List (I will fill this in myself).

    Phase 4: Confirmation
    Once you output the document, confirm that you understand this architecture and are ready for future tasks.

