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



