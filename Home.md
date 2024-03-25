# Welcome to the Fast Config API wiki!

This wiki is used to show the main utilities and features of this API. If you would add / delete / edit something, create a pull request describing your idea!

# Installation

Based on your development environment you can install this mod in different ways:

## Forge-Only/NeoForge-Only environments:
If you are developing a Forge/NeoForge mod and want install this mod, you can:

Add it through [curse-maven](https://www.cursemaven.com/) to your `dependencies` block:
```gradle
api fg.deobf("curse.maven:fastconfigapi-990853:<version>")
```
------
Add it through [modrinth-maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to your `dependencies` block:
```gradle
api fg.deobf("maven.modrinth:fastconfigapi:<version>")
```
------
Add my Maven repository to your `repositories` block:
```gradle
maven {
    name = "Infinituum Mod Resources"
    url = "https://raw.githubusercontent.com/Infinituum17/ModResources/main/maven/"
}
```
Add the mod directly to your `dependencies` block:
```gradle
implementation fg.deobf("infinituum.fastconfigapi:fastconfigapi-forge:<version>")
```
Or:
```gradle
implementation fg.deobf("infinituum.fastconfigapi:fastconfigapi-neoforge:<version>")
```
<br/>

## Fabric-Only environment:
If you are developing a Fabric mod and want to install this mod, you can:

Add it through [curse-maven](https://www.cursemaven.com/) to your `dependencies` block:
```gradle
modApi("curse.maven:fastconfigapi-990853:<version>")
```
------
Add it through [modrinth-maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to your `dependencies` block:
```gradle
modApi("maven.modrinth:fastconfigapi:<version>")
```
------
Add my Maven repository to your `repositories` block:
```gradle
maven {
    name = "Infinituum Mod Resources"
    url = "https://raw.githubusercontent.com/Infinituum17/ModResources/main/maven/"
}
```
Add the mod directly to your `dependencies` block:
```gradle
modImplementation("infinituum.fastconfigapi:fastconfigapi-common:<version>")
```