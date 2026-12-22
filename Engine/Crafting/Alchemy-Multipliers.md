# Measuring alchemy multipliers without losing conversion factors

**AlchemyTrace · Steam 1.6.1170 · modded alchemy**

For Blue Mountain Flower and Deathbell the crafting preview showed 85 damage per second with all buffs, 40 without equipment and 30 without equipment at an ordinary table. Those were rounded Alchemy Plus previews. Dividing 40 by 30 does not recover the exact laboratory perk multiplier.

## Trace of one Damage Health calculation

The archived diagnostic captured effect `0003EB42` at skill 98. Each row shows the value passed to the next perk operation. Plugin-local IDs omit the test load-order prefix.

| Entry | Observed factor | Output |
|---|---:|---:|
| Initial input | | 5.560000 |
| 00058217 | 1.49 | 8.284400 |
| 000C07CA | 1.40 | 11.598160 |
| Ordinator Advanced Lab, local 03D694 | 1.25 | 14.497700 |
| CACO conversion, local 07504E | 0.20 | 2.899540 |
| 000CF788 | 2.37 | 6.871909 |
| Additional modifier | 1.15 | 7.902695 |
| Additional modifier | 1.15 | 9.088099 |

The recorded scale was 8.88. The intermediate magnitude was therefore **80.7023** before later adjustments. A later preview of 85 does not identify which subsequent step changed the result.

## Compare the same input three ways

| Model | Calculation | Intermediate magnitude |
|---|---|---:|
| Original | 5.56 × 8.88 × 0.20 × 8.172751 | 80.70 |
| All positive bonuses added | 5.56 × 8.88 × 0.20 × 3.81 | 37.62 |
| Advanced Lab kept separate | 5.56 × 8.88 × 0.20 × 1.25 × 3.56 | 43.94 |

The third row is the later configuration. Moving the 25% bonus outside the additive pool first subtracts 0.25 from 3.81. Multiplying 3.81 by 1.25 would count the lab twice.

## How to measure it

Capture the input and output of each matching perk visitor on the crafting float. Record the owner and entry index. AlchemyTrace follows operations 3, 13 and 14 and excludes unrelated nested visits by comparing the argument pointer. The observer derives a factor from output divided by input, so it skips zero inputs. Ratios are local observations, not proof that the same factor applies at every skill level.

Only replace the factors selected by the model. Multiply the native result by the replacement factor divided by their original product. This leaves the CACO conversion in place. Explicit exclusions can bypass the transformation entirely.

**Simulation.** The visitor test covered the original calculation, diminishing returns, additive stacking, a separate multiplier, a disabled entry and a skipped effect. The table above uses recorded inputs, not six additional in-game trials.

**Lookup.** Both crafting sites are inside Address Library ID 51289. See the [function index](../../Functions.md).
