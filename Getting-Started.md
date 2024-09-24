# Getting Started

If you haven't already included the mod in your project, check out the [Installation](https://github.com/Infinituum17/FastConfigAPI/wiki#installation) section.

## Creating a Fast Config

To create a Fast Config you simply annotate the class you're using as a [template](#template-classes) with the [@FastConfig](https://github.com/Infinituum17/FastConfigAPI/blob/main/common/src/main/java/infinituum/fastconfigapi/api/annotations/FastConfig.java) annotation.

Thanks to the Forge/NeoForge Modloading API and [Void Lib](https://github.com/Infinituum17/VoidLib) on Fabric, annotations are automatically discovered and registered.

Now, if you start your game, you'll notice that a file will be automatically created inside the corresponding `config` directory!

## Customizing your Fast Config

There are many options that you can use to customize your config:

### Defining a config file name

__By default__, if you don't specify this option, the [template class](#template-classes)' name (converted to snake case) will be used as the config file's name.

To define a different name you can use the `fileName` option of the @FastConfig annotation:

```java
@FastConfig(fileName = "my-config") // Now the config file's name will be 'my-config'
```

### Choosing a different file extension (serializer)

__By default__, if you don't specify this option, the platform-specific serializer will be used:

| ModLoader | Serializer     |
| --------- | -------------- |
| Forge     | TOMLSerializer |
| NeoForge  | TOMLSerializer |
| Fabric    | JSONSerializer |

To define a different serializer you can use the `serializer` option of the @FastConfig annotation:

```java
@FastConfig(serializer = JSONSerializer.class) // Now the config file's extension will be '.json'
```

### Choosing a specific side

__By default__, if you don't specify this option, the config will be available on the COMMON side (both client and server).

The side will also be appended to the file name when writing it to disk, so that you can distinguish between files with the same name but from different sides.

To define a different side on which the config will be available, you can use the `side` option of the @FastConfig annotation:
```java
@FastConfig(side = FastConfig.Side.CLIENT) // Now the config will be only available on the client side
```

### Defining a custom subdirectory

__By default__, if you don't specify this option, the config will not have a custom subdirectory.

To define a custom subdirectory you can use the `subdirectory` option of the @FastConfig annotation:
```java
@FastConfig(subdirectory = "mymod") // The config file will now be stored in the 'mymod' subdirectory of the main config directory.
```

### Choosing a specific loader

Check out [this](#loaders) section to learn about loaders.

__By default__, if you don't specify this option, the config will use the DEFAULT loader.

To define a custom loader you can use the `loader` option of the @FastConfig annotation:
```java
@FastConfig(loader = @Loader(...)) // The config file will use our custom loader...
```

## Loaders

Loaders are custom annotations' values used to define a specific way to load the config file **initially**.

These are the available loader types and their purpose:

### Default loader

The `DEFAULT` loader will be used when no other loader is defined: it loads data from the [template class](#template-classes)' fields default values and writes it to disk.

This loader will also be used when another type of loader doesn't work properly or as expected.

### URL loader

The `URL` loader is used to load data from (almost) any website: it automatically creates and sends a GET request to a specified URL and loads the class with the contents of the response.

#### Limitations

For safety purposes there are some limitations on which websites we can send the GET request to and also some time limitations:
- Only domains that have the `https://` protocol can be used;
- The request is sent when the game reloads and can take max _10 seconds_;

---

### Choosing a custom Loader

__By default__, if you don't specify this option, any config will use the DEFAULT loader.

When defining a @FastConfig annotation, the field `loader` can be set to a custom loader:
```java
@FastConfig(loader = @Loader(...)) // The config file will use our custom loader...
```

The @Loader annotation has some options:

#### Choosing a loader type

__By default__, if you don't specify this option, any config will use the DEFAULT type.

To choose a custom type you can use the `type` option of the @Loader annotation:
```java
@Loader(type = Loader.Type.URL) // The loader will use the URL type
```

#### Silently fail option

__By default__, if you don't specify this option, any config will report every failure during config loading.

To suppress all messages of incoming failures during loading the `silentlyFail` option of the @Loader annotation can be set to `true`:
```java
@Loader(silentlyFail = true) // The loader will silently fail in case of any error
```

#### Specifying a target

__By default__, the DEFAULT type will not check this field. This is an option mainly used with custom Loaders.

The `Loader.Type.URL` uses this field to define the endpoint to which the request is sent:
```java
@Loader(type = Loader.Type.URL, target = "https://raw.githubusercontent.com/...")
```

#### Specifying a deserializer

__By default__, if you don't specify this option, the loaded content will be parsed with the defined serializer (see [this section](#choosing-a-different-file-extension-serializer)) or with the default platform serializer.

This option is particularly useful if the content we're trying to load doesn't match the serializer we're using.

**For example**: We're trying to load a json file from GitHub but we're using the default NeoForge serializer (TOMLSerializer).

We're sending a request with this annotation: 
```java
@FastConfig(loader = @Loader(type = Loader.Type.URL, target = "https://raw.githubusercontent.com/..."))
```

Executing this will result in an error and the "default" values of the config will be used instead of the ones downloaded.

This happens because the serializers don't match:
- NeoForge uses `TOMLSerializer`
- To load a json file we should use the `JSONSerializer`

By specifying a `deserializer`, we will use it instead of the serializer when the config is loaded **initially**.

In our case:
```java
@FastConfig(loader = @Loader(type = Loader.Type.URL, target = "https://raw.githubusercontent.com/...", deserializer = JSONSerializer.class))
```

This will tell the loader that the downloaded file should **initially** be parsed with `JSONSerializer`, after which the deserializer value will be overwritten by the serializer value (so that writing / reading from disk is done with the correct serializer).

## Template classes

A template class is simply a class that should have some default values set for each field it defines and also specifies all the needed methods used generally to interact with it.

Depending on each serializer:
- Fields that aren't initialized:
  - Can be set to a default value (generally primitives);
  - Can be excluded from serialization (generally objects);
- Fields that contain a null value:
  - Can be set to a default value (generally primitives);
  - Can be excluded from serialization;

Example:
```java
@FastConfig
class MyConfig {
    boolean accepted = false; // This will be serialized
    int age;                  // This will (generally) NOT be serialized
    
    public boolean isAccepted() {
        return accepted;
    }
}
```

### Excluding fields from serialization

To exclude a field from being serialized you should use the `transient` keyword.

Example:
```java
@FastConfig
class MyConfig {
    boolean accepted = false;                    // This will be serialized
    transient UUID secretUUID = new UUID("..."); // This will NOT be serialized
    
    public boolean isAccepted() {
        return accepted;
    }
}
```