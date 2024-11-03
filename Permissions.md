This page contains all the permissions managed by the plugin, so you can assign them to players at will, and restrict their actions with these and a plugin that allows you to manage this.

*The children of the permissions, are the permissions that will be given at the same time as the current permission, this makes it possible to reduce the amount of permissions that must be given.

| Name                                                    | Description                                            | Children*                                           |
| ------------------------------------------------------- | ------------------------------------------------------ | --------------------------------------------------- |
| advancedspyinventory.inventory                          | Allows you to access to the /inventory command         |                                                     |
| advancedspyinventory.inventory.player.view              | Allows you to inspect the players inventory            | advancedspyinventory.inventory                      |
| advancedspyinventory.inventory.player.modify            | Allows you to modify player inventory                  | advancedspyinventory.inventory.player.view          |
| advancedspyinventory.inventory.player.slot              | Allows you to modify the player selected slot          | advancedspyinventory.inventory.player.view          |
| advancedspyinventory.inventory.player.drop              | Allows you to force the player to drop held item       | advancedspyinventory.inventory.player.modify        |
| advancedspyinventory.inventory.player.health            | Allows you to see the player health                    | advancedspyinventory.inventory.player.view          |
| advancedspyinventory.inventory.player.health.modify     | Allows you to modify the player health                 | advancedspyinventory.inventory.player.health        |
| advancedspyinventory.inventory.player.health.modify.max | Allows you to modify the player maximum health limit   | advancedspyinventory.inventory.player.health.modify |
| advancedspyinventory.inventory.player.location          | Allows you to see the player's location                | advancedspyinventory.inventory.player.view          |
| advancedspyinventory.inventory.player.teleport          | Allows you to teleport to the player                   | advancedspyinventory.inventory.player.location      |
| advancedspyinventory.inventory.player.teleport.others   | Allows you to teleport the player to you               | advancedspyinventory.inventory.player.teleport      |
| advancedspyinventory.inventory.player.xp                | Allows you to see the player experience                | advancedspyinventory.inventory.player.view          |
| advancedspyinventory.inventory.player.xp.modify         | Allows you to modify the player experience             | advancedspyinventory.inventory.player.xp            |
| advancedspyinventory.inventory.player.food              | Allows you to see the player's food level              | advancedspyinventory.inventory.player.view          |
| advancedspyinventory.inventory.player.food.modify       | Allows you to modify the player food level             | advancedspyinventory.inventory.player.food          |
| advancedspyinventory.inventory.entity.view              | Allows you to inspect the entities inventory           | advancedspyinventory.inventory                      |
| advancedspyinventory.inventory.entity.modify            | Allows you to modify the entities inventory            | advancedspyinventory.inventory.entity.view          |
| advancedspyinventory.inventory.entity.health            | Allows you to see the entity health                    | advancedspyinventory.inventory.entity.view          |
| advancedspyinventory.inventory.entity.health.modify     | Allows you to modify the entity health                 | advancedspyinventory.inventory.entity.health        |
| advancedspyinventory.inventory.entity.health.modify.max | Allows you to modify the entity maximum health limit   | advancedspyinventory.inventory.entity.health.modify |
| advancedspyinventory.inventory.entity.location          | Allows you to see the entity's location                | advancedspyinventory.inventory.entity.view          |
| advancedspyinventory.inventory.entity.teleport          | Allows you to teleport the entity                      | advancedspyinventory.inventory.entity.location      |
| advancedspyinventory.inventory.entity.teleport.others   | Allows you to teleport the entity to you               | advancedspyinventory.inventory.entity.teleport      |
| advancedspyinventory.inventory.entity.tamed             | Allows you to see if the entity is tamed               | advancedspyinventory.inventory.entity.view          |
| advancedspyinventory.enderchest                         | Allows you to execute the /enderchest command and inspect his own inventory |                                |
| advancedspyinventory.enderchest.modify                  | Allows you to modify your own ender chest              | advancedspyinventory.enderchest                     |
| advancedspyinventory.enderchest.others                  | Allows you to inspect the ender chest of other players | advancedspyinventory.enderchest                     |
| advancedspyinventory.enderchest.others.modify           | Allows you to modify the ender chest of other players  | advancedspyinventory.enderchest.others              |

### Entity information permission

There are also two other permissions, but are "dynamic", they allow access to information according to the entities.\
They are `advancedspyinventory.inventory.entity.information.<entity name>` and `advancedspyinventory.inventory.entity.information.<entity name>.modify` which have as children the first of these two permissions.

For example, with the first permission, if you replaced `<entity name>` with `fox`, you will be able to see the color of the fox's fur, if you do the same but with the second permission, you will be able to see the color of its fur but also modify it by just clicking on the slot that indicates it.

If you don't want to have differentiations between the different entities you can use the `advancedspyinventory.inventory.entity.information` and `advancedspyinventory.inventory.entity.information.modify` permissions.

All concerned entities by these permissions are:
- `allay` &rarr; Owner and is playing dead?
- `axolotl` &rarr; Variant
- `bat` &rarr; Is awake?
- `bee` &rarr; Beehive location, honey level and bees number. Has nectar? and Has its stinger?
- `cat` &rarr; Type and collar color
- `creeper` &rarr; Is charged?
- `fox` &rarr; Type
- `goat` &rarr; Is Screaming? and has horns?
- `iron_golem` &rarr; Is created by a player?
- `llama` &rarr; Type
- `mooshroom` &rarr; Variant
- `panda` &rarr; Gene and hidden gene
- `phantom` &rarr; Size
- `pig` &rarr; Has saddle?
- `rabbit` &rarr; Type
- `salmon` &rarr; Type
- `slime` &rarr; Size
- `snow_golem` &rarr; Wears a pumpkin?
- `strider` &rarr; Has saddle?
- `villager` &rarr; Type and profession
- `wolf` &rarr; Collar color