# Compatibility and versions

StoneForge uses [semantic versioning](https://semver.org) from 1.0.0. This page says what that promises a mod.

## Within 1.x

A mod written for StoneForge 1.0 keeps compiling and working on every later 1.x:

* **Patch releases** (1.0.1) only fix things.
* **Minor releases** (1.1.0) add things. They don't remove or change what's there.
* **Major releases** (2.0.0) can change the API. The auto-updater announces them instead of installing them, so players update their mods first.

A mod says the oldest StoneForge it needs in `mod.json` (`"stoneforge": "1.0.0"`; see [Writing a mod](writing-a-mod.md)). An older StoneForge doesn't load it, and says why.

## What the promise covers

It covers the public types and members of `StoneForge.API` that are documented here, and their documented behaviour.

It doesn't cover:

* **Experimental APIs.** Newer parts of the API are marked `[Experimental]` (see [below](#experimental-apis)). They can change in a minor release while they settle.
* **The game's own code.** Generated classes (`Scripts`, `GameItems`, `GameSkills`, game object names) follow the game: a Stoneshard update can rename or remove what they name. StoneForge 1.0 is tested with Stoneshard 0.9.4.25.
* **Anything internal.** Code in `StoneForge.Loader`, the patcher, and anything reached through reflection.
* **GML.** A mod's own GML runs in the game's code, so it can break with a game update.

## Saves

Saves made with a mod keep loading after it's removed: its items, consumables and units are removed or loaded as the game's own where they turn up. See [Rooms and saves](../world/rooms-and-saves.md).

## Experimental APIs

These are marked `[Experimental("SF0001")]`:

* Dialogue: `Dialogues`, `DialogueDefinition`, `[DialogOption]`, `[DialogCondition]` and the rest of `StoneForge` dialogue types
* Your own units: `UnitTypes`, `ModUnit`, `ModEnemy`, `ModNpc`
* `Traders`, `Trader`
* Your own quests and contracts: `Quests.Add`, `Contracts.Add`, `CustomQuest`, `CustomContractType`
* `Units`' turn and grid helpers: `CanTake`, `Move`, `NearestFreeCell`, `EndTurn`, `TurnsCount`, `RemoveFromTurns`, `ReturnToTurns`, `SetRecord`
* `UnitEffects`, `CharacterLook`, `CharacterSprites`
* `ContextMenus`, `Localization.Bind`
* `Fx`, `Visual`, `Blackout`, `GameDialogs`
* The larger UI controls: `UIWindow`, `UITabStrip`, `UITab`, `UIScrollArea`, `UIScrollList`, `UIDropdown`, `UITextBox`
* `Profiler`, `GmlScripts`
* `context.Web`, `context.Clipboard`, `context.OpenUrl`
* `Instance.IsCulled`, `Instance.IsGone`
* `Steam`

In your editor, using one is an error (`SF0001`) until your mod's project opts in:

```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);SF0001</NoWarn>
</PropertyGroup>
```

The game itself compiles mods with them allowed, so a mod that uses them always loads. The code generated for [your own GML](gml-bindings.md) doesn't count as using them.
