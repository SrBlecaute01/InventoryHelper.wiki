Antes de utilizar o InventoryHelper, é necessário que seja realizado sua ativação por meio do método [`enable(Plugin plugin)`](https://github.com/SrBlecaute01/InventoryHelper/blob/master/src/main/java/br/com/blecaute/inventory/InventoryHelper.java#L26) para registro dos eventos necessários para o funcionamento do projeto.

```java
public class TestPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        InventoryHelper.enable(this);
    }

}
```

> **Note:** Caso o InventoryHelper não seja devidamente ativado, ao tentar utilizar o `InventoryBuilder` será lançada uma exceção para impedir que o código seja utilizado.