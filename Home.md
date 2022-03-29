# Pets List

Pets can be summoned by right-clicking its pet item. You can despawn and pickup your pet by right-clicking slightly below the spawned pet.

| Pet | Ability | Permission Key |
| --- | --- | --- |
| Blaze | Instantly extinguishes the player when on fire | `hoverpets.allowed.blaze_pet` |
| Ocelot | Grants permanent Speed III | `hoverpets.allowed.ocelot_pet` |
| Chicken | Chance to pluck a random seed from the ground | `hoverpets.allowed.chicken_pet` |
| Cow | Clears negative status effects every minute | `hoverpets.allowed.cow_pet` |
| Fox | Hunts nearby chickens and rabbits | `hoverpets.allowed.fox_pet` |
| Glow Squid | Emits glowing particles and glows | `hoverpets.allowed.glow_squid_pet` |
| Pufferfish | Poisons your attackers when you are below 3 hearts | `hoverpets.allowed.pufferfish_pet` |
| Magma Cube | Allows you to walk on lava | `hoverpets.allowed.magma_cube_pet` |
| Creeper | Creates an explosion where you die | `hoverpets.allowed.creeper_pet` |
| Panda | Randomly replenishes a portion of your hunger | `hoverpets.allowed.panda_pet` |
| Witch | Splashes Villagers, Iron Golems, and Players with healing potions | `hoverpets.allowed.witch_pet` |
| Enderman | Teleports you 10 blocks forward when pressing the Pet Key. Cooldown: 5s | `hoverpets.allowed.enderman_pet` |

_Note: Earlier versions may not have some pets_

# Debugging and Tips

As of v0.2.0, players with a permission level of 2 or higher may remove pets for other players. In the case that there is a problem with a pet or you simply don't want someone to have one, you can use one of two methods:
1. Use the `removePet` command. Simply enter `/removePet XY` where XY is the player(s) whose pet(s) you would like to remove
2. Use the `kill` command. Simple enter `/kill @e[type="hoverpets:XY"]` where XY is the id of the pet. **NOTE: Doing this will kill _every_ pet of that type**

# Permissions

As of v0.3.2, server owners & admins can use [LuckPerms](https://luckperms.net/) to set permissions for Hover Pets. 
- To configure the usage of the `removePet` command, you can give the players the `hoverpets.removepet` permission, allowing them to use the command without being an operator. 
- To configure which pets players can use, you can disable or enable the permission for the pet. The permission is structured as `hoverpets.allowed.pet_name`, where `pet_name` represents the ID of the pet. You can find the exact permissions for every pet on the table above.