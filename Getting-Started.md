# First steps

To get started with Fast Config API, you need to create an instance of the class `FastConfig` during your mod's initialization.

Here are examples of how you should implement it:
- Fabric: 
  ```java
  public class MyMod implements ModInitializer {
      public static FastConfig CONFIG;

      @Override
      public void onInitialize() {
          /* ... */
          Path configPath = FabricLoader.getInstance().getConfigDir();
          CONFIG = new FastConfig(configPath);
      }
  }
  ```
- Forge:
  ```java
    @Mod(MyMod.MOD_ID)
    public class MyMod {
        public static FastConfig CONFIG;

        public MyMod() {
            /* ... */
            Path configPath = FMLPaths.GAMEDIR.get().resolve(FMLConfig.defaultConfigPath());
            CONFIG = new FastConfig(configPath);
        }
    }

  ```