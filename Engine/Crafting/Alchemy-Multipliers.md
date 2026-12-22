# Alchemy magnitude calculation through perk entries

Skyrim passes the result of each applicable magnitude modifier to the next entry. Multiplicative bonuses therefore compound. For an initial magnitude `M`, two successive 15% increases produce `M × 1.15 × 1.15 = M × 1.3225`.

## Technical explanation

The crafting routine passes a pointer to a floating-point value through the perk dispatcher. The visitor updates that value in place. A later entry can reduce the running magnitude as well as increase it. The recorded perk output and the displayed crafting preview represent different stages of the calculation.

On the tested build, two crafting calls in function 51289 dispatch to 23526. At the observed perk visitor (23527), the argument array was at visitor offset `+0x18`. Its first entry pointed to the running float. Compare this pointer to the one passed into the crafting dispatch to distinguish unrelated nested operations.

## Implications for mod authors

To isolate a perk’s contribution, compare the running value immediately before and after that entry. A ratio calculated from two displayed previews can include scaling, rounding and other changes downstream of perk evaluation.

Record the float immediately before and after each visitor call. Record the perk owner, entry index and operation even when two entries have equal ratios. For nonzero input, divide output by input to recover the local factor. For zero input, record the absolute values instead.

## Supporting evidence

Skyrim SE 1.6.1170 on Steam. The comparison held the ingredients and skill constant, removed equipment, then changed workstations. The factor of 1.25 in these samples came from Ordinator’s Advanced Lab perk.

The recipe combined Blue Mountain Flower and Deathbell at Alchemy 98. All three samples had the same initial input of 5.56, effect `0003EB42` and recorded scale of 8.88. The sample numbers refer to the AlchemyTrace 0.1.0 capture.

| Setup | Sample | Perk output | Output × scale | In-game preview |
|---|---:|---:|---:|---:|
| Equipment and upgraded lab | 1 | 9.088099 | 80.7023 | 85 |
| No equipment, upgraded lab | 17 | 4.218106 | 37.4568 | 40 |
| No equipment, ordinary lab | 20 | 3.374485 | 29.9654 | 30 |

**The workstation comparison isolates a 25% increase.** Dividing the two unequipped perk outputs gives 4.218106 / 3.374485 ≈ 1.25. Dividing the displayed values gives 40 / 30 ≈ 1.33. The preview includes later processing in a setup with Alchemy Plus. The trace alone cannot assign all of that difference to rounding.

### Perk sequence for sample 1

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

## Limitations

The entries here modify Damage Health magnitude. Other perk operations may add, replace or conditionally skip values. The observed factors need not hold at other skill levels or apply to duration. The capture ends before the final preview and cannot identify every adjustment after dispatch.

[Function index](../../Functions.md#crafting) · [Research index](../../README.md)
