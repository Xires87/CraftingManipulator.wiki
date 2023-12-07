# Using TooltipRules
Tooltip Rules let you append tooltip to all items from tag and/or HashSet

**It has 2 constructors:**

* First constructor appends simple tooltip to items.

**Example:**
```java
TooltipRules EXAMPLE = new TooltipRules(ItemTags.PLANKS, Text.literal("Example Tooltip"));
```


* Second constructor appends 2 tooltips: the second is shown when player holds specified key (shift, ctrl or alt)

**Example:**
```java
TooltipRules EXAMPLE = new TooltipRules(ItemTags.PLANKS, Text.literal("Hold shift to display tooltip"), PressedKey.SHIFT, Text.literal("Example Tooltip"));
```
