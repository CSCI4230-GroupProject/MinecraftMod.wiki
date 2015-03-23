**Register**

•	Reference - Holds the mod name and version number (maybe hold all constants needed)

•	RegisterHelper - Register all items to be put in the game. This will register all items, blocks, and mobs (entities)

**Entity**

•	EntityName (extends EntityCreature) – This creatures the new mob (entity). This is where basic stats for the mob is created and AI is added (may need another class for AI)

•	ModelName (extends ModelBase) – This is the model of the mob and sets basic rotation of the mob. This can be download for the mob created in Techne.

•	RenderName (extends RenderLiving) – This render the mob in the world and adds the texture. The texture is downloaded through Techne and needs to be saved in a package under src/main/resoures. This package needs to be name assets.(modname).textures.skins  -- then needs to be calls by ResourcesLocation(“mobname:textures.skins.skin.png”);  

**Mod**

•	SE - This class creates the instance of the entity and start to register each new thing (SE is how we will name this mod for now).

**Loader**

•	Load – holds preInit, Init, postInit. These call to the mod and load the registers


***


Packages are the ones in bold:

•	Register

•	Entity	

•	Mod

•	Loader

***

Classes are under packages:

•	Reference

•	RegisterHelper

•	EntityName

•	ModelName	

•	RenderName

•	SE

•	Load
