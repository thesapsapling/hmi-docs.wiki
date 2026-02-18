# Data

For models HMI uses `data` variable instead of early described [context][ctx]

### Data variables list

|             Name                  | Type         | Explanation                                                                                                 |
|-------------------------------|--------------|-------------------------------------------------------------------------------------------------------------|
| data.deltaTime             | float        | Stores time since last frame                                                                                |
| data.bl                    | boolean      | True if current hand being rendered is right (not main) false if it's left (not off)                        |
| data.mainHand              | float        | True if current hand being rendered is main hand false if it's off hand                                     |
| data.swingProgress         | float        | Stores current progress of vanilla swing animation                                                          |
| data.equipProgress         | float        | Stores current cooldown of your weapon                                                                      |
| data.mainHandSwitchEvent   | boolean      | True if player has switched their main hand to a different item                                             |
| data.offHandSwitchEvent    | boolean      | True if player has switched their off hand to a different item                                              |
| data.mainHandSwingProgress | float        | Stores current progress of vanilla swing animation for main hand                                            |
| data.offHandSwingProgress  | float        | Stores current progress of vanilla swing animation for off hand                                             |
| data.swingMHand            | boolean      | Alternates from true/false each time a player swings his main arm                                           |
| data.swingOHand            | boolean      | Alternates from true/false each time a player swings his off arm                                            |
| data.interact              | boolean      | True if a player is currently interacting with something in current frame (chest, door, block placing etc.) |
| data.blockBreaking         | boolean      | True if a player is currently breaking a block                                                              |
| data.hand                  | Hand         | Stores a player hand object to use in functions                                                             |
| data.item                  | ItemStack    | Stores a current item being rendered to use in functions                                                    |
| data.player                | PlayerEntity | Stores a player entity to use in functions                                                                  |
| data.matrices              | MatrixStack  | Stores a current position matrix to move and rotate items around                                            |

# Script structure

Overall structure like global variables and importing variables from other files remains the same for model parts. It's only context/data that differs





[ctx]: https://github.com/thesapsapling/hmi-docs/wiki/2.-Script-structure