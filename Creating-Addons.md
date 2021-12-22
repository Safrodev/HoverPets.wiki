Note: In order to make an addon, you should know how to setup a Fabric mod and have some knowledge on Java

# Workspace Setup

In your `build.gradle` file:
```
repositories {
	maven {
		url 'https://jitpack.io'
	}
}
```
```
dependencies {
	        modImplementation 'com.github.Safrodev:HoverPets:VERSION'
	}
```
The latest version is: `0.1.0`

# Making a Pet Class

You can simply make a pet by creating a class and extending `BasePetEntity`. There are two abstract methods you will be required to define, and one optional method. See example below:
```
public class MyPet extends BasePetEntity {

    public MyPet(EntityType<? extends BasePetEntity> entityType, World world) {
        super(entityType, world);
    }
    
    /**
     * Used for selecting the pet item that drops when the pet is despawned
     *
     * @return - Returns an ItemStack (Usually new ItemStack(...);)
     */
    public ItemStack getPetStack() {
         return ...;
    }

    /**
     * This method is called every tick while the pet has an owner
     * Most pets use/need this method for their perk functions
     *
     * @param world - A World object (can be any)
     * @param player - A Player object (the pet owner)
     */
    public void perk(World world, PlayerEntity player) {
        (...)
    }

    /**
     * This method is called when the player interacts and despawns the pet
     * This method is not abstract due to it not being required for most pets
     * Can be used for turning off abilities or other disabling checks
     *
     * @param world - A World object (can be any)
     * @param player - A Player object (the pet owner)
     */
    public void onRemoved(World world, PlayerEntity player) {}
}
```