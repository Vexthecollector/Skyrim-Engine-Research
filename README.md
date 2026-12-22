# Skyrim Engine Research

What does Skyrim do between an action and the result a player sees? These notes pair observations from a running game with the engine calls, data structures and controls needed to investigate them.

## Findings

| Question | What the evidence shows |
|---|---|
| [When does a resistance modifier take effect?](Engine/Magic/Weakness-Ordering.md) | During a refresh, poison resistance went from 50 to 100 and back to 50. The poison check fell inside that gap, after the new weakness had been accepted. |
| [Why do follower buffs disappear during travel?](Engine/Magic/Effect-Persistence.md) | On the same trip, the actor that unloaded lost its shield. Two actors that stayed loaded kept their potions. The unload path forced a dispel on every remaining effect it visited. |
| [How do multiple perk entries change an alchemy effect?](Engine/Crafting/Alchemy-Multipliers.md) | Seven consecutive entries modified the same magnitude. Comparing two workstations isolated a factor of 1.25 before the rounded preview. |
| [What identifies an equipped ammunition stack?](Engine/Inventory/Ammo-Stacks.md) | One ammo form can have multiple extra-data rows. The worn row, total count and projectile poison answer different questions. |

## Using the evidence

These investigations used **Skyrim SE 1.6.1170 on Steam with mods installed**. A mod can expose an engine path that is hard to exercise in ordinary gameplay. The reports identify those conditions and distinguish measured events from inferred causes. Results should be checked independently on other builds.

Search the [function index](Functions.md) by Address Library ID or executable offset. For example, a trace containing `SkyrimSE.exe+5C288C` leads to a call inside function `34511`. The trace records the return address, five bytes after the call instruction.

[Contribute a finding or replication](CONTRIBUTING.md)
