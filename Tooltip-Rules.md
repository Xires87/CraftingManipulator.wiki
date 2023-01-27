# Using TooltipRules
Tooltip Rules let you append tooltip to all items from tag.

**It has 2 constructors:**

* First constructor appends simple tooltip to items. It requires `ItemTag` and `String`

**Example:**
```java
TooltipRules EXAMPLE = new TooltipRules(ItemTags.PLANKS, "Example tooltip");
```


* Second constructor appends 2 tooltips: the second is shown when player holds specified key (shift, ctrl or alt)

**Example:**
```java
TooltipRules EXAMPLE = new TooltipRules(ItemTags.PLANKS, "Hold shift to display tooltip", PressedKey.SHIFT, "Example tooltip");
```

# Formatting
You can set Formatting to your tooltips. Variable `tooltipFormatting` is for tooltip shown when player **doesnt** hold specified key (only for tooltip from second constructor). Variable `tooltipWhenKeyPressedFormatting` is for second tooltip (or tooltip from first constructor)

**Example:**
```java
TooltipRules EXAMPLE = new TooltipRules(ItemTags.PLANKS, "Hold shift to display tooltip", PressedKey.SHIFT, "Example tooltip");
EXAMPLE.tooltipFormatting = new Formatting[]{Formatting.BOLD, Formatting.BLUE};
EXAMPLE.tooltipWhenKeyPressedFormatting = new Formatting[]{Formatting.ITALIC, Formatting.DARK_PURPLE};
```

**Result:**

Tooltip saying "Example tooltip" will be dark purple and italic. Tooltip saying "Hold shift to display tooltip" will be blue and bold.
