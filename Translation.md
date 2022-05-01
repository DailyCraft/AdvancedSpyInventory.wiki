### Translation system

In this help, you will find everything you need to use the translation system offered by this plugin.
This innovative translation system allows messages displayed in-game to match the language in which the player is playing.

To begin with, in the plugin folder is another file called `config.yml` with two parameters related to the language system that you can change.
The first is `default_language`, you can change this value to any language supported in Minecraft, this allows you to modify the language in which the plugin's messages are displayed in the console, but also for another use, in connection with the second parameter.
The second parameter is `dynamic_language` which set to `false` allows to deactivate the functionality which allows the automatic change according to the language in which the player is playing; the displayed language will be the one registered in `default_language`.

If you want to add a language, create a file in the folder `lang` in the plugin folder with the in-game locale code of a language (which can be found [here](https://minecraft.fandom.com/wiki/Language#Languages)); don't forget to make your file in `.json` otherwise it won't work.
Then copy and paste all the lines below "The English translations are:" and translate.

Please do not touch the keywords that are between double quotes before the `:`, but translate only what is after the `:`, without removing double quotes.
Inside the given translation, you will find `§` followed by a character, this corresponds to the color system implemented by Minecraft (the `&` character also works).

You will also find `%` character with a set (or only a letter) of symbols that allow dynamic text to be added, please do not change the number there is per translation.
The different types you will find are:
<br>`%s` which will add a string
<br>`%f` which will add a floating point number
<br>`%d` which will add an integer

For the `%f`, you will find `,.2` which allows for a customized display, the comma will allow the grouping of the digits, and the `.2` will allow there to be two digits after the comma.

If in a translation, there is two (or more) times a dynamic value and your language requires the inversion of its values, you must add between the `%` and the letter the number of the index of the value followed of `$`.
Example:
<br>English translation: "%s text in english %d"
<br>Your language translation: "%2$d text in your language %1$s"

The English translations are :
```json
{
  "command": {
    "player": "§cThe UUID is not one of a player",
    "played_before": "§cThe player never connected to the server",
    "console": "§cThis command can only be used by players",
    "inventory.player": "§cYou don't have permission to open the inventory of players",
    "inventory.entity": "§cYou don't have permission to open the inventory of entities",
    "enderchest.other": "§cYou don't have permission to open the ender chest of other players",
    "config": {
      "help": {
        "schema": "§7%s §e%s §7\u2192 §a%s",
        "config": "Modify or reload configuration values",
        "translation": "Get or reload the list of currently translated languages",
        "help": "Show this help",
        "config.fields": "See the current value of a field in the configuration or modify it",
        "config.reload": "Reload configuration from file",
        "translation.list": "See the list of languages currently translated",
        "translation.reload": "Reload translations from files",
        "title": {
          "global": "§e=== [§aConfig Help §e- §aGeneral§e] ===",
          "config": "§e=== [§aConfig Help §e- §aConfig§e] ===",
          "translation": "§e=== [§aConfig Help §e- §aTranslation§e] ==="
        }
      },
      "boolean": "§cThe value must be 'true' or 'false'",
      "not_translated": "§cThe language isn't translated, the displayed language will be english (en_us)",
      "reload": "Reload complete!",
      "translated": "Translated languages:",
      "offline_players": "Display offline players in the tab completer for the /inventory and /enderchest commands",
      "translation": "Look 'lang/help.txt' for more infos",
      "value": "Actual value: %s",
      "modify_not_allowed": "§cYou don't have permission to modify the config"
    }
  },

  "interface": {
    "entity": {
      "title": "§l%s§r's Inventory",
      "clear": "§cClear Inventory",
      "close": "Close",
      "health": {
        "": "Health: §a%,.2f §7/ §a%,.2f",
        "modify": "§aLeft click §7to modify §eplayer health",
        "modify.max": "§aRight click §7to modify §eplayer max health"
      },
      "location": "Location",
      "world": "World: §a%s §7(type: §2%s§7)",
      "world.environment": {
        "normal": "Overworld",
        "nether": "Nether",
        "the_end": "End",
        "custom": "Custom"
      },
      "x": "X: §a%,.2f",
      "y": "Y: §a%,.2f",
      "z": "Z: §a%,.2f",
      "yaw": "Yaw: §e%,.2f",
      "pitch": "Pitch: §e%,.02f",
      "teleport": "\u2192 §aClick§7 to §eteleport",
      "tamed": "Tamer: §a%s",
      "untamed": "Untamed",
      "modify": "§cYou do not have permission to modify the inventory"
    },
    "player": {
      "experience": "Experience: §a%,.2f",
      "experience.modify": "§aClick §7to modify the §eexperience level",
      "food": {
        "level": "Food Level: §a%,d",
        "saturation": "Food Saturation: §a%,.2f",
        "level.modify": "§aLeft Click §7to modify the §efood level",
        "saturation.modify": "§aRight Click §7to modify the §efood saturation"
      },
      "enderchest": "Open his §5ender chest",
      "own": "§cYou cannot modify your own inventory"
    },
    "enderchest": {
      "title": "%s's Ender Chest",
      "clear": "§cClear Ender Chest",
      "inventory": "Open his inventory",
      "modify": "§cYou do not have permission to modify the ender chest"
    },
    "information": {
      "modify": "\u2192 §aClick§7 to §emodify",
      "switch": "\u2192 §aClick§7 to §eswitch",
      "selected": "§cAlready Selected",
      "select": "§aClick to select",
      "back": "§cBack"
    },
    "villager": {
      "profession": {
        "": "Profession: §a%s",
        "none": "Unemployed",
        "armorer": "Armorer",
        "butcher": "Butcher",
        "cartographer": "Cartographer",
        "cleric": "Cleric",
        "farmer": "Farmer",
        "fisherman": "Fisherman",
        "fletcher": "Fletcher",
        "leatherworker": "Leatherworker",
        "librarian": "Librarian",
        "mason": "Mason",
        "nitwit": "Nitwit",
        "shepherd": "Shepherd",
        "toolsmith": "Toolsmith",
        "weaponsmith": "Weaponsmith"
      },
      "type": {
        "": "Type: §a%s",
        "desert": "Desert",
        "jungle": "Jungle",
        "plains": "Plains",
        "savanna": "Savanna",
        "snow": "Snow",
        "swamp": "Swamp",
        "taiga": "Taiga"
      },
      "specifications": {
        "": "Specifications",
        "title": "%s's Specifications",
        "profession": "Modify the villager profession",
        "type": "Modify the villager type",
        "not_selectable": "You don't have permission to select another"
      }
    },
    "sheep": {
      "title": "%s wool color",
      "color": {
        "": "Wool color: %s%s",
        "white": "White",
        "orange": "Orange",
        "magenta": "Magenta",
        "light_blue": "Light Blue",
        "yellow": "Yellow",
        "lime": "Lime",
        "pink": "Pink",
        "gray": "Gray",
        "light_gray": "Light Gray",
        "cyan": "Cyan",
        "purple": "Purple",
        "blue": "Blue",
        "brown": "Brown",
        "green": "Green",
        "red": "Red",
        "black": "Black"
      }
    },
    "donkey.no_chest": "The animal has currently no chest",
    "llama": {
      "color": "Llama color",
      "creamy": "§eCreamy",
      "white": "§fWhite",
      "brown": "§6Brown",
      "gray": "Gray"
    },
    "iron_golem.player_creation": "Created by a player",
    "iron_golem.natural_creation": "Not created by a player, it spawned naturally",
    "fox": {
      "type": "Fox Type",
      "red": "§6Red",
      "snow": "§fArctic"
    },
    "panda.gene": "Gene: §a%s",
    "panda.hidden_gene": "Hidden Gene: §a%s",
    "horse.chestplate": "§cUnavailable for this type of entity",
    "slime.size": "Slime size: §a%,d",
    "snowman.pumpkin": {
      "": "Has a pumpkin on his head",
      "yes": "§aYes",
      "no": "§cNo"
    }
  },

  "sign": {
    "health": ["§1Enter new", "§1§lhealth value"],
    "health.max": ["§1Enter new", "§1§lmax health value"],
    "experience": ["§1Enter new", "§1§lexperience amount"],
    "food.level": ["§1Enter new", "§1§lfood level"],
    "food.saturation": ["§1Enter new", "§1§lfood saturation"],
    "slime": ["§1Enter new", "§1§lslime size"]
  },

  "item": {
    "helmet": "Slot to modify the helmet",
    "chestplate": "Slot to modify the chestplate",
    "leggings": "Slot to modify the leggings",
    "boots": "Slot to modify the boots",
    "main_hand": "Slot to modify item in main hand",
    "off_hand": "Slot to modify item in secondary hand",
    "saddle": "Slot to put or not the saddle",
    "horse_armor": "Slot to modify the horse armor",
    "llama_decor": "Slot to modify the llama decor",
    "description": "If you see this it means that there are no items in this slot",
    "warning": "§cEven if the texture is not displayed in game, it is still saved in the game code"
  },

  "permission": {
    "inventory": {
      "": "Allows you to access to the /inventory command",
      "player": {
        "view": "Allows you to inspect the players inventory",
        "modify": "Allows you to modify player inventory",
        "health": "Allows you to see the player health",
        "health.modify": "Allows you to modify the player health",
        "health.modify.max": "Allows you to modify the player maximum health limit",
        "location": "Allows you to see the player's location",
        "teleport": "Allows you to teleport to player location",
        "xp": "Allows you to see the player experience",
        "xp.modify": "Allows you to modify the player experience",
        "food": "Allows you to see the player's food level",
        "food.modify": "Allows you to modify the player food level"
      },
      "entity": {
        "view": "Allows you to inspect the entities inventory",
        "modify": "Allows you to modify the entities inventory",
        "health": "Allows you to see the entity health",
        "health.modify": "Allows you to modify the entity health",
        "health.modify.max": "Allows you to modify the entity maximum health limit",
        "location": "Allows you to see the entity's location",
        "teleport": "Allows you to teleport the entity location",
        "tamed": "Allows you to see if the entity is tamed",
        "information": "Allows you to see more information about '%s'",
        "information.modify": "Allows you to modify the information that can be seen with advancedspyinventory.inventory.entity.information for '%s'"
      }
    },
    "enderchest": {
      "": "Allows you to execute the /enderchest command and inspect his own inventory",
      "modify": "Allows you to modify your own ender chest",
      "others": "Allows you to inspect the ender chest of other players",
      "others.modify": "Allows you to modify the ender chest of other players"
    },
    "config": {
      "": "Allows you to access to /asy command and see config values",
      "modify": "Allows you to modify values in config and to reload it"
    }
  }
}
```