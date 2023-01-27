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

Damages crafted items

It requires ```int``` 
int is the amount of damage that will be applied to crafted item

```java
DurabilityOCR EXAMPLE = new DurabilityOCR("", ItemTags.PIGLIN_LOVED, 12);
```

<b>Result:</b>

Golden items are damaged when crafted

----------------------------------------------------------------------------

### AttributeModifierOCR

Gives attributes for <b>armors</b>

It requires ```EntityAttribute``` , ```double``` and ```EntityAttributeModifier.Operation```  
EntityAttribute is the attribute that will be added to crafted armor, double is the value of attribute


```java
		AttributeModifierOCR EXAMPLE = new AttributeModifierOCR("+2 Max Health", ItemTags.PIGLIN_LOVED, EntityAttributes.GENERIC_MAX_HEALTH, 2.0D, EntityAttributeModifier.Operation.ADDITION);
```

<b>Result:</b>

Crafted golden armor gives user +2 max health when worn

----------------------------------------------------------------------------

## Requirements for OCR

You can specify unlock condition for OCR rules, so they (OCR rules) will be enabled when player meets specified conditions.

You can do it by adding additional arguments to your OCR rule

All OCR rules have 2 additional constructors:
- first additional constructor requires ```int``` and specifies level required to enable that rule (works like PlayerLevelRBR)
- second additional constructor requires ```UnlockCondition``` and ```Tag```

For the second constructor, UnlockCondition and Tag must be properly paired:
- ```UnlockConditions.ITEM_IN_INVENTORY``` and ```ItemTag``` to make rule enabled when player has required item in inventory
- ```UnlockConditions.BLOCK_NEARBY``` and ```BlockTag``` to make rule enabled when player stands near required block
- ```UnlockConditions.ON_BIOME``` and ```BiomeTag``` to make rule enabled when player is on one of specified biomes

<b>Examples:</b>

Enable rule when player is on specified level (or above):
```java
DurabilityOCR EXAMPLE = new DurabilityOCR("", ItemTags.PIGLIN_LOVED, 12, 20);
```
--------------

Enable rule when player has specified item:
```java
DurabilityOCR EXAMPLE = new DurabilityOCR("", ItemTags.PIGLIN_LOVED, 12, UnlockConditions.ITEM_IN_INVENTORY, ItemTags.PLANKS);
```
--------------

Enable rule when player stands near specified block:
```java
DurabilityOCR EXAMPLE = new DurabilityOCR("", ItemTags.PIGLIN_LOVED, 12, UnlockConditions.BLOCK_NEARBY, BlockTags.ACACIA_LOGS);
```
--------------

Enable rule when player is on specified biome:
```java
DurabilityOCR EXAMPLE = new DurabilityOCR("", ItemTags.PIGLIN_LOVED, 12, UnlockConditions.ON_BIOME, BiomeTags.IS_BADLANDS);
```

<b>Note:</b>
- OCR rules with requirements can be reversed

----------------------------------------------------------------------------

## Selecting Screen Handlers for OCR

Recipe Blocking Rules work only when player uses crafting table. On Craft Rules (all except DurabilityOCR and AttributeModifierOCR) work whenever item is crafted (even items obtained through trading with villagers count as crafted items). To prevent it, you can select Screen Handler(-s) at which your rule will work.


<b>How to do it:</b>

Use getSelectedScreenHandlers() method to get a list with screen handlers for your rule (it is empty by default) and then add a class of selected screen handler.

```java
YOUR_RULE.getSelectedScreenHandlers().add(MyScreenHandler.class);
```

<b>For example:</b>

```java
ExperienceOCR ocr = new ExperienceOCR(ItemTags.PLANKS, 2, false);
ocr.getSelectedScreenHandlers().add(CraftingScreenHandler.class);
```


