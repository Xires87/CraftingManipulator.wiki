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
