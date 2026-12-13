# Permissions and trusted mods

C# mods run in StoneForge's sandbox: they can't use the network, other programs, or files outside their own folder and the game's (see [Files](mod-context.md#files)). A mod that needs one of those can ask for it in its `mod.json`, and runs only once the player allows it.

There are two ways to ask:

* **Permissions** (since 0.9.18): one or more specific things, while the rest of the sandbox stays.
* **Trusted**: full access, with no sandbox.

Ask for as little as the mod needs. Players are told what each one means, and a short list is easier to say yes to.

## Permissions

```json
{
  "id": "mymod",
  "name": "My Mod",
  "version": "1.0.0",
  "permissions": ["network", "clipboard", "browser"]
}
```

| Permission | Lets the mod use | The Mods window tells the player |
|---|---|---|
| `network` | `context.Web.Get` / `Post` | the internet (it can send and fetch anything online) |
| `clipboard` | `context.Clipboard.Text` | your clipboard (it can read and change what you've copied) |
| `browser` | `context.OpenUrl` | opening web pages in your browser |

An unknown or repeated permission makes the `mod.json` invalid, and the Mods window says why. A mod asking for permissions starts switched off: it runs once the player ticks **Enabled** on its page, which lists what it asks for. Without the permission, each call throws `UnauthorizedAccessException`, naming the permission.

### The web

```csharp
context.Web.Get("https://api.example.com/news", answer =>
{
    if (answer.Ok)
        context.Log(answer.Body);
    else
        context.Log($"Failed: {answer.Status} {answer.Error}");
});

context.Web.Post("https://api.example.com/scores", "{\"score\":10}", answer => { /* ... */ });
```

| | |
|---|---|
| `Get(url, done)` | Fetches `url`. |
| `Post(url, body, done, contentType)` | Sends `body`, JSON unless `contentType` says otherwise. |
| Addresses | `http` and `https` only. |
| Limits | 30 seconds, and 8 MB for an answer. |
| `done` | Called on the game's thread, a frame or so after the answer comes, so it can use the game. Not called if the mod was switched off meanwhile. |

The request runs in the background: the game doesn't wait for it. `WebResponse` has `Status` (the HTTP status, 0 if there was no answer), `Body`, `Error` (`null`, `"timed out"` or why it failed) and `Ok`, true for a 2xx answer.

### The clipboard and the browser

```csharp
string copied = context.Clipboard.Text;        // "" if there's no text
context.Clipboard.Text = "Seed: 12345";         // puts text on the clipboard

context.OpenUrl("https://github.com/StoneForgeTeam/StoneForge");   // in the player's browser
```

`OpenUrl` takes `http` and `https` addresses only.

## Trusted mods

`"trusted": true` asks for full access: the mod's own DLLs, the whole of .NET (networking, threads, files, reflection) and `Game.CallBuiltinUnrestricted`. It has every permission too. It runs only once the player allows it in the Mods window, warned that it can do anything a program on their PC can.

Ask for it only when a mod truly needs it, such as for multiplayer networking. If what you need is the web, the clipboard or opening a page, ask for those permissions instead.

The player allows what the mod asks for at that moment. If an update to the mod later asks for more (another permission, or full access), it's switched off until the player allows it again.
