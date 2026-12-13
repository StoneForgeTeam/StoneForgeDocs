# Assets: sprites, sounds and fonts

A mod's pictures, sounds and fonts go in its `Assets` folder. A mod can load its own, and replace the game's own sprites and sounds with them (since 0.9.18). Paths are relative to `Assets`.

```
mods\MyMod\Assets
  icon.png                    the mod's icon in the Mods window
  spark.png                   your own pictures: context.LoadSprite("spark.png")
  Sounds\click.ogg            your own sounds: context.Assets.Sound("click")
  Fonts\Title.ttf             fonts: context.Assets.Font("Fonts/Title.ttf", 12)
  Replace\Sprites\s_inv_sword.png   replaces the game's sprite s_inv_sword
  Replace\Sounds\snd_door_open.ogg  replaces the game's sound snd_door_open
```

Everything a mod loads or replaces is owned by it: when it's switched off (or [hot reloaded](../modding/hot-reload.md)), its sounds and fonts are released, and the game's own sprites and sounds come back.

## Your own pictures and sounds

```csharp
int icon = context.LoadSprite("icon.png");                       // Assets\icon.png
int strip = context.LoadSprite("fx/spark.png", frames: 6);       // 6 frames side by side
int music = context.LoadSound("theme.ogg");                      // an OGG stream
int click = context.Assets.Sound("click");                       // Assets\Sounds\click.ogg
```

`LoadSprite` and `LoadSound` take a path; `Assets.Sound(name)` takes a sound in `Assets\Sounds` by its name, loaded the first time it's asked for. All return `-1` if the file is missing or can't be loaded. A path outside the mod's `Assets` folder throws. Play a sound with the game's audio functions: `Game.CallBuiltin("audio_play_sound", click, 1, false)`.

Loading the same sprite again (the same path, frames and origin) gives the same sprite. It's retired when the mod unloads - don't delete it yourself - and when the mod loads again, its ID is reused with the picture read from the file again. So an edited picture shows in what already holds the sprite, such as an item lying on the ground.

## Replacing the game's sprites

Put a PNG named as the game's sprite in `Assets\Replace\Sprites`: `s_inv_sword.png` replaces `s_inv_sword`. It's applied as the mod loads, while the game runs, on both branches, with no repatching. Everything that draws that sprite - objects, the game's UI - shows the new picture at once.

The picture is a strip of the game sprite's frames side by side, as many as it has, and keeps the game's origin. A file that doesn't fit (no sprite of that name, or the wrong width) is skipped, and the log says why. Or, from code:

```csharp
context.Assets.ReplaceSprite("s_inv_sword", "swords/new_sword.png");             // as many frames as the game's
context.Assets.ReplaceSprite("s_fx_spark", "spark.png", frames: 4, xOrigin: 8, yOrigin: 8);
```

`ReplaceSprite` returns the game sprite's ID, or `-1` if the picture is missing. It throws if there's no sprite of that name, or if the picture's width isn't a whole number of frames.

When the mod is switched off, the game's picture comes back. Two mods can replace the same sprite: the one replaced last shows, and they unwind in whatever order they're switched off. A mod can't replace again a sprite another mod has replaced over its own.

## Replacing the game's sounds

Put the sound, named as the game's, in `Assets\Replace\Sounds`: `snd_door_open.ogg` replaces `snd_door_open`. Almost all of the game's sounds are in its audio group files rather than `data.win`, so these are written in by the patcher as the game starts: **adding, changing or removing one needs a restart**.

| | |
|---|---|
| Format | OGG for the game's compressed sounds (most of them), WAV for its uncompressed ones. The patch log says when one is the wrong kind. |
| Originals | Kept in `dotnet\msl-audio-base`, and put back when the file or the mod goes, or StoneForge is uninstalled. |
| Two mods replacing one sound | The one loaded later wins, and the log says so. |
| Switched off | A mod switched off in the Mods window isn't included. |

## Fonts

```csharp
int title = context.Assets.Font("Fonts/Title.ttf", 12);                    // a .ttf or .otf, at 12 points
int runes = context.Assets.SpriteFont("Fonts/runes.png", "ABCDEFGH");       // a pixel font: a strip of glyphs

Game.CallBuiltin("draw_set_font", title);
Draw.PlainText(x, y, "Hello", colour);      // PlainText draws in the font set
```

| | |
|---|---|
| `Font(path, size, bold, italic, firstChar, lastChar)` | A TrueType or OpenType font. Glyphs `firstChar` to `lastChar` are made: 32 to 255 (Latin) by default, so widen it for other writing. |
| `SpriteFont(path, glyphs, proportional, separation)` | A font from a picture of glyphs side by side, in the order of `glyphs`. |

Both return `-1` if the file is missing, and the font is released when the mod is switched off.

## Not supported: shaders

On Windows the game runs shaders compiled for Direct3D, which only GameMaker's own shader compiler makes. Mods can't add or replace shaders.
