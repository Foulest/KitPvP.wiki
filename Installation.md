## Installation
This guide will help you install Vulture. Follow these steps to get started:

### Prerequisites
- Ensure that your Minecraft server runs on Spigot version 1.8.8 or 1.8.9. KitPvP is designed for these versions. If you need to download a compatible version of Spigot, we recommend visiting [PaperMC](https://papermc.io/downloads/all). Select `1.8.8` and download the latest build; KitPvP is compatible with `1.8.8` and `1.8.9`.

### Downloading KitPvP
1. Go to the [Releases page](https://github.com/Foulest/KitPvP/releases) of the KitPvP repository.
2. Download the latest version of KitPvP, typically named **`KitPvP-X.X.X.jar`**.

### Install the Dependencies
Before installing KitPvP, ensure the following dependencies are installed on your server:
- **[PlaceholderAPI](https://spigotmc.org/resources/placeholderapi.6245)**
- **[WorldGuard 6.1](https://dev.bukkit.org/projects/worldguard/files/2269654)**
- **[WorldEdit 6.1.9](https://dev.bukkit.org/projects/worldedit/files/2269655)**

### Define WorldGuard Regions
For optimal gameplay and safety, configure your WorldGuard regions as follows:
1. **Spawn Region**: Define a region (e.g., `spawn`) with `pvp` set to `deny`. This will be the non-PvP safe zone or spawn area.
2. **Warzone Region**: Ensure the `__global__` region or a specific warzone region covering the PvP areas has `pvp` set to `allow`.

### Stop Your Server
- Ensure you stop your server before installing the plugin to avoid conflicts or issues.

### Install the Plugin
1. Navigate to your Minecraft server's root directory.
2. Locate or create the `plugins` folder.
3. Place the downloaded `KitPvP.jar` file into the `plugins` folder.

### Start Your Server
- Start your Minecraft server. KitPvP will initialize automatically. Verify its presence by typing `plugins` into the console.

### Initial Configuration
- After starting your server with KitPvP for the first time, a `settings.yml` configuration file will be generated in the `plugins/KitPvP` folder.
- Customize this file to suit your server's requirements. Apply changes with `kitpvp reload` in the console.

### Set the Spawnpoint
To set the server's spawn point:
1. Use the command `/setspawn` at your desired spawn location.
2. By default, the spawn is set to coordinates `0.5, 64.0, 0.5`.

### Verifying the Installation
- Test the plugin's functionality responsibly, ideally in a controlled environment. The `kitpvp` command in-game provides additional options and commands.
- Monitor the server console or logs for any startup messages or potential issues involving KitPvP.

### Troubleshooting
- Confirm your server is running the correct version of Spigot and check for plugin conflicts.
- For further issues, consult the server logs for detailed error messages, and seek support by opening an issue in the [Issues section](https://github.com/Foulest/KitPvP/issues).