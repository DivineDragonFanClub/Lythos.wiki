> [!NOTE]
> Initially, this page will only go over the `Template.lua` file for what the very basics of a chapter script looks like. Later, there will be specific examples of how to do specific things within your custom chapter scripts.

> [!IMPORTANT]
> This specific guide will assume you have already dumped your game and have access to the `common.txt` lua file used for chapter scripting, found in `Switch\fe_assets_scripts`

So you want to edit a chapter script, or even make your own custom chapter? Then its important to understand what each function in a chapter script does and how it works. Here, I'll be going step by step into each _required_ function for a chapter script, and what they basically do. Later, there will be more specific and involved examples, but for now we'll just be going over the bare minimum.

# Includes & Shortcuts
At the start of every chapter script, you'll find a section for includes and shortcuts/variables. Most chapter scripts will also do the same for its chapter specific variables, but this example just has an include and a pid variable. I'll likely refer to these variables as shortcuts because its good to think of them like that. While you could type out "PID_リュール" each time you want to refer to alear, its easier to just shortcut it out to be something like `g_pid_alear`.
``` lua
Include("Common") -- Include the common.txt referenced prior
g_pid_alear				= "PID_リュール" -- Alear PID variable
```
Note that you do not have to follow the nameing scheme of `g_pid_unit`, you can use whatever you want. I do recommend using something _like_ `g_pid_` though, as it helps keep things organized.

Also note the `Include("Common")` at the start. This includes the `common.txt` I mentioned earlier, which has a lot of useful functions that you can use in your chapter script. You can also make your own lua file for your own new functions you want to use across multiple chapters, in which case you'd just do `Include("YourFileName")`. This is, of course, assuming your file has been added correctly in the scripts folder of your cobalt mod.

# Startup
The first thing your script needs is a `Startup` function. Here's the example we're using in the template file:
```lua
function Startup()
	
	Log("Startup");

	-- Set Variables/Flags here
	-- VariableSet(var, value)

	-- WinRule
	WinRuleSetDestroyBoss( true )	-- Defeat Boss True/False
	WinRuleSetMID("MID_RULE_X000_WIN") -- Message to be displayed as the Win Rule in game
	LoseRuleSetMID( "MID_RULE_COMMON_LOSE" ) -- Message to be displayed as the Lose Rule in game (Alear dies, etc)

	FlagReg() -- The fucntion where all of your flags/vars will be entered
	EventReg() -- The function where all of your events/functions will be entered
	
end
```
Everything is fairly self explanatory, and if not, the comments in the code should help you understand each part. `FlagReg()` and `EventReg()` are both defined below this function, and are the next parts of this guide.

The one thing to note is `VariableSet`, which I think is mostly used for setting specific chapter rules, like if you can use the convoy or not. These variables are in Japanese, and are undocumented at this time.

# FlagReg
The next part of a chapter script registers the flags & variables that will be used in your script, as well setting their intial value as a part of this process.
```lua
function FlagReg()
	--VariableEntry(var/flag, value)
        -- Below this are examples added from my own custom chapter, and will not be present in the template file provided in this guide
        VariableEntry(g_var_bridge_1, 0)
	VariableEntry(g_var_bridge_2, 0)
	VariableEntry(g_alaina_vil_1, 0)
	VariableEntry(g_alaina_vil_2, 0)
	VariableEntry(g_key_house1destroy, 0)
	VariableEntry(g_key_house2destroy, 0)
end
```
As you may have noticed, all of my variables/flags here start with `g_something`, just like the alear variable defined above this. If you want to use new variables/flags just for your chapter, you'd define them undernearth the include like the alear one in the same way. Then, you can use them with `VariableEntry` to make them work in your chapter. I'm fairly certain it is _required_ you register them with `VariableEntry` in this function, so make sure you do that!

# EventReg

```lua
function EventReg()
	-- EventEntryTurn(func, startTurn, endTurn, Force, optionalCondition, ...)
        -- Below this are examples added from my own custom chapter, and will not be present in the template file provided in this guide

	EventEntryTurn(AlainaJoin, 1, 1,  FORCE_PLAYER) -- The function AlainaJoin will play from turn 1 to turn 1 (so just turn 1), before the player phase starts. (FORCE_PLAYER)
	-- Talks
	EventEntryTalk(AlainaAlear, alear, FORCE_PLAYER, alaina, FORCE_PLAYER, true, "VAR_ALAINA_ALEAR") -- The function AlainaAlear will play when alear, who is on the players team, talks to alaina, who is on the players team. This will not happen if "VAR_ALAINA_ALEAR" is true.
	EventEntryTalk(JasperAlear, alear, FORCE_PLAYER, jasper, FORCE_PLAYER, true, "VAR_JASPER_ALEAR") -- Same as above
	--Reinforcements
	EventEntryTurn(Reinforcements, -1, -1, FORCE_PLAYER) -- The function Reinforcements will play starting at turn 0 (-1), and go on forever (-1), before player phase starts. MapGetTurn() is used in the Reinforcements function to do reinforcements spawning based on turn #.
	EventEntryDie(AlainaDie, "PID_Alaina", FORCE_PLAYER, condition_true) -- The function AlainaDie will play when "PID_Alaina", who is on the player's team, dies. condition_true is a function in the common.txt that just returns true.
	EventEntryBattleAfter(FirstDie, cutscene_guy, FORCE_ENEMY, "", FORCE_PLAYER, true, EnemyFirstDeathCondition) -- The function FirstDie will play after a battle with cutscene_guy, who is on the enemy's team. The next PID is left blank, as we still need to get to the condition which always comes after the 2nd pid in case you want this post battle event to only play when specific units fight eachother. EnemyFirstDeathCondition is a function that returns true/false depending on certain conditions for if this event should play or not.
end
```