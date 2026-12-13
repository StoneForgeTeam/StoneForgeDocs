# Hot reload

While you work on a mod, StoneForge can reload it as you save its files, without restarting the game or reloading your save (since 0.9.18).

<video controls muted playsinline preload="metadata" poster="../assets/videos/hot-reload-demo.jpg" width="100%">
  <source src="../assets/videos/hot-reload-demo.mp4" type="video/mp4">
  <a href="../assets/videos/hot-reload-demo.mp4"><img src="../assets/videos/hot-reload-demo.jpg" alt="Hot reload demo"></a>
</video>

*In a running save, a mod's C# is edited five times: each save recolours or resizes one more character (the cat, the innkeeper, his wife, Verren, then the player), and the action log says it reloaded.*

## Turning it on

Hot reload is off by default. Turn it on in `<Stoneshard>\dotnet\stoneforge.json`, making the file if it isn't there:

```json
{
  "hotReload": true
}
```

Start the game. `dotnet\bridge.log` says `Hot reload on` once the mods have loaded.

## What happens when you save

Change a file in a C# mod's folder and save it. Once the folder has been quiet for a moment (400 ms, so an editor saving several files counts once), StoneForge:

1. compiles the mod again in the background, while the game and the old version keep running;
2. if it compiles: switches the old version off and the new one on. The old one's `Unload` runs, and everything it registered is taken back, as when it's switched off in the Mods window. Then the new one's `Load` runs, in the game as it is: in the main menu or in the middle of a save. Mods that require it are switched off and back on with it;
3. if it doesn't compile: keeps the old version running, and writes the errors, with their file and line, to `dotnet\bridge.log`.

Either way, the game's action log says what happened: `[Hot reload] My Mod reloaded`, or `[Hot reload] My Mod: doesn't compile - kept as it was (see the log)`. A reload takes a few tens of milliseconds once compiled.

A mod that's switched on but didn't compile when the game started is loaded as soon as you fix it.

## What it picks up

| | |
|---|---|
| Your `.cs` files | Compiled again. |
| `mod.json` | Read again: its name, version, requires and so on. Changing its `id` needs a restart. |
| `Assets` | Everything the new version loads is read from disk again. An edited picture shows its new pixels, even in what already holds its sprite (an item on the ground), and new files are there for your code to load. Every `Assets\Replace\Sprites` picture is applied again: add, edit or delete one and the game's sprite changes. See [Assets](../content/assets.md). |
| `Localization` | Read again. |

Not picked up: `bin`, `obj`, `.git` and `.vs`, editors' temporary files, and changes outside the mods folder.

## What needs a restart

Hot reload swaps a mod's C# and its assets. What StoneForge patches into the game's data as it starts isn't changed until the next start:

* script hooks a mod newly declares (`[assembly: HookScript(...)]`);
* the mod's own GML (its `GML` folder);
* new game objects baked into the game data;
* replaced game sounds (`Assets\Replace\Sounds`);
* [MSL mods](../getting-started/msl-mods.md).

## What carries over

Each reload starts the mod fresh: a new instance of your mod class, so its fields and static values start again, its timers and its UI are made again. What's kept is what the game keeps: the game's own variables, [ModData](../core/mod-context.md#values-of-your-own-moddata) on instances, items and the save data, and [settings](../core/settings.md).

Write `Unload` so it puts back what your mod changed in the game itself - a colour or size you set on a unit, say. What StoneForge registered for you (hooks, UI, items, sprites, sounds) is taken back without it.

{% hint style="info" %}
`Load` can run in the middle of a save after a reload, not only as the game starts. If your mod changes the units or instances there are, change the ones already there in `Load` too, not only those the game makes later.
{% endhint %}

## Leaving it on

Hot reload is for working on mods. It watches the mods folder and compiles in the background, so leave it off for playing: delete the line, or set it to `false`.
