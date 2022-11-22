Recipe Blocking Rules let you lock recipes for selected items and unlock them, when player meets specified conditions.

-----------------------

## RecipeBlockingRules

- RBR classes requires string and ItemTag
- String is a tooltip that will be added to items affected by this rule, and ItemTag specifies items affected by this rule
- All RBR classes extend the RecipeBlockingRules
- If you leave an empty string (""), tooltip won't be added

RecipeBlockingRules is a base for other rules, but can be used to block items <b>forever</b>

```java
RecipeBlockingRules EXAMPLE = new RecipeBlockingRules("Example tooltip", ItemTags.PLANKS);
```
<b>Result:</b>

All planks cannot be crafted and have a tooltip "Uncraftable". When player holds shift, additional tooltip appears, saying "Example tooltip"

-------------------------------------------------------------------------------------------------------


### ItemInInventoryRBR

Makes selected items craftable only when player has specified item(-s) in inventory.

It requires ```ItemTag``` containing items needed to unlock recipes for items specified in previous tag.


```java
ItemInInventoryRBR EXAMPLE = new ItemInInventoryRBR("Item: Dirt", ItemTags.PLANKS, ItemTags.DIRT);
```

<b>Result:</b>

All planks cannot be crafted when player doesn't have dirt in inventory. Additionally, appends tooltip "Crafting Requirements (SHIFT)" to locked items and when player holds shift, that tooltip is replaced with our string saying "Item: Dirt"

<b>Note:</b>
- player will need only one of the items specified in ```ItemTags.DIRT``` to unlock recipes
- when you create second rule for the same items (in this example ```ItemTags.PLANKS```), requirements from both rules must be met to unlock recipe

------------------------------------------------------

### StandNearBlockRBR

Makes selected items craftable only when player stands near one of the specified blocks

It requires ```BlockTag``` containing blocks, that player has to stand near, to unlock recipes for items specified in previous tag.


```java
StandNearBlockRBR EXAMPLE = new StandNearBlockRBR("", ItemTags.PLANKS, BlockTags.SOUL_SPEED_BLOCKS);
```

<b>Result:</b>

All planks cannot be crafted when player doesn't stand near soul sand or soul soil. 

<b>I left an empty string in this example, so locked items don't get a tooltip.</b>

--------------------------------------------------------

### BeOnBiomeRBR

Makes selected items craftable only when player is on one of specified biomes

It requires ```BiomeTag``` containing biomes, that player has to be on, to unlock recipes for items specified in previous tag.


```java
BeOnBiomeRBR EXAMPLE = new BeOnBiomeRBR("Biome: Forest", ItemTags.PLANKS, BiomeTags.IS_FOREST);
```

<b>Result:</b>

All planks cannot be crafted when player is not on one of the forest biomes. Additionally, appends tooltip "Crafting Requirements (SHIFT)" to locked items and when player holds shift, that tooltip is replaced with our string saying "Biome: Forest"

<b>Note:</b>
- if you want to make items craftable only in specified dimension, use a BiomeTag containing all biomes from that dimension

------------------------------------------------------

### PlayerLevelRBR

Makes selected items craftable only when player has specified level

It requires ```int``` 
int is the level required to unlock items

```java
PlayerLevelRBR EXAMPLE = new PlayerLevelRBR("12 lvl", ItemTags.PLANKS, 12);
```
<b>Result:</b>

All planks cannot be crafted when player doesn't have 12 lvl or higher. Additionally, appends tooltip "Crafting Requirements (SHIFT)" to locked items and when player holds shift, that tooltip is replaced with our string saying "12 lvl"

<b>Note:</b>
- if you want to make items craftable when player is under specified level, reverse rule

----------------------------------------------------------------------------
