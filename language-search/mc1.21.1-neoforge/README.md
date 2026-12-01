# NeoForge 1.21.1 language search port (staged)

Reuses the original NeoOrigins Localization 1.2.0 search implementation from commit f61f84a4. Only package and subscriber mod ID were adapted. The original widget detection prevents duplicate input fields when other mods already provide a search. Beyond & More is not modified. No new custom localization keys are required: the hint uses the vanilla gui.recipebook.search_hint.

This directory is intentionally excluded from legacy and multi-version builds until it has been compiled against the real NeoForge 21.1 API and tested in-game. Only Minecraft 1.21.1 NeoForge is targeted by this port. Other pre-1.21.11 loaders/versions require separate adaptation; 1.21.11+ already has native language search.
