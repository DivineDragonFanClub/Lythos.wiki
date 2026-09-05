> [!NOTE]
> Info in any Lythos or [Cobalt Wiki](https://github.com/Raytwo/Cobalt/wiki) page may be unnecessary, disorganized, outdated, inaccurate, missing, etc, so we highly encourage you to edit pages to improve them!
> 
> Assume everything is straight from the game unless stated otherwise & if there are any restrictions, you can [code mod](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading) your way out of them. 
>
> Please use [Astra.](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra)
>
> There is some gamedata you may not be able to edit with Astra. If you find you can't edit some gamedata & someone hasn't made an issue already, please make one [here.](https://github.com/thane98/Astra/issues) You can use this [linked tool](https://github.com/DivineDragonFanClub/Lythos/wiki/Resources-and-tools#assetstudiogui) to extract files. Or you could edit the XML files after making an edit in Astra & saving, then use a text editor like [Notepad++](https://notepad-plus-plus.org/) in both cases.
>
> While testing your Astra/XML/TXT edits & your game is running, please use the [Cobalt reload feature!](https://github.com/Raytwo/Cobalt/wiki/Game-data-&-message-reload) It's a huge time save! You can also use the [debugger](https://discord.com/channels/1081322520516493384/1512923936114081893) to test edits, not to save them.
***
> [!IMPORTANT]
> If you are making your mod so others can use them, even if you don't use [Draconic Vibe Crystal: Runtime Randomizer + More,](https://gamebanana.com/mods/502630) many, **MANY** others do & it's a big mod so there's a lot to maintain so please make the following accommodations to ensure seamless compatibility with it:
>
> If your new skills don't need to be anywhere else, put them at the bottom of the file so the plugin can detect emblem stat bonuses properly.
>
> Skills should not be added in between Eirika's twin skills or Edelgard emblem gambits.
>
> New skills **AND** [items](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item) are required to have a valid MSID/MIID & should **NOT** have the Invisible [Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#flag) in order to be eligible for the randomization pool.
>
> If the skill is intended to be a class skill, personal skill, add on to an enemy unit, it should **NOT** have an `Inheritance Cost`.
> 
> Basically, if your skill has an [Icon Label](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#iconlabel) but doesn't do anything else, give it an `Inheritance Cost`.
> 
> If your skill doesn't have an [Icon Label,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#iconlabel) give it an `Inheritance Cost` &/or the Invisible [Flag.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#flag)
>
> When a skill has the Invisible [Flag,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#flag) it can be viewed with the [My Code Mods: Quality of Life Mods [Cobalt Plugin].](https://gamebanana.com/mods/480198)<br>Have the `Unit Data Mode` setting set to `Show Hidden Skills`, hover over a unit, input the button for Details, then hover over the unit's name.<br>When a unit has a lot of Invisible skills, this can happen.
>
> <img src="https://github.com/user-attachments/assets/9b8f5100-daeb-4c5c-b456-57dc44eb8f81" />
>
> You can also put skills **AND** items in the `sd:/engage/config/DVC Blacklist.txt` so they are ineligible to be given by the randomization personal skill or general skill/item & pool.
>
> Example blacklist file:
>
>```
> personal SID_瘴気の領域 SID_異形狼連携 SID_幻影狼連携 SID_全弾発射 SID_双聖
> IID_邪竜石_E005 IID_邪竜石_魔法攻撃_E SID_守護者_E003
> SID_計略
>
> SID_オルタネイト
>```
> If `personal` is the first string of the line, it will add all non repeating SID to the personal black list.
>
> If the blacklist contains an SID or IID, it will add it to skill/item black list.
>
> If a skill is already in the skill black list, it will not be add in the personal skill black list.
>
> The plugin should indicate any bad skills/items when randomizing.
***
A breakdown of Skill.xml & relevant enums for fields.

Much of what is written here is applied in [wexiyeb618's Overhaul](https://gamebanana.com/mods/495866) but you'll likely find that [Bonded Legacy,](https://gamebanana.com/mods/640281) [Engage Fates](https://gamebanana.com/mods/600926) & [Astral Paralogues](https://gamebanana.com/mods/654022) showcase skill editing in more exciting ways.

Some skills in [Bonded Legacy,](https://gamebanana.com/mods/640281) & [Engage Fates](https://gamebanana.com/mods/600926) are tied to the plugin mod[s] that come with them, as there are some stuff you just can't do by only Astra editing. Need to code to make things like the [Steal Command.](https://gamebanana.com/mods/569800)

Just because these mods are linked here, doesn't mean they don't have issues or don't have optimizations that could be made, like changing the amount `SID`s that was used to make the skill, changing some of the values, might not be fully comptatible with [Draconic Vibe Crystal: Runtime Randomizer + More,](https://gamebanana.com/mods/502630) etc...

Copying a similar skill to the one you have in mind & editing it will more often than not be the easiest way to make your skills. [Here](https://fe17.triangleattack.com/skills) is a good list of skills, of their effects & where their source is.

If your skill doesn't work, try reading the rest of the page.

If you did the above but it still isn't working, when asking for help in Discord, please format your message like this:

> I'm trying to make the following:
>
>```
>[MSID_H_Skill]
>The skill description ingame.
>```
>
> I've tried such & such, how do I get it work?

### <u>**The data blocks in this page will only show the fields you need to set values for, but ALL skills require ALL fields!**</u>

# [Cobalt Config](https://github.com/Raytwo/Cobalt/wiki/Mods#configuration-file)

## Fields

Many of the fields below use [Skill Commands.](https://github.com/DivineDragonFanClub/Lythos/wiki/Conditionals-and-Skill-Commands#skill-commands)
| Group | Fields | 
|-------|--------|
| Naming | `Out` - Unknown & unused, its data type is PublicFile.<br><br>`SID` - A unique ID to identify and assign skills. If within the string after `SID_` matches the name of an `IconLabel`, that becomes the `IconLabel`of the skill.<br><br><u>**Cobalt can read up to 4096 unique SIDs!**</u><br><br>`Name` - A Message ID to give the skill a name that will be displayed on UI. If you want your `IconLabel` to pop up during activation, a name label (with the prefix `MSID_` is recommended) and a name under that label is required! Time Crystal & just the [Battle Info Command Window](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/216994/), (not the Action Command Window) use this string.<br><br>`Help` - A Message ID to give the skill help text displayed to describe the skill's effects.<br><br>`CommandName` - A Message ID to give the skill a name in the Action Command Window (alongside Wait, Engage, etc) during battle.<br><br>`CommandHelp` - A Message ID to give the skill a brief description in the Action Command Window.<br><br>`CommandWarning` - A Message ID to give a notification when a command is selected and cannot be activated. Used for Hector's Piercing Glare. Only works with `Timing` 22 & 24.<br><br>[Click here to see how you get `Name`, `Help`, `CommandName`, `CommandHelp`, `CommandWarning` to show ingame.](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) |
| Grouping | `RootCommandSid` - The root command of a skill. Used for Corrin/Camilla's Dragon Veins. You select this skill command to access the branch skill commands which contain the actual skill affects. Mostly a dummy skill.<br><br>This skill will not show in the command menu if unit doesn't have at least 1 sub command.<br><br>Only works with `Timing` 21-23. Cannot have a `RootCommandSid` within a `RootCommandSid`.<br><br>If branch commands `SID`s are obtained through Skill.xml, may only show those commands if inserted in `SyncSids`.<br><br>There's a difference between obtaining the `RootCommandSid` that syncs to the Branch Command `SID`s & just the Branch Command `SID`s via [Item.xml `PassiveSids`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>For reasons currently unknown, when you obtain a `RootCommandSid` that syncs to their Branch Command `SID`s, you are able to use [Range_CountCommands](https://github.com/DivineDragonFanClub/Lythos/wiki/Conditionals-and-Skill-Commands#skill-commands) & it will work just fine.<br><br> When you obtain just Branch Commands & you have the `RootCommandSid`, you're forced to use [UnitSkillCommand](https://github.com/DivineDragonFanClub/Lythos/wiki/Conditionals-and-Skill-Commands#skill-commands) if you want to emulate [Range_CountCommands.](https://github.com/DivineDragonFanClub/Lythos/wiki/Conditionals-and-Skill-Commands#skill-commands) |
| Icons | [`IconKind`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconKind) & [`IconLabel`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconLabel)<br><br>`IconBmap` - The icon used in the battle map on the bottom right of the tile the map character model is on. The same place where [Poison icons](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#badignore--badstate) are placed. Ignores `Condition`.<br><br>The game just uses the pictures labeled as Effect Icons located [here](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/210389/) as `IconBmap`'s, but anything can be used as an `IconBmap`.<br>As long as you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites).<br><br>If there's a limit to how many BmapIcons a unit can have, it's not realistically reachable. |
| Basic [Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags) | `Priority` - There are two ranges of `Priority` which do two different things & have different properties. If you edit the `Priority` of a skill currently active in a map, then [Reload game data,](https://github.com/Raytwo/Cobalt/wiki/Game-data-&-message-reload) then go back to the map, the game will freeze.<br><br>**`Priority` 1-50** - Skills like Speedtaker & Level Boost swap out sub-skills to increase in power work by being next to each other and in ascending priority order in Skill.xml.<br><br>Skills with higher priorities will override skills above it that have lower priority that isn't 0.<br><br>Used for upgrading skills such as Vantage to Vantage+. Leave at `0` if skill does not have an upgrade.<br><br>Individiual `SID`s are unable to `GiveSids` & `RemoveSids` at the same time if they belong to the same `Priority` group.<br><br>**`Priority` 100-255** - Used by Veronica's Book of Worlds. Allows skills to stack on top of each other instead of overriding the previous one.<br><br>[`Layer`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Layer) [`Order`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Order)<br><br>[`Life` & `Cycle`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#life--cycle)<br><br>[`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) [`Frequency`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Frequency) [`Stand`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Stand) [`Action`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) |
| [Conditionals](https://github.com/DivineDragonFanClub/Lythos/wiki/Conditionals-and-Skill-Commands#conditionals) | `Condition` - What needs to be fulfilled in order for the skill to take effect. The game doesn't accept `Condition`s like these, maybe because the game can't check if two different Skill acts added together are greater than something? `(技 + 幸運) &gt;= 50`.<br><br>If you put a skill command in any type of `Condition` which is incompatible with the `Timing` or write it incorrectly, the skill will trigger/give/sync regardless. |
| Act Attributes | `ActNames` - What parameter about the skill/unit/enemy/etc will be modified by the skill. Each `ActName` is separated by a semicolon.<br><br>[`ActOperations`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - What operation will be done to `ActNames`. Separated by a semicolon.<br><br>`ActValues` - The value by which `ActNames` are modified by with respect to `ActOperations`. |
| Arounds | [`AroundCenter`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundCenter) [`AroundTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundTarget)<br><br>`AroundCondition` - Same as `Condition` but for an area around the `AroundCenter`.<br><br>`AroundName` - Same as `ActNames` but for an area around the `AroundCenter`.<br><br>[`AroundOperation`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - Same as `ActOperation` but for an area around the `AroundCenter`.<br><br>`AroundValue` - Same as `ActValues` but for an area around the `AroundCenter`. |
| Gives/SID Manipulation | [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget)<br><br>`GiveCondition` - Conditions that must be fulfilled for `GiveTarget` to receive `GiveSids`. Copies what's written in `Condition`.<br><br>`GiveSids` - The `SID`s that will be given to GiveTarget. If `Timing`s 2-16 `SID`s contain `GiveSids` that raise or lower `EnhanceValue`.Stat, those specific SIDs are given after combat/staff use, like if they were given at `Timing="18"`.<br><br>If `Action` is above 0, most of the time, will give the other unit in combat (& staff use/dance?) the SID written here.<br><br>Can't during battle (& staff use/dance?) give other unit more than 1 `SID` in a `Priority` group in the 1-50 range.<br><br>`RemoveSids` - The SIDs that will be removed from `GiveTarget`. `Timing="20"` skills may not be able to be removed if inserted here.<br><br>`SyncConditions` - Conditions required to be met for `SyncSids` to be received by a unit.<br><br>Can't check for more than two skills in Condition within `SyncConditions`? <br><br>`SyncSids` - The SIDs that will be synced to a unit. Usually done in favor of `GiveSids` for Engage Attack bonuses. An individual `SID` can't sync to the same SID more than once.<br><br>`RebirthSid` - Unused. The skill set here is gained outside of combat (& staff use?) when the skill it's set in reaches the end of its `Life`.<br>[An example.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#rebirthsid-data-block)<br><br>There's something called Age which is related to this but is used for [code modding.](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading)<br>If skill matches cycle mask (combining multiple cycles into one value) then, Skill's Age + 1<br>If Skill's Life < Skill's Current Age then give Rebirth Skill and remove the skill from the array<br>Age gets updated by cycle. If Age is equal/greater than Life then give Rebirth<br><br>**Age Limit: 255**<br><br>`EngageSid` - Allows skills to be upgraded when engaging with an Emblem. Unknown how it fully works but is used to upgrade Eirika/Ephraim's Brace skills into Eclipse Brace.<br><br>`ChangeSids` - Allows skills to switch between other ones. Primarily used for Eirika and her skills. Whatever skill is written first left to right is the skill units will start with.<br><br>If there are more than two `SID`s within `ChangeSids`, the emblem equipped will automatically switch to a different character & skill start of each turn. |
| [Class Skill Attributes](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#class-skill-attributes) | `CooperationSkill` `HorseSkill` `CovertSkill` `HeavySkill` `FlySkill` `MagicSkill` `PranaSkill` `DragonSkill` |
| [Range Attributes](https://github.com/DivineDragonFanClub/Lythos/wiki/Range) | `AttackRange` - The attack range of Area of Effect skills. Defined in Range.xml.<br><br>`OverlapRange` - Range used for skills that overlap with terrain. The terrain set is defined in `OverlapTerrain`.<br><br>`OverlapTerrain` - Terrain that is set in the `OverlapRange`. Defined in Terrain.xml.<br><br>`ZocRange` - The range of the skill's Zone of Control.<br><br>[`ZocType`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#ZocType) |
| Work Attributes | [`Work`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Work)<br><br>[`WorkOperation`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - The mathmatical operation done on `Work`.<br><br>`WorkValue` - The value that the `WorkOperation` will be done to `Work`. |
| Misc. Attributes | [`Power`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Power)<br><br>`Rewarp` - [Click](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#fields) & then CTRL+F `Rewarp` to learn more.<br><br>`Removable` - The number of spaces a unit can move. Used for Canter. Does not trigger when `Timing` 22-24 commands are used. <br><br>`VisionCount` - The number of doubles spawned. Used for Call Doubles.<br><br>`Cost` - The amount of Engage turn spent to use this skill. Used for the Combat Arts of Edelgard, Dimitri and Claude. A.K.A. Raging Storm, Atrocity & Fallen Star. |
| Movement Attributes | `MoveSelf` - The number of spaces a unit will move when using this skill. Used in Advance & Swap. Can allow self to move through walls. When integer is over 0, Smash effect is disabled.<br><br>`MoveTarget` - The number of spaces a target unit will move when using this skill. Used in Reposition. Can't allow target to move through walls if `Timing="21"`, but can if `Timing="22"`. When integer doesn't equal 0, Smash effect is disabled.<br><br>Both fields only work if they are on the same x &/or y axis as another unit. May only work during `Timing` 21-22.|
| Secondary Range Attributes | [`RangeTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#RangeTarget)<br><br>`RangeI` - The inner range of effect of the skill. `RangeI="0"` means it starts at the same tile as the target unit.<br><br>`RangeO` - The outer range of effect of the skill.<br><br>`RangeAdd` - Extends the range of `RangeTarget` by this many spaces. Used in Wind God.<br><br>`RangeExtend` - Extends the area of effect for `RangeTarget` by this many spaces. Used in Augment. |
| Efficacy Attributes | [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag)<br><br>`Efficacy` - Grants effectiveness to a certain enemy type. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.<br><br>`EfficacyValue` - The damage multiplier caused by this skill to `Efficacy` type. Commonly `3` for most effectiveness skills.<br><br>`EfficacyIgnore` - Ignores effectiveness damage from the `EfficacyValue`. |
| Bads | [`BadIgnore` & `BadState`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#badignore--badstate) |
| Weapon Selection | [`WeaponProhibit`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#WeaponProhibit) |
| [Stat Enhancements](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) | `EnhanceLevel` `EnhanceValue.Hp` `EnhanceValue.Str` `EnhanceValue.Tech` `EnhanceValue.Quick` `EnhanceValue.Luck` `EnhanceValue.Def` `EnhanceValue.Magic` `EnhanceValue.Mdef` `EnhanceValue.Phys` `EnhanceValue.Move` |
| [Weapon Level Buffs](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Weapon-Level-Buffs) | `WeaponLevel.None` `WeaponLevel.Sword` `WeaponLevel.Lance` `WeaponLevel.Axe` `WeaponLevel.Bow` `WeaponLevel.Dagger` `WeaponLevel.Magic` `WeaponLevel.Rod` `WeaponLevel.Fist` `WeaponLevel.Special` |
| Leftover Attributes | `EquipIids` - Forces the equipment of a certain `IID`. Used commonly in some Engage Attacks such as Warp Ragnarok & Summon Heroes. Works with `Timing` 21. Weapon will show during `Timing` 22, but doesn't actually do anything.<br><br>[`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Effect) is required for `IconLabel`s to pop up!<br><br>`InheritanceCost` - The SP required to inherit the skill from an Emblem.<br><br>`InheritanceSort` - The position of a skill in the Inherited Skills window of the Manage Skills menu. The inherited skills from earlier obtained emblems are placed higher. The skills within an emblem's inheritable pool are then placed by this value. Lower values are placed higher within that inheritable skill pool. |
| [Miscellaneous](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Miscellaneous) | [Unit Status](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#UnitStatus)<br><br>[Noteworthy Skills](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Noteworthy-Skills) [Engage Attacks](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Engage-Attacks) [Not Dummy Skills](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Not-Dummy-Skills)<br><br> [To-Do List/Needs Testing](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#To-Do-ListNeed-Testing)<br><br> [Basic Terminology](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Basic-Terminology) [Common Skill Data Types](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Skill-Data-Types) [Credits](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Credits) |

###### RebirthSid Data Block
<details>

This skill is an edited version from [wexiyeb618's Overhaul.](https://gamebanana.com/mods/495866)

[Job.xml](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class)

```xml
<Style="スタイル無し" Name="MBSID_None" Help="MBSID_H_None" Skills="SID_If_PlayerTeam_SyncToSkills;" />
<Style="連携スタイル" Name="MBSID_Cooperation" Help="MBSID_H_Cooperation" Skills="SID_If_PlayerTeam_SyncToSkills;SID_チェインアタック許可;" />
<Style="騎馬スタイル" Name="MBSID_Horse" Help="MBSID_H_Horse" Skills="SID_If_PlayerTeam_SyncToSkills;" />
<Style="隠密スタイル" Name="MBSID_Covert" Help="MBSID_H_Covert" Skills="SID_If_PlayerTeam_SyncToSkills;SID_地形回避有利時２倍;" />
<Style="重装スタイル" Name="MBSID_Heavy" Help="MBSID_H_Heavy" Skills="SID_If_PlayerTeam_SyncToSkills;SID_相性ブレイク無効;" />
<Style="飛行スタイル" Name="MBSID_Fly" Help="MBSID_H_Fly" Skills="SID_If_PlayerTeam_SyncToSkills;" />
<Style="魔法スタイル" Name="MBSID_Magic" Help="MBSID_H_Magic" Skills="SID_If_PlayerTeam_SyncToSkills;SID_相手の地形回避有利時０;" />
<Style="気功スタイル" Name="MBSID_Prana" Help="MBSID_H_Prana" Skills="SID_If_PlayerTeam_SyncToSkills;SID_チェインガード許可;" />
<Style="竜族スタイル" Name="MBSID_Dragon" Help="MBSID_H_Dragon" Skills="SID_If_PlayerTeam_SyncToSkills;" />
```

If player team deals more [rounds of attack, aka Orders](https://github.com/DivineDragonFanClub/Lythos/wiki/The-Art-of-Battle-%E2%80%90-Skills-and-Combat) than foe, next round they are forced to have the inverse & vice versa.

```
[MSID_H_UnitDouble_FoeSingle]
Unit will follow up & foe
won't (if they're able) if
any of them deal regular attacks.
Opposite skill gained after battle.
```

```
[MSID_H_FoeDouble_UnitSingle]
Foe will follow up & unit
won't (if they're able) if
any of them deal regular attacks.
Opposite skill gained after battle.
```

Skill.xml

```xml
<Param Sid="SID_If_PlayerTeam_SyncToSkills" SyncConditions="軍 == １軍;軍 == １軍;軍 == １軍;軍 == １軍;" SyncSids="SID_If_Unit_Dealt_MoreRoundsOfCombat_Than_Foe;SID_If_Foe_Dealt_MoreRoundsOfCombat_Than_Unit;SID_Give_FoeDouble_UnitSingle;SID_Give_UnitDouble_FoeSingle;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_If_Unit_Dealt_MoreRoundsOfCombat_Than_Foe" Timing="4" Condition="スキル所持(&quot;Double_Change&quot;) == 0 &amp;&amp; 手番回数 &gt; 相手の手番回数" GiveTarget="1" GiveSids="SID_Enable_Give_FoeDouble_UnitSingle;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_If_Foe_Dealt_MoreRoundsOfCombat_Than_Unit" Timing="4" Condition="スキル所持(&quot;Double_Change&quot;) == 0 &amp;&amp; 相手の手番回数 &gt; 手番回数" GiveTarget="1" GiveSids="SID_Enable_Give_UnitDouble_FoeSingle;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Enable_Give_FoeDouble_UnitSingle" Cycle="1" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Enable_Give_UnitDouble_FoeSingle" Cycle="1" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Give_FoeDouble_UnitSingle" Timing="18" Condition="スキル所持(&quot;Enable_Give_FoeDouble_UnitSingle&quot;)" GiveTarget="1" GiveSids="SID_Battle_ToGetRidOf_Unit_Double_Foe_Single;" RemoveSids="SID_Enable_Give_FoeDouble_UnitSingle;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Give_UnitDouble_FoeSingle" Timing="18" Condition="スキル所持(&quot;Enable_Give_UnitDouble_FoeSingle&quot;)" GiveTarget="1" GiveSids="SID_Battle_ToGetRidOf_Unit_Single_Foe_Double;" RemoveSids="SID_Enable_Give_UnitDouble_FoeSingle;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Battle_ToGetRidOf_Unit_Single_Foe_Double" Cycle="6" SyncSids="SID_Unit_Single;SID_Foe_Double;SID_FoeDouble_UnitSingle;SID_Double_Change;" RebirthSid="SID_Battle_ToGetRidOf_Unit_Double_Foe_Single" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Battle_ToGetRidOf_Unit_Double_Foe_Single" Cycle="6" SyncSids="SID_Unit_Double;SID_Foe_Single;SID_UnitDouble_FoeSingle;SID_Double_Change;" RebirthSid="SID_Battle_ToGetRidOf_Unit_Single_Foe_Double" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Unit_Single" Timing="3" Condition="手番回数 &gt; 0" ActNames="手番回数;" ActOperations="=;" ActValues="min(手番回数, 1);" Flag="65" InheritanceCost="1" />
<Param Sid="SID_Foe_Double" Timing="3" Condition="相手の手番回数 &gt; 0 &amp;&amp; 相手のスキル所持(&quot;追撃不可&quot;) == 0" ActNames="相手の手番回数;" ActOperations="=;" ActValues="max(相手の手番回数, 2);" Flag="65" InheritanceCost="1" />
<Param Sid="SID_Unit_Double" Timing="3" Condition="手番回数 &gt; 0 &amp;&amp; スキル所持(&quot;追撃不可&quot;) == 0" ActNames="手番回数;" ActOperations="=;" ActValues="max(手番回数, 2);" Flag="65" InheritanceCost="1" />
<Param Sid="SID_Foe_Single" Timing="3" Condition="相手の手番回数 &gt; 0" ActNames="相手の手番回数;" ActOperations="=;" ActValues="min(相手の手番回数, 1);" Flag="65" InheritanceCost="1" />
<Param Sid="SID_UnitDouble_FoeSingle" Name="MSID_UnitDouble_FoeSingle" Help="MSID_H_UnitDouble_FoeSingle" IconBmap="UnitDouble_FoeSingle" Cycle="1" Timing="20" GiveTarget="1" GiveSids="SID_個人ダミー;" InheritanceCost="1" />
<Param Sid="SID_FoeDouble_UnitSingle" Name="MSID_FoeDouble_UnitSingle" Help="MSID_H_FoeDouble_UnitSingle" IconBmap="FoeDouble_UnitSingle" Cycle="1" Timing="20" GiveTarget="1" GiveSids="SID_個人ダミー;" InheritanceCost="1" />
<Param Sid="SID_Double_Change" Flag="1" InheritanceCost="1" />
```

</details>

### IconKind
<details>

The type of icon, the default value is `0`. Used for effectiveness at a value of `1`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | [These](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211076/) [pictures](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211077/). |
| 1 | Efficacy | [The pictures labeled as Effectiveness Balloons.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/210389/) |
| 2 | Category | Unknown & unused. |
</details>

### IconLabel
<details>

The icon the skill will use. Icons are automatically assigned by `SID` but this field can give a skill a different icon. Anything can be used as `IconLabel`, as long as its `IconKind="0"` and you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites).

If red Enemy Team gains skills with visible `IconLabel`s during battle, if they have room for it, it will show in the UI while they have it. Max 4.

<img alt="Enemy Team Obtaining Skill Icons" src="https://github.com/user-attachments/assets/5e83d607-9f43-400a-ba0b-85a685e73a53" />

If the `IconLabel` of a class skill has lower `Priority` & is syncing to a skill with higher `Priority`, & its `SyncConditions` are fulfilled, the `IconLabel`s' colors will be dulled, like how it is when a unit doesn't have enough SP to inherit a skill. When `SyncConditions` aren't fufilled, the `IconLabel` will only get its color back in Unit Details. The color will come back outside of Unit Details when a phase passes.  

<img src="https://github.com/user-attachments/assets/a3f90650-791c-453a-b964-26435e15740a" />

In [`Combat` & `Onmap`,](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable) a maximum of 6 `IconLabel`s can pop up at once.
<img src="https://github.com/user-attachments/assets/3a0e8db8-1a6d-4bf6-8f81-6c740b525a85" />

</details>

### Layer
<details>

Unknown & Unused.

| Value | Term | Description |
|-------|------|-------------|
| 1 | A |  |
| 2 | B |  |
| 4 | C |  |
| 8 | D |  |

</details>

### Order
<details>

When the skill will do its effects. Higher order means it will take priority over other effects. For example, Unit A attacks Unit B. Unit A has a skill to increase damage by 3 and Unit B has a skill that halves damage. If A's skill has a higher order than B, then the damage gained by the skill will NOT be halved.

This is important to keep track of if you have skills that affect the same [Skill Command](https://github.com/DivineDragonFanClub/Lythos/wiki/Conditionals-and-Skill-Commands#skill-commands) during the same [`Timing`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) Your skill may require a different value other than 0 so that it works the way you want it to. An example of that below.

This is Quick Reposte[+], straight from the game.

```ini
[MSID_QuickResponse]
Quick Riposte

[MSID_H_QuickResponse]
If unit's HP is 80% or more and foe
initiates combat, unit will always
follow up (if weapon allows).

[MSID_QuickResponse+]
Quick Riposte+

[MSID_H_QuickResponse+]
If unit's HP is 60% or more and foe
initiates combat, unit will always
follow up (if weapon allows).
```

```xml
<Param Sid="SID_切り返し" Name="MSID_QuickResponse" Help="MSID_H_QuickResponse" Priority="1" Order="-10" Timing="3" Stand="2" Condition="( HP*100 &gt;= MaxHP*80 ) &amp;&amp; 手番回数 == 1 &amp;&amp; スキル所持(&quot;追撃不可&quot;) == 0" ActNames="手番回数;" ActOperations="=;" ActValues="2;" Flag="64" Effect="シンクロスキル" InheritanceCost="2000" InheritanceSort="215" />
<Param Sid="SID_切り返し＋" Name="MSID_QuickResponse+" Help="MSID_H_QuickResponse+" Priority="2" Order="-10" Timing="3" Stand="2" Condition="( HP*100 &gt;= MaxHP*60 ) &amp;&amp; 手番回数 == 1 &amp;&amp; スキル所持(&quot;追撃不可&quot;) == 0" ActNames="手番回数;" ActOperations="=;" ActValues="2;" Flag="64" Effect="シンクロスキル" InheritanceCost="3000" InheritanceSort="215" />
```

The below is a skill from [Bonded Legacy,](https://gamebanana.com/mods/640281) description is slightly edited.

```ini
[MSID_BondRing_Roy_Wolt]
Close Counter

[MSID_H_BondRing_Roy_Wolt]
If foe initiates combat at 1 range
while user is using a bow, user can
counterattack once. Doesn't trigger
during engage attacks or if unit is
broken.
```

```xml
<Param Sid="SID_BondRing_Roy_Wolt" Name="MSID_BondRing_Roy_Wolt" Help="MSID_H_BondRing_Roy_Wolt" Order="-11" Timing="3" Stand="2" Condition="戦闘距離 == 1 &amp;&amp; 手番回数 == 0 &amp;&amp; 武器の種類 == 弓 &amp;&amp; スキル所持(&quot;気絶&quot;) == 0" ActNames="手番回数;" ActOperations="+;" ActValues="1;" Flag="64" Effect="汎用スキル" InheritanceCost="1000" InheritanceSort="3906"/>
```

There may be cases where changing the `Order` won't have skills work in tandem so you need to change the [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#timing) of specific skils. In [wexiyeb618's Overhaul,](https://gamebanana.com/mods/495866) Pincer Attack had to have a later [`Timing`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#timing) at least 4, for that and [these skills](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#rebirthsid-data-block) to work as intended. 

The skills below have an `Order` that isn't 0.

If a base skill is written here, assume it's plus versions, class type bonus versions, are also there. Also, if a skill is written as `SID_...` and has :arrow_left:, those are the skills that actually have the `Order` written in the left column.

[This sheet](https://docs.google.com/spreadsheets/d/1qFcABi455ZzLh0Drz1yZAxat5i_GWxIv3SPEDdlcZRE/edit?gid=2092817744#gid=2092817744) was used to fill out the table below.

| Value | Skills Used |
|-------|-------------|
| -10 | Quick Riposte, Pincer Attack |
| 10 | Poison Strike, Savage Blow, Seal (Stat), Spirit Strike, Speedtaker, Draconic Hex, Dreadful Aura, Attuned, Diffuse Healer(2), Battlewise, Flickering Flower, Flame/Poison Gambit, Raging Storm, Fallen Star, Level Boost, Soar[Dragon class type bonus], Friendly Boost<br><br>`SID_ブレイク時追撃_ダメージ５０％` :arrow_left:, halves damage.<br>Break Defenses give skill<br><br>`SID_カウンター_ダメージ５０％` :arrow_left:, halves damage.<br>Divine Speed give skill<br><br>`SID_撃破時エンゲージカウント＋１` :arrow_left:, Engage Meter+1 on KO.<br>Liberation [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>`SID_撃破時周囲エンゲージカウント＋１` :arrow_left:, +1 to Adjacent Ally Engage Meter.<br>Lyration [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>Adaptability & it's sync skills<br>`SID_適応能力_守備_効果_削除` :arrow_left:, Defense Effect Removal.<br>`SID_適応能力_魔防_効果_削除` :arrow_left:, Resistance Effect Removal.<br><br>`SID_囮_消去_戦闘後` :arrow_left:, Decoy Disappear Post-fight.<br>sync skill of `SID_囮`, skill with Decoy [`BadState`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#badignore--badstate)<br>Assign Decoy give skill<br><br>`SID_カミラエンゲージ技_アロマ配置`:arrow_left:, Dark Inferno Place Glow Terrain<br>Dark Inferno [Qi Adept class type bonus] sync skill<br><br>`SID_負けず嫌い_撃破判定` & `SID_負けず嫌い_E005_撃破判定付与` :arrow_left:, Rivalry [Fell Xenologue 5] Condition Met<br>`SID_負けず嫌い_撃破判定付与` & `SID_負けず嫌い_E005_撃破判定` give skill, Rivalry [Fell Xenologue] Condition<br>sync skill of Rivalry<br><br>`SID_役に立ちたい_E00#_撃破判定` :arrow_left:, Wounded Pride Fell Xenologue Condition Met<br>`SID_役に立ちたい_E00#_撃破判定付与` give skill, Wounded Pride Fell Xenologue Condition<br>sync skill of Wounded Pride<br><br>`SID_牙呪_発動` :arrow_left:, Fang Curse Triggered<br>give skill of `SID_牙呪`, Fang Curse<br>Fang [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>`SID_相手の防御力半減` :arrow_left:, Halves Foe Defenses.<br>Dragonstone & Engage Tiki Breath [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>`SID_EN_お弁当_発動済み` :arrow_left:, Enchant Surge Meal Trigger<br>Survival give skill<br><br>`SID_戦技_落星_効果_戦闘後消去` :arrow_left:, Fallen Star Effect Removal.<br>`SID_戦技_落星_効果` sync skill, Fallen Star Effect.<br>Falling Star give skill |
| 20 | `SID_チキ_ブレス` :arrow_left: & Class type bonus versions<br>Engage Tiki Dragon Breath [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1) that sets terrain after battle. |
| 30 | Book I: Seal<br>Book II: Flame<br>Book III: Death<br>Book IV: Dream<br>Book V: Science<br><br>Decisive Strike |
| 50 | `SID_追撃不可` :arrow_left:, the (No Follow-up), skill which is found in the following:<br><br>Thunder, Elthunder, Bolting, some of Fell Sombron/Nil [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>also the sync skill of...<br><br>`SID_スマッシュ`<br>Blades, Greatlances, Greataxes, Smash weapons [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>`SID_弾丸スキルセット`<br>Cannonball [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>`SID_チキ_ブレス`<br>Class type bonus versions<br>Engage Tiki Dragon Breath [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>Present in m007 [`Scripts`](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting) |
| 60 | Brute Force |
| 65 | Staff Mastery, Healtouch |
| 70 | Merciless, Golden Lotus<br><br>`SID_魔法ダメージ５０％` :arrow_left:, reduces damage by 50%.<br>`SID_魔法ダメージ６０％` :arrow_left:, reduces damage by 60%.<br>Echo give skill<br><br>`SID_杖回復量＋２０％` :arrow_left:, +20% to Healing Power.<br>Augment Qi Adept bonus |
| 75 | Healing Light, Diffuse Healer(1) |
| 85 | `SID_ダメージ１２０％` :arrow_left:, +20% to damage.<br>Quadruple Hit [Dragon class type bonus] sync skill<br><br>Great Aether(2), Lethality<br><br>`SID_確率被ダメ半減` :arrow_left:, Chance to Halve Damage.<br>Aegis Shield, Thyrsus & Rafail Gem [`Items`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item) passive skill. |
| 90 | Bane |
| 91 | `SID_敵エンゲージ技ダメージ軽減` :arrow_left:<br><br>[`God`/Emblem<br>`Level Data`<br>`Level 1`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#level-data)<br><br>Engage skill for equippable emblems. Reduces Engage Attack damage by 20%. |
| 92 | `SID_ダメージ無効化_防御時` :arrow_left:, Nullify Damage on Defense<br>`SID_ダメージ無効化` sync skill, Nullify Damage.<br>Present in all difficulties of the Chapter 11 version of Veyle [`Characters`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) &<br>G001 & G006 [`Scripts`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting)<br><br>`SID_ダメージ軽減#_防御時` & `SID_ダメージ軽減１_防御時_ノーマル用` :arrow_left:, Reduce Damage # Defense [Normal]<br>Fell Barrier [Normal] sync skill<br><br>Hold Out (Defense)<br>Meal [`Items` Enchant Surge skill,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#other-effects) Survival (Defense)<br><br>`SID_受けるダメージ-50_防御時` :arrow_left:, Damage -50 on defense<br>Sigil Protection sync skill<br><br>Shield Gambit |
| 93 | [Un]Holy Stance<br><br>Reflect Phys.<br>Defense Tonic [`Items` Enchant Surge skill.]((https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>Reflect Magic<br>Resistance Tonic [`Items` Enchant Surge skill.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)<br><br>`SID_マジックシールド` :arrow_left:, deal 50% magical foe damage back.<br>Reflect [`Items` give skill.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1) |
| 94 | `SID_ダメージ無効化_攻撃時` :arrow_left:, Nullify Damage on Attack<br>`SID_ダメージ無効化` sync skill, Nullify Damage.<br>Present in all difficulties of the Chapter 11 version of Veyle [`Characters`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) &<br>G001 & G006 [`Scripts`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting)<br><br>`SID_ダメージ軽減#_攻撃時` & `SID_ダメージ軽減#攻撃時_ノーマル用` :arrow_left:, Reduce Damage # Attack [Normal]<br>Fell Barrier [Normal] sync skill<br><br>Hold Out (Attack)<br>Meal [`Items` Enchant surge skill,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#other-effects) Survival (Attack)<br><br>`SID_受けるダメージ-50_攻撃時` :arrow_left:, Damage -50 on Attack<br>Sigil Protection sync skill |
| 95 | `SID_手加減` :arrow_left:, deals damage like Mercy skill.<br>sync skill of `SID_火炎砲台` :arrow_left: & chapter versions, Flame Cannon combat stats.<br><br>Bond Breaker(+). |
| 97 | `SID_ダメージ３０％` :arrow_left:, deals damage at 30%.<br>Lodestar Rush & Astra Storm sync skill.<br><br>`SID_ダメージ２０％` :arrow_left:, deals damage at 20%.<br>Astra Storm [Enemy Emblem versions] sync skill.<br><br>[Enemy Emblem versions]<br><br>`SID_リンエンゲージ技_闇_気功`<br>[`God`/Emblem `Main` Engage Attack](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#fields) of `GID_M010_敵リン`, Chapter 10 Enemy Lyn Emblem<br><br>`SID_リンエンゲージ技_威力減`<br>Paralogue 4 Lyn [`Characters`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#characters) Engage skill |
| 99 | Pair Up, Mercy<br><br>Ignore Chain<br>HP Tonic [`Items` Enchant Surge sync skill,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#other-effects) `SID_EN_HPの薬_効果#`.<br><br>`SID_死亡回避` :arrow_left:, Avoid Death<br>`Main` `Dispos` `Chapters` 1 & 6 unit skill<br>Present in m001, m006 & m011 [`Scripts`](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting)<br>all difficulties of Chapter 11 version of [`Characters`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character) Veyle<br><br>`SID_戦技_落星_効果_命中０` :arrow_left:<br>Fallen Star Foe Hit 0 |
| 100 | Solar/Eclipse Brace, Sol, Back At You<br><br>`SID_カウンター_竜族効果` :arrow_left:, Divine Speed [Dragon class type bonus] heal<br><br>`SID_アイクエンゲージ技_回復` :arrow_left:, Great Aether heal<br><br>`SID_リザイア` :arrow_left:, Nosferatu [`Items`equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1) heal<br><br>`SID_陽光_回復` & `SID_陽光_回復_気功` :arrow_left:, Flare heal<br><br>`SID_ルーンソード_効果` :arrow_left:, Runesword [`Items` equip skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1) heal |
</details>

### Life & Cycle
<details>

**Life:** How long a skill last in accordance to its `Cycle`.

**Cycle:** When the skill is advanced in its `Life`. Tied to `Life`.

Determines when a skill expiration counter (starts at 0) should go +1. When this counter reaches the value determined in `Life`, the skill expires. E.g., `Cycle=”7” Life=”4”` means that a skill will expire after the unit with the skill initiated four battles. Affected by [`Flag`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag)

Try adding +1 to `Life` if the skill isn't working the way the you want it to.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | If gained during chapter/skirmish outside of battle/staff use/dance, skill can persist after chapter/skirmish is complete. When skill is gained during combat/staff use/dance, skill will remove itself after battle. |
| 1 | Map | Refers to the duration of a chapter. |
| 2 | PhaseBefore | Counter goes up at the beginning of turn. |
| 3 | PhaseAfter | Counter goes up at the end of turn. Is there a significant difference between `Cycle="2"` & `Cycle="3"`? |
| 4 | Fixed | Refers to when a unit finishes its action. When `Life` is 2, the skill will auto expire at (end of phase or start of next phase.) |
| 5 | Engaged | Used in Attuned. Counts engage durations. Unit must not have `SID` with Reactable [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) in order to gain `SID` with this cycle. |
| 6 | Battled | Counter goes up after every battle of the unit. If unit has no weapon or has weapon unequipped, no `Life` is removed? Staves can't remove a `Life` of skills with this `Cycle`.  |
| 7 | BattledOf | Counter goes up after a battle the unit initiated. Staves can't remove a `Life` of skills with this `Cycle`. |
| 8 | BattledDf | Counter goes up after a battle the foe initiated. |

</details>

## Timing
<details>

When the skill activates or is in effect.

Can fit maximum of 9 Timing 5 Icon Labels for each unit in [`Combat`.](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable)
<img src="https://github.com/user-attachments/assets/3a0e8db8-1a6d-4bf6-8f81-6c740b525a85" />

[What is **Order**, **Action**, & **Attack**?](https://github.com/DivineDragonFanClub/Lythos/wiki/The-Art-of-Battle-%E2%80%90-Skills-and-Combat)

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Unknown/**Needs Testing** - The only significant difference known between this `Timing` & `Timing` 1 is that this Timing can be used as a [AssetTable condition?](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable#common-conditions) |
| 1 | Always | Skill is always active. Used in skills that affect [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements), skills that sync to skills that affect [`BadIgnore`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadIgnore) & Wind God. It doesn't seem `Timing="1"` is necessary for those type of skills to work.<br><br>Can't give skills to others in map. |
| 2 | BattleBefore | Skill can activate before battle calculations are taken into effect, and specifically used for Attack Speed related skills, such as Air Raid, Chaos Style, and the enemy-only Darting Blow and Darting Stance. |
| 3 | BattleDetail | Skill can activate just before battle calculations are done for the pre-battle information screen. Used for many skills, including Fairy-Tale Folk, Fair Fight, Share Spoils, etc. |
| 4 | BattleInvoke | **Needs testing.** Used in Hold Out, World Tree, Divine Speed, Echo, Let Fly & Great Sacrifice. |
| 5 | BattleStart | Activates at the start of battle, typically for checks used during damage calculations. Used in Merciless.<br><br>Very similar to `Timing="3"`, except when there is a skill icon attached, the icon will also fully show for the duration of the combat animation.<br><br>A maximum of 9 of these skill icons can be on screen. [Picture.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)<br><br>If [`Stand`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Stand) doesn't equal 2, [`Action`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) can't equal 2. |
| 6 | OrderStart | **Needs testing.** Used in Moved To Tears, `SID_旋風`, skill that enables brave attacks for brave weapons, Wind Adept, Break Defenses sub skills, Engage Attacks & other.  |
| 7 | ActionStart | **Needs testing.** Frequently used in skills with the EnableChaining flag enabled, used in Momentum & Engage Attacks. [`IconLabel`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconLabel)s can pop up at the start of chain attacks during this `Timing`. |
| 8 | AttackStart | **Needs testing.** On some skills that trigger before an Attack, like Sandstorm and Grasping Void. |
| 9 | AttackBranch | **Needs testing.** Used in ‘Divine Pulse’, Sure Strike, Fallen Star & Surge's equip skill. |
| 10 | HitBefore | Skill can activate just before a unit is about to be hit. Used in skills such as Smash+. |
| 11 | HitAfter | Skill can activate after unit is hit. Used in skills such as Hobble. Even though the Break status can be inflicted in other `Timing`'s, this specific `Timing` enables the Break text to show in the battle forecast & the Break animation. |
| 12 | HitAffect | Skill can activate as an additional effect during a hit. Used in skills such as Sol or Back At You.<br><br>Needs `ActNames`, `ActOperations` & `ActValues` in order for skill [`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Effect) to play. |
| 13 | AttackEnd | Skill can activate after an Attack has finished. Used only in Break Defense. |
| 14 | ActionEnd | **Needs testing.** Unused on any skills in Version 2.0.0. Activates probably after an Action is finished? |
| 15 | OrderEnd | **Needs testing.** Used exclusively in Alacrity. Activates after an Order is finished? |
| 16 | BattleEnd |**Needs testing.** Unused on any skills in Version 2.0.0. |
| 17 | BattleResult | Skill activates after battle finishes, effects after battle exp/item gain. Used in skills like ‘Void Curse’ and the ‘Get 500G’ type skills. |
| 18 | BattleAfter | Usually used for skills that have after battle effects like Draconic Hex, Dreadful Aura, and Savage Blow. Can execute `ActNames` & `AroundName` at the same time. |
| 19 | Around | Skill activates when condition occurs around the unit after battle/staff use. Used in skills such as ‘Get Behind Me’.<br><br>If you want to make a skill like Speedtaker using this `Timing`, you have to give a near copy of this skill, (it still needs a different `SID`) & the stat buff for each copy. [Example.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing-19-Data-Block)<br><br>Can't execute `ActNames` & `AroundName` at the same time, if both can execute, will only execute `ActNames`. |
| 20 | Support | Skill is active constantly (assuming conditions are fulfilled), giving skills that can be removed, providing support to nearby allies on map. Used in skills such as ‘Mentorship’.<br><br>[A maximum of 11 Skill Effect Icons can be shown at a time.](#Timing_20_Max_Icon_Labels_Picture)<br><br>Skills given only if unit[s] are within range, if not in range, then no more given skill.<br><br>The game will prioritize showing skill icons that are located higher in the Skill.xml file, if you go over 11 Skill Effect icons.<br><br>Can't give skills that are Timing 20 or over, but you can give a Dummy SID which then syncs to a Timing 20 or over SID.<br><br>Can't go away through [`Cycle="4"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#life--cycle)<br><br>In order for a Skill Effect Icon to show up on the top left, a skill with `Timing="20"` has to have a skill in its `GiveSids`. The skill given can be a skill that does nothing.<br><br>If unit has skill with higher `Priority` that disables the Timing 20 skill, or has a Timing 20 skill that gives a dummy which syncs to a Timing 20 skill that has a Skill Effect Icon, that icon won't show immediately when selecting a mid battle or bookmark save. You can either, select a unit so that icon shows up again, or you can make [skills like these](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#timing-20-data-blocks) for it to always show in most cases. |
| 21 | BattleCommand | Skill is activated when using a specific command menu selection that affects combat. Typically for combat art skills and gambits. Used in skills such as ‘Echo’, ‘Flame Gambit’ and ‘Run Through’.<br><br>Timing 21 commands are special in that they auto show up if unit has an equippable weapon & foe is within equipabble weapon range. When tethered to a `RootCommandSid`, they lose this speciality. You can bring this back but you'll need [Skill Commands.](https://github.com/DivineDragonFanClub/Lythos/wiki/Conditionals-and-Skill-Commands)<br><br>If you want to give skills that last more than a battle, you need the skill within the `GiveSids` of the `Timing="21"` skill to be the skill that gives the skill that lasts more than just a battle. [Example.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing-21-Data-Block) |
| 22 | ActionCommand | Skill is activated when using a specific command menu selection that forces the unit to commit an action. Another unit must be in range in order for command to show up. Typically for movement/reposition skills. Used in skills such as Swap, Shove & Pivot.<br><br>When [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) doesn't equal 1 or 2, the skill can be used against anyone & the battle forecast will show the combat forecast against that unit, but they don't actually fight. You can't disable this through XML edits but you can make the skill so that the forecast doesn't show them fighting each other. This is through giving the unit themselves a skill that affects the battle forecast. This seems to be the only type of skill that can be given to self using this `Timing`.<br><br>Can't check if stats like Defense are specific range of numbers?<br><br>Can't give skills to self, but can give others `Timing` 20 skill which then gives skill to self. |
| 23 | OverlapCommand | Skill is activated when using a specific command menu selection that affects nearby tiles. Used in Corrin/Camilla’s Dragon Veins.<br><br>Can't give skills using this `Timing`. Can't be used if `OverlapRange` has Emblem Energy tile within range.<br><br>Only checks for `Condition`s if https://github.com/UndertaleAlphys/DragonVeinFix is installed. |
| 24 | SupportCommand | Skills with this `Timing` must have their [`Target="2"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) in order to work. With workarounds, just with XML edits, we're able to give skills to foes.<br><br>[An example that mantains the range preview while only giving skills to foes after use.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing-24-Data-Block-1)<br><br>[An example that maintains the range preview while only giving skills to foes & allies after use.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing-24-Data-Block-2)<br><br>Skill is activated when using a specific command menu selection that affects the unit &/or nearby allies. Even if [`GiveTarget="1"`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) will give skills to allies if `RangeO` is at least 1.<br><br>Used in Byleth’s ‘Instruct’ skills & ‘Shield Gambit’. |
| 25 | FixedNone | Skill is activated after the unit waits without attacking or using an item. Used in ‘Lifesphere’ & Alfred’s ‘Self-Improver’.<br><br>If `SID` has this or 26 as its `Timing`, with the Reactable [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) active, it disables those skills from triggering. |
| 26 | FixedDone | Skill activates after unit acts or waits only on their own phase, and conditions are filled.<br><br>Used in ‘Quality Time’, ‘Groundswell’ and ‘Lost & Found’.<br><br>Can only `RemoveSids` if [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) is 3?<br><br>Even if [`GiveTarget="1`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) will `GiveSids` to not just self, but the appropriate units within its range.<br><br>If unit has no weapon equipped, skills given during this `Timing` that negatively affect [`EnhanceValue.Quick`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) will reduce it but it won't have the Speed stat red or have a red arrow beside it in Unit Details.<br><br>Staves may only be able to give skills to multiple units on map using this `Timing`? |
| 27 | PhaseStart | Activates skill at the start of the unit's turn only during their own phase. Used in ‘Curious Dance’ and ‘Fell Spirit’.<br><br>Can only `GiveSids` & `RemoveSids` if [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) equals 1 or 3.<br><br>If you want `IconLabel` to pop up during this `Timing` but rest of skill is dummy, you must have `GiveTarget` set to 1 or 3 and have a skill in at least `GiveSids` or `RemoveSids`. Will pop up even if unit doesn't have skill in `RemoveSids`.  |

A maximum of 11 Skill Effect Icons can be on screen per unit.
<a name="Timing_20_Max_Icon_Labels_Picture"><img src="https://github.com/user-attachments/assets/b689fd6d-caa2-406c-898e-e6a5eb509160" /></a>

###### Timing 20 Data Blocks

Edited versions of skills from [wexiyeb618's Overhaul.](https://gamebanana.com/mods/495866) [Custom sprites](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites) were used for this skill.

Do you find it hard figuring out what the gender of your foes or allies are by just looking at their Onmap models? These are the skills for you.

```
[MSID_Boy]
Boy

[MSID_H_Boy]
This unit is a boy.

[MSID_Girl]
Girl

[MSID_H_Girl]
This unit is a girl.
```

```xml
<Param Sid="SID_ASkillThatUses_GenderCountCommand_ToCheckFoes" SyncSids="SID_GiveAll_Foes_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing27;SID_GiveAll_Foes_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing26;SID_GiveAll_BoyFoes_BoyIcons_ThatShowDuring_BattlePrep;SID_GiveAll_GirlFoes_GirlIcons_ThatShowDuring_BattlePrep;" />
<Param Sid="SID_GiveAll_Foes_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing27" Timing="27" AroundCenter="1" AroundTarget="2" GiveTarget="3" GiveSids="SID_If_Boy_SyncTo_Boy_IconBmap;SID_If_Girl_SyncTo_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_GiveAll_Foes_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing26" Timing="26" AroundCenter="1" AroundTarget="2" GiveTarget="3" GiveSids="SID_If_Boy_SyncTo_Boy_IconBmap;SID_If_Girl_SyncTo_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_GiveAll_BoyFoes_BoyIcons_ThatShowDuring_BattlePrep" Timing="20" Target="1" Condition="相手の性別 == 男性" GiveSids="SID_Boy_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_GiveAll_GirlFoes_GirlIcons_ThatShowDuring_BattlePrep" Timing="20" Target="1" Condition="相手の性別 == 女性" GiveSids="SID_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_If_Boy_SyncTo_Boy_IconBmap" Cycle="1" SyncConditions="性別 == 男性;" SyncSids="SID_Boy_IconBmap;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_If_Girl_SyncTo_Girl_IconBmap" Cycle="1" SyncConditions="性別 == 女性;" SyncSids="SID_Girl_IconBmap;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Boy_IconBmap" IconBmap="Boy" SyncSids="SID_Boy_SkillEffect_Icon;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Girl_IconBmap" IconBmap="Girl" SyncSids="SID_Girl_SkillEffect_Icon;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Boy_SkillEffect_Icon" Name="MSID_Boy" Help="MSID_H_Boy" IconLabel="Boy" Timing="20" GiveTarget="1" GiveSids="SID_個人ダミー;" InheritanceCost="1" />
<Param Sid="SID_Girl_SkillEffect_Icon" Name="MSID_Girl" Help="MSID_H_Girl" IconLabel="Girl" Timing="20" GiveTarget="1" GiveSids="SID_個人ダミー;" InheritanceCost="1" />

<Param Sid="SID_ASkillThatUses_GenderCountCommand_ToCheckAllies" SyncConditions="軍 == １軍;軍 == １軍;軍 == ２軍;軍 == ２軍;軍 == ３軍;軍 == ３軍;HP != 0;HP != 0;" SyncSids="SID_PlayerTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing27;SID_PlayerTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing26;SID_EnemyTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing27;SID_EnemyTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing26;SID_AllyOrYellowEnemyTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing27;SID_AllyOrYellowEnemyTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing26;SID_GiveAll_BoyAllies_BoyIcons_ThatShowDuring_BattlePrep;SID_GiveAll_GirlAllies_GirlIcons_ThatShowDuring_BattlePrep;" />
<Param Sid="SID_PlayerTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing27" Timing="27" AroundCenter="1" AroundTarget="1" GiveTarget="3" GiveSids="SID_PlayerTeam_If_Boy_SyncTo_Boy_IconBmap;SID_PlayerTeam_If_Girl_SyncTo_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_PlayerTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing26" Timing="26" AroundCenter="1" AroundTarget="1" GiveTarget="3" GiveSids="SID_PlayerTeam_If_Boy_SyncTo_Boy_IconBmap;SID_PlayerTeam_If_Girl_SyncTo_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_EnemyTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing27" Timing="27" AroundCenter="1" AroundTarget="1" GiveTarget="3" GiveSids="SID_If_Boy_SyncTo_Boy_IconBmap;SID_If_Girl_SyncTo_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_EnemyTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing26" Timing="26" AroundCenter="1" AroundTarget="1" GiveTarget="3" GiveSids="SID_If_Boy_SyncTo_Boy_IconBmap;SID_If_Girl_SyncTo_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_AllyOrYellowEnemyTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing27" Timing="27" AroundCenter="1" AroundTarget="1" GiveTarget="3" GiveSids="SID_AllyOrYellowEnemyTeam_If_Boy_SyncTo_Boy_IconBmap;SID_AllyOrYellowEnemyTeam_If_Girl_SyncTo_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_AllyOrYellowEnemyTeam_GiveAll_Allies_GenderIcons_ThatShowWhen_MidBattleSave_Or_Bookmark_IsSelected_Timing26" Timing="26" AroundCenter="1" AroundTarget="1" GiveTarget="3" GiveSids="SID_AllyOrYellowEnemyTeam_If_Boy_SyncTo_Boy_IconBmap;SID_AllyOrYellowEnemyTeam_If_Girl_SyncTo_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_GiveAll_BoyAllies_BoyIcons_ThatShowDuring_BattlePrep" Timing="20" Target="2" Condition="相手の性別 == 男性" GiveSids="SID_Boy_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_GiveAll_GirlAllies_GirlIcons_ThatShowDuring_BattlePrep" Timing="20" Target="2" Condition="相手の性別 == 女性" GiveSids="SID_Girl_IconBmap;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_PlayerTeam_If_Boy_SyncTo_Boy_IconBmap" Cycle="1" SyncConditions="軍 == １軍 &amp;&amp; 性別 == 男性;" SyncSids="SID_Boy_IconBmap;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_PlayerTeam_If_Girl_SyncTo_Girl_IconBmap" Cycle="1" SyncConditions="軍 == １軍 &amp;&amp; 性別 == 女性;" SyncSids="SID_Girl_IconBmap;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_AllyOrYellowEnemyTeam_If_Boy_SyncTo_Boy_IconBmap" Cycle="1" SyncConditions="軍 == ３軍 &amp;&amp; 性別 == 男性;" SyncSids="SID_Boy_IconBmap;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_AllyOrYellowEnemyTeam_If_Girl_SyncTo_Girl_IconBmap" Cycle="1" SyncConditions="軍 == ３軍 &amp;&amp; 性別 == 女性;" SyncSids="SID_Girl_IconBmap;" Flag="1" InheritanceCost="1" />
```

###### Timing 21 Data Block

`SID_Plus5Speed_ThenGive_Minus5Speed_For1Turn_AfterBattle` is the `SID` that gives the skill that lasts more than the battle, not `SID_BattleCommand_Plus5Speed_ThenGive_Minus5Speed_For1Turn_AfterBattle`.

```xml
<Param Sid="SID_BattleCommand_Plus5Speed_ThenGive_Minus5Speed_For1Turn_AfterBattle" Timing="21" GiveTarget="1" GiveSids="SID_Plus5Speed_ThenGive_Minus5Speed_For1Turn_AfterBattle;"  />
<Param Sid="SID_Plus5Speed_ThenGive_Minus5Speed_For1Turn_AfterBattle" Timing="2" ActNames="攻撃速度;" ActOperations="+;" ActValues="5;" GiveTarget="1" GiveSids="SID_Minus5Speed_For1Turn;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Minus5Speed_For1Turn" Cycle="2" Flag="1" BadState="512" EnhanceValue.Quick="-5" InheritanceCost="1" />
```

###### Timing 24 Data Block 1

When command is used, minus 5 [restorable](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#badignore--badstate) speed to foes within two spaces.

```xml
<Param Sid="SID_Timing24Command_Give_Foes_Skill" Name="MSID_Name" Help="MSID_H_Name" CommandName="MSID_Name" CommandHelp="MSID_H_Name_CMD" Timing="24" Target="2" Condition="周囲の敵数(2) &gt; 0" GiveSids="SID_Trigger_Give_Foes_Skill_AfterAction_OfficallyEnds;" RemoveSids="SID_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds;" SyncSids="SID_Give_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds;SID_Give_Foes_Skill_AfterAction_OfficallyEnds;" RangeO="2" Effect="汎用ステータス下降" />
<Param Sid="SID_Give_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds" Timing="26" Target="2" GiveSids="SID_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds;" RangeI="1" RangeO="2" Flag="1" InheritanceCost="1" />
<Param Sid="SID_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds" Cycle="4" Life="2" RangeI="1" RangeO="2" Flag="1" InheritanceCost="1" />						
<Param Sid="SID_Trigger_Give_Foes_Skill_AfterAction_OfficallyEnds" Cycle="4" Life="2" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Give_Foes_Skill_AfterAction_OfficallyEnds" Timing="26" Target="1" Condition="スキル所持(&quot;Trigger_Give_Foes_Skill_AfterAction_OfficallyEnds&quot;) &amp;&amp; スキル所持(&quot;DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds&quot;) == 0" GiveSids="SID_Minus5Speed_For1Turn;" RangeI="1" RangeO="2" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Minus5Speed_For1Turn" Cycle="2" Flag="1" BadState="512" EnhanceValue.Quick="-5" InheritanceCost="1" />
```

###### Timing 24 Data Block 2

When command is used, minus [restorable](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#badignore--badstate)/plus 5 speed to foes/allies within two spaces.

```xml
<Param Sid="SID_Timing24Command_Give_FoesAndAllies_Skill" Name="MSID_Name" Help="MSID_H_Name" CommandName="MSID_Name" CommandHelp="MSID_H_Name_CMD" Timing="24" Target="2" Condition="周囲のユニット数(2) &gt; 0" GiveSids="SID_Trigger_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds;" RemoveSids="SID_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds;" SyncSids="SID_Give_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds;SID_Give_Foes_Skill_AfterAction_OfficallyEnds;SID_Give_Allies_Skill_AfterAction_OfficallyEnds;" RangeO="2" Effect="汎用ステータス上昇" />
<Param Sid="SID_Give_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds" Timing="26" Target="2" GiveSids="SID_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds;" RangeI="1" RangeO="2" Flag="1" InheritanceCost="1" />
<Param Sid="SID_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds" Cycle="4" Life="2" RangeI="1" RangeO="2" Flag="1" InheritanceCost="1" />						
<Param Sid="SID_Trigger_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds" Cycle="4" Life="2" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Give_Foes_Skill_AfterAction_OfficallyEnds" Timing="26" Target="1" Condition="スキル所持(&quot;Trigger_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds&quot;) &amp;&amp; スキル所持(&quot;DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds&quot;) == 0" GiveSids="SID_Minus5Speed_For1Turn;" RangeI="1" RangeO="2" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Minus5Speed_For1Turn" Cycle="2" Flag="1" BadState="512" EnhanceValue.Quick="-5" InheritanceCost="1" />
<Param Sid="SID_Give_Allies_Skill_AfterAction_OfficallyEnds" Timing="26" Target="2" Condition="スキル所持(&quot;Trigger_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds&quot;) &amp;&amp; スキル所持(&quot;DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds&quot;) == 0" GiveSids="SID_Plus5Speed_For1Turn;" RangeI="1" RangeO="2" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Plus5Speed_For1Turn" Cycle="2" Flag="1" BadState="65536" EnhanceValue.Quick="5" InheritanceCost="1" />
```

</details>

### Target
<details>

Who the skill will affect. Relative to the skill owner.

| Value | Term | Description |
|-------|------|-------------|
| 0 | Target | Sometimes means self & sometimes means all. If [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) is 0 & skill has [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#timing) that happens [before or during battle,](https://github.com/DivineDragonFanClub/Lythos/wiki/The-Art-of-Battle-%E2%80%90-Skills-and-Combat) gives skills to others. |
| 1 | Enemy | Target those on opposing teams. |
| 2 | Friend | Targets allies only on unit's own team. If `RangeI="0"`, also affects self. |
| 3 | Destroy | Targets destructible terrain. See Ike’s Demolish. |
| 4 | Pierce | Targets a line of enemies. See Sigurd’s Override. |
| 5 | Range | Targets enemies at range. See Corrin’s Torrential Roar, Soren’s Cataclysm. |
| 6 | Around | Targets the space around the skill user. See Camilla’s Dark Inferno. |
| 7 | Overlap | Targets the space the skill user is currently on. See Corrin’s Dragon Vein for most movement types. |

</details>

### Frequency
<details>

Used exclusively on Camilla’s Dragon class type bonus Soar. Don't know what it does.
```csharp
	public enum Frequencies
	{
		Every = 1,
		First = 2,
		Last = 4,
		Mask = 7
	}
```
</details>

### Stand
<details>

Skill may require a certain side to initiate action to activate.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who initiates action. |
| 1 | Offense | Skill activates when unit initiates action. |
| 2 | Defense | Skill activates when foe initiates action. |

</details>

### Action
<details>

Skill's activation may be dependent on who is attacking & (using staff & dancing?)

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who is attacking (& using staff/dancing?) |
| 1 | Offense | Skill activates during unit's attack (& staff use/dance?) |
| 2 | Defense | Skill activates during foe's attack (& staff use/dance?) |

</details>

### Operation
<details>If editing Skill.xml, ignore Value.

| Value | Term | Skill.xml Symbol |
|-------|------|------------------|
| 1 | Equal | = |
| 2 | Add | + |
| 3 | Sub | - |
| 4 | Mul | * |
| 5 | Div | / |
</details>

### AroundCenter
<details>

[s8] Defines the center of the skill’s area of effect (AOE), of where `AroundName`, `AroundOperation` and `AroundValue` will occur.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | There is no AOE center. (Set for non-aoe skills) |
| 1 | Self | AOE centered around the unit. |
| 2 | Target | AOE centered around the enemy. |
| 3 | Link | AOE centered around linked unit. See Attuned. |
</details>

### AroundTarget
<details>[s8] Defines the target of skill’s area of effect (AOE)

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | AOE affects no one. (Set for non-aoe skills). |
| 1 | Friend | AOE only affects allied units. If unit is on Player/Ally Team, AOE can affect those on both teams. |
| 2 | Enemy | AOE only affects enemy units. |
| 3 | Both | AOE affects all units within range. |
</details>

### GiveTarget
<details>

The target of [`Condition` &/or `GiveCondition`], `GiveSids` & `RemoveSids`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Usually follows whatever the [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) of the skill is, if [`Target="1"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target), then the skill[s] within `GiveSids` are given/removed to/from those on opposing teams, etcIf [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) is 0 & skill has [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#timing) that happens [before or during battle,](https://github.com/DivineDragonFanClub/Lythos/wiki/The-Art-of-Battle-%E2%80%90-Skills-and-Combat) gives skills to others. ||
| 1 | Self | Skill is given/removed to/from the current unit. |
| 2 | Chain | Skill is given/removed to/from units participating in user’s combat via chain attack. Used exclusively in ‘All for One [Dragon]’. Only works if `SID` has their [`Timing="5"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) |
| 3 | Around | **Needs testing.** Gives/removes skill to/from target (can be self), and those around target. Used in ‘Dreadful Aura’, ‘Attuned’ and ‘Racket of Solm’. |
| 4 | Dance | **Needs testing.** Gives/removes skill to/from target if target is the recipient of a dance. Used exclusively in ‘Special Dance’. |
</details>

### Class Skill Attributes
<details>Skills defined under these attributes will overwrite the parent skill, dependent on the unit type (battle style). This generally applies to Engage skills and Engage attacks, though Dragon Veins are an example outside this general situation (though they are both Sync skills).

The following attributes overwrite the parent skill with their specific variant: 

| Attribute Name | Class Type |
|----------------|------------|
| CooperationSkill | Back-up |
| HorseSkill | Cavalry |
| CovertSkill | Covert |
| HeavySkill | Armored |
| FlySkill | Flying |
| MagicSkill | Mystical |
| PranaSkill | Qi-Adept |
| DragonSkill | Dragon |

If you want the "Type Bonus!" text to display with inherited skills, use the appropriate `SyncConditions` to sync to the class type bonus skills that have higher `Priority`. Then, have a dummy skill (which doesn't need to be connected to the base skill) that has the class type bonus skills in the correct `ClassTypeSkill` identifier. See data block below if confused. Found by `Alphys`.

Made by `Alphys`.

```xml
<Param Sid="SID_重唱" Name="MSID_Echo" Help="MSID_H_Echo" CommandName="MSID_Echo" CommandHelp="MSID_H_Echo_CMD" Priority="1" Timing="21" GiveTarget="1" GiveSids="SID_重唱_発動演出;SID_魔法ダメージ５０％;" SyncConditions="戦闘スタイル == 魔法スタイル;戦闘スタイル == 竜族スタイル;" SyncSids="SID_重唱_魔法;SID_重唱_竜族;" Flag="33554432" WeaponProhibit="959" Effect="エンゲージスキル" InheritanceCost="1000" InheritanceSort="100" />
<Param Sid="SID_重唱_魔法" Name="MSID_Echo" Help="MSID_H_Echo_Magic" CommandName="MSID_Echo" CommandHelp="MSID_H_Echo_Magic_CMD" IconLabel="重唱" Priority="2" Timing="21" GiveTarget="1" GiveSids="SID_重唱_発動演出;SID_魔法ダメージ６０％;" Flag="33554432" WeaponProhibit="959" Effect="エンゲージスキル" InheritanceCost="1" />
<Param Sid="SID_重唱_竜族" Name="MSID_Echo" Help="MSID_H_Echo_Dragon" CommandName="MSID_Echo" CommandHelp="MSID_H_Echo_Dragon_CMD" IconLabel="重唱" Priority="3" Timing="21" GiveTarget="1" GiveSids="SID_重唱_発動演出;SID_魔法ダメージ６０％;" Flag="33554432" WeaponProhibit="959" Effect="エンゲージスキル" InheritanceCost="1" />
<Param Sid="SID_重唱_Dummy" MagicSkill="SID_重唱_魔法" DragonSkill="SID_重唱_竜族" Flag="1" InheritanceCost="1" />
```

</details>

### ZocType
<details>

The enum that determines what happens in `ZocRange`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Does nothing. |
| 1 | CostMin | Movement cost through the zone of control is reduced to 1. (See Clear the Way).  |
| 2 | CostMax | Unsure if this sets the zone of control to have movement costs be an absurdly high value of say 100, or something else. |
| 3 | NotMove | Prevents enemies moving to the spaces of the zone of control. See Piercing Gaze. |
</details>

### Work
<details>

This value determines what will be done by `WorkOperation` and `WorkValue`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Does nothing. |
| 1 | ItemHealScale | Modifies healing done by selecting the [Use command on items with UseTypes 1-3 & 30.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) Used exclusively in Celine’s ‘Gentle Flower’. |
| 2 | JobGrowChange | Modifies growth rates given by the unit's class. Used exclusively in Jean’s ‘Expertise’.<br><br>If this or the below `Work` is active, you should check the BasisSkill [Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) otherwise if unit has another SID with `EnhanceLevel` above 1 & with BasisSkill [Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) set, it'll show some [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) as blue numbers with blue arrows beside them in Unit Details, if unit has high enough growth rates in those [`EnhanceValue.`Stats.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) See picture below. |
| 3 | TotalGrowChange | Modifies either personal growth rates or combined personal+class growth rates (super likely to be the latter but requires research for confirmation). Used exclusively in Tiki’s ‘Starsphere’. |

<img src="https://github.com/user-attachments/assets/8000ad2e-9ffa-4257-bbd6-137ceb28c079" /></details>

### Power
<details>

Said to increase damage for engage attacks but changing the `Power` value doesn't change the damage? Also set for skills that don't affect damage, which don't seem to affect those types of skills anyway. Maybe the game devs had previous plans for these skills, scrapped them, then forgot to make the `Power="0"` again?

The skills below have `Power` that isn't 0.

| Value | Skills Used |
|-------|-------------|
| 1 | Silence effect, Freeze effect, Healing Light, No Distractions, Careful Aim, Swap, Pivot, Chaos Style, Run Through, Smash, Reposition. |
| 2 | Canter, Hold Out, Instruct. |
| 3 | `SID_弱体化`, a skill that contains the Weakness [`BadState`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadState), Canter+, Hold Out+. |
| 4 | Hold Out++. |
| 5 | Poison effect, Great Sacrifice, Hold Out+++. |
| 6 | Override, Quadruple Hit, Twin Strike. |
| 7 | Warp Ragnarok, Blazing Lion, Astra Storm, Torrential Roar. |
</details>

### RangeTarget
<details>

The weapon `Kind` that will be targeted by `RangeAdd` and `RangeExtend`.

| Number | Weapon |
|--------|--------|
| 1 | Sword |
| 2 | Lance |
| 3 | Axe |
| 4 | Bow |
| 5 | Dagger |
| 6 | Magic (Tomes) |
| 7 | Rod (Staves) |
| 8 | Fist (Arts) |
| 9 | Special (Cannonballs, Dragonstones, Tiki's weapons, enemy Dragon Breaths) |
</details>

## Flag
<details>

A value used to determine various effects, uses and properties of skills. Typos in flag names such as `OnlyRecvoerRod` are intentional and are representative of what is obtained from the game itself. Flags can be combined.

| Value | Term | Description |
|-------|------|-------------|
| 1 | Invisible | When this flag is set, the skill will not show its icon, name or display visually upon activation. Normally skills display at the moment of activation (a pop-up alongside an action), or a persistent visual indicator (such as the Normal mode specific Hit/Avo -X skills).<br><br>Many skills with multiple components use this flag so popups do not appear after each sub-skill’s condition is satisfied.<br><br>Sometimes this doesn't stop the skill from showing it's icon, in order to stop that fully, check the [`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Effect) section. |
| 2 | EngageAttack | **Needs research.** This flag is set for all Engage Attacks, as well as the generic エンゲージ技_汎用設定 parameter skill for Engage Attacks. …and also each Book’s effects for Book of Worlds I - V, which needs more research.<br><br>Beyond telling the game that the skill is an engage attack, it is unknown what effect this flag has. |
| 4 | EngageCharge | **Needs testing.** Appears to be used in skills that require an additional turn to activate another skill. Likely functions by having the Act part of the skill be delayed until the next (player) phase - though parameter bonuses are active from the time the skill is activated.<br><br>Used in Ike’s Great Aether, and parent Book of Worlds skill (異界の力). |
| 8 | EngageLink | **Needs research.** This flag is set for the Fire Emblem’s Bond Blast.<br><br>Given that it’s not present for any of the DLC Linked Engage Attacks, it’s probably something specific to Engage+. |
| 16 | EngageWait | This flag is set for Hector’s Storm’s Eye.<br><br>Like EngageCharge, needs more research, but it’s probably just an Engage Attack that has no offensive phase. |
| 32 | EngageSummon | This flag is set for Veronica’s Summon Hero… and I don’t think there’s much else to say here. |
| 64 | IgnoreEngageAttacking | This flag is set to disable the skill from taking effect if an Engage Attack is currently in effect. Often used for skills that modify hit / crit / avoid values. |
| 128 | IgnoreNoEngageAttacking | This flag is set for the hidden 敵エンゲージ技ダメージ軽減 Reduce Enemy Engage Attack Damage skill (it’s a 20% damage reduction) that each Emblem grants during the Engaged state.<br><br>As its name suggests, it shouldn’t activate when an Engage Attack is not in effect. |
| 256 | EnableChaining | This flag is set on skills that remain active for any Chain Attacks being performed. This is generally found on defensive skills such as Roy’s Hold Out, but there are a few cases where it is found on an offensive skill:<br><br>Byleth’s Mentorship, Edelgard’s Lineage, the Hero’s Brave Assist, Chrom’s Other Half, and the チェインアタック命中率 Chain Attack Hit Up/Down effects of Chrom’s Charm (90%), Lucina’s Dragon type All For One (100%), Sombron’s Bond Breaker (30%), and Fell Nil’s Bond Breaker+ (10%). |
| 512 | EnableDestory | This flag is set for skills that can immediately destroy any destructible terrain.<br><br>Basically only for Ike’s Demolish, and a few skills used by the Mage Cannoneer’s basic weapon parameters. |
| 1024 | EnableCannon | This flag is set for skills relating to the map weapons - Ballistae, Magic Artillery, and Flame Cannons - as well as any skills that are to remain active while such map weapons are used. |
| 2048 | EnableRod | This flag is set for skills that are specifically active when a staff is used. <br><br>Infamous examples are Byleth’s Divine Pulse, Hortensia’s Big Personality, and the Sleipnir Rider’s World Tree. Interestingly, though Tiki’s Diving Blessing is connected to a Staff type item, only the Dragon type of this Engage Attack has this flag set (and it’s not like healing is a prerequisite, since Staff Mastery’s 妨害杖命中＋ Offensive Staff Hit+ effects still use this flag). |
| 4096 | IgnoreAlone | The function of this flag requires more research, but is set on the following skill types:<br><br> the 相手の地形回避有利時０ Mystical type’s null terrain Avo bonus while using tomes, X-breaker skills, Triangle Adept, Armored and Warding Blow, Stalwart (reduce effective damage), Healing Light, Leif’s Arms Shield, お金入手_500G Gain 500G effect from Anna’s Make A Killing, Diamant’s Fair Fight, Ivy’s Single-Minded, Rosado’s Stunning Smile, Goldmary’s Disarming Sigh, Fogado’s Charmer, Lindon’s Weapon Insight, the Sniper’s No Distractions, Xander Bond Ring’s Chivalry, Ryoma Bond Ring’s Bushido, and Veronica’s Level Boost.<br><br>**Guessing this disables the skill if the only unit in combat is the skill holder? For example a unit with Self-Healing using Mend on themselves. ~Erin Rose** |
| 8192 | IgnoreMultiAttacking | **Guessing this ignores attacks that hit multiple enemies, testing would be great. ~Erin Rose** |
| 16384 | IgnoreTraining | Disables the skill during Arena battles in the Somniel. It is set on a variety of different skill types:<br><br>Staff Mastery (and affecting both the healing and offensive staff type’s sub-effects), Roy’s Hold Out, Corrin’s Draconic Hex, many personal skills (it doesn’t affect Etie’s, DIamant’s, Zelkov’s, Kagetsu’s, Rosado’s, Goldmary’s, Panette’s Lindon’s, or Saphir’s), the Halberdier’s Pincer Attack, the Royal Knight’s Reforge, the Berserker’s Smash+, the General’s Swap, the Great Knight’s Allied Defense, the Paladin’s Pivot, the Wolf Knight’s Hobble, the Griffin Knight’s Clear The Way, the Wyvern Knight’s Air Raid, the Thief’s Pass, the Sage’s Spell Harmony, the Martial Master’s Diffuse Healer, the High Priest’s Self-Healing, the Divine Dragon’s Divine Spirit, the Fell Child’s Fell Spirit (and the enemy specific Dark Spirit for that class and Fell Monarch / Great Fell Dragon), the Sleipnir Rider’s World Tree, the Dancer’s Special Dance, Seliph Bond Ring’s Battlewise, Deirdre Bond Ring’s Renewal, Lissa Bond Ring’s Healtouch, Eliwood Bond Ring’s Draw Back, Mia Bond Ring’s Shove, Edelgard Bond Ring’s Flickering Flower, Dimitri Bond Ring’s Paraselene, Claude Bond Ring’s Wind God, Alfonse Bond Ring’s Spur Attack, the effects from Fensalir and Noatun, Tiki’s Lifesphere, Hector’s Piercing Glare and Adaptability, Camilla’s Decisive Strike, Tiki’s Breath effects, and the pseudo-Hold Out effect form the Enchanter’s Item Surge on Meals. |
| 32768 | IgnoreTraial | Disables the skill during “Trial” maps such as the Tempest Trials.<br><br>It is set on お金入手_500G / _1000G Gain 500G / 1000G effects from Anna’s Make A Killing (the flag is also present on Anna’s personal itself) and Leif’s Covert Quadruple Hit respectively, and Byleth’s Lost and Found. |
| 65536 | IgnoreSimulation | This flag appears to be set on skills that force 0% or 100% Hit or Crit, but not related to Engage Attacks.<br><br>Most of these skills are hidden (or a given skill from items such as the Rafail Gem), though it also is set on Finn Bond Ring’s Miracle.<br><br>These skills do not display their effect on the battle forecast. |
| 131072 | ExclusiveDance | This flag is set on the Dancer’s Special Dance. Setting this flag on a skill makes that skill only activate during dances done by [`SID_踊り`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) |
| 262144 | RevengeAutoEquip | This flag is set on Leif’s Adaptable. Allows automatic weapon swap while defending. Determines the best weapon using the following criteria:<br><br>1. Allows the user to counterattack<br><br>2. Has weapon triangle advantage, or at least does not have disadvantage.<br><br>3. Deals bonus damage.<br><br>4. Has the highest combined might, hit, crit, avoid, and dodge<br><br>5. Has the highest position in the user's inventory.<br><br>[Source.](https://fireemblemwiki.org/wiki/Adaptable)|
| 524288 | SwapOrder | This flag is set on Leif’s Vantage, Lyn’s Alacrity, and Hector’s Storm’s Eye+ (the Vantage effect specifically).<br><br>Needs a bit more research to confirm, but it appears to reverse the intended order of upcoming attack progression (Vantage activates at battle start, while Alacrity activates at the end of the attacking unit’s first attack). |
| 1048576 | InterruptOrder | This flag is set on Marth’s Break Defenses.<br><br>The exact function needs more research; in lieu of the skill itself adding an extra combat round, is it forcing an additional combat round of the attacking unit’s before combat progression continues as expected? |
| 2097152 | ContinueBattle | This flag is currently unused, and needs more research regardless. **Forces the current combat to occur again, respecting the Condition field of the skill the flag is on. Unit and foe attack again using current stats, and prevents either from dying during the “first” combat, allowing them to attack during the Continued combat even after taking a fatal blow. Skills that reference a certain attack number will not trigger again in this combat, since the attack counts are also continued from the first combat. Only one skill can Continue a battle each combat, and the rest will simply not trigger, even if they would also do something else alongside Continuing the battle. Confirmation on all of this would be nice, as these are just my findings. ~Erin Rose** |
| 4194304 | ForceLateOrder | This flag is set on the スマッシュ Smash property skill (that great weapons have) and Tiki Breath skills; these all have the 追撃不可 Cannot Followup property skill. As per description, this forces the unit with this skill to always attack last in combat if the user initiates combat.<br><br>For some reason, having this flag enabled in the Smash property skill causes the game to always follow the rules of the スマッシュ skill if the Smash effect is used elsewhere. You can remove this restriction by editing `SID_スマッシュ`, remove the flag and insert a skill with this flag using [`GiveTarget="1"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) & `GiveSids`. [Example.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#ForceLateOrder-Flag-Data-Block)<br><br>Credits to Deklou for finding this, they applied it [here.](https://gamebanana.com/mods/488454) |
| 8388608 | EachSupport | This flag is set on Vander’s Alabaster Duty, Clanne’s Verdant Faith & Framme’s Crimson Cheer.<br><br>It appears to function as follows: if the unit with the flag-active skill gives another unit another skill via GiveSids, the unit giving the skill will also receive it. If one unit gives another unit a skill through GiveSids, gives skill to both units (Vander/Clanne/Framme personals)<br><br>Doesn't share [`EfficacyIgnore`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Efficacy) |
| 16777216 | Reactable | This flag is set on Edelgard’s Raging Storm (the trigger effect) and Houses Unite+ (the move again effect). Think of it as a Galeforce enabling flag.<br><br>When this flag activates/is active, it prevents [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) 25-26 skills from triggering, it may be more accurate to say your action is prolonged rather than being granted another action.<br><br>If a unit has a [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) 21 or 24 skill that gives a Reactable skill & a [`Timing="26"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) skill with that gives different skills active at the same time, the [`Timing="26"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) skill won't give skills.<br><br>If unit still has this `Flag` & unit Chain or Dual Guards, even if unit's Onmap model still has color, unit can't be selected to act again. |
| 33554432 | Remagicable | This flag is set on Celica’s Echo. Allows a second combat action but second action forces unit to use tomes.<br><br>After first Echo attack, all other commands except Wait won't show in command window until second Echo attack or Wait. |
| 67108864 | BeforeMove | This flag is set on Roy’s Advance. This appears to allow movement prior to combat (as opposed to say the Swordmaster’s Run Through or Dimitri Bond Ring’s Paraselene). |
| 134217728 | AllowChainAttack | This flag is set on the チェインアタック許可 Can Chain Attack property skill. Pretty straightforward. |
| 268435456 | AllowChainGuard | This flag is set on the チェインガード許可 Can Chain Guard property skill. No prizes for guessing what this does.<br><br>When Chain Guard triggers, the Calculator.xml `Param` `チェインガードダメージ` executes its `Function`.  |
| 536870912 | AllowEngageGuard | This flag is set on Lucina’s Bonded Shield. As you’d expect, allows a unit to take a hit similar to Chain Guard, but with the Bonded Shield perk of taking no damage.<br><br>Can activate an unlimited number of times per turn. <br><br>Only active when the enemy initiates combat.<br><br>If unit that has the Bonded Shield skill has the skill active but is broken, skill can't activate.<br><br>If you edit the game so that you're able to be broken on player phase. Unit will not be able to access the Bonded Shield Command. Requires unit to be engaged, but [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) removes this restriction.<br><br>When Dual Guard triggers, the Calculator.xml `Param` `エンゲージガードダメージ` executes its `Function`.  |
| 1073741824 | ForceChainAttack | This flag is set on the 強制チェインアタック１マス / ２マス / ３マス Force Chain Attack Within 1 / 2 / 3 Spaces skills, that are associated with Chrom’s Giga Levin Sword+ (the Chain Attack effect), and Lucina’s All For One (with the 3 range being specific to Dragon type).<br><br>This as expected forces all (allied) units within the defined radius to participate in a Chain Attack. |
| 2147483648 | JoinChainAttack | This flag is set on Lucina’s Dual Assist, the Divine Paralogue specific version of Robin’s Other Half, and what appears to be a pack attack skill for Phantom Wolves.<br><br>This allows the unit with this flag-active skill to participate in a chain attack outside of their standard attack range (needs further testing when the Phantom Wolves arrive). Interestingly this doesn’t seem to be active on any skill or item relating to Lyn’s Doubles.<br><br>Having a dummy SID with higher [`Priority`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#fields) can disable JoinChainAttack Flag icon pop up but won't disable Flag chain attack. [攻撃回数 = 0](https://github.com/DivineDragonFanClub/Lythos/wiki/Conditionals-and-Skill-Commands#skill-commands) with EnableChaining Flag is needed to disable the actual chain attack from JoinChainAttack Flag, as seen in [example.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#JoinChainAttack-Flag-Data-Block) |
| 4294967296 | RangeReliance | This flag is set on Corrin’s Quality Time. Unit gains supports points with allies that are within range set by `RangeI` & `RangeO`. |
| 8589934592 | PickupReliance | This flag is set on Byleth’s Lost and Found. Basically contains the functioning of the skill. If Lost & Found is edited to activate all the time, who the skill holder gains support points with seems to be RNG that is generated at the start of the chapter/skirmish. Resetting the chapter resets this specific set of RNG? |
| 17179869184 | MoveCostFree | This flag is set on Sigurd’s Covert type Gallop. It ignores all standard terrain movement costs (though will need a bit more research to double check if it affects otherwise impassable terrain). |
| 34359738368 | MoveEnemyPass | This flag is set on the Thief’s Pass, and like its namesake allows a unit to pass through enemies. |
| 68719476736 | ResetDisorder | This flag is set on Tiki’s Lifesphere and Qi Adept type Divine Blessing, as a means to reset negative status effects. Bizarrely it’s not used in Micaiah’s Qi Adept type Great Sacrifice… |
| 137438953472 | ItemHealAround | This flag is set on Citrinne’s Generosity. Needs more research, but appears to give the effect of a healing item to surrounding units (as defined by the `RangeI` & `RangeO` parameters).|
| 274877906944 | ItemHealGive | This flag is set on Etie’s Energized. Needs more research, but appears to to trigger the skill’s effect (though Energized uses a `GiveSids` parameter specifically) after using a healing item.<br><br>If this skill is the start of a "skill bloodline" and a skill with the Reactable flag enabled is in `GiveSids`, it won't work unless you're beside Alear. When you're beside Alear & it activates, it can constantly give you an extra action until your HP becomes full & items that heal HP can no longer be used.<br><br>You can get it to function like expected, [with something like this.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#ItemHealGive-Flag-Data-Block)<br><br>Doesn't follow other skill with `Priority`. If for example, skill with this `Flag` give the same speed buffs as Speedtaker, & unit already has Speedtaker buff, it will not grant the next speed buff down when `Flag` activates. |
| 549755813888 | SelfHealRod | This flag is set on the High Priest’s Self-Healing, enables staff users to target themselves with healing staves. AI still can't target themselves with staves even with this `Flag`? |
| 1099511627776 | OnlyRecvoerRod | This flag is set on Hortensia’s Big Personality. While the description says it only affects healing staves, it affects all staves except Rescue. Grants +1 vision bonus when Illume is used. [Source of Illume info.](https://fireemblemwiki.org/wiki/Big_Personality) |
| 2199023255552 | DecayEnhance | This flag is set on skill effects that have a decaying stat boost or penalty that is reduced by 1 each turn if [`Cycle`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Cycle) is 2 or 3, if it's not, then it will reduce by 1 on it's last [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life) if [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life) is more than 1, which is fully gone when [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life) is 0.<br><br>Flag is used in the effect of Pure Water, Seal X skills, & Draconic Hex. |
| 4398046511104 | SubEngageCountLimit | This flag is set on the Divine Dragon’s Divine Spirit, and appears to have the same effect as the Deep Synergy bonus from Bond 20 with Emblems - that is, reducing the maximum engage meter count by 1. |
| 8796093022208 | ReverseCount | This flag is set on Timerra’s Racket of Solm. Its actual function is unknown and needs more research. |
| 17592186044416 | ReCooking | This flag is set on Bunet’s Seconds?. Needs more research, but appears to trigger specifically after eating a Meal. |
| 35184372088832 | BasisSkill | Skill’s modifiers to HP, Str, Mag, Dex, Spd, Def, Res, Lck, Bld, Mov, Hit, Crit, Avoid, Dodge do not apply a blue/red color on the stat and do not display as an effect granted by a Skill. (Used on the -10 Hit/Avoid and -20 Hit/Avoid Skills granted to enemies on Normal Mode)<br><br>BasisSkill Flag only works with skills gained during chapters/skirmishes or if it's set in a [Person.xml's _`Sids`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) or [Job.xml `Skills`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#skills) Will not work if only EnhanceLevel is affected. |
| 70368744177664 | Unstoppable | Used for many skills but unknown what it actually does; the status effect skills (three poisons, silence, freeze, 'weaken', broken, 'enhanced'), null damage, Sombron's barrier effect to reduce damage, Perceptive, Covert Divine Speed poison effect, & the Decoy flag. |
| 140737488355328 | HideChangeGod | Used on Eirika and Ephraim’s Night and Day. The reason why this Flag was made is because when you select Night and Day, it will always prioritize showing at most two sets of two skills of whatever is in [God.xml Synchro Skills](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#level-data) that has [Icon Labels](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#iconlabel) written first left/up to right/down, even if the doesn't have any swap partners. [Picture.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#hidechangegod-flag-picture) |
| 281474976710656 | OverExpChange | Used on Veronica’s SP conversion. Possibly contains the entire function of the skill? |
| 562949953421312 | MoveFly | Used on Camilla’s Soar. Self Explanatory. |
| 1125899906842624 | ViewRestriction | Possibly locks out a zoom in view or something...? Associated with Great Aether, Storm's Eye, and the Book effects of Book of Worlds (but not the base skill) |
| 9007199254740992 | HasIconBmap |  |
| 18014398509481984 | HasContract |  |
| 36028797018963968 | HauntChainAttack | If combined with at least 1 flag related to Chain Attacks, unit receives Great Aether `IconBmap`. Unit cannot be selected to act or move on their own, unit cannot fight. |
| 72057594037927936 | HasRootCommand |  |
| 144115188075855872 | HasZOC |  |
| 288230376151711744 | HasWork |  |
| 576460752303423488 | HasVision |  |
| 1152921504606846976 | NotCondition |  |
| 2305843009213693952 | HasCondition |  |
| 4611686018427387904 | HasEnhance |  |
| -9223372036854775808 | HasRangeTarget |  |
| 127168 | IgnoreMask | Combines IgnoreSimulation, IgnoreTraial, IgnoreTraining, IgnoreMultiAttacking, IgnoreAlone, IgnoreNoEngageAttacking, & IgnoreEngageAttacking? Doesn't do anything when `Flag` is set on its own ingame, must have another flag to set in order to work, like HauntChainAttack? |

###### ForceLateOrder Flag Data Block
Originally made by `Deklou`, then edited.

```xml
<Param Sid="SID_スマッシュ" Timing="3" Stand="1" ActNames="吹き飛ばし率;吹き飛ばし距離;" ActOperations="=;+;" ActValues="100;1;" GiveTarget="1" GiveSids="SID_最後の攻撃;" SyncSids="SID_追撃不可;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_最後の攻撃" Timing="3" Stand="1" Flag="4194369" InheritanceCost="1" />
```

###### JoinChainAttack Flag Data Block

From [Bonded Legacy.](https://gamebanana.com/mods/640281)

```ini
[MSID_BondRing_Lucina_Morgan]
Dual Striker

[MSID_H_BondRing_Lucina_Morgan]
Allies within 3 spaces of unit
may participate in chain attacks
when an ally initiates combat
within that radius. Chance
increases with support levels.
(Max support bonus = 60%).
Trigger %= Dex/2.
```

Data block slightly edited.

```xml
<Param Sid="SID_BondRing_Lucina_Morgan" Name="MSID_BondRing_Lucina_Morgan" Help="MSID_H_BondRing_Lucina_Morgan" Timing="20" Target="2" GiveSids="SID_CanUnitHave_DualSupport_Effect;SID_DualSupport_Effect;" SyncSids="SID_GiveAllFoesWithin4To9Tiles_GiveFoeStartOfBattle_GiveChainAttackAllies_Disable_DualSupport_Effect;" RangeI="1" RangeO="3" Flag="16448" InheritanceCost="1000" InheritanceSort="3914" />
<Param Sid="SID_CanUnitHave_DualSupport_Effect" Flag="1" InheritanceCost="1" />
<Param Sid="SID_DualSupport_Effect" Name="MSID_BondRing_Lucina_Morgan" IconLabel="BondRing_Lucina_Morgan" Priority="1" Condition="スキル確率( ( 技 / 4 ) + min(隣接支援合計値 * 5, 60) + 10 )" Flag="2147483648" Effect="シンクロスキル" InheritanceCost="1" />
<Param Sid="SID_Disable_DualSupport_Effect" Priority="2" Timing="7" ActNames="攻撃回数;" ActOperations="=;" ActValues="cond(スキル所持(&quot;チェインアタック許可&quot;) == 0 &amp;&amp; スキル所持(&quot;CanUnitHave_DualSupport_Effect&quot;) &amp;&amp; スキル所持(&quot;デュアルアシスト&quot;) == 0 &amp;&amp; 個人判定(&quot;残像&quot;) == 0, 0, 攻撃回数);" Flag="256" InheritanceCost="1" />
<Param Sid="SID_GiveAllFoesWithin4To9Tiles_GiveFoeStartOfBattle_GiveChainAttackAllies_Disable_DualSupport_Effect" Timing="20" Target="1" GiveSids="SID_GiveFoeStartOfBattle_GiveChainAttackAllies_Disable_DualSupport_Effect;" RangeI="4" RangeO="99" Flag="16449" InheritanceCost="1" />
<Param Sid="SID_GiveFoeStartOfBattle_GiveChainAttackAllies_Disable_DualSupport_Effect" Timing="2" GiveSids="SID_GiveChainAttackAllies_Disable_DualSupport_Effect;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_GiveChainAttackAllies_Disable_DualSupport_Effect" Timing="5" GiveTarget="2" GiveSids="SID_Disable_DualSupport_Effect;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
```

###### ItemHealGive Flag Data Block
Originally made by `Erin Rose`, then edited.
When unit recovers HP using an item, grants another action only once per phase. Also grants Str+2, Build+2, Crit+5 for 2 turns.

```xml
<Param Sid="SID_筋肉増強剤" Name="MSID_PrivateSkill_Atie" Help="MSID_H_PrivateSkill_Atie" IconLabel="筋肉増強剤" Timing="20" Condition="スキル所持( &quot;AtieSecondTurnBurnout&quot; ) == 0" GiveTarget="1" GiveSids="SID_AtieEatingTime;" Flag="16384" />
<Param Sid="SID_AtieEatingTime" Name="MSID_PrivateSkill_Atie" IconLabel="筋肉増強剤" GiveTarget="1" GiveSids="SID_AtieSecondTurn;SID_AtieSecondTurnBurnout;SID_筋肉増強剤_効果;" Flag="274877923329" Effect="汎用スキル" InheritanceCost="1" />
<Param Sid="SID_AtieSecondTurn" IconLabel="筋肉増強剤" Cycle="4" Flag="16777217" InheritanceCost="1" />
<Param Sid="SID_AtieSecondTurnBurnout" Cycle="3" Flag="1" InheritanceCost="1" />
<Param Sid="SID_筋肉増強剤_効果" Cycle="2" Life="2" Timing="3" ActNames="必殺値;" ActOperations="+;" ActValues="5;" Flag="1" BadState="65536" EnhanceValue.Str="2" EnhanceValue.Phys="2" InheritanceCost="1" />
```

###### HideChangeGod Flag Picture

No other edits & Bond Level is max.
| Night and Day has HideChangeGod Flag On | Night and Day has HideChangeGod Flag off |
|-|-|
| <img src="https://github.com/user-attachments/assets/76efa185-ffb9-4cdb-ae34-42a1babaa1f6" /> | <img src="https://github.com/user-attachments/assets/4b6eca01-1ce8-4c20-bb3a-d9dab8a896e0" /> |
</details>

### BadIgnore & BadState
<details>

**BadIgnore:** Grants immunity to this value of `BadState`.

**BadState:** This value sets status conditions if the skill is present on a unit. Can be combined.

Skills with most of these status' can be removed with items with [`UseType="18"` &/or `AddType="18"` or similar.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core)

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Does nothing. |
| 1 | Poison | Bottom right of unit's Onmap model gets a [skull with 1 x `IconBmap`.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210389/) Checked in `SID_毒`. |
| 2 | SeverePoison | Bottom right of unit's Onmap model gets a [skull with 2 x's `IconBmap`.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210389/) Checked in `SID_猛毒`.  |
| 4 | DeadlyPoison | Bottom right of unit's Onmap model gets a [skull with 3 x's `IconBmap`.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210389/) Checked in `SID_劇毒`.  |
| 7 | PoisonMask | The combination of all three poison flags. (1+2+4) This & the above skills with this status are removed when items with [`UseType="30"` &/or `AddType="30"` or similar are used.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) |
| 8 | Heal | **Needs testing.** Used on Unyielding skills and Renewal. Triggers auto healing/start of turn recovery. |
| 16 | Sleep | **Needs testing.** When unit is inflicted, unit will have their action removed start of turn, but can be refreshed through Dances? Also, while unit's oBody model will get its color back, unit can't fight back in opposite phase? |
| 32 | Silence | Silence effect. Stops unit from using tomes or staves. |
| 64 | Charm | **Needs testing.** Unused in version 2.0.0. Does the same thing as confusion. Differences between the two unknown. |
| 128 | Confusion | **Needs testing.** Causes units on the same team to attack other units on the same team.<br><br>If unit is confused &/or charmed and is constantly synced to a skill with Reactable [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag), unit has action cap in Enemy Phase. What is the action cap? If more than one unit is synced with Reactable [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag), a unit will act, then the other unit with act. |
| 256 | Freeze | Freeze effect. Stops unit from moving. Disable's skills with `Removable` values higher than 0, like Canter. |
| 512 | Weakness | Allows items with [Item.xml `UseType="18"` &/or `AddType="18"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) to get rid of skill. Enables a small red arrow that is placed in the bottom right of the tile the unit's map model is on. Usually used in skills with their [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) as negative integers. |
| 1024 | Stun | Break effect. Stops unit from counter attacking.<br><br>When unit has this Flag in their `BadIgnore`, unit can still be selected by foe's Fracture staff but is still immune from Break.<br><br>Weapon triangle induced breaks only last for one battle while skill induced breaks can last longer.<br><br>You're able to edit the game so that players are broken in player phase & enemies are broken in enemy phase. This will cause some issues, such as...<br><br>If the user used Call Doubles & initates attack, the doubles will deal damage, but it will only show in the battle forecast before you fight the enemy.<br><br>You're able to attack but you won't deal damage & will experience many animation issues. Such as T posing, camera zooms, model freezes, etc.<br><br>You can sync to skills that affect each [`RangeTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#RangeTarget) that have their `RangeI="255"` to disable the Attack command for all teams. When this is set enemy & ally team won't act & move.<br><br>The beginning of All for One's animation will play without the attacker having a weapon, then fade to black. These issues require you to skip the animation to proceed. Only Micaiah's, Byleth's, Tiki's Engage Attack animation will run properly. With Combat Animations on, the Engage Link between Emblem Edelgard & Byleth softlock the game. To remedy this, you can disable Engage Attacks from showing up in the Command Menu by having their skill `Condition`s check if unit isn't broken, skill is able to be selected.<br><br>You won't be able to Chain Guard, Bonded Shield, Dance or Contract.<br><br>When enemies are broken going into enemy phase with break still active, the UI will act as if break status has been removed when it has not.<br><br>If edited, can be inflicted even if unit misses.<br><br>If there's stuff missing regarding this topic, click [here](https://discord.com/channels/1081322520516493384/1261795133230153728/1372741460776194230). |
| 2048 | Interact | Is used in a skill given to all Armored Units in [Job.xml.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#core) Likely disables weapon triangle breaks but not skill breaks. Can't be used as a `BadState`? |
| 4096 | Decoy | Sets the skill target as a decoy, enemies will focus the afflicted unit during the next phase. Even in Maddening mode where enemies won't attack a unit they deal 0 damage to or have 0 hit against, they will attack! Used in Soren’s Assign Decoy. |
| 8192 | NotEnhance | Removes buffs to [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) & Enhance blue arrow from showing up. |
| 65536 | Enhance | Might be purely visual? Enables a small blue arrow that is placed in the bottom right of the tile the unit's map model is on. Usually used in skills with their [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) as positive integers. |
| 131072 | Immovable | Grants the unit immunity to skills that would otherwise move the skill holder. This includes the Smash effect. If unit is Immovable, unit can't `MoveSelf`, if Target is Immovable, unit can't `MoveTarget`. Unit cannot selected by foe's Entrap staves. Allies can't use Rescue, Warp or Rewarp unit, but unit can Rewarp themselves. Used in Anchor. |
| 262144 | NotMove | Like Freeze, but there's some differences. There's no icon, it can't be Restored, or be removed by Headlong Rush. |
| 524288 | NotWeaponWeight | Sets all weapon weight to 0. |
| 1048576 | NotChainAttacked | Can't chain attack. Is there a difference between this & giving foe a skill with `Timing="5" GiveTarget="2" RangeI="1" RangeO="99"` that gives their chain attacking allies `Timing="7" ActNames="攻撃回数;" ActOperations="=;" ActValues="0;"` with the EnableChaining [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag)? |
| -2147483648 | IgnoreDebug | Does nothing on its own? Is it like HauntChainAttack where other `Flag`s needs to be set to see effect in game? |
</details>

### WeaponProhibit
<details>Prohibits the use of certain weapon types for the skill. Commonly used to limit weapons for Engage Attacks. Values can be combined.

See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

Add the relevant weapon flags to disable; the 1 / None flag is also added in any restriction of weapon types.

There's also a way to disable specific weapons from being selectable in your command skills. Here how:

Assume your making a battle command skill, which can only be done through axes that don't have the Smash ability.

First, create these three skills. Make sure every entry here contain every XML field as normal, when you do your actual edits.

```xml
<Param Sid="SID_CanEquipSmashAxes" Priority="1" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Disable_CanEquipSmashAxes" Priority="2" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Timing21_Command_AxeOnly_GiveSelf_Disable_CanEquipSmashAxes" Timing="21" GiveTarget="1" GiveSids="SID_Disable_CanEquipSmashAxes;" Flag="1" WeaponProhibit="1015" InheritanceCost="1"
```

Second, go to [`Classes`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class) and insert `SID_CanEquipSmashAxes` into every [`Style`'s `Skills`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#core)

```xml
<Style="スタイル無し" Skills="SID_CanEquipSmashAxes;SID_..." />
<Style="連携スタイル" Skills="SID_CanEquipSmashAxes;SID_..." />
<Style="騎馬スタイル" Skills="SID_CanEquipSmashAxes;SID_..." />
<Style="隠密スタイル" Skills="SID_CanEquipSmashAxes;SID_..." />
<Style="重装スタイル" Skills="SID_CanEquipSmashAxes;SID_..." />
<Style="飛行スタイル" Skills="SID_CanEquipSmashAxes;SID_..." />
<Style="魔法スタイル" Skills="SID_CanEquipSmashAxes;SID_..." />
<Style="気功スタイル" Skills="SID_CanEquipSmashAxes;SID_..." />
<Style="竜族スタイル" Skills="SID_CanEquipSmashAxes;SID_..." />
```

Third, in [`Items`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item) for every smash axe, insert `SID_CanEquipSmashAxes` in their [`EquipCondition`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data)
</details>

### Stat Enhancements
<details>

Increases or decreases the value of stats. In the base game this increase is limited to 20 from all sources, but the value can be any integer between -40 to 40. A number like -21 can remove a +20 boost, -1 more of the same stat.

`EnhanceLevel` increases the effective level of the unit. Used in Roy's Rise Up skill. `EnhanceLevel` can't be a negative integer, despite it's `Min="-40"`.

| Attribute | StatBoost |
|-----------|-----------|
| EnhanceLevel | Level |
| EnhanceValue.Hp | HP |
| EnhanceValue.Str | Strength |
| EnhanceValue.Tech | Dexterity |
| EnhanceValue.Quick | Speed |
| EnhanceValue.Luck | Luck |
| EnhanceValue.Def | Defense |
| EnhanceValue.Magic | Magic |
| EnhanceValue.Mdef | Resistance |
| EnhanceValue.Phys | Build |
| EnhanceValue.Mov | Movement |

Doesn't need to have [`Timing="1"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)

If [`Timing="1"`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) and you want to be on conditionally, when you're condition contains a brack, like (1/3), it needs a [App/Math word](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml) before it. Otherwise, when the time crystal is used, nothing appears next & you get soft locked.

Example:<br>
If unit's HP is lower or equal than their Max HP divided by 3.<br>
`HP &lt;= MaxHP * abs(1/3)`

If you set the enhance value with code, you have to have an xml enhance value for it to take effect.

</details>

### Weapon Level Buffs
<details>

Increases the weapon level of `Weapon`. This can allow units to use weapons they can't wield due to their class weapon restrictions & class weapon ranks. Used in Micaiah's [Cleric](https://fireemblemwiki.org/wiki/Cleric_(skill)) skill.

`WeaponLevel.`Weapon`="1"` = D<br>`WeaponLevel.`Weapon`="2"` = C<br>`WeaponLevel.`Weapon`="3"` = B<br>`WeaponLevel.`Weapon`="4"` = A<br>`WeaponLevel.`Weapon`="5"` = S

| Attribute | Function |
|-----------|----------|
| WeaponLevel.None | Unused. Possibly related to items like Vulnerary, but since none of those items require ranks this is always set to 0. |
| WeaponLevel.Sword | Unused. Lets unit wield swords. |
| WeaponLevel.Lance | Unused. Lets unit wield lances. |
| WeaponLevel.Axe | Unused. Lets unit wield axes. |
| WeaponLevel.Bow | Unused. Lets unit wield bows. |
| WeaponLevel.Dagger | Unused. Lets unit wield daggers. |
| WeaponLevel.Magic | Unused. Lets unit wield tomes. |
| WeaponLevel.Rod | Used exclusively in Micaiah’s 3 [Cleric](https://fireemblemwiki.org/wiki/Cleric_(skill)) skills. Lets unit use staves. |
| WeaponLevel.Fist | Unused. Lets unit wield arts. |
| WeaponLevel.Special | Unused. Lets unit wield weapons like Cannonballs, Dragonstones, Tiki's weapons, enemy Dragon Breaths, etc. |

If a [Item.xml `WeaponLevel`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data) is edited to be higher than a [Job.xml `MaxWeaponLevel.Weapon`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#weapons) it causes units to have those weapons unequipped before the chapter/skirmish starts. They won't be able to equip them, basically becoming statues.

<img alt="No Skill - Help Foes ReEquip Weapons" src="https://github.com/user-attachments/assets/325acb7d-30ac-4cc1-8807-e49c90bad192" />

[Attached is an incomplete zip](https://github.com/user-attachments/files/30162452/Can.t.Run.-.AI.Units.Can.Equip.All.Weapons.Class.Allows.zip) that fixes that issue. Note that the lines in the XML files have to be inserted into proper XML files. It also edits almost every line in [Job.xml,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class) so you should be aware of [this.](https://github.com/Raytwo/Cobalt/wiki/Gamedata-merging)

</details>

# Miscellaneous
Various resources for aspects of the skills file. In most cases meant to only be refreshers, not to teach you to understand their full use.

### UnitStatus
<details>

A list made for use with [Bad's Skill Commands Plugin](https://gamebanana.com/mods/574346), this is a list of potentially usable states that can be checked for.

Ignore if not using the above plugin, or if you are not [code modding](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading).

| UnitStatus                       | Value       |
|----------------------------------|-------------|
| Fixed                            | 1           |
| MoveNotAllow                     | 2           |
| MustSortie                       | 4           |
| NeverSortie                      | 8           |
| DontPosChange                    | 16           |
| DangerShowing                    | 32           |
| ChainGuard                       | 64           |
| DualGuard                        | 128           |
| Sortie                           | 256           |
| Dead                             | 512           |
| EscapeHere                       | 1024           |
| DiedHere                         | 2048           |
| JoinHere                         | 4096           |
| PureHide                         | 8192           |
| DisposHide                       | 16384           |
| ViewOut                          | 32768           |
| UnderRoof                        | 65536           |
| LockedUpdate                     | 131072           |
| Removing                         | 262144           |
| Remagicing                       | 524288           |
| Rerewarping                      | 1048576           |
| Guest                            | 2097152           |
| DisposGuset                      | 4194304           |
| Engaging                         | 8388608           |
| EngageAttack                     | 16777216           |
| EngageLinked                     | 33554432           |
| EngageAttacked                   | 67108864           |
| Vision                           | 134217728           |
| ExistDead                        | 268435456           |
| Continued                        | 536870912           |
| Defect                           | 1073741824           |
| BowCannon                        | 4294967296           |
| MagicCannon                      | 8589934592           |
| FireCannon                       | 17179869184           |
| IgnoreWholeSkill                 | 68719476736           |
| IgnoreEquipSkill                 | 137438953472           |
| IgnoreEquipEnhance               | 274877906944           |
| RelayLeave                       | 549755813888           |
| IgnoreImmortal                   | 1099511627776           |
| IgnoreGodUnit                    | 2199023255552           |
| IgonreMapEnhance                 | 4398046511104           |
| BeforeSortied                    | 8796093022208           |
| IgnoreSupportedSkill             | 17592186044416           |
| Summon                           | 35184372088832           |
| Lockon                           | 70368744177664           |
| Reacted                          | 140737488355328           |
| HoldHp                           | 281474976710656           |
| IgnoreMapHistory                 | 562949953421312           |
| ChangeEngaged                    | 1125899906842624           |
| LockedSupport                    | 2251799813685248           |
| HideImage                        | 8192           |
| HideRender                       | 122880           |
| NotTarget                        | 65536           |
| InitMapBegin                     | 1130298490224924           |
| InitPhaseBegin                   | 1125899906842816           |
| InitPhaseEnd                     | 1548112424075265           |
| InitMapEnd                       | 3874680177943037           |
| DeadMask                         | 268438016           |
| GuardMask                        | 192           |
| EngageMask                       | 125829248           |
| FixedMask                        | 70368744177857           |
| CannonMask                       | 30064771072           |
| ReactionMask                     | 1835008           |
| SaveMask                         | -1           |
</details>

## Noteworthy Skills
The following are a list of noteworthy skills that the game uses in Engage attacks, status application, etc.

### Engage Attacks
<details>

`SID_エンゲージ技_汎用設定` holds the Generic Engage Attack Settings.

Sets the following default values for engage attacks:
|||
|-|-|
| Hit Rate: | 100% |
| Crit Rate: | 0% |
| Moves (Number of rounds): | 1 |
| Attacks per round (for engage multi-hits): | 1 |
| Actions (Number of attacks per attack i.e. brave): | 1 |
| Opponent Moves (Counters): | 0 |

Engage attack multi-hits are determined by SID name.

If you want to borrow the multi-hit properties of an engage attack animation, you need to also borrow the name of the SID.

As the one on the bottom in the picture below.<br>
<img src="https://github.com/user-attachments/assets/0f1d6e72-a0f1-4d6a-82a1-dcbd2841c639" />

https://github.com/user-attachments/assets/0703b2f2-ef64-4d7a-a38b-69699fb38b90

`SID`s in [God.xml `EngageAttack`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#level-data) are able to show up as commands regardless of [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing), but need to be switch to normal command [`Timing`s](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) outside of [God.xml `EngageAttack`s.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#fields)

Engage Attacks act differently, don't know if it's because of the Engage Attack [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) or it's placement in [God.xml's `EngageAttack`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#level-data) or also other factors on top of those.

For all? Engage Attacks, `SyncSids` act as `GiveSids`, as in it will give the sids in `SyncSids` after the Engage Attack command is selected &/or used.

[Great Sacrifice's](https://fireemblemwiki.org/wiki/Great_Sacrifice) `SyncSids` straight up don't work.

Syncing a new SID to [Great Aether](https://fireemblemwiki.org/wiki/Great_Aether) will prevent syncing to pre-existing skils like +5 extra defense for armored units.

</details>

### Not Dummy Skills
<details>

All? of these skills appear to be dummy skills but are actually not. The game searches for the string within `SID` to execute their function in code.
| Skill.xml Name | Name Ingame or [DeepL Translation](https://www.deepl.com/en/translator) | Description |
|-|-|-|
| SID_主人公 | SID_Protagonist | Set in [Person.xml, in Alear's `CommonSids`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) This SID needs to be in a [Characters/Person.xml CommonSids](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) that is already within the party before the game attempts to search for the protag. This gives Alear many of their protagonist traits like game over death, forced deployment, convoy access, giving gifts to allies, walking around the Somniel & post-battle exploration. Whoever is the highest in the character list & has `SID_主人公` is the sole person that can give the Pact Ring. $P, which is used in message files, takes the name of whoever has this SID. |
| SID_リーダー | SID_Leader | Bosses who have the [Leader Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Dispos-Enemy-AI#dispos-flags--enums) automatically have this skill. Bane & Lethality's `Condition` check if foes don't have this skill. |
| SID_立往生 | SID_Stuck | Set in [Person.xml, in various bosses' `CommonSids`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) When unit with this skill has their HP 0 during battle, the death animation won't play for them. |
| SID_不死身 | SID_Immortality | Set in [Person.xml, in Chapter 2 & Chapter 26 1st phase boss `CommonSids`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) |
| SID_死亡会話存在敵 | SID_Enemy with Death Dialogue | Set in Person.xml, in various bosses' `CommonSids`. |
| SID_強制死亡 | SID_Forced Death | Set in [Person.xml, in Chapter 0 Alear & Fell Xenologue Nel & Nil's `CommonSids`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) |
| SID_鍵開け | Door | Allow units to open doors. This skill is set in [Job.xml, in Thief's `Skills`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#skills) |
| SID_踊り | Dance | Allows unit to Dance to lets unit who have already acted to act again. If unit dances those who have Chain or Dual Guarded already, the Chain & Dual Guard is removed. Set in [Job.xml, in Dancer's `Skills`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#skills) |
| SID_ブレス | SID_Breath | Set in [Item.xml, in the `EquipSids`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1) of various breath weapons, S level Cannonball & Fell Xenologue final boss weapon `EquipSids`. |
| SID_地形ダメージ無効 | SID_Terrain Damage Immunity | When units with Armored class type are engaged with Emblem Tiki, they gain this skill. |
| SID_異形兵 | SID_Abnormal Soldier | Adds `Crpt. ` to the name of the [`Characters`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character) who has their `Pid="PID_リュール"`. That is pre-existing playable Alear. `Crpt. ` stands for Corrupted. The name addition is only applied when player is in an actual battle map. |
| SID_大好物 | Favorite Food | Allows unit to gain full Engage Charge after unit consumes item. Only works if Meal's [Item.xml `UseType="2"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) Even though this skill can basically be remade 1 to 1, what makes it special is that when it activates, units obtain all the engage meter ticks needed to Engage without playing the animation where each tick individually goes into the engage meter. |
| SID_竜石装備 | SID_Dragon Stone Equipment | You can do either of these two things:<br><br>The really annoying option: This skill must be set in [Job.xml `Skills`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#skills) or [Person.xml `_Sids`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) & the [Item `Equip Condition`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data) on Dragonstones that don't have the Item Dragon Flag checked so units can use them.<br><br>The super easy option: setting the item you want Dragon animations for with the [Item Dragon Flag.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core)<br><br>You don't need the below if you run [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) or [Unit/Emblem Outfit Customizer Plugin.](https://gamebanana.com/mods/625108) Those linked mods also set fallback animation for every weapon so if you want other classes to use cannonball animations, they have even more use for you!<br><br>You'll also need Person.xml entries for every person you want to be able to transform as well as AssetTable.xml entries. Guys & girl [crossdressers](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#core) transform as Rafal's dragon form, girls & guy [crossdressers](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#core) transform as Nel's dragon form. Alear can be either or.<br><br>Attached is an incomplete zip: [Dragonstones Animations For Everyone.zip](https://github.com/user-attachments/files/31668124/Dragonstones.Animations.For.Everyone.zip) You'll need to put the XML entries into proper XML files. |
| SID_弾丸装備 | SID_Bullet Equipment | You can do either of these two things:<br><br>The really annoying option: This skill must be set in [Job.xml `Skills`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#skills) or [Person.xml `_Sids`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#skills) & the [Item `Equip Condition`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data) on Cannonballs that don't have the Item Cannon Flag checked so units can use them.<br><br>The super easy option: setting the item you want Cannonball animations for with the [Item Cannon Flag.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core)<br><br>If not running one of the mods linked in the above cell, must edit or add Asset Table entries to get the Cannonball animations to play. |
| SID_契約 | Contract | Allows unit to use Contract, can use when engaged with Emblem Veronica. |
| SID_エンチャント | SID_Enchant | Allows unit to use [Weapon/Item Surge.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#other-effects) Enchanter skill.|
| SID_輸送隊 | Convoy | Allows unit to access Convoy. Enchanter skill. |
| SID_全弾発射 | Let Fly | This SID works differently than other command skills. Selecting it will allow user to choose an area to attack with a weapon. After a phase passes, unit will attack that area. The weapon that was used will be destroyed. Everything else can be XML edited? |
| SID_三級長_アラドヴァル | SID_Third-Grade Leader_Aradval | Set in [Item.xml in the `EquipSids`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1) of Areadbhar. |
</details>

## To Do List/Need Testing
<details>Will fill this list out eventually, but things that require testing or research are currently marked as such. 

Identifying terminology:

|||
|-|-|
| **Needs research**| The specific changes, or full extent of changes, made by a certain value are unknown. |
| **Needs testing** | The specific changes made by a certain value are generally understood, but require further testing to be confirmed. |

Here are two skills that confuse wexiyeb618, taken from their [overhaul.](https://gamebanana.com/mods/495866) Can they reach their full intention with just XML edits?

```
[MSID_H_StaffChip]
Each time unit uses staff on
self/allies/foes, foe & their
adjacent allies' HP are
reduced by their Max HP * 0.2.
Foe's HP can't go below 1.
```

Note that everyone in [wexiyeb618's Overhaul](https://gamebanana.com/mods/495866) has Self Healing as in innate skill.

```xml
<Param Sid="SID_StaffChip_Trigger_WithFoe" Name="MSID_StaffChip" Help="MSID_H_StaffChip" IconLabel="自己回復" Timing="4" Target="1" Action="1" Condition="武器の種類 == 杖" GiveSids="SID_IsFoe_Was_StaffChip_Triggered;" SyncSids="SID_StaffChip_Trigger_WithAlly;SID_Give_ToFoes_If_Foe_Had_StaffChip_Minus_20Percent_MaxHP_ToAllies_AndSelf;SID_Give_ToAllies_If_Ally_Had_StaffChip_Minus_20Percent_MaxHP_ToFoes;" RangeI="1" RangeO="99" Flag="2048" />
<Param Sid="SID_StaffChip_Trigger_WithAlly" IconLabel="自己回復" Timing="4" Target="2" Action="1" Condition="武器の種類 == 杖" GiveSids="SID_IsAlly_Was_StaffChip_Triggered;" RangeI="1" RangeO="99" Flag="2048" InheritanceCost="1" />
<Param Sid="SID_IsFoe_Was_StaffChip_Triggered" Cycle="1" Flag="1" InheritanceCost="1" />
<Param Sid="SID_IsAlly_Was_StaffChip_Triggered" Cycle="1" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Give_ToFoes_If_Foe_Had_StaffChip_Minus_20Percent_MaxHP_ToAllies_AndSelf" Timing="20" Target="1" GiveSids="SID_If_Foe_Had_StaffChip_Minus_20Percent_MaxHP_ToAllies_AndSelf;" RangeI="1" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_Give_ToAllies_If_Ally_Had_StaffChip_Minus_20Percent_MaxHP_ToFoes" Timing="20" Target="2" GiveSids="SID_If_Ally_Had_StaffChip_Minus_20Percent_MaxHP_ToFoes;" RangeO="99" Flag="1" InheritanceCost="1" />
<Param Sid="SID_If_Foe_Had_StaffChip_Minus_20Percent_MaxHP_ToAllies_AndSelf" Timing="18" Condition="スキル所持(&quot;IsFoe_Was_StaffChip_Triggered&quot;)" ActNames="HP;" ActOperations="=;" ActValues="max(HP - 相手のMaxHP*0.2, 1);" AroundCenter="1" AroundTarget="1" AroundAroundName="相手のHP" AroundOperation="=" AroundValue="max(相手のHP - 相手のMaxHP*0.2, 1)" GiveTarget="1" RemoveSids="IsFoe_Was_StaffChip_Triggered;" RangeI="1" RangeO="1" Flag="2049" InheritanceCost="1" />
<Param Sid="SID_If_Ally_Had_StaffChip_Minus_20Percent_MaxHP_ToFoes" Timing="18" Condition="スキル所持(&quot;IsAlly_Was_StaffChip_Triggered&quot;)" AroundCenter="1" AroundTarget="2" AroundAroundName="相手のHP" AroundOperation="=" AroundValue="max(相手のHP - 相手のMaxHP*0.2, 1)" GiveTarget="1" RemoveSids="IsAlly_Was_StaffChip_Triggered;" RangeI="1" RangeO="1" Flag="2049" InheritanceCost="1" />
```

When staves like Fortify & Nodus are used, the staff chip will only be applied against one foe. The foe that gets their HP chipped is priortized by being beside the ally with the least amount of HP. What happens when two allies have the least amount of HP? Why does this happen?

```
[MSID_H_PrivateSkill_El]
Every time foe initiates combat against
ally Nel can support with, grants
Crit+17 to unit (max Crit+102).
Effect lasts for one battle.
Doesn't go away during engage attacks.
Skill icon pops up start of phase
& during battle if effect is active.
```

###### Timing 19 Data Block

```xml
<Param Sid="SID_守護者" Name="MSID_PrivateSkill_El" Help="MSID_H_PrivateSkill_El" Timing="19" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;) || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;Nel_Has_Crit_FromPersonal&quot;) == 0" GiveTarget="1" GiveSids="SID_守護者_効果;SID_守護者2;" RemoveSids="SID_守護者;" SyncSids="SID_Remove_Nel_PersonallSkillPlus_Give_Base;SID_守護者_アイコン表示判定用_T27;SID_守護者_アイコン表示判定用_T5;" RangeI="1" RangeO="99" Flag="16384" Effect="汎用スキル" />
<Param Sid="SID_守護者2" Name="MSID_PrivateSkill_El" IconLabel="守護者" Timing="19" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果&quot;) == 1" GiveTarget="1" GiveSids="SID_守護者_効果2;SID_守護者3;" RemoveSids="SID_守護者2;" RangeI="1" RangeO="99" Flag="16384" Effect="汎用スキル" InheritanceCost="1" />
<Param Sid="SID_守護者3" Name="MSID_PrivateSkill_El" IconLabel="守護者" Timing="19" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果2&quot;) == 1" GiveTarget="1" GiveSids="SID_守護者_効果3;SID_守護者4;" RemoveSids="SID_守護者3;" RangeI="1" RangeO="99" Flag="16384" Effect="汎用スキル" InheritanceCost="1" />
<Param Sid="SID_守護者4" Name="MSID_PrivateSkill_El" IconLabel="守護者" Timing="19" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果3&quot;) == 1" GiveTarget="1" GiveSids="SID_守護者_効果4;SID_守護者5;" RemoveSids="SID_守護者4;" RangeI="1" RangeO="99" Flag="16384" Effect="汎用スキル" InheritanceCost="1" />
<Param Sid="SID_守護者5" Name="MSID_PrivateSkill_El" IconLabel="守護者" Timing="19" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果4&quot;) == 1" GiveTarget="1" GiveSids="SID_守護者_効果5;SID_守護者6;" RemoveSids="SID_守護者5;" RangeI="1" RangeO="99" Flag="16384" Effect="汎用スキル" InheritanceCost="1" />
<Param Sid="SID_守護者6" Name="MSID_PrivateSkill_El" IconLabel="守護者" Timing="19" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果5&quot;) == 1" GiveTarget="1" GiveSids="SID_守護者_効果6;SID_守護者;" RemoveSids="SID_守護者6;" RangeI="1" RangeO="99" Flag="16384" Effect="汎用スキル" InheritanceCost="1" />
<Param Sid="SID_守護者_効果" Priority="1" Cycle="6" Timing="3" ActNames="必殺値;" ActOperations="+;" ActValues="17;" Flag="65" BadState="65536" InheritanceCost="1" />
<Param Sid="SID_守護者_効果2" Priority="2" Cycle="6" Timing="3" ActNames="必殺値;" ActOperations="+;" ActValues="34;" Flag="65" BadState="65536" InheritanceCost="1" />
<Param Sid="SID_守護者_効果3" Priority="3" Cycle="6" Timing="3" ActNames="必殺値;" ActOperations="+;" ActValues="51;" Flag="65" BadState="65536" InheritanceCost="1" />
<Param Sid="SID_守護者_効果4" Priority="4" Cycle="6" Timing="3" ActNames="必殺値;" ActOperations="+;" ActValues="68;" Flag="65" BadState="65536" InheritanceCost="1" />
<Param Sid="SID_守護者_効果5" Priority="5" Cycle="6" Timing="3" ActNames="必殺値;" ActOperations="+;" ActValues="85;" Flag="65" BadState="65536" InheritanceCost="1" />
<Param Sid="SID_守護者_効果6" Priority="6" Cycle="6" Timing="3" ActNames="必殺値;" ActOperations="+;" ActValues="102;" Flag="65" BadState="65536" InheritanceCost="1" />
<Param Sid="SID_Remove_Nel_PersonallSkillPlus_Give_Base" Timing="18" Stand="2" GiveTarget="1" GiveSids="SID_守護者;" RemoveSids="SID_守護者2;SID_守護者3;SID_守護者4;SID_守護者5;SID_守護者6;" Flag="1" InheritanceCost="1" />
<Param Sid="SID_守護者_アイコン表示判定用_T27" Name="MSID_PrivateSkill_El" IconLabel="守護者" Timing="27" Condition="スキル所持(&quot;守護者_効果&quot;)" GiveTarget="1" RemoveSids="SID_個人ダミー;" Effect="汎用スキル" InheritanceCost="1" />
<Param Sid="SID_守護者_アイコン表示判定用_T5" Name="MSID_PrivateSkill_El" IconLabel="守護者" Timing="5" Condition="スキル所持(&quot;守護者_効果&quot;)" Flag="64" Effect="汎用スキル" InheritanceCost="1" />
```

Why is it that when an ally doesn't defeat a foe who initiated, then can't defeat another foe who initiated within the same enemy phase, `IconLabel` pops up more than once & unit gains more than one buff?</details>

### Basic Terminology
<details>

The following are **brief** descriptions of basic terminology/concepts that you should understand to take full advantage of the skills document.

**Boolean** - A data type in programming that can only be true or false. 

**Int** - Short for integer. A data type that represents a whole number. Positive or negative. Not to be confused with the int() function, which returns a whole integer from its inputs.

**Operand** - Any value/variable that is manipulated by an operator.</details>

### Common Skill Data Types
<details>

The following are the (thus far undefined) data types that you’ll run into in the skills file. These are the data-types defined found in the header table at the top of the file.

PublicFile -<br>
PublicString - I may not bother defining these there’s not much point.

**String** - A data type that represents a sequence of characters, typically enclosed with `""`. Often used for names and other values that need to be represented with text. 

**String []** - An array data type that can hold multiple strings. Each string must end in `;`.

**Float** - A data type that represents a floating-point number (i.e. a number with a decimal point). Can be positive or negative. 

**Flag** - Used to represent a boolean value, or combination of boolean values, as a single integer. As an easy example if you wanted to set a flag describing a food using the following values: 

1 - Hot<br>
2 - Cold<br>
4 - Spicy<br>
8 - Sour<br>
16 - Sweet<br>
32 - Bitter<br>
64 - Salty

You’d set the flag to be the combination of the values you want to be true. For example if a food was cold and sweet, the required values would be 2 + 16 which gives 18. If it were the inverse and you needed to set every other condition to be false, you would instead add 1 + 4 + 8 + 32 + 64 and set the flag as 109. 

**u8/u16/u32** - Data types that represent unsigned (positive only) integers. The number after the ‘u’ represents how many bits can be used to store the integer. Their maximum ranges are as follows:

u8 = 0 - 255<br>
u16 = 0 - 65,535<br> 
u32 = 0 - 4,294,967,295

**s8/s16/s32** - Similar to unsigned integers, but instead signed to show.. Sign. The ranges are as follows:

s8 = -128 - 127<br>
s16 = -32768 - 32767<br>
s32 = -2,147,483,648 - 2,147,483,648
</details>

###### Credits
<details>

Portions of this page was written with information from community documentation [found here.](https://docs.google.com/document/d/1Oix1sVU-tN-hMYy1O7wRCTykntiuuBcYJSxm-sZeerc/edit#heading=h.sb0nhpe8owkd)

Originally authored by Draz, the original credits have been appended here. Some contributors from this document may not be properly credited & are encouraged to add their names & contributions to these credits if desired.

Thanks to the following contributors:

| Contributors | Contributions |
|--------------|---------------|
| `Bad` `ltranc` `ZS` | Additions |
| `Erin Rose` `RutileMarmot/Hydra` `picky—BA` `triabolical` | Additions, Testing |
| `Astro` | Sprite Dumping |
|  `DeathChaos25` `SciresM` `Heritor` [`Fire Emblem Hacks & Mods Discord Server`](https://discord.com/invite/5ANBhPS) [`Serenes Forest`](https://serenesforest.net/engage/) | Useful Knowledge |
| `Alphys` `Ashai` `Deklou` [`Fire Emblem Wiki`](https://fireemblemwiki.org/wiki) `jirachilover` `Kamui` `ViscousDraconicDemon` | Findings |
| `50% Cat 50% Girl` `Hale's Own Troll` `Noob` `Trais Nerv` | Additions & maybe Testing? Unknown |

[Engage spreadsheet book.](https://docs.google.com/spreadsheets/d/1qFcABi455ZzLh0Drz1yZAxat5i_GWxIv3SPEDdlcZRE/edit?gid=0#gid=0)

Everyone else who fixed mistakes in the [Google Doc](https://docs.google.com/document/d/1Oix1sVU-tN-hMYy1O7wRCTykntiuuBcYJSxm-sZeerc/edit#heading=h.sb0nhpe8owkd) & to all who helped who remain anonymous.

With information from Araragi’s [Skill Enums](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/Enums.md) & [Skill Acts documentation.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)</details>