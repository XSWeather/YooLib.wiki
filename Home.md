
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

YooLib provides a flexible command registration and handling API.  
You can define commands using annotations and easily register them in your plugin.

### 1. Define a Command Class

Annotate your command class with `@CommandInfo` and your handler methods with `@CommandExecutor`:

```java
import dev.yooproject.yoolib.commands.*;
import org.bukkit.command.CommandSender;

@CommandInfo(
    name = "greet",
    aliases = {"hello", "hi"},
    permission = "myplugin.greet",
    description = "Sends a greeting"
)
public class GreetCommand {
    @CommandExecutor(args = {}, description = "Send a greeting")
    public boolean onGreet(CommandSender sender, String[] args) {
        sender.sendMessage("Hello from YooLib!");
        return true;
    }

    @CommandExecutor(args = {"reload"}, description = "Reloads the plugin")
    public boolean onReload(CommandSender sender, String[] args) {
        // reload logic here
        sender.sendMessage("Plugin reloaded!");
        return true;
    }
}
```

- `@CommandInfo`: Placed on the class, sets the command name, aliases, permission, and description.
- `@CommandExecutor`: Placed on methods, defines which arguments trigger this handler.

### 2. Register the Command

Register your command class in your plugin’s `onEnable`:

```java
@Override
public void onEnable() {
    new CommandRegister(this).registerCommand(GreetCommand.class);
}
```

### 3. Command Arguments and Subcommands

- Each method annotated with `@CommandExecutor` can specify an argument pattern (e.g., `args = {"reload"}`).
- YooLib will match the command input to the correct handler method based on the arguments.

### 4. Permissions

- If a permission is set in `@CommandInfo` or `@CommandExecutor`, the command will only execute for senders with that permission.

### 5. Example

**Registering a simple command:**

```java
@CommandInfo(name = "ping", description = "Ping command")
public class PingCommand {
    @CommandExecutor
    public boolean onPing(CommandSender sender, String[] args) {
        sender.sendMessage("Pong!");
        return true;
    }
}

// In onEnable:
new CommandRegister(this).registerCommand(PingCommand.class);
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