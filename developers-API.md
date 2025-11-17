
# FoliaCore API Documentation (v1.0)

## Introduction

Welcome to the FoliaCore Application Programming Interface (API). This API is engineered from the ground up as a lightweight, thread-safe, and Folia-native solution, designed specifically to operate within Folia's unique multithreaded environment.

The core philosophy of this API is to provide a stable "façade" design pattern. This façade serves as a unified and strictly controlled gateway to FoliaCore's underlying data and logic managers. This abstraction layer is essential for interoperability, permitting third-party plugins to safely access data and execute actions without risking cross-thread violations. Such violations are a primary source of data corruption, race conditions, and critical server instability within a multithreaded architecture.

---

## 1. Initial Setup and API Access

Proper integration is contingent upon listing `FoliaCore` as a formal dependency within your plugin's `plugin.yml` file. This declaration instructs the Bukkit classloader to load FoliaCore *prior* to your plugin, guaranteeing that the API's singleton instance is initialized and available for use when your plugin's `onEnable()` method is executed. Using `softdepend` is not supported and will result in a `NoClassDefFoundError` if your plugin attempts to access the API.

**plugin.yml Configuration**

```yaml
name: YourAwesomePlugin
version: 1.0
main: com.yourname.yourawesomeplugin.Main
api-version: '1.21'
folia-supported: true
depend: [FoliaCore] # <-- This dependency declaration is critical.
````

### Accessing the API Singleton Instance

It is recommended practice to retrieve and cache the API instance during your plugin's `onEnable()` lifecycle event. A robust check for the presence and activation of the FoliaCore plugin should be performed first to ensure system integrity and prevent `NullPointerException`s.

```java
import dev.ajaretro.foliaCore.api.FoliaCoreAPI;
import org.bukkit.plugin.java.JavaPlugin;

public class YourPlugin extends JavaPlugin {

    private FoliaCoreAPI foliaAPI;

    @Override
    public void onEnable() {
        // Verify that FoliaCore is installed and enabled on the server
        if (getServer().getPluginManager().getPlugin("FoliaCore") == null) {
            getLogger().severe("FoliaCore dependency not found. This plugin is required for operation.");
            getLogger().severe("YourAwesomePlugin will now be disabled.");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }

        // Retrieve the static API instance
        this.foliaAPI = FoliaCoreAPI.get();
        getLogger().info("Successfully hooked into the FoliaCore API!");
        
        // The 'foliaAPI' instance is now available for safe use throughout your plugin
    }

    /**
     * Provides external access to the cached FoliaCore API.
     * @return The FoliaCoreAPI singleton instance, or null if the plugin failed to enable.
     */
    public FoliaCoreAPI getFoliaAPI() {
        return this.foliaAPI;
    }
}
```

-----

## 2\. API Philosophy: Ensuring Thread Safety

The Folia architecture dictates that all data associated with an entity (such as a Player) is exclusively "owned" by the specific thread that governs that entity's current geographical region. Consequently, any attempt to directly access or modify data from another player (e.g., `target.sendMessage()` or `target.getInventory()`) from a different thread is a severe violation of this data ownership model. Such an attempt will result in an `UnsupportedOperationException` or a similar crash as the server actively defends against this unsafe operation.

**Unsafe (Incorrect) Implementation:**

```java
// WARNING: This operation is not thread-safe and will cause a server crash on Folia.
Player admin = ...; // Assumed to be in Region-Thread A
Player target = Bukkit.getPlayer("SomePlayer"); // 'target' may exist in Region-Thread B

if (target != null) {
    // This call attempts to read/write data (the inventory) owned by Thread B
    // from Thread A. This creates a race condition and is explicitly blocked by Folia.
    admin.openInventory(target.getInventory()); // <-- CRITICAL CROSS-THREAD VIOLATION
}
```

**The Safe (Correct) FoliaCore Implementation:** All methods exposed via the `FoliaCoreAPI` are guaranteed to be thread-safe. They achieve this in two ways:

1.  **Data Retrieval:** They utilize concurrent data structures (e.g., `ConcurrentHashMap`) for high-performance, non-blocking, and thread-safe retrieval of read-only data.

2.  **Data Modification:** They employ Folia's intrinsic schedulers (e.g., `player.getScheduler()`) to delegate any action or data modification. The task is safely "posted" to the correct entity-owned thread, ensuring the operation is executed in a safe and sequential manner.

-----

## 3\. API Modules & Code Examples

The following provides a functional breakdown of the API's primary components and their intended use cases.

### ChatManager

Provides thread-safe, instantaneous read access to player social data, such as mute status and block lists.

**Retrieve Manager:** `ChatManager chat = foliaAPI.getChatManager();`

**Use Case:** Validating a player's ability to participate in an auction system.

```java
Player player = event.getPlayer();
UUID playerUuid = player.getUniqueId();

// Example 1: Check mute status before allowing a player to list an item
if (foliaAPI.getChatManager().isPlayerMuted(playerUuid)) {
    player.sendMessage("You are muted and cannot post new auctions.");
    event.setCancelled(true);
    return;
}

// Example 2: Check if the seller is blocked by the buyer before allowing a transaction
if (foliaAPI.getChatManager().isBlocked(sellerUuid, buyerUuid)) {
    player.sendMessage("You cannot purchase from a player who has you blocked.");
    return;
}
```

### TeleportManager (Homes & TPA)

Provides thread-safe access to player-set homes and their associated metadata, such as permission-based limits.

**Retrieve Manager:** `TeleportManager teleports = foliaAPI.getTeleportManager();`

**Use Case:** Displaying a player's available homes in a custom command.

```java
Player player = ...;

// Retrieve a read-only, thread-safe map of the player's homes
Map<String, Home> playerHomes = foliaAPI.getTeleportManager().getHomes(player.getUniqueId());

// Retrieve the player's specific home limit, respecting permission nodes
int maxHomes = foliaAPI.getTeleportManager().getMaxHomes(player);

player.sendMessage("Your Homes (" + playerHomes.size() + "/" + (maxHomes == Integer.MAX_VALUE ? "Unlimited" : maxHomes) + "):");
for (String homeName : playerHomes.keySet()) {
    player.sendMessage("- " + homeName);
}
```

### TeamManager

Provides access to the team and party system, enabling thread-safe validation of player relationships.

**Retrieve Manager:** `TeamManager teams = foliaAPI.getTeamManager();`

**Use Case:** Implementing friendly-fire prevention for a custom spell or ability in an event.

```java
// Inside an EntityDamageByEntityEvent handler for a custom spell
if (event.getEntity() instanceof Player victim && event.getDamager() instanceof Player damager) {
    
    // This is a fast, thread-safe lookup from a ConcurrentHashMap
    Team damagerTeam = foliaAPI.getTeamManager().getTeam(damager.getUniqueId());
    
    // Validate if the damager is in a team AND the victim is a member of that same team
    if (damagerTeam != null && damagerTeam.isMember(victim.getUniqueId())) {
        damager.sendMessage("Your spell fizzles! You cannot harm a member of your team.");
        event.setCancelled(true);
    }
}
```

### KitManager

Provides thread-safe methods for interacting with the kit and cooldown system.

**Retrieve Manager:** `KitManager kits = foliaAPI.getKitManager();`

**Use Case:** Granting a kit as a vote reward and checking its cooldown status first.

```java
Player player = ...;
Kit voteKit = foliaAPI.getKitManager().getKit("vote");

if (voteKit == null) {
    getLogger().warning("The 'vote' kit is missing or failed to load.");
    return;
}

// Check the player's cooldown status for this specific kit
if (foliaAPI.getKitManager().isOnCooldown(player.getUniqueId(), voteKit)) {
    long remaining = foliaAPI.getKitManager().getRemainingCooldown(player.getUniqueId(), voteKit);
    // Note: TimeUtil is an internal FoliaCore utility.
    player.sendMessage("You have already claimed your vote reward! Time remaining: " + TimeUtil.formatDuration(remaining));
} else {
    // The giveKit method is safe and handles inventory space checks,
    // dropping items safely at the player's location if their inventory is full.
    foliaAPI.getKitManager().giveKit(player, voteKit);
    player.sendMessage("You have received the vote kit!");
}
```

### WarpManager

Provides thread-safe access to the list of all server-defined warp points.

**Retrieve Manager:** `WarpManager warps = foliaAPI.getWarpManager();`

**Use Case:** Constructing a custom GUI containing only the warps that a specific player has permission to use.

```java
// Retrieve all registered warps from the manager's concurrent map
Collection<Warp> allWarps = foliaAPI.getWarpManager().getAllWarps();

// Filter the collection based on the player's specific permissions
// This ensures your GUI only displays relevant and accessible locations.
List<Warp> allowedWarps = allWarps.stream()
    .filter(warp -> player.hasPermission("foliacore.warp.all") || player.hasPermission("foliacore.warp." + warp.name().toLowerCase()))
    .toList();

// 'allowedWarps' can now be used to safely populate a custom inventory GUI
for (Warp warp : allowedWarps) {
    // ... add warp representation to GUI ...
}
```

### MarkerManager (GPS)

Provides thread-safe access to the player-defined, personal waypoint (marker) system. This is distinct from the server-wide `WarpManager`.

**Retrieve Manager:** `MarkerManager markers = foliaAPI.getMarkerManager();`

**Use Case:** Retrieving and displaying a player's list of saved personal markers.

```java
Player player = ...;

// Retrieve a read-only, thread-safe map of this specific player's markers
Map<String, Marker> playerMarkers = foliaAPI.getMarkerManager().getMarkers(player.getUniqueId());

if (playerMarkers.isEmpty()) {
    player.sendMessage("You have not saved any markers. Use /marker set <name>.");
} else {
    player.sendMessage("Your Saved Markers:");
    for (String markerName : playerMarkers.keySet()) {
        player.sendMessage("- " + markerName);
    }
}
```

Thank you for integrating with FoliaCore.

```
```