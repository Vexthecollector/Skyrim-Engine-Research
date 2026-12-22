# Function index

Skyrim SE Steam 1.6.1170. All offsets are hexadecimal relative to the loaded SkyrimSE.exe image base. The IDs are from the AE Address Library. A hook site or call site is not necessarily a function entry.

## Follower effect persistence

| ID | Entry or site | Role in the investigation |
|---|---|---|
| 34061 | Entry `+5AC880` | [ActiveEffect::Dispel](https://github.com/CharmedBaryon/CommonLibSSE-NG/blob/main/include/RE/A/ActiveEffect.h) receives a true force argument during bulk cleanup. |
| 34511 | Entry `+5C2840` | Walks the MagicTarget active-effect list. Calls 34061 at `+5C2887`. The return address in the trace is `+5C288C`. |
| 37622 | Calls at `+682AB2` and `+682B1E` | Actor cleanup invokes 38754 before 34511. The second call returns to `+682B23`. |
| 38753 | Entry `+6C3560`, hook `+6C3675` | Permanent magic application. The added-spell fix hooks this path. |
| 38754 | Entry `+6C3720`, hook `+6C3851` | Earlier spell cleanup. A trace returning to `+6C37CE` is inside this function, before the hook site. |

[Evidence, controls and reconstructed logic](Engine/Magic/Effect-Persistence.md#engine-findings) · [Research index](README.md)

## Combat and inventory

| ID | 1.6.1170 offset | Research use |
|---|---|---|
| 34409 | `+5BC010` | [Effect dispatch](Engine/Magic/Weakness-Ordering.md) helper used in the resistance investigation. |
| 38627 + 0x194 | `+6BAA04` | Melee call into 38748. |
| 38748 | `+6C2FF0` | Melee routine targeted by the call above. |
| 43710 | `+7C97A0` | Ranged hit processing entry. |
| 40481 | `+7365D0` | [Poison application](Engine/Inventory/Ammo-Stacks.md). Prompt name call at entry + 0xAD. |
| 16024 | `+2248D0` | InventoryEntryData::PoisonObject. |
| 44108 | `+7E46C0` | Projectile launch. Compare launch poison with the worn ammo row. |
| 38894 | `+6C9820` | ActorEquipManager::EquipObject. |

## Crafting

| ID | Offset or site | Research use |
|---|---|---|
| 51289 | `+906EE7` and `+906F66` | [Crafting calls](Engine/Crafting/Alchemy-Multipliers.md) at entry + 0x57 and + 0xD6. |
| 23526 | `+385F30` | Perk dispatch used by both crafting sites. |
| 23527 | `+3860B0` | Original perk visitor observed during dispatch. |
