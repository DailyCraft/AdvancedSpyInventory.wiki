This page contains all the permissions managed by the plugin, so you can assign them to players at will, and restrict their actions with these and a plugin that allows you to manage this.

*The children of the permissions, are the permissions that will be given at the same time as the current permission, this makes it possible to reduce the amount of permissions that must be given.
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Children*</th>
  </tr>

  <tr>
    <td>advancedspyinventory.inventory</td>
    <td>Allows you to access to the /inventory command</td>
    <td />
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.view</td>
    <td>Allows you to inspect the players inventory</td>
    <td>advancedspyinventory.inventory</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.modify</td>
    <td>Allows you to modify player inventory</td>
    <td>advancedspyinventory.inventory.player.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.slot</td>
    <td>Allows you to modify the player selected slot</td>
    <td>advancedspyinventory.inventory.player.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.drop</td>
    <td>Allows you to force the player to drop held item</td>
    <td>advancedspyinventory.inventory.player.modify</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.health</td>
    <td>Allows you to see the player health</td>
    <td>advancedspyinventory.inventory.player.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.health.modify</td>
    <td>Allows you to modify the player health</td>
    <td>advancedspyinventory.inventory.player.health</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.health.modify.max</td>
    <td>Allows you to modify the player maximum health limit</td>
    <td>advancedspyinventory.inventory.player.health.modify</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.location</td>
    <td>Allows you to see the player's location</td>
    <td>advancedspyinventory.inventory.player.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.teleport</td>
    <td>Allows you to teleport to the player</td>
    <td>advancedspyinventory.inventory.player.location</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.teleport.others</td>
    <td>Allows you to teleport the player to you</td>
    <td>advancedspyinventory.inventory.player.teleport</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.xp</td>
    <td>Allows you to see the player experience</td>
    <td>advancedspyinventory.inventory.player.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.xp.modify</td>
    <td>Allows you to modify the player experience</td>
    <td>advancedspyinventory.inventory.player.xp</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.food</td>
    <td>Allows you to see the player's food level</td>
    <td>advancedspyinventory.inventory.player.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.player.food.modify</td>
    <td>Allows you to modify the player food level</td>
    <td>advancedspyinventory.inventory.player.food</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.entity.view</td>
    <td>Allows you to inspect the entities inventory</td>
    <td>advancedspyinventory.inventory</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.entity.modify</td>
    <td>Allows you to modify the entities inventory</td>
    <td>advancedspyinventory.inventory.entity.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.entity.health</td>
    <td>Allows you to see the entity health</td>
    <td>advancedspyinventory.inventory.entity.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.entity.health.modify</td>
    <td>Allows you to modify the entity health</td>
    <td>advancedspyinventory.inventory.entity.health</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.entity.health.modify.max</td>
    <td>Allows you to modify the entity maximum health limit</td>
    <td>advancedspyinventory.inventory.entity.health.modify</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.entity.location</td>
    <td>Allows you to see the entity's location</td>
    <td>advancedspyinventory.inventory.entity.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.entity.teleport</td>
    <td>Allows you to teleport the entity</td>
    <td>advancedspyinventory.inventory.entity.location</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.entity.teleport.others</td>
    <td>Allows you to teleport the entity to you</td>
    <td>advancedspyinventory.inventory.entity.teleport</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.entity.tamed</td>
    <td>Allows you to see if the entity is tamed</td>
    <td>advancedspyinventory.inventory.entity.view</td>
  </tr>
  <tr>
    <td>advancedspyinventory.enderchest</td>
    <td>Allows you to execute the /enderchest command and inspect his own inventory</td>
    <td />
  </tr>
  <tr>
    <td>advancedspyinventory.enderchest.modify</td>
    <td>Allows you to modify your own ender chest</td>
    <td>advancedspyinventory.enderchest</td>
  </tr>
  <tr>
    <td>advancedspyinventory.enderchest.others</td>
    <td>Allows you to inspect the ender chest of other players</td>
    <td>advancedspyinventory.enderchest</td>
  </tr>
  <tr>
    <td>advancedspyinventory.enderchest.others.modify</td>
    <td>Allows you to modify the ender chest of other players</td>
    <td>advancedspyinventory.enderchest.others</td>
  </tr>
</table>

### Entity information permission

There are also two other permissions, but are "dynamic", they allow access to information according to the entities.
<br>They are `advancedspyinventory.inventory.entity.information.<entity name>` and `advancedspyinventory.inventory.entity.information.<entity name>.modify` which have as children the first of these two permissions.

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
- `slime` &rarr; Size
- `snow_golem` &rarr; Wears a pumpkin?
- `strider` &rarr; Has saddle?
- `villager` &rarr; Type and profession
- `wolf` &rarr; Collar color