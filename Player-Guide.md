# EconomyAPI

**A lightweight, developer-friendly economy backbone for Hytale servers.**

EconomyAPI is a core utility designed to handle the "heavy lifting" of currency management. It provides a centralized system for storing, retrieving, and modifying player balances, allowing other mods to focus on features like shops, auctions, or land claims without worrying about a centralized money system.

It also acts as a **bridge**, ensuring that mods built with this API can seamlessly interact with other economy systems.



## 🎮 For Players

By itself, this mod is a **Library/Dependency**. It doesn't add items or blocks to the game world. You likely need this because another mod you enjoy (like a Shop or Trading mod) uses it to manage money.

### Features
* **Mob Bounties:** Earn money automatically by killing mobs.
* **Global Support:** Works across different economy plugins via Bridge Mode.
* **Easy API Intigration:** Easy to implement into your own mod.

### Available Commands
| Command | Description | Permission |
| :--- | :--- | :--- |
| `/economy` | Check the credits for this mod. | `economyapi.user.command.economy` |
| `/balance [player]` | Check a player's balance. | `economyapi.user.command.balance` |
| `/pay <player> <amount>` | Pay another player. | `economyapi.user.command.pay` |
| `/baltop` | View the top 5 richest players | `economyapi.user.command.baltop` |
| `/eco stats` | Shows some cool stats about the server's economy | `economyapi.user.command.stats` |
| `/setbalance <player> <amount>` | Set a player's balance | `economyapi.admin.command.setbalance` |
| `/deposit <player> <amount>` | Gives the player money | `economyapi.admin.command.deposit` |
| `/withdraw <player> <amount>` | Takes money from a player | `economyapi.admin.command.withdraw` |
| `/eco save` | Force save all economy data | `economyapi.admin.command.forcesave` |


## 📦 Installation

1. Download the `EconomyAPI.jar`.
2. Place it into your server's `mods` folder.
3. Restart the server.



## ⚙️ Configuration

The configuration file allows you to set starting balances and bridge to other systems.

```json
{
  "currencyPrefix": "$",
  "logRetentionDays": 7,
  "startingBalance": 500.0,
  "bridgeMode": "none",
  "formatType": "US",
  "disableMobKillRewards": false,
  "disablePlayerKillRewards": false,
  "rewards": {
    "mobKillMin": 5.0,
    "mobKillMax": 10.0,
    "playerKillMin": 50.0,
    "playerKillMax": 75.0
  },
  "storageType": "json",
  "mongodb": {
    "uri": "mongodb://localhost:27017",
    "database": "economyapi"
  },
  "mysql": {
    "uri": "mysql://localhost:3306",
    "database": "economyapi",
    "username": "economyuser",
    "password": "economyPassword"
  }
}
```

### Bridge Modes:
If you are using another economy mod, you can bridge EconomyAPI to use its data by setting the **brideMode** in the config to one of these values:
* none/internal just uses the built in economy
* [TheEconomy](https://www.curseforge.com/hytale/mods/theeconomy)
* [EcoTale](https://www.curseforge.com/hytale/mods/ecotale)
* [HyEssentialsX](https://www.curseforge.com/hytale/mods/hyessentialsx)
* [VaultUnlocked](https://www.curseforge.com/hytale/mods/vaultunlocked) (This can be used to connect to any other economy mod that supports VaultUnlocked)

### Storage Types:
When using the internal provider you can specify where to save the balances
* Json (Default): Saves the balances in a file in the mods data folder
* MySQL: Stores the data inside a MySQL database (Needs to be filled in below)
* MongoDB: Stores the data inside a MongoDB database (Needs to be filled in below)

### Format Type:
This can be either set to EU or US to change how the mod formats values:
* US: 1,234.00 or 1.2k
* EU: 1.234,00 or 1,2k