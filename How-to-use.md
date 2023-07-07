# How to create rules
To create rules, you will need [Tags](https://fabricmc.net/wiki/tutorial:tags) (every rule requires ItemTag)

In your main file, inside onInitialize method, create new object of selected class

Example:

```java
        @Override
	public void onInitialize() {
		ExperienceOCR EXAMPLE = new ExperienceOCR(ItemTags.PLANKS, 10, true);
                
                [...]
	}
```

# [Practical examples](https://github.com/Xires87/HammersAndSmithing/blob/master/src/main/java/net/fryc/hammersandtables/craftingManipulator/Rules.java)