Os inventários paginados são muito úteis principalmente pra sistemas que trabalham com uma grande quantidade de itens. O [`InventoryBuilder`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java) trabalha com inventários paginados de uma forma diferente para manter seu sistema simples e flexível ao mesmo tempo.

## Criando inventário paginado

Para criar o inventário paginado é necessário alguns métodos para identificar que seu inventário será paginado. O exemplo a seguir mostra a criação de um inventário com uma paginação simples.

```java
new InventoryBuilder<>("Inventário paginado", 5)
        .withStart(11) 
        .withExit(25) 
        .withPageSize(10) 
        .withSkip(slot -> slot > 15 && slot < 20)
        .withItem(36, getCloseItem(), click -> player.closeInventory()) 
        .withItems(getItems(), click -> {})
        .withButton(ButtonType.PREVIOUS_PAGE, 39, back)
        .withButton(ButtonType.NEXT_PAGE, 41, next)
        .build(player);
```

Esse método irá gerar algo parecido com isto:

![inventário](https://imgur.com/9ZpgqVc.gif)

## Definições

O conjunto de métodos do InventoryBuilder tem a função de configurar seus itens do inventário. Cada método possui uma devida função e a paginação não funcionaria sem eles. Note também que os métodos abaixos tem funções mais específicas para serem utilizados juntamente com os métodos de [`InventoryBuilder#withObjects`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java#L183) e [`InventoryBuilder#withItems`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java#L152) que identificarão se o inventário é paginado.

***

* [`withStart(int start)`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java#L88): Esse método é o que irá definir em qual slot os seus itens irão começar a serem postos.

* [`withExit(int exit)`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java#L99): No caso deste método, ao contrário do `withStart`, ele identificará até qual slot os seus itens poderão ser postos. 

> **Note**: O slot inserido no método é excludente, ou seja, os itens somente serão postos até o slot anterior.

* [`withPageSize(int size)`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java#L77): O uso deste método definirá a quantidade de objetos que poderão ser colocados em cada inventário.

* [`withSkip(Function<Integer, Boolean> skip)`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java#L121): O método 

* [`withItem(int slot, ItemStack itemStack, ItemCallback<T> callBack)`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java#L135): Esse método definirá o item no inventário e não será afetado pelo método de withSkip.

* [`withItems(List<ItemStack> items, ItemCallback<T> callBack)`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java#L152): Esse método é o que definirá se o inventário poderá ser paginado ou não, além disso, tem a função de inserir uma lista de items para formatação.

* [`withButton(ButtonType type, int slot, ItemStack itemStack)`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryBuilder.java#L197): Nesse método será definido os botões de voltar ou passar a página.