# Hover Pets Wiki

Below is information on pets for users. Check the sidebar for help on creating pet addons.

# Pets List

Pets can be summoned by right-clicking its pet item. You can despawn and pickup your pet by right-clicking slightly below the spawned pet.

| Pet | Ability |
| --- | --- |
| Blaze | Instantly extinguishes the player when on fire |
| Ocelot | Grants permanent Speed III |
| Chicken | Chance to pluck a random seed from the ground |
| Cow | Clears negative status effects every minute |
| Fox | Hunts nearby chickens and rabbits |
| Glow Squid | Emits glowing particles and glows |
| Pufferfish | Poisons your attackers when you are below 3 hearts |
| Magma Cube | Allows you to walk on lava |
| Creeper | Creates an explosion where you die |
| Panda | Randomly replenishes a portion of your hunger |
| Witch | Splashes Villagers, Iron Golems, and Players with healing potions |
| Enderman | Teleports you 10 blocks forward when pressing the Pet Key. Cooldown: 5s |

_Note: Earlier versions may not have some pets_

# Debugging and Tips

As of v0.2.0, players with a permission level of 2 or higher may remove pets for other players. In the case that there is a problem with a pet or you simply don't want someone to have one, you can use one of two methods:
1. Use the `removePet` command. Simply enter `/removePet XY` where XY is the player(s) whose pet(s) you would like to remove
2. Use the `kill` command. Simple enter `/kill @e[type="hoverpets:XY"]` where XY is the id of the pet. **NOTE: Doing this will kill _every_ pet of that type**

# Permissions

As of v0.3.2, server owners & admins can use [LuckPerms](https://luckperms.net/) to set permissions for Hover Pets. 
- To configure the usage of the `removePet` command, you can give the players the `hoverpets.removepet` permission, allowing them to use the command without be operator. 
- To configure which pets players can use, you can disable or enable the permission for the pet. The permission is structured as `hoverpets.allowed.pet_name`, where `pet_name` represents the ID of the pet. Example: `hoverpets.allowed.blaze_pet`