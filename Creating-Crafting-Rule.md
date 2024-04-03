## Getting started

Create class implementing `CraftingRule`

Then we have `modifyCraftedItem` and `onTakeOutput` methods

```java
public class Example implements CraftingRule {
    @Override
    public ItemStack modifyCraftedItem(ItemStack craftedItem, ServerPlayerEntity player, ServerWorld world, ScreenHandler handler, RecipeInputInventory craftingInventory, CraftingResultInventory resultInventory) {
        return craftedItem;
    }

    @Override
    public void onTakeOutput(ItemStack craftedItem, int amount, PlayerEntity player, World world) {

    }
}
```
`modifyCraftedItem` is called **every time** an item is about to show in result slot (in Crafting Table or Inventory) and, as parameters say, this method is executed only on **server**

`onTakeOutput` is called **every time** player takes output from result slot. Modifying item here is not recommended as it breaks if player quick moves item. This method is executed on both **client and server**

## Choosing screen handler

By default, Crafting Rules work only in `CraftingScreenHandler` and `PlayerScreenHandler`, as `modifyCraftedItem` can't be called from other screen handlers. However, `onTakeOutput` can work with more screen handlers.

Override 2 default methods from `CraftingRule`: `isInAppriopriateScreenHandler` and `isEnabled`

```java
    @Override
    public boolean isEnabled(){
        return true;
    }

    @Override
    public boolean isInAppriopriateScreenHandler(ScreenHandler handler){
        return handler.getClass() == CraftingScreenHandler.class || handler.getClass() == PlayerScreenHandler.class;
    }
```

With `isEnabled` you can disable your rule, so `modifyCraftedItem` and `onTakeOutput` won't be called

With `isInAppriopriateScreenHandler` you can choose screen handlers in which your rule will work (reminder: `modifyCraftedItem` works _only_ in `CraftingScreenHandler` and `PlayerScreenHandler`)

## Drawing on gui

In `modifyCraftedItem` method, you can call `informAboutItemModification` with id of drawing as the second argument to render `Drawing` on gui

Crafting Manipulator has 4 already registered drawings: _"crafting_red_x"_ , _"inventory_red_x"_ , _"crafting_xp_orb"_ , _"inventory_xp_orb"_

Example: drawing red X on arrow and replacing item with ItemStack.EMPTY when player wants to craft item from PIGLIN_LOVED tag
```java
    @Override
    public ItemStack modifyCraftedItem(ItemStack craftedItem, ServerPlayerEntity player, ServerWorld world, ScreenHandler handler, RecipeInputInventory craftingInventory, CraftingResultInventory resultInventory) {
        if(craftedItem.isIn(ItemTags.PIGLIN_LOVED)){
            if(handler.getClass() == CraftingScreenHandler.class){
                this.informAboutItemModification(player, "crafting_red_x");
            }
            else {
                this.informAboutItemModification(player, "inventory_red_x");
            }
            return ItemStack.EMPTY;
        }
        return craftedItem;
    }
```

You can also use `drawMouseOverTooltip` to render tooltip

Example:
```java
    @Override
    public ItemStack modifyCraftedItem(ItemStack craftedItem, ServerPlayerEntity player, ServerWorld world, ScreenHandler handler, RecipeInputInventory craftingInventory, CraftingResultInventory resultInventory) {
        if(craftedItem.isIn(ItemTags.PIGLIN_LOVED)){
            if(handler.getClass() == CraftingScreenHandler.class){
                this.informAboutItemModification(player, "crafting_red_x");
                this.drawMouseOverTooltip(player, Text.of("You can't craft it!"), 87, 32, 28, 21);
            }
            else {
                this.informAboutItemModification(player, "inventory_red_x");
                this.drawMouseOverTooltip(player, Text.of("You can't craft it!"), 134, 28, 18, 15);
            }
            return ItemStack.EMPTY;
        }
        return craftedItem;
    }
```

