# Skyrim Engine Research

Reference notes on Skyrim Special Edition engine behaviour for mod authors. Each report explains a mechanism, its implications for development, and the evidence behind it.

## Engine behaviour

| Topic | Finding |
|---|---|
| [Magic effect processing order](Engine/Magic/Weakness-Ordering.md) | Skyrim can check resistance after accepting a replacement weakness but before the new modifier takes effect. During that interval the previous modifier may already have expired or been removed. |
| [Active effect persistence](Engine/Magic/Effect-Persistence.md) | During actor unload, Skyrim calls `Dispel(true)` on each remaining active effect. Temporary buffs can disappear even with time left on their timers. Cell detachment alone does not imply an unload. |
| [Alchemy magnitude calculation](Engine/Crafting/Alchemy-Multipliers.md) | Multiplicative perk entries act on the running magnitude, so their bonuses compound. Two successive 15% increases yield a 32.25% increase. |
| [Ammunition stack identity](Engine/Inventory/Ammo-Stacks.md) | Several stacks can share one ammunition FormID. `ExtraWorn` marks the equipped stack on its `ExtraDataList`. The base form’s inventory count covers all variants. |

## Reference and scope

The [function index](Functions.md) maps Address Library IDs to executable offsets and related findings. For example, `SkyrimSE.exe+5C288C` is the return address of a call inside function 34511.

The reports cover **Skyrim SE 1.6.1170 on Steam** with mods installed. Each identifies which behaviour the engine exposed, which inputs came from mods, and what remains unverified. Check addresses and behaviour independently before applying them to another runtime.

[Contribute research or report a counterexample](CONTRIBUTING.md)
