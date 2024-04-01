# Creating a Fast Config

To get started with Fast Config API, we need to create an instance of the `FastConfig` class during your mod's initialization.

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

By initializing our class like this, we'll get access to the main directory of configs (`configPath`), but also to the subdirectory (every missing directory is created when the constructor is called).

## What is a Fast Config object?

A `FastConfig` object represents a directory that we can manipulate to make, delete or modify configs. Every Fast Config is strictly linked to the directory that we passed in when we initialized the object (and also the subdirectory, if we passed in a name).

## Usage

### Getting a Fast Config File
We can get a Fast Config File by calling the method `config.getConfigFile(MyConfig.class)`. This will return a config file based on the class that we passed in. See [Creating a Config file](https://github.com/Infinituum17/FastConfigAPI/wiki/Getting-Started#creating-a-config-file) section for more info on how to create a Config class that is accepted as a parameter by this method.

### Creating a subdirectory after initialization
If we've already initialized the config without specifying a subdirectory, we can create a subdirectory using the method `config.createSubDirConfig("mymod-subdirectory")`.

### Get the subdirectory's FastConfigFile
If we initialized the FastConfig object or we've created a subdirectory later (See [Creating a subdirectory after initialization](https://github.com/Infinituum17/FastConfigAPI/wiki/Getting-Started#creating-a-subdirectory-after-initialization)) we can get a Fast Config File associated with the subdirectory by using the method `config.getSubDirConfig()`.

# Creating a Config file

Creating a valid config file is simple: we need to create a class that has 2 constructors and all config fields as attributes of the class.

For example:
```java
class MyConfig {
    public int ticks = 100;
    private String playerName = "Infinituum17";
    /* ... */

    public MyConfig() {}
    public MyConfig(int ticks, String playerName) {
        this.ticks = ticks;
        this.playerName = playerName;
    }
}
```