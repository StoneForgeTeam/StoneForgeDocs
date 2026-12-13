# Enemies and NPCs

A mod can add its own kinds of unit: enemies and animals (`ModEnemy`) and people to talk to (`ModNpc`). Each starts as one of the game's mob records, with its stats, resistances, faction, skills, loot and look, under its own name. Its constructor changes what it likes.

```csharp
public sealed class FrostWolf : ModEnemy
{
    public FrostWolf() : base("Frost Wolf", basedOn: "Wolf")
    {
        DisplayName = "Frost Wolf";
        Description = "A wolf with ice in its veins.";
        Sprite = "frost_wolf.png";
        SetStat("HP", 90);
        SetStat("Frost_Resistance", 50);
        AddSkill("Lacerate");
        SpawnChance = 0.2;   // one wolf in five the game spawns is one of these
    }

    protected override void OnDied(Instance unit, Instance killer) => Context.Log("A frost wolf fell");
}

public sealed class Hermit : ModNpc
{
    public Hermit() : base("Hermit") => DisplayName = "Old Hermit";
}
```

Add them in `Load`, and make one with `Spawn`:

```csharp
var wolf = context.UnitTypes.Add(new FrostWolf());
var hermit = context.UnitTypes.Add(new Hermit());

Cell next = Units.CellOf(Player.Instance).Offset(3, 0);
Instance one = context.UnitTypes.Spawn(wolf, next);
```

`Spawn` makes nothing until the game has loaded its mob table, which happens on the title screen, and in a room the cell has to be free: the game won't spawn one next to another unit, on a wall or on a tile mark. `Units.NearestFreeCell` finds a free one (see [Units and turns](units.md)).

## How it works

Every type is a row of its own in the game's mob table. The row is a copy of its `BasedOn` record with your `SetStat`s applied. Each unit of it is the game's own object for that record, such as `o_wolf` for a wolf, given your row as it's made. The game's own code reads the row, so the unit's AI, sounds, attacks and faction work the game's way.

- **Records** are the first column of the game's mob table: `"Wolf"`, `"Bandit Thug"`, `"Generic NPC"`, `"RW NPC Club"`. Columns for `SetStat` are the table's headers: `"HP"`, `"XP"`, `"STR"`, `"Hit_Chance"`, `"EVS"`, `"Morale"`, `"Tier"`, `"faction"`, the resistances, and the rest. A column that doesn't exist is logged.
- **NPCs** are a village peasant (`female: true` for a woman) with an NPC record, `"Generic NPC"` by default. They stand about and wander where they're made.
- **Names and descriptions** can be keys in your [translation files](../core/localization.md). They follow the game's language.
- **Pictures**: `Sprite` is a PNG strip in your `Assets` folder, the game unit's frames side by side and lined up as the game's. Copy the game's sprite to start from. `CorpseSprite` is the corpse's picture. Both keep the game sprite's origin.
- **Skills** from `AddSkill` are added beside the record's own, by their name in the game's skill table.

## Talking to an NPC

Give a mod NPC things to say with a dialogue topic that applies only to them (see [NPC dialogues](../ui/npc-dialogues.md)):

```csharp
var talk = context.Dialogues.Add(hermitDialogue);
talk.AddTopic(npc => hermit.Is(npc), _ => "Who are you?");
```

## Spawns, saves and removed mods

- **Natural spawns**: with `SpawnChance` above 0, each time the game spawns its `BasedOn`, such as a place filled with wolves or a pack called in, it may be one of these instead. Units a place is built with, and units loaded from a save, stay what they were.
- **Saving**: a unit is saved with its place, marked with its type, and loads as that type again.
- **Removed mods**: if a unit's mod isn't running, it loads as the game's own (a wolf) and keeps its mark, so it's yours again when the mod comes back. StoneForge remembers every type in `dotnet\mod_units.json`, which keeps the rows in the same place each run. That matters because the game saves a corpse by its row's position.

## The API

| `ModUnit` (both kinds) | |
|---|---|
| `Key`, `Id`, `BasedOn` | Its key in your mod, its full ID (`"yourmod:Frost Wolf"`), and the record it starts as. Don't change the key once players have met one. |
| `DisplayName`, `Description` | What's shown for it: its tooltip, the action log, its corpse. Default: the record's. |
| `Sprite`, `SpriteFrames`, `CorpseSprite` | Its pictures (default: the game unit's). |
| `SetStat(column, value)` | Sets a column of its record. |
| `AddSkill(name)` | Gives each new one a skill. |
| `Is(unit)`, `InRoom` | Whether a unit is one of these; every one in the room now. |
| `OnSpawned(unit)`, `OnLoaded(unit)` | A new one came into play, or one was loaded with its place (each the frame after). |
| `OnDied(unit, killer)` | One died, before it's destroyed. |

| `ModEnemy` | |
|---|---|
| `SpawnChance` | How often one of the game's spawns of its `BasedOn` is one of these (0 to 1, default 0). |

| `ModNpc` | |
|---|---|
| `Female` | A peasant woman, not a man. |

| `UnitTypes` / `context.UnitTypes` | |
|---|---|
| `Add(type)` | Adds a type; returns it. |
| `Spawn(type, cell)` | Makes one on a cell (none if it couldn't be made). |
| `TypeOf(unit)` | Which mod's type a unit is (null: the game's). |
| `Get<T>()`, `All` | A type by its class; every type added. |

{% hint style="info" %}
A type uses its record's game object, so code that checks a unit's object, such as some contracts and bosses, sees the game's unit. Loot is the record's own for now.
{% endhint %}
