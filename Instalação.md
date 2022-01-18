Para a instalação do projeto é necessário a implementação do [Jitpack](https://jitpack.io/#SrBlecaute01/InventoryHelper)
para que possa ser adicionado em seu projeto como uma dependência.

Você pode obter as instruções de instalação diretamente do Jitpack [aqui](https://jitpack.io/#SrBlecaute01/InventoryHelper)

## Maven

![Snapshot](https://img.shields.io/jitpack/v/github/SrBlecaute01/InventoryHelper?label=Snapshots&color=lime_green)

Adicionando o Jitpack como repositório no maven:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Adicionando o projeto como dependência no Maven:

```xml
<dependencies>
    <dependency>
        <groupId>com.github.SrBlecaute01</groupId>
        <artifactId>InventoryHelper</artifactId>
        <version>${VERSION}</version>
    </dependency>
</dependencies>
```

## Gradle

Adicionando o Jitpack como repositório no gradle:

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
```

Adicionando o projeto como dependência no Gradle:

```gradle
dependencies {
    implementation 'com.github.SrBlecaute01:InventoryHelper:{VERSION}'
}
```