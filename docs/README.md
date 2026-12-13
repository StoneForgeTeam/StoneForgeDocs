# StoneForge

![StoneForge: a mod loader for Stoneshard](assets/branding/banner-wide.png)

StoneForge is a C# mod loader for Stoneshard on Windows. Mods are source folders with a `mod.json` manifest, C# code and optional assets and GML bindings. StoneForge compiles and checks them when the game starts, and provides context APIs for items, consumables, buffs, skills, UI and game hooks.

## Where to start

* **Playing with mods:** [Installation](getting-started/installation.md). StoneForge runs on the game's default (native) branch and the VM modbranch; mods with GML need the modbranch: see [Native and VM branches](getting-started/game-branches.md). [MSL mods](getting-started/msl-mods.md) (`.sml`) work too, on the modbranch. Your saves are [backed up](getting-started/save-backups.md), and you're warned before playing one without the mods it was made with. If the game crashes, see [crash windows and reports](development/crash-reports.md); to report a bug, use the Esc menu's [Report a bug](getting-started/bug-reports.md).
* **Your first mod:** [Writing a mod](modding/writing-a-mod.md) and [hot reload](modding/hot-reload.md), then [the mod context](core/mod-context.md), [the keyboard and mouse](core/input.md) and [game events](core/events.md). Mods can [use other mods](core/other-mods.md), be [translated](core/localization.md), and ask for [permissions](core/permissions.md) such as the network. The [profiler](core/profiler.md) (Ctrl+Shift+P) shows what each mod costs a frame. The [Example Mod](https://github.com/StoneForgeTeam/ExampleMod) shows most of the API in one mod.
* **How it reaches into the game:** [How GML maps to C# code](gml/overview.md): values, instances, calling the game's scripts and built-ins, and hooking its scripts and events.
* **Adding content:** [assets](content/assets.md) (your own sprites, sounds and fonts, and replacing the game's), [items](content/items.md), [buffs](content/buffs.md), [skills](content/skills.md), [damage](content/combat.md), [effects](content/fx.md) and [game objects](content/game-objects.md).
* **UI:** [screens and elements](ui/screens-and-elements.md), [windows](ui/windows.md), [drawing](ui/drawing.md), [dialogs](ui/dialogs.md), [the main menu](ui/main-menu.md), [the Esc menu](ui/esc-menu.md), [right-click menus](ui/context-menus.md), [NPC dialogues](ui/npc-dialogues.md).
* **The world:** [the player](world/player.md), [units and turns](world/units.md), [time and the world map](world/time-and-map.md), [rooms and saves](world/rooms-and-saves.md), [locations and ground items](world/locations-and-items.md), [inventory and containers](world/inventory-and-containers.md), [loot tables](world/loot-tables.md), [custom quests and contracts](world/quests-and-contracts.md), [character looks](world/character-look.md).
* **Working on StoneForge itself:** [Building and testing](development/building-and-testing.md), the [developer host](development/developer-host.md), [crash reports](development/crash-reports.md) and the [repository layout](development/repositories.md).

## Repositories

| Repository | Contents |
|---|---|
| [StoneForge](https://github.com/StoneForgeTeam/StoneForge) | The loader, API, native bridge, patcher, generators, tests and build tooling |
| [ExampleMod](https://github.com/StoneForgeTeam/ExampleMod) | The sample mod |
| [StoneForgeDocs](https://github.com/StoneForgeTeam/StoneForgeDocs) | This documentation |
