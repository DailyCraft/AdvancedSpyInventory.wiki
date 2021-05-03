Welcome to the AdvancedSpyInventory wiki !

Here you will find all commands, permissions, help on interfaces and the language system.

<table>
  <caption>Commands</caption>

  <tr>
    <th>Name</th>
    <th>Aliases</th>
    <th>Description</th>
  </tr>

  <tr>
    <td>/inventory &lt;Player&gt;</td>
    <td>inv, i</td>
    <td>Open inventory of players</td>
  </tr>

  <tr>
    <td>/enderchest [Player]</td>
    <td>ec, e</td>
    <td>Open enderchest of players</td>
  </tr>
</table>

<table>
  <caption>Permissions</caption>

  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Childrens</th>
  </tr>

  <tr>
    <td>advancedspyinventory.inventory</td>
    <td>Allows you to execute the /inventory command</td>
    <td />
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.modify</td>
    <td>Allows you to modify player inventory</td>
    <td>advancedspyinventory.inventory</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.clear</td>
    <td>Allows you to clear player inventory</td>
    <td>advancedspyinventory.inventory.modify</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.location</td>
    <td>Allows you to see the player's location</td>
    <td>advancedspyinventory.inventory</td>
  </tr>
  <tr>
    <td>advancedspyinventory.inventory.location.teleport</td>
    <td>Allows you to teleport to player location</td>
    <td>advancedspyinventory.inventory.location</td>
  </tr>
  <tr>
    <td>advancedspyinventory.enderchest</td>
    <td>Allows you to execute the /enderchest command</td>
    <td />
  </tr>
  <tr>
    <td>advancedspyinventory.enderchest.modify</td>
    <td>Allows you to modify your own ender chest</td>
    <td>advancedspyinventory.enderchest</td>
  </tr>
  <tr>
    <td>advancedspyinventory.enderchest.others</td>
    <td>Allows you to open the ender chest of other players</td>
    <td>advancedspyinventory.enderchest</td>
  </tr>
  <tr>
    <td>advancedspyinventory.enderchest.others.modify</td>
    <td>Allows you to modify the ender chest of other players</td>
    <td>advancedspyinventory.enderchest.others</td>
  </tr>
  <tr>
    <td>advancedspyinventory.enderchest.clear</td>
    <td>Allows you to clear the ender chests</td>
    <td>advancedspyinventory.enderchest.modify</td>
  </tr>
  <tr>
    <td>advancedspyinventory.entityinventory</td>
    <td>Allows you to see the inventory of entities</td>
    <td />
  </tr>
  <tr>
    <td>advancedspyinventory.entityinventory.modify</td>
    <td>Allows you to modify the inventory of entities</td>
    <td>advancedspyinventory.entityinventory</td>
  </tr>
</table>