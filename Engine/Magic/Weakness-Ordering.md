# When does a weakness affect damage on the same hit?

**WEEP · Weakness and Enchantment Effect Processing · Steam 1.6.1170**

A resistance value sampled after an attack can differ from the value used to resolve its poison. In the Dwarven Sphere test the target showed 50 poison resistance after a hit, yet repeated applications of a damaging poison failed. A persistent 50-point reduction allowed damage at the same displayed resistance.

## What distinguished the two cases

| Test | Result |
|---|---|
| Summermyst weapon weakness plus poisoned ammunition | The target could show 50 after the hit without suffering the expected damage. |
| Poisoned melee weapon with the weakness enchantment | The symptom also occurred without the ammunition plugin. |
| Independent reduction already present at impact | Poison could affect the automaton. This rules out unconditional racial immunity in this test. |
| WEEP ordering enabled | The Sphere took poison damage on the first hit and on repeated attacks. |

**Inferred mechanism.** Refreshing a weakness can remove the previous modifier before the new instance starts. A resistance check in that interval can see the full 100. A console reading after both operations cannot prove the intermediate value. Compare the temporary and permanent components as well as the total. Stacking the control reduction with an active weakness changes the comparison.

## What the implementation changes

WEEP tracks dependent effects within an attack. It distinguishes a weapon weakness, a weakness delivered by the poison, and other effects that depend on the affected resistances. It identifies detrimental Peak Value Modifier effects on resistance actor values 40–44. This filter describes WEEP’s scope, not every possible debuff a mod can implement.

1. Process the weapon weakness. Record accepted instances and any relevant resistance increase when an old weakness is removed.
2. Hold dependent poison weaknesses until the native submission finishes and tracked instances start, are suppressed or are removed.
3. Resolve dependent damage after the relevant stages settle. A weakness resisted by the target cannot be assumed to have lowered resistance.

The important distinction is between **submission** and **activation**. A fixed delay cannot tell whether an effect started or was rejected. The barrier waits only for accepted instances and releases a batch once. The refresh-only option separates repairing a replacement gap from deliberately granting same-hit amplification on a first application.

## Reproduction and limits

Use the same target, poison and difficulty throughout. Check for poison damage over time separately from the physical hit. Compare an unenchanted weapon, a fresh weakness, a refresh before expiry and a persistent resistance reduction without the enchantment. Reset between trials. To isolate ordering within a mixture, also test one containing both weakness and damage against a susceptible target.

**Simulation.** The C++ replay covered reversed effect order, suppressed and removed effects, cancellation, stale work after a load, and a target unloading before dispatch. It does not establish how every enchantment mod resolves a hit. The vanilla-only case remains open.

**Lookup.** The melee call is at `+6BAA04`, the projectile entry at `+7C97A0`. Other relevant callbacks are MagicTarget slots 1, 8 and 9 and PeakValueModifierEffect slots 0x14, 2 and 5. [Function index](../../Functions.md)
