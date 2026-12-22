# Why a recipe can be hidden even when storage contains its ingredients

**SCIE Retort Counts · Steam 1.6.1170 · CACO and Crafting Inventory Extender**

A recipe can pass the crafting inventory’s material check and still fail an explicit GetItemCount condition. In the CACO retort test, moving a single Snowberry from storage to the player made an extract available. Crafting consumed that carried ingredient. Restarting and changing the retort check had not resolved the missing recipes.

## Two paths to compare

1. A station checks the recipe keyword and evaluates its conditions. Tempering has another route to condition evaluation.
2. GetItemCount can ask for one item or iterate a FormList. In this build both paths call the ordinary inventory count function. The filtered count function is a separate entry that SCIE can intercept.

The patch marks the synchronous recipe evaluation on the current thread. Only player-owned counts inside that scope are redirected to the filtered path. It preserves the native FormList loop and temporarily clears the scope during the filtered call to avoid recursion. General quest checks, other actors and inventory queries outside this scope keep their normal behaviour.

This distinction explains why limiting the feature to one ingredient list is fragile. Every recipe with an explicit inventory condition could exhibit the same discrepancy.

## How to verify end to end

Use an unlocked recipe and enough material for two crafts. Record counts in both inventories. Test with all material in an eligible container, then with one carried unit, and finally without access to the container. Check visibility and the exact debit after crafting. Repeat for a FormList recipe. A visible recipe alone is insufficient evidence that the container paid the cost.

**Evidence boundary.** The one-Snowberry workaround was observed in game. The C++ test verified player-only scope, nesting and thread isolation. It did not exercise the engine or prove successful consumption from every storage provider. That integration test remains open.

**Lookup.** See [station, tempering and item-count sites](../../Functions.md), especially the two call sites inside 21435.
