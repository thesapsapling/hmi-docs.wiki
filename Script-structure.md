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

This also means you could import default HMI pack variables or import variables from other packs to make them compatible
