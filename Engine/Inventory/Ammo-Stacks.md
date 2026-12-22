# Ammunition stack identity and equipment selection

An ammunition FormID identifies a base type shared by all its variants. Within one `InventoryEntryData`, multiple `ExtraDataList` records can describe separate stacks. The `ExtraWorn` marker on an individual list identifies a stack marked as equipped.

## Technical explanation

The engine exposes inventory quantity, equipment state and projectile data separately. One inventory entry can include ordinary units without their own explicit extra-data list. The projectile launch structure carries the ammunition form and poison in separate fields.

| State | Where to look | Interpretation |
|---|---|---|
| Aggregate quantity | The inventory count for the base form | Total quantity, including units without a distinct extra-data row. |
| Equipped stack | `InventoryEntryData::extraLists` and the `ExtraWorn` marker on an `ExtraDataList` | Selection at the time of inspection. Check for multiple marked rows before assuming a unique answer. |
| Projectile payload | `Projectile::LaunchData` fields `ammoSource` and `poison` | The ammo form and the poison passed at launch. Damage on impact still depends on the target. |

## Implications for mod authors

A change of equipped stack can leave the base FormID unchanged. Inspect the marked list when distinguishing variants, and check for ambiguous equipment state if more than one list is marked. To verify a shot, compare the selected stack before firing, the poison passed at launch and the quantities of each variant afterward. A balanced total alone cannot identify which stack supplied the arrow.

## Supporting evidence

Skyrim SE 1.6.1170 on Steam with APEX extending ammunition stacks.

The distinction was visible in a test with ordinary and poisoned arrows of the same base type. The HUD displayed the combined ammo count. Different poison effects could be delivered while the ammo form remained the same. APEX supplied the extra poison metadata and explicitly set the launch poison. This does **not** establish that Skyrim transfers a poison from an ammunition row to the projectile by itself.

### A correct total can hide a changed stack

Start with three fatigue arrows and three venom arrows of the same type. Fire all three fatigue arrows with no free shots or pickups. A total of three is compatible with either of these outcomes.

| Remaining rows | Total | Interpretation |
|---|---:|---|
| 3 venom | 3 | The selected group paid for all shots. |
| 2 venom, 1 plain | 3 | One unit lost its coating. The aggregate count still balances. |

The second outcome occurred during development. It demonstrates why the total is an insufficient measurement. The test did not isolate whether the engine or the inventory extension caused that conversion.

### Reproduction

1. At stable inventory, record the base ID, total, each explicit row’s count, worn marker and poison identity. Keep any difference between total and explicit counts separate.
2. Switch between two variants without changing the base form. Repeat by switching to another base form. Compare the worn rows after each action.
3. At launch record the ammo and poison separately. After inventory updates settle, compare each group and the total. Record free shots separately.
4. Compare recovering a spent projectile, retrieving an unused dropped stack and looting an ordinary arrow. A change in the aggregate count alone cannot identify the receiving row.

## Limitations

The reported count discrepancies occurred with an inventory extension active. Their cause remains unresolved.

**Open question.** A pickup with ten coated and two plain arrows appeared to produce thirteen coated arrows after looting one plain arrow. That observation does not demonstrate a largest-stack rule. It needs a controlled comparison across pickup paths with row counts captured before and after the transfer.

[Function index](../../Functions.md#ammunition-stacks) · [Research index](../../README.md)
