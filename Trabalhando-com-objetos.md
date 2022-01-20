Uma das principais funções deste projeto é permitir a integração com objetos e, dessa forma, facilitar a construção de inventários quando você necessita que os itens se referenciem aos objetos ao serem clicados pelo jogador.

## Guia de utilização de objetos

Para um objeto poder ser utilizado como parâmetro no `InventoryBuilder` é necessário que ele implemente o `InventoryItem` ou o `InventorySlot`. Essas duas implementações possuem a função de atribuir um item para o objeto para ser construído o inventário com base no objeto.

* [`InventoryItem`]()

* [`InventorySlot`]()
