# Tips & tricks

Here i will post some of my tips and tricks i use

If you only see one or two tips, don't worry this list will expand or you can suggest me to explain how to do some more stuff

## Item usage detection

This piece of code will make you a universal item interaction detection function

```lua
if P:isUsingItem(context.player) and P:getActiveHand(context.player) == context.hand then
    local useAction = I:getUseAction(context.item) -- bow, crossbow, shield, trident, spear etc 
    local main = context.mainHand
    
    if(useAction == "bow") then -- can be any other useAction instead of "bow"
        if main then
            -- your code for if player is using item with his main hand
        else
            -- your code for if player is using item with his off hand
        end    
    end
end
```