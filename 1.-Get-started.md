# File structure and file types
To get started with making a resourcepack for HMI you must first create a proper file structure within your resourcepack.

## Current HMI folder structure
```
assets/minecraft/holdmyitems
```

## File types
HMI supports multiple types of .lua files. Overwrite and Addon files

### Overwrite files
```
hand_pose.lua
item_pose.lua
item_model.lua
hand_relative_pose.lua
```
Overwrite files are needed for complete overriding of any other files with the exact same name.

**Example:** 
You have two HMI resourcepacks which all hand_pose.lua inside them.\ 
HMI will only run the script from the resourcepack placed higher in the resourcepack selection screen

#### Detailed explanation of each file
`hand_pose.lua` is used to position your hand on the screen\
`item_pose.lua` is used to position the item inside of the hand\
`item_model.lua` is used to move individual parts of an item model\
`hand_relative_pose.lua` is used to move hand independently from the item it holds\
### Addon files
```
hand_addon.lua
item_addon.lua
item_model_addon.lua
hand_relative_addon.lua
```
Addon files are needed for executing code on top of any loaded resourcepack.

**Example:** 
You have two HMI resourcepacks which all hand_addon.lua inside them.\ 
HMI will run both of the scripts from the resourcepacks in their resourcepack selection screen order

#### Detailed explanation of each file
`hand_addon.lua` is used to position your hand on the screen\
`item_addon.lua` is used to position the item inside of the hand\
`item_model_addon.lua` is used to move individual parts of an item model\
`hand_relative_addon.lua` is used to move hand independently from the item it holds\
