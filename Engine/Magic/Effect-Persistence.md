# Active effect persistence during actor unload

When Skyrim fully unloads an actor through the cleanup path described here, it calls `ActiveEffect::Dispel(true)` on every remaining non-null effect in the actor’s list. Temporary buffs can disappear long before their timers expire. A cell detach event alone does not establish that the actor unloaded.

## Technical explanation

On Steam 1.6.1170, actor cleanup first processes spell-specific removal, then walks the remaining active effects. The following descriptions come from disassembly and runtime traces. Offsets are relative to the loaded SkyrimSE.exe image.

| Address Library ID | Offset | Observed role |
|---|---|---|
| 37622 | `+682AB2`, `+682B1E` | Parent cleanup calls 38754 first, then 34511 with the second argument zero. |
| 38754 | `+6C3720` | Earlier spell cleanup. The powerofthree dispel hook is at `+6C3851`. |
| 34511 | `+5C2840` | Iterates the active-effect list and calls Dispel(true) on every non-null entry. |
| 34061 | `+5AC880` | ActiveEffect::Dispel. Already-dispelled effects return early. |
| 38753 | `+6C3560` | Reapplies permanent magic. The powerofthree apply hook is at `+6C3675`. |

The call to Dispel is at **+5C2887**. EffectTrace reports **+5C288C**, the return address. The same distinction applies to the parent call at +682B1E and its return address +682B23.

### Removal stack, innermost frame first

    ActiveEffect::Dispel(force=true)
    SkyrimSE.exe+5C288C
    SkyrimSE.exe+682B23
    SkyrimSE.exe+675FB7
    SkyrimSE.exe+77785E

### Reconstructed logic of function 34511

    for each non-null effect in target.GetActiveEffectList()
        if secondArgument
            effect.flags |= 0x80000000
        effect.Dispel(true)

The second argument controls an extra flag, not whether the dispel is forced. The loop performs no filtering by caster, duration, friendliness, source form or follower status. Five direct calls to 34511 were found in the scanned code at +2EC9E8, +65E759, +676031, +682B1E and +68311F. Only the +682B1E path was established for these losses.

### Permanent magic and temporary effects

An actor’s list of added spells and its current active effects serve different purposes. Permanent magic can be reapplied from spell records on load. A timed buff cast by another actor need not have an entry in the recipient’s added spells. Its source form can remain registered after the active instance has been dispelled.

## Implications for mod authors

Correlate the unload event, forced dispel and subsequent load for each actor separately. Companions taking the same trip can follow different cleanup paths. Check the effect list again after the actor returns. An unavailable actor and a loaded actor with a missing buff are distinct observations.

Several engine paths call the same cleanup loop. Suppressing it globally would also change unrelated calls. Any attempt to restore temporary effects must account for elapsed travel time, legitimate dispels and effects already reapplied by the engine.

## Supporting evidence

Skyrim SE 1.6.1170 on Steam with EffectTrace 0.1.1. Two followers (Remiel and Skitters) received potion effects from Administer Potions 4.1. A tamed Chaurus Reaper received a shield spell from Fury. The player retained the same potion effects as a control for elapsed travel time.

### Comparisons across transitions

| Test | Observation |
|---|---|
| Restart and reload in the same cabin | The tester reported that the buffs survived. This was a separate save-loading control. |
| Dev Aveza transition | All three actors unloaded. Remiel and Skitters lost their potions. The Reaper lost Shield Companions with 408.46 seconds left. The Reaper also required manual summoning, so this test alone did not isolate the ship. |
| Enter the Winking Skeever | All three detached from the cell without an observed object unload. Both followers kept both potions. The Reaper kept Shield Companions. |
| Fast travel within Solitude | The Reaper unloaded at 15:35:38.909. Shield Companions was forcibly dispelled 3 ms later with 139.11 seconds left. Remiel and Skitters kept both potions. |
| Fast travel to Dragon Bridge | All three unloaded. The engine forcibly dispelled both potions on Remiel and Skitters within 10 ms of their respective unload events. The Reaper had already lost its shield. |

### Remaining duration at Dragon Bridge

Times are local timestamps from one test session. FFxxxxxx represents a save-specific crafted item. Values are seconds remaining.

| Source | Base effect | Remiel at dispel | Skitters at dispel | Player after travel |
|---|---|---:|---:|---:|
| Crafted Fortify Health `FFxxxxxx` | `0003EAF3` | 3472.94 | 3472.94 | 2960.50 |
| Grand Fortify Magicka `000FF9FD` | `0003EAF8` | 3465.28 | 3465.28 | 2952.83 |

Both potions originally lasted 3510 seconds. The distinct base effects rule out competition between two versions of the same buff in this test. The crafted source still resolved after reload. The predefined potion and Fury's spell also disappeared, so an FF form is neither necessary nor sufficient to explain the losses.

Early tests suggested that legacy EquipItem survived while CastPotion failed. They did not control for actual object unload. A matched unload test is still needed before treating legacy mode as a workaround. Legacy mode also lost the player's extended duration.

### Interaction with added-spell restoration

Both bCastAddedSpellsOnLoad and bCastNoDeathDispelSpellsOnLoad were true. Both added-spell hooks resolved into po3_Tweaks.dll in the running process.

[ReapplySpellsOnLoad.cpp](https://github.com/powerof3/po3-Tweaks/blob/master/src/Fixes/ReapplySpellsOnLoad.cpp) iterates the actor's addedSpells collection and uses PermanentMagicFunctor. Its cleanup explicitly checks IsPermanent(). A timed potion or a shield cast on a follower is an active effect, not a permanent addition to that collection. The separate no-death-dispel fix concerns dead actors.

### Reproduction

1. On a disposable save, give two followers distinct long-duration buffs. This test used Mass Administer Mixture with ADMP_GLOB_UseLegacy set to 0, a crafted Fortify Health potion and a predefined Fortify Magicka potion. Cast Fury’s Shield Companions on a tamed animal as a separate spell control.
2. Record the affected actors, effect sources, remaining durations and active-effect instance addresses. Keep a player effect as a travel-time control.
3. Try an ordinary interior door, a short trip and a distant trip. Record cell detach and object unload separately for **each** actor. Destination alone cannot predict whether an actor unloads.
4. Observe ActiveEffect::Dispel calls with their force argument and stack. After the actors return, compare the effects and check whether each crafted source form still resolves. Distinguish a missing actor from a loaded actor with a missing buff.

## Limitations

The cleanup loop and forced dispels were verified in the tested runtime. The travel results were observed on a modded setup. Other builds and unmodified gameplay have not been independently tested.

An earlier logger keyed effects by target and UID. Several simultaneous effects shared UID zero, hiding entries. EffectTrace 0.1.1 also recorded the instance address. An address can be reused after destruction. A missing snapshot alone does not demonstrate a dispel.

The next useful comparison is legacy consumption versus externally cast potions with an actual object unload verified in both runs. Another open question is whether native active-effect serialization can preserve a timed buff through this lifecycle.

[Function index](../../Functions.md#follower-effect-persistence) · [Research index](../../README.md)
