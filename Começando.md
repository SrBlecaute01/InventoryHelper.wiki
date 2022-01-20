Antes de utilizar o InventoryHelper é necessário que seja realizada sua ativação para que, desse modo, seja realizado o registro de seus eventos afim de permitir o funcionamento do InventoryBuilder.

## Registrando

Para o registro do InventoryHelper é necessário que você chame o método `InventoryHelper#enable()` passando o JavaPlugin como argumento. O JavaPlugin será utilizado para o registro dos eventos como mencionado anteriormente.

```java
public class TestPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        InventoryHelper.enable(this);
    }

}
```

## Construindo inventários

Antes de construir o inventário é necessário ter os métodos para poder puxar seus itens. Neste exemplo será adicionado bordas coloridas pelo inventário. Desse modo, antes de tudo é importante ter o método que irá gerar os itens.

```java
public ItemStack getRandomGlass() {
    // gerando uma data aleatória
    short data = (short) new Random().nextInt(16);
    // criando o ItemStack
    ItemStack itemStack = new ItemStack(Material.STAINED_GLASS_PANE);
    // definindo a data pela durabilidade
    itemStack.setDurability(data);
    // obtendo a meta e setando o nome no item
    ItemMeta meta = itemStack.getItemMeta();
    meta.setDisplayName("§eBorda");
    // definindo a meta no item
    itemStack.setItemMeta(meta);

    return itemStack;
}
```

Além disso, precisamos também do método para pegar as bordas do inventário, mais especificamente de um método para verificar se aquele slot é uma borda para ser usando com o `InventoryBuilder#withSkip` que irá verificar se o slot pode ser pulado.

```java
public static boolean isBorder(int size, int slot) {
    // caso o inventário tiver apenas 2 linha ou menos ele não terá borda
    if (size <= 2) {
        return false;
    }

    // verificando se o slot esa na borda superior
    if (slot >= 0 && slot <= 8) {
        return true;
    }

    // verificando se o slot está na borda inferior
    int rows = size * 9;
    if (slot >= rows - 9 && slot < rows) {
        return true;
    }

    // pegando a quantidade de linhas restantes
    int lines = size - 1;
    for (int index = 1; index < lines; index++) {
        // pegando a borda direita
        int rightBorder = index * 9;
        // pegando a borda esquerda
        int leftBorder = rightBorder + 8;
        // comparando o slot com as bordas
        if (slot == rightBorder || slot == leftBorder) {
            return true;
        }
    }

    return false;
}

```

Agora finalmente podemos construir o inventário e abri-lo para um jogador.

```java
@EventHandler
public void onDrop(PlayerDropItemEvent event) {

    List<ItemStack> border = new ArrayList<>();

    // pegando a quantidade de itens na borda
    int itemsSize = inventorySize <= 2 ? 0 : inventorySize * 9 - (inventorySize - 2) * 7;
    // criando os itens da borda
    for (int index = 0; index < itemsSize; index++) {
        border.add(getRandomGlass());
    }

    // construindo o inventário
    new InventoryBuilder<>("Random border", inventorySize)
            // definindo a function que irá verificar se o slot é inválido
            .withSkip(slot -> !isBorder(inventorySize, slot))
            // definindo os items
            .withItems(border, click -> event.getPlayer().sendMessage("§cVocê clicou em uma borda!"))
            // construindo o inventário e abrindo para o jogador
            .build(event.getPlayer());

}

```

<p align="center">
    O resultado final desse inventário será algo parecido com isto:
    <br>
    <a href="" alt= "Inventário"> <img src="https://imgur.com/ql2bciU.png"></a>
</p>


Você pode ver o código completo deste exemplo clicando [aqui](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/examples/java/BorderInventoryExample.java)
