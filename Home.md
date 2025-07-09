
# YooLib

YooLib is a lightweight, flexible library for Bukkit/Spigot plugins.  
It provides easy-to-use APIs for GUIs, progress bars, boss bars, entities, async utilities, and command registration.

**Features:**
- Simple integration
- Powerful GUI system
- Entity and boss bar management
- Async utilities
- Command framework
- Flexible configuration system

---

## Getting Started

1. **Add YooLib to your project**  
   Add the YooLib jar to your plugin’s dependencies.

2. **Register GUI events**  
   In your plugin’s `onEnable`:
   ```java
   @Override
   public void onEnable() {
       YooGuiManager.register(this);
   }
   ```

---

## Features

- [GUI System](#gui-system)
- [Progress Bars](#progress-bars)
- [Boss Bars](#boss-bars)
- [Entities](#entities)
- [Async Utilities](#async-utilities)
- [Command Framework](#command-framework)
- [Configuration System](#configuration-system)

---

## GUI System

YooLib provides a flexible GUI API for creating custom inventories.

**Basic GUI:**
```java
YooGui gui = new YooGui(27, "My GUI");
gui.setItem(0, new ItemStack(Material.DIAMOND), event -> {
    event.getWhoClicked().sendMessage("You clicked a diamond!");
});
gui.open(player);
```

**Paginated GUI:**
```java
YooPaginatedGui paginated = new YooPaginatedGui(54, "Paged GUI");
paginated.addContent(itemStack, event -> { /* handle click */ });
paginated.open(player);
```

**Inventory Scheme:**  
Use `YooInventoryScheme` to design GUIs with masks and bind items to characters.

---

## Progress Bars

Show progress bars to players.

```java
YooProgressBar bar = YooProgressBar.create("Loading...");
bar.setProgress(0.5);
bar.addPlayer(player);
bar.setVisible(true);
```

---

## Boss Bars

Create and manage boss bars.

```java
YooBossBar bossBar = YooBossBar.create("Boss Fight", BarColor.RED, BarStyle.SOLID);
bossBar.setProgress(1.0);
bossBar.addPlayer(player);
bossBar.setVisible(true);
```

---

## Action Bars & Title Bars

Send action bar or title messages.

```java
YooActionBar actionBar = YooActionBar.create("Hello!");
actionBar.addPlayer(player);
actionBar.setVisible(true);

YooTitleBar titleBar = YooTitleBar.create("Title", "Subtitle");
titleBar.addPlayer(player);
titleBar.setVisible(true);
```

---

## Entities

YooLib provides a builder for custom entities (NPCs, pets, projectiles, etc).

```java
YooEntity npc = new YooEntityBuilder()
    .type(YooEntityType.NPC)
    .customName("Trader")
    .location(location)
    .build()
    .spawn(location);
```

---

## Async Utilities

Run async tasks and handle futures.

```java
AsyncFuture<String> future = AsyncFuture.supplyAsync(() -> "Hello");
future.thenAccept(result -> {
    // runs when done
});
```

---

## Command Framework

Register and handle commands easily.

```java
public class MyCommand extends Command {
    @Override
    public String getName() { return "mycmd"; }
    @Override
    public String getDescription() { return "My command"; }
    @Override
    public String getUsage() { return "/mycmd"; }
    @Override
    public String getPermission() { return "myplugin.use"; }
    @Override
    public void execute(CommandSender sender, String[] args) {
        sender.sendMessage("Command executed!");
    }
}

// Register in onEnable
CommandRegister.registerCommand(this, new MyCommand());
```

---

## Configuration System

YooLib provides a flexible configuration system supporting YAML, JSON, and Properties formats.  
You can easily map config files to Java classes using annotations.

### 1. Define Your Config Class

Annotate your config class with `@ConfigurationFile` and its fields with `@ConfigField`:

```java
import dev.yooproject.yoolib.configuration.*;

@ConfigurationFile(file = "config.yml", format = ConfigFormat.YAML)
public class MyConfig {
    @ConfigField(comment = "The welcome message")
    public String welcomeMessage = "Hello, player!";

    @ConfigField
    public int maxPlayers = 20;
}
```
- `file`: Path to the config file (relative to your plugin folder).
- `format`: Config format (`YAML`, `JSON`, or `PROPERTIES`). Default is `YAML`.
- `@ConfigField`: Optionally specify a custom path or comment.

### 2. Load the Config

Call `ConfigurationManager.load()` in your plugin:

```java
public class MyPlugin extends JavaPlugin {
    public MyConfig config;

    @Override
    public void onEnable() {
        config = ConfigurationManager.load(this, MyConfig.class);
        getLogger().info("Welcome: " + config.welcomeMessage);
    }
}
```
- If the file does not exist, it will be created with default values from your class.
- If the file exists, values are loaded and mapped to your fields.

### 3. Save the Config

To save changes back to the file:

```java
ConfigurationManager.save(this, config);
```

### 4. Reload the Config

To reload from disk:

```java
ConfigurationManager.reload(this, config);
```

### 5. Supported Formats

- **YAML**: `config.yml`
- **JSON**: `config.json`
- **PROPERTIES**: `config.properties`

Just change the `format` in `@ConfigurationFile` and the file extension.

### 6. Advanced: Custom Providers

You can register your own config provider:

```java
ConfigurationManager.registerProvider(ConfigFormat.YAML, new MyCustomYamlProvider());
```

---

### Example: JSON Config

```java
@ConfigurationFile(file = "settings.json", format = ConfigFormat.JSON)
public class Settings {
    @ConfigField
    public boolean debug = false;
}
```

---

### Annotations Reference

- `@ConfigurationFile(file, format)`: On class. Sets file name and format.
- `@ConfigField(path, comment)`: On field. Sets config path and optional comment.