# Install
* Clone or unzip the zip file in : 'your_unreal_project'/Content
* **Rename the folder to 'baseMapping'** , you should know have a Content/baseMapping folder
* Start the unreal project

# [Gamemode/Script Maker](https://github.com/vugi99/universal-mapping-base/wiki/Gamemode-or-script-maker)
# [Mapper](https://github.com/vugi99/universal-mapping-base/wiki/Gamemode-or-script-maker)


# Placing placeholders (Mapper)
* Drag one onto your map
* Edit it's variables, location, rotation and scale
* ![image](https://github.com/vugi99/universal-mapping-base/assets/43786647/e3f9b86d-43e9-4cb0-b4be-7945749d62b6)
* Done


# Generating Map Config (Mapper)
* Open the map where you want to generate the config
* Right click on Generator/WBP_BaseMapConfig_Generator and select "Run Editor Utility Widget"
* ![image](https://github.com/vugi99/universal-mapping-base/assets/43786647/75e6429c-7540-4af2-9fcb-17aa86ef792a)
* Type the asset pack name ( the folder name that is in Assets/ of your server)
* Press Generate Config Script
* Click on the output then press CTRL-A then CTRL-C to copy the output
* Put the output in your map-package as a lua script in (Server/Index.lua or Shared/Index.lua or Client/Index.lua **depending on what the gamemode/script needs** )

# Distributing the mapping tool (Gamemode maker)
* Put your unreal Mapping folder (in Content) on github
* Tell the mapper the folder name so he don't put a wrong name and breaks all references
* Small tutorial on your wiki on how to use it (placing placeholders and exporting map config)
* documentation about your placeholders

# Updating the base mapping tool (Gamemode maker)
* At your own risk

# Issues
* World partition causes the placeholders to unload, breaking the generator that misses some placeholders, to fix it you need to load the whole map then run the generator

