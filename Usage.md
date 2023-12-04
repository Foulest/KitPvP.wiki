## Usage
KitPvP is a comprehensive PvP enhancement plugin for Minecraft servers running on Spigot 1.8.9. This guide will assist you in effectively utilizing KitPvP to enhance your server's PvP experience.

### Getting Started
Once KitPvP is installed on your server, familiarize yourself with its various kits, commands, and configuration options.

### Accessing KitPvP Commands
KitPvP offers a comprehensive range of commands that enhance the PvP experience on your server. Below is a list of all available commands and their functionalities:

- `/balance`: Displays your current balance. 
- `/balance <player>`: Displays the balance of the specified player.

- `/bounty`: View current bounties.
- `/bounty <set> <player> <amount>`: Set a bounty on a player.

- `/clearkit`: Clears your current kit.
- `/clearkit <player>`: Clears the kit of the specified player.

- `/combattag`: Displays your current combat tag status.

- `/ecogive <player> <amount>`: Give a specified amount of currency to a player.
- `/ecoset <player> <amount>`: Set a player's balance to a specified amount.
- `/ecotake <player> <amount>`: Take a specified amount of currency from a player.

- `/kitenchanter`: Opens the kit enchantment menu.

- `/kits`: Opens the kit selection menu.

- `/kitshop`: Opens the kit shop where you can purchase kits.

- `/pay <player> <amount>`: Pay a specified amount of currency to another player.

- `/potions`: Access potion-related kits.

- `/soup`: Access soup-related kits.

- `/kitpvp reload`: Reloads the KitPvP configuration files.

- `/spawn`: Teleports you to the spawn point.

- `/setspawn`: Sets the server's main spawn point.

- `/stats`: Displays your PvP statistics.

These commands are designed to provide players and administrators with control over the PvP aspects of their gameplay. Make sure to use these commands responsibly and in accordance with server rules.

*Note: Be sure to review the [permissions](https://github.com/Foulest/KitPvP/wiki/Permissions) required to use these commands.*

### Configuration File
Customize KitPvP's behavior and features through the `settings.yml` file located in the `plugins/KitPvP` directory. Key configurable settings include:

- **Spawn Settings**: Define the exact spawn point in the game world, including coordinates and orientation (yaw and pitch).

- **Economy Rewards**: Set the number of coins (`coins-on-kill`) and experience points (`exp-on-kill`) players receive for each kill.

- **Killstreak Rewards**: Configure rewards for killstreaks, such as additional coins and experience points. You can enable or disable killstreaks and set the bonuses they provide.

- **Kits Configuration**:
  - **Starting Coins**: Define the initial amount of coins players receive.
  - **Individual Kit Settings**: Each kit (e.g., Archer, Burrower, Cactus) can be individually configured with options such as:
    - **Enabled**: Toggle the availability of each kit.
    - **Premium-Only**: Restrict certain kits to premium players only.
    - **Cost**: Set the in-game currency cost for each kit.

- **Premium Features**:
  - **Enabled**: Toggle the premium features system.
  - **Rank and Permissions**: Define the premium rank name and the associated permission node.
  - **Store Link**: Provide a link to where players can purchase premium ranks.
  - **Kit Limit for Non-Premium Players**: Limit the number of kits accessible to non-premium players.
  - **Premium-Only Bounties**: Set bounties as a feature exclusive to premium players.

- **Database Configuration**: Configure the details for connecting to a MySQL database, including host, user credentials, database name, and port.

This configuration file offers extensive customization options to tailor the KitPvP experience to your server's unique needs. Be sure to handle sensitive information, such as database credentials, with care.

### Updating KitPvP
Keep your server up-to-date with the latest versions of KitPvP by visiting the [Releases page](https://github.com/Foulest/KitPvP/releases). Regular updates provide new features, bug fixes, and optimizations.

### Seeking Help
For support, questions, or to report bugs, please use the [Issues section](https://github.com/Foulest/KitPvP/issues) on GitHub. Community feedback is essential for the ongoing development and improvement of KitPvP.