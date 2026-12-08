Fire Emblem Engage uses Lua scripts for most of its chapters, events and Somniel activities.  

Cobalt makes them easier to work with by loading them unbundled from your mod, adding a few custom functions to the game and letting you run your own code when entering Somniel.

## Unbundling

> [!WARNING]
> Files must be located in `/patches/scripts/`.  
> Files must be in TXT format.  
> Files are not merged, loaded on a first come, first served basis.  
> Filenames are lowercase.

Cobalt offers to load unbundled Lua files from the `/patches/scripts/` folder for convenience and easy reloading. Any script from the game's `fe_assets_scripts` directory can be replaced this way, simply use the same name with a `.txt` extension.

You can edit the file while the game is running and the change will be reflected the next time the game asks for it!

## Custom functions

Cobalt adds a few functions to the game's Lua interpreter that you can use in any script.

> [!TIP]
> The `Log` command was restored and will print messages to the terminal if you use it.

### CobaltNotice
Displays a notification at the top of the screen, similar to when new activities are available. It does not require a MSBT entry.

#### Arguments
- Message (`string`): Message to display in the notification

```lua
-- Display a notice with the message "Cobalt now supports custom Lua commands!"
CobaltNotice("Cobalt now supports custom Lua commands!")
```

### ItemGainSilent
Adds an item to the inventory of a unit without displaying the popup.

#### Arguments
- PID (`string`): PID of the receiving unit. Provide `nil` to send it to the convoy instead.
- IID (`string`): IID of the item to give

```lua
-- Silently add the Lollichop to Alear's inventory
ItemGainSilent("PID_リュール", "IID_ロリポップ斧")
-- Silently add the Lollichop to the convoy
ItemGainSilent(nil, "IID_ロリポップ斧")
```

### UnitSetJob
Sets the job of a unit without displaying the class change animation. This resets the unit's level to 1.

#### Arguments
- PID (`string`): PID of the target unit
- JID (`string`): JID of the job to set
- WeaponMask (`number`, optional): Weapon proficiencies to add to the unit after the job change

```lua
-- Turn Clanne into a Mage Knight that's proficient with swords
UnitSetJob("PID_クラン", "JID_マージナイト", 2)
```

### UnitSetLevel
Sets the level of the target unit. This change is cosmetic only and does not increase stats or unlock skills.

#### Arguments
- PID (`string`): PID of the target unit
- Level (`number`): Level to assign to the unit

```lua
-- Set Alear's level to 7
UnitSetLevel("PID_リュール", 7)
```

### UnitLearnJobSkill
Gives the unit the skill of its current job, regardless of its level.

#### Arguments
- PID (`string`): PID of the target unit

```lua
-- Alear will now learn their job skill regardless of their level
UnitLearnJobSkill("PID_リュール")
```

### ItemGift
Opens a window listing all the items received as part of a reward.

#### Arguments
- RewardID (`string`): ID of the reward group to gift the player with
- MessageID (`string`): MSBT label of the message to display in the window

```lua
-- Gift the rewards for wave 3 of the Season Pass
ItemGift("Patch3特典", "")
```

### MenuItemShopShow / MenuWeaponShopShow / MenuRefineShopShow
Opens the respective shop menu.

```lua
-- Open the item shop menu
MenuItemShopShow()
```

### HasPurchasedSeasonPass
Returns `true` if the player owns the Season Pass.

```lua
if HasPurchasedSeasonPass() then
    Log("Owns season pass")
else
    Log("Does not own season pass")
end
```

### AddBondRing
Adds a Bond Ring to the player's rings.

#### Arguments
- RNID (`string`): ID of the Bond Ring to give to the player
- Count (`number`, optional): Amount of copies to give

```lua
-- Add 69 copies of a Bond Ring to the player
AddBondRing("RNID_Name_S", 69)
```

## Loose Lua loading when entering Somniel

> [!CAUTION]
> This feature might be deprecated or made to be less powerful in the semi-near future.  
> If you make use of it to recruit units, please be aware it might stop working one day.  
> For alternatives, give your units through the story or a custom chapter. Or wait for the Outrealm feature!

> [!WARNING]
> Files must be located in the mod's root directory.  
> Files must be in Lua format.  
> Files need a unique filename.  
> Filename must match with the function name and respect casing.

Due to legacy reasons and laziness/convenience, it is possible to run a Lua function per file found in the root of your mod.

This function is ran when entering Somniel and when navigating to different rooms within it (such as the Arena). As a result, you must put guardrails around your code so it only runs when and where needed.

For example, `addUnits.lua` must contain a function called `addUnits`. If the function is missing, the game will crash.

```lua
function addUnits()
    -- UnitJoinSilent spares your users' ears if you add a lot of units at once
    UnitJoinSilent("PID_スタルーク", "PID_シトリニカ", "PID_ラピス")
end
```

Your file should only contain what it needs. This is **not** a file swap, so do not copy one of the game's scripts in it. You are free to add other functions for your main function to call, and `Include`, `Log` and the like work as usual.
