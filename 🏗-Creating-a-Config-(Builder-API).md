## Builder
ShadowConfig uses a fluent builder to define and load configs.
Key moment here is a what a class you use for config. Here si all classes-configs, and each has his own Builder:
SCJsonConfig, SCJsoncConfig, SCTomlConfig, SCYamlConfig.

Here is simple example of creating

```java
var commonRandomConfig = SCJsonConfig.Builder.builder(RandomConfig.class)
                        .defaults(new RandomConfig())
                        .modId(ShadowConfig.MOD_ID)
                        .side(ConfigSide.COMMON)
                        .build();
```

All the Builders returns the BaseShadowConfig from "FormatConfig" class, what has all functions with config what you need, but if you need special methods from this, just cast it directrly:

```java
var commonRandomConfig = (SCJsonConfig<RandomConfig>) SCJsonConfig.Builder.builder(RandomConfig.class)
                        .defaults(new RandomConfig())
                        .modId(ShadowConfig.MOD_ID)
                        .side(ConfigSide.COMMON)
                        .build();
```


**Required data for Config:**

```Class<T> clazz``` - What a class type use to deserialize from files,

```T defaults``` - Default Instance of your class what used to serialize to files,

```String modId``` - Config name, you can put any String for this, or ModId of your mod; 


**Optional data for Config:**

```ConfigSide side``` - Side of client-server interaction, the config will throw an error when used on the opposite side of the interaction (except for initialization, it will be canceled). Default: ConfigSide.COMMON,

```Pah path``` - Path where config will be created. You can use it for custom folders or special path what you want. Default path is just a minecraft config directory,

```ObjectMapper mapper``` - ObjectMapper (Jackson) used for interaction with your config. Each config have his own mapper, but you will insert your own mapper, also you can take default mapper from ShadowConfig.getDeafult*Mapper, additionally configure him and insert in builder.

Basic process after creating config is a init() method, what:

- Create paths;
- Create file and write it, if file is absent;
- Else try to migrate file to new version, or restore integrity;
- Read file to currentConfig object;

After that you gain full config with file, default value what used to create config, and current value deserialized from file.
 
## Config class

RandomConfig class is any of "Config Class" you can create. I **recommend to create class**, not record, for Annotations use to fields.

Here is **RandomConfig like a test config** from repository:
```java
public class RandomConfig
{
    @ConfigComment("Just a random commentary for random value And... next string of comment")
    public String randomValue = "random";

    @ConfigComment("Just a random commentary for random value TWO")
    public String randomValueTwo = "randomTwo";

    public List<Integer> randomIntValues = new ArrayList<>(List.of(5, 4, 2, 3, 1));

    public Map<String, Double> randomMapValues = new HashMap<>(Map.of("value1", 1.111, "value2", 2.222));

    public boolean trueValue = true;

    public boolean falseValue = false;

    @ConfigComment("Finally it ready to release!")
    public String additionalValue = "HAHAHA I DO IT!";

    public RandomConfig() {}
}
```

## Annotation

In the previous example you can see _@ConfigComment_ annotation, is used in mod for creating comment where it need.

Of all formats, **_json_** is only what don`t support comments by his syntax - remaining formats will be work correctly.