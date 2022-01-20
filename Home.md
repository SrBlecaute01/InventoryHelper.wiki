## Guia de uso

  * [Instalação](./Instalação)
    * [Maven](./Instalação%3A-Maven)
    * [Gradle](./Instalação%3A-Gradle)
  * [Registrando](./Registrando)

  * [Adicionando Bordas](./Adicionando-Bordas)
  * [Paginação](./Paginação)


## Exemplo

```java
public class SimpleInventoryExample extends JavaPlugin {

    @Override
    public void onEnable() {
        // Inicializando o helper
        InventoryHelper.enable(this);
    }
}
```

```java
@EventHandler
public void onJoin(PlayerJoinEvent event) {
    Player player = event.getPlayer();

    new InventoryBuilder<>("Custom inventory", 3)
            .withItem(13, getItem(), click -> {
                player.closeInventory();
                player.sendMessage("§eYou clicked in item ;).");

            }).build(player);
}

public ItemStack getItem() {
    ItemStack itemStack = new ItemStack(Material.DIAMOND);
    ItemMeta meta = itemStack.getItemMeta();
    meta.setDisplayName("§eClick");

    itemStack.setItemMeta(meta);

    return itemStack;
}
```
Você pode encontrar mais exemplos clicando [aqui](https://github.com/SrBlecaute01/InventoryHelper/tree/master/src/examples/java)

## Download

Você pode encontrar a versão mais recente do projeto [aqui](https://github.com/SrBlecaute01/InventoryHelper/releases/latest)