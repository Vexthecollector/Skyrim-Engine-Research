# Magic effect processing order during resistance checks

`MagicTarget::AddTarget` can accept a weakness before its actor value modifier takes effect. When Skyrim refreshes a weakness, the old modifier can stop affecting resistance before the replacement starts. A damage check in that interval sees the target’s resistance without either modifier.

## Technical explanation

The observed `PeakValueModifierEffect` lifecycle has three distinct points.

1. The previous instance’s `Finish` restores the resistance it had reduced.
2. The replacement generates an added callback and `AddTarget` returns true. A subsequent damage effect can already reach its own resistance check.
3. The replacement’s `Start` applies the reduction. In the recorded refresh, the previous instance’s `OnRemove` began only after this step.

On the first hit there is no previous instance to finish. The interval between acceptance and activation can still affect damage on that hit.

## Implications for mod authors

Measure resistance at the damage check itself. Readings before and after the hit can agree even when the value changes twice during processing. Track the weakness and damage as separate attempts because they may check different resistances.

An added callback alone cannot establish that the modifier is active. The old instance’s removal callback may also arrive too late to identify when the modifier stopped contributing. A fixed delay derived from one trace cannot establish either boundary.

## Supporting evidence

Skyrim SE 1.6.1170 on Steam. A Summermyst weapon enchantment applied a timed Weakness to Poison to a Dwarven Sphere. A crafted poison supplied Damage Health. The weapon refreshed the weakness before its original duration elapsed.

### Recorded refresh

The table reconstructs one hit from PoisonTrace 0.2.0. All rows refer to the same target. Times are relative to the beginning of the refresh. Within a millisecond, rows follow the recorded callback order. The numbers identify trace events, not engine function IDs.

| Time | Event | Poison resistance | Measurement |
|---|---|---:|---|
| 0 ms | 244, incoming weakness | 50 | The previous weakness is active. |
| 0 ms | 246, previous PeakValueModifierEffect::Finish | 50 → 100 | The previous instance had run for only 1.774 of 7.688 seconds. |
| 0 ms | 244, replacement added | | One added callback. AddTarget returned true. |
| +1 ms | 275, Damage Health (0003EB42) | 100 | Resistance multiplier 0. AddTarget returned false with no added callback. |
| +5 ms | 278, replacement PeakValueModifierEffect::Start | 100 → 50 | The new modifier is −50. |
| +5 ms | 281, old instance OnRemove begins | | The older instance is identifiable by its elapsed time. |

The old modifier stopped contributing at **Finish**. Waiting for the old instance’s **OnRemove** to identify that point would put it after the replacement had already started in this trace. The measured intervals are observations from one hit, not a required delay.

### Control observations

- **First application.** At 15:59:19.498 the poison check returned zero at 100 resistance. At 15:59:19.502 the new weakness finished starting at 50. There was no prior weakness to refresh.
- **Another refresh.** At 15:59:23.152 the earlier effect finished at 100 resistance. The next poison check again returned zero. The first refresh was not an isolated sample.
- **Independent reduction.** With a persistent reduction already in place, the target could take poison damage. This rules out unconditional immunity for that target in this setup.

The weakness and the damage had different resistance checks. The weakness recorded a 0.75 multiplier while the target had 25 magic resistance. That value is not the poison damage multiplier.

### Reproduction

Equip a weapon with a timed Weakness to Poison enchantment and apply a damaging poison. Hit a resistant target, then repeat before the weakness expires. Record resistance at entry and exit of Start and Finish, during the damage resistance check, and at AddTarget return. Correlate by target, source item, effect and elapsed time. Repeat with a persistent resistance reduction and no weakness enchantment.

## Limitations

This trace establishes an ordering that can occur with the tested enchantment and poison. It does not establish a fixed interval, a universal order for all hits or the behaviour of other effect archetypes. A mod-free reproduction remains open.

[Function index](../../Functions.md#magic-effect-processing) · [Research index](../../README.md)
