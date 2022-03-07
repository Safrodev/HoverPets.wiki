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
The latest version is: `0.3.0`

_Note: You may also use cursemaven if jitpack does not work_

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

    /**
     * Called when the player pressed the 'pet key' while having a pet equipped
     * Used for pets with perks that aren't called every tick
     * NOTE: This method is called on the server
     *
     * @param world - The player's world
     * @param player - The player with the pet
     */
    public void onPetKey(World world, PlayerEntity player) {}
}
```

# Registering Your Pet

The last thing we need to do is register our pet item, pet, and pet renderer. The examples below show what it would be like rendering a normal pet with no changed features. You can change the model, dimensions, and other features how you wish.

```
public class MyMod implements ModInitializer {

     public static final EntityType<MyPet> MY_PET = FabricEntityTypeBuilder.create(SpawnGroup.MISC, 
     MyPet::new).fireImmune().dimensions(EntityDimensions.fixed(0.5f, 0.5f)).build());

     public static final Item MY_PET_ITEM = new PetItem(MY_PET, ...settings.maxCount(1)).setPerkTooltip("..key"));

     @Override
     public void onInitialize() {
        Registry.register(Registry.ENTITY_TYPE, new Identifier(...), MY_PET);
        Registry.register(Registry.ITEM, new Identifier(...), MY_PET_ITEM);

        FabricDefaultAttributeRegistry.register(MY_PET, MyPet.createPetAttributes());
     }
}
```

In your ``ClientModInitializer``:

```
public class MyModClient implements ClientModInitializer {
     @Override
     public void onInitializeClient() {
          EntityRendererRegistry.register(MyMod.MY_PET, BasicPetRenderer::new);
     }
}