# Ammunition identity across inventory, equipment and projectile launch

**Skyrim SE 1.6.1170, Steam.** Two inventory rows can refer to the same `TESAmmo` and represent different selections. A form ID alone cannot distinguish the rows. The inventory total also cannot establish which row paid for a shot.

## Three observations to collect

| Question | Where to look | What it establishes |
|---|---|---|
| How many arrows of this type exist? | The inventory count for the base form | Total quantity, including units without a distinct extra-data row. |
| Which variant is marked equipped? | `InventoryEntryData::extraLists` and the `ExtraWorn` marker on an `ExtraDataList` | Selection at the time of inspection. Check for multiple marked rows before assuming a unique answer. |
| What poison is attached to this launch? | `Projectile::LaunchData` fields `ammoSource` and `poison` | The ammo form and the poison passed at launch. Damage on impact still depends on the target. |

The distinction was visible in a test with ordinary and poisoned arrows of the same base type. The HUD displayed the combined ammo count. Different poison effects could be delivered while the ammo form remained the same. APEX supplied the extra poison metadata and explicitly set the launch poison. This does **not** establish that Skyrim transfers a poison from an ammunition row to the projectile by itself.

## A count that hides a wrong result

Start with three fatigue arrows and three venom arrows of the same type. Fire all three fatigue arrows with no free shots or pickups. A total of three is compatible with either of these outcomes.

| Remaining rows | Total | Interpretation |
|---|---:|---|
| 3 venom | 3 | The selected group paid for all shots. |
| 2 venom, 1 plain | 3 | One unit lost its coating. The aggregate count still balances. |

The second outcome occurred during development. It demonstrates why the total is an insufficient measurement. The test did not isolate whether the engine or the inventory extension caused that conversion.

## Replication protocol

1. At stable inventory, record the base ID, total, each explicit row’s count, worn marker and poison identity. Keep any difference between total and explicit counts separate.
2. Switch between two variants without changing the base form. Repeat by switching to another base form. Compare the worn rows after each action.
3. At launch record the ammo and poison separately. After inventory updates settle, compare each group and the total. Record free shots separately.
4. Compare recovering a spent projectile, retrieving an unused dropped stack and looting an ordinary arrow. A change in the aggregate count alone cannot identify the receiving row.

**Open question.** A pickup with ten coated and two plain arrows appeared to produce thirteen coated arrows after looting one plain arrow. That observation does not demonstrate a largest-stack rule. It needs a controlled comparison across pickup paths with row counts captured before and after the transfer.

[Function index](../../Functions.md#combat-and-inventory) · [Research index](../../README.md)
