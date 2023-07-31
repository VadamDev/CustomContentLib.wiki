## This wiki is currently outdated, an updated version will be released soon

# Introduction

Custom Content Lib is a library for helping the creation of custom items and custom blocks in vanilla Minecraft. The goal is too be close as possible of minecraft modding.

*Note: This library is this library is intended for people comfortable with Spigot and Java.*

## Setup
You can download the plugin directly on our [homepage](https://github.com/VadamDev/CustomContentLib)

Then add it as a dependency in your plugin.yml and in your project
```yaml
depend: [CustomContentLib]
```
And finally put CustomContentLib in your plugin folder !

## Registration
To register new items, blocks, etc, you must use the class CustomContentRegistry. Just use the right method !

I recommend using an enum to register and get your custom items like that:
```java
public enum Items {
    EXEMPLE_ITEM(new ExempleItem());

    private final CustomItem customItem;

    Items(CustomItem customItem) {
        this.customItem = customItem;
    }

    public ItemStack get() {
        return CustomContentRegistry.getCustomItemAsItemStack(customItem.getRegistryName());
    }

    public static void registerAll() {
        for (Items item : values())
            CustomContentRegistry.registerCustomItem(item.customItem);
    }
}
```

*NOTE: The registerAll method is called on the plugin start*

For more information, see the rest of the wiki !