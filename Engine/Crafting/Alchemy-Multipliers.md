# How perk entries change an alchemy effect’s magnitude

**Skyrim SE 1.6.1170, Steam.** In a Damage Health trace, each perk entry received the preceding entry’s result. Two successive 15% increases turned 6.871909 into 9.088099. That is a combined increase of 32.25%, consistent with multiplication of the running value.

## Three measurements with the same ingredients

The test combined Blue Mountain Flower and Deathbell at Alchemy 98. All three samples had the same initial input of 5.56, effect `0003EB42` and recorded scale of 8.88. The sample numbers refer to the AlchemyTrace 0.1.0 capture.

| Setup | Sample | Perk output | Output × scale | In-game preview |
|---|---:|---:|---:|---:|
| Equipment and upgraded lab | 1 | 9.088099 | 80.7023 | 85 |
| No equipment, upgraded lab | 17 | 4.218106 | 37.4568 | 40 |
| No equipment, ordinary lab | 20 | 3.374485 | 29.9654 | 30 |

**The workstation comparison isolates a 25% increase.** Dividing the two unequipped perk outputs gives 4.218106 / 3.374485 ≈ 1.25. Dividing the displayed values gives 40 / 30 ≈ 1.33. The preview includes later processing in a setup with Alchemy Plus. The trace alone cannot assign all of that difference to rounding.

## Running values for sample 1

| Perk or entry | Operation code | Observed ratio | Output |
|---|---:|---:|---:|
| 00058217 | 14 | 1.49 | 8.284400 |
| 000C07CA | 3 | 1.40 | 11.598160 |
| Ordinator Advanced Lab, local 03D694 | 3 | 1.25 | 14.497700 |
| CACO conversion, local 07504E | 3 | 0.20 | 2.899540 |
| 000CF788 | 14 | 2.37 | 6.871909 |
| First additional modifier | 3 | 1.15 | 7.902695 |
| Second additional modifier | 3 | 1.15 | 9.088099 |

Removing equipment changed the measured ratio at 000CF788 from 2.37 to 1.10. Switching to the ordinary table then removed the 1.25 entry while the 0.20 factor remained. Treating every operation as a positive bonus would miss the reduction in the middle of the calculation.

## How to measure this independently

On the tested build, two crafting calls in function 51289 dispatch to 23526. At the observed perk visitor (23527), the argument array was at visitor offset `+0x18`. Its first entry pointed to the running float. Compare this pointer to the one passed into the crafting dispatch to distinguish unrelated nested operations.

Record the float immediately before and after each visitor call. Record the perk owner, entry index and operation even when two entries have equal ratios. For nonzero input, divide output by input to recover the local factor. For zero input, record the absolute values instead.

**Scope.** These samples establish how the observed entries combined on this effect. They do not establish that all perk operations multiply, that the factors are constant across skill levels, or that duration uses the same factors.

[Function index](../../Functions.md#crafting) · [Research index](../../README.md)
