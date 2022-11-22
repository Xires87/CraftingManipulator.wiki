# About Reversing

<b>You can reverse the condition for rules.</b>

For example, when you have a rule that makes planks craftable when player has axe in inventory, you can reverse it, so planks will become craftable when player DOES NOT have axe in inventory.

# How to reverse

```java
YOUR_RULE.setReversed(true);
```

<b>Example:</b>

Creating a rule:
```java
PlayerLevelRBR PLANKS_REQUIRE_LEVEL = new PlayerLevelRBR("12 lvl", ItemTags.PLANKS, 12);
```

Reversing created rule:
```java
PLANKS_REQUIRE_LEVEL.setReversed(true);
```

<b>Note:</b>
- OCR rules can be reversed only when they have requirements to enable that rule

