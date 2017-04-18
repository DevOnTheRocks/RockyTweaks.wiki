# CraftTweaker 

## Anvil Recipes

### Example Usage
```java
import mods.rockycore.Anvil;

// Creates Individual Anvil Recipes that a displayed separately in JEI
// Adds a recipe to the anvil requiring 1 Book, 8 Quartz and 5 levels to make a Sharpness I enchanted book
Anvil.addRecipe(<minecraft:book>, <minecraft:quartz> * 8, <minecraft:enchanted_book>.withTag({StoredEnchantments: [{lvl: 1 as short, id: 16 as short}]}), 5);
// 1 Book + 16 Quartz + 16 levels = Sharpness II
Anvil.addRecipe(<minecraft:book>, <minecraft:quartz> * 16, <minecraft:enchanted_book>.withTag({StoredEnchantments: [{lvl: 2 as short, id: 16 as short}]}), 15);
// 1 Book + 32 Quartz + 36 levels = Sharpness III
Anvil.addRecipe(<minecraft:book>, <minecraft:quartz> * 32, <minecraft:enchanted_book>.withTag({StoredEnchantments: [{lvl: 3 as short, id: 16 as short}]}), 36);
```
