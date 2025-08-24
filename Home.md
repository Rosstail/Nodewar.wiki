Welcome to the NodeWar wiki!

Nodewar is a plugin that able admin to create some battlefields with the worldguard regions ! Players can join or create an empire, fight eachothers in order to conquer the territories, giving them advantages with the regions flags !

## Pages
* [Commands and permissions](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-Commands-and-Permissions)
* [Default config.yml](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-Default-Config.yml)
* [Spltiting config.yml](https://github.com/Rosstail/Nodewar/wiki/Splitting-Config.yml)
* [Language and placeholders](https://github.com/Rosstail/Nodewar/wiki/Language-system-and-placeholders)
* [Data storage](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-Data-storage)
* [Managing territories](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-Manage-territories)
  * [Objectives and Rewards](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-Managing-territories-%E2%80%90-Objectives-and-Rewards)
* [Teams](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-Teams)
* [Bossbar](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-BossBar)
* [Battlefield](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-Battlefields)
* [Webmap](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-Hook-with-Webmap)
* [API](https://github.com/Rosstail/Nodewar/wiki/2.0-%E2%80%90-API)

## Getting Started

Dependencies:
* Region systems (mandatory)
  * Worldedit AND Worldguard
* A permission plugin compatible with Vault (Mandatory)
  * GroupManager
  * Luckperms
* Webmap(s) (optional)
  * Dynmap
  * SquareMap (Alpha)
  * BlueMap (Alpha)
* PlaceholdersAPI (Optional)
* Towny (Optional)
* UltimateClans (optional)
* Vault (Optional)

1. Download nodewar-2.0.0.jar from [Nodewar - Spigot](https://www.spigotmc.org/resources/nodewar.98373/)
2. Add the jar to the `plugins/` folder in your server
3. Be sure to have a permission plugin, Worldedit and worldguard installed in your server.
4. (Re-) Start your server

A folder named `Nodewar/` will be created on server startup.

***

## F.A.Q.

#### Q. How can I contact the developper or do some bug report ?
> Ask on this website by creating an issue
> Ask me on this discord server : [https://discord.gg/5g4fWeHAJD](https://discord.gg/5g4fWeHAJD)

#### Why is a permission plugin mandatory ?
> Because Worldguard use either player name or permission group name to determine if you are a member/owner of a region. It is easier, faster and more robust to use only one group name than a list of player names.
> This will change upon Worldguard 7.1 releases (when, I don't know).