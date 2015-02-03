# Making a Basic Block

## Setting up your Main file

**1.** Open up the src/main/java folder, and you’ll find an example mod package. Go ahead and delete that package.

**2.** Right click the src/main/java folder, and create a new Package. Minecraft modding convention is to name it your email address followed by the name of the mod. It doesn't matter as much for this but you might as well get used to the naming conventions. For example I would name my package _gmail.carlosparrilla32.com.modname_

**3.** Right click on your newly created package and create a new class.

**4.** Add the following line of code above the `public class ____` line.  
  
`@Mod(modid = Reference.MODID, name = Reference.NAME, version = Reference.VERSION)`

Eclipse will give you a bunch of errors at this point. Ignore any errors relating to Reference we'll create that file in a moment. Press _Ctrl-Shift-O_ and import anything that seems relevant.

**5.** Add the following lines of code inside your class:  
  
    @Mod.EventHandler
    public void preInit(FMLPreInitializationEvent event)
    {

    }
	
    @Mod.EventHandler
    public void Init(FMLInitializationEvent event)
    {

    }
	
    @Mod.EventHandler
    public void postInit(FMLPostInitializationEvent event)
    {
		
    }

Import anything that needs to be imported.   
If you're wondering what those methods are for:  
  
_preInit_ creates all your blocks, items, etc.  
  
_init_ registers recipes for example, as well as a few other things.  
  
_postInit_ handles interaction with other mods for example.  

**6.** Create a new package. Name it whatever your existing package is named and add _.help_ to the end.  

**7.** Right click on the newly created package and create a new class. Name it _Reference_.

**8.** Add the following lines of code inside your class:

    public static final String MODID = "yourModID";
    public static final String NAME = "yourModName";
    public static final String VERSION = "yourModVersion";


Your MODID **must** be all lowercase or you'll run into problems later on. _NAME_ and _VERSION_ are pretty self explanatory you can pretty much put anything here.

**9.** Go back to your main class and import the newly created _Reference_ class. At this point you should no longer be getting any errors and should be ready to make a block.

***

## Making A Basic Block

**1.** Create a new package, name it just like your other packages and add _.init_ to the end.

**2.** Create a new class inside that package and call it _ModBlocks_.

**3.** Add the following line of code to your class:  
  
`public static Block titaniumOre = new BlockTitaniumOre();`.

Change _titaniumOre_ and _BlockTitaniumOre_ to whatever you want to call your block. Note that this is not what your block will be called in game. We'll set that up later.

**4.** _Ctrl-Shit-O_ to import anything that needs to be imported. At this point the only error you should be getting is due to _BlockTitaniumOre_ which we'll get around to creating in a bit.

**5.** Add the following method to your class:

    public static void init()
    {
        RegisterHelper.registerBlock(titaniumOre);
    }

Ignore the error on _RegisterHelper_ we will create that class in the next step.

**6.** Create a new class in your _.help_ package and call it _RegisterHelper_.

**7.** Add the following code to your class:

    public class RegisterHelper
    {
	public static void registerBlock(Block block)
	{
		GameRegistry.registerBlock(block, Reference.MODID + block.getUnlocalizedName().substring(5));
	}

	public static void registerItem(Item item)
	{
		GameRegistry.registerItem(item, Reference.MODID + item.getUnlocalizedName().substring(5));
	}
    }

As usual import anything that needs to be imported.

**8.** Create a new package and add _.blocks_ to the end of the name.

**9.** Create a new class and call it _BlockTitaniumOre_ or whatever you called it in step 3.

**10.** Add the following lines of code:

    public class BlockTitaniumOre extends Block
    {
        public BlockTitaniumOre()
        {
                super(Material.iron);
                setCreativeTab(CreativeTabs.tabBlock);
        }
    }

Import anything that needs to be imported.

**11.** Add the following line of code in your main class' _preInit_ method:

`ModBlocks.init();`

Go back and import to get rid of any errors.

At this point you should be error free and your block should be in the game albeit texture less. Hit run Minecraft should start up load up a new world in creative mode, open up your inventory and either search for your block or scroll through the block tab. Either way you should find it. It'll have a weird name and a pink and black pattern. We'll go over adding textures to your blocks in the next section. Giving it an in game name will be covered in a separate tutorial.

***

## Giving your Block a Texture

**1.** You'll need to make a texture it needs to be 16x16 and a **png** file. I recommend **Gimp** for making textures it is a free Photoshop alternative. You could even use paint if you wanted to. I've uploaded a sample texture to the repository if you don't feel like making your own texture for this tutorial.

**2.** Navigate to your Forge folder go to _src_, _main_, _resources_, create a new folder called _assets_, in there create another folder called whatever your _MODID_ is, inside here create another folder called _textures_, in here create two more folders call them _items_ and _blocks_.

**3.** Put your texture in the appropriate folder. (blocks in our case)

**4.** Add the following line of code your _BlockTitaniumOre_ (or whatever you called it) class:

`setBlockTextureName(Reference.MODID + ":" + "textureName");`

That's it! Load up Minecraft and your block should now have a texture.