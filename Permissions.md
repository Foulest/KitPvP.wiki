## Permissions
KitPvP provides a variety of commands to enhance the PvP experience on your Minecraft server. Each command has an associated permission, allowing you to control who can access specific functionalities. This guide details the permissions required for each KitPvP command.

### Overview of Permissions
Understanding permissions is crucial for managing access to various KitPvP commands on your server. Below is a breakdown of the available permissions:

#### `kitpvp.armorcolor`
- **Permission for:** /armorcolor
- **Description:** Allows players to change the color of their armor.
- **Usage:** Testing experimental armor colors when creating new kits.
- **Default:** false

#### `kitpvp.balance`
- **Permission for:** /balance
- **Description:** Allows players to check their balance.
- **Usage:** Essential for all players to keep track of their in-game currency.
- **Default:** true

#### `kitpvp.bounties`
- **Permission for:** /bounty
- **Description:** Allows players to use the bounty command.
- **Usage:** Useful for players interested in placing or viewing bounties.
- **Default:** true

#### `kitpvp.bounties.place`
- **Permission for:** /bounty <player> <amount>
- **Description:** Allows players to place bounties on other players.
- **Usage:** Ideal for players who want to engage in setting bounties.
- **Default:** false

#### `kitpvp.clearkit`
- **Permission for:** /clearkit
- **Description:** Allows players to clear their kit.
- **Usage:** Important for players wanting to change or remove their current kit.
- **Default:** true

#### `kitpvp.clearkit.others`
- **Permission for:** /clearkit <player>
- **Description:** Allows players to clear other players' kits.
- **Usage:** Recommended for admins or moderators managing kit usage.
- **Default:** false

#### `kitpvp.combattag`
- **Permission for:** /combattag
- **Description:** Allows players to see their combat tag timer.
- **Usage:** Useful for all players to understand their combat engagement status.
- **Default:** true

#### `kitpvp.ecogive`
- **Permission for:** /ecogive <player> <amount>
- **Description:** Allows players to give money to other players.
- **Usage:** Typically reserved for server administrators for balance adjustments.
- **Default:** false

#### `kitpvp.ecoset`
- **Permission for:** /ecoset <player> <amount>
- **Description:** Allows players to set other players' balances.
- **Usage:** Typically reserved for server administrators for balance adjustments.
- **Default:** false

#### `kitpvp.ecotake`
- **Permission for:** /ecotake <player> <amount>
- **Description:** Allows players to take money from other players.
- **Usage:** Typically reserved for server administrators for balance adjustments.
- **Default:** false

#### `kitpvp.kitenchanter`
- **Permission for:** /kitenchanter
- **Description:** Allows players to use the kit enchanter.
- **Usage:** Essential for players who wish to upgrade their kits with enchantments.
- **Default:** true

#### `kitpvp.kitselector`
- **Permission for:** /kits
- **Description:** Allows players to use the kit selector.
- **Usage:** Fundamental for all players to select and use different kits.
- **Default:** true

#### `kitpvp.kitshop`
- **Permission for:** /kitshop
- **Description:** Allows players to use the kit shop.
- **Usage:** Important for players to access and acquire new kits.
- **Default:** true

#### `kitpvp.pay`
- **Permission for:** /pay <player> <amount>
- **Description:** Allows players to pay other players.
- **Usage:** Useful for all players for in-game currency transactions.
- **Default:** true

#### `kitpvp.potions`
- **Permission for:** /potions
- **Description:** Allows players to use potions.
- **Usage:** Crucial for players who prefer potion healing in PvP encounters.
- **Default:** true

#### `kitpvp.reload`
- **Permission for:** /kitpvp reload
- **Description:** Allows players to reload the config.
- **Usage:** Should be limited to server administrators for configuration management.
- **Default:** false

#### `kitpvp.setspawn`
- **Permission for:** /setspawn
- **Description:** Allows players to set the spawn.
- **Usage:** Reserved for server administrators to establish the primary spawn location.
- **Default:** false

#### `kitpvp.soup`
- **Permission for:** /soup
- **Description:** Allows players to use soup.
- **Usage:** Essential for players who prefer soup healing in PvP gameplay.
- **Default:** true

#### `kitpvp.spawn`
- **Permission for:** /spawn
- **Description:** Allows players to use the spawn command.
- **Usage:** Useful for all players to quickly return to the server's main area.
- **Default:** true

#### `kitpvp.stats`
- **Permission for:** /stats
- **Description:** Allows players to see their stats.
- **Usage:** Important for players to track their PvP performance and achievements.
- **Default:** true

#### `kitpvp.bypasslimit`
- **Permission for:** No Command
- **Description:** Allows players to bypass the kit limit.
- **Usage:** Suitable for premium players or staff with special privileges.
- **Default:** false

#### `kitpvp.modify`
- **Permission for:** No Command
- **Description:** Allows players to modify the map.
- **Usage:** Typically limited to server builders or admins for map maintenance and updates.
- **Default:** false

### Assigning Permissions
Use your server’s permission management system or plugin to assign these permissions. Permissions can be granted to individual users or groups based on your server setup and requirements.

#### Example:
Using a permissions plugin, you might add a permission like so:

```
groups:
  admin:
    permissions:
      - kitpvp.armorcolor
      - kitpvp.bounties.place
      - kitpvp.clearkit.others
      - kitpvp.ecogive
      ... (other permissions as needed)
```

### Best Practices
- **Limit Access:** Only grant permissions to trusted staff members. Some commands can significantly impact gameplay and player experience.
- **Regular Audits:** Periodically review who has access to these permissions to maintain server security and integrity.

### Seeking Help
For assistance with permissions setup or general inquiries about KitPvP permissions, open an issue in the [Issues section](https://github.com/Foulest/KitPvP/issues) on GitHub.