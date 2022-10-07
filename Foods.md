Creating a custom food is really simple.

Exemple :
```java
public class ExempleFood extends CustomFood {
    public ExempleFood () {
        super(new ItemStack(Material.BREAD));
    }

    //Called when a player eat the custom food
    //return true if the event should be cancelled
    @Override
    public boolean onEat(Player player, ItemStack item) {
        return false;
    }

    //return true if the custom food should be eaten even with full hunger
    @Override
    public boolean isEdibleEvenWithFullHunger() {
        return true;
    }

    @Override
    public String getRegistryName() {
        return "exemple_food";
    }
}
```