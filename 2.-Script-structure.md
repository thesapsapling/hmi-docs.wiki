# Script execution 
Each HMI script is being executed 2 times each frame (for right and left hands)
```lua
M:rotateX(context.matrices, 30) -- this will rotate both hands 30 degrees on X axis
```
This is relative for each file type in `holdmyitems` folder of your resourcepack\
This was made for the sake of being able to animate each hand separately
# Variable types
HMI offers 2 types of variables to work with
| Globals                           | Locals                       |
|-----------------------------------|------------------------------|
| Presist their value across frames | Only exists during the frame |

## Example usage
```lua
global.gvar = 0; -- 0 is a default value, you can put anything here

local lvar = 0

lvar = lvar + 0.1
gbar = gvar + 0.1

print("Global: " + gvar) -- Will increase it's value by 0.1 each frame
print("Local: " + lvar) -- Will always result into 0.1
```
As you can see variables defined with `global.varname = default_value;`  can store their value for the next frame while `local` vars only exist during the frame

# Variable reusage
Global variables are reusable across different files\
`hand_pose.lua`
```lua
global.variable = 0;

variable = variable + 0.1 * context.deltaTime
```
`item_pose.lua`
```lua
global.variable = 0;

print(variable) -- this will output the value from hand_pose.lua
```

This also means you could import default HMI pack variables or import variables from other packs to make them compatible.

# Script context
HMI provides a context that stores predetermined variables.\

### Context variables list
|                               | Type         | Explanation                                                                                                 |
|-------------------------------|--------------|-------------------------------------------------------------------------------------------------------------|
| context.deltaTime             | float        | Stores time since last frame                                                                                |
| context.bl                    | boolean      | True if current hand being rendered is right (not main) false if it's left (not off)                        |
| context.mainHand              | float        | True if current hand being rendered is main hand false if it's off hand                                     |
| context.swingProgress         | float        | Stores current progress of vanilla swing animation                                                          |
| context.equipProgress         | float        | Stores current cooldown of your weapon                                                                      |
| context.mainHandSwitchEvent   | boolean      | True if player has switched their main hand to a different item                                             |
| context.offHandSwitchEvent    | boolean      | True if player has switched their off hand to a different item                                              |
| context.mainHandSwingProgress | float        | Stores current progress of vanilla swing animation for main hand                                            |
| context.offHandSwingProgress  | float        | Stores current progress of vanilla swing animation for off hand                                             |
| context.swingMHand            | boolean      | Alternates from true/false each time a player swings his main arm                                           |
| context.swingOHand            | boolean      | Alternates from true/false each time a player swings his off arm                                            |
| context.interact              | boolean      | True if a player is currently interacting with something in current frame (chest, door, block placing etc.) |
| context.blockBreaking         | boolean      | True if a player is currently breaking a block                                                              |
| context.hand                  | Hand         | Stores a player hand object to use in functions                                                             |
| context.item                  | ItemStack    | Stores a current item being rendered to use in functions                                                    |
| context.player                | PlayerEntity | Stores a player entity to use in functions                                                                  |
| context.matrices              | MatrixStack  | Stores a current position matrix to move and rotate items around                                            |
