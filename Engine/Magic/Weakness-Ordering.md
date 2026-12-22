# A resistance check can fall between two applications of the same weakness

**Observed on Skyrim SE 1.6.1170, Steam.** A Dwarven Sphere showed 50 poison resistance immediately before and after a hit. During that hit, the engine evaluated a damaging poison at 100 resistance and rejected it.

The distinction that matters is **when an effect is accepted versus when its modifier starts**. A successful `MagicTarget::AddTarget` return did not guarantee that the next effect saw the new resistance.

## A refresh, event by event

The table reconstructs one hit from PoisonTrace 0.2.0. All rows refer to the same target. Times are relative to the beginning of the refresh. Within a millisecond, rows follow the recorded callback order. The numbers identify trace events, not engine function IDs.

| Time | Event | Poison resistance | Measurement |
|---|---|---:|---|
| 0 ms | 244, incoming weakness | 50 | The previous weakness is active. |
| 0 ms | 246, previous PeakValueModifierEffect::Finish | 50 → 100 | The previous instance is 1.774 s into a 7.688 s duration. It had time left. |
| 0 ms | 244, replacement added | | One added callback. AddTarget returned true. |
| +1 ms | 275, Damage Health (0003EB42) | 100 | Resistance multiplier 0. AddTarget returned false with no added callback. |
| +5 ms | 278, replacement PeakValueModifierEffect::Start | 100 → 50 | The new modifier is −50. |
| +5 ms | 281, old instance OnRemove begins | | The older instance is identifiable by its elapsed time. |

The old modifier stopped contributing at **Finish**. Waiting for the old instance’s **OnRemove** to identify that point would put it after the replacement had already started in this trace. The measured intervals are observations from one hit, not a required delay.

## Controls

- **First application.** At 15:59:19.498 the poison check returned zero at 100 resistance. At 15:59:19.502 the new weakness finished starting at 50. There was no prior weakness to refresh.
- **Another refresh.** At 15:59:23.152 the earlier effect finished at 100 resistance. The next poison check again returned zero. The first refresh was not an isolated sample.
- **Independent reduction.** With a persistent reduction already in place, the target could take poison damage. This rules out unconditional immunity for that target in this setup.

The weakness and the damage had different resistance checks. The weakness recorded a 0.75 multiplier while the target had 25 magic resistance. That value is not the poison damage multiplier.

## How to reproduce

Equip a weapon with a timed Weakness to Poison enchantment and apply a damaging poison. Hit a resistant target, then repeat before the weakness expires. Record resistance at entry and exit of Start and Finish, during the damage resistance check, and at AddTarget return. Correlate by target, source item, effect and elapsed time. Repeat with a persistent resistance reduction and no weakness enchantment.

The test used Summermyst and a crafted poison during the WEEP investigation. The event order above comes from the diagnostic run. A mod-free reproduction and the ordering for other effect archetypes remain open.

[Function index](../../Functions.md#combat-and-inventory) · [Research index](../../README.md)
