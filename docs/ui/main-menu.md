# The main menu

`MainMenu` changes the main menu's list of buttons: add your own anywhere in it, move, remove or re-add the game's own, or clear it and build a menu of your own. The in-game [Esc menu](esc-menu.md) works the same way.

```csharp
MainMenu.AddButton(context, "My Mod", window.Open);                   // above Exit
var multiplayer = MainMenu.AddAfter(context, VanillaButton.Play, "Multiplayer", lobby.Open);
MainMenu.AddAfter(context, multiplayer, "Patch Notes", notes.Open);  // below your own
```

Each of your buttons comes back as a `MenuButton`. Keep it to put other buttons before or after it, to change its text, or to take it out:

```csharp
multiplayer.Text = "Multiplayer (3 online)";   // shows at once
multiplayer.Dispose();                         // takes it out
```

A button's text can be a function, so it follows the game's language (see [Localization](../core/localization.md)):

```csharp
MainMenu.AddButton(context, () => context.Localization.Get("menu.options"), window.Open);
MainMenu.AddAfter(context, VanillaButton.Play, () => context.Localization.Get("menu.multiplayer"), lobby.Open);
```

`AddButton`, `AddBefore` and `AddAfter` all take one. Setting `Text` afterwards fixes the text: the button stops following the translations.

## The game's buttons

`VanillaButton` names the game's own buttons, from the main list and its play screens:

`Play`, `Settings`, `Credits`, `Exit`, `Continue`, `NewGame`, `LoadGame`, `Prologue`, `Adventure`, `Back`.

Each does in your menu what it does in the game's - greyed out as the game's is (and `Continue`, with no last save, left out). Their text is the game's, in its language.

## Removing the game's buttons

```csharp
MainMenu.RemoveButton(context, VanillaButton.Credits);
```

Your own buttons are taken out by disposing their `MenuButton`.

## Building a menu of your own

```csharp
MainMenu.ClearButtons(context);
MainMenu.AddButton(context, VanillaButton.Play);
MainMenu.AddButton(context, "Multiplayer", lobby.Open);
MainMenu.AddButton(context, VanillaButton.Settings);
MainMenu.AddButton(context, VanillaButton.Exit);
```

Menus can lead to menus. A button can clear the list and add others, with the game's `Back` to return:

```csharp
MainMenu.AddAfter(context, VanillaButton.Credits, "More", () =>
{
    MainMenu.ClearButtons(context);
    MainMenu.AddButton(context, VanillaButton.Continue);
    MainMenu.AddButton(context, VanillaButton.NewGame);
    MainMenu.AddButton(context, "Load Newest Save", LoadNewest);
    MainMenu.AddButton(context, VanillaButton.Back);   // the main menu as it started
});
```

## Reference

| `MainMenu` | |
|---|---|
| `AddButton(context, text, onClick)` | Your button, above Exit (or last). Returns its `MenuButton`. |
| `AddBefore(context, anchor, text, onClick)` | Just above a button. Returns its `MenuButton`. |
| `AddAfter(context, anchor, text, onClick)` | Just below a button. Returns its `MenuButton`. |
| `AddButton(context, VanillaButton)`, `AddBefore(context, anchor, VanillaButton)`, `AddAfter(...)` | One of the game's buttons, back in, or moved if it's already there. |
| `RemoveButton(context, VanillaButton)` | Take one of the game's buttons out. |
| `ClearButtons(context)` | Empty the menu: the game's buttons and every mod's added so far. |
| `RestoreButtons(context)` | The menu as it was when the game started, with what every mod did while it loaded. |
| `UndoChanges(context)` | Undo just this mod's changes since it loaded (other mods' stay): for a change a mod makes for a while. |

An **anchor** is a `VanillaButton`, or a `MenuButton` that `MainMenu` gave back. Buttons aren't found by their text. If the anchor isn't in the menu, the new button goes above Exit (or last).

| `MenuButton` | |
|---|---|
| `Text` | The text shown on it. Setting it shows the new text at once; a button added with translated text then keeps this text. |
| `Dispose()` | Takes it out of the menu. Doing it again does nothing. |

The menu is laid out from every loaded mod's calls in the order they were made (mods load in folder order), and shows a change at once. A mod switched off takes what it did with it: its buttons go, and what it cleared comes back.
