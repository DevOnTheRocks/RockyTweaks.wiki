# CraftTweaker 

## Anvil Recipes

### Example Usage
```java
import mods.rockycore.Anvil;

// Creates individual anvil recipes that a displayed separately in JEI
// Adds a recipe to the anvil requiring 1 Book, 8 Quartz and 5 levels to make a Sharpness I enchanted book
Anvil.addRecipe(<minecraft:book>, <minecraft:quartz> * 8, <minecraft:enchanted_book>.withTag({StoredEnchantments: [{lvl: 1 as short, id: 16 as short}]}), 5);
// 1 Book + 16 Quartz + 16 levels = Sharpness II
Anvil.addRecipe(<minecraft:book>, <minecraft:quartz> * 16, <minecraft:enchanted_book>.withTag({StoredEnchantments: [{lvl: 2 as short, id: 16 as short}]}), 15);
// 1 Book + 32 Quartz + 36 levels = Sharpness III
Anvil.addRecipe(<minecraft:book>, <minecraft:quartz> * 32, <minecraft:enchanted_book>.withTag({StoredEnchantments: [{lvl: 3 as short, id: 16 as short}]}), 36);

// Creates multiple anvil recipes that JEI cycles through the possible options
// Add the above recipes in a single recipe group
Anvil.addRecipes(<minecraft:book>,
  [
    <minecraft:quartz> * 8,
    <minecraft:quartz> * 16,
    <minecraft:quartz> * 32
  ],
  [
    <minecraft:enchanted_book>.withTag({StoredEnchantments: [{lvl: 1 as short, id: 16 as short}]}),
    <minecraft:enchanted_book>.withTag({StoredEnchantments: [{lvl: 2 as short, id: 16 as short}]}),
    <minecraft:enchanted_book>.withTag({StoredEnchantments: [{lvl: 3 as short, id: 16 as short}]})
  ],
  [
    5,
    15,
    32
  ]
);
```
[![https://gyazo.com/90b18908e54b05b9dbbe9ce347ed0270](https://i.gyazo.com/90b18908e54b05b9dbbe9ce347ed0270.png)](https://gyazo.com/90b18908e54b05b9dbbe9ce347ed0270)

[![https://gyazo.com/09f2fef0b99dea096e73debcdf997167](https://i.gyazo.com/09f2fef0b99dea096e73debcdf997167.gif)](https://gyazo.com/09f2fef0b99dea096e73debcdf997167)