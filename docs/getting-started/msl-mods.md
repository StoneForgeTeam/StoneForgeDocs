# MSL mods (.sml)

StoneForge runs [ModShardLauncher](https://github.com/ModShardTeam/ModShardLauncher) (MSL) mods alongside its own, since 0.8.0. You don't need to install MSL: StoneForge bundles its patching code.

{% hint style="warning" %}
**MSL mods work only on the VM modbranch**, as GML does. See [Native and VM branches](game-branches.md).
{% endhint %}

## Installing an MSL mod

1. Put the `.sml` file directly in `<Stoneshard>\mods` (not in a subfolder).
2. Start the game.

Packages are **enabled by default**. They appear in the Mods window marked `[MSL]`, with their name, author, version and description, and a warning that they run unrestricted code. To switch one off, untick **Enabled**: it takes effect the next time the game starts.

{% hint style="danger" %}
**Only install `.sml` packages you trust.** An MSL mod runs C# of its own while it patches the game, which StoneForge's C# mod checks don't cover. Since 0.9.18 it runs in [StoneForge's MSL sandbox](#the-msl-sandbox), which keeps it from writing your files or starting programs, but it can still read your files and use the network.
{% endhint %}

## How it works

When the game starts, StoneForge's patcher prepares the game data:

1. It starts from the preserved, unpatched game data (`dotnet\data_base.win`).
2. The bundled MSL 0.13.2.0 helper (and [MSL Enhanced](#msl-enhanced), for packages that need it) applies the enabled packages, in filename order (or the order you set in [`msl-runtime.json`](#msl-runtimejson)), in the [MSL sandbox](#the-msl-sandbox).
3. StoneForge applies its own patches on top.

The result is kept until something changes. MSL's own result is also kept on its own, in `dotnet\msl-cache`: while the MSL packages, their order and the game stay the same, a change on StoneForge's side (a C# mod's hooks, a StoneForge update) rebuilds the game data from it without running MSL again. Standard MSL decompiles with one context per mod, as MSL Enhanced does, so each script the patches meet is decompiled once per mod rather than once for every function. Patching katana and StealthMode went from about 14 minutes to 2. There's no fixed time limit: large packages can take an hour, so it keeps going while the helper is working (writing output or using the CPU), showing the time taken, and stops only if it makes no progress for five minutes. Closing the patch console ends the helper too. Adding, changing, disabling or removing a package rebuilds the game data from the preserved base on the next start. A console window shows the helper's progress while it works.

- **No hot reload.** Unlike StoneForge's C# mods (see [Hot reload](../modding/hot-reload.md)), MSL packages only change at a restart.
- **Order matters.** Packages load in filename order (or [`msl-runtime.json`](#msl-runtimejson)'s), and later ones win where they change the same thing. A package's page in the Mods window shows its place: "Loads 2nd of 3: mods loaded later win".
- **File names identify packages.** Renaming a disabled package makes it a new, enabled one.
- **A failed patch changes nothing.** If the helper fails, the last game data stays in place. Don't assume a changed selection was applied after an error: the log says what went wrong.

## MSL Enhanced

StoneForge also bundles [MSL Enhanced](https://www.nexusmods.com/stoneshard/mods/103?tab=description) by Tbonex28b (1.18, since StoneForge 0.9.18), in `dotnet\msle`. You don't need to install or run Enhanced's launcher. Mods made for 1.18 can use its per-function compile fixes (`FixSelfMethodCalls`, `FixWithBlockMethodCalls` and the rest).

By default (`auto`), StoneForge uses Enhanced for the packages that need it: those using Enhanced's extended resource format, or MSL types and members that regular MSL lacks. The others use regular MSL. With both kinds enabled, the packages run in two passes: those needing Enhanced first, on the game's own data, then the regular ones on that output. Each runs on the data it was written for, and Enhanced lacks some of regular MSL's types. Packages prepared with Enhanced show `[MSLE]` in the Mods window.

Enhanced's own sandbox and `data.win` backups belong to its launcher, which StoneForge doesn't use: StoneForge runs packages in its own sandbox, from its own preserved copy of the game's data.

Enhanced packages can also replace sounds, fonts and shaders outside `data.win`. StoneForge keeps the originals in `dotnet\msl-audio-base` and puts them back when those mods are removed, or when StoneForge is uninstalled: keep that folder. Fonts and shaders go in the game's usual `StoneShard\fonts` and `StoneShard\shaders` folders in AppData.

Packages that replace the same resource don't stop preparation: as with OK in Enhanced's own conflict dialog, the later package's version is used. The conflicts are listed in the patch console and `dotnet\msl-patch.log`. Missing dependencies, load-order errors and patch or import errors do stop it, with details in the log; nothing is changed then. Enhanced's own native-branch (YYC) features and launcher UI aren't supported.

### msl-runtime.json

An optional `dotnet\msl-runtime.json` chooses the runtime and the order packages run in:

```json
{
  "Mode": "auto",
  "EnhancedDirectory": "msle",
  "PackageOrder": ["ShardMaster.sml", "AmbientAnimals.sml"]
}
```

| | |
|---|---|
| `Mode` | `auto` (the default); `enhanced`, all packages on Enhanced in one pass, for packages whose needs `auto` can't see (through reflection, say); or `standard`, regular MSL only, refusing packages that need Enhanced. |
| `EnhancedDirectory` | Where Enhanced is, from `dotnet` (`msle`). It can still name an earlier Enhanced build that StoneForge supports, the September 17, 2026 one. |
| `Sandbox` | `false` turns the [MSL sandbox](#the-msl-sandbox) off, for packages that need more than it allows. On by default. |
| `SandboxMemoryLimitMB` | The sandbox's memory cap, in MB (16384, 16 GB, by default; 512 at least). |
| `DefenderScan` | `true` has Microsoft Defender scan each package before it runs. Off by default. |
| `PackageOrder` | Packages to run first, by file name, in this order. The rest follow in file name order. It doesn't enable a disabled package. |

Everything is optional. Changes take effect at the next start, and the Mods window keeps the file as it is.

## The MSL sandbox

Since 0.9.18 the helper that runs packages' code is confined by Windows while it patches:

* in a job that lets it start no other processes, and caps its memory (16 GB by default);
* with no access to the clipboard or other programs' windows;
* at low integrity, so it can write only its own work folder: not your files, the game's or Windows'.

It can still read files, and it isn't cut off from the network. The patch log says what was applied, as `MSL sandbox: job limits on, low integrity on, Defender scan off`. If Windows won't run the helper at low integrity, patching stops and says why, and the game data isn't touched: set `"Sandbox": false` to run your packages without the sandbox. If only the job limits can't be set, patching goes on without them and the log says so.

If a package needs more, set `"Sandbox": false` in [`msl-runtime.json`](#msl-runtimejson). If the helper reaches the memory cap, patching stops and says to raise `SandboxMemoryLimitMB`. With `"DefenderScan": true`, a package Defender flags stops patching, naming it, and the game data isn't touched.

## Requirements and limits

- The **.NET 10 Windows Desktop Runtime (x64)**, not just the base .NET 10 Runtime: MSL is a WPF program. The installer warns if it's missing, and preparation checks it before running the helper. See [Installation](installation.md#requirements).
- The **VM modbranch**. On the native branch, packages show in the Mods window with an error, and the game data step refuses to apply them: disable them, or switch to the modbranch.
- **Clean base data.** The preserved base must be unpatched modbranch data, not data MSL's own launcher already patched. If it is, StoneForge refuses to apply packages and says so: restore clean modbranch data first.
- **Unsupported:** mods that depend on MSL's launcher window or its scripting server. Other mods work as far as their MSL API and the game version allow: test each with a spare save.

## Troubleshooting

| | |
|---|---|
| `dotnet\msl-patch.log` | The helper's full log for the last preparation. |
| The package's page in the Mods window | Whether it was applied, and why not. "The package changed, but this run still contains its previous patches" means restart to apply it. |

StoneForge's own C# mods and MSL packages can be used together: both load in the same game, and the loading screen and main menu count both.
