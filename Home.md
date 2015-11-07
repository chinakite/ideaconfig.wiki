IdeaConfig主要用于在J2EE项目中读取Properties类型的配置文件。

推荐使用方法：

1. 在某个类中定义一个静态变量用于读取配置文件：
```java
private static IdeaConfiguration config = new IdeaConfiguration();
```
2. 实现一个initConfig方法，例如：
```java
public synchronized static void initConfig(String configPath) {
        if(!config.isInited()) {
            config.initConfig(configPath);
        }else{
            throw new IdeaWxException(IdeaWxExceptionCode.WX_CONFIG_INIT_DUPLICATE, "Duplicate init config file");
        }
    }
```
3. 实现读取属性的方法，例如：
```java
public static String get(String key, String defaultValue) {
        if(!config.isInited()) {
            initConfig(DEFAULT_CONFIG_FILENAME);
        }
        return config.get(key, defaultValue);
    }
```

其他的事情IdeaConfig都会帮你搞定的，比如它会自动检测classpath下有没有相应的配置文件，如果没有则去WEB-INF下检测有没有配置文件。