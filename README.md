> **Atlas425 fork, branch `26.3`** - Chest Tracker for Minecraft 26.3 (Fabric).
>
> Upstream [JackFred2/ChestTracker](https://github.com/JackFred2/ChestTracker) is archived. This branch is based on
> [ponuing's unofficial port](https://github.com/ponuing/ChestTracker) (branch `26.3`, LGPL-3.0), which did the actual
> 26.x porting work; credit for that goes to ponuing and contributors (e.g. r13ard). Changes in this fork are build/toolchain
> updates (Loom 1.19, Gradle 9.8.2, Fabric Loader 0.20.1, Fabric API 0.168.0+26.3, current Jade/ShulkerBoxTooltip/ModMenu)
> and building Where Is It / JackFredLib from source instead of ponuing's GitHub Packages.
>
> **Building:** Where Is It and JackFredLib are resolved from `mavenLocal()` first. Build them with Java 25:
> 1. `ponuing/JackFredLib` branch `26.3`: `NEW_TAG=v0.10.6+26.3 ./gradlew publishToMavenLocal`
> 2. [`Atlas425/WhereIsIt`](https://github.com/Atlas425/WhereIsIt) branch `26.3`: `NEW_TAG=v2.7.5.2+26.3 ./gradlew publishToMavenLocal`
> 3. This repo: `./gradlew build` -> `build/libs/chesttracker-*.jar` (embeds Where Is It, JackFredLib and Searchables).

# Chest Tracker (Unofficial port)
---
## **Unofficial port** for new versions Minecraft, as the original author hasn't updated the mod for a long time. [Original Mod](https://modrinth.com/mod/chest-tracker).
---
A client-sided storage system. Press **Y** to search for items, and the **GRAVE** key ``` ` ``` to open the GUI.

![An example image of Chest Tracker highlighting results, and showing names above chests](https://i.imgur.com/jfAfFDh.png)

![The main Chest Tracker GUI](https://i.imgur.com/45pBNFJ.png)

![A GIF recording on the inventory button to access the Chest Tracker GUI. Can now be moved around by users.](https://i.imgur.com/66sTTRg.gif)

[Other Images](https://modrinth.com/mod/chest-tracker-port/gallery)

## 📥 Requirements
- [Fabric API](https://modrinth.com/mod/fabric-api)
- [YACL](https://modrinth.com/mod/yacl)

Chest Tracker embeds [Where Is It](https://modrinth.com/mod/where-is-it-port), [JackFredLib](https://github.com/ponuing/JackFredLib) and [Searchables](https://modrinth.com/mod/searchables).

## ⭐ Features
- Saving of items on the client, allowing it to work on Realms and multiplayer servers.
- Displays custom names of containers in the world (can be disabled under the Memory Bank Settings).
- Integration with:
  - [REI](https://modrinth.com/mod/rei), [JEI](https://modrinth.com/mod/jei), and [EMI](https://modrinth.com/mod/emi) via Where Is It; see it's usage section
  - [Shulker Box Tooltip](https://modrinth.com/mod/shulkerboxtooltip) - Show Ender Chest contents on the client
  - [WTHIT](https://modrinth.com/mod/wthit) & [Jade](https://modrinth.com/mod/jade) - Show contents of container you're looking at. Contains it's own plugin settings.
  - [Litematica](https://modrinth.com/mod/litematica) - Quick search buttons, and adding Ender Chest and nearby containers to the material list.
- Custom handling for:
  - Hypixel Skyblock (private island + ender chest).
  - Hypixel SMP
## 📖 Usage
Press Y to search by an Item Stack; this uses Where Is It's keybind.

Press GRAVE ```[ ` ]``` to open the main GUI. In the GUI, click an item to search for it in your current dimension. Use the search bar and it's various filters to narrow down your search.
