# Welcome to the Fast Config API wiki! (WIP)

This wiki is used to show the main utilities and features of this API. If you would add / delete / edit something, create a pull request describing your idea!

# Installation

Based on your development environment you can install this mod in different ways:

## Forge-Only/NeoForge-Only environments
If you are developing a Forge/NeoForge mod and want install this mod, you can:

Add it through [curse-maven](https://www.cursemaven.com/) to your `dependencies` block:
```gradle
api fg.deobf("curse.maven:fastconfigapi-990853:<mc_version>-<version>")
```
------
Add it through [modrinth-maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to your `dependencies` block:
```gradle
api fg.deobf("maven.modrinth:fastconfigapi:<mc_version>-<version>")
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
api fg.deobf("infinituum.fastconfigapi:fastconfigapi-forge:<mc_version>-<version>")
```
Or:
```gradle
api fg.deobf("infinituum.fastconfigapi:fastconfigapi-neoforge:<mc_version>-<version>")
```
<br/>

## Fabric-Only environment
If you are developing a Fabric mod and want to install this mod, you can:

Add it through [curse-maven](https://www.cursemaven.com/) to your `dependencies` block:
```gradle
modApi("curse.maven:fastconfigapi-990853:<mc_version>-<version>")
```
------
Add it through [modrinth-maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to your `dependencies` block:
```gradle
modApi("maven.modrinth:fastconfigapi:<mc_version>-<version>")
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
modApi("infinituum.fastconfigapi:fastconfigapi-fabric:<mc_version>-<version>")
```
<br/>

## Architectury (common)
If you are developing an Architectury mod and want to install this mod, you can:

Add my Maven repository to your `repositories` block:
```gradle
maven {
    name = "Infinituum Mod Resources"
    url = "https://raw.githubusercontent.com/Infinituum17/ModResources/main/maven/"
}
```
Add the mod directly to your `dependencies` block (common):
```gradle
modApi("infinituum.fastconfigapi:fastconfigapi-common:<mc_version>-<version>")
```

Then, for each Modloader you're supporting, you have to add a specific dependency to this mod (see sections above).