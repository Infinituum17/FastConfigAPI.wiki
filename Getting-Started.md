# Creating a Fast Config

To get started with Fast Config API, you need to create an instance of the `FastConfig` class during your mod's initialization.

Let's start by defining a variable `configPath` that will contain the path of Minecraft's config directory:
- Fabric: 
  ```java
  Path configPath = FabricLoader.getInstance().getConfigDir();
  ```
- Forge:
  ```java
  Path configPath = FMLPaths.GAMEDIR.get().resolve(FMLConfig.defaultConfigPath());
  ```
- Architectury API:
  ```java
  Path configPath = Platform.getConfigFolder();
  ```

Next we can use this path to define a FastConfig:
```java
FastConfig config = new FastConfig(configPath);
```

The `FastConfig` class' constructor could also accept another parameter, a `subDirectoryName`:
```java
FastConfig config = new FastConfig(configPath, "mymod-subdirectory");
```

By initializing your class like this, you will get access to the main directory of configs (`configPath`), but also to the subdirectory (every missing directory is created when the constructor is called).

## What is a Fast Config object?

A `FastConfig` object represents a directory that you can manipulate to make, delete or modify configs. Every Fast Config is strictly linked to the directory that we passed in when we initialized the object (and also the sub-directory, if we passed in a name).

## Fast Config usage

