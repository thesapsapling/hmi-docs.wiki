# P (player utilities)
#### `P:getSpeed(context.player)`
Returns current player velocity
#### `P:isUsingItem(context.player)` 
Returns true if player is currently using item right click action (bow pulling, shield blocking etc)
#### `P:getHealth(context.player)`
Returns current player health

#### `P:isSneaking(context.player)`
Returns true if player is sneaking (holding shift)

#### `P:isOnGround(context.player)`
Returns true if player is currently on the ground

#### `P:isSwimming(context.player)`
Returns true if player is swimming

#### `P:isClimbing(context.player)`
Returns true if player is climbing (ladder, vine, etc)

#### `P:isCrawling(context.player)`
Returns true if player is crawling

#### `P:isSubmergedInWater(context.player)`
Returns true if player is fully submerged in water

#### `P:isTouchingWater(context.player)`
Returns true if player is touching water

#### `P:isUsingSpyglass(context.player)`
Returns true if player is currently using a spyglass

#### `P:isUsingRiptide(context.player)`
Returns true if player is using riptide with a trident

#### `P:getX(context.player)`
Returns player X world coordinate

#### `P:getY(context.player)`
Returns player Y world coordinate

#### `P:getZ(context.player)`
Returns player Z world coordinate

#### `P:getXSpeed(context.player)`
Returns player velocity on X axis

#### `P:getYSpeed(context.player)`
Returns player velocity on Y axis

#### `P:getZSpeed(context.player)`
Returns player velocity on Z axis

#### `P:getYaw(context.player)`
Returns player head yaw (horizontal rotation)

#### `P:getPitch(context.player)`
Returns player pitch (vertical rotation)

#### `P:getMainItem(context.player)`
Returns ItemStack in player's main hand

#### `P:getOffhandItem(context.player)`
Returns ItemStack in player's off hand

#### `P:getActiveHand(context.player)`
Returns the currently active hand (MAIN_HAND or OFF_HAND)

#### `P:getAge(context.player)`
Returns player age in ticks

#### `P:isItemCoolingDown(item, context.player)`
Returns true if the given ItemStack is currently on cooldown for the player

#### `P:getSwingCount(context.player)`
Returns current swing animation count

#### `P:getStandingBlock(context.player)`
Returns block ID string of the block directly under the player

#### `P:getBlockBelow(context.player, steps)`
Returns block ID string of the block below the player by given number of steps

#### `P:getBlockAbove(context.player, steps)`
Returns block ID string of the block above the player by given number of steps

#### `P:hasVehicle(context.player)`
Returns true if player is currently riding a vehicle

#### `P:isSprinting(context.player)`
Returns true if player is sprinting
