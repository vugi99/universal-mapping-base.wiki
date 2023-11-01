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