# Traders

`Traders` works with the game's traders: the merchants, smiths and innkeepers the player trades with, and a mod's own [NPCs](unit-types.md). A mod can put its items in their stock, change their prices, decide what they'll buy, and react to the player's trades.

```csharp
public void Load(ModContext context)
{
    var blade = context.Items.Add(new ExampleBlade());

    // Every smith sells two of them each time they restock.
    context.Traders.Sell(blade, count: 2, at: t => t.ObjectName.Contains("smith"));
    // Everyone sells wine.
    context.Traders.Sell("wine", count: 3);

    context.Traders.OnPrices(t => t.SellingPrices *= 0.9);    // everything 10% cheaper
    context.Traders.OnBought(e => context.Log($"Bought from {e.Trader.Name} for {e.Price}"));
}
```

## Stock

`Sell` adds an item to traders' stock each time they restock. The game restocks each trader every few days, and the new stock is made when the trade window next opens. Your items then work like the game's: they're saved with the trader, sold at its prices, and gone once bought.

- **Items** are named as [`Items.Give`](items.md) names them: a weapon or armour by its name in the game's tables (`"Drifter Sword"`), or a mod's by its ID; one of the game's other items by its `o_inv_` object's name less `o_inv_` (`"wine"`). You can also pass a `ModItem` or a `Consumable` directly.
- **`at`** picks the traders (by default, every one). `t.IdName` is how the game keeps a trader's stock (`"osbrook_merchant"`), and `t.ObjectName` is its object (`"o_npc_merchant_osbrook"`).
- **`quality`** works as in `Items.Give`: rolled by default, as loot is.

## Prices

`OnPrices` runs each time the game works out a trader's prices, as its trade window opens. Change them there:

| `Trader` | |
|---|---|
| `SellingPrices` | Its multiplier on the prices of what it sells (1 is the game's own). |
| `BuyingPrices` | Its multiplier on what it pays for what the player sells it. |

The game works both out again every time the window opens, from the settlement, the player's reputation and their perks. A change made outside `OnPrices` therefore doesn't last.

## What a trader buys

`Buys` decides whether a trader will buy an item from the player. It's passed a `TradeOffer`: its `Trader` and `Item`. Return true or false, or null to leave it to the game. By default a trader buys what its trade covers: its categories, tiers and quality.

```csharp
// The Osbrook smith buys anything the player offers; everyone else as the game decides.
context.Traders.Buys(offer => offer.Trader.IdName == "osbrook_smith" ? true : null);
```

## Trades

`OnBought` and `OnSold` run as the player buys an item from a trader or sells one to them. Each passes a `TradeEvent`: its `Trader`, its `Item`, and its `Price`, the gold that changed hands. A trade the game refuses, for example for lack of gold, isn't reported.

## The trader and its window

| `Trader` | |
|---|---|
| `Npc`, `Name` | The NPC, and its name as shown. |
| `IdName`, `ObjectName` | Its name in the game's data, and its object's name. |
| `IsOpen` | Whether its trade window is open now. |
| `Stock` | What it has for sale while its window is open: item instances, each with its `data` map and its `price`. |
| `Gold` | The gold it has to pay with. It can be set only while its window is open, because it's kept with its stock. |

| `Traders` / `context.Traders` | |
|---|---|
| `Open` | The trader whose window is open (null: none). |
| `Of(npc)` | An NPC as a trader. |
| `OpenTrade(npc)`, `CloseTrade()` | Opens trading with an NPC, as its Trade option does; closes the window, as its close button does. |
| `Sell(...)`, `OnPrices`, `Buys`, `OnBought`, `OnSold` | As above. Each goes with your mod, and returns an `IDisposable` that removes just that one. |

A mod's NPC (`ModNpc`) trades like a village peasant: it sells what you `Sell` it and buys what peasants buy. Open trading from your dialogue with `OpenTrade(npc)`.
