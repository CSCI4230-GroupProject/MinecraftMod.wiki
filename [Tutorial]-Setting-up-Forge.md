# INSTALLING MINECRAFT FORGE (version 1.7.10-10.13.2.1272)

**1.** Install JDK 7 (Do not use 8. You can have both installed in the same computer at the same time)
        You can probably skip this step if you have been developing Java programs at all on the computer

**2.** http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.7.10-10.13.2.1272/forge-1.7.10-10.13.2.1272-src.zip
        Download and extract to a desired directory. The workspace you will use will be the eclipse subfolder to wherever you extract it to.

**3.** Hold down shift, and right click in the extracted folder (the first 3 folders will be "eclipse" "gradle" and "src"), then select "Open command window here".

**4.** Enter "gradlew setupDecompWorkspace --refresh-dependencies" without quotes
        This takes a while to download all the required files. Wait for it to finish. Do not close the command prompt window.

(If you have not already, install eclipse)

**5.** Enter "gradlew eclipse". The environment is now installed and ready to run.
        If you ever change the directory of eclipse, to work in your minecraft environment again select the "eclipse" folder in the installation directory as a workspace.


***


# INSTALLING FORGE DOCUMENTATION (Javadoc) Forge 10.13.2.1272
Note: This is only to have a reference to help you as you program. It serves no functional purpose.

**1.** http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.7.10-10.13.2.1272/forge-1.7.10-10.13.2.1272-javadoc.zip (Download)

**2.** Extract files and browse using your web browser. The javadoc lists very technical information about the forge API itself


***


# Troubleshooting

If you are running into problems setting up Forge open a new command prompt and type in "javac" without the quotes. If you get an error then there is either a problem with your Java installation or your environment variables aren't correctly configured. If you're sure that Java is installed correctly on your computer then take a look at this tutorial http://www.minecraftforum.net/forums/mapping-and-modding/mapping-and-modding-tutorials/1571599-1-7-x-modding-with-forge-1-jdk-eclipse-forge-and#c1 and follow what it says. It is a bit outdated so ignore the stuff on program arguments. I'll include the relevant bit below if you don't want to go through the whole tutorial.

## Editing the Environment Variable 

Bare in mind that I am using Windows 8.1 for these tutorials so the Windows layout may seem a little different to Windows 7 and earlier users.

**1.** Open the File Navigator and right-click on 'This PC'. For Windows 7 and earlier, you will just need to right-click 'My Computer'.

**2.** Then, select 'Properties'. A new window will open up with information relating to your computer. 

**3.** On the left-hand side of this window, there will be a link that says 'Advanced system settings'. You need to select this and provide appropriate Administrator details if you're not already on an Admin account.

**4.** Yet another window will pop up and, at the bottom of this window, there will be a button that says 'Environment Variables...'. Click on this button and another window will open.

**5.** Under the header 'System variables', scroll through the list until you find 'Path' (it may be shown as 'PATH'). If the variable already exists, select it and click 'Edit...'. If it does not exist, simply select 'New...'.

**6.**  If you chose 'New', name the variable 'PATH'. If you chose 'Edit', this will already be done for you. In the 'Variable value' field, we are going to need to add a directory path, so that our system knows where to look when we run the 'javac' command. If this field is blank, you can type directly into it. If the field already exists and the 'Variable value' field contains information already, scroll to the end of this information. At the end, without adding a space, put a semi-colon (';'). Now, you can type directly into the box (again, without spaces) the location of the 'bin' folder inside of your Java folder. So, in my case, I would type 'C:\Program Files\Java\jdk1.7.0_51\bin'.


If you are still having problems or are sure your problem isn't related to your Java installation or environment variable then I recommend running each parameter separately in the command line as such:

**1.** xxxx > gradlew setupDecompWorkspace
**2.** xxxx > gradlew --refresh-dependencies
**3.** xxxx > gradlew eclipse

