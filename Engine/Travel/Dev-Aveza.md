# A map trip can still be scripted travel

**Journeyman 1.2.1 and Legacy of the Dragonborn · Steam 1.6.1170 and 1.7.104**

Selecting a destination at the Dev Aveza helm can enter the ordinary map check. Journeyman then requires a Travel Pack and can consume one even though the journey is being made by airship. There are two separate questions to test. Can the trip begin without a pack? Does a successful trip consume a pack if one is available?

## What worked

The standalone patch uses the helm global in `LegacyoftheDragonborn.esm` (local ID `0F0AD5`). With the helm inactive it delegates to Journeyman’s normal map check. With the helm active and a valid actor it calls Journeyman’s scripted worldspace path to clear a pending pack charge. That call does not initiate a second trip. The patch then delegates to the map check that preceded Journeyman.

The distinction matters when another plugin has already taken the map call. The initial prototype skipped installation in that situation. Preserving the earlier destination allowed the existing map hook to remain in the chain. The implementation checks the destination behind an indirect relay when identifying which module owns a call. It defers final installation until the DataLoaded listeners finish.

## Runtime comparison

| Steam build | Map call, 53095 + 0x328 | Worldspace call, 55457 + 0xA1 |
|---|---|---|
| 1.6.1170 | `+984238` | `+A0BF11` |
| 1.7.104 | `+99B808` | `+A24141` |

The same two relative offsets within their respective functions worked on both tested builds. The executable-relative addresses differ. This is not a compatibility claim for other runtimes or other versions of Journeyman.

## Test matrix

- Try ordinary map travel with and without a pack. Confirm the usual requirements still apply.
- Use the helm with zero packs and with a known pack count. Check the count after arrival.
- Cancel a pending trip, switch travel modes and check that the next journey pays only its own cost.
- Repeat where another restriction denies travel. An exemption from the pack cost should not override unrelated restrictions.

**Observed.** The standalone integration was reported working on both Steam builds with Journeyman 1.2.1. **Simulation.** The local harness separately covered normal travel, helm travel, stale charges, cancellation, denied travel, early reset and relay decoding. The full matrix above was not recorded in game for every build.

The [follower effect investigation](../Magic/Effect-Persistence.md) concerns what happens when actors unload during travel. Exempting an airship journey from pack costs does not control actor unloading.

[Function index](../../Functions.md)
