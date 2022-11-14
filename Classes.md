# Recipe Blocking Rules (RBR)

Recipe Blocking Rules let you lock recipes for selected items and unlock them, when player meets specified conditions.

-----------------------

## RecipeBlockingRules

This is the simplest rule. It makes selected items uncraftable (forever).

It requires ```string``` and ```ItemTag``` .  
String is a tooltip that will be displayed on items, and ItemTag are items affected by this rule.  
When you leave an empty string (```""```), no tooltip will be added   
<b>All RBR rules extend RecipeBlockingRules, so they also need tooltip and tag</b>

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

It requires ```int``` <s>and ```boolean```</s>   
int is the level. <s>When boolean is false, player must have specified level (or higher level) to craft. When true, player must be <b>under</b> specified level to craft item</s>

<i>Boolean has been deleted in 1.0.2 version. Use rule reversing

1.0.1 version:
```java
PlayerLevelRBR EXAMPLE = new PlayerLevelRBR("12 lvl", ItemTags.PLANKS, 12, false);
```
1.0.2 version:
```java
PlayerLevelRBR EXAMPLE = new PlayerLevelRBR("12 lvl", ItemTags.PLANKS, 12);
```
<b>Result:</b>

All planks cannot be crafted when player doesn't have 12 lvl or higher. Additionally, appends tooltip "Crafting Requirements (SHIFT)" to locked items and when player holds shift, that tooltip is replaced with our string saying "12 lvl"

----------------------------------------------------------------------------

# On Craft Rules (OCR)

On Craft Rules let you do something, when player crafts one of specified items

-----------------------

## OnCraftRules

- This class has protected access
- All OCR classes extend the OnCraftRules
- OCR classes requires ```string``` and ```ItemTag``` (except PlaySoundOCR, which doesn't require tooltip)
- If you leave an empty string (```""```), tooltip won't be added

------------------------

### ExperienceOCR

Makes selected items give player xp (or level) when crafted.


It requires ```int``` and ```boolean```   
int is the amount of experience (or levels). When boolean is true, player gets experience when crafts items specified in tag. When false, player gets levels instead of experience.

```java
ExperienceOCR EXAMPLE = new ExperienceOCR("+2 xp", ItemTags.PLANKS, 2, true);
```

<b>Result:</b>

Player gets +2 xp points when crafts planks. Additionally, appends tooltip "When Crafted (CTRL)" to items affected by this rule and when player holds ctrl, that tooltip is replaced with our string saying "+2 xp"

<b>Note:</b>
- when int value is less than 0, player loses experience (or level) instead of gaining

----------------------------------------------------------------------------

### StatusEffectOCR

Makes selected items give player status effect when crafted.


It requires ```StatusEffect``` and 2x```int```   
StatusEffect is status effect player will get. First int is duration of the status effect. Second int is amplifier.

```java
StatusEffectOCR EXAMPLE = new StatusEffectOCR("", ItemTags.PLANKS, StatusEffects.SLOWNESS, 100, 1);
```

<b>Result:</b>

Player gets slowness II when crafts planks.

<b>I left an empty string in this example, so affected items don't get a tooltip.</b>

----------------------------------------------------------------------------

### PlaySoundOCR

Makes selected items play sound when crafted. <b>This is the only rule that doesn't append tooltip to affected items.</b>


It requires ```SoundEvent``` and 2x```float```   
SoundEvent is sound that will be played. First float is volume. Second float is pitch.

```java
PlaySoundOCR EXAMPLE = new PlaySoundOCR(ItemTags.PLANKS, SoundEvents.BLOCK_WOOD_BREAK, 0.5f, 1.0f);
```

<b>Result:</b>

Player will hear a sound of wood breaking when crafts planks.

----------------------------------------------------------------------------

### DurabilityOCR

//todo

----------------------------------------------------------------------------

### AttributeModifierOCR

//todo

----------------------------------------------------------------------------

# Rule reversing
```java
YOUR_RULE.setReversed(true);
```
//todo