# Skyrim SE function index

Steam 1.6.1170 · AE Address Library

**Entry** is the start of the function for the given ID, expressed as a hexadecimal offset from the loaded `SkyrimSE.exe` base. **Sites** are locations inside that function. A stack trace typically records the return address after a call. For instance, subtracting five bytes from `+5C288C` locates the specific five-byte call at `+5C2887`. Other instructions may have different lengths.

The function descriptions summarize roles observed in these investigations. Hook sites identify where an installed plugin intercepted a call.

## Follower effect persistence

[Active effect persistence during actor unload](Engine/Magic/Effect-Persistence.md#technical-explanation)

| ID | Entry | Engine role | Sites |
|---|---|---|---|
| 37622 | `+6826D0` | Actor cleanup | Calls 38754 at `+682AB2` and 34511 at `+682B1E`. The latter returns to `+682B23`. |
| 38754 | `+6C3720` | Earlier spell cleanup | Return address `+6C37CE` precedes the added-spell cleanup hook at `+6C3851`. |
| 34511 | `+5C2840` | Iterates the active effects on a MagicTarget | Calls 34061 at `+5C2887` and resumes at `+5C288C`. |
| 34061 | `+5AC880` | [ActiveEffect::Dispel](https://github.com/CharmedBaryon/CommonLibSSE-NG/blob/main/include/RE/A/ActiveEffect.h) | The bulk cleanup call passes `true` as the force argument. |
| 38753 | `+6C3560` | Permanent magic application | Added-spell reapplication hook at `+6C3675`. |

## Combat and inventory

### Magic effect processing

[Resistance checks during a weakness refresh](Engine/Magic/Weakness-Ordering.md#technical-explanation)

These are entry points for tracing attacks and effect delivery. The resistance values in the report came from observing individual effect callbacks.

| ID | Entry | Engine role | Sites |
|---|---|---|---|
| 38627 | `+6BA870` | Melee attack processing | Calls 38748 at `+6BAA04` (entry + 0x194). |
| 38748 | `+6C2FF0` | Melee effect delivery | — |
| 43710 | `+7C97A0` | Ranged hit processing | — |
| 34409 | `+5BC010` | Magic effect dispatch helper | — |

### Ammunition stacks

[Ammunition stack identity and equipment selection](Engine/Inventory/Ammo-Stacks.md#technical-explanation)

| ID | Entry | Engine role | Sites |
|---|---|---|---|
| 38894 | `+6C9820` | `ActorEquipManager::EquipObject` | — |
| 40481 | `+7365D0` | Player poison application | Prompt name call at `+73667D` (entry + 0xAD). |
| 16024 | `+2248D0` | `InventoryEntryData::PoisonObject` | — |
| 44108 | `+7E46C0` | Projectile launch | Inspect `LaunchData::ammoSource` and `LaunchData::poison` separately. |

## Crafting

[Alchemy magnitude calculation through perk entries](Engine/Crafting/Alchemy-Multipliers.md#technical-explanation)

| ID | Entry | Engine role | Sites |
|---|---|---|---|
| 51289 | `+906E90` | Alchemy crafting | Calls 23526 at `+906EE7` and `+906F66` (entry + 0x57 and + 0xD6). |
| 23526 | `+385F30` | Perk dispatch | — |
| 23527 | `+3860B0` | Perk entry visitor | The argument array is at offset `0x18` within the observed visitor object. |

[Research index](README.md)
