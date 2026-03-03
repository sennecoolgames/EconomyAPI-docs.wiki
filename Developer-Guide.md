# EconomyAPI

**A lightweight, developer-friendly economy backbone for Hytale servers.**

EconomyAPI is a core utility designed to handle the "heavy lifting" of currency management. It provides a centralized system for storing, retrieving, and modifying player balances, allowing other mods to focus on features like shops, auctions, or land claims without worrying about a centralized money system.

It also acts as a **bridge**, ensuring that mods built with this API can seamlessly interact with other economy systems.


## 👨‍💻 For Developers

Stop reinventing the wheel! Use **EconomyAPI** as your server's single source of truth for currency.

### Why use EconomyAPI?
EconomyAPI is a simple to understand economy mod that makes your mod accecible for players even if they want to use another economy mod. I helps you focus on features instead of implementing multiple economy systems into your mod.

### Implementation Example:
```java
import com.sennecoolgames.economyapi.EconomyAPI; 

EconomyAPI eco = EconomyAPI.getAPI("MyPlugin");

// Get balance
double wallet = eco.getBalance(uuid);

// Set balance
eco.setBalance(uuid, amount, reason)

// Deposit (add money)
eco.deposit(uuid, 100.0, "Optional Reason");

// Withdraw (Returns false if the user doesn't have enough money)
if (eco.withdraw(uuid, 50.0, "Purchased" + item)) {
    player.sendMessage("Transaction successful!");
} else {
    player.sendMessage("You do not have enough money");
}

// Transfer
if (eco.transfer(uuid, to_uuid, amount, reason)) {
    player.sendMessage("Transaction successful!");
} else {
    player.sendMessage("You do not have enough money");
}

// Formatting tools
String formattedBal = eco.format(amount);      // e.g. 1k, 1m, 1t
String formattedBal = eco.formatShort(amount); // e.g. 1,000.00 or 1.000,00

// Get configuration
String prefix = eco.getEcoPrefix();       // e.g. $, £
String config = eco.getConfig(configKey); // Get any config value

// Get a Map of all balances and the UUID of this player
Map<UUID, Double> allBalances = eco.getAllBalances();   // Only works with internal provider

// Get the player name from the UUID or the UUID from the player name
String playerName = eco.getCacheUsername(playerUuid);
UUID playerUUID = eco.getCacheUuid(playerName);

// Get a list of the most recent logs
List<String> recentLogs = eco.getLogs(amount);
```
## 📝 Logging

We provide you with the option to add reasons to deposits, withdrawals and setbalance and we suggest adding these and not just leaving them empty. It is not hard but it makes debugging or finding exploits way easier because the reason of the transaction also gets logged.

## 💿 Ecosystem

> **Get your mod featured on here!** Just send me a message via curseforge or via discord (sennecoolgames) to be added to the list.
* [Simple Banker](https://curseforge.com/hytale/mods/simplebanker)
* [Simple Gambler](https://curseforge.com/hytale/mods/simplegambler)
* [Rankup System](https://curseforge.com/hytale/mods/rankup-system)

