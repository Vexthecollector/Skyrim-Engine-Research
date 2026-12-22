# Poisoned ammunition and inventory stack identity

**APEX · Steam 1.6.1170**

Two rows of Dwarven Arrows can refer to the same TESAmmo while carrying different poisons. The ammunition FormID identifies the arrow type. The worn extra-data row identifies the selected mixture. The HUD total can include ordinary arrows and several mixtures at once.

## Three operations that need separate checks

| Operation | Failure observed during development | How to check it |
|---|---|---|
| Equip | Switching between rows of one ammo type could leave a stale equipped marker. | Switch from poison A to plain to another ammo type and check what the next shot actually consumes. |
| Fire | A launch could consume a plain arrow while a coated row was selected. | Check both target damage and inventory deltas, including the final coated arrow. |
| Receive | Picking up one ordinary arrow appeared to convert two existing plain arrows as well. | Start with 10 coated and 2 plain. Loot one plain arrow through QuickLoot. Expect 10 coated and 3 plain. |

That last report was 13 coated arrows. It establishes a count discrepancy. It does not prove that the engine always adds items to the largest row.

## Implementation and evidence

APEX keeps the original ammo form. It groups eligible rows by actual poison identity and uses the perk-adjusted coating count. Ordinary inventory can include loose units without an explicit row. Summing only extra-data rows can therefore undercount the supply.

At launch, the plugin finds the worn row and checks its coating metadata, including ExtraPoison and ExtraTextDisplayData. It temporarily supplies the corresponding poison through Projectile::LaunchData when the launch has no existing poison. It clears only the pointer it supplied. A delayed inventory reconciliation compares the total and other mixtures. It must handle a free shot, an engine debit and an already depleted row differently.

**Worked example.** Start with 3 fatigue and 3 venom arrows, then shoot all 3 fatigue arrows. The expected result is 3 venom, zero fatigue and zero plain. A correct total of 3 can hide an incorrect split of 2 venom and 1 plain. On a recovered spent projectile, expect a plain arrow. A deliberately dropped, unused coated stack is a different case.

## Verification

In-game tests covered switching, bows and bolts, final-dose damage, split stacks, container transfers and save reloads. A dropped and recovered stack could lose its favorite marker. The later QuickLoot case deserves its own regression test.

**Simulation.** The receive and switching harnesses passed a late +1 pickup, +200 plain arrows, mixed shots, alternate coatings, protected references, refusal to unequip and stale switch requests. These simulations do not verify a specific QuickLoot build in a running game.

**Lookup.** Search the [function index](../../Functions.md) for 40481, 16024, 44108 and 38894. These sites serve different parts of the operation. A successful inventory update alone does not demonstrate projectile delivery.
