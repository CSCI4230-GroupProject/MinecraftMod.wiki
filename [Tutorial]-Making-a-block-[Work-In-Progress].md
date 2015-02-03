# Making a Basic Block

## Setting up your Main file

**1.** Open up the src/main/java folder, and you’ll find an example mod package. Go ahead and delete that package.

**2.** Right click the src/main/java folder, and create a new Package. Minecraft modding convention is to name it your email address followed by the name of the mod. It doesn't matter as much for this but you might as well get used to the naming conventions. For example I would name my package _gmail.carlosparrilla32.com.modname_

**3.** Right click on your newly created package and create a new class.

**4.** Add the following line of code above the `public class ____` line.  
  
`@Mod(modid = Reference.MODID, name = Reference.NAME, version = Reference.VERSION)`

Eclipse will give you a bunch of errors at this point. Ignore any errors relating to Reference we'll create that file in a moment. Press Ctrl-Shift-O and import anything that seems relevant.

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

**8.** Add the following lines of code inside your class replacing the stuff in italics with your information:

    public static final String MODID = "_yourModID_";
    public static final String NAME = "_yourModName_";
    public static final String VERSION = "_yourModVersion_";

