# How to import Charm rips into Source 2

Copy files from shaders/source2 to your addons "Shaders" folder, and the .vmat, textures, and .vmdl files to "materials", "materials/textures", and "models" respectively.

**To compile shaders:**

Drag and drop all the .shader files into your addons shaders folder while you have S&Box open, this should automatically trigger the compile process. (Not Recommended though).

The better option is to locate all your .shader files and drag/drop them onto vfxcompile.exe in your "Steam\steamapps\common\sbox\bin\win64" folder, this should compile the shaders without having the game open, saving system resources. **THIS WILL TAKE A LONG TIME TO DO, DUE TO COMPILE SPEEDS**

For faster (but unoptimized?) shader compiles, create a shortcut of vfxcompile.exe and add the following to the end of "target":

**-progress -robot -verbose -fast**

Then drag/drop your shader files onto the new shortcut

![image](https://user-images.githubusercontent.com/50308149/226763508-cf122ff4-f40a-46ce-b0ca-41e8d69fa8b3.png)

