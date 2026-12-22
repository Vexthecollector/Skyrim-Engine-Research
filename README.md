# Skyrim Engine Research

A searchable collection of Skyrim Special Edition engine investigations for mod authors. Each report connects an in-game symptom to a reproducible test and the engine functions involved.

## Investigations

| Question | Finding | Tested runtime |
|---|---|---|
| [Why do follower buffs disappear during travel?](Engine/Magic/Effect-Persistence.md) | The actor unload path forces a dispel of remaining effects. Followers that stayed loaded kept their buffs, even on the same trip. | Steam 1.6.1170 |
| [Why can a poison fail after a weakness enchantment?](Engine/Magic/Weakness-Ordering.md) | WEEP distinguishes effect submission from activation and separates refresh handling from first-hit amplification. | Steam 1.6.1170 |
| [Which ammunition row did the game consume?](Engine/Inventory/Ammo-Stacks.md) | APEX tracks the equipped mixture, projectile poison and inventory debit separately. | Steam 1.6.1170 |
| [How do crafting bonuses combine?](Engine/Crafting/Alchemy-Multipliers.md) | A worked AlchemyTrace example compares three ways to combine bonuses while preserving a conversion factor. | Steam 1.6.1170 |
| [Why are retort recipes hidden?](Engine/Crafting/Recipe-Counts.md) | SCIE can expose stored ingredients while a recipe condition still checks the carried inventory. | Steam 1.6.1170 |
| [Why does airship travel cost a Travel Pack?](Engine/Travel/Dev-Aveza.md) | The Dev Aveza can enter Journeyman’s ordinary map path. The charge can persist separately from travel permission. | Steam 1.6.1170 and 1.7.104 |

## Find a function

Search the [function index](Functions.md) by Address Library ID, executable offset or class name. For example, a trace containing `SkyrimSE.exe+5C288C` leads to the call inside function `34511`. The return address and the instruction that made the call differ by five bytes in this case.

## Reading the evidence

- **Verified** means the runtime trace and inspected code agree.
- **Observed** means a test produced the result under the documented conditions.
- **Inferred** means the code suggests an explanation that still needs a controlled test.
- **Open** identifies a question that the evidence does not settle.
- **Ruled out** records a proposed explanation contradicted by a test, within that test’s scope.

Offsets apply to the specified executable. Descriptive function names and pseudocode are reconstructions. Treat them as research notes when choosing hook sites.

[Contribute a finding or replication](CONTRIBUTING.md)
